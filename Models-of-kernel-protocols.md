*Part E, chapter 6 (Building and testing) · previous: [System tests](System-tests) · [contents](Home) · next: [Working with upstreams](Working-with-upstreams)*

# Models of kernel protocols

Some kernel code is right or wrong only by the order in which threads
do things: a handshake between a requester and a worker thread, a set
of requests that share pages and locks.  A test shows that the runs it
happened to make came out right.  A **model** shows it for every order
the model allows: a small description of the protocol, checked
exhaustively by a model checker for a few threads and a few pages.
`tests/models` holds such models, kept in step with the code they
describe.  Nothing there is built or installed.

## What is there

| Model | Describes | Shows |
|---|---|---|
| `uvm/PoolDrain.tla` | `uvm_pool_drain_all()` and the page daemon's pool drain thread (`uvmpd_pool_drain_thread`), with the rounds it makes unasked while kernel address space is short and its pause after them, which in the model ends only by a request or a wakeup ([why](UVM-internals#pages-and-kernel-address-space-are-two-shortages)) | nobody is told "drained" without a whole drain begun after the request (Covered); what the thread publishes never runs ahead of what was asked (Bounded); without timeouts every requester is answered "drained", so no wakeup is lost and nothing deadlocks; with the bounded wait every requester is still answered (Answered) |
| `uvm/ContigSpare.tla` | the pages a contiguous request sets aside while it waits for memory: `uvm_pglistalloc_contig`, `uvm_contig_take`, the turns, the use `uvm_page_relocate` makes of a page set aside ([Contiguous physical memory](Contiguous-physical-memory#waiting-for-memory-pages-set-aside)) | see below |
| `dma/FreshPage.tla` | a new buffer page between its zero-fill through the cached direct map, the sync when the buffer is mapped for a device, the program's stores through an uncached mapping, and the CPU writing dirty lines back at any time ([Memory and DMA](Memory-and-DMA#why-a-skipped-sync-loses-data-on-a-non-coherent-device)) | see below |
| `kern/SysctlNode.tla` | what a subsystem may keep of a sysctl node it created, to add nodes below it later (`kern_sysctl.c`, `dev/clk/clk.c`) | see below |
| `linux/WorkDisable.tla` | the Linux workqueue's queue against disable and cancel (`linux_work.c`): two queuers, two disablers and the worker | Quiet: a disabled item whose disable has returned is neither queued nor running; ClaimQueued |
| `linux/DelayedWork.tla` | a delayed work item between two threads that queue it, change its delay or cancel it without waiting (`queue_delayed_work`, `mod_delayed_work`, `cancel_delayed_work`, each with or without a delay), one that disables and enables it (`disable_delayed_work_sync`; `cancel_delayed_work_sync` is that with the enable at once), one that flushes it (`flush_delayed_work`), the callout (`linux_workqueue_timeout`) and the worker | Quiet, Shape, NoAssert (below) |
| `vfs/HoldReplay.tla` | a journal (`wapbl_write_commit()`'s commit order) on a disk with a write cache that resets and comes back, under K16's hold layer ([Roadmap K16](Roadmap#phase-3--developer-platform-and-buses)); design model, the layer does not exist yet | Consistent (below) |
| `uvm/RelocTlb.tla` | the copy in `uvm_page_relocate()`, where ContigSpare ends, against CPUs writing to the page through their TLBs | NoLostWrite, NoLostDirty, TlbCoherent (below) |
| `x86/TlbShoot.tla` | the x86 TLB shootdown protocol (`pmap_tlb_shootnow`, `pmap_tlb_intr`): mailbox, pending count, done bit | Covered, NoAssert, Returns (below) |
| `x86/MemType.tla` | `pmap_page_set_cacheattr()` (through `cacheattr_set_locked`) against `pmap_enter()` | OneType (below) |
| `linux/WorkFlush.tla` | flushing a workqueue with two ready lists served in batches (`flush_workqueue`, `linux_workqueue_thread`) | Flushed, Returns (below) |
| `linux/RcuWork.tla` | work queued after a grace period against cancel and disable (`queue_rcu_work`, the RCU callback, `cancel_work_sync`, `disable_work[_sync]`) | NoAssert, Shape, Returns (below) |
| `vfs/HoldPaths.tla` | K16's hold layer with paths that reset and come back, a page daemon and a restorer; design model, the layer does not exist yet ([Roadmap K16](Roadmap#phase-3--developer-platform-and-buses)) | NoAssert, Resumes (below) |
| `kern/Taskqueue.tla` | taskqueue(9): two threads, two tasks, clients that enqueue, cancel, drain, block and unblock | a task is queued exactly while its count is not zero; every accepted enqueue is pending, run or cancelled; a task is left with every thread asleep only while the queue is blocked; nobody sleeps for ever; freeing runs what is queued; block, drain, unblock returns ([Execution contexts and deferred work](Execution-contexts-and-deferred-work#task-queues-and-how-they-differ-from-workqueues)) |
| `kern/Recmutex.tla` | recmutex(9): three threads enter, enter again, leave and wait; the owner read without the mutex as a step of its own | a thread that reads itself as owner holds the mutex and the converse; one thread inside; the depth counts the owner's entries; a wait returns with the mutex entered once; everyone finishes |
| `kern/CalloutLock.tla` | callouts bound to a mutex or a recursive mutex on two CPUs: stop, schedule and halt with the lock held, a function that may reschedule, `CALLOUT_RETURNUNLOCKED`; `CalloutLock_barrier.cfg` adds `callout_lock_barrier()` | the function is called only for a time that is set, once, with the lock held; stop says whether it was called; a stopped callout is not active when its stopper gives up the lock; after halt no soft interrupt has the callout or its lock to take; after the barrier nobody has the lock to take; a holder sleeping with a timeout never returns |
| `kern/EntropyCold.tla` | the entropy pool's cold path: a sampling clock thread, an extracting thread that asks a source for more, and the booting thread that asks the sources and clears `cold` | one thread at a time at the pool; nobody releases a lock it does not hold; a sample dropped whole or entered and counted; the lock never asked for at the raised interrupt level; everyone finishes |
| `kern/CalloutMove.tla` | `callout_schedule()` moving a callout to another CPU against `callout_halt()` | NoAssert, Returns (below) |
| `linux/WwMutex.tla` | two ww_mutexes locked by three acquire contexts in opposite orders and a thread without one (`linux_ww_mutex.c`) | NoAssert, NoStarve, Finish (below) |
| `linux/ResvWalk.tla` | a lockless walk of a reservation object's fence list while writers publish new lists and free old ones, a new list possibly at an old one's address (`linux_dma_resv.c`) | NoAssert: the walk goes on at its remembered place only in the list it remembers and never reads a freed list; the test by address alone, kept outside the tree, fails.  Not modelled: the entries and fence references, more than one walk, the count wrapping around |
| `kern/CpuFreq.tla` | who decides a CPU clock domain's rate and who sets it (`cpufreq_tick`, `cpufreq_thread`, `cpufreq_resolve`) | Settled, Quiesce (below) |
| `kern/CpuFreqGone.tla` | a clock domain that goes away while a tick, the soft interrupt, the thread or a request may still use it (`cpufreq_domain_unregister`) | Safe, Placed, Ends (below) |
| `kern/CpuFreqPick.c` | the arithmetic of the same (`cpufreq_pick`, `cpufreq_util_step`, `cpufreq_want`), checked with CBMC | below |
| `kern/CpuFreqSleep.tla` | a clock domain across a suspend (`cpufreq_domain_suspend`, `cpufreq_domain_resume`, the thread, the range thread, `cpufreq_domain_rate`, and the drivers' power handlers) | Safe, Settled, Ends (below) |
| `dev/VioifDetach.tla` | vioif(4)'s detach while the device raises interrupts and completes a control command, a soft interrupt is pending and the network console sends (`vioif_detach`, `virtio_child_detach`, `virtio_free_vq_after_reset`) | Safe, Ends (below) |
| `vfs/NfsRootPath.tla` | a diskless root's interface detaching and attaching again (`nfs_bootroot.c`: the interface hooks, the look, the take) | Consistent, Ends (below) |
| `acpi/CppcRates.run.c` | the rates of a CPPC domain the kernel governs (`cppc_rates`, `cppc_level_to_khz`, `cppc_khz_to_level`), checked by running | below |
| `linux/WorkDisableBarrier.c` | the store-then-load pair under the queue/disable protocol, with a store buffer (C, checked with CBMC) | the full barrier is needed and sufficient under store buffering |
| `uvm/ClockProLock.tla` | the locks around the CLOCK-Pro policy's move of a page's reference bit out of the pmap (`clockpro_movereferencebit`): the policy's lock, pages' interlocks, owners' locks | see below |
| `kern/PoolGrow.tla` | growing a pool (`pool_grow`): two callers that may sleep, growing one at a time with the lock dropped, and two that may not, growing beside such a grower with the lock held ([UVM internals](UVM-internals#growing-a-pool-and-when-a-get-that-may-not-sleep-fails)) | a caller that may not sleep fails only when its own backing call failed; at most two backing calls at once; `PR_GROWING` cleared only by the thread that set it (Safe); every caller returns, and with memory to spare every one gets an item (Done, AllGot).  Fails when a no-wait caller is refused while another grows and when the one growing beside clears the flag |
| `net/VapDeliver.tla` | a frame handed to an 802.11 vap's interface through its per-CPU input queue (`ieee80211_vap_deliver_data`, `if_get_byindex`, `if_percpuq_enqueue`) while `if_detach` runs ([Wi-Fi and net80211](Wi-Fi-and-net80211#frames-into-the-network-stack)) | Taken (no reference on a destroyed target), Queued (nothing queued on a queue that is gone), Quiet (no input routine after the detach returned), Drained, Ends; each guard of the teardown has a failing variant |
| `net/VapDestroy.tla` | a vap destroyed while its management timer, its state tasks and a raw-frame writer may still be at work (`ieee80211_vap_detach`) | NoUse (nothing looks at the freed vap), Ends; fails without the halt, the drain or bpf's wait, and with the halt before the stop |
| `kern/CalloutTime.tla` | callouts scheduled for a time (`callout_schedule_ns`, `callout_softclock`): per-CPU trees keyed by deadline plus slack, one clockintr event per CPU, threads on any CPU scheduling, a soft interrupt that takes, runs with the lock given up between callouts, and rearms ([timer plan, layer 2](Plan-high-resolution-timers-and-realtime#layer-2-callouts-and-sleeps-due-at-a-time)) | NoEarly (no callout before its deadline), Covered and ArmedTrue (with no soft interrupt pending or running, the event is due by every deadline plus slack on the tree); both `KASSERT`s.  Variants `noarm` and `stalemin` break Covered, `norecheck` NoEarly.  `CalloutTime_rt.cfg` adds realtime callouts and clock steps: RtNoEarly (no realtime callout before the clock reads its deadline) and KeyedByBase (keys follow the CPU's boot-time base); variants `norebase` and `noshift` break them, `norearm` Covered ([Callouts on the realtime clock](Time-timers-and-scheduling#callouts-on-the-realtime-clock-aibsd)) |
| `kern/TickIdle.tla` | idle CPUs without a tick (`kern_clock.c`, `kern_clockintr.c`, `kern_timeout.c`): CPUs tick, stop and wake, the tick count raised by ticking CPUs or computed from the time when none ticks, tick callouts scheduled onto stopped CPUs from anywhere, the last CPU to stop bounding its sleep (a quarter of the counter's wrap at the width it is read with, capped at an hour, or a second while adjtime(2) or NTP needs each second), reads of the coarse clocks catching up while no CPU ticks ([timer plan](Plan-high-resolution-timers-and-realtime#idle-cpus-without-a-tick)) | Monotone and NotAhead (the count), NoEarly and Covered (tick callouts on a stopped CPU's wheel), WindupBound.  Variant `stalebase` (no catch-up before a schedule) breaks NoEarly, `nopull` Covered, `nobound` WindupBound, `countinc` (add instead of raise) NotAhead.  Assumes the time comes from a counter that does not count these ticks, which `tc_retire()` makes true |
| `kern/TcScale.run.c` | a timecounter delta turned into time (`tc_mul128`, `bintime_add_tc_delta`): the 64-bit product while it fits, the full 128-bit one beyond, the 32-bit-CPU path of four partial products, checked by running against a 128-bit reference: edge operands in all combinations, the scales of real counter frequencies with deltas around the 64-bit limit, random operands ([timer plan](Plan-high-resolution-timers-and-realtime#idle-cpus-without-a-tick)) | the result equals the reference for every scale, delta and starting time tried; fails when the 64-bit product is kept for large deltas |
| `dev/VconsDraw.tla` | a virtual console drawn from a soft interrupt when its text changes (`vcons_dirty`, `vcons_softintr`, `vcons_halt`, resize and font loads): writers counting changes, a token for the drawing on its way, the callout that brings it back a frame later, tear-down ([timer plan](Plan-high-resolution-timers-and-realtime#timers-only-while-there-is-something-to-time)) | Exclusion (one drawing at a time), Alive (a taken token has its step in flight), NoStrand (no change left with an idle token), NoKickDead, Gone, AllDrawn, TornDown.  Variants `norecheck` and `checkfirst` break NoStrand and AllDrawn, `notoken` Alive, `nowait` NoKickDead |
| `dev/VconsDrawBarrier.c` | the store-then-load pair under that token (the writer's count before its look at the token, the drawing's token before its second look at the count), with a store buffer (C, checked with CBMC); the same pair guards the protocol timers' tokens | a change is never left with nobody to draw it given `membar_sync()` on both sides; fails without |
| `kern/ClockIntr.tla` | per-CPU clock interrupt queues (`kern_clockintr.c`): threads on any CPU schedule and cancel, a one-shot timer only its CPU programs, kicks between CPUs, late and spurious interrupts, callbacks that ask to run again ([timer plan, layer 1](Plan-high-resolution-timers-and-realtime#layer-1-clock-interrupt-queues)) | Covered, ArmedCovers (a `KASSERT` at the end of dispatch), NoEarly, CancelSticks (below) |
| `kern/PszDefer.tla` | deferred frees after a grace period (`pserialize_defer`, the reclaimer `psz_defer_thread`): readers entering and leaving read sections on every CPU, writers unlinking objects at any time and queueing them on their CPU, the reclaimer taking every queue, waiting for one high-priority cross-call and freeing the batch ([Reading without locks](Reading-without-locks)) | Safe (no reader holds a freed object), TypeOK (an object is not both reachable and freed, and in one batch at most), Done (every unlinked object is freed).  Mode `nowait` (no grace period) breaks Safe, `join` (objects queued during a grace period join the batch in flight) Safe, `stale` (a quiescent point from before the grace period counted for it) Safe |
| `kern/PszDeferKick.tla` | the wakeup and barrier side of the same (`psz_defer_kick`, `psz_defer_wake`, `pserialize_defer_barrier`, `pserialize_defer_start`): pushes, the kick and its softint, the reclaimer's clear, per-CPU take, run and generation count, barriers, callbacks pushed before the reclaimer starts (`PszDeferKick_boot.cfg`) | BarrierOk (a barrier that returned has seen every callback queued before it run), Done (every queued callback runs), BarrierReturns.  Mode `nokick` breaks Done, `clearafter` (the flag cleared after the take) Done, `plus1` (a barrier waiting for one batch while one is in flight) BarrierOk |
| `kern/PszDeferKick.genmc.c` | the push, kick and take of the same (`pserialize_defer`, `psz_defer_kick`, the reclaimer's clear and take in `psz_defer_thread`) in C11 atomics, checked by GenMC under the C11 model (RC11) and the hardware models IMM and ARMv8 ([weak memory](#weak-memory)) | a callback still queued at the end has a kick pending; a taken callback is seen as it was written.  Fails without either full barrier (the store-buffering pattern of push-then-kick against clear-then-take) and without the release on the push under every model; without the acquire after the take under C11 and IMM, not under ARMv8, which keeps the address dependency the reclaimer reads through |
| `kern/LwpContinue.tla` | an LWP created suspended suspending itself after an unlocked read of its flags, against `lwp_continue()` (`lwp_userret`) ([Reading without locks](Reading-without-locks)) | NotLost: once the continue is done the LWP is not left suspended (below) |
| `kern/ChildList.run.c` | a process's list of children and `p_lastdead`, with the kernel's own functions copied in, over every sequence of fork, exit, wait, stop, continue and `ptrace` calls among three processes ([Threads, processes and tasks](Threads-processes-and-tasks#how-a-process-exits)) | every process is on its parent's list once; the dead come first, in the order of their deaths; `p_lastdead` is the last dead child; `p_nstopchild` counts exactly what `wait` has to report |
| `kern/SchedMigrate.tla` | the run queues while LWPs migrate, change priority, are lent a priority, sleep, are stolen by idle CPUs and lose their CPU to `cpu_xc_offline()` or a processor set (`kern_runq.c`, `kern_synch.c`, `kern_lwp.c`, `sys_pset.c`; [Placement and migration](Time-timers-and-scheduling#placement-and-migration)) | the run queues' contents, counts and locks stay consistent; a migration that `mi_switch()` set out on stays under way until the LWP is on another CPU (NotUndone); an LWP runs in its affinity set once it has switched (Affine); a bound LWP stays; on a CPU that went offline an LWP runs at most once more, if it was already queued there (Online, `_offline.cfg`); every migration under way ends and no lock is held for ever (Ends, `_live.cfg`) |
| `usb/UsbPipeAbort.tla` | a USB pipe's queue against an abort (`usbd_transfer`, `usb_transfer_complete`, `usbd_ar_pipe`): two submitters, the host controller, a timeout task that drops the bus lock inside the controller's abort, and the abort ([USB](USB#aborting-a-pipe)) | Safe: one callback at a time on the pipe, nothing read of a transfer once its callback has begun, a refused transfer never called back, nothing taken off an empty queue; Ends: every accepted transfer ended, also one never started; AbortReturns.  Five variants, one per rule, fail |
| `usb/UsbDeviceReset.tla` | `usbd_reset_device()` done by the bus's event thread, against the device's detach from that thread or another and a second user of the device ([USB](USB#resetting-a-device-with-its-driver-attached)) | Safe, Kept (a reset device is not taken for a new one), Returns, Ends; six failing variants |
| `usb/XhciHalt.tla` | xhci(4) bringing a halted endpoint back, or giving it up, against transfers, aborts, failing commands, the close and the recovery task ([USB](USB#xhci-halted-endpoints)) | Sync: a TD runs only while host and device agree on the sequence state; nothing is put on a ring that is not empty for both sides; nothing runs or is queued after the close |
| `usb/XhciDequeue.tla` | where an xHCI controller goes on after a stopped or reset ring (Set TR Dequeue Pointer, No Op TRBs), with a controller that starts a stopped endpoint by itself | OnlyOurs, AllRun: only what the driver put and No Ops run, nothing of a failed transfer, every transfer put is run or aborted |
| `usb/UsbnetReset.tla` | usbnet's reset with the interface kept against detach, drvctl, ioctls and the stall watchdog ([USB](USB#resetting-the-device-keeping-the-interface)) | nothing reads the softc once freed, every queued reset served, detach finishes |
| `usb/UsbnetRxPipe.tla` | usbnet's receive pipe started anew, against the controller giving the endpoint up, stop, init and detach | no pipe opened over another, none left on a stopped interface, a running interface gets receive transfers again or is stopped; the state callback never arrives after the close |
| `usb/UsbnetStall.run.c` | the stall watchdog's arithmetic (`usbnet_stall_gap`, `usbnet_stall_verdict`), checked by running ([USB](USB#deaf-or-quiet-the-stall-watchdog)) | no verdict on a network where no neighbour stopped answering, whatever is sent and however long the silence; a deaf device found within the stated times |

The models of several threads are written in **PlusCal**, the
algorithm language that translates to TLA+, in a comment at the top
of the file, with the translation below it; a model with one thread
(FreshPage) is written in TLA+ directly.  **TLC** checks them all.

**What ContigSpare shows.**  Memory is a few pages cut into candidate
runs; others allocate and free pages, movable or not, in any order;
several requests search, move pages, set pages aside and wait, in any
order, and a wait may return at any time.  For every such run:

- **Cap**: a request never has more pages than the run it asked for,
  set aside and gathered together, but for a moment under the lock.
- **The reserve rule**: a request keeps no page of an abandoned run
  that it took off the free lists while that left free memory below
  the reserve (asserted at the step that abandons a run).
- **OneAtATime**: pages are gathered for a run only under the lock.
- **Whole**: a request that is served has one whole candidate run,
  every page of which it gathered itself.
- **NoLeak**: a request that has returned has nothing set aside.
- **GaveWay**: a request that met a page of a request with a lower tag
  has nothing set aside from then until it searches again.
- A request does not give up over pages that cannot move after a
  search in which a candidate had nothing against it but another
  request's pages (asserted at the step that reads what the search
  found); and it does not wait for another request over a candidate
  that also has such a page.

And where nothing is in the requests' way but each other (the `quiet`
and `same` configurations), assuming only weak fairness -- a thread
that can run does -- **every request returns**: none waits for another
for ever, none searches for ever, none is kept from searching, also
when all of them are after the same run.  That rests on giving way and
on the order of the turns, and on nothing else.  With enough memory
for all of them at once, every request is also served; that takes a
larger configuration, run by hand.  Not shown: that a request is
served in the end while others keep allocating, which would need a
statement of how fair the others are to it.

**What FreshPage shows.**  What the program has written to a page
stays in RAM (Kept), and once the buffer is mapped for the device the
cache holds nothing of it that is still to be written back (Flushed).
Both rest on the sync at map time (`dma_map_sg_attrs`:
`bus_dmamap_sync` with `PREREAD | PREWRITE`) reaching every page.  The
two ways to break that are rejected: a loader that takes "coherent"
from a segment's stale memory, and no sync at map time.  Its constants
name the code expressions they stand for (`TrustCallerFlag` for the
loader's choice, `SegmentsZeroed` for the caller's segment storage,
`SyncAtMap` for `(attrs & DMA_ATTR_SKIP_CPU_SYNC) == 0`); a second
configuration checks the old loader with a caller that zeroes its
segments.  Where the pmap cleans a page when it enters an uncached
mapping of it (`CleanAtEnter`: aarch64, arm32 with ARMv6/v7 MMUs,
riscv), the program may write at any time once its mapping is
entered; where it does not (older arm32 MMUs),
`FreshPage_mapfirst.cfg` keeps the requirement that the program
writes only after the buffer was mapped for the device
(`WriteAfterMap`).  Assumed, not checked: while the page is mapped
uncached, no cacheable alias of it is written.  The clean after an
uncached entry is removed is not a step of the model; `t_uncached`
checks it on hardware.  `MANIFEST` ties it to both raw loaders, arm's
and riscv's, and to each pmap's clean.  It is written in TLA+ directly: there is one thread, and
the cache.

**What SysctlNode shows.**  Threads each add a child to one parent,
whose array of children moves (and the old one is freed) as it grows,
and later name their child again to create nodes below it.  When the
number comes from the creation call (`sysctl_createv_num`, taken under
the tree lock), nobody reads a freed array (Live) and each thread
holds its own child's number (Named).  The two broken ways are
rejected: the number read from the returned address after the call,
and the address kept and passed as a later `rnode`.  Written in
PlusCal; its constants name the code expressions (`Cap`, the first
array size, 8 in `sysctl_alloc`; `Keep`, which value the caller keeps:
"num", "read" or "addr").

**What WorkDisable shows, and what it cannot.**  For every
interleaving of two queuers, two disablers and the worker, Quiet and
ClaimQueued hold for the order in the code: the queuer claims and then
reads the disable count, the disabler raises the count and then reads
the owner.  The two insufficient orders -- testing the count before
the queue's lock, testing it under the lock before the claim -- are
kept outside the tree as variants that must fail, and do.  But TLA+
treats every store as seen by everyone at once, so it cannot see a
missing barrier.  `WorkDisableBarrier.c`, the first C model, is that
pair with a store buffer: CBMC checks it after `goto-instrument --mm
tso`, and `run-models` runs each C model as it is and with
`-DNO_BARRIER`, wanting the second to fail (it skips C models where
CBMC is not installed).  It shows the barrier is needed and sufficient
for the pattern under one memory model, store buffering; it is a
hand-written pattern, not the kernel's code, and says nothing about
weaker memory models.  A stress test shows the race existed and is gone
on the machines it ran on.  None of the three replaces reading where
the barriers are, which is done as well; on weaker memory models (as
on Arm) the argument rests on the definition of a full barrier, not on
a check.

**What DelayedWork shows.**  (It takes from the callout that
`callout_halt()` waits for a running function; CalloutMove is the
callee-side model that establishes this, and it did not hold before
the callout stayed with the CPU it runs on.)  It walks the four states a claimed
delayed work item has -- IDLE (on the queue or just taken off),
SCHEDULED (callout armed, or fired and waiting for the queue's lock),
RESCHEDULED (fired, to be armed again by its own handler), CANCELLED
(fired, to be let go by its handler) -- and `callout_halt` giving up
the lock while it waits for a fired callout.  Invariants: **Quiet**
(from the return of a disable to its enable: not on the queue, not
running, callout neither armed nor fired); **Shape** (with the lock
free: on the queue only when IDLE and claimed; not IDLE only when
claimed; callout armed or fired only when not IDLE); **NoAssert**.
The code as it is holds all three, about 32 million distinct states in
under a minute.  Two variants kept outside the tree fail, both on
Quiet: a flush that turns a CANCELLED item back into SCHEDULED, and a
cancel that waits for a run in progress only when it found the item
IDLE.  Not modelled: the delay itself (an armed callout may fire at
any time), memory order, more than one queue, rcu work.

**Assertions as a ghost flag.**  NoAssert carries the code's own
assertions into the model: each `KASSERT` becomes a step that sets an
"an assertion failed" flag when its condition is false (the handler
never finds IDLE, a callout is set up only for an IDLE item and
destroyed only when not armed, `mod_delayed_work` takes off the queue
only what is on it), and the flag being clear is an invariant.  That
checks the assertions' truth for every interleaving, not only for the
ones a test run happens to take.

**What HoldReplay shows.**  The disk acknowledges a write once it is in
its cache; the cache reaches the medium in any order at any time, and
wholly at a cache flush; a reset may lose any part of the cache,
acknowledged or not.  The journal commits as `wapbl_write_commit()`
does: log blocks, cache flush, commit header, cache flush, then the
transaction's metadata in place; it takes all metadata written before
the first flush to be on the medium and lets the commit header give
those transactions up.  **Consistent**, checked at every state (the
machine could stop there and replay from the medium): with c the newest
commit header on the medium, the log blocks of every transaction c
still covers are on the medium; the metadata of every transaction c
has given up is on the medium; no metadata of a transaction newer than
c is on the medium.  Results, each in seconds:

| The layer | The journal | Consistent |
|---|---|---|
| keeps every acknowledged write until a covering flush succeeds and writes them all again first on return ("shadow") | unchanged | holds |
| repeats nothing, fails the first flush after a reset | writes again the step it was at and, from its log, the metadata of every committed transaction not given up, then flushes again ("reapply") | holds |
| repeats only the requests in flight | either | fails |
| fails the flush | ignores it (what `wapbl_write_commit()` does with `wapbl_cache_sync()`'s result) | fails |
| fails the flush | repeats only the step it was at | fails |

Not modelled: a medium that comes back changed or is another one (the
identity check), more than one path, a flush that fails for a reason
other than a reset, blocks rewritten with different contents, file
data.

**What RelocTlb shows.**  The relocation side: the owner locked, the
page table entry removed with its modified bit kept with the page, the
other CPUs asked to drop their TLB entries, the dirty state worked out
(`uvm_pagegetdirty`, `pmap_is_modified`), the page copied, the owner
given the new page.  Against it, two or three CPUs each write to the
page: through a TLB entry already marked dirty, without asking anyone;
with an entry not yet marked dirty, by first setting the modified bit
in the page table entry, faulting if the entry is gone; with no TLB
entry, by loading one from the page table entry, faulting if there is
none.  A fault waits for the owner's lock and maps the page the owner
then has.  Invariants: **NoLostWrite** (with the owner's lock free,
every completed write is in the page the owner has), **NoLostDirty** (a
written page is known dirty, or its state is unknown and the pmap has
the modified bit), **TlbCoherent** (once the owner has the new page, no
CPU has the old one in its TLB unless it is in the handler about to
drop it).

The model's CPUs answer the request first and drop their entries
afterwards, as x86's `pmap_tlb_intr` does.  All three invariants hold,
in seconds, when `pmap_page_protect()` returns only after each other
CPU has answered -- dropped its entries, or is in its handler about to
and uses nothing meanwhile -- which is what `PMAP_PAGE_PROTECT_SYNC`
declares and relocation requires.  A variant in which such a CPU can
write between its answer and its drop fails NoLostWrite (kept outside
the tree).  What the model does not check, and what rests on reading
the handler: that the handler, and whatever can interrupt it, touches
nothing through user mappings in that window.  Three
abstract pmap behaviours, kept outside the tree, fail NoLostWrite and
TlbCoherent: the CPUs are asked and not waited for; they are asked
later, as by a deferred update; they are asked and waited for before
the page table entry is removed, so one loads the entry again.  A
fourth, dropping the modified bit when the entry is removed, fails
NoLostDirty, kept to show that invariant can fail.  Not modelled: more
than one mapping, memory order, read-only mappings, the page's cache
mode, CPUs not running the address space; the x86 shootdown protocol
itself is the next model.

**A caller's model takes from the callee exactly what the callee's
model establishes.**  RelocTlb first assumed that the other CPUs had
*dropped* their entries; what x86's code provides is "dropped or
unable to use them", and the model was brought in line with that.

**What TlbShoot shows.**  `x86/TlbShoot.tla` is the shootdown protocol
itself (`pmap_tlb_shootnow`, `pmap_tlb_intr`): one mailbox for the
machine (`pmap_tlb_packet`, pointing at the packet on the initiator's
stack) taken by compare-and-swap, a count of CPUs still to answer
(`pmap_tlb_pendcount`), and a done bit in the initiator's packet.
Three CPUs each issue one or two requests to some of the others while
answering theirs.  About 7 million distinct states for two requests per
CPU, a minute and a half:

- **Covered**: when an initiator returns, each target has dropped the
  named entries or is in its handler with a copy of that request.
- **NoAssert**: a handler never finds the mailbox empty, the count at
  zero, or a packet whose initiator is no longer waiting for that
  request; an interrupt is never sent to a CPU that still has one
  pending (two would become one and an answer would be missing); an
  initiator never meets its own earlier packet in the mailbox.
- **Returns**, a liveness property: every initiator returns, none
  waiting for the mailbox or the done bit for ever.  It is the first
  liveness property checked here, and it needs the fair form of the
  algorithm.

Three variants fail and are kept outside the tree: the done bit set
before the mailbox is cleared (the code's comment says the order
matters; the model shows why: the initiator can come back and find its
own old packet); an initiator that does not wait for the done bit; a
mailbox taken by a test and a later store instead of compare-and-swap.
Not modelled: packet contents beyond which request it is, the
initiator's own TLB, the per-CPU packet a request is gathered in, lazy
TLB state and a pmap's CPU sets (which CPUs are targets is taken as
given), Xen, and memory order (the code relies on x86's there and says
so).

**What MemType shows.**  The setter tests for managed mappings under
the page's lock (`page_is_mapped`, `pp_lock`), then changes the
direct-map alias, then records the new mode with the page
(`page_set_code`); `pmap_enter()` gives a new mapping the mode it finds
recorded, read without a lock.  Invariant **OneType**: a managed
mapping of the page has the type of the page's direct-map alias; and
**KOwn**: the owner's kernel mapping has the alias's type whenever no
change is in progress.  It
holds, in seconds, when a change and a `pmap_enter()` of the page
exclude each other as wholes -- what the function's contract ("the
pages must not be mapped") has to mean, and what its callers provide by
owning the pages -- and fails for a mapper that does not keep the
contract, and (KOwn) for a change that leaves the owner's kernel
mapping as it was (both kept outside the tree).  An encoding that kept mappers out
only while the type was being changed also fails: a mapper that read
the mode before the change and enters its mapping after it has the old
type.  So the contract covers the whole `pmap_enter()`, from the mode
it reads to the mapping it enters.

A second configuration in the tree, `MemType_guard`, is not what the
code does but the known way to make the pmap enforce the contract
itself: the test for mappings also marks the page as changing under
`pp_lock`, the mark comes off when the change is done, and
`pmap_enter()` reads the mode under `pp_lock` (which it takes for the
pv entry anyway) and fails while the mark is set, for its caller to try
again.  It holds without the callers' help.  Not modelled: the split of
the direct map's large page, the shootdown of the alias, the cache
flush, further kernel mappings changed with the page.

**What WorkFlush shows.**  **Flushed**: everything that was on either
ready list or running when the flush was called has run to its end when
the flush returns, a work item that puts itself back included; and
**Returns** (liveness): every flush returns.  About 194 thousand
distinct states, in seconds.  Two variants fail and are kept outside
the tree: the marker work item (it holds with no delayed work and fails
as soon as there is some), and waiting for one more batch even when one
is in progress.  The model lets other threads in at a few points where
the code keeps the lock, so it is harsher than the code.  Not modelled:
delayed work still waiting for its delay, RCU work waiting for a grace
period, cancelling, a flush from the worker itself, the end of the
queue.

**What RcuWork shows.**  **NoAssert**: an item is taken only off the
list it is on; the callback finds its item claimed and waiting; one RCU
head is never handed over twice; when a waiting cancel returns the item
is on no list, not running, with no callback outstanding; no run starts
while a disable is in force whose cancel has been done.  **Shape**, and
**Returns** (liveness).  About 5 thousand states.  Three variants fail,
kept outside the tree: taking a waiting item off the list of work to
run (where it is not), a waiting cancel that does not wait for the
callback, and a callback that queues a disabled item.  Not modelled:
memory order (WorkDisable and its C harness cover it), more than one
item, the end of the queue.

**What HoldPaths shows.**  The counterpart of HoldReplay: that one says
which writes must be kept, this one who can still run.  Paths reset and
come back with our device or another behind them; writes are held while
no path is usable; a page daemon takes clean pages; a restorer looks at
a returned path and lets it be used.  **NoAssert**: nothing is sent to a
device other than ours.  **Resumes** (liveness): once the paths stay up,
the held writes go out and every writer finishes.  It holds with one
path or two given three things, each of which fails when taken away
(variants kept outside the tree): the restorer's code cannot be paged
out (its code is clean pages read from the very disk that is held, so
it is the page daemon's first choice and cannot be read back; with two
paths this bites only when both were down at once); it has memory set
aside that writers cannot take; and it checks who answers on a path
before using it.  Not modelled: more than one disk, the page daemon's
own progress for other devices while this one is held, time limits
after which holding gives up.

**What CalloutMove shows.**  **NoAssert**: when `callout_halt()`
returns the function is not running, and there are never two
invocations at once; **Returns** (liveness).  About 150 states.  One
failing variant is kept outside the tree: moving the callout to the
scheduling CPU regardless of a running function.  Not modelled: the
wheel and times, bound callouts, the destination lock being busy, the
interlock dropped while waiting, non-MP-safe callouts.

**What WwMutex shows.**  Three contexts of different ages over two
mutexes taken in opposite orders (the oldest takes 1 then 2, the
middle one 2 then 1, the youngest 1) and a thread without a context on
mutex 1: **NoAssert** (one owner at a time), **NoStarve** (while a
thread without a context waits, at most one waiting context gets the
mutex before it), and **Finish** (every thread gets through: none
sleeps on an unlocked mutex, none waits for itself, no two wait for
each other; liveness).  The model follows the four rules of the
compat layer's ww_mutex
([compat layer](Linux-compatibility-layer#design-notes-per-api)).
Variants kept outside the tree fail: waiting contexts that never look
at a new owner (two wait for each other), no count of the
context-less waiters (NoStarve), waiting contexts that wake only for a
hand-over.  Not modelled: the interruptible variants, trylock.

**What CpuFreq and CpuFreqPick show.**  The inputs (load, policy,
requests) change under one lock, and one thread sets the rate without
it.  **Settled**: whenever the thread sleeps and nobody is about to
wake it, the hardware runs at the rate that follows from the inputs as
they are -- a rate the administrator fixed is not set aside by the
load, and a floor or a ceiling is honoured; and **Quiesce**
(liveness): that state is reached.
Variants kept outside the tree fail: the kick flag taken down after the
resolve instead of before (a tick's kick is lost), and a policy change
that sets the rate itself.  `CpuFreqPick.c` checks the arithmetic with
CBMC for every input: the rate picked is one of the rates, under the
ceiling, enough if any is and the lowest such; the busy share stays in
range, and every interval from 0.1 ms on moves it; without the stop at
the ceiling it fails.  It also checks `cpufreq_range`: the range is
within what the hardware can do; not above the ceiling if the hardware
can go that low; not below the floor as far as the top allows; the
whole range when left alone; one rate for the policies other than
`auto`; an allowed fixed rate is given as it is.  Not modelled: several
CPUs, the holds, a set function that fails.

**What CpuFreqSleep shows.**  Two CPUs of one domain, two suspends
(each of which may stop early, a device having refused), changes of
what is wanted, and readers of the rate, in any order.  **Safe**:
nothing is written to or read from a CPU whose hardware is not on
again.  **Settled**: whenever the thread sleeps with nothing on its
way, every CPU holds what is wanted.  **Ends** (liveness): that state
is reached and stays.  The model also has a refused rate's wait and
its end, a timer, and the limit changing after a refusal: Settled holds
whenever the thread sleeps for anything but the refused rate itself,
and the earlier rule (every rate waiting after a refusal) fails it.
Four variants kept outside the tree fail: a
thread that does not look at the suspend count (it writes to a CPU not
yet on), a suspend that does not wait for the driver to empty (a write
under way lands after the sleep), a resume that marks nothing gone
(the hardware never gets the rate again), and a flag where the count
is (the first device back lets the thread at the others).  Not
modelled: a set the driver refuses, the domain going away
(CpuFreqGone), the load (CpuFreq).

**What CppcRates checks, and why by running.**  For each set of
levels: at least one rate and no more than the list holds; ascending,
none twice; the first the lowest level's rate, the last the highest's,
the nominal level's among them; and for each rate, the level asked for
is a level the processor has that runs at exactly that rate.  CBMC
does not decide the 64-bit divisions by a divisor it must take as
unknown in reasonable time, at any width tried, with its own solver or
z3.  So the check runs instead: every set of levels up to 64 for 29
nominal frequencies picked for the rounding cases, and 20 million
random ones at full width.  Exhaustive over a small range plus random
beyond is weaker than a proof, and is the fallback only where the
solver gives out.

**What VioifDetach shows.**  The device raises queue interrupts and
completes a control command until it is reset; a handler schedules the
queue's soft interrupt; a control client and the network console use
the device; detach runs its steps.  **Safe**: no soft interrupt runs on
freed queues or a detached interface, none is scheduled after it is
disestablished, no interrupt handler reads a freed ring, and no queue
register is written after the child detach.  **Ends**: the command and
the detach both finish.  Each step's place in the order is shown by a
variant kept outside the tree that fails: no drain of the control
command (one sent after the reset waits for good); the interface, or
the queues, gone before the soft interrupts (one pending since before
the reset runs on them); a queue freed with the full `virtio_free_vq()`
after the child detach (it writes queue registers through a transport
without its queue table); the queues freed before the child detach (an
interrupt raised before the reset reads a freed ring); the network
console deregistered after the child detach.  The console's printer
looks at the driver, takes the send lock, looks again and sends as
separate steps; no call goes through a cleared driver, and clearing
before taking the lock fails, as does either half of the fix alone.

**What NfsRootPath shows.**  Instances of the root's interface detach
and attach one after another; an attach is reported before the
interface has an index or a link address; another adapter may take a
gone instance's name.  **Consistent**: the path is never an interface
that is gone and whose detach hook has run.  **OnlyPath**: the root's
address never goes to another adapter.  **Ends**: the root ends on the
instance that stays.  Variants kept outside the tree fail: adding the
address by name without looking at the interface again (an instance
that goes during the link wait, and an adapter that takes its name,
get the root's address); a take that does not look at the interface
again under the lock (it takes one whose detach hook has run); and a
look that finds nothing and schedules no next one (an attach whose
link address was not there yet is never found).  Not modelled:
userland configuring the interface meanwhile (the same look refuses
it), policies taking another interface.

**What CpuFreqGone shows.**  **Safe**: nothing touches the domain once
it is freed, and no tick asks for a soft interrupt that is gone.
**Placed**: a request is on the domain's list only while the domain is
registered, and on the waiting list only while it is not.  **Ends**
(liveness).  Two variants fail and are kept outside the tree: no
barrier, and the soft interrupt taken away before the barrier.

**What ClockProLock shows.**  Three kinds of thread take the locks:
a fault that hands a page to the policy with its object locked, shared
or exclusive (`uvm_pageunlock`, `uvmpdpol_pagerealize`, and the
rotation of the new-page queue, which moves another page's bit); the
page daemon selecting a victim, which takes the policy's lock and a
page's, then, with the policy's lock released, may sleep for the
owner's lock; and a thread taking two pages' locks in address order
(`uvm_pagelock2`).  For every interleaving: no deadlock; no thread
takes a lock it holds; the policy's lock is never taken with a page's
lock held; nobody sleeps for an owner's lock while holding the
policy's lock or a page's (nor, but the page daemon, another owner's);
every thread ends with all locks released.

The rule it rests on: **code reached with the policy's lock held, and
possibly a page's and an owner's lock too, may only *try* further
locks** -- `mutex_tryenter` on a page's interlock,
`uvmpd_tryownerlock` for the owner, which tells "the caller already
holds it as writer" (not to be released) from "taken now" -- **and
must not release the policy's lock to wait**.  Three variants that
break the rule are kept, and each is rejected for its own fault:
sleeping for the owner's lock (the owner may be the object the caller
has locked: a lock taken against itself); taking the policy's lock
again with a page's lock held (the order everyone else takes the
other way round); waiting for a second page's lock (a deadlock
against `uvm_pagelock2`).

Page interlocks are initialized `MUTEX_NODEBUG` (`uvm_physseg.c`), so
LOCKDEBUG sees no lock order that involves them; for those orders a
model is the only check there is.

### A stale snapshot across a dropped lock

Three models show the same pattern from different sides: a thread reads
shared state, the lock is not held (or is dropped) for a while, and
the thread then acts on what it read.

**ClockIntr.**  A CPU's clock interrupt runs its due events with the
queue lock dropped around each callback, and then programs its timer
for the earliest event left.  Meanwhile other CPUs may schedule
events on its queue, and they do not kick a CPU that is dispatching,
because it rearms at the end anyway.  That promise holds only if the
rearm reads the head **after** the last callback.  The variant
`stalerearm` rearms for the head as it was when the dispatch last
took an event off the queue: an event another CPU put in front
meanwhile is neither kicked for nor rearmed for, and with no tick
the CPU sleeps past it (Covered fails).  The other three variants
each drop one rule of the code -- no kick from another CPU (Covered),
no comparison of the head's time with the clock after a spurious
interrupt (NoEarly), a callback's request to run again honoured after
a cancel (CancelSticks) -- and each fails its property.  Covered is a
property of the whole system ("a CPU at rest with events is covered by
its timer or by an interrupt or kick on its way"); ArmedCovers is the
part of it one CPU can check about itself, and is a `KASSERT` at the
end of every dispatch.

**LwpContinue.**  `lwp_userret()` reads the LWP's flags without
locks, then takes `p_lock` and the LWP lock to suspend itself;
`lwp_continue()` clears the suspend flag under both locks and wakes
the LWP only if it has already suspended.  The model has one lock for
both (both sides take both), the unlocked read as a step of its own,
and checks NotLost: once the continue is done, the LWP is not
suspended.  Without the second look at the flag under the lock
(`norecheck`), the continue that lands between read and lock is lost.

**TickIdle.**  Here the snapshot is a count, not a flag: a stopped
CPU's callout wheel keeps the tick count it had when it stopped, and
a tick callout is due a number of ticks after the wheel's count.  A
schedule onto that wheel, from any CPU, first brings the count up to
the time under the wheel's lock.  The variant `stalebase` schedules
against the count as it stood: the callout is due *n* ticks after a
count the time has left behind, so it runs early (NoEarly fails).

The general rule: what a decision depends on is read again under the
lock it is acted on under, or the design shows -- in the model, as a
property -- why the old value is still good.  Unlocked reads are
usually justified for one direction of change only
([Reading without locks](Reading-without-locks)).

## Keeping a model true to the code

A model that no longer describes the code proves nothing about it.
Three things hold the two together, and a fourth is planned:

1. **`MANIFEST`** names the functions each model describes and records
   the SHA-256 of each function's text (from the line before the name,
   as style(9) writes definitions, to the closing brace).
   **`check-sync`** fails when one has changed since the model was last
   checked against it.  Then the change is read, the model brought in
   line and run, and the new text recorded with `check-sync -u`; a
   change that leaves the model's steps as they are (a comment, a
   counter) needs only the last step.
2. **Invariants are asserted in the code** where they can be
   (`KASSERT`), under the same names in a comment where they cannot, so
   the kernel's own tests exercise the same claims.  ContigSpare's cap
   is a `KASSERT` in the driver; PoolDrain's two invariants are
   asserted in the drain thread.
3. **The model's labels follow the code's steps**, and its header says
   which label is which step.  Each constant names the expression in
   the code it stands for; where the code tells two values apart (two
   reserve levels, two timeouts), so does the model.
4. **Planned: traces from the code replay in the model.**  Probes at the model's
   linearization points log each step with the variables it changes
   and a sequence number taken under the lock that orders the step;
   TLC then searches for a behaviour of the model that matches the
   trace event by event (Cirstea, Kuppe, Loillier and Merz, 2024,
   "Validating Traces of Distributed Programs Against TLA+
   Specifications", arXiv preprint).  A trace that no behaviour matches
   shows where code and model part, as the longest prefix that does.
   Probes that log only event names let the checker fill in values
   freely and accept traces that are wrong, so they log the values.

A model will count as **in sync** with its code when both hold: its
`MANIFEST` hashes match, and traces from the code replay in it.  At
present the hashes are the only check.  Hashes detect that the code
changed, not that it diverged from the model; a trace would detect the
divergence, also in code the hashes do not cover.  The plan for it is
[Roadmap Q2](Roadmap#phase-4--depth), 1(f).

**How `check-sync` finds a function.**  It takes the first line of the
file that begins with the function's name and an opening parenthesis,
and hashes the text from the line before it (the return type, as
style(9) writes definitions) to the first closing brace in column one.
A function written another way is reported as not found, which fails
the check as well.  `check-sync` also refuses a PlusCal model whose
translation is missing, since TLC would find none of the names its
configurations check.

**What a matching hash means**: that nobody has changed the function's
text since the model was last checked against it.  It does not mean
that the model was right then, and it does not cover macros,
constants, structure fields, or the functions the listed ones call,
unless those are listed too.  A changed comment fires it as well, so
what the reviewer looked at before renewing the hash is worth more than
the new hash.

The diagram shows what happens to a model when its code changes; the
branch "no" is a person's judgement, and
nothing checks it.

```mermaid
flowchart TD
    %% level: 2. Parent: the list of diagrams (Diagrams). Children: none.
    %% read: tests/models/check-sync, tests/models/run-models
    C["a function in sys/ changes"] --> S["check-sync compares its hash with MANIFEST"]
    S -->|same| R["run-models"]
    S -->|differs| Q{"does a step of the model change?"}
    Q -->|yes| M["bring the model in line; run it and its broken variants"]
    Q -->|no| N["say what was looked at"]
    M --> U["check-sync -u"]
    N --> U
    U --> R
```

*Level 2 ([diagrams](Diagrams)).  What happens to a model when the
code it describes changes?*

**Where the model is not the code** is listed in its header.  For
ContigSpare: candidate runs do not overlap (the code's do); the
unlocked look at a candidate and the taking of its pages are one step;
the unlocked look sees a page as it is (the code can see a page just
allocated before it has an owner); the aggressive loop is absent.  Each
such line is a place where a fault could hide from the model, and a
reason for a test or an assertion there.

**`run-models`** chooses the checker by the file name:

| File | Checked by | Must hold | Must fail |
|---|---|---|---|
| `X.tla` with `X.cfg`, `X_*.cfg` | TLC, one run for each `.cfg` | its invariants and properties | broken variants, kept outside the tree |
| `X.c` | CBMC, stores delayed in a store buffer (`--mm tso`) | as it is | with `-DNO_BARRIER`, or each variant it names (`Variant NO_X breaks: property`) |
| `X.seq.c` | CBMC, one thread | as it is | the same |
| `X.sc.c` | CBMC, threads taking turns under a lock (sequential consistency) | as it is | the same |
| `X.genmc.c` | GenMC under RC11, IMM and ARMv8 ([weak memory](#weak-memory)) | under all three | each `NO_...` variant under at least one |
| `X.run.c` | compiled with the host's `cc` and run | prints "ok" | with `-DNO_BARRIER` (for CppcRates, a list that repeats a rate) |

The C models carry their broken variants with them, and every run
shows again that they fail; those of the TLA+ models lie outside the
tree and are not run with the suite.  Without CBMC, GenMC (`GENMC`) or
the TLA+ tools (`TLA2TOOLS`) the models of that kind are skipped.
Models run as parallel jobs, the longest first; given model files as
arguments, `run-models` runs only those, and with `RUN_MODELS_CACHE`
it skips a model that passed with the same files in its directory and
the same checkers.  The pre-push run uses both: it selects the models
whose functions lie in a changed file (by `MANIFEST`) and keeps the
cache ([System tests](System-tests#the-automated-run)).

**Reading a result.**  TLC reports, for instance, "878470 states
generated, 388767 distinct states": steps taken and different
situations met.  A sudden drop in the second number after an edit
usually means that a guard now blocks part of the model, and
everything holds because little happens.

## Rules for writing one

- **Before writing one, answer four questions**: who can act (each
  thread, interrupt and device, and whoever tears the object down)?  At
  which steps can another see a half-done change?  What do the layers
  below promise, and what shows that they keep it?  What is left out,
  and which test or assertion covers it instead?  The answers to the
  last go into the model's header beside "Not modelled".
- **Small configurations.**  A few pages and two threads are a bet
  that a fault which needs many threads also shows with two or three,
  not a proof; they keep each model quick.  A configuration that needs
  long is run by hand when the model changes and is not kept in the
  tree.  A second small configuration with other numbers costs less
  than one large one.
- **Safety needs only the steps; liveness needs fairness.**  "Nothing
  bad happens" holds whatever the scheduler does; "every waiter
  returns" holds only if the model says that a thread that can run
  does run (`fair` processes).  A model without a liveness property
  says nothing about a lost wakeup.
- **`await` is stronger than `cv_wait`.**  A step `await condition`
  goes on whenever the condition holds; code sleeps until somebody
  wakes it.  A protocol that depends on *who* is woken needs the
  sleepers as a variable of the model.
- **Model the steps at which other threads can see a change**: each
  lock taken and released, each sleep and wakeup, each published
  value.  Ghost variables hold what a property needs to say and the
  code does not keep.
- **Bounds in the configuration only.**  A limit on how often an actor
  acts (a maximum number of enqueues, a number of rounds) is a constant
  set in the `.cfg` file, never a test inside the actor's loop, so a
  trace configuration can lift it to the length of a real run, which a
  bound inside the loop would cut short.
- **Make sure each property can fail.**  For each property, keep a
  deliberately broken variant of the model that the property must
  reject: nobody gives way; a request gives way but takes the pages
  back at once; no turns; a wakeup left out; the wrong value
  published.  A property that a broken variant passes is not testing
  what one thinks it tests.  These variants are kept outside the tree.
- **C models for CBMC: constant loop bounds, small steps.**  CBMC
  unwinds a loop with a symbolic bound for ever, and proofs about
  products or divisions of 64-bit unknowns are slow, so checked
  arithmetic is written in small 32-bit steps with constant loop
  bounds.
- **Model the protocol, not the bug.**  A model written because of one
  fault covers the whole protocol the fault lived in: every operation
  on the structure, every actor that touches it.  `kern/ChildList.run.c`
  checks every operation on a process's child list, not just the order
  that prompted it; `kern/SchedMigrate.tla` has priority changes, affinity,
  processor-set binding and CPUs going offline beside the migration it was
  written for.  A model as narrow as its bug proves only that the bug
  is gone.  When the code later gains a step (a thread that gives way
  between pieces of work), the model is checked against it and its
  `MANIFEST` entry renewed, and widened where the step is new to it.
- **Re-run the broken variants after every change to the model.**
  Adding a process or a rule can make every variant fail for a new,
  shared reason that hides the fault each was kept for; check that
  each still fails, and for its own fault.
- **Devices: stable and transient states.**  In a model with a
  device in it, each device state is either *stable* (only software
  can leave it) or *transient* (the hardware can leave it on its own:
  a FIFO drains, a command completes, a controller restarts an
  endpoint).  Hardware-initiated transitions are actions of their own.
  From a transient state the driver may issue only operations valid
  in every state the hardware can reach from it, until it
  re-synchronises by reading status or by a reset.  This is
  rely/guarantee between driver and device: the driver relies on the
  device's transitions and guarantees operations valid in all of
  them.  Each such model keeps a failing variant in which a driver
  step assumes a transient state persists, such as writing the
  transmit FIFO because it last saw "not full" (Potyondy et al.,
  ASPLOS 2026, "Rage Against the State Machine: Type-Stated Hardware
  Peripherals for Increased Driver Correctness").  Kernels built with
  `DIAGNOSTIC` are to check the same rules at run time
  ([Backlog](Backlog#testing), device protocol monitor).

## Weak memory

The TLA+ models assume one global order of events: every thread sees
every step in the order the model takes them.  Lock-free code does not
live in that world.  A CPU may let its own later load pass an earlier
store still in its store buffer, and other CPUs may see two stores in
different orders; whether a barrier is in the right place, or needed
at all, depends on the memory model of the language and the hardware.
So the barrier side of a lock-free protocol is checked as C under
those models, by a stateless model checker that explores every
execution each model allows.

A `*.genmc.c` model is the code's shared accesses written in C11
atomics, with the barriers as fences, checked by GenMC under the C11
model (RC11) and the hardware models IMM and ARMv8.  NetBSD's
`atomic_cas_*` and `atomic_swap_*` imply no ordering (atomic_ops(3)),
so they are relaxed read-modify-writes; `membar_sync()`,
`membar_release()` and `membar_acquire()` are `seq_cst`, release and
acquire fences.

- **Fields a barrier orders are relaxed atomics** in these models, also
  where the kernel has plain fields.  GenMC judges ordering only
  between atomic accesses; a plain field takes it out of that judgement
  and hides a missing barrier.  A relaxed store compiles to the same
  instruction as the plain one.
- **Each variant must fail.**  Unlike the TLA+ variants, the broken
  variants live in the model itself, each behind `#ifndef NO_...`
  around the barrier or fence it removes.  `run-models` checks the model
  as it is under all three memory models and each variant under all
  three, and the variant must fail under at least one; a variant that
  changes nothing is reported as a failure, since it tests nothing.
- **What one model allows and another does not is worth recording.**
  Where a variant fails under some models and holds under others, the
  header says why (for PszDeferKick, an address dependency that ARMv8
  keeps and C11 does not), so nobody drops the barrier on the strength
  of the weaker result.

The grace period, wakeups and everything the TLA+ models already cover
stay out; the C model holds only the accesses whose order is in
question.

## The right tool for each part

- **Interleavings** -- who can do what in which order -- in TLA+ (or
  PlusCal), as here.
- **C arithmetic and memory safety** of a small function in a bounded
  model checker over the C itself (CBMC and the like); arithmetic the
  solver does not decide in reasonable time (divisions by an unknown
  divisor) is run instead, exhaustively over a small range and at
  random beyond (`*.run.c`).
- **Barriers in lock-free code** under weak memory in a stateless model
  checker over C11 atomics: GenMC (Apache-2.0/MIT, built on LLVM) is
  the checker in use ([weak memory](#weak-memory)).  Dartagnan is the
  planned cross-check: it takes the memory model as a `cat` file,
  the Linux kernel memory model among them, so the same C model can
  also be checked against the memory model Linux's own barriers are
  written to.
- **Behaviour over time** -- how well a policy does, not whether it is
  right -- in a simulator running the kernel's own code, as
  [pdsim](UVM-internals#running-the-policies-outside-the-kernel-pdsim)
  does for page replacement.
- **The rest by assertion** at run time, in the kernel, and by tests
  on real kernels.

Each kind of checking shows something the others cannot:

| Kind | Shows | Cannot show |
|---|---|---|
| compiler warnings, compile-time assertions | a fault visible in one function or one constant | anything that depends on order or on the caller |
| `KASSERT` (`DIAGNOSTIC`) | that a stated rule was broken in this run | that it holds in other runs |
| unit test in a rump kernel | the logic of real kernel code, quickly, under a debugger | the real mutex and rwlock code (rump has its own), interrupts, the pmap |
| test in a booted kernel | the same with real locks, timers and CPUs | orders that did not occur |
| `LOCKDEBUG` | misuse of a lock that happened: recursion, sleeping with a spin lock held, freeing a held lock | an order that could deadlock but did not |
| KCSAN | two CPUs at one address without marking, when sampled | that a marked access is ordered rightly |
| KASAN, KMSAN | a bad access that was executed | paths not run |
| `HEARTBEAT` | that a CPU or its soft interrupts stopped | why |
| TLA+ model (TLC) | every order of the modelled steps, for the given numbers; with fairness, that waits end | the C code; larger numbers; memory order; what was left out |
| CBMC on C | every input within the loop bounds: arithmetic, bounds, assertions | beyond the bounds; long loops |
| CBMC with stores delayed | a missing store-load barrier on x86-like hardware | weaker hardware |
| GenMC on C11 atomics | every execution RC11, IMM and ARMv8 allow | plain fields taken for ordered ones; the kernel's code itself (the model is a transcription) |
| exhaustive run (`*.run.c`) | every case of a small range, random ones beyond | the full range |
| real hardware | caches, TLBs and devices as they are | why, and how often |

**Choosing a tool:**

| Question | Tool | Why not another |
|---|---|---|
| Can these threads get in each other's way? | TLA+ with TLC | a test shows the orders it met |
| Does this hold for any number of steps, not only up to a bound? | an inductive invariant, checked with Apalache | TLC enumerates states |
| Is this barrier needed, and enough? | GenMC; Dartagnan for other memory models | TLA+ has one global order |
| May the page-table walker still use an entry, or see a table before its contents? | an architecture-level checker: herd7 with its `vmsa` variant, isla-axiomatic; litmus7 to run the same tests on the CPU | TLA+ can only assume what the walker does; GenMC knows no walker |
| Is a parser safe for any input, or arithmetic right for all values? | CBMC on the real function; a fuzzer for long structured input | a model is a transcription |
| Does this arithmetic hold for all inputs? | CBMC; an exhaustive run where the solver gives out | tests miss the corner |
| Is this field always used under its lock? | the compiler's thread-safety analysis | a model does not see the thousandth caller |
| A race that needs a rare schedule | controlled, seeded scheduling | a stress loop cannot replay it |

The compiler's thread-safety analysis looks at one function at a time
and does not infer what a called function locks: that is declared.
Apalache checks bounded runs and inductive invariants through an SMT
solver; Dartagnan reads LLVM IR, takes the memory model as a file and
unrolls loops to a bound; CBMC's loop contracts replace a loop by an
invariant it proves, so the number of rounds no longer matters.

**Four kinds of question, four tools.**  The choice follows the shape of
the question, not the subsystem:

- **Many actors and the order of their steps** -- threads, interrupts,
  devices, whoever tears an object down -- is TLA+: protocols such as
  detach against open, a request's life cycle, a session's handshake.
- **Memory ordering in C** -- whether a barrier is needed and whether it
  is enough -- is GenMC over C11 atomics, with Dartagnan where a memory
  model GenMC lacks is needed (RISC-V, the Linux kernel memory model).
- **Parsers and arithmetic** -- one function, any input -- is CBMC on the
  function's own text compiled on the host with stubs, which needs no
  test input and copes with functions of about a hundred lines; for long
  structured input (file systems, DWARF, the module loader) a fuzzer on a
  host build scales where CBMC does not, and where a reference exists
  (another libc, a naive version, MPFR) a differential test is cheapest.
  What CBMC proves about a function rests on assumptions about its
  callers: they go into the model's header, each as an assertion or a
  check in the code.
- **Page tables against the hardware** need a checker that knows the
  walker: herd7's `vmsa` variant and isla-axiomatic model translation
  reads, faults, TLB invalidation and its barriers on AArch64, and
  litmus7 runs the same tests on a CPU.  The TLA+ models of shootdown
  and relocation assume facts about the walker ("after the invalidation
  and its barrier, no walk begun before can still fill the TLB", "a new
  table is seen with its contents"); these tools are what confirms them.
  Neither covers RISC-V or x86 paging: there the assumption is written in
  the model's header with the section of the privileged specification or
  of the vendor manual it rests on, and a stress test on hardware stands
  in for the proof.

What none of these sees: that a store must be visible before a device
or system-register write takes effect (interrupts sent as messages), a
wait for work whose function takes a lock the waiter holds (a cross-call,
callout, workqueue or drain under that lock; a run-time checker that
counts such waits as lock-order edges finds the class), assembly, and
whether the model matches the code at all, which only checking traces of
the running code against the model shows.

**When not to model**: with one actor (write a test), for a rule about
many callers (annotate or assert), for the quality of a policy
(simulate), and for a whole subsystem (what is left out is where the
fault will be).

## Modelling plan

Planned unless marked done, ranked by benefit against effort:

1. **The Linux workqueue**: queue, cancel, flush, delayed work and
   disable (TLA+).  The workqueue part is done: queue against
   disable, delayed work, the flush of a whole queue, and rcu work
   (above).  Remaining, in the same style: dma_fence callbacks and wait-any, sync_file, and kthread parking.
2. **K16's hold and replay with WAPBL's commit ordering**, crashes and
   the device's write cache, and who can still run while a device is
   held (TLA+), before any K16 code
   ([Roadmap K16](Roadmap#phase-3--developer-platform-and-buses)).
   Both design models are done (HoldReplay, HoldPaths, above); the
   measurement of which devices lose acknowledged writes on which
   resets is still the prerequisite for code.
3. **Page relocation against TLB coherence**, and the rule that a page
   never has two memory types at once (TLA+), with the x86 shootdown
   protocol it relies on as a second model; ContigSpare stops at the
   copy.  Done: the relocation model (RelocTlb) and the shootdown
   protocol (TlbShoot) and one memory type at a time (MemType), above:
   the item is complete as planned.
4. **dma_resv's lockless readers**: TLA+ for the protocol, a
   weak-memory checker for the barriers ([weak memory](#weak-memory)).
   The TLA+ half is done (ResvWalk).
5. **ww_mutex** wound/wait (TLA+).  Done (WwMutex): two mutexes, the
   cycle `-EDEADLK` breaks, the slow path and context-less lockers.
6. **The vnode lifecycle** under revoke and forced unmount, when K16
   reaches it (TLA+).
7. **Futex** robust mutexes and shared keys (TLA+).
8. **Parsers of untrusted input**: bounded checking (CBMC) of ELF note
   and program-header parsing in exec; fuzzing for libdwarf and
   ctfconvert, later cd9660, msdosfs and the partition readers.
9. **Callouts and tickless timers**, with K9.  Done: halt against
   schedule (CalloutMove), callouts due at a time (CalloutTime), the
   clock interrupt queues (ClockIntr), idle CPUs without a tick
   (TickIdle); the rest of the callouts open.
10. **Turnstiles and priority inheritance**, with K9 (TLA+); open.
11. **Module link sets**: a build-time check over built objects, not a
    model.
12. **Page exchange** in K14's relocation layer: two pages and their
    two owners locked by physical address, against a second exchange
    that crosses the first and against faults that map the pages
    again (TLA+), before any code
    ([Roadmap K14](Roadmap#phase-3--developer-platform-and-buses)).
13. **A driver instance that fails and restarts** (H1): threads
    inside unwound with an error to their callers, calls into the dead
    instance failing, the ledger released, objects handed over before
    the fault still valid, then attach again and replay of the
    interrupted request; a device model (TLA+), before any code
    ([Roadmap H1](Roadmap#phase-3--developer-platform-and-buses)).

### The routine for every model

1. **A variant that must fail.**  Each property has a broken variant
   that the checker must reject, and the variants run with the model
   (above); one that stops failing is a failure of the model.
2. **A fixed bug is put back.**  When a bug is fixed in code that has a
   model, the model is first run with the bug restored and must fail.
   If it cannot show the bug, the model is widened until it can, or its
   header says why the bug is out of its reach.
3. **Then the model is widened** to the whole protocol the bug lived in,
   as the rule "model the protocol, not the bug" says, and the
   "Not modelled" lines of its header are closed one by one: each
   becomes a wider model, a test, an assertion, or a written reason.

Around it: a renewed `MANIFEST` hash carries a line in its commit saying
what was compared; the constants and structure fields a model relies on
are pinned as well as its functions; a function that changes often is
pinned by the region the model covers rather than whole; and the broken
variants of the TLA+ models are to move into the tree, so that a nightly
run sees each one still fail.  After each new model or check, what it
found is counted against what it cost; a kind of check that finds
nothing on code known to be new is not extended.

### Next, by kind of code

The ranked list above continues with these candidates.  For each, what
the protocol must guarantee:

*Process and kernel life cycles* (TLA+ unless said):
- **Stop, continue, suspend, exit, core dump and ptrace** of a process
  with several LWPs, as an exhaustive harness on the real functions:
  every LWP reaches the state its process is in, a continued process
  leaves none stopped, exit and a core dump see every LWP held.
- **Detach against a second detach, open and the device list**: a device
  is detached once, an open either gets a device that stays until close
  or fails, and no reference outlives the softc.
- **Futex queue, abort, requeue and owner death** (a C harness first,
  then TLA+; widens item 7): a waiter is woken, times out or is moved,
  exactly one of them, and holds its reference until it returns.
- **Messages carried by interrupts** -- ipi(9), xcall(9), soft interrupts
  -- (GenMC; herd7 for the interrupt itself): what the sender stored
  before sending is visible to the handler.
- **Adaptive mutex and rwlock words** (GenMC, per release protocol):
  a release publishes the critical section to the next owner, and a
  waiter's bit is never lost.
- **The descriptor table** -- lookup, close, growth -- (GenMC, TLA+ for
  close): a lookup returns a file that stays valid until released, or
  none.
- **Passive references** -- localcount, psref, module hooks, devsw, pool
  cache group lists -- (GenMC, one small TLA+): nothing is freed while a
  reference taken before the unpublication is held.

*Memory management*:
- **Page-table updates against the walker** (herd7, isla, litmus7; about
  ten patterns of a few lines each): publishing a new entry, removing one
  and reusing the page, replacing a valid entry by break-before-make.
- **Page loans and ownership** (TLA+, with compiler lock annotations on
  the fault path): a page has one owner at a time, and a loaned page is
  never written by the lender.
- **Swap slots** (TLA+): a slot is free or held by exactly one owner.
- **amap reference counts** (exhaustive harness on the real file): the
  count equals the number of holders through every split and copy.
- **The modified bit** (TLA+, one variant per pmap): a page written
  through any mapping is seen as modified before its mapping goes.
- **Interrupt entry, IPL and soft interrupts**: a handler never runs
  above its level, and a soft interrupt raised is run.
- **Page daemon wakeups and tickets** (GenMC, then TLA+): a waiter for
  free memory is woken when its ticket is served.

*Storage, network, drivers*:
- **NFS client unstable writes and COMMIT** (exhaustive harness on the
  range functions, then TLA+): data acknowledged as unstable is kept
  until a COMMIT covers it.
- **What a crash or a failed write leaves on an FFS disk with WAPBL**:
  a recording block device in rump that cuts the write stream at every
  point and replays it, with an enumerator of the states; the tool does
  not exist yet, and it is the only check of FFS's write order.
- **One request life cycle for disk drivers** (TLA+, parameterised;
  each driver an instance): submit, complete, time out, reset and detach,
  every request ending exactly once.  The ATA channel's freeze and
  recovery is one instance.
- **wg(4) sessions and handshake**: a key is used only inside its
  session's lifetime, and a session is freed once.
- **The [NFS server's duplicate request cache](The-NFS-server#the-duplicate-request-cache)**: a retransmitted
  non-idempotent request is answered from the cache, not run twice.
- **Neighbour cache, SACK scoreboard, reassembly** (exhaustive harnesses
  on the real source): the data structures stay consistent for every
  sequence of inputs within the bounds.
- **Before the big lock goes**: design models of NFS client requests and
  of route updates and frees, written before that work begins.

*User space and sequential code* (no function of `lib/` or `libexec/`
has a model yet):
- **libpthread's process-shared and robust objects**, then the private
  mutex, condition variable and rwlock with destroy and timeouts (TLA+
  and GenMC, with stubs for `_lwp_park`, `_lwp_unpark` and `__futex`
  written once): a waiter returns once its condition was signalled or its
  time passed, and an owner's death is reported to exactly one next
  owner.
- **A regular-expression matcher**: a specification of some thirty
  lines, run exhaustively over small expressions and subjects against the
  matcher, before a matcher of our own is written.
- **Parsers of untrusted input in the kernel** (CBMC on the real text,
  the same text under a sanitizer on the host, fuzz targets): no read or
  write outside the input and its buffers.
- **Layouts of the 32-bit and Linux structures** (a layout check at build
  time) and **system-call arithmetic** (CBMC): every field where the
  other ABI has it, and no overflow in rounding of times and sizes.
- **ld.elf_so**: the TLS layout (exhaustive harness), park tokens and the
  loader's lock, dlopen and dlclose (TLA+).
- **String functions in assembly**, on every port: exhaustive comparison
  with a specification over small sizes and alignments.

Deliberately not modelled: the whole pmap, the fault path, FFS
allocation, scheduler fairness -- a model small enough to check would
hide the bugs that matter.  Proof assistants are not for whole
subsystems either; they are kept for the few mechanisms that everything
rests on ([Roadmap Q2](Roadmap#phase-4--depth)).

## See also

[Roadmap Q1](Roadmap#phase-4--depth) (verified cores: what is to be
modelled and proved next), [Roadmap Q2](Roadmap#phase-4--depth)
(the lock rules checked by tools: models and proofs of the
primitives, the compiler's thread-safety analysis, run-time lock-order
checking), `tests/models/README`.
