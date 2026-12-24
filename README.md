# MPP Edit — Pure-Rust Microsoft Project (`.mpp`) Viewer & Schedule Editor for macOS & Windows

**原生纯 Rust 高速开发（Win 5.4 MB / Mac 18 MB）：毫秒级秒开、编辑并原位保存 Microsoft Project `.mpp` 工程进度表**

[![Latest Release](https://img.shields.io/github/v/release/limin640/mpp-edit-rust?label=Release)](https://github.com/limin640/mpp-edit-rust/releases/latest)
[![Platform](https://img.shields.io/badge/Platform-macOS%20Universal2%20%7C%20Windows%20x64-2563eb)](https://mpp.pikaware.com/download)
[![Official Site](https://img.shields.io/badge/Official%20Website-mpp.pikaware.com-059669)](https://mpp.pikaware.com/)

- **Official Website & Free 14-Day Trial / 官网与免费下载**: [https://mpp.pikaware.com/](https://mpp.pikaware.com/) · [English](https://mpp.pikaware.com/en) · [日本語](https://mpp.pikaware.com/ja)
- **Zero-Install Online `.mpp` Previewer / 免安装网页在线打开 `.mpp`**: [中文工作台](https://mpp.pikaware.com/tools/online-mpp-viewer-mac) · [English Workbench](https://mpp.pikaware.com/en/tools/online-mpp-viewer-mac)
- **In-Depth Comparison Guide / 选型对比指南**: [Best Microsoft Project Alternatives for Mac (2026)](https://pikaware.com/guides/microsoft-project-for-mac-alternatives?hl=en) · [中文版横评](https://pikaware.com/guides/microsoft-project-for-mac-alternatives)

> *Note: This repository is the official binary release distribution & issue tracker for **MPP Edit** (closed-source commercial desktop software; no source code is hosted here).*

![MPP Edit macOS & Windows Gantt Schedule Interface](./assets/preview.webp)

## Why MPP Edit? · 为什么选择 MPP Edit

- **Tiny & Instant (又小又快)**: Built from scratch in pure Rust — **`5.4 MB`** on Windows 10/11 and **`18 MB`** Universal2 (`.dmg` for Apple Silicon M1–M5 & Intel) on macOS 12–26. Launches in milliseconds, recalculates 5,000-row CPM critical paths in **`<15 ms`**, and runs with zero background processes.
- **Zero-Drift MS Project Compatibility (保存格式与微软 Project 一致)**: Patches binary OLE2/CFB `.mpp` streams in place. Cross-verified across 9 multi-year construction schedules (**3,653 tasks**) against Windows 10 Microsoft Project 2016 (`WINPROJ.EXE 16.0`) with **0 duration, Start/Finish timestamp, or WBS divergence**.
- **Built for Real Engineering & PMO Workflows (核心功能齐全)**:
  - Gantt chart, Tracking Gantt, PERT network, Earned Value Management (`PV / EV / AC / SPI / CPI`), Resource leveling, and Schedule Health Audit.
  - Built-in **7-day continuous construction calendar** & 5-day corporate calendar, plus cumulative annual/monthly holiday & work-suspension rules.
  - Manual / Auto scheduling modes, multi-file tabs, custom fields (`Date1–10`, `Cost1–10`, `Duration1–10`, `Flag1–20`), and **A0–A4 vector Gantt PDF** + multi-sheet `.xlsx` export.
- **Free `.mpp` Viewer Forever, Zero Auto-Renewal (看图永久免费，单次买断零自动续费)**:
  - Opening `.mpp / .mpt / .xml / .xlsx` schedules and exporting preview vector Gantt PDFs remain free forever.
  - 14-day full-featured editing trial with zero signup or credit card; paid plans are strictly one-time prepaid (Monthly `¥46 / $6.9`, Annual `¥198 / $29`, 1-PC Lifetime `¥398 / $59`, 3-PC Lifetime `¥638 / $95`).

## Comparison · 同类方案对比

| Dimension | MPP Edit (Pure-Rust Native) | Project Plan 365 / Merlin | Online Web Viewers |
| :--- | :--- | :--- | :--- |
| **Installer & RAM** | **5.4 MB Win / 18 MB Mac** (`<60 MB` RAM, 0 daemons) | 75–120 MB | Browser tab (requires cloud upload) |
| **Round-Trip `.mpp` Save** | **0 date drift across 3,653 MS Project tasks** | Supported (subscription required) | Frequent 7-day calendar & WBS drift |
| **5,000-Task CPM Recalc** | **`<15 ms` native Rust** | Multi-hundred ms | Read-only or simplified |
| **Free Tier & Licensing** | **Free viewer forever** · One-time passes or **$59 / ¥398 Lifetime** | Recurring annual subscription | Monthly SaaS subscription |

## Download & Install · 下载与安装

| Platform & Package | Direct Download (GitHub Release) | Size | Verified SHA-256 |
| :--- | :--- | :--- | :--- |
| macOS 12–26 Universal2 (Apple Silicon & Intel · 18.1 MB) | [`MPP-Edit-Rust-macOS-universal.dmg`](https://github.com/limin640/mpp-edit-rust/releases/download/v0.5.10/MPP-Edit-Rust-macOS-universal.dmg) | `18.1 MB` | `9b15a6ec09f6ffec8a496abd8968eb23bd6cc45583ac6aca6d0ff30030875977` |
| Windows 10/11 x64 Installer (Setup.exe · 5.4 MB) | [`MPP-Edit-Windows-x64-Setup.exe`](https://github.com/limin640/mpp-edit-rust/releases/download/v0.5.10/MPP-Edit-Windows-x64-Setup.exe) | `5.5 MB` | `114c10772149d8f139765392bfff5009eeff4e368e3c9a45faf54032ae9d7408` |
| Windows 10/11 x64 Portable (.zip · 7.7 MB) | [`MPP-Edit-Windows-x64.zip`](https://github.com/limin640/mpp-edit-rust/releases/download/v0.5.10/MPP-Edit-Windows-x64.zip) | `7.9 MB` | `0069880f2f2f5697682019078ac58d5041c2545426534fc1bcba570af94bf2f3` |

> Prefer the fastest CDN mirror & instant license checkout? Download from the official website: **[https://mpp.pikaware.com/download](https://mpp.pikaware.com/download)**

### macOS Homebrew Install
```bash
brew tap limin640/pikaware
brew install --cask mpp-edit
```

## Frequently Asked Questions · 常见问题

**1. Mac 上修改保存后的 `.mpp` 发回甲方 Windows 电脑用正版 Project 打开，工期或日期会乱吗？**
不会。MPP Edit 直接原位读写 `.mpp` 二进制流，保留原定基准日期、FS/SS 前置搭接逻辑、7 天连续施工日历与列宽，已与 Windows 10 正版 Microsoft Project 2016 跨 3,653 条工序实测核验零误差。

**2. Can I use MPP Edit as a free `.mpp` viewer forever without buying a license?**
Yes. After the signup-free 14-day full editing trial, opening and inspecting `.mpp`, `.mpt`, `.xml`, and `.xlsx` schedules across all views remains free forever.

**3. 激活码支持内网断网电脑吗？重装系统怎么办？**
采用一机一码硬件绑定离线签名密钥（内网断网电脑可直接离线激活）；单机版绑定 1 台 Mac 或 Windows（同一台电脑重装系统输入原激活码免费恢复），多台电脑同时使用可选 3 台多机终身版。

## Pikaware Native Desktop Software Suite · 同系列轻量原生桌面软件

| Software | Official Site | GitHub Releases | Footprint & Core Purpose |
| :--- | :--- | :--- | :--- |
| **1. MPP Edit** | [mpp.pikaware.com](https://mpp.pikaware.com/) | [limin640/mpp-edit-rust](https://github.com/limin640/mpp-edit-rust) | `5.4 MB Win / 18 MB Mac` · Pure-Rust Microsoft Project (`.mpp`) viewer & schedule editor |
| **2. YutuView CAD (驭图快看 CAD)** | [yutuview.pikaware.com](https://yutuview.pikaware.com/) | [limin640/yutuview-cad](https://github.com/limin640/yutuview-cad) | `20 MB Win / 63 MB Mac` · 1.48s DWG viewer, 4s hand-drawn table to Excel (`.xlsx`) & area takeoff |
| **3. Yutu Toolbox (驭图工具箱)** | [toolbox.pikaware.com](https://toolbox.pikaware.com/) | [limin640/yutu-toolbox](https://github.com/limin640/yutu-toolbox) | `5.8 MB Mac / 7.2 MB Win` · 280+ native CAD drafting commands for AutoCAD Mac/Win, GstarCAD & ZWCAD |
| **4. SceneArk** | [sceneark.pikaware.com](https://sceneark.pikaware.com/) | [limin640/sceneark](https://github.com/limin640/sceneark) | `6.9 MB Mac Universal2` · Classic full-screen Launchpad app grid for macOS Sequoia & Tahoe + app uninstaller |
| **5. FilesArk** | [filesark.pikaware.com](https://filesark.pikaware.com/) | [limin640/filesark](https://github.com/limin640/filesark) | `3.4 MB Win / 14.5 MB Mac` · Dual-pane file manager, 18-format archive browser (`7z`/`RAR`) & NAS mounter |
| **6. NoteArk** | [noteark.pikaware.com](https://noteark.pikaware.com/) | [limin640/noteark](https://github.com/limin640/noteark) | `2.6 MB Win / 5.5 MB Mac` · Instant 100 MB+ log & code editor, zero-mojibake `GBK`/`Shift-JIS` & Word export |
| **7. PageArk** | [pageark.pikaware.com](https://pageark.pikaware.com/) | [limin640/pageark](https://github.com/limin640/pageark) | `4.3 MB Win / 9.1 MB Mac` · Offline blind-bid compliance checker, document revision diff & 24-col 1-page PDF |

- **All 7 Apps & Comparison Guides**: [https://pikaware.com/](https://pikaware.com/) · [English Storefront](https://pikaware.com/en) · [14 Workflow & Comparison Guides](https://pikaware.com/guides)
- **macOS Homebrew Tap**: `brew tap limin640/pikaware` ([limin640/homebrew-pikaware](https://github.com/limin640/homebrew-pikaware))
- **Support & Commercial Inquiries**: `support@pikaware.com`
