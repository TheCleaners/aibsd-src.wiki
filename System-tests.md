*Part E, chapter 5 (Building and testing) · previous: [Testing](Testing) · [contents](Home) · next: [Models of kernel protocols](Models-of-kernel-protocols)*

# System tests

*Compile and unit
testing are in [Testing](Testing).*

A system test runs the built system: a kernel booted on a virtual or
real machine, with its modules, libraries and test programs installed,
and the results read back from outside.  It finds what the other
layers cannot.  That includes module linkage and loading, the boot
loader's hand-over to the kernel, device attachment on real buses,
and timing that a rump kernel's two virtual CPUs never produce.  It
is also the slowest loop.  Most of this chapter is about two things:
keeping that loop short, and making sure a result describes the build
under test.

## The automated run

The check before pushing is a fully automated run.  A script builds
the distribution, the test kernel and a live image.  The image's
`rc.local` runs the requested test directories when a trigger file
exists.  It prints the results between marker lines on the serial
console and powers the machine off.  The image is built with
`MKKYUA=yes`, and kyua runs the test programs in parallel
([Testing](Testing#running-tests-kyua-and-atf-run)); every case that
fails is then run again alone, so a failure that shows only beside
other tests is told apart from one that fails by itself.  The script writes the image over
the disk of a **dedicated, disposable** VM, which serves as a
template: several machines boot the same image, each from a
copy-on-write overlay of its own and with a CD naming its share of the
test programs, so that every program runs on exactly one of them.  The
script then cuts the results out of every machine's serial log and
gives one verdict over them.  It refuses any VM that is not marked
disposable, so a VM used for interactive work is never wiped.  A run
takes some minutes after the build.

**What the test kernel checks.**  The amd64 test kernel is `GENERIC`
with the virtual display drivers added: `DIAGNOSTIC` (the `KASSERT`s)
and `HEARTBEAT` are on; `LOCKDEBUG` and the sanitizers (KASAN, KCSAN,
KMSAN) are not.  A fault that only those would catch needs a kernel
built with them ([Debugging the kernel](Debugging-the-kernel)).  The VM itself is
described in [Building](Building#the-test-vm).

The run also checks the protocol models: `tests/models/check-sync`
(has a function a model describes changed?) and `run-models` (the
model checkers; [Models of kernel protocols](Models-of-kernel-protocols)).
It runs only the models whose own files changed or whose functions lie
in a changed file (by `MANIFEST`), all of them when `run-models`
itself changed, and skips a model that has passed
with the same files and checkers before.  A second
stage, run on request, builds a kernel with the CLOCK-Pro page
replacement policy (`options PDPOLICY_CLOCKPRO`), which nothing else
builds, and runs the kernel, module and memory tests on it.  The run
also builds the test kernel configuration a second time with clang
(`HAVE_LLVM=yes`), CTF included; that step is build-only -- the image
still boots the GCC kernel -- so a clang compile or CTF-conversion
break is caught before a push, a clang-only run-time fault is not
([Backlog](Backlog#testing)).  The build includes X (the xsrc tree
with `build.sh -x`): the destination directory's `METALOG` carries the
X entries, and the set-list check (`checkflist`) needs them.  A build
with `MKLLVM=yes` is part of the run as well.

**What a run tests.**  A full run covers the core test directories:
the kernel, devices, modules, networking, file systems, rump, libc,
libpthread, librt, libutil, libexec, config(1) and the headers.  A
selective run starts from the last full run that passed and picks the
directories and models from the paths changed since, by coarse rules:
a change to headers, libc, libpthread, the dynamic linker, rump or the
shared file-system code selects everything; man pages, set lists and
tests outside the core only build the distribution and sets; text
that is not built selects nothing.  Only a full run on a clean tree
becomes the base for later selective runs.  The swap tests need swap,
so the image adds a swap file before the tests start rather than
letting them skip.

**A result must describe this run.**  The run refuses to report on
anything but its own build: the image is named by the release it was
built for and must be newer than the run's start, the booted
kernel's version must match the tree's, and a failure to make the
sets, the kernel set or the image stops the run instead of booting
an older image.  The console must show the run's own identifier and
one summary per test directory; a directory with no results fails the
run.  Every failed case is labelled by its rerun alone: "passed alone"
(dependent on load or on a race), "fails alone too", or "no result
alone".  Failures known and unrelated to the change are listed in a
file the run reads, and named in its output when let through.

**Watching the machines.**  A machine under test is followed by what
it prints, stage by stage: firmware, boot loader, kernel, tests,
done.  Each stage has a silence limit of its own, the test script
prints a heartbeat line every 30 seconds while tests run, and a ddb
prompt or a paused machine ends the wait at once.  Before the build, a
small image is booted on every machine, so a machine that cannot boot
at all is noticed before the build, not after it.

## The dev VM: install once, then copy

Between full runs, a persistent VM keeps its installation, and only
the pieces under test change.  It is installed once from an image
built from the tree, with sshd and a root key.  After that:

- **A kernel** goes in under a new name (`/netbsd.test`) with a
  boot.cfg(5) menu entry of its own (`menu=...:boot netbsd.test`).
  The previous kernel stays as `/netbsd.prev` with its own entry.  A
  kernel that does not boot then costs one menu choice, not a
  reinstall.
- **Modules** go to `/stand/<machine>/<osrelease>/modules/<name>/`,
  over the old ones; keep the old file next to it if it may be needed.
- **Test programs and libraries** are copied with `scp` and run over
  `ssh`.  `kyua test` (on an image built with `MKKYUA=yes`) or
  `atf-run | atf-report` runs a whole directory, and `./t_prog case`
  runs one case.  The results come back
  as text on the host, so a script can check them without anyone
  watching a console.

Each install is followed by a **clean reboot** (`shutdown -r now`).
A module loaded before the install stays in memory until it is
unloaded or the machine reboots.  A library already mapped by a
running daemon also stays the old one.  Only a fresh boot runs
exactly what is on the disk.

A **chroot** holds a newer userland without reinstalling the base,
for example a Mesa or libdrm build with its programs.  Unpack it into
a directory and give it device nodes (`mount -t null /dev
<dir>/dev`).  Then run the programs inside with `chroot <dir>`.  The
chroot shares the running kernel, so it tests the new userland
against the kernel installed in the VM.  It suits userland that is
ahead of the base system's, but not a userland that needs a different
kernel interface.

Long runs are started detached (`nohup ... > log 2>&1 &`), and the
log is collected later.  A dropped ssh session then does not kill the
test, and the host is not blocked waiting for it.

## Consoles: collecting evidence

When the system under test hangs or resets, whatever it printed last
is the evidence.  Logs copied by a user-space process stop at the
first hang.  The console has to get the text out by itself.

- **Serial.**  A UART is polled, works with interrupts off, and the
  other end logs everything.  A VM's serial port goes to a log file on
  the host.  On a real machine it needs a port and a cable.  For the
  boot setting and what ddb prints there, see
  [Debugging the kernel](Debugging-the-kernel#on-a-serial-console).
- **netcons(4), the network console.**  It sends each console line in
  a UDP datagram from the printing context, without the network
  stack, so its output survives hangs that stop everything else.
  Its mechanism is described in
  [The console](Console-and-display#the-network-console-output-that-survives-a-hang).
  For testing, three of its properties matter:
  - *Configuration comes from the boot loader.*  A `netcons` line in
    boot.cfg goes to the kernel unchanged in a `BTINFO_NETCONS`
    bootinfo record: the receiving host, its Ethernet address and the
    public key that signs commands.  Without the record the kernel
    broadcasts and refuses every command.  A loader too old to pass
    the record produces exactly that, whatever boot.cfg says.
  - *The receiver keeps one log per machine.*  Every datagram starts
    with the sender's Ethernet address, a sequence number and a nonce
    that is new each boot.  A small receiver on the host appends the
    text to a file named after the address.  It writes a marker line
    when the sequence number starts over (a new boot), and notes gaps
    in the sequence (lost datagrams).  One file then holds a machine's
    boots in order, and each boot is easy to find.
  - *Commands are signed.*  `ping`, `ddb`, `input <text>` and `reset`
    arrive in datagrams signed with a private key the host keeps.
    Each command names the current boot's nonce, taken from the log,
    and a sequence number larger than the last one accepted.  The
    kernel handles them in the network driver's interrupt handler, so
    they work while the scheduler or the network stack is stuck.

### Looking at a hang through netcons

A machine that stops printing but still takes interrupts can be
examined without touching it.  `ddb` enters the kernel debugger, and
`input <text>` types a ddb command.  Its output comes back through
netcons, which polls the interface itself while ddb runs.  The
commands to start with are the ones in
[Debugging the kernel](Debugging-the-kernel#the-commands-that-matter):

- `ps /l`, the LWPs with their state and CPU;
- `show all tstiles`, who waits for which lock, and the holder;
- `bt/a <lwp>` for the stuck threads;
- `machine cpu <n>` and `bt`, for what each CPU was doing.

`input sync` then writes a crash dump for a closer look, and `reset`
restarts the machine if ddb itself is stuck.

### When a VM's guest is silent

A guest that prints nothing and answers nothing can still be read from
the host.  QEMU's monitor (`virsh qemu-monitor-command <vm> --hmp
'<command>'` under libvirt) shows the virtual CPUs' state:

- `info registers -a` prints every vCPU's registers.  Repeated a few
  times, a RIP that stays inside one small range is a CPU spinning
  there.  Look the address up in the kernel's symbol table with
  `nm -n netbsd.gdb`, or turn it into a source line with `addr2line`
  ([Debugging the kernel](Debugging-the-kernel#from-an-address-to-a-source-line)).
- `x /16i <addr>` disassembles guest memory at an address, for a quick
  look at the loop.
- `virsh inject-nmi <vm>` delivers an NMI.  If no NMI handler claims
  it, the kernel enters ddb ([NMIs](Debugging-the-kernel#faults-double-faults-and-nmis)),
  and the serial console or netcons shows it.

## The image under test must match the tree

A system test reports on whatever is installed, and every installed
piece comes from its own build: the boot loader, the kernel, each
module, each library, each program.  If one piece is stale, a bug the
tree has already fixed still shows up, and the test reports it as a
live bug.  Mismatches of this kind are common:

- a DTrace module (fbt) built before the CTF format version the
  kernel's data now uses.  It rejects every type with "invalid CTF
  kind", and DTrace's type data looks broken;
- a boot loader older than its netcons support.  It does not pass the
  `BTINFO_NETCONS` record, so the kernel broadcasts and refuses
  commands, and the netcons settings look ignored;
- a userland library (libdtrace) older than a lexer fix.  Probe
  argument types show as "(unknown)", and the kernel's type data is
  blamed.

The rule: **before trusting a system test result, check that each
piece the result depends on comes from the tree being tested.**  The
check differs by piece:

| Piece | How to identify it |
|---|---|
| Kernel | `sysctl -n kern.version` gives the configuration, the build number and the date.  Compare them with `version` and `vers.c` in the kernel build directory. |
| Boot loader | its banner prints its revision and build date (`sys/conf/newvers_stand.sh`).  Compare the installed loader file (on the EFI system partition, or the TFTP server for a network boot) with the build output by checksum. |
| Modules, libraries, programs | they carry no build stamp.  Compare checksums: `cksum -a sha256 <installed>` against the file in the object directory. |
| Loaded modules | `modstat` lists what is loaded.  A module loaded before the new file was installed stays the old one until the next boot. |

When a message looks wrong, search the tree for it.  A message the
tree no longer prints proves that the binary printing it is older
than the tree.  Install scripts can also record each piece's checksum
on the machine under test, so the check becomes one comparison.

## Stress tests that exercise their path

A stress test proves something only if the load goes through the
code it claims to test.  Two traps:

- **Output from a program is not console output.**  A program writing
  to `/dev/console` goes through the console's tty and its device
  driver.  A kernel `printf` goes through `cnputc`, which is the only
  path that feeds netcons (`cn_tap`).  A transmit stress test for
  netcons that writes from user space therefore never touches
  netcons.  The real test sends signed `ping` commands while a bulk
  transfer loads the interface.  Each `ping` is answered by a kernel
  `printf` ("netcons: pong"), so every answer has crossed the
  transmit path under load, and a missing answer is a lost one.
- **A path that never runs passes every test.**  Event counters
  (`evcnt(9)`, read with `vmstat -e`) show whether a path ran at all
  and how often.  A new allocation or fallback path should come with
  counters.  The compat layer's kmalloc, for example, counts under
  "linux kmalloc" the runs it takes new ("contig new"), the runs it
  reuses from its cache ("contig reused") and the allocations that
  fell back to scattered memory ("contig fallback";
  [Memory and DMA](Memory-and-DMA#runs-above-a-page)).  A test then
  checks that the counters moved, not only that nothing failed: a
  stress test of large allocations from interrupt context must show
  "contig reused" rising, or it never reached the cache.

## Real hardware over the network

Real machines boot diskless from the build host with PXE.  The
firmware fetches the boot loader over TFTP.  The loader reads
boot.cfg and the kernel over NFS, and the kernel mounts its root over
NFS ([The boot loader](The-boot-loader#which-interface-the-kernel-boots-from)).
A machine then needs no disk, and a new kernel or userland is a copy
on the host, not an install on each machine.  The machine depends on
the server staying reachable: while it restarts, only processes that
need nothing from the root file system keep running, and recovery needs
those that renew the address lease and authenticate the link to be
resident ([Roadmap K16](Roadmap#phase-3--developer-platform-and-buses),
point 5).

- **A shared system with per-machine overlays.**  The host keeps one
  system tree.  Each machine's root is an overlay: the shared tree
  underneath, and a per-machine upper layer for its own `fstab`,
  `rc.conf`, boot.cfg and module settings.  A file a machine has
  changed lives in its upper layer and hides later updates of the
  shared copy.  So updates are written through every machine's
  merged root, by atomic rename, not into the shared tree alone.  An
  overlay whose lower layer is changed underneath it keeps serving the
  old files from the host's dentry cache until that cache is dropped;
  and unpacking sets over a base that running diskless clients use
  gives them stale file handles, so they are restarted right after.
- **`/dev` at boot.**  The shared root holds no prepared device
  nodes.  When `/dev/console` is missing, init runs `MAKEDEV -MM init`
  (`mfs_dev()` in `sbin/init/init.c`), which mounts a memory file
  system on `/dev` and creates the nodes there.
- **SSH before anything risky.**  A GPU driver takes over the console
  and may fail with the screen dark.  So the machine boots to a login
  over the network first, and the GPU driver is loaded after that.
  netcons and ssh stay usable when the screen is gone.
- **Short boot menus.**  The default entry is the current kernel with
  netcons.  The other entries are the current kernel without netcons,
  single user (nothing extra loads), the previous kernel, and the
  prompt.  Entries for experiments go once their work is in the tree.
- **Test from clean boots.**  After a failed driver attach, the
  machine is in a state no user reaches the same way.  Unloading and
  reloading the driver there tests the failure, not the fix.  The
  machine is rebooted clean, and the new build is loaded once.
  Several fixes can share one boot when each has passed its own test
  first.
- **Benchmarks from a tmpfs chroot.**  Until the NFS client is
  MP-safe, the toolchain's path is still under the big kernel lock for
  lookups: name lookups, attribute and access checks on every exec,
  and the call into NFS for each page fault all take it.  Read faults
  on pages already in memory are served without I/O, so a parallel
  build on an NFS root runs within about 10 % of the same build from
  tmpfs; the rest is that lock, not the code under test.  Benchmarks
  on diskless machines copy what they need into a tmpfs and run in a
  chroot there
  ([Backlog](Backlog#netbsd-core-changes), core change 88).

## Testing a cross toolchain

A toolchain built on another system is tested with its own upstream
suites as cross compilers are: lit runs on the build host, and a
remote-execution wrapper runs each tool and test program it starts on
an aiBSD test machine that sees the same paths through a shared tree,
so the command lines lit composes work unchanged.  The wrapper keeps
three rules:

- **Signals cross by name, not by number.**  The numbers differ
  between systems (`SIGBUS` is 10 on NetBSD and 7 on Linux;
  `SIGUSR1` and `SIGUSR2` are 30 and 31 against 10 and 12).  A signal
  sent to the local side is forwarded as the remote signal of the
  same name, and a remote program that dies by a signal makes the
  local side die by the signal of that name, which is what lit's
  checks (`not --crash`, exit statuses) look for.
- **A remote watchdog ends each program shortly after lit's
  timeout.**  lit kills a test that runs too long with `SIGKILL`,
  which the local side cannot forward, and ssh's connection sharing
  keeps the session's pipes open, so without the watchdog the remote
  program runs on unseen.
- **The test machine's clock is synchronised by NTP.**  Files are
  written on one side and compared by modification time on the other:
  a clang-scan-deps test of module validation decides by timestamps
  whether a module is out of date.

A failure that depends on the wrapper itself, such as a tool finding
the wrapper's directory where it expects its own tree, is an artefact
of the harness; the installed tool settles it
([LLVM 23 plan](Plan-LLVM-23) step 4).

## Mixing toolchains

A test machine running a kernel or modules from the other compiler
finds what one compiler alone cannot: a failure under one compiler
only is a finding.  Loading clang-built modules is how the link-set
bound placement of lld showed up
([Booting and kernel modules](Booting-and-kernel-modules)): the
clang-built amdgpu module faulted in `linux_initcalls_run()` on load,
which no GCC build could give.  On amd64, of the 360 modules built with
clang, 233 are built into the test kernel; 111 load into the clang
kernel, the clang DRM set (drmkms_display, drmkms_sched, drmkms_ttm,
amdgpu) among them, and amdgpu unloads and loads again.  No module
fails with clang and loads with GCC.

## See also

- [Testing](Testing): compile coverage, unit tests in rump kernels,
  the dev VM loop for unit tests, and what each kind of test finds.
- [Debugging the kernel](Debugging-the-kernel): reading panics, ddb,
  crash dumps.
- [The console](Console-and-display#the-network-console-output-that-survives-a-hang):
  netcons in full.
