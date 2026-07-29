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
| ~~An unpopulated ATA channel reads all-ones~~ | **Superseded by the row below.** The original entry was right that absence must not read as zero, and wrong about the value. | Corrected by measurement |
| An absent ATA device reads **`0x7F`**, not `0xFF` | The board pulls **DD7 down** while the other data lines float up, and DD7 is the status register's **BSY** bit. An unpopulated channel — or device 1 with no slave — therefore reads `0x7F`: **BSY already clear**, which is how a driver concludes "absent" at once. `0xFF` leaves BSY stuck set, so every probe of an empty slot burns a full timeout; the firmware was observed polling an absent slave 120× running. Serving zeros is worse still — status `0x00` is a device that is present and never becomes ready. | Firmware poll counts against both channels before and after; cross-checked against an independent emulator's null-device model, which returns the same value |
| A non-packet ATA device must assert **DSC** (`0x10`) with DRDY | Drivers wait on seek-complete during detection, so a drive reporting DRDY without DSC is never finished being detected. | Driver stall traced to the status compare |
| The mac-io ATA data register is **byte-reversed** on the 60x side | The Mac driver reads it with a byte-swapping load, so the buffer it assembles is the little-endian image. Storing IDENTIFY big-endian delivered every field reversed — geometry 16383/16/63 arrived as `ff3f/1000/3f00` — and the driver divided by a zero geometry field and sad-Macced. | IDENTIFY read back through the guest's own load path; the unit test now models the transport's swap, so it asserts what the *guest* sees |
| KeyLargo's ATA cell has a 32-bit interrupt register at **`+0x300`** | Bit 31 is the DMA interrupt, **latched**, cleared by writing a 1 back; **bit 30 is a level image of the drive's INTRQ line**. It exists only on KeyLargo and later. Open Firmware polls it in a tight loop and waits ~386 M instructions before giving up and restarting its entire init sequence. The region is little-endian on the 60x side, so the flags land in the low byte of a big-endian-composed read. | Two independent sources document the bit; confirmed here by the firmware's poll loop finally terminating |
| The ATA cell's timing registers at `+0x200` are **cell** registers, not drive registers | They sit in mac-io, off the drive's data bus, so drive-select and the absent-device rule must not apply to them — routing them through the drive model made the firmware's read-modify-write read back zero. | Register trace with access widths |
| The 60x bus is **snooped**, so every DMA master must snoop | Modified cache lines are pushed so a bus master reads current data, and a master write kills the processor's copy. Open Firmware builds its DBDMA descriptor list with ordinary cached stores and arms the channel without a single `dcbf`, because on real hardware it does not have to. Reaching into the RAM array directly models a machine with no coherency at all: the **first** DMA of every boot fetched power-on junk as its descriptor. | The first descriptor of a cold boot read back as the fill pattern; later cycles read correctly only because the line had been evicted, which is why it looked intermittent |
| A device that completes **instantly** inverts driver ordering | The firmware issues a command, reads status (clearing INTRQ), and only *then* arms the interrupt it means to wait on. A model that finishes inside the store has delivered and cleared its completion before the driver looks, and the driver waits forever. The same shape recurred in USB, where a root-hub port reset completing inside the store had its completion wiped by the driver's next status clear. | Two independent walls, ATA and USB, both closed by deferring completion |
| `pci-probe-request` is the **only** gate on PCI probing, and is built from the firmware's own name tables | A device is probed if and only if `(1 << dev) & pci-probe-request & ~pci-probe-history`, and the request word equals the union of that bus's `slot-names` and `built-in-names` bit masks. Nothing the machine reports influences it. | Decompiled out of the ROM, then confirmed by a whole-boot physical watchpoint — three stores, all as predicted, with another bus as the positive control |
| A Power Mac G4 AGP carries its built-in devices on a **PCI-to-PCI bridge** | The bridge is at `/pci@f2000000` device 13, with `mac-io@7`, `usb@8`, `usb@9`, `firewire@a`, `ethernet@b` on its **secondary** bus. The Boot ROM reads configuration register `0x08` of device 13, compares the class against `0x00060400`, and stores the answer where Open Firmware reads it back as `mlb-bridge?`; absent the bridge it skips the single call that creates that bus, and nothing there is enumerated. Moving USB there without also moving mac-io fails loudly: the Mac OS ROM's FCode looks a unit's interrupt up in the bridge's `interrupt-map`, which the ROM builds for devices 7–11, and reports `unit-interrupt-specifier not found in map`. | Boot-payload disassembly; confirmed by the firmware then programming the bridge and issuing type-1 configuration cycles to exactly devices 2,3,4,7,8,9,10,11 |
| The Rage 128's BAR0 is **64 MB** — the upper half is the same VRAM through a **big-endian alias** | A Mac display driver paints through the second aperture (the card's FCode publishes `address` as BAR0 + `0x02000000` + the CRTC offset) and learns where it is from `CONFIG_APER_1_BASE` (`+0x104`). Answering zero there is not a blank screen but a dead machine: the driver fills 640×480×32 from `0x00008000`, 1.2 MB over low memory, wiping ExpandMem and bus-erroring the next dereference. | The fill loop's own registers at a breakpoint — base, width, height, depth and pattern read directly |
| A Mac 32-bpp framebuffer pixel is big-endian **xRGB** | Byte 0 is the unused lane, then R, G, B. Reading bytes 0,1,2 as B,G,R puts the unused lane into blue and shifts the other two, so a 50% grey desktop renders olive. | The whole screen came out yellow, which uniquely determines the layout |
| OHCI: any root-hub change bit must raise **RHSC** in `HcInterruptStatus` | A host polling `HcInterruptStatus` after a port reset is waiting for exactly this bit; without it the firmware read that register 43,530 times in one boot and never proceeded. | Poll census before and after |
| OHCI: `HccaDoneHead` is at HCCA **`+0x84`** | `+0x80` is `HccaFrameNumber`. Writing the done queue there means the driver never receives a list of finished descriptors, cannot reclaim them, and stops servicing the endpoint after a single transfer. The handoff is also once per acknowledgement, not once per frame: while `WritebackDoneHead` is set the driver has not read the list, so the controller accumulates internally rather than overwriting. | Interrupt reports delivered went 1 → 291 across an otherwise identical run |
| USB: the status stage of a control transfer with **no data stage** is an IN of zero length | `SET_ADDRESS` is exactly that shape, so a device committing its new address only on an OUT acknowledges enumeration's first request and then ignores it. | The enumeration sequence captured packet by packet |
| A HID mouse **accumulates** motion between polls | The host polls at its own cadence; motion arriving while it is busy must sum into one larger delta rather than a backlog of small ones, and travel beyond a signed byte carries to the following poll rather than saturating. | Class behaviour, applied after a per-movement queue produced a backlog the host never drained |
| A PowerMac3,1 has **no ADB** | It is USB-only. `adb-init`, `adb-send-reset`, `adb-auto-poll-on` and `adb-poll` are never entered, and the PMU command census contains no ADB traffic at all. The CUDA/ADB path belongs to the Old World machines. | Firmware word-entry census plus a whole-boot PMU command census |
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
