## How to record

Open a Pokemon, tap **Appraise** so the three stat bars are showing, then
swipe through your box resting about a second on each Pokemon. Get the
recording onto the computer (AirDrop on a Mac, cable or cloud on Windows).
Frames caught mid-swipe are thrown away on purpose, which is why the pause
matters.

```bash
node scripts/scan-video.mjs my-box.mp4 --out out/scanned.csv
```

Two things the game does make this harder than it sounds, and the scanner
handles both rather than trusting any single frame:

- **The Pokemon is drawn over its own CP.** A wing or a flame crossing the
  digits makes the number read short (`968` comes back as `96`). So CP is
  settled per Pokemon rather than per frame: max HP is printed inside the
  white card where nothing covers it, and species + IVs + HP narrow the CP to
  a short list — usually one. A CP recovered that way is always reported as a
  warning, never written silently.
- **The appraisal bars animate in.** The first frame or two after a swipe
  genuinely shows shorter bars than the real IVs, so the frames of one
  Pokemon vote and the settled reading wins.

## What it reads, and from where

| Column | Read from |
| --- | --- |
| `cp` | the large `CP 1498` text above the Pokemon |
| `name` | the caught-location caption — *"This **Trevenant** was caught on…"* |
| `atk` / `def` / `sta` | the three appraisal bars, measured in pixels |
| `level` | not shown on screen — solved for from species + IVs + CP + max HP |
| `shadow` | the sliver of `PURIFY` / `POWER UP` button above the panel, or failing that the purple aura |
| the *form* | not stated anywhere — settled from CP + max HP + IVs, then the type badges |

A Pokemon is identified across frames by species + max HP, so two of the same
species scan as two rows as long as their HP differs.

The species deliberately comes from the caption rather than the name above
the stats, because that name is your own **nickname** — for most PvP players
it's a rank percentage ("Trevena91.1"), not a species.

Because CP, max HP and the three IVs over-determine each other, every row is
checked before it is written: if no level in the game's range produces the
CP *and* the HP that were read, the scan misread something and the row is
flagged as a warning instead of quietly landing in your CSV. See
[How CP, Level, Form and Shadow Are Solved](How-CP-Level-Form-and-Shadow-Are-Solved)
for the mechanics behind that check.
