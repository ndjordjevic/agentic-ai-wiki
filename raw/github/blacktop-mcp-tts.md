# blacktop/mcp-tts

## Metadata
- Stars: 75
- Primary language: Go
- Default branch: main
- Latest release: v0.1.54 (2026-11-26)
- License: MIT License
- Homepage: n/a
- Fetched: 2026-12-02
- Final URL: https://github.com/blacktop/mcp-tts
- Forks: 20
- Last pushed: 2026-11-30

## Description
MCP Server for Text to Speech

## README
<p align="center">
  <a href="https://github.com/blacktop/mcp-tts"><img alt="mcp-tts Logo" src="https://raw.githubusercontent.com/blacktop/mcp-tts/main/docs/logo.webp" height="200" /></a>
  <h1 align="center">mcp-tts</h1>
  <h4><p align="center">MCP Server for TTS (Text-to-Speech)</p></h4>
  <p align="center">
    <a href="https://mcptoplist.com/server/mcp.so%2Fmcp-tts%2Fblackto" alt="Actions">
          <img src="https://mcptoplist.com/badge/mcp.so%2Fmcp-tts%2Fblacktop.svg" /></a>
    <a href="https://github.com/blacktop/mcp-tts/actions" alt="Actions">
          <img src="https://github.com/blacktop/mcp-tts/actions/workflows/go.yml/badge.svg" /></a>
    <a href="https://github.com/blacktop/mcp-tts/releases/latest" alt="Downloads">
          <img src="https://img.shields.io/github/downloads/blacktop/mcp-tts/total.svg" /></a>
    <a href="https://github.com/blacktop/mcp-tts/releases" alt="GitHub Release">
          <img src="https://img.shields.io/github/release/blacktop/mcp-tts.svg" /></a>
    <a href="http://doge.mit-license.org" alt="LICENSE">
          <img src="https://img.shields.io/:license-mit-blue.svg" /></a>
</p>
<br>

## What? 🤔

Adds Text-to-Speech to things like Claude Desktop and Cursor IDE.  

It registers the existing TTS tools, plus `voice_tts` when `voice-say` is available on `PATH`:
 - `say_tts` 
 - `voice_tts` (when available)
 - `elevenlabs_tts`
 - `google_tts`
 - `openai_tts`

### `say_tts`

Uses the macOS `say` binary to speak the text with built-in system voices

### `voice_tts`

Uses the local `voice-say` CLI from [Voice](https://github.com/blacktop/Voice) to run Qwen3-TTS through MLX. Voice needs no API key and keeps text and audio on the Mac. The model reloads for every invocation, so startup typically takes several seconds; prefer it for summaries and announcements rather than time-critical alerts.

The tool is registered only when `voice-say` is resolvable on `PATH`. Optional parameters are:

- `voice`: preset voice `Ryan` or `Aiden`
- `tier`: `small` for faster 0.6B synthesis or `large` for higher-quality 1.7B synthesis
- `style`: free-text delivery guidance
- `describe`: free-text voice design; forces the 1.7B model and cannot be combined with `voice`

Voice plays audio directly and does not support `--output-dir`; with `--no-play`, calls fail without launching `voice-say`.

> [!WARNING]
> The Voice repository is currently private and will be released publicly soon, so the link requires access for now.

### `elevenlabs_tts`

Uses the [ElevenLabs](https://elevenlabs.io/app/speech-synthesis/text-to-speech) text-to-speech API to speak the text with premium AI voices

### `google_tts`

Uses Google's [Gemini TTS models](https://ai.google.dev/gemini-api/docs/speech-generation) to speak the text with 30 high-quality voices. Available voices include:

**Achernar, Achird, Algenib, Algieba, Alnilam, Aoede, Autonoe, Callirrhoe, Charon, Despina, Enceladus, Erinome, Fenrir, Gacrux, Iapetus, Kore, Laomedeia, Leda, Orus, Puck, Pulcherrima, Rasalgethi, Sadachbia, Sadaltager, Schedar, Sulafat, Umbriel, Vindemiatrix, Zephyr, Zubenelgenubi**

### `openai_tts`

Uses OpenAI's [Realtime API](https://developers.openai.com/api/docs/guides/realtime) to speak the text with 10 voices:

- **alloy** (Warm, conversational, modern)
- **ash** (Confident, assertive, slightly textured)
- **ballad** (Gentle, melodious, slightly lyrical)
- **coral** (Cheerful, fresh, upbeat)
- **echo** (Neutral, calm, balanced)
- **sage** (Soothing, empathetic, reassuring)
- **shimmer** (Bright, animated, playful)
- **verse** (Versatile, expressive)
- **marin** and **cedar** (the two voices OpenAI recommends for best quality)

Supports two models:
- **gpt-realtime-2.1-mini** - Default
- **gpt-realtime-2.1** - Larger model

OpenAI retires `tts-1`, `tts-1-hd` and `gpt-4o-mini-tts` on 6 January 2027, so this tool no longer accepts them, nor the `fable`, `nova` and `onyx` voices, which the Realtime API does not offer.

A Realtime model is conversational, so the tool instructs it to read the text word for word. Check the result on text where exact wording matters.

Additional features:
- Speed control from 0.25x to 1.5x (default: 1.0x)
- Custom voice instructions (e.g., "Speak in a cheerful and positive tone") via parameter or `OPENAI_TTS_INSTRUCTIONS` environment variable

## Configuration

### Rex speaking indicator

When an agent starts mcp-tts inside a [Rex](https://www.superlogical.com/rex/docs/) terminal, playback reports an independent working record titled **🔊 Speaking** using Rex's [program-status protocol](https://www.superlogical.com/rex/docs/build/program-status). Each playback clears its own record when it finishes, including failures and cancellation. Voice's record also covers model startup because `voice-say` handles synthesis and playback together.

Rex controls how records appear. Its documented tab behavior is a generic working indication on unfocused tabs; a second working record may be indistinguishable from Codex's existing activity. Receiving the record does not guarantee a separate Speaking label or speaker icon. Check the unfocused tab and Activity view in the installed Rex client before relying on either presentation.

For a visible tab-label marker, opt in with `mcp-tts --rex-tab-label`. This requires the `rex` CLI, a local Unix Rex server, and full inherited Rex session/block IDs. The server resolves the pane's exact window, temporarily prefixes its explicit label with **🔊**, and restores the original after the last overlapping playback. For an automatically named window, it uses the speaking terminal's title and then restores automatic naming; if no usable terminal title is available, it leaves the automatic label alone. Other mcp-tts processes and panes sharing that tab coordinate through private, per-user files in `/tmp`. Long labels are shortened only while marked. A detected manual rename relinquishes ownership until the overlapping playback finishes.

The existing independent OSC records remain enabled by default. A process crash or failed cleanup can leave the marker until the next opted-in playback in that tab; that playback recovers abandoned leases and preserves the saved original label. If the saved state is lost or corrupt, correct the label manually. Rex has no compare-and-set operation, so a manual rename made between the integration's final label read and write can still be overwritten.

Before using the new automatic-title behavior, stop or quiesce all older mcp-tts processes sharing a Rex tab, then start the upgraded instances. A rolling restart with v0.1.48 does not preserve overlap coordination for automatic titles.

The MCP server must inherit `REX_SESSION`, `REX_BLOCK`, and its controlling terminal. A detached or shared MCP server without that terminal cannot identify the caller's pane, so status reporting is disabled there. Speech still works normally.

For Codex, append `"REX_SESSION"`, `"REX_BLOCK"`, and `"REX_SERVER"` to the existing `env_vars` list under your `[mcp_servers.<name>]` entry in `config.toml`. Keep any provider variables already listed there. Launch Codex with `--no-daemon` inside Rex so its MCP child retains that terminal, then restart the MCP connection after changing the configuration. Rexurrect's Codex launcher already supplies `--no-daemon`.

### Sequential vs Concurrent TTS

By default, the TTS server enforces sequential speech operations - only one TTS request can play audio at a time. This prevents multiple agents from speaking simultaneously and creating an unintelligible cacophony. Subsequent requests wait their turn until the current speech completes.

**Multi-Instance Protection**: Every mcp-tts process of a user shares one speech lock, a kernel file lock on `speech.lock` in the `mcp-tts` folder of the user cache directory (`~/Library/Caches` on macOS, `%LocalAppData%` on Windows). The kernel releases it when its last holder exits, including a player that outlives its server.

- A request waits up to 45 seconds for its turn. After that the tool returns a "speech is busy" error instead of waiting forever. The error names the lock's recorded holder; that record says who held the lock, not why speech was delayed. Turns are not handed out in arrival order.
- Each utterance plays in its own child process (`afplay` or `voice-say` on macOS, with `say` rendering `say_tts` audio for `afplay`; a hidden `mcp-tts play` process on Windows) with a time budget based on the audio's length, capped at 15 minutes. A player that overruns its budget is terminated, then killed. If it still cannot be reaped within five seconds, the server reports failure and returns control; a surviving player retains the speech lock, so later requests time out instead of overlapping it. Such a player can require manual intervention.
- If a server is killed while speaking, its player keeps the lock until it stops making sound (macOS) or is ended with the server (Windows), so the next speaker does not talk over it. On macOS this covers players the server starts directly. Speech routed through a GUI login session from a background session is not covered: a server killed mid-speech there can still be talked over.
- On macOS, the server attempts a short stack sample of an overrunning player in `~/Library/Caches/mcp-tts/incidents/` (the newest ten are kept; they contain no speech text). Sampling is best effort and never delays termination.

**Upgrading**: restart every MCP client after upgrading. Servers from v0.1.49 and earlier use a different lock in `/tmp`. They keep running the old code until restarted and do not coordinate with the new lock, so old and new servers can speak over each other.

To allow concurrent TTS operations (multiple speeches playing simultaneously):

**Environment Variable:**
```bash
export MCP_TTS_ALLOW_CONCURRENT=true
```

**Command Line Flag:**
```bash
mcp-tts --sequential-tts=false
```

> **Note:** Concurrent TTS may result in overlapping audio that's difficult to understand. Use this option only when you explicitly want multiple TTS operations to run simultaneously.

### Suppressing "Speaking:" Output

By default, TTS tools return a message like "Speaking: [text]" when speech completes. This can interfere with LLM responses. To suppress this output:

**Environment Variable:**
```bash
export MCP_TTS_SUPPRESS_SPEAKING_OUTPUT=true
```

**Command Line Flag:**
```bash
mcp-tts --suppress-speaking-output
```

When enabled, tools return "Speech completed" instead of echoing the spoken text.

### Playback Volume

Speech plays at half volume by default (`0.5`). Speech voices are rendered close to full scale, so at full amplitude they play louder than most other audio at the same system volume. Set any value above 0 and at most 1:

**Environment Variable:**
```bash
export MCP_TTS_VOLUME=0.3
```

**Command Line Flag:**
```bash
mcp-tts --volume 0.3
```

`1` is full level. `say_tts` and the cloud voices play through the same player (`afplay` on macOS). `say_tts` renders each clip to a file before playing it, so every macOS voice, Siri voices included, drops by the same amount. `voice_tts` passes it to `voice-say` when the installed version lists a `--volume` option in `voice-say --help`; older versions play at full level. Saved audio files keep full level.

### Saving Audio to Disk

Save TTS audio output to files instead of (or in addition to) playing them:

**Environment Variables:**
```bash
export MCP_TTS_OUTPUT_DIR=/path/to/audio    # Save audio files to this directory
export MCP_TTS_NO_PLAY=true                  # Skip playback, only save (optional)
```

**Command Line Flags:**
```bash
mcp-tts --output-dir /path/to/audio          # Save and play
mcp-tts --output-dir /path/to/audio --no-play  # Save only, no playback
```

Files are saved with unique names: `tts_{timestamp}_{hash}.{ext}`

| Provider | Format |
|----------|--------|
| macOS say | AIFF |
| Voice | Playback only |
| ElevenLabs | MP3 |
| Google TTS | WAV |
| OpenAI TTS | WAV |

## Getting Started

### Install

```bash
go install github.com/blacktop/mcp-tts@latest
```

```bash
❱ mcp-tts --help

TTS (text-to-speech) MCP Server.

Provides multiple text-to-speech services via MCP protocol:

• say_tts - Uses macOS built-in 'say' command (macOS only)
• voice_tts - Uses local Qwen3-TTS through voice-say (when available on PATH)
• elevenlabs_tts - Uses ElevenLabs API for high-quality speech synthesis
• google_tts - Uses Google's Gemini TTS models for natural speech
• openai_tts - Uses OpenAI's TTS API with various voice options

Each tool supports different voices, rates, and configuration options.
Requires appropriate API keys for cloud-based services.

Designed to be used with the MCP (Model Context Protocol).

Usage:
  mcp-tts [flags]

Flags:
  -h, --help                       help for mcp-tts
      --no-play                    Skip playback, only save (requires --output-dir)
      --output-dir string          Save audio files to directory (env: MCP_TTS_OUTPUT_DIR)
      --rex-tab-label              Temporarily prefix the exact Rex tab label with 🔊 during playback
      --sequential-tts             Enforce sequential TTS (prevent concurrent speech) (default true)
      --suppress-speaking-output   Suppress 'Speaking:' text output
  -v, --verbose                    Enable verbose debug logging
      --volume float               Playback volume, above 0 and at most 1 (env: MCP_TTS_VOLUME) (default 0.5)
```

### Configuration

#### [Claude Desktop](https://claude.ai/download)

Add to `~/Library/Application Support/Claude/claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "say": {
      "command": "mcp-tts",
      "env": {
        "ELEVENLABS_API_KEY": "********",
        "ELEVENLABS_VOICE_ID": "EXAVITQu4vr4xnSDxMaL",
        "GOOGLE_AI_API_KEY": "********",
        "OPENAI_API_KEY": "********",
        "OPENAI_TTS_INSTRUCTIONS": "Speak in a cheerful and positive tone",
        "MCP_TTS_SUPPRESS_SPEAKING_OUTPUT": "true",
        "MCP_TTS_ALLOW_CONCURRENT": "false",
        "MCP_TTS_VOLUME": "0.5"
      }
    }
  }
}
```

#### [Claude Code](https://docs.anthropic.com/en/docs/agents-and-tools/claude-code/overview)

```bash
claude mcp add say \
  -e GOOGLE_AI_API_KEY=your_key \
  -e ELEVENLABS_API_KEY=your_key \
  -e OPENAI_API_KEY=your_key \
  -- mcp-tts
```

#### [Codex CLI](https://platform.openai.com/docs/guides/mcp)

```bash
codex mcp add say \
  --env GOOGLE_AI_API_KEY=your_key \
  --env ELEVENLABS_API_KEY=your_key \
  --env OPENAI_API_KEY=your_key \
  -- mcp-tts
```

#### [Gemini CLI](https://github.com/google/gemini-cli)

```bash
gemini mcp add say mcp-tts \
  -e GOOGLE_AI_API_KEY=your_key \
  -e ELEVENLABS_API_KEY=your_key \
  -e OPENAI_API_KEY=your_key
```

Or manually add to `~/.gemini/settings.json` (or `.gemini/settings.json` in project root):

```json
{
  "mcpServers": {
    "say": {
      "command": ["mcp-tts"],
      "env": {
        "GOOGLE_AI_API_KEY": "..."
      }
    }
  }
}
```

#### Environment Variables

- `ELEVENLABS_API_KEY`: Your ElevenLabs API key (required for `elevenlabs_tts`)
- `ELEVENLABS_VOICE_ID`: ElevenLabs voice ID (optional, defaults to the premade "Sarah" voice `EXAVITQu4vr4xnSDxMaL`). Free-tier API keys can only use **premade** voices — Voice Library (community/professional) voices return `402 paid_plan_required`.
- `GOOGLE_AI_API_KEY` or `GEMINI_API_KEY`: Your Google AI API key (required for `google_tts`)
- `OPENAI_API_KEY`: Your OpenAI API key (required for `openai_tts`)
- `OPENAI_TTS_INSTRUCTIONS`: Custom voice instructions for OpenAI TTS (optional, e.g., "Speak in a cheerful and positive tone")
- `MCP_TTS_SUPPRESS_SPEAKING_OUTPUT`: Set to "true" to suppress "Speaking:" output (optional)
- `MCP_TTS_ALLOW_CONCURRENT`: Set to "true" to allow concurrent TTS operations (optional, defaults to sequential)
- `MCP_TTS_OUTPUT_DIR`: Directory to save audio files (optional)
- `MCP_TTS_VOLUME`: Playback volume, above 0 and at most 1 (also `--volume`; optional, default 0.5). `voice_tts` uses it only with a `voice-say` that has a `--volume` option.
- `MCP_TTS_NO_PLAY`: Set to "true" to skip playback when saving (optional, requires `MCP_TTS_OUTPUT_DIR`)
- `MCP_TTS_ELICIT`: Set to "true" to enable interactive elicitation prompts (also `--elicit`; optional, default off). When off, tools use explicit arguments/defaults without prompting — recommended for agent use.

### Test

#### Test macOS TTS
```bash
❱ cat test/say.json | go run main.go --verbose

2025/03/23 22:41:49 INFO Starting MCP server name="Say TTS Service" version=1.0.0
2025/03/23 22:41:49 DEBU Say tool called request="{Request:{Method:tools/call Params:{Meta:<nil>}} Params:{Name:say_tts Arguments:map[text:Hello, world!] Meta:<nil>}}"
2025/03/23 22:41:49 DEBU Executing say command args="[--rate 200 Hello, world!]"
2025/03/23 22:41:49 INFO Speaking text text="Hello, world!"
```
```json
{"jsonrpc":"2.0","id":3,"result":{"content":[{"type":"text","text":"Speaking: Hello, world!"}]}}
```

#### Test Google TTS
```bash
❱ cat test/google_tts.json | go run main.go --verbose

2025/05/23 18:26:45 INFO Starting MCP server name="Say TTS Service" version=""
2025/05/23 18:26:45 DEBU Google TTS tool called request="{...}"
2025/05/23 18:26:45 DEBU Generating TTS audio model=gemini-3.8-flash-tts voice=Kore text="Hello! This is a test of Google's TTS API. How does it sound?"
2025/05/23 18:26:49 INFO Playing TTS audio via beep speaker bytes=181006
2025/05/23 18:26:53 INFO Speaking via Google TTS text="Hello! This is a test of Google's TTS API. How does it sound?" voice=Kore
```
```json
{"jsonrpc":"2.0","id":4,"result":{"content":[{"type":"text","text":"Speaking: Hello! This is a test of Google's TTS API. How does it sound? (via Google TTS with voice Kore)"}]}}
```

#### Test OpenAI TTS
```bash
❱ cat test/openai_tts.json | go run main.go --verbose

2025/05/23 19:15:32 INFO Starting MCP server name="Say TTS Service" version=""
2025/05/23 19:15:32 DEBU OpenAI TTS tool called request="{...}"
2025/05/23 19:15:32 DEBU Generating OpenAI TTS audio model=gpt-realtime-2.1-mini voice=coral speed=1.2 text="Hello! This is a test of OpenAI's text-to-speech API. I'm using the coral voice at 1.2x speed."
2025/05/23 19:15:34 DEBU OpenAI TTS audio data received bytes=288000
```
```json
{"jsonrpc":"2.0","id":5,"result":{"content":[{"type":"text","text":"Speaking: Hello! This is a test of OpenAI's text-to-speech API. I'm using the coral voice at 1.2x speed. (via OpenAI TTS with voice coral)"}]}}
```

#### Test the mutex behavior with multiple TTS requests

```bash
# Sequential mode (default) - speeches play one after another
cat test/sequential.json | go run main.go --verbose

# Concurrent mode - allows overlapping speech  
cat test/sequential.json | go run main.go --verbose --sequential-tts=false
```

## Skill: `speak`

This repo includes a **speak** skill that automatically announces plans, issues, and summaries aloud using TTS. It defaults to the host's macOS `say` voice, and can optionally assign distinct voices per project or message type so you can identify what is speaking from another room.

Skills follow the [Agent Skills](https://agentskills.io) open standard and work across Claude Code, Codex CLI, and Gemini CLI.

### Skill from the MCP server

The server also publishes the skill itself through the [MCP Skills extension](https://modelcontextprotocol.io/extensions/skills/overview) (`io.modelcontextprotocol/skills`), serving its files as resources under `skill://speak/`. A client that supports the extension loads the skill from the server, so it always matches the installed server version and needs no separate install. Claude Code supports it from v2.1.331 as a beta, but the feature can still be switched off for an account; when it is on, `/mcp` lists a skill count for the server. Clients without the extension ignore it, so install the skill with one of the methods below for them.

### Install Skill

#### skills.sh

```bash
npx skills add https://github.com/blacktop/mcp-tts --skill speak
```

#### Claude Code

**Via Plugin Marketplace** (recommended):
```bash
claude plugin marketplace add blacktop/mcp-tts
claude plugin install speak@mcp-tts
```

**Or manually:**
```bash
mkdir -p ~/.claude/skills
git clone https://github.com/blacktop/mcp-tts.git /tmp/mcp-tts
cp -r /tmp/mcp-tts/skill ~/.claude/skills/speak
```

The skill is now available. Claude will use it automatically when relevant, or invoke directly with `/speak`.

#### Codex CLI

**Using the skill-installer** (within a Codex session):
```
$skill-installer install the speak skill from https://github.com/blacktop/mcp-tts --path skill
```

**Or manually:**
```bash
mkdir -p ~/.codex/skills
git clone https://github.com/blacktop/mcp-tts.git /tmp/mcp-tts
cp -r /tmp/mcp-tts/skill ~/.codex/skills/speak
```

Restart Codex after installing.

#### Gemini CLI

Gemini CLI uses **extensions** to bundle skills. Install this repo as an extension:

```bash
gemini extensions install https://github.com/blacktop/mcp-tts.git
```

This installs the `speak` skill.

**Or manually** (skill only):
```bash
mkdir -p ~/.gemini/skills
git clone https://github.com/blacktop/mcp-tts.git /tmp/mcp-tts
cp -r /tmp/mcp-tts/skill ~/.gemini/skills/speak
```

> **Note:** Gemini CLI skills are experimental. Enable via `/settings` → search "Skills" → toggle on.

### Shared Skills Directory (Optional)

To maintain one copy across all agents, run the install script:

```bash
git clone https://github.com/blacktop/mcp-tts.git
cd mcp-tts
./install-skill.sh
```

This copies the skill to `~/.agents/skills/speak` and creates symlinks for Claude Code, Codex CLI, and Gemini CLI.

### Verify Installation

| Agent | Command |
|-------|---------|
| Claude Code | Ask "What skills are available?" or type `/speak` |
| Codex CLI | Skills load automatically on restart |
| Gemini CLI | `gemini extensions list` or check `/settings` for skills |

### How It Works

The skill should be selected after:

- **Planning complete** - When a plan/todo list is finalized
- **Issue resolved** - When a bug fix or error is resolved
- **Summary generated** - When completing a major task
- **Long operation changes state** - When a build, test, deployment, release, research, or monitoring phase completes or fails
- **Human intervention needed** - When approval, authentication, manual action, or an exhausted retry budget blocks progress

The skill defaults to local-only speech without probing credentials. When both are registered, it alternates `voice_tts` and `say_tts` roughly equally; urgent alerts may use fast `say_tts` first, with Voice preferred for the next eligible announcement. Both avoid cloud API quotas and keep spoken content on the Mac. A stated user preference overrides balancing and updates the project TTS configuration unless the request is explicitly one-off. Cloud TTS is used only after an explicit user choice or saved configuration. If that cloud provider hits a quota, token, authentication, or configuration failure, automatic cloud TTS is disabled for the session and the skill uses local speech—or remains text-only when no local tool is available. It never tries the other cloud providers automatically. For local `say` identity, leave `voice` unset to use the host System Voice unless the user intentionally selected an exact installed voice.

## License

MIT

## Docs

### docs/README.md
# 📚 MCP TTS Server Documentation

## 🎯 **Quick Start**
- **[Main README](../README.md)** - Project overview, installation, and usage
- **[Test Suite](../test/README.md)** - Testing guide and test files

## 🔒 **Security**
- **[Security Review](security/SECURITY_REVIEW.md)** - Comprehensive security analysis and fixes
- **[Command Injection Testing](../test/README.md#security-testing)** - How to test security features

## 🛠️ **Implementation**
- **[Cancellation System](implementation/cancellation.md)** - Complete cancellation feature implementation
- **[Architecture Overview](#architecture)** - System design and components

## 🧪 **Testing**
- **[Google TTS Tests](testing/google-tts-tests.md)** - Detailed Google TTS test documentation
- **[Test Suite Guide](../test/README.md)** - How to run and use tests

## 🏗️ **Architecture**

### **Core Components**
- **`cmd/root.go`** - Main MCP server with the existing TTS tools plus optional Voice registration
- **`cmd/cancellation_manager.go`** - Request tracking and cancellation system
- **`cmd/cancellable_wrapper.go`** - Tool wrapper providing cancellation support
- **`cmd/notification_handler.go`** - MCP cancellation notification processing

### **TTS Tools**
1. **`say_tts`** - macOS built-in text-to-speech (macOS only)
2. **`voice_tts`** - Local Qwen3-TTS through [`voice-say`](https://github.com/blacktop/Voice) (registered only when the binary is on `PATH`)
3. **`elevenlabs_tts`** - ElevenLabs API integration
4. **`google_tts`** - Google Gemini TTS models
5. **`openai_tts`** - OpenAI TTS API integration

### **Security Features**
- ✅ Request ID sanitization and validation
- ✅ Resource limits (1000 concurrent requests max)
- ✅ Input validation for all user inputs
- ✅ Command injection prevention
- ✅ Memory leak prevention with automatic cleanup

## 📊 **API Documentation**

### **Environment Variables**
```bash
# Required for respective services
export OPENAI_API_KEY="your-openai-key"
export ELEVENLABS_API_KEY="your-elevenlabs-key"  
export GOOGLE_AI_API_KEY="your-google-key"

# Optional configuration
export OPENAI_TTS_INSTRUCTIONS="Custom voice instructions"
export ELEVENLABS_VOICE_ID="custom-voice-id"
export ELEVENLABS_MODEL_ID="custom-model-id"
export MCP_TTS_VOLUME=0.5               # Playback volume, above 0 and at most 1
```

### **MCP Tools**
All tools support cancellation via MCP `notifications/cancelled` protocol.

#### **say_tts** (macOS only)
```json
{
  "name": "say_tts",
  "arguments": {
    "text": "Text to speak",
    "rate": 200,
    "voice": "Alex"
  }
}
```

#### **voice_tts** (`voice-say` required on `PATH`)
```json
{
  "name": "voice_tts",
  "arguments": {
    "text": "Text to speak",
    "voice": "Ryan",
    "tier": "small",
    "style": "calm and unhurried"
  }
}
```

`voice_tts` runs locally through MLX using [`voice-say`](https://github.com/blacktop/Voice) and needs no API key. The Voice repository is currently private and will be released publicly soon, so the link requires access for now. Use `describe` instead of `voice` to synthesize a voice from a free-text description; `describe` forces the 1.7B model. Model startup takes several seconds, so the tool is best suited to summaries and announcements rather than time-critical alerts. Voice plays audio directly and does not support server audio-file saving; calls made with `--no-play` fail without launching `voice-say`.

#### **elevenlabs_tts**
```json
{
  "name": "elevenlabs_tts", 
  "arguments": {
    "text": "Text to speak"
  }
}
```

#### **google_tts**
```json
{
  "name": "google_tts",
  "arguments": {
    "text": "Text to speak",
    "voice": "Kore",
    "model": "gemini-3.8-flash-tts"
  }
}
```

#### **openai_tts**
```json
{
  "name": "openai_tts",
  "arguments": {
    "text": "Text to speak",
    "voice": "coral",
    "model": "gpt-realtime-2.1-mini",
    "speed": 1.0,
    "instructions": "Speak clearly and professionally"
  }
}
```

## 🚀 **Deployment**

### **Production Checklist**
- [ ] Set required API keys as environment variables
- [ ] Run with non-root user
- [ ] Set up log rotation
- [ ] Configure resource limits
- [ ] Monitor for security warnings
- [ ] Use process supervisor (systemd/docker)

### **Performance**
- **Memory**: Bounded usage with 1000 request limit
- **Cancellation**: Immediate with context cancellation
- **Cleanup**: Automatic 30-minute timeout
- **Throughput**: Concurrent request processing

---

**Generated**: January 2025  
**Last Updated**: Security review and cancellation implementation complete

### skill/SKILL.md
---
name: speak
description: "Speaks a short digest through the mcp-tts MCP server whenever the user would otherwise have to be watching the screen to know something happened. Select it while composing the reply in two cases: you are writing a summary at a stopping point (a substantial task finished, a plan is ready, a long build/test/deploy/research phase changed state, a lengthy final result needs an audible digest), or you need the user (a question, a decision, approval, authentication, a manual action, a terminal blocker, an exhausted retry budget). Nothing announces on the agent's behalf, so an unspoken summary is a silent one. Do not use for routine progress, short answers, or intermediate steps."
---

# Speak

Use speech as an attention channel for meaningful agent transitions. Keep the complete result, evidence, and required interaction in text; audio only alerts the user or gives a short digest.

## Non-negotiable rules

- Preserve task truth. Never announce success while checks failed, were skipped, remain pending, or could not run.
- Never let a TTS failure change whether the main task continues, stops, succeeds, or fails.
- Never speak secrets, tokens, credentials, private keys, environment values, proprietary source, raw logs, stack traces, personal data, or full sensitive identifiers.
- Respect quiet requests. Stay silent in CI, headless sessions, non-interactive automation, or when no audio tool is available.
- Deduplicate announcements. Speak once per meaningful transition, blocker, or request for help.
- Make no persistent configuration changes unless the user explicitly asks.

## When to reach for this

Nothing announces on your behalf. No hook watches for finished turns or reads
your summary; if you do not elect to speak, the user hears nothing. Make that
election while you are composing the reply, not after sending it.

Two moments carry the obligation:

- **You are writing a summary at a stopping point.** A substantial task is done
  and you are handing back a wrap-up meant to be read. Speak a digest of it.
- **You need something from the user.** You are asking a question, presenting a
  decision, or blocked pending approval or manual action. Speak the ask.

Everything else stays silent. A short answer, a routine edit, a passing test, or
an intermediate step is not a stopping point.

## Decide whether to speak

| Event | Mode | Action |
|---|---|---|
| A substantial plan is finalized | Notify | Announce the objective and major phases, then continue |
| A long-running build, test, deployment, release, research, or monitoring operation changes phase | Notify | Announce a meaningful status transition, then continue |
| A major task completes or its final handoff is lengthy | Notify | Announce the outcome and where details are available |
| A transient failure has a safe recovery path | Silent | Recover within the retry budget |
| A fallback succeeds after a meaningful failure | Notify if useful | State the degraded path or limitation, then continue |
| A retry budget is exhausted or a terminal failure remains | Intervene | State the blocker and exact help needed |
| Approval, authentication, a consequential decision, manual action, or external-state change is required | Intervene | Announce once, provide the full request in text, then stop |
| A wait or monitoring poll is unchanged | Silent | Keep waiting without repeated announcements |
| A routine edit, tool call, short answer, or intermediate test passes | Silent | Continue normally |

## Long-running work

Do not emit spoken heartbeats for every poll or tool call. Announce a checkpoint only when at least one of these is true:

- A major phase completed or the expected completion time materially changed.
- Roughly ten minutes of extended work passed without a spoken update and there is a meaningful delta.
- A long operation completed, failed, timed out, or now requires human action.

Limit long-running updates to roughly one every ten minutes unless a new blocker requires immediate attention. Say what changed, what happens next, and whether the user is needed.

## Human intervention

Intervene when the agent cannot safely or usefully continue without the user:

- The next action needs new authority or approval.
- A consequential choice would materially change scope, behavior, cost, or risk.
- Authentication, a credential rotation, a GUI/device action, or another manual step is required.
- A non-retryable permission, configuration, missing-tool, or unsupported-environment error blocks progress.
- A bounded retry budget is exhausted with no distinct safe recovery path.
- An external dependency must change state before work can resume.

For the same transient, idempotent failure, make at most two safe recovery attempts. Do not retry authentication failures, permission denials, invalid arguments, missing tools, unsupported sessions, or destructive operations merely to avoid asking for help.

An intervention announcement must contain:

1. The project or agent identity.
2. The blocked outcome in plain language.
3. The exact decision or action needed.
4. Whether work is paused or a safe fallback is continuing.

Speech never replaces the written question or approval request. Follow the host's normal interaction rules, then wait when user input is genuinely blocking.

## Build the spoken message

Start with a short source label:

> "<project or agent> says: <outcome>. <next action or help needed>."

Use the repository name by default. If several agents share a repository and a task/session label is already known, include that label. Do not run broad discovery or persist a label solely for speech.

Keep messages to 20–50 words and one to three short sentences. Include only:

- The outcome or current state.
- A failed, skipped, or pending check when it changes the truth.
- The next action, or the exact help needed.

If the textual handoff will exceed roughly 200 words or contains several findings, speak only a digest. Never read a full summary, diff, file list, command transcript, log, stack trace, URL, or test matrix aloud.

Transform text for speech:

- Replace paths with a filename or component name.
- Replace hashes and opaque IDs with their purpose.
- Replace URLs with “the link in chat.”
- Replace long lists with a count and the most important item.
- Expand ambiguous abbreviations when pronunciation matters.
- Drop double square brackets. `say` reads `[[...]]` as a speech command rather than text.
- Use calm, direct language; do not dramatize failures.

## Choose a TTS tool

Use only tools present in the current MCP tool catalog. Do not probe `PATH`, credentials, environment variables, or shell startup files.

- **Balanced local default:** when both `say_tts` and `voice_tts` are exposed, alternate successful announcements within the session so each is used roughly equally. Start with the first local provider in the configured order and keep the rotation session-local.
- **Urgent intervention:** `say_tts` may go first because it starts quickly. Prefer `voice_tts` for the next eligible announcement to restore the balance.
- **Single local tool:** when only one local tool is exposed, use it directly. Do not call the interactive `tts` dispatcher or try cloud providers speculatively.
- **Cloud providers:** use only the one provider explicitly selected by the user or an existing user-created configuration, and never for sensitive material. Do not fan out across cloud providers.
- **Cloud failure:** on quota, token, authentication, or configuration failure, disable automatic cloud TTS for the rest of the session and use a local tool if available; otherwise remain text-only. A later explicit user request may select one cloud provider again.

Do not ask the user to choose a provider merely because several tools are exposed—the privacy-preserving, zero-API-token balanced local behavior is the default. Ask once only when the user requests a cloud voice without naming a provider, or when no local tool is available, at least one cloud tool is exposed, and spoken output is still desired. When the user states a provider preference or priority order, update the project configuration while preserving unrelated fields. Keep an explicitly one-off request session-local.

Treat the live MCP input schema as authoritative. Read [references/providers.md](references/providers.md) before selecting non-default parameters, applying fallback behavior, or honoring an existing provider configuration.

Loudness is a server setting (`MCP_TTS_VOLUME`, default `0.5`), not a tool argument. When the user says speech is too loud or too quiet, read the playback volume section of [references/providers.md](references/providers.md) before answering. Neither the spoken text nor the system volume is the right place to fix it.

For optional per-project voice identity explicitly requested by the user, also read [references/voice-pools.json](references/voice-pools.json).

## Rex speaking indicator

Builds of mcp-tts with Rex support report an independent working record titled **🔊 Speaking** through Rex's [program-status protocol](https://www.superlogical.com/rex/docs/build/program-status). Rex controls that record's presentation; alongside Codex's working record, it may produce no distinct tab label. For an explicitly requested visible marker, start mcp-tts with `--rex-tab-label`. The server then owns a temporary **🔊** prefix on the exact tab and restores the label after overlapping speech ends. This option requires a local Unix Rex server. Call TTS normally and leave both label and record cleanup to mcp-tts: a tool response can arrive before playback ends. Do not add your own per-call rename, move focus, overwrite another program's record, or report a false blocked/done state to attract attention.

An automatically named tab uses the exact speaking terminal's title while marked and returns to automatic naming afterward. Explicit labels and detected manual renames are preserved. If the terminal has no usable title, its automatic label stays unchanged. Stop or quiesce older mcp-tts processes sharing a tab before starting upgraded instances; v0.1.48 cannot coordinate the new automatic-title state during a rolling restart. Abrupt process termination can leave a marker until the next opted-in playback recovers its abandoned lease. Rex's label API has no compare-and-set, so a manual rename can still race the final read/write. Verify the actual label or GUI before claiming visible success; native status-record receipt alone is insufficient.

If no mcp-tts record arrives, check that the MCP server has the updated binary, inherited `REX_SESSION` and `REX_BLOCK`, and its controlling terminal. Visible activity is controlled by Rex's **Settings → Notifications → Program Activity → Show activity in tabs**. A detached or shared server without the caller's terminal cannot safely identify the speaking pane; keep the spoken source label and do not guess a tab. Use the Rex skill for further diagnosis when requested.

Codex filters the environment of stdio MCP servers. Its mcp-tts entry must include `REX_SESSION`, `REX_BLOCK`, and `REX_SERVER` in `env_vars`, preserving any existing provider entries. Terminal Codex must use `--no-daemon` so the MCP child retains the caller's terminal; Rexurrect's Codex launcher already does this. Restart the MCP connection after changing its launch configuration. Store variable names, never session-specific IDs.

## Workflow

1. Classify the event as silent, notify, or intervene.
2. Write the required user-facing status, result, or question in the normal channel.
3. Create a 20–50 word speech-safe digest with the source label.
4. Select the next available local tool using the configured preference or balanced rotation; use cloud only by explicit prior choice.
5. Attempt speech within the bounded fallback policy, then continue or stop according to the main task—not according to TTS success.

## Examples

**Long operation completed**

> "mcp-tts says: The release build finished and all required checks passed. The full artifact list is in chat."

**Lengthy final handoff**

> "ipsw says: The restore review is complete. I found two blocking safety issues and one follow-up; the evidence and file locations are in chat."

**Blocking intervention**

> "mcp-tts says: The Homebrew publication needs a new GitHub token. I posted the exact rotation steps and paused before tagging the release."

**Retry budget exhausted**

> "deployment agent says: The deploy failed twice with the same permission denial. I need access restored before I can continue."

**Long-running checkpoint**

> "firmware analysis says: Extraction finished and binary analysis is underway. No input is needed; I’ll speak again only at completion or if blocked."

## Completion check

Before returning:

- Was this transition important enough to interrupt the user?
- Does the spoken message match the verified textual truth?
- Is it under 50 words and free of sensitive details?
- If help is required, does it name one exact action and say that work is paused?
- Has this same transition already been announced?

If any answer is wrong, revise the message or stay silent.

### .claude-plugin/marketplace.json
```json
{
  "name": "mcp-tts",
  "owner": {
    "name": "blacktop"
  },
  "metadata": {
    "description": "Text-to-Speech skills for automatic announcements using TTS",
    "version": "1.1.0"
  },
  "plugins": [
    {
      "name": "speak",
      "description": "Automatically announces plans, issues, and summaries aloud using TTS. Each project gets a unique voice.",
      "source": "./",
      "strict": false,
      "skills": ["./skill"]
    }
  ]
}
```

### docs/ listing (names only)
- docs/README.md; docs/logo.webp; docs/implementation/cancellation.md; docs/security/SECURITY_REVIEW.md; docs/testing/google-tts-tests.md

## Top-level structure
- `.claude-plugin/` — Claude Code plugin marketplace manifest (`marketplace.json`, `speak` skill)
- `.github/` — CI workflows
- `.goreleaser.yaml` — release packaging config
- `.rules` — rules file
- `.vscode/` — editor settings
- `LICENSE` — MIT
- `Makefile` — build targets
- `README.md` — main documentation
- `cmd/` — CLI entrypoint and MCP server wiring (per docs/README.md: `root.go`, cancellation manager, cancellable wrapper, notification handler; the listing now also shows provider files `providers.go`, `elevenlabs.go`, `google_audio.go`, `openai_realtime.go`, `voice_tts.go`, `playback*.go`, `volume.go`, `rex_*.go`, `skills.go`, `elicitation.go`, `schemas.go`)
- `docs/` — documentation (README, implementation, security, testing)
- `gemini-extension.json` — Gemini CLI extension manifest
- `go.mod`, `go.sum` — Go module (primary language: Go)
- `hack/` — helper scripts (`make`)
- `install-skill.sh` — installs the `speak` skill to `~/.agents/skills/speak` with symlinks for Claude Code, Codex CLI, Gemini CLI
- `integration_test.go`, `play_integration_test.go` — integration tests
- `internal/` — internal packages (`playback`, `speechlock`)
- `main.go` — program entry
- `skill/` — the `speak` Agent Skill (`SKILL.md`, `references/providers.md`, `references/voice-pools.json`)
- `test/` — JSON-RPC test fixtures and shell test scripts (`say.json`, `google_tts.json`, `openai_tts.json`, `sequential.json`, `cli_agent_test.sh`, `say_concurrent_test.sh`, `README.md`, `json/`, `scripts/`)
