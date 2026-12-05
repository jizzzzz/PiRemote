---
title: Pi Remote FAQ and troubleshooting
description: Answers about Pi Remote — administrator rights, fixed IP addresses, ports, pairing and fingerprints, received-file folders, clipboard limits, Wayland and X11, logs, uninstalling, other clients and download checksums.
---

# FAQ and troubleshooting

## ❓ Questions

### Do I need administrator rights on Windows?

No. The installer is per-user: it installs to `%LOCALAPPDATA%\Programs\Pi Remote`, adds Start menu
and sign-in shortcuts and an Apps & features entry, without asking for elevation. Windows Firewall
may still ask about PiLink the first time it runs — allow it on Private networks (or run the setup
once as administrator to pre-add the rule). On the Pi, `install.sh` uses sudo only for a udev rule,
and only if your user cannot already create virtual input devices.

### Do I need a fixed IP address?

No. The PC finds the Pi by discovery — IPv6 link-local multicast and IPv4 broadcast on port 4260 —
and recognises it by key: the connection follows the device's key, not its IP, so addresses can
change at any time. Each side keeps talking to the source address of the last authenticated packet,
so an address change is picked up automatically.

### Which ports does it use?

Everything on the Pi uses **port 4260**: UDP for discovery, pairing, input and control, TCP for
clipboard and file data. The PC opens both connections itself. If a firewall runs on the Pi, allow
the port, for example:

```sh
sudo ufw allow 4260
```

or with firewalld:

```sh
sudo firewall-cmd --permanent --add-port=4260/udp --add-port=4260/tcp && sudo firewall-cmd --reload
```

Windows Firewall may ask about PiLink (UDP 4260, Private networks) the first time it runs.

### What is pairing?

The Pi shows a 4-digit code; you type it on the PC; both screens then show the same fingerprint —
16 hex digits in four groups, for example `7F3A-92C1-0B8E-D45F` — and you press **Matches** on both.
Nothing is saved unless both sides confirm.

Under the hood, as described in
[`docs/PROTOCOL.md`](https://github.com/jizzzzz/pilink/blob/main/docs/PROTOCOL.md): each side has an
Ed25519 identity key generated on first run, pairing proves the 4-digit code and derives keys from
an X25519 exchange, and every session after that starts with a mutual Ed25519 handshake. Traffic is
encrypted with ChaCha20-Poly1305 with replay protection, and keys rotate every 2 minutes. The
receiver is silent to anything it has not paired with, and three wrong codes lock pairing for
60 seconds. Pairing is open by itself while no PC is paired; afterwards `pilink pair` opens it for
2 minutes.

### Where do received files go?

- **Pi:** the download directory plus `PiLink` — `xdg-user-dir DOWNLOAD`/`PiLink`, which falls back
  to `~/Downloads/PiLink`. Incoming names are stripped of directories, control characters and
  leading dots, and made unique, so nothing is overwritten.
- **Windows:** `Downloads\Pi Remote` by default, changeable in Settings → File transfer. Existing
  files are never overwritten (`name (2).ext`).

### Can I copy images?

No — the clipboard syncs **text only** (UTF-8, up to 1 MiB). Bigger copies stay local on the machine
you copied them on. See [Wayland and X11](wayland.md) for which direction runs on each display
server.

### Does it work on Wayland and X11?

Input does: it is injected through the kernel's `/dev/uinput`, so it is not tied to a display
server. Clipboard differs — both directions on Wayland with `wl-clipboard` installed, PC → Pi only
on X11. See [Wayland and X11](wayland.md).

### Where are the logs?

- **Pi:** `journalctl --user-unit pilink`. Pairings, wrong codes and rejected handshakes are
  logged; keystrokes never are.
- **Windows:** `%APPDATA%\PiRemote\` — `pilink.log`, `pilink-tray.log` and `transfer.log`. The
  tray's About page lists the folders.

### How do I uninstall it?

- **Pi:** run `./uninstall.sh` from a clone of the
  [pilink repo](https://github.com/jizzzzz/pilink). Add `--purge` to also delete keys and pairings.
- **Windows:** Settings → Apps → Installed apps → Pi Remote, or
  `Uninstall.exe /uninstall [/S] [/purge]` in the install folder. Settings and pairing in
  `%APPDATA%\PiRemote` are kept unless you add `/purge`.

### Is there a mobile client or another platform's client?

None is shipped. The wire protocol is published in
[`docs/PROTOCOL.md`](https://github.com/jizzzzz/pilink/blob/main/docs/PROTOCOL.md) with known-answer
test vectors in `docs/test-vectors.json`, and `pilink/client.py` is a reference PC-side
implementation, so anyone can implement a client from the protocol document and the vectors. The
Windows client is Pi Remote.

### How do I verify the download?

Each release file has a SHA256 checksum in the
[SHA256 block on the home page](index.md) and on the
[v3.1.0 release page](https://github.com/jizzzzz/PiRemote/releases/tag/v3.1.0). Compare it with
`Get-FileHash <file>` on Windows or `sha256sum <file>` on Linux.

### Where do I ask a question or report a bug?

Ask setup questions in
[GitHub Discussions](https://github.com/jizzzzz/PiRemote/discussions), and file reproducible bugs in
[Issues](https://github.com/jizzzzz/PiRemote/issues). The discussion also lists what feedback is
most useful right now.
