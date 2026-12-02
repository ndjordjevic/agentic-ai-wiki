---
type: source
category: "Media, voice & content"
source_url: https://github.com/canvas-commons
tags:
  - motion-canvas-fork
  - programmatic-animation
  - typescript-generators
  - vector-animation
  - voice-over-sync
  - github-organization
  - ffmpeg-export
  - monorepo
related:
  - LaplacianAI-manimvox
  - cymcymcymcym-notes-to-video
product: canvas-commons
detail_level: standard
created: 2026-12-02
updated: 2026-12-02
---

The `canvas-commons` GitHub organization is home to Canvas Commons, a community-driven fork of the TypeScript animation tool Motion Canvas, plus a handful of ecosystem repos around it. The main repo (`canvas-commons/canvas-commons`, about 307 stars, MIT) combines a TypeScript library that uses generators to program animations with an editor that previews them in real time, aimed at "informative vector animations" synchronized with voice-overs. It matters for this wiki mostly as the code-first, non-Python alternative to Manim-based explainer-video pipelines such as [[LaplacianAI-manimvox]] and [[cymcymcymcym-notes-to-video]]; the org also lists an Agent Skills repo, though that repo was empty when fetched.

_All claims below are sourced from ../../raw/web/github.com-canvas-commons.md unless otherwise noted._

## What it does

The org describes itself as "Community-based fork of Motion Canvas", with the homepage `canvascommons.io` and a Discord chat. Its profile README explains why it forked: Motion Canvas "hasn't had updates in a while", current maintainers lack push and release permissions, some features and bug fixes are missing, and "Motion Canvas is aarthificial's vision, and ours might be different than that."

The main repo's README defines Canvas Commons as two things: a TypeScript library that uses generators to program animations, and an editor providing a real-time preview of those animations. It calls it "a specialized tool designed to create informative vector animations and synchronize them with voice-overs", and says the editor lets you edit certain aspects that would otherwise be tedious in code.

## Key features

- **Generator-based animation in TypeScript**, with an editor for live preview and some visual editing.
- **Voice-over synchronization** is named as a design goal in the main README.
- **Active fork.** The main repo shows 1,030 forks and was updated on 2026-12-02, although the org was created on 2025-07-20 and lists no GitHub release.
- **Ecosystem repos** for highlighting and export: `motion-canvas-shiki` (a Shiki highlighter), `motion-canvas-tree-sitter` (a tree-sitter highlighter), `motion-canvas-mediabunny-exporter`, and `backports` ("Backports of Canvas Commons features to Motion Canvas, as a component library").
- **AI contribution policy.** The `.github` repo contains an `AI_POLICY.md` alongside the profile README; the raw capture records only that the file exists, not its contents.

## Architecture and concepts

The main repo is a pnpm monorepo, built on Vite, requiring Node 20.19 or newer. Its packages are `2d` (the default 2D motion-graphics renderer), `core` (running and rendering animations), `create` (project bootstrapping), `docs`, `e2e`, `editor` (the editing UI), `examples`, `ffmpeg` (a Vite plugin and exporter for FFmpeg-driven video rendering), `player` (a custom element that displays animations in a browser), `template`, and `vite-plugin`. The npm scope is `@canvas-commons/*` (for example `@canvas-commons/core`). The README also documents linking local monorepo packages into a project with `file:` dependencies for testing forks.

## Main APIs

The raw capture does not include API documentation; it only shows the package layout above and points to the quickstart at `canvascommons.io/docs/quickstart`. Programmatic entry points are the `@canvas-commons/core` and `2d` packages, the Vite plugin (`@canvas-commons/vite-plugin`, used as `canvasCommons()` in `vite.config.ts`), and the `player` custom element for embedding.

## When to use

Consider it when you want programmatic, code-defined 2D vector animations in the JavaScript/TypeScript toolchain, with a visual editor, and you would otherwise use or already use Motion Canvas. For agent-driven explainer videos, this wiki's Manim-based sources use Python; the raw capture does not show any agent integration for Canvas Commons yet, apart from a `skills` repo ("Agent Skills for Canvas Commons") that was empty when queried. Treat the project as early and small: most org repos have zero stars and sparse descriptions.

## Ecosystem

Twelve public repos as of 2026-12-02 (14 followers): `canvas-commons` (main, 307 stars, TypeScript), `canvas-commons.github.io`, `motion-canvas.github.io` (a fork of the Motion Canvas website), `github-webhook-filter` (a Deno webhook filter forked from `shiftinv`), `backports`, `.github`, `motion-canvas-tree-sitter`, `motion-canvas-shiki`, `motion-canvas-mediabunny-exporter`, `skills`, `examples` (3 stars), and `awesome-canvas-commons` (1 star). The org profile lists `canvas-commons`, `awesome-canvas-commons`, and `examples` as its important repos. The main repo is a fork of `motion-canvas/motion-canvas`. The slug `github.com-canvas-commons` is used because a bare GitHub org URL would otherwise map to the ambiguous slug `github.com`.
