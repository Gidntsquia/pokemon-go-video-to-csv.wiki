Take a screen recording of your Pokemon GO box — appraisal panel open,
swiped from Pokemon to Pokemon — and this turns it into a collection CSV
(`name,atk,def,sta,shadow,level,cp`). No Poke Genie export to keep up to
date, no typing stats in by hand.

Two things about the game make this harder than just reading text off the
screen, so the scanner works around both:

- **The Pokemon covers up its own CP.** A wing or a flame crossing the
  digits can make it misread (`968` comes back as `96`). So instead of
  trusting one frame, it settles CP per Pokemon using max HP and IVs too.
- **Nothing on screen says the level, form, or shadow status outright.**
  All three get worked out from CP, max HP, IVs, and (for shadow) a sliver
  of the details page peeking out above the panel.

Started as the video importer for
[pogo-gbl-team-generator](https://github.com/Gidntsquia/pogo-gbl-team-generator),
which reads the CSV this makes and figures out the best GO Battle League
teams you can build from it.

## The pages

- **[Setup](Setup)** — platform requirements, ffmpeg, Windows OCR.
- **[Recording and Reading](Recording-and-Reading)** — how to record, and
  what each CSV column comes from.
- **[How CP, Level, Form and Shadow Are Figured Out](How-CP-Level-Form-and-Shadow-Are-Solved)**
  — the math trick behind level and form, and the shadow heuristic (with
  its accuracy numbers).
- **[Options](Options)** — the full `scan-video.mjs` flag list.
- **[How It Works](How-It-Works)** — the macOS vs. Windows/WSL2 split, and
  the code layout.
- **[Development and Tests](Development-and-Tests)** — running `npm test`
  and what the bundled fixtures cover.
- **[Known Limitations](Known-Limitations)**
