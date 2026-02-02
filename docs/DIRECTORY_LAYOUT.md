# Directory layout (truth-only)

This repo mirrors how the Chadwick OpenClaw instance is structured, **without** including secrets or private memory.

## `workspace/`
These are the files that shape the assistant’s behavior.
- `workspace/persona/` — persona + operating rules (publish-safe)
- `workspace/USER.example.md` — user preference template
- `workspace/TOOLS.example.md` — local notes template (no secrets)
- `workspace/assets/` — safe assets (e.g. avatar)

Important: the *live* workspace expects files like `SOUL.md`, `AGENTS.md`, etc at known paths. See `docs/WORKSPACE_LAYOUT.md`.

In the live setup, the OpenClaw workspace lives at something like:
- `/home/moltbot/clawd`

## `openclaw/`
These are **templates** for instance configuration.
- `openclaw/.env.example` — env var placeholders (never commit a real `.env`)
- `openclaw/clawdbot.example.json` — example config using `${VARS}` placeholders

In the live setup, the real config lives outside the repo (private), e.g.:
- `~/.clawdbot/clawdbot.json`

## `memory/`
Documentation only.
- `memory/README.md` explains the two memory systems:
  - file notes (private)
  - embeddings / vector memory via plugin (private DB)

## `docs/`
Project documentation (setup, security, capabilities).
