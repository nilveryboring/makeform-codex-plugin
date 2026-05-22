# Makeform Codex Plugin

This repo-local plugin packages Makeform MCP access for Codex.

## Install For Local Testing

From the repo root:

```bash
codex plugin marketplace add .
```

Then restart Codex, open Plugins, choose the `Makeform` marketplace, and install `Makeform`.

For public or team installs after this marketplace is published:

```bash
codex plugin marketplace add nilveryboring/makeform-codex-plugin --ref main
```

Set an API key before using the plugin:

```bash
export MAKEFORM_API_KEY=mf_...
```

## What It Bundles

- `.mcp.json`: registers `https://mcp.makeform.ai` as the Makeform MCP server.
- `skills/makeform/SKILL.md`: teaches Codex the safe Makeform workflow.
- `.codex-plugin/plugin.json`: plugin metadata for Codex install surfaces.

For direct MCP setup without the plugin:

```bash
codex mcp add makeform --url https://mcp.makeform.ai --bearer-token-env-var MAKEFORM_API_KEY
```
