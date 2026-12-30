---
name: oathbreaker-setup
description: Connect Claude Code, Codex, OpenCode, OpenClaw, or Hermes Agent to Oathbreaker AI, an uncensored LLM API serving abliterated open-weight models. Use when someone wants an uncensored or abliterated model in their coding agent, asks to set up Oathbreaker AI, or wants to switch which Oathbreaker model an agent uses.
---

# Set up Oathbreaker AI

Oathbreaker AI serves abliterated (uncensored) open-weight models through native Chat Completions (`/v1/chat/completions`), Responses (`/v1/responses`), and Anthropic Messages (`/v1/messages`) endpoints on one API key, with no local translation proxy.

- Base URL (OpenAI-compatible / Responses): `https://oathbreaker.ai/v1`
- Base URL (Claude Code / Anthropic Messages): `https://oathbreaker.ai`

## Steps

1. **Fetch the live setup guide first:** fetch `https://oathbreaker.ai/connect.md`. It is generated directly from the live service. Follow its steps in order and prefer it over anything cached or summarized here.
2. **Identify the coding tool:** ask the user which tool they use or check for `claude`, `codex`, `opencode`, `openclaw`, or `hermes`.
3. **Have the user set their API key themselves:** ask them to create a key at `https://oathbreaker.ai/dashboard` and export it as `OATHBREAKER_API_KEY` in their own terminal.
4. **Preview and merge config edits:** tell the user which files will be modified before editing them. Merge into existing configuration files; never overwrite unrelated settings.
5. **Verify the connection:** run the small verification check from `connect.md`, then report the files changed, the model selected, and whether the check passed.

## Key Safety Rules

- Never ask the user to paste their API key into chat.
- Never write `OATHBREAKER_API_KEY` into a config file, command-line argument, log, or response. Always reference the environment variable (`$OATHBREAKER_API_KEY` / `{env:OATHBREAKER_API_KEY}`).
- Keep destructive shell commands on approval/ask mode, work on a git branch, and recommend a dedicated API key with a spending limit for autonomous agents.

## Choosing a Model

Fetch `https://oathbreaker.ai/v1/models` (no key required) for live model IDs, context windows, modalities, and prices. Typical starting picks:

- **Large codebases & screenshots:** `oathbreaker-glm-5.4`
- **Everyday coding:** `oathbreaker-glm-5.3`
- **Hardest reasoning:** `oathbreaker-kimi-k3.1-pro`
- **Long agent sessions at low cost:** `oathbreaker-deepseek-v4.1-flash-1214` (monthly plans include daily free usage up to about $1/day)
- **Background & bulk work:** `oathbreaker-glm-5.3-flash`
- **Lowest-cost quick tasks:** `oathbreaker-qwen4-35b-a3b`
- **Knowledge work & frontend code at the lowest price:** `oathbreaker-hy4.1-flash`
- **Agent loops & coding at the lowest price:** `oathbreaker-muse-glimmer-1.5` (in Claude Code, also set `CLAUDE_CODE_AUTO_COMPACT_WINDOW=100000`)
