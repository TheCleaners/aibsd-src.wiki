*Part B8, chapter 6 (The kernel: the user boundary) · previous: [Linux binary emulation](Linux-binary-emulation) · [contents](Home) · next: [The boot loader](The-boot-loader)*

# Security: kauth and secmodel

*Status: todo — scope and source pointers only.*

How the kernel decides whether an operation is allowed: kauth(9)
credentials, scopes (generic, system, process, network, machdep,
device, credentials, vnode) and the listeners that vote on each
request, and the security models that register those listeners
(`suser`, `securelevel`, `bsd44`, `extensions`).

## Source pointers

- `sys/kern/kern_auth.c`, `sys/sys/kauth.h`
- `sys/secmodel/` (`secmodel.c` and one directory per model)
- kauth(9), secmodel(9), secmodel_suser(9), secmodel_securelevel(9)
