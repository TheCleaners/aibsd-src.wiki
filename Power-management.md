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

Drivers that can change a CPU clock used to have a manual knob each
and nothing that decided the rate, so a machine ran at whatever the
firmware left (on Raspberry Pi 4-class boards, the lowest rate).
`sys/kern/kern_cpufreq.c` (`sys/sys/cpufreq.h`) is the common layer that
decides.

**A clock domain** is the CPUs that share a clock, their rates in
ascending order, and a set function, which may sleep
(`cpufreq_domain_register`).  A domain of every CPU also takes in CPUs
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

**Elsewhere.**  FreeBSD arbitrates rate requests by priority in the
kernel and leaves the policy to the userland powerd; OpenBSD runs an
in-kernel timer over idle ticks; Haiku, Zircon and Linux drive the rate
from the scheduler, and Linux's min/max request lists correspond to the
requests here.

Gaps and the drivers still to move onto the layer are on the
[Backlog](Backlog#netbsd-core-changes) (rows 55-58).

## Further reading

pmf(9), `sys/kern/kern_pmf.c`, `sys/sys/pmf.h`;
`sys/external/bsd/drm2/<driver>/<driver>_pci.c`;
`sys/external/bsd/drm2/include/linux/pm_runtime.h`.
