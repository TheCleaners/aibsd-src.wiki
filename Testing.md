*Part E, chapter 4 (Building and testing) · previous: [Importing upstream projects](Importing-upstream-projects) · [contents](Home) · next: [System tests](System-tests)*

# Testing

aiBSD follows NetBSD's three layers:

1. **Compile coverage** — `build.sh` builds, including `ALL` kernels,
   for every port that enables the code.
2. **Unit tests** — ATF tests in `src/tests`, installed in `/usr/tests`,
   run with `kyua` on a system built with `MKKYUA=yes`, or with
   `atf-run` ([Running tests: kyua and atf-run](#running-tests-kyua-and-atf-run)).
   Kernel code is tested in a **rump
   kernel**: the real kernel sources, linked into a user process.
3. **System tests** — boot a freshly built image and run the installed
   test suite in it (what NetBSD's `anita` automates).

Beside them, kernel protocols whose correctness depends on the order
in which threads act are modelled and checked exhaustively for a few
threads ([Models of kernel protocols](Models-of-kernel-protocols)).

## Compile testing while code does not build yet

`sys/external/bsd/drm2/tools/probe` is a temporary, local-only aid
(listed in `.git/info/exclude`): it syntax-checks DRM source files with
the compile flags of a real configured kernel and ranks the first
error of each failing file.

```sh
cd sys/external/bsd/drm2
tools/probe $TOOLS $OBJ/drm-probe-kernel
tools/probe -l files.txt -o logs/ $TOOLS $OBJ/drm-probe-kernel
```

The kernel build directory comes from configuring GENERIC minus the
DRM drivers (recipe in the script's header), since `config(8)` fails on
driver lists not yet converted.  Read the *first-error* ranking, not
the total error count: a single unknown token in a header produces
hundreds of follow-on errors, and the total rises as files get further.
Delete the probe once DRM builds through the normal kernel build.

Also compile every compat-layer source after changing compat headers
(`tools/probe -l` with the `file` lines of `linux/files.drmkms_linux`):
header changes made for new code can break code that already worked.

## Cross-port kernel builds

Code that builds on amd64 can still break another port, and a full
build of each port takes long.  The quick check compiles only the
objects of interest, in a kernel build directory configured for that
port, with that port's tool directory:

In a kernel build directory, `HAVE_LLVM=yes` on the make command line
selects clang instead of GCC.  The pre-push run builds its test kernel this way
too, CTF included, besides the GCC kernel it boots
([System tests](System-tests#the-automated-run)).

```sh
# once per port: its tools (build.sh -m evbarm -a aarch64 ... tools)
$TOOLS_ARM64/bin/nbconfig -b $OBJ/compile/GENERIC64 -s $SRC/sys \
    $SRC/sys/arch/evbarm/conf/GENERIC64
cd $OBJ/compile/GENERIC64
$TOOLS_ARM64/bin/nbmake-evbarm foo.o bar.o
```

`config(1)` writes the Makefile with the port's flags, options and
include paths.  `nbmake-<machine>` runs make with the port's
cross-compiler.  Naming single objects builds just those and their
generated headers, which takes seconds.  The files must be part of
the configuration: a source file appears in the generated Makefile
only when the configuration selects its attribute or option (a compat
layer file needs a configuration with a driver that uses it), and
otherwise make has no rule for the object.  amd64, aarch64 and 32-bit
armv7 together cover most of the differences that matter:

- **Integer and pointer sizes.**  `long` and pointers are 32 bits on
  armv7, so shifts by 32 or more, `%lu` for a `size_t`, and structure
  sizes checked with `CTASSERT` all behave differently there.
- **What the port maps.**  `PMAP_MAP_POOLPAGE` gives the kernel
  address of any physical page only where the whole of RAM is mapped
  directly: amd64 (`PMAP_DIRECT_MAP`, `sys/arch/x86/include/pmap.h`)
  and aarch64 (`AARCH64_PA_TO_KVA`).  On 32-bit arm it covers only the
  directly mappable part of memory (`pmap_map_poolpage()` asserts it),
  and i386 has no direct map.  Code that maps arbitrary pages this way
  needs another path on those ports, and only a build there shows
  whether the macro is even defined.
- **Headers per port.**  `<machine/...>` differs, and a declaration
  that one port's headers pull in by accident is missing on another.
  On 32-bit Arm `<sys/cpu.h>` reaches `<arm/armreg.h>`, which includes
  `<sys/types.h>` for the `bool` and `uint32_t` its kernel-only inline
  functions use, so no include order is required there.

A kernel build directory belongs to the configuration it was made
from.  When files are removed from the tree, or a configuration file is
deleted, an old build directory still lists the old files and fails on
them.  Rerun `config` before trusting a failure from a build
directory that has not been reconfigured since the tree changed.

## Timeouts, process groups and timeout(1)

Test harnesses bound commands with timeout(1).  Without `-f`, timeout
makes itself a process group leader and signals that group when the
time is up.  POSIX.1-2024 requires the command itself to be signalled
in every case; the group is the way to reach further processes.  A
command that leaves the group -- a server that makes a process group or
a session of its own, as the X server does -- is not reached through
it.  aiBSD's timeout therefore also signals the command directly when
it is no longer in timeout's group (`send_signal`,
`usr.bin/timeout/timeout.c`); otherwise such a command runs on and
timeout never returns.  `tests/usr.bin/timeout` (`t_timeout`: `expires`,
`own_group`, with the helper `h_newpgrp`, with and without `-f`)
checks it.

## Running tests: kyua and atf-run

Two runners read the same installed tests.  **kyua** (kyua(1),
`external/bsd/kyua`, version 0.15.2 on lutok 0.7.1) is built with
`MKKYUA=yes`; the default is off, and the CI build turns it on.
**atf-run** with `atf-report` (and `atf-config`) is always built, and
is the runner of systems built without kyua.  Each test directory
holds a `Kyuafile` for kyua (written only with `MKKYUA=yes`) and an
`Atffile` for atf-run, both generated by `share/mk/bsd.test.mk` from
`TESTS_C`, `TESTS_CXX`, `TESTS_SH` and `TESTS_SUBDIRS`.  Tests that
drop privileges run as the `_tests` user, named in
`/etc/kyua/kyua.conf`.

```sh
cd /usr/tests/lib/libc
kyua -v parallelism=16 test       # 16 test programs at once
kyua report --verbose             # results of the last run
atf-run | atf-report              # one program at a time
```

atf-run runs one test program at a time; kyua runs as many as
`parallelism` says.  On 16 CPUs, `lib/libc`'s 4719 test cases take
70 s under kyua and 711 s under atf-run.

**Tests that must run alone.**  A test that changes the state of the
whole system, such as loading and unloading kernel modules or
counting the loaded ones, fails when another program changes that
state beside it.  Its Makefile marks it with kyua metadata, which
`bsd.test.mk` writes into the Kyuafile:

```make
TEST_METADATA+=			is_exclusive=true	# every program here
TEST_METADATA.t_swsensor+=	is_exclusive=true	# one program
```

kyua runs an exclusive program with nothing else beside it.  Marked
so: everything in `tests/modules`, `tests/dev/drm` and
`tests/usr.sbin/dtrace`; `t_swsensor` and `t_lua`, which load the
`swsensor` and `lua` modules; and `lib/libc`'s SysV message queue
tests (`t_msgctl`, `t_msgget`, `t_msgrcv`, `t_msgsnd`), which share
the kernel's one pool of messages: one test filling a queue makes
`msgsnd(2)` in another fail with `EAGAIN`.  atf-run ignores the
metadata, since it runs one program at a time anyway.
`share/mk/bsd.README` documents the variables.

**Writing tests that run beside others.**  A test written for
atf-run may rely on running alone without saying so.  Under kyua:

- **Keep files, sockets and IPC keys in the work directory.**  Each
  test case runs in a fresh work directory of its own; nothing else
  is private.  A fixed path under `/tmp`, a fixed rump server socket
  (`unix:///tmp/...`) or a fixed SysV key is shared with every other
  test that chose the same one, and a leftover of one case meets the
  next.  Use relative paths (`unix://sock`), and derive IPC keys from
  the work directory with ftok(3) on `"."`; a test that drops
  privileges computes its key before setuid(2).
- **Do not assume the work directory is closed to other users.**
  atf-run's work directory is mode 0700, so a lookup in it by another
  user fails with `EACCES` before anything else is checked; kyua's is
  not.  A test whose expected error came from that lookup
  (`t_revoke:revoke_perm` expected `EACCES` instead of revoke(2)'s
  documented `EPERM`) passes under one runner only.
- **A test may start as a session leader.**  kyua starts each test
  program in a session of its own, so its process group is orphaned,
  and POSIX has the kernel discard the job-control stop signals
  (`SIGTSTP`, `SIGTTIN`, `SIGTTOU`) sent to it.  A test of those
  signals puts its child in a process group of its own first
  (`setpgid(0, 0)`), which is not orphaned (see also
  [timeout(1)](#timeouts-process-groups-and-timeout1) on process
  groups).
- **Tolerate what other tests remove.**  A test that walks a shared
  directory tree (`t_stat:stat_dir` walks `/`, past the directories
  other tests make and remove under `/tmp`) skips a directory that is
  gone by the time it looks.
- **Bound the time explicitly.**  A `timeout` of 0 means "no limit" to
  atf-run but zero seconds to kyua 0.15, which stops the case at once;
  give a long case a real bound ([Backlog](Backlog#testing)).
- **Retry what a signal may interrupt.**  A signal already on its way
  when its timer was stopped can still interrupt a later waitpid(2);
  loop on `EINTR`.

**Slow machines: `timeout_factor`.**  Test cases' time limits are
written for real hardware.  On an emulated machine running several
programs at once a case can take longer than its limit and be reported
as broken with nothing wrong.  kyua's configuration variable
`timeout_factor` (kyua.conf(5); `kyua -v timeout_factor=4 test`)
multiplies the limits of test cases, of their cleanup routines and of
listing a program's cases; unset, the limits stand as written.  The
factor is a means for the machine, not a cure for a test whose limit is
too tight everywhere (next section).

**The runner's own signal handler must not allocate.**  kyua ends a
case that is over its time from a `SIGALRM` handler.  A handler that
takes timers out of a map, collects them in a vector or writes a log
line calls malloc(3); arriving while kyua itself is in malloc, it
damages the heap, and the rest of the run is lost much later.  The
handler only walks the map, which does not change while `SIGALRM` can
be delivered, and arms the next alarm; fired timers stay in the map
until their owner removes them
(`external/bsd/kyua/dist/utils/signals/timer.cpp`).  kyua's own tests
of the timers are built in `tests/usr.bin/kyua`.

A failure that appears only beside other tests is told apart from one
that fails alone by running the case again on its own: the CI run
does this for every failed case ([System tests](System-tests#the-automated-run)).

## Tests must not assume a fast machine

A test that passes on a fast machine and fails on a slow or loaded one
(emulated, sharing the CPUs with other tests) almost always assumed a
speed.  The rules:

- **A time limit that only bounds a hang is not tight.**  If the
  expected event normally comes, the limit costs nothing where it does
  and only decides how long a hang takes to be noticed: a ping that is
  to be answered gets 30 seconds, a case a minute.  Short limits belong
  only where the test expects *no* event (a ping that must stay
  unanswered).
- **Lifetimes the test has to beat scale with the measured setup.**  A
  test that must look at an object before it expires (an ARP or ND
  entry, an IPv6 address lifetime, a NAT mapping, an SA) and runs many
  commands to set it up measures how long the setup took and chooses
  the lifetime from that: `scaled_time start min max` in
  `tests/net/net_common.sh` returns twice the seconds since `start`,
  within `[min, max]`.  On a fast machine the minimum, the value the
  test had before, is used.  Where nothing in the test depends on the
  lifetime's length, make it long (state timeouts of an hour).
- **Retry only when the time really was over.**  A test of "nothing
  happens before T" (no rekeying before `rekey_after_time`) that a slow
  machine needed longer than T for is no failure: then, and only then,
  it tries again with twice T, up to a cap.  An event before T is still
  an error (`wg_rekey` in `tests/net/if_wg/t_misc.sh`).
- **Keep reading until the condition holds.**  "Read until there is
  nothing, then wait for the condition" assumes the data has arrived;
  on a slow machine there can be nothing to read yet while the sender
  still holds the rest.  Loop on reading until the condition itself is
  reported (`EVFILT_EMPTY` in `tests/kernel/kqueue/t_empty.c`).
- **Wait for a state, never sleep for a time**
  ([stress tests](#writing-stress-tests)).
- **Act only when the other side says it is ready.**  A child that
  must be watching for an event before the parent causes it tells the
  parent so.  A signal that arrives after the child has set it to be
  ignored but before its kqueue watches for it is discarded, and the
  child then waits until the time limit; `tests/kernel/kqueue/t_sig.c`
  has the child write a byte to a pipe once `kevent()` has registered
  the filter, and the parent reads that byte before it sends the
  signal.  On a fast machine the order usually comes out right by
  itself, which is why the handshake is needed.

**Check a fix by making the machine slow.**  Delaying every command
(every rump client call, or a `sleep` before the step at risk) by a few
seconds reproduces the slow machine on a fast one: the old test has to
fail at the step seen on slow machines, the new one has to pass.  A
loop of several hundred runs under load before and after gives the
rate.

## Unit tests in a rump kernel

Pattern (modelled on `tests/dev/usb/t_hid`):

- A **private rump library** built from the kernel sources under test
  (`tests/dev/drm/liblinux/Makefile`: `LIBISPRIVATE=yes`, `.PATH` to
  the sources, `.include "${RUMPTOP}/Makefile.rump"`).  Add a source
  file here when it gets tests.
- An **ATF C program** linked with `-Wl,--whole-archive` against it and
  `${LIBRUMPBASE}`.  It calls `rump_init()` and `rump_schedule()`, then
  the kernel functions under their rump names: rump prefixes kernel
  symbols with `rumpns_`, so the test maps them first:

  ```c
  #define linux_rb_insert_color rumpns_linux_rb_insert_color
  #include <linux/rbtree.h>
  ```

  Inline functions and macros from kernel headers then work in the
  test as is.
- Register the test: `TESTS_SUBDIRS` in the parent Makefile, the
  program and directory in `distrib/sets/lists/tests/mi`, the `.debug`
  file in `debug/mi`, the directories in `etc/mtree/NetBSD.dist.tests`.

**Kernel headers stay in the kernel.**  Most compat headers include
kernel-only headers (`<lib/libkern/libkern.h>`, ...), so ATF code
cannot include them.  Put the test logic in the private rump library
instead: a kernel-side file (`tests/dev/drm/liblinux/*_test.c`) with
one function per test case returning `NULL` on success or a failure
message, listed in `liblinux/drm_linux_tests.h`, which declares them
under their plain names in the kernel and their `rumpns_` names for
the ATF side.  The ATF program then only calls them and reports, as in
`t_linux_xarray`.  (`t_linux_rbtree` includes its few self-contained
headers directly; new tests should use the kernel-side pattern.)

`tests/dev/drm/t_linux_rbtree` checks the red-black tree, augmented
tree and interval tree code with randomized operations, verifying the
red-black invariants, parent links, ordering, iterators, cached
subtree maxima and leftmost nodes after every step, and comparing
interval queries against brute force.

## A rump kernel on the build host

Rump kernels are portable: NetBSD's kernel code runs in an ordinary
process of another OS, on top of `librumpuser` (threads, memory,
clocks from the host).  For the compat layer this is the fastest loop
there is: the drm2 tests run on a Linux build host in about 0.3 s, in
plain processes, with gdb and AddressSanitizer available.

- **Building.**  The old `buildrump.sh` tool (rumpkernel project, last
  changed 2017) still works with current sources given a few make
  variables: `NOGCCERROR=yes` (newer host compilers warn about code the
  tree has not been cleaned up for), and empty `SHLIB_LDSTARTFILE`,
  `SHLIB_LDENDFILE` and `DPLIBC` (NetBSD's makefiles otherwise expect
  NetBSD's C startup files and libc in the staging area).  Its third
  stage (`librumpclient`, for remote system calls) fails on
  `sys/endian.h`; it is not needed — `librump` and `librumpuser` are.
- **Our tests.**  The `rumpmake` wrapper it produces builds the private
  test library (`tests/dev/drm/liblinux`) with the host compiler; a
  small host program calls `rump_init()`, then each test function
  (`rumpns_drm_linux_test_*`) in a child process of its own, as ATF
  does, so a crash fails one test only.  On Linux, include
  `<sys/types.h>` and `<stdint.h>` before `<rump/rump.h>`.
- **AddressSanitizer** on the host program intercepts `malloc`, which
  rump's kernel allocator ends up in, and so watches kernel memory.  It
  found a heap overflow in every `rump_init()` within a minute.
- `RUMP_SANITIZE=address` (or `thread`) in `sys/rump/Makefile.rump`
  builds the rump components themselves with the host's sanitizer.
  The tools for a kernel that runs on its own (ddb, dumps, the kernel
  sanitizers) are in [Debugging the kernel](Debugging-the-kernel).
- It complements, not replaces, the NetBSD runs: it is a host NetBSD
  never targets, so it finds different problems — and misses some.

## The dev VM

The second fast loop runs the tests on NetBSD itself without building
an image each time.  A persistent VM runs an image built from the
tree once (a variant of the test image whose test list is empty, so it
stays up), with sshd and a root key.  A script then rebuilds just the
test programs, copies them in and runs them with `kyua test` (on an
image built with `MKKYUA=yes`) or `atf-run | atf-report`, or single
cases directly (`./t_prog case`):
about two seconds per cycle.  Reinstall the image only after changes
outside the tests (libc, the rump libraries).

Image-build details: the extra-files mechanism of the image build
cannot create directories (ship files under `/etc` and move them from
`rc.local`); images built one after another reuse the work directory,
so give every image variant the same file list and vary only the
contents; and after a reinstall the DHCP server keeps the old lease
too — take the newest one for the VM's MAC address.

On real machines, when a test may hang or reset the machine, run a
kernel with the [network console](Console-and-display#the-network-console-output-that-survives-a-hang)
and a receiver on another host: the last lines arrive however the
machine dies, which log copies from user space do not promise.

### Device tests

Not everything can run in a rump kernel: a DRM driver needs the real
kernel's file, mmap and module machinery.  `tests/dev/drm/t_vgem`
tests a DRM device from user space on the running kernel (vgem, which
needs no hardware): buffer mapping and export, implicit fences seen
through `poll(2)`, PRIME sharing with another DRM device, and the
dma-buf and sync file ioctls (CPU-access brackets that wait for a
fence, fences exported to and imported from sync files, merging).
`tests/dev/drm/t_vkms` does the same for a display (vkms): a mode set
and vblanks at the refresh rate, page-flip events, and an atomic
commit through the writeback connector whose captured frame must equal
the scanned-out one pixel for pixel — an end-to-end check of mode
setting, composition and fences with no GPU.

Such tests skip when the device is absent (no module loaded), so a
machine without it doesn't report a failure.  A skip is silent,
though: on a test image meant to have the device, a broken driver
would look like a missing one.  So a test image that builds the
devices in (`pseudo-device vgem`, `pseudo-device vkms`: the CI image
has no modules) sets the ATF configuration variable
`drm_devices_required`, and the tests then fail instead of skipping:

    kyua -v test_suites.NetBSD.drm_devices_required=yes test
    atf-run -v drm_devices_required=yes

The same reasoning covers modules.  An image built with `MKKMOD=no`
and its drivers compiled in never loads a module, so nothing that
breaks module files or the loader (a tool that rewrites `.kmod`s, the
module build's flags, `modinfo` and dependencies) can fail its tests.
Two checks close that gap: a build-time check over every `.kmod`
that no defined symbol lives in a relocation, symbol-table or
string-table section, and a test on an image with modules that loads a
few real ones (the DTrace set, a GPU driver) and checks they work.

The tests build against the DRM uapi
headers in `dist/include/uapi` (with `-D__user=` and two stand-in
Linux headers in `tests/dev/drm/uapi`), not libdrm.

### Every failed attach, once (planned, aiBSD)

A driver's failed-attach paths are its least-run code: each runs only
when one particular acquisition fails.  With the per-device resource
ledger (core change 97) and fault injection at its acquisition
wrappers (core change 98), a campaign drives each of them
mechanically:

1. For one device, fail its N-th resource acquisition during attach,
   for N = 1, 2, ... until attach succeeds.
2. After each failed attach, the device's ledger must be empty:
   nothing leaked.
3. A plain attach must then succeed.

Recovery that reuses a program's existing error paths is only as good
as those paths, and they are the least-run code, so a fault-injection
campaign that drives each of them is what makes them trustworthy
(Bhat, van der Kouwe, Bos and Giuffrida, DSN 2021, "FIRestarter").
Rollback machinery (transactional memory, undo logs) does not carry
over to drivers, whose state includes DMA and the device's own; for
them restart takes its place: release through the ledger, attach
again ([Roadmap H1](Roadmap#phase-3--developer-platform-and-buses)).

### RAM through uncached mappings

`tests/modules/t_uncached` loads the `uncached_tester` module and
runs one case per way of mapping a fresh page uncached:
`pmap_kenter_pa` and `pmap_enter`, each non-cacheable and
write-combining, and `pmap_page_protect` of a write-combining mapping.
Each case checks both directions, reported on its own: data written
through a cacheable view before the uncached mapping is read back
through it, and data written through the uncached mapping is read back
through the cacheable view after the mapping is removed, with stale
lines loaded in that view beforehand.  It needs root and skips when
the module cannot be loaded.  On an aarch64 board with the pmap's
clean disabled every case fails in both directions
([Memory and DMA](Memory-and-DMA#uncached-mappings-of-ram-aibsd)).
Under emulation the caches are coherent, so it cannot fail there.

### The module window

`tests/modules/t_modmap` checks what `module_map`, the address range
modules are loaded into, promises (`modmap_tester`):

- `stale_access`: memory allocated from `module_map`, written and
  freed, is read back with `kcopy`; the read must fail with `EFAULT`
  and leave nothing mapped, as a stale access to an unloaded module
  must;
- `window_reach`: all of `module_map` lies within direct-call reach of
  kernel text (+-128 MiB on aarch64, +-2 GiB on riscv64 and x86_64),
  so no load depends on where in the map it lands.

Each check fails on a variant built to break it: a tester that never
frees the memory reads the pattern back and reports it, and one that
checks `kernel_map` instead of `module_map` reports a reach far beyond
a call's; both variants were shown failing on an aarch64 board.

## Rump pitfalls

Things that are true of a rump kernel and not of the real one; each
can make a test fail or hang:

- **Two virtual CPUs by default**, set with `RUMP_NCPU` before
  `rump_init()` (the drm test programs ask for 8).  Virtual CPUs are
  only scheduling slots; more than the host has is fine.
- **No preemption.**  A thread keeps its virtual CPU until it blocks.
  Threads that spin (stress-test readers) starve the others — including
  the per-CPU cross-call threads that RCU grace periods, `pserialize`
  and even `kthread_create` wait for.  `preempt()`/`yield()` do not
  help: the scheduler hands the CPU straight back.  Sleep briefly
  (`kpause(..., 1, ...)`) every so often.
- **`kpreempt_disabled()` always returns true**; test
  `curlwp->l_nopreempt` instead (what `kpreempt_disable()` counts on
  every kernel).
- **Spin mutexes are host mutexes**, so held spin mutexes are not
  counted; use `kpreempt_disable()` to create atomic context in a test.
- **`curlwp` may be cached.**  The `__thread` flavour of rump's
  `curlwp` is `__attribute__((const))`, so the compiler may reuse an
  earlier value within a function.  Harmless in a real kernel (a
  thread's lwp never changes); wrong in a test that switches lwps with
  `rump_lwproc_rfork()`/`rump_lwproc_switch()`.  Ask
  `rump_lwproc_curlwp()` instead.
- **`_RUMPKERNEL` is not always defined.**  `sys/rump/Makefile.rump`
  defines it only where the rump kernel has its own ABI: on i386 and
  x86_64 (`_RUMP_NATIVEABI=yes`) rump components are compiled with the
  NetBSD kernel's ABI and without `-D_RUMPKERNEL`.  Code built there
  sees `_HARDKERNEL` rather than `_SOFTKERNEL` (`<sys/param.h>` derives
  them from `_KERNEL` and `_RUMPKERNEL`), and with it the hard kernel's
  inlines, such as the spin-lock functions of `<x86/lock.h>`.  A
  private test library whose sources branch on `_RUMPKERNEL` must
  define it itself (`tests/dev/drm/liblinux/Makefile` adds
  `CPPFLAGS+= -D_RUMPKERNEL`), or on x86 it gets the hard kernel's
  branch, typically a link failure on a function rump lacks.
- **No physical pages.**  A rump kernel has no `uvm_pglistalloc`, and
  its kmem is the host's `malloc`, whose alignment says nothing about
  where a buffer came from.  The compat `kmalloc` above a page
  therefore always takes kmem memory behind a size header there
  (`linux_slab.c`'s `_RUMPKERNEL` branch), and `linux_kmalloc_is_run`
  is false: tests exercise the fallback path, never the page runs
  ([Memory and DMA](Memory-and-DMA#runs-above-a-page)).
- **Not the kernel's locks or timers.**  A rump kernel has its own lock
  implementation on host mutexes (`sys/rump/librump/rumpkern/locks.c`),
  no soft clock interrupt per CPU (its clock and soft interrupts are
  ordinary threads), no heartbeat, and a sleep there does not wait on
  the kernel's callout wheel.  So the faults that come from how the
  real kernel runs callouts -- a callout function blocked on a mutex
  stalling its CPU's timers, a lock holder waiting for its own sleep
  timeout ([Execution contexts and deferred work](Execution-contexts-and-deferred-work#one-soft-interrupt-runs-all-of-a-cpus-callouts))
  -- cannot show in rump, and neither can affinity
  (`lwp_setaffinity()` returns `EOPNOTSUPP`).  For locking code, a
  module test on a booted kernel (`tests/modules`, with a tester
  module running the same test bodies as the rump test) is required
  evidence; the rump run is the fast first check, not the proof.
- **Every call on a rump descriptor must go to the rump kernel.**  A
  test that maps the system calls to their rump names with macros
  (`#define accept rump_sys_accept`, as in
  `tests/net/net/t_socket_afinet.c`) has to map every call it makes on
  a rump descriptor.  One left out goes to the host's kernel with the
  same number, which names another object there or none: the call
  fails, or works on the host's object and tests the host.  rumphijack, which the shell-script tests use, decides by the
  descriptor itself: it hands out rump descriptors above an offset
  (`FD_SETSIZE/2` by default, `lib/librumphijack/hijack.c`), so a call
  on one reaches the rump kernel whatever the program calls.
- **The calling host thread runs on an implicit lwp**, which
  `rump_lwproc_curlwp()` reports as NULL and which cannot be switched
  back to; run tests that create processes in a kthread.

### Inherited tests: what they assume

- The network tests' httpd does reverse lookups, which rumphijack
  sends into the rump network: it is started with `-n`.
- carp's IPv6 hand-over takes 3 × advbase + advskew/256 seconds plus
  duplicate address detection: the test waits by the clock.
- ptrace: `PT_ATTACH` only posts the stop; `PT_CONTINUE` gives `EBUSY`
  until the child has stopped and the stop has been collected.
- A test of a reclaim hook: the page daemon asks the reclaim hooks only
  for what its own scan and the buffer-cache drain did not give
  (`uvm_pdaemon.c`: after `buf_drain`, `uvm_reclaim_run` for `freetarg`
  minus what is free).  The test must keep taking what the daemon frees
  until its own hoard is all that is left; with much cached file data a
  single hoard and wait never reaches the hook
  (`tests/modules/reclaim_tester`).
- ftp under rumphijack crashes if its timeout longjmps out of a rump
  client call (a waiter left behind) -- a symptom of the longjmp, not
  a cause in ftp.

## Writing stress tests

- **Make bugs visible.**  Test objects carry a liveness magic cleared
  on release, and a global count of live objects must be zero at the
  end: a reader holding a released object, or a leaked or doubly
  dropped reference, then fails the test instead of passing by luck.
- **Test deferred frees by parking, not freeing.**  When a test checks
  that a deferred free waits for its readers, the deferred "free" only
  marks the object dead and parks it; the real free comes at the end,
  after a barrier.  A callback run too early then shows as a reader
  seeing a dead object, a clean failure, instead of as memory
  corruption that may or may not crash.  Each such check is broken on
  purpose, once in the tester (free at once) and once in the kernel
  (batches run without their grace period, through a `DIAGNOSTIC`-only
  hook), and the test requires both to be caught
  (`tests/modules/t_pszdefer`).
- **Drive an API from every calling context it documents.**  A stress
  test of an interface that may be called from several contexts calls
  it from each of them, counts the calls per context, and fails a run
  that missed one: a context the scheduling never reached is not
  tested, however long the run (`psz_tester` defers from thread
  context, from inside a read section and from a softint, and reports
  `ctx=thread/section/softint`).
- **A sysctl handler that runs for seconds drops the sysctl tree
  lock.**  A sysctl write holds the tree lock as writer, so a long
  handler stalls every sysctl on the system.  It releases the lock
  around the long part with `sysctl_unlock()` and takes it back with
  `sysctl_relock()`, as the buffer cache's sysctl in `vfs_bio.c` does,
  and refuses a second run while one is going (`EBUSY`).
- **Wait for a state, never sleep for a time.**  A test that needs
  another thread to be at a certain point waits until it is there,
  not for a time that usually suffices: sleeps end at their time now,
  not at the next tick, so a "short sleep" may be no wait at all under
  load.  `t_poll` closes the polled descriptor only once the polling
  LWP is asleep with wait message `poll`, read through `KERN_LWP`
  (`l_stat`, `l_wmesg`), with a cap of a few seconds.
- **Make sure the threads overlap.**  A writer that finishes in 13 ms
  while readers sleep a 10 ms tick tests little; let writers run until
  every reader has done a minimum number of passes (with a cap).
- **Swap needs real memory pressure.**  To test that pages go to swap
  and come back, a test module can hold free pages
  (`uvm_pagealloc()` in a loop, pausing when it fails) until the page
  daemon has paged out the object under test -- checked by the object's
  pages no longer being resident -- then free them all.  Deactivating
  the object's pages first (`pgo_put(..., PGO_DEACTIVATE)`) makes them
  the first candidates.  The VM needs swap (`swapctl -a` on a file).
- **Kernel code that rump cannot run** (pmap, page tables): a test
  kernel module exposing sysctl nodes, driven by an ATF program that
  loads it (`tests/modules/x86_pte_tester` + `t_x86_pte`, and
  `cacheattr_tester` + `t_cacheattr`).  Repeat loops in the VM run
  detached (`nohup sh loop.sh > log &`) and are checked afterwards
  *together with `uptime`*: a panic reboots the VM, and a loop driven
  over SSH then just hangs.  `vmstat -e` counters show progress.
- **Run them on both systems.**  Rump on Linux and NetBSD differ in
  timing and clock granularity; a race can pass hundreds of runs on
  one and fail a few times in a thousand on the other.
- **Run them hundreds of times.**  A bug that fails one run in 75 is
  invisible to a single run.
- **Fork per test** in host harnesses, and give hanging runs a timeout;
  attach gdb to a hung run and look at every thread.
- **A ring with a generation counter: a record belongs to the
  generation in which it starts.**  The writer bumps the generation
  when it wraps, which can be in the middle of a record; a reader that
  takes the generation at the record's end takes the new one, sees
  records twice, and takes a stale position for a valid one once the
  writer has passed it.  rump's shared-memory Ethernet bus computes a
  packet's generation from where it starts (`shmif_pktgen()`), and
  `tests/net/if_shmif/t_ring.c` runs the ring's functions against a
  slow reader, the case that shows it.
- **Addresses are not unique keys** for objects whose memory can be
  reused while the key is still registered; races that delete and
  create in a loop find it
  ([the vnode cache case](VFS-vnodes-and-namei#keys-of-the-vnode-cache)).

## Host-side harnesses

For pure algorithms, a quicker loop is compiling the kernel sources on
the build host with tiny stand-ins for the few NetBSD headers they
include, under AddressSanitizer and UBSan.
A harness kept outside the tree does this for `linux_rbtree.c`
(candidate to move into the tree).  It is not a substitute for the rump test, which
runs in the real kernel environment, but it gives results in seconds.

Gotcha: put only the headers under test on the host include path —
the host's libc includes `<linux/limits.h>` and would pick up the
compat version.

## Header tests

`tests/include` checks the headers themselves: `names/` compiles every
name POSIX.1-2024 and C23 assign to each header, in each strict mode,
and checks that extensions stay hidden, from lists a generator turns
into test sources.  Each name carries the standard's option codes, and
it is required in a mode only when every option group is met: `XSI` in
the X/Open mode, any other option when its `<unistd.h>` macro is 0 or
greater (0: the names are present, support is decided at run time).
`names.exceptions` lists the deliberate omissions, each with a status
(allowed, out or open) and a reason, and the generator fails on a line
that no longer matches a name, so the list cannot go stale.  Other
tests compare a structure's layout across feature-test modes, or check
single names both ways (`t_posix2024_visible`).  How they work is in
[Headers and the standards modes](Headers-and-standards-modes#the-header-name-tests).

## What each kind of test finds

Different techniques catch different classes of bug; a compat API is
covered when each class has a test that could see it.

- **Reimplementing against the Linux semantics** (reading Linux's
  documentation and callers, not the old code) finds wrong contracts:
  an inverted predicate (`str_has_prefix`), an interval query that
  misses intervals starting before the range, an off-by-one at an
  inclusive maximum or a wrap past `ULONG_MAX` (`xa_find_after`), a
  replaced entry removing the new node instead of the old
  (`xa_store`), 64-bit identifiers truncated to 32 bits.
- **Locking contracts** — which lock a caller already holds — show up
  as recursion on a spin mutex (`xa_load` under `xa_lock`, as
  `drm_minor_acquire` does) or as a callback asserting a lock it runs
  without (fence-array callbacks run under the member's lock, not the
  array's).  `LOCKDEBUG` kernels and assertions on every lock
  assumption make these fail at once rather than deadlock later; the
  automated run's kernel has the assertions but not `LOCKDEBUG`
  ([System tests](System-tests#the-automated-run)).
- **Randomized comparison with a simple model** (operations on the
  real structure and on an obviously-correct one, then compare) finds
  invariant violations: an augmented red-black tree whose cached value
  goes stale on erase.
- **Postcondition checks** — memory returned zeroed, inside the DMA
  mask, mapped where claimed — find arithmetic and plumbing errors,
  such as a host macro silently changed by a compat redefinition
  (see [`PAGE_MASK`](Memory-and-DMA#dma)).
- **Stress loops run hundreds of times** find races that one run never
  shows: references dropped twice, use after free (in rump itself:
  `kthread_join()` reading a freed lwp), counters updated under two
  different locks.  With AddressSanitizer, also plain memory errors
  (a heap overflow in `librumpuser`).
- **The same test on another kernel** (rump on Linux, then NetBSD)
  changes timing and clock granularity: a one-tick timeout that reports
  time left, a pointer published after it is announced, a wakeup of a
  task that already exited.
- **Kernel stress loops** for pmap work find hardware-coherence bugs:
  stale TLB entries after page-table changes (see
  [Page tables, TLBs and memory types](Page-tables-TLBs-and-memory-types#pitfall-stale-translations-of-page-tables)).
- **The same test bodies in a booted kernel** (a tester module beside
  the rump test) find faults of the real lock and timer machinery that
  rump replaces: a callout's soft interrupt waiting for a lock, CPU
  affinity, the interrupt level.
- **Loading the real modules** (a test module that depends on
  `drmkms_linux`) checks module linkage — link sets, unresolved
  symbols — which no compile test sees.

## System tests

Booting built kernels in VMs and on real machines, consoles for
evidence, and checking that the image matches the tree are in
[System tests](System-tests).

Build the test programs in their object directories (`nbmake obj`
first): built in place, their `.o`, `.d`, `.depend` and binaries land
next to the Makefiles and are easily committed by accident.

## Still to set up

- Cross-port compile coverage: amd64 and i386 GENERIC and ALL, evbarm
  GENERIC and GENERIC64.
- Rump tests for wait queues and `ww_mutex`.
- Moving the host harness for rump into the tree.
- A device protocol monitor in `DIAGNOSTIC` kernels: datasheet rules
  per driver, checked in its register write wrappers
  ([Backlog](Backlog#testing)).
- Sanitizer and schedule-perturbation kernels on the dev VM: KCSAN
  and KASAN kernels running the stress testers and the kernel test
  directories, then watchpoints aimed at pairs of accesses found by
  profiling the tests, then seeded, replayable schedule perturbation
  inside the kernel ([Roadmap Q2](Roadmap#phase-4--depth), stage 2).
  The amd64 GCC kernel with KCSAN boots and reports cross-CPU pairs;
  the KASAN kernel is still to be tried.
