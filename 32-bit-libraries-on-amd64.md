*Part C, chapter 5 (Userland foundations) · previous: [C++ runtime libraries](Cxx-runtime-libraries) · [contents](Home) · next: [The Linux compatibility layer](Linux-compatibility-layer)*

# 32-bit libraries on amd64

An amd64 kernel runs i386 NetBSD programs through `COMPAT_NETBSD32`.
For them to find their libraries, the system carries a second, 32-bit
copy of the libraries next to the native ones: the **compat
libraries** (`MKCOMPAT`; the X11, Mesa and LLVM ones with
`MKCOMPATX11`, which stays opt-in as in NetBSD).  This chapter explains
how the build makes them, where they go, how a 32-bit program finds
them, and two rules about the processor they assume: which
instructions they may use, and which stack alignment they may not
assume.

What they are for: 32-bit NetBSD programs, including those that use
GL, and a 32-bit Wine built for NetBSD.  Linux programs, Steam and its
games among them, never load them: under `compat_linux` a 32-bit Linux
program loads Linux's own libraries from `/emul/linux`
([Linux binary emulation](Linux-binary-emulation#the-emulation-root-emullinux);
the path to them is [Roadmap X2](Roadmap#phase-3--developer-platform-and-buses)).

## How the build makes them

**A second pass over the same directories.**  The compat build is the
ordinary build run again with one variable set: `MLIBDIR`, the
compat subdirectory's name (`i386` on amd64).  `compat/archdirs.mk`
lists, per port, which compat ABIs exist (`amd64/i386`; on mips64 two
of them), and `compat/<port>/<abi>/bsd.<abi>.mk`, read through
`BSD_MK_COMPAT_FILE`, sets the ABI: `MLIBDIR=i386`, `-m32` (from
`compat/m32.mk`), `LD -m elf_i386`, and one `*_MACHINE_ARCH` per
component whose sources are chosen by port (`LIBC_MACHINE_ARCH`,
`LDELFSO_MACHINE_CPU`, `XORG_MACHINE_ARCH`, `LLVM_MACHINE_ARCH`, ...),
each set to `i386`.  So libc builds its i386 assembly, the X libraries
i386's generated Mesa Makefiles (`mesa-which.mk` picks
`mesa/${XORG_MACHINE_ARCH}`), LLVM its i386 branches, while
`MACHINE_ARCH` stays `x86_64`.  The rule for a component whose
sources differ per port: select them by its own `*_MACHINE_ARCH`,
defaulting to `MACHINE_ARCH`, never by `MACHINE_ARCH` directly.

`compat/compatsubdir.mk` drives the pass: for each listed directory
it runs make with `MAKEOBJDIR` moved under the compat object tree,
`MKSHARE=no`, and the ABI file.  By default it takes `lib` and
`libexec/ld.elf_so` (and the tests with `MKCOMPATTESTS`); the top
`Makefile` calls it again with `BOOTSTRAP_SUBDIRS` for the parts that
need the native ones first.  `do-x11` builds the native X tree, then,
with `MKCOMPATX11`, the compat `external/apache2/llvm` (only
`libLLVM.so` and what it links: Mesa's llvmpipe needs a 32-bit
`libLLVM.so`) and then the compat `external/mit/xorg/lib`.  Order
matters: a compat library links only compat libraries already in
`DESTDIR`.

**Only libraries.**  Headers, `pkg-config` files, programs and
manual pages come from the native build alone; the compat pass
installs libraries (and `ld.elf_so-i386`).  A header that differs by
port must therefore be correct for both, which NetBSD's headers are by
testing the compiler's macros, not the build's.  The exception is
configuration generated per port: Mesa's compat build compiles against
the i386 `llvm-config.h` from LLVM's `target/kept-i386/`, since the
installed one is amd64's.

## Where they go

Each library directory gets its own compat subdirectory, named
`MLIBDIR`:

| Native | Compat |
|---|---|
| `/usr/lib` | `/usr/lib/i386` |
| `/usr/X11R7/lib` | `/usr/X11R7/lib/i386` |
| `/usr/X11R7/lib/modules/dri` (DRI drivers) | `/usr/X11R7/lib/i386/modules/dri` |
| `/usr/X11R7/lib/gbm` (GBM backend) | `/usr/X11R7/lib/i386/gbm` |
| `/usr/lib/llvm-23/lib` | `/usr/lib/llvm-23/lib/i386` |

The subdirectory sits right below the library directory, the rest of
the path follows it: `X11R7/lib/i386/modules/dri`, not
`X11R7/lib/modules/dri/i386`.  Paths compiled into a library follow
the same rule: Mesa's DRI driver directory and libgbm's backend
directory point into the compat tree in the compat build.

## How a 32-bit program finds them

The kernel starts a 32-bit dynamic program with `ld.elf_so-i386`
(the compat build's ld.elf_so, `PROG=ld.elf_so-${MLIBDIR}`), which
is built with `RTLD_ARCH_SUBDIR` set.  Its **default** search
directories put the `/i386` subdirectory of each default directory
first (`rtld.c`): `/usr/lib/i386`, `/usr/lib`, `/usr/X11R7/lib/i386`,
`/usr/X11R7/lib`.  A 64-bit library found in a native directory fails
ld.elf_so's ELF class check, and the search goes on.  Nothing else gets the suffix: `LD_LIBRARY_PATH` and
**run paths** are searched exactly as written
([The dynamic linker](The-dynamic-linker#finding-the-libraries)).
So a compat library or program whose run path names
`/usr/X11R7/lib` or `/usr/lib/llvm-23/lib` would find only the 64-bit
files there: compat links must name the `/i386` directories
themselves, which the generated Makefiles do through the compat
suffix (below).

## Set lists and mtree

A compat library is not listed twice.  Its native entry carries the
keyword `compatx11file` (or `compatfile` outside X), and the
directory it lives in carries `compatx11dir` (`compatdir`).
`distrib/sets/sets.subr` derives the compat entry when the compat
ABI is built: it takes the **longest** compat directory that prefixes
the file's path, and inserts `/<compat>` after it.  So
`./usr/X11R7/lib/modules/dri/radeonsi_dri.so` under the compat
directory `./usr/X11R7/lib` becomes
`./usr/X11R7/lib/i386/modules/dri/radeonsi_dri.so`, and
`./usr/lib/llvm-23/lib/libLLVM.so.23` under `./usr/lib/llvm-23/lib`
becomes `./usr/lib/llvm-23/lib/i386/libLLVM.so.23`.  A new library
directory that gets compat files therefore needs a `compatx11dir`
entry of its own, or its files land under the wrong prefix.  Entries
with `takecompat=<abi>` exist only in the compat ABI.

The prefix must also be in the **same set**.  When the tarballs are
made, `distrib/sets/maketars` runs `makeflist` for each set on its
own, and the expansion sees only that set's compat directories.  So
every set that holds compat files names the directory they hang
under as `compatx11dir` (`compatdir`), even when another set already
lists it: `xdebug/mi` and `xserver/mi` each list `./usr/X11R7/lib`,
and `debug/shl.mi` lists `./usr/libdata/debug/usr/lib/llvm-23/lib`.
A set without it gets no prefix match, and its entries come out as
`i386/./usr/...`.  `checkflist` does not catch this, because it
expands all lists together; `makeflist` run for the one set does.

The compat directories themselves are in
`etc/mtree/NetBSD.dist.xcompat.in` (`@ARCH_SUBDIR@` is replaced by
the ABI), including the debug-file tree under `/usr/libdata/debug`.

## What the compat libraries may assume of the processor

**The instruction set: x86-64's baseline.**  The compat libraries run
only on amd64 processors, so `compat/amd64/i386/bsd.i386.mk` compiles
them with `-march=x86-64`: `cmpxchg8b`, `cmov` and SSE2 are there (GCC's
`-m32` assumed this already; clang's `-m32` would target
NetBSD/i386's 486 and call libc for 8-byte atomics,
[Atomic operations in userland](Atomic-operations-in-userland)).
Floating point is `-mfpmath=sse`, as in the 64-bit libraries: each
operation is rounded to its type instead of kept in the x87's 80 bits
until a spill, so results agree between the 32- and 64-bit builds.
The ABI does not change: `float` and `double` results still return in
`%st(0)`.  What is built with `-mno-sse` (ld.elf_so, which does no
floating point) empties `COMPAT_FPMATH`, or GCC refuses SSE
arithmetic without SSE.

NetBSD/i386 itself keeps the 486 as its baseline, so the i386 port's
own libraries use none of this.  Mesa's i386 configuration is
therefore built with `-Dsse2=false`; the compat build gets SSE2 from
`bsd.i386.mk` instead.  Mesa's Intel drivers (crocus, iris) are
compiled with `-msse2 -mfpmath=sse -mstackrealign` regardless, which
is safe because every processor those GPUs come with has SSE2.

**The stack: 4-byte alignment only.**  NetBSD's i386 ABI guarantees
a stack aligned to 4 bytes, not 16, and the kernel and loader keep
exactly that: signal frames are aligned to `STACK_ALIGNBYTES32`
(`sys/arch/amd64/amd64/netbsd32_machdep.c`, `STACK_ALIGNBYTES` on
i386 itself), and ld.elf_so's `.rtld_start` passes the stack on as
the kernel gave it.  Aligning these entry points to 16 would not
help: 16 holds only if every function between the entry and the SSE
code keeps it, and clang-built code (clang assumes 4 on
NetBSD/i386), objects built for the 486, new threads and
`makecontext` do not.  So code built with SSE realigns its own
frame.  SSE spills use `movaps`, which faults on an address not
aligned to 16, and the compilers differ in whether they realign
unasked:

- **clang** knows that NetBSD/i386's stack is aligned to 4, and a
  function that keeps SSE values on the stack realigns its own frame.
- **GCC** assumes 16 (the Linux i386 ABI's later rule) and does not.

So with GCC the compat build adds `-mstackrealign`, which makes GCC
realign the frame of every function that needs it.  It is given only
when GCC compiles: clang accepts the option too, and in clang++ it
realigns *every* function (the option may reach C++ through `COPTS`).
Without it, every 32-bit program faults very early, on a `movaps` in
libc's initialisation, before `main`.

The lesson generalises: a **baseline** (which instructions exist) and
an **ABI assumption** (what the caller guarantees) are separate
things.  Raising the baseline to SSE2 did not raise the stack
alignment the system provides, and the compiler that assumed the
larger alignment produced code that is valid for the instruction set
and wrong for the ABI.

## Source pointers

`compat/archdirs.mk`, `compat/compatsubdir.mk`, `compat/Makefile.compat`
(`LIBDIR=/usr/lib/${MLIBDIR}`), `compat/m32.mk`,
`compat/amd64/i386/bsd.i386.mk` (`MLIBDIR`, the `*_MACHINE_ARCH`,
`-march=x86-64`, `COMPAT_FPMATH`, `-mstackrealign` for GCC); the top
`Makefile` (`do-x11`); `external/mit/xorg/lib/mesa-which.mk`
(`XORG_MACHINE_ARCH`), `external/mit/xorg/lib/mesa/i386/Makefile.inc`;
`external/apache2/llvm/target/Makefile.inc` (`IMPORT_ARCH` from
`LLVM_MACHINE_ARCH`, the `MLIBDIR` branch);
`libexec/ld.elf_so/Makefile` (`ld.elf_so-${MLIBDIR}`,
`RTLD_ARCH_SUBDIR`, `COMPAT_FPMATH=`), `libexec/ld.elf_so/rtld.c`
(the default paths); `distrib/sets/sets.subr` (compat keywords and
paths), `etc/mtree/NetBSD.dist.xcompat.in`.
