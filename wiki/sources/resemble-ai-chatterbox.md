---
type: source
category: "Media, voice & content"
source_url: https://github.com/resemble-ai/chatterbox
tags:
  - open-source-tts
  - zero-shot-voice-cloning
  - paralinguistic-tags
  - multilingual-tts
  - on-device-tts
  - audio-watermarking
  - retired-research
related:
  - elevenlabs.io
  - m-bain-whisperX
  - cartesia.ai
  - fish.audio
product: chatterbox
detail_level: standard
created: 2026-12-02
updated: 2026-12-02
---

Chatterbox is Resemble AI's family of MIT-licensed, open-source text-to-speech models (about 28.4k stars, Python), with zero-shot voice cloning from a short reference clip. The family covers Chatterbox-Turbo (350M parameters, English, native paralinguistic tags such as `[laugh]`), Chatterbox-Nano (110M, CPU-friendly), Chatterbox-Multilingual V3 (500M, 23 languages), a Single Language Pack of six dedicated finetunes, and the original 500M English model. An important caveat for readers of this wiki: the README now states that "as of August 2026, Chatterbox is retired research and is no longer maintained". The code stays public as an archive with no support or updates, and Resemble AI says it no longer sells text-to-speech or voice cloning and now builds deepfake-detection models. It is still a useful reference for what a locally runnable, voice-agent-grade open TTS stack looks like, as a counterpart to hosted TTS such as [[elevenlabs.io]] and to local speech-to-text such as [[m-bain-whisperX]].

_All claims below are sourced from ../../raw/github/resemble-ai-chatterbox.md unless otherwise noted._

## What it does

Chatterbox turns text into speech and can clone a voice from a reference audio clip (the README's examples use a roughly 10-second clip). It also includes voice conversion (`vc.py`, `example_vc.py`). The README's "Model Zoo" table gives the following guidance:

| Model | Size | Languages | Best for |
|---|---|---|---|
| Chatterbox-Turbo | 350M | English | Zero-shot voice agents, production; paralinguistic tags, lower compute and VRAM |
| Chatterbox-Nano | 110M | English | On-device and CPU inference; about 3x faster than realtime on 8 CPU cores |
| Chatterbox-Multilingual V3 | 500M | 23+ | Global applications, localization, cross-language voice cloning |
| Single Language Pack | 500M each | 6 finetunes | Priority languages and dialects (Chinese, Latam Spanish, Brazilian Portuguese, Spain Spanish, Portugal Portuguese, Hindi) |
| Chatterbox (original) | 500M | English | General zero-shot TTS with CFG and exaggeration tuning |

Turbo's speech-token-to-mel decoder was distilled from 10 generation steps to one, which is how it reaches lower latency. V3 is described as improving speaker similarity and reducing hallucination (unwanted continuation, repetition, off-prompt speech) over earlier multilingual models.

## Installation

```shell
pip install chatterbox-tts
```

Or from source: clone the repo and run `pip install -e .`, ideally in a conda environment with Python 3.11. The README says it was developed and tested on Python 3.11 on Debian 11, and `pyproject.toml` pins dependency versions (for example `torch==2.6.0` for Python below 3.14, `transformers==5.2.0`, `gradio==6.8.0`, and `resemble-perth`). The package metadata names the project `chatterbox-tts` at version 0.1.7 and requires Python 3.10 or newer.

## Key features

- **Zero-shot voice cloning** from a reference clip via `audio_prompt_path`.
- **Paralinguistic tags** native to Turbo and Nano: `[cough]`, `[laugh]`, `[chuckle]`, and more, inline in the text.
- **Multilingual V3** in 23 languages: Arabic, Danish, German, Greek, English, Spanish, Finnish, French, Hebrew, Hindi, Italian, Japanese, Korean, Malay, Dutch, Norwegian, Polish, Portuguese, Russian, Swedish, Swahili, Turkish, and Chinese. The legacy V2 checkpoint is selected by omitting `t3_model` or passing `"v2"`.
- **Tuning controls** on the original model: defaults of `exaggeration=0.5` and `cfg_weight=0.5`; lowering `cfg_weight` (around 0.3) helps fast reference speakers, and a higher `exaggeration` (0.7 or more) with a lower `cfg_weight` gives more dramatic speech.
- **Built-in PerTh watermarking.** Every generated file carries Resemble AI's imperceptible neural watermark (PerTh), which the README says survives MP3 compression and common edits. A short script with `perth.PerthImplicitWatermarker()` extracts it (0.0 for no watermark, 1.0 for watermarked).
- **Evaluation.** Turbo was evaluated with Podonos against ElevenLabs Turbo v2.5, Cartesia Sonic 3, and VibeVoice 7B; the README links public reports.

## Architecture

The package lives in `src/chatterbox/`. The entry modules are `tts.py` (original English), `tts_turbo.py` (Turbo and Nano), `mtl_tts.py` (multilingual), and `vc.py` (voice conversion). `models/` contains `t3`, `s3gen`, `s3tokenizer`, `tokenizers`, and `voice_encoder`. The README acknowledges CosyVoice, Real-Time-Voice-Cloning, HiFT-GAN, Llama 3, and S3Tokenizer. The repo also contains Gradio demo apps (`gradio_tts_app.py`, `gradio_tts_turbo_app.py`, `gradio_vc_app.py`, `multilingual_app.py`) and runnable examples including `example_for_mac.py`. Models are published on Hugging Face, with demo Spaces.

## Example usage

Turbo with a paralinguistic tag, cloning a reference voice:

```python
import torchaudio as ta
from chatterbox.tts_turbo import ChatterboxTurboTTS

model = ChatterboxTurboTTS.from_pretrained(device="cuda")
text = "Hi there, Sarah here from MochaFone calling you back [chuckle], have you got one minute to chat about the billing issue?"
wav = model.generate(text, audio_prompt_path="your_10s_ref_clip.wav")
ta.save("test-turbo.wav", wav, model.sr)
```

Nano loads through the same class with `ChatterboxTurboTTS.from_pretrained(device="cpu", nano=True)`. Multilingual V3 uses `ChatterboxMultilingualTTS.from_pretrained(device=device, t3_model="v3")` and `generate(text, language_id="fr")`.

## Maintenance status

The README banner says Chatterbox is retired research, effective August 2026, with no maintenance, support, updates, or paid tier. The repo is not marked archived on GitHub, and the last push is dated 2026-11-04 (a README update about Resemble AI's new deepfake-detection focus). The default branch is `master`. The latest GitHub release is v0.1.2 (2025-06-13), although `pyproject.toml` reads 0.1.7, so the package version has moved past the last tagged release. The repo has about 28,362 stars and 3,819 forks, and it is MIT-licensed. The disclaimer asks users not to use the model "to do bad things". Because the project is retired, its pinned dependency versions will not be updated upstream.
