*Part B6, chapter 2 (The kernel: networking) · previous: [Mbufs](Mbufs) · [contents](Home) · next: [The IP stack](The-IP-stack)*

# Network interfaces

*Status: todo — scope and source pointers only.*

`struct ifnet`: attaching an interface, input from a driver through
per-CPU queues, output through `if_transmit` and the interface
queue, link state, multicast lists, and which paths run without the
kernel lock (`IFEF_MPSAFE`, `NET_MPSAFE`).

## Input queues and the order of packets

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

## Source pointers

- `sys/net/if.c`, `sys/net/if.h`, `sys/net/if_ethersubr.c`,
  `sys/net/pktqueue.c`
- ethersubr(9), pktqueue(9), ifnet in `sys/net/if.h`
