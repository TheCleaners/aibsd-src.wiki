*Part B8, chapter 8 (The kernel: the user boundary) · previous: [Linux binary emulation](Linux-binary-emulation) · [contents](Home) · next: [The boot loader](The-boot-loader)*

# Security: kauth and secmodel

Every place in the kernel that asks "may this caller do this?" asks
kauth(9) instead of testing for user ID 0 itself.  kauth carries the
**credentials**, routes each question to a **scope**, and collects the
votes of the **listeners** on that scope; the listeners are registered
by **security models** (secmodel(9)), which decide what the answer is.
The traditional BSD rules (the super-user may do anything, securelevel
limits even the super-user) are one such model, loaded by default;
replacing or extending them needs no change at the hundreds of places
that ask.

## Credentials

A `kauth_cred_t` (`struct kauth_cred`, private to `sys/kern/kern_auth.c`)
holds the real, effective and saved user and group IDs, the
supplementary groups, and per-model data attached through keys
(`kauth_register_key()`, specificdata(9)).  The reference count sits
alone in the first cache line, because credentials are shared widely
and their counts change often.  Code outside kern_auth.c sees only the
accessors (`kauth_cred_geteuid()`, `kauth_cred_groupmember()`, ...).

**Sharing.**  A credential is never changed once others can see it.
`fork()` gives the child a reference to the parent's credential; a
call that changes IDs makes a new one (`kauth_cred_dup()`), changes
that, and installs it as `p_cred` under `p_lock`
(`proc_crmod_leave()`).  Each LWP caches a reference in `l_cred`, the
credential every check made by that LWP uses, so a check needs no
lock.  When the process credential changes, the other LWPs are marked
`LW_CACHECRED` and take the new one on their next return to user space
(`lwp_userret()`); a system call already in progress finishes with the
credential it started with.

**Kernel credentials.**  `NOCRED` and `FSCRED` are not credentials
but markers for I/O the kernel does on its own behalf; every check
allows them at once.  `kauth_cred_free()` releases a reference with
release/acquire ordering around the decrement, like any shared object
(see [Atomics and memory ordering](Atomics-and-memory-ordering)).

The **credentials scope** lets models follow a credential's life:
listeners hear `KAUTH_CRED_INIT`, `FORK`, `COPY`, `CHROOT` and `FREE`,
to set up or copy their per-credential data.

## Scopes and actions

A **scope** is a named list of listeners for one area; a request names
an **action** in the scope and up to four arguments whose meaning the
action defines.  The built-in scopes and their wrappers:

| Scope | Wrapper | Typical actions |
|---|---|---|
| generic | `kauth_authorize_generic()` | `KAUTH_GENERIC_ISSUSER` (kept for old callers) |
| system | `kauth_authorize_system()` | mount, time, reboot, sysctl, modules, swap, chroot, system file flags, System V IPC, message queues, (aiBSD) POSIX shared memory |
| process | `kauth_authorize_process()` | signal, ptrace and ktrace, scheduler parameters and affinity, rlimits, core name, set IDs, nice |
| network | `kauth_authorize_network()` | bind, sockets (raw ones included), interface ioctls, firewall, routing, IPsec, per-interface-type ioctls (tun, bridge, wg, ...) |
| machdep | `kauth_authorize_machdep()` | I/O ports, MTRRs, LDTs, NVRAM, CPU microcode, unmanaged memory |
| device | `kauth_authorize_device()` | raw disk I/O and pass-through commands, ttys, the entropy pool, bluetooth, GPIO, nvmm |
| vnode | `kauth_authorize_vnode()` | read, write, execute, append, delete, change attributes, owner, mode, flags |
| credentials | (internal) | the life events above |

Most actions have **requests** under them (`KAUTH_REQ_*`) as the
first argument, for example `KAUTH_SYSTEM_TIME` with
`KAUTH_REQ_SYSTEM_TIME_SYSTEM` or `..._RTCOFFSET`.  The header
`sys/sys/kauth.h` is the complete list; a new check adds an action or
request there and a vote for it in the models.

A subsystem may register a scope of its own (`kauth_register_scope()`);
`secmodel_overlay` does, as shown below.

## How a decision is made

`kauth_authorize_action()` calls every listener on the scope in turn.
Each returns one of three votes:

- `KAUTH_RESULT_ALLOW`: the listener permits it;
- `KAUTH_RESULT_DENY`: the listener forbids it;
- `KAUTH_RESULT_DEFER`: the listener has no opinion.

**Any deny wins**; otherwise any allow permits; if every listener
deferred, the request is refused (`EPERM`), unless no security model at
all is loaded, when it is allowed.  So a model can only add
restrictions to what another model allows, never override another
model's denial, and an action no model knows about is denied.

The **vnode scope** differs in two ways.  A denial is `EACCES`, and
when every listener defers, the answer is the file system's own: the
caller passes in the result of the classic permission check
(`genfs_can_access()` with owner, group and mode, or an ACL check
`genfs_can_access_acl_posix1e()` / `..._nfs4()`), already computed.
A UFS `VOP_ACCESS` is, in full:

    kauth_authorize_vnode(cred,
        KAUTH_ACCESS_ACTION(accmode, vp->v_type, mode),
        vp, NULL,
        genfs_can_access(vp, cred, uid, gid, mode, acl, accmode));

so the mode bits decide unless a model has a stronger opinion.  A file
system that cannot decide in advance (NFS, whose server checks) passes
`KAUTH_VNODE_REMOTEFS` and is allowed through to let the server decide.

Listeners are added with `kauth_listen_scope()` and removed with
`kauth_unlisten_scope()`; a model removes its listeners when it is
unloaded.

## Security models

A model is a kernel module of class `MODULE_CLASS_SECMODEL` that
registers itself (`secmodel_register()`, with an identifier such as
`org.netbsd.secmodel.suser`) and its listeners.  Models may answer
questions from other models through `secmodel_eval()`; securelevel's
"is the securelevel above N?" is asked that way.

| Model | Role |
|---|---|
| `suser` | the super-user (effective user ID 0) is allowed almost everything; others are deferred |
| `securelevel` | denies operations above a level even to the super-user |
| `extensions` | sysctl-switchable additions under `security.models.extensions` |
| `bsd44` | the traditional model: loads `suser`, `securelevel` and `extensions` |
| `overlay` | a sample: runs `bsd44`'s listeners on private scopes behind its own, as a filter for local policies |
| `keylock` | experimental: allows or forbids operations by the position of a hardware key lock |

`sys/conf/std` puts `secmodel_bsd44` and `secmodel_extensions` in every
kernel.

**suser** listens on every scope and allows when the caller's
effective user ID is 0, with exceptions spelled out per action (it does
not allow execution of a file with no execute bit, for instance).  For
ordinary users it defers, which leaves the decision to the other
listeners or, on vnodes, to the file system.

**securelevel** (`security.models.securelevel.securelevel`, also
`kern.securelevel`) denies at levels 1 and 2 what would let even the
super-user change the running system underneath its protections:
writing kernel memory, writing raw disks of mounted file systems,
clearing immutable and append-only flags, loading modules; level 2
adds read-only raw disks, no new mounts, no stepping the clock back,
and fixed firewall rules.  The level can be raised at any time and
lowered only by init.  The system runs at 0 in single-user mode;
`/etc/rc.d/securelevel` raises it to 1 before daemons and logins
start, or to the `securelevel` of rc.conf(5) if that is higher.
The full list is in secmodel_securelevel(9).

**extensions** adds switches that loosen or tighten the traditional
rules: `curtain` (objects such as processes and sockets are filtered by the
user asking, so users see only their own),
`usermount` (ordinary users may mount on directories they own),
`user_set_cpu_affinity`, `user_set_dbregs`, and `hardlink_check_uid`
/ `hardlink_check_gid` (no hard links to files one does not own or is
not in the group of).

## Rules for kernel code

1. Never test `kauth_cred_geteuid(cred) == 0` to grant something; ask
   kauth with an action that says what is being done, and add one if
   none fits.
2. Pass the objects the decision needs (the process, the vnode, the
   socket) as the arguments the action defines, so a model can judge
   by them.
3. Use the LWP's credential (`curlwp->l_cred`, `kauth_cred_get()`)
   for checks; take a reference (`kauth_cred_hold()`) to keep a
   credential beyond the call, as open files do (`f_cred`).
4. Never change a credential that may be shared; copy it.
5. A new action is denied until a model votes for it: add the vote to
   `suser` (and, if it touches the system's integrity, to
   `securelevel`) in the same change.

## Source pointers

- `sys/sys/kauth.h`, `sys/kern/kern_auth.c`
- `sys/secmodel/secmodel.c`, `sys/secmodel/{suser,securelevel,extensions,bsd44,overlay,keylock}/`
- `sys/kern/kern_prot.c` (ID changes), `proc_crmod_enter()` /
  `proc_crmod_leave()` in `sys/kern/kern_proc.c`
- `sys/miscfs/genfs/genfs_vnops.c` (`genfs_can_access()` and the other
  `genfs_can_*` helpers)
- kauth(9), secmodel(9), secmodel_suser(9), secmodel_securelevel(9),
  secmodel_extensions(9), secmodel_bsd44(9), secmodel_overlay(9)
