*Part A, chapter 2 (Orientation) · previous: [Orientation](Orientation) · [contents](Home) · next: [Execution contexts and deferred work](Execution-contexts-and-deferred-work)*

# Kernel programming basics

This chapter is for a C programmer who knows user space well and is
new to kernels: the first day in NetBSD's kernel.  It explains what
differs from user space, how the kernel is entered, the style and the
checks, how drivers and modules fit in, and how to tear things down;
then it points to the chapters that go on from here -- execution
contexts, atomics, locks, lock-free reading and memory -- which belong
on the first week's reading list.  Each rule comes with the reason for
it, because the reasons are what let you judge a case the rules do not
name.  Where Linux does the same job differently, the chapters say
how, and how the [compatibility layer](Linux-compatibility-layer) maps
one onto the other.

## What is different from user space

Kernel code is C, but almost every assumption a user program makes is
gone.

- **One address space, no protection inside it.**  Every driver, file
  system and subsystem shares the kernel's address space.  A stray
  pointer write does not crash "your" program; it corrupts someone
  else's data structure, and the panic comes later, somewhere else.
- **Faults are fatal.**  A user program that touches an unmapped
  address gets `SIGSEGV`.  The kernel touching an unmapped kernel
  address panics.  The only faults the kernel survives are the ones it
  expected: user-memory accesses through `copyin` and friends
  ([User memory](Kernel-memory-allocation#user-memory-copyin-and-copyout)), and page faults on
  pageable kernel memory, which drivers rarely use.
- **No libc.**  The kernel links against itself and `libkern`
  (`sys/lib/libkern`, `common/lib/libc`): `memcpy`, `strlcpy`,
  `snprintf` and friends exist, `malloc`, `stdio` and `errno` do not.
  `printf` is the kernel's own (`sys/kern/subr_prf.c`), and drivers
  use `aprint_normal`, `aprint_error` and `device_printf` so messages
  carry the device name and respect `boot -q`/`-v`.
- **No floating point.**  On amd64 the kernel is compiled with
  `-mno-sse -mno-mmx -mno-avx -mno-red-zone -mcmodel=kernel`
  (`sys/arch/amd64/conf/Makefile.amd64`): the FPU and vector
  registers hold the user thread's state, which entering the kernel
  does not save, so kernel code may not touch them.  Code that must (a GPU driver's display
  maths) brackets the use with `fpu_kern_enter()`/`fpu_kern_leave()`
  on x86, or runs in a kthread between `kthread_fpu_enter()` and
  `kthread_fpu_exit()`.
- **A small, fixed stack.**  An amd64 kernel thread has three pages,
  12 KiB, of stack (`UPAGES_STACK` in
  `sys/arch/amd64/include/param.h`), with a red-zone page between it
  and the thread's PCB, so an overflow faults instead of overwriting
  the PCB.  No large arrays on the stack, no deep recursion; GCC
  builds warn above 3,584 bytes per function (`-Wstack-usage`,
  `sys/conf/Makefile.kern.inc`).
- **Everything is concurrent.**  Several CPUs run kernel code at once,
  a kernel thread can be preempted, and an interrupt can arrive
  between any two instructions unless masked.  Every piece of shared
  state needs a stated rule: which lock protects it, or why none is
  needed.
- **Errors propagate by hand.**  There are no exceptions and no
  process to kill.  Every resource acquired has to be released on
  every path, including the error paths that are never tested
  ([Errors and teardown](#errors-and-teardown)).

## How control enters the kernel

Kernel code never "runs" on its own; something enters it.  There are
four ways in, and each decides the context the code runs in:

1. **A system call or trap from user space.**  The CPU switches to
   the calling thread's kernel stack and jumps to a machine-dependent
   entry, which calls C.  On x86 that is `syscall()` in
   `sys/arch/x86/x86/syscall.c`:

   ```c
   code = X86_TF_RAX(frame) & (SYS_NSYSENT - 1);
   callp = p->p_emul->e_sysent + code;
   ...
   error = sy_invoke(callp, l, args, rval, code);

   if (__predict_true(error == 0)) {
   	X86_TF_RAX(frame) = rval[0];
   	X86_TF_RDX(frame) = rval[1];
   	X86_TF_RFLAGS(frame) &= ~PSL_C;	/* carry bit */
   } else {
   	switch (error) {
   	case ERESTART:
   		X86_TF_RIP(frame) -= frame->tf_err;
   		break;
   	case EJUSTRETURN:
   		break;
   	default:
   		X86_TF_RAX(frame) = error;
   		X86_TF_RFLAGS(frame) |= PSL_C;	/* carry bit */
   	}
   }
   userret(l);
   ```

   The table comes from the process's *emulation*: NetBSD's own for
   NetBSD binaries, Linux's for [Linux binaries](Linux-binary-emulation);
   its numbers are an ABI ([Numbered ABI spaces](Numbered-ABI-spaces)).
   A handler is `int sys_foo(struct lwp *l, const struct sys_foo_args
   *uap, register_t *retval)`: it gets the calling thread, its
   arguments (read with `SCARG(uap, name)`), and a place for the
   results, and returns 0 or a positive errno, which reaches user
   space as the carry flag and `errno`.  Two negative values never
   reach user space: `ERESTART` backs the program counter up so the
   call is made again (a signal interrupted a sleep, and the signal's
   handler asked for restart), and `EJUSTRETURN` leaves the registers
   alone (the handler set them itself, as `sigreturn` does).
   Page faults and other traps from user space enter the same way,
   through `trap()`.

   On the way out, `mi_userret()` (`sys/sys/userret.h`) handles
   pending signals and rescheduling, and checks that the call left
   nothing behind: no kernel lock, no locks at all (with `LOCKDEBUG`),
   preemption enabled, no passive references.  Code that returns to
   user space holding a lock is caught here.
2. **A hardware interrupt.**  The CPU stops whatever it was running,
   on any CPU, in user or kernel mode, and runs the handlers registered
   for the interrupt line at its interrupt priority level.
3. **A software interrupt** (softint(9)), scheduled by other kernel
   code, runs on the CPU that scheduled it in a dedicated thread.
4. **A kernel thread** (kthread(9)), created by the kernel, runs a
   function until it calls `kthread_exit()`.  Workqueues, the page
   daemon and the file system syncer are kernel threads.

Everything else, from a callout to a driver's `attach` routine, runs
inside one of these four.

## Style and checks

- **KNF** (Kernel Normal Form, style(9)): tabs, function names at the
  start of the line, declarations at the top of blocks, `/* */`
  comments.  Linux code in `dist/` keeps Linux style; code outside
  `dist/` uses KNF.
- **Assertions**: `KASSERT(cond)` and `KASSERTMSG(cond, fmt, ...)` are
  checked in kernels built with `options DIAGNOSTIC` (and always in
  rump kernels, which build with it); `KDASSERT` only with `DEBUG`.
  `CTASSERT(cond)` is checked at compile time.  Variables used only in
  assertions need `__diagused` to avoid warnings.  Warnings are errors
  (`-Werror`) in kernel builds.  An assertion states an invariant the
  code relies on; it is not error handling, since a kernel without
  `DIAGNOSTIC` does not evaluate it.
- **Errors**: NetBSD functions return positive errno values (`EINVAL`);
  Linux functions return negative ones (`-EINVAL`) or encode them in
  pointers (`ERR_PTR(-ENOMEM)`, `IS_ERR()`, `PTR_ERR()`).  Compat code
  converts at the boundary (`return -error;`).  NetBSD's kernel-only
  pseudo-errors are negative (`sys/sys/errno.h`: `EJUSTRETURN`,
  `ERESTART`, `EPASSTHROUGH` for an ioctl a layer does not handle,
  `EDUPFD`, `EMOVEFD` for cloning devices); Linux-only errnos
  (`ERESTARTSYS`, `EPROBE_DEFER`) are defined past NetBSD's `ELAST`.
  Writing `return SET_ERROR(EINVAL);` (`sys/sys/sdt.h`) fires the
  DTrace probe `sdt:::set-error` in kernels with `KDTRACE_HOOKS`, so
  the origin of an error can be found with a stack trace.
- **Modules do not see kernel options.**  A kernel is compiled with
  `-D_KERNEL_OPT`, and headers include the generated `opt_*.h` files
  only then; a module is compiled for every kernel of its
  architecture, so it sees none of them.  A header that declares a
  function under `#if defined(SOME_OPTION)` and a do-nothing macro
  otherwise therefore gives modules the macro: their calls compile,
  link and silently do nothing.  When a module needs such a function,
  declare it for `_MODULE` as well, and give kernels without the
  option a real function that does nothing, so the module links
  everywhere (`uao_find_swslot()` and `uao_dropswap_range()` in
  `uvm/uvm_aobj.h` are done this way).  To check what a module really
  calls, list its undefined symbols (`nm -u module.kmod`).  What a
  module may call at all is covered in
  [Booting and kernel modules](Booting-and-kernel-modules#what-loadable-modules-ask-of-the-kernels-symbols).

## The rest of the basics

The basics go on in chapters of their own; read them next, in this
order.

- [Execution contexts and deferred work](Execution-contexts-and-deferred-work):
  thread, soft-interrupt and hard-interrupt context and what each may
  do (sleep only in a thread, with no spin mutex held); interrupt
  priority levels; while the kernel is `cold`; time for drivers
  (`getticks()`, deadlines in nanoseconds); callouts, softints,
  workqueues, taskqueues and kthreads, and how to halt them.
- [Atomics and memory ordering](Atomics-and-memory-ordering): atomic
  read-modify-write, marked loads and stores, acquire and release,
  and the barriers that order device registers and page tables.
- [Locks and synchronization](Locks-and-synchronization): adaptive and
  spin mutexes, condition variables, rwlocks, lock order, and the
  kernel lock that code not marked MP-safe still runs under.
- [Reading without locks](Reading-without-locks): pserialize, deferred
  frees, psref, localcount, and Linux's RCU through the compat layer.
- [Kernel memory allocation](Kernel-memory-allocation): kmem, pools
  and pool caches, `uvm_km`, and user memory through `copyin` and
  `copyout`.

Three rules from them carry most of the weight on the first day: know
the context every function runs in; name the lock that protects every
piece of shared state; and allocate with `KM_SLEEP` only where
sleeping is allowed.

## Devices and modules, in brief

Drivers are found and attached by autoconfiguration: a bus driver
enumerates its children and offers each to every driver that could
attach there (`config_found()`); each driver's `match` function scores
the device, and the best one's `attach` runs.  The tree, its
references and detaching are the subject of
[Devices and drivers](Devices-and-drivers); the kernel configuration
files (`files.*`, `config(5)`) that declare drivers and attachments
are in [Building](Building#kernel-configuration).  `drvctl(8)` detaches
and rescans devices at run time, which is the quickest test of a
driver's detach path.

Code can be compiled into the kernel or loaded as a module.  How
modules are found, initialized and given settings, and what the module
loader requires of the kernel's symbols, is in
[Booting and kernel modules](Booting-and-kernel-modules).

## Errors and teardown

Most kernel bugs that are not races live on error paths and in
teardown, because those paths run rarely.  The discipline that keeps
them right:

- **Acquire in one order, release in the reverse.**  `attach` sets up
  resources one after another; on failure it undoes exactly the ones
  already set up, in reverse order, and `detach` undoes all of them in
  the same reverse order.  The usual shape is a ladder of labels:

  ```c
  error = bus_space_map(...);
  if (error)
  	goto fail0;
  sc->sc_ih = pci_intr_establish_xname(...);
  if (sc->sc_ih == NULL)
  	goto fail1;
  error = workqueue_create(...);
  if (error)
  	goto fail2;
  return;

  fail2:	pci_intr_disestablish(pc, sc->sc_ih);
  fail1:	bus_space_unmap(...);
  fail0:	return;
  ```

  An `attach` function returns nothing: a device whose attach fails
  part way stays in the tree, and its `detach` runs later on whatever
  was set up.  So either attach leaves nothing behind on failure, as
  above, or detach checks each resource before releasing it
  (`if (sc->sc_ih != NULL)`).
- **Stop the sources before freeing the state.**  In `detach`, first
  make sure nothing new can start (disable the device's interrupts,
  disestablish the handler, mark the device dying), then wait for what
  is running (`callout_halt`, `workqueue_wait`, `kthread_join`,
  `softint_disestablish`, `pserialize_perform`), and only then free.
  The waits sleep, and several of them wait for code that takes your
  locks, so detach calls them with those locks released.
  Freeing first and stopping later is a use-after-free that happens
  only when an interrupt or callout races the detach.
- **Destroy what you initialize.**  `mutex_destroy`, `cv_destroy`,
  `callout_destroy`, `workqueue_destroy` before the memory goes back;
  `LOCKDEBUG` catches freed live locks.
- **Every reference has an owner.**  Know which code holds each
  reference (on a device, a vnode, a file) and where it is released.
  A path that takes a reference and returns early without releasing it
  leaks; one that releases twice frees early.
- **Fail early, before side effects.**  Validate arguments and
  allocate what may fail (with `KM_SLEEP`, nothing fails) before
  changing shared state, so that an error leaves nothing to undo.

Linux drivers often have a single teardown path that must cope with
any partial state, and the compat layer's teardown functions accept
that ([compat layer](Linux-compatibility-layer#what-linux-code-takes-for-granted)).

## Debugging

When something goes wrong (an assertion fires, a lock is held where
it must not be, memory is used after it was freed, the system hangs),
the tools are the checks compiled into debug kernels, the sanitizers,
the in-kernel debugger ddb, crash dumps and DTrace.  They have a
chapter of their own: [Debugging the kernel](Debugging-the-kernel).

## Further reading

style(9), options(4), autoconf(9), drvctl(8), module(9);
`sys/arch/x86/x86/syscall.c`, `sys/sys/userret.h`,
`sys/arch/amd64/conf/Makefile.amd64`, `sys/conf/Makefile.kern.inc`,
`sys/kern/subr_prf.c`.  The [Glossary](Glossary) and the
[Source map](Source-map) collect the terms and places.
