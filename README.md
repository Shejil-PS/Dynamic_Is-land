# Dynamic Island for Windows

A small always-on-top pill at the top of the screen that opens into a compact
440 × 236 card. It is free, runs from a folder, and keeps everything local.

![The eight pinned widget cards](screenshot-all.png)

Above: the eight widget cards pinned to the desktop, drawn from live app state —
240 × 56 for clock, battery and focus; 240 × 108 for world clock, weather,
to-do, stats and photos.

## The nine tabs

| Tab | What you get |
| --- | --- |
| **Apps** | Open windows with a visible title. Click a row to bring that window to the front; the window you are using gets an "In front" badge. |
| **Media** | Now-playing title, artist and app from the Windows media session, with previous / play-pause / next, click-to-seek and an equalizer in the pill. |
| **Clip** | Clipboard history (text and images). Click to copy back, **pin** an entry so it survives "Clear all", × to forget it. |
| **Alerts** | Notifications you push to the local API, newest first. |
| **Desk** | Volume and brightness sliders, Wi-Fi and Bluetooth switches, night-light and focus shortcuts, screenshot / snip / record buttons, and six app slots. |
| **Widgets** | Clock, world clock, weather, to-do, batteries, focus timer, PC stats and photos — each switchable, each pinnable to the desktop as its own rounded card: 240 × 56 for the one-line widgets (clock, battery, focus) and 240 × 108 for the ones with a list or bars (world, weather, to-do, stats, photos). |
| **Games** | A slim 240 × 22 strip (CPU / GPU / RAM, optional FPS) that appears at the top right while a fullscreen game is in front. |
| **Agents** | Claude Code, Codex, Hermes, Antigravity and custom agents: working / idle / needs-you, with an attention dot on the pill. |
| **Shelf** | Send files to your phone: start sharing, scan the QR code, download over the local network, then stop. |

## HUD pop-ups

Volume, brightness, battery, charger and headphones changes show a slim 196 × 32
capsule over the pill for about two seconds — including changes made with the
keyboard outside the app.

## Install

Download the release zip, check the SHA256 in `Is-land/SHA256SUMS.txt`, extract
it somewhere permanent and run `Dynamic Island.exe`. The tray menu has **Show
island**, **Hide island**, **Always on top**, the clipboard options, **Style**,
**Show on**, **Start with Windows**, and **Stop sharing files** while a shelf is
open.

The published zip is the 0.1.0 build: the island, the four tabs (Apps, Media,
Clip, Alerts), the tray menu and the local API. The Desk, Widgets, Games, Agents
and Shelf tabs and the pinned widget cards live in this repository, so run it
from source for those:

```bat
npm install
npm run dev
```

`npm run build` compiles it and `npm start` runs the build.

Settings live in `%APPDATA%\dynamic-island\config.json`; clipboard history in
`clipboard.json`, the to-do list in `todo.json`, widget positions in
`widget-positions.json`.

## Windows limits

- **Brightness** works through WMI on internal laptop panels. External monitors
  need DDC/CI, which is not implemented, so the slider shows "—" there.
- **Night light** and **Focus Assist** have no documented API; the buttons open
  the real Windows settings page instead of editing undocumented registry blobs.
- **Screen recording** writes WebM. If `ffmpeg` is on `PATH` the WebM is
  converted to MP4 and the WebM removed.
- **FPS** in the game strip needs PresentMon: point `gameStrip.fpsSource` at
  `PresentMon.exe` (Games tab → Set). Without it the FPS cell stays hidden and
  the strip shows CPU / GPU / RAM only.
- **Weather** is the only outbound request and only runs when the weather widget
  is switched on (Open-Meteo, no key).
- **Shelf** binds a token-gated read-only LAN server while sharing is on, and
  Windows Firewall will ask once. It stops on Quit, after 15 minutes idle, or
  from Stop. Nothing is reachable while sharing is off. On a locked-down
  machine the OS can turn the listener into loopback-only; the panel says so and
  hides the QR instead of showing a code a phone cannot use.
- **Wi-Fi / Bluetooth switches** use the Windows radio API; if Windows denies
  access the switch simply stays where it was.
- One island on one chosen display.

## Local API

Loopback only, `http://127.0.0.1:7337` (falls back to 7338–7342, then a random
port; read it from `/api/health`). No authentication, but it never leaves the
machine.

| Method | Path | Body | Does |
| --- | --- | --- | --- |
| `GET` | `/api/health` | — | `{ok, version, port, uptimeMs}` |
| `GET` | `/api/state` | — | Full state: apps, media, clipboard, alerts, system, agents, todos, share, config |
| `GET` | `/api/events` | — | Server-sent events; every change as `event: state` |
| `POST` | `/api/notify` | `{title, body, app, icon}` | Adds an alert |
| `POST` | `/api/expand` | — | Expands the island once |
| `POST` | `/api/pin` | `{pinned}` | Pins or unpins (`null` toggles) |
| `GET` | `/api/clipboard` | — | `{entries}` |
| `POST` | `/api/clipboard/copy` | `{id}` | Copies an entry back |
| `POST` | `/api/clipboard/pin` | `{id, pinned}` | Pins or unpins an entry |
| `DELETE` | `/api/clipboard` | — | Clears history but keeps pins |
| `POST` | `/api/media/control` | `{action, position}` | play / pause / toggle / next / previous / stop / seek (0–1) |
| `POST` | `/api/system/volume` | `{value}` 0–100 | Sets the system volume |
| `POST` | `/api/system/brightness` | `{value}` 0–100 | Sets the internal panel brightness |
| `POST` | `/api/system/radio` | `{kind, on}` | Wi-Fi or Bluetooth (`wifi` / `bluetooth`) |
| `POST` | `/api/system/open` | `{target}` | Opens night light or focus assist settings |
| `POST` | `/api/capture` | `{kind}` | `screenshot`, `snip`, `record-start`, `record-stop` |
| `POST` | `/api/todo` | `{type, text, id}` | `add`, `toggle`, `remove` |
| `POST` | `/api/share` | `{action}` | `start`, `stop` |
| `POST` | `/api/agent` | `{agent, status, message, label}` | Reports an agent's status |

## Hooking a coding agent up

Each agent only needs to report its own state. `status` is `working`, `idle` or
`attention`; the island keeps the value for five minutes.

Claude Code hook (`settings.json`):

```json
{
  "hooks": {
    "Stop": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "curl -s -X POST http://127.0.0.1:7337/api/agent -H \"Content-Type: application/json\" -d \"{\\\"agent\\\":\\\"claude\\\",\\\"status\\\":\\\"idle\\\"}\""
          }
        ]
      }
    ],
    "Notification": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "curl -s -X POST http://127.0.0.1:7337/api/agent -H \"Content-Type: application/json\" -d \"{\\\"agent\\\":\\\"claude\\\",\\\"status\\\":\\\"attention\\\",\\\"message\\\":\\\"Needs you\\\"}\""
          }
        ]
      }
    ]
  }
}
```

Codex, Hermes or your own agent — put this on start and on finish:

```bash
# working
curl -s -X POST http://127.0.0.1:7337/api/agent \
  -H "Content-Type: application/json" \
  -d '{"agent":"codex","status":"working","label":"Codex"}'

# done
curl -s -X POST http://127.0.0.1:7337/api/agent \
  -H "Content-Type: application/json" \
  -d '{"agent":"codex","status":"idle"}'
```

Agents are also detected from their process command lines (Claude Code, Codex,
Hermes, Antigravity), so they appear as working as soon as they start even
without a hook; the push is what marks them idle or needing you.

## Notes

- No installer, no auto-update and no signing yet; Windows may warn on first run.
- Source lives in `src/`; `out/` is the build, `Is-land/` is the upload-ready
  release folder.
