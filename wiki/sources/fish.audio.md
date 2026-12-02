---
type: source
category: "Media, voice & content"
source_url: https://fish.audio/
tags:
  - text-to-speech
  - voice-cloning
  - speech-to-text
  - voice-agent-platform
  - expressive-tts-tags
  - realtime-streaming
  - mcp-server
  - agent-skills
related:
  - elevenlabs.io
  - cartesia.ai
  - resemble-ai-chatterbox
product: fish-audio
detail_level: standard
created: 2026-12-02
updated: 2026-12-02
---

Fish Audio is a voice-AI platform that pairs a consumer and creator web app (text-to-speech, voice cloning, speech-to-text, voice changer, audiobooks, a library of 2,000,000+ user-uploaded voices) with a developer API and a hosted voice-agent platform. Its own models are the S3 Pro text-to-speech model (recommended), Drama 3 for directed expressive performances, Live 3 for full-duplex agent conversation, and the `transcribe-2` speech-to-text family, descended from the open-source Fish Speech line. It matters for this wiki because the developer side is built for agent workflows: an MCP server with OAuth, installable agent skills for Claude Code and Cursor, an `llms.txt` docs index, and a Voice Agents platform with webhook, client, and system tools that coding agents can drive.

_All claims below are sourced from ../../raw/web/fish.audio.md unless otherwise noted._

## What it does

The landing page positions Fish Audio as "the most expressive, emotionally controllable real-time voice model," and splits the product into four tabs: Text to Speech, Voice Cloning, Speech to Text, and Voice Agent. Behind that:

- **Web app.** Creators type text with emotion and special tags (for example `[angry]`, `[whispering]`, `[laughing]`, `[pause]`), pick from the voice library, and generate voiceovers, audiobook narration (the page claims ACX/Audible-spec output), character voices, and chatbot voices. It also offers avatar lip-sync plus AI image, video, and avatar generation using third-party models (the page names GPT Image, Seedance, Kling, Veo, and Creatify).
- **Developer API.** REST and WebSocket endpoints for TTS, STT, instant and persistent voice cloning, voice design, and audio infill, with Python, JavaScript, and Go SDKs.
- **Agent platform.** "Fish Agents" is a hosted real-time voice-agent platform managed from a Builder console, the REST API, and client SDKs.

The landing page claims 8M+ users, 2,000,000+ voices, cloning "with perfect fidelity in 15 seconds," and 30+ languages for multilingual speech; the model docs list 68 supported languages for S3 Pro, so the two figures are not the same measure.

## Key features

- **Model line-up** (per the Models Overview): `s3-pro` (recommended general TTS, 68 languages, $15.00 per million UTF-8 bytes) and `s3-pro-free` (the same model at $0 under fair-use limits); `drama-3` (directed performance, $50.00 per million bytes, with a launch price of $10.00 through December 14, 2026); `live3` (full-duplex, English, Agent Platform and selected partners); `transcribe-2-pro` (recordings) and `transcribe-stream-2` (live audio); `voice-design-1` (a voice from a text description). Legacy `s2.1-pro` and `s2-pro` remain; `s1` and `transcribe-1` retire on December 31, 2026.
- **Drama 3 directions.** Plain-language directions in square brackets before the words they apply to, inline sounds and pauses, directions in any language, per-word delivery limits, mid-line language switching (experimental), phoneme pronunciation tags, multi-speaker dialogue, and audio infill to edit a recording.
- **Speech-to-text.** Word-level timestamps, speaker diarization and turns, emotion and vocal-event cues, a verbatim option, `text_format` (written or spoken numbers), and up to 128 `keyterms` on `transcribe-2-pro`; recordings up to 60 minutes.
- **Compatibility.** The Quick Start says apps already using the OpenAI, OpenRouter, ElevenLabs, or Groq SDKs can swap in a Fish Audio base URL and API key.
- **Voice agents.** Prompt, voice, knowledge base, webhook/client/system tools, dynamic variables, custom OpenAI-compatible LLM, LLM fallback, draft/publish versioning, preview calls, scripted agent tests (single turn, tool, and simulation, with pass/fail verdicts), deployment via widget, public agents, authenticated sessions, web/React/React Native/iOS/Android SDKs, and telephony (phone numbers, bring-your-own SIP, WhatsApp Business Calling, inbound and outbound calls, transfers, DTMF keypad menus), plus conversation history, post-call analysis, and HMAC-signed webhooks.
- **Enterprise.** Time-to-first-audio (TTFA), data processing agreement, and zero data retention guarantees are available under an enterprise agreement.

## Architecture and concepts

- **Model selection by header.** TTS and STT choose the model with a `model` HTTP header (for example `model: s3-pro`), not a body field. A missing or misspelled header does not fail: TTS falls back to `s2.1-pro`, and STT falls back to `transcribe-1`.
- **Model families.** S2.1-Pro branches into S3 Pro (steady, accurate), Drama 3 (expressive, directed), and Live 3 (full duplex). For STT, `transcribe-1` leads to `transcribe-1-pro` and `transcribe-stream-1`, then to Transcribe 2.
- **Agent lifecycle.** Workspaces, agents, draft and published versions, and sessions. Edits autosave to the draft; publishing freezes an immutable numbered version, and live sessions always run the published configuration. Sessions are created with short-lived tokens minted on your backend (`POST /v1/agent/sessions`) or via public, origin-allowlisted agents.
- **Three surfaces, one agent.** The console, the REST API (`/v1/agent/*`), and the client SDKs (for example `@fishaudio/agent-client`) operate on the same agents.
- **Docs hosting.** `docs.fish.audio` is a Mintlify site with a curated `llms.txt` (explicitly "for AI agents") and an `llms-full.txt`; `fish.audio/llms.txt` itself returned 404.

## Main APIs

- `POST /v1/tts` (TTS), TTS with timestamps, and a WebSocket TTS stream; `POST /v1/asr` (STT) and `wss://api.fish.audio/v1/asr/realtime` for live transcription.
- `POST /v1/audio/infill` (drama-3 regeneration), `POST /v1/voice-design`, and model CRUD for voice clones (list, create, get, update, delete).
- Agent endpoints under `/v1/agent/*`, including sessions and `POST /v1/agent/phone-calls`.
- Key revocation and audit-event endpoints for security teams, plus the OpenAPI schema at `docs.fish.audio/api-reference/openapi.json`.
- SDKs: Python (`pip install fish-audio-sdk`, `FishAudio().tts.convert(text=..., model="s3-pro")`), JavaScript (`npm install fish-audio`, Node 20+), and Go (`github.com/fishaudio/fish-audio-go`).
- Agent tooling: MCP endpoint `https://api.fish.audio/mcp` (OAuth; Claude Code, Claude.ai, Cursor, Codex CLI, Windsurf setup shown) covering voices, speech, transcription, image/video generation, and Story Studio; and `npx skills add https://docs.fish.audio`, which installs the `fish-audio-sdk`, `fish-audio-api`, and `fish-audio-agents` skills.

## When to use

- You want expressive, emotion-tagged or directed TTS for narration, characters, or voiceovers, with cloning from a short sample.
- You are building a voice agent and want a hosted platform with tests, telephony (including WhatsApp and BYO SIP), and post-call analysis.
- You want to prototype at no cost (`s3-pro-free`) and migrate from an existing OpenAI/ElevenLabs/Groq-style client with a base-URL swap.
- You want a coding agent to write Fish Audio code correctly through installed skills or the MCP server.
- Weigh against: the cost and ranking claims on the landing page are vendor claims, and Live 3 is limited to English and selected partners.

## Ecosystem

- **Peers in the wiki:** [[elevenlabs.io]] and [[cartesia.ai]] (commercial voice APIs with agent platforms) and [[resemble-ai-chatterbox]] (open-source TTS).
- **Research and open source:** the footer lists OpenAudio, Fish Audio S3 Pro, S2 (open-sourced), S1, Fish Speech, and Fish Diffusion; the GitHub organization is `github.com/fishaudio`.
- **Other products:** Dropline AI dictation (`dropline.fish.audio`), Stem Splitter, Audio Translation, Sound Effects, Audiobooks, and an affiliate program.
- **Partners and customers** shown on the landing page include HeyGen and Retell; a Discord community and support email are listed in the docs.
