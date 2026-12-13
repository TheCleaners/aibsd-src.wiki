*Part B3, chapter 1 (The kernel: concurrency) · previous: [LWPs, their locks and sleep queues](LWPs-their-locks-and-sleep-queues) · [contents](Home) · next: [Locks and synchronization](Locks-and-synchronization)*

# Atomics and memory ordering

This chapter builds on [Kernel programming basics](Kernel-programming-basics);
the locks that hide all of this are in
[Locks and synchronization](Locks-and-synchronization).

Two problems hide behind "lock-free" code, and both bite.

**Atomicity.**  `x++` on shared memory is a load, an add and a store;
two CPUs can interleave them and lose an increment.  Atomic operations
do the whole read-modify-write indivisibly: atomic_ops(3)
(`atomic_inc_uint`, `atomic_add_int_nv` returning the new value,
`atomic_cas_uint(p, old, new)` returning what was there,
`atomic_swap_*`).  Plain loads and stores of shared variables should
also be marked — atomic_loadstore(9) `atomic_load_relaxed(p)` /
`atomic_store_relaxed(p, v)` — so the compiler neither tears them nor
caches them in a register.  Marking them also tells KCSAN
([Debugging the kernel](Debugging-the-kernel#checks-compiled-in)) that the race is intended.

**Ordering.**  Compilers and CPUs reorder memory accesses that look
independent.  x86 is fairly strict (stores are not reordered with
other stores, loads not with other loads; a load *can* pass an earlier
store), ARM and POWER much less so — and the compiler reorders on all
of them.  When one thread *publishes* data and another *consumes* it,
order must be stated:

```c
/* producer */                         /* consumer */
obj->field = 42;                       if (atomic_load_acquire(&ready)) {
atomic_store_release(&ready, 1);               use(obj->field);  /* sees 42 */
                                       }
```

A **release** store guarantees that everything before it is visible
before the store itself; an **acquire** load that everything after it
happens after the load.  A release paired with an acquire that reads
its value makes the producer's earlier writes visible to the
consumer's later reads.  The fences membar_ops(3) `membar_release()` /
`membar_acquire()` do the same around a plain or atomic operation;
`membar_sync()` is a full fence.

**Linux names.**  `atomic_t` with `atomic_inc`, `atomic_dec_and_test`,
`atomic_cmpxchg`...; `READ_ONCE`/`WRITE_ONCE` (relaxed);
`smp_load_acquire(p)` and `smp_store_release(p, v)` (both take a
pointer, like NetBSD's — an easy mistake when mapping
`smp_store_release`); `smp_mb()`, `smp_rmb()`, `smp_wmb()`;
`smp_mb__before_atomic()`.  The compat layer maps them in
`<linux/atomic.h>`, `<linux/compiler.h>` and `<asm/barrier.h>`.

Worked examples from this project:

- **Publishing an error before a count** (fence arrays,
  `drm2/linux/linux_dma_fence_array.c`).  Each member fence that
  signals records its error (`atomic_cas_uint` keeps the first), then
  `membar_release()`, then `atomic_dec_and_test(&num_pending)`.  The
  one that brings the count to zero does `membar_acquire()` before
  reading the error.  Without the pair, the last signaller could see
  the count reach zero yet read an error slot that another CPU's
  member had already filled — and report success.
- **Announcing before publishing** (`linux_sched_test.c`).  Two
  threads register: each takes a slot number from one counter, stores
  its task pointer in that slot, then `membar_release()`, then
  increments a "ready" counter; the partner loads "ready" with
  `atomic_load_acquire` before using the slot.  Taking the slot number
  from the "ready" counter itself would announce the slot before the
  pointer is in it, and the partner could read an empty slot.  The
  rule: **publish, then announce** — and the release/acquire pair makes
  the order hold on every CPU.
- **Racing the hardware** (`pmap_cacheattr.c`).  Page-table entries are
  shared with the MMU, which sets the accessed and dirty bits on its
  own.  Rewriting an entry with a plain store can drop a dirty bit set
  between the load and the store; so the code loops on
  `pmap_pte_cas(pte, old, new)` until nothing changed underneath.
- **Ordering for a device, not a CPU** (also `pmap_cacheattr.c`).  A new
  page table is filled, then its address stored in the directory
  entry.  On x86 the stores stay in order, but the *compiler* could
  move the fill after the store; `__insn_barrier()` (a compiler-only
  barrier) prevents it.  The MMU walking the table is the "consumer".
- **Device registers** (`drm2/include/linux/io.h`): `readl` is a
  volatile load followed by `membar_acquire()`, `writel` a
  `membar_release()` followed by a volatile store — so register
  accesses are ordered with the memory accesses around them, as Linux
  promises.

When in doubt, use a lock: mutex(9) entry and exit are acquire and
release.  Lock-free code needs a reason, a comment saying which
release pairs with which acquire, and a stress test.

## Further reading

atomic_ops(3), atomic_loadstore(9), membar_ops(3);
`sys/sys/atomic.h`, `common/lib/libc/atomic/`,
`sys/external/bsd/drm2/include/linux/io.h`; for userland,
[Atomic operations in userland](Atomic-operations-in-userland).
