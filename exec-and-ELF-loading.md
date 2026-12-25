*Part B8, chapter 3 (The kernel: the user boundary) · previous: [System-call arguments and translation layers](System-call-arguments-and-translation) · [contents](Home) · next: [The auxiliary vector and CPU features](The-auxiliary-vector-and-CPU-features)*

# exec and ELF loading

`execve(2)` replaces the program a process runs: the same process,
PID, open files (except close-on-exec ones) and credentials (changed
only for set-ID programs), but a new address space built from an
executable file.  This chapter follows the kernel through it, from the
path to the first user instruction, and describes the ELF loader that
does most of the work.  The auxiliary vector the loader leaves on the
stack is in
[The auxiliary vector and CPU features](The-auxiliary-vector-and-CPU-features);
the system-call numbering in
[System calls and other numbered ABIs](Numbered-ABI-spaces).

## The exec switch

The kernel knows executable formats through the **exec switch**,
`execsw[]` (`sys/sys/exec.h`, `sys/kern/kern_exec.c`).  Each entry
(`struct execsw`) gives the size of header it needs, a **makecmds**
function that recognizes the format and plans the address space, an
optional **probe** that decides which emulation the file is for, the
emulation (`struct emul`: system-call table, signal trampoline,
register set-up), and functions to copy the arguments out, set up the
stack and dump core.  Entries come from the kernel and from modules
(`exec_add()`), sorted by priority: native ELF first, generic and
emulated formats after it, `#!` scripts (`exec_script.c`) anywhere.
A format that does not recognize the header returns `ENOEXEC` and the
next is tried.

## Before the point of no return

`execve_loadvm()` does everything that can still fail without harm:

1. **Find the file** (`check_exec()`): look the path up (or take the
   descriptor's vnode for `fexecve(2)`), require a regular file, execute
   permission (`VOP_ACCESS(VEXEC)`) and a mount without `noexec`, then
   read the start of the file into `ep_hdr`: `exec_maxhdrsz` bytes, the
   largest header size (`es_hdrsz`) of all registered formats,
   recomputed when a format is added or removed.
2. **Recognize it**: call each exec switch entry's makecmds until one
   accepts.  Makecmds fills the **exec package** (`struct
   exec_package`): the entry point, text and data addresses and sizes,
   the stack limits, the emulation, the interpreter's vnode, and a list
   of **vmcmds**, the steps that will build the address space.
   A script handler replaces the file with its interpreter and starts
   over with the script as an argument.  If no format accepts the file,
   `exec_autoload()` loads the modules of class exec and the first
   phase is tried again, unless no module was loaded in between
   (`module_gen`).
3. **Copy in** the argument and environment strings from the old
   address space into a kernel buffer (at most `ARG_MAX`, 256 KiB
   together), and compute the layout of the new stack.

Up to here an error returns to the old program.

Two locks are held across both phases: `p_reflock` as writer, which
keeps debuggers and procfs out, and `exec_lock` as reader, so that no
exec format or emulation is unloaded meanwhile.  Everything that can
fail for an ordinary reason comes before the old address space goes;
the vmcmds are a list so that the format code can decide without
having changed anything.

```mermaid
flowchart TD
  %% level: 2. Parent: the level 1 map (Diagrams). Child: from execve to main (below).
  %% read: sys/kern/kern_exec.c execve_loadvm, check_exec, exec_autoload, execve_runproc; sys/kern/exec_script.c; sys/kern/exec_elf.c
  A["execve_loadvm: p_reflock writer, exec_lock reader"]
  B["check_exec: namei, VOP_ACCESS, VOP_OPEN, vn_rdwr"]
  C{"es_makecmds of each execsw"}
  S["exec_script_makecmds: check_exec for the interpreter"]
  E["exec_elf_makecmds: exec_package and vmcmds"]
  L["exec_autoload"]
  I["copyinargs"]
  R["execve_runproc: uvmspace_exec, the old image goes"]
  V["execve_dovmcmds"]
  O["copyoutargs, e_setregs"]
  X["error returned to the old program"]
  K["exit1 with SIGABRT"]
  A --> B --> C
  C -- "a script" --> S --> B
  C -- "ELF" --> E --> I --> R --> V --> O
  C -- "ENOEXEC" --> L -- "new modules: retry" --> A
  L -- "nothing new" --> X
  I -- "E2BIG, EFAULT" --> X
  V -- "error" --> K
```

*Level 2 ([diagrams](Diagrams)).  What are the stages of exec?*  The
step into `execve_runproc` is the point of no return: errors above it
go back to the caller, errors below it end the process.

## Building the new process

`execve_runproc()` commits:

1. Other LWPs of the process are made to exit; exec continues with a
   single thread.
2. The old address space is replaced (`uvmspace_exec()`), or, if it was
   shared with a `vfork(2)` parent, a new one is made.  The parent is
   woken later, after `credexec()` and just before the vmcmds run: until
   then the child touches no user memory, which lets x86 switch its page
   tables lazily, and then `sched_vforkexec()` gives the parent its CPU
   back and moves the child elsewhere.  Also dropped here: the robust
   futex list of the remaining LWP (`futex_release_all_lwp()`), its
   lwpctl page, restartable sequences, profiling, and the lazily saved
   FPU state (`pcu_discard_all()`).  `PK_POSIXSTRICT` is set from the
   version in the program's NetBSD note
   ([Numbered ABI spaces](Numbered-ABI-spaces)).
3. The current directory state, descriptors (`fd_closeexec()` closes
   close-on-exec descriptors) and signal handlers (`execsigs()`: caught
   signals revert to default) are reset; POSIX timers are freed.
4. Credentials change for set-user-ID and set-group-ID files
   (`credexec()`), and the process is marked set-ID.
5. **The vmcmds run** (`execve_dovmcmds()`), mapping the program's
   segments, the interpreter's segments, zero-filled bss and the stack.
6. **The stack is filled** (`copyoutargs()`, the format's copyargs):
   from the stack pointer up, `argc`, the `argv` pointers and a null,
   the `envp` pointers and a null, the auxiliary vector, then the
   strings themselves; `ps_strings` at the top records where argv and
   envp are, for ps(1).
7. The registers are set (`e_setregs`): the program counter to the
   entry point (the interpreter's, for a dynamic program), the stack
   pointer to `argc`.  The emulation's signal trampoline
   ([Signals and stack unwinding](Signals-and-stack-unwinding#delivering-a-signal-on-x86_64))
   is mapped.
8. Listeners are told: kqueue's `NOTE_EXEC`, ktrace, exec hooks.

An error after the old address space is gone cannot return to the
old program; the process exits as if killed by `SIGABRT`.

## The ELF loader

`exec_elf_makecmds()` (`sys/kern/exec_elf.c`, compiled once for
32-bit and once for 64-bit ELF) reads the ELF header and the program
headers and plans:

- **`PT_LOAD`** segments become vmcmds (`elf_load_psection()`).
  Segments aligned to pages are mapped from the file
  (`vmcmd_map_pagedvn`, copy-on-write for writable data); the part of
  the last page past the file data is zeroed and the bss beyond it
  mapped as anonymous zero memory (`vmcmd_map_zero`).  Unaligned
  segments are read in (`vmcmd_map_readvn`).
- **`PT_INTERP`** names the run-time linker: programs linked by GCC
  name `/usr/libexec/ld.elf_so`, programs linked by clang
  `/libexec/ld.elf_so`, and both files exist
  ([The dynamic linker](The-dynamic-linker)); it is
  loaded by `elf_load_interp()` as a second, position-independent
  image; the program's entry point is kept in the auxiliary vector for
  it (`AT_ENTRY`), and execution starts in the linker.
- **`ET_DYN`** executables (position-independent executables) are
  placed at an offset chosen by `elf_placedynexec()`, randomized when
  ASLR is on; the interpreter gets its own random offset.
- **Notes** (`PT_NOTE`, `netbsd_elf_note()`) identify a NetBSD binary
  and its OS version, the machine architecture variant, and PaX flags
  that turn ASLR, `mprotect` restrictions and segvguard on or off for
  this program.  Binaries without a NetBSD note are offered to the
  emulations' probes (Linux, for example).

The executable's vnode is marked as text (`vn_marktext()`): while it
is being run, opening it for writing fails with `ETXTBSY`, and opening
it for writing first makes the exec fail the same way.

**PaX** (`sys/kern/kern_pax.c`, `security.pax.*` sysctls) adds address
space layout randomization of the stack, the mmap area, PIE and
interpreter bases, and `mprotect` and segvguard policies, global or per
program through the notes and paxctl(8).

## From the entry point to main

`_start` in crt0 calls `___start` with two values that the loader or
the kernel left: a cleanup function (the loader's `_rtld_exit`; null in
a static program) and `ps_strings`.  A static program does here what
the loader does for a dynamic one: it relocates itself if it is
position-independent, runs its preinit array, sets up TLS
(`_libc_init()`), and resolves its IFUNCs (`fix_iplt()`).  In a dynamic
program `_libc_init()` has already run as libc's constructor and
returns at once.  The loader's cleanup is registered with `atexit`
first and the program's fini array second, so at exit the program's
destructors run before those of the libraries.

```mermaid
sequenceDiagram
  %% level: 3. Parent: the stages of exec (above). Children: none.
  %% read: sys/kern/kern_exec.c, libexec/ld.elf_so/rtld.c _rtld, lib/csu/common/crt0-common.c ___start, lib/libc/misc/initfini.c
  participant K as kernel
  participant R as ld.elf_so
  participant L as libraries
  participant C as crt0
  participant M as program
  K->>K: execve_runproc: uvmspace_exec, credexec
  K->>K: execve_dovmcmds, copyoutargs, e_setregs
  K->>R: first user instruction, stack with argc, argv, envp, auxv
  R->>R: relocate itself, _rtld_init
  R->>R: _rtld_load_needed_objects
  R->>R: _rtld_tls_offset_allocate per object
  R->>R: _rtld_relocate_objects, _rtld_do_copy_relocations
  R->>R: _rtld_tls_initial_allocation
  R->>M: _rtld_call_preinit_functions
  R->>L: _rtld_call_init_functions, needed ones first
  Note over L: libc's constructor runs _libc_init
  R->>C: jump to the entry point with _rtld_exit and ps_strings
  C->>C: _libc_init returns at once
  C->>C: atexit(_rtld_exit), atexit(_finiarray)
  C->>M: _initarray: the program's constructors
  C->>M: main
  M-->>C: return value
  C->>C: exit
```

*Level 3 ([diagrams](Diagrams)).  In what order do kernel, loader and
libc run between `execve` and `main`?*  Inside the loader, TLS offsets
come before relocation, because relocations contain them, and the TLS
block after it, because its initial data may need relocating.  In a
static program the kernel jumps to crt0, which does the loader's part
itself ([Program startup](Program-startup)).

## Rules

1. Anything that can fail belongs before the point of no return.
2. A new format is an exec switch entry with a makecmds that rejects
   everything not its own with `ENOEXEC` and plans the address space
   only through vmcmds.
3. The kernel never interprets the program beyond its headers; dynamic
   linking, relocations and constructors are the run-time linker's
   work.
4. Arguments are copied in once, then out; never read the old address
   space after it is gone.

## Source pointers

- `sys/kern/kern_exec.c` (`execve1()`, `execve_loadvm()`,
  `check_exec()`, `execve_runproc()`, `copyargs()`), `sys/sys/exec.h`
- `sys/kern/exec_elf.c`, `exec_elf32.c`, `exec_elf64.c`,
  `exec_subr.c` (vmcmds), `exec_script.c`, `kern_pax.c`
- `libexec/ld.elf_so/`
- execve(2), elf(5), paxctl(8), security(7)
