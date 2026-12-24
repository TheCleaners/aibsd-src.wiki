*Part B5, chapter 7 (The kernel: files and storage) · previous: [tmpfs](tmpfs) · [contents](Home) · next: [vnd, cgd and fss](Disk-pseudo-devices)*

# The NFS client

*Status: stub — verified facts and source pointers, to be written
out into a full chapter.*

NetBSD's NFS client speaks NFSv2 and NFSv3.  Its file data lives in
the page cache like any file system's, its I/O runs through the
buffer and strategy interfaces of
[Block I/O and caches](Block-I-O-and-caches), and each read or write
on the wire is a [kernel RPC](Kernel-RPC).

## Facts

- **The strategy routine is the network.**  `nfs_bmap()` maps a block
  to the file's own vnode, so genfs sends its nested buffers to
  `nfs_strategy()`, which turns each into READ or WRITE calls
  (`nfs_doio()`).
- **nfsiod threads do asynchronous I/O.**  `nfs_strategy()` hands an
  asynchronous buffer to `nfs_asyncio()`, which queues it for an idle
  I/O thread; with none running, or all of them busy on other mounts,
  it returns EIO and the caller does the I/O itself.  The pool starts
  at four threads at the first mount (`NFS_DEFAULT_NIOTHREADS`), at
  most 128, set with `sysctl vfs.nfs.iothreads`.  A mount's queue is
  kept below twice its number of threads.
- **Raw buffers stay with the caller.**  Asynchronous `B_PHYS`
  buffers, which vnd(4) sends for a raw device backed by a file on
  NFS, are never queued to the threads: `nfs_strategy()` does them
  itself and completes them with `biodone()` (PR kern/58760).  Why
  that check exists, and how it outlived its reason, is the
  [case study below](#case-study-raw-buffers-credentials-and-an-invariant-that-outlived-its-reason).
- **Writes are unstable, then committed.**  NFSv3 writes go out
  UNSTABLE; their pages are write-protected and marked
  `PG_NEEDCOMMIT` until a COMMIT makes them stable on the server.
- **Read faults under the read lock (aiBSD).**  A read fault arrives
  with the object only read-locked; `nfs_getpages()` serves it from
  that lookup when every page found is already marked `PG_RDONLY`
  (program text and shared libraries faulted in before), so such
  faults do not serialize on the object's write lock.  Write faults
  and unmarked pages take the I/O path under the write lock.  The
  rule this rests on is in [UVM internals](UVM-internals).
- **The kernel lock.**  NFS mounts lack `IMNT_MPSAFE`, so every vnode
  operation on them runs under the
  [kernel lock](Locks-and-synchronization#the-kernel-lock).  Removing
  it is core change 88 in the [Backlog](Backlog#netbsd-core-changes)
  and part of the [Roadmap's](Roadmap#storage-and-networking-gaps)
  kernel-lock work; NFSv4 and pNFS come with the distributed storage
  track (K17, [phase 4](Roadmap#phase-4--depth)).
- **"Now" versus a given time in SETATTR.**  NFSv3's SETATTR sets each
  time either to a value the client sends (`SET_TO_CLIENT_TIME`) or to
  the server's current time (`SET_TO_SERVER_TIME`), and servers, as
  local file systems do, let anyone with write permission set the
  current time but only the owner a given one.  The client chooses by
  what the caller asked for: `utimes(path, NULL)` and the like arrive
  with `VA_UTIMES_NULL` set, and only then is the server's time asked
  for (`nfsm_v3attrbuild`, `sys/nfs/nfsm_subs.h`); a given time is sent
  as given, even one in the current second.  (Comparing the time with
  the client's clock instead fails for a writer who is not the owner
  whenever a new second begins in between.)  `tests/fs/vfs/t_unpriv.c`
  has the cases (`times_given`).
- `sys/fs/nfs/` holds a second, newer NFS implementation from FreeBSD
  that no kernel configuration or module builds.

## Case study: raw buffers, credentials, and an invariant that outlived its reason

`nfs_strategy()` refused raw asynchronous buffers with a panic.  The
refusal was written in 1994, when nothing sent them; in 2020 other
code began to, and the panic was still there.  Following it back explains three
things at once: how a request is passed down as a chain of `struct
buf`s, why buffers once carried credentials and NFS now keeps them
per file, and why a check that encodes an assumption about other code
should say so.

### Three buffers for one raw write

`dd of=/dev/rvnd0d` on a vnd(4) whose backing file is on NFS makes
three `struct buf`s for each piece of the transfer, each made by a
different layer and each pointing at the one above it:

| | Made by | `b_vp` | `b_flags` | `b_iodone` | `b_private` |
|---|---|---|---|---|---|
| #1 | physio: `getiobuf(NULL, true)` (`sys/kern/kern_physio.c`) | none | `B_PHYS \| B_RAW` (a write: no `B_READ`) | `physio_biodone` | physio's bookkeeping |
| #2 | vnd's thread: its own `vnx->vx_buf` (`vndthread()` in `sys/dev/vnd.c`) | the backing file (`sc_vp`) | #1's `B_READ \| B_PHYS \| B_RAW` | `vndiodone` | #1 |
| #3 | vnd, one per chunk: `getiobuf(vp)` and `nestiobuf_setup()` (`handle_with_strategy()`; `sys/kern/vfs_bio.c`) | #2's | `B_ASYNC` plus #2's `B_READ \| B_PHYS \| B_RAW` and media flags | `nestiobuf_iodone` | #2 |

Buffer #3 goes down with `VOP_STRATEGY(vp, nbp)`, which packs it into
`struct vop_strategy_args` as `a_bp`, and `nfs_strategy()` starts with
`bp = ap->a_bp`.  All three share one piece of memory: physio locked
the user's pages and mapped them into the kernel (`uvm_vslock()`,
`vmapbuf()`), #2 points at the same `b_data`, and #3 at a slice of it.

**The names.**  Code names buffers by their role relative to the
function at hand, not by what they are: `bp` is the buffer being
worked on; `obp` the *original* one handed in from above (vnd's
comment: "'obp' is a pointer to the original request fed to the vnd
device"); `nbp` a *new* one made for the layer below; `mbp` the
*master* in the nested-buffer code ("'mbp' is a "master" buffer which
is being divided into sub pieces").  So #2 is `bp` in `vndthread()`
and `mbp` in `nestiobuf_setup()`, and #3 is `nbp` in vnd and `bp`
again in `nfs_strategy()`.

**Completion climbs back** through `b_iodone` and `b_private`, each
callback finishing its own buffer and then the one it points to:
`nfs_doio()` calls `biodone(#3)`; `nestiobuf_iodone()` counts the
bytes into #2 and, when all pieces are in, `biodone(#2)`;
`vndiodone()` copies the error and residual to #1 and calls
`biodone(#1)`; `physio_biodone()` queues #1 on physio's work queue,
where `physio_done()` unmaps and unlocks the user's pages and
`cv_signal()`s the writer waiting in `physio()`.

**`b_vp` is the routing key.**  `VOP_STRATEGY` dispatches on the vnode
it is given, which is the one `VOP_BMAP` named; NFS's `nfs_bmap()`
names the file itself, and `nestiobuf_setup()` sets #3's `b_vp` to the
same file.  So every buffer that reaches `nfs_strategy()` names the NFS
file, and from it `nfs_doio()` reaches everything the RPC needs: the
mount from `v_mount`, and the `struct nfsnode` from `v_data`
(`VTONFS()`, `sys/nfs/nfsnode.h`), which holds the file handle and,
as below, the credentials.

### The history of the check

- **1993: raw I/O was paging.**  In the 386BSD 0.1 import
  (61f282557f0bc41c0b762c629a2f4c14be8b7591, 1993-03-21),
  `nfs_strategy()`, commented "Strategy routine for phys. i/o", queued
  every asynchronous buffer to the I/O daemons whether it was raw or
  not, and `nfs_doio()` had a `B_PHYS` path; for a paging write
  (`B_DIRTY`) it copied the credentials of `pageproc`, the pager's
  process (`crcopy()`).  Paging then went through raw buffers, as the
  comments of 1994 recall.
- **1994: the path is cut.**  The 4.4-Lite file-system merge
  (3e5573711554b8384b7ccb888f894edd3d5cec7d, 1994-06-08, `nfs_vnops.c`
  1.32) removed it: `nfs_strategy()` panics "nfs physio" on any
  `B_PHYS` buffer and `nfs_doio()` panics "doio phys", with the comment
  "Historically, paging was done with physio, but no more."  The 4.4BSD
  VM pages through the vnode pager, not through raw buffers.
- **Two weeks later: synchronous raw I/O returns.**  "straighten out
  diskless swap code somewhat"
  (414515e4e68c3961b18da3d216c6dd4e2b3b8072, 1994-06-22, `nfs_vnops.c`
  1.33) narrowed the panic to `B_PHYS | B_ASYNC` ("nfs physio/async")
  and brought a synchronous raw path back into `nfs_doio()`, under the
  comment "Historically, paging was done with physio, but no more...
  ...though reading /dev/drum still gets us here."  The same commit's
  swap strategy routine forwarded the caller's buffer to the swap
  file's vnode as it was (`bp->b_vp = sp->sw_vp; VOP_STRATEGY(bp)`),
  which is how a raw read of the swap device on a diskless machine
  reached NFS, synchronously.  The
  check now encoded an assumption: raw buffers come synchronously,
  because physio waits for each one.
- **vnd before UBC** split each request into pieces whose flags were
  the request's `B_READ | B_ASYNC` plus `B_CALL` (`vndstrategy()` in
  `vnd.c` 1.68, the last revision before UBC); physio's buffers were
  not `B_ASYNC`, so raw pieces went down synchronous and not marked
  `B_PHYS`.  Each piece carried
  the credentials of whoever configured the unit:
  `nbp->vb_buf.b_rcred = vnd->sc_cred;` and the same for `b_wcred`.
- **2006: vnd moves to nested buffers**
  (e5796669cadc3e51f5a6ea220ced4f6b6d60ecca, 2006-01-11).
  `nestiobuf_setup()` makes every piece `B_ASYNC` but passed on only
  `B_READ`, so pieces were asynchronous and not raw, and NFS queued
  them to its `nfsiod` threads like any asynchronous buffer.
- **2020: the flags pass through**
  (34744c501ecffd4b440505e10820dafb8fd9a817, 2020-04-23, `vnd.c`
  1.277; 02da1a399da2f308f4fadd22da171639ef01693d, 2020-04-27,
  `vfs_bio.c` 1.295).  vnd's own buffer and every nested buffer now
  carry `B_PHYS | B_RAW`, so that a driver such as xbd(4) can tell a
  transfer to user memory from one for the buffer cache.  From then on a raw
  transfer through a vnd backed by an NFS file reaches
  `nfs_strategy()` as `B_PHYS | B_ASYNC`, and panics: `newfs`, `fsck`
  or `dd` on `/dev/rvnd*` brings the machine down.  This is PR
  kern/58760.
- **aiBSD's change** removes the panic: `nfs_strategy()` keeps every
  `B_PHYS` buffer in the calling thread,
  `if ((bp->b_flags & (B_ASYNC | B_PHYS)) != B_ASYNC || nfs_asyncio(bp))`
  → `nfs_doio(bp)`.  It is safe on every count the panic guarded:
  `nfs_doio_phys()` has handled raw buffers since 1994; the memory is
  already mapped into the kernel by `vmapbuf()`; the credentials come
  from the nfsnode, not the buffer (below); `nfs_doio()` ends with
  `biodone()`, which runs the completion chain above exactly as an
  `nfsiod` would; and doing an asynchronous buffer in the caller is
  already what `nfs_strategy()` does whenever no `nfsiod` is free.
  Raw writes go out `DATASYNC`, so they need no later COMMIT.  The
  cost is that the pieces of one raw transfer run one after another in
  vnd's thread instead of spread over the `nfsiod`s.  The test is
  `tests/fs/nfs/nfsroot/t_vnd`: raw writes and reads through such a
  vnd, and a file system made, checked and read back through it.

The 1994 comments are still in `nfs_doio()`, word for word.

### Credentials on buffers, and where they went

Until UBC, `struct buf` carried `struct ucred *b_rcred, *b_wcred`
(`buf.h` 1.43).  `bread()` took a credential argument, `bio_doread()`
stored it in `b_rcred`, and `nfs_write()` set `b_wcred` on the buffer
it filled.  The reason is NFS: the server checks permission on every
RPC, and buffered I/O happens later, on other threads (a delayed write
flushed by the syncer, read-ahead, an `nfsiod`), so the buffer had to
remember whose request it was.

UBC (94ae0fc7b77fca1b3382da8c9e9f9108dd5008a5, 2000-11-27) moved file
data from buffers into pages, which record no writer, and removed both
fields.  NFS keeps credentials per file instead, on the nfsnode:
`n_rcred` and `n_wcred` (`sys/nfs/nfsnode.h`), set by `nfs_open()` for
each open for reading or writing, so the last opener's credentials are
the file's.  `nfs_readrpc()` and `nfs_writerpc()` send those.  To keep
the Unix rule that a file once opened does not fail with `EACCES` on
I/O, `nfs_request()` (`sys/nfs/nfs_clntsocket.c`) sends READ, WRITE
and COMMIT as the file's owner when the credential is not the owner's,
retries once with the opener's credentials if the server says
`EACCES`, and remembers which worked (`NUSEOPENCRED`).

A credential is a `struct kauth_cred` (`sys/sys/kauth.h`): real,
effective and saved user and group IDs, the group list, and a
reference count; a process holds one in `p_cred` and each LWP a
cached reference in `l_cred`.  With `AUTH_UNIX` (`AUTH_SYS`), the
client writes the effective uid, effective gid and groups into every
RPC header (`nfsm_rpchead()` in `sys/nfs/nfs_subs.c`), and the server
believes them; that is why servers map root to an unprivileged user
("root squashing").  The kernel's authorization framework is the
subject of [Security: kauth and secmodel](Security-kauth-and-secmodel).

### The lesson

The 1994 check was correct when written: nothing sent raw asynchronous
buffers.  But it encoded a fact about *other* code (the swap path,
physio, vnd) in a consumer that nobody reading the producers would
look at, and it did so as a panic.  When the producers changed for
good reasons in 2020, nothing told their authors that a consumer
depended on them, and the first sign was a machine going down.

A check that enforces an assumption about other code should say which
code and why, in a comment beside it, and should fail in a way that
can be survived and diagnosed: a `KASSERT` that a debug kernel stops
on, or an error returned to the caller.  The same applies to
invariants generally:
[Models of kernel protocols](Models-of-kernel-protocols#keeping-a-model-true-to-the-code)
keeps each modelled invariant as an assertion in the code, under the
same name, so that a change on either side meets it.

## Source pointers

- `sys/nfs/nfs_bio.c` (`nfs_bioread`, `nfs_write`, `nfs_asyncio`,
  `nfs_doio`, `nfs_doio_phys`, `nfs_getpages`), `nfs_vnops.c` (`nfs_bmap`,
  `nfs_strategy`, `nfs_flush`), `nfs_iod.c` (`nfssvc_iod`,
  `nfs_set_niothreads`), `nfs_vfsops.c`, `nfs_node.c`,
  `nfs_clntsocket.c` (`nfs_request`), `nfsnode.h`
- `sys/kern/kern_physio.c`, `sys/dev/vnd.c` (`vndthread`,
  `handle_with_strategy`, `vndiodone`), `sys/kern/vfs_bio.c`
  (`nestiobuf_setup`, `nestiobuf_iodone`)
- mount_nfs(8)
