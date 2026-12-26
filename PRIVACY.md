# Privacy Policy

NotchNova is a local Mac app. It has no accounts, no analytics, no
advertising, and no tracking of any kind. This page lists exactly what
data the app stores, where it stays, and the few cases where anything
leaves your Mac — each one only when you turn that feature on.

## Data that stays on your Mac

Everything below is stored only on your Mac, in
`~/Library/Application Support/NotchNova/` (owner-only permissions)
and the app's own preferences. It is never uploaded anywhere.

- **Clipboard history** — text you copy, so you can paste it again
  from the island. Copies that password managers mark as concealed,
  transient, or auto-generated are never captured. You can turn
  capture off, delete single items, or clear everything in Settings.
- **Notes, to-dos, snippets, shelf items, launcher apps** — what you
  type or drop into the island. Shelf items store file paths and
  links, not copies of your files.
- **Settings** — appearance, tabs, timers, weather city, stock
  symbols you added, and similar preferences.
- **Activity counters** — today's screen time per app, key-press
  count (a number only, never which keys), focus minutes. These
  reset daily and never leave the Mac.

Settings → Data → **Clear all data** wipes all of the above in one
click. Deleting the app and the `NotchNova` folder above removes
every trace.

## Data that leaves your Mac (only when you use the feature)

These are the app's only network calls. Each sends the minimum
needed, over HTTPS, with no account and no identifier attached:

| Feature | Sent to | What is sent | When |
|---|---|---|---|
| Weather | Open-Meteo (`open-meteo.com`) | The city name you typed in Settings | Only if you set a city |
| Lyrics | LRCLIB (`lrclib.net`) | Artist, track and album name of the song playing | Only while music plays and lyrics are on |
| Stock ticker | Stooq (`stooq.com`) | The ticker symbols you added | Only if your watchlist is not empty |
| Web search / translate / dictionary | Google / macOS Dictionary | The text you typed in Search | Only when you press search |

Album artwork is loaded from the URL Spotify itself provides for the
playing track. Nothing else is fetched. There is no telemetry, no
crash reporting, no update ping, and no third-party SDK in the app.

## Permissions

Permissions are asked only when you first use a feature that needs
one — never all at launch. Each can be revoked anytime in
System Settings → Privacy & Security.

| Permission | Why | Asked when |
|---|---|---|
| Accessibility | Volume/brightness keys in the notch, window snapping, cursor/keystroke tools | You enable those features |
| Input Monitoring | Keystroke visualiser, typing sounds, reverse scroll | You enable those features |
| Screen Recording | Screen-recording tool | You start a recording |
| Calendar | Next event on the Home tab | You tap Enable Calendar |
| Reminders | Today's reminders in the More tab | You open that section |
| Camera | Camera Mirror tab | You open that tab |
| Microphone + Speech Recognition | Dictation | You start dictation |
| Location | Only so macOS reveals your Wi-Fi network name in the Wi-Fi card | You open that card |
| Automation (Spotify / Apple Music) | Playback control from the notch | First music control |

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

Questions about this policy: open an issue in the GitHub repository.
