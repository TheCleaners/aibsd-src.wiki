*Part B6, chapter 5 (The kernel: networking) · previous: [Sockets](Sockets) · [contents](Home) · next: [Wi-Fi and net80211](Wi-Fi-and-net80211)*

# Kernel RPC

*Status: todo — scope and source pointers only.*

The remote procedure calls the NFS client sends: requests built as
mbuf chains in XDR encoding, sent and matched with replies over UDP
or TCP, retransmitted with round-trip estimates, and serialized by
the send and receive locks per mount.  Separate from it, `krpc_subr.c`
holds the small RPC client used at boot to find a diskless root.
A port of FreeBSD's MP-safe kernel RPC is part of the
[Roadmap's](Roadmap#phase-4--depth) distributed storage track (K17).

## Source pointers

- `sys/nfs/nfs_clntsocket.c` (`nfs_request`, `nfs_reply`,
  `nfs_receive`), `sys/nfs/nfs_socket.c` (`nfs_send`, the
  locks), `sys/nfs/rpcv2.h`, `xdr_subs.h`, `nfsm_subs.h`
- `sys/nfs/krpc_subr.c`, `nfs_boot*.c`
