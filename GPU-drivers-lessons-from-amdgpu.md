# GPU drivers: lessons from amdgpu

amdgpu, AMD's Linux driver for its GPUs since 2015, is about 935 C
files: a fifth of a whole BSD kernel.  Most of it is not graphics.  This
chapter reads it for the ideas that hold for systems programming in
general, and points to where each one shows up in aiBSD.  Paths are
relative to `sys/external/bsd/drm2/dist/drm/amd/`.

## A GPU is many processors

A modern GPU is not one processor but a set of independent engines,
each with its own microcontroller running firmware:

| Engine | Job | amdgpu |
|---|---|---|
| GFX / compute | shaders: drawing and general computation | `gfx_v*.c` |
| SDMA | copying and filling memory | `sdma_v*.c` |
| VCN, JPEG | video encode and decode | `vcn_v*.c`, `jpeg_v*.c` |
| DCN | display: scanning images out to monitors | `display/` (DC) |
| SMU | power, clocks, fans, temperatures | `pm/swsmu/` |
| PSP | security processor: loads the others' firmware | `amdgpu_psp.c` |
| MES | schedules work queues in hardware | `mes_v*.c` |

Each engine type comes in versions, and a GPU combines particular
versions of each.  Newer GPUs describe their combination in a table in
VRAM, which `amdgpu_discovery.c` reads to pick the matching code
(about 85 calls to `amdgpu_device_ip_block_add`).  The driver is then
a list of *IP blocks* with common hooks (`early_init`, `sw_init`,
`hw_init`, `suspend`, `resume`, ...), run in order.

**The lesson:** large hardware is a network of cooperating agents, and
the driver mostly coordinates them -- boots them in the right order
(the PSP first, because it authenticates everyone else's firmware),
hands them work, and recovers them when one fails.  The 98
per-generation files in `amdgpu/` show how a vendor versions hardware
interfaces without dropping old chips.

## Work is asynchronous: rings, doorbells, fences

The CPU never draws.  It writes *commands* into a **ring buffer**, a
circular array in memory both sides can reach, and tells the engine
how far it has written:

1. the driver appends packets at the write pointer (`wptr`);
2. pads to the engine's fetch size and issues a memory barrier
   (`amdgpu_ring_commit`: `mb()` before `amdgpu_ring_set_wptr`), so
   that the commands are in memory before the engine can see the new
   pointer;
3. writes the new pointer to a **doorbell**, a register in a BAR set
   aside for it, which wakes the engine;
4. the engine reads packets up to `wptr` and advances its read pointer
   (`rptr`).

That is the producer/consumer queue of every operating system course,
with the hardware as the consumer and the ordering made explicit.  The
same structure runs backwards for interrupts: the GPU writes events into
an **interrupt ring** (`amdgpu_ih.c`) and the driver consumes them.

The CPU learns that work is done through a **fence**: the driver ends a
job with a packet that makes the engine write a sequence number to
memory and raise an interrupt (`amdgpu_ring_emit_fence`).
`amdgpu_fence_process` reads the last number written and signals every
fence up to it.  Fences are the currency of the whole graphics stack:

- `dma_fence` (`linux_dma_fence.c` in the compat layer) is the common
  type, shared between drivers and with user space (sync files);
- the **GPU scheduler** (`drmkms_sched`) queues jobs per ring and
  starts each once the fences it depends on have signalled;
- **reservation objects** (`dma_resv`, locked with `ww_mutex`) record
  which fences each buffer is busy with.

**The lesson:** asynchronous systems stand on two skills -- ordering
(barriers, and which side may see what when) and *knowing when
something has finished*.  Most GPU driver bugs are lifetime bugs:
memory freed or reused while an engine still reads it.

## Memory is the hard part

GPUs compute easily; feeding them memory is what is hard.

**Memory domains.**  A discrete GPU has its own memory, VRAM, which the
CPU reaches only through a PCI BAR -- often a 256 MiB window onto many
gigabytes (`visible_vram_size` against `real_vram_size`; see
[PCI](PCI) on resizable BARs).  The GPU also reaches system RAM through
its own page table, the **GTT**.  A buffer lives in one domain at a time
and moves under pressure: VRAM to GTT when VRAM is full, back when it
is used again.  That is TTM's job (`drmkms_ttm`), and it is why mappings
must be revocable: a process that mapped a buffer must not keep
reaching the old copy after a move ([Memory and
DMA](Memory-and-DMA#taking-mappings-back)).

**Memory types.**  Whether the CPU caches a page is decided per mapping,
and must agree between mappings: the GPU reads RAM without snooping the
CPU's caches for some buffers, so those must be write-combining or
uncached everywhere ([Page tables, TLBs, memory
types](Page-tables-TLBs-and-memory-types)).  A conflicting cached alias
is not a slowdown but undefined behaviour.

**A second MMU.**  The GPU translates addresses with page tables of its
own, one set per process (`amdgpu_vm.c`, `amdgpu_vm_pt.c`), updated by
the CPU or by SDMA jobs, with TLB flushes the driver must order with the
work that uses them.  A GPU driver contains a small virtual memory
system next to the kernel's.

**The lesson:** a GPU driver teaches virtual memory, caching and
coherence more concretely than most textbooks, because it must manage
all three for a device with different rules from the CPU.

## The fast path is short; the slow paths are the driver

Submitting work is a few writes.  The bulk of amdgpu handles what goes
wrong or changes:

- **Initialisation**: firmware loading through the PSP, discovery,
  bringing up each IP block, reserving memory regions the firmware uses.
- **Power**: the SMU changes clocks and voltages, engines power down
  when idle, the whole GPU suspends with the system ([Power
  management](Power-management)).
- **Hangs and reset**: when a job runs too long the scheduler calls
  `amdgpu_job_timedout`, which tries to reset the engine and, failing
  that, the GPU (`amdgpu_device_gpu_recover`, `amdgpu_reset.c`), then
  replays or fails the jobs in flight.
- **Errors**: RAS reports corrected and uncorrected memory errors and
  retires bad pages (`ras/`).
- **Removal**: a GPU can disappear (an external enclosure, a fatal
  error), and every user -- open files, mappings, fences other drivers
  wait on -- must fail cleanly ([Devices and
  drivers](Devices-and-drivers)).

**The lesson:** robust systems code is mostly failure handling, and it
must be designed in: a reset has to be possible at any point the
hardware can hang, which shapes every data structure.

## Code shared across operating systems

The display code, DC (`display/dc/`), is a library AMD shares between
Linux and Windows.  It talks to the operating system only through a
thin layer, `amdgpu_dm` and `dm_helpers` (*display manager*).  Its
types are its own: `dm_helpers_allocate_gpu_mem` takes a `long long *`
where callers pass `uint64_t *`, which only compiles where those are the
same type -- one reason aiBSD compiles DRM with Linux's integer model
([DRM integration](DRM-integration#configuration-and-warnings-building-like-kbuild)).

Part of DC, DML (92 files), computes display bandwidth and timing in
**floating point**.  Kernels normally avoid the FPU: user processes'
FPU state must be saved before the kernel may touch it, and the kernel
must not be preempted while it holds the FPU.  DC brackets its
floating-point code with `DC_FP_START`/`DC_FP_END` (`dc_fpu.c`), on
Linux's `kernel_fpu_begin`/`end` -- NetBSD's `fpu_kern_enter`/`leave`
(`<linux/fpu.h>`) -- and those files alone are compiled with FPU
instructions enabled.

**The lesson:** sharing code across operating systems works through a
narrow, explicit boundary; whatever leaks across it (types, build
assumptions) is what a port must reproduce.

## What porting it teaches

Moving amdgpu to NetBSD shows how much of a program's meaning lives
outside its source text:

- the **build**: Kbuild's configuration (off means undefined), its
  warning set, its per-file flags -- reproduced so that the code means
  the same thing ([DRM integration](DRM-integration));
- the **compiler's model**: what `int64_t` is, what `__always_inline`
  expands to;
- the **loader**: how link sets reach a module, which symbols a module
  linker accepts ([The compat layer](Linux-compatibility-layer));
- the **kernel interfaces** it was written against -- `struct page`,
  `vm_ops->fault`, `pci_driver` -- which a compat layer can provide on a
  different VM and driver model because they are interfaces, not
  implementations.

## Skills it builds

- Reading register specifications; safe MMIO, with posted writes
  flushed by a read before relying on them ([PCI](PCI)).
- Interrupts at scale: MSI-X vectors per engine, interrupt rings.
- Firmware loading and authenticated boot chains ([Firmware](Firmware)).
- Debugging without a debugger: register state, ring contents, fence
  sequence numbers, device core dumps after a hang.
- Concurrency with external agents: the "other thread" is hardware that
  ignores your locks.

## Reading order

1. A small KMS driver (DRM's `vkms`): the display model -- CRTCs,
   planes, connectors -- and atomic commits.
2. `amdgpu/amdgpu_ring.c` and `amdgpu/amdgpu_fence.c`: submission and
   completion end to end.
3. TTM (`dist/drm/ttm/ttm_bo.c`, `ttm_tt.c`): placement and eviction.
4. `amdgpu/amdgpu_vm.c`: the GPU's own virtual memory.
5. The other half: user space.  Mesa's drivers (RadeonSI for OpenGL,
   RADV for Vulkan) build the command streams the kernel submits; a
   small Vulkan program traced down to its ioctls shows the whole path.
6. On Linux, AMD's `umr` reads registers, rings and wave state live.

## Further reading

- AMD's register and ISA documentation: the GPUOpen documentation site
  publishes instruction-set manuals for each GCN and RDNA generation.
- The Linux kernel's GPU documentation (`Documentation/gpu/` in the
  kernel tree): DRM memory management, the scheduler, `dma-buf`, and an
  amdgpu section with a glossary.
