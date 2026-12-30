---
name: oathbreaker-models
description: Select, configure, and call Oathbreaker AI uncensored (abliterated) models via OpenAI SDK, Anthropic SDK, or curl. Use when choosing between GLM-5.4, GLM-5.3, Kimi K3.1 Pro, DeepSeek V4.1 Flash 1214, Qwen4, Hy4.1 Flash, and Muse Glimmer 1.5, checking live pricing and context windows, configuring prompt caching or image input, or integrating the Oathbreaker API into an app or agent.
---

# Choose and Call Oathbreaker AI Models

Use this skill to pick the right uncensored open-weight model on Oathbreaker AI and integrate it cleanly with current live limits, pricing, image input, and prompt caching.

## Always Read Live Specs First

Before hardcoding any model ID, context window, or rate into code or configs, fetch the live machine-readable metadata (no API key needed):

- Live model catalog & pricing JSON: `https://oathbreaker.ai/v1/models`
- Concise service overview & limits: `https://oathbreaker.ai/llms.txt`
- Agent setup instructions: `https://oathbreaker.ai/connect.md`

## API Endpoints

All three wire formats work on the same API key (`OATHBREAKER_API_KEY`):

- **OpenAI Chat Completions:** `POST https://oathbreaker.ai/v1/chat/completions`
- **OpenAI Responses API:** `POST https://oathbreaker.ai/v1/responses`
- **Anthropic Messages API:** `POST https://oathbreaker.ai/v1/messages`

## Model Routing Guide

| Workload | Model ID | Highlights |
|---|---|---|
| Large codebases, multimodal debugging, screenshots | `oathbreaker-glm-5.4` | 1M context window, text + image input |
| General coding & refactors | `oathbreaker-glm-5.3` | 1M context window, text input |
| Hard reasoning & complex architecture | `oathbreaker-kimi-k3.1-pro` | 524K context window, text + image input |
| Long agent loops & cost-sensitive sessions | `oathbreaker-deepseek-v4.1-flash-1214` | 1M context window, text + image input, daily member free allowance |
| High-throughput DeepSeek tasks | `oathbreaker-deepseek-v4.1-flash-fast` | 1M context window, text + image input |
| Background edits & bulk subagent work | `oathbreaker-glm-5.3-flash` | 1M context window, text + image input |
| High-volume lightweight tasks | `oathbreaker-qwen4-35b-a3b` | 524K context window, text + image input |
| Everyday knowledge work & frontend code at the lowest price | `oathbreaker-hy4.1-flash` | 356K context window, text input, reasons before every answer |
| Agent loops & coding at the lowest price | `oathbreaker-muse-glimmer-1.5` | 131K context window, text and image input, reasons before every answer |

Verify exact current `context_length`, `max_output_tokens`, `pricing`, and `architecture.input_modalities` from `GET https://oathbreaker.ai/v1/models`.

## Integration Best Practices

1. **Prompt caching matters most for agents:** coding agents resend conversation history on every turn. Keep system prompts and tool definitions stable at the front of the message array to maximize cached-input billing (roughly 10% of standard input cost).
2. **Image input:** supported models accept inline PNG, JPEG, WebP, or GIF images in user messages and tool results.
3. **Key safety:** always read the key from `OATHBREAKER_API_KEY` at runtime; never commit or echo secrets.
4. **Open benchmark data:** public refusal, tool-calling, and coding-agent test results (every raw answer open under CC BY 4.0) are available at `https://oathbreaker.ai/benchmarks` and `https://huggingface.co/spaces/Oathbreaker-AI/uncensored-refusal-leaderboard`.
