# Time, timers and scheduling

*Part of the [system development guide](Home).*

How the kernel reads the time, how a clock interrupt comes to be,
what the tick still does, how callouts, sleeps and user timers turn a
moment in the future into a running thread, and how the scheduler
decides which thread that is.  The chapter follows the code as it is;
for why the timer layers were built this way, see
[Plan: high-resolution timers and realtime scheduling](Plan-high-resolution-timers-and-realtime)
(K9), and for the scheduler's direction
[Plan: CPU power and scheduling](Plan-CPU-power-and-scheduling) (K1).
Most of what follows is inherited from NetBSD; the parts that are
aiBSD's own are marked **(aiBSD)**: the clock interrupt queues, callouts
due at a time, idle CPUs without a tick, the tick count kept by the
time, and timecounters read at 64 bits.  They run on x86 (local APIC)
and on Arm with the generic timer; every other port keeps a periodic
tick and the NetBSD behaviour described alongside.

## The pieces at a glance

```
  free-running counter                          one-shot timer
  (TSC, generic timer count)                    (local APIC, generic timer compare)
          |                                               |
  timecounter: binuptime(),                       intrclock: rearm(ns), trigger()
  timehands, windups                                      |
          |                                  clockintr queue, one per CPU   (aiBSD)
          |                                  events ordered by expiry, IPL_SCHED
          |                                     |                      |
          +------------------------------ hardclock event        callout event
                                          tick count, statclock,  (head of the
                                          schedclock, sched_tick, time tree)
                                          callout wheel                |
                                                 \                     /
                                          softclock: the callout soft interrupt,
                                          a thread at PRI_SOFTCLOCK
                                                        |
                          callout functions: sleepq_timeout, itimer_callout,
                          filt_timerexpire, a driver's watchdog ...
                                                        |
                          an LWP made runnable -> a CPU's run queue -> mi_switch()
```

Every timed event in the kernel goes down this column: a deadline
becomes an entry in some CPU's queue, the CPU's timer fires for it,
the interrupt hands work to a soft interrupt thread, and whatever was
waiting becomes runnable and is chosen by the scheduler.

## Reading the time

### Counters, timehands and windups

A **timecounter** (timecounter(9), `sys/sys/timetc.h`,
`sys/kern/kern_tc.c`; the design is Poul-Henning Kamp's, shared with
FreeBSD) is a free-running hardware counter with a known frequency:
the TSC on x86, the generic timer's count on Arm, an HPET or ACPI
timer where nothing better exists.  Several may be registered; the
one with the best `tc_quality` is used (`kern.timecounter.hardware`,
`kern.timecounter.choice`).

The time is kept as a base plus a counter delta.  A **windup**
(`tc_windup()`) reads the counter, converts the counts since the last
windup into time and adds them to the base, then publishes the result
in a `struct timehands`: the counter value at the windup
(`th_offset_count`), the uptime then (`th_offset`, a `bintime` of
seconds and a 64-bit binary fraction), the wall-clock time then, and
`th_scale`, the time of one count in units of 2^-64 s, that is
2^64 / frequency, corrected by the NTP or adjtime(2) adjustment.
Reading the precise time is then

```
uptime = th_offset + (counter_now - th_offset_count) * th_scale
```

with no lock.  There are ten timehands in a ring.  A windup fills the
next one while readers use the current, then switches the global
pointer; each timehands carries a **generation** that is 0 while it
is being written.  A reader (`binuptime()`) loads the pointer, notes
the generation, computes, and retries if the generation was 0 or has
changed -- a sequence lock with ten slots, so that a reader that is
interrupted for a while is unlikely to find its slot reused.  Windups
are serialised by `timecounter_lock`, a spin mutex at `IPL_HIGH`.

### Precise and coarse reads

There are two families of readers:

- **precise**: `binuptime()`, `nanouptime()`, `microuptime()` and the
  wall-clock `bintime()`, `nanotime()`, `microtime()` read the counter
  every time;
- **coarse**: `getbinuptime()`, `getnanouptime()`, `getmicrouptime()`
  and the wall-clock `get*time()` return the time as of the last
  windup, cached in the timehands, without touching the hardware.  So
  do the seconds counters `time_uptime`, `time_second` and
  `time_uptime32` (macros for `getuptime()`, `getrealtime()`,
  `getuptime32()` in `sys/sys/timevar.h`).

Uptime is monotonic; wall-clock time can be stepped.  Intervals are
measured with uptime.  A windup comes every `tc_tick` ticks (one tick
for `hz` up to 1000), so a coarse read is at most a tick old while
CPUs tick.

### How long a timecounter may go unwound (aiBSD)

Two things limit the gap between windups.  The delta is masked to the
width the counter is read with, so the counter must not wrap twice
unseen; and `th_scale * delta` must not overflow.  NetBSD reads
counters at 32 bits and multiplies in 64, which holds for about a
second.  Here a driver may provide `tc_get_timecount64` and
`tc_counter_mask64` (the TSC at 64 bits, the generic timer at 56), and
`bintime_add_tc_delta()` uses one 64-bit product up to
`th_large_delta` (`UINT64_MAX / th_scale`, kept in each timehands) and
an exact 128-bit product beyond (`tc_mul128()`).  A 64-bit counter
then lets the timecounter go unwound for hours
([the bound](Plan-high-resolution-timers-and-realtime#idle-cpus-without-a-tick)).

While no CPU ticks, nobody winds the timecounter, and a coarse read
would return an old time.  So `getticks()`, the `get*time()` functions
and the seconds counters first check whether every CPU has stopped its
tick, and if so raise the tick count to the time and wind the
timecounter themselves (`tick_catchup()`, `tick_coarse_catchup()`).
Coarse reads stay cheap while CPUs tick, and a CPU woken on a fully
idle machine does not see the time of the last windup.

## Clock interrupts (aiBSD)

### The interrupt timer

A clock interrupt needs a timer that interrupts at a chosen moment.
NetBSD's ports program theirs for a fixed period and call
`hardclock()` from each interrupt.  On x86 and Arm the timer is
instead driven **one-shot**, through `struct intrclock`
(`sys/sys/clockintr.h`) with two operations: `ic_rearm(cookie, ns)`,
interrupt in so many nanoseconds, and `ic_trigger(cookie)`, interrupt
now.

- **x86 local APIC** (`sys/arch/x86/x86/lapic.c`): in TSC-deadline
  mode `lapic_rearm` writes an absolute TSC value to the deadline MSR;
  otherwise it loads the count-down timer, which holds at most 2^32
  counts.  The switch to one-shot happens after the TSC has been
  checked on all CPUs, by a cross call
  ([layer 1](Plan-high-resolution-timers-and-realtime#layer-1-clock-interrupt-queues)).
- **Arm generic timer** (`sys/arch/arm/cortex/gtmr.c`): rearm writes
  the 64-bit compare value (`CVAL`); the interrupt is level-triggered,
  so the handler masks it and rearm unmasks it.

Either way the interrupt handler calls `clockintr_dispatch()` at
`IPL_SCHED`, in hard interrupt context on the interrupted thread's
stack.

### Per-CPU queues

`sys/kern/kern_clockintr.c` (clockintr(9), after OpenBSD's) gives each
CPU a `struct clockqueue`: a list of **events** (`struct clockintr`)
ordered by expiry in nanoseconds of uptime (`clockintr_nsecuptime()`,
from `binuptime()`), guarded by `cq_mtx`, a spin mutex at `IPL_SCHED`.
An event belongs to one CPU's queue for its life (`clockintr_bind()`);
on each CPU there are two: the **hardclock event** and the **callout
event**, which stands for the earliest callout due at a time.

`clockintr_dispatch()` takes the lock, runs every event whose
expiry has passed -- comparing with the clock again before giving up,
since an interrupt may come early -- and drops the lock around each
callback.  A callback may ask to run again (`clockrequest_advance()`);
a cancel or a new schedule that comes while it runs wins over that
request.  At the end the dispatch programs the timer for the earliest
event left (`clockqueue_rearm()`).

### Rearming, stepping and kicks

Only a CPU can program its own timer.  When an event becomes the
earliest on its own CPU's queue, that CPU reprograms; when it becomes
the earliest on another CPU's queue, earlier than that CPU's timer is
set for (`cq_armed`), the scheduling CPU sends an interprocessor
interrupt, a **kick**, whose handler only triggers the target's timer.
A CPU that is dispatching gets no kick: it rearms at the end anyway.
Without the kick a CPU with no periodic tick would sleep past the
event.

`CLOCKINTR_MAXWAIT` (one hour) bounds the arithmetic of the timer
drivers, not how long a CPU may sleep: the TSC deadline and the
generic timer's compare value reach any wait.  The count-down local
APIC timer cannot; for a longer wait the dispatch finds nothing due
and rearms for the rest, a **step** (`kern.clockintr.steps`).

### The hardclock event and its phase

`clockintr_cpu_init()` schedules each CPU's hardclock event at the
next multiple of the period (1/`hz`) plus a per-CPU offset of
`period / MAXCPUS * cpu_index`, so that CPUs do not run their
hardclocks at the same instant and contend for the same locks.  The
event's callback (`clockintr_hardclock()`) runs `hardclock()` once for
every period that has passed and asks to run again one period after
the expiry it ran for, so the grid does not drift with interrupt
lateness.  Where several CPUs' wakes could be served together, this
offset decides how close their hardclocks fall; on amd64 (`MAXCPUS`
256, `hz` 100) neighbouring CPUs are about 39 µs apart.

`sysctl kern.clockintr` reports the timer in use (`intrclock`) and
statistics summed over the CPUs: events run, prompt, early and
spurious interrupts, kicks, steps, stops and skipped periods, and a
histogram of lateness.

## The tick

### What hardclock does

`hardclock()` (`sys/kern/kern_clock.c`) is NetBSD's periodic work, run
at `hz` (100 on most ports) on each CPU, in interrupt context:

- `ptimer_tick()`: the process's virtual and profiling interval
  timers;
- `statclock()`, when there is no separate statistics clock
  (`stathz` 0, as on both one-shot timers): charges the tick to user,
  system, interrupt or idle time (`spc_cp_time`), to the running LWP
  (`l_cpticks`) and process, takes a profiling sample, and polls
  DTrace's cyclics;
- `schedclock()` every `hz / 16` ticks: the scheduler's CPU estimate
  for the running LWP ([below](#time-sharing-priorities));
- `sched_tick()` every `sched_rrticks` (100 ms): round-robin and
  preemption checks; right after it, `sched_kick_idle()` (aiBSD) wakes
  an idle CPU without a tick if LWPs wait here
  ([below](#placement-and-migration));
- `cpufreq_tick()` where a CPU clock domain is managed
  ([Power management](Power-management#cpu-clock-rates-the-frequency-layer));
- the tick count and the timecounter windup;
- heartbeat(9), which checks that CPUs and the timecounter progress;
- `callout_hardclock()`: advances the CPU's callout wheel
  ([below](#tick-callouts-on-the-timing-wheel)).

statclock and schedclock are not clockintr events of their own: they
ride on the hardclock.

### The tick count

`getticks()` (`hardclock_ticks`) counts periods since boot; it is
what `mstohz()`-style timeouts, `l_rticks`, rate limiters and many
drivers measure with.  In NetBSD the primary CPU's hardclock adds one
to it.  **(aiBSD)** Once the first CPU's clock interrupts come
through clockintr, the count is kept by the time instead: it is
uptime in periods plus an offset fixed then (`hardclock_bytime()`),
and every hardclock, on any CPU, raises it with a compare-and-swap to
the count of the expiry it ran for (`hardclock_keep()`).  No CPU in
particular keeps it, so any CPU may stop ticking, and several CPUs
counting the same period do not run it ahead of the time.  The
`clockinterrupt` timecounter, which counts hardclocks, is retired
then: time from the count and the count from time would both stand
still.

### Idle CPUs without the tick (aiBSD)

An idle CPU parks its hardclock event at the first tick at which its
callout wheel has work, or out of reach if the wheel is empty
(`clockintr_idle_enter()` → `callout_idle_enter()` →
`clockintr_hardclock_stop()`).  While stopped, its wheel's tick count
stands still; whatever needs it current -- a callout scheduled onto
the CPU, the CPU's soft interrupt, its wake -- first catches it up to
the time (`callout_wheel_catchup()`).  On waking, the hardclock starts
again on its old grid and the skipped periods are counted as idle.
The last CPU to stop bounds its sleep so that the timecounter is
wound in time.  A CPU keeps its tick while profiling, DTrace cyclics
or the interrupt timecounter need it, and whenever not every CPU has
a one-shot timer.  The mechanism and its model are in
[the plan](Plan-high-resolution-timers-and-realtime#idle-cpus-without-a-tick).

## Callouts

A **callout** (callout(9), `sys/kern/kern_timeout.c`) is a function
to run once, later, in soft interrupt context.  It may reschedule
itself.  Nearly every timeout in the kernel is one: a sleeping LWP's
timeout, a protocol's retransmission timer, a driver's watchdog, a
user's interval timer.

### The per-CPU callout state

Each CPU has a `struct callout_cpu` (`ci_data.cpu_callout`) with:

- `cc_lock`, a spin mutex at `IPL_SCHED` that guards everything below
  and every callout that belongs to the CPU;
- `cc_ticks`, the CPU's own tick count, advanced by its hardclock;
- the **wheel**: 1024 buckets, four levels of 256;
- the **time tree** (aiBSD): a red-black tree of callouts due at a
  time, and the CPU's callout event in clockintr;
- `cc_todo`, the list of callouts the soft interrupt is to look at;
- `cc_active`, the callout whose function is running now, and the
  state of lock-bound callouts (`cc_exec`, `cc_leaving`);
- a sleep queue for threads waiting in `callout_halt()`.

A callout (`callout_t`, opaque; `callout_impl_t` inside) records its
CPU (`c_cpu`), its time, and flags: pending, fired, invoking, bound,
MPSAFE, lock-bound, timed.  `callout_lock(c)` takes the lock of the
callout's current CPU, re-checking `c_cpu` after taking it, since the
callout may have moved meanwhile.

### Tick callouts on the timing wheel

`callout_schedule(c, ticks)` gives a time in ticks.  The callout's
`c_time` becomes `cc_ticks + ticks` of its CPU, and it is put on
`cc_todo` -- not straight into a bucket.  The soft interrupt sorts it
in later.  The wheel is a **hierarchical timing wheel**, scheme 7 of
Varghese and Lauck ("Hashed and hierarchical timing wheels: data
structures for the efficient implementation of a timer facility",
SOSP 1987): level 0 has a bucket for each of the next 256 ticks,
level 1 a bucket for each 256 ticks of the next 65536, and so on.
Insertion is constant time (`BUCKET()` picks the level from the
distance and the bucket from the absolute time's digits at that
level); expiry costs nothing per tick for callouts far away.

At each tick `callout_hardclock()` increments `cc_ticks` and moves the
level-0 bucket for that tick to `cc_todo`; when the low digit wraps to
0 it also moves the level-1 bucket for the new value, and so on up --
the **cascade**.  The soft interrupt then looks at each callout on
`cc_todo`: one whose `c_time` has come runs, one that is not due yet
(from a cascaded bucket, or rescheduled meanwhile) goes into the bucket
for its remaining distance.  A callout therefore runs at the first
tick at or after its time, plus the soft interrupt's latency; one that
runs after its tick is counted (`vmstat -e`, `callout late/N`).

### Time callouts on the tree (aiBSD)

`callout_schedule_ns(c, when, slack)` and `callout_reset_ns()` take a
deadline in nanoseconds of uptime (`callout_nsecuptime()`) and a
slack.  The callout goes on its CPU's tree keyed by `c_key = when +
slack`; the CPU's callout event is set for the smallest key
(`cc_armed`), so the timer fires at the end of the earliest window.
The event's callback only schedules the soft interrupt, which takes
off the tree every callout whose `c_when` has passed -- not its key:
a callout whose window has begun rides on an interrupt that came for
another -- runs them, and at the end sets the event for the tree's new
head.  Firing at the end of the window is intended: it is the latest
the callout may run, and any interrupt that comes earlier, for this
callout's CPU and for whatever reason, takes it sooner, so callouts
whose windows overlap are served by one wake.  Where clockintr does
not run, `callout_hardclock()` takes due callouts off the tree at each
tick.  Tick and time callouts share
everything else, and one callout may be scheduled either way.

### Which CPU a callout runs on

Placement is **push**: a callout is scheduled onto the CPU that
schedules it.  `callout_init()` records the initialising CPU; at
each schedule the callout moves to the scheduling CPU, unless it is
bound, its function is running or still leaving on its old CPU, or
the new CPU's lock cannot be had at once (`mutex_tryenter()`), in
which case it stays.  So a callout that reschedules itself from its
own function stays on one CPU for good.  Callouts without
`CALLOUT_MPSAFE` are bound to CPU 0 and run with the kernel lock;
`callout_bind(c, ci)` binds an MPSAFE one.  A sleeping LWP's timeout
callout is scheduled from the LWP itself, so it is on the CPU the LWP
slept on.

### Running a callout: softclock

The callout soft interrupt (`callout_softclock()`, established with
`SOFTINT_CLOCK`) runs on the CPU whose hardclock or callout event
scheduled it.  Under `cc_lock` it takes due callouts off the tree,
then walks `cc_todo`.  For each callout to run it marks it fired and
invoking, makes it `cc_active`, drops `cc_lock` and calls the
function: directly if MPSAFE, under the kernel lock if not, or after
taking the callout's own lock for callouts made with
`callout_init_mtx()` or `callout_init_recmutex()`.  Afterwards it
takes `cc_lock` again, clears `cc_active` and wakes threads waiting
in `callout_halt()`.

### Stopping, halting and lock-bound callouts

`callout_stop()` takes a callout off its queue and returns at once,
even if the function is running on some CPU.  `callout_halt(c,
interlock)` also waits until a running function has returned: it
sleeps on the callout CPU's sleep queue, dropping the interlock
first.  So `callout_halt()` may not be called from interrupt context,
nor by the callout's own function for itself, and a callout is
halted before `callout_destroy()`.

A lock-bound callout's function is called with its lock held, and
whoever schedules or stops it holds that lock.  The soft interrupt
takes the callout off the wheel and must then wait for the lock, and
the holder may meanwhile stop the callout.  `cc_exec` says how far
the soft interrupt is: `CC_EXEC_WAIT` until it has the lock,
`CC_EXEC_RUNNING` after; a holder that finds `WAIT` sets
`CC_EXEC_CANCELLED`, and the soft interrupt then gives the lock back
without calling.  After the call the callout stops being `cc_active`
and becomes `cc_leaving` until the soft interrupt has released the
lock, so that `callout_halt()` does not return while the lock is still
in use.

Each of these rules is checked by a model in `tests/models/kern`:
CalloutLock (lock-bound callouts), CalloutMove (halt against
schedule and moves between CPUs), CalloutTime (time callouts: none
runs early, the event always covers the tree), ClockIntr (the queues
and kicks) and TickIdle (tick callouts on stopped CPUs)
([Models of kernel protocols](Models-of-kernel-protocols)).

## Soft interrupts are threads

A soft interrupt (softint(9), `sys/kern/kern_softint.c`) is work that
a hard interrupt hands off to run soon, on the same CPU, with
interrupts enabled.  NetBSD runs each level in a **thread of its own
per CPU**, at a fixed priority in the kernel real-time range:
`PRI_SOFTSERIAL` (223), `PRI_SOFTNET`, `PRI_SOFTBIO`, `PRI_SOFTCLOCK`
(220).  On ports with fast soft interrupts (`__HAVE_FAST_SOFTINTS`:
x86, aarch64) the soft interrupt thread borrows the CPU from whatever
was running when the interrupt returns, without a full context switch;
if its handler blocks, it becomes an ordinary thread and the
interrupted LWP resumes.

So a callout function runs with thread context: it may take adaptive
mutexes and block briefly on them, though it must not sleep for long,
and it runs above every user and kernel thread, below hard interrupts.
That is why `callout_halt()` can wait for it by sleeping, and why a
long callout function delays every other callout and sleep timeout of
its CPU ([Backlog](Backlog#netbsd-core-changes), core change 79).

## Sleeping with a timeout

### Sleep queues and the timeout callout

A thread that waits sleeps on a **sleep queue** (`sys/kern/kern_sleepq.c`):
`sleepq_enter()` takes the queue's lock, `sleepq_enqueue()` puts the
LWP on it with a wait channel and a sync object, and `sleepq_block()`
switches away.  Every LWP owns a timeout callout, `l_timeout_ch`,
initialised MPSAFE with `sleepq_timeout()` as its function.  A timed
sleep schedules it just before switching: `sleepq_block(timo, ...)`
with `callout_schedule(ticks)`, `sleepq_block_ns(when, slack, ...)`
with `callout_schedule_ns()` **(aiBSD)**.  On its way out of the sleep
the LWP always halts the callout, in its own context, and reports
`EWOULDBLOCK` if the callout was what woke it (`LW_STIMO`).

### Waking: from sleep queue to run queue

`sleepq_timeout()` locks the LWP (its lock is then the sleep queue's
lock), sets `LW_STIMO` and unsleeps it.  A wakeup by `cv_signal()`,
`wakeup()` or `sleepq_wake()` takes the same path without the flag.
`sleepq_remove()` takes the LWP off the queue and, unless it is still
on its CPU, makes it runnable: `sched_takecpu()` chooses a CPU
([below](#placement-and-migration)), the LWP is put on that CPU's run
queue as `LSRUN`, and `sched_resched_lwp()` asks that CPU to switch if
the LWP's priority beats what it runs.

An LWP's lock moves with its state: while it runs, `l_mutex` is its
CPU's `spc_lwplock`; on a run queue, the CPU's `spc_mutex`; asleep,
the sleep queue's lock.  `lwp_lock()` follows the pointer, so one
call locks the LWP wherever it is.

### The kernel's waiting functions

| Call | Time given as | Underneath |
|---|---|---|
| `cv_timedwait(cv, mtx, ticks)`, `mtsleep`, `tsleep` | ticks | `sleepq_block(timo)`, a tick callout |
| `kpause(wmesg, intr, ticks, mtx)` | ticks | the same, on no queue |
| `cv_timedwait_ns()`, `cv_timedwait_sig_ns()`, `kpause_ns()` (aiBSD) | an absolute deadline in ns of uptime, and a slack | `sleepq_block_ns()`, a time callout |
| `cv_timedwaitbt(cv, mtx, bt, epsilon)` | a duration; `epsilon` is the slack | `cv_timedwait_ns()` with one deadline for the whole wait |

A wait loop that may wake before its condition holds keeps one
deadline for all its rounds, so the rounds add up to the timeout
([Kernel programming basics](Kernel-programming-basics#time)).

### User-facing waits

`nanosleep(2)` and `clock_nanosleep(2)` (`nanosleep1()` in
`sys/kern/kern_time.c`) turn the request into a deadline with
`ts2deadline()` and sleep with `kpause_ns()`.  For `CLOCK_MONOTONIC`
an absolute time is the deadline itself; for `CLOCK_REALTIME`, which
can be stepped, the deadline is the time left, and a sleeper that wakes
before the wall-clock time looks again and sleeps the rest.  The CPU
time clocks stay on ticks.  The pthread waits (`_lwp_park`),
`futex(2)` waits, `poll`, `select`, `kevent` waits, `sem_timedwait`,
`sigtimedwait` and the message queue waits use deadlines likewise
([layer 2](Plan-high-resolution-timers-and-realtime#layer-2-callouts-and-sleeps-due-at-a-time)).

## User timers

- **Interval timers and POSIX timers** (`setitimer(2)`,
  `timer_create(2)`, `timer_settime(2)`, `timerfd`; `kern_time.c`):
  a timer on `CLOCK_REALTIME` or `CLOCK_MONOTONIC` is a time callout
  at the timer's value (`itimer_arm_real()`), guarded by
  `itimer_mutex` (`IPL_SCHED`).  Its function (`itimer_callout()`)
  fires the timer -- queueing it for `ptimer_intr`, a `SOFTINT_CLOCK`
  soft interrupt that posts the signal, or waking the `timerfd` --
  then computes the next value from the precise time and counts
  overruns.  `ITIMER_VIRTUAL` and `ITIMER_PROF` count CPU time and are
  decremented by `ptimer_tick()` from each hardclock, so their
  resolution is the tick.
- **kqueue's `EVFILT_TIMER`** (`kern_event.c`): a time callout per
  knote; each expiry is computed from the previous one plus the period
  (`filt_timerexpire()`), so a periodic timer does not drift, and
  expiries missed meanwhile are counted in the event's data.
- **A floor.**  Timer values and periods are rounded up to
  `kern.timer_min_ns` (10 µs by default), since a timer due at a time,
  unlike one on the tick, could otherwise expire as fast as the CPU
  can take the interrupt.

## The scheduler

### Which scheduler

NetBSD has two scheduler policies behind one interface
(`sys/sys/sched.h`): **SCHED_4BSD** (`sys/kern/sched_4bsd.c`), the
classic BSD decay-usage scheduler, which `sys/conf/std` puts in every
kernel, and SCHED_M2 (`sched_m2.c`), with per-thread time slices,
chosen by a kernel option instead.  The machinery common to both --
run queues, priorities, switching, preemption, migration -- is in
`kern_runq.c`, `kern_synch.c` and `kern_lwp.c`.

### LWP states

An LWP (see [Threads, processes and tasks](Threads-processes-and-tasks))
is `LSIDL` (being created; also the state of each CPU's idle LWP),
`LSONPROC` (running), `LSRUN` (on a run queue), `LSSLEEP` (on a sleep
queue), `LSSTOP` or `LSSUSPENDED` (stopped by a signal or suspended),
or `LSZOMB`.

### Priorities

One scale of 224 priorities, higher runs first (`sys/sys/param.h`):

| Range | Who |
|---|---|
| 0–63 (`PRI_USER`) | time-sharing user threads; the idle LWP at 0 (`PRI_IDLE`) |
| 64–95 (`PRI_KERNEL`) | threads that have slept in the kernel, until they run again |
| 96–127 (`PRI_KTHREAD`) | kernel threads: cross calls, the page daemon, I/O flushing |
| 128–191 (`PRI_USER_RT`) | `SCHED_FIFO` and `SCHED_RR` user threads |
| 192–223 (`PRI_KERNEL_RT`) | kernel real-time; the soft interrupt threads at the top (220–223) |

Hard interrupts are outside the scale: they run whenever the
interrupt priority level (IPL) allows, above every thread.

A time-sharing LWP that wakes from a sleep in the kernel gets a
temporary boost: its effective priority (`lwp_eprio()`) is half its
own plus the sleep object's boost (`PRI_KERNEL` for condition
variables, `kpause` and sleep queues), so that it gets onto a CPU
quickly and finishes the system call; the boost ends when it runs.

### Run queues and picking the next LWP

Each CPU has its own run queue (`struct schedstate_percpu`,
`ci_schedstate`): an array of 224 FIFO lists, one per priority, a
bitmap of the non-empty ones, and `spc_maxpriority`, guarded by
`spc_mutex` (`IPL_SCHED`).  `sched_enqueue()` puts an LWP at the tail
of its priority's list (a preempted `SCHED_FIFO` thread at the head,
as POSIX asks); `mi_switch()` in `kern_synch.c` takes the head of the
highest non-empty list on the current CPU (`sched_nextlwp()`), or the
CPU's idle LWP if there is none, and switches to it
(`cpu_switchto()`).

### Time-sharing priorities

For `SCHED_OTHER` threads SCHED_4BSD computes the priority from
recent CPU use, the decay-usage scheme of 4.3BSD:

- **Charge**: every `hz / 16` ticks `schedclock()` adds to the running
  LWP's CPU estimate `l_estcpu` and recomputes its priority
  (`resetpriority()`): 63, minus the estimate (worth up to 18 levels),
  minus `p_nice`, the nice value plus 20 (so 43 for a thread at nice
  0 with no recent CPU use).
- **Decay**: once a second `sched_pstats()` (in `kern_synch.c`, called
  by `uvm_scheduler()`, which sleeps a second between rounds with
  `kpause()`) multiplies each LWP's estimate by
  2·load / (2·load + 1), so that 90 % of it is forgotten in about
  5 × load-average seconds; it also updates `%CPU` and, every five
  seconds, the load average.  An LWP asleep for over a second is left
  alone and decayed in one batch when it wakes (`updatepri()`).
  `uvm_scheduler()` is the loop that `lwp0` runs once the system is
  up.
- **Round-robin**: `sched_tick()` every 100 ms marks a time-sharing
  LWP that has had its turn; one that has had two turns without
  switching is asked to yield (`SPCF_SHOULDYIELD`).

So a thread that computes drifts down and one that mostly sleeps stays
up, which is what keeps interactive programs responsive.  All three
run from the hardclock of the CPU the thread runs on: a busy CPU
ticks, so they see what they need.

**The estimate is sampled, not measured.**  CPU use reaches
`l_estcpu`, `%CPU` and the user and system times through
`statclock()`, which charges whichever LWP is on the CPU at the
moment of the tick.  On x86 and Arm `stathz` is 0, so the samples are
taken inside the hardclock, at the same phase every period and
without jitter.  A thread that runs between ticks and sleeps across
each one is never sampled: it is reported as using little CPU and
keeps a high time-sharing priority while it uses most of a CPU
(Tsafrir, Etsion and Feitelson, "Secretly monopolizing the CPU
without superuser privileges", USENIX Security 2007).  The exact run
time is known (`l_rtime`, kept at each switch); the
[plan](Plan-CPU-power-and-scheduling#order) takes the decay from it
([Backlog](Backlog#netbsd-core-changes), core change 86).

### Real-time classes

`SCHED_FIFO` and `SCHED_RR` threads (sched(3), `pthread_setschedparam`)
have fixed priorities in 128–191.  A FIFO thread runs until it blocks
or something higher becomes runnable; `sched_tick()` gives an RR thread
a 100 ms quantum (`sched_rrticks`) and puts it behind its equals when
the quantum is used.  Nothing bounds how late an RR or FIFO thread is
woken beyond preemption itself; the deadline class is
[planned](Plan-high-resolution-timers-and-realtime#design).

### Preemption

When an LWP becomes runnable on a CPU with a higher priority than
what that CPU runs, `sched_resched_cpu()` records in
`ci_want_resched` what kind of switch is wanted:

- the CPU is idle: it is woken (an interprocessor interrupt, or on x86
  with `mwait` just the store to `ci_want_resched`, which the idle CPU
  monitors);
- the priority is at least `sched_kpreempt_pri` (`PRI_USER_RT`, 128,
  by default) and the port has kernel preemption
  (`__HAVE_PREEMPTION`: x86, not aarch64): **kernel preemption**, the
  running LWP is switched out at the next point where it holds no spin
  lock and has not disabled preemption (`kpreempt()`); soft interrupt
  threads are not preempted;
- otherwise **user preemption**: an AST makes the LWP switch on its
  way back to user mode (`preempt()` from `mi_userret()`).

So a real-time thread woken by a timer preempts kernel code at once
on x86, while a time-sharing thread waits until the running thread
returns to user mode or blocks.

### Placement and migration

Where a waking LWP runs is decided in `sched_takecpu()`
(`kern_runq.c`): an LWP bound to a CPU stays; otherwise it goes to an
idle first-class CPU of its last CPU's core, stays on its last CPU if
it would run there at once or is still cache-hot (ran within the last
10 ms), goes to an idle CPU of the waker's core, and failing all that
to the CPU with the lowest priority, searching from its last package
(`sched_bestcpu()`).  A new LWP is spread across packages.  A preempted
LWP may be sent to a better CPU (`sched_preempted()`).

The other direction is **stealing**: an idle CPU, each time its idle
loop goes round, looks for work on its SMT siblings and then, at most
every `kern.sched.skim_interval` (10 ms), on other CPUs, package by
package (`sched_idle()`, `sched_catchlwp()`).  The loop goes round
after every interrupt that ends `cpu_idle()`: on a CPU that ticks,
each hardclock (every 10 ms at `hz` 100).  An idle CPU without a tick
goes round only when something wakes it (see the wake below).

**SMT: first and second threads.**  With SMT, the first hardware
thread of each core is a *first-class* CPU and the others
second-class, and placement prefers first threads:
`sched_takecpu()` prefers an idle first-class CPU of the core, and a
preempted LWP is moved only off a second-class CPU and only to an idle
first-class one (`sched_preempted()`: moving it to a non-idle or
second-class CPU "would prevent SMT being used to maximise
throughput").  In stealing, the classes differ in rate, not in reach
(aiBSD): a second-class CPU, after its own core's siblings, goes on to
other cores too, but with its skim interval doubled, so an idle first
thread usually takes a waiting LWP before it does.  An LWP a second
thread takes while some first thread idles moves there at its next
preemption.  The result: no hardware thread idles while an LWP waits
that may run there, and while cores are idle each runs one LWP; once
runnable LWPs outnumber cores, the second threads take the rest.  In
NetBSD a second-class CPU's search ends at its own core, which leaves
second threads of other cores idle while LWPs queue behind busy first
threads.  FreeBSD's ULE likewise lets an idle CPU take work from any
CPU.

**Waking an idle CPU without a tick (aiBSD).**  Stealing is a pull:
the idle CPU has to look.  A CPU whose tick is stopped
([above](#the-tick)) goes round its idle loop only when an interrupt
wakes it, so without help LWPs would wait behind a busy CPU while
another sleeps.  `sched_kick_idle()`, called by hardclock right after
`sched_tick()`, is the push that makes up for it.  A CPU with LWPs
waiting behind the running one looks for one idle CPU of its
processor set that one of them may run on: only the highest-priority
queue counts, the one `sched_catchlwp()` takes from, and only CPUs
the LWPs' affinity allows.  It searches its own package first, then
the others, and prefers a first thread to a second.  Under that CPU's
run-queue lock it checks the CPU is still idle and sends it a
reschedule; woken, the CPU goes round its idle loop and steals in
`sched_idle()`.  Nothing is scanned while no CPU has a stopped tick
(`tick_nstopped` is 0) or nothing waits, and LWPs held on the CPU by
affinity wake nobody, so a pinned load does not wake another CPU at
every tick for nothing.  This is the tickless counterpart of a ticking
idle CPU's polling; Linux wakes an idle CPU for balancing in a
comparable way.

The rules are checked together in a model, `kern/SmtSteal.tla`
([Models of kernel protocols](Models-of-kernel-protocols)): from every
placement of a few CPU-bound LWPs on cores of two threads, with idle
CPUs ticking or not, eventually no CPU idles while an LWP waits, no
core runs two LWPs while another core's first thread idles, and no LWP
moves any more.  Variants fail as they should: the NetBSD rule; a
second thread allowed beyond its core only while no first thread is
idle (with tickless idle the wake may keep finding the second thread
while the first sleeps on); no wake; a second thread keeping its LWP
at a yield; and a first thread handing its LWP to an idle second
thread with none waiting, which never settles.

### The idle loop

Each CPU has an idle LWP (`idle_loop()`, `sys/kern/kern_idle.c`) at
priority 0.  It runs `sched_idle()`, lets UVM zero pages
(`uvm_idle()`), and if there is still nothing to run, calls
`clockintr_idle_enter()` **(aiBSD)**, then `cpu_idle()`, then
`clockintr_idle_exit()`.  `cpu_idle()` waits for an interrupt in the
machine's way: `mwait` or `hlt` on x86, or ACPI C-states once
acpicpu(4) installs its idle routine; `wfi` on Arm.  A deep C-state
pays off only when the CPU stays in it long enough, which is what
stopping the tick buys
([Plan: CPU power and scheduling](Plan-CPU-power-and-scheduling)).
When `cpu_idle()` returns, the loop switches to whatever became
runnable, or idles again.

## Following an event end to end

### A thread calls `nanosleep` for 10 ms on an otherwise idle CPU

On amd64 with TSC-deadline timers:

1. **System call.**  `nanosleep1()` computes `when` = now + 10 ms
   (`ts2deadline()`) and calls `kpause_ns("nanoslp", true, when, 0,
   NULL)`.
2. **Sleep.**  `sleepq_enter()` locks the LWP, `sleepq_enqueue()` marks
   it `LSSLEEP` with the `kpause` sync object, and `sleepq_block_ns()`
   calls `callout_schedule_ns(&l->l_timeout_ch, when, 0)`.
3. **Callout.**  Under this CPU's `cc_lock` the callout goes on the
   time tree with key `when`.  It is the tree's head, so
   `callout_event_arm()` schedules the CPU's callout event in
   clockintr for `when`; under `cq_mtx` the event becomes the queue's
   head, and since this is the CPU's own queue,
   `clockqueue_intrclock_reprogram()` writes the TSC deadline.
4. **Switch.**  `mi_switch()` finds the run queue empty and switches to
   the idle LWP.
5. **Going tickless.**  `idle_loop()` finds nothing to steal or run
   and calls `clockintr_idle_enter()`.  The wheel has nothing due for
   a while, so `callout_idle_enter()` parks the hardclock event at the
   wheel's first work, or out of reach if the wheel is empty; the
   queue's head is the callout
   event at `when`, and the timer is set for it.  `cpu_idle()` runs
   `mwait`.
6. **Interrupt.**  At `when` the local APIC interrupts.
   `clockintr_dispatch()` at `IPL_SCHED` finds the callout event due
   and runs its callback, `callout_clockintr()`, which only schedules
   the callout soft interrupt; the dispatch rearms for the next event.
7. **Soft interrupt.**  As the interrupt returns, the `softclk/N` thread
   runs `callout_softclock()`: it catches up the wheel's tick count,
   takes the timeout callout off the tree (`c_when` has passed) and
   calls `sleepq_timeout(l)`.
8. **Wakeup.**  `sleepq_timeout()` locks the LWP, sets `LW_STIMO` and
   unsleeps it; `sleepq_remove()` asks `sched_takecpu()` for a CPU --
   its own, which is idle -- puts it on the run queue at its boosted
   priority and `sched_resched_lwp()` marks `RESCHED_IDLE` in
   `ci_want_resched`.
9. **Leaving idle.**  `mwait` returns; `clockintr_idle_exit()` restarts
   the hardclock on its grid and counts the skipped periods as idle
   time; `idle_loop()` sees a runnable LWP and calls `mi_switch()`.
10. **Back in the system call.**  The LWP resumes after `mi_switch()`
    in `sleepq_block1()`, halts its timeout callout (already done, so
    the fast path), sees `LW_STIMO` and returns `EWOULDBLOCK`, which
    `nanosleep1()` turns into success after checking the clock: no
    time is left.  On the way to user mode the boost is gone and the
    LWP runs at its time-sharing priority.

The wakeup comes microseconds after `when`
([measured](Plan-high-resolution-timers-and-realtime#layer-1-clock-interrupt-queues));
on a port with a periodic tick the same sleep would be a tick callout,
rounded up to whole ticks and run at the first tick after.

### A once-a-second kernel callout on an idle machine

A driver's watchdog does `callout_schedule(&sc->sc_tick, hz)` from its
own function:

1. The function runs on CPU *A*, and reschedules from there, so the
   callout stays on *A* (`cc == occ`): it is put on *A*'s `cc_todo`
   with `c_time` = `cc_ticks` + 100.
2. The soft interrupt, still running, finds it not due and puts it in
   level-0 bucket `c_time & 255`, marking the bucket busy.
3. *A*'s idle loop: `callout_wheel_next()` finds that bucket 100 ticks
   ahead, so the hardclock event is parked one second out; no other
   event is due, and the timer is set for that.
4. One second later the hardclock event fires.  Its callback sees the
   CPU stopped and calls `callout_idle_exit()`: the wheel is caught up
   100 ticks, which moves the bucket to `cc_todo`, the hardclock is
   restarted, and the soft interrupt is scheduled.
5. The soft interrupt runs the watchdog, which reschedules itself; the
   CPU idles again, and stops its hardclock again for one second.

Each such callout costs its CPU one wake a second, and several
callouts that each stay on their own CPU wake several CPUs.  The
process statistics are another such wake: `uvm_scheduler()` sleeps
`kpause(..., hz, ...)` between rounds of `sched_pstats()`.

## Where this goes

What still wakes an idle machine, and the directions taken -- running
an idle CPU's unbound callouts on an awake CPU, windows instead of
points, aligned wakes -- are in
[the plan](Plan-high-resolution-timers-and-realtime#what-still-wakes-an-idle-machine).

## Try it

- `sysctl kern.timecounter` — the counters, their qualities, the one
  in use.
- `sysctl kern.clockintr` — the timer driving the queues and the
  statistics; compare `run`, `early`, `steps` and `stops` over a
  minute at rest.
- `sysctl kern.clockrate` — `hz`, `stathz`, `profhz`.
- `vmstat -e | grep callout` — per-CPU counts of late callouts and of
  waits in `callout_halt()`.
- `ps -o pid,pri,nice,%cpu,comm` — time-sharing priorities moving with
  CPU use; schedctl(8) sets a thread's class and priority.
- `dtrace -n 'profile-997 { @[cpu, execname] = count(); }'` — where
  LWPs run, sampled in the kernel by CPU.  Placement is best measured
  this way: ps(1) needs a CPU itself, preempts a spinner and so shows
  moves its own sampling causes.
- `tests/kernel/t_wakelat` — how late sleeps wake, by clock, class and
  load.
- In ddb, `show callout` lists the wheels.

## Further reading

timecounter(9), clockintr(9), hardclock(9), callout(9), condvar(9),
kpause(9), mi_switch(9), sched(3), schedctl(8); Varghese and Lauck (SOSP 1987) for the wheel; McKusick,
Neville-Neil and Watson, *The Design and Implementation of the FreeBSD
Operating System*, on timecounters and decay-usage scheduling.  Design
and rationale: [Plan K9](Plan-high-resolution-timers-and-realtime),
[Plan K1](Plan-CPU-power-and-scheduling).
