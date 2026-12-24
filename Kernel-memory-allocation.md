*Part B4, chapter 4 (The kernel: memory) · previous: [Page tables, TLBs and memory types](Page-tables-TLBs-and-memory-types) · [contents](Home) · next: [Contiguous physical memory](Contiguous-physical-memory)*

# Kernel memory allocation

How kernel code gets memory, and how it reaches the memory of user
processes.  What the allocators sit on -- pages, the kernel map, the
page daemon -- is in [Virtual memory](Virtual-memory) and
[UVM internals](UVM-internals); memory for devices is in
[Memory and DMA](Memory-and-DMA).

Kernel memory is **wired**: it is never paged out, so touching it
never faults and never sleeps.  That is what makes it usable from
interrupt handlers and under spin locks, and also why it is scarce:
every byte allocated is physical memory taken from user programs.

## The layers

| Layer | For | Source |
|---|---|---|
| kmem(9) | general allocations of any size | `sys/kern/subr_kmem.c` |
| pool_cache(9), pool(9) | many objects of one size | `sys/kern/subr_pool.c` |
| vmem(9) | ranges of kernel address space (and other number spaces) | `sys/kern/subr_vmem.c` |
| uvm_km(9) | pages mapped into kernel address space | `sys/uvm/uvm_km.c` |
| malloc(9) | the old interface, kept for imported code | `sys/kern/kern_malloc.c` |

They stack: kmem takes small sizes from pool caches and large ones
from a vmem arena; pools get their pages through uvm_km; uvm_km takes
address ranges from vmem and pages from UVM.  The design (per-CPU
**magazines** in front of a shared object layer, and vmem for address
space) follows Bonwick and Adams, "Magazines and Vmem" (USENIX 2001).

## kmem

```c
p = kmem_alloc(sizeof(*p), KM_SLEEP);	/* never fails */
...
kmem_free(p, sizeof(*p));		/* the same size, always */
```

- `KM_SLEEP` may sleep until memory is available and then cannot
  fail: no NULL check.  `KM_NOSLEEP` may return NULL and is
  discouraged; where sleeping is impossible because of a held lock,
  allocate before taking the lock (kmem(9) shows the retry pattern).
  It fails only when memory is short, not because another thread is
  growing the same pool ([UVM internals](UVM-internals#growing-a-pool-and-when-a-get-that-may-not-sleep-fails)).
  The general rule: allocate where you may sleep (attach, open) with
  the sleeping flag; on a data path that may not sleep, drop the frame
  or request when a no-wait allocation fails, and count it.
- `kmem_free` needs the size that was allocated.  Kernels with
  `DIAGNOSTIC` check it (`KMEM_SIZE`), and a mismatch panics.
- `kmem_alloc(0, ...)` is illegal, and so is freeing NULL.
- `kmem_zalloc()` returns zeroed memory; `kmem_alloc()` does not.
- From interrupt context use `kmem_intr_alloc()` /
  `kmem_intr_free()`, or better a pool cache.

**Size classes.**  Up to 1024 bytes, sizes are rounded up to one of 22
classes (8, 16, 24, ... 128, 160, ... 512, 768, 1024), each a pool cache
`kmem-NNNNN` (`kmem_cache[]`); from 1025 bytes to 16 KiB, to a multiple
of 2048 (`kmem_cache_big[]`).  Larger allocations are whole pages from
the `kmem_va_arena` through `uvm_km_kmem_alloc()`.

**Alignment.**  Memory is aligned to its size rounded up to a power of
two, up to the alignment of the strictest type (16 bytes on amd64 and
aarch64), and allocations of a cache line or more start on a cache line,
so a `kmem_alloc(sizeof(struct x))` is always aligned for `struct x`.

## Pools and pool caches

**pool_cache(9)** is for many objects of one size: network buffers,
vnodes, per-request structures.  `pool_cache_init(size, align, ...,
flags, wchan, palloc, ipl, ctor, dtor, arg)` creates one;
`pool_cache_get()` and `pool_cache_put()` allocate and free.  It sits on
two layers:

- **The pool** (`struct pool`) carves pages into items.  Each page has
  a header (on the page for small items, separate for large ones) with
  its free items; pages are kept on empty, partial and full lists.  The
  pool's mutex, `pr_lock`, is taken at the pool's IPL, so a pool used
  from interrupts blocks those interrupts while it is held.
- **The cache** keeps, per CPU, two **groups** (magazines) of free
  objects, `cc_current` and `cc_previous`, of 15 or 63 objects each.
  A get takes from the current group with interrupts at `IPL_VM` and no
  lock; if it is empty it swaps in the previous one; only when both are
  empty does it exchange a group with the cache's global list of full
  groups, and only if there is none does it go to the pool.  A put is
  the mirror image.  Most gets and puts therefore touch only the
  current CPU's memory.

The **constructor** runs when an object comes from the pool into the
cache, the **destructor** when it goes back; objects in the cache stay
constructed, so a constructor can set up locks and lists once for many
uses, and an object must be returned in its constructed state.
`PR_PSERIALIZE` makes the cache wait for a passive serialization
barrier before an object is destroyed or its memory given back, for
objects that lockless readers may still be looking at (see
[Reading without locks](Reading-without-locks)).

The `ipl` argument is the highest IPL the cache is used from;
`IPL_NONE` caches assert that they are never used from interrupts.
Why the memory of an emptied pool comes back to the system only
slowly, and what that means for allocations that may not sleep, is in
[UVM internals](UVM-internals#pools-why-their-memory-comes-back-slowly).

## Large and page-granular memory

The kernel's address space for allocators is a vmem(9) arena,
`kmem_arena`, a fixed range of `kernel_map`; `kmem_va_arena` imports
from it and keeps quantum caches for small multiples of a page.
`uvm_km_kmem_alloc()` takes a range and backs it with wired pages, each
mapped with `pmap_kenter_pa()`.  On ports with a direct map of all
physical memory (amd64, aarch64), a single page skips both: a page is
allocated and its direct-map address used (`PMAP_MAP_POOLPAGE`), which
costs no address space and no TLB entries of its own.

Drivers meet UVM for large or page-granular kernel memory
(`uvm_km_alloc(kernel_map, size, align, UVM_KMF_WIRED | UVM_KMF_ZERO)`),
and for memory a device reads or writes, which goes through
bus_dma(9), never through kernel virtual addresses directly
([Memory and DMA](Memory-and-DMA)).

## malloc(9)

`malloc(size, type, flags)` / `free(p, type)` is the interface of the
older BSD kernels, kept because imported code uses it (net80211 and
other code taken from FreeBSD).  It is a thin layer on
`kmem_intr_alloc()`: a header in front
of each allocation records the size, so `free()` needs none.  The header
is aligned to the strictest type, so malloc(9) memory is as aligned as
malloc(3)'s.  The `type` argument only labels the memory; new code uses
kmem.

## Finding misuse

| Option | Catches |
|---|---|
| `DIAGNOSTIC` (`KMEM_SIZE`) | a `kmem_free()` with a size different from the allocation |
| `DIAGNOSTIC` (`POOL_REDZONE`) | writes past the end of a pool object |
| `KMEM_PATTERN` (aiBSD) | reads of memory never written or already freed: new memory is filled with one byte pattern, freed memory with another, so such reads give the same wrong value every time, and pointers made of the pattern fault on 64-bit ports; `KMEM_PATTERN_NEW` / `_FREED` choose other bytes for a second test machine |
| `KASAN` | out-of-bounds and use-after-free accesses, with red zones and a quarantine |
| `KMSAN` | uses of uninitialised memory |

`vmstat -m` lists every pool with its item size, requests, failures
and pages; `vmstat -C` reports the caches in front of them, and both
together show the pools behind each cache.

## User memory: copyin and copyout

A user pointer handed to the kernel is a number the user chose.  It
may point at nothing, at memory that is paged out, at memory another
thread unmaps a moment later, or at the kernel itself.  So the kernel
never dereferences one.  It copies:

```c
error = copyin(uaddr, &args, sizeof(args));	/* user -> kernel */
if (error)
	return error;				/* EFAULT */
...
error = copyout(&result, uaddr, sizeof(result));	/* kernel -> user */
```

`copyin`/`copyout` (`sys/arch/amd64/amd64/copy.S`) first check that
the whole range lies below `VM_MAXUSER_ADDRESS`, so a user cannot make
the kernel copy to or from kernel memory.  Then they copy with plain
instructions.  If a page is not resident, the fault handler pages it
in, sleeping if necessary.  If the address is invalid, `trap()`
(`sys/arch/amd64/amd64/trap.c`) looks the faulting instruction up in
`onfault_table`, a list of the copy routines' address ranges, and
instead of panicking resumes at the routine's fault label with
`EFAULT` as the return value.  On CPUs with SMAP the
kernel cannot touch user pages at all except between the
`SMAP_DISABLE`/`SMAP_ENABLE` (`stac`/`clac`) these functions
execute, which turns an accidental direct dereference into a fault.

Consequences:

- `copyin` and `copyout` may sleep, so they are for thread context
  only, never under a spin lock, and they only reach the *current*
  process's memory.
- Copy once, then validate the copy.  Reading a user value twice lets
  another user thread change it in between (a "double fetch").
- `copyinstr` copies a string with a length limit; `ufetch_32`,
  `ustore_32` and their siblings (`sys/kern/subr_copy.c`) move single
  words.  `uvm_vslock()` wires a user range for the duration of an I/O
  that needs it resident.
- ioctl(2) handlers get a kernel pointer: `sys_ioctl()`
  (`sys/kern/sys_generic.c`) copies in the argument whose size the
  command's `_IOW`/`_IOWR` encoding declares, and copies it out after
  a successful handler for `_IOR`/`_IOWR`.  For `_IOR` alone it zeroes
  the buffer first, so a handler that fills only part of it leaks no
  kernel memory.  Pointers *inside* that structure are still user
  pointers and need `copyin`.

## Rules

1. Free with the allocator, size and pool that allocated.
2. Sleep only where sleeping is allowed; a no-wait allocation can
   fail and its failure must be handled and counted.
3. Allocate before taking a lock under which you may not sleep.
4. Give pools a constructor for set-up that survives reuse, and return
   objects in the constructed state.
5. Never reach user memory through a pointer; copy it.

## Further reading

kmem(9), pool(9), pool_cache(9), vmem(9), uvm_km(9), malloc(9),
copy(9), ufetch(9); `sys/kern/subr_kmem.c`, `sys/kern/subr_pool.c`,
`sys/kern/subr_vmem.c`, `sys/uvm/uvm_km.c`, `sys/kern/kern_malloc.c`,
`sys/arch/amd64/amd64/copy.S`.  J. Bonwick and J. Adams, "Magazines
and Vmem: Extending the Slab Allocator to Many CPUs and Arbitrary
Resources", USENIX Annual Technical Conference 2001.
