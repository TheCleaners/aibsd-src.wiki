*Part B6, chapter 2 (The kernel: networking) · previous: [Mbufs](Mbufs) · [contents](Home) · next: [The IP stack](The-IP-stack)*

# Network interfaces

Every network device, real or virtual, appears to the stack as a
`struct ifnet` (`sys/net/if.h`): Ethernet cards, Wi-Fi, loopback,
tunnels (gif, gre, wg), bridges and VLANs alike.  The structure holds
the interface's identity and state, the function pointers through
which the stack hands it packets and asks it to change state, its
output queue and its addresses.  This chapter follows an interface
from attach to detach, the paths a packet takes in and out, and the
locking rules that decide which of those paths still run under the
kernel lock.

## The structure

The fields fall into groups (each marked in `if.h` with the lock that
protects it, see [Locks](#locks)):

- **Identity**: `if_xname` ("wm0"), `if_index` (a small number, reused
  after detach; with `if_index_gen` it names one interface for good),
  `if_type` (`IFT_ETHER`, ...), `if_dl`/`if_sadl` (the link-level
  address as an `ifaddr`), `if_hwdl` (the factory address).
- **State**: `if_flags` (`IFF_UP` set by the administrator,
  `IFF_RUNNING` set by the driver once its resources are up,
  `IFF_PROMISC`, `IFF_OACTIVE`, ...), `if_link_state`, `if_mtu`,
  `if_capabilities` and `if_capenable` (offloads), with the derived
  `if_csum_flags_tx` / `_rx` ([Mbufs](Mbufs#checksum-offload)).
- **Entry points**, filled in by the driver and the link layer:
  `if_output` (from the protocols: add the link header, then queue),
  `_if_input` (to the protocols, `ether_input()` for Ethernet),
  `if_transmit` (queue or send one packet), `if_start` (drain the
  output queue to the hardware), `if_ioctl`, `if_init`, `if_stop`,
  `if_slowtimo` (watchdog), `if_drain`.
- **Queues**: `if_snd`, the output queue (`struct ifaltq`, an
  `ifqueue` that ALTQ can replace); `if_percpuq`, per-CPU input queues
  when the driver uses them.
- **Addresses**: `if_addrlist` and `if_addr_pslist`, the `ifaddr`s of
  every family; `if_afdata[]`, per-family state (IPv6's per-interface
  ND data, for example).
- **Hooks**: `if_bpf` ([bpf](#bpf-filters-and-the-jit)), `if_pfil`
  (the packet-filter hook head), `if_bridge`, `if_carp`, `if_lagg`.
- **Counters**: `if_stats`, per-CPU (`if_statinc()`, `if_statadd()`,
  `sys/net/if_stats.h`), summed when read.

Link layers embed the `ifnet` at the start of a larger structure:
`struct ethercom` (`sys/net/if_ether.h`) adds the multicast list,
VLAN IDs, Ethernet capabilities, `ec_lock` and the MII/media state,
and a driver's softc embeds the `ethercom`.

## Life of an interface

**Attach.**  A driver fills in the name (`if_initname()`), softc,
flags and entry points, then calls three functions in order:

```c
if_initialize(ifp);          /* queues, locks, pfil head, index */
ether_ifattach(ifp, enaddr); /* link layer: if_output, _if_input, bpf, address */
if_register(ifp);            /* defaults, per-family data, announce, list */
```

`if_initialize()` sets up the send queue (`ifqmaxlen`, 256, unless the
driver chose), the ioctl lock, the address lists and the psref target,
and assigns the index.  `if_register()` supplies `ifioctl_common()`
and `if_transmit()` where the driver left them out, attaches every
protocol family's per-interface data (`dom_ifattach`), sends
`RTM_IFANNOUNCE` to routing sockets, starts the watchdog callout if
there is an `if_slowtimo`, and only then puts the interface on the
global list, where lookups find it.  The older `if_attach()` does all
three and also creates per-CPU input queues; new drivers use the
three calls.

**Lookups** go through a pserialize-protected list and an index
table.  `if_get(name, &psref)` and `if_get_byindex(index, &psref)`
return the interface with a psref(9) reference, released with
`if_put()`; inside a pserialize read section `if_byindex()` and
`IFNET_READER_FOREACH()` may be used without one, but the pointer must
not survive the section ([Reading without locks](Reading-without-locks)).
A packet records its receiving interface as an index for the same
reason ([Mbufs](Mbufs#the-packet-header)).

**Detach** (`if_detach()`) runs the attach in reverse and waits at
every step for the users of what it removes:

1. Under `IFNET_LOCK`, link-state changes are locked out and the
   pending one is waited for; `if_deactivate()` points every entry
   point at a stub that drops the packet or returns `ENXIO`, and sets
   the send queue's limit to 0.
2. The interface leaves the index table and the list, and
   `pserialize_perform()` waits for every reader that may still have
   found it.
3. The watchdog and the deferred-start softint are stopped;
   `if_down` tells the protocols.
4. The protocol input queues are purged of the interface's packets
   (`pktq_ifdetach()`), and a cross-call barrier waits for handlers
   still running.
5. Every address is removed through its protocol (`pr_purgeif`), which
   takes the routes with it; stray routes are deleted; per-family data
   is freed (`dom_ifdetach`); multicast memberships are purged.
6. `psref_target_destroy()` waits for every holder of a psref, the
   last users; then the pfil head and the rest are freed, and
   `RTM_IFANNOUNCE` reports the departure.

The driver frees its softc only after `if_detach()` returns, and must
have stopped its interrupts and callouts before calling it.

**Clones.**  Virtual interfaces are created at run time by a *cloner*
(`struct if_clone`, `if_clone_attach()`): `ifconfig gif0 create` is
`SIOCIFCREATE`, which calls the cloner's `ifc_create(ifc, unit)`.
**(aiBSD)** `SIOCIFCREATEARGS` passes arguments to cloners declared
with `IF_CLONE_WITH_ARGS_INITIALIZER()`, up to `IF_CLONE_ARGS_MAX`
bytes, and a name without a unit gets the lowest free one, which
comes back in the request; `if_clone_enter()` / `if_clone_exit()` keep
others from creating and destroying clones while an owner removes its
own with `if_clone_destroy_ifp()` (802.11 virtual interfaces on a
radio).

## Locks

`if.h` marks each field with its lock:

| Mark | Lock | Protects |
|---|---|---|
| `i:` | `IFNET_LOCK(ifp)` (`if_ioctl_lock`, a sleepable mutex) | flags, addresses, capabilities, configuration |
| `q:` | the send queue's `ifq_lock` | `if_snd` |
| `a:` | `if_afdata_lock` (rwlock) | `if_afdata[]` |
| `6:` | `in6_multilock` | IPv6 multicast memberships |
| `::` | none: set at attach, stable | entry points, name, index |

Order: `softnet_lock` → socket lock → `IFNET_LOCK` → `in6_multilock`
→ `if_afdata_lock` → `ifq_lock`.  The global list is changed under
`IFNET_GLOBAL_LOCK()` and read under pserialize.  For an `ethercom`,
`ETHER_LOCK(ec)` (a spin mutex at `IPL_NET`) protects the multicast
list and VLAN IDs.

**`IFNET_LOCK` may sleep and is never taken in a soft interrupt.**
Configuration paths hold it across `pserialize_perform()` and
`xc_barrier()`, which wait for every CPU to pass through a soft
interrupt boundary; a softint blocked on `IFNET_LOCK` would stop
that wait.  So the receive and transmit paths cannot read `if_flags`
under the lock that protects it; an MP-safe driver keeps the state it
needs on its fast paths in its own softc, under its own lock.

### The kernel lock: `IFEF_MPSAFE` and `NET_MPSAFE`

Two switches decide how much of an interface's work runs without the
kernel lock:

- **`IFEF_MPSAFE`** in `if_extflags`, per interface: the driver
  declares that `if_start`, `if_output`, `if_ioctl`, `if_init` and
  `if_stop` may run concurrently, and the stack calls them without
  the kernel lock (`if_start_lock()`, `if_output_lock()`); without the
  flag it takes the lock around each call.  `if_transmit` is always
  called without it.  The `if_slowtimo` watchdog works only for
  interfaces without the flag; MP-safe drivers keep their own.
- **`NET_MPSAFE`**, a kernel option: without it the protocol soft
  interrupts and much of the socket layer take the kernel lock and
  `softnet_lock` (`KERNEL_LOCK_UNLESS_NET_MPSAFE()`,
  `SOFTNET_LOCK_UNLESS_NET_MPSAFE()` in `if.h`).  It is off in GENERIC,
  so packets from a multiqueue driver are serialized again once they
  enter the stack.  Turning it on by default is the first step of the
  [Roadmap's](Roadmap#storage-and-networking-gaps) network work.

## Input

A received frame goes through up to three hand-offs:

1. **The driver's interrupt** takes the frame off the receive ring
   into an mbuf chain, sets the receiving interface
   (`m_set_rcvif()`) and checksum flags, and hands the packet on.
   Protocol code does not run in a hardware interrupt.  A driver
   either queues the packet on its **per-CPU input queue**
   (`if_percpuq_enqueue()`; an `ifqueue` per CPU, `IFQ_MAXLEN` deep,
   drops counted in `if_iqdrops`), whose soft interrupt counts it,
   passes it to bpf and calls `_if_input`, or, if its receive handler
   already runs in a soft interrupt, calls `if_input()` directly.
2. **The link layer** (`ether_input()`) checks and strips the header,
   marks broadcast and multicast, strips a VLAN tag into
   `ether_vtag`, runs the `pfil` input hooks (npf), passes the packet
   to lagg, carp, VLAN or bridge if the interface belongs to one (a
   bridge member's `_if_input` is `bridge_input()`), and finally
   queues it by EtherType on the protocol's **packet queue**
   (`ip_pktq`, `ip6_pktq`, and `arp_pktq` for ARP).
3. **The protocol's soft interrupt** (`ipintr()`) takes packets off
   its packet queue and runs IP.

### Protocol queues and the order of packets

A driver does not run the protocols from its interrupt handler: it
hands each received packet to a **packet queue** (pktqueue(9),
`sys/net/pktqueue.c`), and a soft interrupt takes the packets off and
runs IP, ARP and the rest.  A packet queue is one lock-free queue per
CPU (`pcq`) and one soft interrupt.  `pktq_enqueue(pq, m, hash)` puts
the packet on the queue of CPU `hash % ncpu` and schedules the soft
interrupt there.

That is also the rule for order.  One CPU's soft interrupt takes its
queue in order, so packets keep their order through the queue exactly
when they get the same hash; packets with different hashes may
overtake each other.  So **the hash must be stable for a flow**:

- most producers pass 0 (loopback, tunnels, `tun`, `gre`), which puts
  everything on one CPU's queue;
- Ethernet input hashes with a function chosen by
  `net.ether.rps_hash`: `zero`, `curcpu` (the CPU that received the
  packet; the default where the stack runs without the kernel lock,
  `NET_MPSAFE`, else `zero`), `toeplitz` (over the addresses, and the
  ports for TCP) or `toeplitz-othercpus` (the same, never the
  receiving CPU).  `curcpu` keeps a flow in order as long as it arrives
  on one CPU, which is the case for one receive queue's interrupt.

rump kernels follow the same rule (a soft interrupt can be handed to
another CPU there too); a rump kernel without threads, which cannot,
uses one CPU's queue.  `tests/rump/rumpnet/t_loopback_order.c` checks
the order of one sender's packets through `lo0` with busy CPUs.

## Output

The protocols call `if_output` (`ip_output()` through
`if_output_lock()`); for Ethernet that is `ether_output()`, which
resolves the destination's link address (ARP/ND, which may hold the
packet, see [The IP stack](The-IP-stack#waiting-packets-and-expiry)),
prepends the Ethernet header, runs the `pfil` output hooks and hands
the frame to a bridge if the interface is in one.  Then
`ifq_enqueue()` → `if_transmit_lock()` calls `if_transmit`:

- **Single-queue drivers** keep the default `if_transmit()`: the
  packet goes on `if_snd` (dropped with `ENOBUFS` when full; the limit
  is `net.interfaces.<if>.sndq.maxlen`), and unless `IFF_OACTIVE` says
  the hardware ring is full, `if_start` is called to move packets from
  `if_snd` to the ring.  The driver sets `IFF_OACTIVE` when the ring
  fills and clears it, and calls `if_start` again, from its
  transmit-complete interrupt.
- **Multiqueue drivers** supply their own `if_transmit`, which picks a
  transmit queue (usually by CPU) and puts the packet on that queue's
  own `pcq`, then sends from there; `if_snd` is unused.
- With **ALTQ** enabled on the interface, packets always go through
  `if_snd`, whose discipline then decides the order.

A driver that must not call `if_start` from its interrupt handler
uses **deferred start**: `if_deferred_start_init()` creates a soft
interrupt, and `if_schedule_deferred_start()` schedules it after
transmissions complete, if there is anything to send.

## Link state and media

A driver reports carrier changes with
`if_link_state_change(ifp, LINK_STATE_UP / DOWN / UNKNOWN)`, from any
context.  The change is not processed on the spot: it is recorded in
a small queue of bits (`if_link_queue`) and handled on a workqueue,
which updates `if_link_state`, tells each protocol family
(`dom_if_link_state_change`: IPv6 restarts duplicate address
detection when the link comes up), sends `RTM_IFINFO`, and runs the
hooks registered with `if_linkstate_change_establish()` (bridge, VLAN,
lagg and carp follow their parent interfaces that way).  The
queue keeps at most one of each state, with "down" first: a link that
flaps a hundred times between two runs of the worker produces at most
"down, up", not two hundred messages.  Media selection and reporting
go through ifmedia(4) and, for PHYs, mii(4) (`ec_mii`, `ec_ifmedia`).

## Multicast filters

Joining a group (`SIOCADDMULTI`, from IP's `in_addmulti()` or
directly) reaches `ether_addmulti()`, which adds the address, or a
range, to `ec_multiaddrs` under `ETHER_LOCK`, counting references.
It returns `ENETRESET` when the list changed; the driver's ioctl
handler takes that as "reprogram the hardware filter" and walks the
list (`ETHER_FIRST_MULTI` / `ETHER_NEXT_MULTI`, under `ETHER_LOCK`),
falling back to receiving all multicast (`ETHER_F_ALLMULTI`) when the
filter is too small or a range is joined.  `IFF_ALLMULTI` is obsolete
for this.

## wg: packets waiting for a handshake

A packet sent to a WireGuard peer that has no established session waits
on the peer's queue (`wgp_pending`, `sys/net/if_wg.c`) while a
handshake is started; the first packet queued starts it.  Up to 128
packets wait (`WG_MAX_PENDING`); a further one makes the oldest be
dropped and counted as an output error.  When the session is
established the queue is taken whole and sent in order.  Under the
queue's lock (`wgp_intr_lock`) the sender looks at the stable session
once more before it queues: a session published just before would
otherwise leave the packet waiting until the next handshake, so the new
session is published before the lock is taken to send the queue.
`tests/net/if_wg/t_misc.sh` (`wg_early_packets`) sends a burst during a
handshake.

## wg: sessions

A peer has two session slots: `wgp_session_stable`, used for sending,
and `wgp_session_unstable`, which holds the handshake in progress or
the session before.  Keys are replaced after `WG_REKEY_AFTER_TIME`
(120 seconds), and packets under way still use the old ones, so for a
time both sessions are valid for receiving.

| State (`WGS_STATE_`) | Meaning |
|---|---|
| `INIT_ACTIVE` | we sent an initiation and wait for the response; no keys yet |
| `INIT_PASSIVE` | we got an initiation and sent the response; keys are there, it may receive but must not send |
| `ESTABLISHED` | both ways |
| `DESTROYING` | replaced: receives what is still under way, never sends |
| `UNKNOWN` | the slot is free |

The responder must not send first: it does not know whether its
response arrived.  The first valid data packet tells it so
(`WGP_TASK_ESTABLISH_SESSION`).  That is why the initiator sends a
keepalive if it has no data waiting.  On `ESTABLISHED`,
`wg_swap_sessions()` exchanges the slots.

If both peers start at once, each has an `INIT_ACTIVE` session and an
initiation from the other.  `wg_initiator_priority()` compares the
hashes of the two public keys, mixed with a bit derived from the
current minute, so that exactly one of them gives way, and not always
the same one.

All changes of state are made in thread context under `wgp_lock`: by
the receive job, or by the peer's work queue, to which timers and the
data path only hand task bits (`wg_schedule_peer_task()`).  The data
path takes no lock: it finds the session by the index in the packet in
a lock-free map (`wg_sessions_byindex`, a thmap), and reads the stable
session with a consume load that pairs with the release store made
after the keys were written.

## bpf filters and the JIT

bpf(4) filters, and the BPF rules npf(7) compiles its rule set into, are
run by the interpreter `bpf_filter()` (`sys/net/bpf_filter.c`) unless a
JIT is there.  The `bpfjit` module compiles a filter to machine code with
sljit (`sys/net/bpfjit.c`, `external/bsd/sljit`, the `sljit` module);
once it is loaded, `net.bpf.jit=1` makes bpf use it, and npf uses it
for its rules (`npf_bpf.c`).  Both modules, and the userland
`libbpfjit`, are built only where `MKSLJIT` is yes, which is aarch64,
i386, sparc and x86_64 (`share/mk/bsd.own.mk`).  32-bit arm, mips,
powerpc, riscv and sparc64 interpret every filter, and npftest skips its
JIT tests there.

## Rules for drivers

1. Attach with `if_initialize()`, link-layer attach, `if_register()`;
   be ready for packets and ioctls from the moment `if_register()`
   returns.
2. Before `if_detach()`, stop the hardware, its interrupts and
   callouts; free the softc after it.
3. Never run protocol code from a hardware interrupt: queue to the
   per-CPU input queue or call `if_input()` from a soft interrupt.
4. On every path a packet handed to the driver is sent or freed, and
   counted (`if_oerrors`, `if_iqdrops`).
5. Set `IFEF_MPSAFE` only when every entry point it covers is safe to
   run concurrently; then do not use `if_flags` or `if_timer` on the
   fast paths, and never take `IFNET_LOCK` in a soft interrupt.
6. Report link state through `if_link_state_change()`, never by
   writing `if_link_state`.
7. Hold an interface found by lookup with a psref, or use it only
   inside the pserialize section that found it.

## Source pointers

- `sys/net/if.h`, `sys/net/if.c`: the structure, attach, detach,
  input and output glue, link state, clones, ioctls
- `sys/net/if_ethersubr.c`, `sys/net/if_ether.h`: Ethernet input and
  output, multicast lists, VLAN IDs
- `sys/net/pktqueue.c`: protocol packet queues
- `sys/net/if_stats.c`: per-CPU counters
- `sys/net/if_loop.c` (the simplest interface), `sys/dev/pci/if_wm.c`
  (an MP-safe multiqueue driver with per-CPU input queues)
- ethersubr(9), pktqueue(9), ifmedia(4), mii(4), ifconfig(8); there
  is no ifnet(9) page
