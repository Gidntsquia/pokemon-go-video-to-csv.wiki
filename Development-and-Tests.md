## Tests

```bash
npm test
```

`test/videoscan.test.js` runs the scanner against real frames recorded off
a phone — `fixtures/videoscan/appraisal-frames.jsonl` (a downscaled clip)
and `ultra-frames.jsonl` (full resolution, including a maxed stat drawn in
red, a CP hidden behind the Pokemon's animation, and a frame caught while
the bars were still filling in). None of that needs a video, macOS, or
Windows to run — the tests pass on any OS, it's only the actual video scan
that needs macOS or Windows. The level-derivation tests boot the vendored
pvpoke engine, so run `npm run setup` first.
