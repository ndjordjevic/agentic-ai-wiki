# animotionjs/animotion

## Metadata
- Stars: 1760
- Primary language: Svelte
- Default branch: main
- Latest release: @animotion/core@1.5.3 (2026-07-23)
- License: MIT License
- Homepage: https://animotion.pages.dev
- Fetched: 2026-12-02
- Final URL: https://github.com/animotionjs/animotion

## Description
🪄 Create beautiful presentations with Svelte

## README
<br>
<div align="center">
  <img width="400" src="static/logo.png" alt="Animotion logo" />
</div>
<br>

https://github.com/animotionjs/animotion/assets/38083522/da098a66-d2bb-4109-bc56-510894196d96

## Animotion

Animotion is a presentational framework for creating beautiful slides and visualizing ideas with code using [Svelte](https://svelte.dev/), [Reveal.js](https://revealjs.com/) and [Tailwind CSS](https://tailwindcss.com/).

## Setup

The quickest way to get started with Animotion:

```
npm create @animotion@latest
```

## Windows

If the Animotion CLI doesn't work on Windows try:

```
npx @animotion/create
```

## Docs

To learn how to use Animotion read the [Animotion documentation](https://animotion.pages.dev).

## Examples

You can look at the [examples repository](https://github.com/animotionjs/examples) if you want to understand how I use Animotion to visualize ideas with code. You can try the examples in the browser thanks to [SvelteLab](https://www.sveltelab.dev/).

## Contributing

If you want to contribute to the project you can read the [contributing guide](https://github.com/animotionjs/animotion/blob/main/CONTRIBUTING.md).

## Docs

### Repo activity (from `gh repo view`)
Forks: 47. Last push (`pushedAt`): 2026-07-23.

### CONTRIBUTING.md (excerpt)
- "This repository contains the core Animotion library." Related repositories: Documentation (`animotionjs/docs`) and CLI (`animotionjs/cli`, project scaffolding tool).
- Setup: `git clone`, `pnpm i`, `pnpm dev` (Vite dev server at http://localhost:5173/), `pnpm build` (builds the package).

### package.json (excerpt)
```json
{
  "name": "@animotion/core",
  "version": "1.5.3",
  "description": "Core components for Animotion",
  "keywords": ["svelte", "sveltekit", "animation", "library"],
  "license": "MIT",
  "scripts": { "dev": "vite dev", "build": "vite build && npm run prepack", "prepack": "svelte-kit sync && svelte-package && publint", "test": "vitest", ... },
  "exports": { ".": { "types": "./dist/index.d.ts", "svelte": "./dist/index.js" }, "./theme": "./dist/styles/theme.css" },
  "devDependencies": { "svelte": "5.56.6", "@sveltejs/kit": "^2.70.0", "vite": "^8.1.5", "vitest": "^4.1.10", "playwright": "^1.61.1", ... },
  "dependencies": { "@animotion/motion": "^2.0.3", "reveal.js": "6.0.1", "shiki": "^4.3.1", "@shikijs/magic-move": "^4.3.1", "tailwindcss": "4.3.3", "@tailwindcss/vite": "4.3.3", "@fontsource/atkinson-hyperlegible": ..., "@fontsource/monaspace-neon": ... }
}
```

### src/lib/index.ts and src/lib/components/index.ts
`src/lib/index.ts` exports `defineProps`, `getPresentation`, and everything from `components/index.js`. `components/index.ts` exports: `Action`, `Code`, `Embed`, `Notes`, `Presentation`, `Recorder`, `Slide`, `Slides`, `Transition`.

### src/lib/components/code.svelte (excerpt)
Imports `createHighlighter` from `shiki` (cached per theme+language), `codeToKeyedTokens`/`createMagicMoveMachine` from `@shikijs/magic-move/core` and `MagicMoveRenderer` from `@shikijs/magic-move/renderer`. Props: `code` or `codes` (array), `lang`, `theme` (default `'poimandres'`), `options` (`MagicMoveRenderOptions & MagicMoveDifferOptions`), `autoIndent` (default true), `class`, `ref`.

### src/routes/+page.svelte (demo excerpt)
```svelte
<script lang="ts">
	import { Presentation, Slide, Code, Transition, Action } from '$lib/index.js';
	import { tween } from '@animotion/motion';
	...
	let circle = tween({ x: 0, y: 80, r: 80, fill: '#00ffff' });
</script>

<Presentation options={{ history: true, transition: 'slide', controls: true, progress: true }}>
	<Slide class="h-full place-content-center place-items-center">
		<p class="text-4xl font-bold drop-shadow-sm">🪄 Use arrow keys to navigate</p>
	</Slide>
	<Slide ...>
		<Transition do={async () => { ... await code.update`...`; await circle.to({ x: 0, fill: '#00ffff' }); }} class="...">
			<Code bind:this={code} lang="ts" theme="poimandres" code={``} options={{ duration: 600, stagger: 0.3, containerStyle: false }} />
		</Transition>
	</Slide>
</Presentation>
```

## Top-level structure
- `.gitignore`, `.npmrc`, `.prettierrc`, `.prettierignore`, `eslint.config.js` — config (boilerplate)
- `CODE_OF_CONDUCT.md`, `CONTRIBUTING.md`, `FUNDING.yml`, `LICENSE`, `README.md`
- `package.json`, `pnpm-lock.yaml`, `tsconfig.json`, `vite.config.ts`
- `src/` — `app.d.ts`, `app.html`, `lib/` (library source: `components/` with action/code/embed/notes/presentation/recorder/slide/slides/transition `.svelte` files, `index.ts`, `styles/`), `routes/` (`+layout.svelte`, `+page.svelte`, `file-based/`), `slides/` (`100`, `200`, `300`, `400`), `styles/`
- `static/` — `favicon.png`, `logo.png`
