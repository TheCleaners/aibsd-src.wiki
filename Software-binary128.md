*Part C, chapter 13 (Userland foundations) · previous: [Compiler hazards in numerical code](Compiler-hazards-in-numerical-code) · [contents](Home) · next: [Bit operations in libc and libm](Bit-operations-in-libc-and-libm)*

# Software binary128

On aarch64, riscv and the other ports whose `long double` is binary128,
and for `__float128` on x86, no instruction does the arithmetic.  The
compiler turns `a + b` on such values into a call to a helper function,
and the helper is the operation.  This chapter covers the helpers'
interface, what they must do to be IEEE operations rather than
approximations of them, and how a process ends up with one
implementation or another.

## The helper ABI

The names come from GCC's libgcc and are shared by every compiler and
runtime that implements them (libgcc's soft-fp, LLVM's compiler-rt,
SoftFloat-based libraries).  `tf` is GCC's machine mode for a 128-bit
float (`df` double, `sf` float, `xf` the x87 format, `hf` binary16,
`bf` bfloat16; `di` and `si` 64- and 32-bit integers):

| Operation | Helper |
|---|---|
| a + b, a − b, a × b, a / b | `__addtf3`, `__subtf3`, `__multf3`, `__divtf3` |
| −a | `__negtf2` (usually inlined as a sign flip) |
| comparisons | `__eqtf2`, `__netf2`, `__lttf2`, `__letf2`, `__gttf2`, `__getf2`, `__unordtf2` (each returns an integer to compare with 0) |
| widening | `__extendsftf2`, `__extenddftf2` |
| narrowing | `__trunctfsf2`, `__trunctfdf2` (and to `hf`, `bf`) |
| to and from integers | `__fixtfsi`, `__fixtfdi`, `__fixunstfdi`, `__floatsitf`, `__floatditf`, `__floatunditf`, ... |

The `3` and `2` suffixes count operands and result.  Square root and
fused multiply-add are not helpers: they are libm functions (`sqrtl`,
`fmal`) built on integer arithmetic on the bits.

A compiler emits these calls and links against whatever provides
them.  libc provides them from compiler-rt
(`lib/libc/compiler_rt/Makefile.inc`).  On x86_64, where clang links
no libgcc, libc's list is upstream's own, which includes the
`__float128` arithmetic and the `_Float16` and `__bf16` conversions;
the other ports keep a hand-written list (aarch64's has the
binary128 arithmetic and conversions).

## An operation must honour the environment

A hardware addition rounds in the current mode and raises the flags.
A software addition is the same operation only if it does the same:
read the dynamic rounding mode, round accordingly, and raise
"inexact", "underflow", "overflow", "invalid" and "divide-by-zero" in
the hardware's status register, where `fetestexcept` will find them.
A helper that always rounds to nearest and raises nothing is a
different arithmetic, and every function built on it inherits the
difference: `fesetround(FE_UPWARD); r = a * b;` rounds to nearest
anyway, interval arithmetic in long double gives wrong bounds,
`sqrtl`'s exactness test through "inexact" never fires, and libm's
round-to-odd and directed-mode code is no better than its arithmetic.

The helper reaches the environment through the architecture's
registers.  compiler-rt does it through two small functions in
`fp_mode.c`, one per architecture: `__fe_getround()` reads the mode
(on aarch64 from FPCR, `mrs x, fpcr`) and `__fe_raise_inexact()` sets
the flag (in FPSR).  libc builds the architecture's own copy where
compiler-rt has one (aarch64, arm, i386, riscv), and a generic one that
reports round-to-nearest elsewhere.

How far an implementation goes is a property to check, not to assume.
compiler-rt's binary128 addition and subtraction use both helpers; its
multiplication, division and narrowing conversions round to nearest
whatever the mode, and no helper raises anything but "inexact".  libm's
directed-mode results and flags on such a port can be no better than
that.  That is why libc builds its binary128 helpers on aarch64 and
x86_64 from SoftFloat instead ([below](#libcs-helpers-on-softfloat));
the other binary128 ports keep compiler-rt's.

## SoftFloat as the reference

Berkeley SoftFloat (release 3) implements every IEEE 754 operation for
binary16 to binary128 in portable C, on integers, with all rounding
modes, all five flags, both tininess rules selectable, and
round-to-odd as an extra mode.  Its structure is the textbook one:
unpack sign, exponent and significand into integers with extra
**guard**, **round** and **sticky** bits below the significand; operate
on the integers; normalize; then one rounding routine per format looks
at the extra bits and the mode, rounds, and raises the flags.  The
sticky bit is the OR of everything shifted out on the right, which is
why a single bit suffices to know whether a discarded tail was zero,
the same idea as round-to-odd
([Double rounding](Double-rounding-and-round-to-odd#rounding-to-odd)).

Its test companion, TestFloat, checks an implementation against
SoftFloat over generated cases designed to hit rounding boundaries in
every mode, and is the usual way to qualify a floating-point unit or
library.

## libc's helpers on SoftFloat

SoftFloat is imported pristine in `external/bsd/softfloat3` (BSD-3-Clause,
[the import rule](Importing-upstream-projects#local-changes-glue-outside-dist)),
and everything libc needs around it is glue in `lib/libc/softfloat3`:

- **`tf.c`** defines the helpers under their libgcc names
  (`__addtf3`, the comparisons, the conversions) as thin wrappers.
  Each wrapper has the same shape:

  ```c
  tf_t
  __multf3(tf_t a, tf_t b)
  {
  	float128_t r;

  	enter();            /* SoftFloat's mode := the FPU's; flags := 0 */
  	r = f128_mul(F(a), F(b));
  	leave();            /* raise what SoftFloat collected, in the FPU */
  	return T(r);
  }
  ```

  `enter()` reads the dynamic mode from the FPU and sets SoftFloat's
  mode from it: on aarch64 through compiler-rt's `__fe_getround()`
  (FPCR), on x86_64 from the rounding-control bits (13 and 14) of
  MXCSR, as libgcc does.  x86_64 has two rounding-mode registers, the
  x87 control word and the SSE unit's MXCSR; `fesetround()` sets both,
  but a program may set MXCSR alone, and MXCSR is the one the scalar
  arithmetic around a `__float128` operation follows, so it is the one
  the helper must read.  `leave()` raises the flags SoftFloat collected **with real
  floating-point operations**: 0/0 for "invalid", 1/0 for
  "divide-by-zero", `FLT_MAX * FLT_MAX` for "overflow",
  `FLT_MIN * FLT_MIN` for "underflow", 1/3 for "inexact", each on
  `volatile` operands.  Setting the status bits directly would be
  cheaper, but an operation raises the flag the way the hardware
  does, so an enabled trap fires at the operation that caused it, as
  it would for a hardware add.  The common case, no flag at all, is one
  test and no call.
- **`platform.h`** is SoftFloat's per-platform header: byte order from
  the compiler, the compilers' built-ins for leading zeros and 128-bit
  products, and SoftFloat's rounding mode and flags as `__thread`
  variables in the **initial-exec** TLS model.  SoftFloat keeps its
  mode and flags in globals; per thread they must be, since another
  thread's operation must not change them, and initial-exec costs no
  call to find them, which libc, always loaded at start-up, may use.
- **`sf_names.h`**, included before every SoftFloat source and
  `tf.c` (`-include`), renames every external name SoftFloat defines to
  a reserved `__libc_sf_` one, so that libc's copy cannot collide with
  a program's own SoftFloat, in the static libc as well (the shared
  libc also builds it hidden).  Most names are renamed by macros.
  Three are SoftFloat's **hooks**, which a platform may replace by
  defining a macro of the same name; defining one would drop
  SoftFloat's declaration and definition along with it.  Those three
  are renamed with `asm` labels on a first declaration, which the later
  declaration and the definition inherit.
- **`Makefile.inc`** lists the SoftFloat sources libc needs and picks
  the **specialization**, SoftFloat's per-architecture choices for the
  open points of IEEE 754: `ARM-VFPv2` on aarch64 (tininess before
  rounding, Arm's default NaN), `8086-SSE` on x86_64 (tininess after
  rounding, x86's), so the software behaves like the port's hardware.

### One object per helper

`tf.c` is one source file, but it is compiled once per helper: the
build generates `tf_<name>.c` for every name in `SOFTFLOAT3_TF`
(`lib/libc/softfloat3/Makefile.inc`), each holding only

```c
#define TF___addtf3
#include "tf.c"
```

and `tf.c` wraps every helper in `#ifdef TF_<name>`, so each object
defines exactly one helper (the shared static functions are marked
`__unused`).  libgcc and compiler-rt are built the same way, and for
the same reason, which lies in how a static link reads archives.

A linker takes a member out of an archive (`libc.a`, `libgcc.a`) only
when that member defines a symbol that is still undefined, and then it
takes the **whole member**, with every other symbol it defines.  A
static link puts the compiler's runtime before libc on the command
line, so the binary128 helpers a program calls come from `libgcc.a`
first.  If a libc function then needs a helper libgcc did not supply,
the linker goes to `libc.a` for it.  Were all the helpers one object,
that object would come in whole and define a second time every helper
already taken from libgcc, and the link would fail with multiple
definitions.  With one helper per object, the linker takes from each
archive exactly the helpers still missing, and the two runtimes mix
without conflict.  The rule holds for any library that provides
symbols another archive may also provide: one definition per object.

On top of SoftFloat, `tf.c` writes what SoftFloat lacks:

- **128-bit integer conversions.**  To binary128, a 128-bit integer is
  hi × 2^64 + lo; both halves convert exactly (64 bits fit in 113),
  the multiplication by 2^64 is exact, and the one rounding happens in
  the final addition, in the caller's mode.  From binary128, the
  significand's bits are shifted into place by the exponent, with
  "inexact" when a fraction is dropped and "invalid" (and the
  architecture's out-of-range value) when the result does not fit.
- **binary128 to bfloat16** on x86_64, by way of binary32 rounded to
  odd ([Rounding to odd](Double-rounding-and-round-to-odd#rounding-to-odd)).

Verification ran Hauser's TestFloat against the helpers in all four
modes on both ports, and an exact reference for the conversions
SoftFloat does not have.  `tests/lib/libm/t_binary128.c` keeps the
essentials in the tree: results in every mode, each flag raised by the
operations that must raise it and by no other, and the conversions;
against compiler-rt's helpers it fails 24 checks on aarch64 and 29 on
x86_64.

## Which runtime a process gets

The helper names are global symbols, and several libraries may define
them: libc (from compiler-rt), libgcc_s and libgcc.a (from GCC's
soft-fp), a static copy inside a program.  Which definition a call
binds to is decided by symbol resolution, not by which is better:

- A helper linked statically into the executable (from `libgcc.a`, or
  a program's own) is resolved at link time and is always the one used
  by the executable's own code.
- For calls resolved at run time, ld.elf_so searches the executable
  first, then its needed libraries in breadth-first load order
  ([The dynamic linker](The-dynamic-linker)).  A GCC-built program
  links against `libgcc_s` and records **versioned** references to its
  helpers (version names such as `GCC_3.0`), so it binds to
  libgcc's; a clang-built one links no libgcc and binds to libc's.
- Shared libraries resolve their own calls the same way, through the
  global search order, so a library's binary128 arithmetic follows the
  program it is loaded into, unless it was linked with `-Bsymbolic` or
  carries its own hidden copy.

So two programs, or the program and a library in one process, can do
long double arithmetic through different implementations.  The fix is
not to prefer one name over another but to make every provider honour
the environment, and to test the helpers through the public entry
points a program actually reaches.  libgcc's soft-fp already follows
the mode and raises the flags; with libc's helpers on SoftFloat, both
providers do.  What still differs is a point IEEE 754 leaves open: the
**default NaN** an invalid operation produces.  libgcc's has an
all-ones payload; SoftFloat's Arm specialization gives Arm's default
NaN, `0x7fff8000...0` (quiet bit only).  Code must not depend on a
NaN's payload unless it made the NaN itself.

## Source pointers

`lib/libc/softfloat3/` (`tf.c`, `platform.h`, `sf_names.h`,
`Makefile.inc` with `SOFTFLOAT3_TF`); `external/bsd/softfloat3`;
`tests/lib/libm/t_binary128.c`; `lib/libc/compiler_rt/Makefile.inc`
(which helpers libc carries, per port); `sys/external/bsd/compiler_rt/dist/compiler-rt/lib/builtins/`
(`addtf3.c`, `fp_add_impl.inc`, `fp_mul_impl.inc`, `fp_div_impl.inc`,
`fp_mode.c` and `aarch64/fp_mode.c`); `lib/libm/src/e_sqrtl.c`,
`lib/libm/src/s_fmal.c`; `lib/libm/ld128/`.

## Further reading

- John R. Hauser, Berkeley SoftFloat and TestFloat, release 3
  (documentation in the distributions).
- Muller et al., *Handbook of Floating-Point Arithmetic*, chapter 7
  (software implementation of floating-point arithmetic).
