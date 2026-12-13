*Project · [Plans](Plans) · changes [Exporting state and events](Exporting-state-and-events), [Debugging the kernel](Debugging-the-kernel) · [contents](Home)*

# Plan: kernel observability (O1)

Scope of roadmap milestone **O1**: the kernel's logs, counters, traces
and profiles as one self-describing event stream, read natively by the
system's own tools and exported as OpenTelemetry.  Written before
implementation.  See the [Roadmap](Roadmap#phase-3--developer-platform-and-buses)
for where O1 sits, [Exporting state and events](Exporting-state-and-events)
for sysctl, drvctl and the other interfaces it gathers, and
[CTF type data for DTrace](CTF-type-data-for-DTrace) for the type data
it relies on.

## What exists

- **Messages** are text: `printf` and `aprint_*` lines in the kernel
  message buffer, read by dmesg(8) and syslogd through `/dev/klog`.
  Severity, subsystem and device survive only as conventions in the
  text.
- **Counters** are spread over four interfaces: sysctl nodes, envsys
  sensors, event counters (`evcnt`, shown by `vmstat -e`), and the
  statistics vmstat(1) reads from kernel memory.
- **Tracing and profiling** is DTrace, with its own probe descriptions
  and aggregations.
- There is no common format and no correlation: a message, the
  counters that moved with it and the probes that fired cannot be tied
  to one another or to the request that caused them, and nothing
  exports them in a standard form.

## Prior art

All of these are in production use.

| System | What it has |
|---|---|
| Perfetto (Android, ChromeOS) | kernel ftrace events and user-space events in one protobuf trace, on every device; the format is open but Perfetto's own |
| Windows ETW | kernel and user providers described by manifests; proprietary |
| macOS | unified logging and `os_signpost`; proprietary |
| Fuchsia | Inspect (a live tree of metrics per component), structured logs, and the FXT trace format |
| illumos | FMA error reports (ereports) feeding automated diagnosis, and kstat for counters |
| Linux | no structured format for kernel logs; OpenTelemetry's eBPF instrumentation (OBI) and eBPF profiler produce OTLP from what eBPF observes in the kernel, through agents in user space; OTLP's profiles signal is still alpha |

No production kernel emits OpenTelemetry itself, or carries metrics,
traces, logs and profiles in one correlated, self-describing stream.

## Design

1. **Events in the kernel.**  Compact binary events written to per-CPU,
   lock-free rings.  Each event type is described by the kernel's own
   CTF type data, so there are no manifests or format files beside the
   kernel: every kernel structure, DTrace probe argument and event
   describes itself, and a reader takes the types from the running
   kernel's CTF.
2. **Sources mapped onto the stream.**
   - Message-buffer lines become **log records**: a severity, the
     subsystem or device, and key-value fields.  `printf`-compatible
     wrappers carry today's calls at first.
   - `evcnt`, sysctl and envsys counters become **metrics**.
   - DTrace and static probes become **trace spans and events**.
   - DTrace's sampling becomes **profiles**, accurate once layer 1 of
     the [timer plan](Plan-high-resolution-timers-and-realtime#design)
     lets profile probes fire at the rate asked for.
3. **Correlation.**  A trace and span ID set by a user thread travels
   into its system calls and into the kernel work done on its behalf.
   It is the same per-request context field that carries a deadline
   down the I/O stack
   ([K9's deadline propagation](Plan-high-resolution-timers-and-realtime#aibsds-own-contributions)),
   so one mechanism serves both.
4. **Export.**  A small daemon in user space translates the stream to
   OTLP (logs, metrics and traces, profiles later) for standard
   backends.  The system's own consumers read the native stream:
   `dmesg -w` (roadmap K13), the netcons command layer (H2) and the
   self-healing agent (H1), so a person, standard tools and the repair
   agent all see the same data.  K9's timing-health reports are events
   on it.
5. **Overhead.**  What is always on stays cheap: per-CPU rings, no
   locks, counters sampled rather than streamed.  Expensive sources are
   switched on when wanted.

aiBSD's own here: events described by the kernel's CTF instead of
manifests, and one per-request context shared by tracing and deadline
propagation.

## Order

1. The ring and the event header, with CTF-described types, and a
   reader that decodes them from the running kernel.
2. Log records: the message buffer as structured records, `dmesg -w`
   and syslogd reading them, text output unchanged.
3. Metrics from `evcnt`, sysctl and envsys, sampled.
4. The OTLP exporter for logs and metrics.
5. Traces from DTrace and static probes, with the per-request context.
6. Profiles, after K9's layer 1.
