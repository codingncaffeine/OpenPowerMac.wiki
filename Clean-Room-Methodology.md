# Clean-Room Methodology

The rule that governs the project: **every behavior traces to a public
primary source or to a documented deterministic choice — never to another
emulator's source code.**

## The source ladder

Facts are ranked by the strength of their source. Each load-bearing fact in
[[Clean-Room Receipts]] names its tier.

| Tier | Source | Examples here |
|---|---|---|
| 1 | Silicon — captured behavior of real hardware | None yet: no G4 hardware in the loop. A capture pass would re-stamp the test suite hardware-verified. |
| 2 | Primary documentation | MPC7400 User's Manual, MPC7410/7400 combined UM, the 32-bit PowerPC Programming Environments Manual ("PEM"), AltiVec PEM/PIM, the MPC7400 Chip Errata, the Programmer's Reference Guide; for the machine, the graphics card's register reference guide and software development kit, and the ATA/ATAPI standard |
| 3 | Independent tools & suites | Two unrelated compiler toolchains (clang/LLVM and GNU) as behavioral oracles for codegen and disassembly; `llvm-objdump` as the disassembler reference |
| 4 | Behavioral reference — read, never copied | Apple's published xnu kernel source, read as *guest code* to learn what Mac OS X provably requires of the CPU (BAT layouts, DSISR bits it keys on, the reservation-killing `stwcx.` idiom, VRSAVE-masked context switching). xnu is the software that will run *on* the emulator, not an emulator itself. |

Open-source operating-system **drivers** for the same hardware (the Linux
kernel's PMU and frame-buffer drivers, the XFree86 driver for the graphics
card) are tier 4 as well: they are the software a real card and a real
controller had to satisfy, read to learn what the hardware is asked to do
where the vendor's documents are silent, and never copied. Where a driver's
name for a register disagrees with the vendor's document, the document wins.

Emulator source code (SheepShaver, PearPC, QEMU, Dolphin, …) is not on the
ladder and is not consulted.

## Working rules

- **Two-source rule**: load-bearing semantics are checked in both the UM and
  the PEM where both speak; disagreements become receipt rows (the ledger
  records two genuine documentation findings, including a transposed table
  in the PEM).
- **Receipts**: whenever the architecture says "undefined" or
  "implementation-dependent", the core picks one deterministic behavior and
  logs it. A receipt is a commitment — the test mass pins it, and a future
  silicon capture can grade it.
- **Verification sweeps**: before a subsystem is implemented, the claims it
  depends on are re-verified against the shelf PDFs (searchable text
  extraction), not from memory. Several draft bugs died this way before
  ever compiling.
- **Determinism gate**: MSVC and gcc builds must produce byte-identical
  results across the whole test mass. This is what allows the generated
  test suite to be published honestly.
- **Provenance policy for SST-PPC**: the generated single-instruction suite
  is *reference-implementation derived*. Its authority comes from the
  known-answer tests + compiler oracles + determinism pyramid that validate
  the core — the README says exactly this, and nothing ships for an
  instruction family until that family is proven.
