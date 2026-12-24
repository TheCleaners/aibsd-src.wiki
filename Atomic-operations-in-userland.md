*Part C, chapter 2 (Userland foundations) · previous: [Locales in libc](Locales-in-libc) · [contents](Home) · next: [Threads in user space: libpthread](Threads-in-user-space-libpthread)*

# Atomic operations in userland: i386's 64-bit compare-and-swap

libc and the kernel share one implementation of the atomic operations
of `atomic_ops(3)` (`common/lib/libc/atomic/`, with machine-dependent
parts in `common/lib/libc/arch/<arch>/atomic/`), and the same sources
give the helpers compilers call when they cannot inline an atomic
operation (`__sync_*`, `__atomic_*`).  On most ports every operation
is a few instructions.  i386 is the exception for 64-bit operands: the
port targets the 486, which has no 8-byte compare-and-swap, and every
64-bit operation is built on one.  This chapter explains how libc
provides it anyway, with two mechanisms worth knowing in their own
right: an **indirect function** chosen once at load time, and a
**restartable atomic sequence**, a piece of code the kernel restarts
instead of letting it be interrupted.

## Why i386 is different

`cmpxchg8b`, the 8-byte compare-and-swap, came with the Pentium; CPUID
reports it as `CX8`.  NetBSD/i386 still runs on the 486, so code
compiled for the port may not use it unconditionally.

The kernel solves this with code patching: its `_atomic_cas_64`
(`common/lib/libc/arch/i386/atomic/atomic.S`) disables interrupts
around two 32-bit loads and stores, which is atomic on a uniprocessor
486, and is patched at boot into `cmpxchg8b` (`HOTPATCH_CAS_64`) where
the processor has it.  Neither trick is open to userland: a process
cannot disable interrupts, and libc's text is shared and read-only.

`__HAVE_ATOMIC64_OPS` (`sys/arch/i386/include/types.h`) is defined for
userland as well as for the kernel, so libc builds the common 64-bit
operations (the `*_64_cas.c` files: add, and, or, swap, ..., and their
`__sync_*_8` and `__atomic_fetch_*_8` names) on `atomic_cas_64`.  What
remains is a userland `atomic_cas_64` that is atomic on both kinds of
processor and costs nothing extra on the common one.

## Choosing once: an indirect function

An **indirect function** (GNU IFUNC; symbol type
`STT_GNU_IFUNC`, written `@gnu_indirect_function` in assembly) is a
symbol whose address is not the code to run but a **resolver**: a
function that returns the address the symbol should have.  The
relocation that binds a reference to such a symbol calls the resolver
and stores what it returns, so later calls go straight to the chosen
code, with no test on the way.

`_atomic_cas_64` (`atomic_cas_64_up.S`) is such a symbol, and so are
its aliases `atomic_cas_64`, `atomic_cas_64_ni` and
`__sync_val_compare_and_swap_8`.  The resolver,
`_atomic_cas_64_select` (`atomic_64.c`), returns `_atomic_cas_cx8`
(`lock cmpxchg8b`, in `atomic.S`) when CPUID reports `CX8`, and
`_atomic_cas_64_up`, the 486 version below, otherwise.

Three rules follow from when a resolver runs:

- **It runs more than once.**  The dynamic linker calls the resolver
  for every relocation that names the symbol, not once per symbol
  ([The dynamic linker](The-dynamic-linker#relocations)); a static
  program's startup code (`lib/csu/common/crt0-common.c`) calls it for
  every `IRELATIVE` relocation.  A resolver with side effects must
  therefore remember its choice: `_atomic_cas_64_select` keeps it in a
  static variable, and the registration of the 486 sequence accepts
  `EEXIST`, the answer to registering it again.
- **It runs before the library is ready.**  It is called while libc
  itself is being relocated, before the thread's storage, and with it
  `errno`, exists.  So it may not call anything that needs a relocation
  or sets `errno`: CPUID is inline assembly (first testing whether the
  `EFLAGS.ID` bit can be toggled, since early 486s have no CPUID), and
  the `rasctl` system call is made by hand (`int $0x80` with the
  arguments and a dummy return-address slot on the stack, the error
  taken from the carry flag), not through libc's stub.
- **It must not fall back silently.**  If the 486 sequence cannot be
  registered, the operation would not be atomic; the resolver stops
  the program (`__builtin_trap`) rather than return it.

## Restartable atomic sequences

A **restartable atomic sequence** (RAS) is a range of a process's code
that the kernel treats as indivisible: if the thread is interrupted
inside it, it resumes at the start, not where it stopped.  On a
uniprocessor the only thing that can come between two instructions of
a thread is the kernel (another thread scheduled, or a signal
handler), so a sequence that always runs again from the start when
that happens behaves as one atomic step.  A 486 is always a
uniprocessor.

**Registering.**  `rasctl(addr, len, RAS_INSTALL)` (`rasctl(2)`,
`sys/kern/kern_ras.c`) adds a range to the process's list
(`p_raslist`); `<sys/ras.h>` gives assembly the markers
(`RAS_START_ASM_HIDDEN`, `RAS_END_ASM_HIDDEN`) and C the range
(`RAS_DECL`, `RAS_ADDR`, `RAS_SIZE`).  `ras_lookup(p, pc)` returns the
start of the sequence containing `pc`, or `-1`.

**Where the kernel restarts.**

- On a context switch: i386's `cpu_switchto` (`sys/arch/i386/i386/locore.S`),
  switching to a thread of a process that has sequences, moves the
  saved user program counter back to the start of the sequence if it
  lies inside one.  amd64's `cpu_switchto` does the same, for 32-bit
  processes.
- When saving a context for a signal handler: `cpu_getmcontext`
  (`sys/arch/i386/i386/machdep.c`; amd64's
  `netbsd32_machdep.c` for 32-bit processes) writes the start of the
  sequence as the saved program counter, so the handler returns to the
  start, and a handler that inspects the context sees it there.
- A trace trap or breakpoint inside a sequence does not become a
  `SIGTRAP` (`trap.c`): it is swallowed, not rewound, since a debugger
  single-stepping into a sequence would otherwise never get through
  it.  `ptrace` refuses to write into a sequence (`EACCES`).

**The rule: store only in the last instruction.**  A restart must find
memory as the sequence found it the first time.  So nothing in a
sequence may change memory except its final instruction: once that
instruction has run, the program counter is past the end and nothing
rewinds it; before it has run, nothing is changed.

That is what shapes `_atomic_cas_64_up`.  It loads the eight bytes in
two `movl`s and compares, which is harmless to repeat; but storing the
new value with two `movl`s would be two stores, and an interruption
between them would leave half a value in memory and then run again.
The store must be one instruction that writes eight bytes: the x87
unit's `fistpll`, which stores the top of the x87 stack as a 64-bit
integer.  `fildll` loads the new value onto the x87 stack *before* the
sequence starts, so a restart does not push it a second time (an
unbalanced x87 stack would overflow after eight restarts); the
failure path pops it with `fstp %st(0)`.  The conversion is exact both
ways: the x87 significand has 64 bits, and precision control does not
apply to integer loads and stores.  Every NetBSD/i386 machine has an
x87 unit; the kernel assumes one (`fpuinit` runs `fninit`
unconditionally).

```asm
ENTRY(_atomic_cas_64_up)
	movl	4(%esp), %ecx		/* ptr */
	fildll	16(%esp)		/* new, onto the x87 stack */
RAS_START_ASM_HIDDEN(_atomic_cas_64_up)
	movl	0(%ecx), %eax
	movl	4(%ecx), %edx
	cmpl	8(%esp), %eax		/* old, low half */
	jne	1f
	cmpl	12(%esp), %edx		/* old, high half */
	jne	1f
	fistpll	0(%ecx)			/* the one store */
RAS_END_ASM_HIDDEN(_atomic_cas_64_up)
	ret
1:	fstp	%st(0)
	ret
```

## The compilers' side

Compiling for the 486 (`-march=i486`, the port's default), neither
clang nor GCC inlines 8-byte atomic operations: they call library
helpers named after the operation and size, `__atomic_load_8`,
`__atomic_store_8`, `__atomic_compare_exchange_8`,
`__atomic_fetch_add_8`, `__atomic_add_fetch_8`, ..., and the older
`__sync_*_8`.  libc++'s C++20 waits, LLVM and Mesa all reach them.  The
common sources give the `__sync_*_8` and `__atomic_fetch_<op>_8`
forms; `atomic_64.c` adds the rest: `__atomic_load_8`,
`__atomic_store_8`, `__atomic_compare_exchange_8`,
`__atomic_fetch_nand_8` and the `__atomic_<op>_fetch_8` forms, which
return the new value (libc 12.227).

- A **load** is a compare-and-swap of 0 with 0, which returns the
  current value and stores only what is already there: a 32-bit
  processor has no other 8-byte load that every model performs at
  once.  It therefore needs writable memory, as GCC's libatomic does
  on i386.
- The **memory-order arguments** need nothing more: the locked
  `cmpxchg8b` is a full barrier, and on a 486 the sequence runs alone.
- `__atomic_compare_exchange_8` is declared as GCC declares it, with a
  `weak` argument the calls do not pass; the arguments used come first.

**amd64's 32-bit libraries are not built for the 486.**  The compat
libraries run only on amd64 processors, so
`compat/amd64/i386/bsd.i386.mk` compiles them for the x86-64 baseline
(`-march=x86-64`): there the compilers inline `cmpxchg8b` for 8-byte
atomics, and only programs built for NetBSD/i386 itself go through
the helpers above ([32-bit libraries on amd64](32-bit-libraries-on-amd64)).

**`__sync_lock_release` on 8 bytes.**  GCC 16, compiling for the 486,
calls `__sync_lock_release_8` for an 8-byte `__sync_lock_release`;
clang calls `__atomic_store_8`.  libc has both: `__sync_lock_release_8`
is a release store of zero through `__atomic_store_8`
(`common/lib/libc/arch/i386/atomic/atomic_64.c`).  `t___sync_lock`
(`tests/lib/libc/atomic`) checks the 8-byte release under either
compiler.  (Older GCC versions emitted no store at all there, with no
diagnostic: code built with one of them for the 486 does not release
an 8-byte lock.)

## The generic helpers

Besides the sized helpers, the compilers know four **generic** ones,
which take the object's size as an argument and pass values through
pointers: `__atomic_load(size, obj, ret, order)`, `__atomic_store`,
`__atomic_exchange` and `__atomic_compare_exchange`.  GCC and clang
call them for an atomic object whose size has no sized helper (a
`_Atomic` structure of 24 bytes, say), and for one whose type is
aligned to less than its size, since a sized helper may assume natural
alignment: on i386 a `uint64_t` is aligned to 4, so an `__atomic`
built-in applied to a plain `uint64_t` becomes a generic call in
clang (`_Atomic` types are aligned to their size and stay sized).  GCC keeps these functions in its libatomic;
NetBSD has no libatomic, so a program that needed them did not link
(Mesa's configure check for 64-bit atomics on i386 is one).  libc
provides them on every port (`lib/libc/atomic/atomic_c11_generic.c`).
The compilers treat the names as built-ins, so the file defines them
under other C names and gives them the assembler names with
`__RENAME`.

**Rule 1: the sized and the generic path must exclude each other.**
The same object may be reached through both: GCC calls the sized
`__atomic_*_8` by size alone, whatever the alignment it knows, while
clang calls the generic helper for the same under-aligned type.  If
one path were lock-free and the other took a lock, the two would not
exclude each other.  So the generic helpers send an object of 1, 2, 4
or 8 bytes to the sized operations wherever another compiler's code
may reach it lock-free:

- **On x86 at any alignment.**  A locked instruction is atomic at any
  alignment, even across a cache line (where it becomes a bus lock,
  slow but correct).  A misaligned load is done as `fetch_add(0)` and a
  misaligned store as an exchange, read-modify-write operations; so
  they write, and an atomic object in read-only memory must be
  aligned.
- **Elsewhere only when aligned** to its size, the only case those
  ports' sized operations cover.

Every other object is accessed under a lock.

**Rule 2: every access to a locked object goes through the same lock.**
A table of 1024 spin locks is indexed by a hash of the object's
address (`lock_for`: the address shifted by 4, folded with its higher
bits), so neighbours within 16 bytes share a lock and the members of
one structure spread over the table.  An object's accesses all start
at its address and so always find the same lock.  A waiter spins on a
plain read and yields the CPU every 128 rounds, so that a lock holder
sharing the CPU can run.

**Rule 3: the lock orders the object; `seq_cst` orders the program.**
Taking and releasing the lock (acquire, release barriers) orders the
object's accesses among themselves.  A sequentially consistent
operation must also be ordered with the program's other `seq_cst`
operations on other objects, which the lock does not do on
weak-memory ports, so such an operation is fenced on both sides
(`membar_sync`).  The order argument is compared without GCC's
hardware-lock-elision bits (`__ATOMIC_HLE_ACQUIRE`,
`__ATOMIC_HLE_RELEASE`, above the low 16 bits), which callers may add.

**Limits.**

- A 16-byte object is always locked: code built with `-mcx16` that
  reaches the same object with `cmpxchg16b` is not excluded.
- Not async-signal-safe for locked objects: a signal handler that
  reaches an object whose lock the interrupted thread holds waits for
  ever.
- Not fork-safe: a child forked while another thread held a lock
  finds it held.

`t___atomic_generic` races compare-exchange loops on a 24-byte object
and on 8 bytes aligned to 4, and races the generic and the sized path
on one field, which fails if the two do not exclude each other.

## Testing the window

A restartable sequence is only as good as its registration and the
kernel's rewind, and both are hard to hit by chance: on a modern
processor a timer signal almost never lands in the few instructions
between the loads and the store.  `t_atomic64_up` forces the case
instead:

1. It makes the page holding the counter read-only, so the sequence's
   one store, `fistpll`, faults.
2. The `SIGSEGV` handler makes the page writable and changes the
   counter itself.
3. Returning from the handler resumes at the start of the sequence
   (the rewound context), which loads the changed counter, fails the
   comparison, and the caller's loop tries again.

Every round thus contains one interruption at the worst point, and the
final count shows whether any update was lost: resumed at the store
instead of the start, the sequence would write over the handler's
change.  Unregistered, the test fails, as it should.  The fault also
shows why `fildll` sits outside the sequence: the faulting `fistpll`
has not popped the x87 stack, and the test checks that the stack is
empty afterwards.

The test calls `_atomic_cas_64_up` directly (it is hidden in libc, so
the program is linked statically) and registers it as the resolver
would, because a modern processor makes libc choose `cmpxchg8b`.  It
also calls the resolver repeatedly and registers the sequence twice,
the conditions the dynamic linker creates.  `t___atomic_8` checks the
compilers' 8-byte helpers on every port.

## Source pointers

`common/lib/libc/arch/i386/atomic/`: `atomic_cas_64_up.S` (the 486
sequence, the indirect symbol and its aliases), `atomic_64.c`
(`_atomic_cas_64_select`, `_atomic_cas_64_choose`, `has_cx8`,
`ras_install`, the `__atomic_*_8` helpers), `atomic.S`
(`_atomic_cas_cx8`; the kernel's patched `_atomic_cas_64`),
`Makefile.inc`; `common/lib/libc/atomic/*_64_cas.c`;
`sys/arch/i386/include/types.h` (`__HAVE_ATOMIC64_OPS`);
`sys/sys/ras.h`, `sys/kern/kern_ras.c` (`rasctl`, `ras_lookup`);
`sys/arch/i386/i386/locore.S` (`cpu_switchto`),
`sys/arch/i386/i386/machdep.c` (`cpu_getmcontext`),
`sys/arch/i386/i386/trap.c`, `sys/arch/amd64/amd64/locore.S`,
`sys/arch/amd64/amd64/netbsd32_machdep.c`;
`lib/csu/common/crt0-common.c` (`IRELATIVE` in static programs);
`lib/libc/atomic/atomic_c11_generic.c` (the generic helpers);
`tests/lib/libc/atomic/`: `t_atomic64_up.c`, `t___atomic_8.c`,
`t___atomic_generic.c`, `t___sync_lock.c`.

## Planned changes

- [Plan Futex foundation](Plan-Futex-foundation) — C1: process-shared and robust synchronization objects, clock-selectable waits.
