---
type: source
category: "Design & UI generation"
source_url: https://github.com/shikijs/shiki-magic-move
tags:
  - animated-code-blocks
  - shiki-syntax-highlighting
  - token-diff-animation
  - vue-react-solid-svelte
  - slidev-integration
  - package-rename
  - deprecated-alias
related:
  - animotionjs-animotion
product: shiki-magic-move
detail_level: standard
created: 2026-12-02
updated: 2026-12-02
---

shiki-magic-move is Anthony Fu's low-level library for smoothly animating code blocks, using Shiki as the syntax highlighter (MIT, about 1.5k stars, TypeScript, v1.4.0). When the `code` input changes, the component animates matching tokens to their new positions, and the README recommends pairing it with a high-level integration such as Slidev. The important caveat for readers is that this repository is now a deprecated alias: the README says the project has been renamed to `@shikijs/magic-move`, that this package is a thin re-export, and that all future work happens in the `shikijs/shiki` monorepo. It matters for this wiki mainly as a dependency of code-presentation tooling such as [[animotionjs-animotion]], which already imports `@shikijs/magic-move` directly.

_All claims below are sourced from ../../raw/github/shikijs-shiki-magic-move.md unless otherwise noted._

## What it does

Shiki Magic Move animates code blocks. It is described as a low-level library that you "usually want to use ... with a high-level integration like Slidev". The core is a framework-agnostic core and renderer, and there are wrappers for Vue, React, Solid, and Svelte. Each wrapper provides three components: `ShikiMagicMove` (the main wrapper, which needs a Shiki highlighter instance plus the package's stylesheet), `ShikiMagicMovePrecompiled` (animates already-compiled tokens, with no Shiki dependency), and `ShikiMagicMoveRenderer` (the low-level renderer). Options shown in the README include `duration`, `stagger`, and `lineNumbers`. For the algorithmic background, the README points to Anthony Fu's post "The Magic In Shiki Magic Move".

## Installation

```bash
npm i @shikijs/magic-move shiki
```

The README's migration notice for existing users:

```bash
npm uninstall shiki-magic-move
npm install @shikijs/magic-move
```

Then change import paths such as `shiki-magic-move/vue` to `@shikijs/magic-move/vue`. The notice states the API surface is identical. The package declares Node 20 or newer, and `shiki`, `vue`, `react`, `solid-js`, and `svelte` as peer dependencies (Shiki ^4, Svelte 5).

## Key features

- **Animation on code change.** Updating the `code` prop animates the diff between the two token sets.
- **Four framework wrappers** (Vue, React, Solid, Svelte) over one framework-agnostic core and renderer (`web-component.ts` also exists in `src/`).
- **Precompiled mode.** `ShikiMagicMovePrecompiled` plays serialized token steps without loading Shiki in the browser; the README shows generating them with `codeToKeyedTokens` and `createMagicMoveMachine` from the `/core` entry, optionally at build time or on the server.
- **Slidev integration.** The README names Slidev as the usual high-level consumer.

## Architecture

In this repo, the `src/` files are shims: `core.ts` re-exports `@shikijs/magic-move/core`, `types.ts` re-exports `@shikijs/magic-move/types`, and the bare `index.ts` entry throws an error telling users that the package was renamed and to install `@shikijs/magic-move` (`/vue` for Vue, `/core` for core logic, and so on). The README says that starting with `v4.2.0` this package is a thin re-export, yet the repository's `package.json` is at version 1.4.0 with the description "Deprecated alias of `@shikijs/magic-move`". The raw capture does not reconcile the two version numbers, so treat them with caution. The repo also has a `playground/` Vite demo (hosted on Netlify) and a `test/diff.test.ts`. Build tooling is unbuild with pnpm and vitest; contributing guidance defers to `antfu/contribute`.

## Example usage

Vue, from the README:

```vue
<script setup>
import { ShikiMagicMove } from '@shikijs/magic-move/vue'
import { createHighlighter } from 'shiki'
import { ref } from 'vue'
import '@shikijs/magic-move/style.css'

const highlighter = await createHighlighter({ themes: ['nord'], langs: ['javascript', 'typescript'] })
const code = ref(`const hello = 'world'`)
function animate() { code.value = `let hi = 'hello'` }
</script>

<template>
  <ShikiMagicMove lang="ts" theme="nord" :highlighter="highlighter" :code="code"
    :options="{ duration: 800, stagger: 0.3, lineNumbers: true }" />
  <button @click="animate">Animate</button>
</template>
```

React, Solid, and Svelte examples follow the same shape with their own imports.

## Maintenance status

MIT license, copyright Anthony Fu 2023 to present, about 1,508 stars and 43 forks, default branch `main`, latest release v1.4.0 (2026-06-03), last push 2026-06-03. Development has moved to the `shikijs/shiki` monorepo (`packages/magic-move`), documented at shiki.style/packages/magic-move. New projects should depend on `@shikijs/magic-move` instead of this alias, and the online demo remains at shiki-magic-move.netlify.app.
