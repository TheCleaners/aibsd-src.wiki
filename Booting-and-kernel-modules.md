*Part B9, chapter 2 (The kernel: boot and modules) · previous: [The boot loader](The-boot-loader) · [contents](Home) · next: [Debugging the kernel](Debugging-the-kernel)*

# Booting and kernel modules

How code gets into a running NetBSD kernel: linked in, handed over by
the boot loader, or loaded later; when each runs; and how settings
reach it.  The x86 boot path serves as the example; other ports differ
in the loader, not in the kernel's half.

## The problem

A kernel needs some drivers before it can read a disk: the disk
controller, the file system, sometimes a console.  Those can be linked
in (a monolithic kernel), but a general kernel can't link in every
driver for every machine, and modules loaded from disk can't help
before the disk is there.  NetBSD has three answers, and a module can
take any of them:

| Source (`modsrc_t`) | How it got there | When it initializes |
|---|---|---|
| `MODULE_SOURCE_KERNEL` | linked into the kernel; its `modinfo_t` sits in the `modules` link set | at boot, by class (below) |
| `MODULE_SOURCE_BOOT` | the boot loader read the file into memory next to the kernel | at boot, like a built-in one |
| `MODULE_SOURCE_FILESYS` | `modload(8)` or autoload, from `/stand/$ARCH/$VERSION/modules` | when loaded |

The same source file usually serves the first and third: `_MODULE` is
defined only when it is built as a loadable module (`sys/modules/*`),
so `#ifdef _MODULE` marks what only a loaded module does.

A module file names itself through the same link set: its
`link_set_modules` section holds one pointer to its `modinfo_t`
(name, class, required modules), which `module_fetch_info()` reads
after `kobj` has loaded and relocated the file.  That pointer is filled
in by a relocation, so a module whose symbols name the wrong sections
(a tool rewrote the file without renumbering them; see
[CTF](CTF-type-data-for-DTrace#rewriting-an-elf-file-section-indices-are-positional))
yields a garbage `modinfo_t` and is refused.

## From the boot loader to the kernel

1. **The loader** (`sys/arch/i386/stand`: `efiboot`, `biosboot`; how it
   reads the kernel, over the network too, is in
   [The boot loader](The-boot-loader)) reads
   `/boot.cfg`: menu entries, `load=` lines, `consdev`, `default`.
   Each `load=` names a module; `exec.c` finds the file, reads it into
   memory and records it.
2. **Bootinfo.**  Before jumping to the kernel, the loader builds a
   list of tagged records the kernel parses at startup
   (`sys/arch/x86/include/bootinfo.h`).  Modules travel in one
   `btinfo_modulelist` with a `struct bi_modulelist_entry` each: `path`
   (80 bytes), `type` (`BI_MODULE_ELF`, `_IMAGE`, `_RND`, `_FS`), `len`
   and the physical `base`.
3. **Priming.**  Early in the kernel, `module_init_md()`
   (`sys/arch/x86/x86/x86_machdep.c`) walks the list and calls
   `module_prime(name, base, size)` (`kern_module.c`) for each ELF
   module: the image becomes a kernel object (`kobj_load_mem`) queued
   on `module_bootlist` as `MODULE_SOURCE_BOOT`; it is affixed
   (relocated against the kernel) and initialized later.
4. **Initialization by class.**  `main()` (`kern/init_main.c`)
   initializes built-in and primed modules in stages, by `modclass_t`:
   `module_init_class(MODULE_CLASS_SECMODEL)` early, `_BUFQ` before
   autoconfiguration, then in `configure()`
   `module_init_class(MODULE_CLASS_DRIVER)` **before**
   `cpu_configure()` starts matching devices, and
   `module_init_class(MODULE_CLASS_ANY)` after.  A module's required
   modules (the third argument of `MODULE()`) initialize first.

Why the order matters: a driver module whose `MODULE_CMD_INIT` must
prepare something before devices are matched (register a hook, keep
another driver off a device) gets the chance on x86, built in or
boot-loaded.  Some ports start autoconfiguration earlier, which is why
DRM's drivers also call `drm_guarantee_initialized()` from their match
functions.

## Built in vs loaded: what `#ifdef _MODULE` hides

A loadable driver module must register its autoconf tables itself
(`config_init_component()` with the `cfdriver`/`cfattach`/`cfdata`
from its own `ioconf.c`); built in, `config(1)` compiled them into the
kernel's tables.  So the `MODULE_CMD_INIT` case typically has an
`#ifdef _MODULE` block, and **anything else placed in that block
silently doesn't run in a built-in kernel**.  Example: virtiogpu keeps
genfb off virtio-vga's PCI function (`linux_virtio_evict`); done only
under `_MODULE`, a kernel with virtiogpu built in let genfb take the
function at boot, and virtio(4), hence virtiogpu, never attached.  The
fix does the exclusion in both cases.

## How driver modules load themselves

Two mechanisms bring a driver module in without `modload`; they act at
different points and are worth keeping apart.

**Attaching once loaded: interface attributes.**  A device that can
have children of some kind offers an **interface attribute** (iattr)
and calls `config_found(self, aux, print, CFARGS(.iattr = "name"))`
for each child it finds; a driver's configuration line names the iattr
it attaches at (`foo* at name?`).  A module carries such lines in its
`ioconf`.  When the module initializes, `config_init_component()`
adds its `cfdriver`, `cfattach` and `cfdata` to the kernel's tables and
rescans the devices offering that iattr, so the new driver attaches
under every one already present.  This is attaching, not loading:
something must have loaded the module first.  The module's
`ioconf.c` is generated from its `.ioconf`, which includes the
`files.*` the driver is declared in; a change to those `files.*`
alone does not regenerate it ([Backlog](Backlog#build-tooling)), and a
module built with a stale `ioconf.c` loads, registers nothing and
never attaches.

**Loading by name: `module_autoload()`.**  Subsystems that meet a name
they cannot serve ask for the module of that name
(`module_autoload(name, class)`, `kern_module.c`; off with `sysctl -w
kern.module.autoload=0`), which loads
`/stand/$ARCH/$VERSION/modules/<name>/<name>.kmod`.  The callers say
where names come from:

| Where | Name |
|---|---|
| opening a device node whose major has no driver (`spec_open()`, `miscfs/specfs/spec_vnops.c`) | the device switch's name for that major (`conf/majors`, `cdevsw_getname()`) |
| `ifconfig name0 create` (`net/if.c`) | `if_` and the interface type (`if_vlan`) |
| `exec` of an unknown format, old system calls (`kern_exec.c`, `kern_syscall.c`) | the compat or exec module |
| crypto, NPF, dm(4) targets, bufq strategies | the algorithm, extension, target or strategy |

An autoloaded module is marked so, and the module thread unloads it
again after a while if nothing uses it (`MODULE_CMD_AUTOUNLOAD`, which
a module may refuse).

**The hazard: two modules for one name or one set of symbols.**  The
device-switch name for a major is fixed in `conf/majors` and shared by
whatever drivers may provide it (`drm` for major 180, provided by
`drmkms`).  If a module named after it exists but is not the module
that should serve it, an open before the right one has registered its
device switch loads the wrong one.  And modules defining the same
global symbols cannot both be loaded: the second fails to link.  The
first-generation DRM drivers were such a case: a module named `drm`,
attaching at the `drm` iattr every framebuffer driver (genfb, vga,
radeonfb, machfb, ...) offered, and defining `drm_open`, `drm_ioctl`
and the rest, the same symbols as `drmkms`.  Once it was in the
kernel, `drmkms` and every KMS driver failed to load.  They are
removed, along with the iattr, so the name and the symbols have one
owner.  The rule: a module's name, its device-switch names and its
global symbols must not collide with another module's, unless the two
are meant to be alternatives and never loaded together.

## Loading a module, step by step

Loading, unloading and autoconfiguration exclude each other under
`kernconfig_lock`; its holder may take it again, since a module's
initialisation may load another module (`kern_module.c`).
`module_do_load()` looks for the module among the disabled built-in
ones, then among those the boot loader brought, then in the file
system; reads and maps the object; checks version, name and class;
loads the modules it requires, by recursion, with a list of pending
names to detect circles; binds symbols; merges properties; creates its
sysctl nodes and event counters; calls `MODULE_CMD_INIT`; and puts it
on the active list with a reference on each module it requires.

**Two stages of linking** (`subr_kobj.c`).  `kobj_load()` maps the
sections and resolves the references within the module;
`kobj_affix()` resolves those to the kernel and to other modules, adds
the symbols to ksyms, and only then makes text executable and
read-only.  The required modules are loaded between the two, since
their symbols must exist first.

**Unloading asks the module**: `MODULE_CMD_FINI` may refuse.
Autoloaded modules that have been idle for a while are asked by a
thread with `MODULE_CMD_AUTOUNLOAD`; a module that answers `ENOTTY`, as
one that does not know the command does, stays loaded unless
`kern.module.autounload_unsafe` is set.

## Settings for modules: properties

`MODULE_CMD_INIT` receives a proplib dictionary (`void *arg`), or
`NULL`:

- `modload -s key=value` / `-b key=true` / `-i key=42` builds it
  (`modload(8)`).
- From the boot loader (aiBSD): `load=drmkms console=wscons
  video=1280x800` in `boot.cfg`, or the same at the boot prompt.
  - The loader keeps the words after the module name and emits one
    `BI_MODULE_PROPS` record (type `0x05`) per word right after the
    module's own record; `path` carries `key=value` (at most 79
    characters).  Adding a record type keeps `bi_modulelist_entry`'s
    layout, so older kernels skip the records.
  - `module_init_md()` hands each to `module_prime_prop()`, which
    attaches it to the module primed just before: `key` alone becomes
    boolean true, `key=value` a string.  They wait in a dictionary
    keyed by module name.
  - When a boot module initializes without other properties,
    `module_do_load()` passes them to `MODULE_CMD_INIT`, the same
    dictionary `modload -s` would give.  `boot -v` logs each:
    `module drmkms: boot property video=1280x800`.
  - An older loader opens the file by the path up to the first blank,
    so the module still loads and the properties are ignored.
    Multiboot (Xen) passes the whole `load=` line as the module's
    command line, so the multiboot code skips the property records.

What a module does with them is its own business; DRM maps them onto
its Linux module parameters (next section).

## Linux module parameters

Linux code declares tunables with `module_param(name, type, perm)` and
reads them as plain variables; on Linux they appear under
`/sys/module/<module>/parameters/`.  In the compat layer
(`drm2/include/linux/moduleparam.h`) each declaration adds an entry to
the `linux_module_param_info` link set, and `drm_sysctl.c` turns the
set into sysctl nodes under `hw.drm2`: writable if the permission has
the owner-write bit.  `module_param_string()` is a real string buffer
(`MTYPE_string` with a size).  drmkms sets the parameters from its
module properties at init (`drm_sysctl_apply()`), so any DRM parameter
is also a `boot.cfg` setting; NetBSD-side names come first (`console=`
maps to DRM's `active`).

Driver modules have parameters of their own (amdgpu has about a
hundred).  Each parameter records its module, and a driver's appear
under `hw.drm2.<module>` by Linux's name (`hw.drm2.amdgpu.dc`); the
driver module registers them and applies its properties before its
init runs, so `load=amdgpu dc=1` works like `amdgpu.dc=1` on Linux's
command line.

A sysctl write normally just stores the value, and Linux code reads
the variable when it next looks.  Where that is too late (`video=`,
read when connectors are set up), writable nodes have a handler that
reports the write to drmkms (`drm_sysctl_changed()`), which acts on it.

## What loadable modules ask of the kernel's symbols

A module is not linked against the kernel.  It is a relocatable
object: `bsd.kmodule.mk` links its objects with `ld -r` into one
`.kmod` with its undefined references still open, and `kobj`
(`sys/kern/subr_kobj.c`) resolves them when the module loads, by name,
against the running kernel's symbol table (`kobj_sym_lookup()` calls
`ksyms_getval_unlocked()`; the table is the kernel's own ELF symbol
table, which the boot loader hands over).  Three rules follow.

- **Every global symbol is interface.**  NetBSD has no export list:
  a module may call any function or use any variable with external
  linkage, and an unresolved name is found only at `modload` time.
  Making a symbol `static`, renaming it, or letting the toolchain drop
  it changes the module interface, whatever the kernel itself uses.
- **Link sets must survive the compiler.**  A link set entry
  (`__link_set_add_*` in `sys/sys/cdefs_elf.h`) is a `static` pointer
  in a section named `link_set_<set>` that nothing references by name;
  the kernel walks the section between the linker-made symbols
  `__start_link_set_<set>` and `__stop_link_set_<set>`.  The entries
  are marked `__used` so the compiler keeps them.
- **A module's link-set bounds belong inside the set's section.**  A
  module is a relocatable (`-r`) link, and the loader places each of
  its sections separately.  Modules with `MKLDSCRIPT=yes` (the DRM
  ones) get a generated linker script (`sys/conf/mkldscript.sh`) that
  defines the bounds themselves (the loader leaves bounds a module
  defines alone).  Written *between* output sections of a `-r`
  link, a bound has no section of its own, and the linkers
  disagree about where it goes: GNU ld attaches it to the section that
  follows (the start is offset 0 of the set), lld to the section
  before (the start is that section's end, nowhere near the set once
  the loader has placed the sections).  The script therefore defines
  each set's bounds **inside the set's own output section**, where both
  linkers make them relative to it.  (clang links modules with lld
  through the compiler driver; the kernel itself is linked with
  `${LD}`, GNU ld.)  A symbol assignment between the sections of a
  relocatable link is not portable across linkers.
- **Without a script, neither linker defines the bounds** in a `-r`
  link (the linker makes `__start_`/`__stop_` symbols in a final link
  only): they stay undefined in the `.kmod`.  So the loader defines
  them: `kobj_linkset_bounds()` (`sys/kern/subr_kobj.c`), run by
  `kobj_load` before symbols are checked and relocations applied, gives
  every undefined `__start_link_set_<set>` and `__stop_link_set_<set>`
  whose `link_set_<set>` section the module carries the address of that
  section as it was placed, and its end.  The bounds become **local**
  symbols -- `__link_set_decl()` declares them hidden, so they are the
  module's own, and no other module can find them in the kernel's
  symbol tables.  A module **without** the section keeps the bounds
  undefined, and `kobj_checksyms()` resolves them against the kernel's
  set of the same name; dtrace_sdt relies on that on purpose (it walks
  the kernel's SDT sets).  `__link_set_decl()` declares the end bound
  weak, so for that case the loader makes it global, to resolve (or
  fail the load) as the start does.  A set spread over two sections
  that both have contents (same name, different flags, kept apart in a
  relocatable link) has no single pair of bounds, and the load fails;
  neither linker produces one.  The approach is FreeBSD's
  (`link_elf_fix_link_set`).  `tests/modules/t_linkset` loads a module
  with a set of its own, a set the kernel also has, and a reference to
  a set only the kernel has.
- **GOT references are relaxed.**  A module has no global offset
  table, but on aarch64 the compiler reaches a weak symbol through one
  even when the symbol is defined, as the end of a link set is
  (`adrp x0, :got:sym; ldr x0, [x0, #:got_lo12:sym]`).  The loader
  relaxes the pair as the static linker does
  (`sys/arch/aarch64/aarch64/kobj_machdep.c`): the `adrp`
  (`R_AARCH64_ADR_GOT_PAGE`) is pointed at the symbol's own page, and
  the `ldr` (`R_AARCH64_LD64_GOT_LO12_NC`) becomes an `add` of its low
  twelve bits.  A symbol that did not resolve cannot be relaxed (it
  would need a GOT entry holding zero) and fails the load.
- **Calls must reach the kernel.**  On riscv64 module code calls the
  kernel through `auipc`+`jalr` pairs (`R_RISCV_CALL`), which reach
  +-2 GiB, so modules are not allocated from `kernel_map`, which spans
  far more.  `module_map` is a 512 MiB window at the start of the
  kernel's virtual address space, set up by `cpu_startup` before
  `kernel_map`, inside the root page-table entry that maps the kernel:
  every pmap copies that entry when it is created, so page tables made
  later for modules are seen in every address space, and a
  compile-time and a boot-time check keep the window inside it.
  A stale access to an unloaded module's memory faults: resolved
  against `kernel_map`, the fault meets the entry `uvm_km_bootstrap`
  reserves for the kernel image, which has neither object nor amap, so
  `uvm_fault` fails it with `EFAULT`, on every port with such a window
  (`tests/modules/t_modmap` checks this and the window's reach).
  `kobj_reloc` refuses a `R_RISCV_CALL`, `R_RISCV_CALL_PLT` or
  `R_RISCV_PCREL_HI20` offset outside the `auipc` reach (with the
  `+0x800` rounding of the high and low pair) instead of patching in a
  wrapped value (aiBSD).
- **CTF is made per object.**  Each object is converted
  (`COMPILE_CTFCONVERT` in `sys/conf/Makefile.kern.inc`) and the
  results merged over the linked kernel (`SYSTEM_CTFMERGE`) or module
  (`bsd.kmodule.mk`); see [CTF](CTF-type-data-for-DTrace).

These are the constraints link-time optimization (LTO) of the kernel
has to keep (Roadmap T4).  LTO sees the whole kernel and removes or
internalizes what the kernel does not reference, so it must be told
that every global symbol is used from outside: a list of them, made
from the objects before the LTO link.  Symbols referenced only from
assembly or the linker script need the same marking link set entries
already have.  After LTO, per-object CTF describes code that no longer
exists in that shape, so CTF has to be made from the linked kernel's
debug information instead.  Modules stay relocatable links, each
optimized on its own; LTO across a module and the kernel is not
possible, since they are linked at different times.  And inlining
removes function boundaries, which costs `fbt` probe points.

## Try it

- `modstat` lists modules with their source (`builtin`, `boot`,
  `filesys`) and references.
- `boot -v` from the boot prompt, then `dmesg | grep 'boot property'`.
- `modload -s key=value <module>`; `sysctl hw.drm2`.
- A panic inside a module names it as `module:function+offset`;
  [Debugging the kernel](Debugging-the-kernel#from-an-address-to-a-source-line)
  turns that into a source line with the module's own `.kmod` file.

## Source pointers

`sys/arch/i386/stand/lib/exec.c` (`module_add`, `module_path`,
`module_args`, property records), `sys/arch/x86/include/bootinfo.h`,
`sys/arch/x86/x86/x86_machdep.c` (`module_init_md`),
`sys/kern/kern_module.c` (`module_prime`, `module_prime_prop`,
`module_do_load`, `module_init_class`), `sys/kern/subr_kobj.c`
(`kobj_sym_lookup`), `sys/kern/kern_ksyms.c`, `sys/sys/cdefs_elf.h`
(link sets), `share/mk/bsd.kmodule.mk`, `sys/kern/init_main.c`
(`configure`), `drm2/drm/drm_sysctl.c`, `drm2/drm/drm_module.c`;
`boot.cfg(5)`, `boot(8)`, `modload(8)`, `module(9)`.
