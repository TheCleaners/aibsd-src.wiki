*Part B5, chapter 4 (The kernel: files and storage) · previous: [Pipes, FIFOs and event notification](Pipes-FIFOs-and-event-notification) · [contents](Home) · next: [Disks, partitions and wedges](Disks-partitions-and-wedges)*

# Block I/O: the page cache, the buffer cache and struct buf

A file system turns `read(2)` and `write(2)` into transfers of whole
blocks between memory and a device, and keeps recently used blocks in
memory so that most requests never reach the device.  NetBSD does
this with two caches and one request type: the **page cache** holds
file data, the **buffer cache** holds mostly file-system metadata,
and both hand their transfers to drivers as a `struct buf`, through a
**strategy routine**.  Raw device nodes bypass both caches with
**physio**.  This chapter explains each piece and how they meet.

## Two caches

### File data lives in the page cache (UBC)

A regular file's data is cached in pages that belong to the file's
vnode: every vnode embeds a UVM object (`vp->v_uobj`), and the pages
of the file hang off it, indexed by file offset, like the pages of
any other object ([UVM internals](UVM-internals#a-page-and-its-identity)).
This is the **unified buffer cache** (UBC): the same pages serve
`read`/`write` and `mmap`.

- **read and write** copy through `ubc_uiomove()`
  (`sys/uvm/uvm_bio.c`), called from FFS's read and write
  (`sys/ufs/ufs/ufs_readwrite.c`) and NFS's (`sys/nfs/nfs_bio.c`).  It
  maps a window of the file into kernel address space and copies with
  `uiomove()`.  The windows are 64 KiB slots of one kernel object
  (`ubc_object`; 4096 of them, 256 MiB of address space on amd64 and
  aarch64, `UBC_WINSHIFT` and `UBC_NWINS` in `vmparam.h`).  A missing
  page faults into the window (`ubc_fault`), the same way a page of an
  `mmap`ed file faults into a process.  On ports with a direct map,
  `vm.ubc_direct` copies through it instead of through windows.
- **Filling and flushing pages** is the pager's job: the vnode pager
  calls `VOP_GETPAGES` and `VOP_PUTPAGES`.  Most file systems use
  genfs's versions (`sys/miscfs/genfs/genfs_io.c`).
  `genfs_getpages_read()` maps the pages it must fill into kernel
  space (`uvm_pagermapin`), takes one buffer header for the whole
  range, asks the file system where each file block lives
  (`VOP_BMAP`: file block to device block, and how many follow
  contiguously), zero-fills holes, and sends each contiguous piece to
  the **device's** strategy routine (`VOP_STRATEGY(devvp, bp)`) as a
  nested buffer ([below](#nested-bufs)).  `genfs_do_io()` does the same
  for writes.  The file system's own strategy routine is not involved:
  for data, it only answers `VOP_BMAP`.

The page daemon treats these pages like any others: clean ones are
freed, dirty ones written back through `VOP_PUTPAGES`
([UVM internals](UVM-internals#the-page-daemons-queues-are-lazy)).  So
the amount of memory caching file data is not fixed; it is whatever
the rest of the system leaves.

### Metadata lives in the buffer cache

The **buffer cache** (`sys/kern/vfs_bio.c`) is the older,
block-oriented cache: each entry is a `struct buf` with its own
memory, named by a vnode and a logical block number and found through
a hash on that pair (`incore()`, `getblk()`).  Its interface is the
classical one (Bach, *The Design of the UNIX Operating System*, and
the 4.4BSD book, which the code cites):

- `bread(vp, blkno, size, flags, &bp)` returns the block, reading it
  if it is not cached; `breadn()` also starts asynchronous reads of
  the blocks that follow.
- `getblk()` returns the buffer for a block without reading it, for a
  caller that will overwrite all of it.
- `bwrite()` writes and waits; `bawrite()` starts the write and
  returns; `bdwrite()` only marks the buffer dirty (a **delayed
  write**), for a block likely to change again soon.
- `brelse()` gives the buffer back to the cache.  Between
  `getblk`/`bread` and `brelse` the caller holds it busy
  (`BC_BUSY`), and nobody else can use it.

With file data in the page cache, what remains here is metadata, and
the data of objects that are not plain files:

- FFS reads inodes, cylinder groups, the superblock and the summary
  information through the **device** vnode
  (`bread(ip->i_devvp, ...)`, in `ffs_vfsops.c` and `ffs_alloc.c`);
  indirect blocks through the **file** vnode, under negative logical
  block numbers (`ufs_bmaparray()` in `ufs_bmap.c`); and directories
  and long symbolic links through the file vnode too (`BUFRD` in
  `ufs_readwrite.c`).
- NFS caches directory blocks and symbolic links
  (`nfs_getcacheblk()` in `nfs_bio.c`); a directory block's number is
  derived from the server's directory cookie.
- Reading a block device node (`/dev/wd0a`) goes through it as well
  (`spec_read()` uses `breadn()` on the device vnode).

**Its size.**  Buffer memory is wired kernel memory, allocated from
pools of power-of-two sizes, apart from the page cache's pageable
pages.  Its ceiling is a percentage of RAM, `bufcache`: 15 by default,
5 to 95 allowed (kernel option `BUFCACHE`, sysctl `vm.bufcache`).
From it follow a high-water mark (`vm.bufmem_hiwater`) and a low-water
mark of an eighth of that (`vm.bufmem_lowater`); `vm.bufmem` is the
current use.  Below the low mark a new buffer always gets new memory;
above the high mark it never does and an old buffer is reused; in
between, the chance of growing falls linearly as the cache fills
(`buf_lotsfree()`).  Under memory pressure the page daemon's drain
thread trims the cache towards the low mark by the pages it still
needs (`buf_drain()`, called from `uvmpd_pool_drain_thread()` before
pools and reclaim hooks; see
[Memory and DMA](Memory-and-DMA#memory-pressure)).

**Three locks.**  `bufcache_lock` covers the hash, the free lists and
`b_cflags`; `BC_BUSY` is a lock held for long, across I/O; and
`b_objlock` covers completion (`b_oflags`, `v_numoutput`), and is the
vnode's `v_interlock` for a cached buffer.  `bufcache_lock` comes
before `b_objlock`.  A thread that waited in `bbusy()` for a busy
buffer does not touch it when it wakes: the buffer may be gone or have
become another block, so `bbusy()` returns `EPASSTHROUGH` and
`getblk()` looks the block up again.  This is why `brelsel()` wakes one
waiter normally, but all of them when the buffer changes its identity.
`getnewbuf()` never waits for the write of a dirty buffer it finds on
the LRU list: it starts the write (inside `fstrans_start_nowait()`),
returns nothing, and its caller tries again.

**Where the journal gets in.**  With a log on the mount, `bwrite()`
becomes `bdwrite()`, and `bdwrite()` adds the buffer to the open
transaction (`WAPBL_ADD_BUF`: `B_LOCKED`, on `BQ_LOCKED`, never reused
while there).  Only writes whose `b_iodone` is the log's own
(`wapbl_biodone`, the writes in place after a commit) pass.  A file
system therefore needs no other call to journal a block
([WAPBL](WAPBL-the-metadata-log)).

### Why two caches

Before UBC, the buffer cache held file data too, and `mmap` went
through the VM system's vnode pager, which kept pages of its own.  A
file that was both read and mapped was cached twice, and the two
copies had to be kept coherent by flushing one into the other on
every switch between the interfaces.  The buffer cache was also sized
at boot, so file data could not use memory the rest of the system did
not need.  UBC makes the page the unit of file caching, so that
`read`, `write`, `mmap` and the page daemon all see one copy, and
lets file data use any free memory (Silvers, "UBC: An Efficient
Unified I/O and Memory Caching Subsystem for NetBSD", FREENIX track,
USENIX Annual Technical Conference 2000).  Metadata stayed in the
buffer cache because file systems address it by block, read it in
block-sized pieces, and often need it in a buffer they hold busy
while they change it.

### Which way a write takes

```mermaid
flowchart TD
  %% level: 2. Parent: the level 1 map (Diagrams). Children: when does a vnode change its state (VFS), what is on the disk at each moment of a commit (WAPBL).
  %% code: sys/ufs/ufs/ufs_readwrite.c ffs_write -> ubc_uiomove; sys/miscfs/genfs/genfs_io.c genfs_do_putpages, genfs_do_io; sys/kern/vfs_bio.c bwrite, bdwrite, biodone2; sys/kern/vfs_wapbl.c wapbl_flush, wapbl_biodone; sys/dev/dkwedge/dk.c dkstart, dkiodone
  W["write(2) on FFS"] --> PC["page cache: v_uobj"]
  W --> OP["wapbl_begin .. wapbl_end"]
  OP --> BC["buffer cache: bdwrite()"]
  PC -->|"genfs_putpages: VOP_BMAP, nested bufs"| DEV
  BC -->|"log on mount: WAPBL_ADD_BUF, B_LOCKED"| TX["open transaction: wl_bufs"]
  BC -->|"no log: later, by the syncer or getnewbuf()"| DEV
  TX -->|"wapbl_flush: records and header"| DEV
  TX -->|"after the header: bawrite(), in place"| DEV
  DEV["VOP_STRATEGY on the device vnode"] --> DK["wedge: dkstart()"]
  DEV --> DS["disk driver: dk_strategy, bufq"]
  DK --> DS
  DS --> HW["hardware"]
  HW -->|"interrupt: dk_done, biodone"| DONE["softint: biodone2(), b_iodone"]
```

*Level 2 ([diagrams](Diagrams)).  Which way does a write to a file
take?*  Data and metadata part at the top and meet again only in the
disk's queue: nothing below orders one against the other.  With a log,
metadata reach the disk twice.

## struct buf: one I/O request

`struct buf` (`sys/sys/buf.h`) is the description of one transfer,
whether or not the buffer cache owns it.  A driver sees the same
structure for a metadata block from `bread()`, for a run of file pages
from genfs, and for user memory from physio.

**The request.**

- `b_data`: the kernel address of the memory to transfer;
- `b_bcount`: how many bytes; `b_bufsize`: how many are allocated;
- `b_blkno`: where on the device, in `DEV_BSIZE` (512-byte) units,
  relative to the partition; the disk layer turns it into
  `b_rawblkno`, absolute and in the device's own sector size
  (`dk_translate()` in `sys/dev/dksubr.c`);
- `b_lblkno` and `b_vp`: the logical block and vnode the buffer cache
  names it by; `b_dev`: the device;
- `b_flags`: `B_READ` (a read; a write has no flag), `B_ASYNC` (the
  issuer does not wait), `B_PHYS` (the memory belongs to a user
  process), `B_RAW` (set by physio for raw transfers), and the media
  flags `B_MEDIA_FUA`/`B_MEDIA_DPO` for drivers that support them.

**The result.**  `b_error` (an errno, 0 on success) and `b_resid`
(the bytes not transferred).

**The owner.**  `b_private` belongs to whoever allocated the buffer:
the file system for a cached buffer, the subsystem that made an
uncached one (a parent buffer for a nested one, physio's bookkeeping
for a raw one).  `b_iodone` is the completion callback.

**No credentials.**  A buffer does not say on whose behalf it is
read or written.  It did until UBC: `b_rcred` and `b_wcred` held the
credentials of the request, because an NFS server checks permission on
every RPC and buffered I/O runs later on other threads (the syncer,
read-ahead, NFS's helper threads).  When file data moved into pages,
which record no writer, the fields went
(94ae0fc7b77fca1b3382da8c9e9f9108dd5008a5), and NFS keeps credentials
per file on its nfsnode instead
([The NFS client](The-NFS-client#credentials-on-buffers-and-where-they-went)).
Permission is decided above the strategy routine; one that needs a
credential for its own requests, as NFS's does, finds it through the
buffer's vnode.

**Three flag words, three locks.**  `b_flags` belongs to the thread
that holds the buffer busy; `b_cflags` (`BC_BUSY`, `BC_INVAL`,
`BC_NOCACHE`, `BC_AGE`, ...) is the cache's state, under the global
`bufcache_lock`; `b_oflags` (`BO_DONE`, `BO_DELWRI`) is the I/O's
state, under `b_objlock`, which is the vnode's interlock for a buffer
on a vnode and a global `buffer_lock` otherwise.

### Completion: biodone and biowait

A driver that has finished a transfer calls `biodone(bp)`.  From a
hardware interrupt it only queues the buffer on a per-CPU list and
schedules a soft interrupt (`SOFTINT_BIO`); `biodone2()`, run there or
directly from thread context, marks the buffer `BO_DONE` and then does
exactly one of three things:

1. if `b_iodone` is set, clears it and calls it (genfs's read-ahead,
   physio, nested buffers and vnd use this);
2. else if the buffer is `B_ASYNC`, releases it with `brelse()` (an
   asynchronous cached write: nobody is waiting);
3. else wakes the thread sleeping in `biowait(bp)`, which returns
   `b_error`.

Completion may therefore run in soft-interrupt context, and a
callback must not sleep.

### Buffers without a cache

`getiobuf(vp, waitok)` and `putiobuf(bp)` allocate and free a buffer
header from their own pool cache, with no memory and no place in the
cache; the caller points `b_data` at memory it owns.  genfs, physio,
vnd, swap and the nested-buffer code use them.

## The strategy routine

Every transfer goes through one entry point: the **strategy routine**,
`void strategy(struct buf *bp)`, which starts the transfer described
by `bp` and returns, completing it later with `biodone()`.

- A **disk driver** has one in its `bdevsw` (`d_strategy`): it checks
  the request against the partition, translates the block number,
  queues the buffer in a `bufq(9)` (strategies `fcfs`, `disksort`,
  `priocscan`, `readprio`), and starts the hardware.  The common
  disk code in `dksubr.c` (`dk_strategy()`) does the first three for
  drivers built on it, such as ld(4).
- A **file system** has `VOP_STRATEGY`, for buffers named by a file
  vnode and a logical block: FFS's (`ufs_strategy()`) maps the logical
  block to a device block with `VOP_BMAP` if the buffer does not have
  one yet (`b_blkno == b_lblkno`), completes a buffer over a hole at
  once, and passes the rest to the device vnode's strategy, which is
  the driver's.  NFS's `nfs_strategy()` instead turns the buffer into an
  RPC to the server.
- `VOP_BMAP(vp, lbn, &devvp, &blkno, &run)` is the map between the
  two: for a local file system it returns the device vnode and the
  device block; for NFS it returns the file vnode itself, so a caller
  that follows it ends up in `nfs_strategy()`.

## Raw devices and physio

A disk has two device nodes: the **block** device (`/dev/wd0a`),
whose reads and writes go through the buffer cache in block-sized
pieces, and the **raw** or character device (`/dev/rwd0a`), whose
reads and writes go straight between the user's memory and the disk
([Files, descriptors and device nodes](Files-descriptors-and-device-nodes#device-nodes-and-the-cdevsw)).
A raw disk's `d_read`/`d_write` is a one-line call of
`physio(strategy, NULL, dev, B_READ or B_WRITE, minphys, uio)`
(`sys/kern/kern_physio.c`).  For each piece of the user's buffer,
physio:

1. takes an uncached buffer and sets `B_PHYS | B_RAW` and its own
   `b_iodone`;
2. limits the size with the driver's `minphys` (at most `MAXPHYS`);
3. wires the user pages (`uvm_vslock()`), so they stay resident
   during the transfer;
4. maps them into kernel address space with `vmapbuf()`, which saves
   the user address in `b_saveaddr` and points `b_data` at a mapping
   in `phys_map`;
5. calls the strategy routine.

Completion goes through a work queue (`physiod`), which unmaps
(`vunmapbuf()`) and unwires the pages.  For disks, up to 16 pieces
are in flight at once (`physio_concurrency`); other devices get one.
Nothing is cached, nothing is copied, and the transfer must be
aligned to `DEV_BSIZE`.

## Nested bufs

A request often has to be split: a file range that is not contiguous
on disk, a stripe across several disks, a transfer larger than a
lower layer takes.  `nestiobuf_setup(mbp, bp, offset, size)`
(`vfs_bio.c`) makes `bp`, a buffer from `getiobuf()`, describe the
piece `[offset, offset + size)` of the parent `mbp`: it shares the
parent's memory, copies `B_READ`, `B_PHYS`, `B_RAW` and the media
flags, is always `B_ASYNC`, and has `nestiobuf_iodone` as its
callback with the parent in `b_private`.  As each child completes it
subtracts its bytes from the parent's `b_resid` (`nestiobuf_done()`);
the last one calls `biodone()` on the parent.  A child that transfers
less than asked turns into an `EIO` on the parent.  Pieces that need
no I/O (a hole that was zero-filled) are counted off with
`nestiobuf_done()` directly.  genfs, vnd, fss(4) and swap
(`uvm_swap.c`) use this.

## How the layers meet: vnd(4) on a file

vnd(4) (`sys/dev/vnd.c`) makes a file look like a disk, so one
request crosses every layer above.  vnd's strategy routine queues the
buffer for a kernel thread per unit (`vndthread`), which serves it in
one of two ways:

- **`handle_with_strategy`**, when the backing file system has both
  `VOP_BMAP` and `VOP_STRATEGY` and its blocks are no larger than
  vnd's sectors: the request is cut at file-system block boundaries,
  each piece mapped with `VOP_BMAP` and sent as a nested buffer to the
  strategy routine `VOP_BMAP` named.  On FFS that is the disk driver
  under the file: the transfer bypasses both caches of the backing
  file.  On NFS it is `nfs_strategy()`.
- **`handle_with_rdwr`**, otherwise (or with `vnconfig -i`):
  `vn_rdwr()` with `IO_DIRECT`, through the backing file's page cache,
  dropping cached pages once there are more than vnd allows.

On NFS the nested buffers reach `nfs_strategy()`.  A raw transfer
through such a vnd makes three buffers per piece (physio's, vnd's own
and the nested one), and the nested one is both `B_ASYNC` (every
nested buffer is) and `B_PHYS` (from physio), a combination NFS
refused with a panic from 1994 until aiBSD's change (PR kern/58760).
The three buffers, the completion chain between them and the history
of that check are the case study in
[The NFS client](The-NFS-client#case-study-raw-buffers-credentials-and-an-invariant-that-outlived-its-reason).

## Try it

- `sysctl vm.bufcache vm.bufmem vm.bufmem_lowater vm.bufmem_hiwater`
  — the buffer cache's ceiling and its use.
- `vmstat -m | grep -E '^buf|bufpl|biopl'` — the buffer memory pools
  and the header pools.
- `vmstat -e | grep ubc` — UBC's window and fault counters.
- `dtrace -n 'io:kernel::start { @[execname] = count(); }'` — who
  starts device I/O; `io:kernel::done`, `io:kernel::wait-start` and
  the `getblk`/`brelse` probes follow a buffer through the cache.
- With `options BIOHIST` (and `UVMHIST` for `ubchist`), the kernel
  histories record the buffer cache's and UBC's steps
  ([Debugging the kernel](Debugging-the-kernel#kernel-histories)).
- `dd if=/dev/rwd0d of=/dev/null bs=1m count=100` against the same
  with `/dev/wd0d`: physio against the buffer cache.

## Further reading

buffercache(9), bufferio(9) (`biodone`, `biowait`, `getiobuf`),
bufq(9), physio(9), ubc(9), vnodeops(9) (`VOP_STRATEGY`, `VOP_BMAP`,
`VOP_GETPAGES`), vnd(4); Silvers (FREENIX
2000) for UBC; Bach and McKusick et al. for the buffer cache's
algorithms.  In this book: [UVM internals](UVM-internals) for the
pages and the page daemon,
[Memory and DMA](Memory-and-DMA#memory-pressure) for what the drain
thread runs, [The NFS client](The-NFS-client) for a strategy
routine that ends in RPCs, and the [Source map](Source-map) entries for
`vfs_bio.c`, `uvm_bio.c`, `genfs_io.c`, `kern_physio.c` and `vnd.c`.
