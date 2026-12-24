*Part B7, chapter 4 (The kernel: devices) · previous: [USB](USB) · [contents](Home) · next: [Firmware](Firmware)*

*placeholder*

# Device tree and ACPI

PCI and USB devices announce themselves: the kernel reads IDs and
resources from the bus ([PCI](PCI), [USB](USB)).  Everything else on a
board, such as the interrupt controller, timers, UARTs on a system bus,
I2C devices, GPIO lines, clocks and regulators, has to be described
by the firmware.  Two descriptions exist: the **device tree** (FDT),
standard on ARM and RISC-V boards and the Raspberry Pi, and **ACPI**,
standard on x86 and on ARM servers.  This chapter covers how NetBSD
turns each into attached devices, and where the two meet.  Matching,
attach and detach in general are in [Devices and drivers](Devices-and-drivers).

## The device tree

A flattened device tree is a binary blob (`.dtb`) passed by the boot
loader: a tree of **nodes**, each with **properties**.  The ones that
matter to a driver:

| Property | Meaning |
|---|---|
| `compatible` | list of strings, most specific first (`"brcm,bcm2711-emmc2"`, ...); drivers match on it |
| `reg` | the node's register ranges, in the parent's address cells, translated through `ranges` up the tree |
| `interrupts`, `interrupt-parent`, `interrupts-extended` | interrupt specifiers, interpreted by the controller they point at |
| `clocks`, `resets`, `*-supply`, `pinctrl-N`, `gpios`, `dmas`, `phys`, `power-domains` | references by **phandle** (a node's number) to provider nodes, with arguments |
| `status` | `"okay"` or `"disabled"` |

The tree comes from the kernel's own `.dts` sources (`sys/dtb/`, built
with dtc) or from the firmware, and may be patched by overlays at boot.

**Attachment** (`sys/dev/fdt/fdtbus.c`).  The `fdt` root bus walks the
tree once and keeps a list of nodes with `status` okay.  A driver
matches with `of_compatible_match(faa->faa_phandle, compat_data)`
against a `device_compatible_entry` table, and gets a `struct
fdt_attach_args` with the node's phandle and the bus's bus_space and
bus_dma tags.  It then reads its properties through helpers:
`fdtbus_get_reg()`, `fdtbus_intr_establish_xname()`,
`fdtbus_clock_get()`, `fdtbus_reset_get()`, `fdtbus_regulator_acquire()`,
`fdtbus_gpio_acquire()`, `fdtbus_pinctrl_set_config()`, and so on.

**Providers and order.**  A clock, reset, GPIO, regulator or interrupt
controller driver registers itself as the provider for its phandle
(`fdtbus_register_clock_controller()` and its siblings); consumers
look up the provider by phandle when they attach.  So providers must
attach first.  The order comes from **passes**: each driver's
configuration line carries a `pass` locator (in `GENERIC64`,
`simplebus*` and `cpus*` at pass 0, clocks and syscons at pass 1,
regulators at pass 4, ordinary devices at the default, 10).
`fdt_rescan()` attaches pass 0 everywhere, then pass 1, and so on,
choosing for each node the driver with the best match over all
passes.  Nodes added later (overlays, a bus that attaches its
children) start the passes again.  Before a node attaches, its
`pinctrl-0` ("default", or "init" first) state is set and its power
domain switched on (`fdt_pre_attach()`).

## ACPI

ACPI firmware provides **tables** (the RSDP, then the XSDT listing
MADT for interrupt controllers and CPUs, MCFG for PCI configuration
space, SRAT and SLIT for NUMA, GTDT for ARM timers, FADT, and others)
and a **namespace** of devices described in AML, bytecode the kernel
runs in an interpreter.  NetBSD uses Intel's ACPICA as the
interpreter (`sys/external/bsd/acpica`, dual BSD/GPL licensed), with
an OS layer in `sys/dev/acpi/acpica/`.

**Attachment** (`sys/dev/acpi/acpi.c`).  `acpi0` attaches at mainbus on
x86 and through the device tree on arm64 (`acpifdt`, when UEFI passes
ACPI tables).  It walks the namespace and builds a tree of
`acpi_devnode`s, one per device, with its handle, its `_HID`/`_CID`
identifiers, `_STA` status and PCI location.  It then attaches drivers
to present devices, the embedded controller first (it serves other devices' AML),
and any device listed in another's `_DEP` before the dependent one.
A driver matches with `acpi_compatible_match(aa, compat_data)`, which
compares `_HID` (score 100) and `_CID` (lower), and for `PRP0001`
devices also the device-tree `compatible` strings in `_DSD`, so one
driver can serve both firmware types.

**Resources.**  A device's I/O ports, memory ranges, interrupts and
GPIO and I2C connections are in its `_CRS` method;
`acpi_resource_parse()` evaluates it into an `acpi_resources` list the
driver reads (`acpi_res_mem()`, `acpi_res_irq()`, ...), and
`acpi_intr_establish()` hooks the interrupt.  Device properties come
from `_DSD` (`acpi_dsd_integer()`, `acpi_dsd_string()`).

**Events and power.**  The kernel installs handlers for ACPI's
**general-purpose events** (GPEs) and fixed events (power and sleep
buttons), and per-device **notify** handlers (`acpi_register_notify()`):
a battery changing state, a lid closing, a thermal zone crossing a
trip point.  Device power states D0 to D3 go through `_PSx` methods
and power resources (`acpi_power_set()`), system sleep states through
`acpi_enter_sleep_state()` ([Power management](Power-management)).

**On x86** the MADT supplies the local APICs and I/O APICs, and PCI
interrupt routing comes from `_PRT` (`sys/arch/x86/x86/mpacpi.c`,
`acpi_pci_link.c`).  **On arm64**, the MADT describes the GIC, IORT the
I/O MMU and MSI routing, GTDT the timers (`sys/arch/arm/acpi/`).

## Where they meet: device handles and properties

Machine-independent drivers should not care which description they
came from.  A `device_t` carries a **devhandle** (`sys/sys/device.h`)
of type ACPI, OF (device tree / Open Firmware) or private, and
generic calls are dispatched through it (`device_call()`): enumerating
children (I2C devices behind a controller, for example), finding a PCI
child's handle, and reading properties (`device_getprop_*`).  A driver
that uses these instead of `fdtbus_*` or `acpi_*` directly works on
both.

## Rules

1. Match on `compatible` / `_HID` tables (`of_compatible_match()`,
   `acpi_compatible_match()`), never on node names.
2. Get resources from the description, never hard-coded addresses.
3. On FDT, a driver that provides clocks, resets, regulators or
   interrupts needs a pass earlier than its consumers, and must
   register its provider before it returns from attach.
4. Respect `status = "disabled"` and `_STA` absent: such devices do
   not attach.
5. Prefer the devhandle calls where a driver may meet either firmware.

## Source pointers

- `sys/dev/fdt/fdtbus.c`, `fdt_subr.c`, `fdt_intr.c`, `fdt_clock.c`,
  `fdt_reset.c`, `fdt_regulator.c`, `fdt_gpio.c`, `fdt_pinctrl.c`,
  `fdtvar.h`, `files.fdt`; `sys/dev/ofw/` (the property interface);
  `sys/dtb/`
- `sys/dev/acpi/acpi.c`, `acpi_util.c`, `acpi_resource.c`,
  `acpi_power.c`, `acpi_event.c`, `acpivar.h`;
  `sys/external/bsd/acpica/`; `sys/arch/x86/x86/mpacpi.c`;
  `sys/arch/arm/acpi/`, `sys/arch/arm/fdt/acpi_fdt.c`
- `sys/sys/device.h`, `sys/kern/subr_device.c` (devhandles)
- acpi(4), acpidump(8), dtc(1)
