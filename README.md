<p align="center">
  <strong>English</strong> · <a href="README.ko.md">한국어</a>
</p>

# Onarum (온아름)

**A local AI assistant that does real work on your own PC.** Chat, summarize documents, make Word, Excel
and PowerPoint files, transcribe meetings and write code, with your files never leaving your computer.
Onarum runs open models with its own inference engine, built to make big models fast on ordinary
graphics cards.

<p align="center">
  <a href="https://github.com/BlueskyISK/onarum/releases/latest">Download</a> ·
  <a href="#install">Install</a> ·
  <a href="#why-onarum">Why Onarum</a> ·
  <a href="https://github.com/BlueskyISK/onarum/issues">Report an issue</a>
</p>

## Install

| Platform | How | Status |
|---|---|---|
| **Windows** 10/11 (64-bit) | Installer from [Releases](https://github.com/BlueskyISK/onarum/releases/latest) (`OnarumSetup-<version>.exe`), or the one-liner below | Main platform: desktop app, tray icon, in-app updates |
| **macOS** (Apple Silicon, 13.3 or later) | One-liner below | Beta: command line + browser page, no app window yet |
| **Linux** (x86-64) | One-liner below | Beta: command line + browser page, no app window yet |

### Windows

Download `OnarumSetup-<version>.exe` from [Releases](https://github.com/BlueskyISK/onarum/releases/latest) and run it.
No administrator rights are needed, and the app tells you when a new version is out.

Or from Command Prompt:

```bat
curl -fsSL -o "%TEMP%\onarum-install.ps1" https://github.com/BlueskyISK/onarum/releases/latest/download/install.ps1 && powershell -NoProfile -ExecutionPolicy Bypass -File "%TEMP%\onarum-install.ps1"
```

This is an unsigned beta, so Windows may show "Windows protected your PC" on a direct install
(**More info → Run anyway**). In-app updates do not show it.

### macOS and Linux

```sh
curl -fsSL https://github.com/BlueskyISK/onarum/releases/latest/download/install.sh | sh
```

Then `onarum open` opens the chat page in your browser. Remove it with `... | sh -s -- --uninstall`.

### First steps

```sh
onarum check              # what this PC can run, measured
onarum list --all         # models you can download
onarum run <model>        # download a model and chat
onarum open               # open the app
```

## Why Onarum

- **Big models on ordinary graphics cards.** Onarum's engine manages graphics memory, RAM and SSD
  as one pool and places each part of a model where it runs fastest on *your* PC. On a laptop with a
  6 GB GTX 1660 Ti, a 30B mixture-of-experts model (an 18.6 GB file) writes at 28.5 tokens/s,
  against 14.4 for ollama with the same file. [1]
- **Long documents come back instantly.** A conversation over a 27,000-token document is saved
  with its state, so after a restart the next answer starts in about 2 seconds instead of reading the
  document again for several minutes. [1]
- **A work agent, not just a chat.** Give it a goal: it plans the steps, reads your files and the
  web, and saves Word, Excel and PowerPoint files with sources. It always asks before overwriting,
  deleting, sending or installing anything, and every report ends with a record of the files it
  actually read and made.
- **Picks the right model for your PC.** It measures your hardware and recommends a model for chat,
  documents, coding and light work, with the reasons, and warns you about models that are getting old.
- **Korean documents included.** Reads HWP and HWPX as well as PDF, Word, Excel and PowerPoint, and
  lists models that are good at Korean.
- **More than text.** Dictation, read-aloud and image generation run on your PC too (video
  generation is in preview).
- **Private by default.** Your chats and files stay on your computer. Web search is off until you
  turn it on, and then only the search words and page addresses go out, using your own search key.
- **Works with your tools.** An ollama-style API (`/api/*`) and an OpenAI-style API (`/v1/*`) on
  `http://127.0.0.1:11500`.

[1] Measured in December 2026 on a laptop with an i7-9750H, 24 GB RAM and a GTX 1660 Ti Max-Q 6 GB,
same model files, against ollama 0.40.21, with the engine of that time. Across all our comparisons on
that laptop: Onarum faster in 130, about equal in 54, slower in 4. When a model fits
entirely in graphics memory (for example on an RTX 4090), speed is close to ollama's; that is what
we are working on now.

## System requirements

- Windows 10 or 11, 64-bit. Fastest with an NVIDIA graphics card; other cards (Vulkan) and CPU-only
  PCs work too.
- 8 GB RAM or more (16 GB or more recommended) and free disk space for models (2-20 GB each).
- macOS: Apple Silicon (M1 or later). Linux: x86-64; Vulkan drivers to use the graphics card.

## Coming from BADA

BADA is now Onarum. Accept the update in the app: your chats, settings, downloaded models and the
files in Documents\BADA stay where they are. The `bada` command keeps working next to `onarum`.

## License

Free for personal use. Selling or renting Onarum, paid services built on it and redistribution are
not allowed. You may sell what you make with it (text, images and more), subject to the license of
the model you used. The full license ships with the app (`LICENSE.txt`; the Korean text prevails).
Onarum does not include model files: each model has its own license, shown before you download it.

## Feedback

Please open an [issue](https://github.com/BlueskyISK/onarum/issues). This repository holds releases
only; the source code is not public.
