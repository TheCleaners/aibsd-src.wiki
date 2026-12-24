*Appendix · [Glossary](Glossary) · [Further reading](Further-reading) · [Diagrams](Diagrams) · [contents](Home)*

# Source map: what is where, and what was verified

Facts learned by reading NetBSD's sources while doing the DRM work,
recorded with where they live, so they can be found again without
rereading the code.  Line numbers drift: search for the function name.
Each entry says what to look at and what we confirmed there.  Entries
marked **(gotcha)** caused a bug or a wasted hour.

## Kernel core (`sys/kern`, `sys/sys`)

### Processes, threads, exit

- **`kern/kern_exit.c`, `exit1()`** — order: sets `PS_WEXIT` and stops
  the other LWPs; **`fd_free()`** (files closed, drivers' `close` run);
  then `p_xexit`/`p_xsig` recorded; then `lwp_finispecific()` and
  `proc_finispecific()` (specificdata destructors).  **(gotcha)** close
  at exit cannot see the exit signal yet.
- **`kern/kern_lwp.c`, `lwp_free()`** — runs `lwp_finispecific()` for
  LWPs other than the last.
- **`kern/kern_kthread.c`** — `kthread_create()` sets `LP_MUSTJOIN` for
  `KTHREAD_MUSTJOIN`; `kthread_exit()` waits (on `kthread_cv`, through
  `l_private`) until the joiner arrives; `kthread_join()` hands the
  thread a pointer to a local `exited` flag and waits for it, never
  touching the LWP afterwards.  Exiting otherwise frees the LWP.
- **`sys/lwp.h`** — `LP_MUSTJOIN`, `LW_SYSTEM`, `l_nopreempt`, `l_name`,
  `l_private`; `curlwp` is `curcpu()->ci_curlwp` (rump overrides it).

### Descriptors and files

- **`sys/file.h`** — `struct file` (`f_ops`, `f_flag`, `f_type`,
  `f_data` = `f_undata.fd_data`), `struct fileops` (`fo_read`,
  `fo_write`, `fo_ioctl`, `fo_fcntl`, `fo_poll`, `fo_stat`, `fo_close`,
  `fo_kqfilter`, `fo_restart`, `fo_mmap`, ...), defaults
  `fnullop_fcntl/poll/kqfilter/restart`, `fbadop_*`; `DTYPE_MISC`;
  `FOF_UPDATE_OFFSET`.
- **`kern/kern_descrip.c`** — `fd_alloc(p, want, &fd)` reserves a
  number only; `fd_allocfile(&fp, &fd)` a number **and** a `file_t`
  (from a private pool: no public way to get just a `file_t`);
  `fd_affix(p, fp, fd)` installs; `fd_abort(p, fp, fd)` (fp may be
  NULL) gives a reservation back; `fd_getfile(fd)`/`fd_putfile(fd)`
  hold a descriptor; **`fd_close(fd)` must be called with the
  descriptor held by `fd_getfile`** and releases that hold (gotcha);
  `fd_set_exclose(l, fd, on)`; `fd_clone()` for cloning devices;
  `fd_copy()` leaves close-on-fork descriptors out of a fork's copy,
  `fd_copy_unshare()` keeps them for exec or `close_range` unsharing
  (`kern/kern_fork.c`: a `CLONE_FILES` clone shares the table instead,
  test `tests/lib/libc/sys/t_clone.c`).
- **`kern/sys_generic.c`, `sys_ioctl()`** — copies `IOC_IN` arguments
  into a kernel buffer, zeroes `IOC_OUT` ones, and for `IOC_VOID`
  commands stores the user's argument itself in the buffer
  (`*(void **)data = SCARG(uap, data)`); handles `FIONBIO` in
  `fp->f_flag` (`FNONBLOCK`) and passes it on.
- **`uvm/uvm_extern.h`** — `VMSPACE_IS_KERNEL_P(vm)`;
  `VM_MAXUSER_ADDRESS` bounds user addresses.

### specificdata

- **`kern/subr_specificdata.c`** — `specificdata_setspecific()`
  `ASSERT_SLEEPABLE()`s and may `kmem_zalloc(KM_SLEEP)` to grow the
  table; `specificdata_getspecific()` takes the container's adaptive
  mutex (so `proc_getspecific()` cannot be used with a spin lock
  held); `specificdata_key_delete()` runs the destructor for the key in
  **every** container (module unload cleans up all instances).
- **`kern/subr_lwp_specificdata.c`** — `lwp_getspecific()` uses the
  *unlocked* getter: safe in any context for the current LWP.
- **`kern/kern_proc.c`** — `proc_getspecific/setspecific`,
  `proc_finispecific()`.

### System calls and numbered ABIs

- **`kern/syscalls.master`** — every system call by number;
  `kern/Makefile` runs `makesyscalls.sh syscalls.conf syscalls.master`
  to regenerate `init_sysent.c`, `syscalls.c`, `systrace_args.c`,
  `syscalls_autoload.c`, `sys/syscall.h`, `sys/syscallargs.h` and the
  rump tables (`rump_syscalls.c`, `rump_syscalls.h`, `rump.sysmap`).
- **`compat/netbsd32/syscalls.master`** — the same numbers for 32-bit
  programs; tables through `share/mk/bsd.syscall.mk`.
- **`kern/kern_syscall.c`** — `sys_nomodule` (autoload, `ERESTART`),
  `syscall_establish`/`disestablish`; `kern/kern_stub.c`, `sys_nosys`
  (`SIGSYS`, `ENOSYS`).
- **`lib/libc/sys/Makefile.inc`** (top of the tree) — stub lists
  `ASM`, `WEAKASM`, `NOERR`; **`lib/libc/compat/sys/`** — old symbols
  (`compat_dup3.c`, `compat_select.c`) for old dynamic binaries.
- **`sys/unistd.h`** — `_SC_*`, `_PC_*` and `_POSIX_*` option macros;
  `lib/libc/gen/sysconf.c` answers fixed options with the macro;
  `tests/lib/libc/gen/t_sysconf.c` holds them together.
- **`share/mk/bsd.lib.mk`** — `LIB_EXPSYM`, `.actsym`/`.diffsym`
  check; `lib/libpthread/pthread_*.expsym`; `lib/*/shlib_version`;
  set lists `distrib/sets/lists/base/shl.mi`, `debug/shl.mi`.

### The auxiliary vector

- **`kern/exec_elf.c`, `elf_populate_auxv()`** — built per ELF class
  (`exec_elf32.c`, `exec_elf64.c`); `ELF_AUX_ENTRIES` (17) and the
  `AT_*` tags in `sys/exec_elf.h`; `AT_HWCAP`/`AT_HWCAP2` only under
  `__HAVE_CPU_ELF_HWCAP`, both or neither (`cpu_elf_hwcap()` returns
  whether the class has words); `netbsd_elf_probe` sets
  `EXEC_FORCEAUX` (static programs get the vector too).
- **`libexec/ld.elf_so/rtld.c`** (top of the tree), `_rtld()` (walks
  the vector, ignores unknown tags), `_dlauxinfo()`;
  **`lib/libc/misc/initfini.c`** — static `_dlauxinfo` from
  `__ps_strings`; **`lib/libc/gen/elf_aux_info.c`** — `elf_aux_info`,
  `getauxval`; header `sys/auxv.h`.
- **`arch/x86/x86/identcpu.c`, `cpu_elf_hwcap()`** — CPUID leaf 1
  `%edx`.
- **`arch/aarch64/aarch64/cpu.c`** — `aarch64_cpu_hwcap()` (ID fields
  with `>=`, signed FP/AdvSIMD, no SVE/SME/MTE, PACA needs APA/API and
  PACG GPA/GPI besides the kernel's switch, BTI only if enabled);
  `aarch64_machdep.c`, `bti_init()` (BT field extracted), `aarch64_hwcap_all()` (AND over CPUs, fixed after
  `mp_online`), `cpu_elf_hwcap()` (32-bit: false, no entries);
  `include/elf_machdep.h` (`HWCAP_*`); `procfs_machdep.c` (Features
  line from the same words).
- **External packages' kept configure results** — `external/*/*/include/config.h`,
  per-architecture copies under `lib/*/arch/`; libstdc++'s `c++config.h`,
  GCC's `auto-host.h`: `HAVE_*`/`HAVE_DECL_*` follow libc.

### Locales (libc)

- **`lib/libc/locale/setlocale_local.h`** (top of the tree) — `struct
  _locale` (`part_name[]`, `part_impl[]` per category, `cache`),
  `_current_locale()` (thread's locale or `_lc_global_locale`);
  `global_locale.c` — `_lc_global_locale`, `_lc_C_locale`.
- **`lib/libc/locale/uselocale.c`** — `uselocale`, `_lc_thread_locale`
  (initial-exec TLS), `_lc_thread_locales` (set once, never reset),
  `_ctype_tab_cur()`, `_tolower_tab_cur()`, `_toupper_tab_cur()`,
  `_mb_cur_max_cur()`.
- **`sys/sys/ctype_inline.h`** (`_CTYPE_CUR_`), **`include/stdlib.h`**
  (`MB_CUR_MAX`), guard `__LC_THREAD_LOCALES_DECLARED`;
  `lib/libc/gen/isctype.c` (function forms follow the thread).
- **`lib/libc/locale/setlocale.c`** (global only), `newlocale.c` (null
  base = POSIX locale), `nb_lc_template.h`;
  `lib/libc/citrus/citrus_lc_ctype.c`, `update_global` (globals follow
  setlocale only).
- **`libexec/ld.elf_so/rtld.c`, the default search path** — the X
  library directory (`RTLD_DEFAULT_X11_LIBRARY_PATH`) appended after
  the system's, a compat ABI's subdirectory of each first;
  **`usr.bin/ldd`** (`ldd_elfxx.c`) resolves the same way; test
  `tests/libexec/ld.elf_so/t_dlopen_x11.c`.
- **`libexec/ld.elf_so/expand.c`**, `c_isalpha` — no libc locale state
  in the dynamic linker.

### Linux binary emulation

- **`compat/linux/common/linux_exec.c`** — `emul_linux` (`e_path`
  `/emul/linux`, `e_sysent`, `e_errno`, signal and exec hooks).
- **`compat/linux/common/linux_exec_elf32.c`** (also built for 64-bit
  by `linux_exec_elf64.c`) — `linux_signature()` (OSABI, `Linux` at
  `EI_ABIVERSION`, `NT_GNU_ABI_TAG` OS 0, interpreter names), the
  per-arch signatures (`LINUX_*_SIGNATURE` in each
  `compat/linux/arch/<arch>/linux_exec.h`), `linux_probe()`.
- **`compat/linux/common/linux_mod.c`** — exec switch entries
  (`EXECSW_PRIO_ANY`), `linux_enabled`, `linux_sysctl_enable()`
  (`emul.linux.enabled`).
- **`kern/kern_exec.c`, `exec_autoload()`** — `compat_linux{,32}`
  under `#if 0`; **`kern/subr_emul.c`, `emul_find_interp()`**;
  **`kern/vfs_lookup.c`** — `namei_tryemulroot()` (retry from the
  real root), `..` at the emulation root.

### C++ runtime libraries

- **`share/mk/bsd.lib.mk`** — `STATICSRCS` (objects into `STOBJS`
  only), `SHLIB_LDSCRIPT_INPUTS` (`lib${LIB}.so` as
  `INPUT(lib${LIB}.so.${SHLIB_MAJOR} ...)`, installed as a file;
  `LIBDIR` only); `bsd.dep.mk` (`STATICSRCS` dependency files);
  `bsd.README`.
- **`share/mk/bsd.sys.mk`** — `OBJCOPYLIBFLAGS` (`-x` with
  `MKSTRIPSYM`, else `-X`), `PIE_CFLAGS`; `bsd.lib.mk` adds
  `PIE_CFLAGS` to every library object with `MKPIE`.
- **`share/mk/bsd.own.mk`, `HAVE_LIBGCC_EH`** — `no` with LLVM, on
  earm, x86_64, i386 and aarch64: libc carries the unwinder, LLVM's libunwind
  where `external/apache2/llvm/libunwind/<arch>.mk` exists
  (`lib/libc/unwind/Makefile.inc`, chosen in `lib/libc/Makefile` per
  library architecture), `sys/lib/libunwind` elsewhere.
- **`external/apache2/llvm/target/`** (LLVM 23) — one generated tree
  for x86_64 and i386 (`arches`); `kept/` common, `kept-x86_64/` and
  `kept-i386/` per port (`include/llvm/Config/llvm-config.h`,
  `LLVMConfig.cmake`, `LLVMExports-release.cmake`), reached through
  `IMPORT_KEPTDIR.md` (`Makefile.inc`); `import.conf` `[cmake.target]`
  (`merge`, `per_arch`, `LLVM_FORCE_SMALLFILE_FOR_ANDROID=ON`).
  `compat/amd64/i386/bsd.i386.mk`: 32-bit compat libraries at
  `-march=x86-64` with `COMPAT_FPMATH` (`-mfpmath=sse`), emptied by
  `libexec/ld.elf_so/Makefile`, and `-mstackrealign` for GCC only;
  `MLIBDIR`, `XORG_MACHINE_ARCH`, `LLVM_MACHINE_ARCH`.  `target/`'s
  `Makefile.inc`: `IMPORT_ARCH` from `LLVM_MACHINE_ARCH`; its top
  Makefile's `.if defined(MLIBDIR)` branch builds `libLLVM.so` alone
  (`/usr/lib/llvm-23/lib/i386`).
- **Compat build** ([32-bit libraries on amd64](32-bit-libraries-on-amd64))
  — `compat/archdirs.mk`, `compat/compatsubdir.mk`
  (`BOOTSTRAP_SUBDIRS`), `compat/Makefile.compat`; the top `Makefile`
  `do-x11` (compat LLVM before compat X libraries);
  `external/mit/xorg/lib/mesa-which.mk` (`mesa/${XORG_MACHINE_ARCH}`),
  `mesa/i386/Makefile.inc` (`kept-${LLVM_MACHINE_ARCH}` LLVM config);
  `libexec/ld.elf_so/rtld.c` (default paths plus
  `/${RTLD_ARCH_SUBDIR}`); `distrib/sets/sets.subr` (`compatx11file`,
  `compatx11dir`, longest compat-dir prefix + `/<compat>`);
  `etc/mtree/NetBSD.dist.xcompat.in`.
- **`lib/libc/atomic/atomic_c11_generic.c`** — the generic
  `__atomic_load`/`store`/`exchange`/`compare_exchange` (`__RENAME`),
  sized path on x86 at any alignment (`ANY_ALIGNMENT`), 1024-lock
  table (`lock_for`), `seq_cst` fenced without HLE bits (`SEQ_CST`);
  test `tests/lib/libc/atomic/t___atomic_generic.c`.
- **`external/apache2/llvm/runtimes/`** (LLVM 23) — generated
  `libc++/Makefile` (`STATICSRCS` = libc++abi's sources,
  `SHLIB_LDSCRIPT_INPUTS= -lc++abi`), `libc++abi/Makefile`,
  hand-written `Makefile.inc`; `import.conf` `[cmake.runtimes]`.
- **`external/bsd/libc++/`** — the older libc++ (LLVM 13,
  `libc++.so.1.0`) with libcxxrt's sources compiled in.  The LLVM 23
  runtimes keep `libc++.so.1` (ABI 1, minor 1.1;
  `runtimes/libc++/shlib_version`, `kept/include/c++/v1/__config_site`).
- **`common/lib/libc/arch/i386/atomic/`** — userland's 64-bit
  compare-and-swap ([Atomic operations in userland](Atomic-operations-in-userland)):
  `atomic_cas_64_up.S` (the 486 restartable sequence with `fildll`
  before it and `fistpll` as its one store; `_atomic_cas_64` and its
  aliases as `@gnu_indirect_function`), `atomic_64.c` (resolver
  `_atomic_cas_64_select` caching `_atomic_cas_64_choose`; `has_cx8`
  by `EFLAGS.ID` + CPUID; `ras_install` by `int $0x80`, `EEXIST`
  accepted; `__atomic_load_8`, `_store_8`, `_compare_exchange_8`,
  `_fetch_nand_8`, `_<op>_fetch_8`), `atomic.S` (`_atomic_cas_cx8`;
  the kernel's hot-patched `_atomic_cas_64` under `_KERNEL` only).
  `sys/arch/i386/include/types.h`: `__HAVE_ATOMIC64_OPS` for userland
  too.  RAS in the kernel: `kern/kern_ras.c` (`ras_lookup`), i386
  `locore.S` `cpu_switchto`, `machdep.c` `cpu_getmcontext`, `trap.c`
  (no `SIGTRAP` inside a sequence); amd64 `netbsd32_machdep.c`.
  Tests: `tests/lib/libc/atomic/t_atomic64_up.c` (i386, static),
  `t___atomic_8.c`, `t___sync_lock.c` (GCC 8-byte release expected
  failure).

### The dynamic linker

- **`libexec/ld.elf_so/search.c`, `_rtld_load_library`** —
  `LD_LIBRARY_PATH` (`_rtld_paths`), the requesting object's `rpaths`,
  `_rtld_default_paths`; `dlopen` (`rtld.c`) passes `_rtld_objmain` as
  the requesting object.  `load.c` `_rtld_load_object`: a loaded object
  matches by path, then by `st_dev`/`st_ino`; never by soname
  (`RTLD_NOLOAD` included).
- **`libexec/ld.elf_so/rtld.c`, `_rtld`** — aux vector, `_rtld_trust`
  (no set-ID), `LD_*` honoured and kept only when trusted; program
  first, preloads, `_rtld_load_needed_objects` (breadth-first), versions,
  TLS, `_rtld_relocate_objects`, then `_rtld_do_copy_relocations`;
  preinit then library initializers; returns entry with `_rtld_exit`.
- **`rtld.c`, init/fini** — `_rtld_initlist_tsort` (dependencies
  first, main program excluded: csu runs its arrays); init passes:
  IFUNC, `DF_1_INITFIRST`, rest; within an object `DT_INIT` then
  `DT_INIT_ARRAY` forwards; fini: `DT_FINI` then `DT_FINI_ARRAY`
  forwards too (the gABI says reverse, before `DT_FINI`).
- **`symbol.c`, `_rtld_symlook_default`** — symbolic self, startup
  list, `RTLD_GLOBAL`, dlopened DAGs, self; `_rtld_symlook_list`: first
  strong definition wins, a weak one is kept only until a strong one.
- **`search.c`, `_rtld_load_library`** — `LD_LIBRARY_PATH` +
  `ld.so.conf`, then the requester's `DT_RPATH`/`DT_RUNPATH` (alike),
  then `/usr/lib`.
- **`reloc.c`, `_rtld_do_copy_relocation`** — size from the program's
  symbol; warns "relink the program" when the library's object is
  bigger; copies only the library's `st_size` when smaller (non-zero).
- **`arch/x86_64/mdreloc.c`, `rtld_start.S`** — self-relocation is
  RELATIVE only (`-Bsymbolic`, no libraries); GOT[1] = object, GOT[2] =
  `_rtld_bind_start`; lazy slots get the base added; `_rtld_bind`.
- **`lib/libc/stdlib/atexit.c`** — one LIFO stack; `ah_cxa` decides
  whether a handler gets its argument; `__cxa_finalize(dso)` also runs
  null-handle handlers whose code lies in the object
  (`dl_iterate_phdr`), never the program's.  Called from
  `crtbegin.S`'s `__do_global_dtors_aux` via `DT_FINI`.
- **`sys/kern/exec_elf.c`, `netbsd_elf_note`** — PaX notes ORed;
  `kern_pax.c` `pax_aslr_elf_flags_active`: `NOASLR` wins.
  `usr.sbin/paxctl/paxctl.c`: all notes, check pass then write pass.
  `external/bsd/compiler_rt/pax_noaslr.S` in asan_static, tsan, msan.

### Signals and unwinding

- **`sys/arch/amd64/amd64/machdep.c`, `sendsig_siginfo`** — alt stack
  or `%rsp`−128 (red zone); `sigframe_siginfo` = `sf_ra` (trampoline),
  `sf_si`, `sf_uc`; XSAVE area below, FXSAVE part aliased to the
  context's; frame at 8 mod 16; copyout failure → `SIGILL`;
  `%rdi`/`%rsi`/`%rdx` = sig/&si/&uc, `%r15` = &uc too.
- **`sys/kern/kern_sig.c`** — `sendsig` switches on the registered
  trampoline version (old sigcontext frames via a compat hook);
  `sendsig_reset` adds `sa_mask`; `sys_sig.c` adds the signal to
  `sa_mask` unless `SA_NODEFER`.
- **`lib/libc/arch/x86_64/sys/__sigtramp2.S`** — `.cfi_signal_frame`,
  CFA = `%r15`, every register at `UC_GREGS_*`; FDE starts at a `nop`
  one byte before the label (lookup of return address − 1).
- **`lib/libc/arch/x86_64/SYS.h`, `_PSEUDO_ENTRY`, `_SYSCALL`/`SYSCALL_END`**
  — `.cfi_startproc` after `ENTRY` (after `_PROF_PROLOGUE`); generated
  stubs never move `%rsp`.  Hand-written `sys/*.S` and
  `compat/arch/x86_64/sys/*.S`: per-push CFI, `__vfork14` RA in `%r9`,
  `__clone` child `.cfi_undefined rip`.  i386's stubs have none.
- **libunwind `UnwindCursor.hpp`, `setInfoBasedOnIPRegister`** —
  always backs the IP up one byte, adds it back after an `S` frame;
  `DwarfParser.hpp` `parseFDEInstructions` stops before the row at the
  IP (`codeOffset < pcoffset`) even for an interrupted frame.
  No NetBSD sigreturn special case: the trampoline's CFI is all it
  uses.
- **compiler-rt `sanitizer_flags.inc`** — `fast_unwind_on_malloc`
  true on x86_64, `fast_unwind_on_fatal` and `_on_check` false (slow =
  `_Unwind_Backtrace`).

### Block I/O and caches ([Block I/O and caches](Block-I-O-and-caches))

- **`sys/buf.h`** — `struct buf`; the three flag words and their locks
  (`b_flags` by the busy holder, `b_cflags` under `bufcache_lock`,
  `b_oflags` under `b_objlock`); `B_READ`, `B_ASYNC`, `B_PHYS`,
  `B_RAW`.
- **`kern/vfs_bio.c`** — the buffer cache: `bread`, `breadn`,
  `getblk`, `bwrite`, `bdwrite`, `bawrite`, `brelse`; sizing
  (`bufcache`, `buf_memcalc`, `buf_setwm`, `buf_lotsfree`,
  `buf_drain`); `biodone` (per-CPU queue and `SOFTINT_BIO` from
  interrupts), `biodone2`, `biowait`; `getiobuf`/`putiobuf`;
  `nestiobuf_setup`, `nestiobuf_iodone`, `nestiobuf_done`.
- **`kern/kern_physio.c`** — `physio()`: `B_PHYS | B_RAW`,
  `uvm_vslock`, `vmapbuf` (`vm_machdep.c` per port), completion in the
  `physiod` work queue, `physio_concurrency`.
- **`uvm/uvm_bio.c`** — `ubc_uiomove`, windows (`UBC_WINSHIFT`,
  `UBC_NWINS` in `vmparam.h`), `ubc_fault`, `vm.ubc_direct`.
- **`miscfs/genfs/genfs_io.c`** — `genfs_getpages_read` and
  `genfs_do_io`: pages mapped with `uvm_pagermapin`, `VOP_BMAP`,
  nested buffers to `VOP_STRATEGY(devvp, ...)`.
- **`ufs/ufs/ufs_readwrite.c`** — FFS read/write through
  `ubc_uiomove`; `BUFRD` (directories, long symlinks) through `bread`.
  **`ufs/ufs/ufs_bmap.c`** — indirect blocks under negative logical
  block numbers; **`ufs/ufs/ufs_vnops.c`** `ufs_strategy`.
- **`nfs/nfs_bio.c`** — `nfs_getcacheblk` (directories, symlinks in
  the buffer cache), `nfs_asyncio` (nfsiod queue), `nfs_doio`;
  **`nfs/nfs_vnops.c`** `nfs_strategy` (raw buffers in the caller),
  `nfs_bmap` (returns the file vnode).
- **`dev/vnd.c`** — `vndthread`, `handle_with_strategy`,
  `handle_with_rdwr`, `VNF_USE_VN_RDWR`.
- **`dev/dksubr.c`** — `dk_strategy`, `dk_translate` (`b_blkno` to
  `b_rawblkno`); **`kern/bufq_*.c`** — the queueing strategies.

### UFS and FFS

- **`ufs/ffs/fs.h`** — `fs_flags` bits (`FS_DOWAPBL` `0x100`,
  `FS_DOQUOTA2` `0x200`, `FS_NFS4ACLS` `0x800`; comments name
  FreeBSD's uses), `FS_KNOWN_FLAGS`, `FS_INTERNAL`/`FS_SWAPPED`.
- **`ufs/ffs/ffs_vfsops.c`** — `ffs_mountfs()`: WAPBL replay on
  `FS_DOWAPBL`, then the unknown-flags check, then
  `ffs_quota2_mount()` on read-write mounts; `ffs_reload()` repeats
  the flags check; `ffs_mount()` update path (read-only to
  read-write: quota2, WAPBL log).
- **`ufs/ffs/ffs_quota2.c`, `ffs_quota2_mount()`** — `fs_quota_magic`
  must be `Q2_HEAD_MAGIC`; **`ufs/ffs/ffs_wapbl.c`,
  `ffs_wapbl_replay_start()`**.

### "May I sleep?"

- **`kern/kern_lock.c`, `assert_sleepable()`** — panics if the CPU is
  idle (and not `cold`), in a hard interrupt, in a softint, or in a
  pserialize read section.  It does **not** check held spin mutexes
  (LOCKDEBUG does).  A predicate version needs also
  `MUTEX_NO_SPIN_ACTIVE_P(curcpu())` (`sys/mutex.h`; `ci_mtx_count` is
  minus the number of spin mutexes held, maintained in the MI
  `kern/kern_mutex.c`) and `curlwp->l_nopreempt == 0`.
- **`kern/kern_clock.c`, `hardclock()`, `statclock()`** — the periodic
  tick (`hz`): time, the scheduler's tick, accounting, and the callout
  wheel; called by about 100 machine-dependent timer drivers
  ([Plan K9](Plan-high-resolution-timers-and-realtime)).
- **`external/cddl/osnet/dev/cyclic/`** — illumos's cyclic subsystem
  (older copy, by way of FreeBSD), used by DTrace's `profile` and `tick`
  providers; `{i386,arm,mips}/cyclic_machdep.c`: `reprogram()` only
  records the expiry, the cyclics are polled from `statclock()` through
  `cyclic_clock_func[]` (`kern/kern_clock.c`), so profile probes run at
  the statclock rate ([Plan K9](Plan-high-resolution-timers-and-realtime)).
- **`kern/kern_timeout.c`, `callout_halt()`** — `KASSERT(!cpu_intr_p())`;
  if the callout runs on another CPU, `callout_wait()` drops the
  `interlock` mutex, sleeps on the callout CPU's sleep queue and takes
  the interlock again.
- **`dev/pci/if_rge.c`** — system-error interrupt deferred to a
  per-device workqueue (`rge_reset_work`, `sc_reset_pending` flag,
  `workqueue_wait`/`workqueue_destroy` in detach);
  `callout_halt(&sc->sc_timeout, &sc->sc_lock)` in `rge_stop_locked`.

### Kernel entry, locks, memory, debugging

- **`arch/x86/x86/syscall.c`, `syscall()`** — system call number from
  RAX into `p->p_emul->e_sysent`; `sy_invoke()`; success clears the
  carry flag, `ERESTART` backs RIP up by `tf_err`, `EJUSTRETURN` leaves
  the frame alone, other errors set RAX and the carry flag; then
  `userret()`.
- **`sys/userret.h`, `mi_userret()`** — on return to user space:
  asserts no kernel lock held, `LOCKDEBUG_BARRIER(NULL, 0)`, no
  preemption disable, no psrefs.
- **`sys/errno.h`** — kernel pseudo-errors `EJUSTRETURN` (-2),
  `ERESTART` (-3), `EPASSTHROUGH` (-4), `EDUPFD`, `EMOVEFD`.
  **`sys/sdt.h`** — `SET_ERROR()` fires `sdt:::set-error` with
  `KDTRACE_HOOKS`.
- **`arch/amd64/include/param.h`** — `UPAGES_STACK` 3 (12 KiB of
  stack), PCB and red-zone pages, extra pages for SVS and the
  sanitizers; **`arch/x86/x86/vm_machdep.c`, `cpu_uarea_alloc()`**
  lays them out.  **`conf/Makefile.kern.inc`** — `-ffreestanding`,
  GCC `-Wstack-usage=3584`; **`arch/amd64/conf/Makefile.amd64`** —
  `-mcmodel=kernel -mno-red-zone -mno-mmx -mno-sse -mno-avx`.
- **`arch/x86/x86/fpu.c`, `fpu_kern_enter()`/`fpu_kern_leave()`**;
  **`kern/kern_kthread.c`, `kthread_fpu_enter()`/`kthread_fpu_exit()`**
  — FPU use in the kernel.
- **`kern/kern_mutex.c`, `mutex_vector_enter()`** — adaptive mutexes
  spin while `mutex_oncpu(owner)`, else block on a turnstile
  (**`kern/kern_turnstile.c`**, `turnstile_lendpri()` lends priority).
- **`kern/kern_lock.c`** — `_kernel_lock()`/`KERNEL_LOCK()`, the
  recursive global spin lock; dropped in `sleepq_enter()` and taken
  back in `sleepq_block()` (**`kern/kern_sleepq.c`**).  It wraps
  non-MP-safe x86 interrupt handlers (`intr_biglock_wrapper()` in
  **`arch/x86/x86/intr.c`**) and devsw entries without `D_MPSAFE`
  (**`kern/subr_devsw.c`**).
- **`kern/subr_lockdebug.c`** — recursion, sleep locks from
  interrupts, `lockdebug_barrier()` at sleep points,
  `lockdebug_mem_check()` from `kmem_free` and `pool_put`; no lock
  order checking.  Lock-order comments: **`kern/vfs_bio.c`**,
  **`kern/kern_event.c`**, **`kern/sys_futex.c`**, **`uvm/uvm_aobj.c`**.
- **`kern/subr_pserialize.c`** — `pserialize_read_enter()` is
  `splsoftserial()` plus a per-CPU depth; `pserialize_perform()` is
  `xc_barrier(XC_HIGHPRI)`; `pserialize_defer()`,
  `pserialize_defer_barrier()` and the reclaimer `psz_defer_thread`
  (aiBSD; models `tests/models/kern/PszDefer.tla`,
  `PszDeferKick.tla`; test `tests/modules/t_pszdefer`).  **`kern/subr_xcall.c`** — high-priority
  cross-calls run in a softint at `IPL_SOFTSERIAL`, low-priority ones
  in a bound kthread per CPU.
- **`kern/subr_localcount.c`** — drain by `xc_broadcast` then wait;
  used by `device_acquire()` (**`kern/subr_autoconf.c`**) and
  `cdevsw_lookup_acquire()` (**`kern/subr_devsw.c`**).
- **`kern/init_main.c`, `cold`**; **`sys/sleepq.h`,
  `sleepq_dontsleep()`** — sleeps return at once while cold or after
  a panic.
- **`kern/subr_kmem.c`** — `KMEM_PATTERN` (`kmem_pattern()`: new memory filled with `KMEM_PATTERN_NEW`, freed with `KMEM_PATTERN_FREED`; excludes KMSAN; `opt_kmem.h` from `files.kern`); `kmem_cache[]` up to 1 KiB,
  `kmem_cache_big[]` up to 16 KiB, larger from `kmem_va_arena`;
  `KMEM_SIZE` size checks with `DIAGNOSTIC`.
- **`arch/amd64/amd64/copy.S`** — `copyin`/`copyout` range checks
  against `VM_MAXUSER_ADDRESS`, `SMAP_DISABLE`/`SMAP_ENABLE`,
  `onfault_table`; **`arch/amd64/amd64/trap.c`, `onfault_handler()`**
  resumes there with `EFAULT`.  **`kern/subr_copy.c`** —
  `ufetch_*`/`ustore_*`.  **`kern/sys_generic.c`, `sys_ioctl()`** —
  copies the ioctl argument in and out by its `IOC_IN`/`IOC_OUT` bits,
  zeroing `_IOR` buffers first.
- **`ddb/db_command.c`** — ddb's command tables; **`ddb/db_variables.c`**
  — `DDB_ONPANIC` (default 1), `ddb.fromconsole`.
- **`arch/amd64/conf/GENERIC`** — `DIAGNOSTIC`, `DDB`,
  `DDB_COMMANDONENTER`, `KDTRACE_HOOKS`, `makeoptions DEBUG="-g"` on;
  commented recipes for `LOCKDEBUG`, KASAN, KCSAN, KMSAN, KUBSAN.
  Sanitizer runtimes: **`kern/subr_asan.c`**, **`kern/subr_csan.c`**,
  **`kern/subr_msan.c`**, and **`common/lib/libc/misc/ubsan.c`**
  (shared with user space).
- **`kern/subr_prf.c`, `vpanic()`** — claims `paniccpu`, binds the
  thread and takes CPUs offline, prints, `db_panic()`
  (**`ddb/db_panic.c`**: trace, then ddb if `ddb.onpanic`), reboots with
  `RB_DUMP` per `kern.dump_on_panic`.  **`lib/libkern/libkern.h`** —
  `KASSERT` as `sizeof` without `DIAGNOSTIC`, `__KASSERTSTR`.
- **`sys/asan.h`** — shadow scale (1:8) and shadow codes
  (`KASAN_KMEM_REDZONE`, `KASAN_POOL_FREED`, ...); `kasan_add_redzone()`
  and `kasan_mark()` calls in **`kern/subr_kmem.c`**; pool quarantine in
  **`kern/subr_pool.c`**.  **`sys/lock.h`** — `SPINLOCK_SPINOUT`
  (`LOCKDEBUG` only) behind the "spinout" panic in
  **`kern/kern_mutex.c`**.
- **`arch/amd64/amd64/trap.c`** — `trap_print()` (the "fatal ... trap"
  lines, `cr2`, `ilevel`, `lowest kstack`), `kdb_trap()` before
  `panic("trap")`, `doubletrap()`, `nmitrap()` (unclaimed NMI → ddb);
  **`arch/amd64/amd64/machdep.c`** — `cpu_init_tss()` IST stacks (double
  fault, NMI, debug exception, ddb IPI), `cpu_dumpconf()` (dump at the
  end of the device), `sparse_dump_mark()` (`machdep.sparse_dump`: no
  free, anonymous or pager-backed pages), `dodumpsys()` via `d_dump`.
- **`arch/x86/x86/db_trace.c`, `db_stack_trace_print()`**;
  **`arch/amd64/amd64/db_machdep.c`** — the `--- syscall/trap/interrupt
  ---` boundaries; **`ddb/db_sym.c`, `db_printsym()`** —
  `module:symbol+offset`; **`ddb/db_variables.c`** — `ddb.*` sysctls.
- **`conf/Makefile.kern.inc`, `SYSTEM_LD_TAIL_DEBUG`** — `netbsd.gdb`,
  `netbsd-<CONFIG>.debug`, debuglinked `netbsd`; `DEBUGLIST`;
  **`conf/gdbinit.mk`**, **`gdbscripts/`** — gdb macros (`modload` for
  module symbols).
- **`kern/kern_heartbeat.c`** — `HEARTBEAT`, `kern.heartbeat.max_period`;
  **`kern/kern_crashme.c`** — `debug.crashme.*` test crashes (every
  kernel); **`kern/kern_history.c`** — kernhist, `kern.hist`.
- **`kern/subr_csan.c`** — sampling: one access in `KCSAN_NACCESSES`
  (1024) per CPU watched for `KCSAN_DELAY` (10 µs);
  **`kern/subr_msan.c`** — checks at `copyout()`, `bwrite()`,
  `if_transmit_lock()` (`net/if.c`); **`kern/subr_asan.c`,
  `kasan_code_name()`** — the report kinds.
- **`etc/rc.d/savecore`**, **`sbin/savecore`**, **`usr.sbin/crash`**,
  **`sbin/swapctl`** (`-D`, fstab `dp`); gdb's `kvm` target is built
  into NetBSD's gdb (`bsd-kvm.o`).

### Autoconf and device events

- **`sys/device_impl.h`** — the real `struct device` (`dv_xname`,
  `dv_parent`, `dv_cfdriver`, `dv_cfattach`, `dv_private`,
  `dv_properties`, `dv_localcount`, pmf hooks...); not for drivers.
- **`sys/device.h`** — `struct cfdriver`, `struct cfattach`,
  `CFATTACH_DECL*_NEW`, accessors, `device_lookup_acquire()`,
  `device_acquire()`/`device_release()`, `DVACT_DEACTIVATE`.
- **`kern/subr_autoconf.c`** — `config_match()`, `config_search()`,
  `config_found()` (and `_acquire` variants), `config_attach()`,
  `config_detach_enter/exit()`, `config_interrupts()`,
  `config_mountroot()`, `config_pending_incr/decr()`;
  `config_device_register()` keeps `booted_device` once the root is
  mounted (`config_rootfs_mounted()`, called from `vfs_mountroot` in
  `kern/vfs_mount.c`, sets the flag), `config_detach` clears `booted_device`/`root_device` of a
  detaching device; `device_global_xname()` reads their names;
  `devmon_report_device()` on attach/detach; a detached device's
  `cd_devs` slot is cleared when it is marked, before
  `config_collect_garbage` unlinks it (`config_devunlink` clears it
  only if it still holds the device).
- **`kern/kern_drvctl.c`, `devmon_insert()`** — queues the event on
  every listener's queue (`struct drvctl_listener`, one per open, in
  the file's `f_data`; aiBSD) for `drvctl(4)` readers (devpubd(8)).
- **`kern/subr_autoconf.c`, `devmon_report_change()`** (aiBSD) —
  `device-change` with the caller's keys; may sleep.
- **`sbin/devpubd`** — `devpubd-run-hooks` runs hooks for attach,
  detach and change; `devpubd_setenv()` exports `DEVPUBD_<key>`.

### Booting and modules

- **`arch/i386/stand/lib/exec.c`** — `module_add()`, `module_path()`
  (cuts at the first blank), `module_args()`, `BI_MODULE_PROPS`
  records (aiBSD); `exec_multiboot{1,2}.c` skip them.
- **`kern/subr_kobj.c`, `kobj_sym_lookup()`** — a module's undefined
  symbols resolved by name through `ksyms_getval_unlocked()`: every
  global kernel symbol is module interface; `kobj_linkset_bounds()`
  defines the bounds of a module's own link sets (test
  `tests/modules/t_linkset`).  **`sys/cdefs_elf.h`** —
  link set entries (`static`, `__used`, section `link_set_<set>`).
  **`share/mk/bsd.kmodule.mk`** — modules are `ld -r` links; CTF
  merged over `${OBJS}`.
- **`arch/x86/x86/x86_machdep.c`, `module_init_md()`** — primes boot
  modules; properties go to `module_prime_prop()`.
- **`kern/kern_module.c`** — `module_prime()` (`kobj_load_mem`, onto
  `module_bootlist`), `module_prime_prop()`/`module_bootprops_take()`,
  `module_do_load()`, `module_init_class()`.
- **`kern/init_main.c`, `configure()`** — `module_init_class(
  MODULE_CLASS_DRIVER)` before `cpu_configure()` (verified on x86: a
  built-in driver's `MODULE_CMD_INIT` runs before PCI matching).
- **`kern/kern_module.c`, `module_autoload(name, class)`** — loads
  `<name>/<name>.kmod`; sysctl `kern.module.autoload`; autoloaded
  modules may be unloaded by the module thread
  (`MODULE_CMD_AUTOUNLOAD`).  Callers: `miscfs/specfs/spec_vnops.c`
  (`spec_open`: `cdevsw_getname(major)` on `ENXIO`), `net/if.c`
  (`if_<type>`), `kern_exec.c`, `kern_syscall.c`, `opencrypto`,
  `dm(4)`, `npf`.
- **`kern/subr_autoconf.c`, `config_found(..., CFARGS(.iattr =
  "name"))`** — children at an interface attribute; a module's
  `config_init_component()` adds its tables and rescans parents.
- **Boot loader** ([The boot loader](The-boot-loader)):
  `lib/libsa/net.c` (`sendrecv`, `net_rto`, `net_rtt_sample`;
  `LIBSA_NET_MSEC`), `iodesc.h` (`rtt_srtt` ×8, `rtt_var` ×4,
  `resends`), `ip.c` (`readip` reassembly, 16.5 KB, bitmap of 8-byte
  units), `nfs.c` (`nfs_rsize_adapt`: 1 KB, +1 KB per 8 clean reads,
  halve on resend, cap `NFSREAD_SIZE`), `cread.c` (`CREAD_HISTSIZE`
  ring, `Z_BUFSIZE`), `loadfile_elf32.c` (`.shstrtab` read once),
  `twiddle.c` (100 ms steps with `getmsecs`);
  `arch/i386/stand/efiboot/efinet.c` (shared SNP open,
  `RaiseTPL(TPL_CALLBACK)` around a request, `EVT_TIMER` waits),
  `efigetsecs.c` (RTC once + TSC calibrated with `Stall`),
  `eficons.c` (backspace as `SetCursorPosition`; accent via GOP `Blt`:
  `efi_brown_learn` takes the commonest non-black pixel of the first
  inked cell, a grey gives up; cells 8×19, text area centred;
  `efi_cons_set_accent`: `rrggbb`, `orange` = `f26711` default, the 16
  names, `off`; serial: `\033[38;2;r;g;bm`).
- **libsa accent hook** — `stand.h`/`twiddle.c` `sa_accent` (null:
  no colour); `bootcfg.c` `banner_flag` wraps the flag;
  `perform_bootcfg` refuses `st_size < 0` or above the maximum
  (`EFBIG`; callers go on with defaults).
- **Loader link scripts** — `arch/i386/stand/efiboot/bootx64/ldscript`,
  `bootia32/ldscript` and `arch/acorn32/stand/module.ldscript`:
  `PHDRS` lists only the text `PT_LOAD` (no `PT_PHDR`: binutils 2.46
  refuses one outside every `PT_LOAD`); `efiboot/Makefile.efiboot`
  converts with `objcopy -j ... --subsystem efi-app`;
  `acorn32/stand/Makefile.buildboot` with `--output-target=binary`.
  `stand/efiboot/Makefile.efiboot` (aarch64 and others) links with
  gnu-efi's `elf_${GNUEFIARCH}_efi.lds` ([The boot loader](The-boot-loader#link-scripts-an-elf-that-never-boots-as-elf)).
- **Boot interface** — `x86/include/bootinfo.h` `btinfo_netif`
  (`addr.tag` in BIOS form; appended `hwaddr[6]`, `hwaddr_valid`: check
  `common.len`); `efinet.c` fills `PermanentAddress`, else
  `CurrentAddress`; `x86/pci/pci_machdep.c` `device_pci_register`
  matches the tag (or a ppb grandparent's under UEFI);
  `x86/x86/x86_autoconf.c` `findroot` falls back to `if_sadl` of each
  `DV_IFNET` device.
- **`nfs/nfs_bootroot.c`** — a diskless root's path: the record taken
  after mount, the interface attach/detach hooks, the look and the
  take (`nfs_bootroot_path_lost`/`_take` as policy hooks),
  `vfs.nfs.root.*`; **`sys/storpath.h`, `kern/subr_storpath.c`** — the
  record of storage reached over paths; test `tests/fs/nfs/nfsroot`,
  model `tests/models/vfs/NfsRootPath.tla`; diskless(8).
- **`nfs/nfs_boot.c`, `nfs_boot_linkwait`** — after `ifupdown` (up)
  and after `setaddress`: polls `if_link_state` every `hz/20`; UP →
  return (message if ≥ 1 s); DOWN → up to 30 s, then "trying anyway";
  UNKNOWN → 3 s.
- **`dev/usb/usbnet.c`, link** — `unp_link` gates transmit; set true at
  attach for a device without MII; `usbnet_tick_task` (USB task, once a
  second): `uno_tick` unlocked, then `mii_tick` under `unp_miilock`
  (adaptive, `IPL_NONE`), which calls `uno_statchg`;
  `usbnet_set_link` (lock held), `usbnet_link_update` (takes it, then
  `if_link_state_change`).  `dev/mii/mii_physubr.c`
  `mii_phy_statusmsg` reports MII drivers' link to the stack.
- **`dev/usb/if_ure.c`** — chip code after OpenBSD's ure(4);
  `ure_uno_miibus_statchg` redoes `ure_mac_init` on link up;
  `URE_NOMII` chips: own `sc_ifmedia` (`sc_medialock`), `ure_uno_tick`
  polls and calls `usbnet_link_update`, link down at init and stop.

### Console

- **`dev/wscons/wsdisplay.c`** — `wsdisplay_resize()` (tty `TS_BUSY`,
  `wsdisplay_cn_held` + `wsdisplay_cn_inflight`),
  `wsdisplay_screen_resized()` (`ttysig(tp, TTYSIG_PG1, SIGWINCH)`).
  Console handover: `wsdisplay_emul_detach` (console: `EBUSY` unless
  forced, then `wsdisplay_park` + `wsdisplay_cnrelease`),
  `wsdisplay_parked` (unit, ttys, emulation names, focus),
  `wsdisplay_parked_tty()` checked first in every cdev entry point,
  `wsdisplay_tty_open()`, `wsdisplaystart` holds parked output,
  `wsdisplay_parkcons` (`cn_dev` = old ttyE0, I/O to `wsdisplay_ocn`),
  `wsdisplay_adopt()` from `wsdisplay_attach` (same unit only),
  `wsdisplay_hangup_tty()` (`l_modem`, `vdevgone`, then free).
- **`dev/wscons/wsdisplay_vcons.c`** — `vcons_resize()`,
  `vcons_set_ops()`; with `VCONS_DRAW_INTR`, drawing when the text
  changes: `vcons_dirty` (count in `scr_dirty`, `membar_sync`, take
  the token `intr_state` with `vcons_draw_take`), `vcons_softintr`
  (at most once a frame, the token given back, the count looked at
  again), `vcons_halt` (`VCONS_DRAW_DEAD`).  Models
  `tests/models/dev/VconsDraw.tla`, `VconsDrawBarrier.c`
  ([K9](Plan-high-resolution-timers-and-realtime#timers-only-while-there-is-something-to-time)).
- **`dev/wsfb/genfb.c`** — `genfb_retarget()`; geometry from
  properties `width`, `height`, `depth`, `linebytes`, `address`;
  `enable_shadowfb`.
- **`kern/subr_device.c`, `device_properties()`**.
- **`libexec/getty/main.c`** (top of the tree) — `IF` (`if=`) printed
  before the first prompt through `putf()` (`%` escapes, `%%`);
  `subr.c`, `setflags()`: `ONLCR` only with `nl` until the name is
  read.
- **`arch/x86/x86/identcpu.c`** — `cpu_brand_string` (CPUID brand,
  trimmed both ends; sysctl `machdep.cpu_brand`); `hw.model` is it on
  amd64, the `<n>86-class` string on i386; test
  `tests/sys/x86/t_hw_model.c`.
- **`arch/x86/x86/consinit.c`, `consinit()`** — with a bootinfo
  framebuffer, `x86_genfb_cnattach()` (`genfb_machdep.c`; returns -1
  "defer" until UVM is up, so `consinit` runs again), then
  `genfb_cnattach()` (`genfb_is_console()` true from then on).
- **`arch/x86/pci/pci_machdep.c`, `device_pci_register()`** — gives
  the console's PCI display function the framebuffer properties and
  `is_console`.
- **`dev/pci/genfb_pci.c`** — match 1, or 5 when genfb has the console;
  `pci_genfb_exclude(vendor, product, exclude)` (reference-counted)
  keeps genfb off functions another driver takes.  vga(4) matches 1;
  DRM drivers 7.
- **`external/bsd/drm2/linux/linux_aperture.c`** —
  `linux_pci_evict_firmware_fb()` (module load: detach genfb from the
  driver's functions), `aperture_remove_conflicting_pci_devices()`
  (`wsdisplay_cnquiesce()` if `is_console`; detach genfb in the BARs);
  `aperture_remove_all_conflicting_devices()` names the removing
  driver the console's heir when `wsdisplay_cnearly()` held or an
  evicted genfb had the console and no PCI function is `is_console`
  (`linux_console_unclaim_for()`); `linux_console_claim(name)` lets only
  the heir's drmfb take it; `linux_console_heir_gen()`/`_drop()` around
  platform probe (`linux_platform.c`) and component bind
  (`linux_component.c`) drop a heir this thread named if they fail.
- **`dev/wscons/wsdisplay.c`, console handover on platforms** —
  `wsdisplay_cnearly()` (early console display, no wsdisplay attached);
  `WSDISPLAY_MULTICONS`: console screen output also to `wsdisplay_ocn`,
  its input polled every 10 ms (`wsscreen_getc_poll`), sysctl
  `hw.wsdisplay.multicons`; `wsdisplay_cn_mirror()` registered with
  `cn_set_mirror_func()`.
- **`dev/ic/com.c`, `arch/evbarm/dev/plcom.c`, console attach** — the
  console port's `cn_dev` goes into its own `consdev`, and into
  `cn_tab` only if that has `NODEV`.
- **`external/bsd/drm2/linux/linux_pci.c`** —
  `linux_pci_driver_attach()` defers probe with `config_mountroot()`;
  `linux_pci_driver_match()` refuses functions whose probe failed;
  `linux_pci_give_back` detaches and rescans so genfb returns;
  sysctl `hw.linux_pci.fail_next_probe` (testing).
- **`dev/cons.c`** — `cn_tap` (gets every character `cnputc` prints)
  and `cn_tapgetc` (a second input source `cngetc` asks first);
  `cn_writetap` (sees `cnwrite`'s data, copied through a 256-byte
  buffer; what the device did not take counts as not written);
  sysctl `kern.consdevs` (`cn_tab`, `cn_hw`, the mirrored console;
  duplicates and `NODEV` left out).
- **Console logins** ([Console and display](Console-and-display#logins-that-follow-the-console))
  — `include/ttyent.h` `TTY_ONIFCONSOLE`, `lib/libc/gen/getttyent.c`
  (`off` clears it); `sbin/init/init.c` `is_console_device()`
  (`kern.consdevs`, else `kern.consdev`), `SE_IFCONSOLE`, `SE_PARKED`
  (open with `O_NONBLOCK`, `ENXIO`/`ENODEV` park), `console_sessions()`
  (console entries stand down), `unlink_session()`;
  `sbin/ttyflags/ttyflags.c` (`-a` skips non-console `onifconsole`
  lines); `sbin/devpubd/hooks/04-getty`; `etc/etc.evbarm/ttys`;
  `usr.sbin/ac/ac.c`.
- **`kern/subr_taskqueue.c`, `sys/taskqueue.h`, `sys/_task.h`** —
  taskqueue(9), FreeBSD's task queues on NetBSD primitives; tests
  `tests/rump/kernspace/taskqueue.c` with `tests/modules/t_taskqueue`.
  **`kern/kern_recmutex.c`** — recmutex(9), recursive mutexes for imported code
  (`tests/modules/t_recmutex`).  **`kern/kern_timeout.c`,
  `callout_init_mtx()`, `callout_init_recmutex()`,
  `callout_lock_barrier()`** — lock-bound callouts (`cc_exec`,
  `cc_leaving`, `cc_exec_lock`; `tests/modules/t_callout`).
  **`kern/sys_sched.c`, `lwp_setaffinity()`** — kernel threads kept
  to a CPU set (`tests/modules/t_affinity`).  **`kern/kern_entropy.c`,
  `entropy_cold_enter()`/`_exit()`** — exclusion while cold.
  **`kern/uipc_mbuf.c`** — jumbo clusters of a page (`m_get2()`,
  `m_getjcl()`, `m_cljget()`, `kern.mbuf.nmbjumbop`).
  **`net/bpf.c`, `bpf_set_write()`** — a write function per link type.
- **`net/netcons.c`, `net/netcons.h`** — network console: output ring
  (`netcons_putc`, `netcons_flush` builds Ethernet/IP/UDP frames),
  `netcons_input` (commands, ARP replies), `netcons_intr` (reset, ddb),
  `netcons_deregister` (send lock first, then the driver cleared),
  `netcons_configure` (words from `BTINFO_NETCONS`, or on arm the
  `netcons=` kernel argument, commas as separators,
  `NC_HAVE_BOOTARGS`), `netcons_write` (the `cn_writetap`), driver hooks
  `struct netcons_ops`; options in `net/files.net`.  Ed25519 verify:
  `external/isc/libsodium/conf/files.libsodium` attribute
  `libsodium_sign`, `src/sodium_sign.c`.
- **`dev/pci/if_rge.c`** — `rge_netcons_send` (own DMA buffers,
  `txq_ncbuf`, `sc_nc_busy`), `rge_netcons_poll`; ring indices under
  `sc_lock` in `rge_start`.
- **`dev/pci/if_vioif.c`, `vioif_detach()`**; **`dev/pci/virtio.c`,
  `virtio_free_vq_after_reset()`** — the detach order
  ([Devices and drivers](Devices-and-drivers)); model
  `tests/models/dev/VioifDetach.tla`.
- **`dev/pci/if_vioif.c`, netcons** — `sc_nc_m[4]` mbufs from attach,
  `sc_nc_busy` under txq 0's `netq_lock`; `vioif_netcons_send`/`_poll`
  try the queue locks, pass over when forcing;
  `vioif_netcons_reap` reschedules `txc_deferred_transmit` if
  `txc_no_free_slots`; `netcons_input` before the stack in rx.
- **`dev/usb/usbnet.c`, netcons** — `unp_nc_chain[8]` on the TX pipe,
  `unp_nc_busy`/`unp_nc_stuck` bits; `usbnet_nc_send`: not forcing →
  `EBUSY` in interrupt, under a spin lock or with TX/bus lock held;
  forcing → no TX lock, `usbnet_nc_poll_enter` (bus lock tried unless
  `db_active`), `usbd_dopoll` ≤ 200 ms, unfinished → stuck, aborted by
  the next normal send; `usbnet_txeof` tries the TX lock when forcing;
  `netcons_input` in `usbnet_enqueue`/`usbnet_input`, `netcons_intr`
  from softint `unp_nc_si`.
- **`dev/ic/bcmgenet.c`, netcons** — console frames from the driver's
  own buffers, a per-descriptor record of which buffer each transmit
  descriptor holds, freed under the transmit lock the console's sends
  also take; console frames taken from the receive ring.
- **`arch/i386/stand/lib/exec.c`, `netcons_set()`; `bootmenu.c`;
  `efiboot/boot.c`** — the boot loader's `netcons` command and boot.cfg
  line, passed on as `struct btinfo_netcons` (`x86/include/bootinfo.h`).

### PCI and firmware

- **`dev/pci/pcivar.h`** — `struct pci_attach_args`;
  `PCI_INTR_TYPE_{INTX,MSI,MSIX,SIZE}`; `pci_intr_alloc()`,
  `pci_intr_establish_xname()`, `pci_intr_release()`.
- **`dev/pci/pci_map.c`** — `pci_mapreg_type()`, `pci_mapreg_info()`
  (BAR address and size, no mapping), `pci_mapreg_map()`.
- **`dev/pci/pci.c`** — `pci_get_capability()`,
  `pci_get/set_powerstate()`.
- **`sys/bus_proto.h`** — `BUS_SPACE_MAP_LINEAR` (then
  `bus_space_vaddr()` works), `BUS_SPACE_MAP_PREFETCHABLE`.
- **`dev/firmload.h`** — `firmware_open(driver, name, &fh)`,
  `firmware_get_size`, `firmware_read(fh, off, buf, len)`,
  `firmware_close`, `firmware_malloc(size)`,
  `firmware_free(buf, size)`; search path sysctl `hw.firmware.path`
  (default `/libdata/firmware`, `/usr/libdata/firmware`), directory per
  driver name.
- **`dev/firmload.c`, `firmware_open()`** — per path directory,
  `name` then `name.xz`; `firmware_xz_size()` (sizes from the xz
  index, cap 256 MiB), `firmware_xz_load()` (XZ Embedded,
  `XZ_SINGLE`: output buffer = dictionary); decompressed handles have
  `fh_vp == NULL` and read from `fh_data`.
- **`usr.sbin/btattach/init_bcm43xx.c`, `init_bcm43xx()`** — Broadcom UART
  Bluetooth patch load: reset, Read Local Name (2 s poll); only if no
  name, `-n` or the board's single `*.<hw.model>.hcd` (`firmware_find`);
  then the speed raised before download mode when the controller takes
  it, the `.hcd` commands replayed, the host back to the initial speed,
  reset, the speed set again (the clock command only from 3 Mbaud).
  Each reply awaited at most 1 s (`bcm43xx_cmd`, which returns the
  status or -1 for silence); a refused reset is a warning, silence
  fatal;
  `usr.sbin/btattach/firmload.c` searches `hw.firmware.path` from user
  space; files and per-board links in `external/broadcom/bcm43xx/Makefile`
  ([Firmware](Firmware#bluetooth-patch-files-btattach-and-broadcom-uart-controllers)).
- **`dev/fdt/fdt_serdev.c`, `fdt_serdev_init()`, `fdt_serdev_power()`**
  — power for a chip described as a UART's device-tree child, on the
  tty's first open and off after its last close; see
  [Bluetooth over a serial line](Bluetooth-over-a-serial-line#chips-behind-a-serial-port-and-their-power).
- **`external/bsd/xz-embedded/`** — `dist/` pristine (0BSD);
  `conf/files.xz_dec` (attribute `xz_dec`); `include/xz_config.h`
  (portable configuration, `__always_inline` with `inline`); rump:
  `rump/librump/rumpvfs/Makefile.rumpvfs`.
- **`external/bsd/drm2/include/linux/module.h`, `MODULE_FIRMWARE`** —
  a `static const char[]` in section `linux_firmware`, one per name
  (`__COUNTER__`); read back with `objcopy -O binary -j
  linux_firmware`.
- **`external/linux-firmware/`** (top of the tree) — `dist` submodule,
  `firmware.sh lists|resolve|sets|setlist`, `firmware.mk`,
  `<driver>/{DECLARED,FIRMWARE,MISSING,EXCLUDE}`.
- **`distrib/sets/lists/gpufw/mi`** — `.xz` files and symbolic links
  under `/libdata/firmware/{amdgpu,radeon,nouveau}`, flags
  `amdgpufirmware` etc.; **no `i915`**.  `share/mk/bsd.own.mk`:
  `FIRMWARESRCDIR`, `FIRMWARE_MISSING`; `distrib/sets/Makefile`:
  `check_FIRMWARE`.
- **`kern/subr_scanf.c`** — `sscanf`, `vsscanf` (FreeBSD's); in
  `<sys/systm.h>`.

### USB ([USB](USB))

- **`dev/usb/usbdi.c`** — `usbd_transfer`: a refused transfer taken
  off by name (`SIMPLEQ_REMOVE`) before the bus lock is dropped;
  `usbd_ar_pipe`: per head transfer, not started →
  `usbd_xfer_end_unstarted` (`USBD_CANCELLED`, callback, sync waiter
  woken) once `up_callingxfer` is clear; ended by another thread →
  `cv_wait(up_callingcv)`; else `upm_abort` and wait for its callback;
  then wait for any callback still running.  `usb_transfer_complete`:
  `sync`/`repeat`/`polling` read at entry, `up_callingcv` broadcast
  when a transfer leaves the queue and after each callback.
  `usbd_get_pipe_info`, `usbd_pipe_set_state_callback`,
  `usbd_pipe_state_changed` (bus lock held, not while polled),
  `usbd_pipe0_lost` (`up_lostcnt`, `up_losttime`;
  `USBD_RESTART_MAX` 5, `USBD_REATTACH_LOST_SECS` 60 in
  `usbdivar.h`).
- **`dev/usb/usb_subr.c`** — `usbd_reset_device` (records `ud_reset`,
  sleeps on `ub_resetcv`), `usbd_reset_device_explore` /
  `usbd_reset_device_run` in the event thread
  (`usbd_reset_lock_ifaces`: refuses with a second driver or an open
  pipe), `usbd_reset_device_recent`, `usbd_reset_device_block` /
  `unblock` from `usb_disconnect_port`; `usbd_remove_device` takes the
  device out of the bus table under the lock before freeing pipe 0.
- **`dev/usb/uhub.c`, `uhub_explore`** — `up_reattach` read and
  cleared under the bus lock; a reset request served when the port
  has no change; late reset changes ignored for a just-reset device;
  `up_lostcnt` cleared on a real connect change.  **`dev/usb/usb.c`**
  — `usb_discover` sets `ub_exploring`; `usb_detach` sets
  `ub_detaching`, waits out a pass, clears it and asks for a pass on a
  refused detach; `usb_needs_reattach`.
- **`dev/usb/xhci.c`** — `xhci_get_lock` (one `sc_lock` for both
  buses); `xhci_abortx` → `xhci_pipe_restart` (Stop or Reset
  Endpoint, `xhci_ring_noop`, `xhci_set_dequeue`; failure →
  `xhci_pipe_dead`); `xhci_recover_steps` (TT buffer, device halt),
  `xhci_recover_request`, `xhci_pipe_recover_async`;
  `XHCI_RECOVER_MAX` 8, `XHCI_RECOVER_WAIT_MS` 50 to `_MAX_MS` 1600;
  `hw.xhci.soft_retry`; `xhci_reset_device` (`ubm_resetdev`);
  `xhci_epstate`; test knobs under `XHCI_TEST`.
- **`dev/usb/usbnet.c`** — `usbnet_reset` / `usbnet_reset_job`
  (threadpool), `usbnet_reset_stopped`; `usbnet_stall_check`,
  `usbnet_stall_verdict` (`USBNET_STALL_*` constants),
  `usbnet_restart_rx`; link report from the PHY.
  **`dev/usb/if_ure.c`** — `ure_uno_reset`, no control request after
  one failed until reset.
- **`net/nd.c`** — `if_nud_lost` incremented in the PROBE → UNREACHABLE
  step; `nd_probe`, `nd_probe_now` (`ND_PROBE_NOW_SECS` 5 in
  `net/if.h`), `nd_probe_routers` hook; test
  `tests/rump/rumpkern/t_ndprobe`.
- Models `tests/models/usb/*`; man pages usbdi(9), usbnet(9), xhci(4),
  ure(4).

### Wi-Fi ([Wi-Fi and net80211](Wi-Fi-and-net80211))

- **`net80211/README`** — the two stacks, layout, rules, import
  steps, tests, locks.  `net80211/dist` pristine FreeBSD
  (`import.conf`); `*.h` generated wrappers (`gen-headers.py -c`
  checks); `ieee80211_netbsd.[ch]` the OS layer
  (`ieee80211_vap_deliver_data`, cloner, sysctl, kauth checks);
  `compat/ieee80211_compat.[ch]` FreeBSD interfaces
  (`ieee80211_compat_callout_drain` on `callout_lock_held`,
  `ieee80211_compat_rm_sleep` on `recmutex_sleep`, counters on
  percpu(9)); `ieee80211.c`, `ieee80211_radiotap.c` replacements;
  `ieee80211_ioctl.c` wrapper; `files.net80211` (attribute `wlan`,
  `-fwrapv`); `legacy/` (attribute `wlan_legacy`,
  `ieee80211_legacy_names.h`).
- **`dev/wtap`** — `if_wtap.c`, `wtap_netbsd.c`, `if_medium.c`,
  `plugins/visibility.c`; rump `librumpnet_wtap`, `librumpnet_wlan`
  (current stack), `librumpnet_net80211` (legacy).
- **`net/if.h`, `net/if.c`** — `SIOCIFCREATEARGS`,
  `struct if_cclonearg`, `IF_CLONE_ARGS_MAX` (1024),
  `IF_CLONE_WITH_ARGS_INITIALIZER()`, `if_clone_enter`/`_exit`,
  `if_clone_destroy_ifp`, `if_stats_extra`;
  `if_percpuq_create_flags(IF_PERCPUQ_COUNTED)`.
- **`kern/kern_timeout.c`, `callout_lock_held`**; **`kern/subr_sbuf.c`,
  `sys/sbuf.h`** — FreeBSD's sbuf on malloc(9), attribute `sbuf`.
- Tests `tests/net/net80211` (`t_crypto`, `t_wtap`, `kernspace`,
  `kernspace_wtap`), `tests/modules/t_wlan` with `wlan_tester`; models
  `tests/models/net/VapDeliver.tla`, `VapDestroy.tla`.

### Power, events, sysctl

- **`kern/kern_pmf.c`, `pmf_system_suspend()`** — refuses if any
  device lacks pmf handlers (`pmf_check_system_drivers()`); syncs;
  suspends leaves first; a failing handler is only logged (**gotcha**:
  not an abort).
- **`sys/sys/pmf.h`** — `pmf_device_register()` = `register1(...,
  NULL)` (no shutdown handler); class helpers.
- **`sys/sys/power.h`** — `PSWITCH_TYPE_*` (power, sleep, lid, reset,
  AC adapter, hotkey).
- **`sbin/devpubd`** — hooks in `/libexec/devpubd-hooks`
  (`01-makedev`, `02-wedgenames`), run by `devpubd-run-hooks`; `-f`
  foreground.
- **`sys/sys/sysctl.h`** — `sysctl_createv()`, `sysctl_teardown()`.
- **`drm2/drm/drm_sysctl.c`** — module parameters under `hw.drm2`.
- **`drm2/drm/drm_sysfs.c`, `drm_sysctl_pciinfo`** — also `hw.drm2.ofinfo.<minor>` (`platform:<node path> compatible=...` for a minor not on PCI);
  `hw.drm2.pciinfo.<minor>` (a function node: MIB + minor); string
  `pci:d:b:d.f vendor= device= subvendor= subdevice= revision=`; PCI
  function from the first `dev_is_pci` ancestor of `minor->dev->dev`
  (virtio-gpu → virtio-pci); none for accel or non-PCI nodes.

### Memory and DMA

- **`common/include/linux/slab.h`, `kmalloc()`** — up to a page: size
  header (`struct linux_malloc`) + `kmem_intr_alloc()`, total
  `LINUX_KMALLOC_TOTAL` (at least one byte after the header); above:
  `linux_kmalloc_large`.  `kfree`/`ksize`: `linux_kmalloc_is_run`
  (page-aligned) → `linux_kfree_run`/`linux_kmalloc_run_size`.
- **kmem contiguity** — kmem caches stop at `PAGE_SIZE`
  (`kmem_create_caches`), pool pages are one page
  (`pool_allocator_kmem`); larger: `uvm_km_kmem_alloc`
  (`sys/kern/subr_kmem.c`).
- **`common/linux/linux_slab.c`** — runs: `lk_run_take`
  (`uvm_pglistalloc`, `PMAP_MAP_POOLPAGE` under `LINUX_KMALLOC_DIRECT`,
  else `uvm_km_alloc` VA + `pmap_kenter_pa`), `lk_tree` (rbtree by
  address), `lk_cache[]` by page count (`LK_NCLASS` 128,
  `lk_cachemax` = max(128, npages/512)), `lk_trim` callout (5 s idle),
  `lk_backoff` (hz/10 doubling to 10 s), `lnxkfree` workqueue
  (`struct lkdefer` in the run), evcnts "linux kmalloc"/"contig
  new|reused|fallback"; `linux_kmalloc_fini` from `linux_fini`.
  Under `_RUMPKERNEL`: kmem with a header only, `linux_kmalloc_run`
  returns NULL; `<linux/slab.h>` `linux_kmalloc_is_run` false.
- **`drm2/linux/linux_page.c`, `kvmalloc()`** — `kmalloc` up to a page
  or without `__GFP_WAIT`; else `linux_kmalloc_run` up to
  `KVMALLOC_RUN_MAX` (4 MB), else `vmalloc_gfp`; `vmemdup_user` on it.
- **`drm2/include/linux/scatterlist.h`** — `nb_kva` set by
  `sg_set_buf`; `linux_dma.c` `sg_buf_contiguous` (pmap_extract per
  page), `dma_map_sg` refuses a split entry.
- **`drm2/linux/linux_virtio.c`, `sgs_to_segs`** — `nb_kva` entries
  walked per page, `seg_append` merges adjacent; `LVIO_MAXSEGS` 256 per
  direction, per-queue `lv_segs`/`lv_ds` scratch
  (`linux_virtio_netbsd.c`) under the caller's queue lock;
  `lvio_vq_add` refuses more segments than `vq_num` with `E2BIG`;
  indirect tables of `LVIO_MAXSEGS`.
- **`drm2/include/linux/mm_types.h`** — `struct page` is a
  `struct vm_page`; `lru`, `mapping`, `private` overlay `pageq`,
  `loan_count`/`wire_count`, `offset` (**gotcha**: never `pdqueue`,
  which the page daemon may still be using after a page is freed).
- **`drm2/linux/linux_page.c`** — `alloc_pages` (Linux's waiting rules
  for orders), `vmap`/`vmap_pfn`, `ioremap*`, `memremap`, and the
  registry that lets `vunmap`/`iounmap` find a mapping's size.
- **`common/include/linux/gfp.h`, `slab.h`** — GFP flags; kmalloc
  asks kmem(9) only whether it may sleep.
- **`drm2/linux/linux_mmap.c`** — mmap of Linux files: VMAs as UVM
  objects with `pgo_fault`, `vmf_insert_pfn(_prot)`, `remap_pfn_range`,
  `mmap_read_*`.  `vm_area_struct` and `vm_fault` in
  `drm2/include/linux/mm_types.h`, the API in `mm.h`.
- **`sys/uvm/uvm_device.c`, `udv_fault()`** — the simplest `pgo_fault`
  in the tree: object offset from the map entry, `pmap_enter` with
  `PMAP_CANFAIL`, `uvmfault_unlockall`.
- **`drm2/linux/linux_shmem.c`, `drm2/include/linux/shmem_fs.h`,
  `folio_batch.h`** — shmem files on anonymous objects; folio
  references as wirings.
- **`sys/uvm/uvm_aobj.h`, `uvm_aobj.c`** — anonymous objects; swap
  slots per page (`uao_find_swslot()`, `uao_dropswap()`,
  `uao_dropswap_range()` -- page indices), available to modules on
  every kernel (aiBSD).  **Gotcha**: such declarations depend on
  `VMSWAP`, which modules do not see.
- **`sys/uvm/uvm_page.c`, `uvm_pagereplace()`** — put a new page in an
  object in place of an old one (used to move shmem pages below 4 GiB).
- **`sys/uvm/uvm_object.c`** — `uvm_obj_wirepages()` /
  `uvm_obj_unwirepages()`: bring an object's pages in and wire them;
  for anonymous objects also marks them dirty and frees their swap
  copy.
- **`sys/uvm/uvm_pglist.c`** — `uvm_pglistalloc()`: the range check
  (`EINVAL`), the simple path (`uvm_pglistalloc_simple()`,
  `uvm_pglistalloc_s_ps()`: hint read once, all bucket locks) and the
  contiguous path `uvm_pglistalloc_contig()`: rounds of a free pass and
  a relocation pass, then the decision by cause (`struct
  uvm_contig_why`: wait with `uvm_extrapages` and a ticket, retry after
  a tick, `uvm_pool_drain_all()` gated by `uvm_contig_poolfloor`); the
  one scanner `uvm_contig_scan()` / `uvm_contig_scan_ps()` (start hint
  and wrap-around, unlocked look `uvm_contig_page_hint()` from the
  candidate's end); `uvm_contig_take_free()` (all bucket locks only to
  re-check and take) and `uvm_contig_take()` (free pages first, the
  up-front memory check, relocation, refusal counted, everything freed
  on failure); the wait path: `struct uvm_page_spare` (in
  `uvm_page.h`), `uvm_contig_spare_add()` / `_trim()` (the cap),
  tags in `pg->offset` (`UVM_CONTIG_SPARE_TAG`, `_HELD_TAG`,
  `_FRESH_TAG`; doubled on 32-bit), `uvm_contig_other()` (giving way
  by tag), `uvm_contig_turn_enter()` / `_exit()` (turns in front of
  the contig lock), `uvm_contig_want_free()` (`uvm_extrapages` as a
  maximum); per-size statistics `vm.contig.stats` (`struct
  uvm_contigstat`, `UVM_CONTIG_ORDERS` in `uvm_extern.h`; printed by
  `vmstat -F`); the aggressive loop (`uvm_pglistalloc_contig_aggressive()`)
  where pages are not relocated; "uvm contig" event counters, SDT
  probes `uvm:contig:{request,done}`, `vm.contig.relocate`;
  `vm.fragmentation` and its paced walker thread (`uvm_frag_thread()`,
  `uvm_frag_pace()`); `struct uvm_fragstat` in `uvm_extern.h`
  ([Contiguous physical memory](Contiguous-physical-memory)).
- **`sys/uvm/uvm_relocate.c`, `uvm_page_relocate(pg, spare)`** — move one page's
  contents and identity to a new page: interlock pre-check (kind,
  queued), owner try-lock, re-check, `pmap_page_protect(NONE)`,
  dirtiness from `pmap_is_modified`, `pmap_copy_page`,
  `uvm_pagereplace` or the anon's page swapped, replacement of the same
  colour (`UVM_FLAG_COLORMATCH`), enqueued cold by the policy's own
  meaning of "queued"; `uvm_page_relocate_safe` from
  `PMAP_PAGE_PROTECT_SYNC`.
- **`PMAP_PAGE_PROTECT_SYNC`** — in `sys/arch/x86/include/pmap.h` and
  `sys/arch/aarch64/include/pmap.h`; documented in
  `share/man/man9/pmap.9`.
- **`sys/kern/subr_pool.c`** — `pool_reclaim()` /
  `pool_reclaim1(pp, now)` (cache invalidation, empty pages older than
  `pool_inactive_time`), `pool_drain()` (one pool, round-robin),
  `pool_drain_all()` (every pool, every empty page, `pr_refcnt` and
  `pc_refcnt` held), `pool_destroy()` and
  `pool_cache_bootstrap_destroy()` waiting on `pool_busy`,
  `pool_drain_hold()` / `pool_drain_rele()` (both references, for
  `pool_drain` and `pool_drain_all`), `pool_cache_invalidate()`.
- **`sys/uvm/uvm_pdaemon.c`, `uvm_pool_drain_all()`** — asks the
  `pooldrain` thread (`uvmpd_pool_drain_thread()`, which serves it
  first in its round) for a full drain and waits, bounded by four times
  `uvmpd_pool_drain_all_lat`; returns whether the pools were drained,
  false before the thread exists; `uvm_wait_prepare()` / `uvm_wait()` (the ticket);
  `uvm_extrapages` in `uvmpd_tune()`.  Results `UVM_RELOC_*` in `uvm_page.h`.
- **`usr.bin/vmstat/vmstat.c`** — `-F`: the free-run table from
  `vm.fragmentation.stats`.
- **`tests/modules/contig_tester/`, `tests/modules/t_contig.c`** — a
  test-only module that fragments each free list on request with
  unmovable or movable, pattern-filled pages, fills, starves and
  squeezes memory, sets up requests that must wait and be served
  (`served`, `served2`, `served_same`), and sweeps, verifies, profiles
  what pages would cost to free, takes a census and drains pools
  (`kern.contig_test`); the cases `report`, `counters`, `fragmented`,
  `straddle`, `relocate`, `relocate_served`, `relocate_served_two`,
  `relocate_served_same`, `relocate_wait`, `unmovable`,
  `relocate_anon`, `relocate_file`.
- **`sys/uvm/uvm_pdpolicy_clock.c`** — page-queue intents: dequeues are
  batched per CPU and realized later (`uvmpdpol_pagerealize`).
- **`drm2/include/linux/scatterlist.h`** — Linux's scatterlist
  (chained tables, iterators, building from pages), ported from
  FreeBSD's LinuxKPI.
- **`sys/arch/arm/arm32/bus_dma.c`**, **`sys/arch/riscv/riscv/bus_dma.c`**
  — `_bus_dmamap_load_raw()` passes "not coherent";
  `_bus_dmamap_load_paddr()` takes coherence from the tag's ranges;
  syncs skip coherent segments; a raw-loaded map synced segment by
  segment through the direct map (coherent ones first excluded), its
  bounce state cleared at load.
- **`drm2/include/linux/scatterlist.h`** — `sg_page_count` /
  `sg_dma_page_count`, `__sg_page_iter_next` /
  `__sg_page_iter_dma_next`; test `tests/dev/drm/t_linux_misc`
  (`misc_sg_iter`).
- **`drm2/include/drm/bus_dma_hacks.h`, `bus_dmamap_load_pages()`** —
  hand-built segments, zeroed before the address and length are set
  (as in `linux_dma.c` and `linux_virtio_netbsd.c`).
- **`sys/kern/kern_cpufreq.c`**, **`sys/sys/cpufreq.h`** — clock
  domains (`cpufreq_domain_register`), load from the idle LWP's time
  (`cpufreq_idle_done` from `updatertime` in `kern_synch.c`,
  `cpufreq_tick` from `hardclock` in `kern_clock.c`), range domains
  (`ca_range`, `cpufreq_range`, `cpufreq_range_thread`), requests
  (`cpufreq_req_add`, `cpufreq_req_add_cpu`, `CPUFREQ_REQ_FIRMWARE`),
  `cpufreq_domain_unregister` (barrier before the soft interrupt goes);
  `cpufreq_domain_suspend`/`cpufreq_domain_resume` (counted, the
  drivers' power handlers); `kern.cpufreq.ungoverned`;
  acpicpu's "cpu" domain in `dev/acpi/acpi_cpu.c`, `cpufreq_pick`, one thread per domain, sysctl
  `kern.cpufreq`; first driver `arch/evbarm/rpi/rpi_vcmbox.c`.
- **`sys/dev/wscons/wsmux.c`, `wsmux_detach_sc()`**;
  **`wsevent.c`, `wsevent_fini()`** — a child closed by the mux only if
  opened through it (`me_evp` set and not `&me_evar`); `selnotify`
  before `seldestroy` on the way out.
- **`sys/dev/acpi/acpi_dev.c`, `acpi_find_table()`,
  `acpi_find_table_listed()`** — which addresses `/dev/acpi` serves;
  every table the XSDT/RSDT lists, entries read with `memcpy`.
- **`sys/dev/ic/tpm.c`**, **`sys/dev/acpi/tpm_acpi.c`**,
  **`sys/dev/acpi/tpm_crb.c`** — tpm(4): TIS and CRB (control area,
  start methods, buffers mapped with `AcpiOsMapMemory`), the entropy
  exclusion, `TPM2_Shutdown`/`TPM2_Startup(STATE)` across suspend
  ([Firmware](Firmware#tpms-two-register-interfaces-one-driver)).
- **`sys/dev/acpi/acpi_cppc.c`**, **`acpi_cppc_acpi.c`**,
  **`acpi_cppcvar.h`** (`struct acpicppc_md`); **`sys/arch/x86/acpi/acpi_cppc_x86.c`**
  — acpicppc(4) (manual `share/man/man4/acpicppc.4`): `_CPC` entries,
  FFH as MSR bit fields by cross-call, levels to rates through the
  nominal level, kernel-governed domains without autonomous selection
  (`cppc_rates`, domains from `_PSD`), the AMD preferred-core correction; `x86_selfgov_present`
  (`identcpu.c`); `rdmsr_safe` and `wrmsr_safe` in
  `sys/arch/{amd64/amd64,i386/i386}/cpufunc.S`.
- **`sys/arch/x86/x86/hwp.c`** — hwp(4) (manual `share/man/man4/man4.x86/hwp.4`): HWP switched on per CPU by
  cross-call in a `config_finalize` hook, `MSR_HWP_CAPABILITIES` into
  range domains, `MSR_HWP_REQUEST` (or the energy-performance bias),
  rate from APERF/MPERF; acpicpu's `_PPC` as a firmware ceiling
  request.
- **`sys/dev/mm.c`, `mm_mmap()`**; `mm_md_mmap_flags()` (aarch64:
  `aarch64_machdep.c`) — `/dev/mem` mapping attributes.
- **`sys/kern/kern_sysctl.c`** — `sysctl_createv()` and
  `sysctl_createv_num()` (the node's number, taken under the tree
  lock), both on `sysctl_vcreatev()`; `sysctl_realloc()` doubling a
  child array and freeing the old (`SYSCTL_DEFSIZE` in `sys/sysctl.h`);
  sysctl(9) on how long a node's address is good.  Model:
  `tests/models/kern/SysctlNode.tla`.
- **`sys/dev/clk/clk.c`** — `hw.clk`: numbers from
  `sysctl_createv_num()`, later nodes created by full MIB path.
- **`drm2/include/linux/dma-mapping.h`, `drm2/linux/linux_dma.c`** —
  the DMA API on bus_dma, per Linux `struct device` (`dev->dma_nb`, set
  up by `linux_pci.c`): masks → tags, single and sg mappings, coherent
  and write-combining allocations.
- **`sys/uvm/uvm_extern.h`** — `uao_create()`, `uvm_pglistalloc()`;
  **`share/doc/papers/bus_dma`** — Thorpe's paper.
- **`kern/subr_pool.c`, `pool_grow`** — `PR_GROWING` set by the first
  grower, which drops `pr_lock` only if `PR_WAITOK`; a later
  `PR_WAITOK` caller waits on `pr_cv` and returns `ERESTART`; a
  no-wait caller finding the flag grows beside (`beside`), lock held,
  and leaves the flag; the owner clears it and broadcasts.  Model
  `tests/models/kern/PoolGrow.tla`; test
  `tests/rump/rumpkern/t_pool_grow`; pool(9) on when `PR_NOWAIT`
  returns NULL.

### UVM pages, free lists and queues ([UVM internals](UVM-internals))

- **`sys/uvm/uvm_page.h`** — `struct vm_page` with its field-lock
  markings (o, i, o&i) and the page-identity comment (its mention of a
  red-black tree and `uvm_fpageqlock` is out of date); `PG_*` and
  `PQ_*` flags, `PG_STAT`, `PG_SWAPBACKED`; `UVM_PAGE_STATUS_*`; the
  free list and bucket cached in the low bits of `phys_addr`.
- **`sys/uvm/uvm_page.c`** — `uvm_pageinsert_object()` /
  `uvm_pageremove_object()` (per-kind counters, the vnode hold);
  `uvm_pagealloc_strat()`, `uvm_pagealloc_pgfl()`,
  `uvm_pagealloc_pgb()` (reserves checked per bucket);
  `uvm_pagefree()`; `uvm_pagereplace()`, `uvm_pagerealloc()`;
  `uvm_pagewire()` / `uvm_pageunwire()`; `uvm_pageactivate()` and
  friends, `uvm_pageunlock()` (hands intents to the policy);
  `uvm_pagewait()`, `uvm_page_unbusy()`; `uvm_page_rebucket()`,
  `uvm_page_redim()` (NUMA or package buckets, the pfn stripe);
  `uvm_pgfl_lock()`; `uvm_page_printit()` (ddb `show page`).
- **`sys/uvm/uvm_page_status.c`** — `uvm_pagegetdirty()`,
  `uvm_pagemarkdirty()`, `uvm_pagecheckdirty()`: three-valued
  dirtiness, the radix-tree dirty tag, `pmap_clear_modify`.
- **`sys/uvm/uvm_pglist.h`** — `uvm.page_free[]` → buckets → colours,
  `PGFL_MAX_BUCKETS`, `uvm_freelist_locks[]`.
- **`sys/uvm/uvm_pgflcache.c`** — the per-CPU free page cache
  (`MAXPGS`, `FILLPGS`), `uvm_pgflcache_pause()` / `_resume()`
  (counting, cross-call), `uvm_pgflcache_start()`.
- **`sys/uvm/uvm_pdaemon.c`** — `uvmpd_trylockowner()` (from a page to
  its owner's lock: interlock, try-lock, `rw_obj_hold`, re-check);
  `uvmpd_scan_queue()`; `uvmpd_tune()` (`freemin`, `freetarg`);
  `uvm_kick_pdaemon()`, `uvm_wait()`; `uvm_reclaimable()`.
- **`sys/uvm/uvm_pdpolicy_clock.c`** — `uvmpdpol_selectvictim()`,
  `uvmpdpol_scaninit()` (per-kind minimum and maximum shares),
  `uvmpdpol_pagerealize()`, `uvmpdpol_flush()`, `uvmpdpol_idle()`,
  `uvmpdpol_pageisqueued_p()`, `uvmpdpol_pageactivate_p()`; intents
  set by `uvmpdpol_set_intent()` in `uvm_pdpolicy.h`.
- **`sys/uvm/uvm_loan.c`** — loans O->K, A->K, O->A; `uvm_loanpage()`
  (refuses wired pages, keeps the page queued), `uvm_unloanpage()`
  (frees orphans), `uvm_loanbreak()`, `uvm_loanbreak_anon()`.
- **`sys/uvm/uvm_fault.c`** — `upper_lock_type` / `lower_lock_type`,
  `rw_tryupgrade` or restart; `pmap_enter` under the owners' locks.
- **`sys/uvm/uvm_bio.c`** — UBC windows: `ubc_fault()` (managed
  mappings); `UBC_FAULTBUSY` and `ubc_alloc_direct()` (unmanaged
  access, pages kept busy).
- **`sys/uvm/uvm_km.c`, `uvm_km_alloc()`** — pageable kernel memory in
  `uvm_kernel_object`; wired kernel memory as unowned pages and
  `pmap_kenter_pa`.
- **`sys/uvm/uvm_object.c`, `uvm_obj_setlock()`**; **`sys/uvm/uvm_amap.c`,
  `amap_copy()`** — shared object locks; amaps that share one lock.
- **`common/lib/libc/gen/radixtree.c`** — `uo_pages`: 16-slot nodes
  from `kmem_intr_alloc(KM_NOSLEEP)`, tags.
- **`sys/arch/x86/x86/x86_machdep.c`, `x86_freelists[]`,
  `x86_load_region()`** — amd64's free lists by address limit.
- **`sys/uvm/uvm_swap.c`, `uvm_swapisfull()`** — "full" counts pages
  that live only in swap.
- **`sys/uvm/uvm_glue.c`, `uvm_scheduler()`** — the once-a-second
  page daemon check; starts the per-CPU caches.
- **`sys/arch/x86/x86/pmap.c`** — page-table pages in `pm_obj[]` with
  `pm_dummy_lock` and `uanon` reused (`pmap_ptp_range_set()`): owners
  that are not UVM's; `pmap_pp_remove()` → `pmap_tlb_shootnow()`
  (`x86_tlb.c`), which waits for the other CPUs.
- **`sys/uvm/uvm_pdpolicy_clockpro.c`** — CLOCK-Pro (`options
  PDPOLICY_CLOCKPRO`): hot, cold and non-resident test pages;
  `uvmpdpol_pagerealize()` takes the policy lock, then the page's
  interlock; `uvmpdpol_pageisqueued_p()` by real queue membership.
  `clockpro_movereferencebit()` only tries locks
  (`uvmpd_tryownerlock()` in `uvm_pdaemon.c`: held already as writer,
  or taken now); modelled in `tests/models/uvm/ClockProLock.tla`.
- **`regress/sys/uvm/pdsim/`** — the policies in a user process over a
  reference trace: `pdsim.h` stands in for the kernel (mutexes that
  record their holder), `pdsim.c` drives a policy; README.
- **`drm2/linux/linux_irq.c`, `synchronize_irq()`** — a
  high-priority cross call; **`drm2/linux/linux_platform.c`** — the
  platform device's own DMA mask.
- **`drm2/linux/linux_file.c`, `fd_install()`** — each installation
  gets its own `file_t` holding one reference to the Linux file, which
  counts them (`f_bsdfiles` in `include/linux/fs.h`); the non-blocking
  flag copied per read and write.
- **xsrc `external/mit/xorg-server/dist/hw/xfree86/common/xf86Init.c`,
  `InitOutput()`** — of the built-in configuration's screens on
  framebuffer slots, the first whose PreInit succeeds is kept
  (`xf86ScreenIsBuiltinFb()`); **`xf86AutoConfig.c`** — the NetBSD list
  of candidate drivers (PCI match, `modesetting`, `wsfb`).
- **`usr.bin/timeout/timeout.c`, `send_signal()`** — the group, and the
  command directly when it has left the group; test
  `tests/usr.bin/timeout` (`t_timeout`, `h_newpgrp`).
- **xsrc `external/mit/libdrm/dist/xf86drm.c`, `drm_netbsd_ofinfo()`**
  — a non-PCI DRM device as a platform device from
  `hw.drm2.ofinfo.<minor>` (path, compatible list), used by
  `drmGetDevice2()` / `drmGetDevices2()`.
- **xsrc Mesa `src/gallium/auxiliary/pipe-loader/pipe_loader_drm.c`,
  `pipe_loader_get_compatible_render_capable_device_fds()`** and
  **`src/gallium/winsys/kmsro/drm/kmsro_drm_winsys.c`** — pairing a
  display-only device with a platform render device (driver list from
  the `GALLIUM_*` defines), the renderonly object.
- **`sys/conf/mkldscript.sh`** — the linker script of `MKLDSCRIPT`
  modules: link-set bounds defined inside each set's output section.
- **`common/linux/linux_work.c`** — `queue_work` / `disable_work`:
  `acquire_work` then the disable count, `unclaim_work`, the barrier;
  `cancel_delayed_work_sync()` waiting in every state; one disable
  count for plain, delayed and rcu work; flush by batch count
  (`wq_gen`, `wq_inbatch`); rcu work waiting on `wq_rcu`
  (`work_awaits_rcu`), dropped by its callback when disabled.  Models:
  `tests/models/linux/WorkDisable.tla`, `DelayedWork.tla`,
  `WorkFlush.tla`, `RcuWork.tla`,
  `WorkDisableBarrier.c`.
- **`tests/models/`** — models of kernel protocols
  ([Models of kernel protocols](Models-of-kernel-protocols)):
  `uvm/PoolDrain.tla`, `uvm/ContigSpare.tla`, `uvm/ClockProLock.tla`,
  `dma/FreshPage.tla`, `kern/SysctlNode.tla`, `linux/WorkDisable.tla`,
  `linux/DelayedWork.tla`, `linux/WorkFlush.tla`, `kern/CalloutMove.tla`, `kern/Taskqueue.tla`, `kern/Recmutex.tla`, `kern/CalloutLock.tla`, `kern/EntropyCold.tla`, `kern/CpuFreq.tla`, `kern/CpuFreqGone.tla`, `kern/CpuFreqPick.c`, `kern/CpuFreqSleep.tla`, `acpi/CppcRates.run.c` (run, not model-checked), `dev/VioifDetach.tla`, `vfs/NfsRootPath.tla`, `linux/WwMutex.tla`, `linux/ResvWalk.tla`, `linux/RcuWork.tla`,
  `vfs/HoldReplay.tla` and `vfs/HoldPaths.tla` (K16's design),
  `uvm/RelocTlb.tla`, `x86/TlbShoot.tla`, `x86/MemType.tla` (and
  `MemType_guard`) and
  their `.cfg` files, the C model `linux/WorkDisableBarrier.c`
  (CBMC, `--mm tso`, must fail with `-DNO_BARRIER`),
  `MANIFEST` (function text SHA-256), `check-sync`, `run-models`,
  README.
- **`sys/arch/x86/x86/bus_dma.c`, `_bus_dmamem_alloc_range()`** —
  `uvm_pglistalloc` with the tag's range, waiting unless
  `BUS_DMA_NOWAIT`.
- **`sys/arch/aarch64/aarch64/cpufunc_asm_armv8.S`** — TLB
  invalidation by broadcast instructions (`tlbi ...is`, `dsb ish`).

### CTF and DTrace's type data

See [CTF](CTF-type-data-for-DTrace).

- **`external/bsd/elftoolchain/dist/libdwarf/libdwarf_attr.c`,
  `_dwarf_attr_init()`** — form sizes as attributes are read
  (`DW_FORM_strx2` two bytes); test `tests/usr.bin/ctfconvert`
  (`h_strx2.S`, a DWARF 5 object whose names use `strx2`, its string
  offsets relocations with the checked name last);
  **`libdwarf_elf_init.c`, `_dwarf_elf_apply_rel_reloc()` /
  `_dwarf_elf_apply_rela_reloc()`** — a relocation that ends at the
  section's end is applied.

- **`lib/libsa/loadfile_elf32.c`** — the boot loader keeps the
  kernel's `.SUNW_ctf` with the symbol table it loads.
- **`kern/kern_ksyms.c`, `ksyms_addsyms_elf()`/`addsymtab()`** — finds
  `.SUNW_ctf` in that image (`sd_ctfstart`, `sd_ctfsize`); sorts the
  symbols and, with `KDTRACE_HOOKS`, records `sd_nmap[original index]
  = sorted index + 1` (0 = dropped).  CTF's object and function
  sections follow the *original* order (**gotcha**).  `/dev/ksyms`
  exports the section.
- **`kern/kern_ctf.c`, `mod_ctf_get()`** — a module's (or `netbsd`'s)
  symbols, `nmap` and CTF; checks magic, accepts versions 2 and 3,
  inflates a compressed container (header uncompressed); cached as
  specificdata under `fbt_module_key`.
- **`external/cddl/osnet/dev/fbt/fbt.c`** — `fbt_ctfoff_init()`
  (symbol index → CTF entry offset, through `nmap`),
  `fbt_typoff_init()` (type ID → offset, two passes),
  `fbt_getargdesc()`, `fbt_type_name()`; per-version decoding in
  `fbt_get_ctt_info/size/index()` and `fbt_ctf_word()` (2- or 4-byte
  IDs, read at their width).
- **`external/cddl/osnet/dist/lib/libdtrace/common/dt_open.c`,
  `dtrace_open()`** — on NetBSD loads `dtrace`, `dtrace_sdt`,
  `dtrace_fbt`, `dtrace_syscall` with `modctl`; any error but `EEXIST`
  fails the open as "DTrace device not available" (**gotcha**: all four
  are required).
- **`.../libdtrace/common/dt_module.c`, `dt_module_update()`** — CTF
  for `netbsd` from `/dev/ksyms`, for other modules from the `.kmod`
  under `/stand/<machine>/<osrelease>/modules/`, not from the kernel.
- **`.../libdtrace/common/dt_lex.l`** — `id_or_type()` looks one
  character ahead and `unput()`s it; flex's `input()` returns 0 at end
  of input, so the `unput` wrapper skips 0 and `EOF`.
- **`kern/kern_module.c`, `module_fetch_info()`** — a loaded module's
  `modinfo_t` through the pointer in its `link_set_modules` section.

### Time

- **`sys/kernel.h`** — `getticks()`; compat `jiffies` is `getticks()`.
- **Idle CPUs without a tick**
  ([K9](Plan-high-resolution-timers-and-realtime#idle-cpus-without-a-tick)) —
  `kern/kern_clock.c`: `getticks()`, `hardclock_bytime` (offset fixed
  at the first clockintr hardclock), `hardclock_keep`/`tick_raise`
  (CAS that only raises), `tick_stop_ok`, `tick_stop`,
  `tick_restart`, `tick_allstopped`/`tick_catchup`;
  `kern/kern_tc.c`: `tc_retire` (the interrupt timecounter),
  `tc_ticktock_n` (`mutex_tryenter`), `tc_windup_now`, the coarse
  clocks' catch-up; `kern/kern_idle.c`: `clockintr_idle_enter`/`_exit`
  around `cpu_idle()`; `kern/kern_clockintr.c`:
  `clockintr_hardclock_stop` (`CQ_TICKLESS`, the windup bound),
  `clockintr_hardclock_restart` (skipped periods to `CP_IDLE`),
  `clockintr_hardclock_pull`, `clockintr_cp_idle`, `CLOCKINTR_MAXWAIT`
  and `clockintr_ns2cycles` (`sys/clockintr.h`; used by `x86/lapic.c`
  and `arm/cortex/gtmr.c`), `kern.clockintr.tickless`;
  `kern/kern_timeout.c`: `cc_busy`, `callout_wheel_next`,
  `callout_wheel_catchup`, `callout_idle_enter`/`_exit`,
  `callout_cpu_current`, `callout_todo_wake`; `kern.cp_time` in
  `kern/init_sysctl.c` and `/proc/stat` in
  `miscfs/procfs/procfs_linux.c` add the periods being skipped.  Model
  `tests/models/kern/TickIdle.tla`.
- **64-bit timecounters and the windup bound**
  ([K9](Plan-high-resolution-timers-and-realtime#idle-cpus-without-a-tick)) —
  `sys/timetc.h`: `tc_get_timecount64`, `tc_counter_mask64`;
  `kern/kern_tc.c`: `tc_read`, `tc_mask`, `th_large_delta`,
  `tc_mul128`, `bintime_add_tc_delta`; `x86/tsc.c`
  `tsc_get_timecount64`, `arm/cortex/gtmr.c` `gtmr_get_timecount64`
  (56 bits); `kern/kern_clockintr.c` `clockintr_windup_bound`;
  `kern/kern_ntptime.c` `ntp_wants_each_second`; `sys/timevar.h`
  `tick_coarse_catchup` in `getuptime`, `getrealtime`,
  `getuptime32`.  Check `tests/models/kern/TcScale.run.c`;
  timecounter(9).
- **Timers only while there is something to time**
  ([K9](Plan-high-resolution-timers-and-realtime#timers-only-while-there-is-something-to-time)) —
  `kern/uipc_domain.c`: `pftimo_want`, `pffasttimo_want`,
  `pfslowtimo_want`, `pffasttimo`/`pfslowtimo` (token given back,
  `membar_sync`, `pr_*timo` return whether more), callers in
  `netinet/ip_reass.c`, `netinet6/frag6.c`, `igmp.c`, `ip_flow.c`,
  `ip6_flow.c`, the drains in `if_arp.c` and `tcp_subr.c`;
  `netinet/tcp_var.h` `tcp_now()`, `tcp_subr.c` `tcp_iss_offset()`;
  `net/route.c` `rt_timer_arm_locked()`; `netinet6/nd6.c`
  `nd6_timer_due()`, `nd6_timer_kick()` (generation under
  `nd6_timer_lock`), called from `in6_update_ifa1()` in `in6.c`.
- **`kern/kern_clockintr.c`, `sys/clockintr.h`** — clockintr(9)
  ([K9 layer 1](Plan-high-resolution-timers-and-realtime#layer-1-clock-interrupt-queues)):
  `struct clockqueue` per CPU (`cq_mtx` spin at `IPL_SCHED`,
  `cq_pend` by expiry, `cq_armed`, `CQ_DISPATCHING`,
  `CQ_IGNORE_REQUEST`, `cq_gen` for the statistics);
  `clockintr_cpu_init` (hardclock event, staggered by
  `cpu_index`), `clockintr_dispatch` (time checked again before
  giving up, lock dropped per callback, rearm for the head at the end,
  ArmedCovers `KASSERT`), `clockrequest_advance`,
  `clockintr_schedule_locked` (owner reprograms, others
  `ipi_trigger(clockintr_kick_ipi)` unless dispatching),
  `clockintr_cancel_locked`, `clockintr_unbind` (`CL_BARRIER`);
  `kern.clockintr.*`.  Model `tests/models/kern/ClockIntr.tla`.
- **`arch/x86/x86/lapic.c`** — `lapic_rearm` (TSC deadline to
  `MSR_TSC_DEADLINE`, or the count-down; capped at
  `CLOCKINTR_MAXWAIT`),
  `lapic_trigger`, `lapic_oneshot_start` (`x86_mfence` after the LVT
  write in xAPIC mode), `lapic_clockintr` (dispatch or periodic
  `hardclock`), `lapic_reset` (resume), `lapic_clockintr_start`
  (`tc_detach` of the lapic timecounter, `delay_func = tsc_delay`,
  `xc_broadcast` of `lapic_clockintr_start_cpu`), knobs
  `lapic_oneshot`, `lapic_tscdeadline`; called from
  `cpu_boot_secondary_processors()` in `x86/cpu.c` right after
  `tsc_tc_init()`; `tsc_delay_usable()` in `x86/tsc.c`.
- **`kern/kern_lwp.c`, `lwp_userret()`** — the unlocked `l_flag` read,
  then `LW_WSUSPEND` checked again under `p_lock` and the LWP lock
  before suspending; `lwp_continue()`.  Test
  `tests/lib/libpthread/t_explicit_sched`; model
  `tests/models/kern/LwpContinue.tla`.
- **`tests/kernel/t_wakelat`, `h_wakelat.c`** — wakeup lateness by
  clock, class and load; fails on an early wakeup.
- **`kern/kern_timeout.c`, time callouts** — `callout_schedule_ns_locked`
  (key = when + slack, `callout_tree_insert`, `callout_event_arm` if
  the key is below `cc_armed`; a todo-list callout moved later stays
  there), `callout_tree_take_due` (by `c_when`), `callout_clockintr`
  (only `softint_schedule`), `callout_event_rearm` (Covered
  `KASSERT`), `callout_softclock` (NoEarly `KASSERT`; not-due ones back
  on the tree), `callout_hardclock` takes due ones where clockintr does
  not run, `callout_init_cpu_clockintr`; `callout_nsecuptime`.  Model
  `tests/models/kern/CalloutTime.tla`.
- **Deadline sleeps** — `kern_sleepq.c` `sleepq_block_ns` (the LWP's
  `l_timeout_ch` via `callout_schedule_ns`); `kern_synch.c`
  `kpause_ns`; `kern_condvar.c` `cv_timedwait_ns`,
  `cv_timedwait_sig_ns`, `cv_timedwaitbt` (epsilon as slack, one
  deadline `start + left`); `subr_time.c` `ts2deadline`, `tsdeadline`
  (`TSDEADLINE_MAX` 2^33 s).  Callers: `kern_time.c` (nanosleep,
  timers, `timer_min_ns` and its sysctl), `sys_lwp.c` (park),
  `sys_futex.c`, `sys_select.c`, `kern_event.c` (kevent waits,
  `filt_timerexpire`: next = previous + period, missed expiries
  counted), `uipc_sem.c`, `sys_sig.c`, `sys_mqueue.c`;
  `subr_time_arith.c` rounds timer values to `timer_min_ns`.
- **`arch/arm/cortex/gtmr.c`** — one-shot under clockintr: rearm
  writes CVAL, trigger the current count; the level interrupt masked
  in the handler, unmasked by rearm/trigger; `gtmr_oneshot`.
  **`x86/lapic.c`** also reads `IA32_TSC_ADJUST` on every CPU before
  choosing deadline mode (`lapic_tscdeadline` 0/1/2).
- **Timecounters** ([Time, timers and scheduling](Time-timers-and-scheduling)) —
  `kern/kern_tc.c`: `struct timehands` (ring of ten, `th_generation`
  0 while written), `tc_windup()` under `timecounter_lock`
  (`IPL_HIGH`), `binuptime()` (generation retry, `l_tcgen` against
  `tc_detach`), the `get*` coarse readers, `tc_tick`,
  `inittimecounter()`; `sys/timevar.h`: `time_second`,
  `time_uptime`, `time_uptime32` as `getrealtime()`, `getuptime()`,
  `getuptime32()`.
- **The tick** — `kern/kern_clock.c`: `initclocks()` (`hardscheddiv =
  hz / 16`, `psratio`), `hardclock()` (`ptimer_tick`, `statclock`
  when `stathz` is 0, `schedclock`, `sched_tick`, `cpufreq_tick`, tick
  count, `heartbeat`, `callout_hardclock`), `statclock()` (`spc_cp_time`,
  `l_cpticks`, `cyclic_clock_func[]`); `kern_clockintr.c`:
  `clockintr_cpu_init()` (hardclock phase `period / MAXCPUS *
  cpu_index`), `clockintr_hardclock()`.
- **The callout wheel** — `kern/kern_timeout.c`: `struct callout_cpu`,
  `BUCKET()`, `MOVEBUCKET()`, `callout_hardclock()` (tick and
  cascade), `callout_softclock()` (todo list: run, or back into a
  bucket or the tree), `callout_schedule_locked()` and
  `callout_schedule_ns_locked()` (placement: stay if bound, active,
  leaving or the new CPU's lock is busy), `callout_init()` (non-MPSAFE
  bound to `callout_cpu0`), `callout_lock()`, `callout_halt()` /
  `callout_wait()`, `callout_softclock_locked()` (`cc_exec`,
  `cc_leaving`), `callout_bind()`.
- **Soft interrupts** — `kern/kern_softint.c` (threads per level and
  CPU, `softint_init_isr`: `softclk/N` at `PRI_SOFTCLOCK`);
  `sys/param.h` priority ranges and `PRI_SOFT*`.
- **Sleep and wakeup** — `kern/kern_sleepq.c`: `sleepq_enter`,
  `sleepq_enqueue`, `sleepq_block1` (timeout callout scheduled before
  `mi_switch`, halted after, `LW_STIMO`), `sleepq_timeout`,
  `sleepq_remove` (`sched_takecpu`, `sched_enqueue`,
  `sched_resched_lwp`); `kern/kern_lwp.c` `l_timeout_ch`,
  `lwp_eprio()` (sleep boost); `kern/kern_synch.c` `kpause`,
  `kpause_ns`, syncobjs and their `sobj_boostpri`.
- **The scheduler** — `sys/conf/std` (`options SCHED_4BSD`);
  `kern/kern_runq.c`: `sched_cpuattach` (run queues), `sched_enqueue`,
  `sched_resched_cpu` (`RESCHED_IDLE`/`KPREEMPT`/`UPREEMPT`,
  `sched_kpreempt_pri`), `sched_takecpu`, `sched_bestcpu`,
  `sched_idle` (stealing), `sched_preempted`, `sched_nextlwp`;
  `kern/sched_4bsd.c`: `sched_tick`, `sched_schedclock`,
  `resetpriority`, `decay_cpu`, `sched_pstats_hook`, `updatepri`;
  `kern/kern_synch.c`: `mi_switch`, `kpreempt`, `sched_pstats`
  (called from `uvm_scheduler()` in `uvm/uvm_glue.c`);
  `kern/kern_idle.c` `idle_loop`; `x86/x86/x86_machdep.c`
  `x86_cpu_idle_set` (mwait, halt, acpicpu's C-states).
- **User timers** — `kern/kern_time.c`: `nanosleep1`,
  `itimer_arm_real`, `itimer_callout`, `ptimer_tick`, `ptimer_intr`,
  `itimer_mutex`; `kern/kern_event.c` `filt_timerexpire`.
- **`sys/external/bsd/drm2/drm/files.drmkms`** — the head (makeoptions,
  `CONFIG_*` defines) is hand-kept; the file lists between the
  `# Generated by` and end lines are generated (`tools/import/vendor
  generate`).  The same `CONFIG_*` set is in
  `sys/modules/drmkms/Makefile.inc` and the probe: keep all three in
  step.
- **`uvm/uvm_fault.c`, `uvm_fault_internal()`** — if the entry's
  object has `pgo_fault`, calls it with the maps (read), amap and
  `uobj->vmobjlock` held; it must unlock all (`uvmfault_unlockall`)
  and `pmap_update()`; `ERESTART` restarts the fault, `ENOMEM` waits
  for memory then restarts.
- **`arch/x86/x86/pmap_cacheattr.c`** (aiBSD) — per-page cache modes:
  `pmap_page_set_cacheattr()`, split of direct-map 2 MiB pages
  (`cacheattr_demote`, incl. the recursive-mapping shootdown), erratum
  383 rendezvous on `xc_broadcast(XC_HIGHPRI)`, cache flush; evcnts
  `pmap cacheattr` (`vmstat -e`).  Hook: `PMAP_PAGE_FREE` in
  `uvm_pagefree()` (MI, `uvm/uvm_page.c`).
- **`arch/amd64/amd64/machdep.c`, `mm_md_direct_mapped_phys()`** — true
  only for RAM (aiBSD); `/dev/mem`, `dev/efi.c`, `kern/subr_physmap.c`
  fall back to their own mappings otherwise.
- **`arch/amd64/include/types.h`** — `__HAVE_DIRECT_MAP` is defined
  only with `_KERNEL_OPT` (so not in modules) and not with KASAN/KMSAN
  (no direct map there).
- **Modules and weak aliases** — the module linker does not resolve
  `__strict_weak_alias` symbols: `pmap_enter` (an alias of
  `pmap_enter_default`) fails to link from a module; call
  `pmap_enter_ma`.
- **`arch/x86/x86/pmap.c`** — `pat_init()` (PAT slots: WB, WC, UC-,
  UC; writes only the MSR of the CPU it runs on), `pmap_pat_flags()` (`PMAP_WRITE_COMBINE` → `PGC_WC`, ...),
  `pmap_init_directmap()` (amd64 direct map, write-back, of the RAM in
  `mem_clusters` only: 2 MiB `PTE_PS` pages where a whole 2 MiB is RAM,
  4 KiB pages where part of it is (`pmap_directmap_ram_in()`); holes and
  firmware-reserved ranges are left out),
  `pmap_changeprot_local()` (changes write permission only; no
  attribute change exists).
- **Who programs the PAT** — `amd64/amd64/machdep.c`,
  `init_x86_64()` (boot CPU, before `consinit`); `x86/x86/cpu.c`,
  `cpu_attach()` (primary only: it runs on the boot CPU for every
  processor) and `cpu_hatch()` (each secondary, on itself, after
  `cpu_probe`); `x86/acpi/acpi_wakeup.c`, `acpi_md_sleep()` (boot CPU)
  and `acpi_cpu_sleep()` (others) on resume.
- **`arch/x86/x86/mtrr_i686.c`, `arch/x86/include/mtrr.h`** — MTRRs read
  at boot (`i686_mtrr_init_first`), reloaded on all CPUs
  (`i686_mtrr_reload`); `mtrr_mask_value` assumes 36-bit physical
  addresses.  `include/specialreg.h`: `MSR_SYSCFG`; `TOM`/`TOM2` have
  no names there (`0xC001001A`, `0xC001001D`).
- **`drm2/linux/linux_writecomb.c`, `arch_phys_wc_add()`** — sets a WC
  variable MTRR when the kernel has `options MTRR` (built-in DRM only;
  modules do not see `opt_mtrr.h`).
- **Linux 7.3 `amd/amdgpu/amdgpu_object.c`, `amdgpu_bo_support_uswc()`**
  (MIT) — no WC GTT without `CONFIG_X86_PAT`; `ttm/ttm_pool.c`,
  `ttm_pool_apply_caching()` — `set_pages_array_wc/uc`, x86 only;
  `include/drm/drm_cache.h`, `drm_arch_can_wc_memory()` — false on ARM.
- **`uvm/pmap/pmap_pvt.c`** — `pmap_pv_track(start, size)` (sleeps:
  `kmem_zalloc`), `pmap_pv_untrack`, `pmap_pv_tracked(pa)` (linear
  walk of tracked ranges under pserialize).  Without
  `__HAVE_PMAP_PV_TRACK`, `pmap_pv_track` panics and `pmap_pv_tracked`
  returns NULL.  `pmap_pv_protect(pa, prot)` is in `uvm/uvm_pmap.h`.
- **`uvm/uvm_pdaemon.c`** — the page daemon wakes its pool drain thread
  (`uvmpd_pool_drain_thread`) when it needs free memory; that thread
  drains the buffer cache, then runs the reclaim hooks
  (`uvm_reclaim_run`, aiBSD), then one `pool(9)` cache.
  `uvm_kick_pdaemon()` (`uvm/uvm.h`) wakes the page daemon if free
  memory is low.
- **`uvm/uvm_reclaim.c`** (aiBSD) — reclaim hooks; see Memory and DMA.
- **`uvm_pagealloc(..., UVM_PGA_USERESERVE)`** — ordinary allocations
  stop at the kernel's reserve, which can lie above the page daemon's
  minimum (`uvmexp.freemin`); a test that must push free memory below
  it has to use the reserve.
- **The 5.6 port's `drm2/ttm/ttm_bo_vm.c`** (removed; in the history
  before the Linux 7.3 port) — its TTM `pgo_fault`: reserve the buffer (dropping all locks and
  returning `ERESTART` if it must sleep), `pmap_enter` each page,
  `pmap_update`, unlock.  A worked example of the contract above.
- **Linux 7.3 `drm_drv.c`, `drm_stub_open()`; `drm_file.c`,
  `drm_open()` / `drm_open_helper()`** (MIT) — what opening a DRM node
  needs from the file layer: `iminor(inode)`, `replace_fops`,
  `f_flags & O_EXCL`, `f_op->fop_flags & FOP_UNSIGNED_OFFSET`,
  `f_mapping = dev->anon_inode->i_mapping`, `capable()`,
  `task_tgid(current)`.
- **Linux 7.3 `drm_gem.c`, `drm_gem_mmap()` / `drm_gem_mmap_obj()`**
  (MIT) — object lookup by `vm_pgoff`, a reference for the mapping,
  `funcs->mmap` or `funcs->vm_ops` with `VM_PFNMAP|VM_IO`, WC
  protection.
- **Linux 7.3 `ttm/ttm_bo_vm.c`** (GPL-2.0 OR MIT) —
  `ttm_bo_vm_reserve()` and `ttm_bo_vm_fault_idle()`: the
  `mmap_read_unlock` + `VM_FAULT_RETRY` protocol;
  `vmf_insert_pfn_prot()` with up to 16 pages prefaulted.
- **FreeBSD LinuxKPI `linux_compat.c`** (BSD-2) —
  `linux_cdev_pager_populate()` (fills `vm_fault`, calls
  `vm_ops->fault`, retries `NOPAGE`-without-insert with a time bound),
  per-VMA objects found by handle; **`linux_page.c`** —
  `lkpi_vmf_insert_pfn_prot_locked()`, and `lkpi_unmap_mapping_range()`
  whose arguments differ from Linux's (callers are patched).
- **`kern/kern_event.c`** — `filter_event(kn, hint, submitting)`;
  `knote()` calls filters with the caller's hint and the object lock
  held (so `KNOTE`/`selnotify` must run under the lock that guards the
  klist); `kqueue_scan()` re-checks every non-`EV_ONESHOT` knote by
  calling its filter with hint 0, without `kq_lock` but with the fd
  table's `fd_lock` and the knote's foplock held (adaptive); register
  also checks once with hint 0.  `kevent1()` takes `struct kevent_ops`,
  so kernel code (tests) can use kqueue with kernel buffers.
- **`kern/sys_select.c`** — `selnotify(sip, events, hint)` runs
  `KNOTE(&sip->sel_klist, hint)` first; `selrecord_knote` /
  `selremove_knote` insert/remove on that list.
- **`etc/MAKEDEV.tmpl`, `drm*`** — `dri/cardN` minor N,
  `dri/renderD(N+128)` minor N+128: 7.3's minor indices.
- **`sys/sys/pmf.h`, `pmf_device_register1(dev, suspend, resume,
  shutdown)`** — the shutdown hook too; the PCI bridge registers all
  three.
- **Test setup and static initializers** — `misc_static` ends with
  `LINUX_STATIC_FINI_RUN()`; a later test in the same process must run
  `LINUX_STATIC_INIT_RUN()` again (idempotent) if it uses `DEFINE_*`
  objects.
- **condvar(9)** — `cv_timedwait(cv, mtx, ticks)` returns `EWOULDBLOCK`
  on timeout (0 ticks = forever); with a one-tick timeout,
  `getticks()` may not have visibly advanced when it returns, so derive
  "timed out" from the return value, not from the tick counter
  (**gotcha**).  Spin mutexes may be the interlock.
- **callout(9)** — `callout_stop()` returns true if the callout had
  already fired (it may be running); `callout_halt()` waits for it.

### Serial Bluetooth ([Bluetooth over a serial line](Bluetooth-over-a-serial-line))

- **`arch/evbarm/dev/plcom.c`** — `pwrite1()` stores to `DR` with one
  32-bit write, never read-modify-write (a read pops the receive FIFO);
  the PL011 receive path reads `DR` once for byte and error bits;
  `plcom_pl011_txfill()` fills the transmit FIFO until full (the
  interrupt fires on falling through the level); a stale RX/RT
  interrupt is cleared through `ICR`; `plcomparam()` maps `CRTSCTS` to
  `PL011_CR_RTSEN|CTSEN`, RX trigger 1/2 with it and 1/8 without, and
  waits up to 100 ms for the transmit FIFO to drain before loading
  new line settings; `plcomopen()`/`plcomclose()` call `sc_power` on
  the first open and last close; transmit burst length
  `uimax(fifolen * 3 / 4, 1)`; `PL011_IFLS_MASK` 0x3f (both fields).
- **`dev/ic/com.c`** — `com_txsoft` calls the line discipline's
  `l_start` except for the tty discipline and `COM_HW_SOFTIRQ` ports
  (those call `comstart()`); `sc_power` on first open and last close;
  `com_chip_rts()`/`com_chip_cts()`.  **`dev/fdt/com_serdev.c`** — the
  `fdt_serdev` operations for com, used by `ns8250_uart.c` and
  `dw_apb_uart.c` (not on the console port).
- **`arch/arm/fdt/plcom_fdt.c`** — applies the `default` pinctrl state
  (CTS and RTS included); `plcom_fdt_rts()`/`plcom_fdt_cts()` for the
  power-up; no chip power on the console port.
- **`dev/fdt/fdt_serdev.c`** — line names per binding (power
  `shutdown-`, `enable-`, `powerdown-gpios`; wake `device-wakeup-`,
  `device-wake-gpios`; `reset-gpios`; `vbat`, `vddio`, `vcc`, `vddxo`
  supplies; up to 4 clocks), acquired at the first power-up (`ENXIO`
  until their providers attach); on: RTS low, 10 ms off, supplies,
  clocks, power (read back), wake, reset released after 10 ms, 50 ms
  strap sampling, RTS high, CTS polled every 2 ms up to 1 s.
- **`dev/bluetooth/btuart.c`** — H4; `btuart_hdrcheck()` checks headers
  against what a controller sends and hunts for the next one after a
  bad one (`BTUART_HUNT`, rescanning up to 64 dropped bytes);
  `btuartstart()` trims sent bytes from the head of the chain
  (`m_adj(sc->sc_txp, count)`); lost sync reported via `ratecheck`
  every 10 s; `btuart_dead()`, `btuartpoll()` (`POLLHUP` once dead).
- **`dev/bluetooth/bth5.c`, `bth5.h`** — H5; CONFIG offered `0x1f`:
  window bits 0–2 (7), out-of-frame flow control bit 3, CRC ("data
  integrity check") bit 4; send window `MIN(7, peer's)`
  (`sc_seq_txwin`); `bth5_start()` holds reliable packets while the
  link is down or the window full; `bth5_requeue_unacked()` on link
  restart; one frame in flight; acknowledgement number set, not OR-ed,
  into the header; retransmission every 250 ms, link establishment
  restarted after 20, the timer not counting during XOFF or peer
  sleep; `bth5_set_recovery()` → `hci_recovery` = 20 × 250 ms + 1 s;
  `bth5_oof()` (XOFF pause ends by itself after 4 × the longest recent
  one, 20–500 ms), `BTH5_OOF_OUTQ` 64; SLEEP/WAKEUP/WOKEN
  (`bth5_wake_peer()`, 10 ms doubling to 320 ms); `BTH5_LE_ROUNDS` 10
  unanswered rounds → `bth5_dead()`; `bth5poll()`; sysctl
  `hw.bthfiveN.{rx_bad,rx_out_of_seq,tx_timeouts,xoff,txwin,state,rec,rec_prev,rec_frozen}`,
  flight recorder `struct bth5_recbuf` (`BTH5_REC_N` 4096 records,
  `BTH5_REC_*` events), `bth5_rec_last` handed to the next unit.
  **`bcsp.c`** — tears down its sysctl nodes on detach; no dead hook.
- **`netbt/hci_link.c`, `hci_acl_complete()`** — returns the
  completions that matched pending fragments, stops at a PDU with none
  pending; `hci_event.c`, `hci_event_num_compl_pkts()` adds only those
  and caps `hci_num_acl_pkts` at `hci_max_acl_pkts`; `hci_unit.c`,
  `hci_txstall_arm()/_done()/_timeout()` — buffers out with data
  waiting: wait 8 × the longest recent wait (2–20 s, at least
  `hci_recovery`; kept waiting while an ACL link pages, up to
  `HCI_PAGE_MAX` 41 s), then disconnect links holding buffers;
  `hci_cmd_watch()`/`hci_cmd_timeout()` — command watchdog,
  clamp(10 × `hci_cmdlat`, 2 s, 10 s), at least `hci_recovery`, then
  `hci_if->dead`; `hci_enable()` one at a time (`hci_enabling`,
  `hci_detaching`), `hci_enable_unit()` 5 s per init step,
  `HCI_INIT_TRIES` 3 resets; `hci_num_cmds(unit, num, answered)`.
- **`usr.sbin/btattach/btattach.c`** — restart loop on `POLLHUP`
  (backoff 1 s, doubling within a minute of the last restart, up to
  64 s), `errors_to_syslog()`, `restart_failed()`, signal handling;
  bcsp waits for a signal.  **`etc/rc.d/bluetooth`** — `configure`,
  `/var/run/bluetooth.started`; **`sbin/devpubd/hooks/03-bluetooth`**;
  `etc/defaults/rc.conf` `devpubd=YES`.
- **`sys/socketvar.h`, `sbspace()`, `sballoc()`** — two limits: bytes
  (`sb_hiwat`) and storage (`sb_mbmax`, 2 × reservation, at most
  `sb_max`); each mbuf charged `MSIZE` plus its whole cluster;
  `kern/uipc_socket2.c`, `sbreserve()` refuses more than `sb_max_adj`.
- **`usr.sbin/bta2dpd/bta2dpd/`** — `bta2dpd.c` (AVDTP commands and
  responses, General Reject vs Reject, media channel set up once,
  Delay Report in 1/10 ms), `avdtp.c` (`avdtpSendReject()`,
  `avdtpSendGeneralReject()`), `sbc_encode.c` (`size_sndbuf()`,
  absolute pacing with 60 ms lead and 250 ms resync, `SEND_WAIT_MS`
  500 before a stuck link loses a packet, the end padded with silence,
  `stream_drain()`, RTP timestamps in samples), `readahead.c` (reader thread, growing
  ring).
- **`usr.sbin/bthcid/client.c`, `lookup_pin()`** — PIN cache entries
  used once and expiring; `config.c`, `lookup_key()`/`save_key()` —
  `/var/db/bthcid.keys`, keyed by local then remote address.

### Raspberry Pi firmware services ([Firmware](Firmware#firmware-as-a-service-the-raspberry-pis-videocore))

- **`arch/arm/broadcom/bcm2835_mbox.c`** — `bcmmbox_request` at raised
  IPL: buffer from attach, registers directly, bounded wait;
  `bcmmbox_read` polls there; attaches at pass 2.
- **`arch/evbarm/rpi/vcprop_subr.c`, `rpi_property`** — requests up to
  128 bytes on the stack; success by `vcprop_buffer_success_p()` only,
  not the tag response bit.
- **`sys/dev/fdt/fdtbus.c`, `fdtbus_node_dma_tag()`** — the DMA tag of
  another node, from the `dma-ranges` above it, one per node and kept; **vc4's `vc4_netbsd.c`**
  takes the scaler's (HVS) tag for the whole display.
- **`arch/evbarm/rpi/rpi_fw.c`** — the clock readout (`hw.rpifwclk0.<clock>.rate` and `.measured`); the V3D core's bus bridge (`rpivid_asb`: `ASB_V3D_S_CTRL`, `ASB_V3D_M_CTRL`, clear request and acknowledge) and its reset through the PM block (`PM_GRAFX`, `PM_PASSWORD`); `rpifwgpio` (lines from 128,
  serialized updates; config tags 0x00030043/0x00038043), `rpifwclk`
  (a stopped clock started at its minimum; M2MC minimum 120 MHz).
- **`arch/arm/broadcom/bcm2711_hdmi_iic.c`** — `bcmhdmiiic`, the HDMI
  ports' DDC controllers: one register-driven transaction at a time
  (32 bytes each way), write-then-read kept together, longer reads
  continued, completion polled.
- **xsrc `xorg-server/dist/hw/xfree86/os-support/bsd/bsd_init.c`** —
  on a reset with its VT not active: ask, wait for the signal,
  `VT_RELDISP`/`VT_ACKACQ`, wait until active.
- **`arch/arm/broadcom/bcm2835_cprman.c`** — PWM clock via
  `VCPROP_CLK_PWM`; **`bcm2835_pwm.c`** applies
  `assigned-clock-rates` first.
- **`arch/arm/broadcom/bcmstb_intc.c`** — `brcm,bcm2711-l2-intc`,
  `brcm,bcm7271-l2-intc`; from OpenBSD (ISC); handlers at `IPL_VM`,
  non-MP-safe ones under the kernel lock.
- **`dev/fdt/gpiopoweroff.c`** — `gpio-poweroff` binding, registered as
  a power controller (last registered asked first).
- **`arch/arm/broadcom/bcm2838_pcie.c`** — reports a failed VL805
  firmware-load request.
- **`dev/fdt/fdt_subr.c`, `fdtbus_get_reg64_cpu()`** — `reg` translated
  through every `ranges`, whatever `fdtbus_set_decoderegprop` says;
  used by `external/bsd/drm2/linux/linux_of.c`.

### Other kernel pieces

- **`arch/aarch64/aarch64/kobj_machdep.c`** — relaxes
  `R_AARCH64_ADR_GOT_PAGE` (to the symbol's page) and
  `R_AARCH64_LD64_GOT_LO12_NC` (`ldr` → `add` of the low 12 bits);
  unresolved symbols fail the load
  ([Booting and kernel modules](Booting-and-kernel-modules#what-loadable-modules-ask-of-the-kernels-symbols)).
- **`external/bsd/drm2/linux/linux_dma.c`** — `DMA_ATTR_WRITE_COMBINE`
  on arm: `bus_dmamem_map(..., BUS_DMA_PREFETCHABLE)`, no
  `set_pages_cache` ([Memory and DMA](Memory-and-DMA#caching-attributes)).
- **`external/bsd/drm2/linux/linux_pm_runtime.c`** — `RPM_RESUMING` /
  `RPM_SUSPENDING` around the callbacks, old state on failure;
  `pm_runtime_suspended()`/`pm_runtime_active()` from the status
  ([Power management](Power-management#aibsd)).
- **`external/bsd/drm2/linux/linux_irq.c`** — threaded handlers'
  workqueue named `irq/<number>-<name>`.
- **`tools/import/nbimport/meson.py`, `desc.py`** — `Target.carries`
  for `link_whole` of static libraries (`_carry()`,
  `_object_archive()`)
  ([Importing upstream projects](Importing-upstream-projects#meson-introspection-and-ninja)).

## Rump kernels (`sys/rump`, `lib/librumpuser`)

- **`rump/Makefile.rump`** — `_RUMP_NATIVEABI=yes` on i386 and x86_64:
  no `-D_RUMPKERNEL` there (so `<sys/param.h>` gives `_HARDKERNEL`,
  and `<x86/lock.h>` its hard-kernel inlines); elsewhere
  `-D_RUMPKERNEL` and rump's own include directories.  Private test
  libraries that test `_RUMPKERNEL` define it
  (`tests/dev/drm/liblinux/Makefile`).
- **`rump/librump/rumpkern/threads.c`** — `kthread_create()` via
  `rumpuser_thread_create()` (`l_ctxlink` = the host thread cookie);
  `kthread_exit()`; `kthread_join()` = host `pthread_join`.
  **(gotcha, fixed in aiBSD)** `kthread_exit()` freed the LWP before
  the joiner read `l_ctxlink`; now uses the kernel's handshake (lock
  set up with `RUN_ONCE`, since `rump_thread_init()` runs before kernel
  mutexes work).
- **`rump/librump/rumpkern/lwproc.c`** — `rump_lwproc_rfork()` creates
  a process and switches to its new LWP; `rump_lwproc_switch()`;
  `rump_lwproc_releaselwp()`; `rump_lwproc_curlwp()` returns NULL for
  the implicit LWP; `lwproc_freelwp()` runs `lwp_finispecific()`;
  `lwproc_proc_free()` runs `proc_finispecific()`.
- **`rump/librump/rumpkern/scheduler.c`** — LWPs marked `LW_WEXIT` are
  freed when they unschedule; `yield()`/`preempt()` unschedule and
  immediately reschedule (same CPU wins); `kpreempt_disable()`
  increments `l_nopreempt`, but **`kpreempt_disabled()` always returns
  true** (gotcha).
- **`rump/librump/rumpkern/rump_curlwp*.h`** — `curlwp` by hypercall or
  `__thread` (`RUMP_CURLWP`, `Makefile.rump`); the `__thread` version
  is `__attribute__((const))`, so the compiler may reuse it within a
  function (gotcha when switching LWPs).
- **`lib/librumpuser/rumpuser.c`** — `RUMP_NCPU` (default **2**,
  `host` = all host CPUs).
- **`lib/librumpuser/rumpuser_pth.c`** — threads, mutexes, condvars on
  pthreads; `rumpuser_thread_join()`.
- **`lib/librumpuser/rumpuser_dl.c`** — at `rump_init()`, copies rump
  symbol names into private tables for the module loader.
  **(gotcha, fixed)** heap overflow when the linker shares string
  suffixes.
- Rump kernels have no preemption and run cross-call threads per
  virtual CPU: spinning threads stall pserialize and RCU; see
  [testing](Testing#rump-pitfalls).

## Build system

- **Mesa/glvnd build glue** — `external/mit/xorg/lib/mesa-which.mk`
  (the Mesa 26 or 21.3 directories by `HAVE_MESA_VER`; `MESA_INCSRC` for the X server's GLX,
  `dri`, `dri2`); `external/mit/xorg/lib/glvnd/x86_64/Makefile.inc`
  (`libGL.so.1`, `libEGL.so.1` links beside NetBSD's majors);
  glvnd's `dist/src/EGL/libegl.c` (`dlopen("libX11.so.6",
  RTLD_NOLOAD)`, [Backlog](Backlog#graphics-userland)).
- **VA-API and Vulkan** — `external/mit/xorg/lib/libva`,
  `external/mit/xorg/bin/libva-utils` (vainfo);
  `external/mit/xorg/lib/vulkan-headers`, `vulkan-loader`,
  `external/mit/xorg/bin/vulkan-tools` (vulkaninfo, vkcube, vkcubepp);
  radv, its layers and the VA drivers in Mesa's
  `external/mit/xorg/lib/mesa/x86_64` configuration
  (`install-runtime/`: the manifests); `MKMESA_PATENT_CODECS` in
  mk.conf(5), carried by `[meson.NAME.switch.MKVAR]`
  (`tools/import/nbimport/config.py`, `bsdmk.py`; test
  `tools/import/tests/test_switch.py`).
- **`build.sh` `-V`** sets environment variables, which assignments in
  Makefiles override; pass such variables on the `nbmake` command
  line.  `?=` assignments do take environment values.
- **`share/mk/bsd.lib.mk`** — shared libraries depend on
  `SHLIB_LDSTARTFILE`/`SHLIB_LDENDFILE` (crti/crtbegin) and `DPLIBC`,
  all `?=` (overridable for foreign hosts).
- **config(5) `makeoptions`** — per-attribute flags:
  `makeoptions drmkms "CPPFLAGS.drmkms"+="..."`; `-include` works
  there.  The drm2 probe keeps its own copy of these flags.
- **`files.drmkms`, `files.<driver>`** — hand-written text around
  generated parts, each from `# Generated by ... for <target>` to
  `# End of generated part for <target>.`; never edit those by hand.
- **`tools/import/`** — the import machinery
  ([Importing upstream projects](Importing-upstream-projects)):
  `vendor` (the command), `README`, `presets.toml`, `tests/`.
  `nbimport/`: `config.py` (`import.conf`), `gitrepo.py`, `dist.py`
  (`import_tag()` through `git fast-import`, `verify()`), `license.py`
  (SPDX and notice classification), `desc.py` (the build description),
  `kbuild.py`, `cmake.py`, `meson.py` and `ninjagraph.py` (readers),
  `kernmk.py` and `bsdmk.py` (emitters), `generate.py` (`vendor
  generate`), `components.py` (`bsd.components.mk`, set-list check),
  `archmerge.py` (per-port merge: `merge()` anchored on lines common to
  every port, one `.if ${IMPORT_ARCH} == ...`/`.elif`/`.endif\t#
  IMPORT_ARCH` branch per distinct text (old `MACHINE_ARCH` form still
  read), `_balanced()` refuses splits
  of conditionals and loops, `project()` recovers a port's own
  Makefile, `merge_tree()` with `arches` and `kept-<arch>/`;
  `tests/test_archmerge.py`).  `vendor cmake -c`: `@NETBSD_TRIPLE@`,
  `NETBSD_ARCH`, `SOURCE_DATE_EPOCH` from the `dist/` tree's last
  commit; `config.py`: `merge`, `per_arch`, `compat` (the closure under
  `.if defined(MLIBDIR)` in the top Makefile).  `meson.py` `_md()`,
  `_installed_md()` mark installed `lib` directories `@MLIB@`;
  `bsdmk.py` turns the mark into `${MLIBDIR:D/${MLIBDIR}}`
  (`MLIBSUBDIR`) and suffixes `LIBDIR` of targets in a `lib`
  directory.
- **Per project:** `import.conf` and `components.toml` beside `dist/`
  (`sys/external/bsd/drm2/`).
- **`share/mk/bsd.components.mk`** — generated by `vendor components`;
  `share/mk/bsd.own.mk`'s Components block settles each component
  (explicit, `PRESET`, default; then the closure and `follow`
  switches); `distrib/sets/mkvars.mk` target `components` lists them.
- **`distrib/sets/mkvars.mk`** — what the set tools see
  (`sets.subr` runs `make -f mkvars.mk mkvars`; `postinstall` uses
  `make -V`); fixes every component with `${_c}:= ${${_c}}` before
  `MKX11:=no` ([Building](Building#how-the-set-tools-read-the-build-switches)).
- **`external/apache2/llvm/host/config/Makefile`** — `VALUE.*` for the
  generated headers (`LLVM_HOST_TRIPLE` from `${HOST_CC} -dumpmachine`),
  compared with `values.cur` on every run; `llvm-config.h` and
  `config.h` depend on it.  `tools/Makefile`: `tools/llvm` only with
  `MKLLVM` or `MKLLVMRT`.
- **zstd in binutils/gdb** — `tools/binutils/Makefile`,
  `tools/gdb/Makefile` (`--with-zstd=no`);
  `external/gpl3/{binutils,gdb}/lib/libbfd/arch/*/config.h`
  (`HAVE_ZSTD` undefined); `tools/libzstd`, `external/bsd/zstd`.
- **`LIBKEEPORDER`** (`share/mk/bsd.lib.mk`, documented in
  `bsd.README`) — keeps a library's objects in `SRCS` order, for
  imported libraries' link order.
- **make `.for` loops** substitute only `${var}`/`$(var)`
  expressions; `empty(var...)` or `defined(var)` in the body tests a
  global that does not exist.  make tracks file times, not commands:
  flag changes leave old objects in place (`build.sh -u` keeps them).
- **Set lists** (`distrib/sets/lists/*/mi`) are sorted by path; debug
  *directories* go in `tests/mi`.
- **Live images** (`distrib/common/bootimage/Makefile.bootimage`) —
  `IMGFILE_EXTRA` copies files but cannot create directories; the work
  directory is reused between builds (stale files break the spec);
  `rc.conf.emuimage` enables dhcpcd and sshd.
- **CTF flags** — `share/mk/sys.mk` (`CTFFLAGS`, `CTFMFLAGS`,
  `CTFCONVERT_RUN`: compile to `x.o.o`, convert to `x.o`);
  `share/mk/bsd.kmodule.mk` (strict: `-i` without `-m`; merge over
  `${OBJS}`); `sys/conf/Makefile.kern.inc` (`COMPILE_CTFCONVERT` in
  place, `SYSTEM_CTFMERGE`; `DEBUG="-g"` drops `-m`); `CTFLABEL` in
  both (the merge's `VERSION`, default `NetBSD <osrelease>`, computed once); `bsd.prog.mk`
  (merge per program).  `bsd.own.mk` sets `CTFCONVERT`/`CTFMERGE` only
  if `MKCTF` and the tool exists.
- **`external/cddl/illumos-ctf/`** — illumos's CTF library and tools:
  `dist/` pristine plus local commits (`git log -- dist`), `aibsd/`
  (`ctf_btfmerge.c`, `ctfmerge.1`), `aibsd/compat/` (Solaris names;
  `illumos_compat.h` forced first), `Makefile.ctf` (one source list
  for host and target), `README.aibsd`.  The merge hook is in
  `dist/lib/libctf/common/ctf_merge.c`, `ctf_merge_merge()`
  (`CTFMERGE_ILLUMOS` selects illumos's merge).
  `ctf_elfwrite.c` removes and appends sections and renumbers symbols'
  `st_shndx`; it writes a new section's header before `gelf_getsym()`
  (elftoolchain checks the data type against `sh_type`).
- **`external/bsd/libbpf/`** — libbpf's BTF code only (BSD-2-Clause
  side of its dual licence), for `btf__dedup()`; `compat/` replaces
  the GPL UAPI headers and stubs the kernel interface.
- **`tools/libctf`, `tools/ctfconvert`, `tools/ctfmerge`,
  `tools/ctfdump`, `tools/Makefile.ctftools`** — host builds of the
  same sources, linked with the host elftoolchain `libdwarf`/`libelf`.
- **`external/cddl/osnet/lib/libctf`** — the older `libctf`, still
  `libdtrace`'s ([Backlog](Backlog#build-tooling)).
- **Cross-port compile checks** ([Testing](Testing#cross-port-kernel-builds)) —
  `nbconfig -b <dir> -s <src>/sys <config>` with the port's tools,
  then `nbmake-<machine> <file>.o`; `PMAP_MAP_POOLPAGE` as a full
  direct map: `x86/include/pmap.h` (`__HAVE_DIRECT_MAP`, amd64 only),
  `aarch64/include/pmap.h` (`AARCH64_PA_TO_KVA`); partial on arm32
  (`pmap_map_poolpage()` in `arm/arm32/pmap.c`).

### System tests

([System tests](System-tests))

- **Identifying installed pieces** — kernel: `kern.version` from
  `vers.c`, made by `sys/conf/newvers.sh` (build number in the build
  directory's `version` file); boot loaders: `sys/conf/newvers_stand.sh`
  (revision and date in the banner).
- **`sbin/init/init.c`, `mfs_dev()`** — runs `MAKEDEV -MM init` (a
  memory file system on `/dev`) when `/dev/console` is missing, as on a
  diskless root.
- **netcons for testing** — `ping` answers with a kernel `printf`
  (`netcons: pong`, `sys/net/netcons.c`); boot.cfg's `netcons` line
  to `BTINFO_NETCONS` in `sys/arch/i386/stand/lib/exec.c`.

## DRM compat layer (`sys/external/bsd/{common,drm2}`)

- **`drm2/linux/linux_dma_resv.c`, `list_publish()`** — the generation
  counter bumped with each published fence list; the lockless cursor
  restarts when it changed (`include/linux/dma-resv.h`).
- **`kern/vfs_subr.c`, `set_statvfs_info()`**; **`kern/vfs_syscalls.c`,
  `dostatvfs()`** — mount point names with the caller's root prefix,
  stripped again for a chrooted reader; `chroot("/")` as an empty
  prefix.
- **`linux/linux_ww_mutex.c`** — states `WW_OWNED`, `WW_CTX`, `WW_WANTOWN`; `WW_WANTOWN` treated like `WW_CTX`; turns via `wwm_nowait` (`include/linux/ww_mutex.h`); `ww_mutex_may_claim()`, `ww_mutex_must_die()` in `ww_mutex_lock_wait()`; the slow path never `-EDEADLK`; test `misc_ww_mutex`, model `tests/models/linux/WwMutex.tla`.  `ww_acquire_done_check`: a lock
  after `ww_acquire_done` by a context not already holding it:
  `WARN_ONCE`, then acquired (Linux: `DEBUG_LOCKS_WARN_ON` in debug
  kernels only).  amdgpu's dma-buf `move_notify` locks importers'
  reservations with a done `drm_exec` context.

- **amdgpu (Linux 7.3, MIT), memory as the CPU sees it** —
  `gmc_v10_0.c`, `gmc_v10_0_mc_init()` (`aper_base` = BAR 0, or the
  carve-out from `get_mc_fb_offset()` on an x86 APU);
  `amdgpu_ttm.c`, `amdgpu_ttm_init()` (`ioremap_wc` of the aperture
  into `mman.aper_base_kaddr`), `amdgpu_ttm_io_mem_reserve()`
  (kernel pointer only for `TTM_PL_FLAG_CONTIGUOUS`);
  `amdgpu_gmc.c`, `amdgpu_gmc_vram_mc2pa()`; `amdgpu_device.c`,
  `amdgpu_device_flush_hdp()`/`_invalidate_hdp()` (no-ops on x86 APUs).
- **amdgpu, PSP** — `amdgpu_psp.c`: `psp_hw_start()` (bootloader
  steps, ring, TMR), `psp_cmd_submit_buf()` (fence poll),
  `psp_ring_cmd_submit()` (64-byte `psp_gfx_rb_frame`),
  `psp_load_toc()`, `psp_tmr_init()`, `psp_wait_for()`;
  `psp_v13_0.c`: mailbox registers `C2PMSG_35/36/64/67/69/70/71/81`;
  `psp_gfx_if.h`: command IDs.  `amdgpu_discovery.c`,
  `amdgpu_discovery_set_ip_blocks()` (IP block order),
  `amdgpu_discovery_init()` (table from VRAM, system memory or file).
- **`drm2/linux/linux_page.c`** — `linux_ioremap_mode()` refuses RAM
  (`linux_range_is_ram()`), maps with `pmap_kenter_pa` and the cache
  mode (`ioremap_wc` → `PMAP_WRITE_COMBINE`).
- **`drm2/linux/linux_acpi.c`, `unregister_acpi_notifier()`** —
  returns `-ENOENT` for a block not on the chain (failed attaches
  unregister what they never registered).

- **`drm2/include/linux/acpi.h`** — `LINUX_ACPI` (kernel: `NACPICA`;
  module: x86 and aarch64); twin structures `linux_acpi_object` etc.
  with `LINUX_ACPI_SAME` compile-time checks; tags renamed by
  `#define`; `ACPI_HANDLE(dev)` function-like.  `CONFIG_ACPI` is the
  driver's (`amdgpu/kconfig_amdgpu.h`).
- **`drm2/linux/linux_acpi.c`, `acpi_evaluate_object`,
  `acpi_evaluate_dsm`** — results copied into `kmalloc` memory
  (`linux_acpi_to_kmalloc`, internal pointers moved by
  `linux_acpi_relocate`); `ACPI_FREE` is `kfree` (`acpi.h`).
  **(gotcha)** ACPICA's `AcpiOsAllocate` is `malloc(M_ACPI)`; the
  compat `kfree` reads a size header.
- **`drm2/linux/linux_acpi.c`** — `_DSM` helpers,
  `linux_acpi_companion/handle`, `acpi_dev_get_first_match_dev`, the
  notifier chain; **`linux_pci.c`** finds `pd_ad` with
  `acpi_pcidev_find()`.
- **`common/include/linux/printk.h`** — `linux_printk_once`: static
  flag per expansion.  **`drm2/include/linux/preempt.h`** —
  `in_task()` = not `cpu_intr_p()`/`cpu_softintr_p()`.

- **`drm2/linux/linux_module.c`** — init order of the compat
  subsystems; runs the static-initializer set first.
- **`drm2/drm/drm_module.c`, `drm_init()`** — runs the static
  initializers and Linux init calls (which include 7.3's
  `drm_core_init`), then sysctl.  See `<linux/init.h>`.  Presets
  `__drm_debug` under `AB_DEBUG` (to `DRM_UT_DRIVER` as a value: see
  [Debug output](DRM-integration#debug-output)); module properties
  (`drm_apply_properties`) come after it.
- **Debug output** — `dist/include/drm/drm_print.h`
  (`enum drm_debug_category`, `drm_debug_enabled_raw`: `BIT(category)`),
  `dist/drm/drm_print.c` (`__drm_debug`, parameter `debug`, sysctl
  `hw.drm2.__drm_debug`); `common/include/linux/printk.h` (`pr_debug`
  on `AB_DEBUG`); amdgpu DC: `dist/drm/amd/display/include/logger_types.h`
  (`DC_LOG_*`), `dc/dc_dmub_srv.c` (`dc_dmub_srv_handle_failure`,
  `dc_dmub_srv_log_diagnostic_data`).
- **`sys/modules/drmkms/Makefile`** — kept by hand and drifted from
  `files.drmkms` (lists files no longer built); compare the two when
  either changes.
- **`common/linux/linux_work.c`** — delayed work on callouts; every
  arming goes through `dw_callout_schedule()` (sets `timer.expires`).
- **`common/linux/linux_rcu.c`** — `synchronize_rcu` via
  `xc_broadcast`/`xc_wait`; callbacks run by a GC thread.
- **`drm2/linux/linux_irq_work.c`** — irq_work on a softint.
- **`drm2/linux/linux_pci.c`** — `linux_pci_dev_init/destroy`; fake
  parent bridges built from `pci(4)`/`ppb(4)` softcs.
- **`drm2/linux/linux_kthread.c`** — `kthread_run` with NetBSD's extra
  interlock/wait-queue arguments.
- **`drm2/include/drm/drm_wait_netbsd.h`** — `DRM_SPIN_WAIT_*` macros
  used by NetBSD-side code.
- **`drm2/linux/linux_irq.c`** — `request_irq` establishes PCI
  interrupts at `IPL_VM` (`pci_intr_establish_xname`); `IPL_DRM` in
  `drm_irq_netbsd.h` is the same level.
- **`drm2/linux/linux_pci.c`, `pci_iomap()`** — memory BARs only,
  `bus_space_map(LINEAR | flags)` and `bus_space_vaddr()`.
- **`drm2/linux/linux_firmware.c`** — firmware directory = NetBSD
  driver name via `linux_device_bsddev()`; strips a matching
  `<driver>/` prefix; `_direct`/`_nowarn` = plain request; `_nowait`
  on a workqueue.
- **`common/include/linux/rcupdate.h`** — `rcu_read_lock()` is
  `kpreempt_disable()`; **`common/linux/linux_rcu.c`** —
  `synchronize_rcu()` is `xc_wait(xc_broadcast(...))`.
- **`common/include/linux/slab.h`** — `GFP_KERNEL` → `KM_SLEEP`,
  `GFP_ATOMIC`/`GFP_NOWAIT` → `KM_NOSLEEP`.
- **`drm2/include/linux/spinlock.h`** — `spinlock_t`, `rwlock_t` are
  spin kmutexes at `IPL_VM`.
