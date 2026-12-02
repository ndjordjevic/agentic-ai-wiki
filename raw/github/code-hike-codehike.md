# code-hike/codehike

## Metadata
- Stars: 5401
- Primary language: TypeScript
- Default branch: next
- Latest release: codehike@1.1.0 (2026-03-17)
- License: MIT
- Homepage: https://codehike.org
- Fetched: 2026-12-02
- Final URL: https://github.com/code-hike/codehike

## Description
Build rich content websites with Markdown and React

## README
# Code Hike

### Build rich content websites with Markdown and React

Code Hike is an open-source library that bridges the gap between Markdown and React to help you create technical content that takes advantage of the modern web.

**Docs: https://codehike.org/docs**

#### Quick Start

Try it online on [StackBlitz](https://stackblitz.com/github/code-hike/v1-starter?file=app%2Fpage.mdx). Or clone the Code Hike starter:

```bash
npx create-next-app -e https://github.com/code-hike/v1-starter
```

---

[![GitHub Accelerator](https://github.com/user-attachments/assets/373ac21a-170e-44ea-9401-ed12e545a7f0#gh-dark-mode-only)](https://github.blog/2023-04-12-github-accelerator-our-first-cohort-and-whats-next/#gh-dark-mode-only)
[![GitHub Accelerator](https://github.com/user-attachments/assets/9e6675bb-4981-4cd8-951b-96ae8f40c9ea#gh-light-mode-only)](https://github.blog/2023-04-12-github-accelerator-our-first-cohort-and-whats-next/#gh-light-mode-only)

### Top Sponsors

[![Meta](https://github.com/user-attachments/assets/e3964404-3fb8-483b-8f99-e65ae2740301#gh-dark-mode-only)](https://opensource.fb.com/#gh-dark-mode-only)
[![Meta](https://github.com/user-attachments/assets/3be6741f-f6ea-4957-a0ab-32954aab7f84#gh-light-mode-only)](https://opensource.fb.com/#gh-light-mode-only)
![spacer](https://user-images.githubusercontent.com/1911623/145202317-0bcfb3ed-403c-4737-a781-2eeb6b796e8b.png)
[![Speakeasy](https://github.com/user-attachments/assets/1e37f0bb-3998-4164-a0ae-930da430db20#gh-dark-mode-only)](https://www.speakeasy.com/#gh-dark-mode-only)
[![Speakeasy](https://github.com/user-attachments/assets/26e3d12f-a583-4211-996a-a4c53e4f316c#gh-light-mode-only)](https://www.speakeasy.com/#gh-light-mode-only)
![spacer](https://user-images.githubusercontent.com/1911623/145202317-0bcfb3ed-403c-4737-a781-2eeb6b796e8b.png)
[![ui.dev](https://github.com/user-attachments/assets/f45441cd-c734-42a8-9a71-459d3cdf0a59#gh-dark-mode-only)](https://ui.dev/#gh-dark-mode-only)
[![ui.dev](https://github.com/user-attachments/assets/5fbf4b0e-4ae8-4434-990a-e0d09a6c3562#gh-light-mode-only)](https://ui.dev/#gh-light-mode-only)
![spacer](https://user-images.githubusercontent.com/1911623/145202317-0bcfb3ed-403c-4737-a781-2eeb6b796e8b.png)
[![Drivly](https://github.com/user-attachments/assets/cf13e6e5-4d4c-43d1-b990-72dce36d0209#gh-dark-mode-only)](https://driv.ly/#gh-dark-mode-only)
[![Drivly](https://github.com/user-attachments/assets/50c05647-5c0a-4b3f-9733-3d7286b6f034#gh-light-mode-only)](https://driv.ly/#gh-light-mode-only)

#### Powered by

[![Vercel](https://user-images.githubusercontent.com/1911623/145199399-68b8cd57-c331-4c50-81a2-8c491fb7c0a5.png#gh-dark-mode-only)](https://vercel.com/?utm_source=codehike&utm_campaign=oss#gh-dark-mode-only)
[![Vercel](https://user-images.githubusercontent.com/1911623/145199467-f07416cf-2ed5-4c6f-a4e1-bbcaabbec603.png#gh-light-mode-only)](https://vercel.com/?utm_source=codehike&utm_campaign=oss#gh-light-mode-only)
![spacer](https://user-images.githubusercontent.com/1911623/145202317-0bcfb3ed-403c-4737-a781-2eeb6b796e8b.png)
[![BrowserStack](https://user-images.githubusercontent.com/1911623/145201865-9786b79a-c532-41f7-8da0-91334b53f380.png#gh-dark-mode-only)](https://www.browserstack.com/#gh-dark-mode-only)
[![BrowserStack](https://user-images.githubusercontent.com/1911623/145201872-8940020c-5659-4066-9a0b-0eb25ace3e61.png#gh-light-mode-only)](https://www.browserstack.com/#gh-light-mode-only)
![spacer](https://user-images.githubusercontent.com/1911623/145202317-0bcfb3ed-403c-4737-a781-2eeb6b796e8b.png)
[![Gitpod](https://github.com/user-attachments/assets/e219d74d-2154-4e02-aceb-45408fee6f90#gh-dark-mode-only)](https://www.gitpod.io/#gh-dark-mode-only)
[![Gitpod](https://github.com/user-attachments/assets/d3095f51-0d43-41f1-84f4-92dba8486d61#gh-light-mode-only)](https://www.gitpod.io//#gh-light-mode-only)

---

#### License

MIT


## Docs

### apps/web/content/docs/index.mdx (Getting Started)

---
title: Getting Started
description: Getting started with Code Hike
---

## Quick start

Start from a template with Next.js, MDX, Tailwind CSS:

```bash -c
# !link[24:62] https://github.com/code-hike/v1-starter
npx create-next-app -e https://github.com/code-hike/v1-starter
```

Or try it online on [StackBlitz](https://stackblitz.com/github/code-hike/v1-starter?file=app%2Fpage.mdx) or [CodeSandbox](https://codesandbox.io/s/github/code-hike/v1-starter?file=app%2Fpage.mdx).

For more complete starters, see the [examples](/docs/examples) page.

For [manual installation](#manual-installation), see below.

## Slow start

### Why Code Hike?

Code Hike gives structure to markdown, turning it into a powerful base for creating interactive user interfaces. By integrating deeply with React, it allows you to show content tailored for the modern web.

### Who is it for?

The main use cases are code walkthroughs, tutorials, and documentation. But it can be used for much more.

#### Big docs

If the people building your docs design system aren't the same as the ones writing the content, this is for you. Code Hike helps you build modern layouts, components, and codeblocks; all while keeping the authoring experience of markdown. Type-safe Stripe-level docs UI? We got you covered.

#### Small docs and blogs

If you are a solo developer or a small team, Code Hike makes your content flexible so you can use your creativity and the whole power of React to present it in the most engaging way.

#### Content creators

Videos, slides, screenshots. Code Hike makes separating content from presentation easy. Build the perfect style for your content using React, and reuse it across all your platforms. Did you know you can use [Code Hike with Remotion](/blog/remotion)?

#### Any content website

Landing pages, marketing sites, portfolios. It doesn't even need content related to programming. Code Hike helps you keep the content separated from the design.

See the [examples](/docs/examples) for inspiration.

### How?

Code Hike uses MDX plugins to transform markdown content into objects. You can then access these objects in React Components and present the content with all the flexibility that React provides.

For codeblocks, Code Hike provides a `highlight` function that not only applies syntax highlighting but also extract annotations from code comments. The result can be passed to a `Pre` component provided by Code Hike. You can write your own React Server Components to handle those annotations, giving you again all the power of React to display code.

The docs provide a variety of examples, both for layouts and code annotations, that you can copy, paste and adapt to your needs.

### Tech stack

React and MDX are required.

Zod is highly recommended for [schema validation](/docs/concepts/blocks#schema).

A framework supporting React Server Components is recommended, but not required.

Astro is not supported.

Examples from the docs use Tailwind CSS, but it's not required.

My recommendation for documentation sites is Next.js + [Fuma Docs](https://fumadocs.vercel.app/), because of its support of React Server Components. RSCs aren't required for Code Hike, but having components that only run at build-time gives you extra power and flexibility.

For examples using various frameworks, see the [examples](/docs/examples).

## Comparison with other tools

**MDX**: Code Hike is built on top of MDX.

**Markdoc**: Markdoc is another extension to Markdown. The main differences are:

- Fine-grained markdown: similar to Code Hike, Markdoc lets you add some structure to Markdown, allowing more flexibility in how the content is rendered. Markdoc's approach is lower level, so an integration with Code Hike is something to explore in the future.
- Code blocks: you can combine Code Hike and Markdoc by using Code Hike's `highlight` function instead of prismjs in Markdoc's [syntax highlighting example](https://markdoc.dev/docs/examples#syntax-highlighting).

**Shiki**: A syntax highlighter that includes transformers to customize codeblocks. Code Hike uses [it's own highlighter](https://github.com/code-hike/lighter). The main difference between the highlighters is that Shiki transformers are used to transform the AST (abstract syntax tree) of the codebock, while Code Hike annotations are React components.

**Docusaurus, Nextra, Fuma Docs**: These are _frameworks_ that help you build documentation sites, handling Markdown/MDX files and providing some UI components. You can use Code Hike on top of them. There is an overlap in how to handle codeblocks, but you can incrementally let Code Hike take over using the [`ignoreCode` config](docs/concepts/code#ignoring-some-codeblocks)

### Manual Installation

0. Make sure you already have a set up with a framework that handles MDX files (for Next.js you can follow [this guide](https://nextjs.org/docs/app/building-your-application/configuring/mdx)).

1. Install Code Hike:

```bash -c
npm install codehike
```

2. Set up MDX plugins:

```js next.config.mjs -c
import { remarkCodeHike, recmaCodeHike } from "codehike/mdx"

/** @type {import('codehike/mdx').CodeHikeConfig} */
const chConfig = {
  // !link[/code docs/] /docs/concepts/code
  // optional (see code docs):
  components: { code: "Code" },
  // if you can't use RSC:
  // syntaxHighlighting: {
  //   theme: "github-dark",
  // },
}

const mdxOptions = {
  remarkPlugins: [[remarkCodeHike, chConfig]],
  recmaPlugins: [[recmaCodeHike, chConfig]],
  jsx: true,
}
```

3. Try the examples from the [blocks](/docs/concepts/blocks) page.


### packages/codehike/package.json (excerpt)

{
  "name": "codehike",
  "version": "1.1.0",
  "description": "Build rich content websites with Markdown and React",
  "keywords": [
    "react",
    "markdown",
    "mdx",
    "syntax highlighting",
    "rsc",
    "code blocks"
  ],
  "homepage": "https://codehike.org",
  "bugs": {
    "url": "https://github.com/code-hike/codehike/issues"
  },
  "author": "Rodrigo Pombo",
  "type": "module",
  "sideEffects": false,
  "license": "MIT",
  "repository": "code-hike/codehike",
  "funding": {
    "type": "github",
    "url": "https://github.com/sponsors/code-hike"
  },
  "files": [
    "dist/**"
  ],
  "exports": {
    "./package.json": "./package.json",
    ".": "./dist/index.js",
    "./mdx": "./dist/mdx.js",
    "./blocks": "./dist/blocks.js",
    "./code": "./dist/code.js",
    "./utils/token-transitions": "./dist/utils/token-transitions.js",
    "./utils/static-fallback": "./dist/utils/static-fallback.js",
    "./utils/selection": "./dist/utils/selection.js"
  },
  "types": "index.d.ts",
  "typesVersions": {
    "*": {
      "*": [
        "dist/*"
      ]
    }


### apps/web/content/docs listing
- `api.mdx`, `examples.mdx`, `index.mdx`, `test.mdx`, `meta.json`
- `code/` — codeblock annotation docs: callout, classname, code-mentions, collapse, copy-button, diff, filename, focus, fold, footnotes, language-switcher, line-numbers, link, mark, tabs, token-transitions, tooltip, transpile, twoslash, word-wrap
- `concepts/` — annotations, blocks, code, utils (plus assets, theme-picker.tsx)
- `layouts/` — scrollycoding, slideshow, spotlight

### packages/codehike/src listing
blocks.ts, code.tsx, code/, index.ts, mdx.ts, mdx/, utils.tsx, utils/

## Top-level structure
(from `gh api repos/code-hike/codehike/contents/`)
- `packages/` — pnpm workspace packages: `codehike` (the published library; exports `.`, `./mdx`, `./blocks`, `./code`, `./utils/token-transitions`, `./utils/static-fallback`, `./utils/selection`), `recma`, `remark`.
- `apps/web/` — Next.js docs/website app (codehike.org): `content/` (blog, components, docs), `components/`, `demos/`, `app/`, `lib/`, `mdx-components.tsx`.
- `.changeset/` — changesets release management.
- `CHANGELOG.md`, `readme.md`, `license`, `package.json`, `pnpm-lock.yaml`, `pnpm-workspace.yaml`, `turbo.json`, `.prettierrc` — repo config (pnpm + Turborepo monorepo).
- `.github/`, `.vscode/`, `.gitignore` — boilerplate.
