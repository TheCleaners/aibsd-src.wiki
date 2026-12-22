*Project · [Plans](Plans) · changes [Building](Building) · [contents](Home)*

# Plan: toolchain and C library, in lockstep (T2)

*Roadmap milestone T2 in Phase 1 ([Roadmap](Roadmap#phase-1--toolchain-and-graphics-in-parallel));
it takes in what were C2 (library additions), the C23 headers on
compiler built-ins, T2 (GCC 16), T6's GCC side, the C23 move of base's
own C, and what is left of T1 (classifying compiler-rt's remaining
failures).  Needs T1 ([LLVM 23](Plan-LLVM-23)) and C2a
([what the toolchains detect](Plan-Toolchain-detected-functions)).
F2's conformance run stays a bulk item of its own and is this
milestone's gate.*

The C library and the compilers are changed together: the compilers'
runtime libraries are configured against libc, so libc comes first,
and the compilers are then configured once against the libc they
will run on.  At the end base's C moves to C23 and GCC 16 becomes
base's GCC.

## Versions and import

GCC 16.2, binutils 2.47 and gdb 18.1, next to LLVM 23, are base's GNU
toolchain on every port; the older trees are gone, and `HAVE_GCC`,
`HAVE_BINUTILS` and `HAVE_GDB` each have one value.  binutils and gdb
come from one upstream repository and share bfd and opcodes.  How the
trees are built, how each port's configuration is generated
(`mknative`), how warnings are answered and how far each port is, is in
[The GNU toolchain](GNU-toolchain).

The three were merged over the NetBSD-local changes in their `dist/`
trees, as NetBSD updates them; changes that upstream had meanwhile made
its own were dropped in the merge.  That leaves the goal the other
imports meet open: `dist/` byte-identical to the upstream tag, each
local change sorted into one of three -- already upstream (dropped),
glue outside `dist/`
([the rule](Importing-upstream-projects#local-changes-glue-outside-dist)),
or offered upstream (glue until upstream takes it).  [todo: that
sorting, and the import machinery's reader for autoconf projects
(configure run for the config headers, source and flag lists from
upstream's makefiles, [Import machinery plan](Plan-Import-machinery)),
proven on binutils first; until then `mknative` generates the
configuration.]

The state, as [The GNU toolchain](GNU-toolchain#the-state-of-the-ports)
keeps it: amd64 and i386 are complete (full build, every release
kernel, modules, the core tests pass).  On aarch64, earmv7hf and
riscv64 the compilers build and the native configuration is generated;
their full builds and kernels are in progress, and the minor ports come
after them.

Languages built: C, C++, Objective-C and Fortran.  Runtime libraries:
libgcc, libstdc++ (with libstdc++exp for the C++23 and C++26 parts whose
ABI may still change), libgomp, the sanitizers, libquadmath,
libgfortran, libobjc.  [todo: GCC under
`/usr/lib/gcc-16` registered with alternatives(8) the way LLVM is
under `/usr/lib/llvm-23`
([Roadmap](Roadmap#phase-1--toolchain-and-graphics-in-parallel) T6);
it installs as `/usr/bin/gcc` with its headers in
`/usr/include/gcc-16`.]

## Why lockstep, and the order inside it

The compilers' runtime libraries (libstdc++, libgomp, libgfortran;
libc++, compiler-rt) configure themselves by probing libc, and a probe
that fails turns a feature off without an error: the library comes
out quietly weaker
([what the toolchains detect](Plan-Toolchain-detected-functions)).
So the order is:

1. **libc, libm and the headers first**, landing continuously: each
   addition is additive and comes with tests.
2. **The compilers configured once against that libc**: GCC 16 is
   configured, and LLVM's runtime configuration regenerated, so that
   libstdc++ and libc++ see the same libc.
3. **Headers written once for GCC 16 and clang 23**, on their
   built-ins (`<stdbit.h>`, `<stdckdint.h>`); nothing is written for
   the older compilers.  Feature-test macros for POSIX 2024
   (`_POSIX_C_SOURCE` 202405L, `_XOPEN_SOURCE` 800) and C23.
4. **Version macros last**, and only as far as the conformance suites
   pass: `_POSIX_VERSION` (still 200112L) and C23's
   `__STDC_VERSION_*_H__` header macros.  A version macro is a promise
   that programs act on; it is raised when the suites show it holds,
   not when the functions are merely present.
5. **One switch**: base's C to C23, by `CSTD=gnu23`
   ([below](#c23-in-base)).  GCC 16 is already base's GCC and the old
   GCC, binutils and gdb trees are removed; base's C++ is compiled as
   C++20, GCC 16's default.

## The gap lists

The lists of what is missing are generated, not kept by hand: from the
specification texts (C23's Annex B, the function pages of POSIX.1-2024)
against the symbols libc, libm and libpthread export and the macros
their headers define.  A generated list cannot silently fall behind
the code; it shrinks as functions land.  What they hold:

**C23.**

- About 150 libm functions: the pi-scaled trigonometric functions,
  `exp10`, `exp2m1` and the `log*p1` family, `compoundn`, `pown`,
  `powr`, `rootn`, `rsqrt`, the `fmaximum` and `fminimum` families,
  `fromfp` and `ufromfp`, the narrowing add, subtract, multiply,
  divide, fma and sqrt (`f`/`d` prefixes), `nextup` and `nextdown`,
  `totalorder`, the payload functions, `roundeven`, `llogb`,
  `canonicalize`.  They come from LLVM libc's correctly rounded
  implementations, already in the LLVM import
  (`external/apache2/llvm/dist/libc`).
- The width macros (done): `<limits.h>` has `BOOL_WIDTH`, `BOOL_MAX`,
  the `_WIDTH` of every standard integer type from `CHAR` to `ULLONG`,
  and `BITINT_MAXWIDTH` when the compiler provides it; `<stdint.h>`
  has the `_WIDTH` of every exact, least and fast type and of
  `INTPTR`, `INTMAX`, `PTRDIFF`, `SIG_ATOMIC`, `SIZE`, `WCHAR` and
  `WINT`.  They are visible under C23, `_ISOC23_SOURCE` or
  `_NETBSD_SOURCE`, and hidden from a strict C17 or POSIX build, whose
  programs may use the names themselves.  `tests/include/t_c23_widths`
  checks that each width is the bit count of its `_MAX`;
  `t_c23_widths_ns` that the names stay hidden under `-std=c17
  -D_POSIX_C_SOURCE=200809L`.  One program in base used one of the
  names for its own macro: nvi's `CHAR_WIDTH` is `XCHAR_WIDTH`, as in
  upstream nvi2.
- `<stdbit.h>`, next: FreeBSD's (BSD-2-Clause), its type-generic
  macros on the compilers' `__builtin_stdc_*` built-ins.  Then
  `<stdckdint.h>`.
- `strfromd`, `strfromf`, `strfroml`.
- `free_sized`, `free_aligned_sized`, `memalignment`.
- `fegetmode`, `fesetmode`, `fesetexcept`, `fetestexceptflag`.
- The classification macros `iszero`, `issubnormal`, `issignaling`,
  `iscanonical`, `iseqsig`.
- `cabsl` and the `CMPLX` macros.

**POSIX.1-2024.**

- `setresuid`, `setresgid`, `getresuid`, `getresgid`.
- `_Fork`; `sig2str` and `str2sig`; `posix_getdents`; `posix_close`;
  `posix_devctl`; `getlocalename_l`.
- `wcpcpy`, `wcpncpy`; `strcasecmp_l`, `strncasecmp_l`.
- The gettext family, in libc.
- The kernel halves: `O_CLOFORK`, `FD_CLOFORK` and the calls that take
  them.
- Typed memory objects are optional.

**Common Linux names**, as thin wrappers where the system already has
the function under another name: `explicit_bzero`, `close_range`,
`gettid`, `sched_getcpu`, `copy_file_range`, `getopt_long_only`
(FreeBSD and OpenBSD have it; kmscube needs it).  `getauxval`,
`secure_getenv` and `malloc_usable_size` are in.  And the x87 `acos`
fix.

Sources, in order: FreeBSD's libc, LLVM libc (the correctly rounded
math), musl for small functions; each with its tests and its
provenance noted.

## Proof

- Every libc addition with ATF tests, plus its origin's tests.
- GCC's own test suite run on an aiBSD test machine through the same
  remote harness as LLVM's
  ([Testing a cross toolchain](System-tests#testing-a-cross-toolchain)).
- compiler-rt's remaining failures from T1 classified
  ([Backlog](Backlog#testing)), and LLVM's suites rerun after the
  runtime configuration is regenerated.
- Base and kernels built with GCC 16 boot and pass CI, with the
  toolchains mixed across test machines
  ([Mixing toolchains](System-tests#mixing-toolchains)): done on amd64
  and i386 for every release kernel; [todo: aarch64, earmv7hf,
  riscv64].
- musl's libc-test and the Open POSIX Test Suite (F2's conformance
  run) pass as far as any version macro claims, before it moves.

## One ABI whichever compiler builds

NetBSD's `<stdint.h>` takes the integer types from the compiler's
predefined macros (`__INT_FAST8_TYPE__` and the rest).  For
`int_fast8_t` and `int_fast16_t` the two compilers disagree: GCC's
NetBSD targets say `int` on amd64, i386, aarch64, armv7 and riscv64,
while clang sets every target's fast types equal to its least types
(`signed char`, `short`).  The ABI of any structure or C++ symbol using
them then depended on the compiler, and `PRIdFAST8` was `"hhd"` under
clang.  `sys/common_int_fast.h` puts it right: under clang, for hosted
code on those five ports, it replaces clang's description of the four
types (and their limits) with `int` and `unsigned int` before the
common headers use it.  `int` is right because it is the register
width on all five, and 16-bit counters cost zero-extensions (`movzwl`,
`uxth`) in indexing and division; a small type saves memory only in
arrays, which is what `int_least16_t` is for.  Freestanding code is
left alone: there clang's own `<stdint.h>` defines the types itself
without deferring to the system's, and a file may include both, so the
two must agree.  `tests/include/t_stdint` (`fast_types_abi`) checks the
types and formats; `t_stdint_freestanding` includes both headers under
`-ffreestanding`.

## C23 in base

One make variable, `CSTD`, sets the C standard of base's own code,
kernel and userland: `bsd.own.mk` defaults it to `gnu11`, and
`bsd.sys.mk` (userland) and `sys/conf/Makefile.kern.inc` (kernels)
pass it as `-std=${CSTD}`.  Imports built from generated Makefiles
(LLVM, Mesa in xsrc, and the rest) keep the standard their upstream
asks for.  A build of base as C23 is `CSTD=gnu23`, and the switch at
the end of this milestone is that one line.

What breaks under C23, measured with clang 23 and `CSTD=gnu23` in
every leaf directory against a `gnu11` build: the kernel (amd64
GENERIC, 3,184 objects) compiles with no errors.  Userland has 2,385
errors that appear only under C23, in 169 C files across 44
directories.  Most are old-style (K&R) function definitions, which C23
removed, and macro redefinitions.  The largest: `bin/ksh` 452,
`external/mpl/dhcp` 305, gpl2's libmalloc 270, rcs 235 and xcvs 199,
`lib/libcompat` 180, `tests/lib` 151, nvi 136, `rnusers_xdr.c` 57;
then grep, iscsi, diffutils, mkhybrid, ipf, libc (24), texinfo and top.
They are fixed directory by directory, in base's code (and upstream
where the code comes from), never in the compilers.  Old GNU code
slated for replacement anyway may stay on `gnu17` through a
per-directory escape hatch, and the directories that use it are
counted, so the hatch cannot grow unseen.  The kernel's use of C23
(`typeof`, `constexpr`, `nullptr`, the `cleanup` attribute for lock
guards) is in [Plan kernel languages](Plan-kernel-languages).

## GPL components

GCC, binutils and gdb are GPL.  They are read and changed directly
for work that stays GPL: their import, their glue, fixes offered
upstream.  BSD-licensed code (libc, the startup files, the dynamic
linker, libunwind) stays independent of them and is not derived from
them ([the rule](Linux-compatibility-layer#reading-gpl-sources)).

## Open questions

- Optional parts left out for now: decimal floating point, and the
  functions on the interchange and extended floating types (`_FloatN`,
  `_FloatNx`).  Annex K (the bounds-checking `_s` functions) is
  deferred past this milestone ([Backlog](Backlog#netbsd-core-changes),
  core change 117).
- Typed memory objects (optional in POSIX).
