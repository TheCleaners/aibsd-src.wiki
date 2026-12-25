*Part E, chapter 1 (Building and testing) · previous: [Tutorial: porting a Linux API](Tutorial-porting-a-Linux-API) · [contents](Home) · next: [The GNU toolchain](GNU-toolchain)*

# Building

Everything is built with `build.sh`, which first builds a
cross-toolchain and host tools (`nbmake`, `nbconfig`, ...), then the
target system with them.  It works the same on NetBSD and on other
hosts, e.g. Linux.

## build.sh essentials

```sh
./build.sh -U -u -j64 -m amd64 -O $OBJ -T $TOOLS tools
./build.sh -U -u -j64 -m amd64 -O $OBJ -T $TOOLS distribution
./build.sh -U -u -j64 -m amd64 -O $OBJ -T $TOOLS kernel=GENERIC
./build.sh -U -u -j64 -m amd64 -O $OBJ -T $TOOLS release
./build.sh -U -u -j64 -m amd64 -O $OBJ -T $TOOLS live-image
```

| Flag | Meaning |
|---|---|
| `-U` | unprivileged build (no root; ownership recorded in a METALOG) |
| `-u` | update: do not clean first |
| `-m` | target `MACHINE` |
| `-O` / `-T` | object directory / tool directory |
| `-V VAR=value` | set a variable in make's *environment*, e.g. `-V MKKMOD=no` |

Afterwards `$TOOLS/bin/nbmake-$MACHINE` runs make in any directory with
the right environment, e.g. to rebuild one test.

**`-V` sets environment variables**, and a plain assignment in a
Makefile (`KERNEL_SETS= GENERIC ...` in `etc/etc.amd64/Makefile.inc`)
takes precedence over the environment — so such overrides are
silently ignored.  `-V` works for variables only set with `?=` (like
the `MK*` options).  For the rest, pass `VAR=value` on the make command
line via `$TOOLS/bin/nbmake-$MACHINE`, which beats Makefile
assignments and propagates to sub-makes.

Targets: `tools`; `distribution` (userland and tests into
`$OBJ/destdir.$MACHINE`); `kernel=CONF`; `release` (sets, kernels,
install media); `live-image` (a bootable disk image with the system
installed).

At the end of `distribution`, **`checkflist`** compares what was
installed against the set lists, and fails on any difference.  See
[Set lists](#set-lists-and-mtree).

## Host compiler

On a Linux host whose `cc` is clang (seen with clang 23 and glibc), the
`tools` build used to fail configuring MPFR:

```
checking for GMP_NUMB_BITS and sizeof(mp_limb_t) consistency... no
configure: error: GMP_NUMB_BITS and sizeof(mp_limb_t) are not consistent.
```

The message is misleading.  `config.log` shows MPFR's configure falling
back to `#define _Float128 __float128`, which then breaks every later
test that includes glibc's `<bits/floatn.h>`.  `tools/mpfr/Makefile`
now passes `--disable-float128` (the cross compiler does not use MPFR's
binary128 functions), and the build works with clang.

**Optimizing the host tools.**  By default they are built with plain
`-O` — including the cross compiler, which compiles everything else.
Since tools built for one machine only run there, it is worth building
them with `HOST_CFLAGS`/`HOST_CXXFLAGS='-O2 -march=native'` (which
also implies `-mtune=native`; use `-mtune=native` or a fixed baseline
such as `-march=x86-64-v3` for tools meant to run elsewhere).  LTO is
not worth the trouble with GCC's and the configure scripts' build
systems.  Separately, set packaging compresses with single-threaded
`xz -9`; `-V XZ_OPT="-9 -T0"` uses all cores (`XZ_OPT` is a `?=`
variable, so `-V` works).

**Never mix host compilers in one tools directory.**  make tracks file
times, not the commands that made them: it does not notice that the
compiler, its version or the flags changed, so after a switch a tools
directory holds objects from two host compilers, linked together.
Parts configured with one compiler also cache decisions that break
under the other (e.g. `-no-cpp-precomp`, added only for clang, then
rejected by gcc).  The rule: keep `HOST_CC`, `HOST_CXX` and the
`HOST_*FLAGS` fixed for the life of a tools directory.  To switch,
start a fresh one; to keep using an existing one, pass the same values
it was built with.

**The host LLVM records the host compiler.**  The one place that does
notice is the host LLVM's configuration
(`external/apache2/llvm/host/config/Makefile`).  It computes the values
that go into LLVM's generated headers, among them `LLVM_HOST_TRIPLE`
from `${HOST_CC} -dumpmachine`, and on every make run compares them
with those stored in `values.cur` in its object directory, rewriting
the file only when one differs.  `llvm-config.h` and `config.h` depend
on `values.cur`, and nearly every LLVM and clang source includes
`llvm-config.h`.  gcc reports `x86_64-linux-gnu` where clang reports
`x86_64-pc-linux-gnu`, so running the tools build once with the other
host compiler regenerates the header and recompiles the whole host
clang.  A recompile of everything after a
`HOST_CC` change is the sign that the rule above was broken.

**Which tools need `-x` or an LLVM switch.**  `tools/Makefile` builds
the host LLVM (`tools/llvm`, with `tools/libz` and `tools/libzstd`)
only when `MKLLVM` or `MKLLVMRT` is on.  `MKLLVMRT`'s default follows
`MKX11` (Mesa's llvmpipe needs `libLLVM.so`; see
[Components](Importing-upstream-projects#how-a-setting-is-settled)), so
`build.sh tools` without `-x` leaves the host LLVM out, and a later
`build.sh -x` build then builds it first.  Pass `-x`, `PRESET=desktop`
or `-V MKLLVMRT=yes` to the tools build that should include it.

## The C standard, and one ABI for both compilers

`CSTD` sets the C standard of base's own code, kernel and userland:
`bsd.own.mk` defaults it to `gnu11`, and `bsd.sys.mk` and
`sys/conf/Makefile.kern.inc` pass it as `-std=${CSTD}`.  A build of
base as C23 is `-V CSTD=gnu23`.  Imports built from generated
Makefiles (LLVM, Mesa) keep the standard their upstream asks for.  What
still breaks under C23, and the plan to fix it, is in
[Plan Toolchain and C library](Plan-Toolchain-and-C-library#c23-in-base).
GCC itself defaults to `gnu23` and `gnu++20`; which code is compiled to
which, and the code-generation defaults the makefiles override, are in
[The GNU toolchain](GNU-toolchain#the-defaults-of-gcc-16).

Base builds with GCC or clang, so its headers must describe the same
ABI under both.  Where the compilers' predefined macros disagree, the
system's choice wins: `int_fast8_t` and `int_fast16_t` are `int` on
amd64, i386, aarch64, armv7 and riscv64 under either compiler
(`sys/common_int_fast.h`;
[why](Plan-Toolchain-and-C-library#one-abi-whichever-compiler-builds)).

## C23 macros missing from clang's headers (aiBSD)

`<float.h>` and `<stdarg.h>` come from the compiler, not from libc:
clang's resource directory is searched before `/usr/include`.  clang 23's
copies lack three things C23 requires: `__STDC_VERSION_FLOAT_H__`
(7.7p2), `FLT_IS_IEC_60559`, `DBL_IS_IEC_60559` and `LDBL_IS_IEC_60559`
(5.3.5.3.3p24), and `__STDC_VERSION_STDARG_H__` (7.16p2).

The headers themselves stay as clang ships them.  The fix uses their
structure: `float.h` includes a small helper, `__float_header_macro.h`,
exactly when the whole header is asked for, and not for the
`__need_infinity_nan` subset other headers pull in; `stdarg.h` does the
same with `__stdarg_header_macro.h` and its `__need_*` subsets.  The
helpers are a natural place for macros that belong to the full header
only, so the tree replaces those two helpers, at install time, with
versions that define clang's original macros plus the missing ones
(`external/apache2/llvm/resource-headers/`).  The install swaps the
source file and keeps the destination, so `METALOG` records each file
once:

- for the target, the `_inst` function of
  `external/apache2/llvm/target/Makefile.inc` (the same mechanism that
  installs libm's `tgmath.h` in place of clang's C99-only one);
- for the tools' cross clang, an install loop in `tools/llvm/Makefile`
  into the directory `clang -print-resource-dir` names, so that base
  built with the cross compiler sees the same headers.

`*_IS_IEC_60559` is 1 when the type has the radix, precision and
exponent range of an ISO/IEC 60559 format (C23 5.3.5.3.3): binary16,
binary32, binary64, binary128, and the 64-bit-significand extended
format of x87 and m68k, which GCC also counts.  The helper derives it
from the compiler's predefined `__*_MANT_DIG__` and `__*_MAX_EXP__`
with radix 2, so it is right on every port without a table per port.
`tests/include/t_c23_float.c` checks the version macros and that each
`*_IS_IEC_60559` is usable in `#if` and is 1 (0 on VAX, whose formats
are not IEEE); it fails with clang's
own helpers and is skipped by a compiler that does not claim C23.  This
is a stand-in, listed in the [Backlog](Backlog#build-tooling): the two
replacement files go once clang's own headers define the macros.

## The x86-64 level of the userland

amd64's userland is built for the baseline that every amd64 processor
runs (x86-64-v1) unless `X86_64_LEVEL` in `mk.conf` asks for more: 2,
3 (AVX2, BMI, FMA) or 4 (AVX-512), as the x86-64 psABI defines the
levels.  It adds `-march=x86-64-v<level> -mtune=generic`
(`share/mk/bsd.sys.mk`); any other value stops the build.  The level
covers the 64-bit userland only.  Everything under `sys/` -- the
kernel, its modules (`NOX86_64_LEVEL` in `bsd.kmodule.mk`), the boot
loaders and the rump kernels -- and the 32-bit libraries stay at the
baseline: a kernel that starts on any processor can still say what is
wrong with a userland that does not.

### x86-64-v3: what it is, and when it pays

The psABI levels group instructions by processor generation.
**x86-64-v3** is what processors since about 2013–2015 have: AVX and
AVX2 (256-bit vector registers, `ymm`), FMA3 (fused multiply-add),
BMI1 and BMI2, `lzcnt`, `movbe`, F16C, and everything of v2 (SSE3,
SSSE3, SSE4.1, SSE4.2, `popcnt`, `cmpxchg16b`).  A program built for
it dies with `SIGILL` on an older processor.

To build a v3 userland, set it in `mk.conf` or on the command line,
in a clean object directory (objects are not rebuilt when the level
changes):

```sh
./build.sh -V X86_64_LEVEL=3 -m amd64 -O $OBJ -T $TOOLS distribution
```

**Measured.**  Baseline programs against v3 programs, median change in
time, on a recent desktop processor; every combination of a baseline or
v3 kernel with baseline or v3 programs, two boots each, two runs per
boot:

| Change | Benchmarks |
|---|---|
| much faster | `fma` −98 %, `floor` −75 %, bit counting −52 %, matrix multiply −47 %, `sinf` −33 %, `snprintf` with `%g` −24 % |
| somewhat faster | `cbrt` −11 %, a SHA-256 tool −10 %, n-body −7 %, zstd −7 %, `pow` −7 %, gzip −4 % |
| within about 2 % | GCC and clang compiling, xz, bzip2, sort, awk, grep, tar extraction; OpenSSL, which picks its code paths at run time anyway |
| slower | sqlite +7 %, `log` +10 %; the causes are not known yet |

**Why the big wins are big**: they come from single instructions that
replace a library call or a long sequence, as the generated code shows:

- **`fma`**: at the baseline, `fma()` in libm is a software emulation
  that changes the rounding mode, splits its operands and calls
  further helpers, since the hardware has no fused operation.  With
  v3 the compiler turns the call into one `vfmadd` instruction.
- **`floor`** (and `ceil`, `trunc`, `rint`, `nearbyint`): `roundsd` is SSE4.1, so
  at the baseline these are calls into libm, which rounds by
  manipulating the bits; with v3 the call becomes one `vroundsd`.
- **Bit counting**: `__builtin_popcount` is one `popcnt` with v3; at
  the baseline GCC calls a libgcc helper and clang expands a sequence
  of shifts and masks.
- **Matrix multiply**: the vectoriser works on four doubles per
  instruction in `ymm` registers instead of two, and multiply and add
  are one instruction.
- **`sinf`** and other CORE-MATH float functions are written around
  fused multiply-adds; at the baseline each is a call to `fmaf()`, and
  rounding helpers such as `roundeven()` are calls too.  The functions
  that gain most are already chosen at load time even on a baseline
  system: libm builds them twice and an indirect function picks the v3
  copy on a processor that has it (`lib/libm/arch/x86_64/core_math_fma.c`).
  A v3 userland gives the rest the same instructions.

libm itself is compiled with `-ffp-contract=off` at every level: the
compiler may use FMA where the source calls `fma()`, never by fusing
a multiplication and an addition the source wrote separately
([Compiler hazards](Compiler-hazards-in-numerical-code)).  Programs get
such contraction by default on v3 (GCC across statements in GNU C
modes, clang within an expression), which can change results in the
last bit.

**The kernel gains nothing.**  A kernel built for v3 showed no
difference beyond noise in any system call, pipe, socket, fork, file
or application test.  The kernel is compiled without SSE and AVX
registers (`-mno-sse -mno-avx`), so the level could change only a few
integer instructions (BMI, `popcnt`, `movbe`).  The rule is
therefore one baseline kernel that starts on every amd64 processor,
with v3 for the programs where the hardware allows.

## Known noise

`ld: bootx64.efi.so.tmp: error: PHDR segment not covered by LOAD
segment` (and the same for `bootia32.efi`) appears during the build
but does not stop it: the EFI boot loaders are linked with
`--noinhibit-exec`, so output is written anyway.  Whether the result
boots is checked by booting it (see [Testing](Testing)).

## Kernel configuration

A kernel config (`sys/arch/$MACHINE/conf/GENERIC` etc.) lists options
and devices; `include` pulls in another config and `no` removes
entries from it:

```
include "arch/amd64/conf/GENERIC"
no i915drmkms*	at pci?
```

`config(8)` (`nbconfig` when cross-building) reads it together with the
`files.*` descriptions and writes a build directory with a Makefile.
In `files.*`:

- `define name: deps` declares an attribute; devices depend on
  attributes, and a `file` line is built only if its condition holds
- `file path condition` adds a source file
- `makeoptions attr "VAR"+="..."` adds flags, e.g. per-file
  `"CWARNFLAGS.foo.c"+="-Wno-shadow"` or per-attribute `CPPFLAGS`
- `defflag OPTION: attrs` declares an option

**Object basenames must be unique across a kernel**: two files called
`foo.c` in different directories collide.  This is why NetBSD renamed
nouveau/amdgpu/radeon files; aiBSD instead generates wrapper files
outside `dist/` (see [DRM integration](DRM-integration)).

**How flags reach a file.**  The kernel Makefile gives each file the
`CPPFLAGS.<attr>`, `COPTS.<attr>` and `CWARNFLAGS.<attr>` of every
attribute in its `file` line's condition (config writes `OPT.<file>`,
`Makefile.kern.inc` expands it), plus per-file `CPPFLAGS.<file>`.
Flags meant for many attributes belong in a variable of their own
(DRM's `DRMKMS_CPPFLAGS`, `DRMKMS_COPTS`) that each attribute adds;
copying another attribute's whole `CPPFLAGS.<attr>` also copies its
`-D`s (two `KBUILD_MODNAME_ID`s is an error).

**Include order in a kernel build.**  The compile directory comes
first (`-I.`): generated headers (`opt_*.h`, `ioconf.h`) and links
config makes, `machine`, `x86`, and on kernels that can run under Xen
`xen` -> `arch/xen/include`.  Per-attribute `-I` paths come after all
of these, so a third-party header named like one of them loses: DRM's
`<xen/xen.h>` found NetBSD's, which is why DRM files force-include
Linux's.  Module builds have no such links, so a clash can stay
hidden until someone builds the code into a kernel; build a kernel
with the drivers configured in now and then (an `include` of the usual
config plus the driver lines).

A kernel configuration with fewer devices or options than `ALL` can
fail where `ALL` builds: a variable read only by code that the smaller
configuration leaves out is "set but not used" there.  So a compiler
or warning change is checked on every kernel configuration a port's
release builds ([The GNU toolchain](GNU-toolchain#every-configuration-of-a-port-is-built)).

Loadable modules are built separately under `sys/modules`, each with
its own Makefile listing `SRCS`; keep it in step with the `files.*`
list.  `-V MKKMOD=no` skips modules entirely — useful while some
module does not compile.

## Pitfalls

- **Build products in the source tree.**  `nbmake` in a directory
  without an object directory builds in place.  Run `nbmake obj` first
  (build.sh does), and before committing check the staged files for
  `.o`, `.d`, `.depend`, `.gdbinit` and binaries — `git add <dir>`
  takes them all.
- **Editing a running script.**  `sh` reads a script as it executes,
  so rewriting one in place while it runs (a long build-and-test script,
  say) makes it continue at a shifted offset.  Write a new file and
  rename it over the old one.
- **A kernel and a module see different headers.**  Kernel builds
  define `_KERNEL_OPT` and see the configuration's `opt_*.h` and
  `<device>.h` files and its options (`COMPAT_43`, `MODULAR`, ...); a
  module sees none of them.  Code that tests them compiles one way into
  a kernel and another way into a module.  Two cases met in DRM: a
  compat header defined `CONFIG_ACPI` when the kernel had `acpica`
  (from `acpica.h`), so DRM built into a kernel had ACPI code, and
  different structures, that the same DRM built as a module lacked;
  and in kernels with `COMPAT_43` or `MODULAR`, `<sys/ioctl.h>` brings
  in `<sys/ioctl_compat.h>`, whose 4.3BSD terminal flags (`RAW`,
  `CBREAK`, ...) are macros that broke Linux code using those words as
  enum members (nouveau's `RAW`).  Modules compiled; the kernel did
  not.  Build each driver both ways before believing it compiles.
- **A kernel and a module are compiled with different flags.**  The
  kernel's flags come from `sys/conf/Makefile.kern.inc`, a module's
  from `share/mk/bsd.kmodule.mk`, and the two lists drift apart.  The
  one that mattered: the kernel is built with
  `-fno-delete-null-pointer-checks`, and modules were not.  Without it,
  passing a pointer to a function whose argument is declared non-null
  (`memcpy(dst, p, 0)`) lets the compiler conclude `p != NULL` and
  delete later NULL tests on `p`, including one inside an inlined
  `kfree(p)`.  Linux builds with the flag and its code relies on it, so
  nouveau built as a module crashed where the same nouveau built into
  a kernel worked.  `bsd.kmodule.mk` now passes it too.  Changing a
  flag does not make objects out of date: after such a change,
  `cleandir` every module.
- **`.for` variables are not variables.**  Inside a `.for` loop,
  make substitutes the loop variable only where it is written as an
  expression, `${src}` or `$(src)`.  A condition that names it any
  other way, as `empty(src:M*Profiling*)` or `defined(src)` do, looks
  up a global variable `src`, which does not exist: `empty()` is
  always true there and the test silently never matches.  Write the
  test as an expression: `.if ${src:M*Profiling*} != ""`.
- **`build.sh -u` keeps objects whose flags changed.**  make decides
  what to rebuild from file times only; it does not record the command
  that made a target.  After changing `CPPFLAGS`, `COPTS` or any other
  flag, objects built before the change are up to date as far as make
  can tell, and an update build (`-u`, which skips `cleandir`) keeps
  them.  Clean the affected directories, or build without `-u`.
- **Update builds and new directories in the mtree.**  The top-level
  `Makefile`'s `BUILDTARGETS` run `clean_METALOG` before
  `do-distrib-dirs`.  In an unprivileged update build
  (`build.sh -U -u`), `clean_METALOG` (`distrib/sets/Makefile`) runs
  `mtree -C` over the previous build's `METALOG`, before the
  directories of `etc/mtree/NetBSD.dist.base` are made and registered.
  So after a directory is added to `NetBSD.dist.base`, an update build
  can stop there with "missing directory in specification".  Run
  `make distrib-dirs` in `etc/mtree` with `MKUNPRIVED=yes` and the
  same `DESTDIR` and `METALOG` first, or do a build without `-u`.
- **Stale objects after a header change.**  A module directory built
  with plain `nbmake` (not `dependall`) has no dependency information,
  so changing a header rebuilds nothing.  After changing compat
  headers, `cleandir` then `dependall`.
- **A kernel module fails in `ctfconvert`.**  Modules (and kernels
  with `makeoptions DEBUG="-g"`) are always compiled with `-g`, so
  `ctfconvert` runs strict there: a C object without DWARF is an error
  and the object is removed.  The usual cause is a per-file flag that
  replaces `-g` (a `COPTS.file.c` without it, or a `-g0`).  An object
  that compiles to nothing is fine.  See
  [CTF](CTF-type-data-for-DTrace#strict-where--g-is-guaranteed).
- **Unlimited stack, smaller threads.**  When debugging a crash in a
  threaded host tool, note that `ulimit -s unlimited` *shrinks* glibc's
  thread stacks to 2 MiB: with an unlimited stack limit glibc falls
  back to its default for new threads.  Use a large finite limit.
- **Waiting for a process by name.**  `pgrep -f 'pattern'` also matches
  the shell running the wait loop, whose command line contains the
  pattern; wait on a process ID instead.

## Set lists and mtree

Every installed file must appear in a set list under
`distrib/sets/lists/<set>/` (`mi` for machine-independent, `md.$ARCH`
otherwise), with its set name and build flags:

```
./usr/tests/dev/drm/t_linux_rbtree	tests-fs-tests	atf,rump
```

Directories need entries too, and in `etc/mtree/NetBSD.dist.*`.  Some
conventions that are easy to get wrong:

- Debug **directories** for tests are listed in `tests/mi`; the
  `.debug` **files** in `debug/mi`.  Copy what a neighbouring entry
  does.
- Removed files are not deleted from the lists but marked obsolete:
  set name `base-obsolete` (or `man-obsolete`, ...), flag `obsolete`.

### How the set tools read the build switches

The set tools do not include `<bsd.own.mk>` themselves.
`distrib/sets/sets.subr`, which `makeflist`, `checkflist`,
`makeplist`, `listpkgs` and the other scripts in `distrib/sets` source
(`maketars` gets its file lists from `makeflist`), runs `make -f mkvars.mk mkvars` once
and turns its output, one `NAME=value` per line, into shell variables.
A list entry's keywords (`xorg`, `llvm`, `drm_amdgpu`, ...) are matched
against those values: the keyword is the variable's name without `MK`,
lower-cased.  `postinstall` asks for single values with `make -V`
instead.  So a switch counts for the sets only as `mkvars.mk` prints it.

`distrib/sets/mkvars.mk` includes `<bsd.own.mk>` and then adjusts a few
values for the set lists.  One adjustment matters beyond itself: when
`MKX11` is on it sets `MKXORG:=yes` and then forces `MKX11:=no`, because
the X set lists are selected by the `xorg` keyword (`MKXORG`), not by
`MKX11`.

That breaks any switch whose default *follows* `MKX11`.  `<bsd.own.mk>`
assigns a component that nothing set explicitly with `=`, not `:=`
(`MKLLVMRT= ${_COMPONENT_DEFAULT.MKLLVMRT}`, the default being
`${"${MKX11:Uno}" != "no":?yes:no}`), so the value is computed when it
is read, and `mkvars` reads it after `MKX11` went off.  The set tools
then saw `MKLLVMRT=no` in a build that installed LLVM, and `checkflist`
reported every file under `/usr/lib/llvm-23` as extra (in `DESTDIR` but
in no enabled list).  `mkvars.mk` therefore fixes each component's value
before it touches `MKX11`:

```make
.for _c in ${_COMPONENTS}
${_c}:=	${${_c}}
.endfor
```

`.for` substitutes the name, so each line reads `MKLLVMRT:= ${MKLLVMRT}`:
the right side is expanded now, with `MKX11` still on, and the variable
keeps that value.  Any new switch whose default refers to `MKX11` (or
to anything `mkvars.mk` overrides) needs the same treatment.

**Old shared-library links in `DESTDIR`.**  An update build (`-u`)
installs over the previous `DESTDIR` without removing anything.  When a
library's minor number goes up, the old file stays next to the new one
(`libc.so.12.225` beside `libc.so.12.226`), and `checkflist` reports it
as extra.  Delete the stale files from `DESTDIR`, or build into a fresh
one; nothing in the lists needs to change.

## Images

The amd64 **live image** (`distrib/amd64/liveimage/emuimage`) is a
GPT disk image with EFI and BIOS boot, the system installed, and boot
scripts (`resize_gpt`, `resize_root`) that grow the partition and file
system to fill the disk on first boot.  It also enables DHCP and sshd.
Its kernel set defaults to `kern-GENERIC`.  To use another kernel,
set `KERNEL_SETS` and `KERN_SET` on the **make command line**, through
the wrapper (see below why `-V` does not work here):

```sh
$TOOLS/bin/nbmake-amd64 -j64 KERNEL_SETS=<CONF> KERN_SET=kern-<CONF> release
$TOOLS/bin/nbmake-amd64 -j64 KERNEL_SETS=<CONF> KERN_SET=kern-<CONF> live-image
```

Run them as two commands: in one parallel make, `live-image` starts
before `release` has produced the kernel set it needs.

`release` also builds boot CD images whose Makefiles hardcode
`netbsd-GENERIC.gz`, so it fails when GENERIC is not built.  For a
live image only, skip `release`:

```sh
./build.sh ... -V MKKMOD=no distribution sets
(cd etc && $TOOLS/bin/nbmake-amd64 KERNEL_SETS=<CONF> kernset-<CONF>)
$TOOLS/bin/nbmake-amd64 KERNEL_SETS=<CONF> KERN_SET=kern-<CONF> \
    "SETS=base etc comp games gpufw man manhtml misc rescue text tests base32" \
    live-image
```

With `MKKMOD=no` there is no `modules` set, so leave it out of `SETS`.
Extra files go into the image with `IMGFILE_EXTRA` (source/target
pairs) and `SPEC_EXTRA` (their modes); setting either replaces the
emulator image's own list, so repeat its entries.  A `boot.cfg` with
`consdev=com0` gives a serial console.

Test images use a kernel configuration of their own, kept outside the
tree: `GENERIC` with the virtual display drivers added
([System tests](System-tests#the-automated-run)).

## The test VM

A libvirt VM modelled on a modern machine: q35 with 12 PCIe root
ports, UEFI without secure boot (NetBSD does not support it), 16 vCPUs
host-passthrough, 24 GiB, an NVMe root disk (a 256 GiB thin qcow2
image; grow with `qemu-img resize`), a SATA CD drive, virtio
net/gpu/rng/balloon, TPM 2.0 on **TIS** (`tpm(4)` drives CRB as well,
[Firmware](Firmware#tpms-two-register-interfaces-one-driver)), serial console, SPICE on localhost.  No virtual IOMMU (NetBSD
has no driver for one).  Keep a copy of the domain XML outside libvirt, so the machine can be
recreated.  Keep two such VMs: one for interactive work, and an
identical, disposable one whose disk automated test runs overwrite.

GPU drivers are tested on real machines booted over the network
([System tests](System-tests#real-hardware-over-the-network)), not on
a GPU passed through to the VM.

## Planned changes

- [Plan kernel languages](Plan-kernel-languages) — T8: C23, a C++23 subset and the Rust policy for kernel code.
- [Plan LLVM 23](Plan-LLVM-23) — T1: LLVM 23 imported pristine, with build files generated from CMake.
- [Plan Toolchain and C library](Plan-Toolchain-and-C-library) — T2: libc's C23 and POSIX 2024 additions, GCC 16, binutils 2.47 and gdb 18.1 on every port ([The GNU toolchain](GNU-toolchain)), and base's C moved to C23.
- [Plan Toolchain detected functions](Plan-Toolchain-detected-functions) — C2a: what LLVM's and GCC's configure probes find in libc.
