# Oathbreaker Skills

Official agent skills that teach coding agents — **Claude Code**, **Codex**, **OpenCode**, **OpenClaw**, and **Hermes Agent** — how to connect to and use [Oathbreaker AI](https://oathbreaker.ai/?utm_source=github&utm_medium=repo&utm_campaign=oathbreaker-skills), an uncensored LLM API serving abliterated open-weight models (`GLM-5.4`, `GLM-5.3`, `Kimi K3.1 Pro`, `DeepSeek V4.1 Flash 1214`, `Qwen4 35B-A3B`).

## Install

```bash
npx skills add Oathbreaker-AI/oathbreaker-skills
```

Then ask your coding agent:

> "Set me up with Oathbreaker AI."

## Included Skills

| Skill | Purpose |
|---|---|
| [`oathbreaker-setup`](skills/oathbreaker-setup/SKILL.md) | Fetches live `https://oathbreaker.ai/connect.md` and configures Claude Code, Codex, OpenCode, OpenClaw, or Hermes safely without touching or logging your API key. |
| [`oathbreaker-models`](skills/oathbreaker-models/SKILL.md) | Fetches live `https://oathbreaker.ai/v1/models` and helps choose the right Oathbreaker model, endpoint format, image input, and prompt-caching setup. |

Both skills read live service metadata (`/connect.md`, `/v1/models`, `/llms.txt`) instead of relying on stale hardcoded prices or context limits.

## Links

- **Get an API key:** [oathbreaker.ai/dashboard](https://oathbreaker.ai/dashboard?utm_source=github&utm_medium=repo&utm_campaign=oathbreaker-skills)
- **Live models & pricing:** [oathbreaker.ai/models](https://oathbreaker.ai/models?utm_source=github&utm_medium=repo&utm_campaign=oathbreaker-skills)
- **Refusal & agent leaderboard:** [Oathbreaker-AI/uncensored-refusal-leaderboard](https://huggingface.co/spaces/Oathbreaker-AI/uncensored-refusal-leaderboard)
- **Open benchmark harness & data:** [Oathbreaker-AI/quality-report](https://github.com/Oathbreaker-AI/quality-report) · [Oathbreaker-AI/uncensored-llm-benchmark](https://huggingface.co/datasets/Oathbreaker-AI/uncensored-llm-benchmark)

## License

MIT
