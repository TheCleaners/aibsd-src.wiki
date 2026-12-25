*Part C, chapter 12 (Userland foundations) · previous: [Error-free transformations and double-word arithmetic](Error-free-transformations) · [contents](Home) · next: [Directed rounding in composite functions](Directed-rounding-in-composite-functions)*

# Double rounding, and rounding to odd

Rounding an exact value twice, first to a wider precision and then to
the target, does not always give the same result as rounding once.
The x87 unit makes this happen to every double operation on i386, and
every two-step conversion (binary128 to double, double to float, float
to bfloat16) risks it.  This chapter shows where the error comes from,
how libm avoids it on i386, and **rounding to odd**, the general cure
for computations that must go through a wider intermediate.

## Where it goes wrong

Round-to-nearest has a decision point halfway between two neighbours.
A first rounding can move a value that lies just off that point onto
it; the second rounding then sees a tie and breaks it to even, which
may be the wrong side.  Worked example, binary64 target, x87 64-bit
intermediate:

    exact   x = 1 + 2^-53 + 2^-64
    once:   to 53 bits: above the midpoint 1 + 2^-53, so 1 + 2^-52   (correct)
    twice:  to 64 bits: 2^-64 is exactly half an ulp there, a tie;
            even gives 1 + 2^-53
            to 53 bits: 1 + 2^-53 is now exactly the midpoint, a tie;
            even gives 1                                           (wrong)

The error is at most one unit, but it breaks every claim built on
"each operation rounds once": a correctly rounded function stops
being one, and the error-free transformations of the
[previous chapter](Error-free-transformations) stop being exact.

Double rounding toward zero is harmless: truncating to 64 bits and
then to 53 truncates to 53.  The same holds for the other directed
modes taken twice in the same direction.  Only round-to-nearest, whose
result depends on where exactly the value lies relative to a midpoint,
is hurt.

## The x87 unit on i386

The x87 computes in registers with a 64-bit significand and a 15-bit
exponent.  Its **precision control** (bits 8 and 9 of the control word)
can make each operation round its significand to 24, 53 or 64 bits.
NetBSD starts every process at 64 bits (`__INITIAL_NPXCW__`), because
`long double` arithmetic needs them, so on i386, where double
arithmetic goes through the x87 unless SSE2 code is generated, every
double operation in C rounds to 64 bits in the register and again to
53 when stored.  amd64 does double arithmetic in SSE registers and is
not affected.

The precision control rounds only the significand.  The exponent stays
the x87's wide one, so a result in double's subnormal range is first
rounded to 53 bits as if it were normal, and rounded again when the
store denormalizes it.  Setting 53 bits removes double rounding
everywhere except for subnormal results.

## How libm handles it

Changing the process default is not an option (long double needs 64
bits), and setting the precision around every operation would cost
more than the operations.  libm does it per function, where exactness
matters:

- **Exact steps at 53 bits.**  `lib/libm/src/x87_pc53.h` provides
  `X87_PC53(call)`: save the control word, set 53 bits, make the call,
  restore.  The called function must be `__noinline` and return its
  results through memory, so that the compiler cannot move the
  arithmetic out of the bracket or keep a result in a register to be
  rounded later at 64 bits.  `s_c23pow.c` wraps its two-sums this
  way.
- **Three builds, chosen at load time.**  The functions that must
  round correctly (`fma`, the CORE-MATH double and float functions) are
  built three times for i386 (`lib/libm/arch/i387/libm_dispatch.c`):
  for x86-64-v3 with hardware fused multiply-add, with
  `-msse2 -mfpmath=sse` so double arithmetic rounds once in SSE
  registers, and for the 486, called with the precision set to 53 bits.
  The public symbol is an indirect function whose resolver picks the
  first the processor supports, by CPUID
  ([the same mechanism as libc's atomics](Atomic-operations-in-userland)).
  Only processors without SSE2 run the x87 build, and only there can
  a subnormal result be one ulp off; `math(3)` says so.
- **`sqrt` at 53 bits.**  `fsqrt` is correctly rounded at the precision
  set; a square root's result is never subnormal, so setting 53 bits
  around it makes `sqrt` correctly rounded on every x87.  For `sqrtl`
  the x87's own `fsqrt` at 64 bits is the IEEE operation of that
  format, correctly rounded in every mode, and replaces the software
  path (`lib/libm/arch/i387/e_sqrtl.S`).

A related x87 trait: loading a signaling NaN into an x87 register
quiets it.  A double or float signaling NaN passed or returned through
the x87 on i386 arrives quiet, so tests of signaling-NaN behaviour
must skip those cases there (and count what they skip).

## Rounding to odd

Some computations must go through a wider format: C23's narrowing
operations (`fadd(x, y)` adds two doubles and rounds once to float),
a conversion from binary128 to bfloat16 by way of float, a library that
evaluates in double and returns float.  Rounding to nearest in the
wide format and again in the narrow one is double rounding.

**Round to odd** is a rounding direction made for this: if the result
is exact, keep it; otherwise truncate (round toward zero) and set the
last bit to 1.  Its theorem: if the wide format has at least two more
bits than the narrow one, rounding to odd in the wide format and then
rounding in any IEEE direction to the narrow format gives the same
result as rounding the exact value once.

Why it works: the narrow format's rounding looks at the bits beyond its
precision, and specifically asks whether they are zero, exactly half,
or more or less than half.  Truncation preserves "more or less than
half" of the leading extra bits; the sticky 1 in the last wide bit
records that something nonzero was lost below, so an exact half can
never be faked (the last bit is 1, not 0) and a nonzero remainder can
never look like zero.  With at least two extra bits the half-way bit
and the sticky bit are distinct.

The example from above, rounded to odd at 64 bits first:

    exact      x = 1 + 2^-53 + 2^-64
    to odd:    truncate to 64 bits: 1 + 2^-53, inexact, so set bit 63:
               1 + 2^-53 + 2^-63
    to 53:     above the midpoint 1 + 2^-53: 1 + 2^-52               (correct)

No hardware offers the mode, but it is easy to emulate: compute in
round-toward-zero, test "inexact", and OR 1 into the last bit.
`lib/libm/src/s_narrow.c` builds all eighteen C23 narrowing
operations that way:

```c
feholdexcept(&env);
fesetround(FE_TOWARDZERO);
r = x + y;                          /* in double; truncated */
ex = fetestexcept(FE_INEXACT);
fesetenv(&env);                     /* back to the caller's mode */
if (ex)
	r = odd(r);                     /* set the last bit (on the bits) */
else
	r = x + y;                      /* exact: again, in the caller's mode */
return (float)r;                    /* the one real rounding */
```

Two details carry the correctness:

- An exact wide result is computed **again in the caller's mode**,
  because the round-toward-zero evaluation gets some exact results
  wrong for the caller: x − x is +0 there but −0 rounding downward,
  and an operation that divides by zero or is invalid must raise its
  flag in the caller's environment, which `fesetenv` just restored.
- The operands are `volatile`, so the compiler evaluates the operation
  twice as written instead of reusing the first, truncated result
  ([Compiler hazards](Compiler-hazards-in-numerical-code#volatile-forcing-an-operation-to-happen)).

The flags of the final conversion (inexact, underflow, overflow) are
the right ones: the conversion sees a value that rounds as the exact
one would.

On i386 the double operations run in the x87 at 64 bits and are stored
to double, so they are rounded twice, both times toward zero, which is
the same as once.

### fmaf in double, rounded to odd without changing the mode

A processor without a fused multiply-add instruction (and an amd64
program built for the baseline) gets `fmaf` from `lib/libm/src/s_fmaf.c`,
which computes in double.  The product of two floats is exact in
double (24 + 24 bits fit in 53); the sum `xy + z` is the one rounding
that can go wrong, because converting it to float rounds again.

In the directed modes the two roundings go the same way, and rounding
twice toward zero (or up, or down) is the same as rounding once, so the
double sum is returned as it is.  In round-to-nearest the sum is
rounded to odd after the fact, without switching the rounding mode:

1. If the rounded sum's last bit is already 1, it is what rounding to
   odd gives, whether the sum was exact or not: the exact value lies
   within half a unit of it, and truncating then setting the last bit
   lands on it from either side.
2. Otherwise the exact error of the sum is computed with Knuth's
   TwoSum (six operations; [Error-free transformations](Error-free-transformations#twosum)).
   If it is zero, the sum was exact and is kept.
3. If not, the result steps one unit to the neighbour on the side of
   the exact sum, which has its last bit set: that is the truncation
   with the sticky bit.

Two shortcuts look tempting and are wrong.  Testing exactness with
`result - xy == z` fails because that subtraction rounds too: when
`xy` lies just beside half a unit of `z`'s last place, the test holds
for an inexact sum.  And recognising the dangerous sums by the halfway
pattern of a normal float misses results that are subnormal floats:
they have fewer significant bits, so their halfway points sit higher
in the double's significand, and a value can be halfway for a
subnormal result while looking harmless for a normal one.  An odd
double is never halfway between two numbers of 51 significant bits
or fewer, so never between two floats, normal or subnormal, which is why rounding to odd settles both
cases at once.

`tests/lib/libm/t_fma.c` checks `fma` and `fmaf` in all four rounding
modes against a table computed exactly with rational arithmetic
(`gen_fma_cases.py`, `fma_cases.h`): random operands, near-total
cancellation, exact zeros, overflow, and sums just beside halfway,
half of them with subnormal results.

### A two-step conversion: binary128 to bfloat16

The same technique serves conversions that go through an intermediate
format.  libc's `__trunctfbf2` (x86_64, `lib/libc/softfloat3/tf.c`)
converts binary128 to bfloat16 in two steps on SoftFloat
([Software binary128](Software-binary128#libcs-helpers-on-softfloat)):
to binary32 **rounding to odd**, then to bfloat16 in the caller's
mode.  binary32 keeps 16 more significand bits than bfloat16, well over
the two the theorem needs, and the two formats share their exponent
range.

```c
enter();                                /* caller's mode, flags cleared */
mode = softfloat_roundingMode;
softfloat_roundingMode = softfloat_round_odd;
s = f128_to_f32(F(a));                  /* binary128 -> binary32, to odd */
softfloat_exceptionFlags &= ~softfloat_flag_underflow;
softfloat_roundingMode = mode;
r = f32_to_bf16(s);                     /* binary32 -> bfloat16, the real rounding */
leave();                                /* raise the flags in the FPU */
```

The line that clears "underflow" is the subtle part.  Near 2^-126, the
smallest normal number of both formats, the binary32 intermediate can
be **subnormal** and inexact, so the first step reports underflow.
But the final bfloat16 result may round up to 2^-126 itself, and on
x86_64, which detects tininess **after** rounding, a result that rounds
to the smallest normal is not tiny: the exact operation would raise no
underflow.  The first step's flag is therefore wrong for the whole
conversion and is dropped; the second step decides.  It can decide
correctly because rounding to odd keeps at least 22 significant bits of
the value there, more than the 8 bits of bfloat16's significand plus
the two that decide rounding, so the second step sees the same
tininess as the exact value would and raises underflow itself when
due.  The rule generalizes: in a two-step operation, the intermediate
step's inexact and underflow flags describe the intermediate, and only
the final step's describe the result.  The fault this prevents shows
only at a handful of arguments, and only against an exact reference
that computes the expected flags from the exact value, which is how the
conversion was tested.

## Source pointers

`lib/libm/src/x87_pc53.h`; `lib/libm/arch/i387/libm_dispatch.c`,
`x86_dispatch.h`, `e_sqrtl.S`; `lib/libm/src/s_c23pow.c` (`EXACT`);
`lib/libm/src/s_narrow.c`; `lib/libm/src/fpbits.h`;
`lib/libc/softfloat3/tf.c` (`__trunctfbf2`); `tests/lib/libm/t_binary128.c`;
`tests/lib/libm/t_narrow.c` with `narrow_cases.h` and
`gen_narrow_cases.py` (exact results at, above and below the narrow
midpoints); `tests/lib/libm/t_x87_tiers.c` (the three i386 builds agree,
and the x87 build's allowances are counted); `tests/lib/libm/t_fma.c`.

## Further reading

- Sylvie Boldo and Guillaume Melquiond, "Emulation of FMA and
  correctly rounded sums: proved algorithms using rounding to odd",
  *IEEE Transactions on Computers* 57(4), 2008: the theorem and its
  proof.
- Muller et al., *Handbook of Floating-Point Arithmetic*, section 3.2
  (double rounding) and the x87's precision control.
