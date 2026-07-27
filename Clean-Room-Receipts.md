# Clean-Room Receipts

The provenance ledger. Each row is a load-bearing fact: where it came from
(tier per the [[Clean-Room Methodology]] source ladder), how it was
verified, and where the behavior lives. **Receipt** rows are deterministic
choices for architecturally-undefined behavior; **finding** rows are
documentation defects discovered during verification.

## Verified architecture facts (tier 2 unless noted)

| Fact | Source | Verified |
|---|---|---|
| Reservation granule is 32 bytes; `stwcx.` clears the reservation regardless of address match | UM | Text sweep; exploited deliberately by the OS's reservation-kill idiom (tier 4: xnu) |
| `fsqrt`, `fsqrts`, `tlbia` are the 7400's only unimplemented opcodes → illegal-instruction program exception | UM | Text sweep; pinned by KATs |
| FP-assist exception 0x00E00 is not implemented — denormals are handled in hardware | UM §4.6.12 | Verbatim quote |
| Time base ticks at bus clock ÷ 4; DEC requests its interrupt on the MSB's 0→1 transition, by any means including `mtspr` | UM | Text sweep; kernel proofs |
| MSR[VEC] is bit 6 | UM Table 2-1 | Verbatim |
| True little-endian mode is supported; EA munging is byte ^0b111, half ^0b110, word ^0b100, and instruction fetches munge like word data | PEM Table 3-2, §3.1.4.4 | Text sweep |
| Multiple/string accesses in LE mode raise alignment | UM 4.6.6 | Listed cause |
| Alignment-exception causes: FP load/store or `lmw`/`stmw`/`lwarx`/`stwcx.` not word-aligned; `dcbz` to write-through/cache-inhibited **or with the data cache disabled**; `eciwx`/`ecowx` misaligned; multiples/strings in LE | UM 4.6.6, Table 5-4 | Verbatim list |
| Alignment DSISR opcode image: [15-16]=insn[29-30] (X-form), [17]=insn[25]/[5], [18-21]=insn[21-24]/[1-4], [22-26]=insn[6-10], [27-31]=insn[11-15] | PEM Table 6-14 | Formula reproduces Table 6-15's dcbz/stwcx./lswi/lmw rows exactly |
| Direct-store (T=1) on the 7400: data access → DSI DSISR[5]; **instruction fetch → ISI SRR1[3]** (not the page-fault bit) | UM Table 5-3 | Table read; fixed a draft that used SRR1[1] |
| Instruction fetch from guarded memory (BAT G or PTE G, IR=1) → ISI SRR1[3] | UM Table 5-3 | Table read; the draft had missed the condition entirely |
| R/C update model: protection violation may set R, never C; the 7400's table-search reload sets R before the protection check; C only on a performed store | PEM Table 7-17 + UM §5.2 | Table + "MMU prevents the changed bit from being updated erroneously" |
| A `stwcx.` without a reservation still takes the protection-violation DSI | PEM §7.6.3 intro | Verbatim |
| FPSCR layout, FPRF class codes, FX-on-0→1 rule, FEX/VX as non-sticky derived ORs, mtfsf/mtfsfi exempt from implicit FX, FEX/VX never explicitly writable | PEM Table 3-9/3-10 | Text sweep |
| Tininess detected before rounding, overflow after; enabled overflow/underflow scale exponents by 1536 (double) / 192 (single) | PEM §3.3.5-3.3.6 | Flowcharts + tables |
| NaN precedence frA → frB → frC; `frsp` truncates a NaN payload to single width; generated QNaN is `0x7FF8_0000_0000_0000` | PEM §3.3.4 | Verbatim |
| Store-float-single is a truncating conversion (no rounding), denormalizing across exponents 874-896 | PEM Appendix D.7 | Model transcribed |
| `fctiw` invalid results: NaN and large-negative → `0x8000_0000`, large-positive → `0x7FFF_FFFF`; FR/FI cleared on invalid | PEM Appendix D.4 | Model transcribed |
| The FP-enabled program exception fires when FPSCR[FEX] ∧ MSR[FE0|FE1]; the 7400 treats every enabled mode as precise | PEM ch. 6 + UM 4.6.7 | Verbatim |
| VSCR[SAT] is set only when clamping changes a value — results merely *equal* to the saturation bound do not set it | AltiVec PEM §4.2.1.1 | Verbatim, with the borderline examples |
| VSCR[NJ]=1 flushes denormal **inputs and results** to signed zero | AltiVec PEM §3.2.1.2 | Verbatim |
| All NaNs convert to zero in `vctuxs`/`vctsxs` | AltiVec PEM §3.2.5.4 | Verbatim |
| Vector compares set CR6[0]=all-true, CR6[2]=all-false in record forms | AltiVec PEM | Bit table |
| `eciwx`/`ecowx` with EAR[E]=0 → DSI DSISR[11] | UM Table 5-4 | Table read |
| DABR compare is double-word granular under the BAMR mask (`DABR_CMP[0-28] = DABR[0-28] AND BAMR[0-28]`), with DABR[29] matching MSR[DR] | UM | Formula verbatim |
| Undefined-SPR access from user state: privileged exception if the SPR number's bit 4 (`n & 0x10`) is set, illegal otherwise; TB reads via `mfspr` 268/269 are user-legal, `mtspr` to them is not defined | PEM §6.4.7 | Text sweep; pinned by the SPR access-matrix test |
| HID0: DOZE/NAP/SLEEP bits 8-10 operate with MSR[POW]; TB remains active in doze and nap | UM Table | Text sweep; nap kernel proof |

## Documentation findings

| Finding | Detail |
|---|---|
| PEM Table 3-12 column transposition | The invalid-operation actions table prints FPRF "Set for QNaN" under VE=1 and "Unchanged" under VE=0 — backwards. The `fadd` instruction page states the rule unambiguously ("FPRF is set to the class and sign of the result, except for invalid operation exceptions when FPSCR[VE] = 1"); the instruction page wins. |
| Vector 0x1700 self-contradiction | The UM lists the thermal-management vector inconsistently between chapters; the emulator wires the vector but nothing raises it organically (no junction-temperature model). |
| Official LLVM Windows installer ships no PowerPC backend | Toolchain finding: the trimmed official build cannot target ppc32; the MSYS2 clang/LLVM packages can. |
| GNU `-mcpu=7400` implies `-maltivec` | Toolchain finding: with gcc 12+ auto-vectorization at `-O2`, scalar corpus programs silently gained AltiVec instructions; scalar test builds must pass `-mno-altivec` explicitly. |
| RAM "logs" must be checked against source media | Forensics finding: text that looks like a live runtime log in guest RAM can be pressed content — an Apple restore disc carries its mastering tool's heap remnants (timestamps included) in a driver partition's tail padding, and cached reads of those sectors mimic a log perfectly. Grep the media for the identical bytes before treating RAM text as runtime state. |

## Arc 2 — machine receipts (Sawtooth)

| Finding | Detail | How verified |
|---|---|---|
| The Mac OS CD driver whitelists drive mechanisms | The on-disc ATAPI driver string-compares the ATAPI IDENTIFY model against a fixed table: `CD-ROM CR-175`, `CD-ROM FFREDDIE`, `CD-211E`, `CD-48E`, `CD-46E`, `CD-44E`. The machine presents the Sawtooth's stock mechanism — `MATSHITA CD-ROM CR-175` — on both IDENTIFY and INQUIRY. | Table bytes read from the driver partition of Apple install media |
| An unpopulated ATA channel reads all-ones | With no device driving the bus the pulled-up data lines return `0xFF` in every register; status `0xFF` is exactly how channel drivers conclude "absent". Serving zeros instead reads as a present-but-never-ready device and wedges the OS channel drivers in an eternal poll-and-back-off cycle. | Kernel driver backchain traces against both empty channels; electrical convention |
| The boot's drive wait is a 1500-tick timed window | The ROM 68K boot path spins `MOVEQ #15 / ADD.L Ticks / CMP.L Ticks / BCC` — a quarter-second poll — inside a `#25 × 60`-tick (25-second) patience window, calling the 68K ATA Manager (`_Control` on globals at `[ExpandMem+$224]`) each pass while it waits for a usable boot device. | 68K disassembly at the profiled hot loop; MacsBug symbols in the ROM image |

| Receipt | Choice | Why |
|---|---|---|
| `divw`/`divwu` overflow and divide-by-zero | rD ← 0 | Architecture: undefined result |
| Disabled-overflow FR bit | FR=1 when the default result is infinity, 0 when it is the format's max | PEM: FR undefined for this case |
| `fctiw`/`mffs` upper result word | `0xFFF80000` | Architecture: undefined; matches the classic implementations' convention |
| `fnmadd`/`fnmsub` NaN results | Not negated | PEM's negate rule and NaN-propagation rule conflict; silicon convention keeps the propagated NaN |
| `fres`/`frsqrte`/`vrefp`/`vrsqrtefp` | Correctly-rounded compositions (divide / root-then-divide), FR/FI cleared | Well inside the 1/256, 1/32, 1/4096 architectural bounds; **not** the silicon lookup tables — a hardware capture would grade these |
| `vlogefp`/`vexptefp` | Exponent handled exactly; fixed cubic polynomial on the mantissa | Deterministic, inside the architectural error bounds; not the silicon tables |
| Store-float-single below exponent 874 | Signed zero | PEM: WORD undefined; this is the model's own denormalize loop run to its fixed point |
| LE-mode misaligned scalar accesses | Alignment exception, always | PEM permits but does not require; munging is undefined for misaligned EAs and the classic parts fault |
| `vsl`/`vsr` shift count | Taken from byte 15's low bits | Architecture requires all bytes agree, else boundedly undefined |
| Vector element loads (`lvebx`/`lvehx`/`lvewx`) | Untouched bytes read as zero | Architecture: undefined |
| `dcbz` cache-disabled check | Before translation | Order unspecified; keeps the fault deterministic |
| DABR watchpoint check | Before translation, on the pre-munge EA | Hardware compares in parallel; a fixed order is required for determinism |
| `eciwx`/`ecowx` with EAR[E]=1 | Behave as normal translated accesses | No external-control device exists at core level; the system bus is the device |
| `stwcx.` that translates but does not store | R and C may both be set by the walk | PEM Table 7-17 row 8 permits it ("Maybe") |
| Reservation address | Physical, 32-byte granule | The bus-snooped reservation is physical on real parts |
| L2CR invalidate | Completes instantly; L2IP always reads 0 | No L2 cache contents exist to invalidate |
| `mtspr` to PVR | No-op | PVR is read-only; the write is silently discarded |
| NI-mode flush | Flags keep their IEEE-path values; only the delivered result is flushed | UM describes the result substitution only |
| Partial completion of `lmw`/`lswi` on a mid-sequence fault | Earlier registers/bytes retain their new values; the instruction restarts cleanly | Architecture permits partial completion; sequential order is restart-safe |
