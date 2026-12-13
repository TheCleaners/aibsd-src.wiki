*Part B4, chapter 5 (The kernel: memory) · previous: [Page tables, TLBs and memory types](Page-tables-TLBs-and-memory-types) · [contents](Home) · next: [Memory and DMA](Memory-and-DMA)*

# Contiguous physical memory

*Builds on
[UVM internals](UVM-internals): free lists, buckets, the per-CPU free
page cache, the page daemon.*

Most allocations want one page, anywhere.  Devices without an IOMMU
want more: a run of physically contiguous pages, maybe aligned, maybe
not crossing a boundary, maybe below an address limit (scanout
buffers, DMA rings, `kmalloc` above a page:
[Memory and DMA](Memory-and-DMA#runs-above-a-page); `bus_dmamem_alloc`
on most ports).  All of these go through `uvm_pglistalloc(size, low,
high, alignment, boundary, rlist, nsegs, waitok)`
(`sys/uvm/uvm_pglist.c`).  This chapter describes that allocator as
the code has it, the instruments that measure it, and the test that
fragments memory on purpose.

## How a request is served

`uvm_pglistalloc` is for thread context only (it asserts it is not in
an interrupt or soft interrupt).  It rounds the alignment up to a page,
refuses a boundary smaller than the request, and answers `EINVAL` at
once when no segment has a page in `[low, high)`: an error no waiting
would cure, checked before either path runs.  The pages it returns are
unowned and not busy (`PG_CLEAN` only), linked through `pageq.queue`
on the caller's list, and go back with `uvm_pglistfree`.

**Two paths.**  A request goes to the **contiguous path** when it asks
for fewer segments than pages (`nsegs < num`), for an alignment other
than a page, or for a boundary; otherwise to the **simple path**, which
collects free pages one by one within `[low, high)`.  One page with
default constraints therefore never reaches the contiguous allocator.

**Both paths pause the per-CPU free page caches**
(`uvm_pgflcache_pause()`: a high-priority cross-call to every CPU that
spills their cached pages to the buckets), so that every free page is
on the global lists, and resume them at the end of the request (the
contiguous path also gives them back while it sleeps, below).

**The simple path** (`uvm_pglistalloc_simple`) takes, with every
bucket lock held, free pages in address order from the segment's start
hint (read once), wherever they are.  When it finds too few and the
caller may wait, it kicks the page daemon, waits (`uvm_wait`) and tries
again, without limit.

**The contiguous path** (`uvm_pglistalloc_contig`) searches without
the free-list locks, makes a run by relocating pages for requests that
may wait, and when that fails decides by the cause whether to wait,
search again or give up.  The rest of this chapter is about it.

## Searching for a run

One scanner serves every contiguous request
(`uvm_contig_scan`, `uvm_contig_scan_ps`).  It goes through the free
lists in priority order and, within each, the segments that have part
of `[low, high)`.  In a segment:

- **From the start hint, then wrapping around.**  The first pass starts
  at the segment's hint (`uvm_physseg_get_start_hint`: just after the
  last run taken from the segment, so a series of requests does not
  walk the same pages each time) and runs to the end; the second pass
  tries the candidates that *start* below the hint, including runs that
  reach across it.  A run taken moves the hint past itself.
- **Candidates** are aligned and do not cross the boundary.
- **An unlocked look, from the end backwards.**  For each candidate
  the scanner reads the page flags without any lock
  (`uvm_contig_page_hint`), last page first.  A page that will not do
  rules out every candidate containing it, so the next candidate starts
  after it.  "Will do" is `PG_FREE` in a pass for free pages; in a pass
  with relocation it is free, or movable by the look of it: a kind
  (`PG_STAT`), not busy, released, in pageout or already held
  (`PG_PGLCA`), not wired or loaned, and queued.
- **Taking looks again, under the locks.**  A candidate that passes is
  taken by `uvm_contig_take_free` (free pass: every bucket lock, held
  only to re-check that each page is still free and to take them all,
  or none) or `uvm_contig_take` (relocation pass, below).
- The scan yields the CPU (`preempt_point`) every 65,536 pages looked
  at.

**The guarantee.**  A run that stays free while it is searched for is
found.  A run freed or taken during the search may be seen or missed,
as it would have been a moment earlier or later.  In exchange, page
allocation and free go on on every other CPU while the search walks
the `vm_page` array, and the searching CPU keeps its interrupts; only
the taking of a run stops the free lists, for as long as the run is
long.

## Relocation: making a run

When no free run fits, a request that may wait has a run made for it:
the scanner looks for a run in which every page is either free or could
be moved, takes the free ones, and moves the contents and identities of
the others elsewhere (`uvm_contig_take`, `sys/uvm/uvm_pglist.c`;
`uvm_page_relocate`, `sys/uvm/uvm_relocate.c`).  Relocation passes
run one at a time, in turns ([below](#between-requests-giving-way-and-turns)).

### Moving one page: `uvm_page_relocate()`

**The rule: a page may be relocated exactly when the page daemon may
reclaim it.**  It belongs to an anon, an anonymous object or a vnode
(`PG_STAT`), it is on the paging queues, its owner can be locked, and
it is not busy, wired or loaned.  Everything in the kernel that must
keep a page where it is already holds it in one of the ways reclaim
respects -- busy for I/O and faults in progress, wired for DMA and
`mlock`, unowned for kernel memory -- so relocation needs no new rule
from the rest of the kernel.  The difference from reclaim is that
nothing is written out or read back: the owner keeps a valid page the
whole time, and the next access faults the new one in.

The steps, for page `pg`:

1. **Free?**  Under `pg->interlock`, a page with `PG_FREE` (or, with
   `DEBUG`, the free-list poison) is reported `UVM_RELOC_FREE`: the
   caller takes it from the free list instead.
2. **Pre-check under the interlock**: the page has a kind (`PG_STAT`)
   and is queued (`uvmpdpol_pageisqueued_p`).  Otherwise
   `UVM_RELOC_UNMOVABLE`, before any lock of the owner is touched
   (below, why that order matters).
3. **Try-lock the owner** for writing (the object's `vmobjlock` or the
   anon's `an_lock`), as the page daemon does from a page: read under
   the interlock, never block (`UVM_RELOC_LOCKED`).
4. **Re-check under the owner's lock**, where the page's state holds
   still: same owner, a kind, an anon page really is its anon's page,
   still queued (else unmovable); not `PG_BUSY`, `PG_RELEASED`,
   `PG_PAGEOUT` or `PG_FAKE` (`UVM_RELOC_BUSY`); `wire_count` and
   `loan_count` zero (`UVM_RELOC_PINNED`).
5. **Allocate the new page** with `uvm_pagealloc()`, asking for the
   old page's frame colour (`UVM_FLAG_COLORMATCH` with an offset of
   that colour), so a page cached in a given cache colour stays in it
   where one is free.  A caller that passes pages it has set aside
   (`spare`) gets one of those, of whatever colour, when none can be
   allocated, and for such a caller the allocation is not tried out of
   the reserve (only while free memory is above `reserve_kernel`).
   None at all: `UVM_RELOC_NOMEM`.  Nothing here sleeps for memory.
6. **Unmap the old page everywhere**:
   `pmap_page_protect(pg, VM_PROT_NONE)`.  From here a fault on the
   page waits for the owner's lock and then finds the new page.
7. **Resolve dirtiness.**  With no mapping left, the pmap's modified
   bit is final: an unknown page becomes dirty or clean by
   `pmap_is_modified`.  A clean result clears the new page's modified
   bit.
8. **Copy** (`pmap_copy_page`).
9. **Swap identities** under both interlocks (`uvm_pagelock2`): set a
   dequeue intent on the old page; for an object page,
   `uvm_pagereplace` puts the new page in the radix tree, sets the
   dirty tag to match, and moves the per-kind counters (the old page
   counted out with its old status, the new one in with the resolved
   one); for an anon page, `an_page`, `uanon` and `PG_ANON` move over
   and the anon counters move if the status was resolved.  The new page
   keeps `PG_RDONLY` and the pager's bit (`PG_PAGER1`).
10. **Queue the new page cold**: its mappings are gone, so whoever
    uses it next faults and activates it, and a page nobody uses is
    not made to look recently used by having been moved.  It is
    enqueued, then deactivated only if the policy already counts it as
    queued: CLOCK counts by the pending intent and would otherwise put
    the page with the active ones; CLOCK-Pro counts only pages really
    on a queue, and enqueues a new page cold by itself
    ([UVM internals](UVM-internals#two-policies-two-meanings-of-queued)).
11. **Hand the old page to the caller**: unowned, mapped nowhere,
    `PG_CLEAN`, after `PMAP_PAGE_FREE` (machine state reset as for a
    freed page), exactly like a page from `uvm_pglistalloc`; it is
    freed with `uvm_pagefree`.  Its dequeue may still be pending (the
    queues are [lazy](UVM-internals#the-page-daemons-queues-are-lazy)).

On any result but `UVM_RELOC_OK` nothing has changed.  The results are
defined in `uvm_page.h`.

**Why "queued" is checked before the owner is touched.**  Some pages
have an owner that is not one of UVM's.  The x86 pmap keeps its
page-table pages in per-pmap objects (`pm_obj[]`) whose lock
(`pm_dummy_lock`) protects nothing, and reuses the page's `uanon`
field as scratch space for the range of entries in use.  Such pages
have no `PG_STAT` kind and are never on a paging queue, so the
pre-check excludes them before their lock or their `uanon` is ever
read as if it meant something.  Only pages the page daemon meets are
candidates.

**Stricter than reclaim about loans.**  The page daemon does not test
`loan_count` (freeing a loaned page orphans it); relocation refuses a
loaned page, since the borrower holds the old frame.

**Only requests that may wait.**  Unmapping a page may wait for pmap
locks and for other CPUs to drop their translations; a caller that may
not wait may hold locks that this needs.  The counter "failed, could
not wait" measures what is left out by this.

### Only where the pmap is done when `pmap_page_protect` returns

The copy follows the unmap at once, so every CPU's cached translation
of the page must be gone when `pmap_page_protect(pg, VM_PROT_NONE)`
returns; a write through one after that would land in the old page
after the copy and be lost.  So relocation is an opt-in of the port: it defines
`PMAP_PAGE_PROTECT_SYNC` in `<machine/pmap.h>` when that call has taken
effect on every CPU by the time it returns (pmap(9) documents the
promise).  `uvm_page_relocate_safe` follows the macro; without it
`uvm_page_relocate` refuses every page, `vm.contig.relocate` is off and
read-only, and the aggressive loop stays the last resort.  x86 and
aarch64 define it; no other port is declared yet, and a port is
declared once its pmap has been checked and run
([the pmap chapter](Page-tables-TLBs-and-memory-types#what-pmap_page_protect-promises)).  The requirement is shown by a model
(`tests/models/uvm/RelocTlb.tla`), not only argued; a port that
declares it removes the entry first, then asks the other CPUs, and
returns only when each has dropped its entries or can no longer run
anything that uses them before it does.

### Taking a run: `uvm_contig_take()`

1. **The free pages first**, under all bucket locks: the run's free
   pages are taken off the free lists, so the replacement pages
   allocated next cannot come from inside the run.  A page this
   request has set aside (below) counts as free and is taken too.
   Another request's page ends the candidate: it is "in use for now".
2. **The look at free memory**: unless the pages set aside, counted in
   full, plus the free memory above the two reserves cover every page
   that still has to move, the run is refused at once, counted as "no
   memory", before any page has moved.  A run with nothing left to move
   needs neither.  So no run is half moved for want of memory.
3. **Then each other page is relocated** in turn, to a newly allocated
   page or, when none can be had, to one the request set aside.  A
   page whose owner is locked is tried again at once, twice (the page
   daemon, looking at the same pages, holds an owner's lock for a
   moment at a time).  A page reported free since the look is taken
   from the free list if it still is (up to three tries; a page that
   keeps changing is counted busy).  A page that another request set
   aside since the first step is in use for now.
4. **A page that will not move ends the candidate**: the refusal is
   counted by reason and recorded for the decision below (owner locked
   or page busy: *transient*; another request's page: *other*; no
   memory: *nomem*), and the scan resumes after the refusing page.
   What becomes of the pages gathered so far depends on why:
   - **for want of memory** -- or, once the request has been short of
     memory, for a page in use at that moment -- they are **set aside**
     (pages already relocated stay in their new places; the frames
     they left are kept by the request), within the two bounds below;
   - otherwise they go back to the free lists.

   No memory ends the whole search: no other candidate will do
   better.
5. When every page is gathered, the run goes to the caller in order.

## Waiting for memory: pages set aside

A request that may wait and found too little free memory to move a
run's pages to does not merely wait and look again: what the page
daemon frees, others take too, and a request that only looked each
time whether enough was free at once could look for ever.  Instead it
**keeps what it gets**:

- **Setting pages aside.**  It allocates free pages, while free memory
  is above the two reserves, into a list of its own (`struct
  uvm_page_spare`), up to as many as the run has pages.  Relocation
  takes one of those when it cannot allocate (`uvm_page_relocate(pg,
  spare)`, of whatever colour).  From then on the request also keeps
  what it has gathered of a run it cannot finish yet (step 4 above).
  Nobody takes these pages from under it, so **every wait brings it
  nearer**.
- **When it gives up.**  Only when the page daemon has nothing to free
  (`uvm_reclaimable()` false), when the run needs more than could be
  freed at all (more than free memory, what is set aside and all
  pageable pages together, beyond the reserves), or when there is no
  page daemon yet -- and, if memory was freed since it last tried to
  set some aside, only after one more search.
- **Otherwise it waits** for the page daemon (`uvm_wait` on a ticket
  taken before the round's scans, so a wakeup during the scans is not
  missed: [the ticket protocol](UVM-internals#waiting-for-memory-the-ticket-protocol)),
  having raised the daemon's target to what the run still takes
  (`uvm_contig_want_free`: [UVM internals](UVM-internals#asking-for-more-than-the-target))
  and given the per-CPU free page caches back to the other CPUs for
  the wait.

**Two bounds** keep a waiting request from holding too much:

- **The cap**: pages set aside and pages gathered for a run together
  are never more than the run asked for.  As a run fills, pages set
  aside elsewhere are freed (`uvm_contig_spare_trim`).  The driver
  asserts it after every search (`KASSERT(spare.n <= num)`, and the
  sum where a run is abandoned).
- **The reserve rule**: the request keeps nothing that it took out of
  the reserve.  The free pages of a run are taken whatever is left, as
  any run's are; but when the run is abandoned and its pages would be
  set aside, those that came off the free lists for it are given back
  as far as free memory is below `reserve_kernel`, the level an
  ordinary allocation leaves.  And relocation for a request with pages
  set aside does not allocate out of the reserve (it allocates only
  while free memory is above `reserve_kernel`), which a kernel thread,
  given the reserve automatically by `uvm_pagealloc`, would otherwise
  take.

Two levels of free memory are in play, and kept apart:
`reserve_kernel`, where an ordinary allocation stops, and
`reserve_pagedaemon + reserve_kernel`, the level the request's own
looks at free memory leave untouched.

### Whose page: marks and tags

A page set aside has no owner and so no offset in one; the request
uses both fields.  It is marked `PG_PGLCA` and carries a **tag** in
`pg->offset`: the address of the request's `struct uvm_page_spare`,
with the low bits saying which kind of page it is:

| Tag | Page |
|---|---|
| `UVM_CONTIG_SPARE_TAG` | set aside |
| `UVM_CONTIG_HELD_TAG` (`| 1`) | gathered for the run being made |
| `UVM_CONTIG_FRESH_TAG` (`| 3`) | gathered, and came off the free lists for it (the pages the reserve rule may give back) |

The tag is written before the mark, and the mark published with a
release store, so whoever sees the mark without a lock goes by the tag.
Several requests may gather pages at once: each takes its own for
free where they lie in a run; another request's page is a page in use
for now.  The aggressive loop marks its pages `PG_PGLCA` too, but at
offset zero, and leaves tagged pages alone.  On 32-bit ports the
offset is two words and cannot be read at once, so both halves carry
the tag: a read torn between two values is neither this request's tag
nor none.

### Between requests: giving way and turns

**Waiting for another request.**  A request that only another
request's pages kept from a run searches again after a pause that
doubles each time, up to an eighth of a second, for as long as the
other is there; the other ends by its own rules.  A candidate that
also has a page of the kernel's own, which will not move, is not
waited for.

**Giving way.**  Two requests that each hold pages of the run the
other is after would wait for each other.  The tags order them: the
one with the higher tag **gives way** -- it frees everything it has
set aside, and sets nothing aside again before it has searched without
meeting the other.

**Turns.**  Requests that relocate search one at a time, in the order
they come to it (`uvm_contig_turn_enter` / `uvm_contig_turn_exit`: a
ticket and a condition variable in front of
`uvm_pglistalloc_contig_lock`); a request that searches again goes to
the back.  The mutex alone would not do: it is handed to nobody, so a
request that releases it and takes it again without having slept can
keep another out for as long as it goes on.  Any order with bounded
waiting would serve; first come, first served is the simplest, and
since it is per search, requests that are all active in effect take
turns.  The trade-off: waiting for a turn lends the request that has
it no priority, as waiting on a mutex can.

## When no run is found or made: deciding by the cause

`uvm_pglistalloc_contig` repeats a round until it has a run or a
reason to stop.  Each round, the scans record why they failed
(`struct uvm_contig_why`: `nomem`, the candidates lost to a page in
use just then, those lost to another request's pages, and whether this
request must give way):

1. **A free pass**, unless free memory is down to the two reserves.
   A request that may not wait stops here (the page daemon is kicked).
2. **A relocation pass**, in its turn, where pages are relocated
   (`vm.contig.relocate` and `PMAP_PAGE_PROTECT_SYNC`).
3. **Then, by the cause**:
   - **Another request in the way**, or this one must give way: give
     way if so, pause and search again (above).
   - **No memory to move pages to**: set pages aside and search again;
     if none can be had, wait for the page daemon or give up (above).
   - **Pages in use at that moment** (owner locked, page busy): one
     tick's pause and search again, as long as each search loses
     fewer candidates that way than any before it, or the request has
     more set aside than it ever had.  Each repeat betters one of the
     two, so the repeats end.
   - **Otherwise only unmovable pages are in the way.**  Many of them
     are the pools' own, held for items since freed: have every pool
     give back its idle pages (`uvm_pool_drain_all()`,
     [UVM internals](UVM-internals#pools-why-their-memory-comes-back-slowly)),
     once per request, and search again -- but only if the pools hold
     at least a run's worth (`num` pages) more than when last drained,
     or than their least since (`uvm_contig_poolfloor`).  The wait for
     the drain is bounded; if the pools were not drained in time, the
     floor stays as it was.  Past that, nothing the caller could wait
     for would help: `ENOMEM`.
   A wait or a drain resets the count of transient losses.  Whatever
   is still set aside when the request returns is freed.

### What is not isolated while a run is cleared

Nothing reserves a block while a request is clearing it.  Pages a
request has emptied and then frees -- when it gives way, or when it
gives a run up before it has ever been short of memory -- go back to
the general free lists, where any allocation can take them, including
one that will never move.  A request can thus lose its own work to a
kernel allocation that lands in the middle of the run.  Grouping
unmovable allocations into regions of their own, the next step of the
work ([Roadmap K14](Roadmap#phase-3--developer-platform-and-buses)), is
what addresses it ([Backlog](Backlog#netbsd-core-changes)).

### The aggressive loop, where pages are not relocated

On ports without `PMAP_PAGE_PROTECT_SYNC`, or with
`vm.contig.relocate` off, a request that may wait goes from the free
pass to `uvm_pglistalloc_contig_aggressive()`:

1. Allocate one page with `uvm_pagealloc()` (sleeping in `uvm_wait`
   when none is free), mark it `PG_PGLCA` and keep it on a private
   list.
2. If the page lies in `[low, high)`, look backwards and forwards from
   it, in steps of the alignment and within the boundary, for a run of
   marked pages long enough.
3. Found: move the run to the caller's list.  Not found: go to 1.
4. At the end, free every other page the loop took.

It runs as long as `uvm_reclaimable()` is true -- always, while swap
is not full; it allocates with the normal strategy whatever range was
asked, so a request below an address limit first collects the memory
above it; it keeps the per-CPU caches drained while it sleeps; one
runs at a time (the contig lock).  It cannot move a page, so against
memory held by pages that stay put it takes all free memory, drives
the page daemon to evict the page cache, and still fails.

## What relocation cannot do

Relocation moves only what the page daemon could reclaim.  The pages
in the way of large runs are of two kinds.

**Idle pool pages.**  Kernel pools keep the pages of items that have
been freed: a page goes back only when every item on it is free and
it has stayed empty for a while, and the pools' per-CPU caches hold on
to items so that their pages are not empty.  These pages do come
back, but only to a full drain (above, and
[Pools](UVM-internals#pools-why-their-memory-comes-back-slowly)).  In
one measurement, after a workload that filled most of memory, runs of
1024 pages free of kernel pages went from under one in ten to nine in
ten after a full drain.

**Kernel memory in use that never comes back.**  Kernel memory
allocated while physical memory was fragmented lies wherever the next
free page was at the time, and much of it is never freed.  The plainest
case is the page-table pages for the kernel's own address space:
`pmap_growkernel` adds them as kernel virtual memory grows, and they
stay.  Whatever owns many pages also allocates kernel memory among
them as it grows: an object's radix tree takes nodes from kmem
([UVM internals](UVM-internals#an-objects-own-bookkeeping)), amaps take
anons from their pool (`anonpl`), pool caches take group structures
(`pcgnormal`).  A run of a few pages rarely contains such a page; a
run of a thousand pages often does, and once memory has been filled
and used, freeing it does not bring the large runs back.

That is why the next step is to **group unmovable allocations away
from movable ones**, so that large runs elsewhere stay movable
([Roadmap K14](Roadmap#phase-3--developer-platform-and-buses)).  The
same cause has been measured at fleet scale -- a small share of
unmovable pages spoiling a large share of 2 MiB blocks -- with the
same remedy, separate regions for unmovable and movable memory: Zhao
et al., "Contiguitas: The Pursuit of Physical Memory Contiguity in
Datacenters", ISCA 2023.

**Free memory is not free runs.**  After workloads that fill all of
memory, a machine can have some 96% of its pages free and still no
free run longer than a few hundred pages, because the pages that
cannot move lie scattered through it.  Relocation cannot help there:
every candidate holds an unmovable page.  A request of a few
megabytes then fails however long it waits -- on a Raspberry Pi 4 a
4 MiB request did, in that state.  Only grouping unmovable
allocations changes it.

## Measuring it

**Event counters** (`vmstat -e`, group "uvm contig"), aggregates
readable by anyone:

| Counter | Counts |
|---|---|
| requests | contiguous requests |
| free run found | served by a free pass |
| relocation succeeded | served by relocation |
| anon pages relocated, anonymous object pages relocated, file pages relocated | pages moved to make runs, by kind |
| relocation runs abandoned | candidates given up because a page would not move |
| relocation refused: owner locked, page busy, page wired or loaned, no memory, page not movable | why: one count per abandoned candidate, for the page that ended it ("no memory" includes runs refused up front) |
| waits for memory to relocate to | waits for the page daemon after a relocation pass ran out of memory and nothing could be set aside |
| searches repeated: pages in use | rounds repeated after a tick because pages were busy or their owners locked |
| searches repeated: another request's pages | rounds repeated after a pause because another request's pages were in the way (or this one gave way) |
| searches repeated: pools drained | rounds repeated after `uvm_pool_drain_all()` |
| aggressive loop runs | requests that fell through to the aggressive loop (where pages are not relocated) |
| aggressive loop succeeded | served by the aggressive loop |
| aggressive loop pages taken | pages the loop allocated while searching: the pressure it put on the system |
| failed | requests that got no run |
| failed, could not wait | of those, requests that may not wait and failed with `ENOMEM`: they get free runs only |
| latency under 1 ms, 10 ms, 100 ms, 1 s; 1 s or more | every request, failed ones included |

Latency runs from the cache drain to the answer, sleeps for memory
included.  **SDT probes** for dtrace carry each request and its
outcome: `sdt:uvm:contig:request` (pages, alignment and boundary in
pages, waitok) and `sdt:uvm:contig:done` (error, path -- 1 free run,
2 aggressive loop, 3 relocation -- and microseconds).
Probe arguments are one machine word, so sizes go in pages and times
in microseconds, which fit on 32-bit ports too.

**`vm.contig.stats`**: what became of the requests since boot, by how
many pages they asked for -- an array of `struct uvm_contigstat`
(`uvm_extern.h`), 16 classes in powers of two (one page, two to three,
four to seven, ..., the last for all larger ones).  Each class counts
requests; those served by a run that was free, by a run that pages
were moved out of, and by the aggressive loop; those that failed and,
of those, the ones that could not wait; those that waited for memory;
and the total and the longest time they took, in nanoseconds.  The
totals above are dominated by requests for a few pages; the classes
say how the requests for megabytes fare, which are the hard ones.
Counts and times only, so readable by anyone.  `vmstat -F` prints it
under its free-run table (sysctl(7), vmstat(1)).

**`vm.contig.relocate`** switches relocation for waiting requests, for
measurement; on by default, read-only and off on ports that have not
declared `PMAP_PAGE_PROTECT_SYNC`.  With it off, waiting requests go to
the aggressive loop.

**`vm.fragmentation`**: free memory by run length.  `stats` is an
array of `struct uvm_fragstat` (`uvm_extern.h`), one per physical
segment: its pages (`uf_npages`), free pages (`uf_nfree`), longest
free run (`uf_maxrun`), its free list (`uf_freelist`), and
`uf_runs[32]`, a histogram in which entry *k* counts free runs of
2<sup>*k*</sup> to 2<sup>*k*+1</sup>−1 pages (the last entry open-ended).
It holds no addresses, so it is public; anything that would show where
free runs or pages lie belongs to root, through kauth, by the counter
visibility rule of [Roadmap K14](Roadmap#phase-3--developer-platform-and-buses).
`vmstat -F` prints the table with the snapshot's age.

**A statistic anyone may read must not cost in proportion to memory
per read.**  Counting runs means looking at every page's `PG_FREE`
flag, a walk proportional to RAM.  So reads never walk; they copy the
last snapshot, and the walking is done by one kernel thread on terms
of its own:

- **On demand.**  The thread (`fragwalk`) sleeps until a read finds
  the snapshot older than `vm.fragmentation.interval` (milliseconds,
  default 1000).  A reader without privilege then gets the old
  snapshot at once, with its age, and the walk it started serves the
  next reads.  A reader with privilege (`KAUTH_REQ_SYSTEM_SYSCTL_PRVT`)
  never gets figures older than the interval: its read asks for an
  unpaced walk and waits for it.  The very first read waits for a
  walk whoever makes it.  Readers that wait release the sysctl tree
  lock first.  `vm.fragmentation.age` says how old the snapshot is
  (−1 before the first).
- **Paced by its own run time.**  The walk may use
  `vm.fragmentation.budget` percent of one CPU (default 1).  After
  each chunk of 16,384 pages it adds the chunk's CPU time, as the
  thread's own run time (`addrulwp`: time spent waiting for a CPU does
  not count), times (100 − budget)/budget to a sleep debt, and once
  the debt reaches a tick sleeps it off on its condition variable.
  The debt has no cap: since only the thread's own run time counts,
  nothing but its own work inflates it.  However often anyone reads,
  walking costs at most that share of a CPU.
- **Urgent requests cut the sleep short.**  A privileged read or a
  write of 1 to `vm.fragmentation.refresh` (privileged; tests use it)
  wakes a walker that is sleeping off its debt, drops the debt and
  lets the walk finish unpaced.
- **Time-sharing.**  The thread is a time-sharing kernel thread
  (`KTHREAD_TS`), so even an unpaced walk leaves user threads the CPU.
- **No lock, no hot-path cost.**  The flags are read without the
  free-list lock: on a busy system the snapshot is approximate, but
  every free page counted lands in exactly one counted run, so the
  numbers always add up.  Pages in per-CPU caches count as free (they
  keep `PG_FREE`).  Allocation and free do nothing extra.

## Testing it: a module that fragments memory on purpose

Fragmentation does not happen on cue, so the tests make it
(`tests/modules/contig_tester/`, `tests/modules/t_contig.c`).  A
test-only kernel module, `contig_tester`, offers sysctl operations
under `kern.contig_test`:

- `fragment` = *P*: hold every even-numbered page of *P* percent of
  **each** free list, highest-numbered list first, and free the odd
  ones, so no free run among them is longer than a page.  The held
  pages are unowned: memory that can never move.  It allocates with
  `uvm_pagealloc_strat(..., UVM_PGA_STRAT_ONLY, list)` so that each
  list is fragmented; ordinary allocations fragment only the list they
  prefer, and the small DMA-capable lists would then absorb every
  request.  It stops short of twice the free target.
- `fragment_movable` = *P*: the same pattern, but the held pages are
  pages of an anonymous memory object, dirty and active, mapped in the
  kernel (a pageable `kernel_map` mapping) and each filled with a
  pattern derived from its offset: memory as a process would hold it,
  which the page daemon can page out where there is swap and
  relocation can move.
- `fill_movable` = *P*: take *P* percent of the free pages and hold
  them all as such movable pages, with no gaps.
- `starve` = 1: take every free page a process's allocation may have
  (down to the kernel reserve), until release.
- `squeeze` = *N*: starve, then make a waiting request of *N* pages
  while a kernel thread takes the first pages the page daemon frees,
  up to four times the request: the request finds no page to move
  pages to and must wait, against competition.
- `verify` = 1: read every held movable page through that mapping and
  count the pages whose pattern is wrong.  Reading faults relocated
  pages back in, so it checks contents and identity together.
- `alloc` = *N*: one contiguous request of *N* pages (negative: may
  wait), timed, freed at once; `hold` = *N*: the same, waiting, kept
  until release, so that later requests must look elsewhere.
- `sweep` = *N*: a waiting request for each run of *N* pages of
  physical memory in turn, freed at once: it relocates every movable
  page that stands in a run it can make.
- `straddle` = *N*: build a free run that begins below the point where
  the search of its segment starts and ends above it, and ask for
  exactly that run without waiting.
- `served` = *N*: set the conditions for a request that must wait and
  must then be served: take every free page as a page of an anonymous
  object, pick a run of them, make those pages movable and give them
  contents, and ask for that run while a thread takes the first pages
  the page daemon frees.  Nothing stands in the way but the want of
  memory.  `served2` does it with two requests at once, each for a run
  of its own; `served_same` has both ask for the same run, each giving
  it back at once.  The competing thread stops before a run is given
  back and reports how many pages of a run it took.
- `profile` = 1: what each page would cost to free -- nothing (free),
  dropping a clean file page, moving it, or it cannot be freed -- and,
  for aligned blocks of nine sizes, the costliest page in each.
- `census` = *N*: read without locks, what memory holds (free,
  movable, unowned, wired, loaned, busy, not queued) and, for each run
  of *N* pages, the first kind in it that cannot move; *N* = 1 shows
  where the unowned pages of the largest segment lie.
- `drain` = 1: one round of `pool_drain` over the pools, as the page
  daemon's drain thread does them one at a time, reporting the pool
  page count before and after; as the
  [pools section](UVM-internals#pools-why-their-memory-comes-back-slowly)
  explains, a first round frees little.
- `release` = 1: free the held and the kept pages;
- `result`: what the last operation did.

**What each case proves:**

| Case | Proves |
|---|---|
| `report` | `vm.fragmentation.stats` adds up exactly: the free-page count lies within the bounds the run histogram allows, the longest run is no longer than the free pages |
| `counters` | requests are counted |
| `fragmented` | prints a baseline: requests of growing size, waiting and not, with half of each free list held by unmovable pages |
| `straddle` | the search finds a free run that reaches across its starting point (2, 16 and 256 pages), without waiting |
| `relocate` | with 90% of each free list held by movable pages, waiting requests of 2 to 1024 pages succeed; a sweep of 16-page runs relocates at least a quarter of the pages held; every page keeps its contents |
| `relocate_anon` | a process's anonymous memory, placed in the gaps between the held pages and checked and rewritten in a loop while a sweep runs, never reads a wrong value, and the sweep relocates at least an eighth of it |
| `relocate_file` | a file's pages, written through a shared mapping and synced, read back unchanged after a sweep that relocated at least an eighth of them |
| `relocate_served` | a waiting request for a run of 64 pages finds memory short (the case fails if that never happens) and is served all the same, and every page of the run is found elsewhere with every word of its contents |
| `relocate_served_two` | the same with two requests at once, each for a run of its own |
| `relocate_served_same` | two requests for the same run, which each give back at once: both are served, neither losing to what the other has gathered of it |
| `relocate_wait` | with a file's clean pages for the page daemon to free, 10% of free memory held as movable pages, every other free page taken and a thread competing for what the daemon frees, a waiting request of 256 pages either succeeds or fails with `ENOMEM` -- both are accepted, since which happens depends on where the movable pages lie and how the page daemon gets on -- and in neither case hangs or costs a page its contents |
| `unmovable` | with every free list fragmented by unowned pages (`fragment` 100), a waiting request of 4096 pages succeeds or fails without the aggressive loop running: the cause-driven loop gives up instead of taking the system's free memory |

The sweeps ask for runs of 16 pages, which most of the time hold no
unmovable page ([above](#what-relocation-cannot-do)).  In the served
cases, a round in which the competing thread took pages of the run is
void and repeated (twice at most): a page it takes never moves, so the
request would be right to fail.  That happens when a request frees
pages it had emptied, on giving way or on giving a run up before it
was short of memory ([above](#what-is-not-isolated-while-a-run-is-cleared)).
The relocation cases skip where `vm.contig.relocate` is absent
or off.  At securelevel 1 modules cannot be loaded after boot, so on
such a system the tester is listed in `/etc/modules.conf` to load at
boot, and the tests use a tester that is already loaded.

## Looking at it on a live system

> - `vmstat -F`: per segment, its free list, pages, free pages,
>   longest free run and free runs by length; under it, the requests
>   by size class (`vm.contig.stats`).
> - `vmstat -e | grep 'uvm contig'`: requests, paths, pages relocated
>   by kind, refusals by reason, failures, latency.
> - `ps -o wchan` / `top`: a contiguous request waiting for memory
>   shows `pglcontig`, one pausing to search again for pages in use
>   `pglretry`, for another request's pages `pglother`, and for its
>   turn to search `pglturn`; the pool drain wait is `pooldrall`.
> - `sysctl vm.contig.relocate`: whether pages are relocated (read-only
>   off where the port has not declared its pmap fit).
> - `sysctl vm.fragmentation`: the snapshot's age and the tunables;
>   as root, `sysctl -w vm.fragmentation.refresh=1` for a fresh walk.
> - `dtrace -n 'sdt:uvm:contig:done { @[arg1] = quantize(arg2); }'`:
>   latency in microseconds by path.
