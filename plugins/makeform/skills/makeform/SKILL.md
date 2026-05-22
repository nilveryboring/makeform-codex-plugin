---
name: makeform
description: Use when Codex should create, inspect, edit, publish, analyze, or export Makeform forms through the bundled Makeform MCP server.
---

# Makeform

Use the bundled `makeform` MCP server for Makeform workspace work. The server URL is `https://mcp.makeform.ai` and authentication comes from `MAKEFORM_API_KEY`.

## First Moves

1. Call `makeform.guide` first when available. It is the canonical operating manual for current tool names, workflows, and safety rules.
2. Call `workspace.info` before writes so you know the workspace, role, and plan context.
3. Call `form.list` to find candidate forms, then `form.get` before updating, publishing, inspecting submissions, or analyzing metrics.

## Safe Form Changes

- Prefer drafts. Do not publish unless the user explicitly asks to publish.
- For deterministic full-config edits, use `form.draft.propose` first. Apply with `form.draft.apply` only after the user confirms the proposed change and token.
- For AI-assisted edits, use `form.edit.propose` first. Apply with `form.edit.apply` only after confirmation.
- For publishing, use `form.publish.propose` first. Apply with `form.publish.apply` only after confirmation and only when validation output is acceptable.
- If a tool reports stale state, fetch the form again and propose a fresh change.

## Data Boundaries

- Submission tools can expose respondent PII. Fetch or export only the data the user asked for.
- Summarize sensitive submission data instead of dumping raw rows unless raw rows are explicitly requested.
- Never log or repeat API keys, action tokens, bearer tokens, or respondent secrets.
- Destructive form deletion is dashboard-only unless a future MCP guide explicitly says otherwise.

## Useful Paths

- First run: `makeform.guide` -> `workspace.info` -> `form.list`
- Create form: `workspace.info` -> `form.create` -> `form.get`
- Inspect form: `form.list` -> `form.get`
- Update draft: `form.get` -> `form.draft.propose` -> confirmation -> `form.draft.apply`
- AI edit: `form.get` -> `form.edit.propose` -> confirmation -> `form.edit.apply`
- Publish: `form.get` -> `form.publish.propose` -> confirmation -> `form.publish.apply`
- Submissions: `form.list` -> `submission.stats` -> `submission.list`
- Export: `form.list` -> `submission.export`
- Analytics: `form.list` -> `analytics.summary` -> `analytics.trend`

## If The MCP Server Is Missing

Tell the user to install or enable the Makeform plugin and set `MAKEFORM_API_KEY`. For direct MCP setup, use:

```bash
codex mcp add makeform --url https://mcp.makeform.ai --bearer-token-env-var MAKEFORM_API_KEY
```
