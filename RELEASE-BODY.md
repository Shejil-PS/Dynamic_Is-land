<!--
How to use this file:
1. Create the GitHub release and paste this text into the description.
2. The image links below are relative and will NOT load in a release body.
   Drag each PNG from assets/ into the editor at its placeholder line; GitHub
   uploads it to github.com/user-attachments and inserts an absolute URL.
   See UPLOAD-IMAGES.md for the exact steps.
-->
## Dynamic Island for Windows 0.1.0

A small always-on-top pill at the top of your screen that opens into a compact card with
running apps, now playing, clipboard history and alerts. Portable — no installer, no runtime
to set up.

![The resting pill and the expanded card](assets/ui-island.png)

### Download

- `Dynamic-Island-0.1.0-win-x64.zip` (139 MB) — extract and run.
- `SHA256SUMS.txt` — verify the download:

```
certutil -hashfile Dynamic-Island-0.1.0-win-x64.zip SHA256
5bf0b533ef15d3e86ad421bf346349637c5671a6db3b9d7f63865915439cd4ef
```

### Quick start

1. Download and verify the zip.
2. Right-click → **Extract All** into a folder you keep (about 310 MB extracted).
3. Double-click **Dynamic Island.exe**. The pill appears at the top of the screen and an
   icon appears in the tray.
4. Optional: right-click the tray icon → **Start with Windows**, so it opens at sign-in.

![Install in four steps](assets/ui-install-steps.png)

### Start with Windows

Right-click the tray icon and tick **Start with Windows**. From the next sign-in the island
starts visible, automatically. Untick it to stop that.

![The tray menu with Start with Windows ticked](assets/ui-tray-menu.png)

### Heads-up: the build is unsigned

Windows may warn on first launch. SmartScreen offers **More info → Run anyway**. A managed
Device Guard / Application Control policy may refuse the app outright — that policy has to
allow it, or the app must be code-signed.

### What's inside

- **Apps** — open windows with a visible title, foreground first; click a row to bring that
  window forward.
- **Media** — the current track and app, with an equalizer in the pill while it plays.
- **Clip** — the last 25 copies (text and images); click one to copy it back.
- **Alerts** — notifications sent to the local API.
- Tray menu: show/hide, always on top, clipboard history, style (notch/floating), display,
  Start with Windows, quit.
- Local API on `127.0.0.1:7337` (`/api/health`, `/api/state`, `/api/events`, `/api/notify`,
  `/api/pin`, `/api/expand`, `/api/clipboard`).

Full instructions, the API table, settings and troubleshooting are in the README inside the
zip and in the repository.
