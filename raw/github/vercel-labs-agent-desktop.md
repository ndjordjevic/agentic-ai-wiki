# vercel-labs/agent-desktop

## Metadata
- Stars: 26756
- Forks: 2009
- Primary language: Rust
- Default branch: main
- Latest release: v1.3.1 (2026-11-13)
- License: Apache License 2.0
- Homepage: https://agent-browser.dev/desktop
- Pushed at: 2026-11-25T23:55:29Z
- Fetched: 2026-11-26
- Final URL: https://github.com/vercel-labs/agent-desktop

## Description
Computer use CLI for AI agents

## README
# agent-desktop

Computer use for AI agents: see and operate desktop apps on macOS, Windows, and Linux through the OS accessibility tree.

<p>
  <a href="https://vercel.com/labs#labs-products"><img alt="Vercel Labs Product" src="https://img.shields.io/badge/LABS-PRODUCT-0a0a0a.svg?style=for-the-badge&amp;logo=Vercel&amp;labelColor=000000" height="28"></a>
  <a href="https://www.npmjs.com/package/agent-desktop"><img alt="npm version: agent-desktop" src="https://img.shields.io/npm/v/agent-desktop.svg?style=for-the-badge&amp;labelColor=000000" height="28"></a>
  <a href="https://github.com/vercel-labs/agent-desktop/blob/main/LICENSE"><img alt="License: Apache-2.0" src="https://img.shields.io/github/license/vercel-labs/agent-desktop.svg?style=for-the-badge&amp;labelColor=000000" height="28"></a>
  <a href="https://www.npmjs.com/package/agent-desktop"><img alt="npm downloads per month: agent-desktop" src="https://img.shields.io/npm/dm/agent-desktop.svg?style=for-the-badge&amp;labelColor=000000&amp;label=npm%20downloads" height="28"></a>
</p>

agent-desktop gives an AI agent computer use without screenshots or pixel matching. It reads the accessibility tree of a desktop app and returns it as JSON, with a ref for every element the agent can act on. The agent clicks or types on a ref, reads the UI again to check the result, and repeats. The loop lives in your agent; agent-desktop has no model inside. It ships as a CLI and a C library.

Snapshots, clipboard reads, screenshots, command output, and debug artifacts can contain private desktop content. Keep them out of public logs and uploads.

## Install

```bash
npm install -g agent-desktop
agent-desktop status                # platform, permissions, supported surfaces
agent-desktop permissions --guide   # macOS: walks you through the Accessibility grant
```

Bun, Yarn and pnpm can install the same package. It includes native binaries and platform helpers for x64 and ARM64.
For direct execution without a JavaScript launcher, download the matching native archive from
[GitHub Releases](https://github.com/vercel-labs/agent-desktop/releases) and keep its helper beside the executable.

On macOS and Linux, Homebrew also works: `brew install agent-desktop`. There is no official Scoop package yet.
The repository no longer maintains a custom Homebrew tap or Scoop bucket.

Release archives and building from source are covered in [Installation](https://agent-browser.dev/desktop/installation).

## Quick start

```bash
agent-desktop snapshot --app Finder -i      # interactive elements, each with a ref
agent-desktop click @s8f3k2p9:e8            # act on a ref from that snapshot
agent-desktop snapshot --app Finder -i      # observe again to verify
```

Each command prints one JSON envelope. A trimmed snapshot:

```json
{
  "version": "2.6",
  "ok": true,
  "command": "snapshot",
  "data": {
    "app": "Finder",
    "snapshot_id": "s8f3k2p9",
    "ref_count": 59,
    "complete": true,
    "tree": {
      "role": "window",
      "name": "Downloads",
      "children": [
        { "role": "treeitem", "name": "Documents", "ref_id": "@s8f3k2p9:e8", "available_actions": ["Click"] }
      ]
    }
  }
}
```

- **Refs belong to their snapshot.** A bare `@e8` is rejected with `INVALID_ARGS`. When the UI changes, an action
  returns `STALE_REF` or `AMBIGUOUS_TARGET`: take a new snapshot and use its refs.
- **Several windows** give `AMBIGUOUS_TARGET`; `snapshot` lists the candidate window ids in `error.details`. Pass one
  with `--window-id`.
- **Dense apps:** map first with `snapshot --skeleton --app Slack -i --compact`, then drill into one region with
  `snapshot --root @s8f3k2p9:e3 -i --compact`.
- **Headless by default.** Ref actions use the accessibility API without moving the pointer or taking focus. The global
  `--headed` flag allows physical input.
- **Post-action waits** observe the ref's original process. Window-owned refs stay pinned to their original window,
  including refs captured from a sheet, alert, popover, focused view, or Linux menu. macOS application menus keep
  their application-owned surface and need no document window. The wait reads the whole pinned window, so overlay
  selectors share its scope. [Wait scope and results](https://agent-browser.dev/desktop/configuration#post-action-wait-flags)
  describe the selector limits.
- `type`, `set-value`, and `clipboard-set` accept `--stdin` for piped text, keeping it out of process arguments. Run secret steps as separate commands; batch JSON text appears in process arguments.
- **PowerShell.** Quote every ref (`'@s8f3k2p9:e8'`), because a bare `@token` is the splatting operator.

The full walkthrough is in the [quick start](https://agent-browser.dev/desktop/quick-start).

## How it works

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/architecture-dark.png">
  <img alt="The calling agent runs the agent-desktop CLI or the C library. Both go through agent-desktop-core and the PlatformAdapter trait to one platform crate, chosen at compile time, which reads the target app through the AX API on macOS, UI Automation on Windows, or AT-SPI on Linux." src="assets/architecture-light.png" width="720">
</picture>

Your agent calls the CLI, or the C library in process. Both run the same core, which reaches the OS only through `PlatformAdapter`. Each binary is built for one OS and talks to that OS's accessibility API.

## For AI agents

The binary carries guides that match its version:

```bash
agent-desktop skills get desktop      # the loop, refs, verification and retry rules
agent-desktop skills get platform     # what differs on the OS you run on
agent-desktop <command> --help        # flags for one command
```

Install the skill into an agent harness from [skills.sh](https://skills.sh/vercel-labs/agent-desktop/agent-desktop):

```bash
npx skills add https://github.com/vercel-labs/agent-desktop --skill agent-desktop
```

Or add this to your `AGENTS.md`:

```markdown
Use `agent-desktop` to see and operate desktop apps. Before the first use, run
`agent-desktop skills get desktop` and `agent-desktop skills get platform`, and follow them.
```

Retry a failed command only when `error.disposition.retry` is `safe`. See [JSON output](https://agent-browser.dev/desktop/json-output) for the envelope, error codes, and exit codes.

### MCP

`agent-desktop mcp` serves every command as an MCP tool over stdio. A tool is named after its command (`desktop_snapshot`, `desktop_click`, `desktop_session_start`), takes that command's arguments, and returns its JSON envelope:

```json
{ "mcpServers": { "agent-desktop": { "command": "agent-desktop", "args": ["mcp"] } } }
```

Global flags given to `mcp`, such as `--session`, `--headed` or `--trace`, apply to every call except `sandbox exec`, whose guest command takes its own flags.

## Commands

agent-desktop has 61 command names, 57 operational commands. The other four (`key-down`, `key-up`, `mouse-down`, `mouse-up`) refuse to run until a daemon can release a held key or button. [Commands](https://agent-browser.dev/desktop/commands) documents each one.

| Group | Commands |
|---|---|
| Observe | `snapshot`, `find`, `get`, `is`, `screenshot`, `list-surfaces` |
| Act on a ref | `click`, `double-click`, `triple-click`, `right-click`, `type`, `set-value`, `clear`, `focus`, `select`, `toggle`, `check`, `uncheck`, `expand`, `collapse`, `scroll`, `scroll-to` |
| Keyboard and mouse | `press`, `hover`, `drag`, `mouse-move`, `mouse-click`, `mouse-wheel`, `key-down`, `key-up`, `mouse-down`, `mouse-up` |
| Apps and windows | `launch`, `close-app`, `list-apps`, `list-windows`, `list-displays`, `focus-window`, `resize-window`, `move-window`, `minimize`, `maximize`, `restore`, `open-system-surface` |
| Notifications | `list-notifications`, `dismiss-notification`, `dismiss-all-notifications`, `notification-action` |
| Clipboard | `clipboard-get`, `clipboard-set`, `clipboard-clear` |
| Wait | `wait` |
| Sessions | `session`, `trace`, `cursor-overlay` |
| Sandboxes | `sandbox` |
| System | `status`, `permissions`, `version`, `batch`, `skills` |

## Platform support

| Platform | Requirement | Accessibility API |
|---|---|---|
| [macOS](https://agent-browser.dev/desktop/platforms/macos) | macOS 13 or later, Intel or Apple Silicon | AX API |
| [Windows](https://agent-browser.dev/desktop/platforms/windows) | Windows 10 1809 or later, x64 or ARM64 | UI Automation |
| [Linux](https://agent-browser.dev/desktop/platforms/linux) | Ubuntu 24.04 or later, x86_64 or aarch64, X11 or Wayland | AT-SPI |

Each platform page lists what works headless, what needs `--headed`, and what refuses.

## C library

Each release ships `libagent_desktop_ffi`, so a program can call agent-desktop in process. See the [C library docs](https://agent-browser.dev/desktop/ffi).

```python
import ctypes
lib = ctypes.CDLL("./lib/libagent_desktop_ffi.dylib")
lib.ad_adapter_create.restype = ctypes.c_void_p
lib.ad_adapter_destroy.argtypes = [ctypes.c_void_p]
assert lib.ad_init(7) == 0  # AD_RESULT_OK when the header's AD_ABI_VERSION_MAJOR matches the library
adapter = lib.ad_adapter_create()
lib.ad_adapter_destroy(adapter)
```

## Development

Each platform adapter builds only on its own OS, so scope cargo to the host's packages. On macOS:

```bash
HOST_PKGS=(-p agent-desktop-core -p agent-desktop-macos -p agent-desktop -p agent-desktop-ffi)
cargo test "${HOST_PKGS[@]}"
cargo clippy "${HOST_PKGS[@]}" --all-targets -- -D warnings
```

On Windows, use `agent-desktop-windows` instead of `agent-desktop-macos`; on Linux, `agent-desktop-linux`. [CONTRIBUTING.md](CONTRIBUTING.md) lists every gate.

## Documentation

- [Introduction](https://agent-browser.dev/desktop): what it is and how it works
- [Snapshots and refs](https://agent-browser.dev/desktop/snapshots-and-refs)
- [Errors and recovery](https://agent-browser.dev/desktop/errors-and-recovery)
- [Skills](https://agent-browser.dev/desktop/skills)
- [CONCEPTS.md](CONCEPTS.md): vocabulary
- [CONTRIBUTING.md](CONTRIBUTING.md), [SECURITY.md](SECURITY.md), [SUPPORT.md](SUPPORT.md)

## License

Apache-2.0


## Docs

### docs/install.md
# Installing agent-desktop

Install the `agent-desktop` npm package with npm, pnpm, Yarn, or Bun. It needs Node 18 or later and bundles native executables and platform helpers for macOS, Windows, and Linux, on x64 and ARM64:

```bash
npm install -g agent-desktop
agent-desktop version
```

Without `-g`, the command goes to `./node_modules/.bin` instead of your PATH. Run it with `npx agent-desktop`, or install globally.

## Homebrew

On macOS and Linux, install from Homebrew's default catalog:

```bash
brew install agent-desktop
agent-desktop version
```

The formula lives in `Homebrew/homebrew-core`. It builds from the tagged source, installs the platform helper beside
the CLI, and Homebrew manages its own bottles. Homebrew's automation picks up new release tags, so a new version can
reach Homebrew after npm and GitHub Releases. Upgrade with `brew upgrade agent-desktop`.

## Scoop and older installations

There is no official Scoop package yet. This repository no longer maintains a custom Homebrew tap or Scoop bucket;
existing custom installations remain pinned to their installed version.

If an older installation shadows the command, uninstall it through its original package manager. Check resolution
with `command -v agent-desktop` on macOS/Linux or `Get-Command agent-desktop` on Windows.

## Blocked install scripts

The npm package's `postinstall` script replaces the Node launcher with a link to the native binary. Some package managers block install scripts, and npm 12 does by default. Then every call runs through the Node launcher, which adds about 125 ms. The launcher prints a one-time notice to stderr. Allow the script and reinstall:

```bash
npm install -g agent-desktop --allow-scripts=agent-desktop
```

For a project install, run `npm install-scripts approve agent-desktop` inside the project, then `npm rebuild agent-desktop`. The approve command only edits the project's `package.json` and fails for a global install.

## Release archives

Download the archive for your OS and architecture from [GitHub Releases](https://github.com/vercel-labs/agent-desktop/releases). Extract the executable and its platform helper into one directory on your PATH. To upgrade, replace both files with the ones from the same release.

The release's `checksums.txt` catches corrupted downloads but does not prove where the archive came from. Verify its origin with the build attestation:

```bash
gh attestation verify <downloaded-archive> --repo vercel-labs/agent-desktop
```

## From source

You need the Rust toolchain pinned in `rust-toolchain.toml` (1.89.0). `rustup` installs it on first use. You also need a C toolchain: the Xcode command-line tools on macOS 13 or later, the MSVC build tools on Windows, or `build-essential` on Linux.

```bash
git clone https://github.com/vercel-labs/agent-desktop && cd agent-desktop
cargo build --release -p agent-desktop
```

Each platform crate builds only on its own OS. Build the helper for your platform. A source build puts it in `target/release/`, next to the CLI. Windows has no helper.

```bash
cargo build --release -p agent-desktop-macos --bin agent-desktop-macos-helper   # macOS
cargo build --release -p agent-desktop-linux --bins                             # Linux
```

The CLI looks for the helper in its own directory, so move the two together.

## Permissions

**macOS** needs Accessibility permission. Screenshots also need Screen Recording. Some commands need Automation permission for System Events, and report it when it is missing. `agent-desktop permissions` reports the state without prompting. `permissions --request` shows the system prompts. `permissions --guide` opens System Settings with an on-screen guide for Accessibility and Screen Recording.

**Windows** needs no grant for apps at your terminal's integrity level. An app running as administrator can be read, but only an elevated agent can send it input. The binary is unsigned. SmartScreen may warn on a browser download, and antivirus may quarantine it. On a clean Windows 11 install, Smart App Control blocks it, and no download method or launch mode avoids that. Turn Smart App Control off to run it. npm installs do not trigger SmartScreen. To restore a quarantined file, first check its SHA-256 checksum against the release.

**Linux** needs Ubuntu 24.04 or later on x86_64 or aarch64, with a glibc 2.35 floor. Ubuntu 22.04's AT-SPI bridge aborts on `Action.GetActions`. Run the CLI inside the user's graphical session, with `at-spi2-core` installed. A TTY, an SSH shell, or a container without that session's bus, display, and runtime environment sees no apps. `agent-desktop status` activates and checks the accessibility bus. An empty `supported_surfaces` list means the bus did not answer.

Keys need XTEST on X11 and GNOME Mutter RemoteDesktop on Wayland. The Wayland clipboard needs `wl-clipboard`. For the rest, run `agent-desktop skills get platform` on the Linux machine.

## Platform notes

**Windows.** `list-surfaces` lists each process's `window`, `focused`, `sheet`, and `menu` surfaces. `snapshot --surface` also reads `taskbar`, `system-tray`, `system-tray-overflow`, `start-menu`, and `action-center` without `--app`. `quick-settings` returns `PLATFORM_NOT_SUPPORTED` and names `action-center` as the surface that carries those controls.

`launch` takes an absolute path, or a bare name under System32 or the Windows directory, with or without `.exe`. It does not resolve a display name such as "Google Chrome". Use `list-apps` to find a running app.

**Linux.** Semantic actions work on X11 and Wayland. On Wayland, app pointer input returns `ACTION_NOT_SUPPORTED`, and window control is refused for native windows.


### docs/faq.md
# agent-desktop FAQ

## What is agent-desktop?

agent-desktop is a CLI and C library. It reads the accessibility tree of desktop apps on macOS, Windows, and Linux and returns it as JSON. Each element an agent can act on gets a ref. The calling agent runs the observe, act, and verify loop, because agent-desktop has no model inside. It does not automate web pages. Use [agent-browser](https://agent-browser.dev) for those. The [introduction](https://agent-browser.dev/desktop) covers the rest.

## Does agent-desktop require screenshots or pixel matching?

No. Commands that take a ref find the element in the accessibility tree, not by matching pixels. `screenshot` is a separate command. An app that publishes no accessibility tree is not visible to agent-desktop.

## How does agent-desktop work?

`snapshot` reads an app's accessibility tree and prints it as JSON, with a ref for each element an agent can act on. Actions take a ref from a snapshot, and each command prints one JSON envelope. The [introduction](https://agent-browser.dev/desktop) shows the components, from the CLI or C library down to the platform accessibility API.

## Which platforms are supported?

macOS, Windows, and Linux. The [platform table in the README](../README.md#platform-support) lists each requirement. `agent-desktop skills get platform` prints the platform guide for the OS the binary runs on.

## How do I install agent-desktop?

```bash
npm install -g agent-desktop
```

[Installation](https://agent-browser.dev/desktop/installation) covers the other package managers, release archives, and building from source. [docs/install.md](install.md) has the same details for GitHub readers.

## How do I build the C library from source?

```bash
cargo build --profile release-ffi -p agent-desktop-ffi
```

The library is written to `target/release-ffi/`: `libagent_desktop_ffi.dylib` or `.so` on macOS and Linux, `agent_desktop_ffi.dll` on Windows. Only the `release-ffi` profile traps panics at the boundary and returns them as `AD_RESULT_ERR_INTERNAL`. A plain `--release` build does not. A source build also needs the platform helper beside the library. See [Build and link](https://agent-browser.dev/desktop/ffi/build-and-link).

## What is the ref system?

`snapshot` assigns refs in depth-first order. A ref carries the ID of the snapshot it came from, such as `@s8f3k2p9:e1`. Pass the full form to actions. A bare `@e1` fails with `INVALID_ARGS`.

An element gets a ref when its role is one of these, or when it advertises a primary action:

`button`, `textfield`, `checkbox`, `link`, `menuitem`, `tab`, `slider`, `combobox`, `treeitem`, `cell`, `radiobutton`, `incrementor`, `menubutton`, `switch`, `colorwell`, `dockitem`, `listbox`, `option`.

Snapshot lookup stays inside the selected session. A ref from a session needs that session's `--session` flag or `AGENT_DESKTOP_SESSION` value. When an action returns `STALE_REF`, take a new snapshot and retry with a ref from it.

## How does an agent learn the tool?

Run `agent-desktop skills get desktop` for the core guide. Run `agent-desktop skills get platform` for the guide for the OS the binary runs on. Run `agent-desktop <command> --help` for a command's flags.

## Is agent-desktop free and open source?

Yes. It is licensed under [Apache-2.0](../LICENSE).

## What data can contain private information?

Snapshots, window titles, clipboard reads, notifications, screenshots, and command results contain the desktop content you asked to read. `--debug --screenshot PATH.html` writes a local HTML page with a screenshot and the accessibility data. Session traces redact sensitive structured fields, but they can keep evidence artifacts. Keep these files and your agent's transcripts private. Redaction does not make a screenshot safe to publish.

The native CLI does not require a remote model service. The optional [JEV helper](../skills/jev-desktop/SKILL.md) sends your goal and screen descriptions to the model provider you configure. Use it only with data that provider may see.

Probe captures under `probes/` record technical details such as OS versions and window geometry. Review them before publishing, even after you redact identity fields.

## Where can I get help?

See [SUPPORT.md](../SUPPORT.md) for what to include in a bug report. Report security issues privately, as described in [SECURITY.md](../SECURITY.md).

- [Issues](https://github.com/vercel-labs/agent-desktop/issues)
- [Releases](https://github.com/vercel-labs/agent-desktop/releases)
- [npm package](https://www.npmjs.com/package/agent-desktop)


### docs/json-output.md
# JSON output contract

Every command returns structured JSON:

```json
{
  "version": "2.6",
  "ok": true,
  "command": "click",
  "data": {
    "action": "click",
    "disposition": { "delivery": "delivered_unverified", "retry": "unsafe" }
  }
}
```

Errors include machine-readable codes and recovery hints:

```json
{
  "version": "2.6",
  "ok": false,
  "command": "click",
  "error": {
    "code": "STALE_REF",
    "message": "@s8f3k2p9:e7 not found in current RefMap",
    "suggestion": "Re-run a snapshot to obtain fresh refs, then retry with the new ref (CLI: snapshot [--skeleton]; FFI: ad_snapshot then pass the printed qualified ref to ad_execute_by_ref)",
    "recovery": {
      "strategy": "refresh_snapshot_then_retry_original",
      "retryable": true,
      "requires_fresh_snapshot": true
    },
    "disposition": {
      "delivery": "not_delivered",
      "retry": "safe"
    }
  }
}
```

`error.code`, `error.message` and `error.disposition` are always present. `suggestion`, `recovery`, `platform_detail` and `details` are omitted when empty. `recovery` appears only when `disposition.retry` is `safe`, and its `retry_after_ms` is set only for `TIMEOUT` and `APP_UNRESPONSIVE`.

Version 2.2 replaces the 2.1 `TIMEOUT` error for a budget-exhausted snapshot
with a successful, explicitly partial response, and adds `data.complete`.
Snapshot data always carries `complete`. A snapshot that runs out of budget now
returns `ok: true` with `"complete": false`, the tree it did observe,
`"truncated": true`, and `nodes_observed`, instead of a `TIMEOUT` error and no
tree. Every node whose descendants were cut short carries
`"subtree_truncated": true`, so a reader can walk from the root to each
boundary. Consumers must read `data.complete` to decide whether a tree is whole;
a `TIMEOUT` error no longer signals an oversized tree. A `--root` drill-down is
unaffected: it replaces refs inside an existing snapshot, so an incomplete
observation still returns `TIMEOUT` rather than a partial tree.

Version 2.1 replaces the 2.0 `error.retry_command` string with the structured
`error.recovery` object and adds `error.disposition`. Consumers must select a
recovery strategy from `recovery.strategy` only when `disposition.retry` is
`safe`; command strings from older envelopes must not be executed blindly.
The removed `retry_command` field has no compatibility alias.

## Sandbox results

`sandbox install` returns `data: {"providers": [...]}` and `sandbox list` returns `data: {"sandboxes": [...]}`. An entry has `name`, `state`, and `message`, with `next` when a further action is available; a sandbox entry, and the `data` of a single sandbox command, also carry `provider`. Provider-specific fields may appear beside these. `sandbox install <provider>` returns that entry as `data`. A build that includes no providers returns an empty `providers` array, and a command that names a provider fails with `INVALID_ARGS`. States are `unavailable`, `missing`, `ready`, `working`, `needs_setup`, `running`, `stopped`, and `broken`.

A sandbox whose record is missing, malformed or unreadable, or names a provider this build does not include, is listed as `broken`, and every command on it returns `INVALID_ARGS`. agent-desktop has no provider to ask, so `next` and the error's `suggestion` name the sandbox directory to delete once nothing in it is still running. When the provider's own status check fails or times out, the entry is also `broken` and `next` carries that error's suggestion.

A `sandbox create` that times out, or whose provider ends without a readable reply, keeps its record, because the provider may have made something. The sandbox stays in `sandbox list`; run `sandbox status <name>` to see what exists and `sandbox rm <name>` before creating that name again. A create the provider refuses leaves no record unless the provider left files in the sandbox directory. `create` never takes over a directory that already holds files.

`create`, `start`, `stop` and `rm` on one sandbox run one at a time. A second one fails at once with `ACTION_FAILED` and `not_delivered`.

`sandbox exec` passes the guest command's stdout and exit status through unchanged instead of adding an envelope; the guest's stderr is not passed through and the guest receives no stdin, so a guest command that reads `--stdin` gets empty input. A provider failure returns a host error envelope instead. agent-desktop reads at most 8 MiB from each of the guest's output streams; a command that prints more fails with `ACTION_FAILED`, so write large output to a file in the guest. A guest command that runs longer than 300 seconds fails with `TIMEOUT`. The host's session and agent id never reach the guest: the flags are refused before `sandbox exec`, and `AGENT_DESKTOP_SESSION` and `AGENT_DESKTOP_AGENT_ID` are not passed on. Give the guest command its own `--session` after `--`.

## Disposition values

Every error carries `disposition`, and commands that act on a target may also
carry it on their result. `delivery` is one of `unknown`, `not_delivered`,
`delivery_uncertain`, `delivered_unverified` or `delivered_verified`. `retry`
is one of `unknown`, `safe` or `unsafe`, and it follows from `delivery`:
`not_delivered` is `safe`, and every other non-`unknown` value is `unsafe`.

`unknown` means the command established nothing about delivery. A failure of a
mutating command that carries no delivery evidence, such as a `TIMEOUT` on an
operation that may already have landed, keeps it. A read-only command sends
nothing and invalid arguments never reach the application, so their errors, and
a lookup failure such as `APP_NOT_FOUND`, carry `not_delivered`. Treat `unknown`
as not safe to retry automatically: read `error.code` and the message, and
choose a recovery strategy only when `disposition.retry` is `safe`.

## Version 2.4 migration

Stateful ref actions (`set-value`, `type`, `clear`, `check`, `uncheck`, `toggle`, `expand`, and `collapse`) now reject observed postcondition contradictions after one delivery attempt. Readback failures preserve the adapter's error code and carry `details.kind: "post_action_verification"`. Missing evidence alone remains a successful `delivered_unverified` result with `details.verification_scope: "unavailable"`; neither that result nor verified element state proves application-level persistence.

macOS mutation errors that do not prove non-delivery stop fallback chains with an unsafe retry disposition. This affects activation, selection, disclosure, scrolling, and window operations; an unchanged or unreadable state is not proof that a mutation was never delivered. Value-writing chains also stop after unverified delivery instead of applying a second mechanism. Failures after preparatory scrolling carry `details.preparatory_scroll`, which records that the view may have changed. Their retry disposition follows the failure: a refusal that sent nothing is `not_delivered` and safe to retry, and any other failure keeps its own disposition.

Inspect `disposition.retry` before retrying or choosing an alternative action, regardless of `error.code`. An error may include `post_state` and `postcondition_satisfied` without erasing the original execution failure. The same verification rules apply to FFI ref actions; the C ABI is unchanged. The Rust `ActionResult::from_execution` constructor now takes only action and steps and returns an infallible result; live verification belongs to `execute_verified_action`.

## Version 2.5 migration

Version 2.5 is a breaking payload change for the commands that dispatch pointer, drag, clipboard, app-close and window operations: `mouse-click`, `mouse-move`, `mouse-wheel`, `hover`, `drag`, `clipboard-set`, `clipboard-clear`, `close-app`, `move-window`, `resize-window`, `minimize`, `maximize` and `restore`.

The unconditional success flags are removed with no compatibility alias: `clicked`, `moved`, `scrolled`, `hovered`, `dragged`, `resized`, `minimized`, `maximized`, `restored`, `closed`, `cleared`, the `requested` field of `close-app`, and the inner `ok` of `clipboard-set`. A flag that every successful call carried proved nothing about the operation.

A verified window report names the exact readback in `details.verification_scope` (`window_size`, `window_position`, `window_minimized_state` or `window_maximized_state`). Geometry scopes also state `details.tolerance` and `details.units`: 2 points on macOS, 8 px on Windows, 2 pixels on Linux. A window failure after the write keeps its code, details and disposition and gains `details.target` and the completed `details.steps`.

Each of these commands now returns the adapter's own report inside `data`:

```json
{
  "action": "drag",
  "disposition": { "delivery": "delivered_unverified", "retry": "unsafe" },
  "steps": [ { "label": "pointer_drag", "outcome": "succeeded", "mechanism": "physical_synthetic" } ],
  "target": { "kind": "drag", "from": { "x": 10, "y": 20 }, "to": { "x": 80, "y": 20 } },
  "from": { "x": 10, "y": 20 },
  "to": { "x": 80, "y": 20 }
}
```

- `disposition.delivery` is `delivered_verified` only after the adapter read back the postcondition it names, `delivered_unverified` after a completed dispatch without that proof, and `not_delivered` only when the adapter observed that the operation was already satisfied (for example `close-app` on an application that had already exited). `ok: true` means the command returned a delivered or already-satisfied result, not that the application effect was verified.
- `target.kind` is `window` (`id`, `title`, `process`), `app` (`name`, `process`), `pointer` (`point`), `drag` (`from`, `to`) or `clipboard`. The adapter supplies the identity it validated and used. A pointer target is the dispatch coordinate and does not prove which application received the input.
- Request context (`x`, `y`, `count`, `dx`, `dy`, `width`, `height`, drag endpoints, `drop_delay_ms`, `type`, `app`, `method`, and a confirmed `focused`) keeps its earlier meaning. These fields echo the request and are not observed post-state.
- Errors keep `error.disposition`. A failed `--wait-for` after a delivered operation keeps the operation's own delivery (verified, unverified, or not delivered) in `error.disposition` and carries the report under `details.after_action`.
- The Rust `ActionResult` and `OperationReport` readers reject a payload without an explicit `disposition`; a missing disposition no longer reads back as delivered-unverified.
- The C ABI is unchanged. Status-only functions such as `ad_close_app` and `ad_drag` still cannot expose the disposition, steps or target of a successful call.

## Version 2.6 migration

Version 2.6 changes which refs resolve on Windows and Linux, and on macOS for an element that yields no address. Such a ref resolves only when one complete read of its window proved it unique when it was captured and exactly one live element matches its role and stable fields now. The only new payload fields are `data.identity_unproven` and, on a ref action whose budget ran out after a refusal, `error.details.refusal`.

- A ref to one of two identical controls, which earlier resolved by position or geometry, now fails `AMBIGUOUS_TARGET` with `details.kind: "identity_not_unique"` before anything is read. So does a ref captured from a window that could not be read whole within the snapshot timeout.
- A refmap written before 2.6 records no capture proof, so all of its refs on these platforms fail the same way. Take a new snapshot.
- An identical twin that appears after capture fails `AMBIGUOUS_TARGET` with `details.kind: "saved_ref_ambiguous"`.
- All of these carry `details.retryable: false` and a `not_delivered` disposition. `disposition.retry` stays `safe` because nothing was sent, but repeating the same ref returns the same refusal.
- When a ref action's full resolution under the lease is refused in a way that may clear, the action waits again within its `--timeout-ms`. If that budget then runs out, the error carries the refusa

… (truncated for raw capture) …


### CONCEPTS.md (excerpt)
# Concepts

Shared domain vocabulary for this project: entities, named processes, and status concepts with project-specific meaning. A glossary, not a spec or catch-all.

## Desktop Observation

### Sandbox
A named desktop that a provider creates and manages, where agent-desktop commands run separately from the host desktop.

### Provider
A named set of scripts that installs and manages sandboxes through the shared sandbox command contract.

### Accessibility Tree
A structured representation of an application's user interface exposed by the operating system accessibility APIs and used by agent-desktop as the source of truth for observation and semantic interaction.

### Snapshot
An observation of an accessibility tree at a point in time, persisted with the element refs allocated from that observation.

### Visual Debug Artifact
A standalone, opt-in visualization that pairs a snapshot's returned nodes or a click's pre-dispatch target with window screenshots, using labeled bounds and role-group filters for human inspection.

Its filters change only the visualization, not the recorded command result or the desktop. Before/after images are separate observations, not a recording or proof of action delivery.

### Snapshot ID
A compact identifier for one persisted snapshot. Lookup is confined to the selected session namespace, so an ID created in a session is not a cross-session handle.

### Surface
A scoped UI layer that can be observed separately from the whole window, such as an open menu, sheet, popover, alert, or focused area.

### Window Rectangle
On Linux, the visible window bounds shared by window listing and window commands exclude any client-side drop shadow.

On Linux, a move or resize names this rectangle, and a refusal reports requested and observed bounds in the same terms. Matching bounds during a window-manager animation are provisional; placement must still satisfy the request after a full confirmation pause before it counts as held.

### Drill-down
A snapshot operation that starts from an existing ref to observe that element's subtree instead of re-reading the entire window.

### Partial Observation
A snapshot that ran out of its allotted time before finishing the tree and returns what it did observe rather than discarding the walk.

Completeness is reported on the observation as a whole and on each node whose descendants were cut, so a reader can walk from the root to the boundary. A depth clamp knows how many children it skipped and says so; budget exhaustion cannot afford that count and marks the node without one. Only a full snapshot may be partial. A drill-down replaces refs inside an existing map, so it requires a complete observation and fails rather than destroying descendants it cannot re-allocate.

### Web Wrapper
A non-semantic container element, produced by web-rendered content, that consumes raw depth but no logical depth during a walk.

Web stacks (Chromium/Electron, WebView) wrap content in chains of anonymous containers: UIA `Group`/`Custom`/`Pane`, AX groups, AT-SPI panel/section/filler. A transparent wrapper has no name, value or developer identifier and advertises no action beyond the ubiquitous scroll-into-view (macOS and Linux also ignore context-menu and focus). A bare `ScrollTo` therefore does not defeat the skip, because it carries no information an agent could act on. Skipping these nodes' logical depth lets a dense web app fit a default depth budget; without the skip, the same app understates its reachable content by an order of magnitude. On Windows the skip is gated on detected Chromium provenance (root window class `Chrome_WidgetWin_1`) rather than applied everywhere: the identical emptiness test would otherwise skip the anonymous containers native stacks are full of. macOS and Linux apply the emptiness test to every app. A named or actionable wrapper still consumes depth, because it is then a real element rather than a transparent scaffold.

## Vocabulary

The four platform-neutral vocabularies every adapter produces and core consumes, and the evidence model all four rest on. They are shared contracts: an adapter that emits a token outside one of them is emitting something no consumer can act on.

### Evidence Tri-State
Every property an adapter reads is `Known`, `Absent`, or `Unknown`, and the three are never collapsed into two.

`Absent` is an answer: the provider was asked and does not have this. `Unknown` is the lack of one: the read failed, or what it returned cannot be trusted. The distinction matters in both directions. `Absent` satisfies completeness gating and `Unknown` must not, so a target that never answered cannot pass for one that answered "no". Conversely a role, state, or affordance is granted only on a positive claim, so a failed read withholds it. A convenience predicate that flattens the tri-state to `bool` is therefore safe only in positive position, asking "did this say yes", and fails open the moment it is negated, because negation silently rewrites "I could not tell" as "definitely not".

### Role
The canonical kind of a control, drawn from a closed set core owns.

Each platform maps its own taxonomy onto it (macOS from `AXRole` plus its subrole fold, Windows from UIA's `ControlType` refined by pattern availability, Linux from AT-SPI role numbers) and never invents a token. The platform taxonomies are not parallel: UIA's `Tab` is the container and its `TabItem` is the page selector, which is the inverse of the ARIA naming core follows, and several canonical roles (`switch`, `colorwell`) have no control type at all and are reachable only through refinement or not at all. A role core does not recognise is `unknown`, which is a positive statement about the element and is distinct from a read that failed.

### State Vocabulary
The closed set of state tokens a node may carry, owned by core rather than by any adapter.

Adapters emit only members of it, and a membership assertion is paired with a negative control so it cannot pass vacuously. A token is emitted only where the platform evidenced it: where a platform has no source for a reserved token, the token stays unproduced rather than defaulted. Emitting from an ungated source is the usual failure here: a property that reports a plausible value on an element whose provider never implemented the underlying pattern will decorate every inert node in the tree with states it does not have.

A role mapping can put a reserved token out of reach for the same logical control on one platform without the token itself being wrong. A toggle button surfaces as `role: button` with state `pressed` on macOS, because macOS keeps the control's role as `button` and reads its toggle value as `pressed`. Windows reclassifies any `Button` control type that advertises toggle support to `role: switch` with state `checked` before states resolve, and Linux reports a toggle button as `checked`, reserving `pressed` for push buttons. Windows still produces `pressed`, but only for a `button` whose `LegacyIAccessibleState` carries the pressed bit (a toolbar toggle that advertises no toggle support). The macOS/Windows divergence for the same control is a consequence of two correct role mappings meeting it, not a defect in either.

### Name Evidence
The raw slots an adapter supplies so that core, not the adapter, computes the accessible name.

The slots are ranked by one precedence shared across platforms, and each slot carries its own read status, so uncertainty travels: when a source that would have outranked the winner failed to read, the name is unknown rather than the weaker source's value. A platform folds its own gating (which slots apply to which roles, whether children were fully enumerated) into those statuses before calling, so the shared computation never sees a platform-specific token. An adapter that computes its own name is a second precedence, and two precedences drift.

### Native ID
The strongest developer-assigned identifier a platform exposes for an element, carried in `native_id`.

Windows supplies UIA's `AutomationId`, macOS `AXIdentifier` or `AXDOMIdentifier`, Linux AT-SPI's `accessible-id` or, inside a web document, the DOM `id`. It is typed rather than bare: an identifier whose kind is unknown is rejected at persistence, so the kind travels with the value. A blank value is no identifier at all: publishing one would give every unidentified element the same key. A read that failed is incomplete evidence rather than an absent identifier, because "absent" satisfies completeness gating and a target that never answered must not. Coverage varies by an order of magnitude across UI stacks, so it is a strong hint for re-identification and never a sufficient key alone.

## Refs And Identity

### Window Identity
The durable identity of a window, used when observation resolves a snapshot root or a stored ref.

Window handles can be recycled: after a window is destroyed, the OS may hand its handle to a different window. A handle alone therefore names the wrong window after churn. Identity is the handle corroborated by a process-generation token (a value derived from the owning process's creation time), so a recycled handle whose process generation no longer matches fails closed rather than resolving to the new occupant. The title is descriptive and may change under a live window, so it is not part of the shared identity contract. macOS and Linux ignore title drift when resolving either a fresh listing or a stored ref. Windows may require a matching nonempty title for fresh-list verification, while stored-ref resolution tolerates drift. The platform tokens are: Windows pairs the HWND with a creation-time token, macOS the window number with a process start-time token, Linux the X11 client id with a boot-id-qualified process start-time token.

A handle's identity can be invalidated at any point between an observation and a later action on it, and checking it once at the start of that gap only proves it was valid then. Where the check and the act cannot be a single atomic operation, the corroboration has to be repeated immediately before each write the action performs, and the action's own success check must itself be identity-qualified, confirming the responding resource is still the expected occupant and not merely that some resource at the expected handle responded, or a recycle occurring late in the gap reports success over the wrong resource.

### Display Identity
The durable identity of a display used when a screenshot targets a monitor selected from a prior list.

A monitor handle alone is recyclable after hot-plug or mode change. Identity is the handle corroborated with bounds, primary flag, and scale: every field must still match, or the capture fails closed rather than attributing pixels to the wrong surface.

### Identity Sandwich
A pre-capture and post-capture identity check around a long-running capture call so a mid-capture reorder discards the bytes instead of returning them under the original target's identity.

### Ref
A short element identifier assigned by agent-desktop to an actionable or drillable node in a snapshot.

A node is actionable when its role is interactive or it advertises a primary action. Focus, context-menu, and scroll-into-view affordances do not count on their own, because web runtimes advertise them on nearly every node.

Refs are deterministic inside one snapshot but are not stable across UI changes. Snapshot and find output qualify each ref with its snapshot ID, and every command accepts only the qualified form. A bare `@eN` fails with `INVALID_ARGS`.

### RefMap
The persisted mapping from refs to the identity evidence needed to re-identify elements later.

### Stable Text Identity
The role-conditional text evidence used during strict ref resolution.

Names and descriptions can identify a ref when they are stable labels. Mutable control values, including text field content and value text promoted into an accessibility name, are volatile and do not identify the element by themselves. Core owns this policy so macOS, Windows, Linux, CLI, and FFI consumers share the same semantics.

### Stale Ref
A ref whose stored identity no longer matches a live element strongly enough to act safely.

### Strict Ref Resolution
The fail-closed process of re-identifying a ref from stored identity evidence before a command acts on it.

Strict ref resolution rejects missing, stale, and ambiguous matches instead of guessing. It is the boundary between an old observation and a live desktop mutation.

### Ref Re-identification
The rule a stored ref resolves by, which either lands it on the element it was captured from or refuses.

On macOS the entry carries the element's own accessibility address in `retained_object`, so a later command turns the ref back into that element without searching. The address is accepted only while the element is alive and its process, role and recorded identifier still match, so a removed element or an app that restarted is a stale ref rather than a look-alike, and identical twins each keep their own ref. Where an app yields no address, macOS follows the rule below.

Every other ref resolves from a capture proof. A ref is usable only when the capture saw its whole window completely and exactly one observed element matched its full predicate: role plus every recorded stable field, that is native id, stable name and description. Resolution re-counts that predicate over the live window and accepts exactly one match. Evidence and presentation are separate: a skeleton, a depth-limited snapshot and a `--root` drill are shallow presentations of one complete window observation, so their refs are counted against that whole window and each presented cut container keeps the count of what it hides. A window that cannot be read completely proves nothing, and its refs are refused rather than counted against a narrower tree. Zero matches is a stale ref, two or more is ambiguous, and a field the live read could not answer stays unknown rather than becoming a match, so incomplete evidence never resolves. Values and bounds are never identity. A ref that was not unique at capture is refused before anything is read from the application, because no search can pick one of two identical elements.

## Read Outcomes

The four-way verdict a failed native read is classified into before anything decides what to do about it (the Windows adapter's type is `ReadDisposition`; macOS and Linux apply the same split without a shared type). The verdict settles two things, and nothing else does: whether the answer is final, and whether repeating the read could change it. Collapsing any two of the four is a common mistake: treating a structurally impossible answer as a transport failure burns an entire deadline retrying what cannot succeed, and treating a transport failure as final reports a property as absent when nothing ever asked the target successfully.

### Settled Absence
A final answer that what was asked for does not

… (truncated for raw capture) …


### AGENTS.md (architecture & contributor contract — excerpt)
# AGENTS.md

Guidance for AI coding agents working in this repository.

agent-desktop is a tool that AI agents invoke, not an agent. It is a Rust CLI and C library that reads native
accessibility trees and returns structured JSON with ref-based element ids. The observe-act loop lives in the
calling agent. It never embeds an LLM and has no GUI or interactive prompt. It does not automate web pages (use
agent-browser). It cannot see UIs that expose no accessibility tree.

## Critical: fixes must be application-agnostic

Every fix must work through the platform's shared accessibility and lifecycle contracts across applications.
Never add app-specific branches keyed by app names, bundle IDs, executables, window titles, or a known app's UI layout.
Use observed capabilities, roles, ownership, and process identity in the shared platform adapter. Preserve safe failure
when the platform cannot establish the required identity or capability. Verify changed behavior against multiple real
apps and relevant UI toolkits; one app passing does not establish platform-wide correctness. App-specific names belong
in examples and verification scenarios, never in runtime special cases.

## Commands

Each platform adapter compiles only on its own OS and the workspace names all three, so an unscoped `cargo build`,
`cargo test --workspace` or `cargo clippy --all-targets` fails on every host. Scope cargo to the host's package set,
the same set `.githooks/pre-commit` uses:

```bash
HOST_PKGS=(-p agent-desktop-core -p agent-desktop-macos -p agent-desktop -p agent-desktop-ffi)
# Windows: replace agent-desktop-macos with agent-desktop-windows. Linux: with agent-desktop-linux.
# An array expands to separate arguments in both bash and zsh; a plain string does not in zsh.

cargo build "${HOST_PKGS[@]}"                                  # debug build
cargo build --release -p agent-desktop                         # release CLI; CI fails it above 15 MB
cargo test "${HOST_PKGS[@]}"                                   # every test target
cargo test "${HOST_PKGS[@]}" --lib                             # library tests only; skips the binary crate
cargo test -p agent-desktop                                    # binary crate: CLI contract, dispatch, batch, policy
cargo test "${HOST_PKGS[@]}" <test_name>                       # one test by name
cargo clippy "${HOST_PKGS[@]}" --all-targets -- -D warnings    # zero warnings
cargo fmt --all -- --check
cargo check -p agent-desktop-core --all-targets --target x86_64-pc-windows-msvc   # core cross-compiles
cargo check -p agent-desktop-core --all-targets --target x86_64-unknown-linux-gnu
cargo tree -p agent-desktop-core                               # must name no platform crate
AGENT_DESKTOP_E2E_EXCLUSIVE=1 bash tests/e2e/run.sh            # macOS E2E; builds its own artifacts
bash scripts/perf-baseline-compare.sh                          # macOS perf A/B against the merge-base
```

`scripts/cargo-test-isolated-home.sh test "${HOST_PKGS[@]}" --lib` runs tests with a throwaway `HOME`, which keeps them out
of your real `~/.agent-desktop`. The pre-commit hook uses it.

Enable the hook once per clone with `git config core.hooksPath .githooks`. For staged Rust or TOML changes it runs the
source-rule scripts (`check-rust-file-size.sh`, `check-no-phase-references.sh`, `check-stale-ref-constructor-misuse.sh`),
fmt, clippy and library tests over the host set. FFI changes add the C ABI passthrough test and the cbindgen header
check. Bypass it only in an emergency: `git commit --no-verify` or `SKIP_PRECOMMIT=1 git commit ...`.

## Where the truth lives

- **Shipped behavior** is the code and its tests. A doc that contradicts the code is a defect; fix it in the same change.
- **Agent usage** is the skills under `skills/`. They compile into the binary: `agent-desktop skills get desktop` and
  `agent-desktop skills get platform`.
- **Vocabulary** is `CONCEPTS.md`. **The JSON contract** is `docs/json-output.md`. **Past lessons** are in
  `docs/solutions/`, with YAML frontmatter (`module`, `tags`, `problem_type`); search it before you work in a
  documented area.
- **User docs** live in `apps/docs` and are served at agent-browser.dev/desktop. Use the `technical-writer` skill
  (`.agents/skills/technical-writer/SKILL.md`) when you write or edit prose: docs pages, READMEs, skills, changelog
  entries, commit messages, PR descriptions, and issues. The docs serve developers and the agents that call
  agent-desktop, so keep them complete, short, and checked against the code.
- **Planning documents** (the phase roadmap `phases.md`, sub-phase plans, brainstorms) live in `.compound-engineering/`
  at the repo root. That folder is untracked on purpose. Read it when you plan. Never link to it or cite it from a
  committed file, because it does not exist in any other checkout.
- When a plan contradicts the code, the code says what shipped. Correct the plan in place, with no "previously said"
  note, and cite what disproved it: a `probes/**/FINDINGS.md` row id or the source line.

### Build it; do not defer it

- The implementer makes the work land. "Harder than expected", "the PR is already large" and "a later phase touches
  this" are not reasons to defer.
- Defer only when the work is blocked: impossible on the platform, dependent on infrastructure that does not exist,
  or possible only by breaking a stated invariant or safety property. Name which one.
- Measure before you defer. Settle an unknown with a probe; a deferral that rests on an assumption is a guess.
- Reducing scope is the owner's call. If the work cannot land, say so and stop. Never narrow it quietly.
- Write each deferral into the receiving phase of the local roadmap before the PR opens, with the evidence that
  forced it, and name it in the PR description. If it changes what the current phase delivers, correct that phase too.

## Branches and commits

- `main` carries macOS, Windows and Linux. Fixes and features branch off `main` and merge back as squash merges;
  `main` requires linear history.
- Never add `Co-Authored-By` lines, AI attribution or "Generated with" footers.
- Use Conventional Commits: `feat:`, `fix:`, `feat!:` or a `BREAKING CHANGE:` footer, `docs:`, `style:`, `refactor:`,
  `perf:`, `chore:`, `ci:`, `test:`. Write `type: imperative summary` in lowercase after the colon, and say why.
- Versions follow semver from 1.0.0. A release is one PR that bumps the workspace version in `Cargo.toml`,
  `Cargo.lock`, `npm/package.json` and `CHANGELOG.md`. Merging it starts `.github/workflows/release.yml`, which
  publishes npm and the GitHub release; `docs/releasing.md` has the steps.

## Architecture

```
crates/core/     agent-desktop-core: PlatformAdapter trait in adapter/, shared types in domain folders,
                 one file per command in commands/
crates/macos/    agent-desktop-macos: AX API
crates/windows/  agent-desktop-windows: UI Automation
crates/linux/    agent-desktop-linux: AT-SPI
crates/ffi/      agent-desktop-ffi: cdylib and the committed C header include/agent_desktop.h
src/             agent-desktop binary: cli/, cli_args/, dispatch/, batch/, command_policy/,
                 diagnostic/, visual_debug/, mcp/
skills/          agent skills, compiled into the binary
tests/           golden fixtures, E2E harness per OS, FFI smoke tests
probes/          raw platform measurements; FINDINGS.md rows are citable evidence
apps/docs/       Geistdocs site served at agent-browser.dev/desktop as a Vercel Microfrontends child app
```

**Dependency inversion (non-negotiable).**
- Core defines `PlatformAdapter` and every shared type. Platform crates implement the trait.
- Core never imports a platform crate, and platform crates never import each other. CI fails if
  `cargo tree -p agent-desktop-core` names a platform crate.
- Only two crates wire a platform to core: the binary (`src/`) and the FFI crate.
- The platform is chosen at compile time by `#[cfg(target_os)]` in `build_adapter()` (`src/main.rs`,
  `crates/ffi/src/adapter.rs`) with target-gated dependencies in `src/Cargo.toml`
  (`[target.'cfg(target_os = "macos")'.dependencies]`), never unconditional dependencies behind source `cfg`s.
- `PlatformAdapter` is split across `crates/core/src/adapter/` (`mod.rs` plus the `actions`, `input`, `observation` and
  `system` fragments). Every method defaults to `AdapterError::not_supported`, so an adapter implements only what it
  supports. Strict resolution (`resolve_element_strict*`) returns `STALE_REF` for zero matches and `AMBIGUOUS_TARGET`
  for two or more.
- Core must run on every OS. A `#[cfg]` branch in core that no CI lane executes is a hypothesis, not shipped code: add
  a lane or move it behind `PlatformAdapter`.

**Dispatch.** `dispatch()` in `src/dispatch/mod.rs` is a direct `match` that calls each command's `execute()` in
`crates/core/src/commands/`. There is no command trait or registry. Batch is not a second dispatcher: it deserializes
JSON entries into the same `Commands` enum, runs the same `CommandPolicy` preflight and calls the same `dispatch()`.

**MCP.** `agent-desktop mcp` (`src/mcp/`) is not a second command surface. It reads the clap command tree at runtime:
each leaf command is one tool, its schema comes from the command's clap arguments and help, and a call rebuilds the
argv and runs this binary as a child process. A command added to or removed from `Commands` appears in or disappears
from the MCP tool list with no MCP change. `mcp` itself is attached to the root command in `main.rs`, outside
`Commands`, so it is never a tool, a batch entry or a counted command.

**Adding a command.**
1. Create `crates/core/src/commands/<name>.rs` with an `execute()` function, its tests in `<name>_tests.rs`, and
   register it in `commands/mod.rs`.
2. Add the CLI variant in `src/cli/mod.rs` and its arguments under `src/cli_args/`.
3. Add its arm to `dispatch()` and to `policy_for()` in `src/command_policy/mod.rs`. Both matches are exhaustive.
4. Add its name to `parse_command()` in `src/batch/mod.rs`; `every_cli_subcommand_is_known_to_batch_parser` fails
   otherwise. Add it to the surface lists in `src/cli/contract_command_surface_tests.rs`.
5. Update the command counts in `README.md` and in this file; `src/cli/doc_literal_drift_tests.rs` checks them.
6. A new `Action` variant goes in `crates/core/src/actions/action.rs`. A new adapter method goes in the matching
   `PlatformAdapter` fragment with a `not_supported` default.
7. Update the matching skill in the same change: `skills/agent-desktop/` for cross-platform behavior, the platform
   skill for what differs, `skills/agent-desktop-ffi/` for the C ABI. The skills compile into the binary and are what
   agents read.

**Crate layout.** Core's root holds only `lib.rs` and domain folders named after `CONCEPTS.md` words: `actionability`,
`actions`, `adapter`, `commands`, `context`, `cursor_overlay`, `input`, `locator`, `notifications`, `ref_action`,
`refs`, `response`, `session`, `snapshot`, `storage`, `system`, `trace`, `tree` and `wait`.
- A platform crate's root holds `lib.rs`, `adapter.rs` (the trait impl) and five layer folders, plus `bin/` where a
  helper binary exists. `tree/` reads, traverses and resolves the UI; `actions/` acts on elements; `input/`
  synthesizes raw keyboard, mouse and clipboard input; `system/` handles app lifecycle, windows, permissions and
  screenshots; `notifications/` handles the OS notification surface.
- Inside a layer, a concept with four or more source files gets a subfolder named from the shared vocabulary
  (`resolve`, `walk`, `properties`, `select`, `scroll`, `clipboard`, `keyboard`, `mouse`, `window`, `capture`, ...).
  File names keep their prefix (`system/window/window_ops.rs`). A file named like its folder becomes its `mod.rs`.
- Tests sit beside their code as `foo_tests.rs`, declared from `foo.rs` with
  `#[cfg(test)] #[path = "foo_tests.rs"] mod tests;`.
- Capability impls live in `adapter.rs` or in the matching layer's `adapter.rs`.

**Grounding rule.** `scripts/check-architecture.sh` (rules in `scripts/check_architecture.py`) runs in the pre-commit
hook and in CI next to the source rules. Before it scans, it plants a violation of every rule, so a rule that stops
detecting fails the gate. It fails when core depends on a platform or OS crate, a platform crate reaches another,
core gains OS-conditional code outside its allow-list, a crate's top-level layout drifts, a capability is implemented
in the wrong layer, core domains reach `commands/`, or a test file is not declared beside its code. Its lists (core
dependencies, core domains, binary folders, OS allow-list) change only in review. The CI `cargo tree` isolation steps
remain the transitive check.

## Coding standards

- **400 lines at most per hand-written `.rs` file** (`scripts/check-rust-file-size.sh`). Split by responsibility.
  A generated `.rs` file with an `@generated` marker in its first five lines is exempt, and the fix goes in the
  generator, not the output. Probe `.ps1` scripts are exempt. The C header is generated by cbindgen and checked by CI
  for drift: change the Rust ABI or `crates/ffi/cbindgen.toml` and regenerate it with `scripts/update-ffi-header.sh`,
  never edit it by hand.
- **No inline comments.** Names carry the meaning. Standalone `//` lines, end-of-line `//` comments and non-doc
  `/* */` blocks are all rejected. The allowed forms are `///` on public items, only when the name is not enough, and
  `//!` module docs. `scripts/check-rust-file-size.sh` enforces this together with the size cap, through
  `scripts/check_rust_comments.py`.
- **No delivery-plan references in `crates/**` or `src/**`**: no phase, sub-phase, plan decision id (`KTD<n>`) or plan
  unit id (`U<n>`). Write what is true about the code and why. Probe ledger row ids such as `A15-7` are allowed and
  encouraged. `scripts/check-no-phase-references.sh` enforces this.
- **One domain struct or enum per file** (`node.rs` holds `AccessibilityNode`). **One command per file**, named after
  the command.
- **At most 7 fields per struct and 5 parameters per function.** Use a config struct or a builder.
- **Explicit `pub` boundaries.** Only `lib.rs` re-exports. Internal modules are `pub(crate)`. No wildcard re-exports.
- **Naming.** Crates are `agent-desktop-<name>`; module files are singular `snake_case`; types are `PascalCase`;
  functions are verb-first `snake_case`; constants are `SCREAMING_SNAKE_CASE`; CLI flags are kebab-case.

**Errors.**
- No `unwrap()`, `expect()` or `panic!` outside tests; panics are test-only. Propagate with `?` or match.
- Adapter functions return `Result<T, AdapterError>`. Command handlers return `Result<serde_json::Value, AppError>`.
  `main()` turns an `AppError` into the JSON envelope and the exit code.
- An error carries `code` (`ErrorCode`), `message`, and optional `suggestion`, `platform_detail` and `details`, plus
  its delivery disposition.
- Codes: `PERM_DENIED`, `ELEMENT_NOT_FOUND`, `APP_NOT_FOUND`, `ACTION_FAILED`, `ACTION_NOT_SUPPORTED`, `STALE_REF`,
  `AMBIGUOUS_TARGET`, `WINDOW_NOT_FOUND`, `PLATFORM_NOT_SUPPORTED`, `TIMEOUT`, `INVALID_ARGS`,
  `NOTIFICATION_NOT_FOUND`, `SNAPSHOT_NOT_FOUND`, `SANDBOX_NOT_FOUND`, `POLICY_DENIED`, `APP_UNRESPONSIVE`,
  `INTERNAL`.
- Exit codes: `0` success, `1` structured error, `2` argument or parse error.

## Output contract

Every command prints one envelope. `docs/json-output.md` holds the full contract.

```json
{ "version": "2.6", "ok": true, "command": "snapshot",
  "data": { "app": "Finder", "snapshot_id": "s8f3k2p9", "ref_count": 14, "complete": true, "tree": { } } }
```

```json
{ "version": "2.6", "ok": false, "command": "click",
  "error": { "code": "STALE_REF", "message": "...", "suggestion": "...",
             "recovery": { "strategy": "refresh_snapshot_then_retry_original", "retryable": true,
                           "requires_fresh_snapshot": true },
             "disposition": { "delivery": "not_delivered", "retry": "safe" } } }
```

- Omit `None` fields and empty arrays. Compact mode omits bounds. `ref_count` and `tree` live inside `data`.
- Snapshot `data.window` is present for window-owned surfaces. macOS `menu` and `menubar` snapshots are application-owned and omit it.
- Every snapshot carries `data.complete`. A snapshot that runs out of observation budget succeeds with
  `"complete": false`, `"truncated": true`, `"nodes_observed"` and the tree it saw; each cut node carries
  `"subtree_truncated": true`. A `--root` drill-down returns `TIMEOUT` instead of a partial tree.
- Pointer, drag, clipboard, close-app and window commands return the adapter's `OperationReport` as `data`.
  `delivered_verified` needs a postcondition read, `delivered_unverified` means a completed dispatch without one, and
  `not_delivered` is only for an operation already observed as satisfied. Core never adds an unconditional success
  flag such as `clicked`.
- Use `recovery.strategy` only when `disposition.retry` is `safe`.

## Refs and state

`CONCEPTS.md` defines refs, snapshots, sessions, cursors and traces. These rules are the ones code most often breaks:

- Refs are snapshot-qualified (`@s8f3k2p9:e1`) and allocated depth-first. Only the qualified form is accepted as
  input; a bare `@e1` fails with `INVALID_ARGS`. `@eN` is the internal RefMap key only.
- An element gets a ref when its role is interactive (`INTERACTIVE_ROLES` in `crates/core/src/tree/roles.rs`) or it
  advertises a primary action. `SetFocus`, `RightClick` and `ScrollTo` alone do not qualify, because web runtimes
  advertise them on nearly every node.
- Actions re-identify the element one of two ways. A genuine element token resolves through the adapter, which owns
  re-identification on that platform (macOS). Every other ref resolves from its capture proof: role plus every
  recorded stable field, that is native id, stable name and description, counted over one complete observation of the
  window it was captured from. A ref that was not unique at capture is refused before the application is read. Zero
  live matches is `STALE_REF`, two or more is `AMBIGUOUS_TARGET`, and control values and bounds are never identity.
- All state lives under one root, `~/.agent-desktop` by default. `AGENT_DESKTOP_HOME` relocates it
  (`crates/core/src/storage/state_root.rs`). Refmaps live at `snapshots/<snapshot_id>/refmap.json`, capped at 1 MB each; the
  store keeps the newest 128 snapshots per namespace and prunes to 96. Command code goes through `RefStore`, which
  only reads the legacy `last_refmap.json` to migrate it.
- A session is selected by `--session`, then `AGENT_DESKTOP_SESSION`, then none. `session start` does not activate a
  session for later processes; pass its id. Snapshot lookup never searches another session's namespace.

## macOS adapter gotchas

- macOS reuses `AXUIElementRef` pointers across sibling branches. Guard traversal with an ancestor-path set, never a
  global visited set, or real subtrees disappear.
- `AXElement` keeps its pointer `pub(crate)` to prevent a double free. `Clone` must `CFRetain` and `Drop` must
  `CFRelease`.
- Read attributes in batches with `AXUIElementCopyMultipleAttributeValues`, not one call per attribute.

## Testing and CI

- Unit tests use small purpose-built adapter stubs (see `crates/core/src/adapter/test_support.rs`). Golden JSON in
  `tests/fixtures/` guards serialization.
- The E2E harnesses (`tests/e2e/`, `tests/e2e-windows/`, `tests/e2e-linux/`) drive the built binary against real
  apps. They check every effect by independent observation, never by the command's own `ok: true`. The macOS harness
  covers every ref action in headless and `--headed` mode.
- CI runs fmt, the MSRV build, the core cross-compile checks, clippy and tests per OS, the core isolation check, a
  15 MB binary size check and the FFI header and panic guards.

## Command surface

61 commands spanning App/Window, Observation, Interaction, Scroll, Keyboard, Mouse, Notifications, Clipb
… (truncated for raw capture) …

### CONTRIBUTING.md
# Contributing to agent-desktop

agent-desktop is a Rust CLI and C library. It reads native accessibility trees and returns structured JSON with ref-based element ids, so AI agents can observe and act on desktop apps.

## Contributions that fit

- Bug fixes, such as wrong JSON output, incorrect ref resolution, or `STALE_REF` on a stable target.
- New commands. Follow the steps in the Architecture section of [AGENTS.md](AGENTS.md#architecture).
- Platform adapter fixes and features for macOS, Windows and Linux. Each adapter implements `PlatformAdapter`.
- App-specific quirks, such as Electron or game engine edge cases, documented under `skills/`.
- Docs and skill files. Keep `skills/agent-desktop*/` accurate when behavior changes.

Out of scope: embedding LLMs, GUI or TUI interfaces, browser automation (use agent-browser for that), and macro recording.

## Code of conduct

Follow the [Code of Conduct](CODE_OF_CONDUCT.md).

## Prerequisites

| Requirement | Notes |
|---|---|
| Rust toolchain | 1.89.0, pinned in `rust-toolchain.toml`. `rust-version` 1.89 is the MSRV. `rustup` installs the pinned channel. |
| macOS 13 or later | Needed to build and run the macOS adapter (`crates/macos/`). Requires the Xcode command-line tools. |
| Windows | Builds the Windows adapter (`crates/windows/`). Windows only. Requires the MSVC build tools. |
| Linux | Builds the Linux adapter (`crates/linux/`). Linux only. Live tests need an AT-SPI session. See `tests/e2e-linux/README.md`. |
| Python 3 | `scripts/check-rust-file-size.sh` runs a Python helper and fails when no Python 3 is on `PATH`. |
| Accessibility permission | macOS, for integration and E2E tests against real apps. Add the terminal you test from under **System Settings > Privacy & Security > Accessibility**. |
| Screen Recording permission | macOS, for `screenshot` tests. Add the terminal under **System Settings > Privacy & Security > Screen Recording**. |

## Getting started

Clone the repository and turn on the pre-commit hook. Run the `git config` line once per clone.

```bash
git clone https://github.com/vercel-labs/agent-desktop
cd agent-desktop
git config core.hooksPath .githooks
```

Every platform adapter compiles only on its own OS, and the workspace names all three. An unscoped `cargo build` or `cargo test --workspace` fails on every host, so scope cargo to the host's packages. The example uses macOS. On Windows, replace `agent-desktop-macos` with `agent-desktop-windows`. On Linux, use `agent-desktop-linux`.

```bash
HOST_PKGS=(-p agent-desktop-core -p agent-desktop-macos -p agent-desktop -p agent-desktop-ffi)

cargo build "${HOST_PKGS[@]}"                  # debug build
cargo build --release -p agent-desktop         # release CLI; CI fails it above 15 MB
./target/release/agent-desktop snapshot --app Finder -i
```

`HOST_PKGS` is an array, so each entry expands to a separate argument in bash and zsh. zsh is the macOS default shell.

## Quality gates

Every gate below must pass before a PR merges. Set `HOST_PKGS` as shown above.

```bash
cargo fmt --all -- --check
cargo clippy "${HOST_PKGS[@]}" --all-targets -- -D warnings
cargo test "${HOST_PKGS[@]}" --lib             # adapter stubs and golden fixtures; skips the binary crate
cargo test -p agent-desktop                    # CLI contract, dispatch, batch and policy tests
cargo test -p agent-desktop-ffi --tests        # C ABI, enum fuzzing and out-param zeroing
cargo tree -p agent-desktop-core               # must name no platform crate
AGENT_DESKTOP_E2E_EXCLUSIVE=1 bash tests/e2e/run.sh   # macOS only; needs an exclusive desktop and Accessibility permission
```

CI runs its test steps through `scripts/cargo-test-isolated-home.sh`, which gives cargo a throwaway `HOME`, so tests never touch `~/.agent-desktop`. The pre-commit hook does the same for its `--lib` step. Run the script locally for the same isolation:

```bash
scripts/cargo-test-isolated-home.sh test "${HOST_PKGS[@]}" --lib
```

`tests/e2e/run.sh` builds the release CLI, the macOS helper and the FFI library itself. It refuses to run without `AGENT_DESKTOP_E2E_EXCLUSIVE=1`, because headed cases move the real cursor. See `tests/e2e/README.md` for what it asserts and how to add a scenario.

CI also checks what a local run can miss:

- The 15 MB limit on each shipped executable.
- The Rust 1.89 MSRV build.
- Drift between the committed header `crates/ffi/include/agent_desktop.h` and the Rust ABI. Regenerate it with `scripts/update-ffi-header.sh`, which needs cbindgen 0.29.4.
- The `cargo-deny` policy in `deny.toml`.
- Secret scanning and workflow linting.

## Pre-commit hook

`.githooks/pre-commit` mirrors the CI gates. The script is the authoritative list. For a commit that stages `.rs` or `.toml` files, the hook runs these over the host's package set:

- `scripts/check-rust-file-size.sh`, `scripts/check-architecture.sh`, `scripts/check-no-phase-references.sh`, `scripts/check-stale-ref-constructor-misuse.sh` and `scripts/check-ci-hygiene.sh`
- `cargo fmt --all -- --check`
- Clippy with `-D warnings`
- The `--lib` tests

When the commit touches `crates/ffi/`, the hook also runs the stub-adapter passthrough test and the cbindgen header-drift check. The drift check is skipped when cbindgen 0.29.4 is not installed. CI still runs it.

A commit with no Rust or FFI changes that touches `scripts/`, `.githooks/`, `.github/workflows/` or `tests/e2e-linux/` runs the Bash 3 compatibility, no-phase-reference and CI hygiene checks.

Bypass the hook only in an emergency:

```bash
git commit --no-verify
# or
SKIP_PRECOMMIT=1 git commit -m "..."
```

## Engineering rules

[AGENTS.md](AGENTS.md) holds the engineering rules for people and coding agents. They cover Conventional Commits, the 400-line cap per Rust file, no inline comments, no delivery-plan references in shipped source, one domain type per file, error handling, core isolation and the steps for adding a command. The hook and CI enforce most of them.

Skills stay in sync. A new command or a changed CLI flag must update the matching skill. Cross-platform behavior goes in `skills/agent-desktop/`. Platform behavior goes in `skills/agent-desktop-macos/`, `skills/agent-desktop-windows/` or `skills/agent-desktop-linux/`. C ABI changes go in `skills/agent-desktop-ffi/`. The binary embeds these skills and agents read them, so they must match the code.

## Submitting a pull request

1. Branch from `main` and open the PR into `main`. This applies to every platform, core, FFI and Linux work.
2. Keep each PR to one logical change. Separate refactors from features.
3. Pass every quality gate locally before pushing.
4. Use a Conventional Commit title. The squash merge uses it as the commit message.
5. Link related issues with `Fixes #N` or `Refs #N` in the description.
6. If you changed a crate dependency, check that `cargo tree -p agent-desktop-core` is still clean.
7. CI runs on every push. A red CI blocks the merge.

## Publishing source and diagnostic evidence

Publish from a reviewed Git revision or through the release workflow. Never upload the working directory or local internal-document archives. Ignored files can hold agent settings, transcripts, screenshots and personal file paths. Review browser captures and demo recordings before adding them to Git. Ignore rules only stop accidental staging. They do not sanitize files or block force-adds.

Run the secret and privacy scan before publishing. It is gitleaks with `.gitleaks.toml`. Its regression check is `node scripts/check-gitleaks-policy.mjs ./gitleaks`. Credentials must stay detectable in lockfiles, fixtures and lines that also contain safe example values. Review media by eye. A text scanner cannot show that a video, screenshot or audio track is safe.

`.gitleaksignore` holds two exact fingerprints for Windows machine SIDs in an old E2E plan. Those SIDs are not in the current tree and are not credentials. The entries record that the SIDs exist in published history. They do not erase that history, and they do not cover new SIDs, other commits or real credentials. Do not replace them with broad path or rule exclusions.

Commits keep the author and committer name and email. To keep a personal address out of future commits, set your Git email to your verified GitHub noreply address. Changing local Git config does not rewrite history, and existing attribution is not a credential leak. Do not rewrite shared history to clear an audit warning.

## Reporting bugs and security issues

Bugs and feature requests: use the [issue templates](https://github.com/vercel-labs/agent-desktop/issues/new/choose). [SUPPORT.md](SUPPORT.md) lists what to include.

Security vulnerabilities: do not open a public issue. Follow [SECURITY.md](SECURITY.md).

## Writing with AI coding agents

If an AI coding agent writes any prose in your contribution (docs, READMEs, skills, changelog entries, commit messages, PR descriptions or issues), it must use the [`technical-writer` skill](.agents/skills/technical-writer/SKILL.md). The skill sets the repo's voice and asks agents to check technical claims against the source. AGENTS.md tells agents to use it.

## License

Contributions are licensed under the [Apache-2.0 License](LICENSE) that covers this project.


## Top-level structure
- `.agents/` — agent skill tooling (e.g. technical-writer)
- `.claude`
- `.gitattributes`
- `.githooks/`
- `.github/`
- `.gitignore`
- `.gitleaks.toml`
- `.gitleaksignore`
- `AGENTS.md` — agent contributor contract + architecture
- `CHANGELOG.md`
- `CODE_OF_CONDUCT.md`
- `CONCEPTS.md` — domain vocabulary (snapshot, refs, evidence, roles)
- `CONTRIBUTING.md` — build/test gates per platform
- `Cargo.lock`
- `Cargo.toml`
- `LICENSE`
- `README.md`
- `SECURITY.md`
- `SUPPORT.md`
- `apps/` — Geistdocs site (agent-browser.dev/desktop)
- `assets/`
- `benchmarks/`
- `clippy.toml`
- `crates/` — core + macos/windows/linux adapters + ffi
- `deny.toml`
- `docs/` — install, json-output, faq, releasing, solutions/
- `npm/` — npm package launcher + postinstall
- `probes/` — platform measurement evidence
- `providers/` — sandbox providers (macos)
- `rust-toolchain.toml`
- `scripts/`
- `skills/` — compiled-in agent skills (desktop, platform, ffi, jev-desktop)
- `src/` — CLI binary, dispatch, MCP, batch, policy
- `tests/` — golden fixtures + E2E harnesses

### crates/
- `core/` — PlatformAdapter trait, shared types, one file per command
- `ffi/` — C library + committed header
- `linux/` — AT-SPI adapter
- `macos/` — AX API adapter
- `windows/` — UI Automation adapter

### src/
- `Cargo.toml`
- `batch/` — JSON batch runner over same Commands enum
- `cli/` — clap command tree
- `cli_args/`
- `command_policy/` — preflight policy_for()
- `diagnostic/`
- `dispatch/` — direct match → command execute()
- `main.rs`
- `mcp/` — stdio MCP server wrapping CLI commands as tools
- `tests/`
- `visual_debug/`

### skills/
- `agent-desktop-ffi/`
- `agent-desktop-linux/`
- `agent-desktop-macos/`
- `agent-desktop-windows/`
- `agent-desktop/`
- `jev-desktop/`

### docs/
- `faq.md`
- `install.md`
- `json-output.md`
- `releasing.md`
- `solutions/`

### providers/
- `macos/`
