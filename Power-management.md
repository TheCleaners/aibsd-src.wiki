*Part B7, chapter 8 (The kernel: devices) · previous: [Terminals and pseudo-terminals](Terminals-and-pseudo-terminals) · [contents](Home) · next: [System calls and other numbered ABIs](Numbered-ABI-spaces)*

# Power management

Suspending to RAM, hibernating and powering parts of a device down
while idle all need every driver's cooperation: save state, stop the
hardware, and bring it back.  Parts marked **(stub)** are abridged.

## NetBSD: pmf(9)

A driver registers suspend and resume handlers at attach and
deregisters them at detach:

```c
if (!pmf_device_register(self, mydrv_suspend, mydrv_resume))
	aprint_error_dev(self, "couldn't establish power handler\n");
...
pmf_device_deregister(self);
```

Handlers return `bool` and receive a `pmf_qual_t` describing the kind
of suspend.  The framework also calls **bus** and **class** layers:
PCI saves and restores configuration space and power state around the
driver's handlers; network and input classes have their own helpers
(`pmf_class_network_register()`, `pmf_class_input_register()`).
`pmf_device_register1()` adds a shutdown handler.

System suspend (`pmf_system_suspend()`, `kern_pmf.c`):

1. refuses outright if **any** attached device has no pmf handlers
   (`pmf_check_system_drivers()` prints "Devices without power
   management support: ..."), so every driver must register, even
   with handlers that do nothing;
2. syncs file systems;
3. suspends devices **leaves first** (children before parents,
   `DEVITER_F_LEAVES_FIRST`).  A handler that returns false is only
   logged ("(failed)"): the suspend is not aborted (an `XXX` in the
   code).

## Linux: dev_pm_ops (stub)

- `struct dev_pm_ops` on the driver: `suspend`/`resume` for sleep;
  `freeze`/`thaw`/`poweroff`/`restore` for hibernation; `_late` and
  `_noirq` phases for ordering; `prepare`/`complete`.
- **Runtime PM**: devices power down while idle on their own;
  `pm_runtime_get_sync()`/`pm_runtime_put_autosuspend()` around use,
  `runtime_suspend`/`runtime_resume` callbacks.  GPUs use it heavily
  (discrete GPUs in laptops sleep when not rendering).

## aiBSD

- Each attachment registers pmf handlers that call the Linux driver's
  own suspend and resume code — not its `dev_pm_ops`, but the
  driver-internal functions behind them (`amdgpu_do_suspend()` calls
  `drm_suspend_ioctl()` and `amdgpu_device_suspend()`).
- **Runtime PM** (`linux_pm_runtime.c`) works for platform devices,
  the ones `linux_pm_runtime_init()` gives state: each
  `pm_runtime_get` counts a user, the first resumes the device (its
  device-tree power domain on, then the driver's `runtime_resume`),
  and after the last `pm_runtime_put` it is suspended
  (`runtime_suspend`, then the domain off), at once for the `_sync`
  variants, else from a work item after the autosuspend delay.
  Transitions run under the device's lock, so a driver's callbacks
  never overlap.  The status passes through `RPM_RESUMING` and
  `RPM_SUSPENDING` around the callbacks, as on Linux, and returns to
  the old state if a callback fails; `pm_runtime_suspended()` and
  `pm_runtime_active()` answer from that status, so a device being
  resumed is not suspended (vc4's HDMI and V3D resume code checks
  exactly that), one being suspended is not active, and one with
  runtime PM disabled counts as active.  Other devices (PCI GPUs) are
  always active: users are not counted, resuming succeeds and
  suspending is refused.
- Hibernation is not supported by NetBSD.

## CPU clock rates: the frequency layer

A driver that can change a CPU clock offers a knob, but on its own
nothing chooses the rate, and a machine runs at whatever the firmware
left (on Raspberry Pi 4-class boards, the lowest rate).
`sys/kern/kern_cpufreq.c` (`sys/sys/cpufreq.h`) is the common layer that
decides.

**A clock domain** is the CPUs that share a clock, registered with
`cpufreq_domain_register`, and comes in two kinds:

- **kernel-governed**: the driver gives the rates in ascending order
  and a set function (`ca_set`), which may sleep; the layer measures the
  load and picks the rate (below);
- **hardware that follows the load itself**: the driver gives
  `ca_range(cookie, lo_khz, hi_khz, preference)` and optionally
  `ca_get`, and `ca_rates` holds only the lowest and highest rate.  No
  load is measured (the tick returns early); the domain's thread hands
  the range down whenever the policy, a request or the preference
  changes, and a refused range is retried after waits that double.
  `cpufreq_range` makes the range: the top is the lower of the highest
  rate and the ceiling, but not below the lowest; the bottom is the
  higher of the lowest rate and the floor, but not above the top (the
  ceiling wins); the fixed, `max` and `min` policies narrow it to one
  rate, and `auto` leaves the range.  `kern.cpufreq.<name>.preference`
  runs from 0 (speed) to 255 (saving), 128 by default.  A domain of every CPU also takes in CPUs
attached later.  The first driver on it is the Raspberry Pi's firmware
mailbox (`rpi_vcmbox.c`), whose `machdep.cpu.frequency.target` now
goes through the layer.

**Three inputs** decide the rate:

- **load**: each CPU's share of time busy, from the time its idle LWP
  ran, which the scheduler reports at each switch away from idle
  (`updatertime` in `kern_synch.c`, which does not accumulate
  `l_rtime` for idle LWPs, so the layer keeps its own idle time);
  `hardclock` (`kern_clock.c`)
  samples it at every tick, a tick that lands in an interrupt or a soft
  interrupt counting as busy.  A decaying average with a half-life
  smooths it, and a CPU never idle for a few ticks counts as fully
  busy;
- **policy**: follow the load (`auto`), the highest rate (`max`), the
  lowest (`min`), or a rate the administrator fixed;
- **requests** from other parts of the kernel (`cpufreq_req_add`): not
  below a rate (something that needs the CPU at a deadline), not above
  a rate (heat).  Where the two cross, the ceiling wins.
  `cpufreq_req_add_cpu(ci, ...)` addresses the domain of a CPU; if the
  CPU has none yet the request waits on a list and is adopted when the
  domain registers, so attach order does not matter -- and updating or
  removing a request takes a sleep lock, so not from interrupt context.
  `CPUFREQ_REQ_FIRMWARE` marks a request that passes on what firmware
  asks; `kern.cpufreq.<name>.firmware=0` makes the layer ignore those
  (and logs it), and `kern.cpufreq.<name>.requests` lists each request
  with its kind, kHz, by whom, and "(firmware[, ignored])".

`cpufreq_pick` picks the lowest rate that is enough.

**One thread per domain** is the only caller of the set function, and
calls it without the domain's lock; everyone else changes the inputs
under the lock and kicks the thread.  A tick stores what its CPU wants
first and then looks, and skips the kick if one is already pending; so
the thread takes the kick flag down *before* it resolves, and sleeps
only when the rate it last set is the rate resolved.  Why that order
matters is what `tests/models/kern/CpuFreq.tla` shows
([Models of kernel protocols](Models-of-kernel-protocols)).

**What adapts to measurement:**

- the time a rate change takes is measured, and the rate is not raised
  for a load shorter than that;
- slowing down waits until the load has stayed low for a hold time; if
  the load comes back within as long again the hold doubles, if it
  stays away four times as long it halves, and it is never less than
  16 measured rate changes;
- the headroom grows when a CPU was fully busy below the highest rate
  (the estimate was too low), and shrinks with each slowing down;
- a rate the hardware refused is tried again after waits that double,
  and **only that rate waits**: a refused set after which some CPUs
  took the new rate leaves the domain's rate unknown, and any other
  rate wanted meanwhile -- the old one included, when a firmware or
  thermal limit comes down to it -- is handed down at once
  (`cpufreq_resolve` says when the rate it gives stands in for a
  refused one still waiting).  Otherwise the CPUs that took the refused
  rate would run above the new limit for the whole wait, up to 64 s.
  A refused range likewise forgets the range last set, and only the
  refused range itself waits.

**sysctl `kern.cpufreq.<domain>`**: `policy`, `rate` (writing it fixes
the rate at the lowest listed rate that is enough), `min` and `max`
(the administrator's requests, in kHz), `available`, `changes`,
`hold`, `cost` (the measured time of a change) and `headroom`.
`kern.cpufreq.ungoverned` lists the CPUs that no clock domain has:
they run at whatever rate the firmware or their own hardware chooses,
and no limit asked for here reaches them.  It is empty where all is
well.

**Across a suspend** the hardware forgets the rate or range it was
given, and HWP and CPPC forget that they were switched on; until a
CPU's driver has switched it on again, a write to it is lost or a
fault, and a read means nothing.  Each CPU is a device of its own, so
the power handlers bring a domain's CPUs back one by one, while the
domain's thread is still kicked (a firmware limit moved over the
sleep, the administrator) and the rate is still read.  The layer
therefore takes the driver's word:

- the driver's suspend handler, for each device, calls
  `cpufreq_domain_suspend`: the device is counted in, and the call
  returns once nobody is in the driver (callers count themselves in
  under the domain's lock);
- while any device is counted, neither the thread nor the range thread
  calls `ca_set` or `ca_range`, and `cpufreq_domain_rate` does not call
  `ca_get`;
- the resume handler brings its hardware back and calls
  `cpufreq_domain_resume`, which marks what the hardware was given as
  gone; when the last device is back the thread hands the rate, or the
  range, down again -- the same one too.

A count, not a flag: with a flag, the first device back would let the
thread at the others (`tests/models/kern/CpuFreqSleep.tla`).

**Vocabulary, against Linux's:**

| Linux | here |
|---|---|
| cpufreq driver | clock domain driver |
| governor | the one built-in automatic rule (no pluggable governors) |
| policy | `auto`, fixed, `max`, `min` |
| frequency QoS | the floor and ceiling requests |
| energy-performance preference | `preference` |
| cpuidle governors (ladder, menu) | idle-state selection, not part of this layer |

**Elsewhere.**  FreeBSD arbitrates rate requests by priority in the
kernel and leaves the policy to the userland powerd; OpenBSD runs an
in-kernel timer over idle ticks; Haiku, Zircon and Linux drive the rate
from the scheduler, and Linux's min/max request lists correspond to the
requests here.

**A domain can go away** (`cpufreq_domain_unregister`), in this order:
the sysctl nodes are torn down; then, under the list lock and the
domain lock, the CPU pointers are cleared, requests made for a CPU
(`cpufreq_req_add_cpu`) go back to the waiting list (any others must
have been removed by their owner), the domain is marked dying and its
thread kicked; `xc_barrier` makes every CPU leave the tick it was in;
the soft interrupt is disestablished; the thread is joined; the domain
is freed.  The order follows from the tick, which reads the CPU's
domain pointer without a lock and may then ask for the soft interrupt
(`tests/models/kern/CpuFreqGone.tla`).  Writing `policy=fixed` without
a rate fixes the rate last set (the top of the range for hardware that
governs itself); a refused range delays only that same range; updating
or removing a request asserts it is not in interrupt context.

**Which driver governs.**  One domain per CPU is enforced by the
layer, and the drivers come in an order of precedence: the processor's
own driver (hwp(4), match score 2), then ACPI CPPC (acpicppc(4), score
1), then ACPI P-states (acpicpu(4)), then the legacy drivers.  On x86
the self-governing driver that took the CPUs sets `x86_selfgov_present`;
acpicpu then leaves the P-states alone and still does C-states and the
firmware's limit.  Each driver can be disabled at boot to fall through
to the next.

### acpicpu(4): P-states as a clock domain

acpicpu's `_PSS` P-states are a kernel-governed clock domain named
"cpu" of every CPU: the rates from `_PSS` in ascending order, in kHz
(the turbo state shows as the P1 rate plus 1 MHz, as ACPI tables give
it).  The set function goes through cpufreq(9)'s `cpufreq_set_all` and
then checks every CPU with P-states, not only the calling one
(`acpicpu_pstate_set` leaves `sc_pstate_current` at the rate it set
and at 0 where it failed).  One CPU that refused is the domain's
failure: the domain keeps its old rate and offers the new one again
after a wait that doubles, while the CPUs that took it stay there.
The resume handler follows the suspend protocol above and drops each
CPU's cached rate; `machdep.cpu.frequency.target` is the
fixed policy on the domain, and the domain is unregistered at detach.
`_PPC`, the firmware's ceiling, is a firmware-marked "not above"
request in both modes -- P-states driven by the layer, or hwp attached
-- and is read again on resume; the P-state code does not enforce it
itself (`_PPC` 0: none).  Firmware may cap the rate on battery this way
(a `_PPC` naming the first non-turbo state); it shows in `.requests`
and `.firmware=0` overrides it.

### acpicppc(4): ACPI CPPC

acpicppc(4) is the second self-governing driver.  The common part is
`sys/dev/acpi/acpi_cppc.c`, with two attachments: `acpicppc_acpi` at the
processor's ACPI node (`acpi_cppc_acpi.c`), and on x86 `acpicppc_cpu` at
the cpufeaturebus under the "selfgov" name (`sys/arch/x86/acpi/acpi_cppc_x86.c`):
x86 ignores ACPI0007 nodes at acpi, so the CPU is the parent and
`acpi_match_cpu_info` finds its node.  What a port gives is `struct
acpicppc_md` (`acpi_cppcvar.h`): functional-fixed-hardware read and
write (called on the CPU that owns the register), a nominal rate in kHz
where `_CPC` gives none, a correction for the highest level, and a hook
for "the driver governs these CPUs".

- **A `_CPC` entry** is an integer (a constant), a register (a generic
  address: space, bit width, bit offset, address) or a null register
  (not supported).  In functional-fixed-hardware space on x86 the
  address is an MSR number and width and offset select a bit field, so
  the access must run on that CPU: the driver sends one cross-call per
  operation, and uses a plain loop for PCC or memory registers, which
  may sleep.
- **Levels to rates** are proportional through the nominal level: rate
  = nominal kHz × level / nominal level, the nominal frequency from
  `_CPC` revision 3 or, on x86, the base (TSC) frequency.
- **Start**: write the enable register first (levels can read zero
  before), read the lowest, nominal and highest levels (and lowest
  nonlinear, guaranteed, reference), write autonomous-selection enable
  where it is a register, and write 0 to the desired register (no level
  asked for).
- **The range** is written maximum then minimum or minimum then
  maximum, so the lowest is never above the highest on the way; the
  preference goes to the EPP register, 0 to 255, unchanged.  The
  current rate comes from the delivered and reference counters' deltas
  (masked to the register's width) times the reference level's rate.
- **A capability may carry scheduling hints.**  AMD processors with
  preferred cores report, as the highest level, the order in which
  cores should be chosen, not what they reach; taken literally that
  makes a domain per core and top rates that do not exist.  The level
  the cores reach is fixed for the model (166; 196 for family 19h,
  models 70h-7fh), and cores of different kinds keep their own.  The
  rule: check a firmware-described capability against the nominal
  frequency ratio.
- **Without autonomous selection**, or with none that takes a range,
  the CPUs form **kernel-governed** domains, governed from the load as
  P-states are.  The rates (`cppc_rates`) are the lowest level's, then
  from the lowest level that is still efficient to the highest in up
  to sixteen even steps, with the nominal level's among them; setting a
  rate asks each CPU of the domain for the level of that rate on its
  own scale (rounding up, kept between lowest and highest).  Which CPUs
  share a domain is the firmware's to say: those a `_PSD` names as
  depending on each other with the operating system to set them alike
  (all of them, or any one) form one domain; with the platform
  coordinating them, or without a `_PSD`, each CPU is a domain of its
  own.  Starting such a CPU switches autonomous selection off where
  there is a register for it and opens the whole range, and the domain
  begins at its highest rate; a CPU that refuses a level fails the set
  for the domain.  On x86 this takes the CPUs from the P-states, as
  autonomous selection does, including where the registers are the
  processor's own.  `machdep.cpufreq.cpuN.{target,current,available}`
  remain as older names for the domain's rate in MHz.  Only where
  neither the firmware nor the port says what frequency a level stands
  for is the level still set by hand, through those nodes, in the
  firmware's own numbers (and not at all through processor
  registers).  A highest rate that is no number of kHz in 32 bits is
  refused.  `tests/models/acpi/CppcRates.run.c` checks the rate
  arithmetic.
- **A CPU that fails after the first** -- at attach or at the look
  once every CPU runs -- is named with the step that failed and listed
  in `kern.cpufreq.ungoverned`.  If CPPC was already on, it is handed
  to the platform's own choice where there is one, and else asked for
  its nominal level, so it is not left at whatever the registers held.
  The claim cannot wait for every CPU: the levels answer only once the
  interface is on, and switching it on is what takes the CPU from the
  P-states.
- **Resume** only starts CPPC again, inside the driver; the range or
  rate comes from the domain's thread once every CPU of the domain is
  back (the suspend protocol above).  A CPU that does not start again
  is named and left out.  The registers' providers need no ordering: a
  CPU's own registers are there when it runs, ACPICA is back before any
  device resumes, and a PCC subspace has no state to restore.
- `acpi_pcc.c` builds on x86 (its store barrier is `membar_sync` there).
- **Firmware-named registers are accessed with the `_safe` forms**:
  `rdmsr_safe` and `wrmsr_safe(msr, value)` (amd64 and i386,
  `cpufunc.S`, the same `pcb_onfault` mechanism, `EFAULT` on a general
  protection fault).  A refused write fails the operation; the `_CPC`
  entry count is clamped to the package's real count; and the first
  CPU's check at attach runs bound to that CPU (`curlwp_bind`), not with
  preemption disabled, because a table may mix processor registers
  with memory or PCC ones whose access can sleep:
  `kpreempt_disable` forbids sleeping, `curlwp_bind` only pins.

Manual page: acpicppc(4).

### hwp(4): Intel hardware-controlled performance states

Manual page: hwp(4) (`share/man/man4/man4.x86/hwp.4`).

`hwp` (`sys/arch/x86/x86/hwp.c`) attaches at each CPU on the
cpufeaturebus (attach name "selfgov", scanned before "frequency").  It
switches HWP on and checks the levels on the attaching CPU before it
announces itself, so a machine whose levels cannot be used falls back
to the P-states.  The rest is done in a `config_finalize` hook once
every CPU runs, since the registers are per CPU and written by
cross-call:

- it switches HWP on (`MSR_PM_ENABLE`; it stays on until reset, and
  `MSR_PERF_CTL` is ignored from then on);
- reads `MSR_HWP_CAPABILITIES` (lowest, most efficient, guaranteed,
  highest), and groups CPUs with equal levels and scale into domains of
  the second kind above;
- writes `MSR_HWP_REQUEST` with the range and the energy-performance
  preference, or the energy-performance bias register where there is
  no preference field.  One level is 100 MHz, 78.741 MHz on the
  performance cores of a hybrid processor.
- The rate it reports comes from APERF/MPERF deltas: the speed while
  running, the highest over the domain's CPUs, so an idle machine does
  not read as "lowest"; left alone the hardware stays at or above its
  most efficient level.

With hwp attached, acpicpu(4) does no P-state control but still
passes `_PPC` on as a request (above).  Disabling hwp at boot gives the
P-state path back.  The resume handler follows the suspend protocol
above: it re-enables HWP, writes the last request back at once, and
reads the APERF/MPERF counters anew so that the sleep is not
measured.

A CPU that fails at the later look is named, with the reason (no HWP
on it, or levels that make no sense), and listed in
`kern.cpufreq.ungoverned`.  With HWP already on, such a CPU goes on
choosing its level itself between the limits it woke up with: HWP
cannot be switched off again.

Gaps and the drivers still to move onto the layer are on the
[Backlog](Backlog#netbsd-core-changes) (rows 55-66).

## Further reading

pmf(9), `sys/kern/kern_pmf.c`, `sys/sys/pmf.h`;
`sys/external/bsd/drm2/<driver>/<driver>_pci.c`;
`sys/external/bsd/drm2/include/linux/pm_runtime.h`.

## Planned changes

- [Plan CPU power and scheduling](Plan-CPU-power-and-scheduling) — K1: CPU clock rates, idle states and thread placement as one design.
