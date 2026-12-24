*Part C, chapter 3 (Userland foundations) · previous: [Atomic operations in userland](Atomic-operations-in-userland) · [contents](Home) · next: [stdio and malloc in libc](stdio-and-malloc-in-libc)*

# Threads in user space: libpthread

libpthread (`lib/libpthread`) gives each POSIX thread an LWP of its
own; there is no scheduler in user space.  What it adds on top of the
kernel is its synchronization objects, cancellation and the order of a
thread's exit.  Stack sizes, the last thread and the kernel's side of
parking are in
[Threads, processes and tasks](Threads-processes-and-tasks); the
kernel's futexes in [Futexes](Futexes).

## Threads and how they are found

A `pthread_t` points at a `struct __pthread_st`.  The thread's control
block (`struct tls_tcb`, `tcb_pthread`) points back at it, which is how
`pthread__self()` finds the running thread
([The dynamic linker](The-dynamic-linker#thread-local-storage)).
Threads are kept in a tree (`pthread__alltree`) so that
`pthread__find()` can tell a live handle from a stale one, and dead
threads on a queue whose stacks are reused.  A stack is reused only
once the kernel says that its LWP is gone.

**libc without libpthread.**  libc carries stubs for all of this
(`__uselibcstub`, `__isthreaded`): a program that never creates a
thread takes no locks in stdio or in the number conversions.
libpthread is linked `-z nodelete`, since libc keeps pointers into it.

## Two ways to sleep

- **Private objects** sleep with `_lwp_park(2)`.  Their waiters are
  known by LWP id and kept in lists in user memory.
- **Process-shared and robust mutexes** sleep on a 32-bit word with
  `__futex(2)`: a list of stack addresses would mean nothing in another
  process, while the kernel can find the word by what backs its page.
  Such a mutex says so in `ptm_owner` (`MUTEX_FUTEX`), and its lock word
  (`ptm_futex`) holds the owner's LWP id, `FUTEX_WAITERS` and
  `FUTEX_OWNER_DIED`, in the layout the kernel's robust-list code
  expects.

**Parking** passes a token.  An unpark for an LWP that is not parked
sets `LW_UNPARKED`, and its next park returns at once with `EALREADY`
(`lwp_park()`, `sys/kern/sys_lwp.c`).  At most one token is kept.  So a
park may always return early, and every caller loops on a condition of
its own: `waiter.lid` for mutexes and condition variables,
`pt_sleepobj` for `pthread__park()`.

```mermaid
flowchart TD
  %% level: 2. Parent: the level 1 map (Diagrams). Children: from the condition variable to the mutex, when cancellation takes effect, why the locker looks again (below).
  %% read: lib/libpthread/pthread_mutex.c pthread_cond.c pthread_rwlock.c pthread.c; sys/kern/sys_lwp.c; sys/kern/sys_futex.c
  MP["private mutex: ptm_owner, ptm_waiters"]
  CP["private condition variable: ptc_waiters"]
  RP["private rwlock: ptr_owner, ptr_rblocked, ptr_wblocked"]
  SH["process-shared mutex: a 32-bit word in shared memory"]
  RB["robust mutex: word and pt_robust list"]
  PARK["_lwp_park, _lwp_unpark: by LWP id"]
  FUT["__futex: by the address of the word"]
  LP["lwp_park, lwp_unpark: LW_UNPARKED token"]
  FW["futex_wait, futex_wake"]
  EXIT["futex_release_all_lwp: at LWP exit and exec"]
  CP -- "pthread__mutex_deferwake" --> MP
  MP --> PARK
  CP --> PARK
  RP -- "pthread__park" --> PARK
  SH --> FUT
  RB --> FUT
  PARK --> LP
  FUT --> FW
  EXIT -- "sets FUTEX_OWNER_DIED" --> RB
```

*Level 2 ([diagrams](Diagrams)).  How do libpthread's objects sleep?*
Look at the two columns: LWP ids and lists for private objects, a word
and its address for shared ones.

## The mutex

`ptm_owner` holds the owner's `pthread_t`, with type bits in the low
bits.  An uncontended lock or unlock is one compare-and-swap.  In
`pthread__mutex_lock_slow()` a thread:

1. spins while the owner is running on a CPU (`pthread__mutex_spin()`);
2. pushes a `struct pthread__waiter` (`next`, `lid`), which lives *on
   its own stack*, on `ptm_waiters`;
3. looks at the owner again, since the owner may have left in between;
4. parks until its `lid` is 0.

The unlocker clears the owner, looks at `ptm_waiters`, takes the
*whole* list with one swap, and for each record clears `lid` and
unparks the LWP.  Once `lid` is 0 the record may vanish with the
stack frame ("No longer safe to touch 'cur'").  The mutex is not handed
over: the woken threads compete again, with each other and with
newcomers.  Taking the whole list with one swap also avoids the ABA
problem of popping single entries off a lock-free stack.

```mermaid
sequenceDiagram
  %% level: 4. Parent: from the condition variable to the mutex (below). Children: none.
  %% read: lib/libpthread/pthread_mutex.c pthread__mutex_lock_slow, pthread_mutex_unlock
  participant L as locker
  participant O as ptm_owner
  participant Q as ptm_waiters
  participant U as unlocker
  L->>O: load: held by U
  U->>O: store 0
  U->>U: membar_enter
  U->>Q: load: empty, nobody to wake
  L->>Q: compare-and-swap: push waiter
  L->>L: membar_enter
  L->>O: load again: 0
  L->>Q: swap with NULL, pthread__mutex_wakeup
  Note over L: its own lid is 0: does not sleep, tries again
```

*Level 4 ([diagrams](Diagrams)).  Why does a thread look at the owner
again after queueing on a mutex?*  Each side stores its own word, then
a full barrier, then loads the other's, so at least one of them sees
the other: either the unlocker finds the waiter, or the locker finds the
mutex free.  Without either barrier both loads could return the old
value, and the locker would sleep with the mutex free.

**Priority.**  `PTHREAD_PRIO_PROTECT` raises the thread with
`_sched_protect(2)`; `PTHREAD_PRIO_INHERIT` is refused with `ENOTSUP`.

## Condition variables

Waiters are the same records, on `ptc_waiters`.  `pthread_cond_signal`
takes one record; while it reads `head->next` it stores a dummy pointer
(`pthread__cond_dummy_ptr`) in the list head, a very short lock.
`pthread_cond_broadcast` takes them all.  If the signaller holds the
mutex, the records are not woken but moved to the mutex's list
(`pthread__mutex_deferwake()`), and the unlock wakes them; without that,
each waiter would wake only to block on the mutex.  The condition
variable remembers the mutex of its waiters in `ptc_mutex` for this.

A waiter that leaves early, by timeout or cancellation, may still be
listed, or may have used up a signal.  It broadcasts, so that nobody is
forgotten, and waits until its own record has been released.  The
process-shared form is a sequence number, `ptc_seq`: a wait sleeps
while the number is unchanged, and a signal raises it.

```mermaid
sequenceDiagram
  %% level: 3. Parent: how libpthread's objects sleep (above). Child: why the locker looks again (above).
  %% read: lib/libpthread/pthread_cond.c pthread_cond_wait, pthread_cond_signal; pthread_mutex.c pthread__mutex_deferwake, pthread_mutex_unlock
  participant W as waiter
  participant CV as ptc_waiters
  participant MX as ptm_waiters
  participant S as signaller
  Note over W: holds the mutex
  W->>CV: push waiter, lid = own LWP id
  W->>W: pthread_mutex_unlock
  W->>W: _lwp_park while waiter.lid is not 0
  S->>S: pthread_mutex_lock, change the condition
  S->>CV: pthread_cond_signal: head = pthread__cond_dummy_ptr
  S->>CV: head = next, one waiter taken
  S->>MX: pthread__mutex_deferwake: put the waiter here
  Note over W: still asleep, no system call made
  S->>S: pthread_mutex_unlock: owner = 0
  S->>MX: swap the list with NULL
  S->>W: pthread__mutex_wakeup: waiter.lid = 0, _lwp_unpark
  W->>W: loop ends
  W->>W: pthread_mutex_lock, competing with others
```

*Level 3 ([diagrams](Diagrams)).  How does a signalled thread get from
the condition variable to the mutex?*  The waiter's record changes lists
while its owner sleeps, and the thread is woken once, by the unlock.  If
the signaller does not hold the mutex, `pthread__mutex_deferwake()`
wakes the waiter at once.

## Read/write locks

A private rwlock is one word, `ptr_owner`: a count of readers or the
writer's pointer, with flag bits (`RW_HAS_WAITERS`, `RW_WRITE_LOCKED`,
`RW_WRITE_WANTED`).  Waiters stand in two queues, `ptr_rblocked` and
`ptr_wblocked`, guarded by a mutex picked by the lock's address
(`pthread__hashlock()`).  Unlike the mutex, release *hands the lock
over*: `pthread_rwlock_unlock` sets the word for the next holder before
waking it.

## Robust mutexes

A thread registers a list head (`pt_robust`) with the kernel on first
use.  Every robust mutex it holds is linked on it, and `prh_pending`
names the one being taken or released, to cover the moment between
changing the word and changing the list.  When an LWP exits or execs,
`futex_release_all_lwp()` (`sys/kern/sys_futex.c`) walks the list, sets
`FUTEX_OWNER_DIED` in each word that carries the LWP's id, and wakes a
waiter.  The next locker gets `EOWNERDEAD`; if it unlocks without
`pthread_mutex_consistent()`, the mutex becomes not recoverable for
good.

## Cancellation

Four bits in `pt_cancel`: `PT_CANCEL_DISABLED`, `_ASYNC`, `_PENDING`
and `_CANCELLED`.  "Pending" remembers the request; "cancelled" says it
may be acted on.  `pthread_cancel` sets them and calls `_lwp_wakeup`,
which interrupts a sleep.  The cancellation points in
`pthread_cancelstub.c` test before and after the system call; the call
itself is not restarted by hand.  Acting on a cancellation is
`pthread_exit(PTHREAD_CANCELED)`.

```mermaid
stateDiagram-v2
  %% level: 3. Parent: how libpthread's objects sleep (above). Children: none.
  %% code: lib/libpthread/pthread_int.h pt_cancel PT_CANCEL_
  %% read: pthread.c pthread_cancel, pthread_setcancelstate, pthread_setcanceltype; pthread_cancelstub.c; every edge is one compare-and-swap of pt_cancel, no lock
  state "enabled: no bits" as ENABLED
  state "DISABLED" as DISABLED
  state "DISABLED, PENDING" as HELD
  state "PENDING, CANCELLED" as CANCELLED
  state "pthread_exit" as EXITING
  [*] --> ENABLED
  ENABLED --> DISABLED: pthread_setcancelstate
  DISABLED --> ENABLED: pthread_setcancelstate
  DISABLED --> HELD: pthread_cancel
  ENABLED --> CANCELLED: pthread_cancel, then #95;lwp_wakeup
  HELD --> CANCELLED: pthread_setcancelstate enables
  CANCELLED --> HELD: pthread_setcancelstate disables
  CANCELLED --> EXITING: TESTCANCEL at a cancellation point
  CANCELLED --> EXITING: ASYNC set, on enabling or on pthread_setcanceltype
  EXITING --> [*]: #95;lwp_exit
```

*Level 3 ([diagrams](Diagrams)).  When does a cancellation request take
effect?*  `PENDING` remembers the request, `CANCELLED` permits acting on
it.  Disabling takes the permission back but never the request.  The
`ASYNC` bit is independent and left out of the state names.

## A thread's exit

`pthread_exit` goes in this order: disable cancellation; run the
cleanup handlers; C++ thread-local destructors
(`__cxa_thread_run_atexit()`); thread-specific data
(`pthread__destroy_tsd()`); count the thread out of the active ones
(the last one calls `exit(0)`); malloc's per-thread cleanup
(`_malloc_thread_cleanup()`), late, since the destructors before it may
still allocate; then a detached thread queues itself for reuse and a
joinable one becomes a zombie for `pthread_join`; `_lwp_exit`.

## Rules

1. Wait in a loop: a park may return early.
2. Wake by changing the condition first, then unparking.
3. Do not touch a waiter record after clearing its `lid`.
4. A new sleeping primitive needs a condition of its own, not the park
   token alone.

## Source pointers

- `lib/libpthread/pthread.c`: threads, parking, cancellation, exit.
- `lib/libpthread/pthread_mutex.c`, `pthread_cond.c`,
  `pthread_rwlock.c`: the objects.
- `lib/libpthread/pthread_cancelstub.c`: cancellation points.
- `sys/kern/sys_lwp.c` (`lwp_park()`), `sys/kern/sys_futex.c`
  (`futex_release_all_lwp()`): the kernel's side.
