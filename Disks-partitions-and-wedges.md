*Part B5, chapter 5 (The kernel: files and storage) · previous: [Block I/O: the page cache, the buffer cache and struct buf](Block-I-O-and-caches) · [contents](Home) · next: [UFS2 between NetBSD and FreeBSD](UFS2-between-NetBSD-and-FreeBSD)*

# Disks, partitions and wedges

A disk driver (wd(4) for ATA, sd(4) for SCSI and USB storage, ld(4)
for NVMe, virtio and SD cards) attaches one device for the whole disk.
How that disk becomes the devices a file system is mounted from is
this chapter: the `struct disk` every disk registers, the two ways of
dividing it (BSD disklabel partitions, and wedges found from GPT and
other partition maps), the common driver code most disk drivers share,
and the buffer queues that order requests.  `struct buf` and the path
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

## Source pointers

- `sys/sys/disk.h`, `sys/kern/subr_disk.c`, `sys/kern/subr_disk_open.c`
- `sys/sys/disklabel.h`, `sys/kern/subr_disk_mbr.c`, `sys/arch/*/*/disksubr.c`
- `sys/dev/dkwedge/dk.c`, `dkwedge_gpt.c`, `dkwedge_mbr.c`,
  `dkwedge_bsdlabel.c`, `dkwedge_apple.c`, `dkwedge_rdb.c`, `dkwedge_tos.c`
- `sys/dev/dksubr.c`, `sys/dev/dkvar.h`; `sys/dev/ld.c` (a small
  dksubr driver)
- `sys/sys/bufq.h`, `sys/kern/subr_bufq.c`, `sys/kern/bufq_*.c`
- disk(9), dksubr(9), bufq(9), dk(4), disklabel(5), disklabel(8),
  gpt(8), dkctl(8), fstab(5)
