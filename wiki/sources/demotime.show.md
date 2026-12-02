---
type: source
category: "Media, voice & content"
source_url: https://demotime.show/
tags:
  - live-coding-demos
  - vscode-extension
  - scripted-demo-acts
  - markdown-slides
  - video-export
  - agent-skills
  - mcp-server
  - copilot-mock-server
related:
  - code-hike-codehike
product: demotime
detail_level: standard
created: 2026-12-02
updated: 2026-12-02
---

Demo Time is a free, open-source VS Code extension by Elio Struyf for scripting and presenting live coding demos: every step (typing, opening files, highlighting, terminal commands, slides) is written ahead of time in a JSON or YAML "act" file and then triggered with a single keypress or clicker press. It also renders Markdown slides inside the editor, records edits into scripts, and exports a whole play as an MP4 or GIF. It matters for this wiki because it is a concrete example of a developer tool that has been made agent-ready: it ships `SKILL.md` Agent Skills for planning talks, writing slides, theming, and scripting demos, a Claude Code plugin marketplace, an MCP server, and a mock server that scripts deterministic GitHub Copilot responses for demos.

_All claims below are sourced from ../../raw/web/demotime.show.md unless otherwise noted._

## What it does

Demo Time targets conference speakers, workshop leaders, and technical trainers who want to avoid typos, forgotten commands, and context switches between PowerPoint, terminal, and editor. The landing page contrasts "Before Demo Time" (typos, "let me just fix this real quick" moments) with scripted, tested, one-key navigation, and lists support for VS Code, Cursor, and Windsurf (the Getting started page adds GitHub Codespaces and other VS Code derivatives). Site-quoted figures at capture time: 29k+ downloads, 225+ GitHub stars (the docs header showed 250), 50+ conference talks, and a 5-star Marketplace rating.

A speaker can also share the act file (JSON or YAML) so attendees can replay the demo at their own pace, and the same script can be reused across events, workshops, and recordings.

## Key features

- **Scripted actions.** Action groups cover files, text, patches (insert code from a snapshot plus a patch file), previews (Markdown, images, QR codes), settings and themes, terminal, time (waits, waiting for user input), VS Code commands, snippets, external apps, GitHub Copilot, interactions (clipboard, typing, key presses), OS/desktop, Demo Time itself, and EngageTime sessions.
- **Slides in the editor.** Markdown slides with front matter, a set of layouts (default, intro, section, center, quote, video, image variants, two columns, animated SVG, custom, plus header and footer support), built-in themes (Default, Minimal, Monomi, Unnamed, Quantum, Frost, Pixels, Custom) and a visual Theme Builder, code blocks with line highlights and animated code changes, Mermaid diagrams, transitions, animations, PowerPoint image import, and PDF export. Slides are opened from a scene with the `openSlide` action. Keynote, a PowerPoint Office add-in, and Slidev are supported as integrations.
- **Recording and export.** The recorder turns edits (create, open, type, save) into an act with scenes and moves; `Demo Time: Export play as video` runs the play unattended in a second VS Code window and produces `<name>.mp4`, `.gif`, `.srt` captions, a chapters list, and an events log, in 16:9, 1:1, or 9:16.
- **Presenting aids.** Presenter view, speaker notes, clock and timer, auto-proceed and looped playback, a Remote Control PWA, redaction mode (masks API keys, tokens, passwords, and emails), preflight check (validates all moves without running them), scene checkpoints (snapshot workspace files per scene), a URI handler to trigger a demo from a link, and an overview dashboard.
- **Pro feature.** Presentation Analytics, unlocked by sponsoring the author on GitHub Sponsors at the €10/month tier or higher; all core features stay free.

## Architecture and concepts

- **Theatrical hierarchy.** A **Play** is the whole project (the `.demo` folder); an **Act** is one demo file (`*.yml` or `*.json`) on a topic; a **Scene** groups moves into a logical section; a **Move** is a single action (open a file, type text, highlight lines, switch tools). Moves in a scene run in order each time the scene is triggered.
- **Config as data.** Act files are validated by a published JSON schema (plus a slide front matter schema), and the docs recommend numbered, descriptive act names (`01-setup.yaml`).
- **Typical session.** Initialize the extension from the Demo Time view (sample or empty act), script moves, mix code walkthroughs with slides, test the flow, then present in presentation mode with arrow keys or a clicker.
- **Agent surface.** The reference files inside the AI skills are generated from the docs and JSON schemas on each release, so skills match the installed version. Skills are loaded automatically by GitHub Copilot in VS Code, or installed with the "Install or update AI skills" command for Copilot, Claude Code, and other agents (project or user scope).

## Main APIs

- **Act file format** (JSON/YAML): actions such as `open`, `create`, `applyPatch`, `save`, `openSlide`, `setPresentationView`, and timing fields like `autoAdvanceAfter`; documented per action group and in the JSON schema reference.
- **Commands and settings:** the References section lists the editor commands, extension settings, and a programmatic API for controlling the extension.
- **AI skills:** `demotime-talk-plan` (interviews you and writes `.demo/talk-plan.md`), `demotime-slides` (creates slides in `.demo/slides/` and adds `openSlide` scenes), `demotime-slide-theme` (custom themes and layouts from brand input), and `demotime-code-demo` (scripts a reset-able live demo with placeholders instead of line numbers and validates against the schema).
- **Claude Code plugin:** `/plugin marketplace add estruyf/vscode-demo-time` then install `presentation-skills@demotime`.
- **MCP server:** `npx -y @demotime/mcp` (or a `.vscode/mcp.json` stdio entry) lets assistants search the docs in natural language and trigger Demo Time actions such as opening files and running steps.
- **Copilot Mock Server:** `npx copilot-mock-server` runs a local proxy on `http://localhost:3000` that intercepts Copilot Chat requests and streams scripted answers from `cms.mock.json` rules (keyword match, `delayMs`, multi-step responses with tool calls).

## When to use

- You give talks or workshops with live coding and want repeatable, typo-proof demos that stay inside the editor.
- You want an AI assistant to plan a talk, write slides and themes, and script the demos, using the shipped skills.
- You need deterministic Copilot or agent output on stage, using the mock server.
- You want unattended recordings (MP4, GIF, captions, chapters) of a scripted demo instead of screen-recording yourself.
- Weigh against: it is tied to VS Code and VS Code-based editors, and the adoption figures are the site's own.

## Ecosystem

- **Related wiki page:** [[code-hike-codehike]] covers a different, React/MDX approach to presenting code walkthroughs.
- **Distribution:** the Visual Studio Marketplace extension `eliostruyf.vscode-demo-time`, a `demotime-skills.zip` release asset, and `@demotime/mcp` on npm; the docs header links the project's GitHub repository (not captured as a companion because neither the landing page nor `llms.txt` links it).
- **Community:** a Snippet Gallery of community snippets, Showcases from conferences, example projects, a Discord server, release notes (v1.7.0 through v2.5.0 listed), and sponsor-supported development (a CodeRabbit premium sponsor is shown).
- **Companion tools:** Remote Control at `remote.demotime.show`, and EngageTime, whose sessions can be controlled from dedicated EngageTime actions.
