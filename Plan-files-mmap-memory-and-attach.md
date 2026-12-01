# Plan: files, mmap, memory and driver attach

Scope for the work between "the DRM core compiles" and "a first driver
(amdgpu) attaches and user space can map buffers".  Written before
implementation; milestones are updated as they land.  See
[DRM integration](DRM-integration) for status and
[Linux compatibility layer](Linux-compatibility-layer) for the
principles (compat first, then glue, then replacement files; no
patches to `dist`).

## What upstream 7.3 expects

**Opening a device.**  `/dev/dri/*` are character devices of one
major.  Opening one calls `drm_stub_open(inode, file)`, which looks up
the minor by `iminor(inode)`, switches the file to the driver's
`file_operations` (`replace_fops`) and calls their `open` (normally
`drm_open`).  `drm_open` sets `file->f_mapping` to the device's shared
`anon_inode->i_mapping`, checks `f_flags` (`O_EXCL`) and
`f_op->fop_flags & FOP_UNSIGNED_OFFSET`, and records the opener
(`task_tgid(current)`, `capable(CAP_SYS_ADMIN)`).  Read, poll and
ioctl are plain `file_operations`; DRM has no kqueue.

**Mapping a buffer.**  `mmap` on that file calls `f_op->mmap(file,
vma)` = `drm_gem_mmap`, which finds the object by `vma->vm_pgoff`
(a fake offset from `drm_vma_manager`) and calls the object's
`funcs->mmap` and/or installs `funcs->vm_ops`.  Pages arrive in one
of these ways:

| Way | Who |
|---|---|
| `vm_ops->fault` calling `vmf_insert_pfn(_prot)` | TTM (amdgpu, radeon, nouveau, xe, vmwgfx), GEM shmem helper, xe |
| eager `remap_pfn_range` / `io_remap_pfn_range` / `dma_mmap_*` at mmap time | GEM DMA helper (ARM SoCs), a few small drivers |
| `apply_to_page_range` (writes PTEs itself) | i915 (`i915_mm.c`) |

Fault handlers may sleep (reservation locks, fences).  Before
sleeping they call `mmap_read_unlock(vmf->vma->vm_mm)` and return
`VM_FAULT_RETRY` when `vmf->flags` allows a retry; TTM does this.

**Revoking mappings.**  When a buffer moves (VRAM ↔ system,
eviction, reset, unplug), drivers call `unmap_mapping_range(mapping,
offset, len, 1)` on the device's `address_space` — via
`drm_vma_node_unmap`, TTM, amdgpu and i915 directly.  Every user
mapping of that range must fault again afterwards.

**Pages.**  TTM allocates system pages itself (`alloc_pages`, orders
> 0, `GFP_DMA32`), sets their caching (`set_pages_array_wc/uc/wb`),
maps them for the CPU (`kmap_local_page`, `vmap`) and the device
(`dma_map_page`, `dma_alloc_coherent`), keeps pools on `list_lru`
with a `shrinker`, and swaps out to shmem (`shmem_file_setup`,
folios) under pressure.  VRAM is reached through `ioremap_wc`,
`io_mapping_*`, `memremap`.  `drm_gem_object_init` (i915, shmem-helper
drivers) backs objects with shmem.

**Attaching.**  A driver's `module_init` calls
`pci_register_driver`; the PCI core calls `probe(pdev, id)`, which
allocates the DRM device, loads the hardware, registers minors and
sets up fbdev through DRM clients (`drm_client_setup` →
`register_framebuffer`).  `remove` and `driver.pm` undo and suspend.

## How NetBSD's 5.6 port did it, and why we cannot

It patched `dist`: `drm_gem_object` embedded a UVM object, TTM had a
UVM pager and allocated through `bus_dma` (`ttm_bus_dma.c`), drivers
called `pmap_pv_track` on their apertures and `pmap_pv_protect` /
`pmap_page_protect` to revoke, and per-driver glue
(`amdgpu_pci.c`, `amdgpufb.c`) called `drm_dev_alloc` /
`drm_dev_register` by hand.  The mechanisms are sound and are reused
below; the patches are what we avoid.

## How FreeBSD's LinuxKPI does it (BSD-2, may be ported)

One VM object per VMA with a "managed device" pager; the fault op
fills a `vm_fault` and calls `vm_ops->fault`; `vmf_insert_pfn_prot`
inserts fake pages into the object; `NOPAGE` with nothing inserted is
retried with a time bound.  Its `unmap_mapping_range` does *not* have
Linux's semantics (callers pass `vm_private_data`): drm-kmod patches
the call sites.  So FreeBSD has no generic answer for revocation.

## Design

### Files and devices (M1)

- `register_chrdev(major, name, fops)` records `major → fops`
  (today a no-op).  A generic cdevsw `d_open` builds an inode with
  `i_rdev = dev`, a Linux file with the recorded fops, calls
  `f_op->open`, and installs it with `fd_clone(..., &linux_fileops)`.
  `drm_cdevsw.c` shrinks to that cdevsw; the open/read/poll/close code
  in it goes (DRM's own functions run instead).
- Errors: `-ERESTARTSYS` → `ERESTART`; `f_flags` from the open flags.
- accel (`/dev/accel`) has its own major: same mechanism, later.

### VMAs and faults (M2) — `linux_mmap.c`

- `linux_fileops.fo_mmap` (every Linux file: DRM, dma-buf) builds a
  `vm_area_struct` and calls `f_op->mmap(file, vma)`, then returns a
  UVM object (one per mmap call) whose pager bridges to the VMA.
- **Object-relative addresses.**  At `fo_mmap` time UVM has not chosen
  an address, and later fork, partial munmap and mremap change
  addresses.  So the VMA uses `vm_start = 0`, `vm_end = size`, and
  `vmf->address = (page index in object) << PAGE_SHIFT`.  Handlers
  only use addresses relative to `vm_start` with `vm_pgoff`, so this
  is invisible to them, and the mapping survives entry splits/moves.
- Fault: `pgo_fault` fills `struct vm_fault` (`vma`, `address`,
  `pgoff`, `flags` with `FAULT_FLAG_ALLOW_RETRY`) and calls
  `vm_ops->fault`.  `vmf_insert_pfn_prot(vma, addr, pfn, prot)`
  `pmap_enter`s into the faulting map at the entry address for that
  object page (clipped to the entry: TTM prefaults 16 pages), with
  cacheability from `prot` (`PMAP_WRITE_COMBINE`, `PMAP_NOCACHE`).
  Eager inserts at mmap time (`remap_pfn_range`, `dma_mmap_*`) are
  recorded and served at fault time.
- `mmap_read_unlock(vmf->vma->vm_mm)` inside a fault =
  `uvmfault_unlockall`; return codes: `RETRY` → `ERESTART`, `NOPAGE`
  → 0 (retry access; bounded in time as in FreeBSD), `SIGBUS` →
  `EFAULT`/`EINVAL`, `OOM` → `ENOMEM`.
- `vm_ops->open` / `close` on `pgo_reference` / `pgo_detach` (one per
  map entry, as Linux has one per VMA).  Private (copy-on-write)
  mappings are refused, as NetBSD's TTM did.

### Revocation (M3)

- Each `address_space` keeps a table `pgoff → physical address` of
  pages inserted for it (xarray), recorded by `vmf_insert_pfn_prot`
  into `vma->vm_file->f_mapping` *at fault time* (dma-buf mmap
  switches `vm_file` to the DRM file first, so revocation through
  the DRM mapping covers it, as in Linux).
- `unmap_mapping_range(mapping, off, len, even_cows)`: for each
  recorded page in the range, revoke every user mapping of it —
  `pmap_page_protect(pg, VM_PROT_NONE)` for RAM, `pmap_pv_protect(pa,
  VM_PROT_NONE)` for device memory — and drop the record.  Revoking
  by physical page (not by virtual range) cannot hit unrelated or
  wired mappings and needs no `vm_map` locks: the mechanism NetBSD's
  port relied on, keyed by file offset instead of patched driver code.
- Device memory must be pv-tracked.  Hooks, no driver patches:
  `arch_io_reserve_memtype_wc` (amdgpu, radeon, nouveau),
  `io_mapping_init_wc` (i915), and a fallback in
  `vmf_insert_pfn_prot` that tracks the whole PCI BAR containing an
  untracked address (one list entry per BAR keeps lookups cheap);
  untrack at `arch_io_free_memtype_wc` / detach.
- Architectures without pv tracking (riscv, sparc64, ...): mapping
  device memory fails with a diagnostic until they have it.

### Pages and DMA (M4)

- `alloc_pages(gfp, order)` / `__free_pages` on `uvm_pglistalloc`
  (contiguous for order > 0, `GFP_DMA32` → below 4 GiB);
  `struct page` wraps `struct vm_page` (already).
- CPU mappings: `kmap_local_page` / `kmap` via the direct map where
  there is one, else `uvm_km` + `pmap_kenter_pa`; `vmap`/`vunmap`;
  `ioremap_wc/_cache`, `memremap`, `io_mapping_*` on `bus_space` /
  `pmap_kenter_pa` with cache flags.
- DMA: the Linux `struct device` carries the `bus_dma_tag_t` (from
  `pci_attach_args`); `dma_map_page/sg`, `dma_alloc_coherent/attrs`
  on `bus_dmamap_*` / `bus_dmamem_*`, with a table from DMA address to
  map for unmapping (FreeBSD's approach).  Linux-layout scatterlists.
- `list_lru` (plain locked lists), `shrinker` (registered, not yet
  called: UVM has no reclaim hook — pools are bounded by TTM's
  limits), `cc_platform_has` (false).  shmem: `shmem_file_setup`
  fails cleanly at first (TTM swap-out then fails, which it handles);
  shmem on UVM anonymous objects comes with i915 / shmem drivers.

### PCI driver bridge (M5)

- `pci_register_driver` records the driver (from its `module_init`).
- Generic helpers for a NetBSD attachment: match walks the recorded
  drivers' `id_table`; attach sets up the `pci_dev` and calls
  `probe` from a `config_mountroot` callback (firmware needs the root
  file system); detach calls `remove`; pmf calls `driver.pm`.
- Per-driver glue becomes a cfattach of ~30 lines.  The glue's
  `pci/drm_pci.c` (upstream has its own), `drm_pci_busid.c` (rewrite
  on `pdev`), hand-written `drm_dev_alloc`/`register` go.

### Console and fbdev (M6)

- `fb_info` with the fields MIT code uses (`drm_fb_helper.c`,
  `drm_fbdev_ttm.c`); `register_framebuffer` attaches a generic
  wsdisplay/genfb child from it (replaces `drmfb.c`, `drmfb_pci.c`,
  per-driver `*fb.c`); `fb_set_suspend`.
- `drm_gem_framebuffer_helper.c`: upstream is GPL — build it under
  `MKDRM_GPL`, keep the BSD replacement (updated to 7.3) otherwise.

### Cleanup (M7)

- `sys/modules/drmkms/Makefile` has drifted from `files.drmkms` (lists
  `drm_gem_cma_helper.c`, `drm_hdcp.c`, `drm_memory.c`, `drm_vm.c`):
  generate or check it.  Delete `drm_gem_vm.c`, stale glue.

## Order

Phase A, to compile (declarations; stubs fail cleanly): M1, M5,
headers of M2–M4 and M6.  Phase B, to run: M2 → M3 (needs M2) and M4
(independent), then M6.  First driver: amdgpu (TTM, no shmem GEM, no
`apply_to_page_range`).  i915 needs `i915_mm.c` handled (replacement
file or an `apply_to_page_range` built on the same inserts) and
shmem; later.

## Testing

- M1, M4 (allocation, tables): rump on Linux and NetBSD.
- M2, M3 need a real kernel (rump has no faulting pmap): a test kernel
  module exposing a Linux-file character device with `vm_ops->fault`
  and an ioctl that revokes and moves pages; an ATF test maps it,
  reads, revokes, checks the refault sees the new page, and covers
  fork, partial munmap, mremap, MAP_PRIVATE refusal, retry/NOPAGE.
  Runs in the dev VM.

## Open questions and risks

1. **Cache aliasing** (x86 only; **decision pending**).  Linux changes
   the kernel direct map's caching for system pages it maps WC/UC to
   user space (`set_pages_array_wc/uc`, from `ttm_pool_apply_caching`,
   which is `#ifdef CONFIG_X86`).  NetBSD's amd64 direct map is 2 MiB
   write-back pages with no per-page attribute change; a WB alias of a
   WC page is undefined behaviour on some CPUs.  Two parts:
   - **Without pmap work (proposed first step).**
     `amdgpu_bo_support_uswc()` (and radeon's equivalent) return false
     when `CONFIG_X86_PAT` is not defined: all GTT system memory is
     then cached and snooped by the GPU — Linux's own supported
     fallback, costing some streaming-upload speed.  amdgpu's other
     uncached placements (doorbells, MMIO remap) are device memory, not
     RAM.  So: drop `CONFIG_X86_PAT` from the three flag lists, and make
     the compat `set_pages_array_wc/uc` and `set_memory_wc/uc` fail
     loudly, so a driver that still asks shows up at once.  ARM is not
     affected: `drm_arch_can_wc_memory()` is false there.
   - **The pmap work (later: performance, and before i915/xe).**  A
     machine-dependent `pmap_set_cacheattr(pa, npages, mode)` behind
     `set_pages_*`/`set_memory_*`: split the containing 2 MiB
     direct-map page into 4 KiB entries (allocate a page-table page,
     install it atomically with identical translations, minding
     large-page-split errata); set PAT bits on the small entries
     (`pat_init` already programs a WC slot, `pmap_pat_flags` already
     encodes it); shoot down the TLB on all CPUs (direct-map entries
     are global); `clflush` the pages when going to WC/UC; record each
     page's mode in `struct pmap_page` so `kmap`/`vmap` match it and
     conflicting requests are refused (Linux's memtype tracking);
     restore WB before pages return to UVM (TTM calls `set_pages_wb`
     before freeing); no eager re-merge.  Tests: a kernel test that
     changes a page and checks its PTE, a concurrency stress, AMD and
     Intel machines.  Rough size: a few hundred lines in a delicate
     area, about a week plus testing.  i386 has no direct map: mostly
     bookkeeping there.
   - Related, smaller: the direct map spans every physical address up
     to the end of RAM, so with RAM above 4 GiB it includes the PCI
     window below 4 GiB — a WB alias of 32-bit BARs (effectively UC
     through firmware MTRRs).  Belongs with the pmap work.
2. **Shrinkers** need a UVM pagedaemon hook (kernel change) to give
   memory back under pressure.
3. **pv tracking** missing on some architectures (above).
4. **Built-in kernels**: autoconf matches before module init; the
   `*_guarantee_initialized` kludge must run initcalls (and so
   `pci_register_driver`) before match.
5. **userptr** (`mmu_interval_notifier`, `pin_user_pages`): stubbed to
   fail; amdgpu and others handle that.  Real support later.
