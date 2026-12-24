*Part B5, chapter 1 (The kernel: files and storage) · previous: [Swap and the page daemon](Swap-and-the-page-daemon) · [contents](Home) · next: [Files, descriptors and device nodes](Files-descriptors-and-device-nodes)*

# VFS, vnodes and namei

The **virtual file system** layer sits between the system calls and
the file systems.  A system call works on **vnodes**, one per active
file, and asks the file system through **vnode operations** (`VOP_*`);
path names become vnodes through **namei**, helped by the **name
cache**; and each mounted file system is a `struct mount` with its own
operations.  [Files, descriptors and device nodes](Files-descriptors-and-device-nodes)
covers the layer above (descriptors and `struct file`),
[Block I/O and caches](Block-I-O-and-caches) the layer below.

## The vnode

`struct vnode` (`sys/sys/vnode.h`) is the file system-independent
part of an active file; the file system's own node (an inode, a tmpfs
node, an nfsnode) hangs off `v_data`.  Each field is marked in the
header with the lock that protects it.

| Field | Meaning |
|---|---|
| `v_uobj` | the UVM object holding the file's pages ([UVM internals](UVM-internals)); its lock (`vmobjlock`) guards the pages |
| `v_interlock` | a mutex for the vnode's counts, state and flags |
| `v_usecount` | references: open files, current directories, mount points, lookups in progress |
| `v_holdcnt` | holds by buffers and pages, which keep the vnode from being recycled but not from being reclaimed |
| `v_writecount` | opens for writing (see `VI_TEXT` in [exec](exec-and-ELF-loading#the-elf-loader)) |
| `v_type`, `v_tag` | `VREG`, `VDIR`, `VLNK`, `VCHR`, `VBLK`, `VSOCK`, `VFIFO`; which file system |
| `v_op` | the operations vector |
| `v_mount` | the mount it belongs to |
| `v_mountedhere` / `v_socket` / `v_specnode` / `v_fifoinfo` | by type: what is mounted on a directory, the socket bound to a local socket's name, the device, the FIFO state |
| `v_iflag`, `v_vflag`, `v_uflag` | flags under the interlock, the vnode lock, or the owner (`VV_ROOT` a mount's root, `VV_MPSAFE`, `VI_TEXT`, ...) |

The rest lives in `struct vnode_impl` (`sys/sys/vnode_impl.h`), private
to the VFS: the cache key, the state, the LRU links, the name-cache
tree and the vnode lock.

## Life of a vnode

Vnodes are found and made by the **vnode cache** (`sys/kern/vfs_vnode.c`).
A file system looks a node up by a key of its own (an inode number, a
file handle) with `vcache_get(mp, key, keylen, &vp)`: if the vnode is
cached it gets a reference; if not, a new vnode is allocated in state
`LOADING` and the file system's `VFS_LOADVNODE` fills it from disk.
New files get theirs from `vcache_new()` (`VFS_NEWVNODE`).

| State | Meaning |
|---|---|
| `LOADING` | being attached to its file system's node; others wait |
| `LOADED` | in use |
| `BLOCKED` | new references wait: entered only to reclaim, by `vrecycle()`, `vgone()`, or `vrelel()` after `VOP_INACTIVE` asked for recycling |
| `RECLAIMING` | being detached from its file system (`VOP_RECLAIM`) |
| `RECLAIMED` | dead: its operations are deadfs's, which fail |

The state changes under `v_interlock`; leaving `LOADING` also takes
`vcache_lock`, so `LOADING` can be tested without the interlock.

**References.**  `vref()` adds one to a vnode that already has one;
`vcache_vget()` revives a cached vnode with none; `vrele()` drops one,
and `vput()` unlocks and drops.  `v_usecount` changes atomically, but
going to zero takes the interlock.  When the last reference goes,
`VOP_INACTIVE` runs (with the vnode locked and still `LOADED`), and the
file system says whether the vnode can be kept or must be reclaimed now
(a removed file with no links must); only then does the vnode become
`BLOCKED`, and only to be reclaimed.  A rename's change of key does not
touch the vnode's state: `vcache_rekey_enter()` puts a placeholder in
state `LOADING` under the new key, and `vcache_rekey_exit()` removes
it.  Kept vnodes go on an LRU list.

**Recycling.**  A thread pool job (`vdrain`) keeps the number of
vnodes below `kern.maxvnodes` (`desiredvnodes`): it takes vnodes from
the LRU lists, those without buffer or page holds first, and reclaims
them (`vcache_reclaim()`: `VOP_RECLAIM`, free the node, leave the
cache).  Releases from contexts that cannot run `VOP_INACTIVE` go to a
third list (`LRU_VRELE`), which a job of its own finishes (`vrele_task()`,
thread pool job `vrele`); `vdrain_task()` walks only the other two.

**The count is also a gate.**  The upper bits of `v_usecount` are two
flags.  `VUSECOUNT_GATE` is set exactly while the state is `LOADED`
(`vstate_change()` opens and closes it); `vcache_tryvget()` takes a
reference with one compare-and-swap, without any lock, and only if the
gate is open.  The name cache needs that: a lookup finds a vnode
without holding a lock that would keep it alive.  `VUSECOUNT_VGET` is
set by every such reference and cleared by `vrelel()`; it answers what
the count cannot: has somebody taken a reference since I looked, even
if it is gone again?

`vrelel()` uses both.  Holding the last reference it clears VGET, takes
the vnode lock and runs `VOP_INACTIVE`.  If the file is to be recycled
it closes the gate and looks at VGET again: set means that somebody
came by, and it starts over.  If not recycled, it drops the count to
zero with a compare-and-swap that also fails when VGET is set, since
`VOP_INACTIVE` must then run again for the visitor.  So no lookup
blocks the release, and no release misses a lookup.

```mermaid
stateDiagram-v2
  %% level: 3. Parent: the level 1 map (Diagrams). Child: a lookup without a lock against the last release (below).
  %% code: sys/kern/vfs_vnode.c vi_state VS_: vcache_alloc, vcache_get, vcache_new, vcache_dealloc, vrelel, vrecycle, vgone, vcache_reclaim, vcache_free
  [*] --> LOADING: vcache_alloc
  LOADING --> LOADED: vcache_get, vcache_new
  LOADING --> RECLAIMED: vcache_dealloc (load failed, or a rekey's placeholder)
  LOADED --> BLOCKED: vrecycle, vgone, vrelel after VOP_INACTIVE
  BLOCKED --> LOADED: vrecycle, vrelel (somebody else has a reference)
  BLOCKED --> RECLAIMING: vcache_reclaim (vnode lock held)
  RECLAIMING --> RECLAIMED: vcache_reclaim (node freed, key out of the hash)
  RECLAIMED --> [*]: vcache_free (v_usecount and v_holdcnt zero)
  note right of LOADED
    The gate is open only here.
    With no reference: on an LRU list.
  end note
```

*Level 3 ([diagrams](Diagrams)).  When does a vnode change its state,
and who does it?*  All changes are made under `v_interlock`; leaving
`LOADING` also takes `vcache_lock`.  There is no state "unused": a
cached vnode without users is `LOADED`, and only its count tells.

```mermaid
sequenceDiagram
  %% level: 4. Parent: when does a vnode change its state (above). Children: none.
  %% read: sys/kern/vfs_vnode.c vrelel, vstate_change, vcache_tryvget
  participant R as vrelel, last reference
  participant U as v_usecount
  participant G as vcache_tryvget, no lock
  R->>U: clear VGET (count is 1)
  R->>R: VOP_INACTIVE: recycle
  alt lookup comes first
    G->>U: GATE set: CAS to count+1 and VGET
    R->>U: BLOCKED: clear GATE
    R->>U: read: VGET is set
    R->>R: back to LOADED, start over
  else release comes first
    R->>U: BLOCKED: clear GATE
    G->>U: GATE clear, or the CAS fails and then finds it clear
    G->>G: EBUSY
    R->>U: read: VGET is clear
    R->>R: vcache_reclaim
  end
```

*Level 4 ([diagrams](Diagrams)).  How can a lookup without a lock not
lose a vnode?*  Flag and count are in one word, so there is no moment
in which the gate is seen open and the reference comes too late.

**Two counts keep a vnode**: `v_usecount` for users, `v_holdcnt` for
those who need only the memory (buffers; threads waiting in
`vcache_vget()` for the state to settle).  A dead vnode is freed by
whoever brings the last of the two to zero, `vrelel()` or
`vcache_vget()`.

**Who may not release.**  The last release may sleep in the file
system.  `vrele_async()`, the page daemon, and a caller that does not
get the vnode lock at once put the vnode on `LRU_VRELE` with their
reference still on it, and `vrele_task()` takes it over.  It enters the
file system with `fstrans_start_nowait()` and leaves a suspended one
for later, so a snapshot or an unmount does not stop the job for
everybody else.

**Reclaiming** (`vcache_reclaim()`) goes in an order that matters: post
`NOTE_REVOKE`; purge the name cache; replace the key by a private copy,
since `VOP_RECLAIM` frees the node the key lies in; write back and drop
buffers and pages; `spec_node_revoke()` for a device; `VOP_INACTIVE`,
`VOP_RECLAIM`; leave the hash; only then switch to deadfs's operations,
become `RECLAIMED` and wake the waiters; last, move to the mount
`dead_rootmount`.  The vnode stays in the hash until its node is gone,
so a lookup of the same inode number waits instead of loading the inode
a second time.

**Suspension is the lock of last resort.**  `vgone()` requires that the
calling thread has suspended the file system (`fstrans_is_owner()`).
`vrevoke()` and `dounmount()` get there with `vfs_suspend()`: a new
state is set, `pserialize_perform()` makes every CPU see it, and the
thread waits until every operation under way has left.  An operation
enters with `fstrans_start()`, usually without a shared write, and a
thread that is inside already may enter again.  For a device,
`vrevoke()` goes through all vnodes of the same device number and
suspends each one's file system in turn.

**Closing a device.**  `spec_close()` on the last close marks the
device closing, calls the driver's `d_cancel` if it has one, waits for
I/O to drain, calls `d_close`, and drains again.  `spec_node_revoke()`
reduces the vnode's opens to one, closes it, and waits for a close
already under way in another thread.  A driver's close must therefore
be safe to call while an open is still blocked in it: that is how a
tty's open is interrupted.

**Revoking.**  `vrevoke()` (`revoke(2)`, a terminal's hang-up, a device
detach) reclaims every vnode for the object at once, while others still
hold references: their vnodes turn into deadfs vnodes, and every
operation on them fails, so no process keeps access through an old
descriptor.

## Vnode operations

Every operation is declared in `sys/kern/vnode_if.src`, with its
arguments and, above each, its **locking protocol**: the lock state of
each vnode on entry, on success and on error (`L`, `U`, `=` the same,
`-` does not exist), and the `namei` flags its component name needs.
`vnode_if.sh` generates `vnode_if.c` and `vnode_if.h` from it: an
argument structure per operation (`struct vop_lookup_v2_args`), a
descriptor (`vop_lookup_desc`), and a `VOP_LOOKUP()` function that
packs the arguments and calls through the vnode's vector.

A file system supplies a `struct vnodeopv_desc` listing `(descriptor,
function)` pairs; at attach the VFS turns it into the `v_op` vector,
filling unlisted operations with a default (often a genfs function or
`vn_default_error`).  Every `VOP_*` call runs `vop_pre()` and
`vop_post()` around the file system's function:

- a vnode without `VV_MPSAFE` (on a mount without `IMNT_MPSAFE`) takes
  the **kernel lock** for the call;
- **fstrans** (`sys/kern/vfs_trans.c`) marks the call as a transaction
  on the mount, so that suspending the file system (`vfs_suspend()`,
  for snapshots and unmount) waits for calls in progress and holds new
  ones back.

**The vnode lock** (`VOP_LOCK`, usually `genfs_lock()`) is a
reader-writer lock in `vnode_impl`: `LK_SHARED` or `LK_EXCLUSIVE`,
with `LK_NOWAIT`.  Take it with `vn_lock(vp, flags)`: without
`LK_RETRY` it fails with `ENOENT` once the vnode has been reclaimed,
with `LK_RETRY` it locks the dead vnode anyway.  Lock order: parent
directory before child, and between unrelated vnodes no fixed order,
so code that needs two takes the second with `LK_NOWAIT` or follows
the rename rules below.

**Layered file systems** (nullfs, umapfs, overlay; `sys/miscfs/genfs/layer_*`)
pass operations to the vnode below them (`mnt_lower`) and share its
lock and interlock.

## namei: from a path to a vnode

`namei(struct nameidata *ndp)` (`sys/kern/vfs_lookup.c`) turns a path
into vnodes.  The caller fills the `nameidata` (`NDINIT()`): the path
in a `pathbuf`, the operation (`LOOKUP`, `CREATE`, `DELETE`, `RENAME`)
and flags (`FOLLOW` symbolic links at the end, `LOCKLEAF`,
`LOCKPARENT`, `TRYEMULROOT` for emulations), and gets back `ni_vp` (the
object, or NULL if it does not exist and is to be created) and, if
asked, `ni_dvp` (its directory).

1. Start at the root directory or the current directory of the process
   (`cwdi`), or at a directory descriptor for the `*at()` calls; under
   an emulation, try the emulation root first (`namei_tryemulroot()`,
   [`/emul/linux`](Linux-binary-emulation#the-emulation-root-emullinux)).
2. For each component (`struct componentname`: name, length, flags
   such as `ISDOTDOT` and `ISLASTCN`):
   - **Fast path** (`lookup_fastforward()`): walk as many components
     as the name cache can answer, holding only the cache's
     per-directory locks hand over hand and checking search permission
     from identity cached with the directory (`cache_enter_id()`); no
     vnode is referenced or locked except the last.  It stops at `..`,
     at the last component of a `CREATE`, `DELETE` or `RENAME`, at a
     cache miss, and at file systems that do not cache identity.
   - **Slow path** (`lookup_once()`): lock the directory and call
     `VOP_LOOKUP`, which consults the name cache and then the directory
     itself, and enters what it found.
   - **Mount points**: a directory with `v_mountedhere` is replaced by
     the root of the file system mounted there; `..` from a mount's root
     (`VV_ROOT`) goes first to the vnode it covers.
   - **Symbolic links** are read and spliced into the path
     (`namei_follow()`), at most `MAXSYMLINKS` (32) times per lookup,
     then `ELOOP`.
3. Return with the requested references and locks.

**The name cache** (`sys/kern/vfs_cache.c`) remembers `(directory,
name) → vnode` and also "no such name" (negative entries).  Since
NetBSD 10 each directory keeps its names in its own red-black tree
(`vi_nc_tree`) under its own lock (`vi_nc_lock`), and each vnode lists
the names that point at it (`vi_nc_list`), which `getcwd` and the
reverse lookup use (`cache_revlookup()`).  Entries are replaced with a
two-list clock, like pages.  An entry is never changed in place: when a
name or a vnode changes, the entries are purged (`cache_purge()`,
`cache_purge1()`), by remove, rename, rmdir and reclaim.  File systems
enter names from `VOP_LOOKUP` with `cache_enter()` when the caller set
`MAKEENTRY`.

## Mounts

A `struct mount` (`sys/sys/mount.h`) is one mounted file system: its
operations (`mnt_op`, a `struct vfsops`), the vnode it covers
(`mnt_vnodecovered`), flags (`mnt_flag`: `MNT_RDONLY`, `MNT_NOEXEC`,
...; `mnt_iflag`: `IMNT_MPSAFE`, `IMNT_UNMOUNT`, ...), the statistics
`statvfs` returns, the rename lock, and the file system's data
(`mnt_data`).

`struct vfsops` gives the file system's mount-level operations:
`vfs_mount`, `vfs_unmount`, `vfs_root`, `vfs_statvfs`, `vfs_sync`,
`vfs_vget`, `vfs_loadvnode` and `vfs_newvnode` (for the vnode cache),
`vfs_fhtovp` and `vfs_vptofh` (file handles, for NFS export),
`vfs_snapshot`, `vfs_suspendctl`, the rename lock, and module
`vfs_init`/`vfs_done`.

- **Mounting** (`mount_domount()`, `sys/kern/vfs_mount.c`) allocates
  the mount, calls `VFS_MOUNT`, links it on `mountlist`, sets
  `v_mountedhere` on the covered directory, and starts the syncer for
  it.
- **Busying**: code that walks mounts or works on one without a vnode
  reference takes `vfs_busy(mp)` (a reference that also keeps unmount
  away) and `vfs_unbusy()`.
- **Unmounting** (`dounmount()`) suspends the mount, marks it
  `IMNT_UNMOUNT`, syncs it and calls `VFS_UNMOUNT`; the file system
  flushes its vnodes there with `vflush()`, which fails with `EBUSY` if
  any is still in use, unless the unmount is forced, when each is ended
  with `vgone()` -- except a device node that is still open, which
  `vcache_make_anon()` takes out of the file system and leaves working,
  so a forced unmount does not cut off an open terminal.  On success the mount is unlinked and freed.

## genfs: code file systems share

`sys/miscfs/genfs/` holds default implementations: the vnode lock
(`genfs_lock`, `genfs_unlock`, `genfs_islocked`), page I/O on top of
`VOP_BMAP` and `VOP_STRATEGY` (`genfs_getpages`, `genfs_putpages`, in
`genfs_io.c`; [Block I/O and caches](Block-I-O-and-caches)), the
rename framework below, permission checks against owner, group and
mode (`genfs_can_access()`), and no-op or error operations
(`genfs_nullop`, `genfs_eopnotsupp`).  A file system's node starts with
a `struct genfs_node` when it uses genfs's page I/O.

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
checks the rules every file system shares
([Files, descriptors and device nodes](Files-descriptors-and-device-nodes#rules-checked-before-the-file-system-rename-and-file-times)),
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

## Rules

1. Take vnodes from the vnode cache (`vcache_get`, `vcache_new`),
   never allocate them directly; a cache key stays unique as long as it
   is in the cache.
2. Follow each operation's locking protocol in `vnode_if.src`; lock a
   parent before its child; take a second unrelated vnode only with
   `LK_NOWAIT` or under the rename rules.
3. A vnode may be revoked at any time: after `vn_lock()` without
   `LK_RETRY` returns `ENOENT`, treat the vnode as gone.
4. Purge name-cache entries whenever a name or what it names changes;
   never edit an entry.
5. Without `IMNT_MPSAFE`, every operation runs under the kernel lock;
   with it, the file system protects itself.

## Source pointers

- `sys/sys/vnode.h`, `sys/kern/vnode_if.src` (every operation and its
  locking), `sys/kern/vnode_if.c`
- `sys/sys/vnode_impl.h`, `sys/sys/mount.h`, `sys/sys/namei.src`
- `sys/kern/vfs_vnode.c` (life cycle), `vfs_lookup.c` (namei),
  `vfs_cache.c` (name cache), `vfs_mount.c`, `vfs_trans.c` (fstrans),
  `vfs_vnops.c` (`vn_lock`), `vfs_syscalls.c`
- `sys/miscfs/genfs/` (`genfs_rename.c`: rename for the file systems
  built on genfs)
- vnode(9), vnodeops(9), vfsops(9), namei(9), namecache(9)
