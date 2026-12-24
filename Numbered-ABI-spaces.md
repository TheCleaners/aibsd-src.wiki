*Part B8, chapter 1 (The kernel: the user boundary) · previous: [Random numbers](Random-numbers) · [contents](Home) · next: [System-call arguments and translation layers](System-call-arguments-and-translation)*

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

An old symbol must behave like the current function in every respect,
not only in its arguments, so it is written **on top of the current
libc function**, never as its own system call.  The reason is that
other libraries interpose on the current names: libpthread replaces
`sigsuspend`, `sigtimedwait`, `read` and the other blocking calls with
wrappers that make them **cancellation points**.  An old entry that
traps into the kernel directly skips the wrapper, and a thread blocked
in it cannot be cancelled.  So the old `sigtimedwait` (with the
pre-5.0 `struct timespec50`) converts its timeout and calls the
current `sigtimedwait`, and the old `sigsuspend` (with a 32-bit
signal mask) is one C function, `lib/libc/compat/sys/compat_sigsuspend.c`,
that widens the mask as the kernel's own compat code does and calls the
current one; it replaces an assembly stub per port that made the old
system call.  `tests/lib/libpthread/t_compat_cancel.c` cancels threads
blocked in the old entry points.

### Stricter rules for new binaries (aiBSD)

Some POSIX rules cannot be applied to every program at once: an old
static binary carries libc's code of its day, which may rely on the
leniency the rule removes, and cannot be relinked; and a kernel
installed before the userland it runs must not break that userland.
So when exec loads a program, the version in its NetBSD note decides
whether it gets the POSIX rules the kernel used to relax, and `fork`
passes the choice on, as FreeBSD gates behaviour on a binary's
`osreldate`:

1. **The version.**  `crt0` records `__NetBSD_Version__`
   (`<sys/param.h>`) in the program's NetBSD ELF note
   ([ELF notes the kernel reads](The-dynamic-linker#elf-notes-the-kernel-reads)),
   and exec reads it into the exec package as `ep_osversion`.  A
   program of another emulation has no NetBSD note, so its version is
   0.
2. **The first strict version.**  `<sys/exec.h>` names the first
   version that gets the strict rules (`POSIX_STRICT_VERSION`,
   1199001700, for 11.99.17).  Introducing a rule bumps
   `__NetBSD_Version__`, so every program built from then on carries
   a version at or above it.
3. **A process flag.**  At exec the kernel compares `ep_osversion`
   with that version and sets or clears `PK_POSIXSTRICT` in `p_flag`;
   `fork` passes the flag on, and the next exec decides afresh.  The
   system calls test the flag, not the version.

`tests/kernel/t_posixstrict` runs a helper twice, once as built and
once as a copy whose note is rewritten to claim 11.0, and checks every
gated rule (`mmap`, `select`, `poll`) each way.  The rules gated so far:

**`mmap` flags.**  `mmap(2)` needs exactly one of
`MAP_SHARED` and `MAP_PRIVATE`, and fails with `EINVAL` otherwise.
Both together were always refused; neither was taken as private, and
libc and libpthread relied on that (the initial TLS block, the rune
tables, the thread-specific data arena), so every older static binary
makes such a call.  Programs whose note records 11.99.17 or
later get the POSIX rule; older binaries and other emulations keep the
leniency.  The rule belongs to the process, so every shared library the
program loads runs under it: a library that passes neither flag fails
with `EINVAL` inside a program built for 11.99.17 or later, however old
the library, until it is rebuilt.  There is no leniency per library.

**`poll` descriptor count.**  `poll(2)` fails with `EINVAL` when
`nfds` is above `{OPEN_MAX}`, the soft `RLIMIT_NOFILE` that
`sysconf(_SC_OPEN_MAX)` reports, as on Linux
(`sys/kern/sys_select.c`).  Older binaries keep the old bound, the hard
limit plus 1000, so that a kernel installed before userland does not
break sandboxes that lower the descriptor limit and then poll.  A
sandbox that keeps a pollable descriptor therefore sets its limit to at
least the number it polls: the pre-authentication child of sshd
(`sshd-auth`) lowers `RLIMIT_NOFILE` to 1, not 0, with descriptor 0
already on `/dev/null`, so no new descriptor can be allocated, and it
checks that descriptor 0 is open.

**`select` descriptor count.**  `select(2)` and `pselect(2)` fail with
`EINVAL` when `nfds` is above `FD_SETSIZE` (1024).  Older binaries keep
the old bound, the descriptor limit plus some slack, which served
programs that defined a larger `FD_SETSIZE` or allocated sets to size.
A program that waits on descriptors at or above `FD_SETSIZE` uses
`poll(2)` or `kqueue(2)`.

`FD_SETSIZE` itself is a compile-time size, so raising it changes only
programs built afterwards.  The one base interface that takes an
`fd_set` by pointer and reads it up to `FD_SETSIZE` is
`svc_getreqset(3)`: its exported symbol reads 256 descriptors, the size
existing callers pass, and `<rpc/svc.h>` turns new calls into
`svc_getreqset2(set, FD_SETSIZE)`.  The legacy `svc_fdset` global stays
at 256.  `t_rpc:getreqset_old_size` places a 256-descriptor set right
before an inaccessible page, so the call faults if the symbol reads
more.  A third-party library that takes an `fd_set` from programs
reads the size it was built with, so it is rebuilt together with the
programs that use it: an older program run against a newly built copy
passes a 256-descriptor set that the library reads as 1024.  The
opposite mix is harmless, since an older library reads only the first
256 descriptors of a new program's set.  In the base system and the X
tree, `svc_getreqset` is the only library interface of this kind.

Bumping `__NetBSD_Version__` also changes the kernel's release, and
with it the module directory, `/stand/<arch>/<version>/modules`
([Booting and kernel modules](Booting-and-kernel-modules)): a kernel
built after the bump loads its modules from the new directory, so
kernel and modules are installed together.

#### What the gate costs and where it stops

The cost is one comparison at exec and one bit tested in the system
call that enforces a rule; nothing is looked up per call, and the
version is not kept after exec.  What the gate can do is bounded by
what it decides on, one process's own requests:

- **Only rules about the caller's own request can be gated.**  A rule
  whose effect another process or a file system sees applies to every
  program at once: whether one process may signal another, what a
  rename does to a directory, the times stored in an inode.  A
  strict and a lenient process meet there, and the kernel cannot
  answer each by its own version.
- **One boundary.**  A single flag says "built at or after
  `POSIX_STRICT_VERSION`".  Every rule gated by it applies to every
  program whose note carries that version, including programs built at
  that version before the rule was added.  A rule introduced once
  programs of the version are in use needs a version of its own: a
  later constant and its own test of `ep_osversion`, or a second flag.
- **The program decides for its libraries.**  A library runs under the
  choice of the program that loaded it, so a library built before a
  rule fails in a new program until it is rebuilt.
- **Sizes compiled into code are not the kernel's to version.**
  `FD_SETSIZE` changes only programs compiled afterwards; where a
  library reads a caller's set, compatibility comes from the library's
  symbols (`svc_getreqset` and `svc_getreqset2`), not from the gate.
- **Programs without the note** (other emulations, which have no
  NetBSD note) are always lenient.

#### Adding a gated rule

1. Enforce the rule where the system call checks its arguments, under
   `(p->p_flag & PK_POSIXSTRICT) != 0`, and keep the old behaviour in
   the other branch, unchanged.
2. If programs already carry the current version and the rule must not
   reach them, bump `__NetBSD_Version__` and give the rule its own
   version, as the second point above describes.
3. Fix the base system's own callers that rely on the leniency, so that
   rebuilt programs keep working (libc's start-up code for `mmap`,
   `sshd-auth`'s sandbox for `poll`, `routed` for `select`).
4. Add the rule to `tests/kernel/h_posixstrict.c`, so that
   `t_posixstrict` checks it both for the program as built and for the
   copy whose note claims an old version, and document the error in
   the system call's manual page.
5. List it among the gated rules here and in
   [Differences from NetBSD](Differences-from-NetBSD).

## sysconf and pathconf names

`sysconf(_SC_TIMEOUTS)` passes a number, defined in `<sys/unistd.h>`.
The `_SC_*` and `_PC_*` constants are as much ABI as system call
numbers: a program compiled with value 96 sends 96 to whatever libc it
runs with.  NetBSD allocates them densely, the next free value for a
new name.  A libc that does not know a name returns -1 with `EINVAL`,
which a program must treat as "not supported"; so an old libc answers a
new program safely, but a number that meant something else would not.

### Local numbers from 3001 (aiBSD)

Some numbered spaces are shared with NetBSD but not reserved by it:
the `fcntl(2)` commands, the `sysconf`, `pathconf` and `confstr` names.
NetBSD's next addition takes the next free value, so a name added
here at that value would, after a merge, mean two things: a program
built here would ask a NetBSD-numbered kernel or libc something else,
and a merge would have to renumber one of them.  The rule: **numbers
added in such a space start at 3001**, far above NetBSD's values,
which grow from below.  Programs use the names, so the gap costs
nothing.  The blocks in use:

| Space | Header | Local block |
|---|---|---|
| `fcntl` commands (`F_DUPFD_QUERY`, `F_OFD_*`, `F_GETOWN_EX`, `F_SETOWN_EX`) | `<sys/fcntl.h>` | 3001–3006 |
| `_PC_*` | `<sys/unistd.h>` | 3001–3010 |
| `_SC_*` | `<sys/unistd.h>` | 3001–3027 |
| `_CS_*` | `<sys/unistd.h>` | 3001–3032 |

A new name takes the next value in its block.  System call numbers
follow the same rule with a lower boundary: the tables hold 1024
entries, 507 to 767 stay unused for NetBSD to grow into, and calls
added here start at 768 (`_ksem_clockwait` 768, `shm_open` 773,
`shm_unlink` 774, in both `syscalls.master` files).
`makesyscalls.sh` accepts a line `first-last UNIMPL` for such a range,
so the master files need no placeholder per number.

Two mechanisms answer "is option X supported", and they must agree:

- **Option macros** in `<unistd.h>` (`_POSIX_TIMEOUTS`,
  `_POSIX_THREAD_PROCESS_SHARED`, ...) are the **compile-time
  promise**.  POSIX gives them three meanings: a positive value
  (`200809L`) means always supported; `-1` means never; `0` means
  "ask at run time".  An undefined macro also means "ask", which is why
  every option is defined, the unsupported ones as `-1`: a program can
  then skip the code at compile time.
- **sysconf** is the **run-time answer**, for the system the program
  actually runs on.  For an option whose macro is 0 it must answer
  either the version (`200112L`) or -1: 0 is not an answer it may give.

For options whose support is fixed (everything libc and the kernel
provide unconditionally), `lib/libc/gen/sysconf.c` returns the macro
itself, so the two cannot drift.  One option depends on how the
kernel is configured, so its macro is 0 and sysconf tests what a
program would use:

- `_SC_IPV6`: whether the kernel has IPv6, seen as the presence of its
  sysctl tree (`net.inet6.ip6`).

`_SC_SHARED_MEMORY_OBJECTS` is fixed (aiBSD): shared memory objects
live in the kernel ([Shared memory objects](Shared-memory-objects)),
so `shm_open(2)` needs no mount and the macro is `200112L`.

The same rule applies to the options not provided (device control,
sporadic servers, typed memory, the X/Open real-time groups, ...):
macro and sysconf both say -1.  The XSI options also answer -1 as long
as the system does not claim the XSI option group as a whole.

`pathconf(2)` answers per file, and some names follow from others and
are answered for every file system in `vn_pathconf()`
(`sys/kern/vfs_vnops.c`) before the file system's own `VOP_PATHCONF`:

- `_PC_ASYNC_IO` is 1 on every file, `_PC_PRIO_IO` -1.
- The transfer hints come from the mount's block sizes, for regular
  files and directories: `_PC_ALLOC_SIZE_MIN` is the fragment size (the
  unit of allocation), `_PC_REC_MIN_XFER_SIZE` and
  `_PC_REC_INCR_XFER_SIZE` the preferred I/O size, `_PC_REC_XFER_ALIGN`
  the larger of the fragment and the page size, and
  `_PC_REC_MAX_XFER_SIZE` -1 (no limit).  The sizes come from the
  mount's cached statistics; a file system that fills those only when
  asked (puffs, whose server answers `statvfs` in user space, as
  libp2k does for rump file systems) is asked once with
  `VFS_STATVFS`.  `tests/fs/vfs/t_vfsops.c` (`tstatvfs`) checks that
  every file system, puffs ones included, reports nonzero sizes.

`_PC_TIMESTAMP_RESOLUTION`, the granularity of a file's timestamps in
nanoseconds, only the file system knows:

| Answer | File systems |
|---|---|
| 1 (nanoseconds) | ffs, lfs, tmpfs, zfs, rumpfs, kernfs, procfs, ptyfs, fdesc; NFSv3, whose times carry nanoseconds |
| 1000 (microseconds) | udf; NFSv2, whose times carry microseconds |
| 1 or 10^9, per inode | ext2fs: only inodes large enough for the extra time fields keep nanoseconds |
| 10^9 (seconds) | cd9660 |
| `EINVAL` | the rest; msdosfs because its access time is a date without a time, so no single resolution is true |

A file system that cannot state a resolution fails rather than guess
([Backlog](Backlog#netbsd-core-changes) 118 lists those left).
`tests/fs/vfs/t_vnops.c` (`pathconf_names`) checks the pathconf names on
every file system.  `tests/lib/libc/gen/t_sysconf.c` checks the
run-time answers against `shm_open` and `socket(AF_INET6)`, and every
thread, lock and clock option: sysconf must succeed, and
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

1. Take the next free number from 768 on in
   `sys/kern/syscalls.master` (and the same number in
   `sys/compat/netbsd32/syscalls.master` with a netbsd32 wrapper, if
   32-bit programs should have it); regenerate both sets of tables;
   add `RUMP` if rump kernels should offer it.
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
