<div align="center">

# 🍓 Pi Remote

**Control your Raspberry Pi from Windows: keyboard, mouse, gestures, text and files.**

[![Release](https://img.shields.io/github/v/release/jizzzzz/PiRemote?style=flat-square&color=c51a4a)](https://github.com/jizzzzz/PiRemote/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/jizzzzz/PiRemote/total?style=flat-square)](https://github.com/jizzzzz/PiRemote/releases)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow?style=flat-square)](LICENSE)
![Windows](https://img.shields.io/badge/Windows-0078D4?style=flat-square&logo=windows&logoColor=white)
![Raspberry Pi](https://img.shields.io/badge/Raspberry%20Pi-C51A4A?style=flat-square&logo=raspberrypi&logoColor=white)

**[⬇ Download PiRemote-Setup-3.1.1.exe](https://github.com/jizzzzz/PiRemote/releases/download/v3.1.1/PiRemote-Setup-3.1.1.exe)**

</div>

---

![Animation: the pointer leaves the Windows PC's screen, continues on the Raspberry Pi, and typing goes to the Pi's terminal](docs/assets/demo.gif)

*Illustration of how sharing works, not a screen recording.*

## ✨ What it does

Pi Remote has two parts that talk to each other over **PiLink**, its own encrypted protocol:

![How Pi Remote works: a Windows tray app sends keyboard, mouse, clipboard and files over one encrypted PiLink connection to a pilink service on the Raspberry Pi, which injects them into the Pi's own desktop](docs/assets/how-it-works.svg)

*A Windows tray app sends keyboard, mouse, clipboard text and files over one encrypted PiLink connection; a pilink service on the Pi injects them into the Pi's own desktop.*

| Side | What you get |
| --- | --- |
| 🪟 **Windows** | Tray app (`PiLink.exe`) and a per-user installer. **No admin rights needed.** |
| 🍓 **Raspberry Pi** | `pilink` daemon, CLI, tray icon, settings window and panel button. Installs to `~/.local/share/pilink`. |

**How PiLink works**

- **Encrypted UDP 4260:** keyboard, mouse, gestures and control
- **Encrypted TCP 4260:** long copied text and file transfers

The full protocol spec is in `docs/PiLink-Windows-spec.md` in the [Windows source repo](https://github.com/jizzzzz/pi-remote-windows).

## 🚀 Quick start

1. **Windows:** download and run [`PiRemote-Setup-3.1.1.exe`](https://github.com/jizzzzz/PiRemote/releases/download/v3.1.1/PiRemote-Setup-3.1.1.exe).
2. **Raspberry Pi:** install the Pi daemon from
   [jizzzzz/pilink](https://github.com/jizzzzz/pilink):

   ```sh
   git clone https://github.com/jizzzzz/pilink && cd pilink && ./install.sh
   ```

   Or follow that repo's `README.md`. It installs `~/.local/bin/pilink` and the `pilink.service`
   user unit.

## 📦 Downloads

The Windows installer is on the [v3.1.1 release page](https://github.com/jizzzzz/PiRemote/releases/tag/v3.1.1). The zip and source
bundles are on the [v3.1.0 release page](https://github.com/jizzzzz/PiRemote/releases/tag/v3.1.0): 3.1.1 only fixes the Windows installer.

Source is browsable at [jizzzzz/pi-remote-windows](https://github.com/jizzzzz/pi-remote-windows)
and [jizzzzz/pilink](https://github.com/jizzzzz/pilink); the bundles below are frozen v3.1.0
snapshots kept for offline builds and SHA256 verification.

| File | Description |
| --- | --- |
| `PiRemote-Setup-3.1.1.exe` | Windows installer (per user, no admin) |
| `PiRemote-3.1.0-both-sides.zip` | Version 3.1.0: installer, both source bundles and README |
| `pi-remote-windows-3.1.0.bundle` | Windows app source, frozen at v3.1.0 (bundle HEAD `d796c9f`) |
| `pilink-pi-0d58e6a.bundle` | Pi-side source, frozen snapshot (bundle HEAD `0d58e6a`) |

## 🛠 Build from source

Clone the repos:

```sh
git clone https://github.com/jizzzzz/pi-remote-windows
git clone https://github.com/jizzzzz/pilink
```

The release bundles are the exact v3.1.0 snapshots; the repos above track current `main`.

Build the Windows app (needs VS 2022 Build Tools):

```powershell
.\build.ps1
```

## 🔐 Verify your download (SHA256)

```
ec4425190d2cc33e20a809c5d13187ebd36d322d8826104b72889a784fa72aea  pi-remote-windows-3.1.0.bundle
dbec73e1a0ad06c59f13d4f9a4b6141ac3a85601af9307b4e28ad8eda03963f1  pilink-pi-0d58e6a.bundle
c0f50569a46894c8743274222afac2db309ef9b3d5e0305c28d03deba4fe8b5a  PiRemote-Setup-3.1.1.exe
```

Check on Windows with `Get-FileHash <file>`. On Linux, use `sha256sum <file>`.

## 💬 Feedback

Found a bug or have an idea? [Open an issue](https://github.com/jizzzzz/PiRemote/issues/new/choose) or start a [discussion](https://github.com/jizzzzz/PiRemote/discussions). Feedback is welcome either way.

Writing about Pi Remote? The [press kit](https://jizzzzz.github.io/PiRemote/press.html) has key facts, assets and wording guidance.

## 📄 License

[MIT](LICENSE) © 2026 jizzzzz

---

<div align="center"><sub>v3.1.1 · released 31 Dec 2026 · made by <a href="https://github.com/jizzzzz">@jizzzzz</a></sub></div>
