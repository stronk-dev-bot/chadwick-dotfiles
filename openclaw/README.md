# openclaw/

Files in this directory are **templates** meant to be copied into your real OpenClaw state dir (e.g. `~/.openclaw/`), or referenced from wherever you keep config.

- `.env.example` → copy to `.env` (never commit `.env`)
- `clawdbot.json` → copy to your real `clawdbot.json`

## Notes
- `OPENCLAW_MEMORY_DB_PATH` is a filesystem path to the LanceDB directory used by the `memory-lancedb` plugin.
  - Do **not** commit the DB.
