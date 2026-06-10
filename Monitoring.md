# Monitoring

> **Philosophy**: Two monitoring layers — a public-facing status page for players (simple, no auth), and a Prometheus/Grafana stack for the operator (localhost-only, detailed metrics with alerts). The website tells players if the server is up; Grafana tells the operator why it might not be.

## Public Status Page

**URL**: `http://91.99.176.243:7788/`

Generated every 5 minutes by cron. Shows:
- Server metadata and VPS stats
- Live CPU/load/RAM/disk mini charts (polls `/live-stats.json` every 10s)
- Successful tested updates (rolling 7-day window)
- Grouped server-side active mods
- Client-side visual extras (resource packs, shaders)
- macOS installer download link and instructions

**Live stats JSON**: `http://91.99.176.243:7788/live-stats.json` — written by `pummelchen-live-stats.timer` every 10 seconds. Contains CPU usage, RAM, disk, client package metadata, and compact history arrays for browser-side charting.

## Prometheus Stack

All monitoring services bind to **localhost only**. Only Nginx (7788) and Minecraft (25565) are public.

| Service | Port | Binding | What it monitors |
|---|---|---|---|
| Prometheus | 9090 | localhost | Scrapes all exporters |
| Node exporter | 9100 | localhost | Host CPU, RAM, disk, disk IO, network |
| Blackbox exporter | 9115 | localhost | HTTP/TCP health probes |
| MC metrics exporter | 7792 | localhost | Minecraft-specific signals |

### Minecraft Metrics Exporter

**Service**: `pummelchen-minecraft-metrics.service`

```bash
systemctl status pummelchen-minecraft-metrics.service
curl -fsS http://127.0.0.1:7792/metrics
```

**Exported signals**:
- `pummelchen_minecraft_up` — status ping up/down
- Online/max player count
- Java process RSS and CPU
- JVM heap (via `jcmd` when readable)
- Region file count/rate (chunk generation proxy)
- TCP connection count
- Crash report counters
- Update event counters from SQLite
- Active release label
- `current-release.json` pointer presence, age, and DB match
- Optional RCON/Spark TPS/MSPT

**RCON/TPS note**: Authoritative TPS/MSPT require RCON enabled with a password at `/var/minecraft_mods/secrets/rcon.password` and port 25575 firewalled from the public internet. Without the secret, the exporter falls back to log parsing and emits `-1`.

## Alert Rules

**Source**: `monitoring/alert-rules/pummelchen.yml`
**Deployed to**: `/etc/prometheus/pummelchen-rules/`

| Alert | Trigger |
|---|---|
| Server down | Minecraft status ping fails |
| Process missing | No Java process detected |
| Recent crashes | Crash reports within threshold |
| High memory | JVM heap or RSS exceeds limits |
| Low TPS / High MSPT | When RCON/Spark data available |
| Low disk | Root filesystem running out of space |
| Stale release pointer | `current-release.json` missing, old, or mismatched with DB |

```bash
# Validate rules
python3 scripts/validate_prometheus_rules.py monitoring/alert-rules/*.yml
promtool check rules monitoring/alert-rules/*.yml
```

## Grafana

**Provisioning**: `monitoring/grafana/` — datasource and dashboard configuration.
**Dashboard**: "Pummelchen Minecraft Overview" — the operator cockpit.

**Why Grafana + public page**: The public page is intentionally simple and unauthenticated. Grafana provides detailed time-series analysis, correlation across metrics, and alert history that the static page cannot.
