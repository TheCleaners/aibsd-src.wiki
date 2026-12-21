*Project · [Roadmap](Roadmap) · [Backlog](Backlog) · [Plans](Plans) · [contents](Home)*

# Roadmap

The plan of record for aiBSD as a whole: what
to build, in what order, and why that order.  Per-area plans (such as
[Plan: files, mmap, memory, attach](Plan-files-mmap-memory-and-attach))
sit under it and detail one milestone each.

## Targets

First a **desktop workstation**: a current AMD GPU through amdgpu, a
Wayland compositor, current CPUs at full speed and power efficiency,
USB4 and Thunderbolt docks.  Then a **developer platform**: LLVM and GCC
at full strength, debuggers, sanitizers, profilers.  Servers, VM hosts
and laptops are not first priorities, though much of the work serves
them too.

## Principles

- **Imports stay pristine; the build glue is generated.**  Every large
  upstream (Linux DRM, GCC, LLVM, Mesa) is imported unchanged, and the
  BSD make glue is generated from the upstream's own build system
  (Kbuild lists, GCC's configure, CMake, meson).  Updating becomes
  re-import plus re-generate, not hand-editing thousands of lines.
- **Full strength by default, lighter by selection.**  Components are
  built with their useful features on.  Smaller systems come from
  additive presets or from choosing components; the build adds whatever
  a chosen component depends on.  Components are coarse-grained.
- **Fix the core, don't work around it.**  Where an import exposes a
  gap in NetBSD's kernel or libraries, the gap is fixed there, with
  tests.  Stubs are temporary steps only.
- **Linux underneath, NetBSD on top.**  Ported Linux code serves
  NetBSD interfaces: wscons, drvctl and devpubd, envsys, kqueue.
- **Adapt to measurements.**  Sizes, timeouts and rates that depend
  on the machine or the path (buffer sizes, retry times, read sizes)
  are derived from what is measured at run time, not fixed constants:
  a constant right for one link or device is wrong for the next.  The
  network boot loader's retry times and NFS read sizes are the model
  ([boot loader](The-boot-loader#network-boot-that-adapts-to-the-path)).
- **Measured, not assumed.**  Upstream test suites (libc++, GCC,
  compiler-rt, lld, Mesa) run against NetBSD in a VM; libm accuracy is
  checked against MPFR.  Failures are classified as NetBSD gap, upstream
  bug, or environment.
- **Borrow with provenance.**  Missing library code comes from FreeBSD
  first, LLVM libc (correctly rounded C23 math), or musl, under their
  licences, with tests.  NetBSD bugs found on the way are reported
  upstream.

## Where things stand

From a source survey and test runs on NetBSD-current (amd64), late 2026,
updated as milestones land.

| Area | State |
|---|---|
| GNU toolchain | GCC 14.4 (16.x current), binutils 2.46, gdb 17.1: maintained, partly mechanized (`mknative-gcc`), NetBSD's changes made in place; GCC 16.2, binutils 2.47 and gdb 18.1 imported pristine replace them in [T2](Plan-Toolchain-and-C-library) |
| LLVM | 23 on trunk (T1): imported pristine, built from generated Makefiles (one tree merged for x86_64 and i386); clang, lld, `libLLVM.so`, libunwind in libc, libc++ on libc++abi, the sanitizers, under `/usr/lib/llvm-23`.  clang's, lld's and compiler-rt's suites run on the target; compiler-rt's remaining failures are classified in T2; no lldb yet |
| Userland imports | current (OpenSSL 3, OpenSSH 10, SQLite, xz, zstd, libarchive, unbound, ACPICA) |
| libc | robust and process-shared mutexes, condition variables, rwlocks and barriers on futexes, and the POSIX 2024 clock waits (C1); `uselocale` (C2a); still missing about 150 C23 libm functions, `<stdbit.h>` and `<stdckdint.h>`, C23's other additions, POSIX 2024's (`setresuid`, `_Fork`, `sig2str`, `posix_getdents`, `O_CLOFORK`, ...) and several common Linux names; `_POSIX_VERSION` 200112L.  Closed in lockstep with GCC 16 ([T2](Plan-Toolchain-and-C-library)) |
| libm | mostly under 1 ulp, several 1–3 ulp; x87 `acos` loses up to 2^18 ulp near 1 (reported) |
| Locale data | old; differs from what current software expects |
| Kernel: CPU | AVX-512, SMAP, x2APIC, microcode; not AMX, CET, PKU (memory protection keys), LA57, hybrid cores |
| Kernel: power | ACPI P-states, which work on current AMD processors (boost included); no AMD CPPC or Intel HWP control, idle states chosen without the next timer, periodic tick, no s0ix |
| Kernel: scheduling | 4BSD (default) or M2, chosen at compile time; knows SMT and packages, not shared caches, core ranking or hybrid cores; no balancing between busy CPUs; no `sched` probes, and no tests beyond the POSIX calls |
| Kernel: buses | xHCI incl. SuperSpeedPlus; no IOMMU, USB4, Thunderbolt, Type-C, PCIe AER or Resizable BAR |
| Kernel: other | no evdev, no user superpages, Wi-Fi stops before Wi-Fi 6 (the drivers' net80211 predates 802.11n; FreeBSD's current stack is in the tree beside it with no driver on it yet, [N6](#phase-2--the-desktop)), old ZFS port |
| File systems | ext2fs reads ext4's extents but writes none of ext4's current features, so volumes made by today's Linux installers mount read-only; no journal replay, no fscrypt, no btrfs or XFS; FreeBSD's UFS2 flag bits clash with NetBSD's |
| Storage | direct I/O on most file systems; no DAX or persistent memory, no multipath of any kind (below) |
| Disk encryption | cgd; no LUKS format, no VAES |
| Networking | no Broadcom NetXtreme-E (bnxt) driver, no LRO/GRO in the IP stack, no UDP segmentation offload, no offloads or jumbo frames in vioif(4), no RDMA |
| DRM | Linux 7.3: virtio-gpu, bochs, ast, vgem, vkms ported; amdgpu runs on real hardware (discrete and integrated GPUs) and radeon on a GCN-era integrated GPU, each with the console on drmfb; dma-buf and sync files complete; console client; virgl kernel path verified |
| Kernel: device power | suspend and resume (pmf); no runtime power management of idle devices, no D3cold, no suspend-to-idle (s0ix), no hybrid-graphics switching |
| Mesa | 26.3.1 from generated Makefiles on x86 where LLVM is built, with radv (Vulkan) and VA-API on amd64 ([plan](Plan-Mesa-26)); 21.3.7 on the other ports; no lavapipe, anv or venus yet |
| Desktop services | no D-Bus, seat manager or session tracking; device events exist (drvctl, devpubd) |
| Wi-Fi security | WPA2 personal and enterprise (wpa_supplicant 2.11); no protected management frames (802.11w) in net80211, so no WPA3 on any driver |
| Audio | audio(4) with in-kernel mixing; no sound server; display audio only where the GPU's HD Audio function is driven by hdaudio(4) |
| Bluetooth | classic HID; btsco(4) narrowband voice; A2DP through bta2dpd(8), SBC only, set up by hand; legacy PIN pairing; no LE profiles |
| Service startup | `/etc/rc` runs the rc.d scripts one at a time in `rcorder`'s order, though their PROVIDE/REQUIRE lines already form a dependency graph; no readiness signal, supervision or event-started services |
| Build system | BSD make and `bsd.*.mk`: one directory per program or library, ordered in `SUBDIR` levels; no precompiled headers, no rebuild on changed flags (meta mode exists, unused), no `compile_commands.json` |

## Storage and networking gaps

What NetBSD has and lacks in the areas a workstation or server with
fast storage and networking relies on, and the starting points for each.

**Direct I/O.**  `O_DIRECT` bypasses the page cache through
`genfs_directio()` (`sys/miscfs/genfs/genfs_io.c`), which the file
systems built on genfs use: FFS, LFS, chfs, NFS and puffs.  ext2fs
does not, so `O_DIRECT` there is ordinary buffered I/O.  Direct I/O
also falls back to buffered I/O, without telling the caller, while the
file is memory-mapped (`VV_MAPPED`): stabilizing the block map would
need the vnode's getpages lock, which cannot be held while wiring the
user's buffer pages.  A program that relies on `O_DIRECT` for its own caching or
for crash consistency gets neither on those paths.

**No DAX, no persistent memory.**  There is no driver for
byte-addressable persistent memory and no file-system mode that maps
storage pages straight into a process (Linux's DAX).

**No multipath.**  A device reachable over several paths appears once
per path, and nothing combines them: there is no device-mapper
multipath target, no SCSI ALUA (asymmetric access states), and no NVMe
ANA (asymmetric namespace access).  nvme(4) declares the namespace's
multipath capability field (`nmic` in `nvmereg.h`) but does not use
it.  There is no NVMe over Fabrics (TCP or RDMA) initiator either;
it and iSCSI both need K16's layer before they are usable for a root
device.

The single-path case is the common one: a disk that resets and comes
back.  When a disk driver detaches it revokes the device's vnodes --
sd(4) (`sys/dev/scsipi/sd.c`), ld(4) (`sys/dev/ld.c`) and wedges
(`sys/dev/dkwedge/dk.c`) all call `vdevgone()` -- so a mounted file
system keeps a reference to a dead vnode, and a disk that reappears is
a new device instance that the mount is not rebound to.  scsipi retries
a command a fixed number of times (`xs_retries`, `scsipi_base.c`) for
resets and selection timeouts and then passes the error up; WAPBL
counts journal write errors (`wl_error_count`, `vfs_wapbl.c`) and
panics on some commit-write failures; FFS returns `EIO`/`ENXIO`.
Nothing above the driver holds I/O back and waits for the device, so
a reset that outlasts the driver's retries costs the mount, and on the
root file system the machine.  Planned:
[K16](#phase-3--developer-platform-and-buses).

**A network root and its interface.**  For a root over NFS the
identity is the server and its export, and each network interface that
reaches the server is a path.  The same interface coming back -- a USB
network adapter reset or replugged, a driver re-enumerating its device
-- is the single-path case; failing over to another interface (wired to
wireless, for example through lagg(4)'s `failover` protocol) is the
multipath case.  NFS itself solves two parts of the problem, and they
are the precedent K16's disk layer follows: a **hard** NFS mount holds
I/O and retries instead of failing; and NFSv3's unstable writes keep
every acknowledged write on the client until a `COMMIT` has made it
stable on the server, and a changed write verifier (the server
restarted) makes the client write them again.  The third part,
restoring the path, is in the kernel for the single-path case
(`sys/nfs/nfs_bootroot.c`): once the root is mounted it records what
the root is (server and export) and how its path was set up (link
address, address, netmask, MTU, default gateway).  When the interface
detaches its address and routes go with it and the path is lost;
userland, which lives on the root, cannot run to restore it.  The
kernel looks for an interface with the same link address -- soon after
any attach, and at intervals that double up to 8 s while the path is
lost -- and gives it the recorded setup.  It only adds, and only to an
interface without an IPv4 address; one that userland has configured is
taken as the path as it is.  The setup works on the interface itself,
not its name, held only for each step so that a detach need not wait
for the link wait; before the flags and again before the address it
checks, under the interface's ioctl lock, that the interface is still
attached at that index with the path's link address and has no IPv4
address, so another adapter that takes a gone interface's name never
gets the root's address; the default route is added only while the
interface still has the address.  The take happens under the lock the
detach hook takes, after checking that the interface is still attached
and still has the link address, so a detach in between is never missed
(`tests/models/vfs/NfsRootPath.tla`).  `vfs.nfs.root.*` shows the
server and export, the interface, the usable paths and the counts;
`vfs.nfs.root.reattach=0` leaves a returning interface alone, and
setting it back to 1 while the path is lost starts the search at once
(diskless(8)).  Failover to another interface is a hook only
(`nfs_bootroot_path_lost`, `nfs_bootroot_path_take`), for a later
policy.  The record of a target and its paths (`<sys/storpath.h>`:
usable paths, hold time, counts, one log line per event) is shared with
K16's disk layer
([K16, the network root](#phase-3--developer-platform-and-buses)).
Checked in a virtual machine with its root on NFS over vioif(4)
(`tests/fs/nfs/nfsroot`); a USB adapter on real hardware is not yet
tested ([Backlog](Backlog#testing)).

**Disk encryption.**  cgd(4) is the counterpart of Linux's dm-crypt:
a block device encrypting another.  It does not read or write the LUKS
on-disk format, and NetBSD's dm(4) has no `crypt` target, so disks
encrypted under Linux cannot be opened.  cgd calls the kernel's AES
code (`aes_*`) directly, while hardware engines such as qat(4) are
reached only through opencrypto(9), so cgd cannot use them; and the AES
code has no VAES (vector AES on AVX-512 or AVX2) implementation, the
fastest path on current x86 CPUs.

**No squashfs.**  There is no squashfs file system, so Linux live and
installer media, AppImages, snaps, container image layers and the
read-only images of embedded systems cannot be mounted; squashfuse
through puffs is the only way, and a slow one.  A read-only kernel
driver is a moderate job: the format is documented, and its
decompressors are mostly in the kernel already (zlib, xz; zstd and lz4
with ZFS).  Linux's driver is GPL; squashfuse (BSD-2-Clause) is a
reference.  Creating images (mksquashfs) is GPL userland.

**Hashes and signatures.**  The kernel's hashes (SHA-1, SHA-2, SHA-3,
BLAKE2s, in `common/lib/libc/hash`) are C only: no SHA-NI or ARMv8 SHA
instructions, and no implementation chosen per CPU as AES and ChaCha
have.  GCM's GHASH has no carry-less-multiply (PCLMUL) path.  There is
no BLAKE3, xxHash or accelerated CRC32C for file systems, no HKDF for
per-file keys (fscrypt), and public-key verification is Ed25519 only
(libsodium's kernel subset): no RSA or ECDSA, which signed modules
and kernels would want unless they use Ed25519.

**Post-quantum cryptography.**  Urgency rose in December 2026, with
government advice to move to PQ algorithms at once.  User space has
the algorithms:
OpenSSL 3.5 in base implements ML-KEM, ML-DSA and SLH-DSA (and offers
the hybrid X25519MLKEM768 TLS group), OpenSSH 10.6 uses the hybrid
`mlkem768x25519` key exchange.  Still to do:

- **An inventory** of what negotiates or signs with classical
  algorithms only: base programs linking OpenSSL with older defaults,
  racoon (IKEv1 only, no PQ key exchange; IKEv2 with ML-KEM, RFC 9370
  multiple key exchanges, means another IKE daemon), set and package
  signatures (netpgp, pkgsrc), Unbound/DNSSEC.
- **WireGuard**: its handshake is classical, and its 256-bit
  pre-shared key is the hook its author recommends: shared offline,
  or produced by PQ key exchanges run through the tunnel and renewed
  by a daemon (Rosenpass's design).  wg(4) takes a pre-shared key only
  when a peer is added (`wgconfig add peer --preshared-key`); there is
  no way to change it on a live peer, which a renewing daemon needs:
  a set-peer ioctl and `wgconfig set peer <name> preshared-key`, the
  new key used from the next handshake (as Linux's `wg set`).  This is
  the first PQ step, small and in the kernel.  A WireGuard v2 with
  PQ primitives is being designed upstream; wg(4) is NetBSD's own
  BSD-licensed implementation, so v2 means implementing it from the
  published protocol when it is out.
- **Kernel signatures** (B3, signed modules): ML-DSA and SLH-DSA
  verification in the kernel, alone or hybrid with Ed25519; SLH-DSA
  needs only the hashes, which makes SHA-2/SHA-3 acceleration above
  matter for boot time.
- **Symmetric** (cgd, fscrypt, IPsec ESP, kernel TLS records) stays as
  it is with 256-bit keys; the key exchanges that set them are the
  part that changes.

**The packet path and the kernel lock.**  `NET_MPSAFE` (a `defflag`
in `sys/conf/files`) is off in GENERIC, so much of the packet path
still runs under the kernel lock.  Drivers that already spread work
over several transmit and receive queues with an interrupt each (wm,
ixgbe, ixl, mcx) gain little: receive work from all their queues is
serialized again once it enters the stack.  Turning `NET_MPSAFE` on
by default, and fixing what then breaks, comes before any other
throughput work.

**Toward a kernel without the kernel lock.**  The goal is a kernel in
which nothing takes `kernel_lock`.  NFS and the network stack come
first: diskless machines and network throughput meet the lock before
anything else ([Backlog](Backlog#netbsd-core-changes), core change 88;
`NET_MPSAFE` above).  After them the work follows measured
contention, in the order DTrace stacks on `_kernel_lock` give.  The
acceptance test is the scalable commutativity rule (Clements et al.,
SOSP 2013): system calls that commute, such as lookups of different
names or faults on different pages, must not conflict in the kernel,
on the kernel lock or any other shared line.  For the network stack
the model is partitioned, per-connection processing, each connection
handled on one CPU from the receive queue to the socket
(Affinity-Accept, EuroSys 2012; Fastsocket, ASPLOS 2016).  The spin
locks that remain are candidates for a verified high-throughput
kernel lock of the brg-pk kind
([phase 4](#phase-4--depth), Gwynne et al., 2026).  Recovery adds a
reason: a crash kernel trusts a structure of the dead kernel only if
its lock was free at the crash, and under one big lock nothing can be
trusted ([H1](#phase-3--developer-platform-and-buses)).  The page daemon
is part of the same track: more than one reclaim thread, sharded page
queues and batched shootdowns
([K20](#phase-3--developer-platform-and-buses)).

**Freeing what lock-free readers may still see.**  Code that drops a
lock for readers needs to free an object only once no reader can
still hold it.  `pserialize_perform()` waits for that in thread
context, one grace period per call; `pserialize_defer()` (aiBSD)
queues the free per CPU and frees in batches after one grace period
each, from anywhere a writer may run
([how it works](Reading-without-locks#deferred-frees-pserialize_defer-aibsd)).
Still missing: allocator integration in the way FreeBSD's SMR is
built into UMA, where a freed item is reused only after readers have
moved on; the LinuxKPI's `call_rcu()` (one list under one lock,
drained by one thread) on the per-CPU queues; and references for
long readers that sleep, which psref(9) gives only at the cost of
binding the reader to its CPU
([Backlog](Backlog#netbsd-core-changes), core change 89).
Removing the kernel lock from NFS and the network stack, and K17's
metadata paths, need it first.

**Routing table: one path, any source.**  The routing table holds one
route per destination: no multipath (ECMP) routes spreading flows over
several next hops, and no source-specific routes, which IPv6
multihoming and mesh routing protocols need to pick the next hop by
source prefix as well as destination
([Backlog](Backlog#netbsd-core-changes), core change 90).  The network
root's own multipath (core change 69) and N7 build on it.

**Network drivers and offloads.**  There is no driver for Broadcom's
NetXtreme-C/E family (bnxt), common in servers and on 25–200 Gb/s
adapters.  OpenBSD's bnxt(4) is the port candidate (a plain driver, as
NetBSD's are); FreeBSD's is built on its iflib framework and is the
reference for the RDMA side.  Offloads can be advertised: `IFCAP_LRO`,
`IFCAP_TSOv4` and `IFCAP_TSOv6` exist in `net/if.h`.  What the stack
lacks is software receive coalescing (Linux's GRO, FreeBSD's LRO):
without it every received segment goes up the stack on its own, which
limits single-flow receive rates at high link speeds.  FreeBSD's
`tcp_lro.c` (BSD-2-Clause) is the port reference.  Its absence, and the
absence of UDP segmentation offload, are core changes 91 and 92 in the
[Backlog](Backlog#netbsd-core-changes).

**virtio network throughput.**  One TCP stream is bound by the work its
sending thread does per segment: each 1448-byte segment is copied in
from user space, checksummed in software, and passed through
`tcp_output()`, `ip_output()` and the driver's start routine on its
own.  Checksum offload removes the checksum; TSO hands the driver up to
64 KiB at a time, so the copy stays but everything after it runs once
per 64 KiB instead of once per segment.  A larger MTU cuts the
per-packet cost in every layer and at both ends, also for receivers
without coalescing and for NFS, whose 8 KiB reads and writes then
travel in one frame instead of six.  vioif(4), the network driver of
virtual machines, negotiates none of this: no checksum offload, no TSO, no mergeable receive buffers, no
MTU feature, receive buffers of one 2 KiB cluster, and no interface
capabilities, though the stack has `IFCAP_CSUM_*` and
`M_CSUM_TSOv4`/`M_CSUM_TSOv6` and the virtio header carries the
fields.  The steps, each measured in both directions at 1500 and 9000
bytes and with NFS reads and writes, are part of the kernel-lock work
above (core change 88):

1. **Checksum offload and TSO**: `VIRTIO_NET_F_CSUM` and
   `GUEST_CSUM`, `HOST_TSO4` and `HOST_TSO6`, mapped onto the stack's
   existing capabilities and mbuf flags.
2. **The receive path, reworked once**: mergeable receive buffers
   (`MRG_RXBUF`) with `GUEST_TSO4`/`GUEST_TSO6`, and
   `VIRTIO_NET_F_MTU` with a 9000-byte MTU.  A large packet arrives as
   a chain of page-sized clusters (`m_getjcl()`'s page class), not in
   9 KiB physically contiguous clusters, which a pool growing in
   interrupt context cannot promise (core change 80 in the
   [Backlog](Backlog#netbsd-core-changes)).
3. **Multiqueue with `NET_MPSAFE`**: multiqueue is compiled into the
   driver but gains nothing while the stack serializes again above it,
   and no kernel configuration except `ALL` enables `NET_MPSAFE`;
   `HASH_REPORT` gives each packet the device's flow hash, so one
   connection stays on one CPU as the per-connection model above wants.
4. **Interrupt coalescing** (`VIRTIO_NET_F_NOTF_COAL`), its parameters
   following the measured packet rate rather than fixed values.

**No RDMA.**  NetBSD has no RDMA or verbs stack: no kernel verbs
interface, no `rdma_cm`, no user-space verbs library, and so no
InfiniBand, RoCE or iWARP, and none of what runs on them (NVMe-oF over
RDMA, NFS over RDMA, MPI over verbs).  It is wanted; it is large, and
it needs a driver with RDMA hardware support (bnxt, mlx5) to be useful.
A software RoCE device on an ordinary NIC (Linux's rxe) is the usual
way to develop and test RDMA without RDMA hardware.

**Encrypted transport.**  TLS and QUIC run in user-space libraries
(OpenSSL in base; ngtcp2, quiche, msquic for QUIC), and work.  What
the kernel lacks is what makes them fast.  There is no kernel TLS
(Linux's `TCP_ULP "tls"`, FreeBSD's KTLS): the library does the
handshake and hands the session keys to the socket, and the kernel
encrypts records, so `sendfile()` sends file data encrypted without
copying it to user space, and a NIC with TLS offload encrypts it
inline.  FreeBSD's KTLS (BSD-2-Clause, with NIC offload) is the port
reference.  For QUIC over UDP there is `sendmmsg`/`recvmmsg`, but no UDP
segmentation offload (Linux's `UDP_SEGMENT`: many datagrams in one
call, QUIC's largest gain), no UDP receive coalescing, and no
per-socket pacing.  A QUIC transport in the kernel matters for kernel
users: SMB and NFS over QUIC, which also need the in-kernel TLS 1.3
handshake to be delegated to user space (Linux's `tlshd` model).

**Crypto offload.**  The kernel uses the CPU's AES instructions (AES-NI,
ARMv8) directly.  Crypto engines are reached only through
opencrypto(9): Intel QuickAssist (qat(4), the C2xxx, C3xxx, C62x and
D15xx generations, not the current 4xxx), and older or embedded ones
(hifn, ubsec, glxsb, VIA PadLock, Marvell CESA, Allwinner).  Nothing
offloads inline on a NIC (IPsec or TLS), and AMD's CCP is not
supported.  Only IPsec and `/dev/crypto` use opencrypto; cgd and
WireGuard call the software code.

The aim is offload for every user, not two.  One kernel interface
chooses, per request, between the CPU's instructions and an engine,
by what is present and what measures faster for the request's size;
cgd, WireGuard, kernel TLS, IPsec and the file systems (fscrypt-style
encryption, checksums) call it rather than their own code.  Beside
it, inline offload on NICs, where packets are encrypted on their way
out and decrypted on their way in: IPsec (ESP) and TLS records, on the
NICs that support it (Mellanox/NVIDIA ConnectX, Intel E800, Chelsio),
with the keys handed to the driver per flow.  Current QuickAssist
(4xxx) and AMD's CCP join the engines.

The same rule holds for compression and for storage.  A kernel
compression interface makes the same per-request choice between CPU
code (LZ4, zstd, their SIMD forms) and an engine (Intel IAA,
QuickAssist's compression, Apple's compression block); K14's memory
compressor, squashfs, ZFS and network compression call it.  Both the
crypto and the compression interface are asynchronous (submit, then
complete), so an engine can take requests in batches.  Storage
controllers that encrypt inline (the inline crypto engines of UFS and
eMMC, NVMe with a key per I/O) take the key and the data-unit number
with each I/O, as Linux's blk-crypto hands them: keyslots per device,
and a software fallback where the device has none or runs out; cgd,
swap and fscrypt-style file encryption are its users.  Self-encrypting
drives (TCG Opal) are a separate layer, the whole drive unlocked at
boot; policy may skip software swap encryption on them.  These
interfaces are roadmap item K15.  The rule:
K14's encryption and compression, cgd and the file systems call these
interfaces, never software code directly, and the choice between CPU
and engine is measured per request size, not fixed.

**Order for networking.**  Each step builds on the one before:

1. `NET_MPSAFE` on by default;
2. software receive coalescing (LRO), for TCP and UDP (core change 91);
3. TSO end to end, UDP segmentation offload (core change 92), per-CPU transmit queues,
   socket-buffer autotuning, per-socket pacing;
4. zero-copy send (`sendfile` and `MSG_ZEROCOPY`-style);
5. kernel TLS from FreeBSD, on the common crypto interface (K15);
   inline NIC offload for TLS and IPsec where drivers have it;
6. a kernel QUIC transport, for SMB and NFS over QUIC;
7. RDMA.

## Dependencies

The order follows from a few hard dependencies:

- Mesa's **LLVM drivers** (radeonsi, RADV, llvmpipe) need a current
  LLVM; its **virtio drivers** (virgl for GL, venus for Vulkan) need no
  LLVM.  So Mesa starts on virtio-gpu, in a VM, while LLVM is updated.
- The compilers' **runtime libraries** need the **libc** gaps closed
  before they are configured: the futex foundation and clock-selectable
  waits (C1, for LLVM 23), then C23's and POSIX 2024's additions, which
  is why T2 changes libc and the compilers in lockstep.
- **Wayland** needs **evdev** in the kernel (for libinput), a **seat
  manager**, **D-Bus**, and udev-style **device events** in user space.
- **USB4 and Thunderbolt** need an **IOMMU** for DMA isolation; so does
  safe GPU passthrough.
- **amdgpu on real hardware** needs a remote console (SSH or serial)
  first, and benefits from Resizable BAR and modern CPU power control.
- **CPU power and scheduling** (K1) need measurement first: energy
  counters, latency and idle residency.  K1 and device power (P1)
  share that measurement and the idle path, and deep idle pays off
  only with **tickless** timekeeping (K9, after K1 and before P1).
- **Storage that survives a lost device** (K16) is one of H1's
  reflexes; its path checker runs on K9's timers; its resident set is
  wired through K14's relocate-at-wiring rule (K14 (c)); NVMe over
  Fabrics and iSCSI need it before they serve a root device; its first
  slice comes early in the Raspberry Pi track (R1), and the diskless
  machines share its point 5.
- **Hardware error recovery** (K10) needs page retirement in UVM (on
  K14's page relocation) and
  a persistent record of fatal errors (the panic log); the memory
  decoding is per memory controller, so it follows the platforms the
  workstation targets.
- **GPU compute** (G4) needs core change 3 (MMU notifiers and page
  pinning, modelled first on Q2's teardown template) before KFD, and
  device-memory pages for shared virtual memory; its userland runs as
  Linux binaries, so it shares X2's needs (DRM and KFD ioctl
  translation, a Linux-shaped `/sys` view, the emulation root on K12);
  OpenCL through rusticl needs only Mesa's Rust step, and Vulkan compute
  through radv is there; G6's monitoring needs only the hwmon and sysfs
  bridges.
- **Toolchain alternatives** (T6) need the versioned installs of T1
  and T2; the compatibility set for the previous LLVM's libraries
  starts with the first LLVM update after 23.
- **Linux disks** (I1): fscrypt needs HKDF and fast hashes (I2);
  LUKS2 under LVM needs dm(4)'s targets as they are, thin and cache
  volumes need more.
- **FreeBSD disks** (I3): UFS2 needs nothing first; OpenZFS needs its
  crypto (I2's fast paths) and the kernel's kmem shapes mapped, which
  FreeBSD's layer shows; taskqueue(9) is in the tree.
- **Linux binaries** (X1): futexes (C1, done), epoll and the event
  interfaces as NetBSD has them; autoload after the audit.  Linux's
  namespace calls (`unshare`, `setns`, the `CLONE_NEW*` flags of
  `clone`) need K12's native namespaces first: `compat_linux` maps
  them onto that facility rather than carrying a second one.
- **Linux games** (X2): Steam's runtime needs user namespaces (X1 on
  K12); the games need `compat_linux`'s DRM and amdgpu ioctls and its
  futex and eventfd coverage, and a Linux userland with 32- and 64-bit
  Mesa under `/emul/linux`.  Native namespaces therefore come before
  the gaming item, and C5's containers build on the same facility.
- **Networking** (N1, N2): every throughput step needs `NET_MPSAFE`
  first; kernel TLS and NIC offload need the common crypto interface
  (K15).
- **Raspberry Pi** (R1–R9): V3D (R4) needs G1's Mesa 26 and, for
  large buffers, K14; HDMI audio (R5) needs M2's bridge (core change
  7); user-space GPIO (R3) needs rpifwgpio as a gpio(4) device, shared
  with P1; the camera (R7) needs K14's contiguous buffers and a
  capture interface libcamera can use; the A2DP comparison (R9) comes
  after R6.
- **Offload interfaces and memory** (K15, K14): K15 comes first, with
  cgd and swap encryption as its first users; K14's page relocation
  (a) needs nothing before it, its compressed memory (e) needs K15,
  and its proactive compaction (g) waits for (b)'s measurements.
- **Audio** (M1–M3): the sound server needs the Wayland session and
  D-Bus; Bluetooth audio routes through it; display audio needs the
  display-to-audio link of core change 7, and on SoCs the ASoC and
  DMA-engine bridges.
- **Distributed storage** (K17) needs deferred reclamation in the
  core (core change 89), MP-safe kernel RPC and partitioned network
  processing (N1, and the kernel-lock work above), and its transport
  from N7's overlay; its proofs use Q2's machinery.
- **Mesh networking** (N7) needs multipath and source-specific routes
  (core change 90), wg(4) MP-safe, and for 802.11s N6's net80211 and
  its Linux 802.11 layer.
- **Wi-Fi** (N6): current FreeBSD net80211 first, every existing
  driver kept working, then iwx(4) on it, with firmware from F4's
  sources; then the Linux 802.11 layer on the LinuxKPI, for mt76; K7
  (Wi-Fi 6/7) builds on it.
- **Wi-Fi security** (N4, N5): WPA3 needs protected management frames
  in net80211 for every driver, and firmware from F4's sources where
  the chip offloads SAE.
- **Recovery** (H1) needs the panic log, CTF for every kernel object
  (from either compiler), a panic that stops the other CPUs first
  (core change 93), and netcons (done).
- **The installer assistant** (H3) needs the local engine of H1's
  agent stages, D4's speech path (output and recognition) and the
  storage probing of I1, I3 and I4.
- **Kernel observability** (O1) needs CTF for every kernel object,
  from either compiler (T4), for its event types, and K9's first layer for accurate
  profiles; K13, H2 and H1 read its stream.
- **The netcons command layer** (H2) is H1's transport: structured ddb
  arrives through it; its `dmesg` service reads K13's interface.
- **Developer tools**: lldb needs the kernel's debugging interfaces
  (ptrace, core files) in good order; AutoFDO and BOLT need the
  profiler; HWASan and memory tagging need kernel support.
- **Service startup** (D3): running scripts in parallel needs every
  rc.d script's REQUIRE lines complete, which a randomized-order check
  finds; event-started services use D1's device events and dhcpcd's
  hooks.
- **Editors** (T3): clangd needs `compile_commands.json` from the
  build (F3); code-server needs Node.js's native modules, among them a
  file watcher on kqueue that scales to a source tree.
- **Language runtimes** (T7) need T1 (Julia and Rust build on LLVM)
  and the signal and unwinding fixes of T1's step 3; their test suites
  run with F2's machinery.
- **LTO** (T4) needs T1's lld or T2's GCC, and CTF made from linked
  binaries (the converter takes both compilers' DWARF; on amd64 a
  clang kernel builds with CTF and DTrace reads it); full CFI (T5)
  needs LTO.

## Phases

Each phase lists milestones that can proceed in parallel; the work
follows the phases in order, and within a phase the listed order,
because earlier items measure or unblock later ones.  A milestone gets
its own plan page when it starts.

### Phase 0 — Foundations

- **F2 Test machinery** (harness done; the conformance run is one bulk
  item, still open): upstream test suites against the VM, the
  libm probe, and a known-failures list per suite.  The harness now;
  compiler-rt's and lld's suites run with T1, GCC's with T2, never
  against the old compilers; CI images per preset (with modules) once
  F1 defines presets.  Later, a **universe** build as FreeBSD's `make
  universe`: every project selected, with all its components, for
  every architecture, so nothing optional rots unbuilt.
  **Conformance**: musl's libc-test (MIT) and the Open POSIX Test
  Suite (GPL, run as an external tool, not imported) against libc and
  libpthread in the VM; their failures, classified, are the measured
  gap list for C1 and T2's library additions, and the run is T2's
  gate: no version macro moves before it passes
  ([plan](Plan-Toolchain-and-C-library)).  Both stop at POSIX 2008, so POSIX 2024 is
  measured by our own: a header check for the 2024 headers in
  libc-test's style (offered back to libc-test), and ATF tests per new
  function from the standard's text, with FreeBSD's tests where the
  code comes from FreeBSD.  The first Open POSIX baseline passes 1381
  of 1528 tests; every remaining failure is inherited from NetBSD.  The
  largest group, `shm_open`, is served by
  [shared memory objects in the kernel](Shared-memory-objects); the
  `ENOMEM` errors of the mapping calls remain
  ([Backlog](Backlog#netbsd-core-changes) 124).  In strict POSIX mode
  the inherited headers still show XSI-only headers and names
  (`<syslog.h>`, System V IPC, `<utmpx.h>`, `<fmtmsg.h>`, `<ndbm.h>`,
  `<search.h>` and others); narrowing them, with a check that names of
  unclaimed options stay hidden, comes with the GCC 16 header work
  ([Headers and the standards modes](Headers-and-standards-modes#xsi-names-stay-out-of-the-posix-mode)).
- **C1 Futex foundation** (done): libc wrappers for the kernel's existing
  `__futex` and robust-list calls; on them, robust and process-shared
  mutexes in libpthread, and `pthread_cond_clockwait` and the other
  clock-selectable waits ([plan](Plan-Futex-foundation)).
- **C2a What the toolchains detect** (done): the libc functions the
  configure scripts of libc++, libstdc++ and compiler-rt look for and
  do not find today (`uselocale` among them), taken from those
  scripts; done before T1 and T2 so that LLVM 23 and GCC 16 configure
  with them ([plan](Plan-Toolchain-detected-functions)).
- **F1 Import machinery** (done): one generator framework (readers for
  Kbuild, CMake and meson, one make emitter) with a component model —
  components, dependencies, presets — used by every large import
  ([plan](Plan-Import-machinery)).
### Phase 1 — Toolchain and graphics in parallel

- **T1 LLVM 23**, first in this phase (it replaces LLVM 13), needs C1
  and F1: generated glue; clang, lld, LLVM binutils,
  compiler-rt (one builtins library for both compilers), libunwind,
  libc++ on libc++abi with a futex wait backend (offered upstream).
  Base builds with either compiler; the kernel builds with clang on
  amd64, i386 and aarch64; on amd64 it builds with CTF, boots, and
  DTrace reads its types; i386 and aarch64 are not booted yet
  ([Backlog core change 32](Backlog#netbsd-core-changes))
  ([plan](Plan-LLVM-23)).
- **T2 Toolchain and C library, in lockstep**
  ([plan](Plan-Toolchain-and-C-library)); the ids C2 (library
  additions) and T2 (GCC 16) both name it, and it holds the C23
  headers on compiler built-ins, T6's GCC side, the C23 move of base's
  own C and what is left of T1 (classifying compiler-rt's remaining
  failures).  The compilers' runtime libraries configure themselves by
  probing libc, and a failed probe silently weakens them, so libc,
  libm and the headers come first and land continuously, each addition
  with tests: C23's missing functions (about 150 in libm, from LLVM
  libc's correctly rounded implementations; `<stdbit.h>` and
  `<stdckdint.h>` on the built-ins, written once for GCC 16 and clang
  23), POSIX 2024's, and the common Linux names, from gap lists
  generated from the specification texts against what libc exports.
  Then GCC 16.2, binutils 2.47 and gdb 18.1, imported pristine like
  the others (their NetBSD-local changes sorted into upstream, glue or
  offers; the autoconf reader comes with them, proven on binutils
  first), are configured once against that libc, and LLVM's runtime
  configuration is regenerated, so libstdc++ and libc++ see the same
  libc.  GCC installs under `/usr/lib/gcc-16` and registers with
  alternatives(8); C, C++ and Fortran first.  Version macros
  (`_POSIX_VERSION`, C23's header macros) move last, only as far as
  F2's conformance run passes: that run is this item's gate.  Then
  one switch: base's C to C23 (one `CSTD` setting for kernel and
  userland; imported code keeps its upstream's standard), GCC 16 as
  base's GCC, the old GCC, binutils and gdb trees removed.
- **F3 Build system**, measured on T1's generated LLVM Makefiles
  against ninja on the same tree, then fixed in make and `bsd.*.mk`
  rather than around them in generated Makefiles (base may differ from
  upstream here): parallelism across directories, not only within one
  `SUBDIR` level; meta mode, so changed flags rebuild; generators that
  leave an unchanged output alone stop the rebuild there; precompiled
  headers and multi-output rules if they pay.  Meta mode's records
  give `compile_commands.json` for the whole tree, kernel included, so
  clangd and editors index it with the build's own flags; then a
  language server for Makefiles from make's own parser (values at a
  point, where a variable was set, lint as diagnostics).
- **T6 Toolchain versions side by side, and alternatives**: each
  major version of LLVM or GCC in its own tree
  (`/usr/lib/llvm-23`, `/usr/lib/gcc-16`; pkgsrc's under its prefix,
  `/usr/pkg/lib/llvm-24`), its shared libraries keeping their
  versioned names, so programs built against one keep it when the
  default moves.  An `alternatives(8)` in base chooses the default:
  `/usr/bin/clang` links to `/etc/alternatives/clang`, which links into
  the selected tree; links come in groups that move together (`llvm`:
  clang, clang++, ld.lld, llvm-ar, llvm-config, ...; `gcc`; `cc` for
  the plain `cc` and `c++`), providers register in a registry
  directory with a priority, `auto` takes the highest, and a user can
  choose for themselves through a link directory first in their
  `PATH`.  Base registers its toolchains when installed; pkgsrc
  packages register in their install scripts and unregister on
  removal, through a small adaptation layer for `lang/llvm*` and
  `lang/gcc*` until pkgsrc does this itself, and pkgsrc's own
  `pkg_alternatives` is read or bridged rather than fought.  The
  previous release's LLVM shared libraries stay in a compatibility set
  for a release or two.  Which compiler builds base stays `build.sh
  -c`'s choice, apart from all this.  The LLVM side starts in T1
  (versioned install, registration); the GCC side is part of T2
  ([plan](Plan-Toolchain-and-C-library)), and the tool comes with
  whichever needs it first.
- **T8 Kernel languages** ([plan](Plan-kernel-languages)): the
  standards baseline is what both GCC 16 and LLVM 23 implement, so the
  experiment needs a clang-built kernel with CTF first, its C++ type
  information riding on CTF.  That gate is met on amd64: the kernel
  builds with clang including CTF, and DTrace reads it
  ([Backlog](Backlog#netbsd-core-changes) core change 32).  Kernel
  C moves to C23 with base's switch in T2 (`typeof`,
  `constexpr`, `nullptr`, the `cleanup` attribute for lock guards).
  Kernel C++ is an experiment first: C++23 minus a ban list
  (exceptions and RTTI except under rules of their own, modules,
  coroutines, thread-safe statics, the hosted library, and what clang
  has not finished), a handful of core headers made C++-clean, runtime
  support, a `ktl`-style library after Zircon's, and one leaf subsystem
  (`adapt_timeout(9)`) written in C++ behind a C interface and
  measured.  aiBSD's own: C++ exceptions contained at every `extern
  "C"` boundary and tied to ddb, the panic log, DTrace and recovery,
  and C++ type information carried by CTF instead of compiler RTTI.
  Kernel Rust keeps its [policy](DRM-integration#rust-drivers) and is
  revisited once GCC's Rust front end builds kernel code.
- **G1 Mesa 26, virtio first** ([plan](Plan-Mesa-26)): generated glue (from meson); GL via
  virgl and Vulkan via venus on virtio-gpu, GBM and EGL; Vulkan loader.
  3D in the VM.
- **K1 CPU power and scheduling**
  ([plan](Plan-CPU-power-and-scheduling)).  Groundwork in place, shared
  by power management, thermal handling and the scheduler: the common
  CPU frequency layer (clock domains, load from the scheduler, policy,
  floor and ceiling requests;
  [Power management](Power-management#cpu-clock-rates-the-frequency-layer)),
  with the remaining drivers, request users, per-thread utilisation and
  an energy model on the [Backlog](Backlog#netbsd-core-changes) (rows
  55-66).  Intel HWP (hwp(4)) and ACPI CPPC (acpicppc(4), for AMD and
  ARM) are in place on it, the hardware choosing the clock within bounds and a
  preference.  Then: the real clock reported;
  idle states chosen by the next timer; in the run queues, a
  shared-cache level, per-core ranking, NUMA, and balancing of busy
  CPUs on clock-scaled load; policies selectable at boot.  It starts
  with its own apparatus: `sched` probes and per-CPU counters, package
  energy from the RAPL counters, a user-space simulator of the run
  queues, and an A/B benchmark harness
  ([plan](Plan-CPU-power-and-scheduling#the-apparatus)); each step is
  measured and gated.  The scheduler is not instrumented today: no
  SDT probes in `kern_runq.c`, `kern_synch.c` or either policy, and
  the policy is chosen at compile time behind `sched_*` functions, not
  an interface a new policy can plug into; K1 starts by adding both
  (probes, then policies as classes selected at boot), which later
  work (trust domains, fairness policies, Q1's proofs) builds on.
  Afterwards, on the topology-aware run queues:
  **trust domains**, Linux's core scheduling made general.  Tasks
  carry a trust cookie, and the CPUs of one exclusion unit run only
  tasks with the same cookie at once (the others idle or run the
  idle loop), so a process or VM shares that unit's caches and
  buffers only with tasks it trusts.  The unit is a level of the
  topology the run queues already know, chosen per cookie: the
  hardware threads of a core (SMT side channels, the Linux case), a
  cluster sharing an L2 (Intel's four-E-core modules, Arm clusters),
  or the CPUs sharing an L3 (an AMD CCX), each wider unit trading
  more idle CPUs for less shared state.  Set per process, process
  group, jail-like container or NVMM guest; the scheduler places
  same-cookie work to fill units and measures the idle it costs.
- **K9 High-resolution timers and realtime scheduling**
  ([plan](Plan-high-resolution-timers-and-realtime)): the wakeup
  latency test, layer 1 (per-CPU clock interrupt queues on the x86
  local APIC, one-shot and TSC-deadline, and the Arm generic timer)
  and layer 2 (callouts and sleeps due at a time, the user waits and
  timers on deadlines;
  [plan](Plan-high-resolution-timers-and-realtime#layer-2-callouts-and-sleeps-due-at-a-time))
  and idle CPUs without a tick (the tick count kept by the time;
  [plan](Plan-high-resolution-timers-and-realtime#idle-cpus-without-a-tick))
  are in; what still wakes idle CPUs, layer 3 and the realtime side
  are next.
  K16's adaptive
  path-check interval runs on it.  Waiting on it as well: the Linux
  layer's sub-tick sleeps and hrtimers (a GPU driver's register waits,
  a 1 ms scheduling timeslice, short power-state releases), virtual
  displays' vertical blanks, and the timers of FreeBSD code such as
  net80211 ([N6](#phase-2--the-desktop)).  The rework of the callout
  wheel is also where sleep timeouts leave the callouts' soft interrupt,
  so that a callout function blocked on a mutex can no longer hold up
  a sleeper's wake-up ([Backlog](Backlog#netbsd-core-changes), core
  change 79).  Callouts run on
  the periodic hardclock tick (`hz`, 100 on most ports): no timer fires
  sooner than one tick (10 ms), every timeout is rounded up to whole
  ticks, and the tick wakes idle CPUs, which costs power.  The timer
  core becomes tickless and event-driven, in three layers:
  - **Clock interrupts**, after OpenBSD's clockintr (ISC): a per-CPU
    queue of clock events on one-shot timers behind an `intrclock`
    interface (`rearm`, `trigger`); hardclock, statclock (with a
    randomized period), the scheduler's tick and profiling become
    events on it.  The Arm generic timer, the x86 local APIC with
    TSC-deadline, RISC-V and Xen switch first; the other timer drivers
    keep periodic mode behind the same interface.
  - **High-resolution callouts**, after FreeBSD's `callout_reset_sbt`
    and event timers: times in `sbintime_t` with a precision; the tick
    interface (about 1,100 callers, and `mstohz`, `kpause`,
    `cv_timedwait`, `mtsleep`) stays as a wrapper.
  - **Slack and coalescing**: every wait has a deadline, a slack and a
    mode (early, late, centre) after Zircon; none for kernel timers
    unless asked; for user timers from the thread's urgency class
    (normal, critical, background, the idea of XNU's `timer_call`); a
    counter of coalesced expiries.

  The realtime side: a deadline class (EDF with a constant-bandwidth
  server: runtime, deadline, period) beside `SCHED_FIFO` and
  `SCHED_RR`, with admission control, priority inheritance that
  carries deadlines, profiles by role (audio, compositor, input), and
  the sum of reservations setting the lowest CPU operating point.  A
  cyclictest-like latency test runs before and after each layer, on
  arm64 and amd64.  Prior art and licences (OpenBSD, FreeBSD, Zircon,
  Haiku portable; XNU and Linux ideas only) are in the plan, with
  [aiBSD's own contributions](Plan-high-resolution-timers-and-realtime#aibsds-own-contributions):
  adaptive timeouts as a kernel service and deterministic simulated
  time for tests first, then deadlines carried down the I/O stack and
  always-on timing health that names the culprit.  Users:
  protocol timers that adapt to round trips measured in milliseconds
  (Bluetooth H5 retransmission, network retransmission timeouts),
  low-latency audio, input, `nanosleep` and `timer_create` precision,
  and power: tickless idle is what lets CPUs reach and stay in deep
  idle states, which P1's suspend-to-idle needs.  After K1, whose
  measurements (idle residency, wakeups) show what the tick costs;
  before the audio and desktop items that depend on it.
- **K3 evdev**, after FreeBSD's, beside wscons rather than instead of
  it, with uinput ([plan](Plan-input-and-seats)).
- **W1 Post-quantum, first steps** (urgent since the December 2026
  advice; small): wg(4)'s pre-shared key changeable on a live peer
  (a set-peer ioctl and `wgconfig set peer ... preshared-key`), so a
  daemon can renew it from PQ key exchanges; the inventory of what in
  base still negotiates or signs classically
  ([above](#storage-and-networking-gaps)).  Kernel signatures with
  ML-DSA and SLH-DSA come with B3.

### Phase 2 — The desktop

- **G2 Mesa's LLVM drivers** (radeonsi, RADV, llvmpipe), on T1: in on
  amd64, radeonsi and RADV with VA-API run on AMD hardware
  ([plan](Plan-Mesa-26#steps)).
- **G3 amdgpu on real hardware**: running, on discrete and integrated
  GPUs, with the network console (netcons) as the way in when the
  screen is gone.  Open: the console surviving driver load and unload
  ([plan, item 10](Plan-files-mmap-memory-and-attach#console-and-display-roadmap)),
  display-firmware (DMCUB) errors on one integrated GPU, PCIe Resizable
  BAR and error reporting (**K4**) alongside.
- **G6 GPU monitoring and management**, what `amd-smi` and
  `rocm-smi` show on Linux: temperatures, power, fan, clocks, load,
  VRAM and GTT use, firmware versions, power profiles, RAS error
  counts.  Most of it the driver already computes; it is not visible.
  Linux shows it through hwmon and sysfs attributes, so first the DRM
  port's hwmon devices become envsys(4) sensors (envstat and every
  monitoring tool see them), and the useful sysfs attributes a
  `sysctl` tree under the device (read-only where Linux's are, power
  profiles and clock limits writable as root); the driver's info
  ioctl (`AMDGPU_INFO_SENSOR` and its neighbours, through
  libdrm_amdgpu) already answers per-process questions.  Then AMD's
  SMI library (`amdsmi`, with `rocm-smi-lib`) imported pristine, its
  sysfs reads served by a small backend over those interfaces rather
  than by an emulated `/sys`, and the `amd-smi` command built from it;
  what needs the compute interface (per-queue and per-process compute
  use) waits for G4.  Needs nothing else; may go alongside G3.
- **D1 Desktop services**: D-Bus, a seat manager, session tracking,
  udev-style events over devpubd (libudev-bsd's device-change); a pty
  broker that holds a session's terminal so a client can detach and
  attach again (container and VM consoles; screens independent of
  displays).
- **D2 Wayland**: Weston as the default session, on upstream libinput
  over K3's evdev (one hotplug event source, with a libudev-compatible
  front, serves libinput, Weston and Mesa's Vulkan display WSI:
  [Backlog](Backlog#netbsd-core-changes), core change 75); the wscons console handing over cleanly (screens
  independent of displays, [plan item 10](Plan-files-mmap-memory-and-attach#console-and-display-roadmap)).
  Input and seats ([plan](Plan-input-and-seats)): evdev fed by every
  input driver beside wscons, HID multitouch for precision touchpads
  (FreeBSD's hmt), a native libseat backend on the console work
  (session switching, DRM master hand-over, device revocation, no
  logind), and hotplug from devpubd and drvctl.
  Build switches (planned layout; [todo: none of them in the tree
  yet]), following full strength by default, lighter by selection:
  - `MKWAYLAND`: libwayland, wayland-protocols, libxkbcommon and
    libinput.  These are shared libraries that other components use
    besides the compositor (Mesa's EGL and Vulkan Wayland support,
    Xwayland, toolkits), so they are on by default wherever X is built.
  - `MKWESTON`: the Weston compositor and its session files, in a set
    of their own.  Implies `MKWAYLAND`; on by default on the desktop
    ports.
  - Xwayland is built with the X server from xsrc when `MKX11` and
    `MKWAYLAND` are both set.  It does not depend on `MKWESTON`, so a
    build without Weston still runs X clients under another compositor.
  - The default session follows `MKWESTON`: Weston when it is set, the
    plain X session otherwise, so `MKWESTON=no` still gives a coherent
    X desktop.
  - Rule: the compositor and the libraries are never one switch.
    Turning the compositor off must not remove Mesa's Wayland support
    or Xwayland.
- **D4 Accessibility**, part of the console work, not a later track
  ([plan, item 14](Plan-files-mmap-memory-and-attach#console-and-display-roadmap)):
  wscons reports screen changes (new text, cursor movement, screen
  switches) to a reader in user space, with no speech synthesis in the
  kernel; the reader, after BrlTTY's driver model, speaks through
  espeak-ng and the audio stack and drives braille displays over USB
  and Bluetooth; boot messages and the installer are audible, so
  installing needs no sighted help.  On the desktop, AT-SPI and Orca
  once D2's session exists.  With speech out and in from the console
  onwards, booting, installing, recovery and the kernel debugger are
  reachable without sight; accessibility that starts at the desktop
  leaves all of these out.
  - **Speech output** stays espeak-ng: small, deterministic, and
    intelligible at the high rates experienced screen-reader users
    listen at.
  - **Speech input**: offline recognition on the local engine that H1's
    agent stages and the installer assistant (H3) use, with no network.
    A small command model for the installer and the console (wake and
    keyword spotting, short commands such as "next", "read that again",
    "install on the larger disk"), small enough for install media and
    fast on a Pi-class CPU: candidates Moonshine tiny (MIT) or a
    streaming sherpa-onnx model (Apache 2.0).  A larger model for free
    dictation after installation, optional: Whisper base (MIT, in
    whisper.cpp's model format).  For very small machines, Vosk's small
    Kaldi models (Apache 2.0, truly streaming).  Measured on Pi-class
    and desktop machines when the work starts, with versions and
    licences checked then.
- **D3 Service startup**, keeping rc.d scripts as the interface
  (pkgsrc ships them): boot time measured per script; a CI mode that
  runs the scripts in random orders the declared dependencies allow,
  to find missing REQUIRE lines; then `/etc/rc` starting each script
  when what it requires has finished, its output buffered and shown in
  order, scripts that cannot run alongside others marked to run alone.
  Then a readiness signal (a descriptor the daemon writes to when it
  serves), supervision that restarts or reports a daemon that dies,
  and services started by events (D1's device events, dhcpcd's network
  hooks), so that a slow network or a missing device neither holds up
  the boot nor is skipped.  The first part needs nothing else and may
  go earlier.
- **M1 Sound server**: PipeWire, with WirePlumber as its session
  manager, as the session's audio and video graph on top of audio(4);
  the kernel's mixing stays the base, so programs that open
  `/dev/audio` keep working without it.  It gives per-application
  routing and volume, the Bluetooth audio of M3, and the screen-capture
  video streams that Wayland's desktop portals hand to programs.  It
  runs on a native audio(4) backend (clock-driven timing, latency
  reporting, hotplug through devpubd), and its data thread is the first
  user of K9's deadline class; a libsndio shim serves programs ported
  to sndio ([plan](Plan-audio)).  Needs the Wayland session (D2) and
  D1's D-Bus.
- **M2 Display audio**: sound over HDMI and DisplayPort for the DRM
  drivers, through audio(4).  On AMD and Intel GPUs the audio is a
  separate HD Audio function that hdaudio(4) drives; what is missing
  is the link to the display side (which connector is live, its ELD;
  [Backlog](Backlog#netbsd-core-changes) core change 7).  On SoC
  displays such as vc4 the display driver carries the audio itself (an
  ASoC component over the HDMI block's DMA), so the compat layer's
  ASoC and DMA-engine stand-ins become bridges to audio(4) and the fdt
  DMA controllers.  The firmware's audio path (vcaudio) is not
  expected to drive HDMI once vc4 owns it.
- **F4 Firmware sources** (shared groundwork beside it, for GPU and
  Wi-Fi drivers: firmware available before the root is mounted, from
  boot-loader modules searched first, so a driver need not defer its
  whole attach to the root mount; a search path for shared files that
  belong to no one driver; a cache of loaded images): every driver's firmware resolved from the
  linux-firmware submodule by `firmware.sh`, as the DRM drivers' is
  ([Firmware](Firmware#where-gpu-firmware-comes-from)), in place of the
  per-driver copies under `external/<vendor>/` and `sys/dev/microcode/`,
  each an import of its own that ages on its own.  Chips linux-firmware
  lacks come from further vendor sources (Raspberry Pi's
  firmware-nonfree, bluez-firmware), each pinned as a source of its
  own; one update procedure for all, and set lists generated from what
  the drivers declare.  The old NetBSD-format images (ral, run, rum,
  zyd) stay as they are.  Before N4 and M3, whose chips load firmware.
- **N6 net80211 from current FreeBSD, then iwx(4) and mt76**: stage 1 done
  ([Wi-Fi and net80211](Wi-Fi-and-net80211)); stage 2 next.
  NetBSD's net80211 predates 802.11n: no high-throughput or very-high-
  throughput support (no 802.11n or 802.11ac aggregation, wider
  channels or MIMO rates), no virtual access points (VAPs, several
  interfaces on one radio), no rate-control framework (AMRR and
  rssadapt are built in) and no regulatory-domain framework.  That is why Wi-Fi stops
  before Wi-Fi 6, and why iwx(4) could not be ported onto it.  The
  goal: net80211 brought up to current FreeBSD's -- VAPs, 802.11n and
  802.11ac, and its framework for crypto, rate control and regulatory
  domains -- and iwx(4) on it, for Intel's AX200, AX201, AX210 and
  AX211 class, including the CNVi parts of Alder Lake-N platforms
  (its firmware is already in the tree's linux-firmware import, F4).

  **Two stacks during the transition.**  FreeBSD's net80211 has no
  compatibility layer for the old driver interface, and a shim faking
  it on top of VAPs would be large and fragile.  So the current stack
  stays, as a *legacy* stack beside the new one, until every driver has
  moved: it moves to its own directory and kernel attribute, its global
  symbols are renamed at compile time and its headers included under a
  new path, so both stacks can be in one kernel and each driver depends
  on one of them.  Every stage builds every kernel configuration
  (amd64, i386 and aarch64 at least, with GCC and with clang) with each
  driver attached to one of the two.  Seven drivers have no FreeBSD
  version to port and no test hardware -- an, wi, awi, atw, rtw, atu
  and malo's PCMCIA attachment -- and stay on the legacy stack for now.

  | Stage | Content |
  |---|---|
  | 0 | survey of NetBSD's own draft port ("wifi" topic), which carries FreeBSD's net80211 of some years ago with NetBSD glue, parameterised cloning, a USB Wi-Fi helper layer and eight converted drivers: its glue is the starting point, updated to current FreeBSD (done) |
  | 1 | done: the legacy move (`sys/net80211/legacy`, attribute `wlan_legacy`, symbols renamed); interface cloning with arguments in the network core (`SIOCIFCREATEARGS`, clone owners, counts kept elsewhere, VHT media modes, more mbuf link flags and 802.11 packet tags); FreeBSD's current net80211 imported pristine (`sys/net80211/dist`, attribute `wlan`) with the NetBSD glue -- compat layer on taskqueue(9), recmutex(9), callouts bound to a lock and `callout_lock_held()`, sbuf(9), percpu(9) counters; the operating-system layer (wlan cloner, sysctl, mbuf tags, routing socket events, kauth, bpf and radiotap, the vap's ifnet through a per-CPU input queue); wtap(4) software radios; tests without hardware: the ciphers' known-answer tests and the stack on two wtap radios (association, CCMP/TKIP/WEP data both ways, replay and wrong-key refusal, IBSS, roaming, vap teardown) in rump and in the booted kernel (`wlan_tester`), models of the vap's teardown ([Wi-Fi and net80211](Wi-Fi-and-net80211)).  Not yet: a kernel configuration selecting `wlan`, the network console on a vap, known-answer tests for frame and element parsing, regulatory channel lists and rate control, and a WPA2 handshake between wtap radios (with stage 3's supplicant backend) |
  | 2 | first drivers on the new stack: iwx, iwm, run, rtwn (urtwn's successor), bwfm (the Raspberry Pi's Wi-Fi) |
  | 3 | userland: lib80211 and the regulatory database, ifconfig's VAP support, the FreeBSD-API backend for wpa_supplicant and hostapd (the current backend kept for legacy interfaces, chosen per interface), rc.d, manual pages |
  | 4 | the remaining drivers in groups, then the legacy stack and its userland paths removed |

  **Then MediaTek, through a Linux 802.11 layer.**  After iwx(4) the
  next chips come through a compatibility layer rather than a native
  port: the cfg80211 and mac80211 driver interfaces implemented on the
  LinuxKPI over the new net80211, as FreeBSD's LinuxKPI 802.11 layer
  (`linux_80211.c`, BSD-licensed) runs iwlwifi, rtw88 and rtw89.
  net80211 stays the stack: its vaps, state machines, crypto framework
  and regulatory domains sit above, and the layer turns them into the
  calls and callbacks a mac80211 driver expects.  The first driver it
  carries is Linux's mt76 for the MT7921/MT7922 family, which mt76's
  BSD-3-Clause-Clear licence lets the tree take as it is.  FreeBSD's
  layer offers station and monitor vaps so far; access-point and
  mesh-point vaps are work on the layer itself.  The same layer later
  carries iwlwifi, for the widest coverage of Intel chips.

  Related: the network console over 802.11 is being added, generically
  in net80211: any 802.11 interface is to carry it once associated,
  with failover between several interfaces.  A console over WPA from
  early boot, before wpa_supplicant runs, would need a WPA2-PSK
  handshake in the kernel -- the same need as K16's resident recovery
  chain, where a wireless failover path for a network root must not
  depend on a program on that root
  ([K16](#phase-3--developer-platform-and-buses), point 5).
  Depends on F4's firmware sources; N4's protected management frames
  and K7 (Wi-Fi 6/7) build on it.
- **N4 WPA3 and protected management frames**: WPA3 requires 802.11w,
  which NetBSD's net80211 lacks, so this is work for every Wi-Fi
  driver, not for one.  In net80211: protected deauthentication and
  disassociation, the SA query procedure, and the integrity group key
  (BIP).  In wpa_supplicant: SAE, which needs elliptic-curve crypto
  from OpenSSL (the crunched install-media build uses wpa_supplicant's
  internal crypto, which has none).  In the drivers: management frame
  protection set in hardware or firmware (bwfm(4) sets the firmware's
  `mfp` mode to none today), and SAE offloaded to firmware that
  advertises it, as current firmware for BCM2711 boards' Wi-Fi chip
  does.  Then OWE (enhanced open networks).
- **M3 Bluetooth audio and LE**: A2DP source and sink (the machine as
  speaker) with AAC, aptX and LDAC beside SBC; AVRCP (buttons,
  absolute volume); HFP wideband (mSBC) and super-wideband (LC3-SWB)
  beside btsco(4)'s narrowband; devices that connect by themselves and
  profiles switched as a call starts and ends, routed through M1.
  Then LE Audio (LC3, BAP, broadcast audio).  Bluetooth LE in general
  (GATT: keyboards, mice, game controllers) belongs to the same work.
  The foundations, in order:
  - **The three-wire UART transport (H5)** for controllers on a UART
    that support it, as the Broadcom controllers of BCM2711 boards do.
    H4, the plain UART transport, has no checksums and no
    retransmission: one byte lost on the line desynchronizes the
    stream, and a lost Number Of Completed Packets event leaks the
    controller's buffers (audio then stutters; Linux shows the same
    as `Frame reassembly failed (-84)`).  H5 adds sequence numbers,
    acknowledgements, retransmission and an integrity check.  A
    driver exists (`bthfive`, `sys/dev/bluetooth/bth5.c`, with
    btattach(8)'s `bcm43xx-3wire` type) but is not in the evbarm
    kernels; the work is to check it against these controllers, load
    the patch file before the switch to H5, and make H5 the default
    where the controller has it.  The H4 path keeps its safety net:
    btuart(4) validates packet headers and resynchronizes after a bad
    one, and netbt closes links whose ACL buffers are not returned.
  - **The host stack in user space** ([plan](Plan-Bluetooth-host-stack)):
    netbt gains an exclusive raw-HCI mode that hands a controller to
    one process while netbt steps aside (Linux's user channel);
    transports, firmware loading and resynchronization stay in the
    kernel.  On it, Fuchsia's host, Sapphire (Apache 2.0, about 60,000
    lines of C++), and Fuchsia's protocol crates (AVDTP, AVCTP, RFCOMM,
    HFP, OBEX), with aiBSD's raw-HCI backend, async runtime, A2DP and
    HFP front ends into PipeWire, and codec glue.  netbt stays the
    default until this replaces it.
  - **Secure Simple Pairing and encrypted links** come with that host:
    netbt and bthcid(8) pair only with legacy PINs today (set per
    device with btpin(1)), and devices that require SSP do not pair.
    The host answers the IO-capability, user-confirmation, passkey and
    out-of-band events: numeric comparison and "just works" through an
    agent a desktop can drive, passkey entry for keyboards; the
    authenticated keys are stored with their type.  Once paired, links
    are encrypted by default.  Legacy PIN pairing stays only for old
    devices that need it, since its keys are weak (E0, and a short PIN
    can be found from a recorded pairing); SSP keys come from P-256,
    and Secure Connections encrypts with AES-CCM.
  - **Low Energy** in the same host: scanning and connections, ATT,
    SMP with LE Secure Connections, GATT (keyboards, mice, game
    controllers).  netbt has none of it (it never sends HCI Set Event
    Mask, so the LE Meta event stays masked).  LE Audio's profiles
    (BAP and the rest) are aiBSD's own work later, with Android's
    Floss as the reference.
  - **compat_linux `AF_BLUETOOTH`**: Linux programs' Bluetooth
    sockets translated onto the raw-HCI mode.

  File transfer to phones and other computers: an OBEX client in base
  over RFCOMM (object push and file browsing), on Fuchsia's OBEX
  crate; there is none today.
  Needs M1 and F4.
- **P1 Device power**, the largest gap for laptops and a large one for
  desktops:
  - **Runtime power management**: a framework in pmf(9) for idle
    devices to power down on their own and wake on use (Linux's
    `pm_runtime_get`/`put` with autosuspend), which the compat layer's
    `pm_runtime_*` calls map onto instead of doing nothing.
  - **PCI power states down to D3cold**: D3cold needs the platform to
    cut power, through ACPI power resources (`_PR3`, `_ON`/`_OFF`);
    wake through PME.
  - **Hybrid graphics**: the discrete GPU powered off whenever nothing
    renders on it (ATPX and `_PR3` on AMD laptops); render offload
    with buffers shared between the two GPUs through dma-buf (PRIME),
    chosen per program (`DRI_PRIME`, Vulkan device selection); a
    hardware mux, where a machine has one, only after that.
  - **Suspend-to-idle (s0ix)**: current laptops have no S3, only
    "modern standby"; the AMD PMC and Intel PMC drivers and the
    low-power idle constraints.
  - **Radio control** (Linux's rfkill): one kernel registry of radios
    (Wi-Fi, Bluetooth, WWAN), each with a **soft block**, which the
    driver carries out by telling the hardware or firmware to stop
    transmitting (bwfm(4)'s `DOWN` command), and a **hard block**, the
    state of a hardware line the system cannot override.  Shown and set
    through sysctl and drvctl(8), and to user-space tools such as a
    desktop's airplane mode.  Backends: board GPIO lines (on BCM2711
    boards `BT_ON` and `WL_ON` on the firmware's GPIO expander; inside
    the combined Wi-Fi and Bluetooth chip the two enable lines are
    ORed for the shared regulators, so powering off either half
    completely takes both low); M.2's `W_DISABLE1#` (Wi-Fi) and
    `W_DISABLE2#` (Bluetooth), driven by laptop embedded controllers
    and airplane-mode keys and reported by the laptop platform drivers
    as hard blocks; ACPI power resources (`_PR3`, `_OFF`) for real
    power removal on PCs, as in D3cold above.  Removing power detaches
    the driver first, so that nothing talks to an unpowered chip.
    Today there is only each driver's interface down and `gpiorfkill`
    (`sys/dev/gpio/gpiorfkill.c`: one GPIO line as a sysctl switch, on
    a gpio(4) bus).  On the Pi this needs the firmware's GPIO expander
    (rpifwgpio) as a gpio(4) device first ([Backlog](Backlog#drivers)).
  - **Measured**: package power read from the CPU's energy counters
    (RAPL, added for K1) before and after each step, idle and under
    load.
- **I1 Linux disks**: the disks a workstation shares with Linux, in
  the order installers make them.  ext4 read-write (FreeBSD's ext2fs
  feature code: extents, `metadata_csum`, `meta_bg`, ported into
  NetBSD's, which shares its lineage); fscrypt in the kernel (v2
  policies, the key ioctls, HKDF-SHA512) with the metadata of the
  common fscrypt tool and a PAM module that unlocks at login; LUKS2 in
  cgdconfig, and LUKS2 under LVM under ext4 (dm(4) has linear, stripe,
  mirror and snapshot targets); jbd2 journal replay; then an
  assessment of btrfs and XFS, and the rest of ext4's features.
  `O_DIRECT` on ext2fs on the way.
- **I3 FreeBSD disks**: UFS2 and ZFS volumes made by FreeBSD, read and
  written, and handed back to FreeBSD clean.  UFS2 first: the two
  systems gave the same superblock flag bits different meanings after
  they split (0x100 is NetBSD's WAPBL log and FreeBSD's NFSv4 ACLs;
  0x200 is NetBSD's in-filesystem quotas and FreeBSD's metadata
  check-hashes, which FreeBSD's `newfs` sets on every UFS2 volume).
  On-disk bits of deployed systems cannot be renumbered, so the mount
  decides which system's meanings apply, from evidence rather than a
  guess: FreeBSD's superblock check-hash (`newfs` has set it since
  FreeBSD 12), which verifies only on a FreeBSD volume; NetBSD's quota
  header magic and WAPBL journal fields.  A mount option
  (`-o ufs=freebsd` or `netbsd`) overrides it, and where the evidence
  is missing or conflicts the volume mounts read-only until the option
  is given; `dumpfs` and `tunefs` show and set the variant.  Then FreeBSD's check-hashes kept up to date when NetBSD writes, and
  FreeBSD's journaled soft updates replayed by `fsck_ffs` (FreeBSD's
  replay code is BSD-2-Clause), so that a volume FreeBSD left
  uncleanly comes up without FreeBSD.  Tested both ways in VMs.  Later
  (with Phase 4's depth work), OpenZFS in place of the old illumos-era port, whose 15 pool features
  refuse the pools current OpenZFS makes: a NetBSD layer beside
  OpenZFS's FreeBSD one (`module/os/freebsd`, CDDL and BSD) and
  modelled on it, NetBSD's interfaces underneath (wedges and disk(9),
  pool_cache, workqueues, UVM), none of the Linux layer.
- **I4 Windows disks**: the disks a workstation shares with Windows.
  NTFS read and write: the kernel's ntfs (`sys/fs/ntfs`) is safe only
  read-only, so writing goes through the FUSE path (perfused and
  librefuse, with ntfs-3g, which is in pkgsrc today), unless the
  kernel's is brought up to date;
  which of the two is settled when the work starts, by measurement and
  by how well each keeps a volume Windows accepts.  exFAT, which base
  has no driver for, read and write the same way.  BitLocker volumes
  recognised by their signature, never written, and reported by the
  installer.  On EFI machines, coexistence with the Windows Boot
  Manager: the EFI system partition shared, aiBSD's files in a
  directory of their own, and boot entries added beside Windows's
  rather than replacing them.
- **I2 Crypto at full speed**: VAES and VPCLMULQDQ paths for AES-XTS
  and GCM (and the AVX-512 state saved for them in kernel FPU use),
  SHA-NI and the ARMv8 hash instructions chosen per CPU as AES is,
  alongside I1, whose cgd and fscrypt use them; then a per-I/O crypto
  service shared by cgd and fscrypt, open to inline-encryption
  hardware.

### Phase 3 — Developer platform and buses

- **T3 Developer tools**: lldb (with the kernel debugging work it
  needs), clangd and clang-tidy (clang-tools-extra, imported with
  T1), current sanitizers.  Editors: code-server running fully (Node.js
  and its native modules: the terminal, a kqueue file watcher, ripgrep,
  clangd on F3's `compile_commands.json`), then VS Code itself, whose
  Electron needs a Chromium port.
- **T7 Language runtimes**: each major runtime built from source on
  aiBSD and its own test suite run, the failures sorted into gaps of
  the core (fixed in the core, as T1 and T2 do), of the runtime's
  NetBSD port (offered upstream) and of packaging.  Python, Node.js,
  Rust and Go first, as the most used and the ones T3's editors need;
  then Julia, which has no current pkgsrc package: it builds on its
  own LLVM, compiles at run time under PaX MPROTECT (code mapped twice,
  writable and executable), stops threads for its collector with a
  guard page and signals, and its packages fetch prebuilt binaries per
  platform from BinaryBuilder, which has no NetBSD platform yet (an
  upstream addition, without which much of the ecosystem cannot
  install); then the JVM, .NET, Haskell (GHC) and others as their users
  ask.  Each runtime's results go to pkgsrc and the runtime's upstream.
- **T4 Profiling**: a perf-class profiler over tprof, DTrace and
  lockstat; then PGO, AutoFDO and BOLT.  DTrace's own gaps first: the
  pid provider (fasttrap) for user-space probes, the types of kernel
  globals in D (libdtrace matches `/dev/ksyms` symbols to the kernel's
  CTF by position, which the sorted symbol table breaks), and the io
  provider's translators.  **Link-time optimization, optional**
  (`MKLTO`, off by default), for the kernel, modules and userland:
  ThinLTO with lld on T1's clang, GCC's LTO through the linker plugin
  on T2's GCC, nothing for the older compilers.  The kernel needs its
  own care: every global symbol is module interface (NetBSD has no
  export list), so the LTO link keeps them all, from a list made from
  the objects; symbols reached only from assembly or the linker
  script are marked used, as link sets already are; CTF is made from
  the linked kernel rather than from each object, which the CTF tools
  do quickly; modules are optimized each on its own, in their
  relocatable link.  Measured against the plain build (speed, size,
  fbt probe points lost to inlining) before it is offered; PGO,
  AutoFDO and BOLT build on it.  Before it, one `libctf`:
  DTrace moves to the CTF tools' library and osnet's copy goes
  ([Backlog](Backlog#build-tooling)).
- **K2 IOMMU** (Intel VT-d, AMD-Vi), integrated with bus_dma and a
  machine-independent DMA tag.
- **K5 USB4, Thunderbolt, Type-C (UCSI)**, on K2.
- **K10 Hardware errors**: memory and processor errors handled by the
  kernel, on every architecture, so that an uncorrected error costs a
  process or a page rather than the machine, a fatal one leaves a
  record, and a failing part shows itself before it fails.  NetBSD
  today has `apei(4)` on x86 only (it prints the firmware's error
  records and panics on fatal ones) and nothing that reads the
  processors' own error registers.
  - **x86 machine checks**: CR4.MCE and the error banks set up at
    attach (`MCG_CAP`, each bank's `MCi_CTL`), a `#MC` handler on its
    own stack that reads `MCi_STATUS`, `ADDR` and `MISC` (and AMD's
    scalable-MCA `IPID` and `SYND`, which name the unit and DIMM),
    decides by the status bits whether the processor context survived,
    and recovers where it did; corrected errors collected by polling
    and by the CMCI (Intel) and threshold and deferred-error (AMD)
    interrupts, with per-bank counts and thresholds.
  - **Recovery**: a poisoned page consumed in user space kills that
    process (`SIGBUS`, as Linux's memory-failure) and the page leaves
    use (retirement moves a page's contents off it with K14's page
    relocation); a clean page-cache page is dropped and reread; a deferred
    error (poison not yet consumed) retires its page before anything
    touches it; repeated corrected errors in one page retire it
    preemptively.  Retired pages are remembered across boots (with the
    bad-memory list below).
  - **Decoding**: physical address to channel, rank and DIMM through
    the memory controller's registers (AMD UMC, Intel's iMC), so a
    report names the module to replace; counts exported through
    envsys and a `sysctl` tree, events through devpubd for a daemon
    to log or alert on.
  - **APEI on every ACPI architecture**: `apei(4)` in the arm64 and
    riscv kernels, with Arm's notification paths it lacks
    (synchronous external abort, SError, and SDEI, the firmware's
    event interface, new to NetBSD) alongside the polled, SCI and NMI
    ones; firmware-first and kernel-first coordinated by the `_OSC`
    and HEST flags, so one side owns each error source.
  - **Arm RAS extension**: the Armv8.2 error records (status, address
    and syndrome per node, through system registers or memory-mapped
    nodes described by ACPI's AEST), their fault-handling and
    error-recovery interrupts, and the same recovery as on x86.
  - **RISC-V**: the RAS error-record interface (RERI) as hardware
    with it appears; the server platform's APEI through the common
    code.
  - **Memory test and bad memory**: a boot-loader memory test (in the
    manner of memtest86+, from a permissively licensed base) and a
    bad-page list the loader passes to the kernel (as Linux's
    `memmap=` and `badram`), fed by the test and by retired pages.
  - **Records**: fatal errors written where they survive the reset,
    through the persistent panic log ([Backlog](Backlog) item 11:
    ERST, an EFI variable, the BMC's event log), and BERT's record of
    the previous boot's fatal error read and reported at attach.
  - **PCIe AER** (K4) reports through the same path: errors counted
    per device, a device reset on fatal ones, the driver told.
  - Testing: APEI's EINJ error injection where firmware offers it,
    the banks' injection registers on AMD, and QEMU's `mce` monitor
    command for the handler paths in the VM.
- **K15 Crypto and compression offload interfaces**, the rule of
  [crypto offload](#storage-and-networking-gaps) made into kernel
  interfaces:
  - one crypto interface that chooses per request between the CPU's
    instructions and an engine, by what is present and what measures
    faster for the request's size, and a compression interface with the
    same choice (CPU code: LZ4, zstd and their SIMD forms; engines);
    both asynchronous (submit, then complete), so engines take batches;
  - the inline-encryption I/O path: the key and the data-unit number
    travel with each I/O to controllers that encrypt inline, with
    keyslots per device and a software fallback;
  - first engines: QuickAssist (crypto and compression, the current
    4xxx generation included), AMD's CCP and Intel IAA;
  - first users: cgd and UVM's swap encryption, moved off their direct
    `aes_*` calls.

  K14's compressed memory (e) is built on it; kernel TLS and the NIC
  offloads of N2 use it.
- **K14 Physical memory: relocation, contiguous runs, compressed
  memory.**  Waiting on it besides: large pages for GPU buffer objects
  (anonymous objects backed by large pages from contiguous runs, so the
  GPU's page tables can use their 64 KiB and 2 MiB entries).  A contiguous allocation searches for a free run without
  the free-list locks; for a request that may wait it then makes one by
  relocating the pages in the way, and when that fails it waits for
  memory, searches again, or has the pools release their idle pages,
  by the cause ([Contiguous physical memory](Contiguous-physical-memory)).
  The aggressive loop remains only where pages are not relocated.
  Unowned kernel pages never move, and one of them spoils every run
  around it.  Nothing compresses memory.
  - **In place**: instrumentation (Step 0 below); page relocation (a)
    for requests that may wait; one unlocked search for every request;
    waiting, searching again and draining the pools by cause, in place
    of the aggressive loop where pages are relocated, with pages set
    aside while a request waits for memory, requests giving way to each
    other and searching in turns; models of the set-aside pages and of
    the pool drain handshake ([Models of kernel protocols](Models-of-kernel-protocols)).
    Its limits are on the [Backlog](Backlog#netbsd-core-changes) (rows
    33-39).  Per-size statistics of the requests (`vm.contig.stats`,
    shown by `vmstat -F`).
  - **Next, in this order**:
    1. **A census baseline**: the tester's census gains a "droppable"
       class (pages the page daemon could free outright), and
       snapshots are taken before, during and after a real workload (a
       full build) as the baseline for what follows.
    2. **(c) Mobility grouping** (design below).  It comes before a
       long-running desktop on small-memory boards (the
       [Raspberry Pi track](#raspberry-pi-track-evbarm)): after memory
       has been filled, nearly all of it can be free with no free run
       of more than a few hundred pages, and relocation cannot help
       there.  It does not hold up R4's v3d and Mesa work.
    3. **Relocation for requests that may not wait**, only if the
       "failed, could not wait" counter shows the need.
    4. **Ports**: run on a 32-bit port and on riscv64 and declare their
       pmaps (`PMAP_PAGE_PROTECT_SYNC`).
  - **The page allocator itself** (per-CPU caches over locked bucket
    free lists) may later give way to a lock-free design with per-CPU
    reserved 64 MiB areas (Wrenger et al., USENIX ATC 2023, "LLFree",
    MIT-licensed C implementation), decided by the lock contention
    measured on the free lists during a parallel build; not before (c).
  - **(a) Page relocation**, in place (`uvm_page_relocate`,
    `sys/uvm/uvm_relocate.c`): an in-use object or anon page moved to
    another physical page: unmapped everywhere
    (`pmap_page_protect(VM_PROT_NONE)`), copied, then put in the old
    one's place with `uvm_pagereplace` (object pages, as loan breaking
    does) or by swapping the anon's page, its dirty and queue state
    carried over.  A page moves exactly when the page daemon could
    reclaim it; wired, busy and loaned pages are refused.  Only on
    ports that declare `PMAP_PAGE_PROTECT_SYNC` (x86 and aarch64)
    ([Backlog](Backlog#netbsd-core-changes)).  The base for the rest of
    K14, for K10's page retirement and for K6's superpages.
    - **Page exchange**, planned beside the move: two in-use pages
      trade frames.  Both pages and both owners are locked in a fixed
      order (by physical address), both pages unmapped, their contents
      swapped in place (no temporary frame, so nothing is allocated
      and nothing reclaimed under memory pressure), owner and offset
      swapped, and faults map them again.  It is the only way to build
      a run through frames that are in use, which K6's coalescing
      daemon needs ([K6](#phase-4--depth)).  The two-owner locking gets
      a TLA+ model before any code: two exchanges that cross must not
      deadlock
      ([Models of kernel protocols](Models-of-kernel-protocols#modelling-plan)).
      Anon with anon and anon with file first; file with file is not
      planned.

    **Step 0**, before any code:
    - the survey completed with illumos's `page_relocate` and its
      kernel cage (CDDL: a design reference, no code) and with
      DragonFly's contiguous allocation;
    - **instrumentation**, in place for contiguous requests
      ([Contiguous physical memory](Contiguous-physical-memory#measuring-it)): evcnt(9)
      counters per outcome, pages the aggressive loop takes and
      latency buckets ("uvm contig"); SDT probes `uvm:contig:request`
      and `:done`; `vm.fragmentation`, free-run histograms per memory
      segment with no addresses, walked by a paced kernel thread
      (`vmstat -F`); with (a), counters for pages relocated by kind,
      candidates abandoned and each refusal reason, waits, repeated
      searches, pool drains and failed requests that could not wait;
    - the repeatable fragmentation workload, in place: the
      `contig_tester` module pins every other page of each free list
      and `t_contig` prints the baseline
      ([Contiguous physical memory](Contiguous-physical-memory#testing-it-a-module-that-fragments-memory-on-purpose)).
  - **Counter visibility**, for K14's counters and every kernel counter
    after them:
    - aggregate counters are public;
    - anything by physical address (maps of free runs, where pages
      lie) is root-only, through kauth(9);
    - each counter declares its scope, host-wide or per container;
      inside a container (K12, C5) only the container's own figures
      show, and host-wide ones are hidden or replaced by the
      container's.
  - **(b) Contiguous allocation by relocation**, after FreeBSD's
    `vm_page_reclaim_contig` (BSD-2-Clause): candidate runs in which
    every page is free or relocatable are scanned, an unmovable page
    skips ahead, the run's free pages are taken first and the others
    relocated to pages outside it, and the run is claimed.  **In place
    for requests that may wait**
    ([Contiguous physical memory](Contiguous-physical-memory#relocation-making-a-run)),
    with one unlocked search for every request and, in place of the
    aggressive loop, waiting, searching again and draining the pools
    by the cause of a failure.  Relocation for requests that may not
    wait is step 3 of the order above.
  - **(c) Mobility grouping**: allocations classed as movable (object
    and anon pages) or unmovable (kernel objects, pools, wired DMA
    memory), kept apart so the runs among movable pages stay
    reclaimable.  Reason: idle pool pages come back to a full
    drain (`pool_drain_all`), but kernel memory in use that was
    allocated while memory was fragmented -- page-table pages for the
    kernel's address space, radix tree nodes, anons, pool cache groups
    -- lies among the movable pages and is never given back, so large
    runs stay rare once memory has been filled
    ([Contiguous physical memory](Contiguous-physical-memory#what-relocation-cannot-do)).
    - *Blocks*: memory is grouped in 2 MiB blocks, each movable,
      unmovable or mixed.  A block's state is checked lazily: a
      scan that finds a mixed block now pure changes its state, and
      nothing is counted on the allocation fast path.  Relocation
      for contiguous requests and any compaction skip mixed and
      unmovable blocks entirely, so no time goes into emptying a
      block that cannot be emptied.  An unmovable allocation that
      must fall back into movable memory takes an already mixed
      block first, and claims a new block only if that block is
      wholly free (Panwar et al., ASPLOS 2018, "Making Huge Pages
      Actually Useful").  The same block states record which
      movable blocks K6's coalescing daemon holds for an anchor
      (coalesced) and which are still open to new anchors
      (uncoalesced): one structure, not two ([K6](#phase-4--depth)).
    - *Regions*: two regions with a movable boundary.  A kernel
      thread moves the boundary, woken when either region's free
      memory falls below its low watermark (the page daemon's
      wakeup is the trigger), never on the allocation path.
      Unmovable allocations are placed away from the boundary, and
      memory unmovable for the system's life (kernel text,
      boot-time tables) at the far end, so the unmovable region can
      shrink.  Pages that become long-term wired (`mlock`, long-lived
      DMA buffers, K16's resident set) are relocated into the
      unmovable region first, then wired (Zhao et al., ISCA 2023,
      "Contiguitas").
    - *Causes counted*: the census counts unmovable pages by cause.
      Network buffers (mbuf clusters, the jumbo page clusters) are
      the largest expected cause on network-heavy machines, next to
      pools, page-table pages and filesystem buffers.
    - *Reclaim aware of contiguity*: the page daemon prefers to
      finish emptying blocks that are mostly free, and page-cache
      allocations prefer partly used blocks, so free blocks stay
      free.  Reclaim whose freed pages the file cache takes at once
      is the main source of fragmentation in measured fleets (Mansi
      and Swift, 2024, "Characterizing Physical Memory
      Fragmentation", arXiv 2401.03523).
    - *Small-memory boards*: placement does the work there;
      relocation is the fallback, not the routine.
    - *Evaluation*: the fragmentation tester module checks the
      mechanisms; performance claims come only from natural
      workloads (the census before, during and after a full build),
      because recreating a fragmented end state does not recreate
      the system's behaviour.
    - *Guest memory elasticity*: the same blocks and boundary make it
      cheap for aiBSD as a virtual machine guest to give memory back.
      A region that only ever holds movable or bounded-lifetime
      allocations can be emptied and returned to the host quickly,
      and free 2 MiB blocks are the unit a host can take back.
      Segregating hot-plugged regions and bounding the lifetime of
      allocations in them made hot-unplug about an order of magnitude
      faster (Lagkas Nikolos, Alverti, Psomadakis, Goumas and Koziris,
      EuroSys 2026, "Squeezy").  Sharing the guest allocator's
      free-block state with the hypervisor goes further (Wrenger,
      Albes, Wurps, Dietrich and Lohmann, EuroSys 2025, "HyperAlloc"),
      while 2 MiB granularity leaves much cold memory unreclaimed
      (Zhang et al., OSDI 2026, "Blowfish"), so finer reporting
      matters later.  NetBSD has only the classic balloon (viomb(4)).
      The guest interfaces on top of (c), in order: virtio free page
      reporting (free 2 MiB blocks reported to the host); then
      virtio-mem (memory added and removed in blocks, through a
      movable-only region); then shared allocator state, only if a
      host that matters offers it
      ([Backlog](Backlog#netbsd-core-changes), core change 96).
  - **(d) An optional contiguous area**, sized for the devices that
    declare a need, which only movable pages may borrow; a contiguous
    request moves or evicts the borrowers first, so no memory sits
    idle (Linux's CMA; Zircon's page borrowing, MIT).
  - **(e) Compressed memory in the page-out path**: anon pages
    compressed into fixed-size segments, compacted as pages are freed,
    working with or without a swap device.  The design model is XNU's
    compressor (APSL: a design reference, no code) and Zircon's LZ4
    compression of reclaimable pages (MIT); a zram-style block device
    can sit on top if one is ever needed.  Segments going to swap are
    compressed, then encrypted (ciphertext does not compress), whole,
    so the per-page compressed sizes do not show on disk.  The
    encryption is UVM's swap encryption (`sys/uvm/uvm_swap.c`), which
    calls K15's crypto interface rather than `aes_*` directly, and the
    compressor calls K15's compression interface; (e) depends on K15.
    On a swap
    device whose controller encrypts inline, it hands the key and
    data-unit number to the I/O instead of encrypting.  Compaction of
    segments shares its machinery with (a).
  - **(f) Users**: DRM scanout and GPU buffers on devices without an
    IOMMU (vc4 and v3d on the Raspberry Pi), camera and video capture,
    huge pages; through drm2's `dma_alloc_attrs` (bus_dmamem_alloc) and
    the GEM DMA helper.
  - **(g) Proactive compaction**: a low-priority background pass that
    relocates pages to keep free contiguous runs available before a
    request needs them.  Its trigger and pace are set by measurement,
    from fragmentation and from how often contiguous requests fail; it
    comes after (b) has shown how often reactive relocation falls
    short.
  - What other systems do:

    | System | Compressed memory | Swap encryption |
    |---|---|---|
    | NetBSD | none | opt-in (`vm.swap_encrypt`), AES-CBC in `uvm_swap.c` |
    | FreeBSD | none (md(4) only elides sectors of one repeated byte) | geli on the swap device |
    | OpenBSD | none | on by default |
    | Haiku | none | none |
    | Linux zram | a compressed RAM block device; optional writeback of idle pages to a backing device | dm-crypt under the backing device |
    | Linux zswap | a compressed cache in front of swap; writeback decompresses and writes the plain page | dm-crypt under swap, on the plain page |
    | XNU | the compressor is the anon pager: 64 KB segments, compaction, with or without swap | AES-XTS with per-boot keys on whole segments |
    | Zircon | LZ4 compression of reclaimable anon pages into slots; no swap | (no swap) |
    | Windows (documentation) | a compression store in the memory manager, paged to the page file | page-file encryption option |

- **K18 Pressure accounting.**  The kernel counts the time lost to a
  shortage of each resource (memory, I/O, CPU) as a share of the
  non-idle tasks, capped at the number of CPUs: "some" while at least
  one non-idle task is stalled on it, "full" while all of them are.
  The figures are kept per process group or container and host-wide,
  as running averages over 10 s, 1 min and 5 min and as raw totals,
  read through sysctl and SDT probes.  A memory stall counts only
  when the shortage is its cause: waiting for the page daemon on an
  allocation, waiting on a refault (K19), reading back from swap; a
  first read of a file is I/O, not memory pressure.  Consumers:
  tuning that adapts to measurements rather than fixed constants;
  K14 (c)'s boundary moves, from per-region pressure; K14 (e)'s sizing
  of compressed memory; an out-of-memory policy that acts before the
  hard kill; and containers, each of which sees its own figures
  (K14's counter visibility rule).  (Weiner et al., ASPLOS 2022,
  "TMO: Transparent Memory Offloading in Datacenters".)
- **K19 Refault detection in UVM.**  When an object's page is evicted,
  a shadow value holding an eviction counter stays in its slot in the
  object's page tree; on fault-in, the reuse distance (evictions since
  then) tells a refault from a first read.  File and anonymous reclaim
  are then balanced by the refault rate against the swap-in rate, in
  place of the fixed percentages `vm.anonmin`, `vm.anonmax`,
  `vm.filemin` and `vm.filemax`; refault counts show in vmstat(1), and
  K18 counts the waits on them.  A core change comes first: the
  radix tree that UVM shares with the rest of the system keeps the two
  low bits of every entry for its tags, so a value entry needs a third
  bit or a side table, made in the tree itself rather than around it
  ([Backlog](Backlog#netbsd-core-changes), core change 95).
- **K20 Page daemon scalability**, part of
  [retiring the kernel lock](#storage-and-networking-gaps) (measured
  contention decides the order there too).  Reclaim stays
  asynchronous: allocating threads wait for the page daemon and never
  evict pages themselves.  TLB shootdowns are batched per eviction
  batch instead of per page, with the next batch's scan overlapping
  the previous batch's flush and I/O.  Shared lists give way to
  per-CPU ownership, accepting a less precise choice of victim for
  less contention (Pan et al., SOSP 2025, "Scalable far memory:
  balancing faults and evictions").  Measured on a many-core machine
  before and after.
  - *Where UVM stands*: one global lock (`uvm_swap_data_lock`) covers
    all swap data, slot allocation from each device's blist included;
    one lock covers the CLOCK policy's queues, with per-CPU batches of
    queued page intents in front of it; one page-daemon thread.
  - *The swap path*: a swap that is all-to-all -- any core allocates
    slots, looks up the swap cache and walks a node's page list
    through shared structures and locks -- scales with neither SSDs
    nor cores.  Made core-centric (each core owns slot space, swap
    metadata and swap cache, delegates to the owner when it needs
    another core's metadata, and keeps its own page lists), it gave
    up to 3.4 times the throughput and 11.5 times lower mean latency
    on 128 cores with 8 NVMe SSDs (Ahn et al., FAST 2026,
    "ScaleSwap").
  - *Order*, cheapest relief first:
    1. **Per-CPU swap slot clusters**: slots taken from the blist in
       clusters and handed out locally, which takes
       `uvm_swap_data_lock` off the hot path; it helps every machine.
    2. **Per-CPU or per-NUMA-domain page queues**, which K21's
       run-time policy interface must allow.
    3. **A page-daemon thread per domain** (NUMA node or group of
       memory segments).

    Per-core swap devices are an option for large machines after
    that, not a step.
- **K21 Page replacement policies chosen at run time.**  UVM's
  page-daemon policy (`uvm_pdpolicy.h`: enqueue, dequeue, activate,
  deactivate, select a victim, balance the queues, ...) is chosen at
  compile time, CLOCK or CLOCK-Pro (`options PDPOLICY_CLOCKPRO`).  It
  becomes a run-time ops table that a module can provide; CLOCK stays
  the default and the fallback, and later each resource container can
  have a policy of its own.  The interface rules (Zussman, Zarkadas
  et al., SOSP 2025, "cache_ext", eviction policies per cgroup):
  - "propose victims" is separate from "page left": a proposed page
    may be busy, and pages also leave outside eviction (freed,
    truncated, relocated);
  - every page a policy proposes is validated before it is evicted;
  - a policy that proposes too few pages, or invalid ones, falls back
    to the default policy.
  - queues need not be global: a policy may keep its queues per CPU
    or per NUMA domain (K20, step 2).
  - a policy can take a contiguity goal: freeing the pages that would
    restore the runs a failed preferred-size allocation needed
    ([K6](#phase-4--depth)), woken by that failure and not only by
    low free memory;
  - a superpage has one reference bit, so a policy either demotes it
    to sample its pages (speculative demotion under pressure) or
    accepts the coarser information.

  Native policy modules first; no bytecode runtime is planned.  The
  first candidate is shaped like S3-FIFO (Yang et al., SOSP 2023,
  "FIFO Queues Are All You Need for Cache Eviction"): a small
  probation FIFO for new pages (quick demotion), a main CLOCK (lazy
  promotion: a hit sets a bit and moves nothing), and as its ghost of
  evicted pages K19's refault detection, which needs the radix tree's
  value entries ([Backlog](Backlog#netbsd-core-changes), core change
  95).  SIEVE (NSDI 2024) is not a candidate: its authors report that
  it does not resist scans on block workloads.  Policies are judged by
  K18's and K19's counters on our own workloads, not by published
  traces.
- **K16 Storage that survives a momentary loss of its device**, with
  multipath as the general case.  Planned; its first piece, restoring
  a network root's path on the same interface, is in place (point 8).
  Waiting on it: the network root's failover and multipath, and the
  interface events and configuration calls it needs (Backlog core
  changes 68-70).  What is in the tree is under
  [Storage and networking gaps](#storage-and-networking-gaps) ("No
  multipath"): a detaching disk driver revokes its vnodes, the mount
  is left on a dead vnode, and no layer holds I/O back.  The recovery
  chain has no resident part either: of the base daemons only ntpd and
  cgdconfig call `mlockall`; devpubd, iscsid, dhcpcd and wpa_supplicant
  do not, and devpubd reacts to a device event by running shell
  scripts from the root file system.  The page allocator has two
  reserves (`uvmexp.reserve_kernel`, `uvmexp.reserve_pagedaemon`) and
  none for a storage recovery path.  The design:
  1. **One layer, two uses.**  A persistent disk device above the
     paths, outliving each of them: file systems mount it, never a
     path.  It is identified by what the medium says about itself
     (NVMe NGUID or EUI-64, the SCSI VPD page 0x83 identifier, the GPT
     disk GUID; for card readers and USB bridges without a usable
     identifier, the label, the size and a check of known blocks).
     With one path it gives reset tolerance, with several it is
     multipath, and the same code serves both, so the single-path case
     every machine has tests the multipath machinery.
  2. **Hold, do not fail.**  While no path is usable the layer queues
     I/O instead of returning errors.  **Replaying the requests in
     flight is not enough**: a write the disk acknowledged and then lost
     with its cache is not in flight, and the flush that follows
     succeeds over what is left.  Whoever sits between a file system
     and a disk that can reset must keep every acknowledged write until
     a flush covering it has succeeded.  The plan: the layer keeps those
     writes itself and, when a path with the same identity returns,
     replays what was in flight and everything acknowledged since the
     last successful flush, first, before anything else, so no file
     system has to change and FFS without a journal, ext2fs and the
     rest get the same protection.  (The alternative -- failing the
     flush and having each file system re-apply from its own log --
     works only for file systems with a log and needs each one
     changed.)  **Memory is a design constraint, not only a cost**: the
     kept writes are heaviest exactly when memory is tight, because the
     page daemon cleans pages by writing them, and a page whose write
     is kept is not free until a flush covers it.  So the layer keeps a
     reference to the write's pages or buffer, not a second copy, where
     the caller's memory can be held (the page stays busy or wired until
     covered), and copies only what the caller will reuse; the kept set
     has a limit that shrinks with free memory and adapts to how long
     the device takes to flush, not a fixed constant, and reaching it
     makes the layer issue a cache flush itself, which releases
     everything kept; at the extreme (the recovery-path reserve, point
     5) the layer is write-through, a flush after each write, slow and
     safe; and the page daemon counts pages held this way as being
     cleaned, not as freed, so it does not believe memory is coming back
     before the flush.  A device without a working cache flush is
     treated as write-through (nothing to keep) or not held for.
     **Before code, measure the assumption**: the model assumes a reset
     can lose acknowledged writes from the device's cache, and which
     devices and kinds of reset really do -- a link or bus reset that
     keeps power, against a re-enumeration or brown-out that does not
     -- is not measured.  Planned: write without a flush, force each
     kind of reset the test machines can produce (USB port reset and
     re-enumeration, SD card re-initialisation, an NVMe controller
     reset), read back, per device.  The default stays the safe one,
     keep until flushed, for every device; a device class shown to keep
     its cache across a given kind of reset may be exempted for that
     kind only.  Outstanding flushes are reissued
     after all kept writes have been written again and before any later
     write is acknowledged, and a flush is reported successful only if
     it completed without a reset since its writes went out.  Writes are
     idempotent at block level, so rewriting is safe if the order within
     a block is kept.  FFS and WAPBL see a slow device, not a failed
     one, so on-disk ordering holds.
     The hold is bounded by policy per device: root and swap wait
     indefinitely by default (a stall beats a dead mount); other
     devices fail after a time that adapts to the device's observed
     reset durations, not a fixed constant.
  3. **Identity check on return.**  A device that comes back is
     accepted only if its identifier matches and it has not been
     written elsewhere in between (for removable media, a generation
     stamp in the layer's own metadata area or, lacking one, the
     journal head and the superblock time).  On a mismatch the queued
     I/O fails and the mount is forced down rather than written onto
     the wrong or a changed medium.
  4. **Path selection** for more than one path: NVMe ANA and SCSI ALUA
     states where the device reports them, otherwise round-robin or
     least-queue with failover; a path checker in the kernel (a read of
     a known block, or the transport's own keep-alive) on a callout,
     its interval adapting to observed latency (on K9's timers).
  5. **The resident set.**  Everything needed to notice a lost path and
     restore one must run without reading from the device that is
     missing:
     - detection, queueing, checking and rebinding are in the kernel,
       which is wired anyway; no script or daemon is on the path for a
       local disk;
     - where a user process cannot be avoided (iSCSI login, DHCP
       renewal and link authentication for a network root, a policy
       daemon), it is marked resident: the kernel wires its text, data
       and shared libraries at exec and keeps future mappings wired
       (the effect of `mlockall(MCL_CURRENT|MCL_FUTURE)`, applied by a
       per-executable mark or an rc.d knob so the program need not be
       changed), and it may not exec helpers during recovery; the
       marked set is listed and its wired size reported, so the cost is
       visible.  Long-term wiring of the resident set goes through
       K14's relocate-at-wiring rule;
     - its files are opened beforehand: configuration and keys are read
       at start and kept;
     - memory: a third page reserve for the recovery path, so that
       allocations made while restoring a path do not wait for the page
       daemon, whose own writes are stuck behind the held device; the
       page daemon skips pages whose backing device is held instead of
       blocking on them;
     - no path through syslog to disk, name service or any other lookup
       that can page in or block on the held device;
     - a wireless interface as a failover target for a network root
       needs its authentication running before the wired path fails:
       wpa_supplicant started and resident, or the keys held in the
       kernel, because the program lives on the root it would restore.

     A test enforces it: with the root device held, every process
     outside the resident set may stall, and the machine must recover
     when the path returns; a resident process that faults on the held
     device fails the test, reported with the faulting object.
  6. **What stays visible while held**: the console and ddb, a message
     naming the device and how long it has been held, and per device a
     set of counters (holds, duration, replays, identity rejections)
     through the existing statistics interfaces.
  7. **Model first**: the hold and replay state machine (path up, down,
     returning, identity accepted or rejected; in-flight, queued, flush
     pending) is small and has the usual lost-flush and reordered-write
     failure modes, so it gets a model with its invariants turned into
     `KASSERT`s before the code.  The journal side is modelled
     (`tests/models/vfs/HoldReplay.tla`,
     [Models of kernel protocols](Models-of-kernel-protocols)), and it
     settles two questions: a reset is never seen by the journal as a
     failed flush once the layer keeps the acknowledged writes (point
     2), and flushes are reissued after the kept writes and before any
     later acknowledgement (point 2).  A flush that fails for another
     reason is still only logged by the journal
     ([Backlog](Backlog#netbsd-core-changes)).  A second design model,
     `tests/models/vfs/HoldPaths.tla`, covers several paths that reset
     and come back with our device or another behind them, a page
     daemon and a restorer; it gives three **design requirements**, each
     failing in the model when taken away:
     - **the restorer's code cannot be paged out**: its code is clean
       pages read from the very disk that is held, so it is the page
       daemon's first choice and could not be read back (with two paths
       this bites only when both were down at once);
     - **the restorer has memory set aside that writers cannot take**;
     - **the restorer checks who answers on a path before using it**.

     Still open: how long the identity check on a returning device
     stays open, the kept set's limit against the page daemon, and the
     measurement of resets (point 2), which comes before code.

  8. **The network root is the first instance.**  For a root over NFS
     the identity (point 3) is the server and export and each network
     interface reaching it is a path: the same interface re-attaching
     is the single-path case, failover to another interface the
     multipath case.  NFS already has the hold (a hard mount retries)
     and the keeping of acknowledged writes (NFSv3 unstable writes
     kept until a `COMMIT`, and written again when the server's write
     verifier changes), which is the model point 2 follows for disks.
     Restoring the path is the first piece of K16 built: when the same
     interface returns, the kernel applies the recorded boot
     configuration again; failover to another interface is a hook for a
     later policy; and the record of a target's paths
     (`<sys/storpath.h>`, `kern/subr_storpath.c`) is the one the disk
     layer is to use, so every kind of storage reports path events the
     same way ([Storage and networking gaps](#storage-and-networking-gaps),
     "A network root and its interface").
     Point 5 applies as well: an address-lease renewal that has to
     page in from the unreachable server cannot complete.

  Scope: beyond the network root (point 8), the same layer serves
  NVMe over Fabrics and iSCSI roots.  Swap on a held device: anonymous pages
  already swapped out are unreachable until it returns, so the
  resident set must never be swapped, which wiring gives.  Not in
  scope: a medium that returns with different contents, and redundancy
  across media (RAID: raidframe, ZFS).  One of H1's reflexes in the
  kernel; a first slice comes early in the
  [Raspberry Pi track](#raspberry-pi-track-evbarm).
- **N1 Network throughput**, in the order of the
  [gaps above](#storage-and-networking-gaps): `NET_MPSAFE` on by
  default and what breaks fixed; software receive coalescing; TSO end
  to end, UDP segmentation offload, per-CPU transmit queues,
  socket-buffer autotuning and pacing; zero-copy send.  With it, the
  bnxt(4) driver from OpenBSD's, for 25–200 Gb/s adapters.
- **K13 Following the kernel messages**: `dmesg -w`, on a
  message-buffer interface for many readers (as Linux's `/dev/kmsg`):
  each open has its own cursor, records carry sequence numbers so a
  reader that falls behind a wrap learns how much it missed, and the
  device supports poll and kqueue.  syslogd keeps `/dev/klog`, and
  crash dumps stay readable (`dmesg -M`).  It feeds H2's `dmesg`
  service, and becomes a reader of O1's structured log records.
- **O1 Kernel observability: one self-describing event stream,
  exported as OpenTelemetry** ([plan](Plan-kernel-observability)).
  Kernel messages are text in the message buffer; counters are spread
  over sysctl, envsys, `evcnt` and vmstat; tracing is DTrace; nothing
  ties them together or exports them in a standard form.  Instead:
  compact binary events in per-CPU lock-free rings, each type
  described by the kernel's own CTF data, so a reader needs no
  manifests ([CTF for DTrace](CTF-type-data-for-DTrace), T4); messages
  become structured log records, counters metrics, DTrace and static
  probes trace spans, DTrace sampling profiles (accurate after K9's
  first layer); a trace context set by a user thread follows its
  system calls and the kernel work done for it, the same field that
  carries K9's deadlines down the I/O stack; a daemon exports OTLP,
  while `dmesg -w` (K13), the netcons command layer (H2) and the
  self-healing agent (H1) read the native stream, which also carries
  K9's timing-health reports.  Always-on sources stay cheap; costly
  ones are switched on when wanted.  Prior art: Perfetto, ETW, macOS's
  unified logging, Fuchsia's Inspect and FXT, illumos's FMA and kstat,
  and OpenTelemetry's eBPF agents on Linux, all from user space or in
  formats of their own; no production kernel emits OpenTelemetry
  itself or carries all four signals in one correlated,
  self-describing stream.
- **N5 Enterprise Wi-Fi, complete**: wpa_supplicant already carries
  EAP-TLS, PEAP, TTLS, MSCHAPv2, GTC, MD5, LEAP, OTP and PSK (EAP-FAST
  and EAP-PWD are off); drivers select 802.1X key management in
  firmware.  To come: enterprise networks set up from the desktop's
  network settings, and 802.1X with SHA-256 and Suite B alongside N4.
- **H1 Recovery**: the system mending what it can and telling what it
  cannot.  Recovery climbs a ladder, smallest scope first: one
  entry-point call, a device instance, a service (the exec that keeps
  memory, below), the whole kernel (the crash kernel, below).
  Reflexes in the kernel first: drivers that reinitialize
  after a hardware fault (as rge(4) does, and usbnet(9) resetting a
  deaf USB adapter with its interface kept, [USB](USB#why-this-is-in-the-kernel)),
  storage that holds I/O
  through a lost device and replays it (K16, whose hold state the
  structured debugger output shows), failed attaches that clean
  up so that a reload or rescan can try again, watchdogs.  Clean-up
  by construction comes from a per-device resource ledger on
  `device_t`, released newest first on detach and on a failed attach
  ([Backlog](Backlog#netbsd-core-changes), core change 97).  In order:
  the ledger (plain C, first), which is the object tracking of Nooks
  without its isolation (Swift, Bershad and Levy, SOSP 2003,
  "Improving the Reliability of Commodity Operating Systems"), with
  every failed-attach path driven once by fault injection at its
  wrappers ([Testing](Testing#every-failed-attach-once-planned-aibsd),
  core change 98); then a
  restartable driver instance, detached and attached again after a
  fault, after shadow drivers, which record the kernel's requests to
  a driver and replay them to the restarted instance so its clients
  carry on (Swift, Annamalai, Bershad and Levy, OSDI 2004,
  "Recovering Device Drivers"); then isolation domains (memory
  protection keys, MTE, pointer authentication) only once the driver
  interface is ownership-clean, since heap isolation, single
  ownership and linearity are what let a crashed driver be cleaned up
  by freeing what it owns wholesale (Burtsev et al., HotOS 2023,
  "Evolving Operating Systems Towards Secure Kernel-Driver
  Interfaces"); the ledger is that idea restricted to resources the
  kernel owns.

  **Isolation domains** are designed in three layers: the policy
  (which drivers get a domain: new ones, agent-written ones, those
  that face untrusted firmware), the abstraction (the instance, its
  ledger, ownership handed over at the boundary) and the mechanism
  (protection keys for supervisor pages, MTE, CHERI, the IOMMU, a
  virtual machine).  The abstraction is defined independently of any
  one mechanism and mapped onto what each port has, since
  abstractions bound to one mechanism do not compose (Lefeuvre,
  Dautenhahn, Chisnall and Olivier, IEEE S&P 2025, "SoK: Software
  Compartmentalization").  Research on compartments mostly leaves
  availability aside, though availability is what most deployed
  compartmentalisation is for; that is where H1 aims.  Isolation
  domains contain faults; they are not a
  security boundary while the driver can still reach the page tables
  or program DMA, so per-device IOMMU domains (K2) belong to the same
  step.  The hardware offers 16 domains (memory protection keys, ARM
  memory domains, MTE colours), fewer than a desktop has drivers, so
  the step needs domains multiplexed or drivers grouped by trust,
  decided when it starts (Lim et al., 2024, "Securing Monolithic
  Kernels using Compartmentalization", arXiv 2404.08716, surveys the
  designs).  Containing a buggy driver's faults is the first goal; a boundary
  against a malicious driver also needs the kernel side to treat
  everything the driver writes into shared objects as untrusted
  input, copied in and then checked, with check and use atomic, which
  no existing isolation framework enforces, and with 46 to about 2000
  fields shared per driver only glue generated from a declared
  interface scales (Huang et al., 2024, "SoK: Understanding the Attack
  Surface in Device Driver Isolation Frameworks", arXiv 2412.16754).

  **A driver instance has failed cleanly** when (a) every thread inside
  it is unwound to the driver's entry point and its caller gets an
  error, never half-updated data; (b) later calls into the dead
  instance fail with an error, not a panic; (c) everything it held is
  released without leaks (the ledger), and nothing outside holds a
  pointer into its private state; (d) objects it handed over before
  the fault (mbufs, bufs) stay valid with their new owner.  These
  conditions are modelled in TLA+, as a device model, before any code
  ([Models of kernel protocols](Models-of-kernel-protocols#modelling-plan)).
  Restart then releases through the ledger, attaches again with the
  saved attach arguments and re-issues the interrupted request: the
  shadow-driver replay, with autoconf's attach record and the ledger
  as the record of how the driver was set up.  The conditions and the
  reference costs are RedLeaf's (Narayanan et al., OSDI 2020,
  "RedLeaf: Isolation and Communication in a Safe Operating System"):
  a null cross-domain call costs 124 cycles, and a block driver
  crashed every second under a file-system load costs 5% of read and
  16% of write throughput.  RedLeaf frees a dead domain's heap
  wholesale because its language guarantees that nothing outside
  points into it; C cannot prove that, so the ledger releases each
  resource through its own release function, newest first.  The
  cheapest first ownership check, long before any isolation, is a
  `DIAGNOSTIC` check at the entry points that hand objects over
  ([Backlog](Backlog#testing), ownership at the driver boundary).
  Rolling a critical section back instead is not enough in general:
  restoring the pre-values that static analysis finds for the section
  covers plain fields but not linked structures, so the lock would be
  released over half-updated state (Li, Tang and Hsu, KISV 2025,
  "Compartment, Crash, and Continue: Toward Resilient Monolithic OS
  Kernels", kCOMALIVE).  The rule: a fault while holding a lock over
  state the faulting instance does not own fails that state's owner
  rather than rolling the state back silently, unless a model shows
  that the section's whole write set is covered.  A failure inside a
  clean-up path (detach, destroy) cannot be rolled back, only
  forward: what is still in the ledger is released, then the instance
  is quarantined; about a quarter of recent kernel bugs found by
  fuzzing sit in clean-up paths.  A device's own
  state is checkpointed where power management already saves and
  restores it: the pmf(9) suspend and resume hooks (Kadav, Renzelmann
  and Swift, ASPLOS 2013, "Fine-grained Fault Tolerance using Device
  Checkpoints").

  Then a structured ddb (machine-readable output, structures printed by
  their CTF types) driven from another machine over netcons, which
  helps crash triage on the test machines and can start earlier.
  Later stages (a crash kernel in reserved memory that reads the dead
  kernel's memory by type; a statically partitioned supervisor beside
  the system, with an agent that can freeze, inspect and reset) are
  Phase 4.  The crash kernel is preloaded: it reads the failed
  kernel's memory and rebuilds the running processes from the state
  visible outside the kernel (address spaces, open files, terminals),
  which a prototype did in over 97% of injected crashes (Depoutovitch
  and Stumm, EuroSys 2010, "Otherworld: Giving Applications a Chance
  to Survive OS Kernel Crashes").  It reads the dead kernel through
  CTF, the same CTF the supervisor's agent needs to inspect a live
  one: one investment, two users.  A structure whose lock was free at
  the crash can be trusted; one whose lock was held is rebuilt or
  dropped.  All of them read a machine that must hold still: a panic
  that stops the other CPUs first, and runs without depending on lock
  state, is core change 93 in the [Backlog](Backlog#netbsd-core-changes).  Needs the persistent panic log, CTF throughout (T4's
  `libctf`) and K10's records.  K9 adds its inputs and guarantees:
  timing health that names what delayed a clock event, a deadman
  timer, and a CPU reservation that keeps the repair agent running
  under overload ([plan](Plan-high-resolution-timers-and-realtime#aibsds-own-contributions)).
  Later, service-level recovery: a failed server process restarts
  with its long-lived state kept and its transient state discarded,
  on an exec that keeps chosen memory ranges, moved rather than
  copied into the new address space at the same virtual addresses (in
  UVM an operation on [map entries](Virtual-memory#uvms-data-structures)
  during `execve`), with a hook so that the run-time linker maps
  around them; the same primitive serves the live update of a daemon.
  It never restarts with state that was in the middle of being
  modified: a failure inside such a region falls back to a full
  restart, the user-space counterpart of the driver instance's rule
  that half-updated data is never handed back (Phoenix, in Further
  reading, cut recoveries that took half an hour with warm-up to under
  a second across 17 real bugs in six large servers, on Linux only).
  Code an agent writes or repairs is accepted on checks of what it
  does -- its effects against a specification, tests, models -- not on
  how it reads ([Backlog](Backlog#testing), device protocol monitor).
- **H2 A command layer over netcons**: the transport for H1's
  structured ddb and what follows it.  netcons becomes a small
  authenticated message bus.  A request is a signed packet (Ed25519,
  with a nonce and sequence number against replay, as netcons'
  commands are signed now) carrying a service name, a request id and a
  compact binary payload; replies carry the same id, and the last one
  an end marker.  netcons itself does transport, authentication and
  retransmission only.  **Services** register and deregister at run
  time (`netcons_service_register(name, ops)`,
  `netcons_service_deregister`), so a module brings its service when
  it loads and takes it away when it unloads; the present commands
  (`ping`, `reset`, `ddb`, `input`) become the first built-in
  services.  **ddb** registers its commands from its own command
  tables, so every ddb command, including ones added later, is a
  structured request (service `ddb`, command `bt`, argument a process
  id); it runs without line editing or the pager, and its output comes
  back as tagged reply packets.  That replaces typing characters into
  ddb's line editor over the network (the `input` command), which
  loses leading characters and stops at the pager.  Later services:
  sysctl reads, `dmesg` (on K13), module load and unload, statistics,
  and the crash-kernel and supervisor stages of H1.  **MCP stays on
  the other machine**: a small program there maps MCP tools onto these
  packets and builds its tool list from the services the machine
  reports, so the kernel parses no JSON.  Needs netcons in the driver
  of each machine it serves (genet(4) next).
- **H4 A standing watcher**, beside H1's agent rather than a track of
  its own: a process that follows the system's statistics and running
  metrics and flags what is anomalous *for this machine*, against
  baselines it keeps in a store of its own.  Inputs: the per-subsystem
  event counters and censuses (K14's among them), DTrace with CTF
  types, envsys(4) sensors.  It acts only through the same typed,
  allow-listed actions as H1's agent, and reports through the kernel
  message buffer (O1's event stream) and H2's channels.  Live patching
  is the far end of its action list, on the kernel code-patching
  groundwork ([core change 22](Backlog#netbsd-core-changes) for
  aarch64).  Every invariant proved under Q1 is an exact thing for it
  to watch at run time.
- **B1 EFI boot**: an opt-in kernel that is its own EFI program (a
  PE/COFF header and a stub doing efiboot's work, from efiboot's code,
  not Linux's GPL stub), for firmware or another boot manager to start
  and for one signed image (kernel, command line, modules); efiboot
  stays the default.  Both set the Boot Loader Interface variables
  (`LoaderInfo`, `LoaderDevicePartUUID`), and the kernel uses the
  latter to find its boot disk.
- **B2 Boot once, and rescue**: to review first, what UEFI boot
  selection works now (efi(8) sets `BootNext`; efiboot has no one-shot
  entry of its own, as the Boot Loader Interface's
  `LoaderEntryOneShot`), then a boot that tries a new kernel once and
  falls back by itself.  A rescue environment: a small image (kernel
  and memory disk, from the install media's tools) kept on the EFI
  system partition, chosen from the boot menu or by `BootNext`, with
  the network and SSH up, the disks' file systems and cgd/fscrypt
  keys at hand, and the crash dump and panic log
  ([Backlog](Backlog) persistent panic log) to read.
- **B3 Secure Boot, prepared**: signed boot chains need B1's single
  image or a signed efiboot that checks what it loads (kernel and
  modules, by a key the system enrols in MOK or `db`), a lockdown
  mode once booted signed (no unsigned modules, no `/dev/mem`), and
  the measured-boot side (TPM event log) alongside.  Preparation
  first: reproducible, signable images and the signing step in the
  build; whether to use shim and Microsoft's CA or only the owner's
  keys is a later decision.
- **S1 Software bill of materials**: to research.  The import
  machinery already records each upstream's tag, commit and the
  licenses of the files built (F1); an SPDX or CycloneDX document per
  set and per release, generated from the import configurations, the
  build's metalog and the set lists, would carry that to users, with
  the vulnerability data (VEX) for it.
- **V1 Virtualization for hosts**: NVMM runs guests with AMD and Intel
  hardware virtualization under QEMU; to assess against Linux's KVM
  and plan: virtio devices served in the kernel (vhost-net,
  vhost-vsock) instead of through QEMU, device passthrough on K2's
  IOMMU (VFIO-style), nested paging and posted interrupts measured,
  and GPU sharing with guests (virtio-gpu with venus and native
  contexts, on G1).  The guest side: aiBSD gives memory back to its
  host through free page reporting and virtio-mem, on K14 (c)'s
  blocks ([K14](#phase-3--developer-platform-and-buses), guest memory
  elasticity).
- **K12 Namespaces** (waiting on it as well: a clean emulation root
  for X2's games and [G4](#phase-4--depth)'s compute userland, and its network namespaces for
  FreeBSD net80211's per-stack code, compiled out in N6's port, so two
  software radios on one host can exchange IP traffic in tests): aiBSD's own isolation
  facility, a BSD design drawing on FreeBSD's jails (one structure
  naming what a confined process may see), Linux's namespaces (each
  kind of name separable: mounts, process IDs, network, host name, IPC, users and
  their ID mappings) and Plan 9's per-process name spaces (a process's
  view of the file tree as its own, composed by binding), with design
  of its own where those disagree.  The design is still to be
  written; what it must settle includes whether unprivileged processes
  may make namespaces (Linux allows user namespaces, which Steam
  relies on), and how IDs and paths are looked up per namespace.  The
  native interface comes first; `compat_linux`'s `unshare`, `setns`
  and `clone` flags (X1) and C5's containers are built on it.  Kernel
  counters seen from inside a namespace follow K14's counter
  visibility rule: per-container figures only, host-wide ones hidden
  or replaced.
- **X1 Linux binaries**: Linux programs run unmodified through
  `compat_linux`, measured rather than hoped for.  The syscall table
  brought to current Linux, x86_64 and aarch64 (and i386 through
  `compat_linux32`), each call implemented or failing as Linux does
  where NetBSD has no equivalent; `io_uring` assessed (unimplemented
  now).  Coverage proven with Linux's own tests run under emulation
  (the Linux Test Project's syscall tests, glibc's and musl's suites),
  their failures the gap list.  The module loaded when a Linux binary
  is first run, once audited (NetBSD stopped loading it on demand
  after past security problems in the emulation); `/emul/linux` set up
  by one command from a chosen distribution's minimal root, kept up
  to date, its version recorded.  Linux's namespace system calls are
  mapped onto K12.
- **X2 Linux games (Steam)**: Steam and most commercial games are
  Linux binaries.  Under `compat_linux` they load Linux's own 32- and
  64-bit libraries from `/emul/linux`, never NetBSD's: so the path to
  them is K12's namespaces, X1's namespace system calls (Steam's
  container runtime, pressure-vessel, needs user namespaces), then
  `compat_linux`'s DRM and amdgpu ioctls and its futex and eventfd
  coverage, and a Linux userland with 32- and 64-bit Mesa in the
  emulation root.  G4's compute userland runs the same way and adds the
  KFD ioctls and a Linux-shaped view of the KFD topology
  ([G4](#phase-4--depth)).  NetBSD's own 32-bit X11 and GL libraries
  (`MKCOMPATX11`, opt-in as in NetBSD) are not on this path: they
  serve native 32-bit NetBSD programs that use GL and a 32-bit Wine
  built for NetBSD.

### Phase 4 — Depth

- **T5 Hardening**: CFI (clang's full CFI needs T4's LTO; kCFI for the
  kernel does not), SafeStack, Scudo and GWP-ASan, libc++
  hardening; CET shadow stacks, HWASan and memory tagging with
  their kernel support.  Memory protection keys (x86 PKU, on Intel and
  on AMD since Zen 3; arm64's permission overlays, POE, later): the
  kernel tags pages with a key (`pkey_alloc`, `pkey_mprotect`,
  `pkey_free`, as Linux names them), saves each thread's rights
  register (PKRU) with its other XSAVE state and in signal contexts,
  and each thread then changes its own access to a key's pages with
  one unprivileged instruction, without a system call or TLB flush.
  The first users are JITs: code pages writable only by the thread
  that is writing code and only while it does, executable for every
  other thread, in place of the second, writable mapping of the code
  that JITs use under PaX MPROTECT today (T7); then keys guarding a
  library's secrets (keys, allocator metadata) from the rest of the
  process.
- **C3 Correctly rounded libm** (LLVM libc / CORE-MATH), measured
  against the current one.
- **C4 Locale data** from current CLDR.
- **K6 User superpages**, transparent to programs.  The design is
  Navarro, Iyer, Druschel and Cox's (OSDI 2002, "Practical,
  Transparent Operating System Support for Superpages"), whose
  implementation is FreeBSD's `vm_reserv.c` (BSD-2-Clause); it is
  ported onto UVM objects, with its notices, not reinvented.
  - *Where UVM stands*: no reservations and no interface for
    allocating large pages.  The x86 pmap uses large pages only for
    the kernel's own mappings (its image and the direct map), and the
    paths that enter and remove kernel mappings assert that they
    never meet one.  K6 is therefore three pieces: a reservation layer
    in UVM, promotion and demotion in the pmap (FreeBSD's amd64
    `pmap_promote_pde()` and `pmap_demote_pde()` as the model), and a
    fault path that consults reservations.
  - *Reservations*: at fault time a preferred size is chosen from the
    object.  For an object of fixed size it is the largest aligned
    size that fits inside the object and overlaps no other
    reservation; for a growing object (heap, stack) it is also capped
    at the object's current size.  That extent is taken from the
    allocator, only the faulted page is mapped, and the rest stays
    reserved for the object.  When no extent of the wanted size is
    free, the reservation whose last allocation is oldest is broken
    up, rather than the request refused.
  - *Promotion*: only when an aligned extent is fully populated; pages
    are not filled in to complete one, so a program's footprint does
    not grow.
  - *Demotion*, incremental: when a constituent page is evicted, when
    protection changes on part of the superpage, and for a clean
    superpage at its first write, with promotion again once every page
    is dirty, so that one dirty 4 KiB page does not cost a 2 MiB
    write.
  - *Population map*: per object, a radix tree with counts of "some"
    and "full" per level, which answers the fault's lookup, overlap,
    promotion and preemption.
  - *Repair after the fact*: reservations give contiguity at
    allocation time and degrade with uptime, so a background
    coalescing daemon restores runs (Yan, Lustig, Nellans and
    Bhattacharjee, ISCA 2019, "Translation Ranger: Operating System
    Support for Contiguity-Aware TLBs"; there runs about 40 times
    larger than Linux's default, 120 GB covered by at most 128 runs,
    under 2% overhead with no contiguity-aware TLB to gain from it).
    The rules:
    - each mapping region has an anchor, a pair of virtual page and
      physical frame, aligned to the largest page size not above the
      region's size; regions under 2 MiB are ignored;
    - the daemon moves the region's pages into place around the
      anchor: to a free target frame by moving the page, to an in-use
      one by exchanging the two (K14's exchange primitive);
    - physical memory is either coalesced (held by an anchor) or
      uncoalesced, so regions do not fight over frames: a new anchor
      goes first-fit into uncoalesced space, and when a growing
      region comes to overlap another, the smaller one moves.  This
      is not a second structure: coalesced and uncoalesced are states
      of K14 (c)'s 2 MiB blocks
      ([K14](#phase-3--developer-platform-and-buses));
    - an unmovable kernel page is skipped for good, and no new anchor
      is placed after one; a busy page (I/O, DMA, writeback) is
      retried in the next round;
    - a shared or copy-on-write-shared range is coalesced once, by
      the anchor of its first mapping;
    - the rate is tunable, and the daemon runs on idle cycles.
  - *Sizes*: on aarch64 the first size is 64 KiB (16 pages under the
    contiguous bit), before 2 MiB: 64 KiB runs are common even on
    long-running fragmented machines, 2 MiB runs are rare without K14
    (c).  FreeBSD's arm64 already nests 64 KiB contiguous-bit runs
    inside 2 MiB reservations.  The coalescing daemon's first target
    runs are 64 KiB aligned, then 2 MiB; 32 MiB (16 times 2 MiB under
    the contiguous bit) and 1 GiB later.  A 64 KiB aligned run serves
    both architectures: the contiguous bit with a 4 KiB granule maps
    it with one TLB entry, and AMD's Zen cores are reported (by
    published measurement studies) to examine the eight 4 KiB entries
    in one 64-byte cache line of a page table and cache them as one
    32 KiB TLB entry when they map an aligned, physically contiguous
    32 KiB run, so the same run takes two entries there.
  - *Links*: breaking the oldest reservation is the cheap first answer
    to fragmentation, before K14's relocation and contiguous
    allocation ([K14](#phase-3--developer-platform-and-buses)), which
    supply the runs when it is not enough.  The paper's clustering of
    wired kernel pages is what K14 (c)'s unmovable blocks do.  K21's
    interface rules take a contiguity goal from failed preferred-size
    allocations and say how a policy treats a superpage's single
    reference bit ([K21](#phase-3--developer-platform-and-buses)).
- **K7 Wi-Fi 6/7** (802.11ax and 802.11be, on N6's net80211 and
  drivers), **K8 AMX state**, OpenZFS (I3).
- **N2 Encrypted transport and offload**: kernel TLS from FreeBSD's;
  inline TLS and IPsec on NICs that have it; a kernel QUIC transport
  for SMB and NFS over QUIC.  It builds on K15's crypto interface and
  its engines rather than introducing them.  **N3 RDMA**: verbs, `rdma_cm`, a software RoCE device for
  testing, and the bnxt and mlx5 RDMA sides.
- **K17 Distributed storage**: one distributed storage core with
  protocol front ends, not a separate stack per protocol.
  - *Data*: object servers with computed placement in the style of
    CRUSH (Weil et al., SC 2006), so that no lookup service sits on
    the data path; replication or erasure coding; self-healing.
  - *Metadata*: a replicated state machine of the Raft class for the
    namespace, leases and layouts.  It is modelled in TLA+, and its
    safety property proved, before any server code exists.  Metadata
    scaling follows the scalable commutativity rule
    ([above](#storage-and-networking-gaps)); ScaleFS (SOSP 2017) shows
    the file-system shape it leads to.
  - *Front ends*: NFSv4.2 with pNFS flexfiles (RFC 8435) first, its
    layouts computed by the placement function, so that stock clients
    get parallel I/O; NVMe over TCP, later RDMA (N3), for block
    devices; 9P for virtual machines (V1).  Ceph's own protocol only
    as a client of foreign clusters.
  - *Software base*: a port of FreeBSD's kernel RPC (MP-safe, with
    reconnection and RPCSEC_GSS), then FreeBSD's NFSv4.x client and
    server (pNFS metadata and data servers, flexfile mirroring),
    joined to NetBSD's UVM, UBC and genfs.  The existing NFSv3 client
    meanwhile gets only the MP-safety it needs
    ([Backlog](Backlog#netbsd-core-changes), core change 88).
  - *Order*: (1) deferred reclamation in the core (per-CPU batched
    frees on pserialize in place; pool_cache integration next, core
    change 89);
    (2) MP-safe kernel RPC and partitioned network processing, whose
    per-connection CPUs meet SMT placement (core change 87); (3) the
    v4 client; (4) the v4 server and the replicated metadata service;
    (5) object servers with pNFS layouts; (6) NVMe-oF and 9P, then
    RDMA.
  - *Proof of throughput*: the data plane reaches a stated share of
    the raw link bandwidth; metadata scales under the commutativity
    tests; fault injection loses no acknowledged write.
  - *Main risk*: failover of a metadata server, that is, recalling
    leases and layouts; that is why the metadata service is modelled
    first.
- **N7 Mesh networking**, in order: (1) multipath (ECMP) and
  source-specific IPv6 routes in the routing table (core change 90);
  (2) wg(4) fully MP-safe and multi-queue, and a native BSD-licensed
  overlay control daemon (peer discovery, NAT traversal, relay
  fallback, key rotation) that speaks the coordination protocol
  Headscale serves; (3) Babel (RFC 8966, babeld); (4) 802.11s from the
  net80211 import (`ieee80211_mesh.c` and `ieee80211_hwmp.c`, behind
  the `ieee80211_support_mesh` option) on N6's net80211, and mesh-point
  mode for the MT7922 through N6's Linux 802.11 layer and mt76.  Two
  pieces are open there: the layer must map net80211's mesh vap onto
  the driver's mesh-point interface, and Linux's driver for the
  MT7921/MT7922 family offers station, access-point and P2P interfaces
  but not mesh point (mt76's MT7915 and MT7996 drivers do), so the
  chip firmware's support for it is established first.
  B.A.T.M.A.N. advanced is not planned (GPL); Thread and Matter, and
  Bluetooth mesh, only if the
  [Raspberry Pi track](#raspberry-pi-track-evbarm) asks for them.
  The overlay gives K17's storage cluster its authenticated
  transport, and multipath routes feed N1's receive-side partitioning
  and pNFS multipath.
- **G5 GPU drivers beyond amdgpu**: radeon on older AMD GPUs, nouveau
  (and watching whether NVIDIA's newest GPUs need nova, which is
  Rust), Intel's i915 and xe, and the Arm GPU drivers on evbarm; each
  on the DRM port's interfaces, with its own real-hardware testing.
- **K11 Intel DSP audio**, after i915: recent Intel laptops (Gemini
  Lake on, and most Chromebooks) route sound through the audio DSP
  rather than plain HD Audio.  Four layers, as Linux has them: the DSP
  firmware (Sound Open Firmware, `sof-bin`, through the firmware sets);
  the SOF host driver, which loads it, speaks its IPC and builds its
  pipelines from a topology file (mostly dual-licensed GPL-2.0 or
  BSD-3-Clause); ALSA's SoC framework (ASoC: components, DAPM, DAI
  links), GPL-only; and the codec and machine drivers (an rt5682
  headset codec and a max98357a amplifier over I2S, matched by ACPI and
  DMI), ASoC drivers each.  The DRM port's pattern: Linux code
  pristine underneath on the LinuxKPI layer, the GPL-only parts behind
  a build switch as `MKDRM_GPL` is, and audio(4) on top, so
  `audioctl`, mixers and every program use it unchanged.
- **G4 GPU compute.**  The kernel side is native; the compute userland
  runs first as Linux binaries.
  - **Core change 3 first**: MMU notifiers and page pinning in UVM
    ([Backlog](Backlog#netbsd-core-changes)).  It is the gate for
    userptr buffers (Vulkan's external host memory), for KFD, and later
    for nouveau's shared virtual memory.  It is teardown- and
    locking-heavy -- a notifier fires while a process exits, unmaps
    or is paged out, against a driver tearing down its mirror -- so its
    design is modelled before it is written, on
    [Q2](#phase-4--depth)'s teardown template.
  - **Device-memory pages** next (an HMM equivalent: VRAM pages the
    CPU's page tables can name), for shared virtual memory (`SVM`, the
    GPU following the CPU's page tables).
  - **KFD itself**: amdgpu's `/dev/kfd` (MIT like the rest of amdgpu)
    ported natively: per-process state that follows the process's
    exit, user-mode queues and doorbells, events, memory (VRAM and
    system memory mapped for the GPU, evicted under memory pressure),
    and the topology, natively a `sysctl` tree.  The interface works
    without shared virtual memory first, as on GPUs that lack it.
  - **The userland through Linux emulation**: the ROCm runtime (ROCr,
    the HSA runtime), HIP and the libraries (rocBLAS, rocFFT, MIOpen
    and the rest) run as Linux binaries from a distribution's or the
    vendor's packages under `compat_linux`, as the game client of
    [X2](#phase-3--developer-platform-and-buses) does.  What that needs
    it shares with X2: translation of the DRM and KFD ioctls (Linux's
    request encoding and structures) in the emulation layer; a
    Linux-shaped view of the KFD topology in the emulated `/sys`, beside
    the native `sysctl` tree -- one source of truth in the kernel shown
    two ways, the native interface for native tools and the Linux-shaped
    view only where Linux programs need it; the emulation's coverage of
    `eventfd`, futexes, `/proc` and device `mmap`; and a distribution's
    userland installed under the emulation root, which K12's namespaces
    ([K12](#phase-3--developer-platform-and-buses)) make clean.  To verify from the source
    before the design: how the ROCm runtime discovers devices (the
    sysfs topology it reads, and what else).
  - **A native port** of ROCm (built from source as Debian packages it,
    device code from clang's AMDGPU target in T1's LLVM) is optional and
    later.
  - **Nearer routes that need no KFD**: OpenCL through Mesa's rusticl on
    the present driver, which waits on Rust in base userland and the
    OpenCL compiler imports Mesa needs ([Plan Mesa 26](Plan-Mesa-26#steps),
    step 8); and Vulkan compute through radv, available with the
    present driver (G2).
  Proof on the netboot GPUs: `rocminfo`, HIP's tests, rocBLAS's.
- **C5 Containers and application bundles**: run a plain NetBSD (or
  older aiBSD) sysroot isolated from the host: its own file system
  view, process and network spaces, resource limits; built on K12's
  namespaces, with secmodel, npf and rlimits for the rest.  On it, self-contained application bundles in the
  manner of Flatpak.  Old binaries whose libraries base has replaced
  (`libc++.so.1` after T1) run in the sysroot of their release.
  Counters inside a container follow the visibility rule in
  [K14](#phase-3--developer-platform-and-buses).
- **H3 Installer assistant**: the local language-model engine of H1's
  agent stages, also on the install media.  The installing person
  states the intent in words or speech ("install on the larger disk,
  keep the existing Windows partition, encrypt home"); the assistant
  turns it into an explicit install plan (partitions, file systems,
  sets, users), shows it, reads it back when speech is on, and applies
  it only after confirmation.  The installer's own code performs every
  step; the model never runs a destructive step itself.
  - **Offline and local**: nothing leaves the machine, and no network
    is needed at install time.
  - **Grounded in probed facts**: the disks, the operating systems and
    partitions already on them (what I1, I3 and I4 read; keeping a
    Windows partition is I4's work), the drivers that
    attached and the firmware they need.
  - **Optional**: a small quantized model; the installer never depends
    on it.  The plain menus remain, and machines without enough memory
    skip the assistant.
  - **After installation** the same assistant is the way into H1's
    repair: a request to fix something starts there.
  - Speech input is D4's recognizer on the same engine: the small
    command model on the install media, dictation where the larger
    model is installed.
  - Needs the local engine, D4's speech path for speech in and out,
    and the storage probing.
- **Q1 Verified cores**: the kernel's small, central and concurrent
  algorithms proved rather than only tested, each against a written
  specification, proofs kept in the tree and rerun in CI:
  - **Concurrency protocols** model-checked: pserialize, psref,
    localcount, the run-queue migration and steal paths, sleep queues
    and turnstiles, futex wakeups (TLA+ models of the protocol;
    GenMC or herd7 for the code under the C11 and kernel memory
    models, so weak-ordering bugs on aarch64 show up).
  - **Scheduler** policies: the K1 simulator's invariants (no thread
    lost or queued twice, affinity and processor sets respected,
    trust-domain exclusion, a policy's fairness bound) proved for all
    interleavings on small topologies, not only sampled.
  - **Allocators**: pool and pool_cache, vmem, kmem, uvm's page
    allocator; bounded model checking (CBMC, ESBMC) of the C code for
    memory safety and their invariants (no block in two places,
    accounting matches), deductive proof (Frama-C WP) where the code
    is small enough.
  - **Networking cores**: mbuf chain operations, the TCP state
    machine and sequence arithmetic against RFC 9293, reassembly,
    and the packet-filter evaluator (npf's bytecode) for termination
    and memory safety.
  - The ranked list of what to model next is the
    [modelling plan](Models-of-kernel-protocols#modelling-plan).
  - Order: the specifications and models first (they also document),
    then code-level checking where the code is stable; a change to a
    proved component carries its proof update.  The way models are
    kept in step with the code (`tests/models`: MANIFEST, `check-sync`,
    invariants asserted in the code) is in place, with the first two
    models ([Models of kernel protocols](Models-of-kernel-protocols)).
  - **Inherited code** after aiBSD's own: instrument and model the
    code that comes from NetBSD as well -- UVM, the locking
    primitives, driver and protocol state machines -- starting with a
    sourced survey of how other kernels verify themselves.  Its locking
    side is Q2.
- **Q2 Machine-checked locking and concurrency**: the kernel's lock
  rules checked by tools at three scales -- proofs for the few
  mechanisms everything rests on, compiler checks for the bulk of the
  code, run-time checks and controlled schedules for the rest.  A full
  proof of a kernel this size is not the aim.  In stages, in order:
  1. **First.**
     - (a) The primitives are modelled, with the models' invariants as
       assertions in the code, as the [models](Models-of-kernel-protocols)
       already are for other protocols: the locks, callouts and task
       queues, and the reclamation primitives -- passive serialisation
       (pserialize) and per-CPU references (psref) -- with a
       grace-period invariant (that last part waits on reading the
       published checks of RCU-style code in full).
     - (b) Lock annotations checked by the compiler's thread-safety
       analysis: clang checks them, other compilers ignore them
       (Hutchins et al., 2014, "C/C++ Thread Safety Analysis", SCAM:
       annotations declare which lock guards which data and which locks
       a function needs, and a warning flag enforces them).  First, small
       changes to the lock headers with no run-time effect: named
       parameters in the lock prototypes, the capability attribute on
       the mutex and rwlock structure definitions, a compile-time mode
       for `rw_enter`, and an assertion call separate from the ownership
       predicate.  Then one directory at a time, opt-in, starting with
       new code, so that each function states which lock it needs held
       or must not hold.  The annotations are seeded by a small counting
       pass of the project's own -- locking legends in comments,
       `KASSERT(mutex_owned(...))`, and per field the reads and writes
       made with and without each lock held, over the compilation
       database once meta mode gives one ([F3](#phase-1--toolchain-and-graphics-in-parallel))
       -- not by an external rule miner: the published miners are
       prototypes on their own LLVM versions, report many false
       positives where code over-protects, and treat intentional
       unlocked reads as violations.  An unlocked read of a field that
       is written under a lock is made explicit
       (`atomic_load_relaxed`), not suppressed.  The few global locks
       get a declared order (`acquired_after`), which the compiler
       checks, once that is shown to hold on the tree's code; the
       annotations otherwise say which lock guards which data and which
       function expects it held, and lock order among the remaining
       locks is the run-time checker's (stage 2).
     - (c) One teardown model template for every driver class, as
       `dev/VioifDetach.tla` is for one driver: two control-path actors
       (register against deregister, initialise against reset) besides
       work in flight and the interrupt; deferred work (soft
       interrupt, callout, task) with the state machines of the
       primitive models; the extent of each critical section; a
       grace-period wait as a detach step where the driver uses one;
       and a cleanup-complete invariant beside no use after free and no
       wait that never ends.  Each instance carries three variants that
       must fail: re-entry under a held lock (the calls the instance
       makes outward listed), the interrupt-level rule (each lock and
       actor with its level), and the wrong primitive (a check and the
       action on it as two steps).  Core change 3's design (MMU
       notifiers and page pinning, [G4](#phase-4--depth)'s first step)
       is modelled on the same template.  Two threads suffice for nearly all
       reported bugs, and that is where kernel concurrency bugs
       concentrate (Gong et al., 2026, "A Comprehensive Study of
       Concurrency Bugs in the Linux Kernel", ICSE Companion: of 200
       bugs studied, nearly half are in drivers, most of those on
       control paths such as device registration and deregistration,
       and 27.5 % appear only with particular interrupts).
     - (d) The recursive lock type that imported code needs records
       each site that actually recurses, so the dependence on recursion
       is a finite list that can be removed at the source.
     - (e) **Controlled scheduling of rump tests.**  The cooperative
       fiber back end of the rump hypercall library
       (`lib/librumpuser/rumpfiber.c`) runs every kernel thread of a
       rump kernel as a fiber of one host thread, switched at a single
       decision point; there a policy replaces round robin: seeded
       random, priority-based with a few change points, and replay of a
       recorded sequence, each run's choices recorded and a failing run
       printing its seed.  Interrupt-like actors (soft interrupts, the
       clock, a device stub) are fibers schedulable against threads by
       interrupt level.  Schedule files are shared with the models, so
       that a model's counterexample can be replayed against the code.
       Depends on the fiber back end building and passing the rump
       tests in this tree, which is not yet checked.
     - (f) **Trace validation.**  The code's own runs are checked
       against its model (Cirstea, Kuppe, Loillier and Merz, 2024,
       "Validating Traces of Distributed Programs Against TLA+
       Specifications", arXiv preprint): SDT probes at the model's
       linearization points record each step's action name and the
       variables it updates, with a global sequence number taken inside
       the lock that orders that step (in the same atomic operation for
       a lock-free step), since a kernel trace comes from many CPUs.
       TLC replays the trace in a trace specification that pairs each
       action with the event it must match (`IsEvent(e) /\ Action`);
       the trace is accepted when the longest behaviour found is as long
       as the trace, and a rejection gives the longest matching prefix.
       Where one step of the code is several of the model, the probe
       logs several steps, or the trace specification composes the
       actions (`A \cdot B`), which documents the code's shortcut.
       Imprecise logs can accept wrong traces (the checker invents the
       values nobody recorded), so probes record variables, or events
       with their arguments, never names alone.  In order: the
       lock-bound callout model first (its code is in the tree and its
       tester runs in CI), then the [USB models](USB#the-models), then
       the MMU notifiers of core change 3 ([G4](#phase-4--depth)),
       written with their probes from the start.  The validation runs in
       CI and fails it on a rejection
       ([Models of kernel protocols](Models-of-kernel-protocols#keeping-a-model-true-to-the-code)).

     **Keeping the checks honest.**  The statements -- invariants and
     annotation headers -- are kept apart from the code they constrain
     and are not weakened in the change that touches that code; every
     escape hatch (analysis switched off for a function, an invariant
     disabled, an order accepted as an exception) is counted and printed
     by CI on every run; every invariant has a variant that violates
     it; a hard change gets its skeleton (definitions, statements,
     invariants) reviewed by two reviewers who did not write it; and at
     close-out the question "is it finished, and what is known to be
     wrong" is asked and answered.  Weakened statements, a hidden
     assumption and a vacuous theorem are the failures these rules
     answer (Kaashoek and Zeldovich, 2026, "Extending concurrent
     separation logic to the hardware level to verify the xv6 OS kernel
     on RISC-V with AI agents", preprint: statements and proofs in
     separate files that the provers may not change, the axioms printed
     by CI on every build, and a vacuous theorem that the checker passed
     and only a question caught).

     **A limitation of the rump route**: a rump kernel substitutes its
     own lock implementation (`sys/rump/librump/rumpkern/locks.c`, on
     host mutexes) for the kernel's `kern_mutex.c` and `kern_rwlock.c`,
     so rump tests do not run the real lock code that (a) models.  The
     proper fix is to build the real lock code in rump over a thin CPU
     and interrupt shim ([Backlog](Backlog#netbsd-core-changes), core
     change 78).
  2. **Next.**  A lock checker at run time, run in CI and on the test
     kernels, extending the kernel's own lock debugging (LOCKDEBUG): a
     lock class per initialisation site, an order matrix, read and
     write edges kept apart.  Two rules need no history and are
     reported at once: a spin mutex taken in a handler running above
     the mutex's interrupt level, and self-deadlock on a non-recursive
     lock; and per class, usage bits (held with interrupts at or below
     a level enabled; taken from a handler at that level) report the
     interrupt pair without the two having to coincide.  The checker
     emits a defined trace -- acquire requested, acquired, released,
     tried; the lock's identity, generation and class; mode; context
     and interrupt level, and level changes under a lock; threads
     created and gone; condition-variable waits and wakeups -- into
     per-CPU rings; the format is a deliverable of the stage.  The
     offline pass over such traces is a lock-graph analysis with gate
     locks, reader and writer modes and interrupt edges, reporting
     orders that could deadlock, not only ones that did.  Sound
     prediction needs the shared-memory reads and writes in the trace,
     not only lock events (Tunç et al., 2023, "Sound Dynamic Deadlock
     Prediction in Linear Time", PACMPL), so it applies only where
     accesses are logged -- in rump, or for selected fields through the
     race detector's hook -- and its candidates are confirmed by replay
     under 1(e); the pass waits on the trace format.

     **Sanitizer and schedule-perturbation kernels**, the run-time
     check for code not yet annotated:
     - A KCSAN kernel (the sampling data-race detector,
       `sys/kern/subr_csan.c`) and a KASAN kernel join the test kernels
       on the dev virtual machine, beside the kernels that run with
       `KMEM_PATTERN`.  They drive the stress testers (deferred frees
       through `pserialize_defer()`, contiguous allocation, reclaim) and
       the kernel test directories
       ([Debugging the kernel](Debugging-the-kernel) describes the
       sanitizers).  KCSAN's delay at each watched access also perturbs
       the schedule.  An amd64 GCC kernel with `options KCSAN` builds,
       boots to multi-user on a 16-CPU virtual machine and reports only
       pairs of accesses from different CPUs; CTF conversion handles
       sanitized objects.  The KASAN kernel is still to be tried.  The
       first reports are, as a class, lock-free reads written as plain
       loads: scheduler run-queue counters read from other CPUs, the
       timecounter generation.  Annotating such intended races with
       `atomic_load_relaxed()` and `atomic_store_*()` is the follow-up
       that keeps the detector's output worth reading.
     - Then **targeted watchpoints**, in place of KCSAN's every Nth
       access at random:
       (a) a profile mode, in which the sanitizer's per-access hook
       (instruction, address, size, read or write) logs each test's
       accesses, the test suites serving as the corpus of sequential
       runs (later Syzkaller, which has a NetBSD target);
       (b) writes and reads of overlapping addresses paired across
       tests, the pairs clustered by instruction pair and the rarest
       clusters taken first;
       (c) the two tests of a pair run concurrently, with the
       watchpoint delay armed exactly at the pair's two instructions.
       Clustering by instruction pair, rarest first, found the most
       bugs per unit of test time, and 4 of the 14 bugs it found were
       not data races (Gong, Altınbüken, Fonseca and Maniatis, SOSP
       2021, "Snowboard: Finding Kernel Concurrency Bugs through
       Systematic Inter-thread Communication Analysis").
     - Then schedule perturbation inside the kernel in the style of PCT,
       as a diagnostic option: random priorities per thread, and yield
       or delay points at lock acquire and release and at memory
       barriers, seeded and logged so that a failing schedule replays
       (Burckhardt et al., ASPLOS 2010, "A Randomized Scheduler with
       Probabilistic Guarantees of Finding Bugs").  It is 1(e)'s policy
       for the real kernel, where 1(e) controls a rump kernel's fibers.
  3. **Later.**
     - Schedule exploration at the hypervisor level (choosing which
       virtual CPU runs each step, from a snapshot, with the kernel
       unmodified), last, only if the sanitizer kernels, targeted
       watchpoints and perturbation of stage 2 stop finding bugs (Fonseca et al., OSDI 2014, "SKI:
       Exposing Kernel Concurrency Bugs through Systematic Schedule
       Exploration").
     - A weak-memory model-checking harness for the real C code, used
       only where there is an unlocked read or state guarded by
       different locks at different times (the models assume one
       global order of operations; fully locked code stays with them),
       with GenMC as the checker (Kokologiannakis and Vafeiadis, 2021,
       "GenMC: A Model Checker for Weak Memory Models", CAV: a stateless
       checker for bounded clients of synchronisation primitives under
       pluggable axiomatic memory models) and Dartagnan as a cross-check.
       Both are host tools outside the build, as TLC is; GenMC does not
       yet support the tree's LLVM and needs a host LLVM it supports.
       Its first deliverable is a mapping of the kernel's atomic and
       barrier operations (`atomic_ops(3)`, `membar_ops(3)`) to C11
       orderings, kept in the tree: it states what each port's assembly
       must implement.
     - Memory-barrier litmus tests per port, since proofs and model
       checkers alike assume that layer: diy7 to generate them, litmus7
       to run them, herd7 as the oracle, subject to litmus7's
       requirements on the target.
     - The precedent for all three is Gwynne et al., 2026, "brg-pk: A
       Practical Verified High-Throughput Kernel Lock for OpenBSD", ACM
       SIGOPS Annual Technical Conference: mutual exclusion proved for
       an abstraction of a spinning kernel mutex, the C code
       model-checked for small thread counts, and the barrier placement
       argued by hand for three architectures.
     - Theorem-prover proofs of the task queue, the recursive mutex or
       the callout bound to a lock are a deferred option, with its cost
       stated: an algorithm-level proof of one concurrent component
       took about two person-months by hand (Carbonneaux et al., 2022,
       "Applying Formal Verification to Microkernel IPC at Meta", CPP),
       and days to weeks with agents once people have designed the
       invariant (Kaashoek and Zeldovich); a code-level proof needs an
       instruction-set-level framework such as theirs, which is for
       RISC-V only.

  Open: the controlled schedules' effort (1(e)), the trace-based pass
  and the sanitizer and perturbation kernels (stage 2), and all of
  stage 3's tools.  Depends on: LLVM in the tree (T1) for the
  thread-safety analysis, but not for the weak-memory checker (host
  tools); meta mode's compilation database (F3) for the counting pass;
  the high-resolution timers
  ([K9](#phase-1--toolchain-and-graphics-in-parallel)), which change
  the callouts stage 1 models.  The core services for imported
  network code -- task queues, callouts bound to a lock, the recursive
  mutex -- are in the tree with their first models (`Taskqueue`,
  `CalloutLock`, `Recmutex`;
  [Execution contexts and deferred work](Execution-contexts-and-deferred-work#task-queues-and-how-they-differ-from-workqueues)),
  and the check for sleeping with a mutex held that callouts need is
  stage 2's first rule ([Backlog](Backlog#netbsd-core-changes), core
  change 79).
- **A1 Apple Silicon** (evbarm): m1n1 as a separate boot stage (MIT up
  to 1.9.9, GPL since 2.0, which as a separate program does not touch
  the system's licensing), platform drivers from OpenBSD's (ISC), the
  GPU from Asahi's Rust DRM driver behind `MKDRM_GPL`, which brings
  kernel Rust support (opt-in, `MKRUST`, amd64 and aarch64 only); HWASan
  uses the CPUs' top-byte-ignore.

### Raspberry Pi track (evbarm)

The Pi 4 and Pi 400 (BCM2711) first.  The Zero 2 W and the Compute
Module 4 share most of this work with the Pi 4; the Pi 5 (BCM2712)
follows with R8.  Each item names the roadmap items it shares
groundwork with.

- **R1 A flash-and-boot image**: one image written to an SD card or
  USB drive that boots as it is.  The VideoCore firmware and
  `config.txt` on the boot partition (from F4's firmware sources);
  the root file system grown to the medium on first boot (NetBSD's
  `rc.d/resize_root`); Wi-Fi and ssh settings read on first boot from
  a file on the boot partition.  SD cards and USB disks on these boards
  reset in normal use, and a diskless board whose server restarts is
  the same case: the first slice of K16 (hold and replay on one path,
  and the resident set) comes early here.  Builds on NetBSD's embedded image
  tooling (`distrib/utils/embedded/conf/rpi.conf`).
- **R2 Device-tree overlays at boot**, for HATs: overlays named in
  `config.txt` or in efiboot's `dtoverlay` command
  (`sys/stand/efiboot/overlay.c`) applied before the kernel starts,
  the overlay a HAT's ID EEPROM names, and overlays for common HATs in
  the image; drivers then attach to what an overlay adds.
- **R3 GPIO, I2C, SPI and PWM from user space**: gpio(4), iic(4),
  spi(4) and the PWM drivers underneath, NetBSD's interfaces; on top, a
  library compatible with libgpiod for programs written against it,
  the same layering as elsewhere in the system (NetBSD's interfaces
  underneath, a Linux-compatible API where software expects one).
  Needs the firmware's GPIO expander (rpifwgpio) as a gpio(4) device,
  which P1's radio control needs too ([Backlog](Backlog#drivers)).
- **R4 V3D**: the kernel driver (`v3ddrm`, ported; its super pages
  wait for K14's contiguous allocation, [Backlog](Backlog#drivers))
  with Mesa's v3d (GL) and v3dv (Vulkan) in G1's Mesa 26, and G5's
  real-hardware testing for Arm GPUs.  In place: vc4 drives the
  display, its buffers coming through K14's waiting contiguous path;
  per-size statistics of contiguous requests (`vm.contig.stats`);
  `v3ddrm` attaches, detaches and attaches again on the Raspberry Pi
  4/400 (the firmware glue opens the 3D core's bus bridge:
  [Firmware](Firmware#firmware-as-a-service-the-raspberry-pis-videocore)).
  Mesa's aarch64 build has v3d, vc4 and kmsro, which pairs the
  display device with the 3D core
  ([Plan-Mesa-26](Plan-Mesa-26#a-display-device-and-a-separate-3d-core)):
  both nodes give the hardware renderer, and an EGL/GBM program
  renders on v3d and flips on vc4 at the display's refresh rate
  without X.  X runs with glamor on the paired devices, with DRI2,
  DRI3 and direct GLX synchronised to the refresh
  ([Console and display](Console-and-display#x-on-the-console)).
  Next: input and a session on that board.  Real power-down of
  the 3D core is on the [Backlog](Backlog#drivers).
- **R5 Audio**: HDMI audio through vc4's HDMI block, on M2's bridge to
  audio(4) ([core change 7](Backlog#netbsd-core-changes)), in place
  of the firmware's audio path; the analogue headphone output on
  boards that have one.
- **R6 Wi-Fi under load beside Bluetooth**: bwfm(4) on SDIO carrying
  sustained traffic while Bluetooth runs on the other half of the
  same combo chip (shared antenna and coexistence), with the SDIO
  receive sequence errors on the [Backlog](Backlog#wireless-audio-and-bluetooth)
  resolved.  Shares the chip's power lines with P1's radio control and
  M3's H5 transport, and its firmware with N4.
- **R7 Camera**: a driver for the CSI-2 receiver (unicam), the camera
  sensors' drivers on iic(4), and libcamera on them.  libcamera's
  Linux backend speaks V4L2 and the media controller, which video(4)
  does not offer: either an interface libcamera can use or a libcamera
  backend for video(4).  Frame buffers come from K14 (f).
- **R8 Pi 5**: drivers for the RP1 I/O controller behind PCIe (its
  GPIO, UART, I2C, SPI, PWM, Ethernet and USB blocks, and the camera
  and display interfaces), on the BCM2712's PCIe controller; V3D on
  the BCM2712 through R4's driver.
- **R9 A measured comparison**: A2DP playback on one board under
  aiBSD and under the vendor's Linux distribution, an hour or more
  each, with Wi-Fi traffic running, counting audio gaps and controller
  restarts on both.  It records the comparison and claims nothing
  beyond it.  Uses M3's transport work and R6.

## Open questions

- Which session tracker (a logind-like service, or something
  NetBSD-native).  Seats come from a native `libseat` backend on the
  console work, with no logind
  ([plan, item 13](Plan-files-mmap-memory-and-attach#console-and-display-roadmap);
  [input and seats](Plan-input-and-seats#design)).
- Whether D-Bus and the Wayland stack live in base or in pkgsrc, and
  likewise for Flang, MLIR and GCC's other front ends.
- Which optional parts of C23 come in, and when: decimal floating
  point and the functions on the interchange and extended floating
  types stay out for now
  ([T2](Plan-Toolchain-and-C-library#open-questions)); Annex K is
  deferred past T2 ([Backlog](Backlog#netbsd-core-changes), core
  change 117).
- How far to follow upstream LLVM and GCC: each point release of the
  current series is followed (LLVM 23.x); open is when to move to the
  next major (on its first release, or on its first point release),
  and the same for GCC 16.x.
- Whether the scheduler needs a fairness-based policy (EEVDF, from
  the published algorithm) beside 4BSD: decided by the K1 baseline of
  latency under load and missed frames, measured against Linux on the
  same machines; prototyped in the run-queue simulator meanwhile
  ([plan](Plan-CPU-power-and-scheduling#design)).
