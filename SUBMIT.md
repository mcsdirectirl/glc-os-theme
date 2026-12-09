# Put GLC-OS Night Shift in the Obsidian theme browser

The store reads the files in the root of this repo. `theme.css`, `manifest.json`
and `LICENSE` are already there.

## What is still missing

1. **The repo must be public.** It is private now.
2. **A screenshot.** Add `screenshots/screenshot.png` at 512x288 pixels
   (16:9, PNG or JPG). It shows the theme, not a logo.
3. **A release.** Tag `1.0.0` must match `version` in `manifest.json`.
4. **The form.** Submit at community.obsidian.md.

## Steps

1. GitHub - repo - Settings - General - Danger zone - Change visibility - Public.
2. Take a screenshot of your vault in dark mode. Crop it to 16:9. Save it as
   `screenshots/screenshot.png` in this repo.
3. GitHub - Releases - Draft a new release.
   - Tag: `1.0.0`, create it on publish.
   - Title: `GLC-OS Night Shift 1.0.0`.
   - Attach `manifest.json` and `theme.css` as files.
4. Go to https://community.obsidian.md and sign in with your Obsidian account.
5. Link your GitHub account (mcsdirectirl) in your profile. The site checks
   that you own this repo.
6. Themes - New theme. Fill in:
   - Repo: `mcsdirectirl/glc-os-theme`
   - Screenshot path: `screenshots/screenshot.png`
   - Modes: Dark and Light
7. Submit. Review takes a few days. The theme then shows in
   Settings - Appearance - Manage themes - Browse.

## Later updates

Bump `version` in `manifest.json`, make a new release with the same tag, and
upload the new `theme.css` and `manifest.json` to it. The store reads the newest
release only.
