# Architecture

WinLuach is a classic Windows MFC application organized into three clear layers: **calculation engines**, **data/settings**, and **UI**. The calculation engines have no dependencies on any UI code, making them independently testable and reusable.

---

## Layer Overview

```
┌─────────────────────────────────────────────────────┐
│                      UI Layer                       │
│  CMainFrame  CCalendarView  CSidebarPanel           │
│  CZmanimPanel  COptionsDlg  CLocationDlg            │
│  CCalPrintDlg  CWinLuachApp                         │
├─────────────────────────────────────────────────────┤
│               Data / Settings Layer                 │
│  AppSettings  LocationDB  EventList  WebCalendar    │
├─────────────────────────────────────────────────────┤
│             Calculation Engine Layer                │
│  HebrewDate  HolidayEngine  Zmanim  Location        │
└─────────────────────────────────────────────────────┘
```

---

## Calculation Engine Layer

These modules are pure computation — no MFC, no window handles, no global state (except the LocationDB singleton).

### `HebrewDate.h/cpp`

The core date math module.

- Converts between Gregorian and Hebrew dates via the **Julian Day Number (JDN)** as a common bridge.
- Implements full Hebrew calendar arithmetic:
  - 19-year Metonic cycle for leap years
  - Month length determination (Cheshvan and Kislev can vary)
  - Three Hebrew year types: Chaser (deficient), Kesidra (regular), Shalem (complete)
- Provides day-of-week calculations for any date.
- Hebrew months are numbered 1 (Tishrei) through 13 (Adar II in leap years).

**Key types:**
```cpp
struct HebrewDate { int year, month, day; };
struct GregorianDate { int year, month, day; };
```

**Key functions:**
```cpp
HebrewDate   GregorianToHebrew(GregorianDate);
GregorianDate HebrewToGregorian(HebrewDate);
int           DayOfWeek(GregorianDate);   // 0=Sun … 6=Sat
```

---

### `HolidayEngine.h/cpp`

Calculates all Jewish observances for any Hebrew date.

- Returns a flags bitmask and a list of string names for a given date.
- Holiday flags enable color-coding in the UI without string parsing.
- Handles:
  - Major and minor Yamim Tovim
  - Fast days (with postponement rules for Shabbat)
  - Rosh Chodesh
  - Special Shabbatot (Hagadol, Shuva, Zachor, etc.)
  - Modern Israeli holidays
  - Shmita year detection (7-year cycle)
  - Sfirat HaOmer count (days 1–49)
  - Parasha calculation (54 parshiyot, Israel/Diaspora variants, double-parsha years)
  - Five daily learning cycles (Daf Yomi, Yerushalmi, Mishna Yomit, Halacha Yomit, Tanach Yomi)
  - Maaser Sheni and lunar/solar cycle positions for the Year Details sidebar section

**Key flags:**
```cpp
FLAG_YOM_TOV      // major holiday
FLAG_CHOL_HAMOED  // intermediate days
FLAG_ROSH_CHODESH
FLAG_FAST_DAY
FLAG_SHABBAT_SPECIAL
FLAG_MODERN_ISRAEL
```

---

### `Zmanim.h/cpp`

Computes all halachic times for a given date and location.

- Takes a `GregorianDate`, `Location`, and shita (opinion) as input.
- Returns a `ZmanimResult` struct with all computed times as `SYSTEMTIME` or a sentinel for "not computable."
- Handles:
  - Astronomical sunrise/sunset using NOAA solar position equations
  - GRA opinion (degree-based dawn and nightfall)
  - Magen Avraham 72-min and 90-min opinions (fixed and proportional variants)
  - Custom offsets per zman
  - DST conversion
  - Polar region edge cases (no sunrise/sunset)

**Key types:**
```cpp
struct ZmanimResult {
    ZmanTime alotHaShachar;
    ZmanTime misheyakir;
    ZmanTime sunrise;
    ZmanTime sofZmanShema;
    ZmanTime sofZmanTefilla;
    ZmanTime minchaGedola;
    ZmanTime minchaKetana;
    ZmanTime plagHaMincha;
    ZmanTime sunset;
    ZmanTime tzeitHaKochavim;
    ZmanTime candleLighting;
    int      shaahZmanitMinutes;
};
```

---

### `Location.h/cpp`

Provides geographic data for zmanim calculations.

- `Location` struct: name, latitude, longitude, elevation, UTC offset, DST flag.
- `LocationDB` singleton: loads built-in cities from an embedded table; loads/saves custom locations from `locations.json`.
- 120+ built-in world cities.

---

## Data / Settings Layer

### `Settings.h/cpp`

- `AppSettings` struct with 250+ fields covering every user preference.
- Serializes to/from `%APPDATA%\WinLuach\settings.json` using a hand-written JSON parser (no external library).
- Also owns the user event list (`UserEvent` structs) persisted to `events.json`.
- Loaded once on app startup by `CWinLuachApp`; saved on exit and whenever the user clicks OK in the Options dialog.

---

## UI Layer

### `CWinLuachApp` (WinLuachApp.h/cpp)

The MFC `CWinApp` subclass — the application object. Responsibilities:

- Entry point (`InitInstance`)
- Single-instance enforcement via named mutex
- Loads settings
- Creates `CMainFrame`
- Runs the message loop

---

### `CMainFrame` (MainFrame.h/cpp)

The central `CFrameWnd` — the largest file in the project. Responsibilities:

- Owns and lays out the three child panels: `CCalendarView`, `CSidebarPanel`, `CZmanimPanel`
- Owns the toolbar and menu bar
- Maintains the authoritative application state:
  - Currently displayed month/year (both calendar systems)
  - Selected date
  - Today's date
  - Current `Location`
  - Current `AppSettings`
  - Computed `ZmanimResult` for the selected date
  - Color palette (18+ colors)
  - Font handles (normal, bold, small, header)
  - Splitter positions
- Handles all 40+ menu/button command handlers (`ON_COMMAND` map entries)
- Manages the tray icon (`NOTIFYICONDATA`)
- Runs notification timers (WM_TIMER handlers for zmanim, event, sefirah alerts)
- Coordinates web calendar refresh

Child panels call back into `CMainFrame` to read shared state (e.g., `GetZmanim()`, `GetSelectedDate()`).

---

### `CCalendarView` (CalendarView.h/cpp)

Owner-draw 42-cell month grid (`CWnd` subclass).

- Receives the current month/year and selected date from `CMainFrame`.
- For each cell, queries `HolidayEngine` to get holiday flags and names.
- Applies color from the `CMainFrame` color palette based on flags.
- Handles mouse input: click, double-click, Ctrl+click, Shift+click, drag.
- Sends selection-change notifications to `CMainFrame`.
- Handles keyboard navigation (arrow keys, Page Up/Down, Home, End).

---

### `CSidebarPanel` (SidebarPanel.h/cpp)

Resizable right-side detail panel (`CWnd` subclass).

- Reads the selected date and enabled settings from `CMainFrame`.
- Builds a scrollable list of text items: date header, holidays, parasha, Omer, learning cycles.
- Three collapsible sub-sections with draggable dividers:
  - Special Times — calls `GetZmanim()` on `CMainFrame`
  - Year Details — calls `HolidayEngine` for year-level data
  - Molad — computes Hebrew month lunar data
- Custom-draw scroll bar.

---

### `CZmanimPanel` (ZmanimPanel.h/cpp)

Bottom four-column zmanim strip (`CWnd` subclass).

- Reads `ZmanimResult` from `CMainFrame`.
- Applies the row visibility mask from settings to show/hide individual rows.
- Cream background, fixed-width columns.

---

### Dialogs

| Class | File | Purpose |
|-------|------|---------|
| `COptionsDlg` | OptionsDlg.h/cpp | Multi-tab preferences dialog |
| `CLocationDlg` | LocationDlg.h/cpp | Location browser and custom location editor |
| `CCalPrintDlg` | CalPrintDlg.h/cpp | Print setup and print preview |

---

## Data Flow Summary

```
User clicks a date
      │
      ▼
CCalendarView → sends WM_DATE_SELECTED to CMainFrame
      │
      ▼
CMainFrame updates selected date, calls Zmanim::Compute()
      │
      ├──▶ CCalendarView::Invalidate()   (re-renders grid)
      ├──▶ CSidebarPanel::UpdateDate()   (rebuilds detail list)
      └──▶ CZmanimPanel::Invalidate()    (re-renders times)
```

---

## Settings File Format

`settings.json` is a flat JSON object. Example excerpt:

```json
{
  "locationName": "New York",
  "latitude": 40.6943,
  "longitude": -73.9249,
  "utcOffset": -5,
  "dst": true,
  "israel": false,
  "use24Hour": false,
  "zmanimShita": 0,
  "dafYomiEnabled": true,
  "colorShabbat": "#B4E6B4",
  "colorYomTov": "#FFC882",
  ...
}
```

---

## Threading Model

WinLuach is single-threaded. All UI and calculations run on the main thread. Web calendar HTTP downloads use Windows `WinInet` APIs within a timer callback and are kept short to avoid freezing the UI. Notifications are driven by `WM_TIMER` messages on the main thread.
