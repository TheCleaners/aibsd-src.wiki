# Memory and DMA

*Part III of the [system development guide](Home).*

A GPU driver allocates memory for itself, manages large buffers that
user space maps and the GPU reads and writes, and tells hardware where
memory is.  This chapter covers the kernel allocators, pages and
virtual memory objects, and DMA, on NetBSD, on Linux, and in the
compat layer.  Parts marked **(stub)** are abridged.

## Allocating memory

**NetBSD.**

- kmem(9): `kmem_alloc(size, KM_SLEEP)` / `KM_NOSLEEP`, `kmem_zalloc`,
  freed with **the same size**: `kmem_free(p, size)`.  `KM_SLEEP` may
  sleep and never fails; `KM_NOSLEEP` may fail and may be used where
  sleeping is not allowed.  The `kmem_intr_*` variants may be called
  from interrupt context.
- pool_cache(9): many objects of one size, with per-CPU caches and
  optional constructors — for frequently allocated structures.
- uvm_km(9): kernel virtual address space directly
  (`uvm_km_alloc(kernel_map, size, align, UVM_KMF_WIRED | ...)`), for
  large or page-granular allocations.

**Linux.**  `kmalloc(size, gfp)` / `kzalloc` / `kcalloc` /
`krealloc`, freed with `kfree(p)` — **without a size**; `vmalloc` for
large virtually contiguous memory, `kvmalloc` choosing between them;
slab caches (`kmem_cache_create`).  The GFP flags say what the
allocation may do: `GFP_KERNEL` may sleep, `GFP_ATOMIC`/`GFP_NOWAIT`
may not, `__GFP_ZERO` zeroes, others steer reclaim.

**Compat.**  `kmalloc()` (`<linux/slab.h>`) prepends a small header
recording the size, allocates with `kmem_intr_alloc()`, and returns the
memory after the header; `kfree()` reads the size back.  `GFP_KERNEL`
maps to `KM_SLEEP`, `GFP_ATOMIC` and `GFP_NOWAIT` to `KM_NOSLEEP`.
`kvmalloc` is `kmalloc`.  Managed allocations (`devm_kzalloc`) are in
[devices](Devices-and-drivers#managed-resources).

## Pages and virtual memory objects (stub)

- **NetBSD UVM**: physical pages are `struct vm_page`
  (`uvm_pagealloc`, `uvm_pglistalloc` for constraints such as
  contiguity or address limits); a **UVM object** (`struct uvm_object`)
  is a source of pages — anonymous memory comes from `uao_create()`,
  and is what DRM buffers are made of; `uvm_map()` maps an object into
  a process; a driver's `mmap` either returns physical addresses per
  page (`d_mmap`) or hands out a UVM object (`fo_mmap`), whose pager
  then supplies pages on faults.  Reading: Cranor's UVM thesis.
- **Linux**: `struct page`, increasingly grouped into **folios**;
  `alloc_pages()`; shmem files (an anonymous file in tmpfs) back GEM
  buffers, reached through the file's `address_space`; user mappings
  of a buffer are found and removed with `unmap_mapping_range()`.
- **Compat**: `struct page` wraps `struct vm_page` (`<linux/mm_types.h>`);
  GEM buffers will live in UVM anonymous objects — the folio/shmem API
  over them is an open problem, and `unmap_mapping_range()` panics
  until it is solved (silently stale mappings of moved memory would
  corrupt it).

## DMA

**NetBSD: bus_dma(9).**  Device-visible memory goes through a **tag**
(`bus_dma_tag_t`, handed down by the bus in the attach args; it knows
the device's address limits, IOMMU, bounce buffers):

```c
/* DMA-safe memory, e.g. a ring the device reads */
bus_dmamem_alloc(dmat, size, align, 0, &seg, 1, &nseg, BUS_DMA_WAITOK);
bus_dmamem_map(dmat, &seg, nseg, size, &kva, BUS_DMA_WAITOK);

/* mapping existing memory for the device */
bus_dmamap_create(dmat, size, nsegs, maxsegsz, 0, BUS_DMA_WAITOK, &map);
bus_dmamap_load(dmat, map, buf, size, NULL, BUS_DMA_WAITOK);
/* map->dm_segs[i].ds_addr: what to tell the device */
bus_dmamap_sync(dmat, map, 0, size, BUS_DMASYNC_PREWRITE);
/* ... device works ... */
bus_dmamap_sync(dmat, map, 0, size, BUS_DMASYNC_POSTREAD);
bus_dmamap_unload(dmat, map);
```

The `sync` calls are not optional even on cache-coherent machines:
they are where bounce buffers are copied and barriers issued.

**Linux: the DMA API.**  Everything takes the `struct device`:
`dma_set_mask_and_coherent(dev, DMA_BIT_MASK(n))` once;
`dma_alloc_coherent(dev, size, &dma_addr, gfp)` for shared memory;
`dma_map_page()`/`dma_map_sg(dev, sgl, n, dir)` for streaming mappings
of existing memory, with `dma_sync_*` and `dma_unmap_*`; scatter-gather
tables (`struct sg_table`, chains of `struct scatterlist` with page,
offset, length and DMA address) describe discontiguous buffers.

**Compat today, and where it is going.**

- `struct sg_table` holds a **NetBSD-shaped** scatterlist: an array of
  pages plus a bus_dma map and tag (`linux_sgt.c`), built from pages or
  from bus_dma memory.  Linux 7.3 code walks scatterlists entry by
  entry (`for_each_sgtable_dma_sg`, `sg_dma_address`), so this needs
  Linux's layout. (open)
- `dma_map_sg()` and `dma_addressing_limited()` take a **bus_dma tag or
  NetBSD device_t**, a 5.6-era edit that matched NetBSD-edited callers.
  With unedited Linux code they must take the Linux `struct device`.
  (open)
- The 5.6 port put the DMA tag in `struct drm_device` by editing it;
  with pristine headers that is not possible.  The natural home is the
  compat `struct device` (FreeBSD's LinuxKPI keeps a `dma_priv` there):
  the PCI glue would store the attach args' tag in `pdev->dev`, and
  every `dma_*` call would find it there. (planned)

## Further reading

kmem(9), pool_cache(9), uvm(9), uvm_km(9), uvm_map(9), bus_dma(9);
Charles D. Cranor, *The Design and Implementation of the UVM Virtual
Memory System*; Jason R. Thorpe, *A Machine-Independent DMA Framework
for NetBSD* (`share/doc/papers/bus_dma`);
`sys/external/bsd/common/include/linux/slab.h`,
`sys/external/bsd/drm2/linux/linux_sgt.c`,
`sys/external/bsd/drm2/include/linux/mm_types.h`.
