# OpenPowerMac

A from-scratch emulator of the Power Macintosh G4, built outward
from the CPU: a complete Motorola/Freescale **MPC7400 (PowerPC G4)** core with
user and supervisor state, FPU, AltiVec, and the hashed-page-table MMU —
implemented from the primary manuals and proven by a layered test pyramid
before any machine hardware existed around it.

**Mac OS 9 installs onto a disk this emulator creates, runs from it, and plays
the era's 3D games.** Apple's own Boot ROM runs to the Open Firmware prompt,
auto-boots over ATA with DMA, and hands control to Mac OS, which binds its own
drivers to the Rage 128 Pro: the display, the 2D engine and the 3D engine. It
enumerates a USB keyboard and mouse, tracks the pointer, and plays sound
through the AWACS codec. The guest's clock is paced from the host, so a guest
second is a real second whatever speed the emulator runs at.

The whole storage path works inside the app: create a blank disk, initialize it
with Drive Setup from the installation CD, run the installer, restart, and the
Mac starts from its own disk. Files and folders dropped on the window appear in
the Mac with no restart.

Packages for Linux (a `.deb`, tarballs for glibc and musl, and an AUR package)
are on the [releases page](https://github.com/codingncaffeine/OpenPowerMac/releases):
see [[Installing and Running]].

## Status

**Arc 1 — the MPC7400 core: complete.** Every instruction in the 347-row ISA
table either executes (344) or proves its exact illegal-instruction behavior
(the three opcodes the 7400 leaves unimplemented: `fsqrt`, `fsqrts`,
`tlbia`). The instruction ledger, decode census, and cross-compiler
determinism gates are all closed — see [[Testing and Verification]].

| Layer | Proof |
|---|---|
| Integer, branch, CR, load/store | 240 known-answer tests, differential oracle vs. two independent compilers |
| Exceptions & supervisor model | Bare-metal kernel proof: vectors, `sc`, traps, alignment, decrementer preemption |
| MMU (BATs + hashed page table) | Demand-paging kernel proof: real-mode DSI handler builds PTEs, R/C audited |
| FPU (deterministic softfloat) | 79 FP vectors incl. fused-multiply-add single-rounding; FP oracle programs bit-identical to host |
| AltiVec (all 162 instructions) | Vector KATs incl. saturation/CR6/NJ; mixed int+FP+vector oracle |
| Chip layer | Nap-with-TB kernel proof, breakpoint/perfmon/SPR-matrix tests, true little-endian mode |
| Regression mass | SST-PPC: 330 single-instruction chapters, byte-identical from MSVC and gcc builds |

**Arc 2 — the machine: runs Mac OS 9.** See [[Power Mac G4]] for the subsystems
and what each is proven to do.

| Milestone | State |
|---|---|
| Open Firmware to the prompt; auto-boot from CD or disk (ATA + DBDMA) | done |
| Mac OS 9 installs from CD onto a disk made in the app, and runs from it | done |
| Restart and Shut Down from the guest | done |
| Display: the OS's own driver; the desktop at 1024×768 in up to millions of colors | done |
| Input: USB keyboard and mouse, captured from the host | done |
| Time base paced off real time | done: 1.00× real, 60 guest ticks per host second |
| Sound through AWACS/Screamer | done |
| CDs inserted and ejected while the Mac runs | done |
| Drop Box and shared folder | done |
| Sleep | not modeled |
| Mac OS X | does not start yet |

**Arc 3 — the graphics card: 2D and 3D acceleration.** Register-level emulation
of the Rage 128 Pro, so the guest's own drivers do the translation. The 3D
engine is drawn by the host's processor on several threads. See
[[Rage 128 Pro]].

**Arc 4 — speed: a translator to x86-64**, proved identical to the interpreter
by whole-machine fingerprints. See [[Speed]].

The machine layer is not held to Arc 1's standard: it is verified by
measurement against real firmware and system behavior rather than by an
exhaustive vector suite. Every load-bearing hardware fact it relies on is
recorded in [[Clean-Room Receipts]].

## What is next

- The 16-bit 3D path on several threads (see [[Speed]]).
- Mac OS X.
- A beige-G3 "Gossamer" system with a G4 in its ZIF socket exists as a second
  target and is parked.

## Pages

- [[Installing and Running]] — what you need, the first start, file exchange, known limits
- [[Building]] — from source on Linux (glibc and musl) and Windows; the release packages and their checks
- [[Architecture]] — how the core is put together
- [[MPC7400 Core]] — the CPU model itself
- [[Power Mac G4]] — the machine: buses, devices, and the boot path
- [[Rage 128 Pro]] — the graphics card: display, 2D, 3D
- [[Speed]] — the translator, and where the time goes
- [[Clean-Room Methodology]] — sources, tiers, and rules
- [[Clean-Room Receipts]] — the provenance ledger
- [[Testing and Verification]] — the pyramid and the numbers
