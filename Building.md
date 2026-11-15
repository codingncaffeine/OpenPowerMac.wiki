# Building

The emulator is a C++20 core (`core/`, `machine/`, `capi/`) and a .NET front end. CMake builds
the core, its command-line tools and its tests; GCC and MSVC are both kept green, with
warnings as errors.

| Folder | What it is |
|---|---|
| `core/` | the MPC7400 processor: interpreter, translator, MMU, softfloat, AltiVec |
| `machine/` | the Sawtooth board: bridges, mac-io, ATA, USB, PMU, sound, the Rage 128 Pro |
| `capi/` | the C interface the apps load (`libopmcapi.so`, `opmcapi.dll`); only `opm_*` names leave it |
| `gui/` | the Linux app (Avalonia, .NET 10) |
| `shell/` | the Windows app (WPF); the machine session, settings and console code are shared with `gui/` |
| `tools/` | `g4run` (the machine on the command line, with the instrumentation), test and run scripts |
| `tests/` | unit tests, known-answer tests, the oracle corpus, the kernel proofs |
| `packaging/` | the release packages and their checks |

## Linux

Needs CMake, a C++20 compiler, the .NET 10 SDK, and SDL3 at run time for sound (`sdl3`,
`libsdl3-0`).

```
tools/build-linux.sh
bin/openpowermac
```

That builds the core, runs its tests, builds the app and refreshes the runnable build in
`bin/`. It uses a quarter of the cores at low priority unless `OPM_JOBS` says otherwise.

### Alpine (musl)

```
apk add build-base cmake samurai dotnet10-sdk bash sdl3 icu-libs fontconfig ttf-dejavu \
        libx11 libice libsm libxi libxfixes libxcursor libxrandr libxext
tools/build-linux.sh
```

`tools/alpine-build.sh` does that build in a throwaway container from the working tree, runs
the core's tests there, and starts the app (`tools/launch-check.sh`). CI's `linux-musl` job
does the same on every push. The core built on Alpine produces the same whole-machine
fingerprints as the glibc build (see [[Testing and Verification]]).

## Windows

```
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --config Release
ctest --test-dir build -C Release
```

The Windows app builds separately once the native library exists; it picks `opmcapi.dll` up
from `shell/native/`:

```
cd shell
dotnet build -c Release
```

Development moved to Linux and the releases are Linux packages. The core and its tests are
built and run on Windows by CI on every push.

## Tools

- `tools/g4run` is the machine's command-line front end, with the instrumentation used to
  bring it up: traces, watchpoints, fingerprints, snapshots, profiles, the frame recorder.
- `tools/capicheck.py` and `tools/remote.py` drive the library the app runs, the way the app
  runs it, with no window: the check for anything that works in `g4run` and not in the app.
- `tools/headless.sh` runs a window test on a virtual display with a private profile, a
  private session bus and no way to make sound; `tools/guitest/` holds the tests that walk
  the app's menus and the guest's desktop.
- The run scripts find `g4run`, the reference shelf and the install media through
  `tools/paths.sh`.

## Release packages

`packaging/build-release.sh` builds three artifacts into `packaging/out/`:

| Artifact | For |
|---|---|
| `OpenPowerMac-<version>-linux-x64.tar.gz` | any glibc distro |
| `openpowermac_<version>_amd64.deb` | Debian and Ubuntu |
| `OpenPowerMac-<version>-linux-musl-x64.tar.gz` | Alpine and other musl systems |

The native libraries are built in containers, never on the build machine: against glibc 2.28
(manylinux_2_28) for the glibc artifacts, and in Alpine for musl. The core has the C++
runtime linked in and hidden, and the build checks on the file that ships that it needs only
the C library and offers only `opm_*` names. SDL3 is built from its release archive (pinned
by checksum) with only its sound backends.

`packaging/release-check.sh` is the whole check in one command, from a clean tree:

1. builds every artifact;
2. launches the tarball and the `.deb` here (`packaging/smoke-test.sh`);
3. installs the `.deb` in clean Debian 12, Debian 13, Ubuntu 22.04 and Ubuntu 24.04
   containers, the glibc tarball on Fedora and Arch, and the musl tarball on Alpine 3.22 and
   the latest Alpine, checks that every shipped library resolves there, and launches the app
   in each.

A launch passes when the app is still running after 15 seconds, wrote only to a scratch
profile, opened its own HarfBuzz first, loaded the emulator core and the bundled SDL3 from
the package, and opened its window, with a font the font cache has never seen in the user's
font folder (see below). A release is tagged only from a commit this has passed on.

`packaging/aur/` holds the `openpowermac-bin` recipe, a script that fills in its checksums,
and a local build of it from the artifacts.

### Why the launch plants a font

The app ships its own HarfBuzz (the text shaper, inside `libHarfBuzzSharp.so`), which offers
the same `hb_*` names as the system's `libharfbuzz`. FreeType 2.14 and later opens the
system's HarfBuzz for the whole process the first time fontconfig has it read a font file,
which happens when a font is not in the font cache yet. A bundled copy loaded after that has
its own calls resolved to the system's copy, another version with other structures, and the
app dies while its window opens: on Alpine 3.24 at every start, on a glibc system with a
current FreeType at the start after a font was installed.

The app therefore opens its own copy before anything else, with every call resolved at once
(`gui/Platform/NativeLibs.cs`). The launch checks create the situation on purpose (the
distro's HarfBuzz installed, an unseen font planted) and report whether the system's copy
was in the running app, so a build that loses this cannot pass.
