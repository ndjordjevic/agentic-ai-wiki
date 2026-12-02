# d2lang/d2

## Metadata
- Stars: 26013
- Primary language: Go
- Default branch: master
- Latest release: v0.10.1 (2026-11-30)
- License: Mozilla Public License 2.0 (mpl-2.0)
- Homepage: https://d2lang.com
- Fetched: 2026-12-02
- Final URL: https://github.com/d2lang/d2

## Description
D2 is a modern diagram scripting language that turns text to diagrams.

## README
<div align="center">
  <img src="./docs/assets/banner.png" alt="D2" />
  <h2>
    A modern diagram scripting language that turns text to diagrams.
  </h2>

[Docs](https://d2lang.com) | [Cheat sheet](./docs/assets/cheat_sheet.pdf) | [Comparisons](https://text-to-diagram.com) | [Playground](https://play.d2lang.com)

[![ci](https://github.com/d2lang/d2/actions/workflows/ci.yml/badge.svg)](https://github.com/d2lang/d2/actions/workflows/ci.yml)
[![weekly race tests](https://github.com/d2lang/d2/actions/workflows/weekly-race.yml/badge.svg)](https://github.com/d2lang/d2/actions/workflows/weekly-race.yml)
[![release](https://img.shields.io/github/v/release/d2lang/d2)](https://github.com/d2lang/d2/releases)
[![changelog](https://img.shields.io/badge/changelog-read-blue)](https://d2lang.com/releases/intro/)
[![npm version](https://img.shields.io/npm/v/@d2lang/d2)](https://www.npmjs.com/package/@d2lang/d2)
[![discord](https://img.shields.io/discord/1039184639652265985?label=discord)](https://discord.gg/NF6X8K4eDq)
[![license](https://img.shields.io/github/license/d2lang/d2?color=9cf)](./LICENSE.txt)

<a href="https://play.d2lang.com">
<img src="./docs/assets/playground_button.png" alt="D2 Playground button" width="200" />
</a>

</div>

<p align="center">
    <img width="760px" src="./docs/assets/example.gif" alt="D2 feature showcase: Normal, Sketch, Animated, Terminal, Dark Mode, and ASCII" />
</p>

[Open in Playground](https://play.d2lang.com/?script=bVHBTsMwDL33K_wDmyaOPSDBhACJQ2GTOKKsMZ23NOkSh6mq-u84accQ4hLZzy_287MmjzWTsyV4avZcxIA-lLA2hJYDDGGvOiyhE9TZseiM4k_n28RwUUM15zAUAPpvMwDUjfx-kBceFeNZ9QLWqt4L-oaaAqxT8jOn7g1ZjX4UmupIxjiPcFc9S36KGFOzL1EG9_EqLhfSj7Pzxyz_fQqEwb3BZRsNU2eEyn5i6l0JlQvceNy8vmT1AHO7cDILVjuDGSRdQoykYaidDewVWRY_PLXK94sj9mOmHdzu43-q2IPU2At1nF2Bxe3FiJvVqg2_4Ly4d5FxciFheccUzDteK2mV2rUtcTFO50vo5VDL6QJP2221Kb4B) · [Browse more examples](https://d2lang.com/examples/overview/)

## Trusted by

Organizations around the world use D2 to power blog posts and docs both internally and externally. D2 is also integrated into many popular tools and services.

<p align="center">
  <a href="https://github.com/ai-dynamo/dynamo/blob/c14d1e627ec6d96430ea94cfe340418ce496f5fd/docs/fern/pages/blog/_assets/agentic-inference/kv-memory-hierarchy.d2" title="Dynamo’s KV cache memory hierarchy"><img src="./docs/assets/users/nvidia.svg" alt="NVIDIA" width="240"></a>
  <a href="https://github.com/GoogleCloudPlatform/scion/blob/c1208b6f49cdbd4676df4377c3bc15ba26b96427/docs-site/src/content/docs/contributing/architecture.md?plain=1#L23-L43" title="Google Cloud Scion architecture"><img src="./docs/assets/users/google.svg" alt="Google" width="240"></a>
  <a href="https://github.com/awslabs/nx-plugin-for-aws/blob/dd639aa541e880083d716191299609a02dd20dfa/docs/src/content/docs/en/snippets/agent/architecture.mdx?plain=1#L11-L43" title="AWS Labs’ Bedrock AgentCore architecture"><img src="./docs/assets/users/amazon.svg" alt="Amazon" width="240"></a>
  <a href="https://github.com/gitlabhq/cli/blob/093bdd1b82d84dd066eefc9fac91d382e3128899/internal/commands/cluster/graph/server.go#L232-L248" title="How the GitLab CLI renders cluster graphs with D2"><img src="./docs/assets/users/gitlab.svg" alt="GitLab" width="240"></a>
  <a href="https://github.com/SamsungDS/gears_h/blob/f1dda8c547a7b25468550eabd8ae4a2494111b20/architecture_figures/0_overview.d2" title="Samsung Device Solutions’ GEARS H model architecture"><img src="./docs/assets/users/samsung.svg" alt="Samsung" width="240"></a>
  <a href="https://github.com/stripe/sync-engine/blob/0cb8ca453d7ad266de714f83838f4e38565e8a57/docs/d2.mjs#L15-L25" title="How Stripe Sync Engine renders documentation diagrams with D2.js"><img src="./docs/assets/users/stripe.svg" alt="Stripe" width="240"></a>
  <a href="https://github.com/alibaba/kubeskoop/blob/5da8ccbbc66289c31dd1364170c880bead89e030/pkg/skoop/ui/graph.go#L43-L91" title="How Alibaba KubeSkoop renders network paths with D2"><img src="./docs/assets/users/alibaba.svg" alt="Alibaba Group" width="240"></a>
  <a href="https://github.com/langchain-ai/design-agent/blob/86d8f667796890eb6d3612dbd1b9e941782fe03f/skills/data-viz/scripts/lib/d2.mjs#L99-L114" title="How LangChain’s Design Agent invokes D2"><img src="./docs/assets/users/langchain.svg" alt="LangChain" width="240"></a>
  <a href="https://github.com/ministryofjustice/hmpps-probation-integration-services/blob/b79d1f51670f09e6d60c07c8ffd57dfe72ae5483/doc/diagrams/approved-premises-and-delius-workflow-application.d2" title="HM Prison and Probation Service’s Approved Premises application workflow"><img src="./docs/assets/users/ministry-of-justice.svg" alt="UK Ministry of Justice" width="240"></a>
</p>

## Quickstart

<a name="install"></a>

On macOS or Linux, run the install script.

```sh
curl -fsSL https://d2lang.com/install.sh | sh -s --
```

On x64 Windows, download the MSI installer from the [latest release](https://github.com/d2lang/d2/releases/latest).
The [installation guide](./docs/INSTALL.md) covers other platforms, package managers, and uninstalling.

Save `x -> y -> z` in a file named `hello.d2`, then run the following command to create `hello.svg`.

```sh
d2 hello.d2
```

With [uv](https://docs.astral.sh/uv/), run the native CLI directly with `uvx d2lang hello.d2`.

Run `d2 validate hello.d2` to check a diagram for errors and warnings. Add
`--max-warnings 0` to fail a CI check on warnings, or `--json` to read the diagnostics programmatically.

For a live preview in your browser, run `d2 --watch hello.d2` and edit the file.

## D2 as a library

You can render diagrams from Go with `d2lib` or from JavaScript and TypeScript with
`@d2lang/d2`. To check source without rendering, call `d2compiler.Validate(path, reader, opts)`
in Go or `await d2.validate(source)` in JavaScript. Both return a report with source ranges and rule codes.

[Go examples](./docs/examples/lib) · [D2.js usage guide](./d2js/js/README.md#usage)

## Themes

D2 includes a variety of official themes to style your diagrams beautifully right out of
the box. See [./d2themes](./d2themes) to browse the available themes and make or
contribute your own creation.

## Fonts

D2 ships with "Source Sans Pro" as the font in renders. If you wish to use a different
one, please see [./d2renderers/d2fonts](./d2renderers/d2fonts).

## Export file types

D2 renders SVG, PNG, GIF, MP4, WebM, PDF, PowerPoint (`.pptx`), and text diagrams (`.txt`) without a browser.
For example, `d2 hello.d2 hello.txt` draws the diagram with Unicode characters.
Use `--ascii-mode=standard` for plain ASCII. [Export guide](https://d2lang.com/tour/exports/)

For animated SVG, GIF, MP4, and WebM, set `animate-interval` and `animate-duration` in
`vars.d2-config`. With TALA, newly appended SQL rows can drop into place
while existing rows and connections stay anchored. Appending a sequence message can
extend the activation bar and draw the arrow from sender to recipient.
[Animated TALA example](./docs/examples/tala-step-motion/dispatch.gif) · [D2 source](./docs/examples/tala-step-motion/dispatch.d2)

Animated SVG can reuse a shape, its label, and its artwork across steps and scenarios. When
their geometry stays compatible, the browser interpolates movement and supported
paint changes at display refresh. TALA preserves fractional positions between
authored pins. MP4 and WebM sample motion at 60 fps. For changes that need
separate pictures, D2 targets 60 samples per second, up to 288 per transition.
GIF fits tween samples to its centisecond clock, using delays of at least
20 ms wherever the authored timing allows.

Scenarios let you compare independent failures on the same architecture. In this
example, the Orders API writes each order and its outbox event in one PostgreSQL
transaction. During a one-minute Kafka outage, all 120 orders are accepted and
their events wait in the outbox. During a PostgreSQL primary outage, all 120
requests receive HTTP 503, while the fulfillment worker processes the 30 events
already waiting in Kafka.
[Animated order-processing architecture](./docs/examples/order-outbox-failures.gif) · [D2 source](./docs/examples/order-outbox-failures.d2)

Nodes moving between pinned positions, shapes changing size, and grid cells
shifting into place use cubic ease-in-out. Adding a grid column moves the
neighboring cells aside while the new cells grow and fade into view. Removing
a column reverses the gesture. Individual nodes can also grow in or shrink
away when the surrounding diagram stays in place. Fading a node or connection
to or from zero opacity also eases. Numeric labels and continuous flows along
connections keep their own timing.
[Compare linear and eased CI matrix transitions](./docs/examples/ci-matrix-easing.gif) · [D2 source](https://github.com/d2lang/d2-docs/blob/9e24c10ab32e079fcbb35ecb8ddf79d2bb1476d2/static/bespoke-d2/animate-grid-ci.d2)

A positive `animate-interval` cycles through all exported boards, including
linked layers. Link a shape with `gateway.link: layers.gateway` and set
`animate-duration` to zoom through that shape when playback enters the layer
and pull back when it returns to the overview. Moving between linked siblings
zooms out to their parent and then into the next layer. Across branches, the
camera follows the links through the nearest common ancestor. The whole move
uses one transition duration. If a link is missing along the route, playback
cuts to the destination. Clicking a board link in a standalone SVG pauses the
tour for manual navigation.
[Order fulfillment example](./docs/examples/order-fulfillment/order-fulfillment.svg) · [D2 source](./docs/examples/order-fulfillment/order-fulfillment.d2)

With reduced motion enabled, the SVG holds an authored board and keeps links
available for manual navigation. Bundled SVG icons switch to a still image.
PNG and GIF use the icon’s base artwork, including static CSS paint. A directly
hidden element with an immediate SMIL `set`, or a frozen `animate`, can use its
explicit visible opacity, display or visibility endpoint. For paths drawn by
dash offsets, motion paths and event-driven effects, give the base artwork a
visible pose to use in static exports. An entirely hidden visibility animation
produces a raster diagnostic asking for a visible base. Unbundled external
assets follow the host page and the asset’s own media queries.

Give a connection a stream of icons with `icon.style.animated`. For example,
`gateway -> canary: {icon.style.animated: 0.5/s}` sends one dot every two
seconds. Higher rates put more dots on the wire at the same travel speed,
up to 64 icons in flight for a steady stream. On a wire that takes one second
to cross, rates above `64/s` display as `64/s`.
Set the rate to `0/s` in a later step to let the last dots arrive, or use
`true` for one continuously looping icon. Set `icon.shape` to `circle` (the
default), `square`, `triangle`, or `diamond`. Each takes the connection's stroke
color. Supply an image with `icon` to send your own artwork. Labels beside a
connection leave room for the icon as it passes. [Checkout rollout](./docs/examples/connection-icons/checkout-rollout.d2) · [Transactional outbox](./docs/examples/connection-icons/transactional-outbox.d2) · [Replica maintenance](./docs/examples/connection-icons/replica-maintenance.d2)

To loop one icon with a fixed trip time, give the duration in whole
milliseconds. The icon departs again as soon as it arrives. Each trip keeps
its duration across layout engines, even when the wire changes length.

```d2
gateway -> cache: {icon.style.animated: 200ms}
gateway -> database: {icon.style.animated: 1500ms}
```

The cache icon makes five trips per second. The database icon takes a second
and a half per trip. On a rate-based connection such as `2/s`, D2 launches
icons at the requested rate and the wire length determines their trip time.
[Cache latency](./docs/examples/connection-icons/cache-latency.d2) · [Encoder loop](./docs/examples/connection-icons/encoder-loop.d2) · [Worker drain](./docs/examples/connection-icons/worker-drain.d2)

A single-board GIF with `icon.style.animated: 0.25/s` automatically loops
every four seconds. An explicit loop must last at least the time between
departures on each active stream. For a diagram with steps, this requirement
applies to the full loop across the exported boards.

To export a VP9 WebM, run `d2 tour.d2 tour.webm`. For H.264 MP4, run
`d2 tour.d2 tour.mp4`. Both play the selected boards once, sample motion at
60 fps, and store still poses with timestamps. Install FFmpeg 5.1 or newer
on your PATH with the encoder for your format (`libvpx-vp9` for WebM or
`libx264` for MP4).

```sh
d2 --video-size=1920x1080 --video-quality=medium tour.d2 tour.mp4
d2 --video-duration=10s flow.d2 flow.webm
d2 --stdout-format=webm tour.d2 - > tour.webm
```

`--video-size` fits and centers the diagram in an exact pixel canvas, including
`3840x2160` for UHD or `1080x1920` for portrait. D2 draws text and shapes at
the requested resolution. By default, the canvas follows the diagram dimensions
and `--scale`. The quality options are `low`, `medium`, `high` (default), and
`best`. Lower settings produce smaller files. Use `--video-duration` to record
a continuously animated board or to trim or repeat a tour. Durations round up
to the next 1/60 second.

A positive `animate-interval` shows a progress line along the bottom of an
animated SVG, GIF, MP4, or WebM. Hide it with `vars.d2-config.animate-progress: false`
or `--animate-progress=false`. GIF and video exports that use their built-in
interval show the line only if you pass `--animate-progress` or set
`animate-progress: true` in the config.

The full track is visible from the first frame. Gaps mark board changes, and
the line fills from left to right over the playback time, including holds.
It stays fixed during camera moves.
The line height is 1% of the shorter canvas dimension,
rounded to the nearest pixel and limited to 2–6 pixels, or one pixel on a single-row canvas.
The export leaves at least 8 pixels between the diagram's existing padding and the line.
MP4 and WebM exports with `--video-size` fit both within the requested dimensions.
The line inverts the RGB color of its background. If the inverse has less than
3:1 contrast, D2 uses whichever of black or white has higher contrast. The unplayed
track shows that color at 24% opacity. To choose your own fill color, set
`vars.d2-config.animate-progress-color: "#E35B42"` or pass
`--animate-progress-color salmon`.
Enabling it can increase raster export time and file size during long holds.

To review an animation, run `d2 storyboard film.d2 board.png`. Open the PNG to
see each board and its timestamp in playback order, including intermediate frames
from animated transitions. Panels share the animated SVG’s coordinate system, so
a shape that moves between boards changes position in the sheet.
Run `d2 lint --motion film.d2` to find crowded
transitions, short-lived labels, hidden caption targets, and possible shape ID
replacements. The D2 MCP server exposes the same operations as `storyboard`
and `lint_motion`, so a model can inspect the image, edit the source, and check
the next render.

## Layout engines

D2 bundles three layout engines. Select one with `--layout=dagre`, `--layout=elk`, or
`--layout=tala`. You can also set `D2_LAYOUT` or `vars.d2-config.layout-engine` in D2 source.
Run `d2 layout` to list the engines or `d2 layout <name>` for their configuration options.

- [Dagro](https://github.com/d2lang/dagro) (default, bundled): A native Go port of the
  Dagre directed graph layout engine that produces layered/hierarchical layouts. Based
  on Graphviz's DOT algorithm.
- [elk-go](https://github.com/d2lang/elk-go) (bundled): A native Go port of the ELK
  directed graph layout engine, particularly suited for node-link diagrams with an
  inherent direction and ports.
- [TALA](./d2layouts/d2talalayout) (bundled): Native layout and edge-routing engine designed
  specifically for software architecture diagrams.

D2 also handles specialized layouts such as sequence diagrams and grids. Go applications
can use the [layout packages](./d2layouts) directly or provide layout and routing functions
through [d2lib](./d2lib).

Sketch-mode rendering uses [rough-go](https://github.com/d2lang/rough-go), a native Go
compatibility port of the Rough.js 4.6.6 rendering surface used by D2.

LaTeX labels use [mathjax-go](https://github.com/d2lang/mathjax-go), a native Go port of
the MathJax 3.2.2 TeX-to-SVG pipeline.

## Comparison

For a comparison against other popular text-to-diagram tools, see
[https://text-to-diagram.com](https://text-to-diagram.com).

## Contributing

Contributions are welcome! See [./docs/CONTRIBUTING.md](./docs/CONTRIBUTING.md).
Parser and editor authors can use the [structural grammar](./docs/grammar/structure.ebnf),
[lexical grammar](./docs/grammar/lexical.ebnf), and [conformance cases](./docs/grammar/testdata/).

D2 is an independent open-source project fiscally sponsored by Hack Club.
[Sponsor D2](https://d2lang.com/sponsor/)

## License

Open sourced under the Mozilla Public License 2.0. See [./LICENSE.txt](./LICENSE.txt).

## Related

We are constantly working on new plugins, integrations, extensions. Contributions are
welcome in any official or community plugins. If you have somewhere in your workflow that
you want to use D2, feel free to open a discussion. We have limited bandwidth and usually
choose the most high-demand ones to work on. If you make something cool with D2 yourself,
let us know and we'll be happy to include it here!

### Official plugins

- **Agent skill** — Install with `npx skills add d2lang/d2` (for Claude Code, Codex, Cursor, Copilot, Gemini CLI, and other Agent Skills clients). [Skill source](./skills/d2/SKILL.md)
- **VS Code** — Install [d2lang, the official D2 extension](https://marketplace.visualstudio.com/items?itemName=d2lang.d2lang). [Source code](https://github.com/d2lang/d2-vscode)
- **Vim extension**: [https://github.com/d2lang/d2-vim](https://github.com/d2lang/d2-vim)
- **Obsidian plugin**: [https://github.com/d2lang/d2-obsidian](https://github.com/d2lang/d2-obsidian)

### Community integrations

<a name="community-plugins"></a>

**Libraries and publishing**

- [Astro D2](https://astro-d2.vercel.app/getting-started/) — Render D2 code blocks in Astro or remark.
- [MkDocs D2](https://landmaj.github.io/mkdocs-d2-plugin/guide/usage/) — Embed D2 diagrams in MkDocs pages.
- [d2-python](https://github.com/h0rv/d2-python#coming-from-py-d2) — Build D2 source from typed Python. Includes a migration guide for py-d2.
- [VitePress D2](https://github.com/BadgerHobbs/vitepress-plugin-d2#readme) — Render D2 code blocks in VitePress.
- [mdBook D2](https://github.com/danieleades/mdbook-d2#readme) — Render D2 code blocks in mdBook.

**Editors and notes**

- [Zed](https://zed.dev/extensions/d2) — Add D2 language support in Zed.
- [JetBrains IDEs](https://plugins.jetbrains.com/plugin/29542-d2-diagram) — Edit, format, and preview D2 diagrams.
- [Emacs Org Babel](https://github.com/xcapaldi/ob-d2#readme) — Evaluate D2 source blocks in Org documents.
- [Logseq D2](https://github.com/b-yp/logseq-d2#readme) — Render D2 diagrams offline in Logseq using WebAssembly.

**Tools with D2 support**

- [dependency-cruiser](https://github.com/sverweij/dependency-cruiser/blob/main/doc/cli.md#d2) — Export JavaScript and TypeScript dependency graphs to D2.
- [LikeC4](https://likec4.dev/tooling/cli/#generate-mermaid-dot-d2-plantuml) — Export architecture views to D2.
- [Markdown Preview Enhanced](https://github.com/shd101wyy/markdown-preview-enhanced/blob/master/docs/diagrams.md#d2) — Preview D2 code blocks in Markdown using the local D2 CLI.
- [Kroki](https://docs.kroki.io/kroki/setup/configuration/#_d2) — Render D2 through an HTTP API. It also powers D2 previews in [GitLab instances with Kroki enabled](https://docs.gitlab.com/administration/integration/kroki/).
- [KubeDiagrams](https://github.com/philippemerle/KubeDiagrams#d2-diagram-generation) — Generate D2 diagrams from Kubernetes manifests and Helm charts.
- [Mark for Confluence](https://github.com/kovetskiy/mark#readme) — Publish Markdown with rendered D2 diagrams to Confluence.
- [Asciidoctor Diagram](https://docs.asciidoctor.org/diagram-extension/latest/diagram_types/d2/) — Render D2 blocks in AsciiDoc using the D2 CLI.

### Misc

- **Comparison site**: [https://github.com/d2lang/text-to-diagram-site](https://github.com/d2lang/text-to-diagram-site)
- **Playground**: [https://github.com/d2lang/d2-playground](https://github.com/d2lang/d2-playground)
- **Language docs**: [https://github.com/d2lang/d2-docs](https://github.com/d2lang/d2-docs)
- **Hosted icons**: [https://icons.d2lang.com](https://icons.d2lang.com)

## FAQ

- Does D2 collect telemetry?
  - No, D2 does not use an internet connection after installation, except to check for
    version updates from Github periodically.
- Does D2 need a browser to run?
  - No, D2 can run entirely server-side.
- What's coming in the next release?
  - See [./ci/release/changelogs/next.md](./ci/release/changelogs/next.md).
- I have a question or need help.
  - The best way to get help is to ask on [D2 Discord](https://discord.gg/NF6X8K4eDq)
- I have a feature request, proposal, or bug report.
  - Please open up a Github Issue.
- I have a private inquiry.
  - Please reach out at <alex@d2lang.com>.

## Docs
### docs/ listing
- CONTRIBUTING.md, INSTALL.md, LSP.md (files)
- assets/, examples/, grammar/ (dirs)
- flow.d2, sequence-diagrams.md, shape-options.md (files)

### server.json (MCP registry manifest)
```json
{
  "$schema": "https://static.modelcontextprotocol.io/schemas/2025-12-11/server.schema.json",
  "name": "io.github.d2lang/d2",
  "title": "D2",
  "description": "Look up D2 syntax, render diagrams locally, and review animations with storyboards and motion lint.",
  "websiteUrl": "https://d2lang.com/tour/mcp/",
  "repository": {
    "url": "https://github.com/d2lang/d2",
    "source": "github"
  },
  "version": "0.10.0",
  "packages": [
    {
      "registryType": "pypi",
      "identifier": "d2lang",
      "version": "0.10.0",
      "runtimeHint": "uvx",
      "transport": { "type": "stdio" },
      "packageArguments": [{ "type": "positional", "value": "mcp" }]
    }
  ]
}
```

### skills/d2/ listing
- SKILL.md (file), references/ (dir)

### skills/d2/SKILL.md (first 60 lines)
---
name: d2
description: Create, edit, review, and animate software diagrams with D2 (architecture, sequence diagrams, SQL/ER schemas, UML classes, grids, multi-board layers/scenarios/steps, and annotated explainers). Also converts Mermaid, PlantUML, or draw.io diagrams into clean, diffable .d2 source.
license: MPL-2.0
---

# D2

D2 turns declarative text into software diagrams: architecture, sequence, entity-relationship/SQL, UML class, grids, and step-by-step animated explainers.

**Do not use D2 for** bar/line/scatter charts, Gantt charts, mind maps, or plain lists that read better as a Markdown table.

---

## 1. Closed Verification Loop

Never return a diagram without compiling and looking at the rendered output. D2 renders `.svg`, `.png`, `.pdf`, `.gif`, and `.txt` natively with **no browser or Chromium** (`.mp4`/`.webm` uses FFmpeg >= 5.1). Put scratch previews in `/tmp`; save final `.d2` source alongside exported deliverables so diagrams stay editable and diffable.

- **If `d2 mcp` tools are available**, prefer `check` (with `"warn": ["unmatched-glob", "overwritten-style"]`) -> `render` (PNG) -> visual review. For animations, also run `lint_motion` and `storyboard`. Call `guide(topic="reference")` when you need the full shape/theme/keyword catalog.
- **Otherwise use the local `d2` CLI**:
  1. Validate source and catch unused globs or overwritten styles:
     ```bash
     d2 validate --warn unmatched-glob --warn overwritten-style diagram.d2
     ```
  2. Render a preview PNG (`--layout=tala` for nested containers) and open it to inspect visually:
     ```bash
     d2 --layout=tala diagram.d2 /tmp/d2-preview.png
     ```
  3. For animated diagrams (`steps`, `scenarios`, or `animate-interval`), inspect pacing and continuity before finishing:
     ```bash
     d2 lint --motion diagram.d2
     d2 storyboard diagram.d2 /tmp/d2-storyboard.png
     ```
  4. Format final source with `d2 fmt diagram.d2` before exporting the requested output (`.svg`, `.png`, `.pdf`, `.gif`, `.mp4`, `.webm`, `.txt`).

### Visual review checklist (restructure before tweaking styles)

Inspect the rendered PNG or storyboard for:
- **Thin strip / extreme aspect ratio (>3:1)**: the most common layout defect. Do not just flip `direction` (that only rotates the strip). Reshape in order: (1) merge stages to <=5 nodes along the main spine, (2) wrap unordered peers with `grid-columns` / `grid-rows` (never grid an ordered edge-heavy pipeline), or (3) split into `layers`.
- **Clipped, tiny, or overlapping labels** and **tangled crossings**: regroup containers, try `--layout=elk`, or check `d2 layout <engine>` for spacing knobs.
- **Equal-loudness clutter** where nothing stands out.
- **Broken or unsupported icons**: never guess `icons.d2lang.com` URLs, and avoid unverified external SVGs (D2's built-in PNG renderer supports a tighter SVG subset than browsers).

---

## 2. Layout Engines & Visual Taste

1. **Choose the right layout engine**:
   - `tala` (`vars.d2-config.layout-engine: tala`, bundled and free since v0.9): default for container-heavy architecture diagrams and step animations. Per-container `direction`, `top`/`left`, and object-relative `near: other_shape` work **only in TALA**.
   - `elk`: switch to ELK when strict left-to-right order matters on symmetric or bidirectional graphs (if TALA flips flow direction) or on dense >100-node diagrams.
   - `dagre`: fast default for simple flat DAGs (does not support container `width`/`height` or ancestor-to-descendant edges).
2. **One focal accent, quiet neutrals, dark-mode safety**: start from a calm theme (`theme: "Neutral Grey"` or `"Neutral Default"`) and define semantic `classes` so **at most 1-2 focal nodes or paths** carry an accent. Avoid rainbow fills, `shadow: true`, and `3d: true` unless requested. **Never pair `dark-theme` with hardcoded light `style.fill` hexes in `classes`** (classes do not branch on dark mode — use `theme-overrides` + `dark-theme-overrides` and stroke-only emphasis for dual-mode diagrams). Set `style.fill: transparent` at root when embedding on slides or mixed backgrounds.
3. **Keep boards digestible**: aim for <=12-15 shapes on an overview board. Push subsystem detail into linked `layers` instead of cramming 30+ boxes onto one canvas.
4. **Short, scannable labels**: concise node names; 1-3 word edge labels (`HTTPS`, `writes`, `OrderPlaced`). Use `direction: right` for flows and `direction: down` for hierarchies.
5. **Accessible SVGs by default**: when generating an SVG for docs, READMEs, or the web, set `vars.d2-config.title` and `vars.d2-config.description` so D2 emits `role="img"`, `aria-labelledby`, and scoped first-child `<title>`/`<desc>`.

---

## 3. Modern D2 (v0.10+) House Style & Limits

## Top-level structure
Fetched listing of the repo root (annotation limited to what is evident from names and the README):
- `main.go`, `go.mod`, `go.sum`, `Makefile`, `make.sh`, `install.sh` — Go CLI entry point and build/install scripts (the README's quickstart uses `curl -fsSL https://d2lang.com/install.sh | sh -s --`)
- `d2ast/`, `d2parser/`, `d2ir/`, `d2compiler/`, `d2graph/`, `d2exporter/`, `d2target/` — language pipeline packages (AST, parser, IR, compiler, graph, exporter)
- `d2layouts/`, `d2renderers/`, `d2themes/` — layout engines, renderers, and themes (README: browse `./d2themes`; fonts in `./d2renderers/d2fonts`)
- `d2lib/`, `d2oracle/`, `d2format/`, `d2lint/`, `d2lsp/` — Go library, programmatic edit API (D2 Oracle), autoformatter, linter, language server
- `d2js/` — JavaScript/WASM package (`@d2lang/d2`)
- `skills/` — agent skill (`skills/d2/SKILL.md`)
- `server.json` — MCP server manifest (`io.github.d2lang/d2`, PyPI package `d2lang`, stdio transport)
- `docs/` — contributing, install, LSP, grammar (EBNF), examples, assets
- `testdata/`, `ci/`, `internal/`, `lib/`, `.github/` — tests, CI and internal support
- `.pre-commit-hooks.yaml`, `LICENSE.txt`, `THIRD_PARTY_NOTICES.txt`, `CODE_OF_CONDUCT.md` — repo metadata
