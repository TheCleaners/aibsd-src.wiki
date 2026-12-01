# Page tables, TLBs and memory types

How a virtual address becomes a physical one on x86-64, what the
processor caches along the way, how NetBSD's pmap manages it, and how
the *memory type* of a page — cached, write-combining, uncached — is
decided.  GPU drivers depend on all of it: they map the same buffer
into the kernel, into processes and into the device, often with
caching modes other than the default, and they move buffers around
while they are mapped.

The running example is aiBSD's per-page cache attributes
(`sys/arch/x86/x86/pmap_cacheattr.c`), which the last section walks
through, including a bug that taught a lesson about the TLB.

Prerequisites: [Memory and DMA](Memory-and-DMA) (pages, UVM objects,
mapping memory into a process).

## Virtual memory in one page

Every memory access by the CPU uses a **virtual address**.  The
**memory management unit** (MMU) translates it to a **physical
address** using **page tables** that the kernel maintains, at a
granularity of **pages** (4 KiB on x86).  Each process has its own
page tables, so the same virtual address means different memory in
different processes; the kernel's half of the address space is the
same in all of them.

Translation is also where protection lives: each page's entry says
whether it may be written, executed, or touched from user mode, and a
violating access raises a **page fault** (as does an access to a page
with no entry, which is how UVM brings pages in on demand).

## x86-64 page tables

A 48-bit virtual address is split into four 9-bit indices and a 12-bit
offset:

```
 47     39 38     30 29     21 20     12 11          0
+---------+---------+---------+---------+-------------+
|  L4 idx |  L3 idx |  L2 idx |  L1 idx |   offset    |
+---------+---------+---------+---------+-------------+
```

`%cr3` holds the physical address of the top table (L4, 512 entries).
Each entry points to the next level's table; the L1 entry — the
**page table entry** (PTE) — points to the 4 KiB physical page.  The
names differ by author: Intel says PML4/PDPT/PD/PT, Linux
pgd/pud/pmd/pte, NetBSD L4/L3/L2/L1 (`L1_SHIFT` = 12 ... `L4_SHIFT` =
39 in `amd64/include/pte.h`).  Bits 63–48 must copy bit 47
("canonical" addresses): the lower half is user space, the upper half
the kernel.

Every entry has the same layout of flag bits (`amd64/include/pte.h`):

| Bit | NetBSD | Meaning |
|---|---|---|
| 0 | `PTE_P` | present; if clear, any access faults |
| 1 | `PTE_W` | writable |
| 2 | `PTE_U` | user mode may access |
| 3, 4 | `PTE_PWT`, `PTE_PCD` | memory type selection (see below) |
| 5 | `PTE_A` | accessed — set by the CPU |
| 6 | `PTE_D` | dirty — set by the CPU on write (last level only) |
| 7 | `PTE_PS` / `PTE_PAT` | in an L2/L3 entry: this is a large page; in an L1 entry: memory type |
| 8 | `PTE_G` | global: kept in the TLB across address-space switches |
| 12 | `PTE_LGPAT` | memory type, in large-page entries (bit 7 is taken) |
| 63 | `PTE_NX` | no execute |

**Large pages.**  An L2 entry with `PTE_PS` maps a whole 2 MiB page
directly (bits 20–0 of the address are the offset), and an L3 entry
with `PTE_PS` a 1 GiB page.  Large pages save page-table memory and,
more importantly, TLB entries.

Two details matter later:

- **The CPU writes to page tables too**: it sets `A` and `D` as it
  goes.  Software that rewrites an entry while it is live must use an
  atomic compare-and-swap, or it may lose a `D` bit the hardware just
  set (`pmap_pte_cas` in NetBSD).
- **Bit 7 means two things.**  It is "large page" at L2/L3 and "PAT"
  at L1.  Keep that in mind for the recursive mapping below.

## The TLB, and why it makes everything harder

Walking four tables for every access would be slow, so the CPU caches
translations in the **translation lookaside buffer** (TLB), and caches
upper-level entries in **paging-structure caches**.  These caches are
*not* kept coherent with memory: when the kernel changes a page-table
entry, CPUs may go on using the old translation until it is
explicitly invalidated.

- `invlpg addr` invalidates the translation of one address on the
  executing CPU (including a global one, and a large page containing
  it).
- Reloading `%cr3` invalidates all non-global entries; toggling
  `CR4.PGE` (NetBSD's `tlbflushg`) invalidates all of them.
- Other CPUs are not affected: their TLBs must be invalidated by
  sending them an inter-processor interrupt and having them run the
  invalidation — a **TLB shootdown**.

In NetBSD, `pmap_tlb_shootdown(pmap, va, pte, why)` queues an
invalidation of `va` for every CPU that may hold it (`x86/x86/x86_tlb.c`;
up to 16 addresses per batch, beyond that everything is flushed), and
`pmap_update(pmap)` sends the interrupts and waits until all CPUs are
done.  The `pte` argument tells it whether the entry was global (then
all CPUs, not only those running the pmap) and whether it was a large
page.  The rule of thumb: **after changing or removing a live entry,
shoot down every address whose translation went through it** — the
last part is the one that bites (see the case study).

CPUs may also fill TLBs **speculatively**: a translation can be cached
for an address the program never actually reached.  Never assume an
entry is not cached because "nothing used that address".

## Memory types

Besides *where* an address goes, the CPU must know *how* to cache it:

| Type | Reads | Writes | Used for |
|---|---|---|---|
| WB (write-back) | cached | cached, written back later | ordinary RAM |
| WT (write-through) | cached | go to memory immediately | rare |
| WC (write-combining) | uncached | buffered, sent in bursts | frame buffers, GPU buffers the CPU fills |
| UC (uncached) | uncached | uncached, strictly ordered | device registers |
| UC- (uncached-minus) | like UC, but an MTRR saying WC wins | | |

Two mechanisms decide the type:

- **MTRRs** (memory type range registers), set up by firmware, give
  types to *physical* ranges: RAM write-back, the PCI window uncached,
  and so on.
- **PAT** (page attribute table) gives types *per mapping*: three bits
  of the page-table entry (PWT, PCD, PAT) index an 8-slot table in the
  `IA32_PAT` register.  NetBSD programs slots 0–3 as WB, WC, UC-, UC
  (`pat_init` in `x86/x86/pmap.c`) and never uses the PAT bit, so
  PWT/PCD alone select the type (`PGC_WB` = 0, `PGC_WC` = PWT,
  `PGC_UCMINUS` = PCD, `PGC_UC` = PWT|PCD in `x86/include/pte.h`).
  `pmap_enter` and `pmap_kenter_pa` take `PMAP_WRITE_COMBINE`,
  `PMAP_NOCACHE`, `PMAP_NOCACHE_OVR`, `PMAP_WRITE_BACK` in their flags
  (`pmap_pat_flags`).

The effective type combines both (e.g. MTRR UC with PAT WB gives UC;
PAT WC wins over the MTRR).  Details: Intel SDM volume 3, chapter 11.

**The aliasing rule.**  Intel and AMD leave the result *undefined*
when one physical page is mapped with different memory types at the
same time — for example write-back in one mapping and write-combining
in another.  Data can go stale (a cached line written back over newer
uncached data), and some CPUs raise machine checks.  Hence Linux's
practice: before mapping a page WC or UC anywhere, change *every*
mapping of it — including the kernel's own — to that type, and flush
it from the caches.

## NetBSD's pmap

The **pmap** is the machine-dependent layer under UVM that owns the
page tables (pmap(9)).  Its interface is machine-independent:

- `pmap_enter(pmap, va, pa, prot, flags)` — map one page; for
  **managed** pages (RAM that UVM manages, i.e. with a `struct
  vm_page`) it also records the mapping in the page's **pv list**, so
  that `pmap_page_protect(pg, VM_PROT_NONE)` can later find and
  remove every mapping of it.
- `pmap_remove(pmap, sva, eva)`, `pmap_protect(...)`.
- `pmap_kenter_pa(va, pa, prot, flags)` / `pmap_kremove(va, len)` —
  kernel mappings without pv tracking: fast, for wired kernel memory.
- `pmap_update(pmap)` — complete deferred work, in particular the TLB
  shootdowns queued so far.  Changes are not guaranteed visible
  everywhere before it.

The x86 implementation (`x86/x86/pmap.c`, ~6000 lines) adds two
structures every reader of it needs to know.

### The recursive mapping

How does the kernel read and write page tables, which are just
physical pages?  One L4 slot (`L4_SLOT_PTE`, randomized at boot) points
**back to the L4 table itself**.  Walk an address through that slot and
every level shifts by one: the "pages" you reach are the page tables.
The result is a 512 GiB window where the PTE of any address `va` sits
at

```c
PTE_BASE + pl1_i(va)		/* the L1 entry of va */
L2_BASE  + pl2_i(va)		/* the L2 entry of va */
```

(`amd64/include/pmap_private.h`; `kvtopte(va)` wraps this for kernel
addresses).  It is elegant and cheap, and it has one trap: the window
is made of *translations*, cached in the TLB like any other.  If the
L2 entry of `va` is a 2 MiB page, then the address `PTE_BASE +
pl1_i(va)` translates — through that entry, with `PS` now read as the
PAT bit — to the **first data page of the 2 MiB region**, not to a
page table.

### The direct map

amd64 also maps **all RAM** contiguously in kernel space: `PMAP_DIRECT_MAP(pa)`
is `pmap_direct_base + pa` (`x86/include/pmap.h`).  Pool allocators,
page zeroing and copying, and much else use it to reach any physical
page without creating a mapping.  It is built at boot
(`pmap_init_directmap`) from 2 MiB pages, write-back, global, at a
randomized location of up to 32 L4 slots (16 TiB).  Not on i386, Xen
PV, or KASAN/KMSAN kernels (`__HAVE_DIRECT_MAP` in
`amd64/include/types.h`, visible only with kernel options — not in
modules).

The direct map is, by construction, a **write-back alias of every page
of RAM**.  That is harmless for ordinary memory, and exactly what the
aliasing rule forbids for a page a driver maps write-combining.  Two
consequences in aiBSD:

- Since M0 the direct map covers **only RAM** (the memory clusters
  from the firmware memory map).  It used to cover everything up to
  the end of RAM — with more than 4 GiB of RAM, that included the PCI
  window and firmware areas, a write-back alias of device registers.
  `mm_md_direct_mapped_phys()` (used by `/dev/mem`, EFI and physmap)
  now answers yes only for RAM; everything else is mapped through
  `bus_space(9)` with the right type.
- A page can be given a **cache mode** that the direct map follows.

## Linux, for comparison

Linux has the same pieces under other names: the **linear mapping**
(its direct map, also large pages); `set_memory_wc()` /
`set_memory_uc()` / `set_memory_wb()` on kernel addresses and
`set_pages_array_wc()` etc. on pages, which split large pages of the
linear map as needed, change the entries, flush TLBs and caches; and
**memtype tracking**, a registry of which physical ranges have which
type, so that a conflicting request fails instead of creating an
alias.  GPU code calls these from TTM (`ttm_pool_apply_caching`,
x86 only) and AGP.  On ARM, DRM avoids the problem: it never asks for
write-combined system memory (`drm_arch_can_wc_memory()`).

FreeBSD's amd64 pmap has the equivalent `pmap_change_attr()` and
records a memory attribute per page (`md.pat_mode`) that `pmap_enter`
applies — the design aiBSD followed.

## Worked example: per-page cache attributes (M0)

The interface (`x86/include/pmap.h`):

```c
int	pmap_page_set_cacheattr(struct vm_page **pgs, size_t n, u_int mode);
u_int	pmap_page_cacheattr(struct vm_page *pg);
int	pmap_kva_set_cacheattr(vaddr_t va, vsize_t len, u_int mode);
```

and, on top, Linux's `set_pages_*` / `set_memory_*` in the compat layer
(`drm2/linux/linux_set_memory.c`).

**Where the mode lives.**  Each managed page has a `struct pmap_page`
with a byte of attributes (`pp_attrs`: dirty, accessed, writable).
Two spare bits hold the mode (`PP_ATTRS_CACHE_*` in
`x86/include/pmap_pv.h`).  No structure grows — there is one per page
of RAM, so a byte more would cost megabytes.

**Every later mapping obeys it.**  In `pmap_enter_ma`, a managed page
with a recorded mode gets that mode's PWT/PCD bits whatever the caller
asked.  `pmap_kenter_pa` has no `vm_page` lookup (it is the fast
path), so its callers pass the mode (`pmap_page_cacheattr`).

**Changing a page's mode**, step by step, for a page `pa` going to
write-combining:

1. *Refuse conflicts.*  A page already WC cannot go UC without going
   back to WB (Linux's rule); a page with managed mappings cannot
   change at all, since they would keep the old type.
2. *Split the 2 MiB page* of the direct map that holds `pa`, if it is
   still large: allocate a page, fill it with 512 entries that map the
   same 512 pages with the same bits (minus `PS`), and store the new
   L2 entry.  Translations are unchanged, which the architecture
   permits without first unmapping.
3. *Invalidate* the old large-page translation on all CPUs — and the
   recursive mapping's alias of the new page table (see below).
4. *Change the one entry* (compare-and-swap, because of the
   hardware's `A`/`D` bits) to PWT, and queue a shootdown for it.
5. `pmap_update`: wait until all CPUs have invalidated.
6. *Flush the page from the caches* (`clflush`/`clflushopt` per line),
   so no write-back line of it remains.  This happens *after* the
   TLB shootdown, so no CPU can bring lines back through the old
   write-back mapping meanwhile.  CPUs with **self-snoop** keep their
   caches consistent across type changes and skip it; CPUs without
   `clflush` use `wbinvd` on all CPUs.
7. Record the mode in `pp_attrs`.

Going back to write-back is the same without the flush.  Split page
tables are never merged back: the cost is some TLB reach in the
direct map.

**Erratum 383.**  AMD Family 10h processors (2008–2012) can raise a
spurious machine check when a TLB briefly holds both a 2 MiB and a
4 KiB translation for the same address — exactly what step 2 can cause.
On those CPUs the new L2 entry is stored while every CPU is parked at
`splhigh` in a rendezvous (`xc_broadcast(XC_HIGHPRI)`, each CPU
counting in and spinning), and every CPU flushes its whole TLB before
any of them continues.

**Freeing.**  A page must be write-back again before UVM reuses it.
Owners (TTM) restore their pages; as a safety net, `uvm_pagefree`
calls the pmap hook `PMAP_PAGE_FREE`, which restores and counts
(`vmstat -e`, "pmap cacheattr restored at free").

**Where it does not apply.**  Xen PV (the hypervisor owns page tables
and PAT): only write-back is accepted.  i386 and KASAN/KMSAN kernels
have no direct map: modes are recorded and enforced, there is nothing
to split.

## Case study: the stale recursive translation

The first version passed every test once.  A loop running all of them
thousands of times panicked after a few minutes:

```
panic: kernel diagnostic assertion "opte & PTE_P" failed:
    file ".../pmap_cacheattr.c", line 232 va 0xffff875177c00000 not mapped
```

Step 4 had read the 4 KiB entry of a page it had just split — and
found it not present.  The address was the *first* page of a 2 MiB
region.  What happened:

- The code read the entry through the recursive mapping:
  `PTE_BASE + pl1_i(va)`.
- Before the split, the L2 entry was a large page.  Through the
  recursive window, the address `PTE_BASE + pl1_i(va)` therefore
  translated to the region's **first data page** (bit 7, `PS`, read as
  the PAT bit at the last level) — and that translation was global,
  because the large page was.
- Some CPU had that translation in its TLB — possibly only
  speculatively.  Step 3 shot down `va` (the direct-map address) but
  not `PTE_BASE + pl1_i(va)` (its page table's address in the
  recursive window).
- After the split, that CPU read "the page table" and got the data
  page: here zeros, so "not present".  Worse, the compare-and-swap in
  step 4 would have *written* into the data page whenever its contents
  happened to look like a valid entry — silent memory corruption.

The fix has two parts: the split now also shoots down the recursive
window's address of the new page table, and direct-map entries are
read and written through the **direct map of the page-table page**,
an alias that is always a plain 4 KiB mapping and never changes size.
FreeBSD's `pmap_demote_pde` invalidates the same address, for the same
reason.  Afterwards: 300 rounds of eight cases (19.7 million mode
changes, 1209 splits) without a failure.

Lessons:

- **A page-table change invalidates more than the address you were
  thinking of**: every address whose translation went *through* the
  changed entry, including the recursive window's.
- **Stress tests find what single runs cannot**, and assertions turn
  silent corruption into a crash with a line number.
- **Run kernel stress loops detached** and check `uptime` afterwards:
  a panic reboots the VM, and a loop driven over SSH simply hangs
  ([Testing](Testing)).

## Try it

On an amd64 aiBSD system (as root):

```sh
cd /usr/tests/modules && atf-run t_cacheattr | atf-report
vmstat -e | grep 'pmap cacheattr'      # changes, splits, rendezvous, frees
sysctl kern.cacheattr_test             # after loading cacheattr_tester
```

Read `pmap_init_directmap` (how the direct map is built, holes
included) and `cacheattr_demote` side by side; then FreeBSD's
`pmap_demote_pde_mpte` and `pmap_update_pde` for comparison.

## Further reading

- Intel® 64 and IA-32 Architectures Software Developer's Manual,
  volume 3A: chapter 4 (paging; 4.10 on TLBs and invalidation),
  chapter 11 (memory types, MTRRs, PAT).
- AMD64 Architecture Programmer's Manual, volume 2 (system
  programming); AMD Family 10h revision guide (erratum 383).
- pmap(9), uvm(9); `sys/arch/x86/x86/pmap.c`, `x86_tlb.c`,
  `pmap_cacheattr.c`; `sys/arch/amd64/include/pte.h`,
  `pmap_private.h`.
- FreeBSD `sys/amd64/amd64/pmap.c`: `pmap_change_props_locked`,
  `pmap_demote_pde_mpte`, `pmap_update_pde`.
- Charles D. Cranor, *The Design and Implementation of the UVM Virtual
  Memory System* (the pmap interface's place in UVM).
