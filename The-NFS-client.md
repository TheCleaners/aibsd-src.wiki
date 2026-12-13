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
  itself and completes them with `biodone()` (PR kern/58760).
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
- `sys/fs/nfs/` holds a second, newer NFS implementation from FreeBSD
  that no kernel configuration or module builds.

## Source pointers

- `sys/nfs/nfs_bio.c` (`nfs_bioread`, `nfs_write`, `nfs_asyncio`,
  `nfs_doio`, `nfs_getpages`), `nfs_vnops.c` (`nfs_bmap`,
  `nfs_strategy`, `nfs_flush`), `nfs_iod.c` (`nfssvc_iod`,
  `nfs_set_niothreads`), `nfs_vfsops.c`, `nfs_node.c`
- mount_nfs(8)
