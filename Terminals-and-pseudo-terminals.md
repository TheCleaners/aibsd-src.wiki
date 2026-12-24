*Part B7, chapter 7 (The kernel: devices) · previous: [The console](Console-and-display) · [contents](Home) · next: [Power management](Power-management)*

*placeholder*

# Terminals and pseudo-terminals

A terminal is a character device with a long list of duties: it edits
lines before a program sees them, echoes, turns `^C` into a signal,
stops background jobs, converts newlines, and tells the session's
processes when the line hangs up.  In NetBSD these duties belong to
one machine-independent layer (`sys/kern/tty.c`), shared by every
terminal driver: serial ports (com(4), USB serial), the console
screens of wscons ([The console](Console-and-display)), and
pseudo-terminals.  This chapter covers that layer, line disciplines,
sessions and the controlling terminal, and the pseudo-terminal
devices.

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

**Master-side modes.**  `TIOCPKT` (packet mode) prefixes each read on
the master with a status byte reporting flushes, output stops and
starts, and changes of the `IXON` setting, which remote login programs
pass on.  `TIOCREMOTE` makes master writes arrive as whole lines,
without the slave's input editing; `TIOCSIG` sends a signal to the
slave's foreground group.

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

## Source pointers

- `sys/kern/tty.c` (`ttyopen`, `ttyclose`, `ttyinput`, `ttread`,
  `ttwrite`, `ttioctl`, `ttysig`, `tty_alloc`, `tty_free`),
  `tty_subr.c` (clists), `tty_conf.c` (disciplines), `tty_tty.c`
  (`/dev/tty`), `tty_pty.c`, `tty_ptm.c`; `sys/sys/tty.h`,
  `sys/sys/termios.h`, `sys/sys/ttycom.h`
- `sys/kern/kern_proc.c` (sessions, process groups, `orphanpg`),
  `sys/kern/kern_exit.c` (the session leader's exit)
- `sys/fs/ptyfs/`
- termios(4), tty(4), pty(4), ptm(4), mount_ptyfs(8), posix_openpt(3),
  openpty(3)
