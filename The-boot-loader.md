# The boot loader: libsa, network boot, and the UEFI console

*Part III of the [system development guide](Home).*

Before the kernel runs, a boot loader finds it, reads it into memory
and starts it.  On x86 that is `efiboot` (UEFI) or `biosboot` (BIOS),
both built on **libsa**, NetBSD's stand-alone library: a small C
library, file systems, network protocols and a loader for ELF images,
with no kernel underneath.  This chapter explains the parts of libsa
and efiboot that decide whether a boot is fast and reliable, above all
over the network, where the loader must cope with lost packets, slow
firmware and interfaces it shares with the firmware.  What the loader
hands to the kernel is in
[Booting and kernel modules](Booting-and-kernel-modules#from-the-boot-loader-to-the-kernel).

## libsa in one page

- **I/O is polled.**  There are no interrupts and no threads: a read
  sends a request, then polls the device until the reply arrives or a
  timeout passes.  Everything that waits is a loop around a clock.
- **Files** are opened through a table of file systems (`ufs`, `nfs`,
  `tftp`, `cd9660`, ...) on a device (`disk`, `net`).  `cread.c` sits
  between: if a file is gzip-compressed, reads return decompressed
  data, so a compressed kernel loads like a plain one.
- **The network stack** is just enough for booting: ARP, IPv4, UDP,
  BOOTP/DHCP, RPC, NFS and TFTP.  `struct iodesc` (`iodesc.h`) is one
  conversation (addresses, the interface, transaction ID), and
  `sendrecv()` (`net.c`) is its only way to talk: send a request,
  receive until the receive function accepts a reply, send again after
  a timeout.
- **The machine-dependent part** supplies the console, the clock
  (`getsecs()`, and `getmsecs()` where there is a millisecond clock),
  the disk and network drivers.  On UEFI these are wrappers around the
  firmware's protocols.

## Network boot that adapts to the path

A boot over NFS reads a kernel of tens of megabytes as thousands of
request/reply pairs.  Two fixed numbers decide how long that takes: how
long to wait for a lost reply, and how much to ask for at once.  Fixed
values are wrong somewhere.  A timeout long enough for a slow WAN wastes
seconds per lost frame on a LAN; one short enough for a LAN floods a
slow link with duplicates.  A large read saves round trips but arrives
as several frames back to back, which some interfaces drop.  libsa
therefore measures the path and derives both numbers from what it sees,
as TCP does ([adapt to measurements](Roadmap#principles)).

### Retransmission timeout: RFC 6298

With `LIBSA_NET_MSEC` (efiboot sets it; it needs `getmsecs()`),
`sendrecv()` works in milliseconds and keeps, per `iodesc`, the
smoothed round-trip time and its mean deviation, as TCP's
retransmission timer does (RFC 6298):

- each measured round trip *R* updates `srtt += (R − srtt) / 8` and
  `rttvar += (|R − srtt| − rttvar) / 4`, kept scaled (`rtt_srtt` × 8,
  `rtt_var` × 4) so integer arithmetic loses nothing;
- the timeout is `srtt + 4 × rttvar`, at least 20 ms and at most half
  the overall limit; before any round trip has been measured, 100 ms;
- each resend doubles the timeout (exponential back-off) until the
  overall limit, when the call fails with `ETIMEDOUT`.

**Karn's rule**: a reply to a request that was sent more than once
gives no sample, because it cannot be known which copy it answers; a
sample from it could be far too short (an answer to the first copy
timed from the second) and drive the timeout below the real round
trip.  Only requests answered on the first send are measured.

On a LAN this makes a lost reply cost tens of milliseconds instead of
seconds.  Without `LIBSA_NET_MSEC`, `sendrecv()` keeps its fixed
second-granularity timeouts.

### Read size: additive increase, multiplicative decrease

`nfs_readdata()` (`nfs.c`) chooses each read's size between 1 KB and
`NFSREAD_SIZE` (1 KB by default, as the reply buffer is on the stack;
efiboot sets 8 KB).  It starts at the minimum, grows by 1 KB after 8
reads in a row that needed no resend, and halves after a read that
did.  This is the congestion-control pattern TCP uses for its window
(AIMD): probe upward slowly, back off fast.  The size settles near the
largest one the path delivers reliably: the maximum on a good link, a
small size on an interface that loses bursts.

### IP reassembly

An NFS read larger than the link's MTU comes back as one UDP datagram
split into IP fragments.  `readip()` (`ip.c`) puts them back together:
one datagram at a time (the protocols here have one request
outstanding), up to 16.5 KB of payload.  Fragment offsets count 8-byte
units, so each fragment is copied to its offset in the caller's buffer
and marked in a bitmap of 8-byte units; the datagram is complete when
the last fragment (no "more fragments" flag) has given the total length
and every unit below it is marked.  Fragments may arrive in any order
or twice.  Unfragmented datagrams and ARP pass
straight through.  Without reassembly, a read size above the MTU could
never succeed.

## Reading a compressed kernel without rereading it

A gzip stream can only be decoded forward.  `cread`'s `lseek()`
forward decodes and discards; backward it has nowhere to go but the
start of the file, decoding everything again up to the new position.
Over the network that means reading the file again.

The ELF loader (`loadfile_elf32.c`) seeks: it reads the program
headers and segments in order, then, to load the symbol table, goes to
the section headers at the end of the file and back to the sections it
needs.  Two measures keep that from multiplying the reads:

- **A history ring.**  `cread` keeps the last 8 KB it returned (1 KB
  with `SAVE_MEMORY`); a backward seek into them is served from the
  ring, so short steps back cost nothing.  Longer ones still rewind.
- **Read once, use twice.**  The loader reads the section-name string
  table (`.shstrtab`) once into a local copy, uses it to find the
  symbol sections, and copies it into place from there, rather than
  seeking back to read it a second time.

A compressed kernel with symbols is then read twice (the image, then
the symbol pass) instead of four times.  `cread` also reads 8 KB of
compressed input at a time, so the network read size has room to grow.

## efiboot and the firmware's network stack

On UEFI the loader does not drive the network card: it uses the
firmware's **Simple Network Protocol** (SNP), a raw frame interface the
firmware's network driver provides.  The firmware runs its own network
stack on top of SNP (the Managed Network Protocol, MNP, and above it
IP, UDP, PXE), the stack that loaded efiboot itself.

**Sharing the interface.**  A UEFI protocol can be opened exclusively,
which makes the firmware disconnect every other user of the device,
its own network stack included.  Firmware handles that badly: some
take long, some reinstall the protocol (freeing the instance the loader
holds), some reset the machine.  efiboot opens SNP shared instead.

**Keeping the firmware's poll away.**  Shared, the firmware's MNP keeps
polling the interface from a timer event and consumes whatever it
receives, including replies meant for the loader, each loss costing a
timeout.  UEFI has no threads, but it has **task priority levels**
(TPL): an event's notification function runs only while the current
TPL is below the event's.  From sending a request until it has the
reply, efiboot raises the TPL to `TPL_CALLBACK` (`RaiseTPL`), where
MNP's poll cannot run; timer events and the keyboard, at
`TPL_NOTIFY`, still do.  It restores the TPL when the reply is in or
the wait ends.

**Timeouts as timer events.**  A wait arms one `EVT_TIMER` event
(`CreateEvent` once, `SetTimer` relative, in 100 ns units) and then
only checks it (`CheckEvent`) between polls of the interface, which
costs less than reading a clock each time.

**A millisecond clock.**  The UEFI real-time clock counts seconds and
is slow to read.  `getsecs()` (`efigetsecs.c`) reads it once and counts
on with the CPU's timestamp counter, whose rate it measures once
against the firmware's `Stall()` (20 ms); `getmsecs()` derives
milliseconds from the same count.  That clock is what lets libsa use
`LIBSA_NET_MSEC`.

**The network interface for the kernel.**  efiboot reports to the
kernel which interface it booted from, by its PCI location
(`btinfo_netif`), so the kernel can mount its root over the same one.

## The UEFI text console

efiboot writes through the firmware's text output protocol
(`SimpleTextOutput`), which on PCs is usually EDK2's graphics console
drawing into the GOP framebuffer.

- **Backspace.**  libsa assumes a backspace only moves the cursor
  back.  EDK2's console also erases the character there.  So efiboot
  turns a backspace into `SetCursorPosition()` to the previous column
  (`eficons.c`).  Serial consoles are not affected.
- **The spinner** (`twiddle()`, `twiddle.c`) draws one of `|/-\` and a
  backspace each time it steps; the loader calls it once per read.
  With a millisecond clock it steps at most every 100 ms, however
  often it is called, and touches the console only then: a firmware
  console write is not free, and with small reads a step per call
  meant thousands per second.  It still steps only when called, so it
  stands still while no read completes: a stall is visible.
- **Accent colour.**  The boot.cfg `accent` key (`boot.cfg(5)`) colours
  the flag of the welcome banner and the spinner.  The firmware offers
  16 text colours, and even those differ (its "brown" is orange-brown
  in the VGA palette, olive in EDK2's).  An accent given as an RGB value
  is drawn in brown and then repainted: efiboot reads the character
  cell back from the framebuffer through GOP `Blt`, replaces the pixels
  of the firmware's brown (learned from the first such cell) with the
  accent, and writes the cell back.  The cell geometry is EDK2's (8×19
  glyphs, the text area centred); if the learned colour is a grey, the
  cells are not where assumed and the firmware's colour stays.  On a
  serial console the accent is an ANSI 24-bit colour sequence.

## Try it

- Boot over the network and watch the spinner: steady steps mean
  replies are arriving; a pause is a wait for a lost one.
- `boot.cfg`: `accent=4aa3df`, `accent=lightcyan`, `accent=off`.

## Source pointers

`sys/lib/libsa/`: `net.c` (`sendrecv`, `net_rto`, `net_rtt_sample`),
`net.h`, `iodesc.h` (`rtt_srtt`, `rtt_var`, `resends`), `ip.c`
(`readip`, reassembly), `nfs.c` (`nfs_readdata`, `nfs_rsize_adapt`),
`cread.c` (history ring), `loadfile_elf32.c`, `twiddle.c`;
`sys/arch/i386/stand/efiboot/`: `efinet.c` (SNP, TPL, timer events),
`efigetsecs.c` (`getsecs`, `getmsecs`), `eficons.c`,
`Makefile.efiboot` (`LIBSA_NET_MSEC`, `NFSREAD_SIZE`);
`share/man/man5/boot.cfg.5`.  RFC 6298 (TCP's retransmission timer);
the UEFI specification (TPLs, `EFI_SIMPLE_NETWORK_PROTOCOL`,
`OpenProtocol` attributes).
