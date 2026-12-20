<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/graph-light.png">
  <img src="assets/graph-dark.png" width="72" height="72" alt="Graph">
</picture>

# Graph Software — downloads

Audio software by Graph: plugins, modules for VCV Rack, languages for sound programming and apps, for macOS, Windows and Linux.

**English** · [Italiano](README.it.md)


## Get started

<img src="assets/controlgraph.png" width="64" height="64" align="left" alt="ControlGraph">

Download ControlGraph, open it, and install everything else from inside it. It checks the signature of every file before installing it, and keeps your software up to date. You don’t need an account.
<br clear="left">

| Your computer | Download |
|---|---|
| macOS 11 or later, Apple silicon | [ControlGraph-0.1.20-arm64.dmg](https://github.com/Graph-Software/downloads/releases/download/apps/ControlGraph-0.1.20-arm64.dmg) |
| macOS 11 or later, Apple silicon or Intel | [ControlGraph-0.1.20-universal.dmg](https://github.com/Graph-Software/downloads/releases/download/apps/ControlGraph-0.1.20-universal.dmg) |
| macOS 10.13 or later, Intel | [ControlGraph-0.1.20-legacy.dmg](https://github.com/Graph-Software/downloads/releases/download/apps/ControlGraph-0.1.20-legacy.dmg) |
| Linux, x86_64 (glibc 2.35 or later, as in Ubuntu 22.04) | [ControlGraph-x86_64.AppImage](https://github.com/Graph-Software/downloads/releases/download/apps/ControlGraph-x86_64.AppImage) |
| Linux, arm64 (glibc 2.35 or later, as in Ubuntu 22.04) | [ControlGraph-arm64.AppImage](https://github.com/Graph-Software/downloads/releases/download/apps/ControlGraph-arm64.AppImage) |
| Windows 8.1 or later, x64 | [ControlGraph-0.1.20-x64.msi](https://github.com/Graph-Software/downloads/releases/download/apps/ControlGraph-0.1.20-x64.msi) |
| Windows 11, ARM64 | [ControlGraph-0.1.11-arm64.msi](https://github.com/Graph-Software/downloads/releases/download/apps/ControlGraph-0.1.11-arm64.msi) |

- **macOS**: the app is not signed with an Apple Developer ID yet, so the first time macOS stops it. Open System Settings › Privacy & Security, and click «Open Anyway».
- **Windows**: the installer is not signed yet, so SmartScreen warns you. Click «More info», then «Run anyway».

## What’s here

| Section | What it is | Products |
|---|---|---|
| [Apps](apps/README.md) | Programs to use on their own. | 7 |
| [Plugins](plugins/README.md) | Plugins for your DAW. | 24 |
| [Modules](modules/README.md) | Modules for VCV Rack. | 30 |
| [Languages](languages/README.md) | Languages for sound programming. | 3 |
| [Libraries](libraries/README.md) | Wavetables, presets and sounds. | 1 |

## Status

Everything here is a test version or a beta, for the people we asked to try it.

## Feedback

Found a problem, or have an idea? [Open an issue](https://github.com/Graph-Software/downloads/issues/new/choose): choose «Problem» or «Request».

## Security

ControlGraph checks every file it downloads against signed metadata (The Update Framework) before installing it. To report a security problem, don’t open an issue: see [SECURITY.md](SECURITY.md).

## For programs and AI assistants

[catalog.json](catalog.json) lists every product with its version, systems, licence and files; [llms.txt](llms.txt) is the short guide for language models.

The releases marked «Pre-release» («Manager data: …») are data for ControlGraph, and they also hold the source code of the open-source programs we build: you don’t need them to use the programs.

---

Graph Software is made by [Gauna](https://github.com/gaunamusic) — Francesco Gauna Rizzo, programmer and founder.
