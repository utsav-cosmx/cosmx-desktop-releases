# cosmx desktop: downloads

Installers for Golu, the cosmx desktop companion, for Mac and Windows. This repo holds only the installers and the update file. The code lives in a separate private repo.

## Install

Go to [Releases](../../releases/latest) and download the file for your computer.

### Mac (macOS 11 or later, Apple Silicon and Intel)

1. Open `cosmx_<version>_universal.dmg` and drag cosmx into Applications.
2. The first time, right-click cosmx in Applications and choose Open, then Open again.
3. On macOS 15 and later, if there is no Open button: try to open cosmx once, then go to System Settings, Privacy and Security, and click Open Anyway next to cosmx.

You only do this once. The app is not yet notarised by Apple, which is why macOS asks.

### Windows 10 and 11

1. Run `cosmx_<version>_x64-setup.exe`. It installs for your user only and needs no admin rights.
2. If a blue "Windows protected your PC" box appears, click More info, then Run anyway.

## Using Golu

- Golu sits in the bottom-right corner. Click to talk, double-click to open the full chat, right-click for everything else.
- Sign in with the same account you use on ci2.cosmx.app. If you don't have access yet, use Request access on the start page.
- Drag Golu anywhere. Hide it for 1 hour, until tomorrow, or until you press Ctrl + Shift + Space (Cmd + Shift + Space on Mac).
- Updates arrive by themselves. Golu asks before restarting.

## How updates work

```mermaid
flowchart LR
  Build["Private repo<br/>build and install tests"] -- "on main" --> Rel["This repo<br/>Release v&lt;version&gt;"]
  Rel --> J["latest.json<br/>version, links, signatures"]
  App["Golu on a laptop"] -- "checks 20 s after start<br/>and from the menu" --> J
  App -- "downloads, checks the signature,<br/>asks, restarts" --> Rel
```

Every update is signed. Installed apps refuse any file that was not signed by the cosmx build.

## Files in each release

| File | For |
|---|---|
| `cosmx_<version>_universal.dmg` | Mac installer |
| `cosmx_<version>_x64-setup.exe` | Windows installer |
| `cosmx.app.tar.gz` and `.sig` | Mac auto-update |
| `cosmx_<version>_x64-setup.exe.sig` | Windows auto-update signature |
| `latest.json` | Tells installed apps about the newest version |
