*Part B10, chapter 1 (The kernel: observability and debugging) · previous: [Booting and kernel modules](Booting-and-kernel-modules) · [contents](Home) · next: [Exporting state and events](Exporting-state-and-events)*

# Debugging the kernel

A kernel bug seldom fails where it was made.  A use-after-free
corrupts another subsystem's data and panics there, minutes later.  A
lock taken in the wrong context deadlocks only under load.  A race
shows up once a week.  Debugging the kernel is therefore mostly the
work of closing the distance between the symptom and the cause, and
the tools in this chapter exist for that:

- checks compiled into the kernel, which turn a silent violation into
  an immediate stop at the place it happens;
- the in-kernel debugger, ddb, and crash dumps, which let you examine
  the machine as it was when it stopped;
- tracing, which records what the kernel did on the way.

The chapter follows the path a newcomer takes, from a panic message to
the line of code at fault.  It begins with what the kernel does when
it stops, then how to read what it printed and how to find the source
line behind an address.  ddb, crash dumps, the debug options and
tracing follow, then where to run a kernel under test, and last, four
worked procedures.  The rules that the checks enforce (contexts, lock
rules, memory) are explained in
[Execution contexts](Execution-contexts-and-deferred-work),
[Locks and synchronization](Locks-and-synchronization) and
[Kernel memory allocation](Kernel-memory-allocation).

## The method

Every kernel debugging session answers three questions, in order.

1. **What was violated?**  The panic message, the sanitizer report or
   the assertion text says which rule broke: a NULL pointer, a lock
   held where none may be, memory used after it was freed.
2. **Where?**  The first frames of the backtrace name the function
   and the instruction.  An address becomes a source line through the
   kernel's debug information.
3. **How did it get there?**  The lower frames say how control
   reached that point, and so which context the code ran in.  The
   state in memory (the object, its lock, its reference count, who
   else was running) says why the rule broke.  This is the hard part,
   and it is where ddb, dumps and traces earn their keep.

A bug you can reproduce is half solved.  If it happens once, keep the
dump.  If it happens often, rebuild with the checks that catch its
class (`LOCKDEBUG` for lock misuse, KASAN for memory, KCSAN for races)
so that the next occurrence stops at the cause rather than at the
symptom.

## When the kernel stops

### `panic()`

`panic(fmt, ...)` is how the kernel responds to a state it cannot
continue from.  `vpanic()` (`sys/kern/subr_prf.c`) does the following,
in order:

1. **It claims the panic for this CPU** (`paniccpu`, set with an
   atomic compare-and-swap).  Another CPU that panics at the same time
   spins forever, so the state of the first panic is the one kept.  A
   second panic on the same CPU is allowed through, so a panic inside
   the panic path still reports itself.
2. **It binds the current thread and marks every CPU offline** for
   scheduling, and takes no locks while doing so.  The locks the
   broken state holds stay held, and nothing new gets scheduled.  The
   machine is frozen as close to the failure as possible.
3. **It prints** `panic: ` and the message to the console and the
   kernel message buffer.
4. **With `DDB`, it calls `db_panic()`** (`sys/ddb/db_panic.c`), which
   prints a backtrace (unless `ddb.dumpstack` is 0) and enters the
   debugger (unless `ddb.onpanic` is 0 or less).
5. **It reboots with `RB_DUMP`** when `kern.dump_on_panic` is set (the
   default), so a crash dump is written first.  A panic while that is
   under way skips the dump.

Assertions end here too.  A failed `KASSERT(e)` calls `kern_assert()`
with the text `kernel diagnostic assertion "e" failed: file "...",
line N` (`__KASSERTSTR` in `sys/lib/libkern/libkern.h`), which
panics.  Without `DIAGNOSTIC`, `KASSERT(e)` becomes
`((void)sizeof((long)(e)))`.  The expression is still compiled, so an
assertion that no longer compiles breaks every kernel and not just
the debug ones, but nothing is evaluated.

### Faults, double faults and NMIs

A fault in kernel mode that the kernel did not expect (anything except
the `copyin` family's faults on user addresses, see
[Kernel memory allocation](Kernel-memory-allocation#user-memory-copyin-and-copyout))
takes a different path.  On amd64, `trap()`
(`sys/arch/amd64/amd64/trap.c`) prints the trap with `trap_print()`
and calls `kdb_trap()`.  That enters ddb *at the faulting
instruction*, before any panic, as long as `ddb.onpanic` is set.
Leaving ddb with `continue` then calls `panic("trap")`.  So ddb's
first view is the faulting state itself, with the registers as they
were.

Two traps cannot use the normal path, and amd64 gives each its own
per-CPU stack through the TSS's interrupt stack table
(`cpu_init_tss()` in `sys/arch/amd64/amd64/machdep.c`):

- A **double fault** is a fault raised while the CPU is delivering
  another one.  The usual cause is a kernel stack overflow.  The
  thread's stack runs into the red-zone page below it, the page fault
  cannot push its frame onto that page, and the CPU raises a double
  fault instead.  Because the handler (`doubletrap()`) runs on a stack
  of its own, it can still print the trap and enter ddb.  A
  `lowest kstack` value close to `rsp` in its output confirms the
  overflow.
- An **NMI** (non-maskable interrupt) arrives even when the CPU has
  every interrupt blocked.  `nmitrap()` first offers it to registered
  handlers (`nmi_dispatch()`, for example performance counters).  If
  none claims it, it prints `NMI ... going to debugger` and enters
  ddb.  That makes an NMI the way into a CPU stuck in a loop with
  interrupts off ([A hang with no panic](#a-hang-with-no-panic)).
  An NMI delivered to every CPU at once (from a hypervisor, a
  management controller or a watchdog) sends all of them into
  `kdb_trap()`.  One CPU owns ddb; the others wait in `ddb_suspend()`
  and return through their own trap frames when the owner continues.
  `ddb_suspend()` stops waiting once no CPU owns ddb, so a ddb IPI
  that a CPU takes late, after the session has ended, does not pause
  it for good.  Only the owner prints `NMI ... going to debugger`
  (aiBSD).

The debug exception (single-step and hardware watchpoints) and the
IPI with which ddb stops the other CPUs (`lapic.c`) have IST stacks
of their own as well.

## Reading a panic, frame by frame

Here is a schematic page fault in a driver's ioctl handler, as the
console shows it (addresses shortened):

```
fatal page fault in supervisor mode
trap type 6 code 0 rip 0xffffffff8123a6f4 cs 0x8 rflags 0x10246 cr2 0x18 ilevel 0 rsp 0xffffc...e40
curlwp 0xffff...c00 pid 412.412 lowest kstack 0xffffc...2c0
kernel: page fault trap, code=0
Stopped in pid 412.412 (foo_tool) at   foo:foo_ioctl+0x5a:  movq 0x18(%rax),%rdx
db{0}> bt
foo_ioctl() at foo:foo_ioctl+0x5a
cdev_ioctl() at netbsd:cdev_ioctl+0xb1
spec_ioctl() at netbsd:spec_ioctl+0x7e
VOP_IOCTL() at netbsd:VOP_IOCTL+0x41
vn_ioctl() at netbsd:vn_ioctl+0xa6
sys_ioctl() at netbsd:sys_ioctl+0x5c3
syscall() at netbsd:syscall+0x1ec
--- syscall (number 54) ---
```

Line by line:

- **`fatal page fault in supervisor mode`.**  The trap's name and the
  mode it happened in come from `trap_print()`.  Supervisor mode means
  the kernel faulted, so this is a kernel bug and not a user program
  touching bad memory.
- **`trap type 6 code 0 rip ... cr2 0x18 ilevel 0`.**  Type 6 is
  `T_PAGEFLT`.  `rip` is the faulting instruction.  `cr2` is the
  address the kernel tried to touch: `0x18` is a NULL pointer plus a
  structure offset, and the offset usually names the field.  The page
  fault error code (`code`) says whether it was a read or a write and
  whether the page was present.  `ilevel` is the CPU's interrupt
  priority level at the time.  0 (`IPL_NONE`) means nothing was
  masked.  Anything higher means the code ran in a soft or hard
  interrupt or under a spin mutex, and so must not sleep.
- **`curlwp ... pid 412.412 lowest kstack ...`.**  This shows the
  thread whose stack was in use, as process and LWP ID, and the bottom
  of its kernel stack.  When `rsp` is close to `lowest kstack`, the
  stack overflowed.  In a hard interrupt, `curlwp` is the thread that
  was interrupted.
- **`Stopped in pid 412.412 (foo_tool) at foo:foo_ioctl+0x5a: movq
  0x18(%rax),%rdx`.**  ddb's own summary: the location as
  `module:symbol+offset`, then the instruction it disassembled there.
  The module is `netbsd` for the kernel itself, or the name of a
  loaded module.  The instruction confirms the reading: a load from
  offset `0x18` of whatever `%rax` points to, and `%rax` was NULL
  (`show registers` would show it).
- **The backtrace**, innermost first.  Each line is `function() at
  module:function+offset`, printed by `db_stack_trace_print()` in
  `sys/arch/x86/x86/db_trace.c`.  The offsets of the outer frames are
  *return addresses*: they point at the instruction after the call.
  The call itself is the instruction just before, which matters when
  you look the line up.
- **`--- syscall (number 54) ---`.**  This is a boundary in the stack,
  printed by `db_nextframe()` in `sys/arch/amd64/amd64/db_machdep.c`.
  It marks where a system call (54 is `ioctl`), a trap (`--- trap
  (number 6) ---`) or an interrupt (`--- interrupt ---`) entered the
  kernel.  Frames below an `interrupt` line belong to whatever was
  interrupted.  The frames above it ran in interrupt context.

So this trace reads: a process called ioctl(2), and the call went
through the file layer, the vnode layer and the device switch to the
driver.  The driver loaded a field at offset `0x18` through a NULL
pointer.  The context is thread context, in a system call (the
bottom frame says so), so the fix is in `foo_ioctl()`'s assumptions
about a pointer it was handed or looked up.

Panics that come from `panic()` rather than from a trap print
`panic: <message>`, then `cpu0: Begin traceback...`, the trace (up to
`ddb.panicstackframes` frames), and `cpu0: End traceback...`.  The top
frames are then `vpanic()` and `panic()` (or `kern_assert()` for an
assertion); the interesting frame is the first one below them.

## From an address to a source line

ddb knows symbols but not source lines: the kernel carries only its
symbol table (`ksyms`), not DWARF.  To turn `foo_ioctl+0x5a` into a
file and line you need the kernel's debug information, which the build
produces when the configuration has `makeoptions DEBUG="-g"` (on in
amd64 `GENERIC`, because CTF is made from it) or `MKDEBUGKERNEL=yes`.
The link then leaves three files in the kernel build directory
(`SYSTEM_LD_TAIL_DEBUG` in `sys/conf/Makefile.kern.inc`):

- `netbsd.gdb`, the kernel with full symbols and DWARF;
- `netbsd-<CONFIG>.debug`, the debug information alone, compressed;
- `netbsd`, the kernel you boot, with the debug sections removed and a
  `.gnu_debuglink` pointing at the `.debug` file.

The files must come from the same build as the kernel that crashed;
debug information from another build gives plausible but wrong
lines.  To compile only a few files with `-g` and leave the rest
lean, list them in `DEBUGLIST` (`COPTS.<file>+= -g`).  The same
makefile always builds `debugsyms.c` with `-g`, so gdb has the core
types even in a kernel without full debug information.

With the files in hand:

```
$ gdb netbsd.gdb
(gdb) list *(foo_ioctl+0x5a)        # the source around the fault
(gdb) info line *(cdev_ioctl+0xb1)  # the line of a return address
(gdb) disassemble /s foo_ioctl      # instructions interleaved with source
$ addr2line -f -i -e netbsd.gdb 0xffffffff8123a6f4
```

Two details:

- **Look up return addresses minus one.**  For the outer frames,
  `function+offset` is the instruction after the call.  When the call
  is a function's last statement, the following instruction can
  belong to the next line, or to inlined code.  `info line
  *(cdev_ioctl+0xb0)` (one less) gives the call's own line.  `-i`
  makes `addr2line` print the chain of inlined functions, which in an
  optimized kernel is often where the bug lives.
- **For a module, use the module's own file.**  A symbol plus an
  offset does not depend on where the module was loaded.  So
  `gdb foo.kmod` (built with `-g`) and `list *(foo_ioctl+0x5a)` work
  without knowing the load address.  To use absolute addresses in a
  dump or a live kernel, load the module's symbols at its load
  address.  The `modload` gdb script in `sys/gdbscripts` walks
  `module_list` and issues the matching `add-symbol-file` command for
  each loaded module.

Inside ddb, `sifting <string>` searches the symbol table for names
containing the string (`sifting /F` marks each symbol's kind), and
`x/i <address>` disassembles.  ddb's expressions take symbols,
registers (`$rax`) and arithmetic, so `x/i foo_ioctl+0x50,8` shows the
instructions leading up to the fault.

CTF is the other kind of debug information the kernel carries.  It
holds the C types of every function and structure, small enough to
load into the running kernel, and no line numbers.  DTrace uses it to
print arguments and structures
([CTF: type data for DTrace](CTF-type-data-for-DTrace)).  For source
lines, DWARF in `netbsd.gdb` is the only source.

## ddb, the in-kernel debugger

`options DDB` (in `GENERIC`) compiles a small debugger into the
kernel.  It runs on the machine that failed, uses the console for
input and output, and needs no second machine.  While it runs, the
other CPUs are stopped (`db_suspend_others()`) and interrupts are off,
so the state you look at does not change under you.

### Getting in

ddb is entered:

- **on a panic or an unexpected kernel fault**, as described above,
  unless `ddb.onpanic` is 0 or less;
- **from the console**: `Ctrl-Alt-Esc` on a PC keyboard, or a BREAK
  on a serial console, on amd64 (ddb(4) lists the sequence on each
  port).  The sequence is `hw.cnmagic` (cnmagic(9)) and can be
  changed, and `ddb.fromconsole=0` refuses it, which servers with
  noisy serial lines want;
- **on an NMI** that no handler claims;
- **on demand from code**, by calling `Debugger()`, or from user space
  with `sysctl -w debug.crashme_enable=1` and then
  `sysctl -w debug.crashme.ddb=1` (the crashme nodes in
  `sys/kern/kern_crashme.c` are compiled into every kernel and stay
  disabled until `debug.crashme_enable` is set).

The prompt is `db{N}>`, where N is the CPU you are on.

### The knobs

The `ddb.*` sysctls (`sys/ddb/db_variables.c`) decide what happens on
the way in.  Most also have a kernel option that sets the default.

| sysctl | Default | Effect |
|---|---|---|
| `ddb.onpanic` | 1 (`DDB_ONPANIC`) | 1: enter ddb on a panic.  0: print a backtrace and reboot (and dump).  -1: reboot without the backtrace.  Unattended machines want 0, so they come back with a dump instead of waiting at a prompt. |
| `ddb.fromconsole` | 1 (`DDB_FROMCONSOLE`) | allow the break sequence |
| `ddb.commandonenter` | empty (`DDB_COMMANDONENTER`) | commands run on every entry, separated by `;` |
| `ddb.dumpstack` | 1 | print a backtrace on panic |
| `ddb.panicstackframes` | 65535 | at most this many frames on panic, so that the top of the trace does not scroll off a glass console |
| `ddb.tee_msgbuf` | 0 (`DDB_TEE_MSGBUF`) | copy ddb's output into the message buffer, which a crash dump keeps |
| `ddb.lines`, `ddb.maxwidth` | | the pager, and the line width |

`ddb.commandonenter` makes ddb script itself.  amd64 `GENERIC` sets
`trace;show registers`, so every console log of a panic already holds
the stack and the registers.  A machine that is expected to hang and
whose console is logged can collect everything at once, with
`ddb.onpanic=1` and
`ddb.commandonenter="bt;show registers;ps /l;show all locks/t;show all tstiles/t"`.
Then `sync` dumps and reboots.

### The commands that matter

Numbers are read in the current radix, hexadecimal by default.
Prefix decimal with `0t` (`bt/t 0t412`).  Most commands take
modifiers after a slash.

**Where things are**

| Command | Shows |
|---|---|
| `bt` (`trace`) | the current thread's stack |
| `bt/a <lwp>` | the stack of the LWP at that address (`ps /l` lists the addresses) |
| `bt/t <pid>` | the stack of a process's thread |
| `bt/l` | also copies the trace into the message buffer |
| `ps` (`show all procs`) | processes; `/l` LWPs with state, CPU and address, `/w` wait channels and messages, `/a` the addresses of proc, u-area and vmspace |
| `show proc <pid>` | one process and its LWPs; `>` marks those running on a CPU |
| `show registers` | the registers at entry |
| `machine cpu <n>` | switch to another CPU (x86 with `MULTIPROCESSOR`), so `bt` and `show registers` show what it was doing |

**Locks and waits**

| Command | Shows |
|---|---|
| `show all tstiles` (`/t` with the holder's stack) | every LWP blocked on an adaptive mutex or rwlock, the lock, its type and its **owner**.  It works without `LOCKDEBUG`, because it asks each lock's sync object for the owner. |
| `show sleepq` | the contents of a sleep queue |
| `show all locks` (`/t` with stacks) | every lock held, by whom (`LOCKDEBUG` only) |
| `show lock <addr>` | one lock's state and holder (`LOCKDEBUG` only) |
| `show lockstats` | `LOCKDEBUG`'s counts of locks of each kind |
| `show callout` | every callout in use and its function |

**Memory**

| Command | Shows |
|---|---|
| `whatis <addr>` | what the address is: an LWP's stack, a pool item (`0x... is <base>+<off> in POOL 'kmem-00064' (allocated)`, or `free`/`cached`), a vmem arena, a map entry, or a module (`lwp_whatis()`, `pool_whatis()`, `vmem_whatis()`, `uvm_whatis()`, `module_whatis()`) |
| `x/<fmt> <addr>,<n>` (`examine`) | memory as bytes, words, quads (`/q`), addresses as symbols (`/a`), strings (`/s`) or instructions (`/i`) |
| `print/x <expr>` | an expression |
| `show all pools /s` | every pool's sizes and counts, one line each; `show pool <addr>` one pool |
| `show uvmexp` | UVM's counters: free pages, paging activity |
| `show map <addr>` (`/f` in full) | a `vm_map`, for example a process's (`ps /a` gives the vmspace) |
| `show vnode`, `show buf`, `show mount`, `show page`, `show object` | the structures behind file systems and paging |

**The rest**

| Command | Does |
|---|---|
| `dmesg` | the message buffer, including what scrolled away |
| `show panic` | the panic message |
| `show event` | `evcnt(9)` counters; interrupts that stopped counting point at a dead device |
| `show module` | loaded modules and their addresses |
| `show kernhist` | kernel histories ([below](#kernel-histories)) |
| `call <function>(<args>)` | calls a kernel function, for example `call heartbeat_dump` |
| `break`, `step`, `next`, `continue`, `watch` | breakpoints, single-stepping and watchpoints on a live kernel |
| `sync` | syncs, writes a crash dump and reboots; the usual way out once you have looked |
| `reboot` | reboots without a dump |

Keep one rule in mind: ddb reads memory exactly as the CPUs left it.
A structure that another CPU was in the middle of updating may look
inconsistent.  That is evidence, not a ddb error.

### On a serial console

The console that shows ddb should be one that does not depend on the
failing system.  A framebuffer console is drawn by a graphics driver,
and when that driver, or the memory under it, is the thing that broke,
the panic never reaches the screen.  A serial console is driven by
polling a UART, it works with interrupts off, and the other end can
log everything.  On x86, boot with `consdev com0,115200` at the boot
prompt or in boot.cfg(5).  On a server, the management controller's
serial-over-LAN (for example `ipmitool sol activate`) carries the same
console over the network.  The [network console](Console-and-display#the-network-console-output-that-survives-a-hang)
is another way to keep output when the screen is gone.

**The message buffer can outlive a reboot.**  On ports whose message
buffer survives a warm reboot (the Raspberry Pi port, for one),
`dmesg` holds earlier boots too: count log lines per boot, or by
difference, not in the whole buffer.  And a board without a
battery-backed clock starts every boot at the same time, so
`kern.boottime` does not tell boots apart.

## Crash dumps

A crash dump is the kernel's memory, written out at the panic and
examined at leisure after the reboot with the same commands as ddb.
It is the way to debug a machine nobody watched when it failed, and
the way to keep a failure that happens once.

### Where the dump goes

The dump is written to the **dump device**, normally the swap
partition.  Set it with the `dp` keyword in fstab(5) (`swapctl -A`
sets the last `dp` entry at boot), or with `swapctl -D <device>`
(swapctl(8)).  The kernel places the dump at the *end* of the device
(`cpu_dumpconf()` in `sys/arch/amd64/amd64/machdep.c` computes
`dumplo`), so swap use early in the next boot does not overwrite it
before it is saved.  `kern.dump_on_panic` (1 by default) decides
whether a panic dumps at all.  ddb's `sync` dumps on request.

`dodumpsys()` (with `dumpsys_seg()`) writes through the disk
driver's dump routine (`d_dump` in its `bdevsw`), which drives the
controller by polling.  Interrupts and the scheduler cannot be
trusted after a panic, so a disk whose driver has no dump routine
cannot take a dump.

### What a dump holds

On amd64 dumps are *sparse* by default (`machdep.sparse_dump`, 1).
`sparse_dump_mark()` marks all physical memory, then leaves out three
kinds of page: free pages, anonymous pages (user programs' memory),
and pages that belong to an object with a pager (the file cache).
What remains is the kernel's own memory: its data structures, its
stacks, the pools and kmem.  That is what kernel debugging needs, and
the dump shrinks to a fraction of RAM.  Set `machdep.sparse_dump=0`
when user memory matters, for example a bug in how the kernel fills
a process's pages.

A dump is not a snapshot.  After a panic the other CPUs keep running
until `cpu_reboot()` halts them, which on amd64 happens after
`dumpsys()` (`cpu_broadcast_halt()` at `haltsys`), so a structure
another CPU was changing may be caught half-way in the dump.  Stopping
the other CPUs at the start of the panic, as FreeBSD and Linux do, is
core change 93 in the [Backlog](Backlog#netbsd-core-changes).

### Saving it: savecore

At the next boot, `/etc/rc.d/savecore` runs savecore(8) before swap
is enabled, if `savecore=YES` in rc.conf(5) (the default) and
`savecore_dir` (`/var/crash`) exists.  savecore checks that the dump
is current, copies it to `netbsd.N.core` and the running kernel to
`netbsd.N`, takes N from the `bounds` file, and logs the panic
message.  The default `savecore_flags="-z"` compresses both
(`netbsd.N.core.gz`, `netbsd.N.gz`).  A `minfree` file in the
directory keeps savecore from filling the file system.

A dump holds whatever was in kernel memory: file contents in buffers,
keys, passwords in transit.  Treat it as confidential, and do not
attach one to a public bug report.

### Reading it

`crash(8)` is ddb run against a dump.  It takes the same commands,
and the output can be piped to shell commands:

```
# gunzip netbsd.3.core.gz netbsd.3.gz     # crash wants them uncompressed
# crash -M netbsd.3.core -N netbsd.3
crash> show panic
crash> bt
crash> ps /w | grep -e mutex -e rwlock
crash> show all tstiles
```

Breakpoints and anything else that needs a running kernel are not
available.  crash(8) without arguments examines the running system
through `/dev/mem`, which is a safe way to practise the commands.  `dmesg -M netbsd.3.core -N
netbsd.3` prints the message buffer from the dump, including the
lines that never reached the disk.

For source lines and typed structures, use gdb with the matching
`netbsd.gdb` and its `kvm` target:

```
$ gdb netbsd.gdb
(gdb) target kvm netbsd.3.core
(gdb) bt
(gdb) print *(struct foo_softc *)0xffff...
```

A kernel build directory has a `.gdbinit` (`sys/conf/gdbinit.mk`) that
sources the macros in `sys/gdbscripts`: `procs`, `lwps`, `dmesg`,
`msgbuf`, `kernhist`, `modules` and others.  The `modload` script,
which is not sourced by default, loads the symbols of the modules
that were loaded.

## Checks compiled in

### What each costs

| Option | Catches | Cost |
|---|---|---|
| `DIAGNOSTIC` | violated `KASSERT`s; `kmem_free` with the wrong size | small; on in `GENERIC` |
| `DEBUG` | `KDASSERT`s, the `#ifdef DEBUG` checks across the kernel | moderate; some subsystems also keep extra state |
| `LOCKDEBUG` | lock misuse: recursion, sleep locks from interrupts, locks held across sleeps, freeing live locks, spin-lock spinouts | large; options(4) puts it at up to a factor of three on multiprocessors |
| `KASAN` (`makeoptions KASAN=1`) | out-of-bounds and use-after-free on kernel memory | large in time and memory; needs `no options SVS`; amd64, aarch64, arm |
| `KCSAN` (`makeoptions KCSAN=1`) | data races between CPUs, by sampling | large; amd64 |
| `KMSAN` (`makeoptions KMSAN=1`) | use of uninitialized memory | very large; needs `no options SVS`, `no options MODULAR` and at least 4 GB of RAM; amd64 |
| `KMEM_PATTERN` | reads of never-set or freed kmem(9) memory, made deterministic | one `memset` per allocation and free; every port |
| `KUBSAN` | undefined behaviour: signed overflow, bad shifts, misaligned access, out-of-range enum and bool values | moderate |
| `HEARTBEAT` | CPUs or soft interrupts that stop making progress | negligible; on in `GENERIC` |
| `KCOV` (`makeoptions KCOV=1`) | nothing by itself: per-thread code coverage for fuzzers | moderate |

The commented-out lines in `sys/arch/amd64/conf/GENERIC` give each
option's recipe, including what must be turned off with it.  The
compiler-based sanitizers instrument every memory access in the
kernel, which is why they cost so much, and why they find what nothing
else does.  Run a sanitizer kernel through the test suite.  Almost
everything it reports is a real bug that a normal kernel survives by
luck.

### DIAGNOSTIC and DEBUG

`DIAGNOSTIC` turns on `KASSERT` and `KASSERTMSG`, and with them the
`kmem_free` size check (`KMEM_SIZE`: a footer records the requested
size, see `sys/kern/subr_kmem.c`).  It is cheap enough for production
use.  The choice is between a panic that names the broken invariant
now, and silent corruption that surfaces later.  `DEBUG` adds
`KDASSERT` and whatever each subsystem compiles under `#ifdef DEBUG`;
many drivers have their own `FOO_DEBUG` switches as well.

### LOCKDEBUG

`LOCKDEBUG` (`sys/kern/subr_lockdebug.c`) gives every lock a record
and checks each operation on it:

- recursion ("locking against myself");
- sleep locks taken from interrupt context;
- locks held where the thread sleeps (`lockdebug_barrier()` at every
  sleep point);
- release by a thread that does not own the lock;
- memory freed while it still holds an initialized lock
  (`lockdebug_mem_check()`, from `kmem_free` and `pool_put`).

It also bounds spinning.  A CPU that waits for a spin mutex more than
`0x0fffffff` times panics with "spinout" (`SPINLOCK_SPINOUT` in
`sys/sys/lock.h`, used in `sys/kern/kern_mutex.c`) instead of
hanging.  It does **not** check lock order; finding an order
violation is a procedure of its own
([below](#a-lock-order-inversion-found-by-hand)).  The ddb commands
`show all locks` and `show lock` need it.

### KASAN: shadow memory

The compiler inserts a check before every load and store, against
*shadow memory*: one shadow byte for every eight bytes of kernel
memory (`KASAN_SHADOW_SCALE_SHIFT` 3 in `sys/sys/asan.h`).  A shadow
byte of 0 means all eight bytes are valid, 1 to 7 mean only the first
1 to 7 are, and the codes from `0xFA` up mark memory that may not be
touched at all, each code saying why.

The allocators keep the shadow up to date:

- `kmem_alloc()` grows each request by a red zone
  (`kasan_add_redzone()`) and marks it `KASAN_KMEM_REDZONE`
  (`sys/kern/subr_kmem.c`);
- pools mark their red zones `KASAN_POOL_REDZONE`, and mark items
  that are put back `KASAN_POOL_FREED` (`sys/kern/subr_pool.c`).
  Since kmem's sizes up to 16 KiB come from pools, a freed kmem
  allocation is poisoned too;
- the compiler poisons the space around stack variables, and their
  scope once it ends.

An access to poisoned memory is reported by `kasan_report()`
(`sys/kern/subr_asan.c`), with the kind of the shadow byte spelled
out:

```
ASan: Unauthorized Access In 0xffffffff8123a6f4: Addr 0xffff...8a58 [8 bytes, read, PoolUseAfterFree]
```

The first address is the instruction, the second the memory, and the
kind is one of `KmemRedZone`, `PoolRedZone`, `PoolUseAfterFree`,
`RedZonePartial`, `StackLeft`, `UseAfterScope` and the others in
`kasan_code_name()`.  A backtrace follows.  By default the kernel
prints the report and carries on, so one run collects many reports.
`options KASAN_PANIC` panics at the first one instead, which leaves
ddb at the faulting access.  `options POOL_QUARANTINE` holds freed
pool items back from reuse for a while.  Without it, a freed item
may already belong to a new owner when the late access comes, and
the access is no longer poisoned.

### KCSAN: races by sampling

A data race is two CPUs touching the same memory at the same time, at
least one of them writing, and not both marked.  KCSAN
(`sys/kern/subr_csan.c`) catches races by sampling.  Every
instrumented access first compares itself against one *watch cell*
per CPU.  One access in 1024 on each CPU (`KCSAN_NACCESSES`) is
published in that CPU's cell, and the CPU then pauses for 10
microseconds (`KCSAN_DELAY`).  If another CPU touches an overlapping
address during the pause, and the two accesses race, `kcsan_report()`
prints both sides with a stack:

```
CSan: Racy Access [Cpu1 Write Addr=0x... Size=4 PC=0x...<foo_intr>] [Cpu0 Read Addr=0x... Size=4 PC=0x...<foo_poll>]
```

Since it samples, a race shows up only when it happens often enough.
Run the workload for a while.

**The race rule.**  Two accesses to one location, at least one of them
a write, race unless both are marked.  Accesses made through the
atomic operations, including `atomic_load_relaxed()` and
`atomic_store_relaxed()`, are marked.  So a plain read against an
atomic write is a race too: the compiler may tear, merge or re-load
the plain read, and the reader must be marked, with
`atomic_load_relaxed()` or stronger.  Marking intended unsynchronized
accesses is how code tells KCSAN, and the reader, that a race is
deliberate.  One exception is counted (aiBSD):

A plain write does not race with a marked read when it is naturally
aligned and at most a word wide: the reader has declared that it runs
without the writer's lock, and the hardware does not tear such a
store, so the many locked writers of a field one lock-free reader
looks at need no marking (aiBSD; Linux's KCSAN assumes the same by
default, more widely).  Only a single store qualifies, one that comes
through the `__tsan_writeN` entry points; a range write of the same
size from `memcpy` or `memset` does not, since it may be done
piecewise.  Plain reads, and any two writes, are still
checked, so two CPUs updating one word without a common lock are still
reported.  A read marked by mistake would hide a real race, so the
exception is counted and can be switched off (`plain_writes_atomic`
is 1 by default, 0 for strict):

```
sysctl kern.kcsan.plain_write_skips       # conflicts suppressed so far
sysctl -w kern.kcsan.plain_writes_atomic=0   # strict: report them again
```

Runs use the default; a strict run, with the same load, comes at the
close of each core step, and any pair it reports that the default run
did not is a marked read whose reader is reviewed
([Backlog](Backlog#testing)).

**Reports** (aiBSD).  Each pair of PCs is reported in full once, with
its stack; after that its hits are counted, with a one-line
`CSan: Racy Access again: ... N times` note at 2, 4, 8, ... hits.

```
sysctl -w kern.kcsan.dump_pairs=1   # list every pair with its count
sysctl kern.kcsan.reports kern.kcsan.report_repeats kern.kcsan.unstable_cells
sysctl -w kern.kcsan.report_once=0  # print every hit, record no pairs
```

The key that tells pairs apart keeps the low 32 bits of each PC, which
name a PC only in the top 2 GB of the address space, where amd64 keeps
kernel and module text; a PC outside that range is reported every
time.  Another CPU's watch cell is copied word by word until two copies
agree, since an interrupt during the copy can join the fields of two
watches; a cell that does not settle within four tries is skipped and
counted in `unstable_cells`, and an empty or half-set cell is skipped.

**Failing variants** (aiBSD).  `sysctl -w kern.kcsan.selftest=1` checks
the race decision on fixed pairs of accesses, each in both orders,
against the verdict for the current mode.  It then checks the detector
end to end through the real entry points, with a test watch (an
atomic write to a private variable that every access scans while the
test runs): a plain read and a plain store must hit it, a marked read
and a read of the next word must not.  Hits on the test watch are
counted, not printed, so the print path is not covered.
`tests/kernel/t_kcsan` runs the self-test in both modes and skips on a
kernel without KCSAN.

**Marking a lock-free read.**  Fields read without their lock while
other CPUs change them atomically are read through macros that mark
the load (aiBSD):

- lock words: `MTX_WORD()` in `kern_mutex.c`, `RW_WORD()` in
  `kern_rwlock.c`, and `RW_OWNER()`, `RW_COUNT()`, `RW_FLAGS()` in
  `<sys/rwlock.h>`;
- scheduler flags: `SPC_FLAGS()` in `<sys/sched.h>`, and reads of
  `ci_want_resched`;
- kcpuset: `KC_LOAD()` for queries and for the source set of every
  operation, since other CPUs set and clear their own bits atomically.

Reads at a lock's initialisation and destruction stay plain on
purpose: nobody else may touch a lock being destroyed, so a plain read
there lets KCSAN report a lock that is still used while it is
destroyed.

Three rules keep a KCSAN kernel bootable and its reports real
(aiBSD):

- Code that runs before the sanitizer can work is left uninstrumented
  (`__nocsan`).  The access hook finds the current CPU through the
  per-CPU pointer, so on x86 a function that runs on a secondary CPU
  before `%gs` points to its `cpu_info` (`cpu_init_msrs`) must not
  reach it.
- Pure arithmetic built with `-fnon-call-exceptions` (libkern's
  `udivmoddi4.c`) is left uninstrumented too: the sanitizer's
  function-exit hook becomes an unwinding cleanup there, and the
  kernel has no unwinder to link against.
- The hook skips the calling CPU's own watch cell.  A CPU sets its
  cell only while it waits in the delay, so comparing against it
  would report the wait itself.

### KMSAN: uninitialized memory

KMSAN (`sys/kern/subr_msan.c`) keeps a shadow byte for every byte of
kernel memory, `0xFF` for uninitialized and `0x00` for initialized
(`sys/sys/msan.h`), plus an *origin* that
says where the memory came from (an allocation, or a named stack
variable in a named function).  Copying memory copies the shadow.  A
use is reported where it matters:

- a branch on an uninitialized value;
- data leaving the kernel: `copyout()`, `copyoutstr()`, a buffer
  written to disk (`bwrite()`), an mbuf chain handed to a network
  interface (`if_transmit_lock()`);
- arguments of the string and memory functions.

The report names the place and the origin, for example `MSan:
Uninitialized Stack Memory In copyout():arg1 At Offset 12, Variable
'st' From sys_foo()`.  Uninitialized memory copied out to user space is an
information leak, so these reports are security bugs.  Pools reuse
constructed objects without the shadow seeing an allocation, so
`options POOL_NOCACHE` helps KMSAN find more.

### KMEM_PATTERN: the same wrong answer every time

`options KMEM_PATTERN` (`sys/kern/subr_kmem.c`, options(4)) has
kmem(9) fill new memory with a byte pattern before the caller gets it
(0xa5 by default) and freed memory with another (0xdf);
`kmem_zalloc()` still zeroes, and malloc(9), which sits on kmem, is
covered too.  `options KMEM_PATTERN_NEW=` and `KMEM_PATTERN_FREED=` set
other values.  It cannot be combined with KMSAN, whose view of the
memory it would falsify.

A read of a field that was never set, or of freed memory, then gives
the same wrong answer on every run and every port, where it otherwise
depends on what the memory last held -- often zero, or a value that
is still valid, which hides the bug.  On 64-bit ports a pointer made
of either default pattern is not an address, and its use faults; on a
32-bit port it can be a mapped kernel address.
Another example: a sysctl parent's freed array of children is filled
with the freed pattern, so a stale node address reads a version and a
number made of that pattern and is refused every time ("rnode ...
wrong version"), not only once the memory has been reused
([State and events](Exporting-state-and-events#netbsd)).

**Its limit:** code that tests one bit sees the bit as the pattern has
it, and so takes only one of the two wrong branches.  A second kernel
with the complementary pattern (`KMEM_PATTERN_NEW=0x5a`) takes the
other.  The compilers' automatic initialisation of stack variables to
a pattern has the same property.

**Beside KMSAN:** KMSAN finds the same class precisely, and names the
read, but exists for amd64 only, so code that runs only on other ports
(arm's DMA loader, for one) never runs under it.  The pattern works on
every port.  Neither sees code that the tests do not execute.

### KUBSAN: undefined behaviour

KUBSAN compiles the kernel with the compiler's undefined-behaviour
checks.  The runtime is shared with user space
(`common/lib/libc/misc/ubsan.c`, built for the kernel under
`_KERNEL`).  Reports read `UBSan: Undefined Behavior in
<file>:<line>:<col>, ...` and name the kind (signed overflow, shift
out of range, misaligned access, invalid enum or bool value).
`options UBSAN_ALWAYS_FATAL` panics on the first report.  Undefined
behaviour matters in a kernel because the compiler may assume it
never happens and optimize on that assumption.  A check the source
appears to make can then vanish from the binary.

### HEARTBEAT: progress, not correctness

`options HEARTBEAT` (on in `GENERIC`, `sys/kern/kern_heartbeat.c`,
heartbeat(9)) catches the failure that prints nothing: a CPU that
stops making progress.  Every clock tick, `heartbeat()` checks that
this CPU's view of `time_uptime`, advanced once a second by a soft
interrupt, is still moving.  It also checks the next CPU's view.  If
either is stuck for `kern.heartbeat.max_period` seconds (15 by
default), it panics.  For a remote CPU it first sends an IPI to make
that CPU panic, so the backtrace shows the stuck code.  A soft
interrupt that never returns, a CPU looping at a raised IPL, or a
timecounter that stopped all become panics with a trace.  `call
heartbeat_dump` in ddb prints every CPU's counters.  With only one
CPU online, a loop at `IPL_SCHED` or above blocks the clock interrupt
too, and only a hardware watchdog or an NMI reaches it.

## Tracing a running kernel

Some bugs do not stop the kernel: wrong results, slow paths, a
resource that leaks.  For those, record what the kernel does.

### Kernel histories

A *kernel history* (kernhist(9), `sys/kern/kern_history.c`) is a
ring buffer of fixed-size entries.  Each entry holds a timestamp, a
CPU, the calling function, a format string and four integer values.
`KERNHIST_LOG(hist, fmt, a, b, c, d)` adds an entry, and
`KERNHIST_FUNC`/`KERNHIST_CALLED` record entry into a function.  The
format is stored, not applied, so logging costs a few stores, and the
buffer keeps the most recent history right up to a crash.

`options KERNHIST` enables the mechanism.  `UVMHIST` turns on UVM's
histories (`maphist` in `uvm_map.c`, `pdhist` for the page daemon,
`ubchist`, `loanhist`), and `BIOHIST` the buffer cache's
([Block I/O and caches](Block-I-O-and-caches)).  They are
read with `show kernhist` in ddb or crash(8), with `vmstat -l`
(list), `vmstat -u <name>` and `vmstat -U` (all) on a running system,
through the `kern.hist` sysctl tree, or with the `kernhist` gdb
macro.  `KERNHIST_PRINT` and `UVMHIST_PRINT` print every entry as it
is logged, which only makes sense for the earliest stages of boot.

### DTrace

With `options KDTRACE_HOOKS` (in `GENERIC`), dtrace(1) loads its
modules and gives probes that need no rebuild:

- **fbt**, function boundary tracing: a probe on every kernel
  function's entry and return.  At `:return`, `arg0` is the offset of
  the return instruction in the function, in bytes, and `arg1` the
  value returned, on every port, aarch64 included.  At a return that
  is a tail call (a branch out of the function), `arg1` is the
  callee's first argument, not a value returned.  On aarch64 fbt
  finds a function's entry at its first frame instruction, either
  `stp x29, x30, [sp, #-N]!` or, for frames too big for the `stp`'s
  offset, `sub sp, sp, #N` -- the latter only when
  `stp x29, x30, [sp, #M]` followed at once by `add x29, sp, #M` comes
  within 16 instructions after it, the frame record of a C function
  (the kernel is built with frame pointers).  `dtrace_invop_start()`
  emulates either one.  The exception vectors and trap paths (names
  starting with `el0` or `el1`) and `cpu_switchto` get no probes,
  which `t_dtrace:fbt_unsafe` checks.  A return probe sits on each
  `ret` and on each forward branch that leaves the function, found by
  its target, counted in instructions;
- **sdt**, statically defined probes placed in the source with
  `SDT_PROBE_DEFINE` (locks in `sys/kern/kern_lock.c`, softints in
  `kern_softint.c`, every kmem cache in `subr_kmem.c`, and
  `sdt:::set-error` from each `SET_ERROR()`);
- **syscall**, every system call's entry and return.

```
# Which path returns EINVAL (22)?
dtrace -n 'sdt:::set-error /arg0 == 22/ { stack(); }'
# What does foo_reset return, and who calls it?
dtrace -n 'fbt::foo_reset:return { printf("%d", arg1); stack(); }'
# Who frees 64-byte kmem objects, by stack?
dtrace -n 'sdt:kmem:free:kmem-00064 { @[stack()] = count(); }'
```

With CTF in the kernel and modules, `args[]` have their C types, and
`print(*args[0])` prints a whole structure.  How CTF is made, loaded
and used is in [CTF: type data for DTrace](CTF-type-data-for-DTrace).

**Tracing changes what an idle CPU does.**  Where idle CPUs stop their
tick ([K9](Plan-high-resolution-timers-and-realtime#idle-cpus-without-a-tick)),
a CPU that has DTrace cyclics keeps its tick, and a running DTrace
session keeps cyclics: a flow trace of an idle CPU shows a hardclock
after every wake that is not there without DTrace.  To find out what
wakes idle CPUs, count instead: read `kern.clockintr.run`, `.stops`,
`.steps` and `.early` (sysctl(8), summed over the CPUs) at the start
and end of a minute at rest and compare, and use tracing only to see
which callouts run.

### lockstat

`lockstat(8)`, with `pseudo-device lockstat` (in `GENERIC`), records
every contention event on kernel locks while a command runs, then
reports the locks and the callers that waited longest:

```
lockstat sleep 10
lockstat -L <lock name> sleep 10
```

It answers performance questions ("which lock is hot?") rather than
correctness ones.

## Where to run the kernel under test

### A virtual machine with a gdb stub

A virtual machine adds what real hardware lacks: a debugger outside
the kernel.  QEMU's gdb stub (`-s` listens on TCP port 1234; `-S`
also holds the CPUs at start) lets gdb attach to the guest as to a
remote target:

```
$ gdb netbsd.gdb
(gdb) target remote :1234
(gdb) break foo_attach
(gdb) continue
```

gdb sees each virtual CPU as a thread (`info threads`).  It can stop
the kernel anywhere, including code that runs with interrupts off,
before ddb or the console exist, or inside ddb itself.  The symbols
match the guest only when the kernel is not relocated at boot: amd64
`GENERIC` is linked at a fixed address, while `GENERIC_KASLR` is
placed at random by the prekern.  QEMU's monitor command `nmi` sends
the guest an NMI, which enters ddb.

A serial console on a QEMU `pty` character device needs a reader that
keeps the pty's slave side open: while no process holds it open, QEMU
drops the input meant for the guest.  The reader must also read
(`cat /dev/pts/N > /dev/null`, or a terminal program): a process that
holds the slave open without reading lets the pty fill, and the guest's
console output then stalls.

### Real hardware

On hardware, the console is what you have, so make it a serial
console or serial-over-LAN, and log it.  A management controller can
also send an NMI (`ipmitool chassis power diag`), which reaches a CPU
stuck with interrupts off.  Machines that are expected to crash want
`ddb.onpanic=0` and a dump device, so they come back with a dump
instead of waiting at a prompt.  Device bugs that a VM cannot show,
in real firmware, real DMA and real interrupt timing, are found
here.

### KGDB

`options KGDB` (with `KGDB_DEVNAME`, `KGDB_DEVADDR`, `KGDB_DEVRATE`;
see the commented lines in amd64 `GENERIC`) puts a gdb remote stub in
the kernel, on a serial port.  A second machine runs gdb against
`netbsd.gdb` over the serial line.  The ddb command `kgdb` switches to
it.  It is the hardware counterpart of a VM's gdb stub, and slower.

### Rump kernels

Much kernel code (file systems, the network stack, and in this
project the Linux compatibility layer) runs unmodified in a *rump
kernel*, an ordinary user process.  There, a crash is a core dump,
gdb works as for any program, and a test takes seconds.  Building the
rump components with `RUMP_SANITIZE=address` (or `thread`,
`sys/rump/Makefile.rump`) puts the host's sanitizers on kernel code.
It is the fastest route for driver logic that does not need the
device.  [Testing](Testing#unit-tests-in-a-rump-kernel) shows how,
and [its pitfalls](Testing#rump-pitfalls) list where a rump kernel
behaves differently.

## Worked procedures

### Finding a deadlock

The symptom: some processes hang in the kernel, the rest of the
system may still run, and nothing panics.

1. **Get a view.**  Use `ps /w` in ddb (break in from the console),
   in `crash` on the live system, or in a dump taken with ddb's
   `sync`.  Threads stuck in the kernel show their wait message:
   `mutex` or `rwlock` means blocked on an adaptive mutex or rwlock
   (a turnstile sleep shows its sync object's name), and other
   messages are condition variables or sleeps (their `wmesg`).
2. **Ask who holds what.**  `show all tstiles/t` lists each blocked
   LWP, the lock it waits for, the lock's current owner, and the
   owner's stack.  Follow the owners: if A waits for a lock that B
   holds, look at what B waits for.
3. **Read the chain.**
   - The chain comes back to A: that is a cycle, a lock-order
     inversion ([next procedure](#a-lock-order-inversion-found-by-hand)).
   - It ends at a thread that is running: look at that thread's
     stack, since it may be spinning or doing slow I/O.
   - It ends at a thread asleep on a condition variable: the bug is
     a lost or missing wakeup.  Either the waiter tested the
     condition outside a loop, or the waker changed the condition and
     signalled without holding the interlock, between the waiter's
     test and its sleep.
4. **With `LOCKDEBUG`**, `show all locks/t` lists every held lock with
   its holder's stack.  That includes spin mutexes and locks nobody
   waits for yet, which `show all tstiles` cannot show.

### A lock-order inversion, found by hand

NetBSD has no run-time lock-order checker (one is core change 94 in
the [Backlog](Backlog#netbsd-core-changes)), so an inversion is found
by reading.

1. From the deadlock procedure, write down the cycle: thread A holds
   L1 and waits for L2, and thread B holds L2 and waits for L1.
2. From each thread's backtrace, find **where** it took the lock it
   holds and **where** it asks for the other.  The frames name the
   functions.  `show lock` (with `LOCKDEBUG`) also records where each
   lock was taken.
3. Find the documented order.  Subsystems state it in a "Lock order"
   comment at the top of the file (`sys/kern/vfs_bio.c`,
   `kern_event.c`, `sys_futex.c`, `uvm/uvm_aobj.c`).  One of the two
   paths breaks it.  If nothing documents an order, the bug is that
   nobody chose one.  Choose it, write it down, and make the other
   path conform.
4. The usual fixes:
   - drop L1 before taking L2 and revalidate afterwards;
   - take L2 first;
   - defer the inner work to a thread that takes only L2.

   Deadlocks between a lock and a wait are the same bug in disguise.
   One example is `callout_halt()` called while holding the lock the
   callout takes; its interlock argument exists for exactly that
   ([Execution contexts and deferred work](Execution-contexts-and-deferred-work#callout_halt-and-its-interlock)).

Since an inversion needs two threads to interleave, it may take load
to reproduce.  Once found, the fix is verified by reading the code,
not by the absence of a hang.

### A use-after-free under KASAN

1. **Build** a KASAN kernel (`makeoptions KASAN=1`, `options KASAN`,
   `no options SVS`).  Add `options POOL_QUARANTINE` so that freed
   memory stays poisoned longer, and `options KASAN_PANIC` to stop at
   the first report.
2. **Reproduce.**  The report reads `ASan: Unauthorized Access In <pc>:
   Addr <addr> [8 bytes, read, PoolUseAfterFree]`, followed by a
   backtrace of the access.
3. **Identify the object.**  In ddb, `whatis <addr>` gives the pool,
   the item's base and the offset into it (`... is <base>+24 in POOL
   'kmem-00064' (free)`).  The pool name gives the type (a named pool),
   or at least the size class (a kmem cache).  The offset names the
   field.  Look up `<pc>` as described [above](#from-an-address-to-a-source-line)
   to get the line that made the late access.
4. **Find the free.**  KASAN shows the access, not the free.  To see
   who freed objects of that kind, trace the free path with DTrace on
   a normal kernel running the same workload:
   `dtrace -n 'sdt:kmem:free:kmem-00064 { @[stack()] = count(); }'`,
   or an `fbt` probe on the object's destroy function.  The
   candidates are the paths that free that type.
5. **Decide whose reference was missing.**  A use-after-free is a
   lifetime bug: the code that freed the object did not wait for a
   user it did not know about.  That user may be a callout or work
   item not stopped before the free, a lookup that found the object
   without taking a reference, or a pserialize reader whose writer
   freed without `pserialize_perform()`.  The teardown rules in
   [Kernel programming basics](Kernel-programming-basics#errors-and-teardown)
   say which.

### A hang with no panic

The machine stops responding and prints nothing.

1. **Does the console answer?**  Try the break sequence.  If ddb
   comes up, some CPU still takes interrupts.  `ps /l` and `machine
   cpu <n>` followed by `bt` on each CPU show who is doing what, and
   the deadlock procedure applies.
2. **If not**, a CPU is probably looping with interrupts blocked,
   which no keyboard can interrupt.  Send an **NMI**: QEMU's `nmi`
   monitor command, `ipmitool chassis power diag`, or a front-panel
   NMI button.  The NMI enters ddb on the stuck CPU, and `bt` shows
   the loop.
3. **Let the kernel catch it next time.**  `HEARTBEAT` (in `GENERIC`)
   panics with a trace when a CPU's soft interrupts or clock stop
   advancing for `kern.heartbeat.max_period` seconds.  `LOCKDEBUG`
   turns an endless wait for a spin mutex into a "spinout" panic.  On
   a machine without a serial console, set `ddb.onpanic=0` and
   configure a dump device, so the hang leaves a dump behind.
4. **Check the path itself works.**  `sysctl -w
   debug.crashme_enable=1` followed by `sysctl -w
   debug.crashme.spl_spinout=1` (or `kpreempt_spinout`,
   `mutex_recursion`) creates exactly such a hang on purpose
   (`sys/kern/kern_crashme.c`).  It shows, before you need them, that
   the console, ddb, the NMI and the dump all work on the machine.

## Further reading

ddb(4), options(4), cnmagic(9), heartbeat(9), kernhist(9),
crashme(9), crash(8), savecore(8), swapctl(8), dmesg(8), vmstat(1),
lockstat(8), dtrace(1), boot(8), boot.cfg(5).

In the tree:
- `sys/kern/subr_prf.c` (`vpanic()`), `sys/ddb/db_panic.c`;
- `sys/arch/amd64/amd64/trap.c` (`trap()`, `trap_print()`,
  `doubletrap()`, `nmitrap()`), `sys/arch/amd64/amd64/db_interface.c`
  (`kdb_trap()`);
- `sys/ddb/db_command.c` (every command), `sys/ddb/db_variables.c`
  (the knobs);
- `sys/arch/amd64/amd64/machdep.c` (dumps, sparse dumps, the IST
  stacks), `sbin/savecore`, `usr.sbin/crash`;
- `sys/kern/subr_lockdebug.c`, `sys/kern/subr_asan.c`,
  `sys/kern/subr_csan.c`, `sys/kern/subr_msan.c`,
  `common/lib/libc/misc/ubsan.c`, `sys/kern/kern_heartbeat.c`,
  `sys/kern/kern_history.c`, `sys/kern/kern_crashme.c`;
- `sys/conf/Makefile.kern.inc` (debug files), `sys/gdbscripts`.

The [Source map](Source-map#kernel-entry-locks-memory-debugging)
collects these places; the [Glossary](Glossary) has the terms.

## Planned changes

- [Plan kernel observability](Plan-kernel-observability) — O1: logs, counters, traces and profiles as one self-describing event stream.
