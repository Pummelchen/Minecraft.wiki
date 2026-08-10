# Server App

The server package is `Server App/MCPummelchenModServer`. It contains the command-line entrypoint, HTTP API, release and mod pipelines, DuckDB helper, contract validator, and headless soak runner.

## Products

- `MCPummelchenModServer`: operator CLI and local HTTP service.
- `pummelchen-duckdb`: migration, health, export, and verification helper.
- `pummelchen-headless-soak`: macOS DMG acceptance runner.
- `pummelchen-contracts`: release-contract validation helper.
- `MCPummelchenModServerCore`: reusable server implementation library.

## Runtime ownership

The server app owns:

- Status, release, site, client-report, and control APIs.
- Mod add, discovery, scan, compatibility, and apply pipelines.
- Release creation, validation, activation, retention, and cleanup.
- Minecraft-version bootstrap and live/staging metadata.
- Client DMG build coordination and headless soak evidence.
- Minecraft supervision, RCON integration, and guarded world reset.
- DuckDB-backed operational state and reporting.

## Tracked services

| Unit | Runtime root | API | Minecraft |
|---|---|---|---|
| `MCPummelchenModServer_26.1.2.service` | `/var/minecraftai/26.1.2` | `127.0.0.1:8787` | `91.99.176.243:25565` |
| `MCPummelchenModServer_26.2.service` | `/var/minecraftai/26.2` | `127.0.0.1:8788` | `91.99.176.243:25566` |
| `MCPummelchenModServer_26.3.service` | `/var/minecraftai/26.3` | `127.0.0.1:8789` | `91.99.176.243:25567` |

Each version has a separate runtime directory, environment file, DuckDB database, and Minecraft directory. Do not point one service at another version's state.

## Main source areas

- `Sources/MCPummelchenModServer/main.swift`: command parsing and service startup.
- `Sources/MCPummelchenModServerCore/MCPummelchenModServerCore.swift`: API routing and request handling.
- `Sources/MCPummelchenModServerCore/SwiftReleasePipeline.swift`: release assembly and activation.
- `Sources/MCPummelchenModServerCore/ModAddPipeline.swift`: add-mod workflow.
- `Sources/MCPummelchenModServerCore/ModUpdateScanner.swift`: discovery and scanning.
- `Sources/MCPummelchenModServerCore/ModUpdateApplyPipeline.swift`: candidate application.
- `Sources/MCPummelchenModServerCore/MinecraftLiveServerSupervisor.swift`: live process supervision.
- `Sources/MCPummelchenModServerCore/SwiftWorldResetPipeline.swift`: guarded world reset.

## Operating constraints

- Keep Swift APIs bound to loopback and expose them through Caddy.
- Keep release directories immutable.
- Only the DuckDB version marked live may publish global current-release aliases.
- Preserve provider throttling and compatibility gates.
- Use dry-run for mod, version-bootstrap, migration, and world-reset investigation.
- Require explicit operator approval for activation, live promotion, RCON, world reset, production migration, and service deployment.

See [[Command Reference|Command-Reference]] for exact commands and [[Development Playbooks|Development-Playbooks]] for change procedures.
