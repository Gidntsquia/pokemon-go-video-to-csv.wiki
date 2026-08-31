Turn a screen recording of your Pokemon GO box — the appraisal screen,
swiped from Pokemon to Pokemon — into a collection CSV
(`name,atk,def,sta,shadow,level,cp`). No Poke Genie export to keep up to
date, no manual data entry.

Two things the game does make this harder than reading text off a screen,
and the scanner is built around both:

- **The Pokemon's CP is drawn over by its own sprite**, so it settles CP per
  Pokemon (voting across every frame it appears in, plus max HP and IVs)
  rather than trusting any single frame's OCR.
- **Nothing on screen states the Pokemon's level, form, or shadow status
  directly.** All three are *solved for* — from CP, max HP, IVs, and (for
  shadow) a sliver of the detail page peeking out above the appraisal panel.

Originally built as the video importer for
[pogo-gbl-team-generator](https://github.com/Gidntsquia/pogo-gbl-team-generator),
which reads the CSV this produces and ranks the best GO Battle League teams
buildable from it.

## The pages

- **[Setup](Setup)** — platform requirements, ffmpeg, Windows OCR.
- **[Recording and Reading](Recording-and-Reading)** — how to record, and
  what each CSV column is read from.
- **[How CP, Level, Form and Shadow Are Solved](How-CP-Level-Form-and-Shadow-Are-Solved)**
  — the over-determined-stats trick behind level and form, and the shadow
  heuristic (plus its accuracy numbers).
- **[Options](Options)** — the full `scan-video.mjs` flag list.
- **[How It Works](How-It-Works)** — the macOS vs. Windows/WSL2 split, and
  the code layout.
- **[Development and Tests](Development-and-Tests)** — running `npm test`
  and what the bundled fixtures cover.
- **[Known Limitations](Known-Limitations)**
