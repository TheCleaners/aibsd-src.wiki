*Appendix · [Source map](Source-map) · [Further reading](Further-reading) · [Diagrams](Diagrams) · [contents](Home)*

# Glossary

Terms used in this book, with where to read more.  (L) marks Linux
terms, (N) NetBSD terms, (a) aiBSD-specific ones.





**ACPI** — the firmware's description of a PC's (and an Arm server's) devices and power controls: tables plus a namespace of objects with bytecode methods (AML) the kernel interprets; drivers match on `_HID`/`_CID`. [Device tree and ACPI](Device-tree-and-ACPI#acpi).

**acquire, release** — memory-ordering guarantees: a release store
makes earlier writes visible before it, an acquire load keeps later
accesses after it; paired, they publish data between CPUs.  See
[Atomics and memory ordering](Atomics-and-memory-ordering).

**adaptive mutex** (N) — a mutex(9) that spins while its owner runs and
sleeps otherwise; may not be used from hard interrupts.
[Locks and synchronization](Locks-and-synchronization).

**address_space** — Linux's per-file object holding its pages (page
cache) and the tree of all mappings of the file (`i_mmap`);
`unmap_mapping_range()` works on it.

**amap, anon** — UVM's upper layer: an amap is an array of anon slots
for one map entry; an anon is one page of anonymous memory with a
reference count, its page if in RAM and its swap slot if paged out. 
Private changes and copy-on-write copies live here.  See [Virtual
memory](Virtual-memory#uvms-data-structures).

**anonymous object (aobj)** — a UVM object of swap-backed memory
(`uao_create`): System V shared memory, tmpfs files, POSIX shared
memory and memfd objects, and the compat layer's shmem files.  It records the swap slot of each paged-out
page.

**AST** (N) — asynchronous system trap: work posted for an LWP (a reschedule, a signal) that runs on its way back to user mode, in `userret()`. [Architecture overview](Architecture-overview#12-the-way-out).

**attach args** (N) — the structure a bus passes to a child's match
and attach functions (`struct pci_attach_args`). [PCI](PCI).

**autoconf** (N) — NetBSD's device framework: drivers, attachments,
match/attach/detach. [Devices](Devices-and-drivers).

**B_PHYS, B_RAW** (N) — `struct buf` flags: the memory to transfer belongs to a user process (`B_PHYS`), and physio built the request (`B_RAW`). [Block I/O and caches](Block-I-O-and-caches).

**BAR** — base address register: where a PCI function's memory or I/O
window is. [PCI](PCI).

**bounce buffer** — memory the device can reach, through which the DMA
layer copies data for a buffer the device cannot (beyond its DMA mask).

**bsddev** (a) — the NetBSD `device_t` behind a compat Linux
`struct device`, or NULL. [Devices](Devices-and-drivers).

**BTF** (L) — BPF Type Format: the Linux kernel's type data, a
cousin of CTF.  aiBSD's `ctfmerge` translates CTF to BTF to
deduplicate it with libbpf's `btf__dedup()`.
[CTF](CTF-type-data-for-DTrace#the-merge).

**buffer cache** (N) — the block cache of `vfs_bio.c` (`bread`, `getblk`, `bwrite`, `brelse`), keyed by vnode and logical block, holding mostly file-system metadata; sized as a percentage of RAM (`vm.bufcache`). [Block I/O and caches](Block-I-O-and-caches).

**bus address** — the address a device uses for DMA; the physical
address on x86 without an IOMMU, translated otherwise.  See [Memory and
DMA](Memory-and-DMA#what-dma-involves).

**bus_dma** (N) — NetBSD's machine-independent DMA framework (tags,
maps, segments). [Memory and DMA](Memory-and-DMA#dma).

**bus_space** (N) — NetBSD's machine-independent register access (tags
and handles). [PCI](PCI).

**callout** (N) — a function to run once, later, in soft interrupt context (callout(9)); per-CPU, on a timing wheel when scheduled in ticks, on a time tree when scheduled for a time (a). [Time, timers and scheduling](Time-timers-and-scheduling#callouts).

**cfattach, cfdriver** (N) — an attachment (match/attach/detach for one
kind of parent) and a driver (name, instances).
[Devices](Devices-and-drivers).

**CFI, CIE, FDE** — DWARF call frame information in `.eh_frame`: for
each range of code (an FDE, sharing a CIE's initial rules), where the
caller's frame is and where saved registers are, which is what an
unwinder steps with. [Signals and unwinding](Signals-and-stack-unwinding#unwind-information).

**clockintr** (a, after OpenBSD) — per-CPU queues of clock events on a one-shot timer: each CPU's timer is set for its earliest event, and other CPUs kick it when they put an earlier one on its queue. [Time, timers and scheduling](Time-timers-and-scheduling#clock-interrupts-aibsd).

**cloning device** — a character device whose open creates a new
descriptor with its own per-open state (`fd_clone`, returning
`EMOVEFD`); DRM's nodes are opened this way.  See
[Files, descriptors and device nodes](Files-descriptors-and-device-nodes#cloning-devices).

**CMake reader** (a) — the import machinery's reader of CMake builds
(`tools/import/nbimport/cmake.py`): from a configured and built tree's
file-API reply and ninja's graph and logs, it describes each library
and program (sources in link order, flag sets, configured files kept,
build-time commands); `bsdmk.py` writes BSD make Makefiles from that.
[Importing upstream projects](Importing-upstream-projects#cmake-the-file-api-and-ninja).

**coherent (consistent) DMA memory** — memory allocated to be shared
with a device long-term, mapped so that CPU and device see each other's
writes without sync calls.

**cold** (N) — the global flag that is 1 during boot until the clocks
start; while it is set, sleeps return at once, so drivers busy-wait
with delay(9). [Execution contexts and deferred work](Execution-contexts-and-deferred-work#execution-contexts).

**component, preset** (a) — a component is an `MK` build switch for a
coarse part of an imported project (`MKDRM_AMDGPU`: the amdgpu module
and its firmware), declared with what it needs; a preset is a named set
of components (`PRESET=server`) for systems lighter than the default,
which has them all.  `bsd.own.mk` resolves them from the generated
`bsd.components.mk`.  [Importing upstream projects](Importing-upstream-projects#components-and-presets).

**compat layer** (a) — `sys/external/bsd/{common,drm2}`: Linux kernel
APIs implemented on NetBSD so Linux drivers run unedited.
[Compat layer](Linux-compatibility-layer).

**compat_ioctl, COMPAT_NETBSD32** — how 32-bit processes' ioctls are
translated on a 64-bit kernel: NetBSD in `compat/netbsd32`, Linux in
each file's `compat_ioctl`.  See
[Files](Files-descriptors-and-device-nodes#32-bit-processes).

**COPY relocation** — a relocation in a position-dependent program
that gives a library's data object a home in the program's BSS, sized
when the program was linked; the dynamic linker copies the object
there and the library then uses that copy, which makes an exported
object's size part of the library's ABI.
[Dynamic linker](The-dynamic-linker#copy-relocations).

**copyin, copyout** (N) — the only way the kernel reads or writes user
memory: range-checked copies that return `EFAULT` instead of faulting.
[Kernel memory allocation](Kernel-memory-allocation#user-memory-copyin-and-copyout).

**copy-on-write** — sharing a page read-only until someone writes it,
then copying it for the writer; used for private file mappings and
`fork`.

**core dump** — a file (`%n.core` by default) holding a dead process's memory, registers and threads as an ELF file with notes, for a debugger. [Core dumps and process inspection](Core-dumps-and-process-inspection#the-elf-core-format).

**cprng_strong, cprng_fast** (N) — the kernel's random-number generators: a Hash_DRBG per CPU seeded from the entropy pool, and a cheap ChaCha generator for non-key uses. [Random numbers](Random-numbers#generators-in-the-kernel).

**crash dump** (N) — the kernel's memory written to the dump device
at a panic, saved by savecore(8) at the next boot and read with
crash(8) or gdb. [Debugging](Debugging-the-kernel#crash-dumps).

**cross-call (xcall)** (N) — running a function on every (or one) CPU
and waiting for it; how pserialize and the compat RCU wait for
readers. [Reading without locks](Reading-without-locks).

**CTF** — Compact C Type Format: the C types of a binary in one
`.SUNW_ctf` section, made from DWARF by `ctfconvert`/`ctfmerge`; DTrace
reads it to type probe arguments.  [CTF](CTF-type-data-for-DTrace).

**current** (L) — the running task. [Threads](Threads-processes-and-tasks).

**cylinder group** — one of the regions an FFS file system is divided into, each with a superblock copy, bitmaps, an inode table and data blocks. [UFS2](UFS2-between-NetBSD-and-FreeBSD#the-layout-on-disk).

**ddb** (N) — the in-kernel debugger, entered on a panic or from the
console. [Debugging](Debugging-the-kernel#ddb-the-in-kernel-debugger).

**decay-usage scheduling** — the BSD time-sharing policy (SCHED_4BSD): a thread's priority falls as it uses CPU (`l_estcpu`) and recovers as the estimate decays, faster when the load is low. [Time, timers and scheduling](Time-timers-and-scheduling#time-sharing-priorities).

**device tree (FDT)** — the board description an Arm or RISC-V boot loader hands the kernel: a tree of nodes with `compatible` strings and properties; NetBSD's `fdt` bus offers each node to drivers. [Device tree and ACPI](Device-tree-and-ACPI#the-device-tree).

**devres, devm_\*** (L) — managed resources, released automatically
when the driver detaches or the device goes. [Devices](Devices-and-drivers).

**direct map** — the amd64 kernel's mapping of all RAM at
`PMAP_DIRECT_MAP(pa)`, built from 2 MiB pages; Linux calls it the
linear mapping.  See [Page tables](Page-tables-TLBs-and-memory-types#the-direct-map).

**`dist/`** (a) — the pristine copy of Linux's DRM sources, never
edited. [DRM integration](DRM-integration).

**DMA mask** — the addresses a device can generate (e.g. 32 or 44 bits);
memory beyond it must be avoided or bounced.

**DRM, KMS** (L) — Direct Rendering Manager, the GPU subsystem; kernel
mode setting, its display half.

**drvctl, devpubd** (N) — the device-event queue and the daemon that
runs hooks on device attach/detach.
[State and events](Exporting-state-and-events).

**ECAM (MMCONFIG)** — memory-mapped PCI configuration space, 4 KiB per
function, located by the ACPI MCFG table; needed for PCI Express
extended capabilities.

**emulation** (N) — `struct emul`, a process's ABI: its system-call table, signal delivery and errno mapping; NetBSD's own or Linux's. [Architecture overview](Architecture-overview#3-dispatch-the-system-call-table).

**emulation root** (N) — the directory (`/emul/linux`) where a
binary emulation's own user space lives; a process of that emulation
looks up absolute paths there first, then from the real root.
[Linux binary emulation](Linux-binary-emulation#the-emulation-root-emullinux).

**entropy pool** (N) — the Keccak sponge into which device samples are mixed; the kernel's generators are seeded from it once it holds 256 bits. [Random numbers](Random-numbers#the-entropy-pool).

**exec switch (`execsw`)** (N) — the table of executable formats and emulations `execve` tries in priority order, each with a probe. [exec and ELF loading](exec-and-ELF-loading#the-exec-switch).

**fbt** (N) — DTrace's function-boundary-tracing provider: a probe at
the entry and return of every kernel function, with argument types from
CTF. [CTF](CTF-type-data-for-DTrace#how-the-kernel-reads-it).

**fence (dma_fence)** (L) — a one-shot signal that some GPU work has
finished. [Compat layer](Linux-compatibility-layer).

**firmload** (N) — NetBSD's firmware-loading API.
[Firmware](Firmware).

**folio** (L) — a group of pages managed together; Linux's newer unit
of page-cache memory.

**fragment** — the part of an FFS block (up to an eighth) a file's last partial block may occupy alone. [UFS2](UFS2-between-NetBSD-and-FreeBSD#the-layout-on-disk).

**fstrans** (N) — per-mount transactions around vnode operations, so that a file system can be suspended (for a snapshot or unmount) once the operations in progress end. [VFS, vnodes and namei](VFS-vnodes-and-namei#vnode-operations).

**GEM, TTM** (L) — DRM's buffer-object managers: GEM the common
interface (handles, mmap), TTM the memory manager for GPUs with their
own VRAM (amdgpu, radeon, nouveau).

**genfs** (N) — code most file systems share: the vnode lock, page I/O, rename, default operations (`sys/miscfs/genfs`). [VFS, vnodes and namei](VFS-vnodes-and-namei#genfs-code-file-systems-share).

**GOT, PLT** — global offset table and procedure linkage table: the
table of addresses an object reaches other objects' symbols through,
and the stubs its calls to other objects' functions go through, bound
on first call unless `LD_BIND_NOW` or `-z now`.
[Dynamic linker](The-dynamic-linker#lazy-binding-and-the-plt).

**GPL replacement (BSD replacement)** (a) — a BSD-licensed file
providing the API of a GPL-only Linux file, for kernels built without
GPL code. [DRM integration](DRM-integration#shadowing-headers).

**group leader** (L) — the first task of a thread group (a process).
[Threads](Threads-processes-and-tasks).

**hardclock** (N) — the periodic work of each CPU at `hz`: tick count, statistics, the scheduler's clock, the callout wheel; an event on the clockintr queue where clockintr runs. [Time, timers and scheduling](Time-timers-and-scheduling#the-tick).

**implicit LWP** (N, rump) — the temporary LWP a host thread runs on in
a rump kernel when it has none of its own.
[Testing](Testing#rump-pitfalls).

**intent (page queue)** — a pending change of a page's paging-queue
state (activate, deactivate, dequeue), recorded in `pqflags` and applied
later in per-CPU batches.  A freed page may still be on a queue until
its intent is applied.

**interposition** — a definition earlier in the dynamic linker's
search order (the program first) taking the place of a library's
definition of the same name for every object in the process.
[Dynamic linker](The-dynamic-linker#binding-symbols).

**intrclock** (a) — the interface of a one-shot timer to clockintr: `ic_rearm(ns)` and `ic_trigger()`; the x86 local APIC and the Arm generic timer provide one.

**ioctl window** (a) — while a Linux ioctl runs, the range of the kernel
buffer holding its argument, which `copy_from_user`/`copy_to_user`
serve from the buffer. [Compat layer](Linux-compatibility-layer).

**IOMMU** — a translation unit between devices and memory (VT-d, AMD-Vi,
SMMU): devices use addresses the kernel maps, which removes bouncing and
confines devices.

**IPL** (N) — interrupt priority level; what a spin mutex blocks.
[Execution contexts and deferred work](Execution-contexts-and-deferred-work#execution-contexts).

**Kconfig, autoconf.h** — Linux's configuration system and the header it
generates: options on (`#define CONFIG_FOO 1`), as modules
(`CONFIG_FOO_MODULE`) or off (undefined).  aiBSD's equivalent for DRM is
`kconfig_netbsd.h`.  See [DRM
integration](DRM-integration#configuration-and-warnings-building-like-kbuild).

**Kbuild reader** (a) — the import machinery's reader of Linux Kbuild
makefiles (`tools/import/nbimport/kbuild.py`): it evaluates them with
GNU make and the Kconfig headers, and generates DRM's build lists.
[DRM integration](DRM-integration#build-lists-the-kbuild-reader).

**kernel history (kernhist)** (N) — an in-memory ring buffer of
trace entries (`KERNHIST_LOG`); `UVMHIST` and `BIOHIST` are UVM's and
the buffer cache's. [Debugging](Debugging-the-kernel#kernel-histories).

**kernel lock (giant lock)** (N) — `kernel_lock`, the one global lock
still taken around code not marked MP-safe (`D_MPSAFE`,
`CALLOUT_MPSAFE`, `SOFTINT_MPSAFE`, ...); dropped across sleeps.
[Execution contexts and deferred work](Execution-contexts-and-deferred-work#execution-contexts).

**kernel preemption** — switching away from a thread while it runs kernel code, at a point where it holds no spin lock; in NetBSD for priorities from `sched_kpreempt_pri` (the real-time range) up, on ports with `__HAVE_PREEMPTION`. [Time, timers and scheduling](Time-timers-and-scheduling#preemption).

**knote, filterops** — a kqueue registration on an object, and the
filter functions (`f_attach`, `f_detach`, `f_event`) that decide when it
fires; `KNOTE` runs the filters of an object's knotes.

**kobject** (L) — Linux's named, reference-counted object under every
device; a sysfs directory on Linux, lifetime only on aiBSD.
[Devices](Devices-and-drivers).

**line discipline** — the layer of a terminal that edits input lines, echoes and turns control characters into signals; other disciplines (SLIP, Bluetooth's H4) reuse a serial port for a protocol. [Terminals and pseudo-terminals](Terminals-and-pseudo-terminals#the-line-discipline).

**LOCKDEBUG** (N) — the kernel option that checks lock use at run time:
recursion, sleeping locks in interrupts, locks held across sleeps,
freed live locks.  It does not check lock order.
[Locks and synchronization](Locks-and-synchronization#lock-order).

**LinuxKPI** — FreeBSD's Linux compatibility layer (BSD-2), which aiBSD
may port from.

**LWP** (N) — a thread (lightweight process). [Threads](Threads-processes-and-tasks).

**LWP lock (`l_mutex`)** (N) — the spin mutex that currently guards an
LWP's state: its CPU's `spc_lwplock` while it runs, the run queue's
`spc_mutex` while runnable, its sleep queue's lock while asleep;
`lwp_lock()` follows the pointer. [LWPs, their locks and sleep queues](LWPs-their-locks-and-sleep-queues#4-the-movable-lwp-lock).

**major, minor** — the two parts of a device number: the major picks
the driver (`cdevsw` on NetBSD, a registered `file_operations` on
Linux), the minor the instance.

**map entry** — one region of a UVM map: `[start, end)`, protection,
inheritance, an amap and an object at an offset.  Clipped (split) when
part of it changes.

**memory type (PAT, MTRR)** — how the CPU caches an address: WB, WT,
WC, UC, UC-.  MTRRs assign types to physical ranges, PAT to individual
mappings.  Two mappings of one page with different types are
undefined behaviour.

**MI, MD** (N) — machine-independent and machine-dependent code: the portable bulk of the kernel, and each port's half behind named interfaces (pmap, context switch, trap entry, spl). [Architecture overview](Architecture-overview#machine-independent-and-machine-dependent-code).

**`MKDRM_GPL`** (a) — the build switch for GPL-only DRM code (default
yes): with `no`, the DRM modules use GPL-free fallbacks and the
GPL-only drivers are not built; also a
[component](Importing-upstream-projects#components-and-presets).
Kernels use `options DRM_NO_GPL`.

**meson reader** (a) — the import machinery's reader of meson builds
(`tools/import/nbimport/meson.py`): from a configured and built tree's
introspection data and ninja's graph and logs (shared with the CMake
reader), it describes each library and program the same way; outputs
of Python generators are made at import time and kept.
[Importing upstream projects](Importing-upstream-projects#meson-introspection-and-ninja).

**MSI, MSI-X** — message-signalled interrupts: the device interrupts by
writing a value to an address the OS gave it (on x86, in the local
APIC's range).  MSI-X keeps one address/data pair per vector in a table
in a BAR.

**name cache** — the kernel's memory of (directory, name) → vnode lookups, negative ones included; one tree per directory on NetBSD. [VFS, vnodes and namei](VFS-vnodes-and-namei#namei-from-a-path-to-a-vnode).

**namei** (N) — path-name lookup: turns a path into vnodes component by component, through the name cache, mount points and symbolic links. [VFS, vnodes and namei](VFS-vnodes-and-namei#namei-from-a-path-to-a-vnode).

**NMI** — non-maskable interrupt: reaches a CPU even with interrupts
blocked; on NetBSD an unclaimed NMI enters ddb.
[Debugging](Debugging-the-kernel#faults-double-faults-and-nmis).

**page daemon** — UVM's reclaim thread (`uvm_pageout`): keeps free
memory above its target by paging out inactive pages; allocating threads
wait for it rather than reclaiming themselves.

**pager, pgo_fault** — the part of a UVM object that produces its
pages on a fault; `pgo_fault` is a pager hook that handles the whole
fault itself (entering pages into the pmap), used for device and GPU
memory.  See [Memory and DMA](Memory-and-DMA#mapping-memory-into-a-process).

**personality routine** — the language's function an unwinder calls
for each frame during an exception (`__gxx_personality_v0` for C++);
it reads the frame's LSDA to find `catch` clauses and cleanups.
[Signals and unwinding](Signals-and-stack-unwinding#c-exceptions).

**pfn** — page frame number: a physical address divided by the page
size.  Linux fault handlers insert pfns into page tables
(`vmf_insert_pfn`).

**physio** (N) — the raw-device path: wires the user's pages, maps them into the kernel and hands them to the driver's strategy routine, bypassing both caches. [Block I/O and caches](Block-I-O-and-caches).

**pmap, pv list, pv tracking** — the pmap is NetBSD's
machine-dependent page-table layer; for each managed physical page it
keeps a **pv list** of all virtual mappings, which is how every
mapping of a page can be removed at once.  **pv tracking**
(`pmap_pv_track`) extends that to device memory such as a VRAM
aperture, at a cost per page; the compat layer revokes by mapping
instead (see **reverse map**).

**pmf** (N) — NetBSD's power-management framework. [Power](Power-management).

**posted write** — a PCI write the sender does not wait for; it may sit
in buffers along the way.  A later read from the same device cannot
overtake it, so reading a register flushes earlier writes.

**probe** (a) — the local syntax-check tool ranking DRM sources' first
errors. [Testing](Testing).

**proc0, lwp0** (N) — the kernel's own process and its first thread;
kernel threads belong to proc0.

**pserialize, psref, localcount** (N) — lock-free reading with a
writer-side wait (or a deferred free, `pserialize_defer`); references
held across sleeps; sleepable counts.
[Reading without locks](Reading-without-locks).

**pseudo-terminal (pty)** — a pair of devices, a terminal side a shell uses and a master side a terminal emulator or sshd drives. [Terminals and pseudo-terminals](Terminals-and-pseudo-terminals#pseudo-terminals).

**ptrace** — the system call by which a debugger stops, reads, writes and resumes another process. [Core dumps and process inspection](Core-dumps-and-process-inspection#ptrace).

**RCU** (L) — read-copy-update: lock-free readers, writers wait for a
grace period before freeing. [Reading without locks](Reading-without-locks#linux-and-the-compat-layer).

**recursive mapping** — an L4 slot pointing to the L4 table itself, so
that page tables appear as a window of virtual memory (`PTE_BASE`,
`L2_BASE`); its translations are cached in the TLB like any other.

**reservation object (dma_resv)** (L) — the set of fences attached to a
buffer, with how each uses it. [Compat layer](Linux-compatibility-layer).

**resizable BAR** — a PCI Express capability letting software enlarge a
BAR -- for a GPU, to expose all of VRAM instead of a 256 MiB window. 
Not supported by NetBSD's PCI code (planned core change).

**reverse map** — a way from memory to the page-table entries that
map it: by physical page (NetBSD's pv lists, Linux's rmap) or by
mapping (a file's list of VMAs, as Linux's `unmap_mapping_range`
uses and the compat layer does).  See
[Memory and DMA](Memory-and-DMA#taking-mappings-back).

**root complex, root port** — where PCI Express meets the CPU and
memory; each root port leads one link to an endpoint or a switch, and
appears to software as a PCI-to-PCI bridge.

**rump kernel** (N) — NetBSD kernel code running in a user process;
used for unit tests, including on Linux hosts.
[Testing](Testing).

**run queue** — the threads ready to run on a CPU: in NetBSD one per CPU, a list per priority with a bitmap of non-empty lists, under `spc_mutex`. [Time, timers and scheduling](Time-timers-and-scheduling#run-queues-and-picking-the-next-lwp).

**sanitizers (KASAN, KCSAN, KMSAN, KUBSAN)** (N) — compiler
instrumentation in debug kernels that finds bad memory accesses, data
races, uninitialized reads and undefined behaviour.
[Debugging](Debugging-the-kernel#checks-compiled-in).

**scatter-gather list** — a list of (address, length) segments
describing a buffer that is not contiguous in memory; Linux's `struct
scatterlist`.

**self-snoop** — a CPU feature (`CPUID_SS`): caches stay consistent
when a page's memory type changes, so no explicit flush is needed.

**shadowing header** (a) — a NetBSD header that hides an upstream
header of the same name. [DRM integration](DRM-integration#shadowing-headers).

**shrinker** — a Linux callback the memory manager calls under memory
pressure to make a subsystem free caches.  UVM has no such hook yet.

**signal trampoline** (N) — libc's `__sigtramp_siginfo_2`, where a
signal handler returns to; it calls `setcontext` on the saved context,
and its CFI lets an unwinder step from the handler to the interrupted
code. [Signals and unwinding](Signals-and-stack-unwinding#the-trampolines-unwind-information).

**silly rename** — what an NFS client does when an open file is removed: it renames it to a hidden `.nfsA...` name and removes that at last close, since the server keeps no open state. [The NFS client](The-NFS-client#names-and-directories).

**slack** — how much later than its deadline a timer may fire, so that timers whose windows overlap share one interrupt; `callout_schedule_ns(c, when, slack)` (a).

**sleep queue, sleep table** (N) — a list of LWPs sleeping on wait
channels; the sleep table hashes a channel's address to one of 128
queues, each with a spin lock. [LWPs, their locks and sleep queues](LWPs-their-locks-and-sleep-queues#5-wait-channels-and-sleep-queues).

**softint** (N) — a software interrupt: a handler run soon, on the CPU
that scheduled it, at a soft IPL, in a thread it may block in only
briefly. [Execution contexts and deferred work](Execution-contexts-and-deferred-work#execution-contexts).

**softc** (N) — a driver's per-device state. [Devices](Devices-and-drivers).

**specificdata** (N) — per-LWP or per-process data slots with
destructors. [Threads](Threads-processes-and-tasks).

**spin mutex** (N) — a mutex(9) at a hardware IPL that spins; its
holder must not sleep. [Locks and synchronization](Locks-and-synchronization).

**split (demotion)** — replacing a large-page entry by a page table of
small entries with the same translations, so that one small page can
be changed.

**static initializer** (a) — the link-set mechanism running the
init/fini of Linux's `DEFINE_MUTEX` and friends.
[Compat layer](Linux-compatibility-layer).

**strategy routine** (N) — the one entry point that starts a transfer described by a `struct buf`: a driver's `d_strategy`, a file system's `VOP_STRATEGY`. [Block I/O and caches](Block-I-O-and-caches).

**struct buf** (N) — one block I/O request (memory, size, device block, flags, completion), cached or not. [Block I/O and caches](Block-I-O-and-caches).

**swap slot** — a page-sized place in swap; where a paged-out anonymous
page is.  Recorded in the anon or in the anonymous object.

**sync object (`syncobj_t`)** (N) — the operations generic code uses
on an LWP sleeping on one kind of object: take it off its queue,
re-sort it, find the object's owner. [LWPs, their locks and sleep queues](LWPs-their-locks-and-sleep-queues#sync-objects).

**sysfs, uevent, udev** (L) — Linux's attribute file system, kernel
events, and the daemon acting on them. [State and events](Exporting-state-and-events).

**task (task_struct)** (L) — Linux's thread structure.
[Threads](Threads-processes-and-tasks).

**tick** — one period of the periodic clock interrupt (1/`hz`); `getticks()` counts them. Idle CPUs stop theirs (a). [Time, timers and scheduling](Time-timers-and-scheduling#the-tick).

**timecounter** (N, from FreeBSD) — a free-running hardware counter of known frequency from which the time is computed: base at the last windup plus counts since, times a scale. [Time, timers and scheduling](Time-timers-and-scheduling#reading-the-time).

**timing wheel** — an array of buckets indexed by expiry time modulo its size, with coarser levels for later times (Varghese and Lauck's scheme 7); NetBSD's tick callouts use four levels of 256.

**TLB, shootdown** — the TLB caches address translations, per CPU, not
coherently with page tables; after a change, a shootdown interrupts
the other CPUs so they invalidate (`pmap_tlb_shootdown`,
`pmap_update`).

**trapframe** (N) — the user registers saved on the LWP's kernel stack at a trap, interrupt or system call; arguments are read from it and results written to it. [Architecture overview](Architecture-overview#2-entry-from-user-mode-to-a-kernel-stack).

**turnstile** (N) — the sleep queue for a held adaptive mutex or
rwlock; it lends waiters' priority to the owner.  A thread waiting on
one shows `mutex` or `rwlock` in `ps`. [LWPs, their locks and sleep queues](LWPs-their-locks-and-sleep-queues#turnstiles).

**UBC** (N) — the unified buffer cache: regular-file data cached in the pages of the vnode's UVM object, shared by `read`/`write` and `mmap`. [Block I/O and caches](Block-I-O-and-caches).

**uio** (N) — the description of a transfer between the kernel and a buffer: iovecs, offset, residual count, direction and address space; what `VOP_READ` and `uiomove()` take. [Architecture overview](Architecture-overview#4-descriptors-everything-is-a-file).

**UVM** — NetBSD's virtual memory system (Charles Cranor's design).  See
[Virtual memory](Virtual-memory).

**vendor branch** (a) — the git branch holding only imports of
upstream sources. [DRM integration](DRM-integration).

**VMA, fault handler** — Linux's `struct vm_area_struct`: one mapped
range of a process, with the file, offset and `vm_ops`; its
`vm_ops->fault` is called on access to a page not yet mapped.  The
UVM counterpart is a map entry and its object's pager.

**vnode, vcache** (N) — the kernel's object for an active file, whatever the file system, and the cache that finds vnodes by a file system's key. [VFS, vnodes and namei](VFS-vnodes-and-namei#the-vnode).

**wait channel (`wchan`)** (N) — the address an LWP sleeps on, named
again by whoever wakes it; nothing is stored there. [LWPs, their locks and sleep queues](LWPs-their-locks-and-sleep-queues#wait-channels).

**WAPBL** (N) — FFS's write-ahead physical block log: metadata blocks are committed to a log before they are written in place, so a crash needs only a replay. [UFS2](UFS2-between-NetBSD-and-FreeBSD#keeping-the-metadata-consistent-wapbl).

**windup** — the timecounter update that folds the counts since the last one into the base time and publishes a new timehands; coarse clocks return the time as of the last windup.

**wiring** — keeping a page off the paging queues so it cannot be paged
out (`wire_count`); counted.  The compat layer's page references on
shmem pages are wirings.

**write-combining (WC)** — a caching mode where writes are buffered
and sent in bursts, reads uncached; used for mapping GPU buffers.
Mixing WC and cached mappings of one page is undefined on some CPUs.

**xid** — an RPC call's transaction ID, by which a reply is matched to its call. [Kernel RPC](Kernel-RPC#sending-waiting-and-matching).
