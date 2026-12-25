*Part B7, chapter 7 (The kernel: devices) · previous: [The console](Console-and-display) · [contents](Home) · next: [Power management](Power-management)*

# Terminals and pseudo-terminals

A terminal is a character device with a long list of duties: it edits
lines before a program sees them, echoes, turns `^C` into a signal,
stops background jobs, converts newlines, and tells the session's
processes when the line hangs up.  In NetBSD these duties belong to
one machine-independent layer (`sys/kern/tty.c`), shared by every
terminal driver: serial ports (com(4), USB serial), the console
screens of wscons ([The console](Console-and-display)), and
pseudo-terminals.  This chapter covers that layer, line disciplines,
how a serial driver plugs into it, sessions and the controlling
terminal, and the pseudo-terminal devices with the path a keystroke
takes through them.

## struct tty

Each terminal has a `struct tty` (`sys/sys/tty.h`), allocated by its
driver with `tty_alloc()` and registered with `tty_attach()`:

- three **queues** (`struct clist`, ring buffers in `tty_subr.c`):
  `t_rawq` for input as it arrives, `t_canq` for completed lines in
  canonical mode, `t_outq` for output waiting for the hardware; each
  with condition variables for readers and writers;
- `t_termios`: the modes (`c_iflag`, `c_oflag`, `c_cflag`, `c_lflag`,
  the control characters `c_cc[]`, the speeds) and `t_winsize`;
- the driver's hooks: `t_oproc` starts output, `t_param` applies new
  hardware settings, `t_hwiflow` does hardware flow control;
- `t_linesw`: the line discipline;
- `t_session` and `t_pgrp`: the session the terminal controls and its
  **foreground process group**;
- `t_state` (`TS_ISOPEN`, `TS_CARR_ON`, `TS_BUSY`, `TS_TTSTOP`, ...),
  the column for tab expansion, the water marks for output.

**Locking.**  One global spin mutex, `tty_lock` at `IPL_VM`, protects
every tty's state and queues, since drivers feed input from their
interrupt handlers.  Code that sends a signal or touches a process
group also needs `proc_lock`, which is taken first.  Signals are not
posted under `tty_lock`: `ttysig()` records the signal on the tty and
schedules a soft interrupt (`ttysigintr()`) that delivers it to the
foreground group or the session leader.

**Queue size.**  The input limit (`TTYHOG`) is the tty's `t_qsize`,
1 KiB by default and up to 64 KiB (`kern.tty.qsize`).  When raw input
is half full and a reader has something to read, input is blocked
with `IXOFF` (a STOP character sent) or hardware flow control (the
driver's `t_hwiflow`, RTS dropped).  A character that arrives with
the queues full rings the bell with `IMAXBEL`; without it, both
queues are flushed.

## The line discipline

Between the driver and the system calls sits a **line discipline**
(`struct linesw`, `sys/sys/conf.h`): open, close, read, write, ioctl,
`l_rint` (a received character), `l_start` (output may proceed),
`l_modem` (carrier changed) and poll.  The ordinary discipline,
`termios`, is the code in `tty.c`; others turn a serial line into
something else, and register with `ttyldisc_attach()`:

| Discipline | Turns a serial line into |
|---|---|
| `termios` | a terminal (the default) |
| `ppp`, `slip` | a network interface (if_ppp, if_sl) |
| `btuart`, `bcsp`, `bth5` | a Bluetooth controller ([Bluetooth over a serial line](Bluetooth-over-a-serial-line)) |
| `irframe`, `sunkbd`, `sunms`, ... | an IrDA framer, a keyboard, a mouse |

`TIOCSETD` switches a tty to a discipline by name or number.

**Input** (`ttyinput()`, called by the driver through `l_rint` for each
character, usually from its soft interrupt):

1. Parity and break handling, `ISTRIP`, `INLCR`/`IGNCR`/`ICRNL`.
2. With `IXON`, the STOP and START characters stop and restart output.
3. With `ISIG`, `INTR`, `QUIT` and `SUSP` flush the queues (unless
   `NOFLSH`) and signal the foreground group (`SIGINT`, `SIGQUIT`,
   `SIGTSTP`); `STATUS` sends `SIGINFO` and prints a load line.
4. With `ICANON`, editing: `ERASE`, `WERASE`, `KILL` and `REPRINT`
   work on the raw queue; a line ends at `NL`, `EOF` or `EOL`, and
   the raw queue moves to the canonical queue (`catq`).  Without
   `ICANON`, characters stay in the raw queue for `read`.
5. With `ECHO`, the character is echoed through `ttyoutput()`.
6. Readers are woken (`ttwakeup()`), with `SIGIO` for those who asked.

**Reading** (`ttread()`): canonical mode returns at most one line from
the canonical queue.  Non-canonical mode uses `VMIN` and `VTIME`:
return after `VMIN` characters, or after `VTIME` tenths of a second
of silence, or both combined as POSIX describes.

**Writing** (`ttwrite()`) copies user data into the output queue in
chunks, through `ttyoutput()` for `OPOST` processing (`ONLCR`, tab
expansion, `OCRNL`), starts the driver (`ttstart()` → `t_oproc`), and
sleeps when the output queue passes the high-water mark.

## A serial driver under the tty layer

com(4) (`sys/dev/ic/com.c`) shows what a terminal driver supplies and
what it leaves to `tty.c`.

**Attach.**  `tty_alloc()`, then the hooks: `t_oproc = comstart`,
`t_param = comparam` (speed, character size, parity, flow control into
the UART's registers), `t_hwiflow = comhwiflow` (RTS for input flow
control), and `tty_attach()`.

**Open.**  On the first open the driver powers the port up, gives the
tty the default control characters (`ttychars()`), applies default
modes through `comparam()`, raises DTR and RTS, and reports the
carrier (DCD) to the discipline.  Then `ttyopen(tp, dialout,
nonblock)` decides whether to wait: an open of the ordinary node sleeps
until carrier is present, unless the port is `CLOCAL` or the open is
`O_NONBLOCK`; an open of the **dial-out** node (the same port with the
dial-out bit in its minor number) does not wait, and the two exclude
each other (`TS_DIALOUT`, `EBUSY`).  Last comes the discipline's
`l_open`.

**Input**, in two halves:

1. The hardware interrupt (`comintr()`, under the port's spin lock
   `sc_lock`) empties the receive FIFO into the driver's ring buffer
   as pairs of character and line status, and schedules the driver's
   soft interrupt.  When the ring is nearly full and hardware flow
   control is on, it drops RTS itself, so the other end stops before
   characters are lost.
2. The soft interrupt (`comsoft()`, `com_rxsoft()`) takes each pair,
   turns framing and parity errors into the `TTY_FE` and `TTY_PE` bits,
   and passes the character to the discipline with `l_rint`, which for
   a terminal is `ttyinput()` (above).

**Output.**  When the discipline has queued output it calls
`ttstart()`, which calls `t_oproc`.  `comstart()` does nothing while the
port is busy or stopped (`TS_BUSY`, `TS_TTSTOP`); otherwise it takes the
longest contiguous run of `t_outq` (`ndqb()`), notes where it starts
and how long it is, sets `TS_BUSY`, and fills the transmit FIFO.  The
transmit interrupt refills the FIFO from that run; when the run is
sent it schedules the soft interrupt, whose `com_txsoft()` removes the
sent bytes from `t_outq` (`ndflush()`), clears `TS_BUSY` and starts
again.  The queue is emptied only after the bytes have left, so a
flush in between (`TS_FLUSH`) is handled without touching bytes that
are being sent.  `ttypull()` wakes writers once the queue is below its
low-water mark.

**Modem lines.**  A change of DCD seen by the interrupt reaches the
discipline in the soft interrupt as `l_modem(tp, on)`.  For a terminal,
`ttymodem()` sets `TS_CARR_ON` and wakes the opens and reads waiting
for carrier when it comes, and when it goes on a line without `CLOCAL`
it sends `SIGHUP` to the session leader and flushes the queues.

**Close.**  The discipline's `l_close` waits for output to drain, the
driver drops DTR if `HUPCL` is set, and `ttyclose()` detaches the tty
from its session.

A driver therefore never interprets characters: it moves bytes between
the hardware and the tty's queues, from interrupt and soft-interrupt
context, and the discipline does the rest.

## Sessions and the controlling terminal

A **session** (`struct session`, `sys/sys/proc.h`) groups process
groups under a leader, created by `setsid(2)`.  A **process group**
(`struct pgrp`) is a job.  A session may have one **controlling
terminal**, recorded on both sides: `s_ttyp` and `s_ttyvp` (its vnode)
in the session, `t_session` in the tty.

- `TIOCSCTTY` makes a terminal the controlling terminal of the
  caller's session.  The caller must be the session leader, and the
  terminal must not belong to another session.
- `tcsetpgrp(3)` (`TIOCSPGRP`) chooses the foreground group, which
  must be in the same session.
- `/dev/tty` (`sys/kern/tty_tty.c`) stands for the caller's
  controlling terminal.  Opening it opens the terminal itself and
  returns a descriptor for the terminal's vnode, so `fstat` and
  `ttyname` report the terminal and its close is the terminal's close
  (aiBSD).  `TIOCNOTTY` detaches a session member from its controlling
  terminal; the session leader gets `EINVAL`.
- A session holds a reference on its controlling terminal
  (`t_sessref`) until the session is freed.  When the terminal's
  driver frees it (`tty_free()`: a USB serial adapter unplugged, a
  screen deleted), the tty is closed and marked dead (`t_dead`) and
  its memory stays until the last session lets go
  (`tty_sessrele()`); code that follows `s_ttyp` finds a dead tty and
  takes its no-terminal path (aiBSD).

**Job control** rules, enforced in `ttread()`, `ttwrite()` and
`ttioctl()` for a process in a **background** group of the terminal's
session:

- Reading sends `SIGTTIN` to its group and the read is retried after
  the stop.  If `SIGTTIN` is ignored or blocked, or the group is
  orphaned, the read fails with `EIO`.
- Writing with `TOSTOP` set, and changing the terminal's modes, sends
  `SIGTTOU` in the same way, unless the signal is ignored or blocked,
  in which case the call proceeds.
- An **orphaned** process group (no member has a parent in another
  group of the same session) cannot be resumed by a shell; when a
  group becomes orphaned and has stopped members, each gets `SIGHUP`
  and `SIGCONT` (`orphanpg()`, `sys/kern/kern_proc.c`).

**Hang-up.**  When carrier drops (`ttymodem()`, without `CLOCAL`), the
session leader gets `SIGHUP`.  When the session leader exits
(`exit1()`), the foreground group gets `SIGHUP`, the leader waits for
output to drain (`ttywait()`), and the terminal's vnode is revoked:
every descriptor for it, in any process, stops working, so the next
login gets a clean terminal.

## Pseudo-terminals

A **pseudo-terminal** (`sys/kern/tty_pty.c`) is a pair of devices: the
**slave** (`/dev/pts/N`, or `/dev/ttyXY`), a full terminal with a
`struct tty` and the termios discipline, and the **master**
(`/dev/ptyXY`), whose reads return what is written to the slave and
whose writes are input to the slave.  Terminal emulators, sshd,
script(1) and expect use them.

**Allocation** goes through the **ptm** device (`sys/kern/tty_ptm.c`):

- `posix_openpt(3)` opens `/dev/ptmx`, which allocates a free pair
  (`pty_alloc_master()`) and returns a descriptor for the master, the
  way cloning devices do (`EMOVEFD`).
- `grantpt(3)` (`TIOCGRANTPT`) gives the slave to the caller: owner
  the caller's real user, group and mode from the ptyfs mount (`tty`
  and 0620 unless mount_ptyfs(8) says otherwise), and revokes old
  descriptors for it.  `ptsname(3)` (`TIOCPTSNAME`) returns its path.
- openpty(3) in libutil does all of it at once with `TIOCPTMGET` on
  `/dev/ptm`, which returns both descriptors.

With ptyfs mounted on `/dev/pts` (`sys/fs/ptyfs`), slave nodes exist
only while allocated, numbered from 0; without it, the fixed
`/dev/tty[p-zP-T][0-9a-zA-Z]` nodes are used.  The number of pairs is
limited by `kern.maxptys` (992 by default).

**How a keystroke crosses the pair.**  The master and the slave share
one `struct tty`; the master side has no queues of its own.

1. The terminal emulator writes to the master.  `ptcwrite()` copies the
   bytes in and hands each to the slave's discipline with `l_rint`,
   exactly as a serial driver's soft interrupt would: `ttyinput()` edits
   the line, sends signals, and echoes.
2. The echo goes into the slave's `t_outq` and `ttstart()` calls
   `t_oproc`, which for a slave is `ptsstart()`: it wakes the master's
   readers (`t_outcvf`, select and kevent).
3. The emulator reads the master: `ptcread()` takes the bytes out of
   `t_outq`, prefixed with a status byte in packet mode, and
   `ttypull()` wakes writers on the slave side.
4. When the line is complete it moves to `t_canq`, and the shell's read
   on the slave (`ptsread()` → `ttread()`) returns it; after each slave
   read, `ptcwakeup(tp, FWRITE)` wakes writers on the master side.

**Flow control.**  A master write blocks while the slave's raw and
canonical queues together hold `TTYHOG` characters (`TTYHOG` minus one
in canonical mode, so a `^C` still fits), and resumes when the slave
reads; with `O_NONBLOCK` it returns what it managed, or `EWOULDBLOCK`.

**Carrier.**  The master plays the part of the modem: `ptcopen()` sets
`t_oproc` and raises carrier (`l_modem(tp, 1)`), and an open of the
slave waits for it unless `O_NONBLOCK` is given.  `ptcclose()` drops
carrier (`l_modem(tp, 0)`), which hangs up the slave's session as a
lost line would, and clears `t_oproc`, which marks the master closed;
while `t_oproc` is set, another open of the same master fails with
`EIO`.

```mermaid
sequenceDiagram
  %% level: 3. Parent: descriptors, what lies between a number and an open file (Files, descriptors and device nodes). Children: none.
  %% code: sys/kern/tty_pty.c ptcwrite, ptsstart, ptcread, ptsread, ptcwakeup; sys/kern/tty.c ttyinput, ttyoutput, ttstart, ttread, ttypull
  participant E as terminal emulator
  participant M as master side, tty_pty.c
  participant T as slave's tty, tty.c
  participant S as shell on the slave
  E->>M: write("x")
  M->>T: l_rint: ttyinput("x")
  T->>T: ICANON: into t_rawq, ECHO: ttyoutput() into t_outq
  T->>M: ttstart() calls t_oproc = ptsstart()
  M-->>E: wake readers: t_outcvf, select, kevent
  E->>M: read(): ptcread() takes the echo from t_outq
  M->>T: ttypull(): slave writers may go on
  E->>M: write(newline)
  M->>T: ttyinput(newline): the line moves to t_canq
  T-->>S: wake t_cancv: ttread() returns "x" and the newline
  S->>M: after the read, ptcwakeup(FWRITE): master writers may go on
```

*Level 3 ([diagrams](Diagrams)).  Which side owns which queue when a
key is typed into a pseudo-terminal?*  Every queue belongs to the
slave's tty; the master only feeds `ttyinput()` and drains `t_outq`,
and each side wakes the other after it has taken something out.

**Master-side modes.**  `TIOCPKT` (packet mode) prefixes each read on
the master with a status byte reporting flushes, output stops and
starts, and changes of the `IXON` setting, which remote login programs
pass on.  `TIOCREMOTE` makes master writes arrive as whole lines,
without the slave's input editing; `TIOCSIG` sends a signal to the
slave's foreground group.

## Compared with FreeBSD

FreeBSD rewrote its terminal layer (`sys/kern/tty.c`, `tty_ttydisc.c`,
`tty_inq.c`, `tty_outq.c`, `tty_pts.c`), and the differences show what
NetBSD's design chooses:

- **Locking.**  Each FreeBSD tty has its own mutex, `t_mtx`, and a
  driver may lend the tty its own lock (`tty_alloc_mutex()`), so a
  driver and its tty share one lock.  NetBSD uses one global
  `tty_lock` for all terminals, which keeps the cross-tty and session
  code simple and serializes input from all ports.
- **Queues.**  FreeBSD queues are lists of fixed blocks (128 bytes of
  input, 256 minus a pointer of output), allocated as the queue grows;
  NetBSD's clists are ring buffers sized at open.
- **Line disciplines.**  FreeBSD has only the terminal discipline; a
  subsystem that wants the raw bytes of a port (netgraph's `ng_tty`)
  takes them through a **tty hook** (`ttyhook_register()`,
  `sys/sys/ttyhook.h`).  NetBSD keeps pluggable disciplines, which
  PPP, SLIP and the Bluetooth serial drivers use.
- **Pseudo-terminals.**  FreeBSD's master is not a device node but a
  file returned by `posix_openpt(2)` (`DTYPE_PTS`), and only slaves
  appear in `/dev/pts`.  NetBSD's master is a device, reached through
  the ptm cloner.

## Rules

1. Take `proc_lock` before `tty_lock`; never post a signal while
   holding `tty_lock` (use `ttysig()`).
2. A driver feeds input only through the discipline's `l_rint` and
   starts output only from `t_oproc`; it never touches the queues of
   another discipline's state.
3. A driver frees its tty with `tty_free()` after `ttyclose()`; the
   memory may outlive the call while a session still refers to it.
4. Background processes may not read the terminal, and may write only
   when `TOSTOP` is clear.
5. A new line discipline registers with `ttyldisc_attach()` and must
   restore the terminal discipline's state when it is switched away.
6. A driver's hardware interrupt only moves bytes between the hardware
   and its own buffers; `l_rint`, `l_start` and `l_modem` are called
   from its soft interrupt.
7. Output bytes leave `t_outq` (`ndflush()`) only after the hardware
   has sent them, and `t_oproc` returns at once while the port is busy
   or stopped.

## Source pointers

- `sys/kern/tty.c` (`ttyopen`, `ttyclose`, `ttyinput`, `ttread`,
  `ttwrite`, `ttioctl`, `ttysig`, `tty_alloc`, `tty_free`),
  `tty_subr.c` (clists), `tty_conf.c` (disciplines), `tty_tty.c`
  (`/dev/tty`), `tty_pty.c`, `tty_ptm.c`; `sys/sys/tty.h`,
  `sys/sys/termios.h`, `sys/sys/ttycom.h`
- `sys/kern/kern_proc.c` (sessions, process groups, `orphanpg`),
  `sys/kern/kern_exit.c` (the session leader's exit)
- `sys/fs/ptyfs/`
- `sys/dev/ic/com.c` (`comopen`, `comintr`, `comsoft`, `com_rxsoft`,
  `comstart`, `com_txsoft`, `com_stsoft`): a serial driver
- termios(4), tty(4), pty(4), ptm(4), mount_ptyfs(8), posix_openpt(3),
  openpty(3)
