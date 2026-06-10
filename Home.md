# Pummelchen Minecraft Server — Operator Wiki

> **Audience**: AI agents and human operators managing this Minecraft mod pack platform. This wiki documents architecture decisions, operational procedures, design rationale, and system invariants.

## System Identity

A single-operator automated mod pack management platform running on a Debian VPS. It tracks ~250 Minecraft mods in SQLite, tests candidates in isolated throwaway servers before they touch production, builds and distributes a macOS Apple Silicon client package, and serves a live status page. The entire system is designed around one principle: **no mod reaches the live server without passing automated acceptance tests first**.

## Quick Reference

| Item | Value |
|---|---|
| Status page | `http://91.99.176.243:7788/` |
| Server address | `91.99.176.243:25565` |
| Source of truth | `/var/minecraft_mods/data/minecraft_mods.sqlite` |
| Runtime | Minecraft `26.1.2`, NeoForge `26.1.2.71`, Java `25` |
| Client target | macOS Apple Silicon M2/M3+ |
| Active release | `release_20260606_V1D_pyramid` |
| Daily update | Cron at 12:00 UTC via `daily_release_pipeline.py` |

## Navigation

- [[Architecture]] — System topology, data flow, component responsibilities
- [[Mod Database|Mod-Database]] — SQLite schema, status taxonomy, useful queries
- [[Mod Acceptance Lab|Mod-Acceptance-Lab]] — Testing strategy, pyramid rollups, failure handling
- [[Deployment and Releases|Deployment-and-Releases]] — Release discipline, rollback, deploy commands
- [[Server Automation|Server-Automation]] — Cron jobs, daily pipeline, status site regeneration
- [[Mac Client|Mac-Client]] — DMG installer, auto-updater, client doctor
- [[Monitoring]] — Prometheus, Grafana, alert rules, public status page
- [[Gameplay Load Lab|Gameplay-Load-Lab]] — Scenario testing beyond boot validation
- [[Client Logs|Client-Logs]] — Diagnostic upload pipeline, installer telemetry
- [[Troubleshooting]] — Decision trees for common failure modes
- [[Security and Secrets|Security-and-Secrets]] — Secret management, hardening, public surface
- [[Production Readiness|Production-Readiness]] — Current gaps, improvement roadmap, 100-client gate

## Golden Rules (Invariants)

These must always hold true. If any operation would violate one, stop and reassess.

1. **SQLite is the source of truth.** All mod state, test results, and release metadata flow through the database.
2. **No mod reaches production without a boot test.** Isolated acceptance → full-pack boot → headless client join.
3. **Server and client must stay in sync.** Every active server-side jar must exist in the client package.
4. **Releases are immutable.** Once created, a release directory is never modified. Rollback switches pointers.
5. **Secrets are never committed.** Tokens, passwords, live databases, and generated output are excluded by `.gitignore`.
6. **The public page must not expose secrets.** Status site is static HTML generated from safe data only.
7. **Fail closed.** If sync fails, the client updater must not open Minecraft. If tests fail, the pipeline must not deploy.
