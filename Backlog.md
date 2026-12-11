# Backlog: from working to fully capable

Each step's close-out checks the "revisit when" entries naming it, and
reruns the upstream suites whose failures those entries explain.

Getting DRM running means writing many pieces before the subsystems
they connect to exist.  Each such piece is a deliberate **stand-in**:
it either answers truthfully that something is not supported, or does
what Linux does when the feature is configured out.  It never fails
silently.  This page collects the stand-ins with what replacing each
one takes, so the gap between "works" and "fully capable" stays
visible.

Conventions in the code:

- A stand-in has a comment naming what is missing; unfinished points
  inside real implementations are marked `XXX`.  To list them:
  `grep -rn XXX sys/external/bsd/common sys/external/bsd/drm2/{linux,include,drm}`
  (some date from NetBSD's 5.6 port).
- Policy for the NetBSD core: where its gaps would cripple features
  users notice, change the core ([Plan](Plan-files-mmap-memory-and-attach#core-changes-planned)).
- Before amdgpu attaches to real hardware, have a way in other than
  the screen (SSH, a serial console, or a second GPU for the
  console): when a GPU driver takes the console over and then fails,
  genfb gets the console back only if the firmware's framebuffer
  survived the attempt.

## NetBSD core changes

Numbered as in the [plan](Plan-files-mmap-memory-and-attach#core-changes-planned).

| # | Change | Without it | Revisit when |
|---|---|---|---|
| 3 | userptr: MMU notifiers and page pinning in UVM | no GPU buffers on process memory (Vulkan external memory, compute) |  |
| 4 | In-kernel eventfd | no syncobj eventfd signalling |  |
| 6 | Runtime power management; hybrid graphics ([Roadmap P1](Roadmap#phase-2--the-desktop)) | idle GPUs stay powered; no GPU switching on dual-GPU laptops; D3cold is D3hot |  |
| 7 | HDMI/DisplayPort audio bridge to hdaudio | no audio over HDMI/DP |  |
| 8 | DMA bounce buffers on x86 | devices with DMA masks below the top of RAM fail to map |  |
| 9 | Resizable BAR (BAR and bridge-window reassignment) | the GPU keeps the BAR size the firmware set (256 MiB unless resizable BAR is on in the firmware) |  |
| 10 | A machine-independent DMA tag for system memory | devices with no bus (Linux's faux devices: vgem, vkms) get a per-architecture tag picked in `linux_faux.c` (x86 PCI tags, arm's generic tag); other ports cannot DMA from them |  |
| 11 | Persistent panic log (Linux's pstore) | a panic that resets the machine leaves nothing behind unless a dump device works or the message buffer survives the reset (it does not on every board); APEI ERST is parsed but unused, there is no EFI-variable store, and ipmi(4) logs no panic event to the BMC |  |
| 12 | Parallel CPU bring-up (x86) | application processors start one at a time (`cpu_start_secondary` in `sys/arch/x86/x86/cpu.c`): each gets an INIT IPI, a 10 ms wait and two startup IPIs, and its TSC is synchronized with the boot CPU twice; acpicpu(4) then attaches per CPU.  Boot time grows with the CPU count, by seconds on machines with hundreds of CPUs; Linux starts APs in parallel |  |
| 13 | A static companion to libc, linked by every `-lc` (`/usr/lib/libc.so` as a linker script, as glibc's `libc_nonshared.a`) | clang-built programs using `__builtin_cpu_supports` or `target_clones` do not link: compiler-rt makes `__cpu_model` and `__cpu_indicator_init` hidden so each program carries its own copy, which a shared libc cannot give ([Plan-LLVM-23](Plan-LLVM-23) step 3) | T1 step 4 (target clang) |
| 15 | Locale data with eras and alternative digits (`era`, `alt_digits`) | `strftime`'s `%E` and `%O` forms print the plain ones (no Japanese era years, no `〇` digits), so C++ `std::format` of chrono values in such locales differs from other systems | the locale data import (C23/POSIX conformance pass) |
| 16 | NetBSD extensions libc++ uses stay visible under strict `_XOPEN_SOURCE` (reserved-name aliases of `LC_C_LOCALE` and the `_l` functions) | a C++ program compiled with `_XOPEN_SOURCE` set to 500, 600 or 700 does not compile with libc++ (FreeBSD has the same gap) | the conformance pass that touches `<locale.h>`; rerun libc++'s `xopen_source` tests |
| 17 | Unwind information in the other architectures' system call stubs (i386 next), and in x86_64's remaining assembly: libc's `_resumecontext`, setjmp family, `fp*` functions, `string/` and `stdlib/`; the atomic operations in `common/lib/libc/arch/x86_64/atomic`; ld.elf_so's `_rtld_bind_start` (`rtld_start.S`), which a signal during lazy binding interrupts (ld.elf_so links its atomic operations and `__fork` from `libc_pic.a`, so those follow libc: `__fork` has its rules once ld.elf_so is rebuilt, the atomic operations with the entry above; once ld.elf_so's atomic operations and `_rtld_bind_start` have it, `t_stub_backtrace` should check its steps in ld.elf_so too, which it now only counts, in the fork case) | backtraces from a signal handler stop at the interrupted instruction there (x86_64's system call stubs, generated and hand-written, and `swapcontext` have it).  `_resumecontext` is entered as a return address (`makecontext(3)` stores it as the context function's), so like the signal trampoline its FDE must start a byte early, with the return address undefined (it is the outermost frame) | other architectures' LLVM runtimes; rerun libunwind's suite there |
| 18 | ddb input from a keyboard nothing has attached yet | ddb reads only keyboards whose drivers attached before the panic: a panic during USB device attach (or before it) leaves a machine whose only keyboard is USB, such as one behind a KVM, without input, and a panic before netcons registers leaves no network input either.  A minimal polled path used only when ddb has no input (find an xHCI controller, reset a port, a HID boot-protocol keyboard), as firmware does, would give ddb a keyboard regardless of how far autoconfiguration got | a panic in early attach on a machine reachable only by KVM |
| 19 | libunwind stops before the CFI row located at the address of the frame a signal interrupted (`parseFDEInstructions`, `codeOffset < pcoffset`, for every frame; [Signals](Signals-and-stack-unwinding#the-trampolines-unwind-information)), as upstream LLVM still does; `libgcc` includes that row for signal frames | a backtrace from a handler breaks off or goes astray when the signal hit the instruction right after a stack change (a push, a pop, a frame setup), in any function | upstream answers a report; then rerun `tests/lib/libexecinfo`, where `t_stub_backtrace`'s `through_sigtramp` case is the expected failure for it |
| 20 | Contiguous memory beyond what relocation does ([Roadmap K14](Roadmap#phase-3--developer-platform-and-buses), [Contiguous physical memory](Contiguous-physical-memory)): `uvm_pglistalloc` makes runs by relocating movable pages, and waits, searches again or drains the pools by cause, only for requests that may wait; requests that may not wait get free runs only (the compat `kmalloc` does not wait); kernel memory in use that was allocated among movable pages (page-table pages for the kernel's address space, radix tree nodes, anons, pool cache groups) cannot move and is never given back, so large runs stay rare once memory has been filled; where pages are not relocated (row 31), the aggressive loop is still the last resort | after long uptimes the compat layer's `kmalloc` above a page falls back to scattered kmem memory ([Memory and DMA](Memory-and-DMA#runs-above-a-page)), which `dma_map_sg` refuses and virtio sends page by page, and large `alloc_pages` orders fail. Measure: "linux kmalloc" / "contig fallback", UVM's "uvm contig" counters ("failed, could not wait", refusals by reason, waits, pool drains) and `vm.fragmentation` / `vmstat -F` ([Contiguous physical memory](Contiguous-physical-memory#measuring-it)) | the "contig fallback" or "failed, could not wait" counter grows in real use; unmovable pages are grouped (K14 (c)) |
| 21 | Namespaces: aiBSD's own isolation facility, a BSD design after FreeBSD's jails, Linux's namespaces and Plan 9's per-process name spaces ([Roadmap K12](Roadmap#phase-3--developer-platform-and-buses)); `compat_linux` then maps `unshare`, `setns` and `clone`'s `CLONE_NEW*` flags onto it | no isolation beyond chroot and the security models (NetBSD has no jails); Linux programs that make namespaces fail, among them Steam's container runtime (pressure-vessel, which needs user namespaces), so no Steam or Linux games under emulation ([Roadmap X2](Roadmap#phase-3--developer-platform-and-buses)); C5's containers have nothing to build on | the native design is written; then the Linux namespace calls, with Steam as the test |
| 22 | aarch64 kernel code patching, the counterpart of x86's hot patching (`x86_hotpatch`, `sys/arch/x86/x86/patch.c`): patch sites recorded in a section next to the LL/SC sequences of the kernel's atomic operations (`common/lib/libc/arch/aarch64/atomic/`); at boot, once every CPU's `ID_AA64ISAR0_EL1` is known, each site is rewritten with the LSE instruction and a `ret` if **all** cores have LSE (cores of different types in one system can differ). The write goes through a temporary writable mapping, followed by `dc cvau`, `ic ivau` and `isb`; modules are patched when they load. The same table then serves PAN and per-core errata, and barrier removal on uniprocessor kernels (as `HP_NAME_NOLOCK` does on x86). Rule from measurement: single operations (add, swap, and, or) gain about 2x with LSE, contended or not; single LSE operations also stay flat as contending threads are added, where LL/SC grows 2 to 4 times. Contended compare-and-swap depends on the core design: on some designs a spin lock taken with `casa` is 2 to 7 times slower than with an LL/SC loop for short critical sections when the contending threads share one core cluster (on its performance and its efficiency cores alike), more when they span both clusters, and equal for long critical sections; on Arm-designed cores it is roughly a wash, within about 2 times either way depending on the core and the thread count (LSE ahead on the small cores, behind on the mid-sized ones), and spin locks are within noise. So single operations are always patched, and compare-and-swap sites are chosen per core type (from `MIDR_EL1`): the patch table carries that as a condition of its own, beside "all cores have LSE". Such benchmarks pin their threads, never run more spinning threads than there are cores, and compare variants within one run, because clock scaling moves the absolute numbers. Userland is not part of this: libc already carries compiler-rt's outline atomics with `AT_HWCAP` detection for both compilers ([Atomic operations in userland](Atomic-operations-in-userland)) | kernel atomics are LL/SC on every CPU: the LSE half of `common/lib/libc/arch/aarch64/atomic/__aarch64_lse.S` is compiled out (`_HAVE_LSE` undefined) and the kernel has no `__aarch64_have_lse_atomics` | many-core aarch64 server hardware is in scope (lock-heavy benchmark before and after) |
| 23 | aarch64 kernel locks that never contend with compare-and-swap on one word. **Spin locks** (`__cpu_simple_lock`, spin mutexes) become ticket locks: a CPU takes a number with one atomic add (`ldadd` where LSE is present) and waits for its turn, so they are fair by construction and waiters do not crowd one word with read-modify-writes. **Waiting** uses an exclusive load and `wfe` (`sevl` first) in place of `SPINLOCK_BACKOFF`'s `yield` loop: the core sleeps until the exclusive monitor sees the lock's cache line change, then rechecks. That saves power and cache-line traffic, and a release needs no explicit `sev`, because the store to the monitored line wakes the waiter. **Adaptive mutexes and rwlocks** use queued spinning (MCS-style): each waiter spins on its own queue node, only the head of the queue watches the lock word (with the same `wfe` wait) and takes it; a waiter still gives up and sleeps when the owner goes off CPU. Single atomic operations stay as row 22 has them. Prior art: XNU on arm64 (MCS-queued adaptive spinning with load-exclusive and `wfe`, ticket spin locks; APSL, so a design reference only) and Zircon (LL/SC spin locks with `sevl`/`wfe`; MIT). Rule from measurement: on some core designs contended LSE compare-and-swap is several times slower than LL/SC, and a store prefetch before it does not help; on others the two are about even. Locks that avoid contended compare-and-swap on one word make that choice moot, so this row comes before row 22's per-core compare-and-swap patching | aarch64 uses the generic `sys/sys/common_lock.h` simple lock, an atomic-exchange test-and-set retried in a tight loop; adaptive mutexes (`sys/kern/kern_mutex.c`) and rwlocks (`sys/kern/kern_rwlock.c`) spin on `atomic_cas` with `SPINLOCK_BACKOFF`, whose hook on aarch64 (`sys/arch/aarch64/include/lock.h`) is only `yield`. Under contention this is unfair, every waiter hits the lock word, and nothing waits in a low-power state | many-core aarch64 hardware is in scope, together with row 22: lock-heavy workloads (builds, networking) before and after, and fairness over many repetitions, since single short runs vary too much to judge it |
| 24 | High-resolution, tickless timers ([Roadmap K9](Roadmap#phase-1--toolchain-and-graphics-in-parallel)) | timers are tick-granular: callouts fire on the periodic hardclock tick (`hz`, 100 on most ports), so nothing fires sooner than 10 ms and every timeout rounds up to whole ticks; a protocol timer that adapts to its round trip cannot go below one tick (H5's retransmission timeout, fixed today, once it adapts through [`adapt_timeout`](Plan-high-resolution-timers-and-realtime#aibsds-own-contributions)), and the tick wakes idle CPUs | the timer core lands |
| 25 | A one-shot backend for DTrace's cyclics ([plan K9](Plan-high-resolution-timers-and-realtime#design), layer 1) | DTrace profile probes are quantized to statclock: the cyclic backend (`external/cddl/osnet/dev/cyclic/*/cyclic_machdep.c`) only records the requested expiry in `reprogram()`, and the cyclics are polled from `statclock()` through `cyclic_clock_func[]`, so `profile-997` and faster fire at the statclock rate | layer 1 of the timer plan lands |
| 26 | One self-describing kernel event stream ([Roadmap O1](Roadmap#phase-3--developer-platform-and-buses), [plan](Plan-kernel-observability)) | kernel messages are plain text in the message buffer (severity, subsystem and device only as conventions in the text); counters are spread over sysctl, envsys, `evcnt` and vmstat; tracing is DTrace alone; nothing correlates them or exports them in a standard form | O1's first steps land (structured log records) |
| 27 | Core kernel headers C++-clean ([plan](Plan-kernel-languages#what-it-takes)) | as C++23 with the kernel's flags, `sys/pslist.h` (`new` as a parameter name, implicit `void *` conversion) and `sys/timearith.h` (`restrict`) fail with clang, and also `sys/sdt.h` and `sys/atomic.h` with GCC, so no kernel C++ can include them. | the C++ experiment starts; recheck with LLVM 23 and GCC 16 |
| 28 | C++ runtime support in the kernel ([plan](Plan-kernel-languages#what-it-takes)) | no `operator new`/`delete` over kmem, no `__cxa_pure_virtual`, no `.init_array` constructors at boot or module load | the C++ experiment starts |
| 29 | CTF for C++ ([plan](Plan-kernel-languages#c-exceptions-and-rtti-with-ddb-ctf-and-recovery)) | CTF has no kinds for classes, bases, vtables, namespaces or template instantiations, so C++ code would be untyped for ddb, DTrace and the event stream | the C++ experiment shows kernel C++ is adopted |
| 30 | A `free(1)` command: a one-screen memory summary in Linux's column layout (total, used, free, shared, buff/cache, available, and a swap line), with `-b`, `-k`, `-m`, `-g` units and `-h` for human-readable sizes. It reads the counters `vmstat -s` reads (the `vm.uvmexp2` sysctl, `struct uvmexp_sysctl`) and the swap list `swapctl` reads, and maps UVM's page classes onto the columns: anonymous pages (`anonpages`, active and inactive alike) are used, the file and executable caches (`filepages`, `execpages`) are buff/cache, and wired memory gets a column of its own | memory use takes three tools: the `Memory:` line of `top -b`, `vmstat -s` (in pages) and `swapctl -l` for swap, while scripts and people used to Linux reach for `free` first; FreeBSD has none in base either (only as a package) | any userland tools pass; the command is small and self-contained |
| 31 | Page relocation on ports not yet declared: relocation runs only where the port defines `PMAP_PAGE_PROTECT_SYNC`, the promise that `pmap_page_protect(pg, VM_PROT_NONE)` has taken effect on every CPU when it returns ([Page tables](Page-tables-TLBs-and-memory-types#what-pmap_page_protect-promises)); x86 and aarch64 declare it, no other port yet | `vm.contig.relocate` is off and read-only there: contiguous requests that may wait go from the free pass to the aggressive loop, which can take all free memory and still fail | a port's pmap has been checked and the relocation tests have run on it |
| 32 | The kernel built with clang (23, the in-tree LLVM) as well as with GCC ([Roadmap T1](Roadmap#phase-1--toolchain-and-graphics-in-parallel): base builds with either compiler). In place: with `HAVE_LLVM=yes` amd64 GENERIC builds and links with CTF; i386 GENERIC and evbarm GENERIC64 build and link (without CTF so far); all amd64 kernel modules build. What it took, by class: (1) duplicate `inline`, only in files built with the Linux compatibility headers: `linux/compiler.h` redefines `__always_inline` to include `inline` (Linux's meaning), and NetBSD headers included after it write `__inline __always_inline`; C allows the repetition and clang warns, so the warning is ignored by a pragma where the macro is redefined, and no NetBSD header changed; (2) GCC-only warning flags in DRM's Linux warning profile go through `CC_WNO_MAYBE_UNINITIALIZED` / `CC_WNO_DANGLING_POINTER`, and clang adds `-Wno-gnu-variable-sized-type-not-at-end` (radeon's SMC tables); (3) ACPICA's default `ACPI_TO_INTEGER` and `ACPI_OFFSET` subtract a null pointer; `platform/acnetbsd.h` defines them with a cast and `__builtin_offsetof`; (4) kernel-wide for clang (`Makefile.kern.inc`, `bsd.kmodule.mk`): `-Wno-error=unused-but-set-variable` and `-Wno-error=unused-but-set-global` (61 sites in inherited code, still reported), and `-Wno-unterminated-string-initialization` (fixed-width fields without a terminator, filled from literals: Rock Ridge tags, msdosfs entries, SCSI inquiry patterns, ACPI names, the chacha constant, two audio device names); (5) single fixes in a handful of files -- among them a `const` that had landed on a 32-bit pointer member itself (`const netbsd32_charp mel_path`) instead of on what it points to, removed; dtrace glue prototypes (also on i386, aarch64, mips); `create_singlethread_workqueue` passing its name as an argument -- and imported dtrace and zfs code with clang's names for already-disabled warnings; amdgpu's FPU flags (`-mno-soft-float` undoes the kernel's `-msoft-float`); (6) aarch64: clang's assembler names `ID_AA64ZFR0_EL1` and `ID_AA64SMFR0_EL1` only with SVE/SME enabled, so they are read by encoding; (7) CTF: libdwarf read `DW_FORM_strx2` as one byte ([CTF](CTF-type-data-for-DTrace#reading-dwarf-rules-worth-knowing)). (8) Modules: clang links them with lld, which places link-set bounds written between the sections of a relocatable link differently from GNU ld; the module script now defines them inside each set's section ([Booting and kernel modules](Booting-and-kernel-modules)). Booted: amd64 only. A clang test kernel without CTF runs the kernel, libc system call, libpthread, dev and tmpfs tests with no failure the GCC kernel does not show. A clang test kernel with CTF (42,897 types, 31,097 functions, 13,509 data objects) boots to multi-user, the GCC-built dtrace modules load into it, and DTrace reads its types: `sizeof` and `offsetof` of kernel structures, `curthread->l_proc->p_comm`, `print()` of a `struct socket` argument with member names and types, aggregations over fbt arguments and system calls, `profile` with kernel stacks (hand-run scripts). Clang-built modules load into the clang kernel on amd64: 111 of the 127 not built into the test kernel, the DRM set and amdgpu (unloaded and loaded again) among them, and none fails with clang that loads with GCC ([System tests](System-tests#mixing-toolchains)). Not yet: CTF with clang on i386 and aarch64, and those kernels booted; a clang kernel booted in the pre-push run (it is built there, with CTF, but the image boots the GCC kernel); the clang-only paths (KMSAN and the like under `HAVE_LLVM`); the DTrace test suite on the clang kernel. Follow-ups: GCC 15 and later warn about unterminated string initialization under `-Wextra` too, so with GCC 16 those fields get a `__nonstring` attribute macro in `sys/cdefs.h` instead of the clang-only flag (every site the flag covers was listed with the warning forced on; all are intended fixed-width fields except the audio device names, [below](#wireless-audio-and-bluetooth)); the 61 set-but-unused sites are reported, not fixed | clang kernels with CTF run on amd64 only, and the pre-push run only builds one (a clang compile or CTF-conversion break is caught before a push, a clang-only run-time fault is not), so test machines cannot yet each run a kernel from a different compiler as routine | a clang kernel with CTF boots and passes the kernel tests on amd64, then aarch64 and i386, and runs in the pre-push run |
| 33 | Isolating a block while a contiguous request clears it ([Contiguous physical memory](Contiguous-physical-memory#what-is-not-isolated-while-a-run-is-cleared)) | pages a request has emptied and then frees -- on giving way to another request, or on giving a run up before it has been short of memory -- go back to the general free lists, where an allocation that never moves can take them and spoil the run | K14's grouping step ([Roadmap K14](Roadmap#phase-3--developer-platform-and-buses) (c)): unmovable allocations in regions of their own |
| 34 | Sharing what is reclaimable between waiting contiguous requests | two requests waiting for memory at once can split what the page daemon frees, so that one gives up where both could have been served one after the other | the K14 census baseline shows contiguous requests waiting together in real use |
| 35 | An exact unlocked look at a page just allocated | for an instant after allocation a page can look like a kernel page (no owner yet) to the unlocked candidate check, so a candidate worth waiting for (only another request's pages in it) goes uncounted in that search; a request fails over it only with repeated bad luck | the unlocked search is reworked or "failed" shows requests lost this way |
| 36 | Counting a candidate lost to a busy page at the unlocked look | a page busy at the unlocked look rules its candidates out without being counted as a page in use (nor as another request's), so it does not lead to a repeated search the way a busy page met while moving does | the same |
| 37 | Priority through the contiguous allocator's turns | a request waiting for its turn to search lends the request that has it no priority, as waiting on a mutex can: a high-priority thread can wait behind a low-priority one's search | the tickless timers and realtime latency work ([Roadmap K9](Roadmap#phase-1--toolchain-and-graphics-in-parallel)) measures it |
| 38 | CLOCK-Pro beyond an experimental option: its open faults and gaps are listed under [CLOCK-Pro page replacement](#clock-pro-page-replacement-experimental) | CLOCK-Pro (`options PDPOLICY_CLOCKPRO`) is opt-in and not fit to be relied on; CLOCK is the policy in use | someone wants CLOCK-Pro as more than an option |
| 39 | The contiguous allocator's tags on 32-bit ports | the tag code (both halves of the 64-bit offset carry the tag, so a torn read is harmless) compiles -- a full i386 kernel builds, and the files build for 32-bit Arm -- but has never run | K14's 32-bit port run (step 4 of its order) |
| 40 | A constructor for hand-built DMA segments: a `bus_dma_segment_t` made from an address and a length, so that a half-filled one cannot be written ([Memory and DMA](Memory-and-DMA#segments-are-part-public-part-private)) | every site that builds segments by hand must remember to zero them first; arm, aarch64 and riscv no longer read a private field from them, but other ports' loaders have private fields of their own | the next site that builds segments by hand |
| 41 | A temporary mapping for raw-loaded, non-coherent segments outside the direct map on 32-bit arm, made at load time ([Memory and DMA](Memory-and-DMA#segments-are-part-public-part-private)) | such a segment panics at its first sync; the mapping cannot be made at sync time, which can run in interrupt context | a 32-bit arm kernel runs a DRM driver for a non-coherent device |
| 42 | Move the remaining users of the "`node->sysctl_num` after `sysctl_createv()`" idiom to `sysctl_createv_num()` ([State and events](Exporting-state-and-events#netbsd)): about 270 uses in about 95 files under `sys/`, a mechanical change | each such use has a window of a few instructions in which a sibling's creation can move the array; most run single-threaded at attach, so this is tidiness and safety for late or modular attachment, not a known failure | the next sweep over sysctl users, or a driver that creates nodes after boot or from a module |
| 43 | wscons: reset a screen's graphics mode when the process that set it exits, not only on the last close; and make `VT_WAITACTIVE` fail, not wait, when the switch it waits for was refused ([Console and display](Console-and-display#x-on-the-console)) | a program that dies in `WSDISPLAYIO_MODE_DUMBFB` or `MAPPED` leaves its screen in that mode while a getty keeps it open; `VT_ACTIVATE` to it then fails and a server waiting in `VT_WAITACTIVE` hangs | the console/VT work is next touched |
| 44 | Clean the cache of a page when an uncached (write-combining) mapping of it is entered, or at allocation for buffers that will be mapped so ([Memory and DMA](Memory-and-DMA#why-a-skipped-sync-loses-data-on-a-non-coherent-device)) | the DMA sync at mapping time is the only place a new page's cached zero-fill is written out; a driver that maps a buffer for the device lazily, after the program has written it through an uncached mapping, has the sync write the zeros over the data | the next shmem-based Arm GPU driver is ported |
| 47 | `MKLDSCRIPT` on earm (read, not observed): the module link there goes through the trampoline rules in `bsd.kmodule.mk`, which never pass the generated script to the linker | the DRM modules' link-set bounds stay undefined on earm and resolve against the kernel's | the DRM modules are loaded on 32-bit Arm |
| 48 | dbcool and if_mpls fail to load with "Unable to affix module" (error 8), built with either compiler | the two modules cannot be loaded; not looked into | the next module-loading round |
| 49 | The cache-attribute change and its callers: `pmap_page_set_cacheattr()`'s contract -- no `pmap_enter()` of the page may overlap the call -- is the callers' to keep, shown by the MemType model ([Models of kernel protocols](Models-of-kernel-protocols)); every caller keeps it (fresh pages changed before they are mapped, or changed under the object's reservation, which the fault handler also takes) (a managed mapping in the kernel's pmap is the owner's and is changed with the page) | a caller that maps a page while its type changes gets a mapping of the old type beside a direct-map alias of the new one | a caller found not to keep the contract, or the decision that the pmap should not depend on its callers: then the guard (`MemType_guard`: a changing mark under `pp_lock`, `pmap_enter()` failing while it is set) |
| 50 | To check (read, unverified): page relocation does not carry a non-default cache mode to the new page | -- | the same |
| 51 | WAPBL and a failed cache flush: `wapbl_write_commit()` logs the result of `wapbl_cache_sync()` and writes the commit header anyway (`vfs_wapbl.c`, inherited) | where a failed flush means lost writes, ignoring it is unsafe (the HoldReplay model fails on it, [Models of kernel protocols](Models-of-kernel-protocols)); with K16's layer a reset never shows as a failed flush, but a flush that fails for another reason still does | K16 is built, or a flush failure for another reason is seen |
| 54 | Cache-mode change on i386, which has no direct map: changing a page away from write-back changes the owner's mappings but flushes nothing through them ([Page tables](Page-tables-TLBs-and-memory-types#worked-example-per-page-cache-attributes-m0)) | stale write-back lines of the page may remain; matters only on CPUs without self-snoop | the next i386 cache-mode work |
| 55 | Kernel-governed clock domains for est, powernow, odcm and `cpufreq_dt` (device-tree operating points), and the rest (tegra, exynos, scmi, loongson, powerpc) on the frequency layer ([Power management](Power-management#cpu-clock-rates-the-frequency-layer)); Intel HWP (hwp(4)) and ACPI P-states (acpicpu(4)) are on it | each keeps a knob of its own and no policy; `cpufreq_dt` has no test hardware here | `subr_cpufreq.c` goes once its users have moved |
| 56 | Users of the frequency layer's requests besides the sysctl `min`/`max` ([Power management](Power-management#cpu-clock-rates-the-frequency-layer)): a thermal ceiling (envsys, thermal zones), a floor for display or audio | nothing lowers the rate for heat or holds it up for a deadline | a thermal zone driver or a latency-sensitive driver needs it |
| 57 | Per-thread, rate-corrected load tracking in the scheduler ([Power management](Power-management#cpu-clock-rates-the-frequency-layer)) | the kernel-governed input is a per-CPU busy share evaluated at the tick; a tickless idle CPU is handled by decaying its last value; big/little placement has nothing to go on | the tickless timer work ([Roadmap K9](Roadmap#phase-1--toolchain-and-graphics-in-parallel)) or K1's scheduler work |
| 58 | An energy model of a frequency domain ([Power management](Power-management#cpu-clock-rates-the-frequency-layer)) | the layer knows rates only, not their cost | power work on a platform that suspends with the layer in use |
| 65 | Preferred-core order (acpicppc(4), [Power management](Power-management#acpicppc4-acpi-cppc)) is read but not used by the scheduler | the scheduler does not prefer the cores the firmware ranks first | the scheduler's topology and capacity work (K1) |
| 66 | acpicppc(4) untested paths ([Power management](Power-management#acpicppc4-acpi-cppc)): resume, and CPPC without autonomous selection on hardware (its rate arithmetic is checked by `tests/models/acpi/CppcRates.run.c`) | those paths have not run | such a machine is at hand, or S3 resume works (row 64) |
| 60 | Idle-state selection ([Power management](Power-management#cpu-clock-rates-the-frequency-layer)) | no design yet; idle states are not chosen by the next timer | K1's idle work |
| 61 | hwp(4) beyond amd64: i386 has `hwp` in GENERIC, built but not booted; the ARM acpicpu path is built but untested (a clang-built amd64 kernel has run with hwp) | hwp is exercised on amd64 only | an i386 boot, or an ARM machine with ACPI P-states |
| 63 | Performance profiles: named sets of preference, floor and ceiling per power source (mains, battery), with defaults sensible without any daemon -- the kernel knows the power source, and a laptop on battery leans to moderate rates -- and userland only choosing the profile ([Power management](Power-management#cpu-clock-rates-the-frequency-layer): preference, requests, the firmware switch) | without one, the rate policy does not change with the power source | after a survey of other systems; links to idle-state selection (row 60) and later to display, disk and radio power settings |
| 64 | ACPI S3 resume on amd64: suspend to RAM completes ("entering state S3") but resume does not return, on two different machines (an Intel laptop with its root over a USB network adapter, an AMD desktop with an onboard adapter and the amdgpu module loaded), independent of the frequency drivers.  The AMD machine, an AM5 desktop board, does not resume under any system tried -- NetBSD's own kernel, aiBSD and Linux -- and changing its firmware settings makes no difference; the cause there is open.  On the Intel machine where it stops is not investigated: the firmware's wake vector, CPU restore, device resume, DRM resume, the NFS root | no suspend to RAM on amd64; the resume paths of the frequency layer and its drivers (hwp(4), acpicpu(4), acpicppc(4); rows 61 and 66), of tpm(4), and of DRM and the console cannot be tested | before the hwp(4) and acpicpu(4) resume paths can be called tested ([Power management](Power-management#cpu-clock-rates-the-frequency-layer), [Console and display](Console-and-display)) |
| 67 | A network root does not survive its interface re-attaching ([Roadmap K16](Roadmap#phase-3--developer-platform-and-buses), point 8; [Storage and networking gaps](Roadmap#storage-and-networking-gaps)) | after the boot interface detaches and attaches again (a USB network adapter reset or replugged) it comes back without the address the kernel set at boot, so the NFS root stays unreachable; no failover to another interface | the kernel applies the recorded boot configuration again when the same interface returns |

## CLOCK-Pro page replacement (experimental)

CLOCK-Pro (`sys/uvm/uvm_pdpolicy_clockpro.c`, `options
PDPOLICY_CLOCKPRO`) is an optional page replacement policy beside the
default CLOCK, experimental here ([UVM internals](UVM-internals#two-policies-two-meanings-of-queued)).
For every row: revisit when someone wants CLOCK-Pro as more than an
option.

| Gap | Now | Full capability |
|---|---|---|
| Queue flags under one lock | `pqflags` are updated in places without the page's interlock, racing with the intent flags set under it | every update of `pqflags` under the page's interlock (or provably separate bits) |
| Missed reference bits under contention | moving a reference bit out of the pmap only tries the page's and the owner's lock, so under memory pressure about four in ten attempts miss and the bit waits for the next look | the page daemon's own hands wait for the owner's lock again, only the fault path tries; modelled first ([ClockProLock](Models-of-kernel-protocols)), then measured |
| The algorithm unmodelled | hot and cold pages, the test period, the three hands, the adaptive cold target and non-resident tracking are not modelled, and the implementation has not been compared with the published description; only the trace simulator (`regress/sys/uvm/pdsim`) exercises it | a model of the algorithm and a reading against the paper |
| CLOCK against CLOCK-Pro on real workloads | the two have been compared only in the simulator, on synthetic traces | measured on running kernels with real workloads (the K14 census baseline gives one) |
| Tested only on request | the push gate builds and tests a CLOCK-Pro kernel only when asked | a CLOCK-Pro kernel in every pre-push run |

## Bridges to NetBSD subsystems

| Stand-in | Now | Full capability |
|---|---|---|
| Console framebuffer mapping (drmfb) | X's `wsfb` driver cannot map the console framebuffer (`mmap` refused), and the DRM console does not answer `WSDISPLAYIO_GTYPE`, which `wsfb` needs | map the fbdev shadow with deferred-I/O damage tracking and answer `WSDISPLAYIO_GTYPE`; X normally uses DRM itself (modesetting) |
| virtio: shared memory regions | no host-visible memory for virtio-gpu (blob resources mapped from the host); NetBSD's virtio_pci does not map shared-memory capabilities | parse and map them in virtio_pci; `virtio_get_shm_region` |
| virtio: dma-buf sharing between virtio devices | buffers are not shared by UUID with other virtio devices (e.g. a virtio video decoder) | an importer on the Linux virtio bridge |
| VM window size to the guest | the console can follow output changes (`hw.drm2.console_follow`), but a SPICE viewer sends its window size only to the guest agent (spice-vdagent, over a named virtio-serial port), so a resized window never reaches virtio-gpu | named ports in viocon(4) (`VIRTIO_CONSOLE_F_MULTIPORT`; it drives one port now), the `com.redhat.spice.0` channel, and a small agent announcing `VD_AGENT_CAP_MONITORS_CONFIG` |
| vkms devices beyond the default | Linux creates more vkms devices (with chosen planes, CRTCs, connectors) through configfs, which NetBSD lacks; `vkms_configfs.c` is replaced and only the default device exists | a NetBSD way to create them (a `drvctl` command or sysctl), feeding vkms's `vkms_config` |
| libudev for compositors | DRM output changes reach drvctl as `device-change` events (`HOTPLUG=1`, ...), but libudev-bsd (pkgsrc) passes on only attach and detach | map `device-change` to udev `change` with the keys as properties (offer upstream) |
| Console in the debugger | ddb draws into the shadow, which nothing copies to the display while the system is stopped | DRM's panic screen (`drm_panic`), or a synchronous copy in polling mode |
| Moving the console at run time | the console stays on the display it attached to: the first DRM driver's drmfb, or genfb.  When the console display is detached by force (a GPU driver taking over), its open terminals wait and the next console display under the same unit takes them over ([Console and display](Console-and-display#terminals-outlive-the-console-display)); a console GPU driver cannot be unloaded (its display's detach is not forced and is refused), and when any other display detaches, its screens are revoked and the sessions on them end | screens independent of displays, moved by command or when their display goes away ([plan, item 10](Plan-files-mmap-memory-and-attach#console-and-display-roadmap)), as Linux's `con2fbmap` maps consoles to framebuffers |
| A getty on a line that stops being a console | init(8) starts and parks `onifconsole` lines as the console devices change, but a getty or login session already running on a line that stops being a console keeps running until its session ends ([Console and display](Console-and-display#logins-that-follow-the-console)) | console switching at run time matters |
| Console after a failed GPU attach | when a GPU driver that took the console over fails to attach, the compat layer detaches it and reattaches genfb as the console (`linux_pci_give_back`); genfb draws into the firmware's framebuffer, so the console is visible again only if the driver had not yet changed the mode or the scan-out address; otherwise the machine runs with a dark console.  The console's terminals survive the switch when genfb's display takes them over under the same unit ([Console and display](Console-and-display#terminals-outlive-the-console-display)) | the failed driver's teardown restores the display state it found (mode, scan-out address) before genfb takes over, or the console waits for the driver's display to be up before moving off genfb |
| Unloading the console's GPU driver | refused while it carries the console (as Linux refuses while fbcon is bound) | its screens move to another display first (plan, item 10) |
| hwmon (`linux_hwmon.c`) | devices exist, attributes not shown | GPU temperatures, fans, power as envsys(4) sensors in envstat(8) ([Roadmap](Roadmap), G6) |
| Backlight (`linux_backlight.c`) | devices work for the driver | wsdisplay's brightness parameter sets them |
| sysfs | attributes and ksets accepted, not shown | the useful ones (power profiles, clocks, RAS counters) through sysctl or a device interface; AMD's SMI library (`amd-smi`) reads them through a backend over that interface (G6) |
| debugfs | no files | if exposed, guarded by kauth(9) and the securelevel (`security_locked_down`) |
| Device core dumps | freed at once | written somewhere a user can collect after a GPU hang |

## Compat layer gaps

| Gap | Effect |
|---|---|
| One Linux file installed at several descriptors keeps its offset and non-blocking flag per descriptor (`fd_install`, `linux_file.c`; [compat layer](Linux-compatibility-layer#files--linuxfsh-linuxfileh-linux_filec)) | Linux keeps both once in the file; harmless while the only files installed twice are dma-bufs (no read or write); a file with read or write installed twice needs offset and flag in one place first. Revisit when a second kind of file is installed at more than one descriptor |
| `boot -x` presets the DRM debug mask (`__drm_debug`, in `drm_init()`, `sys/external/bsd/drm2/drm/drm_module.c`) to `DRM_UT_DRIVER` as a value, a holdover from the 5.6 headers' mask values; with the current bit numbering that is `BIT(DRM_UT_CORE)` | `boot -x` enables the DRM core's debug messages instead of the drivers' `drm_dbg()` output (amdgpu's DC and DMCUB diagnostics among them); set `debug=` explicitly ([DRM integration](DRM-integration#debug-output)) |
| `kmalloc` above a page for a caller that may not sleep (`KM_NOSLEEP`: `GFP_ATOMIC`, `GFP_NOWAIT`, `__GFP_NORETRY`; or interrupt context) that finds no cached run of its size (`linux_kmalloc_large`, `sys/external/bsd/common/linux/linux_slab.c`) | it gets kmem memory, only virtually contiguous: correct for buffers only the CPU touches, wrong for buffers given to a device, which `dma_map_sg` refuses.  amdgpu makes about 67 such allocations in one boot on an integrated-GPU laptop (the "contig fallback" counter, [Memory and DMA](Memory-and-DMA#runs-above-a-page)); compaction (core row 20) would not help them, since they may not wait.  Full capability: a small reserve of runs per size, refilled in thread context, or knowing which of these buffers reach a device.  Revisit when a fallback buffer is seen reaching `dma_map_sg` or the virtio bridge |
| A virtio request with more segments than its queue holds (`lvio_vq_add` in `sys/external/bsd/drm2/linux/linux_virtio_netbsd.c`) | refused with `E2BIG`, as the virtio standard caps a request, indirect table included, at the queue size (Linux's ring sends longer indirect requests and QEMU takes them). virtio-gpu only `WARN_ON`s a failed `virtqueue_add_sgs` (`virtgpu_vq.c`), so the refused buffer's fence never signals and the submitting process waits for ever. Rare, since buffers up to 4 MB are physically contiguous runs and so map to few segments. Full capability: the bridge completes a refused buffer with an error, so its fence signals, or splits it into requests that fit. Revisit when a Mesa workload submits more than 4 MB at once, or virtio-gpu runs on a hypervisor other than QEMU |
| MSI-X table not restored after a device reset | MSI is preferred, so only drivers needing more than 32 vectors are affected; a warning says so |
| No PCIe error reporting (AER) | drivers' error handlers are never called |
| Root port lookup sees only the bridge directly above | a GPU behind a PCIe switch finds no root port (link-speed decisions) |
| `arch_phys_wc_add` programs an MTRR when the kernel has `options MTRR` | Linux makes it a no-op when the PAT is in use, since the mapping is already WC; here, with DRM built in, it spends a variable MTRR, and for an aperture above 64 GiB the 36-bit mask (`mtrr_mask_value`) makes the range also cover low RAM, rewriting the firmware's MTRR layout.  Modules are unaffected (no `opt_mtrr.h`) |
| One NUMA node | memory is not placed near the GPU on multi-socket machines |
| No peer-to-peer DMA, no device-memory pages (HMM) | GPUs share memory through RAM; no shared virtual memory for compute |
| No VRAM cgroups (dmem) | no per-group VRAM limits |
| Xen dom0 not detected | GPU passthrough paths for dom0 are not taken |
| Modules pulled in as dependencies stay loaded after the module needing them fails or unloads: the DRM modules decline automatic unload (`MODULE_CMD_AUTOUNLOAD` answers `EBUSY` or "not audited") | they hold their own dependencies' references until unloaded by hand (`modunload`); nothing leaks |
| Threads made with Linux's `kthread_run` are woken by `kthread_stop` only from `schedule_timeout`; one blocked in `wait_event` notices on its next wakeup or timeout | stopping such a thread can take as long as its poll interval |
| Statically defined rate limits (`DEFINE_RATELIMIT_STATE`) get the default 5 second interval: their interval is written with `HZ`, not a constant here | a static limit with another interval behaves as if it were 5 seconds |
| `idr_alloc`, `idr_preload` and `idr_remove` use plain kmem(9), which may not be used in interrupt context (the xarray takes its nodes from an IPL_VM pool cache) | none today: no driver changes an idr from an interrupt handler; one that did would panic a DIAGNOSTIC kernel |
| `linux_reset_lookup` (`sys/external/bsd/drm2/linux/linux_clk.c`) turns every failed reset lookup into `-EPROBE_DEFER`, while clock lookups tell a controller that has not attached yet from a bad specifier (`fdtbus_clock_get_err`) | a reset that can never be found makes its driver wait for a deferred probe that cannot succeed, instead of failing at once; resets need the same distinction as clocks |
| `__MUTEX_INITIALIZER` cannot initialize a NetBSD mutex; each such mutex needs `mutex_init` from glue (amdgpu's `mgpu_info.mutex` has it) | a new static mutex inside a structure must be added to its driver's glue |

## Driver features configured off

In `kconfig_netbsd.h` and the drivers' own configuration headers:

- **ACPI for DRM** (`CONFIG_ACPI`): on for amdgpu and radeon (VBIOS
  from VFCT and ATRM, the ATIF and ATCS methods; display and AC events
  reach them through acpivga(4) and acpiacad(4)); off for the DRM core
  and the other drivers: ACPI video and backlight, nouveau's ACPI
  methods, hybrid-graphics switching (ATPX, `CONFIG_VGA_SWITCHEROO`),
  AMD's Wi-Fi interference mitigation, Apple's gmux.
- **amdkfd**, the ROCm compute interface (`CONFIG_HSA_AMD`).  Full
  capability: KFD ported (`/dev/kfd`, its topology as a `sysctl` tree)
  with ROCr, HIP and the ROCm libraries on it ([Roadmap](Roadmap), G4);
  shared virtual memory needs HMM and core change 3.
- **GCN 1.0/1.1 in amdgpu** (`CONFIG_DRM_AMDGPU_SI`, `_CIK`; radeon
  drives them meanwhile), **ACP** audio, **ISP** camera.
- **AGP** (`CONFIG_AGP`): radeon and nouveau run AGP cards as PCI
  cards.  Full capability: Linux's AGP backend interface
  (`agp_backend_acquire`, `agp_allocate_memory`, ...) on `agp(4)`, and
  TTM's `ttm_agp_backend.c`.
- **nouveau**: SVM (`CONFIG_DRM_NOUVEAU_SVM`, needs HMM and core change
  3); the NV04-era CH7006/SIL164 TV and TMDS encoders (separate Linux
  modules; there is also no i2c driver binding, below); Tegra's
  integrated GPUs (`CONFIG_NOUVEAU_PLATFORM_DRIVER`, FDT).  Their
  IOMMU and clock calls (`iommu_map`, `clk_set_rate`,
  `tegra_dev_iommu_get_stream_id`) fail cleanly or are unreachable
  until an IOMMU API (roadmap K2) and FDT attachment exist.
- **i2c driver binding**: `i2c_new_client_device` makes clients but
  nothing binds Linux i2c drivers to them, and `request_module` finds no
  Linux module aliases; drivers take their "no driver" paths (nouveau:
  no external thermal sensor, no TV encoder).
- **GPL-free builds** (`MKDRM_GPL=no`, the kernel option
  `DRM_NO_GPL`) need BSD replacements for the GPL-only sources
  (`vendor kbuild -g`, and for amdgpu `amdgpu_vkms.c` and
  `dmub_abm_cacp.c`, which has no licence statement and is treated as
  GPL).  Such a build does not link yet: GPL-only core helpers have no
  BSD fallback -- `drm_gem_framebuffer_helper`, `drm_gem_atomic_helper`,
  `drm_gem_ttm_helper` and `drm_hdcp_helper`.  Clean-room BSD
  replacements for them are being written; once they are in, CI gains
  a build with the switch off, so the GPL-free configuration stays
  linkable.

## Drivers

bochs (QEMU's display) works; ast (ASPEED server displays) builds and
loads but is untested on hardware, and needs BSD replacements for its
two GPL DisplayPort files to build without `MKDRM_GPL`.  amdgpu runs
on real hardware, discrete and integrated GPUs; radeon on a GCN-era
integrated GPU.  Known open points there: display-firmware (DMCUB)
errors reported at start on one integrated GPU, a display-pipe wait
timeout when a CRTC is disabled (`optc31_disable_crtc`), and DRM's core
warning that radeon's planes offer alpha formats without a blend mode
(not yet checked whether Linux prints it too).  nouveau builds, loads and
unloads, untested on hardware.  i915 is not yet ported to 7.3
(its display code moved to `display/`; it also needs `i915_mm.c`
handled and shmem GEM), and its old `i915drmkms` module does not build:
Intel machines keep the firmware framebuffer.
Then vmwgfx; Rust drivers (nova) if a GPU generation would otherwise go
unsupported.

NetBSD's own ARM display drivers (Rockchip, Allwinner, TI, Tegra, and
the HDMI/DP bridges and panels they use) are on 7.3's API and
build-tested only: QEMU emulates none of these display blocks.  They
need testers with boards.  Known gaps there:

- **No reserved memory for scan-out buffers.**  These controllers have
  no IOMMU, so each buffer must be one physically contiguous range (a
  4K XRGB buffer is about 32 MiB).  NetBSD's old drivers reserved a pool
  at attach (Allwinner's carved from the firmware framebuffer); DRM's
  DMA GEM helper allocates from general memory when a buffer is made.
  The console's buffer is made at boot and should succeed; a buffer
  made later (a compositor, a mode change) can fail once memory is
  fragmented: `DRM_IOCTL_MODE_CREATE_DUMB` or GEM allocation returns
  `ENOMEM` although free memory is plentiful.  Way forward: a
  contiguous reservation at boot that `dma_alloc_*` draws from, as
  Linux's CMA does (`cma=` / the device tree's `linux,cma` node), in
  NetBSD's bus_dma or UVM, not per driver.
- **TI LCDC**: no vblank interrupt, so page flips complete immediately
  (no tearing protection).

Linux's vc4 drives the Raspberry Pi's display (module `vc4drm`,
`sys/external/bsd/drm2/vc4/`) over HDMI.  Its stand-ins:

| Stand-in | Now | Full capability |
|---|---|---|
| ASoC and HDMI audio (`sound/soc.h`, `sound/hdmi-codec.h`, `sound/dmaengine_pcm.h` in `sys/external/bsd/drm2/include`) | registrations succeed and do nothing; the `hdmi-audio-codec` device is made but never binds, so there is no sound over HDMI | an audio(4) bridge for DRM HDMI audio, shared with amdgpu and radeon ([core change 7](#netbsd-core-changes)); meanwhile the firmware's audio (vcaudio) is the stand-in; revisit with display audio ([Roadmap M2](Roadmap#phase-2--the-desktop)) |
| CEC (`media/cec.h`) | types only; CEC is off | a CEC driver interface |
| DMA engine (`linux/dmaengine.h`) | no channels; requests fail with `-ENODEV` (only vc4's HDMI audio asks) | a bridge to the device-tree DMA controllers (`bcmdmac` here), together with HDMI audio |
| Clock providers (`linux/clk-provider.h`) | registering a clock returns `-EOPNOTSUPP` (only vc4's DSI registers one) | clocks registered by Linux drivers become fdt clock providers |
| MIPI DSI | `vc4_dsi.c` is not built and `vc4_dsi_driver` matches nothing (`vc4/vc4_netbsd.c`); HDMI does not need it, DSI panels such as the Pi's own touchscreen do | `drm_mipi_dsi.c` and a DSI bus that panel drivers attach to |
| BCM2711 DVP (`sys/arch/evbarm/rpi/rpi_fw.c`) | rpidvp uses the HDMI clocks and resets as the firmware set them up | revisit when the HDMI clocks or resets must change at run time |
| BCM2711 HDMI DDC (`bcmhdmiiic`, [Console and display](Console-and-display#hdmi-20-modes-and-the-ddc-bus-bcm2711)) | a real driver, with SCDC and reads continued across E-DDC segments; left: the segment path is untested on hardware (no sink with more than two EDID blocks), the bus speed is left as the firmware set it, the controller's auto-i2c block is unused, and the second port is untested | revisit when a sink with more EDID blocks or a second monitor is at hand, or another bus speed or automatic SCDC polling is needed |
| 4:2:0 output on BCM2711 HDMI | the output path does RGB and YCbCr 4:2:2/4:4:4 but no 4:2:0, so a sink that offers 4K at 60 Hz only as 4:2:0 runs at 30 Hz; believed a hardware limit, not verified here | revisit if the hardware is shown to do 4:2:0 |
| Autoconfiguration of the HDMI device-tree nodes | vc4drm drives both HDMI blocks, but the kernel reports their two device-tree nodes as "not configured" at every bus rescan (cosmetic) | the nodes are claimed by the driver that drives them, and rescans are quiet |

Linux's v3d drives the 3D GPU of the BCM2711 and BCM2712 (module
`v3ddrm`, `sys/external/bsd/drm2/v3d/`):

| Stand-in | Now | Full capability |
|---|---|---|
| GPU memory in 4 KiB pages | v3d's super pages (64 KiB and 1 MiB GPU mappings) need shmem backed by transparent huge pages, which the shmem GEM helper here does not provide, so every buffer is mapped in 4 KiB pages | shmem backing in large physically contiguous pages, which needs contiguous allocation in UVM ([core change 20](#netbsd-core-changes)) |
| debugfs and GPU statistics | debugfs is not built; the sysfs GPU statistics file shows nothing; Linux's per-client view, DRM's fdinfo, has no counterpart either (procfs has no `fdinfo`) | GPU usage per client and system-wide through sysctl or a device interface, with the other sysfs attributes ([Bridges](#bridges-to-netbsd-subsystems)) |
| Real power-down of the 3D core (BCM2711) | after first use the core stays powered; "off" is its bus bridge closed and the core held in reset by the PM block's reset bit ([Firmware](Firmware#firmware-as-a-service-the-raspberry-pis-videocore)); the firmware did not answer a request to power the core down, nor any request after it, and the cause is not established | a power-down that the firmware answers, and the core powered off when idle; revisit with suspend and power work on the Pi |
| Userspace for vc4 and v3d | Mesa's aarch64 build has v3d, vc4 and kmsro; both the display node and the render node give the hardware renderer, and GBM surfaces are flipped on the display without X; dma-buf sharing between the two devices is used for scanout buffers | X with glamor (next row) ([Roadmap R4](Roadmap#raspberry-pi-track-evbarm)) |
| A desktop session on the Raspberry Pi 4/400 | X runs with glamor on the paired display device and 3D core ([Console and display](Console-and-display#x-on-the-console)); input and a session -- a window manager, or the default Weston session -- are not set up on that board | input and a session on that board ([Roadmap R4](Roadmap#raspberry-pi-track-evbarm)) |
| A Mesa client's "failed to get driver name for fd -1" under X | a message only, from Mesa itself and independent of the operating system: in GLX's DRI3 screen set-up (`src/glx/dri3_glx.c`, `src/loader/loader.c`) the client gets the X server's device through DRI3 Open, and the loader tries to open that device's render node to see whether another render device is preferred; a display-only device has none, so the function returns before it sets the display-device descriptor, the caller finds it different from the render descriptor (it is still -1) and asks for the driver of descriptor -1; nothing follows from it | Mesa is changed or updated upstream; Mesa's sources stay pristine, so there is no local patch |
| A full-screen GL client on BCM2711 at 3840x2160 reaches about 10 frames/s | windowed at 400x400 the same client runs at 60 frames/s synchronised to the refresh; the cause is not examined (fill rate, or the frame being copied instead of flipped) | the Weston and Mesa client work |

The Raspberry Pi platform code (`sys/arch/evbarm/rpi/`,
`sys/arch/arm/broadcom/`):

| Stand-in | Now | Revisit when |
|---|---|---|
| Loading modules by hand after boot | evbarm kernels run at securelevel 1 after boot, so a module not loaded at boot cannot be loaded by hand; amd64 GENERIC is built with `options INSECURE` (securelevel -1) | a default chosen for the Pi kernels: `INSECURE` as on amd64, or modules listed for boot |
| Seeing early boot on the Pi | the console appears only when the DRM framebuffer attaches, so a hang before that shows nothing on the screen | an early serial or firmware-framebuffer console |
| SD card detect on BCM2711 | an empty SD slot counts as an autoconfiguration error, because the card-detect line is not used | the next pass over sdhc(4) and the SD/MMC code |
| Firmware mailbox replies (`rpi_property`) | only the buffer's status code is checked, as Linux and FreeBSD do; the firmware leaves the per-tag response bit clear on requests it carries out, so callers check their own status fields; verified on BCM2711 only | other Pi models can be tested |
| Power-off through the `gpio-poweroff` line | the driver is in place for a Raspberry Pi 400, untested on hardware (powering off has to be watched at the board) | the next hands-on session with the board |
| Firmware GPIO expander (rpifwgpio) | drives the lines that drivers ask for, but attaches no gpio(4) bus, so its lines have no names and no gpioctl(8) access, and nothing powers a chip off after detaching its driver | a gpio(4) bus with the `gpio-line-names`, the lines drivers hold (`BT_ON` by `fdt_serdev`, `WL_ON` by `mmc_pwrseq_simple`, `GLOBAL_SHUTDOWN` by `gpiopoweroff`) marked busy, and a detach-then-power-off control through drvctl; needed for radio control ([Roadmap P1](Roadmap#phase-2--the-desktop)) |
| Serial bus bridges | no line discipline speaks a UART-to-I2C or UART-to-SPI bridge's protocol, so sensors behind such a bridge are unreachable; the item is one that attaches iic(4), spi(4) and gpio(4) below the tty, so existing sensor drivers attach unchanged. The USB counterpart exists: umcpmio(4) (MCP2221, MCP2210) gives iic(4), spi(4) and gpio(4) | a board or HAT ([Roadmap R2](Roadmap#raspberry-pi-track-evbarm)) needs a sensor reached only through a UART bridge |
| tpm(4) paths that have not run ([Firmware](Firmware#tpms-two-register-interfaces-one-driver)) | CRB start methods other than those of an AMD firmware TPM and Intel PTT (Pluton among them), and the suspend and resume path with a TIS TPM | such a TPM is at hand, or S3 resume works ([core change 64](#netbsd-core-changes)) |
| Bluetooth patch files other than BCM4345C5 | the shipped BCM43430A1, BCM43430B0, BCM4343A2 and BCM4345C0 files and their per-board links are checked for format only; btattach(8)'s `bcm43xx` setup checks every command's status and has run only with BCM4345C5: a refused reset only warns, while a refused or unanswered patch-file command or a refused final speed stops it ([Firmware](Firmware#bluetooth-patch-files-btattach-and-broadcom-uart-controllers)) | boards with those controllers (Raspberry Pi 3, Zero W, Zero 2 W, Compute Module 4) can be tested |

## Firmware

GPU firmware comes from linux-firmware, per what the drivers declare,
installed xz-compressed ([Firmware](Firmware#where-gpu-firmware-comes-from)).
Still open:

| Gap | Now | Full capability |
|---|---|---|
| Firmware per machine | the `gpufw` set installs every file of every driver (about 100 MiB) | the installer installing what the GPUs it finds need, or a utility fetching matching files by PCI ID |
| Network adapter firmware (`rtl_nic`) | no firmware set beyond the GPUs' carries linux-firmware's `rtl_nic` files; ure(4) runs its chips up to the 8156B on their built-in firmware, without the optional patch files Linux loads for them, and cannot drive the 8157 or 8159, which need firmware | an `rtl_nic` firmware list and set from linux-firmware, built and installed like the GPU ones; ure(4) loading the 8157/8159 firmware (OpenBSD's loader as the reference, checking its file layout against linux-firmware's), and the optional patch files where they fix bugs we hit |
| i915 | no Intel firmware installed | DMC, GuC and HuC with the i915 port |
| Firmware outside linux-firmware's resolution | the per-driver copies under `external/<vendor>/` and `sys/dev/microcode/` are imports of their own, updated by hand from linux-firmware and the Raspberry Pi sources (current now, but each ages on its own) | resolved by `firmware.sh` like the GPUs' ([Roadmap F4](Roadmap#phase-2--the-desktop)) |
| Stock NetBSD kernels | a NetBSD kernel cannot read aiBSD's `gpufw` (its firmload has no xz) | offer xz support in firmload to NetBSD |

## Build tooling

The CTF tools are illumos's, with a BTF-based merge
([CTF](CTF-type-data-for-DTrace)).

| Stand-in | Now | Full capability |
|---|---|---|
| Generated Mesa Makefiles: objects rebuilt when their flags change | an object does not depend on the generated Makefile that holds its flags, so a regeneration that changes only `-D` flags leaves stale objects (an empty kmsro driver list, for one); objects older than their Makefile are removed by hand ([Importing](Importing-upstream-projects#not-handled-yet)) | objects depend on their Makefile, with the generator leaving unchanged files untouched, or meta mode; revisit when the generator is next changed |
| A module's `ioconf.c` and the `files.*` it includes | `share/mk/bsd.kmodule.mk` regenerates a module's `ioconf.c` when its `.ioconf` changes, not when a `files.*` that the `.ioconf` includes does; a module built with the stale file loads, registers nothing and never attaches ([Booting and kernel modules](Booting-and-kernel-modules)) | `ioconf.c` depends on every file its `.ioconf` includes |
| `libdtrace` on osnet's `libctf` | `libdtrace` links `external/cddl/osnet/lib/libctf`, built from osnet's pristine `dist/`; the tools' `libctf` (`external/cddl/illumos-ctf/lib/libctf`) is private | one `libctf`: link `libdtrace` with illumos's library (checking the API `libdtrace` uses), make it public, and stop building osnet's |
| Module CTF not uniquified against the kernel | each module's final `ctfmerge` (`share/mk/bsd.kmodule.mk`) merges only the module's own objects, so every module carries full type data, repeating the kernel's (`struct proc`, `struct lwp` and the headers they pull in) | merge modules with `ctfmerge -d` against the kernel, so a module keeps only its own types and names the kernel as parent; fbt's type walk (`external/cddl/osnet/dev/fbt/fbt.c`, `fbt_typoff_init`) then resolves parent type ids in the kernel's container, and `libdtrace` imports the parent under the name the module records (`dt_module.c`). Take the module's label from the parent's topmost label (`ctf_label_topmost`) instead of recomputing `CTFLABEL`: a release bump between the kernel build and a module build otherwise makes the labels disagree and the merge fails (`ECTF_LCONFLICT`).  A merge with `-d` takes illumos's pairwise path, not the BTF deduplication (`ctf_merge.c`), so measure its cost per module |
| `libdtrace` reads module CTF from files | D programs get a module's types from `/stand/<machine>/<osrelease>/modules/<name>/<name>.kmod`, assumed to be the loaded module; a module loaded from elsewhere, or a mismatched module tree, has no types for D ([CTF](CTF-type-data-for-DTrace#dtrace-in-user-space-what-loads-and-where-types-come-from)) | get the loaded module's CTF from the kernel, as fbt does through `mod_ctf_get()` (an ioctl or sysctl exporting it, or per-module sections in `/dev/ksyms`) |
| binutils and gdb without zstd | the tools build configures them `--with-zstd=no` (`tools/binutils/Makefile`, `tools/gdb/Makefile`), and the target `libbfd`'s `config.h` leaves `HAVE_ZSTD` undefined (`external/gpl3/binutils`, `external/gpl3/gdb`), although `tools/libzstd` and `external/bsd/zstd` are in the tree: `objdump`, `readelf`, `ld` and gdb cannot read or write zstd-compressed debug sections (`ELFCOMPRESS_ZSTD`, `--compress-debug-sections=zstd`) | link both against the in-tree zstd; revisit with the toolchain work ([Roadmap](Roadmap) T1/T2) |
| `bootaa64.efi` does not link with binutils 2.46 | gnu-efi's `elf_aarch64_efi.lds` has no `PHDRS` command and places `.text` at address 0, so the program headers `ld` writes lie outside every loaded segment ("PHDR segment not covered by LOAD segment"; [The boot loader](The-boot-loader#link-scripts-an-elf-that-never-boots-as-elf)) | a link script that lists only loaded segments (gnu-efi's newer scripts, or a local copy beside `dist/`); revisit with the evbarm builds |
| LLVM host tools, all or nothing | `tools/llvm` builds the whole generated host build (`external/apache2/llvm/host`: clang, lld, every target, the LLVM tools) whenever `MKLLVM` or `MKLLVMRT` is set, and with `EXTERNAL_TOOLCHAIN`; the LLVM 13 tools built only the tblgen programs for `MKLLVMRT`-only builds (Mesa's LLVM, no clang) and for external toolchains, so those builds now spend far longer and more disk in the tools stage ([LLVM 23 plan](Plan-LLVM-23) step 2) | build only what the build needs: the tblgen programs (and the libraries they link) when clang is not wanted, the full set with `MKLLVM`; the generated tree's `SUBDIR` levels allow a target list per case |

## Testing

- **Loading real modules in the test VM**: the CI image is built
  with `MKKMOD=no`, so no test loads a module; a test on an image with
  modules that loads the DTrace set and a GPU driver and checks they
  work ([Testing](Testing#device-tests)).
- 32-bit processes: an ATF test running i386 DRM programs (checked by hand: query, dumb buffers, mmap, modeset through `drm_compat_ioctl` work); needs a DRM device in the test VM.
- The full `/usr/tests` run in the test VM with the DRM kernel.
- libc++'s atomic wait polls with `nanosleep` on NetBSD (two of its
  lost-wakeup tests hang); a futex backend is written and offered
  upstream, and comes into the tree with that answer
  ([Plan-LLVM-23](Plan-LLVM-23) step 3).  Revisit when upstream
  answers; rerun `std/atomics` and `std/thread`.
- clang header modules (`-fmodules`) with libc++: redefinitions in
  libc++'s `<wchar.h>` on NetBSD (113 tests of libc++'s suite).
  Revisit when the C23 headers change `<wchar.h>`.
- Real hardware, AMD and Intel, once amdgpu attaches (after the gates
  above).

- **t_contig's served cases**: `relocate_served_same` cannot tell the same pages given to both requests from two runs; the evidence that memory was short is a system-wide counter ("waits for memory to relocate to"), not the request's own; a round in which the tester's competing thread took pages of the run is void and repeated (twice at most). Revisit when the tester can see a request's own state.
- **`tests/sys/uvm` has no pdsim test**: the page replacement simulator (`regress/sys/uvm/pdsim`) checks the policies' lock assertions as it runs, but no ATF test builds and runs it.
- **The pre-push run boots amd64 GCC kernels only**: it builds the test kernel a second time with clang, CTF included, but does not boot it ([core change 32](#netbsd-core-changes)), and builds no 32-bit kernel.
- **KMEM_PATTERN in the CI kernel**: `options KMEM_PATTERN` exists ([Debugging the kernel](Debugging-the-kernel#kmem_pattern-the-same-wrong-answer-every-time)); it is to be turned on in the CI kernel configuration (a second kernel with the complementary pattern finds what the first cannot). Revisit when the CI kernel configuration is next changed.
- **Host-side unit tests for arm's bus_dma** (`sys/arch/arm/arm32/bus_dma.c`): loading, merging, coherent segments and the sync paths run in a user process under a sanitizer, with the cache operations recorded rather than done. Still open; of the nets for this class it is the only one that would point at the reading line itself.
- **A model of the buffer-page hand-off**: a buffer object's page, the device's page table, the program's mapping, and the cache-state protocol between them (zero-fill through the cached direct map, the sync that writes it to RAM, uncached use), so that a skipped or misplaced sync is a failing property ([Models of kernel protocols](Models-of-kernel-protocols)).
- **The installed CTF tools on other ports**: `ctfconvert`, `ctfmerge` and `ctfdump` as installed have been run on amd64 only (`tests/usr.bin/ctfconvert`); on a big-endian port and on the 32-bit ports they are unverified. Revisit when the test runs on those ports.
- **Kernels with DRM built in** are not built by CI; module builds hide
  problems only a compile directory shows (include order, flags per
  attribute).  GENERIC, with `radeon` and `nouveau` built in, belongs
  in the CI kernel builds.
- **drmctl(8) in CI**: ATF tests running `drmctl list`, `modes`,
  `get`/`set`, `show -t 1` and `flip -t 1` on vkms in the CI image;
  overlay planes (the `-i` box composed by the display engine through
  a plane's `alpha` property) are not exercised by any test yet.
- **drmfb(4)** has no manual page.
- **netcons**: rge(4), re(4) and the usbnet(4) drivers provide the
  `nco_send`/`nco_poll` hooks, no other driver (no wireless one); the
  first interface to register is the one used, whichever it is, and
  the console starts without a `netcons=` line too, sending broadcast.
  To come: the boot interface by default, more named on the
  `netcons=` line, every wired interface only when asked (`all`), a
  wireless one never unless named, as the console's text would go to
  whatever network the machine joins.  The configuration comes only from the x86 boot loader's
  bootinfo (no sysctl or boot flag on other ports); there is no
  netcons(4) manual page yet, although the header and boot loader
  comments refer to one; and the receiving and signing tools are not
  in the tree ([Console and display](Console-and-display#the-network-console-output-that-survives-a-hang)).
  Commands are text, and `input` feeds characters into ddb's line
  editor, which loses leading characters and stops at the pager; the
  structured command layer ([Roadmap H2](Roadmap#phase-3--developer-platform-and-buses))
  replaces it with ddb commands as requests and tagged replies.
- **Leak checks** for driver load/unload cycles: pool counters
  (`vmstat -m`) are too noisy with per-CPU caches; a kernel with
  allocation tracking would give a definite answer.

## Graphics userland

Mesa 26 behind libglvnd ([Plan-Mesa-26](Plan-Mesa-26)).

| Stand-in | Now | Full capability |
|---|---|---|
| Mesa 21.3 outside x86 | `HAVE_MESA_VER` is 26 on x86_64 and i386 wherever LLVM is built (and for amd64's 32-bit compat libraries); every other architecture, and x86 without `MKLLVMRT`, still builds Mesa 21.3 and its libGL without glvnd.  Mesa 21.3 and 19 no longer use LLVM (their LLVM code was for LLVM 13), so those builds have no llvmpipe, r300, r600 or radeonsi, only softpipe and the drivers without LLVM | a generated Mesa 26 configuration for every architecture that builds X, then Mesa 21.3 and 19 retired ([Plan-Mesa-26](Plan-Mesa-26) step 6) |
| Old `i965` entries in `/etc/drirc` | Mesa 26 builds crocus and iris, which replaced 21.3's i965; the `drirc` postinstall item removes `driver="i965"` entries as gone | such entries carried over to crocus or iris, by the hardware generation they apply to, rather than removed |
| Mesa asks `F_DUPFD_QUERY` only on Linux | the kernel has `fcntl(F_DUPFD_QUERY)`, but Mesa (`src/util/os_file.c`, in `dist/`) asks it only on Linux, so `os_same_file_description` has no way to ask (NetBSD has no `kcmp` either) and radeonsi and the VA front end warn that they cannot tell whether two DRM descriptors share one open file, and cannot tell | Mesa asks wherever the headers define it (proposed upstream), or a replacement file once the meson reader takes replacements |
| glvnd's EGL does not recognise NetBSD's libX11 | to tell whether a pointer passed to plain `eglGetDisplay` is an X11 `Display *`, libglvnd's `libEGL` compares one of its fields with `_XAllocID` from `dlopen("libX11.so.6", RTLD_NOLOAD)` (`src/EGL/libegl.c`, line 189 in 1.7.0).  NetBSD's libX11 is `libX11.so.7`, so the lookup always fails, glvnd never takes such a display as X11, and the choice falls to Mesa's own platform detection | a local patch to that name in glvnd's `dist/` (on the patch stack), not a `libX11.so.6` link |
| Mesa 26 debug set entries | the `debug` set entries for glvnd's and Mesa 26's libraries were written with the others, but no `MKDEBUG=yes` build has checked them | a `MKDEBUG=yes` distribution with `checkflist` |

## Wireless, audio and Bluetooth

| Stand-in | Now | Revisit when |
|---|---|---|
| Audio device names that fill their fields | `struct audio_device`'s name, version and config are fixed 16-byte arrays a driver may fill completely (two drivers have 16-character names, eap and gcscaudio); the audio layer copies each with a terminator before setting device properties, but userland that prints them with `%s` relies on the next field starting with a NUL, so a name could run into the next field's text | bounded prints in audioctl and the other readers, or the names shortened |
| Wi-Fi without protected management frames | net80211 has no 802.11w, so no driver offers WPA3 (SAE) or protected deauthentication; bwfm(4) sets the firmware's `mfp` mode to none | WPA3 and PMF ([Roadmap N4](Roadmap#phase-2--the-desktop)) |
| Bluetooth A2DP | bta2dpd(8) sends SBC only, set up by hand per device through a pad(4) pseudo-device; nothing routes or switches audio by itself | A2DP from the user-space host into PipeWire ([audio plan](Plan-audio#design), [Bluetooth plan](Plan-Bluetooth-host-stack#design)) |
| Bluetooth voice | btsco(4) carries HSP/HFP voice at 8 kHz mono (narrowband) | Bluetooth audio ([Roadmap M3](Roadmap#phase-2--the-desktop)) |
| Bluetooth on Zero 2 W boards with the SYN43430A1 controller | its patch file is not distributed (licence); it is fetched and installed by hand ([Firmware](Firmware#bluetooth-patch-files-btattach-and-broadcom-uart-controllers)) | the file is offered under a licence that allows redistribution |
| Bluetooth pairing | legacy PIN pairing only: no Secure Simple Pairing in netbt or bthcid(8); the PIN is set per device with btpin(1); devices that require SSP do not pair | the user-space host stack, which pairs with SSP ([plan](Plan-Bluetooth-host-stack#design)) |
| Bluetooth link encryption | encryption is opt-in per program (`-m encrypt`); profiles set up by hand, such as bta2dpd(8), run authenticated but unencrypted unless asked; PIN-derived keys are weak | links encrypted by default with SSP keys, in the user-space host ([plan](Plan-Bluetooth-host-stack#design)) |
| Bluetooth over a UART with H4 | btuart(4) speaks H4, which has no checksums or retransmission: a byte lost on the line desynchronizes the stream and can lose Number Of Completed Packets events; btuart resynchronizes after a bad header and netbt closes links whose ACL buffers are not returned, but data is lost | the H5 transport ([Roadmap M3](Roadmap#phase-2--the-desktop)) |
| No sound server | programs use audio(4) directly; desktop programs that expect PipeWire or PulseAudio fall back or stay silent | PipeWire on audio(4) ([Roadmap M1](Roadmap#phase-2--the-desktop), [plan](Plan-audio)) |
| PipeWire on NetBSD | no native audio(4) backend (only OSS-style shims exist for the BSDs) and no realtime priority for its data thread | the audio(4) backend and the deadline class ([audio plan](Plan-audio#design)) |
| Bluetooth Low Energy and LE Audio | netbt has no LE (it never sends HCI Set Event Mask, so the LE Meta event stays masked), no SMP, GATT, ISO channels or LE Audio profiles, and no codecs beyond SBC | the user-space host stack ([plan](Plan-Bluetooth-host-stack)) |
| H5 link establishment and retransmission | link establishment at startup can take several attempts; the retransmission timer is a fixed 250 ms against a round trip of about a millisecond | `adapt_timeout(9)` ([timer plan](Plan-high-resolution-timers-and-realtime#aibsds-own-contributions)) and a look at link establishment ([Bluetooth plan](Plan-Bluetooth-host-stack#what-exists)) |
| Bluetooth volume | no AVRCP, so a sink's volume keys and absolute volume do not reach the source; bta2dpd(8) `-V` raises the gain by 1 or 2 bits before encoding and cannot lower it | an AVRCP target with SetAbsoluteVolume ([Bluetooth plan](Plan-Bluetooth-host-stack#design)) |
| A2DP Delay Reporting | bta2dpd(8) accepts the sink's Delay Report but does not offer the Delay Reporting capability in Set Configuration, so sinks that report only when it was negotiated never do, and 500 ms stands in for their delay ([Bluetooth over a serial line](Bluetooth-over-a-serial-line#a2dp-from-bta2dpd)) | the capability is offered in Set Configuration |
| Flow control with H5 | btattach's `bcm43xx-3wire` type sets no `CRTSCTS`, so H5 runs without RTS/CTS; the controller's receive FIFO is protected only by H5's out-of-frame XON/XOFF, which stops just the bytes not yet in the UART ([Bluetooth over a serial line](Bluetooth-over-a-serial-line#h5-bthfive)); H5 with RTS/CTS is untested | H5 with RTS/CTS is tested and made the default where the board wires the lines |
| H5 restart on the host side | after the host restarts the H5 link (link establishment starting over) without power-cycling the controller, the controller keeps its old sequence numbers until it is power-cycled | H5 work resumes |
| BCSP and a stopped controller | bcsp(4) has no dead hook: a controller that stops is not reported, and btattach(8) does not restart it | someone needs BCSP |
| Two A2DP streams over H5 | with two streams at once the controller stops answering: retransmissions reach the retry limit, link establishment restarts, and SYNC is never answered; cause not yet known | the cause is found |
| Bluetooth controllers bound by a program, not the kernel | `fdt_serdev` only powers a chip described in a UART's device-tree child node while the tty is open ([Bluetooth over a serial line](Bluetooth-over-a-serial-line#chips-behind-a-serial-port-and-their-power)); btattach(8) still opens the line, selects the line discipline with `TIOCSLINED` and loads the firmware. The attach side exists: line disciplines already attach autoconf devices below the tty (btuart, bthfive and bcsp through `config_attach_pseudo`, sunkbd and sunms giving wskbd and wsmouse, hpf1275a giving wskbd, irframe). The item: the child node's compatible selects and attaches the line discipline inside the kernel (Linux's serdev model), with firmware loading moved into the kernel or into a helper devpubd(8) starts, so that a board's controller comes up without btattach. Open points: what holds the tty open inside the kernel; restart after a dead controller (today btattach's close and reopen power-cycles the chip); a user override | the Pi image ([Roadmap R1](Roadmap#raspberry-pi-track-evbarm)), or btattach's restart path is reworked |
| bwfm(4) receive sequence numbers on SDIO (`if_bwfm_sdio.c`) | one `rx seqnr expected ... got ...` mismatch logged under load, not reproduced; harmless so far | it repeats |

## Input and seats

| Stand-in | Now | Revisit when |
|---|---|---|
| Input events through wscons only | no evdev, so upstream libinput and compositors on it cannot run; wscons has no end-of-frame, touch-contact or multitouch-slot events | evdev beside wscons ([plan](Plan-input-and-seats), Roadmap K3) |
| Touchpads | PS/2 touchpads (synaptics, elantech, alps) are turned into pointer motion in the kernel; HID multitouch (precision touchpads, touch screens) is not supported, only single-contact pointing | HID multitouch through hmt ([plan](Plan-input-and-seats#design)) |
| Seats | no seat backend for graphical sessions: no device revocation or DRM master hand-over between sessions | the libseat backend on the console work ([plan](Plan-input-and-seats#design)) |

## Accessibility

| Stand-in | Now | Revisit when |
|---|---|---|
| Screen reading | no screen reader, braille or speech support; the console and the installer need sight | screen reading with the console work ([Roadmap D4](Roadmap#phase-2--the-desktop)) |

## Beyond DRM

When the DRM work is done, the rest of the system gets the same
treatment.  Several core changes above (userptr's MMU notifiers,
runtime power management, resizable BAR) benefit all of NetBSD, not
only graphics.
