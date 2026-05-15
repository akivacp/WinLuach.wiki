# Personal Events

WinLuach lets you store personal dates — birthdays, anniversaries, yahrzeits, and custom events — that appear on the calendar and trigger optional reminders.

---

## Event Types

| Type | Description |
|------|-------------|
| **Birthday** | Recurring annually on a Gregorian or Hebrew date |
| **Anniversary** | Recurring annually on a Gregorian or Hebrew date |
| **Yahrzeit** | Annual memorial date; can be displayed on the evening before |
| **Custom** | Any user-defined recurring or one-time event |

---

## Adding an Event

1. Right-click any calendar cell and choose **Add Event**, or open **File → Events → Add Event**.
2. Fill in the event details:
   - **Name** — label that appears on the calendar
   - **Type** — birthday, anniversary, yahrzeit, or custom
   - **Date** — Gregorian or Hebrew calendar date
   - **Recurrence** — annual (Gregorian), annual (Hebrew), or one-time
   - **Notification** — optional reminder settings (see below)
3. Click **OK**.

The event immediately appears on the calendar for all future occurrences.

---

## Hebrew vs. Gregorian Recurrence

When you save an event on a **Hebrew date**, WinLuach displays it on the correct Hebrew calendar date every year, even though the Gregorian date shifts from year to year.

When you save an event on a **Gregorian date**, it always appears on the same civil-calendar date.

For yahrzeits, Hebrew date recurrence is standard practice.

---

## Yahrzeits — Evening Display

By default, a yahrzeit is shown on the Hebrew date of passing. You can optionally display it on the **evening before** (erev) so you are reminded to light a candle before nightfall.

Toggle this option per-event in the event editor, or globally in **Options → Preferences → Events**.

---

## Editing and Deleting Events

- **Edit** — right-click the event on the calendar and choose **Edit Event**, or open **File → Events → Manage Events**, select the event, and click **Edit**.
- **Delete** — select the event in the Manage Events list and click **Delete**.

---

## Manage Events Dialog

**File → Events → Manage Events** opens a list of all personal events. From here you can:

- View all events sorted by date or name
- Add, edit, or delete events
- Export events to a JSON file
- Import events from a JSON file

---

## Backup and Restore

Events are stored in:

```
%APPDATA%\WinLuach\events.json
```

To back up your events:

1. Open **File → Backup**.
2. Choose a destination folder.

To restore:

1. Open **File → Restore**.
2. Browse to the backup file.

> **Tip:** You can also copy `events.json` directly as a manual backup.

---

## Notifications for Personal Events

Each event can have its own reminder:

- **Days in advance** — how many days before the event to show the reminder.
- **Notification type** — toast balloon, dialog popup, or both.

Global defaults for event notifications are in **Options → Notifications → Personal Events**.

See [Notifications](Notifications) for full details.
