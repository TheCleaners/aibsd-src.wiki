# aiBSD system development guide

How the aiBSD (NetBSD-derived) source tree and build work, how to hack
on the kernel, and what we learned bringing Linux DRM v7.3 to it.  The
kernel API reference stays in the section 9 man pages
(`share/man/man9`); this guide explains and links to them rather than
repeating them.

Status markers: **[written]** = a full chapter; **[stub]** or
*abridged* = verified facts, names and source pointers, enough to be
written out later without re-research; **[notes]** = material gathered
and partly written up; **[todo]** = not yet learned.

**Start here:**

- [Tutorial: porting a Linux API](Tutorial-porting-a-Linux-API) — one
  real piece of work, end to end
- Part III, kernel fundamentals, NetBSD and Linux side by side:
  [Kernel programming basics](Kernel-programming-basics),
  [Debugging the kernel](Debugging-the-kernel),
  [Threads, processes and tasks](Threads-processes-and-tasks),
  [Time, timers and scheduling](Time-timers-and-scheduling),
  [Devices and drivers](Devices-and-drivers), [PCI](PCI), [USB](USB),
  [Wi-Fi and net80211](Wi-Fi-and-net80211),
  [Virtual memory](Virtual-memory) ([UVM internals](UVM-internals),
  [Contiguous physical memory](Contiguous-physical-memory)),
  [Memory and DMA](Memory-and-DMA), [Firmware](Firmware),
  [Exporting state and events](Exporting-state-and-events),
  [Booting and kernel modules](Booting-and-kernel-modules),
  [The console](Console-and-display),
  [Power management](Power-management)
- [Building](Building), [Testing](Testing),
  [The Linux compatibility layer](Linux-compatibility-layer),
  [The DRM integration](DRM-integration),
  [Working with upstreams](Working-with-upstreams)
- Appendices: [Glossary](Glossary), [Source map](Source-map)

This wiki is a git repository (`<repository>.wiki.git`); pages are
Markdown files, and images or other files can be committed next to
them and linked relatively.

---

## Part I — The source tree

1. **Orientation** [notes]
   - aiBSD vs NetBSD: what the fork is, what changes, what stays compatible
   - Top-level layout: `sys/`, `lib/`, `bin/`, `usr.*`, `external/`, `distrib/`,
     `etc/`, `share/`, `tests/`, `tools/`
   - `external/` and `sys/external/`: third-party code by license
     (`bsd`, `mit`, `gpl2`, `gpl3`, `cddl`, ...), vendor imports and local glue
2. **Source control** [notes]
   - git, not CVS: branches, the `trunk` branch, topic branches
   - Vendor branches in git (`vendor/linux-drm`, tags `linux-drm-vX.Y.Z`),
     merging imports into a working branch
   - `$NetBSD$` RCS ids: kept in existing files, not added to new ones
   - Local-only aids via `.git/info/exclude`
3. **Licensing** [notes]
   - NetBSD's no-GPL-in-the-kernel rule and how aiBSD differs
   - Reading SPDX expressions (`GPL-2.0 OR MIT` vs `GPL-2.0 AND MIT`)
   - GPL-only DRM files: build switch, `vendor license`, `vendor kbuild -g`
   - CDDL (ZFS, DTrace) next to GPL code
   - Clean-room rule for compat code: write from documented behaviour,
     never translate GPL sources

## Part II — Building

4. **build.sh** [notes]
   - Tools, distribution, release, kernel, live-image targets
   - `-O`/`-T` object and tool dirs, `-u` updates, `-j`
   - Host compilers: building tools with clang vs gcc; the MPFR
     `_Float128` failure and `--disable-float128`; never mixing
     compilers in one tools dir (make does not track compilers or
     flags; the host LLVM's `values.cur`); when the tools build
     includes the host LLVM
   - `-V` overrides (`MKKMOD=no`, `KERNEL_SETS`, `KERN_SET`, ...)
   - [CTF: type data for DTrace](CTF-type-data-for-DTrace) [written]:
     `ctfconvert`/`ctfmerge` from illumos, the BTF-based merge, strict
     and lenient conversion, how the kernel, fbt and libdtrace read CTF;
     section renumbering when rewriting ELF files
   - [Plan: kernel languages](Plan-kernel-languages): C23, a C++23
     subset as an experiment, exceptions and RTTI tied to ddb and CTF,
     the Rust policy
5. **Kernel configuration** [notes]
   - Config files, `include`/`no`, `options`, attachments
   - `config(8)`/`nbconfig`: `files.*`, `define`, `file`, `makeoptions`,
     `defflag`; per-file `CWARNFLAGS`/`COPTS`
   - Why basenames must be unique across a kernel
   - Kernel modules (`sys/modules`) vs built-in drivers
6. **Set lists and mtree** [notes]
   - `distrib/sets/lists/*`, marking removed files obsolete
   - [How the set tools read the build switches](Building#how-the-set-tools-read-the-build-switches):
     `mkvars.mk`, `MKX11` forced off, components fixed first; stale
     shared-library links in `DESTDIR`
   - `etc/mtree/NetBSD.dist.*`
   - Debug sets
- **[Importing upstream projects](Importing-upstream-projects)** [written]
    - Pristine `dist/` on a vendor branch, license classification, the
      build description; the Kbuild, CMake and meson readers; the kernel
      and BSD make emitters; one merged output for every port; proving
      an import; components and presets
- **[32-bit libraries on amd64](32-bit-libraries-on-amd64)** [written]
  - the compat pass (`MLIBDIR`, `*_MACHINE_ARCH`, `compatsubdir.mk`,
    build order), the `/i386` subdirectories, how ld.elf_so finds them,
    set-list keywords and paths; the x86-64 baseline and the 4-byte
    stack (`-mstackrealign`)
7. **Images and VMs** [notes]
   - The amd64 live image (GPT, EFI, `resize_gpt`/`resize_root`)
   - The test VMs: q35, UEFI without secure boot, NVMe,
     TPM 2.0 over TIS, virtio-gpu, no vIOMMU
   - Growing disks; GPU passthrough candidates **[todo]**

## Part III — Hacking on the kernel

Each chapter: what NetBSD has (structures, handles, lifetimes), what
Linux has for the same job, and how the compat layer makes the Linux
one appear on NetBSD.  [stub] chapters hold verified facts and source
pointers, to be written out.

8. **[Kernel programming basics](Kernel-programming-basics)** [written]
   - What differs from user space (no libc, no FPU, 12 KiB stacks);
     how control enters the kernel: the system call path, errno and
     `ERESTART`, `userret`; execution contexts and "may I sleep
     here?", `cold`, the kernel lock and MP-safe flags; KNF,
     `KASSERT`, `DIAGNOSTIC`; NetBSD positive vs Linux negative errnos
   - Memory: kmem(9), pool_cache(9), `uvm_km_alloc`; user memory
     through `copyin`/`copyout`, `onfault`, SMAP, double fetches,
     ioctl argument copying
   - Time and deferral: ticks and uptime, callout, softint,
     workqueue, kthread; what an interrupt handler may not do,
     `callout_halt` and its interlock; errors and teardown order
9. **Synchronization** (in [kernel basics](Kernel-programming-basics)) [written]
   - `mutex(9)` adaptive vs spin, turnstiles, IPLs; `condvar(9)`,
     `rwlock(9)`; lock order and what LOCKDEBUG checks;
     `pserialize(9)` and its cross-call, deferred frees in batches,
     `psref(9)`, `localcount(9)`,
     RCU emulation; atomics and memory ordering, with worked examples
- **[Debugging the kernel](Debugging-the-kernel)** [written]
    - From a panic message to the bug: what `panic()`, fatal traps,
      double faults and NMIs do; reading a backtrace frame by frame;
      from an address to a source line (`netbsd.gdb`, modules)
    - ddb: getting in, the `ddb.*` knobs, the commands that matter, a
      serial console; crash dumps end to end (dump device, sparse
      dumps, savecore, crash(8), gdb's kvm target)
    - The debug options and their costs: `DIAGNOSTIC`, `LOCKDEBUG`,
      KASAN, KCSAN, KMSAN, KUBSAN, `HEARTBEAT`; kernel histories,
      DTrace, lockstat; VMs with a gdb stub, hardware, KGDB, rump
    - Worked procedures: a deadlock, a lock-order inversion, a
      use-after-free under KASAN, a hang with no panic
- **[System calls and other numbered ABIs](Numbered-ABI-spaces)** [written]
    - `syscalls.master` and what it generates, netbsd32, modular calls,
      versioned calls and compat; sysconf names and option macros;
      library majors, minors, `.expsym` checks and set lists
- **[Linux binary emulation](Linux-binary-emulation)** [written]
    - `sys/compat/linux`: Linux's system call table, the emulation root
      `/emul/linux` and `TRYEMULROOT` lookups, how a Linux ELF is
      recognized, why the modules are never autoloaded
- **[The auxiliary vector and CPU features](The-auxiliary-vector-and-CPU-features)** [written]
    - `elf_populate_auxv`, `_dlauxinfo`, `elf_aux_info` and `getauxval`;
      `AT_HWCAP` on x86 and arm64 (ID fields, AND over CPUs, what EL0
      may use), `/proc/cpuinfo`
- **[Locales in libc, and per-thread locales](Locales-in-libc)** [written]
    - locale objects, `_current_locale()`, `uselocale` and setlocale's
      global scope; the `<ctype.h>` and `MB_CUR_MAX` fast paths and their
      flag; why the dynamic linker stays out of locale state
- **[C++ runtime libraries on ELF](Cxx-runtime-libraries)** [written]
    - libc++, the ABI library and the unwinder; why every C++ link
      names the ABI library; folded vs linker-script layouts;
      `STATICSRCS`, `SHLIB_LDSCRIPT_INPUTS`; how NetBSD's library build
      differs from CMake's
- **[The dynamic linker](The-dynamic-linker)** [written]
    - from `execve` to `main`: `PT_INTERP`, self-relocation, `_rtld`'s
      steps; library search, symbol lookup order and interposition;
      relocation kinds, lazy binding and the PLT; COPY relocations and
      why an exported object's size is ABI; init and fini order;
      `atexit`, `__cxa_atexit`, `__cxa_finalize` and `dlclose`; the
      ELF notes the kernel reads, several PaX notes and `paxctl`
- **[Atomic operations in userland](Atomic-operations-in-userland)** [written]
  - also the compilers' generic helpers: sized and generic paths
    excluding each other, the lock table, `seq_cst` fencing
  - i386's 64-bit compare-and-swap: an indirect function chosen once
    (resolver rules), restartable atomic sequences (`rasctl`, where the
    kernel rewinds, one store at the end: `fistpll`), the compilers'
    `__atomic_*_8` helpers, GCC's dropped 8-byte release, forcing the
    restart in a test
- **[Signals and stack unwinding](Signals-and-stack-unwinding)** [written]
    - how amd64 delivers a signal (`sendsig_siginfo`, the frame, the
      trampoline, `setcontext`); DWARF CFI, CIEs, FDEs and the `S`
      augmentation; the trampoline's and the system call stubs' unwind
      information; libc's unwinder (LLVM libunwind); C++ exceptions'
      two phases and the personality; sanitizers' fast and slow
      unwinders; writing CFI in assembly
10. **[Threads, processes and tasks](Threads-processes-and-tasks)** [written]
    - `proc`/`lwp`, specificdata, kthreads and joining, exit order;
      Linux tasks, pids, kthreads; per-LWP tasks in the compat layer
11. **[Devices and drivers](Devices-and-drivers)** [written]
    - why devices form a tree, enumerated vs described hardware,
      matching and binding, why detaching is the hard part; autoconf
      (`cfdriver`, `cfattach`, `device_t`, softc, deferred
      attach, references); Linux's driver model (kobject, device,
      driver, bus, class, devres); the two `struct device`s
12. **[Files, descriptors and device nodes](Files-descriptors-and-device-nodes)** [written]
    - `struct file`, `fileops`, descriptors, the cdevsw and cloning
      devices (`fd_clone`, `EMOVEFD`); Linux's file/inode/
      `file_operations`, `replace_fops`; Linux files on NetBSD and
      `/dev/dri`; select/poll, kqueue, epoll, and kqueue on Linux poll
      methods
- **[UFS2 between NetBSD and FreeBSD](UFS2-between-NetBSD-and-FreeBSD)** [written]
    - one format, two lineages: the `fs_flags` bits that diverged
      (WAPBL and quota2 vs NFSv4 ACLs and check hashes), what NetBSD's
      mount does with them, why on-disk bits are never renumbered
13. **[PCI](PCI)** [written]
    - how PCI Express works: topology, config space (mechanism #1,
      ECAM), enumeration, BAR sizing and windows, posted writes and
      read flushes, MSI/MSI-X as memory writes, resizable BAR, links;
      attach args, `bus_space(9)`, interrupts, `struct pci_dev` built
      on NetBSD
14. **[Virtual memory, from the ground up](Virtual-memory)** [written]
    - address spaces, map entries, UVM's two layers (objects, amaps of
      anons), copy-on-write, the fault path and its locking, the life of
      a page, the page daemon (clock, intents), swap and where slots are
      recorded; Linux's mm side by side; how the compat layer sits on UVM
    - Reading: Cranor's UVM thesis; Gorman's Linux VM book
    - In depth: **[UVM internals](UVM-internals)** [written] -- a
      page's identity, owners and locks, busy/wired/loaned holds,
      three-valued dirtiness, free lists, buckets and the per-CPU
      cache, reserves, the lazy page-daemon queues (CLOCK and
      CLOCK-Pro) and victim choice, waiting for memory, pools,
      faults and managed mappings, objects' radix trees;
      **[Contiguous physical memory](Contiguous-physical-memory)**
      [written] -- `uvm_pglistalloc`'s paths, the unlocked search,
      page relocation (the reclaim rule, the steps, what the pmap must
      promise), deciding by cause (wait, retry, drain the pools), what
      relocation cannot do, the "uvm contig" counters,
      `vm.fragmentation`, the fragmentation and relocation tests
15. **[Memory and DMA](Memory-and-DMA)** [written]
    - `kmem(9)`, pools, UVM pages and objects, `bus_dma(9)`; Linux
      allocators, pages and folios, shmem, the DMA API; mapping memory
      into processes (`pgo_fault` vs VMAs and fault handlers), taking
      mappings back (pv lists), caching attributes, shrinkers
    - Reading: Cranor's UVM thesis; Thorpe's `bus_dma` paper
16. **[Page tables, TLBs and memory types](Page-tables-TLBs-and-memory-types)** [written]
    - x86-64 paging and entry bits, large pages, TLBs and shootdowns,
      PAT/MTRR memory types and the aliasing rule; NetBSD's pmap, the
      recursive mapping and the direct map; per-page cache attributes
      (M0) as worked example; pitfall: stale translations of page tables
    - Reading: Intel SDM vol. 3 ch. 4 and 11; FreeBSD's amd64 pmap
17. **[Firmware](Firmware)** [written]
    - `firmload(9)` vs `request_firmware()`; xz-compressed images
      (XZ Embedded, single-call); GPU firmware from linux-firmware per
      what drivers declare (`MODULE_FIRMWARE`), sets, builds without it
    - [Bluetooth over a serial line](Bluetooth-over-a-serial-line):
      PL011, chip power on open, H4 and H5 (flow control, low power,
      flight recorder), netbt buffer credits and watchdogs, restarting
      a stopped controller, socket-buffer accounting, A2DP pacing in
      bta2dpd, pairing
    - [Firmware as a service](Firmware#firmware-as-a-service-the-raspberry-pis-videocore):
      the Raspberry Pi's VideoCore mailbox, its GPIO lines and clocks
18. **[Exporting state and events](Exporting-state-and-events)** [written]
    - sysctl, drvctl/devpubd, sysmon vs sysfs, uevents, udev
    - [Plan: kernel observability](Plan-kernel-observability) (O1):
      one CTF-described event stream, exported as OpenTelemetry
19. **[Power management](Power-management)** [written; Linux side abridged]
    - `pmf(9)` vs `dev_pm_ops` and runtime PM
    - [Plan: high-resolution timers and realtime scheduling](Plan-high-resolution-timers-and-realtime)
      (K9): clock interrupts, callouts in time, slack, a deadline class
    - Reading: Kunz, *Writing Drivers for NetBSD*

Also in Part III (unnumbered so the numbering below stays stable):

- **[Time, timers and scheduling](Time-timers-and-scheduling)** [written]
  - timecounters, timehands and windups, precise and coarse reads;
    one-shot clock interrupts and per-CPU queues, kicks; what the tick
    does and the tick count kept by the time; idle CPUs without a
    tick; callouts on the timing wheel and the time tree, placement,
    softclock, halting and lock-bound callouts; soft interrupts as
    threads; sleeping with a timeout; user timers; the scheduler's
    priorities, run queues, decay usage, preemption, placement and
    idle loop; two events traced end to end
- **[USB](USB)** [written]
  - how USB works: hubs, enumeration, endpoints, data toggles and
    sequence numbers, halts, transaction translators, xHCI rings and
    commands; a pipe's queue and one callback at a time, aborting a
    pipe, resetting a device with its driver attached, a lost default
    pipe, explore and detach kept apart; xHCI's halted endpoints;
    usbnet keeping its interface across a reset, the stall watchdog,
    neighbour unreachability detection as a liveness probe; the models
- **[Wi-Fi and net80211](Wi-Fi-and-net80211)** [written]
  - what 802.11 asks of a host (states, frames, ciphers and replay,
    high throughput); the radio and its virtual access points, cloning
    with arguments; two stacks in one kernel; the import's layout
    (pristine dist, compat layer, operating-system layer); locks,
    callouts and `callout_lock_held()`; frames through per-CPU input
    queues and the vap's teardown; allocating where it may fail;
    wtap(4) radios and the tests
- **[Booting and kernel modules](Booting-and-kernel-modules)** [written]
  - boot loader to kernel (bootinfo, priming), module sources and
    classes, init order around autoconf, `_MODULE` pitfalls, module
    properties from `boot.cfg`, Linux module parameters as sysctl;
    how driver modules load themselves (device open, interface
    attributes)
- **[The boot loader](The-boot-loader)** [written]
  - libsa; network boot that adapts (RFC 6298 retransmission timeout,
    Karn's rule, AIMD read sizes, IP reassembly); compressed kernels
    without rereading; efiboot sharing the network with the firmware
    (TPLs, timer events, TSC clock); which interface the kernel boots
    from (bus address, then MAC address for USB adapters); the UEFI
    text console and its accent colour; reading boot.cfg; link
    scripts for images converted by `objcopy` (no `PT_PHDR`)
- **[The console: wscons, vcons, genfb and DRM](Console-and-display)** [written]
  - the layers, tty window size and `SIGWINCH`, resizing in place,
    drmfb and the DRM console client; terminals that outlive the
    console display (parking, adoption, `/dev/console` meanwhile);
    virtual terminals by default on x86; at boot, from the firmware's
    framebuffer to DRM (early console, match priorities, probe after
    root, takeover and give-back; on platform displays, the console's
    heir and mirroring); logins that follow the console
    (`onifconsole`, `kern.consdevs`); the network console (output as
    UDP from the printing context, signed commands, polled USB
    Ethernet in ddb)
- **[Plan: input and seats](Plan-input-and-seats)** (K3, D2): evdev beside
  wscons, HID multitouch, a libseat backend, hotplug for Weston
- **[Plan: audio](Plan-audio)** (M1, M3): audio(4) underneath, PipeWire
  on a native backend, realtime mixing, Bluetooth audio, codecs
- **[Plan: Bluetooth host stack](Plan-Bluetooth-host-stack)** (M3): a
  raw-HCI mode in netbt, Sapphire in user space, the candidates measured

## Part IV — Linux compatibility layer (`sys/external/bsd/{common,drm2}/include/linux`)

20. **How the layer works** [notes]
    - Header overrides first, then upstream; `linux_*` symbol renaming
    - Matching Linux's transitive includes (`pm.h`, `device.h`, `kernel.h`)
    - Namespace clashes: `ALIGN`, `struct rb_node`/`rb_left`, `RB_ROOT`, `free`
    - `IS_ENABLED` with Linux semantics (undefined = off)
21. **Design notes per API** [notes]
    - Wait queues: generation counter, conditions evaluated unlocked, no
      lost wakeups, no destroy, `selinfo` hook for poll
    - `cleanup.h`: `guard`, `scoped_guard`, `__free`, `CLASS`
    - Red-black trees: textbook algorithm on NetBSD's `struct rb_node`,
      augmented callbacks, interval trees
    - `dma_resv`: usage model, packed entries, lockless iteration, poll
    - Fences (inline locks, 64-bit seqnos, detaching ops) and fence arrays
    - Tasks: per-thread `task_struct`, process pids, atomic context,
      exit order
    - `kthread_worker` on ordered workqueues
    - `ww_mutex` with acquire contexts; `iosys_map`; allocation helpers
    - Stubs and why: device tree, debugfs/sysfs, dynamic debug,
      cgroups, kunit, eventfd
22. **Open problems** [notes]
    - GEM backing store: Linux shmem/folios over UVM
    - Task state for sleeping (`set_current_state`, `wake_up_process`)
    - File-descriptor layer

## Part V — The DRM integration

23. **History and the cost of the old approach** [notes]
    - NetBSD's 5.6 import: edits in place, 1,725 `#ifdef`s, unmarked edits
    - Measuring the delta against pristine Linux; classifying hunks
    - What happened to those files upstream by 7.x (rewritten/removed)
24. **The pristine-`dist/` model** [notes]
    - Rules: never edit `dist/`; compat first, glue second, replacement
      files last; generated renames; generated files outside `dist/`
    - `tools/import/vendor` `import`, `verify`, `import.conf` `[paths]`
    - [Importing a new Linux release step by step](Importing-upstream-projects#a-new-linux-drm-release)
    - Shadowing headers: finding them, MIT → upstream, GPL → BSD
      replacement with the same API, deriving an API cleanly
    - Stub policy: fail cleanly, do nothing, or panic — chosen by what
      breaks
25. **Build lists** [notes]
    - The Kbuild reader: evaluating Kbuild, composite objects, NetBSD
      replacements, skipped objects and why, wrapper renaming
26. **What was removed and why** [notes]
    - Legacy DRM (`drmums`), VIA, AGP ioctls; the first-generation DRI1
      drivers and their `drm` module; AGP still works for radeon/nouveau
27. **Drivers** [todo]
    - i915, amdgpu, radeon, nouveau, vmwgfx; firmware; Rust drivers
      (nova, tyr) and what supporting them would take
28. **[Backlog: from working to fully capable](Backlog)**
    - Every stand-in, what replacing it takes; core changes; gates
      before real hardware
29. **[GPU drivers: lessons from amdgpu](GPU-drivers-lessons-from-amdgpu)**
    - A GPU as many processors; IP discovery and block order; the PSP's
      mailbox, ring and trusted memory region; rings, doorbells and fences
    - Memory domains, how the CPU reaches VRAM (BAR or APU carve-out,
      write-combining, HDP), memory types and the GPU's own MMU
    - Failure handling; code shared across operating systems; what
      porting it teaches; a reading order
    - [DRM debug output](DRM-integration#debug-output): categories as
      bit numbers, the `debug` parameter, `boot -x`, amdgpu's DC logging
      and DMCUB diagnostics

## Part VI — Testing

28. **[Compile testing](Testing#compile-testing-while-code-does-not-build-yet)** [notes]
    - The syntax probe (`tools/probe`, temporary) and reading its output
    - [Cross-port kernel builds](Testing#cross-port-kernel-builds)
      [written]: single objects with another port's tools; sizes,
      direct maps, headers; stale build directories
29. **Unit tests** [notes]
    - ATF; rump kernels; private rump libraries and `rumpns_` symbols
      (`tests/dev/usb/t_hid`, `tests/dev/drm`)
    - A rump kernel on the build host (Linux), AddressSanitizer
    - Rump pitfalls: 2 vCPUs, no preemption, cached `curlwp`, implicit lwps
    - Writing stress tests that catch things
    - Host-side randomized harnesses
30. **[System tests](System-tests)** [written]
    - The automated run; the dev VM: install once, copy kernels,
      modules and tests over ssh, clean reboots, a chroot for newer
      userland
    - Consoles for evidence: serial, netcons (boot loader settings,
      per-machine logs, signed commands, ddb over netcons), QEMU's
      monitor for a silent guest
    - The image under test must match the tree: a check per piece
    - Stress tests that exercise their path; event counters
    - Real hardware booted diskless: shared system, per-machine
      overlays, SSH first, clean boots
31. **[Models of kernel protocols](Models-of-kernel-protocols)** [written]
    - Small PlusCal/TLA+ models checked exhaustively (`tests/models`):
      the pool drain handshake, a contiguous request's set-aside pages
    - Keeping a model true to the code: MANIFEST and `check-sync`,
      invariants asserted in the code, labels and constants named after
      the code; broken variants that each property must reject; the
      tool by fit
32. **What each kind of test finds** [written]
    - Contracts, locking, randomized models, postconditions, stress
      loops, a second kernel, pmap stress, module loading

## Part VII — Working with upstreams

32. **Reporting upstream** [notes]
    - Verify against current upstream first; describe fixes in words;
      disclose AI assistance; say whether reproduced
    - Where: NetBSD send-pr/gnats, Linux dri-devel / freedesktop GitLab
    - Drafts are kept outside the tree
33. **Tracking upstream NetBSD** [notes]
    - `trunk` mirrors NetBSD; sync, review rewritten areas, merge
    - [Local changes to imported code](Working-with-upstreams#local-changes-to-imported-code):
      written as upstream code, no labels; found with `git log -- dist`
      and `README.aibsd`

## Tutorials

- [Porting a Linux API to the compat layer](Tutorial-porting-a-Linux-API):
  the task API end to end — find the gap, learn the semantics cleanly,
  map onto NetBSD, implement, test in three loops, commit; plus a
  GPL-shadowed header [written]

## Appendices

- A. [Glossary](Glossary) [notes]
- B. Further reading [notes]: section 9 man pages; Thorpe (bus_dma);
  Cranor (UVM); Kantee (rump/anykernel); Kunz (drivers); McKusick et al.
  (4.4BSD, FreeBSD); NetBSD Guide and Internals (in NetBSD's `htdocs`
  repository, not this one); tech-kern archives
- C. [Source map](Source-map): what is where in NetBSD's sources, and
  what we verified there (gotchas marked) [notes]
