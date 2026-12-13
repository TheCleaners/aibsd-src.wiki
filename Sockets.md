*Part B6, chapter 4 (The kernel: networking) · previous: [The IP stack](The-IP-stack) · [contents](Home) · next: [Kernel RPC](Kernel-RPC)*

# Sockets

*Status: todo — scope and source pointers only.*

The socket layer between system calls and protocols: `struct socket`,
socket buffers and their locking, the protocol switch (`protosw`),
`soreceive` and `sosend`, and how socket events reach poll and kqueue.

## Source pointers

- `sys/kern/uipc_socket.c`, `uipc_socket2.c`, `uipc_syscalls.c`,
  `sys/sys/socketvar.h`, `sys/sys/protosw.h`
- socket(2), sockopt(9)
