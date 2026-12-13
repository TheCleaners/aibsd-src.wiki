*Project · [Plans](Plans) · changes [Time, timers and scheduling](Time-timers-and-scheduling), [LWPs, their locks and sleep queues](LWPs-their-locks-and-sleep-queues) · [contents](Home)*

# Plan: high-resolution timers and realtime scheduling (K9)

Scope of roadmap milestone **K9**: timers that fire when they are due
rather than on the next tick, CPUs that take no timer interrupt while
they idle, and threads whose wakeup latency is bounded.  Written before
implementation; steps are updated as they land.  See the
[Roadmap](Roadmap#phase-1--toolchain-and-graphics-in-parallel) for where
K9 sits, and [Plan: CPU power and scheduling](Plan-CPU-power-and-scheduling)
(K1), whose measurements show what the tick costs.  How the timers
and the scheduler work as built, end to end, is in
[Time, timers and scheduling](Time-timers-and-scheduling).

## What exists

**The tick.**  Each CPU takes a periodic clock interrupt at `hz`
(100 on most ports) and runs `hardclock()` (`sys/kern/kern_clock.c`):
it advances time, runs the scheduler's tick, accounts the running
thread, and lets the callout wheel (`sys/kern/kern_timeout.c`) fire
what is due.  A callout's time is a count of ticks, so no timer fires
sooner than one tick (10 ms at `hz` 100), every timeout is rounded up
to whole ticks, and the interrupt comes on every tick whether anything
is due or not, waking idle CPUs.  `statclock()` does the statistics
and profiling sampling, on the same or a second periodic clock.  The
wheel and the tick remain; on the main ports layers 1 and 2
([below](#layer-1-clock-interrupt-queues)) add callouts and sleeps due
at a time beside them, and idle CPUs stop the tick
([below](#idle-cpus-without-a-tick)).

**Who calls `hardclock()`.**  About 100 machine-dependent timer
drivers, one or more per port.  Each programs its hardware for a
fixed period.  The ones the main ports use can do one-shot: the Arm
generic timer (`sys/arch/arm/cortex/gtmr.c`) and the x86 local APIC
(`sys/arch/x86/x86/lapic.c`), both one-shot under layer 1
([below](#layer-1-clock-interrupt-queues)), the RISC-V SBI timer, and
Xen's event timer.

**The tick interface.**  About 1,100 `callout_reset` and
`callout_schedule` calls in the kernel, plus everything that waits a
number of ticks: `mstohz`, `kpause`, `cv_timedwait`, `mtsleep`.

**DTrace's cyclics.**  NetBSD already carries an older copy of
illumos's cyclic subsystem, by way of FreeBSD
(`external/cddl/osnet/dev/cyclic/`, with `cyclic_machdep.c` for i386,
arm and mips); DTrace's `profile` and `tick` providers use it.  Its
backend's `reprogram()` only records the requested expiry, and the
cyclics are polled from `statclock()` through `cyclic_clock_func[]` in
`kern_clock.c`.  So high-rate profile probes (`profile-997` and up)
fire at the statclock rate in practice, not at the rate asked for.

**Tick readers.**  About 100 places read the tick counter
(`getticks()`, `hardclock_ticks`) to measure intervals or stamp
events; they need a tick count even when no tick interrupt runs,
which the count kept by the time gives them
([below](#idle-cpus-without-a-tick)).

**Realtime.**  `SCHED_FIFO` and `SCHED_RR` threads run above
time-sharing ones, and turnstiles lend a waiter's priority to a lock
holder for some lock types.  Nothing bounds the wakeup latency, and
nothing measures it.

## Prior art

| System | What it has | Licence; use |
|---|---|---|
| OpenBSD | `clockintr` (`sys/kern/kern_clockintr.c`, about 670 lines): a per-CPU clock queue on one-shot timers, behind an `intrclock` interface (`ic_rearm(ns)`, `ic_trigger()`); hardclock, statclock, schedclock and profclock are ordinary clock events; on amd64, i386, arm64, arm, riscv, powerpc64, sparc64 and others | ISC; portable with its notice |
| FreeBSD | `callout_reset_sbt` (`kern_timeout.c`) with times in `sbintime_t` and a precision argument; event timers (`kern_clocksource.c`, eventtimers(4)) programmed for the next callout | BSD; portable |
| Zircon | deadlines with timer slack (a slack amount and a mode: early, late or centre); a `timer.coalesced` counter; deadline profiles (capacity, deadline); priority inheritance that carries deadline parameters; bandwidth reservation setting the minimum CPU operating point | MIT; its kernel is now in Rust, so ideas are taken and code ported to C with its notices |
| XNU | `timer_call` with urgency classes (normal, critical, background) setting slack; `THREAD_TIME_CONSTRAINT_POLICY` (period, computation, constraint) | APSL; ideas only, no code |
| Haiku | per-CPU sorted event lists and `arch_timer_set_hardware_timer`, a one-shot timer with no tick: the minimal form | MIT; portable |
| Linux | hrtimers, `NO_HZ`, `SCHED_DEADLINE` (EDF with a constant-bandwidth server: runtime, deadline, period) | GPL; concepts only |
| illumos | cyclics, `timeout_generic` callouts, a hybrid `lbolt`, a deadman timer; the RT, FX and SDC scheduling classes | CDDL, a file-level copyleft: CDDL files live as separate files under `external/cddl` (as ZFS and DTrace do), never in `sys/kern`; so design ideas, and the DTrace-side code already in the tree |

OpenBSD's timeouts stay tick-scanned (`timeout_add_nsec` rounds up to
ticks), so OpenBSD is the model for the clock interrupts only, and
FreeBSD for the callouts.  The core timer layers stay under BSD and ISC
licences.

**What illumos shows** (`uts/common/os/cyclic.c`, `callout.c`,
`clock.c`; `uts/common/disp/rt.c`, `fx.c`, `sysdc.c`):

- **Cyclics**: per-CPU interval timers of arbitrary resolution on
  timestamp-compare hardware, kept in a per-CPU array heap with a
  deterministic downheap, fired by a wait-free `cyclic_fire()`.  A late
  backend causes latency bubbles but never wrong results, and a
  spurious fire is harmless.  Each cyclic fires at one of three levels
  (high, lock, or low interrupt level).  A cyclic can be bound to a CPU
  or a CPU partition, and is moved ("juggled") to another CPU when its
  CPU goes offline or its binding changes; omnipresent cyclics fire on
  every online CPU.  The backend interface is enable, disable,
  reprogram (to an absolute time) and cross-call.
- **Callouts** (`timeout_generic`): per-CPU tables in high-resolution
  time, a heap plus a hash by ID.  Flags: round up, absolute, and
  wall-clock (`HRESTIME`): wall-clock timers are re-sorted when the
  time of day is set, which POSIX `TIMER_ABSTIME` on `CLOCK_REALTIME`
  needs.  Two execution classes: realtime callouts run at low
  interrupt level, normal ones in a taskq thread.  Callouts expiring
  together share a list, grouped by a resolution and tolerance.
- **Hybrid `lbolt`**: the old tick counter computed on demand from
  high-resolution time; while callers read it heavily, a cyclic
  increments it at the tick rate instead, and stops again when they
  calm down.
- **Deadman**: a cyclic that panics when the clock interrupt stops
  advancing.
- **Scheduling classes**: RT, fixed priorities with a tunable time
  quantum per priority (`rt_dptbl`); FX, fixed priority; SDC (system
  duty cycle), which gives CPU-heavy kernel threads (ZFS's compression
  and checksum taskqs while syncing) a target duty cycle, the share
  of time on CPU among the time they could run, so they cannot cause
  latency bubbles for other threads.

## Design

Three layers, each with its model.

**1. Clock interrupts** (machine-dependent; OpenBSD's clockintr).  Each
CPU keeps a queue of clock events ordered by expiry and programs its
timer, through an `intrclock` driver interface (`rearm(ns)`,
`trigger()`), for the earliest.  hardclock, statclock, the scheduler's
tick and round-robin, and profiling become events on that queue.
statclock's period is randomized within a range, so sampling cannot
alias with periodic work.  This is structurally closest to NetBSD's
`kern_clock.c`.  Timer drivers without one-shot hardware keep periodic
mode behind the same interface; the main ports switch first: the Arm
generic timer, the x86 local APIC with TSC-deadline, RISC-V, Xen.
From illumos's cyclics come the rules: events fire at one of three
levels (high, lock, low interrupt level); an event can be bound to a
CPU or a CPU partition and moves when its CPU goes offline or the
binding changes (which the CPU partitioning of the self-healing work,
roadmap H1, relies on); omnipresent events fire on every CPU; and a
late or spurious interrupt may delay an event but never make it wrong.
The cyclic backend under DTrace gets a real one-shot `reprogram()` on
this layer, so profile probes fire at the rate asked for.  The tick
counter keeps working without a tick as illumos's hybrid `lbolt` does:
computed from the time on demand, incremented by an event only while
it is read heavily.  (As built, the count needs no such switch: every
ticking CPU raises it to the count of its own expiry, and reads
compute it from the time only while no CPU ticks;
[below](#idle-cpus-without-a-tick).)  A deadman event that panics when the clock stops
advancing joins H1's reflexes.

Rules layer 1 must keep, each checked by a model of the design with
a variant that breaks it ([Models of kernel protocols](Models-of-kernel-protocols)).
A CPU without a tick is woken by nothing but its own timer, so an
event that becomes the earliest on another CPU's queue must make that
CPU reprogram its timer (an interprocessor interrupt, as FreeBSD's
`cpu_new_callout` sends); otherwise the event waits for whatever
happens to wake the CPU next.  The same holds for events moved off a
CPU going offline: the CPU receiving them is kicked.  Scheduling looks
up an event's CPU before taking that CPU's queue lock, so it checks
the binding again under the lock; an event put on the queue of a CPU
that has just gone offline would never fire.  The handler compares
the earliest event's time with the clock before running it, since
interrupts can come early or spuriously.  A cancel or a new schedule
that comes while an event's function runs overrides the function's
own request to run again.  For the tick counter computed on demand,
the first periodic increment after a switch to counting comes at the
next tick boundary strictly after the time read; rounding the time up
to a boundary would make it fire at once when the switch lands exactly
on one, and the counter would run a tick ahead of the clock.  The
count as built keeps the same rule by raising to an expiry's own
count, never past the time (NotAhead in its model).

**2. High-resolution callouts** (machine-independent; FreeBSD; built
as [below](#layer-2-callouts-and-sleeps-due-at-a-time)).
Callouts are kept in `sbintime_t` (or nanoseconds), each with a
precision, and the earliest due is programmed through layer 1.  The
tick interface stays, as a wrapper that converts ticks to time, so
the existing callers change only where finer timing helps them.  From
illumos's callouts: absolute times, wall-clock timers re-sorted when
the time of day is set (for `TIMER_ABSTIME` on `CLOCK_REALTIME`), and
two execution classes, callouts run at a low interrupt level and
callouts run in a thread.

**3. Slack and coalescing** (policy).  Every wait carries a deadline
and a slack with a mode (early, late, centre), as Zircon's do (the
deadline and a late-only slack are in layer 2 already); expiries
whose windows overlap share one interrupt.  Kernel timers get no slack
unless they ask for it.  Timers that user programs set get their slack
from the thread's class, an urgency class (normal, critical,
background) in the manner of XNU's `timer_call`.  A counter of
coalesced expiries is exported, as Zircon's `timer.coalesced` is, so
the effect can be measured.  illumos's grouping of callouts by a
resolution and tolerance is the same idea in its simplest form.

**Realtime.**
- **A deadline class** beside `SCHED_FIFO` and `SCHED_RR`: earliest
  deadline first with a constant-bandwidth server (Abeni and Buttazzo,
  "Integrating multimedia applications in hard real-time systems",
  RTSS 1998), each thread
  declaring runtime, deadline and period (the concepts of Linux's
  `SCHED_DEADLINE`, Zircon's deadline profiles and XNU's
  time-constraint policy).
- **Admission control**: a reservation is refused when the sum would
  exceed the CPUs' capacity, counted per set of CPUs a thread may run
  on, not only over the whole machine.  With arbitrary affinities,
  earliest deadline first loses its guarantee of bounded lateness, and
  Linux's admission test is wrong in several respects (Tang et al.,
  "On the defectiveness of SCHED_DEADLINE w.r.t. tardiness and
  affinities, and a partial fix", RTNS 2021); affinities are kept to
  shapes the test can account for.
- **Priority inheritance that carries deadlines**: a lock holder runs
  with the parameters of the most urgent waiter (as Zircon's does).
- **Duty-cycle limits for kernel work**: CPU-heavy kernel threads, such
  as ZFS's compression and checksum taskqs, get a target duty cycle in
  the manner of illumos's SDC class, so they cannot delay realtime
  threads.
- **Profiles by role** (audio, compositor, input) that programs ask
  for, rather than raw priorities.
- **Power**: the sum of the reservations sets the lowest CPU operating
  point allowed, so a reserved thread is not starved by a slow clock;
  with P1 and K1's frequency control.
- **Latency where it matters**: preemption points and interrupt
  handling in threads, ordered by priority, where measurements show the
  need.

## Layer 1: clock interrupt queues

Layer 1 runs on x86 and on the Arm generic timer
(`sys/kern/kern_clockintr.c`, `sys/sys/clockintr.h`, clockintr(9);
after OpenBSD's clockintr, ISC licence).  The tick is still there, as
one event among others.  On its own this layer changes no wakeup:
callouts on the wheel still count ticks.  Layer 2
([below](#layer-2-callouts-and-sleeps-due-at-a-time)) puts callouts
and sleeps on the queue's clock.

**The queue.**  Each CPU has a `struct clockqueue`: the events bound
to it (`struct clockintr`, each with a callback and an expiry in
nanoseconds of uptime), the pending ones in a list ordered by expiry,
a spin mutex at `IPL_SCHED`, and a one-shot timer supplied by
machine-dependent code, `struct intrclock` with `rearm(nsecs)` (one
interrupt, `nsecs` from now) and `trigger()` (an interrupt as soon as
possible).  **Only the queue's CPU programs its timer**: a timer is a
per-CPU register.  `cq_armed` records the deadline the timer was last
set for (0 for none).  An event stays on the queue of the CPU it was
bound to (`clockintr_bind`); any CPU may schedule or cancel it.

**Dispatch.**  The timer's interrupt calls `clockintr_dispatch()`,
which takes the lock and, while the head of the list is due, takes
it off, drops the lock, runs the callback, and takes the lock again.
"Due" is decided by comparing the head's expiry with the clock, read
once and then again before giving up: interrupts come late, early
(the hardware's rounding) or spuriously, so the interrupt itself says
nothing about what is due.  At the end it rearms for the earliest
event left -- read from the queue **after** the last callback, not
remembered from before it, since other CPUs scheduled events while
the lock was dropped.  A dispatch that ran nothing counts as early
(something was queued) or spurious (nothing was).  A `KASSERT` at the
end checks the invariant the model calls ArmedCovers: a queue with
events has its timer armed no later than the earliest.

**Running again.**  A callback that wants to run periodically calls
`clockrequest_advance(cr, period)`: it is put back at the first
multiple of the period after the expiry it ran for that is still in
the future, and the call returns how many periods passed.
hardclock(9) is such an event on every CPU, period `1e9 / hz`, its
phase staggered across CPUs so their ticks do not contend for the
same locks at once; its callback runs `hardclock()` once for every
period passed, so a late interrupt loses no ticks.  If, while a
callback runs, someone cancels or reschedules its event, that
overrides the callback's own request (`CQ_IGNORE_REQUEST`); without
the rule a cancel would not stick.

**Kicking another CPU.**  When a schedule from another CPU makes an
event the earliest on a queue, earlier than its timer is armed for,
the scheduling CPU sends an interprocessor interrupt (ipi(9)) whose
handler only fires the target's timer; the dispatch that follows
rearms for the new head.  The sender records the event's time as
armed, so a burst of schedules sends one kick.  No kick goes to a CPU
that is dispatching (`CQ_DISPATCHING`): it rearms for its earliest
event at the end anyway.  A cancelled head sends none either: the
timer fires early, finds nothing due and rearms.  OpenBSD only
reprograms the local timer; that suffices while a periodic tick
wakes every CPU, and loses events once the tick is gone -- a CPU
without a tick is woken by nothing but its own timer.

**Statistics.**  `sysctl kern.clockintr` names the timer in use
(`intrclock`: `lapic`, `lapic-tsc-deadline` or `none`) and sums over
the CPUs the time spent dispatching, early and spurious dispatches
with their total earliness, prompt ones with their total lateness,
events run, kicks sent, steps of waits longer than a timer can be
set for, hardclocks stopped by idle CPUs and the periods they skipped,
and a histogram of lateness in powers of two from 1 µs
(`kern.clockintr.stats`).  Each CPU writes its own counters;
a reader copies them under a per-queue generation count (0 while a
writer is at work, then incremented) and retries on a change, so it
gets a consistent copy without locking the queue.

**x86, and the order of boot.**  Every CPU starts with the local APIC
timer periodic, as before.  The one-shot timer needs the TSC (to
convert nanoseconds and, for TSC-deadline mode, as the deadline
itself), and the TSC is known good only after the other CPUs have
started: `tsc_tc_init()` checks its invariance and the drift between
CPUs at the end of `cpu_boot_secondary_processors()`, well after
`initclocks()` installed the periodic timers.  So the switch happens
then, from `lapic_clockintr_start()`, if the TSC may serve `delay()`:

1. the local APIC **timecounter** is detached, since it counts the
   periodic mode's periods;
2. **`delay()`** is pointed at the TSC.  The local APIC version reads
   the timer's count and runs with preemption off, so a call in
   progress on a CPU ends before the low-priority cross call of step 3
   can run on that CPU;
3. a **cross call** has each CPU, at `splhigh`, reprogram its timer
   one-shot, install it with `clockintr_cpu_init()` and trigger the
   first dispatch.

Where CPUID offers it, the timer runs in **TSC-deadline mode**: rearm
writes an absolute TSC value to the deadline MSR (`0x6E0`), so no
calibration error between timer and clock builds up, and an MSR write
costs less than the xAPIC's memory-mapped registers; trigger writes a
deadline already passed (1; 0 would disarm).  In xAPIC mode the LVT
register write that selects the mode is a memory-mapped store and the
deadline a `wrmsr`, which are not ordered with each other, so an
`mfence` separates them.  Rearms beyond `CLOCKINTR_MAXWAIT` (10 s)
are capped; the dispatch then finds nothing due, counts a step and
rearms for the rest ([below](#idle-cpus-without-a-tick)).  On resume
the same start runs again.  `lapic_oneshot = false` keeps every timer periodic.

Several Intel generations have an erratum by which the timer in
TSC-deadline mode can misbehave once `IA32_TSC_ADJUST` has been used,
until a microcode update fixes it.  This kernel never writes that MSR,
but firmware may (to line up the TSCs of several packages).  So before
the switch every CPU reads its `TSC_ADJUST` on Intel CPUs that have
it, and a non-zero value on any of them keeps the count-down timer.
The gate looks at the MSR, not at model and microcode lists: a fixed
CPU with a non-zero value loses deadline mode needlessly, which costs
little.  `lapic_tscdeadline` is 0 (count-down), 1 (deadline mode where
safe, the default) or 2 (deadline mode regardless).  The check runs
once, at the switch; firmware that writes `TSC_ADJUST` on resume is
not covered.

**Arm.**  The generic timer's counter keeps running for the
timecounter and `delay()`, which never used the timer, so unlike x86
each CPU can switch as it starts its clock, with no later handover.
Rearm writes the compare value (`CVAL`) as an absolute counter value;
trigger writes the current count, so the interrupt is asserted at
once.  The interrupt is level-triggered and stays asserted while the
count is past the compare value, so the handler masks it before
dispatching, rearm and trigger unmask it, and a queue with nothing on
it leaves the timer masked.  `kern.clockintr.intrclock` reads
`gtmr-virtual` or `gtmr-physical`; `gtmr_oneshot = false` keeps the
periodic tick, as does the Allwinner A64 counter workaround.  A port opts in by installing its timer with
`clockintr_cpu_init()` and calling `clockintr_dispatch()` from its
interrupt; the others keep calling hardclock(9) from a periodic
interrupt.

**The models.**  `tests/models/kern/ClockIntr.tla` describes the code
as it is -- per-CPU queues, threads on any CPU scheduling and
cancelling, a timer only its CPU programs, kicks, late and spurious
interrupts, callbacks asking to run again -- and checks Covered (a CPU
at rest with events has its timer set no later than the earliest, or
an interrupt or kick on its way), ArmedCovers, NoEarly (also a
`KASSERT` before each callback) and CancelSticks.  It fails without
the kick, without the time check, without `CQ_IGNORE_REQUEST`, and
with a rearm for the head as it was before the last callback ran
([Models of kernel protocols](Models-of-kernel-protocols#a-stale-snapshot-across-a-dropped-lock)).

**Measuring.**  `tests/kernel/t_wakelat` (with `h_wakelat`, plain
POSIX so it runs elsewhere for comparison) has threads sleep to a
series of absolute or relative times and records how late each
wakeup comes -- percentiles, periods slept through, and any early
wakeup, which POSIX forbids and the test fails on -- by clock,
scheduling class and load.  On a periodic tick a 1 ms sleep wakes
about two ticks late (the timeout rounds up to a tick, plus the wait
for the next tick boundary): some 19 ms at `hz` 100.  With layer 2 on
a KVM guest with TSC-deadline timers, a 1 ms sleep typically wakes
about 3 µs late at the median and under 30 µs at the 99th percentile,
relative or absolute, also for a `SCHED_FIFO` thread among threads
spinning on every CPU; under emulation (QEMU without acceleration,
generic timer) about 0.1 ms.

## Layer 2: callouts and sleeps due at a time

**Time callouts beside the wheel** (`sys/kern/kern_timeout.c`,
callout(9)).  `callout_schedule_ns(c, when, slack)` and
`callout_reset_ns()` take a deadline in nanoseconds of uptime
(`callout_nsecuptime()`, the clock clockintr keeps) and a slack: the
function runs no earlier than `when` and, as far as the timer goes, no
later than `when + slack`.  Such a callout goes on its CPU's
**red-black tree keyed by `when + slack`**, not on the wheel.  Each
CPU has **one clockintr event** for its tree, armed for the tree's
smallest key (`cc_armed` records what it was asked for).  A schedule
whose key is smaller than `cc_armed` moves the event -- from another
CPU too, where clockintr's kick wakes the owner.  Tick callouts stay
on the wheel, unchanged; both kinds share everything else (running,
stopping, halting, lock-bound callouts, moving between CPUs), so a
callout may be scheduled by ticks one time and by time the next.

**The soft interrupt.**  The event's callback does nothing but
schedule the callouts' soft interrupt.  That reads the clock and
takes off the head of the tree every callout whose `when` has passed
-- not its key: the slack only lets an earlier interrupt serve it --
onto the todo list, and runs the list as for the wheel.  Before
running each it compares the deadline with that time again and puts
a callout that is not due back on the tree, since an interrupt may
come early and a callout may have been rescheduled meanwhile.  At the
end, under the CPU's callout lock, it arms the event for the tree's
**new** head, read then, not remembered from the start: callouts
scheduled while it ran are covered.  Ordering by `when + slack` and
taking by `when` is what lets callouts whose windows overlap share an
interrupt.

**Without a one-shot timer.**  In a rump kernel, on a CPU before its
timer is handed over to clockintr, and on ports still periodic,
`callout_hardclock()` takes due callouts off the tree at each tick:
the interface is the same everywhere, the precision is the tick's.

**Model.**  `tests/models/kern/CalloutTime.tla`: threads on any CPU
schedule callouts with deadlines and slack, the event fires, the soft
interrupt takes, runs (with the lock given up between callouts, so
schedules and stops interleave) and rearms.  **NoEarly**: no callout
runs before its deadline.  **Covered**: whenever no soft interrupt is
pending or running on a CPU, its event is due by every deadline plus
slack on its tree (with ArmedTrue: `cc_armed` is the event's time).
Both are `KASSERT`s, NoEarly before each time callout runs and
Covered after each rearm.  The variants fail as they should: `noarm`
(a schedule never moves the event) and `stalemin` (the soft interrupt
arms for the minimum it saw when it began) break Covered, `norecheck`
(no second look at the time before running) breaks NoEarly.  The
callout execution models (CalloutLock, CalloutMove) hold unchanged
against the same code; the timer and the kick are ClockIntr's.

**Sleeps until a deadline.**  `sleepq_block_ns(when, slack, ...)`
puts a sleeping LWP's timeout callout on the time tree;
`kpause_ns()`, `cv_timedwait_ns()` and `cv_timedwait_sig_ns()` are
built on it (kpause(9), condvar(9)).  The argument is an **absolute
deadline**, which changes how wait loops are written: a loop that
waits, wakes for a reason that does not satisfy it, and waits again
keeps the one deadline it computed at the start, so the waits add up
to the timeout given.  A loop that converts the time left to ticks on
every round rounds up each time, and can wait longer than asked by up
to a tick per round.

**Converting user timeouts.**  `ts2deadline()` turns a user timeout
for `CLOCK_MONOTONIC` or `CLOCK_REALTIME`, absolute or relative, into
a deadline, validating it as `ts2timo()` does.  An absolute
`CLOCK_MONOTONIC` time **is** the deadline, since uptime is that
clock.  For `CLOCK_REALTIME`, which can be stepped, the deadline is
the time left from now; a sleeper that wakes looks at the clock again
and, if the wall-clock time has not come, sleeps for what is left.
The CPU-time clocks stay on ticks (`ts2timo()`).  Deadlines are cut at
2^33 seconds (about 272 years); whoever waits that long waits again.

**User waits and timers on deadlines.**  `nanosleep` and
`clock_nanosleep`; condition-variable waits, so `lwp_park` and the
pthread waits; futex waits; `poll`, `pollts` and `select`; `kevent`
waits; `sem_timedwait` and `sem_clockwait`; `sigtimedwait`;
`mq_timedsend` and `mq_timedreceive`.  Interval timers (`setitimer`,
`timer_settime`, `timerfd`) and `EVFILT_TIMER` schedule their callouts
at the timer's value rather than at the next tick.  A few kernel waits
that start from user space remain on ticks.

**A floor for periodic timers.**  A timer that rides the tick cannot
expire more often than `hz` times a second, which bounds what a
program's periodic timer costs the kernel.  A timer due at a time has no such
bound: a 1 ns interval would run its callout as fast as the CPU can.
So timer values and intervals are rounded up to `kern.timer_min_ns`
(sysctl(7); 10 µs by default, 1 ns to 1 s).  The refinement is
consumer-paced rearming -- a timer whose expiries nobody has taken is
not rearmed until they are, as Linux does for a POSIX timer whose
signal is still queued ([Backlog](Backlog#netbsd-core-changes), core
change 84).

**`EVFILT_TIMER`'s period.**  A periodic `EVFILT_TIMER` computes each
expiry from the first one plus whole periods, not from when the last
one actually ran, so it does not drift by each expiry's lateness; an
expiry that comes after the next one was already due counts both in
the event's data.  With `NOTE_ABSTIME` it fires once (kqueue(2)).

**Slack.**  `cv_timedwaitbt()`'s `epsilon` is the wait's slack: the
wakeup may come anywhere in `[t, t + epsilon]`, at the latest when
nothing else on the CPU is due earlier -- a wait whose window overlaps
another timer's is served by that timer's interrupt.  Kernel waits
get no slack unless they pass one; the MMC and NAND drivers that pass
a second use it for error timeouts.  This is the mechanism layer 3
puts a policy on ([Design](#design), point 3): slack chosen by the
thread's class instead of by each caller, and a counter of expiries
that shared an interrupt.

**What layer 2 leaves.**  The tick interface is not a wrapper over
time callouts: the wheel stays beside the trees, and kernel callers
that schedule in ticks move to `callout_schedule_ns` where finer
timing helps them (an adaptive protocol timer first).  The hardclock
still carries statclock and the scheduler's clock, on every CPU that
is not idle ([below](#idle-cpus-without-a-tick)); ddb's `show callout` lists the wheel, not yet the
time trees.  The state is kept in [Backlog](Backlog#netbsd-core-changes)
core change 24.

## Idle CPUs without a tick

Once every CPU's clock interrupts come through clockintr, an idle CPU
stops its hardclock until something needs it, and the timer
interrupts only for that, for time callouts, or for nothing.  Two
things then have to work without a periodic tick: the tick count that
`getticks()` returns, which about 100 places read, and the coarse
clocks, which a tick refreshes.  Both are kept by the time instead
(clockintr(9), "Idle CPUs without a tick").

**The tick count by time** (`sys/kern/kern_clock.c`).  With a
periodic tick the primary CPU's hardclock adds one to the count each
period, and the count is right as long as that CPU ticks.  Once any
CPU may stop, no CPU in particular can keep it.  So when the first CPU
starts its clockintr hardclock (`hardclock_bytime()`), the count
becomes the uptime in periods plus an offset fixed then, and from
there on the hardclock of every CPU **raises** the count to that of
the expiration it runs for -- the last one, when a late dispatch runs
several -- with a compare-and-swap that only ever goes up.  Any CPU
that ticks keeps the count; the others may stop.  Raising to a value
rather than adding matters because several CPUs run a hardclock for
the same period, and a CPU that wakes credits the periods it skipped:
adding would count each of these and run the count ahead of the time.
A CPU still on a periodic tick beside clockintr CPUs raises the count
to the current time.

**Winding the timecounter.**  The coarse clocks
(`getnanouptime()`, `getmicrouptime()`, `getbinuptime()` and their
wall-clock counterparts) return the time as of the last windup of the
timecounter (timecounter(9)), and a windup is due every `tc_tick`
ticks.  `tc_ticktock_n(n)` gathers the ticks by which whichever CPU
raised the count advanced it, and winds once `tc_tick` have gathered.
It takes the timecounter lock with `mutex_tryenter()`: whoever holds
the lock is winding already, and the count stays up for the next
tick.  That also lets the path be reached from under the lock, as
when a message printed while winding is stamped with the time while
no CPU ticks.

**When no CPU ticks.**  With every CPU stopped nobody raises the count.
Then `getticks()` and the coarse clocks themselves find that a period
has passed, raise the count to the time and wind the timecounter
(`tick_catchup()`).  The coarse clocks still come only from windups,
as with a tick, so they stay as cheap as before when CPUs tick, and
monotone across the change from one keeper to the other.  The
seconds counters `time_uptime`, `time_second` and `time_uptime32` are
coarse clocks too, plain loads of what the last windup left; read
through `getuptime()`, `getrealtime()` and `getuptime32()` they first
catch up the same way while every CPU is stopped
(`tick_coarse_catchup()` in `sys/sys/timevar.h`), so an interrupt
that wakes a fully idle machine does not see them as old as the last
windup.  The check is one load of the count of stopped CPUs, a
variable written only as CPUs stop and start.

**How long the timecounter may go unwound.**  A timecounter is read
as the counter's advance since the last windup, masked to the width
it is read with, and turned into time by multiplying with `th_scale`,
which is 2^64 divided by the counter's frequency: the product is
the elapsed time in units of 2^-64 s, added to the fraction of a
`bintime` (timecounter(9)).  When nobody winds it, two limits follow.
The counter **wraps** at its read width, and an advance of more than
one wrap is indistinguishable from a smaller one.  And the **product**
`th_scale * delta` fits in 64 bits only while the delta is under about
a second of counts.  With every counter read at 32 bits, a 4 GHz TSC
wraps in 1.07 s, and the last ticking CPU would have to wake every
quarter of that, about 270 ms, for nothing but the windup.

So a driver may read its counter at full width: `struct timecounter`
has `tc_get_timecount64` and `tc_counter_mask64` (appended at the end,
so modules that define a timecounter are rebuilt), and when they are
set the time is kept through them; `tc_get_timecount` stays for code
that wants the low 32 bits.  The x86 TSC provides all 64 bits, the
Arm generic timer 56, the least the architecture allows (years before
a wrap even at 1 GHz).  `sys/kern/kern_tc.c` turns any delta into time
exactly: each set of timehands keeps `th_large_delta`, `UINT64_MAX /
th_scale`, and `bintime_add_tc_delta()` uses the one 64-bit product
up to it and the full 128-bit product beyond (`tc_mul128()`:
`__int128` where the compiler has it, four 32-by-32-bit partial
products elsewhere), adding the high half to the seconds.  The common
case, a windup within a tick, costs one 64-bit multiplication.

`clockintr_windup_bound()`, the longest the last ticking CPU may
sleep, is then a quarter of the wrap at the width the counter is read
with -- years for a 64-bit counter -- capped at an hour.  With one
exception: while adjtime(2) slews the clock, while the NTP
phase-locked loop works off a phase offset, or while a leap second is
pending, the bound is one second (`ntp_wants_each_second()` in
`sys/kern/kern_ntptime.c`).  A windup applies the slew's rate to the
whole interval since the last one, so a windup after a long gap would
carry the slew past its end; and a leap second is inserted only by a
windup that falls inside its second.  A constant frequency correction
holds across any gap.  The condition is read without the lock: a
change is seen by the next CPU to stop.

Other kernels meet the same limits in other ways.  FreeBSD keeps the
32-bit read, shifts the TSC down to at most about 2 GHz (`tsc_shift`)
and winds at least three times per wrap (`tc_min_ticktock_freq`); its
`th_large_delta` is the idea taken here for the product.  Linux reads
clock sources at up to 64 bits and bounds an idle sleep by each
source's `max_idle_ns`.  The bound is checked by TickIdle's
WindupBound, the arithmetic by `tests/models/kern/TcScale.run.c`
([Models](Models-of-kernel-protocols)).  With it, clock events on an
idle 16-CPU guest fall from 20 to 7 a second; while adjtime slews,
back to one wake a second.

**The interrupt timecounter is retired.**  The `clockinterrupt`
timecounter, the fallback where no hardware counter is better, counts
hardclock ticks.  With the count kept by the time and the time read
from a counter of the count, each would wait for the other and
neither would move.  So the switch to counting by time retires it
(`tc_retire()` in `sys/kern/kern_tc.c`): its quality goes to -1, it
is not picked, and `kern.timecounter.hardware` refuses it.  Where it
is the timecounter in use, the switch does not happen: the count goes
up by one a tick as before, and no CPU stops its tick.  Linux has the
same rule: only a clock source marked `CLOCK_SOURCE_VALID_FOR_HRES`
(not the tick-counting `jiffies` one) can carry its tickless and
high-resolution modes.

**Stopping** (`sys/kern/kern_idle.c`, `sys/kern/kern_clockintr.c`,
`sys/kern/kern_timeout.c`).  The idle loop calls
`clockintr_idle_enter()` before `cpu_idle()` and
`clockintr_idle_exit()` after it.  The callout wheel keeps a bit per
bucket that says the bucket may hold callouts (`cc_busy`): set when a
callout goes in, cleared when the bucket is moved to the todo list or
a search finds it empty.  `callout_wheel_next()` looks, level by
level, for the first busy bucket that the CPU's ticks would move:
level 0 moves a bucket every tick, level *L* one at each multiple of
256^*L* ticks, where it cascades into the levels below.  The hardclock
event is parked at the time of that tick, or not set at all if the
wheel is empty; the stop is skipped if work is due within the next
period anyway.  The wheel's lock is held across the choice and the
stop, so no callout comes in unseen.  Time callouts have their own
event ([layer 2](#layer-2-callouts-and-sleeps-due-at-a-time)) and
need nothing here.

**While stopped.**  The wheel's own tick count (`cc_ticks`) stands
still, and whoever needs it current brings it up to the time first
(`callout_wheel_catchup()`): a callout scheduled onto the CPU from
anywhere, the CPU's callout soft interrupt after some other interrupt
woke it, and the CPU's own wake.  Catching up moves the buckets the
skipped ticks would have moved, at most the 256 distinct buckets of
each level however long the CPU slept, so its cost is bounded.  A
tick callout scheduled onto a stopped CPU and due before its parked
hardclock pulls the event in (`clockintr_hardclock_pull()`); from
another CPU that is layer 1's kick, an interprocessor interrupt, as
Linux's `wake_up_nohz_cpu()` is for its tickless CPUs.

**Waking.**  Whatever wakes the CPU -- an interrupt, a thread to run,
or its parked event -- it catches the wheel up, and the hardclock
starts again at the next period on its old grid, so its phase does
not drift.  The skipped periods are counted as idle time, where
statclock would have counted them; the frequency layer
([Power management](Power-management#cpu-clock-rates-the-frequency-layer))
gets one `cpufreq_tick()`; heartbeat(9) is suspended while the CPU is
stopped and resumed after, so a stopped CPU is not taken for a stuck
one; and if no CPU was ticking, the timecounter is wound at once.

**Idle time as tools see it.**  `kern.cp_time` and `/proc/stat` add,
for a stopped CPU, the periods it is skipping at that moment
(`clockintr_cp_idle()`, read under the queue's generation count like
the statistics), so top(1) and the like see the CPU idle rather than
frozen: over a 30-second window at rest a 16-CPU guest counts 48000
of 48000 ticks idle.

**Limits of the one-shot timers.**  `CLOCKINTR_MAXWAIT` is an hour,
as long as the last ticking CPU may sleep, and bounds only the
arithmetic: `clockintr_ns2cycles()` converts nanoseconds to timer
cycles exactly up to an hour for clocks up to 18 GHz.  A CPU with
nothing due sleeps until something is.  The TSC deadline and the
generic timer's 64-bit compare value reach any such wait; the local
APIC's count-down timer stops at 2^32 counts, and for a longer wait
the dispatch finds nothing due and rearms for the rest, a step
counted in `kern.clockintr.steps`, not as an early interrupt -- as
long as it fires at or after the time it was set for: a stepped wait
that fires a hair before it is counted as early (with a 10 s cap an
idle 16-CPU guest counts about 80 early interrupts a minute and no
steps; with the hour, 2 early and no steps).

**When a CPU keeps its tick.**  Profiling (`psdiv != 1` or
profiled processes), DTrace `profile` probes on the CPU (cyclics,
which are still polled from the tick), a timecounter that is the tick
itself, callouts waiting on the CPU's todo list or running, or a CPU
anywhere without a one-shot timer under clockintr (the count is then
not kept by time).  `sysctl kern.clockintr.tickless=0` keeps every
tick; `kern.clockintr.stops` counts stops, `.skipped` the periods
skipped.  At rest a 16-CPU guest takes about 55 clock events a
second in all instead of about 1600; with the timers below made
event-driven and the timecounter read at 64 bits, between 5 and 7,
depending on which user timers run
([what still wakes](#what-still-wakes-an-idle-machine)).

**Model.**  `tests/models/kern/TickIdle.tla`: CPUs tick, stop and
wake; reads of the count and schedules of tick callouts come from any
CPU at any time.  **Monotone** (no read of the count returns less than
an earlier one) and **NotAhead** (none returns more than the count
from the time), for the count; **NoEarly** (a tick callout is due no
earlier than *n* - 1 ticks after the count from the time when it was
scheduled, the one tick of lag a periodic tick has too) and
**Covered** (a stopped CPU's event is set no later than its earliest
tick callout), for the wheel; **WindupBound** (while no CPU ticks,
some CPU's event is due within the bound of the last windup).  Each
variant breaks one: `stalebase` schedules onto a stopped CPU without
catching its wheel up (NoEarly), `nopull` does not pull the event in
(Covered), `nobound` lets the last CPU stop without the bound
(WindupBound), `countinc` adds to the count instead of raising it
(NotAhead).  The model takes the time from a counter that does not
count these ticks; that assumption is what `tc_retire()` makes true
in the kernel.

**Not yet run.**  Suspend and resume through ACPI with CPUs stopped;
the tickless path on i386, 32-bit Arm and the Raspberry Pi, where the
kernels build but have not been booted with it; the 32-bit split
product outside its harness; the generic timer's 64-bit read on real
hardware ([Backlog](Backlog#testing)).

## Timers only while there is something to time

Once idle CPUs take no tick, every periodic timer left in the kernel
is a wake of some CPU, whether or not it finds work: a housekeeping
callout that runs once a second costs an idle machine one wake a
second, takes a CPU out of its idle state and, with it, often keeps
the whole package out of its deepest one.  A tick hid that cost,
since the CPU was awake for the tick anyway.  So periodic
housekeeping becomes event-driven: a timer runs while there is
something to time and is set for the first thing due, not for a
period.

**The pattern** has three parts.

1. **The handler says whether it has more to do**, or computes when
   the next item is due, instead of rescheduling itself
   unconditionally.
2. **Whoever creates work arms the timer if it is not armed**: a
   "want" or "kick" call at each insert point.  A token flag says
   whether a run is on its way.  The creator stores its state, then
   looks at the token and takes it if it is idle (compare-and-swap),
   scheduling the run; the run gives the token back, then looks at
   the state again and takes the token once more if work remains.
   Each side stores and then loads what the other stored, the shape
   of Dekker's mutual exclusion, and on a CPU with a store buffer
   each load can pass its own side's store unless a full barrier
   (`membar_sync()`) separates them: both sides would miss each other,
   and the work would be left with no timer on its way.
   `tests/models/dev/VconsDrawBarrier.c` checks that pair with CBMC
   under a store buffer, and fails without the barriers.
3. **The timer is set for the first item due.**  Where items go in
   with the same timeout in the order they are made, the head of each
   queue is the first to expire; otherwise the handler's walk notes
   the earliest deadline it meets.  A kick that comes while a walk
   runs must not be undone by the walk setting the timer for its own,
   later deadline.

A counter that a periodic timer advanced (the protocol timers'
`pfslowtimo_now`) stands still while nothing is timed; whatever
measures intervals by it must arm relative to it, not assume it
follows the time.  Where such a counter is really a clock, it is read
from the time instead.

**Instances.**

- **The virtual console** (`sys/dev/wscons/wsdisplay_vcons.c`, with
  `VCONS_DRAW_INTR`) draws when its text changes, not every 33 ms: a
  writer counts its change in `scr_dirty` and takes the token
  (`VCONS_DRAW_IDLE` to `ARMED`) to schedule the drawing soft
  interrupt, which takes no lock and so is safe from printf at any
  level.  The soft interrupt draws at most once a frame, coming back
  by a callout when the last drawing was less than a frame ago or
  the screen is busy; it takes the whole count, gives the token back
  and looks at the count again.  A first change after a quiet spell
  is drawn at once.  Resize and font loads hold a drawing lock that
  the soft interrupt only tries; tear-down waits for the token to
  come back idle and marks it dead.  Modelled in
  `tests/models/dev/VconsDraw.tla`.
- **The protocol timers** (`sys/kern/uipc_domain.c`): `pr_fasttimo`
  and `pr_slowtimo` return whether the protocol still has something to
  time, and `pffasttimo_want()` and `pfslowtimo_want()` are called
  where something starts: IPv4 and IPv6 reassembly queues, IGMP report
  timers and IGMPv1 routers, fast-forwarding flows (`ip_flow`,
  `ip6_flow`), and a drain asked of ARP or TCP.  Neither timer runs at rest.
- **The TCP clock** is read from the time: `tcp_now()`
  (`sys/netinet/tcp_var.h`) is the coarse uptime in half-seconds
  (`PR_SLOWHZ`), the unit of RFC 1323 timestamps, idle times and
  round-trip samples, so every use keeps its meaning.  The offset
  added to each initial sequence number moves on by `TCP_ISSINCR` and
  some random bits per half-second; `tcp_iss_offset()` adds the steps
  that have passed when an ISS is taken, the same modulo 2^32 as
  adding them one by one.  No half-second timer remains.
- **The route timer** (`sys/net/route.c`) expires path MTU and
  redirect entries.  `rt_timer_arm_locked()` sets it for the earliest
  head of the timer queues, or leaves it unset, after each run, when
  an entry due earlier goes in, and when a queue's timeout changes.
- **The IPv6 address timer** (`sys/netinet6/nd6.c`) is set for the
  first preferred or valid lifetime to run out (`nd6_timer_due()`),
  or not at all when every lifetime is infinite, as for link-local
  and static addresses.  `nd6_timer_kick()`, called where lifetimes
  are set, counts a generation; a walk that sees the generation change
  while it ran runs again at once rather than set the timer for its
  own deadline.

On a 16-CPU guest at rest, clock events fall from 54 a second to 24
with the console change and to 17 with the network ones.

## What still wakes an idle machine

Between 5 and 7 clock events a second remain on an idle 16-CPU
guest, depending on which user timers run.  Most
come from one placement rule: NetBSD runs an unbound callout on the
CPU that scheduled it, so a callout that runs once a second and
reschedules itself stays on one CPU for good, and several CPUs each
wake once a second for their own.  Three directions follow from other
kernels and from the research on timer noise.

**Pull, not push.**  Linux's timer migration hierarchy (as its
documentation comments describe it) groups CPUs per node; an idle CPU
queues its next migratable timer in its group, an active CPU of the
group, the migrator, runs the ones that expire, and the last CPU to go
idle arms for the earliest in the whole system.  For NetBSD this means
that an idle CPU's unbound callouts run on an awake CPU, as that CPU's
callout state -- under its lock, as its `cc_active` -- so that
`callout_halt()` and `callout_destroy()` keep their meaning; bound
callouts stay where they are.  It is to be modelled before it is
written ([Models of kernel protocols](Models-of-kernel-protocols)).

**Windows, not points.**  A timer with a window can share another's
interrupt.  Zircon gives each deadline a slack and a mode and snaps
it onto a neighbouring timer at insert, counting the expiries that
coalesced (`timer.coalesced`); a job policy can impose a minimum
slack.  FreeBSD's callouts carry a precision, and the hardware event
is set for the minimum of time plus precision over the pending
callouts, so all whose time has come run in one wake; a default
relative precision comes from `tc_precexp` (`C_PREL`).  Layer 2 has
the slack already; layer 3 ([Design](#design), point 3) is the
policy.

**Aligned wakes.**  Package C-states need every core of the package
idle at once.  Several cores that wake at the same instant let the
package sleep in between, where the same number of wakes spread out
keeps it awake; counters of events do not show the difference, idle
residency of the package does.  The cost of ticks as noise was
measured early (Tsafrir, Etsion, Feitelson and Kirkpatrick, "System
noise, OS clock ticks, and fine-grained parallel applications", ICS
2005), and deferring work that is not urgent until a device is awake
anyway is the idea of the Cryogenic interface (Morales Ruiz,
"Cryogenic: enabling power-aware applications on Linux", 2014).

## aiBSD's own contributions

Four ideas beyond the prior art above, and two smaller ones.  Adaptive
timeouts and simulated time come first: the first is small and fixes a
whole class of bugs, the second makes every later timing change faster
to test and safer.  Deadline propagation lands with the deadline
class, timing health with the self-healing work (roadmap H1).

**1. Adaptive timeouts as a kernel service** (working name
`adapt_timeout(9)`).  Each protocol carries its own retransmission or
wait timer, mostly as a fixed constant: Bluetooth H5
([its layers](Bluetooth-over-a-serial-line#h5-bthfive)) waits a fixed
250 ms for an acknowledgement over a link whose round trip is about a
millisecond, and USB, NFS, SCSI, GPU fence waits and firmware loading
have constants of their own.  A constant right for one link or device
is wrong for the next ([the principle](Roadmap#principles)).  One
primitive replaces them: a driver reports that an exchange was sent at
T and answered at T', and the kernel keeps a smoothed round trip and
its variance (the Jacobson/Karels estimator), ignores exchanges that
were retransmitted (Karn's rule), backs off exponentially on loss, and
returns the timeout to use, clamped between a minimum and a maximum.
The minimum is one tick until layer 2 lands.  Each user's state is
visible as sysctl nodes and DTrace probes.  Prior art: TCP's
retransmission timeout, inside each TCP stack; no kernel offers it as
a general facility.  First user `bthfive`; then btattach's command
waits, USB control transfers, NFS, and DRM fence waits.  It is also the
candidate for the kernel's first C++ subsystem
([kernel languages](Plan-kernel-languages#the-experiment)).

**2. Deadline propagation, with stale data dropped.**  A deadline is
attached to a buffer and travels down the stack with it: A2DP, L2CAP,
HCI, the UART; likewise sockets and GPU job submission.  Each layer
orders its queue by deadline and drops a buffer that has already
missed its deadline instead of sending it late, so queueing delay
cannot turn a short glitch into a growing gap.  The deadline class
seeds it: a thread's deadline becomes its buffers'.  Prior art:
research systems, and deadline propagation between RPC services (gRPC
passes a deadline with each call); no mainstream kernel does it in its
I/O paths.  The per-request context that carries the deadline also
carries the trace context of the [observability plan](Plan-kernel-observability#design).

**3. Always-on timing health, with the culprit named.**  Every clock
event records its lateness (when it ran minus when it was programmed
for) in a cheap per-CPU histogram, always on.  When lateness crosses a
threshold that adapts to the histogram, the kernel captures what held
it up: the interrupt handler running, the holder of a spin lock, or a
section with interrupts off, with its stack and duration.  The result
is a structured report through ddb and netcons (roadmap H2) and input
for the self-healing agent: latency becomes a health signal with a
named cause.  Prior art: Linux's osnoise and timerlat tracers, which
are opt-in and feed no repair.  The reports are events on the kernel's
event stream ([observability plan](Plan-kernel-observability)).

**4. Deterministic simulated time for testing.**  Subsystems run in a
rump kernel on the build host ([Testing](Testing#a-rump-kernel-on-the-build-host))
under a virtual clock that advances only by events, with seeded fault
injection: bytes lost at a given rate, acknowledgements delayed or
dropped, clock drift, reordering.  A timing bug then reproduces in
seconds, and every timing fix becomes a deterministic regression test:
H5's sequencing and link establishment, netbt's detection of stalled
buffers, adaptive timeouts, TCP.  It also makes changes by an
automated developer safer, since every timing change comes with a
test that reproduces.  Prior art: deterministic simulation as
FoundationDB uses it for a database; not done for a BSD kernel.

**Smaller ones.**
- **A guaranteed CPU reservation for the self-healing agent**, in the
  deadline class, so that repair still runs when the system is
  overloaded (roadmap H1).
- **Wakeups aligned to the display's refresh** while a screen is on:
  timers with slack fire with the next frame, so the CPU wakes once
  per frame.  Partial prior art: Android's alarm alignment and macOS's
  timer coalescing.

## Order

Adaptive timeouts and simulated time (contributions 1 and 4) can go
alongside step 1: they need nothing from the layers.

1. **Measurement first**: a latency test after cyclictest (a thread
   sleeping with `nanosleep` or `clock_nanosleep` and recording how
   late it wakes, at each priority and under load), in the test suite,
   run before and after each layer on arm64 and amd64.  Done:
   `tests/kernel/t_wakelat`.
2. Layer 1 on the Arm generic timer and the x86 local APIC, the other
   ports periodic behind the same interface; the cyclic backend's
   one-shot `reprogram()`; the tick counter on demand.  Done: the
   queues, the x86 local APIC (one-shot and TSC-deadline) and the Arm
   generic timer ([above](#layer-1-clock-interrupt-queues)); the tick
   count kept by the time, and idle CPUs without a tick
   ([above](#idle-cpus-without-a-tick)), with timecounters read at
   64 bits so that the windup bounds no idle sleep; the console,
   protocol, TCP, route and IPv6 address timers only while they have
   something to time.  Left: RISC-V and Xen;
   statclock, the scheduler's tick and profiling as events of their
   own; event binding to CPU sets and moving events off a CPU going
   offline; the cyclic backend, so that DTrace `profile` probes do
   not keep a CPU's tick; the remaining wakes of an idle machine
   ([above](#what-still-wakes-an-idle-machine)): an idle CPU's unbound
   callouts run by an awake CPU, modelled first, then the remaining
   periodic callouts made event-driven
   ([the pattern](#timers-only-while-there-is-something-to-time)).
3. Layer 2, with the tick interface as a wrapper.  Done: time
   callouts beside the wheel, deadline sleeps, the user waits and
   timers, the periodic-timer floor
   ([above](#layer-2-callouts-and-sleeps-due-at-a-time)).  Left: the
   tick interface as a wrapper (the wheel stays for now), kernel
   callers that need finer timing moved to time, ddb listing the time
   trees, consumer-paced rearming of periodic timers (Backlog core
   change 84).
4. Layer 3 and the coalescing counter, with wakes aligned across the
   cores of a package and package idle residency as its measure
   ([above](#what-still-wakes-an-idle-machine)).
5. The deadline class, admission control and inheritance of deadlines;
   duty-cycle limits for kernel threads; then profiles by role.

## Users

Protocol timers that adapt to round trips measured in milliseconds
(Bluetooth H5 retransmission, network retransmission timeouts), which
are clamped to one tick while they schedule in ticks and need
`callout_schedule_ns` to go below; low-latency audio; input;
`nanosleep` and `timer_create` precision; DTrace's profile probes,
which the CTF and DTrace tooling and the GPU performance baselines
rely on; and power: tickless idle
([above](#idle-cpus-without-a-tick)) lets CPUs reach and stay in deep
idle states, which P1's suspend-to-idle needs.
