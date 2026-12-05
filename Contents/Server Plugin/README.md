# Calendars & Reminders Plugin

## Requirements

This plugin reads calendar and reminder data from Calendar.app and Reminders.app
on macOS. It tries Apple's modern EventKit framework first (fast, supports
recurring event expansion), and falls back to AppleScript automation when
EventKit access is unavailable.

### Installation

**Automatic (Recommended):** The plugin includes a `requirements.txt` file. Indigo
will automatically install PyObjC dependencies when you install the plugin.

**Manual (if needed):**
```bash
pip3 install pyobjc-framework-EventKit pyobjc-framework-Cocoa
```

### Permissions

When the plugin first starts, it issues a small AppleScript query to Calendar.app
and Reminders.app via the `/usr/bin/osascript` binary. macOS shows two
permission prompts:

- **Calendar access prompt** — click **OK**
- **Reminders access prompt** — click **OK**

After granting them, the permissions appear under
*System Settings > Privacy & Security > Calendars* and
*Privacy & Security > Reminders* (NOT just Automation, which is what would
happen if the plugin called AppleScript in-process). This matches the standard
location users expect.

#### Why does the plugin invoke `osascript` rather than calling AppleScript in-process?

This is important: macOS attributes AppleEvents to the process that emits
them. If a Python plugin calls AppleScript in-process via `NSAppleScript`,
the AppleEvents are attributed to its host process (`IndigoPluginHost`),
which has no Calendar/Reminders usage description in its Info.plist - so
macOS routes the prompt through the Automation TCC channel instead.

If the same AppleScript runs via the `/usr/bin/osascript` binary in a
subprocess, the AppleEvents are attributed to `osascript` - which IS shipped
by Apple with the proper usage description keys. The user then sees a proper
Calendar / Reminders prompt, and the granted permission appears in the
expected panels.

This was discovered by digging through plugin v1.7.1 (the last AppleScript-only
release before the EventKit migration), which used `subprocess.run(['osascript', '-e', ...])`
and worked correctly. v2.x onward switched to in-process AppleScript and lost
this property. v4.2.6 restores the subprocess approach.

### Diagnosing permission problems

Two menu items are available under **Plugins > Calendars & Reminders**:

- **Check Calendar & Reminders Permissions...** — logs the current state of
  every permission channel
- **Re-request Calendar & Reminders Access...** — re-triggers the prompts
  without disabling/re-enabling the plugin

If the prompts won't appear again (e.g. they were dismissed or declined), reset
the relevant TCC entries from Terminal then disable and re-enable the plugin:

```bash
tccutil reset Calendar
tccutil reset Reminders
tccutil reset AppleEvents
```

(Resetting the system-wide entries rather than per-binary because `osascript`
itself doesn't have a separate per-app TCC entry under modern macOS.)

## What's New in v4.2.18

- **Reminders devices no longer bloat the SQL Logger history.** The `lastUpdate` state changes
  on every refresh (about 80 times a day) and each change wrote a full 43-column history row,
  making "Misc - Reminders" the biggest device in the database. The plugin now sets the
  device's `sqlLoggerIgnoreStates` shared property to `lastUpdate`, so a refresh that changes
  only that state writes no history row. `reminderCount` and all the per-reminder states are
  still logged. It is set when the device starts, and only if the value differs, so restarts
  don't touch the device. **Existing history is not removed.**
  - Only Reminders devices are affected. Calendar, ICS, Merged and Apple Events devices are unchanged.
  - To change what is ignored, edit `SQL_LOGGER_IGNORE_STATES` in `plugin.py`.

## What's New in v4.2.17

- **Restored the Apple Events detection fixes from v4.2.11.** An earlier merge had left
  the v4.2.10 version of `apple_events.py` in place, so these were missing from the code
  even though the v4.2.11 notes below were in this README:
  - A date that later stories describe as announced or confirmed ("the launch it announced
    for Tuesday, October 13") is treated as confirmed even when the headline hedges about
    the products. Without this, a rumoured entry was never upgraded once the original
    announcement story had aged out of the ~40 hour news feed.
  - Start times must be stated as when the event begins, with a timezone, and not hedged
    ("expect", "around", "likely"). "We expect a press release at around 9 a.m." is no longer
    read as a start time.
  - Event taglines are picked up from quoted phrases ("Apple Event: Welcome Home").
  - Every mention of a date is checked, not just the first.

## What's New in v4.2.16

- **Far fewer device state updates.** Every refresh now sends all of a device's state
  changes in a single `updateStatesOnServer()` call, and only for states whose value
  actually changed. Previously a Reminders refresh made roughly 80 separate
  `updateStateOnServer()` calls (every slot cleared, then rewritten), and Calendar, ICS
  and Merged refreshes made three. Unchanged events and reminders now generate no
  updates at all, which keeps SQL Logger history and Indigo clients much quieter.
  Changes are still sent immediately on the refresh that finds them.

## What's New in v4.2.15

- **ICS feeds show upcoming events, not the oldest.** Events that have already finished
  are now skipped, so feeds that publish years of history (such as GOV.UK's bank
  holidays, which start in 2019) fill the slots with what's coming up. An event stays
  listed until it ends, so today's all-day events remain in slot 01 all day.
- **Correct times for UTC and time-zoned events.** `...Z` times are converted from UTC to
  local time (previously an hour early during BST), and `TZID=` times are converted from
  their zone.
- **Long titles and locations are no longer cut off.** Folded ICS lines are rejoined, and
  escaped characters (`\,` `\;` `\n`) are unescaped.
- All-day events without an end date now last the whole day rather than one hour.

## What's New in v4.2.14

- **Quieter, more forgiving ICS feeds.** A feed that times out or drops the connection
  no longer logs a full Python traceback. The fetch is retried once after 5 seconds; if
  that also fails, one warning is logged and the device keeps its existing events.
  Further failures stay out of the log (debug only) until the feed recovers, when a
  single "reachable again" line is logged. HTTP 4xx errors (e.g. a wrong URL) are not
  retried.
- The ICS request's User-Agent now reports the real plugin version.

## What's New in v4.2.12

- **Complete a reminder automatically from a trigger.** The **Create Reminder** action
  has a new optional **Save Reminder ID** checkbox that stores the new reminder's ID in
  an Indigo variable. A new **Complete Reminder from Variable** action ticks that
  reminder off later and (by default) clears the variable.
  - If the variable is empty the action does nothing (debug log only), so it's safe on
    triggers that fire repeatedly, such as a geofence enter.
  - If the reminder has been deleted, or was already completed by hand, the variable is
    still cleared. Other failures (e.g. no Reminders access) leave it in place.
  - Example: a 2am trigger creates "Feed the cats" due 7am and saves its ID to
    `catReminderId`; a geofence-enter trigger runs Complete Reminder from Variable on
    `catReminderId`.

## What's New in v4.2.11

- **Scripting API for other plugins.** `createReminder` now returns an `indigo.Dict`
  (`success`, plus `reminderId` and `list` on success or `error` on failure), and two
  new script-only actions (hidden from the Indigo UI) let a calling plugin work with
  that ID:
  - `completeReminderById` - props: `reminderId`. Returns `success` and `reminderId`,
    plus `alreadyComplete` or `notFound` where relevant.
  - `getReminderLists` - no props. Returns an `indigo.List` of reminder list names.

  Call them with `plugin.executeAction(actionId, props={...}, waitUntilDone=True)`.
  Used by the new BatteryWatch plugin. Existing actions and devices are unchanged.

## What's New in v4.2.10

- **Fixed: Apple Events missed Apple's own "product launch" announcements.** The
  confirmed-event check only recognised the words *event*, *keynote* and *WWDC*.
  When MacRumors reported "Apple Product Launch Announced for October 13", the story
  was treated as a rumour and the existing rumoured entry was never upgraded. It
  now also recognises *launch*, *presentation* and *announcement* wording, and
  treats "Apple today announced…" in a story's opening sentence as a backup signal.
- **Start times are no longer guessed.** A confirmed entry is only timed when the
  story gives a time **with a timezone** ("10:00 a.m. Pacific Time"). Otherwise it is
  a confirmed all-day entry whose notes say the start time isn't known yet. Previously
  a missing time defaulted to 10:00 Pacific, and a bare "9:00 a.m." was assumed to be
  Pacific too.

## What's New in v4.2.9

- **New device type: Apple Events.** Watches the MacRumors feed and adds upcoming
  Apple events (keynotes, launches) to a calendar of your choice in Calendar.app.
  See *Apple Events* below.
- **Fixed `Events.xml`** — the "Calendar Event Starting" trigger used the short
  `<n>` name tag where every other XML file uses `<Name>`.

## Apple Events

Create a device of type **Apple Events**, pick the calendar to write to (for
example *Mike Personal*), and save. The device checks the feed hourly by default
(30 minutes to 4 hours, or manual only) and also has a **Check Apple Events Now**
action and responds to *Send Status Request*.

There are two kinds of entry:

| | Rumoured | Confirmed |
|---|---|---|
| Source | A MacRumors story reporting a date ("reportedly plans to unveil … on October 13") | A MacRumors story reporting Apple's own announcement ("Apple Event Announced for September 9", "Apple Product Launch Announced for October 13") |
| Calendar entry | All-day, titled with your label, notes say it is unconfirmed | Timed 1-hour event if the story states a time with a timezone; otherwise all-day, with a note that the start time isn't known yet |
| Optional? | Yes: **Include Rumoured Events** (off by default) | Always added |

**Labels.** With *Include Rumoured Events* ticked you can set a **Label Before
Name** and/or **Label After Name**. With the event name `Apple Event`:

| Before | After | Result |
|---|---|---|
| `[Rumour]` | | `[Rumour] Apple Event` |
| | `(Rumoured)` | `Apple Event (Rumoured)` |
| `[Rumour]` | `(Rumoured)` | `[Rumour] Apple Event (Rumoured)` |

At least one label is required, so a rumour can't be mistaken for a confirmed date.

**When Apple confirms a rumoured date**, the existing entry is upgraded in place
(same calendar item): the label is dropped and the title becomes e.g.
`Apple Event: Surprise and Shine`. It becomes a timed event only if a start time with
a timezone was announced. Anything you
typed in the notes is kept. If the confirmed date differs from a rumoured one, both
are kept — delete the stale rumour yourself.

**Deleting is respected.** If you delete a rumoured entry from Calendar.app the
plugin will not add it back. A *confirmed* announcement is new information, so it is
still added.

**How rumours are recognised.** A story must (a) have a launch-type keyword in the
headline (*Rumour Headline Keywords*), (b) not contain an ignore word (*Ignore
Headlines Containing*), (c) read like a rumour (words such as "reportedly",
"plans to", "according to", "Gurman"), and (d) give a concrete day. If the day is
only in the story text rather than the headline, it must be in the opening lines
with launch wording right beside it. Month-only reports ("in October or November")
are ignored. Rumoured dates are only added within *Rumour Look-Ahead*; official
announcements are accepted up to a year ahead.

**Device states:** `status`, `lastResult`, `lastUpdate`, `upcomingCount`,
`nextEventName`, `nextEventDate`, `nextEventKind` (confirmed/rumoured) and
`nextEventDaysAway` (-1 when none) — usable in triggers and control pages.

**Limits to know about**

- The MacRumors feed holds roughly the last 40 hours of stories, so Indigo needs to
  be running at least every day or so to see everything.
- It relies on story headlines, so it is a heuristic. Adjust the keyword lists if
  something is missed or wrongly caught. Turn on *Enable Debug Logging* to see
  every candidate and why it was chosen.
- What has been added is remembered in
  `Preferences/Plugins/com.durosity.indigo.calendar/appleEvents_<deviceID>.json`
  inside your Indigo folder. Delete that file to make the device forget everything
  (existing calendar entries are not removed).
- Events are marked as *free* so they don't block time on shared calendars.

## What's New in v4.2.8

- **Fixed "Set Date on Undated Reminders" action** — was calling
  `reminder.completed()` which doesn't exist on `EKReminder`. The correct
  accessor is `isCompleted()` (Objective-C BOOL getter convention, which
  PyObjC exposes verbatim rather than synthesising a `completed()` wrapper).
- **Fixed EventKit save/remove error handling** in five places. PyObjC
  translates Objective-C `NSError**` out-parameters into an extra tuple
  element on the return value, so `saveEvent:span:commit:error:` and
  `saveReminder:commit:error:` actually return `(success, error)`. The
  previous code was passing `None` as the error and reading back a single
  return value, which meant `success` was always a truthy tuple — so save
  failures were silently treated as successes, and any returned error never
  reached the log. Affects: Create Calendar Event, Create Reminder, Mark
  Reminder Complete, Snooze Reminder, and Set Date on Undated Reminders.

## What's New in v4.2.7

- **Removed the bundled `Contents/Packages/` directory.** Previous releases
  shipped a 6.6 MB copy of PyObjC inside the plugin bundle alongside a
  `requirements.txt` declaring the same packages - so Indigo was installing
  them twice. PyObjC is now sourced exclusively via `requirements.txt`, which
  Indigo installs into its Python environment on plugin install. The bundle
  is now 208 KB instead of 6.9 MB.
- **`requirements.txt` now declares all three packages explicitly**
  (`pyobjc-core`, `pyobjc-framework-Cocoa`, `pyobjc-framework-EventKit`)
  rather than relying on `pyobjc-core` being pulled in transitively.

## What's New in v4.2.6

- **Routes AppleScript invocations through `osascript`** instead of in-process
  `NSAppleScript`. This fixes a regression introduced when the plugin migrated
  to EventKit in v2.x: the in-process approach causes prompts to fire under
  the *Automation* TCC panel rather than under *Calendars* / *Reminders*. The
  subprocess approach mirrors what v1.7.1 did and produces prompts in the
  expected panels.

## What's New in v4.2.5

- **AppleScript fallback for the read path** — when the EventKit framework
  refuses access, the plugin now reads calendars, events, reminder lists, and
  reminders via AppleScript instead.
- **Hybrid execution model** — both paths attempt every read. EventKit is
  preferred when available; AppleScript is used as a transparent fallback.
- **Honest log output** — startup reports which path is working.

## What's New in v4.2.4

- **AppleScript-based permission bootstrap** — pokes Calendar.app and Reminders.app
  via AppleScript at startup to trigger user-visible permission prompts.
- **New menu items** — "Check Permissions" and "Re-request Access".

## What's New in v4.2.3

- **Fixed permission flow on macOS 14+ (Sonoma) and macOS 26 (Tahoe)** — uses
  the modern `requestFullAccessToEvents:` / `requestFullAccessToReminders:` APIs.
- **Single shared `EKEventStore`**.
- **Removed duplicate empty `shutdown()`**.

## What's New in v2.1.0

- **Reminders use EventKit!** - Replaced AppleScript with native API
- **Much faster reminder fetching** - No more AppleScript overhead or timeouts
- **Consistent API** - Both calendars and reminders use the same backend

## What's New in v2.0.x

- **Recurring Events Support!** - Now properly fetches all instances of recurring events
- **EventKit Backend** - Replaced AppleScript with Apple's native EventKit API

## Known Limitations

- **Tags not supported** - Neither Calendar event tags nor Reminder tags are accessible through EventKit or any Apple API.
- **Recurring event expansion only on the EventKit path** - when the plugin is
  using the AppleScript fallback, recurring events are NOT automatically expanded
  into individual occurrences. This is a Calendar.app AppleScript limitation.

## Migration from v1.x

No configuration changes needed - your existing calendar and reminder list
selections will work as-is.
