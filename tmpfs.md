*Part B5, chapter 6 (The kernel: files and storage) · previous: [UFS2 between NetBSD and FreeBSD](UFS2-between-NetBSD-and-FreeBSD) · [contents](Home) · next: [The NFS client](The-NFS-client)*

# tmpfs

*Status: partial — one mechanism written; the rest is scope and source pointers.*

A file system kept in memory: nodes and directory entries in kernel
memory, file data in anonymous UVM objects (so it pages to swap under
pressure), and why it is the simplest complete example of a file
system on NetBSD's VFS.  It is MP-safe (`IMNT_MPSAFE`), which makes it
the baseline that other file systems are measured against.

## Times for writes through a mapping

A `write(2)` to a file updates its modification and change times
directly, but a store through a `MAP_SHARED` mapping does not pass
through the file system: the only moment the file system sees it is
the **write fault** on a page not yet writable.  tmpfs's `getpages`
therefore marks `st_mtime` and `st_ctime` for update when it hands out
a page for writing; a change of the data is a change of the file, so
both times move, as UFS does through `GOP_UPDATE_MODIFIED`.

One fault per page is not enough on its own: after the first store the
page stays writable, and later stores fault no more.  Disk file systems
reset that when they write the page back: the writeback takes write
access away, so the next store faults and marks the times again.
tmpfs has no backing store to write to, so `tmpfs_putpages()` does the
same step explicitly when it is asked to clean (`msync`, `fsync`,
`PGO_CLEANIT`): for each page modified through a mapping, it marks the
page dirty and takes write access away.  The pages stay **dirty**,
since the anonymous object holds the only copy of the data; under
memory pressure they go to swap, not away.  So every store after an
`msync` is seen again, as on a disk file system.

`tests/fs/tmpfs/t_times.sh` (`mmap_write`) stores through a mapping in
three `msync` cycles and checks that both times advance in each.

## Source pointers

- `sys/fs/tmpfs/` (`tmpfs_vfsops.c`, `tmpfs_vnops.c`,
  `tmpfs_subr.c`, `tmpfs.h`)
- mount_tmpfs(8)
