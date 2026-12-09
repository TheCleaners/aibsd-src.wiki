# Contiguous physical memory

*Part III of the [system development guide](Home).  Builds on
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
an interrupt or soft interrupt).  It rounds the alignment up to a page
and refuses a boundary smaller than the request.  The pages it returns
are unowned and not busy (`PG_CLEAN` only), linked through
`pageq.queue` on the caller's list, and go back with
`uvm_pglistfree`.

**Two paths.**  A request goes to the **contiguous path** when it asks
for fewer segments than pages (`nsegs < num`), for an alignment other
than a page, or for a boundary; otherwise to the **simple path**, which
collects free pages one by one within `[low, high)`.  One page with
default constraints therefore never reaches the contiguous allocator.

**The contiguous path tries three methods in order**:

1. the **free-run search**, for every request;
2. **relocation**: make a run by moving the pages in the way, for
   requests that may wait, when `vm.contig.relocate` is on;
3. the **aggressive loop**: collect free pages until a run turns up,
   for requests that may wait, when `vm.contig.aggressive` is on.

A request that may not wait gets free runs only.

**Both paths** first pause the per-CPU free page caches
(`uvm_pgflcache_pause()`: a high-priority cross-call to every CPU that
spills their cached pages to the buckets), so that every free page is
on the global lists, and resume them at the end of the request, after
whichever methods it needed.  Both search with every bucket lock held
(`uvm_pgfl_lock()`), which stops page allocation and free in the whole
system while they search.  If free memory is at or below the two
reserves together, they skip the search and treat it as failed; the
contiguous path still answers `EINVAL` when no segment covers the
requested range, which no waiting would cure.

**The start hint.**  Both searches go segment by segment, free list by
free list in priority order, each segment from a **start hint**: just
after the place the last allocation from that segment ended
(`uvm_physseg_get_start_hint`).  The search runs from the hint to the
end of the segment, then wraps around to the segment's start for a
second pass.  In the free-run search the second pass tries every
candidate that *starts* below the hint, including runs that reach
across it.

**The free-run search** (`uvm_pglistalloc_c_ps`) looks at the
`vm_page` array, not at the free lists: for each candidate start
(aligned, not crossing the boundary) it checks the run's pages from
the end backwards for `PG_FREE`; at a page that is not free it jumps
past it, and the pages it has already seen free at the start of the
next candidate are not checked again (a signed count: a jump can go
beyond the run).  On memory with free and used pages finely mixed, the
search can read a large share of the segment's `vm_page` structures,
in the worst case every one, with every bucket lock held and
interrupts at `IPL_VM` blocked on the searching CPU.  The run found is
taken off the free lists page by page (`uvm_pglist_add`).

**The simple path** (`uvm_pglistalloc_simple`) takes free pages in
address order from the hint, wherever they are.  When it finds too few
and the caller may wait, it kicks the page daemon, waits (`uvm_wait`)
and tries again, without limit.

## Relocation: making a run

When no free run fits, a request that may wait has a run made for it:
UVM looks for a run in which every page is either free or could be
moved, takes the free ones, and moves the contents and identities of
the others elsewhere (`uvm_pglistalloc_contig_relocate`,
`sys/uvm/uvm_pglist.c`; `uvm_page_relocate`, `sys/uvm/uvm_relocate.c`).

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
5. **Allocate the new page** with `uvm_pagealloc()`; none:
   `UVM_RELOC_NOMEM`.  Nothing here sleeps for memory.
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
10. **Queue the new page inactive**: its mappings are gone, so whoever
    uses it next faults and activates it, and a page nobody uses is
    not made to look recently used by having been moved.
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

### The pmap must have finished when `pmap_page_protect` returns

The copy follows the unmap at once.  If another CPU could still write
through a stale TLB entry after `pmap_page_protect(pg, VM_PROT_NONE)`
returned, the write would land in the old page after the copy and be
lost.  So relocation needs every CPU's translation gone by the time
the call returns.  `uvm_page_relocate_safe` records whether the port
promises this; where it does not, `uvm_page_relocate` refuses every
page and `vm.contig.relocate` is off and read-only.  It is false under
`MULTIPROCESSOR` with `PMAP_TLB_NEED_SHOOTDOWN`: the common pmap
(`sys/uvm/pmap/`) there invalidates the local TLB and only marks the
pmap for a later shootdown, sent by `pmap_update` without waiting for
the other CPUs.  Port by port, see
[the pmap chapter](Page-tables-TLBs-and-memory-types#what-pmap_page_protect-promises).

### Finding the run

`uvm_pglistalloc_contig_relocate` holds the contig lock
(`uvm_pglistalloc_contig_lock`, shared with the aggressive loop) and
goes through the segments, free list by free list, each from its
start (no hint), with no free-list lock held while it looks:

- **An unlocked look** (`uvm_contig_page_hint`) says whether a page
  could be part of a run: free, or with a kind, not busy, released,
  in pageout or already held (`PG_PGLCA`), not wired or loaned, and
  queued.  It is a hint only: the real checks come when the page is
  taken.
- **Candidates** (`uvm_contig_relocate_ps`) are aligned and do not
  cross the boundary.  Each is looked at from its end; a page that
  fails the hint rules out every candidate containing it, so the scan
  resumes after that page.  The scan yields the CPU
  (`preempt_point`) every 65,536 pages looked at.
- **Taking a candidate** (`uvm_contig_take`): first, under all bucket
  locks, the run's free pages are taken off the free lists and marked
  `PG_PGLCA` -- so the replacement pages allocated next cannot come
  from inside the run.  Then each other page is relocated in turn.  A
  page reported free since the look is taken from the free list if it
  still is (up to three tries; a page that keeps changing is counted
  busy).  When every page is held, the run goes to the caller in
  order.
- **A page that will not move ends the candidate**: the refusal is
  counted by reason, the pages held so far are freed (pages already
  relocated stay in their new places; their old frames go back to the
  free lists), and the scan resumes after the refusing page.
- **No memory ends the search**: a page that could not be relocated
  for want of a free page means no other candidate will do better.

### The aggressive loop

When relocation fails, or is off, a request that may wait runs
`uvm_pglistalloc_contig_aggressive()`:

1. Allocate one page with `uvm_pagealloc()` (sleeping in `uvm_wait`
   when none is free), mark it `PG_PGLCA` and keep it on a private
   list.
2. If the page lies in `[low, high)`, look backwards and forwards from
   it, in steps of the alignment and within the boundary, for a run of
   marked pages long enough.
3. Found: move the run to the caller's list.  Not found: go to 1.
4. At the end, free every other page the loop took.

Its properties, which the next steps of the work replace:

- **It is unbounded while swap has room.**  It runs as long as
  `uvm_reclaimable()` is true, which is always the case while swap is
  not full; nothing else stops it.
- **It allocates with the normal strategy whatever range was asked.**
  `uvm_pagealloc()` takes the default list first, so a request for
  memory below a limit collects all the memory above the limit before
  it reaches a page it can use; the pages outside the range are kept
  until the loop ends.
- **It keeps the per-CPU caches drained while it sleeps**: the pause
  covers the whole request.
- **One loop runs at a time** (the contig lock).
- **It cannot move a page**: it only collects pages that happen to come
  free, so against memory held by pages that stay put it takes all
  free memory, drives the page daemon to evict the page cache, and
  still fails, after more than a second.

## What relocation cannot do

Relocation moves only what the page daemon could reclaim.
**Unowned kernel pages never move**: kmem and pool pages, page tables,
`uvm_km_alloc`'s wired memory, DMA buffers.  And whatever owns many
pages allocates kernel memory of its own among them as it grows: an
object's radix tree takes nodes from kmem as pages are inserted
([UVM internals](UVM-internals#an-objects-own-bookkeeping)), amaps take
anons from their pool cache (`anonpl`), pool caches take group
structures (`pcgnormal`), and each of these pools takes a page from
the free lists, wherever the next free page happens to be.  The
unmovable pages are thus scattered through memory in step with its
use.

The consequence is a matter of run length.  A run of a few pages
rarely contains one of them; a run of a thousand pages almost always
does.  After a workload that filled most of memory, about nine in ten
runs of 16 pages could be made by relocation, but fewer than one in
ten runs of 1024 pages contained no unmovable page.  The fraction of
large runs that can be made falls as memory is used, and does not
come back when that memory is freed, because the pool pages stay
where they were allocated.  Small runs stay available.

That is why the next step is to **group unmovable allocations away
from movable ones**: if kernel pages come from their own regions,
large runs elsewhere stay movable
([Roadmap K14](Roadmap#phase-3--developer-platform-and-buses)).

## Measuring it

**Event counters** (`vmstat -e`, group "uvm contig"), aggregates
readable by anyone:

| Counter | Counts |
|---|---|
| requests | contiguous requests |
| free run found | served by the free-run search |
| relocation succeeded | served by relocation |
| anon pages relocated, anonymous object pages relocated, file pages relocated | pages moved to make runs, by kind |
| relocation runs abandoned | candidates given up because a page would not move |
| relocation refused: owner locked, page busy, page wired or loaned, no memory, page not movable | why: one count per abandoned candidate, for the page that ended it |
| aggressive loop runs | requests that fell through to the aggressive loop |
| aggressive loop succeeded | served by the aggressive loop |
| aggressive loop pages taken | pages the loop allocated while searching: the pressure it put on the system |
| failed | requests that got no run |
| failed, could not wait | of those, requests that may not wait, which get free runs only |
| latency under 1 ms, 10 ms, 100 ms, 1 s; 1 s or more | every request, failed ones included |

Latency runs from the cache drain to the answer, sleeps for memory
included.  **SDT probes** for dtrace carry each request and its
outcome: `sdt:uvm:contig:request` (pages, alignment and boundary in
pages, waitok) and `sdt:uvm:contig:done` (error, path -- 1 free run,
2 aggressive loop, 3 relocation -- and microseconds).
Probe arguments are one machine word, so sizes go in pages and times
in microseconds, which fit on 32-bit ports too.

**`vm.contig`** switches the two methods that act for waiting
requests, for measurement; both default to on:
`vm.contig.relocate` (read-only and off where the pmap does not
promise what relocation needs) and `vm.contig.aggressive`.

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
- `census` = *N*: read without locks, what memory holds (free,
  movable, unowned, wired, loaned, busy, not queued) and, for each run
  of *N* pages, the first kind in it that cannot move; *N* = 1 shows
  where the unowned pages of the largest segment lie.
- `drain` = 1: have every pool give back its idle pages once, as the
  page daemon does when memory is short, and report the pool page
  count before and after.
- `release` = 1: free the held and the kept pages;
- `result`: what the last operation did.

**What each case proves:**

| Case | Proves |
|---|---|
| `report` | `vm.fragmentation.stats` adds up exactly: the free-page count lies within the bounds the run histogram allows, the longest run is no longer than the free pages |
| `counters` | requests are counted |
| `fragmented` | prints a baseline: requests of growing size, waiting and not, with half of each free list held by unmovable pages |
| `straddle` | the free-run search finds a run that reaches across its starting point (2, 16 and 256 pages) |
| `relocate` | with 90% of each free list held by movable pages, waiting requests of 2 to 1024 pages succeed; a sweep of 16-page runs relocates at least a quarter of the pages held; every page keeps its contents |
| `relocate_anon` | a process's anonymous memory, placed in the gaps between the held pages and checked and rewritten in a loop while a sweep runs, never reads a wrong value, and the sweep relocates at least an eighth of it |
| `relocate_file` | a file's pages, written through a shared mapping and synced, read back unchanged after a sweep that relocated at least an eighth of them |

The sweeps ask for runs of 16 pages, which most of the time hold no
unmovable page ([above](#what-relocation-cannot-do)); they turn the
aggressive loop off, so a run is either made by relocation or not at
all.  The relocation cases skip where `vm.contig.relocate` is absent
or off.  At securelevel 1 modules cannot be loaded after boot, so on
such a system the tester is listed in `/etc/modules.conf` to load at
boot, and the tests use a tester that is already loaded.

## Looking at it on a live system

> - `vmstat -F`: per segment, its free list, pages, free pages,
>   longest free run and free runs by length.
> - `vmstat -e | grep 'uvm contig'`: requests, paths, pages relocated
>   by kind, refusals by reason, failures, latency.
> - `sysctl vm.contig`: whether relocation and the aggressive loop are
>   on.
> - `sysctl vm.fragmentation`: the snapshot's age and the tunables;
>   as root, `sysctl -w vm.fragmentation.refresh=1` for a fresh walk.
> - `dtrace -n 'sdt:uvm:contig:done { @[arg1] = quantize(arg2); }'`:
>   latency in microseconds by path.
