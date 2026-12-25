*Part B5, chapter 10 (The kernel: files and storage) · previous: [The NFS client](The-NFS-client) · [contents](Home) · next: [vnd, cgd and fss](Disk-pseudo-devices)*

# The NFS server

NetBSD's NFS server answers NFSv2 and NFSv3 requests in the kernel
(`sys/nfs/`).  User processes lend it what it cannot make itself: the
threads it runs on, the sockets it reads, and the list of what it may
serve to whom.  The protocol is stateless: every request names its
file by a **file handle**, and the server keeps no record of which
client has which file open.  What the server does keep, a cache of
recent requests and a queue of NFSv2 writes waiting to be merged, lives
in memory only.

The client side, with the caching rules that decide what reaches the
server, is [The NFS client](The-NFS-client); the RPC layer shared by
both is [Kernel RPC](Kernel-RPC).

## The pieces

| Part | Source | Does |
|---|---|---|
| nfsd(8) | `usr.sbin/nfsd` | starts the server threads, opens the sockets, accepts TCP connections and hands every socket to the kernel |
| mountd(8) | `usr.sbin/mountd` | reads exports(5), loads the export lists into the kernel, answers the MOUNT protocol with a first file handle |
| rpcbind(8) | `usr.sbin/rpcbind` | maps RPC program numbers to ports; nfsd and mountd register with it |
| rpc.lockd(8), rpc.statd(8) | `usr.sbin/rpc.lockd`, `rpc.statd` | file locks for clients (NLM) and restart notification, in user space |
| nfssvc(2) | `sys/nfs/nfs_syscalls.c` | the one system call through which the daemons reach the server |
| socket side | `nfs_srvsocket.c` | the upcall, cutting records, sending replies, handing work to threads |
| request cache | `nfs_srvcache.c` | the duplicate request cache |
| procedures | `nfs_serv.c` | one function per NFS procedure; NFSv2 write gathering |
| handles and names | `nfs_srvsubs.c` | file handle to vnode, name lookup |
| exports | `nfs_export.c` | export lists per mount, matching a client's address |

The kernel part is the `nfsserver` module, loaded on the first
nfssvc(2) call, and it also builds as a rump component
(`sys/rump/fs/lib/libnfsserver`).

## Starting and stopping

nfsd(8) starts `-n` worker threads, four by default.  Each calls
`nfssvc(NFSSVC_NFSD)` and does not come back: it runs inside the
kernel, in `nfssvc_nfsd()`, until a signal ends it.  The server's
threads are these user threads; the kernel creates none of its own.
The main thread opens UDP and TCP sockets for IPv4 and IPv6, registers
them with rpcbind, passes each UDP socket with `nfssvc(NFSSVC_ADDSOCK)`,
and then waits in accept(2) and passes every new connection the same
way.  kauth must allow `KAUTH_REQ_NETWORK_NFS_SVC` for both calls.

`nfssvc_addsock()` makes a socket into a `struct nfssvc_sock`
(`sys/nfs/nfs.h`):

- it takes a reference on the open file, so nfsd may close its
  descriptor;
- on TCP it sets `SO_KEEPALIVE` and `TCP_NODELAY`;
- it installs `nfsrv_soupcall()` as the socket's **upcall**
  (`so_upcall` with `SB_UPCALL`, the hook for kernel users of a socket
  described in [Sockets](Sockets#the-socket-and-its-lock)).

Every TCP connection gets its own `nfssvc_sock`; UDP has one for IPv4
and one for IPv6 (`nfs_udpsock`, `nfs_udp6sock`), allocated when the
server initialises.

When the last worker leaves `nfssvc_nfsd()`, it marks the server
`SLP_INIT` and calls `nfsrv_init(true)`: every socket is shut down and
freed, and the request cache is emptied.  A new nfsd that arrives
meanwhile waits on `nfsd_initcv` until this is done.

## From the socket to a reply

```mermaid
flowchart TD
  %% level: 2. Parent: the level 1 map (Diagrams). Child: what the server does with a repeated request (below).
  %% code: sys/nfs/nfs_srvsocket.c nfsrv_soupcall, nfsrv_wakenfsd_locked, nfsrv_rcv, nfsrv_getstream, nfsrv_dorec, nfsdsock_sendreply; sys/nfs/nfs_syscalls.c nfssvc_nfsd; sys/nfs/nfs_socket.c nfs_getreq; sys/nfs/nfs_srvcache.c nfsrv_getcache, nfsrv_updatecache; sys/nfs/nfs_srvsubs.c nfsrv_fhtovp
  NET["socket receive path, socket locked"] -->|"upcall: set SLP_A_NEEDQ"| WAKE["nfsrv_wakenfsd(), nfsd_lock"]
  WAKE -->|"an nfsd is idle: give it the socket, ns_sref + 1"| N["nfsd thread in nfssvc_nfsd()"]
  WAKE -->|"none idle"| PEND[("nfssvc_sockpending")]
  PEND -->|"the next nfsd that finishes a request"| N
  N -->|"SLP_BUSY held: soreceive(), cut records"| REC[("ns_rec: complete records")]
  REC -->|"nfsrv_dorec(): one record; if more are left, wake another nfsd"| N
  N -->|"nfs_getreq(): RPC header, credential"| C{"request cache"}
  C -->|"running already: drop"| N
  C -->|"done, reply kept: resend it"| SEND["nfsdsock_sendreply()"]
  C -->|"new, or safe to repeat: run"| P["procedure, export list read-locked: nfsrv_fhtovp(), VOP_*()"]
  P -->|"nfsrv_updatecache()"| SEND
  SEND -->|"one sender per socket, the others queue on ns_sendq"| SO["socket"]
```

*Level 2 ([diagrams](Diagrams)).  Who carries a request through the
server?*  The upcall only marks the socket and hands it to a thread;
the reading, parsing and work happen in nfsd threads, several of them
on one socket when it holds several requests.

1. **Data arrives.**  The protocol's receive path wakes the socket's
   readers with the socket locked, and `sowakeup()` calls the upcall.
   `nfsrv_soupcall()` sets `SLP_A_NEEDQ` and calls `nfsrv_wakenfsd()`.
   Under `nfsd_lock` that takes an idle nfsd from `nfsd_idle_head`,
   gives it the socket (`nfsd_slp`, one more `ns_sref`) and signals its
   condition variable.  If no nfsd is idle, the socket goes on
   `nfssvc_sockpending` (`SLP_G_DOREC`) and `NFSD_CHECKSLP` is set, so
   the next nfsd that finishes looks there before it sleeps.  Nothing
   is read in the upcall.
2. **Reading.**  The nfsd calls `nfsrv_rcv()`, which takes the socket's
   busy flag (`SLP_BUSY`, a lock that may be held while sleeping) and
   reads all that is there with `soreceive()` and `MSG_DONTWAIT`.  A UDP
   datagram is one record, with the sender's address in front of it in
   an `MT_SONAME` mbuf.  TCP data is appended to `ns_raw`, and
   `nfsrv_getstream()` cuts it into records by the RPC **record mark**:
   a 4-byte word before each fragment holding its length and a
   last-fragment bit.  Fragments are joined until the last one.  A
   record over fixed limits of size or fragment count sets
   `SLP_A_DISCONN`, and `nfsrv_zapsock()` closes the connection.
3. **One request.**  `nfsrv_dorec()` takes the first complete record off
   `ns_rec`.  If more are left, it wakes another nfsd for the same
   socket, so the requests of one connection run in parallel, on as
   many threads as are idle.  `nfs_getreq()` (`nfs_socket.c`) reads the
   RPC header: xid, message type, RPC version 2, program 100003, NFS
   version 2 or 3, the procedure and the credential.  A wrong version
   or an unknown procedure is answered with the RPC error
   (`ERPCMISMATCH`, `EPROGMISMATCH`, `EPROCUNAVAIL`) through the NOOP
   procedure.  NFSv2 procedure numbers are translated to the NFSv3
   numbering (`nfsv3_procid[]`), so one table, `nfsrv3_procs[]`, serves
   both versions, and each function tests `ND_NFSV3` where the
   encodings differ.
4. **Credential.**  An AUTH_UNIX credential carries a user ID, a group
   ID and up to 16 supplementary groups (`RPCAUTH_UNIXGIDS`);
   `nfs_getreq()` makes a kauth credential of them (`nd_cr`).  Other
   flavours are refused (`AUTH_REJECTCRED`, or `AUTH_TOOWEAK` for the
   old 4.4BSD Kerberos flavour, which nfsd(8) declines).  The NULL
   procedure is answered before the credential is read.
5. **The cache** decides whether to run the request, to resend a kept
   reply, or to drop it (below).
6. **Running.**  With the export lists read-locked
   (`netexport_rdlock()`), the procedure's function turns the file
   handle into a vnode, checks permission, calls the vnode operations
   and builds the reply with the `nfsm_*` macros that the client uses
   too ([Kernel RPC](Kernel-RPC#requests-and-xdr-in-mbufs)).
7. **The reply.**  `nfsrv_updatecache()` records the outcome.  On TCP a
   record mark goes in front.  `nfsdsock_sendreply()` sends it; only one
   thread sends on a socket at a time (`SLP_SENDING`), and replies that
   are ready meanwhile wait on `ns_sendq` and are sent by the thread
   already sending, so replies never interleave inside a TCP stream.
   `EPIPE` from the send closes the connection.
8. The nfsd looks for another record on the same socket; when there is
   none it drops its reference and goes idle.

Replies can leave in another order than their requests came; the
client matches them by xid.

## Locks

| Lock | Kind | Protects |
|---|---|---|
| `nfsd_lock` | mutex | the idle and pending lists, `ns_sref`, `ns_gflags`, the write-gathering queues |
| `ns_lock` | mutex per socket | `ns_flags` (`SLP_VALID`, `SLP_BUSY`, `SLP_SENDING`), the send queue |
| `ns_alock` | mutex per socket | `ns_aflags` (`SLP_A_NEEDQ`, `SLP_A_DISCONN`), which the upcall sets |
| `SLP_BUSY` | flag under `ns_lock`, waiters sleep on `ns_cv` | the receive side: `ns_raw`, `ns_frag`, `ns_rec` and the record state |
| `nfsrv_reqcache_lock`, `RC_G_LOCKED` | mutex, and a flag per entry with a condition variable | the request cache's hash and LRU list; one entry while an nfsd looks at it |
| `netexport_lock` | rwlock | the export lists: requests read, mountd writes |

`sys/nfs/nfs.h` marks each field of `struct nfssvc_sock` with the
letter of its lock (b, g, s, a).  The mutexes the upcall reaches,
`ns_alock` and `nfsd_lock`, are initialised at `IPL_SOFTNET` and are
not held while sleeping except inside a `cv_wait()` that releases them.
For the export lists the order is `vfs_busy()`, then `mnt_updating`,
then `netexport_lock` (comment at the top of `nfs_export.c`).

**The kernel lock.**  The server's own code takes none.  A vnode
operation takes it when the file system is not MP-safe (`vop_pre()`,
and the same test in `VFS_FHTOVP()`), and the `nfs_timer()` callout,
shared with the client, runs under it.  Socket calls take the socket
lock as for any other user.

**A socket's life.**  `ns_sref` counts the nfsds that hold the socket.
`nfsrv_zapsock()` clears `SLP_VALID`, waiting for a holder of
`SLP_BUSY` to finish (`nfsdsock_drain()`), removes the upcall, shuts
the socket down and frees the queued records and writes.  The last
`nfsrv_slpderef()` on a socket without `SLP_VALID` closes the file and
frees the structure.

## File handles

A handle is made by the server and opaque to the client.
`nfsrv_composefh()` calls `vfs_composefh()`, which writes the file
system's ID (`fsid`) and the file system's own **fid** from
`VFS_VPTOFH()`.  For FFS the fid is the inode number and the inode's
**generation number** (`struct ufid`, `sys/ufs/ufs/inode.h`), which
changes whenever an inode is used for a new file.  NFSv2 handles are
32 bytes, padded with zeros; NFSv3 handles are at most 64 bytes
(`NFSX_V3FHMAX`).

On every request `nfsrv_fhtovp()` goes the other way:

1. `netexport_check()` finds the export by fsid and matches the
   client's address against it; no export, or no match, gives `EACCES`.
   A match yields the mount, the export flags and the export's
   anonymous credential.
2. `VFS_FHTOVP()`; for FFS, `ffs_fhtovp()` checks that the inode number
   is in range and loads the inode through the vnode cache, and
   `ufs_fhtovp()` answers `ESTALE` if the inode is free, its generation
   differs, or it is a directory of size zero.  `ESTALE` tells the
   client that its handle names a file that no longer exists.
3. Unless the export says `-noresvport` (`MNT_EXNORESPORT`) or is the
   public one, the request must come from a reserved port, below 1024.
4. A request from user ID 0, and every request to a `-mapall` export
   (`MNT_EXPORTANON`), gets the export's anonymous credential in place
   of its own (`-maproot`, `-mapall` in exports(5)).
5. A `-ro` export marks the vnode read-only for the permission check.

A handle holds only numbers that the file system can resolve again
after a reboot, so a client keeps working across a restart of the
server, which is what makes the protocol stateless.  For a file system
to be exportable it must implement `vfs_vptofh` and `vfs_fhtovp`, give
a handle that names the same file after a remount and no other file,
and answer `ESTALE` otherwise.  mountd's export call tests the first:
`VFS_VPTOFH(vp, NULL, &size)` must return `E2BIG` and the size.
tmpfs resolves a handle by walking its node list
([Backlog](Backlog#netbsd-core-changes) row 148).

## Exports

mountd(8) reads exports(5) at start and on `SIGHUP`.  For every
exported file system it builds a `struct mountd_exports_list`, the
path and an array of `struct export_args` (flags, anonymous
credential, address and mask), and calls
`nfssvc(NFSSVC_REPLACEEXPORTSLIST)`; kauth must allow
`KAUTH_REQ_NETWORK_NFS_EXPORT`.  `mountd_set_exports_list()` resolves
the path, busies the mount and, under the write lock, replaces the
mount's `struct netexport`.  That holds, per address family, a radix
tree of `struct netcred` entries (`hang_addrlist()`, the radix code of
the routing table), and a default entry for an export without an
address list (`MNT_DEFEXPORTED`).  `netcred_lookup()` finds the most
specific match for the client's address and falls back to the default.

The whole list of one file system is replaced while the write lock is
held, so a request sees either the old list or the new one, never an
empty one; `tests/fs/nfs/t_mountd` sends requests while mountd reloads.
Unmounting removes the export through a VFS hook,
`netexport_unmount()`.

The MOUNT protocol stays in user space: a client asks mountd for a
path, mountd checks its own copy of the export list and answers with
the handle from getfh(2), which needs `KAUTH_SYSTEM_FILEHANDLE`.  The
kernel checks every later request against its own lists; the MOUNT
step only gives the client its first handle.

exports(5) `-public` marks one export for WebNFS: a client may start
from the **public file handle** without the MOUNT protocol, a LOOKUP
from it may carry a whole path, and the result must lie on the same
file system (`nfs_pub`, `nfsrv_lookup()`).

## Names and permissions

A LOOKUP carries one name.  `nfs_namei()` copies it out of the mbufs,
refuses a `/` or a NUL in it, turns the directory handle into a vnode
and calls `lookup_for_nfsd()`, a namei that starts at a given
directory.  It looks up with `NOCROSSMOUNT`, so a lookup stays on the
file system of the handle (a client mounts each exported file system
on its own), and never follows a symbolic link: the client reads links
with READLINK and resolves them itself.

`nfsrv_access()` decides permission:

- a write to a regular file, directory or link on a read-only export
  or mount fails with `EROFS`, and a write to a running program with
  `ETXTBSY`;
- then `VOP_ACCESS()` with the request's credential;
- READ and WRITE also succeed for the file's owner when
  `VOP_ACCESS()` refuses: a local process keeps the access it had at
  open(2) after a chmod(2), and the server, which never sees the open,
  grants the owner the same;
- READ also succeeds with execute permission, so a client can page in
  a program it may only execute.

NFSv3's ACCESS procedure lets the client ask ahead; the client keeps
the answers in its
[access cache](The-NFS-client#permissions-the-access-cache).

## Reading and writing

**READ** does not copy file data when `nfsd_use_loan` is set, which is
the default.  `uvm_loanuobjpages()` lends the page-cache pages, which
are mapped read-only into kernel address space (`sokvaalloc()`) and
attached to an mbuf as external storage; its free function,
`soloanfree()`, ends the loan when the network stack is done with the
reply ([loaned pages](UVM-internals#holding-a-page-busy-wired-loaned)).
Without free kernel address space, or when the pages are busy, READ
falls back to `VOP_READ()` into mbuf clusters.

**WRITE** in NFSv3 says how stable the data must be before the reply:

| `stable` in the request | `ioflag` for `VOP_WRITE()` | `committed` in the reply |
|---|---|---|
| `UNSTABLE` | none | `UNSTABLE` |
| `DATA_SYNC` | `IO_SYNC` | `FILE_SYNC` |
| `FILE_SYNC` | `IO_SYNC`, `IO_METASYNC` | `FILE_SYNC` |

NFSv2 writes are always `FILE_SYNC`.  COMMIT calls `VOP_FSYNC()` over
the range with `FSYNC_WAIT`.  What the client does with the answers is
in [The NFS client](The-NFS-client#writing-in-two-steps).

### Write gathering for NFSv2

An NFSv2 WRITE must be on stable storage before its reply, so each
one costs at least one synchronous disk write, while a client usually
has several writes to consecutive blocks of one file in flight at
once.  `nfsrv_writegather()`, after Juszczak (1994, cited in the code),
holds every NFSv2 write for `nfsrvw_procrastinate`, 10 ms
(`NFS_GATHERDELAY`):

1. The request goes on the socket's time queue, `ns_tq`, sorted by the
   time it is due, and on a hash list per file handle,
   `ns_wdelayhashtbl`, sorted by offset.
2. A write that continues a queued one with the same credential is
   merged into it (`nfsrvw_coalesce()`).
3. When the first entry is due, one nfsd does a single `VOP_WRITE()`
   for the merged range and builds a reply for each write in it.
4. Due entries are found by nfsds coming back to their loop and by
   `nfsrv_timer()`, which the `nfs_timer()` callout calls and which
   wakes an nfsd for every socket with a due write.

NFSv3 needs none of this: unstable writes and COMMIT let the client do
the batching.  OpenBSD's server and FreeBSD's current one have no
write gathering.

## The duplicate request cache

Over UDP a client resends a request whose reply was lost, and over TCP
it resends its outstanding requests after reconnecting, both with the
same xid ([Kernel RPC](Kernel-RPC#timers-retransmission-and-congestion)).
A request that changes state gives a wrong answer when it runs twice:
the second REMOVE answers `ENOENT` for the file the first one removed.
The server therefore remembers recent requests (Juszczak 1989, cited in
`nfs_srvcache.c`).

- **Key**: xid, procedure and client address (`nfsrv_lookupcache()`,
  `netaddr_match()`); the port is not part of it.  The hash is on the
  xid.
- **Not safe to repeat** (`nonidempotent[]`): SETATTR, WRITE, CREATE,
  MKDIR, SYMLINK, MKNOD, REMOVE, RMDIR, RENAME and LINK.
- **Lookup** (`nfsrv_getcache()`): a miss makes an entry in progress
  and runs the request.  A hit on an entry in progress drops the
  request; the client will send it again, and by then there is an
  answer.  A hit on a finished entry with a kept reply sends that reply
  without running anything.  A hit on a finished entry without one runs
  the request again.
- **Recording** (`nfsrv_updatecache()`): the entry is marked done.  For
  a procedure not safe to repeat, with a valid reply, the reply is kept:
  only the status for the NFSv2 procedures whose reply is a status
  (`nfsv2_repstat[]`), an mbuf copy of the whole reply otherwise.
- **Size**: at most 64 entries (`NFSRVCACHESIZ`) on an LRU list; when
  it is full, the oldest entry is reused.  Entries have no timeout and
  are dropped when the last nfsd exits
  ([Backlog](Backlog#netbsd-core-changes) row 164).
- **Locking**: `nfsrv_reqcache_lock` covers the hash and the list;
  `RC_G_LOCKED` marks an entry that one nfsd is reading or changing, and
  others wait on its `rc_cv`.  Two nfsds that miss on the same request at
  once both allocate an entry; each looks again before inserting, and
  the one that finds the other's entry frees its own and continues as a
  hit.

```mermaid
stateDiagram-v2
  %% level: 3. Parent: who carries a request through the server (above). Children: none.
  %% code: sys/nfs/nfs_srvcache.c nfsrv_getcache, nfsrv_updatecache, nfsrv_lookupcache, nfsrv_cleancache; sys/nfs/nfsrvcache.h RC_INPROG, RC_DONE, RC_REPSTATUS, RC_REPMBUF; sys/nfs/nfs_syscalls.c nfssvc_nfsd
  [*] --> InProgress: miss, entry made or the oldest reused, request runs
  InProgress --> InProgress: repeat arrives, dropped
  InProgress --> DoneKept: not safe to repeat and valid reply, reply kept
  InProgress --> DoneNotKept: safe to repeat, or no valid reply
  DoneKept --> DoneKept: repeat arrives, kept reply sent
  DoneNotKept --> InProgress: repeat arrives, request runs again
  InProgress --> [*]: reused as the oldest
  DoneKept --> [*]: reused as the oldest, or last nfsd exits
  DoneNotKept --> [*]: reused as the oldest, or last nfsd exits
```

*Level 3 ([diagrams](Diagrams)).  What does the server do with a
repeated request?*  Only a finished entry with a kept reply stops a
second run; the entry's state, not the procedure, decides.  Any entry
can leave the list when it is the oldest and a new request needs room.

OpenBSD has the same code with 2048 entries.  FreeBSD's current server
(`sys/fs/nfsserver/nfs_nfsdcache.c`) starts from the principle that a
false hit is worse than a false miss: a TCP entry also matches on the
request's length and a checksum of its first bytes; UDP entries live
30 seconds up to a high-water mark (500 by default); and a TCP entry
becomes removable once the client's TCP has acknowledged the segment
that carried the reply (the server's `snd_una` passes the reply's
sequence number), or after 12 hours.

## Threads compared

NetBSD's server has as many threads as nfsd was told to start, and
hands each one socket at a time; a socket with several records gets
several threads.  FreeBSD's server runs on its kernel RPC service pool
(`sys/rpc/svc.c`), which adds threads up to a maximum while requests
wait (`svc_new_thread()`) and retires them when idle.  It also routes
requests for one file handle and nearby offsets to the same thread
(file handle affinity, `sys/fs/nfsserver/nfs_fha_new.c`), so that the
file system's read-ahead sees one sequential stream instead of pieces
from many threads.

## What the server does not do

- NFSv4: `sys/fs/nfs/` holds FreeBSD's code, which no kernel or module
  builds; NFSv4 and pNFS belong to the distributed storage track (K17,
  [phase 4](Roadmap#phase-4--depth)).
- RPCSEC_GSS: the only credential flavour served is AUTH_UNIX.
- Byte-range locks: NLM runs in user space, in rpc.lockd(8), which
  opens the file by its handle (fhopen(2)) and takes a whole-file
  flock(2) lock for each request; the range the client asked for is
  recorded and reported back, but two clients locking different ranges
  of one file exclude each other.  FreeBSD serves NLM in the kernel
  (`sys/nlm/`) with byte-range locks through `VOP_ADVLOCK()`
  ([Backlog](Backlog#netbsd-core-changes) row 165).

## Tests

`tests/fs/nfs/nfsservice` builds rpcbind, mountd and nfsd against a rump
kernel (`rumpnfsd`); the file system tests in `tests/fs/vfs` run
against it as their NFS case (`tests/fs/common/fstest_nfs.c`), with the
client in another rump kernel.  `t_mountd` creates and removes files
while mountd reloads its exports and fails on any `EACCES`.

## Rules

1. A procedure gets its vnode only through `nfsrv_fhtovp()` (or
   `nfs_namei()`, which calls it), which applies the export's address
   match, port rule, credential mapping and read-only flag.
2. Procedures run with `netexport_rdlock()` held; exports change only
   under the write lock, taken after `vfs_busy()` and `mnt_updating`.
3. A procedure that changes state is listed in `nonidempotent[]`, and
   its reply is complete when `nfsrv_updatecache()` copies it.
4. The upcall sets a flag and wakes a thread, nothing more: no reading
   and no sleeping in it.
5. A socket is used outside `nfsd_lock` only with a reference in
   `ns_sref`; `SLP_VALID` is tested after `SLP_BUSY` is taken; only the
   last reference frees.
6. Replies go out through `nfsdsock_sendreply()`, one sender per socket.
7. Requests from one client run in any order and in parallel; nothing
   may depend on the order in which they arrived.
8. An exportable file system keeps its handles valid across remounts
   and answers `ESTALE` for a freed or reused file.

## Source pointers

- `sys/nfs/nfs_syscalls.c` (`do_nfssvc`, `nfssvc_addsock`,
  `nfssvc_nfsd`, `nfsrv_zapsock`, `nfsrv_slpderef`, `nfsrv_init`)
- `sys/nfs/nfs_srvsocket.c` (`nfsrv_soupcall`, `nfsrv_rcv`,
  `nfsrv_getstream`, `nfsrv_dorec`, `nfsrv_wakenfsd`,
  `nfsdsock_sendreply`, `nfsrv_timer`), `sys/nfs/nfs_socket.c`
  (`nfs_getreq`)
- `sys/nfs/nfs_srvcache.c`, `nfsrvcache.h`
- `sys/nfs/nfs_serv.c` (`nfsrv_lookup`, `nfsrv_read`, `nfsrv_write`,
  `nfsrv_writegather`, `nfsrv_commit`, `nfsrv_access`)
- `sys/nfs/nfs_srvsubs.c` (`nfs_namei`, `nfsrv_fhtovp`,
  `nfsrv_composefh`), `sys/kern/vfs_lookup.c` (`lookup_for_nfsd`)
- `sys/nfs/nfs_export.c` (`mountd_set_exports_list`, `netexport_check`,
  `netcred_lookup`, `netexport_unmount`)
- `sys/nfs/nfs.h` (`struct nfssvc_sock`, `struct nfsd`,
  `struct nfsrv_descript`)
- `usr.sbin/nfsd/nfsd.c`, `usr.sbin/mountd/mountd.c`; nfsd(8),
  mountd(8), exports(5), nfssvc(2)
- `tests/fs/nfs/`
- Chet Juszczak, "Improving the Performance and Correctness of an NFS
  Server", USENIX Winter 1989, and "Improving the Write Performance of
  an NFS Server", USENIX Winter 1994
