*Part B1, chapter 1 (The kernel: architecture) · previous: [Kernel programming basics](Kernel-programming-basics) · [contents](Home) · next: [Execution contexts and deferred work](Execution-contexts-and-deferred-work)*

# Architecture overview

This chapter is the way into Part B.  It draws the whole kernel once,
then follows one system call, `read(2)` on a file whose data is not yet
in memory, from the instruction that leaves user space to the disk and
back.  Every step hands off to the chapter that explains it in full;
the point here is the shape, and why each piece sits where it does.
It builds on [Kernel programming basics](Kernel-programming-basics),
whose [How control enters the kernel](Kernel-programming-basics#how-control-enters-the-kernel)
lists the four ways in; this chapter walks through them.

## The picture

### One program, entered from outside

A machine has several CPUs sharing one physical memory and a set of
devices.  The kernel is one program, linked once, that owns all of
them.  It does not run beside user programs as a peer; it is mapped
into every address space and runs only when something enters it:

- a **system call**, a deliberate trap from a user program;
- an **exception**, a fault the CPU raises while running an
  instruction (a page fault, a division by zero, a breakpoint);
- an **interrupt**, a signal from a device or from another CPU,
  which arrives between any two instructions.

Each entry switches the CPU from **user mode** to **supervisor mode**
(ring 3 to ring 0 on x86, EL0 to EL1 on aarch64).  In supervisor mode
the CPU may touch the page tables, the interrupt controller and device
registers, and may read and write memory that user mode may not.  The
switch happens only at entry points the kernel has registered with the
CPU (the system-call target and the interrupt and exception vectors),
so user code can ask the kernel for things but cannot run kernel code
of its own choosing.  That is the whole protection boundary: everything
else follows from "user code enters only at the kernel's doors".

### Two halves of every address space

Every address space has two halves.  The lower half belongs to the
process: on amd64, addresses up to `VM_MAXUSER_ADDRESS`, just under
`0x00007f8000000000` (`sys/arch/amd64/include/vmparam.h`).  The upper
half belongs to the kernel and is the same in every process: when the
pmap builds a new top-level page table it copies the kernel's slots
into it (`pmap_pdp_init()` in `sys/arch/x86/x86/pmap.c`, the `memcpy`
of `PDIR_SLOT_KERN` onwards).  Kernel mappings are marked
supervisor-only, so user mode faults if it touches them.  Because the
kernel is already mapped, entering it needs no change of address space,
and kernel code can reach the current process's memory directly, with
care (`copyin`, `copyout`).

Two refinements change the picture without changing the idea.  On
Intel CPUs vulnerable to Meltdown, **SVS** (`options SVS`,
`sys/arch/x86/x86/svs.c`) unmaps most of the kernel half while user
code runs and maps it back at entry, because speculative reads could
otherwise leak supervisor-only pages.  On aarch64 the two halves are
two translation tables with two base registers: `TTBR0_EL1` for the
user half, switched per process, and `TTBR1_EL1` for the kernel half,
never switched.  The details are in
[Page tables, TLBs and memory types](Page-tables-TLBs-and-memory-types);
how UVM fills the user half is in [Virtual memory](Virtual-memory).

### What the kernel owns, and its main objects

The kernel shares out four things: **CPU time**, **memory**,
**devices** and **names** (paths, descriptors, process IDs, network
addresses).  A handful of structures represent them, and nearly every
chapter in Part B is about one of them:

| Object | Header | What it is | Chapter |
|---|---|---|---|
| `struct proc` | `sys/sys/proc.h` | a process: address space (`p_vmspace`), open files (`p_fd`), credentials, its emulation (`p_emul`), its LWPs | [Threads, processes and tasks](Threads-processes-and-tasks) |
| `struct lwp` | `sys/sys/lwp.h` | a thread the scheduler runs: its CPU (`l_cpu`), state (`l_stat`), kernel stack and PCB (`l_addr`), its process (`l_proc`) | [Threads, processes and tasks](Threads-processes-and-tasks), [Time, timers and scheduling](Time-timers-and-scheduling#the-scheduler) |
| `struct vmspace` | `sys/uvm/uvm_extern.h` | an address space: a `vm_map` of entries and the pmap (page tables) beneath it | [Virtual memory](Virtual-memory) |
| `struct file` | `sys/sys/file.h` | an open file: offset, flags, and an operations vector (`f_ops`) | [Files, descriptors and device nodes](Files-descriptors-and-device-nodes) |
| `struct vnode` | `sys/sys/vnode.h` | a file system object: its operations (`v_op`), its pages (`v_uobj`), its mount | [VFS, vnodes and namei](VFS-vnodes-and-namei) |
| a driver's softc | the driver | one device instance's state, reached with `device_private()` | [Devices and drivers](Devices-and-drivers) |
| `struct cpu_info` | `sys/arch/*/include/cpu.h` | one CPU: the LWP it runs (`ci_curlwp`), its scheduler state, its interrupt level; MI fields in `struct cpu_data` (`sys/sys/cpu_data.h`) | [Execution contexts](Execution-contexts-and-deferred-work#walking-the-cpus) |

### The layers

```
  user programs          sh   cc   firefox   ...        (user mode)
  ---------------------- libc stubs: syscall / svc ------------------
  system-call layer      MD entry -> syscall() -> sysent[] -> sys_*()
                         descriptors -> struct file -> fileops
  -------------------------------------------------------------------
  subsystems             VFS          network        UVM       ...
                         vnodes       sockets        maps
                         UBC, bufs    protocols      pages
                         FFS, NFS     ifnet          pmap (MI part)
  -------------------------------------------------------------------
  drivers                autoconf, bus_space, bus_dma, interrupts
                         ld, nvme, wm, xhci, amdgpu ...
  -------------------------------------------------------------------
  MD layer               trap and interrupt entry, context switch,
                         pmap, copyin/copyout, spl, clocks
  ---------------------- hardware -----------------------------------
                         CPUs, MMU, interrupt controller, devices
```

Calls go down; completions come back up as interrupts.  The layers are
not strict: UVM calls into the VFS to fill file pages, the VFS calls
UVM to cache them, and a driver may be called from either.

### Machine-independent and machine-dependent code

The design principle that shapes the tree is the split between
**machine-independent** (MI) and **machine-dependent** (MD) code.  The
MI kernel, which is most of it, is written once in portable C against a
small set of MD interfaces; each port supplies those interfaces for its
CPU and platform.  The interfaces are narrow and named: the pmap (page
tables), `cpu_switchto()` (context switch), `copyin`/`copyout`, the
spl functions (interrupt masking), the trap and interrupt entry code,
`bus_space` and `bus_dma` (device access), and a few more.

That is why the tree looks as it does: `sys/kern` (processes,
scheduling, synchronization, the VFS in `vfs_*.c`), `sys/uvm`, `sys/net*`,
`sys/dev` and the file systems are MI, and `sys/arch/<port>` holds the
MD half, with shared families factored out (`sys/arch/x86` for amd64
and i386, `sys/arch/aarch64` and `sys/arch/arm` under `evbarm`).  It
is also why NetBSD runs on dozens of ports: a new port writes the MD
half and inherits the rest.  The cost is that MI code cannot assume
what a port provides, which is why so many features are switched by
`__HAVE_*` macros, and why an aiBSD change that needs a new MD hook
must give every port something, even if only a fallback.  The
[walk on aarch64](#the-same-walk-on-aarch64) below shows the split
working.

## The life of a read(2) on amd64

The program calls `read(fd, buf, n)` on a regular file on an FFS file
system, on a GPT partition of an NVMe disk.  None of the file's pages
are in memory.

### 1. The library stub and the syscall instruction

`read` in libc is a small assembly stub generated from
`lib/libc/sys/Makefile.inc` (`read` is in `WEAKASM`: the stub is
`_sys_read`, and `read` is a weak alias, which libpthread overrides
with a wrapper that makes `read` a cancellation point,
`lib/libpthread/pthread_cancelstub.c`).  The stub
(`SYSTRAP` in `lib/libc/arch/x86_64/SYS.h`) loads the system-call
number into `%eax`, copies `%rcx` into `%r10`, and executes `syscall`.
The arguments are already in registers by the C calling convention;
only the fourth moves, because `syscall` overwrites `%rcx` with the
return address.  On return, the carry flag says whether `%rax` holds a
result or an errno.  [System calls and other numbered ABIs](Numbered-ABI-spaces#the-libc-stub)
has the stubs and the numbering rules.

### 2. Entry: from user mode to a kernel stack

`syscall` is the fastest way into the kernel because it does almost
nothing: it loads the kernel's code segment and the target address
from model-specific registers, saves the user `%rip` in `%rcx` and
`%rflags` in `%r11`, masks flags, and jumps.  It does not switch
stacks.  The kernel set those registers once per CPU at start-up:
`MSR_LSTAR` holds the entry address `Xsyscall` (or `Xsyscall_svs`
with SVS) and `MSR_SFMASK` the flags to clear, among them the
interrupt flag, so the entry starts with interrupts off
(`cpu_init_msrs()` in `sys/arch/x86/x86/cpu.c`).

The entry code is the `SYSCALL_ENTRY` macro in
`sys/arch/amd64/amd64/locore.S`.  Its first instruction is `swapgs`,
which swaps the user `%gs` base for the kernel's, giving access to the
per-CPU `cpu_info`.  From there it finds the current LWP's kernel
stack (`PCB_RSP0`), builds a **trapframe** on it that looks exactly
like the frame an interrupt would push (user `%ss`, `%rsp`, `%rflags`,
`%cs`, `%rip`), records the instruction's size (2) in `tf_err` so the
call can be restarted, saves the general registers, applies the
speculation mitigations (`IBRS_ENTER`, `SVS_ENTER`), and jumps to
`handle_syscall`.  `handle_syscall` turns interrupts back on, counts
the call, stores the frame pointer in the LWP (`l_md.md_regs`) and
calls the process's `md_syscall` hook, which is `syscall()`.

Every LWP has its own kernel stack, so a system call that sleeps
keeps its whole call chain on that stack while other LWPs run on the
same CPU.  The trapframe at the stack's base is the user's register
state; the kernel reads arguments from it and writes results into it.
Faking an interrupt frame lets the system-call return share the
interrupt return path when it must (below).

### 3. Dispatch: the system-call table

`syscall()` in `sys/arch/x86/x86/syscall.c` masks the number in
`%rax` to the table size and indexes `p->p_emul->e_sysent`.  The table
is the process's **emulation**: NetBSD binaries get `sysent[]`
(`emul_netbsd` in `sys/kern/kern_exec.c`), Linux binaries get Linux's
table ([Linux binary emulation](Linux-binary-emulation)), and both are
generated from a `syscalls.master` by `makesyscalls.sh`
(`sys/kern/init_sysent.c`).  On amd64 the arguments are not copied at
all: the first six registers sit next to each other in the trapframe,
and `syscall()` passes a pointer to `tf_rdi` as the argument
structure; only calls with more than six arguments copy the rest from
the user stack.  `sy_invoke()` (`sys/sys/syscallvar.h`) handles
tracing (ktrace, DTrace's systrace) and calls `sys_read()`.

The handler returns 0 or an errno.  `syscall()` writes `rval[0]` and
`rval[1]` into `%rax` and `%rdx` and clears the carry flag, or writes
the errno and sets it.  `ERESTART` backs `%rip` up by `tf_err` so the
`syscall` instruction runs again; `EJUSTRETURN` leaves the frame
alone.  There is no per-call kernel lock: every system call runs
without the [kernel lock](Locks-and-synchronization#the-kernel-lock)
and takes the locks it needs.

### 4. Descriptors: everything is a file

`sys_read()` (`sys/kern/sys_generic.c`) turns the descriptor into a
`struct file` with `fd_getfile()`, which also takes a reference so the
file cannot be closed underneath the call, checks `FREAD`, and calls
`dofileread()`.  That builds a **uio**, the kernel's description of a
transfer: one iovec (the user buffer and length), the direction, the
offset, and the address space the buffer lives in
(`auio.uio_vmspace`).  Then it calls through the file's operations
vector: `fp->f_ops->fo_read`.

This indirection is the "everything is a file" design: a descriptor
may name a vnode, a socket, a pipe, a kqueue, an eventfd or a DRM
device, and the system-call layer neither knows nor cares.  For a
regular file `f_ops` is `vnops` (`sys/kern/vfs_vnops.c`), whose
`fo_read` is `vn_read()`.
[Files, descriptors and device nodes](Files-descriptors-and-device-nodes#the-open-file)
covers descriptors, the operations vectors and device nodes.

### 5. The VFS: a vnode operation

`vn_read()` translates the file's flags into I/O flags (non-blocking,
synchronous, direct I/O, the `posix_fadvise` advice), locks the vnode,
sets the uio's offset from the file, and calls `VOP_READ()`.  A plain
`read` updates the file offset, so it takes the vnode lock
**exclusively**; `pread`, which does not, takes it shared.  Concurrent
`read` calls on one open file therefore run one at a time, which is
what keeps their offsets consistent.

`VOP_READ()` is generated (`sys/kern/vnode_if.c`, from
`vnode_if.src`): it checks the lock, calls `vop_pre()`, which takes
the kernel lock only for file systems not marked `IMNT_MPSAFE` (FFS is
marked), and calls through the vnode's operations vector, `v_op`.  For
FFS that is `ffs_read()`, the `READ` of `sys/ufs/ufs/ufs_readwrite.c`,
which `ffs_vnops.c` includes with FFS's names.  The vnode-operations
vector does for file systems what `f_ops` does for descriptors, and
it is what lets NFS, tmpfs, FFS and a dozen others sit under the same
system calls.  [VFS, vnodes and namei](VFS-vnodes-and-namei) is the
chapter for this layer.

### 6. The page cache: UBC

`ffs_read()` does not read blocks.  It checks the offset against the
file size and loops calling `ubc_uiomove()`, which copies between the
file's pages and the uio.  File data lives in the **page cache**: the
vnode is a UVM object (`v_uobj`), and its pages are the cache, shared
with every `mmap` of the file.  [Block I/O and caches](Block-I-O-and-caches#file-data-lives-in-the-page-cache-ubc)
explains why file data and metadata live in two different caches.

`ubc_uiomove()` (`sys/uvm/uvm_bio.c`) has two ways to reach the pages,
and which one amd64 uses matters for the rest of the walk:

- **Through a window, by faulting (the default).**  `ubc_alloc()`
  picks a 64 KiB window of kernel virtual address space
  (`ubc_winsize`), associates it with the file and offset, and returns
  its address *without* mapping any pages.  `uiomove()` then copies
  from the window, the first touch page-faults, and the fault handler
  fills the window.
- **Through the direct map.**  amd64 and aarch64 map all physical
  memory at a fixed kernel address (`PMAP_DIRECT`), so with
  `UBC_USE_PMAP_DIRECT` `ubc_uiomove_direct()` could get the pages
  with `pgo_get` from `ubc_alloc_direct()` and copy from their direct
  addresses, without a window or a fault.  The code is compiled in on
  amd64 but off by default: `ubc_direct` is `false` ("disabled by
  default until the kinks are worked out"; sysctl `vm.ubc_direct`),
  and it is never used for files that are also `mmap`ed.  The only
  path that takes it by default is a write that overwrites whole pages
  (`UBC_FAULTBUSY`).

So on amd64, as on every port, a read goes through the window and the
fault.

### 7. A page fault inside the kernel

`uiomove()` (`sys/kern/subr_copy.c`) sees a user-space uio and calls
`copyout()`.  Its source is the window; the first load from it finds no
mapping, and the CPU raises a page fault (vector 14) in supervisor
mode.  The fault enters through the exception vectors, builds a
trapframe like the one above, and calls `trap()`
(`sys/arch/amd64/amd64/trap.c`).  For a kernel-mode fault, `trap()`
refuses faults from interrupt context and the SMEP and SMAP cases (the
kernel executing or touching user memory where it should not), then
joins the user page-fault path at `pagefltcommon`: since the address is
above `VM_MIN_KERNEL_ADDRESS`, the map is `kernel_map`, and it calls
`uvm_fault()`.

`uvm_fault()` finds the map entry for the address.  The UBC windows are
one entry of `kernel_map` whose object is `ubc_object`, and that
object's pager has a `pgo_fault` method, so the generic fault code
hands the whole fault to it (`uvm_fault_internal()` in
`sys/uvm/uvm_fault.c`).  `ubc_fault()` works out which file and offset
the window stands for, write-locks the file's object, and asks the
file's pager for the pages from there to the end of the window:
`pgo_get` is `uvn_get()` (`sys/uvm/uvm_vnode.c`), which calls
`VOP_GETPAGES()`, which for FFS is `genfs_getpages()`.  When the pages
come back it enters them all into the window, so the copy faults once
per window, not once per page, and a later read of the same window
may find the mapping still cached and not fault at all.

Faulting is the design, not an accident: it lets `uiomove()` be the
same simple copy whether the data is resident or not, and keeps the
decision of what to read and how much (read-ahead, clustering) in the
pager.  [Virtual memory](Virtual-memory#faults) and
[UVM internals](UVM-internals#faults-and-mappings) cover faults;
[Debugging the kernel](Debugging-the-kernel#faults-double-faults-and-nmis)
covers the faults that are not served.

### 8. From pages to a disk request

`genfs_getpages()` (`sys/miscfs/genfs/genfs_io.c`) finds which of the
pages are missing, allocates them busy, and calls
`genfs_getpages_read()`.  That maps the pages into kernel space
(`uvm_pagermapin()`), makes one **struct buf** for the whole range
(`getiobuf()`), and for each run of contiguous disk blocks asks the
file system where the data lives (`VOP_BMAP()`, `ufs_bmap()` for FFS,
which reads indirect blocks from the buffer cache if needed), then
issues a nested buf for the run with `VOP_STRATEGY()` on the device
vnode.  [Block I/O and caches](Block-I-O-and-caches#nested-bufs) has
the nested bufs and the strategy interface.

The device vnode here is the GPT wedge, `dk(4)`.  Its strategy routine
(`dkstrategy()` in `sys/dev/dkwedge/dk.c`) adds the partition's offset
(`b_rawblkno`) and passes a new buf to the parent disk with
`VOP_STRATEGY()`; the parent's vnode is a special file, whose
`spec_strategy()` calls `bdev_strategy()` (`sys/kern/subr_devsw.c`),
which looks up the driver's `bdevsw` and calls its `d_strategy`.  For
an NVMe namespace the driver is `ld(4)`: `ldstrategy()` hands the buf
to the common disk code (`dk_strategy()` in `sys/dev/dksubr.c`),
which queues it on the disk's bufq and starts it through
`ld_diskstart()` and `ld_nvme_start()`, and `nvme_ns_dobio()`
(`sys/dev/ic/nvme.c`) loads the buffer into a DMA map
(`bus_dma`), writes a command into the namespace's submission queue
and rings the queue's doorbell register.  The disk now reads on its own
and writes the data into memory by DMA.
[Disks, partitions and wedges](Disks-partitions-and-wedges),
[Devices and drivers](Devices-and-drivers) and
[Memory and DMA](Memory-and-DMA) take these steps apart.

Each layer only adds what it knows (the file system the block map, the
wedge its offset, the driver its command format), and they all speak
`struct buf` and a strategy routine.  That uniform interface is why
vnd(4), cgd(4) and RAIDframe can stack under and over each other.

### 9. Sleeping

Back in `genfs_getpages_read()`, the request is issued and the LWP has
nothing to do until it completes, so it calls `biowait()` on the parent
buf (`sys/kern/vfs_bio.c`), which waits on the buf's condition
variable: `cv_wait()` → `sleepq_block()` (`sys/kern/kern_sleepq.c`).
The LWP is put on a sleep queue
([LWPs, their locks and sleep queues](LWPs-their-locks-and-sleep-queues#5-wait-channels-and-sleep-queues)),
marked sleeping, and gives up the CPU
with `mi_switch()` (`sys/kern/kern_synch.c`), which picks the next LWP
to run (`nextlwp()`, the scheduler's `sched_nextlwp()`) and switches
to it with the MD `cpu_switchto()` (`locore.S`).  The sleeping LWP's
whole state, from the user registers in the trapframe to the half-done
fault in `ubc_fault()`, stays on its kernel stack.

If nothing else is runnable, the CPU runs its idle LWP: `idle_loop()`
(`sys/kern/kern_idle.c`) calls `cpu_idle()`, which on x86 is `mwait`
on the CPU's `ci_want_resched` word, or `hlt`.  An idle CPU also stops
its clock tick **(aiBSD)**.  Sleep queues, wake-ups, the scheduler and
tickless idle are in
[Time, timers and scheduling](Time-timers-and-scheduling#sleeping-with-a-timeout).

### 10. The interrupt

When the disk has written the data, it posts a completion entry and
raises an MSI-X interrupt.  The CPU that takes it is in some
arbitrary state (running another LWP in user or kernel mode, or idle)
and enters through the vector the kernel allocated for the queue: the
`INTRSTUB` code in `sys/arch/amd64/amd64/vector.S`.  The stub checks
the CPU's current interrupt priority level; if the interrupt is masked
it marks it pending and returns, otherwise it raises the level to the
handler's (`IPL_BIO`, an alias of `IPL_VM`), enables interrupts and
calls the handler.

The NVMe handler (`nvme_intr_msi()`) does almost nothing: it schedules
the queue's **soft interrupt** and returns.  Hard interrupt handlers
run with part of the machine masked, cannot sleep and cannot take most
locks, so drivers keep them short and do the work in a softint, a
thread-like context that runs as soon as the CPU's level drops
(`softint_schedule()` in `sys/kern/kern_softint.c`; on x86 it borrows
the interrupted LWP's CPU without a full context switch).  The softint,
`nvme_softintr_msi()`, walks the completion queue (`nvme_q_complete()`)
and calls each command's done routine, which leads through
`ld_nvme_biodone()`, `lddone()` and `dk_done()` to `biodone()` on the
wedge's buf; its `b_iodone` completes the nested buf, whose
`nestiobuf_iodone()` counts the bytes into the parent, and when the
parent is complete `biodone()` wakes the waiter with
`cv_broadcast()`.  Had `biodone()` been called from a hard interrupt,
it would itself have deferred the work to a softint.

The wake-up (`sleepq_remove()`) makes the LWP runnable, picks a CPU for
it (`sched_takecpu()`), puts it on that CPU's run queue and asks the
CPU to reschedule (`sched_resched_lwp()`, `cpu_need_resched()`).  An
idle CPU in `mwait` wakes when its `ci_want_resched` is written; one in
`hlt` needs an inter-processor interrupt.
[Execution contexts and deferred work](Execution-contexts-and-deferred-work#out-of-an-interrupt-handler)
explains what each context may do; how interrupts are established and
masked is in [Interrupts, traps and soft interrupts](Interrupts-traps-and-soft-interrupts#device-interrupts).

### 11. Back up the stack

The LWP runs again inside `biowait()`.  `genfs_getpages_read()` unmaps
its temporary mapping and returns the pages, `ubc_fault()` enters them
into the window, and `uvm_fault()` returns 0.  `trap()` returns, the
fault's `iretq` restarts the faulting instruction inside `copyout()`,
and the copy proceeds.

The copy has a second way to fault: the *destination* is the user's
buffer, which may itself be unmapped (never touched, or paged out).
That fault is a normal user page fault on the process's map, served by
UVM on its behalf.  If the address is invalid, `uvm_fault()` fails and
`trap()` does not panic: `copyout()`'s instructions lie in a range
listed in `onfault_table` (`sys/arch/amd64/amd64/copy.S`), so
`trap()` resumes at `copy_fault`, and `copyout()` returns `EFAULT`.
This is the one kind of kernel fault that is expected, and the reason
all access to user memory goes through these functions;
[Kernel memory allocation](Kernel-memory-allocation#user-memory-copyin-and-copyout)
has the rules.

`ubc_uiomove()` releases the window, `ffs_read()` loops until the uio
is satisfied or the file ends and updates the access time,
`vn_read()` advances the file offset and unlocks the vnode,
`dofileread()` records the byte count in `*retval` and drops the file
reference, and `syscall()` puts the count in `%rax`.

### 12. The way out

Before returning, `syscall()` calls `userret()`
(`sys/arch/amd64/include/userret.h`), which calls the MI
`mi_userret()` (`sys/sys/userret.h`).  It checks the things that
must not leak to user space (the kernel lock, held locks, passive
references, disabled preemption) and, if the CPU wants a reschedule or
the LWP has `LW_USERRET` work, calls `lwp_userret()`
(`sys/kern/kern_lwp.c`).  That is where **user preemption** happens
(`preempt_point()`) and where **signals** are delivered: `issignal()`
picks a pending signal and `postsig()` acts on it, and if the program
has a handler, `sendsig()` rewrites the trapframe so that the return
"to user space" lands in the handler, with the interrupted state saved
on the user stack.  [Signals and stack unwinding](Signals-and-stack-unwinding#delivering-a-signal-on-x86_64)
follows that path.

Back in `handle_syscall`, interrupts go off, and the code checks once
more for an AST (asynchronous system trap: work posted by another CPU
or an interrupt since `userret()` ran) or a pending pmap switch; if
there is one it handles it (`trap()` with `T_ASTFLT`, which calls
`userret()` again) and checks again, so nothing posted in between is
lost.  Then `syscall_sysret` restores the registers, undoes the
mitigations, `swapgs` back to the user `%gs`, and `sysretq` loads
`%rip` and `%rflags` from `%rcx` and `%r11` and drops to user mode.
LWPs that need a full frame restored (a 32-bit process, or one whose
segment registers changed) leave through `iretq` instead.  The libc
stub sees the carry flag clear and returns the count.

### What the walk shows

Of the dozen steps, three are machine-dependent (entry, fault entry,
exit) and two are device-specific (the NVMe command and its
interrupt).  Everything else is MI code that runs unchanged on every
port.  Three ideas carry the design: **indirection through operation
vectors** (`sysent`, `f_ops`, `v_op`, `pgo_*`, `bdevsw`), so each layer
can be replaced; **one request type per layer boundary** (uio above
the VFS, pages inside UVM, `struct buf` below it); and **sleeping on a
per-LWP kernel stack**, so a request can wait anywhere in the stack
while the CPU does other work.

## Other ways in

**Page faults from user mode** enter like the kernel fault above, with
`T_USER` set: `trap()` picks the process's map and calls
`uvm_fault()`, which fills the page from the file, from swap or with
zeros, or breaks a copy-on-write share.  A fault UVM cannot serve
becomes `SIGSEGV` or `SIGBUS`.  See [Virtual memory](Virtual-memory#faults).

**Device interrupts** enter as in step 10, on whichever CPU the
interrupt is routed to, and run at the level the driver asked for;
handlers not marked MP-safe are wrapped to take the kernel lock
(`intr_biglock_wrapper()` in `sys/arch/x86/x86/intr.c`).  See
[Execution contexts and deferred work](Execution-contexts-and-deferred-work#execution-contexts).

**Inter-processor interrupts** are how one CPU asks another to act:
reschedule, run a cross-call (xcall(9)), shoot down TLB entries after a
page-table change, stop for the debugger.  On x86 they are vectors of
the local APIC (`sys/arch/amd64/amd64/vector.S`, `sys/arch/x86/x86/ipi.c`).
TLB shootdowns are in
[Page tables, TLBs and memory types](Page-tables-TLBs-and-memory-types#the-tlb-and-why-it-makes-everything-harder);
cross-calls in [Reading without locks](Reading-without-locks#pserialize9-short-read-sections).

**Timer interrupts** keep time and drive the scheduler.  On x86 the
local APIC timer's interrupt runs `lapic_clockintr()`
(`sys/arch/x86/x86/lapic.c`), which dispatches the CPU's queue of clock
events **(aiBSD)** (`sys/kern/kern_clockintr.c`); one of them is
`hardclock()` (`sys/kern/kern_clock.c`), which counts ticks, runs
expired callouts through a softint and charges the running LWP's time.
See [Time, timers and scheduling](Time-timers-and-scheduling#clock-interrupts-aibsd).

**Boot** is the first entry of all.  The boot loader
([The boot loader](The-boot-loader)) loads the kernel and jumps to
`start` in `locore.S`, which sets up early page tables and a stack and
calls `init_x86_64()` (`sys/arch/amd64/amd64/machdep.c`) for the MD
set-up, then the MI `main()` (`sys/kern/init_main.c`).  `main()`
starts the subsystems in dependency order (the kernel lock, the CPU
structures, UVM, the scheduler, the VFS, then device configuration
with `configure()`), mounts the root file system, and forks the first
process, which executes `init`; from then on the kernel runs only when
entered.  [Booting and kernel modules](Booting-and-kernel-modules#from-the-boot-loader-to-the-kernel)
has the order and why it matters.

## Concurrency in one page

On a machine with many CPUs, many of them may be inside the kernel at
once, in different system calls, faults and interrupt handlers, and a
thread in the kernel may be preempted by a higher-priority one.  Every
piece of shared state therefore needs a rule.

- **Locks** say who may touch what: adaptive mutexes (spin briefly,
  then sleep) for most data; spin mutexes, which also raise the
  interrupt level, for data shared with interrupt handlers; rwlocks
  where readers dominate; condition variables to wait for a state
  change.  Locks have a documented order, and `LOCKDEBUG` checks it.
  See [Locks and synchronization](Locks-and-synchronization).
- **The kernel lock** is the legacy of a kernel that was once
  single-threaded: one global lock, still taken around code not marked
  MP-safe (some file systems, including NFS, some drivers and network
  paths).  The read above never touched it; removing it from what
  remains is a [Roadmap](Roadmap#storage-and-networking-gaps) track.
  See [Locks and synchronization](Locks-and-synchronization#the-kernel-lock).
- **Readers without locks**: data read on every packet or call and
  changed rarely is read under pserialize (a short section that
  writers wait out, or free after with `pserialize_defer()`
  **(aiBSD)**) or held with psref or localcount.  See
  [Reading without locks](Reading-without-locks).
- **Atomics and memory ordering** underlie all of these.  See
  [Atomics and memory ordering](Atomics-and-memory-ordering).
- **Preemption**: an LWP in the kernel can be preempted at points
  where it holds no spin lock and has not disabled preemption
  (`kpreempt_disable()`); user preemption happens on the way out
  (step 12).  See [Execution contexts and deferred work](Execution-contexts-and-deferred-work#execution-contexts).

## The same walk on aarch64

On aarch64 only the machine-dependent steps change.

- **The stub** (`SYSTRAP` in `lib/libc/arch/aarch64/SYS.h`) is one
  instruction, `svc #SYS_read`: the system-call number is the
  instruction's immediate operand, not a register.
- **Entry**: `svc` raises a synchronous exception to EL1.  The CPU
  jumps to the vector table whose base the kernel wrote to
  `VBAR_EL1` at start-up (`sys/arch/aarch64/aarch64/locore.S`); the
  entry for a synchronous exception from 64-bit EL0 is
  `el0_sync_handler` (`sys/arch/aarch64/aarch64/vectors.S`), built by
  the `vector_func` macro, which saves the registers into a trapframe
  on the LWP's kernel stack and calls `trap_el0_sync()`
  (`sys/arch/aarch64/aarch64/trap.c`).  That decodes the exception
  class from `ESR_EL1`; for `ESR_EC_SVC_A64` it calls the process's
  `md_syscall`.
- **Dispatch**: `syscall()` in `sys/arch/aarch64/aarch64/syscall.c`
  takes the number from the low 16 bits of `ESR_EL1` (the `svc`
  immediate) and the arguments from `x0`–`x7` in the trapframe, then
  calls the same `sy_invoke()`.  Linux binaries pass the number in
  `x8` instead, and the Linux emulation's copy of this file is
  compiled with `SYSCALL_CODE_REG` set to 8
  (`linux_syscall.c`): one MD source, two ABIs.  `ERESTART` backs the
  pc up by 4, the size of `svc`.
- **Faults**: a kernel data abort goes to `data_abort_handler()`
  (`sys/arch/aarch64/aarch64/fault.c`), which calls the same
  `uvm_fault()`; `copyout()` is in `copyinout.S`.
- **Interrupts** arrive through the IRQ vector (`cpu_irq()` in
  `trap.c`) and the platform's interrupt controller driver (the GIC).
- **Exit**: `userret()` calls the same `mi_userret()`; then
  `el0_trap_exit` in `vectors.S` handles pending ASTs, restores the
  user thread pointer and registers, and `eret` returns to EL0.

From `sys_read()` to `biodone()`, not one line differs.

## The tree and the book

| Directory | What it holds | Book part |
|---|---|---|
| `sys/kern` | processes, LWPs, scheduling, synchronization, time, softints, system calls, descriptors, sockets, modules, autoconf | [B2](Home#b2-execution), [B3](Home#b3-concurrency), [B6](Home#b6-networking), [B9](Home#b9-boot-and-modules) |
| `sys/kern/vfs_*.c` | the VFS: vnodes, name lookup, mounts, the buffer cache (`vfs_bio.c`) | [B5](Home#b5-files-and-storage) |
| `sys/uvm` | virtual memory: maps, objects, pages, faults, the page daemon, UBC (`uvm_bio.c`), swap | [B4](Home#b4-memory) |
| `sys/miscfs` | VFS helpers and small file systems: genfs, specfs, procfs, nullfs, kernfs | [B5](Home#b5-files-and-storage) |
| `sys/ufs`, `sys/fs` | disk and other file systems: FFS, LFS, ext2fs; tmpfs, msdosfs, cd9660, puffs | [B5](Home#b5-files-and-storage) |
| `sys/nfs` | the NFSv2/v3 client and server, and their RPC | [B5](Home#b5-files-and-storage), [B6](Home#b6-networking) |
| `sys/net`, `sys/netinet`, `sys/netinet6`, `sys/net80211`, `sys/netbt` | interfaces, routing, IP, TCP, UDP, Wi-Fi, Bluetooth | [B6](Home#b6-networking) |
| `sys/dev` | drivers and bus frameworks: PCI, USB, ACPI, FDT, disks, network cards | [B7](Home#b7-devices) |
| `sys/arch` | the MD half: entry and exit, pmap, context switch, interrupts, boot, per-port configuration | [B1](#the-life-of-a-read2-on-amd64), [B4](Home#b4-memory), [B9](Home#b9-boot-and-modules) |
| `sys/compat`, `sys/secmodel` | other ABIs (Linux, older NetBSD, 32-bit); security policy | [B8](Home#b8-the-user-boundary) |
| `sys/ddb`, `sys/external/cddl` (DTrace) | the in-kernel debugger, tracing | [B10](Home#b10-observability-and-debugging) |
| `sys/external` | imported kernel code, by licence: ACPICA, DRM and the Linux compatibility layer, xz | [D](Home#d-linux-drivers-on-aibsd), [B7](Home#b7-devices) |
| `sys/rump`, `sys/modules`, `sys/stand` | rump kernels, the module build, boot loaders | [E](Home#e-building-and-testing), [B9](Home#b9-boot-and-modules) |

There is no `sys/vfs`: the VFS lives in `sys/kern` under the `vfs_`
prefix, a reminder that its core is as old as the rest of the kernel.
The [Source map](Source-map) lists individual files.

## Other kernels

The same shape holds elsewhere; the names differ.

- **FreeBSD** enters at `IDTVEC(fast_syscall)` in
  `sys/amd64/amd64/exception.S` and calls `amd64_syscall()`
  (`sys/amd64/amd64/trap.c`), whose MI half `syscallenter()`
  (`sys/kern/subr_syscall.c`) fetches the arguments through the ABI's
  `sv_fetch_syscall_args` and calls the `sysent` entry.  `sys_read()`
  leads through `kern_readv()` and `dofileread()`
  (`sys/kern/sys_generic.c`) to `fo_read`.  For vnodes, `fo_read` is
  `vn_io_fault()` (`sys/kern/vfs_vnops.c`), a wrapper that keeps page
  faults on the user buffer from happening under the vnode lock: it
  tries the copy with faults disabled and, on failure, pre-faults and
  holds the user pages first.  UFS also offers `VOP_READ_PGCACHE`
  (`ufs_read_pgcache()`, `vn_read_from_obj()`), which copies resident
  pages straight from the VM object without the vnode lock.
- **Linux** enters at `entry_SYSCALL_64` (`arch/x86/entry/entry_64.S`)
  and calls `do_syscall_64()` (`arch/x86/entry/syscall_64.c`), which
  dispatches through `x64_sys_call()`, generated from the system-call
  table.  The read reaches the file's `f_op->read_iter`, which for
  page-cache file systems is `filemap_read()` (`mm/filemap.c`): it
  copies from the page cache and, for missing pages, starts read-ahead
  and the file system's `read_folio` itself.

All three put a per-thread kernel stack under each system call, an
operations vector under each descriptor and a page cache under each
file system.  They differ in where the copy may fault and which locks
it holds while it does.

## Try it

- `ktrace cat /etc/motd; kdump` shows each system call with its
  arguments and result, as `sy_invoke()` reports them.
- `dtrace -n 'fbt::ubc_fault:entry { @[stack()] = count(); }'` while
  reading a large file not yet cached (on a kernel with DTrace;
  [CTF type data for DTrace](CTF-type-data-for-DTrace)) shows
  the fault path of steps 7 and 8; `sysctl vm.ubc_direct` shows which
  `ubc_uiomove()` path is in use.
- `vmstat -i` counts interrupts per source and CPU: an NVMe queue's
  count rises with each completed batch of commands.

## Further reading

Marshall Kirk McKusick, George V. Neville-Neil and Robert N. M.
Watson, *The Design and Implementation of the FreeBSD Operating
System*, 2nd edition (2014), chapters 1–3 ("History and Goals",
"Design Overview of FreeBSD", "Kernel Services"): the classic overview
of a BSD kernel's structure, entry and services, most of which holds
for NetBSD.  *NetBSD Internals* on NetBSD's web site has chapters on
memory management, file systems, processes and threads, and
networking.  Manual pages for the steps of the walk: syscall(2),
uvm(9), vnode(9), vnodeops(9), ubc(9), buffercache(9), bufferio(9),
condvar(9), softint(9), spl(9), copy(9); `userret` is documented only
in `sys/sys/userret.h`.  In this book: the
[Further reading](Further-reading) appendix and the
[Source map](Source-map).
