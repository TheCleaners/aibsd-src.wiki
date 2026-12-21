*Project · [Plans](Plans) · changes [Building](Building) · [contents](Home)*

# Plan: LLVM 23 (T1)

*Roadmap milestone T1, first in Phase 1; see the [Roadmap](Roadmap).
Needs C1 (futexes) and F1 ([import machinery](Plan-Import-machinery)),
both done.*

LLVM 23 replaces the tree's LLVM 13, imported the way DRM is: pristine
upstream source, and build files generated from upstream's own CMake
build ([Importing upstream projects](Importing-upstream-projects)), not
written by hand.

**Status.**  LLVM 23 is on trunk: clang, lld, `libLLVM.so`, the
runtimes and libc++ replace LLVM 13, installed under `/usr/lib/llvm-23`
with `llvm-config`, the CMake packages and alternatives(8).  The
target suites have run (step 4); classifying compiler-rt's remaining
failures continues in T2
([Plan Toolchain and C library](Plan-Toolchain-and-C-library)), with
the steps that depend on Mesa 26 (the X server, retiring Mesa 21.3;
[Plan-Mesa-26](Plan-Mesa-26)) on trunk.  Further LLVM work
is done on topic branches named `llvm-<topic>`, merged into trunk when
done.

## What it replaces

| Today (LLVM 13, 2021) | Where | Role |
|---|---|---|
| clang, LLVM tools and libraries | `external/apache2/llvm` (`dist/`: llvm, clang, libcxx headers) | `MKLLVM`: clang next to GCC; `MKLLVMRT`: LLVM libraries for Mesa |
| the cross clang | `tools/llvm`, `tools/llvm-lib`, `tools/llvm-clang`, `tools/llvm-tblgen`, `tools/llvm-clang-tblgen`, `tools/llvm-include` | `build.sh -c clang` |
| libc++ on libcxxrt | `external/bsd/libc++` (libcxxrt embedded in `libc++.so.1`) | C++ library of clang builds |
| compiler-rt builtins | `sys/external/bsd/compiler_rt/dist`, compiled into libc, libm and libkern | replaces libgcc when clang builds base |
| sanitizers | `external/bsd/compiler_rt/lib/clang` | |
| libunwind | `sys/lib/libunwind` (a copy of LLVM's, maintained in place) | in libc on x86_64 and i386, the one unwinder for both compilers; replaces libgcc_eh there |

Around 8,000 lines of hand-written make files and a hand-run configure
make up the old build.

## Decisions

- **Two projects, one upstream tag.**  `sys/external/bsd/compiler_rt`
  imports compiler-rt, because kernels build from `sys/` alone and
  libkern needs the builtins; `external/apache2/llvm` imports the rest
  (llvm, clang, lld, libunwind, libcxx, libcxxabi, runtimes, cmake,
  third-party).  Both record the same `llvmorg-23.1.x` tag; they are
  imported and merged together.
- **libc++ on libc++abi**, as upstream builds it, in place of
  libcxxrt.  libc++ keeps its stable ABI 1 (`std::__1`), so the
  library stays `libc++.so.1`, minor 1.1; the C++ ABI runtime moves to
  `libc++abi.so.1`, which `libc++.so.1` lists as needed, so programs
  linked against the old library still find `__cxa_*`.  libc++'s ABI 2
  is upstream's unstable one and is not used.  Checked against the
  old library's exports (LLVM 13's ABI list; libcxxrt's names from
  FreeBSD's version map): what is gone was internal to the library,
  except four cases old programs could reference: debug mode
  (`_LIBCPP_DEBUG`), the addresses of the C++03 tag objects
  (`std::adopt_lock` and the like), LLVM 13's `std::format_error` in
  C++20 code, and libcxxrt's `pathscale::` extensions.  Those fail at
  load time with an undefined symbol.
- **Full strength once selected.**  `MKLLVM` stays opt-in.  With
  `MKLLVM=yes`, everything useful and stable in LLVM is built: clang,
  lld, the LLVM binary tools, compiler-rt with the sanitizers,
  libunwind, libc++abi and libc++, the LLVM libraries, all stable
  targets.  Components are coarse (`components.toml`), and the set
  follows upstream: components and targets come in as LLVM declares
  them stable and go as it deprecates them.
- **The building compiler is separate from the installed toolchains.**
  `build.sh -c clang` makes clang the compiler that builds the system;
  it no longer turns GCC off.  Installing GCC is `MKGCC`'s choice
  alone.  GCC's support libraries (libgcc, libstdc++) are still built
  by their own GCC, so installing them needs that GCC in the toolchain.
- **lld is clang's default linker** (`-fuse-ld` not needed); GNU ld
  stays the linker of GCC builds until T2.
- **Old C++ binaries keep running** on the new `libc++.so.1` where
  the export check allows; any that need what is gone run in a
  sysroot of the release they were built for (a chroot today, a
  container once there are containers: see the Roadmap's C5).
- **GCC remains the default building compiler** until clang 23 builds
  base cleanly; then the choice is made again, with T2's GCC 16.

## Configurations

Each part of the build is one CMake configuration, recorded with the
import (the cmake command line and a toolchain file for the NetBSD
target in the project directory), configured and built once by the
maintainer, and read by the CMake reader:

- **host**: llvm-tblgen, clang-tblgen, and the cross clang, lld and
  binary tools that `build.sh` builds as tools (emitted with `-H`);
- **target compilers**: clang, lld, the LLVM tools and libraries for
  the installed system;
- **runtimes**: libunwind, libc++abi, libc++, with the
  `runtimes/` build;
- **compiler-rt**: the builtins (as source lists for libc, libm and
  libkern, which compile them in) and the sanitizers.

Configured files differ by target (`llvm-config.h` names the default
triple; builtins sources differ per architecture).  The target and
runtimes configurations are therefore run once per `MACHINE_ARCH` and
merged into one generated tree
([One output for every port](Importing-upstream-projects#one-output-for-every-port)).
For x86_64 and i386 the differences are few: the triple in the
programs' run path (`$ORIGIN/../lib/<triple>`), BLAKE3's x86-64
assembly in `LLVMSupport`, and three kept files per port under
`target/kept-<arch>/` (`llvm-config.h`, `LLVMConfig.cmake`,
`LLVMExports-release.cmake`).  The builtins source lists stay per
architecture.  x86_64 and i386 are built; aarch64 comes next.

## Steps

1. **Import.**  Both projects at the same `llvmorg-23.1.x` tag on
   their vendor branches, with their `[paths]` and license setup
   (Apache-2.0 WITH LLVM-exception permissive; anything else found is
   listed).  *Done:* `llvmorg-23.1.7`.
   Upstream's layout is kept (`dist/llvm`, `dist/clang`, ...,
   `dist/compiler-rt`), and the test suites are left out with
   `import.conf`'s `exclude`, since they run from an upstream checkout:
   17,686 files for llvm, 1,766 for compiler-rt.  Six files are not
   permissive, all allowlisted with reasons (`config.guess`, three
   CC-BY community documents, two misspelt SPDX tags).  After the
   import alone, the default build (GCC, no `MKLLVM`, `MKLLVMRT` or `MKLIBCXX`) still
   builds: libc, libm and libkern compile the new builtins, with libm's
   and the builtins' exports unchanged.  The old LLVM 13 Makefiles now
   point at sources they cannot build; steps 2 to 4 replace them.
   The LLVM 13 build files (the LLVM build, libc++, the sanitizers,
   Mesa's LLVM parts) stop with an error until they are replaced, so
   X11 builds needed `MKLLVMRT=no` until step 4.
   libc, libm and libkern now compile compiler-rt 23's builtins from
   their old hand-written lists (the same subset as before; GCC's
   libgcc supplies the rest); compiler-rt's builtins suite, run in
   step 3, passes on NetBSD/x86_64.
   Open for step 3: libc carries the profile runtime, which must match
   the system clang's instrumentation (raw profile version), so it
   moves with clang, not before it; its exports in `libc.so.12`
   changed with LLVM 23 (`__gcov_flush` gone, `__gcov_dump` and
   `__gcov_reset` new).  Upstream builds it as `libclang_rt.profile.a`,
   linked by the clang driver; whether it leaves libc, and what
   `libc.so.12` keeps for compatibility, is decided there.
2. **Host tools.**  The host configuration; generated host Makefiles
   replace `tools/llvm*`.  Proof: the tools build produces a cross
   clang 23 whose output on a corpus (the tree's own sources, as
   assembly and objects) is identical to that of the same clang built
   by CMake.  *Done.*  The host configuration is `[cmake.host]` in
   LLVM's `import.conf` (CMake arguments, targets, probe settings, the
   libraries the tree provides); `vendor cmake -c host` configures it
   and writes `external/apache2/llvm/host`.  It builds clang, lld, the
   LLVM binary tools, the tblgen programs and clang's resource headers
   for every target, with lld as clang's default linker and zlib and
   zstd from `tools/libz` and `tools/libzstd`.  What CMake learnt from
   the configuring host is decided again on the building host: its
   checks, and the headers LLVM sets by platform, are probes compiled
   and run at build time; the host and native-target values come from
   the building compiler; the configuring compiler's warning options
   and its linker's options are not kept.  What stays as configured is
   what does not depend on the host: options, versions, the targets.
   Known limit: on BSD build hosts the backtrace probe finds nothing
   (`backtrace()` is in libexecinfo there, which CMake's check on
   Linux did not link), so the cross tools print no backtrace when
   they crash.
   `tools/llvm` builds the tree and installs
   `${MACHINE_GNU_PLATFORM}-clang` (with `-clang++` and `-clang-cpp`),
   `${MACHINE_GNU_PLATFORM}-ld.lld`, the tblgen programs and LLVM
   tools under the `nb` prefix, and the resource headers under
   `${TOOLDIR}/lib/clang/23`, where clang looks for them beside its
   binary.  The corpus: `bin`, `sbin`, `usr.bin`, `usr.sbin`, ATF,
   lutok and kyua, in seven target and option sets (x86_64 at three
   levels, aarch64, i386 with `-g`, riscv64, armv7); assembly and
   objects identical, except that `-g` output names the header
   directory's path; programs linked by both lld builds identical.
   Open: a build with `MKLLVMRT` only (Mesa's LLVM, no clang) or with
   `EXTERNAL_TOOLCHAIN` builds all of it rather than only the tblgen
   programs.
3. **Runtimes.**  compiler-rt builtins for libc, libm and libkern;
   libunwind replacing `sys/lib/libunwind`; libc++abi and
   `libc++.so.1.1`; the sanitizers.  Proof as in F1 (objects, symbols,
   code, link order against CMake's build), then upstream's suites in
   the VM: libc++'s (over `ssh.py`), libc++abi's, libunwind's,
   compiler-rt's.  Their failures, classified, are the core gap list:
   fixed in libc, libpthread or the kernel, never worked around in
   LLVM.  Results on x86_64: compiler-rt's builtins suite passes (184
   tests; the rest do not apply to x86_64); libc++abi's suite passes;
   libunwind's passes; of libc++'s 11,481 tests 9,955 pass.  The
   sanitizers' own suites compile and run each test on the target, so
   they run in step 4, with the target clang.  Core gaps the suites
   exposed, fixed: libc's system call stubs carry unwind information,
   so that a backtrace taken in a signal handler gets past the system
   call the signal interrupted; `<stdint.h>`'s `INT32_C` and the rest
   paste the compiler's suffix directly, instead of expanding a
   program's own macro named `U` or `L`; `open` with `O_NOFOLLOW` on a
   symbolic link fails with `ELOOP`, as POSIX requires, where NetBSD
   returned `EFTYPE` (libc++'s `remove_all` of a link to a directory
   relies on it).  Remaining, by cause: clang header modules
   (`-fmodules`, 113 tests: redefinitions in libc++'s `<wchar.h>`;
   C++20's `import std` works); strict `_XOPEN_SOURCE` modes hide the
   NetBSD extensions libc++ uses (`LC_C_LOCALE`, the `_l` functions),
   as on FreeBSD (64 tests); locale data (about 40 tests): no eras or
   alternative digits (`%EC`, `%Od` in `ja_JP`), other abbreviations
   than glibc's (`fr_FR`), byte-order collation; and libc++ bugs and
   test assumptions, offered upstream as reports (`std::print`
   reports `ferror()`'s result as an errno; `<cuchar>` lacks
   `c8rtomb`, which NetBSD's libc has; RLIMIT_NPROC does not limit
   threads; the C locale's codeset is called `646`).  Tests that check
   permissions run as an unprivileged user (as root they fail).
   libc++'s atomic wait polls with `nanosleep` on NetBSD, and two of
   its lost-wakeup tests hang; with a futex backend (NetBSD's
   `__futex`) all of `std/atomics` and `std/thread` pass and a wake
   takes tens of microseconds instead of milliseconds.  It is offered
   upstream as a report, and comes into the tree with that answer.
   `import std;` and `import std.compat;` work: the modules' sources
   install in `/usr/share/libc++/v1` and `libc++.modules.json` beside
   the library, as upstream installs them.  Programs built against the
   previous `libc++.so.1` (LLVM 13's libc++ on libcxxrt) run against
   the new one: every symbol they import resolves, and of 4,670 such
   programs (libc++'s own tests) the same ones pass, except two
   `random_device` tests (it now draws from `arc4random` and accepts
   any token) and programs linked without PIE that copy libcxxrt's
   `type_info` vtables (72 bytes; libc++abi's are 80), which crash
   matching exceptions; ld.elf_so now names such short copies, and
   relinking fixes them.
   One unwinder for the system, for both compilers: LLVM's libunwind,
   compiled into libc on x86_64 and i386 from upstream's source lists
   (the other architectures keep `sys/lib/libunwind` until theirs are
   written), with libgcc_eh gone there (`HAVE_LIBGCC_EH=no`), as
   clang's NetBSD driver expects (it links no libgcc on these
   architectures).  libgcc_s keeps every version name it defined, so
   programs and libstdc++ built against the unwinder it carried find
   theirs in libc (ld.elf_so binds a versioned reference to an
   unversioned definition).  GCC on x86 passes `--eh-frame-hdr` to
   static links too, as clang does: the unwinder finds tables through
   `PT_GNU_EH_FRAME`, also in static programs; GCC 16's import keeps
   that change.  libc++ and libc++abi link no libgcc_s.
   The builtins libc carries come from upstream's own list for the
   architecture (compiler-rt's CMake build, written as a fragment by
   `vendor cmake -c`), less what NetBSD's libc has no use for, each
   reason in libc's Makefile.  One core gap stays open, by decision:
   `__builtin_cpu_supports` and `target_clones` need `__cpu_model`
   and `__cpu_indicator_init`, which upstream makes hidden so that each
   program carries its own copy; a shared libc cannot give that, so
   clang-built programs using them do not link yet.  The fix is a
   static companion to libc, linked by every `-lc` (`/usr/lib/libc.so`
   as a linker script, as glibc's `libc_nonshared.a`).
   The sanitizer, profile, xray, fuzzer and ORC runtimes are generated
   from compiler-rt's CMake build (`vendor cmake -c
   sanitizers-x86_64`, into `external/bsd/compiler_rt/x86_64`), the
   C++ parts on libc++ and libc++abi, and install as upstream installs
   them in clang 23's resource directory,
   `/usr/lib/llvm-23/lib/clang/23` (`lib/netbsd`, `include`,
   `share`), where the target clang of step 4 looks beside its binary.
   The sanitizers register their atexit handlers as
   `__cxa_atexit(f, NULL, NULL)`, which is how the C++ ABI defines
   atexit (3.3.6.3); libc accepts a null handle, where NetBSD's
   asserts, and runs such a handler when the object it lies in is
   unloaded (as FreeBSD does), not at exit in unmapped code.  asan, tsan, msan and the fuzzer on asan need ASLR off for
   the program, as upstream's NetBSD port does: their shadow and
   application ranges are fixed.  The object every such program links
   (clang's `asan_static`, `tsan` and `msan` archives, GCC's
   `libasan_preinit.o` and `libtsan_preinit.o`) carries a PaX note
   asking for it, and the kernel combines a program's PaX notes (an
   explicit disable wins), so no `paxctl +a` is needed; a program
   linked against the shared tsan runtime alone still needs it.
   ubsan, safe-stack, profile and xray run with ASLR.  The direction:
   ASLR and the sanitizers together where the layout allows it, at no
   cost to other programs: tsan's mapping is the runtime's alone (instrumented
   code calls into it), so it can choose a layout at start-up; asan can
   place its shadow at start-up: instrumented code then loads the
   shadow base once per function instead of materializing the fixed
   offset (`0x400000000000`, too wide for an immediate) at every
   check, and measured no slower (bzip2, sqlite and lua built with
   `-asan-force-dynamic-shadow`: 1 to 5 % faster than the fixed
   offset, against 1.5x to 2.9x for asan itself); msan's layout is compiled
   into the program and keeps ASLR off.  Open: CFI needs LTO, which
   clang's NetBSD driver refuses (step 4); tsan wraps a shared object's atexit handlers in
   its own function, so they still run at exit, not at dlclose; GCC's
   `-static-libasan` and `-static-libtsan` link no sanitizer runtime
   at all (its driver's specs, GCC 16's import); the 32-bit runtimes come with i386's
   configuration.
   i386: the runtimes configuration is merged for x86_64 and i386, and
   the libc++ runtimes build for i386 and for amd64's 32-bit compat
   libraries, which share the native headers and modules.  libc++'s
   C++20 waits use the 8-byte atomic helpers, which userland libc has
   on an `atomic_cas_64` that is `cmpxchg8b` or, on a 486, a
   restartable atomic sequence
   ([Atomic operations in userland](Atomic-operations-in-userland)).
   amd64's 32-bit compat libraries are compiled for the x86-64
   baseline (`-march=x86-64 -mfpmath=sse`,
   `compat/amd64/i386/bsd.i386.mk`): they run only on amd64
   processors, so they inline `cmpxchg8b` and do floating point in SSE2,
   each operation rounded to its type as in the 64-bit libraries
   (values still return in `%st(0)`, the i386 ABI's way).  GCC's `-m32`
   assumed that baseline already; clang's targeted the 486.  ld.elf_so,
   built without SSE, empties `COMPAT_FPMATH`: it does no floating
   point.
4. **Target compilers.**  clang, lld, the binary tools and the LLVM
   libraries, including those Mesa uses (`MKLLVMRT`), with the
   components in `components.toml`, their set lists and man pages.
   Installed as upstream installs them, for other software to build
   on, in a tree of its own version, `/usr/lib/llvm-23/` (`bin`,
   `include`, `lib`, `lib/cmake`, `share`), registered as the `llvm`
   alternative so that `/usr/bin/clang` and the other plain names
   link into it ([Roadmap](Roadmap) T6): the headers (`llvm`, `llvm-c`, `clang`, `clang-c`, `lld`), the
   shared libraries under every file name upstream installs
   (`libLLVM.so`, the whole of LLVM, which Mesa links too;
   `libclang-cpp.so`; the stable C API `libclang.so`), their sonames
   by NetBSD's rule, the major version only (`libLLVM.so.23`, where
   upstream's is `libLLVM.so.23.1`: the `.1` marks a release against
   its development branch, and a release keeps its interface through
   its point releases), the static component libraries,
   `llvm-config`, clang's runtime archives in its resource directory
   (`libclang_rt.profile.a`, which clang links for `--coverage` and
   `-fprofile-instr-generate`: libc no longer carries the profile
   runtime, which upstream builds hidden into each program), and the
   CMake package files (`LLVMConfig.cmake`,
   `ClangConfig.cmake`, `LLDConfig.cmake`) so that
   `find_package(LLVM)` works.  `libLLVM.so` changes its interface
   with each LLVM release, as upstream's does: software built against
   one release keeps finding it by its versioned name and tree, the
   previous release's shared libraries stay in a compatibility set for
   a release or two, and pkgsrc can install other versions beside it.
   Proof as in step 3, and upstream's suites with the target clang
   and lld.  *Done:* 23.1.7.  lit runs on the build host; every tool
   and test program it starts runs on an aiBSD test machine through a
   remote-execution wrapper, which sees the same paths through a
   shared tree
   ([Testing a cross toolchain](System-tests#testing-a-cross-toolchain)).
   clang: 23,049 tests pass, 657 fail, most of them HLSL and DirectX
   code generation tests and driver tests of the installed layout,
   which find the wrapper's link directory where clang expects its
   own tree; the installed `/usr/lib/llvm-23/bin/clang` gives the
   right paths.  lld: 3,191 pass, 8 fail, all artefacts of the
   harness.  compiler-rt: 2,148 pass, 108 fail, 4 time out, 1,455 are
   unsupported.  The core gaps compiler-rt exposed, fixed:
   `pthread_create` accepted a stack size near `SIZE_MAX` (stack and
   guard, rounded up to pages, summed to zero, and `mmap` of zero
   bytes with `MAP_ANON` succeeds, so the thread started on a stack
   nobody had mapped for it) and now fails with `EINVAL`; the
   sanitizers intercept `__libc_thr_create`, `__libc_thr_join` and
   `__libc_thr_detach`, the names `<pthread.h>` gives
   `pthread_create`, `pthread_join` and `pthread_detach`, so tsan sees
   joins (its failures 118 to 24: every joined thread had been
   reported as leaked) and asan and lsan see thread exits; and asan
   linked statically keeps the main thread registered through
   `exit()`.  There it holds per-thread state in a C++ `thread_local`
   object, whose destructor `exit()` runs before the atexit handlers,
   so lsan's exit-time check had already lost the main thread's stack
   and TLS as roots and reported what only they reached as leaked
   (libFuzzer's failures 64 to 22).  Both fixes are glue in
   `external/bsd/compiler_rt`, outside the pristine `dist/`
   ([Importing upstream projects](Importing-upstream-projects#local-changes-glue-outside-dist)),
   added to the generated runtime builds by the hand-written
   `x86_64/Makefile.inc` and each compiled with the flags of the
   upstream file it extends: `libc_thr_interceptors.cpp` forwards the
   three `__libc_thr_*` names to the runtime's own `pthread_*`
   interceptors; `asan_static_tsd.cpp` is static asan's TSD
   destructor, hooked in by compiling `asan_rtl.cpp` with
   `-DPlatformTSDDtor=NetBSDStaticTSDDtor`, and keeps the main thread
   registered, as a pthread key would (`exit()` runs no TSD
   destructors).  `sys/external/bsd/compiler_rt/README.aibsd` lists
   them.  Open:
   the remaining failures ([Backlog](Backlog#testing)), static ubsan
   programs, which hang at start, and GCC's libsanitizer, which has
   the same `__libc_thr_*` gap ([Backlog](Backlog#build-tooling)).
   A zero-length anonymous mapping fails with `EINVAL`
   ([Virtual memory](Virtual-memory#the-mapping-calls-argument-rules)),
   so a size computation that wraps to zero no longer goes unnoticed.
   Mesa 26 builds against `llvm-config` 23.1.7, and llvmpipe renders
   correctly.  gallivm compiles shaders with MCJIT, and where LLVM
   lowers an intrinsic to a library call (`sinf` and `cosf` for the
   16-bit floats of mediump GLSL, `floorf` and its kin without
   SSE4.1), MCJIT's lookup ends in LLVM's process symbol search, which
   uses the `dlopen(NULL)` handle.  libm need not be visible there: a
   program that does not use it has it only as a dependency of
   libgallium, which glvnd loads with `RTLD_LOCAL`, and the shader
   then calls a null pointer.  xsrc's
   `external/mit/mesa/compat/gallivm_libm.cpp`, glue built into
   libgallium by each architecture's `Makefile.inc`, registers the
   libm functions shaders may call with that search
   (`sys::DynamicLibrary::AddSymbol`) when libgallium is loaded;
   registered symbols are looked at first.
   `tests/lib/mesa/t_llvmpipe` draws with mediump `sin` and `cos` from
   a program without libm, on EGL's surfaceless platform; on current
   x86_64 hardware its shaders no longer reach a libm call, so it
   lacks a failing variant ([Backlog](Backlog#testing)).
   Built for x86_64 and i386 from one merged tree (`MKLLVM` and
   `MKLLVMRT` behave the same on both); its set entries are in the
   machine-independent lists.  Mesa 21.3 and 19 no longer use LLVM
   at all (their LLVM code was written for LLVM 13): llvmpipe, r300,
   r600 and radeonsi come with Mesa 26 on the ports that build it
   ([Backlog](Backlog#graphics-userland)).  With `MKCOMPATX11` the
   compat build also makes a 32-bit `libLLVM.so` (the `compat` list of
   the target configuration: `libLLVM.so` and what it links, the
   archives private), installed in `/usr/lib/llvm-23/lib/i386`, for the
   32-bit Mesa's llvmpipe
   ([32-bit libraries on amd64](32-bit-libraries-on-amd64)).
5. **Building compiler and installed toolchains apart.**  `-c clang`
   without `MKGCC=no`; set lists and `bsd.own.mk` follow.  Proof: base
   builds with `-c gcc` and with `-c clang`, each installing both
   toolchains.
6. **Base with clang 23.**  The whole tree, kernels and modules
   included, built by clang 23 for x86_64, then aarch64 and i386; what
   it exposes is fixed where it belongs (core first).  GCC 14 keeps
   building it too.
7. **Switch.**  The VM test runs (ATF, and the LLVM suites) pass as
   before or better; LLVM 13 is removed (old directories, `tools/llvm*`,
   set-list entries made obsolete), and the netboot systems get the
   new toolchain with the new libc.  *Merged into trunk*; the target
   suites (clang, lld, compiler-rt) ran there (step 4).

## Not in T1

- lldb (T3, with the kernel debugging work), clang-tools-extra beyond
  what the components start with, libclc (G4), OpenMP offload, MLIR
  and Flang (pkgsrc): later components of the same import.
- Profiling (PGO, AutoFDO, BOLT: T4) and hardening (CFI, SafeStack,
  Scudo, GWP-ASan: T5).
- C23 headers on compiler built-ins (`<stdbit.h>`, `<stdckdint.h>`),
  written once for clang 23 and GCC 16, the classification of
  compiler-rt's remaining failures, and the regeneration of the
  runtime configuration against libc's additions: T2
  ([Plan Toolchain and C library](Plan-Toolchain-and-C-library)).

