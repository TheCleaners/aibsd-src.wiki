*Part B2, chapter 4 (The kernel: execution) · previous: [Threads, processes and tasks](Threads-processes-and-tasks) · [contents](Home) · next: [Clocks and timecounters](Clocks-and-timecounters)*

# Time, timers and scheduling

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
`kern.timecounter.choice`).  The counters, their qualities, the
real-time clock and NTP are in
[Clocks and timecounters](Clocks-and-timecounters).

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

`clock_getres(2)` accepts the system clocks and the CPU-time clock IDs
of processes and threads, including those of other processes and
threads from `clock_getcpuclockid(3)` and `pthread_getcpuclockid(3)`;
the CPU-time clock of a process or thread that no longer exists gives
`EINVAL`.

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

**A reading a little behind the last windup is no time passed.**  The
CPUs' counters need not agree to the count, so a CPU may read a value
slightly older than the `th_offset_count` another CPU's windup stored.
The masked difference is then a huge number.  At 32 bits that put the
clock about one wrap ahead; at 64 bits it would be 2^64 counts,
centuries: the uptime would jump for good if a windup met it, and a
clock interrupt scheduled from it would never come, so the clock would
stand still.  `tc_delta()` therefore takes a difference above half the
range of a counter wider than 32 bits as zero: no such counter advances
by half its range between two windups.  Narrower counters cannot tell
the two cases apart and keep the masked value.  `vmstat -e` counts these
readings under "timecounter went backwards", with the largest step seen
("went backwards by, at most").  `tests/modules/t_timecounter` runs the
clock from a test counter that steps back on every third reading.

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
  preemption checks;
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

### Callouts on the realtime clock (aiBSD)

POSIX `clock_settime()` asks that absolute time services based on
`CLOCK_REALTIME` expire when the clock reads their time -- at once if a
step takes the clock past it -- and that a step leave relative ones
alone.  A deadline fixed in uptime when it is armed cannot do that, so
callouts take a clock: `callout_schedule_clock()` and
`callout_reset_clock()` accept `CLOCK_MONOTONIC` (nanoseconds of
uptime, as `callout_schedule_ns()`) or `CLOCK_REALTIME` (nanoseconds
since the Epoch).

- **One tree, one key space.**  A realtime callout (`CALLOUT_REALTIME`)
  goes on its CPU's time tree like any other, keyed by the uptime its
  deadline stands for: the deadline less the boot time that CPU keys
  realtime callouts by, `cc_rtbase`.  A deadline before boot gives key
  0 and stays due.
- **A step rebases every CPU.**  `tc_setclock()` changes the boot time
  and calls `callout_realtime_stepped()`, which rebases each CPU under
  its lock: the realtime callouts on its tree and its to-do list move
  by the change of the boot time, and the CPU's event is set again by
  the tree's head.  A step forward brings them nearer, a step back
  pushes them out.
- **A schedule rebases first.**  A realtime schedule rebases the CPU it
  takes before computing the key, so a new callout is never keyed by a
  boot time that a step has made stale.
- **Only steps move them.**  `adjtime(2)` and NTP slew the rate; the
  uptime clock follows, and no key changes.
- `callout_t` keeps its size: the clock is a flag, so the change is no
  ABI change for modules.

The waiting primitives take a clock too: `sleepq_block_clock()`,
`cv_timedwait_sig_clock()` and `kpause_clock()`, and `ts2deadline()`
hands back the clock its deadline is in.  Rump kernels, whose clock is
not stepped under them, convert a realtime deadline to the time left
when they start to wait.

The model `tests/models/kern/CalloutTime.tla` covers realtime callouts,
steps and the rebase (`CalloutTime_rt.cfg`): **RtNoEarly** (a realtime
callout never runs before the clock reads its deadline, unless that had
passed when it was scheduled or a step is under way) and
**KeyedByBase** (a pending realtime callout is keyed by its CPU's
base).  The variants `norebase` (a schedule without the rebase) and
`noshift` (a rebase that does not move the keys) break them, and
`norearm` (a rebase that does not set the event again) breaks
Covered.  `tests/kernel/t_clock_step` steps the clock against each
service below and puts it back; it needs root and runs exclusively.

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
runs early, the event always covers the tree; realtime callouts follow
steps), ClockIntr (the queues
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
call locks the LWP wherever it is.  The sleep table, sync objects
and the lock order among these locks are taken apart in [LWPs, their locks and sleep queues](LWPs-their-locks-and-sleep-queues).

### The kernel's waiting functions

| Call | Time given as | Underneath |
|---|---|---|
| `cv_timedwait(cv, mtx, ticks)`, `mtsleep`, `tsleep` | ticks | `sleepq_block(timo)`, a tick callout |
| `kpause(wmesg, intr, ticks, mtx)` | ticks | the same, on no queue |
| `cv_timedwait_ns()`, `cv_timedwait_sig_ns()`, `kpause_ns()` (aiBSD) | an absolute deadline in ns of uptime, and a slack | `sleepq_block_ns()`, a time callout |
| `cv_timedwaitbt(cv, mtx, bt, epsilon)` | a duration; `epsilon` is the slack | `cv_timedwait_ns()` with one deadline for the whole wait |

A wait loop that may wake before its condition holds keeps one
deadline for all its rounds, so the rounds add up to the timeout
([Execution contexts and deferred work](Execution-contexts-and-deferred-work#time)).

### User-facing waits

`nanosleep(2)` and `clock_nanosleep(2)` (`nanosleep1()` in
`sys/kern/kern_time.c`) turn the request into a deadline with
`ts2deadline()` and sleep with `kpause_clock()`.  A relative sleep, on
any clock, is a deadline in uptime, which a step of the realtime clock
does not move.  An absolute sleep on `CLOCK_MONOTONIC` is the deadline
itself; an absolute sleep on `CLOCK_REALTIME` waits on the realtime
clock ([above](#callouts-on-the-realtime-clock-aibsd)), so it ends
when the clock reads its time, at once if a step passes it.  The same
holds for every absolute `CLOCK_REALTIME` wait: `lwp_park` and with it
the timed pthread waits, `sem_timedwait` and `sem_clockwait`,
`mq_timedsend` and `mq_timedreceive`, `futex` waits with
`FUTEX_CLOCK_REALTIME`, and `EVFILT_TIMER` with `NOTE_ABSTIME`.  A
relative `futex` timeout runs in uptime whatever its clock.
The CPU time clocks stay on ticks, and `clock_nanosleep` does not
sleep on them: it fails with `EINVAL` for the calling thread's own
CPU-time clock, which could never advance while the thread sleeps, and
with `ENOTSUP` for the other CPU-time clocks.  The pthread
waits (`_lwp_park`), `futex(2)` waits, `poll`, `select`, `kevent`
waits, `sem_timedwait`, `sigtimedwait` and the message queue waits use
deadlines likewise
([layer 2](Plan-high-resolution-timers-and-realtime#layer-2-callouts-and-sleeps-due-at-a-time)).
`sigtimedwait` with a timeout already in the past polls: it returns a
pending signal of the set, or fails with `EAGAIN`.

## User timers

- **Interval timers and POSIX timers** (`setitimer(2)`,
  `timer_create(2)`, `timer_settime(2)`, `timerfd`; `kern_time.c`):
  a timer on `CLOCK_REALTIME` or `CLOCK_MONOTONIC` is a time callout
  at the timer's value (`itimer_arm_real()`), guarded by
  `itimer_mutex` (`IPL_SCHED`).  Its function (`itimer_callout()`)
  fires the timer -- queueing it for `ptimer_intr`, a `SOFTINT_CLOCK`
  soft interrupt that posts the signal, or waking the `timerfd` --
  then computes the next value from the precise time and counts
  overruns.  A timer keeps its value on the clock it is measured by
  (`it_base`): an absolute `CLOCK_REALTIME` timer (`TIMER_ABSTIME`)
  runs on the realtime clock and follows steps; a relative one
  (`timer_settime` without `TIMER_ABSTIME`, `ITIMER_REAL`, `timerfd`)
  runs in uptime, reloads included, so a step moves neither its next
  expiry nor its period.  `ITIMER_VIRTUAL` and `ITIMER_PROF`, and the
  `CLOCK_VIRTUAL` and `CLOCK_PROF` timers, count CPU time and are
  charged a tick at a time by `ptimer_tick()` from each hardclock, so
  their resolution is the tick.  Their interval may still be shorter
  than a tick (down to the floor below): `itimer_decr()` counts each
  further expiration within the tick as an overrun, as a real timer's
  callout does, and reloads the timer with what is left of the
  interval.  So a CPU-time timer delivers at most one signal per tick,
  and `timer_getoverrun(2)` reports the rest, capped at
  `DELAYTIMER_MAX` (32) ([Backlog](Backlog#netbsd-core-changes), core
  change 113).  The timer's own count saturates at `INT_MAX` rather
  than wrapping.
- **Reading an armed timer.**  A zero `it_value` means "disarmed", so
  an armed timer never reads as zero: `getitimer(2)` rounds a
  remaining time below one microsecond up to the next microsecond,
  and `timer_gettime(2)` on a timer whose expiry has passed but whose
  callout has not yet run reports the time to the next period of a
  periodic timer, or one nanosecond for a one-shot; a timer read in
  the very nanosecond of its expiry also reads as armed.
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
or `LSZOMB`.  Which function makes each transition, and under which
locks: [LWP state](LWPs-their-locks-and-sleep-queues#2-lwp-state).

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

### Policies from user threads

A thread's **policy** and **priority** are what sched(3) and
`pthread_setschedparam` set (`sys/kern/sys_sched.c`); libpthread
claims `_POSIX_THREAD_PRIORITY_SCHEDULING`, and its interfaces hold
together as follows:

- **`SCHED_OTHER` has no settable priority.**  Its priority is the
  time-sharing one the scheduler computes, so the range
  `sched_get_priority_min` and `_max` report for it is 0 alone, and
  `sched_getparam` reports 0 for such a thread.  Reading a thread's
  parameters and setting them back is then a no-op that succeeds.  The
  kernel also takes -1 (`PRI_NONE`), the range's former value, from
  existing binaries.
- **Explicit scheduling is applied or fails.**  `pthread_create` with
  `PTHREAD_EXPLICIT_SCHED` starts the new LWP suspended, sets the
  attribute's policy and priority (`SCHED_OTHER` if the attribute
  carries none), and only then lets it run.  If the policy cannot be
  set (`EPERM` for an unprivileged caller asking for a real-time class),
  `pthread_create` returns that error and the LWP, already made,
  exits without running the start routine.
- **System contention scope only.**  Every thread is a kernel LWP that
  competes with all others on the machine, so the scope attribute
  reports `PTHREAD_SCOPE_SYSTEM` and refuses `PTHREAD_SCOPE_PROCESS`
  with `ENOTSUP`.

`tests/lib/libpthread/t_schedparam.c` checks the round trip, the
scope, explicit and inherited policies, `EPERM` for an unprivileged
explicit `SCHED_FIFO`, and that a higher-priority FIFO thread preempts
its creator on one CPU.

### Preemption

When an LWP becomes runnable on a CPU with a higher priority than
what that CPU runs, `sched_resched_cpu()` records in
`ci_want_resched` what kind of switch is wanted:

- the CPU is idle: it is woken (an interprocessor interrupt, or on x86
  with `mwait` just the store to `ci_want_resched`, which the idle CPU
  monitors);
- the priority is at least `sched_kpreempt_pri` (`PRI_USER_RT`, 128,
  by default) and the port has kernel preemption
  (`__HAVE_PREEMPTION`: of the main ports only x86; mips and riscv have
  the definition under `#if 0`, arm and aarch64 lack it): **kernel preemption**, the
  running LWP is switched out at the next point where it holds no spin
  lock and has not disabled preemption (`kpreempt()`); soft interrupt
  threads are not preempted;
- otherwise **user preemption**: an AST makes the LWP switch on its
  way back to user mode (`preempt()` from `mi_userret()`).

So a real-time thread woken by a timer preempts kernel code at once
on x86, while a time-sharing thread waits until the running thread
returns to user mode or blocks.

**Kernel threads give way between pieces of work.**  Where the port has
no kernel preemption (every main port but x86), a kernel thread
keeps its CPU until it sleeps, whatever runs at higher priority.  A
thread that serves a queue whose work is always queued again by the
time it is done never sleeps, and then network threads, `init` and the
program that would end the work wait on that CPU for good.  So such a
thread calls `preempt_point()` between two pieces of work: it switches
if a switch is wanted (`ci_want_resched`), and costs a load otherwise.
The Linux workqueue thread does (`linux_work.c`); the work-queue models
cover the yield, which happens with the queue's lock free.

### From a wakeup to running

A wakeup (`cv_signal()`, `cv_broadcast()`, a timeout, a signal) ends
in `sleepq_remove()` (`sys/kern/kern_sleepq.c`), with the sleep queue
and the LWP locked:

1. The LWP leaves the sleep queue, and its wait channel and sleep
   object are cleared.
2. If it is stopped or suspended, it stays so: whoever stopped it sets
   it running again.
3. If it is still on its CPU (`LP_RUNNING`: it has queued itself and
   not yet finished switching away), it is only marked `LSONPROC`, and
   its own `mi_switch()` takes it as a preemption and keeps it runnable.
4. Otherwise the scheduler's wake hook runs (for SCHED_4BSD, the batch
   decay of a long sleep), `sched_takecpu()` picks a CPU (see
   [Placement](#placement-and-migration)), and under that CPU's
   `spc_mutex` the LWP becomes `LSRUN`, goes on the run queue at its
   boosted priority, and `sched_resched_lwp()` compares that priority
   with what the CPU runs.

What the CPU is then asked to do depends on what it runs
(`sched_resched_cpu()`, `cpu_need_resched()` on x86):

| The target CPU runs | Request in `ci_want_resched` | How it learns of it |
|---|---|---|
| its idle LWP | `RESCHED_IDLE` | the store itself, when it waits in `mwait` on that word; otherwise an IPI |
| something of lower priority, below `kern.sched.kpreempt_pri` | `RESCHED_UPREEMPT` | an AST (an IPI if remote); the switch happens on the way back to user mode |
| something of lower priority, at least `kpreempt_pri`, on a port with kernel preemption | `RESCHED_KPREEMPT` | an IPI that triggers the preemption soft interrupt (`SIR_PREEMPT`), or that soft interrupt directly if local |
| something of equal or higher priority | nothing | the LWP waits its turn on the queue |

```mermaid
sequenceDiagram
  %% level: 3. Parent: reaching another CPU, which mechanism runs on top of which (Execution contexts and deferred work). Children: none.
  %% code: sys/kern/kern_condvar.c cv_wakeup_one; sys/kern/kern_sleepq.c sleepq_remove; sys/kern/kern_runq.c sched_takecpu, sched_enqueue, sched_resched_lwp, sched_resched_cpu; sys/arch/x86/x86/x86_machdep.c cpu_need_resched; sys/kern/kern_idle.c idle_loop; sys/kern/kern_synch.c mi_switch, nextlwp, kpreempt
  participant W as waker, CPU A
  participant Q as CPU B's run queue
  participant B as CPU B
  participant T as woken LWP
  W->>W: cv_signal(): sleep queue locked, sleepq_remove()
  W->>Q: sched_takecpu() chooses B, spc_mutex of B, LSRUN, sched_enqueue()
  W->>B: sched_resched_lwp(): priority above what B runs?
  alt B is idle
    W->>B: RESCHED_IDLE stored, mwait wakes (or an IPI)
    B->>B: idle_loop() sees work, mi_switch()
  else B runs a time-sharing thread
    W->>B: RESCHED_UPREEMPT, AST by IPI
    B->>B: on the way to user mode: preempt(), mi_switch()
  else priority at least kpreempt_pri (x86)
    W->>B: RESCHED_KPREEMPT, IPI, SIR_PREEMPT pending
    B->>B: at the next point allowed: kpreempt(), mi_switch()
  end
  B->>Q: nextlwp(): head of the highest list, request cleared
  B->>T: cpu_switchto()
  T->>T: releases the previous LWP's lock, returns from its sleep
```

*Level 3 ([diagrams](Diagrams)).  When does a woken thread get a CPU,
and who tells that CPU?*  The waker only queues the LWP and leaves a
request; the target CPU switches at its own next safe point, which
depends on what it was running.

### Kernel preemption, step by step (x86)

Kernel preemption is a request that waits for a point where switching
is safe:

1. `sched_resched_cpu()` sets `DOPREEMPT_ACTIVE` in the running LWP's
   `l_dopreempt` and `RESCHED_KPREEMPT` in the CPU's request word.
2. The CPU gets the preemption soft interrupt pending (`SIR_PREEMPT`,
   through `X86_IPI_KPREEMPT` from another CPU).  It runs at
   `IPL_PREEMPT`, just above `IPL_NONE`, so it is taken only when the
   CPU's IPL drops to nothing, that is when no spin mutex is held.
3. The preemption is also tried where code ends a section that forbade
   it: `kpreempt_enable()` when the count reaches zero, and the release
   of the kernel lock.
4. `kpreempt()` (`sys/kern/kern_synch.c`) switches unless one of these
   holds, and then defers, counting why: preemption disabled
   (`kpreempt_disable()`, `l_nopreempt`), the kernel lock held or
   wanted on this CPU, the IPL raised (the soft interrupt is triggered
   again, to run when it drops); a soft interrupt thread is never
   preempted.  Otherwise it marks the LWP preempting and calls
   `mi_switch()`, which puts it back on its run queue as `LSRUN`.

Holding an adaptive mutex does not stop preemption: a thread that wants
the mutex sees its owner off its CPU and sleeps on the turnstile
instead of spinning, and lends its priority to the owner
([turnstiles](LWPs-their-locks-and-sleep-queues#turnstiles)).
`vmstat -e | grep kpreempt` shows the immediate preemptions and the
deferrals by reason.

### The knobs

| sysctl | Default | Meaning |
|---|---|---|
| `kern.sched.name` | `4.4BSD` | the policy compiled in (SCHED_4BSD) |
| `kern.sched.rtts` | 100 ms | the round-robin quantum of `SCHED_RR` and of time-sharing turns |
| `kern.sched.kpreempt_pri` | 128 where the port has kernel preemption (0 in `DEBUG` kernels), else 1000 (never) | lowest priority that preempts kernel code |
| `kern.sched.cacheht_time` | 10 ms | an LWP that ran more recently is cache-hot: it stays on its CPU, and gentle stealing leaves it |
| `kern.sched.skim_interval` | 10 ms | how often an idle CPU looks beyond its own core for work |
| `kern.sched.min_catch` | 1 | how many migratable LWPs a queue must hold before a gentle thief takes one |
| `kern.sched.timesoftints` | 0 | charge soft interrupt threads with their CPU time |

Stealing (`sched_catchlwp()`) takes the highest-priority LWP that may
migrate: not bound, allowed on the thief by its affinity, in the same
processor set, and, unless the thief is a first-class CPU robbing a
second-class one, not cache-hot.

### Placement and migration

Where a waking LWP runs is decided in `sched_takecpu()`
(`kern_runq.c`): an LWP bound to a CPU stays; otherwise it goes to an
idle first-class CPU of its last CPU's core, stays on its last CPU if
it would run there at once or is still cache-hot (ran within the last
10 ms), goes to an idle CPU of the waker's core, and failing all that
to the CPU with the lowest priority, searching from its last package
(`sched_bestcpu()`).  A new LWP is spread across packages.  A preempted
LWP may be sent to a better CPU (`sched_preempted()`).

**Moving an LWP that runs.**  A running LWP cannot be moved at once:
`lwp_migrate()` notes the CPU it is to go to in `l_target_cpu`.  When it
next switches away it goes on its own CPU's run queue as usual,
`spc_migrating` points at it, and while that is set the CPU runs only
its idle LWP, which moves it (`sched_idle_migrate()`).  Until then the
LWP is an ordinary member of a run queue, and two things can happen to
it:

- **Its priority changes**, which takes it off the queue and puts it
  back.  The migration stays under way: the LWP goes back on the same
  queue and the idle LWP still moves it.  (Losing the migration here
  would leave the LWP where it was, even outside its affinity set.)
- **Another CPU takes it** (stealing, `sched_catchlwp()`).  That CPU
  will do: the migration is cancelled wholly, `spc_migrating` and
  `l_target_cpu` both cleared.

**Nothing migrates to a CPU that goes offline.**  Taking a CPU away
moves every LWP that *belongs* on it: one that is there and may leave,
and one elsewhere whose `l_target_cpu` is that CPU
(`sched_goes_to()`), in `cpu_xc_offline()` and in `pset_assign(2)`.
After that, `sched_takecpu()` and the rest no longer choose the CPU,
and whoever chose it before held the LWP's lock until the choice was
visible.  An LWP whose processor set keeps no other CPU it may run on
stays where it is: taking the last CPU from a set in use leaves its
bound LWPs there rather than finding them none.

**Taking a CPU offline** (`cpu_setstate()`) is a low-priority
cross-call *to that CPU* (`cpu_xc_offline()`).  What runs there at
that moment is the cross-call thread, so no other LWP of that CPU is on
a processor, and the case "is running" need not be handled.  If an LWP
cannot be moved (its affinity leaves it no other online CPU), the
offline flag is taken back and the request fails with `EBUSY`; so does
a request to take the last online CPU of a processor set.

`tests/models/kern/SchedMigrate.tla` covers the run queues while LWPs
migrate, change priority, are stolen and lose CPUs; `t_pset` and
`t_affinity` test the set and priority cases on a running kernel.

**A request to reschedule is not lost.**  `sched_resched_cpu()`
drops the run queue lock before it sets `ci_want_resched` (a CPU
waiting in `mwait` wakes on the store and would otherwise block on the
lock at once), and `nextlwp()` clears that word with a plain store
under the lock.  A clear that overwrites a request does no harm: the
LWP behind the request was queued under the same lock, before the
clear, and `sched_nextlwp()` has already seen it.  A request that
lands after the clear costs one needless pass through the scheduler.

The other direction is **stealing**: an idle CPU, each time its idle
loop goes round, looks for work on its SMT siblings and then, at most
every `kern.sched.skim_interval` (10 ms), on other CPUs, package by
package (`sched_idle()`, `sched_catchlwp()`), with both run queue
locks held (`spc_dlock()`).  The loop goes round
after every interrupt that ends `cpu_idle()`: on a CPU that ticks,
each hardclock (every 10 ms at `hz` 100).  An idle CPU without a tick
goes round only when something wakes it.

**SMT: first and second threads.**  With SMT, the first hardware
thread of each core is a *first-class* CPU and the others
second-class, and the scheduler keeps work on first threads:
`sched_takecpu()` prefers an idle first-class CPU of the core; a
preempted LWP is moved only off a second-class CPU and only to an idle
first-class one (`sched_preempted()`: moving it to a non-idle or
second-class CPU "would prevent SMT being used to maximise
throughput"); and `sched_idle()` on a second-class CPU looks only at
its own core's siblings, then stops.  So once runnable threads
outnumber cores, threads queued behind busy first threads wait while
second threads of other cores stay idle: in that range the scheduler
is not work-conserving.  With 16 CPU-bound threads on 8 cores of 2
threads, some CPUs run two to four threads while three or four second
threads idle, for as long as the load lasts, with or without the tick
on idle CPUs.

The plain fix, letting an idle second thread steal from other cores
too, has a cost that sets the constraint for a real one.  With
tickless idle, an idle CPU takes work only when something wakes it.
A second thread that has just gone idle and steals across cores at
once puts an LWP on a core that is already busy while a first thread
elsewhere sleeps, and the LWP shares that core until its next
preemption moves it.  Short-lived processes pay that each time: under
such a rule a parallel build with one job per core runs about 8 %
slower, while the gain, CPU-bound threads on every hardware thread,
does not show in build times.  So the next rule must bound how long
an LWP shares a core while a first thread idles, and it is measured on
a parallel build on real SMT hardware, at one job per core, one and a
half and two, before it lands, under the
[K1 plan](Plan-CPU-power-and-scheduling#order)
([Backlog](Backlog#netbsd-core-changes), core change 87).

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

`cpu_idle()` must look at `ci_want_resched` **with interrupts
disabled** before it waits: an interrupt between the idle loop's own
check and the wait instruction can make a thread runnable, and a CPU
that then waits sleeps until its next timer.  With the tick that cost
at most a tick; a CPU that has stopped its clock may sleep for its
next timer, seconds or an hour away.  On arm, aarch64 and riscv the
check comes right before `wfi`, which wakes for an interrupt that is
pending even while interrupts are masked.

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

## Planned changes

- [Plan high resolution timers and realtime](Plan-high-resolution-timers-and-realtime) — K9: timers that fire when due, idle CPUs without a tick, bounded wakeup latency.
- [Plan CPU power and scheduling](Plan-CPU-power-and-scheduling) — K1: CPU clock rates, idle states and thread placement as one design.
