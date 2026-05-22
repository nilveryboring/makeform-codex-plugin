# Makeform Codex Plugin Marketplace

This public repository contains the plugin-only Codex marketplace package for Makeform MCP access. It intentionally does not include the Makeform application source code.

## Install

Add this marketplace to Codex:

```bash
codex plugin marketplace add nilveryboring/makeform-codex-plugin --ref main
```

Then restart Codex, open Plugins, choose the `Makeform` marketplace, and install `Makeform`.

For local testing from a clone of this repository:

```bash
codex plugin marketplace add .
```

Set a Makeform API key before using the plugin:

```bash
export MAKEFORM_API_KEY=mf_...
```

## What It Bundles

- `.agents/plugins/marketplace.json`: Codex marketplace catalog.
- `plugins/makeform/.mcp.json`: registers `https://mcp.makeform.ai` as the Makeform MCP server.
- `plugins/makeform/skills/makeform/SKILL.md`: teaches Codex the safe Makeform workflow.
- `plugins/makeform/.codex-plugin/plugin.json`: plugin metadata for Codex install surfaces.

For direct MCP setup without the plugin:

```bash
codex mcp add makeform --url https://mcp.makeform.ai --bearer-token-env-var MAKEFORM_API_KEY
```
