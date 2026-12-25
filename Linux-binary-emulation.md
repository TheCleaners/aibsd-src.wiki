*Part B8, chapter 7 (The kernel: the user boundary) · previous: [Core dumps and process inspection](Core-dumps-and-process-inspection) · [contents](Home) · next: [Security: kauth and secmodel](Security-kauth-and-secmodel)*

# Linux binary emulation

NetBSD runs unmodified Linux programs.  This is a different thing from
the [Linux compatibility layer](Linux-compatibility-layer) of Part D:
that one implements Linux's *in-kernel* API so Linux drivers compile
as NetBSD kernel code; this one, `sys/compat/linux`, implements
Linux's *system call* interface so Linux binaries run as NetBSD
processes.  This page explains how the kernel recognizes a Linux
binary, how one Linux system call runs, how threads, signals and
`ioctl`s are carried over, what is missing, where the Linux user space
comes from, why the emulation is never loaded behind the
administrator's back, and how to add a system call and test it.

## The division of labour

A Linux program talks to the kernel only through system calls, and to
everything else through its own libraries.  So the work splits
cleanly:

- **The kernel translates the system call interface.**  A process
  running a Linux binary has the `linux` emulation (`struct emul
  emul_linux` in `sys/compat/linux/common/linux_exec.c`), and its
  system calls go through Linux's table, generated from
  `sys/compat/linux/arch/<arch>/syscalls.master` with Linux's numbers
  (the same machinery as NetBSD's own table:
  [Numbered ABI spaces](Numbered-ABI-spaces#system-call-numbers)).
  Each entry is either a NetBSD system call whose arguments and
  results mean the same, or a `linux_sys_*` function that converts
  structures, flags and semantics.  The emulation also converts error
  numbers on the way out (`e_errno`), signal numbers and the signal
  frame (`linux_sendsig`, its own signal trampoline), the initial
  registers and stack (`linux_setregs`, the auxiliary vector), and
  thread creation (`clone` onto LWPs).
- **User space must be Linux's.**  The dynamic linker
  (`/lib64/ld-linux-x86-64.so.2`), glibc or musl, and every library a
  program loads are Linux binaries, run unchanged.  NetBSD's libc
  cannot stand in: its structures, symbol versions and system call
  numbers are NetBSD's.

A Linux binary therefore needs two things on the system: the
emulation in the kernel, and a Linux user space to link against.

## The emulation root: `/emul/linux`

A Linux binary asks for `/lib64/ld-linux-x86-64.so.2`, opens
`/etc/ld.so.cache` and `/lib64/libc.so.6`, and expects all of them to
be Linux's.  They cannot be NetBSD's files at the same paths.  So
each emulation has a root directory, `e_path`, for Linux
`/emul/linux`, where a Linux distribution's files are installed.

For a process of that emulation, path lookups try the emulation root
first: `namei()` with `TRYEMULROOT` (which the path system calls in
`vfs_syscalls.c` pass) starts an absolute path at the emulation root,
and if the lookup fails there, retries it from the real root
(`namei_tryemulroot()` in `sys/kern/vfs_lookup.c`).  So
`/lib64/libc.so.6` finds `/emul/linux/lib64/libc.so.6`, while
`/tmp/...` or a user's files, which the emulation root does not
have, are the system's own.  `..` at the emulation root leaves it, so
`/../etc/passwd` always names the real file.  Absolute symbolic links
inside the emulation root stay inside it.  A NetBSD process has no
emulation root, and its lookups are unaffected.

At exec, the interpreter named in the binary's `PT_INTERP` is looked
up the same way, under the emulation's root first
(`emul_find_interp()` in `sys/kern/subr_emul.c`).

A Linux program therefore runs on Linux's libraries throughout, 32-bit
ones included: a 32-bit Linux game loads its `libGL` and Mesa drivers
from the distribution's 32-bit library directories under `/emul/linux`,
never from NetBSD's own 32-bit libraries (`/usr/lib/i386`,
`/usr/X11R7/lib/i386`, built with `MKCOMPATX11`), which serve 32-bit
NetBSD programs.  Graphics under emulation thus needs a Linux Mesa in
the emulation root and the DRM ioctls in `compat_linux`
([Roadmap X2](Roadmap#phase-3--developer-platform-and-buses)).

A **statically linked** Linux binary has no interpreter and loads no
libraries, so it runs without an emulation root at all.  It still
sees `/emul/linux` first for the files it opens, if one exists.

## Recognizing a Linux binary

An ELF file does not reliably say which operating system it is for.
The kernel's ELF loader (`sys/kern/exec_elf.c`) offers the file to
each registered exec switch entry in priority order
([exec and ELF loading](exec-and-ELF-loading#the-exec-switch)); each has a probe
function.  NetBSD's own entry comes first (`EXECSW_PRIO_FIRST`) and
accepts only binaries with a NetBSD note.  The Linux entries
(`EXECSW_PRIO_ANY`) run `linux_elf{32,64}_probe()` in
`sys/compat/linux/common/linux_exec_elf32.c`, which accepts the file
if any of these holds, in order:

1. **The ELF header says so**: `EI_OSABI` is `ELFOSABI_LINUX`
   (`ELFOSABI_GNU`), or the bytes at `EI_ABIVERSION` spell `Linux`
   (an old branding convention).
2. **An ABI-tag note says so**: a `PT_NOTE` segment holding a `GNU`
   note of type `NT_GNU_ABI_TAG` whose OS word is 0, Linux.  glibc
   puts this note in every binary it links, static ones included.  A
   tag naming another OS rejects the file.
3. **The interpreter is Linux's**: `PT_INTERP` names
   `/lib/ld-linux*`, `/lib64/ld-linux*` (64-bit), `/lib/ld-musl-*` or
   `/lib/ld.so.*`.  Any other interpreter rejects the file.
4. **Heuristics, per architecture** (`linux_exec.h` of each
   `sys/compat/linux/arch/<arch>`), for binaries that carry none of
   the above: a `.gnu_debuglink` section (amd64, i386); a
   `.gopclntab` section with a `_rt0_<cpu>_linux` symbol, for
   statically linked Go programs (amd64, i386, arm, aarch64, powerpc);
   a `__libc_atexit` section (alpha, mips, powerpc); a `GCC:` comment
   signature (m68k, powerpc).

An accepted binary always gets an auxiliary vector
(`EXEC_FORCEAUX`), since Linux's dynamic linker and libc read it
even when the program is static.

## One system call, from trap to return

On amd64 a Linux program enters the kernel with the same `syscall`
instruction as a NetBSD one.  At exec the emulation's
`e_syscall_intern` hook (`linux_syscall_intern()`) points the process's
system call handler at `linux_syscall()`
(`sys/arch/amd64/amd64/linux_syscall.c`) instead of NetBSD's:

1. The number in `%rax` selects an entry of the emulation's table,
   `p->p_emul->e_sysent` (`linux_sysent[]`).
2. The six arguments are already next to each other in the trap frame
   (`%rdi`, `%rsi`, `%rdx`, `%r10`, `%r8`, `%r9`), which is the layout
   the generated argument structures expect, so nothing is copied.
3. ktrace(1) and DTrace see the call as for a native one
   (`trace_enter()`, `trace_exit()`), with the Linux names from
   `linux_syscalls.c`.
4. On success the result goes into `%rax`.  On failure the NetBSD errno
   is looked up in `native_to_linux_errno[]` (`linux_errno.c`), whose
   entries carry the sign the architecture's Linux ABI wants
   (`LINUX_SCERR_SIGN`, minus on amd64), so the program sees `-ENOENT`
   with Linux's number.  `ERESTART` backs `%rip` up over the
   instruction, and `EJUSTRETURN` (signal return) leaves the frame
   alone.

The table's entries come in three kinds, as written in
`syscalls.master`:

| Kind | Meaning | Example |
|---|---|---|
| `STD` | a `linux_sys_*` function converts and calls into the kernel | `linux_sys_clone`, `linux_sys_statx` |
| `NOARGS` | NetBSD's own function, because Linux's arguments and results mean the same | `sys_getrandom`, `sys___futex_set_robust_list` |
| `UNIMPL` | `linux_sys_nosys()`, which returns `ENOSYS` (never `SIGSYS`, which a Linux program does not expect) | `signalfd`, `io_uring_setup` |

`linux_sys_*` functions do three things in order: copy in Linux's
structure (types from `linux_types.h` and the per-machine headers),
translate values (`linux_to_native_*()` and `native_to_linux_*()` for
flags, signals, socket domains, clock IDs, times), and call the common
function the native system call uses (`do_futex()`,
`epoll_ctl_common()`, `fork1()`, `sys_memfd_create()`), never a copy of
it.  How the native entries are split into a thin system call and a
common function is in
[System call arguments and translation](System-call-arguments-and-translation#thin-entries-one-common-function).

## Processes, threads and futexes

A Linux process is a NetBSD process, and a Linux thread is an LWP in it.
`linux_sys_clone()` (`linux_sched.c`) splits on `CLONE_THREAD`:

- **Without it**, the call creates a process with `fork1()`: `CLONE_VM`
  becomes `FORK_SHAREVM`, `CLONE_FS` `FORK_SHARECWD`, `CLONE_FILES`
  `FORK_SHAREFILES`, `CLONE_SIGHAND` `FORK_SHARESIGS`, `CLONE_VFORK`
  `FORK_PPWAIT`, and the low byte names the signal the parent gets at
  the child's exit.  `CLONE_PID` and `CLONE_PTRACE` are refused.
- **With it**, `linux_clone_nptl()` creates an LWP in the same process
  (`lwp_create()`), sets its thread pointer from the `tls` argument
  (`CLONE_SETTLS`, `LINUX_LWP_SETPRIVATE`), stores its ID where
  `CLONE_PARENT_SETTID` and `CLONE_CHILD_SETTID` ask, remembers the
  `CLONE_CHILD_CLEARTID` address, and starts it.  clone3(2) takes the
  same path from a structure.

**IDs.**  gettid(2) returns the LWP ID.  NetBSD allocates LWP IDs from
the same table as process IDs (`proc_alloc_lwpid()` in
`sys/kern/kern_proc.c`): the first LWP of a process takes the process's
own ID and every other LWP gets an ID unique in the system.  That is
exactly Linux's rule for thread IDs, so tkill(2) and tgkill(2) find
the process from the thread ID (`proc_find_lwpid()`) and signal that LWP.
exit_group(2) is NetBSD's exit(2), which ends every LWP, and Linux's
exit(2), which ends only the calling thread, is `lwp_exit()`.

**Futexes.**  `linux_do_futex()` calls the native `do_futex()`
([Futexes](Futexes)) with `FUTEX_PRIVATE_FLAG` removed: NetBSD keeps
private and shared futexes apart, while Linux programs may mix the two
kinds of operation on one word, so every Linux futex is keyed as a
shared one.  Robust lists are NetBSD's own calls (`NOARGS`).  Per-LWP
emulation state is `struct linux_emuldata` (`linux_emuldata.h`): the
`CLONE_CHILD_SETTID` and `CLONE_CHILD_CLEARTID` addresses and the
personality.

```mermaid
sequenceDiagram
  %% level: 3. Parent: how one system call serves three kinds of program (System call arguments and translation). Children: none.
  %% code: sys/compat/linux/common/linux_sched.c linux_sys_clone, linux_clone_nptl, linux_sys_set_tid_address; linux_exec.c linux_e_lwp_exit; linux_misc.c linux_do_futex; sys/kern/sys_futex.c do_futex
  participant P as creating thread
  participant K as kernel, compat_linux
  participant C as new thread
  participant J as joining thread
  P->>K: clone(CLONE_THREAD, SETTLS, PARENT_SETTID, CHILD_CLEARTID, stack, ptid, tls, ctid)
  K->>K: lwp_create() in the same process, ID from the PID table
  K->>P: the new ID stored at ptid
  K->>K: thread pointer set from tls, ctid kept in linux_emuldata
  K->>C: lwp_start(), runs on the given stack
  K-->>P: clone returns the new ID
  J->>K: futex(ctid, FUTEX_WAIT, ID) while the word is not 0
  C->>K: the thread exits
  K->>K: linux_e_lwp_exit() stores 0 at ctid
  K->>J: futex(ctid, FUTEX_WAKE), the joiner sees 0 and returns
```

*Level 3 ([diagrams](Diagrams)).  How does a Linux thread's ID reach
its creator, and how does a joiner learn that the thread has ended?*
The kernel writes the ID before clone(2) returns and clears it, then
wakes the futex on it, when the LWP exits; glibc's `pthread_join` waits
on that word.

## Signals

Linux numbers signals differently from NetBSD past the first few, and
per machine; `linux_to_native_signo[]` and `native_to_linux_signo[]`
(`linux_signo.c`, `arch/<arch>/linux_sigarray.c`) translate both ways,
and `linux_sigaction.c`, `linux_signal.c` convert `sigaction`, masks
and `siginfo`.  Delivery uses the emulation's own frame:
`linux_sendsig()` (`arch/amd64/linux_machdep.c`) builds a Linux
`rt_sigframe` (siginfo and ucontext) on the user stack or the
alternate stack, with the return address set to the restorer that the
program's libc passed with `SA_RESTORER`; the restorer calls
rt_sigreturn(2), and `linux_sys_rt_sigreturn()` loads the registers
back from the frame.  A CPU exception becomes the signal Linux sends
for that exception vector (`linux_trapsignal()`,
`sys/arch/x86/x86/linux_trap.c`), and `native_to_linux_siginfo()`
translates the `si_code` when the frame is built.

## ioctls

`linux_sys_ioctl()` (`linux_ioctl.c`) dispatches on the command's group
byte: terminals (`'t'`, `'T'`, `'f'`, with Linux's `termios`), sockets
(0x89), CD-ROM, tape, disk and floppy ioctls, SCSI generic, OSS sound,
timerfd, and the rest to the machine's `linux_machdepioctl()`.  A
command no handler takes (`EPASSTHROUGH`) returns `EINVAL`.

DRM (`'d'`) and video4linux2 (`'V'`) commands pass through to the
native ioctl with one change: the direction bits are swapped, because
Linux's `_IOC_WRITE` sits where NetBSD's `IOC_OUT` is and `_IOC_READ`
where `IOC_IN` is.  The structures are DRM's and V4L2's own, the same
in both kernels, so no conversion is needed.  This is the path a Linux
Mesa under `/emul/linux` takes to NetBSD's DRM drivers; its device
discovery through `/sys` has no counterpart yet (below).

## Event interfaces

epoll(2), eventfd(2), timerfd(2) and memfd_create(2) exist natively,
and the Linux entries convert their structures and flags and call the
native code (`epoll_ctl_common()`, `sys_epoll_pwait()`,
`sys_memfd_create()`).  inotify(7) is implemented in the emulation
(`linux_inotify.c`) on a private kqueue: each watch is an
`EVFILT_VNODE` filter, and vnode events are turned into inotify
records, kept in the order they happened.

## What a Linux program finds

- **`/proc`**: procfs mounted with `-o linux` (at `/emul/linux/proc`,
  as compat_linux(8) shows) adds `cpuinfo`, `meminfo`, `stat`,
  `loadavg`, `uptime`, `version`, `mounts`, `devices`, per-process
  `stat`, `statm`, `maps`, `limits` and `task`, and `sys/fs/mqueue` and
  `sysvipc` (`sys/miscfs/procfs/procfs_linux.c`).
- **`/sys`**: there is none.
- **uname(2)**: the release is `emul.linux.kern.osrelease` (6.3.10 by
  default) and the version `emul.linux.kern.osversion`; both can be set
  with sysctl(8) for programs that check them (`linux_sysctl.c`).
- **Sockets**: Linux's address families are translated
  (`linux_socket.c`); an `AF_INET6` socket starts with `IPV6_V6ONLY`
  off, as on Linux.  `AF_NETLINK` maps to NetBSD's routing socket only
  in name: a raw netlink socket is refused with `ENOTSUP`.

## What is missing

- System calls: of the roughly 360 numbers Linux uses on amd64, about
  120 are `UNIMPL` (the table also fills the numbers 335 to 423, which
  Linux leaves unused on that machine).  Among them are signalfd,
  splice and vmsplice, membarrier, rseq, io_uring, the pidfd calls,
  openat2, futex_waitv, seccomp, and the namespace calls unshare and
  setns, which wait for NetBSD's own namespaces ([Roadmap](Roadmap) X1
  on K12).
- No vDSO: the auxiliary vector carries no `AT_SYSINFO_EHDR`, so a
  Linux libc makes a real system call for every clock_gettime(2) and
  gettimeofday(2).
- No netlink, so programs that read interfaces and addresses through
  it, glibc's `getifaddrs()` among them, get an error.
- No `/sys`, which Mesa's and libdrm's device discovery and many other
  libraries read.

FreeBSD's emulation (`sys/compat/linux`, `sys/amd64/linux`) shows what
the far side of several of these gaps looks like: a Linux vDSO with its own
`clock_gettime` (`sys/amd64/linux/linux_vdso_gtod.c`), linprocfs and
linsysfs (`sys/compat/linprocfs`, `sys/compat/linsysfs`), Linux netlink
on FreeBSD's own netlink(4) (`linux_netlink.c`), and its own futex
code (`linux_futex.c`).  Its amd64 table leaves about 80 calls out (19
`UNIMPL` entries and 62 stubs in `linux_dummy.c` that return `ENOSYS`),
unshare and setns among them.

## Not loaded on demand

When `execve` finds no exec switch entry that accepts a file, the
kernel autoloads the exec modules that might (`exec_autoload()` in
`sys/kern/kern_exec.c`): the ELF and script loaders, `compat_netbsd32`,
and the other emulations.  `compat_linux` and `compat_linux32` are in
that list only inside `#if 0`.  Executing an arbitrary file must not
pull a large system call translation layer into the kernel: the Linux
emulation is a wide attack surface (hundreds of system calls and
`ioctl`s, each converting user-supplied structures), and whether a
system exposes it is the administrator's choice.  It is made
explicitly: `options COMPAT_LINUX` in the kernel configuration, or
`modload compat_linux` (and `compat_linux32` for 32-bit Linux
binaries on a 64-bit kernel), for example from
`/etc/modules.conf` at boot.

Once present, the emulation can be switched off and on without
unloading: `sysctl -w emul.linux.enabled=0` removes its exec switch
entries (`linux_sysctl_enable()` in `linux_mod.c`), so new Linux
binaries are refused; `1` adds them back.  It is on when the module
loads.

## Adding a system call

1. **The table.**  Add the entry to
   `sys/compat/linux/arch/<arch>/syscalls.master` at Linux's number for
   that machine; amd64 and i386 have their own numbering, aarch64 uses
   Linux's generic table.  Prefer `NOARGS` and a native function when
   the arguments match exactly.
2. **Regenerate.**  `make` in that directory runs
   `sys/kern/makesyscalls.sh` with `syscalls.conf` (through
   `bsd.syscall.mk`) and rewrites `linux_syscall.h`,
   `linux_syscallargs.h`, `linux_sysent.c`, `linux_syscalls.c` and
   `linux_systrace_args.c`; they are committed with the change.
3. **The function**, in `sys/compat/linux/common/` when all machines
   share it, under `arch/<arch>/` when the structure differs per
   machine.  Convert at the boundary and call the native common code;
   a missing native piece is added natively first.
4. **The other tables.**  The same call for the other machines that
   have it, and for 32-bit Linux programs on a 64-bit kernel in
   `sys/compat/linux32/arch/<arch>/syscalls.master`, where pointers and
   `long` are 32 bits and the structures need their own conversion.
5. **A test** in `tests/compat/linux` (below).

## Testing

`tests/compat/linux` builds its helpers with NetBSD's compiler as
static programs without the C start-up files (`-nostartfiles -static`),
makes Linux system calls directly through a small stub
(`arch/x86_64/h_syscall.c`, which turns a negative return into
`errno`), and then rewrites the ELF header's OS ABI to Linux with
`elfedit --output-osabi Linux`, so the probe above accepts them.  The
shell tests skip themselves unless `compat_linux` is loaded
(`h_common.sh`); they run on amd64 only and cover inotify.  A new
system call gets a helper of the same kind.

## Rules

1. Convert at the boundary and call the native common function; logic
   that a native call also needs goes into the native kernel first.
2. Every value that crosses has a translation: errno on the way out,
   signals, flags, socket domains, clock IDs; numbers are never assumed
   equal because they happen to be.
3. A missing call stays `UNIMPL` and returns `ENOSYS`, so that Linux
   libraries take their fallback paths.
4. A change to a `syscalls.master` is committed together with the files
   generated from it, for every machine and for `linux32` where Linux has
   the call.
5. The emulation stays off until the administrator loads it.

## Source pointers

`sys/compat/linux/common/linux_exec.c` (`emul_linux`, the exec, fork
and exit hooks), `linux_exec_elf32.c` (the probe and its signatures;
`linux_exec_elf64.c` builds it for 64-bit), `linux_mod.c` (the exec
switch entries, `emul.linux.enabled`), `linux_sysctl.c`;
`sys/compat/linux/arch/<arch>/` (`syscalls.master`, `linux_exec.h`,
machine-dependent signal and register code); `sys/compat/linux32/`
(32-bit binaries on 64-bit kernels); `sys/kern/exec_elf.c`
(`netbsd_elf_signature()`, the probe loop), `sys/kern/kern_exec.c`
(`exec_autoload()`, exec switch priorities), `sys/kern/subr_emul.c`
(`emul_find_interp()`), `sys/kern/vfs_lookup.c`
(`namei_tryemulroot()`, `..` at the emulation root);
`sys/modules/compat_linux`, `sys/modules/compat_linux32`.
`sys/arch/amd64/amd64/linux_syscall.c` (the system call path),
`sys/compat/linux/common/linux_errno.c`, `linux_sched.c` (clone,
threads, IDs), `linux_misc.c` (futex, epoll, eventfd, memfd),
`linux_signo.c`, `linux_sigaction.c`, `linux_signal.c`,
`arch/amd64/linux_machdep.c` (`linux_sendsig`, `linux_sys_rt_sigreturn`),
`linux_ioctl.c`, `linux_inotify.c`, `linux_socket.c`, `linux_emuldata.h`;
`sys/miscfs/procfs/procfs_linux.c`; `sys/kern/kern_proc.c`
(`proc_alloc_lwpid`); `tests/compat/linux/`.
