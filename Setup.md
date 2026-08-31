## Requirements

Requires Node ≥ 18, plus:

- **macOS** — the Xcode Command Line Tools (`xcode-select --install`).
- **Windows** — ffmpeg (`winget install -e --id Gyan.FFmpeg`, then reopen
  the terminal). Windows OCR ships with Windows 10/11; it needs the English
  (United States) language pack, which is present on almost every install.
- **WSL2** — ffmpeg inside the distro (`sudo apt install ffmpeg`); a Windows
  `ffmpeg.exe` on the PATH works too. OCR still runs through the host's
  `powershell.exe`, so nothing else to install.

**Runs on macOS and Windows (including WSL2) only.** On macOS, frame
decoding is AVFoundation and text recognition is Apple's Vision framework,
both system frameworks — no npm dependency, no ffmpeg, no OCR install. On
Windows the text is read by the OS's built-in Windows OCR engine, so the one
install is ffmpeg for frame decoding. Plain Linux has neither a decoder nor
an OCR engine to lean on and is not supported.

## Install

```bash
npm run setup   # or: bash scripts/setup.sh
```

This clones a pinned, read-only, sparse copy of [pvpoke](https://pvpoke.com)'s
engine and data into `vendor/pvpoke` (gitignored — required after every fresh
clone; there are no npm dependencies to install). The scanner executes
pvpoke's own CP/level math to verify every row it writes — nothing about the
game's stat formulas is reimplemented here.
