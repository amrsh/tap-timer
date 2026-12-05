# Tap Timer PWA — PRD & Design

Dec 2, 2026 · @Adam

## Overview

Tap Timer is a single-page PWA for iPhone. It runs a countdown, records a millisecond timestamp for every screen tap during it, and confirms each tap with a soft key click, so you don't need to look at the phone. At the end it plays a chime alarm and shows the intervals between taps, along with a history that compares sessions. It is loaded once from a static HTTPS URL and added to the Home Screen. After that it runs entirely on the phone and offline, with no account, no backend, and no data leaving the device.

**Goals**

- Taps logged with a tap-to-record latency under 20 ms and a timestamp resolution of 1 ms.
- One input: a tap anywhere on the screen, confirmed by a short, quiet key-click sound.
- A chime alarm at the end of the timer, plus an on-screen results view.
- A history table comparing the mean, median, minimum and maximum interval across sessions.
- Works offline after the first load, and sessions survive a reload.

**Non-goals (v1)**

- Logging while the screen is locked or the app is in the background. iOS suspends web apps, so this needs the Action button or a native app.
- Volume, Action or side button input. iOS exposes none of these to the web.
- Accelerometer or back-tap input (dropped in favor of screen taps only).
- Sync, accounts or history shared across devices.

## User flow

The app has four session states (Setup, Running, Alarm and Results) and a History view you can open from Setup.

1. **Setup.** Pick a duration (presets of 12, 24 and 48 min, or a custom value in minutes and seconds). Press Start.
   - Pressing Start unlocks audio, sets the audio session to playback, and requests a screen wake lock.
2. **Running.** The full screen is the tap target. Each tap plays a soft key click and briefly flashes the screen. The screen shows a large remaining-time display and a tap count. A small Stop button in the corner ends the session early, using press-and-hold to avoid hitting it by accident.
3. **Alarm.** At zero, a chime sequence plays and repeats, and the screen pulses. Tap anywhere to dismiss.
4. **Results.** A list of timestamps, each with its offset from the start and its interval from the previous tap. Then the mean, median, minimum and maximum, and a bar chart of the intervals. The session is saved to History automatically. Actions: Copy as CSV, Share, New session.
5. **History.** A table with one row per saved session, newest first, showing the summary statistics. Tap a row to open that session's Results, or swipe to delete it.

## Functional requirements

| ID | Requirement | Priority |
| --- | --- | --- |
| F1 | Set duration from 1 s to 4 h, with presets of 12, 24 and 48 min and custom entry | Must |
| F2 | Count down with a display that stays accurate after the app is backgrounded and returns (time computed from a fixed end time, not by counting ticks) | Must |
| F3 | Record a timestamp for each screen tap during Running; taps outside Running are ignored | Must |
| F4 | A soft key click (about 10 ms) on each recorded tap, starting within 20 ms of the touch | Must |
| F5 | Each event stored with 1 ms resolution | Must |
| F6 | A brief screen flash on each tap | Should |
| F7 | A chime-style alarm at the end, repeating until dismissed | Must |
| F8 | Results: a table of events, offset from start, interval, and the mean, median, minimum and maximum | Must |
| F9 | Bar chart of the intervals in order | Should |
| F10 | Every completed session saved to History; a History table of date, duration, tap count, mean, median, minimum and maximum, newest first | Must |
| F11 | Delete a session from History; export all History as CSV | Should |
| F12 | Export one session as CSV (copy to clipboard and the Web Share sheet) | Should |
| F13 | An in-progress session is restored after a reload or a crash | Should |
| F14 | Installable from Home Screen and works offline | Must |
| F15 | Undo the last event (for an accidental tap) | Could |

## Technical design

**Stack.** Vanilla HTML, CSS and JS with no framework, no build step and no backend. There are three files, `index.html` (with inline JS and CSS), `manifest.webmanifest` and `sw.js`, plus icons. All code runs on the phone. A static HTTPS host such as GitHub Pages is needed only to deliver the files once: iOS installs Home Screen apps from a URL, not from a local file, and the service worker and wake lock work only in a secure context (HTTPS). After installation, the app runs offline from the service worker cache.

**Clock and timestamps.**

- Every event is timed with the browser's monotonic clock, `performance.now()`. For a tap, the app uses `event.timeStamp`, which is on the same clock and is set when the touch is received rather than when the handler runs.
- The wall-clock time is derived as `performance.timeOrigin + t`. Intervals are computed only from monotonic values, so a system clock change mid-session can't distort them.
- The countdown stores `endAt` (monotonic) and wall-clock `endAtEpoch`. The display redraws on `requestAnimationFrame` from `endAt - now`, so ticks that are throttled or missed never cause drift.

**Screen-tap input.**

- A full-screen element listens for `pointerdown` (with `passive: true`).
- CSS `touch-action: none`, `user-select: none` and `-webkit-touch-callout: none` disable zoom, text selection and the long-press menu.
- Several fingers landing within 30 ms of each other count as one event.
- The handler records the timestamp first and then plays the click, so audio latency never affects the recorded time.

**Tap click sound.**

- When you press Start, the app renders a single 12 ms `AudioBuffer`: white noise passed through a band-pass filter at about 3.5 kHz, with a 1 ms attack and an exponential decay (time constant about 2 ms), at a gain of about 0.15. It sounds like a soft mechanical key.
- Each tap plays it through a new `AudioBufferSourceNode`. These are cheap, and overlapping taps don't cut each other off.
- The `AudioContext` is created with `latencyHint: 'interactive'`. The output delay on the phone adds roughly 10–30 ms before the click is heard, which doesn't affect the recorded timestamp.
- A Setup option sets the click volume to off, low or medium.

**Alarm.**

- The Start tap creates and resumes the `AudioContext`, which satisfies iOS's rule that audio must start from a user gesture. Start also sets `navigator.audioSession.type = 'playback'` so Silent Mode doesn't mute the click or the alarm. The volume is the media volume, not the ringer volume.
- The end is detected by the frame loop and by a backup `setTimeout`. When the page becomes visible again (`visibilitychange`), the app checks whether the end time has passed. If so, it goes straight to Alarm.
- **Chime sound.** A recorded singing-bowl strike (`bell.m4a`, about 16 s with a faded tail, decoded into an `AudioBuffer` when Start is tapped) rings three times, 5 s apart. The set of three repeats every 30 s until dismissed, starting a little quieter and reaching full volume by about 20 s. Dismissing fades the sound out over 0.4 s instead of cutting it. If the file can't be loaded, a synthesized chime plays instead: sine partials at ratios 1, 2, 2.76 and 5.4 in a rising four-note phrase every 2.5 s.
- The phrase repeats until you tap to dismiss. It's scheduled ahead on the audio clock, so playback stays smooth even if JS is busy.

**Keeping the screen on.**

- Requests `navigator.wakeLock.request('screen')` on Start and requests it again whenever the page becomes visible.
- For apps on the Home Screen this needs iOS 18.4 or later. The iPhone 17 ships with iOS 26.
- If the wake lock fails, a banner tells you to set Auto-Lock to Never.

**Persistence.**

- **In-progress session:** `{duration, startAtEpoch, endAtEpoch, events[]}` is written to `localStorage` on every tap. On launch, the session is resumed if its end time is still ahead; otherwise it is finalized into History and its Results are shown.
- Times taken from the monotonic clock aren't valid after a reload, so each event also stores its wall-clock time. That's the time source for a restored session.
- **History:** completed sessions are stored in IndexedDB, one record per session holding its raw event times, start time, duration and whether it was stopped early. Summary statistics are recomputed from the raw times when displayed, so a change to the analysis applies to past sessions too.
- On first launch the app calls `navigator.storage.persist()`. Safari's 7-day limit on script-written storage doesn't apply to Home Screen apps, but deleting the app deletes its data. Export History as CSV as a backup.

**PWA shell.**

- `manifest.webmanifest` sets `display: standalone`, a portrait orientation and the icons. `apple-touch-icon` and `apple-mobile-web-app-status-bar-style` are set for iOS.
- `sw.js` precaches the three files and serves them cache-first. The cache name is versioned so updates install cleanly.

**Results and History rendering.**

- Results is a table plus an inline SVG bar chart of the intervals, with a dashed line at the median, which a single unusually long or short interval barely moves.
- History is a table with one row per session: date and time, duration, tap count, mean, median, minimum and maximum interval. It is sorted newest first, and rows stopped early are marked.
- CSV export goes through `navigator.share` with a text file, falling back to `navigator.clipboard.writeText`.

## Interval analysis

Let t0 be the session start, t1 through tn the event times, and T the set duration. The wait before the first tap, t1 − t0, is settling-in time: it is usually much longer than the rest and would distort every statistic. So it isn't counted as an interval. The intervals run from tap to tap, giving m = n − 1 of them:

```latex
\Delta_i = t_i - t_{i-1}, \qquad i = 2, \dots, n
```

The wait before the first tap and the gap after the last event, T − (tn − t0), are shown separately as "Before first tap" and "After last tap". Neither is counted as an interval.

Because statistics are computed from the stored event times whenever they're shown, this rule applies to sessions recorded before it was introduced too.

The summary shows the tap count n, the mean, the median, and the minimum and maximum, with their positions in the sequence. The median is the middle value of the sorted intervals, or the average of the two middle values when n is even.

```latex
\bar\Delta = \frac{1}{m}\sum_{i=2}^{n}\Delta_i, \qquad \Delta_{\min} = \min_i \Delta_i, \qquad \Delta_{\max} = \max_i \Delta_i
```

The trend is the least-squares slope b of the intervals against their position i. If b is positive the intervals are lengthening; if negative, they're shortening. The slope is shown only when there are at least 5 intervals (n ≥ 6).

```latex
b = \frac{\sum_{i}(i-\bar\imath)(\Delta_i-\bar\Delta)}{\sum_{i}(i-\bar\imath)^2}
```

The statistics shown depend on the number of events. With n = 0 the screen shows "No taps were recorded." With n = 1 there are no intervals, so only the wait before the tap and the gap after it are shown. With n = 2, the single interval is shown as the mean, the median, the minimum and the maximum. Durations are displayed as m:ss.SSS, and the CSV stores raw milliseconds.

**Across sessions.** History computes the same four statistics for each session independently, one row per session. Sessions of different lengths are compared directly, and the duration column makes the difference visible.

## iOS constraints and risks

| Risk | Impact | Mitigation |
| --- | --- | --- |
| Locking the phone or switching apps suspends JS | Taps are missed and the alarm is late | Wake lock, plus a warning banner while Running. On return, check the end time and go to Alarm if it has passed. |
| Silent Mode or low media volume | The click and alarm are quiet or muted | Set navigator.audioSession.type = 'playback', and show a volume reminder at Start. Media volume still applies. |
| A palm or pocket touch while not looking at the phone | False events | Count only single touches (several fingers within 30 ms count once), and provide Undo for the last tap |
| Deleting the app from the Home Screen | History is lost | Persistent storage request plus History CSV export |
| The Home Screen app and Safari keep separate storage | Sessions aren't visible across them | Document it: always launch from the Home Screen icon |
| A tap that starts a scroll or gesture is lost | Missed events | `touch-action: none`, no scrollable content while Running, and `pointerdown` rather than `click` |

## Milestones and acceptance criteria

The build runs in three steps. Each is usable on the phone before the next begins.

1. **Core loop.** Setup with presets, Running with screen taps and the click sound, the chime alarm, Results with the table and statistics, and restoring an in-progress session. Hosted over HTTPS and installable.
2. **History.** IndexedDB storage, the History table, deleting sessions, and History CSV export.
3. **Polish.** The SVG chart, single-session CSV share and copy, undo, the click volume option, and offline caching through the service worker.

**Acceptance (tested on an iPhone 17 running iOS 26 from the Home Screen)**

- [ ] 100 rapid taps in 30 s are all recorded, each with an audible click, and with no zoom, text selection or scrolling.
- [ ] Each interval matches a slow-motion video reference to within ±5 ms.
- [ ] In a 24 min session with the phone left alone, the screen stays on and the chime sounds within 100 ms of zero, with Silent Mode on.
- [ ] Background the app at 10 min and return after the end time: it shows the alarm or results, and the first 10 min of taps are kept.
- [ ] Kill the app mid-session and relaunch: the session resumes with all taps.
- [ ] After 3 sessions, History shows 3 rows, newest first, whose mean, median, minimum and maximum match each session's Results.
- [ ] In airplane mode, the app opens from the Home Screen and works fully.
- [ ] The CSV opens in Numbers with the columns index, epoch\_ms, offset\_ms and interval\_ms. The first row's interval\_ms is blank.
