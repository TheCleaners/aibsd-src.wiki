*Part B3, chapter 3 (The kernel: concurrency) · previous: [Locks and synchronization](Locks-and-synchronization) · [contents](Home) · next: [Futexes](Futexes)*

# Reading without locks

This chapter builds on [Locks and synchronization](Locks-and-synchronization)
and [Atomics and memory ordering](Atomics-and-memory-ordering).

Locks cost a shared cache line that every reader writes.  For data read
on every packet or every system call and changed rarely (routing
tables, interface lists, file system mounts), NetBSD has three
mechanisms, each a different trade between how long a reader may hold
on and what it costs to wait for readers.

## pserialize(9): short read sections

A reader brackets a short,
non-sleeping section with `s = pserialize_read_enter()` and
`pserialize_read_exit(s)`.  Entering raises the CPU to
`IPL_SOFTSERIAL` (`sys/kern/subr_pserialize.c`), which also blocks
preemption, and touches only CPU-local state: no shared write at all.
A writer, under its own lock, unpublishes the object (removes it from
the list, with a release store), then calls `pserialize_perform()`,
which waits until every CPU has passed through a point outside any
read section.  After that, no reader can still hold a pointer to the
object, and the writer frees it.  npf replaces its whole
configuration this way, with one pointer store and one wait
([npf](npf-the-packet-filter#replacing-a-configuration-while-packets-flow)).

The wait is a **cross-call**, xcall(9): `pserialize_perform()` runs
`xc_barrier(XC_HIGHPRI)`, which makes every CPU run an empty function
in a softint at `IPL_SOFTSERIAL` (`sys/kern/subr_xcall.c`).  A CPU can
run it only once its IPL drops below that level, that is, once it has
left any read section, so the cross-call finishing proves that every
CPU has.  Low-priority cross-calls (`xc_broadcast` without
`XC_HIGHPRI`) run in a bound kthread per CPU instead.  **This is why a
thread that never yields can stall it** — and in a rump kernel,
which never preempts, a spinning thread stalls every grace period and
every `kthread_create` (see [testing](Testing#rump-pitfalls)).

## Deferred frees: `pserialize_defer()` (aiBSD)

Each
`pserialize_perform()` is one grace period, and each grace period is
a high-priority cross-call: an interprocessor interrupt to every CPU,
a softint run on each, and the writer asleep until the last one has
run.  A writer that removes many objects pays that per object; a
writer that may not sleep (in a softint, or inside a read section)
cannot pay it at all.  `pserialize_defer(cb, fn)` hands the free off.
The object embeds a `struct pserialize_cb`; the writer unlinks the
object and queues the callback on its CPU's queue, a lock-free stack,
and returns at once.  It never sleeps, and works from thread or
softint context, inside a read section too (not from a hardware
interrupt).  A reclaimer thread, `pszdefer`, takes every CPU's queue
at once, waits for one grace period that starts after the take (the
same `xc_barrier(XC_HIGHPRI)`), and runs the whole batch in thread
context, with a preemption point between callbacks.  So the cost of
a grace period is shared by every object in the batch: one grace
period per batch, not one per object, and the busier the writers, the
larger the batches.  The grace period must start after the take: a
callback queued while one runs waits for the next batch, because its
CPU may already have passed its quiescent point for the current one
before the object was unlinked, and a reader there may since have
picked the object up.  Each queue is pushed only by its own CPU and
taken whole, never popped one entry at a time, so the lock-free stack
has no ABA problem.

**Why the wakeup goes through a softint.**  The pusher may be inside
a read section or a softint, where taking the reclaimer's adaptive
mutex to signal its condition variable could block.  So the first
push onto an empty queue sets a kick flag (an atomic swap: one kick
per round) and schedules a softint, and the softint takes the lock
and wakes the thread.  The reclaimer clears the flag *before* it takes
the queues, with a full barrier on each side.  A push that the take
misses then finds its queue empty, kicks, and finds the flag clear,
so the softint is scheduled again.  Cleared after the take, the flag
could still be set when such a push looks at it, and the reclaimer
would sleep with work queued: a lost wakeup.

**The barrier: the batch in flight plus one.**
`pserialize_defer_barrier()` waits until every callback queued before
the call has run, before a module that queued callbacks is unloaded
or a pool_cache whose objects they free is destroyed.  With no batch
in flight, the next batch takes every queue, so one batch is enough.
With a batch in flight, its take may have come before the caller's
callbacks were queued; they run in the batch after it, so the barrier
waits for two.  Callbacks queued by callbacks may still be pending
when it returns.  It may not be called from a callback (the reclaimer
would wait for itself; asserted), nor before the reclaimer has started
(a panic: no earlier caller exists to serve, and a synchronous drain
there could not act as a barrier against concurrent callers).  A rump
kernel without threads has no grace periods at all,
`pserialize_perform()` included, and does not start the reclaimer.
`vmstat -e` counts the batches and the callbacks (group
`pserialize`).  Each batch's size goes to the SDT probe
`sdt:kernel:pserialize:defer-batch` (`arg0`: the callbacks in the
batch), whose distribution dtrace(1) gives:

```
dtrace -n 'sdt:kernel:pserialize:defer-batch { @ = quantize(arg0); }'
```

A maximum hides the tail, and the distribution of batch sizes is what
a back-pressure decision needs.

Two models check the protocol
([Models of kernel protocols](Models-of-kernel-protocols)):
`kern/PszDefer.tla`, for readers against frees (no reader holds a
freed object; every unlinked object is freed), and
`kern/PszDeferKick.tla`, for the wakeup and the barrier (every queued
callback runs; a barrier that returned has seen its callbacks run;
every barrier returns).  The test `tests/modules/t_pszdefer` runs
readers and writers on every CPU through the `psz_tester` module.
What is still to come -- pool_cache integration, the LinuxKPI's
`call_rcu()` on top of it, references for long sleeping readers -- is
[core change 89](Backlog#netbsd-core-changes).

## psref(9): references held across sleeps, on one CPU

A reader
finds the object in a pserialize read section, takes a passive
reference with `psref_acquire()`, leaves the section, and may then
sleep while holding the reference.  The reference is recorded on the
current CPU, so it is cheap, but the thread must stay on that CPU
(`curlwp_bind()`) and may not hand the reference to another thread.
The writer's `psref_target_destroy()` waits until all references are
gone.  The network stack uses it for interfaces and routes.

**How the destroyer waits** (`subr_psref.c`).  References are not
counts but entries on a per-CPU list, kept in the holder's own frame.
`psref_target_destroy()` marks the target as going, then asks every
CPU, by a high-priority cross-call at the class's IPL, whether an
entry for the target is on its list; while one is, it sleeps for a
tick and asks again.  The wakeup a release sends only shortens that
sleep.  Once the target is marked, a new `psref_acquire()` on it is a
programming error (asserted), not a failure: callers stop new
references first, by taking the object off its list and waiting for
readers ([cross-calls](Execution-contexts-and-deferred-work#how-the-layers-are-built)).

## localcount(9): references across sleeps and CPUs

Per-CPU
counters, so taking and dropping a reference costs no shared write,
and references may migrate between CPUs.  Draining is expensive (a
cross-call plus a wait), and each object costs eight bytes per CPU, so
it suits objects of which there are a few dozen, such as devices
(`device_acquire()` in `subr_autoconf.c`) and device switch entries
(`cdevsw_lookup_acquire()` in `subr_devsw.c`), not thousands.

**How the drainer waits** (`subr_localcount.c`).
`localcount_drain()` hangs a pointer to a total *in its own frame* into
the object (`lc_totalp`) and sends a low-priority cross-call; each CPU
adds its count to the total.  From then on every release sees the
pointer and lowers the total itself, under the interlock, and the
drainer sleeps until the total is zero.  A per-CPU count may be
negative, since a reference may be dropped on another CPU than the one
it was taken on; only the sum means anything.  Draining does not stop
new references, so acquiring is stopped before the drain.

**Two stages: a grace period, then a drain.**  Hooks into modules
(`kern_module_hook.c`) show the pattern once.  A caller tests a flag
and takes a localcount inside one pserialize read section
(`module_hook_tryenter()`), then calls into the module outside it.
Unhooking clears the flag, waits for the read sections
(`pserialize_perform()`), then drains the count.  The grace period
covers those who are only looking; the drain covers those who got in.
Device switch entries and devices are looked up the same way.

Plain atomic reference counts (`atomic_inc_uint`, `atomic_dec_uint_nv`)
remain the right tool when references move between threads freely and
contention is low.

## An unlocked read of flags is a snapshot

Fast paths often read a
word of flags without its lock, to skip the lock when nothing is to
be done.  The reasoning that makes that safe usually covers one
direction only: a flag **set** after the read is caught later (setting
it also posts an AST, so the thread comes down the path again).  A flag
**cleared** after the read is not: the thread takes the lock and acts
on what it read, which is no longer true.  Whatever the decision
depends on is read again under the lock before acting on it.

`lwp_userret()` is the example.  An LWP created suspended
(`_lwp_create` with `LWP_SUSPENDED`) is made runnable with
`LW_WSUSPEND` set and suspends itself on its way to user space, after
reading `l_flag` without locks.  `lwp_continue()`, under `p_lock` and
the LWP lock, clears `LW_WSUSPEND` and wakes the LWP only if it is
already `LSSUSPENDED`.  A continue that lands between the unlocked
read and the LWP taking `p_lock` clears the flag, finds nothing to
wake, and the LWP then suspends itself for good.
`pthread_create()` with `PTHREAD_EXPLICIT_SCHED` does exactly that
sequence -- create suspended, set the scheduling parameters, continue
-- so without a second look such a thread can fail to start, and
`pthread_join()` on it waits for ever.  The suspend path checks
`LW_WSUSPEND` again under both locks and goes on if it is gone
(`tests/lib/libpthread/t_explicit_sched`; model
`tests/models/kern/LwpContinue.tla`, property NotLost).  The comment on
the unlocked read reasons about flags being set only.  Such a race
needs nothing but timing, so a change in interrupt timing anywhere can
turn a rare loss into a common one.

## Linux and the compat layer

Linux uses RCU everywhere: `rcu_read_lock()`/`rcu_read_unlock()`
around readers, `rcu_dereference()` to load a protected pointer,
`rcu_assign_pointer()` to publish, `synchronize_rcu()` to wait for
readers, `call_rcu()`/`kfree_rcu()` to free later.

**Compat.**  `rcu_read_lock()` is `kpreempt_disable()`;
`synchronize_rcu()` is a low-priority cross-call to every CPU
(`linux_rcu.c`), which runs in each CPU's cross-call thread and so
waits for every section with preemption disabled; `call_rcu()`
callbacks go onto one list under one lock, for a garbage-collection
thread that waits for a grace period and runs them.  pserialize's
high-priority cross-call runs in a softint, which a section with only
preemption disabled does not hold off, so its grace period does not
cover these readers.
`rcu_dereference()` is a consume load, `rcu_assign_pointer()` a
release store.

## Further reading

pserialize(9), psref(9), localcount(9), xcall(9);
`sys/kern/subr_pserialize.c`, `sys/kern/subr_psref.c`,
`sys/kern/subr_localcount.c`, `sys/kern/subr_xcall.c`,
`sys/external/bsd/common/linux/linux_rcu.c`; the models in
[Models of kernel protocols](Models-of-kernel-protocols).
