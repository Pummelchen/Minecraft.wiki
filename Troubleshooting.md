# Troubleshooting

Start at the failing boundary and test inward. Keep diagnostics read-only until the exact target and failure are known.

## Website or HTTPS failure

```bash
systemctl status caddy.service --no-pager
caddy validate --config /etc/caddy/Caddyfile
journalctl -u caddy.service --no-pager -n 200
ss -lntup | grep -E ':(80|443|7788)\b'
curl -I https://pummelchen.91.99.176.243.nip.io/
```

Caddy manages certificates automatically. Inspect Caddy service logs and storage permissions rather than using certbot commands. Confirm the `caddy` account can traverse and read `/var/minecraftai/web/site/public`.

## API failure

Test the version-specific loopback service first:

```bash
curl --fail http://127.0.0.1:8787/api/v1/status
curl --fail http://127.0.0.1:8788/api/v1/status
curl --fail http://127.0.0.1:8789/api/v1/status
```

Then test the matching public prefix. If loopback works and public routing fails, inspect `PummelchenRoutes.caddy`, the installed Caddy config, and Caddy logs. If loopback fails, inspect the corresponding `MCPummelchenModServer_<version>.service` and its journal.

## Minecraft service failure

Check the exact version-specific unit, Java process, listener, and Minecraft log. API health does not prove the Minecraft child process is accepting player connections.

```bash
systemctl status MCPummelchenModServer_26.3.service --no-pager
journalctl -u MCPummelchenModServer_26.3.service --no-pager -n 200
ss -lntup | grep -E ':(25567|25577)\b'
```

Change the version, service, and ports together when diagnosing another runtime. Do not restart unrelated versions.

## Release metadata failure

Check the version-specific runtime's public downloads tree and validate the release through the server command. A missing global alias may be expected for a staging version; only the live version owns global aliases.

Do not repair metadata by editing an immutable release directory. Identify the generator or activation failure and either rebuild or roll back through the normal release flow.

## Client download or sync failure

1. Fetch current-release metadata from the correct versioned public endpoint.
2. Fetch and parse the referenced manifest.
3. Verify one listed static file with a ranged request.
4. Compare the downloaded size and SHA-256 with the manifest.
5. Inspect client sync, defaults, and local DuckDB records.

Do not disable path, checksum, DMG, or signature validation to work around a download problem.

## DuckDB failure

Confirm the service points to the correct version-specific database and that only the intended process owns writes. Inspect file ownership, systemd `ReadWritePaths`, migration health, and the update scan's exclusive-write behavior.

Never test migration repair against a production database or modify `Live Backup/` casually. Reproduce the issue on a disposable copy first.

## Caddy route test failure

Run the isolated integration suite from the repository:

```bash
CADDY_BIN="$(command -v caddy)" python3 "Server App/caddy/Tests/test_edge.py"
```

The test starts disposable loopback upstreams on random ports and validates redirects, routing, caching, static downloads, and security headers without production access.
