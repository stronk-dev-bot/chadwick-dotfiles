# Setup: running your own Chadwick-style bot

This is a **persona pack**, not a hosted service.

## Prereqs
- a machine (or VPS) you control
- OpenClaw installed
- at least one channel configured (Discord, Telegram, etc.)
- optional but recommended: `gh` (GitHub CLI) if you want GitHub workflows

## Suggested approach (two paths)

### Path A — Manual bootstrap (copy/paste, safest)
1. Install OpenClaw (follow official docs): <https://docs.openclaw.ai>
2. Create your secrets file from template:
   - copy `openclaw/.env.example` to `.env`
3. Create your config from template:
   - start from `openclaw/clawdbot.json`
   - fill in env vars in `.env`
   - replace the remaining placeholders in `clawdbot.json` (guild/channel IDs, allowlists)
4. Workspace (persona) setup:
   - Set `OPENCLAW_WORKSPACE` in your `.env` (default in our template is `./workspace`).
   - Ensure your workspace contains:
     - `persona/SOUL.md`, `persona/AGENTS.md`, `persona/IDENTITY.md`
     - `USER.md` (edit the shipped template)
     - `TOOLS.md` (edit the shipped template)
   - Optional: create `memory/` for daily notes (`memory/YYYY-MM-DD.md`).
5. Start OpenClaw and confirm the bot comes online in your chosen channel.

## Hardening (recommended)
Before exposing anything beyond localhost, read: `docs/SECURITY_HARDENING.md`.

### Path B — Let Chadwick guide the setup (recommended once it’s running)
Once the bot is online somewhere (even with a minimal config), you can prompt it to finish configuration.

Example prompts:
- “Ask me for my Discord user ID, guild ID, and channel ID(s), then tell me exactly what to paste into `clawdbot.json`.”
- “Check my `.env` + `clawdbot.json` for missing variables/placeholders and list what I still need.”
- “Help me enable memory embeddings (memory-lancedb) and verify it’s working.”

**Important:**
- Prefer having Chadwick output a patch/snippet for you to paste (safer).
- If you allow it to write files directly, make it confirm before changing anything.

## Where to put the persona files
Common patterns:
- keep this repo as your OpenClaw workspace
- or copy `persona/*` into your existing workspace

## Optional skills
If you want extra capabilities, install skills and enable them in config.

This repo only names skills we’ve actually used in the Chadwick setup:
- `github`
- `nano-banana-pro`

Document any additional skills you enable in `docs/CAPABILITIES.md`.
