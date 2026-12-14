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

GCC 16.2, binutils 2.47 and gdb 18.1, next to LLVM 23.  binutils and
gdb come from one upstream repository and share bfd and opcodes.  Each
is imported with the [import machinery](Importing-upstream-projects),
`dist/` byte-identical to the upstream tag.  The trees in base today
carry NetBSD-local changes in place: GCC about 265 changed and 69 added
files, mostly NetBSD target configuration; binutils 154 changed and
225 added; gdb 176 and 46.  Each change is sorted into one of three:
already upstream (dropped), glue outside `dist/`
([the rule](Importing-upstream-projects#local-changes-glue-outside-dist)),
or offered upstream (glue until upstream takes it).

The import machinery has no reader for autoconf projects yet.  It
comes with this milestone: configure is run for the config headers,
and the source and flag lists come from upstream's makefiles
([Import machinery plan](Plan-Import-machinery)).  It is proven on
binutils first, the smallest of the three, then used for gdb and GCC.

GCC installs under `/usr/lib/gcc-16` and registers with
alternatives(8) the way LLVM does under `/usr/lib/llvm-23`
([Roadmap](Roadmap#phase-1--toolchain-and-graphics-in-parallel) T6).
Languages: C, C++ and Fortran first; the other front ends later, as
components.  Runtime libraries: libgcc, libstdc++, libatomic, libgomp,
libgccjit, libsanitizer, libquadmath, libgfortran.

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
5. **One switch**: base's C to C23, by one `CSTD` setting in
   `bsd.own.mk` for kernel and userland (imported code keeps its
   upstream's standard); GCC 16 as base's GCC; the old GCC, binutils
   and gdb trees removed.  GCC 16 makes C++20 its default, so base's
   C++ is checked with it too.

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
- `<stdbit.h>` and `<stdckdint.h>`.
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
  ([Mixing toolchains](System-tests#mixing-toolchains)).
- musl's libc-test and the Open POSIX Test Suite (F2's conformance
  run) pass as far as any version macro claims, before it moves.

## C23 in base

The amd64 GENERIC kernel compiles as C23 with clang 23.  Userland's
fallout is being counted; its main kind is old-style (K&R) function
definitions, which C23 removes.  [todo: counts per kind and
directory.]  The fixes are to base's code (and go upstream where the
code comes from), never to the compilers.  The kernel's use of C23
(`typeof`, `constexpr`, `nullptr`, the `cleanup` attribute for lock
guards) is in [Plan kernel languages](Plan-kernel-languages).

## GPL components

GCC, binutils and gdb are GPL.  They are read and changed directly
for work that stays GPL: their import, their glue, fixes offered
upstream.  BSD-licensed code (libc, the startup files, the dynamic
linker, libunwind) stays independent of them and is not derived from
them ([the rule](Linux-compatibility-layer#reading-gpl-sources)).

## Open questions

- Optional parts left out for now: C's Annex K (bounds-checking
  interfaces), decimal floating point, and the functions on the
  interchange and extended floating types (`_FloatN`, `_FloatNx`).
- Typed memory objects (optional in POSIX).
