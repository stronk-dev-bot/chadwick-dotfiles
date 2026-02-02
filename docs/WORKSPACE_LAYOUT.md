# Workspace layout (matches the real Chadwick workspace)

In the live Chadwick instance on this machine, the OpenClaw **workspace directory** is:

- `/home/moltbot/clawd`

OpenClaw loads **specific files** from the workspace as “project context” (plus any injected files configured by OpenClaw).

## Files Chadwick actually uses (in the live workspace)
These are the *names* that matter — OpenClaw reads them by path.

- `SOUL.md` — persona + tone rules
- `AGENTS.md` — operating rules
- `USER.md` — user preferences (private; don’t publish your real one)
- `TOOLS.md` — local notes (keep secrets out)
- `IDENTITY.md` — name/vibe
- `HEARTBEAT.md` — optional periodic checklist
- `memory/YYYY-MM-DD.md` — daily notes (private)
- `MEMORY.md` — curated long-term memory (private)

## How this repo represents that
This repo ships *publish-safe* versions/templates:

- `workspace/SOUL.md`, `workspace/AGENTS.md`, `workspace/IDENTITY.md`
- `workspace/USER.example.md`, `workspace/TOOLS.example.md`

When you run your own instance, you typically copy/rename:
- `workspace/USER.example.md` → `USER.md`
- `workspace/TOOLS.example.md` → `TOOLS.md`

…and place them in your OpenClaw workspace.
