---
type: source
category: "Design & UI generation"
source_url: https://d2lang.com/
companion_urls:
  - https://github.com/d2lang/d2
raw_files:
  - ../../raw/web/d2lang.com.md
  - ../../raw/github/d2lang-d2.md
tags:
  - text-to-diagram
  - diagram-scripting-language
  - declarative-diagramming
  - layout-engines
  - tala
  - mcp-server
  - agent-skill
  - d2js-wasm
related:
  - schemdraw.readthedocs.io
  - tt-a1i-archify
  - wavedrom.com
product: d2lang
detail_level: standard
created: 2026-12-02
updated: 2026-12-02
---

D2 ("Declarative Diagramming") is an open-source (MPL-2.0, Go, ~26k stars, v0.10.1 released 2026-11-30) diagram scripting language that turns plain text into diagrams, built specifically for engineers documenting software. You write shapes and connections in a `.d2` file and the `d2` CLI (or the D2.js WebAssembly build) lays them out with one of three bundled layout engines and exports SVG, PNG, PDF, PPTX, GIF, MP4/WebM, or ASCII, with no browser required. It matters for this wiki because D2 is directly agent-ready: it ships an official MCP server (`d2 mcp`) that lets an AI client look up syntax, validate, and render diagrams, plus an official Agent Skill, making it a diffable, reviewable alternative to Mermaid, Graphviz, and PlantUML for agent-authored architecture diagrams. It sits in the same text-to-diagram space as [[schemdraw.readthedocs.io]] (Python-coded circuit schematics) and [[tt-a1i-archify]] (agent skill producing interactive HTML diagrams).

_All claims below are sourced from ../../raw/web/d2lang.com.md unless otherwise noted._

## What it does

D2 describes what to diagram and lets the tool generate the image. The landing page pitches it as "the fastest and easiest way to get a mental model from your head onto the screen, then make edits with your team." The docs' framing is that most diagramming tools are design tools (blank canvas, drag-and-drop) while D2 is a dev tool: diagrams live as text with review, version control, and history, "like Terraform for infrastructure." The Design decisions page lists its principles: readability over prototyping speed, warnings over errors (D2 compiles whenever possible), good defaults (a default theme with pleasant colors), optimization for desktops and servers (robust CLI, stdin/stdout, embedded fonts and images so exports are standalone), and a "singular use case: documenting software" rather than general visualization. The FAQ says it is not designed for "big data" (not tested on thousands of nodes), the CLI has no telemetry beyond periodic version checks against GitHub, and a browser is not needed to run it.

## Key features

- **Diagram types and shapes.** Containers (first-class grouping), UML class diagrams, `sequence_diagram`, SQL tables for ERDs, grid diagrams, code snippets with syntax highlighting, Markdown and LaTeX text, tables, images and icons, and tooltips/links for interactivity.
- **Language features.** Imports to modularize diagrams (split models from views), variables and substitutions, globs, classes, overrides, comments, an autoformatter, and error messages. A model-view pattern and nested composition are documented.
- **Composition.** Multi-board diagrams via Layers ("a layer of abstraction"), Scenarios (different views of a base layer), and Steps (successive moments); linked boards allow click-through navigation.
- **Look and feel.** Themes by professional designers (including dark mode and custom themes), hand-drawn Sketch mode, adjustable fonts (bring your own `.ttf`).
- **Animation and video (v0.10.x).** Animated shapes/connections, animated scenarios, connection icons that stream along edges, linked-layer zoom tours, annotations (pen marks plus notes), and video export; (../../raw/github/d2lang-d2.md) describes `animate-interval`/`animate-duration`, MP4/WebM export via FFmpeg 5.1+, plus `d2 storyboard` and `d2 lint --motion` for reviewing animation.
- **Exports.** SVG (default, CSS injected, embeddable), PNG (rendered natively, unlike Mermaid's headless Chromium), PDF, PPTX, GIF, WebM, MP4, ASCII `.txt`, and stdout.
- **Validation.** `d2 validate` with `--max-warnings 0` for CI and `--json` for structured diagnostics (../../raw/github/d2lang-d2.md).

## Architecture and concepts

- **Three bundled layout engines**: dagre (default, fast layered layout), ELK (more mature, better maintained, good for directed graphs with ports), and TALA (custom engine for software-architecture diagrams, open-sourced and bundled with D2 since v0.9). Selected with `--layout`, `D2_LAYOUT`, or `vars.d2-config.layout-engine`; `d2 layout` lists them. Some keywords are engine-specific: per-container `direction`, `top`/`left` pinning, and `near` set to another object work only in TALA; container `width`/`height` work in TALA and ELK; ancestor-to-descendant connections do not work in dagre.
- **Pipeline.** The repo is organized as a language pipeline in Go: `d2ast`, `d2parser`, `d2ir`, `d2compiler`, `d2graph`, `d2exporter`, plus `d2layouts`, `d2renderers`, `d2themes`, `d2lib`, `d2oracle`, `d2format`, `d2lint`, `d2lsp` (../../raw/github/d2lang-d2.md). The README states that dagre, ELK, sketch rendering, and LaTeX are bundled as native Go ports (Dagro, elk-go, rough-go, mathjax-go) (../../raw/github/d2lang-d2.md).
- **D2.js** bundles the engine as WebAssembly for browsers and Node.js (`npm install @d2lang/d2`); in a browser it renders locally in a worker, and the hosted Playground (play.d2lang.com) uses the same approach.
- **Language grammar.** The docs include a Grammar page and the repo publishes EBNF grammars and conformance cases for parser and editor authors (../../raw/github/d2lang-d2.md).

## Installation

macOS/Linux: `curl -fsSL https://d2lang.com/install.sh | sh -s --` (with `--dry-run` to preview, `--uninstall`, and `--verify-provenance` for a standalone install whose archive build provenance is verified). Windows: MSI from the releases page (per-user or all-users); GitHub Actions: `d2lang/setup-d2@v1`; from source: `go install github.com/d2lang/d2@latest` (Go 1.27.4+ for v0.10.0). With uv: `uvx d2lang hello.d2` (../../raw/github/d2lang-d2.md). Check with `d2 version`.

## Example usage

Save `x -> y -> z` as `hello.d2` and run `d2 hello.d2` to produce `hello.svg`; `d2 --watch hello.d2` gives a live browser preview; `d2 validate hello.d2` checks for errors and warnings. For agents, register the MCP server (`codex mcp add d2 -- d2 mcp` or `claude mcp add --transport stdio d2 -- d2 mcp`) or install the skill with `npx skills add d2lang/d2`; the skill instructs agents to compile, render a PNG, and visually review before returning a diagram, and says not to use D2 for bar/line/scatter charts, Gantt charts, or mind maps (../../raw/github/d2lang-d2.md).

## Main APIs

- **CLI** (`d2 file.d2 [out]`, `d2 fmt`, `d2 validate`, `d2 layout`, `d2 lint --motion`, `d2 storyboard`, `d2 mcp`, `d2 lsp`) with a documented CLI manual (v0.10.0).
- **Go library**: `d2lib` for rendering, `d2compiler.Validate(path, reader, opts)` for checking without rendering (../../raw/github/d2lang-d2.md), and **D2 Oracle** (`d2/d2oracle`), a pure-function API over the AST for programmatically creating and editing diagrams in Go (`Create`, `Set`, and others; none mutate the original graph).
- **JavaScript/TypeScript**: `@d2lang/d2` with `new D2()`, `renderSVG()`, `compile()` plus `render()`, `format()`, `encode()` (for Playground URLs), `validate()`, and `dispose()`.
- **MCP server**: lets an AI client look up D2 syntax, check diagrams for errors, and render them in chat; per the repo, the server (`io.github.d2lang/d2`, PyPI package `d2lang`) also exposes `storyboard` and `lint_motion` for animation review (../../raw/github/d2lang-d2.md).

## When to use

Choose D2 when diagrams should live in a repo as text (software architecture, sequence diagrams, ER/SQL schemas, UML classes) and be reviewed and regenerated like code, especially when you want a polished default look, container-heavy layouts (TALA), step-through or animated explainers, or an agent that can validate and render its own output through MCP/CLI. It is less suited to charts, Gantt charts, mind maps, or very large graphs; objects cannot belong to more than one container, and port specification is not yet supported (FAQ). For Python-driven circuit schematics use [[schemdraw.readthedocs.io]] instead.

## Maintenance status

Active: 26,013 stars, 797 forks, latest push 2026-12-02, latest release v0.10.1 (2026-11-30), MPL-2.0, Go, default branch `master`. D2 is described as an independent open-source project fiscally sponsored by Hack Club, with a Discord community and a "Sponsor D2" page (../../raw/github/d2lang-d2.md). The releases overview lists changelogs from 0.0.13 through 0.10.1; the project is still pre-1.0 (the llms.txt release summaries for 0.5.0 and 0.6.0 describe features that "hold it back from 1.0").

## Ecosystem

- **Official plugins**: the VS Code extension `d2lang`, a Vim plugin (`d2lang/d2-vim`), an Obsidian plugin (bundles D2.js and works offline), the D2 Agent Skill, and the MCP server; the hosted Playground and a text-to-diagram.com comparison site (a community effort to which Mermaid maintainers have contributed).
- **Community integrations** listed in the README include Astro D2, MkDocs D2, VitePress D2, mdBook D2, Zed, JetBrains IDEs, Emacs Org Babel, Logseq, dependency-cruiser, LikeC4, Kroki, KubeDiagrams, Mark for Confluence, and Asciidoctor Diagram (../../raw/github/d2lang-d2.md). The README's "Trusted by" row cites diagram sources from NVIDIA, Google, Amazon, GitLab, Samsung, Stripe, Alibaba, LangChain, and the UK Ministry of Justice (../../raw/github/d2lang-d2.md).
- **Related wiki pages**: [[schemdraw.readthedocs.io]] (diagram-as-code in Python, circuit schematics) and [[tt-a1i-archify]] (agent skill for interactive HTML architecture diagrams).

## Documentation

The docs are the "D2 Tour" (`/tour/*`, each page also available as Markdown) plus release notes (`/releases/*`) and examples; the llms.txt catalog lists ~70 tour pages (shapes, connections, containers, layouts, themes, composition, imports, globs, vars, exports, D2.js, D2 Oracle, MCP server, editor extensions, grammar, design decisions, FAQ, troubleshooting) and links a full-text `llms-full.txt`. A downloadable cheat sheet (PDF) is offered, and the tour is described as a 5-10 minute read with a 2-minute "Hello World".
