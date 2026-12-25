*Part C, chapter 9 (Userland foundations) · previous: [32-bit libraries on amd64](32-bit-libraries-on-amd64) · [contents](Home) · next: [Rounding modes and exceptions](Rounding-modes-and-exceptions)*

# Floating-point formats

This chapter opens a run of chapters on the numerical craft in libc
and libm: how floating-point numbers are laid out, how they round, and
the techniques that make functions exact or correctly rounded on top
of that.  Each chapter teaches a technique with small worked examples
and points to the file in the tree that uses it.  Here: the formats
themselves, and how to read them.

## One layout for all of them

An IEEE 754 binary floating-point number is three fields: a sign bit
*s*, a biased exponent *E* of *w* bits, and a fraction *f* of *t*
bits.  For a normal number (0 < *E* < 2^*w* − 1) the value is

    (-1)^s × 1.f × 2^(E − bias),   bias = 2^(w−1) − 1

The leading 1 is not stored: every normal number has it, so it is
implied, and the significand has *p* = *t* + 1 bits of precision.  The
two extreme exponents are reserved:

- **E = 0**: zero (f = 0) or a **subnormal** number, 0.f × 2^(1 − bias).
  Subnormals fill the gap between zero and the smallest normal number
  with evenly spaced values, so that x − y = 0 only when x = y
  (gradual underflow).  They have fewer significant bits the smaller
  they get.
- **E all ones**: infinity (f = 0) or a NaN (f ≠ 0).  The top fraction
  bit tells the two kinds of NaN apart: set for a **quiet** NaN, clear
  for a **signaling** one, which raises "invalid" when an operation
  touches it.  The other fraction bits are the NaN's **payload**.

The sign is separate from the magnitude, so there are two zeros, +0
and −0, equal under `==` but distinct in division (1/−0 = −∞) and in
the functions that care about signs (`copysign`, `atan2`).

Because the exponent sits above the fraction and is biased, the bit
patterns of non-negative numbers, read as unsigned integers, are in
the same order as the values, and adding 1 to the pattern steps to the
next representable number, across binade boundaries and from the
largest subnormal into the normal range.  Much of the bit-level code
in libm rests on this
([Bit operations](Bit-operations-in-libc-and-libm)).

## The formats in the tree

| Format | C type | Fields (s, w, t) | p | Where |
|---|---|---|---|---|
| binary16 | `_Float16` | 1, 5, 10 | 11 | conversions only, in libc's compiler helpers (x86_64) |
| bfloat16 | `__bf16` | 1, 8, 7 | 8 | conversions only, in libc's compiler helpers (x86_64) |
| binary32 | `float` | 1, 8, 23 | 24 | every port, in hardware |
| binary64 | `double` | 1, 11, 52 | 53 | every port, in hardware |
| x87 extended | `long double` on i386, amd64 | 1, 15, 64 | 64 | x87 unit; m68k has a variant |
| binary128 | `long double` on aarch64, riscv, sparc64, 64-bit mips (n32, n64) and 64-bit hppa; `__float128` on x86 | 1, 15, 112 | 113 | software |
| (none) | `long double` on armv7 and others | = binary64 | 53 | `long double` is `double` |

`<machine/math.h>` says which: `__HAVE_LONG_DOUBLE` is defined where
`long double` differs from `double`, and set to 128 where it is
binary128 (`sys/arch/*/include/math.h`).  libm keeps one source tree
per long double format: `lib/libm/ld80` and `lib/libm/ld128`, beside
`lib/libm/src` for the rest.

**bfloat16** is binary32 with the fraction cut to 7 bits: the same
exponent range, a quarter of the precision.  Converting a float to it
is dropping 16 bits, with rounding; that makes it cheap in hardware
and popular for machine learning.  **binary16** spends its bits the
other way, a narrow exponent (largest value 65504) and 11 bits of
precision.

**The x87 extended format** is not an IEEE interchange format.  It is
80 bits: sign, a 15-bit exponent, and a 64-bit significand whose
integer bit is **explicit**, stored as bit 63.  An explicit bit allows
encodings the other formats cannot express: a set integer bit at
exponent 0 (a *pseudo-denormal*, which still stands for a value), and
a clear one at a nonzero exponent (an *unnormal*, *pseudo-infinity* or
*pseudo-NaN*, which stand for nothing).  The hardware rejects the
latter as invalid operands; software that reads the bits must decide
what each means ([Bit operations](Bit-operations-in-libc-and-libm#one-view-of-every-floating-point-format)).
In memory the value takes 12 bytes on i386 and 16 on amd64, the rest
padding.

**binary128** has no hardware on any port the tree builds for; every
operation is a call into libc's compiler helpers
([Software binary128](Software-binary128)).

## Worked example: reading the bits

1.0 in binary64 is sign 0, exponent 1023 (the bias), fraction 0:

    0x3ff0000000000000
      s = 0, E = 0x3ff = 1023, f = 0      → 1.0 × 2^0

0.1 is not representable; the nearest binary64 value is

    0x3fb999999999999a
      E = 0x3fb = 1019 → 2^-4
      f = 0x999999999999a                  → 1.6000000000000000888 × 2^-4

The fraction is the repeating pattern 1001 1001 ... of 1/10 × 16,
rounded up in its last digit (the `a` instead of `9`).  In binary32
the same number is `0x3dcccccd`, rounded up as well.

The smallest positive binary64 value is the subnormal with only the
last fraction bit set, 2^-1074, pattern `0x0000000000000001`; the
smallest normal is 2^-1022, pattern `0x0010000000000000`, the first
with a nonzero exponent field.

1.0 in the x87 format is exponent `0x3fff` and significand
`0x8000000000000000`: the integer bit, stored.  In binary128 it is
`0x3fff` followed by 112 zero bits.

## Hexadecimal floating-point notation

Decimal output hides the bits: 0.1 prints as `0.1` and its neighbours
as `0.10000000000000002` and `0.09999999999999999`.  C's `%a`
conversion (and `strtod`, and hexadecimal constants in source code)
use the significand in hexadecimal and the exponent as a power of two
in decimal:

```c
printf("%a\n", 0.1);            /* 0x1.999999999999ap-4 */
printf("%a\n", 0x1p-1074);      /* 0x0.0000000000001p-1022 */
double third = 0x1.5555555555555p-2;    /* exactly the double nearest 1/3 */
```

Hex constants are exact, so libm writes its polynomial coefficients
and thresholds that way: a decimal constant goes through the
compiler's conversion and may land a unit off.  A threshold such as
`if (ax < 0x1p-60)` says what it means: below 2^-60, a power of two,
with no rounding involved.

## Ulps

An **ulp** (unit in the last place) of x is the gap between the two
representable numbers around x: 2^(e − p + 1) for x in the binade
[2^e, 2^(e+1)), and 2^-1074 for every binary64 subnormal.  Errors of
libm functions are stated in ulps of the exact result: "within 1 ulp"
means no more than one representable number away.  Counting the
representable values between the returned and the correctly rounded
result is the way libm's tests measure it
([Testing numerical code](Testing-numerical-code)).  For x > 0 that
count is the difference of the bit patterns as integers, the property
above; for the x87 format and binary128, which no portable integer
type holds, the tests step with `nextafterl` instead.

The **machine epsilon** of a format is the ulp of 1, 2^(1 − p):
`DBL_EPSILON` is 2^-52.  A correctly rounded operation in
round-to-nearest has a relative error of at most half that, the
**unit roundoff** u = 2^-p.

## Source pointers

`sys/arch/*/include/math.h` (`__HAVE_LONG_DOUBLE`);
`lib/libm/src/math_private.h` (the classic `EXTRACT_WORDS`,
`GET_HIGH_WORD` access macros); `lib/libm/src/fpbits.h` (one view of
every format, used by the C23 bit-level functions);
`lib/libc/gdtoa/` (conversion between decimal and binary, `%a`
included); `lib/libm/ld80/`, `lib/libm/ld128/` (the long double
sources per format).

[todo: the binary16 and bfloat16 conversions in libc on the ports
other than x86_64, and their rounding, once libc's software
floating-point helpers cover them.]
