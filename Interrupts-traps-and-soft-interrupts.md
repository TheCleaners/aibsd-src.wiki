*Part B2, chapter 2 (The kernel: execution) · previous: [Execution contexts and deferred work](Execution-contexts-and-deferred-work) · [contents](Home) · next: [Threads, processes and tasks](Threads-processes-and-tasks)*

# Interrupts, traps and soft interrupts

How the CPU leaves what it is doing: a **trap** is caused by the
running instruction (a page fault, a division by zero, a breakpoint),
an **interrupt** by a device or another CPU, and a **soft interrupt**
by the kernel itself, to run deferred work soon at a priority above
threads.  What code may do in each context, and the deferral
mechanisms built on them, is in
[Execution contexts and deferred work](Execution-contexts-and-deferred-work);
this chapter is the machinery underneath, on amd64 first, with the
differences on aarch64.

## Entry: the IDT and the trap frame

On x86 every entry goes through the **interrupt descriptor table**
(`sys/arch/x86/x86/idt.c`): 256 vectors, 0 to 31 for CPU exceptions,
the rest allocated to device interrupts, inter-processor interrupts
and the local APIC's own sources (timer, spurious).  Each vector points
at a small assembly stub (`sys/arch/amd64/amd64/vector.S`,
`locore.S`) that saves the registers in a `struct trapframe` on the
kernel stack (`INTRENTRY`), switches page tables and segment state if
the CPU came from user mode, and calls C.  System calls use the
`syscall` instruction rather than the IDT, but build the same frame
([System calls](Numbered-ABI-spaces)).

The vector number of a device interrupt is chosen by its IPL
(`idt_vec_alloc(..., APIC_LEVEL(level), ...)`): higher IPLs get higher
vectors, so the local APIC's own priority ordering agrees with the
kernel's.

## Traps

`trap()` (`sys/arch/amd64/amd64/trap.c`) switches on the trap type,
with `T_USER` added when the CPU was in user mode:

- **Page faults** (`T_PAGEFLT`) go to `uvm_fault()` with the map of
  the faulting address: the process's map for user addresses, the
  kernel map for kernel ones.  A fault UVM cannot resolve becomes
  `SIGSEGV` or `SIGBUS` for a user access; in the kernel it is fatal,
  unless the faulting instruction belongs to a copy routine, in which
  case the routine's fault handler returns `EFAULT`
  ([Kernel memory allocation](Kernel-memory-allocation#user-memory-copyin-and-copyout)).
- **Other user exceptions** become signals with a `siginfo` code:
  protection and segment faults `SIGSEGV`/`SIGBUS`, privileged and
  invalid instructions `SIGILL`, arithmetic `SIGFPE`, breakpoints and
  single steps `SIGTRAP`.  The process's emulation may translate them
  (`p_emul->e_trapsignal`, used by Linux emulation).
- **Kernel exceptions** other than handled faults end in `panic`, or
  in the debugger if one is configured.
- **ASTs** (`T_ASTFLT`): before returning to user mode the exit path
  checks the LWP's AST flag, set when a reschedule, a signal or
  profiling work is due (`aston()`), and calls `trap()` with
  `T_ASTFLT` to handle it in `userret()`.

## Device interrupts

A driver establishes a handler with an IPL and gets a cookie back
(`intr_establish_xname()` in `sys/arch/x86/x86/intr.c`; drivers call
it through their bus, `pci_intr_establish_xname()`).  The kernel keeps,
per CPU, an `intrsource` for each interrupt slot: the controller it
comes from (`struct pic`: i8259, I/O APIC, MSI, MSI-X), the pin, the
highest IPL of its handlers, an event counter, and the chain of
`intrhand`s sharing it.  Each source is bound to one CPU.

**Deferred masking.**  On x86, `spl` does not touch the interrupt
controller.  Raising the IPL (`splraise()`, `sys/arch/amd64/amd64/spl.S`)
only stores the new level in `ci_ilevel`.  When an interrupt arrives
the stub compares its source's IPL with `ci_ilevel`:

- **Higher**: the stub raises `ci_ilevel` to the source's level,
  enables interrupts, and calls each handler on the chain whose IPL is
  above the interrupted level; then it unmasks and acknowledges the
  source and leaves through `Xdoreti`.
- **Not higher**: it marks the source pending in `ci_ipending`, masks
  it at the controller (level-triggered sources would fire again at
  once), acknowledges and returns.

`spllower()` (and `splx()` to a lower level) checks `ci_ipending`
against the levels being unmasked (`ci_iunmask[]`); if something is
pending it runs the held interrupts through `Xspllower`, each via its
source's `Xrecurse` entry, before the level drops.  Level and pending
bits share one 64-bit word (`ci_istate`), updated with one
compare-and-swap.  Raising the IPL is thus a single store, which
matters because every spin mutex raises it.

**Handlers** return 1 if their device interrupted and 0 if not, by
convention, since several may share a line.  A source can be masked by
software (`intr_mask()`, counted in `is_mask_count`) while a thread
services the device.  Handlers at `IPL_VM` established without the MP-safe flag
(`known_mpsafe`, `PCI_INTR_MPSAFE` through `pci_intr_setattr()`) are
wrapped to run under the kernel lock; handlers at other levels are
taken as MP-safe.

**Distribution.**  intrctl(8) lists sources with their counts per CPU
and moves a source to another CPU (`intr_distribute()`, a cross-call to
both CPUs and a new vector on the target).  Counts are also in
`vmstat -i`.

## Inter-processor interrupts

One CPU asks another to do something by sending an IPI through the
local APIC.  amd64 has a few dedicated vectors: the TLB shootdown
vector (`LAPIC_TLB_VECTOR`), the debugger's, and one generic vector
whose handler (`x86_ipi_handler()`, `sys/arch/x86/x86/ipi.c`) looks at
a per-CPU bit set of requests: halt, AST, cross-call, FPU
synchronisation, MTRR and GDT updates, ACPI sleep, kernel preemption.
Machine-independent code uses them through cross-calls (xcall(9),
[Execution contexts](Execution-contexts-and-deferred-work#cross-calls)),
`cpu_need_resched()` and the TLB shootdown code in the pmap.

## Soft interrupts

`softint_establish(flags, func, arg)` (`sys/kern/kern_softint.c`,
softint(9)) registers a handler at one of four levels, in rising
priority `SOFTINT_CLOCK`, `SOFTINT_BIO`, `SOFTINT_NET`,
`SOFTINT_SERIAL`; `softint_schedule(cookie)` asks for it to run on the
current CPU soon.  The rules come from the design:

- **Per CPU.**  Each CPU has its own record of every handler and one
  thread per level, bound to the CPU.  A handler scheduled on a CPU
  runs on that CPU; `softint_schedule_cpu()` targets another.  The
  data structures need no locks, only a raised IPL.
- **Once per scheduling.**  Scheduling a handler that is already
  pending does nothing; it runs once, and must handle all the work
  that accumulated.
- **Fast soft interrupts.**  On ports with `__HAVE_FAST_SOFTINTS`
  (x86, aarch64, riscv, most ARM and others) each level is an interrupt source of
  its own with a pending bit, so a soft interrupt runs as soon as the
  IPL drops below its level, interrupting the current thread rather
  than waiting for the scheduler.  `Xsoftintr` switches to the
  softint's thread, borrowing the interrupted LWP's address space,
  and returns to the interrupted LWP when the handler finishes.  If
  the handler blocks on a lock, its thread becomes a normal thread
  and the interrupted one resumes; that is why a soft interrupt may
  take an adaptive mutex but must keep blocking short.
- Without fast soft interrupts the threads are scheduled like other
  high-priority threads, at the cost of a context switch and of
  waiting for the current thread to yield.

Callouts run from the `SOFTINT_CLOCK` softint, network protocol input
from `SOFTINT_NET` ones.

## aarch64

aarch64 takes every exception and interrupt through one vector table
per exception level (`sys/arch/aarch64/aarch64/vectors.S`); the
syndrome register says which exception it was, and `trap.c` decodes
it.  Interrupts come from the GIC (`sys/arch/arm/cortex/gicv3.c`,
`gic.c`) through the ARM interrupt framework (`sys/arch/arm/pic/pic.c`).
There `spl` does use hardware: the IPL is written to the GIC's
priority mask register, so masked interrupts stay at the controller;
the framework still records pending IPLs for interrupts it had to hold
and soft interrupts.  Kernel preemption is not enabled on aarch64: the
port does not define `__HAVE_PREEMPTION` ([Backlog](Backlog#netbsd-core-changes),
row 149).

## riscv

riscv enters the kernel through one trap vector (`stvec`, set in
`sys/arch/riscv/riscv/locore.S`); `scause` says whether it was an
exception or an interrupt, and which (`trap.c`).  Interrupts come in
three classes, each with an enable bit in the `sie` register: external
ones from the platform interrupt controller (PLIC, `riscv/dev/plic.c`),
the timer, and software interrupts, which carry inter-processor
interrupts sent through the SBI firmware.  The PLIC enables each
source for the CPU that establishes it, at autoconfiguration the boot
CPU, so device interrupts arrive there; a choice of CPU per interrupt
is [Backlog](Backlog#netbsd-core-changes) row 152.  `spl` is a table lookup
(`riscv/spl.S`, `ipl_sie_map`): `IPL_VM` masks external interrupts,
`IPL_SCHED` the timer too, `IPL_HIGH` software interrupts as well.

Soft interrupts are fast (`__HAVE_FAST_SOFTINTS`): a pending bit per
level in `ci_softints`, checked whenever `splx` lowers the IPL, and
`softint_deliver()` (`riscv/softint_machdep.c`) switches to the level's
thread with `cpu_fast_switchto()` (`cpu_switch.S`) on top of the
interrupted LWP.  What the switch has to get right:

- `softint_dispatch()` is given the interrupted LWP, which it returns
  to;
- the soft interrupt thread starts at the top of its own stack every
  time, not where it stopped when it last blocked;
- the handler runs with interrupts enabled, also when it is entered
  from the end of a hardware interrupt, and the interrupted LWP's
  state is restored afterwards, also when the handler blocked;
- when the handler blocks, the CPU's count of held spin mutexes is
  corrected to what `mi_switch()` expects;
- no user memory and no floating point are touched meanwhile.

Kernel preemption is not enabled on riscv yet: the port leaves
`__HAVE_PREEMPTION` undefined until `softint_deliver()` calls
`kpreempt()`.

## Rules

1. An interrupt handler runs at its IPL on a borrowed stack: no
   sleeping, no adaptive mutexes, only spin mutexes at or above its
   IPL, and no work longer than needed to quiet the device.
2. Share data between a handler and a thread with a spin mutex at the
   handler's IPL, or hand the work to a softint or workqueue.
3. Return 1 only when the device interrupted, 0 otherwise.
4. A soft interrupt handler drains everything pending; it may be
   scheduled once for many events.
5. Establish handlers MP-safe; a handler without the flag serializes
   on the kernel lock.

## Source pointers

- `sys/arch/amd64/amd64/vector.S` (`INTRSTUB`, IPI and softint stubs),
  `spl.S`, `locore.S`, `trap.c`
- `sys/arch/x86/x86/intr.c`, `idt.c`, `ipi.c`, `sys/arch/x86/include/intr.h`
- `sys/kern/kern_softint.c`, `sys/sys/intr.h`
- `sys/arch/aarch64/aarch64/vectors.S`, `trap.c`;
  `sys/arch/arm/pic/pic.c`, `sys/arch/arm/cortex/gicv3.c`
- spl(9), softint(9), intrctl(8), xcall(9)
