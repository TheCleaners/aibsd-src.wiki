*Part A, chapter 1 (Orientation) · [contents](Home) · next: [Kernel programming basics](Kernel-programming-basics)*

# Orientation

What aiBSD is, how its source tree is laid out, and how this book is
written.

## aiBSD and NetBSD

aiBSD is derived from NetBSD.  The kernel's architecture, the
userland, the build (`build.sh`) and the binary interfaces are
NetBSD's, and most of this book explains NetBSD as it is.  Where aiBSD
differs, the text marks it **(aiBSD)**.  The differences follow a few
rules, set out in the [Roadmap](Roadmap#principles):

- **Large upstreams are imported pristine**, with their build files
  generated from the upstream's own build system: Linux's DRM, LLVM,
  GCC, Mesa, linux-firmware
  ([Importing upstream projects](Importing-upstream-projects)).
- **Linux drivers run underneath, NetBSD interfaces on top**: ported
  Linux code serves wscons, drvctl and devpubd, envsys and kqueue
  ([Linux drivers on aiBSD](Linux-compatibility-layer)).
- **The core is changed where its gaps cripple a feature**, rather
  than worked around, even where that departs from NetBSD; such
  changes are listed in the
  [Backlog](Backlog#netbsd-core-changes) until done.
- **Local changes are unconditional and unlabelled**: no `__aiBSD__`
  macro, no "aiBSD:" comments; `git log` and each import's
  `README.aibsd` record them
  ([Working with upstreams](Working-with-upstreams#local-changes-to-imported-code)).

Changes a program or script can notice when it moves from NetBSD are
listed in [Differences from NetBSD](Differences-from-NetBSD).  What
aiBSD aims at, and in which order, is the [Roadmap](Roadmap#targets).

## The source tree

| Directory | What it holds |
|---|---|
| `sys/` | the kernel: `kern` (machine-independent core), `uvm` (virtual memory), `arch/<port>` (machine-dependent code), `dev` (drivers), `net`, `netinet`, `netinet6`, `net80211`, `netbt` (networking), `fs`, `miscfs`, `ufs`, `nfs` (file systems), `secmodel` (security models), `compat` (other ABIs), `modules` (loadable-module build), `rump` (rump kernels), `stand` (boot loaders), `external` (imported kernel code) |
| `lib/`, `libexec/`, `include/` | system libraries (libc, libpthread, libm, ...), helpers run by other programs (the dynamic linker `ld.elf_so`), installed headers |
| `bin/`, `sbin/`, `usr.bin/`, `usr.sbin/`, `rescue/`, `games/` | programs |
| `external/` | third-party code, grouped by licence (`bsd`, `mit`, `apache2`, `gpl2`, `gpl3`, `lgpl3`, `cddl`, `public-domain`, firmware licences, ...), then by package, each with a pristine `dist/` and NetBSD build files beside it (`external/README`) |
| `crypto/`, `common/`, `compat/` | cryptographic code, sources shared by kernel and userland, the build of compatibility libraries (such as 32-bit libraries on amd64) |
| `distrib/` | set lists and release media |
| `etc/`, `share/` | configuration files, `rc.d` scripts and mtree specifications; manual pages (`share/man/man9` is the kernel API reference), `share/mk` (the BSD make rules) |
| `tests/` | ATF tests and the formal models (`tests/models`) |
| `tools/` | the host tools `build.sh` builds first, and aiBSD's import machinery (`tools/import`) |

The X window system's sources live in a separate tree (xsrc).

## Ports

NetBSD runs on many machines, one `sys/arch/<port>` directory each,
sharing the machine-independent kernel.  Development and testing
happen on the ports in this table:

| Port | Machines | Status in aiBSD |
|---|---|---|
| amd64 | PCs and servers with x86-64 CPUs | the main target: desktop, GPU drivers, every test run |
| evbarm, aarch64 | 64-bit Arm boards, the Raspberry Pi 4 and 5 among them | the second target, built with both toolchains; the Raspberry Pi has its own track ([Roadmap](Roadmap#raspberry-pi-track-evbarm)) |
| i386 | 32-bit x86 | built with both toolchains; its libraries also run on amd64 ([32-bit libraries on amd64](32-bit-libraries-on-amd64)) |
| evbarm, earmv7hf | 32-bit Arm boards | built with both toolchains |
| riscv | 64-bit RISC-V | the GNU toolchain in progress; fast soft interrupts ([Interrupts](Interrupts-traps-and-soft-interrupts#riscv)) and one TLB flush for a range of kernel mappings ([Page tables](Page-tables-TLBs-and-memory-types#the-tlb-and-why-it-makes-everything-harder)) |

The others are kept in the tree and are brought up to the current
toolchain after these.  A
change in machine-independent code is checked on another port by
compiling just the touched objects
([Testing](Testing#cross-port-kernel-builds)).

## From source to a running system

1. [Building](Building): `build.sh` builds host tools, then the
   toolchain, then the kernel and userland into a destination
   directory, and packs them into **sets** (base, comp, etc, ...) with
   their manifests ([set lists](Building#set-lists-and-mtree)).
2. The sets are installed onto a disk image, a real disk, or a
   directory served over the network; [The boot loader](The-boot-loader)
   loads the kernel and modules from there, and
   [Booting and kernel modules](Booting-and-kernel-modules) follows the
   kernel up to `init`.
3. [Testing](Testing) runs the ATF suites under `/usr/tests` with
   kyua, unit tests in rump kernels, and
   [System tests](System-tests) on booted machines.  How much of this
   runs before a push depends on the change: kernel, library and
   toolchain changes get the automated run, while changes to tests or
   documentation get a narrower check of what they touch.

## Where to start

- **New to kernels in general**: this chapter, then
  [Kernel programming basics](Kernel-programming-basics), then Part B
  in order.
- **Writing a driver**: [Devices and drivers](Devices-and-drivers),
  [Memory and DMA](Memory-and-DMA), [Interrupts, traps and soft
  interrupts](Interrupts-traps-and-soft-interrupts), then the bus
  chapter ([PCI](PCI), [USB](USB), [Device tree and ACPI](Device-tree-and-ACPI)).
- **Porting Linux code**: Part D, starting with
  [The Linux compatibility layer](Linux-compatibility-layer).
- **Fixing a crash**: [Debugging the kernel](Debugging-the-kernel).
- **Changing libc or the toolchain**: Part C and
  [The GNU toolchain](GNU-toolchain).
- Unknown words are in the [Glossary](Glossary).

## Source control

The tree is a git repository.  `trunk` carries aiBSD; NetBSD's own
development arrives as merges into it.  Imports arrive on vendor
branches (`vendor/linux-drm`, `vendor/llvm`, `vendor/compiler-rt`)
holding upstream's code unchanged, tagged per release
(`linux-drm-v7.3.7`), and are merged from there
([Importing upstream projects](Importing-upstream-projects)).  Files
keep NetBSD's `$NetBSD$` RCS identifiers; new files carry the empty
form.

## Licensing

NetBSD keeps GPL code out of the kernel.  aiBSD builds Linux's DRM,
whose files are mostly MIT or dual-licensed but partly GPL-only; those
files are built only behind a switch (`MKDRM_GPL`, `options
DRM_NO_GPL` for GPL-free kernels), and BSD replacements written from
documented behaviour are preferred over time
([The DRM integration](DRM-integration#licensing)).  A file's licence
is the first SPDX identifier in it, and `GPL-2.0 OR MIT` is usable as
MIT while `GPL-2.0 AND MIT` is not
([Importing upstream projects](Importing-upstream-projects#licenses)).
GPL sources are not translated into compat code: compat code is
written from documented behaviour
([The compatibility layer](Linux-compatibility-layer#reading-gpl-sources)).

## How to read this book

The book follows the kernel's structure, not the order in which work
was done.  Part A is this orientation and a first-day primer; Part B
explains the kernel subsystem by subsystem; Part C the userland
foundations; Part D how Linux drivers run on aiBSD; Part E building
and testing; Part F working with the projects aiBSD draws from.  The
[Roadmap](Roadmap), the [Backlog](Backlog) and the [Plans](Plans) are
kept apart from the explanation: they say what is to change, and each
chapter ends with the plans that will change it.

A chapter goes, as far as its subject allows:

1. **concept**: the problem and the general theory, independent of
   any kernel;
2. **mechanism**: how NetBSD solves it, data structures and rules;
3. **code tour**: the functions and files, with what to look for;
4. **connections**: what it depends on and what depends on it;
5. **other kernels**: how FreeBSD, OpenBSD, Linux and others do the
   same, where that teaches something;
6. **aiBSD changes**: what differs from NetBSD and why.

## Conventions

- **Status markers** on the [contents](Home): **[written]** a full
  chapter; **[partial]** written, with parts of its subject still
  missing; **[stub]** verified facts and source pointers, to be
  written out; **[todo]** scope and pointers only.
- **(aiBSD)** marks what differs from NetBSD; in the
  [Glossary](Glossary), (N), (L) and (a) mark NetBSD, Linux and aiBSD
  terms.
- **Paths** are relative to the source tree's root (`sys/kern/...`);
  inside a kernel chapter, `kern/...` means `sys/kern/...`.
- **Manual pages** are cited as name(section); the section 9 pages
  are the API reference, and the book explains and links to them
  rather than repeating them.
- **Papers and books** are cited where a design rests on them, and
  collected in [Further reading](Further-reading).
