*Part C, chapter 19 (Userland foundations) · previous: [Headers and the standards modes](Headers-and-standards-modes) · [contents](Home) · next: [The Linux compatibility layer](Linux-compatibility-layer)*

# Name and address lookup

Turning a host name into addresses, and back, is done entirely in
libc: the kernel knows no names.  `getaddrinfo(3)` and
`getnameinfo(3)` are the interfaces; behind them the **name service
switch** chooses the sources (the hosts file, DNS, NIS, mDNS), and the
**resolver** (`lib/libc/resolv`) speaks DNS.  This chapter follows a
lookup through them and states the rules each layer keeps.

## The name service switch

`/etc/nsswitch.conf` (nsswitch.conf(5)) lists, per database, the
sources to try and what to do on each result:

    hosts:     files dns
    passwd:    compat

`nsdispatch()` (`lib/libc/net/nsdispatch.c`) is the dispatcher: a
lookup function passes a table of the sources it implements itself
(`files`, `dns`, `nis`, `compat`), the database name, the method name
and a default source list for when the file says nothing.  For each
listed source it calls the matching function, or one from a dynamic
module `nss_<source>.so.0` loaded with dlopen(3) (the mDNS source,
`nss_mdnsd`, is one).  The default action is to go on to the next
source unless the result was success; `[notfound=return]` and its
kind change that per source.

The file is parsed on first use and again whenever its modification
time has changed, checked on each call, so edits apply to running
programs.

## The hosts file and services

The `files` source reads `/etc/hosts` from the start for every lookup
(`_files_getaddrinfo()`, `_gethtent()`); there is no indexed form, so
the file is meant to stay small.  Service names (`http` to 80/tcp)
come from `/var/db/services.cdb`, a constant database built from
`/etc/services` by services_mkdb(8), and from `/etc/services` itself
if the database is missing.

## getaddrinfo

`getaddrinfo(host, service, hints, &res)`
(`lib/libc/net/getaddrinfo.c`) returns a list of `struct addrinfo`,
each a socket address with its family, socket type and protocol,
ready for `socket()` and `connect()` or `bind()`.  The steps:

1. **Service.**  The service is resolved to a port for each socket
   type it applies to (UDP, TCP, raw), or taken as a number
   (`AI_NUMERICSERV` requires that).
2. **No host.**  With a null host the result is the wildcard address
   (`AI_PASSIVE`, for `bind()`) or the loopback address.
3. **Numeric host.**  A string that parses as an address of the
   family asked for is returned as it is, with an IPv6 `%scope`
   converted to a scope ID; nothing is looked up.  `AI_NUMERICHOST`
   stops here if the string is not numeric.
4. **Name.**  Otherwise `explore_fqdn()` asks the switch for the
   `hosts` database (`nsdispatch(..., "getaddrinfo", ...)`) for each
   entry of its table of families and socket types that matches the
   hints; with `AF_UNSPEC` one call covers both families.  With `AI_ADDRCONFIG`, a family is only
   asked for if some interface that is up has an address of it
   (`addrconfig()`, from getifaddrs(3)), the loopback interface
   included.
5. **Order.**  For a connecting caller (not `AI_PASSIVE`) and a
   name that was looked up, the list is sorted by the destination
   address selection rules of RFC 6724 (`reorder()`, `comp_dst()`):
   usable destinations first, matching scope, no deprecated addresses,
   matching label and higher precedence from the kernel's policy table,
   smaller scope, longest matching prefix with the source address the
   kernel would choose.  The source for each destination is found by
   connecting a UDP socket to it and reading its local address.  The
   sort needs the policy table, which ip6addrctl(8) installs
   (`ip6addrctl=YES` in rc.conf(5)); without one the list stays in the
   order the sources returned, IPv6 before IPv4.  Sorting by default,
   parallel AAAA and A queries and an `AI_ADDRCONFIG` that ignores
   loopback addresses are [Backlog](Backlog#netbsd-core-changes) row
   147.
6. **Canonical name.**  With `AI_CANONNAME` the first entry carries
   the name the lookup ended on (after CNAMEs).

Errors are the `EAI_*` codes, not errno, turned into text by
`gai_strerror()`; `EAI_NONAME` means no such name, `EAI_AGAIN` a
temporary failure such as an unreachable name server.

### IPv4 addresses for an IPv6 caller: AI_V4MAPPED and AI_ALL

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

### A literal of the other family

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

## The DNS resolver

The `dns` source of `getaddrinfo` builds queries itself and sends them
through the resolver (`_dns_getaddrinfo()`, `res_searchN()`,
`res_queryN()`): for an unspecified family one query for AAAA and then
one for A, one after the other; for one family just its type.

**State.**  Resolver settings live in a `res_state`: name servers (up
to 3), search domains, options, and the sockets in use.  Each lookup
takes a state from a pool (`__res_get_state()`, which libpthread
replaces with a locked free list) and returns it afterwards, so
threads never share one at the same time; the state is initialised
from `/etc/resolv.conf` (resolv.conf(5)) the first time.  A kqueue(2)
watches that file: when it changes, the next lookup with that state
reads it again (`res_check()`), so a new DHCP lease or VPN takes effect
without restarting programs.  The file is normally written by
resolvconf(8) (openresolv), which merges what the network
configuration programs supply.

**Search.**  A name with fewer dots than `ndots` (default 1) is first
tried with each `search` domain appended, then as it is; a name with
more is tried as it is first.  A name ending in a dot is absolute.

**Sending** (`res_nsend()`, `lib/libc/resolv/res_send.c`): each try
goes to the servers in turn (or rotated with `options rotate`) over
UDP; the wait for an answer is `timeout` (default 5 s) shifted left by
the try number and divided among the servers, and there are `attempts`
tries (default 2).  A truncated answer (the TC bit), or a query too
large for a datagram, is repeated over TCP.  `options edns0` adds an
EDNS0 record so that larger answers fit in UDP.

The resolver checks the answer's ID, source and question against the
query before using it.  It does not validate DNSSEC signatures; a
validating resolver on the host or the network is expected to do that.

## getnameinfo and the older interfaces

`getnameinfo(3)` goes the other way: a socket address to a host and a
service string.  The host comes from `gethostbyaddr_r()` (the switch's
`hosts` database again, with PTR queries in DNS) unless
`NI_NUMERICHOST` asks for the numeric form; `NI_NAMEREQD` makes a
missing name an error instead of a numeric answer.  Link-local and
other scoped IPv6 addresses get their `%interface` suffix.

`gethostbyname(3)` and `gethostbyaddr(3)` (`gethnamaddr.c`) are the
older interfaces, one family at a time, with static result storage and
`h_errno`; they use the same switch and resolver.  New code uses
`getaddrinfo` and `getnameinfo`.

## Rules

1. Never interpret a host string as a name if it parses as an
   address; never send it to DNS.
2. The switch decides the sources; a lookup function implements
   sources, it does not choose them.
3. Results are returned in a fresh list the caller frees with
   `freeaddrinfo()`; nothing static, so the functions are thread-safe.
4. A resolver state is used by one thread at a time; take it from the
   pool and give it back.
5. Configuration files are re-read when they change; never cache them
   for the life of a process.

## Source pointers

- `lib/libc/net/getaddrinfo.c` (`getaddrinfo`, `explore_fqdn`,
  `reorder`, `comp_dst`, `addrconfig`, `map_v4`, `numeric_address`,
  `_dns_getaddrinfo`, `_files_getaddrinfo`), `getnameinfo.c`,
  `gethnamaddr.c`, `nsdispatch.c`, `getservent_r.c`
- `lib/libc/resolv/` (`res_init.c`, `res_send.c`, `res_query.c`,
  `res_mkquery.c`), `lib/libpthread/res_state.c`
- `include/netdb.h`, `include/resolv.h`, `include/nsswitch.h`
- getaddrinfo(3), getnameinfo(3), nsswitch.conf(5), resolv.conf(5),
  hosts(5), services(5), ip6addrctl(8); resolvconf(8) in
  `external/bsd/openresolv`
- `tests/lib/libc/net/`
- RFC 3493 (the socket interface), RFC 6724 (address selection),
  RFC 1035 (DNS)
