# Architecture

The project is built outward from the processor. The core is a CPU library
plus the tooling that proves it, and knows nothing of any machine: the memory
bus is an abstract interface. The Sawtooth board is a second library on top of
it ([[Power Mac G4]], [[Rage 128 Pro]]), and the apps load both through one C
interface. This page is about the core; [[Building]] has the whole tree.

## Layout

```
core/                the MPC7400 library (opmcore)
  include/opm/       types, bus interface, CPU state, ISA table declarations
  src/
    isa_table.cpp    ~347-row constexpr instruction table — single source of truth
    decode.cpp       decoder over every opcode space (primary, X19/X31/X63, A-form, VA/VX/VXR)
    disasm.cpp       disassembler (two syntax styles), driven by the same table
    cpu.cpp          fetch/decode/dispatch loop, async exceptions, breakpoints, perfmon
    exceptions.cpp   vectoring: SRR0/SRR1 composition, MSR transitions
    exec_int.cpp     integer/branch/CR/load-store executors + FP and vector loads/stores
    mmu.cpp          translation: real mode, BATs, hashed page table, LE munging, DABR
    softfp.cpp       deterministic integer-only softfloat (PEM Appendix D models)
    fpu.cpp          FPU executors + the FPSCR state machine
    altivec.cpp      all 162 vector executors + VSCR
    cache.cpp        the L1/L2 cache model, and the direct path once the caches run in their normal mode
    jit.cpp          the translator to x86-64 (see the Speed page)
machine/             the Sawtooth board (opmmachine): bridges, mac-io, ATA, USB, PMU, sound, the graphics card
capi/                the C interface the apps load (libopmcapi.so / opmcapi.dll)
gui/, shell/         the Linux app (Avalonia) and the Windows app (WPF)
tools/
  ppcrun/            CLI harness: ELF/flat loader, MMIO console rig, KAT and SST runners
  g4run/             the whole machine on the command line, with its instrumentation
  sstgen/            SST-PPC generator: deterministic single-instruction test suites
tests/
  unit/              doctest units (bit helpers, decode, MMU protection matrix, chip layer)
  kat/               known-answer test files (text format, one instruction per vector)
  oracle/            dual-target C corpus: guest ppc32be build vs. native host build
  super/             bare-metal supervisor kernels (assembly proofs)
```

## One table, three consumers

The ISA table is a `constexpr` array transcribed from the manuals: mnemonic,
opcode space, extended opcode, operand pattern, flags. The decoder, the
disassembler, and the executor dispatch all consume the same rows, so an
instruction cannot decode one way and print or execute another. Handlers bind
into a slot array parallel to the table at startup; the `--ledger` report
walks the same slots, which is what makes "every row implemented or
proven-illegal" a checkable claim rather than a hope.

## Execution model

`step()` is strictly boundary-ordered: nap check, pending EE-gated async
exceptions (SMI > external > decrementer > performance monitor), IABR
breakpoint, translated fetch, decode, gating (illegal / privileged /
FP-unavailable / vector-unavailable), execute, time-base tick, trace. The PC
is pre-incremented so handlers see the next instruction address and compute
the current one as `pc - 4`; exceptions raised mid-instruction leave
restart-safe state per the architecture's rules.

Memory accesses go through fault-aware virtual accessors (`readV`/`writeV`/
`fetch32`): little-endian munging, DABR watchpoints, and MMU translation
happen inside, and a translation fault raises the DSI/ISI itself and unwinds
the instruction without partial register damage (update forms leave rD/rA
untouched on a fault).

## Determinism as a design rule

Floating point never touches the host FPU: [[MPC7400 Core]] describes the
integer-only softfloat that implements the PEM's execution models directly.
Every random generator in the tooling is seeded; the same build inputs
produce byte-identical test suites from MSVC and gcc, and CI enforces it.
When the architecture leaves a result undefined, the core picks one behavior,
documents it in [[Clean-Room Receipts]], and the test mass pins it forever.
