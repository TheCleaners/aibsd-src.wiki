*Part B6, chapter 3 (The kernel: networking) · previous: [Network interfaces (ifnet)](Network-interfaces) · [contents](Home) · next: [Sockets](Sockets)*

# The IP stack

The protocols above the interfaces: IPv4 and IPv6, the routing table
they consult, neighbour resolution (ARP and IPv6 neighbour discovery)
that turns a next hop into a link-layer address, and the transport
protocols TCP and UDP.  The code is the 4.4BSD stack, with KAME's IPv6
merged in and two decades of locking work layered on top.  This
chapter follows a packet up and down, then covers the tables the
stack keeps and the locks that guard them.  The socket layer above it
is in [Sockets](Sockets), the interfaces below in
[Network interfaces](Network-interfaces).

## Protocols as tables

Every protocol family is a `struct domain` (`inetdomain`,
`inet6domain`, `sys/netinet/in_proto.c`, `sys/netinet6/in6_proto.c`)
with an array of `struct protosw`: one entry per protocol, with its
socket type, protocol number, flags and entry points (`pr_input`,
`pr_ctlinput` for ICMP errors, `pr_drain`, `pr_usrreqs` for the socket
operations).  IP's input dispatches on the header's protocol field
through `ip_protox[]`, an index into `inetsw[]`:

```c
(*inetsw[ip_protox[nh]].pr_input)(m, off, nh);   /* ip_input(), the end */
```

Tunnels do not take protocol numbers of their own: the entries for
IP-in-IP and IPv6-in-IP point at `encap4_input()`
(`sys/netinet/ip_encap.c`), and gif, ipsec interfaces and the like
register there with `encap_attach()`.

## IPv4 input

The Ethernet layer queues IPv4 packets on `ip_pktq`
([Network interfaces](Network-interfaces#input)), or forwards them at
once through the **fast-forward cache** (`ipflow_fastforward()`,
`sys/netinet/ip_flow.c`, up to `net.inet.ip.maxflows` flows, 256 by
default): a packet of a flow seen before, with no options and no
filter that cleared `M_CANFASTFWD`, goes straight to the output
interface.  Everything else is taken off the queue by the soft
interrupt `ipintr()`, which looks up the receiving interface with a
psref and calls `ip_input()`.  In order, `ip_input()`:

1. Pulls the header into the first mbuf, aligned
   (`M_GET_ALIGNED_HDR`), and checks version, header length, the
   checksum (unless the interface vouched for it,
   [Mbufs](Mbufs#checksum-offload)), the total length against the
   chain (trimming excess) and the source address (no multicast
   source, no 127/8 from the wire).
2. Runs the **pfil input hooks** (`inet_pfil_hook`:
   [npf](npf-the-packet-filter), and the ALTQ classifier); a hook may drop the packet, change it or rewrite
   the destination.
3. Processes IP options (`ip_dooptions()`), which may answer with
   ICMP and consume the packet.
4. Decides whether the packet is **ours**: a unicast address of an
   interface that is up (looked up in the address hash), a broadcast
   address, or a multicast group the receiving interface has joined
   (with the multicast router seeing every multicast packet first).
5. If not ours, **forwards** it when `net.inet.ip.forwarding` is on
   (`ip_forward()`: decrement TTL, look up the route through a per-CPU
   route cache, send ICMP redirects where due, then `ip_output()` with
   `IP_FORWARDING`); otherwise drops it.
6. Checks the IPsec policy for the packet.
7. **Reassembles** fragments (`ip_reass_packet()`,
   `sys/netinet/ip_reass.c`).  Fragments wait in hashed queues; at most
   `net.inet.ip.maxfragpackets` (200) packets are in reassembly, and
   when the fragments altogether exceed their limit (a quarter of
   `nmbclusters`) half of them are dropped, which spares the system
   from deleting one packet at a time under a heavy fragmented load.
8. Hands the packet to the transport protocol through `ip_protox[]`,
   with the offset of its header.

## IPv4 output

`ip_output(m, opt, ro, flags, mopts, inp)` (`sys/netinet/ip_output.c`)
is called by the transports, by forwarding and by ICMP:

1. Fills in the header (version, length, ID unless forwarding).
2. **Finds the route** through the caller's route cache `ro`
   (`rtcache_validate()`, else `rtcache_lookup()`), or the interface
   directly for `IP_ROUTETOIF` and multicast with an interface chosen
   by the socket.  A route through a gateway sends to the gateway's
   address.
3. Picks the source address if the caller left it open, and handles
   multicast: a copy for local listeners (`ip_mloopback()`), the
   multicast router, the TTL.
4. Applies IPsec output policy (`ipsec4_output()`), which may
   encapsulate and re-enter.
5. Runs the **pfil output hooks**.
6. If the packet fits the MTU (or the interface segments it in
   hardware, `M_CSUM_TSOv4`), computes in software the checksums the
   interface will not do and calls `ip_if_output()` →
   `if_output_lock()`.  If not, and `IP_DF` is clear, **fragments** it
   (`ip_fragment()`) and sends each fragment; with `IP_DF` set it
   fails with `EMSGSIZE`, from which TCP's path-MTU discovery and
   ICMP "fragmentation needed" for forwarded packets follow.

```mermaid
flowchart TD
  %% level: 2. Parent: the level 1 map (Diagrams). Child: what keeps a TCP connection alive after close(2) (Sockets).
  %% code: sys/netinet/tcp_output.c tcp_output; sys/netinet/ip_output.c ip_output; sys/net/route.c rtcache_validate; sys/net/nd.c nd_resolve, nd_timer; sys/net/if_wg.c wg_output, wg_send_data_msg
  S["socket: so_snd"] --> T["TCP: tcp_output()"]
  S --> U["UDP"]
  T --> IP["ip_output()"]
  U --> IP
  IP -->|"rtcache_validate()"| R["route: rt_ifp, gateway"]
  IP -->|"pfil hooks"| N["npf"]
  IP --> IF["if_output of rt_ifp"]
  IF -->|Ethernet| ND["nd_resolve() on the llentry"]
  ND -->|"address known"| Q["interface send queue, driver"]
  ND -->|"not known: packet waits on the entry"| H["ARP or ND6 request, nd_timer()"]
  H -->|"answer"| Q
  IF -->|"wg(4)"| WG["stable session: encrypt"]
  WG -->|"UDP to the peer's endpoint"| IP
  WG -->|"no session: wgp_pending"| HS["handshake"]
```

*Level 2 ([diagrams](Diagrams)).  What does an outgoing packet pass?*
Two places hold packets back until somebody answers, the neighbour
entry and the wg peer, and both limit how many.  A packet through wg
goes through IP twice.

## IPv6

The IPv6 path has the same shape in `sys/netinet6/`: `ip6intr()` /
`ip6_input()` (with extension headers walked by `m_pulldown()`,
[Mbufs](Mbufs#chains-packets-and-queues), and dispatched through
`ip6_protox[]`), `ip6_forward()`, `frag6.c` for reassembly,
`ip6_output()` with `in6_selectsrc()` for source address selection
(with a policy table, ip6addrctl(8)), and its own fast-forward cache (`ip6_flow.c`).  ICMPv6
carries neighbour discovery, router advertisements and multicast
listener discovery (`nd6.c`, `nd6_nbr.c`, `nd6_rtr.c`, `mld6.c`);
address autoconfiguration's duplicate address detection runs when an
address is added and when the link comes up.

## The routing table

One table per address family, each a **radix tree** (Patricia trie,
`sys/net/radix.c`) of `struct rtentry` keyed by destination and mask
(`sys/net/rtbl.c`, `sys/net/route.c`).  An entry holds the gateway
(an address, or a link-level address for directly attached
networks), the outgoing interface and the interface address to use
as source (`rt_ifp`, `rt_ifa`), flags (`RTF_UP`, `RTF_GATEWAY`,
`RTF_HOST`, `RTF_STATIC`, ...), metrics (MTU, RTT estimates kept for
TCP) and timers.  Routes are added and removed by `rtrequest()`, from
the routing socket (route(4), `sys/net/rtsock.c`: route(8), routing
daemons, and the messages the kernel sends about changes), from
interface address changes, and from ICMP redirects.

**Lookups and references.**  `rtalloc1()` returns an entry with a
reference count raised, to be dropped with `rt_unref()`.  Code that
sends often to one destination keeps a **route cache**,
`struct route`: the destination, the entry, and the generation of the
table at the time of the lookup.  A global generation counter goes up
with every addition or deletion, so a cached entry is valid while the
numbers match; `rtcache_validate()` checks and takes a psref on the
entry for the time of use (`rtcache_unref()` after).  A route cache
has no lock of its own: its user guarantees that one thread at a time
uses it, either by holding the socket's lock (the PCB's
`inp_route`) or by keeping one per CPU and using it only from the
soft interrupt (the forwarding cache, `rtcache_percpu_alloc()`).

**Changing an entry.**  The table is protected by one global rwlock
(`rt_lock`, `RT_RLOCK`/`RT_WLOCK`; with `NET_MPSAFE` off the kernel
lock does that job and the macros are empty).  An entry being changed
is marked `RTF_UPDATING`: a lookup from a soft interrupt then fails
(the packet is dropped as if there were no route) and a lookup from a
thread waits for the update.  An entry is freed only after deletion
from the table and after every reference and psref is gone; `rt_free()`
from a soft interrupt hands the destruction to a workqueue.
`rt_update_prepare()` sets the flag, waits for its turn (one update at
a time in the whole system, `rt_update_global`), and then waits until
only its own reference is left and every psref is gone.  So nobody sees
an entry half changed, and readers need no lock per entry.

Each destination has **one** route: there is no multipath.  That is a
[Roadmap](Roadmap#storage-and-networking-gaps) gap and core change 90
in the [Backlog](Backlog#netbsd-core-changes).

## Neighbour resolution

A route to a directly attached network ends in a link-layer address
that must be found: ARP for IPv4 (`sys/netinet/if_arp.c`), neighbour
discovery for IPv6 (`sys/netinet6/nd6.c`).  Both keep their entries in
per-interface **link-layer tables** (`struct lltable`, entries
`struct llentry`, `sys/net/if_llatbl.c`), each entry with its own
rwlock (`LLE_WLOCK`) and reference count, and share one state machine
in `sys/net/nd.c`: `INCOMPLETE` (asked, no answer yet), `REACHABLE`
(answered recently), `STALE` (usable, not confirmed), `DELAY` and
`PROBE` (being confirmed by unicast probes), `UNREACHABLE`.
Confirmation comes from answers and from upper layers (TCP progress
confirms the neighbour).  **(aiBSD)** Each interface counts the
neighbours that answered once and then failed their probes
(`if_nud_lost`), which a driver can compare with its own receive
progress to tell a dead link from a quiet one.

### Waiting packets and expiry

ARP (IPv4) and neighbour discovery (IPv6) share their entry state
machine in `sys/net/nd.c` (`struct llentry` from `if_llatbl.c`).  An
output packet whose next hop has no link-layer address yet waits on
the entry (`la_hold`, counted in `la_numheld`) while the address is
asked for.  Up to 16 packets wait per entry (`net.inet.arp.maxqueuelen`,
`net.inet6.icmp6.maxqueuelen`); another one makes the oldest be dropped.
The limit is read once per packet, and a value below 1 set with
sysctl counts as 1.  A queue matters for the common case of a burst sent
to a neighbour not yet known: with one slot, only the burst's last
packet would survive.

An entry's state changes when its timer fires.  The time shown to
arp(8) and ndp(8), `ln_expire`, is the timer's time in whole seconds of
uptime, **rounded up** (`howmany(xtick, hz)`): rounded down, an entry
could show as expired for up to a second before the timer fired and
changed its state, and anyone waiting for the shown time and then
looking found it unchanged.

### One entry, one timer

ARP and ND6 plug into `nd.c` through a `struct nd_domain`: limits,
times, and functions to send a request, to report failure and to free
the entry.  An entry has one callout for everything, and what it means
depends on the state: ask again (`INCOMPLETE`, `PROBE`,
`UNREACHABLE`), stop trusting (`REACHABLE`), start asking (`DELAY`),
throw away (`STALE`, `WAITDELETE`).  `WAITDELETE` is where an entry
stays that got no answer, for a time that grows with the number of
requests sent.  A new packet starts asking again, but until an answer
comes the sender is told `EHOSTDOWN` at once (`EHOSTUNREACH` behind a
gateway; the entry carries `LLE_UNRESOLVED`).

`STALE` is no fault: the address is used, and the first packet moves
the entry to `DELAY`, which gives the reply to that packet time to
confirm the neighbour before anything is asked.

The pending callout owns one reference, so `nd_set_timertick()` drops
one when it stops a pending callout and takes one when it sets it.  The
table owns another (`LLE_LINKED`), and the handler returns at once if
the entry has left the table.

## TCP and UDP

**Protocol control blocks.**  Every TCP or UDP socket has an
`inpcb` (`sys/netinet/in_pcb.c`; `in6pcb` fields for IPv6 in the
same structure) holding the local and foreign address and port, the
route cache, options and multicast memberships, linked into a
per-protocol `inpcbtable` with three hash tables: by local port, by
bound local address and port, and by the full four-tuple of
connected sockets.  Input finds the PCB with `inpcb_lookup()` (the
connected socket) and falls back to `inpcb_lookup_bound()` (a
listening or unconnected socket).

**TCP** (`tcp_input.c`, `tcp_output.c`, `tcp_subr.c`, `tcp_timer.c`)
keeps a `tcpcb` per connection.  Input checks the checksum, finds the
PCB, and for a listening socket goes through the **SYN cache**
(`tcp_syncache.c`): a half-open connection costs a small cache entry,
not a socket, until the handshake completes (`syn_cache_get()` creates
the socket then); there are no SYN cookies.  The established path first
tries a fast path for the two common cases of one-way transfer (a
pure ACK for data sent, or in-order data with nothing outstanding),
then runs the full state machine of RFC 9293.  Output (`tcp_output()`) decides what may be
sent from the send buffer, the windows and the congestion state, and
builds segments, or one large segment for TSO.  Four timers per
connection (`TCPT_REXMT`, `TCPT_PERSIST`, `TCPT_KEEP`, `TCPT_2MSL`) are
callouts.  **Congestion control** is a pluggable module
(`tcp_congctl.c`: `reno`, `newreno`, the default, and `cubic`), chosen
system-wide with `net.inet.tcp.congctl.selected`.  Received data is
appended to the socket's receive buffer and the reader woken; out of
order segments wait in the reassembly queue.

**`tcp_close()` against its timers.**  The four timers and the delayed
ACK are callouts that take `softnet_lock`.  `tcp_close()` holds that
lock and must wait for them, which would deadlock.  So it sets
`TF_DEAD`, takes the control block out of reach (`inpcb_destroy()`),
and calls `callout_halt()` with the lock as interlock, which drops it
while waiting.  A handler that gets the lock in between sees `TF_DEAD`
and leaves.  A handler also asks `callout_expired()`, since between its
firing and its getting the lock the timer may have been set again.
This is the usual pattern for a callout that needs its owner's lock.
How a connection ends after close(2) is in
[Sockets](Sockets#the-end-of-a-connection).

**UDP** (`udp_usrreq.c`, `udp6_usrreq.c`) finds the PCB, checks the
checksum, delivers to one socket, or to every matching socket for
broadcast and multicast, and handles UDP encapsulation of IPsec
(NAT-T) on sockets that ask for it.

## Locks

With `NET_MPSAFE` off, as in GENERIC, the protocol soft interrupts
take the kernel lock and `softnet_lock` around all their work
(`ipintr()`: `SOFTNET_KERNEL_LOCK_UNLESS_NET_MPSAFE()`), and socket
operations take `softnet_lock` too: the whole stack above the
interfaces is effectively serialized.  With it on, the pieces have
their own locks: the routing table's `rt_lock`, per-entry locks of the
link-layer tables, `IFNET_LOCK` for configuration, the socket lock for
everything reached through a socket (PCB, `tcpcb`, socket buffers),
and pserialize/psref for interfaces, addresses and routes on the
fast paths.  What remains serialized is where the
[Roadmap's](Roadmap#storage-and-networking-gaps) work on the packet
path starts.

## Rules for contributors

1. Input functions own the packet: every path forwards it, delivers
   it or frees it, and counts the drop in the protocol's statistics.
2. Check lengths with `m_pullup()` / `m_pulldown()` before reading a
   header, and re-take header pointers after anything that may
   reallocate (pfil hooks, options, IPsec).
3. Routes and interface addresses found on a fast path are held with
   a psref and released before returning; an `rtalloc1()` reference is
   dropped with `rt_unref()`.
4. A route cache is used by one thread at a time; protect it with the
   socket lock or keep it per CPU.
5. Do not sleep in a soft interrupt: no `IFNET_LOCK`, no waiting
   lookups there.

## Source pointers

- `sys/net/route.c`, `sys/net/rtbl.c`, `sys/net/radix.c`,
  `sys/net/rtsock.c`: the routing table and routing socket
- `sys/net/if_llatbl.c`, `sys/net/nd.c`, `sys/netinet/if_arp.c`,
  `sys/netinet6/nd6*.c`: neighbour resolution
- `sys/netinet/ip_input.c`, `ip_output.c`, `ip_reass.c`, `ip_flow.c`,
  `in_proto.c`, `in_pcb.c`, `in.c` (addresses)
- `sys/netinet/tcp_*.c`, `udp_usrreq.c`
- `sys/netinet6/`: `ip6_input.c`, `ip6_output.c`, `frag6.c`,
  `in6_src.c`, `udp6_usrreq.c`
- route(4), ip(4), ip6(4), tcp(4), udp(4), arp(4), ndp(8), route(8),
  sysctl(7) (`net.inet.*`, `net.inet6.*`)
- Further reading: Wright and Stevens, *TCP/IP Illustrated, Volume 2:
  The Implementation*, which walks through the 4.4BSD code this stack
  grew from
