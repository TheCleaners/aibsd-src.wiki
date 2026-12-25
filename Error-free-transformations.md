*Part C, chapter 11 (Userland foundations) · previous: [Rounding modes and exceptions](Rounding-modes-and-exceptions) · [contents](Home) · next: [Double rounding, and rounding to odd](Double-rounding-and-round-to-odd)*

# Error-free transformations and double-word arithmetic

A rounded operation loses information, but in binary floating point
the loss can often be recovered exactly: the rounding error of a sum
or a product is itself a floating-point number, and a few more
operations compute it.  Such a computation is an **error-free
transformation**: it turns a + b into s + t, or a × b into p + e, with
both sides equal as real numbers.  Carrying the pair instead of the
rounded result gives about twice the precision, **double-word
arithmetic**, which is how libm computes intermediate results more
accurately than the format it returns.

## Fast2Sum

If |a| ≥ |b| (more precisely, if the exponent of a is at least that of
b), three operations split a + b:

```c
s = a + b;      /* rounded sum */
z = s - a;      /* the part of b that made it into s: exact */
t = b - z;      /* the part that did not */
```

Why z is exact: s and a are close (s lies between a and a + 2b, and
on a's side of zero), so their difference is representable, and in
radix 2 this holds in every rounding mode.  Why t is the error: if
z = s − a exactly, then b − z = a + b − s, the rounding error of s.
That error is representable when s was **rounded to nearest**: it is
at most half an ulp of s and has no bits below those of a and b.  So
in round-to-nearest, s + t = a + b exactly.

In a directed mode the second half fails.  The error of a sum rounded
toward zero can be almost a whole ulp of s and keep the low bits of
both operands, more than one format holds.  An example in a 5-bit
format: a = −7936, b = 1/16, rounded toward zero s = −7680, and the
error a + b − s = −255.9375 needs 12 bits; t comes out rounded.  z is
still exact, s + t is still within a tiny relative error of a + b, so
an algorithm that only needs that bound keeps working; one that needs
t to be the exact error must run in round-to-nearest
([Directed rounding](Directed-rounding-in-composite-functions)).
Overflow aside, the same holds for TwoSum below.

Worked example in binary64, round-to-nearest:

    a = 1, b = 2^-60
    s = 1 + 2^-60 → 1           (2^-60 is far below half an ulp of 1)
    z = s - a     = 0
    t = b - z     = 2^-60       (s + t = 1 + 2^-60, nothing lost)

The swap that puts the larger magnitude first costs a comparison and
is what `two_sum()` in `lib/libm/src/s_c23pow.c` does before the
three operations.

## TwoSum

Knuth's TwoSum gets the same result without knowing which operand is
larger, in six operations and no branch:

```c
s  = a + b;
bv = s - a;             /* b's virtual value in s */
av = s - bv;            /* a's virtual value in s */
t  = (a - av) + (b - bv);
```

In round-to-nearest, s + t = a + b exactly, for any a and b (barring
overflow).  Branch-free code is faster where branches mispredict and
is easy to vectorize; Fast2Sum with a comparison is cheaper otherwise.

## The product: Dekker's TwoProduct

The exact product of two p-bit significands has at most 2p bits, so
a × b = p + e with p the rounded product and e the rest, which fits in
p bits.  With a fused multiply-add, which rounds a × b + c once, the
rest is one instruction:

```c
p = a * b;
e = fma(a, b, -p);      /* a*b - p, computed exactly, rounded once:
                           and it is representable, so exact */
```

Unlike the sum's error, the product's error is representable in every
rounding mode (barring underflow): the exact product's low p bits are
the error rounding toward zero, and their complement to the next ulp
the error rounding away, both p-bit numbers.  Example:

    a = 1 + 2^-30
    a*a = 1 + 2^-29 + 2^-60
    p   = 1 + 2^-29             (0x1.00000008p+0)
    e   = 2^-60                 (0x1p-60)

Without an fma, Dekker's original algorithm splits each operand into
two halves of about p/2 bits (Veltkamp's splitting: multiply by
2^⌈p/2⌉ + 1 and subtract), so that the four partial products are
exact, and sums them in order; seventeen operations, and valid in
round-to-nearest only.  libm uses `fma()` wherever the target has one
in hardware and builds variants for x86-64-v3 where the baseline does
not ([Compiler hazards](Compiler-hazards-in-numerical-code#fused-multiply-add-contraction)).

An instruction called multiply-accumulate is not necessarily an fma.
32-bit arm's VFP `vmla` rounds the product and then the sum, two
roundings; only VFPv4's `vfma` rounds once.  On arm `fma` and `fmaf` are
therefore picked when the library is loaded: `vfma` where `AT_HWCAP`
has `HWCAP_VFPv4`, the software versions (`src/s_fma.c`, `s_fmaf.c`) on
older processors such as Cortex-A8 and A9
(`lib/libm/arch/arm/libm_dispatch.c`; the resolver's argument is the
word, see [The auxiliary vector](The-auxiliary-vector-and-CPU-features#32-bit-arm-the-aarch32-words)).
A two-rounding "fma" breaks every algorithm on this page, and with them
the functions built on it; `tests/lib/libm/t_fma.c` checks single
rounding in every mode.

## Double-word arithmetic

A **double-word** number is an unevaluated sum h + l with |l| at most
half an ulp of h: about 2p bits of precision in two floating-point
numbers.  Its operations are built from the transformations above.
The multiplication in `lib/libm/src/s_c23pow.c`:

```c
/* (*h + *l) *= (bh + bl), *h being the rounded sum */
static void
dw_mul(long double *h, long double *l, long double bh, long double bl)
{
	long double p = *h * bh;
	long double e = fmal(*h, bh, -p) + (*h * bl + *l * bh);

	*h = p + e;
	*l = e - (*h - p);
}
```

The product of the heads is split exactly (TwoProduct); the cross
terms *h* × *bl* and *l* × *bh* are small enough that their rounding
errors fall below the result's precision; the low-by-low product is
dropped altogether.  The last two lines are Fast2Sum, renormalizing
so that the new *l* is again below half an ulp of *h*.

### Binary powering with the exponent kept apart

`pownl(x, n)` computes x^n for any `long long` n, rounding once.  It
uses binary powering, squaring the base and multiplying it into the
result at each set bit of n, in double-word arithmetic.  The relative
error of a squaring doubles with each squaring that follows, so after
the 63 steps a 64-bit n can take the error is about 2^-2p × |n|, still
far below an ulp of the result.

Intermediate powers can leave the format though the result does
not: for x = 2, n = −16400 the loop computes 2^16400, beyond the
largest binary128 or x87 value, before the reciprocal brings it to
2^-16400, a subnormal in range.  So the exponent is kept apart, as an
integer, and the significand normalized after each step:

```c
/* h + l = m 2^e, 1/2 <= |m| < 1 */
static void
dw_norm(long double *h, long double *l, long long *e)
{
	int k;

	*h = frexpl(*h, &k);    /* exact: only the exponent changes */
	*l = ldexpl(*l, -k);    /* exact unless l underflows, which only
	                           loses bits far below h's precision */
	*e += k;
}
```

The final `ldexpl(r, ye)` applies the accumulated exponent once, and
that is where the one rounding of the result happens, subnormal
results included.  For n < 0 the reciprocal of the double-word
result is taken with one Newton correction (`q = 1/yh`, then
`fmal(q, fmal(-q, yh, 1) - q * yl, q)`) before the scaling.

The same file shows the other common use: an exact split of 1 + x
into `hi + lo` with `two_sum(1.0, x, &lo)`, after which hi^n is
corrected by (1 + lo/hi)^n (`compoundn`), and n × log1p(d) formed in
two doubles with n itself split exactly (`log1p_n`).

## A trap: macros whose outputs alias their inputs

Error-free transformations are often written as macros:

```c
#define TWO_SUM(s, t, a, b) do {        \
	double z_;                          \
	(s) = (a) + (b);                    \
	z_ = (s) - (a);                     \
	(t) = (b) - z_;                     \
} while (0)

TWO_SUM(h, l, h, x);    /* h += x, keeping the error: WRONG */
```

With `s` and `a` the same variable, the second line reads the new
`h`, z is 0, and t is all of x: the "error term" duplicates the
addend.  The result is off by up to the whole of x, not by an ulp, and
it can pass casual tests whose x is small.  A macro over lvalues must
read all its inputs into temporaries before writing an output, or be
a function that takes values and returns the pair, as `two_sum()` in
`s_c23pow.c` does; then aliasing cannot happen.

## On i386: exact only at 53 bits

All of this assumes each operation rounds once to the format.  On
i386 without SSE2 arithmetic, double operations round twice, first to
the x87's 64 bits, and none of the transformations is exact
([Double rounding](Double-rounding-and-round-to-odd)).  The exact steps
then run with the x87 precision set to 53 bits: `s_c23pow.c` wraps
them in `EXACT()`, which is `X87_PC53()` there and nothing elsewhere.

## Source pointers

`lib/libm/src/s_c23pow.c` (`two_sum`, `two_suml`, `log1p_n`, `pow1p`,
`one_plus`, `dw_mul`, `dw_norm`, `pownl_rn`); `lib/libm/src/s_fma.c`
(the software fma, built on these transformations);
`external/mit/core-math/dist` (the correctly rounded functions, which
use double-word and triple-word arithmetic throughout);
`tests/lib/libm/t_ulp.c` with `ulp_cases.h` (the pown and compoundn
cases with huge n).

## Further reading

- T. J. Dekker, "A floating-point technique for extending the
  available precision", *Numerische Mathematik* 18 (1971): Fast2Sum,
  the splitting and the exact product.
- Donald E. Knuth, *The Art of Computer Programming*, vol. 2,
  *Seminumerical Algorithms*, section 4.2.2: TwoSum.
- Muller et al., *Handbook of Floating-Point Arithmetic*, chapters 4
  and 14: the conditions under which each transformation is exact,
  directed modes included, and double-word arithmetic with its error
  bounds.
