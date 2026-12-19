<div align="center">

<img src="docs/logo.png" width="96" alt="Astrix VPN">

# Astrix VPN for Windows

**A fast, private desktop VPN for Windows — modern tunnel protocols, a WFP kill switch, and built-in ad & tracker blocking.**

[![Latest Release](https://img.shields.io/github/v/release/zikzee632-hash/AstrixVPN-Windows?label=latest%20release&color=orange)](../../releases/latest)
[![Downloads](https://img.shields.io/github/downloads/zikzee632-hash/AstrixVPN-Windows/total?label=downloads&color=blue)](../../releases)
[![Platform](https://img.shields.io/badge/platform-Windows%2010%20%2F%2011-0078d4?logo=windows&logoColor=white)](#download--install)
[![License](https://img.shields.io/badge/license-Proprietary-lightgrey)](#)

### [⬇️ Download the installer](../../releases/latest)

**English** · [Русский](README.ru.md) · [中文](README.zh-CN.md)

</div>

<table align="center">
  <tr>
    <td align="center"><img src="docs/screens/home.png" alt="Home" width="320"></td>
    <td align="center"><img src="docs/screens/protocol.png" alt="Protocol & DNS" width="320"></td>
    <td align="center"><img src="docs/screens/settings.png" alt="Settings" width="320"></td>
  </tr>
</table>

---

## What is Astrix VPN?

Astrix VPN for Windows is the native desktop companion to the Astrix VPN mobile app, built with Kotlin Compose Desktop. It shares the same account, so your plan, devices, and usage follow you between your phone and your PC. Sign in with your email OTP or with a one-time **Login Code** generated in the mobile app.

---

## Download & install

Download the installer from the [latest release](../../releases/latest):

| File | Who it's for |
|---|---|
| `Astrix-VPN-Setup-<version>-x64.exe` | **Recommended** — 64-bit Windows 10 or 11 installer |

> The `latest.yml` file on the Releases page is update metadata used by the app's built-in updater — you do not need to download it manually.

Older versions are available on the [Releases page](../../releases), but the latest release is recommended for the newest protocols, fixes, and security updates.

### Install

1. Download **`Astrix-VPN-Setup-<version>-x64.exe`** from the [latest release](../../releases/latest).
2. Run the installer and accept the administrator prompt once. It is required for the background tunnel helper service and the Wintun adapter.
3. Open **Astrix VPN**, sign in, pick a location (or leave **Auto** selected), and click **Connect**.

**Requirements:** Windows 10 or 11 (64-bit), with administrator access for installation.

### Updates

Astrix VPN updates itself through the built-in GitHub Releases updater, with Stable and Beta channels. You can always check the [latest release](../../releases/latest) for the newest version and its changelog.

---

## Features

### Protocols & DNS

- **Modern tunnel protocols** — WireGuard (default), HyperFlow, SecLink, and OpenVPN (UDP / TCP).
- **6 DNS modes** — Google DNS (default), Cloudflare, Quad9, NextDNS, AdGuard, and OpenDNS, plus server-managed automatic encryption.

### Connection

- **Live map** — Vector & tile map with Classic and Hexanautic styles, and Auto / Best Location selection.
- **Kill switch & auto-reconnect** — A WFP kill switch blocks traffic if the tunnel drops, and the app restores the connection automatically.

### Protection

- **NetGuard** — Account-wide blocking of ads, trackers, crypto miners, and malware, with live stats.
- **Server-side security** — Per-device secret verification, server-authoritative plan/tag enforcement, runtime integrity checks, and read-only server-assigned avatars.

### Experience

- **Glass & Tinted appearance** — Dark, Light, and System themes matched to the map palette, a collapsible sidebar, and a compact Docked mode.
- **System Tray integration** — Live colored status indicator (green / amber / red), quick Connect/Disconnect menu, Start with Windows, and Start minimized.
- **Automatic updates** — Built-in GitHub Releases updater supporting Stable and Beta channels.

---

## Also available for Android

Using Astrix VPN on your phone as well? Get the mobile app from [Astrix VPN for Android](https://github.com/zikzee632-hash/AstrixVPN) — it shares the same account, so your plan and devices follow you between PC and phone.

---

<div align="center">
<sub>© Astrix VPN</sub>
</div>
