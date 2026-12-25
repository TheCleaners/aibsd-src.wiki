*Part B2, chapter 1 (The kernel: execution) · previous: [Architecture overview](Architecture-overview) · [contents](Home) · next: [Interrupts, traps and soft interrupts](Interrupts-traps-and-soft-interrupts)*

# Execution contexts and deferred work

Every line of kernel code runs in some context: a thread, a soft
interrupt or a hard interrupt.  The context decides what the code may
do -- sleep, take which locks, touch user memory -- and most of the
kernel's ways of deferring work exist to move work from a context
that may not do something into one that may.  This chapter builds on
[Kernel programming basics](Kernel-programming-basics#how-control-enters-the-kernel);
the locks named here are in
[Locks and synchronization](Locks-and-synchronization).

## Execution contexts

Code runs in one of three kinds of context, and the kind decides what
it may do.

| Context | Examples | May sleep? | May take | User memory? |
|---|---|---|---|---|
| thread | system calls, kthreads, workqueue work, `attach` | yes | any lock, `KM_SLEEP` | yes, in a system call (the caller's) |
| soft interrupt | callouts, softint(9) handlers, network input | no; may block briefly on an adaptive mutex | adaptive and spin mutexes, `KM_NOSLEEP`, `pool_cache` | no |
| hard interrupt | device interrupt handlers | no | spin mutexes at or above its IPL | no |

**Interrupt priority levels** (IPLs, spl(9)), lowest to highest:
`IPL_NONE`, the soft levels `IPL_SOFTCLOCK`, `IPL_SOFTBIO`,
`IPL_SOFTNET`, `IPL_SOFTSERIAL`, then `IPL_VM` (most device
interrupts, memory allocation; `IPL_BIO`, `IPL_NET` and `IPL_TTY` are
historical aliases of it, `sys/sys/intr.h`), `IPL_SCHED` (clock, scheduler),
`IPL_HIGH`.  A CPU running at some IPL takes no interrupts at that
level or below.  Holding a spin mutex raises the CPU to the mutex's
IPL, which is how a thread and an interrupt handler that share data
keep the handler from running on the same CPU while the thread holds
the lock (it would spin forever on a lock its own CPU holds).

**Soft interrupts have a thread but should not use it.**  A softint
runs in a dedicated thread bound to its CPU (`sys/kern/kern_softint.c`
explains the design).  On ports with fast softints it borrows the CPU
from the interrupted thread without a full context switch, and only
becomes a real thread if it blocks.  So a softint *may* block
briefly on an adaptive mutex, but everything else at its level waits
meanwhile: it may not sleep on a condition variable, wait for memory,
or do anything long.  It has no address space of its own, so it may
not touch user memory.  Callouts run in the `IPL_SOFTCLOCK` softint.

**Hard interrupts have no thread.**  A handler runs on top of
whatever the CPU was doing.  There is no thread of its own to put to
sleep, so it may not sleep or block, and taking an adaptive mutex
there is a bug (`LOCKDEBUG` reports "acquiring sleep lock from
interrupt context").

**Telling which context a line runs in.**  Follow the call graph back
to its entry: who calls this function, and who calls them, until you
reach a system call, an interrupt handler (`pci_intr_establish_xname`,
`intr_establish` callers), a softint or callout function, or a
thread.  Conventions help: a function named `*_locked` or with a
`KASSERT(mutex_owned(&sc->sc_lock))` at the top is called with that
lock held; `*_intr` functions are interrupt handlers.  At run time,
`cpu_intr_p()` is true in a hard interrupt and `cpu_softintr_p()` in a
soft one, and `curlwp` is the thread whose stack is in use (in a hard
interrupt, the interrupted one).

**"May I sleep here?"**  Sleeping (waiting on a condvar, `kpause`,
`KM_SLEEP`, taking an adaptive mutex that may be held) is allowed only
in thread context, with no spin mutex held, preemption enabled and no
pserialize read section open.  `ASSERT_SLEEPABLE()`
(`assert_sleepable()` in `sys/kern/kern_lock.c`) panics in a hard or
soft interrupt, in the idle loop and in a pserialize read section;
held spin mutexes are caught by `LOCKDEBUG` at the sleep itself.  The
compat layer's `linux_can_sleep()` (`drm2/linux/linux_sched.c`) asks
the whole question as a predicate, for Linux code that chooses its
behaviour by context: false in a hard or soft interrupt, in a
pserialize read section, with preemption disabled, or with a spin
mutex held on this CPU (`MUTEX_NO_SPIN_ACTIVE_P()`); true while
`cold`.

**While the kernel is `cold`.**  Until `configure2()` starts the
clocks (`sys/kern/init_main.c`), the global `cold` is 1, and sleeps
return at once (`sleepq_dontsleep()` in `sys/sys/sleepq.h`): there is
no clock to wake a sleeper.  Drivers attached at boot that must wait
for hardware use `delay(9)`, a busy-wait, while `cold`, and
`kpause()` or a condvar afterwards; a driver that only sleeps waits
no time at all during boot.  The same holds after a panic.

Code not marked MP-safe -- an interrupt handler, callout, softint,
kthread or workqueue established without its MP-safe flag, a device
without `D_MPSAFE`, a file system without `IMNT_MPSAFE` -- runs under
the [kernel lock](Locks-and-synchronization#the-kernel-lock).

**Linux** has the same three kinds (process context, softirq/tasklet,
hardirq) and the same rule; its code says `might_sleep()` where
NetBSD says `ASSERT_SLEEPABLE()`, and chooses allocation flags by
context (`GFP_KERNEL` may sleep, `GFP_ATOMIC` may not).  The compat
`GFP_*` flags map to `KM_SLEEP`/`KM_NOSLEEP`.

## Time

The whole path from clock to scheduler -- timecounters, clock
interrupts, the tick, callouts, sleeps, user timers and how the
scheduler picks a thread -- is in
[Time, timers and scheduling](Time-timers-and-scheduling); the points
below are what a driver writer needs first.

- `hz` clock interrupts per second drive `hardclock()`; `getticks()`
  counts them.  Callouts and timeouts are in ticks; `mstohz(ms)`
  converts.  Where a port has one-shot timers under clockintr(9) (x86),
  `hardclock()` is one event on a per-CPU queue of clock events rather
  than the timer's own period
  ([layer 1 of the timer plan](Plan-high-resolution-timers-and-realtime#layer-1-clock-interrupt-queues)).
- **Idle CPUs stop the tick** there: an idle CPU parks its hardclock
  until the first tick callout on its wheel needs it, so no CPU in
  particular counts ticks.  `getticks()` is kept by the time: every
  ticking CPU raises it to the count of its own period, and while no
  CPU ticks a read computes it from the time.  It stays monotone and
  never runs ahead of the time, but it is not "one more per
  interrupt": code that counts its own hardclock calls, or expects a
  callout per tick on an idle CPU, is wrong.  A callout scheduled
  onto a stopped CPU wakes it if due before its parked hardclock
  ([idle CPUs without a tick](Plan-high-resolution-timers-and-realtime#idle-cpus-without-a-tick)).
- **Due at a time rather than a tick**: `callout_schedule_ns(c, when,
  slack)` and `callout_reset_ns()`, `kpause_ns()`,
  `cv_timedwait_ns()` and `cv_timedwait_sig_ns()` take an absolute
  deadline in nanoseconds of uptime (`callout_nsecuptime()` plus the
  duration) and a slack: not before `when`, by `when + slack` as far
  as the hardware goes.  Where clockintr runs they wake within
  microseconds; elsewhere at the next tick
  ([layer 2](Plan-high-resolution-timers-and-realtime#layer-2-callouts-and-sleeps-due-at-a-time)).
  **A wait loop computes its deadline once** and passes the same one
  on every round, so the waits add up to the timeout; recomputing a
  relative timeout each round adds the rounding of every round.
- `getmicrouptime()`, `getbinuptime()` read the time cached at the last
  windup of the timecounter, which a tick or, while no CPU ticks, the
  read itself brings about (cheap, 1/`hz` resolution); `microuptime()`, `binuptime()`
  query the timecounter (precise, slower).  *Uptime* is monotonic;
  `microtime()` and friends give wall-clock time, which can be set
  backwards.  Measure intervals with uptime.
- `delay(us)` busy-waits, for short hardware waits and while `cold`;
  `kpause()` sleeps.

## Deferring work

| Need | NetBSD | Linux | Compat |
|---|---|---|---|
| run later in a thread | workqueue(9) | workqueue (`queue_work`) | `linux_work.c` on NetBSD threads |
| run after a delay | callout(9) (softint context) | `timer_list`, delayed work | callouts; delayed work arms a callout |
| fine-grained timer | `callout_schedule_ns` (a deadline and a slack) | `hrtimer` | `linux_hrtimer.c` on tick callouts ([Backlog](Backlog#compat-layer-gaps)) |
| short work from interrupts | softint(9) | softirq, tasklet, `irq_work` | tasklets and irq_work on softints |
| long-lived thread | kthread(9) | kthread | `linux_kthread.c` (see [threads](Threads-processes-and-tasks)) |
| ordered work items | a dedicated workqueue | `kthread_worker` | an ordered Linux workqueue |
| tasks with counts, priorities, cancel (FreeBSD code) | taskqueue(9) | -- | -- |

- **callout(9)**: `callout_init(&c, CALLOUT_MPSAFE)`,
  `callout_setfunc(&c, fn, arg)`, `callout_schedule(&c, ticks)`; the
  function runs once, in softint context at `IPL_SOFTCLOCK`, and may
  reschedule itself.  `callout_halt()` before `callout_destroy()`.
- **softint(9)**: `sih = softint_establish(SOFTINT_NET |
  SOFTINT_MPSAFE, fn, arg)` once; `softint_schedule(sih)` from
  anywhere, including hard interrupts, makes `fn` run once soon on the
  same CPU.  Scheduling twice before it runs runs it once.
- **workqueue(9)**: `workqueue_create()` makes one or more kernel
  threads; `workqueue_enqueue(wq, &wk, NULL)` queues a `struct work`
  that may sleep when it runs.  A `struct work` may be queued only once
  at a time.
- **kthread(9)**: `kthread_create(PRI_NONE, KTHREAD_MPSAFE |
  KTHREAD_MUSTJOIN, NULL, fn, arg, &l, "name")`.  The function must not
  return: it ends with `kthread_exit(0)`.  With `KTHREAD_MUSTJOIN`,
  the creator waits for it with `kthread_join(l)`, which is how a
  detach makes sure the thread is gone before freeing what it uses.

Two callout details matter when emulating Linux timers:
`callout_stop()` does not wait and returns whether the callout had
already fired (its function may be running), while `callout_halt()`
waits for a running function to finish.  Linux's `del_timer_sync` and
`hrtimer_cancel` wait; `hrtimer_try_to_cancel` does not.

## Task queues, and how they differ from workqueues

`taskqueue(9)` (`sys/kern/subr_taskqueue.c`) is FreeBSD's task queue
on NetBSD's mutexes, condition variables, kernel threads, soft
interrupts and callouts, for code that comes from FreeBSD.  It is in
every kernel and in rump's librump, because the predefined queues
(`taskqueue_thread`, `taskqueue_swi`, `taskqueue_fast`) are variables
that modules use without asking, as they use workqueue(9).

| | workqueue(9) | taskqueue(9) |
|---|---|---|
| enqueue while queued | not allowed: a `struct work` is on a queue once | allowed: the task runs once and is told how often it was enqueued (its pending count) |
| order | FIFO per queue | by priority |
| cancel | none | `taskqueue_cancel()`: off the queue, the count reported, no thread woken |
| wait | `workqueue_wait()` for one work item | `taskqueue_drain()` (one task), `_drain_all()`, `_quiesce()` (nothing queued or running) |
| delayed | a callout that enqueues | timeout tasks (`taskqueue_enqueue_timeout()`, `_cancel_timeout()`, `_drain_timeout()`) |
| served by | its own threads | its own threads, or a notification function of the caller's; `taskqueue_create_fast()` queues take a spin mutex, for hard interrupt handlers |

**What `taskqueue_block()` guarantees is little**: while a queue is
blocked an enqueue does not notify it, so idle threads stay idle; a
thread already at work, or notified before, goes on taking tasks.
FreeBSD's callers block a queue and then drain a task of it, and the
drain returns only because the running thread keeps going.  For
"nothing runs" there are `taskqueue_quiesce()` and
`taskqueue_drain_all()`.  Where the port differs from FreeBSD:
`taskqueue_cancel()` wakes those draining the task it took off the
queue, and `taskqueue_free()` lets armed timeout tasks fire while the
threads still run.  `tests/models/kern/Taskqueue.tla` models the
counts, block, drain and cancel.

## Recursive mutexes, for imported code only

A `recmutex_t` (`recmutex(9)`) is an adaptive mutex plus its owner and
the number of times the owner entered: `recmutex_enter()`,
`_tryenter()`, `_exit()`, `_owned()`, `_recursed()`.  Code written for
FreeBSD's `MTX_RECURSE` takes a lock in functions that are also called
with the lock held; rewriting every such path is a change to the
imported code, so it gets this type instead.  New code does not use
it.  The rules:

- levels `IPL_NONE` and the soft levels only: the owner is known by
  `curlwp`, and a hard interrupt handler has the `curlwp` of the thread
  it interrupted;
- a wait gives the mutex up (`recmutex_cv_wait()` and its variants,
  and `recmutex_sleep()` for code written for `msleep()`), and requires
  that it was entered once: an outer holder does not expect to lose the
  lock;
- LOCKDEBUG tracks the mutex inside like any other.

`tests/models/kern/Recmutex.tla` checks the owner read without the
mutex, the depth and the wait.

## Callouts bound to a lock

`callout_init_mtx()` and `callout_init_recmutex()` tie a callout to a
mutex or a recursive mutex: the soft interrupt takes the lock before it
calls the function and releases it afterwards (or leaves that to the
function, `CALLOUT_RETURNUNLOCKED`), and `callout_schedule()`,
`callout_reset()` and `callout_stop()` are called with the lock held.
What the binding gives is a decision made under one lock:

- **stop with the lock held** prevents a call that the soft interrupt
  has already taken off the wheel and is waiting to make: it returns
  false, and from then on the callout is neither pending nor active
  and the facility does not refer to it again.  The holder may
  `callout_destroy()` and free it at once, without `callout_halt()`
  (except after `CALLOUT_RETURNUNLOCKED`, when the function may still
  be running);
- **schedule or reset with the lock held** replace such a call by one
  at the new time;
- **`callout_halt()` with the lock as interlock** prevents the call,
  waits for the soft interrupt to let go of the callout, and stops it
  again each time it had to give the lock up.

**The lock must outlive the callout.**  A cancelled soft interrupt still
takes and releases the lock, and one whose function has returned still
releases it, so for that time each CPU keeps the callout's address
(`cc_leaving`) and the lock's (`cc_exec_lock`).  `callout_halt()`
waits for that too, after which the lock may be destroyed.  A callout
freed after `callout_stop()` cannot be halted; for its lock there is
`callout_lock_barrier(lock)`, which returns when no soft interrupt has
that lock left to take or to give up.  The owner of a lock that many
callouts used over time calls it once, with all callouts stopped,
before it destroys the lock.  `callout_halt()` with `NULL` or another
interlock, by a caller holding the callout's lock, is asserted against:
the two would wait for each other.  `tests/models/kern/CalloutLock.tla`
models stop, schedule and halt against a soft interrupt waiting for
the lock.

**Code handed a callout** -- a compat layer's version of FreeBSD's
`callout_drain()`, a teardown path reached both with and without the
lock -- has to know which of the two it may do.
`callout_lock_held(c)` is true if the callout is bound to a lock and
the caller holds it: then `callout_stop()` is exact and the lock's
barrier covers the rest; otherwise `callout_halt()` waits for the
function ([Wi-Fi and net80211](Wi-Fi-and-net80211#locks-callouts-and-sleeping)).

## One soft interrupt runs all of a CPU's callouts

Each CPU has one soft interrupt thread per level, and all the callouts
of a CPU run one after another on its `SOFTINT_CLOCK` thread
(`callout_softclock()`, `kern_timeout.c`).  The timer that ends a
**sleep with a timeout** is one of those callouts, armed on the CPU the
sleeper went to sleep on; so are `kpause()`, `cv_timedwait()`, the
timeouts of `select`, `poll` and `nanosleep`, interval timers, protocol
timers, watchdogs and `heartbeat(9)`.  A soft interrupt thread may block
on an adaptive mutex.  Two consequences:

- **A stall.**  A callout function blocked on an adaptive mutex holds up
  every later callout of its CPU, sleep timeouts included, for as long
  as the owner keeps the mutex.
- **A deadlock.**  An owner that sleeps with a timeout while holding
  that mutex -- legal for an adaptive mutex, and not reported by
  LOCKDEBUG -- waits for its own wake-up if its timer is due on the
  same CPU behind the blocked callout: the soft interrupt waits for the
  mutex, the owner for the timer.  With `options HEARTBEAT` the kernel
  panics "softints stuck"; without it that CPU's timers are dead.

Hence the rule callout(9) states for lock-bound callouts and that holds
for every mutex a callout function takes: **the holder must not sleep
with a timeout, or wait for anything a callout brings about**, and the
lock is for short sections.  At least 82 of the tree's 573 callout
functions take a mutex themselves; nothing checks the rule yet
([Backlog](Backlog#netbsd-core-changes), core change 79).
FreeBSD avoids the deadlock by construction: sleep timeouts run
directly from the timer interrupt (`C_DIRECT_EXEC`), not in the
callout threads, so a blocked callout cannot stall a wake-up; sleeping
with a regular mutex held is an error, which WITNESS reports and,
without WITNESS, the turnstile code panics on when a thread blocks on
a mutex whose owner sleeps; and a callout may be bound
only to a lock that cannot be held across a sleep.

## Kernel threads on a set of CPUs

`lwp_setaffinity(l, set)` restricts an LWP to a `kcpuset(9)` and moves
it there; NULL or an empty set lifts the restriction.  It is the
affinity system call's check-and-migrate without the credential check,
the copy-in and the refusal of system processes, so kernel threads
can be kept near their device.  A set must have an online CPU outside
any processor set.  A thread that `kthread_create()` bound to one CPU,
or one inside a `curlwp_bind()` section, is refused (`EINVAL`): it
relies on staying where it is.  While such a thread sleeps on its CPU,
that CPU cannot be set offline or put into a processor set.  To
restrict a thread before it first runs: `KTHREAD_IDLE`,
`lwp_setaffinity()`, then `setrunnable()` (kthread(9)).
`taskqueue_start_threads_cpuset()` uses it.  In a [rump kernel](Testing#unit-tests-in-a-rump-kernel) LWPs run
on whichever virtual CPU is free, and the call returns `EOPNOTSUPP`.

## Out of an interrupt handler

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

## Cross-calls

A cross-call (xcall(9), `sys/kern/subr_xcall.c`) runs a function on
one CPU or on all of them and lets the caller wait for it, for work
that must happen on a particular CPU: its local timer, per-CPU state
that is read without locks.  There are two kinds, and they are
independent of each other:

- **Low priority** (`xc_broadcast(0, ...)`, `xc_unicast(0, ...)`): the
  function runs in a bound kernel thread per CPU, in thread context,
  one cross-call at a time in the whole system.  It may block briefly,
  must not allocate memory (the page daemon uses cross-calls, and an
  allocation may wait for the page daemon), and has the CPU to itself.
- **High priority** (`XC_HIGHPRI`, with an IPL from `XC_HIGHPRI_IPL`):
  the function runs from a soft interrupt at that level, and must be
  short and not block.

Neither kind waits for the other.  That is a rule callers rely on: a
caller may hold a lock while it sends a high-priority cross-call, and
must not find it queued behind a low-priority one that waits for the
same lock.  rump kernels keep the rule as well: their high-priority
cross-calls are scheduled as soft interrupts on the target CPUs
(`rump_xc_highpri()`), not sent through the low-priority threads.

### How the layers are built

Three mechanisms reach another CPU, each built on the one below.

```mermaid
flowchart TD
  %% level: 2. Parent: the level 1 map (Diagrams). Children: when does a woken thread get a CPU, and who tells that CPU (Time, timers and scheduling).
  %% read: sys/kern/subr_xcall.c, subr_ipi.c, kern_softint.c, subr_pserialize.c, subr_localcount.c, subr_psref.c, kern_cpu.c
  psz["pserialize_perform()"] --> hi["xc_broadcast(XC_HIGHPRI)"]
  sdis["softint_disestablish()"] --> hi
  ps["psref_target_destroy()"] -->|"at the class's IPL"| hi
  lc["localcount_drain()"] --> lo["xc_broadcast(0)"]
  off["cpu_setstate()"] --> lou["xc_unicast(0)"]
  lo --> thr["xc_thread(), one per CPU"]
  lou --> thr
  hi --> xipi["xc_send_ipi()"]
  xipi --> xh["xc_ipi_handler()"]
  xh --> soft["softint at the level asked for"]
  soft --> fn["xc__highpri_intr(): the function"]
  thr --> fl["the function, in a thread"]
  scpu["softint_schedule_cpu()"] --> trig["ipi_trigger()"]
  uni["ipi_unicast()"] --> trig
  trig --> h["ipi_cpu_handler()"]
```

*Level 2 ([diagrams](Diagrams)).  Reaching another CPU: which
mechanism runs on top of which?*  The high-priority path goes through
an interrupt *and* a soft interrupt; the second is what waits for read
sections.

**ipi(9)** (`subr_ipi.c`) turns the port's one generic interrupt into
many.  Each CPU has a small bit set of pending requests
(`ci_ipipend`).  `ipi_trigger()` sets a bit and sends the interrupt
only if the bit was clear; the handler takes a whole word with one
swap and calls the function of each bit.  Requests of one kind that
come close together thus merge, as soft interrupts do, and a handler
does all the work it finds.  On top sits a **mailbox** per CPU, a few
slots that hold pointers to messages on the *senders'* stacks:
`ipi_unicast()` puts its message in a free slot (compare-and-swap,
spinning while all are full), and `ipi_wait()` spins until the
handler has counted the message's `_pending` down.  The spin is why
messages are short, and the sender's stack is why the wait may not be
skipped.

**xcall(9)** (`subr_xcall.c`) keeps, for each of its two kinds,
**one** request: the function, two arguments and two counters.
`xc_headp` counts the CPUs asked since boot, `xc_donep` those that
have answered.  A new request waits until the two are equal, stores
the function, and raises `xc_headp` by the number of CPUs asked.  The
value after that is the **ticket**: `xc_wait()` returns when
`xc_donep` has reached it.  So a ticket never expires and may be
waited for late or never; the tickets of the two kinds differ in the
top bit (`XC_PRI_BIT`); and each kind handles one request at a time,
system-wide, unicasts included, so a slow function delays all others
of its kind.

- *Low priority*: a thread per CPU (`xc_thread()`), woken through a
  per-CPU flag and condition variable.  A broadcast leaves out CPUs
  whose scheduler does not run yet (`SPCF_RUNNING`).
- *High priority*: the port's interrupt (`xc_send_ipi()`), whose
  handler only schedules a soft interrupt at the level asked for (one
  handler is established per level), and that runs the function.  The
  two steps matter for pserialize: an interrupt can come in the middle
  of a read section, a soft interrupt of that level cannot.  The
  function is read without a lock, since the request cannot be
  replaced before this CPU has answered.

**softint(9)** (`kern_softint.c`): the cookie is not a pointer but an
**offset** into a per-CPU block that is laid out the same on every
CPU, so scheduling needs no lookup and no lock.  A handler for another
CPU goes through ipi(9) (`softint_schedule_cpu()`, only for handlers
established with `SOFTINT_RCPU`).

- *Borrowing the CPU.*  `softint_dispatch()` remembers the interrupted
  LWP in `l_switchto` and runs on the soft interrupt LWP's stack.  If
  the handler blocks, `mi_switch()` finds `l_switchto` and goes
  straight back to the interrupted LWP without looking at the run
  queues; the soft interrupt LWP is then an ordinary sleeper.  When it
  resumes and finishes, it has nobody to return to and switches as a
  normal thread does.
- *While it is blocked*, its level is marked active (`si_active`), and
  no other handler of that level runs on that CPU.
- `softint_disestablish()` waits with a high-priority cross-call at
  the handler's level: once every CPU has run a soft interrupt of that
  level, none is still inside the handler.

**One idea behind several waits.**  `pserialize_perform()`,
`softint_disestablish()`, `psref_target_destroy()` and
`localcount_drain()` all make every CPU do something it can do only
after it has left the section in question.  The kind of cross-call
follows from what holds the readers off:

| Readers are protected by | Wait with |
|---|---|
| a raised IPL: `pserialize_read_enter()` (`splsoftserial`), a psref class's IPL, a soft interrupt level | a high-priority cross-call at that level |
| the cross-call thread's turn on each CPU | a low-priority cross-call (`localcount_drain()`, taking a CPU offline) |

## Walking the CPUs

`CPU_INFO_FOREACH(cii, ci)` visits every CPU, but what `ci` holds
after a loop that ran to the end is up to the port, as `<sys/cpu.h>`
states: NULL on x86, the last CPU on the ARM ports, one past the last
on hppa.  So `ci != NULL` after the loop does not say that a CPU was
found; a search keeps the CPU it found in a separate variable.

## `callout_halt` and its interlock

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

**A callout stays with the CPU it runs on while its function runs.**
A callout belongs to one CPU (`c_cpu`): it is on that CPU's lists when
pending, and only that CPU's `cc_active` says its function is running.
`callout_halt()`, `callout_wait()` and `callout_destroy()` look for a
running function on the callout's CPU only.  `callout_schedule()` may
move a callout that is not pending to the calling CPU, and a callout
whose function is running is not pending -- so moving it then would
let halt look on the new CPU, find nothing and return at once with the
function still running (its caller then freeing what the function
uses), or let the callout fire on the new CPU beside the invocation
still in progress.  `kern_timeout.c` therefore leaves a callout where
it is while `occ->cc_active == c`.  The shape that meets this: a thread
holding the lock the function waits for schedules the callout again,
then halts it with that lock as interlock -- as the Linux compat
workqueue's delayed work does.  `tests/modules/t_callout` (with
`callout_tester`) runs it on two CPUs, and
`tests/models/kern/CalloutMove.tla` models it
([Models of kernel protocols](Models-of-kernel-protocols)).

## Further reading

callout(9), softint(9), workqueue(9), kthread(9), spl(9), xcall(9),
delay(9), kpause(9), taskqueue(9); `sys/kern/kern_softint.c` (the
design comment), `sys/kern/kern_timeout.c`, `sys/kern/subr_workqueue.c`,
`sys/kern/kern_kthread.c`, `sys/kern/kern_lock.c` (`assert_sleepable`),
`sys/sys/intr.h`; the compat side in
`sys/external/bsd/common/linux/linux_work.c` and
`sys/external/bsd/drm2/linux/linux_sched.c`.
