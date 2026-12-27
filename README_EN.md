<div align="center">

<img src="assets/AppIcon.png" alt="MusicTagNext Logo" width="96" height="96" />

# MusicTagNext

**Modern 64-bit Windows Audio Metadata Editor & Batch Tagging Workstation**

[简体中文](README.md) | English

[![Release](https://img.shields.io/github/v/release/hengyun721/MusicTagNext?label=Download&color=0078D4)](https://github.com/hengyun721/MusicTagNext/releases/latest)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%2F11%20x64-blue)](https://github.com/hengyun721/MusicTagNext/releases/latest)
[![Runtime](https://img.shields.io/badge/Package-Self--Contained%20(.NET%208)-brightgreen)](https://github.com/hengyun721/MusicTagNext/releases/latest)
[![Languages](https://img.shields.io/badge/UI-简%20%7C%20繁%20%7C%20EN-teal)](https://github.com/hengyun721/MusicTagNext/releases/latest)
[![License](https://img.shields.io/badge/License-Proprietary%20(Free%20Personal%20Use)-lightgrey)](LICENSE)

[Live Demo](#-live-demo) · [Features](#-feature-overview) · [Built-in & China Providers](#-metadata-cover--lyric-providers) · [Screenshots](#-screenshots) · [Download](#-download--quick-start) · [FAQ](#-faq)

</div>

> **Repository Notice**: This is the official **binary release and issue-tracking repository** for MusicTagNext (currently closed-source). Download standalone x64 builds from [**Releases**](https://github.com/hengyun721/MusicTagNext/releases/latest).

---

## 🎬 Live Demo

Recorded live on MusicTagNext `v1.2.0` with 7 real untagged lossless tracks (5 × 96 kHz / 24-bit Hi-Res FLAC + 2 × 44.1 kHz WAV): **Import Untagged Library → Real-Time Multi-Source Search → Redesigned Auto-Match & Background Batch Run (7/7 Matched) → 3×3 Mosaic & Batch Cover Gallery → Paged Lyric Editor → Appearance Personalization → Dark Teal Theme + Radial Cover Ambient Tint → Batch 96 kHz / 44.1 kHz Audio Spectrogram → Live English Dark Violet Hot-Switch**:

<div align="center">
  <img src="assets/demo-showcase.gif" alt="MusicTagNext Live Demo" width="960" />
</div>

---

## ✨ Feature Overview

### 1. 18 Audio Formats & Extended Metadata Engine
- **Broad Lossless & Hi-Res Coverage**: Powered by `ATL.NET`, reading and writing `FLAC`, `WAV`, `DSD (DSF / DFF)`, `MP3`, `M4A / ALAC`, `AAC`, `OGG`, `OPUS`, `APE`, `WavPack (WV)`, `AIFF`, `WMA`, `MPC`, `TTA`, and more.
- **Standard + Extended Custom Tags (Trilingual Hints)**: Full editing for Title, Artist, Album, Album Artist, Release Date (lossless `YYYY`, `YYYY-MM`, and `YYYY-MM-DD`), Track/Disc, Genre (with library-aware auto-suggestions), Composer, Lyricist, Comment, plus 37 localized standard/technical/RIFF tags (`PUBLISHER`, `ISRC`, `BPM`, `COPYRIGHT`, `REPLAYGAIN_*`, `MUSICBRAINZ_*`, etc.) preserving canonical machine keys on write, arbitrary custom tags, and automatic WAV RIFF CJK encoding fix.
- **Per-Track Precision & Batch Control**: Save, discard, or revert the last save for a single track, or batch-edit multiple tracks with global Save All and multi-step `Ctrl+Z / Ctrl+Y` Undo/Redo.

### 2. Responsive Library Management & Cancellable Background Queue
- **Smart Organization**: Multi-column sorting, instant quick filters (All / Modified / Missing Cover / Missing Lyrics / Errors), customizable table columns, and customizable top toolbar.
- **Multi-Folder & Safe Scan Filtering**: Manage multiple library roots with configurable rules for extensions, max file size, minimum duration, and automatic skipping of video-track MP4 files — every skipped file and reason is transparently logged in the **Skipped Files** drawer tab.
- **Non-Blocking Task Drawer**: All scanning, saving, auto-matching, and batch operations run asynchronously with live stage progress, failure diagnostics, and instant single-job or global cancellation (preserving already completed tracks).

### 3. Real-Time Multi-Source Search & Fast Auto-Match Engine
- **Streaming Concurrent Search**: Queries all enabled providers in parallel with live status pills and dynamic confidence-score sorting — slow or unreachable sources never stall faster providers.
- **Accelerated Batch Auto-Match**: Per-field write policies (Overwrite / Fill Empty / Skip) and customizable minimum match threshold, backed by a **per-batch dead-provider circuit breaker** and a **≥90% high-confidence early-exit grace window**.
- **Line-by-Line Bilingual Lyrics**: Automatically aligns original + translated synced lyrics line-by-line, with instant toggles between Bilingual, Original-only, and Translation-only views.

### 4. Batch Cover Nine-Grid Gallery & Cover Tools
- **Multi-Select Cover Mosaic**: Selecting multiple tracks automatically renders a 2×2 or 3×3 cover mosaic in the inspector to spot missing or inconsistent artwork immediately.
- **Dedicated Cover Card Wall**: Inspect exact format, pixel dimensions, and file size across every selected track; filter by All / Has Cover / Missing Cover / Low-Res (`<600px`); apply replace, fill-missing, append, online search, sync-from-active, cover-type update, batch export, or clear **strictly to checked items only — never overwriting unchecked tracks**.
- **Viewer & Compression**: Built-in and external image viewer integration, plus one-click batch cover compression to your configured resolution and KB limits.

### 5. Paged Per-Track Lyric Editor
- **Collapsible Track Navigation Sidebar**: Expanded by default when editing multiple tracks, with `Alt+Left/Right` & `Ctrl+PageUp/PageDown` paging, automatic cross-page draft retention, per-track online lyric search, and dirty-only saving.
- **Batch LRC Utilities**: Import/export `.lrc`, strip metadata headers, remove blank lines, normalize 2-digit timestamps, shift timestamps by milliseconds, strip timestamps, regex find/replace, and OpenCC Simplified/Traditional conversion.

### 6. Complete Batch Processing Toolbox
- **Filename ↔ Tag Conversion & Manual Rename**: Template and regex extraction/renaming (including companion `.lrc` files) with live before/after previews and duplicate-path conflict checks, plus quick single-track manual rename.
- **Track & Disc Number Normalization**: Splits malformed `01/03`, `1 of 3`, or joined FLAC tags, supports selectable zero-padding (`1` vs `01`), total-count stripping, and sequential renumbering (`1/N ~ N/N`) in current display order.
- **Mojibake / Encoding Fixer**: Real-time multi-encoding preview (Shift-JIS, GBK, Big5, Windows-1252, etc.) to repair garbled legacy tags safely.
- **OpenCC Chinese Script Conversion**: Batch convert tags, lyrics, or filenames between Simplified, Traditional, and Taiwan Traditional Chinese.

### 7. Smart On-Demand History & Optional Audio Spectrogram
- **SQLite WAL History Snapshots**: Automatically records full-field snapshots before saves and auto-matches, **permanently preserving cover format, pixel resolution, file size, and multi-cover count** even after cached cover images are cleaned or when a save didn't alter artwork. **Zero cover cache bytes are written** when editing text, track numbers, or lyrics only; changed covers are content-deduplicated with automatic orphan garbage collection.
- **Built-in Audio Spectrogram Viewer (Optional, Off by Default)**: Designed strictly for lossless/Hi-Res quality inspection (**no audio playback module**), with **single-track and multi-track batch paging plus one-click batch PNG export (≥1280×680)**. Decodes WAV/AIFF natively with zero external dependencies and automatically uses FFmpeg for FLAC, MP3, DSD, M4A, etc. Features 4 colormaps (Classic / SoX / Inferno / Grayscale), selectable FFT sizes (1024/2048/4096), and live cursor Time/kHz/dB readout.

### 8. Personalization, 3-Language UI & Portable Design
- Built on `.NET 8 LTS + WPF-UI` with live Light, Dark, and System theme sync, **6 accent color presets (Classic Blue / Teal / Violet / Amber / Rose / System)**, **window backdrop choices (Mica / MicaAlt / Solid)**, **3 track-list density presets**, optional **zebra striping**, and **soft radial cover ambient tint**; plus 100% full-UI instant hot-switching between **Simplified Chinese, Traditional Chinese, and English** (including 20 localized standard ID3v2 cover types).
- Fully portable: all settings, logs, caches, and history databases stay cleanly inside the local `data/` folder. **Built-in GitHub Releases Auto-Updater** with silent startup checks, mandatory SHA-256 verification (including elevated re-verification), atomic self-replacement with automatic rollback, and full preservation of user `data/`, `providers/`, and custom plugins.

---

## 🌐 Metadata, Cover & Lyric Providers

### Pre-Bundled Domestic Music Providers Plugin (`plugins/MusicTagNext.Providers.China.dll`)

Out of the box, official releases bundle a **decoupled external plugin** (`plugins/MusicTagNext.Providers.China.dll`) providing broad CJK, Mandopop, Cantopop, and ACG/J-Pop coverage:

| Provider | Metadata Tags | Cover Art Highlights | Lyrics | Default |
| :--- | :---: | :--- | :--- | :---: |
| **NetEase Cloud Music (网易云音乐)** | ✅ | High-res native album art | Synced LRC + Bilingual translations | Enabled |
| **QQ Music (QQ 音乐)** | ✅ | High-res album art | Synced LRC + Bilingual translations | Enabled |
| **KuGou Music (酷狗音乐)** | ✅ | Prioritizes native master artwork (avoids upscaled placeholders) | Synced LRC | Enabled |
| **KuWo Music (酷我音乐)** | ✅ | High-res album art | Synced LRC | Enabled |

- **Cleanly Decoupled & Hot-Pluggable**: Loaded dynamically via the `IMetadataProvider` plugin contract rather than hardcoded into the core app. Toggle individual sources, reorder priority, run connectivity diagnostics, or hot-reload under **Settings → Providers & Plugins** — or simply delete `plugins/MusicTagNext.Providers.China.dll` to remove them completely.
- **Notice**: Queries public third-party metadata endpoints for personal local library organization; availability depends on network conditions and upstream services.

### Built-in International Providers & Extensibility

| Category | Providers | Capabilities | Setup |
| :--- | :--- | :--- | :--- |
| **Built-in Public** | **iTunes (Apple)** | Multi-region tags + original high-res artwork | Ready out of the box |
| **Built-in Public** | **MusicBrainz / Cover Art Archive** | Accurate release metadata + official cover archive | Ready out of the box |
| **Built-in Public** | **LRCLIB** | Open-source synced & plain lyrics | Ready out of the box |
| **Built-in Public** | **Deezer** | International catalog tags & covers | Optional toggle |
| **Built-in Public** | **VGMdb** | ACG / Game OST / Anime release metadata | Optional toggle |
| **Optional (API Key)** | **Last.fm / Discogs / Spotify / Tidal** | Extended international tags, genres & covers | Enter personal API credentials in Settings |
| **Custom Extensions** | `plugins/*.dll` · `providers/*.json` | Custom C# plugins or declarative JSON HTTP providers | Drop into folder & click Reload Plugins |

---

## 🖼️ Screenshots

| Main Window · 8-Branch Menu & 3×3 Cover Mosaic (Light) | Dark Teal Theme · Zebra Stripes & Radial Cover Ambient Tint |
| :---: | :---: |
| ![Main Nine-Grid](assets/main-ninegrid.png) | ![Dark Theme](assets/main-dark.png) |

| Appearance Personalization & Auto-Updater (Accents / Mica / Density) | Redesigned Batch Auto-Match (Provider Priority & Fluent CheckBoxes) |
| :---: | :---: |
| ![Appearance Settings](assets/appearance-settings.png) | ![Auto Match](assets/auto-match.png) |

| Real-Time Multi-Source Search (China + International) | Inline Multi-Source Cover Search Gallery |
| :---: | :---: |
| ![Live Multi-Source Search](assets/search-tags-live.png) | ![Cover Search Gallery](assets/search-cover-gallery.png) |

| Batch Cover Nine-Grid Gallery | Paged Per-Track Lyric Editor |
| :---: | :---: |
| ![Batch Cover Gallery](assets/cover-gallery.png) | ![Paged Lyric Editor](assets/paged-lyrics.png) |

| Batch 96 kHz / 24-bit Hi-Res Audio Spectrogram | Providers, Plugins & Live Connectivity Diagnostics (English Dark Violet) |
| :---: | :---: |
| ![Real FLAC Spectrogram](assets/spectrogram.png) | ![Providers & Plugins](assets/providers-en.png) |

---

## ⌨️ Keyboard Shortcuts

| Shortcut | Action |
| :--- | :--- |
| `Ctrl + S` | Save all modified tracks |
| `Ctrl + Z` / `Ctrl + Y` | Undo / Redo last tag edit or batch rename |
| `Ctrl + F` | Focus track filter bar |
| `F5` | Rescan configured music folders |
| `Alt + Left` / `Alt + Right` | Previous / Next track in Paged Lyric Editor |
| `Ctrl + PageUp` / `Ctrl + PageDown` | Quick track paging in Paged Lyric Editor |

---

## 📦 Download & Quick Start

1. Download the latest standalone archive `MusicTagNext-v*-win-x64-standalone.zip` (current: `MusicTagNext-v1.2.1-win-x64-standalone.zip`) from [**Releases**](https://github.com/hengyun721/MusicTagNext/releases/latest).
2. Verify integrity using `SHA256SUMS.txt`.
3. Extract to any writable folder (avoid protected locations like `C:\Program Files`) — the root directory stays clean (`MusicTagNext.exe`, `bin/`, `plugins/`, `providers/`) — and launch `MusicTagNext.exe`.
4. **Upgrading cleanly**:
   - Starting with `v1.1.0`, use **Help → Check for Updates...** (or automatic background startup checks) for verified SHA-256 in-app updates that preserve `data/`, `providers/`, and custom third-party plugins;
   - When upgrading manually from older versions, extract into a fresh folder and copy your existing `data/` folder into the new root directory.

### System Requirements
- **OS**: Windows 10 (1809+) or Windows 11 (`x64`)
- **Runtime**: Self-contained `.NET 8` runtime included — no external prerequisites
- **Optional**: Install `FFmpeg` (auto-detected or configurable in Settings) to analyze spectrograms of FLAC / MP3 / DSD / M4A files (WAV / AIFF work natively without FFmpeg)

---

## ❓ FAQ

<details>
<summary><b>1. How do I enable the Audio Spectrogram Viewer?</b></summary>

It is turned off by default to keep the interface focused. Click **Tools / More → Audio Spectrogram Viewer** to enable it on first use, or toggle it anytime under **Settings → General & Appearance**.
</details>

<details>
<summary><b>2. How can I disable or remove the bundled China music providers plugin?</b></summary>

Go to **Settings → Providers & Plugins** to toggle individual sources or adjust priority. To remove it entirely, close MusicTagNext and delete `plugins/MusicTagNext.Providers.China.dll`.
</details>

<details>
<summary><b>3. Why were certain large files or MP4 videos skipped during folder scanning?</b></summary>

Built-in scan guards protect against freezing on video MP4s or oversized files. Open the bottom drawer's **Skipped Files** tab to inspect exact skip reasons, or customize limits under **Settings → Scan Filters**.
</details>

---

## 💬 Feedback & Support

Please report bugs or suggest features in [**Issues**](https://github.com/hengyun721/MusicTagNext/issues). For bug reports, attaching the latest log snippet from `data/logs/` helps speed up investigation.

---

## 📄 License & Third-Party Notices

- Closed-source freeware for personal, non-commercial use. See [LICENSE](LICENSE).
- Third-party open-source attributions are listed in [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).
