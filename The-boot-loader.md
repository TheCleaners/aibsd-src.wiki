*Part B9, chapter 1 (The kernel: boot and modules) · previous: [Security: kauth and secmodel](Security-kauth-and-secmodel) · [contents](Home) · next: [Booting and kernel modules](Booting-and-kernel-modules)*

# The boot loader: libsa, network boot, and the UEFI console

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

## Which interface the kernel boots from

A kernel booted over the network mounts its root over the network,
and it has to pick the interface: the one the loader used, which is
the one the firmware's DHCP answer came in on.  efiboot reports it in
a `btinfo_netif` bootinfo record (`sys/arch/x86/include/bootinfo.h`,
filled in `efinet.c`), and the kernel looks for it twice:

- **By bus address, as devices attach.**  The record carries the PCI
  bus, device and function from the firmware's device path for the
  interface, in the BIOS's packed form.  `device_register` hands each
  network device (and each virtio transport) to `device_pci_register`
  (`sys/arch/x86/pci/pci_machdep.c`), which compares its PCI tag (and, booted
  from UEFI, the tag of a PCI bridge right above it, which the firmware's
  path may name instead) and marks a match as the boot device.  Bus addresses are known at attach time, before the
  driver has done anything, and do not depend on which driver claims
  the device.
- **By MAC address, when the root is chosen.**  A USB network adapter
  has no PCI address of its own: the firmware's device path runs
  through the PCI host controller, then the USB ports, so the tag in
  the record is the controller's, and no network device matches it.
  So the record also carries the interface's link address
  (`hwaddr`, with `hwaddr_valid`), and when no device matched by bus
  address, `findroot` (`sys/arch/x86/x86/x86_autoconf.c`) compares it
  with the link address of each attached network interface (`ifunit`,
  `if_sadl`).  By then the drivers have read their addresses from the
  hardware.

Which MAC address to pass matters.  The Simple Network Protocol offers
two: the *permanent* address, the hardware's own, and the *current*
one, which firmware may have changed, as a dock does when it passes
the laptop's address through to its own adapter.  A kernel driver
reads the permanent one from the device, so efiboot passes that, and
the current one only when the firmware leaves the permanent address
empty.

The record grew a field, so either side may be the older one.  The
new field is appended, and the kernel reads it only if the record's
length (`common.len`) covers it; an older kernel reads the fields it
knows and ignores the rest.  This is the general rule for bootinfo
records: append, and check the length.


### Waiting for the link

The kernel's NFS-root code (`sys/nfs/nfs_boot.c`) then brings that
interface up, gives it the zero address and broadcasts DHCP or BOOTP
requests.  A frame sent before the link is up is lost, and the
protocol's retry schedule then waits seconds for a reply that cannot
come.  How long a link takes is not fixed: gigabit autonegotiation
takes a few seconds, a USB adapter's PHY first comes out of reset,
and a PHY that cannot make gigabit work over a poor cable falls back
to 100 Mb/s only after several failed attempts, tens of seconds after
it started.  A fixed pause is wrong both ways: too long for a fast
link, too short for a slow one.

So `nfs_boot_linkwait`, called after the interface comes up and again
after its address is set, follows the interface's reported link state
(`ifp->if_link_state`), checking it every 1/20 s:

- `LINK_STATE_UP`: it returns at once, printing
  "`<if> link up after N ms`" if that took a second or more;
- `LINK_STATE_DOWN`: it waits, says "`waiting for <if> link`" after a
  second, and after 30 s gives up with "`link still down, trying
  anyway`";
- `LINK_STATE_UNKNOWN`, the state of a driver that never reports one:
  it waits a fixed 3 s, as the code always did.

The wait is only as good as the driver's report, which is the next
part.

### Where the link state comes from

`if_link_state` is set by `if_link_state_change` (`sys/net/if.c`), and
the driver is what calls it.  For a driver with a PHY on an MII bus,
mii(4) does: the driver's periodic tick calls `mii_tick`, the PHY
driver reads the PHY's status, and `mii_phy_statusmsg`
(`sys/dev/mii/mii_physubr.c`) reports up or down to the stack and
calls the driver's status-change callback, through which the driver
sets up its MAC for the negotiated speed and duplex.

**USB Ethernet** (`sys/dev/usb/usbnet.c`) adds one step.  usbnet
keeps its own flag, `unp_link`, which gates transmission: while it is
false, frames are not queued to the device.  Its tick runs once a
second as a USB task, in thread context: it calls the driver's
`uno_tick`, then, holding usbnet's MII lock, `mii_tick`, which calls
the driver's `uno_statchg` when the PHY's state changed.  The driver
sets `unp_link` from there with `usbnet_set_link`, which expects that
lock held.  The MII lock is an adaptive mutex and the tick runs in a
thread, so `uno_statchg` may do USB control transfers, which sleep;
it has to, since every register of a USB adapter is behind one.

Two rules follow for drivers, both visible in ure(4)
(`sys/dev/usb/if_ure.c`):

- **Redo the MAC set-up on every link up.**  Some USB Ethernet chips
  reset their MAC configuration whenever the link changes: the station
  address, the receive and transmit enables, receive aggregation.  Set
  up once at init, a link that comes up later passes no frames until
  the next init.  So ure's `uno_statchg` repeats the MAC set-up each
  time it sees the link come up.
- **Without an MII bus, report the link yourself.**  Some chips (the
  2.5 Gb/s generation among them) have a PHY that mii(4) does not
  drive.  The driver then owns the interface's media: it initialises
  its own `ifmedia` with its own lock and points `ec_ifmedia` at it,
  reads the link from the chip in `uno_tick`, and reports it with
  `usbnet_link_update(un, link)`, which takes the MII lock, sets
  `unp_link` and calls `if_link_state_change`.  usbnet starts a device
  without MII with its link *up*, since it has no way to know better;
  such a driver must report the link down when it initialises the
  device (and when it stops it), or the stack would believe a link
  that is not there, and the first real carrier would not be reported
  as a change.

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

  The split between libsa and the console follows libsa's usual
  pattern of hooks.  libsa owns *what* is accented: the welcome text
  (`bootcfg.c`) draws its flag between `sa_accent(1)` and
  `sa_accent(0)`, and `twiddle()` its spinner character.  The console
  code owns *how*: it sets the `sa_accent` pointer (`stand.h`) if it
  can colour text at all, and a console that does not leaves it null,
  so nothing changes there.  `accent=` takes a 24-bit `rrggbb` value,
  `orange` (the default, `f26711`), one of the firmware's sixteen
  colour names, or `off`.  A named colour is used as the firmware draws
  it, with no repainting.

## Reading boot.cfg

`perform_bootcfg` (`sys/lib/libsa/bootcfg.c`) reads the whole file in
one allocation of its size plus one, and parses it as `key=value`
lines.  The size comes from `fstat`, whatever the file system put
there, so the function checks it before trusting it: a file larger
than the caller's maximum is refused with `EFBIG`, and so is a
negative size, which a file system that leaves the attribute
undefined can produce and which would otherwise become a huge
allocation.  A loader that cannot read boot.cfg goes on with its
built-in defaults.

## Link scripts: an ELF that never boots as ELF

Several loaders are linked as ELF only to be converted afterwards.
x86 efiboot links `bootx64.efi.so` (or `bootia32.efi.so`) with its own
script (`sys/arch/i386/stand/efiboot/bootx64/ldscript`), and
`Makefile.efiboot` copies chosen sections (`.text`, `.data`,
`.dynamic`, the relocations, ...) into a PE image with `objcopy
--subsystem efi-app --output-target=pei-x86-64` (`pei-i386`).  The acorn32 RISC OS modules (`boot32`, `nbfs`)
are linked with `sys/arch/acorn32/stand/module.ldscript` and turned
into a raw binary with `objcopy --output-target=binary`.  Neither
result contains the ELF header or the program headers: PE has its own
headers, written by `objcopy`, and a raw binary has none.

A `PHDRS` command in a link script names the program headers the
linker writes.  Such scripts used to list, besides the text `PT_LOAD`,
a `headers PT_PHDR FILEHDR PHDRS` entry, but the sections start at
address 0 (efiboot) or are placed with nothing before them, so no
`PT_LOAD` covers the headers and the `PT_PHDR` described memory outside
every loaded segment.  From binutils 2.46 on, `ld` refuses that
("PHDR segment not covered by LOAD segment").  Since the program
headers never reach the image, the scripts list only the text
segment, and the converted image does not change (`bootx64.efi` is
byte-identical).  The rule for a new loader script: describe only what
ends up in the image, and give a `PT_PHDR` only where a `PT_LOAD`
covers the headers, which a program loaded by an ELF loader needs and
an `objcopy`-converted image does not.

aarch64's `bootaa64.efi` fails with the same message for another
reason.  It is linked with gnu-efi's script
(`sys/external/bsd/gnu-efi/dist/gnuefi/elf_aarch64_efi.lds`), which has
no `PHDRS` command at all: `ld` lays out the program headers itself,
and with `.text` placed at address 0 there is no room for them in the
first loaded segment.  Its fix belongs to the gnu-efi import
([Backlog](Backlog#build-tooling)).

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
`Makefile.efiboot` (the PE conversion), `bootx64/ldscript`,
`efigetsecs.c` (`getsecs`, `getmsecs`), `eficons.c` (accent),
`sys/lib/libsa/bootcfg.c` (`perform_bootcfg`, the banner),
`sys/arch/x86/include/bootinfo.h` (`btinfo_netif`),
`sys/arch/x86/pci/pci_machdep.c` (`device_pci_register`),
`sys/arch/x86/x86/x86_autoconf.c` (`findroot`),
`sys/nfs/nfs_boot.c` (`nfs_boot_linkwait`), `sys/dev/usb/usbnet.c`
(`usbnet_tick_task`, `usbnet_set_link`, `usbnet_link_update`),
`sys/dev/usb/if_ure.c`, `sys/dev/mii/mii_physubr.c`
(`mii_phy_statusmsg`),
`Makefile.efiboot` (`LIBSA_NET_MSEC`, `NFSREAD_SIZE`);
`share/man/man5/boot.cfg.5`.  RFC 6298 (TCP's retransmission timer);
the UEFI specification (TPLs, `EFI_SIMPLE_NETWORK_PROTOCOL`,
`OpenProtocol` attributes).
