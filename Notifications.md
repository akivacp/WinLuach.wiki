# Notifications

WinLuach can alert you to upcoming events, halachic times, holidays, and daily learning assignments through Windows toast notifications or dialog popups.

---

## Notification Types

| Type | Description |
|------|-------------|
| **Toast (balloon)** | A Windows notification balloon appears in the bottom-right corner of the screen. |
| **Dialog popup** | A small dialog box appears in front of the WinLuach window. |
| **Both** | Both a toast and a dialog are shown. |

Select the default notification type in **Options → Notifications → General**.

---

## Notification Triggers

### Personal Events

Reminders for birthdays, anniversaries, yahrzeits, and custom events.

- **Days in advance** — show the reminder N days before the event date (1–30 days).
- Each event can override the global default with its own per-event setting.

### Web Calendar Events

Same timing options as personal events, applied to events from subscribed ICS feeds.

### Zmanim (Halachic Times)

Get an alert a configurable number of **minutes before** a specific zman:

| Zman | Configurable Lead Time |
|------|----------------------|
| Candle lighting | Yes |
| Sof Zman Shema | Yes |
| Sof Zman Tefilla | Yes |
| Mincha Gedola | Yes |
| Plag HaMincha | Yes |
| Tzeit HaKochavim | Yes |
| Any other displayed zman | Configurable |

Enable/disable each zmanim trigger individually in **Options → Notifications → Zmanim**.

### Sfirat HaOmer (Omer Count)

Receive a nightly reminder to count the Omer. The notification includes the day's Hebrew count text.

- **Trigger time** — set a fixed clock time or tie the reminder to a specific zman (e.g., 15 minutes after Tzeit).

### Moadim (Holidays)

Advance notice for upcoming Yamim Tovim.

- **Days in advance** — configurable (e.g., 2 days before each Yom Tov).

### Parasha

A weekly notification with the name of the upcoming Shabbat's Torah portion.

- **Trigger** — choose which day of the week and what time to receive the parasha notification.

---

## Startup Check

On every launch, WinLuach checks whether any personal events or web calendar events fall **today**. If any are found, they are shown immediately in a summary notification. This check runs even if ongoing notifications are disabled.

---

## Configuring Notifications

1. Open **Options → Preferences**.
2. Go to the **Notifications** tab.
3. Use the sub-tabs to configure each trigger category:
   - **General** — notification type (toast / dialog / both)
   - **Personal Events** — default days-in-advance
   - **Web Calendar** — default days-in-advance
   - **Zmanim** — enable/disable and lead time per zman
   - **Sefirah** — time or zman-relative trigger
   - **Moadim** — days-in-advance for holidays
   - **Parasha** — day-of-week and time

---

## Quiet Hours / Disable All

To temporarily suppress all notifications without changing individual settings, uncheck **Options → Notifications → Enable Notifications**. Re-check it to restore all previous triggers.
