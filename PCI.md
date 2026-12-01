# PCI

*Part III of the [system development guide](Home).*

Nearly every GPU is a PCI (Express) device.  This chapter shows how a
PCI device is found, configured and talked to on NetBSD and on Linux,
and how a Linux driver's `struct pci_dev` is built on NetBSD.  Read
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
at the given IPL (see [kernel basics](Kernel-programming-basics#execution-contexts)).

### DMA

The attach args' DMA tags are what the driver passes to bus_dma(9);
see [memory and DMA](Memory-and-DMA).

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
   `pci_iomap()` maps a **memory** BAR with
   `bus_space_map(BUS_SPACE_MAP_LINEAR | flags)` and returns
   `bus_space_vaddr()` (I/O-port BARs are not mapped); drvdata lives
   in the Linux device, so `pci_get_drvdata(pdev)` and
   `dev_get_drvdata(&pdev->dev)` agree; `to_pci_dev()` is
   `container_of`; `dev_is_pci()` checks the device's bus type.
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
- **No driver core**: the ID table is used by the NetBSD `match`
  routine; `probe` is called (or its pieces are) by the attachment.

## Try it

- `pcictl pci0 list -n` lists functions and IDs; `pcictl pci0 dump -b
  B -d D -f F` shows config space.
- In a driver's `_pci.c`, follow `linux_pci_dev_init()` into
  `linux_pci.c` and find where each Linux field comes from.

## Further reading

pci(4), ppb(4), pcictl(8), pci(9), pci_intr(9), pci_msi(9),
bus_space(9); `sys/dev/pci/pcivar.h`, `pci_map.c`, `pci.c`;
`sys/external/bsd/drm2/linux/linux_pci.c`, `drm2/pci/drm_pci.c`.
