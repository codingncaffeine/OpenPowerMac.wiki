# MPC7400 Core

The emulated CPU is the Motorola/Freescale MPC7400 — the original PowerPC G4
(PVR `0x000C`), 32-bit, big-endian with a true little-endian mode, AltiVec,
and the classic 32-bit PowerPC MMU. Everything below is implemented from the
MPC7400 User's Manual and the 32-bit Programming Environments Manual; the
choices the documents leave open are in [[Clean-Room Receipts]].

## Architected state

Full user and supervisor state: 32 GPRs, 32 FPRs (raw IEEE-754 double bit
patterns), 32 vector registers (big-endian element order), CR/XER/LR/CTR,
FPSCR, VSCR/VRSAVE, MSR, SRR0/SRR1, SPRGs, DAR/DSISR, SDR1, 16 segment
registers, 4+4 instruction/data BAT pairs, HID0/HID1, MSSCR0/1, L2CR, ICTC,
THRM1-3, IABR/DABR/BAMR, performance monitor (MMCR0/1, PMC1-4, SIAR/SDAR),
EAR, PIR, PVR, time base and decrementer. Reset values follow UM Table 2-18
and are pinned by a conformance unit test.

## Exceptions

The full OEA model: SRR1 composes machine status with exception-specific
bits, the MSR transition clears the working bits while preserving ME/IP/ILE
(LE loads from ILE), and vectors dispatch to `0x00000`/`0xFFF00` bases by
MSR[IP]. Asynchronous interrupts (system management, external, decrementer,
performance monitor) are EE-gated at instruction boundaries with the UM's
priority order. Program exceptions distinguish illegal, privileged, trap,
and FP-enabled causes; the alignment exception fills the DSISR opcode-image
fields per PEM Table 6-14.

## MMU

Real mode, block address translation (four instruction + four data BAT
pairs, block sizes to 256 MB), and the segment/hashed-page-table path with
primary and secondary hashing, API compare, and R/C bits written back to
memory during the walk. Fault status matches the manuals bit-for-bit:
DSI DSISR miss/protection/direct-store/write bits, ISI SRR1 with
direct-store, no-execute, and guarded-fetch conditions sharing bit 3. No TLB
contents are modeled — every access walks the table, which is strictly more
coherent than real TLBs, so `tlbie`/`tlbsync` are architectural no-ops. The
DABR data watchpoint compares double-word addresses under the BAMR mask; the
IABR fires before execution.

## FPU — deterministic softfloat

Floating point is computed by a from-scratch, integer-only softfloat that
implements the PEM's execution models literally: the guard/round/sticky
accumulator of Appendix D.1, the 106-bit fused multiply-add of D.2 (so
`fmadds` rounds exactly once, with no double-rounding workarounds), the
integer-conversion model of D.4, and the truncating load/store-single
conversions of D.6/D.7. Tininess is detected before rounding and overflow
after; enabled overflow/underflow scale exponents by 192/1536. Because no
host floating point or floating-point environment is involved anywhere,
results are bit-identical on every compiler by construction.

The FPSCR state machine is complete: sticky exception bits with FX on any
0→1 transition, FR/FI rewritten per operation, FPRF classified against the
target precision (single results below 2⁻¹²⁶ classify as denormalized),
VX/FEX recomputed as derived ORs, enabled invalid/zero-divide suppressing
the register write, and FEX with MSR[FE0|FE1] raising the precise FP-enabled
program exception — the 7400 has no imprecise modes.

## AltiVec

All 162 vector instructions with big-endian element numbering. Integer
families implement modulo and saturating arithmetic with VSCR[SAT] set only
when clamping actually changes a value; compares write per-lane masks and
CR6 in their record forms. Vector float lanes reuse the softfloat at single
precision — always round-to-nearest, no FPSCR interaction, `vmaddfp`/
`vnmsubfp` genuinely fused — and VSCR[NJ] flushes denormal inputs and
results to signed zero. `lvsl`/`lvsr` produce the unaligned-access permute
vectors the era's `memcpy` implementations depend on.

## Chip layer

Nap/doze/sleep stop instruction execution while the time base keeps ticking,
waking into the handler of an enabled interrupt. `dcbz` raises alignment
when the cache is disabled or the target is write-through/cache-inhibited.
The performance monitor counts cycles or completed instructions per the
MMCR0 selects. L2CR completes its invalidate handshake instantly. True
little-endian mode munges effective addresses per access size, splits
doublewords into swapped word accesses, and faults misaligned and
multiple/string accesses — Mac OS never uses it, but the mandate is the
whole chip.
