*Part B1, chapter 1 (The kernel: architecture) · previous: [Kernel programming basics](Kernel-programming-basics) · [contents](Home) · next: [Execution contexts and deferred work](Execution-contexts-and-deferred-work)*

# Architecture overview

*Status: todo — scope and source pointers only.*

A short narrative of the whole kernel before the subsystem chapters:
what runs in kernel space and what in user space, how traps and
interrupts move the CPU between them, and the life of one system call
from the `syscall` instruction through the system-call table, the
VFS or socket layer, a driver and back through `userret`.  Each step
names the chapter that explains it, so the narrative doubles as a map
of Part B.

Until it is written: [How control enters the kernel](Kernel-programming-basics#how-control-enters-the-kernel)
and [System calls and other numbered ABIs](Numbered-ABI-spaces).

## Source pointers

- `sys/arch/amd64/amd64/locore.S` (the `syscall` entry and return),
  `sys/arch/amd64/amd64/trap.c`, `sys/arch/x86/x86/syscall.c`
- `sys/kern/syscalls.master` and the generated `init_sysent.c`
- `sys/sys/userret.h` (what happens on the way back to user mode)
- `sys/kern/init_main.c` (the order in which subsystems start)
