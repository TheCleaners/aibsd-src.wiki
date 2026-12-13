*Part B5, chapter 6 (The kernel: files and storage) · previous: [UFS2 between NetBSD and FreeBSD](UFS2-between-NetBSD-and-FreeBSD) · [contents](Home) · next: [The NFS client](The-NFS-client)*

# tmpfs

*Status: todo — scope and source pointers only.*

A file system kept in memory: nodes and directory entries in kernel
memory, file data in anonymous UVM objects (so it pages to swap under
pressure), and why it is the simplest complete example of a file
system on NetBSD's VFS.  It is MP-safe (`IMNT_MPSAFE`), which makes it
the baseline that other file systems are measured against.

## Source pointers

- `sys/fs/tmpfs/` (`tmpfs_vfsops.c`, `tmpfs_vnops.c`,
  `tmpfs_subr.c`, `tmpfs.h`)
- mount_tmpfs(8)
