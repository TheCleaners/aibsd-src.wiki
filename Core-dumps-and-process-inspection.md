*Part B8, chapter 5 (The kernel: the user boundary) · previous: [Signals and stack unwinding](Signals-and-stack-unwinding) · [contents](Home) · next: [Linux binary emulation](Linux-binary-emulation)*

# Core dumps and process inspection

A debugger needs a process's memory, registers and threads, either
after the process died (a **core dump**) or while it runs (**ptrace**).
Monitoring tools need a cheaper view without stopping anything
(**sysctl** and **procfs**).  This chapter covers how the kernel
writes a core file and what is in it, the ptrace request set and its
stops, and the read-only views (`sys/kern/kern_core.c`,
`core_elf32.c`, `sys_ptrace_common.c`, `sys_process.c`,
`sys/miscfs/procfs/`).

## When a core is written

A signal whose default action is to dump core (`SA_CORE`: `SIGQUIT`,
`SIGILL`, `SIGTRAP`, `SIGABRT`, `SIGFPE`, `SIGBUS`, `SIGSEGV`,
`SIGSYS`, ...) that is not caught ends the process through
`sigexit()` (`sys/kern/kern_sig.c`):

1. The process is marked as dumping (`PS_WCORE`), and every other LWP
   is told to exit and suspended (`lwp_suspend()`); the dumping LWP
   waits until it is the only one running, so memory and registers
   hold still.  It repeats the round (mark every other LWP, then wait
   on `p_lwpcv`) until that holds, since an LWP may have been in the
   middle of something, or new, when it was marked.  Each LWP
   suspends itself on its way out of the kernel, and suspension comes
   before exit there, so the registers stay in place until the dump is
   written ([LWPs](LWPs-their-locks-and-sleep-queues#four-reasons-to-hold-still)).
2. `coredump()` (`sys/kern/kern_core.c`, a module hook) names and
   creates the file, and the executable format's `es_coredump`
   function writes it.
3. The process exits with the signal, and `WCOREDUMP()` tells the
   parent whether a core was written.  The outcome is logged when
   `kern.logsigexit` is set.

**The name** comes from a pattern: the process's own
(`proc.<pid>.corename`, inherited across fork) or the system default
(`kern.defcorename`, `%n.core`).  `%n` is the program name, `%p` the
PID, `%u` the login name, `%t` the start time; a relative name is in
the process's current directory.  The file is created with mode 0600
and truncated, and written through the vnode with the dumping
process's credentials.

**From a debugger** `PT_DUMPCORE` writes a core of a stopped traced
process without killing it, to a name the debugger gives, and gcore(1)
uses it.

## The ELF core format

The core is an ELF file of type `ET_CORE` (`core_elf32.c`, compiled
for 32 and 64 bits; core(5)).  It has no section headers, only
program headers:

- **one `PT_NOTE` segment** with the notes, then
- **one `PT_LOAD` segment per mapped region** of the address space,
  with `p_vaddr` the region's start, `p_memsz` its size, `p_filesz`
  the part actually written, and `p_flags` from its protection.

**Notes**, each an ELF note (`Elf_Nhdr`, name, descriptor):

| Name | Type | Content |
|---|---|---|
| `NetBSD-CORE` | `ELF_NOTE_NETBSD_CORE_PROCINFO` | `struct netbsd_elfcore_procinfo`: the signal and its code, the pending, blocked, ignored and caught signals, PID, parent, process group, session, the real, effective and saved IDs, the program name, the number of LWPs and the LWP that took the signal |
| `NetBSD-CORE` | `ELF_NOTE_NETBSD_CORE_AUXV` | the auxiliary vector the program started with |
| `NetBSD-CORE@<lid>` | `PT_LWPSTATUS` | per LWP: its ID, signal state and name |
| `NetBSD-CORE@<lid>` | `PT_GETREGS` | per LWP: the general registers, as ptrace returns them |
| `NetBSD-CORE@<lid>` | `PT_GETFPREGS` | per LWP: the floating-point and vector registers, where the port has them |

Note types for registers reuse the ptrace request numbers, so a
debugger reads a core and a live process the same way.  A 32-bit
process on a 64-bit kernel gets a 32-bit core with 32-bit register
layouts (`PT32_GETREGS`).  Ports may adjust the ELF header (flags,
machine) through `ELF_MD_COREDUMP_SETUP`.

**Which memory is written.**  `uvm_coredump_walkmap()`
(`sys/uvm/uvm_coredump.c`) goes through the process's map entries and
writes a region unless:

1. it has neither an object nor an anonymous map behind it (never
   touched);
2. it is read-only and has no anonymous pages (program text and
   read-only data, which the executable and libraries already hold);
3. its object is a device;
4. it cannot be read.

For anonymous regions only the pages that exist are written: the
segment ends at the first page never touched (`p_filesz` <
`p_memsz`), and the rest reads as zeros.  Trailing zero bytes of the
last page are trimmed as well.  Segments in the stack region are
marked (`UVM_COREDUMP_STACK`) so ports can treat them specially.  The
map is walked once and the segments recorded first
(`uvm_coredump_getsegs()`), because walking it again while writing
could see entries split.

## ptrace

`ptrace(2)` lets a **tracer** control a **tracee**:

- **Attaching**: `PT_TRACE_ME` (the child asks, typically before
  exec) or `PT_ATTACH` (the tracer asks; the tracee becomes the
  tracer's child for wait(2), its old parent is remembered in
  `p_opptr`, and it gets `SIGSTOP`).  The tracee is marked
  `PSL_TRACED`.
- **Stops**: a traced process stops whenever a signal is about to be
  delivered to it, and the tracer learns of it through `wait()`.
  Debugging events arrive as `SIGTRAP` with a code saying why
  (`TRAP_BRKPT`, `TRAP_TRACE` for a single step, `TRAP_EXEC`,
  `TRAP_CHLD` for fork and vfork, `TRAP_LWP` for thread creation and
  exit, `TRAP_SCE`/`TRAP_SCX` at system-call entry and exit with
  `PT_SYSCALL`).  `PT_GET_SIGINFO` returns the `siginfo` of the stop,
  `PT_GET_PROCESS_STATE` the details of a fork or LWP event.
- **Events** the tracer wants are chosen with `PT_SET_EVENT_MASK`:
  `PTRACE_FORK`, `PTRACE_VFORK`, `PTRACE_VFORK_DONE`,
  `PTRACE_LWP_CREATE`, `PTRACE_LWP_EXIT`.  With fork events, the new
  child starts traced as well and stopped.
- **Resuming**: `PT_CONTINUE` (with a signal to deliver, or 0 to drop
  the one that stopped it, and an address to resume at or 1 for
  "where it was"), `PT_SYSCALL`, the machine-dependent `PT_STEP`,
  `PT_KILL`, `PT_DETACH`.  `PT_SET_SIGPASS` lists signals that pass
  to the tracee without stopping.
- **Threads**: `PT_LWPNEXT` and `PT_LWPSTATUS` walk the LWPs and report
  their state; `PT_SUSPEND` and `PT_RESUME` keep individual LWPs from
  running when the process is continued; register requests take an LWP
  ID in `data`.
- **Memory**: `PT_IO` with a `struct ptrace_io_desc` (`PIOD_READ_D`,
  `PIOD_WRITE_D`, `PIOD_READ_I`, `PIOD_WRITE_I`, `PIOD_READ_AUXV`)
  moves blocks; `PT_READ_*`/`PT_WRITE_*` move one int.  Both go
  through `process_domem()` (`sys/kern/sys_process.c`), which runs
  `uvm_io()` on the tracee's map, so a write to program text breaks
  copy-on-write and changes only the tracee's copy (that is how
  breakpoints are set).
- **Registers**: `PT_GETREGS`/`PT_SETREGS`, `PT_GETFPREGS`/
  `PT_SETFPREGS`, and per-port requests from `PT_FIRSTMACH` on (x86:
  `PT_GETXSTATE` for the AVX state, debug registers).

**Detaching** clears the trace flags, gives the process back to its
old parent (or init if that one is gone), and continues it with the
signal given.  When the tracer exits, its tracees are given back to
their old parents and killed ("orphaned traced process").

## Looking without stopping: sysctl and procfs

**sysctl** gives fixed-size records of every process and thread, which
ps(1), top(1) and fstat(1) use: `kern.proc2` (`struct kinfo_proc2`),
`kern.lwp` (`struct kinfo_lwp`), `kern.proc_args` (arguments,
environment, path), `kern.file2` and `vm.proc.map` (`struct
kinfo_vmentry`, the mappings).  Their layouts only grow at the end so
old binaries keep working.

**procfs** (`mount -t procfs proc /proc`, `sys/miscfs/procfs/`) shows
each process as a directory `/proc/<pid>`: `status`, `cmdline`,
`environ`, `auxv`, `map` (and Linux's `maps`), `fd/`, `cwd`, `exe`,
`stat`, `statm`, `task/`, and for debuggers `mem`, `regs`, `fpregs`
and `note`.  Mounted with `-o linux` it adds the Linux files
(`cpuinfo`, `meminfo`, `loadavg`, `mounts`, `uptime`, ...) that Linux
programs under emulation expect.  `mem` reads and writes go through
the same `process_domem()` as `PT_IO`.

## Rules

1. Stop every other LWP before reading a process's memory and
   registers for a core; a core is a snapshot of one moment.
2. Register notes and ptrace requests share layouts; a port that
   changes one changes both.
3. Write to another process's memory only through `uvm_io()` on its
   map (`process_domem()`), never through a mapping of one's own.
4. New process information goes into sysctl records by appending
   fields.

## Source pointers

- `sys/kern/kern_sig.c` (`sigexit`), `kern_core.c` (`coredump`,
  `coredump_buildname`), `core_elf32.c`, `core_elf64.c`,
  `sys/uvm/uvm_coredump.c`, `sys/sys/exec_elf.h` (note types)
- `sys/kern/sys_ptrace.c`, `sys_ptrace_common.c`, `sys_process.c`,
  `sys/sys/ptrace.h`, `sys/arch/*/include/ptrace.h`
- `sys/kern/kern_proc.c` (`kern.proc2`, `kern.lwp`), `sys/sys/sysctl.h`
- `sys/miscfs/procfs/`
- core(5), ptrace(2), mount_procfs(8), gcore(1), sysctl(7)
