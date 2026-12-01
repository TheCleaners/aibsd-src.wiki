# Firmware

*Part III of the [system development guide](Home).*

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

GPU firmware is shipped in the **`gpufw`** set
(`distrib/sets/lists/gpufw/mi`), installed under
`/libdata/firmware/<driver>/` with the vendor licence next to it.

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
NetBSD name, or a mapping.  NetBSD ships **no** i915 firmware today
(the `gpufw` set has `amdgpu`, `radeon`, `nouveau` and `nvidia`);
Intel's display (DMC) firmware, and GuC/HuC for newer GPUs, would have
to be added.

## Try it

- `sysctl hw.firmware.path`; list `/libdata/firmware/amdgpu`.
- With a driver attached, watch for missing-firmware errors with
  `dmesg | grep -i firmware`.

## Further reading

firmload(9), `sys/dev/firmload.c`;
`sys/external/bsd/drm2/linux/linux_firmware.c`;
`distrib/sets/lists/gpufw/mi`.
