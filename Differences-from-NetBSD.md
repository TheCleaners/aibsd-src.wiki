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
