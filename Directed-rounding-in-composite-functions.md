*Part C, chapter 13 (Userland foundations) · previous: [Double rounding, and rounding to odd](Double-rounding-and-round-to-odd) · [contents](Home) · next: [Splitting and scaling tricks](Splitting-and-scaling-tricks)*

# Directed rounding in composite functions

A basic operation is defined in every rounding mode.  A library
function built from many operations is not automatically good in every
mode: its error analysis was almost always done for round-to-nearest,
and several common idioms silently depend on it.  This chapter shows
the idioms that break, and the two ways libm makes functions behave in
the directed modes: fix the idiom, or evaluate in round-to-nearest and
deliver the result in the caller's mode.

## Why round-to-nearest analyses do not carry over

Three properties of round-to-nearest are used without being named:

- **Errors are symmetric and small.**  Each operation errs by at most
  half an ulp, in either direction, so errors partly cancel and a
  polynomial evaluated in n steps is typically off by much less than
  n half-ulps.  In a directed mode every operation errs the same way,
  by up to a whole ulp; the errors add up instead of cancelling.  The
  result drifts: libm's binary128 `exp10l`, `exp2m1l`, `pownl` and
  `rootnl` were 5 to 30 ulps off in the directed modes while within 1
  in round-to-nearest.
- **Error terms are exact.**  Fast2Sum and TwoSum give the exact error
  of a sum only in round-to-nearest
  ([Error-free transformations](Error-free-transformations#fast2sum)).
  Double-word arithmetic whose low parts are rounded instead of exact
  loses the precision it was built for.
- **Tricks that round by adding a constant.**  The fastest way to round
  x to an integer is to add and subtract a large constant C (1.5 × 2^52
  for double): the addition pushes the fraction bits out of the
  significand, rounding x to an integer *in the current mode*.  In a
  directed mode that integer can be one away from the nearest.

The third is the easiest to miss, because the code looks
mode-independent.  libm's `rnintl()` (`lib/libm/src/math_private.h`)
is that trick, and the long double argument reductions use it to find
the quadrant n of x ≈ n π/2.  Rounded downward, n can come out one
low, and the remainder x − n π/2 reaches π/2 instead of π/4, twice the
range the sine and cosine kernels are built for: `sinl` and `cosl`
were thousands of ulps off in the directed modes.  The fix keeps the
trick and corrects its result, with one exact subtraction and two
comparisons:

```c
r = x + C - C;          /* an integer, rounded in the current mode */
if (x - r > 0.5L)       /* x - r is exact for these magnitudes */
	r += 1;
else if (x - r < -0.5L)
	r -= 1;
```

A related trap is a constant expression meant to produce a rounded
result with a flag.  `tanhl` returned `one - tiny` for large |x|, to
get 1 with "inexact" raised.  With both constants `double`, the
subtraction happens in double: rounding toward zero or downward it
gives 1 − 2^-53, which is 2047 x87 values below the correct
1 − 2^-64.  The subtraction must be done in the function's own type.

## Evaluate in round-to-nearest, return in the caller's mode

For a function whose whole algorithm assumes round-to-nearest,
patching each idiom is fragile.  The alternative is to switch to
round-to-nearest for the computation and switch back:

```c
m = fegetround();
if (m == FE_TONEAREST)
	return f_rn(x);             /* the common case costs one read */
fesetround(FE_TONEAREST);
r = f_rn(x);                    /* a __noinline worker */
fesetround(m);
return r;
```

The result is then within the round-to-nearest error bound, plus one
ulp: in a directed mode the correctly rounded result is one of the
two neighbours of the exact value, and the round-to-nearest result is
within its bound of the nearer one.  Two details make it right:

- **The worker must not be inlined**, and its result must be stored
  (through a `volatile`) before the mode is restored: otherwise the
  compiler may move arithmetic across the `fesetround` calls, which
  it treats as ordinary function calls that do not touch floating-point
  values ([Compiler hazards](Compiler-hazards-in-numerical-code)).
- **The range ends follow the caller's mode.**  Overflow in
  round-to-nearest gives ∞; the caller rounding toward zero expects
  the largest finite number.  Underflow to zero in round-to-nearest
  gives 0; the caller rounding upward expects the smallest positive
  subnormal.  The result alone cannot tell a true infinity (log(0) is
  −∞, exactly, from a pole) from an overflow, so the decision is made
  from the **flags**: overflow and underflow raised during the
  evaluation are collected separately and moved to the caller's mode
  only when raised.

`lib/libm/src/round_nearest.h` packages this as `RN_WRAP(type, name,
params, args)`, which defines `name` around a worker `name_rn`:

```c
fegetexceptflag(&saved, FE_OVERFLOW | FE_UNDERFLOW);
feclearexcept(FE_OVERFLOW | FE_UNDERFLOW);
fesetround(FE_TONEAREST);
r = name_rn(args);                      /* volatile r */
fesetround(m);
flags = fetestexcept(FE_OVERFLOW | FE_UNDERFLOW);
fesetexceptflag(&saved, FE_OVERFLOW | FE_UNDERFLOW);
feraiseexcept(flags);                   /* the caller sees them */
return __rn_to_mode(r, m, flags);
```

and `__rn_to_mode` applies the end rules:

| Raised | Result in RN | Caller's mode | Returned |
|---|---|---|---|
| overflow | +∞ | downward, toward zero | `LDBL_MAX` |
| overflow | −∞ | upward, toward zero | `-LDBL_MAX` |
| underflow | +0 | upward | `LDBL_TRUE_MIN` |
| underflow | −0 | downward | `-LDBL_TRUE_MIN` |
| neither | ±∞ or ±0 | any | unchanged (exact) |

The long double C23 functions (`acospil` to `rsqrtl`, `pownl`,
`rootnl`, `compoundnl`) are built this way.  The cost in
round-to-nearest is one `fegetround()`; in the directed modes, a few
environment accesses, which matter little next to a binary128
software evaluation.

## Functions that need the caller's mode inside

The wrapper is not always right.  A function that must round its own
result correctly in every mode (`sqrtl`, `fma`, the narrowing
operations, the CORE-MATH functions) uses the caller's mode on
purpose at one step, the final rounding, and must evaluate everything
before it in a known mode.  `sqrtl` (`lib/libm/src/e_sqrtl.c`) shows
the pattern: the Newton estimate runs in round-to-nearest, as its
correction step assumes; then a quotient computed rounding toward zero
tells, through "inexact", whether the estimate is exact; and the last
addition is done in the caller's direction, with one ulp added first
when rounding upward:

```c
fesetround(FE_TONEAREST);       /* the estimate assumes it */
... Newton steps give u, within an ulp of sqrt(x) ...
feclearexcept(FE_INEXACT);
fesetround(FE_TOWARDZERO);
q = x / u;                      /* chopped quotient */
if (!fetestexcept(FE_INEXACT) && q == u)
	return u;                   /* exact square root */
...                             /* correct u and q by an ulp per mode */
```

An exact square root has at most half the significand's bits, so a
result whose low half is zero is checked once more with
`fmal(-r, r, x) == 0`; without that check an exact root whose estimate
was an ulp off came out with a spurious "inexact", and one ulp high
rounding upward.

## Testing in every mode

A function is not known to work in a mode it was not run in.  libm's
accuracy test runs every case in all four modes
([Testing numerical code](Testing-numerical-code)): correctly rounded
functions must be exact in each, the others within their
round-to-nearest claim there and within a small guard in the directed
modes, and the range ends of the wrapped functions are checked for
their mode's answer and flags (`tests/lib/libm/t_pow.c`,
`c23l_directed_range_ends`).

## Source pointers

`lib/libm/src/round_nearest.h`; `lib/libm/src/s_c23l.c`,
`s_c23pow.c` (the wrapped long double functions);
`lib/libm/src/math_private.h` (`rnintl`); `lib/libm/ld80/e_rem_pio2l.h`,
`lib/libm/ld128/e_rem_pio2l.h`; `lib/libm/src/s_tanhl.c`;
`lib/libm/src/e_sqrtl.c`; `tests/lib/libm/t_pow.c`,
`t_sqrtl_round.c`, `t_ulp.c`.
