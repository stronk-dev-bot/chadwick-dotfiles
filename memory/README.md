# memory/

This directory is intentionally **private by default**.

In the Chadwick setup, we use two kinds of “memory”:

1) **Human-readable notes (files)**
- `memory/YYYY-MM-DD.md` (daily notes)
- `MEMORY.md` (curated long-term memory)

These often contain personal context. Don’t publish them.

2) **Embeddings / vector memory (plugin)**
- provided by the OpenClaw plugin slot: `memory-lancedb`
- stores a local LanceDB at a path like:
  - `~/.clawdbot/memory/lancedb`

This repo documents how to enable it, but does not ship the database.
