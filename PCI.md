*Part B7, chapter 2 (The kernel: devices) · previous: [Devices and drivers](Devices-and-drivers) · [contents](Home) · next: [USB](USB)*

# PCI

Nearly every GPU is a PCI (Express) device.  This chapter explains how
PCI Express works, then shows how a
PCI device is found, configured and talked to on NetBSD and on Linux,
how NetBSD sizes and maps a BAR and sets up message-signalled
interrupts step by step, and how a Linux driver's `struct pci_dev` is
built on NetBSD.  Read
[devices and drivers](Devices-and-drivers) first.

## What a PCI function offers

Whatever the OS, a PCI function has:

- a **configuration space**: 256 bytes (4 KiB on PCI Express) of
  registers with its vendor and device IDs, class, command and status
  bits, the **BARs** (base address registers) saying where its memory
  and I/O windows are, its interrupt pin, and a linked list of
  **capabilities** (power management, MSI, MSI-X, PCI Express);
- **memory windows** (BARs of memory type) — for a GPU, the register
  block (MMIO) and the visible part of video memory (the "aperture");
- possibly **I/O port windows** (rare on modern hardware);
- **interrupts**: a legacy pin (INTx, shared, level-triggered) or
  message-signalled interrupts (MSI, MSI-X: writes to a special
  address, one or many vectors, never shared);
- **bus mastering**: the device reads and writes system memory by
  itself (DMA), which must be enabled in the command register.

## How PCI Express works

PCI was a shared parallel bus; PCI Express replaced the wires with
serial point-to-point **links** but kept PCI's software model, so an
operating system still sees buses, bridges and functions.

**Topology.**  The **root complex** connects the CPU and memory to the
PCI world.  Its **root ports** each lead a link to one device: an
**endpoint** (a GPU, an NVMe drive) or a **switch**, which fans one
link out to several.  To software, every port is a PCI-to-PCI
**bridge** with a bus behind it:

```
 CPU, memory -- root complex
                  |-- root port (bridge) -- bus 1 -- GPU 01:00.0 (+ 01:00.1 audio)
                  |-- root port (bridge) -- bus 2 -- switch upstream port (bridge)
                                                         |-- downstream port -- bus 4 -- NVMe 04:00.0
                                                         |-- downstream port -- bus 5 -- NIC 05:00.0
```

A function is named **bus:device.function**: up to 256 buses, 32
devices per bus, 8 functions per device.  A GPU is typically function
0, and its HDMI/DisplayPort audio controller function 1 of the same
device.

**Configuration space** is how software identifies and sets up a
function.  Two ways to reach it:

- the legacy *mechanism #1*: write the bus/device/function/register to
  I/O port `0xCF8`, then read or write the data at `0xCFC` -- 256 bytes
  per function, one access at a time, through a global pair of ports;
- **ECAM** (enhanced configuration access, "MMCONFIG"): all of it
  mapped as memory, 4 KiB per function, at
  `base + (bus << 20 | device << 15 | function << 12 | register)`,
  with the base from the ACPI **MCFG** table.  It is needed for the
  extended space above 256 bytes, where PCI Express keeps its
  extended capabilities (AER error reporting, resizable BARs,
  SR-IOV).

NetBSD's x86 code uses mechanism #1 (`arch/x86/pci/pci_machdep.c`)
and ECAM when ACPI provides MCFG (`dev/acpi/acpi_mcfg.c`).

**Enumeration.**  To find what is there, software reads the vendor ID
of every possible device on bus 0 (`0xFFFF` means nothing), and for
each bridge assigns its *secondary* and *subordinate* bus numbers and
scans the bus behind it, recursively.  The firmware usually has done
this already; the OS walks what it finds.

**BARs and address assignment.**  A function's **base address
registers** say how big each of its windows is and where it is.  The
size is found by writing all ones to a BAR and reading it back: the
bits that stay zero are the size (a 256 MiB BAR reads back with its
low 28 address bits clear).  Low bits of the BAR describe the window:
I/O or memory, 32- or 64-bit (a 64-bit BAR uses two registers),
**prefetchable** (reads have no side effects, so the CPU may combine
and prefetch -- true for video memory, false for registers).  Someone
then writes an address into each BAR, and every bridge on the path
gets a window (I/O, memory, prefetchable memory) that contains its
children's BARs.  Firmware does this at boot; operating systems may
redo it.  Large windows only fit above 4 GiB, which firmware does only
with "above 4G decoding" enabled.

**Transactions.**  Links carry **transaction layer packets** (TLPs):
memory reads and writes, configuration accesses, completions,
messages.  Two rules matter to drivers:

- **Writes are posted**: the writer does not wait for them to arrive.
  A register write may sit in a buffer in a switch or the root complex
  while the CPU moves on.
- **Reads do not pass earlier writes** in the same direction, and a
  read needs a completion.  So reading any register of a device after
  writing others guarantees the writes have reached it.  That is why
  drivers "flush" with a dummy read before relying on a write -- e.g.
  before waiting for an interrupt the write was to trigger.

A device that does DMA sends memory TLPs of its own; the **bus
master** bit in its command register allows it to.

**Interrupts as messages.**  The legacy INTx interrupt is a virtual
wire (sent as messages on PCIe), shared and level-triggered.  **MSI**
and **MSI-X** are plain memory writes: the OS gives the function an
address and a data value, and the function writes that value to that
address to interrupt.  On x86 the address lies in the local APIC's
range (`0xFEExxxxx`) and selects a CPU; the data selects the vector.
MSI-X keeps a table of address/data pairs, one per vector, in one of
the function's BARs, so a device can have many independent
interrupts (a GPU: one per engine or ring), never shared.

**Resizable BAR.**  A GPU's video memory is reached through a BAR, but
the BAR a GPU shows by default is small (256 MiB, a compatibility
choice), so the CPU sees only a window of its many gigabytes.  The
*Resizable BAR* extended capability lets software pick a larger size
-- up to all of VRAM -- if the bridge windows above it can hold it;
drivers then reach any buffer directly instead of moving it into the
window ("Smart Access Memory" is AMD's name).  amdgpu asks for it
(`amdgpu_device_resize_fb_bar` calls `pci_resize_resource`).  NetBSD
defines the registers (`PCI_EXTCAP_RESIZBAR`) but cannot resize a BAR,
so on aiBSD a GPU keeps the size its firmware gave it -- which is
already all of VRAM when the firmware has "resizable BAR" enabled.

**Links.**  A link has a generation (2.5 GT/s per lane for PCIe 1, up
to 64 GT/s for PCIe 6) and a width (x1 to x16).  Both are negotiated
at reset and can be lowered to save power; GPU drivers read them from
the PCI Express capability to report bandwidth and manage power.

## NetBSD

### Finding

`pci(4)` attaches to a host bridge (or to a PCI–PCI bridge, `ppb(4)`),
scans every bus/device/function and, for each function present, calls
`config_found()` with a `struct pci_attach_args` (`dev/pci/pcivar.h`):

| Field | Meaning |
|---|---|
| `pa_iot`, `pa_memt` | bus space tags for I/O and memory windows |
| `pa_dmat`, `pa_dmat64` | bus DMA tags (32- and 64-bit capable) |
| `pa_pc`, `pa_tag` | chipset tag and the function's tag, for config access |
| `pa_bus`, `pa_device`, `pa_function` | its address |
| `pa_id`, `pa_class` | the ID and class registers (`PCI_VENDOR()`, `PCI_PRODUCT()`, `PCI_CLASS()`, `PCI_REVISION()` take them apart) |
| `pa_intrpin`, `pa_intrline`, ... | legacy interrupt routing |

A driver's `match` looks at `pa_id`/`pa_class` and returns a score.

### Configuration space

`pci_conf_read(pc, tag, reg)` and `pci_conf_write(pc, tag, reg, v)`
access 32-bit registers.  `pci_get_capability(pc, tag, PCI_CAP_*,
&offset, &value)` finds a capability.  `pci_get_powerstate()` and
`pci_set_powerstate()` move between D0 and D3.

**The command and status register** (`PCI_COMMAND_STATUS_REG`, offset
4: command in the low half, status in the high half) holds the switches
a driver depends on:

| Bit | Name in `pcireg.h` | Effect |
|---|---|---|
| 0 | `PCI_COMMAND_IO_ENABLE` | the function answers I/O accesses to its I/O BARs |
| 1 | `PCI_COMMAND_MEM_ENABLE` | the function answers memory accesses to its memory BARs |
| 2 | `PCI_COMMAND_MASTER_ENABLE` | the function may start transactions of its own: DMA, and MSI writes |
| 6, 8 | `PCI_COMMAND_PARITY_ENABLE`, `PCI_COMMAND_SERR_ENABLE` | report parity and system errors |
| 10 | `PCI_COMMAND_INTERRUPT_DISABLE` | the function does not assert INTx |
| 19 (status) | `PCI_STATUS_INT_STATUS` | the function is asserting INTx now |
| 20 (status) | `PCI_STATUS_CAPLIST_SUPPORT` | the function has a capability list |

The decode bits are turned on by `pci_mapreg_map()` for the space it
maps (below); bus mastering is the driver's to turn on, since only it
knows when its DMA rings are ready.  An MSI is a memory write by the
function, so a function that uses MSI or MSI-X also needs bus
mastering.  The status half's error bits are cleared by writing ones
to them, so a read-modify-write of the whole register must write zeros
there to leave them alone.

`pci(4)` records each function's command register when its driver
registers with pmf(9), usually during attach.  A suspend turns decoding and bus mastering off before moving
the function to D3; resume restores the saved configuration space; a
shutdown puts the bus master bit back as it was at attach, so a
function the firmware did not let do DMA stops doing it before the
next system takes over (`pci_child_suspend()`, `pci_child_resume()`,
`pci_child_shutdown()` in `sys/dev/pci/pci.c`).

### Memory windows

```c
pcireg_t type = pci_mapreg_type(pa->pa_pc, pa->pa_tag, PCI_BAR(0));
error = pci_mapreg_map(pa, PCI_BAR(0), type, 0,
    &sc->sc_bst, &sc->sc_bsh, &addr, &size);
...
v = bus_space_read_4(sc->sc_bst, sc->sc_bsh, REG);
```

`pci_mapreg_info()` reads a BAR's address and size without mapping it.
Mapping goes through bus_space(9): a **tag** (which space) and a
**handle** (which window), with read/write functions that work on any
architecture.  `BUS_SPACE_MAP_LINEAR` asks for a window addressable
directly (then `bus_space_vaddr()` gives its kernel address);
`BUS_SPACE_MAP_PREFETCHABLE` allows write-combining, which matters for
framebuffers.

**How a BAR is read** (`pci_mem_find()` and `pci_io_find()` in
`sys/dev/pci/pci_map.c`), at `splhigh()` so nothing else touches the
function meanwhile:

1. save the BAR and the command register;
2. turn the function's memory (or I/O) decoding off in the command
   register, because all ones is not a valid address and the function
   must not answer at it;
3. write all ones to the BAR, read the mask back, and restore the BAR;
   for a 64-bit BAR, probe the upper register the same way only when
   bit 31 of the lower mask stayed zero, that is when the window is
   2 GiB or larger; a smaller window leaves all upper bits writable,
   and the upper register is not touched;
4. restore the command register.

The size is the lowest bit set in the mask.  The BAR's low bits give
its type (memory or I/O, 32- or 64-bit), checked against what the
driver asked for, and its prefetchable bit, reported to the caller as
`BUS_SPACE_MAP_PREFETCHABLE` in the flags `pci_mapreg_info()` returns.
A function with the **Enhanced Allocation** capability
(`PCI_CAP_EA`, common on SoCs) has fixed windows described in that
capability instead, and `pci_ea_find()` reads them from there.

**How it is mapped** (`pci_mapreg_submap()`, which `pci_mapreg_map()`
calls for the whole BAR): the host bridge must allow the space
(`PCI_FLAGS_MEM_OKAY` or `PCI_FLAGS_IO_OKAY` in the attach args), the
window is mapped with `bus_space_map()` with the **caller's** flags,
and decoding is turned on.  A prefetchable BAR is therefore not mapped
write-combining by itself: the driver passes
`BUS_SPACE_MAP_PREFETCHABLE` when it wants that.  On x86 a mapping is
uncached by default, write-combining with
`BUS_SPACE_MAP_PREFETCHABLE` and cached with `BUS_SPACE_MAP_CACHEABLE`
(`sys/arch/x86/x86/bus_space.c`).  The expansion ROM BAR has an enable
bit, which mapping it sets.  `pci_mapreg_submap()` maps part of a BAR,
which the MSI-X code uses for the vector table.

### Placing what the firmware left out

On a PC or an ACPI arm64 machine the firmware assigns most BARs and
bridge windows before the kernel starts, but may leave a device's BARs
unassigned, or assign them without turning decoding on.  With `options PCI_RESOURCE` (in the amd64,
i386 and generic arm64 kernels) the kernel fills these gaps once, before
`pci(4)` attaches drivers, without changing what the firmware did
(`sys/dev/pci/pci_resource.c`, called from `acpimcfg_configure_bus()`
in `sys/dev/acpi/acpi_mcfg.c`):

1. **What the root bus may use.**  The host bridge's `_CRS` lists its
   ranges: bus numbers, I/O, memory, prefetchable memory.  Each kind
   becomes an *arena*, a vmem(9) allocator over that range.
2. **What is already in use.**  The scan walks the hierarchy: each
   bridge's windows are claimed from its parent's arenas and become the
   arenas of the bus below; each device's BARs are claimed from its
   bus's.  A BAR that is set (non-zero) counts as placed even when the
   firmware left decoding off.  A device all of whose BARs are placed
   and decoded is *configured* and left alone.
3. **The rest is allocated**, bus by bus from the root, inside the
   windows the firmware gave the bridges (bridge windows themselves are
   not made or grown): each BAR of an
   unconfigured device gets the smallest free range of its kind that
   fits, aligned to its size (prefetchable BARs from the prefetchable
   arena when the bus has one), and decoding is turned on.

**Where nothing is placed (aiBSD).**  No BAR is placed below 1 MB of
memory or 4 kB of I/O space.  A PC's root bus forwards the legacy VGA
window at `0xa0000` and the ISA ports, although no BAR claims them, so
a device placed there would never see its accesses: the smallest fit
otherwise finds exactly such holes.

**Bus addresses wider than the kernel's (aiBSD).**  The arenas count in
`vmem_addr_t`, which has 32 bits on 32-bit ports, while ranges, BARs
and bridge windows are 64-bit numbers and a 64-bit window may lie far
above 4 GB.  The rules:

- a range that starts above what the arena can hold is ignored; one
  that crosses the limit is cut to it; a claim above it fails;
- sizes and alignments are carried as 64-bit numbers until they reach
  the arena, so a large BAR is neither cut nor misaligned (this
  applies on every port);
- a device the firmware placed above the limit keeps its address as
  long as the CPU can map it (`pci_resource_reachable()`, by the width
  of `bus_addr_t`);
- a memory BAR the CPU cannot map (above 4 GB on i386 without PAE) is
  **moved** into a window below, with the device's memory decoding off
  while the BAR's two halves are written, so it never decodes a
  half-written address; the device counts as unconfigured until then.

[todo: on i386, BARs are placed only below 4 GB even where the
hardware could map higher ([Backlog](Backlog#netbsd-core-changes),
core change 142).]

**Other state the firmware leaves.**  Besides BARs and bridge windows,
the kernel takes as found:

- the **bus numbers** of every bridge;
- the **interrupt line register** (`PCI_INTERRUPT_LINE`), which the
  BIOS fills with the legacy IRQ it routed the function's pin to; x86
  uses it only when neither ACPI nor the MP table maps the pin
  (below);
- the **command register**, including bus mastering on devices the
  firmware used to boot (recorded and restored at shutdown, above);
- firmware that keeps driving a device itself until told to stop:
  xHCI and EHCI controllers carry a "BIOS owned" semaphore, and their
  drivers request ownership and wait for the firmware to let go
  before touching the controller (`sys/dev/usb/xhci.c`,
  `sys/dev/pci/ehci_pci.c`).

### Interrupts

```c
pci_intr_handle_t *ihps;
int counts[PCI_INTR_TYPE_SIZE] = { [PCI_INTR_TYPE_MSI] = 1, ... };
error = pci_intr_alloc(pa, &ihps, counts, PCI_INTR_TYPE_MSI);
sc->sc_ih = pci_intr_establish_xname(pa->pa_pc, ihps[0], IPL_VM,
    handler, sc, device_xname(self));
...
pci_intr_disestablish(pa->pa_pc, sc->sc_ih);
pci_intr_release(pa->pa_pc, ihps, 1);
```

`pci_intr_alloc()` picks MSI-X, MSI or INTx, best first, up to the
type given (pci_msi(9)).  The handler runs in hard interrupt context
at the given IPL (see [Execution contexts and deferred work](Execution-contexts-and-deferred-work#execution-contexts)).

### Message-signalled interrupts, step by step

1. **Allocation.**  `pci_intr_alloc(pa, &ihps, counts, max_type)`
   (`sys/arch/x86/pci/pci_intr_machdep.c`) tries MSI-X with
   `counts[PCI_INTR_TYPE_MSIX]` vectors (−1 means as many as the
   function has), then MSI, then INTx, starting at `max_type`, each
   time asking for the exact count; `counts[]` comes back with what was
   given, and `pci_intr_type()` says which kind.  Each
   `pci_intr_handle_t` names the function's MSI "pic" and the vector's
   index in it.
2. **The function's pic.**  The first allocation builds a pic for the
   function (`msipic_construct_msi_pic()` or
   `msipic_construct_msix_pic()`, `sys/arch/x86/pci/msipic.c`).  For
   MSI-X it finds the vector table through the capability (which BAR,
   at which offset) and maps it with `pci_mapreg_submap()`, never
   prefetchable, since the table is registers.  An interrupt source is
   reserved per vector.
3. **Establishing.**  `pci_intr_establish_xname()` picks a CPU,
   allocates an IDT vector on it, and has the pic **route** the vector
   there.  For MSI-X, `msix_addroute()` turns MSI-X off in the
   capability, writes the table entry (address: the local APIC message
   base with the CPU's APIC ID as destination; upper address 0; data:
   the IDT vector, edge-triggered, fixed delivery), clears the entry's
   mask bit and turns MSI-X on again.  For MSI, `msi_addroute()` writes
   the address and data registers of the capability itself and sets its
   enable bit.
4. **Delivery.**  To interrupt, the function writes the data to the
   address; the local APIC of that CPU raises the IDT vector, and the
   vector's stub runs the handler at its IPL.  The interrupt is
   edge-triggered and the vector belongs to this source alone, so
   nothing is shared and no status register has to be polled to find
   the source.
5. **Masking.**  An MSI-X vector has its own mask bit in its table
   entry (`msix_hwmask()`); MSI is masked by clearing the capability's
   enable bit, for the whole function (`msi_hwmask()`).
6. **Teardown.**  The driver stops the device from interrupting, calls
   `pci_intr_disestablish()` for each vector, then
   `pci_intr_release(pc, ihps, count)`, which frees the sources and
   the pic.

```mermaid
sequenceDiagram
  %% level: 3. Parent: from a device interrupt to a soft interrupt (Interrupts, traps and soft interrupts). Children: none.
  %% code: sys/arch/x86/pci/pci_intr_machdep.c pci_intr_alloc, pci_intr_establish_xname; sys/arch/x86/pci/pci_msi_machdep.c pci_msix_alloc_exact; sys/arch/x86/pci/msipic.c msipic_construct_msix_pic, msix_addroute, msix_hwmask; sys/arch/x86/x86/intr.c intr_establish_xname, idt_vec_alloc, interrupt_distribute
  participant DRV as driver attach
  participant K as kernel, x86 MSI code
  participant F as PCI function
  participant C as CPU, local APIC
  DRV->>K: pci_intr_alloc(), MSI-X first, exact count
  K->>F: read the MSI-X capability, map the vector table from its BAR
  K-->>DRV: handles: pic and table index per vector
  DRV->>K: pci_intr_setattr(MPSAFE), pci_intr_establish_xname()
  K->>K: choose a CPU, idt_vec_alloc() on it
  K->>F: MSI-X off, table entry: APIC address and vector, unmask, MSI-X on
  F->>C: memory write of the data to the address
  C->>K: IDT vector, stub runs the handler at its IPL
  DRV->>K: interrupt_distribute() to another CPU
  K->>F: new vector on the new CPU, entry rewritten
```

*Level 3 ([diagrams](Diagrams)).  Who writes what where before an MSI-X
interrupt arrives, and what moving it to another CPU changes?*  The
kernel owns the table entry: it is written with MSI-X off, and moving
the interrupt means a new vector on the new CPU and a new entry, not a
change on the device's side.

**The kernel lock.**  A handler established at `IPL_VM` runs under the
kernel lock (`intr_biglock_wrapper()`, `sys/arch/x86/x86/intr.c`)
unless it was marked MP-safe before it was established:
`pci_intr_setattr(pc, &ih, PCI_INTR_MPSAFE, true)`.

**Which CPU.**  `interrupt_distribute(ih, kcpuset, NULL)` moves a
vector to another CPU: a vector is allocated there and the pic routes
again.  Drivers with a vector per queue spread them this way (nvme(4),
ixg(4)), and intrctl(8) moves one from userland (`intrctl list`,
`intrctl affinity`).

**arm64.**  With a GICv3, the MSI address is the ITS's
`GITS_TRANSLATER` register and the data an event number.  The ITS
translates the pair (device ID, which is the function's PCI requester
ID, and event ID) into an LPI, set up with its `MAPD` and `MAPTI`
commands and aimed at a CPU through a collection
(`sys/arch/arm/cortex/gicv3_its.c`).  The driver's calls are the same.

**FreeBSD** names a function's vectors as interrupt resources: after
`pci_alloc_msix(dev, &count)` the driver allocates `SYS_RES_IRQ`
resources with IDs 1 to `count` and calls `bus_setup_intr()`, which
takes two functions, a filter that runs in interrupt context and a
handler that runs in an interrupt thread
(`sys/dev/pci/pci.c`, `sys/sys/bus.h`).  NetBSD's handler runs in
interrupt context only, and a driver that needs a thread schedules a
soft interrupt or a work queue itself
([Execution contexts and deferred work](Execution-contexts-and-deferred-work#execution-contexts)).

### INTx on x86: from a pin to a vector

A function without MSI interrupts through its pin, A to D
(`pa_intrpin`).  On x86 `pci_intr_map()`
(`sys/arch/x86/pci/pci_intr_machdep.c`) turns the pin into an input of
an I/O APIC:

1. **The firmware's table.**  ACPI's `_PRT` objects, read at boot into
   per-bus mapping tables (`sys/arch/x86/x86/mpacpi.c`; the older MP
   table in `mpbios.c`), say which I/O APIC input serves each (bus,
   device, pin).  Where an entry names a PCI **link device** instead of
   a fixed input, the link is routed through ACPI then
   (`acpi_pci_link_route_interrupt()`).
2. **Bridges.**  For a bus without its own entries,
   `intr_find_mpmapping()` (`sys/arch/x86/x86/mp.c`) steps up through
   the bridge: behind a bridge, pin *p* of device *d* arrives at the
   bridge as pin (*p* + *d*) mod 4 (`PPB_INTERRUPT_SWIZZLE()`), and
   the lookup is repeated on the bridge's bus with the bridge's device
   number, until a table answers.
3. **The legacy fallback.**  With no table entry, the interrupt line
   register gives an ISA IRQ, looked up in the ISA bus's mapping (or
   used on the i8259 when there is no I/O APIC).

`pci_intr_establish_xname()` then establishes the handler as
**level-triggered** (`IST_LEVEL`): the kernel takes a slot and an IDT
vector on a CPU (below), adds the handler to the source's chain, and
programs the I/O APIC's redirection entry for the pin: the vector, the
destination CPU's APIC ID, fixed delivery, level-triggered and, by the
PCI default, active low (`apic_set_redir()`,
`sys/arch/x86/x86/ioapic.c`).  Several functions may share one input:
their handlers are on one chain, each checks its own device and returns
whether it interrupted, and the input stays asserted until every
device on it has been served.

```mermaid
flowchart TD
  %% level: 3. Parent: from a device interrupt to a soft interrupt (Interrupts, traps and soft interrupts). Children: none.
  %% code: sys/arch/x86/pci/pci_intr_machdep.c pci_intr_map, pci_intr_establish_xname; sys/arch/x86/x86/mp.c intr_find_mpmapping, intr_scan_bus; sys/arch/x86/x86/mpacpi.c mpacpi_findintr_linkdev; sys/arch/x86/x86/intr.c intr_allocate_slot, intr_establish_xname; sys/arch/x86/x86/ioapic.c apic_set_redir
  pin["function's pin A-D"] --> look{"entry for bus, device, pin<br/>in the firmware's table?"}
  look -- "no, bus behind a bridge" --> swz["pin swizzled by device number,<br/>look again on the bridge's bus"]
  swz --> look
  look -- "yes, a link device" --> link["ACPI routes the link"]
  look -- "yes" --> io["I/O APIC input"]
  link --> io
  look -- "no table at all" --> line["interrupt line register:<br/>ISA IRQ"]
  line --> io
  io --> slot["slot and IDT vector on a CPU"]
  slot --> redir["redirection entry: vector, CPU,<br/>level-triggered, active low"]
  redir --> chain["the CPU's vector: stub,<br/>handlers on the chain"]
```

*Level 3 ([diagrams](Diagrams)).  Which tables decide where a PCI
function's INTx pin interrupts on x86?*  The firmware's routing table
decides; bridges are stepped through by the swizzle; the line register
counts only when there is no table.

### Vectors and slots on x86

Each CPU has an array of interrupt **slots** (`ci_isources[]`, 56 of
them), some reserved for the local APIC timer, IPIs and soft
interrupts; a device source takes a free one.  With `PCPU_IDT` (in
amd64's GENERIC) each CPU also has its own IDT, so a vector number is
allocated per CPU and the same number can serve different sources on
different CPUs.  `idt_vec_alloc()` takes the lowest free vector from
the handler's IPL times 16 up to `0xef`: the local APIC ranks a vector
by its upper four bits, so a source never ranks below its IPL in the
APIC's eyes.  The local APIC timer (`0xc0`) and the IPI and TLB
shootdown vectors (`0xe0`, `0xe1`) are fixed.  Masking by IPL is still
done in software, by the slot's bit in `ci_ipending`
([Interrupts](Interrupts-traps-and-soft-interrupts#device-interrupts)).

### Where interrupts go, and moving them

**Placement.**  A new I/O APIC, MSI or MSI-X source is put on the boot
CPU, or on the first unshielded CPU with a free slot when the boot
CPU's slots are full (`intr_allocate_slot()`); a source that already
exists for the same pin keeps its CPU, and a new handler joins its
chain.  Spreading is therefore explicit: drivers with a vector per
queue move each vector with `interrupt_distribute()`, and the
administrator moves any source with intrctl(8).

**Moving one source** (`intr_set_affinity()`, behind
`interrupt_distribute()` and `intrctl affinity -c cpu -i intrid`):

1. a free slot and a new vector are allocated on the target CPU;
2. the source is masked at its controller, and the kernel waits until
   it is no longer pending on the old CPU;
3. a cross-call to the old CPU removes the slot and frees the old
   vector; the controller's old route is removed (`pic_delroute`);
4. a cross-call to the new CPU installs the stub in the new vector; the
   controller is routed there (`pic_addroute`: a new redirection entry
   for an I/O APIC, a new address and data for MSI and MSI-X);
5. the source is unmasked on the new CPU, and its event counter moves
   with it.

**Shielding a CPU.**  `intrctl nointr -c cpu` marks a CPU as taking no
device interrupts (`SPCF_NOINTR`, `cpu_setintr()` in
`sys/kern/kern_cpu.c`); `intrctl intr` undoes it.  The boot CPU cannot
be shielded, and at least one CPU always stays unshielded.  Shielding
moves the CPU's I/O APIC sources one by one to the unshielded CPU with
the fewest handlers (`intr_redistribute()`, through cross-calls to both
CPUs and a 10 ms pause for the change to take hold); MSI and MSI-X
vectors on the CPU stay where they are until moved with
`intrctl affinity`.  No source can be moved onto a shielded CPU.
Spreading new sources and moving MSI and MSI-X vectors off a shielded
CPU are [Backlog](Backlog#netbsd-core-changes) row 168.

### DMA

The attach args' DMA tags are what the driver passes to bus_dma(9);
see [memory and DMA](Memory-and-DMA).

## Rules

1. A BAR is written, or sized with all ones, only while the function's
   decoding of that space is off; `pci_mapreg_info()` and
   `pci_mapreg_map()` do this, other code that touches BARs must too.
2. Register windows are mapped uncached; `BUS_SPACE_MAP_PREFETCHABLE`
   only for memory whose reads have no side effects, and the driver
   asks for it itself.
3. A write that must have reached the device before the next step is
   followed by a read from the device: writes are posted.
4. A handler that does not need the kernel lock is marked
   `PCI_INTR_MPSAFE` before it is established.
5. The device stops interrupting before its vectors are disestablished,
   and every vector is disestablished before `pci_intr_release()`.
6. An MSI-X table entry changes only while MSI-X is off or the entry is
   masked; the kernel's routing code does this, so drivers do not write
   the table themselves.
7. Bus mastering is turned on by the driver once its DMA memory is set
   up, and is needed for MSI and MSI-X as well as for DMA.
8. A handler on a shared INTx line checks its own device first and
   returns 0 when the interrupt was not its device's.

## Linux

The PCI core creates a `struct pci_dev` for every function, whether a
driver wants it or not, and registers its embedded `struct device`
(`pdev->dev`).  Drivers read its fields directly: `vendor`, `device`,
`subsystem_vendor`, `subsystem_device`, `revision`, `class`, `devfn`,
`bus`, and the resource table.

A driver is a `struct pci_driver`: a name, a table of
`struct pci_device_id` (vendor/device/class patterns with
driver-private data), `probe(pdev, id)`, `remove(pdev)`, `shutdown`,
and power-management ops; `module_pci_driver()` registers it.  In
`probe`, a driver typically:

1. enables the device (`pci_enable_device()`, or `pcim_enable_device()`
   to have it undone automatically);
2. claims and maps its BARs (`pci_request_regions()`, `pci_iomap()` or
   `pcim_iomap_regions()`; `pci_resource_start/len/flags()` describe
   them; `ioremap_wc()` for write-combined mappings);
3. turns on bus mastering (`pci_set_master()`) and sets its DMA mask
   (`dma_set_mask_and_coherent()`);
4. allocates interrupt vectors (`pci_alloc_irq_vectors()`), gets their
   numbers (`pci_irq_vector()`) and installs handlers
   (`request_irq()`);
5. stores its state with `pci_set_drvdata(pdev, priv)`.

Generic code that only has a `struct device` gets back to the PCI
device with `to_pci_dev(dev)` after checking `dev_is_pci(dev)`.

## aiBSD

The compat `struct pci_dev` (`<linux/pci.h>`) holds both worlds:

- **NetBSD state**: a copy of the attach args (`pd_pa`), the NetBSD
  device (`pd_dev`), the BARs found at attach (`pd_resources[]`:
  address, size, flags from `pci_mapreg_info()`, and the bus space
  mapping once mapped), saved config state, interrupt handles;
- **Linux fields** (`vendor`, `device`, `subsystem_*`, `revision`,
  `class`, `devfn`, `bus`), filled from the attach args;
- **a Linux `struct device dev`** whose `bsddev` is `pd_dev`.

Its life:

1. The driver's NetBSD attachment (`<driver>_pci.c`) calls
   `linux_pci_dev_init(pdev, self, parent, pa, kludges)`, which fills
   all of the above and **registers** the Linux device (named after the
   NetBSD one), as the Linux PCI core would have.
2. Linux code then uses the usual API on it: config access maps to
   `pci_conf_read/write`; `pci_resource_*` reads `pd_resources`;
   `pci_iomap()`/`pci_iomap_range()` map a **memory** BAR with
   `bus_space_map(BUS_SPACE_MAP_LINEAR | flags)` and return
   `bus_space_vaddr()`; drvdata lives
   in the Linux device, so `pci_get_drvdata(pdev)` and
   `dev_get_drvdata(&pdev->dev)` agree; `to_pci_dev()` is
   `container_of`; `dev_is_pci()` checks the device's bus type.
   **I/O-port BARs.**  On x86, port space is reached only with
   `in`/`out` instructions, so there is no address to hand back.
   Linux's answer (`lib/iomap.c`) is a cookie: a small number no
   kernel address can be, which `ioread8()`/`iowrite8()` and friends
   recognize and turn into port accesses; anything else they treat as
   memory.  aiBSD does the same: an I/O BAR is mapped with
   `bus_space_map()` on the I/O tag, recorded in a slot, and returned
   as `LINUX_PIO_BASE + slot * LINUX_PIO_SPAN` (below 1 MiB);
   `linux_pio_read`/`_write` turn the cookie back into a tag, handle
   and offset.  Every mapping is kept on the device (`pd_iomaps`), so
   `pci_iounmap()` and teardown unmap exactly what was mapped.
   `pcim_iomap_region()` is the managed variant (unmapped at detach).
3. The detach routine calls `linux_pci_dev_destroy(pdev)`: managed
   resources are released (newest first) and the Linux device
   unregistered, then mappings undone.

Where it differs from Linux:

- **Interrupts** are not installed by Linux code: there is no
  `request_irq()`.  NetBSD glue (`drm2/pci/drm_pci.c`) allocates and
  establishes them with `pci_intr_alloc()`/`pci_intr_establish_xname()`
  at `IPL_DRM` (= `IPL_VM`) and calls the driver's Linux handler.
- **Bridges**: Linux code walks up to the upstream bridge (link speed,
  ASPM).  `pci_get_domain_bus_and_slot()` and parent devices are faked
  from `pci(4)`/`ppb(4)` softcs ("grovels pci(4) and ppb(4)
  internals"), enough for config-space reads.
- **Devices met by a search have no NetBSD device.**  Linux code
  looks for other PCI functions with `pci_get_class()`,
  `pci_get_device()` and the like (amdgpu looks for other display
  devices before deciding how to use ACPI).  Each match is a transient
  `pci_dev` built from `pci(4)`'s view of the function, with no
  autoconf `device_t` (`pd_dev` is NULL), because nothing attached it.
  Such a `pci_dev` is not registered as a Linux device, messages about
  it name its bus location instead of a device, and `pci_dev_put()`
  frees it without unregistering.  Code that takes a `pci_dev` must
  not assume a `device_t` behind it.
- **No driver core**: the ID table is used by the NetBSD `match`
  routine; `probe` is called (or its pieces are) by the attachment.

## Try it

- `pcictl pci0 list -n` lists functions and IDs; `pcictl pci0 dump -b
  B -d D -f F` shows config space, decoded, with the BARs and the MSI
  and MSI-X capabilities.
- `intrctl list` shows each interrupt source, MSI and MSI-X vectors
  by name, with counts per CPU; `vmstat -i` the totals.
- In a driver's `_pci.c`, follow `linux_pci_dev_init()` into
  `linux_pci.c` and find where each Linux field comes from.

## Further reading

pci(4), ppb(4), pcictl(8), intrctl(8), pci(9), pci_intr(9),
pci_msi(9), bus_space(9); `sys/arch/x86/pci/msipic.c`,
`pci_msi_machdep.c`, `pci_intr_machdep.c`; `sys/dev/pci/pcivar.h`, `pci_map.c`, `pci.c`;
`sys/external/bsd/drm2/linux/linux_pci.c`, `drm2/pci/drm_pci.c`.
