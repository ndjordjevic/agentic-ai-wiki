---
type: source
category: "Media, voice & content"
source_url: https://github.com/redotvideo/revideo
tags:
  - code-defined-video
  - typescript-video-engine
  - headless-rendering
  - generator-function-scenes
  - react-player
  - remotion-alternative
  - ffmpeg-export
related:
  - heygen-com-hyperframes
  - calesthio-OpenMontage
  - ManimCommunity-manim-voiceover
product: revideo
detail_level: standard
created: 2026-12-02
updated: 2026-12-02
---

Revideo is an MIT-licensed rendering engine for creating videos in code (about 4.3k stars, TypeScript, monorepo versioned 0.11.0). You describe a scene in TypeScript, using shapes, text, media, and animation, and Revideo renders it to a video file. It ships a headless render API for generating videos programmatically and a React player for previewing scenes in the browser. The repository has moved from `redotvideo/revideo` to `midrender/revideo`, and the README says Revideo is the engine behind Midrender. It matters for this wiki because the README states that "a scene is plain TypeScript, so Claude or Codex can produce one from a prompt", which puts it in the same code-defined, agent-friendly video family as [[heygen-com-hyperframes]] and the Remotion-based pipelines in [[calesthio-OpenMontage]].

_All claims below are sourced from ../../raw/github/redotvideo-revideo.md unless otherwise noted._

## What it does

Revideo lets you define a video as a TypeScript program and render it. A scene is a generator function passed to `makeScene2D`, and it animates by yielding (for example `yield* waitFor(0.5)`). The README says Revideo borrows concepts from Remotion and Rive but is "in its core, zero dep". Typical uses described in the README are programmatic video generation via `renderVideo()` or a rendering endpoint exposed through the CLI, and browser preview of the same project through a React `<Player/>` that accepts dynamic inputs, so one project drives both preview and final render.

The README's demo is a `<RubiksCube/>` component (54 stickers drawn in 3D, orthographically projected in a custom `draw()`) whose scramble is animated by interpolating a rotation about the turning layer's axis; it is a single self-contained component in `packages/template/src/rubiks-cube.tsx`.

## Installation

```bash
npm init @revideo@latest
```

Contributors clone the monorepo and run `npm install`, then `npx lerna run build`; the root package requires Node 22.12.0 or newer. `packages/template` is an example project for testing changes (`npm run template:dev`, or `npm run template:render` to render a video).

## Key features

- **Headless rendering.** `renderVideo()` renders a project to a file, or the CLI exposes a rendering endpoint. It runs anywhere Node and a headless browser run, including serverless platforms such as Google Cloud Run (the README links an example in `midrender/examples`).
- **Parallelized rendering.** A render can be split across workers to cut wall-clock time (README links PR 74).
- **Browser preview.** The React `<Player/>` renders scenes in the browser and accepts dynamic inputs.
- **Media and audio.** `<Video/>` and `<Audio/>` components with audio export and frame-accurate synchronization.
- **Anonymous telemetry.** Revideo counts rendered videos via PostHog; set `DISABLE_TELEMETRY=true` to turn it off (implementation in `packages/telemetry`).

## Architecture

Revideo is a lerna and nx monorepo with fixed versioning: every package shares the version in `lerna.json` (0.11.0). `CONTRIBUTING.md` describes the packages: `core` (running and rendering animations), `2d` (the default 2D motion-graphics renderer), `renderer` (headless renderer), `ffmpeg` (ffmpeg utilities and video export), `player` and `player-react` (browser players), `ui` (the editing interface), `cli`, `create` (project bootstrapping), `vite-plugin`, `telemetry`, `template`, `examples`, `docs`, and `e2e`.

A notable design point from the contributing guide: there is no true backend server. Everything that does not run in the browser is handled by Vite plugins in `vite-plugin/src/partials`. For example, `ffmpegExporter.ts` mediates between the browser, which sends video frames, and the `FFmpegExporterServer` from `packages/ffmpeg` over websockets. Other plugins read and write `.meta` files. The maintainers say they plan to move to a more classical backend server in the future.

## Example usage

```tsx
import {makeScene2D} from '@revideo/2d';
import {createRef, waitFor} from '@revideo/core';
import {RubiksCube} from './rubiks-cube';

export default makeScene2D('scramble', function* (view) {
  view.fill('#0d0d12');
  const cube = createRef<RubiksCube>();
  view.add(<RubiksCube ref={cube} size={620} />);
  yield* waitFor(0.5);
  yield* cube().scramble(18); // 18 animated quarter-turns
});
```

Render it from the command line with `renderVideo()` (documented at docs.re.video).

## Maintenance status

MIT license, about 4,258 stars and 226 forks, TypeScript, default branch `main`, last push 2026-07-15. The GitHub release list is empty; releases are published to npm by a `workflow_dispatch` workflow using `lerna publish` with OIDC trusted publishing, canary first and then full release. The inbox URL `redotvideo/revideo` redirects to `midrender/revideo`, and `.gitmodules` still points the bundled examples submodule at `redotvideo/examples`. Pull requests are checked by a `verify.yml` pipeline (lint, style, some tests) and need Conventional Commit messages. Documentation is at docs.re.video, with a Discord community and homepage at midrender.com/revideo.
