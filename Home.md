# MinecraftAI

MinecraftAI is an operational platform for managing a large modded Minecraft environment across Debian servers and macOS clients. It discovers and evaluates mod updates, runs compatibility and smoke checks, creates immutable release artifacts, synchronizes clients, and records operational state in DuckDB.

The project supports multiple Minecraft versions at the same time. Each version has an isolated Swift API service and Minecraft runtime. Caddy is the public HTTPS edge for the website, versioned APIs, and release downloads.

## Main capabilities

- Discover mods and dependencies from supported providers.
- Evaluate compatibility before changing a release.
- Run server smoke tests and macOS headless soak validation.
- Build checksummed, immutable server and client releases.
- Keep live and staging Minecraft versions separate.
- Synchronize macOS clients while preserving local player data.
- Manage supported Java and NeoForge client installations.
- Record versions, releases, scans, client health, control events, and audit data in DuckDB.
- Publish the public monitor and static release downloads through Caddy.
- Supervise version-specific services with systemd.

## Platform

- Server: Debian 13 on x86-64.
- Client: macOS 26 on Apple Silicon.
- Runtime: Swift 6.2, embedded DuckDB, Caddy, and systemd.
- Public origin: `https://pummelchen.91.99.176.243.nip.io`.
- Minecraft endpoints: `91.99.176.243:25565`, `:25566`, and `:25567` for the tracked 26.1.2, 26.2, and 26.3 services.

## Documentation map

- [[Architecture]] explains process boundaries and end-to-end data flows.
- [[Repository Guide|Repository-Guide]] maps packages, modules, migrations, deployment files, and generated artifacts.
- [[Component Reference|Component-Reference]] describes the responsibilities and interfaces of each runtime component.
- [[Command Reference|Command-Reference]] lists verified build, test, development, and operator commands.
- [[Development Standards|Development-Standards]] records coding conventions and production invariants.
- [[Development Playbooks|Development-Playbooks]] gives task-oriented procedures.
- [[Testing]] describes test targets, fixtures, and validation expectations.
- [[Security]] documents trust boundaries and unresolved security decisions.
- [[Known Limitations and Open Decisions|Known-Limitations-and-Open-Decisions]] separates verified gaps from production-only unknowns.
- [[Project Management|Project-Management]] records milestones, labels, workflow fields, evidence rules, and human approval gates.
- [[Server App|Server-App]], [[Client App|Client-App]], [[DuckDB Data Model|DuckDB-Data-Model]], and [[API and Transport|API-and-Transport]] provide focused references.
- [[Deployment]], [[Operations]], and [[Troubleshooting]] cover operator workflows.

## Safety boundary

Release activation, live-version promotion, production database mutation, world reset, RCON, service deployment, secrets, and client update control are production-sensitive. Use dry-run or disposable state where available and obtain explicit operator approval before changing live systems.

The wiki describes the repository and expected operation. Current source, package configuration, tracked Caddy/systemd configuration, and canonical DuckDB migrations remain the authoritative implementation.
