# Speed

Everything here keeps one rule: a faster machine is the **same** machine. Each change is
proved identical to the one before by whole-machine fingerprints (see
[[Testing and Verification]]), not judged by whether a game still looks right.

## The translator

PowerPC code is translated to x86-64 as it runs (`core/src/jit.cpp`).

- **Blocks.** One block is compiled per entry point, running to the first unconditional
  branch, so later instructions reuse what earlier ones established: which page the last
  access touched, whether a register holds a single-precision value, whether floating point
  is enabled.
- **In line.** Integer instructions, condition-register updates, loads and stores, and
  single-precision arithmetic and compares are emitted in line. Everything else calls the
  same handler the interpreter uses, so nothing is implemented twice.
- **Memory.** Once Mac OS runs with the caches in their normal mode, a load or store finds
  its page with one compare and goes straight to memory. The full cache model stays in the
  path for the firmware's own cache tests, and as a switch (`--exact-caches`).
- **Hops.** Blocks jump directly to each other; the instruction count and the batch budget
  ride in host registers and are settled only when something can read them.
- **Validity.** A block belongs to the bytes it was compiled from. Stores, cache
  instructions and flushes drop the fetched line, and the block re-checks after anything
  that can write memory, so code that modifies itself leaves the block exactly where the
  interpreter would have. The ROM's own 68K emulator depends on that.

The interpreter is always available (`--no-jit`) and is the reference the translator is
proved against: identical fingerprints at every checkpoint in three game scenes and a cold
boot, in both memory modes, with planted faults as the control that the comparison can see
one.

## The graphics card

The card's drawing was reworked for speed with every reference recording identical to the
byte, and in 32-bit modes it is spread over the host's cores: see [[Rage 128 Pro]].

## Time

The guest's clock is paced from the host: a guest second is a real second and the 60 Hz tick
chain runs at 60 Hz whatever speed the emulator itself reaches. When the Mac is idle the
emulator sleeps with it.

## Where it stands

Measured through the app on a 16-core desktop, in the three games used for measurement:

| Scene | Frames a second |
|---|---|
| A full-screen flyby at 1024×768 in millions of colors | about 44 |
| A level at 640×480 in thousands of colors | about 57 |
| An earlier game's level at 640×480 | about 165 screen updates |

In all three the limit is now the card's drawing, not the processor. The two 16-bit games
draw on one thread because of the dither's carried error; spreading that path over several
threads, with identical pictures, is the next step for speed.
