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
- Before amdgpu attaches to real hardware, the items marked **gate**
  must be settled.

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

## Bridges to NetBSD subsystems

| Stand-in | Now | Full capability |
|---|---|---|
| **gate** Firmware framebuffer handoff (`<linux/aperture.h>`) | nothing is removed; the console may keep writing into memory amdgpu reuses | the console bridge (plan M6): detach or quiesce genfb and the early console when a GPU driver takes over |
| Console and fbdev emulation (M6) | `register_framebuffer` fails; DRM runs without fbdev | fbdev emulation becomes a wsdisplay console |
| hwmon (`linux_hwmon.c`) | devices exist, attributes not shown | GPU temperatures, fans, power as envsys(4) sensors in envstat(8) |
| Backlight (`linux_backlight.c`) | devices work for the driver | wsdisplay's brightness parameter sets them |
| sysfs | attributes and ksets accepted, not shown | the useful ones (power profiles, clocks, RAS counters) through sysctl or a device interface |
| debugfs | no files | if exposed, guarded by kauth(9) and the securelevel (`security_locked_down`) |
| Device core dumps | freed at once | written somewhere a user can collect after a GPU hang |

## Compat layer gaps

| Gap | Effect |
|---|---|
| MSI-X table not restored after a device reset | MSI is preferred, so only drivers needing more than 32 vectors are affected; a warning says so |
| No PCIe error reporting (AER) | drivers' error handlers are never called |
| Root port lookup sees only the bridge directly above | a GPU behind a PCIe switch finds no root port (link-speed decisions) |
| One NUMA node | memory is not placed near the GPU on multi-socket machines |
| No peer-to-peer DMA, no device-memory pages (HMM) | GPUs share memory through RAM; no shared virtual memory for compute |
| No VRAM cgroups (dmem) | no per-group VRAM limits |
| Xen dom0 not detected | GPU passthrough paths for dom0 are not taken |
| A failed module load leaves an extra reference on its dependency | the dependency cannot be unloaded until reboot (to investigate) |

## Driver features configured off

In `kconfig_netbsd.h` and the drivers' own configuration headers:

- **ACPI for DRM** (`CONFIG_ACPI`): laptop methods (ATIF, ATCS, ATPX),
  ACPI video and backlight, AMD's Wi-Fi interference mitigation,
  Apple's gmux.
- **amdkfd**, the ROCm compute interface (`CONFIG_HSA_AMD`).
- **GCN 1.0/1.1 in amdgpu** (`CONFIG_DRM_AMDGPU_SI`, `_CIK`; radeon
  drives them meanwhile), **ACP** audio, **ISP** camera.
- **GPL-free builds** (`MKDRM_GPL=no`) need BSD replacements for the
  GPL-only sources (`drm2netbsd -l`, and for amdgpu `amdgpu_vkms.c` and
  `dmub_abm_cacp.c`, which has no licence statement and is treated as
  GPL).

## Drivers

amdgpu first; then i915 (needs `i915_mm.c` handled and shmem GEM),
radeon, nouveau, vmwgfx; Rust drivers (nova) if a GPU generation would
otherwise go unsupported.

## Testing

- 32-bit processes: a `compat_ioctl` test with an i386 binary.
- The full `/usr/tests` run in the test VM with the DRM kernel.
- Real hardware, AMD and Intel, once amdgpu attaches (after the gates
  above).

## Beyond DRM

When the DRM work is done, the rest of the system gets the same
treatment.  Several core changes above (userptr's MMU notifiers,
runtime power management, resizable BAR) benefit all of NetBSD, not
only graphics.
