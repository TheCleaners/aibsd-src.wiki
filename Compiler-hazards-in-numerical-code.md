*Part C, chapter 14 (Userland foundations) · previous: [Splitting and scaling tricks](Splitting-and-scaling-tricks) · [contents](Home) · next: [Software binary128](Software-binary128)*

# Compiler hazards in numerical code

The techniques of the previous chapters assume that each operation in
the source is performed once, rounded once, in the format its type
names, in the rounding mode current at that point.  C compilers do not
promise all of that by default.  This chapter lists what they may do
instead, and the flags and idioms libm uses to keep its code as
written.

## Fused multiply-add contraction

A fused multiply-add computes a × b + c with one rounding.  C allows
a compiler to **contract** a * b + c in the source into one, because
the result is usually more accurate.  For code built on error-free
transformations it is a disaster:

```c
p  = a * b;             /* rounded product */
hi = p + c;
lo = c - (hi - p);      /* Fast2Sum: needs p rounded, as it is stored */
```

Contracted, `hi = a * b + c` with the product unrounded, and `lo` no
longer describes the error of `hi`: the transformation silently stops
being error-free.  In the other direction, an error term written as
`e = r - x * y` to use the separately rounded product becomes a fused
operation with a different value.  The same source then gives
different bits on aarch64 (which always has fma) and on x86-64 (which
has it only from x86-64-v3 on), and with GCC and clang.

The controls: `-ffp-contract=off` (never), `on` (only within one
expression, as ISO C's `FP_CONTRACT` pragma allows), `fast` (also
across statements).  GCC's default in the GNU dialects, which base
builds in, is `fast`; clang's default is `on`.  libm builds with
`-ffp-contract=off` on every target and with both compilers, and
calls `fma()` wherever it wants a fused operation
(`lib/libm/Makefile`).

## Excess precision

C lets a compiler evaluate floating-point expressions in a wider
format than their type: `FLT_EVAL_METHOD` in `<float.h>` says how.  It
is 0 (each operation in its own type) on SSE, AArch64 and RISC-V, and
2 (everything in long double) on i386's x87.  With 2:

- an intermediate result keeps 64 bits of significand until it is
  stored, so a double computation rounds twice
  ([Double rounding](Double-rounding-and-round-to-odd));
- a variable may live in a register at 64 bits and be **spilled**
  (stored to the stack as a double) at a point the compiler chooses,
  so the same expression can give different values in two places;
- comparisons can see values the type cannot hold: `x + 1 == x` can be
  false for an x where it is true in double.

GCC's `-fexcess-precision=standard` (the default in ISO modes, not in
GNU modes) at least rounds on every assignment and cast; the GNU
default `fast` does not even promise that.  The robust idioms are a
`volatile` store, which forces a rounding to the declared type, and,
for code that must round once, running it at 53-bit precision or with
SSE2 arithmetic.

## volatile: forcing an operation to happen

Compilers assume floating-point operations have no side effects
unless told otherwise, and in numerical libraries the side effects
are the point:

- **Raising a flag.**  A NaN for a domain error should be the result of
  an invalid operation, so "invalid" is raised.  `0.0 / 0.0` is a
  constant expression the compiler folds to a NaN without raising
  anything; a `volatile` operand stops that:

  ```c
  static double
  invalid(void)
  {
  	volatile double z = 0;

  	return z / z;           /* executed at run time: raises "invalid" */
  }
  ```

- **Evaluating twice on purpose.**  The narrowing operations evaluate
  `x + y` once rounding toward zero and, for an exact result, again in
  the caller's mode; without `volatile` operands the compiler reuses
  the first result (`lib/libm/src/s_narrow.c`).
- **Rounding before a mode change.**  A result computed in
  round-to-nearest must be stored before the caller's mode returns;
  a `volatile` result variable fixes the point at which it is rounded
  (`lib/libm/src/round_nearest.h`, `x87_pc53.h`).

`volatile` costs a store and a load.  In a function's slow path or
special-case branches that is nothing; in an inner loop it is
measurable, so libm uses it only where an operation's side effect or
position is the reason for it.

## Constant folding and the dynamic mode

By default GCC and clang assume the **default floating-point
environment**: round-to-nearest, no one reads the flags.  Under that
assumption it is legal to:

- fold `1.0 / 3.0` at compile time in round-to-nearest, though the
  program may run rounding upward;
- treat `fesetround()` as an ordinary call that does not touch
  floating-point values, and move arithmetic across it, or evaluate
  an expression once and reuse it on both sides of a mode change;
- drop an operation whose result is unused, though it raises a flag.

`-frounding-math` tells the compiler the mode is dynamic: no folding of
inexact results, no motion across environment calls.  libm and its
tests build with it, with both compilers: without it clang moves a call
such as `sqrtl(x)` out of a loop that switches the mode on every
iteration, and every mode gets the round-to-nearest result.  ISO C's `#pragma STDC FENV_ACCESS ON` is the standard way to say
the same for a block; clang honours it, GCC ignores it and needs the
flag.  Even with the flag, compilers do not model the flags as side
effects reliably, so the `__noinline` worker and the `volatile` store
remain the belt to its braces: arithmetic in a separate, non-inlined
function cannot be moved across the calls that surround the call.

**Negation does not commute with directed rounding.**  Rounding upward
of −(a·b) is the negation of rounding *downward* of a·b.  A compiler that
computes `-huge*huge` as `-(huge*huge)`, as happens on arm, gets
−`DBL_MAX` where rounding downward wants −∞.  A negative operand that
must be negative before the multiplication is a variable of its own:

```c
static volatile const double huge = DBL_MAX, nhuge = -DBL_MAX;

return val < 0 ? nhuge*huge : huge*huge;   /* overflow in the caller's direction */
```

## Built-ins that are not what the library promises

The compiler replaces some library calls with inline code, and the
inline code need not keep the library's promises about flags:

- GCC inlines `floor` and `ceil` on x86 with sequences built on
  `cvttsd2si` (`frndint` on i386) that raise "inexact"; C23 says
  `floor` raises nothing.
  Functions in libm that call `floor` for an exact result are built
  with `-fno-builtin-floor` (`s_round.c`, `s_roundf.c`), and `fromfp`,
  which calls several, with `-fno-builtin`.
- `fabs`, `copysign`, `signbit` and `isnan` are safe to inline: they are
  bit operations.
- A signaling NaN loaded into the x87 is quieted, so on i386 a double
  passed or returned through the x87 loses its signaling bit before
  the callee sees it.

## Checklist for a numerical source file

- Build with `-frounding-math -ffp-contract=off`; libm's Makefile sets
  both for every file.
- Use `fma()` explicitly where a fused operation is wanted.
- Make every flag-raising special case an operation on `volatile`
  operands or on the arguments, never a constant.
- Put code that must run in a particular mode or precision in a
  `__noinline` function, and store its result through `volatile`
  before the mode changes back.
- Use hexadecimal constants; give a constant the type of the
  arithmetic it takes part in (`1.0L - tiny`, not `one - tiny` with
  double constants in a long double function).
- Build and test with both compilers: one compiler's defaults
  hiding a bug is the common case, not the exception.

## Source pointers

`lib/libm/Makefile` (`-frounding-math`, `-ffp-contract=off`, the
per-file `-fno-builtin` settings); `lib/libm/src/s_narrow.c`;
`lib/libm/src/round_nearest.h`; `lib/libm/src/x87_pc53.h`;
`lib/libm/src/s_c23pow.c` (`invalid`); `<float.h>`
(`FLT_EVAL_METHOD`).
