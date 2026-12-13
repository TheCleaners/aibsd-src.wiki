**[How aiBSD works](Home)**

**A. Orientation**
- [Orientation](Orientation)
- [Kernel basics](Kernel-programming-basics)

**B. The kernel**
- [B1 Architecture](Architecture-overview)
- [B2 Execution contexts](Execution-contexts-and-deferred-work)
- [B2 Threads, processes](Threads-processes-and-tasks)
- [B2 Time, scheduling](Time-timers-and-scheduling)
- [B2 LWPs, locks, sleep queues](LWPs-their-locks-and-sleep-queues)
- [B3 Atomics](Atomics-and-memory-ordering)
- [B3 Locks](Locks-and-synchronization)
- [B3 Reading without locks](Reading-without-locks)
- [B4 Virtual memory](Virtual-memory)
- [B4 UVM internals](UVM-internals)
- [B4 Page tables, TLBs](Page-tables-TLBs-and-memory-types)
- [B4 Kernel memory](Kernel-memory-allocation)
- [B4 Contiguous memory](Contiguous-physical-memory)
- [B4 Memory and DMA](Memory-and-DMA)
- [B5 VFS, vnodes](VFS-vnodes-and-namei)
- [B5 Files, device nodes](Files-descriptors-and-device-nodes)
- [B5 Block I/O, caches](Block-I-O-and-caches)
- [B5 Disks, wedges](Disks-partitions-and-wedges)
- [B5 UFS2](UFS2-between-NetBSD-and-FreeBSD)
- [B5 tmpfs](tmpfs)
- [B5 NFS client](The-NFS-client)
- [B5 vnd, cgd, fss](Disk-pseudo-devices)
- [B6 Mbufs](Mbufs)
- [B6 Interfaces](Network-interfaces)
- [B6 IP stack](The-IP-stack)
- [B6 Sockets](Sockets)
- [B6 Kernel RPC](Kernel-RPC)
- [B6 Wi-Fi, net80211](Wi-Fi-and-net80211)
- [B6 Bluetooth, serial](Bluetooth-over-a-serial-line)
- [B7 Devices, drivers](Devices-and-drivers)
- [B7 PCI](PCI)
- [B7 USB](USB)
- [B7 Firmware](Firmware)
- [B7 Console](Console-and-display)
- [B7 Power management](Power-management)
- [B8 System calls, ABIs](Numbered-ABI-spaces)
- [B8 Auxiliary vector](The-auxiliary-vector-and-CPU-features)
- [B8 Signals, unwinding](Signals-and-stack-unwinding)
- [B8 Linux binaries](Linux-binary-emulation)
- [B8 Security](Security-kauth-and-secmodel)
- [B9 Boot loader](The-boot-loader)
- [B9 Booting, modules](Booting-and-kernel-modules)
- [B10 Debugging](Debugging-the-kernel)
- [B10 State and events](Exporting-state-and-events)
- [B10 CTF](CTF-type-data-for-DTrace)

**C. Userland foundations**
- [Locales in libc](Locales-in-libc)
- [Userland atomics](Atomic-operations-in-userland)
- [Dynamic linker](The-dynamic-linker)
- [C++ runtimes](Cxx-runtime-libraries)
- [32-bit libraries](32-bit-libraries-on-amd64)

**D. Linux drivers on aiBSD**
- [Compat layer](Linux-compatibility-layer)
- [DRM integration](DRM-integration)
- [Lessons from amdgpu](GPU-drivers-lessons-from-amdgpu)
- [Tutorial: porting an API](Tutorial-porting-a-Linux-API)

**E. Building and testing**
- [Building](Building)
- [Importing upstreams](Importing-upstream-projects)
- [Testing](Testing)
- [System tests](System-tests)
- [Models](Models-of-kernel-protocols)

**F. Upstreams**
- [Working with upstreams](Working-with-upstreams)

**Project**
- [Roadmap](Roadmap)
- [Backlog](Backlog)
- [Plans](Plans)

**Appendices**
- [Glossary](Glossary)
- [Source map](Source-map)
- [Further reading](Further-reading)
