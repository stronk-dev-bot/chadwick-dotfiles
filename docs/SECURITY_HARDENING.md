# Security hardening (recommended)

This repo ships a **Chadwick-style OpenClaw bootstrap**. It is usable out of the box, but if you run it on a server, you should harden it.

## 1) Gateway exposure (LAN bind + token auth)

If your Gateway listens on a LAN interface and your network is not fully trusted, you are exposing a control surface.

**Risk:** if the gateway token is weak/leaked OR your LAN/VPN isn’t trusted, anyone who can reach the port can attempt to control the agent.

### Recommendations
- Prefer binding the gateway to **localhost** where possible.
- If you must bind to LAN, enforce **network-layer allowlists** (firewall rules and/or reverse proxy ACLs).
- Treat the gateway token like a password: long and random.

### Example: UFW allowlist (pattern)
Example allowlist + explicit deny (adapt to your network):

```bash
ufw status numbered
# allow gateway from VPN/LAN allowlist
ufw allow from 10.0.0.0/8 to any port 18789 proto tcp
ufw allow from 172.16.0.0/12 to any port 18789 proto tcp
ufw allow from 192.168.0.0/16 to any port 18789 proto tcp
# deny everything else
ufw deny 18789/tcp
```

### Example: NGINX reverse proxy ACL + websocket
If you want the gateway reachable on LAN/VPN only, proxy it and restrict by IP:

```nginx
server {
  server_name moltbot.stronk.tech;

  # WG/LAN allowlist
  allow 192.168.0.0/16;
  allow 10.0.0.0/8;
  allow 172.16.0.0/12;
  allow 10.243.0.0/24;
  deny all;

  location / {
    proxy_pass http://192.168.10.13:18789;

    # WebSocket support
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection $connection_upgrade;

    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $remote_addr;
    proxy_set_header X-Forwarded-Proto $scheme;

    proxy_buffering off;
    proxy_read_timeout 3600s;
    proxy_send_timeout 3600s;
  }
}
```

## 2) Elevated tools

This config enables powerful tools (e.g. command execution). If an allowlist is wrong, or a channel account is compromised, an attacker could gain privileged actions.

### Recommendations
- Keep channel access strict:
  - DM pairing-only
  - guild channel allowlist
- Keep `tools.exec.ask` strict (confirm on misses)
- Consider setting `tools.elevated.enabled=false` until allowlists are fully configured.

## 3) Logging redaction

The config includes redaction patterns and a redaction scope. Still:
- Do not share logs publicly.
- Assume logs may contain sensitive content unless proven otherwise.

## 4) Host hardening (dedicated VM + non-root)

This setup is safer when you assume the machine may get probed and credentials may leak.

### Recommendations
- Run in a **dedicated VM** (or container) with minimal exposed services.
- Run OpenClaw as a **non-root** user.
- Treat `~/.openclaw/` as sensitive (contains pairing/credentials/state).
- Lock down file permissions:
  - `chmod 700 ~/.openclaw`
  - `chmod 600 ~/.openclaw/.env` (and any other secret files)

### Systemd hardening (pattern)
If you run OpenClaw as a service, use sandboxing flags where possible:
- `User=<non-root-user>`
- `NoNewPrivileges=true`
- `PrivateTmp=true`
- `ProtectSystem=strict` (or `full` if strict breaks your setup)
- `ProtectHome=true` (or `read-only` / disable if it breaks)
- `RestrictAddressFamilies=AF_UNIX AF_INET AF_INET6`

Exact flags depend on where you store workspace/state.

## 5) Memory (embeddings) capture

The `memory-lancedb` plugin can capture and store content on disk.

### Recommendations
- Put the DB on an access-controlled path.
- Exclude it from backups/sync that might leave the machine.
- Consider disabling auto-capture if you don’t want passive collection.

See also: `memory/README.md`.

## 6) Assume keys leak: provider-side limits

In practice, assume any API key you put in `.env` will eventually leak.

### Recommendations
- Use **separate keys per provider** (don’t reuse one key everywhere).
- Apply **strict usage limits** (daily/monthly spend caps) wherever supported.
- Prefer **project-scoped keys** instead of account-wide keys.
- If supported, restrict by:
  - allowed referrers / origins
  - allowed IPs (for server-side keys)
  - allowed models / endpoints
- Set up alerting (email/webhook) for spend spikes.
- Rotate keys periodically and immediately on suspicion.

This won’t prevent all abuse, but it reduces blast radius and buys you time.
