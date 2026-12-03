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
`wsdisplay_screen_resized`, `wsdisplay_cnputc`, `wsdisplaystart`),
`sys/dev/wscons/wsdisplay_vcons.c` (`vcons_resize`, `vcons_load_font`),
`sys/dev/wsfb/genfb.c` (`genfb_retarget`), `sys/dev/rasops/`,
`drm2/drm/drmfb.c`, `drm2/drm/drm_console.c`,
`drm2/drm/drm_fb_netbsd.c`, `usr.sbin/drmctl/` (`planes.c`,
`color.c`); `drm_mode.h` and `drm.h` in `drm2/dist/include/uapi/drm`; `wscons(4)`, `wsdisplay(4)`, `genfb(4)`,
`wsconsctl(8)`, `tty(4)`.
