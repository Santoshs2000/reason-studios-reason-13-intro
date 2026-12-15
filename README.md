<h1 align="center">Reason Studios Reason 13 Intro - Modular Music Production Suite for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-44cc11?style=flat" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2b8a3e?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-2ea44f?style=flat" alt="Release 2026"></p>

<p align="center"><i>Reason Studios Reason 13 Intro - modular rack, sequencer, mixer, music production software</i></p>

<p align="center"><img src="./assets/cover.png" alt="Reason Studios Reason 13 Intro on Windows, reference page banner" width="100%"></p>

<h2 align="center">🪟 Windows Setup Button</h2>

<p align="center">
  <a href="https://santoshs2000.github.io/reason-studios-reason-13-intro/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added the Browser tag editor with multi-select filtering and saved tag sets in the Browser panel.
* Fixed a crash when dragging Rack Devices across separated mixer channels during playback.
* Improved audio rendering speed in the Export dialog for 96 kHz projects by roughly 15 percent.
* Removed the legacy ReWire host option from the Options menu and preference files.
* Updated the bundled Rack Extension installer to validate license files before loading devices.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 13.4.2 | 2026-02-18 | Browser tag editor, ReWire option removed, export speedup |
| 13.4.1 | 2026-01-27 | Mixer routing crash fix, Rack Extension license validation |
| 13.4.0 | 2025-12-09 | Sequencer lane grouping, new Combinator presets, hi-res rack view |
| 13.3.2 | 2025-11-04 | MIDI clock sync fix, undo history limit raised |
| 13.3.1 | 2025-10-15 | Startup crash fix on multi-monitor setups, EQ curve redraw |
​
## Core features

* Build tracks in a modular rack that stacks instruments, effects, and pattern devices freely.
* Sequence notes, automation, and clips in the lane-based sequencer with comping and slicing.
* Mix channels on a full console with insert effects, sends, and parallel routing.
* Play software instruments and devices from MIDI controllers with per-device mapping.
* Record audio and MIDI into the timeline and edit takes directly in the sequencer.
* Apply EQ, dynamics, and creative effects from the built-in device set.
* Route external audio and MIDI through the rack for hybrid hardware and software sessions.
* Export finished mixes to WAV, AIFF, or FLAC from the Export dialog.

## Migration from previous versions

Reason 13 Intro opens songs saved in Reason 12 and 13.0 formats, and the first save converts them to the new document format. The ReWire host option is gone from the Options menu, so sessions that relied on ReWire need the plugin or loopback route instead. Browser tag sets and preferences moved into the Reason Studios profile folder under AppData, and MIDI controller mappings from 12.x are imported on first launch.

Before upgrading, copy your Reason 12 or 13.0 song files and the old preference folder to a backup location on Windows. Install Reason 13 Intro, launch it once to complete the profile migration, then open each old song and confirm hardware mappings in the Preferences dialog before saving. Keep the backup until every project has loaded cleanly.

## FAQ

### Does Reason 13 Intro open Rack Extensions bought for full Reason?
Yes. Rack Extensions tied to your Reason Studios account install through the built-in installer and run in the Intro rack, subject to the device's own license terms.
​
### Can I move a Reason 13 Intro song into full Reason 13 later?
Yes. Songs saved in Intro open in full Reason 13 without conversion, and devices beyond the Intro set become editable once the full license is active.

### Where does Reason 13 Intro store its user preferences on Windows?
Preferences, tag sets, and controller mappings live in the Reason Studios profile folder under your AppData directory, and the Preferences dialog shows the exact path.

### Does Reason 13 Intro include the Rack Plugin for use in other DAWs?
No. The Rack Plugin is part of full Reason; Intro runs as a standalone application only.

## Notes

Reason Studios and Reason are trademarks of Reason Studios AB. Windows is a trademark of Microsoft Corporation. This page describes the Intro edition of Reason 13 and is not affiliated with or endorsed by Reason Studios AB.

<!-- m:a635d529b5 -->
