# Debugging the kernel

*Part III of the [system development guide](Home).*

A kernel bug rarely fails where it is made.  A use-after-free corrupts
another subsystem's data and panics there; a lock taken in the wrong
context deadlocks only under load; a race shows up once a week.  The
tools below move the failure closer to the cause: checks that turn a
silent invariant violation into an immediate panic, sanitizers that
catch whole classes of memory and concurrency bugs as they happen, and
debuggers that let you inspect the machine at the moment it stopped.
The rules they check are explained in
[Kernel programming basics](Kernel-programming-basics).

## What happens at a panic

`panic(fmt, ...)` is the kernel's response to a state it cannot
continue from: a failed assertion, a fault in kernel mode, a
consistency check.  `vpanic()` (`sys/kern/subr_prf.c`) does, in
order:

1. Claims the panic for this CPU (`paniccpu`).  Another CPU that
   panics at the same time spins forever, so the first panic's state
   is the one preserved.
2. Binds the current thread and marks every CPU offline for
   scheduling, without taking locks: whatever locks the broken state
   holds stay held, and nothing new is scheduled.
3. Prints `panic: ` and the message to the console and the message
   buffer.
4. With `DDB`, calls `db_panic()` (`sys/ddb/db_panic.c`): prints a
   stack trace, then enters ddb unless `ddb.onpanic` is 0.
5. Reboots with `RB_DUMP` when `kern.dump_on_panic` is set, so a crash
   dump is written first.  A second panic during that skips the dump.

A failed `KASSERT` panics with `kernel diagnostic assertion "expr"
failed: file "...", line N` (`__KASSERTSTR` in
`sys/lib/libkern/libkern.h`).  Without `DIAGNOSTIC` the macro still
compiles the expression, inside `sizeof`, so an assertion that stops
compiling is noticed in every kernel, but nothing is evaluated.

Reading a panic: the message says what was violated, the first
frames of the trace say where, and the frames below say how the code
got there, which settles which context it ran in.  A fault panic
(on x86, `trap type 6`, `T_PAGEFLT`, with the faulting address in
`cr2`) means the kernel touched an
address it had no mapping for; an address near zero is a NULL pointer
plus a structure offset, and the offset usually names the field.

## Checks compiled in

| Option | What it adds | Cost |
|---|---|---|
| `DIAGNOSTIC` | `KASSERT`s, `kmem_free` size checks | small; on in `GENERIC` |
| `DEBUG` | `KDASSERT`s and expensive consistency checks | moderate |
| `LOCKDEBUG` | lock ownership, recursion, sleeping with locks held, freed live locks; `show all locks` in ddb | large |
| `KASAN` (with `makeoptions KASAN=1`) | out-of-bounds and use-after-free on kernel memory, through compiler-inserted shadow-memory checks (`sys/kern/subr_asan.c`); `POOL_QUARANTINE` delays reuse to catch more | large; needs `no options SVS` |
| `KCSAN` (`makeoptions KCSAN=1`) | data races: each instrumented access is recorded in a watch cell, the CPU pauses, and another CPU's conflicting access to the same address in that window is reported (`kcsan_access()` in `sys/kern/subr_csan.c`); atomic accesses are exempt | large |
| `KMSAN` (`makeoptions KMSAN=1`) | reads of uninitialized memory, including what is copied out to user space | very large; no modules, no SVS, 4 GB of RAM |
| `KUBSAN` | undefined behaviour: overflow, misaligned access, bad shifts | moderate |

The commented-out lines in `sys/arch/amd64/conf/GENERIC` show each
option with what it requires.

**How KASAN knows.**  The compiler instruments every load and store
with a check of *shadow memory*: one shadow byte for every eight bytes
of kernel memory (`KASAN_SHADOW_SCALE_SHIFT` 3 in `sys/sys/asan.h`),
saying how many of the eight are valid.  The allocators maintain the
shadow: `kmem_alloc` adds a red zone after each allocation
(`kasan_add_redzone()`) and marks it invalid, the pools do the same,
and freed pool objects are marked `KASAN_POOL_FREED`.  An access that
lands in a red zone or a freed object is reported with the kind of
the shadow byte (`kasan_report()` in `sys/kern/subr_asan.c`), so the
report says "use after free" or "out of bounds of a kmem allocation"
rather than just an address.  `POOL_QUARANTINE` keeps freed objects
out of reuse for a while, so a late access still lands on freed
memory instead of a new owner's.  All three sanitizers exist for amd64;
KASAN also for aarch64 and arm (the `asan.h`, `csan.h`, `msan.h`
headers under `sys/arch/<arch>/include`).  Run a sanitizer kernel
through the test suite; most of what it reports is a real bug that a normal kernel
survives by luck.

## ddb(4)

`options DDB` (in `GENERIC`) compiles in the kernel debugger.  It is
entered when the kernel would otherwise panic (unless `ddb.onpanic`
is 0), and from the console: `Ctrl-Alt-Esc` on a PC keyboard or a
break on a serial console on amd64 (the sequence is `hw.cnmagic`;
`ddb.fromconsole` can disable it).  The commands used most:

- `bt` (or `trace`): the current thread's stack; `bt/a <lwp address>`
  another's;
- `ps`: all processes and threads, with their wait messages (`tstile`
  is a thread waiting for a lock);
- `show all locks`, `show lock <address>` (with `LOCKDEBUG`),
  `show sleepq`, `show tstiles`;
- `show uvmexp`, `show pool`, `show map`, `show vnode`, `show proc`;
- `whatis <address>`: which pool or allocation an address belongs to;
- `show panic`, `dmesg`;
- `sync`: write a crash dump and reboot.

`DDB_COMMANDONENTER` runs commands on entry (`GENERIC` on amd64 runs
`trace;show registers`), so a console log of a panic already has the
stack.

## Crash dumps

With a dump device (swap, by default), a panic writes physical memory
there; `savecore(8)` copies it to `/var/crash` at the next boot, and
`crash(8)` opens it with ddb's commands, so the state at the panic can
be examined at leisure.  A kernel with symbols (`makeoptions
DEBUG="-g"`, the `netbsd.gdb` file) also lets gdb read the dump.

## DTrace

`options KDTRACE_HOOKS` (in `GENERIC`) and the dtrace modules give
`fbt` probes on every kernel function's entry and return, `sdt`
probes placed in the source (`SDT_PROBE_DEFINE` in
`sys/kern/kern_lock.c`, `kern_softint.c`, ...; `sdt:::set-error`
from `SET_ERROR`), and with CTF the types of their arguments, so a D
script can print structures.  How CTF is built and read is in
[CTF: type data for DTrace](CTF-type-data-for-DTrace).

## Finding a deadlock

A hung system that still takes the console's break sequence can be
examined in ddb:

1. `ps` lists every thread with its state and wait message.  Threads
   in `tstile` are blocked on an adaptive mutex or rwlock; other
   messages name a condition variable (its `wmesg`).
2. `bt/a <lwp address>` on each stuck thread shows what it waits in
   and which locks its callers took.
3. With `LOCKDEBUG`, `show all locks` lists who holds what, and
   `show lock <address>` the owner of one lock; `show tstiles` and
   `show sleepq` show the queues.
4. Two threads each holding the lock the other waits for is a
   lock-order violation; one thread waiting for a condition nobody
   will signal is a lost wakeup (a signal sent before the wait without
   the interlock held, or a predicate tested outside the loop).

A CPU spinning with interrupts blocked does not answer the break
sequence.  With `LOCKDEBUG`, a CPU that waits too long for a spin
mutex panics with "spinout" (`SPINLOCK_SPINOUT` in `sys/sys/lock.h`)
instead of hanging, and the panic's trace shows the waiter; `show lock`
on the mutex then names the holder.

## Testing kernel code without booting it

Much kernel code runs unmodified in a rump kernel, a user-space
process: a crash is a core dump, gdb and sanitizers work as for any
program, and a test takes seconds.  See [Testing](Testing).

## Further reading

ddb(4), options(4) (`DIAGNOSTIC`, `DEBUG`, `LOCKDEBUG`, `KASAN`, ...),
crash(8), savecore(8), swapctl(8) (`-D` sets the dump device), lockstat(8), dtrace(1);
`sys/arch/amd64/conf/GENERIC` (the option recipes),
`sys/ddb/db_command.c`, `sys/kern/subr_lockdebug.c`,
`sys/kern/subr_asan.c`, `sys/kern/subr_csan.c`, `sys/kern/subr_msan.c`,
`common/lib/libc/misc/ubsan.c`.  The [Source map](Source-map#kernel-entry-locks-memory-debugging)
lists the places.
