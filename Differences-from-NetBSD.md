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

- **tmpfs: a store through a shared mapping updates both times.**  A
  write through a `MAP_SHARED` mapping of a tmpfs file marks `st_mtime`
  and `st_ctime` (NetBSD marked only `st_mtime`), and every store after
  an `msync` or `fsync` marks them again, as on disk file systems
  ([tmpfs](tmpfs#times-for-writes-through-a-mapping)).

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
- **Limits.**  Named objects count against `kern.posix.shm_maxbytes`
  and `kern.posix.shm_maxobjects` (`ENOSPC`), and `RLIMIT_FSIZE`
  applies to them and to memfd objects.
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
