**[aiBSD system development guide](Home)**

- [Roadmap (draft)](Roadmap)

**Tutorial**
- [Porting a Linux API](Tutorial-porting-a-Linux-API)

**II — Building**
- [Building](Building)
- [32-bit libraries on amd64](32-bit-libraries-on-amd64)
  - [CTF: type data for DTrace](CTF-type-data-for-DTrace)
  - [Plan: kernel languages](Plan-kernel-languages)
- [Importing upstream projects](Importing-upstream-projects)

**III — The kernel**
- [Kernel basics](Kernel-programming-basics)
- [Debugging the kernel](Debugging-the-kernel)
- [Booting and kernel modules](Booting-and-kernel-modules)
- [The boot loader](The-boot-loader)
- [System calls and other numbered ABIs](Numbered-ABI-spaces)
- [Linux binary emulation](Linux-binary-emulation)
- [The auxiliary vector and CPU features](The-auxiliary-vector-and-CPU-features)
- [Locales in libc](Locales-in-libc)
- [C++ runtime libraries](Cxx-runtime-libraries)
- [The dynamic linker](The-dynamic-linker)
- [Atomic operations in userland](Atomic-operations-in-userland)
- [Signals and stack unwinding](Signals-and-stack-unwinding)
- [Threads, processes, tasks](Threads-processes-and-tasks)
- [Time, timers, scheduling](Time-timers-and-scheduling)
  - [Plan: Futex foundation](Plan-Futex-foundation)
- [Devices and drivers](Devices-and-drivers)
- [Files, descriptors, device nodes](Files-descriptors-and-device-nodes)
- [UFS2 between NetBSD and FreeBSD](UFS2-between-NetBSD-and-FreeBSD)
- [PCI](PCI)
- [USB](USB)
- [Wi-Fi and net80211](Wi-Fi-and-net80211)
- [Virtual memory](Virtual-memory)
  - [UVM internals](UVM-internals)
  - [Contiguous physical memory](Contiguous-physical-memory)
- [Memory and DMA](Memory-and-DMA)
- [Page tables, TLBs, memory types](Page-tables-TLBs-and-memory-types)
- [Firmware](Firmware)
- [Bluetooth over a serial line](Bluetooth-over-a-serial-line)
- [State and events](Exporting-state-and-events)
  - [Plan: kernel observability](Plan-kernel-observability)
- [The console](Console-and-display)
  - [Plan: input and seats](Plan-input-and-seats)
  - [Plan: audio](Plan-audio)
  - [Plan: Bluetooth host stack](Plan-Bluetooth-host-stack)
- [Power management](Power-management)
  - [Plan: CPU power and scheduling](Plan-CPU-power-and-scheduling)
  - [Plan: timers and realtime](Plan-high-resolution-timers-and-realtime)

**IV — Linux compat layer**
- [The compat layer](Linux-compatibility-layer)

**V — DRM**
- [DRM integration](DRM-integration)
  - [Plan: files, mmap, memory, attach](Plan-files-mmap-memory-and-attach)
  - [Backlog](Backlog)
- [GPU drivers: lessons from amdgpu](GPU-drivers-lessons-from-amdgpu)

**VI — Testing**
- [Testing](Testing)
  - [System tests](System-tests)
  - [Models of kernel protocols](Models-of-kernel-protocols)

**VII — Upstreams**
- [Working with upstreams](Working-with-upstreams)
  - [Plan: Import machinery](Plan-Import-machinery)
  - [Plan: LLVM 23](Plan-LLVM-23)

**Appendices**
- [Glossary](Glossary)
- [Source map](Source-map)
