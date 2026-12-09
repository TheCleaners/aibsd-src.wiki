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

**Both paths** first pause the per-CPU free page caches
(`uvm_pgflcache_pause()`: a high-priority cross-call to every CPU that
spills their cached pages to the buckets), so that every free page is
on the global lists, and resume them at the end.  Both then take every
bucket lock (`uvm_pgfl_lock()`), which stops page allocation and free
in the whole system while they search; if free memory is at or below
the two reserves together they skip the search and treat it as
failed.  Both search
segment by segment, free list by free list in priority order, each
segment from a **start hint**: just after the place the last
allocation from that segment ended (`uvm_physseg_get_start_hint`).
The search runs from the hint to the end of the segment, then wraps
around to the segment's start and runs up to the hint.

**The free-run search** (`uvm_pglistalloc_c_ps`) looks at the
`vm_page` array, not at the free lists: for each candidate start
(aligned, not crossing the boundary) it checks the run's pages from
the end backwards for `PG_FREE`; at a page that is not free it jumps
past it, remembering how many pages it already knows to be free.  On
memory with free and used pages finely mixed, the search can read a
large share of the segment's `vm_page` structures, in the worst case
every one, with every bucket lock held and interrupts at `IPL_VM`
blocked on the searching CPU.  The run found is taken off the free
lists page by page (`uvm_pglist_add`).

**The simple path** (`uvm_pglistalloc_simple`) takes free pages in
address order from the hint, wherever they are.  When it finds too few
and the caller may wait, it kicks the page daemon, waits (`uvm_wait`)
and tries again, without limit.

**The aggressive loop.**  When the free-run search fails and the
caller may wait, the contiguous path runs
`uvm_pglistalloc_contig_aggressive()`:

1. Allocate one page with `uvm_pagealloc()` (sleeping in `uvm_wait`
   when none is free), mark it `PG_PGLCA` and keep it on a private
   list.
2. If the page lies in `[low, high)`, look backwards and forwards from
   it, in steps of the alignment and within the boundary, for a run of
   marked pages long enough.
3. Found: move the run to the caller's list.  Not found: go to 1.
4. At the end, free every other page the loop took.

Properties of this loop as the code has it, which are what page
relocation and the steps after it change:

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
- **One loop runs at a time** (`uvm_pglistalloc_contig_lock`).
- **It cannot move a page.**  A run is only ever found, never made.
  One page that stays put (wired kernel memory, a pool page, a radix
  tree node, a driver's DMA buffer) spoils every run that crosses it,
  and the loop can only collect pages that happen to come free.
  Against memory fragmented by pinned pages it takes all free memory,
  drives the page daemon to evict the page cache, and still fails,
  after more than a second.

Page relocation, which moves an in-use page so that a run can be
emptied, is the next step
([Roadmap K14](Roadmap#phase-3--developer-platform-and-buses)).

## Measuring it

**Event counters** (`vmstat -e`, group "uvm contig"), aggregates
readable by anyone:

| Counter | Counts |
|---|---|
| requests | contiguous requests |
| free run found | served by the free-run search |
| aggressive loop runs | requests that fell through to the aggressive loop |
| aggressive loop succeeded | served by the aggressive loop |
| aggressive loop pages taken | pages the loop allocated while searching: the pressure it put on the system |
| failed | requests that got no run |
| latency under 1 ms, 10 ms, 100 ms, 1 s; 1 s or more | every request, failed ones included |

Latency runs from the cache drain to the answer, sleeps for memory
included.  **SDT probes** for dtrace carry each request and its
outcome: `sdt:uvm:contig:request` (pages, alignment and boundary in
pages, waitok) and `sdt:uvm:contig:done` (error, path, microseconds).
Probe arguments are one machine word, so sizes go in pages and times
in microseconds, which fit on 32-bit ports too.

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
  pages of an anonymous memory object, dirty and active, mapped
  nowhere: memory as a process would hold it, which the page daemon
  can page out where there is swap and which page relocation could
  move.
- `alloc` = *N*: one contiguous request of *N* pages (negative: may
  wait), timed;
- `release` = 1: free the held pages;
- `result`: what the last operation did (`ok <ns>`, `<errno> <ns>`, or
  what `fragment` held).

t_contig checks that `vm.fragmentation.stats` adds up exactly (the
free-page count lies within the bounds the run histogram allows, and
the longest run is no longer than the free pages), that requests are
counted, and prints a baseline: requests of growing size, waiting and
not, with half of each free list fragmented.  At securelevel 1 modules
cannot be loaded after boot, so on such a system the tester is listed
in `/etc/modules.conf` to load at boot, and the test uses a tester
that is already loaded.

## Looking at it on a live system

> - `vmstat -F`: per segment, its free list, pages, free pages,
>   longest free run and free runs by length.
> - `vmstat -e | grep 'uvm contig'`: requests, paths, failures,
>   latency.
> - `sysctl vm.fragmentation`: the snapshot's age and the tunables;
>   as root, `sysctl -w vm.fragmentation.refresh=1` for a fresh walk.
> - `dtrace -n 'sdt:uvm:contig:done { @[arg1] = quantize(arg2); }'`:
>   latency in microseconds by path.
