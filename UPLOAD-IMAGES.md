# Making the README illustrations work in a GitHub release body

Relative image links (`assets/ui-island.png`) work in a repository README, but **not** in a
GitHub release description, because the release body has no repository path to resolve them
against. A release body needs absolute `https://` URLs.

There are two ways to get them. Option A needs no repository at all.

## Option A — drag the PNGs into the release editor (recommended)

GitHub hosts images you drop into a release description at
`https://github.com/user-attachments/assets/...`, which is permanent and public.

1. Push or attach the zip and `SHA256SUMS.txt` to a new release (for example tag `v0.1.0`).
2. In the release description editor, paste `RELEASE-BODY.md`.
3. Delete each relative image line below and replace it by dragging the PNG in:
   - drag `assets/ui-island.png` where the first illustration belongs,
   - drag `assets/ui-install-steps.png` before the quick-start list,
   - drag `assets/ui-tray-menu.png` under "Start with Windows".
4. GitHub uploads the file and inserts a line like
   `![ui-island](https://github.com/user-attachments/assets/0f1c…-…png)`.
   That link is absolute and renders for everyone.
5. Preview the description, then publish the release.

The PNGs are already exported at their natural sizes (1320×600, 1400×400, 1000×620), so
they render crisply at normal release width.

## Option B — host them from the repository (raw links)

If the repository is pushed with `Is-land/assets/` in it, use the raw URL for the tag:

```
https://raw.githubusercontent.com/<owner>/<repo>/<tag>/Is-land/assets/ui-island.png
https://raw.githubusercontent.com/<owner>/<repo>/<tag>/Is-land/assets/ui-install-steps.png
https://raw.githubusercontent.com/<owner>/<repo>/<tag>/Is-land/assets/ui-tray-menu.png
```

Replace `<owner>`, `<repo>` and `<tag>`, and swap the three `assets/ui-*.png` links in the
release body for these. Raw links are cached by GitHub's image proxy and work in release
bodies. This requires the repo (and those assets) to be public.

## Option C — any static host

Upload the three PNGs anywhere public (S3, Netlify, Cloudflare Pages, a Freebuff site) and
put those absolute URLs in the release body. Keep the files at stable paths; a changed or
deleted host breaks the release page.

## Verifying

After publishing, open the release page in a private window (signed out). All three images
should load. If one shows a broken-image icon, its URL is still relative or the host is not
public.
