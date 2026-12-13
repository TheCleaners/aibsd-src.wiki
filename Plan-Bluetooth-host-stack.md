*Project · [Plans](Plans) · changes [Bluetooth over a serial line](Bluetooth-over-a-serial-line) · [contents](Home)*

# Plan: Bluetooth host stack (M3)

Scope of the Bluetooth part of roadmap milestone **M3**: where the
Bluetooth host stack runs, which one is imported, and what the kernel
keeps.  Written before implementation.  See the
[Roadmap](Roadmap#phase-2--the-desktop), the [audio plan](Plan-audio)
for the audio path, and [Firmware](Firmware#bluetooth-patch-files-btattach-and-broadcom-uart-controllers)
for controller patch files.

## What exists

- **netbt**, a host stack in the kernel from 2006: HCI, L2CAP, RFCOMM,
  SCO.  No Secure Simple Pairing (only legacy PINs through bthcid(8)
  and btpin(1)), no Low Energy (HCI Set Event Mask is never sent, so the
  LE Meta event stays masked), no LE Audio, no modern codecs.
- **Transports**: btuart(4) (H4), `bthfive` (H5, three-wire) and
  ubt(4) (USB); firmware download in btattach(8).
- **Hardening of the transports**: btuart resynchronizes after lost
  bytes; netbt detects and recovers from ACL buffer credits that are
  never returned; `bthfive` sets its configuration field and the
  out-of-band flow-control bit correctly, keeps received
  acknowledgements from rewinding its transmit sequence numbers,
  acknowledges at once, walks its CRC correctly and counts link
  quality.  How these layers work, from the UART up:
  [Bluetooth over a serial line](Bluetooth-over-a-serial-line).
- **Open**: H5 link establishment is unreliable at startup (several
  attempts may be needed), and H5's retransmission timer is a fixed
  250 ms; `adapt_timeout(9)`
  ([timer plan](Plan-high-resolution-timers-and-realtime#aibsds-own-contributions))
  has it as its first user.

## Prior art

- **Linux BlueZ**: about half in the kernel (L2CAP, SMP pairing, ISO
  channels for LE Audio, the MGMT interface); GPL, concepts only.
- **Newer designs keep only a thin transport in the kernel**:
  - Fuchsia: drivers do the transport and vendor firmware; the host
    (bt-host, Sapphire) and the profiles are user-space components.
  - Android and ChromeOS (Fluoride, Floss): ChromeOS replaced BlueZ in
    part because over half of BlueZ lives in the Linux kernel.
- **Haiku**: HCI and ACL in the kernel, a user-space server, no audio
  profiles.
- **FreeBSD**: ng_bluetooth, of netbt's era, without SSP.

## The two permissive candidates, measured

Both are Apache 2.0.

| | Floss/Fluoride (Android's `packages/modules/Bluetooth`) | Sapphire (`pw_bluetooth_sapphire` in Pigweed) with Fuchsia's protocol crates |
|---|---|---|
| Size | about 516,000 lines of C and C++, plus about 100,000 of Rust | the host about 60,000 lines of C++; crates bt-avdtp 6,200, bt-avctp 2,200, bt-rfcomm 4,400, bt-hfp 4,300, bt-obex 9,700 lines (BSD licence) |
| Covers | every profile: A2DP, AVRCP, HFP in both roles, HID, PAN, all of LE Audio (BAP, CSIS, VCP, MCP, hearing aids) | classic and LE, SSP and legacy pairing, SMP, L2CAP, SDP, GATT and ATT, ISO, SCO; no LE Audio profiles |
| Codecs | SBC, AAC, aptX, aptX HD, LDAC, Opus, LC3 | none of its own |
| Below it | Linux's HCI user channel, MGMT, the kernel's SCO sockets | a controller interface of four calls (`SendCommand`, `SendAclData`, `SendScoData`, `SendIsoData`) and receive callbacks |
| Around it | D-Bus interface; audio to CRAS, not PipeWire; needs libchrome, libevent, protobuf, flatbuffers, tinyxml2, OpenSSL, liblc3 | small Pigweed libraries (async dispatcher, allocator); the crates use Fuchsia's async or Zircon types in a few files each and FIDL barely; the A2DP profile is tied to Fuchsia's media interfaces |
| Upstream | public tree updated only at release tags | active; its portable interface is officially still under construction |
| In production | Android, ChromeOS | Fuchsia devices |

## Design

- **Sapphire and Fuchsia's protocol crates**: a tenth of Floss's size,
  layered, with a small controller interface and an active upstream.
  Sapphire is C++ in user space; user-space Rust is allowed for the
  crates.
- **aiBSD writes**: a controller backend on raw HCI; an async runtime
  in place of Fuchsia's; A2DP and HFP front ends feeding PipeWire
  ([audio plan](Plan-audio#design)); the codec glue.
- **LE Audio profiles** (BAP and the rest) are aiBSD's own work later,
  with Floss's BAP and LC3 code as the reference, which its licence
  allows porting.
- **In the kernel**, either way: an exclusive raw-HCI mode in netbt,
  handing a controller to one user-space process as a raw HCI stream
  while netbt steps aside (Linux's user channel).  Transports, firmware
  loading and resynchronization stay in the kernel.  netbt stays the
  default until the user-space stack replaces it.
- Secure Simple Pairing, LE Secure Connections and encrypted links
  come with the user-space host, which implements them.

## Order

1. The raw-HCI mode in netbt.
2. Sapphire on it: pairing (SSP, legacy for old devices), L2CAP, SDP,
   GATT; links encrypted by default.
3. A2DP and HFP into PipeWire; then AVRCP, HID over GATT, OBEX.
4. `compat_linux`'s `AF_BLUETOOTH` translated onto the raw-HCI mode
   for Linux programs.
5. LE Audio.
