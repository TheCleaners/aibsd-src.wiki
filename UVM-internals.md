*Part B4, chapter 2 (The kernel: memory) · previous: [Virtual memory, from the ground up](Virtual-memory) · [contents](Home) · next: [Page tables, TLBs and memory types](Page-tables-TLBs-and-memory-types)*

# UVM internals: pages, owners, free lists and queues

*Builds on
[Virtual memory, from the ground up](Virtual-memory); the physical-run
allocator has [its own chapter](Contiguous-physical-memory).*

[Virtual memory](Virtual-memory) explains what UVM's structures are
for.  This chapter explains how they work at the level of one physical
page: who owns it, which lock guards which field, how code that starts
from a physical address finds the owner safely, the three ways to hold
a page, how dirtiness is tracked, how the free lists, the per-CPU
caches and the page daemon's queues are built, and which of the rules
are written down nowhere but in the code.  Every statement points to
the file in `sys/uvm/` that implements it.

## A page and its identity

Every page of managed RAM has a `struct vm_page` (`uvm_page.h`), in
one array per physical segment, set up at boot (`uvm_page_init`).
`PHYS_TO_VM_PAGE(pa)` and `VM_PAGE_TO_PHYS(pg)` convert.  The fields
and their locks, as the header marks them:

| Field | Lock | Meaning |
|---|---|---|
| `uobject`, `offset` | owner + interlock | the object and byte offset the page belongs to |
| `uanon` | owner + interlock | the anon the page belongs to (or is loaned to) |
| `flags` (`PG_*`) | owner | contents and ownership state; `PG_FREE` also needs the free-list lock |
| `pqflags` (`PQ_*`) | interlock | the page daemon's queue state and intents; `PQ_WANTED` |
| `wire_count`, `loan_count` | owner + interlock to change, either to read | holds, below |
| `pageq` | free-list lock, or whoever holds the page | a free list's link, or a private list (a `uvm_pglistalloc` result) |
| `pdqueue` | the page daemon policy's lock | the active or inactive queue link |
| `interlock` | -- | a spin mutex per page that guards identity |
| `phys_addr` | stable | the address; its low 10 bits cache the page's free list (5 bits) and bucket |

"Owner + interlock" means: changing the field needs both the owner's
lock held for writing and the page's interlock; reading it needs
either.  That one rule is what makes everything else in this chapter
safe.

**Four identities.**  A page is exactly one of:

- **free**: `PG_FREE` set, on a free list or in a per-CPU cache, no
  owner (with `DEBUG`, `uobject` and `uanon` are poisoned with
  `0xdeadbeef` so a use after free stands out);
- **an object's page**: `uobject` set, the page in the object's radix
  tree `uo_pages` at `offset >> PAGE_SHIFT`, `PG_TABLED` set;
- **an anon's page**: `uanon` set, `uobject` NULL, `PG_ANON` set, and
  `anon->an_page` pointing back;
- **unowned**: `uobject == uanon == NULL` and not free.  It belongs to
  whoever allocated it: wired kernel memory (`uvm_km_alloc` without
  `UVM_KMF_PAGEABLE`), pool pages, page-table pages, the pages of a
  `uvm_pglistalloc` list.  UVM keeps no record of who that is.

**Which kind of owner** is in the flags: `PG_STAT` = `PG_ANON |
PG_AOBJ | PG_FILE` (an anon, an anonymous object, a vnode).
`PG_SWAPBACKED` = `PG_ANON | PG_AOBJ`.  The allocator sets the kind
when it gives the page an owner (`uvm_pagealloc_strat`), and the kind
decides which per-CPU counters count the page.  Those counters split
each kind by dirtiness: `CPU_COUNT_ANONCLEAN/ANONDIRTY/ANONUNKNOWN`
(anons and anonymous objects together) and
`CPU_COUNT_FILECLEAN/FILEDIRTY/FILEUNKNOWN`, plus `EXECPAGES` for
pages of executables.  They move in `uvm_pageinsert_object` and
`uvm_pageremove_object`, when an anon gets or loses a page
(`uvm_pagealloc_strat`, `uvm_pagefree`), and on every status change
(`uvm_pagemarkdirty`).  `vmstat -s` prints them ("anon pages dirty",
"file pages possibly dirty" ...).

**A vnode's pages hold the vnode.**  Inserting the first page into a
vnode's object sets `VI_PAGES` and takes a hold on the vnode
(`vholdl`); removing the last page drops it.  A vnode with resident
pages is never recycled under them.

### Owners and their locks

- **An object** is locked by `uobj->vmobjlock`, a reader-writer lock
  that is a separate, reference-counted object (`rw_obj_alloc`,
  `rw_obj_hold`, `rw_obj_free`).  Objects can share one lock
  (`uvm_obj_setlock`): tmpfs gives a vnode the lock of the anonymous
  object behind it, so its pages, found through either, are guarded
  by one lock.
- **An anon** is locked by `an_lock`, which is the lock of the amap it
  lives in (`amap->am_lock`, also from `rw_obj_alloc`).  `amap_copy`
  makes the new amap share the old one's lock, so every amap
  descended by copying from one (a process and its forked children)
  shares a single lock, and anons shared between them are guarded by
  it whichever amap they are reached from.
- **Unowned pages** have no lock: whoever allocated the page
  serialises its own use.

The reference count on the lock object is what lets code hold on to
"the owner's lock" while the owner itself goes away.

### Starting from a physical page

Most code reaches a page from its owner: a fault looks up the amap or
the object with its lock held.  Some code starts from the page and
must find the owner: the page daemon picking a victim, the loan
machinery returning a page, anything that walks physical memory.  The
lock order is owner before interlock, so it cannot simply take the
owner's lock while holding the interlock.  The procedure,
`uvmpd_trylockowner()` in `uvm_pdaemon.c`:

1. Take `pg->interlock`.  Now `uobject` and `uanon` cannot change.
2. Read the owner's lock pointer (`uvmpd_page_owner_lock`).  No owner
   (or the `DEBUG` poison): the page is free or in flux; give up.
3. Try the lock (`rw_tryenter(..., RW_WRITER)`).  Success: done.
4. Otherwise take a reference on the lock object (`rw_obj_hold`), so
   it cannot be freed, drop the interlock and block on the lock.
5. Take the interlock again and re-read the owner's lock.  If it is
   no longer the lock now held, the page changed owners while the
   caller slept: release it and give up.
6. Drop the reference.

With the owner's write lock held the page's identity is stable: no one
else can free it, insert it, or move it to another owner.  The
procedure also finishes an orphaned loan (below): a page with an anon
but no object and no `PG_ANON` becomes the anon's.

**Owners that are not UVM's.**  `uobject` and `uanon` do not always
mean what UVM means by them.  The x86 pmap keeps each pmap's
page-table pages in objects of its own (`pm_obj[]`, with the pager
`pmap_pager`), all sharing a lock (`pm_dummy_lock`) that protects
nothing, and it reuses a page-table page's `uanon` field to record the
range of entries in use.  Such pages have no `PG_STAT` kind (their
objects are neither vnodes nor anonymous objects) and are never put on
a paging queue.  So code that starts from an arbitrary physical page
must first ask whether the page is one the page daemon would meet --
a kind and queued, read under the interlock -- before it takes the
owner's lock or follows `uanon`.  The page daemon gets this for free,
since it only starts from its queues; page relocation checks it
explicitly ([Contiguous physical memory](Contiguous-physical-memory#moving-one-page-uvm_page_relocate)).

## Holding a page: busy, wired, loaned

Three mechanisms keep a page in place, and they promise different
things.

**Busy** (`PG_BUSY`) is a long-term lock on the page's contents and
identity, held across sleeps, typically for I/O.  It may only be set
with the owner's lock held for writing.  Anyone else who needs the
page sets `PQ_WANTED` and sleeps (`uvm_pagewait`, which drops the
owner's lock and sleeps on the interlock); whoever clears `PG_BUSY`
wakes them (`uvm_page_unbusy`, `uvm_pagewakeup`).  Two flags ride on
busy: `PG_RELEASED` asks the holder to free the page when it unbusies
it, and `PG_PAGEOUT` marks a page the page daemon is writing to swap,
which becomes `PG_RELEASED` when the write completes.  Every page
`uvm_pagealloc` hands out is busy (`PG_BUSY | PG_CLEAN | PG_FAKE`).  A
busy page is skipped by the page daemon and must not be freed or
moved by anyone but the holder.

**A page on its way to swap has no readable contents.**  The page
daemon keeps a page busy (`PG_PAGEOUT`) for the whole of its write to
swap, and with swap encryption (`vm.swap_encrypt`, on unless the kernel
has `VMSWAP_DEFAULT_PLAINTEXT`) the write encrypts the page **in place**,
in the page's own memory, before the I/O starts
(`uvm_swap_encrypt_pages()`, `sys/uvm/uvm_swap.c`).  Until the write is
done and the page freed, its contents are ciphertext.  So code that
wants a page's data -- a test comparing contents, a relocation check --
looks only at pages that are not busy, and gets any other through its
object (`pgo_get`), which waits for the write and reads the page back
from swap.  `tests/modules/contig_tester` does so when the page daemon
has written relocated pages out before the tester compares them.

**Wired** (`wire_count > 0`) keeps the page in RAM and off the paging
queues: `uvm_pagewire` dequeues the page on its first wiring and
counts it in `uvmexp.wired`; `uvm_pageunwire` activates it again when
the count drops to zero.  Faults wire pages for `mlock(2)`,
`uvm_vslock` (physio) and wired map entries (`uvm_fault_wire`);
`uvm_obj_wirepages` wires an object's pages for drivers.  A wired page
keeps its owner, its contents can change, and its physical frame
cannot be taken: nothing that relies on the page daemon's queues will
see it.  Wired kernel memory is a different thing: `uvm_km_alloc`'s
wired pages are unowned, their `wire_count` stays 0, and they are kept
simply by never being put on a queue.

**Loaned** (`loan_count > 0`) lends a page without copying it
(`uvm_loan.c`), in three directions: an object's page to the kernel
(O->K, e.g. an mbuf), an anon's page to the kernel (A->K), and an
object's page to an anon (O->A).  A page can be loaned to an anon and
to the kernel at once.  The rules:

- Changing `loan_count` needs the owner's lock and the interlock.
- Lending makes every mapping read-only (`pmap_page_protect(pg,
  VM_PROT_READ)`); a write fault on a loaned page breaks the loan
  rather than writing.
- A wired page is never loaned (`uvm_loanpage` returns `EBUSY`).
- The loaned page stays on the paging queues (`uvm_loanpage`
  activates it); it is not wired.
- An O->A page has both `uobject` and `uanon` but no `PG_ANON`: the
  object owns it.
- When an owner frees a loaned page, `uvm_pagefree` does not free it:
  the owner lets go (the page becomes an **orphan**) and the
  borrowers keep it.  The last `uvm_unloan` frees an orphan, or turns
  an anon's loan into ownership.

**Breaking a loan** means giving the owner a private copy.
`uvm_loanbreak` (an object's page): allocate a page, copy, remove
every mapping of the old page, and put the new one in the old one's
place with `uvm_pagereplace`.  `uvm_loanbreak_anon` does the same for
an anon's page.  Either way the borrower keeps the old frame and the
owner continues on the new one.

| | Contents | Identity | Frame | Page daemon |
|---|---|---|---|---|
| busy | owned by the holder | stable | stable while busy | skips it |
| wired | may change | stable | stable | never sees it |
| loaned | read-only everywhere | the owner may disown it | stays with the borrowers | may choose it; freeing it orphans it |

Page relocation, which moves a page's contents and identity to another
frame to make contiguous runs, moves exactly the pages that none of
these hold and the page daemon could reclaim
([Contiguous physical memory](Contiguous-physical-memory#relocation-making-a-run));
it is stricter than the page daemon about loans and refuses them.

## The other flags

- `PG_FAKE`: allocated but not yet filled.  A pager must not trust the
  contents; a reader must fill it before clearing the flag.
- `PG_CLEAN`, `PG_DIRTY`: the dirtiness status, below.
- `PG_RDONLY`: map read-only even when writing is allowed.  genfs sets
  it on pages over holes in a file, so that the first write faults and
  allocates the blocks.  NFS sets it on pages read while the node has
  no unwritten changes (`NMODIFIED` clear), and with the
  write-protection at an unstable write, so a page waiting for a
  COMMIT always carries it; every write clears it under the object's
  write lock.  So a page that carries it needs no change on a read
  fault (below).
- `PG_TABLED`: the page is in its object's radix tree.
- `PG_FREE`: on a free list or in a per-CPU free page cache.  For a
  page on a global list it is set and cleared under the bucket's lock;
  the per-CPU caches change it without that lock.  So
  `uvm_pglistalloc` pauses the caches and then reads `PG_FREE` under
  all bucket locks.
- `PG_PAGER1`: one bit for the pager: NFS uses it as `PG_NEEDCOMMIT`
  (written but not committed), LFS as `PG_DELWRI` (delayed write).
- `PG_PGLCA`: marks the pages the aggressive contiguous loop holds
  ([Contiguous physical memory](Contiguous-physical-memory)).
- `PG_MARKER`: a dummy page used as a cursor on a queue (the page
  daemon's scan marker).
- `PG_READAHEAD`: declared and cleared on the first use under
  `READAHEAD_STATS`, but nothing in the tree sets it.

## Dirtiness has three values

A page is **clean** (`PG_CLEAN`: same as its backing store), **dirty**
(`PG_DIRTY`: must be written back before it is dropped), or
**unknown** (neither flag): "ask the pmap".  The values equal the flag
bits (`UVM_PAGE_STATUS_UNKNOWN` 0, `CLEAN` = `PG_CLEAN`, `DIRTY` =
`PG_DIRTY`; `uvm_page_status.c`).

The invariant that makes this work: **a clean page has no writable
mapping.**  `uvm_pagereadonly_p` maps a clean page read-only, so the
first write to it faults, and the fault path changes the status before
it maps the page writable.  An unknown page may be mapped writable;
the hardware's modified bit, which the pmap keeps per page, holds the
truth.

- `uvm_pagegetdirty(pg)` returns the status; it needs the owner's
  lock.
- `uvm_pagemarkdirty(pg, status)` sets it, with the owner's write lock.
  Setting **unknown** first clears the pmap's modified bit
  (`pmap_clear_modify`), so that from then on the bit records writes
  made after this point.  On an object page it also keeps the radix
  tree's **dirty tag** (`UVM_PAGE_DIRTY_TAG`) set exactly when the page
  is not clean, and the first non-clean page of a clean object calls
  `pgo_markdirty` (for a vnode: onto the syncer's work list).  It
  moves the page between the per-CPU counters.
- `uvm_pagecheckdirty(pg, protected)` folds the modified bit in and
  reports whether the page was modified: a writeback calls it after
  write-protecting the page (`protected`: the page becomes clean) or
  without (the page becomes unknown, the bit cleared).
- Typical transitions: a write fault on a clean file page marks it
  unknown in `genfs_getpages` and maps it writable; writeback
  (`genfs_do_putpages`) write-protects it and checks, ending clean; the
  page daemon, before it frees a swap-backed page, removes every
  mapping and resolves unknown to dirty or clean from the modified
  bit.  Anon pages are allocated clean and are dirty once written;
  zero-filled pages are dirty at once.

**The dirty tag lets writeback skip clean pages.**  `genfs_putpages`
looks pages up by tag, so the tag and `PG_CLEAN` must agree at all
times; `uvm_pagegetdirty` asserts it.  `uvm_pagereplace` keeps both in
step when it swaps a page: it sets or clears the tag for the new page
if the two pages' `PG_CLEAN` differ, copies the old page's kind
(`PG_STAT`) to the new one, then counts the new page in and the old
one out with its own status, so the per-CPU counters stay exact.

## The free lists

```
 uvm.page_free[freelist]           one per free list, by priority
   .pgfl_buckets[bucket]           NUMA node, or CPU package group
      .pgb_colors[colour]          pfn & colormask
         -> vm_page -> vm_page ... (LIST via pageq.list)
```

**Free lists** sort memory by how valuable it is for special uses;
`VM_NFREELIST` and their meaning are machine-dependent, in the
port's `vmparam.h`, and lower numbers are allocated first.  amd64 has
six: lists for memory below 16 MiB, 1 GiB, 4 GiB, 64 GiB and 1 TiB,
the address limits of classes of DMA devices, and the default list for
the rest (`x86_freelists[]` in `x86/x86_machdep.c`).  A list whose
limit lies above the end of RAM is folded into the default list, so
on a machine with less than 64 GiB the default list is everything
above 4 GiB.  The boot code cuts each RAM region at the limits, so
each physical segment belongs to exactly one list.  An ordinary allocation tries the lists in order and
so takes the most valuable low memory last.

**Strategies** (`uvm_pagealloc_strat`): `UVM_PGA_STRAT_NORMAL` tries
every list in order; `UVM_PGA_STRAT_ONLY` takes from one list or
fails; `UVM_PGA_STRAT_FALLBACK` tries one list, then the rest in
order.  (`UVM_PGA_STRAT_NUMA` tries the CPU's own bucket on every list
first.)  `uvm_pagealloc()` is the normal strategy.

**Buckets.**  With more than one NUMA node (and node numbers below
`PGFL_MAX_BUCKETS`, 8), there is a bucket per node and each page goes
into its node's bucket.  Otherwise there is a bucket per CPU package
(halved until at most 8), and pages are striped across them by frame
number, `pfn / ncolors / 8 % nbuckets`, so as not to defeat the
memory controller's interleaving (`uvm_page_rebucket`,
`uvm_page_redim`).  Each CPU has a preferred bucket and tries it first.

**Colours.**  Within a bucket, pages are split by cache colour,
`pfn & colormask`.  Each CPU allocates colours in turn
(`ucpu->pgflcolor`, the next after the last one used), unless the
caller asks for the colour of an offset (`UVM_FLAG_COLORMATCH`).  The
offset argument of `uvm_pagealloc` means nothing to the colour without
that flag: to get a page of a given colour, pass the flag and an
offset of that colour (page relocation does this to give the
replacement page the old frame's colour).

**Locks.**  One spin mutex per bucket number, at `IPL_VM`
(`uvm_freelist_locks[]`), shared by the same bucket on all lists.
`uvm_pgfl_lock()` takes all of them, which stops every page allocation
and free in the system; `uvm_pglistalloc`'s simple path holds it for
its whole search, the contiguous path only to re-check and take a run
it has found without it
([Contiguous physical memory](Contiguous-physical-memory#searching-for-a-run)).  An empty bucket is skipped without taking its lock.

### The per-CPU free page cache

`uvm_pgflcache.c` puts a small cache in front of the buckets, per CPU,
free list and colour: at most 7 pages (`MAXPGS`), refilled 6 at a time
(`FILLPGS`).

- **Fill**: when an allocation takes a page from the CPU's *preferred*
  bucket, and that bucket is above the kernel reserve, it moves up to
  6 more pages of that colour into the cache under the lock it already
  holds.
- **Alloc**: the cache is tried first, for the exact list and colour.
- **Free**: a page whose bucket is the CPU's preferred one goes into the
  cache; a full colour slot spills to the bucket first.  Other pages go
  to their bucket.
- **Cached pages keep `PG_FREE`** but are not counted as free:
  neither the bucket's `pgb_nfree` nor `CPU_COUNT_FREEPAGES` (and so
  not `uvm_availmem()`) includes them.  `VM_PAGE_IS_FREE()` cannot tell
  a cached page from one on a list.
- **Pause and resume.**  `uvm_pgflcache_pause()` is a counting
  semaphore: the first pause sends a high-priority cross-call to every
  CPU, which spills all its cached pages to the buckets and disables
  its cache; the last `uvm_pgflcache_resume()` re-enables them.  Code
  that needs every free page on the global lists pauses:
  `uvm_pglistalloc` (both its paths) and re-bucketing
  (`uvm_page_redim`).
- The cache is not used at all when every CPU has a bucket of its own
  (`ncpu == uvm.bucketcount`, including uniprocessors), and starts
  only when `init` is about to run (`uvm_pgflcache_start`).

### Reserves and targets

| Value | Default | Meaning |
|---|---|---|
| `uvmexp.reserve_pagedaemon` | 1 page | only the page daemon may take it |
| `uvmexp.reserve_kernel` | 5 pages per CPU | only callers with `UVM_PGA_USERESERVE` |
| `uvmexp.freemin` | 0.5% of RAM, clamped to 128 KiB..1 MiB, times the number of CPUs | below it the page daemon must run |
| `uvmexp.freetarg` | 4/3 of `freemin` | what the page daemon works towards |

(`uvm_page_init`, `uvm_cpu_attach`, `uvmpd_tune`.)  Two rules are
easy to miss:

- **The reserves are checked per bucket.**  `uvm_pagealloc_pgb`
  refuses a bucket whose free count is at or below `reserve_kernel`
  unless the caller may use the reserve, and at or below
  `reserve_pagedaemon` unless the caller is the page daemon.  Kernel
  threads (`LW_SYSTEM`) get `UVM_PGA_USERESERVE` automatically.
  `uvm_pglistalloc` checks the global free count against the sum of
  both reserves.
- **A successful allocation never wakes the page daemon.**  It is
  woken when an allocation fails (`uvm_kick_pdaemon`), when someone
  waits for memory (`uvm_wait`), by vmem when kernel address space
  runs short, and once a second by the `uvm_scheduler` loop, which
  checks free memory against `freemin` and `freetarg`.

### Allocating and freeing a page

`uvm_pagealloc_strat()` at `IPL_VM`: per list in strategy order, the
CPU's cache for the colour, then each bucket from the preferred one,
each colour from the wanted one.  The page comes out `PG_BUSY |
PG_CLEAN | PG_FAKE`.  With an owner, it takes the interlock, sets
`uobject`/`offset` or `uanon`, sets the kind flag, counts the page,
and inserts it into the object's radix tree.  The radix-tree insert can
fail for lack of memory (below); the page is then freed and the
allocation returns NULL like any other failure.  `UVM_PGA_ZERO`
zeroes the page and marks an owned page dirty.

`uvm_pagefree()`, with the owner's write lock:

1. `PMAP_PAGE_FREE` lets the pmap restore machine state such as a
   cache mode.  The page must already be unmapped.
2. Remove the page from the object's radix tree, before any interlock
   is taken (freeing tree nodes takes other locks).
3. A loaned page is disowned instead of freed (above); if loans remain
   the function returns here.
4. Under the interlock: remove the identity (`uvm_pageremove_object`,
   or the anon's back pointer and counters), zero `wire_count`
   (counting it out of `uvmexp.wired`), wake `PQ_WANTED` waiters, and
   set a dequeue intent (`uvm_pagedequeue`).
5. Poison `uobject`/`uanon` under `DEBUG`.
6. Put the page into this CPU's cache if its bucket is the CPU's, or
   else onto its bucket's colour list, setting `flags = PG_FREE` under
   the bucket lock.

Note step 4: the page goes onto a free list while its dequeue may not
have happened yet (next section).

## The page daemon's queues are lazy

The page daemon's default policy (`uvm_pdpolicy_clock.c`) keeps an
**active** and an **inactive** queue, linked through `pdqueue`, under
one global lock.  Faults activate pages all the time; taking a global
lock each time would serialise every fault on the machine.  So a queue
change is not made, only **intended**:

- `uvm_pageactivate`, `uvm_pagedeactivate`, `uvm_pageenqueue` and
  `uvm_pagedequeue` (owner's lock and interlock held) write an intent
  into `pqflags`: `PQ_INTENT_A`, `_I`, `_E` or `_D`, plus
  `PQ_INTENT_SET`.  A later intent overwrites an earlier one.
- `uvm_pageunlock` (dropping the interlock) sees the intent, sets
  `PQ_INTENT_QUEUED` and puts the page on its CPU's pending array
  (`uvmpdpol_pagerealize`; 128 entries).
- The intents are **realised** (`uvmpdpol_pagerealize_locked`: the
  page actually moved between queues) under the global lock: when the
  CPU's array is full (`uvmpdpol_flush`), from the idle loop at most
  about eight times a second, with try-locks only (`uvmpdpol_idle`),
  and by the page daemon's scan whenever it meets a page with an
  intent set.
- Deactivation clears the pmap's referenced bit at once, when the
  intent is set, because the owner's lock will not be held when the
  intent is realised.

**Consequences for anyone touching `struct vm_page`:**

- A page with a pending dequeue intent is still linked on a queue.
  `uvm_pagefree` only sets the intent, so a **free page, and a page
  that has since been allocated again, can still be linked on a
  queue** through `pdqueue` until the intent is realised.
  `pdqueue` and `pqflags` belong to the policy at all times; nothing
  else may reuse them.
- Ask the policy, not the links: `uvmpdpol_pageisqueued_p(pg)` answers
  by the pending intent if there is one (queued unless the intent is
  dequeue), else by `PQ_ACTIVE`/`PQ_INACTIVE`.
  `uvmpdpol_pageactivate_p(pg)` says whether an activation would
  change anything (false if activation or enqueue is already
  intended); callers use it to avoid dirtying the page's cache line.

### Two policies, two meanings of "queued"

The page daemon's policy is chosen at kernel build time: CLOCK
(`uvm_pdpolicy_clock.c`, the default) or CLOCK-Pro
(`uvm_pdpolicy_clockpro.c`, `options PDPOLICY_CLOCKPRO`).  CLOCK-Pro is
an option, and experimental here: it has known open faults
([Backlog](Backlog#clock-pro-page-replacement-experimental)).  Both take
intents through `uvmpdpol_set_intent`, but they realise them
differently and so answer `uvmpdpol_pageisqueued_p` differently:

| | CLOCK | CLOCK-Pro |
|---|---|---|
| intents realised | in per-CPU batches, later | at once, when the interlock is dropped (`uvmpdpol_pagerealize` takes the policy lock each time) |
| "queued" | by the pending intent, else the queue flags | only if the page is really on a queue (`clockpro_getq`) |
| a new page enqueued (`uvm_pageenqueue`) | goes with the active pages unless also deactivated | goes in cold (speculative), by itself |

CLOCK-Pro is Jiang, Chen and Zhang's improvement of CLOCK ("CLOCK-Pro:
An Effective Improvement of the CLOCK Replacement", USENIX Annual
Technical Conference 2005): besides the usual hand, it keeps the
reuse distance of pages in mind -- hot and cold resident pages, and
non-resident "test" entries for cold pages recently evicted -- so that
a page referenced once in a scan is evicted before pages in steady
use.  Its realisation of an intent takes the policy's lock and then
the page's interlock (the lock order of the victim search), since
`uvm_pageunlock` hands the intent over after letting go of the page;
and its victim search releases the policy's lock before going round
its loop again on a page that has lost its owner or is wired.  Moving
a page's reference bit out of the pmap (`clockpro_movereferencebit`)
can be reached with the policy's lock, a page's and an owner's lock
held, so it only tries the page's lock and the owner's
(`uvmpd_tryownerlock`) and never waits
([Models of kernel protocols](Models-of-kernel-protocols)).  A page it
misses keeps its bit in the pmap for the next look; under memory
pressure a large share of attempts miss (about four in ten in one
pressure run).  That affects how well the policy chooses, not whether
it is correct.

So code that enqueues a page and then wants it cold must ask: under
CLOCK the page counts as queued at once and must be deactivated as
well; under CLOCK-Pro it does not yet, and a deactivation intent would
overwrite the enqueue, which is then lost.  Page relocation does
exactly this check (`uvm_page_relocate`: enqueue, then deactivate only
if `uvmpdpol_pageisqueued_p` already says queued).

### Running the policies outside the kernel: pdsim

`regress/sys/uvm/pdsim` runs the kernel's own policy files
(`uvm_pdpolicy_clock.c`, `uvm_pdpolicy_clockpro.c`, built with
`PDSIM`) over a trace of page references, in a user process, on a
simulated memory of a given number of pages.  `pdsim.h` stands in for
the rest of the kernel, for one thread on one CPU, with mutexes that
record their holder, so the policies' lock assertions are checked as
they run; `pdsim.c` drives a policy as `uvm_pageunlock`, `uvm_pagefree`
and the page daemon do, and reports references and page-ins.  It builds
on any host with any make (its README says how).  It compares the
policies' choices, not kernels: one page at a time, file pages only,
no dirty pages, one CPU.  On synthetic traces with 400 pages of
memory, the page-ins were:

| Trace (synthetic) | CLOCK | CLOCK-Pro |
|---|---|---|
| scan | 35209 | 20388 |
| skew | 38927 | 31279 |
| loop | 60000 | 24622 |
| phase | 812 | 1297 |

Nothing else builds CLOCK-Pro; the pre-push run builds a kernel with
it and runs the kernel, module and memory tests on it when asked to
([System tests](System-tests#the-automated-run)).

### Choosing a victim

The page daemon (`uvm_pageout`, `uvm_pdaemon.c`) runs `uvmpd_scan`
when free memory plus pages being paged out is below `freetarg`, or
the policy wants its inactive queue refilled.  One pass of
`uvmpd_scan_queue`:

1. **Stop** when free + paging (+ pages gathered for a swap write)
   reaches **four times `freetarg`**, when 16 dirty pages had to be
   reactivated because swap was full (`UVMPD_NUMDIRTYREACTS`), or when
   the inactive queue is exhausted.
2. **Select** (`uvmpdpol_selectvictim`): walk the inactive queue with a
   marker page.  Take the page's interlock; realise any pending intent
   and move on if there was one.  Reactivate pages of a kind the
   policy protects in this pass: a kind below its minimum share of
   memory (`vm.anonmin`, `vm.filemin`, `vm.execmin`), or within its
   maximum (`vm.anonmax` ...) while another kind is over its own; if
   that would protect everything, nothing is protected
   (`uvmpdpol_scaninit`).  Then drop the policy lock and try-lock the owner
   (`uvmpd_trylockowner`, above): the lock order is owner, then policy,
   then interlock, and the daemon is coming from the wrong end.
   Re-check after the locks were dropped: still inactive, no intent,
   not wired.  A page whose referenced bit is set goes back to the
   active queue.
3. **Busy** pages are skipped.
4. **File pages** (not swap-backed) are handed to their pager:
   `pgo_put(..., PGO_CLEANIT | PGO_FREE)` writes them if dirty and
   frees them.
5. **Swap-backed pages**: remove every mapping
   (`pmap_page_protect(pg, VM_PROT_NONE)`), so the modified bit can no
   longer change, and resolve unknown into dirty or clean.  A clean
   page is freed at once; if it had a swap slot it now lives only in
   swap (`uvmexp.swpgonly`).  A dirty page gets a swap slot in the
   current cluster, is marked `PG_BUSY | PG_PAGEOUT`, dequeued, and
   written with the cluster; if no slot can be had it is reactivated
   ([Swap and the page daemon](Swap-and-the-page-daemon#paging-out)).

After the pass, `uvmpdpol_balancequeue` moves pages from the active to
the inactive queue (clearing referenced bits), and if free memory is
still below `freemin` the module thread is kicked to unload unused
modules.  The pool drain thread runs after a pass that needed memory.

**What the daemon tests, and what it does not.**  It skips busy pages,
never sees wired ones, and gives up on pages whose owner it cannot
lock.  It does not test `loan_count`: a loaned page can be chosen, and
freeing it disowns it (the borrower keeps the frame) rather than
returning memory.

**`uvm_reclaimable()`** answers "is it worth waiting for the page
daemon?": true while swap is not full, else true while file pages
(minus all wired pages, as a worst case) are at least 1/16 of
pageable memory or 5 MiB, whichever is smaller.  Swap counts as full
when there is none at all, or when pages that live only in swap reach
`uvmexp.swpgavail` (scaled by `uvm_swapisfull_factor`); slots
allocated to pages that are also in RAM do not count.  Waiting loops
(`uvm_wait` callers) use it to decide between sleeping and failing.

### Waiting for memory: the ticket protocol

A thread that found no memory must sleep until the page daemon has
freed some -- without missing a wakeup that came between its failed
attempt and its sleep.  The page daemon advances a **generation**
each time it wakes waiters.  The protocol:

1. `ticket = uvm_wait_prepare()`: read the generation, **before** the
   attempt.
2. Try the allocation (or the whole search).
3. On failure, `uvm_wait(wmsg, ticket)`: if the generation has moved
   since the ticket, return at once -- memory was freed meanwhile, try
   again; otherwise register as a waiter, wake the page daemon and
   sleep.

Taking the ticket after the attempt would open exactly the window the
protocol closes.  A caller that retries in a loop takes a new ticket
at the start of each round.

### Asking for more than the target

The page daemon frees until free memory reaches `freetarg` (and a pass
runs on to four times that).  A request that needs more at once than
the target allows can say so through `uvm_extrapages`.  The daemon's
main loop notices the change and re-tunes (`uvmpd_tune`), which swaps
`uvm_extrapages` to zero and adds it to `freetarg`; on the next round
the variable has changed again (back to zero), so the target is
re-tuned to normal.  The raise lasts for one pass.  Amap allocation
that fails without waiting adds the memory of its arrays.  The
contiguous allocator raises it to a **maximum** instead
(`uvm_contig_want_free`, a compare-and-swap loop): to what the largest
waiting run still takes beyond the target, not the sum of every
waiter's wish, since waiters are served one after another from the
same memory.

## Faults and mappings

The fault handler (`uvm_fault.c`) follows the lock order maps, amap
(an anon has no lock of its own: `an_lock` is the lock of the amap
that holds it, asserted as `anon->an_lock == amap->am_lock`), object,
a page's interlock, page queues.  It takes the map read-locked, then
the amap's lock (for writing if the amap is not shared or the access
is a write, else for reading), then the object's lock (for reading
unless the fault will dirty the object), upgrading with
`rw_tryupgrade` or restarting when it turns out to need more.  That
holds where the pmap allows concurrent faults on one page (x86,
32-bit Arm); ports that define `__HAVE_UNLOCKED_PMAP` (aarch64, riscv,
mips, and powerpc but its IBM 4xx kernels) start both layers with a
write lock, and what follows about faults in parallel applies to the
first group only.  The owner's locks are held
from the lookup of the page through `pmap_enter`.

With the object only read-locked, the lookup of resident pages
(`uvm_fault_lower_lookup()`, the pager's get with `PGO_LOCKED`) must
take the pages as they are: the lock cannot be upgraded inside the
pager.  A pager that would change them returns `EBUSY` with nothing
found, and the fault takes the I/O path, which write-locks the object.
NFS (`nfs_getpages()`) does that for write faults, which change the
pages and the commit information, and for read faults on pages
without `PG_RDONLY`, which it marks; a read fault whose pages all
carry the mark is served from the read-locked lookup.  Faults on the
same program text or shared library from many processes then run in
parallel instead of queueing on one write lock.  The call into NFS
still takes the kernel lock, as every vnode operation on a file
system not marked MP-safe does
([Backlog](Backlog#netbsd-core-changes), core change 88).

**So `pmap_page_protect(pg, VM_PROT_NONE)` under the owner's write
lock leaves a page that nobody can reach** until the lock is dropped:
every pv-tracked mapping is gone, and any new mapping needs a fault,
which needs the lock, and which looks the page up again in the amap
or object.  This is the basis for everything that changes a page
under a running system: loan breaking, `uvm_pagereplace`, the page
daemon's pageout, page relocation.  It holds **provided the pmap has
finished** on every CPU when `pmap_page_protect` returns.  A port
says so by defining `PMAP_PAGE_PROTECT_SYNC` (x86 and aarch64 do; no
other port is declared yet); code that copies the page at once runs
only there
([Page tables](Page-tables-TLBs-and-memory-types#what-pmap_page_protect-promises)).

**Managed and unmanaged mappings.**  `pmap_enter` records the mapping
in the page's pv list, so `pmap_page_protect` and the modified and
referenced bits cover it.  `pmap_kenter_pa` records nothing: the
mapping is invisible to everything that starts from the page.  Kernel
memory uses it for unowned pages, which is safe because nothing else
reaches them.  For an owned page, an unmanaged mapping is only safe
while the page is held busy.  UBC, the kernel's window onto file pages
(`uvm_bio.c`), follows this: its windows normally fault pages in with
`pmap_enter` (`ubc_fault`), and after an unmap the next access faults
and looks the page up again; only for a write that overwrites whole
pages (`UBC_FAULTBUSY`) and in the direct-map path (`ubc_direct`, off
by default) does it use unmanaged access, and then it keeps the pages
busy until it is done.

**Kernel memory comes in both kinds.**  `uvm_km_alloc(...,
UVM_KMF_PAGEABLE)` maps a range of `uvm_kernel_object`, an anonymous
object: its pages fault in on first touch (in kernel mode), are owned,
sit on the paging queues and can go to swap like user memory.  Wired
kernel memory (`UVM_KMF_WIRED`, and everything kmem(9) and pools use)
is unowned pages entered with `pmap_kenter_pa`.

### One attempt at a fault

`uvm_fault_internal()` is a loop: it runs one attempt and repeats while
the answer is `ERESTART`.  An attempt either succeeds, fails for good,
or has dropped every lock and starts again from the map lookup.
Nothing learned in a failed attempt is trusted later, with two
exceptions kept in `struct uvm_faultctx`: the lock modes that turned
out to be needed, and a spare anon.  One attempt:

1. `uvm_fault_check()`: `uvmfault_lookup()` read-locks the map (and a
   submap), and the protection is checked against the entry.  A write
   to an entry marked *needs-copy* calls `uvmfault_amapcopy()` first
   and restarts; a read of such an entry only maps without write
   permission.  On the first attempt only, the range is widened to
   neighbours by the entry's advice.  The amap is locked and its anons
   looked up.
2. `uvm_fault_upper_lookup()` maps resident neighbours found in the
   amap, if they are neither busy nor lent.  If the faulting address
   has an anon, `uvm_fault_upper()` handles it.
3. Otherwise an object with its own `pgo_fault` takes over entirely;
   else `uvm_fault_lower()` does.

| Case | Condition | Result |
|---|---|---|
| 1A | an anon is there, and this is a read, or the anon has one reference | its page is mapped; read-only if the anon has more references |
| 1B | an anon is there, a write, more than one reference | the page is copied to a new anon, which replaces the old one in the amap |
| 2A | no anon; a shared mapping, or a read | the object's page is mapped; read-only if a write must copy |
| 2B | no anon; a private mapping is written, or there is no object | copied, or zero-filled, into a new anon |

```mermaid
flowchart TD
    %% level: 3. Parent: who points to whom in user memory (Amaps and anons, below). Children: none.
    %% read: sys/uvm/uvm_fault.c uvm_fault_internal, uvm_fault_check, uvm_fault_upper, uvm_fault_lower, uvmfault_anonget, uvmfault_promote
    start["uvm_fault_check()<br/>lookup, protection, needs-copy"] --> anon{"anon at the address?"}
    anon -- yes --> get["uvmfault_anonget()"]
    get -- "not in memory: uvm_swap_get()" --> get
    get --> cow{"write, and<br/>an_ref above 1?"}
    cow -- "yes: 1B" --> prom["uvmfault_promote()<br/>new anon, copy"]
    cow -- "no: 1A" --> loan{"write to a lent page?"}
    loan -- yes --> brk["uvm_loanbreak_anon()<br/>new page, same anon"]
    loan -- no --> enter["pmap_enter(), pmap_update()"]
    brk --> enter
    anon -- no --> obj{"object?"}
    obj -- "none: zero fill" --> prom
    obj -- "has pgo_fault" --> own["the pager does it all"]
    obj -- yes --> res["uvm_fault_lower_lookup()<br/>else uvm_fault_lower_io()"]
    res --> priv{"write to a<br/>private mapping?"}
    priv -- "yes: 2B" --> prom
    priv -- "no: 2A" --> enter
    prom --> enter
```

*Level 3 ([diagrams](Diagrams)).  Which page does a fault map?*  Left
out: any box may drop all locks and return `ERESTART`, back to the
top, after a sleep in which the map or the amap changed, for want of
memory, or when a read lock could not be upgraded.

**The lock mode climbs and never falls.**  The context keeps
`upper_lock_type` and `lower_lock_type`.  An attempt starts with the
weakest mode likely to do; when it needs more, `rw_tryupgrade()` is
tried, and if another reader is there, everything is unlocked, the
mode in the context raised, and the fault restarts.  As the mode is
not lowered within one fault, the restarts end.

**The old mapping goes before the copy.**  When a fault copies a page
(1B or 2B), another thread of the process may have the old page mapped
read-only.  `uvmfault_promote()` removes that mapping (`pmap_remove()`,
`pmap_update()`) before it copies, so no thread writes to the new page
while another still reads the old one at the same address.

**Sleeping.**  A page that is not in memory is read with every lock
dropped except what the pager needs, the page busy meanwhile.
Afterwards `uvmfault_relock()` locks the maps again, which succeeds
only if the map's timestamp has not moved; then the amap slot is
checked to be as it was.  If not, the fault restarts; the page stays
in memory, so the next attempt is short.  A new anon allocated by an
attempt that must restart is kept in `anon_spare`, so an unlucky fault
does not allocate again each time; the end of `uvm_fault_internal()`
frees one that was not used.

## Amaps and anons

**The structure** (`uvm_amap.c`).  An amap has `am_nslot` slots, one
per page of address space, and three arrays: `am_anon[slot]` is the
anon or NULL; `am_slots[]` lists the used slots densely, `am_nused` of
them; `am_bckptr[slot]` is a slot's position in `am_slots`.  Looking up
a slot, adding and removing are constant time (removal moves the last
entry of `am_slots` into the hole), and walking the anons costs what
is used, not what is reserved.  A map entry reaches its part through
its `aref`: the amap and a page offset into it.

```mermaid
classDiagram
    %% level: 2. Parent: the level 1 map (Diagrams). Children: which page does a fault map (above), where is the content of an anonymous page (below).
    %% read: sys/uvm/uvm_map.h, uvm_amap.h, uvm_anon.h, uvm_page.h, uvm_object.h
    class vm_map_entry {
        start, end
        offset
        etype : needs-copy, copy-on-write
        aref : ar_amap, ar_pageoff
    }
    class vm_amap {
        am_lock
        am_ref
        am_nslot, am_nused
        am_anon[]
        am_slots[], am_bckptr[]
        am_ppref[]
    }
    class vm_anon {
        an_lock : same as am_lock
        an_ref
        an_page
        an_swslot
    }
    class uvm_object {
        vmobjlock
        pgops
        uo_pages : radix tree
        uo_refs
    }
    class vm_page {
        flags : owner's lock
        pqflags : interlock
        loan_count, wire_count
        uobject, offset
        uanon
        mdpage : reverse map
    }
    class swap_slot
    vm_map_entry --> "0..1" vm_amap : upper layer
    vm_map_entry --> "0..1" uvm_object : lower layer
    vm_amap --> "0..n" vm_anon : one per used slot
    vm_anon --> "0..1" vm_page : in memory
    vm_anon --> "0..1" swap_slot : on swap
    uvm_object --> "0..n" vm_page
```

*Level 2 ([diagrams](Diagrams)).  Who points to whom in user memory?*
A page has one owner, so one lock covers its `flags`: the object's or
the amap's.  An anon shares the amap's lock, and so do all amaps
copied from it.

**Allocation is lazy and in pieces.**  A fresh private mapping has no
amap, only the needs-copy flag.  The first write calls `amap_copy()`.
For an entry of `UVM_AMAP_LARGE` (256) pages or more it clips the entry
to the `UVM_AMAP_CHUNK` (16) pages around the fault, so a large sparse
mapping does not pay for a large array.

**Copy-on-write after fork.**  fork gives the child the same amap,
marks both entries needs-copy and write-protects the parent.  Whoever
writes first calls `amap_copy()`.  With only one reference left the
entry takes the amap over; the count is looked at without the lock
first, which is safe because a count of one means that this entry, in a
map held locked, is the only user, and again under the lock before a
copy.  Otherwise a new amap gets the same anons, each with one more
reference; no page is copied yet, that is case 1B, page by page.

**Why the copy shares the lock.**  An anon can now sit in two amaps
but has one `an_lock`, so all amaps descended from one by copying share
a reference-counted lock (`rw_obj_hold()`).  It is set before the new
amap has a used slot, because swapoff walks the list of all amaps and
looks at `am_nused` first.  A family of forked processes therefore
works under one lock.

**Partial references.**  When only part of a mapping goes away, some
slots lose their last user while the rest stays.  `am_ppref` holds a
count per slot, run-length encoded: a run is written in its first one
or two elements, a positive value for a run of one, a negative value
followed by the length for a longer run.  The array is made on the
first partial unmap; if there is no memory for it, the amap is marked
`PPREF_NONE` and keeps its anons until the whole amap goes.
`amap_pp_adjref()` changes a range, splits and merges runs, and frees
the anons of slots that reach zero.

**An anon** (`uvm_anon.c`) has a reference count, a page or none, and
a swap slot or none.  All four combinations of the last two occur:
only a page (never paged out), only a slot (paged out), both (paged in
and unchanged since), and neither, with the slot set to `SWSLOT_BAD`,
after a read error.

```mermaid
stateDiagram-v2
    %% level: 3. Parent: who points to whom in user memory (above). Children: none.
    %% read: sys/uvm/uvm_fault.c uvmfault_promote, uvmfault_anonget; uvm_pdaemon.c uvmpd_scan_queue; uvm_pager.c; uvm_anon.c
    state "Page only" as Page
    state "Page being written, PG_PAGEOUT" as Writing
    state "Slot only" as Slot
    state "Page and slot" as Both
    state "SWSLOT_BAD, content lost" as Bad
    [*] --> Page : uvmfault_promote(), am_lock
    Page --> Writing : uvmpd_scan_queue(), new slot, am_lock
    Writing --> Slot : write done, uvm_page_unbusy() frees the page
    Writing --> Page : write failed, slot taken away
    Slot --> Both : uvmfault_anonget(), uvm_swap_get()
    Slot --> Bad : read failed, uvm_swap_markbad()
    Both --> Slot : uvmpd_scan_queue(), page clean, no I/O
    Both --> Writing : uvmpd_scan_queue(), page dirty, old slot freed
    Both --> Page : swapoff or wiring, slot freed
    Page --> [*] : uvm_anfree()
    Slot --> [*] : uvm_anfree()
    Both --> [*] : uvm_anfree()
    Bad --> [*] : uvm_anfree()
```

*Level 3 ([diagrams](Diagrams)).  Where is the content of an anonymous
page?*  A store to a page in "Page and slot" changes nothing here: the
slot becomes stale, and the page daemon finds out from the modified
bit.  While the page is being written or read it is busy, and an anon
freed meanwhile is released by whoever ends the I/O.

**Loans.**  A page may be lent to the kernel (wired, `loan_count`
raised) or to an anon (which then points at a page an object owns).
While lent it is mapped read-only everywhere.  An owner that wants to
write gets a new page and leaves the old one to the borrowers
(`uvm_loanbreak()`, `uvm_loanbreak_anon()`).  An owner that goes away
leaves an ownerless page; an anon that still borrows it becomes the
owner when someone next looks, otherwise the last borrower frees it.

## An object's own bookkeeping

An object finds its pages through `uo_pages`, a radix tree
(`common/lib/libc/gen/radixtree.c`) with 16 slots per node (128-byte
nodes on 64-bit ports), tagged per page with `UVM_PAGE_DIRTY_TAG` and
`UVM_PAGE_WRITEBACK_TAG`.  Nodes are allocated with `kmem_intr_alloc(...,
KM_NOSLEEP)`, under the object's lock, so the insertion of a page can
fail when kmem has nothing at hand.  The consequences:

- **An object's bookkeeping lives in unmovable kernel memory,
  allocated as its data pages arrive.**  Every object page that is
  inserted may pull a new tree node out of a kmem pool page, which is
  an unowned, wired kernel page taken from the free lists at the same
  moment.  Kernel pages and movable pages are therefore interleaved in
  physical memory as a matter of course.
- An allocation for an object can fail even with free pages, when the
  tree node cannot be had; callers treat it as any allocation failure
  and wait.

## Pools: why their memory comes back slowly

Most small kernel allocations come from pools (pool(9), pool_cache(9),
`sys/kern/subr_pool.c`), and kmem(9) is built on pool caches.  A pool
carves wired, unowned pages into items; a pool cache keeps freed items
in per-CPU caches and in groups (`pcg`) of items before they go back to
the pool.  A pool page can go back to UVM only when **every** item on
it is back in the pool -- not in a cache -- and the page is empty.
Three rules decide how fast that happens:

- **Empty for a while.**  `pool_reclaim` frees only pages that have
  been empty for `pool_inactive_time` (10 seconds, by `time_uptime`
  since the page became empty), and never below the pool's minimum
  (`pr_minpages`, `pr_minitems`).  It only try-locks the pool, and
  skips a pool that is busy.
- **The cache must be emptied first, and that is what empties pages.**
  The same call first invalidates the pool's cache
  (`pool_cache_invalidate`): a cross-call has every CPU hand its
  per-CPU cache back, and the groups are emptied, each item going back
  to the pool (through the cache's destructor).  Only then do pages
  become empty -- *now*, so none of them is ten seconds old yet.  One
  drain pass therefore frees almost nothing; a second pass ten seconds
  later frees most of what the first one emptied, if nothing has
  refilled the cache meanwhile.
- **One pool at a time.**  The page daemon's `pooldrain` thread, woken
  after a pass that needed memory, drains one pool per wakeup
  (`pool_drain`, round-robin over the pools that have pages) and pauses
  a tick each time it has gone round all of them, so as not to flood
  the system with cross-calls.

That suits the page daemon, which wants memory of any kind and comes
back again.  It does not suit someone who wants particular physical
pages and finds idle pool pages among them.

**`pool_drain_all()`** is for that case: it goes through every pool
once, invalidates its cache, and frees every empty page above the
pool's minimum, whatever its age (`pool_reclaim1(pp, true)`).  While it
works on a pool it holds two references, dropped afterwards with a
broadcast on `pool_busy` (`pool_drain_hold` / `pool_drain_rele`, which
`pool_drain` uses too, for its one pool):

- `pr_refcnt` on the pool: `pool_destroy` waits, under
  `pool_head_lock`, until it is zero before it takes the pool off the
  list, so the pool cannot be destroyed under the drain;
- `pc_refcnt` on its cache: `pool_cache_bootstrap_destroy` waits on it
  the same way before taking the cache apart.  A cache already off its
  list is being destroyed, and its pool is skipped.

Both are needed because draining invalidates the cache, which uses the
cache's per-CPU structures on every CPU, and destroying a cache waits
for the cache's own reference, frees those structures, and only then
waits for the pool's: the pool's reference alone would let a cache be
taken apart under the drain.

**Why it runs in the drain thread.**  Draining runs the pools' drain
hooks -- the mbuf pools' `mb_drain`, which calls every protocol's
`pr_drain` and every interface's `if_drain` under the kernel lock --
and the caches' destructors, and these take locks of their own, which
an arbitrary caller might already hold.  So `uvm_pool_drain_all()`
does not drain itself: it asks the page daemon's `pooldrain` thread,
which holds no lock and serves such a request first in its round,
before the buffer cache and the reclaim hooks (a request counter and a
done counter under `uvmpd_pool_drain_lock`).  The thread's other work
takes locks too, so a caller holding one of them could wait for ever;
the wait is therefore **bounded**, by four times what such waits have
taken lately (a second the first time; the estimate follows the
longest recent wait and decays by an eighth on each success), and the
function **says whether the pools were drained**.  Before the drain
thread exists it returns false at once.  It may sleep.

**The cost.**  The caches fill again with items on new pages, which
the pools must allocate as they are used; a pool used from interrupt
handlers with `PR_NOWAIT` feels that when free memory is down to the
reserves.  The contiguous allocator therefore drains at most once per
request, and only when the pools have grown by a run's worth since
they were last drained
([Contiguous physical memory](Contiguous-physical-memory#when-no-run-is-found-or-made-deciding-by-the-cause)).

### Pages and kernel address space are two shortages

The kernel can run short of two different things.  **Pages** are
physical memory; the page daemon frees them by paging out.
**Kernel address space** is the range of virtual addresses that kmem(9)
and the pools map their pages into (`kmem_arena`, a vmem(9) arena); it
is short when less than a tenth of it is free (`uvm_km_va_starved_p()`,
`sys/uvm/uvm_km.c`).  On 64-bit ports that range is far larger than
memory and practically never short; on i386 it is a part of the 4 GB
of addresses that the kernel shares with each process, and a machine with plenty of free pages can run out of it.

Paging out frees no address space: the pages the daemon takes belong
to processes and files, mapped in their own address spaces or in none.
What frees kernel address space is kernel memory going back --
pools giving back empty pages, caches shrinking -- which is the pool
drainer's work.  So the two threads split the shortages:

- **The page daemon** (`uvm_pageout()`) sleeps until someone waits for
  pages, whatever the state of the address space.  When it does run,
  it wakes the pool drainer if pages are short *or* address space is.
- **The pool drainer** (`uvmpd_pool_drain_thread()`) does not go to
  sleep while address space is short: it goes on with its rounds by
  itself, one pool per pass, without being woken each time.  When a
  whole round over the pools has not ended the shortage, whatever holds
  the space is not the pools' to give back, and draining harder only
  costs cross-calls.  So after each such round it pauses, for one tick
  at first and twice as long after every further round, up to a
  second; a request (`uvm_pool_drain_all()`) or a wakeup from the
  page daemon ends the pause at once.  Once the shortage is over, the
  pause starts again from one tick.

A daemon that stayed awake for address space would wake the drainer
on every pass, at a priority above user processes, with nothing it
could free itself; on i386 that keeps a machine busy for minutes, a
shutdown among other things.

**The model.**  `tests/models/uvm/PoolDrain.tla` describes the handshake
between `uvm_pool_drain_all()`, the page daemon's wakeups and the
drainer, rounds made unasked while address space is short included
([Models of kernel protocols](Models-of-kernel-protocols)).  In the
code the pause ends after its time; in the model it never ends by
itself, only by a request or a wakeup.  That is deliberate: the model
then shows that every requester is answered without help from the
timeout, so no request depends on it -- one that did would be served
up to a second late.  Two configurations check it, with and without
the requester's own bounded wait (`PoolDrain.cfg`,
`PoolDrain_timeouts.cfg`).

### Growing a pool, and when a get that may not sleep fails

A pool with no free item **grows** by a page: `pool_grow` asks the
pool's backing allocator for a page (and an item header, unless the
header lives on the page), then carves it into items.  The two kinds
of caller grow differently:

- **A caller that may sleep** (`PR_WAITOK`) sets `PR_GROWING`, drops
  the pool's lock `pr_lock` for the call -- the backing allocator may
  sleep for memory -- and takes it again to add the page.  Only one
  such caller grows a pool at a time: another finding `PR_GROWING`
  waits on `pr_cv` until it is clear, and then tries from the top
  (`ERESTART`), where the new page usually serves it.  The bound keeps
  a crowd of sleeping threads from each mapping a fresh page of kernel
  virtual address space when one would do, which fragments that space.
- **A caller that may not sleep** (`PR_NOWAIT`, and through the pool
  caches `kmem_alloc(KM_NOSLEEP)` and `kmem_intr_alloc`) calls the
  backing allocator **with the lock held**, as it may not sleep
  anyway; so no two of those grow at once either.

A no-wait caller that finds a sleeping grower in the middle of its
call **grows beside it**: it makes its own backing call, lock held,
and adds its page.  So at most two backing calls are under way per
pool, one of each kind.  `PR_GROWING` stays the flag of the thread
that set it: only that thread clears it and broadcasts `pr_cv`; the
one growing beside it leaves the flag alone.  Were it to clear the
flag, the waiting sleepers would run ahead while the first grower is
still in its call: one of them sets the flag and calls the allocator
too -- two sleeping growers, the bound gone -- and the first, on its
return, clears a flag that is no longer its own.

A get that may not sleep therefore returns NULL only when **its own**
request for a page fails, or the pool is at its hard limit (pool(9)):
a failure means memory is short.  That is what code imported from
other kernels assumes.  FreeBSD's `M_NOWAIT` and Linux's `GFP_ATOMIC`
fail when memory is short, not because another thread is filling the
same cache -- FreeBSD's UMA, OpenBSD's pool and Linux's slab
allocators all let concurrent callers allocate pages -- so such code
reads a failure as a reason to give up an operation, and code that
does not check its no-wait results at all (as often in drivers
written for a test harness) crashes on the first spurious one.  A pool that refused no-wait callers whenever a sleeping caller was
growing it would make such failures from contention alone, also in
interrupt paths.

**The rule for callers.**  Allocate what a driver needs where it may
sleep -- at attach, at open, when an interface is brought up -- with
the sleeping flag, and check nothing.  On the data path, where it may
not sleep, a no-wait allocation can fail: drop the frame or the
request and count it, as a lost packet on the air is dropped; never
use the result unchecked.

`tests/models/kern/PoolGrow.tla` checks the rule for two callers of
each kind, with memory plenty and short: no caller that may not sleep
fails but for its own page, at most two backing calls at once, the
flag cleared only by its owner, every caller returns; it fails with a rule that refuses a no-wait caller while another
grows, and when
the one growing beside clears the flag.  `tests/rump/rumpkern/t_pool_grow`
holds a sleeping grower inside the backing allocator and gets an item
without sleeping meanwhile, and none when that request itself fails.

## Where the comments and the code disagree

Some comments in `sys/uvm` do not match the code.  Trust the code:

- `uvm_page.h` still speaks of a red-black tree of an object's pages
  and of one free-page lock (`uvm_fpageqlock`); the code has the radix
  tree and per-bucket locks.
- `uvm_loan.c` says each loan to the kernel bumps `wire_count`;
  `uvm_loanpage` increments `loan_count` only and leaves the page on
  the paging queues.
- `uvm_km.c`'s overview says a wired `uvm_km_alloc` page lives in the
  kernel object at its offset; wired pages are unowned.
- `PG_READAHEAD` is described as "read-ahead but not hit yet"; nothing
  sets it.

## Looking at it on a live system

> - `vmstat -s`: free, active, inactive, wired and paging pages; the
>   reserves, `freemin` and `freetarg`; anon and file pages by
>   dirtiness; page daemon counters (scans, pages freed, reactivated);
>   colour and per-CPU hits of the allocator.
> - `vmstat -e`: event counters, including the policy's reactivations
>   and the contiguous allocator's ("uvm contig").
> - `vmstat -F`: free memory per physical segment by run length
>   ([Contiguous physical memory](Contiguous-physical-memory#measuring-it)).
> - `sysctl vm`: the tunables (`vm.anonmin`, `vm.filemin`, `vm.execmin`
>   and their maxima, `vm.inactivepct`, `vm.fragmentation.*`) and
>   `vm.uvmexp2`, the raw counters behind `vmstat -s`.
> - In ddb: `show page[/f] addr` prints a `vm_page` (flags, intents,
>   owner, counts, bucket, free list, physical address) and with `/f`
>   cross-checks it against its owner or free list; a page in a per-CPU
>   cache reports "not found on pageq list" there, by design.
>   `show object[/f]`, `show map[/f]`, `show vnode`, `show uvmexp`,
>   `show freelists`, `show pages` (every page, long).

## Further reading

`sys/uvm/uvm_page.h` (the field markings and the page identity
comment), `uvm_page.c`, `uvm_page_status.c`, `uvm_pgflcache.c`,
`uvm_pdaemon.c`, `uvm_pdpolicy_clock.c`, `uvm_loan.c`, `uvm_fault.c`
(the comment at the top), `uvm_bio.c`, `uvm_km.c`; Charles D. Cranor,
*The Design and Implementation of the UVM Virtual Memory System*
(1998), for objects, amaps, anons and loans.  How file pages are
filled and flushed, and the buffer cache the page daemon drains:
[Block I/O and caches](Block-I-O-and-caches).
