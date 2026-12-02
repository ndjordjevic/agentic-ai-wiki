---
type: source
category: "Media, voice & content"
source_url: https://www.submagic.co/
tags:
  - ai-video-editor
  - animated-captions
  - magic-clips
  - iris-editing-agent
  - mcp-server
  - video-editing-api
  - short-form-video
  - social-publishing
related:
  - opus.pro
  - focusee.imobie.com
  - calesthio-OpenMontage
product: submagic
detail_level: standard
created: 2026-12-02
updated: 2026-12-02
---

Submagic is a hosted AI video editor for short-form video (TikTok, Instagram Reels, YouTube Shorts), sold as a web app with an iPhone app (no Android app). It started as an animated-caption generator (118 languages) and now bundles AI auto-editing (cuts, B-roll, zooms, music, sound effects), Magic Clips (long video to shorts), AI avatars, translation and direct publishing to social platforms. Its main edit path is Iris, an AI editing agent that takes a raw talking-head video, returns a finished short in a chosen style, and then takes changes in chat. For this wiki it matters because the whole product is also exposed to agents: a public REST API with webhooks, and a remote MCP server (`https://api.submagic.co/mcp`) that lets Claude, ChatGPT, Cursor, VS Code and other assistants caption, clip, edit with Iris, and publish from a conversation. It competes most directly with [[opus.pro]], and sits alongside screen-recording auto-editors such as [[focusee.imobie.com]].

_All claims below are sourced from ../../raw/web/submagic.co.md unless otherwise noted._

## What it does

The landing page pitches "Turn your raw videos into viral shorts": pick a template (or upload a video whose style Submagic should imitate), upload raw footage (any format, vertical or horizontal), let the AI add captions, cuts, B-roll, zooms, motion graphics and music, then adjust any element in an editor. The editor is transcript-based — deleting a sentence cuts it, and silences and filler words can be removed in one click — with a control panel for caption style, zooms, B-roll and music. Exports go up to 4K at 60 fps and can be published or scheduled to connected accounts directly from the editor.

`llms.txt` summarizes the product as: animated captions in 118 languages, silence and bad-take removal, hook titles, Magic Clips, translation, AI avatars, and publishing, with a public API. The site also hosts free tools (captions, hooks, hashtags, titles, scripts, subtitle converters), per-platform scheduler and "maker" landing pages, and use-case pages for agencies, churches, e-commerce and others.

## Key features

- **Captions.** Animated, word-timed captions in 118 languages (the page claims 99% accuracy; the subtitle page claims 98.8% on clear audio), dozens of styles, emoji and keyword highlighting, custom fonts, and SRT export or burn-in. Subtitle translation covers 38 languages.
- **Iris AI video editor.** For a talking-head video up to 3 minutes (MP4/MOV), Iris cuts pauses and retakes, opens on the hook, adds captions, zooms, B-roll from stock, motion graphics and titles, music and sound effects, in one of 43 editing styles or a template built from a pasted Reel or Short (4 credits on a paid plan). An edit costs 8 credits in the app, takes most often 11 to 20 minutes, and includes 20 chat messages for follow-up changes ("cut the intro", "swap a B-roll"). Iris keeps the user's own voice and footage and does not generate AI video.
- **Magic Clips.** Turns a long video or podcast (or YouTube link) into several captioned, speaker-reframed vertical clips with hooks.
- **Other editing tools.** AI silence remover, eye-contact correction, AI avatars (120+, per the feature page), link-to-video generation from a product page or article, background music, sound effects, and images/GIFs.
- **Publishing and analytics.** Scheduling to YouTube, TikTok, Instagram, X, Facebook and LinkedIn from the editor (some platforms are marked "coming soon" on landing pages), plus publishing stats via MCP.
- **Teams.** Shared workspace, shared templates and brand kits (logo, fonts, colors).
- **Pricing (per member, USD, from `llms.txt`).** Starter $19/month ($144/year), Pro $39/month ($276/year), Business + API $69/month ($492/year), Enterprise custom.

## Architecture and concepts

- **Projects and templates.** A video is a "project" created from an upload or URL with a language and a caption `templateName`; options such as AI zooms and B-roll can be toggled, and projects are exported separately from editing (rendering is a distinct step).
- **Iris as an agent.** Iris is described as an AI editing agent that watches the video and makes the whole edit in the chosen style, then handles incremental natural-language changes; each change saves a new version, and chat messages are limited per video.
- **Credits.** Most accounts use unified credits: 3 for a captioned video, plus 2 for AI B-roll, 1 for AI zooms, 2 for a hook title, 2 for bad-take removal, 2 for silence removal, 2 for audio cleanup, 3 for eye-contact correction; Magic Clips cost 8; an Iris edit via MCP costs 20 per started 3 minutes of video. Failed videos are refunded within about an hour and a half. Accounts not on unified credits pay one API credit per started minute plus Magic Clips credits.
- **Remote MCP server.** `https://api.submagic.co/mcp` (Streamable HTTP, OAuth with dynamic client registration; an API key also works as a Bearer token). Submagic sees only what the assistant asks it to do, never the conversation. MCP requests share REST API rate limits.

## Main APIs

**REST API** (`https://api.submagic.co/v1`, header `x-api-key`; docs at `docs.submagic.co`, built on Mintlify):

- `POST /v1/projects` creates a captioned project from a `videoUrl` with `title`, `language`, `templateName` (for example "Hormozi 2"), optional `webhookUrl`, `dictionary`, `magicZooms`, `magicBrolls` and `magicBrollsPercentage`.
- `GET /v1/languages` lists supported languages; the docs describe the language and template lookups as "lightweight" operations, with project retrieval, uploads and export as separate rate-limited operations (the capture does not show their exact paths).
- Capabilities listed by the docs: AI captions in 100+ languages, Magic Clips from YouTube, editing with Iris, video templates, webhooks, and the MCP server.
- Rate limits: 1000 requests/hour for lightweight operations, 500/hour for standard and upload operations, 50/hour for export operations.

**MCP tools** (from the MCP guide): `list_languages`, `list_templates`, `list_hook_title_templates`, `get_account`; creation tools `create_upload_link`, `wait_for_upload`, `create_project_from_url`, `create_magic_clips`, `wait_for_project`, `export_project`, `update_project`; Iris tools `list_iris_templates`, `start_iris_edit`, `ask_iris`, `wait_for_iris`; library tools `list_projects`, `get_project`, `get_transcript`, `list_user_media`, `create_user_media_from_url`; brand tools `get_brand_kit`, `list_presets`, `get_preset`, `update_preset`; publishing tools `publish_project`, `list_published_projects`, `get_publication`, `get_publishing_stats`, `get_profile_stats`. Setup:

```bash
claude mcp add --transport http submagic https://api.submagic.co/mcp
```

then run `/mcp` in Claude Code to sign in. Claude web/desktop uses a custom connector, ChatGPT uses a custom MCP server (messages must start with `@Submagic`), and Cursor and VS Code have one-click install links; `https://www.submagic.co/ai-setup.md` is a short setup page written for assistants to hand to a user.

## When to use

- You record talking-head, podcast, interview or product-demo footage and want finished vertical shorts (captions, cuts, B-roll, music) with minimal manual editing.
- You need to automate captioning or clipping from a backend or from an AI assistant: the REST API (Business + API plan) for pipelines and the MCP server for chat-driven workflows.
- Be aware of limits: Iris edits videos up to 3 minutes in the app and 6 minutes via MCP, MCP videos cap at 10 minutes when paid with unified credits, and the page notes Iris is not yet available in every country (AI Auto Edit is the fallback).
- If you mainly need to clip long videos with prompt-based moment detection and virality scoring, compare with [[opus.pro]].

## Ecosystem

- **Direct competitors and comparisons.** The site publishes alternatives and comparison pages; its AI editor page contrasts itself with CapCut (timeline editor) and Opus Clip (long-video clipping). The OpusClip MCP page in turn lists Submagic in its "best video MCP servers" table (per ../../raw/web/opus.pro.md).
- **Integrations.** "No Code integrations" page for automations and agents, plus the API, webhooks, and MCP clients (Claude, ChatGPT, Claude Code, Claude Desktop, Cursor, VS Code, Windsurf).
- **Community and support.** Discord community, email support, an affiliate program (30% lifetime recurring commission per `llms.txt`), reviews on Trustpilot, G2 and Google, and a content blog.
- **Documentation.** `docs.submagic.co` redirects to an introduction page covering AI captions, Magic Clips, Iris editing, templates, multi-language support, webhooks and the MCP server; `llms-full.txt` is offered at `https://www.submagic.co/llms-full.txt` but was not fetched in this capture.
