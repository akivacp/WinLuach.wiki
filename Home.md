# WinLuach

**WinLuach** is a feature-rich Hebrew/Gregorian dual calendar application for Windows. It provides a synchronized month-grid view of both the civil and Hebrew calendars, comprehensive halachic (Jewish law) time calculations, holiday and Torah portion display, daily learning cycle tracking, personal event management, and a fully customizable system tray icon showing the Hebrew date.

![WinLuach Screenshot](https://github.com/akivacp/WinLuach/raw/master/WinLuachScreenShot.png)


---

## Quick Links

| Topic | Description |
|-------|-------------|
| [Installation](Installation) | Download, install, and first-run setup |
| [Features Overview](Features) | High-level summary of all features |
| [Calendar Views](Calendar-Views) | Month grid, Hebrew/Gregorian toggle, navigation |
| [Zmanim (Halachic Times)](Zmanim) | Prayer times, opinions, location setup |
| [Holidays & Observances](Holidays-and-Observances) | Holiday display, color coding, Israel/Diaspora |
| [Daily Learning Cycles](Daily-Learning-Cycles) | Daf Yomi, Yerushalmi, Mishna Yomit, and more |
| [Personal Events](Personal-Events) | Birthdays, anniversaries, yahrzeits, custom events |
| [Web Calendar Integration](Web-Calendar-Integration) | ICS feed subscriptions |
| [Notifications](Notifications) | Reminders for events, zmanim, holidays |
| [Locations](Locations) | Built-in city database and custom locations |
| [Settings & Configuration](Settings-and-Configuration) | All preferences, colors, fonts, and layout |
| [Tray Icon](Tray-Icon) | Hebrew date in the taskbar, tooltip zmanim |
| [Printing](Printing) | Print monthly calendars and zmanim tables |
| [Building from Source](Building-from-Source) | Visual Studio setup and build instructions |
| [Architecture](Architecture) | Codebase structure for contributors |

---

## At a Glance

- **Platform:** Windows 10/11 (x86 and x64)
- **Language:** C++ / MFC (no runtime dependencies)
- **Version:** 0.8.39
- **License:** [MIT](https://github.com/akivacp/WinLuach/raw/master/LICENSE)

### Core Capabilities

- Synchronized Hebrew and Gregorian month-grid calendar
- Halachic time calculations (zmanim) for 120+ world cities
- Supports GRA, Magen Avraham 72-min, and MA 90-min halachic opinions
- Full holiday and parasha (Torah portion) detection, including Israel/Diaspora differences
- Five daily learning cycles: Daf Yomi, Yerushalmi, Mishna Yomit, Halacha Yomit, Tanach Yomi
- Personal event tracking with Hebrew or Gregorian recurrence
- ICS web calendar subscriptions
- Tray icon with Hebrew date (customizable font, color, number style)
- Print monthly calendars with zmanim
- Fully customizable colors, fonts, and layout
- All settings saved to `%APPDATA%\WinLuach\`
