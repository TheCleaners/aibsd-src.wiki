*Part B3, chapter 4 (The kernel: concurrency) · previous: [Reading without locks](Reading-without-locks) · [contents](Home) · next: [Virtual memory, from the ground up](Virtual-memory)*

# Futexes

A futex is a word in user memory that threads wait on and wake each
other through, with the kernel involved only when someone must sleep.
NetBSD has the Linux interface (`__futex(2)`, `sys/kern/sys_futex.c`);
libpthread uses it for objects shared between processes and for
robust mutexes, and the Linux compat layer for Linux programs.
Process-private objects of libpthread park and unpark LWPs instead
([Threads, processes and tasks](Threads-processes-and-tasks#parking-and-waking-whoever-shares-the-memory)).

## The object exists only while someone uses it

An uncontended lock never enters the kernel.  On the first wait the
kernel makes a `struct futex` (a queue, its locks, a reference count)
and puts it in one of two trees of `futex_tab`: private futexes keyed
by address space and address (`va`), shared ones by what backs the
page (`oa`, a `uvm_voaddr`), which is the same in every process that
maps it.  A caller that asks for a shared futex on memory that only
its own address space can reach gets a private key
(`futex_key_init()`, `uvm_voaddr_shared_p()`): what names such memory
in UVM changes when a fork copies it.  The futex leaves its tree when
its last reference goes.

```mermaid
classDiagram
  %% level: 2. Parent: the level 1 map (Diagrams). Child: a timed-out wait against a wake (below).
  %% read: sys/kern/sys_futex.c struct futex, struct futex_wait, futex_tab
  class futex_tab {
    lock
    va: tree of private futexes
    oa: tree of shared futexes
  }
  class futex {
    fx_key
    fx_refcnt
    fx_on_tree
    fx_qlock guards fx_queue
    fx_abortlock guards fx_abortlist
    fx_abortcv
  }
  class futex_wait {
    fw_lock guards the rest
    fw_futex
    fw_bitset: 0 when woken
    fw_aborting
    fw_cv
  }
  futex_tab "1" --> "*" futex : no reference held
  futex "1" --> "*" futex_wait : fx_queue
  futex "1" --> "*" futex_wait : fx_abortlist
  futex_wait --> futex : fw_futex, holds a reference
```

*Level 2 ([diagrams](Diagrams)).  Which structure points at which, and
under which lock?*  A `futex_wait` lives in the waiter's own frame.
The only counted pointer is the one from a waiter to its futex, and a
waker may drop it for the waiter.

## Four locks, each for one reason

In the order they are taken:

| Lock | Guards |
|---|---|
| `futex_tab.lock` | the two trees, and dropping the last reference |
| `fx_qlock` | the queue of one futex's waiters; the word is compared under it |
| `fw_lock` | one waiter: which futex it is on, whether it was woken |
| `fx_abortlock` | the list of waiters that are giving up |

**Comparing the word under the queue lock** closes the window between
user space's look at the word and the sleep: `futex_func_wait()` takes
`fx_qlock`, reads the word, returns `EAGAIN` if it no longer holds the
expected value, and otherwise queues the waiter before it lets go.  A
waker changes the word first and takes the queue lock afterwards, so
it either finds the waiter queued or the waiter finds the new value.

## Who drops the waiter's reference

A queued waiter holds a reference to its futex.  A waker
(`futex_wake()`) takes the waiter off the queue, sets `fw_bitset` to
0, wakes it, and drops the reference on its behalf; a requeue moves
the waiter, and its reference, to the other futex.  The waiter, when it
runs, sees `fw_bitset == 0` or no futex (`fw_futex == NULL`) and does
not touch the futex again, which may be gone by then.

**Giving up** (a timeout, a signal) goes the other way round: the
waiter holds `fw_lock` and needs `fx_qlock`, which comes first in the
order.  `futex_wait_abort()` therefore puts the waiter on the abort
list, sets `fw_aborting`, lets go of `fw_lock`, and then takes both
locks in order to leave the queue.  The abort list keeps the futex
alive meanwhile; the flag makes wakers and requeuers pass this waiter
over, so that no wakeup is spent on a thread that is leaving.

```mermaid
sequenceDiagram
  %% level: 3. Parent: which structure points at which (above). Children: none.
  %% read: sys/kern/sys_futex.c futex_wait, futex_wait_abort, futex_wake
  participant A as Waiter A, timed out
  participant F as futex
  participant K as Waker, wakes one
  participant B as Waiter B
  A->>A: futex_wait(): deadline passed, fw_lock held
  A->>F: on fx_abortlist (fx_abortlock)
  A->>A: fw_aborting = true
  A->>A: fw_lock released: order is fx_qlock, then fw_lock
  K->>F: fx_qlock taken
  K->>A: fw_lock: fw_aborting, pass over
  K->>B: fw_lock: off the queue, fw_bitset = 0, cv_broadcast
  K->>F: drops B's reference
  K->>F: fx_qlock released
  A->>F: fx_qlock, then fw_lock: off the queue
  A->>F: off fx_abortlist, drops its reference
  Note over A: returns ETIMEDOUT
  Note over B: returns 0
```

*Level 3 ([diagrams](Diagrams)).  A wait times out while another
thread wakes one waiter: who gets the wakeup?*  Had the waker come
before A looked at its deadline, A would have found `fw_bitset == 0`
first and returned success: `futex_wait()` tests "woken" before "timed
out".

## Robust locks

Each thread registers the head of a list, in its own memory, of the
robust locks it holds, plus one *pending* entry for the lock it is
just taking or giving up (`__futex_set_robust_list`).  When the thread
ends, the kernel walks the list and, for each word that names this
thread, sets `FUTEX_OWNER_DIED` and wakes one waiter.  The pending
entry covers a death between two user instructions, and the word tells
which case it is:

- no owner: the thread had cleared the word on unlock, and the wake
  is still owed;
- another, dead owner with `FUTEX_OWNER_DIED`: this thread had been
  woken to take over and did not get to it, so another waiter is
  woken;
- not recoverable (`FUTEX_TID_NOTRECOVERABLE`): every waiter is owed a
  wake.

The kernel reads the link to the next entry before it releases an
entry, since the next owner may link it into its own list at once, and
it stops after a fixed number of entries, as the list is user memory.

## Waits and clocks

A deadline on the realtime clock is turned into a sleep on that clock
(`cv_timedwait_sig_clock()`), so that setting the clock ends the wait
at the right moment; other deadlines become a relative sleep, and the
loop in `futex_wait()` compares the deadline with the futex's own
clock after every wakeup.

## Try it

`tests/lib/libc/sys/t_futex_ops.c` exercises the operations, and
`t_futex_robust.c` the robust list at thread exit.

## Further reading

futex(2) (Linux); the comment at the top of `sys/kern/sys_futex.c`,
which goes through the protocol with user space;
[Plan: Futex foundation](Plan-Futex-foundation).
