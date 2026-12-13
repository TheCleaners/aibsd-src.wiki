*Project · [Plans](Plans) · changes [Devices and drivers](Devices-and-drivers) · [contents](Home)*

# Plan: audio (M1, M3)

Scope: sound for the desktop session on top of NetBSD's kernel audio:
the sound server programs expect, Bluetooth audio, and the timing that
keeps it glitch-free.  It details roadmap milestones **M1** (sound
server) and the audio side of **M3** (Bluetooth audio).  Written
before implementation.  See the [Roadmap](Roadmap#phase-2--the-desktop),
the [Bluetooth host stack plan](Plan-Bluetooth-host-stack), and the
[timer plan](Plan-high-resolution-timers-and-realtime) for the
deadline class.

## What exists

- **audio(4)**: every open is a track; the kernel mixes the tracks and
  converts format and rate, in blocks of 10 ms by default
  (`hw.audioN.blk_ms`), up to 192 kHz and 12 channels; mixerctl(1),
  aiomixer(1) and audiocfg(1) configure it.
- **bta2dpd(8)** reads a pad(4) loopback device and sends SBC over
  L2CAP.  Bluetooth is therefore a separate output device: a stream
  already playing cannot move to it, there is no routing or volume per
  program, and no microphone or call profile.  Its pacing and buffer
  sizing are described in
  [Bluetooth over a serial line](Bluetooth-over-a-serial-line#a2dp-from-bta2dpd).
- **No sound server**: programs that speak PulseAudio, PipeWire or
  JACK have nothing to talk to.

## Prior art

| System | Model | Licence |
|---|---|---|
| OpenBSD sndio | a user-space server (about 13,000 lines): mixing, resampling, volume per program, MIDI, moving streams between devices while they play, network audio; mature and widely supported; no Bluetooth, video or PulseAudio compatibility | ISC |
| FreeBSD | OSS in the kernel with virtual channels, plus virtual_oss; PipeWire runs over community OSS plugins that FreeBSD's developers call simplistic, without realtime priority; Bluetooth audio needs blued and virtual_oss built from source, the stock stack lacking Secure Simple Pairing | BSD |
| Linux | ALSA with PipeWire and WirePlumber; Bluetooth through BlueZ over D-Bus; PulseAudio and JACK compatibility; PipeWire also carries screen sharing and cameras for Wayland (xdg-desktop-portal) | MIT (PipeWire) |
| illumos | mixing in the kernel (`audio_engine`, the GRC3 resampler) with OSS and Sun interfaces, NetBSD's model | CDDL |
| Fuchsia | `audio_core`, a mixer in user space whose mixing threads get deadline profiles from configuration (`mix_profile_config`) | BSD |
| Haiku | the Media Kit: a media server and mixer node in user space | MIT |
| XNU | Core Audio in user space; kernel audio drivers moved to DriverKit | APSL |

The pattern: mixing in the kernel is a good base, and the desktop's
mixer lives in user space with threads scheduled for realtime.

## Design

1. **audio(4) stays the kernel layer**: the device drivers, mixing for
   programs that open `/dev/audio` directly, and the console's sound.
2. **PipeWire as the desktop's server**, because programs speak its
   interfaces, and Weston's screen sharing and cameras need it anyway.
   - **A native audio(4) backend**, not a thin OSS shim: timing driven
     by the device's clock, reported latency, devices arriving and
     leaving through devpubd.
   - **Realtime**: PipeWire's data thread is the first user of K9's
     deadline class, in the manner of Fuchsia's mix profiles.
3. **Bluetooth audio** through the user-space host stack of the
   [Bluetooth plan](Plan-Bluetooth-host-stack): A2DP and HFP front
   ends feeding PipeWire.  This replaces bta2dpd over time.
4. **A libsndio shim over PipeWire**, for programs ported to sndio.
5. **Codecs**: SBC; AAC behind the patent-codecs switch; LC3 and LDAC
   from Apache-licensed libraries; aptX only with a clean licence.
6. **Timing**: buffers carry deadlines (K9's deadline propagation), so
   late audio is dropped rather than queued behind newer data.

Related: the Weston session (D2), screen-reader speech (D4), and the
event stream (O1), which carries the audio path's underruns and
latency.

## Order

1. The audio(4) backend for PipeWire, with WirePlumber, in the Weston
   session.
2. Realtime scheduling of the data thread, on the deadline class.
3. Bluetooth A2DP and HFP through the user-space host.
4. The sndio shim; further codecs.
