欢迎反馈问题，交流使用体验！

> Telegram 群组: [subs-check性能版](https://t.me/subs_check_pro)⁠

> Telegram 频道: [关注](https://t.me/sinspired_ai)⁠ 使用交流，功能讨论，issure反馈，新版本通知

<!-- 项目logo -->
<p align="center">
  <img src="https://raw.githubusercontent.com/sinspired/subs-check/main/doc/logo/logo.png" alt="Project Logo" width="200"/>
</p>

<p align="center">Subs-Check</p>

<p align="center" color="#6a737d">
High-performance proxy subscription checker.
</p>

[![Release](https://img.shields.io/github/v/release/sinspired/subs-check?logo=github)](https://github.com/sinspired/subs-check/releases)
[![Docker Pulls](https://img.shields.io/docker/pulls/sinspired/subs-check?logo=docker)](https://hub.docker.com/r/sinspired/subs-check)
[![GHCR](https://img.shields.io/badge/ghcr.io-available-blue?logo=github)](https://ghcr.io/sinspired/subs-check)
[![GitHub Release](https://img.shields.io/github/v/release/sinspired/SubsCheck-Win-GUI?display_name=release&style=social&logo=github&label=WindowsGUI界面)](https://github.com/sinspired/SubsCheck-Win-GUI/releases/latest)

# 🚀 subs-check 性能版

[ **测活、测速、媒体解锁** ] 检测工具，支持自动无缝版本更新；支持 `100-1000` 高并发低占用运行，检测结果更准确。全新设计，适配PC和手机设备的现代 WebUI 配置管理界面，自动生成 `mihomo` 和 `singbox` 订阅，集成 `sub-store` 前端和后端，消除使用门槛，支持一键复制分享。

## ✨ 新增功能

- [x] ⚡ [**自适应流水线高并发模式**](#1-测活-测速-媒体检测分阶段流水线自适应高并发) ，减少无谓的生命浪费
- [x] 🗺️ [**增强位置标签**](#2-增强位置标签)，节点位置更准确，媒体解锁状态更清晰
- [x] 🔋 [**优化内存占用**](#3-优化内存)  
- [x] 🎲 [**智能节点乱序**](#4-智能节点乱序减少节点被测速-测死-的概率)，减少节点测死风险
- [x] 🕒 [**上次成功和历次检测可用节点保存与加载**](#5-保存并加载-历次-检测可用节点)  
- [x] 🚦 [**自动检测系统代理、GitHub代理并设置**](#-优化系统代理和github代理设置可选)
- [x] 💻 支持 `Windows` `Linux` `macOS` **多平台部署**
- [x] 🐳 支持 `docker` 部署
- [x] 🪟 Windows 可搭配 [Subs-Check_GUI程序](https://github.com/sinspired/SubsCheck-Win-GUI)，包含多项优化
- [x] 🎁 [自动检查更新，无缝升级新版本](#6-自动检查更新无缝升级新版本)
- [x] 📱 全新设计的 [WebUI管理界面](#-重新设计的-webui管理界面)，优化小屏设备访问体验
- [x] 📦 [自动生成开箱即用的singbox配置](#-sing-box-订阅带分流规则)，支持 `WebUI` 一键复制订阅
- [x] ✏️ 升级配置编辑器，支持根据 `config.yaml` 自动补全。
- [x] 🧶 编辑器自动高亮设置项名称
- [x] 🔒 [优化文件分享,提升安全性](#-内置文件服务)，支持 `分享码` 分享文件
- [x] 🧩 集成 `sub-store` 前端，消除使用门槛
- [x] 🗄️ WebUI 一键管理 `sub-store`
- [x] 6️⃣ 支持 `IPv6` 代理节点
- [x] 📊 [统计订阅链接总数、可用节点数量、成功率](#7-统计订阅链接总数可用节点成功率)
- [x] 🔗 适配多种非标订阅格式，提高获取订阅成功率
- [x] 📣 增加消息通知范围：`节点状态`、`版本更新`、`Geo地理数据库更新`
- [x] ♾️ 支持检测百万-千万量级的节点库，依然保持较低的内存占用
- [ ] 🚧 本项目现接受issure反馈

### 📖 教程

- 🐳 教程：[Docker 部署](#-docker-运行)
  - [🔁 使用 WatchTowe 自动更新docker镜像并通知](#-使用watchtower自动更新docker镜像并通知)
- 📘 教程：[随时随地管理 subs-check 检测与订阅](#️-cloudflare-tunnel隧道映射外网访问)
  - [🔀 使用 `路径` 映射端口](#-使用路径映射端口)
  - [🌐 使用 `子域` 映射](#-使用子域映射端口)
- 📗 教程：[设置 `节点状态`、`版本更新`，`Geo地理数据库` 通知](#-通知渠道配置可选)
- 📙 教程：[订阅使用方法](#-订阅使用方法)
  - [🚀 通用订阅 (不带分流规则)](#-通用订阅-不带分流规则)
  - [🚀 Mihomo/Clash 订阅（带分流规则）](#-mihomoclash-订阅带分流规则)
  - [🚀 sing-box 订阅（带分流规则）](#-sing-box-订阅带分流规则)
- 📕 教程：[内置文件服务](#-内置文件服务)
  - [🔐 使用 `分享码` 分享)](#-使用-分享码-分享)
  - [🗂️ 无密码保护分享](#️-无密码保护分享)

> [!TIP]
>
> 功能更新频繁，请务必查看最新的 [配置文件示例](https://github.com/sinspired/subs-check/blob/main/config/config.example.yaml) 以获取最新功能支持。  

> [!NOTE]
>
> 查看新增功能及设置方法： [新增功能和性能优化详情](#-新增功能和性能优化详情)

## 📸 预览

![preview](https://raw.githubusercontent.com/sinspired/subs-check/main/doc/images/preview.png)  
![result](https://raw.githubusercontent.com/sinspired/subs-check/main/doc/images/results.png)

### ✨ 重新设计的 WebUI管理界面

![login](https://raw.githubusercontent.com/sinspired/subs-check/main/doc/images/login-white.png)
![WebUI](https://raw.githubusercontent.com/sinspired/subs-check/main/doc/images/WebUI.png)

### ⚡新增分享菜单项，自动生成singbox订阅，支持一键分享

|                                  |                                        |                                        |
| -------------------------------- | -------------------------------------- | -------------------------------------- |
|![sub-store](https://raw.githubusercontent.com/sinspired/subs-check/main/doc/images/sub-store.png) | ![shareMenu](https://raw.githubusercontent.com/sinspired/subs-check/main/doc/images/share-menu.png)  |  ![singbox](https://raw.githubusercontent.com/sinspired/subs-check/main/doc/images/sing-box.png)  |

|                                  |                                        |
| -------------------------------- | -------------------------------------- |
| ![tgram](https://raw.githubusercontent.com/sinspired/subs-check/main/doc/images/tgram.png) | ![dingtalk](https://raw.githubusercontent.com/sinspired/subs-check/main/doc/images/dingtalk.png) |

## ⭐ Star History

[![Stargazers over time](https://starchart.cc/sinspired/subs-check.svg?variant=adaptive)](https://starchart.cc/sinspired/subs-check)

## ⚖️ 免责声明

本工具仅供学习和研究使用，使用者应自行承担风险并遵守相关法律法规。