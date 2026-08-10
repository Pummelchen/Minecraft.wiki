# Known Limitations and Open Decisions

This page records unresolved behavior, production-only facts, and policy decisions that must not be resolved by guesswork.

## Priority conflicts

### 1. Client/control API authentication

**Status:** Conflicting and security-sensitive. Human review is required.

**Current code evidence**

- Control-event creation, polling, and acknowledgement do not call `requireAuthorized`.
- Client registration and report handlers do call `requireAuthorized`.
- `ClientControlWatcher` polls without requiring a token.
- `ClientControlChannel` makes the token optional and sends Authorization only when present.
- `ClientSyncEngine.report` still returns without uploading when a token is absent.
- Server status mode is still derived from token configuration.

**Documentation evidence**

- `Server App/Docs/contracts/CLIENT_IDENTITY.md` says control and write/report traffic must authenticate with bearer client secrets.
- DMG code still supports a private bootstrap credential resource.

**Why this matters**

Current behavior is asymmetric: client registration and reporting are bearer-protected, while control-event creation, polling, and acknowledgement are not. The repository does not clearly establish the intended public, operator, and client trust model for the control channel.

**Required human decision**

Define endpoint-by-endpoint authorization, enrollment, rotation, revocation, legacy-client compatibility, Caddy responsibilities, and status-mode semantics. Then update code, tests, contracts, README, and the relevant wiki pages together.

### 2. Server status `mode` field

**Status:** `conflicting/stale`.

`/api/v1/status` reports `read_only` when `clientAPIToken` is nil and `phase6_writes_enabled` otherwise. The token gates client registration and reporting but not control-event routes, so the mode name does not describe the complete API authorization state.

Do not build new logic on this field until its intended meaning is clarified.

### 3. Swift version descriptions

**Status:** `conflicting but probably compatible`.

- Package manifests declare `// swift-tools-version: 6.2`.
- `Server App/Database/duckdb/README.md` mentions a host with Swift 6.3.2.

A newer compiler can satisfy a lower tools-version manifest, but the deployment toolchain is not pinned by a version file in the inspected repository. Verify the actual supported developer/deployment toolchain before changing platform/compiler requirements.

## Production facts not verifiable from Git

### Deployment state

Unknown:

- whether tracked Caddy/systemd files exactly match deployed files;
- active service/timer status;
- current environment-file values;
- certificate expiration/status;
- DNS and IPv6 reachability;
- firewall state;
- free disk space and retention effectiveness;
- current binary versions under `/var/minecraftai/<version>/bin`.

Use operator/host evidence for these facts.

### Live database state

Unknown:

- exact live schema migration version;
- data quality and row counts;
- currently live/staging version rows;
- active release and health rows;
- client registration/inventory/diagnostic data;
- scan backlog and failed provider state;
- whether `Live Backup/` exactly matches current production.

Do not infer live DB state from schema or backup filenames.

### Live release/runtime files

Unknown:

- exact current-release JSON and aliases deployed;
- active immutable release directories;
- current DMG/MRPACK/ZIP artifacts and checksums;
- soak reports and account state;
- live server package/mod directory contents;
- live world/backup state.

### External services

Unknown/unstable:

- current Modrinth/CurseForge APIs and HTML;
- provider rate limits and Cloudflare behavior;
- current NeoForged metadata;
- Temurin download availability;
- Tabulator CDN availability;
- current Minecraft/NeoForge compatibility of each mod;
- current public endpoint latency/availability.

These require current network validation and should not be hard-coded from stale observations.

## Repository areas not exhaustively inspected

The documentation review covered package manifests, entrypoints, central pipelines, shared contracts, database migrations, Caddy, systemd, website pages, and test inventory. The following areas were not exhaustively interpreted line by line:

- every helper/private method in very large server core and pipeline files;
- all HTML/CSS/JavaScript implementation details on every page;
- every SQL statement in every migration;
- binary contents in `Live Backup/` and image assets;
- the entire vendored DuckDB header;
- every generated or production runtime artifact.

Future task-specific work must inspect the exact current files rather than relying on this map.

## CI, lint, and formatting

**Status:** `unknown/absent in inspected tree`.

No GitHub Actions workflow, dedicated lint command, or formatter configuration was found. Do not assume remote CI will run. If a workflow exists outside the inspected branch/path, update this file after verification.

## Documentation and acceptance boundaries

- Documentation commands are source-derived unless a page explicitly records execution evidence.
- Repository documentation does not prove native DuckDB availability on a particular host.
- Static review does not prove macOS DMG signing, live Caddy/systemd/Minecraft/RCON behavior, headless soak results, or current provider responses.
- Production and release evidence must identify the exact command, host context, artifact, and result.

These boundaries prevent documentation from being mistaken for runtime or release evidence.

## Ambiguous ownership or policy

### Authentication policy owner

Not documented. Security/operations maintainers should own the decision.

### Production release approval

Code enforces gates, but the human role responsible for promoting staging to live is not identified in the repository.

### Backup retention policy

Release retention has a code default, and the repository contains one point-in-time database snapshot, but long-term backup retention, encryption, offsite storage, and restore testing are not specified.

### Provider source policy

Code supports official/provider/direct/search discovery, but maintainer policy for accepting a weakly discovered source versus requiring a primary official link is not fully documented.

### Client privacy policy

The API models include client inventory, diagnostics, IP/log information, OS/architecture, and status. Retention, access control, and privacy policy are not documented in the inspected repo.

## Potential stale or misleading statements

| Statement/area | Why review is needed |
|---|---|
| `CLIENT_IDENTITY.md` authenticated control-traffic requirement | Control-event create, poll, and acknowledgement routes do not enforce the bearer guard. |
| Server status mode names | Tied to the configured token; they describe client-report availability but not control-route authorization. |
| Swift 6.3.2 host wording | Not a package toolchain pin. |
| Hard-coded default URLs/version examples | May be bootstrap defaults rather than current production truth. |
| Platform version examples | Minecraft versions and installer metadata are server/DB-driven and may evolve. |

## Ask a human before editing or running

Always obtain explicit direction for:

- resolving authentication/authorization;
- changing client identity/credential storage;
- exposing a new public write endpoint;
- production DuckDB migration or repair;
- deleting/rewriting `Live Backup/`;
- changing which Minecraft version is `is_live`;
- activating a release or changing stable aliases;
- changing DMG credential packaging;
- weakening checksum/signature/soak validation;
- Caddy TLS/public routing/cache changes;
- systemd privilege/hardening/write-path/kill-mode changes;
- RCON/firewall/watchdog behavior;
- real world reset or backup deletion;
- live mod apply/add/ban outside dry-run;
- provider scraping policy or automatic promotion behavior;
- collection/retention/exposure of client diagnostics and inventory.

## Facts intentionally marked inferred

- The repository behaves like a multi-component operations platform rather than a conventional monolith. This is inferred from the independent CLI/API/client/DB/edge/service surfaces.
- The daily scan stop/restart pattern is intended to avoid DuckDB write contention. This is inferred from service documentation and command sequencing.
- `Live Backup/` may contain sensitive operational/client data because it is a production DB snapshot; exact content was not inspected.
- Some website field mappings may rely on API properties not summarized in the wiki; inspect the current JavaScript before changing payloads.

## Evidence

- current server API route code
- current client control/report code
- `Server App/Docs/contracts/CLIENT_IDENTITY.md`
- `README.md`
- package manifests and DuckDB README
- Caddy/systemd tracked configuration
- current wiki pages and repository documentation
