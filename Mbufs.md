*Part B6, chapter 1 (The kernel: networking) · previous: [vnd, cgd and fss](Disk-pseudo-devices) · [contents](Home) · next: [Network interfaces (ifnet)](Network-interfaces)*

# Mbufs

Every packet in the kernel, every byte waiting in a socket buffer, every
address and control message passed with `sendmsg(2)` travels in
**mbufs**: small fixed-size buffers linked into chains.  The design is
4.2BSD's, and it is built around two facts of network code: headers are
added and stripped at the front, and data is passed between layers far
more often than it is changed, so copying should be rare and sharing
cheap.  This chapter covers the structure, how mbufs and their storage
are allocated and shared, the operations protocols use, and the rules
that keep chains sound.

## One mbuf

An mbuf is `MSIZE` bytes from a pool: 512 on amd64 and on aarch64 with
4 KiB pages, 256 with larger pages (`<machine/param.h>`).  It starts
with a header, `struct m_hdr` (`sys/sys/mbuf.h`):

| Field | Meaning |
|---|---|
| `m_next` | the next mbuf of the same chain (the same packet or record) |
| `m_nextpkt` | the first mbuf of the next chain in a queue |
| `m_data` | where this mbuf's data starts |
| `m_len` | how many bytes of data this mbuf holds |
| `m_flags` | `M_EXT`, `M_PKTHDR`, `M_EOR`, link-layer and protocol bits |
| `m_type` | `MT_DATA`, `MT_HEADER`, `MT_SONAME`, `MT_CONTROL`, `MT_OOBDATA`, ...; `MT_FREE` once freed |
| `m_owner` | the owner for `MBUFTRACE` accounting |
| `m_paddr` | the mbuf's own physical address where the pool knows it |

The rest of the mbuf is a union, and which arm is used depends on the
flags:

- **Plain mbuf**: the data area `m_dat`, `MLEN` bytes.
- **`M_PKTHDR`**: the first mbuf of a packet also carries
  `struct pkthdr` (`m_pkthdr`); the data area `m_pktdat` shrinks to
  `MHLEN` bytes.  On amd64 `MLEN` is 456 and `MHLEN` 400.
- **`M_EXT`**: the data lives in **external storage**; the space after
  the (optional) packet header holds `struct _m_ext`, which describes
  it, and `m_data` points into that storage.

`m_data` need not point at the start of the buffer.  Leaving room in
front (`M_LEADINGSPACE`) is what makes prepending a header cheap, and
`m_adj()` trims from either end by moving `m_data` or shortening
`m_len`.  `mtod(m, type)` is the cast of `m_data` to a pointer type.

### The packet header

`struct pkthdr` belongs to the packet, not to the mbuf it sits in:

- `len`, the length of the whole chain, which must equal the sum of
  the `m_len` (`m_verify_packet()` checks it under `DIAGNOSTIC`);
- the receiving interface, stored as an **index**, not a pointer
  (`m_set_rcvif()`).  An interface may detach while its packets are
  still queued, so the pointer is looked up when needed and held for
  the time of use: `m_get_rcvif_psref()` / `m_put_rcvif_psref()`, which
  may sleep in between, or `m_get_rcvif()` / `m_put_rcvif()` inside a
  pserialize read section, which may not.  The same union serves
  drivers and protocols as a private context pointer (`M_SETCTX`)
  while a packet is theirs;
- `csum_flags` and `csum_data` for checksum offload (below);
- `segsz` for TCP segmentation offload, `ether_vtag` with `M_VLANTAG`;
- the list of **tags** (below);
- ALTQ's classification fields.

## External storage

Data that does not fit in the mbuf goes into external storage.
`struct _m_ext_storage` records the buffer (`ext_buf`, `ext_size`),
how to free it (`ext_free`, `ext_arg`; none for a cluster or a
`malloc` buffer), a reference count, and either the buffer's physical
address (`ext_paddr`) or, for loaned user pages, the pages
themselves (`ext_pgs`).  Three kinds exist, told apart by flags:

- **Clusters** (`M_EXT_CLUSTER`): buffers of `MCLBYTES` (2048) from a
  pool cache of their own, `MCLGET()` / `m_clget()`, or an mbuf and a
  cluster in one call with `m_getcl()`.  A cluster never crosses a page
  boundary, so it is physically contiguous, and the pool records its
  physical address, so bus_dma(9) loads it without a page-table lookup
  (`_bus_dmamap_load_mbuf()` in each port's `bus_dma.c` switches on
  `M_EXT_CLUSTER` and `M_EXT_PAGES`).
- **Jumbo clusters (aiBSD)**: the same in every respect, of one larger
  size, a page (`MJUMPAGESIZE`), from a pool cache of their own
  (`mjumpgpl`).  `m_cljget(m, how, size)` attaches a cluster of a given
  size, `m_getjcl()` returns an mbuf with one, and `m_get2(size, ...)`
  picks the smallest of mbuf, cluster and jumbo cluster that holds
  `size` bytes in one piece; these are FreeBSD's interfaces, for code
  that comes from there.  Sizes above a page are not offered: a
  cluster must be physically contiguous even when the pool grows from
  an interrupt handler, and runs of pages cannot be allocated there.
  The sizes are a table (`mjumbo_classes`), so another size is an
  entry once that changes.
- **Other storage**: `MEXTMALLOC()` for a malloc(9) buffer, `MEXTADD()`
  for any buffer with its own free routine.  The socket layer uses
  `MEXTADD()` to **loan** a sender's user pages to the network instead
  of copying them (`sosend_loan()`, `M_EXT_PAGES | M_EXT_ROMAP`), but
  only in kernels without `MULTIPROCESSOR`: elsewhere
  `sock_loan_thresh` is -1 and every send copies.

### Sharing by reference

A **shallow copy** (`m_copym()`, `m_copypacket()`, and `m_split()` of
an mbuf with storage) gives the copy its own mbuf header pointing into
the same external storage.  The reference count and the description of
the storage live in **one** of the sharing mbufs, the one that
allocated it; the others point to it through `m_ext_ref`
(`MCLADDREFERENCE`), and `m->m_ext` always means "the storage
description in `m->m_ext_ref`".

Freeing follows from that (`m_ext_free()`, `sys/kern/uipc_mbuf.c`):

- dropping a reference that is not the last one frees a borrowing mbuf
  at once, but **not** the mbuf that holds the description: it stays
  allocated, its data no longer used, until the last sharer is gone;
- dropping the last reference frees the storage (back to its cluster
  pool, chosen by `ext_size`, or through `ext_free`), and, if the last
  sharer was a borrower, the describing mbuf with it.

The count is changed atomically, with `membar_release()` before the
decrement and `membar_acquire()` after the last, so that every
sharer's last reads of the buffer happen before it is reused.  A sole
holder drops the count without an atomic operation: nobody else can
take a reference to storage that only it can reach.

**Shared storage is read-only.**  `M_READONLY(m)` is true when the
storage is shared (`ext_refcnt > 1`), mapped read-only, or not marked
`M_EXT_RW`; `M_LEADINGSPACE` and `M_TRAILINGSPACE` then report no room,
so `M_PREPEND` allocates a new mbuf instead of writing in front of
someone else's data.  Code that must change bytes in place (NAT,
checksum fixes, IPsec) calls `m_makewritable(&m, off, len, how)`, which
copies exactly the shared parts of that range into private storage.
Writing through `mtod()` into a chain received from elsewhere without
it changes every copy: the retransmission queue's, bpf's, a multicast
sibling's.

## Chains, packets and queues

A **chain** is mbufs linked by `m_next`; a **packet** is a chain whose
first mbuf has `M_PKTHDR`, and **only** the first.  Queues of packets
(interface queues, socket buffers, reassembly lists) link the first
mbufs of chains through `m_nextpkt`; `MBUFQ_*` in `sys/sys/mbuf.h` is a
SIMPLEQ built that way.  A packet handed to another layer has
`m_nextpkt` NULL.

**Contiguity is not given.**  A header may be split across mbufs,
however small it is: the driver decided where the first mbuf ends.
Before a protocol casts `mtod()` to a header structure, it makes sure
that many bytes are in the first mbuf:

```c
if (m->m_len < sizeof(struct ip) &&
    (m = m_pullup(m, sizeof(struct ip))) == NULL) {
	/* m_pullup() freed the chain */
	IP_STATINC(IP_STAT_TOOSMALL);
	return;
}
ip = mtod(m, struct ip *);
```

- `m_pullup(m, len)` makes the first `len` bytes contiguous in the
  first mbuf, which it may replace, and frees the whole chain when it
  cannot (len above `MHLEN`, or no memory).  The returned pointer is
  the chain from now on; the old one is invalid either way.
- `m_pulldown(m, off, len, &offp)` makes `[off, off+len)` contiguous
  somewhere in the chain without touching what lies before `off`; the
  IPv6 stack uses it to walk extension headers.  `M_REGION_GET` wraps
  it.
- `m_copyup()` does what `m_pullup()` does but puts the data at an
  offset, so that a header lands aligned; `M_GET_ALIGNED_HDR` uses it
  on strict-alignment ports, where a 4-byte field at an odd address
  traps.
- `m_ensure_contig()` is `m_pullup()` that keeps the chain on failure.

**Any pointer into the data is stale after an operation that may
reallocate.**  `m_pullup`, `m_pulldown`, `m_makewritable`, `M_PREPEND`,
`m_defrag` and `m_copyback_cow` may move the bytes; a header pointer
taken before them must be taken again after.

The rest of the toolkit, all in `uipc_mbuf.c` and mbuf(9):

| Operation | Function |
|---|---|
| read bytes out of a chain | `m_copydata()` |
| write bytes in, extending the chain | `m_copyback()`; `m_copyback_cow()` when it may be shared |
| room for a header in front | `M_PREPEND()` (uses leading space or `m_prepend()`) |
| trim front or back | `m_adj()` (negative length trims the tail) |
| split a chain at an offset | `m_split()` |
| append a chain | `m_cat()` |
| shallow copy / deep copy | `m_copym()`, `m_copypacket()` / `m_dup()` |
| one buffer from many (for DMA with few segments) | `m_defrag()` |
| build a packet from a driver buffer | `m_devget()` |
| run a function over a range | `m_apply()` |
| packet header to another mbuf | `m_move_pkthdr()` (moves the tags), `m_copy_pkthdr()` (copies them) |

## Packet tags

Information that rides with a packet but has no field in the header is
a **tag** (m_tag(9)): a `struct m_tag` (type, length) followed by the
data, allocated with `m_tag_get()`, put on the packet with
`m_tag_prepend()`, found with `m_tag_find()`.  Examples are npf's state
(`PACKET_TAG_NPF`), IPsec's "already processed" mark, NAT-T ports, the
sending socket, 802.11 transmit parameters.  The types are
`PACKET_TAG_*` in `sys/sys/mbuf.h`.  Tags belong to the packet header:
`m_free()` of the first mbuf deletes them, `m_copy_pkthdr()` copies
them (and may fail to, leaving none), `m_move_pkthdr()` moves them.

## Checksum offload

`csum_flags` carries checksum work between the stack and drivers.

**Output.**  A protocol that leaves a checksum to the hardware sets the
bit for it (`M_CSUM_IPv4`, `M_CSUM_TCPv4`, `M_CSUM_UDPv6`, ..., or
`M_CSUM_TSOv4` with `segsz` for segmentation) and records where the
checksum goes in `csum_data`: the high 16 bits are the length of the
IP header, the low 16 the offset of the checksum field in the
transport header.  Just before the interface, `ip_output()` compares
the bits with what the interface does (`if_csum_flags_tx`) and
computes the rest in software (`in_undefer_cksum()`,
`in_undefer_cksum_tcpudp()`, `sys/netinet/in_offload.c`; the IPv6
counterparts in `in6_offload.c`).  The same happens to a copy that
never reaches the hardware, such as the copy of a multicast packet
looped back to local listeners (`ip_mloopback()`).

**Input.**  A driver that checked a checksum sets the bit for it, and
the `_BAD` bit if it failed (`M_CSUM_IPv4_BAD`, `M_CSUM_TCP_UDP_BAD`);
the protocol trusts them only if the interface is configured to
(`if_csum_flags_rx`).  A driver that only summed the data sets
`M_CSUM_DATA` with the sum in `csum_data`, not inverted, so that
fragments can be added up, and `M_CSUM_NO_PSEUDOHDR` if the
pseudo-header is not included.

## Allocation, limits and memory pressure

Mbufs come from the pool cache `mbpl`, clusters from `mclpl`, page
clusters from `mjumpgpl` (`mbinit()`); all three are at `IPL_VM`, so
any interrupt handler may allocate and free.  `how` is `M_WAIT` or
`M_DONTWAIT` (`M_WAITOK` / `M_NOWAIT`):

- `m_get(M_WAIT, ...)` does not fail; it may sleep.
- **Clusters have a hard limit**, `kern.mbuf.nmbclusters` (by default
  1/16 of RAM in clusters, at least 1024, at most
  `kern.mbuf.nmbclusters_limit`; raise-only at run time), and are
  allocated with `PR_LIMITFAIL`: at the limit even `M_WAIT` fails, and
  "mclpool limit reached" is logged once a minute.  After `MCLGET()`
  check `M_EXT`; `m_getcl()` returns NULL.  `kern.mbuf.nmbjumbop`
  limits page clusters; by default it follows `nmbclusters` (the same
  memory), set by hand it stays.
- **Interrupt context must use `M_DONTWAIT`** and handle NULL, usually
  by dropping the packet and counting it.
- Low-water marks (`kern.mbuf.mblowat`, `mcllowat`) keep some objects
  in the caches for a system under memory pressure; a diskless machine
  needs mbufs for the page daemon to write pages to swap over NFS.

When a pool runs short its **drain hook** `mb_drain()` asks every
protocol (`pr_drain`: IP reassembly queues, TCP's out-of-order data)
and, outside hard interrupts, every interface (`if_drain`) to give
mbufs back; it runs under the kernel lock.

**Accounting.**  `netstat -m` shows the per-type counts
(`kern.mbuf.stats`, kept per CPU) and the pools.  A kernel with
`options MBUFTRACE` also records, per mbuf, an **owner**
(`struct mowner`: a driver's receive ring, a socket buffer), moved
along with `MCLAIM()` as the packet changes hands; `netstat -mss`
(`-v` for more) lists what each owner holds (`kern.mbuf.mowners`), which finds a leak
by its owner.

## Rules for contributors

1. **One owner at a time.**  An mbuf has no lock.  A chain belongs to
   whoever holds the pointer; handing it on (queueing, passing to the
   next layer) ends one's rights to it.  The only shared state is the
   reference count of external storage, which is atomic.  Do not keep
   a pointer to a packet after enqueueing it.
2. **Every path frees or passes on.**  A function that takes a chain
   either passes it on or frees it with `m_freem()`, on every error
   path.  Functions that free on failure (`m_pullup`, `m_pulldown`,
   `M_PREPEND` with `M_DONTWAIT`, `m_copyup`) leave nothing to free.
3. **Check contiguity before casting,** and re-take pointers after any
   call that may reallocate.
4. **Make storage writable before writing** (`m_makewritable`), unless
   the mbuf was allocated here.
5. **`M_PKTHDR` on the first mbuf only, with `m_pkthdr.len` right.**
   `m_verify_packet()` (`M_VERIFY_PACKET`, `DIAGNOSTIC`) checks the
   length, that no mbuf is freed, that `m_nextpkt` is NULL and that
   every `m_data` lies inside its buffer; the "first mbuf only" check
   is still disabled there, because older code keeps the flag on later
   mbufs.
6. **The receiving interface is an index;** look it up with a psref
   or inside a pserialize section, never cache the pointer.
7. **Allocation in interrupt context does not wait,** and a cluster
   allocation may fail even when waiting.

## Source pointers

- `sys/sys/mbuf.h`: the structures, flags, macros, `MBUFQ`, tags,
  rcvif helpers
- `sys/kern/uipc_mbuf.c`: allocation, limits, copy, pullup, free,
  tags, `MBUFTRACE`; `sys/kern/uipc_mbufdebug.c`: `m_examine()`
  (decoding a packet for debugging)
- `sys/netinet/in_offload.c`, `sys/netinet6/in6_offload.c`: software
  checksums for what the hardware does not do
- `sys/kern/uipc_socket.c`: `sosend()` and page loans
- `sys/arch/*/*/bus_dma.c`: `_bus_dmamap_load_mbuf()`
- Tests: `tests/rump/rumpnet/t_mbuf_jumbo` (rump) and
  `tests/modules/t_mbuf_jumbo` (kernel module `mbuf_jumbo_tester`) for
  the cluster sizes, sharing and limits
- mbuf(9), m_tag(9), `netstat -m`
- Further reading: Leffler, McKusick, Karels and Quarterman, *The
  Design and Implementation of the 4.3BSD UNIX Operating System*, for
  the design's origin
