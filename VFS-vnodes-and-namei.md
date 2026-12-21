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

## Source pointers

- `sys/sys/vnode.h`, `sys/kern/vnode_if.src` (every operation and its
  locking), `sys/kern/vnode_if.c`
- `sys/kern/vfs_vnode.c` (life cycle), `vfs_lookup.c` (namei),
  `vfs_cache.c` (name cache), `vfs_mount.c`, `vfs_syscalls.c`
- `sys/miscfs/genfs/`
- vnode(9), vnodeops(9), vfsops(9), namei(9), namecache(9)
