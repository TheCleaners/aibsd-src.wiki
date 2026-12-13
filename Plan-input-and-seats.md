*Project · [Plans](Plans) · changes [The console](Console-and-display) · [contents](Home)*

# Plan: input and seats for the Weston session (K3, D2)

Scope: what the Weston default session needs from the kernel and the
base system to read keyboards, mice, touchpads and touch screens, to
learn when they come and go, and to share them between sessions.  It
covers roadmap milestones **K3** (evdev) and the input and seat parts
of **D2** (Wayland).  Written before implementation.  See the
[Roadmap](Roadmap#phase-2--the-desktop), [the console](Console-and-display)
and its [plan](Plan-files-mmap-memory-and-attach#console-and-display-roadmap),
whose items 6, 10 and 13 (screens and sessions, screens independent of
displays, seats) this builds on.

## What exists

- **wscons events** (`sys/dev/wscons/wsconsio.h`): key up and down,
  all keys up, mouse buttons, relative and absolute X, Y, Z and W,
  horizontal and vertical scrolling, screen switch, ASCII.  There is no
  end-of-frame event (Linux's `SYN_REPORT`), no touch contact or
  contact-size events, and no multitouch slots, so a reader cannot tell
  which values belong together or follow several fingers.
- **Touchpads on PS/2** (`sys/dev/pckbport/`: synaptics, elantech,
  alps, pms) turn finger data into pointer motion in the kernel; what
  user space sees is a mouse.
- **HID** (`sys/dev/hid/`: hidms, hidkbd; over I2C `sys/dev/i2c/`
  ihidev, ims, ikbd) handles single-contact pointing only.  Windows
  precision touchpads, which report several contacts as HID
  multitouch, are driven as plain mice or not at all.
- **No evdev**, so upstream libinput, which reads only evdev devices,
  cannot run, and neither can a compositor built on it.

## Prior art

| System | Input for Wayland | Licence |
|---|---|---|
| OpenBSD | wscons extended with `WSCONS_EVENT_SYNC`, touch events and multitouch slots in wsmouse; touchpad gestures in the kernel (`wstpad.c`, about 1,900 lines); Wayland on libinput-openbsd, a reimplementation of libinput on wscons and kqueue; device hotplug in wlroots compositors still missing | ISC |
| FreeBSD | evdev in the kernel (`sys/dev/evdev`, about 3,900 lines) beside its native interfaces, with uinput; about 28 drivers feed it: USB and I2C HID through hidmap, HID multitouch (hmt), psm, ukbd and hkbd, ACPI buttons and lid, gpio-keys and others; upstream libinput runs unchanged | BSD |
| NetBSD pkgsrc | libopeninput (OpenBSD's reimplementation), for NetBSD and OpenBSD, limited to what wscons reports | |
| libinput upstream | evdev only; support for wscons is requested, not present | MIT |
| Seats on the BSDs | seatd with its no-op backend; for NetBSD, a wscons backend for wlroots and a simpler seat backend are named as missing | MIT (seatd) |

## Design

1. **evdev beside wscons**, ported from FreeBSD.  An input driver
   reports each event once, and it reaches both wscons (the console and
   existing programs) and `/dev/input/event*`.  wscons stays the native
   interface, as the rule of NetBSD interfaces on top asks; evdev is
   added beside it, not in its place.  evdev rather than only an
   extended wscons, because:
   - upstream libinput and Weston then run unmodified, with no fork to
     keep;
   - `compat_linux` needs evdev for Linux programs, Steam and games
     among them ([Roadmap X1, X2](Roadmap#phase-3--developer-platform-and-buses));
   - uinput lets programs inject input: dictation typing text and a
     screen reader driving the desktop ([D4](Roadmap#phase-2--the-desktop)),
     and remote desktops.
2. **Multitouch.**  FreeBSD's HID multitouch driver (hmt) and its
   hidmap approach ported onto NetBSD's HID stack (ihidev, hidms), so
   precision touchpads and touch screens report contacts.  Gestures
   come from libinput, not from the kernel.  Tested on a laptop with an
   I2C HID touchpad.
3. **Seats.**  A native libseat backend on the console work (screens
   independent of displays): switching virtual terminals, handing the
   DRM master between sessions, and opening and revoking input and
   display devices for the session in front, without logind.
4. **Hotplug.**  libinput learns of devices arriving and leaving from
   devpubd and drvctl events, or from a minimal udev-compatible shim if
   libinput needs the libudev interface itself.  Which of the two
   follows from reading libinput's use of udev.

## Open questions

- Exactly which libudev calls libinput depends on.
- What NetBSD's HID stack needs for hmt-style multitouch: parsing the
  digitizer usages in report descriptors, the contact count, and the
  confidence bit that marks a palm.

## Order

1. evdev and uinput in the kernel, fed by the HID keyboards and mice
   and by wsmouse's existing drivers.
2. libinput and Weston on it, with devices found at start.
3. The libseat backend and session switching.
4. Hotplug.
5. Multitouch through hmt.
