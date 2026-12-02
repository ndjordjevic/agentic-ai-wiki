---
type: source
category: "Media, voice & content"
source_url: https://www.opus.pro/
companion_urls:
  - https://github.com/opus-pro/opusclip-mcp
raw_files:
  - ../../raw/web/opus.pro.md
  - ../../raw/github/opus-pro-opusclip-mcp.md
tags:
  - ai-video-clipping
  - short-form-video
  - mcp-server
  - agent-opus
  - clipanything
  - animated-captions
  - video-repurposing
  - social-publishing
related:
  - submagic.co
  - blackmagicdesign.com
  - calesthio-OpenMontage
  - higgsfield.ai
product: opus
detail_level: standard
created: 2026-12-02
updated: 2026-12-02
---

OpusClip (domain `opus.pro`) is an AI video platform that turns long videos into short, captioned, reframed clips and publishes them to social platforms, plus a second product, Agent Opus, that generates finished videos from a prompt, script, audio file or URL. For agent builders the notable part is the agent surface: a hosted, OAuth-authenticated MCP server (`https://mcp.opus.pro/mcp`, with an open-source MIT wrapper repo, `opus-pro/opusclip-mcp`) plus a REST API, a CLI/Claude Code skill and a Cursor plugin manifest, so coding agents and chat assistants can clip, edit, caption, reframe, censor, generate thumbnails and schedule posts without a custom integration. It sits in the same "AI short-form video" space as [[submagic.co]] and, on the generation side, near [[calesthio-OpenMontage]] and [[higgsfield.ai]], while professional finishing happens in tools like [[blackmagicdesign.com]]'s DaVinci Resolve.

_All claims below are sourced from ../../raw/web/opus.pro.md unless otherwise noted._

## What it does

OpusClip is marketed as "the #1 AI video clipping tool": a user drops a video link or file, and the AI analyzes it against social trends, picks highlight moments, rearranges them into a short, adds dynamic captions, re-layouts the frame, adds transitions and a call-to-action, and scores each clip for virality. Output goes to a results page where clips can be edited in an in-app text- and timeline-based editor, published or scheduled to connected social accounts, or exported (including as XML for Adobe Premiere Pro or DaVinci Resolve). The landing page cites "20M+ creators and businesses" while `llms.txt` says 16M+, and "OpusClip 4.0" is announced on the landing page.

The same company ships Agent Opus, described in `llms.txt` as "an end-to-end AI video agent that handles research, scripting, motion graphics, AI avatars, voiceover, and editing from a single prompt". Agent Opus has task-specific workflows (audio to video, script to video, text to video, URL to video, lyric video, whiteboard video, video downloader), integrates third-party video models (Veo, Gemini Omni, Kling, Luma, Pika, Hailuo, MiniMax, Hunyuan, Seedance, PixVerse, Grok Imagine; `llms.txt` notes Sora 2 was discontinued by OpenAI in April 2026), and has its own pricing and use-case galleries.

## Key features

- **ClipAnything.** A prompt-based clipping model that, per the product page, analyzes visual, audio and sentiment cues so it can clip vlogs, sports, TV shows and videos with little dialogue, not only talking-head podcasts; users can type natural-language prompts ("Give me a Lionel Messi goal"). Hands-Free mode auto-detects genre; Custom mode takes a genre and prompt.
- **ReframeAnything.** AI reframing to 9:16, 1:1 or 16:9 with subject tracking and optional manual tracking.
- **Captions and editing.** Animated word-level captions (the landing page says over 99% accuracy and lists 25+ languages), AI emojis/keywords, filler-word and pause removal, AI B-roll, AI voiceover, text overlays, transitions, trim and extend, brand templates (logo, fonts, colors, intro/outro), and "Recipes" that save an editing setup for reuse.
- **Publishing.** One-click or scheduled posting to connected social accounts, with AI-generated titles, descriptions and hashtags.
- **Teams.** Team workspaces, brand templates and API-based CMS integration.
- **Agent surface.** The MCP server and REST API described below. The MCP page lists tools such as `opusclip_submit_project`, `list_clips` (ranked clips with virality scores), `get_transcript`, `edit_clip`, `create_censor_job`, `export_clip` (HD, 4K or Adobe Premiere XML), `create_social_copy_job` and `schedule_publish`; the MCP page also publishes a comparison table claiming OpusClip is the only listed video MCP with clipping intelligence and OAuth.
- **Free tier and trial.** A new user gets a 7-day Pro trial with no credit card; afterwards a free-forever plan includes 60 credits per month. API access is gated to Pro (Beta), Max and Business plans.

## Architecture

The companion repo is a thin client package: OpusClip itself is a **hosted (remote) MCP server**, "nothing to build or run locally", authenticated via OAuth in the browser on first use with no API keys (../../raw/github/opus-pro-opusclip-mcp.md). The repo contains launchers rather than server code: an npm launcher (`@opusclip/mcp`, `bin.mjs`) and a Python launcher (`opusclip-mcp` on PyPI, `src/opusclip_mcp`) that proxy stdio to the hosted endpoint via `mcp-remote` for stdio-only clients; the PyPI launcher still needs Node.js 18+ (../../raw/github/opus-pro-opusclip-mcp.md). It also carries manifests for the MCP Registry (`server.json`, name `io.github.opus-pro/opusclip`, remote type `streamable-http`), a Cursor plugin (`.cursor-plugin/plugin.json`), a Grok Build plugin (`.grok-plugin/plugin.json`), a project `.mcp.json`, and `llms-install.md` for Cline (../../raw/github/opus-pro-opusclip-mcp.md).

Two distinct hosted endpoints exist and are not aliases: `https://mcp.opus.pro/mcp` for IDE and CLI hosts (Claude Code, Cursor, Cline, Codex, VS Code), and `https://api.opus.pro/api/mcp` for the Claude.ai / Claude Desktop custom connector, which excludes media generation. The bare host `https://mcp.opus.pro` is not an endpoint. On the connector, posting, scheduling, unscheduling and sharing tools return a link the user confirms in OpusClip rather than committing directly (agent-setup guide in the web raw).

The setup guide counts 37 tools on the full MCP server: 15 read tools, 14 write tools (approval prompt per call) and 8 media tools served only by `mcp.opus.pro` (thumbnail, speech, music and video generation, and reference-media analysis), with the Claude connector exposing the 29 workflow tools. `llms.txt` and the MCP marketing page instead say 29 tools (27 on the connector), so the tool count differs across pages of the same site. Credits are held when a generation job starts and released if it fails.

## Installation

The one-liner for Claude Code is `claude mcp add --transport http opusclip https://mcp.opus.pro/mcp`; other clients use the URL directly, and Cline uses `llms-install.md` (../../raw/github/opus-pro-opusclip-mcp.md). Stdio-only clients use `npx -y @opusclip/mcp` or `uvx opusclip-mcp` (../../raw/github/opus-pro-opusclip-mcp.md). Per-client setup, directory listings (MCP Registry, Smithery, cursor.directory, Cline marketplace) and a tool catalog are on `https://www.opus.pro/mcp` and `https://help.opus.pro/api-reference/agent-setup`. Calling tools requires a Pro Beta, Max or Business plan; any OpusClip account can complete OAuth and view the catalog.

## Example usage

```json
{
  "mcpServers": {
    "opusclip": {
      "url": "https://mcp.opus.pro/mcp"
    }
  }
}
```

(../../raw/github/opus-pro-opusclip-mcp.md)

Example prompts from the MCP page: "Turn this YouTube video into 10 viral clips.", "Reframe my webinar to 9:16 and caption it.", and "Find the best moment in this podcast and translate it to Spanish."

## When to use

- You have long-form video (podcasts, webinars, livestreams, interviews, gameplay) and want clips ranked for virality, captioned, reframed and scheduled, optionally driven from Claude Code, Cursor or another MCP client.
- You need a REST API for a clipping pipeline: limits per the API overview are 30 requests per minute per API key, 10-hour / 30 GB maximum video, 4 concurrent projects on Pro Beta and Max (50 on Business), 15 hours of API video per month on Pro Beta and Max, 1 credit per minute of video, a 10-credit per-project minimum, and a 30-day project expiry unless saved.
- Prefer Agent Opus when the goal is generating a new video (explainers, faceless or avatar videos, ads) rather than repurposing existing footage.
- Prefer a different tool when you want the editor to produce the full edit of a short talking-head video rather than clip a long one; [[submagic.co]] covers that with its Iris editor and also offers Magic Clips for long-to-short (per ../../raw/web/submagic.co.md, not this capture).

## Maintenance status

`opus-pro/opusclip-mcp` has 13 stars and 4 forks, is MIT-licensed, primary language Python, default branch `main`, last pushed 2026-11-23. The latest GitHub release is `v0.3.0` ("editing lands on the agent surface", 2026-09-03), while `package.json` and `pyproject.toml` are at 0.4.0. The repo is listed in the MCP Registry and on Smithery (../../raw/github/opus-pro-opusclip-mcp.md). `llms.txt` is marked "Last updated: August 2026".

## Ecosystem

- **Other developer surfaces.** `llms.txt` lists the REST API (`https://api.opus.pro/docs`, help-center API reference with webhooks, brand templates, social posting, clip editing), a separate CLI and Claude Code skill repo (`https://github.com/opus-pro/opus-skills`, not fetched here), and PyPI and npm packages for the MCP launcher.
- **Interoperability.** Clips can be exported to XML for Adobe Premiere Pro and DaVinci Resolve (see [[blackmagicdesign.com]]). The MCP page names beehiiv's MCP as a chained example and compares itself with HeyGen, VEED, Submagic and a DIY FFmpeg setup; [[submagic.co]] is the closest listed competitor with its own MCP server.
- **Content and resources.** A free-tools directory (200+ tools), comparison pages (CapCut, Descript, Riverside, HeyGen, Synthesia, InVideo, VEED), a research page drawn from a 36,000-project sample, a blog, learning center and customer stories; business solution pages for agencies, marketing, e-commerce, church, live streaming and others.

## Documentation

The help center (`help.opus.pro`, built on Mintlify, with its own `llms.txt`) has a user guide (brand kit, ClipAnything prompts, video sources and languages, recipes, editing, publishing, XML export) and an API/agent reference (quickstart, create project, query clips, brand templates, share, social posting, webhooks, edit clips, MCP and Claude-connector setup). `opus.pro/docs` itself returns 404; docs live on `help.opus.pro` and `api.opus.pro/docs` redirects to the API reference.
