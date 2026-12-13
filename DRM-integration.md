*Part D, chapter 2 (Linux drivers on aiBSD) · previous: [The Linux compatibility layer](Linux-compatibility-layer) · [contents](Home) · next: [GPU drivers: lessons from amdgpu](GPU-drivers-lessons-from-amdgpu)*

# The DRM integration

aiBSD carries Linux's DRM/KMS graphics stack (`drivers/gpu/drm`) in
`sys/external/bsd/drm2`, like NetBSD.  NetBSD's copy stopped at Linux
5.6.  This chapter explains why updating it was so costly, how aiBSD
keeps future updates cheap, and how to import a new Linux release.

## Why the old approach did not scale

NetBSD imported Linux 5.6-rc3 (commit `f8788d86ab28`) in 2021 and then
adapted the code *in place*.  Measured against pristine Linux, the
`dist/` directory carried:

| | |
|---|---|
| Files identical to Linux (ignoring RCS ids, blank lines) | 2,869 |
| Files modified | 773 |
| Changed blocks (hunks) | 5,221 |
| Lines added / removed | +14,725 / −1,873 |
| Modified files with no `#ifdef __NetBSD__` at all | 422 (≈2,500 lines) |

Counting `#ifdef __NetBSD__` alone (1,725 blocks in 351 files)
undercounts: many edits were unmarked.  Only a diff against the exact
upstream commit gives the real picture.

Sorting the core-DRM hunks by theme showed most of them were not
NetBSD-specific logic at all, but work-arounds for gaps in the Linux
compatibility layer, repeated at every call site:

- hand-written condition-variable waits instead of `wait_event()`
- `rb_tree(3)` calls instead of Linux's red-black tree API
- `f_data`/`fileops` instead of Linux's file layer
- lock `_destroy` calls Linux does not have
- errno sign flips (`/* XXX errno NetBSD->Linux */`)
- compiler-warning edits: `const`, `PRIx64`, `void *` arithmetic,
  `__unused`
- stubbed-out features (`#ifndef __NetBSD__ /* XXX fb info */`, sysfs,
  debugfs, vga_switcheroo)

Then the decisive measurement: how much of that patched code still
exists upstream?  Comparing each patched file against Linux 7.4:

| Fate of the file in Linux since 5.6 | Files | NetBSD patch lines |
|---|---|---|
| Removed or renamed | 95 | 1,799 |
| Heavily rewritten (<60% unchanged) | 210 | 6,186 |
| Moderately changed (60–90%) | 236 | 5,619 |
| Barely changed (≥90%) | 232 | 2,994 |

Only about 18% of the patch lines sat in code that was still roughly
the same.  The rest would have to be redone, not merged, at every
update.  So the 5.6 patches are best treated as a *list of
requirements* — what NetBSD had to solve — not as patches to carry.

## The model: pristine `dist/`

1. **`dist/` is byte-identical to an upstream Linux tag.**  It is never
   edited.  `tools/import/vendor verify` checks it (including that no
   extra files crept in).
2. **Adaptations go, in order of preference:**
   1. into the **Linux compatibility layer**
      (`sys/external/bsd/common/include/linux`,
      `sys/external/bsd/drm2/{include,linux}`), so every driver
      benefits once;
   2. into **drm2 glue** outside `dist/` (autoconf attachment, cdevsw,
      mmap/UVM, build lists);
   3. only when code truly cannot work otherwise, a **NetBSD
      replacement file** outside `dist/` that the build uses instead of
      the upstream one (e.g. `drm2/drm/drm_cache.c`), with a comment
      saying why.
3. **Renames needed by `config(8)`** (duplicate basenames across
   drivers) are done by generated wrapper files that `#include` the
   `dist/` source, never by renaming files in `dist/`.
4. **Override headers shadow upstream ones.**  `drm2/include/drm` comes
   before `dist/include/drm` on the include path, so a NetBSD header
   there hides the upstream one of the same name — and silently keeps
   its old API across imports.  After each import, list the shadowed
   headers and decide each: if upstream's is MIT or dual-licensed,
   drop the NetBSD replacement (and its `.c`) and build upstream's; if
   upstream's is GPL-only, keep the BSD replacement but update it to
   the new API.  At v7.3: `drm_client`, `drm_vma_manager` → upstream;
   `drm_lease`, `drm_sysfs`, `drm_writeback`, `drm_mipi_dsi` → updated
   BSD replacements.
5. **Files Linux generates at build time** (radeon's `*_reg_safe.h`)
   live outside `dist/`, e.g. `drm2/include/radeon/`.  Note that
   `dist/` contains Linux's own `.gitignore` files, which would silently
   keep such files out of git if they were put there.

## Shadowing headers

`drm2/include/drm` comes before `dist/include/drm` on the include path,
so a NetBSD header there **hides** the upstream header of the same
name.  That was how the 5.6 port replaced pieces it could not use, and
it is a trap on every import: the old header keeps its old API while
everything around it moves on, and the errors show up far away
(conflicting prototypes, missing struct members) in files that merely
include it.

**Finding them.**  After an import, list NetBSD headers with an
upstream namesake and the upstream licence:

```sh
cd sys/external/bsd/drm2
for f in $(cd include/drm && find . -name '*.h'); do
	u=dist/include/drm/$f
	[ -f $u ] && printf '%s\t%s\n' $f \
	    "$(grep -m1 -o 'SPDX-License-Identifier:.*' $u)"
done
```

**Deciding.**

- **Upstream MIT or dual-licensed: delete the NetBSD header** (and its
  NetBSD `.c` replacement in `drm/`, so the generated lists name
  upstream's again), unless the reason it was written still holds.  Most reasons
  were gaps in the compat layer that are gone now (`drm_vma_manager`
  wanted Linux red-black trees, `task_barrier` wanted semaphores).
- **Upstream GPL-only: keep a BSD replacement, updated to the new
  API.**  Kernels built with GPL DRM code (`MKDRM_GPL=yes`, the
  default) will build upstream's header and source instead; kernels
  built without use the replacement.  Both must therefore offer the
  *same* API — structure layouts drivers reach into included — and
  the replacement may implement less (see the stub policy below).

**Deriving a GPL header's API without copying it.**

1. Collect what callers in **MIT-licensed** files use: function names,
   argument lists (from call sites), structure members accessed.
2. Read the GPL header and source **only through the comment filter**
   (`gpl-comments -d -s`): kernel-doc comments describe structure
   members and functions, and the first line of each declaration is
   interface, not implementation.
3. Write the declarations yourself.  Do not read GPL callers or
   bodies; where the documentation leaves an argument order open,
   take it from an MIT caller.

**At v7.3:**

| Header | Upstream licence | Now |
|---|---|---|
| `drm_client.h` | GPL-2.0 or MIT | upstream (NetBSD stub removed) |
| `drm_vma_manager.h` | MIT | upstream (vmem-based replacement removed) |
| `task_barrier.h` | MIT | upstream (rewrite removed) |
| `drm_sysfs.h` | GPL-2.0 | BSD replacement, 7.3 API; events are no-ops |
| `drm_writeback.h` | GPL-2.0 | BSD replacement, 7.3 structures; no writeback without GPL |
| `drm_lease.h` | GPL-2.0-or-later | BSD replacement; compiles against 7.3 |
| `drm_mipi_dsi.h` | GPL-2.0-only | BSD replacement; not yet reached by built code |

## Stub policy

Much of Linux has no NetBSD counterpart yet (or ever).  A stub must
still be honest about it.  Choose by what goes wrong if the stub is
reached:

| If the missing feature... | then the stub... | Examples |
|---|---|---|
| is optional, and callers handle its absence | fails cleanly (`-ENODEV`, `-EOPNOTSUPP`, NULL) | writeback connectors in GPL-free kernels; `DRM_IOCTL_SYNCOBJ_EVENTFD` |
| only exports or observes (no one depends on it) | succeeds and does nothing | sysfs attributes, uevents, debugfs, `seq_file` output, runtime PM |
| would silently compute wrong results or corrupt memory | **panics** with "not yet implemented" | `unmap_mapping_range()` (stale mappings of moved buffers) |
| is unreachable given the above | asserts it | writeback job functions in GPL-free kernels |

Never return success from something whose effect others rely on.
Every stub says why in a comment, and the compat layer's
[stub table](Linux-compatibility-layer) lists the larger ones.

## What is imported

The mapping from upstream paths to `dist/` is the `[paths]` table of
`import.conf`, read by `vendor import` and `vendor verify`; the main
entries:

| Upstream | `dist/` |
|---|---|
| `drivers/gpu/drm` | `drm` |
| `drivers/gpu/buddy.c` | `gpu/buddy.c` |
| `include/drm` | `include/drm` |
| `include/uapi/drm` | `include/uapi/drm` |
| `include/linux/gpu_buddy.h` | `include/linux/gpu_buddy.h` |

The GPU buddy allocator moved out of `drivers/gpu/drm` in Linux 7.x;
`drm_buddy.c` is now a thin wrapper, so the allocator itself must be
imported too.  Watch for such moves on every import: the build list
generator reports objects it cannot find a source for.

The whole of `drivers/gpu/drm` is imported, including drivers aiBSD
does not build, so that `dist/` stays a plain copy and diffs against
upstream stay trivial.  (The v7.3 tree is about 8,400 files, 606 MB,
mostly amdgpu's generated register headers.)

## Importing a new Linux release

Imports live on the git branch `vendor/linux-drm`, which only ever
changes `dist/`.  Each import is one commit, tagged
`linux-drm-<tag>`, then merged into the working branch.  Because
`dist/` carries no local changes, these merges never conflict, and
`git diff linux-drm-vA linux-drm-vB` shows exactly what upstream
changed.

Stable point releases (`v7.3.7`) come from the linux-stable
repository, not Linus's tree:

```sh
git -C $LINUX fetch --no-tags \
    https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git tag vX.Y.Z

tools/import/vendor import -s $LINUX sys/external/bsd/drm2 vX.Y.Z
git merge --no-ff linux-drm-vX.Y.Z
git commit --amend -- sys/external/bsd/drm2/import.conf
tools/import/vendor generate sys/external/bsd/drm2
```

`vendor import` writes the import commit and its tag without touching
the work tree, and records the new tag in `import.conf`.  Then fix the
compat layer and glue, check with `vendor verify` and `vendor generate
-c`, and update the `Current import` line in `drm2/README`.  The whole
procedure, and what each tool does, is in
[Importing upstream projects](Importing-upstream-projects#a-new-linux-drm-release).

## Build lists: the Kbuild reader

The lists of what to compile -- the generated parts of `files.drmkms`
and `files.<driver>`, each module's `srcs.mk`, and the wrappers in
`<driver>/renamed/` -- come from Linux's own Kbuild makefiles, read by
the import machinery's Kbuild reader (`tools/import/nbimport/
kbuild.py`; [plan](Plan-Import-machinery)).  `import.conf` in `drm2/`
describes each target in a `[kbuild.drivers.<name>]` table, and
`tools/import/vendor generate sys/external/bsd/drm2` writes all of them
(`-c` checks that the committed ones are current; `vendor kbuild`
shows one target's lists for any architecture).

- GNU make evaluates each Kbuild directory with the `CONFIG_*` options
  the Kconfig headers define for the architecture
  (`include/linux/kconfig_netbsd.h`, then the driver's own), read
  through the C preprocessor, so the source selection is Linux's own.
  Composite objects (`drm.o`, `drm_kms_helper.o`, `drm_client_lib.o`)
  expand into their sources as in Kbuild; per-file `CFLAGS_<object>`
  come along, less `CFLAGS_REMOVE_<object>`.
- Each source's license is classified from its SPDX tag or notice
  (the same classifier as the import's license report).  GPL-only
  sources are listed as `& !drm_no_gpl` and under `MKDRM_GPL` (see
  below); the makefiles read are classified too, and `generate`
  reports those that are not permissive (the DRM core's `Makefile` is
  GPL-2.0, the drivers' are MIT).
- What the reader cannot describe -- an object not built from a `.c`,
  an object outside the tree, flags with quotes -- stops it with an
  error rather than a wrong list.

**The DRM core** (`drmkms`, `drmkms_display`) uses the reader's "drm"
style:

- If `drm/<path>.c` exists, it is a NetBSD replacement and is listed
  instead of `dist/drm/<path>.c` (a wrapper if it `#include`s the
  upstream file, which then keeps Linux's warnings).
- If `drm/<name>_nogpl.c` exists for a GPL-only upstream file, it is a
  **GPL-free fallback** (possibly partial): the default build takes
  Linux's file (`drmkms & !drm_no_gpl`), a GPL-free build the fallback
  (`drmkms & drm_no_gpl`; the `.else` of `srcs.mk`'s `MKDRM_GPL`
  block).  It needs its own name because a module finds sources by
  basename along `.PATH`, where `drm/` comes first.  Example:
  `drm_writeback_nogpl.c`, which fails every writeback connector.
- Objects NetBSD does not build are listed commented out, with the
  reason in `import.conf`'s skip table: `drm_trace_points.c` (Linux
  tracepoints), `drm_client_sysrq.c` (magic SysRq),
  `drm_privacy_screen_x86.c`, `drm_gem_ttm_helper.c` (built with TTM),
  `clients/drm_log.c` (`drm_console.c` provides the log client).
- Options deliberately left off are documented there too, e.g.
  `CONFIG_DRM_PRIVACY_SCREEN` (its provider side embeds a Linux
  `struct device`; with it off, the consumer API is stubbed upstream).
- `files.drmkms` keeps hand-written text around two generated parts,
  each between a `# Generated by ... for <target>` line and an end
  line.

**Drivers** (amdgpu, radeon, nouveau) use the plain style:

- Paths are normalized relative to `dist/drm`, so a driver may span
  directories (amdgpu: `amd/amdgpu`, `amd/display`, `amd/amdxcp`).
- NetBSD names objects by basename, and a module finds sources by
  `.PATH` search.  So a source is built through a wrapper in `renamed/`
  (which `#include`s the upstream file, keeping `dist/` pristine) when
  its basename repeats among the `.c` files of the driver's source
  directories, or is already a `file` of the kernel outside the driver
  (amdgpu's and radeon's `atom.c`; nouveau's nvkm reuses `base.c`,
  `gf100.c` across subsystems: 469 of its 760 sources).  The names are
  stable: rerunning sees other drivers' wrapper names.
- Placeholders let Linux's flags through the evaluation: amdgpu's
  floating-point flags arrive as `@FPU@` and become
  `${AMDGPU_CC_FLAGS_FPU}`.
- The lists are x86_64's.  amdgpu's differ on other architectures (its
  display code's floating-point files are x86-only), so amdgpu on ARM
  needs lists of its own.

## What was removed

- **Legacy DRM (`drmums`)** — `drm_bufs`, `drm_context`, `drm_dma`,
  `drm_lock`, `drm_scatter`, the AGP ioctl layer — and the **VIA**
  driver that needed it.  Linux deleted all of it.  Keeping it would
  have meant a frozen second copy of the whole 5.6 DRM core plus a
  matching compat layer, not loadable alongside the new one, for a
  DRI1 driver enabled only in `ALL` kernels whose userland half
  Mesa dropped long ago.  It remains in git history.
- **The first-generation drivers** (`sys/external/bsd/drm`,
  `sys/dev/drm`): the user-mode-setting DRI1 drivers `i915drm`,
  `mach64drm`, `mgadrm`, `r128drm`, `radeondrm`, `savagedrm`,
  `sisdrm`, `tdfxdrm`, `vboxdrm`, `ati_pcigart`, and their `drm`
  module.  They attached under the framebuffer drivers (genfb, vga,
  machfb, radeonfb, ...) at an interface attribute `drm`, which those
  drivers no longer offer.  Their `drm` module defined the same
  symbols as `drmkms` (`drm_open`, `drm_ioctl`, ...), so once loaded
  no KMS driver could load
  ([module autoload](Booting-and-kernel-modules#how-driver-modules-load-themselves)).
  drm(4) now describes the KMS drivers only: they attach to PCI
  directly and provide the console through drmfb.  The old cards keep
  their framebuffer console drivers, without DRI1 acceleration, which
  Mesa no longer supports anyway.
- **AGP is off for now.**  radeon and nouveau keep AGP code in v7.3,
  under `IS_ENABLED(CONFIG_AGP)`, for Linux's AGP backend interface.
  Drivers are built without `CONFIG_AGP` (`<linux/agp_backend.h>` has
  Linux's types only), so an AGP card runs as a PCI card, as on Linux
  without AGP.  A backend joining that interface to `agp(4)` is on the
  [Backlog](Backlog).

## Licensing

Most of Linux DRM is MIT or dual GPL-2.0/MIT, which NetBSD has always
used under MIT.  Some files are GPL-only, and more of them than in 5.6
(notably `drm_managed.c`, several GEM helpers, `display/drm_dp_cec.c`,
`drm_hdcp_helper.c`, `amdgpu_atpx_handler.c`, i915's `intel_acpi.c`).

NetBSD's 5.6 import already contained a few GPL-tagged files, mostly
never compiled (selftests, ast, r128, i810).  Two were built:
`intel_acpi.c` and `drm_agpsupport.h`.

aiBSD's policy: GPL-only files may be built, but deliberately — the
generated build lists mark each one, behind a build switch
(`MKDRM_GPL`, `options DRM_NO_GPL`) so GPL-free kernels can be built
without them.  BSD
replacements, written from documented behaviour, are preferred over
time (`drm_managed` first).  GPL obligations attach to whoever
distributes binaries; mixing GPL modules with CDDL code (ZFS, DTrace)
is a grey area to keep in mind.

```sh
find dist -name '*.[ch]' | tools/import/vendor license -s .   # survey
tools/import/vendor kbuild -g . drmkms       # GPL-only sources, fallbacks
```

How files are classified is in
[Importing upstream projects](Importing-upstream-projects#licenses).

## Rust drivers

Linux 7.x has Rust DRM drivers: **nova** (NVIDIA GSP-based, in
`drivers/gpu/nova-core` and `drivers/gpu/drm/nova`), **tyr** (Arm
Mali), plus Rust DRM abstractions in `rust/kernel/drm`.  They are
written against Linux's Rust `kernel` crate, so the C compat layer
cannot host them; supporting them would need a Rust toolchain in the
kernel build and a NetBSD implementation of that crate.  Out of scope
until the C side is current.

**Policy:** aiBSD adds kernel Rust support only when an importable
Linux driver exists in Rust that we would otherwise go without — not
for Rust's own sake.  The likeliest trigger is NVIDIA: if new GPU
generations are supported only by nova and no longer by nouveau.  If
it comes to that, scope it to the ports that need it (amd64, aarch64)
and accept a prebuilt bootstrap compiler; NetBSD's objections (many
architectures without Rust, source-only bootstrap, release cadence)
are mostly about the whole port list.  NetBSD itself does not plan
kernel Rust; FreeBSD has userland Rust work and was preparing kernel
interfaces as of 2025.

The policy is revisited once GCC's Rust front end can build kernel
code: rustc is LLVM-only, so kernel Rust today breaks the parity of GCC
and LLVM.  The languages of the kernel as a whole (C23, a C++23 subset)
are in [Plan: kernel languages](Plan-kernel-languages).

## Configuration and warnings: building like Kbuild

Linux source is written for Linux's build system, and two of its
habits must be reproduced for the code to compile -- and, more
importantly, to mean the same thing.

**Kconfig.**  Every Linux build starts from a configuration: each
option is `y` (built in), `m` (a module) or `n` (off).  Kconfig turns
it into a header, `include/generated/autoconf.h`, which the build
includes into every source file:

| Option | autoconf.h |
|---|---|
| `CONFIG_FOO=y` | `#define CONFIG_FOO 1` |
| `CONFIG_FOO=m` | `#define CONFIG_FOO_MODULE 1` |
| `CONFIG_FOO=n` | nothing at all |
| `CONFIG_BAR=100` (an int) | `#define CONFIG_BAR 100` |

Code then asks in two ways: `#ifdef CONFIG_FOO` (is it defined?) and
`IS_ENABLED(CONFIG_FOO)` (is it `y` or `m`?, usable in `#if` and in C).
Both give the same answer only because "off" means *undefined*.  A
build that defines an off option as `0` makes `IS_ENABLED` false but
`#ifdef` true, and compiles code meant to be absent.

aiBSD keeps the configuration in one header,
`drm2/include/linux/kconfig_netbsd.h`, in autoconf.h's form.  It is
force-included into every DRM source (`-include`, in `files.drmkms`
and the module `Makefile.inc`), and the Kbuild reader reads the same
header to decide which upstream sources to build, so the source list
and what the compiler sees cannot disagree.  Driver options live with
their drivers.

**Warnings.**  Linux compiles with its own warning set, NetBSD with a
stricter one, and upstream DRM is clean only under Linux's.  It uses
GNU `void *` arithmetic, casts away `const`, initializes non-`const`
`char *` from string literals, and Linux enables `-Wshadow` and
`-Wmissing-field-initializers` only at `W=2` and turns
`-Wmaybe-uninitialized` off.  Since `dist/` is not edited, upstream
files are compiled with Linux's profile (`DRM_LINUX_CWARNFLAGS`),
which the generated lists set per upstream file; our own compat and glue
code keeps NetBSD's warnings.  `-Wformat` is off for upstream files.

**Integer model.**  C fixes only minimum sizes, so each system picks a
model.  Linux and NetBSD agree on the sizes (64-bit `long` and pointers
on 64-bit machines) but not on one type: Linux's 64-bit integers
(`u64`, `s64`, and even `uint64_t`) are `long long` on every
architecture, while NetBSD's `int64_t` is `long` on 64-bit ones.  The
two have the same size and representation but are different types, and
Linux code mixes them freely, also through pointers: DC passes a
`uint64_t *` where it declares `long long *`.  Turning the resulting
errors off would hide real pointer mistakes too, so DRM sources are
compiled with Linux's model instead.  NetBSD takes `int64_t` from the
compiler's `__INT64_TYPE__` (`sys/common_int_types.h`), and
`<linux/compiler_types.h>`, force-included first, redefines it as
`long long`.  Within DRM sources NetBSD's 64-bit types are Linux's; the
ABI is unchanged.  NetBSD's `PRIu64` still says `"lu"`, so our own code
prints 64-bit values with `%llu` and a cast.

**Compiler semantics.**  Linux is also built with flags that change
what C *means*, not only what it warns about, and its code depends on
them: `-fno-strict-aliasing`, `-fwrapv`-like overflow
(`-fno-strict-overflow`; DRM sources get `-fwrapv`), and
`-fno-delete-null-pointer-checks` (see
[Building pitfalls](Building#pitfalls): NetBSD modules lacked the
last one).

**Undefined, but harmless in Linux.**  Some Linux primitives are
documented as undefined for an input that Linux code nonetheless
passes, because on Linux's machines the result is merely unspecified
and then discarded.  `__ffs(0)` is the example: nouveau loops with
`i = __ffs64(mask), mask && ...`, computing `__ffs64(0)` on the last
pass and never using it (x86 `tzcnt` gives 64).  A compat version
that asserts on the undefined input panics on correct Linux code, and
`dist/` cannot be patched around it, so the compat layer gives such
inputs a harmless result instead (here the bit width, as `tzcnt`
does).  Assert only where Linux itself traps.

## Debug output

**Categories are bit numbers.**  DRM's debug messages are sorted into
categories, `enum drm_debug_category` in
`dist/include/drm/drm_print.h`: `DRM_UT_CORE` (0, the generic DRM code
and `DRM_DEBUG()`), `DRM_UT_DRIVER` (1, `drm_dbg()` and the drivers),
`DRM_UT_KMS` (2), `DRM_UT_PRIME` (3), `DRM_UT_ATOMIC` (4), `DRM_UT_VBL`
(5), `DRM_UT_STATE` (6), `DRM_UT_LEASE` (7), `DRM_UT_DP` (8),
`DRM_UT_DRMRES` (9).  In the current headers these are bit *numbers*:
`__drm_debug` (`dist/drm/drm_print.c`, an `unsigned long`) is a mask
tested as `__drm_debug & BIT(category)`.  In the 5.6 headers NetBSD
imported first, the enumerators were the mask values themselves
(`DRM_UT_CORE = 0x01`, `DRM_UT_DRIVER = 0x02`), so glue written then
assigns categories directly; with the current headers every such
assignment must become `BIT(category)`.  Driver messages need 0x2,
driver and modesetting 0x6, everything 0x3ff.

**Setting the mask.**  `__drm_debug` is the drmkms parameter `debug`
(`module_param_named`, mode 0600), so it is the writable sysctl
`hw.drm2.__drm_debug` (drmkms's parameters are named after the C
variable) and a drmkms module property: `debug=0x6` in `boot.cfg`'s
`load` line or with `modload -s` (base 0, so hex works).  Properties are
applied after `drm_init()`, so they override the boot flag below
([Linux module parameters](Booting-and-kernel-modules#linux-module-parameters)).

**`boot -x`.**  With `AB_DEBUG` in `boothowto`, `drm_init()`
(`drm/drm_module.c`) presets `__drm_debug`.  It assigns `DRM_UT_DRIVER`
itself, a value carried over from the 5.6 headers: under the current
numbering 1 is `BIT(DRM_UT_CORE)`, so `boot -x` enables the core's
messages (one per ioctl, among others) and none of the drivers'
`drm_dbg()` output; the mask meant is `BIT(DRM_UT_DRIVER)`
([Backlog](Backlog#compat-layer-gaps)).  Until then, set the mask
explicitly.  Independently of the mask, the compat `pr_debug()`
(`common/include/linux/printk.h`) prints whenever `AB_DEBUG` is set.

**amdgpu's display code (DC)** logs through its own macros
(`dist/drm/amd/display/include/logger_types.h`): `DC_LOG_ERROR` is
`drm_err()` and `DC_LOG_WARNING` is `drm_warn()`, always printed;
`DC_LOG_DEBUG` is `drm_dbg()`, the driver category; `DC_LOG_DML`, the
display mode library, is `pr_debug()`, so `boot -x`.  When the display
microcontroller's firmware (DMCUB) stops answering, DC calls
`dc_dmub_srv_handle_failure()` (`dc/dc_dmub_srv.c`), which calls
`dc_dmub_srv_log_diagnostic_data()` and, if
`dc->debug.enable_dmu_recovery`, `dm_helpers_dmu_timeout()`.  The
diagnostics print one error line ("DMCUB error - collecting diagnostic
data"); the data itself (firmware version, the sixteen scratch
registers, the program-counter snapshots, the undefined-address,
instruction-fetch and data-write fault addresses, the inbox and outbox
pointers, whether the microcontroller is enabled) is `DC_LOG_DEBUG`.
So a DMCUB failure is only diagnosable with the driver category on:
set `debug=0x2` (or more) before the failure happens.

## Glue status (7.3)

- `drm_module.c`: runs static initializers and init calls, then
  sysctl; attaches the cdevsw.  Done.
- AGP: removed from the DRM core upstream; NetBSD's `drm_agp_hook.c`
  and the `drmkms_agp` module are gone (set lists mark it obsolete).
  Drivers are built without `CONFIG_AGP` (see "What was removed").
- `drm_cdevsw.c`: a cdevsw opening `/dev/dri` nodes as Linux
  character device `DRM_MAJOR`; 7.3's `drm_stub_open`/`drm_open` run
  unchanged.  `drm_gem_vm.c` removed.  Done (M1).
- The DRM core links into the `drmkms` module, which loads (running
  DRM's own initialization), unloads and loads again.  `drm_stub.c`,
  which defined `drm_ioctl` in kernels without DRM, is gone: it kept
  the module from loading.
- TTM: `drmkms_ttm` is Linux's `ttm.ko` built from the upstream
  sources, plus the GEM helper (`drm_ttm_helper.ko` upstream); NetBSD's
  5.6 replacements (`ttm_bo_vm.c` as a UVM pager, `ttm_bus_dma.c`) are
  gone, since 7.3's fault handler runs on the mmap bridge and its page
  pool on `alloc_pages` and the DMA API.  It loads after `drmkms` and
  unloads.
- Display helpers: `drmkms_display` is Linux's `drm_display_helper.ko`
  (DisplayPort and MST, DSC, HDCP, HDMI), its list generated from
  `display/`'s Kbuild.
- amdgpu: all of it compiles and links -- 935 sources, its build
  lists generated from its Kbuild -- and the module
  loads, runs amdgpu's `module_init` and unloads.  It has not yet
  attached to a GPU: that needs real hardware (or passthrough) and,
  first, the firmware-framebuffer handoff (see the
  [Backlog](Backlog)).
- radeon (R100 to GCN 1.1) and nouveau (NVIDIA, NV04 to current with
  GSP firmware) are built the same way: Linux's sources unchanged,
  lists from their Kbuild, a short
  `<driver>_netbsd.c` attaching the Linux PCI driver, `drmfb` as the
  console.  NetBSD's old 5.6-era glue for both (per-driver framebuffer
  devices, the PCI attachments, a NetBSD `nouveau_vga.c`) is gone.
  Both compile, link, load and unload as modules.  nouveau runs on an
  Ampere GPU (GA104) passed through to the test VM: GSP firmware
  (570.144) boots, VBIOS and VRAM are found, connectors and EDID are
  read over DisplayPort, every mode the monitor offers sets, page
  flips complete at the refresh rate with their events, and `drmfb`
  is the console at 3840x2160.  It must be loaded by the boot loader:
  the card's UEFI option ROM leaves a GOP framebuffer that `genfb`
  claims during autoconfiguration otherwise.  Not yet tried: detach,
  acceleration (needs Mesa).  radeon has not attached to a GPU yet.
  Not built: AGP (above), nouveau's SVM (needs HMM), its NV04-era
  TV/TMDS encoder modules, Tegra's integrated GPUs.
- NetBSD's own ARM display drivers (Rockchip VOP, Allwinner display
  engine, the Synopsys HDMI and Analogix DP bridges, NXP TDA19988, the
  FDT panel and HDMI connector; i.MX6, Tegra and TI to follow) are
  NetBSD code, not imported, rewritten for 7.3's API:
  - buffers are DRM's DMA GEM objects (`DRM_GEM_DMA_DRIVER_OPS`) and
    the console DRM's fbdev client on them (`drm_client_setup`),
    shown by `drmfb`; NetBSD's own CMA pool and per-SoC framebuffer
    devices (`rkfb`, `sunxifb`) are gone;
  - the DRM device's parent is a Linux device standing for the NetBSD
    one, with DMA through its bus tag (see
    [Devices and drivers](Devices-and-drivers#a-linux-device-for-a-netbsd-device));
  - plane, CRTC and bridge hooks take the atomic commit and look the
    new state up in it; bridges and panels are reference counted and
    registered before they are attached.
  Build-tested only: QEMU emulates none of these display blocks.
- i915: not yet ported to 7.3 (Intel reorganized its display code);
  `i915drmkms` and `intelfb` are commented out of the kernel configs,
  so Intel machines keep the firmware framebuffer for now.
- bochs (`bochsdrm`, Linux's `drm/tiny/bochs.c`, GPL-only): QEMU's
  standard VGA and `bochs-display`.  It attaches, detaches and
  reattaches, and user space modesets through it: dumb buffers created,
  mapped with `mmap`, added as framebuffers and shown with `SETCRTC`.
  Its memory comes from the shmem GEM helpers
  (`drm_gem_shmem_helper.c`), in `drmkms`.  It is the test driver for
  the paths every driver shares (attach, minors, mode objects, GEM,
  mmap, modesetting, the console) without a GPU.  In a test VM,
  libvirt's `bochs` video model as the primary display puts the
  firmware console on it, which exercises the takeover; QEMU's
  `-device bochs-display` adds a second, non-console head.
- Console (M6): `register_framebuffer` attaches a `drmfb`, a genfb on
  the fbdev emulation's shadow framebuffer, under the driver's device;
  what the console draws reaches the display through genfb's damage
  hook and `drm_fb_helper_damage_area`.  A GPU driver takes the
  console over from the firmware framebuffer as on Linux: loaded after
  boot, its module glue detaches genfb from the functions it drives
  first; attached at boot, its probe stops the early console
  (`aperture_remove_conflicting_pci_devices`).  Its drmfb becomes the
  console.  If the probe then fails, genfb is attached again and gets
  the console back.  Core changes for this: vcons and genfb detach,
  a console wsdisplay that can be released, x86 giving the console's
  properties to whatever attaches to the console's PCI function.
- Console client (M9, `console=wscons`): in place of fbdev emulation,
  a DRM client of our own (`drm/drm_console.c`) keeps a dumb buffer on
  the outputs and attaches the same `drmfb` to it.  It fills DRM's
  "log" client slot, so `drm_client_setup` picks it with no change to
  `dist/`.  DRM calls its hotplug function at registration and on
  every output change; each call probes, sizes the buffer for the
  largest mode and the console for the smallest, and commits.
  - Mode: `video=` for the connector, else the firmware console's mode
    (efiboot's `gop`, from the `width`/`height` properties the
    aperture handover keeps with `is_console`) if the connector offers
    it, else the preferred mode.  The client gets the firmware mode
    picked by writing it into the connector's `cmdline_mode`, the
    field DRM fills from `video=`.
  - Resize in place: a new size means a new buffer; `drmfb_retarget`
    → `genfb_retarget` → `wsdisplay_resize` holds tty and console
    output, `vcons_resize` re-lays out every screen, and each terminal
    gets its new winsize and SIGWINCH, as `TIOCSWINSZ` would give.
    On output changes this happens only with `hw.drm2.console_follow`;
    otherwise the console keeps its first size, as Linux's fbcon does.
  - At run time: `sysctl -w hw.drm2.video=1280x800` re-reads every
    connector's option and lays the console out again.  Writable
    `hw.drm2.*` parameters have a sysctl handler that reports writes
    to drmkms (`drm_sysctl_changed`).  An empty value goes back to the
    firmware mode.
  - Settings at boot: `load=drmkms console=wscons video=...` in
    `boot.cfg`.  The boot loader passes the words after the module
    name as module properties; drmkms sets parameters from them.
- virtio-gpu (`virtiogpu`, Linux's `drm/virtio`, 2D): attached under
  virtio(4) through the compat layer's virtio bridge
  (`linux_virtio.c`, `linux_virtio_netbsd.c`).  Linux's virtqueue calls
  become virtio(4) slots with DMA maps loaded from the scatterlists'
  physical segments (a buffer entry from `sg_set_buf` walked page by
  page, in case it is kmalloc's scattered fallback:
  [Memory and DMA](Memory-and-DMA#runs-above-a-page)).  A request may
  carry 256 segments each way, and no more than its queue has entries,
  as the virtio standard requires: a longer one is refused with
  `E2BIG` ([Backlog](Backlog#compat-layer-gaps)).  vmalloc memory
  arrives page by page; a kmalloc'd command buffer is one run.  The segment arrays are
  per-queue scratch, too large for the stack, protected by the lock
  the driver already holds around a queue's operations, as Linux's
  virtqueue API requires of its callers.  The device's parent is its PCI function as a Linux
  `pci_dev`, so DRM and the console bridge see a PCI GPU.  Loading the
  module takes the device over from NetBSD's `viogpu` (which can detach
  now) or from genfb on the virtio-vga function, console included.
  User space modesets through it and the kernel console runs on it.
  3D (virgl, venus) needs a GL-capable virtio-gpu on the host and Mesa.
- ASPEED (`astdrm`, Linux's `drm/ast`): the display of server
  boards' management controllers, attached like bochsdrm.  Builds as a
  module and into a kernel, loads and unloads; untested on hardware
  (QEMU has no ASPEED device).  Its DisplayPort files (`ast_dp.c`,
  `ast_dp501.c`) are GPL only.  Porting it added I/O-port BARs to the
  compat layer's `pci_iomap` ([PCI](PCI)).
- vgem (Linux's `drm/vgem`, MIT): a DRM device with no hardware, for
  buffer sharing and fences from user space; module `vgem` or
  `pseudo-device vgem`.  On a faux device ([devices](Devices-and-drivers#faux-devices-a-device-with-no-hardware)).
  Tested by `tests/dev/drm/t_vgem`.  Porting it found a compat bug
  that panicked at close: `idr_for_each` handed callbacks the NULL
  entries Linux's walk skips.
- vkms (Linux's `drm/vkms`, GPL only): a display with no hardware —
  CRTCs driven by an hrtimer, planes composed in software, a writeback
  connector that captures the output.  Module `vkms` or
  `pseudo-device vkms`; options `hw.drm2.vkms.*`.  `vkms_configfs.c`
  is replaced (no configfs: only the default device).  Tested by
  `tests/dev/drm/t_vkms`, whose writeback case checks the composed
  frame pixel for pixel.
- **Driver parameters.**  Each Linux `module_param` records its module
  (`KBUILD_MODNAME`); drmkms's appear directly under `hw.drm2` (by the C
  variable's name, as upstream NetBSD had them), a driver's under
  `hw.drm2.<module>` by Linux's parameter name (`amdgpu.dc` is
  `hw.drm2.amdgpu.dc`).  A driver module registers its own and sets them
  from its module properties before its init runs (`load=vkms
  enable_overlay` in `boot.cfg`); built in, drmkms registers them all
  under the same names.  `DRM_SYSCTL_DEF` anchors the link sets so a
  module without parameters still has them.
- The rest: see
  [Plan: files, mmap, memory and attach](Plan-files-mmap-memory-and-attach).

## GPL-only sources: the switch (done)

Policy: GPL-only Linux DRM sources may be built; a switch selects a
GPL-free DRM, and the build says what is GPL.

- The Kbuild reader classifies each upstream source's license.
  GPL-only ones are listed in `files.drmkms`
  as `drmkms & !drm_no_gpl`, so a kernel with **`options DRM_NO_GPL`**
  leaves them out.  NetBSD replacements in `drm/` are always used.
- The same evaluation writes `sys/modules/drmkms/srcs.mk` (the module's
  upstream sources),
  GPL-only ones under **`MKDRM_GPL`** (default yes; mk.conf(5)).
- `vendor kbuild -g sys/external/bsd/drm2 drmkms` lists the GPL-only
  sources and whether a BSD
  replacement (`drm/<name>_nogpl.c`) exists.  Rewrites are never
  translations of the GPL source: the interface comes from the
  documentation (read through the comment filter) and from MIT callers.
- **Headers too.**  A GPL-free build also compiles GPL-only *headers*
  that MIT code includes (`drm_format_helper.h`, the GEM helper headers,
  `drm_of.h`, ...; a header with no licence notice at all is GPL-2.0,
  the kernel's default).  Their BSD replacements live in
  `include/nogpl/`, which only GPL-free builds put first in the include
  path (`makeoptions drm_no_gpl` in `files.drmkms`, `MKDRM_GPL=no` in
  the modules' `Makefile.inc`); GPL builds keep upstream's headers.  So
  a BSD header has to match upstream's *public* API only -- names,
  arguments, structure members drivers use -- and its implementation
  may differ inside.  (A replacement that shadowed upstream's in every
  build would have to declare upstream's internals exactly, for the
  GPL source compiled against it.)  To find the GPL-only headers a
  build compiles, read its `.d` dependency files and check each
  header's licence.
- Status: `drm_managed` replaced.  Still GPL-only in a core build: the
  GEM atomic, framebuffer, DMA and shmem helpers, the DMA fbdev
  helper, the bridge and simple-KMS helpers, the panel backlight
  quirks, and headers including `drm_format_helper.h`, `drm_of.h`,
  `drm_vblank_helper.h`, `drm_accel.h`.
- The module build notes when GPL DRM is built together with CDDL code
  (ZFS, DTrace).

A replacement that falls far behind is worse than none: the 5.6
`drm_gem_framebuffer_helper` replacement implemented 3 of 7.3's 12
functions and was removed; upstream's is built by default.

## Planned changes

- [Plan files mmap memory and attach](Plan-files-mmap-memory-and-attach) — files, mmap, memory and driver attach for the DRM port.
- [Plan Mesa 26](Plan-Mesa-26) — G1: Mesa 26 imported pristine, with build files generated from meson.
