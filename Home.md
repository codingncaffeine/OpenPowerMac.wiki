# OpenPowerMac

A from-scratch, clean-room emulator of the Power Macintosh G4, built outward
from the CPU: a complete Motorola/Freescale **MPC7400 (PowerPC G4)** core with
user and supervisor state, FPU, AltiVec, and the hashed-page-table MMU —
implemented from the primary manuals and proven by a layered test pyramid
before any machine hardware exists around it.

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

## The arc ladder

1. **Arc 1 — CPU core** (done): the MPC7400, standalone, test-proven.
2. **Arc 2 — the machine**: first a beige-G3 ("Gossamer") system with a G4 in
   its ZIF socket — an authentic upgrade configuration that boots classic
   Mac OS with no Open Firmware dependency — then the Power Mac G4
   "Sawtooth" proper.
3. **Arc 3 — 3D acceleration**: period ATI GPU emulation or a RAVE/OpenGL
   forwarding path onto Vulkan. The reason this project exists.
4. **Arc 4 — JIT**: once the machine shows where the cycles go.

## Pages

- [[Architecture]] — how the core is put together
- [[MPC7400 Core]] — the CPU model itself
- [[Clean-Room Methodology]] — sources, tiers, and rules
- [[Clean-Room Receipts]] — the provenance ledger
- [[Testing and Verification]] — the pyramid and the numbers
