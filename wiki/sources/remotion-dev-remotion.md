---
type: source
category: "Media, voice & content"
source_url: https://github.com/remotion-dev/remotion
tags:
  - programmatic-video
  - react-video-rendering
  - remotion-agent-skills
  - coding-agent-plugins
  - remotion-lambda
  - remotion-mcp-server
  - video-automation
  - source-available-license
related:
  - heygen-com-hyperframes
  - calesthio-OpenMontage
  - code-hike-codehike
  - ManimCommunity-manim
product: remotion
detail_level: standard
created: 2026-12-02
updated: 2026-12-02
---

Remotion is a TypeScript monorepo (about 77.3k stars, latest release v4.0.548) for making videos with React: a video is a function of a frame number, and you render whatever you want onto a blank canvas for each frame. It has been around since before coding agents were common, but the repo now positions itself as "Make videos agentically": it ships 14 official Agent Skills, plugins for Claude Code, Codex, Cursor, GitHub Copilot, and Kimi Code, and an MCP server, so an agent can scaffold, preview, and render a video project. It matters to this wiki as the best-documented code-first video engine for agent pipelines (it is one of the render runtimes in [[calesthio-OpenMontage]], and [[heygen-com-hyperframes]] positions itself as an alternative to it), and as a clear example of a vendor shipping agent-facing skills, plugins, and Markdown docs alongside its library.

_All claims below are sourced from ../../raw/github/remotion-dev-remotion.md unless otherwise noted._

## What it does

The README frames Remotion around three modes: make videos agentically (turn an idea into a video using your agent), interactively (edit and animate like in a regular video editor, via Remotion Studio), and programmatically (leverage web technology and own your video as code). Its "Video Automation" use cases are design systems (a library of animated assets for an organization), batch rendering ("millions of videos on your own infrastructure"), and applications (a simple tool or a full video editor).

The core idea doc explains the model: Remotion hands you a frame number and a blank canvas, and a React component renders the frame. A video has four properties, `width`, `height`, `durationInFrames`, and `fps`, readable through the `useVideoConfig()` hook. The built-in components cover text, images, video, audio, and shapes, and the README points to dedicated docs for effects, transitions, sound effects, captions, fonts, and color correction. The docs are described as extensive, "over 1,200 pages", and are available to agents as Markdown: append `.md` to a docs URL, or send an `Accept: text/markdown` header.

Rendering options listed in the README are Node.js APIs (SSR), Lambda, Vercel, and client-side rendering. For building apps, it lists a Player component, an Editor Starter, Mediabunny, and an SDK marked as "coming soon".

## Installation

Humans, with Node.js installed:

```console
npx create-video@latest
```

Agentic workflow from the agents docs:

```bash
npx create-video@latest --yes --blank my-video
cd my-video
npx remotion skills add
npm run dev        # starts Remotion Studio; keep it running
# in a second terminal:
claude             # or: codex / kimi / opencode
```

Skills can also be installed outside a Remotion project with `npx skills add remotion-dev/skills` or `gh skill install remotion-dev/skills`; `npx create-video@latest --skills` installs all skills without a prompt. To connect the MCP server manually: `claude mcp add --transport http remotion https://remotion.dev/mcp` (or `codex mcp add remotion --url https://remotion.dev/mcp`).

## Key features

- **Agent Skills (14).** `packages/skills/skills` holds `remotion-best-practices` (umbrella), `remotion-create`, `remotion-markup`, `remotion-studio`, `remotion-render` (also exports an editable OpenTimelineIO timeline), `remotion-maps` (Mapbox, MapLibre, MapTiler, GeoJSON, CesiumJS), `remotion-elements`, `remotion-captions`, `remotion-saas`, `remotion-interactivity`, `remotion-docs`, `remotion-license`, `remotion-upgrade`, and `remotion-multimedia` (Mediabunny). The skills README says they work with Claude Code, Codex, Cursor, Kimi Code, and OpenCode.
- **Agent plugins.** The docs list plugins for Claude Code, Codex (in the ChatGPT desktop app), Cursor (Cursor Marketplace), GitHub Copilot CLI, and Kimi Code. The Claude Code plugin repo is generated from `packages/claude-code-plugin` and `packages/skills` in this monorepo, and changes made there are overwritten by the release pipeline.
- **MCP server.** The server at `https://remotion.dev/mcp` lets an agent read skills (including over the MCP skills mechanism), open Stripe Checkout for a license, and manage project members. Skills are public; account tools use the user's Remotion account and OAuth.
- **Remotion Studio.** A dev UI for previewing compositions, with docs for making Remotion code editable in Studio.
- **Distributed and serverless rendering.** Lambda packages for several languages (`lambda`, `lambda-go`, `lambda-php`, `lambda-python`, `lambda-ruby`), Cloud Run, plus Vercel Sandbox and client-side rendering.
- **Templates and elements.** About 20 `template-*` packages (blank, TikTok, audiogram, prompt-to-video, prompt-to-motion-graphics, Next.js, Three, Skia, code-hike, and others) and reusable Elements, Effects, and Transitions libraries.

## Architecture

The repo is a Bun and Turborepo monorepo (`bun install`, `bunx turbo run make`, `bunx turbo run lint test`), with a Go workspace file for the Lambda Go package. `packages/` is large: `core` (the `remotion` package), `renderer`, `bundler`, `studio` with `studio-server` and `studio-shared`, `player`, `cli`, `create-video`, `lambda` and `cloudrun`, `captions`, `media-parser` and `media-utils`, `skia`, `three`, `lottie`, `rive`, `gsap`, `transitions`, `effects`, `shapes`, plus Whisper integrations (`install-whisper-cpp`, `openai-whisper`, `whisper-web`, `whisper-webgpu`), per-platform `compositor-*` binaries, `docs` (a Docusaurus site), and `skills` / `claude-code-plugin` / `kimi-code-plugin` / `agent-plugin`.

The repo itself is set up for agents. It has an `AGENTS.md` (use `bunx`, keep logic in one function unless reusable, prefer nullable over optional internal parameters, use the `$pr` skill for pull requests, and testbed commands such as `cd packages/example && bun run dev`) and per-agent directories `.claude/`, `.codex/`, `.pi/`, `.agents/`, and `.zed/`. A `DESIGN.md` records the brand design language (accent `#0B84F3`, light and dark homepage palettes, button and icon conventions).

## Example usage

From the agents docs, with Studio running, launch an agent in the project and prompt it:

```
/remotion-best-practices Make a 10-second title animation for a coffee shop called Morning Press. Use a cream background and dark green text. Slide the title up into view and hold it on screen.
```

The plugin README gives other prompts, such as `/remotion-create Make me a promo video for a record store` and `/remotion-create Please add captions to my video: ~/Downloads/IMG_0001.mov`. For repo development, `bunx remotion render <comp-id> --output ../../out/video.mp4` renders a composition and `bunx remotion still <comp-id> --output ../../out/still.png` renders a still, run from `packages/example`.

## Maintenance status

The repo is very active: its last push is dated 2026-12-02, and the latest release is v4.0.548 (2026-11-30). It has about 77,269 stars and 6,683 forks, and TypeScript is the primary language. Support is "best-we-can-do" via GitHub Issues and Discord.

The license is not an OSI open-source license. GitHub reports it as "Other"; `LICENSE.md` describes a two-tier system. The Free License covers individuals, for-profit organizations with up to 3 employees, non-profits, and anyone evaluating Remotion without commercial use, and a Company License is required for for-profit organizations of a certain size. The Free License forbids copying or modifying Remotion to sell, rent, license, or sublicense a derivative of Remotion. The license file also notes that the license "will slightly change" in Remotion 5.0. The README says plainly that Remotion "has a special license and requires obtaining a company license in some cases".
