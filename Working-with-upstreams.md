# Working with upstreams

*Part VII of the [system development guide](Home).*

NetBSD and Linux do not accept AI-generated code, so aiBSD does not
send them patches.  It does send **bug reports** for problems it finds
in their code.

## Before reporting

- **Verify against current upstream.**  Several candidates found by
  diffing NetBSD's 5.6-era DRM turned out fixed, unreachable or
  trivial in Linux 7.3.7; only one held up, and it was NetBSD's.  Read
  the current code and every call site before writing anything.
- **Check reachability.**  An affected helper is only a real bug if a
  built caller reaches it; say which callers are affected and which are
  not (e.g. the interval-tree report notes that `drm_mm` and i915
  userptr use other code paths on NetBSD).
- **Say how it was found**: by code reading, or reproduced, and on
  what.

## Writing the report

- Describe the fix in words rather than sending a patch; a one-line
  configuration flag is fine to quote.
- Disclose that the problem was found with AI assistance.
- Keep drafts outside the tree (they are not committed); a
  maintainer submits them.

## Where

**Security problems** go privately to the security officer
(security-officer@NetBSD.org), never to the public bug database, and
are not described in public (commits, this wiki) until NetBSD has
fixed them or agreed to disclosure.

- NetBSD: `send-pr(1)` or the web form at gnats.netbsd.org (categories
  such as `kern`, `toolchain`).
- Linux DRM: the freedesktop.org GitLab issue tracker of the relevant
  driver, or the dri-devel mailing list.

## Tracking upstream NetBSD

aiBSD's `trunk` is a mirror of NetBSD's (the official git mirror on
GitHub), and aiBSD work lives on branches merged from it.  Sync
regularly:

1. Fast-forward the fork's `trunk` to NetBSD's — on GitHub with its
   "Sync fork" button or `gh repo sync`, or locally from an `upstream`
   remote.  Never with `--force` or "Discard commits", which would
   throw away anything committed to `trunk`.
2. Fetch, and list the new upstream commits touching what aiBSD has
   rewritten (`sys/external/bsd/drm2`, `common`, the drmkms modules,
   `tests/dev/drm`, set lists): each needs a decision — port, adapt or
   drop (changes to NetBSD's old 5.6 `dist/` are dropped).
3. Merge `trunk` into the working branches.

Once aiBSD commits land on `trunk` itself, fast-forwarding stops being
possible for good; from then on NetBSD's `trunk` is merged into ours.

## Reports so far

| Draft | Upstream | Summary |
|---|---|---|
| `netbsd-pr-drm2-str_has_prefix.txt` | NetBSD | compat `str_has_prefix` returns the inverted result; named TV modes never match |
| `netbsd-pr-tools-mpfr-clang.txt` | NetBSD | `build.sh tools` fails in MPFR configure with clang on glibc hosts |
| `netbsd-pr-drm2-interval_tree.txt` | NetBSD | compat interval-tree queries miss overlapping intervals; affects radeon/amdgpu GPU VA overlap checks |
| `netbsd-pr-drm2-linux_xa.txt` | NetBSD | compat `xa_store` on an existing key corrupts the tree; `xa_find_after`, `xa_alloc` edge cases |
| `netbsd-pr-drm2-linux_dma_fence.txt` | NetBSD | `dma_fence_wait_any_timeout` checks past the end of the array; a `KASSERT` tests a bit number as a mask |
| `netbsd-pr-drm2-dma_fence_array.txt` | NetBSD | fence-array member callback asserts the wrong lock (DIAGNOSTIC panic); racy pending count; truncated context |
| `netbsd-pr-rumpuser_dl-strtab-overflow.txt` | NetBSD | heap overflow in every `rump_init()` copying symbol names; unneeded `<sys/evcnt.h>` breaks non-NetBSD hosts |
| `netbsd-pr-drm2-dma_buf-release.txt` | NetBSD | dma-buf exporters' `release` never called: every PRIME export leaks its GEM object |
| `netbsd-pr-rump-kthread_join-uaf.txt` | NetBSD | rump's `kthread_join()` reads the lwp after `kthread_exit()` freed it; rare hangs |
| `netbsd-security-drm2-sync_file_get_fence.txt` | NetBSD (security officer) | `sync_file_get_fence()` took any descriptor's data as a sync file; fixed upstream (PR kern/61098) |
| `netbsd-pr-drm2-kfifo-ratelimit.txt` | NetBSD | compat `kfifo_in` cannot fill an empty FIFO; `ratelimit_state_init` divides by zero below one second (latent) |
| `netbsd-pr-uao_dropswap_range.txt` | NetBSD | `uao_dropswap_range` leaves freed swap slots in the array of small anonymous objects (not reachable from tmpfs or memfd) |
| `netbsd-pr-uvm_obj_wirepages-dropswap.txt` | NetBSD | `uvm_obj_wirepages` frees the swap slots of the wrong pages (data loss) |
| `netbsd-pr-virtio-queue-enable-zero.txt` | NetBSD | virtio_pci writes 0 to `queue_enable` when freeing a queue, which virtio 1.0 forbids |
| `netbsd-pr-tests-net-httpd-reverse-dns.txt` | NetBSD | the network tests' httpd does reverse DNS; on machines with name servers the fetch times out (`mtudisc6_basic`, `ipforwarding_fastforward_v6`) |
| `netbsd-pr-librumpclient-longjmp-stale-respwait.txt` | NetBSD | a signal handler that longjmps out of a rumphijack'd syscall leaves a stale wait record; the next syscall crashes |
| `linux-drm-drm_memcpy_from_wc-tail.txt` | Linux DRM | `memcpy_fallback()` (drm_cache) copies a full bounce buffer for the tail |
| `netbsd-pr-drm2-pci_iomap-bars.txt` | NetBSD | `pci_iounmap` unmaps the whole BAR (i915 maps 2 MiB of 16) and teardown unmaps it again; the upper half of a 64-bit BAR is probed as a BAR |
| `netbsd-pr-drm2-idr-null-entries.txt` | NetBSD | `idr_for_each`/`idr_get_next` do not skip NULL entries as Linux does (latent upstream; panicked vgem) |
| `netbsd-pr-libm-acos-near-one.txt` | NetBSD | x87 `acos` (i386/amd64) loses up to ~2^18 ulp near 1: `1 - x*x` cancels; `(1 - x)(1 + x)` fixes it (as glibc did in 2012) |
| `linux-drm-ast-dp-relicense.txt` | Linux DRM | request (as a patch for acks) to dual-license ast's two GPL-only DisplayPort files `GPL-2.0 OR MIT`, like the rest of ast |

### Relicensing requests

A GPL-only file in an otherwise permissive driver blocks a GPL-free
build.  Asking costs little: the change is one SPDX line per file, sent
as a patch on which every copyright holder of non-trivial changes
replies with Acked-by (find them with `git log` on the file; tree-wide
mechanical changes are usually not counted).  Point out history that
helps: code ported from permissively licensed sources, or a GPL tag
added only by the 2017 SPDX cleanup to a file that had no notice.  Have
a fallback ready (a clean-room replacement from a permissive source, or
a stub) in case anyone declines.  Linux's rules for tool-assisted
contributions apply (`Documentation/process/coding-assistants.rst`): no
Signed-off-by from the tool, and say what the tool did.

## Local changes to imported code

Imported code (`dist/` directories) is kept pristine where possible.
How an import is made, and how its build files are generated from
upstream's build system, is in
[Importing upstream projects](Importing-upstream-projects).
Where it must change, the change is made in place and written as the
code it would be upstream, so NetBSD or the original project could take
it unchanged:

- **No labels.**  Comments say what the code does and why, never who
  changed it: no `aiBSD:` tags (NetBSD does not label its own code
  "NetBSD:").  Copyright lines naming the aiBSD contributors are
  attribution and stay.
- **No aiBSD macro.**  Nothing defines `__aiBSD__`; a local change is
  unconditional, not hidden behind an `#ifdef`.
- **One commit per change**, its message saying what and why.

Which changes are local is recorded outside the code:
`git log -- <dir>/dist` lists them, and the import's `README.aibsd`
names the import's version and summarizes what differs and why.  To
see the whole difference, diff `dist/` against the imported commit the
README names.

A local change to imported code that depends on an interface only this
tree has (a libc function, an auxiliary vector entry) stays local until
the interface is in NetBSD: the imported project's maintainers test
against released NetBSD, and a change naming an interface NetBSD lacks
would not build there.  Offer the interface to NetBSD first, the
import's change after.

### Configure results kept in the tree

Packages under `external/` that use autoconf are not configured during
the build.  Their `config.h` (and files like libstdc++'s
`c++config.h`, GCC's `auto-host.h`) were generated once, on a NetBSD of
the time, and are committed, often one per architecture.  They record
what libc lacked then, and the packages act on it: with
`HAVE_SECURE_GETENV` unset, a package defines its own `secure_getenv`;
with `HAVE_DECL_FPUTS_UNLOCKED` 0, gnulib's `unlocked-io.h` declares
the function or defines a macro over the name.  Once libc gains the
function, those definitions clash with libc's declaration, or quietly
shadow it.

So adding a function to libc includes a search of the kept configure
results for its `HAVE_*` and `HAVE_DECL_*` names (`grep -rl
HAVE_SECURE_GETENV external/`, for every architecture's copy) and
updating them as configure would now answer.  Change only what the new
function settles: a `HAVE_DECL_*` flag says the declaration exists; the
package's separate `HAVE_*` function check decides whether it calls it.
Packages built with their own make files sometimes pass the answer on
the command line instead (`-DHAVE_SECURE_GETENV` in a `Makefile`).

**Measuring them again.**  Kept results are a snapshot, so when libc
grows they are measured again, not edited from memory: run the
configure step of each consumer (the package's `configure`, or CMake
for LLVM's runtimes) against the new sysroot, once before and once
after the change, and diff the list of "no" answers (for CMake, the
`HAVE_*` entries of `CMakeCache.txt`).  Functions newly found are the
expected effect and say which kept files to update; anything newly
failing is a regression to explain before going on.  Two traps make
such diffs lie:

- **New headers need the new libc at run time.**  configure compiles
  *and runs* test programs.  Headers can refer to new libc symbols
  without any new function being called: the `<ctype.h>` macros read
  `_lc_thread_locales` ([Locales in libc](Locales-in-libc#the-fast-paths-in-public-headers)),
  which in an executable becomes a COPY relocation against libc.  A
  test built with the new headers and run against the old libc fails
  to start, and configure reports something unrelated missing
  ("ANSI C header files... no").  Run probes against the libc that
  matches the headers.
- **Use the same shell for both runs.**  NetBSD's `/bin/sh` has no
  `+=`; libtool's configure tests for it and uses it only as a speed-up,
  but the answer differs between shells.  Set the same `CONFIG_SHELL`
  for the before and after runs, or the diff shows shell differences
  as configuration changes.

## Numbers a fork adds

System call numbers, `_SC_*`/`_PC_*` names and shared library minors
are allocated from spaces NetBSD owns
([Numbered ABI spaces](Numbered-ABI-spaces)).  A fork that adds an
interface before NetBSD has it takes numbers NetBSD does not know
about, and NetBSD's next addition may take the same number with
another meaning.  The rule:

1. **Take the next free number** upstream, as NetBSD itself would: the
   next system call after the last one in `syscalls.master` (and the
   same in netbsd32's master), the next `_SC_*` value, the next library
   minor.  Where another system already defined the number for the
   same meaning, take that instead: the auxiliary vector's `AT_HWCAP`
   (16) and `AT_HWCAP2` (26) are Linux's numbers.
2. **Record it in the commit message**: which numbers and versions the
   commit takes, and that they move if upstream takes them first.
3. **At every upstream sync, check for clashes** before merging: did
   NetBSD's `syscalls.master`, `sys/sys/unistd.h`, the `AT_*` tags in
   `sys/sys/exec_elf.h` or a `shlib_version` we changed gain entries in
   the same place?  `git diff` of those files
   between the previous and the new upstream commit shows it; a merge
   conflict in `syscalls.master` or `unistd.h` is the usual signal, but
   a clean merge can still give two names one number, so look.
4. **If upstream took a number, ours moves.**  NetBSD's numbering wins,
   because NetBSD's binaries already carry it.  Renumber ours to the
   next free value after upstream's, regenerate the tables, and bump
   the library minors past upstream's.  While nothing of ours has been
   released, only locally built programs carry the old number, and
   they need rebuilding (static ones and anything calling the
   function; dynamically linked programs that reach it only through
   libc pick up the new number with the new libc).

Once releases exist, a clash can no longer be fixed by moving: our
released binaries carry the old number.  Then the old meaning must
stay reachable the way NetBSD keeps its own old calls: our call moves
to a new number, and the old one is answered by a compat entry that
recognises our binaries (for example by their ELF note), next to
NetBSD's meaning for everyone else.  Avoiding that is the point of
checking at every sync, and of offering such interfaces to NetBSD early
so that the number is allocated upstream.

## Changing the NetBSD core

aiBSD changes NetBSD's core when a gap would cripple what users get
(see the [plan's core changes](Plan-files-mmap-memory-and-attach#core-changes-planned)).
Such changes are kept small and in separate commits — new files and
hooks rather than rewrites — so that merging NetBSD's trunk stays easy
and each change can be offered to NetBSD on its own.  Upstream churn in
the files concerned is worth checking first (`git log --since` on
trunk): `sys/arch/x86/x86/pmap.c`, for instance, changed three times in
three years.
