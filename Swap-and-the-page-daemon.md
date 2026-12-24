*Part B4, chapter 8 (The kernel: memory) · previous: [Shared memory objects](Shared-memory-objects) · [contents](Home) · next: [VFS, vnodes and namei](VFS-vnodes-and-namei)*

*placeholder*

# Swap and the page daemon

Anonymous memory (process heaps and stacks, copy-on-write copies,
tmpfs files, System V and POSIX shared memory) has no file behind it.
When the page daemon wants such a page's frame for something else, the
contents must go to **swap**: a disk partition or a file set aside as
backing store.  This chapter covers how swap is configured, how slots
are numbered and allocated, where an anonymous page records its slot,
and how pages go out and come back.  How the page daemon picks its
victims, its queues and its targets are in
[UVM internals](UVM-internals#the-page-daemons-queues-are-lazy);
the objects themselves in [Virtual memory](Virtual-memory).

## Swap devices

Each partition or file used for swap is a `struct swapdev`
(`sys/uvm/uvm_swap.c`): its vnode and device, its size in pages, the
pages in use and marked bad, a **blist** (a radix-tree bitmap,
`sys/kern/subr_blist.c`) of free pages, its place in the drum (below),
and, for swap files, a block size, a buffer queue and a limit on
outstanding I/O.  Devices are grouped by **priority**: a sorted list
of `struct swappri`, each with a queue of devices.

The swapctl(2) system call does the configuration: `SWAP_ON` with a
path and a priority, `SWAP_OFF`, `SWAP_CTL` (change priority),
`SWAP_STATS` and `SWAP_NSWAP`.  swapctl(8) drives it from
`/etc/fstab` (`sw` entries): at boot `rc.d/swap1` adds block devices
(`swapctl -A -t blk`) once the disks are there, and `rc.d/swap2` adds
swap files and other non-block entries after remote file systems are
mounted.  At shutdown they are removed in the reverse order
(`swapoff=YES` in rc.conf for block devices).

`swap_on()`:

- For a block device it skips the first page (the disk label and boot
  blocks may live there); for a regular file it uses all of it, and
  limits outstanding I/O to 8 requests (2 on NFS, to spare the server).
- If the device holds the miniroot of an install, those pages are
  allocated at once so they are not overwritten.
- It allocates the device's range in the drum and enables it.

Two locks guard it: `swap_syscall_lock` (an rwlock) serializes the
system call against itself, and `uvm_swap_data_lock` (a mutex)
protects the lists, the device structures and the slot maps, and is
what allocation takes.

## Slots and the drum

A **swap slot** is one page of swap, named by a single integer across
all devices.  Every device is given a contiguous range of slot numbers
in a global arena (`swapmap`, a vmem arena), starting at its
`swd_drumoffset`; slot 0 is never handed out, so 0 means "no slot".
This one numbering is the **drum**: `/dev/drum` is a pseudo-device
whose strategy routine (`swstrategy()`) turns a slot number into a
device and an offset (`swapdrum_getsdp()`) and sends the buffer there,
through `VOP_BMAP` of the file for swap files (`sw_reg_strategy()`).

`uvm_swap_alloc(&n, lessok)` finds `n` contiguous free slots: for each
priority from the highest, for each enabled device at that priority,
it asks the device's blist; a device that gives slots moves to the
tail of its queue, so devices of equal priority are used round-robin.
If no device has `n` contiguous slots and the caller accepts fewer,
it halves `n` and tries again.  `uvm_swap_free()` returns slots;
`uvm_swap_markbad()` keeps slots whose read failed allocated for ever,
counted in `swd_npgbad`.

## Where an anonymous page records its slot

| Owner | Slot kept in | Dropped by |
|---|---|---|
| an anon (`struct vm_anon`, in an amap) | `an_swslot` | `uvm_anon_dropswap()` |
| an anonymous object (aobj: tmpfs files, shared memory, `MAP_ANON\|MAP_SHARED`) | per page index: an array for objects up to 64 pages, else a hash of 16-page clusters (`uao_swhash_elt`, at most 256 buckets) | `uao_dropswap()`, `uao_set_swslot()` |

A page may be in memory and in swap at once: after it is read back in,
the slot is kept, so that if the page stays clean it can be freed
again without a write.  The counters keep the two apart:
`uvmexp.swpginuse` counts allocated slots, `uvmexp.swpgonly` the
pages that exist **only** in swap; swap is full when `swpgonly`
reaches the available swap (`uvm_swapisfull()`), not when every slot
is taken, since slots of pages also in RAM can be given up.

## Paging out

The page daemon's pass (`uvmpd_scan_queue()`) handles a dirty
swap-backed page in these steps:

1. It removes every mapping, so the page can no longer be dirtied
   behind its back, and drops any old slot (`uvmpd_dropswap()`): the
   page has new contents to write.
2. It adds the page to the current **swap cluster** (`struct
   swapcluster`): a run of contiguous slots allocated at once, as many
   as fit in one `MAXPHYS` transfer.  The owner records the page's
   slot at once (`an_swslot`, `uao_set_swslot()`), and the page is
   marked `PG_BUSY | PG_PAGEOUT`.  When no slots can be had, the page
   is reactivated; after 16 such pages the pass stops.
3. A full cluster is written with one asynchronous I/O
   (`uvm_swap_put()` → `uvm_swap_io()`).  When the write completes
   (`uvm_aio_aiodone_pages()`, `sys/uvm/uvm_pager.c`), the pages are
   unbusied, clean and backed by their slots, and a later pass frees
   them without I/O.  On an error the owners give the slots back, the
   slots are marked bad (or just freed if the error was `ENOMEM`), and
   the pages are made dirty and reactivated.

**Encryption.**  With `vm.swap_encrypt` (on by default; off in
kernels built with `VMSWAP_DEFAULT_PLAINTEXT`), each device gets a
random AES-256 key when it is first used (`uvm_swap_genkey()`, from
`cprng_strong`), and each page is encrypted with AES-CBC under an IV
derived from its slot number.  The key lives only in kernel memory, so
swap contents are unreadable after a reboot.  The page is encrypted
in place before the write, which is why a page on its way to swap has
no readable contents
([UVM internals](UVM-internals#holding-a-page-busy-wired-loaned)).

## Paging in

A fault on an anon with no page but a slot (`uvmfault_anonget()`), or
on an aobj page with a slot (`uao_get()`), allocates a page and reads
the slot synchronously (`uvm_swap_get()`), one page at a time; the
page comes in clean, still backed by its slot, and `swpgonly` drops by
one.  A read error marks the slot bad and fails the fault.  When a page
is wired (`mlock`, `uvm_fault_wire`) its slot is dropped at once, as a
wired page can never be paged out.

**Out of swap.**  When a fault cannot get memory and nothing can be
reclaimed (`uvm_reclaimable()` is false: swap full and too few file
pages), the fault returns `ENOMEM` and the machine-dependent trap
handler kills the faulting process with `SIGKILL`, logging "UVM: pid
... killed: out of swap".  There is no global choice of victim: the
process whose fault failed is the one killed.

## Removing swap

`swap_off()` disables the device for new allocations, subtracts its
pages from the available swap, and then pages **everything** on it
back in: `uao_swap_off()` walks every aobj and `amap_swap_off()` every
amap, reading each page whose slot falls in the device's range and
dropping the slot.  If memory runs out on the way, or slots are still
in use afterwards, the device is enabled again and the call fails
(`ENOMEM`, `EBUSY`).  Only then are the device's range in the drum and
its blist freed.

## Rules

1. Slot 0 means "none"; every owner of swap-backed pages keeps its
   slots itself, and frees them when the page is freed or rewritten.
2. A page with new contents loses its old slot before it is written
   again.
3. Wired pages hold no swap.
4. "Swap full" is about pages that live only in swap, not about
   allocated slots.
5. Never read the contents of a page marked `PG_PAGEOUT`.

## Source pointers

- `sys/uvm/uvm_swap.c` (`sys_swapctl`, `swap_on`, `swap_off`,
  `uvm_swap_alloc`, `uvm_swap_free`, `uvm_swap_io`, `swstrategy`,
  `sw_reg_strategy`, encryption), `sys/sys/swap.h`,
  `sys/kern/subr_blist.c`
- `sys/uvm/uvm_pdaemon.c` (`uvmpd_scan_queue`, `struct swapcluster`),
  `uvm_anon.c`, `uvm_aobj.c` (`uao_set_swslot`, `uao_swap_off`),
  `uvm_amap.c` (`amap_swap_off`), `uvm_fault.c` (`uvmfault_anonget`)
- `sbin/swapctl/`, `etc/rc.d/swap1`, `etc/rc.d/swap2`
- swapctl(2), swapctl(8), fstab(5), drum(4)
