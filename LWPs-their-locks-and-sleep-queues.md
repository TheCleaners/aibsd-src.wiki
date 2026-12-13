*Part B2, chapter 5 (The kernel: execution) · previous: [Time, timers and scheduling](Time-timers-and-scheduling) · [contents](Home) · next: [Atomics and memory ordering](Atomics-and-memory-ordering)*

# LWPs, their locks and sleep queues

This chapter covers the machinery under every wait in the kernel:
the thread structure, the states a thread passes through, the spin
locks that guard those states, and the queues on which threads sleep
and from which they are woken.  It goes deeper than
[Threads, processes and tasks](Threads-processes-and-tasks) and
[Time, timers and scheduling](Time-timers-and-scheduling), which use
these mechanisms without opening them, and below the interfaces of
[Locks and synchronization](Locks-and-synchronization).  After it,
five files should read on their own:

| File | What it holds |
|---|---|
| `sys/kern/kern_lwp.c` | LWP creation, exit, suspension, and the LWP lock |
| `sys/kern/kern_synch.c` | `mi_switch()`, `setrunnable()`, `tsleep`/`wakeup`, `kpause` |
| `sys/kern/kern_sleepq.c` | sleep queues: entering, blocking, waking, timeouts |
| `sys/kern/kern_condvar.c` | condition variables, built on sleep queues |
| `sys/kern/kern_turnstile.c` | turnstiles: the sleep queues of adaptive mutexes and rwlocks |

The headers that go with them are `sys/sys/lwp.h`, `sys/sys/proc.h`,
`sys/sys/sleepq.h`, `sys/sys/sleeptab.h` and `sys/sys/syncobj.h`.
Code excerpts below are from the tree; functions are cited as
`file:function`.

## The picture

```
  struct proc  ----------------------------------------------+
  | p_lock (adaptive)   p_lwpcv   p_nlwps  p_nrlwps           |
  | p_lwps: LWP list                                          |
  +-----|--------------------|--------------------------------+
        v                    v
   struct lwp            struct lwp            ...
   | l_stat              | l_stat
   | l_mutex ---+        | l_mutex ---+
   | l_wchan    |        | l_wchan    |
   | l_syncobj  |        | l_syncobj  |
                |                     |
                v                     v
   one of:  spc_lwplock (per CPU)        the LWP runs, or is idle/zombie
            spc_mutex   (per CPU)        it is on that CPU's run queue
            a sleep-queue hash lock      it sleeps on a wait channel
            a turnstile chain lock       it waits for an adaptive mutex/rwlock
```

A process owns its threads (LWPs).  Each LWP has a *state*
(`l_stat`) and a pointer to the spin mutex that currently guards that
state (`l_mutex`).  Which mutex it points to depends on where the LWP
is: on a CPU, on a run queue, or asleep.  Sleeping LWPs sit on sleep
queues, found by hashing the address they wait on.  Waking one moves
it from a sleep queue to a run queue, and its lock pointer moves with
it.

## 1. Processes and LWPs

### What lives where

`struct proc` (`sys/sys/proc.h`) holds what the threads of a program
share: the address space (`p_vmspace`), the descriptor table
(`p_fd`), credentials (`p_cred`), signal actions (`p_sigacts`), the
process state (`p_stat`: `SIDL`, `SACTIVE`, `SSTOP`, `SZOMB`, ...),
the process-tree links, and the list of its LWPs (`p_lwps`).

`struct lwp` (`sys/sys/lwp.h`) holds what one thread owns: its
scheduling state (`l_stat`, `l_priority`, `l_cpu`), its kernel stack
and saved registers (`l_addr`, the PCB, and `l_md`), its place on a
run queue (`l_runq`) or sleep queue (`l_sleepchain`, `l_wchan`,
`l_sleepq`, `l_syncobj`), its signal mask and pending signals
(`l_sigmask`, `l_sigpend`), its timeout callout (`l_timeout_ch`), and
its turnstile (`l_ts`).

The split follows a rule: anything that can differ between two
threads of one program is in `struct lwp`; anything all threads must
see the same is in `struct proc`.  The signal mask is per thread
(POSIX `pthread_sigmask`), so it is in the LWP; the signal *actions*
are per process, so they are in the process.

### Counting LWPs: `p_nlwps` and `p_nrlwps`

A process keeps several counters about its LWPs, all under `p_lock`:

| Counter | Counts |
|---|---|
| `p_nlwps` | all LWPs of the process, including zombies |
| `p_nzlwps` | zombie LWPs not yet collected |
| `p_nrlwps` | LWPs that are running or will run soon: those in `LSRUN`, `LSONPROC` or `LSSLEEP` |
| `p_nlwpwait` | LWPs waiting in `lwp_wait()` for another LWP to exit |
| `p_ndlwps` | detached LWPs, which nobody will wait for |

`p_nrlwps` is the one that the rest of this chapter leans on.  A
sleeping LWP counts as "running" because it is still inside the
kernel doing work for the process and will continue on its own; a
stopped, suspended, idle or dead LWP does not count, because it will
not move until someone else acts.  The comment at the top of
`kern_lwp.c` states the rule: entering or leaving `LSIDL`, `LSZOMB`,
`LSSTOP` or `LSSUSPENDED` needs `p_lock` and adjusts the counters;
moving among `LSRUN`, `LSONPROC` and `LSSLEEP` does not, so `p_lock`
is rarely taken for scheduling.

Who changes it:

- **up** when an LWP is created (`kern_lwp.c:lwp_create`, which counts
  the new LWP before it first runs); when a stopped or suspended LWP
  is set running again (`kern_synch.c:setrunnable`, from `LSSTOP` or
  `LSSUSPENDED`); when a stopped sleeper goes back to its sleep
  (`kern_lwp.c:lwp_unstop`, `kern_sig.c:proc_unstop`, and
  `kern_sig.c:sigpost` for a continue signal);
- **down** when an LWP stops itself (`kern_sig.c:sigswitch_unlock_and_switch_away`),
  when a stop takes interruptible sleepers along
  (`kern_sig.c:proc_stop_lwps`), when an LWP suspends itself
  (`kern_lwp.c:lwp_userret`), when it exits (`kern_lwp.c:lwp_exit`),
  and when a new LWP is born into a stopping process
  (`kern_lwp.c:lwp_start` makes it `LSSTOP` at once).

Why stop and suspend need it: a process is *stopped* only once none
of its LWPs is left running.  `kern_sig.c:proc_stop` sets
`PS_STOPPING`, stops the interruptible sleepers, and if `p_nrlwps` is
then 0 the stop is complete at once (`proc_stop_done()`: `p_stat =
SSTOP`, the parent is told).  Otherwise each running LWP stops itself
on its way out of the kernel, and the one that finds `p_nrlwps == 1`,
itself, completes the stop.  A core dump waits the same way until it
is the last LWP running (`kern_sig.c:sigexit`), and
`sys_lwp.c:sys__lwp_suspend` refuses with `EDEADLK` to suspend the
caller when it is the only LWP running, since nothing would be left to
resume it.

### `proc_lock`, `p_lock` and `p_lwpcv`

Two adaptive mutexes cover processes:

- **`proc_lock`** (`kern_proc.c`, one for the system) guards the
  process tree and the global lists: parent and child links
  (`p_pptr`, `p_children`), process groups, `p_stat`, and the list of
  all LWPs (`alllwp`).
- **`p_lock`** guards one process's scheduling state: its LWP list
  and counters, its flags (`p_sflag`, `p_flag`), signals, and the
  process-level fields of its LWPs.  It is a pointer, not an embedded
  mutex: processes that share signal state share it
  (`kern_fork.c:fork1` with `FORK_SHARESIGS` gives the child the
  parent's lock and takes a reference with `mutex_obj_hold()`).

`proc_lock` comes before `p_lock`.  Code that holds `p_lock` and finds
it needs `proc_lock` tries for it and, failing that, drops `p_lock`
and takes both in order (`kern_sig.c:sigswitch`):

```c
if (!proc_lock_held && !mutex_tryenter(&proc_lock)) {
	mutex_exit(p->p_lock);
	mutex_enter(&proc_lock);
	mutex_enter(p->p_lock);
}
```

and then tests again what it decided under the dropped lock, since
the world may have moved meanwhile (`if (p->p_nrlwps == 1 &&
(p->p_sflag & PS_STOPPING) != 0)`).

**`p_lwpcv`** is a condition variable, interlocked by `p_lock`, whose
meaning is "something changed among this process's LWPs"; its wait
message is `lwpwait`.  Several waiters share it, each testing its own
condition in a loop:

- `kern_lwp.c:lwp_wait` (`_lwp_wait(2)`, and exit collecting its
  LWPs) waits for an LWP to become a zombie it may collect;
- `sys_lwp.c:sys__lwp_suspend` waits until the target LWP has
  suspended itself, exited, or no longer has a suspension pending;
- `kern_sig.c:sigexit` waits until the other LWPs have stopped before
  a core dump;
- `kern_lwp.c:lwp_drainrefs` waits until nobody holds a reference to
  an exiting LWP.

The places that change one of those conditions broadcast on it:
`lwp_exit()` as the LWP becomes a zombie, `lwp_delref()` when the
last reference goes, `lwp_userret()` when an LWP suspends itself, and
`lwp_wait()` when it gives up.  A broadcast condition variable shared
by several conditions costs some spurious wakeups and needs no
bookkeeping of who waits for what.

## 2. LWP state

### `l_stat`

| State | Value | Meaning |
|---|---|---|
| `LSIDL` | 1 | being created, not yet visible to lookups; also soft-interrupt and idle LWPs while they have nothing to do |
| `LSRUN` | 2 | runnable, on a run queue, **not** on a CPU |
| `LSSLEEP` | 3 | on a sleep queue, waiting on a wait channel |
| `LSSTOP` | 4 | stopped by a job-control signal or a debugger |
| `LSZOMB` | 5 | dead, resources mostly released, waiting to be collected |
| `LSONPROC` | 7 | executing on a CPU, in the kernel or in user space |
| `LSSUSPENDED` | 8 | suspended by `_lwp_suspend(2)` (or at shutdown); not signalable |

The numbers are an ABI: `ps` and `crash` read them, and value 6
(`LSDEAD`) is retired, not reused.  The comment in `kern_lwp.c` splits
the states in two sets.  `LSONPROC`, `LSRUN`, `LSIDL` and
`LSSUSPENDED` are facts.  `LSZOMB`, `LSSLEEP` and `LSSTOP` are
*statements of intent*: an LWP marked `LSSLEEP` may still be on its
CPU, finishing the switch away.  The fact of being on a CPU is the
flag `LP_RUNNING` in `l_pflag`, set while the LWP's registers are
live on a CPU.

### Transitions

```
                         lwp_create()
                              |
                              v
                           LSIDL --------------------------+ lwp_start(),
                              | lwp_start()                | process stopping
                              | -> setrunnable()           v
                              v                          LSSTOP
       +-----------------> LSRUN <-------------------+
       |                      |                      |
       | mi_switch():         | mi_switch():         | sleepq_remove()
       | preempt(), yield()   | nextlwp()            | (woken, off its CPU)
       |                      v                      |
       +------------------ LSONPROC --sleepq_enqueue()--> LSSLEEP
                              |   ^                  |
                              |   +------------------+ sleepq_remove()
                              |                        (woken while still on its CPU)
        +---------------------+------------------+
        | lwp_exit()          | lwp_userret()    | sigswitch_unlock_and_switch_away()
        v                     v                  v
      LSZOMB             LSSUSPENDED           LSSTOP
```

| From → to | Function | Locks held; counter |
|---|---|---|
| new → `LSIDL` | `kern_lwp.c:lwp_ctor` (pool constructor), kept by `lwp_create` | none needed: the LWP is invisible |
| `LSIDL` → `LSRUN` | `kern_lwp.c:lwp_start` → `setrunnable` | `p_lock`, LWP lock |
| `LSIDL` → `LSSTOP` | `kern_lwp.c:lwp_start`, when the process is stopping | `p_lock`, LWP lock; `p_nrlwps--` |
| `LSRUN` → `LSONPROC` | `kern_synch.c:nextlwp`, inside `mi_switch` | `spc_mutex` |
| `LSONPROC` → `LSRUN` | `kern_synch.c:mi_switch`, when the LWP is still `LSONPROC` (`preempt()`, `yield()`, `kpreempt()`) | `spc_lwplock`, `spc_mutex` |
| `LSONPROC` → `LSSLEEP` | `kern_sleepq.c:sleepq_enqueue` | the sleep-queue lock |
| `LSSLEEP` → `LSRUN` or `LSONPROC` | `kern_sleepq.c:sleepq_remove` | the sleep-queue lock, then `spc_mutex` |
| `LSSLEEP` → `LSSTOP` | `kern_sig.c:proc_stop_lwps`, interruptible sleepers only | `p_lock`, LWP lock; `p_nrlwps--` |
| `LSONPROC` → `LSSTOP` | `kern_sig.c:sigswitch_unlock_and_switch_away` | `p_lock`, LWP lock; `p_nrlwps--` |
| `LSSTOP` → `LSSLEEP` | `kern_lwp.c:lwp_unstop`, `kern_sig.c:proc_unstop`, `kern_sig.c:sigpost` | `p_lock`, LWP lock; `p_nrlwps++` |
| `LSSTOP` → `LSRUN` | `kern_synch.c:setrunnable` | `p_lock`, LWP lock; `p_nrlwps++` |
| `LSONPROC` → `LSSUSPENDED` | `kern_lwp.c:lwp_userret`, on `LW_WSUSPEND` | `p_lock`, LWP lock; `p_nrlwps--` |
| `LSSUSPENDED` → `LSRUN` | `kern_lwp.c:lwp_continue` → `setrunnable` | `p_lock`, LWP lock; `p_nrlwps++` |
| `LSONPROC` → `LSZOMB` | `kern_lwp.c:lwp_exit` | `p_lock`, LWP lock; `p_nrlwps--` |

Two transitions are made only by the LWP itself, on its way back to
user space: suspending and (for a running LWP) stopping.  Another
thread cannot stop a running LWP from outside; it sets a flag and
makes the LWP pass through `lwp_userret()` (next section), where the
LWP holds no locks and nothing in the kernel is half done.  A
sleeping LWP is stopped from outside only if its sleep is
interruptible (`LW_SINTR`); an uninterruptible sleeper stays
`LSSLEEP` and stops when it reaches the boundary.

A stopped sleeper keeps its wait channel and stays on its sleep
queue: `LSSTOP` with `l_wchan != NULL`.  Continuing it puts it back to
`LSSLEEP` if its sleep should go on, or wakes it if a signal is
waiting for it.

Kernel threads add special cases the table leaves out: soft-interrupt
LWPs go between `LSIDL` and `LSONPROC` directly (`kern_softint.c`),
and each CPU's idle LWP stays `LSIDL` even while it runs
(`kern_idle.c`, `kern_synch.c:nextlwp`), so that `top(1)` does not
show it as running.

### Flags

Three flag words, each with its own rule:

**`l_flag`** (`LW_*`), changed only with the LWP locked.  It holds
facts about the sleep (`LW_SINTR`: the sleep is interruptible;
`LW_STIMO`: the sleep timed out; `LW_CATCHINTR`: the sleeper intends
to catch signals) and requests that take effect on the way back to
user space:

| Flag | Request |
|---|---|
| `LW_PENDSIG` | a signal is pending for this LWP |
| `LW_WSUSPEND` | suspend before returning to user space |
| `LW_WEXIT` | exit before returning |
| `LW_WCORE` | stop for a core dump |
| `LW_WREBOOT` | the system is going down: suspend |
| `LW_CACHECRED` | refresh the cached credentials |
| `LW_LWPCTL` | update the user-visible `lwpctl` block |

`LW_USERRET` is the mask of these; `kern_lwp.c:lwp_userret` loops
until none is set.  A flag set on another LWP is followed by
`lwp_need_userret(l)`, which, if that LWP is running on another CPU,
sends it an AST (`cpu_signotify()`) so it enters the kernel and passes
through `lwp_userret()`.  `LW_SYSTEM` marks kernel threads and
`LW_IDLE` the idle LWPs.

**`l_pflag`** (`LP_*`), changed only by the LWP itself, or by others
when the LWP is known not to be running, so it needs no lock:
`LP_RUNNING` (on a CPU), `LP_BOUND` (may not migrate; `curlwp_bind()`),
`LP_INTR` (a soft-interrupt LWP), `LP_MPSAFE`, `LP_PREEMPTING` (the
switch is involuntary), and others.

**`l_prflag`** (`LPR_*`), changed with `p_lock` held: `LPR_DETACHED`,
`LPR_DRAINING`.

So `l_stat` says where the LWP is now, and `l_flag` says what it has
been asked to do next.  `_lwp_suspend(2)` on a running LWP changes
only the flags (`LW_WSUSPEND`); the state becomes `LSSUSPENDED` later,
when the LWP itself acts on the flag.

### Which lock guards which field

The comment above `struct lwp` gives every field a letter:

| Letter | Lock |
|---|---|
| `a` | `proc_lock` |
| `c` | the interlock passed to `cv_wait()` |
| `l` | `*l_mutex`, the LWP's current lock (section 4) |
| `p` | `l_proc->p_lock` |
| `s` | the CPU's `spc_mutex`, which `l_mutex` may or may not point to |
| `S` | `l_selcluster->sc_lock` (select and poll) |
| `(` | unlocked and stable: set once, never changed |
| `!` | unlocked; only the LWP itself may read it reliably |

So `l_stat` (`l:`) is read or written with `lwp_lock(l)` held,
`l_sigmask` (`p:`) with `p_lock`, and `l_cred` (`!:`) only by the LWP
itself.  The letters are per header: in `sys/sys/proc.h`, `l` means
`proc_lock`, `p` means `p_lock`, `t` means `p_stmutex` and `(` means
"updated atomically"; in `sys/sys/sched.h`, `s` means "at
`splsched`, only the CPU itself" and `m` means `spc_mutex`.  Read each
header's legend before its fields.

## 3. Spin mutexes, adaptive mutexes and the IPL

### Two kinds, chosen at `mutex_init`

```c
mutex_init(&m, MUTEX_DEFAULT, IPL_NONE);	/* adaptive */
mutex_init(&m, MUTEX_DEFAULT, IPL_SCHED);	/* spin */
```

`kern_mutex.c:_mutex_init` makes an **adaptive** mutex for `IPL_NONE`
and the soft levels (`IPL_SOFTCLOCK` to `IPL_SOFTSERIAL`), and a
**spin** mutex for any hardware level.  The two differ in what a
waiter does and in who owns them:

| | Adaptive | Spin |
|---|---|---|
| Taken with | `mutex_enter()` | `mutex_spin_enter()` (or `mutex_enter()`) |
| A waiter | spins while the owner runs on a CPU, else sleeps on a turnstile | spins, always |
| Owned by | an LWP (`mtx_owner` holds `curlwp`) | a CPU |
| Holder may block | on another adaptive lock, briefly; never for a long wait | never |
| Raises the IPL | no | yes, to the mutex's IPL |

The locks of this chapter are spin mutexes at `IPL_SCHED`:
`spc_mutex`, `spc_lwplock`, the sleep-queue hash locks
(`kern_sleepq.c:sleeptab_init`) and the turnstile chain locks
(`kern_turnstile.c:turnstile_init`).  `proc_lock` and `p_lock` are
adaptive.

### What raising the IPL means

Each CPU has a current interrupt priority level.  Interrupts at or
below it are held off until it drops.  On amd64 the level is a byte
in the CPU's `cpu_info`, `ci_ilevel`, and raising it is one store
(`spl.S:splraise`).  An interrupt that arrives at a level not above
`ci_ilevel` is not run: its entry stub records it as pending
(`ci_ipending`) and returns, and `spllower()` runs the pending ones
when the level drops (`vector.S`, `spl.S`).

A spin mutex raises the level before it spins, so that an interrupt
handler on the same CPU that wants the same lock cannot interrupt the
holder and spin forever.  Nested spin mutexes keep one count per CPU
(`kern_mutex.c`, `MUTEX_SPIN_SPLRAISE`):

```c
#define	MUTEX_SPIN_SPLRAISE(mtx)					\
do {									\
	const int s = splraiseipl(MUTEX_SPIN_IPL(mtx));			\
	struct cpu_info * const x__ci = curcpu();			\
	const int x__cnt = x__ci->ci_mtx_count--;			\
	__insn_barrier();						\
	if (x__cnt == 0)						\
		x__ci->ci_mtx_oldspl = s;				\
} while (/* CONSTCOND */ 0)
```

`ci_mtx_count` goes negative by one for each spin mutex held.  The
first one saves the level from before (`ci_mtx_oldspl`); the last
release (`MUTEX_SPIN_SPLRESTORE`) restores it.  Releasing an inner
spin mutex does not lower the level, even if that mutex's IPL was the
higher one: the level drops only when the CPU holds no spin mutex.

### Why a spin-mutex holder must not sleep

- Sleeping switches the CPU to another thread.  The level stays
  raised, the count says a spin mutex is held, and other CPUs that
  want the mutex spin for as long as the holder sleeps, with their own
  interrupts at that level held off.  `mi_switch()` checks: it insists
  that exactly one spin mutex, the LWP's own lock, is held at the
  switch (`KASSERTMSG(ci->ci_mtx_count == -1, ... "block with
  spin-mutex held")`), and `LOCKDEBUG_BARRIER()` reports any other.
- Taking an adaptive mutex may sleep (on its turnstile), so it is
  forbidden under a spin mutex for the same reason.
- A hard interrupt handler runs on whatever thread it interrupted
  and cannot sleep at all, so it may take only spin mutexes, at or
  above its IPL.

Releasing an adaptive mutex while holding a spin mutex is allowed:
releasing never sleeps.  `kern_condvar.c:cv_enter` does exactly that:
it releases the caller's mutex while holding the sleep-queue lock.

### Owned by a CPU, released by another thread

Since a spin mutex belongs to a CPU, not to an LWP, it may be taken by
one LWP and released by the next one to run on that CPU.
`mi_switch()` relies on this: the outgoing LWP's lock is still held
when `cpu_switchto()` changes threads, and the incoming LWP releases
it (section 6).  An adaptive mutex cannot be handed over that way:
with `DIAGNOSTIC`, `mutex_vector_exit()` asserts that the releasing
thread is the owner.

### Reading calling conventions

Many functions here take a lock their caller acquired and release it
before returning, or the other way round.  The source states each
convention in three places:

1. **The header comment.**  `kern_synch.c:setrunnable`: "Call with the
   process and LWP locked.  Will return with the LWP unlocked."
   `kern_lwp.c:lwp_suspend`: "Must be called with p_lock held, and the
   LWP locked.  Will unlock the LWP before return."
   `kern_sleepq.c:sleepq_unsleep`: "is called with the LWP's mutex
   held, and will release it if "unlock" is true."
   `sleeptab.h:sleeptab_lookup`: "This acquires and holds the
   per-queue interlock."
2. **The assertions at the top.**  `KASSERT(mutex_owned(p->p_lock))`
   and `KASSERT(lwp_locked(l, NULL))` state what must be held on entry;
   `KASSERT(lwp_locked(l, spc->spc_mutex))` states which lock in
   particular.  `lwp_locked(l, NULL)` means "locked by whatever
   `l_mutex` points to".
3. **The comment at the call site.**  The release happens inside the
   callee, so callers mark it: `/* setrunnable() will release the
   lock. */`, `/* lwp_unsleep() will release the lock. */`,
   `/* spc now unlocked */`, `/* LWP & SPC now unlocked, but we still
   hold sleep queue lock. */`.

A function with a `bool unlock` argument (`lwp_unsleep()`,
`sleepq_unsleep()`, `sched_resched_cpu()`) releases the lock only when
asked.  The pairs `sleeptab_lookup()`/`sleepq_wake()` and
`turnstile_lookup()`/`turnstile_exit()` or `turnstile_block()` take a
lock in the first call and release it in the second, so the lock is
held across code in the caller between them.  `sleepq_block()` is
entered with the LWP locked (by then its lock is the sleep-queue
lock) and returns with nothing held, after the thread has slept.

## 4. The movable LWP lock

### One pointer, several locks

`l_mutex` points to the spin mutex that currently guards the LWP's
`l:` fields.  The comment in `kern_lwp.c` lists which one, by state:

| State | `l_mutex` points to |
|---|---|
| `LSONPROC`, `LSIDL`, `LSZOMB`, `LSSUSPENDED` | `spc_lwplock` of the LWP's CPU (`l_cpu`) |
| `LSRUN` | `spc_mutex` of the LWP's CPU, the run-queue lock |
| `LSSLEEP` | the lock of the sleep queue it is on: a sleep-table hash lock, or a turnstile chain lock; `spc_lwplock` for a sleep on no queue (`kpause`) |
| `LSSTOP` | the sleep-queue lock if it stopped while asleep, else `spc_lwplock` |

Each CPU has its two locks in `struct schedstate_percpu`
(`sys/sys/sched.h`), allocated by `kern_runq.c:sched_cpuattach`.  A
new LWP starts on its CPU's `spc_lwplock` (`kern_lwp.c:lwp_ctor`).

### Locking an LWP: follow, take, check

```c
void
lwp_lock(lwp_t *l)
{
	kmutex_t *old = atomic_load_consume(&l->l_mutex);

	/*
	 * Note: mutex_spin_enter() will have posted a read barrier.
	 * Re-test l->l_mutex.  If it has changed, we need to try again.
	 */
	mutex_spin_enter(old);
	while (__predict_false(atomic_load_relaxed(&l->l_mutex) != old)) {
		mutex_spin_exit(old);
		old = atomic_load_consume(&l->l_mutex);
		mutex_spin_enter(old);
	}
}
```

(`kern_lwp.c:lwp_lock`.)  The pointer is read without a lock, so it
may change between the read and the acquisition.  Whoever changes it
must hold the lock it points to (`lwp_setlock()` asserts that), so
once `lwp_lock()` holds `old` and still sees `l_mutex == old`, the
pointer cannot change while it holds the lock.  If the pointer moved,
it lets go and follows the new one.  `lwp_unlock(l)` simply releases
`l->l_mutex`, which cannot have moved while the LWP was locked.
`lwp_trylock()` is the same loop with `mutex_tryenter()`.

### Moving the pointer

```c
kmutex_t *
lwp_setlock(struct lwp *l, kmutex_t *mtx)
{
	kmutex_t *oldmtx = l->l_mutex;

	KASSERT(mutex_owned(oldmtx));

	atomic_store_release(&l->l_mutex, mtx);
	return oldmtx;
}

void
lwp_unlock_to(struct lwp *l, kmutex_t *mtx)
{
	kmutex_t *old;

	KASSERT(lwp_locked(l, NULL));

	old = l->l_mutex;
	atomic_store_release(&l->l_mutex, mtx);
	mutex_spin_exit(old);
}
```

`lwp_setlock()` repoints the LWP and leaves the old lock held; the
caller releases it later, often after more work under both.
`lwp_unlock_to()` repoints and releases the old lock at once.  In
both, the caller normally already holds the *new* lock too, so the
LWP stays covered throughout: `setrunnable()` takes the target CPU's
`spc_mutex` with `spc_lock(ci)` before `lwp_setlock(l, spc_mutex)`,
and a sleeper takes the sleep-queue lock with `sleeptab_lookup()`
before `lwp_unlock_to(l, mp)`.  Where the caller does not hold the new
lock (`sleepq_remove()` moving an LWP back to `spc_lwplock`), it makes
no further change to the LWP after the move.

A thread that wants the LWP while the pointer moves:

```
 CPU A: going to sleep                    CPU B: lwp_lock(l)
 ---------------------                    ------------------
 sleeptab_lookup(): holds mp
 lwp_lock(l): holds spc_lwplock
                                          reads l_mutex == spc_lwplock
                                          spins on spc_lwplock
 lwp_unlock_to(l, mp):
   l_mutex = mp (release store)
   releases spc_lwplock
                                          acquires spc_lwplock
                                          l_mutex is now mp, not old:
                                          releases spc_lwplock
                                          spins on mp, held by A
 ...enqueues, switches away;
 mp is released after the switch
                                          acquires mp; l_mutex == mp: done
```

### Why move the lock at all

The lock that guards a queue also guards every LWP on it.  A waker
holding a sleep-queue lock can walk the queue and change the state of
each LWP on it without taking one lock per LWP; the scheduler holding
`spc_mutex` can pick an LWP from the run queue and mark it `LSONPROC`
the same way.  And any other code that needs one LWP, wherever it is,
calls `lwp_lock(l)` and gets exactly the lock that the LWP's current
queue uses, so it excludes that queue's users too.  With a fixed
per-LWP lock, every queue operation would need two locks, the
queue's and the LWP's, in an order every path would have to respect.

The design comes from Solaris, where a thread's `t_lockp` points to
the dispatcher lock that currently covers it; FreeBSD's `td_lock`
works the same way.

## 5. Wait channels and sleep queues

### Wait channels

A sleeping LWP waits *on an address*: its **wait channel**,
`l_wchan`, of type `wchan_t` (`typedef volatile const void *wchan_t`,
`sys/sys/wchan.h`).  The address is only a name; nothing is stored at
it.  By convention it is the address of the object the sleeper waits
for: a condition variable, a buffer, a process, a lock.  A waker
names the same address.  Alongside go a **wait message** (`l_wmesg`,
the short string `ps -o wchan` shows) and a **sync object**
(`l_syncobj`, below).

### The sleep table

The general sleep queues live in one hashed table
(`sys/sys/sleeptab.h`, `kern_sleepq.c`):

```c
#define	SLEEPTAB_HASH_SHIFT	7
#define	SLEEPTAB_HASH_SIZE	(1 << SLEEPTAB_HASH_SHIFT)
#define	SLEEPTAB_HASH_MASK	(SLEEPTAB_HASH_SIZE - 1)
#define	SLEEPTAB_HASH(wchan)	(((uintptr_t)(wchan) >> 8) & SLEEPTAB_HASH_MASK)
```

```
   wchan address --(>> 8) & 127--> bucket i

   sleeptab.st_queue[i]   list of LWPs (l_sleepchain), any wchan in the bucket
   sleepq_locks[i].lock   spin mutex at IPL_SCHED, padded to a cache line
```

128 buckets, each a list of LWPs and a spin mutex.  Unrelated wait
channels share a bucket and its lock, so a waker walks the list and
skips LWPs whose `l_wchan` is not its own (`kern_sleepq.c:sleepq_wake`):

```c
for (l = LIST_FIRST(sq); l != NULL; l = next) {
	KASSERT(l->l_sleepq == sq);
	KASSERT(l->l_mutex == mp);
	next = LIST_NEXT(l, l_sleepchain);
	if (l->l_wchan != wchan)
		continue;
	sleepq_remove(sq, l, true);
	if (--expected == 0)
		break;
}
```

Every LWP on the bucket has `l_mutex == mp`: holding the bucket lock
locks them all.

### Going to sleep, step by step

`kern_synch.c:mtsleep` shows the sequence every sleep follows:

```c
sq = sleeptab_lookup(&sleeptab, ident, &mp);	/* 1: lock the bucket */
nlocks = sleepq_enter(sq, l, mp);		/* 2: LWP lock := bucket lock */
sleepq_enqueue(sq, ident, wmesg, &sleep_syncobj, catch_p); /* 3: LSSLEEP */
mutex_exit(mtx);				/* 4: release the interlock */
error = sleepq_block(timo, catch_p, &sleep_syncobj, nlocks); /* 5: switch */
```

1. `sleeptab_lookup()` hashes the channel and takes the bucket lock.
2. `sleepq_enter()` locks the LWP (on its CPU's `spc_lwplock`) and
   hands its lock over to the bucket lock with `lwp_unlock_to()`.  It
   also releases the kernel lock if the LWP holds it and returns the
   hold count, so `sleepq_block()` can take it back afterwards.
3. `sleepq_enqueue()` fills in `l_wchan`, `l_wmesg`, `l_syncobj` and
   `l_sleepq`, sets `l_stat = LSSLEEP` (and `LW_SINTR` if the sleep is
   interruptible), and inserts the LWP in the queue (sorted by
   priority if the sync object asks, else at the head).
4. The caller's own lock, the one that protects the condition, is
   released.  A waker needs it to change the condition and then needs
   the bucket lock to find sleepers; the sleeper holds the bucket lock
   already, so no wakeup can fall between the test of the condition
   and the sleep.
5. `sleepq_block()` checks for a pending signal or exit if the sleep
   is interruptible (and if so takes itself off the queue with
   `lwp_unsleep()` instead of sleeping), arms `l_timeout_ch` for a
   timed sleep, takes `spc_mutex` and calls `mi_switch()`.  After the
   switch the bucket lock is released by the next thread on the CPU
   (section 6).  When the LWP runs again, it halts the timeout callout
   in its own context, reports `EWOULDBLOCK` if the callout woke it
   (`LW_STIMO`), and for an interruptible sleep turns a pending signal
   into `EINTR` or `ERESTART`.

`kpause()` sleeps on no queue at all: the sync object `kpause_syncobj`
has `SOBJ_SLEEPQ_NULL`, the wait channel is the LWP itself, and the
LWP's lock stays `spc_lwplock`.  Only the timeout or a signal ends it.

### Sync objects

A sync object (`syncobj_t`, `sys/sys/syncobj.h`) tells generic code
how to deal with an LWP that sleeps on one kind of object:

```c
typedef struct syncobj {
	char	sobj_name[16];
	u_int	sobj_flag;
	int	sobj_boostpri;
	void	(*sobj_unsleep)(struct lwp *, bool);
	void	(*sobj_changepri)(struct lwp *, pri_t);
	void	(*sobj_lendpri)(struct lwp *, pri_t);
	struct lwp *(*sobj_owner)(wchan_t);
} const syncobj_t;
```

| Member | Used for |
|---|---|
| `sobj_flag` | queue discipline: `SOBJ_SLEEPQ_SORTED` (by priority, FIFO among equals), `SOBJ_SLEEPQ_LIFO`, `SOBJ_SLEEPQ_NULL` (no queue) |
| `sobj_boostpri` | the priority a time-sharing LWP is boosted to when it wakes (`PRI_KERNEL` for most) |
| `sobj_unsleep` | take the LWP off its queue *without* a wakeup: a signal, a timeout, a debugger; reached through `lwp_unsleep()` |
| `sobj_changepri`, `sobj_lendpri` | re-sort the LWP in its queue when its priority, or the priority lent to it, changes |
| `sobj_owner` | who holds the object, for priority inheritance and for ddb; `syncobj_noowner()` for objects without an owner |

| Sync object | File | For |
|---|---|---|
| `sleep_syncobj` | `kern_synch.c` | `tsleep`, `mtsleep` |
| `kpause_syncobj` | `kern_synch.c` | `kpause`, `kpause_ns` |
| `cv_syncobj` | `kern_condvar.c` | condition variables |
| `mutex_syncobj`, `rw_syncobj` | `kern_mutex.c`, `kern_rwlock.c` | turnstiles; `sobj_owner` returns the lock's owner |
| `lwp_park_syncobj` | `sys_lwp.c` | `_lwp_park(2)`, under pthread mutexes and condvars |
| `select_syncobj` | `sys_select.c` | `select`, `poll` |
| `callout_syncobj` | `kern_timeout.c` | waiting in `callout_halt()` |
| `sched_syncobj` | `kern_synch.c` | an LWP that sleeps on nothing: set on every wakeup; its `sobj_unsleep` panics |

Which `sobj_unsleep` runs is how generic code (signal delivery, the
timeout callout, `setrunnable()`) takes an LWP off a queue it knows
nothing about: `lwp_unsleep(l, unlock)` calls
`(*l->l_syncobj->sobj_unsleep)(l, unlock)`.

### Condition variables

A `kcondvar_t` is two words (`kern_condvar.c`): `cv_opaque[0]` is the
head of its own sleep queue, `cv_opaque[1]` its wait message.  The
lock is borrowed: `sleepq_hashlock(cv)` takes the sleep-table bucket
lock for the condvar's address.  So a condvar's waiters are on a
private list, which `cv_signal()` and `cv_broadcast()` need not
filter, under a shared hashed lock.

```c
static inline int
cv_enter(kcondvar_t *cv, kmutex_t *mtx, lwp_t *l, bool catch_p)
{
	sleepq_t *sq;
	kmutex_t *mp;
	int nlocks;

	KASSERT(cv_is_valid(cv));
	KASSERT(!cpu_intr_p());
	KASSERT((l->l_pflag & LP_INTR) == 0 || panicstr != NULL);

	mp = sleepq_hashlock(cv);
	sq = CV_SLEEPQ(cv);
	nlocks = sleepq_enter(sq, l, mp);
	sleepq_enqueue(sq, cv, CV_WMESG(cv), &cv_syncobj, catch_p);
	mutex_exit(mtx);
	KASSERT(cv_has_waiters(cv));
	return nlocks;
}
```

`cv_wait(cv, mtx)` is `cv_enter()`, `sleepq_block(0, false,
&cv_syncobj, nlocks)`, then `mutex_enter(mtx)`.  The `_sig`,
`timed` and `_ns` variants differ only in the arguments to
`sleepq_block()` or `sleepq_block_ns()`.

`cv_signal()` first looks at the list *without* the bucket lock, and
returns at once if it is empty.  That is safe only because the caller
holds `mtx` (or just released it): a waiter enqueues itself before it
releases `mtx`, so a waker holding `mtx` sees it.  This is why
condvar(9) asks that the condition be changed and the condvar
signalled with the interlock held.  The slow path, `cv_wakeup_one()`,
takes the bucket lock and calls `sleepq_remove()` on the first waiter
(the highest priority, since `cv_syncobj` sorts);
`cv_wakeup_all()` does it for all.

`sleepq_reinsert()` never empties the list, even for a moment, while
re-sorting one LWP, because of that unlocked test.

### Turnstiles

Adaptive mutexes and rwlocks need a sleep queue only while someone
waits, and need to know who to lend priority to.  A **turnstile**
(`struct turnstile`, `sys/sys/sleeptab.h`) is a sleep queue for one
lock object, with two lists (readers and writers), a count of each,
and priority-inheritance state:

```
  turnstile_chains[TS_HASH(lock)]   TS_HASH = (addr >> 6) & 127
  turnstile_locks[...]              spin mutexes at IPL_SCHED
        |
        +-> turnstile (ts_obj = the lock)
              ts_sleepq[TS_READER_Q]  ts_sleepq[TS_WRITER_Q]
              ts_free -> spare turnstiles of the other waiters
              ts_inheritor, ts_eprio
```

Turnstiles are not allocated per lock.  Every LWP owns one (`l_ts`,
made in `kern_lwp.c:lwp_ctor`), and a thread can wait for one lock at
a time, so there are always enough.  The first thread to block on a
lock lends its turnstile to the lock; later ones put theirs on the
active turnstile's free list.  As each waiter leaves it takes a
turnstile back from the free list, and the last one takes the active
turnstile itself (`kern_turnstile.c:turnstile_remove`).

Blocking on a mutex (`kern_mutex.c:mutex_vector_enter`, after it has
stopped spinning):

1. `turnstile_lookup(mtx)` takes the chain lock and finds the active
   turnstile, if any.
2. The mutex is marked as having waiters.  The owner, releasing,
   sees the mark and goes the slow way, through
   `turnstile_wakeup()`.  If the mutex was released meanwhile, the
   waiter backs out with `turnstile_exit()` and tries again.
3. `turnstile_block()` puts the LWP on the writers' list with
   `sleepq_enter()` and `sleepq_enqueue()` (the LWP's lock is now the
   chain lock; the wait message is the sync object's name, `mutex` or
   `rwlock`), lends its priority up the chain of owners
   (`turnstile_lendpri()`: to the owner, to the owner's owner if that
   one is blocked too, and so on while the owner runs at lower
   priority), and sleeps with `sleepq_block()`.  Turnstile sleeps are
   never interruptible.

`turnstile_wakeup()` returns any lent priority
(`turnstile_unlendpri()`) and removes waiters with `sleepq_remove()`.
`kern_turnstile.c` credits the design to *Solaris Internals*.

## 6. Waking

### A wakeup and an unsleep

There are two ways off a sleep queue, and `sleepq_remove(sq, l,
wakeup)` takes a flag to tell them apart:

- a **wakeup** (`sleepq_wake()`, `cv_signal()`, `cv_broadcast()`,
  `turnstile_wakeup()`): the event the LWP waited for happened.
  `sleepq_remove(..., true)` clears `LW_SINTR`, `LW_CATCHINTR` and
  `LW_STIMO`, so the sleeper returns 0 even if a signal arrives at the
  same moment; a single `cv_signal()` must not be lost to an error
  return.
- an **unsleep** (`sobj_unsleep`, via `lwp_unsleep()`): something
  else needs the LWP, such as a signal, the timeout callout
  (`sleepq_timeout()`, which sets `LW_STIMO` first), a stop, or a
  debugger.  `sleepq_remove(..., false)` clears only `LW_SINTR`, and
  the sleeper finds out why on its way out of `sleepq_block()`.

### `sleepq_remove()`

With the LWP locked (its lock being the queue's lock),
`kern_sleepq.c:sleepq_remove`:

1. unlinks it from the queue (unless the sync object has no queue),
   sets `l_syncobj = &sched_syncobj` and clears `l_wchan` and
   `l_sleepq`;
2. if the LWP is not `LSSLEEP`, it is stopped or suspended: its lock
   becomes `spc_lwplock` and its state is left for whoever continues
   it;
3. if `LP_RUNNING` is still set, the LWP has not finished switching
   away: it becomes `LSONPROC` again, its lock `spc_lwplock`, and
   `mi_switch()` treats the switch as a preemption: the LWP goes back
   on the run queue and may be picked again at once;
4. otherwise it is made runnable: `sched_wakeup()`, a CPU is chosen
   (`sched_takecpu()`), that CPU's `spc_mutex` is taken
   (`spc_lock()`), the LWP's lock moves to it (`lwp_setlock()`),
   `sched_setrunnable()`, `l_stat = LSRUN`, `sched_enqueue()`, and
   `sched_resched_lwp(l, true)`, which may ask that CPU to switch and
   releases `spc_mutex`.

The waker still holds the sleep-queue lock afterwards (the comment
says so), and goes on to the next LWP on the queue.

### `setrunnable()`

`kern_synch.c:setrunnable` is the general "set this LWP going",
called with `p_lock` and the LWP's lock held; it returns with the LWP
unlocked.  It asserts that the LWP is not on a run queue
(`l_mutex != spc_mutex`), is not an idle LWP, and is not held by a
debugger (`LW_DBGSUSPEND`).  Then, by state:

| `l_stat` on entry | What it does first |
|---|---|
| `LSSTOP` | `p_nrlwps++`; if the process is traced and the debugger left a signal, `signotify()` |
| `LSSUSPENDED` | asserts the lock is `spc_lwplock`; clears `LW_WSUSPEND`; `p_nrlwps++` |
| `LSSLEEP` | asserts `l_wchan != NULL` |
| `LSIDL` | asserts the lock is `spc_lwplock` |
| anything else | panics |

and then, for all of them:

```c
	/*
	 * If the LWP was sleeping, start it again.
	 */
	if (l->l_wchan != NULL) {
		l->l_stat = LSSLEEP;
		/* lwp_unsleep() will release the lock. */
		lwp_unsleep(l, true);
		return;
	}

	/*
	 * If the LWP is still on the CPU, mark it as LSONPROC.  It may be
	 * about to call mi_switch(), in which case it will yield.
	 */
	if ((l->l_pflag & LP_RUNNING) != 0) {
		l->l_stat = LSONPROC;
		l->l_slptime = 0;
		lwp_unlock(l);
		return;
	}

	/*
	 * Look for a CPU to run.
	 * Set the LWP runnable.
	 */
	ci = sched_takecpu(l);
	l->l_cpu = ci;
	spc_lock(ci);
	oldlock = lwp_setlock(l, l->l_cpu->ci_schedstate.spc_mutex);
	sched_setrunnable(l);
	l->l_stat = LSRUN;
	l->l_slptime = 0;
	sched_enqueue(l);
	sched_resched_lwp(l, true);
	/* SPC & LWP now unlocked. */
	mutex_spin_exit(oldlock);
```

So `setrunnable()` on an LWP that still has a wait channel (a
sleeper, or a stopped sleeper) is an unsleep through its sync object,
not a wakeup: the LWP leaves its queue and finds a signal or a stop
request when it returns from `sleepq_block()`.  An LWP without one
goes straight to a run queue.  Signal delivery, `_lwp_suspend(2)` of
an interruptible sleeper, `lwp_continue()`, `lwp_unstop()` and
`lwp_start()` all end here.

### Onto a run queue

- **Which CPU.**  `kern_runq.c:sched_takecpu` (described in
  [Placement and migration](Time-timers-and-scheduling#placement-and-migration)):
  a bound LWP stays where it is; otherwise an idle CPU nearby, the
  last CPU if the LWP would run there at once or is still cache-hot,
  or the CPU running the lowest priority.  The choice is made before
  the target's lock is taken, and `l_cpu` is set to it; only then is
  that CPU's `spc_mutex` taken.
- **`sched_setrunnable()`.**  The scheduler's hook: `SCHED_4BSD`
  recomputes the priority of an LWP that slept more than a second
  (`sched_4bsd.c`), `SCHED_M2` does nothing.
- **`sched_enqueue()`.**  Under `spc_mutex`, the LWP goes on the tail
  of the list for its effective priority (the head, for a preempted
  real-time thread), and the bitmap of non-empty lists is updated.
- **`sched_resched_lwp()`** → `sched_resched_cpu(ci, pri, unlock)`.
  If the new LWP's priority beats what the CPU runs
  (`spc_curpriority`), it sets flags in `ci_want_resched`
  (`RESCHED_IDLE`, `RESCHED_UPREEMPT` or `RESCHED_KPREEMPT`, plus
  `RESCHED_REMOTE` for another CPU) and calls `cpu_need_resched()`,
  which sends an IPI or posts an AST.  It releases `spc_mutex` before
  touching `ci_want_resched`: an idle x86 CPU waiting in `mwait`
  watches that cache line and wakes as soon as it changes, and should
  not then find the lock still held.

### Across the switch

`kern_synch.c:mi_switch` is entered with the outgoing LWP locked and
its CPU's `spc_mutex` held.  If the LWP is still `LSONPROC`, it is
being preempted: it goes onto the run queue as `LSRUN`, its lock
moves to `spc_mutex`.  `nextlwp()` takes the best LWP from the run
queue, marks it `LSONPROC` and `LP_RUNNING`, and moves *its* lock to
`spc_lwplock`; with an empty queue it picks the idle LWP.  Then:

```
 outgoing LWP l                               incoming LWP newl
 holds: l's lock (spc_lwplock, a sleep-queue
        lock, or spc_mutex) + spc_mutex
 releases the one that is not l's lock
 ci_mtx_count == -1: exactly one spin
 mutex held; set to -2
 cpu_switchto(l, newl) ------------------->  returns from its own cpu_switchto()
                                             prevlwp = l
                                             clears LP_RUNNING on prevlwp
                                             releases prevlwp->l_mutex
                                             ci_mtx_count = 0; splx(old level)
```

The outgoing LWP's lock is released by the incoming LWP, after the
outgoing one's registers are saved and `LP_RUNNING` is cleared.  Until
then nobody can lock the outgoing LWP, so nobody can put it on another
CPU while its registers are still being saved.  For a sleeper, the
held lock is the sleep-queue lock, and that is what makes step 4 of
going to sleep safe: a waker cannot take the LWP off the queue until
it is fully off its CPU.  A waker that gets in earlier, when a caller
drops the queue lock between `sleepq_enqueue()` and `sleepq_block()`,
finds `LP_RUNNING` set and marks the LWP `LSONPROC` (case 3 above),
and `mi_switch()` handles it as a preemption.

## 7. Lock order, and what LOCKDEBUG checks

### The documented order

The comment at the top of `kern_lwp.c` gives the order of the
scheduler's spin locks:

```
	sleepq -> turnstile -> spc_lwplock -> spc_mutex
```

A thread that holds a sleep-queue lock may take a turnstile chain
lock, an `spc_lwplock` or an `spc_mutex`, never the reverse.  The
paths above follow it: a waker holding a sleep-queue lock takes the
target CPU's `spc_mutex` (`sleepq_remove()`); `mi_switch()` takes
`spc_mutex` while holding the LWP's lock, whatever it is.  When two
CPUs' run-queue locks are needed, they are taken in the order of the
CPUs' `cpu_info` addresses (`sys/sys/lwp.h:spc_dlock`).

Above the spin locks come the adaptive ones: `proc_lock` before
`p_lock` (section 1), and both before any LWP lock, as the entry
assertions of `lwp_unstop()` and `lwp_suspend()` show.  An adaptive
lock is never taken while an LWP lock is held: that would be a
possible sleep under a spin mutex.

### What LOCKDEBUG checks, and what it does not

With `options LOCKDEBUG` ([Debugging the kernel](Debugging-the-kernel#lockdebug)),
every lock operation is recorded and checked
(`sys/kern/subr_lockdebug.c`), but not the order between locks.  The
checks that matter for this chapter:

- **at every switch**, `LOCKDEBUG_BARRIER(l->l_mutex, 1)` in
  `mi_switch()`, and likewise in `turnstile_block()` and
  `turnstile_lendpri()`: the only spin lock the CPU may hold is the
  LWP's own, and any other is reported as "spin lock held"; sleep
  locks may be held, since a thread may block holding an adaptive
  mutex;
- **where nothing may be held**, `LOCKDEBUG_BARRIER(NULL, 0)`: on the
  way back to user space (`sys/sys/userret.h`), when an LWP starts and
  exits (`kern_lwp.c`), and in the idle loop; a sleep lock still held
  there is reported as "sleep lock held";
- **at every sleep other than on a lock**, `LOCKDEBUG_SLEEP()` in
  `sleepq_block()` counts sleeps entered with an adaptive mutex held,
  by where the mutex was initialised and taken and the sleep's wait
  message; a sleep with a timeout while holding the mutex of a callout
  bound to it (`callout_init_mtx()`) panics **(aiBSD)**;
- **recursion and ownership**: taking a mutex one holds ("locking
  against myself"), releasing one not held.

A lock-order checker is core change 94 in the
[Backlog](Backlog#netbsd-core-changes).

### Reading `show all locks`

`show all locks` in ddb (`/t` adds each holder's stack) prints two
lists, because LOCKDEBUG keeps two:

- **`[Locks tracked through LWPs]`**: sleep locks (adaptive mutexes
  and rwlocks), kept on each LWP's `l_ld_locks`.  Each LWP with one
  is shown as `****** LWP pid.lid (name) @ address, l_stat=N`, with
  "Locks held" and "Locks wanted".
- **`[Locks tracked through CPUs]`**: spin locks, kept on each CPU,
  since a CPU owns them (section 3).  The locks of this chapter, LWP
  locks, sleep-queue and turnstile chain locks, `spc_mutex`, appear
  here, under the CPU that holds them, with the LWP that CPU is
  running.

Each lock is printed as:

```
lock address : <symbol or address>
type         : sleep/adaptive | spin
initialized  : <function that called mutex_init>
shared holds :  ...  exclusive: ...
shares wanted:  ...  exclusive: ...
relevant cpu :  ...  last held: ...
relevant lwp :  ...  last held: ...
last locked* : <where it was last taken>
unlocked     : <where it was last released>
owner field  : <owner> wait/spin: <has waiters>/<is spin>
```

The `*` marks which of "last locked" and "unlocked" is the current
state.  "relevant" is the CPU and LWP the listing is about, "last
held" the ones LOCKDEBUG recorded taking the lock; they differ, for
instance, for a spin lock taken by one LWP and held across a switch to
another.  For an adaptive lock with
waiters, the turnstile follows: the LWPs waiting as readers and as
writers.  A sleep-queue bucket lock prints as an address inside
`sleepq_locks`, and its `initialized` line is `sleeptab_init`; a
per-CPU lock's is `sched_cpuattach`.

## Other kernels

**FreeBSD** has the same structure under other names.  A thread's
`td_lock` points to the spin lock that covers it: a run-queue lock, a
sleep-queue chain lock (`subr_sleepqueue.c`, hashed by wait channel),
or a turnstile chain lock; `thread_lock(td)` follows it with the same
check-and-retry, and `thread_lock_set()` moves it.  Its sleep queues
are allocated per thread and lent to the wait channel, as NetBSD's
turnstiles are.  The spin-lock order in its lock-order checker,
WITNESS (`sys/kern/subr_witness.c`), puts "sleepq chain" before
"turnstile chain" before "sched lock", the same order NetBSD documents.

**Linux** has no movable lock.  A task's state is a field it sets
itself before calling `schedule()`, and a waker (`try_to_wake_up()`)
takes the task's own `pi_lock`, then the lock of the run queue the
task is on, checking afterwards that the task did not move to another
CPU in between.  Wait queues carry their own spin lock.  Its
lock-order checker, lockdep, tracks classes of locks rather than
instances.

**Solaris**, where NetBSD's mutexes, turnstiles and the movable thread
lock come from, has `t_lockp` and dispatcher locks; *Solaris
Internals* (Mauro and McDougall) describes them.

## Try it

In ddb (`options DDB`, and `LOCKDEBUG` for the lock lists; the
procedure for a hang is [Finding a deadlock](Debugging-the-kernel#finding-a-deadlock)):

| Command | Shows |
|---|---|
| `ps /l` | each LWP: `LID`, state `S` (the number from the `l_stat` table), CPU, `FLAGS` (`l_flag` in hex), the `struct lwp *` address, wait message; `>` marks an LWP running or still on its CPU |
| `ps /L` | the same with each LWP's stack |
| `ps /w` | wait messages and wait channels |
| `show proc /a <lwp address>` | one process from one of its LWPs: per LWP `stat`, `flags`, `cpu`, `pri`, `wmesg`, `wchan` |
| `show condvar <address>` | a condvar's wait message and the LWPs on it |
| `show sleepq <address>` | the LWPs on a sleep queue (a bucket of `sleeptab`, a turnstile's list) |
| `show sched_qs` | every CPU's run queue: count, bitmap, the LWPs and their priorities |
| `show all tstiles/t` | LWPs blocked on adaptive mutexes and rwlocks, the owner, and the owner's stack |
| `show all locks/t` | every lock held (LOCKDEBUG), with stacks |
| `machine cpu <n>`, then `bt` | what another CPU was doing (x86) |

There is no `show lwp` command; `show proc /a` takes an LWP's address
instead.

From user space, `ps -s -o pid,lid,lstate,wchan,lname` lists LWPs.
`lstate` is `O` (on a CPU), `R` (runnable, or idle), `S` or `I`
(interruptible sleep, `I` after 20 seconds), `D` (uninterruptible
sleep), `T` (stopped), `U` (suspended), `Z`, with `K` added for kernel
threads.

With DTrace, the `proc` provider has `lwp-create`, `lwp-start` and
`lwp-exit` (`SDT_PROBE_DEFINE1` in `kern_lwp.c`); there are no
`sched` provider probes for sleep and wakeup, so `fbt` stands in
(typed arguments need the kernel's
[CTF data](CTF-type-data-for-DTrace)):

```
# Which wait messages do LWPs sleep with, and how often?
dtrace -n 'fbt::sleepq_enqueue:entry { @[stringof(args[2])] = count(); }'
# Who wakes LWPs from a sleep queue, by stack?
dtrace -n 'fbt::sleepq_remove:entry { @[stack()] = count(); }'
```

`sysctl kern.lockdebug.sleepheld` **(aiBSD)**, on a `LOCKDEBUG`
kernel, gives the table of sleeps taken with an adaptive mutex held.

Exercises:

- In `kern_sleepq.c:sleepq_block1`, find the line where the sleep
  queue lock is released.  (It is not in that file.)
- Follow `cv_signal()` until the woken LWP's `l_mutex` is the target
  CPU's `spc_mutex`, and list every lock held at each step.
- From the table of transitions, list the ones that need `p_lock` and
  explain each with the counters of section 1.

## Further reading

The comments at the top of `sys/kern/kern_lwp.c` (states, locking)
and `sys/kern/kern_turnstile.c` (turnstiles); mutex(9), condvar(9),
rwlock(9), spl(9), ddb(4), dtrace(1).  Jim Mauro and Richard McDougall,
*Solaris Internals: Core Kernel Architecture* (Prentice Hall, 2001),
on turnstiles, adaptive mutexes and dispatcher locks.  Marshall Kirk
McKusick, George V. Neville-Neil and Robert N. M. Watson, *The Design
and Implementation of the FreeBSD Operating System*, 2nd ed.
(Addison-Wesley, 2014), chapter 4, for FreeBSD's threads, sleep
queues and turnstiles.

## Planned changes

- [Plan high resolution timers and realtime](Plan-high-resolution-timers-and-realtime) — K9: timers that fire when due, idle CPUs without a tick, bounded wakeup latency.
- [Plan CPU power and scheduling](Plan-CPU-power-and-scheduling) — K1: CPU clock rates, idle states and thread placement as one design.
