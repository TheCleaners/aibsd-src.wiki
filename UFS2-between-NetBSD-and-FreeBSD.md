*Part B5, chapter 6 (The kernel: files and storage) · previous: [Disks, partitions and wedges](Disks-partitions-and-wedges) · [contents](Home) · next: [WAPBL: the metadata log](WAPBL-the-metadata-log)*

# UFS2 between NetBSD and FreeBSD

NetBSD's FFS and FreeBSD's UFS are the same file system by descent:
both come from 4.4BSD's FFS, both read UFS1 and the 64-bit UFS2 that
FreeBSD introduced, and both define the format in a header of the same
name, `sys/ufs/ffs/fs.h`.  NetBSD's copy still opens with the note
"COORDINATE ON-DISK FORMAT CHANGES WITH THE FREEBSD PROJECT".  The
coordination did not hold everywhere.  The superblock's feature flags,
`fs_flags`, gave some of the same bits different meanings in the two
systems, and both meanings are now on disks in the field.  This page
first describes FFS as NetBSD has it (layout, allocation, the log),
then where the flags diverged, what each kernel does with the other's
bits, and the rule that follows.

## The layout on disk

FFS divides a partition into **cylinder groups** (the name survives
from disks with cylinders), each a small file system of its own: a
backup of the superblock, a cylinder-group header with the bitmaps of
free inodes and free fragments, an inode table, and data blocks.
Spreading inodes and data over the groups keeps related data near its
inode and keeps one region from filling first.

- **Superblock**: at byte 65536 for UFS2 (`SBLOCK_UFS2`), 8192 for
  UFS1; the kernel tries the locations in `SBLOCKSEARCH` order.  It
  holds the geometry (block and fragment size, group size, inodes per
  group), the totals of free space, the feature flags below, and the
  journal and quota fields.
- **Blocks and fragments**: a block (`fs_bsize`) can be split into up
  to 8 fragments (`fs_fsize`, `MAXFRAG`); `newfs` picks 4 KiB fragments
  and 32 KiB blocks on file systems over 128 GiB, smaller ones below.  A
  file's last partial block occupies only the fragments it needs, so
  small files do not waste whole blocks.
- **Inodes**: a UFS2 inode (`struct ufs2_dinode`, `sys/ufs/ufs/dinode.h`,
  256 bytes) has 64-bit sizes, block numbers and times with nanoseconds,
  a birth time, 12 direct block pointers (`UFS_NDADDR`), 3 indirect
  ones (single, double, triple), and 2 pointers to an extended-attribute
  area (`di_extb`, `di_extsize`).  UFS1 inodes are 128 bytes with 32-bit
  block numbers.
- **Directories** are files of variable-length entries (`struct direct`:
  inode number, record length, type, name), packed into 512-byte
  chunks that no entry crosses, so a chunk is written atomically.
- **Byte order**: FFS writes the CPU's byte order; with `options FFS_EI`
  a kernel also mounts the other order, swapping on every read and
  write (`ffs_bswap.c`).

## Allocation

`ffs_alloc.c` decides where things go; the policies are those of the
4.2BSD design (McKusick et al., "A Fast File System for UNIX", 1984)
with later refinements.

- **Directories** (`ffs_dirpref()`): a new top-level directory goes to
  a group with more free inodes and blocks than average and few
  directories; a subdirectory stays near its parent unless that group
  has received too many directories in a row without files, which
  would leave no room for their files.
- **File inodes** go in their directory's group.
- **Data blocks** (`ffs_blkpref_ufs2()`): the direct blocks go in the
  inode's group; every further section of `fs_maxbpg` blocks moves to
  the next group with more free blocks than average, so one large file
  does not fill a group; within a section, runs of `fs_maxcontig`
  blocks are laid out contiguously.
- **When the preferred group is full** (`ffs_hashalloc()`): try the
  preferred group, then rehash quadratically over group numbers, then
  search every group.
- **Fragments** (`ffs_realloccg()`): a file that grows past its last
  fragments gets them extended in place if the next fragments are free,
  otherwise moved; `fs_optim` chooses between saving space (best fit
  among fragment runs) and saving time (take a whole block).
- **Clustering**: `ffs_reallocblks()` (sysctl `vfs.ffs.doreallocblks`)
  moves a file's newly written blocks into a contiguous run before they
  reach the disk, so reads come back as large transfers.

## Keeping the metadata consistent: WAPBL

A crash between two metadata writes (a directory entry and the inode
it names, a block bitmap and the inode that owns the block) leaves the
file system inconsistent.  Without a log, `fsck_ffs` checks the whole
file system at boot.  NetBSD's answer is **WAPBL**, the write-ahead
physical block log (`sys/kern/vfs_wapbl.c`, glue in
`sys/ufs/ffs/ffs_wapbl.c`), enabled with `mount -o log`:

- **What is logged**: whole metadata blocks, as they will be written
  (physical images), plus the list of blocks freed in the transaction
  and the inodes still open after their last link went.  File data is
  not logged.
- **Transactions**: each metadata-changing operation runs between
  `UFS_WAPBL_BEGIN` and `UFS_WAPBL_END` (`wapbl_begin`/`wapbl_end`);
  modified buffers join the current transaction (`wapbl_add_buf`)
  instead of being written in place.
- **Commit** (`wapbl_flush()`): from the syncer, `fsync`, or when the
  log fills, the buffered blocks are written to the log, the disk's
  write cache is flushed (sysctl `vfs.wapbl.flush_disk_cache`), a
  commit header is written and flushed, and only then are the blocks
  written to their homes.  Freed blocks are returned to the bitmaps
  at the start of the commit that freed them, under the log's writer
  lock, so the changed bitmaps travel in the same transaction; no
  operation can use them again before the commit.
- **Where the log lives** (`fs_journal_location`): at the end of the
  partition, after the file system, or inside the file system as
  reserved blocks; `fs_journallocs` holds the address, size and block
  size.
- **Replay**: at mount, a log with committed transactions is replayed
  ([below](#what-netbsd-does-with-a-superblock-it-reads)); inodes
  recorded as unlinked-but-open are freed.

How transactions, commits, the tail and replay work inside is in
[WAPBL: the metadata log](WAPBL-the-metadata-log).

A journal on a disk with a volatile write cache is only as good as the
cache flushes; how a failed flush is handled is
[Backlog 51](Backlog), and the commit order is modelled in
[Models of kernel protocols](Models-of-kernel-protocols).

**Soft dependencies**, FreeBSD's alternative (ordering the writes of
dependent blocks so that the disk always holds a recoverable state,
with a journal for what remains, SU+J), are not in NetBSD: a file
system marked `FS_DOSOFTDEP` mounts without them.  **Snapshots**
(`ffs_snapshot.c`) are shared with FreeBSD by descent: a snapshot is a
file inside the file system that receives the old contents of blocks
as they are rewritten; `fss(4)` and `fssconfig(8)` use it for
persistent snapshots.

## The superblock's feature flags

`fs_flags` is a 32-bit word in the superblock.  Each bit announces a
feature a kernel must understand before it may write the file system.
The low bits agree:

| bit | NetBSD | FreeBSD |
|---|---|---|
| `0x001` | `FS_UNCLEAN` (unused) | `FS_UNCLEAN` |
| `0x002` | `FS_DOSOFTDEP` | `FS_DOSOFTDEP` |
| `0x004` | `FS_NEEDSFSCK` (unused) | `FS_NEEDSFSCK` |
| `0x008` | `FS_SUJ` (defined, not supported) | `FS_SUJ`: soft-updates journal |
| `0x010` | `FS_POSIX1EACLS` | `FS_ACLS` (POSIX.1e) |
| `0x020` | `FS_MULTILABEL` | `FS_MULTILABEL` |
| `0x040` | `FS_GJOURNAL` | `FS_GJOURNAL` |
| `0x080` | `FS_FLAGS_UPDATED` | `FS_FLAGS_UPDATED` |
| **`0x100`** | **`FS_DOWAPBL`**: a WAPBL log | **`FS_NFS4ACLS`**: NFSv4 ACLs |
| **`0x200`** | **`FS_DOQUOTA2`**: in-file-system quotas | **`FS_METACKHASH`**: metadata check hashes |
| `0x400` | `FS_TRIM` | `FS_TRIM` |
| `0x800` | `FS_NFS4ACLS` | (unused) |

NetBSD gave `0x100` to its write-ahead physical block log (WAPBL) and
`0x200` to its quota format (quota2), and put NFSv4 ACLs at `0x800`.
FreeBSD gave `0x100` to NFSv4 ACLs and `0x200` to metadata check
hashes.  The comments in NetBSD's `fs.h` name FreeBSD's `0x100` and an
older FreeBSD use of `0x200` (`FS_INDEXDIRS`, since moved to
`0x01000000`).

The collision that matters most is `0x200`.  FreeBSD's `newfs` sets
`FS_METACKHASH` on every UFS2 file system it makes (`Oflag > 1` in
`sbin/newfs/mkfs.c`), with `fs_metackhash` naming which kinds of
metadata carry check hashes: cylinder groups since FreeBSD 12, the
superblock and inodes since 13.  So a UFS2 file system made by any
current FreeBSD says, in NetBSD's reading, "this file system has
quota2 quotas".

FreeBSD reserves the top byte (`0x01000000` and up) for "kernel
supports" bits and clears any flag outside `FS_SUPPORTED` when it
mounts, so newer features can tell that an older kernel wrote the file
system.  NetBSD uses only the top bit, `FS_SWAPPED`, and only in
memory (`FS_INTERNAL`); it is cleared before the superblock is
written.

## What NetBSD does with a superblock it reads

`ffs_mountfs()` in `sys/ufs/ffs/ffs_vfsops.c`, in order:

1. **A log to replay.**  With `FS_DOWAPBL` set, the kernel looks for
   a WAPBL log (`ffs_wapbl_replay_start()`), reading its position
   from superblock fields, and replays it: to the disk on a
   read-write mount, into memory on a read-only one.  If none can be
   found the mount fails unless forced.  A kernel without
   `options WAPBL` refuses such a file system unless forced.
2. **Unknown flags.**  Any bit outside `FS_KNOWN_FLAGS`
   (`FS_DOSOFTDEP`, `FS_DOWAPBL`, `FS_DOQUOTA2`, `FS_POSIX1EACLS`,
   `FS_NFS4ACLS`) and `FS_INTERNAL` stops the mount with "unknown ufs
   flags", unless forced.  `FS_SUJ` and `FS_TRIM` are defined in the
   header but not in that list, so a file system carrying either is
   refused.  Reloading the superblock (`ffs_reload()`, for a `mount -u`
   with `-o reload`) checks the same way.
3. **Soft dependencies** are not implemented: `FS_DOSOFTDEP` is
   accepted and cleared.
4. **Quotas, on a read-write mount only.**  `ffs_quota2_mount()`
   runs when the file system is mounted read-write (or upgraded from
   read-only).  With `FS_DOQUOTA2` set it checks the quota header in
   the superblock (`fs_quota_magic`) and fails the mount if it is not
   quota2's.  A kernel without `options QUOTA2` refuses a read-write
   mount of such a file system unless forced.

Applied to a FreeBSD UFS2 file system: its `0x200` passes the flag
check (NetBSD knows the bit) and a read-only mount succeeds, but a
read-write mount looks for quota2 data FreeBSD never wrote and fails.
If FreeBSD's NFSv4 ACLs were enabled, `0x100` sends NetBSD looking
for a WAPBL log.  In the other direction FreeBSD reads a NetBSD
file system with a log as one with NFSv4 ACLs enabled, and one with
quota2 as one keeping check hashes.

## The rule: on-disk bits are never renumbered

The natural fix, moving one system's flags to free bits, is not
available.  The bits are on disks that already exist, written by
kernels that will never be updated; renumbering would make every
existing file system of one system unreadable to its own newer
kernels, or require converting each one.  Interoperation has to be
built on detection instead:

- tell the two apart by evidence each always leaves (a WAPBL log's
  recorded location and header, quota2's magic number in
  `fs_quota_magic`, FreeBSD's `fs_metackhash` bits);
- for read-only access, accept the other system's flags whose meaning
  does not affect reading;
- for read-write access, refuse what cannot be maintained (a check
  hash this kernel would not update), and say why.

The same holds for any new on-disk feature bit: before taking one,
check both `fs.h` files, and keep NetBSD's comments naming FreeBSD's
uses current, since they are the only record in NetBSD's tree of what
the other bits mean on the other system.

## Reading and writing FreeBSD's UFS2 (aiBSD)

The interoperation built on these rules is Roadmap item I3
([Roadmap](Roadmap#phase-2--the-desktop)): the mount decides which
system's meanings apply from evidence (FreeBSD's superblock check
hash, NetBSD's quota magic and journal fields), a mount option
overrides it, and conflicting or missing evidence means a read-only
mount until the option is given.  Then FreeBSD's check hashes are kept
up to date on write, and `fsck_ffs` replays FreeBSD's soft-updates
journal.

## Source pointers

`sys/ufs/ffs/fs.h` (the superblock, `fs_flags` bits, `FS_KNOWN_FLAGS`,
`FS_INTERNAL`, the journal and quota fields); `sys/ufs/ufs/dinode.h`,
`sys/ufs/ufs/dir.h`; `sys/ufs/ffs/ffs_alloc.c`, `ffs_balloc.c`
(allocation); `sys/kern/vfs_wapbl.c` (the log); `sys/ufs/ffs/ffs_vfsops.c`
(`ffs_mountfs()`, `ffs_reload()`, the update path in `ffs_mount()`);
`sys/ufs/ffs/ffs_wapbl.c` (`ffs_wapbl_replay_start()`);
`sys/ufs/ffs/ffs_quota2.c` (`ffs_quota2_mount()`); `ffs_snapshot.c`.
fs(5), wapbl(4), fss(4), newfs(8), dumpfs(8), fsck_ffs(8), fssconfig(8).  FreeBSD's
`sys/ufs/ffs/fs.h` (`FS_NFS4ACLS`, `FS_METACKHASH`, `FS_SUPPORTED`,
the `CK_*` bits) and `sbin/newfs/mkfs.c`.
