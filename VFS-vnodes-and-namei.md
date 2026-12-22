*Part B5, chapter 1 (The kernel: files and storage) · previous: [Shared memory objects](Shared-memory-objects) · [contents](Home) · next: [Files, descriptors and device nodes](Files-descriptors-and-device-nodes)*

# VFS, vnodes and namei

*Status: todo — scope and source pointers only.*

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

## Source pointers

- `sys/sys/vnode.h`, `sys/kern/vnode_if.src` (every operation and its
  locking), `sys/kern/vnode_if.c`
- `sys/kern/vfs_vnode.c` (life cycle), `vfs_lookup.c` (namei),
  `vfs_cache.c` (name cache), `vfs_mount.c`, `vfs_syscalls.c`
- `sys/miscfs/genfs/`
- vnode(9), vnodeops(9), vfsops(9), namei(9), namecache(9)
