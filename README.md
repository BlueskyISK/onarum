<p align="center">
  <strong>English</strong> · <a href="README.ko.md">한국어</a>
</p>

# Onarum (온아름)

**The local AI platform that runs big models fast on ordinary PCs.** Onarum is built on its own
inference engine. On a laptop with a 6 GB graphics card and the same model files, it writes up to
3.8 times faster than ollama, and after a restart it continues a long-document conversation in
1 second where ollama takes 393 (Llama 3.1 8B, 27K-token document). On top of the
engine sits a work agent that reads your files, makes Word, Excel and PowerPoint files, transcribes and
writes code, all on your own computer.

> **The name.** *On* (온) is a native Korean prefix meaning "whole, all, complete". *Arum* (아름) is
> the span of two arms held in a circle, and what they can hold, as in *han arum*, "an armful". Together:
> everything, held in your arms. Abundance, embrace, room for plenty.

<p align="center">
  <a href="https://onarum.com/en/">Website</a> ·
  <a href="https://github.com/BlueskyISK/onarum/releases/latest">Download</a> ·
  <a href="#performance">Performance</a> ·
  <a href="#what-onarum-does">What it does</a> ·
  <a href="#install">Install</a> ·
  <a href="https://github.com/BlueskyISK/onarum/issues">Report an issue</a>
</p>

## Performance

Most local AI apps slow down sharply once a model no longer fits in the graphics card's memory.
Onarum's engine manages graphics memory, RAM and SSD as one pool, measures your PC at install, and
places each part of the model where it runs fastest there. It also saves each conversation with its
state, so a long document is read once, not again after every restart.

### Writing speed on a 6 GB laptop GPU

Laptop: i7-9750H, 24 GB RAM, GTX 1660 Ti Max-Q 6 GB. Same model files in both apps, Onarum 0.5.0's
engine against ollama 0.40.26, December 31, 2026 - January 1, 2027. Tokens per second, average of 10
chat turns.

| Model (file size) | Onarum | ollama | |
|---|---:|---:|---:|
| Llama 3.1 8B (4.9 GB) | 37.3 | 9.8 | **3.8x** |
| MiMo-V2.6 9B (5.6 GB) | 35.6 | 12.7 | **2.8x** |
| Qwen4-35B-A3B (36 GB) | 27.5 | 11.7 | **2.4x** |
| Qwen3-30B-A3B (18.6 GB) | 34.1 | 14.6 | **2.3x** |
| Gemma 4 26B-A4B (16.9 GB) | 26.6 | 15.0 | **1.8x** |
| gpt-oss-20b (12.1 GB) | 25.5 | 15.0 | **1.7x** |

### Long documents on the same laptop

Seconds until the first word of the answer (lower is better), same conditions as above. Onarum first,
ollama second; "-" means not measured.

| Model | Read a 27K-token document | Continue after a restart | Same document, new chat |
|---|---:|---:|---:|
| Llama 3.1 8B | 371 vs 384 | **1.0 vs 393** | 0.5 vs 1.5 |
| Qwen3-30B-A3B | 405 vs 467 | **2.8 vs 467** | 1.3 vs 1.3 |
| Gemma 4 26B-A4B | 287 vs 334 | **2.0 vs 326** | 1.3 vs 5.8 |
| gpt-oss-20b | 186 vs 224 | 2.0 vs - | 1.3 vs - |
| Qwen4-35B-A3B | 241 vs 258 | - | - |
| MiMo-V2.6 9B | 249 vs 260 | - | - |

Measured with Onarum's engine given `--conv-keep-free-max 2` (the test laptop's C: drive had only
about 7 GB free, so the default rule of keeping 20 GiB free would have removed saved conversations).
ollama's gpt-oss-20b was measured again on January 1; its other values are from December 31.

### All comparisons so far

Each line compares Onarum and ollama on the same PC with the same model files. Faster or slower means
a difference of 5% or more.

| PC | What was compared | Onarum faster | About equal | Slower |
|---|---|---:|---:|---:|
| Laptop, GTX 1660 Ti 6 GB | 22 models x 8 scenes, ollama 0.40.21 (Dec 8-21) | 130 | 54 | 4 |
| MacBook Air M2, 8 GB | 9 models, ollama 0.40.22 (Dec 16-17) | 37 | 20 | 2 |
| Desktop, RTX 4090 24 GB | 5 models x 11 scenes that fit the app's context, Onarum 0.5.0 vs ollama 0.40.26 (Jan 1, 2027) | 31 | 12 | 4 |
| Laptop, CPU only | 5 models, ollama 0.40.21-22 (Dec 12-17) | 24 | 4 | 7 |

Where we are not ahead yet: when a model fits entirely in graphics memory (such as on an RTX 4090),
the lead is smaller; plain chat speed is often about equal, and one model with a draft model (Muse
Glimmer 1.5) is still slower in 4 scenes. On CPU only, reading a long document for the first time is
4-11% slower. Both are what we are working on now. Each result was measured with the engine of that date.

## What Onarum does

**35 chat models, ready to download.** Of the 35 chat models you can download in the app, we ran and
tuned 34 on our own laptop, desktop and Mac (31 of them compared with ollama on the same files). The
app also offers 2 translation models and 13 specialist models for dictation, read-aloud, images,
video, reading documents and searching your documents. [See every model](#models-you-can-download).

- **A work agent, not just a chat.** Give it a goal: it plans the steps, reads your files and the
  web, and saves Word, Excel and PowerPoint files with sources. It always asks before overwriting,
  deleting, sending or installing anything, and every report ends with a record of the files it
  actually read and made.
- **Fills in your company's forms.** Give it a Word, Excel or PowerPoint form such as a quote, and it
  fills in the blanks and works out the totals, keeping the form's own layout.
- **Searches your own documents.** Reads the folders you pick on your PC, finds passages by meaning and
  answers with sources. Nothing in those folders leaves your PC. Translation into 12 languages runs on
  your PC too.
- **English or Korean screens.** Pick the language when you install, and change it any time in Settings.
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

## Models you can download

Onarum 0.5.3, the current release. We ran and tuned 34 of the 35 chat models on our own laptop, desktop and Mac; Qwen3 30B-A3B Instruct 2507 is marked "testing" in the app. Sizes are download sizes.

**General chat (23)**

| Model | Made by | Download | Released | Notes |
|---|---|---|---|---|
| LFM3 1.7B | Liquid AI | 1.1 GB | Oct 2026 | Lightest, for PCs without a graphics card |
| Llama 3.2 3B | Meta | 2.0 GB | Sep 2024 | Light, fits 8 GB Macs and PCs |
| Phi-4-mini 3.8B | Microsoft | 2.5 GB | Feb 2025 | Light, mostly English |
| Dory 2.0 4B | NVIDIA | 2.7 GB | Dec 2026 | Small model that thinks long; English, math, code |
| Llama 3.1 8B | Meta | 4.9 GB | Jul 2024 | General chat |
| Gemma 4 E4B | Google | 5.0 GB | Mar 2026 | Small, for laptops |
| DeepSeek-R1-0528 Qwen3 8B | DeepSeek | 5.0 GB | May 2025 | Thinking, reasoning and math |
| Granite 4.2 8B | IBM | 5.3 GB | Aug 2026 | Work and tool use, mostly English |
| GLM-4.6V-Flash 9B | Z.ai | 6.2 GB | Dec 2025 | Thinking (text only for now) |
| Nemotron 3.5 Bolt E4B | NVIDIA | 6.2 GB | Oct 2026 | For laptops, natural Korean |
| Gemma 4 12B | Google | 7.1 GB | Jun 2026 | General chat |
| DeepSeek-R1 Distill Qwen 14B | DeepSeek | 9.0 GB | Jan 2025 | Thinking, reasoning and math |
| Moonlight 16B-A3B | Moonshot AI | 10.5 GB | Feb 2025 | MoE, fast even on a 6 GB laptop (no tool calls) |
| gpt-oss-20b | OpenAI | 12.1 GB | Aug 2025 | MoE, shows its reasoning separately |
| Gemma 4 26B-A4B | Google | 16.9 GB | Mar 2026 | MoE |
| Granite 4.2 30B | IBM | 17.7 GB | Aug 2026 | Work and tool use |
| GLM-4.7-Flash | Z.ai | 18.3 GB | Jan 2026 | MoE, thinking |
| Qwen3 30B-A3B | Alibaba | 18.6 GB | Apr 2025 | MoE, thinking, good Korean |
| Qwen3 30B-A3B Instruct 2507 | Alibaba | 18.6 GB | Jul 2025 | Preview: non-thinking update (not measured by us) |
| Nemotron 3.5 Lightning 30B-A3B | NVIDIA | 18.9 GB | Aug 2026 | MoE, very fast, thinking |
| Qwen3.8 27B | Alibaba | 19.4 GB | Aug 2026 | For 24 GB cards, good Korean, thinking |
| Nemotron 3.5 Bolt 74B-A9B | NVIDIA | 22.0 GB | Oct 2026 | Large MoE squeezed for 24 GB cards (2-bit) |
| Qwen4 35B-A3B | Alibaba | 37.3 GB | Dec 2026 | MoE, thinking, good Korean |

**Strong in Korean (7)**

| Model | Made by | Download | Released | Notes |
|---|---|---|---|---|
| Mi:dm 2.0 Mini 2.3B | KT | 1.4 GB | Jul 2025 | Light, Korean |
| Raon-1 nano | KRAFTON | 2.1 GB | Oct 2026 | Small, fits a 6 GB card |
| Kanana-2 3B | Kakao | 2.2 GB | Jul 2026 | Light, Korean |
| Mi:dm 2.0 Base 11.5B | KT | 7.0 GB | Jul 2025 | Strong Korean |
| Kanana-2 30B-A3B | Kakao | 18.6 GB | Jan 2026 | MoE, strong Korean |
| EXAONE 4.0 32B | LG AI Research | 19.3 GB | Jul 2025 | Strong Korean. No commercial use (research and education) |
| Raon-1 mini | KRAFTON | 19.7 GB | Nov 2026 | MoE, fits a 24 GB card |

**Coding (5)**

| Model | Made by | Download | Released | Notes |
|---|---|---|---|---|
| Qwen2.5-Coder 7B | Alibaba | 4.7 GB | Sep 2024 | Coding, light |
| MiMo-V2.6 9B | Xiaomi | 5.6 GB | Sep 2026 | Coding and agent work |
| DeepSeek-Coder-V2-Lite 16B | DeepSeek | 10.4 GB | Jun 2024 | MoE, coding |
| Muse Glimmer 1.5 30B | Meta | 15.7 GB | Dec 2026 | Coding and agents; about 2x faster with its draft model on 24 GB cards |
| Qwen3-Coder 30B-A3B | Alibaba | 18.6 GB | Jul 2025 | Coding MoE, long code |

**Translation only (2)**

| Model | Made by | Download | Released | Notes |
|---|---|---|---|---|
| Hy-MT3 1.8B | Tencent | 1.4 GB | Nov 2026 | Translation only, light even without a graphics card |
| Hy-MT3 7B | Tencent | 5.2 GB | Nov 2026 | Translation only, more accurate than 1.8B |

**Dictation, read-aloud, images, video, reading and searching documents (13)**

| Model | Made by | Download | Used for |
|---|---|---|---|
| Whisper large-v3-turbo (5-bit) | OpenAI | 0.57 GB | Dictation |
| Whisper large-v3-turbo (full) | OpenAI | 1.6 GB | Dictation |
| Whisper large-v3-turbo Korean fine-tune | Based on OpenAI | 1.6 GB | Dictation |
| Supertonic 3 | Supertone | 0.4 GB | Read aloud |
| Qwen3-TTS 0.6B | Alibaba | 1.3 GB | Read aloud |
| FLUX.2 klein 4B | Black Forest Labs | 5.3 GB | Images |
| Z-Image-Turbo | Alibaba | 6.5 GB | Images |
| Wan 2.2 TI2V 5B | Alibaba | 8.5 GB | Video (preview) |
| LTX-2.5 22B (4-bit) | Lightricks | 24.6 GB | Video up to 5 s (16 GB VRAM, 32 GB RAM or more) |
| PaddleOCR-VL 1.6 | Baidu | 1.8 GB | Reading scanned text |
| Qwen3-VL 2B | Alibaba | 2.6 GB | Describing photos and charts |
| BGE-M3 | BAAI | 0.63 GB | Document search |
| Qwen3-Embedding 0.6B | Alibaba | 0.64 GB | Document search |

**A model that is not on the list:** if you already have its GGUF file, `onarum add <name> <file.gguf>` registers it in place (no copy) and it shows up in the chat model picker. We have not tested such models: there is no speed estimate, recommendation or license notice, and a model whose architecture the engine does not know may not run. `onarum rm <name>` removes it from the list and leaves the file.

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

**"Windows protected your PC"?** Onarum's installer is not code-signed yet, so Windows SmartScreen
may stop it the first time. Click **More info**, then **Run anyway**. In-app updates do not show
this.

To check that your download is the original, compare its SHA-256 with `SHA256SUMS.txt` on the same
release page:

```bat
certutil -hashfile OnarumSetup-<version>.exe SHA256
```

(macOS/Linux: `shasum -a 256 <file>`.) The one-line installers check this for you.

### macOS and Linux

```sh
curl -fsSL https://github.com/BlueskyISK/onarum/releases/latest/download/install.sh | sh
```

Then `onarum open` opens the chat page in your browser (http://127.0.0.1:11500). Web search, reading
documents and tasks all happen on that page. `onarum run <model>` chats right in the terminal, but
terminal chat does not search the web. Remove Onarum with `... | sh -s -- --uninstall`.

### First steps

```sh
onarum open               # open the app: chat, web search, documents, tasks
onarum check              # what this PC can run, measured
onarum list --all         # models you can download
onarum run llama3.2:3b    # download a small model (2.0 GB) and chat in the terminal
onarum run kanana2:3b     # the same with a small Korean model (2.2 GB)
```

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

**Want a PC or model checked?** Open a [verification request](https://github.com/BlueskyISK/onarum/issues/new?template=verify-request.md)
with the model, your graphics card, RAM and OS, and what you want to do. We test what we can on our
own PCs and update the model list and this page. We are a small team, so we cannot buy every
graphics card; results from your PC help a lot.


Please open an [issue](https://github.com/BlueskyISK/onarum/issues). This repository holds releases
only; the source code is not public.
