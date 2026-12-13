*Part B6, chapter 3 (The kernel: networking) · previous: [Network interfaces (ifnet)](Network-interfaces) · [contents](Home) · next: [Sockets](Sockets)*

# The IP stack

*Status: todo — scope and source pointers only.*

Routing and the routing table, IPv4 and IPv6 input and output, ARP
and neighbour discovery, and the TCP and UDP protocol code above them.
Routing's single-path limit is a [Roadmap](Roadmap#storage-and-networking-gaps)
gap and core change 90 in the [Backlog](Backlog#netbsd-core-changes).

## Source pointers

- `sys/net/route.c`, `sys/net/rtsock.c`
- `sys/netinet/` (`ip_input.c`, `ip_output.c`, `tcp_*.c`,
  `udp_usrreq.c`), `sys/netinet6/`
- route(4), ip(4), ip6(4), tcp(4), udp(4)
