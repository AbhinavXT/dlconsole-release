# DLConsole — releases

Single-file builds of DLConsole, the diagnostic console for the Kavach ATP
system. Nothing to install. Download them from
[Releases](../../releases).

- **Windows 10/11:** `DLConsole.exe`. Start it. It unpacks to a temporary
  folder, runs, and cleans up when closed. Windows may warn about an
  unrecognised app the first time: More info, then Run anyway.
- **Linux (RHEL 8 / 9 and newer, Ubuntu 20.04 and newer):**
  `DLConsole-x86_64.AppImage`. `chmod +x` it, then start it. If it says FUSE
  is missing, run `./DLConsole-x86_64.AppImage --appimage-extract-and-run`.
- **Loco simulator (Windows):** `loco_sim.exe`, a console program
  (`loco_sim.exe --help`).

This repository holds no sources. Each release is built here by
`.github/workflows/release.yml` from the matching `patch-N` tag of the
development repository, which is private.
