---
type: source
category: "Media, voice & content"
source_url: https://github.com/ManimCommunity/manim
tags:
  - mathematical-animation
  - explanatory-video
  - python-scene-api
  - mobject-animation-scene
  - 3blue1brown
  - cairo-opengl-renderers
  - jupyter-magic
  - community-fork
related:
  - remotion-dev-remotion
product: manim
detail_level: standard
created: 2026-12-02
updated: 2026-12-02
---

Manim Community (ManimCE) is a community-maintained Python animation engine for explanatory math videos (about 43.3k stars, MIT, latest release v0.22.1). It was forked from Grant Sanderson's `3b1b/manim`, the tool behind the 3Blue1Brown videos, and the README recommends this version for its continued development, improved documentation, and more active community maintenance. You describe a video as Python code (a `Scene` that adds mathematical objects and plays animations on them), and the `manim` CLI renders it to video. It matters to this wiki as the code-first video option for explanatory and educational content, a Python counterpart to the React-based [[remotion-dev-remotion]]; because a whole video is plain Python code, it is also a format that coding agents can write and revise like any other source file.

_All claims below are sourced from ../../raw/github/ManimCommunity-manim.md unless otherwise noted._

## What it does

Manim is "an animation engine for explanatory math videos" used "to create precise animations programmatically". The building-blocks tutorial explains that it gives you three concepts to orchestrate: the **mobject** (mathematical object, the base class of everything displayable, such as `Circle`, `Arrow`, `Axes`, or `BarChart`), the **animation** (for example `Create`, `Transform`, `FadeOut`), and the **scene** (the container whose `construct()` method holds the script). Most displayed objects are `VMobject`s, vectorized mobjects drawn with vector graphics. Anything displayable is a mobject, even when it is not mathematical.

The README warns that there are several versions of Manim and that the install instructions apply only to the community edition; following them for `3b1b/manim`, or the reverse, will cause problems. It points readers who want to study how 3Blue1Brown makes videos to Grant Sanderson's own repository.

## Installation

The README sends users to the documentation for per-OS instructions, since Manim needs system dependencies installed first. The installation docs list four routes: `pip install manim` (recommended, with a uv-based local guide), conda, Docker (`manimcommunity/manim` on Docker Hub), and interactive Jupyter notebooks via Binder or Google Colab (`try.manim.community`). The package requires Python 3.11 or newer. Optional extras in `pyproject.toml` are `gui` (`dearpygui`), `jupyterlab`, and `typst`. Core dependencies include `pycairo`, `manimpango`, `moderngl`, `moderngl-window`, `numpy`, `scipy`, `av`, `networkx`, `svgelements`, and `skia-pathops`. The CLI is installed as both `manim` and `manimce`. Contributors are asked to use `uv`.

## Key features

- **Programmatic scene API.** Python classes for geometry, graphs and graphing, matrices, tables, text, SVG, 3D, vector fields, and value trackers under `manim/mobject/`, with animation families (creation, fading, growing, indication, movement, rotation, transform, composition, speed modifiers, updaters) under `manim/animation/`.
- **Two renderers.** `manim/renderer/` contains `cairo` and `opengl` renderers behind a shared protocol.
- **CLI flags.** `-p` previews the result, `-ql` renders at low quality for speed, `-s` shows only the final frame, `-n <number>` skips to the n-th animation, and `-f` opens the file location.
- **Jupyter integration.** A `%%manim` IPython magic works in JupyterLab and classic notebooks.
- **Guides.** The docs include tutorials (quickstart, output and config, building blocks) and guides on adding voiceovers, cameras, configuration, text, and a deep dive; the repo also lists a plugins page for community extensions.
- **Docker image and online playground** for trying it without a local install.

## Architecture

The repo has a `manim/` package, Sphinx docs under `docs/source`, `example_scenes/` (`basic.py`, `opengl.py`, `customtex.py`, `advanced_tex_fonts.py`, a `manim.cfg`, and a Jupyter notebook), `tests/`, `benchmarks/`, `docker/`, and `scripts/`. Inside the package are the `animation`, `mobject`, `renderer`, `scene`, `cli`, `_config`, `_run`, `plugins`, and `templates` modules, along with `timeline.py` and `manager.py`. The software is double-licensed under MIT, with copyright held by 3blue1brown LLC (`LICENSE`) and by Manim Community Developers (`LICENSE.community`).

## Example usage

From the README, a scene that transforms a square into a circle:

```python
from manim import *

class SquareToCircle(Scene):
    def construct(self):
        circle = Circle()
        square = Square()
        square.flip(RIGHT)
        square.rotate(-3 * TAU / 8)
        circle.set_fill(PINK, opacity=0.5)

        self.play(Create(square))
        self.play(Transform(square, circle))
        self.play(FadeOut(square))
```

Save it as `example.py` and run `manim -p -ql example.py SquareToCircle` to render at low quality and open the result in the native video player.

## Maintenance status

The repo is active: its last push is dated 2026-11-30. The latest stable release is v0.22.1 (2026-10-27), and a v0.30.0a1 pre-release (2026-11-22) is also published. It has about 43,250 stars and 3,465 forks and is MIT-licensed. The README states that Manim is "currently undergoing a major refactor" and that contributions implementing new features will generally not be accepted during this period; contributions are most needed for tests and documentation. Community channels are Discord, Reddit, and the GitHub issue tracker, and the README asks users to cite the repository via the "cite this repository" button (`CITATION.cff`).
