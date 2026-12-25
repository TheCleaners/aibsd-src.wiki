*Part B8, chapter 5 (The kernel: the user boundary) · previous: [The auxiliary vector and CPU features](The-auxiliary-vector-and-CPU-features) · [contents](Home) · next: [Core dumps and process inspection](Core-dumps-and-process-inspection)*

# Signals and stack unwinding

Two things in a running program need to know how its stack is built.
The kernel needs to know when it delivers a signal: it has to stop the
program between two instructions, run a handler on the same thread,
and later resume exactly where it stopped.  And an *unwinder* needs to
know whenever something walks the stack: a C++ exception looking for a
`catch`, `backtrace(3)` in a crash handler, a sanitizer printing where
memory was allocated, a profiler sampling the program.

These meet in one place.  A signal handler runs on top of the code it
interrupted, joined to it by a frame the kernel built and a small
trampoline in libc.  An unwinder that starts in the handler has to
step through both to reach the interrupted code, and then on through
whatever that code was, usually a system call stub.  Every one of those
steps depends on unwind information that someone had to write: the
compiler for C and C++ code, a person for assembly.  This chapter
explains how a signal is delivered on x86_64, how unwind information
works, where the unwinder lives, and what the trampoline and the
system call stubs have to say for a walk to get through.

## Delivering a signal on x86_64

A signal is posted to a process or thread at any time, but it is
*acted on* only when the thread is about to return to user mode.  On
that path, `lwp_userret` (`sys/kern/kern_lwp.c`) sees `LW_PENDSIG`,
and for each signal `issignal` picks, `postsig` (`sys/kern/kern_sig.c`)
either takes the default action (ignore, stop, terminate, dump core)
or calls `sendsig` to run the program's handler.  `sendsig` picks the
frame layout by the version the program registered with its handler,
and for any current program calls the machine-dependent
`sendsig_siginfo`, on amd64 in `sys/arch/amd64/amd64/machdep.c`.

What `sendsig_siginfo` does is make the thread look as if the
interrupted code had *called* the handler:

1. **Pick a stack.**  The alternate signal stack if the handler was
   installed with `SA_ONSTACK` and one is set (`sigaltstack(2)`), so
   that a handler for a stack overflow has somewhere to run;
   otherwise the thread's own stack, 128 bytes below its stack
   pointer, skipping the red zone, which the x86_64 ABI lets a leaf
   function use below `%rsp` without moving it.
2. **Build the frame.**  `struct sigframe_siginfo`
   (`sys/arch/amd64/include/frame.h`) is a return address `sf_ra`, a
   `siginfo_t` `sf_si` (what happened: signal number, code, faulting
   address, sender) and a `ucontext_t` `sf_uc`.  The context holds
   every general register as it was at the moment of interruption,
   `%rip` and `%rsp` included (`cpu_getmcontext`), the floating-point
   state, the signal mask to restore afterwards, and `uc_link`.  If the
   program has used state beyond SSE, the full XSAVE area is placed
   below the frame, aligned so that its FXSAVE part coincides with
   the context's.
3. **Align it as a call would.**  The frame starts at an address that
   is 8 modulo 16, so that `sf_ra` sits where a `call` would have put
   a return address and the handler finds the stack aligned as the ABI
   promises at function entry.
4. **Copy it out.**  If the copy to user memory fails, the stack is
   unusable, and the process is killed with `SIGILL`.
5. **Point the thread at the handler.**  `buildcontext` sets `%rip` to
   the handler and `%rsp` to the frame.  The handler's arguments go in
   `%rdi` (the signal number), `%rsi` (`&sf_si`) and `%rdx`
   (`&sf_uc`), and `%r15` also gets `&sf_uc`.
6. **Block signals for the handler's duration**: `sendsig_reset` adds
   the handler's `sa_mask` to the thread's mask, and for
   `SA_RESETHAND` resets the action to the default and clears
   `SA_SIGINFO`, as POSIX requires.  `sigaction` has already put the
   signal itself in `sa_mask` unless `SA_NODEFER` was given.

`sf_ra`, the return address the handler will return to, is the
*trampoline* the program registered with the handler.  The kernel
contains no user code to return to; libc supplies it.
`<signal.h>` renames `sigaction(2)` to `__sigaction_siginfo`
(`lib/libc/sys/__sigaction_siginfo.c`), which calls the system call `__sigaction_sigtramp` with the address of
`__sigtramp_siginfo_2` and its version number, and the kernel stores
both with the action (`sys/kern/sys_sig.c`).  The version is what
`sendsig` switches on: a program from before siginfo existed
registered an older trampoline and gets the older frame, through the
compatibility module.

When the handler returns, its `ret` pops `sf_ra` and lands at the
start of the trampoline, `lib/libc/arch/x86_64/sys/__sigtramp2.S`:

```
NENTRY(__sigtramp_siginfo_2)
	movq	%r15,%rdi
	movq	$SYS_setcontext, %rax
	syscall
```

`%r15` is callee-saved, so the handler has kept it, and it still points
at the frame's `ucontext_t`.  `setcontext(2)` reloads every register
from it, `%rip` and `%rsp` included, and the signal mask: the program
continues exactly where it was interrupted, with its old mask.  If
`setcontext` returns, the context was bad, and the trampoline exits.

A handler that does not return, because it `longjmp`s out or because a
C++ exception propagates out of it, never reaches the trampoline, so
the mask is not restored by `setcontext`.  `siglongjmp` with a saved
mask restores it; a plain `longjmp` or an exception leaves the
handler's mask in place.

## Unwind information

To walk the stack, an unwinder needs, for any instruction address,
two answers: where the *caller's* frame is, and where each register
the caller expects preserved has been saved.  With those it can
compute the caller's registers from the callee's, and repeat.  A frame
pointer chain answers the first question cheaply, when every function
keeps one; it does not answer the second, and optimised code often
does not keep one.  DWARF call frame information (CFI) answers both,
for every instruction, without costing anything at run time.

CFI lives in the `.eh_frame` section of every object, and its pieces
are:

- An **FDE** (frame description entry) per function, or per range of
  code: the address range it covers and a short program of
  instructions describing how the frame changes as the code runs
  (after this `push`, the CFA is 16 bytes above `%rsp` and `%rbx` is
  saved at CFA−16).
- A **CIE** (common information entry) that FDEs share: the initial
  rules every FDE starts from, the return-address column and an
  *augmentation* string of flags.  On x86_64 the initial rules say
  the **CFA** (canonical frame address, the value `%rsp` had before
  the call) is `%rsp`+8 and the return address is saved at CFA−8,
  which is exactly the state at a function's first instruction.
- The augmentations that matter here: `P`, a **personality routine**
  the unwinder calls for each frame during an exception; `L`, a
  pointer to the function's **LSDA** (language-specific data area, in
  `.gcc_except_table`), which tells the personality where the `try`
  blocks and cleanups are; and `S`, which marks a **signal frame**.

In assembly, CFI is written with `.cfi_*` directives (`.cfi_startproc`,
`.cfi_def_cfa`, `.cfi_offset`, `.cfi_endproc`) and the assembler turns
them into the FDE.  Compilers emit them for every function: on x86_64
both GCC and clang produce *asynchronous* unwind tables by default,
which describe the frame correctly at every instruction, not only at
calls, so even C code is unwindable from any point a signal can
interrupt.

To find the FDE for an address, the unwinder needs the object that
contains it.  The linker builds a sorted index of each object's FDEs,
`.eh_frame_hdr`, and points a `PT_GNU_EH_FRAME` program header at it.
The unwinder asks `dl_iterate_phdr` (the dynamic linker's, or in a
static program libc's own, `lib/libc/dlfcn/dlfcn_elf.c`) for the loaded object whose segments
contain the address, then binary-searches that object's index.  The
linker builds the index only when asked (`--eh-frame-hdr`), and a
static program needs it as much as a shared one: clang's driver
passes the option for every link (`clang/lib/Driver/ToolChains/NetBSD.cpp`),
and GCC's does for static links too (`LINK_EH_SPEC` in
`gcc/config/i386/netbsd64.h`, `aarch64/aarch64-netbsd.h`,
`arm/netbsd-eabi.h`).  An unwinder that finds FDEs only through the
index finds none in a static program linked without it, and no
exception thrown there is caught; the other way in is `crtbegin`'s
registration of the program's `.eh_frame` with
`__register_frame_info`, which happens only where the unwinder linked
into the program defines that function.

### Return addresses and the off-by-one

An ordinary frame's resume address is a return address: the
instruction *after* the call.  If the call was the last instruction of
a function, as a call to a `noreturn` function often is, the return
address is already the first byte of the next function, and its FDE
would be the wrong one.  So unwinders look up *return address − 1*,
which is always inside the call instruction.

A frame interrupted by a signal is different: its resume address is
the instruction that had not yet run, the start of a faulting load,
say.  Backing up one byte would land in the *previous* instruction,
possibly the previous function.  The `S` augmentation exists for this
distinction.  When an unwinder steps out of a frame whose CIE carries
`S`, it knows the next frame's address is exact, and does not back it
up.  LLVM's libunwind adds the byte back for that frame
(`setInfoBasedOnIPRegister` in `libunwind/src/UnwindCursor.hpp`), and
reports the distinction to callers through `_Unwind_GetIPInfo` and
`unw_is_signal_frame`.

## The trampoline's unwind information

The trampoline is where an unwinder starting in a handler has to cross
from the handler's stack into the interrupted code.  Its FDE in
`__sigtramp2.S` is written by hand and says three things:

- `.cfi_signal_frame`: this is a signal frame (`S`).
- `.cfi_def_cfa r15, 0`: its CFA is the value of `%r15`, the address
  of the `ucontext_t`.  The unwinder knows `%r15` here because it has
  just stepped out of the handler, and the handler's own CFI says how
  it preserved `%r15`, a callee-saved register.
- `.cfi_offset <reg>, UC_GREGS_<REG>` for every general register,
  `%rsp` and `%rip` included: each is saved in the context at its
  offset in `uc_mcontext.__gregs` (the offsets come from `genassym.cf`).
  Restoring `%rip` from the context is how the unwinder steps to the
  interrupted instruction, and restoring `%rsp` is how it steps onto
  the interrupted stack, whether or not the handler ran on an
  alternate one.

One detail remains.  The handler's return address is the trampoline's
first byte, and the unwinder looks up that address minus one, which
would be outside the trampoline.  So the FDE starts one byte early, at
a `nop` placed before `__sigtramp_siginfo_2`, and the lookup finds it.

The whole walk from a handler is therefore:

```
handler                     ordinary CFI; return address = sf_ra
  → __sigtramp_siginfo_2    signal frame; CFA = %r15 = &uc;
                            registers from uc_mcontext
    → interrupted function  exact address: should not be backed up
      → its callers         ordinary CFI
```

The interrupted function is the one frame whose address is not a
return address.  A return address points after a `call`, and the
frame is really at the call, so an unwinder looks up the address minus
one and applies the CFI rows located *before* the address.  An
interrupted address is the next instruction to run, which has not
started: the frame must be looked up at the address itself, and the
row located exactly there applies too.  That row matters, because a
row begins right after every instruction that moves the stack: the
state just after a `push` is described by the row at the next
instruction's address.

GCC's unwinder handles both with a flag.  A frame stepped to from an
FDE marked `S` is a signal frame, and for it `libgcc` neither backs up
the address for the FDE lookup nor stops before the row at the address
(`fs->pc < context->ra + _Unwind_IsSignalFrame (context)`).  LLVM's
libunwind, libc's unwinder here, gets the first right: after a step it
backs the address up and adds the byte back when the frame it stepped
out of was a signal frame (`setInfoBasedOnIPRegister` in
`UnwindCursor.hpp`), so the FDE is the right one.  It misses the
second: `parseFDEInstructions` runs the CFI program only while the
location is *below* the address (`codeOffset < pcoffset`), for every
frame alike.  So when a signal interrupts the instruction right after a
stack change, libunwind applies the row before the change, takes the
CFA from the wrong frame size and reads the return address from the
wrong slot: the backtrace breaks off or goes astray there (see the
[Backlog](Backlog#netbsd-core-changes)).

## The system call stubs

Most of the time a signal does not interrupt a faulting load in the
program's own code.  It interrupts a thread blocked in the kernel, in
`read`, `poll`, `nanosleep`, `wait`; the interrupted `%rip` is then in
the libc stub that made the system call.  An unwinder stepping out of
the trampoline lands in that stub, and if the stub has no FDE, the
walk ends there: an unwinder treats an address without unwind
information as the bottom of the stack.  A crash reporter, a sampling
profiler or a sanitizer's report then shows the handler and the stub,
and nothing of the program that called it.

The stubs are generated from `lib/libc/sys/Makefile.inc` with the
macros in `lib/libc/arch/x86_64/SYS.h`.  On x86_64 the complete stubs
(`PSEUDO`, `PSEUDO_NOERROR`, `RSYSCALL`, `RSYSCALL_NOERROR`,
`WSYSCALL`) carry CFI through one macro:

```
#define _PSEUDO_ENTRY(x,y)						\
	ENTRY(x);							\
	.cfi_startproc;							\
	SYSTRAP(y)
```

and end with `.cfi_endproc` before `END(x)`.  No further directives are
needed, because a stub never moves the stack pointer: it loads the
system call number into `%eax`, moves the fourth argument from `%rcx`
to `%r10` (`syscall` overwrites `%rcx`), executes `syscall`, and either
returns or, on error, jumps to `__cerror`, which sets `errno`.  The
CIE's initial rules (CFA = `%rsp`+8, return address at CFA−8) describe
every instruction of it.

`.cfi_startproc` goes *after* `ENTRY`, not before, because `ENTRY` ends
with `_PROF_PROLOGUE` (`sys/arch/amd64/include/asm.h`).  In the
profiled libc (`GPROF`) that prologue pushes `%rbp`, calls `__mcount`
and pops `%rbp` again; while it runs, the initial rules are wrong.  It
leaves the stack as it found it, so after it the initial rules hold
again, and starting the FDE there leaves the prologue undescribed
rather than described wrongly.  In the ordinary libc the prologue is
empty and the FDE covers the whole stub.

The hand-written stubs in `lib/libc/arch/x86_64/sys/*.S` and
`lib/libc/compat/arch/x86_64/sys/*.S` describe what each does:

- Stubs with code after the system call (`__fork`, `_pipe`,
  `_getcontext`, compat `sigpending`) use `_SYSCALL`, which opens the
  FDE like `_PSEUDO_ENTRY`, and end with `SYSCALL_END`, which places
  the jump to `__cerror` and closes it.
- Stubs that push registers say so after each push and pop
  (`.cfi_adjust_cfa_offset`, and `.cfi_rel_offset` for callee-saved
  registers such as `__cerror`'s `%r12`).  A label reached by jumps
  from places with different frame sizes restates the size
  (`.cfi_def_cfa_offset`): the assembler applies directives in address
  order, not in the order control reaches them.
- `__vfork14` pops its return address into `%r9` before the system
  call, because the child runs on the same stack and would overwrite
  it.  Its CFI says so: CFA = `%rsp`+0, return address in `%r9`
  (`.cfi_register rip, r9`).
- In `__clone`, the child returns from the system call on its new
  stack, where nothing above it is a frame.  From the system call on,
  the return address is undefined (`.cfi_undefined rip`), which tells
  an unwinder the stack ends; the parent, which runs the same next
  three instructions, gets its rules back where its own path starts
  (`.cfi_remember_state` / `.cfi_restore_state`).

`tests/lib/libexecinfo/t_stub_backtrace.c` checks the stubs
instruction by instruction.  It sets the trap flag, so every
instruction raises `SIGTRAP`, and the handler walks from the
interrupted registers with libunwind's cursor (`unw_init_local`,
`unw_set_reg`), starting at the interrupted address plus one as a
plain frame.  That applies libgcc's rule (the unwind rule starting at
the address counts, the next instruction's does not), so a failed step
is a fault in the unwind information, not the libunwind problem above.
The walk must pass the interrupted address and reach the frames above
the stub, recovering the callee-saved registers of every call in
progress as the callee found them on entry; in `__clone` from the
system call on (the child, and the parent's next three instructions)
it must stop at the stub.  One case,
`through_sigtramp`, walks the normal way through the trampoline and is
an expected failure until libunwind applies the rule at an interrupted
address.

**A register check needs values the stub would change.**  A missing
or wrong save rule (`.cfi_offset`) goes unnoticed whenever the register
still holds the caller's value at that instruction: the unwinder then
reads the live register, which happens to be right.  That is the
common case, since a stub saves a register only to reuse it, and the
caller's value may even equal what the stub writes.  So the test calls
each stub through an assembly shim, `sentinel_call`, that loads a
distinct sentinel (`0x5a5a5a5a5a5a0001` to `...0006`) into `%rbx`,
`%rbp` and `%r12` to `%r15` just before the call.  A walk through the
shim's frame must recover exactly those values, so a stub that saves a
register without its rule, or with a wrong offset, fails the case at
the latest once it overwrites the register.  On return the shim counts the
registers the stub did not preserve; the child of `vfork`, which must
not return into a frame its parent still owns, calls `_exit` from
inside the shim.

## The unwinder

The interface every unwinder offers is the Itanium C++ ABI's `_Unwind_*`
(`_Unwind_RaiseException`, `_Unwind_Resume`, `_Unwind_Backtrace`,
`_Unwind_GetIP` and the rest).  There must be exactly one in a
process: exceptions thrown by one unwinder's `_Unwind_RaiseException`
carry state that another's `_Unwind_Resume` does not know.

Where it lives depends on `HAVE_LIBGCC_EH` (`share/mk/bsd.own.mk`).
With `yes`, GCC's `libgcc_s` and `libgcc_eh` carry it.  With `no`,
libc carries it, for both compilers' programs.  On x86_64, i386 and
aarch64, `HAVE_LIBGCC_EH` is `no`, and libc compiles in **LLVM's libunwind**
(`lib/libc/unwind/Makefile.inc`):

- the source list is `external/apache2/llvm/libunwind/<arch>.mk`,
  generated from upstream's CMake build at import time
  (`[cmake.unwind-x86_64]` in `external/apache2/llvm/import.conf`), and
  the sources are upstream's, unmodified, in
  `external/apache2/llvm/dist/libunwind`;
- the unwinders for other targets are left out (ARM EHABI, Windows
  SEH, setjmp/longjmp unwinding, WebAssembly);
- the interfaces libunwind exports (`_Unwind_*`, `unw_*`,
  `__register_frame*`) become libc's, and so do its four dynamic
  registration functions, `__unw_add_dynamic_fde`,
  `__unw_remove_dynamic_fde` and the `_eh_frame_section` pair, given
  default visibility by `lib/libc/unwind/unwind_exports.h` (aiBSD);
  everything else is compiled hidden;
- clang's driver links no `libgcc` on NetBSD, and expects exactly this.

On the other architectures without `libgcc_eh`, libc compiles NetBSD's
older unwinder, `sys/lib/libunwind`, which offers the same interface.
`lib/libc/Makefile` makes the choice per library architecture, so the
i386 compatibility libc built on amd64 gets the right one.

Everything that unwinds then uses libc's: libc++abi is built without
its own (`LIBCXXABI_USE_LLVM_UNWINDER=OFF`), `libexecinfo`'s
`backtrace(3)` is `_Unwind_Backtrace` (`lib/libexecinfo/unwind.c`), and
the sanitizer runtimes call it too.  [C++ runtime
libraries](Cxx-runtime-libraries#three-layers) explains how the
unwinder sits under the C++ ABI library and libc++.

**Code compiled at run time.**  A JIT's code has no `.eh_frame` in
any loaded object, so its unwind tables must be registered with the
unwinder, or an exception thrown through it ends the program.
`__register_frame` has two conventions: one FDE per call (macOS, and
LLVM's JIT), or a whole `.eh_frame` section ending in a zero length
word (libgcc's, which JITs written for Linux use).  Both of libc's
unwinders take both (aiBSD), and the first record says which was
passed: a section starts with a CIE, whose CIE id is 0, or is empty,
while an FDE's CIE pointer is never 0.  For LLVM's libunwind this is
glue in libc, outside the pristine sources: `unwind_exports.h` renames
upstream's `__unw_add_dynamic_fde` to a hidden function, and libc's
exported one (`lib/libc/unwind/unwind_register.c`) hands a section to
`__unw_add_dynamic_eh_frame_section` and one FDE to upstream's.
Both key the registration on the address passed, so
`__deregister_frame` removes either unchanged.  NetBSD's older
unwinder (`sys/lib/libunwind`) walks a section's FDEs itself.
FreeBSD's local libunwind change instead always walks from the
address given, so a caller registering one FDE at a time registers
quadratically many entries.

LLVM's ORC JIT (clang-repl, any ORC user) chooses its convention at
configure time: if `__unw_add_dynamic_fde` is found, it registers its
tables one FDE at a time, otherwise it assumes libgcc and passes the
section.  Because libc exports that function, LLVM's target
configuration sets `HAVE_UNW_ADD_DYNAMIC_FDE`, and exceptions thrown
in JIT-compiled code unwind.  `tests/lib/libc/misc/t_unwind_dynamic`
registers and removes an FDE and a section, through
`__register_frame` too, and looks them up with `_Unwind_Find_FDE`.

## C++ exceptions

A `throw` compiles to `__cxa_allocate_exception` and `__cxa_throw`,
both in the C++ ABI library, libc++abi.  `__cxa_throw` fills in the
exception header and calls the unwinder's `_Unwind_RaiseException`,
which works in two phases (`libunwind/src/UnwindLevel1.c`):

1. **Search.**  Walk up from the thrower, frame by frame, and for each
   frame with a personality routine call it with `_UA_SEARCH_PHASE`.
   For C++ code that is libc++abi's `__gxx_personality_v0`
   (`libcxxabi/src/cxa_personality.cpp`).  It reads the frame's LSDA:
   the call-site table that maps each range of the function to a
   landing pad and a list of actions, the `catch` clauses with their
   `type_info` objects.  It answers "a handler is here" when a
   `catch` matches the thrown type, and "keep going" otherwise.
   Nothing is changed in this phase.  If no frame has a handler,
   `std::terminate` runs with the stack intact, which is why a core
   from an uncaught exception still shows the `throw`.
2. **Cleanup.**  Walk up again, calling each personality with
   `_UA_CLEANUP_PHASE`.  A frame with destructors to run has a landing
   pad for them: the personality sets the registers, the unwinder
   jumps there, and the pad runs the destructors and calls
   `_Unwind_Resume` to carry on.  At the frame that matched, the pad
   is the `catch` block itself.

Frames without a personality, which includes C code and the signal
trampoline, are simply stepped over.  So an exception can cross a
signal frame, if the code that raised it in the handler is allowed to
(the compiler must have described the faulting instructions as able
to throw: `-fnon-call-exceptions`), with the caveat on the signal mask
above.  Catching across a C library function that calls back into
C++, `qsort` with a throwing comparison, works the same way, provided
the C code was compiled with unwind tables, which on x86_64 it is.

The personality's type matching is where the `type_info` vtables of
[the dynamic linker chapter](The-dynamic-linker#copy-relocations)
come in: matching a `catch` calls virtual functions of the thrown
type's `type_info`, through its vtable.

## Sanitizers' stack traces

The sanitizer runtimes record stack traces for what they may later
report; asan, for one, records a stack at every allocation and free.
They have two unwinders (`lib/sanitizer_common/sanitizer_stacktrace_libcdep.cpp`
in compiler-rt, under `sys/external/bsd/compiler_rt/dist/compiler-rt`):

- the **fast** unwinder follows the frame-pointer chain.  It is cheap
  enough for every `malloc` and is the default there
  (`fast_unwind_on_malloc`), but it stops at the first function that
  does not keep a frame pointer, and it cannot cross a signal frame,
  which has none.
- the **slow** unwinder is `_Unwind_Backtrace`, libc's unwinder,
  driven by CFI.  It is the default for fatal reports
  (`fast_unwind_on_fatal=0`) and for internal check failures.

A fatal report often comes from a signal: a sanitizer's handler for a
deadly signal, such as asan's `SEGV` report.  The slow unwinder starts in the handler,
crosses the trampoline by its CFI, and continues through the
interrupted code, including, when the signal arrived during a system
call, the stub.  The report's stack is as good as the unwind
information along that path.

The same holds for any other in-process tool: `backtrace(3)` in a
crash handler, a profiler sampling on `SIGPROF`, a garbage collector
scanning stacks.  Debuggers use the same CFI from outside the process
(gdb reads `.eh_frame` as well as `.debug_frame`), so they too walk
through the trampoline and the stubs.

## Writing unwind information in assembly

The rules for an assembly function that a signal can interrupt, or
that an exception or a backtrace may pass through:

- Bracket it with `.cfi_startproc` and `.cfi_endproc`.  A function
  that never moves `%rsp` and never saves a callee-saved register
  needs nothing more.
- After every instruction that moves `%rsp` or the CFA register, say
  where the CFA now is (`.cfi_adjust_cfa_offset`, `.cfi_def_cfa_offset`,
  `.cfi_def_cfa_register`); after every save of a callee-saved
  register, say where (`.cfi_offset`, `.cfi_rel_offset`); when it is
  restored, `.cfi_restore`.
- A label reached by jumps from places with different frame sizes
  restates the size there (`.cfi_def_cfa_offset`): directives apply in
  address order, not in the order control reaches them.
  `.cfi_remember_state` and `.cfi_restore_state` bracket a stretch
  (such as a path only a child process runs) whose rules differ from
  what follows.
- A region the CFI cannot describe is better left outside the FDE than
  described wrongly: a wrong rule sends the unwinder into garbage, a
  missing one only ends the walk.
- Check the result with `readelf --debug-dump=frames-interp` (`-wF`, the
  table of rules per address) or `llvm-dwarfdump --eh-frame`, and, for anything a signal can
  interrupt, with a backtrace from a handler.

## Source pointers

- `sys/kern/kern_lwp.c` (`lwp_userret`), `sys/kern/kern_sig.c`
  (`issignal`, `postsig`, `sendsig`, `sendsig_reset`, `sigexit`),
  `sys/kern/sys_sig.c` (`sys___sigaction_sigtramp`, `sys_setcontext`).
- `sys/arch/amd64/amd64/machdep.c` — `sendsig_siginfo`, `buildcontext`,
  `setregs`; `sys/arch/amd64/include/frame.h` — `struct
  sigframe_siginfo`.
- `lib/libc/sys/__sigaction_siginfo.c`,
  `lib/libc/arch/x86_64/sys/__sigtramp2.S`,
  `lib/libc/arch/x86_64/genassym.cf` (`UC_GREGS_*`).
- `lib/libc/arch/x86_64/SYS.h` (`_PSEUDO_ENTRY`), `sys/arch/amd64/include/asm.h`
  (`ENTRY`, `_PROF_PROLOGUE`).
- `share/mk/bsd.own.mk` (`HAVE_LIBGCC_EH`, `HAVE_LLVM_UNWIND`),
  `lib/libc/Makefile`, `lib/libc/unwind/Makefile.inc`,
  `external/apache2/llvm/libunwind/x86_64.mk`,
  `external/apache2/llvm/dist/libunwind/src/` (`UnwindCursor.hpp`,
  `DwarfParser.hpp`, `UnwindLevel1.c`, `AddressSpace.hpp`),
  `sys/lib/libunwind/` (the older unwinder).
- `external/apache2/llvm/dist/libcxxabi/src/cxa_personality.cpp`.
- `lib/libexecinfo/unwind.c`; `tests/lib/libexecinfo/t_sig_backtrace.c`.
- `sys/external/bsd/compiler_rt/dist/compiler-rt/lib/sanitizer_common/`:
  `sanitizer_flags.inc`
  (`fast_unwind_on_*`), `sanitizer_stacktrace_libcdep.cpp`,
  `sanitizer_unwind_linux_libcdep.cpp`.

See also [The dynamic linker](The-dynamic-linker) for how the objects
whose `.eh_frame` the unwinder searches were loaded.
