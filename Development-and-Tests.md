## Tests

```bash
npm test
```

`test/videoscan.test.js` covers the scanner against real frames recorded off
a phone — `fixtures/videoscan/appraisal-frames.jsonl` (a downscaled clip)
and `ultra-frames.jsonl` (full resolution, including a maxed stat drawn in
red, a CP behind the Pokemon's animation, and a frame caught while the bars
were still filling) — so the tests need no video, no macOS frameworks and no
Windows OCR to run (they pass on any OS; only the actual video scan needs
macOS or Windows). The level-derivation tests boot the vendored pvpoke
engine, so `npm run setup` must have been run first.
