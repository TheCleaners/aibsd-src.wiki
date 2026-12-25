*Part B5, chapter 5 (The kernel: files and storage) · previous: [Block I/O: the page cache, the buffer cache and struct buf](Block-I-O-and-caches) · [contents](Home) · next: [UFS2 between NetBSD and FreeBSD](UFS2-between-NetBSD-and-FreeBSD)*

# Disks, partitions and wedges

A disk driver (wd(4) for ATA, sd(4) for SCSI and USB storage, ld(4)
for NVMe, virtio and SD cards) attaches one device for the whole disk.
How that disk becomes the devices a file system is mounted from is
this chapter: the `struct disk` every disk registers, the two ways of
dividing it (BSD disklabel partitions, and wedges found from GPT and
other partition maps), the common driver code most disk drivers share,
ld(4) as one disk driver in front of many controllers, the buffer
queues that order requests, and how a disk is opened, closed and taken
away while it is in use.  `struct buf` and the path
from a file system to a strategy routine are in
[Block I/O and caches](Block-I-O-and-caches).

## `struct disk`

Every disk, and every pseudo-disk (cgd, vnd, wedges themselves),
registers a `struct disk` (`sys/sys/disk.h`; disk(9)):
`disk_init(dk, name, &driver)` then `disk_attach(dk)`, which puts it on
the global disk list (`disk_find()`, `hw.disknames`) and allocates its
I/O statistics.  It holds:

- the **geometry**, `dk_geom` (sector size, sectors per unit, the old
  cylinder/head/sector values), and `dk_blkshift` / `dk_byteshift` for
  converting between `DEV_BSIZE` (512-byte) block numbers, which the
  rest of the kernel uses everywhere, and the disk's own sectors;
- the **open masks**: one bit per partition for block (`dk_bopenmask`)
  and character (`dk_copenmask`) opens, and their union;
- the **in-core disklabel** (`dk_label`) and where it lives on disk;
- the **wedges** configured on it (`dk_wedges`, `dk_nwedges`) and the
  one vnode through which they all reach it (`dk_rawvp`, opened once
  for all of them, `dk_rawopens`);
- `dk_driver`, a `struct dkdriver` of the driver's functions for the
  common code (`d_strategy`, `d_diskstart`, `d_minphys`, `d_dumpblocks`,
  `d_discard`, `d_firstopen`, `d_lastclose`, ...);
- the statistics, `dk_stats`, updated by `disk_busy()` when a request
  goes to the hardware and `disk_unbusy()` when it completes
  (`disk_wait()` counts it as queued); iostat(8) and `vmstat -d`
  read them.

## Partitions: the disklabel

The traditional BSD way divides a disk with a **disklabel**
(`sys/sys/disklabel.h`; disklabel(5)): up to `MAXPARTITIONS` (16 on
most ports) partitions `a` to `p`, each an offset, a size and a file
system type.  The partition is part of the device number:
`DISKUNIT(dev)` is the disk, `DISKPART(dev)` the partition, so `wd0e`
and `/dev/rwd0e` name partition 4 of the first wd disk.  One partition
is the **raw partition**, `RAW_PART`, covering the whole disk whatever
the label says: `c` on most ports, `d` on amd64 and i386 (where `c` is
the NetBSD part of the MBR).

The label is read at first open (`readdisklabel()`, the port's
`disksubr.c`; on x86 inside an MBR partition of NetBSD's type).  Where
there is none, a label is made up (`dk_getdefaultlabel()`) with the raw
partition only.  The label's sector is write-protected against
ordinary writes; `DIOCWLABEL` lifts that for disklabel(8).

A request to a partition is checked and moved by the partition's
offset in the common code (`dk_translate()`, `sys/dev/dksubr.c`;
`bounds_check_with_label()`): it must be a whole number of sectors,
inside the partition (a request crossing the end is cut short, one
starting past it ends with no data), and its block number is turned
into the disk's sectors plus the partition offset, stored in
`b_rawblkno`, the number the hardware sees.

## Wedges

A **wedge** (dk(4), `sys/dev/dkwedge/dk.c`) is a contiguous range of a
parent disk presented as a disk of its own, `dk0`, `dk1`, ...  Wedges
carry what a modern partition map says: a name (a GPT partition's
label, in UTF-8, up to 128 bytes), a partition type (`ffs`, `swap`,
`ext2fs`, `msdos`, a GUID otherwise) and their offset and size.  They
are not limited to 16, they do not depend on a port's label layout, and
file systems refer to them by name: `NAME=root` in fstab(5) and on the
boot command line (getfsspecname(3), `dkwedge_find_by_wname()`).

**Discovery.**  After attaching a disk, the driver calls
`dkwedge_discover(dk)` (with `DKWEDGE_AUTODISCOVER`, which GENERIC
sets).  It opens the disk's raw character device, removes wedges no
longer in use, and tries each compiled-in **discovery method** in
priority order until one finds a map and creates wedges:

| Method | Option | Priority |
|---|---|---|
| Apple partition map | `DKWEDGE_METHOD_APPLE` | -5 |
| GPT | `DKWEDGE_METHOD_GPT` | 0 |
| BSD disklabel | `DKWEDGE_METHOD_BSDLABEL` | 5 |
| MBR | `DKWEDGE_METHOD_MBR` | 10 |
| Atari TOS | `DKWEDGE_METHOD_TOS` | 10 |
| Amiga RDB | `DKWEDGE_METHOD_RDB` | 15 |

amd64's GENERIC compiles GPT and Apple only, so an MBR-partitioned disk
keeps using its disklabel there.  Wedges can also be added and removed
by hand (`DIOCAWEDGE`, `DIOCDWEDGE`, `DIOCLWEDGES`; dkctl(8)
`addwedge`, `delwedge`, `listwedges`, and `makewedges` to rerun
discovery), which is how gpt(8) makes its changes take effect.

**Rules between wedges and partitions.**  `dkwedge_add()` refuses a
wedge that overlaps another on the same parent.  While a disk has
wedges, its partitions other than the raw one cannot be opened
(`EBUSY`, `dk_open()`), so the two views of the disk are never used
at once.  The raw partition stays open to the wedges themselves:
the first open of any wedge opens the parent's raw **block** device
read-write (read-only if the disk is write-protected and the wedge is
opened for reading), and every other wedge shares that vnode.

**I/O.**  `dkstrategy()` checks the request against the wedge's size,
sets `b_rawblkno` to the block plus the wedge's offset, and queues it
on the wedge's own queue (first come, first served: the parent orders
requests again).  `dkstart()` makes a new `struct buf` for each
request (`getiobuf()`), pointing at the same data, and sends it to the
parent through `VOP_STRATEGY()` on the shared vnode; `dkiodone()`
completes the original.  When no buffer header is available, the queue
is restarted half a second later by a callout.

**Life of a wedge.**  A wedge goes from `LARVAL` (being added) to
`RUNNING`, then `DYING` and `DEAD`.  Detaching (by hand, or because
the parent goes away, `dkwedge_delall()`) stops new I/O
(`sc_iostop`: queued requests fail with `ENXIO`), waits for the opens
to close, and removes it from its parent.  The lock order is in the
comment at the top of `dk.c`: the wedge's open lock, then the parent's
raw-vnode lock, then the parent's open lock, then the global wedge
lock, then the size lock.

## Common disk driver code: dksubr

Most disk drivers (wd, sd, cd, ld, cgd, raid) are built on
`sys/dev/dksubr.c` (dksubr(9)): the driver embeds a
`struct dk_softc` with its `struct disk`, fills a `struct dkdriver`,
and calls `dk_open()`, `dk_close()`, `dk_strategy()`, `dk_ioctl()`,
`dk_dump()` and `dk_size()` from its device switch entries.  The
common code does the label handling, the bounds and offset checks
above, wedge discovery and the generic disk ioctls; the driver supplies
`d_diskstart`, which issues one request to the hardware.

`dk_start()` drains the queue into `d_diskstart`.  Two things in it
matter to a driver writer:

- **Only one thread runs the queue.**  `sc_busy` counts the threads
  that want to; a second caller only raises it so that the running
  thread goes round once more, because the hardware may now take more
  requests.
- **A full controller is not an error.**  `d_diskstart` returns
  `EAGAIN` (or `ENOMEM`) when it cannot take the request now; the
  request is kept aside (`sc_deferred`) and is the first tried next
  time, so the order of requests is kept.  Any other error completes
  the request with that error.  The driver calls `dk_start(dksc, NULL)`
  from its completion interrupt to resume, and `dk_done()` for each
  completed request, which updates the statistics, feeds the entropy
  pool and calls `biodone()`.

### Who ends a request

A request may pass several queues, each with its own rule for the end:

- a **wedge** makes a header for the parent (`dkstart()`), and
  `dkiodone()` ends the original.  The header is allocated with the
  wedge's queue lock dropped, so the request then taken off the queue
  need not be the one looked at before; `dkstart()` takes whatever it
  gets;
- **dksubr** counts nothing in flight: it knows the queue and the one
  deferred request.  What is in the hardware is the driver's to count
  (`sc_queuecnt` in ld(4));
- the **hardware driver** calls `dk_done()` once per request.

The wedge's detach shows the order to follow: refuse new opens
(`disk_begindetach()`); stop the queue (`sc_iostop`: what is queued
fails with `ENXIO`) and halt the restart callout; revoke the device's
vnodes (`vdevgone()`), which closes them and waits for I/O; then the
queue is empty, which is asserted; then leave the parent; free last.
Stop the source, wait for what is under way, free last.

**ATA** adds a freeze: `ata_channel_freeze()` counts reasons not to
start anything new (a reset, error recovery, a thread at work).  Errors
whose handling sleeps (a reset, reading the NCQ error log) are not
handled in the interrupt: it freezes the channel and wakes the
channel's thread.

## ld(4): one disk for many controllers

Many controllers present "a disk" without a command set of their own
worth a driver: an NVMe namespace, a virtio block device, an SD or MMC
card, a volume of a hardware RAID controller.  For these, ld(4)
(`sys/dev/ld.c`, `sys/dev/ldvar.h`) is the disk, built on dksubr, and
the controller's driver attaches a small **back end** that only moves
requests:

| Back end | Controller |
|---|---|
| `ld_nvme` | an NVMe namespace (nvme(4)) |
| `ld_virtio` | a virtio block device |
| `ld_sdmmc` | an SD or MMC card |
| `ld_aac`, `ld_amr`, `ld_cac`, `ld_icp`, `ld_mlx`, `ld_twa`, `ld_twe` | volumes of hardware RAID controllers |
| `ld_iop` | an I2O block device |
| `ld_ataraid` | an ATA software RAID set (ataraid(4)) |

**What a back end fills in** before it calls `ldattach(sc, strategy)`:
the sector size and count, the largest transfer (`sc_maxxfer`, cut to
`MAXPHYS`), the number of requests the hardware takes at once
(`sc_maxqueuecnt`), the function that issues one request
(`sc_start`), optional ones for dumps, ioctls (cache flush among them)
and discard, and flags: `LDF_ENABLED`, `LDF_MPSAFE` if the back end
needs no kernel lock, `LDF_NO_RND` to keep its completions out of the
entropy pool.
The strategy names the queue order: nvme asks for `fcfs`, the others
for the default.

**The queue.**  ld counts the requests in the hardware
(`sc_queuecnt`, under `sc_mutex`).  `ld_diskstart()`, dksubr's
`d_diskstart`, returns `EAGAIN` while the count is at the maximum or
the disk is suspended, so dksubr keeps the request as its deferred one;
otherwise it calls `sc_start` (under the kernel lock for a back end
without `LDF_MPSAFE`) and counts the request.  The back end calls
`lddone()` for each completed request: `dk_done()`, then the count
goes down, waiters on the count are woken, and `dk_start()` runs the
queue again.

**Attach, suspend and detach.**  Wedge discovery waits until
interrupts are enabled (`config_interrupts()`), since back ends
complete requests by interrupt.  Suspend marks the disk suspended and
waits for the hardware queue to empty; resume clears the mark and
restarts the queue.  A back end's detach calls `ldbegindetach()`, which
refuses while the disk is open unless the detach is forced, and ends
with `ldenddetach()`; the general order a disk detach follows is below.

## Buffer queues: bufq(9)

Requests wait in a `struct bufq_state` (`sys/kern/subr_bufq.c`) whose
**strategy** decides the order.  `bufq_alloc(&q, name, flags)` picks the
named strategy, loading the module `bufq_<name>` if needed, or for
`BUFQ_STRAT_ANY` the one with the highest priority:

| Strategy | Priority | Order |
|---|---|---|
| `priocscan` | 40 | three queues by the buffer's I/O priority (time-critical, time-limited, non-critical), each in C-SCAN order (ascending block numbers, then wrap), served in bursts so the lower ones are not starved |
| `readprio` | 30 | reads before writes, writes in disksort order |
| `disksort` | 20 | one elevator by block number |
| `fcfs` | 10 | arrival order |

Rotating disks (wd, sd) take the default, so `priocscan`; NVMe (`ld` on
nvme) and wedges use `fcfs`, since the device or the parent orders
requests itself.  `kern.bufq.strategies` lists the strategies, and
`dkctl wd0 strategy fcfs` changes a disk's at run time
(`DIOCSSTRATEGY`; the queued requests move to the new queue).  The I/O
priority comes from the buffer (`BIO_SETPRIO`).  In the page I/O of
`genfs_io.c`, synchronous reads and writes are time-critical and
asynchronous reads time-limited.  The page daemon's writes are
time-limited too, and other asynchronous or lazy writes (the syncer's)
are non-critical.  Swap I/O ranks the page daemon's writes
time-critical.

## Opening, closing and taking a disk away

Every open of a disk goes through specfs (`sys/miscfs/specfs/spec_vnops.c`)
and the device switch (`sys/kern/subr_devsw.c`); the driver sees only
`d_open`, `d_close` and the I/O entries.  What specfs guarantees, and
what it expects in return, decides how a driver may detach.

**Two levels of open count.**  All vnodes for one device number (a
node in `/dev`, another in a chroot, the vnode a mount holds) share one
`specdev`, which counts the device's opens (`sd_opencnt`); each vnode's
`specnode` counts its own (`sn_opencnt`).  A **block** device has at
most one open vnode, and none while a file system is mounted from it
(`EBUSY`); a character device may be opened any number of times.

**Open** (`spec_open()`):

1. An open waits while a last close of the device is in progress
   (`sd_closing`), then counts itself.
2. The device switch is called through `cdev_open()` or `bdev_open()`,
   which hold a reference on the switch entry, so a driver module
   cannot be unloaded under a running `d_open` (`devsw_detach()` drains
   those references).  For a driver that says how a device number maps
   to its unit (`d_devtounit`: `disklabel_dev_unit()` for wd and sd,
   `dev_minor_unit()` for dk), they also hold a **device reference**
   for as long as `d_open` runs (`device_lookup_acquire()`).  An open
   that meets a device being detached waits until the detach is
   decided, and fails once it is committed
   ([Devices and drivers](Devices-and-drivers#references)).
3. A failed open takes its count back.  If an earlier open had
   succeeded and its close ran meanwhile, leaving the failed open with
   the last count, the failed open calls the close itself (a close does
   not wait for an open, since a terminal's open may block
   indefinitely).
4. For a disk, the vnode gets the partition's size (`DIOCGPARTINFO`,
   or `DIOCGMEDIASIZE`).

**I/O sections.**  Read, write, ioctl, poll, kqfilter, mmap, strategy
and the open itself call into the driver between `spec_io_enter()` and
`spec_io_exit()`.  The enter fails with `ENXIO` once the vnode is dead,
and otherwise counts the call (`sd_iocnt`); the last exit wakes anyone
waiting for the count to reach zero (`spec_io_drain()`).

**Close** (`spec_close()`): only the last close of the device reaches
the driver.  A block device's buffers are written and invalidated
first.  Then specfs marks the device closing, drops the vnode lock,
calls `d_cancel` if the driver has one and waits for the I/O sections,
calls `d_close`, and waits for the I/O sections again, so that no
switch entry is running for the device when the close returns.  Last,
it clears the mark and wakes the opens that waited.

**Revoke.**  `VOP_REVOKE` (revoke(2), and `vdevgone()` below) turns
every vnode of the device into a dead one (`vgone()`).  For a device
vnode, `spec_node_revoke()` marks the specnode gone, folds the vnode's
opens into one and closes it, so the driver sees its last close, waits
for a close running in another thread, and removes the vnode from the
device hash.  Descriptors stay open, now on a dead vnode: later reads
and writes fail with `EIO` (end of file for a terminal), and a call that
had already entered specfs when the revoke began fails at
`spec_io_enter()`.

**Detach.**  sd(4)'s detach (`sddetach()`, `sys/dev/scsipi/sd.c`) shows
the order a disk driver follows:

1. `disk_begindetach()`: refuse while any partition is open (`EBUSY`),
   unless the detach is forced, in which case the driver's last-close
   function runs (for sd: flush the cache, wait for its commands, allow
   removable media to be ejected).
2. `vdevgone()` for every minor number of the unit, block and
   character: it commits the detach (`config_detach_commit()`, so opens
   waiting for the decision fail) and revokes every vnode of each
   device number, which closes them and waits for the I/O inside the
   driver.
3. Stop the driver's own restarts (callouts), fail what is still queued
   (`dk_drain()`: the deferred request and the queue, with `EIO`), and
   have the layer below drop its pending commands.
4. Free the queue, delete the wedges (`dkwedge_delall()`), leave the
   disk list (`disk_detach()`, `disk_destroy()`), `dk_detach()`.

While step 2 waits, requests already queued must still end: the
hardware completes them, or, when it is gone, the controller's driver
fails them.  A wedge's detach stops its queue before the revoke
instead, since its requests only pass on to the parent
([above](#who-ends-a-request)).

```mermaid
sequenceDiagram
  %% level: 3. Parent: descriptors, what lies between a number and an open file (Files, descriptors and device nodes). Children: none.
  %% code: sys/miscfs/specfs/spec_vnops.c spec_io_enter, spec_io_exit, spec_io_drain, spec_close, spec_node_revoke; sys/kern/vfs_subr.c vdevgone; sys/kern/subr_devsw.c cdev_detached; sys/kern/subr_disk.c disk_begindetach; sys/dev/scsipi/sd.c sddetach; sys/dev/dksubr.c dk_drain
  participant R as reader, open descriptor
  participant S as specfs
  participant X as driver detach
  participant Q as disk queue and hardware
  R->>S: read(): spec_io_enter(), I/O count 1
  S->>Q: strategy: request queued, the reader sleeps in biowait()
  X->>X: disk_begindetach(): open, but forced: last-close function
  X->>S: vdevgone(): detach committed, VOP_REVOKE on each vnode
  S->>S: spec_node_revoke(): node gone, its opens folded into one
  S->>X: last close: d_cancel() if any, d_close()
  S->>S: spec_io_drain(): waits for the I/O count
  Q-->>R: the request completes, biodone(), read() returns
  R->>S: spec_io_exit(): count 0, wake
  S-->>X: revoke done, vdevgone() returns
  R->>S: next read() on the dead vnode: EIO
  X->>Q: dk_drain(), bufq_free(), dkwedge_delall(), disk_detach()
```

*Level 3 ([diagrams](Diagrams)).  What happens to a disk that is open,
with a read in progress, when its driver detaches?*  The revoke waits
for the read inside the driver, so the queue is drained and freed only
after no thread is inside a switch entry; the descriptor survives on a
dead vnode.

**FreeBSD** takes a disk away asynchronously.  The driver calls
`disk_gone()`; GEOM withers the disk's provider with `ENXIO`, and every
consumer above it (a partition class, a file system, the `/dev` node)
is told through an orphan event and lets go, the node being destroyed
once no thread is inside its methods.  When the last consumer has
gone, GEOM calls the driver's `d_gone` callback, and only then may the
driver call `disk_destroy()` and free its state
(`sys/geom/geom_disk.c`, `geom_dev.c`).

## Rules for disk driver writers

1. Use dksubr unless the hardware forbids it; then do the bounds
   checks and statistics as it does.
2. Convert between `DEV_BSIZE` blocks and device sectors only through
   the disk's shifts and geometry; never assume 512-byte sectors.
3. Call `dkwedge_discover()` after the disk is fully attached and
   readable, and `dkwedge_delall()` before detaching it.
4. Return `EAGAIN` from `d_diskstart` for "busy", not an error, and
   resume the queue from the completion path.
5. Every request ends in `biodone()` exactly once, with `b_resid` set.
6. `d_close` may run while a `d_open` of the same device is asleep,
   and an open and close may arrive out of order; close must be safe to
   run in either case.
7. Give the switch entries a `d_devtounit`, so that each `d_open` runs
   with a device reference and an open never meets a freed softc.
8. In detach, revoke the device nodes (`vdevgone()`) before freeing
   anything a switch entry uses, and keep requests able to end while
   the revoke waits; fail what is still queued after it.

## Source pointers

- `sys/sys/disk.h`, `sys/kern/subr_disk.c`, `sys/kern/subr_disk_open.c`
- `sys/sys/disklabel.h`, `sys/kern/subr_disk_mbr.c`, `sys/arch/*/*/disksubr.c`
- `sys/dev/dkwedge/dk.c`, `dkwedge_gpt.c`, `dkwedge_mbr.c`,
  `dkwedge_bsdlabel.c`, `dkwedge_apple.c`, `dkwedge_rdb.c`, `dkwedge_tos.c`
- `sys/dev/dksubr.c`, `sys/dev/dkvar.h`; `sys/dev/ld.c`,
  `sys/dev/ldvar.h` and its back ends (`sys/dev/ic/ld_nvme.c`,
  `sys/dev/sdmmc/ld_sdmmc.c`, ...); `sys/dev/scsipi/sd.c` (`sddetach`)
- `sys/miscfs/specfs/spec_vnops.c`, `sys/kern/subr_devsw.c`,
  `sys/kern/vfs_subr.c` (`vdevgone`), `sys/miscfs/deadfs/dead_vnops.c`
- `sys/sys/bufq.h`, `sys/kern/subr_bufq.c`, `sys/kern/bufq_*.c`
- disk(9), dksubr(9), bufq(9), dk(4), ld(4), disklabel(5), disklabel(8),
  gpt(8), dkctl(8), fstab(5), revoke(2)
