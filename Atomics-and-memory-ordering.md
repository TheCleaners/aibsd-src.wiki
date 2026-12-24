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

## The operations

atomic_ops(3) (`sys/sys/atomic.h`, implemented per CPU in
`common/lib/libc/arch/*/atomic/`, the same code for the kernel and
libc) provides, for 32-bit, 64-bit, `int`, `long` and pointer types:

| Family | Effect | Returns |
|---|---|---|
| `atomic_add_*`, `atomic_inc_*`, `atomic_dec_*` | arithmetic | nothing; the `_nv` forms return the new value |
| `atomic_and_*`, `atomic_or_*` | bit operations | likewise |
| `atomic_swap_*` | store a new value | the old value |
| `atomic_cas_*(p, old, new)` | store `new` if `*p == old` | what `*p` held; equal to `old` means success |

**They imply no ordering.**  An atomic operation is indivisible but
orders nothing around it: code that publishes data with one needs a
barrier before it, code that consumes data after one needs a barrier
after it.  On x86 every locked instruction happens to be a full
barrier (`__HAVE_ATOMIC_AS_MEMBAR`), which makes missing barriers
invisible there and wrong everywhere else; write the barriers anyway.
`__HAVE_ATOMIC64_OPS` says whether 64-bit operations exist: on the
64-bit ports, on ARMv6 and later, and on i386, where the kernel patches
in `cmpxchg8b` and libc falls back to a restartable sequence on a 486.

The operations are out-of-line functions, one call each.  On x86 they
are `lock`-prefixed instructions; on aarch64 load-exclusive /
store-exclusive loops (the ARMv8.1 LSE instructions are used only by
the helpers for compiler-generated C11 atomics, which pick them at run
time).  A `cas` loop on a contended line is the most expensive thing
in lock-free code; a per-CPU counter summed on read
(percpu(9)) avoids it.  Inlining the operations, and using LSE and
`ldar`/`stlr` on aarch64, is [Backlog](Backlog#netbsd-core-changes)
row 146.

## Loads and stores

atomic_loadstore(9):

| Operation | Meaning |
|---|---|
| `atomic_load_relaxed(p)`, `atomic_store_relaxed(p, v)` | one indivisible access, no ordering; the compiler may not tear, merge or repeat it |
| `atomic_load_acquire(p)` | the load happens before every later load and store |
| `atomic_store_release(p, v)` | every earlier load and store happens before the store |
| `atomic_load_consume(p)` | ordered only for accesses that depend on the loaded value (a pointer to follow); cheaper than acquire on CPUs that need a barrier for it |

They take a pointer to an object of at most pointer size, aligned to
its size (checked at compile time and with `KASSERT`); 64-bit objects
on 32-bit ports cannot be loaded or stored atomically this way.  They
are written with `volatile` accesses and the barrier functions below,
not with the compiler's C11 built-ins.  Under KCSAN they are
instrumented, which is how a marked access tells the race detector
that a race is intended.

## Barriers

membar_ops(3):

| Barrier | Orders | x86-64 | aarch64 |
|---|---|---|---|
| `membar_acquire()` | earlier loads before later loads and stores | nothing (compiler only) | `dmb ishld` |
| `membar_release()` | earlier loads and stores before later stores | nothing (compiler only) | `dmb ish` |
| `membar_sync()` | everything before everything, including store before load | locked `add` | `dmb ish` |
| `membar_producer()` | stores before stores | nothing | `dmb ishst` |
| `membar_consumer()` | loads before loads | nothing | as acquire |
| `membar_datadep_consumer()` | dependent loads (only Alpha needs it) | nothing | nothing |

`membar_enter()` and `membar_exit()` are deprecated (aliases of
`membar_sync()` and `membar_release()`); new code uses acquire and
release.  `__insn_barrier()` stops only the compiler, for ordering
seen by something that is not another CPU's cache, such as the same CPU
in an interrupt, or an MMU reading the page tables.

Only `membar_sync()` orders a store before a later load.  That is what
Dekker-style handshakes need ("I set my flag, then check yours"): with
release and acquire alone both CPUs can see the other's flag clear.
Most code never needs it; locks and condition variables do the
handshakes.

## Patterns

**Reference counts.**  The thread that drops the last reference must
see everything the other holders wrote before they dropped theirs:

```c
membar_release();
if (atomic_dec_uint_nv(&obj->refcnt) > 0)
	return;
membar_acquire();
destroy(obj);
```

Credentials (`kauth_cred_free()`) and mbuf external storage
(`m_ext_free()`) are written this way.

**Publication.**  Fill an object, then make it reachable with a
release store (`atomic_store_release(&head, obj)`); readers load the
pointer with acquire or consume and follow it.  Freeing a published
object needs more than ordering: no reader may still hold it, which is
what pserialize(9) and its relatives are for
([Reading without locks](Reading-without-locks)).

**Snapshots of many words.**  Statistics too large for one atomic load
use a sequence number: the writer makes it odd, `membar_producer()`,
writes, `membar_producer()`, makes it even; the reader reads it, then
`membar_consumer()`, the data, `membar_consumer()`, and the number
again, and retries if it was odd or changed (the example in
membar_ops(3)).

## Linux names and worked examples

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

## Rules

1. Every shared variable accessed without a lock is accessed with an
   atomic operation or an `atomic_load_*` / `atomic_store_*`; never a
   plain access.
2. Every barrier pairs with another on the other side; the comment at
   each says which.
3. An atomic read-modify-write is not a barrier; add the barrier it
   needs.
4. Prefer a lock, then release/acquire; `membar_sync()` only with a
   written reason.
5. Test lock-free code on a weakly ordered CPU (aarch64), not only on
   x86.

## Further reading

atomic_ops(3), atomic_loadstore(9), membar_ops(3), percpu(9);
`sys/sys/atomic.h`, `common/lib/libc/atomic/`,
`sys/external/bsd/drm2/include/linux/io.h`; for userland,
[Atomic operations in userland](Atomic-operations-in-userland).
