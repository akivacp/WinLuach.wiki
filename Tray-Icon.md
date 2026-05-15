# Tray Icon

WinLuach places an icon in the Windows system tray (notification area) that displays the current Hebrew date at a glance — no need to open the application window.

---

## Hebrew Date Display

The tray icon renders the Hebrew date as a small image directly in the taskbar notification area. You can customize:

| Setting | Options |
|---------|---------|
| **Font** | Any installed Windows font |
| **Font size** | Relative to icon size |
| **Text color** | Any RGB color |
| **Background color** | Any RGB color |
| **Number style** | Hebrew letters (gematria) or Arabic numerals |

Configure these in **Options → Preferences → Tray Icon**.

---

## Tooltip

Hovering over the tray icon shows a tooltip with selected zmanim for today. You can choose which times appear in the tooltip:

- Sunrise
- Sof Zman Shema
- Sof Zman Tefilla
- Mincha Gedola
- Plag HaMincha
- Sunset
- Tzeit HaKochavim
- Candle lighting (when applicable)

Configure the tooltip contents in **Options → Preferences → Tray Icon → Tooltip**.

---

## Context Menu

Right-clicking the tray icon opens a context menu:

| Command | Action |
|---------|--------|
| Open WinLuach | Bring the main window to the foreground |
| About | Show the About dialog |
| Exit | Close WinLuach |

---

## Minimize to Tray

When **Minimize to Tray** is enabled, clicking the minimize button (or pressing `Win + Down`) hides the window completely — it does not appear on the taskbar. The tray icon remains. To restore the window, click the tray icon or right-click and choose **Open WinLuach**.

Enable via **Options → Minimize to Tray** or **Options → Preferences → Tray Icon**.

---

## Start Minimized

When **Start Minimized** is enabled, WinLuach launches directly to the tray without showing its window. This is useful when combined with **Start with Windows** for a background Hebrew date indicator that is always available.

Enable via **Options → Preferences → Tray Icon → Start minimized to tray**.

---

## Tray Icon Update Frequency

The tray icon automatically updates at midnight to show the new Hebrew date. If the tray icon appears stale (rare, e.g., after a DST change), reopen the application to force a refresh.
