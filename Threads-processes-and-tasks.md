*Part B2, chapter 3 (The kernel: execution) · previous: [Interrupts, traps and soft interrupts](Interrupts-traps-and-soft-interrupts) · [contents](Home) · next: [Time, timers and scheduling](Time-timers-and-scheduling)*

# Threads, processes and tasks

Every kernel needs a structure for "something that runs" and one for
"the container it runs in".  NetBSD has two, Linux has one that plays
both roles.  This chapter covers both, kernel threads, and how aiBSD
gives Linux code its `current`.

## NetBSD: processes and lightweight processes

| Object | Type | Handle | What it is |
|---|---|---|---|
| process | `struct proc` | `curproc`, a pid | the container: address space (`p_vmspace`), open files (`p_fd`), credentials, signals, name (`p_comm`), its threads |
| LWP | `struct lwp` | `curlwp`, `lwp_t *` | one thread of execution: its own stack, scheduling state, `l_lid` (thread id within the process), `l_proc` (its process), an optional name (`l_name`), flags (`l_flag`, `l_pflag`) |

Every thread in the kernel is an LWP, and every LWP belongs to a
process.  User programs' threads belong to their process.  Kernel
threads belong to **proc0**, the kernel's own process (whose first
thread is `lwp0`); they are marked `LW_SYSTEM`.  `curlwp` is the
running LWP, `curproc` is `curlwp->l_proc`.  What lives in which
structure, an LWP's states and counters, and the locks that guard
them are the subject of
[LWPs, their locks and sleep queues](LWPs-their-locks-and-sleep-queues).

Both structures are large and mostly locked; code outside the kernel
core reads a few fields and calls accessors.  To attach your own data
to one, use **specificdata** (specificdata(9)): create a key once
(`lwp_specific_key_create(&key, dtor)`,
`proc_specific_key_create(...)`), then `lwp_setspecific(key, p)` /
`lwp_getspecific(key)` for the current LWP.  The destructor runs when
the LWP or process goes away, or for every instance when the key is
deleted (as a module unloads).  `lwp_getspecific` needs no lock;
setting may sleep (it may grow the per-LWP table).

### Kernel threads

```c
error = kthread_create(PRI_NONE, KTHREAD_MPSAFE | KTHREAD_MUSTJOIN,
    NULL /* any CPU */, func, arg, &l, "name%d", n);
...
kthread_join(l);	/* if KTHREAD_MUSTJOIN */
```

The thread runs `func(arg)` and ends by calling `kthread_exit(0)`.
When `arg` is NULL the thread function gets the new LWP itself
(`lwp_create` passes `(arg != NULL) ? arg : l2`, `kern_lwp.c`), so
`kthread_create(..., func, NULL, ...)` calls `func(curlwp)`: a thread
function must not test its argument against NULL to choose a mode.
`KTHREAD_MPSAFE` means it does not need the big kernel lock (all new
code should be MP-safe).  With `KTHREAD_MUSTJOIN`, the thread waits in
`kthread_exit` until someone calls `kthread_join`, so the joiner can
rely on the LWP still existing; without it, the LWP is freed as soon
as it exits and must not be touched.  (In rump kernels before
aiBSD's fix, `kthread_join` did not wait for this handshake.)

kthread(9) is for long-lived threads.  For work items, use
workqueue(9) (a pool of threads running queued work), softint(9)
(software interrupts, for short work that must not sleep) or callout(9)
(run a function after a delay, in softint context).

### How a process is created: fork, exec and posix_spawn

`fork(2)` makes a copy of the calling process (`fork1()`,
`sys/kern/kern_fork.c`), and the child usually calls `execve(2)` at
once to replace that copy with a new program
([exec and ELF loading](exec-and-ELF-loading)).  `posix_spawn(3)` does
both in one system call (`do_posix_spawn()`, `sys/kern/kern_exec.c`):
the kernel makes the new process with a fresh, empty address space
instead of a copy, and its first LWP starts not in user space but in
the kernel function `spawn_return()`, which finishes the job in the
child's own context:

1. **The attributes** (`handle_posix_spawn_attrs()`): the process group
   (`POSIX_SPAWN_SETPGROUP`) or a new session (`POSIX_SPAWN_SETSID`),
   the scheduling policy and priority (`POSIX_SPAWN_SETSCHEDULER`,
   `POSIX_SPAWN_SETSCHEDPARAM`: the child sets its own scheduling
   parameters), the real IDs as effective IDs
   (`POSIX_SPAWN_RESETIDS`), the signal mask
   (`POSIX_SPAWN_SETSIGMASK`) and the signals reset to their default
   action (`POSIX_SPAWN_SETSIGDEF`).
2. **The file actions** set with `posix_spawn_file_actions_*`: opens,
   closes, `dup2`s and directory changes.
3. **The parent goes on.**  The calling thread has been waiting in
   `do_posix_spawn()` since it started the child, and now returns.
   If the child cannot start its exec at once, the parent waits until
   it has; the attributes hold on return either way.
4. **The exec** of the new image, the slow part, in parallel with the
   parent, and the return to user space at the program's entry point.

This is what makes the attributes dependable: when
`posix_spawn` returns, every one of them already holds.  A job-control
shell can at once hand the terminal to the new process group with
`tcsetpgrp` or signal it with `killpg`, because the group exists; a
signal sent right after the call takes the default action that
`POSIX_SPAWN_SETSIGDEF` asked for, instead of being discarded under an
inherited `SIG_IGN`; and `sched_getparam` on the new pid shows the
requested values.  Keeping the parent waiting through steps 1 and 2
costs little, since they are small; the exec, which reads the program
and maps it, runs while the parent goes on.

**Errors.**  POSIX allows two ways to report a failure in the child,
and both are provided:

- By default, a failing attribute, file action or exec makes the child
  exit with status 127, and `posix_spawn` returns 0 with the child's
  pid, so the caller can reap it and see the status.
- With `POSIX_SPAWN_RETURNERROR` (a NetBSD flag), the parent waits for
  the whole exec, and `posix_spawn` returns the error itself.

Tests: `tests/lib/libc/gen/posix_spawn/t_spawnattr.c`, among them
`t_spawn_pgroup` (the new group exists when the call returns),
`t_spawn_sigdef` (a signal sent at once takes the default action) and
`t_spawn_schedparam` (the new process has the requested
parameters).

### User threads: stack size and the last thread

A POSIX thread is an LWP made by libpthread (`pthread_create`, and C11's
`thrd_create` on top of it), on a stack libpthread allocates or the
caller supplies.  Two process-wide rules live in libpthread, not in the
kernel:

- **The minimum stack.**  `PTHREAD_STACK_MIN` (`<limits.h>`) is 16384
  bytes, and `sysconf(_SC_THREAD_STACK_MIN)` answers the larger of that
  and the page size; `pthread_attr_setstacksize` and
  `pthread_attr_setstack` refuse anything smaller with `EINVAL`.  The
  minimum is what a thread needs to call into libc at all: its first
  `malloc` sets up the allocator's per-thread state, and a signal
  delivered on its stack needs `MINSIGSTKSZ` (8192 bytes) for the
  signal frame alone.  A one-page minimum let a program create a thread
  that faulted on its first call.  libc's own functions are kept small
  in stack for the same reason: `sysconf` keeps its large-framed helper
  out of line (`__noinline`), so that querying limits works on a
  minimum-size thread.  `tests/lib/libc/gen/t_sysconf.c` (`small_stack`)
  queries every name on such a thread; `tests/lib/libpthread/t_stack.c`
  (`stack_min`) checks both attribute functions at the boundary.
  [todo: per-architecture signal-frame minimums (`AT_MINSIGSTKSZ`,
  `_SC_MINSIGSTKSZ`) before large vector state (AMX, long SVE vectors)
  is enabled; the thread stack minimum follows them.]
- **The last thread.**  POSIX and C11 say that when the last thread
  terminates, the process exits as if `exit(0)` were called.
  libpthread counts the threads that have not begun to exit, the
  initial thread included (`pthread__active`, as FreeBSD's libthr
  does); the thread that takes the count to zero in `pthread_exit`
  (also reached through `thrd_exit` and cancellation) calls `exit(0)`
  after its cleanup handlers and thread-specific data destructors, so
  `atexit` handlers run and stdio buffers are flushed.  Ending the last
  LWP in the kernel instead would skip both.  The count covers threads
  libpthread made; an LWP made directly with `_lwp_create` is not
  counted.  A forked child starts again at one.  `tests/lib/libpthread/t_exit.sh`
  covers the main thread exiting first and a forked child's only thread.

### Parking and waking: whoever shares the memory

User-space locks (libpthread's mutexes and condition variables, the
dynamic linker's lock) keep their state in memory and enter the kernel
only to wait.  For process-private objects a waiter parks with
`_lwp_park(2)`, and whoever releases
the lock wakes it by its LWP id with `_lwp_unpark(2)` (`lwp_unpark()`,
`sys/kern/sys_lwp.c`).  LWP ids come from the same table as process
ids, so an id names one LWP in the whole system, and
`proc_find_lwp_unlocked()` (`sys/kern/kern_proc.c`) finds it there.
Objects shared between processes (`PTHREAD_PROCESS_SHARED`, robust
mutexes) wait on the word itself instead, with `__futex`
([Futexes](Futexes)).

Which LWPs may be woken follows from where the lock lives: in memory.
Two LWPs that share an address space share every lock in it, whether
or not they belong to the same process.  The case where they do not is
`vfork(2)`: the child runs in its parent's address space until it calls
`execve(2)` or exits, while the parent's other threads go on running.
The child thus meets locks that those threads hold, and they meet the
child's.  A child that calls a function for the first time binds it
lazily and takes the dynamic linker's lock for that
([The dynamic linker](The-dynamic-linker#threads-and-the-loaders-lock));
if a thread of the parent holds it, the child parks, and the thread's
unpark must reach the child.  So the rule is:

- an unpark finds the target if it is in the caller's process or in a
  process with the same address space (`p_vmspace`); any other LWP is
  `ESRCH`, as an unknown id is;
- the comparison is made without the processes' locks; if the other
  process is just changing its address space (an `execve` in the
  child), either answer is correct, because a wakeup that arrives
  early is no more than a spurious one, which every parker allows for.

`tests/lib/libc/sys/t_lwp_park.c` parks a vfork child and wakes it from
a thread of the parent, wakes a parent's thread from the child, and
checks that a forked child, with memory of its own, cannot wake its
parent's threads.

### How a process exits

`exit1()` does things in an order that matters to drivers:

1. marks the process exiting (`PS_WEXIT`) and stops its other threads;
2. closes its files (`fd_free()`) — this is when drivers' `close`
   routines run for a process that was killed;
3. records the exit status and signal (`p_xexit`, `p_xsig`);
4. runs the specificdata destructors of the last LWP and the process.

So a driver closing a file at exit can see that the process is exiting,
but not yet why.

**Core dumps.**  A process killed by a signal whose default action
dumps core writes its core file first (`coredump()`,
`sys/kern/kern_core.c`), its other LWPs stopped.  The file's header
lists the segments of the process's memory and the body holds their
contents, so both must come from **one walk** of the address space:
`uvm_coredump_getsegs()` (`sys/uvm/uvm_coredump.c`) records every
segment once, and the ELF writer (`core_elf32.c`, also built for 64
bits) and the old NetBSD format (`core_netbsd.c`) write header and
contents from that record.  Walking twice is not safe even with the
process stopped: another process reading its memory (`uvm_io()`, as
`ps(1)` does for a process's arguments) clips map entries at the pages
it reads, so a second walk can find more segments than the first
counted.  `tests/kernel/t_coredump.c` dumps core while another process
reads the dumping one's arguments in a loop.

The parent collects the status with the `wait` family.  `waitid` and
`wait6` select the children by an `idtype` and an id; the implemented
idtypes are `P_ALL`, `P_PID`, `P_PGID`, `P_SID`, `P_UID` and `P_GID`.
Any other (`P_LWPID`, `P_CPUID` and the like) fails with `EINVAL`, as
POSIX has it for "an invalid set of processes", rather than matching
no child (`do_sys_waitid()` in `sys/kern/kern_exit.c`, shared by the
native and netbsd32 calls).  An id of 0 has no special meaning for
`waitid`: no process has ID 0 and no group is group 0.  "Pid 0 means
the caller's process group" belongs to `wait`, `waitpid`, `wait3` and
`wait4` only, and `do_sys_wait()` maps it there.  The Linux emulation's
`waitid` keeps Linux's rules ([Linux binary emulation](Linux-binary-emulation)).

**Which child is reported first.**  A process's children are on one
list (`p_children`, a tail queue in `struct proc`): the dead ones at
its head, **in the order in which they died**, then the others.
`p_lastdead` points at the last dead child, so a child that dies is
put after it and one that is collected is taken from the front, in
constant time however many children there are (`proc_addchild()`,
`proc_remchild()`, `sys/kern/kern_exit.c`).  A child that a tracer or
an exiting parent hands back counts as dying when it arrives.  So
`wait` returns the oldest death first: a parent that starts a new child
for every one it collects cannot leave an early one uncollected while
later ones keep exiting.

**When the scan may stop early.**  `p_nstopchild` counts the children
that `wait` has something to report about: those that are dead
(`SZOMB`, `SDEAD`) and those that are stopped and not yet reported
(`SSTOP` with `p_waited` clear).  The rule is stated at its declaration
in `sys/sys/proc.h`: the count changes with a child's `p_stat`,
`p_waited` and `p_pptr`, under `proc_lock`, and whoever raises it wakes
the parent's `p_waitcv`.  `wait` without `WCONTINUED` stops scanning
when the count is zero.  Continued children (`PS_CONTINUED`) are not
counted, so `WCONTINUED` always looks at every child.  Some fine
points follow from the rule:

- a child that starts stopped counts for its tracer, not for the
  process that forked it;
- a stopped child that `ptrace(2)` makes reportable again is counted
  again;
- the stop that `posix_spawn` uses internally is never reported.

**When the parent is woken.**  A parent sleeping in `wait` is woken
for every change that gives it something to report, not only for a
child's exit: a dead child coming back from a tracer that exits
without collecting it (which also sends the parent its `SIGCHLD`, as a
collecting tracer would), a child that is continued while `SIGCHLD` is
ignored or has its default action, and a child stopping at fork, exec
or exit or stopped again by `ptrace` while another thread of the parent
is the one in `wait`.

`tests/models/kern/ChildList.run.c` runs every sequence of fork, exit,
wait, stop, continue and the `ptrace` calls over three processes, and
checks the list's links and order, `p_lastdead` and the count after
each call; `tests/lib/libc/sys/t_wait.c` has the cases for order and
wakeups.

### Process groups, sessions and signal permission

A process belongs to a **process group**, and a group to a **session**;
job control and `kill` with a negative pid address a whole group.  The
terminal side, the controlling terminal and its foreground group, is in
[Terminals and pseudo-terminals](Terminals-and-pseudo-terminals#sessions-and-the-controlling-terminal).
`setpgid(pid, pgrp)` (`sys/kern/kern_proc.c`) moves the caller or one
of its children, and nothing else:

- a `pid` that is neither the caller nor a child of the caller gives
  `ESRCH`; a grandchild or other descendant does not count, and the
  child test uses the real parent, also while the child is traced;
- a session leader gives `EPERM`, even when its group would not
  change.  A session leader already leads a group of its own, so a
  program that only wants its own group, such as `timeout(1)`, can go
  on without the call.

Whether one process may signal another is the `KAUTH_PROCESS_SIGNAL`
decision of `signal_listener_cb()` (`sys/kern/kern_sig.c`; see
[Security, kauth and secmodel](Security-kauth-and-secmodel)).  It
compares the pairs POSIX names: the sender's real or effective user ID
must match the receiver's real or saved set-user-ID.  The receiver's
effective ID does not count, so a process that has switched its
effective ID to a user for a while does not become signallable by that
user.  `SIGCONT` within the same session is always allowed, and the
super-user is allowed by the secmodel.

`kill` of a group, or `kill(-1, ...)`, fails with `ESRCH` only when no
process matches, and with `EPERM` when processes match but the caller
may signal none of them; `killpg1()` counts the matched and the
signalled processes apart.  The `si_uid` that the receiver sees in its
`siginfo` is the sender's **real** user ID, for `kill`, `sigqueue`,
`_lwp_kill`, signals from `ptrace`, `SIGCHLD` and the `waitid`
`siginfo` alike.

## Linux: tasks

Linux has one structure, `struct task_struct`, for each thread.  What
NetBSD calls a process is, in Linux, a **thread group**: the tasks
sharing an address space and files, led by its first task, the
**group leader** (`task->group_leader`).  Kernel threads are tasks
with no user address space (`PF_KTHREAD` in `task->flags`).

- `current` is the running task.  Linux code reads its fields
  directly: `current->comm` (name), `current->pid` (thread id),
  `current->tgid` (the group's id, what user space calls the pid),
  `current->flags` (`PF_EXITING` while exiting), `current->exit_code`.
- **pids are objects.**  `struct pid` is a reference-counted identity
  for a task or thread group that outlives it: `get_pid(task_tgid(
  current))` keeps one; `pid_task(pid, PIDTYPE_TGID)` gives the task
  back, or NULL once it has exited.  DRM keeps the pid of each open
  file's process this way.
- **Kernel threads**: `kthread_run(fn, data, "name")` creates and
  starts one and returns its task; the thread loops until
  `kthread_should_stop()`, and `kthread_stop(task)` asks it to and
  waits.  `kthread_park()`/`kthread_unpark()` pause one.
- **Sleeping** is done through task state: a thread sets
  `set_current_state(TASK_INTERRUPTIBLE)`, checks its condition, and
  calls `schedule()`; another wakes it with `wake_up_process(task)`.
  Wait queues (`wait_event()`) wrap this pattern.

## aiBSD: tasks on LWPs

`current` cannot be `curproc`: Linux code needs a per-thread object
with Linux's field names, and a pid object that outlives the process.
So, as in FreeBSD's LinuxKPI:

- **One task per LWP**, made the first time that LWP evaluates
  `current`, kept as LWP specificdata, freed when the LWP exits.  Each
  evaluation of `current` refreshes the fields Linux reads (`comm` from
  `l_name` for kernel threads or `p_comm` otherwise, `PF_KTHREAD` from
  `LW_SYSTEM`, `PF_EXITING` and `exit_code` from the process).
- **One extra task per process**, its `group_leader`, kept as proc
  specificdata.  It owns the process's `struct pid`.  When the process
  goes, the pid stops naming it (`pid_task()` answers NULL) but lives
  on while referenced.
- **References and RCU.**  Tasks are reference counted
  (`get_task_struct`/`put_task_struct`); tasks and pids are freed after
  an RCU grace period, because Linux code looks them up under
  `rcu_read_lock()`.
- **Kernel threads** made with `kthread_run` keep their stop/park state
  in a structure hung off the thread's task, which holds a reference to
  the task so `kthread_stop(task)` works even after the thread has
  exited.

The disguise has visible seams:

- A task can only be made where sleeping is allowed.  The first
  `current` of an LWP in atomic context (interrupt, spin lock held,
  preemption disabled) gets a shared placeholder task named `?`.
- Because of NetBSD's exit order (above), close-at-exit code sees
  `PF_EXITING` but not `exit_code == SIGKILL`.
- **Sleeping Linux's way** works: each task has its state
  (`__state`), a spin lock at `IPL_SCHED` (wakeups come from fence
  callbacks in interrupt context) and a condvar.  `schedule_timeout()`
  does not sleep if a wakeup came between `set_current_state()` and the
  call — that is what makes the pattern free of lost wakeups — and
  returns 0 when it timed out.  Anyone waking a task from outside must
  hold a reference to it (`get_task_struct`), as in Linux.
- `kthread_run` still takes NetBSD-specific extra arguments.

## Try it

- `tests/dev/drm/t_linux_task`: `task_pid` creates a process in a rump
  kernel, takes a pid reference, lets the process exit and checks that
  the pid survives but no longer names it.
- In `linux_sched.c`, find where a task is created and list every way
  `current` can avoid creating one.

## Further reading

How LWPs are scheduled, sleep with timeouts and are woken:
[Time, timers and scheduling](Time-timers-and-scheduling); their
states, locks and sleep queues in depth:
[LWPs, their locks and sleep queues](LWPs-their-locks-and-sleep-queues).
kthread(9), specificdata(9), workqueue(9), softint(9), callout(9);
`sys/kern/kern_exit.c` (`exit1`); FreeBSD's
`sys/compat/linuxkpi/common/src/linux_current.c`.

## Planned changes

- [Plan Futex foundation](Plan-Futex-foundation) — C1: process-shared and robust synchronization objects, clock-selectable waits.
