<div align="center">

<img src="assets/AppIcon.png" alt="MusicTagNext Logo" width="96" height="96" />

# MusicTagNext

**现代化、64 位高稳定性 Windows 音频标签管理与批处理工具**

简体中文 | [English](README_EN.md)

[![Release](https://img.shields.io/github/v/release/hengyun721/MusicTagNext?label=Download&color=0078D4)](https://github.com/hengyun721/MusicTagNext/releases/latest)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%2F11%20x64-blue)](https://github.com/hengyun721/MusicTagNext/releases/latest)
[![Runtime](https://img.shields.io/badge/Package-Self--Contained%20(.NET%208)-brightgreen)](https://github.com/hengyun721/MusicTagNext/releases/latest)
[![License](https://img.shields.io/badge/License-Proprietary%20(Free%20Personal%20Use)-lightgrey)](LICENSE)

</div>

> **说明**：本仓库为 MusicTagNext 官方**闭源发行与问题反馈仓库**（暂不开源），仅存放文档、更新日志、许可声明与 Releases 安装包。请前往 [**Releases**](https://github.com/hengyun721/MusicTagNext/releases/latest) 下载最新版本。

---

## ✨ 核心特性

- **开箱即用 · 64 位原生体验**：独立免环境版（Self-Contained），无需预装 .NET 运行库，解压即用；基于 WPF-UI，原生支持浅色/深色主题与自定义顶部工具栏。
- **18 种音频格式 + 扩展标签**：支持 FLAC、WAV、DSD (DSF/DFF)、MP3、M4A/ALAC、AAC、OGG、OPUS、APE、WV、AIFF、WMA 等，支持 `PUBLISHER`、`ISRC`、`BPM`、`COPYRIGHT` 及自定义扩展字段，自动修复 WAV RIFF 日/中文乱码。
- **批量封面九宫格画廊**：多选曲目时自动展示 2×2 / 3×3 九宫格缩略图；独立画廊支持按有图/缺图/低清 `<600px` 筛选，勾选子集后批量替换、补缺、同步或仅改封面类型，**绝不串图**。
- **批量歌词逐曲翻页编辑器**：默认展开可折叠曲目导航侧边栏，支持快捷键 `Alt+←/→`、`Ctrl+PageUp/PageDown` 快速翻页、跨页草稿自动保留、单曲在线搜词与按改动精准保存，同时内置整批 LRC 清洗/时间轴平移/简繁转换工具。
- **多源并发在线搜索 & 自动匹配**：支持多区 iTunes（高清原图直出）、MusicBrainz / Cover Art Archive、Deezer、LRCLIB、VGMdb、Last.fm、Discogs、Spotify、Tidal，并支持 `plugins/` 插件热重载与 `providers/` JSON 扩展源。
- **智能按需历史快照 & 完整撤销**：内置 SQLite 历史快照与多步 `Ctrl+Z / Ctrl+Y` 撤销；纯改文字/歌词/音轨号时 **0 封面缓存占用**，仅封面变动时去重缓存并自动回收孤立文件。
- **全套批处理与音频分析**：文件名 ↔ 标签互转（模板/正则实时冲突检测）、单曲手动重命名、音轨/碟片号规范化、编码乱码修复、外部图片查看器接口、可选内置音频频谱分析查看器（默认关闭，仅频谱分析无音频播放）。
- **简体中文 / 繁體中文 / English 三语全界面适配**：100% 覆盖主界面与所有弹窗，支持免重启即时切换。

---

## 🖼️ 界面预览

| 主界面 · 多选封面九宫格拼贴 | 批量封面九宫格管理画廊 |
| :---: | :---: |
| ![Main Nine-Grid](assets/main-ninegrid.png) | ![Batch Cover Gallery](assets/cover-gallery.png) |

| 批量歌词逐曲翻页编辑器 | 深色主题 · 主界面 |
| :---: | :---: |
| ![Paged Lyric Editor](assets/paged-lyrics.png) | ![Dark Theme](assets/main-dark.png) |

| 多源提供者与插件诊断（English UI） | English Main Interface |
| :---: | :---: |
| ![Providers & Plugins](assets/providers-en.png) | ![English UI](assets/main-en.png) |

---

## 📦 下载与使用

1. 前往 [**Releases 最新版本页**](https://github.com/hengyun721/MusicTagNext/releases/latest) 下载最新版 `MusicTagNext-v*-win-x64-standalone.zip`（当前最新：`MusicTagNext-v1.0.1-win-x64-standalone.zip`）。
2. 建议核对同页提供的 `SHA256SUMS.txt` 校验值。
3. 解压到任意具备读写权限的目录（避免放在 `C:\Program Files` 等受保护目录），双击 `MusicTagNext.exe` 即可运行。
4. 所有用户配置、历史记录与缓存均便携保存在程序同级 `data/` 目录下，绿色无注册表污染。

### 系统要求
- **操作系统**：Windows 10 (1809+) 或 Windows 11，64 位 (`x64`)
- **运行库**：无需额外安装（已内置 .NET 8 独立运行时）
- **可选组件**：如需对 FLAC / MP3 / DSD 等压缩格式查看音频频谱图，安装 FFmpeg 并配置路径即可（WAV / AIFF 无需 FFmpeg 原生支持）。

---

## 🧩 插件扩展目录

- `plugins/`：放置符合 `MusicTagNext.Abstractions` 规范的第三方 `.dll` 提供者插件，可在「设置 → 标签源与插件诊断」中一键热重载。
- `providers/`：放置声明式 `.json` 源配置文件（首次启动会自动生成示例模板）。

---

## 💬 问题反馈与建议

欢迎在 [**Issues**](https://github.com/hengyun721/MusicTagNext/issues) 提交 Bug 反馈或功能建议。如遇异常，请附上程序目录下 `data/logs/` 中最新的日志片段以便定位。

---

## 📄 许可协议与第三方声明

- 本软件当前为闭源免费软件（个人非商业免费使用），详见 [LICENSE](LICENSE)。
- 本软件使用的第三方开源组件及许可声明详见 [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt)。
