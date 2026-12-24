*Part B7, chapter 9 (The kernel: devices) · previous: [Power management](Power-management) · [contents](Home) · next: [System calls and other numbered ABIs](Numbered-ABI-spaces)*

*placeholder*

# Random numbers

The kernel and every program need unpredictable numbers: keys,
nonces, address-space layout, TCP sequence numbers, hash seeds.
NetBSD gathers **entropy** from devices into a pool, decides when the
pool holds enough to be unpredictable, and feeds deterministic
generators from it.  This chapter covers the pool, the sources, the
kernel's generators and the interfaces to userland
(`sys/kern/kern_entropy.c`, `subr_cprng.c`, `sys_getrandom.c`,
`sys/dev/random.c`).

## The entropy pool

The pool (`lib/libkern/entpool.c`) is a **Keccak sponge** used as a
duplex: data from sources is absorbed, output is squeezed out, and the
state cannot be run backwards, so output reveals nothing about earlier
output.  Its capacity, 32 bytes (`ENTROPY_CAPACITY`), is also how much
entropy the system wants: 256 bits (`MINENTROPYBITS`).

**Per-CPU pools.**  Each CPU has its own pool (`struct entropy_cpu`),
so a driver adding samples on its CPU takes no global lock.
`entropy_enter()` absorbs data into the current CPU's pool and adds
the claimed bits to the CPU's pending count.  The global pool takes
them in by **consolidation** (`entropy_consolidate()`): a cross-call
makes every CPU squeeze its pool into the global one.  Consolidation
happens when the CPUs together claim enough to reach full entropy,
so that the global pool moves from "not enough" to "enough" in one
step and an attacker cannot guess its state piece by piece.  After
that the housekeeping thread consolidates at most once a minute, and
only when new samples come in.  Early in boot, while `cold`, there
is only the global pool, guarded by `splhigh`.

**Readiness and the epoch.**  The pool is **ready** once the global
pool has received 256 bits (`entropy_ready()`).  The **entropy epoch**
(`kern.entropy.epoch`) changes each time the global pool goes from
partial to full entropy, and on `sysctl -w kern.entropy.consolidate=1`;
generators compare it with the epoch they were seeded at and reseed
when it moves.

## Sources

A source is a `struct krndsource` (`sys/sys/rndsource.h`), registered
with `rnd_attach_source(rs, name, type, flags)`.  The driver adds
samples with `rnd_add_data(rs, buf, len, entropybits)` (or
`rnd_add_data_intr()` from hard interrupt context, which may drop
samples rather than wait).  `entropybits` is the driver's claim of
how much entropy the data holds.

| Kind | Examples | Claimed entropy |
|---|---|---|
| hardware random number generators | `cpu_rng` (RDRAND/RDSEED on x86), aarch64 `RNDRRS`, the Raspberry Pi's `bcm2835rng`, TPM, `amdccp` | what the hardware specifies, after a repetition test (`cpu_rng` claims nothing for a sample that repeats) |
| event timing | disks, network interfaces, keyboards, mice | **zero**: timestamps are mixed in, never counted |
| seed | the seed file, from the boot loader | the bits it was saved with, once per boot |
| writes to `/dev/random` | `rndctl`, anyone | full for a caller authorized with `KAUTH_DEVICE_RND_ADDDATA_ESTIMATE` (root), zero otherwise |

Flags decide what is used: `RND_FLAG_COLLECT_VALUE` (the data),
`RND_FLAG_COLLECT_TIME` (a timestamp per sample, from
`entropy_timer()`), `RND_FLAG_NO_ESTIMATE` (count nothing), and
`RND_FLAG_HASCB` for sources that produce on request: when the pool
needs entropy, `entropy_request()` calls their callback
(`rndsource_setcb()`), which is how hardware generators are drawn on.
rndctl(8) lists sources and their counts and turns collection or
estimation off per source or type.

**The seed file.**  `/etc/rc.d/random_seed` saves the pool's output
to `/var/db/entropy-file` at shutdown and at boot (`rndctl -S`), and
loads it at boot (`rndctl -L`).  The boot loader may also load it
(`rndseed` in boot.cfg) so the kernel is seeded before any driver
attaches; `entropy_seed()` checks its checksum, credits its bits only
once per boot, and the file is rewritten as soon as possible so the
same seed is never credited twice.

## Generators in the kernel

- **`cprng_strong()`** (`sys/kern/subr_cprng.c`): a NIST Hash_DRBG
  (SHA-256, `sys/crypto/nist_hash_drbg`) per CPU, seeded from the
  pool and reseeded when the epoch changes.  `kern_cprng` serves the
  kernel, `user_cprng` the short reads of userland.  For keys and
  anything that must be unpredictable.
- **`cprng_fast32()`, `cprng_fast64()`, `cprng_fast()`**
  (`sys/crypto/cprng_fast/`): ChaCha per CPU, seeded from
  `cprng_strong` and reseeded from a soft interrupt when the epoch
  changes; cheap, and callable at up to `IPL_VM`.  For sequence numbers, IDs, hash
  perturbation, ASLR offsets.
- **`entropy_extract()`**: raw output of the global pool, for seeding
  the above.

Neither generator blocks; before the pool is ready they produce output
from whatever entropy there is.

## Interfaces to userland

| Interface | Before the pool is ready | After |
|---|---|---|
| `getrandom(buf, n, 0)` | blocks (signals interrupt it) | returns at once |
| `getrandom(..., GRND_NONBLOCK)` | fails with `EAGAIN` | returns at once |
| `getrandom(..., GRND_INSECURE)`, `/dev/urandom` | returns at once | returns at once |
| `getrandom(..., GRND_RANDOM)`, `/dev/random` | blocks | returns at most 32 bytes per call, each call drawing on the pool afresh |
| `sysctl kern.arandom` (`KERN_ARND`) | returns at once | returns at once |

Requests up to 512 bytes (`RANDOM_BUFSIZE`) are served from
`user_cprng` once the pool is ready; larger ones, and early ones, from
a Hash_DRBG instantiated for the call from a fresh pool extraction
(`dogetrandom()`).  `getentropy(3)` reads `kern.arandom`, at most 256
bytes, and never blocks.

**arc4random(3)** (`lib/libc/gen/arc4random.c`) is the normal way for
programs to get random numbers: a ChaCha20 generator per thread,
seeded from `kern.arandom`, reseeded when `kern.entropy.epoch` changes
and after a fork (its state lives in pages mapped
`MAP_INHERIT_ZERO`, so a child starts with an empty state).  It never
fails and never blocks.

## Rules

1. Keys and secrets come from `cprng_strong()` (kernel) or
   `arc4random`/`getrandom` (userland); `cprng_fast` is for values that
   need to be unpredictable only statistically.
2. A driver claims entropy only for a physical source it can vouch for;
   timing samples claim zero.
3. Never block on entropy from a context that the entropy depends on
   (early boot, interrupt handlers): use the non-blocking interfaces.
4. Never store random output in memory that outlives its use without
   clearing it (`explicit_memset()`).

## Source pointers

- `sys/kern/kern_entropy.c`, `sys/lib/libkern/entpool.c`,
  `sys/sys/entropy.h`, `sys/sys/rndsource.h`, `sys/sys/rndio.h`
- `sys/kern/subr_cprng.c`, `sys/crypto/nist_hash_drbg/`,
  `sys/crypto/cprng_fast/`
- `sys/kern/sys_getrandom.c`, `sys/dev/random.c`
- `sys/arch/x86/x86/cpu_rng.c`, `sys/arch/aarch64/aarch64/cpu.c`
  (`rndrrs`), `sys/arch/arm/broadcom/bcm2835_rng.c`
- `lib/libc/gen/arc4random.c`, `etc/rc.d/random_seed`, `sbin/rndctl/`
- rnd(4), getrandom(2), arc4random(3), rndctl(8), entropy(7),
  rnd(9), cprng(9)
