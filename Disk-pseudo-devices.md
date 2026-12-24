*Part B5, chapter 11 (The kernel: files and storage) · previous: [The NFS client](The-NFS-client) · [contents](Home) · next: [Mbufs](Mbufs)*

# vnd, cgd and fss

Three pseudo-devices make disks out of other things: vnd(4) out of a
file, cgd(4) out of another disk whose sectors it encrypts, fss(4) out
of a mounted file system frozen at one moment.  Each is a disk in the
sense of [Disks, partitions and wedges](Disks-partitions-and-wedges):
it registers a `struct disk`, has partitions or wedges, and takes
`struct buf` requests in a strategy routine.  What they share is the
way they pass a request down: a second buffer, built for the layer
beneath, whose completion completes the first.

## Buffers for the layer beneath

A pseudo-disk cannot hand the caller's buffer to the device under it:
the block number differs, the data may differ (cgd), and one request
may become several (vnd, fss).  It takes a buffer header without data
of its own (`getiobuf()`), points it at the data, sets the block
number and device of the lower layer, sets `b_iodone` to its own
completion function, and starts it.  Two forms exist:

- **One-to-one** (cgd, wedges): a single lower buffer per request;
  the completion function finishes the upper buffer with the lower
  one's error and residual and releases the header.
- **Nested** (`nestiobuf_setup()`, `nestiobuf_done()`; vnd, fss): the
  request is cut into pieces, each a nested buffer over part of the
  master's data.  The master's `b_resid` counts the bytes still
  outstanding; each `nestiobuf_done()` subtracts its piece and the
  last one calls `biodone()` on the master.  Nested buffers are
  always `B_ASYNC`.

Taking a header must not sleep where the caller cannot (cgd's
`d_diskstart` asks with `false` and returns `EAGAIN` when none is
free), and a write must count itself on the target vnode
(`v_numoutput`) so that `vflushbuf()` and close wait for it.

## vnd: a disk backed by a file

`vnconfig vnd0 image` (`VNDIOCSET`) opens the file with the caller's
credentials, which vnd keeps for every later I/O, sizes the disk from
the file (or from a given geometry), starts one kernel thread for the
unit (`vndthread`) and attaches the disk; wedges are discovered as on
any disk.  The strategy routine checks bounds and the partition like
dksubr does (vnd has its own copy of that code), then queues the
request for the thread, which serves it with `VOP_BMAP` and nested
buffers straight to the file's blocks, or with `vn_rdwr()` through the
file's page cache.  The two paths and when each is used are in
[Block I/O and caches](Block-I-O-and-caches#how-the-layers-meet-vnd4-on-a-file).

vnd limits itself: at most 8 requests in progress on a local file and
2 on NFS (`vndthrottle()`).  On the page-cache path the strategy
routine also waits once four times that many are queued, except in
vnd's own thread and the page daemon, which must never block there.  A **compressed** image (cloop2
format, made by vndcompress(1): a table of offsets followed by zlib
blocks) attaches
read-only (`vnconfig -z`) and is decompressed block by block in the
thread, keeping the last block decompressed.

The vnd is only as consistent as the file under it: writes through
the page-cache path sit in the file's pages until the file system
writes them, and a file system on a vnd over NFS waits on the network
for every block.

## cgd: an encrypting disk

cgd(4) sits on another disk, partition or wedge (the **target**), and
encrypts every sector on its way down and decrypts it on its way up.
It is a dksubr driver: the common code does labels, bounds and wedges,
cgd supplies `d_diskstart`.

**Ciphers** (`sys/dev/cgd_crypto.c`), each sector encrypted on its
own, with the sector number as tweak or IV so that equal sectors at
different places differ:

| Cipher | Key | Per-sector value |
|---|---|---|
| `adiantum` | 256 bits | tweak = sector number; the whole sector is one wide block |
| `aes-xts` | 256 or 512 bits (two AES keys) | tweak = sector number |
| `aes-cbc` | 128, 192, 256 bits | IV = AES of the sector number |
| `3des-cbc`, `blowfish-cbc` | | old volumes only |

Adiantum is the choice without AES instructions in the CPU, AES-XTS
with them.  cgd calls the kernel's AES and Adiantum code directly, not
opencrypto(9).  cgd keeps secrecy only: it does not detect a changed
or replayed sector.

**Writing.**  The caller's data must not be overwritten, so a write
is encrypted into a separate buffer: one preallocated `MAXPHYS` buffer
per unit, or a non-sleeping allocation if that one is in use, or
`EAGAIN` from `d_diskstart`, which leaves the request for the next
round.  The encryption runs on a per-CPU workqueue (`cgd`, with
`WQ_FPU` so the vector units may be used) and the encrypted copy then
goes to the target through `VOP_STRATEGY`.

**Reading.**  A read goes to the target into the caller's buffer; on
completion the buffer is queued on the same workqueue and decrypted in
place before `dk_done()` completes it.  Both directions are thus off
the interrupt path and spread over CPUs.

**Keys** never come from the kernel: cgdconfig(8) derives the key
from a parameters file (`/etc/cgd/<name>`) and a passphrase (argon2id
or PBKDF2), a stored key, or a command, then passes it in with
`CGDIOCSET`.  The parameters file also names a **verification
method**: after configuring, cgdconfig looks for a GPT, disklabel, MBR,
FFS or ZFS signature in the decrypted disk and unconfigures it again if
none is found, so a wrong passphrase does not hand a garbage disk to
the system.  `cgdconfig -g` generates a parameters file; `-G`
writes a new parameters file that yields the same key, for example
under a new passphrase.

What cgd does not do (the LUKS format, dm-crypt volumes, hardware
engines, vector AES) is in the
[Roadmap](Roadmap#storage-and-networking-gaps) disk encryption
paragraph.

## fss: file system snapshots

fss(4) presents a mounted file system as it was at one moment, as a
read-only disk that can be mounted, dumped or backed up while the file
system stays in use.  fssconfig(8) creates one from a mount point and
a **backing store**, a file or device where blocks are saved.

**Copy-on-write.**  Creating a snapshot (`fss_create_snapshot()`)
suspends the file system (`vfs_suspend()`: new writers wait in
fstrans(9) until it resumes), syncs it, and registers a
copy-on-write hook with `fscow_establish()`, then resumes it.  From
then on every write to the device under the file system passes
`fscow_run()` first (from `spec_strategy()`, the buffer cache and FFS's
allocation code): the hook copies each **cluster** (a power-of-two run
of blocks, at most 2^24 clusters per file system) the write would
overwrite, unless it was copied before.  A bitmap, `sc_copied`, records
the copied clusters; a copied cluster goes to a small cache, and the
snapshot's kernel thread writes it to the backing store, recording
where through an indirect table kept on the backing store too.  The
page daemon may not wait for that: a write from it to an uncopied
cluster fails with `ENOMEM` and is retried later.

**Reading the snapshot.**  The thread serves reads: clusters not
copied are read from the device, which still holds their old contents;
copied ones are replaced from the cache or the backing store.

**Persistent snapshots.**  When the backing store is a file on the
snapshotted FFS itself, fss asks the file system to make the snapshot
(`VFS_SNAPSHOT`, `sys/ufs/ffs/ffs_snapshot.c`): FFS keeps it in the
file, survives unmount and reboot, and fss only reads it.  Such a
internal snapshot, made as a temporary file, is what `dump -X` and
`fsck_ffs -X` use to work on a mounted file system.

**Limits.**  A non-persistent snapshot lasts until it is unconfigured
or the backing store fills; then the snapshot fails (reads return
`ENXIO`) but the file system goes on.  The file system must support
suspension.

## Rules

1. A pseudo-disk's lower request is a new buffer; never pass the
   caller's buffer down or change its data.
2. Allocation in a strategy or start routine must not sleep unless the
   caller can; return `EAGAIN` and retry from completion instead.
3. Every lower request is accounted on its vnode (`v_numoutput` for
   writes) and every upper request ends in exactly one `biodone()`.
4. Work too heavy for interrupt context (crypto, decompression,
   copy-on-write) runs in a thread or workqueue, never in the
   completion function itself.
5. vnd does its file I/O with the credentials it was configured with
   (`sc_cred`), not those of the process causing the I/O.

## Source pointers

- `sys/kern/vfs_bio.c` (`getiobuf()`, `nestiobuf_setup()`,
  `nestiobuf_done()`)
- `sys/dev/vnd.c`, `sys/dev/vndvar.h`; vnd(4), vnconfig(8),
  vndcompress(1)
- `sys/dev/cgd.c`, `sys/dev/cgd_crypto.c`, `sys/dev/cgdvar.h`;
  cgd(4), cgdconfig(8)
- `sys/dev/fss.c`, `sys/dev/fssvar.h`, `sys/kern/vfs_trans.c`
  (`fscow_*`), `sys/ufs/ffs/ffs_snapshot.c`; fss(4), fssconfig(8)
