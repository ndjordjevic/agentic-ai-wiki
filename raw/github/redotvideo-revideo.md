# redotvideo/revideo

## Metadata
- Stars: 4258
- Primary language: TypeScript
- Default branch: main
- Latest release: none (no GitHub releases listed; `lerna.json` fixed version 0.11.0)
- License: MIT License
- Homepage: https://midrender.com/revideo
- Fetched: 2026-12-02
- Final URL: https://github.com/midrender/revideo (inbox URL `redotvideo/revideo` redirects here; `.gitmodules` still references `redotvideo/examples`)

## Description
Create Videos with Code

## README
<br/>
<p align="center">
  <a href="https://midrender.com/revideo">
    <img width="600" alt="Revideo" src="./logo.svg">
  </a>
</p>
<p align="center">
  <a href="https://www.npmjs.com/package/@revideo/core"><img src="https://img.shields.io/npm/v/@revideo/core?style=flat" alt="npm version"></a>
  <a href="https://github.com/midrender/revideo/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue?style=flat" alt="MIT license"></a>
  <a href="https://discord.com/invite/JDjbfp6q2G"><img src="https://img.shields.io/discord/1071029581009657896?style=flat&logo=discord&logoColor=fff&color=404eed" alt="discord"></a>
</p>
<br/>

# Revideo

Revideo is a rendering engine for creating videos in code. You describe a scene
in TypeScript — shapes, text, media, and animation — and Revideo renders it to a
video file. It ships a headless render API for generating videos
programmatically and a React player for previewing scenes in the browser.

A scene is plain TypeScript, so Claude or Codex can produce one from a prompt.

Revideo borrows concepts from Remotion and Rive, but is, in its core, zero dep.

It's the engine behind [Midrender](https://midrender.com).

<br/>

## Getting Started

Create a project:

```bash
npm init @revideo@latest
```

A scene is a generator function. The example below adds a `<RubiksCube/>`
component and animates a scramble:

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

The cube is a single self-contained component
([`rubiks-cube.tsx`](./packages/template/src/rubiks-cube.tsx)): 54 stickers in
3D, orthographically projected in a custom `draw()`, with each quarter-turn
animated by interpolating a rotation about the turning layer's axis.

![A Rubik's cube scrambling itself](./packages/template/scramble.gif)

Render it from the command line with
[`renderVideo()`](https://docs.re.video/renderer/renderVideo/).

<br/>

## Capabilities

- **Headless rendering** — render a project to a file with `renderVideo()`, or
  expose a rendering endpoint from your project with the
  [CLI](https://docs.re.video/render-endpoint). It runs anywhere Node and a
  headless browser run, including serverless platforms like Google Cloud Run
  ([example](https://github.com/midrender/examples/tree/main/google-cloud-run)).
- **Parallelized rendering** — split a render across workers to cut wall-clock
  time ([details](https://github.com/midrender/revideo/pull/74)).
- **Browser preview** — the React
  [`<Player/>`](https://docs.re.video/preview-with-player) renders scenes in the
  browser and accepts dynamic inputs, so the same project drives both preview
  and final render.
- **Media and audio** — `<Video/>` and `<Audio/>` components with audio export
  and frame-accurate synchronization.

See the [documentation](https://docs.re.video/) for the full API.

<br/>

## Telemetry

Revideo anonymously counts how many videos are rendered, via
[PostHog](https://github.com/PostHog/posthog). The implementation is in
[`packages/telemetry`](https://github.com/midrender/revideo/tree/main/packages/telemetry).
Disable it with an environment variable:

```bash
DISABLE_TELEMETRY=true
```

## License

MIT — see [LICENSE](./LICENSE).

## Links

[Documentation](https://docs.re.video/) · [Midrender](https://midrender.com) ·
[Discord](https://discord.com/invite/JDjbfp6q2G)

## Docs

### Repo activity (from `gh repo view`)
Forks: 226. Last push (`pushedAt`): 2026-07-15.

### CONTRIBUTING.md (excerpts)
- Contributions via issues or PRs; larger features should be discussed in an issue first; Discord for questions.
- Development setup: fork/clone, `npm install`. The `packages/template` folder contains an example Revideo project for testing changes: `npm run template:dev` (or `npm run template:render` to render a video).
- Monorepo managed with lerna; run `npx lerna run build` after changes (use `--skip-nx-cache` to be sure console logs are not ignored).
- Packages in `/packages`:
  - `2d`: The default renderer for 2D motion graphics
  - `cli`: The command line interface for Revideo
  - `core`: All logic related to running and rendering animations.
  - `create`: A package for bootstrapping new projects.
  - `e2e`: End-to-end tests.
  - `examples`: Animation examples used in documentation.
  - `ffmpeg`: Utilities for ffmpeg and, contains logic for exporting videos
  - `internal`: Internal helpers used for building the packages.
  - `player-react`: A React component for displaying Revideo projects in a browser.
  - `player`: A non-React Player the browser.
  - `renderer`: A headless renderer for Revideo projects
  - `telemetry`: Anonymous telemetry for understanding usage
  - `template`: A template project included for developer's convenience.
  - `ui`: The user interface used for editing.
  - `vite-plugin`: A plugin for Vite used for developing and bundling animations
- Role of `vite-plugin`: "Revideo doesn't have a true backend server and all of the functionality that does not run in the browser is handled through vite plugins." Plugins in `vite-plugin/src/partials` handle separate responsibilities; e.g. `ffmpegExporter.ts` manages communication between the browser (sending video frames) and `FFmpegExporterServer` from `packages/ffmpeg` over websockets; others read/write `.meta` files. The project "plan[s] on moving away from this setup to a more classical backend server in the future".
- CI/CD: GitHub Actions; PRs verified via `.github/workflows/verify.yml` (linting, code style, some tests); run `npx lerna run build`, `npx prettier --write .`, and use Conventional Commits.

### RELEASING.md (excerpt)
Packages are published by `.github/workflows/publish.yml` (`workflow_dispatch`, inputs `releaseType` = `release` | `canary`, and `version`). It runs `lerna publish` under fixed versioning — every package shares one version (`lerna.json`) — and authenticates to npm via OIDC trusted publishing. "Always canary first": a full release moves the `latest` tag and tags/commits git; canaries publish `X.Y.Z-alpha.<build>` to the `canary` dist-tag.

### package.json (excerpt)
Root package `revideo` (private), `engines.node >= 22.12.0`, npm workspaces `packages/*`; scripts for `core`, `2d`, `ui`, `template`, `examples`, `renderer`, `player`, `vite-plugin`, `docs`, `e2e` (dev/build/test), plus eslint/prettier.

### lerna.json
`"version": "0.11.0"`, `"useNx": true`, `"conventionalCommits": true`.

### packages/template/src listing
`example.tsx`, `global.css`, `project.ts`, `render.ts`, `revideo.d.ts`, `rubiks-cube.tsx`; plus `package.json`, `scramble.gif`, `tsconfig.json`, `vite.config.ts` in `packages/template/`.

## Top-level structure
- `.github/`, `.husky/` — CI and git hooks (boilerplate, skipped)
- `.gitmodules` — submodule `packages/create/examples` -> `https://github.com/redotvideo/examples`
- `CONTRIBUTING.md`, `RELEASING.md`, `SECURITY.md`, `CODE_OF_CONDUCT.md`, `LICENSE`, `README.md`
- `lerna.json`, `nx.json`, `package.json`, `package-lock.json` — monorepo tooling (lerna + nx, npm workspaces)
- `eslint.config.mjs`, `.prettierrc`, `commitlint.config.js`, `tsdoc.json`, `.nvmrc`, `.npmrc` — lint/format/commit config
- `logo.svg`
- `packages/` — `2d`, `cli`, `core`, `create`, `docs-redirect`, `docs` (Next.js docs site source), `e2e`, `examples`, `ffmpeg`, `player-react`, `player`, `renderer` (`client/`, `server/`, `renderer.html`), `telemetry`, `template`, `ui`, `vite-plugin`
- No `AGENTS.md` or `CLAUDE.md` at the top level.
