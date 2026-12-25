*Part C, chapter 10 (Userland foundations) · previous: [Floating-point formats](Floating-point-formats) · [contents](Home) · next: [Error-free transformations and double-word arithmetic](Error-free-transformations)*

# Rounding modes and exceptions

Every IEEE 754 operation (+, −, ×, ÷, square root, fused multiply-add,
conversions) is defined the same way: compute the exact result, then
round it to the destination format by the current **rounding
direction**, and report anything noteworthy by raising a **status
flag**.  This chapter covers both, and the rules C's Annex F adds for
the library functions.

## The four rounding directions

| Direction | `<fenv.h>` | Picks |
|---|---|---|
| to nearest, ties to even | `FE_TONEAREST` (the default) | the nearer neighbour; at a tie, the one with an even last bit |
| toward +∞ | `FE_UPWARD` | the neighbour above |
| toward −∞ | `FE_DOWNWARD` | the neighbour below |
| toward zero | `FE_TOWARDZERO` | the neighbour of smaller magnitude (truncation) |

The last three are the **directed** modes.  They are what interval
arithmetic is built on (compute a lower bound rounding down and an
upper bound rounding up), and they are how one finds out whether an
algorithm is numerically fragile: run it in all four, and if the
results scatter by more than an ulp or two, its error analysis
depended on round-to-nearest.

The mode is **dynamic** state of the thread, set by `fesetround()` and
read by `fegetround()`; it lives in a control register (MXCSR for SSE,
the x87 control word, FPCR on AArch64, `frm` in RISC-V's `fcsr`).  Code
compiled without knowing the mode must not assume round-to-nearest
unless it says so ([Compiler hazards](Compiler-hazards-in-numerical-code#constant-folding-and-the-dynamic-mode)).

A small example of a mode-dependent result that surprises: in
round-downward, x − x is **−0**, not +0, for every finite x.  IEEE 754
gives an exact zero sum the sign +0 in every mode except toward −∞.
Code that tests the sign bit of such a difference must clear it first
([Splitting and scaling](Splitting-and-scaling-tricks#an-exact-zero-is-minus-zero-rounding-downward)).

## The five flags

| Flag | Raised when |
|---|---|
| `FE_INVALID` | no meaningful result: 0/0, ∞ − ∞, √−1, a signaling NaN operand, an out-of-range float-to-integer conversion |
| `FE_DIVBYZERO` | an exact infinite result from finite operands: 1/0, log(0) |
| `FE_OVERFLOW` | the rounded result would exceed the largest finite number |
| `FE_UNDERFLOW` | the result is tiny (below the smallest normal) and inexact |
| `FE_INEXACT` | the rounded result differs from the exact one |

Flags are **sticky**: an operation sets them and nothing but
`feclearexcept()` (or `fesetenv` and friends) clears them, so a program
can run a whole computation and test afterwards.  By default they do
not trap; the operation delivers its default result (∞, NaN, the
rounded value) and goes on.

What overflow returns depends on the mode: round-to-nearest gives ∞,
but rounding toward zero (and down, for a positive result) gives the
largest finite number.  An overflowing x × y rounded toward zero is
`DBL_MAX`, with the overflow and inexact flags raised.

## Tininess: before or after rounding

Underflow has a subtlety the standard leaves to the hardware.  A
result is **tiny** if it is below the smallest normal number, but
"it" can be the exact result (tininess **before rounding**) or the
result rounded as if the exponent range were unbounded (**after
rounding**).  The two differ for results just below 2^emin that round
up to it:

    exact result  = 0x1.fffffffffffff8p-1023   (just below DBL_MIN)
    rounded (nearest, unbounded exponent) = 0x1p-1022 = DBL_MIN

Before rounding, the result is tiny, and inexact, so "underflow" is
raised.  After rounding, it is not tiny, so no underflow.  AArch64
detects tininess before rounding; x86 (SSE and x87) and RISC-V after.
A test that checks underflow flags bit for bit at the bottom of the
normal range must therefore expect a port-dependent answer there, and
a software implementation must pick one rule and document it.

## Annex F: the rules for the library

C's Annex F binds `<math.h>` to IEEE 754 and says what the functions
return and raise in the special cases.  The rules libm follows
throughout:

- **NaN in, NaN out.**  A quiet NaN argument gives a quiet NaN result
  with no flag; a signaling NaN gives a quiet NaN and "invalid".  The
  idiom `return x + x;` (or `x + y` for two arguments) does both,
  through the hardware.  Exceptions are listed per function:
  `pow(1, NaN)` and `pow(NaN, 0)` are 1, `hypot(±∞, NaN)` is +∞.
- **Domain errors raise "invalid"** and return a NaN: `log(-1)`,
  `sqrt(-1)`, `acos(2)`.  libm makes that NaN by computing one,
  `(x - x) / (x - x)` or a volatile 0/0, so the flag is raised by the
  operation and not set by hand.
- **Poles raise "divide-by-zero"** and return a signed infinity:
  `log(0)` is −∞, `pow(0, -1)` is +∞, `pow(-0, -1)` is −∞.  Returning
  the constant `INFINITY` is wrong, because no flag is raised; libm
  divides by the zero instead (`1 / x` with x = ±0), which gives the
  right sign and the flag in one operation.
- **Signed zeros are kept.**  `sin(-0)` is −0, `sqrt(-0)` is −0,
  `ceil(-0.5)` is −0, `atan2(+0, -0)` is π.  A function whose small
  arguments return the argument (`if (|x| < tiny) return x;`) keeps
  the sign for free.
- **Overflow and underflow** come with the result rounded in the
  caller's mode.  A function that detects overflow early and returns
  a constant must still produce the mode's answer and raise the flags,
  so libm returns `huge * huge` or `tiny * tiny` (with the right sign)
  and lets the multiplication do it.
- **Exact results raise no "inexact"** where Annex F says the result is
  exact: `ceil`, `floor`, `trunc`, `round` and `roundeven` are IEEE
  754's roundToIntegral operations and raise nothing
  (`lib/libm/src/s_ceil.c` and the rest).  For most other functions
  "inexact" is unspecified, but a correctly rounded function raises it
  exactly when the result is inexact.

## Correctly rounded

A function is **correctly rounded** if it returns the exact
mathematical result rounded by the current mode, as a basic operation
does.  It is the strongest claim a library can make and it is
reproducible: every correctly rounded library returns the same bits.

It is hard because of the **table maker's dilemma**: to round f(x)
correctly one must know f(x) well enough to tell on which side of a
rounding boundary it lies, and f(x) can lie extremely close to one.
For binary64 the worst cases need f(x) to about 2^-120 relative
accuracy; they are found by exhaustive search, one function at a time.
A correctly rounded implementation computes a fast approximation with
an error bound, checks whether the bound straddles a rounding
boundary, and only then runs an accurate slow path.

libm's float functions and its C23 double functions come from
CORE-MATH, which is correctly rounded in every mode
(`external/mit/core-math`; [Testing](Testing-numerical-code)).
`sqrt`, `fma` and the narrowing operations are correctly rounded by
construction.  The classic msun functions (most of the double and
long double ones) claim errors below 1 ulp in round-to-nearest, and in
the directed modes only that they stay close; libm holds them to
that.

## The environment

`<fenv.h>` exposes the state in a few groups:

- the flags: `feclearexcept`, `feraiseexcept`, `fetestexcept`,
  `fegetexceptflag` / `fesetexceptflag` (save and restore a set),
  `fesetexcept` and `fetestexceptflag` (C23: set without raising,
  test a saved set);
- the mode: `fegetround`, `fesetround`;
- the whole environment: `fegetenv`, `fesetenv`, `feholdexcept`
  (save, clear the flags, go non-stop), `feupdateenv` (restore and
  re-raise what was raised meanwhile);
- the control modes without the flags (C23): `femode_t`,
  `fegetmode`, `fesetmode`, `FE_DFL_MODE`.  Besides the rounding
  direction they cover the trap enables and the hardware's own modes:
  the x87 precision control, SSE's flush-to-zero and
  denormals-are-zero, AArch64's FZ and DN.

`feholdexcept` and `feupdateenv` frame the usual pattern for a library
function that computes with scratch exceptions it does not want to
show, then reports only the ones that belong to the result:

```c
fenv_t env;

feholdexcept(&env);             /* save; clear; non-stop */
r = ...;                        /* may raise spurious flags */
feclearexcept(FE_UNDERFLOW);    /* a square root never underflows */
feupdateenv(&env);              /* restore, re-raise the rest */
```

`sqrtl` does exactly this (`lib/libm/src/e_sqrtl.c`).  The C23
mode functions are written once, on each port's own `fenv_t`
(`lib/libm/src/fenv_c23.c`), so no port can lack them.

**`FE_DFL_ENV` is the environment a program starts in.**  The kernel
sets the floating-point control register at exec; `fesetenv(FE_DFL_ENV)`
must give back exactly that.  On 32-bit arm the kernel starts programs
with subnormal numbers and NaN propagation wherever the hardware does
them itself, which is every VFPv3 and later; so from ARMv7 on
`FE_DFL_ENV` is round-to-nearest with no flush-to-zero and no default
NaN, and only older processors keep `FZ` and `DN`
(`lib/libm/arch/arm/fenv.c`, checked in `tests/lib/libm/t_fenv_c23.c`).

## Source pointers

`lib/libm/arch/*/fenv.c` (the per-port environment);
`lib/libm/src/fenv_c23.c`; `lib/libm/src/s_ceil.c`, `s_floor.c`,
`s_trunc.c`, `s_round.c`, `s_roundeven.c`; `lib/libm/src/e_sqrtl.c`;
`external/mit/core-math`; `tests/lib/libm/t_fenv.c`,
`t_fenv_c23.c`, `t_round_exact.c`, `t_errhandling.c`; the manual pages
`fenv(3)`, `fegetmode(3)`, `math(3)`.

## Further reading

- ISO/IEC 9899:2024 (C23), Annex F, and IEEE 754-2019, clauses 4
  (attributes and rounding) and 7 (exceptions).
- Jean-Michel Muller et al., *Handbook of Floating-Point Arithmetic*,
  2nd ed., Birkhäuser 2018: the reference for this whole run of
  chapters.
