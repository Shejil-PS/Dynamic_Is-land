# Dynamic Island for Windows

A small always-on-top pill that lives at the top of your screen and opens into a compact
card with four tabs: **Apps**, **Media**, **Clip** and **Alerts**. No installer, no
runtime to set up, no source code in this download — just a portable app.

![The resting pill and the expanded card](assets/island-ui.svg)

## What it does

| Tab | What you get |
| --- | --- |
| **Apps** | Open windows with a visible title. Click a row to bring that window to the front. The window you are actually using gets an "In front" badge. |
| **Media** | The title, artist and app of whatever is playing, with an equalizer in the pill while it plays. |
| **Clip** | The last 25 things you copied (text and images). Click one to copy it back, × to forget it, "Clear all" to empty the list. |
| **Alerts** | Notifications you send to the island's local API (see below), newest first. |

## What is in this folder

| File | Purpose |
| --- | --- |
| `Dynamic-Island-0.1.0-win-x64.zip` | The portable app. 139 MB zipped, about 310 MB extracted. It is a **release asset**, not a committed file — see [Uploading this folder to GitHub](#uploading-this-folder-to-github). |
| `SHA256SUMS.txt` | Checksum for the zip, so the download can be verified. |
| `README.md` | This guide. |
| `RELEASE-BODY.md` | Release notes ready to paste into GitHub, once the images are uploaded (see `UPLOAD-IMAGES.md`). |
| `UPLOAD-IMAGES.md` | How to make the illustrations show up in a GitHub release body. |
| `assets/*.svg` | The illustrations used in this guide (crisp vector versions). |
| `assets/ui-*.png` | The same illustrations as PNG, for uploading into a release body. |
| `.gitignore` | Keeps the zip and local captures out of git, so the repository stays uploadable. |

There is **no source code** in the zip: it contains the compiled application, its assets,
and the Electron runtime it runs on. Nothing needs Node.js, npm or a compiler.

## Uploading this folder to GitHub

This folder is the whole repository: a download page, its illustrations and
checksums. The **zip lives on the Releases page, not in the repository**. GitHub
rejects any committed file over 100 MB, and the zip is 139 MB, so it is listed in
`.gitignore` and attached to a release instead (a release accepts assets up to
2 GB). The repository itself is about 700 KB, so pushing it is quick.

1. Push the repository:

```bat
git push -u origin main
```

2. On GitHub, open **Releases → Draft a new release**, use tag `v0.1.0`, and
   attach **both** `Dynamic-Island-0.1.0-win-x64.zip` and `SHA256SUMS.txt`
   (drag them in, or **Attach binaries**). Do not commit them.
3. Paste `RELEASE-BODY.md` into the description and make the three
   illustrations render — follow `UPLOAD-IMAGES.md` (drag the PNGs in).
4. Preview, then publish the release.

For a later version, build a new zip, drag it onto the new release, and update
`SHA256SUMS.txt`. The `.gitignore` keeps every `*.zip` out of git, so only the
small files ever enter the repository.

## Requirements

- Windows 10 (1809 or newer) or Windows 11, **64-bit**.
- About 310 MB of free disk space after extraction.
- No administrator rights and no install step.
- PowerShell, which is built into Windows — the app uses it to read open windows and the
  current media session.

## Install

![Install in four steps](assets/install-steps.svg)

### 1. Download

Download `Dynamic-Island-0.1.0-win-x64.zip` from the release page (139 MB).

### 2. Check the download (recommended)

In Command Prompt or PowerShell:

```bat
certutil -hashfile Dynamic-Island-0.1.0-win-x64.zip SHA256
```

The value must match the one in `SHA256SUMS.txt`.

```
5bf0b533ef15d3e86ad421bf346349637c5671a6db3b9d7f63865915439cd4ef
```

### 3. Extract it somewhere permanent

Right-click the zip → **Extract All**, then pick a folder you keep, for example
`C:\Users\<you>\Apps\Dynamic Island`. Do not run the app from inside the zip preview, and
do not move the `resources` folder away from the `.exe` — the app loads its files from
there.

You should end up with:

```
Dynamic Island\
  Dynamic Island.exe
  resources\
    app\  (the compiled app, icons and probe script)
  locales\
  ... Electron runtime files
  README-FIRST.txt
```

### 4. Run it

Double-click **`Dynamic Island.exe`**. The pill appears at the top of your main display,
and an icon appears in the system tray. There is no window, no taskbar button and no
installer wizard — it simply starts.

### 5. Keep it starting with Windows (optional)

![The tray menu with Start with Windows ticked](assets/tray-menu.svg)

Right-click the tray icon and tick **Start with Windows**. From the next sign-in the island
is launched for you, visible, automatically. Untick the same item to stop that.

> The login entry is stored under `HKCU\Software\Microsoft\Windows\CurrentVersion\Run` as
> `electron.app.Electron`, because the portable app runs on the Electron runtime. It launches
> `Dynamic Island.exe` with this folder as its argument. If you move the folder, untick and
> re-tick "Start with Windows" so the entry points at the new location.

### If Windows blocks the app

This build is **unsigned**, so Windows may push back once:

- **"Windows protected your PC"** (SmartScreen): click **More info → Run anyway**.
- **"An Application Control policy has blocked this file"** or a **Device Guard /
  organisation policy** message: the machine's policy does not allow unsigned apps. Either
  allow this app in Windows Security, or the app has to be code-signed before the policy
  will let it run. On a work/school machine, ask whoever manages the policy.

## Using the island

- **Resting:** a 176 × 30 pill at the top of the screen, on top of other windows.
- **Hover** it for a moment and it expands into the 440 × 236 card.
- **Click** the pill (or the pin icon) to pin the card open; click again to unpin.
- **Click outside** the island: the click goes to whatever is underneath it — the rest of
  the transparent overlay never steals clicks.
- **Switch tabs** by clicking them or scrolling over the card. While media is playing the
  island opens on the Media tab by itself.
- **Apps:** click a row to activate that window. **Clip:** click a row to copy it back.

The tray menu also has **Show island**, **Hide island**, **Always on top**, **Clipboard
history**, **Clear clipboard history**, **Style** (notch / floating), **Show on** (primary
display / follow cursor) and **Quit**.

## Settings and your data

Settings live in `%APPDATA%\dynamic-island\config.json` and clipboard history in
`%APPDATA%\dynamic-island\clipboard.json`. The defaults:

| Key | Default | Meaning |
| --- | --- | --- |
| `style` | `notch` | `notch` (flush with the screen edge) or `floating` (a rounded pill below the edge). |
| `display` | `primary` | Which screen the island sits on (`primary` or `cursor`). |
| `hideInFullscreen` | `true` | Hides the island while a fullscreen app is in front. |
| `showMedia` | `true` | Shows the Media tab. |
| `alwaysOnTop` | `true` | Keeps the island above other windows. |
| `clipboard.enabled` | `true` | Watches the clipboard. |
| `clipboard.maxEntries` | `25` | How many copies are kept. |

## Local API

The app listens on loopback only, at `http://127.0.0.1:7337` (it falls back to ports
7338–7342, then a random port; the current port is printed in the log and returned by
`/api/health`).

| Method | Path | Body | Does |
| --- | --- | --- | --- |
| `GET` | `/api/health` | — | `{"ok":true,"version","port","uptimeMs"}` |
| `GET` | `/api/state` | — | The full state: apps, media, clipboard, alerts, config. |
| `GET` | `/api/events` | — | Server-sent events; every state change is pushed as `event: state`. |
| `POST` | `/api/notify` | `{"title","body","app","icon"}` | Adds an alert to the Alerts tab. `title` is required. |
| `POST` | `/api/expand` | — | Expands the island once. |
| `POST` | `/api/pin` | `{"pinned":true}` | Pins or unpins (`null` toggles). |
| `GET` | `/api/clipboard` | — | `{"entries":[...]}` |
| `POST` | `/api/clipboard/copy` | `{"id"}` | Puts that entry back on the clipboard. |
| `DELETE` | `/api/clipboard` | — | Clears clipboard history. |

A quick test:

```bat
curl http://127.0.0.1:7337/api/health
curl -X POST http://127.0.0.1:7337/api/notify -H "Content-Type: application/json" -d "{\"title\":\"Build finished\",\"body\":\"All tests passed\"}"
```

The API has no authentication, but it only listens on `127.0.0.1`, so other machines
cannot reach it.

## Troubleshooting

| Symptom | Fix |
| --- | --- |
| Nothing appears | Check the tray; use **Show island**. If the app is hidden for a fullscreen app, leave fullscreen. |
| "Application Control policy" block | Unsigned build on a managed/Smart App Control machine — allow it, or sign the app. See above. |
| Pill is on the wrong screen | Tray → **Show on** → *Primary display* / *Follow cursor*. |
| Clicks go through the card | Only the island itself takes clicks; that is intentional. Pin it if you want it to stay. |
| Apps tab is empty | It only lists windows with a visible title; minimized windows can be missing. |
| Media tab is empty | Play something in an app that reports to the Windows media session (Browser, Spotify, Media Player). |
| Clipboard history is empty | Copy something, then open the Clip tab; it checks the clipboard every half second. |
| Port 7337 is taken | It tries 7338–7342, then a random one. Read the port from `/api/health`. |
| It stopped after a reboot | Tick **Start with Windows** in the tray menu. |

## Uninstall

1. Tray → **Quit**.
2. Right-click the tray icon → untick **Start with Windows** (removes the login entry).
3. Delete the `Dynamic Island` folder.
4. Optional: delete `%APPDATA%\dynamic-island` to remove settings and clipboard history.

## Notes and limits

- **Unsigned build.** Windows may warn on first launch; a managed Device Guard policy may
  refuse it outright.
- **No installer**, no auto-update and no uninstaller — it is a folder you extract and run.
- **Single instance:** launching it twice just shows the existing island.
- **One display at a time:** the island sits at the top centre of the chosen display, and
  the tray's **Show on** switches between the primary display and following the cursor.
- Window titles, media metadata and clipboard contents are read locally and never sent
  anywhere — the app makes no outbound network requests.
- Media detection depends on the Windows media session, and the app-name mapping covers the
  common players (Spotify, browsers, Media Player, Groove, VLC, foobar2000 and so on).
- The Electron runtime is included with its `LICENSE` and `LICENSES.chromium.html`; the
  application itself ships without a licence file — add one before distributing it publicly.
