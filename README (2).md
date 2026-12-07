# 🔗 FlashDrop — By Jass

**A smart URL dropper, in just a blink of an eye.**

FlashDrop is a Chromium (Manifest V3) extension that watches the Phantom Dropper website running in your browser, detects newly appearing ticket-drop cards, extracts each card's Ticketmaster event URL, and instantly opens that URL in the tab or tabs you choose. It only detects and delivers URLs. It does not select seats, check out, or pay.

---

## Features

- **Automatic card detection.** New drop cards are spotted with an event-driven MutationObserver. There is no polling.
- **No clicking required.** FlashDrop reads each new card's URL for you, by simulating a drag first and, if that gives nothing, by opening the card, reading the URL and closing it again.
- **Multi-tab dispatch.** Send every URL to one or many destination tabs, including duplicated tabs and different account sessions.
- **Smart duplicate pool.** If you are already working on a destination tab, FlashDrop leaves it alone and delivers links to duplicates of it instead (see below).
- **Duplicate protection.** The same card or URL is never dispatched twice in a session.
- **Original URLs preserved.** URLs are passed on exactly as found, with no parameter changes.
- **Live statistics and activity log.** Millisecond timestamps (`HH:MM:SS.mmm`), detection and dispatch times, destination tabs and status for every drop.
- **Sound notification.** A short two-tone chime plays after each successful dispatch, even when the popup is closed.
- **Runs in the background.** Monitoring continues whether or not the popup is open, and survives service worker restarts.
- **Pause and resume.** Suspend monitoring without losing the session.
- **Privacy focused.** Only the Phantom site you choose is ever inspected. No network requests are made and no data leaves your browser.

---

## Installation

1. Download or clone this repository.
2. Open `chrome://extensions` (or your Chromium browser's extensions page).
3. Turn on **Developer mode**.
4. Click **Load unpacked** and select the project folder (the one containing `manifest.json`).
5. Pin **FlashDrop** to the toolbar.

After updating the files, click the reload icon on the extension's card.

---

## Quick start

1. Open **Phantom Dropper** in a tab.
2. Click the FlashDrop icon. In the **Capture** tab, click **Use tab** (or paste the Phantom address), then **Save**. Allow the permission prompt for that site.
3. Open the **Dropper** tab and select your destination tab or tabs.
4. Back in **Capture**, press **START**, then switch to the Phantom tab.
5. When a new drop appears, its Ticketmaster URL is opened in your destination tab(s) automatically.

---

## The popup

### Capture tab

| Part | What it does |
| --- | --- |
| **Phantom Dropper address** | The Phantom site to monitor. **Use tab** fills in the active tab's address. **Save** stores it and asks for permission for that site only. Locked while a session is running. |
| **START** | Begins a new session. Unavailable until the Phantom address is saved and at least one destination tab is selected. |
| **PAUSE** | Suspends monitoring and keeps the session. |
| **RESUME** | Continues a paused session. |
| **STOP** | Ends the session permanently. The final stats stay visible. |
| **Status pill** | Shows IDLE, RUNNING, PAUSED or STOPPED. |
| **Hint line** | Tells you what to do next, for example to navigate to the Phantom tab, or that the monitor is not responding and the Phantom tab should be reloaded. |
| **Elapsed** | Running capture time, excluding paused time. |
| **Detected** | Number of drops detected this session. |
| **Dispatched** | Number of URLs successfully delivered. |
| **Dest. tabs** | Number of selected destination tabs. |
| **Last dispatch** | Timestamp of the latest successful dispatch. |
| **Latest event** | Name of the most recently detected drop. |
| **Activity** | Newest-first log. Each row shows the event name, detection time, dispatch time with the delay in ms, the URL, and a chip per destination tab marked ✓ or ✕. |

### Dropper tab

| Part | What it does |
| --- | --- |
| **Switch to destination after drop** | After a dispatch, brings the first destination tab to the front. |
| **If I'm already on it, duplicate the tab** | Turns on the smart duplicate pool (on by default). |
| **Open tabs list** | Every open tab with its favicon, title, site, window number and tab number. Click to select or deselect. The Phantom tab is shown but cannot be selected, and FlashDrop's own duplicates are marked and cannot be selected. |

The list refreshes automatically as tabs open, close or change.

---

## How detection works

Phantom shows a drop's Ticketmaster URL only after a card is dragged, right-clicked or opened, so FlashDrop does that work for you.

1. When you press START or RESUME, the cards already on the page are recorded as existing and are **not** dispatched.
2. A MutationObserver watches the Phantom page. New cards are recognised by their "Release Time" line, and each new card is queued and handled one at a time.
3. **Attempt 1: drag.** FlashDrop simulates the start of a drag on the card and reads any URL placed in the drag data. This is silent and opens nothing.
4. **Attempt 2: open the card.** If the drag gives nothing, FlashDrop clicks the card's seat-information section, reads the Ticketmaster URL from the popup that appears, sends it, then clicks outside the popup (or presses Escape) to close it. The next card is then handled.
5. The URL goes to the background worker, which checks it against the session's duplicate list, delivers it to your destinations, updates the stats and log, and plays the chime.

A card or URL that has already been handled in the session is ignored. Resumed sessions treat anything that appeared while paused as existing.

---

## Smart duplicate pool

Navigating a tab you are working on would wipe your progress, so FlashDrop protects it.

- If you are on a destination tab (it is the active tab in the focused window) when a drop arrives, that tab is **never navigated**.
- Each destination can have a pool of **at most 3 tabs**: your tab plus 2 duplicates.
- **Drop 1:** your tab is duplicated and the link goes only to the new duplicate.
- **Drop 2:** a second duplicate is created and gets the link.
- **Drop 3 onward:** no more tabs are created. Links alternate between the two duplicates.
- If you move to a duplicate and start working there, that tab becomes the protected one and the others are used instead.
- If you are on none of the pool tabs, the destination tab is simply reused.
- Closed duplicates are forgotten and recreated when needed.
- With "Switch to destination after drop" on, you are not pulled away from the tab you are working on.

Select only your main tab as the destination. Duplicates are managed automatically. Duplicating (rather than opening a blank tab) keeps the tab's browser session, which matters for multi-account and Private Tabs-style browsers.

---

## Project structure

```
FlashDrop/
├── manifest.json        Manifest V3 configuration and permissions
├── background.js        Service worker: sessions, deduplication, dispatch, duplicate pool, sound trigger
├── phantom-content.js   Injected into the Phantom site: card detection and URL extraction
├── popup.html           Popup markup
├── popup.css            Glass slab styling
├── popup.js             Popup logic: tabs list, controls, stats, log
├── offscreen.html       Offscreen document used to play the chime
├── offscreen.js         Chime generator (Web Audio)
└── assets/              Extension icons (16, 48, 128 px)
```

### How the parts talk to each other

- **Popup → background:** control commands (start, pause, resume, stop), destination and settings changes, status checks.
- **Content script → background:** one message per detected drop, with the URL, event name and detection time.
- **Background → tabs:** `chrome.tabs` is used to read, update and duplicate destination tabs.
- **Background → offscreen document:** plays the chime.
- **Background → content script:** a control record in `chrome.storage.local` tells the content script when to start or stop observing, so it never runs when capture is idle or paused.

### Permissions

| Permission | Why |
| --- | --- |
| `tabs` | List tabs, read titles and favicons, update and duplicate destination tabs. |
| `storage` | Keep settings, session state, the log and deduplication data. |
| `scripting` | Inject the monitor into the Phantom tab only. |
| `offscreen` | Play the notification sound while the popup is closed. |
| Optional host permission | Requested at runtime for the single Phantom site you save, and nothing else. |

### Stored data

All data lives in `chrome.storage.local`: your settings, the session counters, the activity log (last 200 entries), the deduplication list (last 600 URLs) and the duplicate pool record. Nothing is sent anywhere.

---

## Troubleshooting

| Problem | What to try |
| --- | --- |
| START is greyed out | Save the Phantom address and select at least one destination tab. |
| "No matching tab is open" hint | Open the Phantom site in a tab. The address must be on the saved site. |
| "Monitor is not responding" hint | Reload the Phantom tab. |
| Drops are not detected | Make sure the status is RUNNING and the Phantom tab is open. Cards that were already on the page at START are ignored. Open the activity log to see whether a drop was detected but failed to dispatch. |
| Destination tab was not updated | The tab may have been closed. Reselect your destinations in the Dropper tab. |
| Destinations lost after a browser restart | Tab IDs change on restart, so the selection is cleared by design. Select the tabs again. |
| Popup corners look square | Chrome draws the popup window frame, so extensions cannot round that outer rectangle. |

---

## Limitations

- Detection is built around Phantom's current page layout, using the "Release Time" line to find cards and the seat-information section to open them. If Phantom changes its design, the extension may need an update.
- Cards drawn in a way that page scripts cannot read, such as closed shadow roots or canvas rendering, cannot be detected.
- A URL that has already been dispatched in the session is not dispatched again, even for a new card of the same event.
- While a card is being opened to read its URL, you may briefly see its popup flash open and close.

---

## Disclaimer

FlashDrop is an independent tool and is not affiliated with or endorsed by Phantom or Ticketmaster. It only opens URLs in your own tabs and does not automate seat selection, checkout or payment. You are responsible for using it in line with the terms of the websites involved.

---

## License

Add your preferred license here.

---

**FlashDrop — By Jass.** *A smart URL dropper, in just a blink of an eye.*
