*Part B8, chapter 6 (The kernel: the user boundary) · previous: [Core dumps and process inspection](Core-dumps-and-process-inspection) · [contents](Home) · next: [Security: kauth and secmodel](Security-kauth-and-secmodel)*

# Linux binary emulation

NetBSD runs unmodified Linux programs.  This is a different thing from
the [Linux compatibility layer](Linux-compatibility-layer) of Part D:
that one implements Linux's *in-kernel* API so Linux drivers compile
as NetBSD kernel code; this one, `sys/compat/linux`, implements
Linux's *system call* interface so Linux binaries run as NetBSD
processes.  This page explains how the kernel recognizes a Linux
binary, what it translates and what it does not, where the Linux user
space comes from, and why the emulation is never loaded behind the
administrator's back.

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
