*Part B6, chapter 7 (The kernel: networking) · previous: [Wi-Fi and net80211](Wi-Fi-and-net80211) · [contents](Home) · next: [npf, the packet filter](npf-the-packet-filter)*

# Bluetooth over a serial line: from the UART to A2DP

A Bluetooth controller wired to a UART, as on many ARM boards, is
reached through a stack of layers, each with its own rules about
bytes, buffers and time.  From the bottom:

| Layer | Code | Unit it deals in |
|---|---|---|
| UART | plcom(4) (`sys/arch/evbarm/dev/plcom.c`), com(4) (`sys/dev/ic/com.c`) | bytes, in hardware FIFOs |
| Power for the chip | `sys/dev/fdt/fdt_serdev.c` | the tty's first open and last close |
| Transport | btuart(4) (H4) or `bthfive` (H5, three-wire) as a tty line discipline | HCI packets in a byte stream |
| HCI and L2CAP | netbt (`sys/netbt/`) | ACL packets against the controller's buffers |
| Socket | `sys/kern/uipc_socket2.c` | mbufs charged against a send buffer |
| Profile | bta2dpd(8) | audio packets on a clock |
| Supervision | netbt's watchdogs, the transports' dead hook, btattach(8), devpubd(8) | a controller that stopped, restarted and configured again |

btattach(8) opens the tty, loads the controller's patch file
([Firmware](Firmware#bluetooth-patch-files-btattach-and-broadcom-uart-controllers)),
sets the line speed and pushes the line discipline, which attaches a
Bluetooth unit (`btuartN` or `bthfiveN`) to netbt.  It then stays,
holding the line, and restarts the controller when the kernel declares
it stopped ([below](#when-the-controller-stops)).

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

## com(4): output through the line discipline

A tty driver's transmit-done path must restart output through the line
discipline's `l_start`, not through its own start routine.  For the
ordinary tty discipline the two are the same (its `l_start` only calls
the driver's `t_oproc`), but the Bluetooth transports, SLIP and PPP
feed their next frame from `l_start`; a driver that calls its start
routine directly leaves their output stalled until something else
writes.  com(4)'s `com_txsoft` therefore calls `l_start` for every
discipline but the tty one.  Ports run from a workqueue
(`COM_HW_SOFTIRQ`) are the exception: their output routine expects the
tty lock, which is not held there, so they keep calling `comstart()`.

## Chips behind a serial port, and their power

The device tree describes a chip wired to a UART (a Bluetooth
controller, most often) as a child node of the UART, with the lines,
clocks and supplies that power it.  Nothing attaches to that node: the
program that speaks the chip's protocol opens the tty.  So the UART's
driver powers the chip for as long as its tty is open.
`fdt_serdev_init()` finds the child at the UART's attach, and
`fdt_serdev_power()` runs from a power hook in the softc (`sc_power`),
called on the first open and after the last close.  plcom(4) calls it
from `plcom_fdt.c`, which also routes the node's pins (its `default`
pinctrl state, CTS and RTS included, which firmware does not always
set up); com(4) from its FDT attachments (`ns8250_uart.c`,
`dw_apb_uart.c`) through `com_serdev.c`.  Each UART driver gives
`fdt_serdev` two operations, set RTS and read CTS, that work before the
tty is open.  **Console ports are left alone**: a port that carries the
console gets no power hook.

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
  the dropped bytes again first.  Payloads with a structure are
  checked too (a Number Of Completed Packets event's length must match
  its handle count).  Lost synchronization is reported at most once
  every 10 seconds.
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
acknowledgements, retransmission, optional CRCs, out-of-frame flow
control and a low-power handshake.

**Link establishment** runs before anything else.  Each side sends
SYNC until it gets SYNC RESPONSE (state *shy*), then CONFIG until it
gets CONFIG RESPONSE (*curious*), and is then *active* (*garrulous*).
CONFIG carries a configuration field: the sliding-window size (bits
0–2), out-of-frame flow control (bit 3) and a CRC on every packet
(bit 4, "data integrity check").  bthfive offers all three, with a
window of 7; the peer's answer settles what is used.  The window used
for sending is the smaller of 7 and the peer's: packets beyond the
peer's window are dropped unacknowledged and come back only as
retransmissions.  Late duplicates of the handshake after the link is
up are harmless and ignored.  A peer that answers none of 10 rounds of
link establishment has stopped (below).

**One frame at a time.**  The next frame is taken only when the
current one has fully left; taking another earlier would splice the
two.  The acknowledgement number is *set* into each header as it goes
out, not merged into it, because a retransmission reuses a header
that already carries an older one.

**Packets are held, never dropped.**  netbt counts each command and
ACL packet against the controller's buffers when it hands it to the
transport ([below](#hci-flow-control-in-netbt)), so a packet the
transport drops is a buffer credit lost for good, and a dropped command
is never answered.  Reliable packets therefore wait in the line
discipline while the link is down or the send window is full; an
incoming acknowledgement opens the window and restarts transmission.
When the link starts over, packets sent but not acknowledged go back
to the front of their queues, in order, to be sent again on the new
link (`bth5_requeue_unacked()`).  Every received reliable packet is
acknowledged at once, so the peer's window never waits for its
retransmission timer; received acknowledgements free sent packets but
do not move the sender's own sequence number, which advances on
transmit only.

**Retransmission.**  When the timer (250 ms) expires with packets
unacknowledged, all of them are sent again; after 20 expiries in a row
the link is reset and link establishment starts over.  A pause the
peer asked for, or a peer asleep, is not a lost packet: the timer
then waits without counting.  A packet may take the whole
retransmission window (20 × 250 ms) to get through, so the transport
tells netbt that much plus a second is its recovery time
(`hci_recovery`), and netbt's command watchdog waits at least that
long.  Damaged, truncated and overlong frames are dropped and left to
retransmission.

**Out-of-frame flow control.**  With bit 3 agreed, the peer pauses the
host's transmission with an XOFF byte and resumes it with XON, outside
any frame (SLIP escapes the two bytes inside frames).  A pause stops
only bytes not yet given to the UART, so bthfive keeps little queued
beyond it: at most 64 bytes in the tty's output queue, a FIFO's worth
or two.  An XON can be lost like any byte, so a pause also ends by
itself, after four times the longest recent pause, between 20 and
500 ms; the longest pause decays by an eighth with each shorter one.
H5 usually runs without RTS/CTS, and its window counts packets, not
bytes: seven ACL packets of up to a kilobyte each can still arrive
back to back, so flow control is what protects the controller's
receive FIFO.

**Low power.**  A peer about to sleep says SLEEP: traffic is held, and
when there is some the host wakes it with WAKEUP, resent after 10 ms
and then at doubling intervals up to 320 ms, until it answers WOKEN
or sends anything at all.  The host itself never sleeps, and answers
a WAKEUP with WOKEN.

**What the link shows.**  Under `hw.bthfiveN`:

- counters: `rx_bad` (failed integrity checks), `rx_out_of_seq`,
  `tx_timeouts`, `xoff` (pauses the peer asked for), `txwin` (the
  window agreed);
- `state`, a one-line summary of the link-establishment state, the
  window, the sequence numbers and every queue's length;
- `rec`, a **flight recorder**: the last 4096 packets and link events
  (packets sent and received with their header and first bytes, bad
  frames and why, out-of-sequence packets, XOFF and XON, pauses that
  ended without XON, retransmissions, link-establishment state changes,
  SLEEP and waking, requeues, the counters), each stamped in
  microseconds of uptime, as a `struct bth5_recbuf` (`bth5.h`).  It
  freezes when the controller is declared dead, so what led up to it
  stays.  Losing the controller hangs up the line and closing the line
  detaches the unit, so the frozen recording outlives its unit: the
  next unit offers it as `rec_prev`.  Writing 0 to `rec_frozen` clears
  and restarts a unit's own recording.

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
  its buffers (`hci_txstall_*` in `hci_unit.c`).  While the controller
  pages a device to connect it, its radio serves the other links little
  or not at all, for up to the page timeout: buffers held then are not
  lost, so the wait goes on, but never past the longest page timeout
  there is (0xffff slots of 0.625 ms, about 41 seconds).  The wait is
  never shorter than the transport's recovery time.
- **Credit only for what was sent.**  Command Status and Command
  Complete events for opcode 0 (a controller saying it is ready) only
  return command credit.

**Watchdogs.**  A controller answers every command, with Command Status
or Command Complete, within milliseconds, and returns command credit
with its answers.

- **Commands**: one left unanswered, or a queued command left without
  credit, for ten times the slowest answer seen (between 2 and 10
  seconds, and no less than the transport's recovery time) means the
  controller has stopped (`hci_cmd_watch()`, `hci_cmd_timeout()`).
- **Initialization**: each step must be answered within five seconds.
  Some controllers drop the first command after their link comes up, so
  an unanswered step resets the controller again with fresh command
  credit, up to three times, before it is declared stopped.
- **The dead hook.**  A transport may offer `dead` in its `struct
  hci_if`; netbt calls it when a watchdog fires, and it is the only
  thing left to do with a controller that does not listen.  btuart and
  bthfive implement it (below).
- One enable runs at a time, and a detach waits for a thread sleeping
  in `hci_enable()` to leave.

## When the controller stops

A stopped controller does not come back by itself, and nothing the
host sends reaches it; only starting it from power-up helps.  The
pieces:

1. **The transport hangs up the line.**  btuart's and bthfive's dead
   hook (called by netbt's watchdogs, or by bthfive when link
   establishment goes unanswered) marks the unit dead, and the tty's
   poll then reports `POLLHUP` (`bth5poll()`, and btuart's
   counterpart).  bthfive freezes its flight recorder first.
2. **btattach closes and reopens.**  btattach(8) polls the line; on a
   hang-up it closes the line, opens it again and initialises the
   controller as at the start, firmware download included.  Where the
   device tree describes the chip behind the port, the close powers it
   off and the open powers it up ([above](#chips-behind-a-serial-port-and-their-power)),
   so a hung controller comes back as new.  The first restart waits a
   second; each one within a minute of the last waits twice as long,
   up to 64 seconds.  Once detached from the terminal, its errors,
   warnings and restarts go to syslog; it leaves on any of the usual
   signals, closing the line.
3. **The new unit is configured.**  A restarted controller is a new
   device, so it would stay disabled; see the next section.

bcsp(4) has no dead hook and cannot report a stopped controller;
btattach waits for a signal on it, as it always did.

## Controllers that appear after boot

`/etc/rc.d/bluetooth` enables the controllers present when it runs and
starts their btdevctl(8) services.  Its `configure` command does the
same for named controllers, sharing the code with `start`, and `start`
marks the service started in `/var/run/bluetooth.started`.  devpubd(8)
runs by default, and its hook `03-bluetooth`
(`sbin/devpubd/hooks/03-bluetooth`) runs `configure` for every `ubt`,
`btuart`, `bthfive` or `bcsp` device that attaches once Bluetooth was
started: a controller btattach restarted, or a USB adapter plugged in.
A serial link may still be coming up, so the hook first waits, up to
30 seconds, for `btconfig <dev> up` to succeed.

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
dropping: a dropped packet is a gap.  Only a link stuck for half a
second (`SEND_WAIT_MS`) loses a packet.  A packet waits for a full set
of SBC frames; the end of the input goes out padded with silence.  RTP
timestamps count samples.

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

H5 with RTS/CTS, the controller's sequence numbers after a host-side
restart, BCSP's missing dead hook, AVRCP, and Delay Reporting in Set
Configuration are on the [Backlog](Backlog#wireless-audio-and-bluetooth).

## Source pointers

`sys/arch/evbarm/dev/plcom.c` (`pwrite1`, `plcomparam`,
`plcom_pl011_txfill`, `plcomintr`), `plcomreg.h` (`PL011_CR_*`,
`PL011_IFLS_*`); `sys/dev/ic/com.c` (`com_txsoft`, the power hook),
`sys/dev/fdt/com_serdev.c`; `sys/arch/arm/fdt/plcom_fdt.c` (RTS and
CTS for the power-up), `sys/dev/fdt/fdt_serdev.c`;
`sys/dev/bluetooth/btuart.c`, `bth5.c`, `bth5.h`;
`sys/netbt/hci_link.c` (`hci_acl_start`, `hci_acl_complete`),
`hci_event.c` (`hci_event_num_compl_pkts`), `hci_unit.c`
(`hci_enable`, `hci_cmd_watch`, `hci_cmd_timeout`, `hci_txstall_*`); `sys/sys/socketvar.h` (`sbspace`,
`sballoc`), `sys/kern/uipc_socket2.c` (`sbreserve`, `sb_max_set`);
`usr.sbin/bta2dpd/bta2dpd/` (`bta2dpd.c`, `avdtp.c`, `sbc_encode.c`,
`readahead.c`); `usr.sbin/bthcid/` (`client.c`, `config.c`);
`usr.sbin/btattach/btattach.c` (restart loop), `etc/rc.d/bluetooth`,
`sbin/devpubd/hooks/03-bluetooth`.

## Planned changes

- [Plan Bluetooth host stack](Plan-Bluetooth-host-stack) — M3: where the Bluetooth host stack runs and what the kernel keeps.
