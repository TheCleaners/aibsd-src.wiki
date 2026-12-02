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

## Try it

- `stty size` on a ttyE screen; `sysctl -w hw.drm2.video=1280x800`
  with `console=wscons`, then `stty size` again; `less` redraws.
- `wsconsctl -d` for the display's state; `wsfontload` and
  `wsconsctl -dw font=...` change rows and columns through the same
  resize path.

## Source pointers

`sys/dev/wscons/wsdisplay.c` (`wsdisplay_resize`,
`wsdisplay_screen_resized`, `wsdisplay_cnputc`, `wsdisplaystart`),
`sys/dev/wscons/wsdisplay_vcons.c` (`vcons_resize`, `vcons_load_font`),
`sys/dev/wsfb/genfb.c` (`genfb_retarget`), `sys/dev/rasops/`,
`drm2/drm/drmfb.c`, `drm2/drm/drm_console.c`,
`drm2/drm/drm_fb_netbsd.c`; `wscons(4)`, `wsdisplay(4)`, `genfb(4)`,
`wsconsctl(8)`, `tty(4)`.
