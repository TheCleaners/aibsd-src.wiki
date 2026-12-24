*Part B8, chapter 3 (The kernel: the user boundary) · previous: [System calls and other numbered ABIs](Numbered-ABI-spaces) · [contents](Home) · next: [Signals and stack unwinding](Signals-and-stack-unwinding)*

# The auxiliary vector and CPU features

When the kernel starts a program, it leaves more on the new stack than
`argc`, `argv` and the environment: after the environment's NULL
terminator comes the **ELF auxiliary vector**, a list of
`(type, value)` pairs ending in `AT_NULL`.  It is how the kernel tells
user space what only the kernel knows at exec time: where the program
headers were loaded, where the dynamic linker sits, the page size, the
real and effective IDs, the path that was executed, and which CPU
features a process may use (`AT_HWCAP`, `AT_HWCAP2`).

This chapter follows the vector from the kernel to the library calls
that read it, then looks at the feature words in detail, because that
is the entry runtimes and libraries depend on most.

## The kernel side: `elf_populate_auxv`

`sys/kern/exec_elf.c` is compiled twice, once per ELF class
(`exec_elf32.c` and `exec_elf64.c` define `ELFSIZE` and include it), so
`elf_populate_auxv` exists as `elf32_populate_auxv` and
`elf64_populate_auxv`, and the vector's entries (`Aux32Info`,
`Aux64Info`: a type and a value of the class's word size) match the
process, not the kernel.  A 32-bit program on a 64-bit kernel gets
32-bit entries.

`elf_copyargs` first copies the arguments and environment
(`copyargs`), then calls `elf_populate_auxv`, which builds the vector in
a local array of `ELF_AUX_ENTRIES` (17) entries and copies it out
after them.  The entries, in order:

| Tag | Value |
|---|---|
| `AT_PHDR`, `AT_PHENT`, `AT_PHNUM` | the program's program headers, as mapped |
| `AT_PAGESZ` | `PAGE_SIZE` |
| `AT_BASE` | the dynamic linker's load address (0 for a static program) |
| `AT_FLAGS` | 0 |
| `AT_ENTRY` | the program's own entry point (the kernel jumps to the interpreter's) |
| `AT_STACKBASE` | the main thread's stack base |
| `AT_EUID`, `AT_RUID`, `AT_EGID`, `AT_RGID` | the IDs, the effective ones after set-ID bits apply |
| `AT_HWCAP`, `AT_HWCAP2` | CPU feature words: both, zero or not, on ports with `__HAVE_CPU_ELF_HWCAP` that define words for the process's class; neither otherwise |
| `AT_SUN_EXECNAME` | pointer to the executed path, copied just after the vector |
| `AT_NULL` | end |

The vector is built only when the exec package carries ELF arguments
(`ep_emul_arg`): always for a dynamically linked program, and for a
static native NetBSD program because `netbsd_elf_probe` sets
`EXEC_FORCEAUX`.

Three rules follow from this layout:

- **`ELF_AUX_ENTRIES` bounds the array.**  It counts the most entries
  any process can get, including `AT_NULL`; adding an entry means
  raising it (a `KASSERT` checks the length before `copyout`).
- **Readers must skip tags they do not know.**  Old dynamic linkers and
  libcs will meet new entries; the vector is self-describing so that
  they can.
- **The feature words come as a pair, even when zero.**  Where the
  port defines words for the process's class, `AT_HWCAP` and
  `AT_HWCAP2` are both present, as on Linux and FreeBSD; ported code
  often takes `ENOENT` to mean "this system has no auxiliary vector"
  and falls back to slower probing, so a zero word must be passed as
  zero, not left out.  Where no layout exists for the class (32-bit
  processes on arm64), neither entry is passed: a zero there would
  claim "no features", which is a different and wrong answer.

The tag numbers are ABI ([Numbered ABI spaces](Numbered-ABI-spaces#auxiliary-vector-tags)).
`AT_HWCAP` is 16 and `AT_HWCAP2` 26, numbered as on Linux, whose bit
layouts the words also follow; NetBSD's other tags keep their historic
values (the Solaris-compatible `AT_EUID` 2000 and up,
`AT_SUN_EXECNAME` 2014).

## The user side: `_dlauxinfo`, `elf_aux_info`, `getauxval`

Everything in user space reaches the vector through one accessor,
`_dlauxinfo()`, which returns a pointer to its first entry:

- In a **dynamically linked** program, `ld.elf_so` finds the vector on
  the stack it was started with (`_rtld` in `libexec/ld.elf_so/rtld.c`,
  just past the environment), keeps the pointer for `_dlauxinfo()`, and
  walks it with a `switch` over the tags it needs (`AT_BASE`,
  `AT_ENTRY`, the program headers, the IDs for set-ID checks,
  `AT_SUN_EXECNAME` for `$ORIGIN`).  Tags it does not handle fall
  through untouched, which is what lets the kernel add entries without
  a new dynamic linker.
- In a **static** program there is no dynamic linker; libc defines a
  weak `_dlauxinfo` (`lib/libc/misc/initfini.c`), and `_libc_init`
  computes the pointer from `__ps_strings`: past `argv`, the
  environment and their two NULL terminators.

On top of that libc offers two interfaces from `<sys/auxv.h>`, both in
`lib/libc/gen/elf_aux_info.c`, so programs written for either of the
other systems that have them build unchanged:

- **`elf_aux_info(type, buf, buflen)`**, FreeBSD's: copies the entry
  into `buf`, whose size must be the entry's (`unsigned long` for
  addresses and the feature words, `int` for sizes, counts and IDs).
  Returns 0, `EINVAL` for a size that does not match, `ENOENT` for an
  entry the vector does not hold or a type it does not know.  The
  errno value is returned, not set.
- **`getauxval(type)`**, glibc's: returns the value, or 0 with `errno`
  set to `ENOENT`.  Where the words exist, `getauxval(AT_HWCAP) &
  HWCAP_ATOMICS` is a complete test; where they do not, 0 is also the
  safe answer for a feature test.

Source code using either call ports; binaries do not, since FreeBSD
numbers its tags differently (its `AT_HWCAP` is 25).

## Why the feature words matter

A program compiled for a baseline CPU often has faster paths for newer
instructions and chooses among them at run time: libatomic and
compiler-rt use the large-system-extension atomics on arm64 when
`HWCAP_ATOMICS` is set; OpenSSL's `armcap` picks AES, SHA and PMULL
code; codecs and compression libraries pick their SIMD kernels.

How they learn what the CPU offers differs by architecture:

- **x86**: the `CPUID` instruction works in user mode, so most
  programs ask the processor directly.  The kernel's `AT_HWCAP` is
  there for programs that use the portable call on every architecture.
- **arm64**: the ID registers (`ID_AA64ISAR0_EL1` and the rest) are
  system registers, not readable at EL0 in a portable way, and their
  raw value says what the *hardware* has, not what the *kernel* lets a
  process use.  The auxiliary vector is the interface; without it,
  runtimes fall back to the baseline or probe by trapping on
  instructions.

### A consumer: compiler-rt on arm64

compiler-rt's `lib/builtins/cpu_model/aarch64.c` shows how a runtime
depends on the vector.  It provides two variables the compiler's
generated code consults:

- **`__aarch64_have_lse_atomics`**.  On arm64, compilers emit atomic
  operations as calls to outline helpers by default
  (`-moutline-atomics`); each helper tests this flag at run time and
  uses the LSE instructions (`CAS`, `LDADD`, ...) when it is set, or a
  load-exclusive/store-exclusive loop when it is not.
- **`__aarch64_cpu_features`**.  Function multiversioning
  (`__attribute__((target_version(...)))`, `target_clones`) resolves
  each versioned function through this bit set.

Both are filled by a constructor, and **the source is chosen per
operating system at compile time**: FreeBSD and OpenBSD call
`elf_aux_info(AT_HWCAP, ...)` and `AT_HWCAP2`, Linux calls `getauxval`,
Android, Fuchsia, Apple and Windows have branches of their own.  An
operating system with no branch gets the "unimplemented" variants:
both stay 0.  Nothing fails; the program always takes the LL/SC loops
and the default version of every multiversioned function.

NetBSD has no branch in upstream LLVM, so that is what its programs
get.  With `<sys/auxv.h>` providing `elf_aux_info` and the kernel
providing `AT_HWCAP`, the FreeBSD/OpenBSD branch works unchanged:
adding `defined(__NetBSD__)` to its two conditions is the whole change,
carried in the tree's LLVM import.  It can go upstream only once
NetBSD itself ships the interface; an upstream fix needs the interface
upstream first ([Working with upstreams](Working-with-upstreams#local-changes-to-imported-code)).

Two details of that branch are worth copying in any consumer:

- `hwcap.inc` supplies `AT_HWCAP` and the `HWCAP_*` bits with
  `#ifndef` fallbacks of Linux's values; it works on NetBSD because
  `<sys/auxv.h>` defines the same values, and would silently read the
  wrong entry on a system that numbers `AT_HWCAP` differently.
- A caller must initialise the word it passes, or check the return
  value: `elf_aux_info` leaves the buffer untouched on `ENOENT`, which
  is the answer for a process class without words (32-bit processes on
  arm64).

## x86: CPUID leaf 1

`cpu_elf_hwcap()` in `sys/arch/x86/x86/identcpu.c` gives `AT_HWCAP` =
`cpu_feature[0]`, the `%edx` word of CPUID leaf 1 (FPU, TSC, CMOV,
SSE, SSE2, ...), as Linux does, for 32- and 64-bit processes alike.
`AT_HWCAP2` is 0, and present.

## arm64: from ID registers to feature bits

`sys/arch/aarch64/aarch64/cpu.c` builds the words in three steps.

**One CPU** (`aarch64_cpu_hwcap`).  Each feature is a field of an ID
register, read at boot into the CPU's `ci_id`.  The rules for reading
them are the architecture's:

- **Compare with `>=`.**  A field's values are ordered: a larger value
  includes the smaller one's instructions (`SHA2` = 1 means SHA-256,
  2 means SHA-256 and SHA-512, so `>= 1` gives `HWCAP_SHA2` and `>= 2`
  adds `HWCAP_SHA512`).  An equality test misses every CPU newer than
  the value it names.
- **Some fields are signed.**  `FP` and `AdvSIMD` in `ID_AA64PFR0_EL1`
  use 0xF for "not implemented"; 0 means implemented and 1 adds half
  precision.  They are tested against "none" first.
- **Only what EL0 can use on this kernel.**  SVE, SME and MTE are left
  out although the hardware may report them: the kernel does not save
  and restore their state for processes, so a program using them would
  be corrupted on a context switch.  Pointer authentication and `BTI`
  appear only when the kernel enabled them (`aarch64_pac_enabled`,
  `aarch64_bti_enabled`), since only then does each process get its
  keys and guarded pages work.
- **Each bit needs its own field, not only the kernel's switch.**  The
  kernel turns pointer authentication on if the CPU has *either* kind:
  address authentication (`APA` or `API` in `ID_AA64ISAR1_EL1`:
  `autia`, `retaa`) or generic authentication (`GPA` or `GPI`:
  `pacga`).  So `HWCAP_PACA` is set only with `APA` or `API`, and
  `HWCAP_PACG` only with `GPA` or `GPI`; advertising `PACA` on a CPU
  with only generic authentication would send programs into `SIGILL`.
- **Extract the field before comparing.**  An ID register packs many
  4-bit fields; comparing the whole register with a field value
  (`reg >= BT_SUPPORTED`) is true whenever *any* field is non-zero.
  `bti_init` (`aarch64_machdep.c`) tests
  `__SHIFTOUT(reg, ID_AA64PFR1_EL1_BT)`; a CPU with only `SSBS` set in
  `ID_AA64PFR1_EL1` has no BTI.

**All CPUs** (`aarch64_hwcap_all`).  A process may run on any CPU, and
big.LITTLE systems mix cores of different generations, so the words are
the bitwise AND over every identified CPU.  Before all CPUs are up
(`mp_online`), the AND is computed afresh at each exec; afterwards it
is fixed and cached.

**Per process class** (`cpu_elf_hwcap`).  64-bit processes get the
words above.  32-bit processes get AArch32's layout, which is a
different one (next section), derived from the same AND: every
processor that runs AArch32 code has half-word loads, Thumb, fast
multiply, the DSP extensions, the TLS register, both divide
instructions and LPAE; `HWCAP_FP` gives VFP up to VFPv4 with 32
double registers, `HWCAP_ASIMD` gives NEON, and the AES, PMULL, SHA1,
SHA2 and CRC32 bits carry over to `AT_HWCAP2`.

The bit names are in `sys/arch/aarch64/include/elf_machdep.h`
(`HWCAP_FP` ... `HWCAP2_BTI`), the same layout as Linux and FreeBSD, so
portable code tests the same constants everywhere.

**`/proc/cpuinfo`** (`procfs_machdep.c`) prints its `Features` line
from the same words, by bit, with Linux's names and order.  There is one
source of truth: what a program finds in the vector is what the file
shows, and both follow the `>=` and "usable at EL0" rules.

## 32-bit arm: the AArch32 words

An arm kernel builds the words in `cpu_elf_hwcap()`
(`sys/arch/arm/arm32/arm32_machdep.c`), with Linux's and FreeBSD's bit
layout (`HWCAP_HALF` ... `HWCAP_LPAE`, `HWCAP2_AES` ... `HWCAP2_CRC32`
in `sys/arch/arm/include/elf_machdep.h`), from the ID registers read at
boot:

- `ID_PFR0` for Thumb, ThumbEE, and (where the register exists at all)
  the DSP extensions and the TLS register; `ID_ISAR0`'s divide field for
  `IDIVT` (1) and `IDIVA` as well (2); `ID_MMFR0`'s VMSA field 5 or
  more for `LPAE`;
- with a VFP unit, `MVFR0`'s double-precision field 2 or more for
  VFPv3, its register field for 32 double registers (`VFPD32`) or 16
  (`VFPv3D16`), `MVFR1`'s fused multiply-add field for VFPv4, and NEON
  where the kernel found it;
- `ID_ISAR5` for AES (and PMULL at 2), SHA1, SHA2 and CRC32 in
  `AT_HWCAP2`.

Processors older than ARMv6's ID scheme have none of these registers
and report only what every processor the port runs on has, and VFP.

**Resolvers of indirect functions get `AT_HWCAP` as their argument on
arm**, as they do elsewhere on that architecture: `ld.elf_so` keeps the
word from the vector (`_rtld_hwcap`) and passes it to every resolver,
and the startup code of a static program finds it in the vector after
the environment (`crt0-common.c`).  `tests/lib/libc/gen/t_elf_aux_info.c`
checks the words on both arm and aarch64.

## Adding a feature bit or a new entry

- A new bit for an existing word: test the ID field with `>=` in
  `aarch64_cpu_hwcap`, using the Linux bit number from `elf_machdep.h`;
  add its name to `procfs_machdep.c`'s table if Linux prints one.  Leave
  it out if the kernel would have to manage new state for it.
- A new port: define `__HAVE_CPU_ELF_HWCAP` in its `<machine/types.h>`
  and provide `bool cpu_elf_hwcap(elfsize, &hwcap, &hwcap2)`, returning
  false for a process class it defines no words for; nothing else in
  the MI code changes.
- A new tag: allocate it as an ABI number, raise `ELF_AUX_ENTRIES`,
  and check that `ld.elf_so` ignores it (it ignores any tag it does not
  switch on) and that `elf_aux_info` knows its size.

## Try it

```c
#include <sys/auxv.h>
#include <stdio.h>

int
main(void)
{
	unsigned long hw = 0;

	if (elf_aux_info(AT_HWCAP, &hw, sizeof(hw)) != 0)
		hw = 0;			/* no words for this process */
	printf("AT_HWCAP %#lx, page size %lu\n", hw, getauxval(AT_PAGESZ));
	return 0;
}
```

`tests/lib/libc/gen/t_elf_aux_info.c` checks the page size against
`sysconf`, the IDs against `getuid` and friends, the `EINVAL`/`ENOENT`
answers, and that `AT_HWCAP` describes the processor the test runs on.

## Source pointers

- `sys/kern/exec_elf.c` (`elf_populate_auxv`, `elf_copyargs`,
  `netbsd_elf_probe`), `exec_elf32.c`, `exec_elf64.c`;
  `sys/sys/exec_elf.h` (`AT_*`, `ELF_AUX_ENTRIES`, `cpu_elf_hwcap`).
- `libexec/ld.elf_so/rtld.c` (`_rtld`, `_dlauxinfo`);
  `lib/libc/misc/initfini.c` (static `_dlauxinfo`).
- `sys/sys/auxv.h`, `lib/libc/gen/elf_aux_info.c`, `elf_aux_info.3`.
- `sys/arch/x86/x86/identcpu.c` (`cpu_elf_hwcap`).
- `sys/arch/aarch64/aarch64/cpu.c` (`aarch64_cpu_hwcap`,
  `aarch64_hwcap_all`, `cpu_elf_hwcap`),
  `sys/arch/aarch64/include/elf_machdep.h`,
  `sys/arch/aarch64/aarch64/procfs_machdep.c`.
