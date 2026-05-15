# Settings & Configuration

All user preferences are stored in `%APPDATA%\WinLuach\settings.json` and loaded automatically on startup. Open the preferences dialog at **Options → Preferences** (or press `Ctrl+,`).

---

## Display Tab

| Setting | Description |
|---------|-------------|
| **Time format** | 12-hour (AM/PM) or 24-hour |
| **Israel / Diaspora** | Affects second-day Yom Tov and parasha alignment |
| **Primary calendar** | Which calendar (Hebrew or civil) drives month navigation |
| **Haftara tradition** | Ashkenazi, Eidot Mizrach (Sephardi), Italian, or Yemenite |
| **Font size** | Small, Medium, or Large — applies to the calendar grid |
| **Hebrew number style** | Geresh / Gershayim notation options |
| **Show candle lighting in cells** | Display candle lighting time in Erev Shabbat/Yom Tov cells |
| **Show Havdalah in cells** | Display Motzaei Shabbat time in cells |

---

## Zmanim Tab

| Setting | Description |
|---------|-------------|
| **Halachic opinion** | GRA, MA 72 min (fixed or proportional), MA 90 min (fixed or proportional) |
| **Custom Alot** | Override the default dawn calculation (degrees or minutes) |
| **Custom Misheyakir** | Override the tallit/tefillin time |
| **Custom Sof Zman Shema** | Override latest Shema time |
| **Custom Sof Zman Tefilla** | Override latest Tefilla time |
| **Custom Tzeit** | Override nightfall (degrees, minutes, or R"T 50 min) |
| **Zmanim bar rows** | Select which zmanim appear in the bottom panel |

---

## Learning Tab

| Setting | Description |
|---------|-------------|
| **Daf Yomi** | Enable/disable |
| **Yerushalmi** | Enable/disable |
| **Mishna Yomit** | Enable/disable |
| **Halacha Yomit** | Enable/disable |
| **Tanach Yomi** | Enable/disable |

---

## Notifications Tab

See [Notifications](Notifications) for full details.

| Sub-tab | Content |
|---------|---------|
| General | Notification type (toast / dialog / both), master enable/disable |
| Personal Events | Default days-in-advance |
| Web Calendar | Default days-in-advance |
| Zmanim | Per-zman enable and lead time |
| Sefirah | Omer reminder time |
| Moadim | Holiday advance notice |
| Parasha | Day and time for weekly parasha notification |

---

## Colors Tab

WinLuach offers granular color control for every calendar element:

| Element | Default Color |
|---------|--------------|
| Normal cell background | White |
| Other-month cell | Light gray |
| Today | Pale gold |
| Shabbat | Light green |
| Yom Tov | Light orange |
| Rosh Chodesh | Light blue |
| Chol HaMoed | Light peach |
| Fast day | Light purple |
| Header background | Dark blue |
| Header text | White |
| Zmanim panel background | Cream |
| Sidebar background | Light lavender |
| Selected cell border | Configurable |
| Holiday text | Configurable |
| Regular date text | Configurable |
| Weekend date text | Configurable |

Click any color swatch to open the Windows color picker.  
Click **Reset Defaults** to restore all colors at once.

---

## Tray Icon Tab

| Setting | Description |
|---------|-------------|
| **Font** | Typeface and size for the Hebrew date in the tray |
| **Text color** | Color of the Hebrew date digits |
| **Background color** | Tray icon background |
| **Number style** | Gematria (Hebrew letters) or Arabic numerals |
| **Tooltip** | Which zmanim to show in the tray icon tooltip |
| **Minimize to tray** | Hide to tray instead of taskbar on minimize |
| **Start minimized** | Launch minimized to the system tray |

---

## Countdown Clock Tab

Customize the appearance of the countdown clock shown for upcoming events or zmanim:

| Setting | Description |
|---------|-------------|
| **Font** | Typeface and weight |
| **Text color** | Clock digit color |
| **Background** | Clock panel background color |

---

## Print Defaults Tab

| Setting | Description |
|---------|-------------|
| **Orientation** | Portrait or Landscape |
| **Margins** | Top, bottom, left, right (in millimeters) |
| **Default range** | Current month, current year, next 12 months |
| **Zmanim columns** | Which zmanim columns to include in print |
| **Show footer** | Toggle page footer with date range |
| **Two-column layout** | Print two months side by side |

---

## Window & Layout

These settings are saved automatically — no need to open preferences:

| Setting | How to change |
|---------|--------------|
| Window size and position | Drag and resize the main window |
| Sidebar width | Drag the vertical splitter |
| Zmanim panel height | Drag the horizontal splitter |
| Sidebar section visibility | Click the × button on any sidebar section header |

---

## Data Files

All data files live in `%APPDATA%\WinLuach\`:

| File | Contents |
|------|---------|
| `settings.json` | All preferences |
| `events.json` | Personal events |
| `locations.json` | Custom locations |
| `*.ics` | Cached web calendar data |

These files are plain JSON (or standard ICS) and can be inspected or edited with any text editor. Back them up via **File → Backup** or by copying the folder directly.
