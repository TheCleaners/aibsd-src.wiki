*Part B2, chapter 5 (The kernel: execution) · previous: [Time, timers and scheduling](Time-timers-and-scheduling) · [contents](Home) · next: [LWPs, their locks and sleep queues](LWPs-their-locks-and-sleep-queues)*

*placeholder*

# Clocks and timecounters

The kernel keeps time with three kinds of hardware: a free-running
**counter** that it reads for the current time, an **interrupt timer**
that wakes it, and a battery-backed **real-time clock** that keeps the
date while the machine is off.  This chapter covers the counters and
how one is chosen, the real-time clock, and how the time is set,
slewed and disciplined.  How time is read from the chosen counter
(timehands, windups, precise and coarse reads), the interrupt timer,
callouts and sleeping are in
[Time, timers and scheduling](Time-timers-and-scheduling).

## The clocks a program sees

| Clock | Meaning | Set by |
|---|---|---|
| `CLOCK_REALTIME` | the date: UTC seconds since 1970 | `clock_settime`, `settimeofday`, `adjtime`, NTP |
| `CLOCK_MONOTONIC` | time since boot, never stepped | nobody; slewed with the real-time clock's rate |
| `CLOCK_VIRTUAL`, `CLOCK_PROF` | the process's user, and user plus system, time (for itimers) | — |
| `CLOCK_PROCESS_CPUTIME_ID`, `CLOCK_THREAD_CPUTIME_ID` | the CPU time of the calling process or thread | — |

Both `CLOCK_REALTIME` and `CLOCK_MONOTONIC` come from the same
timecounter: monotonic time is the counter's uptime, and real time is
uptime plus a **boot time** offset (`getbinboottime()`) that only
steps change.  NetBSD has no vDSO: `clock_gettime(2)` is a system call.

## Timecounters

A **timecounter** (`struct timecounter`, `sys/sys/timetc.h`) is a
counter of known frequency: a read function, a mask for its width,
its frequency, and a **quality**.  Drivers register theirs with
`tc_init()`; the kernel uses the one with the highest quality and
never one with a negative quality unless told to.

| Counter | Driver | Quality |
|---|---|---|
| x86 TSC | `sys/arch/x86/x86/tsc.c` | 3000; −100 if not invariant, if the CPUs' counters drift apart, or on VirtualBox and NVMM guests |
| HPET | `sys/dev/ic/hpet.c` | 2000 |
| ACPI power-management timer | `sys/dev/acpi/acpi_timer.c` | 1000 (900 if it reads unreliably) |
| Arm generic timer | `sys/arch/arm/cortex/gtmr.c` | 500 |
| i8254 and simple SoC timers | `sys/arch/x86/isa/clock.c`, various | 100 |

A counter too narrow for the clock tick (one that would wrap more than
once between two windups) gets quality −2000 at registration.
`sysctl kern.timecounter.choice` lists the counters with their
qualities and frequencies; `kern.timecounter.hardware` names the one
in use and can be set to switch.

**The TSC** is the best counter on x86 when it runs at a constant rate
regardless of power states (**invariant**: CPUID 0x80000007 EDX bit 8,
or a model known to be) and when all CPUs agree.  Its frequency comes,
in order, from a hypervisor's CPUID leaf (VMware and KVM), from Intel's
CPUID leaf 0x15, from a measurement against the HPET, or from a
measurement against `delay()` (`cpu_get_tsc_freq()`).  When each
application processor starts, `tsc_sync_bp()` and `tsc_sync_ap()`
measure its offset from the boot processor, and a drift beyond the
limit demotes the TSC.  User programs may read the TSC (`rdtsc`)
unless `CR4.TSD` is set (`tsc_user_disable()`).

**On Arm**, the generic timer's virtual count (`CNTVCT_EL0`) is the
timecounter, and its compare registers are the interrupt timer.

## The real-time clock

The battery-backed clock (`todr`, "time of day register") is a chip:
the MC146818 on x86 (`sys/arch/x86/isa/rtc.c`), PCF8563, DS1307 and
the like on I2C buses on Arm boards, or the EFI runtime clock.  A
driver registers with `todr_attach()`, supplying functions to get and
set the time as seconds or as year/month/day fields
(`sys/kern/kern_todr.c`).

- **At boot** `inittodr()` reads it and sets the system time.  It is
  given the root file system's last write time as a lower bound: a
  clock reading two days or more earlier than that, an unreadable
  clock or a missing one is replaced by the file-system time, with a
  warning ("clock lost ... days", "no TOD clock present").
- **When the time is set** (`settime()`, `sys/kern/kern_time.c`) and
  at shutdown, `resettodr()` writes the system time back.
- The clock keeps UTC; `kern.rtc_offset` (minutes) handles a clock
  that keeps local time, as one shared with Windows does.

Boards without a battery-backed clock (the Raspberry Pi) start at the
file-system time and rely on NTP.

## Setting, slewing and disciplining

**Steps.**  `clock_settime(CLOCK_REALTIME)` and `settimeofday(2)` move
the boot-time offset, so real time jumps and monotonic time does not.
Timers and sleeps on the real-time clock are re-evaluated
([Time, timers and scheduling](Time-timers-and-scheduling#callouts-on-the-realtime-clock-aibsd)).

**Slews.**  `adjtime(2)` asks for a correction spread over time: each
second, `ntp_update_second()` (`sys/kern/kern_ntptime.c`), called from
the timecounter windup, applies up to 5 ms per second while more than a
second remains, else up to 500 µs per second, by changing the rate at
which the counter's ticks become time.  Both clocks run faster or
slower; neither jumps.

**The NTP kernel discipline** (`options NTP`, on in the GENERIC
kernels; RFC 1589 and Mills' nanokernel) takes over from ntpd's
`ntp_adjtime(2)` calls: a phase-locked and frequency-locked loop
(`hardupdate()`) turns the offsets ntpd measures into a frequency
correction (at most 500 ppm, `MAXFREQ`) and a phase correction applied
each second, and keeps the leap-second state, inserting or deleting a
second at midnight UTC when told to.  With `PPS_SYNC` a pulse-per-second
signal (from a GPS on a serial port's DCD line, through the timepps
interface) disciplines the clock directly (`hardpps()`).
`ntp_gettime(2)` and `kern.ntptime` report the state.

**Ticking and slewing.**  Since an idle CPU may stop its tick
([Time, timers and scheduling](Time-timers-and-scheduling#idle-cpus-without-the-tick-aibsd)),
windups can come late: the last CPU that keeps time may sleep for a
quarter of the counter's wrap time, at most an hour
(`clockintr_windup_bound()`, `sys/kern/kern_clockintr.c`).  A constant
frequency correction holds across any gap; a slew in progress, a phase
correction or a pending leap second needs a windup every second, and
while `ntp_wants_each_second()` says so, the bound is one second
(aiBSD).

## Where this goes

The interrupt side, tickless operation and callouts due at a time are
the high-resolution timer work, item K9 of the
[Roadmap](Roadmap#phase-2--the-desktop), with its
[plan](Plan-high-resolution-timers-and-realtime); the plan says which
layers exist and which are next.

## Rules

1. Measure intervals with `CLOCK_MONOTONIC` (kernel: `getbinuptime`,
   `nanouptime`); `CLOCK_REALTIME` may step.
2. A timecounter driver states an honest quality and demotes itself
   when the hardware cannot be trusted; never rely on a particular one.
3. Steps come only from `settime()`; everything else slews.
4. The real-time clock is read once at boot and written when the time
   is set and at shutdown; the kernel never reads it to tell time.

## Source pointers

- `sys/kern/kern_tc.c` (`tc_init`, `kern.timecounter`), `sys/sys/timetc.h`
- `sys/arch/x86/x86/tsc.c`, `cpu.c` (`cpu_get_tsc_freq`),
  `identcpu_subr.c`; `sys/dev/ic/hpet.c`, `sys/dev/acpi/acpi_timer.c`,
  `sys/arch/arm/cortex/gtmr.c`
- `sys/kern/kern_todr.c`, `sys/dev/clock_subr.c`,
  `sys/arch/x86/isa/rtc.c`
- `sys/kern/kern_time.c` (`settime`, `clock_settime1`, `adjtime`),
  `sys/kern/kern_ntptime.c`, `sys/sys/timex.h`, `sys/sys/timepps.h`
- timecounter(9), todr(9), clock_gettime(2), adjtime(2),
  ntp_adjtime(2), ntpd(8)
