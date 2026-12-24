*Part B7, chapter 5 (The kernel: devices) · previous: [Device tree and ACPI](Device-tree-and-ACPI) · [contents](Home) · next: [The console](Console-and-display)*

# Firmware

Modern GPUs run several microcontrollers (for power management,
display, video decoding, security) whose programs the driver must load
at attach: **firmware** files, shipped separately from the driver and
usually under the vendor's own licence.  This chapter covers how
drivers get them on NetBSD and on Linux, and how Linux drivers' calls
are served on aiBSD.

## NetBSD: firmload(9)

```c
firmware_handle_t fh;
error = firmware_open("amdgpu", "navi10_sos.bin", &fh);
size = firmware_get_size(fh);
buf = firmware_malloc(size);
error = firmware_read(fh, 0, buf, size);
firmware_close(fh);
...
firmware_free(buf, size);
```

- Files are looked up as `<path>/<driver>/<name>` for each directory
  in the `hw.firmware.path` sysctl, by default `/libdata/firmware` and
  `/usr/libdata/firmware`.  The driver name is the first argument, so
  each driver has its own directory.
- Reading files needs the root file system, so a driver that needs
  firmware at attach defers that part with `config_mountroot()` (see
  [devices](Devices-and-drivers#how-a-device-appears)).  Firmware for devices
  needed before root is mounted must be built into the kernel or the
  driver must cope without it.
- `firmware_malloc()`/`firmware_free()` allocate the buffer; reading
  is in one or more `firmware_read()` calls at given offsets.

### Compressed images

In each directory of the path, `firmware_open()` tries `name` and,
if that is missing, `name.xz`, before moving to the next directory, as
Linux's loader does.  An uncompressed file therefore overrides a
compressed one next to it, which is how a developer tries a new image
without touching the installed set.

A plain file is read in place: the handle keeps the vnode and each
`firmware_read()` reads from it.  An `.xz` file is decompressed whole
at open, and the handle serves reads from memory; drivers see the same
size and bytes either way.  Decompression uses **XZ Embedded**
(`sys/external/bsd/xz-embedded`, 0BSD, the decoder Linux carries as
`lib/xz`), built as the attribute `xz_dec`, which firmload depends on:

- The uncompressed size is known before decoding: an xz stream ends
  with a 12-byte footer (magic `YZ`) giving the size of the **index**
  just before it, and the index lists every block's compressed and
  uncompressed size.  firmload sums them (`firmware_xz_size()`), caps
  the total (256 MiB), and allocates exactly that.
- XZ Embedded runs in **single-call mode** (`XZ_SINGLE`): input and
  output are whole buffers, and LZMA2's dictionary (the window of
  recent output that back-references copy from) is the output buffer
  itself.  Decoding needs no memory beyond the image, whatever
  dictionary size the file was compressed with; that is why the build
  can use the strongest settings (`xz -9e`).
- The decoder checks the index against the data and the integrity
  check (CRC32 or CRC64) of each block, so a truncated or corrupt file
  fails at open with `EFTYPE`, not later inside the driver.
- XZ Embedded is built in its portable configuration
  (`include/xz_config.h`): NetBSD's kernel does not define
  `__KERNEL__`, and the header supplies what the decoder expects
  (`__always_inline` with the `inline` keyword, among others).  Rump
  kernels build the same files into `librumpvfs`, so firmload behaves
  identically there.

## Linux: the firmware loader

```c
const struct firmware *fw;
err = request_firmware(&fw, "amdgpu/navi10_sos.bin", adev->dev);
/* fw->data, fw->size */
release_firmware(fw);
```

- Names are paths relative to `/lib/firmware`, and include the
  driver's directory themselves (`amdgpu/...`, `i915/...`).
- The device argument is used for messages and for the device the
  request is made for (user-space fallback loading, which is mostly
  disabled today).
- Variants: `request_firmware_direct()` (no fallback, no warning),
  `firmware_request_nowarn()` (no warning if missing — drivers probe
  for optional files this way), `request_firmware_nowait()` (load in
  the background and call a callback), `request_firmware_into_buf()`.
- Firmware can also be built into the kernel image.

## aiBSD

`linux_firmware.c` implements the Linux calls on firmload(9):

- The **driver directory** is the NetBSD driver name of the device's
  NetBSD counterpart: `device_cfdriver(linux_device_bsddev(dev))->
  cd_name`.  (`linux_device_bsddev()` walks up the Linux device's
  parents to the nearest one that stands for a NetBSD device — see
  [devices](Devices-and-drivers#two-structures-named-struct-device).)
- If the Linux name starts with that directory (`amdgpu/foo.bin` for
  driver `amdgpu`), the prefix is stripped, so the file is found at
  `/libdata/firmware/amdgpu/foo.bin` as NetBSD expects.  Names under
  another directory are looked for under the driver's (a possible
  source of collisions, noted in the code).
- `request_firmware()` reads the whole file into a `firmware_malloc()`
  buffer; `release_firmware()` frees it.  NetBSD errnos are negated.
- `request_firmware_direct()` and `firmware_request_nowarn()` are the
  same call (NetBSD prints nothing when a file is missing).
- `request_firmware_nowait()` queues the load on a workqueue and calls
  the callback with the firmware or NULL, holding a reference to the
  module meanwhile.

Driver names that differ between the systems matter here: a NetBSD
attachment named differently from the Linux driver directory (as
`i915drmkms` is from `i915`) needs its firmware installed under the
NetBSD name, or a mapping.  No i915 firmware is installed (the `gpufw`
set has `amdgpu`, `radeon` and `nouveau`); Intel's display (DMC)
firmware, and GuC/HuC for newer GPUs, come with the i915 port.

## Where GPU firmware comes from

GPU vendors publish their firmware in Linux's **linux-firmware**
repository, with a `WHENCE` file that lists every file, its licence,
and **links**: alternative names under which a file is also loaded
(one image serving several chips, or a directory renamed).  The tree
uses it directly:

- **The source** is a git submodule at `external/linux-firmware/dist`,
  pinned at a commit and fetched shallow
  (`git submodule update --init external/linux-firmware/dist`).
  `FIRMWARESRCDIR` (`bsd.own.mk`) names it and can point at any other
  checkout.  No firmware binaries live in the source tree's own
  history; updating firmware is moving the submodule.
- **What a driver can load** is declared by the driver.  Linux drivers
  name every file they may request with `MODULE_FIRMWARE("amdgpu/...")`.
  Linux records these in the module's `.modinfo`; here the macro
  (`drm2/include/linux/module.h`) puts each name, NUL-terminated, into
  an ELF section `linux_firmware` of the object, and the linker
  concatenates the sections of a module's objects.  Reading the list
  back from the **built** module (`objcopy -O binary -j
  linux_firmware`) gives the names after every macro and `#ifdef
  CONFIG_*` has been evaluated, which no search of the sources can do
  (nouveau composes GSP image names from version macros; features
  configured off drop their files).
- **`external/linux-firmware/firmware.sh`** turns that into what the
  build installs, per driver directory (`amdgpu`, `radeon`,
  `nouveau`):

  | Command | Reads | Writes |
  |---|---|---|
  | `lists MODOBJDIR...` | each built `<driver>.kmod`'s `linux_firmware` section, for every architecture given | `<driver>/DECLARED`, sorted and unique |
  | `resolve [LINUXFW]` | `DECLARED`, linux-firmware and its `WHENCE` links (which may name directories), minus the patterns in `<driver>/EXCLUDE` | `<driver>/FIRMWARE`: a file per line, or `name target relative-target` for a link; names linux-firmware lacks go to `<driver>/MISSING` |
  | `sets` | `FIRMWARE` | the `gpufw` set list and the mtree specification (`etc/mtree/NetBSD.dist.base`); entries no longer installed are marked obsolete, so upgrades remove them |

  `EXCLUDE` drops files a driver declares but this build never
  loads (nouveau declares two GSP firmware generations and uses one).
  `MISSING` lists names a driver asks for that the pinned
  linux-firmware does not have: chips the driver supports before their
  firmware is published, or names it only tries.  Run `lists` after a
  driver update, `resolve` and `sets` after that or after moving the
  submodule; the three outputs are committed, so a normal build reads
  only `FIRMWARE`.
- **The build** (`external/linux-firmware/firmware.mk`, one directory
  per driver) installs each listed file under
  `/libdata/firmware/<driver>/` compressed (`xz -9e -T1
  --check=crc32`: one thread, so every build host produces the same
  bytes), each link as a symbolic link to the compressed target, and
  the vendor's licence file.  The driver prefix of the Linux name is
  dropped (`amdgpu/navi10_sos.bin` becomes
  `/libdata/firmware/amdgpu/navi10_sos.bin.xz`), which is where
  `linux_firmware.c` and firmload look.

**Sets.**  The binary set is still `gpufw`, so the installer handles
it as before; its entries carry the build flags `amdgpufirmware`,
`radeonfirmware`, `nouveaufirmware`.  The source sets leave the
submodule (gigabytes) out of `src.tgz` and put the files the build
installs, with `WHENCE` and the licences, into **`firmwaresrc.tgz`**
(`distrib/sets/makesrctars`).

**Building without the submodule.**  A plain checkout without
submodules must still build.  When `FIRMWARESRCDIR` has no `WHENCE`,
`MKAMDGPUFIRMWARE`, `MKRADEONFIRMWARE` and `MKNOUVEAUFIRMWARE` default
to `no` (unless set explicitly), the set lists follow, and
`external/linux-firmware` prints how to fetch it.  Setting an option
to `yes` without the source is an error.  A **release** must not ship
without GPU firmware by accident, though: an installed system whose
`gpufw` lacks amdgpu's files has a driver that fails on users'
machines.  So when the options are off only because the source is
missing on a port that ships firmware by default, `bsd.own.mk` sets
`FIRMWARE_MISSING`, and `maketars` stops (`check_FIRMWARE` in
`distrib/sets/Makefile`) with the two ways out: fetch the submodule,
or set the options to `no` explicitly.

**Compatibility with stock NetBSD.**  An aiBSD kernel reads NetBSD's
`gpufw` set, whose files are uncompressed: firmload finds `name` before
trying `name.xz`.  A stock NetBSD kernel does not read aiBSD's set,
whose files exist only as `name.xz`: its firmload has no xz support.
Installing an aiBSD system from NetBSD's sets keeps working; mixing a
NetBSD kernel with aiBSD's firmware does not.

## Bluetooth patch files: btattach and Broadcom UART controllers

Broadcom and Cypress Bluetooth controllers on a UART (btattach(8)'s
`bcm43xx` types, the controllers on Raspberry Pi boards among them)
run from ROM until a **patch file** is loaded into their RAM.  A
patch file (`.hcd`) is a run of HCI commands: vendor "write RAM"
commands carrying the code, ending with "launch RAM".  btattach
resets the controller and reads its name (below), then loads the
patch:

- **Speed first.**  It asks the controller for the operating speed.
  If the controller accepts, the patch goes over at that speed; if it
  refuses, at the initial speed, which only makes the download slower.
  When a speed change goes wrong, btattach finds the speed the
  controller answers at by trying a reset at each.
- **Download.**  The download-mode command (the minidriver), then the
  file's commands one by one.
- **Restart.**  Launching the patch restarts the controller at its
  initial speed, so the host goes back to that speed, resets the
  controller and sets the operating speed again before it hands the
  line to the Bluetooth stack.
- **Clock.**  The command selecting the UART's 48 MHz clock (`0xfc45`)
  goes with a speed change only from 3 Mbaud up.  Below that the
  default 24 MHz clock serves, and some controllers (BCM4345C5) refuse
  the command.

Each command waits at most a second for its Command Complete
(`bcm43xx_cmd` returns the status, or -1 for silence).  A refused
reset, answered with a failure status, draws only a warning: the
controller is alive.  btattach gives up on silence; on a patch-file
command refused or unanswered, which leaves a half-patched
controller; and on a refused final speed, since the host would
otherwise switch alone and leave a dead link.  The files are in
`/usr/libdata/firmware/bcm43xx`, found through `hw.firmware.path` as
the kernel's firmload(9) finds its own.

**Naming.**  The scheme is Raspberry Pi's bluez-firmware:
`<chip>.<hw.model>.hcd` for one board, else `<chip>.hcd`.  `<chip>`
is the name the controller reports (HCI Read Local Name, such as
`BCM4345C5`); `hw.model` is the board's device-tree compatible string,
such as `raspberrypi,400`.  bwfm(4) picks its Wi-Fi NVRAM files the
same way, `<base>.<hw.model>.txt` before `<base>.txt`.  The installed
per-board names are symbolic links to the chip files
(`external/broadcom/bcm43xx/Makefile`).

**Powering the controller.**  A Broadcom controller samples its CTS
input, the host's RTS, while it powers up.  Asserted, it starts in
autobaud (download) mode: until a patch is loaded it answers only HCI
Reset and the download commands (`0xfc2e`, the minidriver; `0xfc4c`,
write RAM; `0xfc4e`, launch) and stays silent on everything else, Read
Local Name and Read Local Version included.  The kernel therefore
powers the controllers it finds in the device tree, as children of
their UART (such as `brcm,bcm43438-bt` with `shutdown-gpios`), each
time the tty is first opened, in the order the controllers' datasheets
give: RTS deasserted, supplies, clocks, power and reset lines brought
up, a pause while the chip samples its straps, then RTS asserted
(`sys/dev/fdt/fdt_serdev.c`, called from
`sys/arch/arm/fdt/plcom_fdt.c`).  The controller signals that it is
ready by asserting its own RTS, the host's CTS, which the kernel polls
([Bluetooth over a serial line](Bluetooth-over-a-serial-line#chips-behind-a-serial-port-and-their-power)).
Powered this way it answers ordinary HCI commands before any patch,
and reports its name, so btattach finds the file by name alone.

**A controller that reports no name.**  One that something else
powered up in autobaud mode stays silent on Read Local Name; btattach
waits at most 2 seconds for it.  Then the chip name comes from
`-n <name>`; without `-n`, the file is the board's only
`*.<hw.model>.hcd`.  A board sold with either of two controllers has
one file per controller, so in that case it needs `-n`: the Compute
Module 4 (BCM4345C0 or BCM4345C5) and the Zero 2 W (BCM43430B0 or
SYN43430A1).  btattach says so rather than guess.

**What is shipped** (under Cypress's licence):

| File | Boards |
|---|---|
| `BCM43430A1.hcd` | Pi 3 Model B, Zero W |
| `BCM43430B0.hcd` | Zero 2 W (B0 controller), Zero 3 W |
| `BCM4343A2.hcd` | Compute Module 0 |
| `BCM4345C0.hcd` | Pi 3 Model A+ and B+, Pi 4, Compute Module 4 (C0 controller), Pi 5, Pi 500, Compute Module 5 |
| `BCM4345C5.hcd` | Pi 400, Compute Module 4 (C5 controller) |

Only the Pi 400 has run these paths on hardware.

**What is not shipped.**  The patch for the Synaptics SYN43430A1
controller, found on some Zero 2 W boards, comes under an end-user
tool licence that allows use only for configuring and testing
products, for a limited term; it is not redistributed.  On such a
board, download `SYN43430A1.hcd` from Raspberry Pi's bluez-firmware
repository (`github.com/RPi-Distro/bluez-firmware`, under
`debian/firmware/synaptics/`), install it as
`/usr/libdata/firmware/bcm43xx/BCM43430A1.raspberrypi,model-zero-2-w.hcd`.
Where a name must be given, these boards use `-n BCM43430A1`, and
Zero 2 W boards with the B0 controller `-n BCM43430B0`; the Zero 3 W
needs nothing extra.

## Firmware as a service: the Raspberry Pi's VideoCore

Not all firmware is a file a driver loads.  On the Raspberry Pi the
VideoCore GPU boots first and keeps running a firmware that owns part
of the hardware: some clocks, the power of on-board chips, a GPIO
expander, the HDMI hardware's clock.  The ARM side asks it through a
**mailbox** (`bcmmbox`, `sys/arch/arm/broadcom/bcm2835_mbox.c`) with
**property requests**: a buffer of tagged requests, each answered in
place (`rpi_property`, `sys/arch/evbarm/rpi/vcprop_subr.c`; tags in
`vcprop.h`).  Drivers for those pieces are therefore clients of the
firmware, and its rules become theirs:

- **Requests where nothing may sleep.**  Powering off and the GPIO
  lines behind the firmware ask from places that may not sleep or wait
  for a lock, with the IPL raised.  `bcmmbox_request` notices a raised
  IPL and then uses a buffer allocated at attach, the mailbox
  registers directly and a bounded wait; `bcmmbox_read` polls there
  too, deciding so before it takes the interrupt lock.
  `rpi_property` keeps small requests (up to 128 bytes) on the stack
  instead of allocating them.
- **Success is the buffer's code.**  Each tag has a response bit, but
  the firmware leaves it clear on requests it carries out without an
  answer (setting a GPIO line's configuration, stopping its display
  driver).  Only the buffer's code (`vcprop_buffer_success_p()`) says
  whether the request was processed; a request's own status, where it
  has one, is in its data, for the caller.
- **Order of attachment.**  `bcmmbox` attaches at pass 2, so the
  firmware's lines and clocks are there when the drivers asking for
  them attach.
- **GPIO lines** (`rpifwgpio`, compatible `raspberrypi,firmware-gpio`,
  in `rpi_fw.c`): an expander the VideoCore drives.  On the Pi 400 its
  lines switch the Bluetooth and Wi-Fi chips on, drive the power LED,
  the SD card's supply and signalling voltage, and the board's power.
  The firmware numbers them from 128; reads and read-modify-write
  updates are serialized.  Drivers that need these lines, such as the
  [chip power behind a serial port](Bluetooth-over-a-serial-line#chips-behind-a-serial-port-and-their-power),
  look them up late, because the expander attaches after the UARTs.
- **Clocks** (`rpifwclk`): `hw.rpifwclk0.<clock>.rate` is the rate last
  asked for and `.measured` the rate the firmware measures, both 64-bit
  (quad).  The
  firmware runs most clocks by its own rules, so the two differ (the
  3D core can read 250 MHz asked for and 550 MHz measured while it
  runs): compare measured with measured when comparing with other
  systems.  Enabling a firmware clock starts one that
  is stopped, at its minimum rate.  With no display connected at boot,
  the firmware leaves M2MC, the clock of both HDMI controllers' state
  machines, stopped; its rate then reads 0, and the controllers'
  registers hang the CPU when accessed.  M2MC's minimum, which the
  firmware does not report, is taken as 120 MHz; the display driver
  raises it for each mode.  The same controllers' hot-plug and CEC
  interrupts come through the BCM2711's always-on block, a Broadcom
  set-top-box second-level interrupt controller (`bcmstbintc`,
  `sys/arch/arm/broadcom/bcmstb_intc.c`, ported from OpenBSD's, ISC
  licence): 32 inputs behind one parent interrupt, every handler run
  at the parent's level (`IPL_VM`), those not MP-safe under the kernel
  lock.  The PWM clock is the firmware's too:
  cprman offers it, with its rate set, read and started through the
  property interface (`VCPROP_CLK_PWM`), and bcmpwm applies the device
  tree's `assigned-clock-rates` before it reads the rate.
- **Power off** (`gpiopoweroff`, `sys/dev/fdt/gpiopoweroff.c`, the
  generic `gpio-poweroff` binding): driving the line active cuts the
  board's power, with the binding's active, inactive and timeout
  delays.  It registers as a power controller, and the last one
  registered is asked first, so the line goes ahead of a watchdog's or
  the firmware's halt.  The Pi 400 powers off this way, through a line
  of the firmware's expander: a firmware request at raised IPL, which
  is why the mailbox needs the path above.
- **The 3D core's bus bridge** (BCM2711, the Pi 4 and 400): the
  firmware powers the V3D core and releases its reset, but leaves the
  core's asynchronous bus bridge closed, and while it is closed the
  core's registers read `0xdeadbeef`.  The bridge has one control
  register per side -- the core's and the bus's -- each with a
  clear-request and a clear-acknowledge bit, in the block the PM
  node's `reg-names` calls `rpivid_asb`.  `rpi_fw.c` opens it by
  clearing the request on the core's side, then on the bus's side,
  waiting for each acknowledgement, and closes it in the reverse
  order.  The core stays powered once it has been powered: "off" is
  the bridge closed and the core held in reset by the PM block's own
  reset bit for it (PM writes carry the block's password).  The
  register layouts follow Broadcom's BSD-licensed register description
  of the BCM2835 ([Backlog](Backlog#drivers): real power-down).
  The driver's power and reset requests reach this through the PM
  node's reset controller: off closes the bridge and then asserts the
  core's reset, on releases the reset and then opens the bridge.  That
  sequence holds up under a power cycle between every frame.  Two rules
  come with it: a reset between the driver's suspend and its resume is
  required, since the driver stops the core's bus master on suspend
  and relies on the reset to release it; and the bridge must never be
  closed without the reset (the next resume then brings the machine
  down).  The firmware accepts clock-state requests for the 3D clock,
  but they are not used: stopping the clock across the reset changes
  nothing.
  Device registers are best probed from inside the kernel, with a
  module using `bus_space`; `/dev/mem` maps them with device
  attributes ([Page tables](Page-tables-TLBs-and-memory-types#devmem-and-mapping-attributes)).
- **The xHCI's firmware** on the Pi 4 and 400: the VL805 USB 3
  controller sits behind the PCIe controller, and the VideoCore loads
  its firmware when told the controller was reset; `bcm2838pcie`
  reports a failure of that request instead of ignoring it.

## ACPI tables through /dev/acpi

`acpi_read()` (`sys/dev/acpi/acpi_dev.c`) serves a read of `/dev/acpi`
only at an address `acpi_find_table()` knows: the RSDP, the XSDT or
RSDT, a table in ACPICA's root table list, the TCPA log, and any table
the XSDT or RSDT lists (`acpi_find_table_listed` walks the entries and
reads each table's header for its length).  The last case is needed
because ACPICA silently leaves out a table whose length and contents
equal one already installed (`AcpiTbVerifyTempTable` →
`AcpiTbCheckDuplication` returns `AE_CTRL_TERMINATE`), so the
firmware's list can name tables the kernel's list lacks; acpidump(8)
walks the firmware's list, and without the walk it would get `EIO` on
such a table and stop with "can't read table" for the whole machine.
XSDT entries are 8 bytes after a 36-byte header, so they are unaligned
and read with `memcpy`.

## TPMs: two register interfaces, one driver

A TPM 2.0 is announced in ACPI by a `MSFT0101` node and the `TPM2`
table, whose start method says how commands reach it:

- **TIS** (the FIFO interface, start method "memory mapped"): the
  command is fed through a data register byte by byte, as discrete TPMs
  and most virtual ones do.  The node's `_CRS` gives the registers.
- **CRB** (command response buffer): the table gives a **control
  area**, which names a command buffer and a response buffer (often the
  same memory); the command is copied in whole, started, and the
  response read back whole.  Firmware TPMs and TPMs inside the processor
  use it (AMD's firmware TPM, Intel PTT).  How a command is started
  varies: the control area's start register alone; that plus an ACPI
  method (`_DSM`) the firmware runs, which on x86 traps to system
  management mode; both announced together; or Pluton's mailbox of two
  registers.

`tpm(4)` (`sys/dev/ic/tpm.c`) drives both.  The CRB part,
`sys/dev/acpi/tpm_crb.c`, is derived from FreeBSD's driver and fits
the driver's interface table: a write to `/dev/tpm` collects the
command and runs it, a read returns the response.  Points that follow
from the hardware:

- **The buffers are mapped through ACPI** (`AcpiOsMapMemory`), not a
  bus space of the driver's own: firmware may place them in memory the
  kernel has already set aside as ACPI's.  A buffer inside the node's
  own register resource uses that mapping; one that straddles its edge
  means the tables are wrong, and the attach fails.
- **Idle and ready states**: with the ACPI start methods, firmware
  often does not acknowledge state requests, and the references
  disagree or say nothing.  The device is asked once at attach whether
  it has the states, and the answer is believed from then on.
- **One response at a time.**  A flag (`sc_userpending`) keeps the
  entropy worker from running a command of its own between a
  program's write and its read, which would lose the one buffered
  response.
- **Not an entropy source** on AMD processors, whose firmware TPM can
  hold up every CPU for the length of a command (AMD advisory
  PA-410), nor with the ACPI start methods, whose commands run in
  system management mode, where every CPU waits as well.  Random
  numbers are asked for all the time; a stall of every CPU for each
  is too high a price.  `/dev/tpm` still serves them.
- **Suspend and resume**, for every TPM 2.0: the suspend handler takes
  the driver's lock and sends `TPM2_Shutdown(STATE)`, so the TPM saves
  its state (a response with a short header is an error); a response
  nobody has read yet is lost to it.  On resume the firmware normally
  starts the TPM again with `TPM2_Startup(STATE)`; the driver sends it
  too, and `TPM_RC_INITIALIZE` means the firmware already did.

Random numbers, a capability query through `/dev/tpm`, and suspend
have run on an AMD firmware TPM (CRB with ACPI start) and an Intel
PTT.  Start methods neither of them uses, and the changed suspend and
resume path with a TIS TPM, have not run ([Backlog](Backlog#drivers)).

## Try it

- `sysctl hw.firmware.path`; list `/libdata/firmware/amdgpu`.
- `objcopy -O binary -j linux_firmware amdgpu.kmod /dev/stdout | tr '\0' '\n'`
  lists the firmware a module declares.
- `xz -l /libdata/firmware/amdgpu/<file>.xz` shows the sizes the index
  records, which firmload reads before decoding.
- With a driver attached, watch for missing-firmware errors with
  `dmesg | grep -i firmware`.

## Further reading

firmload(9), `sys/dev/firmload.c`;
`sys/external/bsd/xz-embedded/` (`dist/linux/lib/xz`, `include/xz_config.h`,
`conf/files.xz_dec`);
`sys/external/bsd/drm2/linux/linux_firmware.c`;
`sys/external/bsd/drm2/include/linux/module.h` (`MODULE_FIRMWARE`);
`external/linux-firmware/` (`firmware.sh`, `firmware.mk`,
`<driver>/{DECLARED,FIRMWARE,MISSING,EXCLUDE}`);
`share/mk/bsd.own.mk` (`FIRMWARESRCDIR`, `MK*FIRMWARE`,
`FIRMWARE_MISSING`); `distrib/sets/Makefile` (`check_FIRMWARE`),
`distrib/sets/makesrctars` (`firmwaresrc.tgz`);
`distrib/sets/lists/gpufw/mi`;
btattach(8) (FIRMWARE), `usr.sbin/btattach/init_bcm43xx.c`,
`sys/dev/fdt/fdt_serdev.c`, `sys/arch/arm/fdt/plcom_fdt.c`,
`usr.sbin/btattach/firmload.c`, `external/broadcom/bcm43xx/Makefile`.
