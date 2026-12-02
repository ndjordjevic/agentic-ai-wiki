---
type: source
category: "Media, voice & content"
source_url: https://github.com/animotionjs/animotion
tags:
  - svelte-presentations
  - reveal-js
  - code-animation
  - tailwind-css
  - slides-as-code
  - tween-motion
  - sveltekit-library
related:
  - shikijs-shiki-magic-move
product: animotion
detail_level: standard
created: 2026-12-02
updated: 2026-12-02
---

Animotion is a presentation framework for creating slides and visualizing ideas with code, built on Svelte, Reveal.js, and Tailwind CSS (MIT, about 1.76k stars, Svelte, `@animotion/core` v1.5.3 released 2026-07-23). Slides are Svelte components, transitions between steps are async functions that mutate the DOM, tween values, or update an animated code block and new projects are scaffolded with `npm create @animotion@latest`. It matters for this wiki as a code-first slide and explainer tool: because a deck is plain Svelte source, it is something a coding agent can read and edit, and its animated `Code` component is built on Shiki Magic Move, which is covered in [[shikijs-shiki-magic-move]].

_All claims below are sourced from ../../raw/github/animotionjs-animotion.md unless otherwise noted._

## What it does

The README describes Animotion as "a presentational framework for creating beautiful slides and visualizing ideas with code" using Svelte, Reveal.js, and Tailwind CSS. The author also keeps an examples repository (`animotionjs/examples`, runnable in the browser through SvelteLab) showing how he uses Animotion to visualize ideas with code. Documentation lives at animotion.pages.dev, with the docs site and the scaffolding CLI in separate repositories (`animotionjs/docs` and `animotionjs/cli`).

## Installation

```bash
npm create @animotion@latest
```

On Windows, if the CLI does not work: `npx @animotion/create`. To work on the library itself, `CONTRIBUTING.md` says to clone the repo, run `pnpm i`, `pnpm dev` (Vite dev server at http://localhost:5173/), and `pnpm build` to build the package.

## Key features

- **Slide components.** `src/lib/components/index.ts` exports `Presentation`, `Slides`, `Slide`, `Transition`, `Action`, `Code`, `Embed`, `Notes`, and `Recorder`, plus the helpers `defineProps` and `getPresentation`.
- **Animated code blocks.** `Code` takes `code` or a list of `codes`, a Shiki `lang` and `theme` (default `poimandres`), and `options` combining Magic Move render and diff options; `autoIndent` defaults to true. Calling `code.update` with a template string animates the block to the new code.
- **Tweened motion.** The demo page uses `tween` from `@animotion/motion` to animate values such as a circle's position and fill alongside code changes.
- **Reveal.js behavior.** `Presentation` takes Reveal-style options (for example `history`, `transition: 'slide'`, `controls`, `progress`).
- **Tailwind styling** and bundled fonts (Atkinson Hyperlegible and Monaspace Neon) via `@fontsource`.

## Architecture

The repo is a SvelteKit library package published as `@animotion/core` through `svelte-package` and `publint`, with exports for the library (`svelte` condition) and `./theme` (a CSS theme file). Runtime dependencies are `@animotion/motion`, `reveal.js` 6.0.1, `shiki`, `@shikijs/magic-move`, and Tailwind CSS 4.3.3 with its Vite plugin. The development stack is Svelte 5.56.6, SvelteKit 2, Vite 8, and Vitest with Playwright browser tests. The source tree has `src/lib` (components and styles), `src/routes` (a demo page plus a `file-based` route), and `src/slides` (numbered folders `100` through `400`).

## Example usage

The demo page composes a presentation from slides, transitions, an animated code block, and a tweened value:

```svelte
<Presentation options={{ history: true, transition: 'slide', controls: true, progress: true }}>
  <Slide class="h-full place-content-center place-items-center">
    <p class="text-4xl font-bold drop-shadow-sm">🪄 Use arrow keys to navigate</p>
  </Slide>
  <Slide>
    <Transition do={async () => { await code.update`...`; await circle.to({ x: 0, fill: '#00ffff' }); }}>
      <Code bind:this={code} lang="ts" theme="poimandres" code={``}
        options={{ duration: 600, stagger: 0.3, containerStyle: false }} />
    </Transition>
  </Slide>
</Presentation>
```

## Maintenance status

MIT license, about 1,760 stars and 47 forks, default branch `main`, latest release `@animotion/core@1.5.3` (2026-07-23), last push 2026-07-23, so it is actively maintained. The repo has a code of conduct, a funding file, and contributing guidelines, plus a Vitest component test for the `Code` component. Homepage and docs are at animotion.pages.dev.
