<div align="center">

<img src="assets/AppIcon.png" alt="MusicTagNext Logo" width="96" height="96" />

# MusicTagNext

**Modern 64-bit Windows Audio Metadata Editor & Batch Tagging Workstation**

[简体中文](README.md) | English

[![Release](https://img.shields.io/github/v/release/hengyun721/MusicTagNext?label=Download&color=0078D4)](https://github.com/hengyun721/MusicTagNext/releases/latest)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%2F11%20x64-blue)](https://github.com/hengyun721/MusicTagNext/releases/latest)
[![Runtime](https://img.shields.io/badge/Package-Self--Contained%20(.NET%208)-brightgreen)](https://github.com/hengyun721/MusicTagNext/releases/latest)
[![License](https://img.shields.io/badge/License-Proprietary%20(Free%20Personal%20Use)-lightgrey)](LICENSE)

</div>

> **Note**: This is the official **binary release and issue-tracking repository** for MusicTagNext (currently closed-source). Download compiled builds from [**Releases**](https://github.com/hengyun721/MusicTagNext/releases/latest).

---

## ✨ Highlights

- **Portable & Self-Contained (x64)**: Built on `.NET 8 LTS + WPF-UI`. Extract and run with zero runtime prerequisites; Light/Dark themes and fully customizable toolbar.
- **18 Audio Formats & Extended Tags**: Powered by `ATL.NET` (FLAC, WAV, DSD DSF/DFF, MP3, M4A/ALAC, AAC, OGG, OPUS, APE, WV, AIFF, WMA, etc.) with `PUBLISHER`, `ISRC`, `BPM`, `COPYRIGHT`, custom tags, and automatic WAV RIFF CJK encoding fix.
- **Batch Cover Nine-Grid Gallery**: Automatic 2×2 / 3×3 cover mosaic on multi-selection, plus a dedicated card-wall gallery with cover/missing/low-res (`<600px`) filters and strict checked-subset operations (never corrupts unchecked tracks).
- **Paged Per-Track Lyric Editor**: Collapsible track sidebar (expanded by default), keyboard paging (`Alt+Left/Right`, `Ctrl+PageUp/PageDown`), automatic cross-page draft retention, per-track online search, plus full-batch LRC processing tools.
- **Multi-Provider Live Search & Auto-Match**: Multi-region iTunes (high-res original covers), MusicBrainz / Cover Art Archive, Deezer, LRCLIB, VGMdb, Last.fm, Discogs, Spotify, Tidal, plus hot-reloadable DLL (`plugins/`) and JSON (`providers/`) extensions.
- **Smart On-Demand History & Undo**: SQLite WAL full-field tag snapshots + multi-step `Ctrl+Z / Ctrl+Y`; text/lyric/track edits write **0 cover cache bytes**, with automatic deduplication and orphan cache cleanup.
- **Batch Tools & Optional Spectrogram**: Filename ↔ Tag conversion with live conflict checks, Track/Disc normalization, CJK encoding fixer, built-in & external image viewer integration, and optional built-in Audio Spectrogram Viewer (analysis only, no audio playback).
- **Full 3-Language UI**: Simplified Chinese, Traditional Chinese, and English with instant hot-switching.

---

## 📦 Download & Quick Start

1. Download the latest `MusicTagNext-v*-win-x64-standalone.zip` (current: `MusicTagNext-v1.0.1-win-x64-standalone.zip`) from [**Releases**](https://github.com/hengyun721/MusicTagNext/releases/latest).
2. Verify checksum against `SHA256SUMS.txt`.
3. Extract to any writable folder and run `MusicTagNext.exe`. All settings, history, and cache stay portable inside `data/`.

### System Requirements
- Windows 10 (1809+) or Windows 11 (`x64`)
- No external .NET runtime required (self-contained)
- Optional: FFmpeg for spectrogram analysis of compressed formats (WAV/AIFF work natively without FFmpeg)

---

## 📄 License & Third-Party Notices

- Free for personal, non-commercial use. See [LICENSE](LICENSE).
- Third-party open-source attributions are listed in [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).
