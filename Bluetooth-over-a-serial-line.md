# Bluetooth over a serial line: from the UART to A2DP

*Part III of the [system development guide](Home).*

A Bluetooth controller wired to a UART, as on many ARM boards, is
reached through a stack of layers, each with its own rules about
bytes, buffers and time.  From the bottom:

| Layer | Code | Unit it deals in |
|---|---|---|
| UART | plcom(4) (`sys/arch/evbarm/dev/plcom.c`) | bytes, in hardware FIFOs |
| Power for the chip | `sys/dev/fdt/fdt_serdev.c` | the tty's first open and last close |
| Transport | btuart(4) (H4) or `bthfive` (H5, three-wire) as a tty line discipline | HCI packets in a byte stream |
| HCI and L2CAP | netbt (`sys/netbt/`) | ACL packets against the controller's buffers |
| Socket | `sys/kern/uipc_socket2.c` | mbufs charged against a send buffer |
| Profile | bta2dpd(8) | audio packets on a clock |

btattach(8) opens the tty, loads the controller's patch file
([Firmware](Firmware#bluetooth-patch-files-btattach-and-broadcom-uart-controllers)),
sets the line speed and pushes the line discipline, which attaches a
Bluetooth unit (`btuartN` or `bthfiveN`) to netbt.

## The PL011 UART

**Reading the data register takes a byte.**  The PL011's data register
(`DR`) is two registers at one address: a write puts a byte into the
transmit FIFO, a read takes one out of the receive FIFO.  So a write to
`DR` must never be a read-modify-write.  Where the bus allows only
32-bit accesses (`PLC_FLAG_32BIT_ACCESS`, which the FDT attachment
sets), the driver's byte write (`pwrite1`) merges a byte into its word
by reading the word first; for `DR` that read pops a received byte and
throws it away, with no overrun or framing error to show for it.  The
transmit path therefore stores to `DR` directly with a single 32-bit
write.  The loss shows only while both directions are busy at once,
as during a stream, and never in request-and-answer traffic.

**One read returns the byte and its errors.**  On the receive side a
32-bit read of `DR` returns the byte in bits 0–7 and its overrun,
break, parity and framing bits above it; reading `RSR` afterwards
would describe the next byte, not this one.

**Interrupts by FIFO level.**  `IFLS` sets the levels at which the
receive and transmit interrupts fire.
- The transmit interrupt fires when the FIFO's level *falls through*
  its trigger, not while it stays below.  A burst that leaves the FIFO
  at or under the trigger is never followed by an interrupt, so the
  driver fills the FIFO until it is full or the data runs out, and
  finishes the transfer itself when all of it fit.
- The receive trigger depends on flow control.  Without RTS/CTS nothing
  holds the sender back, so the interrupt must come while the FIFO
  still has room (at 3 Mbaud an eighth of the 32-byte FIFO arrives in
  about 27 µs): one eighth.  With RTS/CTS the hardware drops RTS at the
  trigger level, so a low one would stop the sender constantly: one
  half.
- A receive or receive-timeout interrupt that finds the FIFO empty is
  stale (its bytes were read in an earlier pass) and is cleared through
  `ICR`.  Disabling and re-enabling the UART to clear it would drop
  whatever arrives meanwhile, with no overrun reported.

**Changing the line waits for the FIFO.**  A transfer counts as done
once its last byte is in the FIFO, so before new line settings are
loaded the driver waits for the transmit FIFO to empty and the
shifter to go idle (bounded at 100 ms).

**Flow control bits in `CR`.**  `RTS` (bit 11) drives the RTS output
by software; `RTSEn` (bit 14) lets the receive FIFO drive RTS by
itself, deasserting it at the receive trigger level; `CTSEn` (bit 15)
makes the transmitter wait while CTS is deasserted.  `plcomparam()`
maps `CRTSCTS` to `RTSEn | CTSEn`; without it both are clear and RTS
stays asserted, so a peer that does expect flow control still sends.

## Chips behind a serial port, and their power

The device tree describes a chip wired to a UART as a child node of the
UART, with the lines, clocks and supplies that power it.  Nothing
attaches to that node: the program that speaks the chip's protocol
opens the tty.  So the UART's driver powers the chip for as long as its
tty is open (`fdt_serdev_init()` at attach, `fdt_serdev_power()` from
plcom's `sc_power` hook):

- **On the first open** the chip is power-cycled: everything off for
  10 ms, then supplies, clocks, the power line, the wake line, reset
  released, a pause for the chip to sample its straps.  **On the last
  close** it is powered off.  A hung chip therefore comes back as new
  when its program closes the tty and opens it again, without a
  reboot.
- **Line names differ by binding family**, and the first one present
  is used: power `shutdown-gpios` (Broadcom), `enable-gpios` (Realtek,
  Qualcomm, Marvell, TI) or `powerdown-gpios`; wake
  `device-wakeup-gpios` (Broadcom) or `device-wake-gpios` (Realtek,
  NXP); `reset-gpios`; supplies `vbat-supply`, `vddio-supply`,
  `vcc-supply`, `vddxo-supply`.
- **Lines are acquired at the first power-up, not at attach**: their
  providers may attach later than the UART, as a GPIO expander reached
  through firmware does (on BCM2711 boards, the expander behind the
  VideoCore mailbox, `sys/arch/evbarm/rpi/rpi_fw.c`).  A line the
  device tree names but no provider serves yet fails the open, and the
  next open tries again.
- **RTS stays deasserted while the power comes up.**  Broadcom
  controllers sample their CTS input (the host's RTS) at power-up;
  asserted, they start in autobaud mode and answer nothing but reset
  and firmware download.
- **Readiness from CTS.**  After the pause RTS is asserted, and a
  controller that drives its RTS (the host's CTS) asserts it when it
  is ready for commands.  The driver polls CTS every 2 ms, up to a
  second, instead of waiting a fixed time, and reports how long it
  took.

## H4: btuart

H4 frames nothing: each packet is a type byte, a header with a length,
and the payload.  A byte lost on the wire makes the parser read the
next packet's bytes as part of the current one.

- **Receive.**  btuart checks each header against what a controller
  may send (handle range, packet-boundary flags, lengths that fit the
  event code or the ACL size); on a bad one it drops the packet and
  hunts byte by byte for the next plausible header, looking through
  the dropped bytes again first.
- **Transmit.**  `btuartstart()` copies the current packet into the
  tty's output queue byte by byte.  When the queue fills in the middle
  of a packet, the bytes already queued are trimmed from the **head of
  the mbuf chain** (`m_adj(sc->sc_txp, count)`), because the next call
  starts again from the chain's head; trimming only the current mbuf
  would send the earlier mbufs of the packet a second time.

H4 has no checksum and no retransmission, so on a link that can lose
bytes it relies on RTS/CTS and on netbt's recovery from lost buffer
credits (below).

## H5: bthfive

H5, the three-wire transport, adds SLIP framing, sequence numbers,
acknowledgements, retransmission and an optional CRC.

**Link establishment** runs before anything else.  Each side sends
SYNC until it gets SYNC RESPONSE (state *shy*), then CONFIG until it
gets CONFIG RESPONSE (*curious*), and is then *active* (*garrulous*).
CONFIG carries a configuration field: the sliding-window size (bits
0–2) and the out-of-frame flow-control bit (bit 3).  The window used
for sending is the smaller of the window offered (7) and the peer's;
packets beyond the peer's window are dropped unacknowledged and come
back only as retransmissions.  Late duplicates of the handshake after
the link is up are harmless and ignored.

**The window counts reliable packets.**  At most 7 HCI commands and
ACL packets are in flight unacknowledged.  While the window is full,
reliable packets **stay queued** in the line discipline.  Dequeuing one
and then dropping it in the sequencing layer would be worse than a
delay: netbt has already charged it against the controller's ACL
buffers, and since the controller never sees it, the credit never
comes back.  An incoming acknowledgement opens the window and restarts
transmission.  Every received reliable packet is acknowledged at
once, so the peer's window never waits for its retransmission timer;
received acknowledgements free sent packets but do not move the
sender's own sequence number, which advances on transmit only.  One
frame goes out at a time: the next is taken only when the current one
has fully left.

**Retransmission.**  When the timer (250 ms) expires with packets
unacknowledged, all of them are sent again; after 20 expiries in a row
the link is reset and link establishment starts over.  A controller
that has hung never answers SYNC, so for it the restart changes
nothing: only power-cycling the chip helps, which reopening the tty
does (above).  Counters under `hw.bthfiveN` (`rx_bad`, `rx_out_of_seq`,
`tx_timeouts`, `txwin`) show the link's quality.

**H5 does not protect the chip's receive FIFO.**  H5 usually runs
without RTS/CTS.  Its window counts packets, not bytes: seven ACL
packets of up to a kilobyte each can arrive back to back faster than
a controller drains its UART, and nothing in H5 stops them.

## HCI flow control in netbt

The controller has a fixed number of ACL buffers, reported at
initialization (`hci_max_acl_pkts`); `hci_num_acl_pkts` counts those
free.  The host may send an ACL packet only while one is free, and the
controller returns buffers with the **Number Of Completed Packets**
event: for each connection handle, how many packets have left.

- An L2CAP PDU is sent as one or more ACL fragments.  Each PDU on a
  link's queue keeps the fragments still to send (`lp_data`) and the
  number sent but not yet completed (`lp_pending`).
  `hci_acl_complete()` walks the link's PDUs in queue order and
  subtracts completions from `lp_pending`; a PDU whose fragments are all
  sent and completed is done, and its channel may send more.
- Fragments go out in queue order, so only the first PDU can have
  fragments in the controller while later ones wait.  A completion
  count larger than what is pending is therefore damage (an event
  garbled on the way), not data: `hci_acl_complete()` stops there and
  returns how many completions matched, and only that many buffers are
  returned to the pool.  One link's completions are never charged to
  another, and the free count is capped at the controller's maximum.
- **Lost credits.**  On a transport that can lose bytes, a Number Of
  Completed Packets event can be lost, and the buffers it returned are
  gone for as long as the link lives.  When the buffers run out with
  data waiting, netbt waits for their return eight times as long as
  the longest recent wait took (between 2 and 20 seconds); past that,
  it disconnects the links holding buffers, and closing a link returns
  its buffers (`hci_txstall_*` in `hci_unit.c`).

## Socket buffers and small packets

A socket's send buffer is limited twice (`sbspace()`): by the bytes it
holds (`sb_cc` against `sb_hiwat`, the size reserved with `SO_SNDBUF`)
and by the storage those bytes occupy (`sb_mbcnt` against `sb_mbmax`,
twice the reserved size, capped at `sb_max`).  `sballoc()` charges each
mbuf `MSIZE` plus, if it has one, its whole cluster (`MCLBYTES`),
whatever the payload.  A media packet of about 500 bytes in a cluster
therefore costs about 2.3 KB of storage, and a default L2CAP send
buffer of 4 KB holds about three of them: any backlog at the
controller then blocks the writer.  To hold *N* packets, reserve
*N* × (payload + `MCLBYTES`).  The reservation may not exceed
`kern.sbmax` (scaled down for mbuf overhead); `setsockopt()` fails with
`ENOBUFS` above it.

## A2DP from bta2dpd

bta2dpd(8) is an A2DP source (or sink): it negotiates the stream over
AVDTP's signalling channel, encodes SBC, and sends RTP packets over a
second L2CAP channel.

**AVDTP messages** are commands, accepts, rejects and general rejects.
- A response (accept or reject) is never answered, not even an
  unexpected one.
- A command whose signal identifier is unknown gets a **General
  Reject** (two bytes: header and signal); a known but unsupported one
  gets a **Reject** with an error code (`NOT_SUPPORTED_COMMAND`).
- The transport channel for the media is set up **once**, after Open
  and Start.  Commands that arrive while streaming, Delay Report most
  often, must not set it up again: a sink expects one media channel
  per stream.

**Delay Report** (AVDTP 1.3) gives the sink's playback delay in units
of 1/10 ms; a sink sends it whenever the delay changes, and a source
accepts it.  bta2dpd uses it twice: the send buffer is sized to hold
that much audio (*N* = delay / packet duration + 1, each charged as
above), because a stall longer than the sink's buffer is heard anyway;
and at the end of the input it waits until the queued audio and the
sink's delay have played before closing, since closing earlier cuts
off the end.  Until a sink reports, 500 ms stands in.

**Pacing on an absolute clock.**  Each packet is due when the audio
before it has played, less a lead of 60 ms for scheduling delays;
bta2dpd sleeps until then with `clock_nanosleep(CLOCK_MONOTONIC,
TIMER_ABSTIME)`, so errors do not accumulate as relative sleeps would.
Sending faster only fills the controller's and the sink's buffers.
After a stall of more than 250 ms the clock restarts instead of
catching up in a burst.  A full socket means waiting for space, not
dropping: a dropped packet is a gap.  RTP timestamps count samples.

**Reading ahead.**  A reader thread fills a ring buffer from the input
files and the sender only copies out of it, so a slow read (a disk, a
network file system) never holds up the clock.  The ring starts at
about a second of CD audio and doubles each time the sender finds it
empty before the end of the input, so it grows to cover the longest
stall the input shows (`readahead.c`).

## Pairing

netbt does not enable Secure Simple Pairing, so a connection to a
device with no stored link key falls back to legacy PIN pairing: the
controller asks for a link key, bthcid(8) answers that it has none,
and the controller asks for a PIN.  bthcid answers from its PIN cache,
which btpin(1) fills: an entry is used once, removed when used, and
expires after a timeout.  The link key that results is stored in
`/var/db/bthcid.keys`, a property list keyed by the local address and
then the remote one, and answers the next link key request for that
pair.  The way to Secure Simple Pairing is in the
[host-stack plan](Plan-Bluetooth-host-stack).

## Open points

Recovery from a dead controller, flow control in H5 mode, AVRCP, and
Delay Reporting in Set Configuration are on the
[Backlog](Backlog#wireless-audio-and-bluetooth).

## Source pointers

`sys/arch/evbarm/dev/plcom.c` (`pwrite1`, `plcomparam`,
`plcom_pl011_txfill`, `plcomintr`), `plcomreg.h` (`PL011_CR_*`,
`PL011_IFLS_*`); `sys/arch/arm/fdt/plcom_fdt.c` (RTS and CTS for the
power-up), `sys/dev/fdt/fdt_serdev.c`; `sys/dev/bluetooth/btuart.c`,
`bth5.c`, `bth5.h`; `sys/netbt/hci_link.c` (`hci_acl_start`,
`hci_acl_complete`), `hci_event.c` (`hci_event_num_compl_pkts`),
`hci_unit.c` (`hci_txstall_*`); `sys/sys/socketvar.h` (`sbspace`,
`sballoc`), `sys/kern/uipc_socket2.c` (`sbreserve`, `sb_max_set`);
`usr.sbin/bta2dpd/bta2dpd/` (`bta2dpd.c`, `avdtp.c`, `sbc_encode.c`,
`readahead.c`); `usr.sbin/bthcid/` (`client.c`, `config.c`);
`usr.sbin/btattach/`.
