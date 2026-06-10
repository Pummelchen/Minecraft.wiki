# Security and Secrets

> **Principle**: Minimize the attack surface. Secrets are runtime-only, monitoring is localhost-only, and the public surface is just Nginx + Minecraft.

## What Must Never Be Committed

| Item | Why |
|---|---|
| `client-package/tools/upload-token.txt` | Shared upload secret |
| `/var/minecraft_mods/secrets/*` | All runtime secrets |
| Live SQLite databases | Contains operational data |
| SQLite backups | Same as above |
| Generated packages (ZIP/MRPack/DMG) | Build artifacts, not source |
| Generated `site/public/` output | Regenerated from source |
| Logs and crash bundles | Operational data |
| SSH credentials or passwords | Obvious |

The repository keeps only `client-package/tools/upload-token.txt.example` as a committed placeholder. All exclusions enforced by `.gitignore`.

## Secret Inventory

| Secret | VPS Path | Used By |
|---|---|---|
| Client log upload token | `/var/minecraft_mods/secrets/client-log-upload.token` | Client Doctor uploads, DMG installer events |
| RCON password | `/var/minecraft_mods/secrets/rcon.password` | Prometheus MC exporter (optional TPS/MSPT) |

**Token rotation procedure** (if upload token leaks):
1. Generate new token on VPS
2. Replace in active client package
3. Rebuild client ZIP/MRPack
4. Regenerate status site
5. Clients update on next sync

## Service Hardening

All project services use systemd sandboxing:

| Directive | Purpose |
|---|---|
| `NoNewPrivileges=true` | Prevent privilege escalation |
| `PrivateTmp=true` | Isolated /tmp |
| `PrivateDevices=true` | No device access |
| `ProtectSystem=strict` | Read-only system directories |
| `ProtectHome=true` | No home directory access |
| Limited `ReadWritePaths` | Only specific directories writable |
| Kernel/cgroup protection | Restrict kernel and cgroup access |
| Native syscall architecture | Block non-native syscall ABIs |

## Public Surface

Only two ports are intentionally public:

| Port | Service | Justification |
|---|---|---|
| `7788/tcp` | Nginx status/install site | Players need to see status and download client |
| `25565/tcp` | Minecraft server | Players need to connect |

Everything else is localhost-only:
- Client log receiver (7791) — proxied by Nginx
- Prometheus (9090), Node exporter (9100), Blackbox (9115)
- MC metrics exporter (7792)
- RCON (25575) — must be firewalled if enabled

## Git Secret Check

Before pushing, verify no secrets are committed:

```bash
token="$(cat client-package/tools/upload-token.txt)"
if git grep -q -- "$token" HEAD; then
  echo "secret token is committed"
  exit 1
fi
```
