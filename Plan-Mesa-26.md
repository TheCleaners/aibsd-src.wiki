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
The `llvm23` branch is pushed once Mesa 26 links `libLLVM.so` and an
X11 build passes.

## What it is

| Part | Where | Switch |
|---|---|---|
| Mesa sources, pristine | `xsrc/external/mit/mesa/dist` | |
| generated build | `src/external/mit/xorg/lib/mesa` (`target/`, `kept/`) | `MKX11` |
| its LLVM parts | the same, on `libLLVM.so` | `MKLLVMRT` |

X11 programs keep what they link: `libGL` (GLX), `libEGL`, `libgbm`,
the DRI drivers the X server loads, and the VDPAU backend; where Mesa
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
- **LLVM.**  meson finds LLVM through its CMake package
  (`dependency('llvm', method : 'cmake')`) in the destdir, the same
  `LLVMConfig.cmake` other software uses; no `llvm-config` has to run
  on the build host.

Drivers in the first build, x86_64: softpipe and llvmpipe, radeonsi,
r600 and r300, nouveau, virgl, i915; the GLX, EGL and GBM frontends
and VDPAU.  Intel's iris and crocus need Mesa's OpenCL-C compiler
(`mesa-clc`, on clang and the SPIR-V translator) to precompile their
shaders; they follow with the Vulkan drivers.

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
3. **First build: software rendering.**  `libGL`, `libEGL`, `libgbm`,
   and the swrast drivers (softpipe, llvmpipe on
   `libLLVM.so`), generated and built with nbmake; set lists.  What the
   platform lacks turns up here and is fixed in the core.  Proof:
   `glxinfo` and `glxgears` on llvmpipe in the VM, and Mesa's own unit
   tests (the gtest suites meson builds) on the target.
4. **Hardware drivers.**  radeonsi, r600, r300, nouveau, virgl, i915,
   VDPAU.  Proof: virgl in the VM; radeonsi on the netboot boxes from
   clean boots.
5. **X server.**  The X server's GLX and glamor against Mesa 26's DRI
   and GBM interfaces.  Proof: an X session on llvmpipe in the VM and
   on radeonsi on hardware.
6. **Retire Mesa 21.3.**  `MesaLib` 21.3 and `MesaLib.old` with their
   Makefiles; obsolete entries for what is not installed any more.
   Then `llvm23` is pushed.
7. **Vulkan.**  The loader, lavapipe, radv, venus on virtio-gpu, and
   the Intel drivers with `mesa-clc`.
