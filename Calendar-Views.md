# Calendar Views

## Month Grid

The main calendar is a classic **6 × 7 grid** (42 cells), with one column per day of the week and enough rows to cover any month.

Each cell displays:

| Element | Description |
|---------|-------------|
| Gregorian day number | Top-left, larger font |
| Hebrew date | Below the Gregorian number (day and, at the start of a Hebrew month, the month name) |
| Holiday names | Color-coded text for holidays and observances |
| Omer count | Shown during the Sefirat HaOmer period |
| Candle lighting / Havdalah time | Optional; shown on Erev Shabbat / Motzaei Shabbat cells |

Days from adjacent months that fill the first and last rows are shown with a gray background and muted text.

---

## Cell Colors

| Cell Type | Default Color |
|-----------|--------------|
| Normal weekday | White |
| Other month | Light gray |
| Today | Pale gold |
| Shabbat | Light green |
| Yom Tov | Light orange |
| Rosh Chodesh | Light blue |
| Chol Hamoed | Light peach |
| Fast day | Light purple |

All colors are customizable in **Options → Colors**. See [Settings & Configuration](Settings-and-Configuration).

---

## Hebrew / Civil Toggle

The **Hebrew/Civil** button in the toolbar switches which calendar system drives the month and year display:

- **Civil mode** — month and year header shows the Gregorian month/year; Hebrew information is secondary.
- **Hebrew mode** — month and year header shows the Hebrew month/year; Gregorian is secondary.

The toggle does not affect date calculations — both calendars are always synchronized.

---

## Navigation

### Toolbar Buttons

| Button | Action |
|--------|--------|
| ◀◀ Year | Go back one year |
| ◀ Month | Go back one month |
| Today | Jump to today |
| Month ▶ | Go forward one month |
| Year ▶▶ | Go forward one year |
| ◀◀◀ Decade | Go back ten years |
| Decade ▶▶▶ | Go forward ten years |
| ◀ Day | Go back one day |
| Day ▶ | Go forward one day |

### Month/Year Picker

The header contains a **combo box** for the month name and a **year edit field with a spin control**. You can:
- Click the month drop-down and select any month directly.
- Click the year field and type a year, or use the up/down arrows to step by one year.

### Keyboard

| Key | Action |
|-----|--------|
| Arrow keys | Move selection by one day |
| Page Up | Previous month |
| Page Down | Next month |
| Home | First day of the current month |
| End | Last day of the current month |
| Ctrl + Home | Today |

---

## Selecting Dates

- **Single click** — selects a day; the sidebar and zmanim panel update.
- **Double-click** — opens the day detail dialog with full information.
- **Ctrl + click** — adds a day to the current selection.
- **Shift + click** — extends the selection to a range.
- **Click and drag** — lasso-selects a rectangular range of cells.
- **Right-click** — opens the context menu (print day, add event, etc.).

---

## Sidebar (Day Details)

The sidebar is a resizable panel on the right side of the window. It shows:

- The selected date in both calendar systems
- All holidays and observances for the day
- Parasha (on Shabbat)
- Sfirat HaOmer count (when applicable)
- Daily learning assignments (for all enabled cycles)
- Three collapsible sub-sections:
  - **Special Times** — key zmanim in condensed form
  - **Year Details** — Shmita, Maaser Sheni, lunar/solar cycle positions
  - **Molad** — the Hebrew month molad (moon phase data)

Drag the splitter between the calendar and the sidebar to resize. Click the **×** button on any sub-section header to collapse it; click the section heading to expand.

Toggle sidebar visibility with **View → Sidebar** or the toolbar button.

---

## Zmanim Panel

The zmanim panel is a strip at the **bottom** of the window showing halachic times in a four-column layout. Toggle individual rows via **Options → Zmanim Bar**. Drag the horizontal splitter above the panel to resize it.

See [Zmanim](Zmanim) for full details on the times displayed.
