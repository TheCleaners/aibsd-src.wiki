*Part B5, chapter 2 (The kernel: files and storage) · previous: [VFS, vnodes and namei](VFS-vnodes-and-namei) · [contents](Home) · next: [Pipes, FIFOs and event notification](Pipes-FIFOs-and-event-notification)*

# Files, descriptors and device nodes

How a process talks to a driver: it opens a device node, gets a
**file descriptor**, and reads, writes, `ioctl`s, `mmap`s, polls and
closes through it.  This chapter follows that path through NetBSD and
Linux, and shows how the compat layer lets Linux's DRM own the
`/dev/dri` nodes on NetBSD.  It ends with the three ways a process
waits for a descriptor to become ready — `select`/`poll`, kqueue and
Linux's epoll — because a graphics stack spends its life waiting on
DRM events.

Prerequisites: [Devices and drivers](Devices-and-drivers).

## Three layers

Both kernels have the same three layers, with different names:

| | NetBSD | Linux |
|---|---|---|
| per-process number | file descriptor (index into `filedesc_t`) | file descriptor (index into `struct fdtable`) |
| open file | `struct file` (`file_t`) | `struct file` |
| what it is open on | a vnode, a socket, a pipe, or a cloned object | an `inode` (and its `address_space`) |
| operations | `struct fileops` (`f_ops`), per *kind* of file | `struct file_operations` (`f_op`), per *driver* |
| device operations | `struct cdevsw` / `struct bdevsw`, per major | `file_operations` registered per major (`register_chrdev`, `cdev_add`) |

A **descriptor** is just a small integer naming an entry in the
process's table.  Several descriptors (after `dup`, or in parent and
child after `fork`) can refer to one **open file**, which holds the
offset, the open mode and a reference count; the open file refers to
the **object** — for a device, the device node's vnode on NetBSD, an
inode on Linux.

## NetBSD

### The open file

`struct file` (`sys/sys/file.h`): `f_ops` (the operations),
`f_data` (the object they act on), `f_type` (`DTYPE_VNODE`,
`DTYPE_SOCKET`, `DTYPE_MISC`...), `f_flag` (`FREAD`, `FWRITE`,
`FNONBLOCK`...), `f_offset`, `f_cred` (the opener's credentials),
`f_count` (references).

`struct fileops` is one table per kind of file: `fo_read`,
`fo_write`, `fo_ioctl`, `fo_fcntl`, `fo_poll`, `fo_stat`, `fo_close`,
`fo_kqfilter`, `fo_mmap`, `fo_seek`, ...  Vnodes have `vnops`, sockets
`socketops`, and a driver can supply its own.

Descriptor functions (`kern/kern_descrip.c`):

- `fd_allocfile(&fp, &fd)` — reserve a descriptor and a fresh
  `struct file`, not yet visible to the process;
- `fd_affix(p, fp, fd)` — make it visible;
- `fd_abort(p, fp, fd)` — give both back (an open that failed);
- `fd_getfile(fd)` / `fd_putfile(fd)` — look a descriptor up and
  hold it while using it; `fd_close(fd)` closes (after `fd_getfile`).

### The table, and lookups without a lock

**Two counts.**  `ff_refcnt` in the descriptor's `fdfile_t` counts the
uses of the *descriptor* within the process at this moment; `f_count`
in the `struct file` counts the descriptors (and messages in flight)
that name the *open file*.  A system call takes only the first, with
`fd_getfile()`.

```mermaid
classDiagram
  %% level: 2. Parent: the level 1 map (Diagrams). Children: close() while another thread reads, below; which side owns which queue when a key is typed into a pseudo-terminal (Terminals and pseudo-terminals); what happens to an open disk when its driver detaches (Disks, partitions and wedges).
  %% read: sys/sys/filedesc.h, sys/sys/file.h, sys/kern/kern_descrip.c
  class filedesc {
    fd_lock
    fd_dt: active table
    fd_refcnt: sharers of the table
    fd_knhash
  }
  class fdtab {
    dt_nfiles
    dt_ff: slots
    dt_link: outgrown table
  }
  class fdfile {
    ff_refcnt: uses now, FR_CLOSING
    ff_file
    ff_knlist
    ff_closing
  }
  class file {
    f_count: descriptors naming it
    f_ops
    f_data
  }
  filedesc --> fdtab : fd_dt
  fdtab --> fdtab : dt_link
  fdtab "1" --> "*" fdfile : dt_ff
  fdfile --> file : ff_file
```

*Level 2 ([diagrams](Diagrams)).  What lies between a descriptor
number and an open file?*  Reading goes from left to right without a
lock; changes take `fd_lock`.  Old tables point at the same
`fdfile_t`s, so a reader that still has one counts on the right
object.

**The lookup.**  `fd_getfile()` loads the table pointer, finds the
slot's `fdfile_t`, raises its count, and only then reads `ff_file`.  A
closer does the reverse: it clears `ff_file`, then lowers the count.
The raise is an acquire and the lowering a release, so either the
reader sees the cleared pointer and fails, or the closer sees the
reader's count and waits for it (the comment in `fd_getfile()` goes
through the four orders).  The `fdfile_t`s are not freed while the
table is in use, and a table that was outgrown (`fd_tryexpand()`) is
kept, linked behind the new one (`dt_link`), until the table itself is
freed; that is what the lockless reader needs.  A table with one user
(`fd_refcnt == 1`) is handled with plain operations throughout.

### Closing a descriptor that others use

1. The closer (`fd_close()`) clears `ff_file`, so that new lookups
   fail, and drops its own count.
2. If others remain, it sets `FR_CLOSING`, removes the knotes attached
   to the descriptor (`knote_fdclose()`) and calls the file's
   `fo_restart`, which wakes those asleep in it; their calls return
   `ERESTART`.  It then sleeps on `ff_closing` until the count is
   zero.
3. Each of the others drops its count in `fd_putfile()`, sees
   `FR_CLOSING`, and goes through `fd_close()`, where it finds the
   file already gone and only wakes the closer.
4. Each restarted system call looks the descriptor up again and gets
   `EBADF`.
5. The closer frees the slot and drops its reference to the open file
   (`closef()`).

A file system or a socket does not know through which descriptor a
sleeper came (`dup`), so `fo_restart` wakes all, and those that came
through another descriptor of the same file go on after their restart.

```mermaid
sequenceDiagram
  %% level: 3. Parent: what lies between a number and an open file (above). Children: none.
  %% read: sys/kern/kern_descrip.c fd_getfile, fd_close, fd_putfile; sys/kern/sys_pipe.c pipe_restart, pipe_read
  participant R as Reader
  participant D as fdfile
  participant C as Closer
  participant P as pipe
  R->>D: fd_getfile(): ff_refcnt 1
  R->>P: pipe_read(): sleeps on pipe_rcv
  C->>D: fd_getfile(): ff_refcnt 2
  C->>D: fd_close(): ff_file = NULL, ff_refcnt 1
  C->>D: FR_CLOSING set
  C->>P: fo_restart: PIPE_RESTART, wake all
  C->>D: sleeps on ff_closing
  P-->>R: pipe_read() returns ERESTART
  R->>D: fd_putfile(): FR_CLOSING, so fd_close()
  R->>D: ff_file is NULL: ff_refcnt 0, wakes ff_closing
  C->>D: slot freed
  C->>P: closef(): pipe_close()
  R->>D: call restarted, fd_getfile(): EBADF
```

*Level 3 ([diagrams](Diagrams)).  How does a thread asleep in a read
get out when another thread closes the descriptor?*  The file is an
empty pipe.  By the time `pipe_close()` runs, nobody uses the pipe
through this descriptor; it waits only for the other end
([Pipes](Pipes-FIFOs-and-event-notification#pipes)).

### Close-on-fork and a shared table

A descriptor marked close-on-fork (`O_CLOFORK` at open, `FD_CLOFORK`
through `fcntl`) is closed where the descriptor table is **copied**:
`fd_copy()` (`kern/kern_descrip.c`), called when `fork(2)` gives the
child a table of its own, leaves such descriptors out of the copy.
`clone(2)` with `CLONE_FILES` makes no copy: the child shares the
table, as a thread does, so nothing is closed, and the flag stays with
the descriptor for a later fork from either side.  FreeBSD's
`rfork(2)` without `RFFDG` behaves the same.

A process that shares its table and then needs one of its own --
`exec` while the table is shared, or Linux's
`close_range(CLOSE_RANGE_UNSHARE)` -- is not a new process, so it gets
`fd_copy_unshare()`, which keeps close-on-fork descriptors with their
flag; `exec` then clears the flag and keeps the descriptor, as POSIX
asks.  `fd_copy()` stays the copy for a new process (fork,
`posix_spawn`, rump's fork) and leaves them out.

Upstream NetBSD refuses such a clone with `EINVAL` as soon as any
descriptor of the process is close-on-fork (PR 61160).  libc's time
zone code keeps its zone file open with `O_CLOFORK`, so after one call
to `localtime(3)` a program could no longer clone with a shared table
-- which is how the sanitizers stop threads -- and upstream works
around it in `localtime.c`.  This tree drops the refusal
(`sys/kern/kern_fork.c`); `tests/lib/libc/sys/t_clone.c` checks both
cases: a shared table keeps the descriptor and its flag, a copied one
closes it in the child only.

### Advisory locks and their owners

A vnode carries one list of advisory locks (`v_lockf`), kept by the
lock manager in `sys/kern/vfs_lockf.c`.  Every lock is a byte range
with a type (shared or exclusive) and an **owner**: an id
(`lf_id`) and a kind (`lf_flags`).  Locks of the same owner merge,
split and replace each other; locks of different owners conflict.  Who
the owner is decides everything else, chiefly when a lock goes away.
Three kinds exist:

| Interface | Kind | Owner id | Range | Released by |
|---|---|---|---|---|
| `fcntl(F_SETLK)`, `F_SETLKW`, `F_GETLK`, `lockf(3)` | `F_POSIX` | the process | bytes | the process closing **any** descriptor of the file, or exiting |
| `flock(2)` | `F_FLOCK` | the open file (`struct file`) | whole file | `LOCK_UN`, or the last close of the open file |
| `fcntl(F_OFD_SETLK)`, `F_OFD_SETLKW`, `F_OFD_GETLK` | `F_OFD` | the open file (`struct file`) | bytes | `F_UNLCK`, or the last close of the open file |

The process-owned kind is the historical POSIX record lock, and its
release rule is its well-known defect: a library that opens and closes
a file the program has locked drops the program's locks, and threads of
one process cannot exclude each other since they are one owner.  Locks
owned by the **open file description** (POSIX.1-2024) fix both: the
owner is what `open(2)` returns, so descriptors made by `dup(2)` or
inherited across `fork(2)` share the locks, two `open(2)` calls of
the same file are two owners even in one process, and closing some
other descriptor of the file changes nothing.

`fcntl` (`sys/kern/sys_descrip.c`) turns the `F_OFD_*` commands into
their process-owned counterparts with a different id and kind, and
marks the file `FHASOFDLOCK`.  At the last close, `closef()`
(`sys/kern/kern_descrip.c`) releases the file's OFD locks if the flag
is set, and its `flock(2)` lock if `FHASLOCK` is: two flags, because
`flock(LOCK_UN)` clears `FHASLOCK` while byte-range locks may remain.
For process-owned locks the process carries `PK_ADVLOCK` instead, and
every close of a descriptor by such a process unlocks the file.

A `flock(2)` lock and the OFD locks of one open file have the same id,
so the lock manager compares owners by id **and** kind
(`lf_sameowner()`): they stay separate owners and conflict like any
others, as a process's `flock(2)` and `fcntl` locks already do.

Two details follow from the owner not being a process:

- `F_GETLK` and `F_OFD_GETLK` describe the blocking lock, including its
  owner's pid in `l_pid`; for a lock owned by an open file that is -1,
  as a file may be shared by several processes.  On input, the
  `F_OFD_*` commands require `l_pid` to be 0 and fail with `EINVAL`
  otherwise, as POSIX lists a nonzero value among invalid lock data.
- Deadlock detection (`EDEADLK` from `F_SETLKW`) follows the chain of
  waits from the blocking lock's owning process to the lock that
  process sleeps on.  It runs only when both locks are process-owned:
  an open file has no single waiter to follow, so for OFD locks, as for
  `flock(2)`, a cycle blocks until a signal interrupts a waiter.

`tests/kernel/t_ofdlock.c` covers the owner rules: separate owners for
separate opens, sharing across `dup` and `fork`, what a close of one
descriptor leaves in place, `F_OFD_GETLK` and `l_pid`, a waiting
`F_OFD_SETLKW`, and invalid arguments.

### Passing descriptors over a local socket

A process sends open files to another over a local socket as
`SCM_RIGHTS` control messages (`sys/kern/uipc_usrreq.c`).  On the way
in, `unp_internalize()` turns every `SCM_RIGHTS` header of the
`sendmsg` into file pointers, merged into one converted header; any
other control message type gives `EINVAL`.  While the files sit in a
socket buffer they count as in flight, which the garbage collector for
descriptors that only reference each other needs to know.

Receiving is two-phase, because the control buffer the receiver gave
may be too small, and a descriptor must not appear in the receiver's
table unless its number is delivered:

1. **Reserve.**  `unp_externalize()` reserves a slot per file
   (`fd_alloc()`), writes the slot numbers into the message, and keeps
   the file pointers past the control data (`struct unp_pending`).  The
   files stop counting as in flight here, so the garbage collector sees
   them as held by the receiver while the copy-out runs.
2. **Install or abort.**  `unp_externalize_finish()`, called from
   `free_control_mbuf()` on every `recvmsg` path (native, netbsd32,
   Linux and 4.3BSD), installs the files (`fd_affix()`, with the
   close-on-exec and close-on-fork flags the receiver asked for) of the
   messages that were copied out, and frees the reserved slots
   (`fd_abort()`) of the rest.  Either way it then drops the reference
   the message held, so a dropped file nobody else holds is closed.

A control buffer too small for the rights therefore drops them with
`MSG_CTRUNC` without touching the table.  Installing first and closing
by number afterwards would close whatever another thread had opened
under a freed number in between, would let other threads use the
dropped descriptors for a moment, and would release the receiver's own
`fcntl` record locks on the file, as closing any descriptor for a file
does.  `t_sendrecv:recvmsg_rights_truncated` checks that the
receiver's lock survives a truncated receive and that no descriptor is
left behind.

### The SIGIO owner

A file that delivers `SIGIO` or `SIGURG` (a socket, a terminal, a pipe
with `O_ASYNC`) has an **owner**, the process or process group that
receives them.  The file op keeps it, and `fcntl(F_SETOWN)` and
`F_GETOWN` reach it through the `FIOSETOWN` and `FIOGETOWN` ioctls, with
the historical encoding: a positive number is a process, a negative
one a process group.  That encoding collides with the error return,
since `F_GETOWN` returning a process group of id 1 looks like -1.

POSIX.1-2024's `F_SETOWN_EX` and `F_GETOWN_EX` pass a
`struct f_owner_ex` instead: a `type`, `F_OWNER_PID` or
`F_OWNER_PGRP`, and a positive `pid`.  They are a different spelling
of the same state: `fcntl` converts the structure to the signed
encoding and calls the same ioctls, so the two interfaces always agree.
An unknown type or a negative id fails with `EINVAL`.  The
`owner_ex` case in `tests/kernel/t_fcntl.c` checks both directions.

A socket posts `SIGIO` from its buffers' wakeups: `sorwakeup()` with
`POLL_IN` when there is something to read, `sowwakeup()` with
`POLL_OUT` when there is room to write (`sys/kern/uipc_socket2.c`).
When a socket is done in both directions at once -- its peer closed,
or the connection was torn down (`soisdisconnecting()`,
`soisdisconnected()`) -- it wakes readers and writers but posts **one**
`SIGIO`, with `POLL_IN` (`sorwwakeup()`).  Two signals of the same
number merge only if the first is still pending when the second comes,
so posting one per direction would give the program one or two
signals, and a `si_code` that depends on timing.

### Writing at an offset, seeking for data, the file size limit

Three rules of POSIX.1-2024 decide how a regular file's offset and
size behave in `vn_write()` and `vn_seek()` (`sys/kern/vfs_vnops.c`):

- **`pwrite` writes where it is told**, "regardless of whether
  `O_APPEND` is set".  `vn_write()` sets `IO_APPEND` only for a write
  that moves the file offset (`FOF_UPDATE_OFFSET`): `write(2)` on an
  `O_APPEND` descriptor appends, `pwrite(2)` does not.  A file
  system's append-only flag still refuses a positioned write anywhere
  but at the end.  [Shared memory objects](Shared-memory-objects#sizes-writes-and-seeks)
  follow the same rule.
- **An offset that does not fit fails.**  `lseek` whose resulting
  offset cannot be represented in an `off_t` fails with `EOVERFLOW`
  and leaves the offset unchanged, rather than clamping it to the
  largest `off_t`; stdio's `fseeko` checks its addition the same way.
- **`SEEK_DATA` and `SEEK_HOLE` find the smallest location not less
  than the offset.**  They fail with `ENXIO` only for an offset at or
  past the end (and `SEEK_DATA` on an empty file); a negative offset
  searches from the start.  A file system that tracks holes answers
  through the `FIOSEEKDATA` and `FIOSEEKHOLE` ioctls; one that cannot
  answer gets the generic answer, all data with a hole at the end, and
  any other error of the ioctl is the call's.
- **`RLIMIT_FSIZE` cuts a write at the limit.**  The room left below
  the limit is computed in `off_t`.  With a 32-bit `size_t` (ILP32), a
  cast of the room to `size_t` would keep only its low 32 bits and cut
  writes near 4 GiB even with no limit set.

`setrlimit(2)` stores any value above `RLIM_INFINITY` as
`RLIM_INFINITY`, and it reads back as such.  `rlim_t` is unsigned and
`RLIM_INFINITY` is its largest signed value, so a value such as
`(rlim_t)-1`, which some programs use for "no limit", would otherwise
turn negative where the kernel compares a limit as a signed quantity;
for `RLIMIT_FSIZE` every growing write would then fail with `EFBIG` and
`SIGXFSZ`.

### Rules checked before the file system: rename and file times

Some POSIX rules are enforced in the system call layer
(`sys/kern/vfs_syscalls.c`), so that every file system gives the same
answer (the locking and hierarchy checks of rename itself are in
[VFS, vnodes and namei](VFS-vnodes-and-namei#renaming-locks-and-the-hierarchy)):

- **`rename` of two links to the same file does nothing and
  succeeds**, as POSIX requires, whether the names are the same name
  or two hard links.  This holds for `rename` and `renameat` alike;
  there is no second entry point with the 4.4BSD rule, which removed
  the old name.
- **A path whose last component is `.` or `..` gives `EINVAL`**, on
  either side.  The target is checked on its path text before any
  lookup (`pathbuf_final_isdot()` in `sys/kern/vfs_lookup.c`, trailing
  slashes skipped), because after a lookup the answer would depend on
  the file system: most refuse a rename lookup of `.` themselves, with
  `EISDIR`.  The source is checked on its final component after its
  lookup.
- **File times are range-checked.**  `utimensat` and `futimens` give
  `EINVAL` for a `tv_nsec` that is neither `UTIME_NOW` nor
  `UTIME_OMIT` and lies outside [0, 999999999].  `utimes`, `lutimes`
  and `futimes` take no special values: a `tv_usec` outside
  [0, 999999] is `EINVAL`, even one that equals `UTIME_NOW` or
  `UTIME_OMIT`.

### Device nodes and the cdevsw

A device node (`/dev/dri/card0`) is a file whose vnode carries a
**device number**: major and minor (`major(dev)`, `minor(dev)`,
`makedev`).  The **major** picks a driver's `struct cdevsw`
(`sys/sys/conf.h`) — `d_open`, `d_close`, `d_read`, `d_write`,
`d_ioctl`, `d_poll`, `d_mmap`, `d_kqfilter`, ... and `d_flag` (e.g.
`D_MPSAFE`: the methods run without the kernel lock).  The **minor**
picks the instance within the driver; its meaning is the driver's.

Majors are assigned in `sys/conf/majors` (`device-major drm char 180
drmbase | drmkms`); nodes are created by `MAKEDEV` (`etc/MAKEDEV.tmpl`)
or the driver's module attaches its `cdevsw` at load
(`devsw_attach("drm", NULL, &bmajor, &drm_cdevsw, &cmajor)`).

`open("/dev/dri/card0")` goes namei → the special-file vnode →
`spec_open` → `d_open(dev, flags, fmt, l)`.  After that, `read` and
`ioctl` on the descriptor go vnode → specfs → `d_read`, `d_ioctl`:
the file is a *vnode* file, and every open of the node shares the
driver's per-device state unless the driver keeps per-open state
itself — which `d_*` methods have no place for.

A disk has a `bdevsw` as well, and two nodes per partition: the
**block** device (`/dev/wd0a`), read and written through the buffer
cache, and the **raw** character device (`/dev/rwd0a`), whose reads
and writes go straight to the driver's strategy routine through
physio ([Block I/O and caches](Block-I-O-and-caches#raw-devices-and-physio)).

### Cloning devices

Drivers that need **per-open state** (DRM keeps a `drm_file` per open
— its authentication, its GEM handles, its event queue) use the
cloning pattern instead:

```c
static int
foo_open(dev_t dev, int flags, int fmt, struct lwp *l)
{
	struct file *fp;
	int fd, error;

	if ((error = fd_allocfile(&fp, &fd)) != 0)
		return error;
	/* ... make the per-open object `priv' ... */
	return fd_clone(fp, fd, flags, &foo_fileops, priv);
}
```

`fd_clone` fills in the new file (`DTYPE_MISC`, `foo_fileops`,
`f_data = priv`), affixes it, records the descriptor in
`curlwp->l_dupfd`, and returns the magic error `EMOVEFD`.  `vn_open`
passes that up as "move descriptor `l_dupfd`", and `open(2)`
(`do_open`) moves the file to the descriptor it returns
(`fd_dupopen`).  From then on the descriptor is not a vnode
file at all: `read`, `ioctl`, `poll`, `mmap` and `close` go to
`foo_fileops` with `fp->f_data` — the per-open object.  The cdevsw
only opens.

### Mount point names under chroot

The name a mount records in `f_mntonname` is the caller's root
directory path followed by the path it passed (`set_statvfs_info`,
`vfs_subr.c`), and statvfs(2) strips that prefix again for a chrooted
reader (`dostatvfs`, `vfs_syscalls.c`).  `chroot("/")` sets a root
directory like any other chroot, and its path is "/": it counts as an
empty prefix, since otherwise "/" + "/mnt" would be stored as "//mnt",
a name no lookup by path finds.  `tests/kernel/t_umount`
(`chroot_root`) checks it.

## Linux

### file, inode, file_operations

`struct file` has `f_op` (the `file_operations`), `private_data` (the
driver's per-open object), `f_inode`, `f_mapping` (the
`address_space` — see [Memory and DMA](Memory-and-DMA#taking-mappings-back)),
`f_pos`, `f_flags` (`O_*`), `f_mode` (`FMODE_READ`, `FMODE_WRITE`...).
`struct inode` is the object — for a device node, `i_rdev` holds the
device number and `iminor(inode)` its minor.

`file_operations` is per *driver*: `open(inode, file)`,
`release(inode, file)` (when the last reference to the open file
goes), `read(file, char __user *, size_t, loff_t *)`, `write`,
`unlocked_ioctl(file, cmd, arg)` (the argument is a *user* pointer —
the driver copies in and out itself), `poll(file, poll_table *)`,
`mmap(file, vma)`, `llseek`, `fop_flags` (e.g.
`FOP_UNSIGNED_OFFSET`, which DRM requires for its large fake mmap
offsets).

So every Linux file is, in NetBSD terms, a cloned file: per-open state
in `private_data` is the norm.  An open method may even switch the
file to other operations — `replace_fops(file, new_fops)` — which is
how DRM routes all its minors through one stub to each driver's own
operations:

```
open("/dev/dri/card0")
  -> chrdev DRM_MAJOR: drm_stub_open(inode, file)
       minor = drm_minor_acquire(iminor(inode))
       replace_fops(file, minor->dev->driver->fops)
       file->f_op->open(inode, file)        /* drm_open: drm_file */
```

Descriptors: `get_unused_fd_flags(flags)` reserves a number,
`fd_install(fd, file)` publishes the file there (and is final:
there is no un-install), `put_unused_fd(fd)` gives a reservation back;
`fget(fd)`/`fdget(fd)` look one up.  `anon_inode_getfile()` makes a
file not backed by any node — dma-bufs and sync files are such files.

## The compat layer: Linux files on NetBSD

`struct file` in Linux code is renamed `struct linux_file`
(`<linux/file_netbsd.h>`), shaped as Linux's, with NetBSD fields at
the end (`f_bsdfile`, a `selinfo`, locks).  It is attached to a NetBSD
`file_t` as a cloned file: `f_ops` = `linux_fileops`, `f_data` = the
Linux file, and `linux_fileops` forwards — `fo_read` to `f_op->read`,
`fo_ioctl` to `f_op->unlocked_ioctl` (through the
[ioctl window](Linux-compatibility-layer), because NetBSD has already
copied the argument in), `fo_poll` to `f_op->poll`, `fo_close` to
dropping the reference, and the last reference runs `release`.

Two ways in (`drm2/linux/linux_file.c`):

- **Linux code creating files** (`anon_inode_getfd`, or
  `get_unused_fd_flags` + `fd_install`): reservation by
  `fd_allocfile`, publication by `fd_affix`.
- **Device nodes**: `register_chrdev(major, name, fops)` records a
  Linux character device; a NetBSD cdevsw whose `d_open` is
  `linux_chrdev_open(linux_major, dev, flags)` makes an inode for
  `dev` (so `iminor` is NetBSD's minor), a Linux file with the
  registered operations, runs their `open` — which may `replace_fops`
  — and installs the file with `fd_clone`.  A failed open does not
  run `release`, as in Linux.

DRM's whole cdevsw is now that (`drm2/drm/drm_cdevsw.c`): open is
`linux_chrdev_open(DRM_MAJOR, ...)` and every other `d_` method is
unused, because the descriptor is a cloned Linux file.  NetBSD minors
already match DRM's minor indices: `dri/cardN` is minor N,
`dri/renderD(N+128)` minor N+128 (`MAKEDEV`).

## 32-bit processes

A 64-bit kernel can run 32-bit programs (NetBSD's `COMPAT_NETBSD32`:
i386 binaries on amd64, 32-bit ARM on aarch64).  Their system calls
mean the same, but their data does not look the same:

- **Sizes.**  32-bit programs use the ILP32 model (`int`, `long` and
  pointers are 32 bits); 64-bit kernels use LP64 (`long` and pointers
  are 64 bits).  A structure with a pointer or a `long` in it has a
  different size and layout on each side.
- **Alignment.**  i386 aligns 64-bit integers to 4 bytes inside
  structures, amd64 to 8, so even a structure of plain integers can
  differ (`drm_ioc32.c` marks such structures `__packed` on x86).

So every interface that passes structures must translate.  NetBSD
does it in `sys/compat/netbsd32/`: 32-bit system call entry points
copy the 32-bit structures in, widen them and call the native code.
For `ioctl`, `netbsd32_ioctl()` converts the commands it knows and
hands the rest to the file unchanged, with the argument copied in by
the size the command encodes -- which, for a 32-bit program, is the
32-bit size.

Linux puts the knowledge with the driver instead: a 32-bit process's
ioctl goes to the file's **`compat_ioctl`**, which reads the 32-bit
layout and widens user pointers with `compat_ptr()`.  DRM's is
`drm_compat_ioctl` (`drm_ioc32.c`): it translates the core ioctls whose
layout differs and passes the rest to `drm_ioctl`.

The compat layer joins the two: the Linux file's `fo_ioctl` checks
whether the calling process is 32-bit (`PK_32`) and calls
`compat_ioctl` instead of `unlocked_ioctl`, through the same argument
window as native ioctls.  32-bit graphics programs -- Wine, older
games -- then work as on Linux.

## Waiting for a descriptor

A compositor waits on many descriptors at once: DRM (vblank and
page-flip events), input devices, client sockets, fences.

### select and poll (NetBSD)

`select(2)`/`poll(2)` call each file's `fo_poll(fp, events)`.  A file
that is not ready calls `selrecord(curlwp, &sc->sc_selinfo)` on a
`struct selinfo` it owns, and later, when it becomes ready,
`selnotify(&sc->sc_selinfo, events, hint)` wakes the recorded
waiters, who poll again.  The pattern is level-triggered and
stateless: every call re-asks every file.

`poll` takes at most `{OPEN_MAX}` descriptors (the soft
`RLIMIT_NOFILE`) for programs built for the strict rules
([Numbered ABI spaces](Numbered-ABI-spaces#stricter-rules-for-new-binaries-aibsd)).
`select` takes sets of `FD_SETSIZE` (1024) bits, and for programs
built for the strict rules `nfds` above that is `EINVAL`.  A program
that waits on more descriptors uses `poll` on a `pollfd` array, as
`routed` does, or `kqueue`, never larger sets of its own.

**A selinfo is `seldestroy()`ed before the memory holding it is freed
or reinitialised**: a waiting LWP keeps a record of it, and only
`seldestroy` takes that record away.  It does not wake the waiter,
so a driver whose device goes away calls `selnotify()` first, then
`seldestroy()` (as `wsevent_fini` does), and the waiter's poll returns
with an error at once.

**How select and poll sleep** (`sys_select.c`).  Each LWP uses a
**cluster** (`selcluster_t`: a lock, a sleep queue and a collision
counter): one per CPU, up to 64, the one of the CPU the call starts
on.  A `selinfo` has room for *one* named waiter (`sel_lwp`); a second
waiter only leaves a mark, its cluster's bit in `sel_collision`.
`selnotify()` wakes the named waiter alone, and for each marked
cluster *all* its sleepers, which look at their descriptors again.
Many threads polling one object therefore cost all of them.

The window between looking and sleeping is closed by a state in the
waiter, `l_selflag`: `SEL_SCANNING` while it polls its descriptors,
`SEL_BLOCKING` once it sleeps, and `SEL_RESET` when a notification
arrived.  Before it sleeps, the waiter takes its cluster's lock and
goes round again if the state was reset or the collision counter
(`sc_ncoll`) moved since the scan began, so a notification during the
scan is never lost, though the scan holds no lock across descriptors.
With the sysctl `kern.direct_select` (off by default) the notifier
fills in the result itself and the second scan is saved.

### kqueue (NetBSD)

A kqueue keeps **knotes** — registrations "tell me when descriptor 7
is readable" (`EVFILT_READ`), "writable" (`EVFILT_WRITE`), or other
filters (process exit, timers, file changes).  The file's
`fo_kqfilter(fp, kn)` sets `kn->kn_fop` to a `struct filterops`:
`f_attach`, `f_detach` (take the knote off the object's list),
`f_event(kn, hint)` (is the condition true?).  The object keeps a list
of knotes — usually its `selinfo`'s `sel_klist`
(`selrecord_knote`/`selremove_knote`) — and `KNOTE(list, hint)` (which
`selnotify` does first) calls every knote's `f_event`; true activates
the knote.  Two rules matter:

- `KNOTE` / `selnotify` must run under the lock that guards the knote
  list; filters run from there, with that lock held.
- When the process collects events (`kevent`), kqueue **re-checks**
  every level-triggered knote by calling `f_event(kn, 0)` again, in
  thread context.  A notification can therefore be an over-approximation
  — "something may have changed" — as long as the re-check is exact.

The knote's life, its locks and the scan are in
[Pipes, FIFOs and event notification](Pipes-FIFOs-and-event-notification#kqueue).

### epoll (Linux)

An epoll instance registers a callback on each wait queue the file's
`poll` method passes to `poll_wait`; a wakeup of that queue runs the
callback, which queues the file as possibly ready; `epoll_wait` calls
`poll` again to confirm.  Drivers only implement `poll` and wake their
wait queues; they know nothing of epoll.

### Linux poll methods on NetBSD

That last fact is what the compat layer builds on: everything needed
is in the poll method and the wait queues.

- `poll(2)`: `fo_poll` calls `f_op->poll(file, &pt)`; its `poll_wait`
  attaches the file's `selinfo` to the wait queue and records the
  thread; a wakeup of the queue (`wake_up_all`) `selnotify`s it.
- kqueue: attaching a knote runs `poll` once with a poll table marked
  "for kqueue", which attaches the `selinfo` without recording a
  thread; a wakeup activates the knote *without* calling `poll` —
  wakeups can come from interrupt context or with spin locks held
  (DRM sends events under its `event_lock`), and poll methods may take
  locks; `kevent`'s re-check calls `poll(file, NULL)` in thread
  context.  A per-file spin lock serializes notifications with knote
  attach and detach.

So Wayland compositors, which reach kqueue through epoll-shim, can wait
on `/dev/dri` descriptors although Linux's DRM was never written for
kqueue.

## Try it

```sh
ls -l /dev/dri          # majors and minors
fstat -p $(pgrep Xorg)  # descriptors of a process
```

Read `fd_clone` and `fd_dupopen` (`sys/kern/kern_descrip.c`), the
`EMOVEFD` case in `vn_open` (`sys/kern/vfs_vnops.c`) and `do_open`
(`sys/kern/vfs_syscalls.c`); then
`linux_chrdev_open` and the kqueue filter in `drm2/linux/linux_file.c`;
then 7.3's `drm_stub_open` (`drivers/gpu/drm/drm_drv.c`) and
`drm_open_helper` (`drm_file.c`).

## Further reading

open(2), select(2), poll(2), kqueue(2), file(9), devsw_attach(9),
select(9) (`selrecord`, `selnotify`), kfilter_register(9); `sys/kern/kern_descrip.c`,
`sys/kern/kern_event.c`, `sys/kern/sys_select.c`,
`sys/miscfs/specfs/spec_vnops.c`; Linux `Documentation/filesystems/vfs.rst`
(the `file_operations` reference); Marshall Kirk McKusick et al., *The
Design and Implementation of the FreeBSD Operating System* (descriptors
and kqueue — NetBSD's kqueue shares the design).
