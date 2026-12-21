*Part C, chapter 18 (Userland foundations) · previous: [Headers and the standards modes](Headers-and-standards-modes) · [contents](Home) · next: [The Linux compatibility layer](Linux-compatibility-layer)*

# Name and address lookup

*Status: partial — getaddrinfo's address-family rules; the resolver,
nsswitch and the hosts file are still to be written.*

`getaddrinfo(3)` (`lib/libc/net/getaddrinfo.c`) turns a host and a
service into socket addresses.  The host may be a name, looked up in
the sources `nsswitch.conf` lists (the hosts file, DNS, NIS), or a
numeric address, which is parsed and never looked up.  The caller says
which address family it wants in `hints->ai_family` (`AF_INET`,
`AF_INET6`, or `AF_UNSPEC` for both) and adjusts the search with
`ai_flags`.

## IPv4 addresses for an IPv6 caller: AI_V4MAPPED and AI_ALL

A program that only speaks IPv6 can still reach IPv4 hosts through
**IPv4-mapped IPv6 addresses**, `::ffff:a.b.c.d`, on a dual-stack
socket.  POSIX lets it ask `getaddrinfo` for them:

- `AI_V4MAPPED` with `AF_INET6`: look up IPv6 addresses first; if there
  are none, look up IPv4 addresses and return each as a mapped IPv6
  address.
- `AI_ALL` with `AI_V4MAPPED`: return the IPv6 addresses and the mapped
  IPv4 ones together.
- With any other family both flags are ignored.

The mapping is done on the **results**, not inside each source: an
`AF_INET6` lookup runs first, then, if it found nothing or `AI_ALL` is
set, an `AF_INET` lookup whose entries are rebuilt as `AF_INET6` ones.
So numeric hosts, the hosts file, DNS and NIS all behave the same.  A
hard error of the first lookup (not "no such address") is returned as
it is.  The flag values are `AI_ALL` 0x100, as in KAME and FreeBSD, and
`AI_V4MAPPED` 0x1000, because FreeBSD's value for it, 0x800, is
`AI_SRV` here (`include/netdb.h`).

## A literal of the other family

A host string that is a numeric address of the **other** family, an
IPv4 literal asked for as `AF_INET6` without `AI_V4MAPPED`, or an IPv6
literal asked for as `AF_INET`, has no address of the family wanted.
`getaddrinfo` answers `EAI_NONAME` at once.  Treating the string as a
host name instead would send it to DNS, where the answer can only be
"no address"; with no name server reachable, the caller would wait
for the resolver's timeout and get `EAI_AGAIN`.  The test is whether the string
parses as an address of either family (`inet_aton`, or `inet_pton` for
IPv6 with an optional `%scope`).

With `AI_V4MAPPED`, the same rule makes the first, `AF_INET6`, step of
an IPv4 literal fail cleanly, so the second step maps it: the result
is `::ffff:a.b.c.d`, without any network traffic.

`tests/lib/libc/net/getaddrinfo/t_v4mapped.c` checks a mapped literal,
an IPv6 literal left alone, the flags ignored for `AF_INET` and
`AF_UNSPEC`, `AI_ALL` with a name that has both kinds of address, and
the error for a literal of the other family in both directions, with
and without a scope.

## Source pointers

`lib/libc/net/getaddrinfo.c` (`getaddrinfo`, `map_v4`,
`numeric_address`), `lib/libc/net/getaddrinfo.3`, `include/netdb.h`,
`tests/lib/libc/net/getaddrinfo/`.
