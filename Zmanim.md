# Zmanim (Halachic Times)

Zmanim are the halachically significant times of day derived from the positions of the sun. WinLuach computes all standard zmanim for the selected location and date.

---

## Displayed Zmanim

| Zman | Hebrew | Description |
|------|--------|-------------|
| Alot HaShachar | עלות השחר | Halachic dawn |
| Misheyakir | משיכיר | Earliest time for tallit and tefillin |
| Sunrise | נץ החמה | Geometric sunrise |
| Sof Zman Shema | סוף זמן קריאת שמע | Latest time to recite Shema |
| Sof Zman Tefilla | סוף זמן תפילה | Latest time for Shacharit |
| Mincha Gedola | מנחה גדולה | Earliest time for Mincha |
| Mincha Ketana | מנחה קטנה | Preferred time for Mincha |
| Plag HaMincha | פלג המנחה | "Half of Mincha" — used for early Kabbalat Shabbat |
| Sunset | שקיעה | Geometric sunset |
| Tzeit HaKochavim | צאת הכוכבים | Nightfall |
| Candle Lighting | הדלקת נרות | 18 minutes before sunset (Erev Shabbat/Yom Tov) |
| Shaah Zmanit | שעה זמנית | Length of one halachic hour |

---

## Halachic Opinions (Shitot)

WinLuach supports three major opinions for calculating zmanim:

### GRA — Vilna Gaon

Times are calculated using solar degree offsets from sunrise/sunset:

- **Alot HaShachar** — sun is 16.1° below the horizon before sunrise
- **Misheyakir** — sun is 11.5° below the horizon before sunrise
- **Tzeit HaKochavim** — sun is 8.5° below the horizon after sunset

All relative times (Shema, Tefilla, etc.) are calculated using proportional halachic hours from sunrise to sunset.

### Magen Avraham 72 Minutes

- **Alot HaShachar** — 72 minutes before sunrise
- **Tzeit HaKochavim** — 72 minutes after sunset
- Two sub-variants:
  - **Fixed** — always exactly 72 clock minutes
  - **Proportional** — 72 "seasonal" minutes (each 1/90 of the day)

### Magen Avraham 90 Minutes

- **Alot HaShachar** — 90 minutes before sunrise
- **Tzeit HaKochavim** — 90 minutes after sunset
- Two sub-variants:
  - **Fixed** — always exactly 90 clock minutes
  - **Proportional** — 90 "seasonal" minutes

---

## Changing the Halachic Opinion

1. Open **Options → Preferences**.
2. Go to the **Zmanim** tab.
3. Select the desired shita from the drop-down.
4. Click **OK** — all times update immediately.

---

## Custom Offsets

You can override the default values for specific zmanim:

| Zman | Override Type |
|------|--------------|
| Alot HaShachar | Degree or minute offset |
| Misheyakir | Degree or minute offset |
| Sof Zman Shema | Degree or minute offset |
| Sof Zman Tefilla | Degree or minute offset |
| Tzeit HaKochavim | Degree or minute offset (or use R"T 50 min) |

Set these in **Options → Preferences → Zmanim → Custom**.

---

## Zmanim Panel

The zmanim panel is the horizontal strip at the bottom of the main window. Times are arranged in a four-column layout. You can control which rows appear:

- Go to **Options → Zmanim Bar** and check/uncheck each time.
- Drag the splitter above the panel to change its height.
- Hide the panel entirely with **View → Zmanim Panel**.

---

## Location Dependency

All zmanim depend on the selected location's:

- **Latitude and longitude** — determines sun angle calculations
- **Elevation** — affects sunrise/sunset times
- **Timezone (UTC offset)** — converts UTC results to local time
- **DST rules** — US Daylight Saving Time is built in; custom locations let you specify DST manually

To change your location, see [Locations](Locations).

---

## Polar Regions

For locations where the sun does not rise or set on a given date (polar summer/winter), WinLuach displays a dash (—) for times that cannot be computed. Related proportional times (Sof Zman Shema, etc.) are also marked as unavailable for that day.

---

## Time Format

Switch between 12-hour (AM/PM) and 24-hour formats in **Options → Preferences → Display**.
