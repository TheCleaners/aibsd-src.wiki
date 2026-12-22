*Project · [Roadmap](Roadmap) · [Backlog](Backlog) · [Plans](Plans) · [contents](Home)*

# Differences from NetBSD

aiBSD keeps NetBSD's interfaces, but where the standards or a design
rule call for it, a program or script can see behaviour that NetBSD
does not have.  aiBSD has no release notes of its own, and `doc/CHANGES`
in the tree is NetBSD's, so this page lists those user-visible
differences, each with what to do if a program depended on the old
behaviour.  It lists changes in behaviour, not additions: a new
interface that NetBSD lacks is in the chapter that describes it.

## Regular expressions

libc's `regcomp(3)` and `regexec(3)` are the TRE engine, with the rule
for undefined constructs described in
[Regular expressions in libc](Regular-expressions-in-libc).  This
affects `grep`, `sed`, `expr` and every program that uses the two calls.

- **In basic REs, `\+`, `\?` and `\|` are operators** (one or more,
  zero or one, alternation), as in extended REs, GNU and musl.  NetBSD
  treats them as ordinary characters unless GNU extensions are asked
  for (`REG_GNU`, `sed -g`), as FreeBSD and OpenBSD do.  A `sed` or
  `grep` script that meant a literal `+`, `?` or `|` after a backslash
  now matches differently, and no error says so.  For a literal, drop
  the backslash; for portable operators, write `\{1,\}` and
  `\{0,1\}`.
- **Accepted where NetBSD rejects them** (without `REG_GNU`):
  - empty alternatives and an empty RE (`a||b`, `(a|)b`, `|a`),
    which match the empty string;
  - the shortest-match modifier `?` after a repetition in an extended
    RE (`a*?`, `a{2,3}?`);
  - the GNU escapes (`\w`, `\s`, `\b` and the others `regex(3)`
    lists under `REG_GNU`), which are always recognised.
- **Rejected where NetBSD accepts them**: a repetition of an anchor in
  an extended RE, such as `a$+` (`REG_BADRPT`).  The other constructs
  the rule rejects (a repetition with nothing to repeat, adjacent
  repetitions, an unknown letter escape, `[a-m-o]`) are errors in
  NetBSD's engine too, though the error code may differ.

## Header namespaces

- **A strict `<utmpx.h>` no longer declares `struct sockaddr_storage`.**
  Without `_NETBSD_SOURCE` (that is, built with `_POSIX_C_SOURCE`,
  `_XOPEN_SOURCE` or strict ISO C), `struct utmpx` has no `ut_ss`
  member: the same bytes are there under the reserved name `__ut_ss`,
  so the layout and the file format are unchanged
  ([Headers and the standards modes](Headers-and-standards-modes#hiding-a-member-without-changing-the-layout)).
  A program that reads `ut_ss` while asking for a strict standard mode
  must also define `_NETBSD_SOURCE`, which is what makes the extension
  visible.

- **The `<math.h>` constants have type `double`.**  `M_PI` and the
  other `M_*` constants are cast to `double`, as POSIX asks; on i386,
  where `FLT_EVAL_METHOD` is 2, NetBSD's bare decimal constants were
  evaluated in `long double`.  The `M_*l` forms give the extended
  precision
  ([Headers and the standards modes](Headers-and-standards-modes#xsi-names-stay-out-of-the-posix-mode)).

- **`NAME_MAX` and `LINK_MAX` only in the `_NETBSD_SOURCE` view.**
  Their values vary by file system, so strict POSIX and X/Open builds
  do not see them; portable code asks `pathconf(_PC_NAME_MAX)` or
  `pathconf(_PC_LINK_MAX)`
  ([Headers and the standards modes](Headers-and-standards-modes#limits-that-vary-by-file-system)).

## Signals and processes

- **`SA_RESETHAND` also clears `SA_SIGINFO`** on entry to the handler,
  as POSIX requires; NetBSD left the flag set
  ([Signals and stack unwinding](Signals-and-stack-unwinding#delivering-a-signal-on-x86_64)).
- **`waitid` and `wait6` give `EINVAL` for an idtype that is not
  implemented**, where NetBSD matched no child and gave `ECHILD`
  ([Threads, processes and tasks](Threads-processes-and-tasks#how-a-process-exits)).
- **`sigtimedwait` with a timeout already past polls**: it returns a
  pending signal or fails with `EAGAIN`; NetBSD failed with
  `ETIMEDOUT` for a negative `tv_sec`
  ([User-facing waits](Time-timers-and-scheduling#user-facing-waits)).
- **`setrlimit` stores a value above `RLIM_INFINITY` as
  `RLIM_INFINITY`.**  NetBSD stored it as given, and a limit such as
  `(rlim_t)-1` then counted as negative where the kernel compares it
  as signed
  ([Files](Files-descriptors-and-device-nodes#writing-at-an-offset-seeking-for-data-the-file-size-limit)).
- **`kill` of a process group gives `EPERM` when the group has members
  but the caller may signal none of them**; NetBSD gave `ESRCH`, which
  is now kept for a group or pid that matches nothing
  ([Threads, processes and tasks](Threads-processes-and-tasks#process-groups-sessions-and-signal-permission)).
- **Signal permission follows POSIX's pairs.**  The sender's real or
  effective user ID must match the receiver's real or saved
  set-user-ID.  NetBSD also matched the receiver's effective user ID
  and not its saved one.  `SIGCONT` within the same session is still
  always allowed ([Threads, processes and tasks](Threads-processes-and-tasks#process-groups-sessions-and-signal-permission)).
- **`si_uid` is the sender's real user ID**, as `<signal.h>` defines
  it; NetBSD filled in the effective one
  ([Threads, processes and tasks](Threads-processes-and-tasks#process-groups-sessions-and-signal-permission)).
- **`setpgid` moves only the caller and its children.**  Another
  descendant gives `ESRCH` (NetBSD accepted any descendant), and a
  session leader always gets `EPERM`, also for a "move" to its own
  group, which NetBSD let pass as a no-op
  ([Threads, processes and tasks](Threads-processes-and-tasks#process-groups-sessions-and-signal-permission)).
- **`waitid` gives id 0 no special meaning.**  NetBSD took id 0 with
  `P_PID` or `P_PGID` as the caller's process group; that meaning
  belongs to `wait`, `waitpid`, `wait3` and `wait4` with pid 0, and
  stays there.  The Linux emulation keeps Linux's rules
  ([Threads, processes and tasks](Threads-processes-and-tasks#how-a-process-exits)).
- **`timeout(1)` runs as a session leader.**  It puts itself in a
  process group of its own and no longer gives up when `setpgid`
  fails with `EPERM`: a session leader already leads its own group.

## Memory mappings

- **Programs built for 11.99.17 or later get stricter POSIX rules.**
  At exec the version in the program's NetBSD note decides, and the
  choice (`PK_POSIXSTRICT`) passes on through `fork`; older binaries
  and other emulations keep NetBSD's leniency
  ([Numbered ABI spaces](Numbered-ABI-spaces#stricter-rules-for-new-binaries-aibsd)).
- **`mmap` needs exactly one of `MAP_SHARED` and `MAP_PRIVATE`** for
  programs built for 11.99.17 or later; NetBSD took neither as
  private.  Older binaries and other emulations keep that leniency.
  The program's ELF note decides at exec, and every library it loads
  runs under the rule: an older shared library that passes neither
  flag fails with `EINVAL` in a new program until it is rebuilt
  ([Numbered ABI spaces](Numbered-ABI-spaces#stricter-rules-for-new-binaries-aibsd)).
- **`mmap` of length 0 fails with `EINVAL` for anonymous mappings
  too**; NetBSD returned the hint address (NULL without one) as a
  success that mapped nothing
  ([Virtual memory](Virtual-memory#the-mapping-calls-argument-rules)).
- **`msync` follows POSIX's errors.**  With `MS_INVALIDATE` it gives
  `EBUSY` if any page in the range is locked, where NetBSD looked only
  at the first map entry; a range with unmapped pages gives `ENOMEM`
  (NetBSD: `EFAULT`)
  ([Virtual memory](Virtual-memory#the-mapping-calls-argument-rules)).

## Threads

- **The minimum thread stack is 16384 bytes.**  `PTHREAD_STACK_MIN` is
  16384 (NetBSD: 4096), and `sysconf(_SC_THREAD_STACK_MIN)` returns the
  larger of that and the page size.  `pthread_attr_setstacksize` and
  `pthread_attr_setstack` both fail with `EINVAL` below it (NetBSD's
  `pthread_attr_setstack` did not check).  A smaller stack cannot hold
  a thread that calls into libc
  ([why](Threads-processes-and-tasks#user-threads-stack-size-and-the-last-thread)).
  A binary or language runtime that has 4096 built in as the minimum
  and asks for a stack between 4096 and 16383 bytes now gets `EINVAL`
  where it used to get a thread that could not run; the fix is to ask
  `sysconf(_SC_THREAD_STACK_MIN)` at run time.
- **The last thread's exit is `exit(0)`.**  When the last thread of a
  process ends through `pthread_exit`, `thrd_exit` or cancellation, the
  process exits as if `exit(0)` were called: `atexit` handlers run and
  stdio buffers are flushed, as POSIX and C11 require.  NetBSD ended
  the process without either, so buffered output was lost.

## File systems

- **`pwrite` ignores `O_APPEND`** and writes at the offset given, as
  POSIX has it; NetBSD appended
  ([Files](Files-descriptors-and-device-nodes#writing-at-an-offset-seeking-for-data-the-file-size-limit)).
- **`lseek` has `SEEK_DATA` and `SEEK_HOLE`** (POSIX.1-2024), which
  NetBSD lacks.  They give `ENXIO` only for an offset at or past the
  end; a negative offset searches from the start
  ([Files](Files-descriptors-and-device-nodes#writing-at-an-offset-seeking-for-data-the-file-size-limit)).
- **`lseek` and `fseeko` fail with `EOVERFLOW`** when the resulting
  offset does not fit in an `off_t`, and leave the position unchanged;
  NetBSD's `lseek` clamped the offset to the largest `off_t`, and
  `fseeko` did not check its addition
  ([Files](Files-descriptors-and-device-nodes#writing-at-an-offset-seeking-for-data-the-file-size-limit)).
- **`rename` of two links to the same file does nothing and succeeds**
  through every entry point, as POSIX requires.  NetBSD did so only
  through `__posix_rename`, which `<stdio.h>` selects in strict POSIX
  and X/Open builds; `rename` in default builds and `renameat` removed
  the old name, the 4.4BSD rule ([Files](Files-descriptors-and-device-nodes#rules-checked-before-the-file-system-rename-and-file-times)).
- **A rename path ending in `.` or `..` gives `EINVAL` on every file
  system**, for the source and the target; the target is checked on
  its path text before the lookup, where under NetBSD the answer was
  each file system's, mostly `EISDIR` ([Files](Files-descriptors-and-device-nodes#rules-checked-before-the-file-system-rename-and-file-times)).
- **File times are range-checked.**  `utimensat` and `futimens` give
  `EINVAL` for a `tv_nsec` outside [0, 999999999] that is neither
  `UTIME_NOW` nor `UTIME_OMIT`; NetBSD stored it.  `utimes` has no
  special values: NetBSD passed a `tv_usec` equal to `UTIME_NOW` or
  `UTIME_OMIT` on as one ([Files](Files-descriptors-and-device-nodes#rules-checked-before-the-file-system-rename-and-file-times)).
- **tmpfs: a store through a shared mapping updates both times.**  A
  write through a `MAP_SHARED` mapping of a tmpfs file marks `st_mtime`
  and `st_ctime` (NetBSD marked only `st_mtime`), and every store after
  an `msync` or `fsync` marks them again, as on disk file systems
  ([tmpfs](tmpfs#times-for-writes-through-a-mapping)).

## IPC

- **`mq_send` takes empty messages**, and a queue whose message size
  is `mq_max_msgsize` takes messages of that size; NetBSD refused
  empty messages and counted its internal header against the limit.
- **`msgrcv` with a negative type takes the lowest type** not above
  its absolute value, the earliest message of that type first, as
  POSIX specifies; NetBSD took the first message in queue order whose
  type was in range.

## Sockets

- **`shutdown` on a socket that is not connected gives `ENOTCONN`.**
  Datagram and listening sockets are still shut down as asked, so
  threads blocked on them wake up, and then the call reports
  `ENOTCONN`; NetBSD returned success.
- **Several `SCM_RIGHTS` headers in one `sendmsg` on a local socket all
  arrive**, merged into one; another control message type gives
  `EINVAL`.  NetBSD read only the first header and dropped the
  descriptors of the others without an error
  ([Files](Files-descriptors-and-device-nodes#passing-descriptors-over-a-local-socket)).
- **Received descriptors are installed only once delivered.**  A
  receive whose control buffer is too small drops the rights without
  them ever appearing in the descriptor table; NetBSD installed them
  and closed them again by number, which could close another thread's
  new descriptor and released the receiver's own record locks on the
  file
  ([Files](Files-descriptors-and-device-nodes#passing-descriptors-over-a-local-socket)).
- **A socket done in both directions posts one `SIGIO`**, with
  `POLL_IN`, when its peer closes or the connection is torn down.
  NetBSD posts one for writing and one for reading, so a program got
  one or two signals and either `si_code`, depending on timing
  ([Files](Files-descriptors-and-device-nodes#the-sigio-owner)).
- **`poll` fails with `EINVAL` when `nfds` is above `{OPEN_MAX}`**, the
  soft descriptor limit that `sysconf(_SC_OPEN_MAX)` reports, for
  programs built for 11.99.17 or later; NetBSD allowed the hard limit
  plus 1000, which older binaries keep
  ([Numbered ABI spaces](Numbered-ABI-spaces#stricter-rules-for-new-binaries-aibsd)).
  `sshd`'s pre-authentication child sandboxes with a descriptor limit
  of 1 instead of 0, so it can still poll its connection.
- **`FD_SETSIZE` is 1024** (NetBSD: 256), as on Linux and FreeBSD, for
  programs built against the new headers.  `svc_getreqset` keeps
  reading 256 descriptors for existing callers; new calls go to
  `svc_getreqset2`.  A third-party library that takes an `fd_set` from
  programs reads the size it was built with, so it is rebuilt together
  with the programs that use it, and older programs are not run
  against a newly built copy; a new program with an older library only
  has its first 256 descriptors read.  In the base system and the X
  tree, `svc_getreqset` is the only such interface, and it stays
  compatible
  ([Numbered ABI spaces](Numbered-ABI-spaces#stricter-rules-for-new-binaries-aibsd)).
- **`select` and `pselect` fail with `EINVAL` when `nfds` is above
  `FD_SETSIZE`**, for programs built for 11.99.17 or later; NetBSD took
  `nfds` up to the descriptor limit plus some slack, which older
  binaries keep
  ([Numbered ABI spaces](Numbered-ABI-spaces#stricter-rules-for-new-binaries-aibsd)).

## Clocks and timers

- **Absolute `CLOCK_REALTIME` timers and waits follow steps of the
  clock**, as POSIX `clock_settime()` requires: they expire when the
  clock reads their time, at once if a step passes it, and relative
  ones are not affected.  This covers `clock_nanosleep`, the timed
  pthread waits, `sem_timedwait` and `sem_clockwait`, `mq_timedsend`
  and `mq_timedreceive`, `futex` with `FUTEX_CLOCK_REALTIME`,
  `EVFILT_TIMER` with `NOTE_ABSTIME` and `TIMER_ABSTIME` timers.
  In NetBSD a step did not move a deadline once armed: an absolute
  wait or timer ran out the interval computed before a step forward.
  Relative timers, `ITIMER_REAL` and `timerfd` included, run in uptime,
  reloads too, so a step moves neither their expiry nor their period
  ([Callouts on the realtime clock](Time-timers-and-scheduling#callouts-on-the-realtime-clock-aibsd)).

- **`clock_nanosleep` on a CPU-time clock fails**: `EINVAL` for the
  calling thread's own clock, `ENOTSUP` for the others, as POSIX
  specifies; NetBSD gave `EOPNOTSUPP` for both
  ([User-facing waits](Time-timers-and-scheduling#user-facing-waits)).
- **`clock_getres` accepts the CPU-time clock IDs** of processes and
  threads from `clock_getcpuclockid` and `pthread_getcpuclockid`,
  which NetBSD rejected
  ([Precise and coarse reads](Time-timers-and-scheduling#precise-and-coarse-reads)).
- **An armed timer never reads as disarmed.**  `getitimer` rounds a
  remaining time below a microsecond up, where NetBSD truncated it to
  zero, and `timer_gettime` reports a positive time for a timer whose
  expiry has passed but has not been processed yet
  ([User timers](Time-timers-and-scheduling#user-timers)).
- **A timer's overrun count saturates at `INT_MAX`**; NetBSD's bound
  could let it wrap
  ([User timers](Time-timers-and-scheduling#user-timers)).

## stdio

- **`printf` fails with `EOVERFLOW`** when the count to be returned,
  or a field width, precision or argument number in the format, does
  not fit in an `int`; NetBSD returned -1 without setting `errno` for
  the first and overflowed for the others.  A numbered-argument format
  that leaves a number out gives `EINVAL` (NetBSD: `ENOMEM`).
- **`fmemopen` follows POSIX.**  The end of the contents depends on the
  mode: the given size for `r`, 0 for `w`, the first NUL for `a`.
  Reads stop at the end, and NUL bytes mean nothing to them.  Writes
  may fill the whole buffer, and a NUL is written only when a write
  moves the end and it fits.  NetBSD took the first NUL as the end in
  every mode, kept the last byte back for a NUL and wrote one after
  every write.

## Shared memory

- **`shm_open` needs no `/var/shm`.**  Named shared memory objects
  live in the kernel, reached by the system calls `shm_open` and
  `shm_unlink`; NetBSD's librt kept them as files in a tmpfs that had to
  be mounted on `/var/shm`, and failed without it.  They work in a
  chroot or container with no mount, and
  `sysconf(_SC_SHARED_MEMORY_OBJECTS)` always answers `200112L`
  ([Shared memory objects](Shared-memory-objects)).
- **Name rules.**  Leading slashes are skipped (`"/x"` and `"x"` are
  one object, as on Linux); another slash or an empty name gives
  `EINVAL`.
- **Names follow the root directory.**  A process under `chroot(2)`
  sees the names made under the same root.
- **Limits.**  Named and memfd objects count against
  `kern.posix.shm_maxbytes`, named objects also against
  `kern.posix.shm_maxobjects` (`ENOSPC`); `RLIMIT_FSIZE` applies to
  both.
- **Mappings past the end.**  `mmap` of a shared memory or memfd object
  may reach past its end (`SIGBUS` there), and a shrinking `ftruncate`
  takes the discarded pages out of every mapping.
- **memfd as on Linux.**  A memfd object is `S_IFREG|0777` with no
  links and its creator as owner; `F_SETFL`, `poll` and kqueue work;
  the largest protection of a mapping follows the open mode.

## Name lookup

- **`getaddrinfo` accepts `AI_V4MAPPED` and `AI_ALL`**, which NetBSD
  refused with `EAI_BADFLAGS`; with `AF_INET6` they return IPv4
  addresses as `::ffff:a.b.c.d`
  ([Name and address lookup](Name-and-address-lookup#ipv4-addresses-for-an-ipv6-caller-ai_v4mapped-and-ai_all)).
- **A numeric address of the other family fails at once.**  An IPv4
  literal asked for as `AF_INET6` without `AI_V4MAPPED`, or an IPv6
  literal asked for as `AF_INET`, gives `EAI_NONAME` immediately.
  NetBSD sent such a string to DNS as a host name, so the call could
  wait for the resolver's timeout and fail with `EAI_AGAIN`.
