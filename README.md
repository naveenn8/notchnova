<p align="center"><img src="logo.png" alt="NotchNova logo" width="160"></p>

<h1 align="center">NotchNova</h1>

<p align="center">
  A Dynamic Island for your Mac notch — music, timers, file shelf,
  clipboard, system health and 80+ small tools in one expandable island.
</p>

Built from scratch in SwiftUI + AppKit. Local only: no account, no
telemetry, no cloud. Closed-source freeware, free to download.

> **A small note before you download:** NotchNova is built by a student
> and is not notarized by Apple yet, so macOS will block it on first
> launch. Only continue if you trust this project. Your support can
> help NotchNova reach official Apple distribution with Developer ID
> signing and notarization.

Current version: **v0.1** — first public release, available now.

<p align="center">
  <a href="https://github.com/naveenn8/notchnova/releases/tag/v0.1"><strong>⬇ Download NotchNova v0.1 for Mac</strong></a>
</p>

> ~17,400 lines of Swift across 18 files · macOS 14+ · Apple Silicon

## ⚠️ If NotchNova does not open

NotchNova is not notarized by Apple yet, so macOS may block the first launch. This is expected.

1. Drag **NotchNova.app** into **Applications**.
2. Open **Applications** and double-click **NotchNova** once.
3. If macOS shows a warning, click **Done** or close the warning. Do not move the app to Trash.
4. Open **System Settings → Privacy & Security**.
5. Scroll down to the **Security** section.
6. Next to “NotchNova was blocked”, click **Open Anyway**.
7. Enter your Mac password or use Touch ID if asked, then click **Open**.
8. NotchNova will open normally after this one-time step.

Only continue if you trust this project. Do **not** disable Gatekeeper and do **not** run Terminal commands to remove quarantine.

If **Open Anyway** is not visible, try opening NotchNova from Applications once more, then return to **System Settings → Privacy & Security**.


## Highlights

- **Island UI** — pill hugging the real notch, expands on hover/click/drag,
  peek + live activities (music, timer, battery, shelf), works over
  full-screen apps and across Spaces, floating pill on notch-less displays.
  NotchNova's own eclipse design sampled from its logo: charcoal-slate
  surfaces, copper-sunrise-gold corona accents, bottom dock navigation
  with an eclipse-ring selection and balanced island corners.
- **Music** — Spotify / Apple Music now playing, artwork, scrubber,
  synced lyrics with click-to-seek (LRCLIB), double-click artwork to open
  the source, and a large volume/brightness HUD below the notch.
- **Focus & time** — Pomodoro, countdown, stopwatch with laps, 20-20-20
  break reminders, to-do, Apple Reminders, world clock, screen time and
  activity rings (all computed locally).
- **Files & clipboard** — drag-in file shelf with screenshot-to-Shelf
  (drag out anywhere, zip,
  AirDrop, image convert/compress, video-to-GIF, PDF merge), clipboard
  history with search and pins that never captures password-manager copies,
  OCR text capture and QR scanning via on-device Vision.
- **System** — CPU/RAM/thermal/battery health, a thorough Trash-first
  cleaner for deleted-app leftovers and old caches with preview-before-delete
  (active/recent caches are protected so cleaning does not slow your Mac),
  exact-location or manual-city weather, Wi-Fi/disk/USB info, Homebrew status,
  keyboard window snapping, camera mirror, dictation (English + Hindi).
- **Search & command palette** — Search inside your Mac with Spotlight or
  search on Google; Control-Option-K anywhere for tabs, timers, Keep Awake,
  music and calculator.

## v0.1 — first release

- **Update checker** — check GitHub Releases for a newer version manually,
  with an optional once-a-day automatic check (on by default, can be turned
  off in Settings). It reads public release information over HTTPS only;
  no telemetry and no identifiers beyond a normal HTTPS request/User-Agent.
  See [PRIVACY.md](PRIVACY.md).
- **Help & Support** — built-in help, install/Gatekeeper and permissions
  guidance, and links to report a bug or request a feature.
- **Copy Diagnostics** — copies app version/build, macOS version,
  architecture, basic display/notch info and permission states only, so
  you can paste it into a bug report. No clipboard, notes or personal files.
- **About** (Built by Naveen Kumar) and a **first-run welcome** with
  important permissions upfront — each optional, explained in one line,
  allowed one tap at a time, skippable.
- Launch at login uses the existing LaunchAgent; important permissions are offered upfront in Welcome (and anytime
  in Settings → Permissions); every one is optional and skippable.

## Engineering notes

- **One blur pass.** Nested glass/material layers caused visible lag;
  the island uses a single glass/vibrancy pass with flat translucent cards.
- **Shadow clipping.** The panel is exactly island-sized, so a SwiftUI
  shadow was clipped at the window bounds and showed as a faint line on
  the bottom corners. Depth now comes from the window's own shadow,
  which macOS draws outside the bounds following the island's alpha shape.
- **Idle cost ≈ 0.** Advanced optimisation pass: publish-on-change only,
  timer tolerance everywhere, no redraws or disk writes while collapsed,
  throttled/debounced persistence, capped caches. Activity Monitor shows
  ~0% CPU at idle.
- **Launch at login** via a LaunchAgent plist — ad-hoc signing makes
  `SMAppService` registration fail, so the proven route is used instead
  of shipping a broken toggle.
- **Privacy by design.** Face Unlock was deliberately excluded (it would
  require storing the Mac password). Clipboard skips password managers,
  activity tracking counts keystrokes without recording content, and all
  data lives in `~/Library/Application Support/NovaNotch/`.
- **Services, only when used:** Open-Meteo (weather), LRCLIB (lyrics),
  Stooq (stocks), Google Search/Translate opened in your browser,
  macOS Dictionary, and GitHub Releases for the update checker.
  No account, no telemetry, no cloud sync.

## Download & install

NotchNova v0.1 is available now, completely free.

**[Download NotchNova.dmg](https://github.com/naveenn8/notchnova/releases/download/v0.1/NotchNova.dmg)**

SHA-256: `442a2a659465763d0fa4438f73273948f13c1c16fdd7c1e9b1855f69159b7eeb`

1. Download `NotchNova.dmg` and open it.
2. Drag **NotchNova** into **Applications**.
3. NotchNova is not notarized by Apple, so macOS will block it on first
   launch. Only continue if you trust this project. Open the app once
   and close the warning, then go to System Settings → Privacy &
   Security and click **Open Anyway**. Do not disable Gatekeeper.
4. Hover or click the notch — the island expands. A first-run welcome
   explains hover/click, launch at login and permissions. No Dock icon;
   a menu-bar icon is provided instead.

Requires macOS 14+ on Apple Silicon. The source code is private and is
not published in this repository; this repo holds the public docs
and release downloads only.

## Privacy

Local only: no account, no telemetry, no cloud. The only network calls
are the feature services and the GitHub Releases update checker listed
in [PRIVACY.md](PRIVACY.md).

## Help NotchNova go official

NotchNova started as a student project, built with a simple dream: to
turn the Mac notch into something genuinely useful. It is free to use,
but official Apple distribution is not free. Developer ID signing and
notarization require an Apple Developer membership, and that is the
next big step for this project.

If NotchNova makes your Mac feel a little more alive, you can help it
grow:

- Download v0.1 and share honest feedback.
- Report bugs and request features through GitHub Issues.
- Share NotchNova with a Mac user who would enjoy it.
- Follow [@notch.nova](https://www.instagram.com/notch.nova/) for the
  journey from student project to official Apple distribution.

Every download, share and kind word brings NotchNova closer to a
proper notarized release. Thank you for believing in an independent
student-built app.

For help, use Help & Support / Copy Diagnostics in the app or open an
issue here. Please do not paste clipboard contents, notes, passwords
or personal files into a public issue.

## Terms

NotchNova is proprietary freeware: free to download and use, with no
source-code licence. See [TERMS.md](TERMS.md).

## Free & premium

NotchNova v0.1 is completely free. Later, a small one-time
premium unlock (₹200) may add extra features — the free version
stays free.

## Contact

Help us to improve — message me directly to help improve NotchNova:
naveen93699@gmail.com or itsnaveendwivedi@gmail.com — or use
Help & Support inside the app. Bug reports and feature requests
can also go to github.com/naveenn8/notchnova/issues.
