# Locations

All zmanim (halachic times) in WinLuach are calculated for a specific geographic location. WinLuach ships with a built-in database of 120+ cities worldwide and supports adding fully custom locations.

---

## Changing Your Location

1. Open **Options → Location** or click the location button in the toolbar.
2. The Location dialog opens, showing the built-in city list.
3. Browse or search for your city.
4. Click **OK**.

All zmanim update immediately for the new location.

---

## Built-In City Database

The database includes cities across all continents, each with:

| Field | Description |
|-------|-------------|
| City name | Display name |
| Country / Region | For browsing and sorting |
| Latitude | Decimal degrees (positive = North) |
| Longitude | Decimal degrees (positive = East) |
| Elevation | Meters above sea level |
| UTC Offset | Standard timezone offset from UTC |
| DST | Whether US Daylight Saving Time rules apply |

**Default location:** New York City (40.6943° N, 73.9249° W, UTC−5 / EDT UTC−4)

### Sample Built-In Cities

| City | Country | Timezone |
|------|---------|---------|
| New York | United States | UTC−5 |
| Los Angeles | United States | UTC−8 |
| Chicago | United States | UTC−6 |
| Miami | United States | UTC−5 |
| Toronto | Canada | UTC−5 |
| London | United Kingdom | UTC+0 |
| Paris | France | UTC+1 |
| Jerusalem | Israel | UTC+2 |
| Tel Aviv | Israel | UTC+2 |
| Bnei Brak | Israel | UTC+2 |
| Haifa | Israel | UTC+2 |
| Zurich | Switzerland | UTC+1 |
| Amsterdam | Netherlands | UTC+1 |
| Buenos Aires | Argentina | UTC−3 |
| São Paulo | Brazil | UTC−3 |
| Sydney | Australia | UTC+10 |
| Melbourne | Australia | UTC+10 |
| Johannesburg | South Africa | UTC+2 |
| …and 100+ more | | |

---

## Adding a Custom Location

If your city is not in the built-in list, or you need precise coordinates for a specific neighborhood:

1. Open the Location dialog (**Options → Location**).
2. Click **Add Custom Location**.
3. Fill in the fields:

| Field | Required | Notes |
|-------|----------|-------|
| Name | Yes | Any descriptive label |
| Latitude | Yes | Decimal degrees; negative for South |
| Longitude | Yes | Decimal degrees; negative for West |
| Elevation | No | Meters above sea level (default 0) |
| UTC Offset | Yes | Standard offset, e.g. −5 for EST |
| DST | Yes | Check if US DST rules apply; otherwise leave unchecked |

4. Click **Save**.

The custom location appears in the city list and is saved to `%APPDATA%\WinLuach\locations.json`.

---

## Editing and Deleting Custom Locations

Built-in cities cannot be modified. For custom locations:

1. Open the Location dialog.
2. Select the custom location (marked with a user icon).
3. Click **Edit** or **Delete**.

---

## DST (Daylight Saving Time)

WinLuach has US Daylight Saving Time rules built in. If your location observes DST:

- Check **DST** when adding a custom location if it follows US DST rules (second Sunday in March → first Sunday in November).
- If your country uses different DST rules (e.g., EU), the current version does not support automatic switching — set the UTC offset to your current offset (summer or winter) manually and update it when clocks change.

**Israel** — the built-in Israel cities handle Israeli DST automatically.

---

## Data Storage

Custom locations are persisted at:

```
%APPDATA%\WinLuach\locations.json
```

This file is not modified when WinLuach is updated.
