# CLAUDE.md

Guidance for Claude when working in this repository.

## Project overview

This is the FxSound Audio Enhancer driver (`fxvad.sys`), a Windows virtual audio
device based on Microsoft's MSVAD sample. Windows plays audio to it, and the
FxSound app captures that audio, processes it and plays it on the real device.
The app is in `fxsound2/fxsound-app`.

This is kernel code. A mistake can crash Windows or leave the system without
sound, so **treat every code change as high risk**, however small the diff.

## Layout

Everything is in `fxvad/`:

- `adapter.cpp`, `common.cpp`, `kshelper.cpp` — device start-up, power, creating the
  audio miniports.
- `basewave.cpp`, `pcmex/minwave.cpp` — audio stream, position and timing.
- `basedma.cpp`, `savedata.cpp`, `hw.cpp` — audio buffer, stream data, volume and mute.
- `basetopo.cpp`, `pcmex/mintopo.cpp` — volume and mute controls shown to Windows.
- `msvad.h`, `pcmex/pcmex.h`, `pcmex/wavtable.h` — buffer size and supported formats.
- `pcmex/fxvad.inf` — installation, version and architectures.
- `Package/` — builds the driver package and catalog.

Installing the driver is done by the app's installer (`Installer/DfxInstall` in
fxsound-app), not by code here.

## Build environment

- Visual Studio 2022 with the Windows Driver Kit (WDK).
- Solution: `fxvad/fxvad.sln`, Debug and Release for x64, Win32 (x86) and ARM64. Output
  goes to `fxvad/<Platform>/<Configuration>/package`.
- Warnings are errors. Don't disable a warning to make a build pass.
- The solution builds target Windows 10. The project file still has Win7 and Win8
  configurations, but the solution doesn't use them, and the current source uses
  `ExAllocatePool2`, which needs Windows 10 version 2004 or later.
- A local build isn't signed by Microsoft, so Windows loads it only in test mode.
  Test on a spare or virtual machine, never on one in daily use.

## Versions and INF rules

- The version is set in three places: `DriverVer` in `fxvad.inf`, `VER_FILEVERSION` in
  `fxvad.rc`, and `TimeStamp` in `pcmex/vadpcmex.vcxproj`. The project value can
  replace the one in the built INF. Keep all three the same, and check the
  INF in the built package.
- Every build that ships needs a new version and date. Without that, users and
  support can't tell builds apart.
- `fxvad.inf` must keep CRLF line endings, because the catalog holds a hash of its
  exact bytes. `.gitattributes` protects this; don't change those rules.
- Don't change the hardware ID (`Root\FXVAD`), service name or device name without
  an upgrade plan. The installer and existing installations depend on them.

## Contribution conventions

- Follow CONTRIBUTING.md. PRs target `main`; the `dev` branch is out of date.
- Commits: conventional commits, all lowercase, one line, with the issue number
  where there is one, e.g. `fix: [#10] use non-executable pool memory`. Details go
  in the PR description.
- Match the style of the file you are changing.
- Keep the Microsoft copyright notices and `license.rtf`. Parts of the code are
  under the Microsoft Limited Public License; the rest is AGPL v3.

## PR review priorities

- **IRQL:** paged code and pageable data only at `PASSIVE_LEVEL`; `PAGED_CODE()` and code
  segments match how a function is called; nothing blocks in a DPC or while
  holding a spin lock.
- **Memory:** new allocations are non-executable, for Memory Integrity (HVCI). Results
  are checked, and everything is freed on every error path.
- **Arithmetic:** 32-bit products of byte rate, elapsed time or buffer size can't
  overflow at the highest supported format; no division by zero.
- **Input:** sizes, formats and property values from user mode are validated.
- **Lifetime:** timers and DPCs are stopped before their memory is freed. Stop,
  removal, sleep and wake are handled.
- **Compatibility:** older FxSound versions still work with the new driver, and the
  new app works with the older driver. Say so if an app change must ship first.
- **Architectures:** the change is right for x86, x64 and ARM64.
- State which tests are needed: Driver Verifier, Memory Integrity on, install,
  upgrade and uninstall, sleep and wake, and the related HLK tests. Don't claim
  that something was tested if it wasn't.
- End the review with a verdict: **release** (ready for the next driver build),
  **defer** or **needs changes**.

## Issue triage

Report; don't apply labels unless explicitly asked to in a separate step.

- Many driver problems are reported in `fxsound2/fxsound-app`, and issues get
  transferred. Search both repositories, open and closed.
- Ask for what is missing: architecture, driver version and date from Device
  Manager, Windows version, whether Memory Integrity is on, and for a blue screen
  the stop code. Memory dumps can hold personal data; never ask for one to be
  posted publicly.
- "Fixed" has two meanings here. A fix on `main` reaches users only after a new
  build is signed by Microsoft and packaged in the app
  (`Installer/Drivers/` in fxsound-app). Compare the `DriverVer` dates and say which.

## Shipping a driver

A release needs builds for each architecture, HLK or other release tests,
Microsoft signing through Partner Center, new packages in fxsound-app and an
installer test. Each step is the maintainer's decision.

## What not to do

- Don't submit a driver to Microsoft, sign files, or run HLK submissions.
- Don't add certificates, keys or signing passwords to the repository.
- Don't commit build output (`.sys`, `.cat`, `.pdb`, package folders).
- Don't install, load or remove a driver, turn on test mode or change Driver Verifier
  settings on the user's machine without asking first.
- Don't merge, close, transfer or assign issues or PRs.
- Don't suggest that users turn off Memory Integrity, Secure Boot or signature
  enforcement as a fix.
