*Part C, chapter 15 (Userland foundations) · previous: [Bit operations in libc and libm](Bit-operations-in-libc-and-libm) · [contents](Home) · next: [Regular expressions in libc](Regular-expressions-in-libc)*

# Testing numerical code

A libm function can be wrong in ways no ordinary test sees: one ulp
off at an argument near a rounding boundary, wrong only rounding
downward, wrong only for subnormals, raising a flag it should not, or
right with one compiler and not the other.  This chapter describes how
libm's tests are built to see those faults: exact references computed
outside the code, every rounding mode, the flags checked exactly,
claims stated per function and held, and every test shown to fail on
a broken variant.

## Measure in ulps, against a correctly rounded reference

The reference for a function value is the exact value rounded to the
target format, in the target's precision **and exponent range**, in
each rounding mode: the correctly rounded result.  The distance of a
returned value from it, counted in representable values, is its error
in ulps.  For binary32 and binary64 the count is a difference of bit
patterns (adjusted across zero); for the x87 format and binary128 it is
counted by stepping with `nextafterl`, since no portable integer type
holds those patterns.  A NaN must match a NaN, and a zero must carry
the expected sign.

`tests/lib/libm/gen_ulp_cases.py` computes the references with MPFR,
loaded through `ctypes`.  To round in the target format rather than in
an unbounded one, it sets MPFR's exponent range to the format's and
calls `mpfr_subnormalize`, which rounds a result in the subnormal
range to the bits it really has there.  The script is Python 3, run
by hand when the function list changes, never by the build; its
output, `ulp_cases.h`, is committed and regenerates deterministically.

## Choose inputs that are hard

Random arguments almost never land near a rounding boundary, which is
where implementations fail.  Each function's table holds:

- **special values**: ±0, ±∞, NaN, the smallest subnormal, the
  smallest normal, the largest finite value, and the function's own
  exact points and poles;
- **known worst cases**: for binary64, a seeded sample of the CORE-MATH
  project's worst cases for correct rounding, the arguments whose
  results lie closest to a rounding boundary of all;
- **the hardest of many random inputs**: thousands of random
  arguments evaluated, and the two dozen whose exact results lie
  closest to a boundary kept;
- **log-uniform random inputs**, including the top binade of ranges
  that extend to the largest value;
- **arguments that once failed**, kept with the fix that made them
  pass.

For functions with exact answers, the reference is computed with exact
rational arithmetic instead (Python's `fractions`, integer square
roots): `gen_fma_cases.py` for `fma` (random, cancelling, exact-zero,
subnormal and overflowing cases) and `gen_narrow_cases.py` for the
narrowing operations, which **aims** at double rounding: results at,
just above and just below the midpoints between narrow values, in the
normal and subnormal range and at the overflow threshold.  Such tables
are checked bit for bit.

## Every rounding mode, and the flags

Each case runs in all four rounding modes.  The claims per function
(`tests/lib/libm/t_ulp.c`):

| Claim | Meaning | Who |
|---|---|---|
| 0, all modes | correctly rounded in every mode | `sqrt`, the CORE-MATH float and C23 double functions (`fma` has its own exact table) |
| 1 (or 2), round-to-nearest | within that many values in RN; in the directed modes within a guard of 4 | the classic msun functions; the long double C23 functions |

The guard in the directed modes is not an accuracy claim; it catches
breakage, such as an argument reduction that falls apart in one mode
([Directed rounding](Directed-rounding-in-composite-functions)).  The
largest error per function and mode is printed, so a regression below
the limit is still visible in the log.

Flags are checked exactly where the specification fixes them.
`t_round_exact` runs `ceil`, `floor`, `trunc`, `round` and `roundeven`
in every mode over fixed, boundary and random values and requires no
flag at all; `t_narrow` requires "inexact" exactly when the result is
inexact; `t_ieee_ops` requires "invalid" exactly for signaling NaNs;
`t_pow`'s range-end cases check overflow and underflow with each
mode's result.

## Known defects are marked, and markers expire

A function with a known fault in one mode would make its whole test
fail, hiding new faults in the same function.  `t_ulp` lets a table
entry carry a reason for a known directed-mode defect: failures beyond
the guard in the directed modes are then reported as **expected
failures** and counted in the output.  The marker is itself checked:
if a marked function no longer fails, the test fails, with "remove its
marker".  A marker cannot outlive its defect, and a marker placed on
the wrong function is caught the first time the test runs.  Markers
are per format: a defect of the x87-format `powl` is marked there and
not on binary128, where the same function is correct.

Allowances that are not defects are counted the same way: on an i386
processor without SSE2, where the x87 builds of the correctly rounded
functions may be one ulp off for subnormal results, `t_ulp` relaxes
the claim to 1 and says so in its output; `t_x87_tiers` compares the
three i386 builds and counts each allowance it grants, so the count
cannot grow unnoticed.  Tests that must skip cases (signaling NaNs
through the x87) count what they skip.

## Every check must be seen to fail

A test that passes proves little until it has been seen to fail for
the fault it is meant to catch.  For each check in libm's tests a
**failing variant** is run once: the previous library, or a copy of
the code with the fault put back.  Examples of what that looks like:

- `t_ieee_ops` was run against a copy of the bit functions with six
  planted faults (no −0 case in `nextup`, the sign ignored in
  `totalorder`, a payload bound off by one, no "invalid" from
  `canonicalize`, a signed `fromfp` range off by one, `llogb(0)`
  passed through), and fails each of them in each type;
- `t_narrow` fails without the round-to-odd step (hundreds of cases
  per family), which shows its midpoint cases reach double rounding;
- `t_c23_fallback` compares the fallback versions of five C23
  functions with the correctly rounded ones and fails when its claim
  is lowered from 2 ulps to 1, which shows the claim is tight;
- `t_round_exact`, `t_fma`, `t_pow` fail against the library before the
  fix they came with.

The rule protects the test from the most common way it goes wrong:
being written to the code as it is rather than to the specification.
Expected values come from outside the code under test: MPFR, exact
fractions, a specification table, list order (for `totalorder`), or
another implementation of the same function that is already proven.

## Formats, ports and compilers

The same source behaves differently on the different long double
formats and floating-point units, so the suite runs on each kind:

- **binary80**: amd64 and i386 (the x87 format, and on i386 the x87's
  double rounding for double);
- **binary128**: aarch64 (software `long double`);
- **i386 with and without SSE2 and FMA**, through the three builds;
- **both compilers**: libm built with GCC and with clang, since
  contraction, excess precision and built-in inlining defaults differ
  ([Compiler hazards](Compiler-hazards-in-numerical-code)).

A fault seen on one combination only is a finding, not noise: the
`sinpi` parity fault showed only on aarch64, whose out-of-range
conversions saturate; the `sqrtl` faults only in the directed modes;
the i386 `fma` fault only where double arithmetic goes through the x87.

## Source pointers

`tests/lib/libm/`: `t_ulp.c`, `gen_ulp_cases.py`, `ulp_cases.h`;
`t_fma.c`, `gen_fma_cases.py`, `fma_cases.h`; `t_narrow.c`,
`gen_narrow_cases.py`, `narrow_cases.h`; `t_round_exact.c`,
`t_roundeven.c`, `t_ieee_ops.c`, `t_fmaximum.c`, `t_pow.c`,
`t_sqrtl_round.c`, `t_c23_fallback.c`, `t_x87_tiers.c`, `t_fenv.c`,
`t_fenv_c23.c`, `t_tgmath.c`.  [Testing](Testing) for running the
suites, and [System tests](System-tests#mixing-toolchains) for mixing
toolchains across test machines.

## Further reading

- Alexei Sibidanov, Paul Zimmermann and Stéphane Glondu, "The CORE-MATH
  Project", *IEEE 29th Symposium on Computer Arithmetic (ARITH)*,
  2022: correctly rounded functions, their worst cases, and how they
  are tested.
- The MPFR library and its documentation (`mpfr_subnormalize`,
  exponent ranges).
- John R. Hauser, TestFloat, for exhaustive-style testing of the basic
  operations.
