*Part B10, chapter 3 (The kernel: observability and debugging) · previous: [Exporting state and events](Exporting-state-and-events) · [contents](Home) · next: [Locales in libc](Locales-in-libc)*

# CTF: type data for DTrace

DTrace can name a kernel function's arguments by type, follow
pointers through structures and print them, because the kernel and its
modules carry *CTF* (Compact C Type Format): a small, symbol-indexed
summary of the C types in a binary.  This page explains what CTF holds,
how the build produces it, how the merge step works and why it is built
the way it is, how the kernel reads CTF, and the limits of its formats.

## What CTF holds

A CTF *container* is one ELF section, `.SUNW_ctf`, holding:

- a **type table**: integers and floats with their encodings, pointers,
  arrays, functions, structs and unions with member names and bit
  offsets, enums with their values, typedefs, and `const`/`volatile`
  qualifiers, each referring to others by *type ID*;
- a **data-object section**: the type ID of each data symbol, in symbol
  table order;
- a **function section**: for each function symbol, in symbol table
  order, an info word (kind and argument count) followed by the return
  type and argument types;
- a **string table** and **labels**.

The object and function sections have no symbol names: entry *n*
belongs to the *n*-th data (or function) symbol of the file's symbol
table.  CTF is therefore only meaningful together with the exact symbol
table it was made for, which is why the merge runs on the linked file,
and why a reader must see the symbols in their original order (see
[How the kernel reads it](#how-the-kernel-reads-it)).

Only C types are representable; there are no line numbers, scopes,
locals or inline instances.  That is why CTF is a few percent of the
size of the DWARF it comes from and can stay in shipped binaries, where
DWARF is stripped.

The format lets a container name a **parent**: type IDs in the lower
half of the ID space then refer to the parent and IDs in the upper half
to the child, so a child need not repeat the parent's types
(`ctfmerge -d`).  NetBSD's build does not use this: the kernel and each
module are merged on their own, so every `.kmod` carries all the types
it uses, and the kernel's reader decodes each container alone.

## The tools and where they come from

Three programs and one library do the work:

| Program | Does |
|---|---|
| `ctfconvert` | reads one object's DWARF and adds its types as a CTF container |
| `ctfmerge` | combines the containers of many objects into one for the linked file |
| `ctfdump` | prints a container (`ctfdump(1)`) |
| `libctf` | reads, builds and writes containers; the tools are thin front ends to it |

They come from illumos's rewrite of the Solaris CTF tools, imported in
`external/cddl/illumos-ctf`:

- `dist/` — a pristine subset of illumos-gate (CDDL): the library core
  (`common/ctf`), the tools' library (`lib/libctf/common`: DWARF
  conversion, merge, ELF writing), its work queues (`lib/mergeq`), the
  commands (`cmd/ctf*`), `<sys/ctf.h>`, manual pages and tests.  Local
  changes are made in place, each as its own commit, and read as
  ordinary code; `git log -- dist` and `README.aibsd` say which they
  are ([Local changes to imported code](Working-with-upstreams#local-changes-to-imported-code)).
- `aibsd/` — aiBSD's own code (BSD-2-Clause): the BTF-based merge
  (`ctf_btfmerge.c`, [below](#the-merge)) and `ctfmerge(1)`, which
  illumos has no page for.
- `aibsd/compat/` — the Solaris headers and names the illumos sources
  expect (`<thread.h>` and `<synch.h>` on POSIX threads,
  `<sys/debug.h>`, `strtonum()` and others).  `illumos_compat.h` is
  forced ahead of every illumos source with `-include`.  The same layer
  serves NetBSD and the build hosts (Linux, macOS).
- `README.aibsd` — what was imported, licences, the local changes and
  the command-line contract.

The merge also uses libbpf's BTF code, imported in
`external/bsd/libbpf` (dual-licensed LGPL-2.1 OR BSD-2-Clause, used
under BSD-2-Clause): only `btf.c` and the few files it needs.  libbpf's
Linux UAPI headers are GPL and are not imported; `compat/` supplies the
BTF format definitions and declarations the BTF code uses, and stubs
for the parts that talk to a Linux kernel (loading BTF into a kernel
fails with `ENOSYS`).

**One source list, two builds.**  `illumos-ctf/Makefile.ctf` lists the
library's sources (illumos's and libbpf's, each set with its own
preprocessor flags) and the directories they live in.  Both builds
include it:

- for the host: `tools/libctf` (a host library), and
  `tools/ctfconvert`, `tools/ctfmerge`, `tools/ctfdump` (via
  `tools/Makefile.ctftools`, linking the host `libctf`, `libdwarf` and
  `libelf` from elftoolchain), installed as
  `${TOOLDIR}/bin/<prefix>ctfconvert` and so on;
- for the target: `illumos-ctf/lib/libctf` and
  `illumos-ctf/usr.bin/ctf*`, installed in `/usr/bin`.

The target `libctf` is private (`LIBISPRIVATE`): `libdtrace` still
links the older `libctf` in `external/cddl/osnet/lib/libctf`, built
from osnet's `dist/` ([Backlog](Backlog#build-tooling)).  Both read the
same format, version 2 and 3.

## How the build produces it

With `MKCTF=yes` (the default where DTrace works: aarch64, earm,
i386, x86_64; `share/mk/bsd.own.mk`) `CTFCONVERT` and `CTFMERGE` are
set to the tools, and the build adds two steps:

1. **Convert each object** after compiling it.
   - Userland and kernel modules (the suffix rules in `sys.mk`,
     `bsd.sys.mk`, `bsd.lib.mk`): the compile writes `x.o.o`, then
     `CTFCONVERT_RUN` (`share/mk/sys.mk`) runs
     `ctfconvert $CTFFLAGS -o x.o x.o.o` and removes `x.o.o`.
     `ctfconvert -o` therefore always writes its output, a plain copy
     when there is nothing to convert.
   - The kernel: `ctfconvert` rewrites the object in place
     (`COMPILE_CTFCONVERT` in `sys/conf/Makefile.kern.inc`).
   In both cases a failure leaves no `x.o`, so `make` builds it again
   rather than linking an object without CTF.
2. **Merge after linking**: `ctfmerge $CTFMFLAGS -o <file> <objects>`
   for a program (`bsd.prog.mk`), for each `.kmod`
   (`bsd.kmodule.mk`, over `${OBJS}`) and for the kernel
   (`SYSTEM_CTFMERGE`, over `${SYSTEM_OBJ} ${EXTRA_OBJ} vers.o`).  The
   merged container is written into the linked file, and each of its
   function and data symbols gets the type of the symbol it came from.

`ctfconvert` decides whether an object came from C by its `STT_FILE`
symbols (a `.c` name).  Without `-g` it removes the `.debug*` sections
once their types are in CTF, as NetBSD's and FreeBSD's tools always
have; `ctfmerge -g` likewise keeps or removes the linked file's DWARF.

### Strict where `-g` is guaranteed

Two flags decide whether a missing conversion is an error:

- `-i`: an object not built from C (assembly) gets no CTF, silently;
- `-m`: an object built from C that has no DWARF (compiled without
  `-g`) gets no CTF, silently.

| Where | `CTFFLAGS` | `CTFMFLAGS` | Effect |
|---|---|---|---|
| Userland (`share/mk/sys.mk`) | `-g -i -m -L VERSION` | `-t -g -m -L VERSION` | lenient: most of userland is built without `-g`, so a C object without DWARF gets no CTF |
| Kernel modules (`share/mk/bsd.kmodule.mk`) | `-i -L VERSION` (+`-g` with `MKDEBUG` or `-g` in `COPTS`) | `-t -L VERSION` (+`-g`) | strict: modules are always compiled with `-g`, so a C object without CTF fails the build |
| Kernel with `makeoptions DEBUG="-g"` (`sys/conf/Makefile.kern.inc`) | `-m` removed, `-g` added | `-m` removed | strict |
| Kernel without `DEBUG="-g"` | userland defaults | userland defaults | lenient |

The rule: wherever the build guarantees `-g`, type data must exist, so
a lost `-g` (a per-file `COPTS` override, a wrapper that drops flags)
shows up as a build failure instead of a silent hole in DTrace's view.
One case is not a hole and is accepted even when strict: a C file that
compiles to nothing (everything under `#ifdef`) has no DWARF even with
`-g`; when an object without DWARF defines no function or data object,
`ctfconvert` gives it an empty container.  An object that defines
anything and has no DWARF still fails.

`-L VERSION` labels the container with the environment variable
`VERSION`; `-t` is accepted for compatibility and ignored.  The build
does not set `VERSION` itself, so the final merges of the kernel
(`sys/conf/Makefile.kern.inc`) and of each module
(`share/mk/bsd.kmodule.mk`) run with `VERSION` taken from `CTFLABEL`,
which defaults to `NetBSD` and the release from
`sys/conf/osrelease.sh` (the values of `kern.ostype` and
`kern.osrelease`).  Only `CTFLABEL` overrides the default; a
`VERSION` already in the environment is ignored, because CI and tool
environments often set one for unrelated purposes.  `ctfdump -l`
shows the label and the last type index it covers.  The label is what a
child container names as its parent: when a module's types are
uniquified against the kernel (`ctfmerge -d`), the module records the
kernel's label, so kernel and modules must share one.

## The merge

Merging is the expensive step, and it is almost entirely
deduplication.  Every object carries its own copy of every header type
it uses: hundreds of objects that include the same DRM headers each
bring the same thousands of structs.  The merge must decide which types
are the same, and structs refer to each other in cycles (a `struct
proc` points to `struct lwp`, which points back), so equality is a
graph question, not a comparison of names.  Two structs called
`foo` may also differ (a header compiled with different options), and
both must survive.

**illumos's merge** reduces the inputs pairwise in a parallel tree:
merge two containers, then merge the results, until one is left; and it
matches output symbols to input types by scanning lists.  Its time
grows faster than its input: on a module of several hundred objects
with large shared headers it takes a minute or more and around 4 GB;
the last levels of the tree run on one or two threads.

**libbpf's `btf__dedup()`** solves the same problem for BTF, the
Linux kernel's type format, in close to linear time.  It hashes types
by shape, resolves cycles with a map from each type to its canonical
equivalent, and makes one pass over the whole input.  BTF can express
every C type CTF can.  So `ctfmerge`'s default merge
(`aibsd/ctf_btfmerge.c`) is:

1. **CTF to BTF.**  Each input container becomes a run of BTF types,
   one per CTF type, numbered from a base of their own.  Where a CTF
   field has no BTF counterpart (an integer's bit offset and width,
   a member's full bit offset) it is kept in a form `btf__dedup`
   compares.  An input type of unknown kind (`CTF_K_UNKNOWN`, written
   by older converters for types they could not convert) becomes "no
   type" (ID 0).
2. **Symbols as names.**  For each function and data symbol of each
   input that has type data, a BTF `FUNC` (of a `FUNC_PROTO`) or `VAR`
   with a unique name of its own is added.  The unique names keep them
   apart through deduplication; afterwards they say where each symbol's
   type went.
3. **`btf__dedup()`.**
4. **BTF to CTF.**  The deduplicated types are written into one new
   version 3 container.  Then each function and data symbol of the
   output file's symbol table gets the type of the input symbol it came
   from, found through a hash by name, with illumos's matching rules for
   globals, weak symbols, and local symbols (matched with the `STT_FILE`
   they belong to).

On the same large module this merge takes about 3 seconds and under
1 GB (amdgpu: about 900 objects in, one container with some 14400
functions and 19700 types out).  A whole amd64 GENERIC kernel (over 3000 objects) merges in
about 5 seconds and 1.25 GB, and every function, data object and type
in the kernel's CTF reads the same as in the object it came from.

illumos's merge stays available: it is used for merging against a
parent (`ctfmerge -d`), which the build never does, and when
`CTFMERGE_ILLUMOS` is set in the environment.  The hook choosing
between the two is in `ctf_merge_merge()`
(`dist/lib/libctf/common/ctf_merge.c`).  `ctfconvert` still uses
illumos's code to deduplicate the types of one object's compilation
units, where the inputs are small.

## Local changes to illumos's code

Each is a separate commit on top of the import (`git log --
external/cddl/illumos-ctf/dist`); the code's comments say what each
does and why:

- **Version 3** throughout the library: read both versions, build and
  write version 3 ([Formats](#formats-and-their-limits)); a merge's
  type map holds 32-bit IDs.
- **DWARF 5** (GCC 11 and later, Clang 14 and later write it by
  default) is converted for both compilers, verified on whole amd64
  kernels of each (and GCC's on aarch64, i386 and armv7 too).  A
  compilation unit the converter cannot take fails the file with its
  reason.
- **Command lines NetBSD's build uses**: `-g` keeps DWARF, otherwise
  the `.debug*` sections are stripped after conversion (illumos always
  keeps them, and its `ctfmerge` ignores `-g`); `ctfconvert -o` writes
  its output (a copy) when `-i` or `-m` lets it skip a file.
- **elftoolchain's libelf**: for a file with program headers (a
  program or a kernel) the writer lays out the sections itself, and
  elftoolchain holds it to that layout: the new section's data needs an
  explicit offset (`d_off`), and the section's size must be the
  compressed size written.  Relocatable objects (modules) are laid out
  by libelf.
- **Symbol renumbering**: when the writer removes sections (the old
  `.SUNW_ctf`, the DWARF), it moves every symbol of a later section to
  that section's new index, and a symbol it cannot read is an error
  ([below](#rewriting-an-elf-file-section-indices-are-positional)).
- **Memory**: the empty containers illumos's pairwise merge merges into
  are made only when that merge runs.  Each maps the output file's
  symbol and string tables; one per input object costs gigabytes of
  address space on a kernel.
- **Leading unnamed bit-fields**: a struct's first member keeps the
  offset DWARF gives it, which need not be 0 (below).
- **Nothing defined, nothing to describe**: an object without DWARF
  that defines no function or data object gets an empty container.
- **zlib** is linked rather than loaded with `dlopen()`, and the
  library's Solaris `#pragma init` is a constructor (GCC and Clang
  ignore `#pragma init`).
- **The host's byte order** (`ctf_open()`, `ctf_lib.c`): the library
  compares `_BYTE_ORDER == _BIG_ENDIAN` where `_BYTE_ORDER` exists,
  `BYTE_ORDER == BIG_ENDIAN` otherwise, and the illumos test last.

**`#ifdef _BIG_ENDIAN` is a porting trap on NetBSD.**  illumos defines
exactly one of `_BIG_ENDIAN` and `_LITTLE_ENDIAN`, so testing whether
one is defined tells the byte order.  NetBSD's `<sys/endian.h>`
defines both, as the values `_BYTE_ORDER` is compared with, so such a
test is always true: imported illumos code believes every NetBSD host
big-endian.  The installed `ctfconvert`, `ctfmerge` and `ctfdump`
refused every little-endian ELF file that way ("File is a different
endian-ness than libctf"), while the build's own copies were right:
the host tools (`nbctfconvert`, `nbctfmerge`) are compiled with the
build host's headers, which on a little-endian machine do not define
`_BIG_ENDIAN`.

**A tool built twice needs a test of the installed copy.**  A host tool
and the installed program are the same sources compiled against
different headers, so a build that works says nothing about the
installed program.  `tests/usr.bin/ctfconvert` runs the installed
converter (on a hand-written DWARF 5 object and a GCC object), merges
two objects into a program and dumps both.

## Rewriting an ELF file: section indices are positional

A symbol names its section by number (`st_shndx`), and so does every
section header that refers to another (`sh_link`, `sh_info` of a
relocation section).  In a relocatable object (`.o`, `.kmod`) these
numbers are positions in the section header table.  A tool that adds
or removes sections must therefore renumber every symbol and every link
past the change; one that only appends at the end changes nothing.

`ctfmerge` on a kernel module is such a tool.  `ld -r` combines the
objects' `.SUNW_ctf` sections into one in the middle of the `.kmod`;
`ctfmerge` removes it and appends the merged container (and, without
`-g`, removes the DWARF sections), so every section after it moves down
and its symbols' `st_shndx` must follow.  A stale index leaves the
file's structure intact (tools read it without complaint) and changes
its meaning: a relocation against the symbol resolves into whatever
section now has that number.  The module loader finds a module's
`modinfo_t` through a pointer in the `link_set_modules` section,
filled in by such a relocation, so a module with stale indices reads
garbage as its name and does not load (`Module name ... longer than
32`, `EINVAL` from `modload`), and every module requiring it fails with
it.

**elftoolchain checks section types.**  elftoolchain's `gelf_getsym()`
checks the `Elf_Data`'s type against the section header's `sh_type`.
Reading symbols from a newly created symbol-table section before its
header is written (still `SHT_NULL`) fails on every call.  Write the
header (`gelf_update_shdr()`) before reading or writing the section's
data through `gelf_*`, and treat a failed read as an error: ignored,
it turns into silently unrenumbered symbols.

**The check.**  No defined symbol of a relocatable object can live in a
relocation, symbol-table or string-table section (`SHT_REL`,
`SHT_RELA`, `SHT_SYMTAB`, `SHT_STRTAB`).  Walking the symbol table of
every built `.kmod` and failing on such a symbol catches stale indices
in any tool that rewrites objects, without loading a module.

## Formats and their limits

The format has a version byte in its header (`cth_version`).  The
fields that limit size are a type's ID, its *vlen* (the number of
members, enumerators or arguments) and its size.

| Version | Type IDs | Members, enumerators, arguments | Record words | Used by |
|---|---|---|---|---|
| 2 | 16 bits (32767 per container, parent and child halves) | 1023 | 16-bit | Solaris, illumos |
| 3 | 32 bits (2^31 − 1 per half) | 2^24 − 1 | 32-bit | FreeBSD (2022), NetBSD, aiBSD's tools |

A large kernel has more types than version 2 can number, and amdgpu
has register structs with more than 1023 members, so the tools write
version 3; every reader here accepts both.  The layout is FreeBSD's:
illumos's `<sys/ctf.h>` in `illumos-ctf/dist/uts/common/sys` and
osnet's in `osnet/dist/uts/common/sys` define the same version 2 and
version 3 records.  In version 3, object and function entries are
4-byte IDs where version 2 has 2-byte ones, and a function entry's
info word is 4 bytes too.

The two headers differ in one deliberate way.  osnet's keeps
unversioned aliases (`ctf_type_t`, `CTF_INFO_KIND`, ...) that mean
version 2, for older code; illumos's leaves them out, so code that
decodes raw records without saying which version fails to compile.
`libctf` hides the difference behind per-version operations
(`LCTF_INFO_KIND`, `LCTF_INFO_VLEN`, `LCTF_TYPE_TO_INDEX`,
`ctf_get_ctt_info()`, `ctf_get_ctt_size()` in `ctf_impl.h`); code that
decodes raw type records must go through them or name the version it
means.  An unversioned alias compiles and then misreads every version 3
container.

**Producers.**  Three lines of tools exist:

- the original Solaris `ctfconvert`/`ctfmerge`, which NetBSD and
  FreeBSD carry (with version 3 added); aiBSD no longer builds them;
- illumos's rewrite, built on `libctf`'s container-building API:
  conversion is per compilation unit and threaded, each unit's types
  are deduplicated as they are converted.  illumos's own build writes
  version 2; aiBSD's copy writes version 3 and merges through BTF;
- GCC's `-gctf`, which emits CTF directly, with GNU `ld` merging and
  deduplicating at link time.  GNU's CTF descends from the same format
  but has diverged from it, and DTrace's readers do not read it.
  Clang emits no CTF.

## How the kernel reads it

**Getting the section into memory.**  For the kernel itself, the boot
loader loads the symbol table and keeps `.SUNW_ctf` with it
(`sys/lib/libsa/loadfile_elf32.c`); `ksyms_addsyms_elf()`
(`sys/kern/kern_ksyms.c`) finds the section in that image and records
it in the kernel's `ksyms_symtab` (`sd_ctfstart`, `sd_ctfsize`), and
`/dev/ksyms` exports it as a section of its own.  For a module, the
section is in the module's kobj image (`kobj_find_section()`).

**ksyms reorders symbols.**  ksyms sorts each symbol table by address
and drops some entries, but CTF's object and function sections follow
the original order.  With `KDTRACE_HOOKS`, `addsymtab()` records the
permutation in `sd_nmap`: `nmap[original index] = sorted index + 1`
(0 for a dropped symbol).  Every reader of CTF in the kernel must walk
the symbols in original order through this map.

**`mod_ctf_get()`** (`sys/kern/kern_ctf.c`) returns a `mod_ctf_t` for
a module (the kernel is the module `netbsd`): the symbol and string
tables, the map, and the CTF data.  It checks the magic number,
accepts versions 2 and 3, and inflates a compressed container (the
header is never compressed; its string-table offset and length give the
inflated size).  The result is cached as the module's specificdata
under `fbt_module_key`.

**fbt** (`external/cddl/osnet/dev/fbt/fbt.c`) is the only consumer.
When DTrace asks for a probe's argument types (`fbt_getargdesc()`),
fbt builds two indexes once per module:

- `fbt_ctfoff_init()` walks the symbols in original order (through
  `nmap`) alongside the object and function sections, recording for
  each symbol index the offset of its CTF entry.  A data entry is one
  ID; a function entry is an info word, the return type and one ID per
  argument (a zero info word is padding).
- `fbt_typoff_init()` walks the type table twice, counting and then
  recording each type ID's offset.  Records vary in length by kind and
  version (a struct's members are small or large records depending on
  its size; an array, a function's argument list and enum values have
  their own sizes).

Then `fbt_getargdesc()` finds the probe's function entry, takes the
requested argument's type ID and `fbt_type_name()` renders it as C
(`int (*)(struct vnode *)`) through a small copy of `libctf`'s
declaration builder.

Everything here depends on the version: the width of an ID and of a
function entry's info word (2 or 4 bytes), the info word's layout
(`CTF_V2_INFO_*` or `CTF_V3_INFO_*`), the type record's layout and its
size sentinel.  The decoder, taken from FreeBSD's fbt with NetBSD's
parts kept (the `nmap` walk, `mod_ctf_get()`), dispatches on
`cth_version` through three helpers: `fbt_get_ctt_info()` (kind,
vlen, root flag), `fbt_get_ctt_size()` (size and record length) and
`fbt_get_ctt_index()` (the referenced type's index and whether it is
a child ID); `ctf_type_rname()` finds a type's name.  IDs and info
words are read at their width by `fbt_ctf_word()`, never by copying
2 bytes into a 4-byte integer, which would give the wrong value on a
big-endian machine.  A decoder that reads a version 3 container with
version 2's layouts finds an invalid kind in the first type record, and
then no probe has argument types: the kernel accepting a version
(`mod_ctf_get()`) and fbt decoding it are separate checks.  The
message is `fbt_typoff_init(...): detected invalid CTF kind -- N`, and
it means an fbt module older than the CTF it reads: a module built
before fbt decoded version 3, loaded with a kernel whose CTF is
version 3.  The kind it prints is whatever the version 2 layout reads
out of a version 3 info word, often one no CTF kind of this format
has (the kinds stop at 13, `CTF_K_RESTRICT`; GNU's diverged format
uses 14 for slices).  Rebuilding and reloading the dtrace modules with
the kernel cures it.

## DTrace in user space: what loads and where types come from

**Loading.**  DTrace is a set of kernel modules: `solaris` (the
Solaris kernel API), `dtrace` (the framework, on `solaris`),
`dtrace_fbt` (on `dtrace` and `zlib`, which inflates CTF),
`dtrace_sdt`, `dtrace_syscall`, and `dtrace_profile` (on `dtrace` and
`cyclic`, which is on `solaris`); each declares its dependencies in
`MODULE()`, so loading one loads what it needs.  On NetBSD,
`dtrace_open()` in `libdtrace` (`dt_open.c`) loads a fixed list itself
with `modctl(MODCTL_LOAD)`: `dtrace`, `dtrace_sdt`, `dtrace_fbt` and
`dtrace_syscall`.  Any failure other than `EEXIST` (already loaded or
built in) fails the open, so all four are required, `dtrace_syscall`
included.  The error then reads "DTrace device not available"
(`EDT_NOENT`), even when `/dev/dtrace/dtrace` exists: the device node
is not what is missing.

**Types for D programs.**  `libdtrace` reads CTF itself, with the
osnet `libctf`, from files (`dt_module_update()` in `dt_module.c`):
for the kernel (module `netbsd`) from `/dev/ksyms`, which exports the
kernel's `.SUNW_ctf`; for any other module from
`/stand/<machine>/<osrelease>/modules/<name>/<name>.kmod`, the path
built from `hw.machine` and `kern.osrelease`.  The file is assumed to
be the module that is loaded.  A module loaded from another path, or a
module tree that does not match the running kernel, gives D no types
for that module: a type scoped to it (`` solaris`int ``) fails with
"Module is no longer loaded".  fbt does not have this problem: it gets
the loaded module's CTF from the kernel (`mod_ctf_get()`).

**Type names from fbt are compiled as D.**  fbt hands `libdtrace`
each argument's type as a C type name (`struct vnode *`, `vaddr_t`),
and `libdtrace` compiles that string with `dtrace_type_strcompile()`,
through the D lexer (`dt_lex.l`, flex).  To tell a type name from an
identifier, `id_or_type()` reads one character past the name and puts
it back with `unput()`.  flex's `input()` returns 0 at the end of the
input, not `EOF`, so the `unput()` wrapper skips both: a pushed-back
NUL would become a token, and a string that ends in a bare typedef
name (`vaddr_t`, `size_t`) would be a syntax error, while `vaddr_t *`
or the same name inside a D program, where more text follows, parses.
The symptom of such a lexer is typedef'd arguments shown as
"(unknown)" in `dtrace -lv` and "failed to resolve translated type"
for their `args[n]`.

So two readers decode the same containers: fbt in the kernel, for
probe argument types (`dtrace -lv`, the types of `args[]`), and
`libdtrace` in user space, for everything a D program names.  A type
can resolve in one and not the other.

## Reading DWARF: rules worth knowing

**The current compilation unit.**  Two libraries implement the
"libdwarf" API: the original one, and elftoolchain's BSD-licensed
reimplementation, which NetBSD uses.  Programs written against one can
rely on behaviour the other lacks.  The API has a notion of a *current
compilation unit*, set by `dwarf_next_cu_header()`.  It is meant only
for asking for a unit's first DIE (`dwarf_siblingof(dbg, NULL, ...)`).
A DIE already in hand belongs to its own unit, and its siblings and
children must be found there, whatever unit the iteration has since
reached.  illumos's converter first walks all unit headers and then
converts units on several threads, and depends on this; aiBSD's
elftoolchain follows it (`dwarf_siblingof_b` in
`libdwarf/dwarf_die.c`).

**Unnamed bit-fields have no DIE.**  DWARF describes members, and an
unnamed bit-field (`unsigned : 8;`, padding) is not a member, so a
struct that begins with one has its first described member at a
non-zero bit offset.  A converter must take each member's offset from
DWARF, the first one included, never assume 0.

**DWARF 5 constants can live in the abbreviation.**
`DW_FORM_implicit_const` stores an attribute's value in the
abbreviation table, shared by every DIE using that abbreviation; GCC
uses it for array bounds, enumerator values and declaration lines.
Every accessor that reads constants (`dwarf_formudata()`,
`dwarf_attrval_unsigned()`, `dwarf_get_form_class()`, ...) must accept
the form; elftoolchain's do (`dwarf_form.c`, `dwarf_attrval.c`).
The same source converted from DWARF 4 and from DWARF 5 gives the same
CTF: the version changes the encoding, not the types.

**String indices come in sizes.**  DWARF 5 can name a string by its
index in the unit's string-offsets table: `DW_FORM_strx1` (one byte),
`strx2` (two), `strx3`, `strx4`, or a ULEB128 `strx`.  Clang uses
`strx1` while a unit has at most 255 strings and `strx2` above that;
GCC writes `strp` and `line_strp` offsets instead.  Every form's size
must be exactly right, because attribute values are read in sequence:
a form read one byte short shifts every later attribute of the DIE by
one byte, and the DIEs after it too.  A `DW_AT_type` then comes out
made of the last byte of `DW_AT_decl_line` and three bytes of the real
reference, which shows up as "failed to get die from offset N", as
unknown encodings, or as a crash -- only in units large enough to use
the wider form.  elftoolchain reads `strx2` as two bytes
(`_dwarf_attr_init`, `libdwarf_attr.c`); `tests/usr.bin/ctfconvert`
converts a hand-written DWARF 5 object whose names use `strx2`.  With
it a whole clang-built amd64 kernel converts and merges, to about as
many types, functions and data objects as the GCC kernel, boots, and
DTrace reads its types.

**A relocation may end exactly at the end of its section.**  In a
relocatable DWARF 5 object from clang, `.debug_str_offsets` is a table
of relocations against `.debug_str`, and its last entry ends the
section.  On ports whose relocations carry the addend (RELA: amd64,
aarch64) the field holds 0 until relocated.  A reader that skips a
relocation with `offset + size >= bufsize` -- one that ends at the
section's end included -- leaves that 0, and the unit's last string
index resolves to offset 0 of `.debug_str`, the producer string:
nothing fails, but one name per object is silently wrong (a typedef
named "clang version ...").  elftoolchain applies it
(`_dwarf_elf_apply_rel_reloc`, `_dwarf_elf_apply_rela_reloc`,
`libdwarf_elf_init.c`, test `offset + size > bufsize`).  REL ports and
GCC's objects (`strp`, no table) are not affected.  The same test
object has its string offsets as relocations with the checked name
last, so it covers both rules.  **A wrong-size read fails loudly; a
skipped relocation does not**: a converter test has to compare a
converted name or type, not only the exit status (this one checks that
a variable's symbol gets its type).

## Try it

- `ctfdump -t /netbsd | head` lists the kernel's types (`ctfdump(1)`);
  `ctfdump -h` on a module shows its header and version.
- `dtrace -n 'fbt::uvm_fault:entry { print(*args[0]); }'` prints a
  structure through CTF.  DTrace as a debugging tool, with the
  `sdt:::set-error` and kmem probes, is in
  [Debugging the kernel](Debugging-the-kernel#dtrace).
- `objdump -h` on an object after `ctfconvert` shows the `.SUNW_ctf`
  section, and no `.debug_*` sections unless it ran with `-g`.
- `CTFMERGE_ILLUMOS=1 ctfmerge ...` merges with illumos's merge, to
  compare.
- `dtrace -lv -n 'fbt::sys_read:entry'` shows the argument types fbt
  decoded; `dtrace -n 'fbt::sys_read:entry { print(*args[1]); }'`
  prints the system call's argument structure, unions included.

## Source pointers

`external/cddl/illumos-ctf/` (`README.aibsd`, `Makefile.ctf`,
`aibsd/ctf_btfmerge.c`, `aibsd/compat/`, `aibsd/ctfmerge.1`;
`dist/common/ctf/` the library core: `ctf_open.c`, `ctf_types.c`,
`ctf_create.c`, `ctf_impl.h`; `dist/lib/libctf/common/`:
`ctf_convert.c`, `ctf_dwarf.c`, `ctf_merge.c`, `ctf_elfwrite.c`;
`dist/cmd/ctf*`; `dist/uts/common/sys/ctf.h`, the format),
`external/bsd/libbpf/` (`README.aibsd`, `dist/src/btf.c`, `compat/`),
`tools/libctf`, `tools/ctfconvert`, `tools/ctfmerge`, `tools/ctfdump`,
`tools/Makefile.ctftools`,
`share/mk/sys.mk` (`CTFFLAGS`, `CTFCONVERT_RUN`),
`share/mk/bsd.kmodule.mk`, `share/mk/bsd.prog.mk`,
`sys/conf/Makefile.kern.inc`,
`sys/kern/kern_ctf.c`, `sys/kern/kern_ksyms.c`,
`external/cddl/osnet/dist/lib/libdtrace/common/` (`dt_open.c`,
`dt_module.c`),
`external/cddl/osnet/dev/fbt/fbt.c`,
`external/cddl/osnet/lib/libctf` (`libdtrace`'s reader);
`ctf(5)`, `ctfconvert(1)`, `ctfmerge(1)`, `ctfdump(1)`.
