*Project · [Plans](Plans) · changes [Time, timers and scheduling](Time-timers-and-scheduling), [Power management](Power-management), [LWPs, their locks and sleep queues](LWPs-their-locks-and-sleep-queues) · [contents](Home)*

# Plan: CPU power and scheduling (K1)

Scope of roadmap milestone **K1**: how fast each CPU runs, how deeply
it idles, and where threads run, as one design, because each of the
three depends on what the others know.  Written before
implementation; steps are updated as they land.  See the
[Roadmap](Roadmap) for where K1 sits, [Power management](Power-management)
for pmf(9), [Threads, processes and tasks](Threads-processes-and-tasks)
for LWPs, and [Time, timers and scheduling](Time-timers-and-scheduling)
for how the scheduler and the timers work as built.

## What exists

**Frequency.**  acpicpu(4) reads the processor's ACPI objects: idle
states (`_CST`), performance states (`_PSS`, `_PCT`), throttling, and
the firmware's limit notifications (`_PPC`, for instance a lower
maximum when AC power goes away).  It registers itself as the single
backend of cpufreq(9), which models frequency as a short table of
discrete states, and exposes `machdep.cpu.frequency.{available,target,current}`.
est(4) and powernow(4) offer the same sysctls without ACPI.  Base has
no governor: pkgsrc's `estd` polls load and writes `target`;
powerd(8) runs scripts on AC and battery events.

On current AMD processors (family 17h and later) `acpi_cpu_md.c` has
no case of its own, yet the firmware's `_PSS` states work: measured on
a Zen 4 desktop part and a Zen 3+ laptop part, each state runs at its
nominal clock, and at the top state the processor boosts on its own,
10–40% above the nominal value.  What is missing is CPPC, the
interface that replaces the two or three `_PSS` steps by a continuous
range: an energy/performance preference (EPP), minimum and maximum
bounds, boost control, and a per-core performance ranking.  The
`current` sysctl reports the state asked for, not the clock the core
runs at.

**Idle.**  When a CPU idles, acpicpu picks the deepest state whose
exit latency, times a fixed factor of 3, is below the length of the
CPU's previous sleep.  It does not know when the next timer is due,
though the kernel does; and with a periodic tick (`hz`, 100 by
default) no CPU sleeps longer than one tick, so the deepest states are
rarely worth entering.

**Scheduling.**  The scheduler is a policy module, 4BSD (the default,
`conf/std`) or M2 (an option), on top of the machine-independent run
queues in `kern_runq.c`:

- One run queue and lock per CPU, an array of priority levels.
- Placement (`sched_takecpu`, `sched_bestcpu`): new threads rotate
  across packages; a woken thread prefers an idle first SMT thread of
  its core, then stays on its CPU while its cache is warm (10 ms),
  else goes to the CPU with the lowest-priority work.
- Idle CPUs steal work (`sched_idle`), first from SMT siblings, then
  across packages, rate-limited to every 10 ms.
- Core quality is one bit, first class or not (`cpu_topology_setspeed`,
  `cpu_is_better`), set on ARM big.LITTLE and a few other ports, never
  on x86.
- Topology levels are core and package (`CPUREL_CORE`,
  `CPUREL_PACKAGE`); there is no shared-cache level, so the core
  complexes (CCDs, CCXs) of one package look like one.  The NUMA id is
  recorded but not used for placement.
- Nothing balances busy CPUs against each other: imbalance is
  corrected only at wakeup and when a CPU goes idle.
- With SMT the policy is not work-conserving once runnable threads
  outnumber cores: a preempted thread moves only off a second thread
  and only to an idle first thread, and an idle second thread steals
  only from its own core, so queued threads wait while second threads
  of other cores idle; letting second threads steal across cores at
  once makes threads share a core while first threads sleep without
  a tick, which costs short-lived processes
  ([how it works](Time-timers-and-scheduling#placement-and-migration)).
- CPU use is sampled at the tick (`statclock()` inside the hardclock
  on x86 and Arm, without jitter), and 4BSD's estimate is fed by those
  samples: a thread that runs between ticks is not charged
  ([how it works](Time-timers-and-scheduling#time-sharing-priorities)).

The policies only compute priorities.  4BSD decays an estimate of CPU
use, and once a second walks every process under `proc_lock`
(`sched_pstats`); M2 hands out time slices by priority and boosts
threads that slept.  Neither gives proportional shares, latency
targets or group fairness.

**Tests and probes.**  `tests/lib/librt/t_sched.c` covers the POSIX
calls only (parameters, priorities, the round-robin interval).
Nothing tests affinity, processor sets, placement, stealing or either
policy.  DTrace has no `sched` provider; only LWP create, start and
exit have probes.  Rump cannot help here: it has its own scheduler
(`rumpkern/scheduler.c`) and never runs `kern_runq.c`.

## What the other BSDs have

| | AMD CPPC | Intel HWP | Shared-cache scheduling | Per-core ranking |
|---|---|---|---|---|
| FreeBSD | `hwpstate_amd(4)`, on by default, per-CPU EPP; `_PSS` fallback | `hwpstate_intel(4)` with EPP | ULE groups CPUs by shared L2/L3 | no |
| OpenBSD | no | no | no | no |
| DragonFly | no | no | topology-aware | no |

OpenBSD has an in-kernel governor (`hw.perfpolicy`).  FreeBSD (2026)
also made the scheduler selectable at boot: the interface is defined
once with X-macros, several schedulers are compiled in, and
`kern.sched.name` picks one, dispatched through ifuncs
(`sched_shim.c`); the same file defines a `sched` SDT provider
(`on-cpu`, `off-cpu`, `enqueue`, `dequeue`, `change-pri`,
`surrender`).  All of this is BSD-2.  No BSD implements EEVDF.

## Design

**One description per CPU**, kept current by acpicpu and read by the
scheduler: performance rank, maximum and current performance, the
real clock, the idle state and its exit latency, and the shared-cache
domain.  It replaces the first-class bit; ARM's fast/slow maps to two
ranks.

**Frequency: CPPC, ported from FreeBSD** (`hwpstate_amd`, later
`hwpstate_intel`), inside acpicpu next to the `_PSS`, `_CST` and
throttling code.  The hardware picks the clock within the bounds and
the preference; no kernel governor polls load.  Processors without
CPPC or HWP keep the `_PSS` path unchanged.  Firmware limit
notifications clamp the CPPC maximum.  Every CPU programs its own
registers, at boot and on resume (as for the PAT).

Interfaces stay compatible: `available` lists representative levels
(lowest, nominal, highest), writing `target` caps the maximum, which
is what `estd` and scripts mean by it, and `current` keeps its
meaning.  New sysctls under the same node: `min`, `max`, `epp`,
`boost`, and `effective`, the real clock from the APERF/MPERF
counters.  powerd(8) gets an example script that switches the
preference on AC and battery events.

**Placement**, in `kern_runq.c`, for every policy:

- A shared-cache level, from CPUID cache data: threads migrate within
  a cache domain first, and work spreads across domains.
- The per-core ranking chooses among idle cores; latency-sensitive
  wakeups prefer CPUs in shallow idle states.
- NUMA distance in the search for a CPU.
- Balancing between busy CPUs, on load scaled by each CPU's real
  clock (a CPU half busy at 3 GHz is not as loaded as one half busy at
  5 GHz).
- On processors whose core complexes differ (one with more cache, one
  with higher clocks), the choice between them is a measured
  trade-off, not a fixed rule.

**Idle**: the idle-state choice uses the time to the next timer event
as well as recent history, and the factor comes from measurement.

**Policies**: chosen at boot rather than at compile time, after
FreeBSD's design, so that one kernel compares them.  Whether a third,
fairness-based policy (EEVDF) is needed is decided by measurement (see
the [Roadmap's open questions](Roadmap#open-questions)).  EEVDF would
be implemented from the published algorithm (Stoica, Abdel-Wahab et
al., 1995–96); it needs a pluggable time-sharing queue in
`kern_runq.c` (real-time classes and kernel priorities stay on the
priority arrays), weight-aware balancing, a nice-to-weight table of
its own, and two heaps (ineligible by eligible time, eligible by
deadline), since NetBSD's red-black tree has no augmentation.

## The apparatus

Correctness and measurement are built before the features, and each
feature passes through them.

1. **Observability.**  A `sched` SDT provider with FreeBSD's and
   illumos's probe names, plus `migrate` and `steal`; per-CPU counters
   (migrations, steals, moves across cache domains, idle residency per
   C-state, wakeups per second); package energy from the RAPL counters
   as an envsys sensor.
2. **Decision simulator.**  The real `kern_runq.c` and each policy,
   compiled in user space against stubs: fake topologies (one die with
   SMT; two core complexes of unequal cache; two sockets with NUMA;
   big.LITTLE; hybrid), a virtual clock, scripted and randomized
   events (fork, wake, sleep, tick, idle, CPU offline, affinity and
   processor-set changes).  After each step it checks invariants (no
   thread lost or queued twice; never on an offline CPU or outside its
   affinity or set; counts match queues; bound threads stay) and
   placement properties (idle core before SMT sibling, same cache
   domain before a cross-domain move, higher rank first).  A policy
   with a fairness claim is checked against it: shares match weights,
   lag stays within its bound.
3. **Kernel tests** (ATF, in the CI VM, under both policies):
   affinity and processor sets, real-time priority order, nice shares,
   wakeup placement under QEMU topologies (`-smp` sockets, dies,
   clusters, threads; `smp-cache` for the L3 per die), and stress
   with CPUs going offline and online on DIAGNOSTIC, LOCKDEBUG and
   KASAN kernels.
4. **Benchmarks**, results as JSON:
   - latency: wakeup latency percentiles, idle and under a parallel
     build; missed frames of a 60 and 144 Hz periodic task while a
     build runs;
   - throughput: `build.sh`, a messaging benchmark, compression;
     on diskless machines from a tmpfs chroot while NFS runs under
     the big kernel lock
     ([Backlog](Backlog#netbsd-core-changes), core change 88);
   - cache: working sets just under and over one cache domain's L3;
   - fairness: shares between nice levels and competing jobs;
   - energy: joules per build, idle package power.

   Small BSD-licensed programs in the tree for the core cases;
   external benchmarks built from pkgsrc, not imported.
5. **Harness.**  A/B kernels on the same machine (boot menu entries
   on netbooted machines, repeated runs in the VM), alternated, run
   until the confidence interval is narrow enough, with frequency
   settings and boost recorded with each result; results kept per
   commit; the same suite under Linux (and FreeBSD where practical) on
   the same machine as reference.

**The gate.**  Each scheduling or power feature arrives behind a
runtime switch and becomes the default only when the simulator and
the kernel tests pass, nothing regresses beyond noise, and its target
number improves.  The numbers are the proof in its commit message.

## Order

1. Observability.
2. The simulator, on today's code: does today's behaviour match the
   description above?
3. The benchmark suite and harness; a baseline of 4BSD and M2 on the
   desktop and laptop machines and in the VM.
4. CPPC from FreeBSD, with the real-clock counters.
5. The per-CPU description; shared-cache level and ranking in
   `kern_runq.c`.
6. Idle-state choice by the next timer.
7. Policies selectable at boot; the policy baseline against Linux.
   EEVDF meanwhile in the simulator only.
8. Balancing between busy CPUs on clock-scaled load.

Open items, to be taken up with steps 2 and 7
([Backlog](Backlog#netbsd-core-changes), core changes 86 and 87):

- **A work-conserving steal rule for second SMT threads**, designed
  with a model first: an idle second thread takes work from busy CPUs
  beyond its core, while first threads stay preferred for placement,
  and no LWP shares a core while a first thread idles for longer than
  a bound, tickless idle included.  Gate: a parallel build on real SMT
  hardware at one job per core, one and a half and two, measured
  before and after; it lands only if no point gets slower.
- **CPU use from the exact run time**: the time-sharing estimate and
  `%CPU` decayed from `l_rtime`, which each switch keeps exactly;
  statclock kept for profiling only, and sampled with a randomized
  period (as layer 1 of the
  [timer plan](Plan-high-resolution-timers-and-realtime#design)
  intends), so that sampling cannot be dodged by running between
  ticks.

Tickless operation is a milestone of its own, roadmap K9
(high-resolution timers and realtime scheduling), in phase 1 after
this one; the idle residency and wakeup counts of step 1 show what the
tick costs.  Idle CPUs stop their tick under K9
([idle CPUs without a tick](Plan-high-resolution-timers-and-realtime#idle-cpus-without-a-tick)),
with the skipped periods counted as idle in `kern.cp_time`.
