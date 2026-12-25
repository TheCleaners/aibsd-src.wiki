*Part E, chapter 2 (Building and testing) · previous: [Building](Building) · [contents](Home) · next: [Importing upstream projects](Importing-upstream-projects)*

# The GNU toolchain

GCC, binutils and gdb are the system's GNU toolchain: GCC 16.2,
binutils 2.47 and gdb 18.1, one version each for every port.  GCC is
the default compiler of base and kernels; clang 23 builds the same tree
([Building](Building), [Plan LLVM 23](Plan-LLVM-23)), and the two are kept interchangeable
([Mixing toolchains](System-tests#mixing-toolchains)).  This chapter
explains how the GNU trees are laid out and built, how each port gets
its configuration, what the compiler's defaults mean for the code, and
how its warnings are answered.

## Two builds from one source

Each project has the same shape under `external/gpl3/`:

- `dist/` holds the upstream source, with NetBSD's local changes made
  in place (target headers such as `gcc/config/*/netbsd*.h`, entries in
  `config.gcc`, fixes not yet upstream).  A new release is merged over
  those changes, and changes that upstream has meanwhile made its own
  are dropped in the merge.  [todo: sort the local changes into
  upstream, glue and offers, so that `dist/` can become pristine as the
  [import machinery](Importing-upstream-projects) requires of other
  imports ([plan](Plan-Toolchain-and-C-library#versions-and-import)).]
- the other directories (`lib/` and `usr.bin/` for GCC and binutils,
  `lib/` and `bin/` for gdb) hold BSD make glue: one directory per
  library or program, whose `Makefile` names sources and flags through variables
  that start with `G_` (`G_OBJS`, `G_ALL_CFLAGS`, `G_INCLUDES`, ...).
- `arch/<MACHINE_ARCH>/` below each glue directory holds what differs
  per port: `defs.mk`, which sets the `G_` variables, and the
  configuration headers that GNU configure would have written
  (`auto-host.h`, `auto-target.h`, `config.h`, `bconfig.h`, ...).

The source is built twice, in two different ways:

- **The cross toolchain** (`build.sh tools`, `tools/gcc`,
  `tools/binutils`, `tools/gdb`) runs upstream's own configure and GNU
  make on the build host, as any GNU build does, with the target's
  `DESTDIR` as sysroot.  It is the compiler the build uses.
- **The native toolchain** (what goes into the `comp` set) is built by
  bmake from the glue, cross-compiled like every other part of base.
  It runs no configure: the `arch/` files are its configuration.  That
  is what lets base build without a configure step on the build host,
  and what makes the configuration of every port reviewable in the
  tree.

### Generating a port's configuration: mknative

The `arch/` files are generated, never written by hand, by
`tools/gcc/mknative-gcc`, `tools/binutils/mknative-binutils` and
`tools/gdb/mknative-gdb` (common code in `tools/gcc/mknative.common`).
The makefiles in `tools/*` run upstream's configure for a "Canadian"
build -- host and target both the port, build the build host -- in
`.native` below the object directory, and the script then reads the
results back:

- `getvars` asks make for the value of each variable in upstream's
  generated makefiles and writes it to `defs.mk` as `G_<name>`, with
  paths into the source rewritten to `${GNUHOSTDIST}`;
- the configuration headers are copied, and the links that configure
  makes (`config_links`) are recorded;
- the script stops, and leaves the files in the tree untouched, when
  any of its steps fails; a pipeline that ended only its own part would
  otherwise write an empty list and report success.

Configure probes the target's libraries and headers, so the native
configuration is only as good as the `DESTDIR` it probes.  The steps
in `tools/gcc/README.mknative` build exactly what the probes need --
the C++ headers, `<unwind.h>` from libgcc, libc, libm and libpthread,
gmp, mpfr, mpc and isl -- and run GCC's configuration twice for a port
new to the compiler, because GCC links its probes with libstdc++ and,
without it, concludes that the system has no `fork` and no `acosf`.
The probes are made with `--sysroot` for the preprocessor and the
compiler, so no header of the build host can answer for the target.
The rule for reading the result: compare it with the previous
version's, and treat a `HAVE_` macro that disappeared, or an object
missing from a list, as a failed probe until the probe's output in
`config.log` shows otherwise.  A port's configuration is generated
again whenever libc gains what a probe looks for
([what the toolchains detect](Plan-Toolchain-detected-functions)).

### What a new port needs

1. GCC, binutils and gdb support for the target as a NetBSD system:
   upstream's, or local changes in `dist/`.
2. The port's GNU name (`MACHINE_GNU_PLATFORM`) and, where the default
   is wrong, `GCC_CONFIG_ARCH.<arch>` and `GCC_CONFIG_TUNE.<arch>` for
   `--with-arch` and `--with-tune` (`tools/gcc/Makefile`).
3. A cross toolchain (`build.sh -m <machine> tools`), then the steps of
   `tools/gcc/README.mknative` and `tools/gdb/README.mknative`, which
   write the `arch/` directories of all three projects; they are
   committed once a full build from fresh object directories produces
   a native compiler.
4. Set lists for what the port installs differently (libraries with
   or without a port's runtime, headers of its intrinsics).

Some configuration is a choice rather than a probe result, and lives in
the glue or in `tools/gcc/Makefile`:

- aarch64 uses ifunc by default, which `ld.elf_so` and `crt0` resolve,
  and gives every function's exception table a section of its own, so
  that `--gc-sections` can drop it.  Its probe for that stored addresses
  in 32 bits, which fails where programs are linked above 4 GB.
- amd64 tunes for generic processors.
- The target tools link libzstd, for compressed debug sections and LTO
  streams.
- `gcc -v` shows no directories of the build machine: the configure
  arguments that name them are not recorded.

## The defaults of GCC 16

GCC 16 compiles C as `gnu23` and C++ as `gnu++20` unless told
otherwise.  Which code gets which:

- **Base's own C**, kernel and userland, is compiled to `CSTD`
  (`bsd.own.mk`, `gnu11` until base moves to C23), passed as
  `-std=${CSTD}` by `bsd.sys.mk` and `sys/conf/Makefile.kern.inc`
  ([Building](Building#the-c-standard-and-one-abi-for-both-compilers)).
- **GCC's runtime libraries** (libgcc, libstdc++, libgomp, libgfortran,
  ...) set `CSTD=gnu23` in their glue, the dialect upstream builds them
  in; the sanitizers are C++17 as upstream has them.  Imported code in
  general keeps the standard its upstream asks for.
- **C++** gets the compiler's default, C++20.  One consequence for
  tests: C++20 defines a left shift into the sign bit (signed integers
  are two's complement), so UBSan has nothing to report for it in C++;
  `tests/lib/libc/misc/t_ubsan.c` checks that it stays silent there,
  while the same shift in C is still reported.  C++17 removed
  `register`, so C++ sources that still declare register variables are
  fixed rather than compiled with an older standard.

Two changes in GCC's code generation are answered in the makefiles:

- **A union initialiser zeroes the whole union.**  Since GCC 15,
  `= { 0 }` sets only the first member of a union and leaves the bytes
  beyond it undefined.  Code in the tree and the kernel relies on the
  older rule, so `bsd.sys.mk` and `sys/conf/Makefile.kern.inc` pass
  `-fzero-init-padding-bits=unions`.
- **x86 intrinsic headers** keep `const` and drop `volatile` explicitly
  in their casts: base is compiled with `-Wcast-qual -Wsystem-headers`,
  and the headers as released warn under them.

On amd64 the userland can be built for a higher x86-64 level
(`X86_64_LEVEL`); what x86-64-v3 changes in the generated code, and
where it pays, is in
[Building](Building#x86-64-v3-what-it-is-and-when-it-pays).

The C++ library follows the standard's newer parts as upstream ships
them: the `std` and `std.compat` modules are installed with
`libstdc++.modules.json`, by which build tools find them;
`<stdbit.h>` and `<stdckdint.h>` have libstdc++'s C++26 versions, with
overloaded functions, next to libc's C interface;
and the parts whose ABI may still change (`std::stacktrace`, contracts,
`std::breakpoint`, `text_encoding`) come from a static library,
`-lstdc++exp`.  A symbol keeps the version programs were linked
against when a probe result moves it in upstream's map
(`std::from_chars` stays in `GLIBCXX_3.4.30`), and libgcc_s keeps the
`_BitInt` helpers that programs built by older compilers import
(`bitint.ver`).

libgcc must hold every helper the compiler may call, or a program
that uses a type fails to link rather than to compile.  A hand-written
list per port has to follow every type the compiler learns
(`_Float16`, `__bf16`, conversions between `_BitInt` and floating
point).  riscv therefore takes GCC's own soft-fp rules
(`riscv/t-softfp` in `libgcc/config.host`), as its Linux builds do,
and the binary128 conversions come from soft-fp there; 32-bit Arm adds
the `__fp16` conversions and the `_BitInt` ones that its version
script already names (`config/arm/t-netbsd-eabi`).

## Warnings and how they are answered

Base and kernels build with `-Werror`, so every new warning of a new
compiler stops the build until it is answered.  There are three
answers, in order of preference:

1. **Fix the code.**  This is the default, and the right answer for
   any warning that points at something the code does not mean.
2. **Say what the code means**, when it is right and the compiler
   cannot know: an attribute on the declaration, never a flag.
   - `__nonstring` (`<sys/cdefs.h>`) on a character array that holds
     bytes, not a string: GCC 15 and later warn
     (`-Wunterminated-string-initialization`) when a string constant
     fills an array to the last byte, which is right for a SCSI
     vendor field or a cipher constant and wrong for a name printed
     with `%s`.  Tables of digits take their size from the string
     instead.
   - `__unused` or `__diagused` on a value that only debugging or
     diagnostic code reads.
   - `__noinline` where inlining makes a stack frame too large: the
     kernel is compiled with `-Wstack-usage=3584`, and a helper with a
     buffer inlined two dozen times exceeds it.
3. **A flag for one file**, when the code is third-party and right, or
   the warning is known to be wrong for it: `COPTS.<file>` with one of
   the `CC_WNO_*` variables of `bsd.own.mk` (the list and what each
   warning does are in `external/gpl3/gcc/README.warnings`), and for
   kernels in `sys/conf/copts.mk`, conditioned on the compiler and its
   version.  A warning that upstream code gets right stays a warning
   (`-Wno-error=...`) rather than being switched off, so it is still
   seen.  A flag is never the answer for base's own code that could be
   fixed, and a flag that hid a real bug is removed with the fix.

The warnings that found real bugs, and what each looks for:

| Warning | Finds | Found |
|---|---|---|
| `-Wunused-but-set-variable` | GCC 16 no longer counts `x++` as a use, so a counter that is only incremented is reported | a time-out loop that counted but never ended the wait (radeonfb); a short read whose rest was read over its beginning, with the length check never consulted (ipftest) |
| `-Wunterminated-string-initialization` | a string constant without room for its NUL | an operator name printed with `%s` that ran into the next table entry (lint1); audio device names filling their 16-byte field (eap, gcscaudio) |
| `-Wmaybe-uninitialized` | a path on which a variable is read before it is set | a PHY ID that was stack garbage where a null register read succeeds without a value (igc); a length used as an index without being set (libzfs) |
| `-Wstringop-overflow` | a write past the end of a buffer | a terminating NUL one byte past a 256-byte buffer (tip) |
| `-Wformat-truncation` | an `snprintf` whose output may be cut, and the arguments it is given (a NULL for `%s`) | a certificate's name printed before it was known (syslogd); four characters of `ut_id` given `"vpn%d"`, so every session had the same utmpx entry (racoon, where the warning had been switched off for the file) |
| `-Warray-compare` | comparing two arrays, which compares their addresses | two references compared by their field tables' addresses, which always differ (refer) |

Reading the warnings also finds bugs that no warning names: a flag set
by the first resource of one layout and never cleared, so that every
later resource of the other layout was misread (`acpi_pci_link`).

### Every configuration of a port is built

Whether a variable is used depends on the options and devices a kernel
configuration selects: a counter read only by one bus's code, or by
code under `#ifdef` of an option, is "set but not used" in a
configuration without them.  A kernel configuration with fewer drivers
than `ALL` therefore fails with warnings that `ALL` never shows: the
Xen kernels have counters for the ISA bus and for vcons's drawing from
interrupts that only code configured elsewhere reads.  A compiler change is
done for a port when every kernel configuration that its release
builds compiles, not when `ALL` or `GENERIC` does.  The same holds for
userland switches: a program built only with an `MK*` option on is
checked with it on.

## Profiling with -p and -pg

`-pg` (and `-p`) compiles a call to `__mcount` into the prologue of
every function and links the profiled libraries (`libc_p.a` and the
other `_p` archives) and `gcrt0.o`, which writes `gmon.out` at exit for
gprof(1).  Three rules keep that working:

- **Static libgcc.**  The profiled libraries exist only as archives.
  The shared libgcc, which the driver lists ahead of them, depends on
  the shared libc and would bring it and `ld.elf_so` into the program
  beside the profiled libc: two C runtimes, which disagree, among other
  things, about a new thread's thread-local storage.  32-bit programs
  are the usual victims, since they need libgcc's 64-bit division.
  So `-p` and `-pg` imply `-static-libgcc` (`NETBSD_DRIVER_SELF_SPECS`,
  `gcc/config/netbsd.h`).
- **Nothing ahead of `__mcount`.**  `__mcount` keeps the argument
  registers but not every register, so no code of the function may
  move ahead of the call.  GCC's shrink-wrapping, which moves the saves
  of single registers out of the prologue, gives up when the function
  is profiled (`try_shrink_wrapping_separate()`, as
  `try_shrink_wrapping()` already did).  On i386, `__mcount` itself is
  assembly that saves `%eax`, `%ecx` and `%edx`, where arguments may be,
  before it uses any register (`sys/arch/i386/include/profile.h`).
- **Per-thread counts without locks.**  In a program with threads, each
  thread counts into a buffer of its own, found through an
  initial-exec thread-local pointer (`_gmonself`,
  `common/lib/libc/gmon/mcount.c`), and the buffers are merged at exit.
  A pthread key would not do: setting one takes a lock that profiled
  functions may hold.  The key is kept for its destructor, which hands
  an exiting thread's buffer back; calls the thread makes after that,
  and calls made when no buffer could be had, are not counted.

`tests/usr.bin/cc/t_profile_threads.sh` compares the call counts gprof
reports with the calls a threaded program made; the profile cases in
`tests/usr.bin/c++` and `tests/usr.bin/cc` cover 32-bit and PIC
programs.

## The state of the ports

| Port | State |
|---|---|
| amd64, i386, aarch64, earmv7hf | complete: full build, the release kernels (on amd64 Xen's included), modules, and the test suite passes |
| riscv64 | kernels run and the system boots with a userland built by GCC 16; the comparison of the test suite is still to do.  Its 32-bit compatibility libraries are built with the riscv32 configuration of the same tools |
| the other ports | after these |

`external/gpl3/gcc/README.gcc16` keeps the same state per port and
step (tools, libgcc, native configuration, kernels, release, boot,
tests).  [todo: the test comparison for riscv64; then the minor
ports.]  [todo: GCC under
`/usr/lib/gcc-16` with alternatives(8), next to LLVM under
`/usr/lib/llvm-23`; today it installs as `/usr/bin/gcc` with its headers
in `/usr/include/gcc-16`.]

## Source pointers

- `external/gpl3/gcc/` (`README.gcc16`, `README.warnings`,
  `Makefile.gcc_path`, `lib/`, `usr.bin/`),
  `external/gpl3/binutils/`, `external/gpl3/gdb/`
- `tools/gcc/` (`Makefile`, `mknative-gcc`, `mknative.common`,
  `README.mknative`), `tools/binutils/mknative-binutils`,
  `tools/gdb/` (`mknative-gdb`, `README.mknative`)
- `share/mk/bsd.own.mk` (`HAVE_GCC`, `CSTD`, `CC_WNO_*`),
  `share/mk/bsd.sys.mk`, `sys/conf/Makefile.kern.inc`,
  `sys/conf/copts.mk`
