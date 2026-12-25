# How aiBSD works: the system development book

This book explains the aiBSD kernel and system, subsystem by
subsystem, for a reader learning it and for one changing it.  aiBSD is
derived from NetBSD, and most chapters explain NetBSD as it is, with
aiBSD's changes marked.  The section 9 manual pages remain the API
reference; the book explains and links to them.

**How to read it.**  Start with the [Orientation](Orientation) and
[Kernel programming basics](Kernel-programming-basics), then read the
kernel chapters in the order you need them; each chapter names what it
builds on.  A chapter goes from the general idea to NetBSD's mechanism,
then a tour of the code, its connections, how other kernels do it, and
what aiBSD changed.  Status markers: **[written]**, **[partial]**,
**[stub]** (facts and pointers, to be written out), **[todo]** (scope
only).  The project's plans are kept apart, under [Project](#project).

---

## A. Orientation

1. [Orientation](Orientation) [written] — aiBSD relative to NetBSD,
   the source tree, ports, from source to a running system, where to
   start, source control, licensing, how chapters are built,
   conventions.
2. [Kernel programming basics](Kernel-programming-basics) [written] —
   the first day in the kernel: what differs from user space, how
   control enters, style and checks, errors and teardown; it links
   onward to B2 and B3.

## B. The kernel

### B1. Architecture

1. [Architecture overview](Architecture-overview) [written] — kernel and
   user space, traps, the life of one system call from the `syscall`
   instruction to the return to user mode, and where each later
   chapter fits.

### B2. Execution

1. [Execution contexts and deferred work](Execution-contexts-and-deferred-work)
   [written] — thread, soft-interrupt and interrupt context, what may sleep
   where; callouts, softints, workqueues, taskqueues, kthreads.
2. [Interrupts, traps and soft interrupts](Interrupts-traps-and-soft-interrupts)
   [written] — the IDT and the trap frame, traps and ASTs, device
   interrupts and deferred masking, IPIs, fast soft interrupts,
   aarch64.
3. [Threads, processes and tasks](Threads-processes-and-tasks)
   [written] — `proc` and `lwp`, specificdata, kthreads, exit order;
   Linux tasks.
4. [Time, timers and scheduling](Time-timers-and-scheduling) [written]
   — timecounters, clock interrupts, the tick and idle CPUs without
   one, callouts, sleeping with a timeout, user timers, the scheduler:
   run queues, priorities, from a wakeup to running, kernel preemption,
   placement, stealing, the idle loop and the knobs.
5. [Clocks and timecounters](Clocks-and-timecounters) [written] — the
   clocks programs see, counters and their qualities, the TSC, the
   real-time clock, steps, slews and the NTP discipline.
6. [LWPs, their locks and sleep queues](LWPs-their-locks-and-sleep-queues)
   [written] — LWP states and counters, spin mutexes and the IPL, the
   movable LWP lock, wait channels, sleep queues, condvars and
   turnstiles, waking onto a run queue, the scheduler's lock order.

### B3. Concurrency

1. [Atomics and memory ordering](Atomics-and-memory-ordering)
   [written] — atomic read-modify-write, acquire and release,
   barriers for devices and page tables.
2. [Locks and synchronization](Locks-and-synchronization) [written]
   — mutexes, condition variables, rwlocks, lock order, the kernel
   lock and MP-safety.
3. [Reading without locks](Reading-without-locks) [written] —
   pserialize, deferred frees, psref, localcount, Linux's RCU.
4. [Futexes](Futexes) [written] — waiting on a word in user memory:
   keys, the four locks, who drops a waiter's reference, robust lists.

### B4. Memory

1. [Virtual memory, from the ground up](Virtual-memory) [written] —
   address spaces, UVM's objects and amaps, copy-on-write, faults, the
   page daemon, swap.
2. [UVM internals](UVM-internals) [written] — a page's identity,
   holds, dirtiness, free lists, the page daemon's queues, pools,
   managed mappings.
3. [Page tables, TLBs and memory types](Page-tables-TLBs-and-memory-types)
   [written] — x86-64 paging, shootdowns, PAT and MTRRs, the pmap.
4. [Kernel memory allocation](Kernel-memory-allocation) [written] —
   kmem, pool and pool_cache, vmem and `uvm_km`, malloc(9), finding
   misuse, user memory through
   `copyin`/`copyout`.
5. [Contiguous physical memory](Contiguous-physical-memory) [written]
   — physical runs, page relocation, fragmentation.
6. [Memory and DMA](Memory-and-DMA) [written] — `bus_dma`, mapping
   memory into processes, caching attributes, reclaim hooks.
7. [Shared memory objects](Shared-memory-objects) [written] —
   `shm_open` and memfd in the kernel: names, limits, mappings past the
   end.
8. [Swap and the page daemon](Swap-and-the-page-daemon) [written] —
   swap devices and priorities, slots and the drum, where anonymous
   pages keep their slots, paging out in clusters, encryption, paging
   in, removing swap.

### B5. Files and storage

1. [VFS, vnodes and namei](VFS-vnodes-and-namei) [written] — the vnode
   and its life cycle, the name cache and `namei`, mounts, `VOP_*`
   dispatch and locking, genfs.
2. [Files, descriptors and device nodes](Files-descriptors-and-device-nodes)
   [written] — `struct file`, descriptors, the cdevsw and bdevsw,
   cloning devices, select, poll and kqueue.
3. [Pipes, FIFOs and event notification](Pipes-FIFOs-and-event-notification)
   [written] — pipe buffers and locks, FIFOs on local sockets, select
   and poll, kqueue's knotes and filters, epoll on kqueue.
4. [Block I/O: the page cache, the buffer cache and struct buf](Block-I-O-and-caches)
   [written] — UBC and the buffer cache, a read and a write step by
   step, read-ahead and write-behind, the syncer, `struct buf`,
   strategy routines and the disk queue, physio, nested buffers, vnd
   as a worked example.
5. [Disks, partitions and wedges](Disks-partitions-and-wedges) [written]
   — disklabels, GPT, dk(4) wedges, `disk(9)` statistics, dksubr,
   ld(4) and its back ends, bufq strategies, open, close, revoke and
   detach through specfs.
6. [UFS2 between NetBSD and FreeBSD](UFS2-between-NetBSD-and-FreeBSD)
   [written] — FFS's layout and allocation, the WAPBL log, soft
   dependencies and snapshots, the `fs_flags` bits that diverged and
   the rule for reading the other system's disks.
7. [WAPBL: the metadata log](WAPBL-the-metadata-log) [written] — the
   lock that is the transaction, records, the order of a commit, the
   tail, replay.
8. [tmpfs](tmpfs) [written] — a file system in memory, on anonymous UVM
   objects: its structure, nodes and directories and what an index
   would change, creating and looking up a file, accounting and limits,
   where a file's pages live (memory or swap), page loans, whiteouts,
   remounting and unmounting, FreeBSD's design for comparison.
9. [The NFS client](The-NFS-client) [written] — mounts and transfer
   sizes, the nfsnode, attribute and access caches, close-to-open
   consistency, names and directories, `nfsiod`, unstable writes and
   the write verifier, the kernel lock.
10. [The NFS server](The-NFS-server) [written] — `nfsd` threads,
    requests from the socket to VFS, file handles and exports, write
    gathering, the duplicate request cache.
11. [vnd, cgd and fss](Disk-pseudo-devices) [written] — disks made from
    files, encrypted disks, snapshots.

### B6. Networking

1. [Mbufs](Mbufs) [written] — packet buffers, clusters, chains, tags.
2. [Network interfaces](Network-interfaces) [written] — `ifnet`, input
   queues, `if_transmit`, which paths run without the kernel lock.
3. [The IP stack](The-IP-stack) [written] — routing, IPv4 and IPv6 input
   and output, TCP and UDP.
4. [Sockets](Sockets) [written] — the socket layer, socket buffers,
   locks, sending and receiving, accept queues, events; connection
   state and shutdown.
5. [Kernel RPC](Kernel-RPC) [written] — the RPC under NFS: requests, replies, retransmission,
   locks; the boot-time client.
6. [Wi-Fi and net80211](Wi-Fi-and-net80211) [written] — 802.11 for a
   host, virtual access points, the new stack beside the legacy one.
7. [Bluetooth over a serial line](Bluetooth-over-a-serial-line)
   [written] — H4 and H5, netbt's credits and watchdogs, A2DP pacing.
8. [npf, the packet filter](npf-the-packet-filter) [written] — rules
   compiled to BPF, atomic configuration replacement, the connection
   table, NAT and port allocation, tables, logging, limits.

### B7. Devices

1. [Devices and drivers](Devices-and-drivers) [written] — autoconf,
   matching, attach and detach, Linux's driver model beside it.
2. [PCI](PCI) [written] — PCI Express, config space and the command
   register, how a BAR is sized and mapped, what the firmware leaves,
   MSI and MSI-X from allocation to delivery, INTx routing, vectors and
   slots on x86, placing, moving and shielding interrupts, the Linux
   `pci_dev` on NetBSD.
3. [USB](USB) [written] — enumeration, pipes, resets, xHCI, usbnet.
4. [Device tree and ACPI](Device-tree-and-ACPI) [written] — described
   hardware: FDT nodes, providers and attach passes, ACPI's namespace,
   resources and events, devhandles.
5. [Firmware](Firmware) [written] — `firmload`, compressed images,
   firmware sets, the Raspberry Pi's VideoCore.
6. [The console](Console-and-display) [written] — wscons, vcons,
   genfb, DRM's takeover, the network console.
7. [Terminals and pseudo-terminals](Terminals-and-pseudo-terminals)
   [written] — `struct tty`, line disciplines, input and job control,
   a serial driver under the tty layer, sessions and the controlling
   terminal, ptm and ptys and how a keystroke crosses them, FreeBSD's
   design for comparison.
8. [Power management](Power-management) [written] — `pmf(9)` and
   Linux's runtime PM.
9. [Random numbers](Random-numbers) [written] — the entropy pool and
   its consolidation, sources and their claims, the seed file,
   `cprng_strong` and `cprng_fast`, getrandom and arc4random.

### B8. The user boundary

1. [System calls and other numbered ABIs](Numbered-ABI-spaces)
   [written] — `syscalls.master`, compat, library versions.
2. [System-call arguments and translation layers](System-call-arguments-and-translation)
   [written] — argument slots and padding, results and errors per
   port, copyin and faults on user memory, thin entries and common
   functions, netbsd32's layouts and ioctls, Linux's values.
3. [exec and ELF loading](exec-and-ELF-loading) [written] — `execve`,
   the exec switch, the point of no return, ELF loading, the stack.
4. [The auxiliary vector and CPU features](The-auxiliary-vector-and-CPU-features)
   [written].
5. [Signals and stack unwinding](Signals-and-stack-unwinding)
   [written].
6. [Core dumps and process inspection](Core-dumps-and-process-inspection)
   [written] — when a core is written, the ELF core format and which
   memory goes in, ptrace's requests and stops, sysctl and procfs.
7. [Linux binary emulation](Linux-binary-emulation) [written] — how a
   Linux binary is recognized, one Linux system call from trap to
   return, clone onto LWPs and futexes, signals, `ioctl`s, what is
   missing, adding and testing a system call.
8. [Security: kauth and secmodel](Security-kauth-and-secmodel)
   [written] — credentials, authorization scopes and listeners, the
   security models.

### B9. Boot and modules

1. [The boot loader](The-boot-loader) [written] — libsa, network boot
   that adapts, efiboot, boot.cfg.
2. [Booting and kernel modules](Booting-and-kernel-modules) [written]
   — kernel start-up order, modules and their loading.

### B10. Observability and debugging

1. [Debugging the kernel](Debugging-the-kernel) [written] — panics,
   ddb, crash dumps, debug options, kernel histories, DTrace.
2. [Exporting state and events](Exporting-state-and-events) [written]
   — sysctl, drvctl and devpubd, sysmon.
3. [CTF: type data for DTrace](CTF-type-data-for-DTrace) [written].

## C. Userland foundations

1. [Locales in libc](Locales-in-libc) [written]
2. [Atomic operations in userland](Atomic-operations-in-userland)
   [written]
3. [Threads in user space: libpthread](Threads-in-user-space-libpthread)
   [written] — parking and futexes, the mutex and condition variable,
   rwlocks, robust mutexes, cancellation, a thread's exit.
4. [stdio and malloc in libc](stdio-and-malloc-in-libc) [written] —
   stream slots and their lock, flushing, jemalloc, fork.
5. [The dynamic linker](The-dynamic-linker) [written]
6. [Program startup: crt0, initializers and finalizers](Program-startup)
   [written] — the start-up files, `___start` step by step, what a
   static program does for itself, the gABI order of initializers
   and finalizers, what `exit` runs, the initial thread's TLS.
7. [C++ runtime libraries](Cxx-runtime-libraries) [written]
8. [32-bit libraries on amd64](32-bit-libraries-on-amd64) [written]

Floating point and bits in libc and libm, the numerical craft:

9. [Floating-point formats](Floating-point-formats) [written] —
   binary16 to binary128 and the x87 format, ulps, hex floats.
10. [Rounding modes and exceptions](Rounding-modes-and-exceptions)
   [written] — the four modes, the five flags, tininess, Annex F,
   correct rounding.
11. [Error-free transformations](Error-free-transformations) [written]
   — Fast2Sum, TwoSum, the exact product, double-word arithmetic.
12. [Double rounding, and rounding to odd](Double-rounding-and-round-to-odd)
   [written] — the x87 on i386, the narrowing operations.
13. [Directed rounding in composite functions](Directed-rounding-in-composite-functions)
    [written] — evaluating in round-to-nearest, the range ends.
14. [Splitting and scaling tricks](Splitting-and-scaling-tricks)
    [written] — exact scaling, parity, Newton steps, exactness tests.
15. [Compiler hazards in numerical code](Compiler-hazards-in-numerical-code)
    [written] — contraction, excess precision, `volatile`,
    `-frounding-math`.
16. [Software binary128](Software-binary128) [written] — the helper
    ABI, honouring the environment, which runtime a process gets.
17. [Bit operations in libc and libm](Bit-operations-in-libc-and-libm)
    [written] — `<stdbit.h>`, `nextup`, `totalorder`, payloads.
18. [Testing numerical code](Testing-numerical-code) [written] — ulp
    tables, every mode, markers, failing variants.

Standards in libc and its headers:

19. [String functions in libc](String-functions-in-libc) [written] —
    reading past the end without faulting, amd64's SSE2 versions, what
    each port has in assembly, no overlapping copies, huge sizes and the bytes after a string.
20. [Regular expressions in libc](Regular-expressions-in-libc)
    [written] — TRE behind `regcomp`, the required-literal prefilter,
    the rule for what POSIX leaves undefined.
21. [Headers and the standards modes](Headers-and-standards-modes)
    [written] — feature-test macros, hiding an extension without
    changing a layout, the header name tests.
22. [Name and address lookup](Name-and-address-lookup) [written] —
    the name service switch, `getaddrinfo`, the DNS resolver,
    `getnameinfo`.

## D. Linux drivers on aiBSD

1. [The Linux compatibility layer](Linux-compatibility-layer)
   [written]
2. [The DRM integration](DRM-integration) [written]
3. [GPU drivers: lessons from amdgpu](GPU-drivers-lessons-from-amdgpu)
   [written]
4. [Tutorial: porting a Linux API](Tutorial-porting-a-Linux-API)
   [written] — one piece of work, end to end; a GPL-shadowed header;
   a structure both systems name.

## E. Building and testing

1. [Building](Building) [written] — `build.sh`, host compilers,
   kernel configuration, set lists and mtree, images.
2. [The GNU toolchain](GNU-toolchain) [written] — GCC, binutils and
   gdb: glue and generated port configuration, the compiler's
   defaults, how warnings are answered, the state of the ports.
3. [Importing upstream projects](Importing-upstream-projects)
   [written]
4. [Testing](Testing) [written] — compile testing, rump kernels,
   stress tests.
5. [System tests](System-tests) [written]
6. [Models of kernel protocols](Models-of-kernel-protocols) [written]

## F. Working with upstreams

1. [Working with upstreams](Working-with-upstreams) [written]

---

## Project

- [Roadmap](Roadmap) — the plan of record.
- [Backlog](Backlog) — every stand-in and core change still open.
- [Plans](Plans) — one per milestone, each also linked from the
  chapter it changes.
- [Differences from NetBSD](Differences-from-NetBSD) — behaviour a
  program or script sees change when it moves from NetBSD.

## Appendices

- [Glossary](Glossary)
- [Source map](Source-map)
- [Further reading](Further-reading)
- [Diagrams](Diagrams) — every diagram in the book, by level.

This wiki is a git repository (`<repository>.wiki.git`); pages are
Markdown files.
