---
type: source
category: "Media, voice & content"
source_url: https://cartesia.ai/
tags:
  - real-time-voice-ai
  - text-to-speech
  - streaming-speech-to-text
  - voice-agents
  - state-space-models
  - websocket-contexts
  - telephony
  - mcp-server
related:
  - elevenlabs.io
  - fish.audio
  - resemble-ai-chatterbox
product: cartesia
detail_level: standard
created: 2026-12-02
updated: 2026-12-02
---

Cartesia is an AI lab and API platform building real-time voice AI: the Sonic text-to-speech models, the Ink streaming speech-to-text models, and Managed Agents, a hosted platform for phone and web voice agents that combines them with an LLM of the customer's choice. Its pitch is latency and accuracy for live conversation (first audio in about 90 ms, 44 languages, "#1-ranked" on Artificial Analysis speech leaderboards per its own site), built on state space model research (SSMs, Mamba, H-Nets). It matters for this wiki because it is a voice-I/O layer that agent builders plug into: the docs ship an MCP server, agent skills, an `llms.txt`, and a paste-in rules prompt for Cursor, Claude Code, and Codex, so coding agents can build voice agents and call TTS/STT directly.

_All claims below are sourced from ../../raw/web/cartesia.ai.md unless otherwise noted._

## What it does

Cartesia sells three connected things through one API and a browser Playground:

- **Sonic 3.6** (`sonic-3.6`), text-to-speech with native support for 44 languages, streaming the first byte of audio in roughly 90 ms. The docs say it follows transcripts faithfully (confirmation codes, heteronyms) and varies pacing and intonation with emotional context without SSML.
- **Ink 2** (`ink-2`), streaming speech-to-text with native turn detection, so an agent knows when a speaker starts and finishes. An older `ink-whisper` model is also priced in the docs.
- **Managed Agents**, a platform for building and deploying voice agents. It uses Ink for transcription, an LLM you choose, and Sonic for speech, and handles turn-taking, interruptions, tool calls, knowledge retrieval, and telephony. Agents can be created in the Playground or through the API.

The landing page also lists voice cloning (a voice from a short clip into 40+ languages and accents), a voice library, dubbing, voice changer, and a set of free tools. Customers named on the site include ServiceNow, Retell, Quora, and EliseAI (5M+ voice calls a month).

## Key features

- **Real-time streaming.** TTS over bytes, SSE, and WebSocket endpoints; WebSocket "contexts" accept text incrementally and return audio chunks, which is the pattern for LLM-driven agents.
- **Voice control.** Voice cloning (instant and pro), custom pronunciation dictionaries, text normalization, volume/speed/emotion via `generation_config`, SSML tags, and Hinglish code-switching in Sonic 3.6.
- **Model versioning.** `sonic-3.6` tracks the latest stable snapshot, dated snapshots such as `sonic-3.6-2026-08-27` never change, and `sonic-preview` is a beta channel. Sonic 3.6 is described as backwards compatible with 3.5.
- **Managed Agents tooling.** Three tool kinds (system tools such as ending a call, webhook tools, client tools), dynamic variables, managed or custom LLMs, versions with publish and restore, call transcripts and recordings, call webhooks, outbound and batch calling, and evaluation metrics.
- **Telephony.** Cartesia-provisioned phone numbers, Twilio import, SIP trunking, and a long list of CRM, calendar, and contact-center integrations listed in `llms.txt` (3CX, 8x8, Aircall, Acuity, and others).
- **Deployment options.** The landing page offers the same models and agents across cloud (regional API endpoints), on-premise, and on-device, with in-region inference for data-residency and compliance needs.
- **Agent-facing developer tooling.** An MCP server (`https://mcp.cartesia.ai/mcp`, installable in Claude, Codex, and Cursor), the `cartesia-ai/skills` agent skill pack (`npx skills add cartesia-ai/skills`), `docs.cartesia.ai/llms.txt`, a `skill.md` capability summary, and a rules prompt for coding agents.

## Architecture and concepts

- **Model stack.** Sonic (TTS) and Ink (STT) are speech models running on state space model architectures; the landing page credits the team with pioneering SSMs, Mamba, and H-Nets, and says SSMs give low latency at scale.
- **Contexts and continuations.** A WebSocket connection manages multiple contexts, each a full-duplex stream. You `push()` text chunks (each sent with `continue: true`), call `no_more_inputs()` to send `continue: false`, and receive audio chunks. Cartesia keeps context history so prosody stays continuous across chunks.
- **STT turns.** Ink 2 emits `turn.update` events with incremental transcripts and a `turn.end` event with the full transcript; the docs recommend draining events after sending a `close` message.
- **Agent anatomy.** A Managed Agent bundles instructions (system prompt and an introduction line), language and voice, LLM, tools, and audio behavior. Phone calls and API sessions run the published version; the Playground preview runs the draft.
- **Auth and versioning.** Servers use `Authorization: Bearer <api_key>` against `https://api.cartesia.ai`; browsers and mobile clients use short-lived access tokens minted by a backend. Every request should send a `Cartesia-Version` header (the agent guide's default is 2026-08-14).
- **Billing model.** Credits meter model usage (TTS about 1 credit per character; Ink 2 3 credits per second of audio; infill 300 credits plus the TTS rate), while Managed Agents are billed per minute in USD ($0.03 base, +$0.014 with a Cartesia number, excluding LLM tokens).

## Main APIs

- `POST /tts/bytes`, `/tts/sse`, and the `/tts/websocket` endpoint for speech generation; `/infill/bytes` for audio that bridges two clips.
- `/stt` (batch), `/stt/websocket`, and `/stt/turns/websocket` for transcription.
- Agents, tools, knowledge folders and documents, calls, call batches, event webhooks, metrics, and phone number endpoints under the Managed Agents API (also exposed as MCP tools such as `create_agent`, `update_agent`, `create_agent_calls`, `provision_phone_number`).
- Voice endpoints (list, get, clone, localize, accents) and pronunciation dictionaries; `POST /access-token` for client tokens.
- SDKs: `pip install 'cartesia[websockets]'` for Python and `npm install @cartesia/cartesia-js` for JavaScript/TypeScript.

Minimal streaming TTS shape from the quickstart: open `client.tts.websocket_connect()`, create `connection.context(model_id="sonic-3.6", voice=..., output_format=...)`, `ctx.push(...)` chunks, `ctx.no_more_inputs()`, then iterate `ctx.receive()` for `chunk` and `done` events.

## When to use

- You are building a voice agent (phone or web) and want a managed pipeline for listening, turn-taking, tools, and telephony around your own choice of LLM.
- You need low-latency streaming TTS for LLM output, or streaming STT with built-in turn detection, in many languages.
- You want your coding agent to scaffold or manage voice agents through MCP and skills rather than hand-written scripts.
- You have on-premise, on-device, or regional data-residency requirements for speech workloads.
- Weigh against: it is a closed commercial API (pricing in credits plus per-minute agent fees), and the performance and ranking claims in this capture are the vendor's own.

## Ecosystem

- **Peers in the wiki:** [[elevenlabs.io]] (TTS/STT/voice-agents platform), [[fish.audio]] (voice models plus an agent platform), and [[resemble-ai-chatterbox]] (open-source TTS).
- **Integrations:** LiveKit, Pipecat, Twilio, Rasa, Thoughtly, Vision Agents by Stream, and community connectors for Anam, Bolna, Genesys, LiveAvatar, TrueFoundry, and Bandwidth are documented under Integrations.
- **Open-source assets:** `github.com/cartesia-ai` hosts the SDKs (`cartesia-python`, `cartesia-js`), the agent skills pack, and cookbook templates (Next.js, Python, Hono, Expo) such as an article-to-podcast generator, an EPUB audiobook converter, and a voice-mode MCP for coding agents.
- **Content and tools:** comparison and migration pages (for example against Amazon Polly, Bland, AssemblyAI, and Coqui), a voice AI glossary, use-case and industry pages, a free tools section, and a Changelog in the docs.
