# OpenPowerMac

A from-scratch emulator of the Power Macintosh G4, built outward
from the CPU: a complete Motorola/Freescale **MPC7400 (PowerPC G4)** core with
user and supervisor state, FPU, AltiVec, and the hashed-page-table MMU —
implemented from the primary manuals and proven by a layered test pyramid
before any machine hardware existed around it.

**Mac OS 9 installs onto a disk this emulator creates, and boots from it to the
desktop.** Apple's own Boot ROM runs to the Open Firmware prompt, auto-boots
over ATA with DMA, and hands control to Mac OS, which binds its own display
driver at 640×480×32, enumerates a USB keyboard and mouse, tracks the pointer,
and plays sound through the AWACS codec. The guest's clock is paced from the
host, so a guest second is a real second whatever speed the emulator runs at.

The whole storage path works inside the app: create a blank disk, initialise it
with Drive Setup from the installation CD, run the installer, eject the CD, and
boot the result. The desktop is reached and usable for a time; keeping it
stable indefinitely is the current work.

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

**Arc 2 — the machine: booting.** See [[Power Mac G4]] for the subsystems and
what each is proven to do.

| Milestone | State |
|---|---|
| Open Firmware to the prompt | done |
| Auto-boot from disk (ATA + DBDMA, bus-snooped) | done |
| Mac OS 9 starts and draws its own interface | done |
| Display: the OS binds its driver and sets 640×480×32 | done |
| Input: USB keyboard and mouse enumerate | done |
| Keyboard keys and mouse buttons reach the Toolbox | done |
| **Mouse pointer motion** — the cursor tracks, both axes, full screen | done |
| Time base paced off real time | done — 1.00× real at every sample, 60.1 guest ticks per host second |
| Sound — the startup chime and system audio, through AWACS/Screamer | done |
| Disks created in the app; Drive Setup initialises them | done |
| **Mac OS 9 installs from CD and boots from that disk to the desktop** | done |
| Desktop stability past the first minutes | in progress |
| JIT, higher resolutions, 3D | not started |

The machine layer is not held to Arc 1's standard yet: it is verified by
measurement against real firmware behaviour rather than by an exhaustive
vector suite. Every load-bearing hardware fact it relies on is recorded in
[[Clean-Room Receipts]].

## The arc ladder

1. **Arc 1 — CPU core** (done): the MPC7400, standalone, test-proven.
2. **Arc 2 — the machine** (in progress): the Power Mac G4 AGP "Sawtooth",
   booting Mac OS 9 from its own Boot ROM. A beige-G3 "Gossamer" system with a
   G4 in its ZIF socket — an authentic upgrade configuration — exists as a
   second target and is parked.
3. **Arc 3 — 3D acceleration**: register-level emulation of the period ATI
   part, so the guest's own driver does the translation, onto a Vulkan
   backend. The reason this project exists.
4. **Arc 4 — JIT**: once the machine shows where the cycles go.

## Pages

- [[Architecture]] — how the core is put together
- [[MPC7400 Core]] — the CPU model itself
- [[Power Mac G4]] — the machine: buses, devices, and the boot path
- [[Clean-Room Methodology]] — sources, tiers, and rules
- [[Clean-Room Receipts]] — the provenance ledger
- [[Testing and Verification]] — the pyramid and the numbers
