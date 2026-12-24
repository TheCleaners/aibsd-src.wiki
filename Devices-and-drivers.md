*Part B7, chapter 1 (The kernel: devices) · previous: [Bluetooth over a serial line](Bluetooth-over-a-serial-line) · [contents](Home) · next: [PCI](PCI)*

# Devices and drivers

A kernel spends most of its code on hardware, and every kernel needs
the same few ideas to organise it: something that represents a piece
of hardware (a **device**), the code that knows how to run it (a
**driver**), a way to find hardware and match drivers to it, and rules
for when all of that comes and goes.  NetBSD and Linux answer these
questions differently.  This chapter explains both, and then how
aiBSD runs Linux drivers on NetBSD by giving Linux code a convincing
copy of its own model.

## The ideas underneath

Before the two kernels' answers, the questions they answer.

**Why a tree.**  Hardware is reached *through* other hardware: a GPU
through a PCI Express port, a USB keyboard through a hub, through a
USB controller, through PCI.  The parent provides what the child needs
-- addresses, interrupts, power, a way to send it commands -- and
when the parent goes, the child goes too.  So every kernel keeps
devices in a tree that mirrors these dependencies, and the order of
operations follows it: a parent is set up before its children and
taken down after them; children are suspended before their parent and
resumed after it.  NetBSD's autoconf attaches from the root down and
detaches and suspends leaves first (`DEVITER_F_LEAVES_FIRST`),
resuming from the root (`DEVITER_F_ROOT_FIRST`, `kern/kern_pmf.c`).

**Who finds the hardware.**  Some buses describe themselves: PCI and
USB devices carry identifiers that software can read
(vendor/product, class), so the bus driver *enumerates* its children
and asks drivers which of them they can handle.  Other hardware cannot
be discovered by probing -- the devices inside a laptop's chipset or
an ARM system-on-chip, legacy ports -- and is *described* by firmware
instead: the ACPI namespace on PCs, a device tree on ARM and RISC-V.
For those, the "bus" is the firmware description, walked by its own
driver (`acpi`, `fdt`), which offers each described device to drivers
the same way ([Device tree and ACPI](Device-tree-and-ACPI)).

**Matching and binding.**  A driver says what it handles: a list of
identifiers (Linux's `pci_device_id` tables, ACPI and device-tree
"compatible" strings) or a match function that looks at the device
(NetBSD's `match`).  The framework offers each new device to the
candidate drivers, picks one, and *binds* them: the driver's attach
or probe routine runs and takes over the device.  Matching must not
touch the hardware beyond reading identifiers; attaching may do
anything, may fail, and must then leave nothing behind.

**Why detaching is the hard part.**  Attaching starts from nothing;
detaching must undo everything the device has become part of while
other code may still be using it:

- **open files**: a process may hold the device's node open and call
  `read`, `ioctl` or `poll` on it at any moment;
- **mappings**: a process may have device memory or buffers mapped,
  and touch them without any system call at all;
- **work in flight**: interrupts, timers, workqueue items, DMA the
  device is still doing;
- **other drivers**: children, and drivers that hold references (a
  display using a GPU's output, a DMA buffer shared with another
  device).

A kernel therefore detaches in stages: first stop new use (mark the
device gone, refuse new opens), then make existing users fail cleanly
(revoke open files, unmap mappings so the next access faults and
gets an error), then wait for in-flight work, and only then free the
state.  NetBSD has pieces for each stage: `activate(DVACT_DEACTIVATE)`
to mark the hardware gone, `vdevgone()` to revoke every open vnode of
the device's minor numbers, localcount(9) references that
`config_detach` waits for.  Linux DRM wraps every entry point in
`drm_dev_enter()`/`drm_dev_exit()` (an SRCU read section) so that
`drm_dev_unplug()` can wait for all of them, and unmaps user mappings
with `unmap_mapping_range()`.  Graphics makes this especially hard
because so much of a GPU is shared: buffers mapped into processes,
fences other drivers wait on, a console on top of it.

## NetBSD: autoconfiguration

NetBSD's device framework is called **autoconf** (autoconf(9)).  It
grew out of 4.4BSD and is driven by the kernel configuration file.

### The pieces

| Object | Type | What it is |
|---|---|---|
| driver | `struct cfdriver` | one per driver *name* (`amdgpu`, `wm`, `pci`): the list of its device instances, its device class |
| attachment | `struct cfattach` | how that driver attaches to one kind of parent: `match`, `attach`, `detach`, `activate` functions and the size of the per-device state |
| device | `struct device`, handle `device_t` | one instance (`amdgpu0`): name, unit, parent, the driver and attachment that made it, a pointer to the driver's private state |
| softc | the driver's own struct | the driver's per-device state, allocated by autoconf with the size the attachment declared (`device_private(self)`) |
| config data | `cfdata_t` | the line of the kernel config that allowed this device to be found (`amdgpu* at pci? dev ? function ?`) |

Drivers declare themselves with macros: `CFDRIVER_DECL` (usually
generated by config(1) from `files.*`) and an attachment such as

```c
CFATTACH_DECL_NEW(amdgpu, sizeof(struct amdgpu_softc),
    amdgpu_match, amdgpu_attach, amdgpu_detach, NULL);
```

`device_t` is a pointer to `struct device`, whose fields live in
`<sys/device_impl.h>` and are not for drivers: they use accessors
(`device_xname()`, `device_parent()`, `device_private()`,
`device_unit()`, `device_cfdriver()`).  The `_NEW` in the macro name
means the softc is separate from `struct device` (old drivers embedded
the device structure at the start of their softc).

### How a device appears

Autoconf builds a tree from the root down.  A **bus** driver attaches
first (`mainbus`, then `pci` on it), then looks for children:

1. The bus fills in an *attach args* structure describing one thing it
   found — for PCI, `struct pci_attach_args` with the vendor and
   product IDs, bus/device/function, the tags for I/O, memory and DMA,
   and interrupt routing.
2. It calls `config_found(parent, &args, print, ...)`.  Autoconf walks
   the config data for drivers that may attach at this parent and
   calls each one's `match(parent, cfdata, aux)`.  The highest score
   wins; 0 means "not mine".
3. Autoconf allocates the `struct device` and the softc, names the
   device (driver name plus a free unit number) and calls
   `attach(parent, self, aux)`.  The driver reads `aux` (the attach
   args), maps registers, establishes interrupts and in turn may find
   children of its own.

Attach happens early, often before the root file system is mounted.
Drivers that need files (firmware) or other devices that are not there
yet defer part of their work: `config_mountroot(self, fn)` calls `fn`
once root is mounted, `config_interrupts(self, fn)` once interrupts
work, `config_pending_incr()/decr()` hold up the boot until a slow
attach finishes.  The DRM drivers attach in two steps for this reason
(`amdgpu_attach` then `amdgpu_attach_real` via `config_mountroot`).

### How it goes away

`config_detach(dev, flags)` calls the attachment's `detach` (after
detaching the children), and the driver releases everything it set up,
in reverse.  Before that, `activate(dev, DVACT_DEACTIVATE)` may be
called to tell the driver the hardware is gone (a card was pulled), so
it stops touching it.

**The unit is free at once.**  `config_detach` unlinks the device from
the device list only when no one is walking that list; otherwise it
marks the device detached and leaves the unlinking to
`config_collect_garbage` (`sys/kern/subr_autoconf.c`).  The unit's slot
in the driver's `cd_devs` is cleared already when the device is marked:
lookups skip a marked device anyway, the list walks tell the old and a
new device apart by generation, and `config_devunlink` later clears
the slot only if it still holds that device.  This matters when a
device is replaced during an attach, which walks the list: a GPU
driver loaded as a module detaches genfb and its `wsdisplay0`, and the
display it attaches must get unit 0 again, or `/dev/ttyE*`, the gettys
and X would name a unit that is gone
([Console and display](Console-and-display#terminals-outlive-the-console-display)).
Until the device is unlinked its driver and attachment are still in
use, so unloading them stays `EBUSY`.

**Detach in an order that leaves nothing running on what it frees.**
vioif(4) (`sys/dev/pci/if_vioif.c`) is an example of the order a
network driver on a queue-based device needs:

1. mark the softc dying under the control-queue lock and wait for a
   control command in flight while the device can still answer; new
   commands fail with `ENXIO`;
2. deregister the network console, which sends through the transmit
   queue from any CPU that prints;
3. stop the device: reset, interrupt barrier, queued work waited for;
4. detach from the transport (`virtio_child_detach`): interrupts
   disestablished, a running handler waited for;
5. disestablish every soft interrupt *before* the interface goes: one
   pending since before the reset reaches the interface
   (`if_schedule_deferred_start`);
6. `ether_ifdetach`, `if_detach`;
7. free counters, sysctl nodes, DMA maps and memory, the queues, the
   work queue, the lock.

After the reset the device has forgotten its queue configuration, and
after step 4 the transport has no queue table to address, so the queues
are freed with `virtio_free_vq_after_reset()`, which touches memory
only, not the device.  A rescan of the virtio device attaches a new
vioif.  `tests/models/dev/VioifDetach.tla` checks the order
([Models of kernel protocols](Models-of-kernel-protocols)).

**The boot device is decided once.**  The ports' `device_register()`
matches each attaching device against what the boot loader said it
booted from.  Once the root is mounted that question is settled: a
device that attaches later (one coming back after a detach, a
hot-plugged one) must not be matched again.
The root mount says so: `vfs_mountroot` calls
`config_rootfs_mounted()`, and the device layer keeps the flag itself
(`sys/kern/subr_autoconf.c`), so the generic code does not depend on
the VFS (a rump kernel without the VFS faction links without it).
From then on `config_device_register()` restores `booted_device`
after the port's hook, and the ports that warn of a double match (x86,
Xen, x68k) skip the matching once the root vnode is set; since a registration callback may sleep, the saved pointer is
put back only if the callbacks changed it and no device detached in
between (else none is kept).  When the device that `booted_device` or `root_device` names
detaches, `config_detach` clears them (`kern.root_device` reads ""
while there is none), so nothing keeps a pointer to a freed device.
A reader of either name therefore uses `device_global_xname()`, which
loads the pointer once under `alldevs_lock` and copies the name: the
detach clears the global before the device leaves the list under that
lock, so a device seen there is not yet freed (`kern.root_device`,
`machdep.booted_device` on arm32, powerpc and vax); a
diskless root's interface that returns becomes `root_device` again.

### References

Pointers to a `device_t` are only valid while the device is attached.
Code that holds one across sleeps takes a reference:
`device_lookup_acquire(cd, unit)` or `device_acquire(dev)`, released
with `device_release(dev)`; detach waits for those (they are counted
with localcount(9)).  Most drivers never need this: the parent/child
order of attach and detach keeps things alive.

**A lookup waits until an attach or a detach is decided.**
`device_lookup_acquire()` does not fail when it meets a device that is
attaching or detaching: it waits on `config_misc_cv`, since a detach
may be refused (`EBUSY`) and the device then stays, and then looks
everything up again.  It fails once the detach has **committed**
(`dv_detach_committed`).

**`config_detach_commit()`** is the driver's word that there is no way
back.  A driver whose `ca_detach` waits for opens in progress calls it
first; otherwise those opens would wait for the detach, and the detach
for them.  `config_detach()` calls it for drivers that do not.  After
it the driver's detach does not fail (asserted).

```mermaid
sequenceDiagram
  %% level: 3. Parent: the level 1 map (Diagrams). Children: none.
  %% read: sys/kern/subr_autoconf.c config_detach, config_detach_enter, config_detach_commit, config_detach_exit, device_lookup_acquire
  participant X as Detacher
  participant V as device
  participant U as open()
  X->>V: config_detach_enter(): dv_detaching set
  U->>V: device_lookup_acquire(): detaching, so wait
  X->>X: ca_detach()
  alt the driver refuses (EBUSY)
    X->>V: config_detach_exit(): dv_detaching clear, wake
    U->>V: looks up again: reference taken, open goes on
  else the driver agrees
    X->>V: config_detach_commit(): dv_detach_committed, wake
    U-->>U: looks up again: NULL, the open fails
    X->>V: localcount_drain(): earlier references gone
    X->>V: config_detach_exit()
    X->>V: off the list, or marked (dv_del_gen)
  end
```

*Level 3 ([diagrams](Diagrams)).  Opening a device that is being
detached: fail, or wait?*  "Detaching" is a question still open,
"committed" is the answer.

**Attach and detach of one device exclude each other**
(`dv_pending`, `dv_attaching`, `dv_detaching`), all under
`config_misc_lock` with one condition variable, `config_misc_cv`.

**Walking the device list** is counted rather than locked (`deviter`,
`alldevs_nread` and `alldevs_nwrite`), so that walkers can sleep.  A
device detached meanwhile is marked with a generation (`dv_del_gen`):
walks that began earlier still step over it, later ones skip it, and
the last walker to leave frees it (`config_collect_garbage`).

### Driver-private data elsewhere

Other subsystems hang data off a device with **device properties**
(`device_properties(dev)`, a proplib dictionary filled by the bus or
firmware tables) — e.g. a framebuffer's dimensions handed from the
firmware to the console driver.

## Linux: the driver model

Linux organises the same things around four structures and a
reference-counted object underneath all of them.

| Object | Type | What it is |
|---|---|---|
| kernel object | `struct kobject` | a named, reference-counted node in a tree; it is what appears as a directory in sysfs |
| device | `struct device` | one piece of hardware *or* a purely logical device (a DRM minor, a connector, a backlight); embedded in a bigger structure (`struct pci_dev`, `struct drm_minor`'s device...) |
| driver | `struct device_driver` | the code; usually embedded in a bus-specific driver (`struct pci_driver`) |
| bus type | `struct bus_type` | a kind of bus (`pci`, `platform`, `i2c`) that knows how to match its devices and drivers |
| class | `struct class` | a grouping by function rather than by bus (`drm`, `backlight`, `input`), used for user-visible device nodes |

Differences from NetBSD worth understanding:

- **Devices exist independently of drivers.**  The PCI core creates a
  `struct pci_dev` for every function it finds and registers it,
  whether or not any driver wants it.  Drivers register separately
  (`pci_register_driver()`, usually via `module_pci_driver()`), and the
  **driver core** binds them: when either side appears, it asks the
  bus to match (by the driver's table of IDs) and calls the driver's
  `probe(pdev, id)`.  Unbinding calls `remove(pdev)`.  On NetBSD there
  is no device without a driver: autoconf creates the device *for* the
  driver that matched.
- **Devices are objects anyone can create.**  `device_register()`
  creates a logical device, e.g. DRM creates one per minor
  (`/dev/dri/card0`) and per connector, with the GPU as parent, so that
  they appear in sysfs and udev makes the device nodes.
- **Lifetime is reference counting, not attach/detach.**  Every
  `struct device` has a kobject; `get_device()`/`put_device()` count
  references, and when the last goes, the device's `release` function
  frees it.  A child holds its parent.  Unregistering only removes the
  device from view; it may live on while someone holds a reference.
- **Per-device driver data** is `dev_get_drvdata()`/
  `dev_set_drvdata()`: a pointer the driver sets in `probe`.

### Managed resources

Linux drivers acquire many things in `probe` that must be released in
reverse order on failure and in `remove`.  **devres** ("managed
resources") automates this: `devm_kzalloc(dev, ...)`,
`devm_add_action(dev, fn, data)`, `devm_request_irq()`,
`pcim_iomap_regions()` and dozens more record what they acquired on
the device, and the driver core releases all of it, newest first,
when the driver unbinds or probe fails.  DRM builds on the same idea
with its own `drmm_*` variants tied to the `drm_device` (released when
the last reference to it goes).

## aiBSD: Linux's model on NetBSD

The DRM drivers are Linux code and assume Linux's model; NetBSD's
kernel finds and attaches hardware with autoconf.  The compat layer
joins the two.

### Who finds the hardware

**Autoconf does.**  Each Linux driver gets a small NetBSD attachment
written for it (`sys/external/bsd/drm2/<driver>/<driver>_pci.c`): its
`match` looks the PCI IDs up in the Linux driver's own ID table, its
`attach` builds the Linux view of the device and calls into the Linux
driver, its `detach` undoes that.  There is no Linux driver core: the
"binding" is simply that the NetBSD attachment calls the right Linux
functions.

**The PCI driver bridge.**  A Linux driver's `module_init` calls
`pci_register_driver()` as in Linux, and the compat layer records the
driver (`linux_pci_driver.c`).  A NetBSD attachment for it is a thin
cfattach on generic glue (`linux_pci.c`):

```c
static int
amdgpu_match(device_t parent, cfdata_t cf, void *aux)
{
	if (drm_guarantee_initialized() != 0)	/* built-in kernels */
		return 0;
	return linux_pci_driver_match("amdgpu", aux) ? 7 : 0;
}

static void
amdgpu_attach(device_t parent, device_t self, void *aux)
{
	linux_pci_driver_attach(self, "amdgpu", aux);
}

CFATTACH_DECL_NEW(amdgpu, sizeof(struct linux_pci_softc),
    amdgpu_match, amdgpu_attach, linux_pci_driver_detach, NULL);
```

Matching follows Linux's rules (`PCI_ANY_ID` wildcards, class under a
mask — amdgpu matches its newest chips by class); attach builds the
Linux `pci_dev` and runs the driver's own `probe(pdev, id)` once the
root file system is mounted, for firmware; detach runs `remove`;
[pmf](Power-management#netbsd-pmf9)'s
suspend and resume run the driver's `dev_pm_ops` in Linux's order
(prepare, suspend, suspend_late, suspend_noirq, and back), shutdown its
`shutdown`.  The 5.6 attachments, which called `drm_dev_alloc()` and
friends by hand, are converted as each driver is ported.

### Two structures named `struct device`

Both kernels call their device structure `struct device`, and the two
cannot be one structure: Linux code reaches into fields NetBSD does
not have (`kobj`, `driver_data`, `release`, a devres list) and creates
devices that have no NetBSD counterpart at all.  NetBSD's 5.6 port
used NetBSD's structure anyway and edited the Linux code wherever that
did not work; aiBSD keeps the Linux code unedited, so Linux code gets
its own structure:

- `<linux/device_netbsd.h>` includes `<sys/device.h>`, then defines
  `device` as `linux_device`.  The DRM build force-includes it, so in
  every DRM file `struct device` means the Linux one from the first
  line, while NetBSD's stays reachable as `device_t`.  In compiler
  errors and the debugger you will see `struct linux_device`.
- The compat `struct device` has the fields Linux code uses, plus
  **`bsddev`**: the NetBSD device it stands for (a PCI GPU's
  `amdgpu0`), or NULL for devices only Linux code knows (a DRM minor).
  `linux_device_bsddev(dev)` walks up the parents to the nearest one.
- Lifetime works as on Linux (below), names come from
  `dev_set_name()`/`init_name` or, failing those, from the NetBSD
  device, and `dev_err()` and friends print through the NetBSD device
  when there is one, so messages look like any NetBSD driver's.

So a GPU on aiBSD is three objects: the NetBSD `device_t` autoconf
created (`amdgpu0`) with the attachment's softc; inside the softc, the
Linux `struct pci_dev` with its embedded Linux `struct device` whose
`bsddev` points back at `amdgpu0`; and the Linux driver's own
structures (`struct amdgpu_device`, the `struct drm_device`) pointing
at that Linux device.

### Kobjects without sysfs

A compat kobject is the lifetime part of Linux's: a name, a parent
(held while the object is added), a type with a `release` function,
and a reference count.  When the last reference goes, a device first
releases its managed resources, then calls its own `release`, its
type's or its class's.  There is no sysfs, so nothing is exported: see
[sysfs, sysctl and events](Exporting-state-and-events).

### Managed resources

devres is ported from FreeBSD's LinuxKPI: each resource is a small
record on the device's list, released newest first by
`devres_release_all(dev)` — which the device's release calls, and
which NetBSD glue calls when it detaches the driver (for PCI,
`linux_pci_dev_destroy()` does it), standing in for the driver core's
unbind.

**The native ledger is the base (aiBSD, planned).**  NetBSD drivers
have no counterpart: each writes its detach and its failed-attach
paths by hand, and autoconf cannot tell what a driver left behind.
The plan is a resource ledger kept by autoconf on `device_t` for
native drivers, released newest first on detach and on a failed
attach, with the compat layer's devres on top of it rather than
beside it ([Backlog](Backlog#netbsd-core-changes), core change 97).
It is the object tracking of Nooks without the isolation: the
kernel objects a driver holds are recorded so they can be released
whole.
A ledger records what is held; what the hardware may do meanwhile is
the [stable and transient states](Models-of-kernel-protocols#rules-for-writing-one)
of a device model.

### Platform devices: a bus for sub-devices

Some devices are not found on a self-describing bus but *created* by
another driver, for a third driver to bind: a GPU driver registers an
HDMI audio codec device for the sound driver, and amdgpu registers its
audio coprocessor and camera image processor on APUs.  Linux calls
these **platform devices** (the same bus carries devices described by
ACPI or a device tree).  The compat layer has that bus
(`linux_platform.c`): `platform_device_register_data()` creates a
device with a copy of its platform data, `platform_driver_register()`
a driver, and the two are matched by the driver's `id_table` or its
name, whichever registers first; a match calls the driver's `probe`,
and unregistering either side calls `remove`.  No NetBSD-side driver
binds these devices yet (connecting HDMI audio to NetBSD's audio is
planned), but they exist and are torn down correctly when the GPU
driver detaches.

### Faux devices: a device with no hardware

Since Linux 6.14, a driver that only needs *some* device to hang
things on (vgem, vkms) creates a **faux device**
(`faux_device_create`): a device on a bus of its own whose one driver
always matches, with optional `probe` and `remove` callbacks.  The
compat layer (`linux_faux.c`) registers a Linux device and runs the
callbacks.  Two points carry over from Linux's semantics:

- **Unbinding releases managed resources.**  vgem allocates its DRM
  device with `devm_drm_dev_alloc` on the faux device, and the DRM
  device holds a reference to its parent: if managed resources were
  released only when the last reference goes, neither would ever go.
  `faux_device_destroy` releases them first, as unbinding does on
  Linux.
- **DMA.**  On Linux a faux device maps directly (bus address =
  physical address); drivers set a mask with
  `dma_coerce_mask_and_coherent` and import other devices' buffers.
  Here it gets the platform's system-memory DMA tag; NetBSD has no
  machine-independent one yet ([core change 10](Backlog)).

### A Linux device for a NetBSD device

The other direction happens too: a driver written for NetBSD, attached
by autoconf with a `device_t` and a softc, that hands objects to Linux
code which wants a Linux `struct device`.  NetBSD's own ARM display
drivers are the case.  Since Linux 6.x, DRM counts references to
bridges and panels and makes them only with `devm_drm_bridge_alloc`
and `devm_drm_panel_alloc`: the last reference is a managed resource
of a Linux device, dropped when that device's resources are released.
A DRM device needs a parent Linux device as well, and DRM's DMA
helpers allocate through that parent's DMA settings.

`linux_device_bsddev_create(self, dmat)` makes a Linux device that
stands for `self`: named after it, `bsddev` pointing at it (so
`dev_err` prints as the NetBSD driver), with a devres list, and, if a
bus_dma tag is given, the DMA API on that tag.  The NetBSD driver keeps
it in its softc; `linux_device_bsddev_destroy` at detach releases its
managed resources (dropping the bridge or panel) and the device.
`<drm/drm_bsddev.h>` wraps the common uses:
`drm_bridge_alloc_bsddev` and `drm_panel_alloc_bsddev` create the
device on first use and allocate through DRM's own functions, so the
reference counting is Linux's, unchanged.

One consequence to know when reading such a driver: the DRM device's
`dev` is now that Linux device, not the NetBSD one, so the old idiom
`device_private(ddev->dev)` to find the softc no longer works.  The
drivers keep the softc in `ddev->dev_private` (or reach it through
`container_of`) instead.

### Where the disguise is not finished

- The 5.6 per-driver attachments (still passing the NetBSD `device_t`
  to `drm_dev_alloc`) are replaced by the bridge as each driver is
  ported; with the bridge, probe passes `&pdev->dev` itself.
- DRM's per-minor devices (`drm_sysfs_minor_alloc`) are not created
  yet; the character-device glue finds minors its own way.
- There is no driver core, so `probe` deferral (`-EPROBE_DEFER`) and
  driver binding by bus type are not emulated; the attachments decide.

## Try it

- Read `amdgpu_pci.c` side by side with the Linux driver's
  `amdgpu_pci_probe()`: find where the NetBSD attachment does what the
  Linux driver core would have done.
- In a debugger on a kernel with DRM attached, print
  `((struct amdgpu_softc *)device_private(dev))->sc_pci_dev.dev` and
  follow `bsddev` back to the `device_t`.
- `tests/dev/drm/t_linux_device` exercises device lifetimes and
  managed resources in a rump kernel; change the order of releases and
  watch it fail.

## Further reading

autoconf(9), config(1), config(5), device(9) accessors in
`<sys/device.h>`, localcount(9); the Linux kernel's
`Documentation/driver-api/driver-model/` (describe it in your own
words: it is GPL); FreeBSD's `sys/compat/linuxkpi/common/include/linux/device.h`.

## Planned changes

- [Plan audio](Plan-audio) — M1, M3: a sound server on audio(4), realtime mixing, Bluetooth audio.
