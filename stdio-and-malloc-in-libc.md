*Part C, chapter 4 (Userland foundations) · previous: [Threads in user space: libpthread](Threads-in-user-space-libpthread) · [contents](Home) · next: [The dynamic linker](The-dynamic-linker)*

# stdio and malloc in libc

Two parts of libc that every program uses and that must work with and
without threads: the buffered streams of stdio (`lib/libc/stdio`) and
the memory allocator.

## Where a stream lives

A `FILE` is a slot, free while its `_flags` is 0.  Slots come in blocks
chained by `struct glue`: the three standard streams (`__sglue`), a
static block, then blocks allocated as they are needed (`findfp.c`).
Blocks are never freed, so `_fwalk` (used by `fflush(NULL)`) can walk
the chain without the allocation lock; a new block's `next` pointer is
stored with release order for that reason.

The public `struct __sFILE` cannot grow without breaking compiled
programs, so newer state hangs off `_ext`, in `struct __sfileext`
(`fileext.h`): the `ungetc` buffer, the wide-character state, the line
buffer of `fgetstr`, and the stream's lock.

```mermaid
classDiagram
  %% level: 2. Parent: the level 1 map (Diagrams). Children: none.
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

## The stream's lock

The lock is an owner, a count, a mutex and a condition variable, not a
recursive mutex: `ftrylockfile` and the count of holds taken inside
stdio need to see into it (`flockfile.c`).  While stdio itself holds
the lock, cancellation is disabled, so that a thread is not cancelled
with a half-updated buffer; the state is restored when the last internal
hold ends (`_lockcancelstate`).  A `flockfile` by the program does not
disable it.  Nothing is locked until the first thread is created.

Reading from a terminal or from an unbuffered stream first flushes the
line-buffered output streams (`lflush()` in `refill.c`).  It only
*tries* their locks, since waiting could deadlock with a thread doing
the reverse.  At `exit`, `_cleanup()` flushes every stream; `abort`
uses `_abort_cleanup()`, which never waits for a lock.

## malloc

libc's allocator is jemalloc 5.4 (`external/bsd/jemalloc`), built into
libc on every port but m68000 and vax, which keep the older in-tree
allocator (`HAVE_JEMALLOC` in `share/mk/bsd.own.mk`).  Each thread has a
cache reached through initial-exec TLS; `pthread_exit` empties it with a
direct call (`_malloc_thread_cleanup()`), late in the exit, since the
destructors that run before may still allocate
([libpthread](Threads-in-user-space-libpthread#a-threads-exit)).

**fork** (`lib/libc/gen/pthread_atfork.c`): the program's prepare
handlers run first, then malloc locks itself (`_malloc_prefork()`).
After the fork malloc is released *before* the program's handlers run,
so the handlers may allocate.  The child re-initialises malloc's locks
(`_malloc_postfork_child()`) rather than unlocking them.

## Source pointers

- `lib/libc/stdio/findfp.c`: slots, blocks, `_cleanup`.
- `lib/libc/stdio/fileext.h`, `flockfile.c`: the extension and the
  lock.
- `lib/libc/stdio/refill.c`: flushing line-buffered streams before a
  read.
- `external/bsd/jemalloc`, `lib/libc/gen/pthread_atfork.c`.
