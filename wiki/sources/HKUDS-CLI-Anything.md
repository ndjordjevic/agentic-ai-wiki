---
type: source
category: "Coding agents, IDEs & dev environments"
source_url: https://github.com/HKUDS/CLI-Anything
tags:
  - agent-native-cli
  - gui-to-cli
  - claude-code-plugin
  - skill-md
  - harness-engineering
  - cli-hub
  - real-backend-integration
related:
  - x.com-ericzakariasson-building-clis-for-agents
  - must-have-clis-2026
  - only-cli-oc
  - vercel-labs-agent-desktop
product: cli-anything
detail_level: standard
created: 2026-12-02
updated: 2026-12-02
---

CLI-Anything is HKUDS's open-source (Apache-2.0, about 69.7k stars, Python, v0.4.0) framework and methodology for turning software that has a codebase into a stateful, agent-usable command-line interface. Its `/cli-anything` Claude Code plugin runs a seven-phase pipeline that analyzes a project, designs a CLI, implements it on top of the real application's backend, tests and documents it, generates a `SKILL.md`, and publishes it to PyPI. The idea is to replace fragile GUI automation (screenshots and clicking) with structured commands and JSON output, so agents can drive tools such as GIMP, Blender, LibreOffice, and OBS Studio directly. It matters for this wiki because it is a concrete answer to the agent-tooling question of how to make existing professional software usable by agents, and it sits alongside the [[x.com-ericzakariasson-building-clis-for-agents]] and [[only-cli-oc]] lines of thinking on agent-first CLI design.

_All claims below are sourced from ../../raw/github/HKUDS-CLI-Anything.md unless otherwise noted._

## What it does

CLI-Anything generates one CLI "harness" per target application. Each harness is a Python package under `cli_anything.<software>` built with Click. It keeps project state across commands (open project, selection, undo/redo), and it delegates rendering and export to the real application rather than reimplementing it. The README is explicit on this point: the CLI "generates valid project files (ODF, MLT XML, SVG) and delegates to real applications for rendering," so LibreOffice produces the PDF, Blender renders the scene, and Audacity processes audio through sox. The project's catalog lists about 47 harnesses in its README table, covering creative tools, office suites, media editing, diagramming, AI generation services, game engines, debuggers, and SaaS APIs such as Mailchimp, Zoom, and Exa. A separate `cli-hub` package manager (`pip install cli-anything-hub`) installs, updates, and launches these harnesses.

The project also ships a methodology document, `cli-anything-plugin/HARNESS.md`, which the README calls the "source of truth" for building harnesses. It defines the SOP that the plugin follows, and it is the document a coding agent is expected to read before generating a new CLI.

## Installation

Plugin route for Claude Code:

```bash
/plugin marketplace add HKUDS/CLI-Anything
/plugin install cli-anything
/cli-anything <software-name>
```

CLI-Hub route for end users:

```bash
pip install cli-anything-hub
cli-hub list
cli-hub install <name>
```

Installing a generated harness from source: `cd <software>/agent-harness && pip install -e .`, then verify with `which cli-anything-<software>`. The plugin also provides `/cli-anything:refine`, `:test`, and `:validate` for expanding, testing, and checking an existing harness. The README notes that the target software must be installed on the host for its backend to run, and that tests fail rather than skip when a backend is missing.

## Key features

- **Seven-phase generation pipeline.** Phases run from codebase analysis and CLI architecture design through implementation, test planning (a `TEST.md` written before any test code), test implementation, test documentation, SKILL.md generation (Phase 6.5), and PyPI publishing.
- **Dual interaction modes.** Each CLI launches a stateful REPL when run with no arguments and also exposes one-shot subcommands for scripting. A global `--json` flag gives structured output for agents.
- **Auto-generated SKILL.md.** Each harness gets a canonical `skills/cli-anything-<software>/SKILL.md` built from the Click decorators, setup metadata, and README. The repo says these are consumable by `npx skills`.
- **Shared REPL UI.** `repl_skin.py` provides a common banner, prompt, history, and status formatting across all harnesses.
- **Preview protocol.** `docs/PREVIEW_PROTOCOL.md` defines preview bundles, live sessions, and a `trajectory.json` command history so that a human or agent can review what a CLI did to an artifact. The `cli-hub previews` viewer inspects and renders these bundles. Demos for Blender and FreeCAD use it.
- **Test layers.** Unit tests with synthetic data, end-to-end tests that invoke real backends and verify outputs (for example, PDF magic bytes), and subprocess tests of installed commands. The README reports 2,461 passing tests (the summary block says 2,464; the tagline says 2,280+), so treat the exact count as approximate.
- **Plugin-based distribution.** Besides Claude Code, the repo includes a Cursor plugin, a Codex skill, and Hermes and Reasonix skill entry points.

## Architecture

The repo is a monorepo. Each target lives in its own directory, usually `<software>/agent-harness/`, and contains the installable package, backend wrappers in `utils/`, and tests. The generator itself lives in `cli-anything-plugin/`, with `HARNESS.md` as the SOP, `commands/` for the slash commands, `skill_generator.py`, and `repl_skin.py`. Registries (`registry.json`, `public_registry.json`, `matrix_registry.json`) feed the CLI-Hub catalog. The HARNESS document sets out the architecture rules that differentiate the project: use the real software rather than a replacement renderer, map GUI actions to backend calls, keep project state in serializable files (XML or JSON), and wrap the backend's own CLI through a `utils/<software>_backend.py` module.

The document also records lessons from building the harnesses, including a "rendering gap" where GUI apps apply effects at render time that naive exports drop, timecode rounding at non-integer frame rates, and output verification that checks file structure and pixel or audio levels rather than trusting a zero exit code.

## Example usage

The README's example against LibreOffice builds a Writer document, adds a heading and a table, exports to PDF through headless LibreOffice, and prints document info as JSON:

```bash
cli-anything-libreoffice document new -o report.json --type writer
cli-anything-libreoffice --project report.json writer add-heading -t "Q1 Report" --level 1
cli-anything-libreoffice --project report.json export render output.pdf -p pdf --overwrite
cli-anything-libreoffice --json document info --project report.json
```

Running a harness with no arguments drops into its REPL, for example `cli-anything-blender`, which supports commands such as `scene new` and `render execute`.

## Maintenance status

The repo is active. Its last push is dated 2026-11-20, and the latest release is v0.4.0 from 2026-06-25. The project has 6,540 forks and is licensed under Apache-2.0. It has a Chinese, German, and Japanese README and a public web hub at clianything.cc, and it cites an arXiv technical report (2606.03854, "CLI-Anything: Towards Agent-Native Computer Use").

The README lists its own limitations. It requires frontier-class models (the README names Claude Opus 4.6, Claude Sonnet 4.6, and GPT-5.4) for reliable harness generation, it depends on available source code (degrading when only compiled binaries exist), and a single `/cli-anything` run often needs `/refine` passes to reach production coverage. Roadmap items include a benchmark suite for agent task completion, community-contributed harnesses for internal software, and packaging for closed-source applications and web services.
