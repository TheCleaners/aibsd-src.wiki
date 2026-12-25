*Appendix · [Glossary](Glossary) · [Source map](Source-map) · [Further reading](Further-reading) · [contents](Home)*

# Diagrams

The book draws what is hard to keep in one's head: life cycles, the
order of events between CPUs, threads, interrupts and devices, and
structures that point at each other.  The diagrams are Mermaid blocks
in the chapters, which the wiki renders; this page explains how they
are made and lists them by level.

## Four levels

Diagrams come at different scopes, like a map to zoom into.  A lower
level shows a part of its parent in more detail, uses the same names,
and does not repeat the parent.

| Level | Shows | Kind of diagram |
|---|---|---|
| 1, the system | the large parts and who calls or feeds whom | `flowchart` |
| 2, a subsystem | its components, main structures and the paths between them | `flowchart`, `classDiagram` |
| 3, an object or a protocol | a life cycle or a handshake | `stateDiagram-v2`, `sequenceDiagram` |
| 4, one critical step | a single window: which store must be seen before which load, the interleaving a check prevents | `sequenceDiagram` |

Each diagram answers one question, which its caption states, and
names its level, its parent and its children.  It has at most about
15 nodes or 20 messages; a diagram that grows larger is a sign that a
level is missing.  Names are those of the code: functions on the
edges, field values as states.

## Keeping a diagram true

A diagram is drawn by hand and tied to its source by comment lines
inside the Mermaid block, which do not show when it is rendered:

- `%% level: 3. Parent: ... Children: ...` -- its place among the
  others;
- `%% model: usb/UsbDeviceReset.tla variable: rst` -- the model under
  `tests/models` whose variable the states are, so that diagram and
  model use the same state names and step labels;
- `%% code: sys/dev/usb/usb_subr.c ud_reset USBD_RESET_` -- where the
  code makes the changes: the file, the field and the prefix of its
  values;
- `%% read: ...` -- for a diagram with neither model nor field to
  compare: the files it was read from.

Levels 1 and 2 follow the code's call and include structure; levels 3
and 4 follow a model where one exists, and the code's assignments to
the field otherwise.  A diagram whose model or code changes is looked
at again with it.

## The diagrams

**Level 1.**  The system's large parts, and who calls or feeds whom:

```mermaid
flowchart TD
  %% level: 1. Parent: none. Children: every level 2 diagram below.
  %% read: the level 2 diagrams' sources; the edges are the calls named on them
  U["programs, libc, libpthread, ld.elf_so"]
  SC["system calls and traps; netbsd32 and Linux translation"]
  EX["exec"]
  PR["processes, LWPs, signals"]
  SQ["scheduler, sleep queues, locks, futexes"]
  IN["interrupts, soft interrupts, cross-CPU calls"]
  VM["UVM: maps, faults, amaps, objects"]
  PD["page daemon and swap"]
  PM["pmap and TLBs"]
  FD["descriptors, select, kqueue"]
  FS["VFS, page and buffer caches, file systems, NFS client"]
  BL["block layer and disk drivers"]
  NET["sockets, TCP/UDP, IP, interfaces, wg, npf"]
  DEV["autoconf and drivers: PCI, USB, DRM on LinuxKPI"]
  MOD["modules, passive references"]
  U -->|"traps, PLT, _lwp_park, __futex"| SC
  SC -->|"common functions"| FD
  SC --> EX
  SC -->|"lwp_userret"| PR
  EX -->|"uvmspace_exec, vmcmds"| VM
  EX -->|"exec_autoload"| MOD
  PR --> SQ
  SQ -->|"futex: uvm_voaddr"| VM
  FD -->|"fileops"| FS
  FD -->|"fileops"| NET
  FD -->|"fileops"| DEV
  VM -->|"VOP_GETPAGES, VOP_PUTPAGES"| FS
  VM -->|"pmap_enter, pmap_remove"| PM
  PD -->|"pgo_put, swap I/O"| BL
  VM -->|"uvm_kick_pdaemon"| PD
  FS -->|"VOP_STRATEGY"| BL
  FS -->|"NFS: sockets"| NET
  BL -->|"bus_dma, handlers"| DEV
  NET -->|"if_output, if_input"| DEV
  DEV -->|"handlers, softint_schedule"| IN
  PM -->|"IPIs"| IN
  IN -->|"a blocked handler"| SQ
  MOD -->|"localcount, psref"| DEV
```

*Level 1.  What are the large parts, and who calls or feeds whom?*
Follow a system call down: it enters through one of three tables, takes
a common function, and reaches memory, files, the network or a device;
interrupts come back up to the scheduler.  Each box opens into the level
2 diagrams below.

**Level 2.**
- [Stopping a process: which code makes whom hold still](LWPs-their-locks-and-sleep-queues#four-reasons-to-hold-still)
- [Reaching another CPU: which mechanism runs on top of which](Execution-contexts-and-deferred-work#how-the-layers-are-built)
- [Futexes: which structure points at which, under which lock](Futexes#the-object-exists-only-while-someone-uses-it)
- [Descriptors: what lies between a number and an open file](Files-descriptors-and-device-nodes#the-table-and-lookups-without-a-lock)
- [Who points to whom in user memory](UVM-internals#amaps-and-anons)
- [How memory comes back when it runs short](Swap-and-the-page-daemon#paging-out)
- [What each port does with a changed mapping](Page-tables-TLBs-and-memory-types#inside-the-pmaps)
- [From a device interrupt to a soft interrupt](Interrupts-traps-and-soft-interrupts#device-interrupts)
- [How a model is kept in step with its code](Models-of-kernel-protocols#keeping-a-model-true-to-the-code)
- [Which way a write to a file takes](Block-I-O-and-caches#which-way-a-write-takes)
- [Who reads the NFS socket, and who sends](Kernel-RPC#sending-waiting-and-matching)
- [Who carries a request through the NFS server](The-NFS-server#from-the-socket-to-a-reply)
- [What an outgoing packet passes](The-IP-stack#ipv4-output)
- [What npf does with one packet, and in which order](npf-the-packet-filter#one-packet-from-the-hook-to-the-decision)
- [Which USB structure refers to which](USB#which-structure-refers-to-which)
- [What can wait on a fence](Linux-compatibility-layer#fences--linuxdma-fenceh-linux_dma_fencec)
- [How libpthread's objects sleep](Threads-in-user-space-libpthread#two-ways-to-sleep)
- [What ld.elf_so keeps about the loaded objects](The-dynamic-linker#what-keeps-an-object-loaded)
- [The stages of exec](exec-and-ELF-loading#before-the-point-of-no-return)
- [Where a stream's state lives](stdio-and-malloc-in-libc#where-a-stream-lives)
- [How one system call serves three kinds of program](System-call-arguments-and-translation#thin-entries-one-common-function)
- [What a tmpfs mount is made of](tmpfs#the-structure-at-a-glance)

**Level 3.**
- [When is a process stopped, and who decides it](LWPs-their-locks-and-sleep-queues#four-reasons-to-hold-still)
- [A mutex whose owner is off its CPU](LWPs-their-locks-and-sleep-queues#turnstiles)
- [A futex wait times out while another thread wakes](Futexes#who-drops-the-waiters-reference)
- [close() while another thread reads](Files-descriptors-and-device-nodes#closing-a-descriptor-that-others-use)
- [Opening a device that is being detached](Devices-and-drivers#references)
- [Which page a fault maps](UVM-internals#one-attempt-at-a-fault)
- [Where the content of an anonymous page is](UVM-internals#amaps-and-anons)
- [Where a tmpfs file's data page is, and what moves it](tmpfs#where-a-files-pages-live)
- [When the CPU that removed a mapping may go on (x86)](Page-tables-TLBs-and-memory-types#the-x86-shootdown)
- [When a CPU can keep its TLB across a kernel thread (x86)](Page-tables-TLBs-and-memory-types#lazy-switching-on-x86)
- [What happens to the interrupted thread when a soft interrupt blocks](Interrupts-traps-and-soft-interrupts#soft-interrupts)
- [Resetting a USB device in place](USB#resetting-a-device-with-its-driver-attached):
  the request's states
- [When a vnode changes its state, and who does it](VFS-vnodes-and-namei#life-of-a-vnode)
- [What is on the disk at each moment of a commit](WAPBL-the-metadata-log#a-commit)
- [Who ends a USB transfer](USB#a-transfers-timeout)
- [What happens to other NFS waiters when the connection breaks](Kernel-RPC#a-connection-that-breaks)
- [What the NFS server does with a repeated request](The-NFS-server#the-duplicate-request-cache)
- [What keeps a TCP connection alive after close(2)](Sockets#the-end-of-a-connection)
- [How npf replaces its configuration while packets are inspected](npf-the-packet-filter#replacing-a-configuration-while-packets-flow)
- [When an npf connection can be found, and when it is freed](npf-the-packet-filter#connections)
- [In what order kernel, loader and libc run between execve and main](exec-and-ELF-loading#from-the-entry-point-to-main)
- [In what order destructors and finalizers run when a program exits](Program-startup#what-exit-runs)
- [How a signalled thread gets from the condition variable to the mutex](Threads-in-user-space-libpthread#condition-variables)
- [The life of a loaded object, and what keeps it mapped](The-dynamic-linker#what-keeps-an-object-loaded)
- [When a cancellation request takes effect](Threads-in-user-space-libpthread#cancellation)
- [When a stdio stream changes direction, and what happens to its buffer](stdio-and-malloc-in-libc#when-a-stream-changes-direction)
- [How a Linux thread's ID reaches its creator, and how a joiner learns it has ended](Linux-binary-emulation#processes-threads-and-futexes)
- [What happens when a copy from user memory meets a page that is not there](System-call-arguments-and-translation#reading-and-writing-user-memory)
- [What happens, and on which thread, when a read misses the page cache](Block-I-O-and-caches#a-read-step-by-step)
- [Who writes what where before an MSI-X interrupt arrives](PCI#message-signalled-interrupts-step-by-step)
- [Which tables decide where a PCI function's INTx pin interrupts on x86](PCI#intx-on-x86-from-a-pin-to-a-vector)
- [Which side owns which queue when a key is typed into a pseudo-terminal](Terminals-and-pseudo-terminals#pseudo-terminals)
- [What happens to an open disk, with a read in progress, when its driver detaches](Disks-partitions-and-wedges#opening-closing-and-taking-a-disk-away)
- [When does a woken thread get a CPU, and who tells that CPU](Time-timers-and-scheduling#from-a-wakeup-to-running)
- [The first call through a PLT entry (x86_64)](The-dynamic-linker#lazy-binding-and-the-plt)

**Level 4.**
- [How an overwritten waiters bit is noticed](LWPs-their-locks-and-sleep-queues#turnstiles)
- [Why the page daemon cannot sleep through a wakeup](Swap-and-the-page-daemon#waking-the-daemon-and-the-waiters)
- [How a lookup without a lock does not lose a vnode](VFS-vnodes-and-namei#life-of-a-vnode)
- [A USB timeout fires while the transfer completes and is submitted again](USB#a-transfers-timeout)
- [Why a thread looks at the owner again after queueing on a mutex](Threads-in-user-space-libpthread#the-mutex)
