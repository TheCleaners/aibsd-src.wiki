# CTF: type data for DTrace

DTrace can name a kernel function's arguments by type, follow
pointers through structures and print them, because the kernel and its
modules carry *CTF* (Compact C Type Format): a small, symbol-indexed
summary of the C types in a binary.  This page explains what CTF holds,
how the build produces it, where the time goes, and the limits of its
formats.

## What CTF holds

A CTF *container* is one ELF section, `.SUNW_ctf`, holding:

- a **type table**: integers and floats with their encodings, pointers,
  arrays, functions, structs and unions with member names and bit
  offsets, enums with their values, typedefs, and `const`/`volatile`
  qualifiers, each referring to others by *type ID*;
- a **data-object section**: the type of each data symbol, in symbol
  table order;
- a **function section**: the return and argument types of each
  function symbol, in symbol table order;
- a **string table** and **labels**.

Only C types are representable; there are no line numbers, scopes,
locals or inline instances.  That is why CTF is a few percent of the
size of the DWARF it comes from and can stay in shipped binaries, where
DWARF is stripped.

A container may name a **parent**.  Type IDs in the lower half of the
ID space then refer to the parent and IDs in the upper half to the
child.  A module's container is a child of the kernel's: types the
kernel already has are not repeated, which keeps modules small and
makes `struct proc` in a module the same type as in the kernel.

The kernel reads containers with its own small reader in the DTrace
modules (types for `fbt` probe arguments); userland uses `libctf`
(`external/cddl/osnet/lib/libctf`), which `libdtrace` links against.

## How the build produces it

With `MKCTF=yes` (the default where DTrace works: aarch64, earm,
i386, x86_64; `share/mk/bsd.own.mk`) the build compiles
with `-g` and adds two steps:

1. **`ctfconvert`**, after each object is compiled, reads the object's
   DWARF and writes its types as a CTF container into the object
   (`CTFCONVERT_RUN` in `share/mk/sys.mk`; the kernel's rules are in
   `sys/conf/Makefile.kern.inc`).
2. **`ctfmerge`**, after linking, combines the containers of all the
   objects into one for the program, library, module or kernel, and
   gives every type, data object and function a single type ID.

Both are host tools (`tools/ctfconvert`, `tools/ctfmerge`, with
`tools/libctf`), built from `external/cddl/osnet/dist/tools/ctf`.

Merging is the expensive step.  Every object carries its own copy of
every header type it uses: hundreds of objects that include the same
DRM headers each bring the same thousands of structs.  The merge must
decide, type by type, which are the same, and structs refer to each
other in cycles, so equality is a graph question, not a comparison of
names.  The cost grows with objects × types per object.  For a typical
module this takes seconds; for a driver of several hundred objects
with large shared headers it grows to hours (see the
[Backlog](Backlog), build tooling), and such a module is built with
`MKCTF=no` until the merge is faster.

## Formats and their limits

The format has a version byte in its header.  The fields that limit
size are a type's ID, and its *vlen*: the number of members, enumerators
or arguments.

| Version | Type IDs | Members per struct/enum, arguments | Used by |
|---|---|---|---|
| 2 | 16 bits (32767 per container, parent and child halves) | 1023 | Solaris, illumos |
| 3 | 32 bits | 2^25 − 1 | FreeBSD (2022), NetBSD |

A large kernel can have more types than version 2 can number, and
amdgpu has register structs with more than 1023 members, so NetBSD's
tools write version 3; readers accept both.  `libctf` hides
the difference behind per-version operations (`ctf_fileops` in
`ctf_impl.h`: `LCTF_INFO_KIND`, `LCTF_INFO_VLEN`, `LCTF_TYPE_TO_INDEX`
and friends); code that decodes raw type records must use these
macros, never the version-2 `CTF_INFO_*` ones.

**Producers.**  Three lines of tools exist:

- the original Solaris `ctfconvert`/`ctfmerge`, which NetBSD and
  FreeBSD carry (with version 3 added);
- illumos's rewrite, built on `libctf`'s container-building API:
  conversion is per compilation unit and threaded, each unit's types
  are deduplicated as they are converted, and merging runs as a
  parallel tree of pairwise merges.  It writes version 2;
- GCC's `-gctf`, which emits CTF directly, with GNU `ld` merging and
  deduplicating at link time.  GNU's CTF descends from the same format
  but has diverged from it, and DTrace's readers do not read it.
  Clang emits no CTF.

## Reading DWARF: one rule worth knowing

Two libraries implement the "libdwarf" API: the original one, and
elftoolchain's BSD-licensed reimplementation, which NetBSD uses.
Programs written against one can rely on behaviour the other lacks.
The API has a notion of a *current compilation unit*, set by
`dwarf_next_cu_header()`.  It is meant only for asking for a unit's
first DIE (`dwarf_siblingof(dbg, NULL, ...)`).  A DIE already in hand
belongs to its own unit, and its siblings and children must be found
there, whatever unit the iteration has since reached.  Converters that
first walk all unit headers and then convert DIEs (possibly on several
threads) depend on this; aiBSD's elftoolchain follows it
(`dwarf_siblingof_b` in `libdwarf/dwarf_die.c`).

## Try it

- `ctfdump -t /netbsd | head` lists the kernel's types (`ctfdump(1)`);
  `ctfdump -h` on a module shows its header, version and parent.
- `dtrace -n 'fbt::uvm_fault:entry { print(*args[0]); }'` prints a
  structure through CTF.
- `objdump -h` on an object after `ctfconvert` shows the `.SUNW_ctf`
  section.

## Source pointers

`external/cddl/osnet/dist/common/ctf/` (the library core:
`ctf_open.c`, `ctf_types.c`, `ctf_create.c`, `ctf_impl.h`),
`external/cddl/osnet/dist/lib/libctf/common/`,
`external/cddl/osnet/dist/tools/ctf/cvt/` (`ctfconvert.c`,
`ctfmerge.c`, `dwarf.c`, `merge.c`),
`external/cddl/osnet/dist/uts/common/sys/ctf.h` (the format),
`tools/ctfconvert`, `tools/ctfmerge`, `tools/libctf`,
`share/mk/sys.mk` (`CTFCONVERT_RUN`), `sys/conf/Makefile.kern.inc`;
`ctf(5)`.
