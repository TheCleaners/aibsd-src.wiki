*Part C, chapter 7 (Userland foundations) · previous: [Program startup: crt0, initializers and finalizers](Program-startup) · [contents](Home) · next: [32-bit libraries on amd64](32-bit-libraries-on-amd64)*

# C++ runtime libraries on ELF

A C program needs libc.  A C++ program needs three more layers, and
how a system packages them decides what `c++ -o prog prog.cc` has to
put on the link line, what a static link pulls in, and whether two
libraries in one process can disagree about exceptions.  This page
explains the layers, the three ways ELF systems package them, the one
this tree uses for the LLVM 23 runtimes, and the `share/mk` mechanisms
that build it.

## Three layers

- **The C++ standard library**: `libc++` (LLVM's) or `libstdc++`
  (GCC's).  Containers, streams, `std::thread`, `std::filesystem`:
  everything the standard names in `std::`.
- **The C++ ABI library**: `libc++abi` (LLVM's), `libcxxrt`
  (PathScale's, used by NetBSD's older libc++ and by FreeBSD), or
  `libsupc++` (GCC's, inside libstdc++).  It implements the parts of
  the Itanium C++ ABI the compiler calls directly: throwing and
  catching (`__cxa_allocate_exception`, `__cxa_throw`,
  `__cxa_begin_catch`, the personality routine
  `__gxx_personality_v0`), run-time type information (the
  `type_info` classes, `__dynamic_cast`), thread-safe static
  initialization (`__cxa_guard_acquire`), the terminate handler, and
  `operator new` and `delete`.
- **The unwinder**: the `_Unwind_*` interface that walks the stack
  from `.eh_frame` data when an exception propagates.  NetBSD has two
  homes for it, chosen by `HAVE_LIBGCC_EH` (`bsd.own.mk`): GCC's
  `libgcc_s` and `libgcc_eh`, or libc itself.  On x86_64, i386,
  aarch64 and the earm ports, and in builds with LLVM, libc carries it: LLVM's `libunwind` where the
  architecture has its source list, NetBSD's older `sys/lib/libunwind`
  elsewhere.  [Signals and stack
  unwinding](Signals-and-stack-unwinding#the-unwinder) explains how it
  works and how it crosses signal frames.

The layering matters because of who calls whom.  The *compiler*
emits calls to the ABI library: every `throw`, every `try`, every
`dynamic_cast` and every function-local `static` becomes a reference
to a `__cxa_*` symbol or a `type_info` vtable in the object file
itself, not in libc++.  So every C++ link needs the ABI library on its
link line, even a program that uses nothing from `std::`.

It has to be *on the link line*, not merely reachable.  A program's
undefined symbols are resolved against the files the link names.  The
libraries a shared library lists in its `DT_NEEDED` entries are used
to check that shared library's own references, not to supply the
program's: lld does not look there for an executable's symbols, and
GNU ld stopped doing so by default when it stopped copying `DT_NEEDED`
entries.  `libc++.so` needing `libc++abi.so` is therefore not enough
for a program that throws.

What the compiler driver adds decides the rest.  clang, for a C++
link with libc++, adds `-lc++` (and `-lm` on NetBSD), and nothing for
the ABI library.  So `-lc++` alone must bring the ABI library in.

## Three layouts

**ABI library folded into libc++.**  One library holds both: NetBSD's
older libc++ (LLVM 13, `external/bsd/libc++`) compiled libcxxrt's
sources into its own build and shipped `libc++.so.1.0`.  `-lc++`
links everything; there is no separate ABI library on the system.
The cost shows when software (or another toolchain) links `-lc++abi`
or `-lcxxrt` explicitly: there is no such library to find, and if one
is added, a process can end up with two copies of the ABI library.

**Separate ABI library, `libc++.so` a linker script.**  `libc++.so`,
the name `-lc++` finds, is not a symbolic link but a small text file
the linker reads as a script:

```
INPUT(libc++.so.1 -lc++abi)
```

so `-lc++` links the real library and the ABI library both.  This is
upstream libc++'s default on Unix systems other than Apple
(`LIBCXX_ENABLE_ABI_LINKER_SCRIPT` in `libcxx/CMakeLists.txt`).
FreeBSD does the same with libcxxrt: its `libc++.so` is
`GROUP ( <libc++.so.N> <libdir>/libcxxrt.so )`.

**What this tree does.**  The LLVM 23 runtimes
(`external/apache2/llvm/runtimes`, [plan](Plan-LLVM-23)) use the
second layout for shared linking and the first for static linking:

- `libc++abi.so.1` (LLVM's C++ ABI library) is its own shared
  library;
- `libc++.so.1.1` lists it in its `DT_NEEDED` entries, and
  `/usr/lib/libc++.so` is the linker script
  `INPUT(libc++.so.1 -lc++abi)`;
- `libc++.a` carries libc++abi's objects, so a static C++ link with
  the `-lc++` the driver adds is complete
  (`LIBCXX_STATICALLY_LINK_ABI_IN_STATIC_LIBRARY`).

The reasons are the two the folded layout fails.  **One ABI library
per process**: the ABI library holds process state (the terminate
handler, each thread's caught-exception stack, the emergency buffer
for throwing when memory is short, the `type_info` objects of the
standard exception classes).  Two copies mean two sets of that state,
and which copy a given call reaches depends on symbol binding order.
With one shared `libc++abi.so.1` every component of a process uses
the same one.  **Third-party links**: software that links `-lc++abi`
itself, as upstream documents, finds a real library.

## Keeping the library's ABI

libc++ has two ABIs, selected by `_LIBCPP_ABI_VERSION` in the
generated `__config_site`: version 1 (the inline namespace
`std::__1`) is upstream's stable ABI, and version 2 (`std::__2`) its
unstable one, whose class layouts may change from one release to the
next.  A system library has to be stable, so the runtimes build
version 1, upstream's default, as NetBSD's libc++ always did.

The library therefore keeps its major: it is `libc++.so.1`, and the
minor goes from 1.0 to 1.1 (same ABI, more interfaces; see
[Numbered ABI spaces](Numbered-ABI-spaces#shared-library-versions)).
The C++ ABI runtime moving out does not break old programs: they
were linked against `libc++.so.1` and resolve their `__cxa_*`
references through it, and the dynamic linker finds those in
`libc++abi.so.1`, which `libc++.so.1.1` needs.

ABI 1 is stable for what programs may use, not for every exported
name.  Upstream has removed symbols from it since LLVM 13
(`libcxx/lib/abi/CHANGELOG.TXT` lists them and calls them internal).
An old program that used one fails at load time with an undefined
symbol; it cannot run with a silently changed layout.

Two installed things change with the import.  The headers move from
`/usr/include/c++/` to `/usr/include/c++/v1/`, where clang looks for
libc++'s headers (`Generic_GCC::addLibCxxIncludePaths()`: `c++/v1`
under the driver's `../include`, then the sysroot's `usr/include`);
there is no compatibility link at the old place.  And there is no
profiled `libc++_p.a`: the generated Makefiles set `MKPROFILE=no`, as
upstream builds no profiling libraries.

The runtimes are built for x86_64 and i386 from one merged
configuration
([One output for every port](Importing-upstream-projects#one-output-for-every-port)),
and for amd64's 32-bit compat libraries, which use i386's branches
([32-bit libraries on amd64](32-bit-libraries-on-amd64)).  What they
need from libc is there: libc++ 23's C++20 waits use the 8-byte helpers
(`__atomic_*_8`), which compilers call for the 486, NetBSD/i386's
target.  libc provides them on a userland `atomic_cas_64` that is
`lock cmpxchg8b` on every processor since the Pentium and a
restartable atomic sequence on a 486, chosen once when libc is loaded
([Atomic operations in userland](Atomic-operations-in-userland)).

## How the linker finds what a script names

`-lc++` searches the library path for `libc++.so` (or `libc++.a`
under `-static`).  When the file it finds is not ELF, the linker reads
it as a linker script.  Inside, `INPUT(file)` with a bare name is
searched for along the same library path (`-L` directories, then the
sysroot's library directories), and `-lname` inside `INPUT` is looked
up as `-lname` on the command line would be.  So the script names
`libc++.so.1` by its bare name and works both installed in
`/usr/lib` and in a cross build's sysroot.

## The share/mk mechanisms

Two variables, documented in `share/mk/bsd.README`, let `bsd.lib.mk`
build this layout:

- **`STATICSRCS`**: sources whose objects go into `lib${LIB}.a` only.
  `bsd.lib.mk` adds their objects to `STOBJS` (the archive's members)
  and not to the shared library's; `bsd.dep.mk` makes their
  dependency files as for `SRCS`.  libc++'s generated Makefile lists
  libc++abi's sources here.
- **`SHLIB_LDSCRIPT_INPUTS`**: if set, `lib${LIB}.so` is written as
  `INPUT(lib${LIB}.so.${SHLIB_MAJOR} ${SHLIB_LDSCRIPT_INPUTS})`
  instead of a symbolic link, in the object directory (so libraries of
  the same build link through it) and installed as a file.  It is for
  libraries installed in `LIBDIR` only; `bsd.lib.mk` stops with an
  error otherwise, since the script names the real file by its bare
  name.  libc++'s Makefile sets `SHLIB_LDSCRIPT_INPUTS= -lc++abi`.

Both are written by the import machinery's BSD make emitter from what
the CMake build did ([Importing upstream projects](Importing-upstream-projects#bsdmk-library-and-program-makefiles)).

## NetBSD's library build is not CMake's

Comparing objects built by `bsd.lib.mk` with upstream's build of the
same sources (as an import's proof does) has to allow for three
differences that are NetBSD's by design:

- **Static libraries are position-independent.**  With `MKPIE`
  (on by default), `bsd.lib.mk` compiles the objects of static
  libraries with `PIE_CFLAGS` (`-fPIE`), because the programs that
  link them are PIE.  CMake compiles a static library's objects
  without it.  The code differs (and some read-only data becomes
  writable, being relocated); compare against upstream's compile with
  `-fPIE` added, or build with `MKPIE=no`.
- **Local symbols are stripped.**  Each library object is run through
  `objcopy ${OBJCOPYLIBFLAGS}` after compiling: `-x` (all local
  symbols) when `MKSTRIPSYM` is on, the default, else `-X` (only the
  compiler's temporary labels).  Compare global symbols and code,
  not symbol tables.
- **C objects carry CTF.**  When the CTF tools are built, each C
  object is converted (`CTFCONVERT_RUN` in `share/mk/sys.mk`), adding
  a `.SUNW_ctf` section; C++ objects are not.  Compare sections, not
  whole files.

## Source pointers

`share/mk/bsd.lib.mk` (`STOBJS`, `STATICSRCS`, the `${_LIB.so}`
rule and its install), `share/mk/bsd.dep.mk`, `share/mk/bsd.README`
(`SHLIB_LDSCRIPT_INPUTS`, `STATICSRCS`), `share/mk/bsd.sys.mk`
(`OBJCOPYLIBFLAGS`, `PIE_CFLAGS`), `share/mk/sys.mk`
(`CTFCONVERT_RUN`); `external/apache2/llvm/import.conf`
(`[cmake.runtimes]`), `external/apache2/llvm/runtimes/`
(`libc++/Makefile`, `libc++abi/Makefile`, `Makefile.inc`);
upstream's `libcxx/CMakeLists.txt` (`LIBCXX_ENABLE_ABI_LINKER_SCRIPT`,
`LIBCXX_STATICALLY_LINK_ABI_IN_STATIC_LIBRARY`); clang's
`ToolChain::AddCXXStdlibLibArgs` and `ToolChains/NetBSD.cpp`.
