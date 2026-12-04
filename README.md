# Dynamic Island for Windows

A lightweight, always-on-top desktop companion for Windows. It appears as a compact pill at the top of the screen and expands into a 440 × 236 card with tools for apps, media, clipboard history, notifications, system controls, widgets, games, coding agents, and local file sharing.

The application is portable, keeps most data on your computer, and does not require a traditional installer.



![Dynamic Island for Windows — resting pill and expanded interface](assets/ui-island.png)

> **Important — release build vs. current source:** The published `v0.1.0` ZIP contains the original four-tab release (Apps, Media, Clip, Alerts) and its local API. The newer Desk, Widgets, Games, Agents, and Shelf features are present in the repository source. To use the complete current feature set, run the project from source as described in [Development setup](#development-setup).

---

## Contents

- [Features](#features)
- [Requirements](#requirements)
- [Choose how to run the app](#choose-how-to-run-the-app)
- [Install the portable release](#install-the-portable-release)
- [Development setup](#development-setup)
- [Using the island](#using-the-island)
- [Settings and local data](#settings-and-local-data)
- [Local API](#local-api)
- [Connect a coding agent](#connect-a-coding-agent)
- [Windows compatibility and limitations](#windows-compatibility-and-limitations)
- [Troubleshooting](#troubleshooting)
- [Uninstall](#uninstall)
- [GitHub repository and releases](#github-repository-and-releases)

## Features

### The nine tabs

| Tab | Description |
| --- | --- |
| **Apps** | Lists open windows with visible titles. Select a row to bring that window to the front. The active window is marked with an **In front** badge. |
| **Media** | Shows the currently playing title, artist, and application through the Windows media session. Includes previous, play/pause, next, seeking, and an equalizer animation in the pill. |
| **Clip** | Keeps clipboard history for text and images. Select an entry to copy it again, pin entries to protect them from clearing, or remove individual entries. |
| **Alerts** | Displays notifications sent to the local API, newest first. |
| **Desk** | Provides volume and brightness controls, Wi-Fi and Bluetooth switches, shortcuts to Night light and Focus Assist settings, screenshot/snipping/recording controls, and six app shortcuts. |
| **Widgets** | Offers clock, world clock, weather, to-do list, battery, focus timer, PC statistics, and photo widgets. Widgets can be enabled individually and pinned to the desktop as separate cards. |
| **Games** | Shows a compact performance strip (CPU, GPU, RAM, and optional FPS) at the top-right while a fullscreen game is active. |
| **Agents** | Displays coding-agent activity for Claude Code, Codex, Hermes, Antigravity, and custom agents. Statuses include working, idle, and needs attention. |
| **Shelf** | Shares files with a phone over the local network. Start sharing, scan the QR code on the phone, download the files, and stop sharing when finished. |

### Desktop widgets

Widgets can be pinned as individual rounded cards:

- **240 × 56:** clock, battery, and focus timer.
- **240 × 108:** world clock, weather, to-do, PC statistics, and photos.

The widget cards use the application's live state.

### HUD pop-ups

Changes to volume, brightness, battery, charger connection, and headphones display a slim 196 × 32 capsule over the island for approximately two seconds. This also works for supported changes made outside the application, such as using keyboard controls.

---

## Requirements

### Portable release

- Windows 10 (version 1809 or newer) or Windows 11.
- 64-bit Windows.
- Approximately 310 MB of free disk space after extraction.
- PowerShell (included with Windows).
- No administrator rights for normal use and no separate runtime installation.

PowerShell is used for certain Windows integrations, including reading open windows and the current media session.

### Running from source

- Windows 10 or Windows 11, 64-bit.
- Node.js and npm.
- Git (recommended, for cloning and updating the repository).

Use a current Node.js version compatible with the project's dependencies.

---

## Choose how to run the app

| Method | Features available | Best for |
| --- | --- | --- |
| **Portable release (`v0.1.0`)** | Apps, Media, Clip, Alerts, tray menu, and the original local API | Users who want a simple download-and-run application |
| **Run from source** | The current nine-tab project, including Desk, Widgets, Games, Agents, Shelf, and pinned widget cards | Users who want the latest project functionality |

The release ZIP and the source repository are not equivalent. The release is a compiled snapshot; newer features in the repository should be run from source unless a newer release explicitly includes them.

---

## Install the portable release

![Install Dynamic Island in four steps](assets/ui-install-steps.png)

### 1. Download

Download `Dynamic-Island-0.1.0-win-x64.zip` from the project's GitHub Releases page.

The original archive is approximately 139 MB and requires about 310 MB after extraction.

### 2. Verify the download (recommended)

Open Command Prompt or PowerShell in the folder containing the downloaded ZIP and run:

```bat
certutil -hashfile Dynamic-Island-0.1.0-win-x64.zip SHA256
```

Compare the output with the SHA256 value published in `SHA256SUMS.txt`:

```text
5bf0b533ef15d3e86ad421bf346349637c5671a6db3b9d7f63865915439cd4ef
```

If the values do not match, do not run the downloaded file. Download it again and verify it.

### 3. Extract the ZIP

Right-click the ZIP file and select **Extract All**. Extract it to a permanent folder, for example:

```text
C:\Users\<your-user>\Apps\Dynamic Island
```

Do not run the application from inside the ZIP preview. Keep the `resources` folder and all Electron runtime files alongside `Dynamic Island.exe`.

The extracted folder should look broadly like this:

```text
Dynamic Island\
├── Dynamic Island.exe
├── resources\
│   └── app\
├── locales\
├── ... Electron runtime files
└── README-FIRST.txt
```

### 4. Start the application

Double-click:

```text
Dynamic Island.exe
```

The island should appear at the top of the primary display, and its icon should appear in the Windows system tray. The application does not open a conventional window or show a taskbar button.

### 5. Start automatically with Windows (optional)

1. Find the Dynamic Island icon in the system tray.
2. Right-click it.
3. Enable **Start with Windows**.

The app will launch automatically at your next Windows sign-in. Disable the same option to remove the startup entry.

The portable Electron app stores this login entry under:

```text
HKCU\Software\Microsoft\Windows\CurrentVersion\Run
```

If you move the application folder later, disable and re-enable **Start with Windows** so the startup entry points to the new location.

### Windows security warning

The current release is unsigned. Windows may show a warning the first time you run it.

- **Windows protected your PC (SmartScreen):** If you trust the download and have verified it, select **More info → Run anyway**.
- **Application Control, Device Guard, or organisation policy block:** The computer's security policy may prevent unsigned applications from running. Use an approved allow-list or a properly code-signed build. On a managed work or school computer, contact its administrator.

Do not bypass a security policy on a managed device without permission.

---

## Development setup

Run from source to use the latest features in the repository.

### 1. Get the source code

Clone the repository:

```bat
git clone <repository-url>
cd <repository-folder>
```

If you already have the repository, open a terminal in its root directory.

### 2. Install dependencies

```bat
npm install
```

### 3. Run in development mode

```bat
npm run dev
```

This starts the application using the development configuration.

### 4. Build the application

```bat
npm run build
```

### 5. Run the built application

```bat
npm start
```

### Development commands

| Command | Purpose |
| --- | --- |
| `npm install` | Installs project dependencies. |
| `npm run dev` | Starts the application in development mode. |
| `npm run build` | Compiles/builds the application. |
| `npm start` | Runs the built application. |

> If a command fails, check that Node.js and npm are installed and available in the terminal, and review the error output before changing dependencies.

---

## Using the island

- **Resting state:** The island appears as a 176 × 30 pill at the top of the selected display.
- **Expand:** Hover over the pill briefly to open the 440 × 236 card.
- **Pin/unpin:** Click the pill or the pin icon to keep the card open. Click again to unpin it.
- **Click-through overlay:** Clicking outside the island passes the click to the window underneath. The transparent overlay does not block the rest of the desktop.
- **Switch tabs:** Click a tab or scroll over the card. When media is playing, the island can switch to the Media tab automatically.
- **Apps:** Select a row to activate that window.
- **Clip:** Select an entry to copy it back to the clipboard.

### System tray menu

The tray menu provides controls such as:

- Show island / Hide island.
- Always on top.
- Clipboard history / Clear clipboard history.
- Style: notch or floating.
- Show on: primary display or follow cursor.
- Start with Windows.
- Stop sharing files when a Shelf session is active.
- Quit.

Some menu entries depend on the application version and whether the related feature is available.

---

## Settings and local data

The application stores its settings and user data under:

```text
%APPDATA%\dynamic-island\
```

Important files include:

| File | Purpose |
| --- | --- |
| `config.json` | Application settings and preferences. |
| `clipboard.json` | Clipboard history. |
| `todo.json` | To-do list data. |
| `widget-positions.json` | Pinned widget positions. |

The files are created as needed. The exact set of files depends on which features have been used.

### Default settings

The portable release uses these documented defaults:

| Setting | Default | Description |
| --- | --- | --- |
| `style` | `notch` | `notch` sits flush with the screen edge; `floating` displays a rounded pill below the edge. |
| `display` | `primary` | Uses the primary display. The alternative is `cursor`. |
| `hideInFullscreen` | `true` | Hides the island while a fullscreen application is in front. |
| `showMedia` | `true` | Enables the Media tab. |
| `alwaysOnTop` | `true` | Keeps the island above other windows. |
| `clipboard.enabled` | `true` | Enables clipboard monitoring. |
| `clipboard.maxEntries` | `25` | Maximum number of clipboard entries retained. |

Keep a backup of the `%APPDATA%\dynamic-island` folder before manually editing or deleting settings.

---

## Local API

The application exposes a local HTTP API for integrations and automation.

### Address and port

The API listens on:

```text
http://127.0.0.1:7337
```

If port `7337` is unavailable, the application tries ports `7338` through `7342`, then selects a random available port. The active port is shown in the application log and returned by `/api/health`.

The API binds to loopback (`127.0.0.1`). It is intended for local integrations and is not directly accessible from other computers on the network.

### Endpoints

The current source documents these endpoints:

| Method | Path | Body / parameters | Purpose |
| --- | --- | --- | --- |
| `GET` | `/api/health` | — | Health, version, active port, and uptime. |
| `GET` | `/api/state` | — | Full application state: apps, media, clipboard, alerts, system, agents, to-dos, sharing, and config. |
| `GET` | `/api/events` | — | Server-Sent Events stream; state changes are sent as `event: state`. |
| `POST` | `/api/notify` | `{ "title", "body", "app", "icon" }` | Adds an alert. `title` is required. |
| `POST` | `/api/expand` | — | Expands the island once. |
| `POST` | `/api/pin` | `{ "pinned": true }` | Pins or unpins the island. `null` toggles the state. |
| `GET` | `/api/clipboard` | — | Returns clipboard entries. |
| `POST` | `/api/clipboard/copy` | `{ "id" }` | Copies a selected clipboard entry back to the clipboard. |
| `POST` | `/api/clipboard/pin` | `{ "id", "pinned" }` | Pins or unpins a clipboard entry. |
| `DELETE` | `/api/clipboard` | — | Clears clipboard history while keeping pinned entries. |
| `POST` | `/api/media/control` | `{ "action", "position" }` | Controls media: play, pause, toggle, next, previous, stop, or seek (0–1). |
| `POST` | `/api/system/volume` | `{ "value": 0–100 }` | Sets system volume. |
| `POST` | `/api/system/brightness` | `{ "value": 0–100 }` | Sets internal display brightness. |
| `POST` | `/api/system/radio` | `{ "kind", "on" }` | Controls Wi-Fi or Bluetooth (`wifi` / `bluetooth`). |
| `POST` | `/api/system/open` | `{ "target" }` | Opens Night light or Focus Assist settings. |
| `POST` | `/api/capture` | `{ "kind" }` | Takes a screenshot, starts/stops a snip, or starts/stops recording (`screenshot`, `snip`, `record-start`, `record-stop`). |
| `POST` | `/api/todo` | `{ "type", "text", "id" }` | Adds, toggles, or removes a to-do item. |
| `POST` | `/api/share` | `{ "action" }` | Starts or stops Shelf sharing. |
| `POST` | `/api/agent` | `{ "agent", "status", "message", "label" }` | Reports a coding agent's status. |

### Quick API test

Check whether the API is running:

```bat
curl http://127.0.0.1:7337/api/health
```

Send a test notification:

```bat
curl -X POST http://127.0.0.1:7337/api/notify ^
  -H "Content-Type: application/json" ^
  -d "{\"title\":\"Build finished\",\"body\":\"All tests passed\"}"
```

If the application selected another port, replace `7337` with the port reported by `/api/health`.

> **Security note:** The API has no authentication. Its loopback binding prevents direct access from other machines, but local programs running under your Windows account may still be able to call it. Do not expose it to a network without adding appropriate authentication and access controls.

---

## Connect a coding agent

The Agents tab can display the status of coding tools such as Claude Code, Codex, Hermes, Antigravity, and custom agents.

An agent can report one of these statuses:

- `working`
- `idle`
- `attention`

The island retains a reported status for five minutes.

### Claude Code hook example

Add the following hook configuration to the relevant Claude Code `settings.json` file. It reports an idle state when Claude stops and an attention state when a notification needs you.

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

### Generic agent example

Send a `working` status when the agent starts:

```bash
curl -s -X POST http://127.0.0.1:7337/api/agent \
  -H "Content-Type: application/json" \
  -d '{"agent":"codex","status":"working","label":"Codex"}'
```

Send an `idle` status when it finishes:

```bash
curl -s -X POST http://127.0.0.1:7337/api/agent \
  -H "Content-Type: application/json" \
  -d '{"agent":"codex","status":"idle"}'
```

Replace `codex` with the agent identifier you want to report. The application can also detect some agents from their process command lines (including Claude Code, Codex, Hermes, and Antigravity). Process detection can show an agent as working; API reports provide explicit idle or attention updates.

---

## Windows compatibility and limitations

Some features depend on Windows hardware, APIs, permissions, or optional tools.

- **Brightness:** Uses WMI and works with supported internal laptop displays. External monitors require DDC/CI support, which is not currently implemented; the slider may show `—`.
- **Night light and Focus Assist:** Windows does not provide a documented API for the required direct controls. The buttons open the relevant Windows settings pages instead.
- **Screen recording:** Records to WebM. If `ffmpeg` is available on `PATH`, the recording is converted to MP4 and the WebM file is removed.
- **Game FPS:** Requires PresentMon. Set `gameStrip.fpsSource` to the `PresentMon.exe` path from the Games tab. Without it, the strip displays CPU, GPU, and RAM without FPS.
- **Weather:** Weather is the only documented outbound request. It runs only when the weather widget is enabled and uses Open-Meteo without an API key.
- **Shelf sharing:** Starts a token-protected, read-only local-network server only while sharing is active. Windows Firewall may ask for permission. Sharing stops when you quit the app, after 15 minutes of inactivity, or when you select Stop. If Windows restricts network access to loopback, the app hides the QR code rather than showing a code that cannot work.
- **Wi-Fi and Bluetooth:** Use the Windows radio API. If Windows denies access, the switch may remain unchanged.
- **Displays:** Only one island is shown at a time, on the selected display.
- **Media detection:** Depends on Windows media-session support. Some applications may not report their playback information.
- **Unsigned application:** Windows may display security warnings. Managed security policies may block the app entirely.

### Privacy and network behaviour

The application reads window titles, media metadata, clipboard contents, and other system information locally to provide its features. The original portable release makes no outbound network requests. In the current source version, the Weather widget makes an outbound request to Open-Meteo only when enabled, and Shelf opens a token-protected local-network sharing server only while sharing is active.

The local API itself is loopback-only by default. See the API and Shelf notes above before changing network behaviour.

---

## Troubleshooting

| Problem | What to check |
| --- | --- |
| Nothing appears after launch | Check the system tray and select **Show island**. Also check whether the island is hidden because a fullscreen application is active. |
| Windows blocks the application | The build is unsigned. Review the Windows security warning section. |
| Island appears on the wrong display | Tray menu → **Show on** → **Primary display** or **Follow cursor**. |
| Clicking outside the card does not interact with the desktop as expected | Click-through behaviour is intentional; only the island itself receives clicks. Pin the card if you need it to remain open. |
| Apps tab is empty | The tab lists windows with visible titles. Some minimized or untitled windows may not appear. |
| Media tab is empty | Play media in an application that reports to the Windows media session, such as a supported browser, Spotify, or Media Player. |
| Clipboard history is empty | Copy some text or an image, then open the Clip tab. |
| API does not respond on port 7337 | Port 7337 may be occupied. Check `/api/health` or the application log for the selected port; the app tries 7338–7342 before choosing a random port. |
| Island does not start after signing in | Enable **Start with Windows** from the tray menu. If the app folder was moved, disable and re-enable the option. |
| Brightness slider shows `—` | The display may be an external monitor or may not support the Windows brightness interface used by the app. |
| Game FPS is missing | Install or locate PresentMon and set `gameStrip.fpsSource` in the Games tab. |
| Recording remains in WebM | Install FFmpeg and ensure `ffmpeg` is available on `PATH` before recording. |
| Shelf QR code is not shown | Check Windows Firewall/network permissions. The app hides the QR code if the server is restricted to loopback. |

---

## Uninstall

### Portable release

1. Open the system tray menu and select **Quit**.
2. If **Start with Windows** is enabled, disable it first.
3. Delete the extracted `Dynamic Island` folder.
4. Optionally delete `%APPDATA%\dynamic-island` to remove settings, clipboard history, and other saved application data.

### Source/development version

1. Stop the running development or application process.
2. Remove the project folder if you no longer need the source.
3. Optionally delete `%APPDATA%\dynamic-island` if you also want to remove the application's saved data.

---

## GitHub repository and releases

The repository contains the source project and the files needed for the project/release page. The compiled portable ZIP is distributed as a GitHub Release asset rather than committed to the repository.

### Push the repository

From the repository folder:

```bat
git add .
git commit -m "Update Dynamic Island project"
git push -u origin main
```

### Publish the portable release

For the existing `v0.1.0` release workflow:

1. Push the repository to GitHub.
2. Open **Releases → Draft a new release**.
3. Use the tag `v0.1.0` for that release.
4. Attach `Dynamic-Island-0.1.0-win-x64.zip` and `SHA256SUMS.txt` as release assets.
5. Do not commit the large ZIP to the repository. GitHub blocks regular Git files larger than 100 MB; the original ZIP is approximately 139 MB.
6. Paste the contents of `RELEASE-BODY.md` into the release description.
7. Follow `UPLOAD-IMAGES.md` to upload the PNG illustrations if the release description uses them.
8. Preview the release and publish it.

For a later version, create a new versioned ZIP, calculate and update its SHA256 checksum, and attach both files to the new GitHub Release. Keep generated ZIP files out of Git using `.gitignore`.

### Repository files

| File/folder | Purpose |
| --- | --- |
| `src/` | Application source code. |
| `out/` | Build output. |
| `Is-land/` | Release/upload preparation files. |
| `SHA256SUMS.txt` | Checksum information for the release archive. |
| `RELEASE-BODY.md` | Release description content. |
| `UPLOAD-IMAGES.md` | Instructions for uploading release illustrations. |
| `assets/` | SVG and PNG illustrations used by the documentation/release. |
| `.gitignore` | Excludes generated and local files, including ZIP archives. |

The Electron runtime is distributed with its `LICENSE` and `LICENSES.chromium.html` files. The application itself does not currently include its own licence file; add an appropriate project licence before publicly distributing the source or application.

---

## Project status

This README describes both the portable `v0.1.0` release and the newer source version. The source version is the reference for the current nine-tab feature set. Do not assume a feature is included in the downloadable release ZIP unless the release notes for that version explicitly say so.
