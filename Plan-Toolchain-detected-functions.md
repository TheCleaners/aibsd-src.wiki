*Project · [Plans](Plans) · changes [Building](Building) · [contents](Home)*

# Plan: what the toolchains detect (C2a)

[Roadmap](Roadmap) item C2a.  LLVM 23 and GCC 16 configure their
runtime libraries by probing libc.  A probe that fails turns a feature
off without an error, so a missing function shows up as a quietly
weaker libc++, libstdc++ or compiler-rt, not as a build failure.  This
item finds those probes and makes them pass before T1 and T2 import
the compilers.

## How it was measured

- **LLVM 23** (release/23.x): the runtimes build (libc++, libc++abi,
  libunwind, compiler-rt with the sanitizers) as a cross build against
  this tree's headers and libraries, with the CMake probes and each
  shared library's undefined symbols checked against what our
  libraries export.
- **GCC 16** (releases/gcc-16): libstdc++ and libgomp are configured
  natively on NetBSD, since a NetBSD build takes its settings from a
  native configure (the cross path is a short fixed list).  libatomic's
  configure needs GCC 16 itself and is measured with
  [T2](Plan-Toolchain-and-C-library).

The noise is left out: probes for other systems (Windows, IRIX,
Solaris, Linux-only headers), documentation tools, and probes whose
answer is right for NetBSD (`dlsym` lives in libc, not `-ldl`).

## Findings

| Probe | Who | Effect when missing | Work |
|---|---|---|---|
| `max_align_t` defined twice | compiler-rt (any C11/C++ file reaching `<sys/stddef.h>` and clang's `<stddef.h>`) | build error | done: `<sys/stddef.h>` follows the compilers' definition and guards |
| `uselocale` | libstdc++ | the "generic" locale model: no per-thread locales in iostreams | done: `uselocale()`; locale-dependent functions, the `<ctype.h>` macros and `MB_CUR_MAX` follow the thread's locale |
| `dirfd` as a function | libstdc++ | `std::filesystem` directory iteration without `*at()` calls | `dirfd()` in libc; the macro is gone (a function-like macro breaks `::dirfd(...)` in C++) |
| `secure_getenv` | libstdc++, libgomp | falls back to plain `getenv` in set-id programs | `secure_getenv()` (POSIX 2024) |
| `fwrite_unlocked` | libstdc++ | `std::print` and stream output take the lock per call | `fwrite_unlocked()` and its family, as FreeBSD has them |
| `getauxval` / `elf_aux_info`, `<sys/auxv.h>`, `AT_HWCAP`/`AT_HWCAP2` | compiler-rt | aarch64: no LSE atomics detection, function multiversioning unimplemented, SME ABI routines not built | done: the kernel passes `AT_HWCAP`/`AT_HWCAP2` (x86 and aarch64); `elf_aux_info()` and `getauxval()` read them; see [The auxiliary vector](The-auxiliary-vector-and-CPU-features) |
| `_XOPEN_VERSION` | libstdc++ (`realpath` probe) | `std::filesystem::canonical` without `realpath` | belongs to the version raise in [T2](Plan-Toolchain-and-C-library#why-lockstep-and-the-order-inside-it): defined only as far as the conformance suites pass |

Positive results worth keeping: the C1 clock waits
(`pthread_cond_clockwait`, `pthread_mutex_clocklock`),
`__cxa_thread_atexit_impl`, `aligned_alloc`, `timespec_get`,
`getentropy`, `arc4random`, `utimensat`, `fdopendir`, `unlinkat`.

## Steps

1. `<sys/stddef.h>` `max_align_t`.  Done.  The definition uses the
   member names of the compiler in use (`__clang_max_align_nonce1/2`
   under clang, GCC's under GCC): a C++ program in which one file
   includes the compiler's `<stddef.h>` first and another ours then
   sees one definition, as C++'s one-definition rule requires (LTO's
   `-Wodr` checks it).  The alignment is the compiler's too.
2. `dirfd()`, `secure_getenv()`, `fwrite_unlocked()` family: small libc
   additions, each with ATF tests and a manual page.  Done; libstdc++
   and libgomp now find all three.
3. Auxiliary vector: hardware capability words from the kernel (aarch64
   first, then arm and riscv), `elf_aux_info()` and `getauxval()`,
   `<sys/auxv.h>`.  New `AT_*` numbers are numbered ABI (see
   [Numbered ABI spaces](Numbered-ABI-spaces)).  Done for x86 and
   aarch64 (`AT_HWCAP` 16, `AT_HWCAP2` 26); 32-bit arm and riscv
   follow when those ports' toolchains come up.
4. `uselocale()`: per-thread locales.  Done.  The `<ctype.h>` macros
   and `MB_CUR_MAX` read the global tables until a thread first
   installs a locale of its own, then follow the calling thread.
   `setlocale()` acts on the global locale only, and `newlocale()` with
   no base starts from the POSIX locale.
5. Measure again: the same probes pass, nothing new fails.  Done.
   - LLVM 23 runtimes (libc++, libc++abi, libunwind, compiler-rt):
     `HAVE_GETAUXVAL`, `HAVE_ELF_AUX_INFO` and `COMPILER_RT_HAS_AUXV`
     now pass; no probe that passed before fails.  The build is clean.
   - GCC 16 libstdc++: `dirfd`, `secure_getenv`, `uselocale` and
     `fwrite_unlocked` now pass; libgomp: `secure_getenv`.  Nothing
     newly fails.
   - aarch64 compiler-rt builtins find `<sys/auxv.h>` and enable the
     SME ABI routines.  Its CPU feature code (function multiversioning
     and the LSE atomics switch) chooses its source by OS and has no
     NetBSD branch, so it still reports no features.  Taking the
     `elf_aux_info` branch FreeBSD and OpenBSD use works unchanged:
     in qemu it detects LSE and the full feature set.  This belongs
     in the LLVM 23 import (T1) and upstream.
