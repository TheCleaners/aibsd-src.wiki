*Part B6, chapter 8 (The kernel: networking) · previous: [Bluetooth over a serial line](Bluetooth-over-a-serial-line) · [contents](Home) · next: [Devices and drivers](Devices-and-drivers)*

# npf, the packet filter

npf is NetBSD's packet filter: stateful filtering, network address and
port translation, tables of addresses, and a small set of extensions,
for IPv4, IPv6 and, with fewer features, Ethernet frames.  Its design
has three ideas.  First, every rule is compiled in user space into a BPF
program, so the kernel runs programs instead of interpreting a rule
language, and the bpfjit module can turn them into machine code.
Second, a whole configuration is replaced atomically: a new rule set is
built beside the old one and published with one pointer store, and
readers never take a lock.  Third, the connection table is a lock-free
hash map read the same way, so most packets of an established flow
never reach the rules.

The code is in `sys/net/npf` (kernel), `lib/libnpf` (the library that
builds and sends configurations), `usr.sbin/npf/npfctl` (the parser,
the BPF compiler and the control tool), `usr.sbin/npf/npfd` (the log
daemon) and `usr.sbin/npf/npftest` (the kernel code run in user space
for tests).  The configuration language is in npf.conf(5), the
parameters in npf-params(7), the commands in npfctl(8).

## Where npf hooks in

npf attaches to pfil(9) heads when filtering is started (`npfctl
start`, `npf_pfil_register()` in `npf_os.c`):

- one handler, `npfk_packet_handler()`, on the IPv4 and the IPv6 head,
  for both directions.  IP input calls it after the header checks and
  before the routing decision; IP output calls it after the route is
  chosen and before fragmentation ([The IP stack](The-IP-stack#ipv4-input));
- a second handler, `npfk_layer2_handler()`, on the per-interface
  heads, for Ethernet frames ([Network interfaces](Network-interfaces#input));
- two hooks for interface events: an interface that attaches or
  detaches updates npf's interface map, and an address added or removed
  updates the tables that hold the interface's addresses.

`npfctl stop` removes the packet hooks and nothing else: the
configuration and the connections stay, and no packet sees npf until it
is started again, including the reverse translation of connections
already translated.  A handler returns 0 to let the packet go on, or an
error after freeing the mbuf.

## One packet, from the hook to the decision

`npfk_packet_handler()` (`npf_handler.c`) works in a fixed order:

1. **Parse.**  `npf_cache_all()` reads the IP header and the layer 4
   header into an `npf_cache_t` (`npc`): addresses, protocol, header
   lengths, ports or the ICMP type.  The packet is reached through an
   `nbuf_t`, a cursor over the mbuf chain that makes a header contiguous
   when needed (`nbuf_ensure_contig()`); if that moves the data, the
   cached pointers are refreshed (`npf_recache()`).  A malformed packet
   is dropped here.
2. **Reassemble.**  A fragment goes to the stack's reassembly
   (`ip_reass_packet()`, `ip6_reass_packet()`).  The handler returns
   without a decision until the last fragment arrives; then it continues
   with the whole packet.  npf never filters single fragments.
3. **A tagged packet passes.**  A packet carrying npf's pass tag (an mbuf
   tag, see [Mbufs](Mbufs#packet-tags)) skips everything below.
4. **Connection lookup.**  `npf_conn_inspect()` builds the packet's key
   and looks it up in the connection table.  A found connection is
   checked against the protocol state (for TCP, the sequence window).
   A connection marked "pass" decides the packet: the rules are not
   consulted.
5. **Rules.**  Inside a read section, `npf_ruleset_inspect()` runs the
   rules of the active configuration.  No match means the default: pass
   for the empty configuration that exists before any load and after
   `npfctl flush`, block for any loaded configuration.
6. **New connection.**  A matching `pass stateful` rule creates a
   connection (`npf_conn_establish()`) that records the decision, so
   that later packets of the flow in both directions stop at step 4.
7. **NAT.**  A passed packet goes to `npf_do_nat()`: an existing
   translation of its connection is applied, or the NAT rule set is
   consulted for a new one.  A blocked packet is never translated.
8. **Rule procedure.**  If the matching rule (or the connection) names a
   procedure, its extensions run: logging, normalisation, routing.  An
   extension may turn a pass into a block, or consume the packet.
9. **Verdict.**  A pass returns the mbuf to the stack.  A block frees it,
   after sending a TCP reset or an ICMP unreachable if the rule asked
   for `return-rst` or `return-icmp` (`npf_return_block()`,
   `npf_sendpkt.c`).

```mermaid
flowchart TD
  %% level: 2. Parent: the level 1 map (Diagrams). Children: how a new configuration replaces the old one; the life of a connection (below).
  %% code: sys/net/npf/npf_handler.c npfk_packet_handler, npf_reassembly; npf_conn.c npf_conn_inspect, npf_conn_establish; npf_ruleset.c npf_ruleset_inspect; npf_nat.c npf_do_nat; npf_rproc.c npf_rproc_run
  H["pfil hook: IP input or output"] --> C["npf_cache_all(): parse IP and layer 4"]
  C -->|"malformed"| DROP["free, return error"]
  C -->|"fragment"| RS["stack reassembly: wait for the rest"]
  RS --> T
  C --> T{"pass tag?"}
  T -->|yes| NAT
  T -->|no| CI["npf_conn_inspect(): key, lookup, state check"]
  CI -->|"pass connection found"| NAT["npf_do_nat(): apply or create translation"]
  CI -->|"none, or not a pass one"| RL["npf_ruleset_inspect() in a read section"]
  RL -->|"no match"| DEF{"default: pass only if never loaded or flushed"}
  RL -->|"block rule"| PROC
  RL -->|"pass rule"| EST["stateful: npf_conn_establish()"]
  DEF -->|pass| NAT
  DEF -->|block| PROC
  EST --> NAT
  NAT --> PROC["rule procedure: log, normalize, route"]
  PROC --> V{"decision"}
  V -->|pass| OUT["mbuf back to the stack"]
  V -->|block| BLK["optional RST or ICMP, free"]
```

*Level 2 ([diagrams](Diagrams)).  What happens to one packet, and in
which order?*  The connection table comes before the rules, and NAT
after both: rules always see the packet as it arrived, before any
translation by npf.  A packet of a known pass connection never reaches
the rules.

The layer 2 handler is shorter: it parses only the Ethernet header, runs
the rules marked `layer-2`, and passes on no match whatever the default.
It keeps no connections and sends no replies.

## Rules are BPF programs

npf.conf(5) organises rules in **groups**.  A group has an interface
and a direction and holds rules; a packet that matches no named group
is inspected by the `default` group, which must exist.  Inside the
rules, the **last** matching rule wins, unless a rule is `final`, which
ends the inspection at once.  Groups are barriers: once a rule has
matched, the next group ends the search (`npf_ruleset_inspect()`).

npfctl flattens groups and rules into one array.  Each entry has an
interface (by npf's interface index), a direction mask, attributes
(pass or block, `final`, `stateful`, the return options) and a
**skip-to** index: where to continue when this entry does not match.
A group's skip-to points past its last rule, so a packet that does not
match a group skips all of it.

The filter part of a rule becomes a **BPF program**, generated by
`npf_bpf_comp.c`.  Each criterion (address family, protocol, address
and mask, port range, TCP flags, ICMP type, table) is a fragment of
BPF; fragments are joined as a conjunction, alternatives inside a
group are inverted jumps, and the end of the program is "return 1"
followed by "return 0".  A rule can also carry a pcap-filter(7)
expression, compiled by libpcap.  The BPF used here is NetBSD's
extended form (`bpf_args_t`, `bpf_ctx_t` in `sys/net/bpf.h`):

- a **memory store** that npf fills before the first rule runs
  (`npf_bpf_prepare()`): IP version, layer 4 offset and layer 4
  protocol, so that programs need not parse the IP header again;
- **coprocessor calls**: `NPF_COP_L3` refreshes those words,
  `NPF_COP_TABLE` looks an address up in an npf table.

The kernel validates each program as bpf does, including the memory
words and coprocessor calls it may use (`npf_bpf_validate()`), when the
configuration arrives, and compiles it at the same moment if the bpfjit module is
loaded (`npf_rule_setcode()` calls `bpf_jit_generate()`).  Compilation
happens once per rule, at load time, never per packet; a rule loaded
while bpfjit was absent keeps running in the interpreter until the next
load ([Network interfaces](Network-interfaces#bpf-filters-and-the-jit)).
On ports without a BPF JIT every rule is interpreted.

**Dynamic groups** (`ruleset "name"` in npf.conf) are groups whose rules
are added and removed at run time (`npfctl rule name add`, `rem`,
`rem-id`, `flush`).  Their rules form a priority-ordered linked list,
inspected as a unit: inside it the last match wins unless a rule is
`final`, and any match inside a dynamic group ends the inspection of the
whole rule set.  A
rule is linked in with a producer barrier between filling its next
pointer and publishing it, so a reader in a read section sees either the
old list or the new one.  A removed rule goes to a garbage list and is
freed only after a grace period (`npf_config_sync()`, then
`npf_ruleset_gc()`).

Rules can also match the **owner of the local socket** (`user`, `group`
in npf.conf(5)): the kernel looks the packet's addresses and ports up in
the TCP and UDP tables (`npf_socket.c`) and compares the socket's
credentials (npf.conf(5) gives the rules for combining both).

## Replacing a configuration while packets flow

A configuration (`npf_config_t`, `npf_conf.c`) is one structure that
points to the rule set, the NAT rule set, the table set, the rule
procedures and the default decision.  `npfctl reload` reads npf.conf,
compiles it, and sends the whole description as an nvlist through
`/dev/npf` (`IOC_NPF_LOAD`); the device checks the
`KAUTH_NETWORK_FIREWALL` right on open and on every ioctl.  The kernel
then (`npfctl_load()` in `npf_ctl.c`):

1. **Builds a complete new configuration without any lock**: tables,
   procedures (loading extension modules if needed), NAT policies,
   rules with their validated and compiled BPF.  Any error discards the
   new set; the old one never changed.
2. **Takes `config_lock`** and carries state over from the old
   configuration (`npf_ruleset_reload()`, `npf_tableset_reload()`):
   - dynamic groups of the same name take over the old rule lists, so
     rules added at run time survive a reload;
   - a table that the new file declares **empty** and that exists with
     the same name and type keeps the old table and its entries; a table
     given with entries is replaced;
   - a NAT policy equal to an old one (same type, flags, address, port
     and algorithm, `npf_natpolicy_cmp()`) is inherited, so connections
     translated by it go on unchanged.
3. **Publishes** the new configuration with one release store of
   `npf->config`.  From this instant new readers see the new rules.
4. **Waits for the old readers**: `npf_ebr_full_sync()`, which is
   `pserialize_perform()` ([Reading without locks](Reading-without-locks#pserialize9-short-read-sections)).
   Every packet still inspecting the old rules was inside a read
   section; when the wait returns, none is.
5. **Destroys the old configuration**: rules, their programs and JIT
   code, NAT policies not inherited, tables not kept.

The reader side is only `npf_config_read_enter()` and
`npf_config_read_exit()`, that is `pserialize_read_enter()` and
`pserialize_read_exit()`, around the rule inspection; the accessors read
the configuration pointer with a consume load.  A packet therefore sees
exactly one configuration from start to end of its inspection, never a
mix.

Two kinds of load also replace the connection table: `npfctl flush` (an
empty configuration, default pass, no connections) and `npfctl load`
(a configuration saved with `npfctl save`, with its connections).  For
these, connection tracking is switched off before the wait, so no packet
creates or finds a connection while the tables are swapped; the port
map and interface map are cleared on a flush; then the old connection
table is drained and destroyed (`npf_conn_load()`), and tracking is
switched on again.  An ordinary `reload` keeps every connection.

Run-time changes go through the same lock: adding a table entry or a
dynamic rule takes `config_lock`, changes the live structure in a way
readers can follow (an atomic insert into the hash table, a barrier
before linking a rule), and defers frees until after a grace period.

```mermaid
sequenceDiagram
  %% level: 3. Parent: what happens to one packet (above). Children: none.
  %% code: sys/net/npf/npf_ctl.c npfctl_load; npf_conf.c npf_config_load, npf_config_read_enter; npf_ruleset.c npf_ruleset_reload; npf_tableset.c npf_tableset_reload; npf_os.c npf_ebr_full_sync
  participant U as npfctl reload
  participant K as ioctl, npfctl_load()
  participant P as packets on other CPUs
  U->>K: nvlist: tables, procedures, NAT, rules (BPF)
  K->>K: build new config, validate and JIT, no lock
  P->>P: read section: old config
  K->>K: config_lock: share dynamic rules, keep empty tables, inherit equal NAT policies
  K->>K: release store: npf->config = new
  P->>P: new read sections: new config
  K->>K: pserialize_perform(): wait for old read sections
  P-->>K: last old read section ends
  K->>K: unlock, destroy old config
```

*Level 3 ([diagrams](Diagrams)).  How does a new configuration replace
the old one while packets are inspected?*  The pointer store splits
readers into two groups; the wait lets the old group finish.  Nothing is
freed before it.

## Connections

A **connection** (`npf_conn_t`, `npf_conn.c`) stands for one flow.  It
has two keys, one for the forwards stream (the direction of its first
packet) and one for the backwards stream, and both are entries in the
connection table.  A key (`npf_connkey.c`) packs address length,
protocol, a configurable part, source and destination identifiers
(ports, or the ICMP query id) and both addresses into 32-bit words.
The configurable part holds the interface index and the direction,
included or not by the parameters `state.key.interface` and
`state.key.direction` (both on by default).  For the backwards key the
source and destination are swapped and the direction inverted, so a
reply packet builds the same key as the connection's backwards entry.

`stateful` and `stateful-all` differ in the interface check after the
lookup: a `stateful` connection records the interface and refuses
packets on another one, a `stateful-all` connection does not
(`npf_conn_check()`).  With `state.key.interface` on, the interface is
part of the key anyway; `stateful-all` only makes a connection global
when that parameter is off.

**Lookup without locks.**  The table is a `thmap` (`sys/kern/subr_thmap.c`),
a concurrent radix trie over hashed keys whose reads take no lock and
whose freed nodes wait for a grace period.  A lookup
(`npf_conndb_lookup()`) runs inside a read section, finds the key and
takes a reference on the connection with an atomic increment before
leaving the section.  The reference keeps the connection's memory
alive; whether the connection is still usable is a separate test of its
flags (`CONN_ACTIVE` set, `CONN_EXPIRE` clear).  The protocol state is
updated under the connection's own mutex, `c_lock`.  Inserts and
deletes in the thmap take its internal spin locks at `splsoftnet()`.

**Creation.**  `npf_conn_establish()` takes a connection from a pool
cache (without sleeping; a failure wakes the garbage collector),
initialises the protocol state from the first packet, builds both keys,
holds one reference for the creator and inserts the forwards and then
the backwards key.  If either key is already present, another CPU won
the race for the same flow: the new connection is marked removed and
expired and left for the collector, because references to it may
already exist.  The connection is inserted invisible and becomes active
when the creator releases its reference (`npf_conn_release()`), after
the decision and the NAT entry have been attached.  New connections are
pushed onto a lock-free "new" list; the collector moves them to the list
of all connections.

**Protocol state** (`npf_state.c`, `npf_state_tcp.c`).  The state engine
knows TCP, UDP and ICMP queries; other protocols are filtered without
state.

- TCP has its own state machine (`npf_tcp_fsm[]`), not RFC 793's: npf
  sits between the two ends and sees both directions.  States run from
  SYN-sent through established to the half-closed, closing and
  TIME-WAIT states.  Every packet must also lie in the window of its
  direction, after Guido van Rooij's four bounds for a filter in the
  middle (sequence plus length within the peer's acknowledged window,
  acknowledgement within what the peer sent, minus a tolerance
  `state.tcp.max_ack_win`); window scaling is taken from both SYNs.  A
  packet outside the window is not part of the connection: it falls
  through to the rules.  A reset in TIME-WAIT does not end the
  connection (RFC 1337).
- UDP and ICMP use a three-state machine: new after the first packet,
  established once a packet comes back.

Each state has a timeout, in seconds, set by npf-params(7): TCP new 30,
established 86400, half-closed 21600, closing 10, TIME-WAIT 240;
generic new 30, established 60.

**Garbage collection.**  A worker thread (`npf_worker.c`) calls
`npf_conndb_gc()`.  It moves new connections to the main list, then
scans at most `gc.step` (256) connections from where the last scan
stopped, and unlinks those whose last activity is older than their
state's timeout or that are marked expired: both keys leave the thmap,
the connection goes to a G/C list.  Then it waits for a grace period
(the same `npf_config_sync()` as a reload) so that no lookup can still
be finding it, and destroys every connection on the list whose reference
count has dropped to zero; others wait for the next run.  The interval
adapts: shorter when the scan found expired connections, longer when it
found none, between `gc.interval_min` (50 ms) and `gc.interval_max`
(5 s).

```mermaid
stateDiagram-v2
  %% level: 3. Parent: what happens to one packet (above). Children: none.
  %% code: sys/net/npf/npf_conn.c npf_conn_establish, npf_conn_release, npf_conn_check, npf_conn_expired, npf_conn_remove, npf_conn_destroy; npf_conndb.c npf_conndb_gc, npf_conndb_gc_incr
  [*] --> Inserted: npf_conn_establish, both keys in thmap, refcnt 1
  Inserted --> Removed: key already present (lost race), own key withdrawn
  Inserted --> Active: creator releases, CONN_ACTIVE
  Active --> Active: lookup takes a reference, updates last activity
  Active --> Expired: timeout passed, or explicitly expired
  Expired --> Removed: G/C unlinks both keys
  Removed --> Destroyed: grace period, then refcnt 0
  Destroyed --> [*]
```

*Level 3 ([diagrams](Diagrams)).  When can a connection be found, and
when is it freed?*  Finding needs both keys in the table and the active
flag; freeing needs the keys gone, a grace period past and no reference.
A reference alone does not make a connection usable.

## NAT and port allocation

Translation rules live in a separate rule set, the NAT rule set, with
the same BPF matching; each rule carries a **NAT policy**
(`npf_natpolicy_t`, `npf_nat.c`): outbound (`->`, source rewritten),
inbound (`<-`, destination rewritten), or both (`<->`, two policies).

- **Dynamic** NAT is stateful.  The first packet that matches creates a
  translation entry (`npf_nat_t`) and attaches it to the packet's
  connection; if no stateful rule created one, `npf_do_nat()` creates a
  connection for NAT alone, which is not a pass connection, so the
  replies still need rules that pass them.  The connection is then
  re-keyed with the translated address and port (`npf_conn_setnat()`),
  so replies addressed to the translated side find it.  Later packets in
  either direction are rewritten from the entry: the forwards stream to
  the translation address and port, the backwards stream back to the
  original.
- **Static** NAT is stateless: every packet is rewritten by the policy
  itself, with no connection.  Its algorithms are 1:1 mapping, `netmap`
  (keep the host part, replace the network; also available for dynamic
  NAT) and `npt66` (IPv6 prefix translation, RFC 6296,
  checksum-neutral); static NAT never translates ports.

With several translation addresses (a table, or `ifaddrs(if)` for the
addresses of an interface), dynamic NAT chooses by `ip-hash` (the
default: a hash of source and destination, so one client keeps one
address) or `round-robin`.

**Port allocation** (`npf_portmap.c`) is per translation address: one
bitmap of 65536 bits per address, shared by all policies that use it,
held in a thmap keyed by address.  The bitmap is two-level and
compressed: each of 64 first-level words holds up to five ports inline
and points to a second-level bitmap once more are used.  A port is
chosen at random in `portmap.min_port` to `portmap.max_port` (1024 to
49151, the registered range of RFC 6335) and the search goes upwards
from there to the first free bit, set with an atomic operation.  The
port returns to the map when the connection is destroyed.

Checksums are updated incrementally on rewrite.  On output a packet may
still carry a checksum that the interface was to compute; npf completes
it first (`nbuf_cksum_barrier()`), since a rewritten header would
otherwise be checksummed wrongly by the hardware
([Mbufs](Mbufs#checksum-offload)).

**Application level gateways** can take over connection lookup and
translation for protocols that carry addresses in their payload.  The
tree has one: the ICMP ALG (`npf_alg_icmp.c`), which finds the
connection of an ICMP error from the packet quoted in it and translates
that quoted packet too, so traceroute and path MTU discovery work through
NAT.  ALGs are enabled by `alg "icmp"` in npf.conf.

## Tables

A table (`npf_tableset.c`) is a named set of addresses that rules test
with `NPF_COP_TABLE` and that NAT can use as its address pool.  Four
kinds exist:

| kind | structure | reads | changes |
|---|---|---|---|
| `ipset` | thmap hash of exact addresses | lock-free, inside the read section | at run time |
| `lpm` | longest-prefix-match tree (`lpm.c`) | under the table's mutex | at run time |
| `const` | cdb(5) image built by npfctl | lock-free, immutable | only by replacing the table |
| interface addresses | array filled from the interface | lock-free | by the address hooks |

`ipset` suits large sets of hosts, `lpm` sets of networks, `const` large
fixed lists that should cost little memory.  `npfctl table name add`,
`rem`, `test`, `list`, `flush` work on a live table; `npfctl table name
replace` swaps a whole table under the configuration lock.

## Extensions and logging

A **rule procedure** (`procedure "name" { ... }`, `npf_rproc.c`) is a
list of extension calls applied by rules with `apply "name"`.
Extensions are kernel modules loaded on demand:

- `log` (`npf_ext_log.c`) passes the packet to a cloned `npflog`
  interface with a pflog-compatible header (direction, rule number,
  decision), through `bpf_mtap2()`.  npfd(8) reads that interface with
  libpcap and writes pcap files, `/var/log/npflog0.pcap` by default,
  and reopens them on SIGHUP for newsyslog(8).  Anything that reads bpf can watch it live.
- `normalize` clamps the TCP MSS on SYNs (`max-mss`), raises the IPv4
  TTL (`min-ttl`), clears DF (`no-df`) and randomises the IPv4 ID
  (`random-id`).
- `route` sends the packet out of another interface or via another
  gateway, or sends a copy (`dup-to`).
- `rndblock` drops a share of matching packets, for testing how the
  stack copes with loss.

A procedure attached to a stateful rule stays with the connection, so
it also runs for every later packet of the flow.  Counters for every
decision point (`npfctl stats`) are kept per CPU.

## What a rule author can get wrong

- **The last match wins.**  A broad rule after a narrow one overrides
  it unless the narrow one is `final`.
- **Stateful decides once.**  After a stateful pass, later packets of the
  flow are passed by the connection, not by the rules.  A reload keeps
  connections, and changing a rule's criteria does not expire them
  (npfctl(8)); only removing the NAT policy they use does.  `npfctl
  flush` drops them all, but also leaves an empty configuration that
  passes everything.
- **A stateful rule implies `flags S/SAFR` for TCP**: only a SYN creates
  a connection.  Changing that lets a connection begin in the middle of
  a stream, with a window learnt from whatever packet came first.
- **Rules see packets before npf's own NAT.**  An inbound rule on the
  outside interface must name the public address of a port forward, an
  outbound rule the private source.
- **An empty table in npf.conf is not a cleared table.**  A table
  declared without entries keeps the entries it had before the reload.
- **Interface names are bound late.**  A rule `on wm1` holds a name; it
  matches once an interface of that name exists, and matches nothing
  until then.
- **No match blocks** in any loaded configuration, including packets
  from the host itself, so the `default` group needs rules for the
  loopback interface and for the host's own traffic.
- **`stateful-all` with `state.key.interface` off** lets a reply arrive
  on any interface, which is what asymmetric routing needs and what an
  anti-spoofing policy forbids.

## What npf cannot do

- Filter or keep state for single fragments: everything is reassembled
  first.
- Keep state for protocols other than TCP, UDP and ICMP queries.
- Limit connections or packet rates per rule or per source, queue or
  shape traffic, or proxy TCP handshakes (pf's `max-src-conn`, ALTQ and
  `synproxy` have no counterpart).
- Translate application payloads other than ICMP errors: there is no FTP,
  SIP or PPTP gateway.
- Translate ports in static NAT, or keep state at layer 2; layer 2 rules
  match only addresses, direction, interface and EtherType, and cannot
  use tables or send replies.
- Run several independent instances: the kernel has one npf context.

## Tests

npftest(8) runs the kernel code in user space under rump: rule, table,
state, NAT, connection G/C, BPF, layer 2 and socket-owner tests in
`usr.sbin/npf/npftest/libnpftest`, and it can replay a pcap stream
through the TCP state engine.  `tests/net/npf` runs npf in rump kernels
on virtual networks.

## Source pointers

- Packet path: `sys/net/npf/npf_handler.c`, `npf_inet.c` (parsing,
  checksums, rewriting), `npf_mbuf.c` (nbuf), `npf_os.c` (pfil, the
  device, module glue).
- Rules and BPF: `npf_ruleset.c`, `npf_bpf.c`;
  `usr.sbin/npf/npfctl/npf_bpf_comp.c`, `npf_build.c`, `npf_parse.y`.
- Configuration: `npf_conf.c`, `npf_ctl.c`, `lib/libnpf/npf.c`.
- Connections: `npf_conn.c`, `npf_conndb.c`, `npf_connkey.c`,
  `npf_state.c`, `npf_state_tcp.c`, `npf_worker.c`.
- NAT: `npf_nat.c`, `npf_portmap.c`, `npf_alg.c`, `npf_alg_icmp.c`.
- Tables: `npf_tableset.c`, `lpm.c`, `npf_ifaddr.c`.
- Extensions: `npf_rproc.c`, `npf_ext_*.c`, `if_npflog.c`;
  `usr.sbin/npf/npfd`.
