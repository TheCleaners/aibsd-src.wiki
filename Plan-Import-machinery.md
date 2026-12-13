*Project · [Plans](Plans) · changes [Importing upstream projects](Importing-upstream-projects) · [contents](Home)*

# Plan: Import machinery (F1)

Roadmap milestone F1 (Phase 0).  Large upstream projects (LLVM, GCC,
Mesa, Linux DRM, linux-firmware) are imported the same way: pristine
upstream source, build lists generated from upstream's own build
system, and a component model that decides what gets built.  T1 (LLVM
23), T2 (GCC 16) and G1 (Mesa 26) are its first users; DRM, which
already works this way, is moved onto it first, so the machinery is
proved on an import whose output is known.

## What every import has

1. **Pristine source.**  `dist/` is byte-identical to an upstream tag.
   Imports are commits on a `vendor/<project>` branch, tagged
   `<project>-<tag>`, merged into trunk; `git diff` between two tags
   is exactly upstream's change.  A paths file maps upstream paths to
   `dist/` and keeps the import to what the build uses.  Local changes
   never go into `dist/`: they go into compatibility code, or into a
   replacement file outside `dist/` that the build lists instead, with
   a comment saying why (the DRM rules, made general).
2. **License classification.**  Every built file is classified by its
   SPDX tag (or its header when it has none).  Files outside the
   project's expected license need an entry in an allowlist and, for
   GPL-only files in a permissive project, a build switch.
3. **Build description, generated.**  A reader runs upstream's build
   system and extracts, per target: its kind (library, program, kernel
   module, host tool, header set), its sources, per-file flags,
   include paths and defines, its dependencies, and the files
   generated at build time with the commands that make them
   (TableGen, mkregtable, Python code generators).  All readers write
   the same intermediate description, so the emitters do not care
   which build system it came from.
4. **Configuration results, kept.**  `config.h` and similar files come
   from running upstream's configure step against the target's
   sysroot, per architecture, and are committed, together with the
   command line that made them.  Target results are checked on the
   target when libc changes (as in C2a, where 353 kept results were
   updated).  Host tools (TableGen) are the exception to watch: their
   configure step describes the machine that ran it, and `build.sh`
   builds them on any host, so a host import keeps only what holds on
   every supported build host and selects the rest in `Makefile.inc`
   (decided with T1).
5. **Emitted BSD make files.**  From the description: `Makefile`s
   for libraries and programs using `bsd.lib.mk`/`bsd.prog.mk`,
   `files.*` lists and `srcs.mk` for kernel code, set list entries,
   and mtree entries.  Generated files carry a header naming the
   generator and the target (the import configuration records the
   upstream tag); they are never edited by hand, and hold no path of
   the machine that generated them (the readers refuse such flags).
6. **A regeneration check.**  `verify` re-imports and regenerates and
   fails on any difference: pristine `dist/`, committed generated
   files equal to what the generators produce now.  It is a
   maintainer and CI step; `build.sh` never runs a generator.  For
   CMake projects it means configuring and building upstream first:
   the reader takes custom commands' inputs and the files each target
   reads from ninja's logs.

## Components and presets

A project declares its components in `components` (one file per
project): name, one-line description, the targets it owns, the
components it needs (in this project or another), the set its files go
to, and whether it is on by default.  Components are coarse: for LLVM,
roughly clang, lld, the LLVM binary tools, lldb, compiler-rt builtins,
sanitizers, libunwind, libc++/libc++abi, OpenMP, clang-tools-extra,
libclc; not one per library.

- Each component is an `MK` variable (`MKLLVM_LLD`, `MKMESA_VULKAN`),
  so it is also a set-list keyword with no further work: the set
  tools already treat every `MK` variable as a selector.
- Everything is on by default: full strength.  Lighter systems come
  from presets: named, additive sets of components (`PRESET=minimal`,
  `PRESET=server`, `PRESET=desktop`), set with `build.sh -V`.  An
  explicit `MK` setting overrides the preset.
- The dependency closure is computed when `bsd.own.mk` is read, from a
  generated `bsd.components.mk`: turning a component on turns on what
  it needs; turning off something it needs turns it off too, unless it
  was itself turned on explicitly, which is an error that names both.
- `make -f distrib/sets/mkvars.mk components` lists components, their
  state and why (default, preset, set, needed by X, needs X).

## Readers

| build system | used by | how |
|---|---|---|
| Kbuild | DRM | GNU make evaluates each directory's Kbuild with the Kconfig options set (`nbimport/kbuild.py`) |
| CMake | LLVM, compiler-rt, libc++ | the CMake file API's codemodel reply for targets, sources and flags; ninja's graph (`-t query`) for link order and what made each build-tree file, `-t commands` for custom commands such as TableGen, `-t deps` for what each target and command read |
| meson | Mesa, libdrm | meson's introspection data (targets, sources, compile and link arguments) and ninja's graph and logs, as for CMake |
| autoconf + make | GCC, binutils | configure for the config headers; the source and flag lists from upstream's makefiles evaluated with `make -n` and the object lists (the mechanism decided with T2) |

## Where it lives

- `tools/import/` (`nbimport/`, driven by `vendor`): the shared Python 3 package (paths, import,
  verify, license classification, the intermediate description, the
  emitters, the component closure) and one reader per build system.
  Python is needed only by the maintainer at import time; the build
  never runs it.
- Per project, next to its `dist/`: `import.conf` (upstream repository,
  tag, paths), `components.toml`, the license allowlist, and any per-project
  hooks (the DRM wrapper renaming, LLVM's TableGen rules).
- DRM's former per-project tools (`tools/import`, `verify-dist`,
  `license-check`, `kbuild2netbsd`, `drm2netbsd`) are gone, replaced
  by the package; `external/linux-firmware/firmware.sh` is still its
  own tool.

## Steps

Each step has its proof: the same output before and after, or a build
that matches upstream's.

1. **Vendor tools** (done).  `import`, `verify` and license classification in
   the package, driven by `import.conf`.  Proof: DRM's `dist/` re-imported
   from v7.3.7 is byte-identical, and the license report equals today's.
2. **Description and make emitter; Kbuild reader** (done).
   `kbuild2netbsd` and `drm2netbsd` ported onto the intermediate
   description.  Proof: every generated
   DRM list (`files.*`, `srcs.mk`, the renamed wrappers) is unchanged,
   for x86_64 and aarch64.
3. **CMake reader** (done).  `nbimport/cmake.py` reads a configured
   and built tree through CMake's file API and ninja's graph and logs;
   `nbimport/bsdmk.py` writes `bsd.lib.mk`/`bsd.prog.mk` Makefiles
   (host variants for host tools); `vendor cmake` drives them.  Proof,
   on LLVM 23.1.6 for x86_64: libunwind, libc++abi, libc++ and the
   compiler-rt builtins, built through the generated Makefiles, have
   the objects, static and exported symbols, object code, and
   shared-library link order (that of ninja's link edge) of the CMake
   build of the same tag (with
   `MKPIE=no`: NetBSD's PIE static libraries make some read-only data
   writable); `llvm-tblgen` and `llvm-min-tblgen`, built as host
   tools, have ninja's link order, the same symbols and byte-identical
   output, their libraries the same code but for the large-file calls
   NetBSD's host flags select.  Core changes: host rules for
   assembler sources, and `LIBKEEPORDER` so a library keeps upstream's
   link order.  This is the base T1 starts from.
4. **meson reader** (done).  `nbimport/meson.py` reads meson's
   introspection data for targets and compile arguments, and ninja's
   graph and logs through `nbimport/ninjagraph.py`, shared with the
   CMake reader: link order, each object's source from its compile
   edge, what each compile read.  Commands `build.sh` cannot run
   (Python generators) run at import time and their outputs are kept;
   `both_libraries` is one library, static and shared.  Proof, on
   libdrm 2.4.134 from xsrc for x86_64 (core, amdgpu, radeon,
   nouveau): built through the generated Makefiles (with
   `shlib_version` files started from upstream's versions, so the
   sonames are comparable), the shared libraries have the link order,
   object code, exported symbols, soname and needed libraries of
   meson's build; the archives the same members and global symbols.
   For both readers, a shared library's version is NetBSD's own, in
   `shlib_version` (NetBSD's libdrm is `.so.3`, upstream's `.so.2`):
   `vendor` starts one from upstream's version only for a library
   that has none, and says so, as NetBSD's existing file must be put
   in its place for a library NetBSD already ships; imported code
   builds with upstream's warnings and its choice of errors, not
   NetBSD's `-Werror`.  Generated sources (compiled files a command
   makes) are made at import time and compiled from the kept
   directory; a cross build's sysroot is the destdir (its
   `/usr/include` dropped as the compiler's default, other directories
   `${DESTDIR}/<dir>`, its libraries system libraries).  Proof on Mesa
   26.3 ([Plan-Mesa-26](Plan-Mesa-26) step 1).  xsrc's
   libdrm is not pristine: its `dist/` differs from upstream 2.4.134
   in 52 files, NetBSD's PCI bus code among them (which is why its
   meson build lacks `-lpci`, linked here through `c_link_args`).
   Imported as a project with G1, those changes move to glue outside
   `dist/`.  This
   is the base G1 starts from.
5. **Components and presets** (done).  A project's
   `components.toml` declares its components; `tools/import/
   presets.toml` the presets (minimal, server, desktop);
   `vendor components` writes `share/mk/bsd.components.mk` with each
   component's transitive needs and dependents.  `bsd.own.mk` settles
   them before the other `MK` defaults: explicit setting, else
   `PRESET`, else the default; a component needing one set explicitly
   to `no` is off with it, or an error naming both if it was set to
   `yes`; what an enabled one needs is on.  A component's set-list
   entries carry its keyword, and switches it lists under `follow`
   (a driver's firmware) default to `no` with it.  DRM's components:
   `MKDRM` (core modules, vgem), `MKDRM_AMDGPU`, `MKDRM_RADEON`,
   `MKDRM_NOUVEAU` (each with its firmware), `MKDRM_GPL` (the GPL-only
   modules, and the license gate it was).  Kernel configurations are
   not components, and the standard kernels compile some drivers in
   (radeon and nouveau in amd64 `GENERIC`): the generator reads
   `GENERIC` and `GENERIC64`, and a driver's firmware does not follow
   its component where that kernel has the driver, which would
   otherwise fail to start.  Proof, on the file lists of x86_64, i386
   and aarch64: the defaults are unchanged but for `bsd.components.mk`
   itself; on x86_64, dropping amdgpu removes its module and firmware,
   dropping radeon or nouveau only the module, `PRESET=server` all
   DRM modules and the amdgpu firmware (with the other two firmware
   switches off as well, all 1408 DRM files), and nothing else;
   `PRESET=desktop` and an empty `PRESET` change nothing; `MKDRM=no
   MKDRM_RADEON=yes` fails naming both.
6. **Book chapter** (done):
   [Importing upstream projects](Importing-upstream-projects), how an
   import works, for maintainers.

autoconf comes with T2, where it is needed; LLVM's full component
list comes with T1.
