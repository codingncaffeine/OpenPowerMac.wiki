# Rage 128 Pro

The machine's graphics card, modeled at register level: the guest's own software drives it.
Open Firmware runs the card's own FCode ROM to bring it up, and Mac OS then binds its own
display driver, its 2D acceleration and its 3D driver to the registers. Nothing in the guest
is patched or replaced.

Sources are the vendor's register reference and software development kit; see
[[Clean-Room Receipts]] for each fact and how it was checked.

## Display

- The OS's driver sets the mode. The desktop is tested at 1024×768 in 256, thousands and
  millions of colors; games switch to 640×480 and back.
- Scan-out goes through the card's color table and a model of the monitor, so the picture has
  the Mac's own tone and a game's fade to black and back is a fade.
- The vertical-blank interrupt is delivered and acknowledged through the card's registers. It
  is what moves the Mac's pointer: see [[Power Mac G4]].
- The card has two identical 8 KB register apertures in one 16 KB region, so that a Power
  Mac can mark one of them cacheable. Mac OS 9.1's driver does exactly that; a model with one
  aperture ends with its registers behind the processor's cache and a pointer that never
  moves.

## 2D

The drawing engine Mac OS uses for the desktop: solid fills, screen-to-screen copies, lines,
scanline fills, transparent copies, the 8×8 pattern brush, one-bit sources expanded to two
colors, and pixels pushed through the registers. Each has a unit test.

## 3D

The 3D engine is driven through the card's command stream: the guest's driver writes packets
of register values and vertices, and the model executes them. Games reach it through the
QuickDraw 3D RAVE driver that ships with Mac OS, in a window or full screen.

- Triangles are set up on the card's quarter-pixel grid, with depth, blending and the texture
  formats and filters the tested games use, including a 4-bit palette format and texture
  coordinates the card scales itself.
- 16-bit pictures are dithered by error diffusion as the vendor's manual describes it, so
  gradients do not band.
- The picture is drawn by the host's processor. In 32-bit modes the card queues triangles
  and deals the screen's rows to as many threads as the computer can spare; every picture is
  identical to one thread's. The 16-bit dithered path carries an error from each pixel to the
  next and is still drawn on one thread.

## Not modeled

Counted and named in the diagnostics when a guest asks for them, not drawn:

- the card's second dither method (no manual gives its table),
- the VQ texture format, some palette entry formats, and tiled surfaces (no manual describes
  them),
- the video overlay and the scaler (the QuickTime movie tested uses neither: its frames arrive
  as ordinary 2D drawing).

The card's OpenGL path has not been tested.

## Instruments

- **Frame recorder.** A few frames of a running game's drawing commands are saved to a file
  and drawn again by the card model alone (`tools/framereplay`), identical to the byte.
  Reference recordings pin the picture: a change to the rasterizer must reproduce all of
  them exactly.
- **Feature report.** A census of every drawing register and the values a game draws with,
  with what the model does not do listed by name.
- **Diagnostics.** Machine ▸ Diagnostics in the app, and `g4run`'s end-of-run report, give
  the card's interrupt counts, mode, command stream state and how long the guest waited on
  it.
