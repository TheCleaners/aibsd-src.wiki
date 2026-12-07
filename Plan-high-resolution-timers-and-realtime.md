# Plan: high-resolution timers and realtime scheduling (K9)

Scope of roadmap milestone **K9**: timers that fire when they are due
rather than on the next tick, CPUs that take no timer interrupt while
they idle, and threads whose wakeup latency is bounded.  Written before
implementation; steps are updated as they land.  See the
[Roadmap](Roadmap#phase-1--toolchain-and-graphics-in-parallel) for where
K9 sits, and [Plan: CPU power and scheduling](Plan-CPU-power-and-scheduling)
(K1), whose measurements show what the tick costs.

## What exists

**The tick.**  Each CPU takes a periodic clock interrupt at `hz`
(100 on most ports) and runs `hardclock()` (`sys/kern/kern_clock.c`):
it advances time, runs the scheduler's tick, accounts the running
thread, and lets the callout wheel (`sys/kern/kern_timeout.c`) fire
what is due.  A callout's time is a count of ticks, so no timer fires
sooner than one tick (10 ms at `hz` 100), every timeout is rounded up
to whole ticks, and the interrupt comes on every tick whether anything
is due or not, waking idle CPUs.  `statclock()` does the statistics
and profiling sampling, on the same or a second periodic clock.

**Who calls `hardclock()`.**  About 100 machine-dependent timer
drivers, one or more per port.  Each programs its hardware for a
fixed period.  The ones the main ports use can do one-shot: the Arm
generic timer (`sys/arch/arm/cortex/gtmr.c`), the x86 local APIC
(`sys/arch/x86/x86/lapic.c`, which has no TSC-deadline mode yet), the
RISC-V SBI timer, and Xen's event timer.

**The tick interface.**  About 1,100 `callout_reset` and
`callout_schedule` calls in the kernel, plus everything that waits a
number of ticks: `mstohz`, `kpause`, `cv_timedwait`, `mtsleep`.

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
| illumos | cyclics | not yet read; further prior art |

OpenBSD's timeouts stay tick-scanned (`timeout_add_nsec` rounds up to
ticks), so OpenBSD is the model for the clock interrupts only, and
FreeBSD for the callouts.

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

**2. High-resolution callouts** (machine-independent; FreeBSD).
Callouts are kept in `sbintime_t` (or nanoseconds), each with a
precision, and the earliest due is programmed through layer 1.  The
tick interface stays, as a wrapper that converts ticks to time, so
the existing callers change only where finer timing helps them.

**3. Slack and coalescing** (policy).  Every wait carries a deadline
and a slack with a mode (early, late, centre), as Zircon's do; expiries
whose windows overlap share one interrupt.  Kernel timers get no slack
unless they ask for it.  Timers that user programs set get their slack
from the thread's class, an urgency class (normal, critical,
background) in the manner of XNU's `timer_call`.  A counter of
coalesced expiries is exported, as Zircon's `timer.coalesced` is, so
the effect can be measured.

**Realtime.**
- **A deadline class** beside `SCHED_FIFO` and `SCHED_RR`: earliest
  deadline first with a constant-bandwidth server, each thread
  declaring runtime, deadline and period (the concepts of Linux's
  `SCHED_DEADLINE`, Zircon's deadline profiles and XNU's
  time-constraint policy).
- **Admission control**: a reservation is refused when the sum would
  exceed the CPUs' capacity.
- **Priority inheritance that carries deadlines**: a lock holder runs
  with the parameters of the most urgent waiter (as Zircon's does).
- **Profiles by role** (audio, compositor, input) that programs ask
  for, rather than raw priorities.
- **Power**: the sum of the reservations sets the lowest CPU operating
  point allowed, so a reserved thread is not starved by a slow clock;
  with P1 and K1's frequency control.
- **Latency where it matters**: preemption points and interrupt
  handling in threads, ordered by priority, where measurements show the
  need.

## Order

1. **Measurement first**: a latency test after cyclictest (a thread
   sleeping with `nanosleep` or `clock_nanosleep` and recording how
   late it wakes, at each priority and under load), in the test suite,
   run before and after each layer on arm64 and amd64.
2. Layer 1 on the Arm generic timer and the x86 local APIC, the other
   ports periodic behind the same interface.
3. Layer 2, with the tick interface as a wrapper.
4. Layer 3 and the coalescing counter.
5. The deadline class, admission control and inheritance of deadlines;
   then profiles by role.

## Users

Protocol timers that adapt to round trips measured in milliseconds
(Bluetooth H5 retransmission, network retransmission timeouts), which
are clamped to one tick until layer 2; low-latency audio; input;
`nanosleep` and `timer_create` precision; and power: tickless idle lets
CPUs reach and stay in deep idle states, which P1's suspend-to-idle
needs.
