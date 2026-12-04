# Pi Remote 3.1.0 — both sides

Pi Remote lets you control a Raspberry Pi from a Windows machine over [PiLink]:

- **Windows side** — tray app (`PiLink.exe`) + per-user installer.
- **Pi side** — `pilink` daemon, CLI, tray icon, Settings window and panel button (installs to `~/pilink`).

Everything talks over PiLink: encrypted **UDP 4260** (keyboard, mouse, gestures, control)
and encrypted **TCP 4260** streams (long copied text, files).
Spec: `docs/PiLink-Windows-spec.md` in the Windows bundle.

## Download

Grab the full package from the latest release, or from this repo:

| File | Description |
|---|---|
| `PiRemote-Setup-3.1.0.exe` | Windows installer (per user, **no admin** required) |
| `PiRemote-3.1.0-both-sides.zip` | Everything: installer + both source bundles + this README |
| `pi-remote-windows-3.1.0.bundle` | Windows app source (HEAD `d796c9f`, tag `v3.1.0`) |
| `pilink-pi-0d58e6a.bundle` | Pi-side source (main `0d58e6a`) |

## Restore the source

```sh
git clone pi-remote-windows-3.1.0.bundle pi-remote-windows
git clone pilink-pi-0d58e6a.bundle pilink
```

Build the Windows app (needs VS 2022 Build Tools):

```powershell
.\build.ps1
```

Pi side: see `README.md` in the `pilink` repo — it installs `~/.local/bin/pilink`
and the `pilink.service` user unit.

## SHA256

```
ec4425190d2cc33e20a809c5d13187ebd36d322d8826104b72889a784fa72aea  pi-remote-windows-3.1.0.bundle
dbec73e1a0ad06c59f13d4f9a4b6141ac3a85601af9307b4e28ad8eda03963f1  pilink-pi-0d58e6a.bundle
287d9e1d7074f42401874104dd9af89c14ea477c507e66aab96adcc4316fde9f  PiRemote-Setup-3.1.0.exe
```

_Released 4 Dec 2026._

[PiLink]: #
