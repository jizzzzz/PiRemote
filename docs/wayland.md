---
title: Pi Remote on Wayland and X11
description: How Pi Remote behaves on Wayland and X11 — kernel uinput input injection on any display server, text clipboard with wl-clipboard, the X11 receive-only path, package install commands and troubleshooting.
---

# Wayland and X11

Pi Remote does not care which display server the Pi runs — with one exception: the clipboard.

## 🖱️ Input: the same everywhere

Keyboard, mouse, touchpad and wheel are injected through the kernel's `/dev/uinput`, so they do not
go through X11 or Wayland at all. That covers Wayland (any compositor), X11 and the console. See
[`pilink/uinput.py`](https://github.com/jizzzzz/pilink/blob/main/pilink/uinput.py) and the
[README](https://github.com/jizzzzz/pilink/blob/main/README.md).

## 📋 Clipboard

| Session | Direction | Needs |
| --- | --- | --- |
| Wayland | Both ways (PC → Pi and Pi → PC) | `wl-clipboard` (`wl-paste`, `wl-copy`) |
| X11 | PC → Pi only | `xclip` |

- **Wayland.** The receiver watches local copies with `wl-paste --watch` and sets the Pi's clipboard
  with `wl-copy`. It picks this path up when `WAYLAND_DISPLAY` is set and `wl-paste` is on `PATH`.
- **X11.** There is no watcher: the receive path only *sets* the Pi's clipboard, using
  `xclip -selection clipboard -in`. Text copied on the Pi is therefore never sent to Windows — that
  is how the X11 path is implemented, not a fault to fix. It is used when `DISPLAY` is set, `xclip`
  is on `PATH` and there is no Wayland session.
- **Text only**, up to 1 MiB of UTF-8, and only copies made while sharing is on are synced. The
  behaviour lives in [`pilink/desktop.py`](https://github.com/jizzzzz/pilink/blob/main/pilink/desktop.py);
  the wire rules are in
  [`docs/PROTOCOL.md`](https://github.com/jizzzzz/pilink/blob/main/docs/PROTOCOL.md) §7.2.

## 📦 Install wl-clipboard

Debian / Raspberry Pi OS:

```sh
sudo apt install wl-clipboard
```

Fedora:

```sh
sudo dnf install wl-clipboard
```

Arch:

```sh
sudo pacman -S wl-clipboard
```

On X11, install `xclip` instead (or as well) if it is missing — for example
`sudo apt install xclip`. If your distro names the package differently, use your distro's
`wl-clipboard` package; the tools the receiver looks for are `wl-paste` and `wl-copy`.

## 🔍 Which session am I on?

```sh
echo $XDG_SESSION_TYPE
```

Prints `wayland` or `x11`. `echo $WAYLAND_DISPLAY` and `echo $DISPLAY` show which side is set, which
is how the receiver chooses its clipboard path.

## 🛠 Troubleshooting

- **The clipboard does nothing.** Check that the tool is installed: `wl-paste --type text` should
  print the current clipboard on Wayland (`xclip -selection clipboard -out` on X11). Install
  `wl-clipboard`, then restart the user service so the daemon re-checks:
  `systemctl --user restart pilink` (or log out and back in).
- **Copying on the Pi does not reach Windows.** Expected on X11 — that direction only exists on
  Wayland. See the table above.
- **A copy made before sharing started never arrives.** Only copies made while sharing is on are
  synced; copy the text again.
- **Nothing is claimed about speed.** This page describes how the features behave on each display
  server; Pi Remote publishes no latency or throughput figures.
