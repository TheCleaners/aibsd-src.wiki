*Part B4, chapter 6 (The kernel: memory) · previous: [Contiguous physical memory](Contiguous-physical-memory) · [contents](Home) · next: [Shared memory objects](Shared-memory-objects)*

# Memory and DMA

A GPU driver allocates memory for itself, manages large buffers that
user space maps and the GPU reads and writes, and tells hardware where
memory is.  This chapter covers the kernel allocators, pages and
virtual memory objects, and DMA, on NetBSD, on Linux, and in the
compat layer.  The concepts underneath -- address spaces, faults,
paging, swap -- are explained in
[Virtual memory, from the ground up](Virtual-memory).  Page tables, TLBs and memory types have
[their own chapter](Page-tables-TLBs-and-memory-types).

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

**Compat.**  `kmalloc()` (`<linux/slab.h>`) has two shapes.  Up to
a page it prepends a small header recording the size, allocates with
`kmem_intr_alloc()`, and returns the memory after the header; above a
page it returns a page-aligned run of physically contiguous pages with
no header (below).  `kfree()` tells the two apart by the address and
finds the size in the header or in the run's record.  `GFP_KERNEL`
maps to `KM_SLEEP`, `GFP_ATOMIC` and `GFP_NOWAIT` to `KM_NOSLEEP`.
`kvmalloc` is `kmalloc` up to a page (or when the caller may not
sleep); beyond, a run of up to 4 MB if one is free (as Linux tries
`kmalloc` up to its largest order first), else vmalloc memory.
`kvfree` frees either.  Managed allocations (`devm_kzalloc`) are in
[devices](Devices-and-drivers#managed-resources).

### Why kmalloc memory must be physically contiguous

Linux's `kmalloc` memory comes from the slab allocator, or above its
largest slab from the page allocator, on physically contiguous pages.
Drivers rely on it: a buffer from `kmalloc` is described to a device
with one scatterlist entry (`sg_init_one`, `sg_set_buf`), one DMA
segment, or one virtio descriptor.  A virtio-gpu command buffer, for
example, goes to the host as a single entry whatever its size.

kmem(9) is physically contiguous only up to a page.  Its pool caches'
size classes stop at a page, the pools take their memory a page at a
time, and an item never crosses a pool page, so an allocation whose
total (the request, the compat header and kmem's own size word in a
`DIAGNOSTIC` kernel) fits in a page lies in one physical page.  Larger
allocations come from `uvm_km_kmem_alloc`: virtually contiguous pages,
each allocated on its own, almost never physically adjacent.  The
boundary is the total, not the request: a `kmalloc(PAGE_SIZE)` is
already over it.  The compat `kmalloc` therefore uses kmem only up to
a page and takes larger allocations as runs.

### Runs above a page

`linux_kmalloc_large` (`sys/external/bsd/common/linux/linux_slab.c`)
takes a run of whole pages from `uvm_pglistalloc` (one segment, page
alignment, any physical address).  Where the port maps all RAM in its
direct map (amd64, aarch64) the run is used through it; elsewhere it
is entered page by page into fresh kernel virtual space.  A red-black
tree keyed by address records each run in use with its requested size,
for `kfree` and `ksize`.

**Only callers that may sleep get new runs.**  `uvm_pglistalloc` may
sleep and, to search the free lists, drains every CPU's page cache with
cross-calls, even when asked not to wait.  Neither is allowed in
interrupt context or under a spin lock, so a new run is taken only for
a `KM_SLEEP` caller in thread context.

**A cache of freed runs serves every context.**  A freed run of up to
128 pages goes onto a list for its page count instead of back to UVM,
as long as the cache holds at most 1/512 of RAM (at least 128 pages).
Any caller, interrupt handlers included, takes a cached run of the
right page count under a spin lock.  Drivers allocate the same sizes
over and over, so after the first round almost every large `kmalloc`
is served from the cache.  A callout looks every five seconds while
runs are cached: if none was taken since the last look, it gives them
all back, so a burst does not keep its pages for good.  Pages go back
to UVM in thread context; when a run is released from interrupt
context, or the port has no direct map (unmapping takes the
`kernel_map` lock), the release is deferred to a workqueue whose work
item is stored in the run itself.

**A failed attempt backs off.**  The run is asked for without
waiting, so it gets free runs only -- relocation, which makes runs out
of movable pages, serves only requests that may wait
([Contiguous physical memory](Contiguous-physical-memory#relocation-making-a-run)).
After long uptimes a long enough free run may be missing, and each
failed search walks the page arrays of the segments it covers.  After a
failure no new run is tried for a tenth of a second, doubling with
each further failure up to ten seconds; a success resets it.

**The fallback is kmem memory with a header.**  A caller that may not
sleep and finds no cached run, a caller during the backoff, and a
caller for whom `uvm_pglistalloc` found nothing get what all `kmalloc`
memory was before: kmem memory behind the size header, correct for the
CPU but only virtually contiguous.  Users of physical pages handle it:
`sg_set_buf` and `sg_init_one` record the buffer's kernel address in
the scatterlist entry (`nb_kva`, a field of NetBSD's own), the virtio
bridge walks such an entry page by page with `pmap_extract`, merging
pages that happen to be adjacent, and `dma_map_sg` refuses an entry
whose pages are not one run (`EINVAL`, with a message) rather than map
the wrong memory.  Lacking compaction is a gap in the NetBSD core
([Backlog](Backlog#netbsd-core-changes)).

**`kfree` tells a run by its alignment.**  A run starts on a page
boundary; header memory never does, because the pointer returned is
just past the header and the header and at least one byte share one
pool item.  That is why `kmalloc(0)` allocates a byte: the header alone
could end exactly at the end of a pool page, and the pointer after it
would then be page-aligned.  (`kmalloc(0)` thus returns a distinct
pointer, not Linux's `ZERO_SIZE_PTR`; `ZERO_OR_NULL_PTR` is a null
test.)  `krealloc` is `kmalloc`, copy and `kfree`, so it moves between
the two shapes freely.

**Counters.**  `vmstat -e` lists three event counters under "linux
kmalloc": "contig new" (runs taken from UVM), "contig reused" (runs
taken from the cache) and "contig fallback" (allocations above a page
that got kmem memory).  A growing "contig fallback" in real use means
scattered buffers reach devices, the case that compaction would fix.
UVM counts every contiguous request itself, and `vmstat -F` shows how
fragmented free memory is
([Contiguous physical memory](Contiguous-physical-memory#measuring-it)).

**Devices see the segment limit too.**  A run is one segment to a
device where vmalloc or fallback memory is one per page.  The virtio
standard caps a request, indirect table included, at the queue size,
and the virtio bridge refuses a longer one with `E2BIG` rather than
send it as Linux's ring does
([Backlog](Backlog#compat-layer-gaps): virtio-gpu does not handle that
error).

## Pages and virtual memory objects

**NetBSD: UVM.**  Physical pages are `struct vm_page`
(`uvm_pagealloc()`; `uvm_pglistalloc()` when there are constraints:
contiguity, alignment, an address limit such as "below 4 GiB").  A
**UVM object** (`struct uvm_object`) is a source of pages with a
**pager** (`struct uvm_pagerops`) that knows how to produce them;
anonymous memory is `uao_create()`.  `uvm_map()` puts an object into a
process's address space as a **map entry** (`struct vm_map_entry`:
start, end, object, offset into the object, protection).  Nothing is
in the page tables yet: the first access faults, and the fault
handler asks the object's pager for the page, then enters it into the
**pmap** (the machine-dependent page tables) with `pmap_enter()`.
Reading: Cranor's UVM thesis.

**Linux: struct page and folios.**  `alloc_pages(gfp, order)` returns
2<sup>order</sup> contiguous pages; a **folio** is a group of pages
handled as one (the page cache and shmem work in folios now).  A
**shmem file** is an anonymous file in an internal tmpfs; GEM buffers
of many drivers live in one, reached through the file's
`address_space` (`file->f_mapping`), the object that also indexes all
mappings of the file.

**The compat layer: `struct page` is a `struct vm_page`.**  The compat
`struct page` is a union whose first member is the `vm_page`, so a
pointer to one is a pointer to the other, and an array of pages indexes
like the `vm_page` array of its physical segment (`page + i` is the next
page in memory, as Linux code assumes for multi-page allocations).

Linux code also stores data in a page it owns: TTM's page pool keeps
the allocation order (or its DMA record) in `page->private` and links
pooled pages through `page->lru`; amdgpu tags its pages through
`page->mapping`.  `vm_page` has no spare room, so those names overlay
fields that UVM does not read for a page without an object or anon:

| Linux field | `vm_page` field(s) | why it is free |
|---|---|---|
| `lru` | `pageq` | links only free pages and `uvm_pglistalloc`'s result list |
| `mapping` | `loan_count`, `wire_count` | read for object and anon pages, and by `uvm_pagefree` |
| `private` | `offset` | meaningful only with an object |

`__free_pages` clears them before UVM gets the page back, and
compile-time assertions pin the offsets.

**`pdqueue` and `pqflags` belong to the page daemon, always.**  UVM
batches page-queue operations: `uvm_pagedequeue()` and friends set an
*intent* in `pqflags` and put the page in a per-CPU array, and the
page is unlinked from its active or inactive queue only when that
batch is processed (`uvmpdpol_pagerealize`).  A page freed from a
queue can therefore still be linked on it after it has been allocated
again.  Code that owns a page must never write `pdqueue`: the queue's
neighbours point at it, and the page daemon panics on the broken links
("TAILQ_* back", `uvm_pdpolicy_clock.c`) at some later, unrelated
dequeue.

**Allocating pages** (`alloc_pages`, `linux_page.c`).  A single page
comes from `uvm_pagealloc()` (which zeroes on request and can use the
reserve for `__GFP_HIGH`); larger or below-4 GiB requests from
`uvm_pglistalloc()`, aligned to their size as Linux's buddy allocator
aligns them.  Who waits follows Linux: a caller that may sleep waits
for single pages and small orders (up to `PAGE_ALLOC_COSTLY_ORDER`,
3); larger orders are opportunistic, because a waiting contiguous
allocation in UVM evicts pages until a large enough run appears.
`__GFP_RETRY_MAYFAIL` waits while the page daemon can still reclaim
(`uvm_reclaimable()`), then fails.  Plain `kmalloc` asks kmem(9) only
one question, whether it may sleep; every other GFP flag is a hint.

**Kernel mappings.**  `kmap_local_page` is the direct map (amd64,
aarch64), which already has the page's cache mode.  `vmap(pages, n,
flags, prot)` and `vmap_pfn` map into fresh kernel virtual space and
record the range by address, because `vunmap(addr)` gets only the
address.  A page whose cache mode is not write-back is mapped in its
own mode whatever `prot` says, as `pmap_enter` does (see
[Caching attributes](#caching-attributes)).  `ioremap*` map device
memory uncached, write-combining or cached and refuse RAM, as Linux
does; `memremap(MEMREMAP_WB)` of RAM returns the direct map.  A
`pgprot_t` is a UVM protection ored with a pmap cache mode, which is
what `pmap_kenter_pa` takes.

**shmem files on UVM anonymous objects** (`linux_shmem.c`).  Linux's
shmem files are swappable anonymous memory with a file's interface;
TTM keeps swapped-out buffers in them and GEM's shmem objects live in
them.  UVM's equivalent is the **anonymous object**
(`uao_create(size, 0)`): a UVM object whose pager produces zero-filled
pages on first use and reads pages back from swap, and whose pages the
page daemon pages out like any anonymous memory.  So a compat shmem
file is an anonymous Linux file whose inode's `address_space` holds
such an object (`a_obj`), released with the inode.

Linux holds a page through a **reference count**; UVM keeps a page in
memory by **wiring** it.  The two meet in `uvm_obj_wirepages()` and
`uvm_obj_unwirepages()`, which bring a range of an object's pages in
and wire or unwire them.  `shmem_read_folio_gfp()` wires the page and
returns it; `folio_put()` unwires it.  Wirings count, so references
nest, and once the last one is gone the page is an ordinary anonymous
page again, free to go to swap.  The page's busy bit (`PG_BUSY`) is
Linux's page lock.

Truncating a range frees the pages that are in memory (`pgo_put` with
`PGO_FREE`) and the swap copies of the whole range
(`uao_dropswap_range()`, which counts in pages, not bytes), whether
the pages are in memory or out on swap.

**Pages below 4 GiB.**  The anonymous object's pager takes pages
wherever UVM finds them, but a device that can address only 4 GiB
needs its shmem pages below that (Linux: `__GFP_DMA32` in the
mapping's allocation flags).  Reading a page with `__GFP_DMA32` moves
it if necessary: a page from below 4 GiB (`uvm_pglistalloc()` with an
upper limit) gets a copy of the contents and takes the old page's
place in the object (`uvm_pagereplace()`), and the old page is freed.
Linux does the same for a page in the wrong memory zone
(`shmem_replace_folio()`).  A page that goes out to swap and comes back
may land anywhere again; the next read with `__GFP_DMA32` moves it
again.

Folios are single pages here: shmem pages are single pages, and TTM
does not make compound pages.  `struct folio` therefore *is* its page,
and the folio calls reduce to page calls (`folio_nr_pages()` is 1,
`folio_index()` is the page's offset in its object).

## Mapping memory into a process

This is how user space gets at GPU buffers: it `mmap`s the DRM device
file at a "fake offset" that names the buffer.

**NetBSD.**  A character device can map memory in two ways:

- `d_mmap(dev, off, prot)` returns a physical address cookie for one
  page at a time; the device pager (`uvm_device.c`) enters it.  Simple,
  but the driver never hears about faults and cannot take mappings
  back.
- A cloned file's `fo_mmap(fp, &off, size, prot, &flags, &advice,
  &uobj, &maxprot)` hands back a **UVM object**; UVM maps it, and the
  object's pager handles faults.  A pager may provide **`pgo_fault`**,
  a "special" fault routine that does the whole job itself instead of
  returning pages:

  ```c
  /* called with the map (read), the amap if any and uobj->vmobjlock held */
  int pgo_fault(struct uvm_faultinfo *ufi, vaddr_t vaddr,
      struct vm_page **pps, int npages, int centeridx,
      vm_prot_t access_type, int flags);
  ```

  It must unlock everything before returning
  (`uvmfault_unlockall(ufi, amap, uobj)`), call `pmap_update()` after
  its `pmap_enter()`s, and return 0 (done — the access is retried by
  the hardware), `ERESTART` (UVM restarts the fault from scratch: use
  it after dropping the locks to sleep), `ENOMEM` (UVM waits for
  memory, then restarts) or another error (the process gets a signal).
  `pmap_enter(pmap, va, pa, prot, flags)` takes cache attributes in
  `flags` (`PMAP_WRITE_COMBINE`, `PMAP_NOCACHE`) and `PMAP_CANFAIL`.
  Lifetime: `pgo_reference` when a map entry starts using the object
  (mmap, fork, entry split), `pgo_detach` when one stops.

NetBSD's 5.6 DRM put a UVM object inside every GEM object and TTM
buffer and gave them `pgo_fault` routines that `pmap_enter`ed the
buffer's pages directly into the faulting map
(`git show trunk:sys/external/bsd/drm2/ttm/ttm_bo_vm.c`).

**Linux.**  `mmap` builds a **VMA** (`struct vm_area_struct`:
`vm_start`, `vm_end`, `vm_pgoff` — the file offset in pages —,
`vm_flags`, `vm_page_prot`, `vm_file`, `vm_private_data`, `vm_ops`)
and calls the file's `f_op->mmap(file, vma)`.  The driver either fills
the page tables at once (`remap_pfn_range`, `dma_mmap_*`) or installs
`vm_ops` whose **`fault(vmf)`** handler is called per faulting page
with a `struct vm_fault` (`vma`, `address`, `pgoff`, `flags`) and
inserts **page frame numbers** with `vmf_insert_pfn(_prot)()` or
pages with `vmf_insert_page()`.  It returns `VM_FAULT_NOPAGE` (done),
`VM_FAULT_SIGBUS`, `VM_FAULT_OOM` or `VM_FAULT_RETRY`.  `vm_ops->open`
and `close` run for each VMA that comes and goes (fork, split).

The **retry protocol**: a fault runs holding the process's `mmap_lock`
(for reading).  A handler that must sleep — waiting for a buffer's
reservation lock or for the GPU to finish moving it — may, if
`vmf->flags` has `FAULT_FLAG_ALLOW_RETRY`, drop the lock itself with
`mmap_read_unlock(vmf->vma->vm_mm)`, sleep, and return
`VM_FAULT_RETRY`; the core then faults again.  TTM does exactly this
(`ttm_bo_vm_reserve`, `ttm_bo_vm_fault_idle`).  It is the same idea as
UVM's `ERESTART` after `uvmfault_unlockall`.

**The compat layer** (`linux_mmap.c`).  Every Linux file's `fo_mmap`
builds a VMA, calls `f_op->mmap(file, vma)` and returns a UVM object
of its own (`struct linux_vma`) that holds the VMA; the object's
`pgo_fault` calls `vm_ops->fault`.

- **Addresses relative to the mapping.**  When `fo_mmap` runs, UVM has
  not chosen an address yet, and later `munmap`, `mprotect`, `fork`
  and `mremap` split, copy and move the map entries.  So `vm_start` is
  0 and `vm_end` the size, and a fault at byte offset *o* of the
  mapping has `vmf->address` = *o* and `vmf->pgoff` = `vm_pgoff` +
  *o* / page size.  Handlers use addresses only relative to
  `vm_start`, so they cannot tell.
- **Entering pages.**  `vmf_insert_pfn_prot(vma, address, pfn, prot)`
  turns the mapping offset back into an address of the faulting map
  entry (`entry->start + (offset - entry->offset)`) and `pmap_enter`s
  there, with the cache mode from `prot`; a page with a pmap cache
  attribute keeps its own.  An offset the entry does not cover is
  skipped: TTM prefaults the pages after the faulting one, and those
  may have been unmapped.  On x86 the call is `pmap_enter_ma`, because
  `pmap_enter` is a weak alias, which modules cannot link.
- **One VMA per mmap.**  All entries made from one mmap share its VMA.
  UVM calls `pgo_reference` for each new entry and `pgo_detach` for
  each one removed: these are Linux's `vm_ops->open` and `close`.  The
  first reference is the mmap itself, which Linux does not open.
- **Retry.**  `mmap_read_unlock()` during a fault unlocks UVM's maps
  (`uvmfault_unlockall`), and the fault ends in `ERESTART`, so UVM
  looks it up again.  `VM_FAULT_NOPAGE` returns 0 (the access is
  retried), `VM_FAULT_SIGBUS` is `EINVAL` (SIGBUS), `VM_FAULT_SIGSEGV`
  `EACCES` (SIGSEGV), `VM_FAULT_OOM` `ENOMEM` (UVM waits for memory).
  The fault in progress is kept per thread, for `vmf_insert_pfn` and
  `mmap_read_unlock` to find.
- **Eager mappings.**  `remap_pfn_range` at mmap time has no address
  to enter pages at; the ranges are recorded and entered at fault time.
- dma-bufs map through their exporter's `ops->mmap`, from their own
  descriptor or forwarded by an importer (`dma_buf_mmap`).

## Taking mappings back

A GPU buffer moves: from VRAM to system memory when VRAM fills up,
back when it is used again, away on reset or unplug.  Every user
mapping of the old location must go, so that the next access faults
and finds the new one.

**Linux** keeps, in each `address_space`, a tree of all VMAs mapping
the file (`i_mmap`).  `unmap_mapping_range(mapping, offset, len,
even_cows)` walks it and clears the page-table entries of every VMA
that covers that file range.  DRM calls it through
`drm_vma_node_unmap()`; TTM, amdgpu and i915 call it directly.

**Two ways to find mappings.**  Revoking needs a *reverse map*: from
memory to the page-table entries that map it.  There are two kinds,
and the choice decides the design:

- **By physical page**: for each page, the list of places it is
  mapped.  NetBSD's pmaps keep one for RAM (the pv lists;
  `pmap_page_protect(pg, VM_PROT_NONE)` removes every mapping of a
  page), and Linux has one too (rmap), used to page memory out.
  Device memory has no `vm_page`, but NetBSD can be asked to keep pv
  lists for a physical range anyway (`pmap_pv_track`,
  `pmap_pv_protect`): 40 bytes per 4 KiB page, in a list of ranges
  searched linearly, on some architectures only.
- **By mapping**: for each file (`address_space`), the places it is
  mapped -- VMAs and their address ranges.  Revoking a file range
  means visiting those and clearing that range in each.  This is
  Linux's `unmap_mapping_range`: it walks the mapping's `i_mmap` tree
  of VMAs.  Its cost is in the number of mappings, not the amount of
  memory, and it works the same for RAM and device memory.

GPU memory tips the balance towards the second: with resizable BAR a
GPU exposes all of its VRAM, and tracking it page by page would cost
about 1% of VRAM in RAM (160 MB for 16 GB) and slow every device
mapping's lookup.

**NetBSD's 5.6 DRM** used the first kind, with drivers patched to
track their apertures and revoke pages themselves.  **FreeBSD's
LinuxKPI** changes `unmap_mapping_range`'s arguments and patches the
callers.

**The compat layer** (`linux_mmap.c`) does what Linux does, on UVM:

- Every `address_space` lists the compat VMAs mapping it
  (`a_vmas`); a VMA registers on the file it ends up with after
  `f_op->mmap` (a dma-buf's file shares the DRM device's mapping, so
  both are found).
- UVM does not tell an object where it is mapped, so each VMA learns
  it at fault time: a fault records the process, its vmspace and the
  faulting map entry's range (a *span*) before the handler enters any
  page.  Overlapping spans merge.
- `unmap_mapping_range(mapping, offset, len, even_cows)` takes a
  snapshot of the spans whose VMA overlaps the file range, then, for
  each, checks that the process still has that vmspace, walks the map
  entries in the span that still map the VMA's object, and
  `pmap_remove`s the range's pages from them.
- Spans may be stale -- part of the mapping unmapped, the entry split
  or replaced.  Removing too much only causes extra faults, so stale
  spans are harmless; the checks keep them from touching unrelated
  memory.
- Nothing is missed: a fault records its span before entering pages,
  and drivers serialize faults and revocation of a buffer with the
  buffer's own lock (TTM holds the reservation lock in both), so a
  revocation sees every span of every page that was entered before it.
- Faults in another process's address space (a debugger reading a GPU
  mapping) are refused, since their span would name the wrong
  process.

## Caching attributes

GPU buffers are often mapped **write-combining** (WC: writes are
buffered and sent in bursts; reads are slow and uncached) or
**uncached** rather than normally cached (WB).  Mapping the same
physical page with *different* attributes at two addresses — say WB
in the kernel's direct map and WC in a process — is undefined
behaviour on some CPUs (corrupted data or machine checks).  Linux
therefore changes the attribute of the kernel's own mapping first
(`set_pages_array_wc()`, `set_memory_wc()`).  NetBSD's x86 pmap can
set attributes per mapping (`PMAP_WRITE_COMBINE` in `pmap_enter`), and
aiBSD adds **per-page cache modes** (`pmap_cacheattr.c`):

- The mode is recorded with the page (two bits of `pp_attrs`), and
  every later `pmap_enter` of the page uses it.
- The amd64 direct map is built from 2 MiB write-back pages.  Changing
  one 4 KiB page **splits** its 2 MiB page into a page table with the
  same translations, changes that one entry, shoots down every CPU's
  TLB, and flushes the page from the caches (`clflush`; skipped on
  CPUs that self-snoop).
- Old AMD CPUs (Family 10h, erratum 383) can raise a spurious machine
  check if a TLB briefly holds both the 2 MiB and a 4 KiB translation
  of one address; there the split is done while all CPUs are parked.
- How the split, the TLB shootdowns and the cache flush work, and a
  bug the stress tests found in them, are in
  [Page tables, TLBs and memory types](Page-tables-TLBs-and-memory-types#worked-example-per-page-cache-attributes-m0).
- Only **RAM** is in the direct map: device and firmware memory are
  reached through `bus_space(9)` mappings with the right attributes.

amdgpu and radeon only request write-combined *system* memory when the
kernel says PAT works (`CONFIG_X86_PAT`, which aiBSD keeps on); without
it they use cached memory that the GPU snoops, Linux's own fallback.  On ARM, DRM never asks
(`drm_arch_can_wc_memory()`): many ARM platforms ignore PCIe
"no snoop", so uncached GPU access would lose coherency.

Display drivers on ARM SoCs (vc4) do ask, for scanout and fbdev
memory, through `dma_alloc_attrs(..., DMA_ATTR_WRITE_COMBINE)`.  On x86
the compat layer changes the pages' cache attribute first
(`set_pages_cache`), which only x86's pmap can do; on arm the attribute
comes with the mapping instead: `bus_dmamem_map()` with
`BUS_DMA_PREFETCHABLE` maps the pages write-combining, and nothing is
changed beforehand (`linux_dma.c`).  The x86 path cannot work there:
the attribute change fails, and with it every write-combining
allocation (vc4's fbdev emulation would get no framebuffer).

## Memory pressure

Linux subsystems register **shrinkers** that the memory manager calls
when memory runs short; TTM's page pools and GEM caches give memory
back that way.  UVM's page daemon only drained the
[buffer cache](Block-I-O-and-caches#metadata-lives-in-the-buffer-cache) and
`pool(9)` caches, so aiBSD added **reclaim hooks** to UVM
(`uvm/uvm_reclaim.h`): a subsystem registers a count ("pages I could
free") and a reclaim callback ("free up to n"); when the page daemon
needs memory, its pool-drain thread asks each hook for a share of the
deficit in proportion to its count.  Hooks may sleep but must not wait
for memory; removing one waits for running hooks.

The compat layer maps each Linux shrinker onto a hook (`count_objects`
→ count, `scan_objects` in batches → reclaim; `linux_shrinker.c`), with
`list_lru` — the LRU lists shrinkers walk — implemented as one list per
lru.  `t_reclaim` checks the whole path in a real kernel: a test module
hoards memory until the page daemon runs, and passes when the page
daemon called its hook and free memory recovered.

## DMA

### What DMA involves

A device that reads or writes memory itself -- a GPU fetching
commands, a disk controller storing a block -- does *direct memory
access*.  Four things stand between a buffer in the kernel and the
device, and every DMA API exists to deal with them:

**1. Addresses.**  The device does not use the CPU's virtual addresses
(it has no access to the CPU's page tables), and not necessarily
physical addresses either: it uses **bus addresses**, the addresses
its transactions carry on the bus.  On a plain x86 PC without an
IOMMU, a bus address *is* the physical address; on other machines the
bus may see memory at an offset, through a window, or through an
IOMMU.  The driver must therefore ask for the bus address of each
piece of memory it hands to the device, and never compute it.

**2. Address limits.**  A device may only be able to generate some
addresses: 32 bits for old PCI devices, 40 or 44 for many GPUs, a few
more bits for others.  Its **DMA mask** says which.  Memory beyond the
mask must either be avoided (allocate below the limit) or **bounced**:
the DMA layer copies the data through a buffer the device can reach,
before a transfer to the device and after one from it.  Bouncing is
correct but slow; drivers that care allocate reachable memory to
begin with.

**3. IOMMUs.**  An IOMMU (Intel VT-d, AMD-Vi, the SMMU on ARM) is to
devices what the MMU is to processes: it translates the bus addresses
a device uses through page tables the kernel controls.  It makes any
page reachable at any address the device likes (no bouncing), lets a
scattered buffer look contiguous to the device, and confines a device
to the memory it was given -- which is a security boundary, against
malicious or broken devices and in virtual machines.  With an IOMMU,
"mapping memory for DMA" really creates a mapping, and unmapping
removes it.

**4. Caches.**  The CPU's caches may hold newer data than memory (the
CPU wrote, and the line is not yet written back) or older data (the
device wrote memory behind the cache's back).  On x86 the caches
**snoop** device traffic, so DMA is *cache-coherent*: devices see what
the CPU wrote, and the CPU sees what devices wrote.  Many ARM and
other systems are not coherent for some devices: before a device
reads, the CPU must write its cached data back (*clean*); after a
device writes, the CPU must discard its stale cached copies
(*invalidate*).  The DMA API's **sync** operations are where this
happens, which is why they are required even on hardware that does
not need them -- they are also where bounce buffers are copied.
GPUs add a twist: they often read memory *without* snooping, for
speed, which is why their buffers are mapped write-combining or
uncached on the CPU side (see
[memory types](Page-tables-TLBs-and-memory-types#memory-types)).

**Scatter-gather.**  A large buffer is rarely contiguous in physical
memory.  Devices that can take a list of (address, length) segments
-- nearly all modern ones -- are given a **scatter-gather list**; the
DMA layer may merge adjacent segments, and with an IOMMU may present
the whole buffer as one.

**Two kinds of DMA memory.**  *Coherent* (or *consistent*) memory is
allocated for sharing with the device for a long time -- rings,
descriptors -- and mapped so that CPU and device see each other's
writes without syncs (uncached where the hardware is not coherent).
*Streaming* mappings take existing memory for one transfer, with syncs
around it.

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

**Where `bus_dmamem_alloc` gets its pages.**  It asks
`uvm_pglistalloc` for them, with the tag's address range, alignment
and boundary, and waiting exactly when `BUS_DMA_NOWAIT` is not given
(`x86/x86/bus_dma.c`).  A request that may wait therefore takes the
whole contiguous path: free runs, then runs made by relocating movable
pages, and, when memory is short, the wait path that sets free pages
aside so that each wait brings it nearer
([Contiguous physical memory](Contiguous-physical-memory#waiting-for-memory-pages-set-aside)).
A request with `BUS_DMA_NOWAIT` gets free runs only.  A driver that
can allocate its buffers where it may sleep gets far more out of a
fragmented machine than one that allocates them where it may not.

### A device's DMA addresses are those of its bus

The address a device is given for memory is the address that memory
has on the bus where the hardware doing the reading sits.  In a device
tree, `dma-ranges` on a bus node say how that bus addresses memory, and
fdt gives each device a DMA tag built from the `dma-ranges` of the
buses above the node it attached at.  A driver that attaches at one
node but programs *another* device's hardware with memory addresses
must use that device's tag: `fdtbus_node_dma_tag(phandle)`
(`sys/dev/fdt/fdtbus.c`).  On the BCM2711 the display node ("gpu", at
the root, no ranges) stands for the whole display, but frame buffer
addresses go into the scaler's (HVS) display lists, and the scaler is
on the SoC bus, whose `dma-ranges` map memory at 0xc0000000 (the
VideoCore's uncached alias of the first gigabyte).  So vc4drm takes the
scaler's tag (found by its compatible string) for the whole display, as
Linux does ([Console and display](Console-and-display#frame-buffer-addresses-for-the-scaler-bcm2711)).

A node has **one** DMA tag: the first call for a node makes it and
every later call returns the same one (fdt keeps them by node).  A
tag cannot be given back -- the ports build them by hand, with no
destroy function -- so making a new one per call would leak a tag at
every attach of a driver that asks for another node's tag.  The ranges
read from `dma-ranges` on the way are freed once the tag holds its
copy, and a `dma-ranges` shorter than one entry reads as no ranges.

### Segments are part public, part private

`bus_dma_segment_t` has `ds_addr` and `ds_len` for everyone and, behind
them, fields private to the port.  Who writes those private fields
differs by port.  On arm, aarch64 and riscv nothing ever sets
`_ds_flags` in a segment a caller holds: `bus_dmamem_alloc()` fills in
the address, the physical address and the length only (m68k's
allocator, by contrast, does set its flag field).  So the raw loader
cannot learn anything from the caller's segment, and it does not try:
`_bus_dmamap_load_raw()` passes "not coherent", and
`_bus_dmamap_load_paddr()` marks a segment coherent only when it lies
in a coherent range of the **tag**.  That is all there is to know about
memory that has no mapping.

**Whether a raw-loaded segment is synced therefore depends on the tag
alone, never on the caller's storage.**  A segment taken for coherent
is skipped by every `bus_dmamap_sync()`; if that decision came from a
field the caller never set, a random part of a buffer would go
unsynced on a non-coherent device, and only where the storage happened
to hold the flag.  Storage matters for this class of bug: segments
inside a softc are zero because the softc is; arrays on the stack or
from `kmem_alloc()` hold whatever was there before.

**Rule: a segment not produced by `bus_dmamem_alloc()` is still zeroed
in full before its address and length are filled in**, since other
ports have other private fields.  The sites that build segments by
hand are `dma_map_sg` and `dma_map_page` in the Linux layer
(`linux_dma.c`), `bus_dmamap_load_pages` (`bus_dma_hacks.h`, for TTM
and sg tables) and the virtio glue (`linux_virtio_netbsd.c`); all of
them zero the segments first.

**A raw-loaded map has no buffer address.**  `bus_dmamap_load_raw()`
records segments only (`_dm_origbuf` is NULL), and they need not be
contiguous.  On arm and aarch64 such a map is synced segment by
segment through the direct map, from each segment's physical address
(`arm32/bus_dma.c`).  A coherent segment is never synced and needs no
address, so the direct-map check applies only to non-coherent ones.  A
non-coherent raw segment that is not direct-mapped -- on 32-bit
kernels without `__HAVE_MM_MD_DIRECT_MAPPED_PHYS`, or memory above the
direct map -- panics with a message rather than be synced at a wrong
address; it needs a temporary mapping
([Backlog](Backlog#netbsd-core-changes)).  Loading a map raw also
clears a bounce state left by an earlier load of the same map (a raw
load never bounces).

### What each sync does to the cache

On Arm (`arch/arm/arm32/bus_dma.c`, used by aarch64 too),
`bus_dmamap_sync()` on memory that is not coherent does this:

| Operation | Cache | Why |
|---|---|---|
| `PREWRITE` | write back | the device must read what the CPU wrote |
| `PREREAD` | invalidate; write back and invalidate the partial lines at both ends | a dirty line written out later would destroy what the device stored; a partial line holds a neighbour's data |
| both | write back and invalidate | |
| `POSTREAD` | invalidate again | the CPU may have loaded lines by speculation while the device wrote; they are clean, so dropping them loses nothing |
| `POSTWRITE` | nothing | |

For coherent memory only barriers remain.  If the map bounces,
`PREWRITE` copies into the bounce buffer before its cache operation,
and `POSTREAD` copies out after it.  A buffer that a device writes
therefore starts and ends on a cache line: the write-back at the ends
protects a neighbour's data only while nobody writes to the neighbour
during the transfer, and `POSTREAD` drops the whole line.

### Why a skipped sync loses data on a non-coherent device

A new page is zero-filled through the cached direct map, so its zeros
sit in the CPU's cache, not yet in RAM.  The `PREREAD|PREWRITE` sync
done when the page is mapped for the device is what writes them to RAM
and drops those cache lines.  If that sync is skipped:

1. the program writes the page through an uncached (write-combining)
   mapping, straight to RAM;
2. the device reads RAM and sees the new contents, for now;
3. whenever the cache gets round to evicting the stale zero lines, it
   writes them back -- over the new data.

The damage is random in place and delayed in time, and lands in
whatever the device reads next from those lines.
`tests/models/dma/FreshPage.tla` models it
([Models of kernel protocols](Models-of-kernel-protocols)).

### Uncached mappings of RAM (aiBSD)

A page of RAM mapped non-cacheable, write-combining or as device
memory (`PMAP_NOCACHE`, `PMAP_WRITE_COMBINE`, `PMAP_DEV`) is reached
around the caches, while the direct map, or any cacheable mapping,
still reaches it through them.  Dirty lines from before the uncached
mapping could be written back over data stored through it, and lines
left after it could hide that data from cached reads.  The rule, the
same on aarch64, arm32 with ARMv6/v7 MMUs (`ARM_MMU_EXTENDED`) and
riscv:

- the page is cleaned and invalidated to the point of coherency
  before its uncached entry is stored, so no dirty line of the
  zero-fill is left to be written back later;
- it is cleaned again once a removed uncached entry has no TLB entry
  left, so that cached reads after it, the page daemon's among them,
  find no stale lines loaded meanwhile;
- a remap goes break, invalidate, clean, make: the old entry is
  cleared, its TLB entries invalidated, the page cleaned, the new
  entry stored;
- a page that stays uncached across a change of entry needs nothing.

Where it is done:

- **aarch64**: `_pmap_enter` before it stores the entry, and
  `_pmap_remove`, `pmap_page_remove` and `pmap_remove_all` after the
  TLB entries are gone (`uncached_syncs` among the pmap's event
  counters).  The `PMAP_MI` configuration, which uses the shared
  `uvm/pmap` pmap below, provides that pmap's hooks, cleaning through
  the direct map (counted as "uncached RAM cleaned"), so both aarch64
  pmaps clean.
- **The shared `uvm/pmap` pmap** (riscv, and the ports built on it):
  two machine-dependent hooks, `pmap_md_pte_uncached_ram_p(pte)` (does
  this entry map RAM other than write-back?) and
  `pmap_md_sync_uncached_ram(pa)` (clean and invalidate the page),
  no-ops by default, called from `pmap_enter`, `pmap_kenter_pa` and the
  removal paths.  `pmap_enter` breaks the entry and invalidates the TLB
  whenever the same page changes cacheability, in either direction.
- **arm32 with ARMv6/v7 MMUs**: `l2pte_uncached_ram_p` and
  `pmap_sync_uncached_ram` clean through the direct map, or, where the
  page is not direct-mapped, through the per-CPU `cdst` window, the
  outer cache included; `pmap_enter`, `pmap_remove`,
  `pmap_page_remove`, `pmap_kenter_pa` and `pmap_kremove` call them
  around uncached entries.  `pmap_enter` honours the machine-independent
  cache modes (`PMAP_NOCACHE`, `PMAP_NOCACHE_OVR`,
  `PMAP_WRITE_COMBINE`) for managed pages.  These modes are an
  enumeration, not a set of bits: they are decoded with a `switch` on
  `flags & PMAP_CACHE_MASK`, never by testing single bits.
- **riscv**: the cache operations come from the hart's ISA extensions,
  read from the device tree (`riscv,isa-extensions`, else the older
  `riscv,isa` string), which every hart must carry.  Zicbom provides
  `cpu_dcache_wb_range`, `cpu_dcache_inv_range` and
  `cpu_dcache_wbinv_range` with the `cbo` instructions and the device
  tree's block size, and with them `bus_dma` does real cache
  maintenance.  Svpbmt maps `PMAP_NOCACHE` and `PMAP_WRITE_COMBINE`
  requests non-cacheable (NC) and `PMAP_DEV` as I/O, but RAM is mapped
  non-cacheable only when cache-block operations exist to clean it;
  without them it stays cacheable.  The boot line of `cpu0` reports the
  memory types and cache operations in use.

With that, a program may write a buffer through its uncached mapping
before the buffer is mapped for a device, or when it never is (vgem's
buffers).  The precondition: **while a page is mapped uncached, no
cacheable alias of it may be written** -- neither the direct map nor
any other write-back mapping of the page.  A write through one makes
a dirty line that nothing cleans before it is written back.  Nothing
checks this yet ([Backlog](Backlog#netbsd-core-changes), core change
99).  `tests/modules/t_uncached` checks both directions on real caches
([Testing](Testing#ram-through-uncached-mappings)).  On an aarch64
board it shows both aarch64 pmaps' cleans to matter: a kernel without
them fails every case, with them all pass.  The `PMAP_MI` run is also
the shared `uvm/pmap` call sites, which riscv uses, working on real
caches.  The arm32 clean is shown the same way, with an ARMv7 kernel
on a Cortex-A72 board in AArch32 mode: with the clean every case
passes and the "uncached RAM pages cleaned" counter rises; with
`l2pte_uncached_ram_p()` forced to false every case fails in both
directions -- the uncached mapping reads stale RAM instead of what was
stored through the cacheable view before it was entered, and the
cacheable view reads stale lines instead of what was stored through
the uncached mapping after it was removed.  Not yet shown on
hardware: arm32 platforms with an outer cache controller, ARMv5 and
older, and riscv's cache instructions and Svpbmt
([Backlog](Backlog#netbsd-core-changes), core change 105).

Older arm32 MMUs do not clean, and their `pmap_enter` ignores the
cache modes, so a managed page is never mapped uncached on request
there.  Where a pmap does not clean, **the program writes only after
the buffer was mapped for the device** -- the order of a driver that
takes a buffer's table once at creation and keeps it for the buffer's
lifetime; a driver that maps for the device lazily, after the program
has written, would have the sync write the cached zeros over the
program's data.

**How to tell.**  A device that reads wrong memory only for freshly
created buffers, at random, while long-lived buffers work, points at
the cache state of new pages, not at the device.  Read the same bytes,
at the moment the device is started, through an uncached kernel
mapping (what RAM holds) and through the direct map (what the CPU sees,
its cache included).  If the uncached view is wrong, the data is not
in RAM.  If it is right but the direct map shows something else, the
data is hidden by the cache: stale lines that will be written back
over it.

**Linux: the DMA API.**  Everything takes the `struct device`:
`dma_set_mask_and_coherent(dev, DMA_BIT_MASK(n))` once;
`dma_alloc_coherent(dev, size, &dma_addr, gfp)` for shared memory;
`dma_map_page()`/`dma_map_sg(dev, sgl, n, dir)` for streaming mappings
of existing memory, with `dma_sync_*` and `dma_unmap_*`; scatter-gather
tables (`struct sg_table`, chains of `struct scatterlist` with page,
offset, length and DMA address) describe discontiguous buffers.

**The compat layer: Linux's API on bus_dma** (`linux_dma.c`,
`<linux/dma-mapping.h>`, `<linux/scatterlist.h>`).

- **Where the tag lives.**  The PCI bridge gives each Linux
  `struct device` a `struct linux_dma` (`dev->dma_nb`) holding the
  attach args' 32-bit tag and, if the bus can, the 64-bit one.
  `dma_set_mask()` picks between them; a mask in between (40 bits,
  say) gets a tag narrowed with `bus_dmatag_subregion()`, and a mask
  too small for the 32-bit tag is refused with `-EIO`, as on Linux.
- **Streaming mappings.**  On x86 without an IOMMU a DMA address *is*
  the physical address.  So `dma_map_page()` of memory inside the mask
  just returns the physical address and keeps nothing to undo.  Memory
  outside the mask, or other architectures, get a real bus_dma map,
  remembered in a red-black tree keyed by DMA address because
  `dma_unmap_page()` hands back only the address.  When neither works,
  the call returns `DMA_MAPPING_ERROR` — never an address the device
  cannot reach.
- **Scatter-gather.**  The scatterlist is Linux's own layout (ported
  from FreeBSD's LinuxKPI): entries with `page_link` (a page pointer
  whose low bits mark *chain* and *end*), chained tables, the iterators
  `for_each_sgtable_sg`/`_page`/`_dma_sg`.  `dma_map_sgtable()` builds
  one bus_dma segment list from the whole table and does one
  `bus_dmamap_load_raw()`, which also merges adjacent segments; the
  resulting DMA segments are written back into the table, so `nents`
  (DMA view) can be smaller than `orig_nents` (CPU view): mapping may
  merge neighbouring entries.  Walks over DMA addresses use `nents` and
  each entry's DMA length (`for_each_sgtable_dma_sg`,
  `for_each_sg_dma_page`); walks over pages use `orig_nents` and the
  entry's length.  A mapped entry's pages are counted by its DMA
  address and length (`sg_dma_page_count`), a list entry's by its CPU
  offset and length (`sg_page_count`); both iterator families (the
  `for_each_sg*_page` macros and `__sg_page_iter_next` /
  `__sg_page_iter_dma_next`) use the matching count, and stop when the
  entry count they were given is used up, not only at the end of the
  list: a DMA page walk that ran on to the end of a merged table would
  visit entries that are not part of the mapping (and write a GPU page
  table entry for address 0).  `tests/dev/drm/t_linux_misc`'s
  `misc_sg_iter` walks a five-entry list mapped as two DMA entries with
  both families, in full, from a page offset and over a leading part
  only.  An entry
  made from a kernel buffer (`sg_set_buf`) that is not physically
  contiguous is refused ([above](#allocating-memory)).
- **Coherent memory.**  `dma_alloc_coherent()` is `bus_dmamem_alloc` +
  `bus_dmamem_map` + a loaded map.  `dma_alloc_wc()` first sets the
  pages write-combining through the pmap cache attributes (see
  [Caching attributes](#caching-attributes)), *then* maps them, so no
  write-back alias ever exists; freeing sets them back to write-back.
- **Limit.**  x86's `bus_dmamap_load_raw()` cannot bounce yet; a
  scatter-gather mapping beyond a small mask fails cleanly.  Planned
  core change 8 (plan page).

- **Contiguous buffers for display controllers.**  Display engines on
  ARM boards often have no IOMMU, so a scan-out buffer must be one
  physically contiguous range.  DRM's DMA GEM helper
  (`drm_gem_dma_helper.c`, Linux's `drm_dma_helper.ko`) makes each
  buffer object one `dma_alloc_wc()` allocation and needs two more
  calls from the DMA API: `dma_get_sgtable()` (the allocation as a
  scatter list, to export it as a dma-buf: one entry, since it is one
  segment) and `dma_mmap_wc()` (map it into a process).  The compat
  layer finds the allocation by its DMA address in the same red-black
  tree the coherent allocator records it in, and maps it with
  `remap_pfn_range`, write-combining for `_wc`: the same cache mode
  as the kernel's mapping, so no alias with a different mode exists.
  The physical address comes from the bus_dma segment, not from the
  DMA address: they differ on machines whose devices see memory at an
  offset.

**Pitfall: `PAGE_MASK` means opposite things.**  Linux's is
`~(PAGE_SIZE - 1)` (the page-number bits), NetBSD's is
`PAGE_SIZE - 1` (the offset bits), and `<linux/mm.h>` defines Linux's.
UVM's `round_page()` and `trunc_page()` are macros written with
`PAGE_MASK`, so after the redefinition they would compute nonsense
(`round_page(12289)` gives 1); `<linux/mm.h>` therefore redefines them
without it.  The general rule for compat headers: redefining a name
also changes every host macro that uses it.  It also changes NetBSD code that
gains an include: a compat source written with NetBSD's `PAGE_MASK`
silently flips meaning when a new `#include` brings in `<linux/mm.h>`
(`sysfs_emit()`'s alignment test once rejected every buffer that way).
Compat sources therefore spell out `PAGE_SIZE - 1` (or Linux's
`offset_in_page()`) instead of using `PAGE_MASK`.

## Further reading

kmem(9), pool_cache(9), uvm(9), uvm_km(9), uvm_map(9), bus_dma(9);
Charles D. Cranor, *The Design and Implementation of the UVM Virtual
Memory System*; Jason R. Thorpe, *A Machine-Independent DMA Framework
for NetBSD* (`share/doc/papers/bus_dma`);
`sys/external/bsd/common/include/linux/slab.h`,
`sys/external/bsd/drm2/linux/linux_dma.c`,
FreeBSD's `sys/compat/linuxkpi/common/include/linux/scatterlist.h` and
`src/linux_pci.c` (its DMA code),
`sys/external/bsd/drm2/include/linux/mm_types.h`; for mapping:
`uvm/uvm_fault.c` (the `pgo_fault` call), `uvm/pmap/pmap_pvt.c`,
FreeBSD's `sys/compat/linuxkpi/common/src/linux_compat.c` (its
device pager) and `linux_page.c`; in Linux 7.3,
`drivers/gpu/drm/drm_gem.c` (`drm_gem_mmap`) and
`drivers/gpu/drm/ttm/ttm_bo_vm.c` (MIT/GPL dual).

## Planned changes

- [Plan files mmap memory and attach](Plan-files-mmap-memory-and-attach) — files, mmap, memory and driver attach for the DRM port.
