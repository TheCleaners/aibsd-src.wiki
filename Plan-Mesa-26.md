*Project · [Plans](Plans) · changes [The DRM integration](DRM-integration) · [contents](Home)*

# Plan: Mesa 26

Roadmap item G1.  Mesa 26.3 replaces Mesa 21.3 (and the older
`MesaLib.old`) in xsrc, imported pristine and built from Makefiles
generated from its meson build, with its LLVM parts (llvmpipe's
`gallivm`, radeonsi's `ac_llvm`) linked against base's
`libLLVM.so.23` ([Plan-LLVM-23](Plan-LLVM-23)).

## Why now

Mesa 21.3 calls the LLVM C interface that predates opaque pointers
(`LLVMBuildLoad`, `LLVMBuildGEP`, `LLVMBuildCall`,
`LLVMGetElementType`: some 590 calls in `gallivm` and `amd/llvm`),
which LLVM removed in release 17.  It cannot be built against LLVM 23,
and porting a release upstream no longer maintains would mean carrying
those changes ourselves.  Mesa 26.3 asks for LLVM 18 or later for
these drivers and is written against the interface LLVM 23 has.
Mesa 26 and LLVM 23 are on trunk; the steps still open below continue
there.

## What it is

| Part | Where | Switch |
|---|---|---|
| Mesa sources, pristine | `xsrc/external/mit/mesa/dist` | |
| generated build | `src/external/mit/xorg/lib/mesa` (`target/`, `kept/`) | `MKX11` |
| its LLVM parts | the same, on `libLLVM.so` | `MKLLVMRT` |
| VA-API: libva and its DRM, X11 and GLX displays; vainfo (libva-utils) | `src/external/mit/xorg/lib/libva`, `xorg/bin/libva-utils` (amd64) | |
| Vulkan: headers, loader (`libvulkan`), tools (`vulkaninfo`, `vkcube`, `vkcubepp`), SDK 1.4.363.0 | `src/external/mit/xorg/lib/vulkan-headers`, `vulkan-loader`, `xorg/bin/vulkan-tools` (amd64) | |
| the patent-encumbered video codecs | in the VA drivers and radv | `MKMESA_PATENT_CODECS` |

**One configuration** builds the OpenGL drivers, radv with Mesa's
device-select, overlay and vram-report-limit layers, and the VA-API
front end, so that what radeonsi and radv share (NIR, the AMD common
code, ACO) is built once.  The VA drivers (radeonsi, r600, nouveau,
virtio_gpu) are `libgallium` linked as `<driver>_drv_video.so` in the
DRI drivers directory, where libva looks for them.  radv compiles with
ACO and, with LLVM, its second compiler; it and its layers are
installed with their manifests under `share/vulkan`, where the loader
finds them.  (No screenshot layer: the base system has no libpng.)
The Vulkan libraries and tools are under the X11 prefix, whose library
directory the runtime linker searches by default after the system's
([The dynamic linker](The-dynamic-linker#finding-the-libraries)), so
`vkcube` and `vkcubepp`, which open `libvulkan.so.1` by name, and
programs built outside the tree find it without a run path.

X11 programs keep what they link: `libGL` (GLX), `libEGL`, `libgbm`
and the DRI drivers the X server loads; where Mesa
26 installs them differently (its drivers in one `libgallium`
library), the set lists follow upstream.

## The build

Mesa's meson build is configured for the target with a cross file
(the destdir as sysroot, the cross compilers of the tools build) and
read by the meson reader (`nbimport/meson.py`), as libdrm was:
sources and flags per target, libraries, versions.  The pieces meson
has that the reader does not yet handle:

- **Generated sources.**  Mesa generates C from Python and Mako
  (`u_format_table.c`, the `nir` opcode tables, the GL dispatch, the
  driver extension tables) and from XML.  Those commands run no
  program of the build: they run at import time and their outputs
  are kept (`importgen`), so build.sh needs neither Python nor Mako.
- **Programs the build runs.**  Where a generator is a program of the
  build itself, it becomes a host tool built by the tools build.
- **LLVM.**  Mesa asks meson for LLVM through `llvm-config`, and the
  installed one is a target program.  `tools/import/llvm-config-sysroot`
  answers meson's questions from the destdir's CMake package
  (`LLVMConfig.cmake`) with the destdir's paths; `vendor meson -c`
  names it in the cross file.  Mesa's LLVM code uses LLVM's C++
  interface, on libc++, so Mesa is built by clang, as LLVM is.

Drivers in the first build, x86_64: softpipe and llvmpipe, radeonsi,
r600 and r300, nouveau, virgl, i915; the GLX, EGL and GBM frontends.
Mesa 26 has no VDPAU frontend any more: video is VA-API's (libva).
NetBSD's 21.3 build compiled the VDPAU frontend into its gallium
driver but installed no `lib/vdpau/libvdpau_<driver>.so` for libvdpau to
load, so no VDPAU decoding is lost; libvdpau itself stays.  Intel's iris and crocus need Mesa's OpenCL-C compiler
(`mesa-clc`, on clang and the SPIR-V translator) to precompile their
shaders; they follow with the Vulkan drivers.

## Choices

- **libglvnd.**  `libGL`, `libEGL`, `libGLESv1_CM`, `libGLESv2`,
  `libOpenGL` and `libGLX` come from libglvnd, the GL vendor
  dispatcher; Mesa is one vendor behind it (`libGLX_mesa`,
  `libEGL_mesa`).  `libGL` and `libEGL` keep NetBSD's majors
  (`libGL.so.3`, `libEGL.so.0`, from the Mesa NetBSD shipped), so
  binaries linked against them keep working.  Upstream libglvnd's
  sonames are `libGL.so.1` and `libEGL.so.1`, and software that loads
  GL at run time (`dlopen`: SDL, Qt, browsers) asks for those names.
  Since the dynamic linker finds a library only by searching for a file
  of the requested name, never by the soname of a loaded object
  ([The dynamic linker](The-dynamic-linker#finding-the-libraries)),
  Mesa 26 builds also install `libGL.so.1` and `libEGL.so.1` as links
  to NetBSD's files (`SYMLINKS` in
  `external/mit/xorg/lib/glvnd/x86_64/Makefile.inc`; Mesa 21.3 builds
  keep their own libraries).  Both names then resolve to the same file
  and so to the same loaded object.  The case that needs it at once is
  the X server: its GLX (AIGLX) loads Mesa 26's `*_dri.so`, whose dril
  stub `dlopen`s `libEGL.so.1`; without the link AIGLX fails and the
  server falls back to software rendering.
- **The X server compiles against the built Mesa.**  Its GLX, `dri`
  and `dri2` modules include Mesa's `<GL/internal/dri_interface.h>`,
  the interface to the drivers they load.  `mesa-which.mk` names the
  include directory of the Mesa being built, `MESA_INCSRC` (Mesa 26's
  `dist/include`, or 21.3's), and the server's Makefiles use it, so
  the modules and the drivers agree on that interface.
- **No indirect GLX.**  From Mesa 24.2 on, indirect GLX contexts, where
  the X server does the rendering for the client (`LIBGL_ALWAYS_INDIRECT`,
  GLX over `ssh -X` to a remote server), are unsupported by design;
  remote clients render locally (llvmpipe) and send images.
- **Video codecs.**  H.264, H.265 and VC-1, decoding and encoding,
  are built by default, behind `MKMESA_PATENT_CODECS` (mk.conf(5));
  with it `no`, the VA drivers and radv's video extensions offer only
  the royalty-free codecs (AV1, VP9, MPEG-1/2, JPEG), Mesa's
  `video-codecs=all_free`.  The decoding and encoding is done by the
  GPU.  The Makefiles carry both settings
  ([Importing upstream projects](Importing-upstream-projects#an-option-that-follows-a-build-switch)).
- **Rust.**  Mesa's OpenCL (rusticl) and its NVIDIA Vulkan driver
  (NVK, with the NAK compiler) are Rust; base userland builds Rust for
  them.
- **Architectures.**  A configuration per architecture
  (`external/mit/xorg/lib/mesa/<arch>`): x86_64 and i386, each built
  wherever LLVM is.  i386's configuration keeps the port's 486 baseline
  (`-Dsse2=false`); Mesa's Intel drivers use SSE2 regardless, as every
  processor with those GPUs has it.  amd64's 32-bit compat libraries
  (`MKCOMPATX11`) are i386's configuration, built for the x86-64
  baseline, with llvmpipe on a compat `libLLVM.so`
  ([32-bit libraries on amd64](32-bit-libraries-on-amd64)).  Other
  architectures, 32-bit arm among them, and aarch64's 32-bit compat
  libraries still build Mesa 21.3, without LLVM; its C++ is compiled as
  C++14, as its own build does, since GCC 16's default C++20 deprecates
  some of what it does with enumerations.

## What full Mesa needs besides

- **Programs Mesa runs while building.**  The Intel, Apple and Arm
  drivers precompile shaders written in OpenCL C with Mesa's own
  compilers (`mesa-clc` and the precompilers), and the Vulkan drivers
  compile their internal shaders with `glslangValidator`.  These run
  at import time, from a native build of the same Mesa, and their
  outputs are kept like the other generated sources; build.sh needs
  no clang-based host tools.
- **Imports.**  Vulkan-Headers, Vulkan-Loader and vulkan-tools, and
  libva with libva-utils (in); SPIRV-Headers, SPIRV-Tools and glslang; SPIRV-LLVM-Translator and
  LLVM's libclc (OpenCL C to SPIR-V, at build and at run time);
  OpenCL-Headers and the OpenCL ICD loader; libva; wayland and
  wayland-protocols.
- **Rust in the meson reader**, with the crates Mesa takes as meson
  subprojects, and bindgen's output made at import time.
- **The kernel and libc.**  What Mesa's configuration checks find
  missing compared with Linux; nouveau's VM_BIND interface and GSP
  firmware (NVK), the xe driver (newer Intel), virtio-gpu with 3D
  contexts and blob memory (virgl, venus), timeline syncobjs and the
  dma-buf sync-file calls (Vulkan).

## A display device and a separate 3D core

On the BCM2711 (the Raspberry Pi 4/400) the display controller and the
3D core are two DRM devices: vc4 is a KMS device without a render node
(`card0`), v3d a render-only device (`card1` and `renderD128`).  Mesa
pairs them.

**How a client on the display node gets the 3D core.**  A client that
opens `card0` asks Mesa for the driver named by the device, `vc4`.
That driver asks the kernel for the 3D core's identity (a vc4
`GET_PARAM`), finds none on this display-only device, and hands over
to **kmsro**, the "KMS render-only" winsys
(`src/gallium/winsys/kmsro/drm/kmsro_drm_winsys.c`).  kmsro looks for
the render device
(`pipe_loader_get_compatible_render_capable_device_fds`,
`src/gallium/auxiliary/pipe-loader/pipe_loader_drm.c`):

1. the display fd must belong to a **platform** (non-PCI) device;
2. libdrm's `drmGetDevices2()` is walked for devices that are on the
   platform bus, have a render node, and whose kernel driver name is
   one of the render drivers Mesa was built with (the list is made from
   the `GALLIUM_*` defines; here `v3d`);
3. the v3d screen is created on that render node with a **renderonly**
   object holding the display fd.  Buffers that are to be scanned out
   are allocated by v3d and imported into the display device by PRIME;
   GBM and EGL hand the display device's handles to `drmModeAddFB2`.

**What the kernel and libdrm provide for it on NetBSD:**

- driver names through `drmGetVersion` (`vc4`, `v3d`);
- render nodes;
- the classification of a non-PCI device as a platform device.  The
  kernel exports `hw.drm2.ofinfo.<minor>` as `platform:<device tree
  path> compatible=<strings separated by spaces>` -- a space, because
  each compatible string ("vendor,device") has a comma of its own
  ([State and events](Exporting-state-and-events#aibsd)).  libdrm's
  NetBSD code (`drm_netbsd_ofinfo` in `xf86drm.c`) turns that into bus
  type platform, the path as the device's full name, and the
  compatible list.

Without the third, Mesa sees no platform device and falls back to
software rendering through `kms_swrast`, **with no error message**:
`GL_RENDERER` naming llvmpipe on a display node is the symptom.

**Checking each layer:**

- `drmGetDevices2()` lists both devices as platform devices, with the
  right nodes;
- `drmOpenWithType("v3d", NULL, DRM_NODE_RENDER)` succeeds;
- a system call trace of an EGL program's start shows the vc4
  `GET_PARAM` failing on the display fd, then a second walk of the
  device list and an open of the render node.  If the second walk is
  missing, the pairing code was built with an empty driver list
  ([Importing](Importing-upstream-projects#not-handled-yet): objects
  are not rebuilt when only their flags change).

Both nodes give the hardware renderer.  A GBM window surface with
`GBM_BO_USE_SCANOUT | GBM_BO_USE_RENDERING` is flipped with
`drmModePageFlip` at the display's refresh rate, without X.

## Steps

1. **Meson reader: generated sources** (done).  Generated sources
   are made at import time and compiled from the kept directory, and
   the sysroot's paths become the destdir's.  Proof: Mesa 26.3.1
   configured for x86_64 with softpipe; its `util`, NIR, GLSL, core
   Mesa, gallium auxiliary and softpipe libraries built through the
   generated Makefiles have the members, the defined and undefined
   symbols and the code (all 792 objects) of meson's build.  Mesa
   builds no program it then runs, so far; the reader refuses a
   source one makes until one does.  NIR is only a stub when Mesa
   builds no driver.  The generated sources are large
   (`nir_opt_algebraic.c` alone is 50 MB, all of them under 1 MB
   compressed); xsrc keeps Mesa 21.3's the same way, in `MesaLib/src`.
2. **Import** (done).  Mesa 26.3.1 in xsrc as the project
   `external/mit/mesa` (its `import.conf`, `dist/`, the branch
   `vendor/mesa`), pristine: `vendor verify` finds `dist/` identical
   to upstream's commit.  What the meson build reads is imported
   (10,055 files, 266 MB); the teflon frontend's test models, the CI
   setup and the documentation are not.  The configuration is a
   `[meson.target]` table, which `vendor meson -c` redoes for the
   target in the environment, writing the cross file itself.  The
   licence check of the C and C++ files: 6,998 permissive, 530 with
   no licence statement (generated tables, small headers), 11 GPL
   (Linux UAPI headers, most with the syscall note, and etnaviv's
   hardware tables); the allowlist is settled on what step 3's build
   compiles.
3. **First build: software rendering** (done, x86_64).  libglvnd 1.7.0
   provides `libGL` (NetBSD's 3.0), `libEGL` (0.0), the GLES libraries,
   `libOpenGL`, `libGLX` and `libGLdispatch`; Mesa is the vendor behind
   them (`libGLX_mesa.so.0`, `libEGL_mesa.so.0` with its EGL vendor
   file), with `libgbm` and its `dri_gbm` backend, `libgallium`
   (softpipe, llvmpipe on `libLLVM.so.23`) and the `libdril_dri` stub
   the X server loads as `swrast_dri.so`.  Both are generated from
   their meson builds into `external/mit/xorg/lib/{glvnd,mesa}/x86_64`.
   LLVM builds before X11 (a `do-llvm` phase), and `HAVE_MESA_VER` is
   26 on x86_64 with `MKLLVMRT`; the set lists hide and obsolete what
   21.3 installed (static libraries, `libglapi`, the per-driver DRI
   modules).  `/etc/drirc` stays, as local overrides read after
   Mesa's defaults in `share/drirc.d`; 21.3 installed Mesa's whole
   defaults file there, so postinstall(8)'s `drirc` item reduces an
   old one to the administrator's settings.  It drops entries that
   are a default NetBSD once shipped or the same as Mesa 26's,
   removes those of drivers and options Mesa 26 no longer has,
   renames options Mesa 26 has under another name, keeps the rest,
   and saves the old file as `drirc.pre-mesa26`; a file it cannot
   read is left alone and reported.  The data it compares with is
   made from xsrc's history at import time (`mesa/drirc-upgrade`).  The licence check over every file the
   build compiles or includes finds one GPL file, the kernel's dma-buf
   interface header with the syscall note, allowed.
   Proof in the VM: `glxinfo` on llvmpipe (OpenGL 4.6 core and
   compatibility, ES 3.2, through glvnd), softpipe, `glxgears`, an EGL
   GLES context on the surfaceless platform; Mesa's unit tests: all
   NIR tests and the llvmpipe, core and state-tracker tests pass.
   Found and fixed in the core: `<stdlib.h>` names the compiler's
   `alloca` in strict modes too (Mesa builds with `-std=c11`, and the
   call went to libc's `alloca`, which corrupted the caller's frame).
   Mesa's `process` tests need procfs, for the executable's path.
4. **Hardware drivers.**  radeonsi, r600, r300, nouveau, virgl, i915,
   iris and crocus (with the import-time precompilers), and VA-API
   (libva imported) with the codec switch.  Proof: virgl in the VM; radeonsi on the netboot boxes from
   clean boots.  Built: radeonsi, r600, r300, nouveau, virgl, i915.
   Proven on hardware from clean boots: radeonsi on an RDNA2 APU
   (GLES 3.2 with ACO) and r600 on an Evergreen-family APU (GLES 3.1):
   rendering, texture sampling and compute checked against the CPU,
   parallel clients, repeated client exits, and KMS scanout through
   kmscube (page flips at the display's refresh; atomic where the
   kernel driver has it: radeon offers only legacy modesetting).
   What that needed besides Mesa: render nodes report their PCI
   device through `hw.drm2.pciinfo.<minor>` (libdrm reads it; a render
   node refuses `GET_UNIQUE`, and `/dev/pciN` needs privileges), and
   the compat layer's XArray takes nodes from an interrupt-safe pool
   (amdgpu frees a client's address-space ID from its interrupt
   handler).  crocus and iris are built (their OpenCL C helper shaders
   made at import time).  VA-API is built (amd64): on an AMD integrated
   GPU `vainfo` lists H.264, HEVC, VP9, AV1 and JPEG decoding and H.264
   and HEVC encoding.  Still to do: virgl in the VM.
5. **X server.**  The X server's GLX and glamor against Mesa 26's DRI
   and GBM interfaces.  Proof: an X session on llvmpipe in the VM and
   on radeonsi on hardware.
6. **Retire Mesa 21.3.**  `MesaLib` 21.3 and `MesaLib.old` with their
   Makefiles; obsolete entries for what is not installed any more.
   Not before the other architectures that build X have a Mesa 26
   configuration.
7. **Vulkan.**  The loader, lavapipe, radv, anv, venus on virtio-gpu.
   In (amd64): the loader and tools, and radv with its layers.  Proof
   on an AMD integrated GPU: `vulkaninfo`, and `vkcube`/`vkcubepp` at
   the display's refresh under X.  Still to do: lavapipe, anv, venus.
8. **Rust: OpenCL and NVK.**  rusticl with libclc and the SPIR-V
   translator; NVK where nouveau has VM_BIND.
9. **Wayland** for Vulkan's and EGL's window systems.
