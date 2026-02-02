# 🗿 Chadwick (OpenClaw persona pack)

This repo is a **persona + operating playbook** for running a “Chadwick-style” assistant on **OpenClaw**.

It’s intentionally **not** a complete “one-command bot” because:
- every deployment has different channels (Discord/Telegram/etc)
- secrets must stay local (`.env`)
- your preferences and memory should never be shipped

## What’s in here
- `workspace/` — the rules that make Chadwick *Chadwick* (tone, operating principles)
- `openclaw/` — safe example config + env templates (no secrets)
- `docs/` — setup, security, capabilities, and stack docs
- `memory/` — documentation about memory (not your private data)

## What’s NOT in here (on purpose)
- No tokens/keys
- No *live* `clawdbot.json` (this repo ships a redacted template)
- No private memory/logs

## Quick start (high level)
1. Install OpenClaw (see official docs): <https://docs.openclaw.ai>
2. Copy templates:
   - `openclaw/.env.example → .env` (fill in your own secrets)
   - `openclaw/clawdbot.json → clawdbot.json` (**full redacted config** matching Chadwick’s real schema)
3. Drop in the workspace files from `workspace/`.
4. Start the gateway and test a message.

## Capabilities (what this repo assumes)
This persona pack assumes you have (or will enable):
- GitHub triage via `gh` CLI (optionally with the `github` skill)
- scheduled reminders via OpenClaw cron
- web search + fetch via OpenClaw tools
- optional image generation via the `nano-banana-pro` skill

See `docs/CAPABILITIES.md` for a “truth-only” breakdown.

## Security
Read this before you publish anything: `docs/SECURITY.md`.

## License
The Unlicense (public domain — see `LICENSE`).
