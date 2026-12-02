---
type: source
category: "Design & UI generation"
source_url: https://schemdraw.readthedocs.io/
tags:
  - circuit-schematics
  - python-diagram-library
  - chained-method-api
  - svg-backend
  - matplotlib-backend
  - flowcharts
  - timing-diagrams
  - custom-elements
related:
  - tt-a1i-archify
  - d2lang.com
  - wavedrom.com
product: schemdraw
detail_level: standard
created: 2026-12-02
updated: 2026-12-02
---

Schemdraw is a Python package (documented here at v0.23, released 2026-05-29, MIT-licensed, Python 3.9+) for producing high-quality electrical circuit schematic diagrams from code. Circuit elements are added one at a time, "similar to how you might draw them by hand," using chained Python methods, and each new element starts where the previous one ended. Beyond analog circuits the library also draws digital logic, timing and bit-field diagrams, signal-processing blocks, pictorial breadboard layouts, and flowcharts/state diagrams. It matters for this wiki as a deterministic, scriptable diagram-as-code tool that coding agents can drive from plain Python, in the same family as text-to-diagram DSLs such as [[d2lang.com]] and agent-generated diagram skills such as [[tt-a1i-archify]].

_All claims below are sourced from ../../raw/web/schemdraw.readthedocs.io.md unless otherwise noted._

## What it does

Schemdraw turns Python statements into a schematic image. A `schemdraw.Drawing` is used as a context manager, and any `schemdraw.elements.Element` instances created inside the `with` block are added to it. The drawing keeps a current position and direction, so by default the next element begins at the end of the previous one and continues the same way. For example, `elm.Resistor().right().label('1Ω')` followed by `elm.Capacitor().down().label('10μF')` builds a connected loop. The drawing is displayed and optionally saved when the block exits: in Jupyter it renders inline, and in a plain script it opens a pop-up window unless `show=False` is passed. The docs state a general design rule: parameters that control **what** is drawn go to the element constructor (for example `Capacitor(polar=True)`), while parameters that control **how** it is drawn are chained methods (for example `.color('red')`).

## Key features

- **Large element library.** Circuit Elements covers basic two- and single-terminal parts, switches, audio elements, operational amplifiers, transistors, vacuum tubes, cables, transformers, integrated circuits (multiplexers, seven-segment displays, DIP and predefined ICs), connectors (headers, D-Sub, data busses, outlets), and compound elements (optocoupler, relay, Wheatstone bridge, rectifier, two-ports).
- **Digital logic and timing.** A logic parser, truth tables, Karnaugh maps, timing diagrams, and bit-field register diagrams (the v0.23 changelog adds BitField diagrams compatible with WaveDROM syntax).
- **Other diagram types.** Signal-processing blocks, image-based elements, pictorial elements (breadboard, resistors, DIP packages, Fritzing part files), and flowcharts/state diagrams with Arc2, ArcZ/ArcN, Arc3 and ArcLoop connectors plus `Decision` branches.
- **Labels with math.** `.label()` accepts Unicode (`1μF`, `1MΩ`), LaTeX-style math (`$v = \frac{1}{C} \int i dt$`), positions by side or anchor name, offsets, rotation, fonts, and color; lists of strings are spaced along an element for +/− and name labels.
- **Two rendering backends** (see Architecture) and output to svg, eps, png, pdf, and jpg (Matplotlib) or svg (SVG backend); `get_imagedata()` returns raw bytes for embedding in GUI or web apps.
- **Gallery.** A Circuit Gallery of analog, opamp, digital-logic, timing, solid-state, IC, signal-processing, pictorial, and flowcharting examples, plus a styles gallery.
- **Extensibility.** Elements can be grouped (`ElementDrawing`, `ElementCompound`) or defined from scratch by subclassing `Element`/`Element2Term` and appending `Segment` primitives.

## Architecture and concepts

- **Drawing state.** `Drawing.here` holds the current (x, y) and `Drawing.theta` the direction. `Drawing.hold()`/`push()`/`pop()` save and restore the state; `move()` and `move_from()` change position. Dimensions are in drawing units (a resistor's zig-zag is 1 unit; with default leads it is 3 units), adjustable with `d.config(unit=...)`.
- **Anchors.** Every element has named anchor points (a BJT has `base`, `emitter`, `collector`; two-terminal elements have `start`, `center`, `end`; flowchart symbols have 16 compass anchors plus `center`). Anchors become attributes on the placed element (`Q.base` or `Q['base']`) and drive placement via `.at()`, `.anchor()`, `.drop()`, `.to()`, `.tox()`/`.toy()` (close a loop without exact lengths), and `.length()`.
- **Two-terminal elements** subclass `Element2Term` and can stretch to fill a given length; lead extensions are added by the engine, so a custom subclass defines only the body.
- **Backends.** The default Matplotlib backend draws on a Matplotlib axis (and can target an existing Axis via the `canvas` parameter); text is rendered as lines and arcs unless `svg.fonttype` is set to `none`. The SVG backend (`schemdraw.use('svg')` or `Drawing(canvas='svg')`) needs no Matplotlib/NumPy, is described as 4-10x faster, and supports basic math text (full LaTeX with optional `ziamath` and `latex2mathml`) and searchable-text SVG via `schemdraw.svgconfig.text = 'text'`.
- **Element internals.** Custom elements use element coordinates starting at (0, 0) drawn left to right; the engine rotates and translates them. Segment types include `Segment`, `SegmentPoly`, `SegmentCircle`, and `SegmentArc`.

## Main APIs

- `schemdraw.Drawing(show=, file=, canvas=, fontsize=, unit=)`, with `d.add()` / `d += elm.X()`, `d.draw()`, `d.save('my_circuit.svg')`, `d.get_imagedata('svg')`, `d.config()`, `d.hold()`, `d.push()`/`d.pop()`, `d.move()`.
- `schemdraw.elements as elm`: element classes such as `Resistor`, `Capacitor`, `Diode`, `SourceV`, `SourceSin`, `Opamp`, `BjtNpn`, `Line`, `Dot`, `Ground`, `Label`, `ElementDrawing`.
- Chained element methods: `up()`, `down()`, `left()`, `right()`, `theta()`, `label()`, `color()`, `at()`, `anchor()`, `drop()`, `hold()`, `to()`, `tox()`/`toy()`, `length()`, `scale()`.
- `schemdraw.flow` for flowchart blocks (`Terminal`, `Process`, `Decision`, `State`, `Arrow`, `Arc2`/`ArcZ`/`ArcN`/`Arc3`/`ArcLoop`), and `schemdraw.elements.compound.ElementCompound` for composed parts.
- Install: `pip install schemdraw`, with extras `schemdraw[matplotlib]` and `schemdraw[svgmath]`.

## When to use

Use Schemdraw when a Python workflow (script, notebook, report generator, or an agent writing code) needs reproducible, publication-quality electronics diagrams, logic/timing figures, or simple flowcharts drawn by exact placement rather than auto-layout. Choose the SVG backend for fast, dependency-light output or bundling; choose the Matplotlib backend to post-process figures or save PNG/PDF directly. It is a poor fit if you need automatic graph layout for large software-architecture diagrams (flowchart block sizes must be set manually with `w`, `h`, or `r`), or a non-Python toolchain.

## Ecosystem

The source is hosted at `github.com/cdelker/schemdraw` (issue tracker and discussions there; referenced only from the Development page, so no companion repo capture was made). Contributions are welcomed for new circuit elements, non-electrical component libraries (process flow diagrams are named as a desired addition), and gallery examples; all contributions are included under the MIT license, and the docs state that code, documentation, or issues generated by an LLM or chatbot will not be accepted at this time. The author also sells a "Schemdraw Examples Pack" via buymeacoffee.com. The change log shows steady releases (v0.20 2025-03-08, v0.21 2025-07-27, v0.22 2025-11-30, v0.23 2026-05-29). Other tools for generating diagrams from text or by agent are covered in [[d2lang.com]] and [[tt-a1i-archify]].
