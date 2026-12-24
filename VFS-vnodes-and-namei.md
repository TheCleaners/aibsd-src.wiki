*Part B5, chapter 1 (The kernel: files and storage) · previous: [Swap and the page daemon](Swap-and-the-page-daemon) · [contents](Home) · next: [Files, descriptors and device nodes](Files-descriptors-and-device-nodes)*

# VFS, vnodes and namei

*Status: partial — the keys of the vnode cache and rename are written; the
rest of the layer is still to do.*

The layer between system calls and file systems: the vnode, its
reference counts and life cycle (`vcache`, reclaim), the vnode
operations vector and how `VOP_*` calls dispatch through
`vnode_if.c`, vnode locking and `vop_pre()`'s kernel lock for file
systems without `IMNT_MPSAFE`, path lookup (`namei`, the name cache,
shared lookups), mount points and `struct mount`, and genfs, the code
file systems share.

Until it is written: [Files, descriptors and device nodes](Files-descriptors-and-device-nodes)
for the layer above, [Block I/O and caches](Block-I-O-and-caches) for
the layer below.

## Keys of the vnode cache

A file system finds its vnodes in the cache by a key of its own
choosing (`vcache_get()`, `vcache_rekey_enter()`), and a key must stay
unique for as long as it is in the cache.  The memory address of an
object is no such key when the object can be freed and reused before
the key is gone: reclaiming a vnode frees the file system's node before
the vnode leaves the cache, so the next node allocated at that address
can ask for a key that is still taken.  msdosfs moves a file that is
deleted while still open to a key of its own -- its directory slot and
a number -- and takes that number from a counter that is never reused,
not from the node's address (`sys/fs/msdosfs/msdosfs_lookup.c`).  A
failed rekey is an assertion failure where it happens, not an error
that is ignored and turns up later in `vcache_rekey_exit()`.

## Renaming: locks and the hierarchy

`rename` is the one operation that changes two directories at once,
and the only one that moves a directory to another place in the tree.
Two rules follow: the two directories and the two files must be locked
without deadlocking against another rename or lookup, and a directory
must not be moved below itself, which would cut a subtree off from the
root and make its `..` entries lead in a circle.

**The system call** (`do_sys_renameat()`, `sys/kern/vfs_syscalls.c`)
looks up both names, then, with no vnode locked, takes the mount's
**rename lock** (`VFS_RENAMELOCK_ENTER`, a mutex per mount:
`genfs_renamelock_enter()`).  While a rename holds it, no other rename
on that file system can change which directory lies below which, so
the hierarchy the rename examines stays as it is.  It then calls
`VOP_RENAME`, whose historical locking protocol does not lend itself to
correct code; file systems built on genfs drop the vnodes it hands
them (`genfs_insane_rename()`) and start again in
`genfs_sane_rename()` (`sys/miscfs/genfs/genfs_rename.c`), with the
file system's own primitives in a `struct genfs_rename_ops`: lock a
directory, look a name up in a locked directory, walk the hierarchy,
tell whether a directory is empty, and change the entries.

**genfs_sane_rename**, step by step:

1. A last component `..` on either side is refused (`EINVAL`).
2. **Both names are looked up again, under the locks** (the
   lookups the system call made are only a hint, since nothing was
   locked after them):
   - *One directory* (`genfs_rename_enter_common()`): lock it, look up
     both names, then lock the source and the target, if there is one.
   - *Two directories* (`genfs_rename_enter_separate()`): first the
     **genealogy** (`gro_genealogy`): walk from the target directory up
     through `..` to the root.  If the walk meets the source directory,
     it reports the directory just below it on the path, the
     *intermediate node*.  Then `genfs_rename_lock()` locks in the
     tree's order, **ancestors before descendants**: if the source
     directory is an ancestor of the target directory, the source
     directory, then the source if it is a directory, then the target
     directory and the target; otherwise the target side first.  A
     non-directory is a leaf, so it is locked last, after both
     directories: locking it earlier could deadlock against a hard link
     to the same file on the other side.
3. **The shape is checked**, all under the locks: renaming `.` or onto
   `.`, a source that is the other side's directory (`rename("x",
   "x/y")`), a mount point on either side (`EBUSY`), and a source that
   is the intermediate node, which would move a directory below itself
   (`EINVAL`).  If source and target are the same file, the rename does
   nothing.  A directory may replace only an empty directory
   (`ENOTEMPTY`), and only a directory may replace one (`ENOTDIR`,
   `EISDIR`).
4. `gro_rename` changes the entries, and kqueue watchers of the
   directories and files are told.

**The genealogy walk** holds one directory lock at a time: it locks a
directory, reads its `..` entry, unlocks it, and only then locks the
parent, since holding the child while locking the parent would invert
the tree's order.  The rename lock is what keeps the answer valid
after the locks are dropped.  A directory found removed on the way is
`ENOENT`.  A file system that may be damaged bounds the walk: v7fs
stops after as many steps as there are inode numbers and answers
`EIO`, since a longer chain of `..` entries can only be a loop.

The file systems on genfs's rename are ffs and the other UFS
variants (`ufs_rename.c`), lfs, ext2fs, msdosfs, tmpfs, udf and v7fs
(`sys/fs/v7fs/v7fs_rename.c`).  A file system that implements rename
on its own must give the same guarantees itself.  Two of them are
easy to miss.  A directory changed without its lock loses updates: v7fs
keeps a directory's inode in its vnode, and a `mkdir` or `rmdir` in the
same directory writes it back over the rename's change.  And the
hierarchy is checked before anything is changed: a move refused after
the old target was removed leaves the rename half done.

## Source pointers

- `sys/sys/vnode.h`, `sys/kern/vnode_if.src` (every operation and its
  locking), `sys/kern/vnode_if.c`
- `sys/kern/vfs_vnode.c` (life cycle), `vfs_lookup.c` (namei),
  `vfs_cache.c` (name cache), `vfs_mount.c`, `vfs_syscalls.c`
- `sys/miscfs/genfs/` (`genfs_rename.c`: rename for the file systems
  built on genfs)
- vnode(9), vnodeops(9), vfsops(9), namei(9), namecache(9)
