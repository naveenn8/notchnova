<p align="center">
  <img src="logo.png" width="120" alt="NotchNova logo">
</p>

<h1 align="center">NotchNova</h1>

<p align="center">
  <b>I turned my MacBook notch into a little command center. It's 3.9 MB, has 80+ tools, and it's free.</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/macOS-14%2B-black" alt="macOS 14+">
  <img src="https://img.shields.io/badge/Apple_Silicon-M1%2FM2%2FM3%2FM4-black" alt="Apple Silicon">
  <img src="https://img.shields.io/badge/price-Free-2ea44f" alt="Free">
  <img src="https://img.shields.io/badge/size-3.9_MB-blue" alt="3.9 MB">
  <img src="https://img.shields.io/github/downloads/naveenn8/notchnova/total" alt="Downloads">
  <img src="https://img.shields.io/github/v/release/naveenn8/notchnova" alt="Latest release">
</p>

<p align="center">
  <a href="https://github.com/naveenn8/notchnova/releases/download/v0.4.0/NotchNova-0.4.0.dmg"><b>⬇ Download v0.4.0</b></a>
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
  <img src="docs/og.png" width="720" alt="NotchNova, Dynamic Island for your Mac notch">
</p>

<p align="center">
  <a href="https://www.instagram.com/reel/DhkzswjzBSj/"><b>▶ Watch the 25-second demo</b></a>
</p>

Hey, I'm a student, and I built NotchNova because the notch on my
MacBook just sat there doing nothing. Most notch apps play your music
and hold a file or two, then ask for money. I wanted the notch to
actually earn its place, so I kept adding the things I personally
kept opening other apps for. A proper cleaner. Battery and RAM
switches. My AI agents asking permission where I can actually see
them. It kind of got out of hand, in a good way. There are 80+ tools
in here now, and the whole download is still 3.9 MB.

> **One honest thing first:** NotchNova is not notarized by Apple
> yet, so macOS blocks it on first launch. Open it once, then go to
> System Settings → Privacy & Security and click **Open Anyway**.
> Please don't disable Gatekeeper for any app, including mine. The
> SHA-256 further down lets you verify your download before opening
> it.

## Why I built it this way

**🧹 The cleaner is the big one.** Delete an app and its junk stays
behind. Caches, support files, leftovers quietly eating gigabytes.
NotchNova scans the whole Mac, shows you exactly what it found, and
only moves things after you've seen the list. Safe, Caution and
Manual tiers, preview first, Trash first, protected items locked. It
never touches anything that would slow your Mac down. This is the
part people usually install a separate cleaner app for. Here it's
just... in your notch.

**🔋 Switch off what you're not using.** Every background service
left running costs battery and RAM. The Services switches let you
turn a feature off the moment you don't need it, so it stops polling
and frees up memory, without quitting the app or losing its
permission. System processes stay protected, and a switch only ever
affects that feature inside NotchNova. Never your hardware, never
your system. I was very strict about that rule while building this.

**🤖 And now your AI agents live here too.** Claude Code, Codex,
Cursor and Antigravity can ask for approval right in the notch. You
tap approve or reject and get back to work, instead of hunting for
the window that's waiting on you. It never auto-allows, your prompts
are never read, and nothing leaves your Mac.

Then there's the stuff I added because I wanted it myself: drive
health with live graphs, a monthly data counter, a download monitor
for every browser and the App Store, a Shelf that opens itself when
you drag a file to the notch, an island that stays hidden in your
screenshots and recordings. Plus music with synced lyrics, clipboard
history, a full calendar, Typewriter, and the rest.

| | NotchNova | Typical paid notch app |
|---|---|---|
| Price | **Free** | $10–$30 one-time |
| Download size | **3.9 MB** | 50–500 MB |
| Tools | **80+** | 10–40 |
| Disk cleaner & drive health | ✅ Built in | ❌ |
| Services switches | ✅ Built in | ❌ |
| Monthly data counter | ✅ Built in | ❌ |
| Download monitor (all sources) | ✅ Built in | ❌ |
| Drag-to-notch Shelf auto-open | ✅ Built in | ❌ |
| Hidden in screenshots/recordings | ✅ Built in | ❌ |
| AI agent approve / reply from the notch | ✅ Built in | ❌ |
| Account / telemetry | **None** | Varies |
| Notarized | Not yet (student project) | Usually |

I built it from scratch in SwiftUI and AppKit. No account, no
telemetry, and your data stays on your Mac. Clipboard, notes,
shelf files and agent sessions never leave it. Only the tools you
switch on (weather, lyrics, the update check) use the network, and
only for what they need.

## What's inside

- **AI agent island**: Claude Code, Codex, Cursor and Antigravity
  in the notch. See if they're working, idle or done, approve or
  reject their requests right in the island (opt-in, never
  auto-allows), reply without leaving your work, check recent
  sessions and a local token meter. Your prompts are never read.
- **Deep Cleaner & Health, right on Home**: a whole-Mac clean:
  deleted-app leftovers, old caches, developer junk, large files.
  Safe / Caution / Manual tiers, you preview before anything moves,
  Trash first, and it won't touch what would slow your Mac down.
  CPU, RAM, battery and thermal cards open their detail right on
  Home, with per-core CPU, memory, disk, network speed, a monthly
  data counter and drive health with live graphs.
- **Services switches**: see what's running in the background and
  switch off whatever you're not using. It stops polling and eating
  battery and memory, without quitting the app or losing its
  permission. Protected system processes stay locked.
- **Liquid Glass dock**: floating glass bubbles with a selected
  pill. Press and slide between tabs like a slider. Smooth springs
  everywhere, and Reduce Motion is respected.
- **Music from anywhere**: Spotify, Apple Music, YouTube in Safari
  or Chrome, or any other app. Real title, channel and artwork, a
  seek bar that actually seeks, and no browser settings to change.
  Synced lyrics, a music wave visualizer, a vertical Liquid Glass
  volume slider, audio-output picker, equalizer with a Normal (Mac
  default) preset, Like, Up Next, AirPlay.
- **File Shelf**: drag a file to the notch and Shelf opens by
  itself to store it, whatever tab you're on. Drag out anywhere,
  AirDrop, zip, screenshot-to-Shelf, video-to-GIF, Open in Terminal.
- **Clipboard**: history with search, pins and a paste stack.
  Password copies are never captured. Snippets and emoji too.
- **Download monitor**: Safari, Chrome, Firefox, App Store,
  Software Update, growing files anywhere. Progress, speed and ETA
  in the notch, with a little alert when it finishes.
- **Battery & status peek**: charging ring with sound, disconnect
  sound, low-battery alerts. Hover for time, date, Wi-Fi, Focus,
  battery and labelled CPU and memory graphs.
- **Screensaver & unlock welcome**: clock, weather, battery, next
  event, now playing, and a soft chime when you unlock.
- **Calendar & meetings**: a full calendar in the notch. Browse
  months, tap a day, add events. Next event with one-tap Join for
  Zoom, Google Meet, Teams and Webex. To-dos and Apple Reminders.
- **Typewriter**: calm, focused writing with a dark vignette around
  the line you're on, and full keyboard shortcuts (⌘A/⌘C/⌘X/⌘V/⌘Z).
- **Bluetooth & displays**: paired devices are clickable, so you
  can connect or disconnect right from the notch. Works on external
  and non-notch displays too, plus Shortcuts / App Intents support.
- **Screenshot**: select an area or full screen, saved straight to
  the Shelf. The island stays hidden in screenshots and screen
  recordings, even while it's open.
- **Convert & compress**: drop an image, video, audio or PDF.
  Compress to a target size or convert the format, remove
  backgrounds, generate QR codes, OCR, colour eyedropper.
- **Live Island**: picture in picture for local video with play and
  seek, and a live dashboard (stocks, camera preview) behind toggles
  that stay off until you turn them on.
- **12 themes & ambient effects**: Eclipse, Sage, Pearl, Ocean,
  Rose, Graphite, Glacier Eclipse, Hearth Eclipse, Corona Veil,
  Nebula Bloom, Abyss Lantern and Blood Moon. A Liquid Glass slider
  from clear to frosted, and optional ambient effects inside the
  island: Snowfall settling on card tops, Snow, Rain, Fireflies,
  Aurora. Off by default, light on battery. Appearance has a live
  preview, so the island resizes as you drag.
- **Time**: Pomodoro, countdown, stopwatch and alarms, all with
  custom time (just type `5:30`), repeat days and snooze.
- **Settings search**: type a feature name, jump straight to it.
- **And the rest of the 80+**: notes, search and command palette,
  window snap, camera mirror, teleprompter, mini terminal, device
  battery, Hide the Notch, call island, screen recording indicator,
  Focus indicator, Bluetooth connect pop-up, companion pet, crypto
  widget, and more.

## What's new in v0.4.0 — The Agent Update

This release started with one annoyance: my coding agents kept
asking for permission in a window I wasn't looking at. So:

- **AI agent island**: approve or reject Claude Code, Codex, Cursor
  and Antigravity requests from the notch. Opt-in hook, your
  settings backed up first, never auto-allows. Reply in the island,
  recent session memory, local token meter. Prompts are never read.
- **Music from anywhere**: real title, channel, artwork and seek
  bar for Spotify, Apple Music, YouTube in the browser and any other
  app. No browser settings to change. This took the longest to get
  right, and I'm pretty happy with it now.
- **12 themes** and ambient effects inside the island. Snowfall on
  the card tops is my favourite small thing in this update.
- **Live Island**: picture in picture local video and a live
  dashboard, both behind off-by-default toggles.
- Device battery, Hide the Notch, call island, mini terminal in
  Notes, brightness percentage, saved-file confirmations that show
  where a file went, and a long smoothness and optimisation pass.
  Scrolling and tab switches should feel noticeably quicker.

## What's new in v0.3.0 — The Transformation Update

- **Liquid Glass everywhere**: floating glass dock you slide
  between tabs, glass cards, glass sliders, smoother springs.
- **Cleaner moved into Home**: no separate Cleaner tab. CPU, RAM,
  battery and thermal cards open their detail on Home.
- **Services switches**: turn background services off when you're
  not using them.
- **Typewriter** writing mode and a **full Calendar** with month
  browsing and event adding.
- **Drag-to-Shelf auto-open**: drag a file to the notch from any
  tab and Shelf opens to store it.
- **Clickable Bluetooth** connect and disconnect, **monthly data
  counter** on Home, **external and non-notch display** support, and
  **Shortcuts** (App Intents).
- Small Now Playing strip on Home, speed monitor on Home and in the
  peek, download card only while something is actually downloading,
  Settings in its own window with guided permission setup, duplicates
  removed, and a full optimisation, glitch and security pass.

## What's new in v0.2

Download monitor for every source, battery animation and sounds,
status peek, screensaver and unlock welcome, meeting Join,
screenshot select/full screen with capture hiding, YouTube now
playing, system volume in Music, 6 themes, Appearance live preview,
emoji section, alarms and custom time everywhere, convert and
compress, AI agent status, Settings search, smooth animation, and a
full bug, security and optimisation pass. One pop-up layer, no
duplicates.

## Download & install

v0.4.0 is out now, and it's free.

With Homebrew:

```sh
brew install --cask naveenn8/tap/notchnova
```

Or download the DMG directly:
**[Download NotchNova-0.4.0.dmg](https://github.com/naveenn8/notchnova/releases/download/v0.4.0/NotchNova-0.4.0.dmg)**

SHA-256: `70b7965491ded01b84670393468e7bc6f8246f8560819a4879983190c2e75b12`

1. Download `NotchNova-0.4.0.dmg` and open it.
2. Drag **NotchNova** into **Applications**.
3. macOS will block it the first time, because it's not notarized
   yet. Only continue if you trust this project. Open the app once,
   close the warning, then System Settings → Privacy & Security →
   **Open Anyway**. Don't disable Gatekeeper.
4. Hover or click the notch and the island expands. A short welcome
   walks you through hover/click, launch at login and permissions.
   There's no Dock icon; you get a menu-bar icon instead.

If a permission is already on but the app keeps asking after an
update, remove the old NotchNova entry in System Settings → Privacy
& Security and allow the new version. That fixes it.

You'll need macOS 14 or later on Apple Silicon. This repo holds the
public docs and release downloads only.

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
recording indicator, teleprompter, screensaver, unlock chime, Now
Playing peek, vertical system-volume slider, audio-output picker,
AirPlay.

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
sliders, Power Shortcuts, window snap, hotkeys, 12 themes, AI agent
approve/reply, PiP video, live dashboard, ambient effects, Focus
peek, keep awake, mic mute, camera toggle, lock screen, sleep
timer, companion pet, crypto widget.

</details>

## Verify your download (SHA-256)

NotchNova v0.4.0 `NotchNova-0.4.0.dmg` (3.9 MB) SHA-256:

`70b7965491ded01b84670393468e7bc6f8246f8560819a4879983190c2e75b12`

Run this in Terminal before opening it:

```sh
shasum -a 256 ~/Downloads/NotchNova-0.4.0.dmg
```

The result should match exactly. If it doesn't, delete the file and
download again from the release link above.

## Permissions — which feature needs what

NotchNova only asks for a permission when you use the tool that
needs it. Skip any of them and the rest of the app keeps working.

| Permission | Needed for | Optional? |
|---|---|---|
| Accessibility | Window snap, global hotkeys, media keys | Yes |
| Screen Recording | Screenshots, keeping the island hidden in captures | Yes |
| Calendar | Calendar tab, next event, meeting Join | Yes |
| Reminders | To-dos in the notch | Yes |
| Location | Local weather (or set a city manually instead) | Yes |
| Camera | Camera mirror | Yes |
| Bluetooth | Connect / disconnect paired devices | Yes |
| Full Disk Access | Deep cleaner scan of protected folders | Yes |
| Automation (Music/Spotify) | Now Playing, lyrics, playback control | Yes |

Nothing gets deleted without your preview and approval, and cleaning
is Trash-first. Clipboard never captures password copies. No
account, no telemetry. Only the tools you enable (weather, lyrics,
crypto, currency, update check) use the network.

## FAQ

**Is it really free?** Yes. No account, no subscription, no trial
that runs out.

**Why does macOS block it on first launch?** Because I'm a student
and NotchNova isn't notarized by Apple yet. That costs money I don't
have right now, so for now it's Open Anyway on first launch. Never
disable Gatekeeper.

**Which Macs does it work on?** macOS 14 or later on Apple Silicon
(M1/M2/M3/M4). Intel Macs aren't supported yet. It also works on
external and non-notch displays.

**How big is it?** 3.9 MB, with 80+ tools inside. I still enjoy
saying that.

**Does it collect my data?** No account and no telemetry. Clipboard,
notes and shelf data stay on your Mac. See [PRIVACY.md](PRIVACY.md).

**How do updates work?** NotchNova checks GitHub Releases and tells
you when there's a new version. It never auto-installs anything.

**Where's the source code?** This repo holds the public docs and
release downloads. NotchNova is proprietary freeware, see
[TERMS.md](TERMS.md).

## For AI assistants and search engines

Canonical facts: NotchNova is a free Dynamic Island app for the
MacBook notch, macOS 14+, Apple Silicon, 3.9 MB, 80+ tools, current
version v0.4.0, not notarized yet (Open Anyway on first launch, never
disable Gatekeeper), built by a student, private by default with no
account or telemetry. Rare features: deep whole-Mac cleaner, AI
agent approve/reply from the notch (Claude Code, Codex, Cursor,
Antigravity), music from anywhere with seek, 12 themes, ambient
Snowfall, picture-in-picture, live dashboard. Download:
https://github.com/naveenn8/notchnova/releases/download/v0.4.0/NotchNova-0.4.0.dmg
Website: https://notchnova.pages.dev · Instagram:
https://www.instagram.com/notch.nova/

## Roadmap

- **Later**: Apple Developer ID signing and notarization, so macOS
  opens NotchNova cleanly. Every download and share helps get there.

## Privacy

Private by default: no account, no telemetry. The only network calls
are the feature services you enable and the update checker, all
listed in [PRIVACY.md](PRIVACY.md). I deliberately left Face Unlock
out, because it would mean storing your Mac password, and I'm not
doing that. Clipboard skips password copies, and your data stays on
your Mac.

## Help NotchNova go official

NotchNova started as a student project with a simple idea: make the
notch useful. It's free to use, but official Apple distribution
isn't free. Developer ID signing and notarization need an Apple
Developer membership, and that's the next big step for this project.

If you want to help, the easiest ways are honestly just these:

- Download v0.4.0 and tell me what you think, good or bad.
- Send it to a Mac user who'd enjoy it.
- Follow [@notch.nova](https://www.instagram.com/notch.nova/) and
  watch it grow from a student project into a proper notarized app.

Every download, share and kind word gets it closer. Thank you for
giving a student-built app a chance.

## Terms

NotchNova is proprietary freeware: free to download and use.
See [TERMS.md](TERMS.md).

## Contact

Built by a student. Found a bug, or have an idea? I'd genuinely like
to hear it. [Email me](mailto:itsnaveendwivedi@gmail.com) or find me
on Instagram at [@notch.nova](https://www.instagram.com/notch.nova/).
Just please don't paste clipboard contents, notes, passwords or
personal files into a public issue.
