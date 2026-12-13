*Part B5, chapter 8 (The kernel: files and storage) · previous: [The NFS client](The-NFS-client) · [contents](Home) · next: [Mbufs](Mbufs)*

# vnd, cgd and fss

*Status: todo — scope and source pointers only.*

Disks made of other things: vnd(4), a disk backed by a file, and the
two ways it does I/O; cgd(4), an encrypting disk over another disk;
fss(4), copy-on-write snapshots of a mounted file system.  All three
use nested buffers to pass I/O to the layer beneath.

Until it is written: [How the layers meet: vnd(4) on a file](Block-I-O-and-caches#how-the-layers-meet-vnd4-on-a-file).

## Source pointers

- `sys/dev/vnd.c`, `sys/dev/cgd.c`, `sys/dev/fss.c`
- vnd(4), vnconfig(8), cgd(4), cgdconfig(8), fss(4), fssconfig(8)
