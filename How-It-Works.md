The platform-specific work — decode a frame, OCR its text, summarise one
region's pixels — produces identical per-frame observations on both OSes,
and everything downstream of it (deciding what a frame shows, measuring the
bars, grouping frames into Pokemon, solving levels and forms) is shared
JavaScript in `src/videoscan/`, unit-tested against recorded frames in
`fixtures/videoscan/`.

- **macOS** — the small `src/videoscan/scan.swift` helper does all three
  (AVFoundation + Vision). It is compiled once into `out/.videoscan/` and
  reused (an unoptimized script run is ~5x slower, since it measures every
  pixel of every sampled frame).
- **Windows / WSL2** — `src/videoscan/probe-win.js` splits the same three
  jobs: ffmpeg pipes raw frames in, `src/videoscan/pixels.js` (a
  line-for-line port of scan.swift's pixel encoder) measures them, and
  `src/videoscan/ocr.ps1` runs the OS's built-in Windows.Media.Ocr engine
  as a persistent PowerShell child.

`pixels.js` is a line-for-line port of `scan.swift`'s pixel encoder; if a
tuning constant changes in one, change it in the other.

## Code layout

- `scripts/scan-video.mjs` — CLI entry point; `scripts/scan.sh` wraps it
  (setup + tool checks); `scripts/verify.mjs` diffs a scan against a
  reference CSV.
- `src/videoscan/` — the scanner: frame classification, bar measurement,
  caption → species resolution, shadow detection, grouping, level/form
  solving, CSV output.
- `src/importer/gamemaster.js` — resolves species names against pvpoke's
  gamemaster.
- `src/engine/` — boots pvpoke's own code headlessly in a Node `vm`; the
  level derivation runs pvpoke's `calculateCP`/`getCPMByLevel` against the
  vendored gamemaster. CP/level math is executed from this vendored code,
  never reimplemented in `src/`.
- `vendor/pvpoke` — pinned sparse clone (gitignored, created by
  `scripts/setup.sh`); read-only, never edited.
