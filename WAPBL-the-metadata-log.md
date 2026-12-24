*Part B5, chapter 7 (The kernel: files and storage) · previous: [UFS2 between NetBSD and FreeBSD](UFS2-between-NetBSD-and-FreeBSD) · [contents](Home) · next: [tmpfs](tmpfs)*

# WAPBL: the metadata log

WAPBL, the write-ahead physical block log (`sys/kern/vfs_wapbl.c`,
FFS's side in `sys/ufs/ffs/ffs_wapbl.c`), keeps FFS's metadata
consistent across a crash: whole metadata blocks go to a log first and
to their homes only after a commit header names them.
[UFS2 between NetBSD and FreeBSD](UFS2-between-NetBSD-and-FreeBSD#keeping-the-metadata-consistent-wapbl)
gives the outline (what is logged, where the log lives, `mount -o
log`); this chapter shows how it works inside.

## The lock is the transaction

`wapbl_begin()` takes `wl_rwlock` as reader and `wapbl_end()` lets it
go.  Many operations run at once in the same transaction, and only one
transaction is ever open.  `wapbl_flush()` takes the lock as writer, so
it never sees an operation half done.  WAPBL has no way to undo an
operation: one that has made its first change must leave things
consistent however it ends.

A file system needs no call of its own to put a block into the
transaction.  With a log on the mount, `bwrite()` becomes `bdwrite()`,
and `bdwrite()` adds the buffer to the open transaction
(`WAPBL_ADD_BUF`: `B_LOCKED`, on the queue `BQ_LOCKED`, never reused
while there).  Only the log's own writes in place, whose `b_iodone` is
`wapbl_biodone`, pass through
([Block I/O](Block-I-O-and-caches#metadata-lives-in-the-buffer-cache)).

Pushing pages may allocate blocks and so needs a transaction, and
`genfs_do_putpages()` begins one itself.  A caller that is inside one
already passes `PGO_JOURNALLOCKED`; without it the thread would take
the lock twice.

## Room is estimated, not reserved

`wapbl_begin()` asks `wapbl_should_flush()` whether the transaction is
past half of its limits: buffers and bytes in memory, plus an allowance
for each operation inside, the length of the records, and the number of
freed blocks.  If it is, it flushes before going on.  An operation that
frees many blocks calls `wapbl_register_deallocation()`, which returns
`EAGAIN` at three quarters; truncation then ends its transaction and
goes on in the next.  Truncating a large file is therefore many
transactions, and each one leaves a valid, shorter file.

## Records in the log

The log is a circular area behind two header blocks.  Three kinds of
record follow each other in it:

- **blocks**: a list of disk addresses, then their contents;
- **revocations**: addresses freed in this transaction;
- **inodes**: inodes unlinked but still open, and inodes allocated but
  not yet initialised.

**Why revocations.**  A directory block is journalled, then the
directory is removed and its block given to a file, whose data is not
journalled.  Without more, replay would write the old directory over
the file's data.  The revocation removes the block from replay's table
if it was logged before; if it is logged again later, that newer copy
counts.

## A commit

`wapbl_flush()`, holding the lock as writer:

1. calls the file system's `wl_flush`, `ffs_wapbl_sync_metadata()`,
   which frees every registered block in the cylinder groups;
2. makes room (`wapbl_truncate()`), waiting if needed for old
   transactions to reach their homes;
3. writes the records: blocks, revocations, inodes;
4. flushes the disk's write cache;
5. writes the header with the new head, tail and generation;
6. flushes the cache again, or has written the header with FUA;
7. starts the write in place of every buffer (`bawrite()`), without
   waiting, and lets the lock go.

Freed blocks thus return to the bitmaps at the **start** of the commit
that frees them: the changed bitmaps are part of the same transaction
as the list of freed blocks.  What must not happen is that a block is
used again before the commit, and the writer lock sees to that.

The two headers take turns by generation
(`wl_logpbn + generation % 2`), so a header torn in a crash leaves the
one before it intact.

```mermaid
sequenceDiagram
  %% level: 3. Parent: which way does a write to a file take (Block I/O). Children: none.
  %% model: tests/models/vfs/HoldReplay.tla (the commit order on a disk that loses its cache)
  %% code: sys/kern/vfs_wapbl.c wapbl_begin, wapbl_flush, wapbl_truncate, wapbl_write_blocks, wapbl_write_revocations, wapbl_write_inodes, wapbl_write_commit, wapbl_biodone; sys/ufs/ffs/ffs_wapbl.c ffs_wapbl_sync_metadata
  participant O as operations
  participant F as wapbl_flush
  participant L as log on disk
  participant H as home blocks
  O->>O: wapbl_begin: wl_rwlock as reader
  O->>O: bdwrite: buffer joins wl_bufs, B_LOCKED
  O->>O: wapbl_end
  F->>F: wl_rwlock as writer: no operation inside
  F->>F: ffs_wapbl_sync_metadata: free registered blocks
  F->>F: wapbl_truncate: wait for room
  F->>L: blocks, revocations, inodes
  F->>L: wapbl_cache_sync "1"
  Note over L,H: a crash up to here replays the header before
  F->>L: header: head, tail, generation
  F->>L: wapbl_cache_sync "2", or FUA on the header
  Note over L,H: a crash from here on replays this transaction
  F->>H: bawrite of each buffer, not waited for
  F->>F: release wl_rwlock
  H-->>F: wapbl_biodone: we_bufcount to 0, bytes reclaimable
  Note over L,H: the next header moves the tail past it
```

*Level 3 ([diagrams](Diagrams)).  What is on the disk at each moment of
a commit?*  Look at the two flushes: the first keeps the header from
being stable before the records it names, the second keeps a home block
from being overwritten before the header that covers it is stable.

## The tail

Each transaction still in the log has a `struct wapbl_entry` with the
number of its buffers not yet in place.  `wapbl_biodone()` counts down;
when the oldest entries reach zero, their bytes become reclaimable,
strictly in order.  The new tail reaches the disk with the next header.
The cache flush before that header does double duty: it makes the new
records stable, and also the writes in place that the new tail relies
on.

## Replay

`wapbl_replay_start()` takes the header with the higher generation and
reads from tail to head, building a table from block address to the
last copy logged; revocations take entries out again.  A writable mount
then writes the table out (`wapbl_replay_write()`); a read-only mount
writes nothing, and its reads of those blocks go through the table
instead (`wapbl_replay_can_read()`, `wapbl_replay_read()`).  Later,
`ffs_wapbl_replay_finish()` visits the listed inodes: loading and
releasing an unlinked one frees it.  `fsck_ffs` compiles the same
`vfs_wapbl.c` and replays as well.

## File data is not in the log

Metadata may become stable before the data they point to.  After a
crash a file can have its new size and the old contents of its new
blocks.

## Source pointers

- `sys/kern/vfs_wapbl.c`: transactions, commit, tail, replay.
- `sys/ufs/ffs/ffs_wapbl.c`: FFS's flush callback, log placement,
  replay of inodes.
- `sys/kern/vfs_bio.c`: `bwrite()`, `bdwrite()` and `WAPBL_ADD_BUF`.
- `sys/miscfs/genfs/genfs_io.c`: `PGO_JOURNALLOCKED`.
- `sbin/fsck_ffs/wapbl.c`: replay in user space.
- `tests/models/vfs/HoldReplay.tla`: the commit order
  ([Models of kernel protocols](Models-of-kernel-protocols)).
