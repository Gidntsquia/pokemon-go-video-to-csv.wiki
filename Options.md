```
node scripts/scan-video.mjs <video.mp4> [options]
  --out PATH      CSV output path                 (default out/scanned.csv)
  --interval S    seconds between sampled frames  (default 0.25)
  --no-level      skip level derivation (faster; leaves the level column blank)
  --json PATH     also write the full per-Pokemon detail as JSON
  --quiet         only print the summary line
```

Roughly half the length of the recording: a 28-second clip of 15 Pokemon
scans in about 14 seconds.

`scripts/scan.sh` wraps this: it runs setup if `vendor/pvpoke` is missing,
checks ffmpeg/`powershell.exe` are reachable, then calls `scan-video.mjs`
with `out/<video-name>.csv` as the default `--out`. Any flag above passes
straight through:

```bash
scripts/scan.sh my-box.mp4 --interval 0.5
```

Diff a scan against a hand-checked reference CSV with
`scripts/verify.mjs` (or `npm run verify --`):

```bash
node scripts/verify.mjs out/scanned.csv reference.csv [--min N] [--ignore level,cp]
```

Prints per-row mismatches and exits non-zero below 100% match (`--min N` to
relax the threshold, `--ignore` to skip specific columns).
