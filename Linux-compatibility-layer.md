*Part D, chapter 1 (Linux drivers on aiBSD) · previous: [Name and address lookup](Name-and-address-lookup) · [contents](Home) · next: [The DRM integration](DRM-integration)*

# The Linux compatibility layer

Linux DRM code is compiled unmodified against an emulation of the
Linux kernel API built from NetBSD kernel facilities.  The emulation
lives in:

- `sys/external/bsd/common/include/linux/` — generic headers shared
  with other Linux-derived code (`kernel.h`, `list.h`, `slab.h`, ...)
- `sys/external/bsd/drm2/include/linux/`, `include/asm/`, ... — the
  rest of the headers
- `sys/external/bsd/drm2/linux/linux_*.c` — out-of-line
  implementations, built as `drmkms_linux` (`files.drmkms_linux`,
  `sys/modules/drmkms_linux`)

## How it fits together

**Include order.**  Overrides come first, then upstream:
`drm2/include`, `drm2/include/drm`, `common/include`, then
`dist/include`, `dist/include/drm`, `dist/include/uapi`.  A compat
header therefore shadows any same-named upstream header.

**Symbol renaming.**  Out-of-line functions are renamed with a macro
so they cannot collide with NetBSD kernel symbols:

```c
#define	init_waitqueue_head	linux_init_waitqueue_head
void	init_waitqueue_head(wait_queue_head_t *);
```

**Transitive includes.**  Linux headers include a lot indirectly, and
upstream code silently relies on it: `drm_atomic.h` never includes
`<linux/completion.h>`; it arrives via `<linux/i2c.h>` →
`<linux/device.h>` → `<linux/pm.h>`.  When an upstream header fails on
a type it never included, make the compat headers include what the
corresponding Linux header does (`pm.h`, `device.h`, `kernel.h`
have been extended this way), rather than patching upstream.

**Namespace clashes** with NetBSD headers:

- `ALIGN`: NetBSD's `<sys/param.h>` has a one-argument `ALIGN(p)`,
  Linux a two-argument `ALIGN(x, a)`.  `<linux/kernel.h>` undefines
  NetBSD's and defines Linux's.
- `struct rb_node`, `rb_left`, `rb_right`: defined by NetBSD's
  `<sys/rbtree.h>`.  See the red-black tree notes below.
- `RB_ROOT`: `<sys/tree.h>` has an unrelated function-like macro.
- `free`, `current`, `hz` vs `HZ` and similar: handle in the compat
  header that introduces the Linux meaning.

Prefer solutions that let **both** meanings work in the same file,
since glue and compat code use the NetBSD meaning next to Linux code:

| Clash | Solution |
|---|---|
| `mutex_init`, `mutex_destroy` (Linux: `struct mutex *`; NetBSD: `kmutex_t *`, type, IPL) | C11 `_Generic` on the argument type; parenthesized names `(mutex_init)` reach the real NetBSD functions |
| `LIST_HEAD(name)` vs `<sys/queue.h>`'s `LIST_HEAD(name, type)` | variadic macro selecting by argument count |
| `RB_ROOT` (Linux: object-like) vs `<sys/tree.h>`'s `RB_ROOT(head)` | `<linux/rbtree.h>` includes `<sys/tree.h>` first, so its include guard prevents a later redefinition |
| `ALIGN(x, a)` vs `ALIGN(p)` | Linux's replaces NetBSD's in Linux code |
| `sprintf` (absent from the NetBSD kernel) | compat version with Linux's unbounded semantics |

**Config options.**  Linux code tests `CONFIG_*` with
`IS_ENABLED()`, `IS_BUILTIN()`, `IS_REACHABLE()`, `IS_MODULE()`.  The
compat versions follow Linux's semantics: 1 if the option is defined
as 1, else 0 — including undefined options — usable in both `#if` and
C expressions.  (The previous `#define IS_ENABLED(x) (x)` broke on
undefined options in C code, which is why NetBSD had to pass
`-DCONFIG_FOO=0` for so many options.)  Options defined as `0` still
mean off.

**Errors.**  Linux functions return negative errno; NetBSD positive.
Convert at the boundary (in glue), never inside upstream code.

## What Linux code takes for granted

- **Force-included headers.**  Kbuild passes `-include` for
  `compiler_types.h`, so Linux sources use `__must_check`,
  `__always_inline` and the like without including anything.  The
  drmkms build force-includes a compat `<linux/compiler_types.h>` the
  same way (`files.drmkms`, `modules/drmkms/Makefile.inc`, and the
  probe's flag list, which must be kept in sync by hand).
- **Long include chains.**  Linux headers include a great deal
  transitively (`device.h` reaches `string.h`, `bitmap.h`,
  `seq_file.h`, ...); ours are short.  When a Linux file uses something
  it never included, find the Linux header that would have brought it
  and include it from our version of that header, with a comment.
- **Which allocator owns a block.**  Linux code frees memory with the
  function matching the allocator Linux used, and across an API that
  is part of the contract: a buffer a Linux subsystem returns is freed
  with `kfree` because, on Linux, it came from `kmalloc`.  When the
  compat layer puts a NetBSD subsystem behind that API, its blocks come
  from another allocator (`malloc(9)`, `kmem(9)`, a pool), and the
  compat `kfree` cannot free them: it reads a size header `kmalloc`
  put in front of the block.  Whoever crosses the boundary translates
  ownership: copy the result into `kmalloc` memory and free the
  original (the ACPI results below), or give the caller a matching
  free function.  The failure is a `kmem_free` size mismatch or
  corrupted memory far from the cause.
- **Teardown tolerates half-initialised state.**  Linux drivers often
  have one teardown path, not one per failure point: when
  `amdgpu_driver_load_kms` fails anywhere in `amdgpu_device_init`, it
  calls `amdgpu_driver_unload_kms`, which runs every `*_fini` --
  including `amdgpu_acpi_fini`, whose `unregister_acpi_notifier` gets a
  block that `amdgpu_acpi_init` never registered.  This works on Linux
  because its undo functions accept what was never done: `kfree(NULL)`,
  `iounmap(NULL)`, `cancel_work_sync` on idle work, and
  `blocking_notifier_chain_unregister` of an absent block, which returns
  `-ENOENT`.  A compat function that asserts the opposite turns every
  failed attach into a panic in the cleanup, hiding the original error.
  So compat undo functions search before they remove and treat "not
  there" as a result, not an error (`unregister_acpi_notifier` in
  `linux_acpi.c` walks the chain and returns `-ENOENT`).  The same
  holds for the order of teardown: an `_fini` may run before its
  `_init` ever ran, so a NULL pointer or a zeroed structure must mean
  "nothing to undo".

## Reading GPL sources

Compat code must not be derived from GPL Linux code, so its behaviour
is learned from documentation: `Documentation/`, header comments and
the kernel-doc comments in `.c` files.  To keep that boundary
mechanical, suspected GPL source is never read directly but through a
filter that prints only its comments (optionally only those outside
function bodies, which tend to narrate the implementation, plus the
one declaration line each comment documents), never code.  Check the
SPDX tag first: MIT and dual-licensed files (most of DRM) and
BSD-licensed code may be read normally.

The GNU toolchain is the other side of the same boundary.  GCC,
binutils and gdb are read and changed directly for work that stays
GPL: their import, the glue around them, fixes offered upstream.
BSD-licensed code (libc, the C startup files, the dynamic linker,
libunwind) stays independent of them and is not derived from them
([Plan Toolchain and C library](Plan-Toolchain-and-C-library#gpl-components)).

## Prior art: FreeBSD's LinuxKPI

FreeBSD solves the same problem in `sys/compat/linuxkpi`, under
BSD-2-Clause (a few files MIT or dual-licensed).  Unlike Linux's own
sources, it may be reused: check it before designing any non-trivial
piece, and port it where that is simpler than writing our own, keeping
its copyright notices and adapting to NetBSD (UVM is not FreeBSD's VM).
Simple shims are written directly.

The file layer follows its model: Linux code's `struct file` is
renamed to a Linux-shaped `struct linux_file` (`f_op`, `private_data`,
...), which a native file points to through an operations table that
forwards to `f_op`.

## Finding what is missing

While DRM does not build, `tools/probe` (local-only, see
[Testing](Testing)) compiles each DRM source file with the real
kernel flags, syntax only, and ranks the *first* error of each failing
file.  First errors matter most: one unknown token inside a struct in
a header breaks everything after it, so raw error counts mislead.
Work from the top of that ranking.

Once the first errors are mostly big topics, switch views: collect
*every* "implicit declaration", "undeclared" and "No such file" across
all logs and rank those.  Small names (`str_yes_no`, `MINORBITS`,
`readl`, ...) cluster, and a batch of them unblocks several files at
once — one such batch took the probe from 57 to 68 of 81.

Checklist for each gap:

1. **Does it already exist?**  Grep the compat headers first: twice the
   "missing" name was defined, just in a header the file does not
   reach (`string_helpers.h` had the `str_*` helpers; `bitmap.h` had
   `bitmap_set`).
2. **Reach it the way Linux does.**  Linux headers include each other
   in known chains (`fs.h` → `kdev_t.h`, `of.h` → `property.h`,
   `vga_switcheroo.h` → `fb.h`, `seq_file.h` → `string_helpers.h` →
   `string_choices.h`).  Copy the chain — the include lines, not the
   GPL code — instead of adding the include to the `.c` file, which is
   pristine anyway.
3. **Is it a CONFIG question?**  A header that stubs a function when
   `CONFIG_X` is unset clashes with the `.c` file that defines it.
   If that file is built, `CONFIG_X` belongs in the three flag lists
   (`files.drmkms`, `sys/modules/drmkms/Makefile.inc`, the probe).
4. **Pick the stub kind** by the stub policy above, and say in the
   header why it is safe.
5. **Test** whatever has behaviour (not pure declarations).

## Design notes per API

### Init calls — `<linux/init.h>`, `linux_static_init.c`

Linux: `module_init(fn)` runs when a module loads (or, built in, at
the "device" initcall level); `core_initcall`, `subsys_initcall`, ...
run earlier levels; `module_exit(fn)` runs at unload.  Drivers and the
DRM core (`drm_core_init`) do their setup there.

Implementation: each macro adds an entry to the link set
`linux_initcalls`; a NetBSD module runs the set when it loads
(`LINUX_INITCALLS_RUN()`), by level then link order, each entry once,
and `LINUX_EXITCALLS_RUN()` at unload.

- **No filtering by module name.**  A loadable module's link set holds
  only its own entries; in a built-in kernel the first module to load
  runs everyone's, as Linux does.  Filtering by `KBUILD_MODNAME` would
  silently skip entries compiled under another module's flags (many
  attributes inherit `CPPFLAGS.drmkms`); designs whose failure mode
  is "nothing happens" are best avoided.
- **Exit pairing per translation unit**: `module_exit` runs only if its
  unit had no init, or all its inits succeeded.  A failed init cleans
  up after itself (Linux's rule), so its exit does not run.
- `KBUILD_MODNAME` labels messages; it is `-DKBUILD_MODNAME_ID=<name>`
  (a bare token: config(1) mangles quotes) turned into a string.
- `<linux/init.h>` includes `<sys/module.h>` first: NetBSD declares its
  own `module_init()` there.

### Files from character devices, and kqueue — `linux_file.c`

Linux: a character device is a major number with `file_operations`
(`register_chrdev`); opening a node creates a `struct file` and runs
`fops->open(inode, file)`, which may switch the file to other
operations (`replace_fops`: DRM's stub does, to the driver's).
NetBSD: a `cdevsw` whose `d_open` clones a descriptor (`fd_clone`).

Implementation: `register_chrdev` records the operations by Linux
major; `linux_chrdev_open(linux_major, dev, fflags)` is what a cdevsw's
`d_open` calls: inode for `dev` (so `iminor` is NetBSD's minor), Linux
file, `open`, `fd_clone`.  A failed open does not call `release`.

**kqueue.**  Linux has none; epoll is built on the poll method.  On
NetBSD, kqueue is how Wayland compositors wait (through epoll-shim), so
every Linux file with a poll method supports `EVFILT_READ` and
`EVFILT_WRITE`:

- Attaching runs `poll` once with a poll table marked `pt_kqueue`, so
  the file's `selinfo` is attached to the wait queues it uses (as for
  poll(2), but without registering the thread for select).
- A wakeup of any of those queues activates the knote (`NOTE_SUBMIT`),
  without calling `poll`: wakeups can come with spin locks held or from
  interrupt context, and poll methods may take other locks.
- When kqueue scans, it re-checks level-triggered knotes with hint 0
  in thread context; then the filter asks `poll(file, NULL)` for the
  real state.  A wakeup that finds nothing ready costs one check.
- Notifications and knote attach/detach are serialized by a per-file
  spin lock (`f_sellock`, IPL_VM), which `selnotify` requires.
- Limitation: a wait queue polled by several files notifies only the
  first (it carries one `selinfo`); `poll_wait` reports it.

### Wait queues — `<linux/wait.h>`, `linux_wait.c`

Linux: `wait_event*(wq, cond)` sleeps until a C expression becomes
true; wakers make it true, then call `wake_up*(wq)`.  NetBSD's 5.6 port
had none of this and rewrote every call site with explicit condvar
loops; this was the largest single category of local patches.

Implementation: a wait queue is a spin lock (`wq->lock`, which Linux
code may take directly), a condvar and a generation counter.

- `wake_up*` increments the counter and broadcasts, under the lock.
- A waiter snapshots the counter, evaluates `cond` **without holding
  `wq->lock`**, and if false sleeps until the counter changes.  A
  wakeup between snapshot and sleep changes the counter, so it cannot
  be lost.  Not holding the queue lock while evaluating `cond` means
  `cond` may take other locks without lock-order cycles against wakers
  that hold those locks while calling `wake_up`.
- Every wake-up wakes all waiters (Linux can wake one "exclusive"
  waiter); waiters recheck their condition, so this costs time only.
- `*_lock_irq(wq, cond, lock)` variants release a caller-held spin
  lock while asleep; `*_locked` variants run with `wq->lock` held.
- Timeouts are in ticks; `MAX_SCHEDULE_TIMEOUT` means forever;
  return values follow Linux (remaining time, at least 1, on success;
  0 on timeout; `-ERESTARTSYS` on signal).
- Linux never destroys wait queues, so the lock is `MUTEX_NODEBUG`:
  freeing memory containing one is safe even under LOCKDEBUG, and no
  `_destroy` patch is needed.
- `poll`: an optional `wq->selinfo`, set by NetBSD glue, gets
  `selnotify` on every wake-up — after dropping the queue lock, since
  kqueue filters may take other locks.  This replaces NetBSD's old
  patches calling `selnotify` from upstream code.
- **Entries**: Linux's `wait_queue_entry_t` on the queue's list
  (`__add_wait_queue`, `add_wait_queue`, `init_waitqueue_func_entry`).
  A wake-up calls every entry's function with `wq->lock` held, before
  waking the sleepers; a function may remove its own entry.  Drivers
  act at wake-up time this way: radeon signals its fences from such a
  callback (the fence's lock *is* the queue lock).  Sleepers in
  `wait_event*` do not use entries.

**Task states** (`linux_task.c`): Linux's lower-level way to sleep is
`set_current_state(TASK_INTERRUPTIBLE)`, check the condition, then
`schedule()` or `schedule_timeout()`; the waker makes the condition
true and calls `wake_up_process()`.  Each task has a spin lock at
`IPL_SCHED` (wakeups come from fence callbacks in interrupt context)
and a condition variable.  `schedule_timeout()` sleeps only while the
state is not `TASK_RUNNING`, so a wakeup between the check and the
sleep is not lost; it returns the ticks left, 0 on timeout, and leaves
the task running.  Sleeps may end early, as in Linux, so callers loop.
`prepare_to_wait()` and `finish_wait()` put the same pattern on a wait
queue.

### Scope-based cleanup — `<linux/cleanup.h>`

`guard(mutex)(&m)`, `scoped_guard(mutex, &m) { ... }`,
`T *p __free(name) = ...`, `DEFINE_FREE`, `CLASS`, `no_free_ptr`, all
on the compiler's `__attribute__((cleanup))`.  `scoped_guard` is a
`for` loop over a guarded variable, so `break` leaves the block and
unlocks.  Lock types provide their guard with `DEFINE_GUARD` (mutex in
`<linux/mutex.h>`).

### Red-black trees — `<linux/rbtree.h>`, `rbtree_augmented.h`, `linux_rbtree.c`

Linux's API is intrusive and caller-driven: the caller walks the tree
to find the link, then `rb_link_node()` and `rb_insert_color()`; code
reads `node->rb_left`/`rb_right` directly; and *augmented* trees cache
a per-subtree value (largest hole, largest interval end) maintained by
callbacks.  NetBSD's `rb_tree(3)` is comparator-driven and cannot
express this, so the 5.6 port patched every caller.

Implementation: the textbook algorithm (Cormen et al., ch. 13) with
NULL leaves, written from scratch (Linux's `lib/rbtree.c` is GPL).
Nodes reuse NetBSD's `struct rb_node`, which has the same shape —
`rb_nodes[2]`, which `<sys/rbtree.h>` already exposes as
`rb_left`/`rb_right`, and one word, used here for parent pointer |
black bit.  Linux nodes and `rb_tree(3)` nodes never mix.

Augmented trees follow Linux's callback contract: `rotate(old, new)`
on every rotation, `copy(old, new)` when erase moves the successor into
the deleted node's place, `propagate(node, stop)` to recompute
upwards, stopping early once a value is unchanged.  One subtlety cost
a bug: after `copy`, the successor carries the deleted node's *stale*
value, so propagation must go up to the successor and then recompute
from it unconditionally — otherwise an early stop below it leaves the
stale value in place.

Interval trees (`INTERVAL_TREE_DEFINE`, `struct interval_tree_node`)
are augmented trees caching the largest interval end per subtree, so
an overlap query can descend into subtrees whose intervals start
before the query.  The previous `rb_tree(3)`-based version returned
the first interval *starting* at or after the query start, and missed
intervals that start earlier but overlap.

### Reservation objects — `<linux/dma-resv.h>`, `linux_dma_resv.c`

Linux 5.19 replaced "one exclusive fence + a list of shared fences"
with a single list of fences, each tagged with an
`enum dma_resv_usage`: KERNEL < WRITE < READ < BOOKKEEP.  A query for
usage U covers all fences with usage ≤ U; `dma_resv_usage_rw(write)`
gives READ for writers (wait for everyone) and WRITE for readers (wait
for writers).

- Entries pack fence pointer and usage into one word, so a lockless
  reader never sees a mismatched pair after an in-place replacement.
- Writers hold the lock.  Appends fill the slot, then publish the
  count with a release store.  `dma_resv_reserve_fences` grows the
  list by publishing a new one (dropping signalled fences) and frees
  the old after an RCU grace period.
- `dma_resv_add_fence` replaces an existing entry when its fence has
  signalled, or when the new fence comes from the same context, is no
  older, and has a usage no broader — otherwise a query could lose a
  fence it must wait for.
- Lockless iteration takes each fence with `dma_fence_get_rcu`, skips
  signalled ones, and restarts (telling the caller) if the list is
  replaced.  This relies on fences being freed after RCU.
- **A list's address is not its identity.**  A lockless walker that
  remembers which list it is walking by the list's address cannot tell
  a new list allocated at the freed list's address from the old one.
  So the object carries a generation counter, bumped each time a list
  is published (`list_publish`), and the cursor keeps the generation it
  started with; a changed generation restarts the walk.
  `tests/models/linux/ResvWalk.tla` models it, and
  `drm_linux_test_resv_reuse` tests it.  In a rump kernel the freed
  list goes back through the RCU thread's own allocator cache, so the
  test sees the address reused only after a warm-up of allocate and
  free rounds.
- NetBSD's `poll` support for dma-bufs stays: POLLIN waits for WRITE
  fences, POLLOUT for READ fences, with one shared fence callback per
  poll state.

### Static initialization — `<linux/static_init_netbsd.h>`

Linux defines locks and containers at file scope with no init call
(`static DEFINE_MUTEX(m);`); NetBSD's must be initialized at run time,
and the 5.6 port added hand-written init functions for each.  Instead,
each `DEFINE_*` macro also registers an init/fini pair in the link set
`linux_static_init`.  Each module containing Linux code runs its set on
load (`LINUX_STATIC_INIT_RUN()`), before any Linux code, and the fini
functions on unload.  In a kernel with everything built in, all
modules' entries merge into one set, so each entry has a done flag and
acts once.  `drmkms_linux` runs its set first thing at load; available
for `DEFINE_MUTEX`, `DEFINE_SPINLOCK`, `DEFINE_SRCU`/`DEFINE_STATIC_SRCU`
and the `DEFINE_XARRAY` family.  The pattern of a module taking its own link-set bounds
and passing them to a common routine is the same as for module
parameters (`drm_sysctl_init`).

**Link sets in loadable modules.**  A link set's bounds,
`__start_link_set_X` and `__stop_link_set_X`, are made by the linker
in a final link only.  A kernel module is a relocatable link, so the
module loader defines them for every `link_set_*` section the module
carries ([Booting and kernel modules](Booting-and-kernel-modules)).
Modules with Linux code are also linked with a generated linker
script (`MKLDSCRIPT=yes`) that defines the bounds itself; the loader
leaves those alone.

A module **without** the section gets the kernel's set of that name,
and fails to load where the kernel has none: the module loader (kobj)
rejects unresolved symbols, weak or not.  A declaration at file scope
would put that reference into every object including the header,
entries or not.  So `LINUX_STATIC_INIT_RUN()`
and `LINUX_INITCALLS_RUN()` declare their set inside their own braces,
and only code that runs a set refers to it.

That still leaves a module that runs a set with no entries -- TTM has
no `module_init`, so its set of init calls is empty, and a module
without the section would walk the kernel's set or fail to load.
Running a set therefore also adds an *anchor* entry to it, which the
run loops skip.
The anchor points to a sentinel object (`linux_link_set_anchor`), not
to `NULL`, because the generated linker script (`sys/conf/mkldscript.sh`)
lists only sets whose entries have relocation records, and a null
pointer has none.

### xarray — `<linux/xarray.h>`, `linux_xa.c`

Callers may take `xa_lock()` themselves to make several operations
atomic: `drm_minor_acquire` holds it across `xa_load` and taking a
reference, so `xa_erase` cannot slip in between.  Linux's `xa_load`
never takes the lock (it reads under RCU), so that is legal; the
compat version takes the lock, which would recurse.  `xa_lock()`
therefore records the owning thread, and every operation takes the
lock only if the current thread does not already hold it — which is
also exactly the meaning of Linux's `__xa_store`/`__xa_erase`/
`__xa_alloc` (for callers holding the lock).  Under a held spin lock,
allocations must not sleep.  Storage is still an `rb_tree(3)`, not a
radix tree.

### Maple trees — `<linux/maple_tree.h>`, `linux_maple_tree.c`

Linux's maple tree is a B-tree of ranges, RCU-safe, used for VMAs and
by some drivers.  The compat version covers what drivers use (nouveau's
VM regions): a map from disjoint `[index, last]` ranges to entries on
an `rb_tree(3)` ordered by start, with Linux's cursor (`MA_STATE`)
semantics.  `mas_walk` returns the entry holding `index` and its range,
or NULL and the range of the *gap* there (callers test the gap's end);
`mas_store_gfp` overwrites, trimming or splitting what it overlaps
(allocating its two possible new nodes before changing anything);
`mas_for_each` iterates and tolerates erasing the current entry.  As
in Linux the caller serializes, with its own lock under
`MT_FLAGS_LOCK_EXTERN`; there is no RCU reading.

### Fences — `<linux/dma-fence.h>`, `linux_dma_fence.c`

Drivers reach into `struct dma_fence` directly (`flags`, `seqno`,
`context`, `error`, `ops`, `refcount`, `rcu`, and i915 even `cb_list`
and `timestamp`), so its field names and types must match Linux,
while NetBSD-only internals (the condition variable used for waiting)
stay private additions at the end.  Since 5.6:

- The lock is optional: with `NULL`, the fence uses its own
  `inline_lock` (`DMA_FENCE_FLAG_INLINE_LOCK_BIT`); code reaches either
  through `dma_fence_spinlock()`.
- Sequence numbers are 64-bit per fence (`dma_fence_init64`), compared
  with `__dma_fence_is_later(fence, a, b)`.
- `ops` is RCU-protected, and after signalling, a fence whose ops have
  neither `wait` nor `release` detaches from them (`ops` becomes NULL),
  so the module providing them can unload while fences live on.
  Name lookups fall back to fixed strings.
- `dma_fence_signal*` return nothing; `check_and_signal` reports
  whether the fence had signalled already.
- The condition variable and inline lock are released in the fence's
  release path, so drivers no longer call a NetBSD-only destroy.

The conversion was done in place, keeping NetBSD's locking and race
handling rather than rewriting from scratch.

**Callbacks run under the fence's lock.**  `dma_fence_signal()` runs
the callbacks with the lock held, so a callback must not signal or wait
on the same fence, nor sleep, and whatever it locks comes after the
fence's lock in the order.  In return `dma_fence_remove_callback()`,
which takes the same lock, is a barrier: when it returns, the callback
has finished or will never run.  That is why
`dma_fence_wait_any_timeout()` may keep the record its callbacks write
to on its own stack.

**Signalling is enabled on demand**: the first waiter or callback calls
the driver's `enable_signaling`.  A test with `dma_fence_is_signaled()`
enables nothing, but it is not a pure test either: it asks the driver
(`ops->signaled`) and, if the answer is yes, signals the fence and runs
its callbacks there and then.

**A sync file** registers one callback on its fence, for the first who
polls it (`sf_fcb`), and wakes everyone who polls from there.

```mermaid
classDiagram
  %% level: 2. Parent: the level 1 map (Diagrams). Children: none.
  %% code: sys/external/bsd/drm2/include/linux/dma-fence.h, dma-fence-array.h, dma-fence-chain.h, sync_file.h; sys/external/bsd/drm2/linux/linux_dma_resv.c; struct wait_any in linux_dma_fence.c
  class dma_fence {
    refcount
    lock : extern_lock or inline_lock
    flags : SIGNALED, ENABLE_SIGNAL
    cb_list : until signalled
    f_cv : dma_fence_default_wait
  }
  class dma_fence_array {
    base : dma_fence
    num_pending
  }
  class dma_fence_chain {
    base : dma_fence
    dfc_prev
    dfc_fence
  }
  class dma_resv {
    lock : ww_mutex
    fences : RCU list
  }
  class sync_file {
    sf_lock
    sf_fcb : one callback
    sf_selq
  }
  class wait_any {
    fcb
    common : lock, cv, done
  }
  dma_fence <|-- dma_fence_array : base
  dma_fence <|-- dma_fence_chain : base
  dma_fence_array o-- dma_fence : members, references
  dma_fence_chain o-- dma_fence : dfc_prev, dfc_fence
  dma_resv o-- dma_fence : references
  sync_file --> dma_fence : sf_fence, reference
  wait_any ..> dma_fence : callback while waiting
```

*Level 2 ([diagrams](Diagrams)).  What can wait on a fence?*  Arrays
and chains are fences and hold fences, so a wait can fan out.  Only the
dotted arrow has no reference of its own: the caller of the wait holds
it.

### Fence arrays — `<linux/dma-fence-array.h>`

One fence standing for several: it signals when all members have,
with the first member error.  Signalling is enabled lazily: then a
callback on each member counts down a pending count, and whoever takes
it to zero signals the array (from a softint when it is a member
callback, which runs under the member's lock).  The count is atomic
because member callbacks run under their own locks; the error is
passed on under the array's lock by whichever path signals first.
Until signalling is enabled, asking whether the array has signalled
asks the members, as on Linux.  7.3 API: `alloc` and `init` (no
allocation, for reclaim paths), `create` without `signal_on_any`,
`first`/`next`/`for_each`, `match_context`; `to_dma_fence_array`
returns NULL for other fences.

### Devices — `<linux/device.h>`, `linux_device.c`, `linux_devres.c`

Linux and NetBSD both call their device structure `struct device`.
NetBSD's 5.6 port used NetBSD's as Linux's and edited DRM wherever Linux
code needed more (its own devices for DRM minors and connectors,
kobjects, managed resources) — impossible with a pristine `dist/`.  So,
as in FreeBSD's LinuxKPI, Linux code gets its own `struct device`:

- **The name.**  `<linux/device_netbsd.h>` includes NetBSD's
  `<sys/device.h>` and then defines `device` as `linux_device`.  The DRM
  build force-includes it, so the rename holds from the first line of
  every file (Linux headers forward-declare `struct device;`
  everywhere); compat headers that mention struct device include it
  too.  NetBSD's structure stays reachable as `device_t`.  Fields named
  `device` (`pdev->device`) are renamed consistently.  **Expect
  `linux_device` in compiler errors and in the debugger.**  If a NetBSD
  header were first read after the rename, its `struct device` would
  silently become Linux's — strange type errors there are the clue; no
  NetBSD header DRM reaches uses it as a type today.
- **The structure** has the fields Linux code uses (`parent`, `type`,
  `driver`, `class`, `driver_data`, `release`, an embedded `kobj`, DMA
  masks, PM state) plus `bsddev`: the NetBSD device it stands for, or
  NULL for devices Linux code creates for itself.
  `linux_device_bsddev()` finds the nearest one up the parents (the
  firmware loader needs a NetBSD driver name).
- **Lifetime** is the kobject's: named, refcounted, a child holding its
  parent while added; on the last put, managed resources are released
  and then the device's, its type's or its class's release function
  runs.  `dev_err()` and friends print through the NetBSD device when
  there is one, else with the Linux name.
- **Managed resources** (`devm_*`, ported from LinuxKPI's
  `linux_devres.c`, BSD-2) are released newest first, when the device
  is released or when NetBSD glue detaches the driver
  (`devres_release_all`, called by `linux_pci_dev_destroy`).
- **sysfs and uevents** do not exist: creating attributes, groups and
  links succeeds and does nothing; `sysfs_emit()` works, into
  page-aligned show buffers only, as on Linux.
- **PCI**: `struct pci_dev` embeds a Linux `struct device dev` (its
  `bsddev` is the NetBSD device), registered by `linux_pci_dev_init`;
  `to_pci_dev()` is `container_of`, `dev_is_pci()` checks the bus type,
  and drvdata lives in the device, so `pci_get_drvdata(pdev)` and
  `dev_get_drvdata(&pdev->dev)` agree.

### Files — `<linux/fs.h>`, `<linux/file.h>`, `linux_file.c`

NetBSD and Linux both have a `struct file`, and Linux code reaches into
fields NetBSD's lacks (`private_data`, `f_op`, `f_mapping`).  As with
devices, Linux code gets its own: `<linux/file_netbsd.h>` includes
the NetBSD headers that use `struct file` (`sys/file.h`, `filedesc.h`,
`vnode.h`), then defines `file` as `linux_file`; the DRM build
force-includes it.  NetBSD's stays reachable as `file_t`.

- **A Linux file** has Linux's fields, its own reference count and an
  inode (all anonymous files share one).  `fput()` releases it through
  `f_op->release` — at once if the caller may sleep, else from a
  workqueue, as Linux defers it.
- **Descriptors, Linux's way.**  Linux reserves a number
  (`get_unused_fd_flags`), creates the file independently, then
  installs it (`fd_install`) or gives the number back
  (`put_unused_fd`).  NetBSD's `fd_allocfile()` takes a number *and* a
  `file_t` (there is no public way to get one without the other), so
  the reservation keeps both on the calling task; `fd_install` turns
  the `file_t` into one whose fileops (`linux_fileops`) call the Linux
  `file_operations`, and affixes it (`fd_affix`); `put_unused_fd`
  aborts it (`fd_abort`).  The `file_t` then holds the file's
  reference, dropped when NetBSD closes it; `dup` and `fork` share the
  `file_t`.
- **One Linux file at several descriptors.**  A GEM buffer has one
  dma-buf, and the dma-buf has one file, however often the buffer is
  exported: each PRIME handle-to-fd for it calls `fd_install` with that
  same file (the X server exports the buffers it shares with clients
  more than once).  So every `fd_install` gives its descriptor a
  `file_t` of its own that leads to the Linux file and holds one
  reference to it, and the Linux file counts them (`f_bsdfiles`).  No
  descriptor ever looks at another descriptor's `file_t`, so a
  concurrent last close of the other cannot be raced with.  Shared:
  the private data, the release at the last reference, and the
  identity (`fget` gives the same file).  Per descriptor here, although
  Linux keeps them once in the file: the offset that read and write
  work at, and the non-blocking flag (a new descriptor starts with the
  flag as the file has it at that moment; it is copied into the file
  before each read and write).  Seeks on two descriptors both write the
  file's position.  None of this shows while the only files installed
  twice are dma-bufs, which have no read or write and whose seek only
  tells the size; a file with read or write installed twice needs the
  offset and the flag in one place first
  ([Backlog](Backlog#compat-layer-gaps)).  One `file_t` cannot be shared the way `dup` shares it: a
  `file_t` whose count has reached zero is on its way out before its
  close operation runs, and there is no way to take a reference only
  if it is still alive.  What keeps PRIME correct: `fget()` on either
  descriptor returns the same Linux file, so an import through either
  finds the same dma-buf and the import cache recognises the buffer.
  The file layer's basic test installs one file at two descriptors.
- **The ioctl window.**  NetBSD's `sys_ioctl` copies an ioctl's
  argument into a kernel buffer before calling the driver; Linux
  drivers expect a user pointer and copy themselves (`drm_ioctl`
  does).  So the Linux ioctl is handed the kernel buffer's own address
  as its "user" pointer, and while it runs the task records the
  buffer: `copy_from_user`, `copy_to_user`, `strncpy_from_user` and
  `clear_user` serve that range from it.  A kernel address is never a
  valid user address, so there is no ambiguity, and user pointers
  embedded in the argument (arrays) still go to `copyin`/`copyout`.
  Commands without a payload (`IOC_VOID`) get the user's argument,
  which `sys_ioctl` stores in the buffer.  (After FreeBSD's LinuxKPI,
  which uses a fake address range instead.)
- **Command numbers.**  `_IOW` and friends encode direction and size
  differently on Linux and NetBSD, so a uapi header compiled here gives
  NetBSD numbers to the kernel and to programs alike, and they agree.
  The size field matters more than the number: NetBSD copies that many
  bytes in from the argument.  Linux has commands that pass a pointer
  as the argument itself but are numbered as if they wrote one
  (`DMA_BUF_SET_NAME`, `_IOW(..., const char *)`); here the kernel
  would copy in the string's first eight bytes in place of its
  address.  Such commands are defined with `_IO` (no payload) in our
  headers, so the address reaches the driver unchanged.
- **poll**: a file's `poll` method calls `poll_wait()` for each wait
  queue that can make it ready; that attaches the file's `selinfo` to
  the queue, whose wakeups already `selnotify` it.  Release detaches
  the file from its queues *before* calling the driver's `release`,
  which may free them.
- **lseek and kqueue**: the adapter's `fo_seek` calls the Linux
  `llseek`; kqueue, which Linux lacks, goes through one NetBSD-only
  `file_operations` member, `netbsd_kqfilter`, which Linux code leaves
  NULL.
- **dma-bufs and sync files** are Linux files with their own
  `file_operations`, recognized by them (`dma_buf_get`,
  `sync_file_get_fence`).  A dma-buf's references are its file's
  (`get_dma_buf`/`dma_buf_put`), its own inode carries the size (fstat;
  `lseek(SEEK_END)` too, which libdrm uses), and the file's release
  calls the exporter's `release`.  `dma_buf_fd` consumes the caller's
  reference, as in Linux.  The dma-buf code is a BSD implementation of
  the 7.3 API (Linux's is GPL): attachments of a Linux device, dynamic
  importers, pinning, the locked/`_unlocked` pairs, counted `vmap`,
  `mmap` of the descriptor through the exporter.
- **Their ioctls** are what explicit-synchronization user space
  (Vulkan, compositors) uses to meet implicitly synchronized buffers:
  - on a dma-buf, `DMA_BUF_IOCTL_SYNC` brackets CPU access to a
    mapping; starting it waits for the buffer's implicit fences (a
    writer's for reading, all for writing), as Linux documents for
    `dma_buf_begin_cpu_access`, then the exporter makes the memory
    coherent;
  - `DMA_BUF_IOCTL_EXPORT_SYNC_FILE` snapshots the fences a reader or
    writer would wait for into a sync file (one fence, an array if
    several, the signalled stub if none); `IMPORT_SYNC_FILE` adds a
    sync file's fences to the buffer as a writer's or a reader's;
  - on a sync file, `SYNC_IOC_MERGE` makes one for two files' fences,
    `SYNC_IOC_FILE_INFO` describes it (name, status, each fence's
    driver, timeline and signal time), `SYNC_IOC_SET_DEADLINE` passes
    a deadline hint to the fence's driver.

  The structures and numbers are in `drm2/include/uapi/linux/`
  (`dma-buf.h`, `sync_file.h`), our own definitions of the Linux ABI
  (Linux's uapi headers are GPL with the syscall note).  User space
  needs no copy installed: Mesa carries its own copies of the Linux
  headers, and they produce the same numbers when compiled here.

### Tasks — `<linux/sched.h>`, `<linux/pid.h>`, `linux_sched.c`

Linux code reads `current->comm`, `->group_leader`, `->flags`,
`->exit_code`, and keeps a refcounted `struct pid` per open DRM file
(compared and dereferenced under RCU).  NetBSD's `curproc` cannot carry
that, so, as in FreeBSD's LinuxKPI:

- **Per-thread tasks.**  An lwp evaluating `current` gets a
  `task_struct` on first use, kept as lwp-specific data until it
  exits.  The fields Linux reads are refreshed from the lwp and process
  on every `current` (cheap: the lookup is lock-free).  Kthreads are
  `PF_KTHREAD` and named after the lwp.
- **Per-process task and pid.**  Each process has one more task, its
  `group_leader`, which owns the process's `struct pid`.  When the
  process exits, `pid_task()` answers NULL but the pid lives on while
  referenced.  Tasks are refcounted (`get/put_task_struct`); tasks and
  pids are freed after an RCU grace period.
- **Atomic context.**  Creating a task needs `lwp_setspecific()`,
  which may sleep; a first `current` in atomic context gets a shared
  placeholder, not cached.  "Can sleep" is tested as the kernel does:
  not in an interrupt or softint, not in a pserialize read section, no
  spin mutex held (`MUTEX_NO_SPIN_ACTIVE_P`), preemption not disabled
  (`l_nopreempt`).
- **Exit order.**  `exit1()` sets `PS_WEXIT`, closes files, and only
  then records the exit signal and runs specificdata destructors.  So
  close-at-exit code sees `PF_EXITING`, but not yet
  `exit_code == SIGKILL`; the GPU scheduler then waits out a flush
  timeout instead of dropping a killed process's jobs at once.
- **Kthreads** made with `kthread_run` keep their state in a structure
  hung off the thread's task, which holds a reference so that
  `kthread_stop(task)` works after the thread has exited.
  `kthread_park()` returns when the thread is in `kthread_parkme()`,
  `kthread_stop()` when its function has returned; a stop also ends a
  park.  Both wake the thread once, so its loop must test
  `kthread_should_stop()` and `kthread_should_park()` before each
  sleep.

### ACPI — `<linux/acpi.h>`, `linux_acpi.c`

Linux and NetBSD both run Intel's **ACPICA** (the ACPI interpreter and
table code), but Linux runs it through `acpisrc`, a tool that rewrites
ACPICA into Linux style: types and members in lower case
(`union acpi_object`, `obj->integer.value`).  NetBSD's copy keeps
ACPICA's own spelling (`ACPI_OBJECT`, `obj->Integer.Value`).  The
compiled layouts are the same; only the names differ.  Linux driver
code calling ACPICA therefore needs Linux's names on NetBSD's ACPICA.

- **Twin structures.**  For each ACPICA structure Linux code touches
  (the object union, object list, buffer, table header), the header
  defines a twin with Linux's member names and ACPICA's layout
  (`union linux_acpi_object`, ...), and then renames the *tags*
  (`#define acpi_object linux_acpi_object`), never the members.
  Every member pair is checked at compile time: a `__CTASSERT` on the
  sizes of the two types, and one per member on its offset and size
  (`LINUX_ACPI_SAME`).  A change in ACPICA's layout breaks the build,
  not memory.  The calls (`acpi_evaluate_object`, `acpi_get_table`,
  ...) take the twins and cast to ACPICA's types.  FreeBSD's LinuxKPI
  twins the object and buffer the same way.
- **`ACPI_HANDLE(dev)` is a function-like macro.**  Linux uses
  `ACPI_HANDLE(dev)` for "the ACPI node of a device", while NetBSD's
  ACPICA has a *type* of that name.  An object-like macro would replace
  the type everywhere; a function-like macro expands only where the
  name is followed by `(`, so ACPICA's own casts, `(ACPI_HANDLE) x`,
  still name the type.
- **Which kernels have ACPI.**  A kernel build knows (`acpica.h`,
  `NACPICA`).  A module build cannot, so it assumes ACPI on the ports
  whose GENERIC kernels have it (x86, aarch64); the module then needs
  `acpica` in the kernel it loads into.  The header never defines
  `CONFIG_ACPI` itself: it offers the types and calls, and each driver
  decides (amdgpu sets `CONFIG_ACPI` in `kconfig_amdgpu.h`; the DRM
  core and other drivers do not).
- **A device's ACPI node.**  `linux_pci_dev_init` looks the function
  up among acpi(4)'s nodes (`acpi_pcidev_find(segment, bus, device,
  function)`); `ACPI_HANDLE(dev)` and `ACPI_COMPANION(dev)` of a PCI
  device return it.  `acpi_dev_get_first_match_dev` searches acpi(4)'s
  nodes by hardware ID.  `_DSM` calls (`acpi_evaluate_dsm`,
  `acpi_check_dsm`) build the method's four arguments.
- **Who frees an ACPI result.**  `ACPI_ALLOCATE_BUFFER` asks ACPICA to
  allocate the result of a method.  On Linux, ACPICA's allocator is
  `kmalloc`, so Linux drivers free such results with `kfree` or
  `ACPI_FREE`, whichever suits them.  NetBSD's ACPICA allocates with
  `malloc(9)` (`AcpiOsAllocate`, `M_ACPI`), and the compat `kfree`
  expects its own header in front of the block (the size `kmem_free`
  needs), so `kfree` on an ACPICA buffer frees the wrong size.  So
  `acpi_evaluate_object` and `acpi_evaluate_dsm` hand Linux code a
  `kmalloc` copy: ACPICA builds the whole result (the object, its
  strings, buffers and package elements) in one buffer with pointers
  into itself, so the copy's internal pointers are moved to the same
  offsets in the copy (`linux_acpi_relocate`), pointers outside the
  buffer (namespace references) stay, and ACPICA's buffer is freed.
  `ACPI_FREE` is `kfree` for Linux code.  The method runs once; only
  the result is copied.
- **Notifier chain.**  `register_acpi_notifier` keeps a chain under a
  mutex (its callbacks evaluate ACPI methods, which may sleep).  On
  Linux, the ACPI video and AC adapter drivers broadcast events on it;
  here those events go to acpivga(4) and acpiacad(4), which do not
  call it yet ([Backlog](Backlog#bridges-to-netbsd-subsystems)).

What amdgpu uses it for: an APU has no PCI expansion ROM, and its
**VBIOS** (the GPU's table of display, clock and power data) is in the
ACPI **VFCT** table; a discrete GPU in a hybrid laptop returns its
VBIOS from the **ATRM** method.  Without `CONFIG_ACPI` the driver finds
no VBIOS on these machines and stops at init.  The **ATIF** and
**ATCS** methods (firmware requests about power, backlight and PCIe
link speed) come with it.

### Other APIs

- **Two-argument `strscpy(dst, src)`** (Linux 6.8+) takes the size
  from `dst`, which must be an array; the macro dispatches on the
  number of arguments and checks with `__must_be_array`.
- **`smp_store_release(p, v)` / `smp_load_acquire(p)`** take pointers.
- **`delayed_work.timer.expires`**: the GPU scheduler reads when its
  timeout fires; set (in ticks) wherever the callout is armed.
- **`hrtimer_try_to_cancel`** cannot tell a running callback from a
  finished one on NetBSD, so it answers -1 ("may be running") for any
  timer that had fired; callers loop on `hrtimer_active`.

- **Workqueues**: every queue runs its work in one thread, in order,
  which honours any `max_active` (`WQ_MAX_ACTIVE` included); names are
  printf-formatted as in Linux.  `disable_work[_sync]`/`enable_work`
  (Linux 6.10) keep a disable count on the item, one count for plain
  and delayed work (`queue_rcu_work` tests it too): `queue_work`
  refuses a disabled item and returns false.  **The contract**: from
  the return of `disable_work_sync()` (or `disable_delayed_work_sync()`)
  to the matching enable, the item is neither queued nor running; the
  `_sync` cancels are the same with the enable at once.
  - *Queue against disable, without a shared lock.*  Testing the count
    before taking the queue's lock loses to a whole disable in between;
    testing it under the lock is not enough either, because the cancel
    of an item that was never queued finds no queue in `work_owner` and
    takes no lock.  The order is what excludes them: the queuer claims
    the item (`acquire_work`) and then reads the count, giving the claim
    back if it is raised (`unclaim_work`, which also forgets the queue
    of an item that had none); the disabler raises the count and then
    reads `work_owner`; a full barrier (`membar_sync`, implied by the
    atomic operation where `__HAVE_ATOMIC_AS_MEMBAR` is defined) sits
    between each store and the load that follows, so one of the two
    always sees the other.
  - *The `_sync` cancels wait in every state.*  Linux documents
    `cancel_work_sync()` as usable even if the work re-queues itself,
    the work being neither pending nor executing on return as long as
    there are no racing enqueues.  A work function that schedules its
    own next run is scheduled and running at once, so
    `cancel_delayed_work_sync()` waits for a run in progress whatever
    the item's state, and both `_sync` cancels keep the item disabled
    while they wait, so the run they wait for cannot queue it again.
    The consequence: an enqueue from another thread that falls into
    the wait is refused (returns false), like the work function's own,
    and is accepted again once the cancel has returned.
    `flush_delayed_work()` leaves an item that a cancel is waiting on
    cancelled (shown by the DelayedWork model: a flush that turns a
    cancelled item back into a scheduled one breaks Quiet).
  - *Work after a grace period.*  `queue_rcu_work()` claims the item,
    puts it on the queue's list of work waiting for a grace period
    (`wq_rcu`) and hands its RCU head to `call_rcu()`; the callback moves
    it to the list of work to run.  A callback once handed over cannot
    be taken back, and it uses the item.  So the callback drops an item
    it finds disabled; a cancel that waits (`cancel_work_sync`,
    `disable_work_sync`) has disabled the item and waits for the
    callback, so when it returns no callback is outstanding and the
    item may be freed; a cancel that does not wait leaves such an item
    alone and reports nothing cancelled; after `disable_work()` the
    callback drops it.  Whether an item is waiting is told by walking
    `wq_rcu` under the queue lock (`work_awaits_rcu`); `queue_rcu_work()`
    refuses a disabled item.  Linux documents that rcu_work cannot be
    cancelled or disabled directly; here those calls have a defined
    meaning.  **Rule**: anything handed to `call_rcu()` is owned by the
    callback until it has run; cancelling means telling the callback
    and waiting for it, never taking the object away.
  - `flush_work()` on an item that is neither queued nor running
    returns false at once, without flushing the whole queue.
  - *Flushing a queue.*  A workqueue has two lists of work ready to
    run: `wq_queue` (work) and `wq_dqueue` (delayed work whose delay is
    over).  The worker (`linux_workqueue_thread`) runs them in batches:
    a marker at the end of the first list, run what is in front of it;
    the same for the second; then count the batch (`wq_gen`).  It gives
    up the queue lock only while a work function runs.  A flush waits
    for the first batch that starts after it -- `wq_gen` plus one, or
    plus two if a batch is in progress (`wq_inbatch`) -- or for a worker
    outside a batch with both lists empty; a batch runs at least what
    was on the first list when it started and what was on the second
    when it turned to it.  A flush that queued a work item of its own
    and waited for it would say nothing about the second list, so
    `flush_delayed_work()`, which moves its item to the second list and
    then flushes, could return before the item had run.  **Rule**: a
    marker in a queue proves only that what was ahead of it in that same
    queue has run; with more than one list served in order, wait on the
    server's own progress count.
  - The delayed-work structure has one disable count (the work
    item's), so the kernel and every module using delayed work must be
    built from the same source: a mixed set would disagree about the
    structure's layout.
  - Modelled in `tests/models/linux/WorkDisable.tla`,
    `DelayedWork.tla`, `WorkFlush.tla`, `RcuWork.tla` and
    `WorkDisableBarrier.c` ([Models of kernel protocols](Models-of-kernel-protocols)).

  **Rule**: two parties that need not share a lock can still exclude
  each other by "store mine, then read yours" with a full barrier in
  between; a test under a lock helps only if the other side always
  takes that lock.
- **`io_mapping`** is Linux's API (address-only `io_mapping_unmap`,
  `io_mapping_create_wc`) over `ioremap_wc`, one mapping per call; the
  "atomic" variants are the same, callers here being in thread context.
- **Flexible arrays**: `struct_group[_tagged]`, `TRAILING_OVERLAP`,
  `DEFINE_FLEX`/`DEFINE_RAW_FLEX` (on-stack objects sized by
  `struct_size_t`, an integer constant expression for constant counts),
  and Linux's `__struct_size(p)`/`__member_size(p)` (the compiler's
  dynamic object size).
- **`kthread_worker`**: a thread running queued items one at a time,
  in order — implemented as an ordered Linux workqueue.
  `sched_set_fifo` is a no-op for now (vblank work may see more
  latency than on Linux).
- **`dma_resv_reserve_fences`** publishes the grown list before
  dropping the signalled fences it leaves behind, so lockless readers
  do not keep finding dying fences in the current list.
- **`ww_mutex` with and without a context at once.**  A ww_mutex is
  unlocked, owned by a thread without an acquire context (`WW_OWNED`),
  owned by a context (`WW_CTX`), or owned by a context while a thread
  without one waits to own it (`WW_WANTOWN`).  A context that finds it
  owned by another context backs off if the owner is older
  (`-EDEADLK`) or waits in a tree of waiting contexts; finding itself
  the owner it gets `-EALREADY`.  Reservation objects are locked both
  ways concurrently (with a context in submission paths, without
  elsewhere), and four rules (`linux_ww_mutex.c`) keep that whole:
  1. **`WW_WANTOWN` counts as owned by a context.**  A context that
     arrives compares itself with the owner's age and waits or backs
     off by the same rule as for `WW_CTX`; it does not take the mutex.
  2. **Turns between the two kinds of locker.**  Lockers without a
     context are counted on the mutex (`wwm_nowait`).  When a context
     unlocks and such a locker waits, the mutex is left unlocked for
     it; when a context-less owner unlocks, the mutex goes to the
     oldest waiting context.  Neither kind starves the other.
  3. **A waiting context claims an unlocked mutex only if no
     context-less locker waits and it is the oldest waiter**
     (`ww_mutex_may_claim`); nothing else would hand it over.
  4. **A waiting context that already holds other mutexes and finds
     the mutex owned by an older context gives up with `-EDEADLK` from
     the wait itself** (`ww_mutex_must_die`), also when that older
     owner arrived after it started waiting: the older one may want
     what it holds.  The slow-path variants (`ww_mutex_lock_slow`,
     called after backing off and holding nothing) never return
     `-EDEADLK`.

  Limits: `ww_mutex_trylock` and fresh arrivals can still take an
  unlocked mutex ahead of waiters, and a context that holds nothing
  gets `-EDEADLK` only where the entry path already gave it.
  `tests/dev/drm`'s `misc_ww_mutex` checks the order of turns and the
  case where the middle context backs off and the oldest gets the
  lock; `tests/models/linux/WwMutex.tla` models the rules
  ([Models of kernel protocols](Models-of-kernel-protocols)).
- **`ww_mutex_trylock(lock, ctx)`**: since Linux 5.16 a successful
  trylock with a context joins it, as `ww_mutex_lock` would.
- **`ww_acquire_done(ctx)`** ends a context's acquire phase: from
  then on the caller says it only uses the locks it holds.  Linux
  checks a later lock only in debug kernels, with a warning, and takes
  the lock anyway, and drivers rely on that.  A buffer shared through
  dma-buf (PRIME) is the case: during a command submission, after
  `drm_exec` has marked its context done, amdgpu validates a buffer
  another device has imported, which moves it, and its `move_notify`
  callback locks each importer's reservation with the submission's
  context, to tell that importer its mapping is stale.  So the compat layer warns once (`WARN_ONCE` in
  `ww_acquire_done_check`, `linux_ww_mutex.c`) instead of asserting,
  and acquires; an assertion there panicked on the first frame of
  render offload (one GPU renders, another scans out).
- **`raw_spinlock_t`**: NetBSD spin mutexes always spin, so it is
  `spinlock_t` under another name.
- **`iosys_map`**: a buffer pointer that is either system memory or
  I/O memory, with copy, read and write helpers.
- **`printk_once`, `pr_*_once`** print once per call site, as Linux's
  `DO_ONCE_LITE`: a static flag inside a statement expression, so each
  expansion has its own; they return whether they printed.  A plain
  `printk` in their place floods the message buffer from code that runs
  per frame or per commit.
- **`in_task()`** means "not in hard or soft interrupt context"
  (`!(cpu_intr_p() || cpu_softintr_p())`), as on Linux; preemption
  being disabled does not make code non-task (amdgpu's display code
  nests floating-point sections, which disable preemption).
- **`sscanf`, `vsscanf`** are real kernel functions
  (`sys/kern/subr_scanf.c`, FreeBSD's, from 4.4BSD's `vfscanf`;
  declared in `<sys/systm.h>`, in the kernel and rump).  Drivers parse
  firmware version strings, device-tree compatibles and module
  parameters with them; a stand-in returning 0 makes every parse fail.
- **`CONFIG_64BIT`** is defined on 64-bit kernels
  (`kconfig_netbsd.h`), as on every 64-bit Linux kernel: amdgpu maps
  the CPU-visible part of VRAM once only under it, and needs that
  mapping for memory training and VRAM access through the aperture.
- **Device tree** (`<linux/of.h>`, `of_graph.h`, `linux_of.c`): Linux's
  API over NetBSD's flattened device tree.  A `struct device_node` is
  made for an FDT node on first use and kept for the kernel's life
  (Linux code compares node pointers); properties point into the FDT
  blob.  Addresses are the CPU's: platforms whose `bus_space`
  translates device addresses itself (the Raspberry Pi's, from the
  VideoCore's bus view) turn off the decoding of `reg` through the
  parents' `ranges` (`fdtbus_set_decoderegprop`), so
  `fdtbus_get_reg64` returns the untranslated bus address, while Linux
  drivers hand what `of_*` returns to `ioremap` and their own resource
  code.  The `of_*` interfaces therefore use `fdtbus_get_reg64_cpu()`,
  which translates through every `ranges` whatever the platform
  decodes.
- **Threaded interrupt handlers** (`request_threaded_irq`,
  `linux_irq.c`) run on a workqueue named `irq/<number>-<name>`, as
  Linux names the thread, cut to what a thread name holds, so several
  drivers' threads can be told apart.  **`synchronize_irq`** waits
  for handlers running on other CPUs with a high-priority cross call
  (`xc_barrier(XC_HIGHPRI)`), which runs at a soft interrupt level on
  every CPU and so cannot begin on a CPU while a hard interrupt
  handler runs there; cross calls accept soft interrupt levels only,
  and a hard level panics.
- **Platform devices carry a DMA mask of their own**
  (`linux_platform.c`): `dma_mask` points into the device, 32 bits
  until the driver sets another, as on Linux; without it
  `dma_set_mask` fails, and a driver that sets its mask from what its
  hardware reports (v3d, from its MMU's address width) does not bind.
- **Allocation helpers**: `k{m,z}alloc_obj{,s}`, `kv*` variants,
  `GFP_KERNEL_ACCOUNT` (no memory cgroups: same as `GFP_KERNEL`).

### Stubs, and why

**Rule: when NetBSD lacks something whose absence users would feel,
change NetBSD.**  Stubs are fine for developer-only facilities and as
a temporary step to get code compiling; a missing core feature that
would cripple what end users get is fixed in the core instead — small,
self-contained, tested, and offered upstream (the per-page cache
attributes of [M0](Plan-files-mmap-memory-and-attach) are the model).

| API | Why a stub | Users affected? |
|---|---|---|
| debugfs, sysfs, seq_file users | no equivalents; `struct seq_file` exists and `seq_puts`/`seq_printf`/`seq_write` write nowhere; `dma_resv_describe` is a no-op | no — developer tools |
| Dynamic debug, kmsg_dump, kunit, cgroup_dmem, nomodeset | features NetBSD does not have | no |
| `eventfd` | NetBSD has `eventfd(2)` but no in-kernel signalling API yet, so `DRM_IOCTL_SYNCOBJ_EVENTFD` returns EOPNOTSUPP | **yes** — compositors and Vulkan can wait on syncobjs through eventfds: **core change planned** (an in-kernel eventfd signal API) |

## Open problems

- **GEM backing storage**: `drm_gem.c` now gets pages through Linux's
  shmem/folio API; the compat layer must provide it on UVM anonymous
  objects.
- **Big topics left in the probe** (each a design of its own):
  `platform_device` (HDMI audio/CEC sub-devices), `fb_info` (fbdev
  emulation), folios/`list_lru` (GEM shmem and TTM pools),
  `dma_map_sgtable`, the glue's AGP/legacy headers, `drm_device.pdev`
  in the glue.
- **`kthread_run` signature**: still NetBSD's extra interlock/wait-queue
  arguments (from the 5.6 GPU scheduler); 7.3 drivers use Linux's, and
  `kthread_stop` should now use `wake_up_process`.
- **Device nodes for DRM minors**: `drm_sysfs_minor_alloc` must create
  a Linux device per minor (now possible), and the cdevsw glue find
  minors through it.
- **mmap for Linux files and dma-bufs** (with GEM storage).
- **GPL-only helpers** to replace with BSD-licensed versions, starting
  with `drm_managed`.
