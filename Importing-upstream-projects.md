*Part E, chapter 3 (Building and testing) · previous: [The GNU toolchain](GNU-toolchain) · [contents](Home) · next: [Testing](Testing)*

# Importing upstream projects

The large projects the system builds on (the Linux DRM drivers, LLVM,
libdrm, and later GCC and Mesa) are written by other people, change
every few months, and come with build systems of their own: Kbuild,
CMake, meson.  NetBSD builds everything with BSD make under
`build.sh`, cross-compiled, with no Python, CMake or meson on the
build host.  Two things therefore have to be true at once:

- the upstream source is kept exactly as upstream ships it, so that a
  new release is a diff to apply and not a merge of local edits; and
- the BSD make files that build it say what upstream's own build
  does: the same sources, the same flags per file, the same link
  order, the same generated files.

Doing the second by hand is how imports drift: a file added upstream
is missed, a per-file flag is forgotten, a link order changes which
static constructor runs first.  So the build files are *generated*
from upstream's build system, by tools a maintainer runs at import
time, and committed.  `build.sh` never runs them.  This chapter
explains how an import is made, what the tools read and write, and
how to show that the result builds what upstream builds.

The tools live in `tools/import/`: the command `vendor` and the
Python package `nbimport` (Python 3.11 or later, and git).  Each
module's docstring describes its part; `tools/import/README` has the
commands.  The rules for what may change in imported code, and why,
are in [Working with upstreams](Working-with-upstreams#local-changes-to-imported-code);
the DRM-specific parts are in [DRM integration](DRM-integration).

## Anatomy of an import

### The project and its `import.conf`

A *project* is the directory that holds an import: for Linux DRM,
`sys/external/bsd/drm2`.  Its `import.conf` (TOML, described in
`nbimport/config.py`) says what is imported from where:

```toml
name     = "linux-drm"            # vendor branch vendor/linux-drm
title    = "drm from Linux"       # what the import commit says
upstream = "https://..."          # where the source comes from
tag      = "v7.3.7"               # the imported tag; `vendor import`
commit   = "c75c928..."           #   updates both
dist     = "dist"                 # the pristine tree

[paths]                           # upstream path -> path under dist/
"drivers/gpu/drm" = "drm"
"drivers/gpu/buddy.c" = "gpu/buddy.c"

[license]
permissive = ['MIT', 'X11', 'ISC', 'BSD-[0-9A-Za-z.-]+', ...]
# allowlist = "file"              # non-permissive files allowed
```

`[paths]` keeps the import to what the build uses: directories or
single files, each mapped to a place under `dist/`.  A file the build
needs later is added here and imported, never copied in.  The rest of
the file describes how to read the project's build (for DRM, the
`[kbuild]` tables below).

### `dist/`: the pristine tree

`dist/` is byte-identical to the tag `import.conf` names.  Every file
is upstream's blob, so its git object id is upstream's.  Nothing local
goes there ([below](#local-changes-glue-outside-dist)).

### Local changes: glue outside `dist/`

Every project imported this way (Linux DRM, LLVM and compiler-rt,
Mesa) keeps its local changes out of `dist/`.  What the system needs
is done, in order of preference:

1. **In compatibility code** beneath upstream's, which upstream's code
   calls as it would call its own system's (for DRM, the
   [Linux compatibility layer](Linux-compatibility-layer)).
2. **In glue**: files of the tree's own outside `dist/`, wired into the
   build by its hand-written part.  For the generated library builds
   that is the `Makefile.inc` beside the generated Makefiles, which
   adds glue sources to a generated library or puts a `-D` on one
   upstream file so that a call it makes reaches a glue function.
   compiler-rt's `__libc_thr_*` interceptors and its static-asan
   destructor, Mesa's `compat/gallivm_libm.cpp` and libc's
   `unwind_register.c` around LLVM's libunwind are glue.
3. **In a replacement**, as a last resort: a file outside `dist/` that
   the build lists in place of the upstream one, with a comment saying
   why.  A copy goes stale silently: the next import changes the
   original, the copy keeps the old code, and nothing reports it.  A
   replacement that only needs to adjust around the upstream file
   `#include`s it, so it follows each import, and is called a wrapper.

The rule is what keeps an import cheap: merges of the vendor branch
stay free of conflicts, because `dist/` holds no local edits for them
to meet; `vendor verify` passes, so any difference it reports is a
mistake; and the diff between two vendor tags is upstream's change
alone.  The import's `README.aibsd` lists its glue and why each piece
exists.

### The vendor branch

An import is one commit on the branch `vendor/<name>` that replaces
`dist/` and changes nothing else, tagged `<name>-<tag>`
(`linux-drm-v7.3.7`).  The branch is merged into trunk.  Because
`dist/` never carries local changes, these merges never conflict, and
`git diff <name>-<old> <name>-<new>` is exactly upstream's change
between the two releases.

`vendor import` writes that commit with `git fast-import`, straight
into the repository's object store.  It reads upstream's tree from a
checkout of upstream (`-s $SRC`), takes the blobs under the mapped
paths, and builds the commit from them.  The work tree, the index and
the checked-out branch are not touched, so an import can be made in a
tree with work in progress.  Each file is checked against upstream's
object id as it is written, and the finished commit against the whole
upstream list.  The command then records the new tag and commit in
`import.conf`.

`vendor verify` is the check that keeps it so.  Without arguments it
compares `dist/` in the work tree with the vendor tag of the recorded
import; with `-s $SRC` it compares it with the upstream commit itself
and needs no vendor branch.  It lists every file that is changed,
missing, extra, or has another mode, and fails if there is one.  An
extra file matters as much as a changed one: Linux's own `.gitignore`
files would hide a file generated into `dist/`, and `verify` does not.

### Licenses

A file's license is the first `SPDX-License-Identifier` in its first
40 lines.  Without one, a notice there decides: "Permission is hereby
granted" (MIT), "Redistribution and use" (BSD), "Permission to use,
copy, modify" (ISC and the old X11 notices), or GPL text.  A file with
both GPL text and a permissive notice is GPL (a permissive part in a
GPL file), unless the text offers the GPL only as an alternative.

A license is permissive if one of its `OR` alternatives is made only of
permissive licenses: `GPL-2.0 OR MIT` is permissive, `GPL-2.0 AND MIT`
is not.  Which SPDX ids count is the project's choice (`[license]
permissive`, regular expressions).  The classes are `permissive`,
`gpl`, `gpl-syscall-note` (Linux uapi headers), `other`, and
`unknown` (no tag and no recognizable notice).

```sh
find sys/external/bsd/drm2/dist -name '*.[ch]' |
    tools/import/vendor license sys/external/bsd/drm2
... | tools/import/vendor license -s sys/external/bsd/drm2   # counts
```

The first form prints every file that is not permissive and fails if a
GPL or `other` file is not in the project's allowlist.  Feed it the
files the build compiles, not the whole tree.

The allowlist is for projects that are permissive as a whole.  Linux
DRM is the other case: it has GPL-only files throughout, and the
policy is that they may be built behind a switch.  There the build
files carry the gate.  The Kbuild reader classifies every source, and
the emitter marks GPL-only ones: `drmkms & !drm_no_gpl` in a config
file, so a kernel with `options DRM_NO_GPL` leaves them out, and
`.if ${MKDRM_GPL:Uyes} != "no"` in a module's `srcs.mk`.  `MKDRM_GPL`
(mk.conf(5)) is also a [component](#components-and-presets) that owns
the DRM drivers that are GPL only.  `vendor generate` reports any built
source that is neither permissive nor GPL, and any build file that is
not permissive, so a new license in a new release is seen.  See
[DRM integration](DRM-integration#gpl-only-sources-the-switch-done)
for the GPL-free fallbacks.

### Generated files say so

Every generated file, or generated part of a hand-written file, starts
with a line naming the command and the target:

```
# Generated by tools/import/vendor generate (linux-drm v7.3.7) for amdgpu; do not edit.
...
# End of generated part for amdgpu.
```

The end line exists only in a config file, where several generated
parts sit between hand-written text (`drm/files.drmkms` has two).  A
generated file is never edited by hand: change the description in
`import.conf`, the glue, or the generator, and generate again.  It
also holds no path of the machine that generated it; the readers
refuse any flag or argument that would carry one.

## The build description

Between reading a build system and writing BSD make files sits one
data structure, `nbimport/desc.py`.  Every reader writes it and every
emitter reads it, so an emitter does not care which build system a
target came from, and a reader does not care what it will become.
Paths in it are relative to the project's `dist/` (or to the upstream
source root), so it does not depend on where the tree is checked out.

**Target**: one thing upstream builds.  Its `kind` is `kmod` (kernel
code: a NetBSD driver and its module), `lib` or `prog`.  It has a
`name` (the NetBSD name: config(5) attribute and module, or library or
program name), its `sources` in upstream's order, its flags, and
`buildfiles`: the upstream build files read to make the description,
each with its license, so the license of the build logic is checked
too.  A `lib` or `prog` also has:

- `langflags`: named flag sets.  Per language the set most sources
  share is named after the language (`C`, `CXX`, `ASM`); a source with
  more flags keeps the extra ones as its own; a source that lacks some
  of them gets a set of its own (`CXX_2`, ...).
- `libs` (libraries of the same build, in link order, repeated where
  upstream repeats them), `libkinds` (static or shared for each),
  `syslibs`, `ldflags`, and `linklang` (whose driver links it).
- `static`, `shared`, and upstream's version.
- `kept`, `built`, `rules` and `importgen`: the build-tree files it
  reads, described [below](#three-kinds-of-build-tree-files).

**Source**: one compiled file.  `path` is the upstream file; `name` is
the name the NetBSD build gives it (its basename, or a wrapper's name
when the basename would clash); `flags` are upstream's per-file flags;
`license` and `cls` are its license and class.  A source may also be
`skip`ped (with the reason, so the list records it), `missing`, built
through a `replacement`, or have a `fallback`: a GPL-free file a build
without GPL code uses in its place.

**Rule**: a build-time command: the `outputs` it makes, the `tool` it
runs (a program of the same build), the directory it runs in, its
`args`, and the `inputs` it reads.  Paths in a rule are marked: `@S/`
in the source tree, `@B/` in the build tree.

## Readers

A reader runs upstream's build system, or lets the maintainer run it,
and describes what it built.  The principle is the same for all three:
ask the build system what it does rather than parse its input files,
and refuse what cannot be carried over faithfully rather than guess.

### Kbuild: Linux kernel code

`nbimport/kbuild.py` reads Linux's makefiles with GNU make itself.
`import.conf` describes each driver:

```toml
[kbuild]
sys = "../../.."                         # sys/, relative to the project
tree = "drm"                             # the Kbuild tree, under dist/
kconfig = ["include/linux/kconfig_netbsd.h"]

[kbuild.drivers.radeon]
units = ["radeon:radeon-y"]              # directory : variable
kconfig = ["radeon/kconfig_radeon.h"]
```

**Kconfig selection.**  Linux decides what to build from `CONFIG_*`
options.  The project's Kconfig headers (C headers that
`#define CONFIG_FOO 1`) are the configuration; the reader runs them
through the C preprocessor with the architecture's predefined macros
(so a header can choose per architecture), and passes `CONFIG_FOO=y` for each defined
as 1 and `CONFIG_FOO=<n>` for a number.  GNU make then evaluates each
unit directory's `Kbuild` (or `Makefile`) with those variables, so
the lists follow Linux's own conditionals.  Per-file flags
(`CFLAGS_<object>`, minus `CFLAGS_REMOVE_<object>`), the directory's
`ccflags-y` and `subdir-ccflags-y`, and `MAKEFILE_LIST` (every makefile
read, whose licenses go into the description) come with it.
`makeenv` adds variables, and `flagmap` maps placeholders to make
text: amdgpu's display code wants Linux's floating-point flags, which
the evaluation sets to `@FPU@` and the emitter turns into
`${AMDGPU_CC_FLAGS_FPU}`.

**Composite objects.**  A unit's objects are expanded as Kbuild does:
an object `X.o` with `X-y` set stands for the objects of `X-y` (a
composite object, which is how Linux makes a module out of many
files), and entries that are not objects (subdirectories) are dropped.

**Clashing basenames.**  NetBSD's kernel build names objects by
basename, and a module build finds sources by `.PATH` search.  Two
`display.c` files would collide.  So a source gets a wrapper name when
its basename repeats among the `.c` files of the built sources'
directories (`.PATH` would find the wrong one), or is already a file
of the kernel outside this driver's own `files.<driver>` (another DRM
driver, or anything else, since a kernel may build both).  The
wrapper's name is the driver's flag and the source's path:
`amdgpu_display_dc_link_hwss_link_hwss_hpo_frl.c` for
`amd/display/dc/link/hwss/link_hwss_hpo_frl.c`, and it is one line:

```c
#include "../../dist/drm/amd/display/dc/link/hwss/link_hwss_hpo_frl.c"
```

The names are stable: a later run sees the other drivers' wrapper
names, not the clashing basenames, so adding a driver does not rename
another's files.

**The `drm` style.**  The DRM core is kernel code NetBSD keeps closer
to its own build, with `style = "drm"`: sources sorted by path,
`extra` sources listed first (`gpu/buddy.c`, which lives outside
`drivers/gpu/drm`), no renaming, and a `local` directory that mirrors
the tree.  `drm/<path>` replaces the upstream source of the same path
(or wraps it, if it includes it), and `drm/<name>_nogpl.c` is a
GPL-free fallback for a GPL-only one.  A `skip` table lists sources
not built, each with its reason; they appear in the generated list
commented out, so a reader of `files.drmkms` sees what is left out and
why.

**Refusals.**  The reader stops on an object outside the tree, an
entry that is not an object, per-file flags with quotes, a listed
object with no C source (assembler or generated code needs a decision,
not a guess), and two built sources that would get the same name.

### CMake: the file API and ninja

`nbimport/cmake.py` reads a build tree CMake configured with the Ninja
generator.  Before configuring, the maintainer writes a file-API query
into the build directory; CMake then leaves a *reply*: every target,
its sources, its compile groups (flags, defines, include directories
per language) and its link line, as JSON.  That is what CMake decided,
after all its logic ran, which no reading of `CMakeLists.txt` could
reproduce.

What the reply does not say comes from ninja (`nbimport/ninjagraph.py`,
shared with the meson reader):

- **Link order.**  The file API lists a target's own sources before
  those of the object libraries it uses; the link itself may not.
  Order matters: it decides which static constructor runs first and
  which copy of a COMDAT group is kept.  `ninja -t query` gives the
  link edge's inputs in the order the linker sees them, and the
  sources are put in that order.
- **What made each build-tree file.**  A header in the build tree may
  be a copy of a source file (mapped back to its source directory), a
  file the configure step wrote (kept), or the output of a build-time
  command (built).  The graph tells which.
- **What each compile and command read.**  After a build, `ninja -t
  deps` lists the headers each object read, so the kept and built
  files of a target are the ones it uses, not everything in an include
  directory; `-t commands` gives each custom command's command line.

A static and a shared CMake target that build the same sources and
differ only in `-fPIC` (and CMake's `-D<target>_EXPORTS`) become one
`lib` target, since BSD make builds both from one Makefile and adds
`-fPIC` itself.  `-t TARGET` reads only some targets and what they
link with.

### meson: introspection and ninja

`nbimport/meson.py` reads a tree meson configured (with a cross file
for the target) and built.  meson's introspection data
(`meson-info/intro-targets.json`) gives the targets and each source's
compile parameters; ninja gives the rest, as for CMake.  What differs:

- meson's compile parameters hold absolute include paths and project
  arguments such as `-include <builddir>/config.h`; build-tree paths
  become kept or built references, source-tree paths relative ones.
- The source of each object is taken from ninja's compile edge, not
  from meson's object naming.
- `link_with` libraries appear as build-tree paths on the link line
  and become `libs`.  `--start-group`, `-soname`, `$ORIGIN` and
  build-tree rpaths, and `-fuse-ld` are left to BSD make.
- `both_libraries` (a static library made of a shared library's
  objects) becomes one library, static and shared.
- `link_whole` of a static library into another puts the inner
  library's objects into the outer archive, and ninja's link line
  lists them from the inner library's objects directory
  (`<archive>.p/`).  BSD make archives only a library's own objects,
  so the outer library instead **carries** the inner ones
  (`Target.carries`): whatever links it links them right after it,
  whole where it links the carrier whole, transitively, and the inner
  libraries count as dependencies of the outer one.
- A custom target whose command runs no program of the build (a
  Python generator, such as libdrm's `gen_table_fourcc.py`) cannot run
  under `build.sh`; it is run at import time instead (next section).

### Why ninja

Both readers trust ninja's graph and logs over the generator's own
description because ninja is what actually ran.  The graph is the
build: every edge, its inputs in order, its command.  The deps log is
what the compiler reported reading.  Reading those makes the
description a record of a real build of the tag, which is also what a
proof compares against.

### What the readers refuse

A reader stops, naming the target and file, rather than write
something that might be wrong:

- a flag or command argument holding a path of the configuring machine
  (generated Makefiles are committed and must build anywhere);
- a source it cannot match to exactly one object of the link;
- a build-tree file that no single command makes, or a command that
  does more than one thing, or one run by something that is not a
  program of the build (except the import-time generators above);
- a command reading a file outside the source and build trees;
- a shared library with no version, or one linked both static and
  shared.

## Three kinds of build-tree files

Upstream builds read files that are not in the source tree.  Each kind
is carried over differently, and the description keeps them apart.

**Configured files** (`kept`, `@K/`).  What the configure step wrote:
`config.h`, libc++'s `__config_site`, CMake's `configure_file` and
meson's `configure_file` outputs.  They depend on the configuration and
the target, not on the build, so they are copied once, at import time,
into `OUTDIR/kept/`, committed, and found through
`${IMPORT_KEPTDIR}`; in an output merged for several ports, the few
that differ per port are under `kept-<arch>/`, found through
`${IMPORT_KEPTDIR.md}` ([One output for every
port](#one-output-for-every-port)).  The configure command line is recorded with
them; to remeasure them when libc changes, see
[Configure results kept in the tree](Working-with-upstreams#configure-results-kept-in-the-tree).

**Import-time generated files** (`importgen`).  Outputs of commands
`build.sh` cannot run, because they need Python or another tool the
build host does not have.  The maintainer's build already ran them;
their outputs are kept like configured files, and the description
records the command (`vendor meson -l` prints it as "made at import"),
so the next import can run it again.

**Build-time files** (`built`, `rules`, `@O/`).  Outputs of a program
of the same build: TableGen's `.inc` files from `llvm-tblgen`.  These
change with every source change, so they are made during the build.
The emitter writes a make rule in the Makefile of each target that
reads them: it runs `${IMPORT_TOOL.<prog>}` (set in the hand-written
`Makefile.inc`, normally to the host tool the same import builds) in
the object directory, with source paths through `${IMPORT_SRCDIR}`, and
lists the outputs in `DPSRCS` so they exist before any object is
compiled.  The rule's inputs come from ninja's deps log, so the tree
must have been built.

A command that makes several files is one rule with all its outputs.
Written as one rule per output, `make -j` would run the command once
for each, at the same time, writing the same files.

## Emitters

### kernmk: config files and module lists

`nbimport/kernmk.py` turns a `kmod` target into three things:

- the generated part of `<driver>/files.<driver>`: `makeoptions` lines
  for the directory-wide flags (`"CPPFLAGS.amdgpu"+="-I..."`,
  `"CWARNFLAGS.amdgpu"+=...`), one `file` line per source, and
  per-file warning and compiler options;
- `sys/modules/<driver>/srcs.mk`: the same for the module's
  `Makefile`, with `SRCS+=` lines;
- the wrappers in `<driver>/renamed/`, one per renamed source.

`splice` puts a generated part into its config file between the
header line and the end line, keeping the hand-written text around
it.  In the `drm` style, replacements and wrappers are listed in place
of the upstream source (`# NetBSD replacement`), GPL-free fallbacks
under `drm_no_gpl`, skipped sources commented out, and directory-wide
flags are left to the hand-written head of the file.

`vendor generate` writes all of a project's generated files;
`vendor generate -c` only compares them with what the generators make
now and fails on a difference.  `vendor kbuild` shows one driver for
any architecture: `-l` its sources (kind, path, built name, flags),
`-f` and `-m` its `files.<driver>` part and `srcs.mk`, `-b` the build
files read and their licenses, `-g` the GPL-only sources and their
fallbacks.  The committed lists are x86_64's; the DRM core, radeon and
nouveau have the same lists on aarch64, amdgpu does not (its display
code's floating-point files are x86-only).

### bsdmk: library and program Makefiles

`nbimport/bsdmk.py` turns a `lib` or `prog` target into one Makefile
using `<bsd.lib.mk>` or `<bsd.prog.mk>` (`<bsd.hostlib.mk>` and
`<bsd.hostprog.mk>` with `-H`, for tools that run on the build host,
static only), in a directory named `lib<name>` or `<name>`.  A
generated top `Makefile` lists the directories in `SUBDIR`, in levels
separated by `.WAIT`: each after the libraries it links with and the
tools its rules run.  The directory's `Makefile.inc` is written by hand,
once per import: it sets `IMPORT_SRCDIR` (the upstream source root),
`IMPORT_KEPTDIR` (the kept files) and `IMPORT_TOOL.<prog>`.

**Flags per file.**  Upstream's flags reach each source through
`CPPFLAGS.<file>` (`-D`, `-I`) and `COPTS.<file>` (the rest), set from
variables per flag set (`UPSTREAM_CXX_CPPFLAGS`, `UPSTREAM_CXX_COPTS`).
BSD make applies both to C, C++ and assembler sources, after its own
flags, so upstream's choices win, and a library mixing languages keeps
each language's flags.  Libraries of the same import are linked from
`${.OBJDIR}/../lib<name>`.

**Object order.**  A library sets `LIBKEEPORDER=yes` (see
`share/mk/bsd.README`): the archive keeps upstream's object order, and
the shared library is linked from the whole archive in that order,
which is the link order the reader took from ninja.

**Search paths per suffix.**  make finds a source by its object's
name: for `foo.o` it tries `foo.s`, `foo.S`, `foo.c`, ... in
`.SUFFIXES` order, each along its search path.  Upstream trees hold
same-named files for other architectures (compiler-rt has
`builtins/ashldi3.c` and `i386/ashldi3.S`, and a generic and an x86_64
`floatdidf.c`), so a single `.PATH` would build the wrong one.  The
emitter writes one search path per suffix (`.PATH.c:`, `.PATH.S:`),
holding only the directories of sources with that suffix, ordered so
that each source is found before any other file of its name.  It
checks the order against the source tree and fails when none works.

**Clashing objects.**  Sources of one target whose objects would share
a name (two `Types.cpp` in `llvm-tblgen`; `a.c` and `a.S`, which both
make `a.o`) are built, all but the first, through a wrapper beside the
Makefile, named `<directory>_<name>`, that `#include`s the upstream
file by its path from the source root.  A `.s` source cannot be
wrapped (it is not preprocessed), which the emitter reports.

**Sources in subdirectories.**  `SRCS` may name a file in a
subdirectory of the source directory (`SRCS+= main.cpp cli/main.cpp`,
as kyua's Makefile does).  Its object keeps the path
(`cli/main.o`): `bsd.prog.mk` and `bsd.lib.mk` create the object
directory's subdirectories while reading the Makefile (when the object
directory is not the source directory), the compile rules name the
object with `-o ${.TARGET}`, and `bsd.dep.mk` passes `-MT cli/main.o`
to mkdep so that each object's dependencies stay its own.  Per-file
flags are still looked up by the file's base name
(`COPTS.${.IMPSRC:T}`), so `COPTS.main.cpp` applies to both sources
above.

**Quoting.**  Some upstream flags hold shell syntax:
`-DTABLE="/usr/share/x"` must reach the compiler with its quotes.  make
passes a variable's text to the shell after expanding it, so the
emitter quotes such a flag for the shell, then doubles every `$`
(which make would expand) and escapes every `#` (which starts a make
comment even inside quotes).

**Warnings.**  The Makefiles set `NOGCCERROR` and `NOCLANGERROR`:
imported code builds with upstream's warning flags and upstream's
choice of which warnings are errors.  NetBSD's `-Werror` is for its own
code; on someone else's code it turns every new compiler warning into
a broken build.

**Library versions.**  A shared library's version is NetBSD's, in a
`shlib_version` file beside the Makefile (`bsd.lib.mk` reads it).
NetBSD numbers its libraries by its own ABI rules: libdrm is
`libdrm.so.3` here and `libdrm.so.2` upstream.  The generated Makefile
names upstream's version only in a comment.  `vendor` writes a
`shlib_version` only for a library that has none, starts it from
upstream's version, and says so; for a library NetBSD already ships,
NetBSD's existing file goes there instead.  From then on it is
maintained by the rules in
[Numbered ABI spaces](Numbered-ABI-spaces#shared-library-versions),
never regenerated.

### An option that follows a build switch

Most configure options are fixed at import.  A meson option that only
sets macros and picks sources can instead follow an `MK` switch:
`[meson.NAME.switch.MKVAR]` (`nbimport/config.py`) lists the compile
flags that differ, each with its value when the variable is `no`, and
the sources compiled only otherwise.  The import is configured with
the switch on; the Makefiles hold both settings: such a flag is
written in its place as `${${MKVAR:Uyes} != "no":?<on>:<off>}`, such a
source inside the same condition, in upstream's order.  `vendor`
refuses a description no Makefile uses.  The description is checked
against meson by configuring the other setting and comparing the two
trees' `intro-targets.json` (every target's sources and parameters):
they must differ in exactly what the table lists.  Mesa's
`video-codecs` is the case: `MKMESA_PATENT_CODECS=no` builds
`video-codecs=all_free` from the Makefiles of `video-codecs=all`.

**Files made for installing.**  A file an import-time command makes
for installing -- a Vulkan driver's manifest -- is kept and installed
with the configuration's other files; an installed configured header
is kept, not refused.

**Paths on the target.**  An argument of the recorded CMake command
holding an absolute path is refused as a path of the configuring
machine, unless it is the install prefix, one of CMake's
`CMAKE_INSTALL_*DIR`, or an option named in `target_paths`: a path on
the target, searched at run time (the Vulkan loader's
`FALLBACK_DATA_DIRS`).  A recorded run path loses its empty elements
(the current directory) as well as its build-tree ones: vulkaninfo's
was `/usr/X11R7/lib:`.

### One output for every port

A project built for several ports would otherwise need one generated
tree per `MACHINE_ARCH`, almost all of it identical.  A CMake
configuration in `import.conf` (`[cmake.NAME]`) with `merge = true` is
instead run once per port, and each run is merged into one output
directory (`tools/import/nbimport/archmerge.py`).

**Configuring per port.**  `vendor cmake -c NAME` reads the port from
the environment the toolchain file reads (`NETBSD_TOOLDIR`,
`NETBSD_SYSROOT`, `NETBSD_TRIPLE`, `NETBSD_ARCH`), and replaces
`@NETBSD_TRIPLE@` in the configuration's arguments with the port's
triple, so one configuration serves every port
(`-DLLVM_HOST_TRIPLE=@NETBSD_TRIPLE@`).  It sets `SOURCE_DATE_EPOCH`
to the time of the last commit of the `dist/` tree, so dates a build
writes into its outputs (Sphinx's man pages) are the same in every
port's run and in every rerun, and do not show up as differences.

**Which port a branch tests.**  The branches test `${IMPORT_ARCH}`,
which the tree's hand-written `Makefile.inc` sets: normally
`MACHINE_ARCH`, but in a compat build the port of the *libraries*
being built, not of the build (`LLVM_MACHINE_ARCH`, `i386` when amd64
builds its 32-bit libraries; see
[32-bit libraries on amd64](32-bit-libraries-on-amd64)).  Testing
`MACHINE_ARCH` there would give 32-bit libraries x86_64's sources and
flags.  Older merged Makefiles with `${MACHINE_ARCH}` conditions are
still read.

**Merging Makefiles.**  For each Makefile, `merge()` aligns every
port's version on the lines that all of them share (the *anchors*,
found by `difflib` against the first port's).  Between two anchors,
where the ports' lines are not all the same, it writes one branch per
distinct text, each naming the ports that have that text:

```make
.if ${IMPORT_ARCH} == "x86_64"
LDFLAGS+=	... '-Wl,-rpath,$$ORIGIN/../lib:$$ORIGIN/../lib/x86_64--netbsd'
.elif ${IMPORT_ARCH} == "i386"
LDFLAGS+=	... '-Wl,-rpath,$$ORIGIN/../lib:$$ORIGIN/../lib/i486--netbsdelf'
.endif	# IMPORT_ARCH
```

A port whose text there is empty gets no branch.  Two rules keep the
result correct:

- **A difference may not split a conditional or loop.**  Each branch
  must open and close as many `.if` and `.for` as it holds, and hold
  no `.else` or `.elif` of a conditional it did not open; otherwise
  the merge refuses, since the resulting Makefile would nest wrongly.
- **The merge must be reversible.**  `project(lines, arch)` recovers
  one port's own Makefile from a merged one: the shared lines, and of
  each `.if ${IMPORT_ARCH} ...` block only the branch that names the
  port.  The `\t# IMPORT_ARCH` comment on `.endif` marks the blocks
  the merge made, as opposed to the project's own conditionals.  A
  port's own output may not contain such a block.

**Running a port again.**  The file `arches` in the output lists the
ports merged, in the order their branches take.  A run for one port
projects the merged tree back to every other port's own output,
replaces this port's with the new one, and merges them all again.
So rerunning one port (a new flag, a new LLVM release built for it
first) changes only its own lines and keeps the others'.

**Kept files.**  A configured file must be the same for every port,
or the merge refuses: a difference there is a configuration
difference that no Makefile condition can express.  The files that
must differ, typically a header naming the triple, are listed in the
configuration's `per_arch`; each port keeps its copy in
`kept-<arch>/` beside the common `kept/`, and the Makefiles reach them
as `${IMPORT_KEPTDIR.md}`, which the hand-written `Makefile.inc` sets
to `${IMPORT_TOP}/kept-${IMPORT_ARCH}`.  A port whose run produces
other targets or other files than the ports merged before is refused
as well.

**Compat builds.**  Two more mechanisms serve the compat pass, where
a 32-bit library is installed in its library directory's `i386`
subdirectory:

- **The `@MLIB@` mark.**  The meson reader marks every directory named
  `lib` that the build names as an installed location: in `-L`, in run
  paths and `-rpath-link`, and in `-D...="/abs/path"` macros naming
  where the installed system keeps something (libgbm's backend
  directory, the DRI driver directory, where the last `lib` component
  of each `:`-separated path gets the mark).  The emitter turns the mark
  into `${MLIBDIR:D/${MLIBDIR}}`, empty in a native build and `/i386`
  in a compat one, and adds the same suffix to `LIBDIR` of a target
  installed in a `lib` directory.  One generated Makefile thus installs
  and links right in both builds.
- **The `compat` key.**  A configuration's `compat` list names the
  targets a compat build makes (LLVM: `["LLVM"]`, `libLLVM.so`
  alone).  `vendor` closes the list over the libraries they link and
  the tools their rules run, and writes the top Makefile's `SUBDIR`
  as `.if defined(MLIBDIR)` with that closure, `.else` the full
  list.  The compat pass builds no programs and installs no headers.

**Configure so that what differs is what must.**  Every difference the
configuration does not need costs a branch, or makes the merge
refuse.  LLVM, for example, adds `-D_FILE_OFFSET_BITS=64
-D_LARGEFILE_SOURCE` on a 32-bit target; NetBSD's `off_t` is 64 bits
on every port and its headers test neither, so
`-DLLVM_FORCE_SMALLFILE_FOR_ANDROID=ON` (named for Android, but it
decides only this) leaves them out and the ports' flags stay one.

## Proving an import

A generated build is only useful if it builds what upstream builds.
The proof compares the result of the generated Makefiles with
upstream's own build of the same tag, for the same target:

- **Objects.**  The same object files, from the same sources.
- **Symbols.**  The same global and static symbols per object; for a
  shared library, the same exported symbols.
- **Code.**  The same object code: each object's disassembly with its
  relocations (`llvm-objdump -dr`), without addresses and symbol
  names in branch targets, which differ only by layout.
- **Link order.**  The order of objects in each shared library and
  program equals the inputs of ninja's link edge for it.
- **Dynamic section.**  The same `SONAME` and `NEEDED` libraries.  For
  this the `shlib_version` files are started from upstream's version,
  so the sonames are comparable; the committed ones are NetBSD's.

Some differences are expected and are not errors:

- NetBSD builds static libraries position-independent when `MKPIE` is
  on, which makes some read-only data writable; static libraries are
  compared with `MKPIE=no`, or against upstream's compile with
  `-fPIE` added.  Library objects also have their local symbols
  stripped, and C objects carry a CTF section
  ([C++ runtime libraries](Cxx-runtime-libraries#netbsds-library-build-is-not-cmakes)).
- Archives built by BSD make hold non-PIC objects where meson's hold
  PIC ones; the members and global symbols are what is compared.
- Host tools differ in their large-file calls (`stat` against
  `stat64`): NetBSD's host flags select the large-file interfaces
  their own way.  Everything else in their libraries is the same
  code.

Proved this way: LLVM 23's libunwind, libc++abi, libc++ and the
compiler-rt builtins for x86_64 (CMake reader), `llvm-tblgen` and
`llvm-min-tblgen` as host tools (with byte-identical output), and
libdrm 2.4.134's core, amdgpu, radeon and nouveau libraries (meson
reader).  For Kbuild, the generated DRM lists were checked equal to
the hand-kept lists they replaced, for x86_64 and aarch64, and `vendor
generate -c` keeps the committed lists equal to what the reader makes.

## Components and presets

The default system builds everything: full strength.  A lighter
system is chosen by switching off coarse parts of imported projects,
and those switches are *components*.

A component is an `MK` variable declared in the project's
`components.toml`, next to its `import.conf`:

```toml
[MKDRM_AMDGPU]
description = "amdgpu, for AMD GPUs from GCN 1.0 on, and its firmware"
needs   = ["MKDRM"]            # components it needs, of any project
presets = ["desktop"]          # presets that include it
modules = ["amdgpu"]           # kernel modules it owns
follow  = ["MKAMDGPUFIRMWARE"] # switches that default to "no" with it
default = true                 # on when nothing selects (the default)
```

Components are coarse on purpose: one for the DRM core, one per
driver, one for the GPL-only code; for LLVM, roughly one per
subproject.  A component per library would leave the user with
hundreds of switches and their dependencies to get right.

The presets are listed in `tools/import/presets.toml`: `minimal`,
`server` and `desktop`.  `PRESET` names one or more, which add up;
components in none of them are off.  An empty `PRESET` is the same as
none.

### How a setting is settled

`vendor components` reads every `components.toml` and `presets.toml`
and writes `share/mk/bsd.components.mk`: each component's description,
default, transitive needs and dependents, follow switches, and the
architectures whose standard kernel needs them; and each preset's
members.  A component needed by one in a preset is in the preset too.
Cycles are refused.  `<bsd.own.mk>` reads the file and settles each
component before the other `MK` defaults:

1. Its value is the explicit setting (`mk.conf`, `build.sh -V`, the
   command line), else `yes` or `no` by `PRESET` if `PRESET` is set,
   else its default.  An unknown preset is an error naming the known
   ones.
2. For every component set explicitly to `no`, each component that
   needs it is turned off too, unless that one was itself set
   explicitly to anything but `no`: then the build stops with an error
   naming both (`MKDRM=no MKDRM_RADEON=yes`).
3. For every enabled component, what it needs is turned on.
4. For every disabled component, its `follow` switches default to
   `no` (`?=`, so an explicit setting stays as set).

Explicit beats `PRESET`, and `PRESET` beats the default, so a
`PRESET=server` build can still add one driver by naming it.

`make -f distrib/sets/mkvars.mk components` prints each component,
its value and why: `set`, `PRESET=...`, `default`, `needs X`,
`needed by Y`.

### Firmware and the standard kernel

A driver's firmware (`MKAMDGPUFIRMWARE`, see [Firmware](Firmware))
follows its component, with one exception.  Kernel configurations are
not components, and the standard kernels compile some drivers in:
radeon and nouveau in amd64 `GENERIC`, for example.  Such a kernel
finds the device whether or not the module is built, and would fail
to start the driver without its firmware.  So the generator reads
`GENERIC` and `GENERIC64` of each architecture for `driver* at` lines
of the component's modules, and where the standard kernel has one, the
firmware switch does not follow (`_COMPONENT_INKERNEL.<component>`
lists those `MACHINE_ARCH`es).  A kernel of another configuration
with a driver compiled in needs its firmware switch set explicitly.

### Set lists

Each `MK` variable is already a set-list keyword: the set tools derive
the keyword from the variable's name (`MKDRM_AMDGPU` gives
`drm_amdgpu`), and an entry carrying it is installed only when the
variable is on.  So a component's files leave the sets with it once
their entries carry its keyword.  `vendor components -c` checks this:
every set-list entry of a module a component owns carries that
component's keyword, no other entry carries it, and
`bsd.components.mk` is what the generator makes now.  See
[Building](Building#set-lists-and-mtree) for the lists themselves.

## Step by step

The commands below use placeholders: `$SRC` is a git checkout of
upstream that has the tag, `B` a build directory, `OUTDIR` the
directory the Makefiles go to, `<name>` the project's name.

### A new Linux DRM release

```sh
# 1. The tag, in a checkout of upstream (stable tags come from
#    linux-stable).
git -C $SRC fetch --no-tags <upstream> tag vX.Y.Z

# 2. The import: a commit on vendor/linux-drm, tagged
#    linux-drm-vX.Y.Z; import.conf now names the new tag.
tools/import/vendor import -s $SRC sys/external/bsd/drm2 vX.Y.Z

# 3. Merge it, and commit import.conf with the merge.
git merge --no-ff linux-drm-vX.Y.Z
git commit --amend -- sys/external/bsd/drm2/import.conf

# 4. The build lists from the new Kbuild files.
tools/import/vendor generate sys/external/bsd/drm2
```

Then read what `generate` reported: build files that are not
permissive, and built sources that are neither permissive nor GPL.
`vendor kbuild -g sys/external/bsd/drm2 <driver>` lists the GPL-only
sources and which have fallbacks.  Fix the compatibility layer and
the glue for the new release (the work proper; see
[DRM integration](DRM-integration)), build, and finish with the
checks, which are also what review and CI run:

```sh
tools/import/vendor verify sys/external/bsd/drm2
tools/import/vendor generate -c sys/external/bsd/drm2
```

Update the `Current import` line in `drm2/README`.  A new upstream
file the build needs goes into `[paths]`, followed by another import;
a new driver gets a `[kbuild.drivers.<name>]` table, a hand-written
head for its `files.<name>`, and a module `Makefile` that includes the
generated `srcs.mk`.

For a project's first import, create the vendor branch at the trunk
commit the import should follow: `git branch vendor/<name> <commit>`.

### A CMake or meson project

```sh
# Configure for the target, recording the command line.  For CMake,
# write the file-API query first, and use the Ninja generator.
python3 -c 'from nbimport import cmake; cmake.query_dir("B")'
cmake -G Ninja -S $SRC/<subdir> -B B -DCMAKE_TOOLCHAIN_FILE=... ...
#   or
meson setup --cross-file <target>.ini -D... B $SRC

# Build it: the readers need ninja's logs.
ninja -C B

# Look at what the reader sees, then write the Makefiles.
tools/import/vendor cmake -l B $SRC            # or: vendor meson -l
tools/import/vendor cmake [-H] [-t TARGET] -e OUTDIR B $SRC
```

`-l` lists each target: its kind and version, its number of sources,
what it links with, its kept and built files, and what was made at
import time.  `-e OUTDIR` writes a directory per target with its
Makefile and wrappers, the kept files under `OUTDIR/kept/`, and the
top `Makefile`.  Then:

1. Write `OUTDIR/Makefile.inc` (`vendor` says so if it is missing):
   `IMPORT_SRCDIR`, `IMPORT_KEPTDIR`, and an `IMPORT_TOOL.<prog>` for
   each tool a rule runs.
2. Check every `shlib_version` `vendor` reported as new: for a library
   NetBSD already ships, put NetBSD's file in its place.
3. Commit the configure command line or cross file beside the kept
   files.
4. Prove the result against the ninja build, as
   [above](#proving-an-import).
5. Commit the import, the generated files and the hand-written ones
   together with the merge.

For a NetBSD target served by one `[cmake.NAME]` with `merge = true`,
run `vendor cmake -c NAME` once per port, with that port's
`NETBSD_*` environment; each run merges into the same output
([One output for every port](#one-output-for-every-port)), and a
merge that refuses names the file and the reason.

### A new component

Add a table to the project's `components.toml` (its `needs`,
`presets`, `modules`, `follow`), give the set-list entries of its
modules its keyword, describe it in mk.conf(5), then:

```sh
tools/import/vendor components       # writes share/mk/bsd.components.mk
tools/import/vendor components -c    # set lists and generated file agree
tools/import/vendor components -l    # each component, its needs and modules
make -f distrib/sets/mkvars.mk components
```

Check the file lists of the default build (unchanged but for
`bsd.components.mk`), of the component switched off (exactly its
files gone), and of each preset.

The tools' own tests run with
`python3 -m unittest discover -s tools/import/tests`; the component
tests need a BSD make (`bmake`, `nbmake`, `$BMAKE` or
`$TOOLDIR/bin/nbmake`).

## Not handled yet

- **Objects whose flags changed.**  An object file does not depend on
  the Makefile that holds its flags, so when a regeneration of the
  generated Makefiles (Mesa's, for one) changes only `-D` flags, make
  keeps the old object.  Mesa's list of render-only drivers that a
  display-only device may be paired with is built from `-DGALLIUM_*`
  flags: with a stale object the list is empty and the pairing
  silently does nothing.  Until the build handles it: after
  regenerating, remove objects older than their directory's Makefile
  (or clean the generated project's object directories) before
  building ([Backlog](Backlog#build-tooling)).  And `install` keeps a
  file's build time, so "newer than" does not find what an install
  changed: compare contents.

- **Generated sources.**  Compiled files that a command makes at build
  time (as opposed to headers) are not carried over by the meson
  reader.  Mesa needs them; they come with the Mesa import (G1).
- **autoconf.**  There is no reader for autoconf and make projects
  (GCC, binutils); it comes with the GCC import (T2).

See the [import machinery plan](Plan-Import-machinery) for how these
fit the roadmap.

## Further reading

`tools/import/README`; the docstrings of `tools/import/nbimport/*.py`
(`desc.py` first); `sys/external/bsd/drm2/import.conf`,
`components.toml` and `README`; `share/mk/bsd.own.mk` (the Components
block) and the generated `share/mk/bsd.components.mk`; mk.conf(5),
`MKDRM*` and `PRESET`; `share/mk/bsd.README`, `LIBKEEPORDER`.

## Planned changes

- [Plan Import machinery](Plan-Import-machinery) — F1: pristine imports, generated build lists, components.
