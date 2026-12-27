# Privacy Policy

_Last updated for NotchNova v0.2.1._

NotchNova is a local Mac app. It has no accounts, no analytics, no
advertising, and no tracking of any kind. This page lists exactly what
data the app stores, where it stays, and the few cases where anything
leaves your Mac.

## Data that stays on your Mac

Everything below is stored only on your Mac, in
`~/Library/Application Support/NovaNotch/` (owner-only permissions)
and the app's own preferences. It is never uploaded anywhere.

- **Clipboard history** — text you copy, so you can paste it again
  from the island. Copies that password managers mark as concealed,
  transient, or auto-generated are never captured. You can turn
  capture off, delete single items, or clear everything in Settings.
- **Notes, to-dos, snippets, shelf items, launcher apps** — what you
  type or drop into the island. Shelf items store file paths and
  links, not copies of your files.
- **Settings** — theme and appearance (island size, corners, glass),
  tabs, timers and alarms (times, labels, repeat days, snooze),
  weather city, stock symbols you added, update-check preference,
  and similar preferences.
- **Download monitor** — watches download locations on your Mac
  (browser, App Store, Software Update and growing files) to show
  progress, speed and ETA in the island. File names and progress
  stay on your Mac; nothing about your downloads is uploaded.
- **Capture hiding & screenshots** — the island is hidden from
  screenshots and screen recordings, even while open. Screenshots
  you take with NotchNova (Select area or Full screen) are saved
  locally to the Shelf; they are not uploaded.
- **AI agent status** — shows the activity status of local AI tools
  (such as Claude Code, Codex or Cursor) in the island. NotchNova
  does not send your prompts, code, or files to any AI provider.
- **YouTube now playing** — when you play YouTube in Safari or
  Chrome, the island can show what is playing. The active tab's
  title and URL are read locally from your browser; the video ID
  is sent to YouTube only to fetch the thumbnail and channel name
  (see the table below). Your browsing history is not read.
- **Activity counters** — today's screen time per app, key-press
  count (a number only, never which keys), focus minutes. These
  reset daily and never leave the Mac.

Settings → Data → **Clear all data** wipes the data above, removes
the Launch at Login item, and preserves your update-check choice.
It does not delete files you created (recordings, screenshots,
Downloads/NotchNova outputs) or your system clipboard. For a full
uninstall, also delete the `NovaNotch` folder above,
`~/Library/Preferences/com.naveen.novanotch.plist`, and
`~/Library/LaunchAgents/com.naveen.novanotch.plist` if present.

## Data that leaves your Mac

These are the app's only network calls. Each sends the minimum
needed, over HTTPS, with no account and no identifier attached
beyond what a normal HTTPS request itself carries (such as your
IP address and a User-Agent header naming the app and its version,
which the receiving service can see as with any web request):

| Feature | Sent to | What is sent | When |
|---|---|---|---|
| Update checker | GitHub Releases (`github.com` / `api.github.com`) | A request for the latest NotchNova release info; no telemetry, no account, no device identifier | When you tap Check for Updates, and — if the optional daily auto-check is on (it is on by default; you can turn it off in Settings) — about once a day |
| Weather | Open-Meteo (`api.open-meteo.com` / `geocoding-api.open-meteo.com`) and Apple (reverse geocoding) | Your approximate coordinates (rounded to about 100 m) when location weather is on — sent to Open-Meteo for the forecast and to Apple only to name the locality — or the city name you typed, sent to Open-Meteo | Only when weather refreshes with location on, or if you set a city |
| Lyrics | LRCLIB (`lrclib.net`) | Artist, track and album name and duration of the song playing | Only while music plays and lyrics are on |
| Stock ticker | Stooq (`stooq.com`) | The ticker symbols you added | Only if your watchlist is not empty |
| Crypto widget | CoinGecko (`api.coingecko.com`) | A fixed request for Bitcoin (BTC) and Ethereum (ETH) prices in your Mac region's currency (USD if that currency is not quoted); no account, no identifier | Off by default; only if you turn the crypto widget on, at most every 5 minutes while it refreshes |
| YouTube now playing | YouTube (`www.youtube.com` oEmbed, `i.ytimg.com` thumbnail) | The video ID (as a watch URL) of the YouTube tab shown in the Music tab, to fetch its channel name, title and thumbnail | Once per video, only after you open the Music tab and a YouTube tab is shown there |
| Meeting join | Zoom / Google Meet / Teams / Webex, opened in your browser or app | The meeting link found in your calendar event | Only when you tap Join |
| Web search / translate | Google, opened in your browser | The text you typed in Search, as part of the Google Search/Translate page opened in your browser | Only when you press search/translate |
| Dictionary | macOS Dictionary | The word you looked up, handled by macOS Dictionary | Only when you use dictionary lookup |
| Album artwork | Spotify CDN (`i.scdn.co`, `mosaic.scdn.co`, `image-cdn-ak.spotifycdn.com`, `image-cdn-fa.spotifycdn.com`) | A request for the playing track's artwork | While Now Playing is active |
| Homebrew | Homebrew / GitHub | Installer download, package metadata, or packages you choose | Only when you start a Homebrew action; installs/upgrades run visibly in Terminal |

Album artwork is loaded only from allowlisted Spotify CDN hosts,
and YouTube thumbnails only from `i.ytimg.com`. The Safari/Chrome
active-tab title and URL are read locally (per-browser Automation
permission) only after you first open the Music tab, and only the
active tab — never other tabs or history.
Search/translate text is capped before it is opened in your browser;
do not search or translate secrets. Nothing else is fetched. There is no telemetry, no
crash reporting, and no third-party SDK in the app. The update
checker only reads public release information from GitHub; it does
not send your settings, files, clipboard, or any personal data.

## Help, diagnostics and About

- **Help & Support** and **About** are built into the app and
  link out to Instagram (@notch.nova) in your browser. Opening
  that link is your choice; Instagram then applies its own
  privacy policy.
- **Copy Diagnostics** copies a short, plain-text summary to your
  clipboard so you can paste it into a bug report if you choose:
  app version/build, macOS version, Mac architecture, basic
  display/notch information, and permission states only. It does
  **not** include clipboard contents, notes, file names or paths,
  passwords, or personal files, and nothing is sent anywhere until
  you paste it somewhere yourself. Please still review anything you
  paste into a public issue.

## Permissions

Important permissions are offered upfront in the first-run Welcome
(and anytime in Settings → Permissions), one tap at a time, each
explained in one line. Every permission is optional: skip any or all
and NotchNova still works; features that need a missing permission
ask in context or link to System Settings. Automation permission is
per target app (Spotify/Apple Music/browser) and macOS asks when
NotchNova first controls that app.
Some local counters/monitors are on by default (clipboard capture,
key-press count without key content, screen-time per app, Caps Lock
and drag-snap monitors, screenshot/download folder watchers); their
data stays on this Mac and capture/features can be turned off or
cleared in Settings. On a fresh install, Spotify/Apple Music polling
starts only after you first open Now Playing. Each can be revoked anytime in
System Settings → Privacy & Security.

| Permission | Why | Asked when |
|---|---|---|
| Accessibility | Volume/brightness keys in the notch, window snapping, cursor/keystroke tools | Welcome / Settings → Permissions, or when you enable those features |
| Input Monitoring | Keystroke visualiser, typing sounds, reverse scroll | Welcome / Settings → Permissions |
| Screen Recording | Capture/OCR and screen-recording tools (screenshot-to-Shelf file watching does not need it) | Welcome / Settings → Permissions |
| Calendar | Next event on the Home tab | Welcome / Settings → Permissions |
| Reminders | Today's reminders in the More tab | Welcome / Settings → Permissions |
| Camera | Camera mirror in Tools | Welcome / Settings → Permissions |
| Microphone + Speech Recognition | Dictation | Welcome / Settings → Permissions |
| Location | One-shot local weather (rounded, never tracked) and Wi-Fi network name | Welcome / Settings → Permissions; weather only when you turn it on |
| Automation (Spotify / Apple Music / browser) | Now Playing, playback control, open source | Per app, when NotchNova first controls it; checkable in Settings → Permissions |
| Notifications | Timer and alert notifications | Welcome / Settings → Permissions |
| Bluetooth | Lists paired devices in Tools; never connects or sends data | Welcome / Settings → Permissions |
| Full Disk Access | Lets the cleaner scan protected folders for deleted-app leftovers and old caches; scan stays local and cleaning is preview + Trash-first | Optional, in Welcome / Settings → Permissions |

Dictation uses Apple's speech recognition; where macOS supports
on-device recognition it stays on the Mac, otherwise audio is
processed by Apple under Apple's privacy policy — the app itself
stores no audio.

## What never happens

- No data is sold, shared, or used for advertising.
- No account, sign-in, or identifier is created.
- Password-manager copies are never captured into clipboard history.
- Keystroke tools show key names on screen only; typed text is not
  recorded or stored.
- Files you drop on the shelf are referenced in place, never copied
  or uploaded. Cleaner tools move items to the Trash only, behind a
  confirmation — nothing is permanently deleted by the app.

## Contact

Built by a student. Questions about this policy, or feedback to
help improve NotchNova? [Contact us](mailto:itsnaveendwivedi@gmail.com),
open an issue in the project's GitHub repository, or see
@notch.nova on Instagram.
Email is sent by your own mail app only when you tap a contact
button; NotchNova itself sends nothing. The in-app contact button
pre-fills the app version/build and macOS version in the draft —
delete anything you do not want to share before sending.
Please do not paste passwords, clipboard contents, notes, or personal
files into a public issue.
