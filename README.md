# NotchNova

A native macOS Dynamic Island that turns the MacBook camera notch into a
living control centre — music, timers, file shelf, clipboard, system health
and 80+ small tools, all in one expandable glass island. Built from scratch
in SwiftUI + AppKit. Local only: no account, no telemetry, no cloud.

> ~15,500 lines of Swift across 18 files · macOS 14+ · Apple Silicon

<!-- Screenshots coming soon -->

## Highlights

- **Island UI** — pill hugging the real notch, expands on hover/click/drag,
  peek + live activities (music, timer, battery, shelf), works over
  full-screen apps and across Spaces, floating pill on notch-less displays.
  Neutral Liquid Glass look with a continuous (squircle) corner curve.
- **Music** — Spotify / Apple Music now playing, artwork, scrubber,
  synced lyrics with click-to-seek (LRCLIB), volume/brightness HUD in the
  pill instead of the system overlay.
- **Focus & time** — Pomodoro, countdown, stopwatch with laps, 20-20-20
  break reminders, to-do, Apple Reminders, world clock, screen time and
  activity rings (all computed locally).
- **Files & clipboard** — drag-in file shelf (drag out anywhere, zip,
  AirDrop, image convert/compress, video-to-GIF, PDF merge), clipboard
  history with search and pins that never captures password-manager copies,
  OCR text capture and QR scanning via on-device Vision.
- **System** — CPU/RAM/thermal/battery health, a Trash-first cache cleaner
  with preview-before-delete, Wi-Fi/disk/USB info, Homebrew status,
  keyboard window snapping, camera guard, dictation (English + Hindi).
- **Command palette** — Control-Option-K anywhere: tabs, timers, Keep
  Awake, music, calculator, web search.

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
  data lives in `~/Library/Application Support/NotchNova/`.

## Download & install

NotchNova launches free. The first DMG will appear in
[Releases](../../releases) shortly.

1. Download the DMG from Releases and open it.
2. Drag **NotchNova** into **Applications**.
3. First launch: right-click the app → **Open** (or System Settings →
   Privacy & Security → **Open Anyway**). This one-time step is needed
   because the app is not yet notarized by Apple.
4. Hover or click the notch — the island expands. No Dock icon;
   a menu-bar icon is provided instead.

Requires macOS 14+ on Apple Silicon.

## Privacy

Local only: no account, no telemetry, no cloud. Full details in
[PRIVACY.md](PRIVACY.md).

## Free & premium

NotchNova is launching completely free. Later, a small one-time
premium unlock (₹200) will add extra features — the free version
stays free.
