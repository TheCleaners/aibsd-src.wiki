*Part C, chapter 17 (Userland foundations) · previous: [Regular expressions in libc](Regular-expressions-in-libc) · [contents](Home) · next: [Name and address lookup](Name-and-address-lookup)*

# Headers and the standards modes

A system header serves several audiences at once: a program written for
the whole system, which wants every extension, and a program written to
a standard, which must be able to use any name the standard leaves to it.
Which audience is asking is said by the **feature-test macros**, and
the header must answer each one exactly: everything the standard
promises, and nothing the program might itself define.  This chapter
covers how base's headers do that and how the tree checks it.

## Feature-test macros and the default view

`<sys/featuretest.h>` reads the macros a program defines before its
first include:

- `_POSIX_C_SOURCE=202405L` asks for POSIX.1-2024 and nothing more;
  `_XOPEN_SOURCE=800` adds the XSI option.
- A compiler in strict ISO mode (`-std=c17`, `-std=c23`) with no other
  macro gives the ISO C names only.
- `_NETBSD_SOURCE` asks for everything.  If none of the "major"
  feature-test macros is defined, `_NETBSD_SOURCE` is assumed: base's
  own code, and any program that does not ask, sees the full system.

A header then guards each name with the condition under which it is
visible.  A standard name appears in every mode that defines it; an
extension appears only under `_NETBSD_SOURCE`.  A name that is
reserved to the implementation (a leading underscore and a capital
letter, or two underscores) may appear in any mode, which is what the
headers use for their own internal names.

The cost of getting this wrong is asymmetric: a missing standard name
breaks a portable program's build at once, but a visible extension
breaks it only when the program happens to use that name itself, often
long after, on someone else's system.

## XSI names stay out of the POSIX mode

POSIX.1-2024 keeps several families of names in the XSI option even
where it extends them, and a strict POSIX build must not see them:

- the `<math.h>` constants (`M_PI`, `M_E` and the rest, the new
  `M_EGAMMA`, `M_PHI`, `M_SQRT3`, `M_SQRT1_3` and `M_1_SQRTPI`, and
  the `long double` form of every one, `M_PIl` and so on);
- `FTW_XDEV` in `<ftw.h>`;
- `O_RDWR` and `O_NOCTTY` as made visible by `<stdlib.h>` (for
  `posix_openpt`).

They are visible under `_XOPEN_SOURCE` and in the default
`_NETBSD_SOURCE` view, not under `_POSIX_C_SOURCE=202405L` alone.
`DT_TMO` in `<dirent.h>` belongs to typed memory objects, which are not
provided, so it appears only in the `_NETBSD_SOURCE` view.
`tests/include/t_posix2024_visible.c` checks each name both ways:
visible in X/Open mode, hidden in POSIX mode.

The `double` constants are written as `((double)2.718...)`.  Where
`FLT_EVAL_METHOD` is 2 (i386 with the x87), a bare decimal constant is
evaluated in `long double`, and POSIX asks for the `M_*` constants to
have type `double`, so the cast drops the excess precision; the `M_*l`
forms carry the extended precision for code that wants it.  The digits
are enough for binary128 and round correctly in every `long double`
format.

Not every inherited header is narrowed this way yet: in strict POSIX
mode, XSI-only headers and names (`<syslog.h>`, the System V IPC
headers, `<utmpx.h>`, `<fmtmsg.h>`, `<ndbm.h>`, `<search.h>` and
others) are still visible.  [todo: narrow them, with a check that
names of options not claimed stay hidden, as part of the GCC 16 header
work ([plan](Plan-Toolchain-and-C-library)).]

## Limits that vary by file system

POSIX leaves a pathname variable out of `<limits.h>` when its value
varies with the file it applies to; a portable program asks
`pathconf(_PC_NAME_MAX)` or `pathconf(_PC_LINK_MAX)` for the file at
hand.  `NAME_MAX` and `LINK_MAX` vary between file systems here, so
`sys/sys/syslimits.h` defines them only in the `_NETBSD_SOURCE` view;
strict POSIX and X/Open builds do not see them.  As extensions they
keep their meaning: `NAME_MAX` (511) bounds a buffer that holds any
file name, while FFS, ext2fs, tmpfs, msdosfs and the other common file
systems take 255 bytes or fewer, and `LINK_MAX` (32767) is the limit of
FFS and tmpfs, which UDF exceeds.  The minimums `_POSIX_NAME_MAX` and
`_XOPEN_NAME_MAX` stay visible.  `tests/include/t_posix2024_hidden.c`
checks that neither name leaks into a strict build.

## Hiding a member without changing the layout

Some extensions are not names of their own but members of a standard
structure, and hiding them must not change the structure.
`struct utmpx` (`include/utmpx.h`) is the example: its `ut_ss` member,
the address an entry was made from, is a NetBSD extension of type
`struct sockaddr_storage`.  A strict `<utmpx.h>` may not declare the
tag `sockaddr_storage`: POSIX lets `<utmpx.h>` make visible only its own
names, and a strict program may use that tag for something else.  Yet
the structure's size and member offsets are ABI, shared with every
binary that reads the utmpx files or links against the library.

The header resolves it by giving the strict modes a member with the
same storage under a reserved name:

```c
#if defined(_NETBSD_SOURCE)
	struct sockaddr_storage ut_ss;
#else
	union {
		__int64_t __ut_ss_align;
		char __ut_ss_data[128];
	} __ut_ss;
#endif
```

The union has the size of `struct sockaddr_storage` (128 bytes) and its
alignment: both take it from a `__int64_t` member (`__ss_align` in
`sys/sys/_sockaddr_storage.h`), so every
member after it lands at the same offset in both views; the strict
build also includes only the internal headers it needs
(`<machine/int_types.h>`, `<sys/_timeval.h>`) instead of
`<sys/socket.h>`.

A layout that must agree across modes is proved by compiling it in
both and comparing.  `tests/include/t_utmpx_layout.c` is built in the
default view; `tests/include/h_utmpx_strict.c`, linked into the same
program, is compiled `-std=c17 -D_XOPEN_SOURCE=800` and returns the
strict view's `sizeof`, `_Alignof` and the offsets of the hidden member
and of the members after it.  The test compares the two.  The rule
generalises: **hiding an extension member must keep the layout, and a
test that compiles the structure under each feature-test mode and
compares sizes, alignment and offsets is what shows it does.**  Using the
same member type, rather than an explicit alignment, keeps the two
equal on every port: on i386, where a 64-bit integer is 4-byte aligned
inside a structure, both are 4-byte aligned.

## The header name tests

`tests/include/names` checks every header against the standards' lists
of names, in three strict modes:

| Mode | Flags |
|---|---|
| `posix2024` | `-std=c17 -D_POSIX_C_SOURCE=202405L` |
| `xopen800` | `-std=c17 -D_XOPEN_SOURCE=800` |
| `c23` | `-std=c23` |

The inputs, extracted from POSIX.1-2024 and C23:

- `names.list`: every name a header must provide (functions, macros,
  constants, limits, types, structure tags and members, the `PRI`/`SCN`
  family), each with the **option codes** the standard marks it with.
  Each required name becomes a compile-time check in
  `<mode>_<header>.c`, one file per header so that a name counts only
  when its own header provides it.
- `names.protos`: the function declarations; each check assigns the
  function to a pointer of the standard's type, so an incompatible
  prototype fails.
- `names.hidden`: names a header declares only as an extension, which
  the strict modes must hide.  Each check compiles only if the name is
  absent: `#ifdef` and `#error` for a macro, a conflicting `static int`
  for an identifier, and for a tag a `typedef` that uses it with the
  other keyword (`typedef union sockaddr_storage *h;`), which is an
  error exactly when the header has declared `struct sockaddr_storage`.
- `names.exceptions`: names left out, one per line with a status and a
  reason: **allowed** (the standard lets the system omit or hide it),
  **out** (an option or annex not provided, such as decimal floating
  point or Annex K) or **open** (a gap still to close; the fix removes
  the line).

`gen_names.py` writes the test sources and `names.mk` from these files.
**Which names a mode requires.**  POSIX marks optional names by
shading and a margin code (`XSI`, `TPS`, `SHM`, ...).  The shading
does not only sit next to single names: a whole header page can be
shaded in its SYNOPSIS (the XSI-only headers such as `<syslog.h>`,
`<sys/shm.h>` and `<utmpx.h>`, or `<mqueue.h>` and `<spawn.h>`), a
shaded run can cover a table or a block of constants (the `<math.h>`
`M_*` constants), shading can start inside a definition after its term,
and a margin can name alternatives (`[PS|TPS]`, `[XSI|SIO]`).  The list
follows the option start and end marks through every element of each
page, so each name carries all of them, as groups of alternatives.  A
name is required in a mode only when **every group** is met:

- `XSI` is met in the `xopen800` mode and not in `posix2024`;
- any other option is met when its `<unistd.h>` macro is 0 or greater
  (`_POSIX_SHARED_MEMORY_OBJECTS` for `SHM`, and so on): a macro of 0
  says the names are present and support is decided at run time
  ([sysconf](Numbered-ABI-spaces#sysconf-and-pathconf-names)), so they
  must compile;
- `CX`, `OB` and `OH` are part of the base and always met.

The generator reads the macros from `<unistd.h>` itself, so claiming an
option there makes its names required without touching the list.  A
name whose option is not claimed is not checked, and needs no
exception line.

Like the other generators in the tree it runs when its inputs change,
never from the build
([Importing upstream projects](Importing-upstream-projects)), and fails
on an exception that no longer matches a name, so the exception list
cannot rot.  With `--probe "CC --sysroot=..."` it compiles every
excepted name that is not **allowed** once more in its mode and reports
those that now compile, so their lines can go.  A missing name, or an
extension that shows, breaks the build of the tests, so the check runs
whenever the tests are built, not only when they are run.

Narrower header tests sit beside it: `t_c23_widths` and
`t_c23_widths_ns` for the C23 width macros
([plan](Plan-Toolchain-and-C-library)), `t_c23_float` for the C23
`<float.h>` macros ([Building](Building#c23-macros-missing-from-clangs-headers-aibsd)),
and `t_utmpx_layout` above.

## Source pointers

`sys/sys/featuretest.h`, `include/utmpx.h`,
`tests/include/t_utmpx_layout.c`, `tests/include/h_utmpx_strict.c`,
`tests/include/names/` (`gen_names.py`, `names.list`, `names.protos`,
`names.hidden`, `names.exceptions`), `tests/include/Makefile`.

## Further reading

- POSIX.1-2024, XSH 2.2, The Compilation Environment (the namespace
  rules and the reserved names per header).
- C23 (N3220), 7.1.3, Reserved identifiers.
