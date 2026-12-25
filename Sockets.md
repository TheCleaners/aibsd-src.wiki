*Part B6, chapter 4 (The kernel: networking) · previous: [The IP stack](The-IP-stack) · [contents](Home) · next: [Kernel RPC](Kernel-RPC)*

# Sockets

The socket layer sits between the system calls and the protocols.  A
socket is a file (`DTYPE_SOCKET`, with `soo_read`, `soo_poll` and the
rest in `sys/kern/sys_socket.c`) whose object is a `struct socket`; the
socket owns two **socket buffers**, one per direction, and points to
the protocol's control block (`so_pcb`: an `inpcb` for TCP and UDP, an
`unpcb` for local sockets).  The layer queues data, waits for space or
data, enforces the buffer limits, and leaves everything about the wire
to the protocol, which it reaches through the protocol switch.

## Two descriptions of a socket

What a call may do with a socket depends on two things kept in
different places:

- **What the protocol is**, fixed for the socket's life, in the flags
  of its protocol switch entry (`pr_flags`, `sys/sys/protosw.h`).  The
  ones that decide connection behaviour:

  | Flag | Meaning | Set for |
  |---|---|---|
  | `PR_CONNREQUIRED` | data moves only over a connection | TCP, DCCP, SCTP's stream sockets; local `SOCK_STREAM` and `SOCK_SEQPACKET` |
  | `PR_LISTEN` | the protocol supports `listen` and `accept` | the same |
  | `PR_ATOMIC` | each send is one record, never split | UDP, raw, routing, local `SOCK_DGRAM` |
  | `PR_ADDR` | each record carries the sender's address | the connectionless ones |
  | `PR_RIGHTS` | records can carry open files (`SCM_RIGHTS`) | local sockets |

  The protocol tables are `sys/netinet/in_proto.c`,
  `sys/kern/uipc_proto.c` and their siblings per family.
- **What state this socket is in**, in `so_state`
  (`sys/sys/socketvar.h`), which the protocol changes as connections
  come and go through `soisconnecting()`, `soisconnected()`,
  `soisdisconnecting()` and `soisdisconnected()`
  (`sys/kern/uipc_socket2.c`): `SS_ISCONNECTED`, `SS_ISCONNECTING`,
  `SS_ISDISCONNECTING`, and the two half-closes `SS_CANTSENDMORE` and
  `SS_CANTRCVMORE`.  A listening socket is marked in its options
  instead, `SO_ACCEPTCONN`.

"Connected" means different things for the two kinds of protocol.  For
a protocol with `PR_CONNREQUIRED` it is a connection, made once:
`soconnect()` refuses a second one with `EISCONN`.  For a
connectionless protocol it is only a default peer: `connect` on a UDP
socket sets the destination for `send` and filters what is received,
and connecting again replaces it (the old one is dropped with
`sodisconnect()`).

The send and receive paths read both descriptions.  `sosend()` fails
with `EPIPE` once `SS_CANTSENDMORE` is set; without `SS_ISCONNECTED` it
fails with `ENOTCONN` for a protocol that needs a connection and with
`EDESTADDRREQ` for one that does not, when no address comes with the
data.  `soreceive()` returns end of file once `SS_CANTRCVMORE` is set
and the buffer is empty, and `ENOTCONN` for an unconnected socket of a
protocol that needs a connection.

## shutdown

`shutdown(2)` half-closes a socket (`soshutdown()`,
`sys/kern/uipc_socket.c`).  The two directions are different
operations:

- **Reading** (`SHUT_RD`) is the socket layer's alone: `sorflush()`
  sets `SS_CANTRCVMORE` and wakes readers (`socantrcvmore()`), then
  releases the receive buffer: its queued data is freed (for a protocol
  with `PR_RIGHTS`, the files in queued messages are released through
  the domain's `dom_dispose`), and the buffer's fields, its size limit
  included, are cleared.  From then on every arrival finds no room and
  is dropped, so the socket queues nothing more.
- **Writing** (`SHUT_WR`) is the protocol's: `pr_shutdown` sets
  `SS_CANTSENDMORE` (`socantsendmore()`) and does whatever ending the
  data stream means for the protocol.  TCP moves its state machine on
  (`tcp_usrclosed()`) and sends a FIN after the queued data.  A local
  stream or seqpacket socket marks its peer `SS_CANTRCVMORE`, so the
  peer reads end of file.  UDP and raw sockets only refuse further
  sends.

POSIX makes `shutdown` fail with `ENOTCONN` on a socket that is not
connected.  `soshutdown()` takes "not connected" as none of
`SS_ISCONNECTED`, `SS_ISCONNECTING` and `SS_ISDISCONNECTING`, and then
splits by the protocol:

- **A socket of a protocol that needs a connection, not listening, and
  not connected** is left as it is and gets `ENOTCONN`.  Shutting it
  down would leave a socket that can no longer connect, for no
  purpose.
- **Every other unconnected socket** -- datagram, raw and routing
  sockets, whose protocols lack `PR_CONNREQUIRED`, and listening
  sockets -- is shut down as asked, and the call then reports
  `ENOTCONN`.  Programs rely on the effect:
  - a socket used only to send (a raw socket for `ping`, a routing
    socket, the network sockets `syslogd -s` keeps only for sending)
    is shut for reading so that nothing queues on it.  Such a program treats `ENOTCONN` as success;
  - `shutdown` of a listening socket sets `SS_CANTRCVMORE`, which ends
    a thread waiting in `accept()` on the same socket with
    `ECONNABORTED`; on a datagram socket it ends a thread waiting in
    `recv()` with end of file.

The test of the protocol flag, not of the socket type, is what puts raw
and routing sockets with UDP: none of them needs a connection, though
only UDP is `SOCK_DGRAM`.  `tests/lib/libc/sys/t_shutdown.c` checks
each kind, including that the shutdown took effect (a `recv` returns
end of file) where `ENOTCONN` is reported.

## The end of a connection

A socket has two owners: the descriptor and the protocol's control
block.  The one that leaves last frees it.  `soclose()` sets
`SS_NOFDREF`, the protocol's detach clears `so_pcb`, and both call
`sofree()`, which does nothing until both are true.  A connection that
is complete and waiting on a listener's accept queue is not freed even
then, since `select` may already have announced it.

So close(2) on an established TCP socket does not end the connection.
TCP (`tcp_disconnect1()`) drops
what was received and not read, moves its state on
(`tcp_usrclosed()`), and sends the rest and a FIN.  The descriptor is
gone and `soclose()` has returned, but the socket lives on for as long
as TCP needs it: through `FIN_WAIT_1` and `FIN_WAIT_2` until its FIN is
acknowledged and the other side's has come.  A connection in
`FIN_WAIT_2` whose process has gone would wait for ever for a peer that
never closes, so it gets the 2MSL timer with the idle time
(`t_maxidle`) as well; the comment in `tcp_input.c` notes that this is
contrary to the specification.

**TIME_WAIT can be kept without a socket.**  With
`net.inet.tcp.vtw.enable` (`net.inet6.tcp6.vtw.enable` for IPv6) a
small record takes over (`vtw_add()`), and the control block is
freed at once.

```mermaid
stateDiagram-v2
  %% level: 3. Parent: what does an outgoing packet pass (The IP stack). Children: none.
  %% code: sys/netinet/tcp_usrreq.c tcp_disconnect1, tcp_usrclosed; sys/netinet/tcp_input.c ACK of our FIN, FIN processing; sys/netinet/tcp_timer.c tcp_timer_2msl; sys/netinet/tcp_subr.c tcp_close
  state "socket freed (sofree)" as FREED
  ESTABLISHED --> FIN_WAIT_1: close, tcp_usrclosed
  ESTABLISHED --> CLOSE_WAIT: peer's FIN
  CLOSE_WAIT --> LAST_ACK: close, tcp_usrclosed
  FIN_WAIT_1 --> FIN_WAIT_2: our FIN acknowledged
  FIN_WAIT_1 --> CLOSING: peer's FIN first
  FIN_WAIT_2 --> TIME_WAIT: peer's FIN
  CLOSING --> TIME_WAIT: our FIN acknowledged
  LAST_ACK --> FREED: our FIN acknowledged, tcp_close
  TIME_WAIT --> FREED: TCPT_2MSL, tcp_close
  FIN_WAIT_2 --> FREED: TCPT_2MSL after t_maxidle without the peer
```

*Level 3 ([diagrams](Diagrams)).  What keeps a TCP connection alive
after close(2)?*  Every way ends in `tcp_close()`, except that
`vtw_add()` may take over `TIME_WAIT`.  With the descriptor gone
(`SS_NOFDREF`), `tcp_close()` is also what frees the socket; before
close(2) it only cuts the connection off.

## Passing descriptors

Local sockets carry open files as `SCM_RIGHTS` control messages; how
they are converted on sending and installed on receiving is in
[Files, descriptors and device nodes](Files-descriptors-and-device-nodes#passing-descriptors-over-a-local-socket).

## The socket and its lock

`struct socket` (`sys/sys/socketvar.h`) holds the type and options,
the state (`so_state`, above), the protocol (`so_proto`, its `protosw`)
and control block, the two buffers `so_snd` and `so_rcv`, the pending
error (`so_error`, `so_rerror`), the owner for `SIGIO` (`so_pgid`), the
accept queues, an optional upcall for kernel users (the
[NFS server](The-NFS-server#from-the-socket-to-a-reply) is told of
arriving requests this way), and the creator's
credentials.  Sockets come from a pool cache; `socreate()` makes one
and calls the protocol's `pr_attach`.

**The lock is a pointer.**  `so_lock` points to a mutex that may be
shared with other sockets and with the protocol's own structures, and
it may change while the socket lives (rules in the comment at the top
of `sys/kern/uipc_socket2.c`):

- `solock(so)` takes the mutex `so_lock` points to, then checks that
  the pointer still points there, and retries if it moved meanwhile.
- Only a thread holding the current lock may change the pointer, after
  `membar_release()`; `solockreset()` then wakes every waiter on the
  socket's condition variables so they wait again under the new lock.
- A lock a socket has ever pointed to stays valid until the socket is
  gone, since other threads may still be trying to take it.
- A socket on a listening socket's accept queues shares that socket's
  lock.

Which lock a socket gets is the protocol's choice.  **TCP, UDP and raw
IP sockets all use `softnet_lock`** (`sosetlock()`), one mutex for every
Internet socket in the system, which is also what the protocol soft
interrupts take; the PCB tables and `tcpcb`s are protected by it.
**Local sockets** (`sys/kern/uipc_usrreq.c`) are finer: datagram
sockets and listening stream sockets use the global `uipc_lock`, a
connected stream pair shares one lock of its own, and a connection in
progress moves the connecting socket to `uipc_lock` until it is
complete and back after.  That a pointer, not a mutex, is the lock is
what makes these changes possible.

## Socket buffers

A `struct sockbuf` is a chain of records (`sb_mb`, linked by
`m_nextpkt`; `sb_lastrecord` and `sb_mbtail` keep appends O(1)) with
its accounting and limits:

| Field | Meaning |
|---|---|
| `sb_cc` | bytes of data in the buffer |
| `sb_hiwat` | the buffer's size: data beyond it does not fit |
| `sb_mbcnt` / `sb_mbmax` | memory of the mbufs and clusters holding the data, and its limit (twice `sb_hiwat`), so that many small mbufs cannot pin much memory |
| `sb_lowat` | low-water mark: how much data (receive) or space (send) makes the buffer "ready" for poll and kqueue |
| `sb_timeo` | `SO_RCVTIMEO` / `SO_SNDTIMEO` |
| `sb_flags` | `SB_LOCK`, `SB_NOTIFY` (someone waits), `SB_ASYNC` (send `SIGIO`), `SB_UPCALL`, `SB_KNOTE`, `SB_AUTOSIZE` |
| `sb_sel` | the selinfo for poll and kqueue |

`sbspace()` is the room left by both measures.  A record in a buffer of
a protocol with `PR_ADDR` starts with an `MT_SONAME` mbuf (the
sender's address), followed by `MT_CONTROL` mbufs (ancillary data) and
the data; `sbappendaddr()`, `sbappendcontrol()`, `sbappendrecord()`
build records, `sbappend()` / `sbappendstream()` add to a byte stream,
`sbdrop()` removes acknowledged or consumed data.

**Sizes.**  `SO_SNDBUF` and `SO_RCVBUF` set `sb_hiwat` through
`sbreserve()`, which refuses more than `kern.sbmax` (256 KiB by default)
scaled down for mbuf overhead, and charges the size to the user's
`RLIMIT_SBSIZE` (`chgsbsize()`).  TCP grows the receive buffer of a
socket with `SB_AUTOSIZE` as the window fills, within
`net.inet.tcp.recvbuf_max`.

**Two locks.**  The socket lock protects the buffer's fields and is
held for any change.  `SB_LOCK`, taken with `sblock()` and released with
`sbunlock()`, is a long-term lock on the buffer's *data queue*, held
across sleeps for a whole `sosend()` or `soreceive()`: it keeps a second
sender from interleaving its data with the first's, and a second
reader from taking data the first is copying out.  The socket lock is
dropped during copies to and from user space (`uiomove()`), which may
fault and sleep; `SB_LOCK` is what still excludes the others then.

## Listening and accepting

`listen()` sets `SO_ACCEPTCONN` and the queue limit `so_qlimit`, the
backlog capped at `somaxconn` (`SOMAXCONN`, 128).  A protocol that sees
a connection attempt calls `sonewconn(head, soready)`, which creates a
socket for it, sharing the head's lock, and puts it on:

- `so_q0`, the **incomplete** connections, until the handshake is done
  (`soisconnected()` moves it on), or directly
- `so_q`, the **completed** connections that `accept()` takes from.

When the two queues together exceed one and a half times
`so_qlimit`, `sonewconn()` refuses (an accept filter, accept_filter(9),
may first release the oldest connection it holds).  TCP keeps its
half-open connections in the SYN cache instead of `so_q0` and creates
the socket only when the handshake completes
([The IP stack](The-IP-stack#tcp-and-udp)).  Sockets still queued when
the listening socket is closed are aborted.

## Sending

`sosend()` (`sys/kern/uipc_socket.c`) takes the socket lock and
`sblock(&so->so_snd)`, then loops:

1. Checks the state (`EPIPE`, `ENOTCONN`, `EDESTADDRREQ`, above) and a
   pending `so_error`.
2. Computes the space.  An atomic send (`PR_ATOMIC`: one record) larger
   than the whole buffer fails with `EMSGSIZE`; if the data, or at
   least `sb_lowat` of it for a stream, does not fit, a non-blocking
   socket gets `EWOULDBLOCK` and a blocking one waits in `sbwait()` with
   `SB_LOCK` dropped, then starts over.
3. Builds an mbuf chain from user space: clusters for large amounts,
   small mbufs for little (copied with the socket lock dropped).
4. Passes the chain, the address and any control mbufs to the
   protocol, `pr_send` (`pr_sendoob` for `MSG_OOB`), which queues it in
   the send buffer (TCP, which keeps it for retransmission) or sends it
   at once (UDP).

A stream send may go round several times, giving each piece to the
protocol as space frees; an atomic send is one piece.

## Receiving

`soreceive()` takes the lock and `sblock(&so->so_rcv)`, then:

1. Waits (`sbwait()`) while there is less than `sb_lowat`, or for
   `MSG_WAITALL` less than the whole request, unless an error, end of
   file or a complete record is there, or the call does not block.
2. For a protocol with addresses, takes the `MT_SONAME` mbuf of the
   first record and returns it as the source address.
3. Takes the `MT_CONTROL` mbufs; a domain that passes kernel objects
   in them converts them for the receiving process
   (`dom_externalize`;
   [passing descriptors](Files-descriptors-and-device-nodes#passing-descriptors-over-a-local-socket)).
4. Copies data out, with the socket lock dropped around each
   `uiomove()`, up to the end of the record for a record protocol (the
   rest of a record that does not fit is dropped and `MSG_TRUNC`
   reported) or as far as asked for a stream.  Out-of-band data and
   its mark (`SS_RCVATMARK`, `so_oobmark`) stop a stream read at the
   mark.
5. Frees what was consumed and tells the protocol (`pr_rcvd`), which
   lets TCP open its window again.

## Waking readers and writers

When data arrives or space frees, the protocol calls
`sorwakeup(so)` / `sowwakeup(so)`, which call `sowakeup()` if anyone is
interested.  `sowakeup()` notifies, in one place, every kind of waiter:

- **threads in `sbwait()`**: `cv_broadcast(&sb->sb_cv)`;
- **poll and select**, and **kqueue**: `selnotify(&sb->sb_sel, ...)`,
  which also runs the knotes attached to the buffer.  The kqueue
  filters (`filt_soread`, `filt_sowrite`, `filt_soempty` for
  `EVFILT_EMPTY`, `filt_solisten` for a listening socket's read filter)
  report the amount (`kn_data`), end of file and errors; a read filter
  fires at `sb_lowat` or at `NOTE_LOWAT`'s own mark;
- **`SIGIO`** to `so_pgid` when `O_ASYNC` set `SB_ASYNC`;
- **the upcall** of a kernel user, `so_upcall`, for `SB_UPCALL`.

Since the notification is called with the socket lock held, the
knote filters are called with `NOTE_SUBMIT` and do not lock again.

## Rules for protocol writers

1. Every entry point of `pr_usrreqs` runs with the socket locked,
   except `pr_attach`, which assigns the lock and takes it
   (`sosetlock()` or its own choice).
2. Change `so_state` only through `soisconnecting()`,
   `soisconnected()`, `soisdisconnecting()`, `soisdisconnected()`,
   `socantsendmore()` and `socantrcvmore()`, which wake the right
   waiters.
3. Append to a receive buffer only after checking `sbspace()`; on no
   room, drop the data and call `soroverflow()`, which counts it and,
   for a socket with `SO_RERROR`, reports `ENOBUFS` to the reader.
4. Never sleep while holding the socket lock except through `sbwait()`
   or `sblock()`, which drop it; never copy to user space with it held.
5. A protocol that changes `so_lock` follows the rules above: hold the
   old lock, `membar_release()`, `solockreset()`, keep the old lock
   alive.

## Source pointers

- `sys/kern/uipc_socket.c`, `uipc_socket2.c`, `uipc_syscalls.c`,
  `sys/sys/socketvar.h`, `sys/sys/protosw.h`
- `sys/kern/sys_socket.c` (the file operations),
  `sys/kern/uipc_usrreq.c` (local sockets)
- socket(2), sockopt(9), accept_filter(9)
