*Part B10, chapter 2 (The kernel: observability and debugging) · previous: [Debugging the kernel](Debugging-the-kernel) · [contents](Home) · next: [CTF: type data for DTrace](CTF-type-data-for-DTrace)*

# Exporting state and events: sysctl, drvctl, sysfs, uevents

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

*Node addresses are not stable; node numbers are.*  A node's children
are one array, `SYSCTL_DEFSIZE` (8) entries at first, which
`sysctl_realloc()` replaces by one twice the size when it fills,
freeing the old one: every child then has a new address.
`sysctl_createv()` hands back the new node's address (its `cnode`
argument) after it has given up the tree lock, so that address is good
only until the parent gains enough further children -- which may be
before the caller has looked at it.  sysctl(9) says so.

- **Building a small subtree in one go at attach**, passing each new
  node as the `rnode` of the next call, is fine: the address is used
  at once and not kept.
- **When a subsystem will add nodes below this one later** -- a
  driver whose clocks or sensors attach on first use, long after
  boot -- it calls **`sysctl_createv_num(log, cflags, rnode, &num,
  ...)`**: the same call, with the new node's number stored through a
  pointer, taken while the tree is locked.  It keeps the number and
  later names the parent by its full path from the root (`CTL_HW, num,
  ..., CTL_CREATE`).  clk(9)'s `hw.clk` tree does this
  (`dev/clk/clk.c`).
- Reading `node->sysctl_num` from the address after `sysctl_createv()`
  has returned has a window of a few instructions in which a sibling's
  creation can move the array; a kept address is wrong as soon as a
  sibling arrives.  Growth is not the only move: the array is kept in
  the order of the node numbers, so its elements shift when a sibling
  with a lower number is created or destroyed, and an address kept
  across that names a neighbour.  Numbers from `CTL_CREATE` come from
  a counter that only rises, so later dynamic nodes land behind the
  others, and fixed numbers are all lower.  A node's number never
  changes.  A stale address passed as `rnode` creates a node
  under freed memory: the creation fails ("rnode ... wrong version")
  if the memory no longer looks like the node, and otherwise a stale
  copy of the parent is modified.

`tests/models/kern/SysctlNode.tla` checks the rule
([Models of kernel protocols](Models-of-kernel-protocols)).

*Tables read in two calls.*  A table whose size changes -- the routing
table and interface list (`net.route`, `NET_RT_DUMP`, `NET_RT_IFLIST`),
the ARP and neighbour caches, the process list -- is read by asking for
its size first (`oldp` NULL) and then reading into a buffer of that
size.  The size the kernel answers has some slack (the routing sysctls
add a tenth, `sysctl_rtable()` in `sys/net/rtsock.c`), but between the
two calls the table can grow by more.  The second call then fails with
**`ENOMEM`** (sysctl(3): the buffer is too small), and the rule for
callers is to free the buffer, ask for the size again and read again,
in a loop, until the read succeeds or fails with another error:

```c
for (;;) {
	if (sysctl(mib, n, NULL, &len, NULL, 0) == -1)
		return -1;
	if ((buf = malloc(len)) == NULL)
		return -1;
	if (sysctl(mib, n, buf, &len, NULL, 0) == 0)
		break;			/* len is what was read */
	free(buf);
	if (errno != ENOMEM)
		return -1;
}
```

`getifaddrs(3)`, netstat(1), route(8), arp(8), ndp(8), route6d(8),
rwhod(8) and ldpd(8) read their tables this way;
`tests/lib/libc/net/t_getifaddrs.c` calls `getifaddrs` while another
process adds and removes addresses.

*Names programs parse.*  Some sysctl strings are read by programs,
not just people, and their format is an interface.  `hw.model` is the
machine's name for the CPU: system-information tools and libraries
(fastfetch, neofetch, libuv's `uv_cpu_info`) read it or
`machdep.cpu_brand`, and FreeBSD, OpenBSD and the other NetBSD ports
put the CPU's name there.  On x86 the CPU reports
its own name, the 48-byte **brand string** (CPUID leaves
`0x80000002`–`0x80000004`, padded with spaces), which `identcpu.c`
keeps, trimmed at both ends, as `machdep.cpu_brand`.  On amd64,
`hw.model` is that brand string (or the CPU class when the CPU has no
brand string).  On i386 it stays "`<vendor> <n>86-class`", because
programs parse the class from it there (OpenSSL's `Configure` picks
its `i<n>86` target from it).  A test (`tests/sys/x86/t_hw_model`)
holds both rules and the trimming.

**Device properties.**  A proplib dictionary per device
(`device_properties()`), mostly for passing data between kernel parts
(firmware tables to drivers, a framebuffer's geometry to the console),
also readable from user space through drvctl(8).

**Events: drvctl(4) and devpubd(8).**  Autoconf reports every attach
and detach (`devmon_report_device()` in `subr_autoconf.c`); a driver
reports other changes of a device with `devmon_report_change(dev,
props)` (aiBSD), event `device-change` with keys of its own saying what
changed.  `devmon_insert()` in `kern_drvctl.c` queues each event, a
proplib dictionary with `event`, `device`, `parent` and maybe
`location`, for readers of `/dev/drvctl` (`DRVGETEVENT`).
devpubd(8) reads them and runs the hook scripts in
`/libexec/devpubd-hooks` with the event and device name as arguments
(for `device-change`, the event's upper-case string keys also as
`DEVPUBD_<key>` environment variables) — NetBSD's counterpart of udev,
used to make device nodes and permissions or start services.
devpubd runs by default.  Hooks that follow devices which appear
after boot: `03-bluetooth` configures a Bluetooth controller that
attaches once Bluetooth was started (a restarted serial controller, a
USB adapter: [Bluetooth over a serial line](Bluetooth-over-a-serial-line#controllers-that-appear-after-boot)),
and `04-getty` has init(8) read `ttys` again when a display or serial
port attaches ([logins that follow the console](Console-and-display#logins-that-follow-the-console)).

*Several listeners.*  Upstream keeps one queue and a read takes the
event for everyone, so two listeners (devpubd and, say, a compositor
through libudev) would each see only part of the events.  aiBSD gives
each open of `/dev/drvctl` its own queue (`struct drvctl_listener`,
the open file's `f_data`): `devmon_insert()` puts a reference to the
same dictionary on every queue, and the dictionaries are not changed
once queued, so sharing them is safe.  A queue holds 64 events and
drops the oldest; a listener receives events from the time it opened.
Every open counts, including short ones like `drvctl -l`; their queues
go away on close.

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
- **uevents in general go nowhere**: `kobject_uevent*()` return
  success.
- **DRM's output-change uevents become drvctl events.**  Linux sends a
  change uevent on the card with `HOTPLUG=1` (plus `CONNECTOR=<id>`,
  and `PROPERTY=<id>` for a property change) or `LEASE=1`; compositors
  watch for exactly these keys through libudev.  aiBSD's
  `drm/drm_sysfs.c` (`drm_sysfs_hotplug_event()` and friends) sends
  them as `device-change` on the DRM driver's device, with the same
  keys and string values and `DEVNAME=dri/card<n>` naming the node:

  ```
  device-change bochsdrm0 HOTPLUG=1 CONNECTOR=39 DEVNAME=dri/card1
  ```

  For compositors to see them, a libudev for NetBSD (libudev-bsd in
  pkgsrc reads drvctl) must map `device-change` to udev's `change`
  action and pass the keys through as properties; it knows only attach
  and detach so far.
- **Module parameters** appear as sysctl nodes under `hw.drm2`
  (`drm_sysctl.c`), created from each module's parameter link set.
- **A DRM node's PCI identity.**  On Linux, libdrm finds which PCI
  device a `/dev/dri` node belongs to (its address, vendor, device and
  subsystem IDs, revision) by reading sysfs; Mesa uses that to choose
  a driver and to list GPUs.  A render node refuses the `GET_UNIQUE`
  ioctl that names the bus, and reading the IDs from `/dev/pciN` needs
  privileges a client lacks.  So `drm/drm_sysfs.c` publishes them per
  minor as `hw.drm2.pciinfo.<minor>`: a string
  `pci:<domain>:<bus>:<dev>.<func>` followed by `vendor=`, `device=`,
  `subvendor=`, `subdevice=` and `revision=` in hex, readable by
  anyone.  The node is a function rather than a tree of nodes: libdrm
  resolves `hw.drm2.pciinfo` to its MIB once and appends the minor
  number.  The PCI function is found by walking up the DRM device's
  parents to the first PCI device, as libdrm does on Linux, because
  the DRM device need not be the PCI device itself: virtio-gpu's is a
  virtio device whose parent is the virtio-pci function.  A node with
  no PCI ancestor (vkms, vgem) and accel nodes have no entry, and
  libdrm treats them as platform devices.  For a minor whose device
  is not on PCI but has a device tree node (its own or that of the
  device it stands on), `hw.drm2.ofinfo.<minor>` gives
  `platform:<path of the node> compatible=<the node's compatible
  strings, separated by spaces>` (the list walked within the
  property's length; spaces, because each compatible string has a
  comma of its own; whole, non-empty strings only: one that does not
  fit the buffer is left out with all after it, never cut; libdrm
  takes runs of spaces as one separator), readable by anyone like its PCI counterpart.
  libdrm's NetBSD code makes a platform device of it, which is what
  lets Mesa pair a display-only device with a separate 3D core
  ([Plan-Mesa-26](Plan-Mesa-26#a-display-device-and-a-separate-3d-core)).
- What Linux exposes in sysfs that users need (power profiles,
  backlight) needs a sysctl or ioctl route chosen case by case.

## Try it

- `sysctl hw.drm2`; `drvctl -l`; run `devpubd -f` and plug in a USB
  device to watch events; `envstat` for sensors.
- A hook that logs display changes: an executable
  `/libexec/devpubd-hooks/50-display` with
  `[ "$1" = device-change ] && [ -n "$DEVPUBD_HOTPLUG" ] && logger "display change on $2 ($DEVPUBD_DEVNAME)"`.

## Further reading

sysctl(8), sysctl(9), drvctl(4), drvctl(8), devpubd(8), envstat(8),
powerd(8), proplib(3); `sys/kern/kern_drvctl.c`,
`sys/kern/subr_autoconf.c`, `sys/dev/sysmon/`;
`sys/external/bsd/drm2/drm/drm_sysctl.c`.

## Planned changes

- [Plan kernel observability](Plan-kernel-observability) — O1: logs, counters, traces and profiles as one self-describing event stream.
