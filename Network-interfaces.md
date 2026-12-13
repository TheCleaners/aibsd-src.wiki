*Part B6, chapter 2 (The kernel: networking) · previous: [Mbufs](Mbufs) · [contents](Home) · next: [The IP stack](The-IP-stack)*

# Network interfaces

*Status: todo — scope and source pointers only.*

`struct ifnet`: attaching an interface, input from a driver through
per-CPU queues, output through `if_transmit` and the interface
queue, link state, multicast lists, and which paths run without the
kernel lock (`IFEF_MPSAFE`, `NET_MPSAFE`).

## Source pointers

- `sys/net/if.c`, `sys/net/if.h`, `sys/net/if_ethersubr.c`,
  `sys/net/pktqueue.c`
- ethersubr(9), pktqueue(9), ifnet in `sys/net/if.h`
