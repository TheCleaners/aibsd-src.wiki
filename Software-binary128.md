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
compiler-rt's binary128 addition and subtraction use both helpers;
its multiplication and division round to nearest whatever the mode and
raise no flags, and no helper raises "underflow" or "overflow".  On
the ports whose `long double` comes from these helpers, libm's
directed-mode results and flags are only as good as that.  [todo:
SoftFloat-based helpers in libc that honour the mode and raise every
flag, as the reference implementation; describe the mechanism and its
tests once on trunk.]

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
  ([The dynamic linker](The-dynamic-linker)).  A program whose
  `DT_NEEDED` list names `libgcc_s` before `libc` gets libgcc's
  helpers; one linked by clang without libgcc gets libc's.
- Shared libraries resolve their own calls the same way, through the
  global search order, so a library's binary128 arithmetic follows the
  program it is loaded into, unless it was linked with `-Bsymbolic` or
  carries its own hidden copy.

So two programs, or the program and a library in one process, can do
long double arithmetic with different rounding and flag behaviour.
The fix is not to prefer one name over another but to make every
provider honour the environment, and to test the helpers through the
public entry points a program actually reaches.

## Source pointers

`lib/libc/compiler_rt/Makefile.inc` (which helpers libc carries, per
port); `sys/external/bsd/compiler_rt/dist/compiler-rt/lib/builtins/`
(`addtf3.c`, `fp_add_impl.inc`, `fp_mul_impl.inc`, `fp_div_impl.inc`,
`fp_mode.c` and `aarch64/fp_mode.c`); `lib/libm/src/e_sqrtl.c`,
`lib/libm/src/s_fmal.c`; `lib/libm/ld128/`.

## Further reading

- John R. Hauser, Berkeley SoftFloat and TestFloat, release 3
  (documentation in the distributions).
- Muller et al., *Handbook of Floating-Point Arithmetic*, chapter 7
  (software implementation of floating-point arithmetic).
