# Operations

Production operations require explicit operator intent. Prefer read-only checks and dry-run modes first, keep rollback evidence, and record the exact commands and outcomes used for approval.

## Service health

```bash
systemctl status caddy.service --no-pager
systemctl status MCPummelchenModServer_26.1.2.service --no-pager
systemctl status MCPummelchenModServer_26.2.service --no-pager
systemctl status MCPummelchenModServer_26.3.service --no-pager
caddy validate --config /etc/caddy/Caddyfile
```

API checks:

```bash
curl --fail http://127.0.0.1:8787/api/v1/status
curl --fail http://127.0.0.1:8788/api/v1/status
curl --fail http://127.0.0.1:8789/api/v1/status
curl --fail https://pummelchen.91.99.176.243.nip.io/api/v1/status
```

Use the versioned public prefixes for 26.2 and 26.3. Do not infer a healthy Minecraft listener or valid release from API health alone.

## Mod update scans

The daily timer runs the tracked update-scan service for the configured runtime. Investigation should begin with `mod-update-scan --dry-run true`, a small limit, and the correct version-specific project root and disposable or intended database.

Preserve provider throttling. Discovery results are candidates only; they still require compatibility, smoke, release, and activation gates.

## Releases

A valid release has matching metadata, manifests, checksums, public artifacts, DuckDB records, and, for DMG releases, headless soak evidence for the exact DMG hash.

Release creation and validation do not imply approval to activate. Only the version marked live may publish global current-release aliases. Staging versions publish only their version-scoped aliases.

Never edit an immutable release directory in place or fabricate release-health, soak, migration, or test evidence.

## DMG headless soak

The macOS acceptance runner must validate a clean install, Java, NeoForge, client sync, local DuckDB state, managed defaults, manifest files, live login, the required connected duration, and absence of fatal logs or crash reports.

```bash
pummelchen-headless-soak \
  --dmg <MCPummelchenModClient.dmg> \
  --release-id <release_id> \
  --server-address <host:port>
```

The report must correspond to the exact DMG SHA-256. Production builds should require the soak rather than treating it as optional.

## Database operations

Canonical migrations are the numbered SQL files in `Server App/Database/duckdb/migrations/`. Test new migrations against a disposable DuckDB file before any production review. Add a new migration; do not rewrite one that may already be deployed.

Production database changes and restoration from `Live Backup/` require human approval and a verified backup/rollback plan.

## World and RCON operations

World reset and RCON are destructive or security-sensitive. Start with the world-reset dry-run, verify the exact version and world paths, create a backup, and require the explicit destructive confirmation before execution.

RCON must remain local-only. Never print or commit the password.

## Logs

```bash
journalctl -u caddy.service --no-pager -n 200
journalctl -u MCPummelchenModServer_26.1.2.service --no-pager -n 200
journalctl -u MCPummelchenModServer_26.2.service --no-pager -n 200
journalctl -u MCPummelchenModServer_26.3.service --no-pager -n 200
```

Caddy writes structured JSON access logs according to the active `Caddyfile`. Minecraft logs live inside their version-specific runtime trees. Redact credentials and private client data from shared evidence.
