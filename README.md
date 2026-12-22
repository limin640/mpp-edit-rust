# MPP Edit

**macOS 与 Windows 原生打开、编辑并原位无损保存 Microsoft Project（`.mpp`）工程进度计划**

[![Latest Release](https://img.shields.io/github/v/release/limin640/mpp-edit-releases?label=最新版本)](https://github.com/limin640/mpp-edit-releases/releases/latest)
[![Platform](https://img.shields.io/badge/platform-macOS%20%7C%20Windows-blue)]()
[![Website](https://img.shields.io/badge/官网-mpp.pikaware.com-brightgreen)](https://mpp.pikaware.com/)

> 🌐 **官网与购买地址：[https://mpp.pikaware.com/](https://mpp.pikaware.com/)**（English: [mpp.pikaware.com/?hl=en](https://mpp.pikaware.com/?hl=en)）
> 下载试用、查看完整文档、购买/激活会员、获取售后支持，请以官网为准。

---

## 这是什么

MPP Edit 是一款**原生桌面软件**，让你在 macOS（Apple Silicon / Intel 通用）和 Windows 10/11 上，**不依赖 Microsoft Project、不依赖 Parallels 虚拟机、不依赖任何在线订阅**，直接打开、编辑并原位保存真实的 Microsoft Project `.mpp` 工程文件。

本仓库**只提供已打包好的安装包下载**，不包含源代码。源码为闭源商业软件，版权所有。

## 为什么选它

和 Microsoft Project 及同类替代品（如 Project Plan 365、Merlin Project）相比：

- 🪶 **体积极小**：macOS 安装包约 17 MB，Windows 安装包不到 6 MB——同类软件常常是它的几十倍，装完不占地方，启动也几乎瞬开。
- ⚡ **速度特别快**：关键路径（CPM）重算、大规模任务表加载、`.mpp` 原位保存都是毫秒级响应，没有臃肿运行时拖后腿。
- ✅ **高度还原 Microsoft Project 的常用功能**：覆盖日常工程排期中绝大多数（约 **80%–90%**）高频使用的功能，大家最常用的任务排布、关键路径、甘特图、资源分配等核心工作流都是**可直接用、可放心用**的，不是"看起来像"而是真能完成实际工作。
- 💻 **真·双平台原生**，不是网页套壳，也不是靠虚拟机硬跑 Windows 版 Project。
- 🔒 **离线优先**：核心编辑功能完全离线可用，不强制联网，不依赖任何云端订阅才能打开自己的文件。

## 已实现的核心功能

- **原生 `.mpp` 读写**：直接打开、编辑并原位无损保存 Microsoft Project 二进制 `.mpp` 格式，不经过格式转换，不丢失原有数据与结构
- **WBS 任务层级管理**：多级任务分解结构的新增、缩进、排序与批量编辑
- **关键路径法（CPM）自动重算**：修改任务后关键路径实时重新计算
- **甘特图（Gantt Chart）**：可视化排期视图，支持导出 A0–A4 矢量 PDF，印出来清晰不糊
- **资源分配与资源调平**：支持多种调平顺序（ID 优先 / 标准 / 优先级标准），贴近 MS Project「调平顺序」对话框的真实行为
- **挣值分析（EVM）**：PV / EV / AC / CPI / SPI 及 TCPI 等核心指标
- **自定义字段**：日期（Date1–10）、成本（Cost1–10）、工期（Duration1–10）、标志（Flag1–20），与原生 MPXJ 字段映射对齐
- **通用筛选器与排序器**：任意字段 + 运算符 + 值的组合条件筛选，列头点击循环排序，支持多级排序键
- **工地日历**：内置 7 天连续工作日历，也支持自定义日历
- **基线对比（Baseline）**：计划与实际进度的差异追踪
- **多格式导出**：`.mpp` / `.xlsx` / `.csv` / `.pdf` 等格式互转导出
- **免费永久可用的查看器**：不想编辑，只想打开看看？`.mpp` 查看与甘特图 PDF 导出永久免费

## 下载

| 平台 | 安装包 | 大小 |
|---|---|---|
| macOS（Apple Silicon + Intel 通用） | [MPP-Edit-Rust-macOS-universal.dmg](https://github.com/limin640/mpp-edit-releases/releases/latest/download/MPP-Edit-Rust-macOS-universal.dmg) | ~17 MB |
| Windows 10/11 x64（标准安装程序） | [MPP-Edit-Windows-x64-Setup.exe](https://github.com/limin640/mpp-edit-releases/releases/latest/download/MPP-Edit-Windows-x64-Setup.exe) | ~5.3 MB |
| Windows 10/11 x64（免安装压缩包） | [MPP-Edit-Windows-x64.zip](https://github.com/limin640/mpp-edit-releases/releases/latest/download/MPP-Edit-Windows-x64.zip) | ~7.5 MB |

所有版本的 SHA-256 校验值见 [Releases](https://github.com/limin640/mpp-edit-releases/releases) 页面，与官网 [mpp.pikaware.com](https://mpp.pikaware.com/) 展示的校验值保持一致。

查看器功能开箱即用、永久免费；如需完整编辑与保存能力，请前往官网购买或激活会员：

### 👉 [https://mpp.pikaware.com/](https://mpp.pikaware.com/)

官网可以：
- 查看完整功能介绍、实操演示视频与截图
- 购买会员 / 查看价格方案（月付、年付、买断）
- 输入激活码激活已购买的会员
- 联系售后与问题反馈

## 关于本仓库

本仓库仅用于分发**已编译打包好的安装包**，不包含、也不会公开任何源代码。软件本身为闭源商业软件，版权所有，保留一切权利。

如果你在使用中发现问题，欢迎通过官网的意见反馈入口联系，或在本仓库提交 Issue。
