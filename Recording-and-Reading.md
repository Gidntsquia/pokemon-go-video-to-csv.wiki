## How to record

Open a Pokemon, tap **Appraise** so the three stat bars show up, then swipe
through your box, resting about a second on each one. Get the recording
onto your computer (AirDrop on a Mac, cable or cloud on Windows). Frames
caught mid-swipe get thrown out on purpose — that's why the pause on each
Pokemon matters.

```bash
node scripts/scan-video.mjs my-box.mp4 --out out/scanned.csv
```

Two things about the game make this trickier than it sounds, so the
scanner works around both instead of trusting any single frame:

- **The Pokemon is drawn over its own CP.** A wing or a flame crossing the
  digits can make a number read short (`968` comes back as `96`). So CP
  gets settled per Pokemon instead of per frame: max HP is printed inside
  the white card where nothing covers it, and species + IVs + HP narrow the
  CP down to a short list — usually just one option. Whenever CP has to be
  recovered that way, it's reported as a warning rather than written
  silently.
- **The appraisal bars animate in.** The first frame or two after a swipe
  really does show shorter bars than the actual IVs, so the frames of one
  Pokemon get pooled together and the settled reading wins.

## What it reads, and from where

| Column | Read from |
| --- | --- |
| `cp` | the big `CP 1498` text above the Pokemon |
| `name` | the caught-location caption — *"This **Trevenant** was caught on…"* |
| `atk` / `def` / `sta` | the three appraisal bars, measured in pixels |
| `level` | not shown anywhere — worked out from species + IVs + CP + max HP |
| `shadow` | the sliver of `PURIFY` / `POWER UP` button above the panel, or the purple aura if that's not visible |
| the *form* | not stated anywhere either — worked out from CP + max HP + IVs, then the type badges |

A Pokemon gets identified across frames by species + max HP, so two of the
same species end up as two separate rows as long as their HP is different.

The species comes from the caption on purpose, not the name above the
stats — that name is your own **nickname**, and for most PvP players it's a
rank percentage ("Trevena91.1"), not a species.

Since CP, max HP, and the three IVs all constrain each other, every row
gets checked before it's written: if no level in the game's range produces
both the CP and the HP that were read, something got misread, and the row
gets flagged as a warning instead of quietly landing in your CSV. See
[How CP, Level, Form and Shadow Are Figured Out](How-CP-Level-Form-and-Shadow-Are-Solved)
for how that check works.
