*Part B5, chapter 4 (The kernel: files and storage) · previous: [Block I/O: the page cache, the buffer cache and struct buf](Block-I-O-and-caches) · [contents](Home) · next: [UFS2 between NetBSD and FreeBSD](UFS2-between-NetBSD-and-FreeBSD)*

# Disks, partitions and wedges

*Status: todo — scope and source pointers only.*

How a disk becomes devices: `struct disk` and its statistics, BSD
disklabels and the partitions they define, wedges (dk(4)) discovered
from GPT, MBR and other formats and how a wedge translates block
numbers onto its parent (`dk_translate`), the common disk driver code
in `dksubr.c`, and the bufq(9) strategies that order requests.

Until it is written: [Block I/O and caches](Block-I-O-and-caches)
for `struct buf` and strategy routines.

## Source pointers

- `sys/kern/subr_disk.c`, `subr_disk_mbr.c`, `sys/sys/disk.h`,
  `sys/sys/disklabel.h`
- `sys/dev/dkwedge/dk.c` and the `dkwedge_*.c` discovery methods
- `sys/dev/dksubr.c`, `sys/kern/subr_bufq.c`
- dk(4), disk(9), dksubr(9), bufq(9), gpt(8), dkctl(8)
