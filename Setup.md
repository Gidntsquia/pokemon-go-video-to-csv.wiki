## Requirements

Needs Node ≥ 18, plus:

- **macOS** — the Xcode Command Line Tools (`xcode-select --install`).
- **Windows** — ffmpeg (`winget install -e --id Gyan.FFmpeg`, then reopen
  the terminal). Windows OCR comes with Windows 10/11 already; it just
  needs the English (United States) language pack, which almost every
  install has.
- **WSL2** — ffmpeg inside the distro (`sudo apt install ffmpeg`) works, or
  a Windows `ffmpeg.exe` on the PATH. OCR still goes through the host's
  `powershell.exe`, so there's nothing else to install there.

**Only macOS and Windows (including WSL2) work here.** On macOS, frame
decoding is AVFoundation and text recognition is Apple's Vision framework —
both come with the OS, no npm dependency, no ffmpeg, nothing to install for
OCR. On Windows, ffmpeg handles decoding and the built-in Windows OCR
handles the text. Plain Linux doesn't have either one to lean on, so it's
not supported.

## Install

```bash
npm run setup   # or: bash scripts/setup.sh
```

This clones a pinned, read-only, sparse copy of [pvpoke](https://pvpoke.com)'s
engine and data into `vendor/pvpoke` (gitignored — run this after every
fresh clone; there are no other npm dependencies). The scanner runs
pvpoke's own CP/level math to check every row before writing it — none of
the game's stat formulas are reimplemented here.
