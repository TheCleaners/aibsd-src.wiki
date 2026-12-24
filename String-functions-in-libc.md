*Part C, chapter 16 (Userland foundations) · previous: [Testing numerical code](Testing-numerical-code) · [contents](Home) · next: [Regular expressions in libc](Regular-expressions-in-libc)*

# String functions in libc

`strlen`, `strcpy`, `memchr` and the rest of `<string.h>` are the most
called functions in a C program, and the fast versions do not work a
byte at a time: they read 8 or 16 bytes per step.  Doing that inside
the contract of a C function takes some care, because a string's
length is not known in advance and the bytes beyond it may belong to
someone else.  This chapter covers how the fast versions stay within
the rules, the rules a caller must keep, and how the tests check both.

## Reading past the end without faulting

A function that looks for the NUL byte cannot know where the string
ends before it reads it.  Reading 16 bytes at a time means reading up
to 15 bytes past the end, and possibly before the start too.  This is
safe under one condition: **every wide read is aligned to its own
size**.  Pages are a multiple of 16 bytes, so an aligned 16-byte block
lies entirely within one page; if the block holds even one byte of the
string, the whole block is mapped and readable.  The extra bytes are
read, never used, and never written.

The SSE2 `strlen` on amd64 shows the pattern
(`lib/libc/arch/x86_64/string/simd/strlen.S`):

1. Round the pointer down to 16 bytes and compare that whole block
   against zero (`pcmpeqb`), giving a 16-bit mask of NUL positions
   (`pmovmskb`).
2. Shift the mask right by the misalignment, which drops the matches
   in the bytes before the string.
3. Then loop over aligned blocks, two per iteration, until a mask is
   nonzero; the lowest set bit (`tzcnt`) is the NUL's position.

The same holds for the 8-byte integer versions, which test a word for
a zero byte with `(x - 0x0101...01) & ~x & 0x8080...80`.  Memory
checkers that track every byte (Valgrind, AddressSanitizer) replace the
string functions with their own, so that these reads are not reported.

## amd64: the SSE2 versions (aiBSD)

libc on amd64 takes FreeBSD's string functions, unmodified, from
`lib/libc/arch/x86_64/string/simd/`: `memccpy`, `memchr`, `memcmp` and
`bcmp`, `memrchr`, `stpcpy`, `stpncpy`, `strcat`, `strchrnul`,
`strcmp`, `strcspn`, `strlcpy`, `strlen`, `strncmp`, `strrchr` and
`strspn`.  `strchr`, `strcpy`, `strlcat`, `strncat`, `strncpy` and
`strnlen` are small C functions on top of them (`strcpy_simd.c` calls
`__stpcpy` and returns the destination).

Each FreeBSD file holds several versions of its function: *scalar*
(integer registers), *baseline* (SSE2) and sometimes *x86_64_v2*
(SSE4.2); FreeBSD picks one when the program starts.  Every amd64
processor has SSE2, so `amd64_archlevel.h` assembles the baseline
version under the function's own name and leaves the others out.
`strspn` and `strcspn` have no SSE2 version: they get the SSE4.2 one
when libc is built for a level that has it (`X86_64_LEVEL`,
[Building](Building#the-x86-64-level-of-the-userland)), the scalar one
otherwise.  Names only libc uses (`__stpcpy`, `__memchr`, ...) are
hidden.

**Two users keep the integer versions**:

- the kernel, which does not use the vector registers at all;
- the dynamic linker.  The first call of a function in a shared library
  goes through it while the registers still hold the call's
  arguments, floating-point ones in the vector registers, and its entry
  code saves only the integer registers.  A string function that used
  `xmm` registers there would destroy the arguments, so
  `libexec/ld.elf_so/arch/x86_64/Makefile.inc` links the integer
  `strchr`, `strcmp`, `strcpy`, `strlen`, `strncmp`, `strrchr`,
  `memcmp` and `strlcpy` into it, and the linker is compiled with
  `-mno-sse`.  `tests/libexec/ld.elf_so/t_lazy_args.c` calls a library
  function with six integer and eight double arguments for the first
  time and checks they all arrive
  ([The dynamic linker](The-dynamic-linker)).

## Rules for callers

**Source and destination of a copy must not overlap.**  `strcpy`,
`strncpy`, `strcat`, `stpcpy`, `strlcpy`, `memcpy` and the others are
declared with `restrict` pointers: an overlapping copy has always been
undefined.  A byte-at-a-time copy happened to move a string to the left
within its own buffer correctly; a copy that reads 16 bytes ahead and
stores in blocks does not, and the moved string comes out with bytes
lost or repeated.  To move a string within a buffer, use memmove(3)
with the length plus one:

```c
memmove(p, p + k, strlen(p + k) + 1);	/* not strcpy(p, p + k) */
```

The tree follows this rule (getfsspecname(3), getnetpath(3), dump,
ipf's expression parser, among others).

**A size argument may be any `size_t`**, including `SIZE_MAX` and
other values too large to add to the address: `strncmp(a, b,
SIZE_MAX)` means "no limit" and must compare like `strcmp`.

## Rules for implementations

The 32-bit ARM versions (`common/lib/libc/arch/arm/string/`) show two
rules every fast version must keep:

1. **`start + size` can wrap.**  A function that computes the end of a
   bounded area as `p + n` gets an address below `p` when `n` is huge.
   It must check for the carry and treat such a size as unlimited
   (`adds ip, r0, r2` then `mvncs ip, #0` sets the end to the top of
   the address space).  Otherwise `strncmp` stops after one character,
   `strnlen` returns `n`, and `strncat`, `strlcpy`, `strlcat` stop early.
2. **Never write bytes outside the object, not even their old value.**
   A copy that reads the last word of the source, merges in the bytes
   after the string as they were, and stores the whole word writes
   memory that may belong to another variable, perhaps one another
   thread is changing at that moment: its store is lost.  The end of a
   string is stored a byte at a time.  Reading beyond the object is
   allowed under the alignment rule above; writing never is.

## The tests

`tests/lib/libc/string/t_string_random.c` compares every string
function with a simple byte-at-a-time model:

- **Random lengths, alignments and contents**, with strings drawn from
  few or many distinct characters, so that searches find matches early,
  late, or never.
- **Guard pages**: the strings live in two read-write pages between two
  `PROT_NONE` pages, placed at the very end, near the start, or across
  the boundary, so a read beyond the allowed block faults.
- **Copies leave the surroundings alone**: the destination area and the
  model are compared everywhere, not only within the result.
- **Huge sizes**: sizes near `SIZE_MAX` for the bounded functions.
- **The neighbour byte**: another thread keeps storing a counter into
  the byte after a five-byte destination while `strcpy`, `strncpy`,
  `strlcpy`, `stpcpy` and `memcpy` copy into it a million times; a
  copy that writes the byte back loses one of the thread's stores,
  which the thread notices.  The case needs two CPUs.

## Source pointers

- `lib/libc/arch/x86_64/string/Makefile.inc`,
  `simd/amd64_archlevel.h`, `simd/*.S`, `*_simd.c`
- `common/lib/libc/arch/x86_64/string/` (integer versions: kernel and
  dynamic linker)
- `common/lib/libc/arch/arm/string/`
- `libexec/ld.elf_so/arch/x86_64/Makefile.inc`
- `tests/lib/libc/string/t_string_random.c`,
  `tests/libexec/ld.elf_so/t_lazy_args.c`
- string(3), memmove(3)
