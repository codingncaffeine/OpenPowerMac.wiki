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

## What moves the mouse pointer

Worth its own section, because the answer is a device the pointer appears to
have nothing to do with. Mac OS 9 moves the cursor along one path only:

```
USB report -> HID class driver -> the compatibility shim
   -> CursorDeviceMove ($AADB selector 0, ffc082f0 -> ffc0832c -> ffc0858e)
        ...which ONLY accumulates, into the CursorDevice at +112..+124,
           sets the flag at +132, and returns noErr
   -> CrsrTask (ffc089d2, the $08EE JCrsrTask vector)
        ...the ONLY code that drains those accumulators into
           CursorData.whereX/whereY, ending at `add.l d0,8(a4)`
   -> reached ONLY from the slot-VBL dispatcher, 68K ffc0bcc0 through $0D28
      or native ffd94798, and only for the queue $0D10 names as the PRIMARY
      display
   -> which runs on the DISPLAY CARD'S VERTICAL-BLANK INTERRUPT
```

So a display whose vertical blank is a status bit rather than an interrupt
yields a machine where every USB report is delivered, parsed, and accumulated
correctly — and the pointer never moves one pixel. The deltas pile up in the
device structure with nothing to drain them: the accumulators were found
holding `0x003c0000`, Fixed(60), which was exactly the injected delta, beside a
second cursor device whose accumulators were all zero.

Two consequences worth carrying forward. **The obvious witness is the wrong
one:** `CursorDeviceMove` never touches `CursorData`, so a watchpoint on the
cursor position cannot see it being called, and a null there says nothing about
whether it ran. And **the low-memory globals are not the witness either** —
under the Cursor Device Manager, `Mouse` and `RawMouse` are dead (Apple
Technote HW01 says so outright, and driving them 200 steps across the screen
moves nothing). The only valid witnesses are `CursorData.whereX/whereY` and the
card's own cursor position registers.

## What it takes to boot an installed disk

Mac OS 9 installs onto a disk the emulator creates and boots from it. Getting
there turned up four defects, and three were the same defect exposed one layer
at a time — each fix revealing the next. They are worth recording because none
of them look like storage bugs.

**A clock that stops is a machine that stops.** Once the host clock is the sole
owner of the guest timebase, any code path that declines to advance it becomes a
deadlock rather than a skipped update. The guest writes the timebase itself
(`mtspr` to SPR 284/285), which put it ahead of the pacer's target permanently.
The symptom was a 64-bit `mftb` delay loop that could never expire, with
interrupts disabled, so the whole machine went with it. **Before removing a
source of truth, enumerate everything else that writes it.**

**Claiming an address is not implementing it.** DBDMA channels 0–7 — SCSI,
floppy, ethernet, and both SCC ports' transmit/receive pairs — were answered by
mac-io's generic register store rather than by the DMA engine. A serial driver
set the FLUSH bit and waited for hardware to clear it; a register store never
clears anything. Because mac-io *claims* its whole BAR, the traffic never
appeared in the unclaimed-access log, which is exactly where one would look.

**A flush has to flush.** Clearing the FLUSH bit alone leaves a channel parked
mid-descriptor for ever. The descriptor in progress has to end, with the
residual it did not transfer, or a driver is told its transfer is still coming
when nothing is ever going to arrive.

**And the guest has to be able to see it.** A descriptor status written without
snooping the line first lands in memory underneath a live, stale cache line.
The diagnostic read RAM and reported the descriptor complete; the driver read
through the data cache and saw nothing. *Two readers of one address disagreeing
is a coherency bug and nothing else* — and that disagreement is what named it.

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
