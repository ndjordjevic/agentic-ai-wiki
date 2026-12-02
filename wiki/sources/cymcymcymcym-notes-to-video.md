---
type: source
category: "Media, voice & content"
source_url: https://github.com/cymcymcymcym/notes-to-video
tags:
  - claude-code-skill
  - manim
  - explainer-video
  - cue-based-av-sync
  - tts-backends
  - scene-validator
  - 3blue1brown-style
  - ffmpeg
related:
  - LaplacianAI-manimvox
  - calesthio-OpenMontage
  - github.com-canvas-commons
product: notes-to-video
detail_level: standard
created: 2026-12-02
updated: 2026-12-02
---

`cymcymcymcym/notes-to-video` is a small MIT-licensed Claude Code skill (8 stars, v1.0.0) that turns notes in LaTeX, PDF, or plain text into narrated, 3Blue1Brown-style explainer videos using Manim for animation, a text-to-speech backend for narration, and ffmpeg for composition. The skill drives the whole pipeline (content extraction, narration with cue markers, Manim scene generation, validation, rendering, captions), and a bundled `video_utils` Python library supplies the helpers. It matters for this wiki as a compact, early example of a skill that packages a multi-step media pipeline for a coding agent, and as a smaller take on the same Manim-plus-TTS idea that [[LaplacianAI-manimvox]] pursues at larger scale.

_All claims below are sourced from ../../raw/github/cymcymcymcym-notes-to-video.md unless otherwise noted._

## What it does

The user asks Claude Code something like "make a 3b1b-style video from my_notes.tex". According to the README the skill then extracts key concepts from the notes, writes a narration script with cue markers, generates Manim scenes synced to the narration, validates the scenes for visual issues, and hands back the build command. The demo input is Section 11.5 (Variational Auto-Encoder) of the CS229 lecture notes by Andrew Ng and Tengyu Ma, and the repo's v1.0.0 release is a roughly three-minute "VAE Demo" video generated from it. The README disclaims any affiliation with 3Blue1Brown, Grant Sanderson, Stanford, or the Manim Community.

## Installation

This is a Claude Code skill rather than a standalone CLI; the npm package is a one-shot installer (../../raw/github/cymcymcymcym-notes-to-video.md):

```bash
npx notes-to-video
python3 -m venv ~/tools/.venv
~/tools/.venv/bin/pip install manim edge-tts pydub faster-whisper
```

`npx notes-to-video` copies `skills/notes-to-video/` into `~/.claude/skills/notes-to-video/` and `video_utils/` into `~/tools/video_utils/`. The skill itself lists Python 3.10+, FFmpeg, and optionally LaTeX (only if equations are used) as requirements. An alternative route is the Claude Code plugin marketplace (`/plugin marketplace add cymcymcymcym/notes-to-video`, then `/plugin install notes-to-video@notes-to-video-marketplace`) or a manual copy. Cloud TTS keys go in `~/tools/credentials/.env`.

## Key features

- **Cue-based audio-video sync.** The README calls this the core innovation: narration contains `{CUE_NAME}` markers at visual event points, TTS generates per-sentence audio and estimates cue positions by character ratio, Manim scenes read the cue timestamps, `until()` fills gaps with slow animation, and `sync()` waits for exact cue times.
- **Four TTS backends.** Edge-TTS (free, default), MiniMax (best quality, about $0.04/min), Chatterbox (local, voice cloning, needs an NVIDIA GPU), and OpenAI TTS (about $0.06/min).
- **Scene validator.** `validate_scenes.py` catches text overlaps, out-of-bounds elements, text overflow, and line-through-text problems before rendering.
- **Kerning workaround.** A `CText` helper works around Manim's Pango kerning problem (Manim issue 2844).
- **Cross-platform** on Linux, macOS, and Windows (../../raw/github/cymcymcymcym-notes-to-video.md).

## Architecture

The repo has three parts: `skills/notes-to-video/SKILL.md` (the skill definition, with `user-invocable: true` and tools limited to Read, Glob, Grep, Write, Edit, and Bash), `video_utils/` (`manim_helpers.py`, `tts_edge.py`, `tts_minimax.py`, `tts_local.py`, `tts_openai.py`, `validate_scenes.py`, `captions.py`), and `bin/notes-to-video.js`, the npm installer. Each video lives in its own project subfolder, with `final/<project>/` holding the deliverable (mp4, srt, optional captioned mp4) and `intermediate/<project>/` holding scene code, narration scripts, TTS output, render cache, validator screenshots, and a scene-by-scene plan (../../raw/github/cymcymcymcym-notes-to-video.md).

The skill's pipeline includes a mandatory checkpoint before expensive work: it must confirm resolution and frame rate (default 1080p at 24 fps), target length and time allocation, caption format (soft `.srt` or burned-in), and TTS backend with the user. When the source is a paper or document, extracting source figures (rendered and clipped with PyMuPDF) is also marked mandatory (../../raw/github/cymcymcymcym-notes-to-video.md).

## Example usage

```
make a 3b1b-style video from my_notes.tex
```

The skill takes a source file path or a topic description as its argument. The build step the skill produces renders each scene, muxes per-scene audio, and optionally burns in captions (../../raw/github/cymcymcymcym-notes-to-video.md).

## Maintenance status

MIT license, Python, 8 stars and 1 fork as of the 2026-12-02 fetch. The only release is v1.0.0 (2026-04-12), and the last push was 2026-04-19, so it looks like a finished demo-stage project rather than an actively developed one (../../raw/github/cymcymcymcym-notes-to-video.md).
