*Part B5, chapter 3 (The kernel: files and storage) · previous: [Files, descriptors and device nodes](Files-descriptors-and-device-nodes) · [contents](Home) · next: [Block I/O: the page cache, the buffer cache and struct buf](Block-I-O-and-caches)*

*placeholder*

# Pipes, FIFOs and event notification

A pipe is the simplest way for two processes to exchange bytes; a FIFO
is a pipe with a name in the file system.  A program with many
descriptors needs to learn which of them are ready, which is what
`select`, `poll`, kqueue and epoll answer.  This chapter covers the
data structures and rules of each (`sys/kern/sys_pipe.c`,
`sys/miscfs/fifofs/`, `sys/kern/sys_select.c`, `sys/kern/kern_event.c`,
`sys/kern/sys_epoll.c`).  The device side of polling, and how Linux's
epoll differs, are in
[Files, descriptors and device nodes](Files-descriptors-and-device-nodes#kqueue-netbsd).

## Pipes

`pipe(2)` makes two `struct pipe` (`sys/sys/pipe.h`), one per end,
linked by `pipe_peer`, and returns a descriptor for each: `fds[0]`
reads, `fds[1]` writes.  Data lives in the **reading end's** buffer
(`struct pipebuf`: a ring with `in`, `out` and `cnt`); the writing end
has none.

| Item | Value |
|---|---|
| buffer | 16 KiB (`PIPE_SIZE`), pageable kernel memory, allocated with the reading end and kept with it in its pool cache (`pipe_rd_cache`) |
| big buffer | 64 KiB (`BIG_PIPE_SIZE`), taken when a write larger than 16 KiB finds the buffer empty, while fewer than 32 pipes (`kern.pipe.maxbigpipes`) have one |
| atomic writes | up to 512 bytes (`PIPE_BUF`): such a write waits until it fits whole, so writers' data never interleaves |
| lock | one mutex (`pipe_lock`) shared by both ends |

**Locking.**  The shared mutex protects the state and the counters.
Copying data to or from user space may fault and sleep, so it happens
with the mutex dropped, under a long-term per-pipe lock
(`pipelock()`, the `PIPE_LOCKFL` flag with the condition variable
`pipe_lkcv`), which serialises readers among themselves and writers
among themselves.  Readers wait on `pipe_rcv`, writers on `pipe_wcv`.

**Reading** (`pipe_read()`) copies what is in the buffer, up to the
request; with nothing there it returns 0 if the write end is closed
(`PIPE_EOF`), `EAGAIN` if non-blocking, else sleeps.  **Writing**
(`pipe_write()`) fails with `EPIPE` and raises `SIGPIPE` if the read
end is closed, copies as much as fits, wakes readers, and sleeps for
space for the rest.  Each read and write notifies select, poll and
kqueue waiters (`pipeselwakeup()`), and sends `SIGIO` to the owner if
`O_ASYNC` is set.

**Closing** an end (`pipeclose()`) sets `PIPE_EOF` on both, wakes
everyone, waits for operations in progress to leave (`pipe_busy`,
`pipe_draincv`), and frees the structure when the peer is gone too.

## FIFOs

A FIFO (`mkfifo(2)`) is a vnode whose operations are fifofs's
(`sys/miscfs/fifofs/fifo_vnops.c`).  Its data path is a pair of
connected local stream sockets, created on the first open
(`socreate(AF_LOCAL, SOCK_STREAM)` twice and `unp_connect2()`), so
reads and writes are socket receives and sends; the per-vnode
`struct fifoinfo` counts readers and writers.

**Opening** follows POSIX:

- a read-only open waits until a writer is present, or with
  `O_NONBLOCK` succeeds at once;
- a write-only open waits until a reader is present, or with
  `O_NONBLOCK` fails with `ENXIO`;
- generation counters (`fi_rgen`, `fi_wgen`) let a waiting opener
  notice a peer that came and went while it slept.

The last close of both sides frees the sockets; the data does not
survive the FIFO being closed by everyone.

## select and poll

Every file type and driver implements `fo_poll` or `d_poll`: report
which of the asked events are ready now, and if none, record the
caller with `selrecord(l, &sc->sc_rsel)` on a `struct selinfo`.  When
the state changes, the driver calls `selnotify(&sc->sc_rsel, events,
hint)`, which wakes the recorded LWPs and also activates the knotes
hanging on the same `selinfo` (`sel_klist`).  `select(2)` and
`poll(2)` (`sys/kern/sys_select.c`) loop over the descriptors calling
`fo_poll`, sleep if nothing is ready, and on wake-up scan again; each
call costs time proportional to the number of descriptors.

## kqueue

A **kqueue** is a descriptor (`kqueue(2)`) holding registrations;
`kevent(2)` changes them and collects events in one call.  A
registration is a **knote** (`struct knote`, `sys/sys/event.h`),
identified by `(ident, filter)` within its kqueue:

- `kn_kevent`: the user's view: `ident`, `filter`, `flags`, `fflags`,
  `data`, `udata`;
- `kn_link`: on the descriptor's list (`ff_knlist` for filters on
  descriptors) or in the file table's hash (`fd_knhash`, for process,
  signal, timer and user knotes);
- `kn_selnext`: on the watched object's **klist**;
- `kn_tqe`: on the kqueue's active queue (`kq_head`) when triggered;
- `kn_status`: `KN_ACTIVE` (triggered), `KN_QUEUED` (on the queue),
  `KN_DISABLED`, `KN_DETACHED`, `KN_BUSY` (being scanned),
  `KN_WILLDETACH`, `KN_MARKER`;
- `kn_fop`: the filter's operations.

**Filters** (`struct filterops`): `f_attach` hooks the knote onto the
object (usually `selrecord_knote()` on its `selinfo`, or
`klist_insert()` on a klist of its own), `f_detach` removes it
(`selremove_knote()`), `f_event(kn, hint)` decides whether the knote is ready and fills
`kn_data`, and `f_touch` lets a filter take updates from `kevent()`
itself (timers, user events).  `FILTEROP_ISFD` marks filters whose
ident is a descriptor; `FILTEROP_MPSAFE` those that run without the
kernel lock.  The built-in filters are `EVFILT_READ`, `EVFILT_WRITE`,
`EVFILT_EMPTY` and `EVFILT_VNODE` (all through the file's
`fo_kqfilter`), `EVFILT_PROC` (exit, fork, exec, with `NOTE_TRACK` to
follow children), `EVFILT_SIGNAL`, `EVFILT_TIMER`, `EVFILT_USER` and
`EVFILT_FS`; modules can add more with `kfilter_register()`.

**The life of an event.**

1. **Register**: `kevent()` with `EV_ADD` (`kqueue_register()`) looks
   the knote up, creates it if new, and calls `f_attach`; with the
   file's filter, `fo_kqfilter` replaces the knote's operations with
   the object's own (a pipe's `filt_piperead`, a socket's, a vnode's).
2. **Trigger**: the object, with its own lock held, calls
   `KNOTE(&klist, hint)`; for each knote on the list `f_event` runs,
   and if it says ready, `knote_activate()` sets `KN_ACTIVE` and, unless
   disabled, puts the knote on its kqueue's queue and wakes waiters on
   the kqueue (and anything watching the kqueue itself).
3. **Collect**: `kqueue_scan()` puts a **marker** knote at the tail of
   the queue and takes knotes from the head until it meets its marker,
   so concurrent scanners and re-queued knotes do not loop for ever.
   For each knote it calls `f_event` again (the state may have changed
   since the trigger): one that is no longer ready leaves the queue;
   one that is ready is copied out.  Then `EV_ONESHOT` knotes are
   deleted, `EV_CLEAR` knotes have their state reset (edge-triggered),
   `EV_DISPATCH` knotes are disabled, and the rest stay queued
   (level-triggered).
4. **Remove**: `EV_DELETE`, closing the descriptor (`knote_fdclose()`),
   or the object going away (a vnode revoked, a process exiting) calls
   `f_detach`.

**Locks.**  Three locks cover a knote, as `sys/sys/event.h` marks per
field: the file table's `fd_lock` for the descriptor lists, the
kqueue's spin lock `kq_lock` for its queue and the status bits, and the
**object's** lock for the klist (the pipe's mutex, the socket's lock,
the vnode's interlock), which `KNOTE()` callers hold.  A knote being
worked on outside `kq_lock` is marked **in flux** (`kn_enter_flux()`),
and detaching waits until it has left flux (`kn_wait_flux()`).
`f_event` therefore runs with the object's lock held when called from
`KNOTE()`, which callers mark by passing `NOTE_SUBMIT` in the hint, and
takes the lock itself when called from a scan.

**Process events.**  `knote_proc_exec()`, `knote_proc_fork()` and
`knote_proc_exit()` (called from exec, fork and exit) deliver
`NOTE_EXEC`, `NOTE_FORK` and `NOTE_EXIT`; with `NOTE_TRACK` a fork
attaches a new knote to the child and reports `NOTE_CHILD`.

## epoll

`epoll_create1(2)`, `epoll_ctl(2)` and `epoll_wait(2)`
(`sys/kern/sys_epoll.c`, from FreeBSD's Linux emulation) are built on
kqueue: an epoll descriptor is a kqueue, and each registration becomes
one or two knotes (`epoll_to_kevent()`):

| epoll | kqueue |
|---|---|
| `EPOLLIN`, `EPOLLRDNORM` | `EVFILT_READ` |
| `EPOLLOUT`, `EPOLLWRNORM` | `EVFILT_WRITE` |
| `EPOLLET` (edge-triggered) | `EV_CLEAR` |
| `EPOLLONESHOT` | `EV_DISPATCH` (disabled after one event, re-armed by `EPOLL_CTL_MOD`) |
| `EPOLLRDHUP` | `EV_EOF` |
| an empty event mask | `EVFILT_READ` added disabled |

The user's 64-bit data travels in the knote's extension fields
(`kext_data`), with the epoll and target descriptors (`kext_epfd`,
`kext_fd`).  `epoll_wait` collects kevents and turns them back
(`kevent_to_epoll()`).  Since an epoll descriptor may watch another,
`epoll_ctl` refuses to create a loop or a nesting deeper than 5
(`epoll_check_loop_and_depth()`).  `eventfd(2)` and `timerfd_create(2)`
(`sys_eventfd.c`, `sys_timerfd.c`) are descriptors made to be watched
this way.

## Rules

1. Copy to or from user space only with the pipe's mutex dropped and
   the pipe locked with `pipelock()`.
2. A driver that supports polling supports kqueue too: one `selinfo`
   per direction, `selrecord()` in `d_poll`, `selrecord_knote()` in the
   filter's attach, `selnotify()` on every state change.
3. `KNOTE()` is called with the object's lock held and `NOTE_SUBMIT`
   in the hint; `f_event` takes the lock only when `NOTE_SUBMIT` is
   absent, and never sleeps.
4. `f_event` reports the object's current state; never rely on a
   trigger having been seen.
5. An object that goes away first detaches or marks its knotes (EOF,
   `NOTE_REVOKE`), never leaves them pointing at freed memory.

## Source pointers

- `sys/kern/sys_pipe.c`, `sys/sys/pipe.h`
- `sys/miscfs/fifofs/fifo_vnops.c`
- `sys/kern/sys_select.c` (`selrecord`, `selnotify`), `sys/sys/selinfo.h`
- `sys/kern/kern_event.c` (`kqueue_register`, `kqueue_scan`, `knote`,
  `knote_activate`, `knote_fdclose`, the process filter),
  `sys/sys/event.h`
- `sys/kern/sys_epoll.c`, `sys_eventfd.c`, `sys_timerfd.c`
- pipe(2), mkfifo(2), select(2), poll(2), kqueue(2), epoll(2),
  kfilter_register(9), select(9)
