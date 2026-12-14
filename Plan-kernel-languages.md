*Project · [Plans](Plans) · changes [Building](Building) · [contents](Home)*

# Plan: kernel languages (C23, a C++23 subset, Rust) (T8)

Scope of roadmap milestone **T8**: which language standards kernel
code is written to, whether C++ joins C in the kernel and on what
terms, and how C++ exceptions and type information would fit the
kernel's debugger, type data and recovery.  Written before
implementation; the C++ part starts as an experiment whose results
decide it.  See the [Roadmap](Roadmap#phase-1--toolchain-and-graphics-in-parallel),
[the Rust policy](DRM-integration#rust-drivers), and
[CTF: type data for DTrace](CTF-type-data-for-DTrace).

## Rust

The policy stands: kernel Rust only for a Linux Rust driver that would
otherwise be missing (Apple's GPU driver, NVIDIA's nova if nouveau
stops covering new GPUs), opt-in and on the ports that need it
([Rust drivers](DRM-integration#rust-drivers)).  It is revisited once
GCC's Rust front end can build kernel code: rustc is LLVM-only, so
kernel Rust today breaks the rule that GCC and LLVM are equally
first-class.  Rust in user space is allowed.

## The standards rule

The baseline is what **both** GCC 16 or later and LLVM 23 or later
implement.  Nothing new is written for the older compilers.

- **Kernel C** is C23 (`CSTD=gnu23`, the GNU dialect, as for
  userland) once the switch to LLVM 23 and GCC 16 lands
  ([Plan Toolchain and C library](Plan-Toolchain-and-C-library#c23-in-base)): `typeof`, `constexpr`, `auto`, `nullptr`, standard attributes.
  The `cleanup` attribute gives lock guards in plain C, as Linux's
  `guard()` does.
- **Kernel C++**, if the experiment below is adopted, is `-std=c++23`
  minus a ban list, enforced by building every C++ file with both
  compilers.  The ban list is the union of:
  - **kernel exclusions**: exceptions and RTTI except under the rules
    below, modules, coroutines, thread-safe statics, the hosted
    standard library;
  - **what clang 23 has not finished of C++23**: the extended
    floating-point types, explicit lifetime management
    (`start_lifetime_as`), class template argument deduction from
    inherited constructors, and full UAX #31 identifiers.

  The status this rests on: GCC 16 makes C++20 the default, has only
  modules experimental, closes its remaining C++23 gaps, and has C++26
  experimental; clang 23's C++20 lacks only parts of coroutines,
  generalized non-type template parameters, alias template deduction
  and nested inline namespaces.  C++26 waits until both compilers mark
  it complete; then the baseline moves up.
- **The library**: C++23's freestanding headers plus a small set in
  the manner of Zircon's `ktl` (`span`, `optional`, `expected`,
  `atomic_ref`, `unique_ptr` with the kernel's allocators).

## Prior art

| System | Kernel C++ |
|---|---|
| Windows | C++ in drivers under `/kernel` (no exceptions, no RTTI) |
| XNU | IOKit in Embedded C++, `-fapple-kext`, its own type information (`OSMetaClass`) |
| Zircon | a C++ kernel with `ktl`, moving its core to Rust: its kernel tree has 795 `.rs` files to 397 `.cc` files |
| Haiku | a C++ kernel (385 `.cpp` files) |
| Linux | C++ refused more than once; Rust chosen, for memory safety |
| NetBSD | in-kernel Lua (lua(4)), precedent for a second language in the kernel |

## What it takes

**Headers, measured.**  The core kernel headers (`param`, `systm`,
`kmem`, `mutex`, `condvar`, `callout`, `device`, `bus`, `proc`, `mbuf`,
`queue`, `kthread`, `uvm_extern`) compiled as C++23 with the kernel's
flags:
- clang: 21 errors, in two headers: `sys/pslist.h` uses `new` as a
  parameter name and converts `void *` implicitly; `sys/timearith.h`
  uses `restrict`.
- GCC: 80 errors, adding `sys/sdt.h` (a `void` conditional expression
  in the probe macros) and `sys/atomic.h` (`__typeof_unqual__`, which
  GCC accepts only in C).

So readiness is a handful of headers, not the tree.  To recheck with
LLVM 23 and GCC 16.

**Runtime support**: `operator new` and `delete` over `kmem_alloc`,
with sleeping and non-sleeping forms; `__cxa_pure_virtual`;
`.init_array` constructors run at boot and by the module loader;
`-fno-threadsafe-statics`; `extern "C"` at every module boundary.

**For C++**: cheap to enable (the same compilers, so toolchain parity
holds; the same ABI and DWARF; no binding generator); RAII for locks and
reference counts; strong time types (ticks, nanoseconds, `sbintime_t`)
for the [timer work](Plan-high-resolution-timers-and-realtime); type-safe
containers in place of the `queue.h` and `pslist.h` macros; `constexpr`
tables; C++ kernel code from Zircon and Haiku (MIT) can be ported.

**Against C++**: it is not memory-safe (use after free and data races
remain); CTF cannot describe classes, templates or namespaces, so
DTrace and the [event stream](Plan-kernel-observability) lose types
inside C++ unless C++ stays behind `extern "C"` with plain structures
or CTF learns C++ (below); ddb, ksyms and DTrace's probe names need a
demangler; the dialect must be enforced (exceptions and RTTI only as
below, template bloat, stack use from inlining); module boundaries
stay plain C.

## The experiment

1. Make the failing headers C++-clean.
2. Add the runtime support and the `ktl`-style headers.
3. Check ctfconvert and DTrace on C++ objects.
4. Write one leaf subsystem in C++ behind a C interface; the candidate
   is `adapt_timeout(9)` from the
   [timer plan](Plan-high-resolution-timers-and-realtime#aibsds-own-contributions).
5. Measure code size, stack use, CTF coverage, and how easily the code
   is reviewed.
6. Decide: C++ for leaf subsystems and drivers if the results are good.

## C++ exceptions and RTTI with ddb, CTF and recovery

aiBSD's own, and without precedent: no kernel has tied exceptions to
its debugger, its crash records or its recovery.

**Prior art.**  Gylfason and Hjálmtýsson's C++ exception runtime for
the Linux kernel worked, but a throw cost far more than an error
return, and it never spread.  Linux's guidance is to forget exceptions
in the kernel, the objections being that every critical section would
need protecting and that unwinding is deep on a small stack.  Windows'
kernel structured exception handling only probes user memory and does
not carry C++ exceptions.

**Nothing paid when unused.**  Only C++ files that opt in are built
with `-fexceptions`.  Table-based unwinding adds no instructions on the
normal path: the costs are the unwind tables, which are measured, and
the throw itself.  Throws are for rare "this instance is broken"
failures; expected errors travel as `std::expected`.

**Containment.**
- Every `extern "C"` boundary is `noexcept`, so an exception never
  crosses C frames, assembly, interrupt handlers or modules.
- Locks are RAII inside C++, so unwinding releases them.
- `__cxa_throw` panics with a diagnostic when called with a spin lock
  held or interrupts off; throws happen in thread context only.
- Exception objects come from a preallocated per-CPU pool: no sleeping,
  and never a silent failure.
- The unwinder is LLVM's libunwind (Apache 2.0 with the LLVM
  exception); its stack use on kernel stacks is measured.

**Integration.**
- An exception that reaches a `noexcept` boundary becomes a structured
  panic into ddb: its dynamic type, its contents printed through CTF,
  the throw site, and the stack captured during the two-phase unwind.
  A `show exception` command shows it again, and the record goes to the
  persistent panic log and the event stream (O1).
- `cxx:::throw` and `cxx:::catch` are DTrace probes carrying the type
  name, with counters per throw site; a storm of exceptions shows up
  in K9's timing health.
- A catch at a subsystem boundary is a recovery signal (H1): reset the
  driver instance, detach and reattach it through drvctl, or report to
  the repair agent.
- A DWARF CFI unwinder in the kernel also gives ddb and DTrace exact
  backtraces of all kernel code without frame pointers, which is why
  the hand-written assembly needs its unwind entries
  ([Backlog](Backlog#netbsd-core-changes), core change 17).

**RTTI through CTF.**
1. No compiler change: with `-fno-rtti -fexceptions`, GCC and clang
   emit `type_info` only for types thrown and caught; those are tied to
   CTF by their mangled names.
2. aiBSD's CTF version 3 tools gain C++ kinds: classes with their bases
   (offsets, virtual or not), vtable layout, names qualified by
   namespace, template instantiations as concrete types.  DWARF already
   carries all of it.  An object's dynamic type is then its vtable
   address, then that symbol, then the CTF class, so ddb prints objects
   as their real type, DTrace gets typed arguments for C++ functions,
   and the event stream describes C++ objects.
3. `dynamic_cast` and `typeid` backed by CTF, as a library
   (`ktl::dynamic_cast_ctf<T>`) rather than a compiler change, so GCC
   and clang stay equal.  It adds no code or data beyond the CTF that
   already ships; lookups are cached per vtable and kept off hot paths.

To verify: how ctfconvert handles C++ DWARF today (it takes clang 23's
C DWARF, a whole kernel's).

**Measured within the experiment**: the same subsystem built with and
without exceptions, comparing code and unwind-table size, the latency
from throw to catch, the unwinder's peak stack, and the hot path's
code.  If any result breaks "pay nothing for what is not used", the
fallback is `-fno-exceptions` with `std::expected`, keeping only the
CTF-based type information.
