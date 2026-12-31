---
title: Pi Remote press kit
description: Press kit for Pi Remote — key facts, assets, links and wording guidance for writing about the Windows tray app and Linux receiver that drive a Raspberry Pi's own desktop with the PC's keyboard, mouse, clipboard and files.
---

# Press kit

## ℹ️ About Pi Remote

Pi Remote is a Windows tray app plus a Linux/Pi receiver (`pilink`) that sends the PC's keyboard,
mouse and touchpad input into the Raspberry Pi's own desktop session. It also syncs text clipboard
and moves files in both directions, over one encrypted local link (PiLink, UDP/TCP 4260) with
key-based pairing.

It is not a remote desktop: no VNC or RDP client, no video streaming and no second session on the
Pi. Nothing needs administrator rights on Windows, and the connection follows the device's key
rather than its address, so no fixed IP is required.

## 📋 At a glance

| Field | Value |
| --- | --- |
| Name | Pi Remote |
| Version | 3.1.1 |
| Released | 31 December 2026 |
| License | MIT |
| PC side | Windows |
| Pi side | Linux with `/dev/uinput` |
| Transport | PiLink over UDP/TCP 4260, encrypted, key-based pairing |
| Price | Free |

## ✅ What it does / what it does not do

**What it does**

- Shares the PC's keyboard, mouse and touchpad input with the Pi's own desktop, injected through the
  kernel's `/dev/uinput`.
- Syncs text clipboard and moves files in both directions over one encrypted PiLink connection.
- Finds and pairs the Pi by key — no fixed IP, no administrator rights on Windows.

**What it does not do**

- The PC client is Windows-only; there is no Linux or macOS client today.
- The clipboard is text only — two-way on Wayland with `wl-clipboard`, PC-to-Pi only on X11.
- It shares input; it does not stream the screen.
- The Pi side needs Linux with `/dev/uinput`.

## 🖼️ Assets

- [Social card](https://jizzzzz.github.io/PiRemote/assets/og.png) — 1200x630 PNG for link previews
  and posts.
- [How it works diagram](https://jizzzzz.github.io/PiRemote/assets/how-it-works.svg) — SVG of the
  Windows tray app, the PiLink connection and the `pilink` receiver on the Pi.
- [How it works diagram, PNG](https://jizzzzz.github.io/PiRemote/assets/how-it-works.png) —
  the same diagram as a 2400x1120 PNG for sites that do not accept SVG uploads.

## 🔗 Links

- [Site](https://jizzzzz.github.io/PiRemote/)
- [Repository](https://github.com/jizzzzz/PiRemote)
- [Pi source](https://github.com/jizzzzz/pilink)
- [Windows source](https://github.com/jizzzzz/pi-remote-windows)
- [v3.1.1 release](https://github.com/jizzzzz/PiRemote/releases/tag/v3.1.1)
- [Comparison](comparison.md) — how Pi Remote compares with keyboard-sharing, remote-desktop and
  file-transfer tools

## ✍️ How to describe it

- Call it an input-sharing / keyboard-mouse-sharing tool, not a remote desktop.
- Say "the Pi's own desktop session", not "a VNC session".
- The PC client is Windows-only.
- Do not quote performance figures — no speed or responsiveness numbers.

## 📬 Contact

Questions and corrections go to
[GitHub Discussions](https://github.com/jizzzzz/PiRemote/discussions); reproducible bugs go to
[Issues](https://github.com/jizzzzz/PiRemote/issues).
