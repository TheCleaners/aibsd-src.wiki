# Backlog: from working to fully capable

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

| # | Change | Without it |
|---|---|---|
| 1 | Per-page cache attributes (x86) | **done** (M0) |
| 2 | Memory reclaim hooks for shrinkers | **done** |
| 3 | userptr: MMU notifiers and page pinning in UVM | no GPU buffers on process memory (Vulkan external memory, compute) |
| 4 | In-kernel eventfd | no syncobj eventfd signalling |
| 6 | Runtime power management; hybrid graphics | idle GPUs stay powered; no GPU switching on dual-GPU laptops; D3cold is D3hot |
| 7 | HDMI/DisplayPort audio bridge to hdaudio | no audio over HDMI/DP |
| 8 | DMA bounce buffers on x86 | devices with DMA masks below the top of RAM fail to map |
| 9 | Resizable BAR (BAR and bridge-window reassignment) | the GPU keeps the BAR size the firmware set (256 MiB unless resizable BAR is on in the firmware) |
| 10 | A machine-independent DMA tag for system memory | devices with no bus (Linux's faux devices: vgem, vkms) get a per-architecture tag picked in `linux_faux.c` (x86 PCI tags, arm's generic tag); other ports cannot DMA from them |

## Bridges to NetBSD subsystems

| Stand-in | Now | Full capability |
|---|---|---|
| Console framebuffer mapping (drmfb) | X's `wsfb` driver cannot map the console framebuffer (`mmap` refused) | map the fbdev shadow with deferred-I/O damage tracking; X normally uses DRM itself (modesetting) |
| virtio: shared memory regions | no host-visible memory for virtio-gpu (blob resources mapped from the host); NetBSD's virtio_pci does not map shared-memory capabilities | parse and map them in virtio_pci; `virtio_get_shm_region` |
| virtio: dma-buf sharing between virtio devices | buffers are not shared by UUID with other virtio devices (e.g. a virtio video decoder) | an importer on the Linux virtio bridge |
| VM window size to the guest | the console can follow output changes (`hw.drm2.console_follow`), but a SPICE viewer sends its window size only to the guest agent (spice-vdagent, over a named virtio-serial port), so a resized window never reaches virtio-gpu | named ports in viocon(4) (`VIRTIO_CONSOLE_F_MULTIPORT`; it drives one port now), the `com.redhat.spice.0` channel, and a small agent announcing `VD_AGENT_CAP_MONITORS_CONFIG` |
| vkms devices beyond the default | Linux creates more vkms devices (with chosen planes, CRTCs, connectors) through configfs, which NetBSD lacks; `vkms_configfs.c` is replaced and only the default device exists | a NetBSD way to create them (a `drvctl` command or sysctl), feeding vkms's `vkms_config` |
| libudev for compositors | DRM output changes reach drvctl as `device-change` events (`HOTPLUG=1`, ...), but libudev-bsd (pkgsrc) passes on only attach and detach | map `device-change` to udev `change` with the keys as properties (offer upstream) |
| Console in the debugger | ddb draws into the shadow, which nothing copies to the display while the system is stopped | DRM's panic screen (`drm_panic`), or a synchronous copy in polling mode |
| Unloading the console's GPU driver | refused while it carries the console (as Linux refuses while fbcon is bound) | a command to move the console away first |
| hwmon (`linux_hwmon.c`) | devices exist, attributes not shown | GPU temperatures, fans, power as envsys(4) sensors in envstat(8) |
| Backlight (`linux_backlight.c`) | devices work for the driver | wsdisplay's brightness parameter sets them |
| sysfs | attributes and ksets accepted, not shown | the useful ones (power profiles, clocks, RAS counters) through sysctl or a device interface |
| debugfs | no files | if exposed, guarded by kauth(9) and the securelevel (`security_locked_down`) |
| Device core dumps | freed at once | written somewhere a user can collect after a GPU hang |

## Compat layer gaps

| Gap | Effect |
|---|---|
| kmalloc memory above a page is not physically contiguous (kmem) | a driver describing such a buffer with one scatterlist entry (`sg_init_one`) misdescribes it to a device; vmalloc memory is walked page by page and is fine |
| MSI-X table not restored after a device reset | MSI is preferred, so only drivers needing more than 32 vectors are affected; a warning says so |
| No PCIe error reporting (AER) | drivers' error handlers are never called |
| Root port lookup sees only the bridge directly above | a GPU behind a PCIe switch finds no root port (link-speed decisions) |
| One NUMA node | memory is not placed near the GPU on multi-socket machines |
| No peer-to-peer DMA, no device-memory pages (HMM) | GPUs share memory through RAM; no shared virtual memory for compute |
| No VRAM cgroups (dmem) | no per-group VRAM limits |
| Xen dom0 not detected | GPU passthrough paths for dom0 are not taken |
| Modules pulled in as dependencies stay loaded after the module needing them fails or unloads: the DRM modules decline automatic unload (`MODULE_CMD_AUTOUNLOAD` answers `EBUSY` or "not audited") | they hold their own dependencies' references until unloaded by hand (`modunload`); nothing leaks |
| Threads made with Linux's `kthread_run` are woken by `kthread_stop` only from `schedule_timeout`; one blocked in `wait_event` notices on its next wakeup or timeout | stopping such a thread can take as long as its poll interval |
| Statically defined rate limits (`DEFINE_RATELIMIT_STATE`) get the default 5 second interval: their interval is written with `HZ`, not a constant here | a static limit with another interval behaves as if it were 5 seconds |
| `__MUTEX_INITIALIZER` cannot initialize a NetBSD mutex; each such mutex needs `mutex_init` from glue (amdgpu's `mgpu_info.mutex` has it) | a new static mutex inside a structure must be added to its driver's glue |

## Driver features configured off

In `kconfig_netbsd.h` and the drivers' own configuration headers:

- **ACPI for DRM** (`CONFIG_ACPI`): laptop methods (ATIF, ATCS, ATPX),
  ACPI video and backlight, AMD's Wi-Fi interference mitigation,
  Apple's gmux.
- **amdkfd**, the ROCm compute interface (`CONFIG_HSA_AMD`).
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
- **GPL-free builds** (`MKDRM_GPL=no`) need BSD replacements for the
  GPL-only sources (`drm2netbsd -l`, and for amdgpu `amdgpu_vkms.c` and
  `dmub_abm_cacp.c`, which has no licence statement and is treated as
  GPL).

## Drivers

bochs (QEMU's display) works; ast (ASPEED server displays) builds and
loads but is untested on hardware, and needs BSD replacements for its
two GPL DisplayPort files to build without `MKDRM_GPL`.  amdgpu,
radeon and nouveau build, load and unload; none has attached to a GPU
yet (real hardware or passthrough).  i915 is not yet ported to 7.3
(its display code moved to `display/`; it also needs `i915_mm.c`
handled and shmem GEM): Intel machines keep the firmware framebuffer.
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

## Firmware

The `gpufw` set is NetBSD's old import: 423 NVIDIA files, none for
Ampere or later and no GSP images, and its amdgpu and radeon files are
of the same age.  Current GPUs need current firmware: nouveau runs
GA10x and newer only through NVIDIA's GSP firmware
(`nvidia/<chip>/gsp/gsp-570.144.bin` and its booter/bootloader images,
tens of MiB per chip family); amdgpu needs per-generation files that
postdate the set.  For testing, files are copied from a Linux
`linux-firmware` tree into `/libdata/firmware/<driver>/` by hand
(nouveau's live under `nouveau/nvidia/...`).  Ways forward, not
exclusive:

- refresh `gpufw` from upstream `linux-firmware` with a script that
  keeps it current (licences included: NVIDIA's and AMD's permit
  redistribution), perhaps split per vendor so a system installs only
  what it needs;
- a fetch utility that downloads matching files from `linux-firmware`
  on demand (by PCI ID or by the driver's missing-firmware messages);
- the installer installing the firmware for the GPUs it finds, from the
  set or by fetching.

## Build tooling

| Problem | Effect | Way forward |
|---|---|---|
| `ctfmerge` is too slow for the amdgpu module: its crash (an `int` overflow in its pass counters) is fixed, but merging amdgpu's ~900 objects ran for over 80 minutes without finishing | amdgpu is built without CTF (`MKCTF=no`), so DTrace has no amdgpu type data (its functions can still be probed) | replace `ctfconvert`/`ctfmerge` with illumos's rewrite ([CTF](CTF-type-data-for-DTrace)), which writes version 2 only: add version 3 to it (per-version operations, as FreeBSD's `libctf`), keep `libdtrace`'s `ctf_type_lookup`; on 198 amdgpu objects its merge takes 6.5 s against 158 s, with 10% fewer types and the same functions and data objects; then turn CTF back on for amdgpu.  Both CTF mergers leave structs duplicated (in 198 amdgpu objects, `dc_stream_state` 86 times; 7155 structs where BTF keeps 3387): libbpf's BTF deduplication (dual-licensed, BSD-2-Clause usable), run by pahole, merges them and does all of amdgpu in 1.5 s; use its algorithm for the merge step (prototype: illumos's per-object CTF translated to BTF and deduplicated by libbpf, all of amdgpu in 1.8 s on one thread, 5017 structs; still to write: BTF back to CTF version 3) |
| `ctfmerge` parallelizes poorly: ~2.6 cores on average; the final pairwise reduction is nearly serial | slow CTF merges for large modules and kernels | the same refresh; FreeBSD's pending fix for a FIFO race in this code (PR 290958) does not apply to the crash above |

Ways forward for CTF, in order:

1. **illumos's merger.**  illumos replaced this code with a merger on
   its libctf (`ctf_merge.c`, Joyent 2020, CDDL like the current code),
   which runs the pairwise merges on several threads.  It still reduces
   pairwise -- the last levels run on one or two threads -- and its
   scaling to inputs of amdgpu's size is unmeasured.
2. **A BTF-style deduplication.**  Linux has no such problem because it
   does not use CTF: kernel and module type data is BTF, deduplicated by
   libbpf's `btf__dedup`, which hashes types by shape, handles cycles
   with a canonical-type map and makes one pass over a whole module.
   libbpf is licensed LGPL-2.1 or BSD-2-Clause, so the algorithm can be
   adapted under BSD-2 to write CTF.
3. Not suitable as the only path: GCC can emit CTF itself (`-gctf`,
   deduplicated by GNU ld), but in GNU's CTF format, not the one
   NetBSD's DTrace reads; Clang emits no CTF at all (BTF only for the
   BPF target; a `-gbtf` for other ELF targets was proposed in March
   2026).  NetBSD builds with GCC or Clang, so the fix belongs in the
   post-processing tools (`ctfconvert`, `ctfmerge`).

## Testing

- 32-bit processes: an ATF test running i386 DRM programs (checked by hand: query, dumb buffers, mmap, modeset through `drm_compat_ioctl` work); needs a DRM device in the test VM.
- The full `/usr/tests` run in the test VM with the DRM kernel.
- Real hardware, AMD and Intel, once amdgpu attaches (after the gates
  above).

- **Kernels with DRM built in** are not built by CI; module builds hide
  problems only a compile directory shows (include order, flags per
  attribute).  GENERIC itself doesn't build on this branch until its
  old DRM drivers (`i915drmkms`, `radeon`, `nouveau`) are ported to
  7.3 or dropped from it; AIBSD_NODRM is GENERIC without them.
- **drmctl(8) in CI**: ATF tests running `drmctl list`, `modes`,
  `get`/`set`, `show -t 1` and `flip -t 1` on vkms in the CI image;
  overlay planes (the `-i` box composed by the display engine through
  a plane's `alpha` property) are not exercised by any test yet.
- **drmfb(4)** has no manual page.
- **Leak checks** for driver load/unload cycles: pool counters
  (`vmstat -m`) are too noisy with per-CPU caches; a kernel with
  allocation tracking would give a definite answer.

## Beyond DRM

When the DRM work is done, the rest of the system gets the same
treatment.  Several core changes above (userptr's MMU notifiers,
runtime power management, resizable BAR) benefit all of NetBSD, not
only graphics.
