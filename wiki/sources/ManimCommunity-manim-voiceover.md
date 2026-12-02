---
type: source
category: "Media, voice & content"
source_url: https://github.com/ManimCommunity/manim-voiceover
tags:
  - manim-plugin
  - voiceover-as-code
  - text-to-speech
  - word-level-bookmarks
  - whisper-timing
  - python-animation
  - subcaptions
related:
  - redotvideo-revideo
  - elevenlabs.io
  - heygen-com-hyperframes
product: manim-voiceover
detail_level: standard
created: 2026-12-02
updated: 2026-12-02
---

Manim Voiceover is the Manim Community's official plugin for adding narration to [Manim](https://manim.community) math/explainer animations directly from Python, with no video editor in the loop (MIT, about 331 stars, Python, v0.4.0 released 2026-06-14). A scene inherits from `VoiceoverScene`, wraps animations in `with self.voiceover(text=...)` blocks, and the plugin generates (or records) the audio, measures its duration, and keeps the animation in sync. It supports several text-to-speech back ends, per-word "bookmarks" that trigger animations at specific spoken words, and machine translation of scripts. It matters for this wiki as a concrete "video as code" building block: narration, timing, and subtitles become part of the program, which is the same property that makes code-defined video engines such as [[redotvideo-revideo]] and [[heygen-com-hyperframes]] attractive to coding agents.

_All claims below are sourced from ../../raw/github/ManimCommunity-manim-voiceover.md unless otherwise noted._

## What it does

The README lists four capabilities: add voiceovers to Manim videos in Python without a video editor; record voiceovers from the microphone during rendering through a command-line interface; develop animations with auto-generated AI voices from free and proprietary services; and trigger animations at specific words in the voiceover, even for recordings, "thanks to OpenAI Whisper".

Supported TTS services named in the README are Gemini Text to Speech (recommended for AI voices), Azure Text to Speech, gTTS, and pyttsx3, plus the microphone recorder. The repo also contains `elevenlabs.py` and `openai.py` service modules and matching examples, and optional extras for `elevenlabs` and `openai`. Manim Voiceover can additionally use machine translation (DeepL, via the `translate` extra) to translate voiceovers into other languages.

The quickstart describes the core idiom: wrap the animation inside a `with self.voiceover(text="...") as tracker:` block. If the voiceover has not finished when the animation ends, Manim waits for it. The `tracker` exposes the voiceover's total and remaining duration (for example `self.play(Create(circle), run_time=tracker.duration)`), and the `text` argument is automatically reused as the video's subcaption unless a custom `subcaption` is supplied.

## Installation

```bash
pip install --upgrade "manim-voiceover[gemini,gtts]"
manim -pql gtts-example.py --disable_caching   # smoke test
```

The installation docs require Manim to be called with `--disable_caching` on every render (due to a Manim caching bug). Extras are optional (`azure`, `gtts`, `openai`, `pyttsx3`, `recorder`, `translate`, `elevenlabs`, `gemini`, `transcribe`, `all`). The plugin detects missing packages on the fly and asks permission to install them. Recording needs PortAudio/PyAudio, and speed changes use SoX (version 14.4.2 or higher). The package requires Python 3.11 or newer.

## Key features

- **Voiceover as a `with` block.** Narration reads like comments in the scene code, and sentences chain back to back.
- **Bookmarks.** Trigger an animation at a specific word of the narration; per-word timing relies on OpenAI Whisper (`transcribe` extra, `openai-whisper` and `stable-ts`), including for recorded audio.
- **Swappable speech services.** One `set_speech_service(...)` call selects Gemini, Azure, gTTS, pyttsx3, ElevenLabs, OpenAI, or the microphone `RecorderService`. The recommended workflow is to develop with an AI voice and then switch to `RecorderService` to record your own voice.
- **Subcaptions.** On by default; long captions are split (default maximum 70 characters per chunk); disabled when Manim's `save_last_frame` is set.
- **Multi-language.** gTTS supports the languages of Google Translate (the example scene is rendered in English and Vietnamese), and the translation docs cover DeepL-based translation.
- **Mixin-friendly.** `VoiceoverScene` can be combined with other scene classes such as `MovingCameraScene`, as long as parent variables or methods do not collide.

## Architecture

The package lives under `src/manim_voiceover/`. `voiceover_scene.py` defines `VoiceoverScene(Scene)` with `set_speech_service(...)` and `add_voiceover_text(...)`, which returns a `VoiceoverTracker` (`tracker.py`). `services/` holds a `base.py` `SpeechService` interface and one adapter per provider (`azure.py`, `elevenlabs.py`, `gemini.py`, `gtts.py`, `openai.py`, `pyttsx3.py`), a `recorder/` subpackage, `cache.py`, and `stitcher.py`. Supporting modules include `helper.py`, `modify_audio.py` (SoX-based speed changes), `defaults.py`, and a `translate/` subpackage. The package ships `py.typed`. Core dependencies are `manim`, `sox`, `pydub`, `mutagen`, `pydantic`, `python-dotenv`, and `python-slugify`.

The repository's `AGENTS.md` sets rules for agent-generated changes: keep changes small and reviewable, preserve the public package API, add tests for behavior changes, keep public functions annotated (Ruff `ANN`, ty, strict mypy), and run a long gate (ruff, ty, mypy, pytest with 85% coverage floor, mutmut mutation testing, pip-audit, and `slophammer` checks) before submitting.

## Example usage

```python
from manim_voiceover import VoiceoverScene
from manim_voiceover.services.gemini import GeminiService

class MyAwesomeScene(VoiceoverScene):
    def construct(self):
        self.set_speech_service(GeminiService(voice="Kore"))
        with self.voiceover(text="This circle is drawn as I speak.") as tracker:
            self.play(Create(circle), run_time=tracker.duration)
```

Gemini TTS needs an internet connection and a Gemini API key or Google Cloud Application Default Credentials. To record your own voice, swap in `RecorderService()` and render with `manim -pql my_awesome_scene.py --disable_caching`; the terminal then walks you through recording each line. The `examples/` directory includes `voiceover-demo.py` (the recommended starting point), `bookmark-example.py`, `approximating-tau.py`, per-service examples, `recorder-example.py`, and a translation example.

## Maintenance status

MIT license, 331 stars, 86 forks, default branch `main`, latest release v0.4.0 (2026-06-14), last push 2026-06-15. The `pyproject.toml` still classifies the project as "Development Status :: 3 - Alpha". The repo has a test suite (service contracts, recorder, translation CLI, example rendering, mutation contracts), Read the Docs documentation at https://voiceover.manim.community, and a Discord community through the Manim Community.
