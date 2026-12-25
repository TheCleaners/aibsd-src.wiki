*Part C, chapter 6 (Userland foundations) · previous: [The dynamic linker](The-dynamic-linker) · [contents](Home) · next: [C++ runtime libraries](Cxx-runtime-libraries)*


# Program startup: crt0, initializers and finalizers

Between the kernel's jump to user mode and `main`, and again between
`exit` and the end of the process, code runs that no program wrote:
the C start-up files in `lib/csu`, libc's own initialisation, and in a
dynamically linked program the dynamic linker.  This chapter follows a
program through that code: which files the compiler links in, what
`crt0` does, what a static program must do for itself, in which order
initializers and finalizers run, and how the initial thread gets its
thread-local storage.  The dynamic linker's side is in
[The dynamic linker](The-dynamic-linker); the kernel's side, up to the
first user instruction, in [exec and ELF loading](exec-and-ELF-loading).

## The start-up files

The compiler driver puts objects from `/usr/lib` around the program's
own: some before the first object of the link, some after the last.
`lib/csu/common/` holds the parts common to all ports, and
`lib/csu/arch/<arch>/` the assembly each port supplies.

| File | Linked into | What it holds |
|---|---|---|
| `crt0.o` | executables | the entry point `__start` (assembly, per port) and `___start` (`common/crt0-common.c`); the definitions of `environ`, `__progname` and `__ps_strings` |
| `gcrt0.o` | executables built with GCC's `-p` or `-pg` | `crt0.o` compiled with `MCRT0`: it also starts the profiling clock (`monstartup`) and writes `gmon.out` at exit (`_mcleanup`) |
| `crti.o`, `crtn.o` | every executable and shared library, first and last | the head and tail of the `_init` and `_fini` functions in the `.init` and `.fini` sections, so that the code other objects put into those sections between them forms one function; `crti.o` also carries the NetBSD ELF notes (`common/sysident.S`) |
| `crtbegin.o`, `crtend.o` | executables that are not position-independent | the frame of the old `.ctors` and `.dtors` lists, `__dso_handle` (null), the registration of `.eh_frame` with an unwinder that asks for it |
| `crtbeginS.o`, `crtendS.o` | shared libraries and PIEs | the same, position-independent, with `__dso_handle` holding its own address, and a call of `__cxa_finalize(__dso_handle)` from the object's finalizer |
| `crtbeginT.o` | static executables | a link to `crtbegin.o` |

GCC's driver chooses these in `NETBSD_STARTFILE_SPEC` and
`NETBSD_ENDFILE_SPEC` (`gcc/config/netbsd-elf.h`), clang's in
`clang/lib/Driver/ToolChains/NetBSD.cpp`.  `-nostartfiles` leaves them
all out; a program linked that way has no `___start` and must set up
what follows itself.

**Init arrays or `.init`.**  On aarch64, 32-bit Arm, riscv and or1k
the files are built with `HAVE_INITFINI_ARRAY`: constructors live only
in `.init_array`, `crtbegin`'s own start-up function is itself a
constructor (`lib/csu/arch/aarch64/crtbegin.h`), and `crt0` calls no
`_init` or `_fini`.  On the other ports, x86 among them, `crtbegin`
hooks the `.init` and `.fini` sections, runs any old `.ctors` and
`.dtors` lists from there, and `crt0` calls `_init` and registers
`_fini` in addition to the arrays.

## From the entry point to main

The kernel, or the dynamic linker after it has done its work, jumps to
the program's entry point with two values in registers: a cleanup
function to run at exit (the dynamic linker's `_rtld_exit`, or null
when the kernel started a static program) and the address of
`ps_strings`, the record at the top of the stack that says where the
argument and environment vectors are (`struct ps_strings` in
`<sys/exec.h>`).  `__start` moves them into the argument registers of
`___start`; on x86_64 it also aligns the stack to 16 bytes
(`lib/csu/arch/x86_64/crt0.S`).

`___start(cleanup, ps_strings)` (`lib/csu/common/crt0-common.c`) then
does, in this order:

1. **Relocates itself** if the program is a static PIE, on x86_64 and
   i386 (`relocate_self`): with no dynamic linker (`AT_BASE` is 0 in
   the auxiliary vector), it finds its load address from `AT_PHDR`
   and its `PT_PHDR` header and applies its own `RELR` and `RELATIVE`
   relocations.
2. **Records the process's names**: `__ps_strings`, `environ`, and
   `__progname`, the last component of `argv[0]` (empty when there is
   no `argv[0]`).
3. **Runs the preinit array** if there is no dynamic linker.  In a
   dynamic program the dynamic linker has run it already, before any
   library's initializers.
4. **Initialises libc** (`_libc_init`, below).  In a dynamic program
   this call returns at once: libc's constructor ran it when the
   dynamic linker initialised libc.
5. **Resolves the IFUNCs** if there is no dynamic linker:
   `fix_iplta()` or `fix_iplt()` walks the `IRELATIVE` relocations the
   linker gathered between `__rela_iplt_start` and `__rela_iplt_end`
   (`__rel_iplt_*` on ports with REL relocations), calls each resolver
   and stores the address it returns.  On 32-bit Arm the resolver gets
   the `AT_HWCAP` word as its argument, as the dynamic linker passes
   it.
6. **Registers the exit work** with `atexit`: first the cleanup
   function if there is one, then (`gcrt0.o` only) `_mcleanup`, then
   the program's own finalizers (its fini array, and on ports with
   `.fini` its `_fini`).
7. **Runs the program's constructors**: its init array, and on ports
   with `.init` its `_init`.
8. **Calls `exit(main(argc, argv, environ))`.**

Since `atexit` handlers run last in, first out, the registration order
of step 6 decides the order at exit: the program's own finalizers run
before the cleanup function, which finalizes the libraries.

`ps_strings` stays useful after start-up: ps(1) reads another
process's arguments through it (the kernel copies the record in from
the address it keeps in `p_psstrp`, `sys/kern/kern_proc.c`), and
setproctitle(3) changes what ps shows by rewriting it.

## What libc initialises

`_libc_init()` (`lib/libc/misc/initfini.c`) runs once, whichever of
its two callers comes first: `crt0` in a static program, libc's
constructor in a dynamic one.  It:

1. points the static program's `_dlauxinfo()` at the auxiliary vector,
   which follows the environment's terminating null on the stack (a
   dynamic program gets its pointer from the dynamic linker;
   [the auxiliary vector](The-auxiliary-vector-and-CPU-features#the-user-side-_dlauxinfo-elf_aux_info-getauxval));
2. fills the stack-protector canary, `__stack_chk_guard`, with random
   bytes from the `kern.arandom` sysctl (`__guard_setup`);
3. registers the restartable atomic sequences on ports whose atomic
   operations need them (`__libc_atomic_init`,
   `common/lib/libc/atomic/atomic_init_testset.c`);
4. sets up the initial thread's TLS in a static program
   (`__libc_static_tls_setup`, [below](#thread-local-storage-of-the-initial-thread));
5. initialises threads: libpthread's `pthread__init` when the program
   is linked with it, a stub otherwise (`__libc_thr_init`);
6. initialises the locks of the `atexit` list.

## The order of initializers and finalizers

The ELF gABI fixes the order, and NetBSD's start-up code follows it.

**Within one object**, initializers run as

1. `DT_PREINIT_ARRAY`, in array order: the executable only;
2. `DT_INIT`;
3. `DT_INIT_ARRAY`, in array order;

and finalizers as

1. `DT_FINI_ARRAY`, in **reverse** array order;
2. `DT_FINI`.

Finalizers mirror initializers, so a destructor can rely on everything
initialised before its constructor still being there.

**Across objects**, an object's initializers run after those of every
object it depends on (`DT_NEEDED`), and its finalizers before theirs.
In a dynamic program the preinit array runs first, then the libraries'
initializers in dependency order (the dynamic linker's
`_rtld_call_init_functions`), then the program's own initializers from
`crt0`.  So every library a program links with is initialised before
the program's first constructor, and finalized after its last
destructor.  `-z initfirst` (`DF_1_INITFIRST`) moves an object's
initializers ahead of the others' and its finalizers behind
([the dynamic linker's order](The-dynamic-linker#initializers-and-finalizers)).

A static program is one object: its preinit array, `_init` and init
array run in that order from `crt0`, and its fini array and `_fini`
run from the `atexit` handlers `crt0` registered.

C++ objects with static storage duration fit into this through
`__cxa_atexit`: the constructor of such an object runs from an init
array, and the compiler then registers its destructor with
`__cxa_atexit(dtor, object, __dso_handle)`.  Registered after `crt0`'s
own handlers, these destructors run before the program's fini array;
those of a library run from the library's finalizer, which calls
`__cxa_finalize` with the library's handle
([atexit, __cxa_atexit and unloading](The-dynamic-linker#atexit-__cxa_atexit-and-unloading)).

## What exit runs

`exit(3)` (`lib/libc/stdlib/exit.c`) runs, in order, the destructors of
the calling thread's `thread_local` objects
(`__cxa_thread_run_atexit`), every handler on the `atexit` list, last
registered first (`__cxa_finalize(NULL)`), and libc's `__cleanup`,
which flushes the stdio streams; then it calls `_exit(2)`.  In a
dynamically linked program that becomes:

```mermaid
sequenceDiagram
  %% level: 3. Parent: what ld.elf_so keeps about the loaded objects (The dynamic linker). Children: none.
  %% code: lib/libc/stdlib/exit.c exit; lib/libc/stdlib/atexit.c __cxa_finalize; lib/csu/common/crt0-common.c ___start; libexec/ld.elf_so/rtld.c _rtld_exit, _rtld_call_fini_functions; lib/csu/common/crtbegin.c __do_global_dtors_aux
  participant M as main
  participant E as exit, libc
  participant P as program
  participant R as ld.elf_so
  participant L as each library
  M->>E: return value, or exit() called
  E->>E: thread_local destructors of this thread
  E->>P: handlers registered after start-up, last first: C++ static destructors, atexit() calls
  E->>P: its finalizers: the fini array last entry first, then _fini
  E->>R: _rtld_exit (registered by crt0 first, so run last)
  R->>L: finalizers, dependents before their dependencies
  L->>L: its fini array last entry first, then DT_FINI
  L->>E: crtbeginS's finalizer among them: __cxa_finalize(its handle)
  E->>L: its C++ static destructors
  E->>E: __cleanup: flush stdio
  E->>E: _exit
```

*Level 3 ([diagrams](Diagrams)).  In what order do destructors and
finalizers run when a program exits?*  Everything is driven by one
last-in, first-out list: what registered last runs first, and `crt0`
registered the dynamic linker's cleanup before the program's own fini
array, so the libraries are finalized last.  Within a library the
finalizer from `crtbeginS.o`, which calls `__cxa_finalize` for it, sits
at the start of the fini array (or in `DT_FINI`), so it runs after the
library's other finalizers of default priority, and its C++ objects
outlive them.

`_exit(2)` runs none of this, and a signal that kills the process
skips it too, so buffered stdio output of a killed process is lost.

## Thread-local storage of the initial thread

Every thread needs its TLS block before code that touches a
thread-local variable runs.  libc keeps few of its own there (the
locale a thread chose with uselocale(3), the list of `thread_local`
destructors, the profiling buffers), and reads them only once a thread
has asked for them; `errno` is not one: it is a global variable until
the process has a second thread, then a field of the calling thread's
libpthread structure (`__errno()`, `lib/libc/gen/_errno.c`).  The block
holds a copy of the program's `PT_TLS` segment: its initialised part
(`p_filesz` bytes of `.tdata`) followed by zeros up to `p_memsz`
(`.tbss`), aligned as `p_align` requires.  The thread pointer register
locates it:

- **Variant II** (x86, sparc): the block lies just below the thread
  control block (`struct tls_tcb`), whose first word points to itself,
  and the thread pointer points at the control block.  A variable's
  address is the thread pointer minus a constant offset.
- **Variant I** (Arm, aarch64, riscv, PowerPC, MIPS and the other
  ports): the block lies
  just above the control block; ports that define `__HAVE___LWP_SETTCB`
  (riscv, PowerPC, MIPS, m68k) set a thread pointer biased from the
  control block as their ABI wants.

Who builds the block depends on how the program was linked:

- **Dynamic**: the dynamic linker computes every object's offset in
  the static TLS area before it relocates (`_rtld_tls_offset_allocate`),
  because relocations hold those offsets, and allocates the initial
  thread's block after relocating (`_rtld_tls_initial_allocation`),
  because the initial data may itself need relocating
  ([TLS in the dynamic linker](The-dynamic-linker#thread-local-storage)).
- **Static**: there is one module, the program.
  `__libc_static_tls_setup()` (`lib/libc/tls/tls.c`) finds `PT_TLS`
  through `dl_iterate_phdr`, which in a static program reads the
  program headers from `AT_PHDR` and `AT_PHNUM` in the auxiliary
  vector; it allocates the block and control block
  (`__libc_rtld_tls_allocate`, which stands in for the dynamic linker's
  `_rtld_tls_allocate` under the same name), copies the initial data,
  and sets the thread pointer with `_lwp_setprivate(2)` or
  `__lwp_settcb`.  A static program's `__tls_get_addr` is a
  computation from the thread pointer: with one module there is no
  table to search.

Each later thread gets its block from the same `_rtld_tls_allocate`
when `pthread_create` makes it (`lib/libpthread/pthread.c`), and its
thread pointer from the kernel, which sets it from the new LWP's
context (`_UC_TLSBASE`, `lib/libc/arch/*/gen/_lwp.c`) before the thread
runs its first instruction.

## Rules

1. **Nothing before `_libc_init` may touch thread-local storage.**  A
   preinit function of a static program, and any code in the dynamic
   linker, runs before the thread pointer is set, so it must not use a
   thread-local variable.  libc's own reach TLS only after a thread has
   asked for them (`_thread_locale()` in
   `lib/libc/locale/setlocale_local.h`), which keeps ordinary libc
   calls safe there.
2. **Finalizers mirror initializers**: reverse order within an object
   and across objects, so a destructor may use whatever was
   initialised before its constructor ran.  Code with several
   constructors in one object should not depend on more than this.
3. **The program's constructors run after every library's**: a library
   may not assume that the program's constructors have run when its
   own run, and the program may assume every library is initialised.
4. **Work at exit belongs in `atexit` handlers or destructors**, never
   in code after `main` returns: `exit` runs the handlers, `_exit` and
   a fatal signal run nothing.
5. **A static program has no dynamic linker to do its work**:
   relocation of a static PIE, IFUNC resolution, the auxiliary vector
   pointer and the initial TLS block all come from `crt0` and libc, so
   a change to what the dynamic linker does at start-up needs its twin
   in `lib/csu` and `lib/libc/tls`.

## Source pointers

- `lib/csu/common/crt0-common.c` (`___start`, `relocate_self`,
  `fix_iplta`, `fix_iplt`), `lib/csu/common/crtbegin.c`,
  `lib/csu/common/sysident.S`, `lib/csu/arch/*/crt0.S`, `crti.S`,
  `crtn.S`, `crtbegin.S` or `crtbegin.h`, `lib/csu/README`
- `lib/libc/misc/initfini.c` (`_libc_init`, `_dlauxinfo` in static
  programs), `lib/libc/misc/stack_protector.c`
- `lib/libc/tls/tls.c` (static TLS), `libexec/ld.elf_so/tls.c`
- `lib/libc/stdlib/exit.c`, `lib/libc/stdlib/atexit.c`
- `lib/libc/dlfcn/dlfcn_elf.c` (`dl_iterate_phdr` in static programs)
- `gcc/config/netbsd-elf.h` (start and end files),
  `clang/lib/Driver/ToolChains/NetBSD.cpp`
- The ELF gABI, chapter 5, "Initialization and Termination Functions";
  the Itanium C++ ABI, section 3.3.5 (`__cxa_atexit`,
  `__cxa_finalize`); Ulrich Drepper, *ELF Handling For Thread-Local
  Storage* (the two variants)
- `tests/lib/csu/` (`t_crt0`: the order of constructors and
  destructors, dynamic and static; `t_ifunc_static`: IFUNCs in a static
  program; `h_preinit_array.c`), `tests/lib/libc/tls/` (static and
  dynamic TLS)
