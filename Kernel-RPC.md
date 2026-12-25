*Part B6, chapter 5 (The kernel: networking) · previous: [Sockets](Sockets) · [contents](Home) · next: [Wi-Fi and net80211](Wi-Fi-and-net80211)*

# Kernel RPC

NFS versions 2 and 3 are ONC RPC protocols (RFC 5531, data in XDR,
RFC 4506): each operation is a call message with a transaction ID
(xid), a program, version and procedure number and credentials,
answered by a reply carrying the same xid.  NetBSD's NFS client
carries its own RPC layer, written for NFS alone and living in
`sys/nfs`: it builds calls as mbuf chains, sends them on one kernel
socket per mount, matches replies by xid, and retransmits on its own
timers with round-trip estimates and a congestion window.  This
chapter describes that layer; what the client does with the replies
is in [The NFS client](The-NFS-client).  A second, much smaller RPC
client is used at boot to find a diskless root.

## Requests and XDR in mbufs

An NFS operation (`nfs_readrpc()`, `nfs_lookup()`, ...) builds its
arguments with the `nfsm_*` macros of `sys/nfs/nfsm_subs.h`:
`nfsm_build()` appends XDR words to the current mbuf, adding a new one
when it is full, and `nfsm_dissect()` reads them back from a reply,
pulling up across mbuf boundaries.  XDR is big-endian, 4-byte aligned
and padded (`nfsm_rndup()`); `txdr_unsigned()` and `fxdr_unsigned()`
convert words.  The macros share local variables declared by the
caller (`mb`, `bpos`, `md`, `dpos`) and jump to a label `nfsmout` on
error, so they can only be used inside functions written for them.

`nfs_request()` (`sys/nfs/nfs_clntsocket.c`) takes the argument chain
and puts the RPC header in front (`nfsm_rpchead()`): a new xid
(`nfs_getxid()`, an atomic counter started at a random value), the
program and version, the procedure, and AUTH_UNIX credentials (user
and group IDs and up to `nm_numgrps` groups, 16 by default).  On a
stream socket it adds a 4-byte **record mark** with the length and the
last-fragment bit.  The request is described by a `struct nfsreq`: the
chain to send, the xid, the procedure, retry and retransmit counts,
the measured RTT, and the LWP that waits for it.

## Sending, waiting and matching

Every outstanding request of every mount is on one global queue,
`nfs_reqq`, under `nfs_reqq_lock`.  `nfs_request()` puts the request
there, then sends a copy of the chain (`nfs_send()`) unless a UDP
mount's congestion window is full, in which case the timer sends it
later.  Sends on a TCP connection are serialized by the mount's **send
lock** (`nfs_sndlock()`), so that records are not interleaved.

The waiting LWP then calls `nfs_reply()`.  Only one LWP per mount
reads the socket at a time, under the mount's **receive lock**
(`nfs_rcvlock()`); it receives the next reply (`nfs_receive()`: a
datagram, or on TCP a record mark and then the record), looks up the
xid on the queue, attaches the reply to whichever request it belongs
to, and releases the lock.  If the reply was its own it returns;
otherwise it loops, and the LWP whose reply arrived finds its
`r_mrep` set when it next takes the lock (`EALREADY`) and returns
without reading.  Replies that match no request (duplicates after a
retransmission) are dropped.

Back in `nfs_request()` the request is taken off the queue, the
RPC-level status and verifier are checked, and the NFS status is
mapped to an errno (`NFSERR_NOENT` to `ENOENT`, `NFSERR_STALE` to
`ESTALE` with the name cache purged for the node, ...).  NFSv3
`NFSERR_TRYLATER` (the server is busy, or a file is being fetched from
tape) is retried after a delay doubling from 1 to 60 seconds, with a
new xid as RFC 1813 requires.  The credential choice for READ, WRITE
and COMMIT is covered in
[The NFS client](The-NFS-client#credentials-on-buffers-and-where-they-went).

```mermaid
flowchart TD
  %% level: 2. Parent: the level 1 map (Diagrams). Child: what happens to other waiters when the connection breaks (below).
  %% code: sys/nfs/nfs_bio.c nfs_strategy, nfs_asyncio, nfs_doio; sys/nfs/nfs_clntsocket.c nfs_request, nfs_reply, nfs_receive; sys/nfs/nfs_socket.c nfs_sndlock, nfs_rcvlock, nfs_timer
  P["process: VOP_*"] --> RQ["nfs_request()"]
  PG["page cache, genfs"] --> ST["nfs_strategy()"]
  ST -->|"asynchronous: nfs_asyncio"| IOD["nfsiod threads"]
  ST -->|synchronous| DO["nfs_doio()"]
  IOD --> DO
  DO --> RQ
  RQ -->|"nfs_reqq_lock"| Q[("nfs_reqq: all requests of all mounts")]
  RQ -->|"send lock (TCP)"| SO["nm_so"]
  RQ --> RP["nfs_reply()"]
  RP -->|"receive lock: one reader per mount"| SO
  RP -->|"finds the owner by xid, sets r_mrep"| Q
  T["nfs_timer() callout"] -->|"UDP: resends; TCP: counts r_rexmit"| Q
  T -->|"UDP"| SO
```

*Level 2 ([diagrams](Diagrams)).  Who reads the NFS socket, and who
sends?*  There is no receiving thread: one of the waiters reads for all.
The timer sends only on UDP.

## Timers, retransmission and congestion

One callout, `nfs_timer()`, runs every 5 ms (`NFS_TICKINTVL`, at least
one tick) while requests are outstanding, and walks the whole queue.
For each request that has been sent and not answered it advances
`r_rtt` and compares it with the request's **retransmit timeout**:

- Procedures are grouped in **timer classes** (`nfs_proct[]`): 1 for
  GETATTR and ACCESS, 2 for LOOKUP, 3 for READ, READLINK and READDIR,
  4 for WRITE, 0 for the rest.  Each class of each mount keeps a
  smoothed RTT and mean deviation (`nm_srtt[]`, `nm_sdrtt[]`, gains
  1/8 and 1/4 as in TCP), updated from every reply to a request sent
  only once.  The timeout of classes 1 to 4 is computed from them
  (`NFS_RTO()`); class 0, and every class with the `-d` mount option
  (`NFSMNT_DUMBTIMR`), uses the fixed `timeo` of the mount (default
  3 s).
- After each timeout the mount's `nm_timeouts` grows and the timeout
  is multiplied by 2, 4, ... up to 256, capped at 60 s; any matched
  reply resets it.

On UDP the timer **retransmits** the same chain with the same xid
(the server's [duplicate request cache](The-NFS-server#the-duplicate-request-cache) recognizes it), halves the
congestion window and stops timing that request (an RTT sample from a
retransmitted request is ambiguous, Karn's rule).  The **congestion
window** (`nm_cwnd`, scaled by 256, from 1 up to 32 requests) limits
how many requests a UDP mount has outstanding; it grows by about one
request per window of replies, as TCP's does (Jacobson, SIGCOMM 1988).
On TCP nothing is resent by the timer: the transport retransmits, and
requests are sent again only after a reconnect (`nfs_reconnect()`,
which marks every request of the mount for resending).

**Giving up.**  After `nm_deadthresh` retransmissions (9 by default)
the user sees
"server not responding" on the terminal of the waiting process, and
"is alive again" after the next reply.  A hard mount (the default)
never gives up.  A soft mount (`-s`) stops after `retrans` tries
(default 10) and the request fails; an interruptible mount (`-i`)
lets SIGINT, SIGTERM, SIGKILL, SIGHUP and SIGQUIT end the wait with
`EINTR`.  Sockets are given receive timeouts so that a waiting LWP
looks at these conditions regularly instead of sleeping forever in
`soreceive()`.

## Transports

mount_nfs(8) uses TCP by default (`-T`; `-u` for UDP).  The client
socket (`nfs_connect()`) binds to a reserved port (mount_nfs asks for
one by default), sets `SO_KEEPALIVE` and `TCP_NODELAY` on TCP, and reserves
socket buffer space for a few requests of the mount's read and write
size.  On TCP a broken connection makes `nfs_receive()` reconnect,
and the requests of the mount are sent again, each by its own waiter
([below](#a-connection-that-breaks)).

### A connection that breaks

There are two reasons to reconnect.  The socket reports an error or its
end.  Or it reports nothing: on TCP `nfs_timer()` sends nothing but
counts `r_rexmit`, and when that reaches the mount's `nm_retry` the
reader gives up on the connection itself (`EPIPE`); a server that
accepted a request and then died would otherwise be waited for as long
as TCP cares to.

`nfs_reconnect()` runs under the send lock.  It closes the old socket,
connects until that works (once a second), and marks every request of
the mount `R_MUSTRESEND`.  It sends none of them.  Each waiter sends
its own when it next gets into `nfs_receive()`, and for that it needs
the receive lock.  So after a reconnect the requests go out one by one,
each after the reply to the one before.  A request sent again keeps its
xid, so that the server can tell a repeat.

`nfs_disconnect()` sets `nm_so` to NULL first: whoever finds it so
knows that a reconnect is due, or that the mount is going away
(`NFSMNT_DISMNT`).

```mermaid
sequenceDiagram
  %% level: 3. Parent: who reads the NFS socket, and who sends (above). Children: none.
  %% code: sys/nfs/nfs_clntsocket.c nfs_reply, nfs_receive; sys/nfs/nfs_socket.c nfs_reconnect, nfs_disconnect, nfs_send, nfs_rcvlock
  participant A as LWP A
  participant B as LWP B
  participant S as server
  A->>S: nfs_send, xid 1
  B->>S: nfs_send, xid 2
  A->>A: nfs_rcvlock: A reads for the mount
  B->>B: nfs_rcvlock: sleeps
  S--xA: connection lost (or r_rexmit reached nm_retry)
  A->>A: nfs_sndlock, nfs_reconnect: nm_so = NULL, close
  A->>S: nfs_connect, once a second until it works
  A->>A: all requests of the mount: R_MUSTRESEND
  A->>S: nfs_send, xid 1 again
  A->>A: nfs_sndunlock
  S-->>A: reply to xid 1
  A->>A: nfs_rcvunlock
  B->>B: gets the receive lock, sees R_MUSTRESEND
  B->>S: nfs_send, xid 2 again
  S-->>B: reply to xid 2
```

*Level 3 ([diagrams](Diagrams)).  What happens to other waiters when
the NFS connection breaks?*  A repairs the connection for all but sends
only its own request.  The xids stay the same, since the server may
have executed the first copies.

## Locks and the kernel lock

| Lock | Protects |
|---|---|
| `nfs_reqq_lock` | the global request queue, the reply pointers of its requests |
| `nm_lock` and `NFSMNT_SNDLOCK` / `NFSMNT_RCVLOCK` | the per-mount send and receive locks (flags with condition variables, interruptible on `intr` mounts) |
| `solock(so)` | the socket, taken by the timer around a retransmission |

The design serializes more than the network needs: one queue and one
timer walk all requests of all mounts, one LWP per mount receives at a
time, and the socket is an Internet socket, so every send and receive
takes the shared `softnet_lock` ([Sockets](Sockets#the-socket-and-its-lock)).
The NFS file system is also not marked MP-safe, so the VFS calls that
lead here run under the kernel lock.  An MP-safe kernel RPC, ported
from FreeBSD, is part of the [Roadmap's](Roadmap#phase-4--depth)
distributed storage track (K17) and its work on retiring the kernel
lock.

## The boot-time RPC client

A diskless kernel needs RPC before any file system is mounted:
`sys/nfs/krpc_subr.c` holds a minimal UDP client, `krpc_call()`, and
`krpc_portmap()` to ask a server's portmapper for a port.
`nfs_boot_init()` (`nfs_boot.c`) first configures the interface by
DHCP or BOOTP (`nfs_bootdhcp.c`), the bootparams protocol
(`nfs_bootparam.c`, which uses `krpc_call()` to ask `rpc.bootparamd`),
or static settings (`nfs_bootstatic.c`); amd64's GENERIC has DHCP and
bootparams.  Then it asks the server's `mountd` for the root file
handle (`md_mount()`) and mounts it.  `nfs_boot_sendrecv()` resends
with a delay growing by one second up to 5 s, and gives up after 30 s.

## Rules

1. Build and parse messages only with the `nfsm_*` macros and inside a
   function laid out for them; every path out of a parse goes through
   `nfsmout` and frees the reply.
2. A procedure that is not idempotent must stay correct when the
   server sees it twice: a lost reply makes the client resend, and only
   the server's duplicate request cache hides it.
3. Do not sleep holding `nfs_reqq_lock`; the timer takes it every few
   milliseconds.
4. Give every new procedure a timer class in `nfs_proct[]`.

## Source pointers

- `sys/nfs/nfs_clntsocket.c` (`nfs_request()`, `nfs_reply()`,
  `nfs_receive()`, `nfs_sndlock()`), `sys/nfs/nfs_socket.c`
  (`nfs_connect()`, `nfs_send()`, `nfs_timer()`, `nfs_rcvlock()`,
  `nfs_sigintr()`)
- `sys/nfs/nfs_subs.c` (`nfsm_rpchead()`, `nfs_getxid()`),
  `sys/nfs/nfsm_subs.h`, `sys/nfs/xdr_subs.h`, `sys/nfs/rpcv2.h`,
  `sys/nfs/nfs.h` (constants, `struct nfsreq`), `sys/nfs/nfs_var.h`
  (`NFS_RTO()`)
- `sys/nfs/krpc_subr.c`, `sys/nfs/nfs_boot.c`, `nfs_bootdhcp.c`,
  `nfs_bootparam.c`, `nfs_bootstatic.c`
- mount_nfs(8), nfsstat(1) (`rpcrequests`, `rpcretries`,
  `rpctimeouts`)
- RFC 5531 (ONC RPC), RFC 4506 (XDR), RFC 1813 (NFS version 3)
