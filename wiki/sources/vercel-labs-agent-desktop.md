---
type: source
category: "Browser & web automation"
source_url: https://github.com/vercel-labs/agent-desktop
tags:
  - computer-use
  - desktop-accessibility
  - rust-cli
  - snapshot-ref-workflow
  - mcp-server
  - agent-skills
  - ax-api
  - cross-platform
related:
  - HKUDS-CLI-Anything
  - vercel-labs-agent-browser
  - microsoft-playwright-mcp
  - browser-use.com
  - tapkit.ai
  - skills.sh
  - thomas-luebker-amimcp
  - reticlehq-reticle
  - Ying-Kai-Liao-jev-browser
product: agent-desktop
detail_level: standard
created: 2026-11-26
updated: 2026-12-02
studied: true

---

agent-desktop is Vercel Labs' open-source Rust CLI and C library for **computer use on the desktop** (26,756 stars, Apache-2.0, v1.3.1). Where [[vercel-labs-agent-browser]] drives a browser via CDP and accessibility snapshots, agent-desktop reads the OS accessibility tree (AX on macOS, UI Automation on Windows, AT-SPI on Linux) and returns structured JSON with actionable refs — no screenshots or pixel matching required. The agent owns the observe → act → re-snapshot loop; agent-desktop has no model inside. Docs live at `agent-browser.dev/desktop`.

_All claims below are sourced from ../../raw/github/vercel-labs-agent-desktop.md unless otherwise noted._

## What it does

agent-desktop gives AI agents a CLI (and in-process C FFI) to see and operate native desktop apps. `snapshot` walks the target app's accessibility tree and assigns qualified refs such as `@s8f3k2p9:e8`; subsequent commands (`click`, `type`, `set-value`, window controls, clipboard, notifications, wait, sandbox) act on those refs or on OS surfaces. Every command prints one JSON envelope (`version`, `ok`, `command`, `data` / `error`) designed for LLM parsing, with machine-readable error codes (`STALE_REF`, `AMBIGUOUS_TARGET`, …) and `disposition.retry` hints. Headless ref actions use the accessibility API without moving the pointer; `--headed` enables physical input. An MCP mode (`agent-desktop mcp`) exposes every CLI command as a stdio MCP tool.

## Installation

```bash
npm install -g agent-desktop
agent-desktop status                # platform, permissions, supported surfaces
agent-desktop permissions --guide   # macOS: Accessibility grant walkthrough
```

Also: `brew install agent-desktop` (macOS/Linux homebrew-core), GitHub Release archives (keep the platform helper beside the binary), or build from source with the pinned Rust 1.89 toolchain. macOS needs Accessibility (and Screen Recording for screenshots); Linux needs Ubuntu 24.04+, an AT-SPI session in the user's graphical seat; Windows needs no grant at matching integrity level but Smart App Control can block unsigned binaries.

## Key features

- **Snapshot/ref workflow** — interactive elements get qualified refs bound to a `snapshot_id`; bare `@eN` is rejected; UI change yields `STALE_REF` / `AMBIGUOUS_TARGET` so agents re-snapshot.
- **61 command names / 57 operational** — observe (`snapshot`, `find`, `get`, `screenshot`, `list-surfaces`), ref actions (click/type/select/scroll/…), keyboard/mouse, apps/windows, notifications, clipboard, wait, sessions/trace, sandboxes, system (`status`, `permissions`, `batch`, `skills`).
- **Compiled-in skills** — `agent-desktop skills get desktop|platform` and `npx skills add vercel-labs/agent-desktop --skill agent-desktop` (also platform/FFI/jev-desktop skills under `skills/`).
- **MCP stdio server** — tools named after commands (`desktop_snapshot`, `desktop_click`, …); global flags like `--session` / `--headed` / `--trace` apply to calls.
- **C library** — `libagent_desktop_ffi` for in-process use with a committed header.
- **Sandboxes** — provider-managed named desktops separate from the host (`sandbox` command family; macOS provider present).
- **Dense-app tooling** — `--skeleton` / `--root` drill-down, `--compact`, post-action waits pinned to window/process scope.

## Architecture

CLI and FFI both go through `agent-desktop-core` and a compile-time `PlatformAdapter` (one OS per binary). Layout: `crates/core` (trait, domain types, one file per command), `crates/{macos,windows,linux}` (AX / UIA / AT-SPI), `crates/ffi`, `src/` (cli, dispatch, batch, command_policy, mcp, visual_debug). Core never imports a platform crate (`cargo tree` gated); dispatch is a direct `match` to `execute()` — no command registry. MCP rebuilds argv from clap schemas and runs the binary as a child. Vocabulary and evidence model live in `CONCEPTS.md` (Accessibility Tree, Snapshot, Surface, Evidence Tri-State, Role/State vocabularies). User docs ship from `apps/docs` as a Vercel Microfrontends child at agent-browser.dev/desktop.

## Example usage

```bash
agent-desktop snapshot --app Finder -i
agent-desktop click '@s8f3k2p9:e8'
agent-desktop snapshot --app Finder -i
# MCP:
# { "mcpServers": { "agent-desktop": { "command": "agent-desktop", "args": ["mcp"] } } }
```

AGENTS.md guidance: before first use, run `agent-desktop skills get desktop` and `skills get platform`, and only retry when `error.disposition.retry` is `safe`.

## Maintenance status

Actively maintained under Vercel Labs: 26,756 stars, 2,009 forks, latest release **v1.3.1** (2026-11-13), default branch `main`, last push 2026-11-25, Apache-2.0. Distributed via npm (`agent-desktop`), Homebrew, and GitHub Releases with build attestations. Out of scope per CONTRIBUTING: embedding LLMs, GUI/TUI shells, browser automation (use agent-browser), and macro recording.
