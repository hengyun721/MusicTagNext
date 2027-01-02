<div align="center">

<img src="assets/AppIcon.png" alt="MusicTagNext Logo" width="96" height="96" />

# MusicTagNext

**现代化、64 位高稳定性 Windows 音频标签管理与批处理工作站**

简体中文 | [English](README_EN.md)

[![Release](https://img.shields.io/github/v/release/hengyun721/MusicTagNext?label=Download&color=0078D4)](https://github.com/hengyun721/MusicTagNext/releases/latest)
[![Plugins](https://img.shields.io/badge/Official%20Plugins-Marketplace%20v2.1-009688)](https://github.com/hengyun721/MusicTagNext-Plugins)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%2F11%20x64-blue)](https://github.com/hengyun721/MusicTagNext/releases/latest)
[![Runtime](https://img.shields.io/badge/Package-Self--Contained%20(.NET%208)-brightgreen)](https://github.com/hengyun721/MusicTagNext/releases/latest)
[![Languages](https://img.shields.io/badge/UI-简%20%7C%20繁%20%7C%20EN-teal)](https://github.com/hengyun721/MusicTagNext/releases/latest)
[![License](https://img.shields.io/badge/License-Proprietary%20(Free%20Personal%20Use)-lightgrey)](LICENSE)

[实机演示](#-实机演示) · [功能全景](#-功能全景) · [官方插件市场与 MCP](#-官方插件市场与-ai-助手-mcp) · [国内与国际音乐源](#-内置与扩展音乐源) · [界面截图](#-界面截图) · [下载与升级](#-下载与使用) · [常见问题](#-常见问题-faq)

</div>

> **仓库说明**：本仓库为 MusicTagNext 官方**闭源发行与问题反馈仓库**（暂不开源），仅存放说明文档、更新日志、许可声明与 Releases 独立免环境安装包。请前往 [**Releases**](https://github.com/hengyun721/MusicTagNext/releases/latest) 下载最新版本；官方功能插件索引托管于 [**MusicTagNext-Plugins**](https://github.com/hengyun721/MusicTagNext-Plugins)。

---

## 🎬 实机演示

以下动图录制自实机运行环境与真实 7 首无标签无损音轨（5 首 96 kHz / 24-bit Hi-Res FLAC + 2 首 44.1 kHz WAV），完整展示 **导入无标签曲库 → 多源实时并发搜索 → 自动匹配配置与后台批量命中（7/7 含封面与歌词）→ 3×3 封面拼贴与九宫格画廊 → 批量歌词逐曲翻页 → 外观个性化设置 → 深色青绿主题与封面径向微柔光 → 96 kHz / 44.1 kHz 批量频谱对比 → 英文深色紫罗兰热切换**：

<div align="center">
  <img src="assets/demo-showcase.gif" alt="MusicTagNext Live Demo" width="960" />
</div>

---

## ✨ 功能全景

### 1. 音频格式与完整元数据引擎
- **18 种音频格式支持**：基于 `ATL.NET`，原生读写 `FLAC`、`WAV`、`DSD (DSF / DFF)`、`MP3`、`M4A / ALAC`、`AAC`、`OGG`、`OPUS`、`APE`、`WavPack (WV)`、`AIFF`、`WMA`、`MPC`、`TTA` 等常见与高规格无损格式，内置 `.dff` `FRM8` 容器长度规范校验与兼容性提示。
- **扩展与自定义标签（三语辅助译注）**：除标题、艺术家、专辑、专辑艺术家、发布日期（支持 `YYYY` / `YYYY-MM` / `YYYY-MM-DD` 无损读写）、音轨号、碟片号、流派、作曲、作词、备注外，原生支持 `PUBLISHER`、`ISRC`、`BPM`、`COPYRIGHT` 等 37 个常见标准/技术/RIFF 标签的三语短译名与悬停规范键名提示，底层写入严格保持原始规范键名，亦支持任意自定义键值对。
- **编码与细节修正**：自动纠正 WAV RIFF 标签中的日/中文乱码；流派输入框支持自动联想曲库中已有的流派，避免误丢或重复拼写。
- **单曲精准控制 & 批量队列并存**：既支持针对单曲执行「保存此曲目 / 放弃修改 / 撤回上次保存」，也支持多选批量编辑、全局保存与全库多步撤销/重做（`Ctrl+Z / Ctrl+Y`）。

### 2. 高效曲库浏览与非阻塞后台任务
- **多维度筛选与定制**：支持全字段多列排序、快捷状态筛选（全部 / 已修改 / 缺封面 / 缺歌词 / 存在异常）、自定义显示列与自定义顶部工具栏。
- **多目录管理与智能扫描过滤**：支持增删多个曲库目录；可按扩展名、单文件体积上限、最短时长以及“自动忽略含视频轨的 MP4”进行过滤，避免大文件重复卡死，并可在底栏「已跳过文件」标签页透明查看跳过原因。
- **随时可取消的后台任务抽屉**：所有扫描、保存、自动匹配与批处理任务均在后台非阻塞运行，实时展示阶段进度与失败诊断，支持单任务或一键全部取消，并保留取消前已完成曲目的改动与历史记录。

### 3. 多源并发在线搜索 & 智能自动匹配
- **三框实时流式并发搜索**：搜索栏独立提供「歌名 / 艺术家 / 专辑」三框与临时选项条（`附带艺术家`、`附带专辑`、`仅按文件名`），当次搜索自由切换不污染全局设置；同时向全部已启用源发起检索，候选结果按综合匹配度动态排序，绝不因海外慢源阻塞其他源。
- **VGMdb 官网直连与按需手动验证**：直连官方 `vgmdb.net` 解析日文/英文专辑曲目表、品番/发行商/演职员与 `media.vgm.io` 原图，支持粘贴 `vgmdb.net/album/<id>` 直达整张专辑；触发 Cloudflare 人机校验时可按需弹出内置 WebView2 窗口亲自完成验证并安全复用会话（零后台常驻开销）。
- **高速稳定的批量自动匹配**：支持按标签源排列顺序优先匹配或按全源最高分优先，逐字段配置写入策略（覆盖 / 仅补缺 / 跳过）与最低置信度阈值；内置**批次级坏源自动熔断器**与 **≥90% 高置信度早停宽限窗**。
- **双语歌词自动对齐**：检索带翻译的同步歌词时自动整理为「一句原文 + 一句译文」对照呈现，并支持一键切换双语 / 仅原文 / 仅译文。

### 4. 批量封面九宫格画廊与封面工具
- **多选九宫格拼贴**：主界面选中多首曲目时，左侧详情面板自动生成 2×2 / 3×3 封面拼贴概览，一眼分辨整批曲目封面是否统一或缺失。
- **独立九宫格画廊**：以卡片墙展示每首曲目的实际图片格式、分辨率与体积，支持按「全部 / 仅有封面 / 仅缺封面 / 低清 `<600px`」一键筛选；所有操作（替换本地图、仅补缺、追加附图、在线搜封面、同步主图、修改封面类型、批量导出、清空）均**严格仅作用于勾选子集，绝不误改未勾选曲目**。
- **封面查看与优化**：支持 20 种标准 ID3v2 封面类型三语译名；支持调用系统默认或自定义**外部图片查看器**打开原图，并支持按设定分辨率与 KB 上限批量压缩封面体积（内置 ImageSharp 兜底解码，完整兼容 WebP）。

### 5. 批量歌词逐曲翻页编辑器
- **可折叠左侧曲目导航栏**：多选打开歌词编辑器默认展开曲目清单，支持 `Alt+←/→`、`Ctrl+PageUp/PageDown` 快速翻页、跨页草稿自动保留、单曲在线搜词与按改动精准保存。
- **整批 LRC 清洗工具箱**：内置导入/导出 `.lrc`、删除头部元信息标签、删除空行、规范 2 位时间戳、时间轴毫秒平移、去除时间轴、正则查找替换与 OpenCC 简繁转换。

### 6. 全套批处理工具箱
- **文件名 ↔ 标签互转 & 单曲重命名**：支持灵活模板与正则表达式提取标签或批量重命名文件（含伴随 `.lrc` 同步重命名与链式/互换重命名事务保护），提供修改前后实时预览与重名冲突检测；另支持单曲快捷手动重命名。
- **音轨号 / 碟片号规范化**：自动拆分修复 `01/03`、`1 of 3` 及 FLAC 粘连字段，支持自由选择补零风格（`1` 或 `01`）、去除总数、仅修改总音轨/总碟数或按当前列表排序一键重排 `1/N ~ N/N`。
- **编码乱码修复**：针对 Shift-JIS、GBK、Big5、Windows-1252 等历史遗留乱码，支持单曲及多选批量实时预览与一键修复。
- **简繁中文转换（OpenCC）**：支持对选中曲目的标签、歌词或文件名进行简→繁、繁→简、简→台标准转换。

### 7. 智能历史快照 & 可选音频频谱分析
- **SQLite WAL 历史快照与智能缓存**：每次保存与自动匹配自动留存全字段历史版本，并**永久记录封面格式、分辨率、体积与多封面数**（即使原图缓存已清理或未修改封面时也能完整回看规格）；采用**智能按需封面缓存**——纯修改文字/歌词/音轨号时写入 **0 字节**封面缓存，仅封面变动时按哈希去重缓存并自动回收孤立缓存文件。
- **内置音频频谱分析查看器（可选，默认关闭）**：专为无损真伪鉴别设计（本软件定位纯标签与元数据处理，**不包含音频播放功能**），支持**单曲及多选批量翻页对比与一键批量导出高清 PNG（≥1280×680）**。WAV / AIFF 原生零依赖解码，FLAC / MP3 / DSD / M4A 等自动调用本机 FFmpeg 解码；提供 4 种专业色谱、可调 FFT 窗长与光标悬停实时读数。

### 8. 自由自定义外观、字体引擎、新手引导与静默更新
- **调色板级自定义主题与实时预览**：除 6 种强调色预设与浅/深/跟随系统联动外，新增**自由调色板强调色取色**（含 WCAG 对比度自动优化）、**自定义纯色/图片背景**（高斯模糊、遮罩暗化与卡片不透明度）、**子窗口三档独立背景模式**以及免代码**声明式主题包**导入/导出；所有外观改动在设置中**所见即所得实时联动**，取消或关闭窗口自动事务回滚。
- **可搜索字体选择器与多语言分语种字体**：内置支持输入检索与长列表顺滑滚动的虚拟化字体选择器，支持字体缩放与高级**多语言分语种字体（`.CompositeFont`）**（英文、简中、繁中、日文、韩文分别指定字体）；**简体中文 / 繁體中文 / English** 100% 全界面免重启热切换。
- **首次使用引导 & 静默更新公告中心**：新装首次启动提供 3 步可视化配置向导（老用户无感跳过，亦可随时从 `帮助 → 初始设置引导...` 重开）；新增 `帮助 → 更新公告...` 随时查阅版本亮点而不打扰日常使用。
- **绿色便携 & 自动更新 v2**：所有设置、缓存、日志与历史集中存放在同级 `data/` 目录；内置 GitHub Releases 自动更新支持 **HTTP 206 断点续传、非阻塞后台下载、退出时自动安装、强制 SHA-256 校验、系统代理/镜像适配与启动崩溃自动回滚**，绝不改动用户数据与自定义插件。

---

## 🧩 官方插件市场与 AI 助手 (MCP)

从 `v1.3.0` 起，MusicTagNext 正式引入 **插件端口 v2.1 全量底座** 与 **内置官方 GitHub 插件市场**：

- **内置官方插件市场（`设置 → 插件扩展 → 官方市场`）**：
  - **启动零网络请求**：仅在手动切换到「官方市场」或点击刷新时，从官方仓库 [**MusicTagNext-Plugins**](https://github.com/hengyun721/MusicTagNext-Plugins) 拉取静态 `registry.json`（无 GitHub API 限流，支持代理与国内镜像回退）；
  - **安全可控与实时进度**：仅收录官方功能插件，下载全程在**卡片内与顶部状态栏**实时展示连接动画、字节数与百分比进度，解压前强制执行常量时间 **SHA-256 校验**与 **ZipSlip 路径防护**，支持免重启一键热装/热卸（遇已加载原生 DLL 自动转入重启替换队列）；
  - **插件设置直达总设置左侧导航**：凡已启用的可配置插件均自动出现在设置窗口左侧 **「已装插件」** 分组中，点击即可展开独立完整配置页，停用或卸载后自动隐藏。
- **首个官方功能插件：AI Assistant MCP Server（`official.mcp-server`）**：
  - 发行版默认**零预装**（保持核心软件轻巧纯净），可在「官方市场」一键下载安装（仅约 **44 KB**）；
  - 安装后自带三语新手友好配置向导，一键复制配置即可接入 **Claude Desktop、Cursor、Antigravity** 等主流 AI 客户端；
  - 严格限定本机 **`127.0.0.1` 回环监听**、强制 `Host`/`Origin` 防 DNS 重绑定、访问令牌采用 **Windows DPAPI 加密落盘**；默认开启 **「安全协作模式」**（AI 仅可读取曲库并在界面中暂存标签/歌词修改，必须由您核对后手动按 `Ctrl+S` 才会写入文件，永久禁止删除文件）。
- **面向开发者的 v2.1 插件底座**：
  - 发行包随附完整**免混淆**的 `MusicTagNext.Abstractions.dll` 与 `MusicTagNext.Abstractions.Wpf.dll`，开放 4 大受控原生 WPF UI 插槽（`BottomBar` / `CustomSettingsView` / `ToolDialog` / `InspectorPanel` + `PluginErrorBoundary` 异常隔离）、Windows DPAPI 密钥存储、封面暂存补丁及原生 C/C++ DLL 加载能力，亦完全兼容本地手动放入 `plugins/` 目录加载。

---

## 🌐 内置与扩展音乐源

### 随包预装：国内音乐源插件（`plugins/MusicTagNext.Providers.China.dll`）

为了开箱即可高效匹配华语、日系 ACG 及主流流媒体曲库，官方发行压缩包已在 `plugins/` 目录中**预装了独立解耦的国内音乐源插件** `MusicTagNext.Providers.China.dll`：

| 提供者 | 综合标签 | 封面规格特点 | 歌词能力 | 默认状态 |
| :--- | :---: | :--- | :--- | :---: |
| **网易云音乐** | ✅ | 高清原生专辑封面 | 同步 LRC + 双语翻译歌词 | 默认启用 |
| **QQ 音乐** | ✅ | 高清专辑封面 | 同步 LRC + 双语翻译歌词 | 默认启用 |
| **酷狗音乐** | ✅ | 优先获取原生高清/母带原图（避免虚标拉伸） | 同步歌词 | 默认启用 |
| **酷我音乐** | ✅ | 高清专辑封面 | 同步歌词 | 默认启用 |

- **完全解耦 · 自由插拔**：该插件通过标准 `IMetadataProvider` 接口动态加载，**未硬编码进主程序**。您可以在「设置 → 标签源与插件诊断」中逐一启用/禁用、调整匹配优先级、执行连通性测速或一键热重载；若不需要国内源，直接删除 `plugins/MusicTagNext.Providers.China.dll` 即可彻底移除，不影响软件任何核心功能。
- **使用说明**：国内源插件通过第三方公开接口检索曲目元数据，仅供个人本地音频库整理使用；实际检索速度与命中率受网络环境与上游接口策略影响。

### 内置国际源与扩展机制

| 类型 | 提供者 | 能力范围 | 配置要求 |
| :--- | :--- | :--- | :--- |
| **内置公开源** | **iTunes (Apple)** | 标签 + 多区高清原图直出 | 免配置（默认启用） |
| **内置公开源** | **MusicBrainz / Cover Art Archive** | 精准专辑/音轨元信息 + 官方高清封面库 | 免配置（默认启用） |
| **内置公开源** | **LRCLIB** | 开源社区同步/纯文本歌词库 | 免配置（默认启用） |
| **内置公开源** | **Deezer** | 欧美/国际流媒体标签与高清封面 | 免配置（按需勾选） |
| **内置公开源** | **VGMdb** | ACG / 游戏原声 / 日系专辑资料（官网直连 + 按需手动验证） | 免配置（按需勾选） |
| **可选国际源** | **Last.fm / Discogs / Spotify / Tidal** | 国际曲库标签、流派与封面 | 在设置中填写个人 API 凭据后启用 |
| **官方插件市场** | **AI Assistant MCP Server** 等官方 v2.1 插件 | AI 协同整理标签/歌词及后续官方功能扩展 | 在「设置 → 插件扩展 → 官方市场」一键按需安装 |
| **自定义扩展** | `plugins/*` · `providers/*.json` | 支持第三方 C# 插件（v1/v2.1）或声明式 JSON 源 | 放入目录后在设置页一键热重载 |

---

## 🖼️ 界面截图

| 主界面 · 8 分支菜单与 3×3 封面拼贴（浅色） | 深色青绿主题 · 斑马纹与封面径向微柔光 |
| :---: | :---: |
| ![Main Nine-Grid](assets/main-ninegrid.png) | ![Dark Theme](assets/main-dark.png) |

| 外观个性化设置与自动更新（强调色 / 背景 / 密度） | 批量自动匹配配置（源优先级与 Fluent 复选框） |
| :---: | :---: |
| ![Appearance Settings](assets/appearance-settings.png) | ![Auto Match](assets/auto-match.png) |

| 多源实时并发搜索（含 4 个国内源 + 国际源） | 封面在线搜索画廊（直接展示高清缩略图与规格） |
| :---: | :---: |
| ![Live Multi-Source Search](assets/search-tags-live.png) | ![Cover Search Gallery](assets/search-cover-gallery.png) |

| 批量封面九宫格管理画廊 | 批量歌词逐曲翻页编辑器 |
| :---: | :---: |
| ![Batch Cover Gallery](assets/cover-gallery.png) | ![Paged Lyric Editor](assets/paged-lyrics.png) |

| 批量 96 kHz / 24-bit 无损音频频谱分析 | 标签源优先级、国内插件与实时连通性诊断 |
| :---: | :---: |
| ![Real FLAC Spectrogram](assets/spectrogram.png) | ![Providers & China Plugin](assets/providers-zh.png) |

---

## ⌨️ 常用快捷键

| 快捷键 | 功能说明 |
| :--- | :--- |
| `Ctrl + S` | 保存所有已修改曲目的标签 |
| `Ctrl + Z` / `Ctrl + Y` | 撤销 / 重做上一次标签修改或重命名操作 |
| `Ctrl + F` | 定位到顶部曲目筛选框 |
| `F5` | 重新扫描已配置的音乐目录 |
| `Alt + ←` / `Alt + →` | 批量歌词编辑器中切换上一首 / 下一首曲目 |
| `Ctrl + PageUp` / `Ctrl + PageDown` | 批量歌词编辑器中快速翻页切换曲目 |

---

## 📦 下载与使用

1. 前往 [**Releases 最新版本页**](https://github.com/hengyun721/MusicTagNext/releases/latest) 下载最新独立免环境包 `MusicTagNext-v*-win-x64-standalone.zip`（当前最新：`MusicTagNext-v1.3.0-win-x64-standalone.zip`）。
2. 建议核对同页提供的 `SHA256SUMS.txt` 校验值确保文件完整。
3. 解压到任意具备读写权限的目录（请勿直接解压到 `C:\Program Files` 等受系统权限保护的目录），根目录保持整洁（`MusicTagNext.exe`、`bin/`、`plugins/`、`providers/`），直接双击 `MusicTagNext.exe` 即可使用。
4. **如何无损升级**：
   - 从 `v1.1.0` 起支持**应用内自动更新**（`帮助 → 检查更新...` 或启动时后台静默检测），支持断点续传、后台下载与退出时自动安装，无损保留 `data/`、`providers/` 与自定义/市场已装插件；
   - 若从旧版本手动升级，建议将新版解压至新目录，再把旧目录中的 `data/` 与自定义 `plugins/` 文件夹复制到新版根目录。

### 系统要求
- **操作系统**：Windows 10 (1809+) 或 Windows 11，64 位 (`x64`)
- **运行环境**：无需预装 .NET 运行库（已内置 `.NET 8` 独立运行时）
- **可选组件**：
  - 如需对 FLAC / MP3 / DSD / M4A 等格式使用音频频谱查看器，本机安装 `FFmpeg` 即可自动识别（也可在设置中手动指定 `ffmpeg.exe` 路径；WAV / AIFF 无需 FFmpeg 即可原生分析）；
  - 如需在 VGMdb 触发 Cloudflare 校验时使用内置手动验证窗口，依赖 Windows 系统自带的 Microsoft Edge WebView2 运行时（未触发时不加载）。

---

## ❓ 常见问题 (FAQ)

<details>
<summary><b>1. 为什么菜单里默认看不到或需要确认才能打开“音频频谱查看器”？</b></summary>

频谱查看器属于面向发烧友的可选高级分析工具，默认设为关闭以保持界面清爽。可在「工具 / 顶部更多菜单 → 音频频谱查看器」首次点击时一键启用，或在「设置 → 常规与外观」中随时开关。
</details>

<details>
<summary><b>2. 如何调整、禁用或彻底移除随包内置的国内音乐源插件？</b></summary>

打开「设置 → 标签源与插件诊断」，即可看到由 `MusicTagNext.Providers.China.dll` 加载的网易云音乐、QQ 音乐、酷狗音乐、酷我音乐，可单独取消勾选或上下调整优先级；若希望彻底移除，关闭软件后删除程序目录下 `plugins/MusicTagNext.Providers.China.dll` 即可。
</details>

<details>
<summary><b>3. 如何安装并使用官方 AI 助手 (MCP Server) 插件？</b></summary>

为保持发行版纯净轻量化，MCP 插件默认不预装。打开 **设置 → 插件扩展 → 官方市场**，点击 **AI Assistant MCP Server (Official)** 右侧的「安装」即可热装完成（约 44 KB）；随后点击左侧导航栏自动出现的「已装插件 → AI Assistant MCP Server」，勾选开启并保存，点击「复制 Claude / Cursor 配置」粘贴到 AI 客户端的 MCP 配置文件即可。
</details>

<details>
<summary><b>4. 内置官方插件市场是否会后台联网或带来安全风险？</b></summary>

软件启动时**不会**主动访问插件市场，仅在您手动切换至「官方市场」标签页时才拉取静态清单。市场仅信任官方仓库 `hengyun721/MusicTagNext-Plugins`（及配置镜像），每个插件安装包在解压前均强制校验 `SHA-256` 哈希并拦截路径穿越；敏感令牌与密钥统一经由 Windows DPAPI 加密保存。
</details>

<details>
<summary><b>5. 扫描目录时为什么部分超大文件或视频 MP4 没有出现在列表中？</b></summary>

为避免误扫电影或超大归档文件导致卡顿，软件内置了扫描保护规则（默认过滤含视频轨的 MP4、超短音频及超大文件）。您可以点击底栏状态条展开抽屉，在「已跳过文件」标签页查看具体被跳过的文件与原因，或在「设置 → 文件扫描过滤」中自定义上限阈值。
</details>

<details>
<summary><b>6. 如何用系统照片或第三方看图软件查看高清原图封面？</b></summary>

在「设置 → 封面与歌词规则」中可配置首选图片查看方式（内置查看器 / 系统默认 / 指定外部看图程序路径）；封面预览窗口与在线搜索预览栏也均提供「用外部程序打开」快捷按钮。
</details>

---

## 💬 问题反馈与建议

欢迎在 [**Issues**](https://github.com/hengyun721/MusicTagNext/issues) 提交 Bug 反馈或功能建议。如遇异常，请附上程序目录下 `data/logs/` 中最新的日志片段以便快速定位。

---

## 📄 许可协议与第三方声明

- 本软件当前为闭源免费软件（仅限个人非商业免费使用），详见 [LICENSE](LICENSE)。
- 本软件使用的第三方开源组件及许可声明详见 [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt)。
