# Exporting state and events: sysctl, drvctl, sysfs, uevents

*Part III of the [system development guide](Home).*

Drivers tell user space about themselves in two ways: **state** it can
read or set (settings, statistics, identity), and **events** it can
react to (a device appeared, a monitor was plugged in).  NetBSD and
Linux built very different machinery for both.

## NetBSD

**State: sysctl(9).**  A tree of named nodes (`hw.`, `kern.`, `net.`,
...), each an integer, string, boolean or structure, readable and
optionally writable with sysctl(8).  A driver creates its nodes at
attach with `sysctl_createv()` (keeping a log to tear them down) and
destroys them at detach (`sysctl_teardown()`).  Per-device tunables
usually live under `hw.<device>`.

**Device properties.**  A proplib dictionary per device
(`device_properties()`), mostly for passing data between kernel parts
(firmware tables to drivers, a framebuffer's geometry to the console),
also readable from user space through drvctl(8).

**Events: drvctl(4) and devpubd(8).**  Autoconf reports every attach
and detach (`devmon_report_device()` in `subr_autoconf.c`), queued by
`devmon_insert()` in `kern_drvctl.c` for readers of `/dev/drvctl`.
devpubd(8) reads them and runs the hook scripts in
`/libexec/devpubd-hooks` — NetBSD's counterpart of udev, used to make
device nodes and permissions or start services.

**Sensors and switches: sysmon.**  Environmental sensors
(`sysmon_envsys`, read with envstat(8)), power buttons, lid switches,
AC adapters (`sysmon_pswitch`, types `PSWITCH_TYPE_POWER`, `_SLEEP`,
`_LID`, `_ACADAPTER`, ... in `<sys/power.h>`) delivered to
powerd(8) and its scripts; watchdogs.

## Linux

**State: sysfs.**  Every kobject is a directory under `/sys`
(`/sys/devices/pci0000:00/.../drm/card0`, with classes linking to them
from `/sys/class/drm/`), and every **attribute** a file whose `show`
and `store` callbacks format and parse text: `DEVICE_ATTR_RO(name)`
defines one, attribute groups add several at once, `sysfs_emit()`
formats into the page-sized buffer.  GPU drivers export hundreds
(clocks, power profiles, VRAM usage, firmware versions).  Module
parameters appear under `/sys/module/<module>/parameters/`.

**Events: uevents.**  `kobject_uevent_env(kobj, KOBJ_CHANGE, envp)`
sends an event with key=value pairs over netlink; udev applies rules
(device nodes, permissions, symlinks, running programs).  DRM sends a
change event with `HOTPLUG=1` on the card when connectors change, which
compositors listen for to reconfigure displays.

## aiBSD

- **kobjects without sysfs**: kobjects exist for their lifetime rules
  only (see [devices](Devices-and-drivers#kobjects-without-sysfs)); creating
  attributes, groups and links succeeds and does nothing, so drivers'
  sysfs code compiles and runs harmlessly.  `sysfs_emit()` works, into
  page-aligned show buffers only, as on Linux.
- **uevents go nowhere**: `kobject_uevent*()` return success.  DRM's
  hotplug notifications (`drm_sysfs_hotplug_event()` and friends, BSD
  replacements in `drm/drm_sysfs.c`) do nothing yet.  The NetBSD route
  would be a drvctl event for the card, which compositors on NetBSD
  would need to learn to listen for.  (open)
- **Module parameters** appear as sysctl nodes under `hw.drm2`
  (`drm_sysctl.c`), created from each module's parameter link set.
- What Linux exposes in sysfs that users need (power profiles,
  backlight) needs a sysctl or ioctl route chosen case by case.

## Try it

- `sysctl hw.drm2`; `drvctl -l`; run `devpubd -f` and plug in a USB
  device to watch events; `envstat` for sensors.

## Further reading

sysctl(8), sysctl(9), drvctl(4), drvctl(8), devpubd(8), envstat(8),
powerd(8), proplib(3); `sys/kern/kern_drvctl.c`,
`sys/kern/subr_autoconf.c`, `sys/dev/sysmon/`;
`sys/external/bsd/drm2/drm/drm_sysctl.c`.
