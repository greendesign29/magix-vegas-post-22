<h1 align="center">Magix Vegas Post 22 - Timeline VFX and Color Grading Suite for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-166534?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-44cc11?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-e11d48?style=flat" alt="Release 2026"></p>

<p align="center"><i>Magix Vegas Post 22 - video editing, timeline VFX, color grading, audio tools</i></p>

<p align="center"><img src="./assets/cover.png" alt="Magix Vegas Post 22 on Windows, reference page banner" width="100%"></p>
​
<h2 align="center">Open the Setup Guide</h2>

<p align="center">
  <a href="https://greendesign29.github.io/magix-vegas-post-22/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added GPU-accelerated RED R3D decoding inside the Project Media window, with proxy generation available from the context menu.
* Fixed a crash when dragging OFX effect chains between two open projects in the same session.
* Improved timeline scrubbing performance on 4K and 6K sequences by caching decoded frames across playhead jumps.
* Removed the legacy MPEG-2 transport stream preset from the Render As dialog; existing custom presets migrate to the H.264 container.
* Updated the bundled color management module to support Rec.2020 output tagging in the Video Scopes panel.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 22.4.1 | 2026-02-18 | RED R3D acceleration, OFX drag fix, scrub cache |
| 22.3.0 | 2026-01-22 | Multitrack audio bus routing, scope layout presets |
| 22.2.2 | 2025-12-09 | Title tool kerning fix, H.264 render speed |
| 22.1.0 | 2025-11-14 | New color grading panel, proxy workflow rework |
| 22.0.3 | 2025-10-02 | Project format migration, VEG file compatibility fixes |

## Core features

* Edits multitrack video and audio on a non-destructive timeline with ripple, slip, and slide tooling.
* Applies VFX and compositing via an OFX plug-in chain on events, tracks, or the project output.
* Grades color with lift, gamma, gain controls and waveform, vectorscope, and histogram scopes.
* Mixes audio with track-level effects, bus routing, and 5.1 surround output.
* Renders to H.264, HEVC, ProRes, and image sequence formats through the Render As dialog.
* Supports proxy generation and switching for high-resolution footage in the Project Media window.
* Ships with bundled stock audio, transitions, and title generators.
* Uses hardware-accelerated encoding when a supported GPU is detected.

## Migration from previous versions

Version 22 writes projects in the updated VEG format, which older 21.x installs cannot open, so keep a 21.x copy available if you still need to share work with collaborators on the previous major release. Custom render presets stored under the old AppData folder are not read automatically, and the removed MPEG-2 transport stream preset must be replaced with an H.264 or HEVC variant.

Before upgrading, export a backup of your custom render presets and keyboard mappings from the Options menu, then uninstall 21.x and install 22 fresh rather than upgrading in place. On first launch, use Import Settings in the Preferences dialog to point at the backup folder; installed plug-in folders should be re-registered through the OFX Manager so the new version picks up third-party effects.

## FAQ

### Does version 22 open project files saved in Vegas Post 21?

Yes, 21.x VEG projects open in 22 and are converted on save. The conversion is one way, so archive the original file before overwriting it.

### How does the OFX plugin manager handle third-party effects after an update?
​
The OFX Manager rescans registered plug-in directories on first launch. If an effect is missing from the chain, open the manager, re-add its folder, and restart the application.

### Can I keep working while a proxy build is running?

Yes. Proxy generation runs in the background and the timeline remains editable. Events show a build indicator until the proxy is finished.

### Which render formats support GPU acceleration?

H.264 and HEVC encoding use GPU acceleration when a supported GPU is detected. ProRes and image sequences render on the CPU.

## Notes

Magix Vegas Post is a trademark of Magix Software GmbH. Windows is a trademark of Microsoft Corporation. Feature availability, rendering behavior, and plug-in support may vary by build and hardware configuration.

<!-- m:08ae45bc62 -->

