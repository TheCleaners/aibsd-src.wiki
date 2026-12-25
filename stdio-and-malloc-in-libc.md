*Part C, chapter 4 (Userland foundations) · previous: [Threads in user space: libpthread](Threads-in-user-space-libpthread) · [contents](Home) · next: [The dynamic linker](The-dynamic-linker)*

# stdio and malloc in libc

Two parts of libc that every program uses and that must work with and
without threads: the buffered streams of stdio (`lib/libc/stdio`) and
the memory allocator.  stdio exists to turn many small reads and writes
into few system calls; its whole design is a buffer with three counters
that inline code can use without calling a function.  The allocator is
jemalloc, built into libc.

## Where a stream lives

A `FILE` is a slot, free while its `_flags` is 0.  Slots come in blocks
chained by `struct glue`: the three standard streams (`__sglue`), a
static block, then blocks allocated as they are needed (`findfp.c`).
`__sfp()` finds a free slot for fopen(3) and its siblings.  Blocks are
never freed, so `_fwalk` (used by `fflush(NULL)`) can walk the chain
without the allocation lock; a new block's `next` pointer is stored
with release order for that reason.

The public `struct __sFILE` cannot grow without breaking compiled
programs, so newer state hangs off `_ext`, in `struct __sfileext`
(`fileext.h`): the `ungetc` buffer, the wide-character state, the line
buffer of `fgetstr`, and the stream's lock.

```mermaid
classDiagram
  %% level: 2. Parent: the level 1 map (Diagrams). Children: when a stream changes direction (below).
  %% read: lib/libc/stdio/findfp.c glue.h fileext.h flockfile.c, include/stdio.h
  class glue {
    next
    niobs
    iobs
  }
  class FILE {
    _flags
    _file
    _p
    _r
    _w
    _bf
    _ext
  }
  class sfileext {
    _ub
    _wcio
    _fgetstr_buf
    _lock
    _lockcond
    _lockowner
    _lockcount
    _lockinternal
  }
  glue --> glue : next, from __sglue
  glue --> "niobs" FILE : iobs
  FILE --> sfileext : _ext._base
```

*Level 2 ([diagrams](Diagrams)).  Where does a stream's state live?*
`_flags` 0 marks a free slot.  The lock is in the extension, so the
public structure keeps its size.  (`sfileext` is `struct __sfileext`.)

OpenBSD went the other way: its `struct __sFILE` is defined only inside
libc (`lib/libc/hidden/_stdio.h`), `getc` is always a function, and the
layout may change.  NetBSD and FreeBSD publish the layout, so compiled
programs depend on it and the macros below can work inline.

## The buffer and its three counters

| Field | Meaning |
|---|---|
| `_bf` | the buffer: base and size |
| `_p` | the next byte to read or the next free byte to write |
| `_r` | bytes left to read in the buffer |
| `_w` | room left to write; 0, or minus the size, when every write must go through `__swbuf()` |
| `_lbfsize` | 0, or minus the buffer size while a line-buffered stream is writing |
| `_flags` | `__SRD`, `__SWR` (reading or writing now), `__SRW` (opened for both), `__SLBF`, `__SNBF` (line buffered, unbuffered), `__SEOF`, `__SERR`, `__SMBF` (buffer from malloc), `__SAPP`, `__SSTR` (a string, not a file), `__SOPT`, `__SNPT`, `__SOFF` (seek hints) |

**Reading.**  `getc` is `__sgetc()` in `<stdio.h>`: decrement `_r`, and
while it stays non-negative return `*_p++`.  When the buffer is empty,
`__srget()` calls `__srefill()` (`refill.c`), which switches the stream
to reading if needed, makes a buffer on first use, reads one buffer's
worth through the stream's read function, and sets `_p` and `_r`.  A
read of 0 bytes sets `__SEOF`, a failed one `__SERR`.  `__SEOF` is
sticky: once set, `__srefill()` returns `EOF` without reading again,
until clearerr(3) or a seek clears it.

**Writing.**  `putc` is `__sputc()`: decrement `_w`, and while it stays
non-negative store the byte.  On a line-buffered stream `_w` is kept at
0 and `_lbfsize` at minus the buffer size, so the inline test also
stores bytes other than a newline while the buffer has room, and a
newline always goes to `__swbuf()` (`wbuf.c`), which stores it and
flushes.  `__swbuf()` also flushes a full buffer.  `__sflush()`
(`fflush.c`) resets `_p` and `_w` first, then writes everything between
the buffer's base and `_p` through the stream's write function, looping
over short writes.  A write that fails sets `__SERR` and returns `EOF`;
the bytes not yet written are not kept.  FreeBSD's `__sflush()` moves
them to the front of the buffer instead, so that a later fflush(3) after
`EAGAIN` or `EINTR` writes them ([Backlog](Backlog#netbsd-core-changes)
row 167).

**Many bytes at once.**  fwrite(3), fputs(3) and printf go through
`__sfvwrite()` (`fvwrite.c`) with a list of pieces.  On a fully
buffered stream, a piece that does not fit first fills the buffer, which
is flushed; what is left goes straight to the write function in whole
multiples of the buffer size, and only the remainder is copied into the
buffer.  On an unbuffered stream fread(3) reads straight into the
caller's memory, and fprintf to an unbuffered descriptor (such as
`stderr`) formats into a temporary `BUFSIZ` buffer on the stack and
writes it once (`__sbprintf()` in `vfwprintf.c`), so a message is not
sent a byte at a time.

### When a stream changes direction

A stream opened with `+` reads and writes through one buffer, so it is
in one direction at a time:

```mermaid
stateDiagram-v2
  %% level: 3. Parent: where does a stream's state live (above). Children: none.
  %% code: lib/libc/stdio/refill.c __srefill; wsetup.c __swsetup; fflush.c __sflush; fseeko.c fseeko
  [*] --> Neither: fopen with "+", nothing read or written yet
  Neither --> Reading: first read, #95;#95;srefill() sets #95;#95;SRD
  Neither --> Writing: first write, #95;#95;swsetup() sets #95;#95;SWR and #95;w
  Reading --> Writing: write, #95;#95;swsetup() drops unread bytes and ungetc data, clears #95;#95;SRD and #95;#95;SEOF
  Writing --> Reading: read, #95;#95;srefill() flushes, clears #95;#95;SWR, #95;w and #95;lbfsize become 0
  Reading --> Reading: fseek inside the buffer moves #95;p and #95;r, no system call
  Writing --> Writing: fseek or fflush writes the buffer out, #95;p back to the start
```

*Level 3 ([diagrams](Diagrams)).  When does a stream change direction,
and what happens to the buffer?*  Going from reading to writing throws
away what was read ahead but does not move the descriptor's offset back,
so the write lands after the read-ahead.  That is why C (7.23.5.3)
requires fseek(3), fsetpos(3) or rewind(3) between input and output, and
fflush(3) or a positioning call between output and input.

## Choosing the buffer

The buffer is made at the first read or write, not at fopen(3)
(`__smakebuf()` in `makebuf.c`), unless setvbuf(3) was called first.

1. `__swhatbuf()` calls fstat(2) on the descriptor.  The buffer size is
   `st_blksize`, or `BUFSIZ` (1024) when fstat fails, the stream has no
   descriptor, or the block size is 0.  The seek optimization below is
   allowed only for a regular file read through the default functions
   (`__SOPT`, otherwise `__SNPT`).
2. For a stream on a descriptor that setvbuf(3) has not touched, the
   environment may decide (`__senvbuf()`): `STDBUF<n>` for descriptor
   *n*, else `STDBUF`, holds `U` (unbuffered), `L` (line buffered), `F`
   (fully buffered) and an optional size up to 1 MiB.  stdbuf(1) sets
   these variables for the program it runs.
3. The buffer is allocated with malloc(3).  If that fails, the stream
   becomes unbuffered on its one-byte `_nbuf`.
4. A character device that isatty(3) accepts makes the stream line
   buffered.

`stderr` starts unbuffered (`__SNBF` in `findfp.c`).  Before a read from
a line-buffered or unbuffered stream, every line-buffered output stream
is flushed (`lflush()` in `refill.c`, as C asks), so a prompt written
without a newline appears before the program waits for the answer.

## Seeking and ungetc

A stream that reads from a file keeps the descriptor's offset in
`_offset`, valid while `__SOFF` is set (`__sread()` adds what it read;
a write clears the flag).  The logical position is that offset minus
`_r`, minus the `ungetc` bytes, which is how ftello(3) answers without a
system call when it can.

fseeko(3) (`fseeko.c`) avoids I/O where it can.  On a stream that is
only reading, with `__SOPT`, a target inside the current buffer just
moves `_p` and `_r`, clears `__SEOF` and drops `ungetc` data.  A target
outside it seeks to the enclosing `_blksize` boundary and refills, so
the read is one block, aligned, and the kernel can work page by page.
Every other case flushes, seeks with the stream's seek function and
empties the buffer.

ungetc(3) puts a byte back by moving `_p` back when the byte is the one
that was there; otherwise it switches the stream to a separate buffer:
`_up` and `_ur` save the real `_p` and `_r`, `_p` and `_r` then count
the pushed-back bytes in `_ubuf` (three bytes inside `FILE`) or in a
larger buffer in the extension (`_ub`).  When those are used up,
`__srefill()` restores the saved pointers before it reads.

## Where the bytes go: four functions

A stream does its I/O through four function pointers and a cookie in
`FILE`: `_read`, `_write`, `_seek`, `_close`, and `_flush`.  For a file,
they are `__sread()`, `__swrite()`, `__sseek()` and `__sclose()`
(`stdio.c`), and the cookie is the `FILE` itself.  `__swrite()` seeks to
the end first on a stream with `__SAPP` (fdopen(3) in append mode on a
descriptor without `O_APPEND`).

The same pointers carry the other kinds of stream:

- **funopen(3)**, `funopen2()` (`funopen.c`): the caller supplies the
  functions and the cookie.
- **fmemopen(3)**, **open_memstream(3)**, **open_wmemstream(3)**: memory
  streams written with these functions.
- **snprintf and friends** (`vsnprintf.c`): a `FILE` on the stack with
  `__SWR | __SSTR`, the caller's buffer as its buffer and `_w` one less
  than its size; no descriptor, no lock, and no write function is ever
  called.  asprintf(3) adds `__SALC`, and `__sfvwrite()` grows the buffer
  with realloc(3) instead of writing.

fopen(3)'s mode letters map to open(2) flags in `__sflags()` (`flags.c`):
`r`, `w`, `a`, `+`, and `e` (`O_CLOEXEC`), `f` (`O_REGULAR`), `l`
(`O_NOFOLLOW`), `x` (`O_EXCL`); `b` is accepted and ignored.

## printf

One source serves the narrow and the wide family: `vfprintf.c` defines
`NARROW` and includes `vfwprintf.c`, which `vfwprintf()` compiles
without it, with `CHAR_T` as `char` or `wchar_t`.

- The format is read once.  Literal text and converted fields become
  pieces of a `struct __suio` that `__sprint()` hands to `__sfvwrite()`
  in batches, so a call costs few buffer operations however many fields
  it has.
- Integers are converted into a 240-byte local buffer (`BUF`), from the
  end backwards.
- Floating point goes through David Gay's conversion routines in
  `lib/libc/gdtoa`: `__dtoa()` for `double`, `__ldtoa()` for
  `long double`, `__hdtoa()` and `__hldtoa()` for `%a`.  They return the
  shortest digit string that reads back to the same value, or the
  requested number of digits, correctly rounded.
- Positional arguments (`%2$d`) make `__find_arguments()` scan the whole
  format first and build a table of argument types, then fetch the
  arguments in order from a `va_list` copy.
- A result longer than `INT_MAX` fails with `EOVERFLOW`, and so does a
  field width, precision or argument number beyond it.

## Wide orientation

A stream gets an orientation from its first operation: byte functions
set it to byte (`_SET_ORIENTATION(fp, -1)`), wide functions to wide;
fwide(3) reads or sets it.  The state lives in `struct wchar_io_data`
in the extension (`wcio.h`): the conversion states for input and output
and a pushback buffer for ungetwc(3).  Wide output converts each
character to bytes with wcrtomb(3) and writes them into the same
buffer.

## The stream's lock

The lock is an owner, a count, a mutex and a condition variable, not a
recursive mutex: `ftrylockfile` and the count of holds taken inside
stdio need to see into it (`flockfile.c`).  While stdio itself holds
the lock, cancellation is disabled, so that a thread is not cancelled
with a half-updated buffer; the state is restored when the last internal
hold ends (`_lockcancelstate`).  A `flockfile` by the program does not
disable it.  Nothing is locked until the first thread is created
(`__isthreaded`).

Every public function takes the lock (`FLOCKFILE()`) and works on the
counters inside it.  `getc` and `putc` are the inline macros above only
when the program is compiled without `_REENTRANT` (which `-pthread`
defines); otherwise they are functions that lock.  `getc_unlocked`,
`putc_unlocked` and their siblings are always the macros, for a program
that holds the lock itself with flockfile(3).

Reading from a terminal or from an unbuffered stream first flushes the
line-buffered output streams (above).  It only *tries* their locks,
since waiting could deadlock with a thread doing the reverse.  At
`exit`, `_cleanup()` flushes every stream; `abort` uses
`_abort_cleanup()`, which never waits for a lock.

## malloc

### Which allocator

libc's allocator is chosen by `HAVE_JEMALLOC` in `share/mk/bsd.own.mk`:

| Value | Allocator | Where |
|---|---|---|
| 540 (default) | jemalloc 5.4.0 | `external/bsd/jemalloc`, compiled into libc by `lib/Makefile.inc` |
| 531 | jemalloc 5.3.1 | `external/bsd/jemalloc.old` |
| 100 (m68000, vax) | the jemalloc of 2005, before version 3 | `lib/libc/stdlib/jemalloc.c` |
| `USE_JEMALLOC=no` | phkmalloc | `lib/libc/stdlib/malloc.c` |

The imported `dist/` tree stays as jemalloc ships it; NetBSD's
configuration is in `external/bsd/jemalloc/include` and the glue in
`external/bsd/jemalloc/lib`.  FreeBSD's libc uses jemalloc 5.3.0
(`contrib/jemalloc`); OpenBSD's has its own allocator, with a fixed
number of pools that threads share (`malloc_mutexes`).

### How jemalloc is built

The design goes back to Evans (BSDCan 2006): many independent arenas so
that threads rarely meet on a lock, and a cache per thread so that most
calls take no lock at all.

- **Size classes.**  Requests are rounded up to a class: four classes
  per doubling of size (`sc.h`), so no class wastes more than about 20%.
  **Small** classes are carved out of **slabs**, runs of pages holding
  objects of one class, with a bitmap of free slots per slab, grouped
  in **bins** per class.  **Large** requests get their own page range,
  an **extent**.
- **Arenas.**  There are four arenas per CPU (`opt_narenas_ratio`).  A
  thread is bound to the arena with the fewest threads at its first
  allocation; arenas are created as they are first needed.
- **The thread cache** (`tcache.c`) holds freed objects per size class,
  up to 32 KiB objects (`opt_tcache_max`), in thread-local storage
  reached with the initial-exec model.  malloc and free of small sizes
  usually touch only this cache; it is filled from and flushed to the
  thread's arena in batches.
- **Finding an object's owner.**  free(3) gets only a pointer.  A radix
  tree keyed by address (`rtree.c`) maps every page jemalloc manages to
  its extent's metadata: arena, size class, slab.
- **Memory from the kernel.**  Extents come from mmap(2) (`pages.c`);
  sbrk(2) is used only when mmap fails (`dss:secondary`).
- **Giving memory back.**  Freed pages are **dirty**.  After a decay
  time of 10 seconds (`dirty_decay_ms`) the arena returns them: NetBSD's
  build keeps no address space in reserve (`JEMALLOC_RETAIN` is off),
  and jemalloc's intermediate "muzzy" stage is off by default
  (`muzzy_decay_ms` 0), so decayed extents are unmapped with munmap(2)
  (`extent_dalloc_mmap()`); an extent that cannot be unmapped is purged
  in place.  With a muzzy decay time set, dirty pages are first purged
  with madvise(2) `MADV_FREE`, which on NetBSD frees the pages at once
  (`uvm_map_clean()` with `PGO_FREE`, `sys/uvm/uvm_mmap.c`), where
  Linux reclaims them only under memory pressure.

### Options

jemalloc reads options from, in order: the built-in string (empty), a
`malloc_conf` variable the program defines, the target of the symbolic
link `/etc/malloc.conf`, and the environment variable `MALLOC_CONF`,
which is ignored in setuid and setgid programs.  Later sources override
earlier ones.  jemalloc(3) and malloc.conf(5) list the options;
mallctl(3) reads statistics and settings at run time, and
`malloc_stats_print()` prints them.

### Threads and fork

Each thread's cache is emptied by `pthread_exit` with a direct call
(`_malloc_thread_cleanup()`), late in the exit, since the destructors
that run before may still allocate
([libpthread](Threads-in-user-space-libpthread#a-threads-exit)).

**fork** (`lib/libc/gen/pthread_atfork.c`): the program's prepare
handlers run first, then malloc locks itself (`_malloc_prefork()`).
After the fork malloc is released *before* the program's handlers run,
so the handlers may allocate.  The child re-initialises malloc's locks
(`_malloc_postfork_child()`) rather than unlocking them.

### A program with its own malloc

In a dynamically linked program, a malloc, free, calloc and realloc
defined by the program or by a library loaded before libc win symbol
lookup for everybody, libc included, since libc calls them through the
normal binding ([The dynamic linker](The-dynamic-linker)).  Two places
must know which allocator they are talking to:

- `free_sized()` and `free_aligned_sized()` (C23, `free_sized.c`) use
  jemalloc's sized frees only when `free` is libc's own, which they
  find out once by comparing `dlsym(RTLD_DEFAULT, "free")` with
  `dlsym(RTLD_SELF, "free")`; otherwise they call `free`.
- fork(2) calls the allocator's hooks only if they exist.

In a static program the linker decides.  fork() and `free_sized()`
refer to jemalloc weakly, and a weak reference does not pull a member
out of an archive, so a program that defines malloc and free does not
drag jemalloc in and collide with it.  jemalloc's own object refers to
its fork hooks (`fork_anchor.h`, forced into `jemalloc.c` by the glue
Makefile), so wherever jemalloc is linked, fork() still locks it.
`tests/lib/libc/stdlib` checks both: the hooks are present wherever
libc's allocator is, and a program with its own allocator forks and
frees through its own free in the child.

## Rules

1. The layout of `struct __sFILE` is ABI: new state goes into
   `struct __sfileext`.
2. A public stdio function locks the stream for its whole work; the
   helpers it calls (`__srefill`, `__swbuf`, `__sflush`, `__sfvwrite`)
   expect the lock held.
3. Outside a write, `_w` stays 0 (or minus the buffer size when line
   buffered) and `_lbfsize` 0, so that the inline `putc` always falls
   into `__swbuf()`; outside a read, `_r` stays 0.
4. Blocks of `FILE` slots are never freed: `_fwalk` walks them without
   the allocation lock.
5. Code that waits for a stream's lock from a path that may already
   hold another stream's lock only tries (`lflush`, `_abort_cleanup`).
6. Nothing in libc assumes that malloc and free are jemalloc's; code
   that wants jemalloc's extensions checks first, as `free_sized()`
   does, and refers to them weakly.
7. jemalloc's `dist/` stays as imported; NetBSD's changes go into the
   configuration headers and the glue directory.

## Source pointers

- `include/stdio.h`: `struct __sFILE`, the flags, `__sgetc`, `__sputc`.
- `lib/libc/stdio/findfp.c`: slots, blocks, `__sfp`, `_cleanup`.
- `lib/libc/stdio/fileext.h`, `flockfile.c`, `wcio.h`: the extension,
  the lock, wide-character state.
- `lib/libc/stdio/refill.c`, `wbuf.c`, `wsetup.c`, `fflush.c`,
  `fvwrite.c`, `fread.c`: the buffer.
- `lib/libc/stdio/makebuf.c`: choosing the buffer; stdbuf(1).
- `lib/libc/stdio/fseeko.c`, `ungetc.c`: seeking and pushback.
- `lib/libc/stdio/stdio.c`, `funopen.c`, `fmemopen.c`,
  `open_memstream.c`, `vsnprintf.c`, `flags.c`: the four functions and
  the kinds of stream.
- `lib/libc/stdio/vfwprintf.c`, `vfprintf.c`; `lib/libc/gdtoa/`.
- `share/mk/bsd.own.mk` (`HAVE_JEMALLOC`), `lib/libc/stdlib/Makefile.inc`,
  `external/bsd/jemalloc/lib/Makefile.inc`, `fork_anchor.h`,
  `external/bsd/jemalloc/include/jemalloc/internal/jemalloc_internal_defs.h`.
- `external/bsd/jemalloc/dist/src/`: `arena.c`, `tcache.c`, `sc.c`,
  `rtree.c`, `pages.c`, `decay.c`, `conf.c`.
- `lib/libc/stdlib/free_sized.c`, `lib/libc/gen/pthread_atfork.c`.
- Jason Evans, "A Scalable Concurrent malloc(3) Implementation for
  FreeBSD", BSDCan 2006.
