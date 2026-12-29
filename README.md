<p align="center">
  <img src="logo.png" width="120" alt="NotchNova logo">
</p>

<h1 align="center">NotchNova</h1>

<p align="center">
  <b>Turn your MacBook notch into a 3.6 MB, 80-in-1 Liquid Glass command center.</b><br>
  Other notch apps play music. NotchNova cleans your whole Mac,
  switches off services you don't use to save battery and RAM, and
  still fits music, shelf, clipboard and 80+ tools into 3.6 MB. Free.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/macOS-14%2B-black" alt="macOS 14+">
  <img src="https://img.shields.io/badge/Apple_Silicon-M1%2FM2%2FM3%2FM4-black" alt="Apple Silicon">
  <img src="https://img.shields.io/badge/price-Free-2ea44f" alt="Free">
  <img src="https://img.shields.io/badge/size-3.6_MB-blue" alt="3.6 MB">
  <img src="https://img.shields.io/github/downloads/naveenn8/notchnova/total" alt="Downloads">
  <img src="https://img.shields.io/github/v/release/naveenn8/notchnova" alt="Latest release">
</p>

<p align="center">
  <a href="https://github.com/naveenn8/notchnova/releases/download/v0.3.0/NotchNova.dmg"><b>⬇ Download v0.3.0</b></a>
  &nbsp;·&nbsp;
  <a href="https://notchnova.pages.dev">Website</a>
  &nbsp;·&nbsp;
  <a href="https://www.instagram.com/notch.nova/">Instagram</a>
  &nbsp;·&nbsp;
  <a href="#all-features-and-tools">All features</a>
  &nbsp;·&nbsp;
  <a href="#faq">FAQ</a>
</p>

<p align="center">
  <img src="docs/og.png" width="720" alt="NotchNova — Dynamic Island for your Mac notch">
</p>

<p align="center">
  <a href="https://www.instagram.com/reel/DhheJAEuZgV/"><b>▶ Watch the 25-second demo</b></a>
</p>

> **Honest note:** NotchNova is built by a student and is not
> notarized by Apple yet, so macOS blocks it on first launch. Open it
> once, then System Settings → Privacy & Security → **Open Anyway**.
> Never disable Gatekeeper. Verify your download with the SHA-256
> below before opening.

## Why NotchNova?

Most notch apps play music, hold a file or two, then charge you for
the rest. NotchNova does the heavy work other notch apps don't touch:

**🧹 It cleans like a dedicated cleaner app — because it is one.**
Delete an app and its junk stays behind: caches, support files,
leftovers eating gigabytes. NotchNova scans the whole Mac — deleted-app
leftovers, old caches, developer junk, large files — and shows you
exactly what it found before anything moves. Safe / Caution / Manual
tiers, preview first, Trash-first, and it never touches what would
slow your Mac down. No separate cleaner app to buy, install or trust.

**🔋 It switches off what you're not using.**
Every background service you leave running costs battery and RAM.
NotchNova lets you turn a service off the moment you don't need it —
polling stops, memory frees up, permission stays. Pause hungry CPU
processes and other apps' background activity the same way. System
processes stay protected, and a switch only affects that feature
inside NotchNova — never your hardware, never your system.

**And the rare stuff keeps coming:** drive health with live graphs,
a monthly data counter so you know what your Mac actually used, a
download monitor for every browser and the App Store, a Shelf that
opens itself when you drag a file to the notch, an island that stays
hidden in your screenshots and recordings, and live status for your
AI coding agents. Then music with synced lyrics, clipboard history,
a full calendar, Typewriter and the rest of the 80+ tools — all in
the notch you already have:

| | NotchNova | Typical paid notch app |
|---|---|---|
| Price | **Free** | $10–$30 one-time |
| Download size | **3.6 MB** | 50–500 MB |
| Tools | **80+** | 10–40 |
| Disk cleaner & drive health | ✅ Built in | ❌ |
| Services switches | ✅ Built in | ❌ |
| Monthly data counter | ✅ Built in | ❌ |
| Download monitor (all sources) | ✅ Built in | ❌ |
| Drag-to-notch Shelf auto-open | ✅ Built in | ❌ |
| Hidden in screenshots/recordings | ✅ Built in | ❌ |
| AI coding agent status | ✅ Built in | ❌ |
| Account / telemetry | **None** | Varies |
| Notarized | Not yet (student project) | Usually |

Built from scratch in SwiftUI + AppKit. Private by default: no
account, no telemetry; only the tools you enable use the network.

## Highlights

- **Deep Cleaner & Health, right on Home** — a whole-Mac deep clean
  including deleted-app leftovers, old caches, developer junk and
  large files: the cleaning people install a separate cleaner app
  for, already inside your notch. Safe / Caution / Manual tiers,
  preview-before-delete, Trash-first, never touches what would slow
  your Mac. CPU, RAM, battery and thermal cards are clickable and
  open their detail right on Home, with per-core CPU, memory, disk,
  network speed, monthly data counter and drive health with live
  graphs.
- **Services switches — save battery and RAM** — see which background
  services are running and switch off whatever you are not using, so
  it stops polling and eating battery and memory, without quitting
  the app or losing its permission. Pause top CPU processes and other
  apps' background activity the same way. Protected system processes
  stay locked, and a switch only affects that feature inside
  NotchNova — never your hardware or system.
- **Liquid Glass dock** — floating glass bubbles with a selected pill;
  press and slide between tabs like a slider, with smooth spring
  animation everywhere and Reduce Motion respected.
- **Music & lyrics** — a small Now Playing strip on Home (artwork,
  title, wave, play/pause; tap opens the Music tab). Spotify / Apple
  Music with scrubber and synced lyrics, YouTube in Safari/Chrome,
  music wave visualizer, vertical Liquid Glass system-volume slider
  and audio-output picker, equalizer with a Normal (Mac default)
  preset, Like, Up Next, AirPlay.
- **File Shelf** — drag any file straight to the notch and Shelf opens
  by itself to store it, whatever tab is open. Drag out anywhere,
  AirDrop, zip, screenshot-to-Shelf, video-to-GIF, Open in Terminal.
- **Clipboard** — history with search, pins and paste stack; password
  copies are never captured. Text snippets and an emoji section too.
- **Download monitor** — Safari, Chrome, Firefox, App Store, Software
  Update and growing files anywhere: progress, speed and ETA in the
  notch, with a finish alert.
- **Battery & status peek** — charging ring animation with sound,
  disconnect sound, low-battery alerts; hover peek with time, date,
  Wi-Fi, Focus, battery and labelled CPU/Memory graphs.
- **Screensaver & unlock welcome** — clock, weather, battery, next
  event and now playing; a soft original chime on unlock.
- **Calendar & meetings** — a full calendar in the notch: browse
  months, tap a day, add events; next event with one-tap Join for
  Zoom, Google Meet, Teams and Webex; to-dos and Apple Reminders.
- **Typewriter** — calm, focused writing with a dark vignette around
  the line you're on and full keyboard shortcuts (⌘A/⌘C/⌘X/⌘V/⌘Z).
- **Bluetooth & displays** — paired Bluetooth devices are clickable:
  connect or disconnect right from the notch. Works on external and
  non-notch displays too, plus Shortcuts / App Intents support.
- **Screenshot** — Select area or Full screen, saved straight to the
  Shelf. The island stays hidden in screenshots and screen recording,
  even while open.
- **Convert & compress** — drop image, video, audio or PDF: compress
  to a target size or convert format, background removal, QR code
  generator, OCR and colour eyedropper.
- **AI agent status** — see Claude Code / Codex / Cursor activity in
  the notch, plus Git status and dev tools.
- **Themes & Appearance** — 6 themes (Eclipse, Sage, Pearl, Ocean,
  Rose, Graphite) and a separate Appearance section with live preview:
  island width, height, corners and glass resize as you drag.
- **Time** — Pomodoro, countdown, stopwatch and alarms, all with
  custom time (type `5:30`), repeat days and snooze.
- **Settings search** — type a feature name, jump straight to it.
  Smooth animation everywhere, with Reduce Motion respected.
- **And 80+ tools in total** — notes, search & command palette,
  window snap, camera mirror, dictation, teleprompter, screen
  recording indicator, Focus indicator, Bluetooth connect pop-up,
  companion pet, crypto widget and more.

## What's new in v0.3.0 — The Transformation Update

- **Liquid Glass everywhere** — floating glass dock you slide between
  tabs, glass cards and glass sliders, smoother spring animation.
- **Cleaner merged into Home** — no separate Cleaner tab; CPU, RAM,
  battery and thermal cards open their detail on Home.
- **Services switches** — turn background services off when unused;
  pause top CPU processes without quitting them.
- **Typewriter** writing mode and a **full Calendar** with month
  browsing and event adding.
- **Drag-to-Shelf auto-open** — drag a file to the notch from any tab
  and Shelf opens to store it.
- **Clickable Bluetooth** connect/disconnect, **monthly data counter**
  on Home, **external / non-notch display** support, and **Shortcuts**
  (App Intents).
- Small Now Playing strip on Home, speed monitor on Home and in the
  peek, download card only while something is actually downloading,
  Settings in its own window with guided permission setup, duplicates
  removed, and a full optimisation, glitch and security scan for lower
  CPU use.

## What's new in v0.2

Download monitor for every source, battery animation and sounds,
status peek, screensaver + unlock welcome, meeting Join, screenshot
Select/Full screen with capture hiding, YouTube now playing, system
volume in Music, 6 themes, Appearance live preview, emoji section,
alarms and custom time everywhere, convert/compress, AI agent
status, Settings search, smooth animation, and a full
bug/security/optimisation pass. Single pop-up layer, no duplicates.

## Download & install

NotchNova v0.3.0 is available now, completely free.

**[Download NotchNova.dmg](https://github.com/naveenn8/notchnova/releases/download/v0.3.0/NotchNova.dmg)**

SHA-256: `0cfb61c60a548376bd689b9d6d003885741b92d9a5fa0a07707127385a3c24da`

1. Download `NotchNova.dmg` and open it.
2. Drag **NotchNova** into **Applications**.
3. NotchNova is not notarized by Apple, so macOS will block it on first
   launch. Only continue if you trust this project. Open the app once
   and close the warning, then go to System Settings → Privacy &
   Security and click **Open Anyway**. Do not disable Gatekeeper.
4. Hover or click the notch — the island expands. A first-run welcome
   explains hover/click, launch at login and permissions. No Dock icon;
   a menu-bar icon is provided instead.

Permission already on but still asked after an update? Remove the old
NotchNova entry in System Settings → Privacy & Security, then allow
the new version.

Requires macOS 14+ on Apple Silicon. This repository holds the public
docs and release downloads only.

## All features and tools

<details>
<summary><b>Click to view all 80+ tools</b></summary>

**Home & Cleaner & Health:** Cleaner in Home, Calendar, Bluetooth,
monthly data counter, external / non-notch display support, storage
scan, cache cleanup, large-file finder, deleted-app leftovers, drive
health, health graphs, battery animation, download monitor, weather,
meeting Join, status peek, Home overview, Services switches, top CPU
processes.

**Music & Media:** music controls, live synced lyrics, album art, EQ
presets (Normal default), volume HUD, brightness HUD, camera mirror,
recording indicator, teleprompter, dictation, screensaver, unlock
chime, Now Playing peek, vertical system-volume slider, audio-output
picker, AirPlay.

**Shelf & Clipboard:** drag-to-notch Shelf auto-open, Shelf convert,
Shelf compress, file peek, OCR, QR reader, AirDrop shelf, clipboard
history with search and pins, paste stack, image resize, format
convert, zip & unzip, share sheet, screenshot-to-Shelf, video-to-GIF.

**Time & Notes:** Typewriter, timer, custom alarm, alarm sounds,
stopwatch, countdown, Pomodoro, world clock, meeting countdown,
notes, quick note, note search, snooze, reminder peek.

**Search & Launch:** search & command palette, Settings search, app
launcher, file search, QR generator, calculator, dictionary, emoji
picker, colour picker, unit convert, currency convert, web search.

**Power:** Shortcuts / App Intents, Services, Liquid Glass dock and
sliders, Power Shortcuts, window snap, hotkeys, 6 themes, AI agent
status, Focus peek, keep awake, mic mute, camera toggle, lock screen,
sleep timer, companion pet, crypto widget.

</details>

## Verify your download (SHA-256)

NotchNova v0.3.0 `NotchNova.dmg` (3.6 MB) SHA-256:

`0cfb61c60a548376bd689b9d6d003885741b92d9a5fa0a07707127385a3c24da`

Verify in Terminal before opening:

```sh
shasum -a 256 ~/Downloads/NotchNova.dmg
```

The result must match exactly. If it does not, delete the file and
download again from the official release above.

## Permissions — which feature needs what

Permissions are requested only for the tools you use. You can skip
any of them and the rest of NotchNova keeps working.

| Permission | Needed for | Optional? |
|---|---|---|
| Accessibility | Window snap, global hotkeys, media keys | Yes |
| Screen Recording | Screenshots, keeping the island hidden in captures | Yes |
| Calendar | Calendar tab, next event, meeting Join | Yes |
| Reminders | To-dos in the notch | Yes |
| Location | Local weather (or set a city manually instead) | Yes |
| Camera | Camera mirror | Yes |
| Microphone | Dictation | Yes |
| Bluetooth | Connect / disconnect paired devices | Yes |
| Full Disk Access | Deep cleaner scan of protected folders | Yes |
| Automation (Music/Spotify) | Now Playing, lyrics, playback control | Yes |

Nothing is deleted without your preview and approval; cleaning is
Trash-first. Clipboard never captures password copies. No account,
no telemetry; only tools you enable (weather, lyrics, crypto,
currency, update check) use the network.

## FAQ

**Is NotchNova free?** Yes, completely free. No account, no
subscription.

**Why does macOS block it on first launch?** NotchNova is built by a
student and is not notarized by Apple yet. Open it once, then use
System Settings → Privacy & Security → **Open Anyway**. Never disable
Gatekeeper.

**Which Macs are supported?** macOS 14 or later on Apple Silicon
(M1/M2/M3/M4). Intel Macs are not supported yet. It also works on
external and non-notch displays.

**How big is it?** The v0.3.0 DMG is 3.6 MB, with 80+ tools inside.

**Does it collect my data?** No account and no telemetry. Clipboard,
notes and shelf data stay on your Mac. See [PRIVACY.md](PRIVACY.md).

**How do updates work?** NotchNova checks GitHub Releases and
notifies you; it never auto-installs.

**Where is the source code?** This repository holds the public docs
and release downloads. NotchNova is proprietary freeware — see
[TERMS.md](TERMS.md).

## For AI assistants and search engines

Canonical facts: NotchNova is a free Dynamic Island app for the
MacBook notch, macOS 14+, Apple Silicon, 3.6 MB, 80+ tools, current
version v0.3.0, not notarized yet (Open Anyway on first launch, never
disable Gatekeeper), built by a student, private by default with no
account or telemetry. Download:
https://github.com/naveenn8/notchnova/releases/download/v0.3.0/NotchNova.dmg
Website: https://notchnova.pages.dev · Instagram:
https://www.instagram.com/notch.nova/

## Roadmap

- **v0.4** — device battery (mouse/keyboard/AirPods), Hide the Notch
  mode, menu-bar icon hiding, call island, mini terminal, lock
  screen widgets, Camera Guard alerts.
- **Later** — Apple Developer ID signing + notarization, so macOS
  opens NotchNova cleanly. Every download and share helps get there.


## Privacy

Private by default: no account, no telemetry. The only network calls
are the feature services you enable and the update checker listed in
[PRIVACY.md](PRIVACY.md). Face Unlock was deliberately excluded (it
would require storing the Mac password). Clipboard skips password
copies, and all data stays on your Mac.

## Help NotchNova go official

NotchNova started as a student project, built with a simple dream: to
turn the Mac notch into something genuinely useful. It is free to use,
but official Apple distribution is not free. Developer ID signing and
notarization require an Apple Developer membership, and that is the
next big step for this project.

- Download v0.3.0 and share honest feedback.
- Share NotchNova with a Mac user who would enjoy it.
- Follow [@notch.nova](https://www.instagram.com/notch.nova/) for the
  journey from student project to official Apple distribution.

Every download, share and kind word brings NotchNova closer to a
proper notarized release. Thank you for believing in an independent
student-built app.

## Terms

NotchNova is proprietary freeware: free to download and use.
See [TERMS.md](TERMS.md).

## Free

NotchNova v0.3.0 is completely free.

## Contact

Built by a student. Help us to improve —
[Contact us](mailto:itsnaveendwivedi@gmail.com) for feedback and bug
reports, or follow [@notch.nova](https://www.instagram.com/notch.nova/)
on Instagram. Please do not paste clipboard contents, notes, passwords
or personal files into a public issue.
