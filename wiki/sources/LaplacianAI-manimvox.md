---
type: source
category: "Media, voice & content"
source_url: https://github.com/LaplacianAI/manimvox
tags:
  - explainer-video
  - manim
  - agent-skills
  - tts-voice-engines
  - facts-discipline
  - render-gating-checks
  - code-as-action
  - video-editing
related:
  - cymcymcymcym-notes-to-video
  - calesthio-OpenMontage
  - elevenlabs.io
  - github.com-canvas-commons
product: manimvox
detail_level: standard
created: 2026-12-02
updated: 2026-12-02
---

manimvox is an MIT-licensed Python package (about 7 stars, v0.9.0, alpha per the roadmap) that lets a coding agent make narrated explainer videos: it researches a topic, writes a cited script, animates it with Manim, narrates it with a text-to-speech voice, and checks the result before it ships. It ships twelve agent skills (for Claude Code, Codex, Cursor, Gemini CLI, and others), a `manimvox` CLI, and typed tools plus adapters for eight Python agent frameworks. It matters for this wiki because it is a worked example of how to give agents a reliable, self-checking media pipeline, with skills for workflow, consent gates, and checks that fail loudly, rather than a loose prompt. It is a larger and more agent-oriented take on the same Manim-plus-TTS idea as [[cymcymcymcym-notes-to-video]].

_All claims below are sourced from ../../raw/github/LaplacianAI-manimvox.md unless otherwise noted._

## What it does

A user asks an agent for "an explainer video of" a paper, a codebase, an idea, or a pull request, or to edit their own footage. The `manimvox` skill picks a workflow, checks setup with `manimvox doctor`, and hands over to a workflow skill (../../raw/github/LaplacianAI-manimvox.md):

| Request | Workflow skill | Result |
|---|---|---|
| a paper, article, or page | `manimvox-paper` | one video of about 5 to 8 minutes with every claim traced to the source |
| an idea with no source | `manimvox-concept` | a 3Blue1Brown-style video |
| a codebase or spec | `manimvox-playlist` | a beginner-to-advanced playlist of 5 to 9 episodes |
| a pull request | `manimvox-pr` | a 1 to 3 minute walkthrough |
| the user's own footage | `manimvox-edit` | footage cut, captioned, narrated, and scored |

Each workflow follows the same discipline described in the docs: sources first (asking before any web fetch), every claim written into `FACTS.md` with its source, a brief and direction step (`BRIEF.md`, `DIRECTION.md`), script before code, episodes built from kit components and blocks, a draft-look-fix loop with contact sheets, and a final render only when every check passes.

## Key features

- **Agent-first design.** Commands never prompt without a terminal, errors are one line, and downloads need `--yes` (or `MANIMVOX_ASSUME_YES=1`). The agent asks before installing anything, downloading a model, fetching from the web, or using an online voice; if it cannot ask, the answer is no.
- **Ten voice engines behind one interface.** Kokoro is the default and runs offline with no key; others are Piper, macOS `say`, edge-tts, OpenAI, ElevenLabs, Sarvam AI and Gnani.ai (Indian languages), and the XTTS-v2 and F5-TTS voice cloners. Every voice is levelled to one loudness (-16 LUFS by default) so switching voices does not change volume. The README notes licences were summarized and not legally reviewed, and that XTTS-v2 and F5-TTS are non-commercial.
- **Checks that gate a render.** Text contrast (WCAG 2.1), text off the safe stage or overlapping, and silent narration lines each exit non-zero.
- **3D and real assets.** `Episode3D`, glTF/OBJ/STL models via the `mesh-model` block, and `manimvox assets` for fetching models or data while recording licence and credit; non-commercial or unknown licences are refused unless allowed explicitly.
- **Screenshots, screen recordings, and an edit timeline** for product demos and the user's footage, with colour grading, stabilisation, green screen, speed ramps, multi-camera sync, and an OpenTimelineIO export described in the changelog.
- **Blocks.** Ready-made scene components copied into the project (venn, bar-ranking, sequence-diagram, code-diff, donut, and others); `manimvox blocks check` validates custom blocks in v0.9.0.
- **Cross-platform** on macOS, Linux, and Windows, using PyAV rather than a system ffmpeg (../../raw/github/LaplacianAI-manimvox.md).

## Architecture

The package lives in `src/manimvox/`: `cli.py`, `tools.py` (typed tools mirroring the CLI for agents without a shell), `integrations/` (adapters for Agno, LangChain Deep Agents, Pydantic AI, OpenAI Agents SDK, CrewAI, LlamaIndex, Haystack, and Google ADK), `kit/` (the `Episode` class, components, theme), `scenes/`, `post/` (music, captions, cards, join), `checks/`, and `voice/` with one module per engine. A project folder holds `series.json` (voice, speed, loudness, pronunciations, theme, episode list), `BRIEF.md`, `FACTS.md`, `SERIES.md`, `episodes/`, `out/`, and `research/` (../../raw/github/LaplacianAI-manimvox.md).

The central design choice is that the agent makes the video by writing code: each episode is a Python file built from the kit, rather than a long sequence of narrow tool calls. The docs justify this by citing Anthropic's "Code execution with MCP", Cloudflare's Code Mode, and the CodeAct paper. The repo's security note warns that an episode is Python and `render` runs it with the user's permissions, so untrusted models or input should run in a container or VM (../../raw/github/LaplacianAI-manimvox.md).

Skills are plain `SKILL.md` folders (twelve in `skills/`, with a generated `skills-manifest.json`), distributed through `npx skills add LaplacianAI/manimvox`, `manimvox skills install`, a Claude Code plugin marketplace, a Gemini CLI extension, and plugin manifests for Codex and Cursor (../../raw/github/LaplacianAI-manimvox.md).

## Installation

```bash
uv tool install "manimvox[kokoro]"     # or: pip install "manimvox[kokoro]"
manimvox doctor
npx skills add LaplacianAI/manimvox    # or: manimvox skills install
```

Python 3.11+ is required, plus Cairo and Pango system libraries on macOS and Linux. Extras add voices (`piper`, `edge`, `cloud`, `xtts`, `f5`), chart and 3D support (`matplotlib`, `plotly`, `trimesh`, `pyvista`), and the agent-framework adapters. The first run can take minutes while Pango builds its font cache, and Kokoro's model is a one-time 354 MB download (../../raw/github/LaplacianAI-manimvox.md).

## Example usage

By hand, an episode is a class with a `build()` method:

```python
from manimvox.kit import *

class Ep01(Episode):
    EP = 1
    TITLE = "What is a vector?"
    NCHAP = 1
    def build(self):
        self.intro("A vector is an arrow with a length and a direction.")
        self.chapter("Arrows", "Start with an arrow from the origin.")
        v = arrow(ORIGIN, RIGHT * 3 + UP * 2, color=ACCENT, label="v")
        self.say("This arrow goes three right and two up.", Create(v))
        self.outro(["A vector has a length and a direction"], "That is all a vector is.")
```

Then `manimvox draft ep01` (480p, no voice, contact sheets and layout report) and `manimvox render ep01 --yes` (1080p with voice) produce `out/ep01_vectors.mp4` and `.srt`, finishing with `audio check: ok` or exit code 1. In normal use the agent does these steps after the brief; for Python-framework agents, the adapters bind the tools to a single project folder (../../raw/github/LaplacianAI-manimvox.md).

## Maintenance status

MIT license, Python, 7 stars and no forks as of the 2026-12-02 fetch, so adoption is early. Releases are frequent: v0.9.0 ("custom blocks") on 2026-11-28 and a last push on 2026-11-29, with a detailed changelog and a roadmap that marks recent milestones (directed videos, 3D and real data, editing own footage) as shipped. The roadmap's own header still says "Released: 0.8.5 (alpha)", and the README says "eleven" agent skills in one place and "twelve" in another (the repo's `skills/` folder lists twelve). Planned next items include more gallery videos and benchmark runs for other harnesses and voices, with faster renders and more narration languages listed under "Later" (../../raw/github/LaplacianAI-manimvox.md).
