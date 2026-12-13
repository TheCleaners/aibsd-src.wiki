*Part B6, chapter 1 (The kernel: networking) · previous: [vnd, cgd and fss](Disk-pseudo-devices) · [contents](Home) · next: [Network interfaces (ifnet)](Network-interfaces)*

# Mbufs

*Status: todo — scope and source pointers only.*

The packet buffer: small mbufs, clusters and external storage, chains
and packet headers, `m_pullup` and contiguity, tags, checksum offload
flags, and the pool caches behind them.

## Source pointers

- `sys/sys/mbuf.h`, `sys/kern/uipc_mbuf.c`
- mbuf(9), m_tag(9)
