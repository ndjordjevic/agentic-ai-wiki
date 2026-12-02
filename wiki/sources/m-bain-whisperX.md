---
type: source
category: "Media, voice & content"
source_url: https://github.com/m-bain/whisperX
tags:
  - speech-recognition
  - word-level-timestamps
  - forced-alignment
  - speaker-diarization
  - faster-whisper
  - batched-inference
  - voice-activity-detection
  - interleaved-context
related:
  - Starmel-OpenSuperWhisper
  - bradautomates-claude-video
  - hex.kitlangton.dev
  - resemble-ai-chatterbox
product: whisperx
detail_level: standard
created: 2026-12-02
updated: 2026-12-02
---

WhisperX is a BSD-2-Clause Python package (about 26.4k stars, latest release v3.8.6) from Max Bain at the University of Oxford's Visual Geometry Group. It wraps OpenAI's Whisper ASR in a pipeline of voice-activity-detection-based batching, forced phoneme alignment, and speaker diarization. The result is fast transcription (the README claims 70x realtime with large-v2) with accurate word-level timestamps and speaker labels, rather than Whisper's utterance-level timestamps, which can be off by several seconds. It matters to this wiki as the open-source building block behind caption, subtitle, and meeting-transcript pipelines, and the natural local counterpart to the dictation apps and transcript-reading agent skills already in the wiki, such as [[Starmel-OpenSuperWhisper]] and [[bradautomates-claude-video]].

_All claims below are sourced from ../../raw/github/m-bain-whisperX.md unless otherwise noted._

## What it does

The README lists five capabilities: batched inference for 70x realtime transcription with Whisper large-v2; a `faster-whisper` backend that needs under 8GB of GPU memory for large-v2 with `beam_size=5`; accurate word-level timestamps using wav2vec2 alignment; multispeaker ASR with speaker ID labels from `pyannote-audio` diarization; and VAD preprocessing that reduces hallucination and enables batching with no WER degradation.

It explains the problem it addresses: Whisper is accurate but gives timestamps at the utterance level, and OpenAI's Whisper does not natively support batching. WhisperX transcribes VAD-cut segments in batches, then aligns each word to the audio with a language-specific phoneme model, then optionally attaches speaker IDs. Differences from stock Whisper that the README calls out: transcription runs without timestamps to allow single-pass batching, segments come from VAD rather than buffered transcription, and `--condition_on_prev_text` defaults to `False` to reduce hallucination. The 2026 "context-aware interleaved batching" feature (`--interleaved_context`, `interleaved_context=True`) lets context pass from the previous segment, improving punctuation and proper nouns on long audio, and the README points to an arXiv preprint (2608.31170).

## Installation

For GPU use, the README says to install the CUDA toolkit 12.8 first; CPU-only use skips that step.

```bash
pip install whisperx
# or
uvx whisperx
```

Developer install: `git clone https://github.com/m-bain/whisperX.git`, `cd whisperX`, `uv sync --all-extras --dev`. You may also need ffmpeg and Rust, per OpenAI's Whisper setup notes. Optional acceleration: `pip install "whisperx[fast]"` (Numba) speeds up forced alignment by 30x to 100x on long audio, with a silent fallback to PyTorch when Numba is absent. Speaker diarization needs a Hugging Face read token (`--hf_token`) and acceptance of the user agreement for `pyannote/speaker-diarization-community-1`. `pyproject.toml` requires Python 3.10 to below 3.14, and depends on `faster-whisper`, `ctranslate2`, `pyannote-audio>=4.0.0`, and `torch~=2.8.0`.

## Key features

- **Fast batched ASR** on a `faster-whisper` / CTranslate2 backend.
- **Word-level timestamps** via wav2vec2 forced alignment (dynamic programming, optionally JIT-accelerated with Numba). English, French, German, Spanish, and Italian have default torchaudio models, and many other languages use Hugging Face models listed under `DEFAULT_ALIGN_MODELS_HF`; unsupported languages need a phoneme ASR model from the Hugging Face hub.
- **Speaker diarization** with `pyannote-audio`, with optional `--min_speakers` and `--max_speakers`.
- **Two VAD options**, pyannote and Silero.
- **Subtitle output** with `--highlight_words True` to visualize word timings in `.srt`.
- **Low-memory options.** Reduce `--batch_size`, use a smaller model, or use `--compute_type int8`; CPU use is `--compute_type int8 --device cpu`.
- **Stated limitations.** Words without alignment-dictionary characters (such as "2014." or "£13.60") get no timing; overlapping speech is handled poorly; diarization is "far from perfect"; a language-specific wav2vec2 model is needed.

## Architecture

The pipeline has four stages: VAD segmentation, batched Whisper transcription, wav2vec2 forced alignment, and diarization with speaker assignment. The `whisperx/` package maps onto them: `asr.py` (batched `faster-whisper` transcription), `vads/` (`pyannote.py`, `silero.py`, `vad.py`), `alignment.py`, `diarize.py`, with `transcribe.py`, `audio.py`, `SubtitlesProcessor.py`, `conjunctions.py`, `device_utils.py`, `schema.py`, and a CLI entry in `__main__.py`. `pyproject.toml` exposes the console script `whisperx`. Underlying work is credited to OpenAI Whisper, `faster-whisper`, CTranslate2, `pyannote-audio`, Silero VAD, and the PyTorch forced-alignment tutorial. The README cites the INTERSPEECH 2023 paper "WhisperX: Time-Accurate Speech Transcription of Long-Form Audio" and reports first place in the Ego4D transcription challenge.

## Example usage

Command line:

```bash
whisperx path/to/audio.wav
whisperx path/to/audio.wav --model large-v2 --diarize --highlight_words True
whisperx path/to/audio.wav --compute_type int8 --device cpu
```

Python, with the three explicit stages:

```python
import whisperx
from whisperx.diarize import DiarizationPipeline

model = whisperx.load_model("large-v2", "cuda", compute_type="float16")
audio = whisperx.load_audio("audio.mp3")
result = model.transcribe(audio, batch_size=16, interleaved_context=True)

model_a, metadata = whisperx.load_align_model(language_code=result["language"], device="cuda")
result = whisperx.align(result["segments"], model_a, metadata, audio, "cuda", return_char_alignments=False)

diarize_model = DiarizationPipeline(token=YOUR_HF_TOKEN, device="cuda")
result = whisperx.assign_word_speakers(diarize_model(audio), result)
```

## Maintenance status

The repo is active: its last push is dated 2026-11-21. The latest stable release is v3.8.6 (2026-05-25), and the repo also lists a 3.8.7rc1 pre-release (2026-06-26), which matches the version in `pyproject.toml`. It has about 26,426 stars and 2,687 forks, is licensed BSD-2-Clause, and is not archived. The README's TODO list still has open items (updated examples with diarization and word highlighting, `.ass` subtitle output removed in v3, benchmarking code, and word-level diarization), and the contribute section says the project is "already diverging from the original research scope". The README also carries a sponsor placement for Recall.ai's meeting-transcription API, and hosted WhisperX demos on Replicate.
