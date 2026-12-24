*Appendix · [Glossary](Glossary) · [Source map](Source-map) · [Diagrams](Diagrams) · [contents](Home)*

# Further reading

The books, papers and specifications cited across this book, collected
by subsystem.  Each chapter's own "Further reading" lists the manual
pages and source files for its subject; the section 9 manual pages
(`share/man/man9`) are the kernel's API reference throughout.

## The kernel as a whole

- Marshall Kirk McKusick, George V. Neville-Neil and Robert N. M.
  Watson, *The Design and Implementation of the FreeBSD Operating
  System* — descriptors and kqueue, timecounters, decay-usage
  scheduling, the buffer cache; much of it holds for NetBSD.
  [Files, descriptors and device nodes](Files-descriptors-and-device-nodes),
  [Time, timers and scheduling](Time-timers-and-scheduling).
- Maurice J. Bach, *The Design of the UNIX Operating System* — the
  buffer cache's algorithms (`bread`, `brelse`), which `vfs_bio.c`
  cites by page.  [Block I/O and caches](Block-I-O-and-caches).
- Antti Kantee, *Flexible Operating System Internals: The Design and
  Implementation of the Anykernel and Rump Kernels* — rump kernels.
  [Testing](Testing#unit-tests-in-a-rump-kernel).
- Jochen Kunz, *Writing Drivers for NetBSD* — autoconf and drivers.
  [Devices and drivers](Devices-and-drivers).
- The NetBSD Guide and NetBSD Internals (on NetBSD's web site), and
  the tech-kern mailing list archives.
- Alex Depoutovitch and Michael Stumm, "Otherworld: Giving
  Applications a Chance to Survive OS Kernel Crashes", EuroSys 2010 —
  a crash kernel that rebuilds processes from the dead kernel's
  memory.  [Roadmap H1](Roadmap#phase-3--developer-platform-and-buses).

## Execution, time and scheduling

- George Varghese and Tony Lauck, "Hashed and Hierarchical Timing
  Wheels", SOSP 1987 — the callout wheel.
  [Time, timers and scheduling](Time-timers-and-scheduling#callouts).
- Dan Tsafrir, Yoav Etsion and Dror G. Feitelson, "Secretly
  monopolizing the CPU without superuser privileges", USENIX Security
  2007 — why CPU use sampled at the tick can be dodged.
  [Time, timers and scheduling](Time-timers-and-scheduling#time-sharing-priorities).
- Dan Tsafrir, Yoav Etsion, Dror G. Feitelson and Scott Kirkpatrick,
  "System noise, OS clock ticks, and fine-grained parallel
  applications", ICS 2005 — the cost of ticks.
  [Plan K9](Plan-high-resolution-timers-and-realtime).
- Alejandra Morales Ruiz, "Cryogenic: enabling power-aware
  applications on Linux", 2014 — deferring work until a device is
  awake.  [Plan K9](Plan-high-resolution-timers-and-realtime).
- Tang et al., "On the defectiveness of SCHED_DEADLINE w.r.t.
  tardiness and affinities, and a partial fix", RTNS 2021.
  [Plan K9](Plan-high-resolution-timers-and-realtime).

## Concurrency and scalability

- Austin T. Clements et al., "The Scalable Commutativity Rule:
  Designing Scalable Software for Multicore Processors", SOSP 2013 —
  the acceptance test for removing the kernel lock.
  [Roadmap](Roadmap#storage-and-networking-gaps).
- Pesterev et al., "Improving Network Connection Locality on
  Multicore Systems" (Affinity-Accept), EuroSys 2012, and Lin et al.,
  "Scalable Kernel TCP Design and Implementation for Short-Lived
  Connections" (Fastsocket), ASPLOS 2016 — per-connection processing.
  [Roadmap](Roadmap#storage-and-networking-gaps).
- Bhat et al., "Scaling a file system to many cores using an
  operation log" (ScaleFS), SOSP 2017.  [Roadmap](Roadmap#phase-4--depth).
- Thomas H. Cormen et al., *Introduction to Algorithms*, chapter 13 —
  red-black trees.
  [The compatibility layer](Linux-compatibility-layer).

## Memory

- Charles D. Cranor, *The Design and Implementation of the UVM Virtual
  Memory System* (1998) — objects, amaps, anons, loans, the pmap
  interface.  [Virtual memory](Virtual-memory),
  [UVM internals](UVM-internals).
- Song Jiang, Feng Chen and Xiaodong Zhang, "CLOCK-Pro: An Effective
  Improvement of the CLOCK Replacement", USENIX Annual Technical
  Conference 2005.  [UVM internals](UVM-internals).
- Juan Navarro, Sitaram Iyer, Peter Druschel and Alan Cox, "Practical,
  Transparent Operating System Support for Superpages", OSDI 2002 —
  reservations, promotion and demotion; FreeBSD's `vm_reserv.c`.
  [Roadmap K6](Roadmap#phase-4--depth).
- Zhao et al., "Contiguitas: The Pursuit of Physical Memory Contiguity
  in Datacenters", ISCA 2023.
  [Contiguous physical memory](Contiguous-physical-memory).
- Jason R. Thorpe, *A Machine-Independent DMA Framework for NetBSD*
  (`share/doc/papers/bus_dma`).  [Memory and DMA](Memory-and-DMA).
- Mel Gorman, *Understanding the Linux Virtual Memory Manager* (2004).
  [Virtual memory](Virtual-memory).
- Intel 64 and IA-32 Architectures Software Developer's Manual, volume
  3A, chapters 4 and 11; AMD64 Architecture Programmer's Manual,
  volume 2.  [Page tables, TLBs and memory types](Page-tables-TLBs-and-memory-types).
- Jing et al., "Optimistic Recovery for High-Availability Software
  via Partial Process State Preservation", SOSP 2025 — Phoenix: a
  failed process restarted with chosen memory kept across exec.
  [Roadmap H1](Roadmap#phase-3--developer-platform-and-buses).

## Files and storage

- Chuck Silvers, "UBC: An Efficient Unified I/O and Memory Caching
  Subsystem for NetBSD", FREENIX track, USENIX Annual Technical
  Conference 2000.  [Block I/O and caches](Block-I-O-and-caches).
- Sage A. Weil et al., "CRUSH: Controlled, Scalable, Decentralized
  Placement of Replicated Data", SC 2006.
  [Roadmap](Roadmap#phase-4--depth).

## Devices and buses

- Anton Burtsev et al., "Evolving Operating Systems Towards Secure
  Kernel-Driver Interfaces", HotOS 2023 — heap isolation, single
  ownership and linearity, so that a crashed driver is cleaned up by
  freeing what it owns.  [Roadmap H1](Roadmap#phase-3--developer-platform-and-buses).
- Michael M. Swift, Brian N. Bershad and Henry M. Levy, "Improving the
  Reliability of Commodity Operating Systems", SOSP 2003 — Nooks: an
  object tracker that records what an extension holds and releases it
  when the extension faults.  [Devices and drivers](Devices-and-drivers).
- Michael M. Swift, Muthukaruppan Annamalai, Brian N. Bershad and
  Henry M. Levy, "Recovering Device Drivers", OSDI 2004 — shadow
  drivers: the kernel's requests recorded and replayed to a restarted
  driver.  [Roadmap H1](Roadmap#phase-3--developer-platform-and-buses).
- Vikram Narayanan et al., "RedLeaf: Isolation and Communication in a
  Safe Operating System", OSDI 2020 — fault isolation by language
  safety: the conditions for a domain to fail cleanly, and the cost of
  crossing and restarting.  [Roadmap H1](Roadmap#phase-3--developer-platform-and-buses).
- Bhat, van der Kouwe, Bos and Giuffrida, "FIRestarter: Practical
  Software Crash Recovery with Targeted Library-level Fault Injection",
  DSN 2021 — recovery through a program's own error paths, and fault
  injection to make those paths trustworthy.
  [Testing](Testing#every-failed-attach-once-planned-aibsd).
- Hu, Goel and Bindschaedler, "Don't Trust the Code, Check Its
  Effects: Runtime Refinement for Regenerated Systems Code Under an
  Adversarial Generator", PACMI 2026 (arXiv 2609.00430) — a position
  paper, without an implementation: a fixed mediator checks each
  effect generated code proposes against a small specification.
  [Backlog](Backlog#testing).
- Li, Tang and Hsu, "Compartment, Crash, and Continue: Toward Resilient
  Monolithic OS Kernels", KISV 2025 (doi 10.1145/3765889.3767044) —
  kCOMALIVE: a per-call log of allocations and locks, and rollback of
  critical sections.  [Roadmap H1](Roadmap#phase-3--developer-platform-and-buses).
- Kadav, Renzelmann and Swift, "Fine-grained Fault Tolerance using
  Device Checkpoints", ASPLOS 2013 — device state checkpointed through
  the power-management save and restore path.
  [Roadmap H1](Roadmap#phase-3--developer-platform-and-buses).
- Talebi et al., "Undo Workarounds for Kernel Bugs", USENIX Security
  2021 — Bowknot: acquisition and release pairs mined from the
  kernel's own error paths.  [Backlog](Backlog#netbsd-core-changes),
  core change 97.
- Lefeuvre, Dautenhahn, Chisnall and Olivier, "SoK: Software
  Compartmentalization", IEEE S&P 2025 — policy, abstraction and
  mechanism kept apart.  [Roadmap H1](Roadmap#phase-3--developer-platform-and-buses).
- Huang et al., "SoK: Understanding the Attack Surface in Device Driver
  Isolation Frameworks", arXiv 2412.16754, 2024 — what crosses the
  boundary: shared fields, unchecked driver writes, unbalanced
  resources and lock state.  [Roadmap H1](Roadmap#phase-3--developer-platform-and-buses).
- Lim et al., "Securing Monolithic Kernels using Compartmentalization",
  arXiv 2404.08716, 2024 — a survey of fault-isolating sandboxes
  against safeboxes.  [Roadmap H1](Roadmap#phase-3--developer-platform-and-buses).
- The USB 2.0 specification (chapters 8, 9 and 11) and the eXtensible
  Host Controller Interface specification 1.2.  [USB](USB).
- IEEE Std 802.11 (clauses 11 and 12).
  [Wi-Fi and net80211](Wi-Fi-and-net80211).
- The OASIS *Virtual I/O Device (VIRTIO)* specification; AMD's
  instruction-set manuals for GCN and RDNA (GPUOpen).
  [GPU drivers](GPU-drivers-lessons-from-amdgpu).

## Floating point and numerics

- Jean-Michel Muller et al., *Handbook of Floating-Point Arithmetic*,
  2nd ed., Birkhäuser 2018 — formats, rounding, error-free
  transformations, double-word arithmetic, software implementation.
  [Rounding modes and exceptions](Rounding-modes-and-exceptions) and
  the chapters after it.
- T. J. Dekker, "A floating-point technique for extending the available
  precision", *Numerische Mathematik* 18 (1971) — Fast2Sum and the
  exact product.  [Error-free transformations](Error-free-transformations).
- Donald E. Knuth, *The Art of Computer Programming*, vol. 2, section
  4.2.2 — TwoSum.  [Error-free transformations](Error-free-transformations).
- Sylvie Boldo and Guillaume Melquiond, "Emulation of FMA and correctly
  rounded sums: proved algorithms using rounding to odd", *IEEE
  Transactions on Computers* 57(4), 2008.
  [Double rounding, and rounding to odd](Double-rounding-and-round-to-odd).
- John R. Hauser, Berkeley SoftFloat and TestFloat, release 3.
  [Software binary128](Software-binary128).
- Alexei Sibidanov, Paul Zimmermann and Stéphane Glondu, "The CORE-MATH
  Project", ARITH 2022 — correctly rounded functions and their worst
  cases.  [Testing numerical code](Testing-numerical-code).
- ISO/IEC 9899:2024 (C23), Annex F, and IEEE 754-2019.
  [Rounding modes and exceptions](Rounding-modes-and-exceptions).

## Verification and models

- Gwynne et al., "brg-pk: A Practical Verified High-Throughput Kernel
  Lock for OpenBSD", ACM SIGOPS Annual Technical Conference 2026.
- Michalis Kokologiannakis and Viktor Vafeiadis, "GenMC: A Model
  Checker for Weak Memory Models", CAV 2021.
- Tunç et al., "Sound Dynamic Deadlock Prediction in Linear Time",
  PACMPL 2023.
- Hutchins et al., "C/C++ Thread Safety Analysis", SCAM 2014.
- Gong et al., "A Comprehensive Study of Concurrency Bugs in the Linux
  Kernel", ICSE Companion 2026.
- Carbonneaux et al., "Applying Formal Verification to Microkernel IPC
  at Meta", CPP 2022.

All six are cited in the [Roadmap's](Roadmap#phase-4--depth) plan for
machine-checked locking (Q2); the models already in the tree are in
[Models of kernel protocols](Models-of-kernel-protocols).
