<div align="center">

<img src="docs/logo.png" width="96" alt="Astrix VPN">

# Astrix VPN Windows 版

**快速、私密的 Windows 桌面 VPN——现代隧道协议、WFP Kill Switch，以及内置广告与跟踪器拦截。**

[![Latest Release](https://img.shields.io/github/v/release/zikzee632-hash/AstrixVPN-Windows?label=latest%20release&color=orange)](../../releases/latest)
[![Downloads](https://img.shields.io/github/downloads/zikzee632-hash/AstrixVPN-Windows/total?label=downloads&color=blue)](../../releases)
[![Platform](https://img.shields.io/badge/platform-Windows%2010%20%2F%2011-0078d4?logo=windows&logoColor=white)](#下载与安装)
[![License](https://img.shields.io/badge/license-Proprietary-lightgrey)](#)

### [⬇️ 下载安装程序](../../releases/latest)

[English](README.md) · [Русский](README.ru.md) · **中文**

</div>

<table align="center">
  <tr>
    <td align="center"><img src="docs/screens/home.png" alt="主页" width="320"></td>
    <td align="center"><img src="docs/screens/protocol.png" alt="协议与 DNS" width="320"></td>
    <td align="center"><img src="docs/screens/settings.png" alt="设置" width="320"></td>
  </tr>
</table>

---

## Astrix VPN 是什么？

Astrix VPN Windows 版是 Astrix VPN 手机应用的原生桌面配套应用，使用 Kotlin Compose Desktop 构建。两个版本共用同一账号，您的套餐、设备和使用情况会在手机与电脑之间同步跟随。您可以使用邮箱一次性验证码登录，或使用手机应用生成的一次性 **Login Code** 登录。

---

## 下载与安装

从[最新版本](../../releases/latest)下载安装程序：

| 文件 | 适合谁 |
|---|---|
| `Astrix-VPN-Setup-<version>-x64.exe` | **推荐** — 64 位 Windows 10 或 11 安装程序 |

> Releases 页面上的 `latest.yml` 文件是应用内置更新器使用的更新元数据，您无需手动下载它。

旧版本可在 [Releases 页面](../../releases)找到，但为了获得最新协议、问题修复和安全更新，建议使用最新版本。

### 安装

1. 从[最新版本](../../releases/latest)下载 **`Astrix-VPN-Setup-<version>-x64.exe`**。
2. 运行安装程序，并接受一次管理员权限提示。这是后台隧道助手服务和 Wintun 适配器所必需的。
3. 打开 **Astrix VPN**，登录账号，选择一个位置（或保持 **Auto**），然后点击 **Connect**。

**系统要求：** Windows 10 或 11（64 位），安装时需要管理员权限。

### 更新

Astrix VPN 通过内置的 GitHub Releases 更新器自动更新，支持 Stable 和 Beta 两个通道。您可以随时查看[最新版本](../../releases/latest)，了解最新版本及其更新日志。

---

## 功能

### 协议与 DNS

- **现代隧道协议** — WireGuard（默认）、HyperFlow、SecLink 和 OpenVPN (UDP / TCP)。
- **6 种 DNS 模式** — Google DNS（默认）、Cloudflare、Quad9、NextDNS、AdGuard 和 OpenDNS，以及服务器管理的自动加密。

### 连接

- **实时地图** — 矢量与瓦片地图，提供 Classic 和 Hexanautic 两种样式，并支持 Auto / Best Location 选择。
- **Kill Switch 与自动重连** — WFP Kill Switch 会在隧道断开时阻断流量，应用会自动恢复连接。

### 防护

- **NetGuard** — 在账号层面拦截广告、跟踪器、加密货币矿工和恶意软件，并提供实时统计。
- **服务器端安全** — 每台设备的密钥验证、服务器权威的套餐/标签执行、运行时完整性检查，以及服务器分配的只读头像。

### 体验

- **Glass 与 Tinted 外观** — Dark、Light 和 System 主题与地图配色相匹配，可折叠侧边栏，以及紧凑的 Docked 模式。
- **系统托盘集成** — 实时彩色状态指示（绿 / 琥珀 / 红）、快速 Connect/Disconnect 菜单、随 Windows 启动，以及启动时最小化。
- **自动更新** — 内置 GitHub Releases 更新器，支持 Stable 和 Beta 通道。

---

## 也提供 Android 版

您也在手机上使用 Astrix VPN 吗？请获取手机应用 [Astrix VPN Android 版](https://github.com/zikzee632-hash/AstrixVPN)——两个版本共用同一账号，您的套餐和设备会在电脑与手机之间同步跟随。

---

<div align="center">
<sub>© Astrix VPN</sub>
</div>
