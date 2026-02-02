# Security / Publishing Checklist

This repo is meant to be safe to publish — **if you keep it that way**.

For operational security hardening (firewall/proxy/elevated tools/memory), also read: `docs/SECURITY_HARDENING.md`.

## Never commit
- `.env` files (tokens, keys)
- real `clawdbot.json` (instance config often contains IDs, URLs, allowlists)
- `memory/` and `MEMORY.md`
- logs, screenshots, exports

## Use placeholders
In any example config, use placeholders like:
- `${DISCORD_TOKEN}`
- `${TELEGRAM_BOT_TOKEN}`

Never paste real values, even “temporary”.

## Pre-push audit steps
- `git grep -nE '(token|secret|api[_-]?key|bearer|authorization|private key)'`
- scan for:
  - phone numbers
  - emails
  - hostnames / internal IPs
  - personal IDs

## If you think you leaked something
- rotate the secret immediately
- purge the git history (don’t rely on deleting a commit)
- treat it as compromised
