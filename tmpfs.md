*Part B5, chapter 7 (The kernel: files and storage) · previous: [UFS2 between NetBSD and FreeBSD](UFS2-between-NetBSD-and-FreeBSD) · [contents](Home) · next: [The NFS client](The-NFS-client)*

# tmpfs

tmpfs keeps a whole file system in memory: nodes and directory
entries in kernel memory, file data in anonymous UVM objects, so that
data pages go to swap under pressure like any process memory.  It has
no on-disk format, no buffer cache and no block allocation, which makes
it the smallest complete file system on NetBSD's VFS and a good one to
read first.  It is MP-safe (`IMNT_MPSAFE`) and supports shared-lock and
lockless name-cache lookups (`IMNT_SHRLOOKUP`, `IMNT_NCLOOKUP`), so it
is the baseline other file systems are measured against.

## Nodes

A `tmpfs_node_t` (`sys/fs/tmpfs/tmpfs.h`) is the inode: type, ID and
generation, size, owner, mode, flags, link count, the four times, a
lock list for advisory locks, and a part by type:

| Type | Holds |
|---|---|
| `VREG` | an anonymous UVM object (`uao_create()`) with the data, and its size in pages |
| `VDIR` | the list of entries, the parent node, the readdir position state |
| `VLNK` | the target string |
| `VBLK`, `VCHR` | the device number |

All nodes of a mount are on one list, `tm_nodes`, under `tm_lock`.
Node IDs are not inode numbers on a disk; file handles (for NFS
export) carry the ID and generation and are resolved by walking that
list (`tmpfs_fhtovp()`).

**Nodes and vnodes.**  A node has at most one vnode (`tn_vnode`), made
through the vnode cache with the node's address as key
(`vcache_get()`, `tmpfs_loadvnode()`).  For a regular file the vnode's
UVM object shares its lock with the node's anonymous object, and
tmpfs's `getpages` and `putpages` pass page requests on to that object:
the vnode has no pages of its own, the anonymous object is the page
cache and the only copy of the data at once.

**Life and reference counting.**  The link count is the node's
reference count: a file has one per hard link, a directory one for
`.` plus one per subdirectory (its `..`).  A node is created with its
first directory entry (`tmpfs_construct_node()`, `tmpfs_dir_attach()`)
and destroyed only when its link count is 0 and its vnode is
reclaimed (`tmpfs_reclaim()` calls `tmpfs_free_node()`); an unlinked
file that is still open keeps its data until the last close.  A node
whose vnode is reclaimed while it still has links simply loses the
vnode and gets a new one at the next lookup.  `tn_holdcount` keeps a
node alive while a lookup without a vnode is under way (as in
`tmpfs_fhtovp()`); the last holder of a node marked reclaimed frees it.

## Directories

A directory is a list of `tmpfs_dirent_t` (name, length, node).
`tmpfs_dir_lookup()` compares names along the list, which is linear in
the size of the directory; the VFS name cache in front of it answers
repeated lookups without reaching it.  An index per directory, and a
lookup of nodes by number for file handles, are
[Backlog](Backlog#netbsd-core-changes) row 148.  `tn_dirent_hint` remembers the
entry that names a node (unique unless the node has several hard
links), so that removing or renaming it needs no search.

`readdir` positions are **sequence numbers**, not list positions: each
entry gets a number when it is first returned (`tmpfs_dir_getseq()`),
from a counter, or once the counter runs out from a vmem(9) arena of
free numbers, so offsets stay valid while entries are added and
removed between calls.  `.` and `..` have fixed numbers.

Rename goes through the common genfs rename code
(`tmpfs_rename.c`), which takes the locks of both directories in the
safe order and checks the cases (moving a directory under itself,
replacing an entry) once for all file systems that use it.

## Memory accounting

A mount has a size limit (`-s`; without one, only the system's memory
limits it) and a node limit (`-n`, by default 3 plus one per KiB of
the size limit).  Every allocation is charged
against the mount (`tmpfs_mem_incr()`, under `tm_acc_lock`): nodes,
entries, names and symlink targets, and for regular files **every page
up to the file size**, holes included, charged when the file grows
(`tmpfs_reg_resize()`).  Growth beyond the limit fails with `ENOSPC`.
The effective limit is the smaller of the mount's limit and what the
system could still provide: free memory and free swap, plus file cache
pages, minus wired pages and the page daemon's free target
(`tmpfs_bytes_max()`).  Because growth reserves its pages,
`posix_fallocate()` (aiBSD) only needs to grow the file: a range inside
it is already reserved.

Shrinking a file zeroes the tail of the new last page and drops the
pages and swap slots past the end (`uao_dropswap_range()`), returning
them to the account.

## Data: read, write and mappings

`tmpfs_read()` and `tmpfs_write()` copy through UBC windows on the
anonymous object (`ubc_uiomove()`), as disk file systems do through
their vnode's pages.  A write past the end first grows the file, and shrinks it back if
the copy fails.
There is no write-back: pages are dirty from the start and stay so
until freed; under memory pressure the page daemon writes them to swap
through the anonymous object's pager.

**Times** are updated lazily.  Operations set bits in `tn_tflags`
(atomically, without a lock, `tmpfs_update_lazily()`); the times are
written from the clock under `tn_timelock` when someone needs them
(`getattr`, `fsync`, inactive, or a synchronous update).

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

## Locks

| Lock | Protects |
|---|---|
| vnode lock of a directory | its entry list, sequence numbers, the parent link of its subdirectories |
| vnode lock of a node | size, attributes, the type-specific part |
| object lock (`vmobjlock`, shared by vnode and anonymous object) | the file's pages |
| `tn_timelock` | the times when pending updates are applied |
| `tm_lock` | the mount's node list, node creation and destruction |
| `tm_acc_lock` | the memory and node accounting |

Vnode locks are taken in the VFS order (a directory before the nodes
in it); the other locks are taken under them and held briefly.

## Rules

1. Charge before allocating and uncharge after freeing, for every
   object of a mount; the counters must return to zero at unmount.
2. A node is freed only from reclaim with no links left, or by the
   last holder of a reclaimed node; never directly.
3. Change a directory's entries only with its vnode locked
   exclusively, and keep the parent link and link counts consistent in
   the same step.
4. Data lives only in the anonymous object: anything that must survive
   (dirty state, swap slots) must stay there, never in the vnode.

## Source pointers

- `sys/fs/tmpfs/tmpfs.h` (structures), `tmpfs_subr.c` (nodes,
  directories, resizing, times), `tmpfs_vnops.c`, `tmpfs_vfsops.c`,
  `tmpfs_mem.c` (accounting), `tmpfs_rename.c`, `TODO`
- `sys/uvm/uvm_aobj.c` (anonymous objects)
- mount_tmpfs(8)
- `tests/fs/tmpfs/`
