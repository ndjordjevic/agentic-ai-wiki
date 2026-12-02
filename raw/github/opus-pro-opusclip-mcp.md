# opus-pro/opusclip-mcp

## Metadata
- Stars: 13
- Forks: 4
- Primary language: Python
- Default branch: main
- Latest release: v0.3.0 (2026-09-03)
- License: MIT License
- Homepage: https://help.opus.pro/api-reference/agent-setup
- Last pushed: 2026-11-23
- Fetched: 2026-12-02
- Final URL: https://github.com/opus-pro/opusclip-mcp

## Description
OpusClip MCP — turn long videos into AI-curated short clips, from your agent. Hosted (remote) MCP server.

## README
# OpusClip MCP

<!-- mcp-name: io.github.opus-pro/opusclip -->

[![smithery badge](https://smithery.ai/badge/opusclip/opusclip)](https://smithery.ai/servers/opusclip/opusclip)
[![PyPI](https://img.shields.io/pypi/v/opusclip-mcp)](https://pypi.org/project/opusclip-mcp/)

Turn long videos into AI-curated short clips — from your agent. Submit a video file or
URL and OpusClip finds the best moments, adds captions, reframes to vertical, and returns
ready-to-post clips. It can also generate thumbnails and social copy, pull transcripts,
and schedule posts to your connected social accounts.

**OpusClip is a hosted (remote) MCP server** — nothing to build or run locally.
Authentication is OAuth, handled in the browser on first use. No API keys required.

- **Endpoint:** `https://mcp.opus.pro/mcp` (Streamable HTTP + OAuth)
- **Docs:** https://help.opus.pro/api-reference/agent-setup

## Quick start

Add OpusClip to your MCP client's config:

```json
{
  "mcpServers": {
    "opusclip": {
      "url": "https://mcp.opus.pro/mcp"
    }
  }
}
```

For stdio-only clients, use the npm launcher instead:

```json
{
  "mcpServers": {
    "opusclip": {
      "command": "npx",
      "args": ["-y", "@opusclip/mcp"]
    }
  }
}
```

Or the PyPI launcher, if you prefer Python tooling ([`uvx`](https://docs.astral.sh/uv/)):

```json
{
  "mcpServers": {
    "opusclip": {
      "command": "uvx",
      "args": ["opusclip-mcp"]
    }
  }
}
```

Both launchers proxy stdio to the hosted endpoint via
[mcp-remote](https://www.npmjs.com/package/mcp-remote), so the Python launcher also
needs Node.js >= 18 on PATH.

On the first tool call, a browser window opens to sign in to your OpusClip account and
approve access.

### Per-client setup

| Client | How |
| --- | --- |
| **Claude.ai / Claude Desktop** | Settings → Connectors → add a custom connector with the URL above |
| **Cursor** | Settings → Tools & MCP → New MCP Server, or the one-click **Add to Cursor** button in our [docs](https://help.opus.pro/api-reference/agent-setup) |
| **Cline** | Add the config above to `cline_mcp_settings.json` (see [llms-install.md](./llms-install.md)) |
| **Claude Code** | `claude mcp add --transport http opusclip https://mcp.opus.pro/mcp` |

## What you can do

- **Curate** — submit a video (file or URL) and get AI-picked clips scored for virality
- **Edit** — apply an editing script (trim, reframe, layout, captions) to a clip
- **Caption & transcript** — pull the transcript, generate styled captions
- **Thumbnails** — generate thumbnail options for a clip
- **Social copy** — generate titles, descriptions, and hashtags per platform
- **Collections** — group clips and export them
- **Schedule & publish** — post or schedule clips to connected social accounts
- **Usage** — check your remaining credits and plan

See the full tool reference in the [OpusClip API docs](https://help.opus.pro/api-reference/agent-setup).

## Registry

This server is listed in the official MCP Registry as `io.github.opus-pro/opusclip`
(see [`server.json`](./server.json)).

## License

[MIT](./LICENSE) © Opusclip Inc.

## Docs

### llms-install.md
# Installing the OpusClip MCP server

OpusClip is a **remote** MCP server — it is hosted, so there is nothing to build or
run locally. Authentication is **OAuth**, handled in the browser on first use. No API
keys or environment variables are required.

## Add it to Cline

Cline connects to remote servers over Streamable HTTP. Add this to
`cline_mcp_settings.json` (Cline panel → MCP Servers → Configure → Configure MCP Servers),
or use the **Remote Servers** tab: Server Name `opusclip`, Server URL
`https://mcp.opus.pro/mcp`, Add Server.

```json
{
  "mcpServers": {
    "opusclip": {
      "type": "streamableHttp",
      "url": "https://mcp.opus.pro/mcp",
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

No token or `headers` are needed — the server uses OAuth, and Cline opens the browser
sign-in automatically on the first tool call.

## Other MCP clients

Most clients accept the endpoint URL directly:

```json
{
  "mcpServers": {
    "opusclip": {
      "url": "https://mcp.opus.pro/mcp"
    }
  }
}
```

For clients that only speak stdio, use the npm launcher instead:

```json
{
  "mcpServers": {
    "opusclip": {
      "command": "npx",
      "args": ["-y", "@opusclip/mcp"]
    }
  }
}
```

## First run

On the first tool call, a browser window opens to sign in to your OpusClip account and
approve access. After that, the agent can submit videos, curate and edit clips, generate
thumbnails and social copy, pull transcripts, and schedule posts to connected social
accounts.

Settings files by client: `.cursor/mcp.json` (Cursor), `cline_mcp_settings.json` (Cline),
`claude_desktop_config.json` (Claude Desktop).

### package.json
```json
{
  "name": "@opusclip/mcp",
  "version": "0.4.0",
  "description": "Connect your agent to OpusClip — turn long videos into AI-curated short clips.",
  "type": "module",
  "bin": {
    "opusclip-mcp": "bin.mjs"
  },
  "mcpName": "io.github.opus-pro/opusclip",
  "files": [
    "bin.mjs",
    "README.md"
  ],
  "keywords": [
    "mcp",
    "modelcontextprotocol",
    "opusclip",
    "video",
    "clips",
    "agent",
    "ai"
  ],
  "homepage": "https://help.opus.pro/api-reference/agent-setup",
  "repository": {
    "type": "git",
    "url": "git+https://github.com/opus-pro/opusclip-mcp.git"
  },
  "bugs": {
    "url": "https://github.com/opus-pro/opusclip-mcp/issues"
  },
  "license": "MIT",
  "engines": {
    "node": ">=18"
  },
  "dependencies": {
    "mcp-remote": "^0.1.38"
  }
}
```

### pyproject.toml
```toml
[build-system]
requires = ["hatchling"]
build-backend = "hatchling.build"

[project]
name = "opusclip-mcp"
version = "0.4.0"
description = "Connect your agent to OpusClip — turn long videos into AI-curated short clips."
readme = "README.md"
license = "MIT"
license-files = ["LICENSE"]
requires-python = ">=3.9"
keywords = ["mcp", "modelcontextprotocol", "opusclip", "video", "clips", "agent", "ai"]
classifiers = [
  "Development Status :: 4 - Beta",
  "Intended Audience :: Developers",
  "Operating System :: OS Independent",
  "Programming Language :: Python :: 3",
  "Topic :: Multimedia :: Video",
]

[project.urls]
Homepage = "https://help.opus.pro/api-reference/agent-setup"
Repository = "https://github.com/opus-pro/opusclip-mcp"
Issues = "https://github.com/opus-pro/opusclip-mcp/issues"

[project.scripts]
opusclip-mcp = "opusclip_mcp:main"

[tool.hatch.build.targets.wheel]
packages = ["src/opusclip_mcp"]
```

### server.json
```json
{
  "$schema": "https://static.modelcontextprotocol.io/schemas/2025-12-11/server.schema.json",
  "name": "io.github.opus-pro/opusclip",
  "title": "OpusClip",
  "description": "Turn long videos into AI-curated short clips: caption, reframe, thumbnail, schedule, and publish.",
  "version": "0.4.0",
  "websiteUrl": "https://help.opus.pro/api-reference/agent-setup",
  "repository": {
    "url": "https://github.com/opus-pro/opusclip-mcp",
    "source": "github"
  },
  "remotes": [
    {
      "type": "streamable-http",
      "url": "https://mcp.opus.pro/mcp"
    }
  ],
  "packages": [
    {
      "registryType": "npm",
      "identifier": "@opusclip/mcp",
      "version": "0.4.0",
      "transport": {
        "type": "stdio"
      }
    },
    {
      "registryType": "pypi",
      "identifier": "opusclip-mcp",
      "version": "0.4.0",
      "transport": {
        "type": "stdio"
      }
    }
  ],
  "_meta": {
    "io.modelcontextprotocol.registry/publisher-provided": {
      "tags": ["video", "video-editing", "content-creation", "social-media", "short-form-video", "media"]
    }
  }
}
```

### .mcp.json
```json
{
  "mcpServers": {
    "opusclip": {
      "type": "http",
      "url": "https://mcp.opus.pro/mcp",
      "note": "Official hosted OpusClip MCP server (full tool surface). Browser-based OAuth on first connection; no API key or local helper required."
    }
  }
}
```

## Top-level structure
- `.cursor-plugin/` — `plugin.json`: Cursor plugin manifest (name `opusclip`, version 0.4.0, points at `https://mcp.opus.pro/mcp`)
- `.grok-plugin/` — `plugin.json`: Grok Build plugin manifest (version 0.4.0)
- `.github/` — `workflows/` (CI)
- `.gitignore`
- `.mcp.json` — hosted MCP server config (`type: http`, `https://mcp.opus.pro/mcp`)
- `LICENSE` — MIT
- `README.md`
- `assets/` — `logo-400.png`
- `bin.mjs` — npm launcher (stdio proxy to the hosted endpoint via mcp-remote)
- `llms-install.md` — install instructions for Cline and other MCP clients
- `mcp.json`
- `package.json` — npm package `@opusclip/mcp` 0.4.0
- `pyproject.toml` — PyPI package `opusclip-mcp` 0.4.0 (hatchling)
- `server.json` — MCP Registry manifest (`io.github.opus-pro/opusclip`)
- `src/` — `opusclip_mcp/__init__.py` (Python launcher)
