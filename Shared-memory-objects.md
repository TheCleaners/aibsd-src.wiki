*Part B4, chapter 7 (The kernel: memory) · previous: [Memory and DMA](Memory-and-DMA) · [contents](Home) · next: [Swap and the page daemon](Swap-and-the-page-daemon)*

# Shared memory objects

POSIX shared memory (`shm_open(2)`, `shm_unlink(2)`) and Linux's
`memfd_create(2)` give a process a file descriptor for memory with no
file system behind it.  Both are one object type in the kernel (aiBSD):
`struct shmobj` (`sys/sys/shmobj.h`, `sys/kern/uipc_shm.c`).  A named
object can be found by name until it is unlinked; a memfd object has no
name and lives as long as its files and mappings.  System V shared
memory (`shmget(2)`) is a separate mechanism and is not covered here.
The memory itself is an anonymous UVM object (`uao_create`), described
in [Virtual memory, from the ground up](Virtual-memory).

## The object

A `struct shmobj` holds:

- the memory, a reference to an anonymous UVM object (`so_uobj`);
- the size (`so_size`) and, for memfd, the seals (`so_seals`);
- the attributes: permission bits, owner, group, link count (1 while
  named, else 0) and birth, access, modification and change times;
- a reference count: one per open file, plus one for the name while
  the object has one;
- the name space it is charged to and a label that `fcntl(F_GETPATH)`
  returns.

Mappings do not count in the object's reference count.  `mmap` hands
the mapping a reference to the UVM object directly, so the memory
outlives the name and every file as long as a mapping holds it; the
`shmobj` itself goes with its last file.

Files of these objects have type `DTYPE_SHM` and their own file
operations (`shmobj_fileops`): read, write, seek, `fstat`,
`ftruncate`, `posix_fallocate`, `mmap`, `fcntl`, `poll` and kqueue
(always ready), `fchmod` and `fchown`.  `fstat` reports `S_IFREG`
with the object's mode, owner and times; `fstat(1)` lists the files.

### Locks

Two locks per object, with different jobs:

- **`so_lock`** is a reader/writer lock over the contents, the size
  and the seals.  Readers of the data hold it shared; anything that
  changes the size or the seals holds it exclusive.  It is held across
  copies to and from user space, which can sleep in a page fault, so
  it must be a sleepable lock (an adaptive mutex may not be held
  there).
- **`so_mtx`** is a mutex over the attributes and times, never held
  across a sleep.

A call that moves the file offset (`read`, `write`, `lseek`) reads and
stores the offset with `so_lock` held exclusive, so such calls on one
open file are atomic with respect to each other.  The order is the name
space's lock before `so_mtx`, and `so_lock` before `so_mtx` before the
file's `f_lock`.

## Names

Named objects live in a **name space**: a hash table under a
reader/writer lock.  There is one name space; `shm_ns_of()` picks it
from the caller's credential, which is where a container gets its own.

Within the name space a name belongs to a root directory: the root of
the process that made it.  The name entry holds a reference to that
directory, and a lookup matches both the name and the caller's root.
A process under `chroot(2)` therefore sees the names made under the
same root, as files in a shared memory directory would behave.  The
model treats names as opaque keys, so the scoping changes none of its
rules.

Three rules keep names and objects consistent:

1. **A lookup takes its reference under the lock.**  An open finds the
   name and references the object before the lock is dropped, so an
   unlink cannot free the object between the two.
2. **Creation allocates outside the lock and inserts after a second
   lookup.**  An `O_CREAT` that misses under the shared lock allocates
   the object without the lock, then takes the lock exclusive and looks
   again.  If the name appeared meanwhile, the call opens that object
   (or fails with `EEXIST` under `O_EXCL`) and frees its own unseen
   object.  So exactly one `O_EXCL` creator wins.
3. **`shm_unlink` drops only the name's reference.**  Open files and
   mappings keep the object.

These rules are modelled in `tests/models/kern/ShmNames.tla`, over two
processes, two names and three objects.  Its invariants include
`NameLive` (a name leads to a live object), `HeldLive` (nothing held is
freed), `RefExact` (the counts are exact) and `ExclOne` (one `O_EXCL`
winner per life of a name).  Three constants each break one rule as
code could -- taking the reference after the lock is dropped, freeing
on unlink, inserting without the second lookup -- and the checker finds
a violation for each.  `NameLive` is also a `KASSERT` in
`shm_lookup()`.  See [Models of kernel protocols](Models-of-kernel-protocols).

The name rules:

- Leading slashes are skipped, so `"/x"` and `"x"` name one object
  (POSIX leaves a name without a leading slash implementation-defined;
  Linux treats them alike too).
- Another slash, or an empty name, gives `EINVAL`.
- A name longer than `NAME_MAX` gives `ENAMETOOLONG`.

No file system is involved, so shared memory works in a chroot or a
container without any mount.  `shm_open` is system call 773 and
`shm_unlink` 774, in the range of numbers that are aiBSD's own
([Numbered ABI spaces](Numbered-ABI-spaces)), with `netbsd32` entries;
libc has the stubs.

`shm_open` accepts `O_RDONLY` or `O_RDWR`, with `O_CREAT`, `O_EXCL`,
`O_TRUNC` (not with `O_RDONLY`), `O_NONBLOCK` and `O_CLOFORK`.
`FD_CLOEXEC` is always set, as POSIX requires.  A new object takes the
mode given, less the umask, and the caller's effective IDs as owner.

## Permissions

Checks go through kauth(9) with the action `KAUTH_SYSTEM_POSIXSHM` and
four requests: open, unlink, chmod and chown (see
[Security, kauth and secmodel](Security-kauth-and-secmodel)).  The
shared memory code's own listener grants:

- **open**: the owner's mode bits if the caller is the owner, else the
  group's if the caller is in the group, else the others' -- the same
  rule as for a file;
- **unlink** and **chmod**: the owner;
- **chown**: the owner, only to change the group to one the owner is
  in (`_POSIX_CHOWN_RESTRICTED`).

`secmodel_suser` grants the super-user the rest.

`fchmod(2)` and `fchown(2)` reach the object through two file
operations, `fo_chmod` and `fo_chown`.  Vnodes and shared memory
implement them; other file types give `EINVAL`.

## Limits

Every object, memfd included, is charged to the name space of the
credential that made it, from creation until it is freed: its size
rounded up to whole pages, and for an object made under a name, one
object as well.  So memfd objects count against `shm_maxbytes`, and
only named objects count against `shm_maxobjects`.  The charge follows
the size, not the pages touched, so only the calls that set the size
can reach the limit -- `ftruncate`, `posix_fallocate` and a `write`
that grows the object -- and they can report it.  A page fault never
fails for the limit.

| sysctl | Meaning |
|--------|---------|
| `kern.posix.shm_maxbytes` | bytes the name space may hold; default half of RAM, the size Linux gives `/dev/shm` |
| `kern.posix.shm_maxobjects` | objects the name space may hold; default one per 16 pages of RAM, at least 1024 |
| `kern.posix.shm_names` | names in use |
| `kern.posix.shm_objects` | named objects charged |
| `kern.posix.shm_bytes` | bytes charged |

All five answer for the caller's name space.  Creating past
`shm_maxobjects` fails with `ENOSPC`, as do `ftruncate` and
`posix_fallocate` growing past `shm_maxbytes`.  A `write` fills what
still fits and fails only when nothing does.

The process's file size limit, `RLIMIT_FSIZE`, applies to shared memory
and memfd objects as to a regular file: growth past it fails with
`EFBIG` and `SIGXFSZ`, and a write across it is cut short.  Room below
the current size always counts: a write that starts past the limit but
within the object's size goes through up to the size.  The vnode code
and the shared memory code share the signal-and-fail step,
`rlimit_fsize_fail()` (`sys/kern/vfs_vnops.c`).

## Sizes, writes and seeks

- **The largest size** is `SHM_MAXSIZE`, the last whole page below
  `OFF_MAX`, so rounding a size up to pages never overflows.
  `ftruncate` past it fails with `EFBIG`, and a write that reaches it
  is cut short there.
- **A write that fails never changes the size.**  The room (largest
  size, file size limit, seals, name space limit) is checked before the
  object grows; a short write keeps only the growth it filled.  The
  undo of a call's own growth goes below the seals, so `F_SEAL_SHRINK`
  does not stop it.
- **`pwrite` ignores `O_APPEND`** and writes at the offset given, as
  POSIX has it; `write` on an `O_APPEND` descriptor still appends.
- **`SEEK_DATA` and `SEEK_HOLE`** see all data up to the size and a
  virtual hole at the end.  They give `ENXIO` only for an offset at or
  past the end (and `SEEK_DATA` on an empty object); a negative offset
  searches from the start.
- **Timestamps** move only with the content or the size: a write or a
  change of size marks the modification and change times, and a read
  that returns data marks the access time.  A read of 0 bytes, a
  truncate to the same size and `posix_fallocate` within the size
  change none of them.

## Mapping past the end

POSIX lets a mapping of a shared memory object extend past the object's
end.  Whole pages past the end give `SIGBUS`, and so do pages that a
shrinking `ftruncate` discards.  Two UVM calls for anonymous objects
make that work (`sys/uvm/uvm_aobj.c`):

- **`uao_set_bound(uobj, bound)`**: from the page after `bound` on the
  object has no pages.  `uao_get` fails with `EINVAL` there, which the
  fault code turns into `SIGBUS` as for a vnode past end of file, and
  it fetches no neighbouring pages past the bound.
- **`uao_truncate(uobj, size)`**: sets the bound and discards every
  page past it, whoever maps it (wired pages too, as a vnode truncation
  does), and the swap slots of pages that were out on swap.

`uao_truncate` is needed because the usual way to drop an object's
pages, `uao_put` with `PGO_FREE`, only deactivates the pages of an
object with more than one reference.  Every mapping holds one, and an
`msync` invalidation must leave other mappers their data.  With
`uao_put` alone, a shrunk object's old contents would stay in existing
mappings, come back when the object grew again, and no longer count
against the size or the limit.

The object keeps its bound at its size, so:

- `mmap` accepts a range past the end and fails only when offset plus
  length overflows (`EOVERFLOW`);
- a shrink discards the mapped pages past the new end;
- growth shows zeros.  Growing does not allocate: only the old last
  page past the old end is zeroed, and a shrink zeroes the new last
  page past the new end, so that page reads as zero in any later
  mapping.

The largest protection of a mapping follows the open mode, as for a
vnode: a mapping of a file opened read-write may later be made
writable with `mprotect`, one of a read-only file may not.

## memfd

`memfd_create(2)` (`sys/kern/sys_memfd.c`) makes an object without a
name, following Linux:

- `fstat` reports `S_IFREG|0777`, no links, and the creator as owner;
  `fchmod` and `fchown` change them.
- `fcntl(F_SETFL)` works, so `O_NONBLOCK` can be set; `poll` and
  kqueue report the file always ready.
- `lseek` to a negative offset gives `EINVAL`.
- With `MFD_ALLOW_SEALING`, `fcntl(F_ADD_SEALS)` can forbid shrinking,
  growing or writing.  Named objects are created sealed against
  sealing.  `F_SEAL_WRITE` is refused with `EBUSY` while any mapping
  of the object exists; only writable shared mappings should matter,
  and UVM keeps no count of those.

## Users

libxshmfence keeps the X server's fences in memfd objects
(`HAVE_MEMFD_CREATE` in `external/mit/xorg/lib/libxshmfence/Makefile`);
a file in `/var/shm` is only a fallback when `memfd_create` fails.

## Gaps

[Backlog](Backlog#netbsd-core-changes) 123, 124, 126 to 128 and 130:
no per-process limit on map entries; POSIX errors from UVM's range
checks; no tool to list named objects; no shared memory in rump; no
per-user accounting of anonymous memory, so one user can fill the
global limits; `F_SEAL_WRITE` refused while any mapping exists.

## Further reading

`shm_open(2)`, `memfd_create(2)`, `kauth(9)`, `sysctl(7)`;
`sys/kern/uipc_shm.c`, `sys/kern/sys_memfd.c`, `sys/uvm/uvm_aobj.c`,
`tests/models/kern/ShmNames.tla`, `tests/kernel/t_memfd_create.c`,
`tests/lib/libc/sys/t_shm_open.c`; FreeBSD's `sys/kern/uipc_shm.c` and
`posixshmcontrol(1)` for comparison.
