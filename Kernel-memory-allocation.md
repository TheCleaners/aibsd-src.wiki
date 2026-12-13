*Part B4, chapter 4 (The kernel: memory) · previous: [Page tables, TLBs and memory types](Page-tables-TLBs-and-memory-types) · [contents](Home) · next: [Contiguous physical memory](Contiguous-physical-memory)*

# Kernel memory allocation

How kernel code gets memory, and how it reaches the memory of user
processes.  What the allocators sit on -- pages, the kernel map, the
page daemon -- is in [Virtual memory](Virtual-memory) and
[UVM internals](UVM-internals); memory for devices is in
[Memory and DMA](Memory-and-DMA).

Kernel memory is **wired**: it is never paged out, so touching it
never faults and never sleeps.  That is what makes it usable from
interrupt handlers and under spin locks, and also why it is scarce:
every byte allocated is physical memory taken from user programs.

**kmem(9)** is the general allocator:

```c
p = kmem_alloc(sizeof(*p), KM_SLEEP);	/* never fails */
...
kmem_free(p, sizeof(*p));		/* the same size, always */
```

- `KM_SLEEP` may sleep until memory is available and then cannot
  fail: no NULL check.  `KM_NOSLEEP` may return NULL and is
  discouraged; where sleeping is impossible because of a held lock,
  allocate before taking the lock (kmem(9) shows the retry pattern).
  It fails only when memory is short, not because another thread is
  growing the same pool ([UVM internals](UVM-internals#growing-a-pool-and-when-a-get-that-may-not-sleep-fails)).
  The general rule: allocate where you may sleep (attach, open) with
  the sleeping flag; on a data path that may not sleep, drop the frame
  or request when a no-wait allocation fails, and count it.
- `kmem_free` needs the size that was allocated.  Kernels with
  `DIAGNOSTIC` check it (`KMEM_SIZE`), and a mismatch panics.
- `kmem_alloc(0, ...)` is illegal, and so is freeing NULL.
- Sizes up to 16 KiB come from per-size pool caches (`kmem_cache[]`
  and `kmem_cache_big[]` in `sys/kern/subr_kmem.c`), larger ones
  directly from the kernel's virtual memory arena.
- From interrupt context, use `kmem_intr_alloc` or, better, a
  pool cache.

**pool_cache(9)** is for many objects of one size: network buffers,
vnodes, per-request structures.  `pool_cache_init(size, align, ...,
wchan, palloc, ipl, ctor, dtor, arg)` creates one; `pool_cache_get`
and `pool_cache_put` allocate and free.  It keeps per-CPU caches of
free objects, so most allocations touch no shared state, and it can
run a constructor once per object rather than once per allocation
(objects come back constructed).  The `ipl` argument is the highest
IPL it is used from.

**UVM** (`sys/uvm`) manages all of memory; the
[virtual memory chapter](Virtual-memory) explains it.  Drivers meet it
for large or page-granular kernel memory (`uvm_km_alloc(kernel_map,
size, align, UVM_KMF_WIRED | UVM_KMF_ZERO)`), and for memory a device
reads or writes, which goes through bus_dma(9), never through kernel
virtual addresses directly ([Memory and DMA](Memory-and-DMA)).

## User memory: copyin and copyout

A user pointer handed to the kernel is a number the user chose.  It
may point at nothing, at memory that is paged out, at memory another
thread unmaps a moment later, or at the kernel itself.  So the kernel
never dereferences one.  It copies:

```c
error = copyin(uaddr, &args, sizeof(args));	/* user -> kernel */
if (error)
	return error;				/* EFAULT */
...
error = copyout(&result, uaddr, sizeof(result));	/* kernel -> user */
```

`copyin`/`copyout` (`sys/arch/amd64/amd64/copy.S`) first check that
the whole range lies below `VM_MAXUSER_ADDRESS`, so a user cannot make
the kernel copy to or from kernel memory.  Then they copy with plain
instructions.  If a page is not resident, the fault handler pages it
in, sleeping if necessary.  If the address is invalid, `trap()`
(`sys/arch/amd64/amd64/trap.c`) looks the faulting instruction up in
`onfault_table`, a list of the copy routines' address ranges, and
instead of panicking resumes at the routine's fault label with
`EFAULT` as the return value.  On CPUs with SMAP the
kernel cannot touch user pages at all except between the
`SMAP_DISABLE`/`SMAP_ENABLE` (`stac`/`clac`) these functions
execute, which turns an accidental direct dereference into a fault.

Consequences:

- `copyin` and `copyout` may sleep, so they are for thread context
  only, never under a spin lock, and they only reach the *current*
  process's memory.
- Copy once, then validate the copy.  Reading a user value twice lets
  another user thread change it in between (a "double fetch").
- `copyinstr` copies a string with a length limit; `ufetch_32`,
  `ustore_32` and their siblings (`sys/kern/subr_copy.c`) move single
  words.  `uvm_vslock()` wires a user range for the duration of an I/O
  that needs it resident.
- ioctl(2) handlers get a kernel pointer: `sys_ioctl()`
  (`sys/kern/sys_generic.c`) copies in the argument whose size the
  command's `_IOW`/`_IOWR` encoding declares, and copies it out after
  a successful handler for `_IOR`/`_IOWR`.  For `_IOR` alone it zeroes
  the buffer first, so a handler that fills only part of it leaks no
  kernel memory.  Pointers *inside* that structure are still user
  pointers and need `copyin`.

## Further reading

kmem(9), pool(9), pool_cache(9), uvm_km(9), copy(9), ufetch(9);
`sys/kern/subr_kmem.c`, `sys/kern/subr_pool.c`, `sys/uvm/uvm_km.c`,
`sys/arch/amd64/amd64/copy.S`.
