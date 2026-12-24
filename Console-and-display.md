*Part B7, chapter 6 (The kernel: devices) · previous: [Firmware](Firmware) · [contents](Home) · next: [Terminals and pseudo-terminals](Terminals-and-pseudo-terminals)*

# The console: wscons, vcons, genfb and DRM

What puts text on a NetBSD screen, from a `write(2)` on `/dev/ttyE0`
or a kernel `printf` down to pixels, and how aiBSD puts Linux DRM
drivers underneath without changing what users see.

## The layers

```
 tty (ttyE0..)         kernel printf (cnputc)
      \                    /
     wsdisplay  -- screens, switching, ioctls (wsconsctl)
         |
     emulation (wsemul_vt100) -- escape sequences -> drawing calls
         |
     vcons  -- virtual screens: a text buffer per screen
         |
     rasops -- draws characters into a framebuffer (fonts, colours)
         |
     genfb / drmfb / a hardware driver -- the framebuffer
```

- **wsdisplay** (`sys/dev/wscons/wsdisplay.c`) owns the screens
  (`struct wsscreen`), each with a tty, an emulation and a screen type
  (`struct wsscreen_descr`: `nrows`, `ncols`, capabilities).  It
  switches screens, routes keyboard input, and implements the ioctls
  `wsconsctl(8)` uses.
- **The emulation** (`wsemul_vt100.c`) turns a byte stream into calls
  of the display's `wsdisplay_emulops`: `putchar`, `copyrows`,
  `eraserows`, `cursor`...
- **vcons** (`wsdisplay_vcons.c`) implements those operations for
  drivers with a framebuffer.  Each `struct vcons_screen` keeps a
  character buffer and an attribute buffer (`scr_chars`, `scr_attrs`)
  next to its `rasops_info` (`scr_ri`), so a screen that isn't visible
  still has its contents and can be redrawn when switched to.  The
  driver supplies `init_screen` (`struct vcons_data`), which sets up a
  screen's rasops for the framebuffer's geometry.
- **rasops** (`sys/dev/rasops`) draws glyphs and fills into memory of a
  given depth and stride.
- **genfb** (`sys/dev/wsfb/genfb.c`) is the generic framebuffer driver:
  it needs only device properties (`width`, `height`, `depth`,
  `linebytes`, `address`, ...), usually a framebuffer the firmware set
  up (EFI GOP, VESA).  With `enable_shadowfb`, rasops draws into system
  memory and genfb copies to the framebuffer, which matters when the
  framebuffer is slow to read (VRAM over PCI).  A damage hook tells
  the owner what changed, for framebuffers that must be flushed.

## The tty side: window size and SIGWINCH

A terminal's size lives in its tty (`struct tty`, `t_winsize`), read
with `TIOCGWINSZ` (`stty size`).  When it changes, the foreground
process group gets `SIGWINCH` and full-screen programs redraw.  A
terminal emulator does this with `TIOCSWINSZ`; for a ttyE screen,
wsdisplay does it itself whenever a screen's rows or columns change:
`wsdisplay_screen_resized()` calls the emulation's `resize`, sets
`t_winsize` and sends `SIGWINCH` (`ttysig(tp, TTYSIG_PG1, SIGWINCH)`).
Loading a different font changes rows and columns the same way.

## Resizing a display in place

When the framebuffer itself changes (a new mode, a resized VM window),
every screen must re-lay out on it.  The difficulty is concurrency:
output reaches the screens from two directions that don't sleep and
don't wait for each other.

- **tty output** runs from `wsdisplaystart()`, which marks the tty
  `TS_BUSY` while it draws.
- **Kernel console output** (`cnputc` → `wsdisplay_cnputc`) can come
  from any context, interrupts included, and must never block.

`wsdisplay_resize(dev, fn, arg)` makes a window in which neither draws:

1. For each screen's tty, wait until it isn't `TS_BUSY` and take
   `TS_BUSY` itself, so the tty layer queues output instead of starting
   it.
2. Hold the console: set `wsdisplay_cn_held`, then wait until
   `wsdisplay_cn_inflight` (a counter `cnputc` increments around its
   drawing) drops to zero.  Console characters arriving meanwhile are
   dropped from the screen; they are still in the message buffer
   (`dmesg`).
3. Run `fn(arg)`: the driver switches to the new framebuffer, and
   `vcons_resize()` re-initializes each screen with `init_screen`,
   updates the screen type's rows and columns, and moves the text that
   still fits into new buffers.
4. For each screen, `wsdisplay_screen_resized()`: emulation, winsize,
   `SIGWINCH`.
5. Release the console and the ttys and restart output.

`genfb_retarget(sc, address, width, height, stride)` is the genfb
entry point: it allocates a new shadow if one is used, runs
`wsdisplay_resize` with the swap, and frees the old shadow.  Requires
a damage hook (the owner must learn about the new contents).

## DRM underneath: drmfb

A DRM driver owns the display hardware; the console must draw through
it.  `drmfb` (`drm2/drm/drmfb.c`) is a genfb attached under the DRM
driver's device, fed through attach arguments (`struct
drmfb_attach_args`): framebuffer address, size, stride, depth, whether
it is I/O memory, and callbacks (`struct drmfb_ops`: damage, blank,
restore).  Two sources can feed it, chosen with the drmkms property
`console=`:

| `console=` | Source | Mode | Follows output changes |
|---|---|---|---|
| `fbdev` (default) | Linux's fbdev emulation (DRM's "fbdev" client); its shadow buffer | the connector's preferred | no (as Linux's fbcon) |
| `wscons` | aiBSD's console client (`drm2/drm/drm_console.c`), a DRM client in DRM's "log" slot | `video=`, else the firmware's (efiboot `gop`), else preferred | with `hw.drm2.console_follow=1`; `hw.drm2.video` writes always |
| `none` | no in-kernel client | -- | -- |

**The console client.**  DRM calls a client's hotplug function when
it registers and on every output change.  The client probes
(`drm_client_modeset_probe`), sizes a dumb buffer for the largest
chosen mode and the console for the smallest, commits it to the
outputs, and attaches drmfb to it, or, on a later size change,
retargets drmfb to a new buffer (`drmfb_retarget` → `genfb_retarget`).
What the console draws reaches the display from a work item that
flushes the damaged rectangle (`drm_client_buffer_flush`): the console
draws in contexts that can't sleep, flushing can.

**Masters.**  A program that becomes DRM master (X, a compositor, a
test tool) owns the display; the client's commits fail with `-EBUSY`
meanwhile, and it keeps drawing into its buffer.  When the master
closes, DRM calls the client's restore function, which commits again.
A resize while a master holds the display happens in the background
and shows on restore.

**The firmware's mode.**  On x86 the console PCI function carries the
firmware framebuffer's `width` and `height` as device properties, and
the takeover from genfb keeps them with `is_console`.  The client asks
for that mode by writing it into the connector's `cmdline_mode`, the
field DRM fills from `video=`, when no `video=` names the connector and
the connector offers the mode.

## At boot: from the firmware's framebuffer to DRM

The console must work long before any driver for the display hardware
can, and it must keep working while a GPU driver takes the hardware
over.  On x86 that happens in four stages.

**1. The early console.**  The boot loader passes the firmware's
framebuffer (EFI GOP, or a VESA mode) to the kernel in its bootinfo
(`BTINFO_FRAMEBUFFER`: address, size, stride, depth).  `consinit()`
(`sys/arch/x86/x86/consinit.c`) calls `x86_genfb_cnattach()`
(`genfb_machdep.c`), which maps that memory, sets up rasops on it and
registers a wsdisplay console screen (`wsdisplay_preattach`), with no
device attached yet: kernel messages appear from here on.  Mapping
needs UVM, so the first calls return "defer" and `consinit()` is
retried later in boot.  `genfb_cnattach()` then records that genfb
owns the console.

**2. Which driver attaches to the display's PCI function.**  During
autoconfiguration, x86's `device_pci_register()` gives the PCI display
function behind the console framebuffer device properties: the
framebuffer's geometry and **`is_console`**.  Several drivers can match
that function, and the highest match value wins:

| Driver | Match value |
|---|---|
| vga(4) | 1 |
| genfb(4) (`genfb_pci.c`) | 1, or 5 when genfb holds the console (to beat vga) |
| a DRM driver (amdgpu, radeon, nouveau, ...) | 7, if its Linux driver's ID table has the device |

In a kernel with the DRM driver built in, the DRM driver attaches and
genfb never does: the early console keeps drawing into the firmware's
framebuffer until the driver stops it.  A DRM driver loaded later as a
module finds genfb attached and the function taken;
`linux_pci_evict_firmware_fb()` detaches those genfbs first (forcibly,
so a genfb carrying the console lets it go), and the driver attaches in
the rescan.  Drivers that take functions genfb would otherwise claim
can also exclude them from genfb by vendor and product
(`pci_genfb_exclude()`).

**3. Probing after the root file system.**  The DRM driver's attach
(`linux_pci_driver_attach()`) only builds the Linux `pci_dev`; the
Linux driver's `probe` runs from `config_mountroot()`, once the root
file system is mounted, because probe loads firmware from
`/libdata/firmware` ([Firmware](Firmware)).  Until then the early
console still shows the boot messages.

**4. The takeover.**  Early in probe the Linux driver calls
`aperture_remove_conflicting_pci_devices()` (Linux: remove efifb or
simpledrm, which use the same memory).  Here
(`drm2/linux/linux_aperture.c`) it quiesces the early console if the
device has `is_console` (`wsdisplay_cnquiesce()`: nothing draws into
the firmware framebuffer any more) and detaches any genfb whose
framebuffer lies in the device's memory BARs.  The driver then
programs the display; its fbdev or console client registers a
framebuffer, and the `drmfb` attached to it, seeing `is_console`,
becomes the console (above).  Messages printed in between are kept in
the message buffer and are not lost, only not shown.

**When probe fails.**  Once the driver has reprogrammed the display
engine, the firmware's framebuffer may no longer be scanned out, or
its memory may have been reused.  The glue records the failed function
so that it no longer matches (`linux_pci_driver_match()`), detaches the
driver and rescans: genfb attaches again with `is_console` and takes
the console back (`linux_pci_give_back`).  That restores the console
only as far as the firmware framebuffer survived; if the driver changed
the mode or the scan-out address, the screen stays dark although the
console is "back".  Hence the rule before trying a GPU driver on real
hardware: have a way in that does not depend on the screen (SSH, a
serial console, a second GPU).  The sysctl `hw.linux_pci.fail_next_probe`
makes the next probe fail, to test this path.

### On platform displays

On most arm boards the display is not a PCI function but a platform
device (vc4 on the Raspberry Pi), and nothing marks it `is_console`:
the console starts on the firmware's framebuffer, through the early
wsdisplay console or genfb, and the DRM driver that removes that
framebuffer would otherwise leave no one to inherit it.  So the
console passes to **the driver that took its framebuffer**
(`sys/external/bsd/drm2/linux/linux_aperture.c`):

- **Was the console on a firmware framebuffer?**
  `wsdisplay_cnearly()` (`sys/dev/wscons/wsdisplay.c`) is true while
  an early console display (`wsdisplay_preattach` or
  `wsdisplay_cnattach`, with no wsdisplay attached yet) holds the
  console.  `aperture_remove_all_conflicting_devices()` asks it before
  evicting, and its eviction reports whether a genfb it detached had
  the console.
- **The heir.**  If either holds and no PCI display function carries
  `is_console`, the removing driver is named the console's heir
  (`linux_console_heir`, by driver name).  `linux_console_claim(name)`
  then lets only that driver's drmfb take the console, whichever
  display attaches first; a PCI function marked `is_console` keeps
  precedence, as on x86.
- **A failed probe or bind drops the claim.**  If the driver's platform
  probe, or the bind of its component aggregate, fails after it named
  itself, its drmfb never comes.  The glue reads a generation count
  before the probe or bind (`linux_console_heir_gen()`) and, on
  failure, drops the heir (`linux_console_heir_drop()`) only if this
  thread named it meanwhile: another driver probing at the same time
  may have named itself since.  Any display may then take the console.

**The console port keeps its own device number.**  A serial console
port used to write its device number at attach into whatever `cn_tab`
pointed to.  When a display had already taken the console (a firmware
framebuffer attached early), the number went into the display's entry
and the port's own entry kept `NODEV`, so when the display handed the
console back, or mirrored it to the port, the port could not be named.
com(4) and plcom(4) now record it in their own `consdev`, and in
`cn_tab` only if that names no device yet: `/dev/console` still opens
the port until a display attaches.

**Mirroring** (`options WSDISPLAY_MULTICONS`, in evbarm's GENERIC64).
A display that takes the console over keeps the earlier console
(`wsdisplay_ocn`, a serial port, say) as a second one: what is written
to the console screen goes to both, and the earlier console's input is
polled every 10 ms and fed to the screen.  `hw.wsdisplay.multicons`
turns it off.  `kern.consdevs` (below) lists the mirrored device as a
console device, so the serial port keeps its login.

### Frame buffer addresses for the scaler (BCM2711)

Frame buffer addresses go into the scaler's (HVS) display lists, and
the scaler reads memory as the SoC bus addresses it, so vc4drm maps
every buffer with the scaler's DMA tag, not the display node's
([Memory and DMA](Memory-and-DMA#a-devices-dma-addresses-are-those-of-its-bus)).
An address through another alias still shows the right picture, but
the scaler's reads do not keep up when the 3D core draws: single black
frames with "HVS underrun" at 3840x2160 under bursty drawing.  To see
which address the scaler was given, read the pointer word in the live
display list: the alias is in its top bits.

### HDMI 2.0 modes and the DDC bus (BCM2711)

A mode above 340 MHz of pixel clock (4K at 60 Hz is 594 MHz) is sent
scrambled with a 1/40 clock ratio, and the sink has to be told first,
by writing its SCDC registers (i2c address 0x54 on the DDC bus).  A
DDC bus that only serves the EDID cannot do that, and the monitor shows
nothing.  For 4K at 60 Hz on a Raspberry Pi 4/400 two things are
needed: `hdmi_enable_4kp60=1` in `config.txt`, which raises the core
clock (vc4 refuses the mode without it and says so), and a real DDC
bus.

`bcmhdmiiic` (`sys/arch/arm/broadcom/bcm2711_hdmi_iic.c`) drives the
HDMI ports' DDC controllers.  The controller does one transaction at a
time out of registers: the target address, 8 data-in and 8 data-out
registers of 4 bytes, two counts, the direction, and a
start/done/not-acknowledged register -- up to 32 bytes each way.
Directions are write, read, and write then repeated start then read;
bits leave out the stop or the start (joining transactions into one
longer write), and one begins with a repeated start after a
transaction without stop.  The driver's rules:

- an i2c "write without stop, then read" -- how an EDID is read -- is
  kept and sent as the controller's own write-then-read, because a
  separate read after a no-stop write ends flagged not-acknowledged on
  this hardware;
- a read of more than 32 bytes after a one-byte write is several
  reads, each preceded by the offset resent (moved on by what was
  read) and by the write that came before the read -- the E-DDC
  segment pointer, which a stop resets -- so blocks in segments other
  than 0 are read whole;
- a kept write is sent, with a stop, when the bus is released, and an
  empty read probes the address;
- the bus speed is left as the firmware set it;
- completion is polled (the device tree gives no interrupt): the wait
  starts from the byte count and the bus frequency, grows when one
  runs out, and sleeps past the transaction's own length.

The register layout was established by probing the hardware with the
monitor's EDID as the oracle: a correct read at 0x50 returns the EDID
header and matches the firmware's copy.  On a Raspberry Pi 400 with a
4K monitor the console runs at 3840x2160, the HDMI clocks are at the
4K60 rates, the sink's SCDC reports scrambling enabled and detected,
and the EDID is read from the monitor itself.

## Terminals outlive the console display

A user's session lives on a tty, and the tty belongs to a screen of a
wsdisplay.  When a GPU driver takes the console over (stage 4 above),
the old console's wsdisplay is detached by force, and with it every
screen.  Deleting a screen normally hangs its tty up and revokes the
device, which would end every login on it, the console's own
included.  Instead the terminals wait for the next console display
(`sys/dev/wscons/wsdisplay.c`; `wsdisplay(4)`, "Console handover").

**Parking.**  `wsdisplay_emul_detach()` refuses to detach the console
display unless the detach is forced (`EBUSY`).  Forced, it calls
`wsdisplay_park()` before deleting the screens.  Each screen that is
open hands its `struct tty` to one global slot, `wsdisplay_parked`,
with the screen's emulation name, and the display's unit and focused
screen are recorded.  The tty keeps everything that makes it the same
terminal: its device number, its termios, its session and foreground
process group, its queues.  The screen itself is then deleted without
a hangup.  Screens nobody has open are deleted as before.

**Serving a parked tty.**  Every character-device entry point
(`wsdisplayopen`, `close`, `read`, `write`, `ioctl`, `poll`,
`kqfilter`, `tty`; `ioctl` takes only tty ioctls then) first asks `wsdisplay_parked_tty(dev)` whether the
minor names a parked tty, and if so serves it directly, before any
`device_lookup` (which would find no device).  So programs on the
terminal go on reading, writing and changing modes.  An open goes
through `wsdisplay_tty_open()`, the same code a live screen uses; a
close of a parked tty runs the line discipline's close and `ttyclose`
and leaves the tty parked.  Output is held: `wsdisplaystart`, the tty's
`t_oproc`, returns without drawing when its tty is parked, so what is
written stays in the output queue (and a writer blocks once the queue
reaches its high-water mark, as on a stopped terminal).

**`/dev/console` keeps naming screen 0.**  getty and login on
`constty` use the console through `cn_tab->cn_dev`.  When the console
screen's tty is parked, `wsdisplay_cnrelease()` points `cn_tab` at
`wsdisplay_parkcons`, a console whose `cn_dev` is still the old
`ttyE0` and whose `cn_getc`, `cn_putc` and `cn_pollc` forward to the
console there was before the display attached (`wsdisplay_ocn`: a
serial console, netcons, or nothing).  So `/dev/console` still opens
the parked tty, the `constty` getty survives the handover, and kernel
messages go to the earlier console until the new display takes over.
When nothing of the console screen was open, `cn_tab` simply goes back
to `wsdisplay_ocn`.

**Adoption.**  When the next console wsdisplay attaches (drmfb's,
or genfb's again), `wsdisplay_attach` calls `wsdisplay_adopt()` if
terminals are parked.  The rule is the unit: device numbers name the
unit, so only a display attached under the parked unit can take the
ttys.  For each parked screen it

1. creates the screen of the same index if the new display has none,
   with the recorded emulation;
2. swaps the parked tty into the screen (the screen's own fresh tty is
   freed), marking the screen open if the tty is;
3. sets the window size from the new screen's rows and columns and,
   if it changed, sends `SIGWINCH` to the foreground process group
   (see [the tty side](#the-tty-side-window-size-and-sigwinch));
4. calls `t_oproc` to draw what queued meanwhile.

Last it switches to the screen that had the focus.  Until a tty is in
its new screen, the entry points keep serving it as parked, so there
is no moment in which the device number names nothing.

**When no display takes them.**  If the next console display attaches
under another unit, or a screen cannot be made on it, the ttys are hung
up and revoked as a screen deletion would: `wsdisplay_hangup_tty()`
drops carrier (`l_modem(tp, 0)`), revokes the device (`vdevgone`), and
only then frees the tty.  The order is the rule: the tty stays in its
parked slot while the revoke runs, so the revoke's close reaches
`ttyclose` through the parked path and wakes every sleeper, even on a
`CLOCAL` line where dropping carrier wakes no one, and calls in progress
drain before the memory goes.  A second park before any adoption first
hangs up what is still parked.

**Why the unit stays the same.**  A driver module's attach walks the
device list, and `config_detach` defers unlinking a device detached
during such a walk to `config_collect_garbage`.  The unit's slot in
`cd_devs` is now cleared at once, when the device is marked detached
([Devices and drivers](Devices-and-drivers#how-it-goes-away)), so the new display gets
the unit the old one had (`wsdisplay0`), and `/dev/ttyE*`, `wsconscfg`,
the gettys and X keep naming the right device.

**Limits.**  A console GPU driver cannot be unloaded: its detach of
the console display is not forced, and is refused.  The ttys survive
only a forced detach followed by a console display under the same
unit.  A knote attached to a tty that a hangup then frees is not
removed first; `wsscreen_detach` has the same issue for ordinary
screen deletion.

## Login on the console: getty and the issue file

init(8) starts getty(8) on each terminal listed in `/etc/ttys`, with a
`gettytab(5)` entry describing the line.

**Virtual terminals on x86.**  `etc/etc.amd64/ttys` and
`etc/etc.i386/ttys` turn gettys on for `ttyE1` to `ttyE3`, and
`rc.conf.append` for both sets `wscons=YES`, so `/etc/rc.d/wscons`
runs `wsconscfg` from `/etc/wscons.conf`: screens 1 to 3 with
`vt100` emulation and screen 4 with no getty.  sysinst already did the
same at install time; carrying it in the sets gives it to systems
installed from sets alone (network boot, diskless roots).  `ttyE0` stays
off because the console's own getty runs on `constty`.  Xorg's
`bsd_init` asks for the first free screen with `VT_OPENQRY`, so X
lands on screen 4, reached with Ctrl-Alt-F5; Ctrl-Alt-F1 to F4 are the
text screens.  getty prints the banner and
the `login:` prompt, reads the name and runs login(1).

The `if=` capability names an **issue file** that getty prints before
the first prompt (only the first: not again after a failed login), the
place for a site message or the system's name.  Two rules for writing
one:

- getty passes each line through `putf()`, which expands `%` escapes
  as in the `im=` banner (`%h` host name, `%t` terminal, `%d` date,
  `%s`, `%m`, `%r`, `%v` the uname fields), so a literal `%` must be
  written `%%`.
- Before the name is read, getty sets the terminal modes itself
  (`setflags(0)`), and unless the entry has the `nl` capability,
  output processing does not turn a newline into carriage return and
  newline (`ONLCR`); getty sets that only once the name shows how the
  terminal ends lines.  getty's own messages write `\r\n`
  explicitly.  So lines in an issue file must end in CR LF, or each
  line starts where the previous one ended.

### Logins that follow the console

Which device is the console differs from boot to boot on boards with
both a serial port and a display: the serial port before the display
driver attaches, the display after (and both while it mirrors), and a
serial port may carry something else entirely, such as a Bluetooth
controller.  No fixed `ttys(5)` fits: with the display's lines off
there is no login on the screen; with the serial port's line on, the
port gets a getty even when a controller sits behind it; with it off,
the serial login goes away once the display takes the console.  So
logins follow the console:

- **`onifconsole`** (`ttys(5)`, after FreeBSD): a line marked so is on
  while its device is a console device and off otherwise.  `off`
  clears it.  `getttyent(3)` reports it as `TTY_ONIFCONSOLE` beside
  `TTY_ON`.
- **`kern.consdevs`** (`sys/dev/cons.c`) lists the devices that are a
  console now: `cn_tab`'s first, then the hardware console's
  (`cn_hw`), then the one a display mirrors to (asked through
  `cn_set_mirror_func()`, which wsdisplay registers while it mirrors).
- **init(8)** starts the getty of an `onifconsole` line only when its
  device is in that list (falling back to `kern.consdev` on a kernel
  without it).  A line whose device node exists but whose device does
  not (`ENXIO`, `ENODEV`: a screen on a board without a display, a USB
  serial port not plugged in) is **parked** quietly instead of being
  respawned and failing.  Both are looked at again on `SIGHUP`.
  Opening to check is done without blocking, and only for a line that
  never ran, was parked, or whose getty ended at once: after a login
  session, opening a serial port would wait out its hang-up time.
- **The console entries stand down.**  `console` and `constty` name
  whatever device the console is.  When that device has an entry of
  its own that will run a getty, a second getty on the console entry
  would fight it for the terminal, so the console entry stands down; a
  session already running on it keeps the console of its time and is
  not restarted when it ends.  Sessions removed from `ttys` that have
  nothing running are freed.
- **ttyflags(8) -a** leaves an `onifconsole` line alone unless it is a
  console device: opening a port can power up what is behind it
  ([Bluetooth over a serial line](Bluetooth-over-a-serial-line#chips-behind-a-serial-port-and-their-power)).
- **devpubd's hook `04-getty`** sends init a `SIGHUP` when a
  `wsdisplay`, `com`, `plcom` or `ucom` device attaches, so its line
  gets a getty, and the console entry stands down when a display took
  the console over.  init ignores the signal in single-user mode and
  while `/etc/rc` runs.
- **evbarm's `ttys`**: the display's screens `ttyE0` to `ttyE3` on;
  the serial ports, `tty00`–`tty07` and the PL011 ones `plcom0`–`plcom3`,
  `onifconsole`; `constty` on, `console` off.
- ac(8) counts `onifconsole` lines as login lines.

A getty already running on a line that stops being a console keeps
running until its session ends ([Backlog](Backlog#bridges-to-netbsd-subsystems)).

## X on the console

**The built-in configuration.**  With no `xorg.conf` the X server
lists candidate drivers (`xf86AutoConfig.c`; on NetBSD arm and x86: a
PCI match if there is one, then `modesetting`, then `wsfb`) and probes
them all.  On a PCI or platform device the first driver that claims
the device shuts the others out.  A display controller that comes from
the device tree is on neither bus; it is claimed with a *framebuffer
slot* (`xf86ClaimFbSlot`, `xf86fbBus.c`), which does not shut anyone
out, so `modesetting` and `wsfb` would both take the same display as
screens 0 and 1, and a failure of the second would end the server
though the first was running.  aiBSD's server decides after PreInit
instead: of the built-in configuration's screens that sit on
framebuffer slots, the first whose PreInit succeeds is kept, PreInit
is not called for the later ones, and they are deleted with the
unconfigured screens (the PreInit loop of `InitOutput`, `xf86Init.c`,
with `xf86ScreenIsBuiltinFb`).  Refusing the second claim at probe
time would not do: every driver's Probe runs before any PreInit, so
the fallback would be lost exactly when the first driver fails in
PreInit.  Explicit configurations are untouched.

**The server leaves the process group it was started in** and makes
its own, so anything that stops it by signalling a process group
misses it ([Testing](Testing#timeouts-process-groups-and-timeout1)).

**Switching to X's VT, and back after a reset.**  A VT in
`VT_PROCESS` mode is switched to only after its process acknowledges
the kernel's signal (`VT_RELDISP` with `VT_ACKACQ`); wscons holds the
switch until then, for at most its timeout (`usl_attachtimeout`).
When a `VT_PROCESS` screen's process does not answer within the
timeout -- the acquire signal for a switch to its screen, the release
signal for one away from it -- the kernel decides by whether the
signal was delivered:

- **still pending** (the process is stopped, has the signal blocked,
  or never ran): the process knows nothing, so the signal is taken
  back and the switch undone.  Nobody lands on the screen of an
  unresponsive process, and no stale signal is acted on later out of
  step with the kernel;
- **delivered**: the process acts on it, late or without answering, so
  the switch is gone through with; undoing it would leave the drawing
  and the keyboard mode out of step with the process.

The limit: a process that froze while its screen is shown still holds
the screen (leaving it is refused) and its keyboard is in raw mode, so
it has to be dealt with from elsewhere (ssh, kill).  The X server, when
it resets (its last client exits) while another VT is shown, asks for
its VT again; the common code's acknowledgement is under
`HAS_USL_VTS`, which this build does not define, and would come too
early anyway.  So aiBSD's server, on a reset whose VT is not the active
one, asks for it, waits for the kernel's signal, acknowledges, and
waits until the VT is active (`os-support/bsd/bsd_init.c`).

**A graphics mode outlives its program.**  A screen that a program has
put into `WSDISPLAYIO_MODE_DUMBFB` (or `MAPPED`) stays in that mode when
the program dies, as long as anything else -- a getty -- keeps the
screen open: the mode is reset on the last close only.  While the
focused screen is in such a mode, `VT_ACTIVATE` fails, and a server
waiting in `VT_WAITACTIVE` waits for good.  The symptom is
"`xf86OpenConsole: VT_ACTIVATE failed`" and then nothing in the log.
The remedy is to put the screen back into its text mode (from a
program, or by rebooting) ([Backlog](Backlog#netbsd-core-changes)).

**On the BCM2711** (the Raspberry Pi 4/400) the server starts with
`modesetting` on the display device; glamor runs on the 3D core,
paired through Mesa's kmsro
([Plan-Mesa-26](Plan-Mesa-26#a-display-device-and-a-separate-3d-core))
and reports the hardware renderer; DRI2 and DRI3 come up, and GLX
clients render directly, synchronised to the display's refresh.  GLX
clients use DRI3 there (the server offers DRI2 as well); the driver
named for the display device is `vc4`, and the rendering is done by
the paired 3D core through kmsro.  `LIBGL_DEBUG=verbose` shows which
path a GLX client takes ("Using DRI3 for screen 0") and the loader's
choice of driver.

Scan-out buffers come from the display driver's own allocator --
contiguous, and within the scaler's 1 GB window.  The 3D driver's
buffers are not contiguous and are never scanned out directly: Mesa's
render-only arrangement allocates a buffer to be scanned out on the
display device and imports it into the 3D driver.  So the scaler's DMA
window does not constrain 3D buffers.

## The terminal type of the console

Programs learn what the terminal understands from `TERM`, which names
a terminfo(5) entry.  login(1) sets it from the line's `/etc/ttys`
entry unless it is already in the environment, and getty(8) puts it
there from the `gettytab` capability `tt=`.

The console's `/etc/ttys` entry (`constty`, the line init starts the
console login on) has to serve whatever device the console is on this
boot, a serial line or a wscons screen, so it is written for a serial
line: `vt100`.  On a wscons screen that description is wrong in two
ways.  It lacks what the screen can do (colours, the function and
cursor keys of the `wsvt25` entry, which describes wscons's vt100
emulation).  And it carries **padding**: `vt100` says to wait after
many operations (`$<5>` after a cursor move or reverse scroll, `$<3>`
after erasing a line, `$<2>` after attribute changes such as bold),
because a real VT100 at 9600 baud needed the time.  terminfo's own
`tputs` skips padding that is not mandatory when the terminal does
XON/XOFF flow control (`xon`), which `vt100` declares.  But less(1)
does its own padding and turns each `$<n>` into a real sleep, and a
sleep of 2 to 5 ms lasts a full clock tick or two (10 ms at `hz=100`).
Paging through a manual page then costs hundreds of sleeps: one
session of a few pages down and up and a search slept about 850 times,
16 seconds in all, and redrawing looks like a typewriter.  `wsvt25`
has no padding on any of those operations.

Hence getty decides the type for the console line itself:

- The line is the console if its device is the console device (same
  major as `/dev/console`); `/dev/constty` is.
- It asks the screen behind it which emulation it runs, with the
  ioctl `WSDISPLAYIO_GEMUL` (constty passes ioctls on to the real
  console device): `vt100` gives `wsvt25`, `sun` gives `sun`, `dumb`
  gives `dumb`.  A serial line does not answer, and the `/etc/ttys`
  type stands.
- A `tt=` in the line's `gettytab` entry always wins.  Every other
  line keeps its `/etc/ttys` type.

getty exports the type as `TERM`, which login keeps, and uses it to
clear the screen.  The decision is made at each login, so it follows
the console if its device changes between logins; a session that is
running keeps its `TERM`.

## The network console: output that survives a hang

When a machine hangs hard or resets itself, the useful text is the last
few lines the kernel printed, and the usual ways of keeping them fail
exactly then.  A screen is gone if the failing driver owned it.  Copying
`dmesg` to a file server from user space needs the scheduler, the
network stack, NFS and a running process: it stops at the first hang,
and whatever was printed after the last copy is lost.  A serial port
works but needs a cable and a port the machine may not have.

netcons (`sys/net/netcons.c`, options `NETCONS` or `NETCONS_NOAUTH`)
sends console output over Ethernet **as it is printed**, from the
printing context, without the network stack:

- **The tap.**  `cnputc` (`sys/dev/cons.c`) hands every console
  character to `cn_tap` as well as to the console device.  netcons
  appends it to a 64 KiB ring under a spin lock at high IPL; a newline
  triggers a flush.  What programs write to `/dev/console` (init,
  `/etc/rc`, a shell) does not pass through `cnputc`: `cnwrite` hands
  it to the console's device driver.  So `cnwrite` copies it through a
  buffer of its own, which `cn_writetap` sees before the device does;
  netcons appends it to the same ring and flushes at each newline.
- **The frame.**  The flush builds a complete Ethernet + IPv4 + UDP
  frame itself and gives it straight to the driver's `nco_send` hook:
  no mbufs, no routing, no ARP table, no soft interrupts.  Lines go from
  port 6665 to port 6666, by default as broadcasts with source
  `0.0.0.0` and destination `255.255.255.255` (as DHCP sends before it
  has an address), so the kernel needs no IP address of its own.
  Configured with one host, the IP header stays the same and only the
  Ethernet destination becomes that host's address, given (`mac=`) or
  learned with an ARP request netcons sends itself; a receiver would
  drop unicast IP from source 0.0.0.0.
- **The datagram.**  Each one starts with a line
  `netcons <mac> <seq> <nonce>`: the sender's address, a sequence
  number counting datagrams (a gap means lost datagrams) and a nonce
  new each boot (a change means a reboot).  The text after it is whole
  lines where possible.  Any program receiving UDP on port 6666 reads
  it.
- **The start of the boot.**  When the driver registers
  (`netcons_register`), the ring is seeded with the kernel message
  buffer, so the receiver sees the boot from its first line.  Text
  waits in the ring until the interface is running and has a link, and
  a callout retries every half second; on a machine that boots over
  the network the kernel brings the interface up to mount its root, so
  output starts before init does.  If the ring overruns, the oldest
  text is lost, not the newest.
- **In ddb and panic.**  `netcons_forcing()` is true in ddb and after a
  panic, when the other CPUs are stopped: the driver then sends even if
  its lock is held, and if the transmit ring is full netcons polls it
  (`nco_poll`) until there is room.

**What a driver provides** (`struct netcons_ops` in
`net/netcons.h`): `nco_send`, which queues one frame from buffers of
its own (rge(4) keeps eight preallocated, DMA-loaded 2 KiB buffers
beside its mbuf transmit path), and `nco_poll`, which processes the
receive and transmit rings without interrupts.  Both may be called in
any context, at any IPL, possibly from inside the driver's own locked
code on the same CPU, so they must never sleep or spin on a lock:
they `mutex_tryenter` and return `EBUSY` when the driver is busy, and
netcons tries again later.  The ring indices they share with the
normal transmit path are therefore taken under the driver's lock on
both paths.  The driver also offers every received frame to
`netcons_input` before the stack sees it and calls `netcons_intr` at
the end of its interrupt handler, with no locks held.

**A driver that goes away** calls `netcons_deregister` from its detach
(vioif, usbnet, re and rge do), while another CPU may be printing.
netcons guards the driver pointer with a send lock that is a flag
taken by compare-and-swap, since console output runs at any IPL where
no sleeping lock can be used.  The rule: **deregistering takes the
send lock first**, then clears the driver and the interface, then
releases the lock; a sender looks at the driver pointer again once it
holds the lock (`netcons_flush` before each flush, `netcons_send` for
each frame), and input polling (`netcons_getc`) runs under the same
lock except in ddb or a panic, when the other CPUs are stopped.
Clearing first and waiting afterwards lets a CPU that already holds
the lock call through a cleared pointer
(`tests/models/dev/VioifDetach.tla` checks the order).  The cost is a
short spin in the detach while another CPU sends.

**On USB Ethernet** (`sys/dev/usb/usbnet.c`).  The hooks live in
usbnet, the framework under ure, axen, cdce and the other USB
Ethernet drivers, so all of them carry the console.  A USB adapter is
not a ring of descriptors the CPU can fill: a frame goes out as a
transfer on the device's bulk TX pipe, completed by the host
controller's interrupt, and frames come in as completions of transfers
queued on the RX pipe.  That changes each part of the contract:

- **Transfers of its own.**  usbnet allocates eight transfers on the
  TX pipe for the console when the interface comes up, beside the
  interface's own transmit chain, with a busy bit each.  A frame is
  copied into one mbuf kept for the purpose and prepared by the
  driver's `uno_tx_prepare`, exactly as an ordinary frame, so every
  driver's framing (headers, padding) applies unchanged.
- **Two ways of sending.**  Normally (`netcons_forcing()` false) a
  frame is queued like any other transfer, which takes adaptive locks
  in the USB stack.  So a send from interrupt context, from under a
  spin lock (printf holds one), or while the TX or bus lock is held
  returns `EBUSY`, and the text goes out a moment later from netcons'
  retry callout.  In ddb and after a panic the other CPUs are stopped
  and interrupts cannot be relied on, so the send *polls*: it switches
  the bus to polling (`usbd_set_polling`), queues the transfer, and
  calls `usbd_dopoll` until the transfer completes, for at most 200 ms.
  `nco_poll` does the same without sending, which is how received
  frames reach netcons while ddb waits for input.
- **Polling without the TX lock.**  Polling runs every completion the
  controller has, the interface's own transmit completions included,
  and their handler (`usbnet_txeof`) takes the TX lock.  A forcing send
  therefore does not take that lock itself, or it would deadlock with
  its own poll whenever ddb was entered while the interface was
  sending.  `usbnet_txeof` in turn only tries for the lock while
  forcing and goes on without it: its owner may be a thread that ddb's
  entry preempted and that cannot run again until ddb returns, and
  nothing else runs meanwhile.
- **The bus lock after a panic.**  Outside ddb, switching to polling
  takes the bus lock.  After a panic that lock may belong to a stopped
  CPU or to the interrupted USB code itself, so the send first tries
  it and gives up (`EBUSY`) if it is held, rather than hang the panic.
- **Stuck transfers.**  No transfer timeout runs while polling, so a
  polled transfer not seen complete in time would keep its slot for
  good.  It is marked stuck; the next normal send, with the locks
  available again, aborts it and so gets the slot back.
- **Input from a soft interrupt.**  usbnet offers every received frame
  to `netcons_input` first (in `usbnet_enqueue` and `usbnet_input`,
  called from the receive transfer's callback).  The command it may
  carry (`ddb`, `reset`) cannot be acted on there: the RX pipe starts
  its next transfer only after the callback returns, so ddb entered
  inside the callback would never receive another frame, and its
  console would take no input.  So usbnet schedules a soft interrupt
  of its own that calls `netcons_intr` with no locks held, after the
  callback has returned.  Inside ddb, netcons' input routine calls
  `netcons_intr` itself.  The same limit applies to any break or panic
  that happens inside a receive callback: its input path is the
  stopped pipe, and ddb then needs another console's keyboard.

**On virtio-net** (`sys/dev/pci/if_vioif.c`).  vioif(4) registers
with netcons when built with `NETCONS`.  The console's frames go out on
transmit queue 0 in four mbufs the driver allocates at attach, so a
send needs no allocation; each takes a ring slot like any frame and
comes back when the host has consumed it.  Received frames are offered
to `netcons_input` before the stack.  `nco_poll` dequeues the receive
queues and reaps transmit queue 0 with interrupts off, which is how
ddb and a panic get their input and their slots back.  The queue locks
are only tried; when netcons is forcing, a lock that is held is passed
over.  That is safe in ddb, where the other CPUs are stopped; after a
panic outside ddb it is a race with CPUs still running, the same for
every netcons driver.  One detail of the ring: when it fills, the
normal transmit path stops and waits for its completion handler to
restart it (`txc_no_free_slots`).  If the console path reaps the
completions first, that handler finds nothing and would never restart
it, so reaping from the console path restarts deferred transmission
itself, as the handler does.  Receiving in ddb still frees and
allocates mbufs, which can stop on a pool lock a stopped CPU holds.

**Commands.**  netcons accepts commands in UDP datagrams to port 6666,
handled in the driver's interrupt handler, so they work while soft
interrupts, the network stack or the scheduler are stuck: `ping`,
`reset` (reset at once, no shutdown), `ddb` (enter the kernel
debugger) and `input <text>` (console input, which ddb reads through
`cn_tapgetc`).  A command datagram is

    netcons-cmd <nonce> <seq> <signature>
    <command>

and is accepted only if the nonce is this boot's (taken from the
output), the sequence number is larger than any accepted before
(no replay), and the signature is an Ed25519 signature of
`<nonce> <seq> <command>` by the configured key, checked with
libsodium's verifier built into the kernel (`libsodium_sign`).
Anything that does not check out is dropped without a reply.  Without
a key, commands are refused.  `NETCONS_NOAUTH` builds netcons without
the crypto and accepts unsigned commands, and so does the `noauth`
word: then anyone on the segment can reset the machine, and the kernel
says so when it starts.  `reset` and `ddb` are only noted in
`netcons_input` (called with the driver's locks held) and acted on in
`netcons_intr`.

**Configuration** comes from the boot loader on x86: a `netcons`
command or boot.cfg(5) line whose words go to the kernel unchanged in
a `BTINFO_NETCONS` bootinfo record: `off`, `broadcast`, a host address,
`mac=xx:xx:xx:xx:xx:xx`, `key=` (64 hex digits, or the base64 part of
an OpenSSH `ssh-ed25519` public key) and `noauth`
(`netcons_set()` in `sys/arch/i386/stand/lib/exec.c`).  Without the
record, as with a loader older than this support, the kernel has no
host and no key: it broadcasts its output and refuses every command.
On arm the same words come from the kernel argument `netcons=` (boot
arguments cannot hold spaces, so its words are joined by commas, which
netcons also accepts as separators; `NC_HAVE_BOOTARGS` in
`netcons.c`).  The first interface whose driver registers carries the
console.

**On bcmgenet** (`sys/dev/ic/bcmgenet.c`, the Raspberry Pi 4's
Ethernet).  Console frames go out from buffers of the driver's own; a
per-descriptor record says which transmit descriptor holds which
buffer, so completion frees the right one, and that freeing happens
under the transmit lock, which the console's sends also take.  Console
frames are taken from the receive ring for `netcons_input`.

Which console to rely on when the kernel stops, and what ddb prints
there, is in [Debugging the kernel](Debugging-the-kernel#on-a-serial-console).

## Input devices: opened two ways, and detached

A wsmouse or wskbd can be open through its mux, or by its own device
node, and the two look alike from outside:

- **through the mux**: `me_evp` points at the mux's event queue, and
  the mux closes the child with the `*_mux_close` operation, which only
  forgets the pointer;
- **by its own node**: `me_evp` is `&me_evar`, the device's own queue,
  set up by `wsevent_init` and taken down by `wsevent_fini` in the
  device's close.

`me_evp != NULL` alone does not say which.  So when a device is
detached, `wsmux_detach_sc()` closes a child only if `me_evp` is set
and is not the child's own `&me_evar`; a directly opened child is closed
by its own close, from `vdevgone()`.  The mux-style close skips
`wsevent_fini`, and with it `seldestroy`: a softc freed that way would
keep a poller's LWP recorded on the selinfo inside it, and `selclear()`
would later read and write freed memory.  And `wsevent_fini()` calls
`selnotify()` before `seldestroy()`, its callers having set `me_evp` to
NULL first, so a poll on a device that is unplugged returns at once
with `POLLERR`/`POLLHUP` instead of sleeping until its timeout.

Freed memory keeps its contents until it is reused, so a use after free
like this shows only when something reallocates the memory -- the same
device attaching again does so reliably (a DIAGNOSTIC kernel then
stops on `sip->sel_lwp == l`).

## The display engine: planes, blending, colour

Everything above draws with the CPU into a buffer the display scans
out.  The display engine itself does more, in hardware, every frame,
and KMS exposes it through objects and properties.

**Planes.**  A CRTC composes the image it sends from *planes*, each a
framebuffer placed on the screen.  Every plane has a `type` property:
*primary* (the main image), *overlay*, or *cursor*.  A client sees
overlay and cursor planes only after setting the client capability
`DRM_CLIENT_CAP_UNIVERSAL_PLANES`; `GETPLANE` lists which CRTCs a plane
can serve (`possible_crtcs`, a bit per CRTC index) and which pixel
formats it takes.  `SETPLANE` places a framebuffer: a destination
rectangle in screen pixels and a source rectangle in 16.16 fixed
point.  When the two differ in size the plane scales; a plane that
cannot scale refuses the call, so a client tries and falls back.  The
cursor has its own old ioctl (`MODE_CURSOR`, with the size limits in
`DRM_CAP_CURSOR_WIDTH`/`HEIGHT`); drivers implement it on their cursor
plane.  A cursor may hang over the screen's edges; other planes are
clipped or refused.

**Blending.**  Planes are stacked (`zpos`, where the driver exposes
it) and blended per pixel.  A plane with an alpha channel (ARGB8888)
blends by it, by default as *premultiplied* alpha (`pixel blend mode`):
the colour channels must already be multiplied by alpha, so a half
transparent white is `0x80808080`, not `0x80ffffff`.  The plane's
`alpha` property (0 to 0xffff) scales the whole plane on top of that.

**Colour.**  After blending, each CRTC passes pixels through a fixed
pipeline: `DEGAMMA_LUT` (to linear light), `CTM` (a 3x3 colour matrix),
`GAMMA_LUT` (back to the display's encoding).  Each stage is a
property whose value is a *blob* ID: a client creates the blob
(`CREATEPROPBLOB`) with the table, sets the property, and 0 means the
stage is bypassed.  LUT entries are 16 bits per channel
(`struct drm_color_lut`), as many as `GAMMA_LUT_SIZE` says.  The matrix
entries are S31.32 *sign-magnitude*, not two's complement: bit 63 is
the sign and the rest the magnitude, so −0.5 is
`0x8000000080000000`.  Drivers without the atomic properties still
offer the legacy ramp (`GETGAMMA`/`SETGAMMA`, sized by the CRTC's
`gamma_size`).

**Pacing.**  `WAIT_VBLANK` blocks until a CRTC's next vertical blank.
It predates CRTC IDs: it names the CRTC by *index*, encoded in the
request type's high bits (`_DRM_VBLANK_HIGH_CRTC_SHIFT`).  Moving a
plane or the cursor once per blank gives one change per frame.

**Writing the buffer.**  A dumb buffer in VRAM is mapped
*write-combined* (see [memory types](Page-tables-TLBs-and-memory-types)):
writes are gathered into bursts, so copying whole rows is fast, while
scattered small writes and any read run at uncached speed.  Drawing
text or blending directly in such a buffer is slow enough to miss
frames; compose in ordinary memory and copy rows out, and keep a copy
of the image instead of reading the buffer back.

What none of this does is *draw*: lines, fills and copies by the GPU's
own engines are programmed by a userland driver (Mesa) through
vendor-specific ioctls.

## Try it

- `stty size` on a ttyE screen; `sysctl -w hw.drm2.video=1280x800`
  with `console=wscons`, then `stty size` again; `less` redraws.
- `drmctl list -v` shows the planes, CRTCs and their properties;
  `drmctl -t 5 color gamma=2.2`, `drmctl -t 10 overlay` and
  `drmctl -t 10 cursor` exercise the colour pipeline, an overlay plane
  and the cursor (see `drmctl(8)`).
- `wsconsctl -d` for the display's state; `wsfontload` and
  `wsconsctl -dw font=...` change rows and columns through the same
  resize path.

## Source pointers

`sys/dev/wscons/wsdisplay.c` (`wsdisplay_resize`,
`wsdisplay_screen_resized`, `wsdisplay_cnputc`, `wsdisplaystart`;
handover: `wsdisplay_park`, `wsdisplay_adopt`, `wsdisplay_parkcons`,
`wsdisplay_parked_tty`, `wsdisplay_hangup_tty`, `wsdisplay_tty_open`,
`wsdisplay_cnrelease`), `etc/etc.{amd64,i386}/ttys` and
`rc.conf.append`, `etc/wscons.conf`,
`sys/dev/wscons/wsdisplay_vcons.c` (`vcons_resize`, `vcons_load_font`),
`sys/dev/wsfb/genfb.c` (`genfb_retarget`), `sys/dev/rasops/`,
`drm2/drm/drmfb.c`, `drm2/drm/drm_console.c`,
`drm2/drm/drm_fb_netbsd.c`, `usr.sbin/drmctl/` (`planes.c`,
`color.c`); `drm_mode.h` and `drm.h` in `drm2/dist/include/uapi/drm`; `wscons(4)`, `wsdisplay(4)`, `genfb(4)`,
`wsconsctl(8)`, `tty(4)`.

## Planned changes

- [Plan input and seats](Plan-input-and-seats) — K3, D2: evdev, HID multitouch, seats and hotplug for the Wayland session.
