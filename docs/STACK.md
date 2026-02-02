# Stack (this Chadwick instance)

Truth-only, based on the actual OpenClaw configuration on the author machine.

## Runtime
- OpenClaw Gateway (local)
- Workspace directory: `/home/moltbot/clawd`

## Channels (enabled)
- Discord
- Telegram

## Tools (enabled)
- `exec` tool (interactive ask-mode)
- web search (Brave API key via env var)
- web fetch
- cron (scheduling) via OpenClaw

## Plugins
### Memory / embeddings (enabled)
- plugin slot: `memory`
- implementation: `memory-lancedb`

Configured behavior (conceptually):
- stores a local vector DB (LanceDB) on disk
- uses an embedding model for vectorization
- supports auto-capture + auto-recall

**Important:** the real DB contents are private and not part of this repo.

## Skills
Skills installed/configured in this setup include:
- `nano-banana-pro`
- `find-skills`

(Other skills may exist in the global skill catalog, but this list is only what’s configured/installed for the author instance.)
