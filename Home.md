<img width="1360" height="768" alt="image" src="https://github.com/user-attachments/assets/abb979d7-24a5-44f8-98d3-088ba2054a74" />

# Conker's Bad Fur Day: Recompiled

A native PC port of **Conker's Bad Fur Day** (N64, US version). It's built by
statically recompiling the game with [N64Recomp](https://github.com/N64Recomp/N64Recomp),
starting from the [Conker decompilation](https://github.com/mkst/conker). It runs on
[N64ModernRuntime](https://github.com/N64Recomp/N64ModernRuntime) and is rendered by
[RT64](https://github.com/rt64/rt64).

> **This repository contains no game data.** You need your own legally obtained
> copy of the US ROM. Everything from the game is extracted from that ROM on
> your machine during the build.

## Features

- Runs natively on Windows (Direct3D 12 or Vulkan) and Linux (Vulkan), rendered
  by RT64. Supports higher resolutions, widescreen, anti-aliasing and high
  frame-rate presentation.
- Game controllers and keyboard, with remappable controls and rumble.
- Full audio: music, sound effects and the voice acting.
- Saving (EEPROM), stored per user.
- A launcher with settings, controls and a mod menu (RecompFrontend, as in
  Zelda 64: Recompiled and Banjo: Recompiled).
- Mod support (`.nrm` mods: function patches and hooks). Two example mods are
  included: **Skip Any Cutscene** and **Cheats**.

## Status

The game is playable, and has been played through its first chapters and the hub
without problems. It hasn't been played to the end yet. Known issues:

- Widescreen: some full-screen effects are still 4:3, such as the pause-screen
  blur and the circle wipe when Conker dies.
- Environment-mapped (reflective) surfaces render without their reflection texture.
- Only the US ROM is supported.
- Linux: the build and the game have been tested on Ubuntu 24.04 under WSL, with
  software Vulkan (llvmpipe) and sound. It hasn't been played on Linux with a
  real GPU driver yet, so reports are welcome, especially about performance or
  audio (under WSL the sound crackles while the software renderer loads the CPU).

If the game crashes on Windows, a report is written to `crash.log` next to the
executable and shown in a message box. On Linux, the crash report is printed to the
terminal. Please include it when reporting a problem.