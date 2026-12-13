*Part B6, chapter 6 (The kernel: networking) · previous: [UFS2 between NetBSD and FreeBSD](UFS2-between-NetBSD-and-FreeBSD) · [contents](Home) · next: [Bluetooth over a serial line](Bluetooth-over-a-serial-line)*

# Wi-Fi and net80211

A Wi-Fi driver moves frames to and from a radio; everything between
the radio and the network stack -- finding networks, joining one,
encryption, rate choice, power saving, roaming -- is the 802.11
stack, net80211, shared by every driver.  This chapter explains what
802.11 asks of a host, how FreeBSD's current net80211 is organised,
how it runs on NetBSD beside the older stack the existing drivers use,
and how it is tested without a radio.  Read
[devices and drivers](Devices-and-drivers) and the deferred-work and
callout sections of [Execution contexts and deferred work](Execution-contexts-and-deferred-work#deferring-work)
first; the plan the work follows is [Roadmap N6](Roadmap#phase-2--the-desktop).

## What 802.11 asks of a host

**Stations and access points.**  An access point announces a
network (a BSS) in **beacons**; a station finds it by listening or
by sending **probe requests**, then **authenticates** and
**associates**, after which data frames flow.  Without an access point,
stations form an **IBSS** (ad hoc) among themselves.  Each step is a
**management frame**; a station's view of the exchange is a state
machine -- INIT, SCAN, AUTH, ASSOC, RUN -- and a station that stops
hearing beacons (the **beacon miss** timer) leaves RUN and scans
again, possibly for another access point of the same network
(roaming).

**Frames.**  An 802.11 data frame carries up to four addresses
(receiver, transmitter, and the source and destination behind them), a
sequence number for discarding retransmitted duplicates, and, for QoS
traffic, a traffic class.  The stack converts between 802.11 frames
and Ethernet frames at the interface boundary, so the network stack
above sees an Ethernet-like interface.  Raw 802.11 frames with a
**radiotap** header (rate, channel, signal) are what packet capture
sees and what a monitor or injection tool writes.

**Ciphers and replay.**  WEP, TKIP and CCMP (the cipher of WPA2)
encrypt and authenticate data frames with keys that the supplicant
(station) or authenticator (access point) installs after its
handshake.  TKIP and CCMP number every frame with a **packet number**
and keep the highest seen per key; a frame with a number not higher
is a **replay** and is refused, as is one that fails its integrity
check.  The header fields that the cipher authenticates (its
additional authenticated data) are fixed by the standard, and later
amendments changed them: 802.11n masks the Order bit, so old test
vectors that predate it need their expected frames recomputed.

**High throughput.**  802.11n and 802.11ac add aggregation (many
frames in one transmission, acknowledged together), wider channels
and several spatial streams; which rates and widths may be used
depends on both ends' capabilities, on **rate control** (choosing the
rate from loss feedback), and on the **regulatory domain** (which
channels and powers a country allows).

## net80211: a radio and its virtual interfaces

FreeBSD's net80211 separates the radio from the interfaces on it:

- **`struct ieee80211com`** ("the com") is the radio: one per device,
  with the driver's methods, the channel list, the scan state, and
  the **com lock** that serialises most of the stack.
- **`struct ieee80211vap`** is a **virtual access point**: a network
  interface (`wlan0`) on the radio, in one mode -- station, access
  point, IBSS, monitor, mesh, WDS.  A radio can carry several, for
  example an access point and a monitor.  Each vap has its own state
  machine, node table view, keys and `struct ifnet`.
- **Nodes** (`struct ieee80211_node`) are the peers: the access point
  a station is joined to, the stations an access point serves.

Around them sit pluggable modules: ciphers, rate control (AMRR,
RSSADAPT), scan, regulatory domains, the access-point and mesh code.
The stack does its slow work -- state changes, scans, resets -- on
**task queues**, and its timers are **callouts tied to the com lock**.

A vap is created by **cloning**: `ifconfig wlan0 create wlandev <radio>` names the radio it goes on.  That needs a clone with arguments, which
the network core provides (`SIOCIFCREATEARGS` with a length and a
user address, for cloners declared with
`IF_CLONE_WITH_ARGS_INITIALIZER()`; a name without a unit gets the
lowest free one).  A radio that goes away takes its vaps with it, so
an owner that destroys its own clones shuts out other creators and
destroyers meanwhile (`if_clone_enter()`/`if_clone_exit()`,
`if_clone_destroy_ifp()`).  A vap shows the radio's errors as its own
through `if_stats_extra`.

## Two stacks in one kernel

The net80211 that NetBSD's drivers use predates 802.11n: no vaps, no
high-throughput support, no rate-control or regulatory framework.
FreeBSD's current stack has no layer for the old driver interface, so
both stacks are in the tree while drivers move one by one
(`sys/net80211/README`):

- the **legacy stack** lives in `sys/net80211/legacy`, config(5)
  attribute `wlan_legacy`; its sources are named `legacy_*.c` and its
  global symbols renamed at compile time
  (`ieee80211_legacy_names.h`), and its users include
  `<net80211/legacy/...>`.  Nothing else changes for the existing
  drivers;
- the **current stack** is attribute `wlan`, with options
  `IEEE80211_DEBUG`, `IEEE80211_SUPPORT_MESH`, `_SUPERG` and `_TDMA`.

Each driver depends on one attribute, so a kernel can carry drivers
of both kinds; every kernel configuration builds as before, its
drivers on the legacy stack.  No configuration selects `wlan` yet, no driver uses it, and its
ioctl interface is not installed for userland: those are the next
stages of the plan.

### How the imported stack is laid out

The stack is an [import](Importing-upstream-projects) in the strict
sense: `sys/net80211/dist` is FreeBSD's tree as `import.conf` lists
it, byte for byte (`vendor verify sys/net80211`), and everything
NetBSD needs goes elsewhere, in this order of preference:

1. **`compat/`**: the FreeBSD kernel interfaces the stack's own files
   use, on NetBSD's -- taskqueue(9), recmutex(9), callouts bound to a
   lock, sbuf(9), percpu(9) for its counters, kmem(9).  config(1)
   puts `ieee80211_compat.h` in front of the files of attribute
   `wlan` only; drivers never see it.  It is written from the
   documented behaviour of FreeBSD's interfaces.
2. **`ieee80211_netbsd.[ch]`**: the operating-system layer, what
   FreeBSD's `ieee80211_freebsd.[ch]` are there -- the wlan cloner,
   sysctl trees, mbuf tags, routing socket events, kauth(9) checks,
   frames to and from the ifnet.  The `.h` is what drivers share with
   the stack, in NetBSD interfaces only.
3. **Replacement and wrapper files**: `ieee80211.c` and
   `ieee80211_radiotap.c` are the dist files with marked changes (the
   vap's ifnet set up NetBSD's way; bpf(9), with raw frames written to
   the radiotap tap sent through `bpf_set_write()`);
   `ieee80211_ioctl.c` includes the dist file and adds NetBSD's
   interface ioctl entry point.  The headers in `sys/net80211` are
   generated wrappers of their dist counterparts (`gen-headers.py`).

The files of attribute `wlan` are compiled with `-fwrapv`, as FreeBSD
compiles its kernel: the stack compares tick counts by subtraction
and relies on signed overflow wrapping.

The kernel services the compat layer stands on are general NetBSD
kernel services: [task queues](Execution-contexts-and-deferred-work#task-queues-and-how-they-differ-from-workqueues),
[recursive mutexes for imported code](Execution-contexts-and-deferred-work#recursive-mutexes-for-imported-code-only),
[callouts bound to a lock](Execution-contexts-and-deferred-work#callouts-bound-to-a-lock),
sbuf(9) (FreeBSD's string buffers, with drains and sections, on
malloc(9), config(5) attribute `sbuf`), per-CPU input queues that
leave counting to the caller, and more mbuf link-layer flags
(`M_LINK8`..`M_LINK11`) and packet tags for 802.11 transmit and
receive parameters.

### Locks, callouts and sleeping

FreeBSD's com lock and node table lock are recursive, and the stack
does enter them again; here they are recmutex(9), everything else a
plain mutex.  A `DIAGNOSTIC` kernel counts where their holder enters
them again (`net.wlan.lock_recursion`).

Callouts tied to the com lock (each vap's software beacon-miss
timer, the DFS timers) are set up with `callout_init_mtx()`, which
takes either kind of lock.  FreeBSD's `callout_drain()` -- stop and
wait for the function -- needs care: a caller that holds the lock
the callout is tied to cannot wait, because the function needs that
lock.  `callout_lock_held()` tells which case applies:

```c
if (callout_lock_held(c))
	(void)callout_stop(c);		/* exact for the holder */
else
	(void)callout_halt(c, NULL);	/* waits for the function */
```

For the holder, `callout_stop()` is exact -- no call follows -- and a
soft interrupt still on its way to the lock is waited for when the
lock is destroyed: `IEEE80211_LOCK_DESTROY()` calls
`callout_lock_barrier()` first.  Whoever holds the com lock must not
sleep, least of all with a timeout: the callouts' soft interrupt that
wants the lock waits, and with it every timer of that CPU
([one soft interrupt runs all of a CPU's callouts](Execution-contexts-and-deferred-work#one-soft-interrupt-runs-all-of-a-cpus-callouts)).
FreeBSD's `mtx_sleep()` on the com lock gives the lock up while
asleep (`recmutex_sleep()`).

### Frames into the network stack

The stack hands received frames to a vap's interface from its task
queue threads, not from an interrupt.  They go through the
interface's **per-CPU input queue**, and the network input runs in
that queue's soft interrupt, as for every other interface.  Since the
glue has already counted and tapped the frames, the queue is created
with `IF_PERCPUQ_COUNTED` (`if_percpuq_create_flags()`), which leaves
the input count and the bpf tap to the caller.

A frame may be on its way while the vap is destroyed.  The hand-over
looks the interface up by index inside a pserialize read section and
takes a passive reference before queueing; the detach deactivates the
interface (its input becomes `if_nullinput`), takes it out of the
index table, waits for read sections and references, waits out the
soft interrupts with a cross-call barrier, frees what is still queued,
and only then lets the vap go.  `tests/models/net/VapDeliver.tla`
checks that no reference is taken on a destroyed target, no frame is
queued on a queue that is gone, no input routine runs once the detach
has returned, and none is left queued; each guard has a variant that
fails without it.

Destroying a vap also races its management timer, its state tasks
and writers of raw frames.  The destroy puts the vap in INIT under the
com lock and stops the timer, drains the tasks, halts the timer with
no lock held (a function already on its way to the lock still comes,
and a task run before the drain may have set the timer again),
detaches from bpf (which waits for writers), and frees the vap.
`tests/models/net/VapDestroy.tla` checks that nothing looks at the vap
once freed; the variants without the halt, the drain or bpf's wait,
and with the halt before the stop, fail.

### Allocating where it may fail

The stack and its drivers allocate on two kinds of path.  At attach
and when an interface is brought up they may sleep: allocate there,
with the sleeping flag, and nothing fails.  On the data path -- a
frame received, a beacon sent -- they may not, and a no-wait
allocation can fail when memory is short: **drop the frame** and
count it, as a frame lost on the air is dropped; never use the result
unchecked.  On NetBSD a no-wait allocation fails only when memory
really is short, as on FreeBSD
([growing a pool](UVM-internals#growing-a-pool-and-when-a-get-that-may-not-sleep-fails)).

## Testing without a radio: wtap(4)

wtap(4) is FreeBSD's software 802.11 radio, imported into
`sys/dev/wtap`: radios created from the kernel (`wtap_create()`,
`wtap_link()`) on a **simulated medium** (`wtap_medium()`), a queue
of frames that a task delivers, with a **visibility plugin** deciding
which radio hears which.  Every frame goes through the real stack on
both sides.  It differs from FreeBSD's in four ways, each a rule for
drivers in general:

- it claims no hardware ciphers, since it has none: with the claim,
  the stack leaves the encryption of data frames to the driver;
- a frame reaches the receiving radio in one buffer, as a device's
  receive ring delivers it;
- it counts the packets it sends;
- its task queues and medium are allocated at attach, where it may
  sleep, and a frame or beacon whose no-wait allocation fails is
  dropped.

The tests (`tests/net/net80211`, in a rump kernel):

- **`t_crypto`**: FreeBSD's known-answer tests for CCMP, TKIP and
  WEP; the four CCMP vectors that predate 802.11n's masking of the
  Order bit have their expected frames recomputed
  (`kernspace/ccmp-80211n.py`).
- **`t_wtap`**: vaps created and destroyed, also with their radio and
  while scanning; a station associates with an access point on a
  second radio and frames pass both ways, open and with CCMP, TKIP and
  WEP keys installed as the supplicant and authenticator install them,
  with a repeated packet number and a wrong key refused; a raw frame
  written to the radiotap tap; the beacon-miss callout stopped when
  due and freed; an IBSS; a station moving between two access points.
  The vaps make no IPv6 link-local address, so the frame counts are
  exact.

A rump kernel has its own locks, soft interrupts and callouts, not the
kernel's ([rump pitfalls](Testing#rump-pitfalls)).  So the same test
code runs in the booted kernel too, as the module `wlan_tester`
(`tests/modules/t_wlan`), where the real lock, soft interrupt and
callout code is exercised.  One detail matters there: the stack's
ioctl handlers fetch a request's data with copyin(9), so a test inside
the kernel copies what a request points to into the calling process's
memory first.  The module test needs a kernel with the stack and
wtap(4) and is skipped without.

## Further reading

`sys/net80211/README`; ifconfig(8), wlan(4) and wtap(4) in FreeBSD's
manual; callout(9), sbuf(9), taskqueue(9), recmutex(9);
`sys/net80211/ieee80211_netbsd.c`, `compat/ieee80211_compat.c`,
`sys/dev/wtap`; IEEE Std 802.11 (clause 12 for the ciphers and
replay detection, clause 11 for the station's procedures).
