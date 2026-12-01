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

## Atomics and memory ordering (stub)

- atomic_ops(9) (`atomic_inc_uint`, `atomic_cas_*`, `atomic_*_nv`),
  atomic_loadstore(9) (`atomic_load_relaxed`, `_acquire`, `_consume`,
  `atomic_store_relaxed`, `_release`), membar_ops(9)
  (`membar_acquire`, `membar_release`, `membar_sync`).
- Linux: `atomic_t`/`atomic64_t` and their operations, `READ_ONCE`/
  `WRITE_ONCE`, `smp_load_acquire(p)`/`smp_store_release(p, v)` (take
  pointers), `smp_mb()` and friends.
- Compat: `<linux/atomic.h>`, `<linux/compiler.h>`, `<asm/barrier.h>`;
  the release/acquire pattern used to publish an error before a count
  (fence arrays) as a worked example.

## Further reading

style(9), mutex(9), condvar(9), rwlock(9), spl(9), pserialize(9),
psref(9), localcount(9), xcall(9), callout(9), softint(9),
workqueue(9), atomic_ops(9), atomic_loadstore(9), membar_ops(9);
`sys/kern/kern_lock.c` (`assert_sleepable`), `sys/kern/subr_xcall.c`,
`sys/external/bsd/common/linux/linux_rcu.c`.
