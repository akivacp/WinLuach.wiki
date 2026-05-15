# Installation

## Requirements

| Requirement | Details |
|-------------|---------|
| Operating System | Windows 10 or Windows 11 |
| Architecture | x86 (32-bit) or x64 (64-bit) |
| Runtime | None — fully self-contained executable |
| Disk Space | ~5 MB |

---

## Installing from a Release

1. Go to the [Releases page](../../releases) on GitHub.
2. Download the latest `WinLuach-Setup.exe` (or the portable `.zip`).
3. Run the installer and follow the on-screen prompts, or extract the zip to any folder.
4. Launch `WinLuach.exe`.

On first launch WinLuach creates its data folder at:

```
%APPDATA%\WinLuach\
```

This folder stores your settings, custom locations, and personal events. It is never modified by updates.

---

## First-Run Setup

When you run WinLuach for the first time, the app opens to today's date using **New York City** as the default location. To configure your location:

1. Open **Options → Location** (or click the location button in the toolbar).
2. Browse the built-in list of 120+ cities, or add a custom location.
3. Click **OK** — all zmanim update immediately.

See [Locations](Locations) for full details.

---

## Desktop & Taskbar Integration

### Pin to Taskbar
- Select **File → Pin to Taskbar** to add a permanent taskbar button.

### Start with Windows
- Select **File → Start with Windows** to register WinLuach in the Windows startup registry key (`HKCU\Software\Microsoft\Windows\CurrentVersion\Run`).

### Minimize to Tray
- Select **Options → Minimize to Tray** to have the window hide to the system tray instead of the taskbar when minimized.

See [Tray Icon](Tray-Icon) for customization options.

---

## Uninstalling

If you used the installer, uninstall via **Settings → Apps** in Windows.

For the portable version, delete the application folder. To also remove user data:

```
%APPDATA%\WinLuach\
```

---

## Building from Source

See [Building from Source](Building-from-Source).
