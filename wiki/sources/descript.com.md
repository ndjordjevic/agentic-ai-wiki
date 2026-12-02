---
type: source
category: "Media, voice & content"
source_url: https://www.descript.com/
tags:
  - text-based-video-editing
  - underlord-ai-co-editor
  - descript-mcp
  - transcription
  - screen-recording
  - ai-speech-voice-clone
  - media-minutes-ai-credits
  - video-editing-api
related:
  - focusee.imobie.com
  - elevenlabs.io
  - higgsfield.ai
product: descript
detail_level: standard
created: 2026-12-02
updated: 2026-12-02
---

Descript is a collaborative AI audio and video editor in which you edit media by editing its automatically generated transcript: delete a word and that moment is cut from the video, move a sentence and the footage moves with it. It bundles recording (screen, camera, and "Rooms" for remote 4K interviews), transcription, captions, clip generation, generative media, AI speech/voice cloning, and publishing, and layers an AI co-editor called Underlord on top. It matters for this wiki because Descript exposes the whole editor to agents: a hosted OAuth MCP server (connectors for Claude, ChatGPT, and Cursor), a REST API with a CLI and Zapier integration, so an assistant can import media, run Underlord edits, and publish a share link without anyone opening the app. It sits alongside [[focusee.imobie.com]] (auto-polished screen recordings), [[elevenlabs.io]] (voice and speech APIs), and [[higgsfield.ai]] (generative video) in the wiki's media-production cluster.

_All claims below are sourced from ../../raw/web/descript.com.md unless otherwise noted._

## What it does

Descript describes itself as an "AI video and audio editor that lets you edit by editing text." You record in Descript or drag in a recording (including a Zoom call), the AI transcribes it, and you cut, trim, and rearrange by changing the script; a timeline is available for fine control but "you can make a whole video without touching it." The landing page positions it for teams and creators: enterprise teams (Amazon, Canva, Salesforce are named), podcasters, marketing, sales, learning and development, customer success and support. Underlord is presented as an "all-in-one video agent" that can read the script, watch the video, make suggestions, and take feedback, handling jobs such as rough cuts, trailers, jump-cut zooms, and turning posts or recordings into videos ("vibe editing"). A free plan (no credit card) exists; the site cites 6 million+ creators and teams and a 4.6/5 G2 rating across 942 reviews.

## Key features

- **Text-based editing and transcription.** Automatic transcripts (25 languages on the pricing page; the llms.txt says 23+), speaker detection, multitrack transcription, and word-gap tools.
- **Underlord.** The AI co-editor performing rough cuts, filler-word and retake removal, Edit for Clarity, captions, clips, scenes, reframing, translation, and prompt-to-video creation.
- **AI audio and video tools.** Studio Sound (background-noise removal), Eye Contact, Green Screen, Automatic Multicam, Video Regenerate, Remove Filler Words, Remove Retakes, Regenerate Speech.
- **Generative media and speech.** Generate video, images, and audio with a choice of models; AI avatars; AI speech with voice clones and stock voices; translation and dubbing in 30+ languages (Business plan).
- **Recording.** Screen recorder and Rooms (4K remote recording with guests) for podcasts, tutorials, and demos.
- **Clips and publishing.** AI clip generation from long-form media, captions, share links, and export or publish integrations (the help index lists podcast hosts, YouTube, HubSpot, Wistia and others); transcripts export as text, Markdown, HTML, RTF, DOCX, or SRT.
- **Enterprise controls.** Brand Studio (templates, logos, guardrails), SOC 2 Type II, SAML SSO and SCIM, GDPR compliance, admin controls, and separate drives.

## Architecture and concepts

- **Drive, project, composition.** A Drive is the workspace (with its own billing, seats, and members); a project is a container for media, and a project can hold multiple compositions (for example a rough cut and a final version). API tokens and MCP connections are each scoped to a single Drive.
- **Script, scenes, layers, timeline.** The transcript ("script") drives editing; scenes and layers control visuals, with a timeline for fine-tuning.
- **Jobs.** Long-running operations (import, Underlord edit, publish) run as background jobs with an ID and status; job history is kept for 30 days.
- **Metering.** Imports consume media minutes and Underlord edits consume AI credits; running out returns an HTTP 402 error through the API. Plans differ in monthly media hours and AI credits (for example Hobbyist 10 hours and 400 credits, Creator 30 hours and 800 credits, Business 40 hours and 1,500 credits, Free 1 hour and 100 one-time credits); Enterprise is custom-sized.
- **Interfaces to the same engine.** MCP, the HTTPS API (with OpenAPI specs at `help.descript.com/developers/openapi.json` and `.yaml`), the CLI, and Zapier all call the same underlying capabilities.

## Main APIs

- **Descript MCP.** Server URL `https://api.descript.com/v2/mcp`, OAuth (no API token), scoped to the Drive you are signed into. Official connectors: Claude (Anthropic connector directory; use Chat mode, with network egress and code execution enabled), ChatGPT (app directory), and Cursor (MCP marketplace); any MCP client that supports remote URL + OAuth works via custom setup. The product page's capability table lists: import media (file URL or upload; YouTube links not supported), run any Underlord edit, publish to a share link with a download URL, export transcripts (TXT, Markdown, HTML, RTF, SRT), export a timeline (EDL, AAF, SESX, FCPXML, Premiere XML, DaVinci Resolve XML), read a project back, manage projects and compositions, and track or cancel jobs.
- **Descript API.** Automates imports (from a URL or local upload, with transcription), Underlord edits, project creation from a prompt, composition targeting, drive and project search, folder organization, publishing with signed URLs, transcript export (adds DOCX), and job tracking. Authentication is an API token tied to one Drive, created in App settings. A CLI handles polling and shows live progress; Zapier supplies a no-code path.
- **Limitations (stated in docs).** No rendered-file download without publishing to a web link; YouTube URLs are not valid import sources; single-Drive scope; rate limits per tool; job history for 30 days; Claude's directory connector omits generative image/video tools (custom MCP setup is needed for those).

## When to use

Use Descript when you need fast, transcript-driven editing of talking-head video, podcasts, webinars, demos, or tutorials, especially where non-editors on a team must make video and brand consistency matters (Brand Studio, Enterprise controls). Use its MCP, API, CLI, or Zapier route to let an agent or automation do the first 90% (the API page's tagline: "Automate 90% while you do other stuff") of imports, filler-word cleanup, Studio Sound, captions, and clip cutting, then open the project to finish by hand. It is a weaker fit for pure code-driven video rendering or workflows that need to download finished media without publishing, and agent use consumes metered media minutes and AI credits.

## Ecosystem

- **Integrations.** Claude, ChatGPT, Cursor, Zapier (and the help center documents calling the API from Zapier or n8n), Raycast, Zoom and Google Drive imports, podcast-host and video-platform publish targets. Claude Motion animations can be sent to Descript for editing.
- **Competitors the site compares itself to** include Camtasia, Canva, CapCut, Google Vids, HeyGen, Kapwing, Loom, OpusClip, Riverside, Synthesia, and VEED.
- **Community.** Descript API Discord, a broader community Discord, weekly API office hours, and a changelog.
- **Related wiki pages.** [[focusee.imobie.com]] (AI screen recorder with auto-zoom and filler-word removal), [[elevenlabs.io]] (text-to-speech and voice cloning APIs), [[higgsfield.ai]] (multi-model generative video platform with MCP).

## Documentation

Public docs live at `help.descript.com`, a help center whose `llms.txt` lists 430+ articles as markdown across getting started, the editor tour, script editing, visuals/scenes, timeline, generative media, effects and transitions, AI speech, templates and layouts, repurposing (clips, translation, dubbing), export and publishing, projects, account and billing, and the API and MCP guides. The `descript.com/llms.txt` summarizes products, MCP/API entry points, AI features, use cases, team pages, comparison pages, and company pages.
