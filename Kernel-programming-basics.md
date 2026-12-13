*Part A, chapter 2 (Orientation) · previous: [Orientation](Orientation) · [contents](Home) · next: [Threads, processes and tasks](Threads-processes-and-tasks)*

# Kernel programming basics

This chapter is for a C programmer who knows user space well and is
new to kernels.  It explains how NetBSD's kernel is entered, in which
context each piece of code runs and what that context allows, how to
lock, how to read shared data without locks, how to get memory, how to
touch user memory, how to defer work, how to tear things down and how
memory ordering is spelled; [Debugging the kernel](Debugging-the-kernel)
continues it with the tools for when it goes wrong.  Each
rule comes with the reason for it, because the reasons are what let
you judge a case the rules do not name.  Where Linux does the same job
differently, the section says how, and how the
[compatibility layer](Linux-compatibility-layer) maps one onto the
other.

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
  ([below](#user-memory-copyin-and-copyout)), and page faults on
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

## Execution contexts

Code runs in one of three kinds of context, and the kind decides what
it may do.

| Context | Examples | May sleep? | May take | User memory? |
|---|---|---|---|---|
| thread | system calls, kthreads, workqueue work, `attach` | yes | any lock, `KM_SLEEP` | yes, in a system call (the caller's) |
| soft interrupt | callouts, softint(9) handlers, network input | no; may block briefly on an adaptive mutex | adaptive and spin mutexes, `KM_NOSLEEP`, `pool_cache` | no |
| hard interrupt | device interrupt handlers | no | spin mutexes at or above its IPL | no |

**Interrupt priority levels** (IPLs, spl(9)), lowest to highest:
`IPL_NONE`, the soft levels `IPL_SOFTCLOCK`, `IPL_SOFTBIO`,
`IPL_SOFTNET`, `IPL_SOFTSERIAL`, then `IPL_VM` (most device
interrupts, memory allocation; `IPL_BIO`, `IPL_NET` and `IPL_TTY` are
historical aliases of it, `sys/sys/intr.h`), `IPL_SCHED` (clock, scheduler),
`IPL_HIGH`.  A CPU running at some IPL takes no interrupts at that
level or below.  Holding a spin mutex raises the CPU to the mutex's
IPL, which is how a thread and an interrupt handler that share data
keep the handler from running on the same CPU while the thread holds
the lock (it would spin forever on a lock its own CPU holds).

**Soft interrupts have a thread but should not use it.**  A softint
runs in a dedicated thread bound to its CPU (`sys/kern/kern_softint.c`
explains the design).  On ports with fast softints it borrows the CPU
from the interrupted thread without a full context switch, and only
becomes a real thread if it blocks.  So a softint *may* block
briefly on an adaptive mutex, but everything else at its level waits
meanwhile: it may not sleep on a condition variable, wait for memory,
or do anything long.  It has no address space of its own, so it may
not touch user memory.  Callouts run in the `IPL_SOFTCLOCK` softint.

**Hard interrupts have no thread.**  A handler runs on top of
whatever the CPU was doing.  There is no thread of its own to put to
sleep, so it may not sleep or block, and taking an adaptive mutex
there is a bug (`LOCKDEBUG` reports "acquiring sleep lock from
interrupt context").

**Telling which context a line runs in.**  Follow the call graph back
to its entry: who calls this function, and who calls them, until you
reach a system call, an interrupt handler (`pci_intr_establish_xname`,
`intr_establish` callers), a softint or callout function, or a
thread.  Conventions help: a function named `*_locked` or with a
`KASSERT(mutex_owned(&sc->sc_lock))` at the top is called with that
lock held; `*_intr` functions are interrupt handlers.  At run time,
`cpu_intr_p()` is true in a hard interrupt and `cpu_softintr_p()` in a
soft one, and `curlwp` is the thread whose stack is in use (in a hard
interrupt, the interrupted one).

**"May I sleep here?"**  Sleeping (waiting on a condvar, `kpause`,
`KM_SLEEP`, taking an adaptive mutex that may be held) is allowed only
in thread context, with no spin mutex held, preemption enabled and no
pserialize read section open.  `ASSERT_SLEEPABLE()`
(`assert_sleepable()` in `sys/kern/kern_lock.c`) panics in a hard or
soft interrupt, in the idle loop and in a pserialize read section;
held spin mutexes are caught by `LOCKDEBUG` at the sleep itself.  The
compat layer's `linux_can_sleep()` (`drm2/linux/linux_sched.c`) asks
the whole question as a predicate, for Linux code that chooses its
behaviour by context: false in a hard or soft interrupt, in a
pserialize read section, with preemption disabled, or with a spin
mutex held on this CPU (`MUTEX_NO_SPIN_ACTIVE_P()`); true while
`cold`.

**While the kernel is `cold`.**  Until `configure2()` starts the
clocks (`sys/kern/init_main.c`), the global `cold` is 1, and sleeps
return at once (`sleepq_dontsleep()` in `sys/sys/sleepq.h`): there is
no clock to wake a sleeper.  Drivers attached at boot that must wait
for hardware use `delay(9)`, a busy-wait, while `cold`, and
`kpause()` or a condvar afterwards; a driver that only sleeps waits
no time at all during boot.  The same holds after a panic.

**The kernel lock.**  NetBSD was once single-threaded in the kernel,
and one global spin lock, `kernel_lock` (`KERNEL_LOCK()`,
`sys/kern/kern_lock.c`), still serializes code that has not declared
itself safe without it.  It is taken for you around anything not
marked MP-safe: an interrupt handler at `IPL_VM` registered without
the MP-safe flag (`intr_biglock_wrapper()` in
`sys/arch/x86/x86/intr.c`), a callout without `CALLOUT_MPSAFE`, a
softint without `SOFTINT_MPSAFE`, a kthread without `KTHREAD_MPSAFE`,
a workqueue without `WQ_MPSAFE`, a character device without
`D_MPSAFE` in its `cdevsw`, every vnode operation on a file system
whose mount lacks `IMNT_MPSAFE` (`vop_pre()` in
`sys/kern/vnode_if.c`; NFS is one).  It is released while its holder sleeps
and taken again on wakeup (`sleepq_enter()` and `sleepq_block()` in
`sys/kern/kern_sleepq.c`), so it protects only the stretches between
sleeps.  New code does its own locking and sets the flags.

**Linux** has the same three kinds (process context, softirq/tasklet,
hardirq) and the same rule; its code says `might_sleep()` where
NetBSD says `ASSERT_SLEEPABLE()`, and chooses allocation flags by
context (`GFP_KERNEL` may sleep, `GFP_ATOMIC` may not).  The compat
`GFP_*` flags map to `KM_SLEEP`/`KM_NOSLEEP`.

## Locks

### mutex(9)

**NetBSD.**  One mutex type, mutex(9), in two kinds chosen at
initialization by the IPL:

```c
mutex_init(&sc->sc_lock, MUTEX_DEFAULT, IPL_NONE);	/* adaptive */
mutex_init(&sc->sc_intr_lock, MUTEX_DEFAULT, IPL_VM);	/* spin */
```

An **adaptive** mutex (`IPL_NONE` or a soft IPL) protects data shared
between threads, and between threads and soft interrupts.  A thread
that finds it held spins as long as the owner is running on another
CPU, since the owner will likely release it soon, and sleeps on a
turnstile otherwise (`mutex_vector_enter()` and `mutex_oncpu()` in
`sys/kern/kern_mutex.c`, `sys/kern/kern_turnstile.c`).  The turnstile
lends the sleeper's priority to the owner, so a low-priority owner is
not starved by the threads waiting for it.  An adaptive mutex may not
be taken from a hard interrupt.

A **spin** mutex (`IPL_VM`, `IPL_SCHED`, `IPL_HIGH`) protects data
shared with a hard interrupt handler.  Taking it raises the IPL to
the mutex's level and busy-waits.  Its holder must not sleep, and so
must not take an adaptive mutex or any other sleeping lock; hold it
only for a few instructions.  Its IPL must be at least that of every
interrupt handler that takes it.

Rules that hold for both:

- A mutex is not recursive.  Taking one you hold deadlocks
  (`LOCKDEBUG` reports "locking against myself").
- `mutex_owned(&m)` is for assertions only, never for locking
  decisions.  For a spin mutex it says only that some code on this CPU
  may hold it, so it cannot assert that a spin mutex is *not* held.
- `mutex_init()` may sleep; initialize locks in `attach` or at module
  load, not in interrupt context.  `mutex_destroy()` the lock before
  freeing the memory it lives in.
- Mutex entry and exit are acquire and release barriers
  ([below](#atomics-and-memory-ordering)): data written under a mutex
  is visible to the next holder.

### condvar(9): waiting for a condition

A thread that must wait until something becomes true sleeps on a
condition variable, with the mutex that protects the condition as its
*interlock*:

```c
mutex_enter(&sc->sc_lock);
while (sc->sc_busy) {				/* always a loop */
	error = cv_wait_sig(&sc->sc_cv, &sc->sc_lock);
	if (error)				/* EINTR or ERESTART */
		goto out;
}
sc->sc_busy = true;
out:
mutex_exit(&sc->sc_lock);

/* the other side */
mutex_enter(&sc->sc_lock);
sc->sc_busy = false;
cv_broadcast(&sc->sc_cv);
mutex_exit(&sc->sc_lock);
```

- `cv_wait` releases the mutex only once the thread is on the sleep
  queue, and takes it again before returning.  That closes the window
  between testing the condition and sleeping: the waker must hold the
  mutex to change the condition, so it cannot signal in between.
- **Always wait in a loop.**  Wakeups can be spurious, and another
  thread may have consumed the condition between the wakeup and the
  return.  Re-check under the mutex.
- `cv_wait` cannot be interrupted and must be kept short (the
  manual says under a second).  Waits a user can be stuck in use
  `cv_wait_sig`, which returns `EINTR`, or `ERESTART` if the signal's
  handler asked for restart; pass that error straight back from the
  system call, and `syscall()` restarts it.  `cv_timedwait` returns
  `EWOULDBLOCK` on timeout.
- `cv_signal` wakes one waiter and `cv_broadcast` all.  Change the
  condition and signal with the mutex held, or immediately after
  releasing it.

`kpause(wmesg, intr, ticks, mtx)` sleeps for a time with no condition
to wait for; `mtx`, if given, is released for the sleep.  The old
`tsleep`/`wakeup` interface still exists, but new code uses condvars.

### rwlock(9)

Readers-writer locks let many readers in at once, or one writer:
`rw_enter(&l, RW_READER)` or `RW_WRITER`, `rw_exit`.  They are
sleeping locks, never usable from interrupts.  `rw_tryupgrade` turns a
read hold into a write hold only if no one else holds it; when it
fails, release, take the write lock, and re-check what you read,
since it may have changed in between.  A read lock pays off only when
reads are frequent, long and rarely overlap writes; otherwise a mutex
is cheaper.

### Before the system is warm: who excludes whom

While the kernel is `cold`, code often assumes one CPU and protects
shared state by raising the interrupt level alone.  That holds only
while exactly one thread runs.  The entropy pool is an example of
doing it properly (`kern_entropy.c`): while cold, samples go straight
into the global pool, and exclusive access to it is **the global
entropy lock together with the raised interrupt level**
(`entropy_cold_enter()`, `entropy_cold_exit()`):

- the lock is taken once it exists (before `entropy_init()` only one
  thread runs) and unless the caller is a hard interrupt handler,
  which meets only the thread it interrupted and is kept out by the
  interrupt level;
- it is taken *before* the level is raised, so nobody waits for an
  adaptive lock with interrupts blocked;
- each function reads `cold` once and releases what it took, since
  another thread may clear `cold` in between (the booting thread does);
- a caller that may hold spin locks (`entropy_enter_intr()`) only tries
  the lock and drops the sample if it is taken, and a sample is
  dropped whole or entered and counted under one hold;
- around a source's callback the lock and the level are given up, so
  the callback can take the lock itself at the low level.

On hardware this changes nothing, since the boot CPU is alone while
cold; it matters where threads run while cold, as in a rump kernel,
whose clock thread enters samples while another thread uses the pool.
`tests/models/kern/EntropyCold.tla` models the clock thread, an
extracting thread and the booting thread.

### Lock order

Two locks taken in opposite orders by two threads deadlock.  NetBSD
does not check lock order at run time: there is no lock-order witness
in the kernel.  The order is part of the design and lives in a "Lock order" comment
at the top of the file (`sys/kern/vfs_bio.c`: `bufcache_lock` before
each buffer's `b_objlock`; `kern_event.c`, `sys_futex.c` and
`uvm_aobj.c` have longer ones), and a deadlock shows up as threads stuck in
`tstile` or a condvar's wait message in `ps`, analysed with ddb's
`show all locks` (with `LOCKDEBUG`) and `show lock <address>`
([Finding a deadlock](Debugging-the-kernel#finding-a-deadlock)).  The
practical rules: take locks in one global order (outer subsystem
before inner object, parent before child), never call out to code
that may take your callers' locks while holding your own, and drop
locks before calling into another subsystem when you can.

What `LOCKDEBUG` does check (`sys/kern/subr_lockdebug.c`): recursion
("locking against myself"), sleeping locks taken from interrupts,
locks held where the thread sleeps (`lockdebug_barrier()`: "spin
lock held", "sleep lock held"), releasing a lock one does not own, and
freeing memory that contains a live lock (`lockdebug_mem_check()`,
from `kmem_free` and `pool_put`).  `MUTEX_NODEBUG` opts a mutex out
where that is intended.  lockstat(8) measures contention.

**Linux** has distinct types: `struct mutex` (sleeping), `spinlock_t`
(spinning, with `_irq`/`_irqsave` variants that also disable
interrupts), `rwlock_t`, `struct rw_semaphore`, `struct semaphore`,
and wait queues for sleeping on conditions.  Its lockdep does check
order at run time.

**Compat.**  `struct mutex` is an adaptive kmutex; `spinlock_t` a spin
kmutex at `IPL_VM` — the level DRM interrupts are established at
(`IPL_DRM`), so `spin_lock_irqsave` needs no extra work;
`rwlock_t` likewise.  Name clashes are real: Linux's
`mutex_init(struct mutex *)` and NetBSD's `mutex_init(kmutex_t *, type,
ipl)` share a name, so the compat macro dispatches on the argument type
with C11 `_Generic`.  Linux's statically initialized locks
(`DEFINE_MUTEX`) are run through the static-initializer framework
(see "Static initialization" in the [compat layer](Linux-compatibility-layer)
chapter).  Linux wait queues are built on condvars
([compat layer](Linux-compatibility-layer#wait-queues--linuxwaith-linux_waitc)).

## Reading without locks

Locks cost a shared cache line that every reader writes.  For data read
on every packet or every system call and changed rarely (routing
tables, interface lists, file system mounts), NetBSD has three
mechanisms, each a different trade between how long a reader may hold
on and what it costs to wait for readers.

**pserialize(9): short read sections.**  A reader brackets a short,
non-sleeping section with `s = pserialize_read_enter()` and
`pserialize_read_exit(s)`.  Entering raises the CPU to
`IPL_SOFTSERIAL` (`sys/kern/subr_pserialize.c`), which also blocks
preemption, and touches only CPU-local state: no shared write at all.
A writer, under its own lock, unpublishes the object (removes it from
the list, with a release store), then calls `pserialize_perform()`,
which waits until every CPU has passed through a point outside any
read section.  After that, no reader can still hold a pointer to the
object, and the writer frees it.

The wait is a **cross-call**, xcall(9): `pserialize_perform()` runs
`xc_barrier(XC_HIGHPRI)`, which makes every CPU run an empty function
in a softint at `IPL_SOFTSERIAL` (`sys/kern/subr_xcall.c`).  A CPU can
run it only once its IPL drops below that level, that is, once it has
left any read section, so the cross-call finishing proves that every
CPU has.  Low-priority cross-calls (`xc_broadcast` without
`XC_HIGHPRI`) run in a bound kthread per CPU instead.  **This is why a
thread that never yields can stall it** — and in a rump kernel,
which never preempts, a spinning thread stalls every grace period and
every `kthread_create` (see [testing](Testing#rump-pitfalls)).

**Deferred frees: `pserialize_defer()` (aiBSD).**  Each
`pserialize_perform()` is one grace period, and each grace period is
a high-priority cross-call: an interprocessor interrupt to every CPU,
a softint run on each, and the writer asleep until the last one has
run.  A writer that removes many objects pays that per object; a
writer that may not sleep (in a softint, or inside a read section)
cannot pay it at all.  `pserialize_defer(cb, fn)` hands the free off.
The object embeds a `struct pserialize_cb`; the writer unlinks the
object and queues the callback on its CPU's queue, a lock-free stack,
and returns at once.  It never sleeps, and works from thread or
softint context, inside a read section too (not from a hardware
interrupt).  A reclaimer thread, `pszdefer`, takes every CPU's queue
at once, waits for one grace period that starts after the take (the
same `xc_barrier(XC_HIGHPRI)`), and runs the whole batch in thread
context, with a preemption point between callbacks.  So the cost of
a grace period is shared by every object in the batch: one grace
period per batch, not one per object, and the busier the writers, the
larger the batches.  The grace period must start after the take: a
callback queued while one runs waits for the next batch, because its
CPU may already have passed its quiescent point for the current one
before the object was unlinked, and a reader there may since have
picked the object up.  Each queue is pushed only by its own CPU and
taken whole, never popped one entry at a time, so the lock-free stack
has no ABA problem.

**Why the wakeup goes through a softint.**  The pusher may be inside
a read section or a softint, where taking the reclaimer's adaptive
mutex to signal its condition variable could block.  So the first
push onto an empty queue sets a kick flag (an atomic swap: one kick
per round) and schedules a softint, and the softint takes the lock
and wakes the thread.  The reclaimer clears the flag *before* it takes
the queues, with a full barrier on each side.  A push that the take
misses then finds its queue empty, kicks, and finds the flag clear,
so the softint is scheduled again.  Cleared after the take, the flag
could still be set when such a push looks at it, and the reclaimer
would sleep with work queued: a lost wakeup.

**The barrier: the batch in flight plus one.**
`pserialize_defer_barrier()` waits until every callback queued before
the call has run, before a module that queued callbacks is unloaded
or a pool_cache whose objects they free is destroyed.  With no batch
in flight, the next batch takes every queue, so one batch is enough.
With a batch in flight, its take may have come before the caller's
callbacks were queued; they run in the batch after it, so the barrier
waits for two.  Callbacks queued by callbacks may still be pending
when it returns.  It may not be called from a callback (the reclaimer
would wait for itself; asserted), nor before the reclaimer has started
(a panic: no earlier caller exists to serve, and a synchronous drain
there could not act as a barrier against concurrent callers).  A rump
kernel without threads has no grace periods at all,
`pserialize_perform()` included, and does not start the reclaimer.
`vmstat -e` counts the batches, the callbacks and the largest batch
(group `pserialize`).

Two models check the protocol
([Models of kernel protocols](Models-of-kernel-protocols)):
`kern/PszDefer.tla`, for readers against frees (no reader holds a
freed object; every unlinked object is freed), and
`kern/PszDeferKick.tla`, for the wakeup and the barrier (every queued
callback runs; a barrier that returned has seen its callbacks run;
every barrier returns).  The test `tests/modules/t_pszdefer` runs
readers and writers on every CPU through the `psz_tester` module.
What is still to come -- pool_cache integration, the LinuxKPI's
`call_rcu()` on top of it, references for long sleeping readers -- is
[core change 89](Backlog#netbsd-core-changes).

**psref(9): references held across sleeps, on one CPU.**  A reader
finds the object in a pserialize read section, takes a passive
reference with `psref_acquire()`, leaves the section, and may then
sleep while holding the reference.  The reference is recorded on the
current CPU, so it is cheap, but the thread must stay on that CPU
(`curlwp_bind()`) and may not hand the reference to another thread.
The writer's `psref_target_destroy()` waits until all references are
gone.  The network stack uses it for interfaces and routes.

**localcount(9): references across sleeps and CPUs.**  Per-CPU
counters, so taking and dropping a reference costs no shared write,
and references may migrate between CPUs.  Draining is expensive (a
cross-call plus a wait), and each object costs eight bytes per CPU, so
it suits objects of which there are a few dozen, such as devices
(`device_acquire()` in `subr_autoconf.c`) and device switch entries
(`cdevsw_lookup_acquire()` in `subr_devsw.c`), not thousands.

Plain atomic reference counts (`atomic_inc_uint`, `atomic_dec_uint_nv`)
remain the right tool when references move between threads freely and
contention is low.

**An unlocked read of flags is a snapshot.**  Fast paths often read a
word of flags without its lock, to skip the lock when nothing is to
be done.  The reasoning that makes that safe usually covers one
direction only: a flag **set** after the read is caught later (setting
it also posts an AST, so the thread comes down the path again).  A flag
**cleared** after the read is not: the thread takes the lock and acts
on what it read, which is no longer true.  Whatever the decision
depends on is read again under the lock before acting on it.

`lwp_userret()` is the example.  An LWP created suspended
(`_lwp_create` with `LWP_SUSPENDED`) is made runnable with
`LW_WSUSPEND` set and suspends itself on its way to user space, after
reading `l_flag` without locks.  `lwp_continue()`, under `p_lock` and
the LWP lock, clears `LW_WSUSPEND` and wakes the LWP only if it is
already `LSSUSPENDED`.  A continue that lands between the unlocked
read and the LWP taking `p_lock` clears the flag, finds nothing to
wake, and the LWP then suspends itself for good.
`pthread_create()` with `PTHREAD_EXPLICIT_SCHED` does exactly that
sequence -- create suspended, set the scheduling parameters, continue
-- so without a second look such a thread can fail to start, and
`pthread_join()` on it waits for ever.  The suspend path checks
`LW_WSUSPEND` again under both locks and goes on if it is gone
(`tests/lib/libpthread/t_explicit_sched`; model
`tests/models/kern/LwpContinue.tla`, property NotLost).  The comment on
the unlocked read reasons about flags being set only.  Such a race
needs nothing but timing, so a change in interrupt timing anywhere can
turn a rare loss into a common one.

**Linux** uses RCU everywhere: `rcu_read_lock()`/`rcu_read_unlock()`
around readers, `rcu_dereference()` to load a protected pointer,
`rcu_assign_pointer()` to publish, `synchronize_rcu()` to wait for
readers, `call_rcu()`/`kfree_rcu()` to free later.

**Compat.**  `rcu_read_lock()` is `kpreempt_disable()`;
`synchronize_rcu()` is a low-priority cross-call to every CPU
(`linux_rcu.c`), which runs in each CPU's cross-call thread and so
waits for every section with preemption disabled; `call_rcu()`
callbacks go onto one list under one lock, for a garbage-collection
thread that waits for a grace period and runs them.  pserialize's
high-priority cross-call runs in a softint, which a section with only
preemption disabled does not hold off, so its grace period does not
cover these readers.
`rcu_dereference()` is a consume load, `rcu_assign_pointer()` a
release store.

## Memory

Kernel memory is **wired**: it is never paged out, so touching it
never faults and never sleeps.  That is what makes it usable from
interrupt handlers and under spin locks, and also why it is scarce:
every byte allocated is physical memory taken from user programs.

**kmem(9)** is the general allocator:

```c
p = kmem_alloc(sizeof(*p), KM_SLEEP);	/* never fails */
...
kmem_free(p, sizeof(*p));		/* the same size, always */
```

- `KM_SLEEP` may sleep until memory is available and then cannot
  fail: no NULL check.  `KM_NOSLEEP` may return NULL and is
  discouraged; where sleeping is impossible because of a held lock,
  allocate before taking the lock (kmem(9) shows the retry pattern).
  It fails only when memory is short, not because another thread is
  growing the same pool ([UVM internals](UVM-internals#growing-a-pool-and-when-a-get-that-may-not-sleep-fails)).
  The general rule: allocate where you may sleep (attach, open) with
  the sleeping flag; on a data path that may not sleep, drop the frame
  or request when a no-wait allocation fails, and count it.
- `kmem_free` needs the size that was allocated.  Kernels with
  `DIAGNOSTIC` check it (`KMEM_SIZE`), and a mismatch panics.
- `kmem_alloc(0, ...)` is illegal, and so is freeing NULL.
- Sizes up to 16 KiB come from per-size pool caches (`kmem_cache[]`
  and `kmem_cache_big[]` in `sys/kern/subr_kmem.c`), larger ones
  directly from the kernel's virtual memory arena.
- From interrupt context, use `kmem_intr_alloc` or, better, a
  pool cache.

**pool_cache(9)** is for many objects of one size: network buffers,
vnodes, per-request structures.  `pool_cache_init(size, align, ...,
wchan, palloc, ipl, ctor, dtor, arg)` creates one; `pool_cache_get`
and `pool_cache_put` allocate and free.  It keeps per-CPU caches of
free objects, so most allocations touch no shared state, and it can
run a constructor once per object rather than once per allocation
(objects come back constructed).  The `ipl` argument is the highest
IPL it is used from.

**UVM** (`sys/uvm`) manages all of memory; the
[virtual memory chapter](Virtual-memory) explains it.  Drivers meet it
for large or page-granular kernel memory (`uvm_km_alloc(kernel_map,
size, align, UVM_KMF_WIRED | UVM_KMF_ZERO)`), and for memory a device
reads or writes, which goes through bus_dma(9), never through kernel
virtual addresses directly ([Memory and DMA](Memory-and-DMA)).

### User memory: copyin and copyout

A user pointer handed to the kernel is a number the user chose.  It
may point at nothing, at memory that is paged out, at memory another
thread unmaps a moment later, or at the kernel itself.  So the kernel
never dereferences one.  It copies:

```c
error = copyin(uaddr, &args, sizeof(args));	/* user -> kernel */
if (error)
	return error;				/* EFAULT */
...
error = copyout(&result, uaddr, sizeof(result));	/* kernel -> user */
```

`copyin`/`copyout` (`sys/arch/amd64/amd64/copy.S`) first check that
the whole range lies below `VM_MAXUSER_ADDRESS`, so a user cannot make
the kernel copy to or from kernel memory.  Then they copy with plain
instructions.  If a page is not resident, the fault handler pages it
in, sleeping if necessary.  If the address is invalid, `trap()`
(`sys/arch/amd64/amd64/trap.c`) looks the faulting instruction up in
`onfault_table`, a list of the copy routines' address ranges, and
instead of panicking resumes at the routine's fault label with
`EFAULT` as the return value.  On CPUs with SMAP the
kernel cannot touch user pages at all except between the
`SMAP_DISABLE`/`SMAP_ENABLE` (`stac`/`clac`) these functions
execute, which turns an accidental direct dereference into a fault.

Consequences:

- `copyin` and `copyout` may sleep, so they are for thread context
  only, never under a spin lock, and they only reach the *current*
  process's memory.
- Copy once, then validate the copy.  Reading a user value twice lets
  another user thread change it in between (a "double fetch").
- `copyinstr` copies a string with a length limit; `ufetch_32`,
  `ustore_32` and their siblings (`sys/kern/subr_copy.c`) move single
  words.  `uvm_vslock()` wires a user range for the duration of an I/O
  that needs it resident.
- ioctl(2) handlers get a kernel pointer: `sys_ioctl()`
  (`sys/kern/sys_generic.c`) copies in the argument whose size the
  command's `_IOW`/`_IOWR` encoding declares, and copies it out after
  a successful handler for `_IOR`/`_IOWR`.  For `_IOR` alone it zeroes
  the buffer first, so a handler that fills only part of it leaks no
  kernel memory.  Pointers *inside* that structure are still user
  pointers and need `copyin`.

## Time and deferring work

### Time

The whole path from clock to scheduler -- timecounters, clock
interrupts, the tick, callouts, sleeps, user timers and how the
scheduler picks a thread -- is in
[Time, timers and scheduling](Time-timers-and-scheduling); the points
below are what a driver writer needs first.

- `hz` clock interrupts per second drive `hardclock()`; `getticks()`
  counts them.  Callouts and timeouts are in ticks; `mstohz(ms)`
  converts.  Where a port has one-shot timers under clockintr(9) (x86),
  `hardclock()` is one event on a per-CPU queue of clock events rather
  than the timer's own period
  ([layer 1 of the timer plan](Plan-high-resolution-timers-and-realtime#layer-1-clock-interrupt-queues)).
- **Idle CPUs stop the tick** there: an idle CPU parks its hardclock
  until the first tick callout on its wheel needs it, so no CPU in
  particular counts ticks.  `getticks()` is kept by the time: every
  ticking CPU raises it to the count of its own period, and while no
  CPU ticks a read computes it from the time.  It stays monotone and
  never runs ahead of the time, but it is not "one more per
  interrupt": code that counts its own hardclock calls, or expects a
  callout per tick on an idle CPU, is wrong.  A callout scheduled
  onto a stopped CPU wakes it if due before its parked hardclock
  ([idle CPUs without a tick](Plan-high-resolution-timers-and-realtime#idle-cpus-without-a-tick)).
- **Due at a time rather than a tick**: `callout_schedule_ns(c, when,
  slack)` and `callout_reset_ns()`, `kpause_ns()`,
  `cv_timedwait_ns()` and `cv_timedwait_sig_ns()` take an absolute
  deadline in nanoseconds of uptime (`callout_nsecuptime()` plus the
  duration) and a slack: not before `when`, by `when + slack` as far
  as the hardware goes.  Where clockintr runs they wake within
  microseconds; elsewhere at the next tick
  ([layer 2](Plan-high-resolution-timers-and-realtime#layer-2-callouts-and-sleeps-due-at-a-time)).
  **A wait loop computes its deadline once** and passes the same one
  on every round, so the waits add up to the timeout; recomputing a
  relative timeout each round adds the rounding of every round.
- `getmicrouptime()`, `getbinuptime()` read the time cached at the last
  windup of the timecounter, which a tick or, while no CPU ticks, the
  read itself brings about (cheap, 1/`hz` resolution); `microuptime()`, `binuptime()`
  query the timecounter (precise, slower).  *Uptime* is monotonic;
  `microtime()` and friends give wall-clock time, which can be set
  backwards.  Measure intervals with uptime.
- `delay(us)` busy-waits, for short hardware waits and while `cold`;
  `kpause()` sleeps.

### Deferring work

| Need | NetBSD | Linux | Compat |
|---|---|---|---|
| run later in a thread | workqueue(9) | workqueue (`queue_work`) | `linux_work.c` on NetBSD threads |
| run after a delay | callout(9) (softint context) | `timer_list`, delayed work | callouts; delayed work arms a callout |
| fine-grained timer | `callout_schedule_ns` (a deadline and a slack) | `hrtimer` | `linux_hrtimer.c` on tick callouts ([Backlog](Backlog#compat-layer-gaps)) |
| short work from interrupts | softint(9) | softirq, tasklet, `irq_work` | tasklets and irq_work on softints |
| long-lived thread | kthread(9) | kthread | `linux_kthread.c` (see [threads](Threads-processes-and-tasks)) |
| ordered work items | a dedicated workqueue | `kthread_worker` | an ordered Linux workqueue |
| tasks with counts, priorities, cancel (FreeBSD code) | taskqueue(9) | -- | -- |

- **callout(9)**: `callout_init(&c, CALLOUT_MPSAFE)`,
  `callout_setfunc(&c, fn, arg)`, `callout_schedule(&c, ticks)`; the
  function runs once, in softint context at `IPL_SOFTCLOCK`, and may
  reschedule itself.  `callout_halt()` before `callout_destroy()`.
- **softint(9)**: `sih = softint_establish(SOFTINT_NET |
  SOFTINT_MPSAFE, fn, arg)` once; `softint_schedule(sih)` from
  anywhere, including hard interrupts, makes `fn` run once soon on the
  same CPU.  Scheduling twice before it runs runs it once.
- **workqueue(9)**: `workqueue_create()` makes one or more kernel
  threads; `workqueue_enqueue(wq, &wk, NULL)` queues a `struct work`
  that may sleep when it runs.  A `struct work` may be queued only once
  at a time.
- **kthread(9)**: `kthread_create(PRI_NONE, KTHREAD_MPSAFE |
  KTHREAD_MUSTJOIN, NULL, fn, arg, &l, "name")`.  The function must not
  return: it ends with `kthread_exit(0)`.  With `KTHREAD_MUSTJOIN`,
  the creator waits for it with `kthread_join(l)`, which is how a
  detach makes sure the thread is gone before freeing what it uses.

Two callout details matter when emulating Linux timers:
`callout_stop()` does not wait and returns whether the callout had
already fired (its function may be running), while `callout_halt()`
waits for a running function to finish.  Linux's `del_timer_sync` and
`hrtimer_cancel` wait; `hrtimer_try_to_cancel` does not.

### Task queues, and how they differ from workqueues

`taskqueue(9)` (`sys/kern/subr_taskqueue.c`) is FreeBSD's task queue
on NetBSD's mutexes, condition variables, kernel threads, soft
interrupts and callouts, for code that comes from FreeBSD.  It is in
every kernel and in rump's librump, because the predefined queues
(`taskqueue_thread`, `taskqueue_swi`, `taskqueue_fast`) are variables
that modules use without asking, as they use workqueue(9).

| | workqueue(9) | taskqueue(9) |
|---|---|---|
| enqueue while queued | not allowed: a `struct work` is on a queue once | allowed: the task runs once and is told how often it was enqueued (its pending count) |
| order | FIFO per queue | by priority |
| cancel | none | `taskqueue_cancel()`: off the queue, the count reported, no thread woken |
| wait | `workqueue_wait()` for one work item | `taskqueue_drain()` (one task), `_drain_all()`, `_quiesce()` (nothing queued or running) |
| delayed | a callout that enqueues | timeout tasks (`taskqueue_enqueue_timeout()`, `_cancel_timeout()`, `_drain_timeout()`) |
| served by | its own threads | its own threads, or a notification function of the caller's; `taskqueue_create_fast()` queues take a spin mutex, for hard interrupt handlers |

**What `taskqueue_block()` guarantees is little**: while a queue is
blocked an enqueue does not notify it, so idle threads stay idle; a
thread already at work, or notified before, goes on taking tasks.
FreeBSD's callers block a queue and then drain a task of it, and the
drain returns only because the running thread keeps going.  For
"nothing runs" there are `taskqueue_quiesce()` and
`taskqueue_drain_all()`.  Where the port differs from FreeBSD:
`taskqueue_cancel()` wakes those draining the task it took off the
queue, and `taskqueue_free()` lets armed timeout tasks fire while the
threads still run.  `tests/models/kern/Taskqueue.tla` models the
counts, block, drain and cancel.

### Recursive mutexes, for imported code only

A `recmutex_t` (`recmutex(9)`) is an adaptive mutex plus its owner and
the number of times the owner entered: `recmutex_enter()`,
`_tryenter()`, `_exit()`, `_owned()`, `_recursed()`.  Code written for
FreeBSD's `MTX_RECURSE` takes a lock in functions that are also called
with the lock held; rewriting every such path is a change to the
imported code, so it gets this type instead.  New code does not use
it.  The rules:

- levels `IPL_NONE` and the soft levels only: the owner is known by
  `curlwp`, and a hard interrupt handler has the `curlwp` of the thread
  it interrupted;
- a wait gives the mutex up (`recmutex_cv_wait()` and its variants,
  and `recmutex_sleep()` for code written for `msleep()`), and requires
  that it was entered once: an outer holder does not expect to lose the
  lock;
- LOCKDEBUG tracks the mutex inside like any other.

`tests/models/kern/Recmutex.tla` checks the owner read without the
mutex, the depth and the wait.

### Callouts bound to a lock

`callout_init_mtx()` and `callout_init_recmutex()` tie a callout to a
mutex or a recursive mutex: the soft interrupt takes the lock before it
calls the function and releases it afterwards (or leaves that to the
function, `CALLOUT_RETURNUNLOCKED`), and `callout_schedule()`,
`callout_reset()` and `callout_stop()` are called with the lock held.
What the binding gives is a decision made under one lock:

- **stop with the lock held** prevents a call that the soft interrupt
  has already taken off the wheel and is waiting to make: it returns
  false, and from then on the callout is neither pending nor active
  and the facility does not refer to it again.  The holder may
  `callout_destroy()` and free it at once, without `callout_halt()`
  (except after `CALLOUT_RETURNUNLOCKED`, when the function may still
  be running);
- **schedule or reset with the lock held** replace such a call by one
  at the new time;
- **`callout_halt()` with the lock as interlock** prevents the call,
  waits for the soft interrupt to let go of the callout, and stops it
  again each time it had to give the lock up.

**The lock must outlive the callout.**  A cancelled soft interrupt still
takes and releases the lock, and one whose function has returned still
releases it, so for that time each CPU keeps the callout's address
(`cc_leaving`) and the lock's (`cc_exec_lock`).  `callout_halt()`
waits for that too, after which the lock may be destroyed.  A callout
freed after `callout_stop()` cannot be halted; for its lock there is
`callout_lock_barrier(lock)`, which returns when no soft interrupt has
that lock left to take or to give up.  The owner of a lock that many
callouts used over time calls it once, with all callouts stopped,
before it destroys the lock.  `callout_halt()` with `NULL` or another
interlock, by a caller holding the callout's lock, is asserted against:
the two would wait for each other.  `tests/models/kern/CalloutLock.tla`
models stop, schedule and halt against a soft interrupt waiting for
the lock.

**Code handed a callout** -- a compat layer's version of FreeBSD's
`callout_drain()`, a teardown path reached both with and without the
lock -- has to know which of the two it may do.
`callout_lock_held(c)` is true if the callout is bound to a lock and
the caller holds it: then `callout_stop()` is exact and the lock's
barrier covers the rest; otherwise `callout_halt()` waits for the
function ([Wi-Fi and net80211](Wi-Fi-and-net80211#locks-callouts-and-sleeping)).

### One soft interrupt runs all of a CPU's callouts

Each CPU has one soft interrupt thread per level, and all the callouts
of a CPU run one after another on its `SOFTINT_CLOCK` thread
(`callout_softclock()`, `kern_timeout.c`).  The timer that ends a
**sleep with a timeout** is one of those callouts, armed on the CPU the
sleeper went to sleep on; so are `kpause()`, `cv_timedwait()`, the
timeouts of `select`, `poll` and `nanosleep`, interval timers, protocol
timers, watchdogs and `heartbeat(9)`.  A soft interrupt thread may block
on an adaptive mutex.  Two consequences:

- **A stall.**  A callout function blocked on an adaptive mutex holds up
  every later callout of its CPU, sleep timeouts included, for as long
  as the owner keeps the mutex.
- **A deadlock.**  An owner that sleeps with a timeout while holding
  that mutex -- legal for an adaptive mutex, and not reported by
  LOCKDEBUG -- waits for its own wake-up if its timer is due on the
  same CPU behind the blocked callout: the soft interrupt waits for the
  mutex, the owner for the timer.  With `options HEARTBEAT` the kernel
  panics "softints stuck"; without it that CPU's timers are dead.

Hence the rule callout(9) states for lock-bound callouts and that holds
for every mutex a callout function takes: **the holder must not sleep
with a timeout, or wait for anything a callout brings about**, and the
lock is for short sections.  At least 82 of the tree's 573 callout
functions take a mutex themselves; nothing checks the rule yet
([Backlog](Backlog#netbsd-core-changes), core change 79).
FreeBSD avoids the deadlock by construction: sleep timeouts run
directly from the timer interrupt (`C_DIRECT_EXEC`), not in the
callout threads, so a blocked callout cannot stall a wake-up; sleeping
with a regular mutex held is an error, which WITNESS reports and,
without WITNESS, the turnstile code panics on when a thread blocks on
a mutex whose owner sleeps; and a callout may be bound
only to a lock that cannot be held across a sleep.

### Kernel threads on a set of CPUs

`lwp_setaffinity(l, set)` restricts an LWP to a `kcpuset(9)` and moves
it there; NULL or an empty set lifts the restriction.  It is the
affinity system call's check-and-migrate without the credential check,
the copy-in and the refusal of system processes, so kernel threads
can be kept near their device.  A set must have an online CPU outside
any processor set.  A thread that `kthread_create()` bound to one CPU,
or one inside a `curlwp_bind()` section, is refused (`EINVAL`): it
relies on staying where it is.  While such a thread sleeps on its CPU,
that CPU cannot be set offline or put into a processor set.  To
restrict a thread before it first runs: `KTHREAD_IDLE`,
`lwp_setaffinity()`, then `setrunnable()` (kthread(9)).
`taskqueue_start_threads_cpuset()` uses it.  In a rump kernel LWPs run
on whichever virtual CPU is free, and the call returns `EOPNOTSUPP`.

### Out of an interrupt handler

A hard interrupt handler runs on whatever thread it interrupted, with
interrupts at its IPL blocked: it may not sleep, because there is no
thread of its own to put to sleep, and it may not wait for anything
that needs a thread or a lower IPL to make progress.  That rules out
more than the obvious `kmem_alloc(KM_SLEEP)` and condvar waits:

- `callout_halt()` waits for a callout running on another CPU, which
  sleeps (it `KASSERT`s `!cpu_intr_p()`);
- `workqueue_wait()`, `xc_wait()`, `pserialize_perform()`, taking an
  adaptive mutex that may be held, detaching devices;
- any function that calls one of these, however deep: a driver's
  "reinitialize the chip" path typically stops its timers and waits for
  them, so it cannot run from the handler either.

The pattern is to note the event in the handler and do the work in a
thread:

```c
/* attach */
workqueue_create(&sc->sc_reset_wq, device_xname(self), foo_reset_work,
    sc, PRI_NONE, IPL_NET, WQ_MPSAFE);

/* interrupt handler */
if (status & FOO_ISR_SYSTEM_ERR) {
	/* only one queued at a time: a work item must not be enqueued twice */
	if (atomic_swap_uint(&sc->sc_reset_pending, 1) == 0)
		workqueue_enqueue(sc->sc_reset_wq, &sc->sc_reset_work, NULL);
}

/* work: thread context, may sleep */
static void
foo_reset_work(struct work *wk, void *arg)
{
	struct foo_softc *sc = arg;
	struct ifnet *ifp = &sc->sc_ec.ec_if;

	mutex_enter(&sc->sc_lock);
	atomic_swap_uint(&sc->sc_reset_pending, 0);
	if (ifp->if_flags & IFF_RUNNING)
		foo_init_locked(sc);		/* stops the callout, waits */
	mutex_exit(&sc->sc_lock);
}

/* detach: wait for queued work, then destroy */
workqueue_wait(sc->sc_reset_wq, &sc->sc_reset_work);
workqueue_destroy(sc->sc_reset_wq);
```

- A `struct work` may be on a queue only once: the flag keeps a second
  interrupt from enqueuing it again before it has run.  The work clears
  the flag first, so an event during the work queues it again.
- The work rechecks the state (`IFF_RUNNING`) under the lock: the
  interface may have been stopped between the interrupt and the work.
- The workqueue's IPL (`IPL_NET`) is the highest IPL from which work is
  enqueued; `WQ_MPSAFE` runs the work without the kernel lock.
- Detach must wait for the work and destroy the queue before freeing
  the softc the work uses.
- softint(9) is the alternative for short work that must not sleep
  either but should leave hard-interrupt context (lower IPL, no
  interrupted thread underneath); it cannot help when the work sleeps.

### Walking the CPUs

`CPU_INFO_FOREACH(cii, ci)` visits every CPU, but what `ci` holds when
the loop ends is up to the port: on the ARM ports it is not NULL.  So
`ci != NULL` after the loop does not say that a CPU was found; keep a
separate result.

### `callout_halt` and its interlock

`callout_halt(c, interlock)` stops a callout and, if its function is
running on another CPU, waits for it to return.  Stopping a callout
while holding the lock the callout function takes deadlocks: the
function waits for the lock, and the caller waits for the function.
The second argument breaks the cycle: if `callout_halt` has to wait, it
releases `interlock` (which the caller must hold), sleeps until the
function has returned, and takes `interlock` again before returning
(`callout_wait()` in `kern_timeout.c`).  So a driver whose tick
function takes `sc_lock` stops it with

```c
callout_halt(&sc->sc_tick, &sc->sc_lock);	/* sc_lock held */
```

and must assume, after the call, that anything `sc_lock` protects may
have changed while it was released.  With `NULL`, the caller must not
hold any lock the callout takes.  Neither form is allowed in interrupt
context.

**A callout stays with the CPU it runs on while its function runs.**
A callout belongs to one CPU (`c_cpu`): it is on that CPU's lists when
pending, and only that CPU's `cc_active` says its function is running.
`callout_halt()`, `callout_wait()` and `callout_destroy()` look for a
running function on the callout's CPU only.  `callout_schedule()` may
move a callout that is not pending to the calling CPU, and a callout
whose function is running is not pending -- so moving it then would
let halt look on the new CPU, find nothing and return at once with the
function still running (its caller then freeing what the function
uses), or let the callout fire on the new CPU beside the invocation
still in progress.  `kern_timeout.c` therefore leaves a callout where
it is while `occ->cc_active == c`.  The shape that meets this: a thread
holding the lock the function waits for schedules the callout again,
then halts it with that lock as interlock -- as the Linux compat
workqueue's delayed work does.  `tests/modules/t_callout` (with
`callout_tester`) runs it on two CPUs, and
`tests/models/kern/CalloutMove.tla` models it
([Models of kernel protocols](Models-of-kernel-protocols)).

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

## Atomics and memory ordering

Two problems hide behind "lock-free" code, and both bite.

**Atomicity.**  `x++` on shared memory is a load, an add and a store;
two CPUs can interleave them and lose an increment.  Atomic operations
do the whole read-modify-write indivisibly: atomic_ops(3)
(`atomic_inc_uint`, `atomic_add_int_nv` returning the new value,
`atomic_cas_uint(p, old, new)` returning what was there,
`atomic_swap_*`).  Plain loads and stores of shared variables should
also be marked — atomic_loadstore(9) `atomic_load_relaxed(p)` /
`atomic_store_relaxed(p, v)` — so the compiler neither tears them nor
caches them in a register.  Marking them also tells KCSAN
([Debugging the kernel](Debugging-the-kernel#checks-compiled-in)) that the race is intended.

**Ordering.**  Compilers and CPUs reorder memory accesses that look
independent.  x86 is fairly strict (stores are not reordered with
other stores, loads not with other loads; a load *can* pass an earlier
store), ARM and POWER much less so — and the compiler reorders on all
of them.  When one thread *publishes* data and another *consumes* it,
order must be stated:

```c
/* producer */                         /* consumer */
obj->field = 42;                       if (atomic_load_acquire(&ready)) {
atomic_store_release(&ready, 1);               use(obj->field);  /* sees 42 */
                                       }
```

A **release** store guarantees that everything before it is visible
before the store itself; an **acquire** load that everything after it
happens after the load.  A release paired with an acquire that reads
its value makes the producer's earlier writes visible to the
consumer's later reads.  The fences membar_ops(3) `membar_release()` /
`membar_acquire()` do the same around a plain or atomic operation;
`membar_sync()` is a full fence.

**Linux names.**  `atomic_t` with `atomic_inc`, `atomic_dec_and_test`,
`atomic_cmpxchg`...; `READ_ONCE`/`WRITE_ONCE` (relaxed);
`smp_load_acquire(p)` and `smp_store_release(p, v)` (both take a
pointer, like NetBSD's — an easy mistake when mapping
`smp_store_release`); `smp_mb()`, `smp_rmb()`, `smp_wmb()`;
`smp_mb__before_atomic()`.  The compat layer maps them in
`<linux/atomic.h>`, `<linux/compiler.h>` and `<asm/barrier.h>`.

Worked examples from this project:

- **Publishing an error before a count** (fence arrays,
  `drm2/linux/linux_dma_fence_array.c`).  Each member fence that
  signals records its error (`atomic_cas_uint` keeps the first), then
  `membar_release()`, then `atomic_dec_and_test(&num_pending)`.  The
  one that brings the count to zero does `membar_acquire()` before
  reading the error.  Without the pair, the last signaller could see
  the count reach zero yet read an error slot that another CPU's
  member had already filled — and report success.
- **Announcing before publishing** (`linux_sched_test.c`).  Two
  threads register: each takes a slot number from one counter, stores
  its task pointer in that slot, then `membar_release()`, then
  increments a "ready" counter; the partner loads "ready" with
  `atomic_load_acquire` before using the slot.  Taking the slot number
  from the "ready" counter itself would announce the slot before the
  pointer is in it, and the partner could read an empty slot.  The
  rule: **publish, then announce** — and the release/acquire pair makes
  the order hold on every CPU.
- **Racing the hardware** (`pmap_cacheattr.c`).  Page-table entries are
  shared with the MMU, which sets the accessed and dirty bits on its
  own.  Rewriting an entry with a plain store can drop a dirty bit set
  between the load and the store; so the code loops on
  `pmap_pte_cas(pte, old, new)` until nothing changed underneath.
- **Ordering for a device, not a CPU** (also `pmap_cacheattr.c`).  A new
  page table is filled, then its address stored in the directory
  entry.  On x86 the stores stay in order, but the *compiler* could
  move the fill after the store; `__insn_barrier()` (a compiler-only
  barrier) prevents it.  The MMU walking the table is the "consumer".
- **Device registers** (`drm2/include/linux/io.h`): `readl` is a
  volatile load followed by `membar_acquire()`, `writel` a
  `membar_release()` followed by a volatile store — so register
  accesses are ordered with the memory accesses around them, as Linux
  promises.

When in doubt, use a lock: mutex(9) entry and exit are acquire and
release.  Lock-free code needs a reason, a comment saying which
release pairs with which acquire, and a stress test.

## Debugging

When something goes wrong (an assertion fires, a lock is held where
it must not be, memory is used after it was freed, the system hangs),
the tools are the checks compiled into debug kernels, the sanitizers,
the in-kernel debugger ddb, crash dumps and DTrace.  They have a
chapter of their own: [Debugging the kernel](Debugging-the-kernel).

## Further reading

style(9), mutex(9), condvar(9), rwlock(9), spl(9), pserialize(9),
psref(9), localcount(9), xcall(9), callout(9), softint(9),
workqueue(9), kthread(9), kmem(9), pool_cache(9), uvm_km(9), copy(9), ufetch(9),
atomic_ops(3), atomic_loadstore(9), membar_ops(3), lockstat(8);
`sys/arch/x86/x86/syscall.c`, `sys/sys/userret.h`,
`sys/kern/kern_mutex.c`, `sys/kern/kern_condvar.c`,
`sys/kern/kern_lock.c` (`assert_sleepable`, the kernel lock),
`sys/kern/kern_softint.c`, `sys/kern/subr_xcall.c`,
`sys/kern/subr_pserialize.c`, `sys/kern/subr_lockdebug.c`,
`sys/kern/subr_kmem.c`, `sys/arch/amd64/amd64/copy.S`,
`sys/external/bsd/common/linux/linux_rcu.c`.  The
[Glossary](Glossary) and the [Source map](Source-map) collect the
terms and places.
