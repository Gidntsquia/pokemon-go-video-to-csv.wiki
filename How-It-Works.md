The platform-specific part — decode a frame, OCR its text, summarize one
region's pixels — produces the same per-frame data on both OSes. Everything
after that (figuring out what a frame shows, measuring the bars, grouping
frames into Pokemon, solving levels and forms) is shared JavaScript in
`src/videoscan/`, tested against recorded frames in `fixtures/videoscan/`.

- **macOS** — the small `src/videoscan/scan.swift` helper does all three
  steps (AVFoundation + Vision). It's compiled once into `out/.videoscan/`
  and reused (running it unoptimized is about 5x slower, since it measures
  every pixel of every sampled frame).
- **Windows / WSL2** — `src/videoscan/probe-win.js` splits the same three
  jobs up: ffmpeg pipes raw frames in, `src/videoscan/pixels.js` (a
  line-for-line port of scan.swift's pixel encoder) measures them, and
  `src/videoscan/ocr.ps1` runs Windows' built-in Windows.Media.Ocr engine
  as a persistent PowerShell child process.

`pixels.js` is a line-for-line port of `scan.swift`'s pixel encoder — if a
tuning constant changes in one, change it in the other too.

## Code layout

- `scripts/scan-video.mjs` — CLI entry point; `scripts/scan.sh` wraps it
  (setup + tool checks); `scripts/verify.mjs` checks a scan against a
  reference CSV.
- `src/videoscan/` — the scanner itself: frame classification, bar
  measurement, caption → species lookup, shadow detection, grouping,
  level/form solving, CSV output.
- `src/importer/gamemaster.js` — matches species names against pvpoke's
  gamemaster.
- `src/engine/` — boots pvpoke's own code headlessly in a Node `vm`; level
  derivation runs pvpoke's `calculateCP`/`getCPMByLevel` against the
  vendored gamemaster. CP/level math always runs from this vendored code —
  none of it gets reimplemented in `src/`.
- `vendor/pvpoke` — pinned sparse clone (gitignored, created by
  `scripts/setup.sh`); read-only, never edited by hand.
