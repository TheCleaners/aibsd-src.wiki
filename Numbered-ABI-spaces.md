*Part B8, chapter 1 (The kernel: the user boundary) · previous: [Power management](Power-management) · [contents](Home) · next: [The auxiliary vector and CPU features](The-auxiliary-vector-and-CPU-features)*

# Numbered ABI spaces: system calls, sysconf names, library versions

A compiled program does not call `sem_clockwait` by name all the way
down.  The compiler turns a name into a number wherever an interface
crosses a boundary a program is built against: a system call number in
the instruction that enters the kernel, a `_SC_*` constant passed to
sysconf(3), a library's major number recorded in the binary's
`DT_NEEDED`.  Those numbers are the ABI.  Once a binary carrying one
exists, its meaning can never change; NetBSD's machinery for adding
and versioning interfaces is built around that rule.

This page explains the three numbered spaces a userland feature most
often touches, what generates what, and the rule a fork that adds
numbers must follow when it syncs with NetBSD
([Working with upstreams](Working-with-upstreams#numbers-a-fork-adds)).

## System call numbers

### One source: `syscalls.master`

`sys/kern/syscalls.master` lists every system call, in number order:

```
507	STD MODULAR ksem RUMP { int|sys||_ksem_clockwait(intptr_t id, \
			    clockid_t clock_id, \
			    const struct timespec *abstime); }
```

The fields are the number; the type (`STD`, or `UNIMPL`/`OBSOL` for a
hole, or a compat option such as `COMPAT_50`); optional `MODULAR
<module>` and `RUMP`; and the prototype, whose name is written
`return|prefix|version|name`.  Numbers are dense and in order, so a new
call takes the next free number at the end.

`sys/kern/Makefile`'s `init_sysent.c` target runs
`makesyscalls.sh syscalls.conf syscalls.master`, and the outputs are
committed:

| Generated file | What it holds |
|---|---|
| `sys/kern/init_sysent.c` | the `sysent[]` table: argument size, flags, handler for each number |
| `sys/kern/syscalls.c` | names by number (ktrace, ddb) |
| `sys/sys/syscall.h` | `SYS_<name>` constants, used by libc's stubs |
| `sys/sys/syscallargs.h` | the `struct sys_<name>_args` each handler takes |
| `sys/kern/systrace_args.c` | argument types for DTrace's `syscall` provider |
| `sys/kern/syscalls_autoload.c` | number → module for `MODULAR` entries |
| `sys/rump/librump/rumpkern/rump_syscalls.c`, `sys/rump/include/rump/rump_syscalls.h`, `sys/rump/rump.sysmap` | `rump_sys_*` entry points for `RUMP` entries |

Never edit the outputs by hand; edit the master and regenerate, and
commit both together.

**netbsd32** (32-bit programs on a 64-bit kernel) has its own master,
`sys/compat/netbsd32/syscalls.master`, **at the same numbers**: a
32-bit binary issues the same number as on a 32-bit kernel, and the
netbsd32 entry converts the arguments (`netbsd32_timespecp_t` and so
on) and calls the native implementation.  Its tables (`netbsd32_sysent.c`
and the rest) are generated the same way by `bsd.syscall.mk`.  A new
native call that 32-bit programs can reach needs its netbsd32 entry at
the same number, or 32-bit programs get `ENOSYS` there.

### Modular system calls

For a `MODULAR` entry the static table points at `sys_nomodule`
(`kern/kern_syscall.c`).  The first call finds the number in the
emulation's autoload list, loads the module (`ksem` here), and returns
`ERESTART`, so the call is reissued and reaches the real handler the
module installed with `syscall_establish()`.  If the module cannot be
loaded, the call fails like any unimplemented one: `sys_nosys`
(`kern/kern_stub.c`) posts `SIGSYS` and returns `ENOSYS`, which a
program sees if it ignores the signal.  When the module is built
into the kernel, it establishes its handlers at boot and the stub is
never seen.

### The libc stub

A system call reaches programs through libc.  `lib/libc/sys/Makefile.inc`
lists the calls (`ASM`, `WEAKASM`, `NOERR` lists) for which a stub
`<name>.S` is generated: it loads `SYS_<name>` and traps.  The
wrapper that programs call (`sem_clockwait` in librt) calls the stub
(`_ksem_clockwait`).  A manual page link for the stub goes in the same
file (`MLINKS`).

### A number is forever; calls are versioned instead

A statically linked program, or one that issues `syscall(2)`, carries
the number itself.  So a call's number keeps its meaning forever, even
when the interface must change.  NetBSD changes an interface by adding
a **new call at a new number** and moving the old one to compat:

- The new call's name carries the release it appeared in:
  `int|sys|100|dup3` at 505 is `sys___dup3100` in the kernel and
  `__dup3100` in libc; `<unistd.h>` declares `dup3()` with
  `__RENAME(__dup3100)`, so newly compiled programs bind to it.
- The old entry (454, plain `dup3`) becomes `COMPAT_100 MODULAR
  compat_100`: its handler lives in the `compat_100` module, which
  statically linked old binaries still reach.
- libc keeps the **old symbol** for dynamically linked old binaries:
  `lib/libc/compat/sys/compat_dup3.c` defines `dup3`, emulating the old
  behaviour on top of the new call, with a `__warn_references` telling
  anyone who links against it to include the header.

That is why `select` is `__select50`, `stat` is `__stat50`, and so on:
each suffix is a version step, and every older step stays reachable.

## sysconf and pathconf names

`sysconf(_SC_TIMEOUTS)` passes a number, defined in `<sys/unistd.h>`.
The `_SC_*` and `_PC_*` constants are as much ABI as system call
numbers: a program compiled with value 96 sends 96 to whatever libc it
runs with.  They too are allocated densely, the next free value for a
new name.  A libc that does not know a name returns -1 with `EINVAL`,
which a program must treat as "not supported"; so an old libc answers a
new program safely, but a number that meant something else would not.

Two mechanisms answer "is option X supported", and they must agree:

- **Option macros** in `<unistd.h>` (`_POSIX_TIMEOUTS`,
  `_POSIX_THREAD_PROCESS_SHARED`, ...) are the **compile-time
  promise**.  POSIX gives them three meanings: a positive value
  (`200809L`) means always supported; `-1` means never; `0` (or
  undefined) means "ask at run time".
- **sysconf** is the **run-time answer**, for the system the program
  actually runs on.

For options whose support is fixed (everything libc and the kernel
provide unconditionally), `lib/libc/gen/sysconf.c` returns the macro
itself, so the two cannot drift.  `tests/lib/libc/gen/t_sysconf.c`
checks every thread, lock and clock option: sysconf must succeed, and
for a macro that is not 0 it must return the macro's value.  A wrong
answer either way has a cost: a promise the system does not keep breaks
programs at run time, and an option denied that exists makes portable
programs (and configure scripts) take a slower or emulated path.

## Auxiliary vector tags

The `AT_*` tags of the [auxiliary vector](The-auxiliary-vector-and-CPU-features)
(`sys/sys/exec_elf.h`) are a third numbered space: the kernel writes
them into every new process, and the dynamic linker, libc and any
program calling `getauxval` match on them.  Unlike system calls they
are not dense.  NetBSD's historic tags are 0–13 and the
Solaris-compatible 2000 and up; `AT_HWCAP` (16) and `AT_HWCAP2` (26)
take Linux's numbers, so that the numbers and the bit layouts agree
with the system most portable code was written for.  The same rules
apply as for system calls: a tag never changes meaning, and readers
skip tags they do not know, which is what makes adding one safe.

## Shared library versions

Each library has `shlib_version`:

```
major=12
minor=225
```

The **major** is in the file name a binary records (`libc.so.12`), and
the dynamic linker loads any `libc.so.12.*`.  It changes only when
existing symbols change incompatibly, which NetBSD avoids with the same
renaming as system calls (`__RENAME` to a new symbol, the old one kept),
so libc has been major 12 for a long time.

The **minor** is bumped once for every change that **adds** symbols.
It promises: everything an older minor exported is still exported with
the same meaning, and programs built against this minor may use
symbols an older minor lacks (they fail to start on an older libc with
an undefined symbol, which is the honest failure).

**Checking the exported set.**  A library whose directory holds an
`.expsym` file (libpthread: `pthread_mi.expsym`, `pthread_md.expsym`,
`pthread_ras.expsym`, concatenated into `pthread.expsym`) has its
dynamic symbols compared on every build: `share/mk/bsd.lib.mk` writes
the actual list (`nm --dynamic --extern-only --defined-only`) to
`.actsym` and diffs it against the expected one (`.diffsym`), failing
the build with "actual symbols differ from expected symbols".  Adding
a function to such a library therefore means adding it to the
`.expsym` too, deliberately; a symbol leaking out by accident, or one
disappearing, stops the build.

**Set lists.**  Every installed shared library file is listed in the
set lists by its full version: `distrib/sets/lists/base/shl.mi`
(`./lib/libc.so.12.225`, `./usr/lib/librt.so.1.2`, ...) and its debug
file in `distrib/sets/lists/debug/shl.mi`.  A minor bump changes those
lines; the build's set check fails if they disagree with what was
installed.  Manual pages for library and system calls are listed in
`distrib/sets/lists/comp/mi` the same way.

## Checklist: adding a system call

1. Take the next free number in `sys/kern/syscalls.master` (and the same
   number in `sys/compat/netbsd32/syscalls.master` with a netbsd32
   wrapper, if 32-bit programs should have it); regenerate both sets of
   tables; add `RUMP` if rump kernels should offer it.
2. The handler, and `syscall_establish` in the module for a `MODULAR`
   call.
3. The libc stub in `lib/libc/sys/Makefile.inc`; the wrapper in the
   library that exports the function; the declaration under the right
   feature-test macro.
4. Bump the minor of every library that gained a symbol; update
   `.expsym` files and the set lists; add manual pages and their set
   entries.
5. If the feature completes a POSIX option, update the option macro
   and sysconf together, and let `t_sysconf` hold them to it.
6. Tests that fail on the old kernel (`SIGSYS`) and pass on the new.
7. If the call is a new libc function, update the configure results
   kept for vendored packages
   ([Working with upstreams](Working-with-upstreams#configure-results-kept-in-the-tree)).

## Source pointers

`sys/kern/syscalls.master`, `syscalls.conf`, `makesyscalls.sh`,
`kern_syscall.c` (`sys_nomodule`, `syscall_establish`);
`sys/compat/netbsd32/syscalls.master`, `share/mk/bsd.syscall.mk`;
`lib/libc/sys/Makefile.inc`; `lib/libc/compat/sys/` (old symbols);
`sys/sys/unistd.h`, `include/unistd.h`, `lib/libc/gen/sysconf.c`,
`tests/lib/libc/gen/t_sysconf.c`; `lib/*/shlib_version`,
`share/mk/bsd.lib.mk` (`LIB_EXPSYM`), `distrib/sets/lists/base/shl.mi`,
`distrib/sets/lists/debug/shl.mi`.
