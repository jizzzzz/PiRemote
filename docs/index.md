---
title: Pi Remote
description: Control a Raspberry Pi from Windows (keyboard, mouse, gestures, clipboard text and files) over an encrypted connection. Free Windows installer, no admin needed.
---
<script type="application/ld+json">
{"@context":"https://schema.org","@type":"SoftwareApplication","name":"Pi Remote","softwareVersion":"3.1.0","datePublished":"2026-12-04","applicationCategory":"UtilitiesApplication","operatingSystem":"Windows, Raspberry Pi OS","description":"Control a Raspberry Pi from a Windows PC: keyboard, mouse, gestures, clipboard text and files over an encrypted connection.","downloadUrl":"https://github.com/jizzzzz/PiRemote/releases/latest","codeRepository":"https://github.com/jizzzzz/PiRemote","license":"https://opensource.org/licenses/MIT","offers":{"@type":"Offer","price":"0","priceCurrency":"USD"},"author":{"@type":"Person","name":"jizzzzz","url":"https://github.com/jizzzzz"}}
</script>
<div align="center">

# 🍓 Pi Remote

**Control your Raspberry Pi from Windows: keyboard, mouse, gestures, text and files.**

[![Release](https://img.shields.io/github/v/release/jizzzzz/PiRemote?style=flat-square&color=c51a4a)](https://github.com/jizzzzz/PiRemote/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/jizzzzz/PiRemote/total?style=flat-square)](https://github.com/jizzzzz/PiRemote/releases)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow?style=flat-square)](https://github.com/jizzzzz/PiRemote/blob/main/LICENSE)
![Windows](https://img.shields.io/badge/Windows-0078D4?style=flat-square&logo=windows&logoColor=white)
![Raspberry Pi](https://img.shields.io/badge/Raspberry%20Pi-C51A4A?style=flat-square&logo=raspberrypi&logoColor=white)

**[⬇ Download PiRemote-Setup-3.1.0.exe](https://github.com/jizzzzz/PiRemote/releases/download/v3.1.0/PiRemote-Setup-3.1.0.exe)**

</div>

---

## ✨ What it does

Pi Remote has two parts that talk to each other over **PiLink**, its own encrypted protocol:

| Side | What you get |
| --- | --- |
| 🪟 **Windows** | Tray app (`PiLink.exe`) and a per-user installer. **No admin rights needed.** |
| 🍓 **Raspberry Pi** | `pilink` daemon, CLI, tray icon, settings window and panel button. Installs to `~/pilink`. |

**How PiLink works**

- **Encrypted UDP 4260:** keyboard, mouse, gestures and control
- **Encrypted TCP 4260:** long copied text and file transfers

The full protocol spec is in `docs/PiLink-Windows-spec.md` in the Windows source bundle.

## 🚀 Quick start

1. **Windows:** download and run [`PiRemote-Setup-3.1.0.exe`](https://github.com/jizzzzz/PiRemote/releases/download/v3.1.0/PiRemote-Setup-3.1.0.exe).
2. **Raspberry Pi:** restore the Pi source (below) and follow the `README.md` in the `pilink` repo. It installs `~/.local/bin/pilink` and the `pilink.service` user unit.

## 📦 Downloads

All files are on the [v3.1.0 release page](https://github.com/jizzzzz/PiRemote/releases/tag/v3.1.0).

| File | Description |
| --- | --- |
| `PiRemote-Setup-3.1.0.exe` | Windows installer (per user, no admin) |
| `PiRemote-3.1.0-both-sides.zip` | Everything: installer, both source bundles and this README |
| `pi-remote-windows-3.1.0.bundle` | Windows app source (HEAD `d796c9f`, tag `v3.1.0`) |
| `pilink-pi-0d58e6a.bundle` | Pi-side source (main `0d58e6a`) |

## 🛠 Build from source

Restore the git bundles:

```sh
git clone pi-remote-windows-3.1.0.bundle pi-remote-windows
git clone pilink-pi-0d58e6a.bundle pilink
```

Build the Windows app (needs VS 2022 Build Tools):

```powershell
.\build.ps1
```

## 🔐 Verify your download (SHA256)

```
ec4425190d2cc33e20a809c5d13187ebd36d322d8826104b72889a784fa72aea  pi-remote-windows-3.1.0.bundle
dbec73e1a0ad06c59f13d4f9a4b6141ac3a85601af9307b4e28ad8eda03963f1  pilink-pi-0d58e6a.bundle
287d9e1d7074f42401874104dd9af89c14ea477c507e66aab96adcc4316fde9f  PiRemote-Setup-3.1.0.exe
```

Check on Windows with `Get-FileHash <file>`. On Linux, use `sha256sum <file>`.

## 💬 Feedback

Found a bug or have an idea? [Open an issue](https://github.com/jizzzzz/PiRemote/issues/new/choose) or start a [discussion](https://github.com/jizzzzz/PiRemote/discussions). If Pi Remote is useful to you, a ⭐ helps other people find it.

## 📄 License

[MIT](https://github.com/jizzzzz/PiRemote/blob/main/LICENSE) © 2026 jizzzzz

---

<div align="center"><sub>v3.1.0 · released 4 Dec 2026 · made by <a href="https://github.com/jizzzzz">@jizzzzz</a></sub></div>
