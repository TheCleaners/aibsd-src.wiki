*Part B5, chapter 8 (The kernel: files and storage) · previous: [WAPBL: the metadata log](WAPBL-the-metadata-log) · [contents](Home) · next: [The NFS client](The-NFS-client)*

# tmpfs

tmpfs keeps a whole file system in memory: nodes and directory
entries in kernel memory, file data in anonymous UVM objects, so that
data pages go to swap under pressure like any process memory.  It has
no on-disk format, no buffer cache and no block allocation, which makes
it the smallest complete file system on NetBSD's VFS and a good one to
read first.  It is MP-safe (`IMNT_MPSAFE`) and supports shared-lock and
lockless name-cache lookups (`IMNT_SHRLOOKUP`, `IMNT_NCLOOKUP`), so it
is the baseline other file systems are measured against.  This chapter
covers its structure, nodes and directories (with what an index would
change), how a file is created and looked up, memory accounting and
limits, the data path, where a file's pages live (memory or swap) and
how they are lent, whiteouts, mounting and unmounting, and the locks.

## The structure at a glance

```mermaid
flowchart TD
  %% level: 2. Parent: the level 1 map (Diagrams). Children: where a tmpfs file's data page is (below).
  %% code: sys/fs/tmpfs/tmpfs.h tmpfs_mount, tmpfs_node, tmpfs_dirent; sys/fs/tmpfs/tmpfs_subr.c tmpfs_newvnode, tmpfs_loadvnode, tmpfs_dir_attach; sys/kern/vfs_vnode.c vcache_get; sys/uvm/uvm_aobj.c
  M["tmpfs_mount:<br/>tm_nodes list, limits, accounting"] --> R["root node"]
  M --> N["every node<br/>on tm_nodes"]
  R --> D["directory node:<br/>list of entries, parent link"]
  D --> E["tmpfs_dirent:<br/>name, sequence number"]
  E --> F["file node:<br/>attributes, link count"]
  F --> A["anonymous UVM object"]
  A --> P["resident pages"]
  A --> S["swap slots"]
  V["vnode, from the vnode cache,<br/>keyed by the node's address"] <--> F
  V -. "shares the object lock,<br/>page requests passed on" .-> A
```

*Level 2 ([diagrams](Diagrams)).  What is a tmpfs mount made of?*
Nodes live on the mount's list whether or not they have a vnode; a
vnode is made on demand and shares the anonymous object's lock, and the
object is the only copy of the file's data.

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
entry gets a number when it is added to the directory
(`tmpfs_dir_getseq()`, from `tmpfs_dir_attach()`), so offsets stay
valid while entries are added and removed between calls.  Numbers below
2^30 come from a counter; once it has run out, numbers between 2^30 and
2^31 come from a vmem(9) arena of the directory and go back to it when
their entries are removed; an emptied directory starts counting again.
`.`, `..` and the end of the directory have fixed numbers 0, 1 and 2,
and all numbers stay below 2^31, so they fit a 32-bit offset.  A
readdir that continues where the last one stopped finds its place
directly (`tn_readdir_lastp`, one per directory); a seek elsewhere
walks the list.

### What an index would change

Every operation on a directory starts from its list, and the costs
follow from that:

| Operation | How it finds its entry | Cost |
|---|---|---|
| lookup of an existing name | name cache first, then the list | constant for repeated names, linear on a miss |
| lookup that finds nothing | a negative name-cache entry, then the list | linear on a miss |
| create | always the list (a lookup for a create skips negative entries) | linear, so filling a directory with *n* files is quadratic |
| remove, rename of a file with one link | the node's entry hint | constant |
| readdir, continuing where the last call stopped | the entry the last call stopped at | constant per entry |
| readdir after a seek, or after another reader of the same directory | the list, by sequence number | linear |
| file handle to node (NFS) | the mount's node list | linear in the number of files |

An index per directory, keyed by the name (a hash table or a tree),
would make lookups and creates independent of the directory's size, at
the price of memory per entry and per directory and of resizing as a
directory grows; the sequence numbers would stay as they are, so
readdir order and offsets would not change.  A table from node number
to node would do the same for file handles.  Both are
[Backlog](Backlog#netbsd-core-changes) row 148.

Rename goes through the common genfs rename code
(`tmpfs_rename.c`), which takes the locks of both directories in the
safe order and checks the cases (moving a directory under itself,
replacing an entry) once for all file systems that use it.

## Creating a file, step by step

`tmpfs_create()`, `tmpfs_mkdir()`, `tmpfs_mknod()` and `tmpfs_symlink()`
all end in `tmpfs_construct_node()` (`tmpfs_subr.c`), called with the
directory's vnode locked exclusively after a lookup for `CREATE` has
found no entry:

1. For a symbolic link, the target string is allocated and charged to
   the mount (rounded up to 32 bytes).
2. A directory entry is allocated and charged, with a copy of the name.
3. `vcache_new()` asks tmpfs for a new vnode (`tmpfs_newvnode()`):
   - the directory must still have links (an unlinked directory takes
     no new entries) and, for a new directory, fewer than `LINK_MAX`;
   - a node comes from the mount's pool, charged and counted against
     the node limit (`ENOSPC` past either);
   - its ID is derived from its address, its generation is a random
     non-zero number (zero marks a dead node), the four times are now;
   - the owner is the caller's effective user, the group is the
     directory's group;
   - the part by type: a regular file gets its anonymous object,
     created with the largest size an object can have, so that the
     file can grow without replacing it; a directory starts with one
     link, for its `.`;
   - the vnode is set up (`tmpfs_init_vnode()`: for a regular file the
     shared object lock) and the node joins `tm_nodes`.
4. The new vnode is locked; a whiteout under the same name, if any, is
   removed (see [Whiteouts](#whiteouts-and-union-mounts)).
5. `tmpfs_dir_attach()` links the entry: it takes a sequence number,
   points the entry at the node and raises the node's link count, sets
   the node's entry hint, appends the entry to the directory's list and
   grows the directory's size by one entry; for a new directory it also
   sets the parent link and raises the parent's link count for `..`.
6. The directory's modification and change times are marked, and the
   new name is entered in the name cache.

Each step that fails undoes the earlier ones in reverse order, so the
mount's counters stay exact.

## A lookup

`tmpfs_lookup()` runs with the directory's vnode locked (shared for
ordinary lookups, since the mount sets `IMNT_SHRLOOKUP`):

1. After the directory's search check, the **name cache** answers
   first (`cache_lookup()`): a positive entry gives the vnode, a
   negative entry gives `ENOENT`, both without touching tmpfs's lists.
2. An unlinked directory is empty, without `.` or `..`.
3. `..` is the directory's parent link (`tn_parent`), `.` the
   directory itself; neither is in the list.
4. Otherwise `tmpfs_dir_lookup()` walks the list.  A name that is not
   there is `ENOENT`, except as the last component of a create or a
   rename, where it is `EJUSTRETURN`: the caller goes on to create the
   entry.
5. A found node is turned into a vnode with `vcache_get()`, keyed by
   the node's address, which calls `tmpfs_loadvnode()` if the node has
   no vnode now.
6. The result, found or not found, is entered in the name cache,
   except for a create.

With `IMNT_NCLOOKUP`, namei walks cached components without calling
tmpfs at all (`cache_lookup_linked()`).  It checks search permission
itself, from the owner and mode that tmpfs gives the cache for each
directory vnode (`cache_enter_id()`, called when the vnode is set up
and after every `chmod` and `chown`).  For a removal, namei drops the
cache entry of the last component and enters none; rename purges the
entries of both directories and both nodes
(`genfs_rename_cache_purge()`), and `rmdir` purges the parent's.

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

## Limits at a glance

| Limit | Value | Where |
|---|---|---|
| memory | the mount's `-s` size, or what the system could still provide if smaller | `tmpfs_bytes_max()` |
| nodes | the mount's `-n`, by default 3 plus one per KiB of the size limit | `tm_nodes_max` |
| name length | 255 bytes (`_PC_NAME_MAX`) | `TMPFS_MAXNAMLEN` |
| links per node | `LINK_MAX` (a new subdirectory counts against its parent) | `tmpfs_newvnode()` |
| file size | 64-bit offsets (`_PC_FILESIZEBITS`), within the memory limit | `tmpfs_reg_resize()` |
| entries per directory | 2^30 numbered by counter, then another 2^30 reused | `tmpfs_dir_getseq()` |

statfs(2) reports the memory limit in pages as the size
(`f_blocks`), the pages still available as free (`f_bfree`,
`f_bavail`), and as free nodes the smaller of the nodes left under the
node limit and the nodes the free memory could hold
(`tmpfs_statvfs()`).  Since the memory limit follows free memory and
swap, `df` shows a tmpfs mount shrinking as the rest of the system uses
memory, though no file has changed.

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

## Where a file's pages live

A page of a regular file is in one of four states, kept by the
anonymous object (`sys/uvm/uvm_aobj.c`) and the page daemon, not by
tmpfs:

- **absent**: no page and no swap slot; it reads as zeros.  A file's
  holes and its never-touched pages are absent and cost no memory,
  though the accounting has charged them (above).
- **resident, no slot**: in memory only.
- **swapped**: on swap only; the object records the slot.
- **resident with a slot**: in memory, with an identical copy on swap.

The object finds slots in a table: an array for a small object, a hash
of 16-page clusters (up to 256 buckets) for a large one.  Since tmpfs
creates every object with the largest size, its files always use the
hash.

```mermaid
stateDiagram-v2
  %% level: 3. Parents: how memory comes back when it runs short (Swap and the page daemon), what a tmpfs mount is made of (above). Children: none.
  %% code: sys/uvm/uvm_aobj.c uao_get, uao_find_swslot, uao_set_swslot, uao_dropswap_range, uao_pagein_page; sys/uvm/uvm_pdaemon.c uvmpd_scan_queue, uvmpd_dropswap; sys/fs/tmpfs/tmpfs_subr.c tmpfs_reg_resize
  [*] --> Absent
  Absent --> Resident: first fault, a zeroed page
  Resident --> Swapped: page daemon writes it to a new slot, frees the page
  Swapped --> Both: fault reads the slot back, the slot is kept
  Both --> Swapped: page daemon, unmodified, frees the page without a write
  Both --> Resident: page daemon finds it modified, or swap short, or swapoff, the slot is freed
  Resident --> Absent: truncate
  Swapped --> Absent: truncate drops the slot
  Both --> Absent: truncate
  Resident: resident, no slot
  Swapped: on swap only
  Both: resident with a slot
  Absent: absent, reads as zeros
```

*Level 3 ([diagrams](Diagrams)).  Where is a tmpfs file's data page,
and what moves it?*  Only the page daemon writes to swap, and only
faults read from it; a page read back keeps its slot until it is
modified, so an unmodified page can leave memory again without a write.

The transitions in detail:

- **First fault** (`uao_get()`): a page is allocated, zeroed unless
  the caller is about to overwrite all of it (a write that covers the
  whole page), and marked as "not known to be clean" so the page
  daemon checks the hardware's modified bit before it frees it.
- **Page-out**: the page daemon takes a dirty swap-backed page, frees
  any old slot, since the data has changed (`uvmpd_dropswap()`), writes
  the page with others to a new cluster of slots, records the slot in
  the object and frees the page.
- **Fault on a swapped page**: the page is read from its slot
  synchronously, and the slot stays recorded.  A page the daemon later
  finds unmodified is freed without a write; a modified one loses its
  slot before it is written again.
- **Swap short**: when free memory is below target, the last scan
  freed nothing and every swap slot is allocated, the page daemon frees
  the slots held by resident pages on the active queue
  (`uvmpdpol_balancequeue()`); those pages become dirty again, and the
  freed slots take other pages.
- **swapoff** (`uao_swap_off()`): every page with a slot on the device
  is read in, its slot freed, and the page marked dirty.
- **Truncate** (`tmpfs_reg_resize()`): pages past the new end are freed
  and their slots dropped with `uao_dropswap_range()`.

## Page loans

UVM can **lend** a page to another part of the kernel instead of
copying it (`sys/uvm/uvm_loan.c`): the page's owner keeps it, the
borrower maps it read-only and wired, the page's loan count goes up,
and every user mapping of it becomes read-only.  A tmpfs file's pages
are lent in two ways:

- the **NFS server** answers a READ by lending the file's pages to the
  reply's mbufs (`nfsrv_read()`, `uvm_loanuobjpages()` on the vnode's
  object, which for tmpfs reaches the anonymous object through
  `tmpfs_getpages()`); this is on by default (`nfsd_use_loan`);
- a **socket send** may lend the pages of the user's buffer, which can
  be a mapping of a tmpfs file, when it is large enough
  (`sock_loan_thresh`); multiprocessor kernels leave this off.

While a page is lent:

- **writing breaks the loan, not the borrower**: a write through UBC
  (`ubc_alloc()`, `ubc_fault()`) or a store through a mapping (which
  faults, since the page is read-only) copies the page first
  (`uvm_loanbreak()`), puts the copy in the file's place, and lets the
  borrower keep the old contents; the reply on the wire is the file as
  it was when it was read;
- the page is wired, so the page daemon does not send it to swap;
- if the file is truncated or removed meanwhile, the anonymous object
  **disowns** the page: it becomes an orphan, freed when the last loan
  ends (`uvm_unloanpage()`).

The mount's account charges by file size, so a disowned page is no
longer charged to the mount, although it stays in memory until the
borrower lets go.

## Whiteouts and union mounts

tmpfs can be the upper layer of a union mount (`mount -o union`,
unionfs), which needs **whiteouts**: entries that hide a name in the
layer below.  A whiteout is a directory entry whose node pointer is the
marker `TMPFS_NODE_WHITEOUT`:

- `VOP_WHITEOUT` creates one (`CREATE`) or removes one (`DELETE`); a
  removal with `DOWHITEOUT` turns the removed entry into a whiteout.
- A lookup that meets one reports `ISWHITEOUT` with `ENOENT` (or
  `EJUSTRETURN` for a create); creating a file under that name removes
  the whiteout first and marks the new node opaque (`UF_OPAQUE`), so the
  lower layer's directory of the same name stays hidden.
- readdir returns it with type `DT_WHT` and file number 1.
- A directory that ever held a whiteout carries a flag in the top bit
  of its generation number.  `rmdir` of a directory with entries fails
  at once without it, and with it scans for entries that are not
  whiteouts, then frees the whiteouts with the directory.

## Mounting, changing limits, unmounting

`tmpfs_mount()` (`tmpfs_vfsops.c`) takes the size and node limits and
the root's owner, group and mode from mount_tmpfs(8), creates the root
directory, and sets the mount's flags (`IMNT_MPSAFE`,
`IMNT_SHRLOOKUP`, `IMNT_NCLOOKUP`, `IMNT_CAN_RWTORO`).

A remount (`mount -u`) may change:

- the size limit, to any value above what is in use
  (`tmpfs_mntmem_set()`, `EBUSY` otherwise);
- the node limit, to any value not below the number of nodes;
- read-write to read-only, after closing files open for writing
  (`vflush()` with `WRITECLOSE`, and `FORCECLOSE` with `-f`);
- the root's owner, group and mode.

`tmpfs_unmount()` flushes the vnodes (`vflush()`), then frees
everything in two rounds over `tm_nodes`: first every directory's
entries, detached and freed, then every node, which detaches a regular
file's anonymous object and with it its pages and swap slots.  The
memory and node counters reach zero at the end.

## Compared with FreeBSD

FreeBSD's tmpfs (`sys/fs/tmpfs`) has the same structure, with three
differences:

- **Directories** are red-black trees keyed by a 32-bit FNV hash of
  the name, with colliding names in a list under the tree node; a
  lookup is logarithmic in the directory's size.  The readdir cookie
  is the hash itself, with flags for collisions, instead of a sequence
  number drawn per entry.
- **Pages**: a regular file's vnode uses the node's swap-backed object
  as its own VM object (`v_object`), through a pager type of its own
  that derives from the swap pager.  NetBSD keeps the vnode's object
  separate, shares its lock with the anonymous object and passes page
  requests on to it.
- **Extended attributes** are supported, with a separate memory limit.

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
5. A directory's size is its number of entries times the size of an
   entry, whiteouts included; `.` and `..` are not entries.
6. Shrinking a file frees the pages and drops the swap slots past the
   new end in the same step, and returns their charge.
7. A node's generation is never zero while it lives, and its top bit
   is the directory's whiteout flag, not part of the generation.
8. A page that is lent out is never written in place: writers take a
   copy first, and an owner that frees a lent page only disowns it.

## Source pointers

- `sys/fs/tmpfs/tmpfs.h` (structures), `tmpfs_subr.c` (nodes,
  directories, resizing, times), `tmpfs_vnops.c`, `tmpfs_vfsops.c`,
  `tmpfs_mem.c` (accounting), `tmpfs_rename.c`, `TODO`
- `sys/uvm/uvm_aobj.c` (anonymous objects, swap slots),
  `sys/uvm/uvm_pdaemon.c` (page-out), `sys/uvm/uvm_loan.c` (loans)
- `sys/kern/vfs_cache.c` (`cache_lookup`, `cache_lookup_linked`,
  `cache_enter_id`)
- mount_tmpfs(8)
- `tests/fs/tmpfs/`
