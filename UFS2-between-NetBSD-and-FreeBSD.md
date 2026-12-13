*Part B5, chapter 5 (The kernel: files and storage) · previous: [Block I/O: the page cache, the buffer cache and struct buf](Block-I-O-and-caches) · [contents](Home) · next: [Wi-Fi and net80211](Wi-Fi-and-net80211)*

# UFS2 between NetBSD and FreeBSD

NetBSD's FFS and FreeBSD's UFS are the same file system by descent:
both come from 4.4BSD's FFS, both read UFS1 and the 64-bit UFS2 that
FreeBSD introduced, and both define the format in a header of the same
name, `sys/ufs/ffs/fs.h`.  NetBSD's copy still opens with the note
"COORDINATE ON-DISK FORMAT CHANGES WITH THE FREEBSD PROJECT".  The
coordination did not hold everywhere.  The superblock's feature flags,
`fs_flags`, gave some of the same bits different meanings in the two
systems, and both meanings are now on disks in the field.  This page
explains where they diverged, what each kernel does with the other's
bits, and the rule that follows.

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

## Source pointers

`sys/ufs/ffs/fs.h` (`fs_flags` bits, `FS_KNOWN_FLAGS`, `FS_INTERNAL`,
the superblock's journal and quota fields); `sys/ufs/ffs/ffs_vfsops.c`
(`ffs_mountfs()`, `ffs_reload()`, the update path in `ffs_mount()`);
`sys/ufs/ffs/ffs_wapbl.c` (`ffs_wapbl_replay_start()`);
`sys/ufs/ffs/ffs_quota2.c` (`ffs_quota2_mount()`).  FreeBSD's
`sys/ufs/ffs/fs.h` (`FS_NFS4ACLS`, `FS_METACKHASH`, `FS_SUPPORTED`,
the `CK_*` bits) and `sbin/newfs/mkfs.c`.
