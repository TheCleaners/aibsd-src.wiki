# Kernel programming basics

*Part III of the [system development guide](Home).*

The rules every kernel programmer has to know before touching a
driver: in which context code runs and what it may do there, how to
lock, how to read shared data without locks, how to defer work, and
how memory ordering is spelled.  Each section gives NetBSD's way,
Linux's way, and how the compat layer maps one onto the other.

## Style and checks

- **KNF** (Kernel Normal Form, style(9)): tabs, function names at the
  start of the line, declarations at the top of blocks, `/* */`
  comments.  Linux code in `dist/` keeps Linux style; aiBSD code
  outside `dist/` uses KNF.
- **Assertions**: `KASSERT(cond)` and `KASSERTMSG(cond, fmt, ...)` are
  checked in kernels built with `options DIAGNOSTIC` (and always in
  rump kernels, which build with it); `KDASSERT` only with `DEBUG`.
  Variables used only in assertions need `__diagused` to avoid
  warnings.  Warnings are errors (`-Werror`) in kernel builds.
- **Errors**: NetBSD functions return positive errno values (`EINVAL`);
  Linux functions return negative ones (`-EINVAL`) or encode them in
  pointers (`ERR_PTR(-ENOMEM)`, `IS_ERR()`, `PTR_ERR()`).  Compat code
  converts at the boundary (`return -error;`).  Linux-only errnos
  (`ERESTARTSYS`, `EPROBE_DEFER`) are defined past NetBSD's `ELAST`.
- **Modules do not see kernel options.**  A kernel is compiled with
  `-D_KERNEL_OPT`, and headers include the generated `opt_*.h` files
  only then; a module is compiled for every kernel of its
  architecture, so it sees none of them.  A header that declares a
  function under `#if defined(SOME_OPTION)` and a do-nothing macro
  otherwise therefore gives modules the macro: their calls compile,
  link and silently do nothing.  When a module needs such a function,
  declare it for `_MODULE` as well, and give kernels without the
  option a real function that does nothing, so the module links
  everywhere (`uao_find_swslot()` and `uao_dropswap_range()` in
  `uvm/uvm_aobj.h` are done this way).  To check what a module really
  calls, list its undefined symbols (`nm -u module.kmod`).

## Execution contexts

Code runs in one of three kinds of context, and the kind decides what
it may do.

| Context | Examples | May sleep? | May take |
|---|---|---|---|
| thread | system calls, kthreads, workqueue work | yes | any lock, `KM_SLEEP` allocations |
| soft interrupt | callouts, softint(9) handlers, network input | no | spin mutexes, `KM_NOSLEEP` |
| hard interrupt | device interrupt handlers | no | spin mutexes at or above its IPL |

Interrupt priority levels (IPLs, spl(9)), lowest to highest:
`IPL_NONE`, the soft levels `IPL_SOFTCLOCK`, `IPL_SOFTBIO`,
`IPL_SOFTNET`, `IPL_SOFTSERIAL`, then `IPL_VM` (most device
interrupts, memory allocation), `IPL_SCHED` (clock, scheduler),
`IPL_HIGH`.  Holding a spin mutex at some IPL blocks interrupts at that
level and below on the CPU.

**"May I sleep here?"**  Sleeping (waiting on a condvar, `kpause`,
`KM_SLEEP`, taking an adaptive mutex that may be held) is allowed only
in thread context, with no spin mutex held, preemption enabled and no
pserialize read section open.  `ASSERT_SLEEPABLE()` checks most of this
(not held spin mutexes; LOCKDEBUG does).  The compat layer's
`sleepable()` (in `linux_sched.c`) tests all of it as a predicate:
`!cpu_intr_p() && !cpu_softintr_p() && pserialize_not_in_read_section()
&& curlwp->l_nopreempt == 0 && MUTEX_NO_SPIN_ACTIVE_P(curcpu())`.

**Linux** has the same three kinds (process context, softirq/tasklet,
hardirq) and the same rule; its code says `might_sleep()` where
NetBSD says `ASSERT_SLEEPABLE()`, and chooses allocation flags by
context (`GFP_KERNEL` may sleep, `GFP_ATOMIC` may not).  The compat
`GFP_*` flags map to `KM_SLEEP`/`KM_NOSLEEP`.

## Locks

**NetBSD.**  One mutex type, mutex(9), in two kinds chosen at
initialization by the IPL:

```c
mutex_init(&sc->sc_lock, MUTEX_DEFAULT, IPL_NONE);	/* adaptive */
mutex_init(&sc->sc_intr_lock, MUTEX_DEFAULT, IPL_VM);	/* spin */
```

An **adaptive** mutex (`IPL_NONE` or a soft IPL) spins while its owner
runs and sleeps otherwise; it may not be taken from hard interrupts.
A **spin** mutex (a hardware IPL) raises the IPL and spins; while one
is held the thread must not sleep.  Sleeping on a condition uses
condvar(9) with a mutex (`cv_wait`, `cv_timedwait_sig`, `cv_broadcast`).
Readers-writer locks are rwlock(9).  With `options LOCKDEBUG`, the
kernel checks lock order and catches freeing memory that holds a live
lock (`MUTEX_NODEBUG` opts a mutex out where that is intended).

**Linux** has distinct types: `struct mutex` (sleeping), `spinlock_t`
(spinning, with `_irq`/`_irqsave` variants that also disable
interrupts), `rwlock_t`, `struct rw_semaphore`, `struct semaphore`,
and wait queues for sleeping on conditions.

**Compat.**  `struct mutex` is an adaptive kmutex; `spinlock_t` a spin
kmutex at `IPL_VM` — the level DRM interrupts are established at
(`IPL_DRM`), so `spin_lock_irqsave` needs no extra work;
`rwlock_t` likewise.  Name clashes are real: Linux's
`mutex_init(struct mutex *)` and NetBSD's `mutex_init(kmutex_t *, type,
ipl)` share a name, so the compat macro dispatches on the argument type
with C11 `_Generic`.  Linux's statically initialized locks
(`DEFINE_MUTEX`) are run through the static-initializer framework
(see "Static initialization" in the [compat layer](Linux-compatibility-layer)
chapter).

## Reading without locks

**NetBSD.**  pserialize(9): readers bracket a short, non-sleeping
section with `pserialize_read_enter()`/`_exit()` (which only block
preemption); a writer unpublishes an object and calls
`pserialize_perform()` to wait until every CPU has passed through a
point outside any read section, after which nobody can still see the
object, and frees it.  psref(9) adds references that may be held
across sleeps; localcount(9) is a sleepable reference count for
objects like devices.

The wait works with **cross-calls**, xcall(9): `xc_broadcast()` runs a
function on every CPU (in a per-CPU thread, or at high priority with
`XC_HIGHPRI`), and `xc_wait()` waits for all of them.  A per-CPU thread
can only run once that CPU has left any section with preemption
disabled, so finishing the cross-call proves every CPU has.  **This is
why a thread that never yields can stall it** — and in a rump kernel,
which never preempts, a spinning thread stalls every grace period and
every `kthread_create` (see [testing](Testing#rump-pitfalls)).

**Linux** uses RCU everywhere: `rcu_read_lock()`/`rcu_read_unlock()`
around readers, `rcu_dereference()` to load a protected pointer,
`rcu_assign_pointer()` to publish, `synchronize_rcu()` to wait for
readers, `call_rcu()`/`kfree_rcu()` to free later.

**Compat.**  `rcu_read_lock()` is `kpreempt_disable()`;
`synchronize_rcu()` is a cross-call to every CPU
(`linux_rcu.c`); `call_rcu()` callbacks are queued for a garbage
collection thread that waits for a grace period and runs them.
`rcu_dereference()` is a consume load, `rcu_assign_pointer()` a
release store.

## Deferring work

| Need | NetBSD | Linux | Compat |
|---|---|---|---|
| run later in a thread | workqueue(9) | workqueue (`queue_work`) | `linux_work.c` on NetBSD threads |
| run after a delay | callout(9) (softint context) | `timer_list`, delayed work | callouts; delayed work arms a callout |
| fine-grained timer | callout with ticks | `hrtimer` | `linux_hrtimer.c` on callouts |
| short work from interrupts | softint(9) | softirq, tasklet, `irq_work` | tasklets and irq_work on softints |
| long-lived thread | kthread(9) | kthread | `linux_kthread.c` (see [threads](Threads-processes-and-tasks)) |
| ordered work items | a dedicated workqueue | `kthread_worker` | an ordered Linux workqueue |

Two callout details matter when emulating Linux timers:
`callout_stop()` does not wait and returns whether the callout had
already fired (its function may be running), while `callout_halt()`
waits for a running function to finish.  Linux's `del_timer_sync` and
`hrtimer_cancel` wait; `hrtimer_try_to_cancel` does not.

### Out of an interrupt handler

A hard interrupt handler runs on whatever thread it interrupted, with
interrupts at its IPL blocked: it may not sleep, because there is no
thread of its own to put to sleep, and it may not wait for anything
that needs a thread or a lower IPL to make progress.  That rules out
more than the obvious `kmem_alloc(KM_SLEEP)` and condvar waits:

- `callout_halt()` waits for a callout running on another CPU, which
  sleeps (it `KASSERT`s `!cpu_intr_p()`);
- `workqueue_wait()`, `xc_wait()`, `pserialize_perform()`, taking an
  adaptive mutex that may be held, detaching devices;
- any function that calls one of these, however deep: a driver's
  "reinitialize the chip" path typically stops its timers and waits for
  them, so it cannot run from the handler either.

The pattern is to note the event in the handler and do the work in a
thread:

```c
/* attach */
workqueue_create(&sc->sc_reset_wq, device_xname(self), foo_reset_work,
    sc, PRI_NONE, IPL_NET, WQ_MPSAFE);

/* interrupt handler */
if (status & FOO_ISR_SYSTEM_ERR) {
	/* only one queued at a time: a work item must not be enqueued twice */
	if (atomic_swap_uint(&sc->sc_reset_pending, 1) == 0)
		workqueue_enqueue(sc->sc_reset_wq, &sc->sc_reset_work, NULL);
}

/* work: thread context, may sleep */
static void
foo_reset_work(struct work *wk, void *arg)
{
	struct foo_softc *sc = arg;
	struct ifnet *ifp = &sc->sc_ec.ec_if;

	mutex_enter(&sc->sc_lock);
	atomic_swap_uint(&sc->sc_reset_pending, 0);
	if (ifp->if_flags & IFF_RUNNING)
		foo_init_locked(sc);		/* stops the callout, waits */
	mutex_exit(&sc->sc_lock);
}

/* detach: wait for queued work, then destroy */
workqueue_wait(sc->sc_reset_wq, &sc->sc_reset_work);
workqueue_destroy(sc->sc_reset_wq);
```

- A `struct work` may be on a queue only once: the flag keeps a second
  interrupt from enqueuing it again before it has run.  The work clears
  the flag first, so an event during the work queues it again.
- The work rechecks the state (`IFF_RUNNING`) under the lock: the
  interface may have been stopped between the interrupt and the work.
- The workqueue's IPL (`IPL_NET`) is the highest IPL from which work is
  enqueued; `WQ_MPSAFE` runs the work without the kernel lock.
- Detach must wait for the work and destroy the queue before freeing
  the softc the work uses.
- softint(9) is the alternative for short work that must not sleep
  either but should leave hard-interrupt context (lower IPL, no
  interrupted thread underneath); it cannot help when the work sleeps.

### `callout_halt` and its interlock

`callout_halt(c, interlock)` stops a callout and, if its function is
running on another CPU, waits for it to return.  Stopping a callout
while holding the lock the callout function takes deadlocks: the
function waits for the lock, and the caller waits for the function.
The second argument breaks the cycle: if `callout_halt` has to wait, it
releases `interlock` (which the caller must hold), sleeps until the
function has returned, and takes `interlock` again before returning
(`callout_wait()` in `kern_timeout.c`).  So a driver whose tick
function takes `sc_lock` stops it with

```c
callout_halt(&sc->sc_tick, &sc->sc_lock);	/* sc_lock held */
```

and must assume, after the call, that anything `sc_lock` protects may
have changed while it was released.  With `NULL`, the caller must not
hold any lock the callout takes.  Neither form is allowed in interrupt
context.

## Atomics and memory ordering

Two problems hide behind "lock-free" code, and both bite.

**Atomicity.**  `x++` on shared memory is a load, an add and a store;
two CPUs can interleave them and lose an increment.  Atomic operations
do the whole read-modify-write indivisibly: atomic_ops(9)
(`atomic_inc_uint`, `atomic_add_int_nv` returning the new value,
`atomic_cas_uint(p, old, new)` returning what was there,
`atomic_swap_*`).  Plain loads and stores of shared variables should
also be marked — atomic_loadstore(9) `atomic_load_relaxed(p)` /
`atomic_store_relaxed(p, v)` — so the compiler neither tears them nor
caches them in a register.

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
consumer's later reads.  The fences membar_ops(9) `membar_release()` /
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
- **Announcing before publishing** (a test bug, `linux_sched_test.c`).
  Two threads registered: each incremented a "ready" counter (which
  also gave it its slot number), then stored its task pointer in that
  slot.  The partner, seeing the count, used the slot — sometimes
  before the pointer was there: 42 crashes in 100 runs.  Fix: take the
  slot number from a separate counter, store the pointer, then
  `membar_release()`, then increment "ready"; the reader loads "ready"
  with `atomic_load_acquire`.  The rule: **publish, then announce** —
  and the release/acquire pair makes the order hold on every CPU.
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

style(9), mutex(9), condvar(9), rwlock(9), spl(9), pserialize(9),
psref(9), localcount(9), xcall(9), callout(9), softint(9),
workqueue(9), atomic_ops(9), atomic_loadstore(9), membar_ops(9);
`sys/kern/kern_lock.c` (`assert_sleepable`), `sys/kern/subr_xcall.c`,
`sys/external/bsd/common/linux/linux_rcu.c`.
