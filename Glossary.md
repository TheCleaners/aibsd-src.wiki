# Appendix A — Glossary

*Part of the [system development guide](Home).*

Terms used in this guide, with where to read more.  (L) marks Linux
terms, (N) NetBSD terms, (a) aiBSD-specific ones.

**adaptive mutex** (N) — a mutex(9) that spins while its owner runs and
sleeps otherwise; may not be used from hard interrupts.
[Kernel basics](Kernel-programming-basics#locks).

**attach args** (N) — the structure a bus passes to a child's match
and attach functions (`struct pci_attach_args`). [PCI](PCI).

**autoconf** (N) — NetBSD's device framework: drivers, attachments,
match/attach/detach. [Devices](Devices-and-drivers).

**BAR** — base address register: where a PCI function's memory or I/O
window is. [PCI](PCI).

**bsddev** (a) — the NetBSD `device_t` behind a compat Linux
`struct device`, or NULL. [Devices](Devices-and-drivers).

**bus_dma** (N) — NetBSD's machine-independent DMA framework (tags,
maps, segments). [Memory and DMA](Memory-and-DMA#dma).

**bus_space** (N) — NetBSD's machine-independent register access (tags
and handles). [PCI](PCI).

**cfattach, cfdriver** (N) — an attachment (match/attach/detach for one
kind of parent) and a driver (name, instances).
[Devices](Devices-and-drivers).

**compat layer** (a) — `sys/external/bsd/{common,drm2}`: Linux kernel
APIs implemented on NetBSD so Linux drivers run unedited.
[Compat layer](Linux-compatibility-layer).

**cross-call (xcall)** (N) — running a function on every (or one) CPU
and waiting for it; how pserialize and the compat RCU wait for
readers. [Kernel basics](Kernel-programming-basics#reading-without-locks).

**current** (L) — the running task. [Threads](Threads-processes-and-tasks).

**devres, devm_\*** (L) — managed resources, released automatically
when the driver detaches or the device goes. [Devices](Devices-and-drivers).

**`dist/`** (a) — the pristine copy of Linux's DRM sources, never
edited. [DRM integration](DRM-integration).

**DRM, KMS** (L) — Direct Rendering Manager, the GPU subsystem; kernel
mode setting, its display half.

**`drm2netbsd`** (a) — the script generating DRM's build list from
Linux's Kbuild makefile.

**drvctl, devpubd** (N) — the device-event queue and the daemon that
runs hooks on device attach/detach.
[State and events](Exporting-state-and-events).

**fence (dma_fence)** (L) — a one-shot signal that some GPU work has
finished. [Compat layer](Linux-compatibility-layer).

**firmload** (N) — NetBSD's firmware-loading API.
[Firmware](Firmware).

**folio** (L) — a group of pages managed together; Linux's newer unit
of page-cache memory.

**GEM, TTM** (L) — DRM's buffer-object managers: GEM the common
interface (handles, mmap), TTM the memory manager for GPUs with their
own VRAM (amdgpu, radeon, nouveau).

**GPL replacement (BSD replacement)** (a) — a BSD-licensed file
providing the API of a GPL-only Linux file, for kernels built without
GPL code. [DRM integration](DRM-integration#shadowing-headers).

**group leader** (L) — the first task of a thread group (a process).
[Threads](Threads-processes-and-tasks).

**implicit LWP** (N, rump) — the temporary LWP a host thread runs on in
a rump kernel when it has none of its own.
[Testing](Testing#rump-pitfalls).

**ioctl window** (a) — while a Linux ioctl runs, the range of the kernel
buffer holding its argument, which `copy_from_user`/`copy_to_user`
serve from the buffer. [Compat layer](Linux-compatibility-layer).

**IPL** (N) — interrupt priority level; what a spin mutex blocks.
[Kernel basics](Kernel-programming-basics#execution-contexts).

**kobject** (L) — Linux's named, reference-counted object under every
device; a sysfs directory on Linux, lifetime only on aiBSD.
[Devices](Devices-and-drivers).

**LinuxKPI** — FreeBSD's Linux compatibility layer (BSD-2), which aiBSD
may port from.

**LWP** (N) — a thread (lightweight process). [Threads](Threads-processes-and-tasks).

**`MKDRM_GPL`** (a) — the planned build switch for GPL-only DRM files
(default yes).

**pmf** (N) — NetBSD's power-management framework. [Power](Power-management).

**probe** (a) — the local syntax-check tool ranking DRM sources' first
errors. [Testing](Testing).

**proc0, lwp0** (N) — the kernel's own process and its first thread;
kernel threads belong to proc0.

**pserialize, psref, localcount** (N) — lock-free reading with a
writer-side wait; references held across sleeps; sleepable counts.
[Kernel basics](Kernel-programming-basics#reading-without-locks).

**RCU** (L) — read-copy-update: lock-free readers, writers wait for a
grace period before freeing. [Kernel basics](Kernel-programming-basics).

**reservation object (dma_resv)** (L) — the set of fences attached to a
buffer, with how each uses it. [Compat layer](Linux-compatibility-layer).

**rump kernel** (N) — NetBSD kernel code running in a user process;
used for unit tests, including on Linux hosts.
[Testing](Testing).

**shadowing header** (a) — a NetBSD header that hides an upstream
header of the same name. [DRM integration](DRM-integration#shadowing-headers).

**softc** (N) — a driver's per-device state. [Devices](Devices-and-drivers).

**specificdata** (N) — per-LWP or per-process data slots with
destructors. [Threads](Threads-processes-and-tasks).

**spin mutex** (N) — a mutex(9) at a hardware IPL that spins; its
holder must not sleep. [Kernel basics](Kernel-programming-basics#locks).

**static initializer** (a) — the link-set mechanism running the
init/fini of Linux's `DEFINE_MUTEX` and friends.
[Compat layer](Linux-compatibility-layer).

**sysfs, uevent, udev** (L) — Linux's attribute file system, kernel
events, and the daemon acting on them. [State and events](Exporting-state-and-events).

**task (task_struct)** (L) — Linux's thread structure.
[Threads](Threads-processes-and-tasks).

**vendor branch** (a) — the git branch holding only imports of
upstream sources. [DRM integration](DRM-integration).
