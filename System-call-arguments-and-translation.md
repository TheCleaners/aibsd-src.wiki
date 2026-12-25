*Part B8, chapter 2 (The kernel: the user boundary) · previous: [System calls and other numbered ABIs](Numbered-ABI-spaces) · [contents](Home) · next: [exec and ELF loading](exec-and-ELF-loading)*

# System-call arguments and translation layers

One kernel serves three kinds of program: native ones, 32-bit programs
on a 64-bit kernel (netbsd32), and Linux programs.  The numbers they
use are in [System calls and other numbered ABIs](Numbered-ABI-spaces),
how a Linux program is recognized in
[Linux binary emulation](Linux-binary-emulation), and the 32-bit
libraries in [32-bit libraries on amd64](32-bit-libraries-on-amd64).
This chapter shows how arguments get from the program's registers into
the kernel, how results and errors get back, how the kernel reads and
writes user memory, and how the three kinds of program reach the same
code.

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

## From registers to an argument structure

`makesyscalls.sh` turns each line of `syscalls.master` into an entry of
the table (`struct sysent` in `sys/sys/systm.h`: `sy_narg`,
`sy_argsize`, `sy_flags`, `sy_call`) and a structure
`struct sys_xxx_args` in `sys/sys/syscallargs.h`.  Every member of that
structure is declared with `syscallarg(type)`: a union one `register_t`
wide, with the value at the low end on little-endian machines and at the
high end on big-endian ones, so that each argument fills exactly one
register-sized slot and `SCARG(uap, name)` reads it on either byte
order.  `check_syscall_args` makes the build fail if a structure is
larger than `SYS_MAXSYSARGS` (8) slots.

The handler (`syscall()` in `sys/arch/<arch>/`) only has to lay the
arguments out as such slots and pass a pointer to them:

- **amd64**: the first six arguments arrive in `%rdi`, `%rsi`, `%rdx`,
  `%r10`, `%r8`, `%r9`, which the trap frame stores next to each other
  (the libc stub copies `%rcx` to `%r10` because the `syscall`
  instruction overwrites `%rcx`).  When `sy_argsize` says there are
  more, they are copied in from the user stack into the room after them
  in the frame (`tf_arg6` on, `sys/arch/x86/x86/syscall.c`).  The
  structure is the trap frame itself.
- **i386**: all arguments are on the user stack, and `x86_copyargs()`
  copies `sy_argsize` bytes into a local array.
- **riscv, mips, aarch64**: the argument registers in the frame, as on
  amd64; mips's o32 convention has only four, and the handler copies
  the rest from the user stack behind them.  For a 32-bit program on a
  64-bit riscv or mips kernel the handler first widens each 32-bit
  register into a slot, sign-extending it, and joins two registers
  into one slot for each 64-bit argument.

**64-bit arguments on 32-bit machines.**  `off_t`, `dev_t`, `time_t`
and `quad_t` take two slots there.  32-bit calling conventions pass such
a value in an aligned register pair, so `syscalls.master` puts an
argument named `PAD` before it wherever it would otherwise start at an
odd slot: `lseek(int fd, int PAD, off_t offset, int whence)`.  With
`sysalign=1` in `syscalls.conf`, `makesyscalls.sh` refuses a line whose
64-bit argument needs a pad and has none.  libc passes 0 for it
(`lib/libc/sys/lseek.c` calls `__lseek(fd, 0, offset, whence)`).  The
generator also records which arguments are 64-bit (`SYCALL_ARGn_64`,
`SYCALL_NARGS64`), which the riscv, mips and hppa handlers use to
reassemble them.

`sy_invoke()` (`sys/sys/syscallvar.h`) runs ktrace(1) and DTrace's
entry hook when they are on, clears both result slots, calls the
function through `sy_call()` (which sets `l_sysent` for the duration),
and runs the exit hooks.

## Results and errors

A system call function returns 0 or an errno, and puts its results in
`retval[0]` and, for the few that have two, `retval[1]` (the parent's
ID from `getpid`, the parent mark from `fork`, the effective ID along
with `getuid` and `getgid`).  The handler hands them back:

| Outcome | x86 | aarch64 | riscv |
|---|---|---|---|
| success | `%rax`, `%rdx`; carry flag clear | `x0`, `x1`; C flag clear | `a0`, `a1`; return past the error jump |
| error | errno in `%rax`; carry flag set | errno in `x0`; C flag set | errno in `a0`; return onto the error jump |
| `ERESTART` | `%rip` moved back over the `syscall` instruction (its length was saved in `tf_err`) | PC moved back | PC moved back |
| `EJUSTRETURN` | frame left as the call set it (sigreturn, setcontext) | same | same |

libc's stubs (`lib/libc/arch/<arch>/SYS.h`) test the flag right after
the trap (`jc` on amd64) and branch to `__cerror`, which stores errno
and returns -1.  riscv has no flags register: each stub places a
two-instruction jump to `__cerror` after its `ecall`, and the kernel
returns either onto that jump or past it.  `ERESTART` makes the call
start again, which is how a call interrupted by a signal whose handler
has `SA_RESTART` resumes.  An emulation with its own errno numbers
translates the errno through `e_errno` before it is stored.

**Wide results.**  On a 32-bit machine a 64-bit result (`lseek`'s
`off_t`, marked `SYCALL_RET_64`) comes back in two registers.  On Alpha,
MIPS N64 and RISC-V, the calling convention keeps a 32-bit value
sign-extended in a 64-bit register, and compiled code relies on that
when it reloads such a value.  The handlers there sign-extend every
result that `makesyscalls.sh` did not mark `SYCALL_RET_WIDE` (`void *`,
`long`, `size_t`, `ssize_t` and the 64-bit types are wide); otherwise an
unsigned 32-bit result with the top bit set, such as a large `uid_t`,
would reach the program zero-extended.

## Reading and writing user memory

The kernel never dereferences a user pointer.  It uses copy(9):
`copyin()` and `copyout()` for blocks, `copyinstr()` and `copyoutstr()`
for strings, and ufetch(9) and ustore(9) for single aligned words.
`copyinstr()` copies up to `len` bytes including the NUL, reports the
count including the NUL in `*done`, and returns `ENAMETOOLONG` when no
NUL comes within `len`.

A copy checks that the user range does not wrap around and ends at or
below `VM_MAXUSER_ADDRESS`, and then touches the memory directly.  A page that is not there faults like
any user access, `uvm_fault()` brings it in (from swap or a file if need
be, so the copy can sleep), and the instruction is repeated.  Only when
the fault cannot be served does the trap handler look for a way back:
the copy routines' address ranges are listed in `onfault_table`
(`sys/arch/amd64/amd64/copy.S`), other code may set `pcb_onfault`, and
`onfault_handler()` and `onfault_restore()` (`sys/arch/amd64/amd64/trap.c`)
resume at the routine's fault label with `EFAULT` in the result
register.

```mermaid
flowchart TD
  %% level: 3. Parent: how one system call serves three kinds of program (above). Children: none.
  %% code: sys/arch/amd64/amd64/copy.S copyin, copy_fault, onfault_table; sys/arch/amd64/amd64/trap.c trap, onfault_handler, onfault_restore; sys/uvm/uvm_fault.c uvm_fault
  A["copyin(uaddr, kaddr, len)"] --> R{"uaddr + len at most VM_MAXUSER_ADDRESS, no wrap?"}
  R -- no --> E["return EFAULT"]
  R -- yes --> M["copy, touching user memory directly"]
  M --> F{"page fault?"}
  F -- no --> OK["return 0"]
  F -- yes --> NF{"LP_NOFAULT set (copyin_nofault)?"}
  NF -- yes --> E2["resume at copy_fault: EFAULT, nothing served"]
  NF -- no --> U["uvm_fault() on the process's map, may sleep"]
  U -- served --> M
  U -- "cannot be served" --> O["onfault_handler(): pcb_onfault or onfault_table"]
  O --> E3["onfault_restore(): resume at copy_fault with EFAULT"]
```

*Level 3 ([diagrams](Diagrams)).  What happens when a copy from user
memory meets a page that is not there?*  The fault is served like a
user fault and the copy goes on; only a fault that cannot be served
turns into `EFAULT`, through the table of copy routines.

`copyin_nofault()` and `copyout_nofault()` (aiBSD,
`sys/kern/subr_copy.c`) run the same `copyin()` or `copyout()` with
preemption off and `LP_NOFAULT` set on the thread; the trap handler
sees the mark and fails the copy at once instead of serving the
fault.  They are for callers that hold a spin mutex or must not
be switched away; a failure does not mean the address is bad, and the
caller drops what it holds and uses `copyin()` or `copyout()` instead.
A port provides them by defining `__HAVE_COPY_NOFAULT` (copy(9)).

User memory belongs to all threads of the process, and another thread
can change it between two reads.  A system call therefore copies a
structure in once and checks and uses the kernel copy.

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

## Rules

1. The common function takes kernel pointers only; `copyin()` and
   `copyout()` stay in the entries, or the translation layers cannot
   use it.
2. User memory is reached only through copy(9) and ufetch(9); a user
   pointer is never dereferenced.
3. A copy can sleep: no spin mutex held, never from interrupt context;
   the `_nofault` variants are for those places, with a fallback.
4. A structure is copied in once and the kernel copy is what gets
   checked and used.
5. A 64-bit argument in `syscalls.master` gets a `PAD` before it where
   `makesyscalls.sh` asks for one, and libc passes 0 there.
6. A function returns 0 or an errno and leaves results in `retval`;
   `ERESTART` and `EJUSTRETURN` only with the meanings above.

## Source pointers

- `sys/kern/kern_time.c`, `sys/kern/subr_time.c`: an example call and
  the time conversions.
- `sys/kern/makesyscalls.sh`, `sys/kern/syscalls.conf`,
  `sys/sys/syscallargs.h` (`syscallarg`), `sys/sys/systm.h`
  (`struct sysent`, `SYCALL_*`, `SCARG`), `sys/sys/syscallvar.h`
  (`sy_invoke`, `sy_call`).
- `sys/arch/x86/x86/syscall.c`, `sys/arch/riscv/riscv/syscall.c`,
  `sys/arch/aarch64/aarch64/syscall.c`: the handlers;
  `lib/libc/arch/<arch>/SYS.h`: the stubs.
- `sys/arch/amd64/amd64/copy.S`, `sys/arch/amd64/amd64/trap.c`
  (`onfault_handler`); copy(9), ufetch(9).
- `sys/compat/netbsd32/netbsd32.h`, `netbsd32_conv.h`,
  `netbsd32_ioctl.c`.
- `sys/compat/linux/common/`, `sys/compat/linux/arch/`,
  `sys/compat/linux32/`.
