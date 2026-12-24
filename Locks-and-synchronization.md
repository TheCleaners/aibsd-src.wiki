*Part B3, chapter 2 (The kernel: concurrency) · previous: [Atomics and memory ordering](Atomics-and-memory-ordering) · [contents](Home) · next: [Reading without locks](Reading-without-locks)*

# Locks and synchronization

Which lock to use, how to wait for a condition, how to order locks,
and the one global lock that code not yet made MP-safe still runs
under.  It builds on
[Execution contexts](Execution-contexts-and-deferred-work#execution-contexts)
(which context may take which lock) and on
[Atomics and memory ordering](Atomics-and-memory-ordering) (what a
lock's acquire and release guarantee); reading shared data without a
lock is the next chapter, [Reading without locks](Reading-without-locks).

## mutex(9)

**NetBSD.**  One mutex type, mutex(9), in two kinds chosen at
initialization by the IPL:

```c
mutex_init(&sc->sc_lock, MUTEX_DEFAULT, IPL_NONE);	/* adaptive */
mutex_init(&sc->sc_intr_lock, MUTEX_DEFAULT, IPL_VM);	/* spin */
```

An **adaptive** mutex (`IPL_NONE` or a soft IPL) protects data shared
between threads, and between threads and soft interrupts.  A thread
that finds it held spins as long as the owner is running on another
CPU, since the owner will likely release it soon, and sleeps on a
turnstile otherwise (`mutex_vector_enter()` and `mutex_oncpu()` in
`sys/kern/kern_mutex.c`, `sys/kern/kern_turnstile.c`).  The turnstile
lends the sleeper's priority to the owner, so a low-priority owner is
not starved by the threads waiting for it.  An adaptive mutex may not
be taken from a hard interrupt.

A **spin** mutex (`IPL_VM`, `IPL_SCHED`, `IPL_HIGH`) protects data
shared with a hard interrupt handler.  Taking it raises the IPL to
the mutex's level and busy-waits.  Its holder must not sleep, and so
must not take an adaptive mutex or any other sleeping lock; hold it
only for a few instructions.  Its IPL must be at least that of every
interrupt handler that takes it.  How the IPL is raised and restored
across nested spin mutexes, and why a CPU rather than a thread owns
one: [Spin mutexes, adaptive mutexes and the IPL](LWPs-their-locks-and-sleep-queues#3-spin-mutexes-adaptive-mutexes-and-the-ipl).

Rules that hold for both:

- A mutex is not recursive.  Taking one you hold deadlocks
  (`LOCKDEBUG` reports "locking against myself").
- `mutex_owned(&m)` is for assertions only, never for locking
  decisions.  For a spin mutex it says only that some code on this CPU
  may hold it, so it cannot assert that a spin mutex is *not* held.
- `mutex_init()` may sleep; initialize locks in `attach` or at module
  load, not in interrupt context.  `mutex_destroy()` the lock before
  freeing the memory it lives in.
- Mutex entry and exit are acquire and release barriers
  ([Atomics and memory ordering](Atomics-and-memory-ordering)): data written under a mutex
  is visible to the next holder.

## condvar(9): waiting for a condition

A thread that must wait until something becomes true sleeps on a
condition variable, with the mutex that protects the condition as its
*interlock*:

```c
mutex_enter(&sc->sc_lock);
while (sc->sc_busy) {				/* always a loop */
	error = cv_wait_sig(&sc->sc_cv, &sc->sc_lock);
	if (error)				/* EINTR or ERESTART */
		goto out;
}
sc->sc_busy = true;
out:
mutex_exit(&sc->sc_lock);

/* the other side */
mutex_enter(&sc->sc_lock);
sc->sc_busy = false;
cv_broadcast(&sc->sc_cv);
mutex_exit(&sc->sc_lock);
```

- `cv_wait` releases the mutex only once the thread is on the sleep
  queue, and takes it again before returning.  That closes the window
  between testing the condition and sleeping: the waker must hold the
  mutex to change the condition, so it cannot signal in between.
- **Always wait in a loop.**  Wakeups can be spurious, and another
  thread may have consumed the condition between the wakeup and the
  return.  Re-check under the mutex.
- `cv_wait` cannot be interrupted and must be kept short (the
  manual says under a second).  Waits a user can be stuck in use
  `cv_wait_sig`, which returns `EINTR`, or `ERESTART` if the signal's
  handler asked for restart; pass that error straight back from the
  system call, and `syscall()` restarts it.  `cv_timedwait` returns
  `EWOULDBLOCK` on timeout.
- `cv_signal` wakes one waiter and `cv_broadcast` all.  Change the
  condition and signal with the mutex held, or immediately after
  releasing it.

`kpause(wmesg, intr, ticks, mtx)` sleeps for a time with no condition
to wait for; `mtx`, if given, is released for the sleep.  The old
`tsleep`/`wakeup` interface still exists, but new code uses condvars.

## rwlock(9)

Readers-writer locks let many readers in at once, or one writer:
`rw_enter(&l, RW_READER)` or `RW_WRITER`, `rw_exit`.  They are
sleeping locks, never usable from interrupts.  `rw_tryupgrade` turns a
read hold into a write hold only if no one else holds it; when it
fails, release, take the write lock, and re-check what you read,
since it may have changed in between.  A read lock pays off only when
reads are frequent, long and rarely overlap writes; otherwise a mutex
is cheaper.

A read hold is not recursive either.  Once a writer waits, the lock
word carries `RW_WRITE_WANTED`, and a new reader waits behind it
(`rw_vector_enter()`); a thread that already holds a read lock and
asks for it again waits for a writer that waits for the first hold.
How a release hands the lock to the next holders is in
[Turnstiles](LWPs-their-locks-and-sleep-queues#turnstiles).

## Before the system is warm: who excludes whom

While the kernel is `cold`, code often assumes one CPU and protects
shared state by raising the interrupt level alone.  That holds only
while exactly one thread runs.  The entropy pool is an example of
doing it properly (`kern_entropy.c`): while cold, samples go straight
into the global pool, and exclusive access to it is **the global
entropy lock together with the raised interrupt level**
(`entropy_cold_enter()`, `entropy_cold_exit()`):

- the lock is taken once it exists (before `entropy_init()` only one
  thread runs) and unless the caller is a hard interrupt handler,
  which meets only the thread it interrupted and is kept out by the
  interrupt level;
- it is taken *before* the level is raised, so nobody waits for an
  adaptive lock with interrupts blocked;
- each function reads `cold` once and releases what it took, since
  another thread may clear `cold` in between (the booting thread does);
- a caller that may hold spin locks (`entropy_enter_intr()`) only tries
  the lock and drops the sample if it is taken, and a sample is
  dropped whole or entered and counted under one hold;
- around a source's callback the lock and the level are given up, so
  the callback can take the lock itself at the low level.

On hardware this changes nothing, since the boot CPU is alone while
cold; it matters where threads run while cold, as in a rump kernel,
whose clock thread enters samples while another thread uses the pool.
`tests/models/kern/EntropyCold.tla` models the clock thread, an
extracting thread and the booting thread.

## Lock order

Two locks taken in opposite orders by two threads deadlock.  NetBSD
does not check lock order at run time: there is no lock-order witness
in the kernel (adding one is core change 94 in the
[Backlog](Backlog#netbsd-core-changes)).  The order is part of the
design and lives in a "Lock order" comment at the top of the file (`sys/kern/vfs_bio.c`: `bufcache_lock` before
each buffer's `b_objlock`; `kern_event.c`, `sys_futex.c` and
`uvm_aobj.c` have longer ones; the scheduler's spin locks are ordered in
`kern_lwp.c`, see [Lock order](LWPs-their-locks-and-sleep-queues#7-lock-order-and-what-lockdebug-checks)),
and a deadlock shows up as threads stuck with the wait message `mutex`
or `rwlock` (blocked on a turnstile) or a condvar's wait message in
`ps`, analysed with ddb's
`show all locks` (with `LOCKDEBUG`) and `show lock <address>`
([Finding a deadlock](Debugging-the-kernel#finding-a-deadlock)).  The
practical rules: take locks in one global order (outer subsystem
before inner object, parent before child), never call out to code
that may take your callers' locks while holding your own, and drop
locks before calling into another subsystem when you can.

What `LOCKDEBUG` does check (`sys/kern/subr_lockdebug.c`): recursion
("locking against myself"), sleeping locks taken from interrupts,
locks held where the thread sleeps (`lockdebug_barrier()`: "spin
lock held", "sleep lock held"), releasing a lock one does not own, and
freeing memory that contains a live lock (`lockdebug_mem_check()`,
from `kmem_free` and `pool_put`).  `MUTEX_NODEBUG` opts a mutex out
where that is intended.  lockstat(8) measures contention.

**Linux** has distinct types: `struct mutex` (sleeping), `spinlock_t`
(spinning, with `_irq`/`_irqsave` variants that also disable
interrupts), `rwlock_t`, `struct rw_semaphore`, `struct semaphore`,
and wait queues for sleeping on conditions.  Its lockdep does check
order at run time.

**Compat.**  `struct mutex` is an adaptive kmutex; `spinlock_t` a spin
kmutex at `IPL_VM` — the level DRM interrupts are established at
(`IPL_DRM`), so `spin_lock_irqsave` needs no extra work;
`rwlock_t` likewise.  Name clashes are real: Linux's
`mutex_init(struct mutex *)` and NetBSD's `mutex_init(kmutex_t *, type,
ipl)` share a name, so the compat macro dispatches on the argument type
with C11 `_Generic`.  Linux's statically initialized locks
(`DEFINE_MUTEX`) are run through the static-initializer framework
(see "Static initialization" in the [compat layer](Linux-compatibility-layer)
chapter).  Linux wait queues are built on condvars
([compat layer](Linux-compatibility-layer#wait-queues--linuxwaith-linux_waitc)).

## The kernel lock

NetBSD was once single-threaded in the kernel,
and one global spin lock, `kernel_lock` (`KERNEL_LOCK()`,
`sys/kern/kern_lock.c`), still serializes code that has not declared
itself safe without it.  It is taken for you around anything not
marked MP-safe: an interrupt handler at `IPL_VM` registered without
the MP-safe flag (`intr_biglock_wrapper()` in
`sys/arch/x86/x86/intr.c`), a callout without `CALLOUT_MPSAFE`, a
softint without `SOFTINT_MPSAFE`, a kthread without `KTHREAD_MPSAFE`,
a workqueue without `WQ_MPSAFE`, a character device without
`D_MPSAFE` in its `cdevsw`, every vnode operation on a file system
whose mount lacks `IMNT_MPSAFE` (`vop_pre()` in
`sys/kern/vnode_if.c`; NFS is one).  It is released while its holder sleeps
and taken again on wakeup (`sleepq_enter()` and `sleepq_block()` in
`sys/kern/kern_sleepq.c`), so it protects only the stretches between
sleeps.  New code does its own locking and sets the flags.

## Further reading

mutex(9), condvar(9), rwlock(9), lockstat(8), options(4)
(`LOCKDEBUG`); `sys/kern/kern_mutex.c`, `sys/kern/kern_condvar.c`,
`sys/kern/kern_rwlock.c`, `sys/kern/kern_lock.c` (the kernel lock),
`sys/kern/kern_sleepq.c`, `sys/kern/subr_lockdebug.c`,
`sys/kern/vnode_if.c` (`vop_pre`).  What lies under condvars and
turnstiles: [LWPs, their locks and sleep queues](LWPs-their-locks-and-sleep-queues).
Removing the kernel lock from
NFS and the network stack is a [Roadmap](Roadmap#storage-and-networking-gaps)
track and core change 88 in the [Backlog](Backlog#netbsd-core-changes).
