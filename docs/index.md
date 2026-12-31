---
title: Pi Remote
description: Control a Raspberry Pi from Windows (keyboard, mouse, gestures, clipboard text and files) over an encrypted connection. Free Windows installer, no admin needed.
---
<script type="application/ld+json">
{"@context":"https://schema.org","@type":"SoftwareApplication","name":"Pi Remote","softwareVersion":"3.1.1","datePublished":"2026-12-31","applicationCategory":"UtilitiesApplication","operatingSystem":"Windows, Raspberry Pi OS","description":"Control a Raspberry Pi from a Windows PC: keyboard, mouse, gestures, clipboard text and files over an encrypted connection.","downloadUrl":"https://github.com/jizzzzz/PiRemote/releases/latest","codeRepository":"https://github.com/jizzzzz/PiRemote","license":"https://opensource.org/licenses/MIT","offers":{"@type":"Offer","price":"0","priceCurrency":"USD"},"author":{"@type":"Person","name":"jizzzzz","url":"https://github.com/jizzzzz"}}
</script>
<div align="center">

# 🍓 Pi Remote

**Control your Raspberry Pi from Windows: keyboard, mouse, gestures, text and files.**

[![Release](https://img.shields.io/github/v/release/jizzzzz/PiRemote?style=flat-square&color=c51a4a)](https://github.com/jizzzzz/PiRemote/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/jizzzzz/PiRemote/total?style=flat-square)](https://github.com/jizzzzz/PiRemote/releases)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow?style=flat-square)](https://github.com/jizzzzz/PiRemote/blob/main/LICENSE)
![Windows](https://img.shields.io/badge/Windows-0078D4?style=flat-square&logo=windows&logoColor=white)
![Raspberry Pi](https://img.shields.io/badge/Raspberry%20Pi-C51A4A?style=flat-square&logo=raspberrypi&logoColor=white)

**[⬇ Download PiRemote-Setup-3.1.1.exe](https://github.com/jizzzzz/PiRemote/releases/download/v3.1.1/PiRemote-Setup-3.1.1.exe)**

</div>

---

## ✨ What it does

Pi Remote has two parts that talk to each other over **PiLink**, its own encrypted protocol:

![How Pi Remote works: a Windows tray app sends keyboard, mouse, clipboard and files over one encrypted PiLink connection to a pilink service on the Raspberry Pi, which injects them into the Pi's own desktop](assets/how-it-works.svg)

*A Windows tray app sends keyboard, mouse, clipboard text and files over one encrypted PiLink connection; a pilink service on the Pi injects them into the Pi's own desktop.*

| Side | What you get |
| --- | --- |
| 🪟 **Windows** | Tray app and a per-user installer. **No admin rights needed.** |
| 🍓 **Raspberry Pi** | `pilink` daemon, CLI, tray icon, settings window and panel button. Installs to `~/.local/share/pilink`. |

**How PiLink works**

- **Encrypted UDP 4260:** keyboard, mouse, gestures and control
- **Encrypted TCP 4260:** long copied text and file transfers

The full protocol spec is in
[`docs/PiLink-Windows-spec.md`](https://github.com/jizzzzz/pi-remote-windows/blob/main/docs/PiLink-Windows-spec.md)
in the [Windows source repo](https://github.com/jizzzzz/pi-remote-windows); the Pi side's copy is
[`docs/PROTOCOL.md`](https://github.com/jizzzzz/pilink/blob/main/docs/PROTOCOL.md).

## 💡 Why Pi Remote

- **One encrypted link.** Discovery, pairing, input, clipboard and files all travel over PiLink on
  UDP/TCP 4260 — no HTTP port, no token, no SSH setup.
- **The real desktop, not a second session.** Input is injected into the Pi's own desktop through
  the kernel's uinput, so you watch the Pi's own screen: there is no VNC or RDP session to open.
- **No admin, no fixed IP.** The Windows installer is per-user (no administrator rights), and the
  Pi is found by key-based discovery, so its address can change at any time.

## 🧭 Learn more

- [Comparison](comparison.md) — how Pi Remote compares with keyboard-sharing, remote-desktop and
  file-transfer tools
- [Wayland and X11](wayland.md) — what changes between display servers, and how to install
  `wl-clipboard`
- [FAQ and troubleshooting](faq.md) — ports, pairing, received files, logs, uninstall and checksums
- [Press kit](press.md) — key facts, assets and wording guidance for writing about Pi Remote

## 🚀 Quick start

1. **Windows:** download and run [`PiRemote-Setup-3.1.1.exe`](https://github.com/jizzzzz/PiRemote/releases/download/v3.1.1/PiRemote-Setup-3.1.1.exe).
2. **Raspberry Pi:** clone the [pilink repo](https://github.com/jizzzzz/pilink) and run its installer:

   ```sh
   git clone https://github.com/jizzzzz/pilink && cd pilink && ./install.sh
   ```

   It installs `~/.local/bin/pilink` and the `pilink.service` user unit; see its
   [`README.md`](https://github.com/jizzzzz/pilink/blob/main/README.md) for options such as `--deps`.

## 📦 Downloads

The Windows installer is on the [v3.1.1 release page](https://github.com/jizzzzz/PiRemote/releases/tag/v3.1.1). The zip and source
bundles are on the [v3.1.0 release page](https://github.com/jizzzzz/PiRemote/releases/tag/v3.1.0): 3.1.1 only fixes the Windows installer.

| File | Description |
| --- | --- |
| `PiRemote-Setup-3.1.1.exe` | Windows installer (per user, no admin) |
| `PiRemote-3.1.0-both-sides.zip` | Version 3.1.0: installer, both source bundles and README |
| `pi-remote-windows-3.1.0.bundle` | Windows app source, frozen at v3.1.0 (bundle HEAD `d796c9f`) |
| `pilink-pi-0d58e6a.bundle` | Pi-side source, frozen snapshot (bundle HEAD `0d58e6a`) |

## 🛠 Build from source

Clone the two repositories:

```sh
git clone https://github.com/jizzzzz/pi-remote-windows
git clone https://github.com/jizzzzz/pilink
```

Build the Windows app (needs VS 2022 Build Tools):

```powershell
.\build.ps1
```

Install the Pi side with `./install.sh` (add `--deps` to install missing packages).

> The `.bundle` files on the release page are frozen v3.1.0 snapshots of those repos (the Windows
> bundle at tag `v3.1.0`, the Pi bundle at a pinned commit), kept so the release can be rebuilt
> exactly. The GitHub repositories may have moved on since.

## 🔐 Verify your download (SHA256)

```
ec4425190d2cc33e20a809c5d13187ebd36d322d8826104b72889a784fa72aea  pi-remote-windows-3.1.0.bundle
dbec73e1a0ad06c59f13d4f9a4b6141ac3a85601af9307b4e28ad8eda03963f1  pilink-pi-0d58e6a.bundle
c0f50569a46894c8743274222afac2db309ef9b3d5e0305c28d03deba4fe8b5a  PiRemote-Setup-3.1.1.exe
```

Check on Windows with `Get-FileHash <file>`. On Linux, use `sha256sum <file>`.

## 💬 Feedback

Found a bug or have an idea? [Open an issue](https://github.com/jizzzzz/PiRemote/issues/new/choose) or start a [discussion](https://github.com/jizzzzz/PiRemote/discussions). Feedback is welcome either way.

## 📄 License

[MIT](https://github.com/jizzzzz/PiRemote/blob/main/LICENSE) © 2026 jizzzzz

---

<div align="center"><sub>v3.1.1 · released 31 Dec 2026 · made by <a href="https://github.com/jizzzzz">@jizzzzz</a></sub></div>
