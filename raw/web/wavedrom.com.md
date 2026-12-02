# wavedrom.com

## Fetch log
- Inbox URL: https://wavedrom.com/
- Final URL: https://wavedrom.com/
- Fetched: 2026-12-02
- Pages: 6
- Mode: standard
- Note: https://wavedrom.com/llms.txt and /sitemap.xml returned 404 (GitHub Pages not-found); no separate docs site — the tutorials and the VCDrom docs at wavedrom.live serve as docs.
- Companion repo: https://github.com/wavedrom/wavedrom (GitHub button in the landing page header anchor, visible in page HTML; the Jina text capture below drops it) — fetched as companion into raw/github/wavedrom-wavedrom.md.

## Landing page — https://wavedrom.com/
Title: WaveDrom — A Visual Language for Hardware Design

URL Source: https://wavedrom.com/

Markdown Content:
WaveJSON & WaveQL · Human · EDA Tool · LLM

`WaveJSON` and `WaveQL` capture timing protocols, register maps, logic netlists, and simulation views in compact plain-text representations. **Humans** author them in Git, **EDA tools** render deterministic SVGs and live RTL/trace views, and **LLMs** generate, query, and review them in pull requests—closing the loop from specification to live design.

1
[Tutorial · signal](https://wavedrom.com/tutorial.html)

## Timing Diagrams

Specify cycle-by-cycle interface behavior without manual vector drawing. Each lane in the `signal` array maps one character per clock period, keeping multi-signal bus protocols aligned as you insert wait states, pipeline stages, or burst beats.

Group related channels into nested hierarchies, mark discontinuities with `|` time gaps, and anchor `node` labels on exact cycle transitions to draw curved causal `edge` dependencies across clock domains and handshake pairs.

*   **Clocks & Polarity:**`p / n` continuous clocks, `P / N` active-edge markers, `period`&`phase` for DDR interfaces.
*   **Colored Bus Beats:**Digits `2..9` render distinct tinted data envelopes populated sequentially from `data`.
*   **Protocol Annotations:**Nested `['Group', ...]` brackets, `{}` spacers, `head / foot` cycle counters, and `a~>b` spline arrows.

Fig. 1 — AXI4 burst read transaction with address/data channel groups, backpressure stall, color-coded beats, and SLVERR tail.

2
[Tutorial · reg](https://wavedrom.com/tutorial-reg.html)

## Register & Bitfield Maps

Document ISA instruction words, memory-mapped control/status registers (CSRs), DMA descriptors, and network packet headers from a declarative `reg` list ordered from least-significant bit (LSB) to most-significant bit (MSB).

Bit indices, MSB/LSB boundaries, and multi-lane word splits calculate automatically from field widths—eliminating off-by-one bit numbering errors when register layouts evolve during architecture review.

*   **Multi-Lane Word Split:**`config: {bits: 32, lanes: 2}` stacks wide 32-bit or 64-bit words into readable 16-bit rows.
*   **Semantic Color Fills:**`type: 2..7` color-codes control flags, status bits, mux selectors, and reserved `name: 0` spans.
*   **Stacked Attributes:**`attr` accepts strings (`'RW'`, `'W1C'`) or arrays to list decoded enum states beneath each field.

Fig. 2 — 32-bit two-lane DMA channel control register with color-coded field types, access modes, and enumerated attributes.

3
[Tutorial · assign](https://wavedrom.com/tutorial2.html)

## Logic Schematics

Synthesize clean combinational and registered datapath schematics directly from prefix expression trees in the `assign` array. Powered by `logidrom`, netlists route automatically onto a fixed grid with zero manual wire dragging.

Combine IEEE/ANSI distinctive-shape logic gates with multi-bit vector buses, 2:1 multiplexers, arithmetic operators, reduction trees, and edge-triggered D flip-flops to illustrate RTL microarchitecture blocks.

*   **Gates & Datapath Ops:**`& | ^ ~ ~& ~^` logic gates, `+ - *` arithmetic nodes, `^1` reduction, and `MUX` selectors.
*   **Sequential Elements:**`ff / ffe / ffern` D flip-flops with clock wedge, enable (`E`), and active-low reset bubbles.
*   **Ports & Vector Widths:**`{dir: 'in'|'out'}` directional port chevrons and `{width: 8}` thick multi-bit bus routing.

Fig. 3 — 8-bit registered add/subtract/XOR datapath slice (alu_q) and parity/overflow interrupt cone (parity_irq).

4
Live Views · WaveQL & RTL

## Same Visual Language — Driven by Live RTL & Traces

Static specifications define architectural intent; live design views close the loop against implementation. **VCDrom** pairs simulation dumps with [WaveQL](https://wavedrom.live/docs/#what-is-waveql)—a plain-text query language that organizes `.vcd` and `.lst` traces into handshakes, CPU pipelines, and flame charts—while **RTL Viz** turns `logidrom` schematic rendering onto live Verilog and SystemVerilog source.

![Image 1: VCDrom opening VCD traces, editing WaveQL queries, and viewing waveforms live](https://wavedrom.com/images/vcdrom-vscode.gif)

![Image 2: VCDrom logo](https://wavedrom.com/images/vcdrom-logo.png)

Free · Browser & VSCode WaveQL · VCD / LST

### VCDrom — Trace Viewer & WaveQL

Navigate hierarchy, format buses, measure `@time` deltas, and decode `valid/ready` handshakes, CPU pipelines, and flame charts in plain-text [WaveQL](https://wavedrom.live/docs/#what-is-waveql) ([VCD samples →](https://github.com/wavedrom/vcd-samples)):

```
tb dut aclk :clock @120ns.g:req @260ns.c:ack
/(?<valid>arvalid)|(?<ready>arready)|araddr/
/(?<pipe>\w\w)_((?<go>go)|(?<pc>pc))/s
```

![Image 3: RTL Viz in VSCode turning Verilog and SystemVerilog into live interactive RTL schematics](https://wavedrom.com/images/rtlviz-screenshot.gif)

![Image 4: RTL Viz logo](https://wavedrom.com/images/rtlviz-logo.png)

Free · VSCode Verilog / SystemVerilog

### RTL Viz — Live Schematic Viewer

Bundled WebAssembly Verilator extracts live `logidrom` schematics as you save (or uses native Verilator on large SoCs). Click any net in RTL or graph to cross-probe:

```
assign alu_y = op_sel ? (src_a ^ mask) : sum_ab;
assign parity_irq = irq_en & (ovf | (~^(^src_a)));
always_ff @(posedge clk) if (en) alu_q <= alu_y;
```


## Docs — https://wavedrom.com/tutorial.html
Title: Hitchhiker's Guide to the WaveDrom (signal)

URL Source: https://wavedrom.com/tutorial.html

Markdown Content:
Documentation · WaveJSON Guide

Step-by-step reference for authoring digital timing diagrams (signal) and programmatic JavaScript WaveJSON.

1
Timing · Basics

## Signals & States

The signal array defines waveform lanes. Each lane requires a name and a wave string where every character represents one clock period. A dot (.) extends the previous state; 0/1 draw binary levels; z draws high-impedance; x draws unknown; = and digits 2–9 draw colored data segments.

Fig. 1.1 — Single-bit and multi-state signal wave characters.

2
Timing · Clocks

## Clocks & Gating

Clock characters transition twice per cycle: p/n for positive/negative polarity, P/N for edge arrows. Combine clock characters with 0/1 levels to model clock gating.

Fig. 2.1 — Positive/negative clocks, edge markers, and gated clock.

3
Timing · Hierarchy

## Groups, Spacers & Gaps

Group related signals in nested arrays starting with a group label string. Insert an empty object `{}` for a horizontal spacer lane, or `|` inside a wave string for a time gap.

Fig. 3.1 — Hierarchical Master/Slave signal groups with nested control buses.

Fig. 3.2 — Gap markers (|), spacer lane ({}), and data labels.

When using WaveJSON as a protocol or sequencer specification, a single waveform often represents multiple phases, repeatable sub-sequences, or variable-length wait intervals. A top-level `gaps` string places diagram-wide vertical markers across every lane at once—space-separated per cycle using `.` (none), `0 1 2 3 |` (dividers), `[ ] ( ) )( (( ))` (phase/sequence brackets), and `s` (full-height squiggle gap). See [Sekvenco (WaveJSON as executable spec) →](https://observablehq.com/@drom/sekvenco).

Fig. 3.3 — Sequence brackets and full-height squiggle gap via top-level gaps.

4
Timing · Multi-Rate

## Period, Phase & Config

Use period to stretch a lane across multiple base cycles and phase to shift transitions (for example, 0.5 for half-cycle DDR alignment). Use config.hscale to adjust horizontal scaling and head/foot for cycle numbers.

5
Timing · Causality

## Arrows, Edges & Handshakes

Attach single-character node identifiers along a lane via the `node` property, then connect nodes in the `edge` array using spline (`~>`) or straight (`->`) arrow syntax with optional labels.

Fig. 5.1 — Request-to-acknowledge causal arrows with timing labels.

In ready/valid protocols, tracing which cycle actually transfers a beat versus when a sender is stalled quickly turns dense if drawn with arrows alone. Placing `over` and `under` bars directly on the handshake lanes keeps the causal story readable at a glance: `over` marks each active beat from assertion to acceptance with a corner serif at the transfer edge, while `under` flags backpressure stall cycles (digits `1..8` select color, `.` extends, `0` ends). See [ObservableHQ Handshake Annotation notebook →](https://observablehq.com/@drom/handshake-annotation).

Fig. 5.2 — Valid/ready handshake beats (over with transfer serif) and stall cycles (under).

6
Timing · Analog

## Piecewise-Linear (PWL) Waveforms

Pass `['pw', {d: '...'}]` as a lane wave to draw piecewise-linear and smooth analog waveforms using SVG path commands (`M/L/H/V/Q/T/A`) in cycle (X) and logic-level (Y: 0..1) coordinates. See [ObservableHQ PWL notebook →](https://observablehq.com/@drom/piecewise) for more examples.

Fig. 6.1 — Slew-limited transitions, RC exponential charge/discharge, sawtooth ramp, and sine wave.

7
Advanced · Scripting

## Programmatic WaveJSON (JavaScript)

WaveJSON is evaluated as a JavaScript expression. For repetitive or algorithmic waveforms—such as Gray counters, LFSR sequences, or parameterized bus bursts—return a WaveJSON object from an immediately invoked function expression (IIFE).

Fig. 7.1 — 4-bit, 16-cycle Gray code generator written as a JavaScript IIFE.


## Register tutorial — https://wavedrom.com/tutorial-reg.html
Title: WaveDrom Register & Bitfield Maps Tutorial

URL Source: https://wavedrom.com/tutorial-reg.html

Markdown Content:
Documentation · Register & Bitfield Maps (reg)

Author hardware bitfields with the reg array across three primary domains: CSR / MMIO registers, ISA instruction specifications (used throughout the official RISC-V specs), and wire/file packet structures.

1
Use Case 1 · CSR / MMIO

## Control & Status Registers

Peripheral control/status registers (CSRs) and memory-mapped I/O (MMIO) registers list fields from LSB (bit 0) to MSB. Pass an array to `attr` to stack enumerated field values or reset states, and use numeric `0` (or omit `name`) for reserved bits.

Fig. 1.1 — 16-bit peripheral control register with enumerated MODE values and reserved bits.

2
Use Case 2 · ISA Specs

## Instruction Formats & Encodings (RISC-V)

Official RISC-V ISA specifications use WaveDrom `reg` diagrams for three complementary views: (A) individual instruction encodings, (B) stacked instruction formats sharing a common bit ruler, and (C) instruction groups enumerating opcode tables under `funct3 / funct7`. See [Bit-Field Guide →](https://observablehq.com/@drom/wavedrom-bit-field-guide), [RISC-V V Opcodes →](https://observablehq.com/@drom/risc-v-v-opcodes), and [NOP-V →](https://observablehq.com/@drom/nop-v).

3
Use Case 3 · Wire & File Formats

## Packet & Record Structures

Network headers, framing protocols, and binary/ASCII records read left-to-right in transmission order rather than MSB-to-LSB. Set `vflip: true` to place index 0 on the left, and add a `legend` to color-code header, payload, and checksum regions. See [Motorola S-Record notebook →](https://observablehq.com/@drom/motorola-s-record).

Fig. 3.1 — Motorola S-Record frame rendered left-to-right with vflip: true and color legend.

4
Reference · Options & Quirks

## Field Properties & Rendering Options

A few practical quirks to keep in mind: entries in `reg` always start at bit 0 (LSB) unless `vflip: true` is set; omitting `name` draws a shaded reserved box while `name: 0` prints a literal zero; `hflip: true` places lane 0 on top (useful for ascending address offsets like `0x00, 0x04`); and `rotate: -45` prevents narrow 1–2 bit labels from colliding. Explore all combinations in the [Bitfield Testbox →](https://observablehq.com/@drom/bitfield-testbox).

Table 1. Properties for each field entry in the reg array
| Property | Type | Description |
| --- | --- | --- |
| bits | Number | Bit width of the field (listed LSB to MSB unless vflip: true) |
| name | String | Number | Field label; omit name for shaded unused/reserved gap, or pass 0/1 for constant bits |
| attr | String | Array | Annotations below the field (access mode, reset, or stacked enum/opcode rows) |
| type | Number | Color tint index: 2 red, 3 lime, 4 cyan, 5 amber, 6 green, 7 blue (0–1 gray) |
| rotate | Number | Label rotation angle in degrees (e.g. -45 or -90 for narrow 1–2 bit fields) |
| rect | Object | Extra SVG attributes for the field background |

Table 2. Rendering options under config
| Option | Type | Description |
| --- | --- | --- |
| hspace / vspace | Number | Diagram width (default 800) and lane height in px |
| lanes / bits | Integer | Split total bit width across multiple stacked lanes (default 1) |
| compact | Boolean | Stack lanes tightly with shared top bit-index labels |
| hflip / vflip | Boolean | hflip: LSB lane on top; vflip: bit 0 on left (wire/packet byte order) |
| sparse / uneven | Boolean | Draw cage ticks only at field boundaries; handle odd-width last lane |
| trim / offset | Number | Ellipsize long labels (char width px); add integer offset to bit indices |
| legend / label | Object | Top color legend ({Label: type}) and left/right lane labels |
| skin | String | Color skin: default (light) or dark |

Fig. 4.1 — Multi-lane testbox combining hflip, sparse ticks, rotated labels (-45°), trim, shaded gap, lane labels, and legend.


## Logic Schematics Guide (Tutorial Part 2) — https://wavedrom.com/tutorial2.html
Title: WaveDrom Logic Schematics Guide (Tutorial Part 2)

URL Source: https://wavedrom.com/tutorial2.html

Markdown Content:
Documentation · Logic Schematics

## Logic Circuit Diagrams (Part 2)

Describe combinational and sequential RTL schematics using the assign array. Each entry pairs an output net name with a prefix operator tree—covering ANSI/IEC gates, arithmetic, MUXes, bit-slices, bus widths, and D flip-flops—rendered by logidrom.

1
Reference

## Supported Gate Operators

Table 1. Prefix operators for assign expression trees
| Operator | Gate | Inputs |
| --- | --- | --- |
| ~ buf1 | NOT (inverter) / buffer | 1 |
| & | ^ ~& ~| ~^ | ANSI gates: AND, OR, XOR, NAND, NOR, XNOR | 2+ |
| &1 |1 ^1 ~&1 ~|1 ~^1 | 1-input reduction gates (AND/OR/XOR & inverted) | 1 |
| + - * / % | Arithmetic operators (add, sub, mul, div, mod) | 2 |
| eq ne slt sle sgt sge ult ule ugt uge | IEC comparator boxes (==, !=, <, <=, >, >=) | 2 |
| BUF INV AND NAND OR NOR XOR XNOR | IEC rectangular logic boxes | 1–2+ |
| CONCAT case casez casex box | Bus concatenation (}), case mux, generic box | 1+ |
| MUX | 2-to-1 multiplexer (inputs: in0, in1, sel) | 3 |
| [7:0] [3] | Bit-slice label (any operator starting with [) | 1 |
| ff[n][e][c|p[n]][r|s[n]] | D flip-flop (clock edge, enable, sync/async reset/set) | 2–8 |
| = | Inline net label / port wrapper: ['=', {attrs}?, 'net', expr] | 2 |
2
Example

## XOR Gate

Fig. 2.1 — Two-input XOR synthesized from NOT, AND, and OR primitives.

3
Example

## Binary to Gray & Gray to Binary

4
Example

## 74LS688 8-bit Identity Comparator

Fig. 4.1 — 74LS688 comparator with ellipsis (...) shorthand for repeated inputs.

5
Datapath

## Arithmetic, Comparators, Bit-Slices & MUX

Attach an optional attributes object as the second element of any node: `{width: 8}` draws a thick vector bus wire, `{dir: 'in' | 'out'}` draws chevron port boxes, and any operator starting with `[` renders as a bit-slice label.

Fig. 5.1 — 8-bit add/sub datapath with [3:0] bit-slice, eq comparator, MUX, and directional ports.

6
Sequential

## Flip-Flops (DFF), Clock, Enable & Reset/Set

Sequential elements use the composable `ff[n][e][c|p[n]][r|s[n]]` naming grammar. Combine suffixes in order to add a negedge clock bubble, enable pin, synchronous clear/preset, and asynchronous reset/set with active-high or active-low polarity.

Table 2. Composable DFF suffix flags (ff[n][e][c|p[n]][r|s[n]])
| Suffix | Behavior & Added Pins |
| --- | --- |
| ff | Positive-edge D flip-flop (inputs: D, CLK) |
| n | Negative-edge clock (adds clock inversion bubble) |
| e | Clock enable pin E (adds EN input) |
| c / cn | Synchronous clear C (cn = active-low C̅) |
| p / pn | Synchronous preset P + value V (pn = active-low P̅) |
| r / rn | Asynchronous reset R (rn = active-low R̅ bubble) |
| s / sn | Asynchronous set S + INI value (sn = active-low S̅ bubble) |


## WaveDrom Editor — https://wavedrom.com/editor.html
Title: WaveDrom Editor

URL Source: https://wavedrom.com/editor.html

Markdown Content:
{signal: [

 {name: 'clk', wave: 'p.....|...'},

 {name: 'dat', wave: 'x.345x|=.x', data: ['head', 'body', 'tail', 'data']},

 {name: 'req', wave: '0.1..0|1.0'},

 {},

 {name: 'ack', wave: '1.....|01.'}

]}

​


## VCDrom docs — https://wavedrom.live/docs/
Title: VCDrom docs

URL Source: https://wavedrom.live/docs/

Markdown Content:
## What is VCDrom?[#](https://wavedrom.live/docs/#intro/what-is-vcdrom "Link to this section")

**VCDrom** is a lightweight, web-based waveform viewer / analyzer. It displays VCD (Value Change Dump: raw `.vcd` or Brotli-compressed `.vcd.br`) and FST (Fast Signal Trace: `.fst`) files - the standard waveform formats from Verilog/VHDL simulators like Icarus Verilog, Verilator, ModelSim, VCS, and others.

VCDrom is designed for hardware engineers who need to quickly inspect simulation results without launching heavy EDA tools or waiting for license servers.

## Key Features[#](https://wavedrom.live/docs/#intro/key-features "Link to this section")

*   **Zero installation** - runs in any modern browser
*   **No license required** - open source, MIT license
*   **VS Code integration** - view waveforms alongside your RTL code
*   **WaveQL language** - text-based signal configuration (version-controllable)
*   **Fast rendering** - WebGL-accelerated, handles large VCD files
*   **Cross-platform** - Windows, macOS, Linux, tablets
*   **Offline capable** - works without internet (PWA)

## Supported Platforms[#](https://wavedrom.live/docs/#intro/supported-platforms "Link to this section")

| Platform | Description |
| --- | --- |
| **Web Browser** | Chrome, Firefox, Safari, Edge - just open the URL |
| **VS Code Extension** | Install from Marketplace, view VCD alongside Verilog/VHDL |
| **PWA (Progressive Web App)** | Install to desktop/tablet for offline use |

## Try It Now[#](https://wavedrom.live/docs/#intro/try-it-now "Link to this section")

VCDrom is deployed at [**wavedrom.live**](https://wavedrom.live/)

You can load files directly from GitHub via URL parameters:

`https://wavedrom.live/?github=user/repo/branch/path/to/file.vcd.br&github=user/repo/branch/path/to/file.waveql`
[Live example →](https://wavedrom.live/?github=wavedrom/vcd-samples/trunk/Briey/dump1.vcd.br&github=wavedrom/vcd-samples/trunk/Briey/dump.waveql&github=wavedrom/vcd-samples/trunk/Briey/demo.lst)

## Quick Start[#](https://wavedrom.live/docs/#intro/quick-start "Link to this section")

1.   Create a WaveQL file: `my.waveql`
2.   Open the WaveQL file in VCDrom (double-click in VS Code)
3.   Right-click on your VCD file → select **VCD → VCDrom**
4.   Add signals to WaveQL by typing signal names and hierarchy levels
5.   Save WaveQL for future use

## WaveQL - Waveform Query Language[#](https://wavedrom.live/docs/#intro/waveql "Link to this section")

Unlike traditional waveform viewers where signal lists are stored in binary or XML formats, VCDrom uses **WaveQL** - a human-readable text format. This means:

*   Signal lists can be version-controlled (Git)
*   Easy to share and review in code reviews
*   Can be generated programmatically
*   Works with any text editor

## Web Browser

**No installation required.** Open [**wavedrom.live**](https://wavedrom.live/) in any modern browser (Chrome, Edge, Firefox, Safari).

### Loading Files

To view waveforms, you need to load at least one **VCD file** (`.vcd` or `.vcd.br`) and one **WaveQL file** (`.waveql`). The VCD contains the simulation data, while WaveQL defines which signals to display.

There are several ways to load files:

| Method | Description |
| --- | --- |
| **URL Parameters** | Load files directly from GitHub via URL |
| **Drag & Drop** | Drag files from your file manager onto the VCDrom window |
| **File Dialog** | Click the file open button to browse local files |

### Loading from GitHub

Use the `github` URL parameter to load files directly from a GitHub repository:

`https://wavedrom.live/?github=user/repo/branch/path/to/file.vcd.br`
Multiple files can be loaded by repeating the parameter:

`https://wavedrom.live/?github=user/repo/branch/dump.vcd.br&github=user/repo/branch/view.waveql`
[Live example →](https://wavedrom.live/?github=wavedrom/vcd-samples/trunk/Briey/dump1.vcd.br&github=wavedrom/vcd-samples/trunk/Briey/dump.waveql&github=wavedrom/vcd-samples/trunk/Briey/demo.lst)

## PWA (Progressive Web App)

Install VCDrom as a standalone desktop application for offline use:

1.   Open [wavedrom.live](https://wavedrom.live/) in Chrome or Edge
2.   Click the install icon in the address bar (or menu → "Install VCDrom")
3.   VCDrom will appear in your app launcher

Benefits:

*   Works offline
*   Faster startup
*   Separate window (not a browser tab)
*   Desktop/dock icon

## VS Code Extension

🚧 Under construction -- coming soon.

## Interface Overview

VCDrom's interface is built around a **text editor** where each line represents a signal. Waveforms are rendered as a background layer behind the text, creating a unique hybrid UI.

## Main Components

| Component | Description |
| --- | --- |
| **WaveQL Editor** | Text editor where you type signal paths. Each line = one signal lane. |
| **Waveform Display** | WebGL-rendered waveforms shown as background behind text. |
| **Time Ruler** | Horizontal axis showing simulation time with timescale units. |
| **Time Cursor** | Vertical line showing current time position. Click to move. |
| **Terminal** | Interactive terminal for navigating VCD hierarchy and executing commands. |

## Two Cursors

VCDrom has two independent cursors:

*   **Text cursor (caret)** -- standard text editor cursor for editing WaveQL
*   **Time cursor** -- vertical line on waveform, moved by mouse click or keyboard

## Waveform Types

| Signal Type | Display |
| --- | --- |
| **1-bit signals** | High/low waveform (digital) |
| **Multi-bit buses** | Filled regions with value labels (hex/dec/bin) |
| **Analog (real)** | Continuous line plot |

## Signal States

| State | Display | Meaning |
| --- | --- | --- |
| `0` | Low level | Logic low |
| `1` | High level | Logic high |
| `x` | Red/hatched | Unknown |
| `z` | Middle level | High impedance |

## Input Philosophy

VCDrom is designed for fast, intuitive waveform navigation. The interface supports multiple input methods:

*   **Keyboard shortcuts** - for power users who prefer keeping hands on the keyboard
*   **Mouse gestures** - scroll wheel for zoom, drag for region selection
*   **Trackpad gestures** - two-finger scroll and pinch-to-zoom (where supported)
*   **Touchscreen gestures** - swipe and pinch for tablets and mobile devices

All input methods are designed to feel natural and responsive. Zoom operations preserve the point under the cursor, scroll has momentum on touch devices, and keyboard shortcuts use consistent modifier keys across platforms.

## Text Editor Foundation

The VCDrom interface is built on top of a text editor for the **WaveQL** (Wave Query Language). Waveforms and signal transitions are rendered as a background layer behind the text editor lines. Each line of WaveQL code corresponds to a signal displayed in the waveform view.

This architecture provides two types of cursors:

*   **Text cursor (caret)** - standard text editor cursor, moved with arrow keys, used for editing WaveQL
*   **Time cursor** - vertical line on the waveform, positioned by mouse click, shows signal values at that time

### Text Editor Controls

Standard text editor keyboard shortcuts work in VCDrom:

| Action | Shortcut |
| --- | --- |
| Move cursor up/down | ↑ / ↓ |
| Move cursor left/right | ← / → |
| Move to line start/end | Home / End |
| Move to document start/end | Ctrl Home / End |
| Page up/down | Page Up / Page Down |
| Select text | Shift arrow keys |
| Select word | Ctrl Shift← / → |
| Select all | Ctrl A |
| Copy / Cut / Paste | Ctrl C / X / V |
| Undo / Redo | Ctrl Z / Y |
| Find | Ctrl F |
| Insert time marker at text caret (time under the time cursor) | Alt M or Ctrl Alt M |
| Fold / unfold RegEx match lanes at caret | Ctrl Shift[ / ] (Linux/Windows) ⌘⌥[ / ] (macOS) |

Alt M inserts a [time marker](https://wavedrom.live/docs/waveql#time-marker) command such as `@1_500ns` at the text caret, using the time under the time cursor -- the vertical line that follows the mouse pointer (that time is always labeled at the top and bottom of the cursor line, so what you see is what gets inserted). A selection is replaced, which is the way to move an existing marker: select the old `@…` word, move the mouse, press Alt M again. Ctrl Z undoes it. Use Ctrl Alt M if your desktop consumes Alt M. Ctrl M is deliberately not used: Firefox mutes the tab with it.

Mouse and touch gestures in the text editor area:

*   **Click** - position text cursor
*   **Double-click** - select word
*   **Triple-click** - select line
*   **Click + drag** - select text range
*   **Scroll wheel** - scroll signal list vertically

## Keyboard Shortcuts

VCDrom uses Alt as the primary modifier key to avoid conflicts with browser shortcuts. On macOS, ⌥ (Option) produces special characters, so the shortcuts use those characters.

| Action | Linux / Windows | macOS |
| --- | --- | --- |
| Zoom in | Alt= | ⌥= |
| Zoom out | Alt- | ⌥- |
| Fit all (zoom to full) | Alt 0 | ⌥0 |
| Scroll left (past) | Alt, | ⌥, |
| Scroll right (future) | Alt. | ⌥. |
| Jump to beginning | Alt[ | ⌥[ |
| Jump to end | Alt] | ⌥] |
| Next transition | Alt→ | ⌥→ |
| Previous transition | Alt← | ⌥← |
| Toggle edit mode | Alt/ | ⌘/ |
| Toggle terminal | Ctrl` | Ctrl` |
| Close panel | Escape | Escape |

## Mouse Controls

| Action | Mouse gesture | Notes |
| --- | --- | --- |
| Zoom in/out | Ctrl scroll wheel | Zoom centered on cursor position |
| Scroll left/right | Shift scroll wheel | For mice without horizontal scroll |
| Zoom to region | Ctrl drag left→right | Selected region fills viewport |
| Zoom out from region | Ctrl drag right→left | Current viewport fits into selected region |
| Move cursor | Click on waveform | Sets time cursor position |

## Trackpad Gestures

| Gesture | Action | Linux X11 | Linux Wayland | Windows | macOS |
| --- | --- | --- | --- | --- | --- |
| 2-finger horizontal scroll | Pan waveform left/right | ✅ | ✅ | ✅ | ✅ |
| 2-finger vertical scroll | Scroll signal list (editor) | ✅ | ✅ | ✅ | ✅ |
| 2-finger pinch | Zoom in/out | ❌ 1 | ❌ 2 | ✅ | ✅ |

1 Linux X11: Trackpad pinch gestures are not forwarded to browsers by libinput/X11 drivers.  
2 Linux Wayland: Pinch gestures are intercepted by the compositor (KDE/GNOME) for system zoom.

**Workaround for Linux:** Use Ctrl scroll wheel or Ctrl drag for zoom.

## Touchscreen Gestures (Tablet/Mobile)

| Gesture | Action | All platforms |
| --- | --- | --- |
| 1-finger horizontal swipe | Pan waveform with momentum | ✅ |
| 1-finger vertical swipe | Scroll signal list (editor) | ✅ |
| 2-finger pinch | Zoom in/out around center | ✅ |
| Tap | Set cursor position | ✅ |

## Browser Compatibility

| Feature | Chrome/Edge | Firefox | Safari |
| --- | --- | --- | --- |
| Keyboard shortcuts | ✅ | ✅ | ✅ |
| Mouse wheel zoom | ✅ | ✅ | ✅ |
| Ctrl+drag zoom | ✅ | ✅ | ✅ |
| Trackpad scroll | ✅ | ✅ | ✅ |
| Trackpad pinch (Win/macOS) | ✅ | ✅ | ✅ |
| Touch gestures | ✅ | ✅ | ✅ |

## Known Limitations

*   **Linux trackpad pinch:** Not supported due to X11/Wayland limitations. Use Ctrl+wheel or Ctrl+drag instead.
*   **Browser shortcuts conflict:** Some Alt+key combinations are reserved by browsers (Alt+D, Alt+F, etc.). VCDrom uses punctuation keys to avoid conflicts.
*   **VS Code:** Some keyboard shortcuts may conflict with VS Code bindings. The extension uses the same shortcuts as the web version.

## What is WaveQL?

**WaveQL** (Waveform Query Language) is a text-based language for selecting and formatting signals to display in VCDrom. Unlike traditional waveform viewers, the user directly edits the WaveQL file to organize which signals are displayed and how.

## Basic Syntax

WaveQL text can be seen as a sequence of lines. Each line may have signal or other visual elements in the background.

Each line contains zero or more space separated _"words"_. Number of spaces or indentation is not significant.

First each word is matched against the Name in VCD file:

*   Name of a signal at a current hierarchy level
*   Name of a scope (hierarchy level) to enter

Then, it could be one of the commands:

*   Hierarchy navigation `..``...``.`
*   Labels (starts with `:`)
*   Format of data. Type, Radix, precision, etc (starts with `%`)
*   Time marker (starts with `@`)
*   RegEx for querying signal patterns (enclosed in `/` slashes)
*   Line comment `#` (separate word; ignores the rest of the line)
*   Analog plot words (start with `$`), numbers, `'strings'` and `+ - * / drop dup swap over`, see [Analog plots](https://wavedrom.live/docs/#analog)

Anything else is a comment.

The WaveQL editor provides **context-aware syntax highlighting**. It only works when a VCD file is loaded -- the highlighting depends on the current position in the VCD hierarchy.

This contextual highlighting helps quickly identify typos, missing signals, and incorrect hierarchy paths while editing.

Here is an example of WaveQL: ![Image 1: WaveQL basic syntax](https://wavedrom.live/docs/screenshot-waveql-basic.png)

1.   enter the scope `tb` ->`dut`
2.   show signal `clk` and label it as `clock` for future reference 
3.   signal `down_data` and format it as decimal integer `%d`
4.   single bit signal `down_rdy`
5.   enter the scope `fifo` (scope name is in _italic_) 
6.   signal `rd_ptr` (every signal type will have different color) 
7.   signal `wr_ptr`
8.   go one level up in hierarchy 
9.   enter the scope `pipe`
10.   local signal `down_data` (formatted as unsigned hexadecimal by default) 
11.   signal `up_data` in scope `r0`

## Hierarchy Navigation

At every point in WaveQL you are at some hierarchy level. In the beginning it is the "root" scope. When a hierarchy name is encountered, the level changes to the specified scope. Some other commands may change the current level as well.

| Command | Description |
| --- | --- |
| `..` | go one level up in hierarchy |
| `...` | go two levels up in hierarchy |
| `....` ... | each extra dot goes one more level up; stops at the root, so any long chain (`............`) reaches the root |
| `.` | stay in the current scope (do nothing) |

## Labels

If word starts with colon `:` it is a label. The label is a logical name of the signal, that can be used later in the query. Label can be reassigned to another signal.

## Format of data

Format of data is a word that starts with `%` character. It follows one of the following formats:

The default format is `%h` (unsigned hexadecimal) for all data types, except `string` and `JSON` variables which display their values as labels automatically.

Fixed point integer:

```
%[s][bodh][0-9]+
  │    │     │
  │    │     └── Optional length of the signal in bits
  │    └── Radix of the signal: b (binary), o (octal), d (decimal), h (hexadecimal)
  └── Optional sign of the signal
```

Floating point number:

```
%[fFeE](32|64)
  │     │
  │     └── Length of the signal in bits
  └── Format of the signal
```

`f` -- fixed-point notation, `e` -- exponential notation. Uppercase `F` / `E` are accepted and currently render the same as lowercase.

### Character string:

`%c` -- print bitvector signal as a character string (each 8 bits decoded as ASCII character)

Note: VCD `string` variables (declared with `$var string`) render as labels by default. The `%c` format is for displaying binary-encoded ASCII in `reg` or `wire` vectors.

![Image 2: String format](https://wavedrom.live/docs/screenshot-format-string.png)

## Time marker

Time marker is a word that starts with `@` character. It is a fixed reference line stored in the WaveQL text -- unlike the _time cursor_, which is the vertical line that follows the mouse pointer.

Format of time marker:

```
@1_500ns.g:tx_start
 │      │ │ └── Optional name of the marker
 │      │ └── Optional style of the marker: w r o y g c b v
 │      └── Time scale: s ms us ns ps fs
 └── Time value, _ digit separators allowed
```

It will appear as a vertical line on the waveform. Optional style and name can be specified after the time value. Style letters other than `w r o y g c b v` render as `w`. You can have multiple time markers in the same line and on the line with other words. ![Image 3: Time marker](https://wavedrom.live/docs/screenshot-time-marker.png)

Press Alt M to insert a time marker for the time under the time cursor at the text caret. Selecting an existing `@…` word and pressing Alt M again moves that marker.

### Delta measurement

When a line holds two or more time markers, the time difference between each pair of neighboring markers is measured and drawn on that line: a horizontal line between the diamond marks, colored by a gradient between the two marker colors, with the exact time difference labeled on it. If the line is scrolled out of view, the marks become up/down triangles at the edge of the waveform and the measurement follows them.

`clk @1_000ns.g:start @1_350ns.c:stop`
Measurements are per line on purpose: put the markers on the line whose timing you are measuring. Markers on different lines are not paired.

## RegEx

Regular expression is a word that starts and ends with `/` character. It is used to match multiple signals at once. Format of regular expression is JavaScript RegExp syntax. The only allowed flag is `s` (source mode of "pipe/pc/go" and "flame/pc/go" patterns, see below); JavaScript flags such as `g`, `i`, `m` are not supported and turn the word into a comment. RegEx matches names of variables in the current scope only (not nested scopes). RegEx will use empty lines following the RegEx to print the outputs.

Simple RegEx will match set of signals and list them in the order of appearance in the VCD file. It will just match the signals and print them as is.

![Image 4: RegEx example](https://wavedrom.live/docs/screenshot-regex.png)

1.   Regular expression pattern
2.   list of matching signals rendered in empty lines below the RegEx

### Folding RegEx results

A RegEx row with displayed matches has a disclosure control in the left gutter. Select the down chevron to collapse populated match lanes in both the WaveQL editor and waveform view. The RegEx row remains visible and shows a summary such as `… 3 signals`. Select the right chevron to expand the lanes again. Unused empty lines are not folded for ordinary RegEx groups. For a `pipe/pc/go` pipeline pattern, all contiguous empty lines below the pattern are folded because its rendered DIZ rows depend on the current time view. Folding never changes the WaveQL file.

| Action | Linux / Windows | macOS |
| --- | --- | --- |
| Fold RegEx results at caret | Ctrl Shift[ | ⌘⌥[ |
| Unfold RegEx results at caret | Ctrl Shift] | ⌘⌥] |

Fold state lasts for the current editor session. It is independent of text undo/redo and is not saved in the WaveQL file.

More complex RegEx can use "capture groups" to match specific protocol pattern and add transaction markers on top of waveforms.

### "valid" pattern

When one of the signals in the match set is acting as "valid" signal, it can be used to mark transaction boundaries.

![Image 5: RegEx example](https://wavedrom.live/docs/screenshot-regex-valid.png)

[Live example →](https://wavedrom.live/?github=wavedrom/vcd-samples/trunk/bgm434/dump.vcd.br&github=wavedrom/vcd-samples/trunk/bgm434/dump.waveql&view=-150,3,2070)

1.   relevant "clock" signal need to be labeled before using it in the pattern
2.   Regular expression pattern with capture group "valid"
3.   list of matching signals
4.   clock wide "swooshes" on top of the "valid" transactions

### "valid/ready" pattern

When one of the signals in the match set is acting as "valid" signal, and another as "ready" signal, it can be used to mark transaction boundaries. "valid" without "ready" means that the transaction is still in progress (yellow swoosh). "valid" with "ready" means that the transaction is complete (green swoosh).

![Image 6: RegEx valid/ready](https://wavedrom.live/docs/screenshot-regex-valid-ready.png)

[Live example →](https://wavedrom.live/?github=wavedrom/vcd-samples/trunk/bgm434/dump.vcd.br&github=wavedrom/vcd-samples/trunk/bgm434/dump.waveql&view=-150,3,80)

1.   relevant "clock" signal need to be labeled before using it in the pattern
2.   Regular expression pattern with capture groups "valid" and "ready"
3.   list of matching signals
4.   clock wide "swooshes" on top of the "valid" and "valid&ready" transactions

More complex patterns can be added to create custom rendering instead of just listing the signals.

### "pipe/pc/go" pattern

Useful for decoding pipeline traces. The listing file (*.lst) is required. Capture groups "pipe", "pc" and "go" are required. Multiple "pc/go" signal pair with the same "pipe" will be grouped together. PC will be decoded from the listing file and instruction name will be shown instead of the PC value. Resulted view will show pipeline stages and instruction flow inside the pipeline.

![Image 7: RegEx pipe/pc/go](https://wavedrom.live/docs/screenshot-regex-pipe-pc-go.png)

[Live example →](https://wavedrom.live/?github=wavedrom/vcd-samples/trunk/Briey/dump1.vcd.br&github=wavedrom/vcd-samples/trunk/Briey/dump.waveql&github=wavedrom/vcd-samples/trunk/Briey/demo.lst&view=-11000,6)

1.   "clock" signal is labeled ahead of the pattern use
2.   Regular expression pattern with capture groups "pipe", "pc" and "go"
3.   relevant lines from listing file
4.   pipeline stages

#### Source Mode and Tooltips

The pipeline view supports two display modes controlled by an optional `s` suffix on the RegEx:

| WaveQL | Mode | Description |
| --- | --- | --- |
| `/…pipe…pc…go…/` | Compact | Default. Assembly rows only. Hovering an assembly row displays a tooltip with function, file path, line number, and source code. |
| `/…pipe…pc…go…/s` | Source | Assembly rows with interleaved source code rows directly above corresponding instructions. |

In the VS Code extension, hold Ctrl (Windows/Linux) or Cmd (macOS) and click on an assembly or source line to jump directly to the source code file. If the source file was compiled in another directory, configure path prefix mappings using the `vcdrom.sourcePathMap` setting.

### "flame/pc/go" pattern

Useful for profiling: renders a flame chart (call stack over time) from instruction commit "pc/go" signal pairs. The listing file (*.lst) is required. Capture groups "flame", "pc" and "go" are required. Each "flame" capture value is one commit slot of the core; multiple slots (out-of-order / superscalar commit) are processed in natural sort order.

![Image 8: RegEx flame/pc/go](https://wavedrom.live/docs/screenshot-regex-flame-pc-go.png)

```
clock :clock
/(?<flame>wb)_((?<go>go)|(?<pc>pc))/
```

1.   "clock" signal is labeled ahead of the pattern use; "pc" and "go" are sampled at clock posedge
2.   Regular expression pattern with capture groups "flame", "pc" and "go"
3.   blank lines below the pattern host the flame chart

*   x axis is time, aligned with waveforms at every zoom level.
*   Icicle layout: root function on the first blank line, callees cascade downward.
*   Call stack is reconstructed from PC transitions and listing symbols. PCs outside of any symbol are shown as `[unknown]` frames.
*   When the call stack is deeper than the number of blank lines, all levels are squeezed into the available lines (labels hidden).
*   The pattern is foldable; folded pattern shows a compressed preview of the flame chart in its own line.
*   `s` flag (`/…flame…pc…go…/s`) appends `file:line` to labels.
*   Hover shows function name, `file:line`, cycle count and % of the visible window.
*   In the VS Code extension, Ctrl+click (Cmd+click on macOS) on a labeled rectangle jumps to the function definition.

## Analog plots

Any numeric signal -- VCD `real`, a 1-bit wire or a packed bus -- can be drawn as an analog transient waveform. Analog words are _postfix_: they follow the signal, and numbers or strings they need come before them, like in Forth or a calculator.

```
vout $pwl 0 1.8 $ylim

clk
```

A line with an analog word plus the blank lines right after it form **one plot**: here `vout` takes 4 row heights. Add or delete a blank line and the plot grows or shrinks. A comment or any other non-blank line ends the plot.

### Plotting words

| Word | Meaning |
| --- | --- |
| `$pwc` | piecewise constant (hold value until next change); packed bits unsigned |
| `$pwl` | piecewise linear between recorded changes; packed bits unsigned |
| `$spwc` | like `$pwc`, packed bits two's complement signed |
| `$spwl` | like `$pwl`, packed bits two's complement signed |

The `s` prefix only changes how _bits_ are read: `8'h80` is 128 under `$pwc` and -128 under `$spwc`; a signed 1-bit `1` is -1. Native `real` values keep their sign under all four words. X or Z bits and non-finite reals are drawn as red gaps, never as zero. `$pwl` connects recorded changes only: VCD does not store repeated equal samples, so a ramp between two changes may differ from a clock-sampled reconstruction. PWL does not extrapolate after the last change.

### Gain, offset, color, Y limits

| Word | Operands | Meaning |
| --- | --- | --- |
| `$gain` | number | trace value `y = gain * value + offset`; default 1 |
| `$offset` | number | added after gain; default 0 |
| `$color` | 'string' | `'cyan' 'orange' 'yellow' 'green' 'violet' 'red' 'blue' 'magenta' 'white' 'gray'` or `'#rgb'` / `'#rrggbb'` |
| `$ylim` | low high | fixed Y limits of the whole plot |
| `$auto` |  | autoscale over all loaded data (default) |

Several signals on one line overlay in one plot with shared Y limits. The same signal can be plotted twice with different interpretations:

```
code $pwc 'cyan' $color code $spwc 'orange' $color

vref $pwl dac_code $pwc 1m $gain -512m $offset -0.6 0.6 $ylim
```

Numbers accept SPICE suffixes `t g meg k m u n p f`, case-insensitive: **`M` is milli, `MEG` is mega**. `1mV` is not a number.

### Scalar math

Numbers go onto a small per-line stack. `+ - * /` and `drop dup swap over` work on it, e.g. LSB weight and symmetric limits:

```
dac_code $spwc 1.8 4096 / $gain 0.9 dup 0 swap - swap $ylim
```

`1.8 4096 /` leaves 0.00044 for `$gain`; `0.9 dup 0 swap - swap` leaves `-0.9 0.9` for `$ylim`. The stack is cleared at the end of every line. Errors (missing operand, division by zero, `1 0 $ylim`) underline the word in red and leave the rest of the line working. VCD names always win: a signal named `dup` is a signal.

### Reading a plot

*   Y limits are printed at the right end of the plot; taller plots get intermediate ticks.
*   Hover anywhere in a plot to see, at the time cursor, each trace's exact decoded value (full-precision integers even beyond 2 53), calibrated value, interpolated PWL value, gaps, and all diagnostics of the line.
*   The fold button (`⌄`) collapses a multi-row plot to a compact one-row preview.
*   Old `%sd_step`-style formats are rejected with a hint to use `$spwc` etc.

## Autocomplete

Press Alt C (Option C on macOS) to complete the word at the text caret. Ctrl Space works too where the browser does not reserve it (Brave and macOS input switching do). Suggestions never open automatically.

Suggestions come from the current scope only: child scopes and signals at the point of the caret, plus WaveQL syntax: navigation (`.. ... .`), data formats, labels (`:clock` and labels defined above), time marker units and styles, analog words (type `$`) and stack words. On an analog line the footer shows the operand stack and the current trace interpretation, e.g. `stack 0.001 'cyan' (2); data $spwl 8-bit signed`. Real signal names win over commands with the same spelling (a shadowed command is crossed out). Inside a `#` comment there are no suggestions. RegEx bodies are not completed yet.

Exact and prefix matches come first, then names containing the typed text, then fuzzy matches with skipped characters (`mcc` finds `main_cpu_core`). Ranking is deterministic; there is no usage history. Very large scopes (more than 10000 names) show prefix matches only.

| Key | Popup action |
| --- | --- |
| Up / Down, PageUp / PageDown | select suggestion |
| Tab | accept selected suggestion (indents when there is none) |
| Enter | accept selected suggestion; inserts a newline if typing replaced the selected item |
| Escape | close without changes |
| Left / Right / Home / End | close and move caret |
| Mouse click | accept clicked suggestion |

Accepting replaces the whole word under the caret (including any text after the caret) and is a single undo step, separate from typing before and after it.

## What is VCD?

**VCD** (Value Change Dump) is a standard file format for storing digital simulation waveform data. Defined in **IEEE 1364-2001** (Verilog standard, Annex K), VCD has become the de-facto interchange format for waveform data across EDA tools.

VCD files are human-readable ASCII text, making them easy to inspect, version control, and process with standard text tools. They record signal value changes over simulation time, rather than sampling at fixed intervals -- making them efficient for sparse data.

## Standard Data Types

The IEEE 1364 VCD standard defines these variable types:

| Type | Description | Values |
| --- | --- | --- |
| `wire` | Net type (combinational) | 0, 1, x, z |
| `reg` | Register type (sequential) | 0, 1, x, z |
| `integer` | 32-bit signed integer | binary vector |
| `real` | 64-bit floating point | decimal number |
| `parameter` | Constant value | any |
| `event` | Named event trigger | 1 (triggered) |

### 4-State Logic

Standard Verilog uses 4-state logic for each bit:

*   `0` -- Logic low
*   `1` -- Logic high
*   `x` / `X` -- Unknown (uninitialized, conflict)
*   `z` / `Z` -- High impedance (tri-state)

## Extended Data Types

Many simulators extend VCD with additional types not in the original standard:

### SystemVerilog Extensions

| Type | Description |
| --- | --- |
| `logic` | 4-state type (replaces reg/wire distinction) |
| `bit` | 2-state type (0, 1 only -- faster simulation) |
| `byte` | 8-bit signed integer |
| `shortint` | 16-bit signed integer |
| `int` | 32-bit signed integer |
| `longint` | 64-bit signed integer |
| `string` | Dynamic string |

### VHDL 9-State Logic (std_logic)

VHDL simulators (GHDL, NVC, ModelSim) may export 9-state IEEE 1164 values:

| Value | Meaning |
| --- | --- |
| `U` | Uninitialized |
| `X` | Forcing Unknown |
| `0` | Forcing 0 |
| `1` | Forcing 1 |
| `Z` | High Impedance |
| `W` | Weak Unknown |
| `L` | Weak 0 |
| `H` | Weak 1 |
| `-` | Don't Care |

### VHDL to VCD Type Mapping

GHDL and NVC map VHDL types to VCD as follows:

| VHDL Type | GHDL | NVC | Notes |
| --- | --- | --- | --- |
| `bit` | `reg` | `reg` | Single bit, 2-state |
| `bit_vector` | `reg [N:0]` | `reg [N:0]` | Vector of bits |
| `std_logic` | `reg` | `reg` | 9-state → 4-state |
| `std_logic_vector` | `reg [N:0]` | `reg [N:0]` | Vector of std_logic |
| `std_ulogic` | `reg` | `reg` | Unresolved logic |
| `std_ulogic_vector` | `reg [N:0]` | `reg [N:0]` | Vector of std_ulogic |
| `boolean` | `reg` | `reg` | true→1, false→0 |
| `integer` | `integer` | `integer` | 32-bit signed |
| `natural` | `integer` | `integer` | Non-negative integer |
| `positive` | `integer` | `integer` | Positive integer |
| `real` | `real` | `real` | 64-bit floating point |
| `time` | `integer` | `time` | Simulation time |
| `character` | `reg [7:0]` | `reg [7:0]` | ASCII character |
| `string` | `reg [N:0]` | -- | Array of characters |
| `enum` | `reg [N:0]` | `reg [N:0]` | Encoded as binary |
| `record` | -- | flattened | NVC flattens fields |
| `array` | -- | per-element | NVC dumps each element |

**9-state to 4-state mapping:**

| VHDL | VCD | Reason |
| --- | --- | --- |
| `U` | `x` | Uninitialized → Unknown |
| `X` | `x` | Unknown |
| `0` | `0` | Logic 0 |
| `1` | `1` | Logic 1 |
| `Z` | `z` | High impedance |
| `W` | `x` | Weak unknown → Unknown |
| `L` | `0` | Weak 0 → 0 |
| `H` | `1` | Weak 1 → 1 |
| `-` | `x` | Don't care → Unknown |

### String Variables

VCDrom supports string variables, commonly used by GHDL (with `--vcd-enums`) and GTKWave-compatible tools. This is useful for displaying FSM state names, transaction types, or any textual annotations.

```
$var string 0 ! state_name $end
...
#0
sIDLE !
#100
sRUNNING !
#200
sCOMPLETE !
```

The `s` or `S` prefix indicates a string value change. String signals render with a cyan background and display the text directly as a label.

### JSON Events

VCDrom supports embedding structured JSON data as signal values. This enables rich annotations, transaction-level data, and custom metadata. JSON need to be serialized as spaceless string.

```
$var event 1 ! transaction $end
...
#1000
j{"type":"read","addr":"0x1000","data":"0xDEADBEEF"} !
```

## Simulators with VCD Support

VCD is supported by virtually all digital simulation tools:

### Open Source

*   **Verilator** -- Fast cycle-accurate simulator, C++/SystemC
*   **Icarus Verilog** -- Popular open-source Verilog simulator
*   **GHDL** -- Open-source VHDL simulator
*   **NVC** -- VHDL simulator with LLVM backend

### Commercial

*   **Synopsys VCS** -- Industry-standard Verilog/SystemVerilog simulator
*   **Cadence Xcelium (xmsim)** -- Multi-language simulator
*   **Siemens QuestaSim** -- Advanced verification platform
*   **Siemens ModelSim** -- Widely-used HDL simulator
*   **Aldec Riviera-PRO** -- Mixed-language simulator
*   **Xilinx Vivado (xsim)** -- FPGA simulation
*   **Intel Quartus** -- FPGA simulation and analysis

## Other VCD Sources

VCD is not limited to HDL simulation:

*   **Logic Analyzers** -- Saleae, Sigrok, PulseView export to VCD
*   **FPGA Debug** -- Xilinx ILA, Intel SignalTap can export VCD
*   **Analog Simulators** -- SPICE tools (ngspice, Xyce) can export digital signals
*   **Protocol Analyzers** -- USB, I2C, SPI analyzers
*   **Software Traces** -- Execution traces, performance counters
*   **GTKWave Analyzer** -- Can generate VCD from various sources
*   **SystemC** -- sc_trace generates VCD output

## VCD File Structure

A VCD file consists of two main sections:

```
$date Mon Jan 1 00:00:00 2024 $end
$version VCDrom 1.0 $end
$timescale 1ns $end
$scope module testbench $end
  $var wire 1 ! clk $end
  $var wire 8 # data [7:0] $end
$upscope $end
$enddefinitions $end
```

### Value Changes Section

```
#0
0!
b00000000 #
#100
1!
#200
0!
b10101010 #
```

Each `#<time>` marks a simulation timestamp. Value changes follow, with the signal identifier at the end.

## Brotli Compression (.vcd.br)

VCDrom supports **Brotli-compressed VCD files** with `.vcd.br` extension. This is the recommended format for large traces:

*   **~100x smaller** -- typical compression ratio for VCD files
*   **Works everywhere** -- URL, file picker, drag & drop
*   **GitHub friendly** -- 100 MiB limit can store much longer traces
*   **All browsers** -- Brotli decompression is built into modern browsers

### Compress Existing VCD

`brotli -q 9 dump.vcd -o dump.vcd.br`
### Stream Compression (No VCD on Disk)

Compress while simulator is running -- the VCD file is never created on disk:

```
# One-time setup: create a named pipe
mkfifo dump.vcd

# Every simulation run:
brotli -q 9 < dump.vcd > dump.vcd.br &
my-simulator --trace=dump.vcd
```

The simulator writes to the pipe, `brotli` reads and compresses in real-time.

## FST Format (.fst)

VCDrom natively parses **FST (Fast Signal Trace)** binary waveform files directly inside its WebAssembly engine, without converting to VCD text. FST files are typically 10–100x smaller than raw VCD and organize value changes in compressed per-signal blocks.

*   **Supported blocks** -- `HDR`, `GEOM`, `HIER` (gzip/zlib), `HIER_LZ4`, `HIER_LZ4DUO`, `VCDATA`, `VCDATA_DYN_ALIAS`, `VCDATA_DYN_ALIAS2`, and whole-file gzip `ZWRAPPER` (used by GHDL and Synopsys VCS)
*   **Supported compression** -- LZ4, zlib/DEFLATE/gzip, and FastLZ (all decoded natively in WASM)
*   **Supported signal types** -- 1-bit (2/4/9-state), multi-bit vectors, IEEE 754 `real`, variable-length `string`, static & dynamic aliases
*   **Works everywhere** -- drag & drop, file picker, URL query (`?local=dump.fst`), HTTP `Range` requests for large files, PWA, and VS Code extension

### Generating FST from Simulators

```
# Verilator
verilator --cc --exe --build --trace-fst top.sv sim_main.cpp

# Icarus Verilog
iverilog -o sim top.v
vvp sim -fst

# GHDL
ghdl -r tb --fst=dump.fst

# Convert existing VCD to FST (GTKWave utility)
vcd2fst dump.vcd dump.fst
```

## VCDrom CLI

`vcdrom-cli` is a command-line tool that serves VCD waveform files to the browser. View waveforms locally or remotely, including real-time streaming from running simulations.

## Installation

`npm install -g vcdrom`
## Quick Start

### 1. Start the Server

```
# Start server in current directory
vcdrom server start

# Or specify work directory
vcdrom server start -w /path/to/project
```

Server starts on `http://127.0.0.1:8080` or next available port by default. Use `-p PORT` for custom port.

### 2. Open in Browser

```
# Navigate to server URL with file path
http://127.0.0.1:8080/?local=trace.vcd
```

## URL Format

VCDrom uses URL query string to specify which file to load:

`http://<host>:<port>/?local=<path-to-file>`
The path is relative to the server's work directory (specified with `-w`, defaults to current directory).

### Examples

```
# Server started with: vcdrom server start -w /home/user/project

# View file at /home/user/project/trace.vcd
http://127.0.0.1:8080/?local=trace.vcd

# View file at /home/user/project/build/sim.vcd
http://127.0.0.1:8080/?local=build/sim.vcd

# Remote access (from another machine)
http://192.168.1.100:8080/?local=sim/test.vcd
```

## Remote Access

Run VCDrom server on your simulation machine and view waveforms from any browser.

### Via SSH Tunnel (Recommended)

SSH tunneling is secure and works through firewalls:

```
# 1. On remote machine: find available port
ssh user@remote-server
vcdrom findport
# Output: 8080 (or next available port)

# 2. On local machine: create SSH tunnel
ssh -L 8080:localhost:8080 user@remote-server

# 3. On remote machine (in SSH session): start server
vcdrom server start -w /path/to/sim_results -p 8080

# 4. On local machine: open in browser
http://127.0.0.1:8080/?local=test.vcd
```

The `findport` command finds the first available port starting from 8080.

### Direct Access (Local Network)

If the remote machine is accessible on your network:

```
# On remote machine
vcdrom server start -w /home/user/sim_results -p 8080

# On local machine: open in browser
http://<server-ip>:8080/?local=test.vcd
```

This is useful for:

*   Viewing simulation results from a remote compute server
*   Sharing waveforms with team members
*   Live streaming from a simulation running on a different machine

## Live FIFO Streaming

View waveforms **in real-time** as your simulator runs. The simulator writes to a named pipe (FIFO), and VCDrom displays waveforms live.

### Setup on Server

```
# 1. Create a FIFO in your project directory
cd /home/user/project
mkfifo sim.vcd

# 2. Start VCDrom server
vcdrom server start -w /home/user/project -p 8080
```

### Connect from Browser

```
# Local machine
http://127.0.0.1:8080/?local=sim.vcd

# Remote machine
http://192.168.1.100:8080/?local=sim.vcd
```

Browser shows ⬜ gray square -- waiting for simulator to start.

### Run Simulator

```
# Verilator
./obj_dir/Vtop +trace -trace sim.vcd

# Icarus Verilog
vvp a.out -vcd sim.vcd

# GHDL
ghdl -r testbench --vcd=sim.vcd

# Synopsys VCS
./simv +vcd+sim.vcd
```

Browser shows 🔴 pulsing red circle -- streaming data, waveforms appear live.

### Simulation Ends

Indicator returns to ⬜ gray square. Rerun simulator to see new data.

## Live Status Indicators

| Indicator | State | Description |
| --- | --- | --- |
| ⬜ | Waiting / Ended | Gray square -- FIFO ready, waiting for simulator |
| 🔴 | Streaming | Pulsing red circle -- receiving live data |
|  | Late Join | Red glowing square -- joined mid-stream, waiting for restart |

The indicator animates smoothly between states (square ↔ circle transition).

## Multi-Client Access

Multiple browsers can connect to the same FIFO simultaneously. The server broadcasts data to all connected clients.

### Late Join Situation

If you connect while a simulation is already running, you'll see a **red glowing indicator** with a dramatic message.

This means you joined mid-stream and would receive corrupted partial VCD data. VCDrom protects you by waiting for the next simulation run. When the current simulation ends and a new one starts, you'll automatically receive fresh, valid data.

## Iterative Development Workflow

VCDrom preserves your view when simulation restarts:

1.   Open FIFO in browser → ⬜ gray square
2.   Run simulation → 🔴 pulsing circle, waveforms stream in
3.   Simulation ends → ⬜ back to gray square
4.   Zoom to area of interest, fix bug in RTL
5.   Rerun simulation → VCDrom resets, keeps zoom and scroll
6.   Same region shows new simulation data

No need to re-navigate -- see your changes immediately in the same view.

## File Types

| Extension | Description |
| --- | --- |
| `.vcd` | Standard VCD waveform file |
| `.vcd.br` | Brotli-compressed VCD (use for large files) |
| `.vcd` (FIFO) | Named pipe for live streaming |

## VS Code Extension (drom.vcdrom)

The VCDrom extension integrates the waveform viewer and interactive WaveQL editor directly into VS Code, allowing you to correlate waveforms with Verilog, VHDL, and assembly listings inside your IDE.

## Installation

1.   Open VS Code.
2.   Open the Extensions view: Ctrl Shift X (or ⌘⇧X on macOS).
3.   Search for **"VCDrom"** (extension ID: `drom.vcdrom`).
4.   Click **Install**.

Registry pages: [Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=drom.vcdrom) · [Open VSX](https://open-vsx.org/extension/drom/vcdrom) (VSCodium, Cursor, and other Open VSX clients).

## Workflows & Pairing

VCDrom supports both WaveQL-first and VCD-first workflows:

| Workflow | Steps |
| --- | --- |
| **WaveQL-First** | Open or create `foo.waveql`. VCDrom automatically auto-discovers sibling `foo.fst`, `foo.vcd.br`, `foo.vcd`, and `foo.lst` files in the same directory. |
| **VCD-First** | Right-click `foo.fst`, `foo.vcd`, or `foo.vcd.br` in the Explorer → select **VCDrom: Open VCD**. VCDrom opens or creates `foo.waveql` and attaches the waveform. |

## Contributed Commands

| Command | Title | Purpose |
| --- | --- | --- |
| `vcdrom.openVcd` | VCDrom: Open VCD | VCD-first file pairing workflow |
| `vcdrom.attachVcd` | VCDrom: Attach VCD to Active WaveQL | Attach/replace VCD waveform in active editor |
| `vcdrom.attachLst` | VCDrom: Attach Listing to Active WaveQL | Attach disassembly or simulation listing |
| `vcdrom.openTerminal` | VCDrom: Open Terminal | Open VCDrom shell in VS Code terminal panel |
| `vcdrom.showLogs` | VCDrom: Show Logs | Reveal VCDrom output channel diagnostics |
| `vcdrom.reloadView` | VCDrom: Reload View | Resynchronize and reload active webview |

## Cross-Origin Isolation (COI)

VCDrom's WebAssembly parser relies on shared memory (`SharedArrayBuffer`) for instant, zero-copy waveform rendering.

*   **VS Code Desktop** (Linux, Windows, macOS): Not isolated by default. Start VS Code from a terminal with `code --enable-coi`. The flag is command-line only (it cannot be set in `argv.json` or settings) and applies to all webviews, so other extensions' webviews that load remote resources may be affected.
*   **VS Code for Web (vscode.dev / github.dev)**: Open with the `?coi` URL parameter (e.g. `https://vscode.dev/?coi`). An in-editor banner offers a one-click relaunch when missing.

Without isolation VCDrom shows a diagnostic instead of loading the waveform. A fallback for non-isolated hosts is planned.

