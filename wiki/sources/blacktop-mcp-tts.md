---
type: source
category: "MCP servers & integrations"
source_url: https://github.com/blacktop/mcp-tts
tags:
  - text-to-speech
  - mcp-server
  - go
  - agent-announcements
  - speak-skill
  - multi-provider-tts
  - speech-lock
  - mcp-skills-extension
related:
  - elevenlabs.io
product: mcp-tts
detail_level: standard
created: 2026-12-02
updated: 2026-12-02
---

`blacktop/mcp-tts` is a small MIT-licensed Go MCP server (about 75 stars, v0.1.54) that gives MCP clients such as Claude Desktop, Claude Code, Codex CLI, Gemini CLI, and Cursor a way to speak aloud. It exposes one tool per speech backend (macOS `say`, a local Qwen3-TTS runner called Voice, ElevenLabs, Google Gemini TTS, and OpenAI Realtime), and it bundles a `speak` Agent Skill that tells an agent when to announce plans, finished work, and blockers. It matters for this wiki as a concrete example of audio as an attention channel for long-running agents, and of an MCP server that also ships its own skill through the MCP Skills extension.

_All claims below are sourced from ../../raw/github/blacktop-mcp-tts.md unless otherwise noted._

## What it does

The server "adds Text-to-Speech to things like Claude Desktop and Cursor IDE". It registers up to five tools: `say_tts`, `voice_tts` (only when the `voice-say` binary is resolvable on `PATH`), `elevenlabs_tts`, `google_tts`, and `openai_tts`. Each tool takes the text to speak plus provider-specific options such as voice, rate, or speed. Cloud tools need the matching API key in the environment.

- `say_tts` uses the macOS `say` binary with built-in system voices.
- `voice_tts` calls the local `voice-say` CLI from the author's separate Voice project to run Qwen3-TTS through MLX, with no API key and text and audio staying on the Mac. Presets are `Ryan` and `Aiden`, with a `small` 0.6B tier and a `large` 1.7B tier. The README warns that the Voice repository was still private when written.
- `elevenlabs_tts` uses the ElevenLabs API; the default voice is the premade "Sarah" voice, and free-tier keys can only use premade voices.
- `google_tts` uses Google Gemini TTS models, with 30 named voices (for example Kore, Puck, Zephyr).
- `openai_tts` uses OpenAI's Realtime API with ten voices and two models (`gpt-realtime-2.1-mini` by default, `gpt-realtime-2.1`), speed from 0.25x to 1.5x, and optional voice instructions. The README notes OpenAI retires `tts-1`, `tts-1-hd`, and `gpt-4o-mini-tts` on 6 January 2027, so the tool no longer accepts them.

## Installation

Install the binary with Go, then register it with the MCP client (../../raw/github/blacktop-mcp-tts.md):

```bash
go install github.com/blacktop/mcp-tts@latest
claude mcp add say -e GOOGLE_AI_API_KEY=your_key -e ELEVENLABS_API_KEY=your_key -e OPENAI_API_KEY=your_key -- mcp-tts
```

The README gives equivalent registration commands for Codex CLI (`codex mcp add say ...`), Gemini CLI (`gemini mcp add say mcp-tts ...`), and a JSON `mcpServers` entry for Claude Desktop. Key environment variables are `ELEVENLABS_API_KEY`, `ELEVENLABS_VOICE_ID`, `GOOGLE_AI_API_KEY` (or `GEMINI_API_KEY`), `OPENAI_API_KEY`, and `OPENAI_TTS_INSTRUCTIONS` (../../raw/github/blacktop-mcp-tts.md).

The `speak` skill installs separately: `npx skills add https://github.com/blacktop/mcp-tts --skill speak`, the Claude Code plugin marketplace (`claude plugin marketplace add blacktop/mcp-tts`, then `claude plugin install speak@mcp-tts`), Codex's skill installer, `gemini extensions install https://github.com/blacktop/mcp-tts.git`, or `install-skill.sh`, which copies the skill to `~/.agents/skills/speak` and symlinks it for the three agents (../../raw/github/blacktop-mcp-tts.md).

## Key features

- **Sequential speech by default.** One speech plays at a time so several agents do not talk over each other. Every `mcp-tts` process for a user shares one kernel file lock (`speech.lock` in the user cache directory). A request waits up to 45 seconds and then returns a "speech is busy" error. `MCP_TTS_ALLOW_CONCURRENT=true` or `--sequential-tts=false` turns this off.
- **Playback controls.** Volume defaults to half (`MCP_TTS_VOLUME` or `--volume`, above 0 and at most 1). `MCP_TTS_SUPPRESS_SPEAKING_OUTPUT` swaps the "Speaking: ..." tool reply for "Speech completed", which keeps the reply from interfering with the model's own answer.
- **Save audio to disk.** `MCP_TTS_OUTPUT_DIR` (or `--output-dir`) writes files named `tts_{timestamp}_{hash}.{ext}`, in AIFF for macOS `say`, MP3 for ElevenLabs, and WAV for Google and OpenAI; `--no-play` saves without playing. Voice is playback only.
- **Optional elicitation.** `MCP_TTS_ELICIT` enables interactive prompts; the README recommends leaving it off for agent use.
- **Rex terminal integration.** Inside a Rex terminal, playback reports a "Speaking" status record through Rex's program-status protocol, and `--rex-tab-label` optionally prefixes the tab label with a speaker icon during playback.
- **Cancellation.** The docs describe a custom cancellation manager and tool wrapper added because the underlying `mcp-go` library (v0.29.0 at the time) did not cancel contexts on `notifications/cancelled` (../../raw/github/blacktop-mcp-tts.md).

## Architecture

The code is Go. `main.go` starts the server, and `cmd/` holds the server wiring and one file per provider (`elevenlabs.go`, `google_audio.go`, `openai_realtime.go`, `voice_tts.go`, plus `playback*.go`, `volume.go`, `rex_*.go`, `elicitation.go`, `schemas.go`, `skills.go`). `internal/` contains `playback` and `speechlock` packages. Each utterance plays in its own child process (`afplay` or `voice-say` on macOS, a hidden `mcp-tts play` process on Windows) with a time budget based on the audio length, capped at 15 minutes; an overrunning player is terminated, and a surviving player keeps the speech lock so later requests time out rather than overlap (../../raw/github/blacktop-mcp-tts.md).

`docs/README.md` lists input validation, request-ID sanitization, command-injection prevention, and a limit of 1000 concurrent requests as security features, and the repo has a separate security review document. That docs page predates some current behavior (it still describes four cancellable TTS tools), so the main README is the better guide to the present tool set (../../raw/github/blacktop-mcp-tts.md).

The `speak` skill is published two ways: as files you install, and through the MCP Skills extension (`io.modelcontextprotocol/skills`), where the server serves its skill files as `skill://speak/` resources so a supporting client loads the version that matches the installed server. The README says Claude Code supports this from v2.1.331 as a beta that can still be switched off for an account (../../raw/github/blacktop-mcp-tts.md).

## Example usage

A raw JSON-RPC test from the repo, run against the server over stdio:

```bash
cat test/say.json | go run main.go --verbose
```

The server answers with `Speaking: Hello, world!`. In normal use the agent calls `say_tts` (or another tool) directly, or follows the `speak` skill, which fires at stopping points: a plan is finalized, an issue is resolved, a summary is ready, a long build or test phase changes state, or human approval or action is needed. The skill's description limits it to those two moments (a summary at a stopping point, or needing the user), says not to speak routine progress, and forbids speaking secrets, raw logs, or credentials. By default it uses local speech (alternating `voice_tts` and `say_tts` when both exist) and only uses cloud TTS after an explicit user choice; after a cloud quota or auth failure it disables automatic cloud TTS for the session (../../raw/github/blacktop-mcp-tts.md).

## Maintenance status

MIT license, Go, 75 stars and 20 forks as of the 2026-12-02 fetch. Latest release v0.1.54 (2026-11-26), with the last push on 2026-11-30, so it is actively maintained. The version number is still 0.x, and the README contains upgrade notes (for example, restart every MCP client after upgrading because servers from v0.1.49 and earlier use a different lock). The Voice backend depends on a repository that the README said was private (../../raw/github/blacktop-mcp-tts.md).
