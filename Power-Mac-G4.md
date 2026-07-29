# Power Mac G4

Arc 2's machine: a **Power Macintosh G4 AGP ("Sawtooth", PowerMac3,1)**. It runs
Apple's own Boot ROM image — the firmware is not reimplemented — so every
device below has to satisfy the real Open Firmware and the real Mac OS ROM
rather than a model of them. That constraint is the whole method: when a
device is wrong, the firmware says so, and the fix is whatever makes the real
code proceed.

## Buses

Uni-North provides three PCI domains. Each has a configuration address latch
and a data window, and answers both type-0 (one-hot IDSEL) and type-1
(bus/devfn) configuration cycles.

| Domain | Bridge | Carries |
|---|---|---|
| `/pci@f0000000` | 0 | AGP — the Rage 128 Pro at device 16, Uni-North itself at 11 |
| `/pci@f2000000` | 1 | a PCI-to-PCI bridge at device 13 |
| `/pci@f4000000` | 2 | the remaining slots |

**The built-in devices are not on the f2 bus itself — they are on the
secondary bus of the bridge at device 13**, as `pci-bridge@d/{mac-io@7,
usb@8, usb@9, firewire@a, ethernet@b}`. This is not a detail: the firmware
tests for that bridge explicitly, and everything downstream depends on the
answer. See the receipt in [[Clean-Room Receipts]].

## Devices

| Device | State |
|---|---|
| **KeyLargo (mac-io)** | FCRs, GPIO block, the interrupt controller, VIA/PMU, SCC, and the sound cell's register face |
| **OpenPIC** | the interrupt controller mac-io publishes; sources wired per device |
| **ATA / ATAPI** | both channels, PIO and DMA, driving a hard disk and a CD mechanism; DBDMA engines with descriptor lists and bus-snooped transfers |
| **DBDMA** | the descriptor-based DMA engine mac-io's channels hang off |
| **ATI Rage 128 Pro** | driven by the card's own FCode expansion ROM; PLL, RAMDAC, CRTC, both memory apertures, DDC/EDID over bit-banged GPIO |
| **USB (OHCI ×2)** | full operational register set, ED/TD list walking, done-queue writeback, a two-port root hub, and boot-protocol HID devices — a keyboard on `usb@8` and a mouse on `usb@9` |
| **PMU** | the power controller: RTC, ADB-era commands, reset and power management |
| **Uni-North / memory controller** | RAM sizing over SPD, bank decode, the boot flash including its erase/program protocol |

## The boot path

1. The Boot ROM initialises Uni-North and KeyLargo, sizes RAM by reading SPD
   over I²C, and probes for the PCI-to-PCI bridge.
2. Open Firmware builds the device tree, runs the display card's FCode — which
   performs a complete modeset of its own — and probes the buses its tables
   name.
3. It opens the boot device, reads the Mac OS ROM image off the volume in
   32-sector DMA bursts, and transfers control.
4. Trampoline → NanoKernel → the 68K Toolbox, with the 60 Hz tick chain
   delivering.
5. Mac OS installs its drivers, binds the display NDRV, sets 640×480×32, and
   paints the screen; the USB Expert enumerates the HID devices.

## Instrumentation

The machine's command-line front end (`tools/g4run`) carries the tooling used
to bring it up, because the difficult problems here are not *"what does the
code do"* but *"what does the firmware believe"*:

- **A firmware decompiler.** Apple's Open Firmware is subroutine-threaded
  PowerPC, so it can be read like source. `--of-find`, `--of-see`,
  `--of-callers` and `--of-refs` build a name table of the ~11,000 named words
  in the ROM and decompile any of them, at any point in any run. Several walls
  were solved by simply reading what the firmware does.
- **Physical watchpoints** that also record the link register, which names the
  Forth word that performed a store rather than the shared primitive.
- **Device-level logs** for every cell — ATA command and register traffic with
  access widths, DBDMA descriptor lists, OHCI list walks including the SETUP
  packets, CRTC mode changes by name, and a framebuffer paint probe.
- **Snapshot / restore** with a determinism check that restores over a mutated
  machine, so an experiment costs seconds instead of minutes.

## A standing rule

An instrument that reads the wrong memory is worse than one that reads none —
a plausible wrong number gets quoted later as a measurement. Several days of
this project were lost to exactly that, so instruments here are expected to
say *why* they might be silent, and a null result is not accepted without a
positive control that proves the instrument would have fired.
