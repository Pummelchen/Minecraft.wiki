# Pummelchen Minecraft Server Wiki

This wiki is the operator handbook for the Pummelchen Server Minecraft project.
The source repository is `Pummelchen/MinecraftServer`; the production project
copy runs on the VPS at `/var/minecraft_mods`, outside the active Minecraft
server folder.

## Current Production Snapshot

- Public status page: `http://91.99.176.243:7788/`
- Minecraft server address: `91.99.176.243:25565`
- Active server folder: `/var/minecraft_26.1.2`
- Project/control-plane folder: `/var/minecraft_mods`
- Source of truth: `/var/minecraft_mods/data/minecraft_mods.sqlite`
- Runtime: Minecraft `26.1.2`, NeoForge `26.1.2.71`, Java `25`
- Client target: macOS Apple Silicon M2/M3+

## What This Project Does

The project manages a large NeoForge Minecraft server pack with a SQLite-backed
mod tracker, automated update checks, one-mod-at-a-time boot testing, a synced
Mac client package, a simple public status/install page, live VPS stats, and a
Client Doctor upload path for crash logs. The current production path also has
immutable releases with rollback, a managed Minecraft systemd service,
Prometheus/Grafana observability, CI/deploy validation, and a gameplay load lab.

The Google Sheet is legacy context only. Current mod state lives in SQLite.

## Start Here

- [[Architecture]]
- [[Operations Runbook|Operations-Runbook]]
- [[Deployment and Releases|Deployment-and-Releases]]
- [[Mod Database|Mod-Database]]
- [[Server Automation|Server-Automation]]
- [[Mac Client|Mac-Client]]
- [[Monitoring]]
- [[Gameplay Load Lab|Gameplay-Load-Lab]]
- [[Client Logs|Client-Logs]]
- [[Troubleshooting]]
- [[Security and Secrets|Security-and-Secrets]]
- [[Production Readiness|Production-Readiness]]

## Golden Rules

- Do not commit runtime secrets, live SQLite databases, generated packages, or
  generated status-site output.
- Only mark server mods OK after a boot test passes.
- Every active server-side file must be present in the client package.
- Rebuild the client package and status site after accepted mod changes.
- Promote tested changes through immutable release IDs.
- Treat successful boot as necessary but not sufficient for 100-client
  readiness.
