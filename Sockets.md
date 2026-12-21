*Part B6, chapter 4 (The kernel: networking) · previous: [The IP stack](The-IP-stack) · [contents](Home) · next: [Kernel RPC](Kernel-RPC)*

# Sockets

*Status: partial — connection state and shutdown are written; the
rest of the scope below is [todo].*

The socket layer between system calls and protocols: `struct socket`,
socket buffers and their locking, the protocol switch (`protosw`),
`soreceive` and `sosend`, and how socket events reach poll and kqueue.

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

## Passing descriptors

Local sockets carry open files as `SCM_RIGHTS` control messages; how
they are converted on sending and installed on receiving is in
[Files, descriptors and device nodes](Files-descriptors-and-device-nodes#passing-descriptors-over-a-local-socket).

## Not yet written

[todo: `struct socket` and its lock (shared with the protocol control
block), socket buffers and their limits, the accept queues
(`so_q0`/`so_q`), `sosend`/`soreceive` in detail, how socket events
reach poll and kqueue (`sb_sel`, `filt_soread`), socket options.]

## Source pointers

- `sys/kern/uipc_socket.c`, `uipc_socket2.c`, `uipc_syscalls.c`,
  `sys/sys/socketvar.h`, `sys/sys/protosw.h`
- socket(2), sockopt(9)
