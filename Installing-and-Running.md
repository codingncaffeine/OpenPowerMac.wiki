# Installing and Running

OpenPowerMac is an alpha. The packages are for 64-bit x86 Linux.

## What you need

1. **The Boot ROM** of a Power Mac G4 (AGP Graphics): a 1 MB file. Firmware 4.2.8f1 and
   3.2.4f1 are known to start.
2. **The ROM of the Rage 128 Pro AGP graphics card.** Without it the machine has no picture,
   and the window says so before you start it.
3. **A Mac OS 9 installation CD** as an image file (`.iso`, `.toast`, `.cdr`, `.dmg`, or
   `.cue` with `.bin`).

No Apple software is included or distributed.

A Boot ROM read out of a machine carries that machine's system-configuration block alongside
the firmware. A ROM assembled from the firmware updater carries a template block describing a
different board, which sends the firmware off to wait on hardware this machine does not have.
The emulator recognizes that case, configures the block as a Sawtooth's before power-on, and
says so in the console.

## Install

The files are on the [releases page](https://github.com/codingncaffeine/OpenPowerMac/releases).

| System | Package |
|---|---|
| Debian 12 and 13, Ubuntu 22.04 and 24.04 | `sudo apt install ./openpowermac_<version>_amd64.deb`, then start OpenPowerMac from the application menu or run `openpowermac` |
| Arch | `openpowermac-bin` from the AUR |
| Fedora and any other glibc distro | extract `OpenPowerMac-<version>-linux-x64.tar.gz` anywhere and run `./OpenPowerMac` |
| Alpine and other musl systems | extract `OpenPowerMac-<version>-linux-musl-x64.tar.gz` anywhere and run `./OpenPowerMac` |

The packages are self-contained: the .NET runtime, the emulator core and SDL3 (for sound) are
inside. The app is an X11 client and runs through XWayland on Wayland sessions. Sound plays
through PulseAudio, PipeWire's PulseAudio service, or ALSA.

The tarballs need these from the system, which desktop installs already have: the C and C++
runtime, ICU, fontconfig and freetype, and the X11 client libraries (libX11, libICE, libSM,
libXi, libXfixes, libXcursor, libXrandr, libXext). On Alpine:

```
apk add icu-libs libstdc++ libgcc fontconfig libx11 libice libsm libxi libxfixes \
        libxcursor libxrandr libxext
```

## The first start

1. **File ▸ Choose Boot ROM…**
2. **File ▸ Choose ATI Card ROM…**
3. **File ▸ Choose CD Image…** and pick the Mac OS 9 installation CD.
4. **File ▸ Hard Disk ▸ New Disk Image**, pick a size (20 to 120 GB; the file grows as it is
   used) and a place for it.
5. **Machine ▸ Start**

The Mac starts from the CD. Open Drive Setup on the CD and initialize the new disk, run the
installer, then restart the Mac from its Special menu: it starts from the hard disk.
**File ▸ Eject CD** takes the CD out, and a CD can be chosen or ejected at any time while the
Mac runs.

Click the Mac's screen to give it the mouse and keyboard. While it has them, desktop
shortcuts such as the Super key and Alt+Tab go to the Mac. Middle-click or Esc gives them
back to the desktop.

**Machine ▸ Memory** sets the RAM for the next start, from 64 MB to 1.5 GB.

## Getting files into the Mac

**Drop Box.** Drop files or folders on the Mac's screen: they appear in the Mac on a disc
named Drop Box, with no restart. Dragging the Drop Box to the Trash in the Mac empties it:
the dropped copies go to this computer's Trash. **File ▸ Drop Box** has the rest: open its
folder, lend it a folder of this computer (nothing is copied, and the folder is released
untouched when the Drop Box is put away), or empty it.

**Shared folder.** **File ▸ Choose Shared Folder…** mounts a folder of this computer in the
Mac, read-only, at every start.

## Speed

The 3D card is drawn by the host's processor, on as many threads as the computer can spare,
so games gain from more cores. See [[Speed]].

## Known limits

- Mac OS 9 only. Mac OS X does not start yet.
- Sleep is not supported: Special ▸ Sleep shows Mac OS's own notice that the computer cannot
  sleep. Use Shut Down.
- After Special ▸ Shut Down the window keeps the Mac's last picture and its status bar says
  "shut down". Machine ▸ Start starts the Mac again.
- A single item cannot be dragged out of the Drop Box to the Trash in the Mac (the disc is
  read-only); putting the whole Drop Box away empties it.
- A few things on the graphics card are not modeled: see [[Rage 128 Pro]].

## Where things are kept

| | |
|---|---|
| Settings | `~/.config/OpenPowerMac/shell.json` |
| The app's log | `~/.local/state/OpenPowerMac/gui.log` |
| The Mac's serial console | `~/.local/state/OpenPowerMac/console.log` |
| Diagnostics written by Machine ▸ Diagnostics | `~/.local/share/OpenPowerMac/` |

`gui.log` and `console.log` are the first things to attach to a
[bug report](https://github.com/codingncaffeine/OpenPowerMac/issues). Machine ▸ Diagnostics
writes a report of what every device is doing at that moment, for a Mac that seems stuck.
