---
type: source
category: "Media, voice & content"
source_url: https://github.com/code-hike/codehike
tags:
  - mdx-plugins
  - codeblock-annotations
  - react-server-components
  - code-walkthroughs
  - scrollycoding
  - syntax-highlighting
  - docs-tooling
related:
  - remotion-dev-remotion
  - docusaurus.io
  - demotime.show
product: codehike
detail_level: standard
created: 2026-12-02
updated: 2026-12-02
---

Code Hike is an MIT-licensed TypeScript library (about 5.4k stars, `codehike@1.1.0`, by Rodrigo Pombo) that "bridges the gap between Markdown and React" so that technical content, such as code walkthroughs, tutorials, and documentation, can use the full power of React while authors keep writing Markdown. It works through MDX plugins that turn Markdown into structured objects for React components, and through a `highlight` function that does syntax highlighting and extracts annotations from code comments. It matters to this wiki as a content-presentation tool: a way to separate content from design, and one the docs say can be reused across video, slides, and screenshots, including with [[remotion-dev-remotion]].

_All claims below are sourced from ../../raw/github/code-hike-codehike.md unless otherwise noted._

## What it does

The README describes Code Hike as an open-source library for building rich content websites with Markdown and React. The getting-started doc says it "gives structure to markdown, turning it into a powerful base for creating interactive user interfaces". Its main use cases are code walkthroughs, tutorials, and documentation, but the docs also list big docs sites (where the people building the design system differ from the content writers), small docs and blogs, content creators (videos, slides, screenshots), and any content website such as landing pages or portfolios.

The docs explain the mechanism in two parts. First, MDX plugins transform Markdown into objects, and React components render those objects however the author wants. Second, for codeblocks, a `highlight` function applies syntax highlighting and extracts annotations from code comments; the result goes into a Code Hike `Pre` component, and authors can write their own React Server Components to handle each annotation.

The docs also compare Code Hike to neighboring tools. It is built on MDX. Markdoc is a lower-level approach to structuring Markdown (and Code Hike's `highlight` could replace prismjs in Markdoc's syntax-highlighting example). Shiki transformers modify a codeblock's AST, whereas Code Hike annotations are React components, and Code Hike uses its own highlighter (`@code-hike/lighter`). Docusaurus, Nextra, and Fuma Docs are site frameworks that Code Hike can sit on top of, with an `ignoreCode` option for letting Code Hike take over codeblocks incrementally.

## Installation

Quick start from the starter template (Next.js, MDX, Tailwind CSS), or try it on StackBlitz or CodeSandbox:

```bash
npx create-next-app -e https://github.com/code-hike/v1-starter
```

Manual installation, in a framework that already handles MDX:

```bash
npm install codehike
```

Then register the plugins in the MDX options, for example in `next.config.mjs`:

```js
import { remarkCodeHike, recmaCodeHike } from "codehike/mdx"

const chConfig = {
  components: { code: "Code" },
  // if you can't use RSC:
  // syntaxHighlighting: { theme: "github-dark" },
}

const mdxOptions = {
  remarkPlugins: [ [remarkCodeHike, chConfig] ],
  recmaPlugins: [ [recmaCodeHike, chConfig] ],
  jsx: true,
}
```

React and MDX are required; Zod is highly recommended for schema validation. A framework with React Server Components support is recommended but not required, Astro is not supported, and the doc examples use Tailwind CSS (not required). The docs suggest Next.js with Fuma Docs for documentation sites.

## Key features

- **Content blocks.** A `concepts/blocks` model that structures Markdown into typed objects validated with a schema (Zod recommended), so layouts can be built as React components.
- **Codeblock annotations.** The `code/` docs cover callout, classname, code-mentions, collapse, copy-button, diff, filename, focus, fold, footnotes, language-switcher, line-numbers, link, mark, tabs, token-transitions, tooltip, transpile, twoslash, and word-wrap.
- **Layouts.** Example layouts documented under `layouts/`: scrollycoding, slideshow, and spotlight.
- **Token transitions.** The package exports `codehike/utils/token-transitions`, plus `static-fallback` and `selection` utilities.
- **Module exports.** `codehike`, `codehike/mdx`, `codehike/blocks`, and `codehike/code`.

## Architecture

The repo is a pnpm and Turborepo monorepo with changesets for releases. `packages/codehike` is the published library, with sources in `src/` (`blocks.ts`, `code.tsx`, `code/`, `index.ts`, `mdx.ts`, `mdx/`, `utils/`), plus `packages/recma` and `packages/remark` for the MDX plugins. `apps/web` is the Next.js site at codehike.org, containing `content/` (blog, components, docs), `demos/`, and `components/`. The library depends on `@code-hike/lighter`, `diff`, `estree-util-visit`, `mdast-util-mdx-jsx`, and `unist-util-visit`.

## Example usage

Doc examples are Next.js and MDX based: the starter's `app/page.mdx` is the entry point, and the documentation tells readers to try the examples from the blocks page after installation. The docs point to examples for various frameworks on the `/docs/examples` page, and they link to a blog post on using Code Hike with Remotion for video content.

## Maintenance status

Latest release is `codehike@1.1.0` from 2026-03-17, which is also the date of the last push. The default branch is `next` (not `main`). The repo has about 5,401 stars and 167 forks, is not archived, and is MIT-licensed. The README lists GitHub Accelerator participation and sponsors, including Meta, Speakeasy, ui.dev, and Drivly. There had been no push for roughly eight and a half months as of the 2026-12-02 fetch.
