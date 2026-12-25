*Part C, chapter 5 (Userland foundations) · previous: [stdio and malloc in libc](stdio-and-malloc-in-libc) · [contents](Home) · next: [Program startup: crt0, initializers and finalizers](Program-startup)*

# The dynamic linker

A dynamically linked program is not complete when the kernel starts
it.  Its calls into libc are unresolved, its pointers to library data
are placeholders, and the libraries themselves are not yet in memory.
The dynamic linker, `ld.elf_so` (`libexec/ld.elf_so`; programs name
`/usr/libexec/ld.elf_so` as their interpreter when GCC linked them
and `/libexec/ld.elf_so` when clang did; the copy in `/libexec` also
serves the dynamically linked root programs), finishes the link at run time: it maps the libraries, applies their
relocations, runs their constructors, and only then lets the program's
own startup code run.

Most of what can go wrong between a program and its libraries goes
wrong here, at load time: a missing library, an undefined symbol, a
symbol bound to the wrong definition, or, the quietest case, a data
object whose size changed under a program that was linked against an
older version of it.  This chapter follows a program from `execve` to
`main` and back out through `exit` and `dlclose`, and explains each
rule where it is applied.

## From execve to the dynamic linker

The kernel's ELF loader (`exec_elf_makecmds` in `sys/kern/exec_elf.c`;
[exec and ELF loading](exec-and-ELF-loading#the-elf-loader))
reads the program's headers.  A program with a `PT_INTERP` header names
its interpreter there; the kernel loads that file too
(`elf_load_interp`) and sets the entry point to the *interpreter's*
entry, not the program's.  The program's own entry is passed along in
the auxiliary vector, which `elf_populate_auxv` writes above the
argument and environment strings: where the program's headers are
(`AT_PHDR`, `AT_PHENT`, `AT_PHNUM`), where the interpreter was loaded
(`AT_BASE`), the program's entry (`AT_ENTRY`), the page size, the real
and effective user and group IDs (the effective ones from the file's
set-ID bits), the hardware capability words and, for an absolute path,
the program's name (`AT_SUN_EXECNAME`).  The program is recorded by
its own path, with symbolic links resolved: after the lookup
`check_exec` takes the executable's path from the name cache, as
`fexecve` does, so `p_path`, `KERN_PROC_PATHNAME`, `/proc/self/exe`
and `AT_SUN_EXECNAME` name the real file, and `$ORIGIN` expands to its
directory, not the directory of a link it was run through (aiBSD).
The command name stays the name the program was run by; emulated
processes keep the path as given; and when the name cache cannot give
the path, the given one stays, counted by the "exec real path
unresolved" event counter.  The vector itself and its
CPU-feature entries have their own chapter:
[The auxiliary vector](The-auxiliary-vector-and-CPU-features).

On x86_64 `setregs` (`sys/arch/amd64/amd64/machdep.c`) starts the new
image with `%rsp` at the argument count, `%rip` at the entry point and
`%rbx` holding the address of the process's `ps_strings`.  Nothing else
is set up: no library is mapped, and the dynamic linker has not even
relocated itself.

The kernel reads ELF *notes* while it loads the program (see [ELF
notes](#elf-notes-the-kernel-reads)); the dynamic linker reads
none.  It reads the program headers that matter at run time:
`PT_DYNAMIC`, `PT_TLS`, `PT_GNU_RELRO`, `PT_PHDR` and `PT_INTERP`
(`_rtld_digest_phdr` in `headers.c`).

## The dynamic linker starts itself

`ld.elf_so` is a shared object like any other, so its own pointers
need relocating before it can use them, and it has no dynamic linker
to do that for it.  Its entry, `.rtld_start` in
`arch/x86_64/rtld_start.S`, works out where it was loaded by comparing
the run-time address of `_DYNAMIC` with the link-time value the linker
stored in the first word of the GOT, and passes that difference, the
*relocation base*, to `_rtld_relocate_nonplt_self` (`arch/x86_64/mdreloc.c`).
That function applies the linker's own `R_X86_64_RELATIVE`
relocations and nothing else: each is "relocation base plus addend",
which needs no symbol lookup.  `ld.elf_so` is linked
`-Bsymbolic` and against no library (`libexec/ld.elf_so/Makefile`), so
every symbol it uses is resolved at link time and relative relocations
are all that remain; until they are applied it calls nothing that goes
through a pointer.

Then `_rtld(sp, relocbase)` in `rtld.c` does the real work, in this
order:

1. **Read the auxiliary vector.**  It decides `_rtld_trust`: the
   program is trusted unless it is set-user-ID or set-group-ID
   (effective and real IDs differ).
2. **Read the environment.**  `LD_LIBRARY_PATH`, `LD_PRELOAD`,
   `LD_BIND_NOW` and `LD_DEBUG` are honoured only for a trusted
   program; for a set-ID one they are also removed from the
   environment, so a child cannot inherit them.  `$ORIGIN` expansion
   is off for an untrusted program as well.
3. **Find the program.**  Normally the kernel has mapped it and
   `_rtld_digest_phdr` builds its descriptor from `AT_PHDR`; with
   `AT_EXECFD` the dynamic linker maps it itself.  The program becomes
   the first object of the object list and of the link map that
   debuggers read.
4. **Load `LD_PRELOAD` objects**, after the program and before any of
   its dependencies.
5. **Load the dependencies** (`_rtld_load_needed_objects`, `load.c`).
6. **Check symbol versions** and **allocate static TLS offsets**.
7. **Relocate every object** (`_rtld_relocate_objects`, `reloc.c`),
   then **apply the program's COPY relocations**
   (`_rtld_do_copy_relocations`).
8. **Allocate the initial thread's TLS block**, set `__progname`,
   `environ` and `__mainprog_obj` in the program, and call
   `_rtld_debug_state` so an attached debugger sees the libraries.
9. **Resolve IFUNCs and run initializers**: the program's preinit
   array, then each library's initializers.
10. **Return the program's entry point.**  `.rtld_start` then jumps
    there with `%rdx` holding `_rtld_exit`, the cleanup function, and
    `%rbx` still holding `ps_strings`.

The program's entry, `__start` in `lib/csu/arch/x86_64/crt0.S`, aligns
the stack and calls `___start` (`lib/csu/common/crt0-common.c`), which
sets `environ` and `__progname`, initialises libc (`_libc_init`),
registers the cleanup function with `atexit`, runs the program's own
init array and calls `exit(main(argc, argv, environ))`
([Program startup](Program-startup#from-the-entry-point-to-main) has
each step).  A statically
linked program takes the same path with no dynamic linker:
`rtld_DYNAMIC` is null, so `___start` also runs the preinit array and
applies the program's IFUNC relocations itself (`fix_iplta`).

## Finding the libraries

Every object's `DT_NEEDED` entries name the libraries it needs.
`_rtld_load_needed_objects` walks the object list from the program
onwards; each library it loads is appended to the end of the list, and
the walk reaches it later.  The list therefore ends up in
breadth-first order: the program, its preloads, the program's own
`DT_NEEDED` libraries in the order the link named them, then their
dependencies, and so on.  A library already loaded is not loaded
again: it is recognised by its path, or by device and inode
(`load.c`).

A name containing a slash is a path and is used as it is; for an
untrusted program it must be absolute.  Any other name is looked for
(`_rtld_load_library` in `search.c`):

1. in the `LD_LIBRARY_PATH` directories (trusted programs only),
   followed by those `/etc/ld.so.conf` adds;
2. in the requesting object's run path, `DT_RPATH` or `DT_RUNPATH`
   (`headers.c` treats the two alike; both come after
   `LD_LIBRARY_PATH`, and an object's run path serves its own
   dependencies only);
3. in the default directories: the system's, `/usr/lib`, then the X
   libraries', `/usr/X11R7/lib` (`RTLD_DEFAULT_X11_LIBRARY_PATH`, set
   from `X11ROOTDIR` in ld.elf_so's Makefile).  The ld.elf_so of a
   compat ABI puts the ABI's own subdirectory of each first:
   `/usr/lib/i386`, `/usr/lib`, `/usr/X11R7/lib/i386`, `/usr/X11R7/lib`.

The system directory comes first, so a system library wins over an X
library of the same name.  A program needs no run path to find X
libraries: one that opens `libvulkan.so.1` or `libEGL.so.1` by name
with `dlopen`, as GL and Vulkan clients do, finds them, and the run
paths X binaries carry are not needed to find X libraries.  `ldd` resolves with the same default directories
(`usr.bin/ldd`), so what it prints is what the program gets.

**`dlopen` searches too.**  `dlopen("libfoo.so.1")` runs the same
search, with the main program as the requesting object
(`_rtld_load_library(name, _rtld_objmain, ...)` in `rtld.c`): so
`LD_LIBRARY_PATH`, then the *program's* run path, not that of the
library calling `dlopen`, then the default directories.  The name is
never compared with the sonames (`DT_SONAME`) of the objects already
loaded: only a file the search finds counts, and it is the same object
as a loaded one when its path or its device and inode match.  So a
library loaded as `libEGL.so.0` is not found under the name
`libEGL.so.1` unless a file of that name exists, and `RTLD_NOLOAD`
with a name no file has fails even though the library is in the
process.

The library's major version is part of the name the program asks for
(`libc.so.12`), which is what makes a major bump an incompatible
change; see [Numbered ABI spaces](Numbered-ABI-spaces#shared-library-versions).

## Binding symbols

A relocation that names a symbol is resolved by
`_rtld_find_symdef` (`symbol.c`).  A reference to a local symbol
resolves in its own object.  Any other goes through
`_rtld_symlook_default`, which searches in this order:

1. the referring object itself, if it was linked with `-Bsymbolic`
   (`DT_SYMBOLIC`);
2. every object loaded at startup, in load order: the program first,
   then the preloads, then the libraries breadth-first;
3. every object `dlopen`ed with `RTLD_GLOBAL`;
4. every `dlopen`ed group that contains the referring object;
5. the referring object itself, if it was not searched first.

Two rules make this order mean what it does.  **The first strong
definition wins.**  A weak definition is remembered but the search
goes on; a later strong definition replaces it (`_rtld_symlook_list`).
And **the program comes first**: a function or object the program
defines takes the place of a library's definition of the same name,
for every library in the process.  This is *interposition*, and it is
how a program replaces `malloc` for all of libc, and also how COPY
relocations (below) work.

`dlsym(3)` with `RTLD_NEXT` (search the objects after the caller's) or
`RTLD_SELF` (the caller's object and those after it) follows the same
rule: the first strong definition in the search wins, and a weak one
only when no later object has a strong one (`do_dlsym`).  libc has weak
stubs for some libpthread functions (`pthread_join` and
`pthread_detach` only return `ESRCH`), so a library that wraps such a
function and looks up the real one with `RTLD_NEXT` must be handed
libpthread's, not the stub that comes first.  The test is
`tests/libexec/ld.elf_so/t_dlsym_next.c`, with one helper object
defining the symbol weakly and a later one strongly.

Symbol versions narrow a lookup: a reference that carries a version
binds only to a definition of that version (`symver.c`).  An undefined
weak reference that finds nothing resolves to address zero.

**The GNU hash table** has a Bloom filter in front of it: most
libraries are ruled out by reading one word.  The division by the
number of buckets is a multiplication prepared at load
(`fast_remainder32`, `symbol.c`).

## Relocations

Each object's relocation table says which words to fill in and how.
`_rtld_relocate_nonplt_objects` (`arch/x86_64/mdreloc.c`) handles the
data relocations; on x86_64 the ones that occur are:

| Type | Value written | Typical use |
|------|---------------|-------------|
| `RELATIVE` | object base + addend | the object's pointers to itself |
| `GLOB_DAT` | symbol address | a GOT slot for data or a function's address |
| `64` | symbol address + addend | a pointer in data to another object's symbol |
| `JUMP_SLOT` | symbol address | a PLT entry's GOT slot (see below) |
| `TPOFF64`, `DTPMOD64`, `DTPOFF64` | TLS offsets and module IDs | thread-local variables |
| `IRELATIVE` | what the resolver function returns | IFUNCs |
| `COPY` | (copies data) | library data a program addresses directly |

`RELATIVE` relocations may also come packed as `DT_RELR`
(`_rtld_relocate_relr` in `reloc.c`), a bitmap form that makes them
much smaller.  An object with text relocations has its text made
writable for the duration and protected again afterwards.  A
`PT_GNU_RELRO` region (the GOT, vtables, other data relocated once and
then constant) is made read-only once relocation is done.

IFUNC relocations run code: the resolver picks an implementation,
usually from the CPU's features.  The dynamic linker therefore
postpones them to the initializer pass, after every object is
relocated, so that a resolver can call into other libraries
(`_rtld_call_ifunc_functions` in `rtld.c`).  The resolver is called
for every relocation that names the symbol, not once per symbol, and
may not rely on the thread's storage or `errno`; what that means
for writing one is in
[Atomic operations in userland](Atomic-operations-in-userland#choosing-once-an-indirect-function).

### Lazy binding and the PLT

A call to a function in another object goes through the caller's
*procedure linkage table*.  Each PLT entry jumps through its own GOT
slot.  Binding every slot at load time would cost a symbol lookup per
imported function, most of which a given run never calls, so by
default the slots start out pointing back into the PLT
(`_rtld_relocate_plt_lazy` only adds the object's base to them).  The
first call through such a slot reaches the PLT's first entry, which
pushes the object's descriptor (stored in GOT slot 1 by
`_rtld_setup_pltgot`) and jumps to `_rtld_bind_start` (stored in GOT
slot 2).  `_rtld_bind_start` (`arch/x86_64/rtld_start.S`) saves the
integer registers and the flags, calls `_rtld_bind(obj, reloff)`, which looks the
symbol up and writes the GOT slot, and then returns *into* the resolved
function with the caller's arguments intact.  Every later call jumps
straight there.

The vector registers are not saved, although floating-point arguments
travel in them: the dynamic linker is compiled with `-mno-sse`, and on
amd64 it links integer versions of the string functions instead of
libc's SSE2 ones ([String functions in libc](String-functions-in-libc#amd64-the-sse2-versions-aibsd)).
Other ports keep the linker's own floating-point code and save the
argument registers instead: aarch64's binder saves `q0`–`q7`, and
riscv's saves `fa0`–`fa7` where the ABI passes floating-point
arguments in registers (`__riscv_float_abi_double`).  Either way the
rule is the same: whatever the binder may touch and the ABI uses for
arguments must come back as it was.
`tests/libexec/ld.elf_so/t_lazy_args.c` checks that six integer and
eight double arguments of a first call arrive.

```mermaid
sequenceDiagram
  %% level: 3. Parent: what ld.elf_so keeps (What keeps an object loaded). Children: none.
  %% read: libexec/ld.elf_so/arch/x86_64/rtld_start.S _rtld_bind_start, mdreloc.c _rtld_bind, rtld.c, symbol.c
  participant C as caller
  participant P as PLT
  participant G as GOT slot
  participant B as _rtld_bind_start
  participant R as _rtld_bind
  participant F as function
  C->>P: call foo@plt
  P->>G: jump through the slot
  G-->>P: still points back into the PLT
  P->>P: push the index, push GOT[1] (the Obj_Entry)
  P->>B: jump through GOT[2]
  B->>B: save flags and integer registers
  B->>R: _rtld_bind(obj, reloff)
  R->>R: _rtld_shared_enter
  R->>R: _rtld_find_plt_symdef
  R->>G: store the function's address
  R->>R: _rtld_shared_exit
  R-->>B: the address
  B->>B: put it on the stack, restore registers
  B->>F: ret, with the caller's arguments and return address
  F-->>C: return
  C->>F: later calls: the PLT jumps through the slot directly
```

*Level 3 ([diagrams](Diagrams)).  What happens on the first call
through a PLT entry (x86_64)?*  The binder is entered by a jump and left
by a `ret` into the function, so the function sees the stack as if it
had been called directly.  Two threads may bind the same slot at once
under the shared lock; both store the same value.

`LD_BIND_NOW` in the environment, or an object linked with
`-z now` (`DF_1_NOW` in `DT_FLAGS_1`), binds every slot at load time
instead (`_rtld_relocate_plt_objects`).  That makes a missing function
an error at startup rather than at the first call, and lets the GOT
be covered by RELRO.

## COPY relocations

Code compiled position-dependent, as a program built without PIE is,
addresses data by absolute address: `mov foo, %eax`.  When `foo` is a
library's object, its address is unknown until run time, and the
program's text cannot be patched.  The static linker solves this by
giving the object a home in the program: it reserves space for `foo`
in the program's BSS, *of the size `foo` has in the library it links
against*, makes the program define `foo` there, and records an
`R_X86_64_COPY` relocation.  Position-independent code reaches
external data through the GOT instead and does not need this.

At run time `_rtld_do_copy_relocation` (`reloc.c`) looks `foo` up in
the objects after the program and copies its initial contents into the
program's space.  From then on the program's copy is *the* `foo`.
Because the program is first in the lookup order, the library's own
references to `foo`, through its GOT, bind to the program's copy too;
the library's original is never used again.  COPY relocations are
applied after every library is relocated, so the data copied already
holds relocated pointers.  They are valid only in the main program
(`_rtld_do_copy_relocations` asserts it).

The size is fixed when the program is linked, and that is what makes
an exported data object's size part of a library's ABI:

- **The library's object grew.**  The program has room for only the
  old size; the copy is cut short, and the library, now using the
  program's copy, finds the new part missing.  The dynamic linker
  warns:

  ```
  prog: "sym" is 80 bytes in /usr/lib/libx.so.1, the program has room for 72: relink the program
  ```

  and goes on, because a short copy is sometimes harmless.  When it is
  not, the program must be relinked against the new library, or the
  library must keep the old size.
- **The library's object shrank.**  The dynamic linker copies only the
  library's object (its `st_size`); the rest of the program's space is
  BSS and stays zero.  An object without a size, such as assembler
  data lacking `.size`, is copied at the program's size.

A real case: the vtables of the C++ `type_info` classes.  A program's
own `type_info` objects point at a vtable in the C++ ABI library, from
read-only data the program cannot relocate at run time, so a non-PIE
C++ program gets COPY relocations for those vtables.  libcxxrt's are
72 bytes and libc++abi's are 80.  A non-PIE program linked against
the older libc++ (with libcxxrt compiled in, see
[C++ runtime libraries](Cxx-runtime-libraries#three-layouts)) and run
with libc++abi copies 72 bytes of an 80-byte vtable, and libc++abi,
using that copy, reads the last slot as null and crashes while
matching an exception.  The warning names the symbol, the library and
both sizes; relinking the program fixes it.

The rule for library authors follows: **an exported data object's
size is ABI.**  Growing one needs a major bump.  An object that may
grow is better kept private and reached through functions, as libc
reaches `errno` through `__errno()`.

## Function addresses and dlsym

C requires that `&f` give the same value everywhere in a process.  A
program compiled position-dependent (without PIE) takes the address of
a library function as a link-time constant, before any library is
loaded; the static linker can only give it the address of the
program's own **PLT entry** for the function, and records that address
in the program's dynamic symbol (`st_value` nonzero, but `st_shndx`
`SHN_UNDEF`).  That PLT entry becomes the function's **canonical
address** for the whole process, and everybody else must agree:

- **Relocations in libraries** that take the function's address (a
  pointer in a data table, `R_X86_64_GLOB_DAT`) are resolved to the
  program's PLT entry: the symbol lookup accepts such an undefined
  symbol with a value as a definition when the lookup is for data
  (`_rtld_symlook_obj` in `symbol.c`).
- **Calls through the PLT** (`JUMP_SLOT`, flag `SYMLOOK_IN_PLT`) skip
  it and bind to the library's real code, or the PLT entry would jump
  to itself.
- **`dlsym(3)`** answers like a data reference when its search starts
  at the main program: with `RTLD_DEFAULT` or the handle `dlopen(NULL,
  ...)` returns, it returns the program's PLT entry, so the pointer
  compares equal to `&read` in the program.  Calling it still reaches
  the library's function, through the PLT.  Searches that start
  elsewhere (`RTLD_NEXT`, `RTLD_SELF`, a library's handle) return the
  library's own address, as they never meant the program's view.

On hppa, where function pointers are descriptors, `dlsym` builds a
descriptor instead and the lookup stays as it was.  Position-independent
programs, the default on most ports, take addresses through the GOT
and have no canonical PLT entries; riscv programs are
position-dependent by default, which is where the difference shows.
`tests/libexec/ld.elf_so/t_dlsym_canonical.c` runs both as a PIE and
as a position-dependent program (`t_dlsym_canonical_nopie`): `&read`
equals `dlsym(RTLD_DEFAULT, "read")` and `dlsym(dlopen(NULL), "read")`,
and the functions `dlsym` returns, with `RTLD_DEFAULT` and with
`RTLD_NEXT`, read from a pipe.

## Initializers and finalizers

An object's initializers are its `DT_INIT` function and its
`DT_INIT_ARRAY` of function pointers; its finalizers are `DT_FINI` and
`DT_FINI_ARRAY`.  The compiler puts C++ global constructors and
`__attribute__((constructor))` functions in `.init_array`; on x86_64
`crtbegin.o` (`lib/csu/arch/x86_64/crtbegin.S`) also hooks the `.init`
and `.fini` sections, which become `DT_INIT` and `DT_FINI` through
`crti.o` and `crtn.o`.

The order across objects comes from `_rtld_initlist_tsort` in
`rtld.c`, a topological sort over `DT_NEEDED`: **a library is
initialised before the objects that need it, and finalised after
them.**  `_rtld_call_init_functions` makes three passes over that
order:

1. IFUNC resolution for every object (and then for the program, which
   the sort leaves out);
2. initializers of objects marked `DF_1_INITFIRST` (`-z initfirst`);
3. initializers of the rest.

Within one object the dynamic linker calls `DT_INIT` and then the init
array from first to last.  The finalizers mirror this, in the order the
ELF gABI gives: the reversed order across objects, objects without
`DF_1_INITFIRST` first, and within an object the fini array from last
to first, then `DT_FINI`
([the order of initializers and finalizers](Program-startup#the-order-of-initializers-and-finalizers)).

The program itself is left to `crt0`: the dynamic linker runs only its
preinit array (`_rtld_call_preinit_functions`), and `___start` runs its
init array and registers its fini array with `atexit`.  So every
library is initialised before any of the program's constructors run.

A constructor may `dlopen` another library, which has its own
initializers to run.  The sort excludes objects whose constructors are
already running, and the passes restart if the object list changed
(`_rtld_objgen`), so a nested `dlopen` neither runs an initializer twice
nor deadlocks on one already in progress.

## atexit, __cxa_atexit and unloading

Two interfaces register work for later.  `atexit(3)` registers a
function of no arguments to run at `exit`.  `__cxa_atexit(f, arg, dso)`,
from the Itanium C++ ABI, registers `f(arg)` and ties it to the object
whose `__dso_handle` is `dso`; the compiler calls it to register the
destructor of every C++ object with static storage duration, after
its constructor has run.  Every object gets its own hidden
`__dso_handle` from `crtbegin.o`: in a shared object it holds its own
address, which is unique per object; in a program it is null.

Both land on one stack in `lib/libc/stdlib/atexit.c`, run last in,
first out by `__cxa_finalize(dso)`:

- `__cxa_finalize(NULL)`, called by `exit(3)`, runs every handler
  still registered.
- `__cxa_finalize(handle)` runs the handlers tied to that object, and
  also the handlers registered *without* an object (by `atexit`, or by
  `__cxa_atexit` with a null handle) whose function lies inside the
  object, found among its loaded segments with `dl_iterate_phdr`.
  After the object is unmapped those functions would no longer exist,
  so they cannot wait for `exit`.  Handlers in the program itself are
  never run early: the program is never unloaded.

A handler entry records which interface registered it (`ah_cxa`), and
that alone decides how it is called: a `__cxa_atexit` handler always
gets its argument, an `atexit` handler gets none.  The handle cannot
decide it, because a null handle is legitimate for both: the C++ ABI
itself says `atexit` registrations are `__cxa_atexit(f, NULL, NULL)`,
and the sanitizer runtimes register their exit handlers with an
argument and a null handle.

What calls `__cxa_finalize(handle)` is the object's own finalizer.
`crtbegin.o`'s `__do_global_dtors_aux`, reached through `DT_FINI`,
calls `__cxa_finalize(__dso_handle)` (if libc provides it), runs any
old-style `.dtors` entries, and deregisters the object's `.eh_frame`.
Its `__finished` flag makes it run once.  So:

- **`dlclose`**: when the last reference goes, `_rtld_unload_object`
  calls the finalizers of every object about to be unmapped, in
  dependency order, and each one's `__do_global_dtors_aux` runs its
  handlers, before the dynamic linker unmaps it.  An object marked
  `DF_1_NODELETE` (`-z nodelete`) is never unloaded.
- **`exit`**: `__cxa_finalize(NULL)` runs the handlers in reverse
  order of registration.  The last one is the first registered:
  `_rtld_exit`, which `___start` registered before `main`, and which
  calls the finalizers of every library still loaded (each one's
  `__cxa_finalize` finds its handlers already run).  Then `exit`
  flushes stdio and calls `_exit`.

The tests are in `tests/libexec/ld.elf_so/t_dlclose_atexit.c`: an
`atexit` handler in a shared object runs at `dlclose`
(`dlclose_atexit`), and so does a `__cxa_atexit` handler with a null
handle, which gets its argument (`dlclose_cxa_atexit_arg`).  The
helper object is `tests/libexec/ld.elf_so/helper_atexit_dso`.

## What keeps an object loaded

Two counts: `refcount` counts the references from every graph of
`dlopen`ed objects an object belongs to, `dl_refcount` only the `dlopen`
calls on the object itself.  `dagmembers` lists what a library opened
with `dlopen` brought with it, and `dldags` the reverse.  `dlclosing`,
`neededrefcount` and `initfinilock` keep an object without references
from being unmapped while a thread still works on it.

```mermaid
classDiagram
  %% level: 2. Parent: the level 1 map (Diagrams). Children: the life of a loaded object, the first call through a PLT entry (below); what exit runs, and in what order (Program startup).
  %% read: libexec/ld.elf_so/rtld.h Obj_Entry, Needed_Entry, Objlist_Entry; rtld.c _rtld_mutex, _rtld_waiter_shared, _rtld_waiter_exclusive; sys/sys/tls.h struct tls_tcb
  class Obj_Entry {
    next
    refcount
    dl_refcount
    relocstate
    dlclosing
    neededrefcount
    initfinilock
    tlsindex
    tlsoffset
  }
  class Needed_Entry {
    name
    obj
    next
  }
  class Objlist_Entry {
    obj
    link
  }
  class tls_tcb {
    tcb_dtv
    tcb_pthread
  }
  class rtld_lock {
    _rtld_mutex
    _rtld_waiter_shared
    _rtld_waiter_exclusive
  }
  Obj_Entry --> Obj_Entry : next, from _rtld_objlist
  Obj_Entry --> Needed_Entry : needed
  Needed_Entry --> Obj_Entry : obj, once loaded
  Obj_Entry --> Objlist_Entry : dagmembers, dldags
  Objlist_Entry --> Obj_Entry : obj
  tls_tcb ..> Obj_Entry : tcb_dtv is indexed by tlsindex
  rtld_lock ..> Obj_Entry : guards every field
```

*Level 2 ([diagrams](Diagrams)).  What does ld.elf_so keep about the
loaded objects?*  `rtld_lock` stands for three variables, not a
structure.

```mermaid
stateDiagram-v2
  %% level: 3. Parent: what ld.elf_so keeps (above). Children: none.
  %% code: libexec/ld.elf_so/rtld.h relocstate OBJRELOC_
  %% read: rtld.c load.c reloc.c; every edge is made with the exclusive lock held
  state "OBJRELOC_NOTYET" as NOTYET
  state "OBJRELOC_READY" as READY
  state "OBJRELOC_DONE" as DONE
  state "OBJRELOC_FAILED" as FAILED
  state "init_called" as INIT
  state "refcount 0, dlclosing > 0" as CLOSING
  state "refcount 0, dlclosing 0" as GARBAGE
  [*] --> NOTYET: #95;rtld_load_object
  NOTYET --> READY: #95;rtld_init_dag, dependencies are loaded
  READY --> DONE: #95;rtld_relocate_objects
  READY --> FAILED: #95;rtld_relocate_objects
  DONE --> INIT: #95;rtld_call_init_functions, lock dropped around each call
  INIT --> INIT: dlopen, dlclose with references left
  INIT --> CLOSING: #95;rtld_unload_object, last reference
  CLOSING --> GARBAGE: finalizers done, lock dropped around each call
  FAILED --> GARBAGE: #95;rtld_unload_object, no finalizers
  GARBAGE --> [*]: munmap, once neededrefcount and initfinilock are 0
```

*Level 3 ([diagrams](Diagrams)).  What is the life of a loaded object,
and what keeps it mapped?*  `dlclosing` protects the object while the
lock is dropped for its finalizers.  A thread that finds an object with
`refcount` 0 waits in `_rtld_wait_for_fini()` until it has gone, and
then loads it afresh: there is no way back from `CLOSING`.

## Thread-local storage

Each object with TLS gets an index and, if it is loaded at start, an
offset in the *static* block that every thread has (`tls.c`).  Variant
II (x86, sparc and others) puts the block below the thread pointer,
variant I (Arm, RISC-V, PowerPC, MIPS and others) above the control
block; ports that define `__HAVE___LWP_SETTCB` bias the pointer.

Beside it stands the **DTV**: an array of block pointers by index, with
a generation in slot 0 and its size in slot -1.  `__tls_get_addr` takes
no lock if the entry is there.  Otherwise `_rtld_tls_get_addr` takes
the exclusive lock, replaces an outdated DTV, and allocates the
module's block on first use.  A library opened later may use the static
block only if it fits in what was reserved and has no initial data,
since the other threads' blocks exist already.  ld.elf_so allocates
with its own `xmalloc.c`: it cannot call the program's `malloc`.

## Threads and the loader's lock

The dynamic linker's state (the object list, reference counts, the
symbol tables it searches) is guarded by one lock of its own, in
`rtld.c`, built on a single word and `_lwp_park(2)`:

- **Shared** for what only reads the state: lazy binding through the
  PLT, `dlsym`, `dladdr`, `dlinfo` and `dl_iterate_phdr`.  The word
  counts the holders.
- **Exclusive** for what changes it: `dlopen`, `dlclose`, thread-local
  storage (a new thread's block, and a module's block on its first use),
  and the exit path.  `fork` holds the lock shared across the system
  call, so the child never inherits it half-changed.  The word holds the
  holder's LWP id and a flag; all signals but `SIGTRAP` are blocked
  while it is held, so a signal handler cannot reenter the linker on
  the same thread.
- A waiter records its LWP id in a waiter slot and parks on the lock
  word; whoever releases the lock unparks it.  There are two single
  slots, `_rtld_waiter_shared` and `_rtld_waiter_exclusive`, not
  queues: a waiter swaps its id in and keeps the id it displaced on its
  stack, and when it wakes it unparks that thread, so the queue is a
  chain through the waiters' stacks.  After entering a slot it looks at
  the lock again before parking, and the releaser stores first and
  reads the slots afterwards, with a full barrier on both sides.  New
  readers may enter while a writer waits; only a reader that has
  already queued defers to it.
- `_rtld_shared_exit()` does nothing while the lock is held
  exclusively: a lookup inside `dlopen` counts as part of it
  (`_rtld_mutex_may_recurse`).  An IFUNC resolver is program code, so
  the shared lock is dropped around it (`_rtld_resolve_ifunc()`), as
  the exclusive one is around constructors.  A thread that asks for
  the lock it already holds exclusively is stopped with "dead lock
  detected" rather than left asleep.

Since the waiter is named by its LWP id, the wakeup must reach every
LWP that can take this lock, and that includes a `vfork(2)` child: it
runs in its parent's memory, so it binds functions lazily against the
parent's lock word, which the parent's other threads may hold
([Threads, processes and tasks](Threads-processes-and-tasks#parking-and-waking-whoever-shares-the-memory)).

**Initializers and finalizers run without the lock.**  A constructor
may call `dlopen`, `dlsym` or anything else, so the exclusive lock is
released around each call, and objects carry finer state that the lock
guards:

- an init/fini lock per object (`initfinilock`, the id of the thread
  running that object's initializers or finalizers); another thread
  that reaches the same object parks until it is done;
- a mark that one thread is loading an object's dependencies
  (`neededrefcount`).  Only one thread at a time does that for any one
  object; others, and `dlclose` of the object, wait.  Two threads
  loading the same dependencies would each take a reference to them,
  and one could end up waiting for a dependency to be unloaded while
  the unloading thread waits for it;
- the generation of the object list (`_rtld_objgen`), raised when
  objects are added and when objects become unreferenced.  A thread
  walking a list of objects to initialise or finalise checks it after
  every call it made without the lock, and starts over when it
  changed: otherwise a library closed meanwhile could have what it
  needs finalised while its own destructor still runs.
- `dlclose` frees every object it can before it waits for one whose
  dependencies another thread is still loading, since that thread may
  be waiting for one of the others to go.

`tests/libexec/ld.elf_so/t_dlclose_thread.c` opens and closes libraries
from many threads and checks that nothing stays loaded afterwards;
`dlclose_order` forces a close in the middle of another thread's
finalizers.  [todo: `dlopen` can return while another thread is still
running the new library's constructors, the dependency handling in
`_rtld_load_needed_objects` is incomplete, and a failure path leaks a
reference ([Backlog](Backlog#netbsd-core-changes), core change 143).]

## ELF notes the kernel reads

A note is a small tagged record in an `SHT_NOTE` section, mapped by a
`PT_NOTE` program header: a name (`"NetBSD"`, `"PaX"`), a type and a
descriptor.  The kernel reads them at `execve` time
(`netbsd_elf_signature` and `netbsd_elf_note` in `sys/kern/exec_elf.c`);
the dynamic linker does not.  The notes it understands include:

- **The NetBSD tag** (`ELF_NOTE_TYPE_NETBSD_TAG`), from `crti.o`
  (`lib/csu/common/sysident.S`), holding the `__NetBSD_Version__` the program was built
  for.  It is how the kernel tells a native program from a foreign
  one: without it, NetBSD's ELF loader declines the file and the next
  emulation, such as [Linux's](Linux-binary-emulation), may claim it.
  The version also gates stricter POSIX rules for programs built after
  they were introduced
  ([Numbered ABI spaces](Numbered-ABI-spaces#stricter-rules-for-new-binaries-aibsd)).
- **The PaX note** (`ELF_NOTE_TYPE_PAX_TAG`), whose descriptor is a
  word of flags that force a PaX feature on or off for this program:
  `MPROTECT`/`NOMPROTECT`, `GUARD`/`NOGUARD` (segvguard),
  `ASLR`/`NOASLR`.
- **The machine-architecture and code-model notes**
  (`ELF_NOTE_TYPE_MARCH_TAG`, `ELF_NOTE_TYPE_MCMODEL_TAG`): the first
  records which variant of the port's architecture the program was
  built for, the second lets a port check the code model
  (`ELF_MD_MCMODEL_CHECK`).

### Several PaX notes in one program

`crti.o` contributes a PaX note with no flags set
(`lib/csu/common/sysident.S`, `.note.netbsd.pax`).  An object that
needs something of the kernel can carry its own: the runtimes of the
sanitizers that map shadow memory at fixed addresses (asan's
`asan_static`, tsan, msan) carry one asking for ASLR off
(`external/bsd/compiler_rt/pax_noaslr.S`), so that every program
linked with them runs without ASLR without being marked by hand.  The
linker merges input sections of the same name, so the program has one
`.note.netbsd.pax` section holding several notes.

The kernel combines them: `netbsd_elf_note` ORs every PaX note's flags
together, and `pax_setup_elf_flags` (`sys/kern/kern_pax.c`) turns the
result into the process's PaX state.  An explicit disable wins:
`pax_aslr_elf_flags_active` turns ASLR off if `NOASLR` is set,
whatever else is.

`paxctl(8)` (`usr.sbin/paxctl/paxctl.c`) treats the notes the same
way.  Listing shows their flags combined.  Changing them changes every
note, in two passes: the first works out each note's new flags and
checks that they make sense (`pax_flags_sane`: not both a feature and
its opposite), the second writes them.  A change that makes sense for
one note but not another therefore leaves the file as it was, instead
of half changed.  The build applies `paxctl` to some programs after
linking (`PAXCTL_FLAGS` in `share/mk/bsd.prog.mk`).

## Seeing it work

- `ldd prog` lists the libraries a program loads and where they were
  found.
- `readelf -d` shows `DT_NEEDED`, the run path, `DT_FLAGS_1`;
  `readelf -r` shows the relocations, COPY ones included;
  `readelf -n` shows the notes, `paxctl prog` the combined PaX flags.
- `LD_BIND_NOW=1 prog` makes every PLT binding happen at startup, so a
  missing function fails at once.
- `LD_DEBUG` traces the dynamic linker's decisions when it is built
  with `-DDEBUG`, as `libexec/ld.elf_so/Makefile` does; `RTLD_DEBUG`
  and `RTLD_DEBUG_RELOC` (off by default) trace relocations.
- gdb reads the link map through `_rtld_debug_state`, so `info
  sharedlibrary` works on a live process and on a core file.

## Source pointers

- `sys/kern/exec_elf.c` — `PT_INTERP`, `elf_load_interp`,
  `elf_populate_auxv`, `netbsd_elf_signature`, `netbsd_elf_note`.
- `sys/kern/kern_pax.c` — `pax_setup_elf_flags`,
  `pax_aslr_elf_flags_active`.
- `libexec/ld.elf_so/arch/x86_64/rtld_start.S` — `.rtld_start`,
  `_rtld_bind_start`.
- `libexec/ld.elf_so/arch/x86_64/mdreloc.c` —
  `_rtld_relocate_nonplt_self`, `_rtld_relocate_nonplt_objects`,
  `_rtld_relocate_plt_lazy`, `_rtld_bind`, `_rtld_setup_pltgot`.
- `libexec/ld.elf_so/rtld.c` — `_rtld`, `_rtld_call_init_functions`,
  `_rtld_call_fini_functions`, `_rtld_initlist_tsort`,
  `_rtld_unload_object`, `_rtld_exit`.
- `libexec/ld.elf_so/reloc.c` — `_rtld_relocate_objects`,
  `_rtld_do_copy_relocation(s)`, `_rtld_relocate_relr`.
- `libexec/ld.elf_so/symbol.c` — `_rtld_find_symdef`,
  `_rtld_symlook_default`, `_rtld_symlook_list`.
- `libexec/ld.elf_so/load.c`, `search.c`, `paths.c`, `headers.c` —
  loading, search paths, dynamic section.
- `lib/csu/arch/x86_64/crt0.S`, `lib/csu/common/crt0-common.c`,
  `lib/csu/arch/x86_64/crtbegin.S`, `lib/csu/common/sysident.S`.
- `lib/libc/stdlib/atexit.c`, `lib/libc/stdlib/exit.c` —
  `__cxa_atexit`, `__cxa_finalize`.
- `usr.sbin/paxctl/paxctl.c`, `external/bsd/compiler_rt/pax_noaslr.S`.
- Tests: `tests/libexec/ld.elf_so/` (`t_dlclose_atexit.c` and many
  more).

See also [Signals and stack unwinding](Signals-and-stack-unwinding):
how a signal handler runs on top of the code it interrupted, and how
an unwinder finds its way back through it, using the `.eh_frame` of
every object the dynamic linker loaded.
