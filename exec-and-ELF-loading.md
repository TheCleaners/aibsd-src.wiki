*Part B8, chapter 2 (The kernel: the user boundary) · previous: [System calls and other numbered ABIs](Numbered-ABI-spaces) · [contents](Home) · next: [The auxiliary vector and CPU features](The-auxiliary-vector-and-CPU-features)*

*placeholder*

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
   read the first page of the file into `ep_hdr`.
2. **Recognize it**: call each exec switch entry's makecmds until one
   accepts.  Makecmds fills the **exec package** (`struct
   exec_package`): the entry point, text and data addresses and sizes,
   the stack limits, the emulation, the interpreter's vnode, and a list
   of **vmcmds**, the steps that will build the address space.
   A script handler replaces the file with its interpreter and starts
   over with the script as an argument.
3. **Copy in** the argument and environment strings from the old
   address space into a kernel buffer (at most `ARG_MAX`, 256 KiB
   together), and compute the layout of the new stack.

Up to here an error returns to the old program.

## Building the new process

`execve_runproc()` commits:

1. Other LWPs of the process are made to exit; exec continues with a
   single thread.
2. The old address space is replaced (`uvmspace_exec()`), or, if it was
   shared with a `vfork(2)` parent, a new one is made and the parent
   is released.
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
- **`PT_INTERP`** names the run-time linker (`/libexec/ld.elf_so`),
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
