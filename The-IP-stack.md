*Part B6, chapter 3 (The kernel: networking) · previous: [Network interfaces (ifnet)](Network-interfaces) · [contents](Home) · next: [Sockets](Sockets)*

# The IP stack

*Status: todo — scope and source pointers only.*

Routing and the routing table, IPv4 and IPv6 input and output, ARP
and neighbour discovery, and the TCP and UDP protocol code above them.
Routing's single-path limit is a [Roadmap](Roadmap#storage-and-networking-gaps)
gap and core change 90 in the [Backlog](Backlog#netbsd-core-changes).

## Neighbour resolution: waiting packets and expiry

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

## Source pointers

- `sys/net/route.c`, `sys/net/rtsock.c`
- `sys/netinet/` (`ip_input.c`, `ip_output.c`, `tcp_*.c`,
  `udp_usrreq.c`), `sys/netinet6/`
- route(4), ip(4), ip6(4), tcp(4), udp(4)
