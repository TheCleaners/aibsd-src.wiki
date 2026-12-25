*Part C, chapter 14 (Userland foundations) · previous: [Directed rounding in composite functions](Directed-rounding-in-composite-functions) · [contents](Home) · next: [Compiler hazards in numerical code](Compiler-hazards-in-numerical-code)*

# Splitting and scaling tricks

Much of libm's code moves numbers into a range where its arithmetic is
exact, works there, and moves the result back.  The moves are
multiplications by powers of two (exact, as long as nothing overflows
or underflows), conversions that drop or keep bits, and splits of a
number into a head and a tail.  Each of them has a condition under
which it is exact, and the bugs live where the condition quietly
fails.  This chapter collects the tricks with those conditions.

## Exact moves: powers of two

Multiplying by 2^k changes only the exponent field, so it is exact
unless the result leaves the normal range.  `scalbn(x, k)`,
`ldexp(x, k)` and `frexp(x, &k)` do it without a multiplication
constant, for any k, and `ilogb(x)` reads the exponent:

```c
k = ilogbl(x);          /* x = y 2^k, 1 <= |y| < 2: exact */
y = scalbnl(x, -k);     /* exact for every finite nonzero x, subnormals too */
...
return scalbnl(r, k);   /* the one rounding, if r 2^k is subnormal */
```

A multiplication by a constant 2^k does the same within limits: the
constant itself must be representable (2^113 is; 2^20000 is not), and
x 2^k must stay normal.  Code that "scales tiny numbers up by 2^113"
works for x near the bottom of double's range but not for a binary128
x near 2^-16494, which 2^113 cannot lift anywhere near 1.

**Both ends of the range round too.**  `ldexp` and `scalbn` are exact
only while the result is normal.  Below that they round once, in the
caller's mode: a result between half the least subnormal and the least
subnormal rounds to nearest to the least subnormal, not to zero, so
the cut-off below which the result is certainly zero lies one exponent
lower than "no fraction bit left" suggests.  Above the range the result
is ±∞ or ±`DBL_MAX` depending on the direction, which the code gets by
multiplying `huge*huge` (or `tiny*tiny` below) and so rounding in the
caller's mode; the negative ones need their own negative constants
([Compiler hazards](Compiler-hazards-in-numerical-code#constant-folding-and-the-dynamic-mode)).
libc has its own `ldexp` (`lib/libc/compat/gen/compat_ldexp_ieee754.c`),
which takes precedence over libm's weak alias in a program that links
both, so the two must agree; `tests/lib/libm/t_ldexp.c` checks both
ends in every mode.

## Scaling tiny arguments into range before splitting

Example: `sinpil(x) = sin(π x)` for tiny binary128 x is π x, which
must be computed in more than binary128's precision to round
correctly: π is split into `pi_hi + pi_lo`, x into a head of 53 bits
and a tail, so that `pi_hi * hi` is exact.  The head is
`(double)x`, the tail `x - hi`.  That split works only while x is
within double's range: for x below about 2^-1074, `(double)x` is zero
and the whole of x lands in the "tail", whose product with π is then
rounded, and for x below 2^-1022 the head has fewer than 53 bits.

`lib/libm/ld128/s_sinpil.c` therefore scales first, by x's own
exponent:

```c
k = ilogbl(x);                  /* x = y 2^k, 1 <= |y| < 2 */
y = scalbnl(x, -k);
hi = (double)y;                 /* 53 bits, exact head */
lo = y - hi;                    /* exact tail */
s = (pi_lo + pi_hi) * lo + pi_lo * hi + pi_hi * hi;
return scalbnl(s, k);           /* one rounding, subnormal or not */
```

The scaling makes the split independent of where x lies in the
exponent range, and the final `scalbnl` is the only step that can
round into the subnormal range, where the result must be rounded
anyway.  Note the error terms: each product of a head with a tail
belongs in the sum, `pi_lo * hi` included; a term with the wrong
partner is a typo the compiler cannot catch and small tests do not
see.

## An exact zero is minus zero rounding downward

Argument reduction for `sinpi(x)` splits |x| into its integer part and
a fraction, `ax = |x| - floor(|x|)`, then classifies `ax` by its bit
pattern (comparisons on the high word are cheaper than floating-point
compares).  For an integer x the fraction is x − x, an exact zero,
and IEEE 754 makes it **−0 rounding downward**.  Its pattern has the
sign bit set and compares as larger than every positive pattern, so
the "fraction is zero" branch is missed and the kernels get an
argument far outside their range.  The fix is one AND after the
extraction (`lib/libm/src/s_sinpi.c`):

```c
ax -= x;                        /* x = floor(|x|) here */
EXTRACT_WORDS(ix, lx, ax);
ix &= 0x7fffffff;               /* an integer x leaves -0 rounding downward */
```

The general rule: an exact zero computed by subtraction has a
mode-dependent sign, so code that branches on bits must clear the sign
of such a value, or compare values (−0 == 0) instead of patterns.

## Rounding to an integer by adding 2^52

For |x| < 2^52 the sum `x + 2^52` has no fraction bits left, so the
addition rounds x to an integer in the current mode, once; subtracting
2^52 again is exact.  `rint` and `rintf` are this (`TWO52[sx]`, with
the sign of x, so a negative x is not first lifted through zero).

fdlibm's `rint` first folds the fraction bits below the one-half bit
into one sticky bit, so that an evaluation in a wider format cannot
round twice.  The fold has to keep that bit inside the number for every
exponent: a fold that shifts it out loses a fraction of 0.25, and
`rintf(-2773618.25)` rounding downward then returns -2773618 instead
of -2773619.  Rounding to nearest hides such a loss (a quarter rounds away
either way), the directed modes show it.  `rintf` needs no folding
at all, since its sum rounds only once in single precision; `rint`
keeps the bit at the right place for exponents 18 and 19, where it
falls into the low word.  `tests/lib/libm/t_round_exact.c` has the
cases.

## Parity of huge integers, and out-of-range conversions

`sin(π x)` and `cos(π x)` change sign with the parity of the integer
part of x.  The parity is the low bit of the integer part converted to
an integer type, and the conversion must be **exact**.

C leaves a floating-to-integer conversion whose value does not fit the
target type **undefined**, and the hardware does different things:
x86's `cvttsd2si` returns the "integer indefinite" value (the most
negative integer) and raises "invalid"; AArch64's `fcvtzs`/`fcvtzu`
**saturate** to the largest or smallest value of the type.  A
`(uint32_t)x` of x ≥ 2^32 is 0xffffffff on AArch64, an odd number,
whatever x's parity.  The rule: convert only values the type is known
to hold, and pick the type from the range the code path has
established.  On `sinpi`'s path for 1 ≤ |x| < 2^52 the integer part
is below 2^52, so a 64-bit conversion is exact:

```c
/* x < 2^52: the conversion is exact */
if ((uint64_t)x & 1)
	s = -s;
```

Above 2^52 every double is an even integer, so the parity question
does not arise there; binary80 has the same split at 2^63.

The same undefinedness bites in the other direction: an
out-of-range conversion raises "invalid", and a function that must
not raise flags (C23's `fromfp`, `roundeven`) must not let the
compiler insert one.  GCC inlines `floor` with `cvttsd2si`, which
raises "inexact", so functions that call `floor` for an exact result
are built with `-fno-builtin-floor`.

## Newton steps with a convergence guard

`rootn(x, n)`, the n-th root, starts from `pow(|x|, 1/n)`.  The
rounding of 1/n costs about |log x / n| × 2^-53 relative error in the
start, which for large n or extreme x is more than an ulp.  One Newton
step on r^n = a corrects it:

    e = r^n / a − 1           relative error of r^n
    r ← r − r e / n           since (r(1 − e/n))^n ≈ r^n (1 − e)

In C, with the correction fused:

```c
r = pow(a, 1 / (double)n);
e = pow(r, (double)n) / a - 1;
if (fabs(e) < 0x1p-20)          /* else r is as near as it gets */
	r = fma(-r, e / (double)n, r);
```

The guard matters.  Newton's method converges only from a close
start, and the step's own inputs have errors: `pow(r, n)` is itself
rounded, so when the start is already correctly rounded or nearly so,
e is dominated by noise and the step can move r away.  The step is
taken only when e is in the range where its correction is larger than
its own error.  Before it, the argument is scaled so that r^n stays
normal: |x| = a 2^(n s) with 1 ≤ a < 2^n, the root of a computed, and
the result scaled back by 2^s, exactly.

## Exactness tests through "inexact"

The cheapest way to know whether an operation was exact is often to
do it and test the flag.  `sqrtl` (`lib/libm/src/e_sqrtl.c`) divides x
by its estimate u **rounding toward zero**: if the quotient is exact
and equal to u, u is the exact square root.  Truncation matters: a
quotient rounded to nearest could round to u from a value just off it.
The C23 narrowing operations use the same flag to decide whether to
set the sticky bit ([Rounding to odd](Double-rounding-and-round-to-odd#rounding-to-odd)).
The pattern: `feholdexcept`, clear "inexact", set the mode, do the
operation, test, restore with `fesetenv` or `feupdateenv` so the
caller sees only the flags its result deserves.

## Splitting by bits

When a value's split must follow its significand exactly, the bits
are cheaper than arithmetic:

- clearing the low half of a significand gives a head with half the
  bits, whose square is exact (`sqrtl` checks an exact root's
  candidate this way: an exact root has a zero low half);
- `roundeven` and `roundevenf` work entirely on the bits: the
  exponent says which bits are fraction, a mask clears them, and
  adding one unit of the integer part (`u += mask + 1`, which may
  carry into the exponent, correctly) rounds up when the fraction is
  above half, or exactly half with an odd integer part.  No
  floating-point operation runs, so no flag can be raised and the mode
  cannot matter (`lib/libm/src/s_roundeven.c`).

## Source pointers

`lib/libm/src/s_sinpi.c`, `s_cospi.c`, `s_tanpi.c`, `k_sinpi.h`;
`lib/libm/ld80/s_sinpil.c`; `lib/libm/ld128/s_sinpil.c`, `s_tanpil.c`;
`lib/libm/src/s_c23pow.c` (`rootn`, `rootnl_rn`);
`lib/libm/src/e_sqrtl.c`; `lib/libm/src/s_roundeven.c`;
`lib/libm/src/math_private.h` (`EXTRACT_WORDS`, `INSERT_WORDS`,
`FFLOOR`); `tests/lib/libm/ulp_cases.h` (the arguments above, among them
`cospi(0x1.4261ec016ceadp+36)`, a value whose integer part exceeds
32 bits).
