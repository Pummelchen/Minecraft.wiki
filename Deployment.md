# Deployment

Deployment changes are production-sensitive. The repository contains the intended Caddy and systemd configuration, but the live host remains external state. Review the target host, prepare rollback material, and obtain operator approval before installing or restarting services.

## Runtime layout

The tracked service files use these version roots:

```text
/var/minecraftai/26.1.2
/var/minecraftai/26.2
/var/minecraftai/26.3
/var/minecraftai/web/site/public
```

Each version root contains its own binary, environment file, runtime tree, and DuckDB database. Minecraft runtime directories are separate under `/var/minecraft_<version>`.

## Build

Build the server package on the target platform. Paths contain spaces and must be quoted.

```bash
swift build -c release --package-path "Server App/MCPummelchenModServer" --product MCPummelchenModServer
```

Do not copy a macOS server build to Debian. Do not include environment files, credentials, runtime databases, or generated release artifacts in Git.

## Caddy

Caddy is installed from the official Debian package. The packaged service remains the owner; the repository adds configuration and a hardening drop-in.

Tracked inputs:

- `Server App/caddy/Caddyfile`
- `Server App/caddy/PummelchenRoutes.caddy`
- `Server App/systemd/caddy.service.d/pummelchen-hardening.conf`
- `Server App/caddy/site/public/`

Candidate validation:

```bash
caddy fmt --diff "Server App/caddy/Caddyfile"
caddy fmt --diff "Server App/caddy/PummelchenRoutes.caddy"
caddy validate --config "Server App/caddy/Caddyfile"
CADDY_BIN="$(command -v caddy)" python3 "Server App/caddy/Tests/test_edge.py"
```

Caddy manages public certificates automatically. Preserve its packaged service state and storage. The service account must be able to traverse and read `/var/minecraftai/web/site/public`.

## systemd

Tracked units:

- `MCPummelchenModServer_26.1.2.service`
- `MCPummelchenModServer_26.2.service`
- `MCPummelchenModServer_26.3.service`
- `MCPummelchenModUpdateScan.service`
- `MCPummelchenModUpdateScan.timer`

The 26.1.2 service has autostart and performance drop-ins. All server services are hardened and restricted to explicit writable paths. Preserve those boundaries unless a security review approves a change.

Validate installed candidates with `systemd-analyze verify` before restart. Understand the `KillMode=process` dependency before changing update-scan or child-process behavior.

## Post-deployment verification

Verify all layers independently:

```bash
systemctl is-active caddy.service
systemctl is-active MCPummelchenModServer_26.1.2.service
systemctl is-active MCPummelchenModServer_26.2.service
systemctl is-active MCPummelchenModServer_26.3.service
curl --fail http://127.0.0.1:8787/api/v1/status
curl --fail http://127.0.0.1:8788/api/v1/status
curl --fail http://127.0.0.1:8789/api/v1/status
curl --fail https://pummelchen.91.99.176.243.nip.io/api/v1/status
```

Also verify redirects, versioned API routing, current-release cache headers, a ranged static download, website assets, external HTTP/2 and HTTP/3 behavior, and relevant service logs. Command success alone is not deployment evidence.

## Rollback

Keep the previous binary, Caddy configuration, systemd files, and service state available before cutover. Never roll back by mutating an immutable release directory. Restore a previously validated release or deployment artifact through the normal operator process.
