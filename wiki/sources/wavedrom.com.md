---
type: source
category: "Design & UI generation"
source_url: https://wavedrom.com/
companion_urls:
  - https://github.com/wavedrom/wavedrom
raw_files:
  - ../../raw/web/wavedrom.com.md
  - ../../raw/github/wavedrom-wavedrom.md
tags:
  - digital-timing-diagrams
  - wavejson
  - waveql
  - hardware-design
  - register-bitfield-maps
  - logic-schematics
  - vcd-trace-viewer
  - plain-text-diagrams
related:
  - d2lang.com
  - schemdraw.readthedocs.io
  - tt-a1i-archify
product: wavedrom
detail_level: standard
created: 2026-12-02
updated: 2026-12-02
---

WaveDrom is a free, open-source (MIT) rendering engine that turns compact plain-text descriptions into SVG diagrams for digital hardware design: timing diagrams (`signal`), register and bit-field maps (`reg`), and logic schematics (`assign`, rendered by `logidrom`), all written in the WaveJSON format. The site now frames the same visual language across three audiences: humans author the text in Git, EDA tools render deterministic SVGs and live RTL/trace views, and LLMs "generate, query, and review them in pull requests." It matters for this wiki as a long-lived example of a text-first diagram format that is easy for agents to write and diff, alongside general diagram-as-code tools, and it extends to live simulation views through VCDrom (a VCD/FST trace viewer with the WaveQL query language) and RTL Viz (a VS Code Verilog/SystemVerilog schematic viewer).

_All claims below are sourced from ../../raw/web/wavedrom.com.md unless otherwise noted._

## What it does

- **Timing diagrams.** Each lane in the `signal` array maps one character per clock period (`p`/`n` clocks, `0`/`1`, `z`, `x`, `=` and digits 2-9 for colored data beats, `.` to extend a state, `|` for time gaps). Groups, `{}` spacers, `period`/`phase` for DDR-style interfaces, `node` labels with `edge` arrows for causal links, `head`/`foot` cycle counters, and piecewise-linear (`pw`) analog waveforms are supported.
- **Register and bitfield maps.** A declarative `reg` list ordered LSB to MSB documents CSRs/MMIO registers, ISA instruction words (the tutorial notes the official RISC-V specs use these), DMA descriptors, and packet headers. Bit indices and lane splits (`config: {bits: 32, lanes: 2}`) are computed from field widths.
- **Logic schematics.** The `assign` array holds prefix expression trees that `logidrom` lays out on a grid: gates, vector buses, MUXes, arithmetic and comparator boxes, bit-slices, and composable D flip-flop names (`ff[n][e][c|p[n]][r|s[n]]`).
- **Live views.** VCDrom pairs `.vcd`, `.fst`, and `.lst` traces with WaveQL query files, and RTL Viz extracts live `logidrom` schematics from Verilog/SystemVerilog source.
- **Editor.** A live online editor at `wavedrom.com/editor.html` and a standalone desktop editor.

## Key features

- Compact, diff-friendly text sources (WaveJSON, evaluated as a JavaScript expression, so algorithmic waveforms such as Gray counters can be generated with an IIFE).
- Deterministic SVG output; skins for light and dark themes (`default`, `dark`, plus `narrow`, `narrower`, `narrowerer`, `lowkey` for signal diagrams); `default` and `dark` for `reg` and `assign`. (../../raw/github/wavedrom-wavedrom.md)
- Free tools: the VCDrom web app at `wavedrom.live`, which the docs describe as zero-install, WebGL-accelerated, and offline-capable as a PWA, and the free RTL Viz VS Code extension, which bundles a WebAssembly Verilator and can use native Verilator on large SoCs.
- WaveQL: a human-readable text format for signal lists that replaces binary/XML signal-list files, so it can be version-controlled, reviewed, and generated programmatically; the landing page shows queries for `valid/ready` handshakes, CPU pipelines, and flame charts.
- A CLI and an image-server URL scheme for embedding diagrams in Markdown and README files. (../../raw/github/wavedrom-wavedrom.md)

## Architecture

WaveDrom is a JavaScript library whose engine reads WaveJSON, builds each diagram from SVG "bricks" defined in a skin, and emits SVG. The skin mechanism is a template of SVG groups with unique ids, which the engine references when assembling a picture; skins are drawn in an SVG editor such as Inkscape and packed into JS files by `bin/svg2js.js`. (../../raw/github/wavedrom-wavedrom.md)

The repository layout is `lib/` (engine source), `skins/` (generated skin scripts), `unpacked/` (skin SVG sources and a skin README), `bin/` (the `wavedrom` CLI and build helpers), `test/` (mocha tests and `.json5` samples for `signal`, `reg`, and `assign`), and `vue/WaveDrom.vue` (a Vue component). Runtime dependencies are `bit-field` (register diagrams), `logidrom` (schematics), `json5`, `onml`, and `tspan`; Node 20 or later is required for the toolchain. (../../raw/github/wavedrom-wavedrom.md)

## Installation

Browser use needs no install: load `wavedrom.min.js` from jsDelivr or unpkg, set `<body onload="WaveDrom.ProcessAll()">`, and wrap WaveJSON in `<script type="WaveDrom">`. For the CLI, run it with `npx wavedrom` or install globally with `npm install -g wavedrom`. Standalone editor builds for Windows, Linux, and macOS are published as releases on the `wavedrom.github.io` repository. (../../raw/github/wavedrom-wavedrom.md)

VCDrom runs in a browser at `wavedrom.live`, installs as a PWA, or comes as a VS Code extension; RTL Viz is a VS Code extension.

## Example usage

```bash
npx wavedrom --input source.json5 > output.svg
npx wavedrom -i source.json5 | npx @resvg/resvg-js-cli - output.png   # PNG export
```

A minimal timing diagram source, as shown in the repository README: (../../raw/github/wavedrom-wavedrom.md)

```json5
{ signal: [
  { name: "clk",  wave: "p......" },
  { name: "bus",  wave: "x.34.5x", data: "head body tail" },
  { name: "wire", wave: "0.1..0." },
]}
```

The image server also renders a source straight from a URL, for example `https://svg.wavedrom.com/github/<USER>/<REPO>/<BRANCH>/<PATH>/<FILENAME>.json5` embedded as a Markdown image. (../../raw/github/wavedrom-wavedrom.md)

## When to use

- You document hardware interfaces, register maps, instruction encodings, or small datapaths and want the diagrams stored as reviewable text in Git.
- You want an LLM or agent to draft or modify waveform, register, or schematic diagrams, with deterministic SVG rendering rather than free-form drawing.
- You need to inspect simulation traces (VCD/FST) or Verilog/SystemVerilog structure without launching a heavyweight EDA tool.
- Weigh against: it is specialized for digital hardware; general system or architecture diagrams are better served by tools such as [[d2lang.com]], and circuit-schematic drawing from Python by [[schemdraw.readthedocs.io]].

## Maintenance status

Per the GitHub capture on 2026-12-02: about 3,531 stars, 425 forks, JavaScript, MIT license, default branch `trunk`, last push 2026-11-30, and `package.json` at version 3.10.0 (the latest commit message is "3.10.0"). GitHub's "Latest" release label still points at v2.1.2 from 2019-05-28, so releases are tracked through npm and tags rather than GitHub release entries. The repository was created in 2014, has CI and a coverage badge, and its contributing guide asks for an issue-first workflow with tests for bug fixes. A WaveDrom user group (Google Groups) is the listed community channel. (../../raw/github/wavedrom-wavedrom.md)

## Ecosystem

- **Related wiki pages:** [[d2lang.com]] (text-to-diagram language), [[schemdraw.readthedocs.io]] (Python circuit, logic, and timing diagrams), and [[tt-a1i-archify]] (agent skill that generates diagrams from ideas and codebases).
- **Tutorials as docs:** "Hitchhiker's Guide to the WaveDrom" (`signal`), a register guide (`reg`), a logic schematics guide (`assign`), and the VCDrom docs at `wavedrom.live/docs/` (WaveQL, platforms, interface, shortcuts).
- **Companion projects:** `logidrom`, `bit-field`, `wavedrom/vcd-samples` (sample VCD traces), and `wavedrom.github.io` (where the standalone editor releases are published).
- **Embeddings:** the README lists impress.js, ObservableHQ notebooks, Blogger, and MediaWiki integrations, plus the Vue component. (../../raw/github/wavedrom-wavedrom.md)
