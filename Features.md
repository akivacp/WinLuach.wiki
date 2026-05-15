# Features Overview

## Calendar

- **Dual calendar display** — each cell shows both the Gregorian day number and the Hebrew date.
- **Month grid** — classic 6×7 grid (42 cells), with overflow days from adjacent months shown in a muted color.
- **Hebrew/Civil toggle** — switch which calendar drives month and year navigation.
- **Navigation** — step by day, month, year, or decade; jump to today with one click.
- **Month/year picker** — combo box + spin control in the header for direct date entry.
- **Click to select** — single-click selects a day; the sidebar updates with full details. Double-click opens a detail dialog.
- **Multi-select** — Ctrl+click or Shift+click to select a range; drag to lasso cells.
- **Color-coded cells** — eight distinct background colors distinguish Shabbat, Yom Tov, Rosh Chodesh, Chol Hamoed, fast days, today, other-month, and normal days. All colors are user-customizable.

---

## Halachic Times (Zmanim)

- **Three halachic opinions** — GRA (Vilna Gaon), Magen Avraham 72 min (fixed and proportional), Magen Avraham 90 min (fixed and proportional).
- **Comprehensive time list** — Alot HaShachar, Misheyakir, Sunrise, Sof Zman Shema, Sof Zman Tefilla, Mincha Gedola, Mincha Ketana, Plag HaMincha, Sunset, Tzeit HaKochavim, Candle Lighting, and Halachic Hour length.
- **Custom offsets** — set custom degree or minute values for Alot, Misheyakir, Sof Zman Shema, Sof Zman Tefilla, and Tzeit.
- **Zmanim panel** — four-column strip at the bottom of the main window; individual rows are toggleable.
- **Location-aware** — all times computed for the selected city's latitude, longitude, elevation, timezone, and DST.
- **Polar region handling** — graceful display when sunrise or sunset does not occur.

See [Zmanim](Zmanim) for full details.

---

## Holidays & Observances

- All major and minor Jewish holidays: Rosh Hashana, Yom Kippur, Sukkos, Shemini Atzeret, Simchat Torah, Chanukah, Tu BiShvat, Purim, Pesach, Lag BaOmer, Shavuos, Tisha B'Av, and all fast days.
- Rosh Chodesh (new month) marking.
- Special Shabbos names: Hagadol, Shuva, Shekalim, Zachor, Parah, Hachodesh, Mevarchim, Chazon, Nachamu, Shira.
- Modern Israeli holidays.
- **Israel vs. Diaspora** — toggle which schedule to follow; affects second-day Yom Tov and parasha alignment.
- Shmita (sabbatical year) indication.

See [Holidays & Observances](Holidays-and-Observances).

---

## Torah & Daily Learning

- **Parasha** — weekly Torah portion for each Shabbat, with Ashkenazi tradition, Haftara shita selection (Ashkenazi, Eidot Mizrach, Italian, Yemenite).
- **Sfirat HaOmer** — day count from Pesach to Shavuos, displayed in Hebrew and English notation.
- **Five daily learning cycles** — each independently togglable:
  - Daf Yomi
  - Yerushalmi (Jerusalem Talmud)
  - Mishna Yomit
  - Halacha Yomit (Shulchan Aruch)
  - Tanach Yomi

See [Daily Learning Cycles](Daily-Learning-Cycles).

---

## Sidebar (Day Details Panel)

The resizable sidebar shows full details for the selected date:

- Both calendar dates
- All holidays and observances
- Parasha (on Shabbat)
- Omer count
- All enabled daily learning assignments
- Three collapsible sections:
  - **Special Times** — summary zmanim
  - **Year Details** — Shmita, Maaser Sheni, lunar/solar cycle positions
  - **Molad** — Hebrew month moon phase

---

## Personal Events

- **Event types** — birthdays, anniversaries, yahrzeits, and fully custom events.
- **Hebrew or Gregorian recurrence** — recurring events can follow either calendar.
- **Yahrzeit evening** — option to display yahrzeits on the evening before.
- **Notifications** — configurable reminders (days in advance, time of day).
- **Import/Export** — events stored as JSON; backup and restore via the File menu.

See [Personal Events](Personal-Events).

---

## Web Calendar Integration

- Subscribe to multiple ICS calendar URLs.
- Per-feed enable/disable toggle.
- Auto-refresh on startup.
- Events appear on the calendar grid with notification support.

See [Web Calendar Integration](Web-Calendar-Integration).

---

## Notifications

- Toast balloon or dialog popup (or both).
- Triggers: personal events, web calendar events, specific zmanim, Sefirat HaOmer, moadim (holidays), parasha.
- Configurable timing: minutes before a zman, days before an event.
- Startup check for today's events.

See [Notifications](Notifications).

---

## Tray Icon

- Displays the Hebrew date using a custom font, color, and number style.
- Tooltip shows selected zmanim.
- Right-click context menu: Open, About, Exit.
- Optional: minimize to tray instead of taskbar.

See [Tray Icon](Tray-Icon).

---

## Printing

- Print the current month as a formatted calendar.
- Print a zmanim table for any date range.
- Print a day-by-day detail view.
- Configurable margins, orientation (portrait/landscape), and column/row selection.

See [Printing](Printing).

---

## Customization

- **Colors** — 18+ individually customizable colors for cell backgrounds, text, headers, and the zmanim panel.
- **Fonts** — three zoom levels (small, medium, large) applying to the calendar grid.
- **Layout** — resizable sidebar, adjustable zmanim panel height, persistent window position and size.
- **Display** — 24-hour or 12-hour time, Hebrew number style options.

See [Settings & Configuration](Settings-and-Configuration).
