# Power management

*Part III of the [system development guide](Home).*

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
- a rate the hardware refused is tried again after waits that double.

**sysctl `kern.cpufreq.<domain>`**: `policy`, `rate` (writing it fixes
the rate at the lowest listed rate that is enough), `min` and `max`
(the administrator's requests, in kHz), `available`, `changes`,
`hold`, `cost` (the measured time of a change) and `headroom`.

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
layer, and the drivers come in an order of precedence: the CPU's own
self-governing mode (hwp(4)), then ACPI CPPC (not yet), then ACPI
P-states (acpicpu(4)), then the legacy drivers.  Each can be disabled
at boot to fall through to the next.

### acpicpu(4): P-states as a clock domain

acpicpu's `_PSS` P-states are a kernel-governed clock domain named
"cpu" of every CPU: the rates from `_PSS` in ascending order, in kHz
(the turbo state shows as the P1 rate plus 1 MHz, as ACPI tables give
it).  The set function goes through cpufreq(9)'s `cpufreq_set_all` and
verifies with `cpufreq_get`; `machdep.cpu.frequency.target` is the
fixed policy on the domain, and the domain is unregistered at detach.
`_PPC`, the firmware's ceiling, is a firmware-marked "not above"
request in both modes -- P-states driven by the layer, or hwp attached
-- and is read again on resume; the P-state code no longer enforces it
itself (`_PPC` 0: none).  Firmware may cap the rate on battery this way
(a `_PPC` naming the first non-turbo state); it shows in `.requests`
and `.firmware=0` overrides it.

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
P-state path back.  The resume handler re-enables HWP and rewrites the
last request.

Gaps and the drivers still to move onto the layer are on the
[Backlog](Backlog#netbsd-core-changes) (rows 55-63).

## Further reading

pmf(9), `sys/kern/kern_pmf.c`, `sys/sys/pmf.h`;
`sys/external/bsd/drm2/<driver>/<driver>_pci.c`;
`sys/external/bsd/drm2/include/linux/pm_runtime.h`.
