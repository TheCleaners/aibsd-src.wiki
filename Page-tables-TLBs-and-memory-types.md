*Part B4, chapter 3 (The kernel: memory) · previous: [UVM internals](UVM-internals) · [contents](Home) · next: [Kernel memory allocation](Kernel-memory-allocation)*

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
through, together with what it shows about stale TLB entries.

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
`pmap_update(pmap)` sends the interrupts and waits until all CPUs have
*answered*: a target takes its copy of the request, answers, and
invalidates afterwards, still inside its handler
([what pmap_page_protect promises](#what-pmap_page_protect-promises)).  The `pte` argument tells it whether the entry was global (then
all CPUs, not only those running the pmap) and whether it was a large
page.  The rule of thumb: **after changing or removing a live entry,
shoot down every address whose translation went through it** — the
last part is the one that bites (see [the pitfall](#pitfall-stale-translations-of-page-tables)).

The machine-independent pmap in `sys/uvm/pmap/` (riscv, mips, Book E
powerpc and, with `pmap_mi`, aarch64) has the same duty.  Where a port defines
`PMAP_TLB_INVALIDATE_RANGE` (riscv), `pmap_kremove()` clears all the
kernel mappings of a range first and then flushes the range once with
`pmap_tlb_invalidate_range()`: the mappings must be gone from every
TLB when the call returns, not after each page.  On riscv
`tlb_invalidate_range()` (`sys/arch/riscv/riscv/riscv_tlb.c`) issues
`sfence.vma` per page locally, or flushes everything beyond 64 pages,
and asks the other harts with one SBI remote-fence call for the whole
range.  Pages that were mapped uncached are still done one by one,
because their caches are cleaned after their own flush.

CPUs may also fill TLBs **speculatively**: a translation can be cached
for an address the program never actually reached.  Never assume an
entry is not cached because "nothing used that address".

## Memory types

Besides *where* an address goes, the CPU must know *how* to cache it.
The memory type decides three things: whether reads may be served
from the cache, whether writes may wait in the cache or a buffer, and
therefore whether the CPU sees what a device (which does not look into
the CPU's caches unless it snoops) wrote, and when the device sees what
the CPU wrote.

| Type | Reads | Writes | A device's writes seen by CPU reads | Used for |
|---|---|---|---|---|
| WB (write-back) | cached | cached, written back later | only if the device's writes snoop the cache | ordinary RAM |
| WT (write-through) | cached | go to memory at once (and update the cache) | **no**: a line once read stays until evicted | rare |
| WC (write-combining) | uncached, may be speculative | buffered, sent in bursts, weakly ordered | yes, every read goes to memory | frame buffers, GPU buffers the CPU fills or polls |
| UC (uncached) | uncached | uncached, strictly ordered | yes | device registers |
| UC- (uncached-minus) | as UC, but an MTRR of WC makes it WC | | yes | `ioremap_uc`-style mappings |

The column that matters for drivers is the fourth: WT and WB are
*cacheable for reads*.  A CPU that polls a value a device writes to
memory through a cacheable, non-snooped mapping reads the line once
into its cache and then sees that copy forever; nothing the device
does evicts it.

Two mechanisms decide the type, and the CPU combines them.

**MTRRs** (memory type range registers) give types to *physical*
ranges.  Firmware programs them and the operating system mostly leaves
them alone (`x86/x86/mtrr_i686.c` reads them at boot and, with `options
MTRR`, can change them on every CPU at once):

- the **default type** (`MTRRdefType`), for any address no range
  covers, usually UC;
- **fixed ranges** for the first megabyte, in 64, 16 and 4 KiB pieces
  (the legacy VGA hole, the BIOS);
- a handful of **variable ranges**, each a base and a mask: an address
  matches when `(addr & mask) == (base & mask)`, so a range is a power
  of two in size and aligned to it.  The mask has as many bits as the
  CPU's physical address width; a mask computed for a narrower width
  (NetBSD's `mtrr_mask_value` assumes 36 bits) matches addresses above
  that width by their low bits only, so a range set for a high
  aperture also covers RAM far below it.  Where ranges overlap, UC
  wins, and WT with WB gives WT.

**AMD: TOM and TOM2.**  AMD processors add a second way to type RAM
without spending variable MTRRs.  `TOM` (MSR `0xC001001A`) is the top
of DRAM below 4 GiB, `TOM2` (`0xC001001D`) the top of DRAM above it.
With the `SYSCFG` (`0xC0010010`) bits `MtrrTom2En` and
`Tom2ForceMemTypeWB` set, as firmware sets them, the default type of
every address in [4 GiB, `TOM2`) is **write-back** rather than
`MTRRdefType`.  That range is all DRAM above 4 GiB, *including DRAM
the firmware reserved* and never gave to the operating system: an
APU's graphics carve-out is DRAM below `TOM2`, so its MTRR-level type
is WB, unlike a discrete GPU's BAR, which lies in the PCI window with
default type UC.

**PAT** (page attribute table) gives types *per mapping*: three bits
of the last-level page-table entry (PAT, PCD, PWT) form an index into
an 8-slot table held in the `IA32_PAT` MSR (`0x277`).  Each slot holds
one of the types above.  The power-on value is
`0x0007040600070406`: slots 0–3 are WB, WT, UC-, UC and slots 4–7
repeat them.  NetBSD rewrites slot 1 and 5 to WC and leaves the rest
(`pat_init` in `x86/x86/pmap.c`); it never sets the PAT bit, so PWT
and PCD alone select the type (`PGC_WB` = 0, `PGC_WC` = PWT,
`PGC_UCMINUS` = PCD, `PGC_UC` = PWT|PCD in `x86/include/pte.h`).
`pmap_enter` and `pmap_kenter_pa` take `PMAP_WRITE_COMBINE`,
`PMAP_NOCACHE`, `PMAP_NOCACHE_OVR`, `PMAP_WRITE_BACK` in their flags
and turn them into these bits (`pmap_pat_flags`).  Note what that
means: a page-table entry does not say "write-combining", it says
"slot 1", and slot 1 means whatever the PAT of the CPU walking the
entry says.

**Combining them.**  The effective type is a function of the MTRR type
of the physical address and the PAT type of the mapping (Intel SDM
vol. 3, "Selecting memory types"; AMD APM vol. 2, the same table):

| MTRR \ PAT | UC | UC- | WC | WT | WB |
|---|---|---|---|---|---|
| **UC** | UC | UC | WC | UC | UC |
| **WC** | UC | WC | WC | UC | WC |
| **WT** | UC | UC | WC | WT | WT |
| **WB** | UC | UC | WC | WT | WB |

Read off the rules worth remembering: PAT UC always wins; PAT WC always
wins; PAT WT on an MTRR-UC range is UC, but on an MTRR-WB range it is
WT, cacheable for reads.

### The PAT is per CPU

`IA32_PAT` is a model-specific register of each logical processor, like
the MTRRs, and the manuals require the same contents on all of them.
Each CPU must program its own, and must do it again whenever it loses
its MSRs.  In NetBSD:

- the **boot CPU** in `init_x86_64` (`amd64/amd64/machdep.c`), before
  the console maps its framebuffer, and again in `cpu_attach`;
- each **secondary CPU** in `cpu_hatch` (`x86/x86/cpu.c`), on that CPU,
  after `cpu_probe` has filled in its feature bits (`pat_init` checks
  `CPUID_PAT` in the `cpu_info` it is given).  `cpu_attach` runs on the
  boot CPU for every processor, so programming the PAT there would
  only ever write the boot CPU's register again;
- every CPU **on resume** (`x86/acpi/acpi_wakeup.c`: the boot CPU in
  `acpi_md_sleep`'s wake path, the others in `acpi_cpu_sleep`), since
  sleep states lose the MSRs.

A CPU left with the power-on PAT reads NetBSD's "WC" entries (PWT set)
through slot 1, which there means **WT**.  What that does depends on
the MTRR type underneath:

- **MMIO in the PCI window** (MTRR UC): UC + WT = UC.  Writes that
  should be combined go out one by one, and the only symptom is speed:
  a slower console, slower uploads to a discrete GPU's BAR.
- **A range whose MTRR type is WB**, such as an APU's carve-out below
  `TOM2`: WB + WT = WT.  Reads are cached.  The CPU's writes still
  reach memory, so a device sees commands the CPU writes, but a value
  the device writes into memory the CPU has already read is never
  seen: the CPU keeps returning its cached line.  A completion the
  driver polls for never arrives, on that CPU only.

[GPU drivers: lessons from amdgpu](GPU-drivers-lessons-from-amdgpu#why-the-registers-work-and-the-memory-does-not)
shows this from the device's side.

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

The x86 implementation (`x86/x86/pmap.c`) adds two
structures every reader of it needs to know.

### What pmap_page_protect promises

`pmap_page_protect(pg, VM_PROT_NONE)` removes every managed mapping of
a page.  Whether, when it returns, every **other CPU** has also stopped
using its cached translation is a separate promise.  It matters to any
caller that acts on the page at once: page relocation copies the page
right after the call, and a write through a cached translation on
another CPU would land in the old frame after the copy and be lost.

A port makes the promise by defining **`PMAP_PAGE_PROTECT_SYNC`** in
`<machine/pmap.h>`: when a call with no bits set in `prot` returns, no
CPU can still **use** a mapping that existed before the call -- each
CPU has dropped its cached translation, or is in its handler about to
drop it and touches nothing through it meanwhile (pmap(9)).  UVM relocates pages only where it is defined
(`uvm_page_relocate_safe`, `uvm/uvm_relocate.c`).

x86 and aarch64 declare it.  On x86, `pmap_pp_remove` waits in
`pmap_tlb_shootnow` (`x86/x86_tlb.c`) until every target has answered;
a target answers first in `pmap_tlb_intr` (it takes one off the
pending count, and the last one clears the mailbox and sets the done
bit) and drops its own TLB entries afterwards, from a private copy of
the request.  So when the call returns a target may still hold the old
entry, but it is then inside the interrupt handler with interrupts
off, between its answer and the drop, and runs nothing that could use
it.  On
aarch64 the invalidation instruction itself reaches every CPU (`tlbi
vae1is` and friends, then `dsb ish`).  No other port is declared yet;
a port is declared once its pmap has been checked and the relocation
tests have run on it.

The requirement is shown by a model, not only argued
(`tests/models/uvm/RelocTlb.tla`,
[Models of kernel protocols](Models-of-kernel-protocols)).  The rule for
a port that wants to declare it: remove the page table entry first;
then ask the other CPUs; return only when each has either dropped its
entries or can no longer run anything that uses them before it does.
That the handler, and whatever can interrupt it, touches nothing
through user mappings between its answer and its drop is not checked
by the model; it rests on reading the handler.

Without the macro, relocation is off and `vm.contig.relocate` is
read-only; contiguous allocations that may wait fall back on the
aggressive loop
([Contiguous physical memory](Contiguous-physical-memory#only-where-the-pmap-is-done-when-pmap_page_protect-returns)).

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

- The direct map covers **only RAM** (the memory clusters from the
  firmware memory map).  Covering everything up to the end of RAM
  would, with more than 4 GiB of RAM, take in the PCI window and
  firmware areas: a write-back alias of device registers.
  `mm_md_direct_mapped_phys()` (used by `/dev/mem`, EFI and physmap)
  now answers yes only for RAM; everything else is mapped through
  `bus_space(9)` with the right type.
- A page can be given a **cache mode** that the direct map follows.

### /dev/mem and mapping attributes

`mm_mmap()` (`sys/dev/mm.c`) returns a page-number cookie whose high
bits carry machine-dependent mapping flags; a port that defines
`__HAVE_MM_MD_MMAP_FLAGS` supplies them through `mm_md_mmap_flags(pa)`.
On aarch64 a bare cookie means a cached write-back mapping, under
which device registers read through `/dev/mem` give wrong values
(repeated words).  The hook makes it three-way: memory the kernel uses
stays cached; an address between the first and the last such memory
that is not the kernel's is memory kept back for firmware (tables, a
framebuffer), mapped uncached as Normal memory; everything beyond gets
device attributes.  Device mappings fault on unaligned access, and
programs that parse firmware tables through `/dev/mem` read unaligned,
which is why firmware memory is not mapped as a device.
Access to what is not RAM through `/dev/mem` needs securelevel 0 or
lower.

## Inside the pmaps

Each port has its own page-table code, and they differ most in how a
change reaches the other CPUs:

| Port | Code | Who else must be told of a change |
|---|---|---|
| amd64, i386 | `arch/x86/x86/pmap.c`, `x86_tlb.c` | an IPI to each CPU in the pmap's set |
| aarch64 | `arch/aarch64/aarch64/pmap.c`; the shared pmap with option `PMAP_MI` | nobody: `tlbi ...is` reaches every CPU of the inner-shareable domain |
| 32-bit Arm | `arch/arm/arm32/pmap.c` | broadcast by the hardware on multiprocessors |
| riscv | the shared pmap, `uvm/pmap/` | an SBI call, the remote `sfence.vma` |
| mips, PowerPC Book E | the shared pmap | the TLB is filled by software |

aarch64's own pmap and 32-bit Arm use the shared code's address-space
identifiers (`uvm/pmap/pmap_tlb.c`) and nothing else of it.

```mermaid
flowchart LR
    %% level: 2. Parent: the level 1 map (Diagrams). Children: when may the CPU that removed a mapping go on, when can a CPU keep its TLB (below).
    %% read: sys/arch/x86/x86/pmap.c, x86_tlb.c; sys/arch/aarch64/aarch64/pmap.c; sys/uvm/pmap/pmap.c, pmap_tlb.c
    uvm["UVM"] --> x86["x86 pmap<br/>pm_lock, pp_lock"]
    uvm --> a64["aarch64 pmap<br/>pm_lock, pp_pvlock"]
    uvm --> mi["shared pmap<br/>uvm/pmap/pmap.c"]
    x86 --> q["pmap_tlb_shootdown()<br/>gathers up to 16 addresses"]
    q --> now["pmap_tlb_shootnow()<br/>from pmap_update()"]
    now --> ipi["IPI to the CPUs in pm_cpus"]
    ipi --> tlb["TLBs of other CPUs"]
    a64 --> tlbi["tlbi by address and ASID<br/>broadcast by hardware"]
    tlbi --> tlb
    mi --> rv["riscv: SBI remote sfence"]
    rv --> tlb
    a64 -.-> asid["ASID allocator<br/>pmap_tlb.c, ti_lock"]
    mi -.-> asid
```

*Level 2 ([diagrams](Diagrams)).  What does each port do with a
changed mapping?*  Only x86 gathers and waits in software, which is
why `pmap_update()` matters most there.  The dotted edges are the
allocation of identifiers.

**Reverse maps.**  Every pmap keeps, for each managed page, a list of
its mappings, used by `pmap_page_protect()` and for the modified and
referenced bits:

- x86: `struct pmap_page` in the `vm_page`.  The first mapping is
  stored inside it (`pp_pte`), more go on `pp_pvlist`; most pages are
  mapped once and need no allocation.
- aarch64: `pp_pv` embedded as the first entry, then a chain.  The low
  bits of its `pv_va`, free as addresses are page-aligned, hold the
  referenced and modified state.
- the shared pmap: the first entry embedded in `vm_page_md`, the
  attributes in a word beside it, and a generation number that lets a
  walk notice that the list changed while it had dropped the lock.

**The lock order** is the same problem everywhere: `pmap_enter` goes
from the pmap to the page, `pmap_page_protect` from the page to the
pmaps.  x86 resolves it in `pmap_pp_remove()`: with `pp_lock` held it
takes a reference on the pmap and *tries* its `pm_lock`.  If it gets
the lock, it drops `pp_lock` and owns the pv entry through the pmap; if
not, it drops `pp_lock`, waits for the pmap's lock once, and starts
again from the head of the list.

**Referenced and modified bits.**

- x86 hardware sets the bits in the entry.  Software collects them
  whenever it replaces or removes an entry, with an atomic exchange,
  since another CPU may set them at the same moment.
- aarch64 without hardware help: a new entry can lack the access flag,
  and a writable page that is clean is mapped read-only with `DBM`
  set, meaning "writable by right".  The first access or first write
  faults, and `pmap_fault_fixup()` sets the flag or makes the entry
  writable and records it in the page, without entering UVM.  A write
  to a clean page thus costs one trap.
- riscv: the hardware sets the bits if it has Svadu; else the first
  access or write faults and `trap_pagefault_fixup()` sets them in the
  entry and in the page's attributes.

`pmap_clear_modify()` must therefore also make the entries clean or
read-only and flush them: a TLB entry that already allows writes would
let a store pass unseen.

### The x86 shootdown

```mermaid
sequenceDiagram
    %% level: 3. Parent: what does each port do with a changed mapping (above). Children: none.
    %% model: x86/TlbShoot.tla labels S2 to S6
    %% read: sys/arch/x86/x86/x86_tlb.c pmap_tlb_shootdown, pmap_tlb_shootnow, pmap_tlb_intr
    participant A as CPU A
    participant M as pmap_tlb_packet, pmap_tlb_pendcount
    participant B as CPU B
    participant C as CPU C
    Note over A: PTE cleared, pmap_tlb_shootdown() noted the address
    A->>M: S2 atomic_cas_ptr(NULL to its packet), spins while taken
    A->>M: S3 pendcount = 2
    A->>B: S4 IPI
    A->>C: S4 IPI
    A->>A: invalidate its own TLB
    B->>M: copy the packet
    B->>M: dec, pendcount 1
    C->>M: copy the packet
    C->>M: dec, pendcount 0
    C->>M: clear, packet pointer = NULL
    C->>A: done, TP_DONE in A's packet
    Note over A: S5 saw TP_DONE, S6 returns
    B->>B: flush
    C->>C: flush
```

*Level 3 ([diagrams](Diagrams)).  When may the CPU that removed a
mapping go on?*  B and C answer before they flush; that is safe
because they are in the handler with interrupts off and touch nothing
through the old mapping.  The pointer is cleared before the done bit,
so A can start another request at once.  The packet lies on A's
stack, and nobody reads it after the done bit: hence the copies.  The
labels are those of `tests/models/x86/TlbShoot.tla`.

### Lazy switching on x86

A switch to a kernel thread does not load another page table, since
the kernel's half is in all of them.  `pmap_deactivate()` sets
`ci_tlbstate` from VALID to LAZY, and the CPU stays in the old pmap's
set `pm_cpus`.  If a shootdown for that pmap arrives, the handler takes
the CPU out of the set and sets STALE, so a CPU that only runs kernel
threads is bothered once.  On return to the same process
`pmap_reactivate()` needs a full flush only if the CPU has left the
set.  `pmap_activate()` itself loads nothing: it sets
`ci_want_pmapload`, and `pmap_load()` runs on the way back to user mode
or when the kernel touches user memory.

```mermaid
stateDiagram-v2
    %% level: 3. Parent: what does each port do with a changed mapping (above). Children: none.
    %% code: sys/arch/x86/x86/pmap.c ci_tlbstate TLBSTATE_: pmap_load1, pmap_reactivate, pmap_deactivate; x86_tlb.c pmap_tlb_intr
    state "VALID, in pm_cpus" as VALID
    state "LAZY, in pm_cpus" as LAZY
    state "STALE, not in pm_cpus" as STALE
    [*] --> VALID : pmap_load1(), other pmap, cr3 loaded
    VALID --> VALID : pmap_tlb_intr(), invalidates
    VALID --> LAZY : pmap_deactivate()
    LAZY --> VALID : pmap_reactivate(), no flush
    LAZY --> STALE : pmap_tlb_intr(), user packet, leaves pm_cpus
    STALE --> VALID : pmap_reactivate(), joins pm_cpus and flushes
    LAZY --> [*] : pmap_load1(), another pmap
    STALE --> [*] : pmap_load1(), another pmap
```

*Level 3 ([diagrams](Diagrams)).  When can a CPU keep its TLB across a
kernel thread?*  All changes are made on the CPU itself with
preemption off; the only other party is its own IPI handler.  So
`pmap_reactivate()` writes VALID *first* and tests the set second:
from that store on, the handler no longer takes the CPU out.

**aarch64's empty lower half.**  While no user pmap is active,
`TCR_EL1.EPD0` forbids walks through TTBR0, so a kernel thread cannot
fill the TLB from a process's tables, not even by speculation.
`pmap_md_asid_activate()` sets TTBR0 with the identifier in its upper
bits, then allows walks, then issues `isb`.

### Address-space identifiers

An ASID tags TLB entries with the address space they belong to, so a
switch needs no flush.  Identifiers are few (256 or 65536 on Arm, up to
65536 on riscv), processes are not.  `struct pmap_tlb_info`
(`uvm/pmap/pmap_tlb.c`) stands for one TLB, or for all of them where a
broadcast reaches them all: a bitmap of identifiers in use, a hint
where to look next, the number of free ones, and a list of the pmaps
that hold one, all under `ti_lock`.  `struct pmap_asid_info` in the
pmap holds its identifier for that TLB; identifier 0 is the kernel's.

The rule behind the design: an identifier may be given to an address
space only when no TLB still holds entries that another made under
it.  Two ways to meet it are chosen per port by
`PMAP_TLB_FLUSH_ASID_ON_RESET`.  Where one identifier can be flushed
cheaply (aarch64, riscv, 32-bit Arm with the per-ASID operation), a
given-up identifier is free at once, and its old entries are flushed
when it is handed out again.  Elsewhere (mips, Book E) identifiers are
handed out in rising order and not reused until all are gone; then the
allocator starts a new round with one flush, which pays for many
processes.  x86 does not use this code; its pmap gives processes no
identifiers.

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

**The contract.**  `pmap_page_set_cacheattr()` requires that the pages
not be mapped, and the precise form of that is: **no `pmap_enter()` of
the page may overlap the call** -- from the mode `pmap_enter()` reads
to the mapping it enters.  Keeping that is the callers' job (they own
the pages).  The function tests for managed mappings under the page's
lock before it changes the type: managed mappings in the kernel's pmap
(as `bus_dmamem_map` makes them with `pmap_enter`) are the owner's and
are changed with the page, like the direct-map alias; a mapping in a
user pmap makes the page busy (`EBUSY`).  `tests/models/x86/MemType.tla`
shows why the whole of `pmap_enter()` has to be excluded
([Models of kernel protocols](Models-of-kernel-protocols)).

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

## Pitfall: stale translations of page tables

The TLB caches translations of *every* virtual address, including the
addresses through which the kernel reads page tables.  Changing a page
table's shape therefore needs a shootdown of the window onto it, not
only of the addresses it maps.

Splitting a direct-map large page shows the trap:

- The kernel can read a 4 KiB entry through the recursive mapping, at
  `PTE_BASE + pl1_i(va)`.
- While the L2 entry is still a large page, that window address does
  not point at a page table at all: the walk stops one level early,
  so it translates to the region's **first data page** (bit 7, `PS`,
  read as the PAT bit at the last level) — and globally, because the
  large page is global.
- Any CPU may hold that translation, even only speculatively.  A
  shootdown of `va` (the direct-map address) does not remove it.
- After the split, such a CPU reading "the page table" through the
  window reads the data page.  If it holds zeros, the entry looks not
  present:

  ```
  panic: kernel diagnostic assertion "opte & PTE_P" failed:
      file ".../pmap_cacheattr.c", line 232 va 0xffff875177c00000 not mapped
  ```

  If it happens to look like a valid entry, a compare-and-swap on it
  writes into the data page — silent memory corruption.

Two measures avoid it, and `pmap_cacheattr.c` takes both: a split also
shoots down the window address of the new page table, and direct-map
entries are read and written through the **direct map of the
page-table page**, an alias that is always a plain 4 KiB mapping and
never changes size.  FreeBSD's `pmap_demote_pde` invalidates the same
address for the same reason.

Bugs of this kind are rare and timing-dependent: they need a CPU to
hold the stale entry at the wrong moment, so only long stress loops on
several CPUs show them.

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
