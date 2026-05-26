# video

**Play your own video collection from your [Solid](https://solidproject.org) pod.**
A self-hosted player for the video files *you* own. One self-contained HTML file,
no build, no external libraries. The video counterpart to `music`.

## How it works

- Discovers your pod from your WebID and browses `<pod>/public/video/`.
- Lists video files (`.mp4 .webm .m4v .ogv .mov`), plays them in the HTML5
  `<video>` player at the top, with a queue (prev/next, auto-advance).
- **+ Add videos** uploads straight to `/public/video/`.
- Titles are the filename (no metadata parsing in v1).

## Notes / scope (v1)

- Sign-in required (it reads/writes your pod).
- Playback depends on the browser's codec support (e.g. `.mkv` often won't play).
  No thumbnails/metadata yet; browses a fixed `/public/video/` container.

## Run

Static — open `index.html`, or install via the **store** to
`/public/apps/video/`.

AGPL-3.0-only.
