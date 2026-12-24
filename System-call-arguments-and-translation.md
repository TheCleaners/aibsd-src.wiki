*Part B8, chapter 2 (The kernel: the user boundary) · previous: [System calls and other numbered ABIs](Numbered-ABI-spaces) · [contents](Home) · next: [exec and ELF loading](exec-and-ELF-loading)*

# System-call arguments and translation layers

One kernel serves three kinds of program: native ones, 32-bit programs
on a 64-bit kernel (netbsd32), and Linux programs.  The numbers they
use are in [System calls and other numbered ABIs](Numbered-ABI-spaces),
how a Linux program is recognized in
[Linux binary emulation](Linux-binary-emulation), and the 32-bit
libraries in [32-bit libraries on amd64](32-bit-libraries-on-amd64).
This chapter shows how their arguments reach the same code.

## Thin entries, one common function

A system call is split into a thin entry (`sys_xxx`) that copies its
arguments in, and a common function (`do_sys_xxx`, `xxx1`) that takes
kernel pointers.  A translation layer supplies another entry for the
same common function: `netbsd32_xxx` or `linux_sys_xxx`.  The trap
handler picks the table from the process's emulation (`p_emul`,
`e_sysent`).  The rule for new calls follows: never call `copyin` in
the common part, or the layers cannot use it.

```mermaid
flowchart TD
  %% level: 2. Parent: the level 1 map (Diagrams). Children: none.
  %% read: sys/kern/kern_time.c sys___nanosleep50, nanosleep1; sys/compat/netbsd32/netbsd32_time.c netbsd32___nanosleep50; sys/compat/linux/common/linux_time.c linux_sys_nanosleep
  P["trap: p_emul picks the table e_sysent"]
  N["sys___nanosleep50"]
  T["netbsd32___nanosleep50"]
  U["linux_sys_nanosleep"]
  N1["copyin struct timespec"]
  T1["copyin struct netbsd32_timespec, netbsd32_to_timespec"]
  U1["copyin struct linux_timespec, linux_to_native_timespec"]
  D["nanosleep1: kernel pointers only"]
  P -- "emul_netbsd" --> N --> N1 --> D
  P -- "emul_netbsd32" --> T --> T1 --> D
  P -- "emul_linux" --> U --> U1 --> D
```

*Level 2 ([diagrams](Diagrams)).  How does one system call serve three
kinds of program?*  Only the middle row differs; on the way back each
entry converts the remaining time into its own layout and copies it
out.  `nanosleep` stands for most calls.

## netbsd32

The structures of `sys/compat/netbsd32` are the native ones with
pointers, `long` and similar types narrowed (`struct netbsd32_iovec`,
`struct netbsd32_timespec`, ...).  Pointers are widened by
`NETBSD32PTR64`, arguments fetched with `SCARG_P32` and the
`NETBSD32TO64_UAP` macros, and `netbsd32_conv.h` holds the converters in
both directions.  The layer has its own system-call table and signal
delivery, and an exec switch entry per format
(`netbsd32_exec_elf32.c` for 32-bit ELF, with the common ELF loader
compiled for 32-bit objects).

**ioctl** is the hard part: a command number contains the size of its
argument, so a 32-bit program's number differs from the native one
wherever the argument holds a pointer or a `long`.
`netbsd32_ioctl()` maps each such command it knows and converts its
structure; other commands go to the file's ioctl as they are, which is
right for those whose argument has the same layout in both.

## Linux

`sys/compat/linux` must change *values* as well as layouts: errno
numbers (`native_to_linux_errno[]`), signal numbers, open and mmap
flags, socket domains, by tables and small functions named
`linux_to_native_*`, `native_to_linux_*`, `linux_to_bsd_*` and
`bsd_to_linux_*`.  The common part serves all machines; `arch/*` holds
what Linux defines per machine.  `linux32` combines both translations.

## Times

A time argument becomes either ticks (`ts2timo()`) or a deadline in
nanoseconds of uptime (`ts2deadline()`, `sys/kern/subr_time.c`), after
the range of `tv_nsec` is checked.  A deadline more than 2^33 seconds
away is cut there, and whoever waits until then simply waits again.

## Source pointers

- `sys/kern/kern_time.c`, `sys/kern/subr_time.c`: an example call and
  the time conversions.
- `sys/compat/netbsd32/netbsd32.h`, `netbsd32_conv.h`,
  `netbsd32_ioctl.c`.
- `sys/compat/linux/common/`, `sys/compat/linux/arch/`,
  `sys/compat/linux32/`.
