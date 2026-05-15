# Web Calendar Integration

WinLuach can subscribe to external calendars published in the standard **ICS (iCalendar)** format. Events from these feeds appear on the calendar grid alongside your personal events.

---

## Adding a Calendar Feed

1. Open **Options → Preferences**.
2. Go to the **Web Calendars** tab.
3. Click **Add**.
4. Enter the full URL of the ICS feed (e.g., `https://example.com/calendar.ics`).
5. Optionally give the feed a display name.
6. Click **OK**.

WinLuach downloads the feed immediately and displays any events it contains.

---

## Managing Multiple Feeds

You can subscribe to as many feeds as you need. Each feed has an independent:

- **Enable/Disable toggle** — uncheck a feed to hide its events without deleting the subscription.
- **Display name** — shown in the event tooltip and notification messages.

---

## Auto-Refresh

When WinLuach starts, it automatically re-downloads all enabled feeds and updates the calendar. No manual refresh is needed for daily use.

To manually refresh feeds at any time, use **File → Refresh Web Calendars**.

---

## Notifications

Web calendar events can trigger notifications using the same system as personal events. Configure the trigger timing and notification type in **Options → Notifications → Web Calendar**.

See [Notifications](Notifications).

---

## Supported ICS Features

WinLuach reads standard ICS event fields:

| Field | Description |
|-------|-------------|
| `SUMMARY` | Event title displayed on the calendar |
| `DTSTART` | Start date (all-day or date-time) |
| `DTEND` / `DURATION` | End date or duration |
| `RRULE` | Recurring event rules |
| `DESCRIPTION` | Shown in the event tooltip |

> **Note:** Only date-based (all-day) events and events with time components on a single day are displayed in the calendar grid. Multi-day spanning events show on each day they cover.

---

## Data Storage

Downloaded ICS data is cached locally in:

```
%APPDATA%\WinLuach\
```

Feed URLs are stored as part of `settings.json`. The cached ICS files are re-downloaded on each startup when an internet connection is available.
