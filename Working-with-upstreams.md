*Part F, chapter 1 (Working with upstreams) · previous: [Models of kernel protocols](Models-of-kernel-protocols) · [contents](Home)*

# Working with upstreams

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

aiBSD's `trunk` carries its own commits, so NetBSD's development
arrives as merges: NetBSD's `trunk` (from its official git mirror) is
fetched and merged into aiBSD's, regularly, so that each merge stays
small.  Never with `--force` or a "discard commits" sync, which would
throw away aiBSD's history.  Before merging, list the new upstream
commits that touch what aiBSD has rewritten (`sys/external/bsd/drm2`,
`common`, the drmkms modules, `tests/dev/drm`, set lists): each needs a
decision -- take, adapt or drop (changes to NetBSD's old 5.6 DRM
`dist/` are dropped).  The X sources (xsrc) are tracked the same way.

## Local changes to imported code

Imported code (`dist/` directories) is kept pristine where possible.
How an import is made, and how its build files are generated from
upstream's build system, is in
[Importing upstream projects](Importing-upstream-projects).
Projects imported with `tools/import` (Linux DRM, LLVM and
compiler-rt, Mesa) never change `dist/`: their local changes are glue
outside it
([Importing upstream projects](Importing-upstream-projects#local-changes-glue-outside-dist)).
In the other imports, a change that must be made is made in place.
Either way it is written as the code it would be upstream, so NetBSD
or the original project could take it unchanged:

- **No labels.**  Comments say what the code does and why, never who
  changed it: no `aiBSD:` tags (NetBSD does not label its own code
  "NetBSD:").  Copyright lines naming the aiBSD contributors are
  attribution and stay.
- **No aiBSD macro.**  Nothing defines `__aiBSD__`; a local change is
  unconditional, not hidden behind an `#ifdef`.
- **One commit per change**, its message saying what and why.

Which changes are local is recorded outside the code: the import's
`README.aibsd` names the import's version and summarizes what differs
and why.  For an import changed in place, `git log -- <dir>/dist`
lists the changes, and a diff of `dist/` against the imported commit
the README names shows them whole; for a `tools/import` project the
glue files are the whole difference.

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
