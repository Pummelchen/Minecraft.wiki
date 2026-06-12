# Minecraft AI Server/Client Mod Updater

This project is a Swift and DuckDB based automation platform for Minecraft server admins who operate large modded servers.

The system accepts human instructions through OpenAI Codex, such as:

```text
Add mod Biomes O' Plenty
```

The expected product flow is:

- Discover the requested mod on major Minecraft mod repositories and trusted sources.
- Download the mod and identify required dependencies.
- Validate compatibility against the existing 300+ mod environment.
- Run automated validation chains, including headless Minecraft client tests.
- Build a release with checksummed server and client manifests.
- Distribute the accepted release to the live Minecraft server and connected macOS clients.

## Core Benefits

- Reduces manual server admin work for large mod packs.
- Keeps server and client mod sets aligned.
- Catches incompatible mods before players receive them.
- Gives admins an auditable release database in DuckDB.
- Supports near realtime client status and server messages.
- Provides a clean macOS client app for sync state, manual sync, release history, and repair workflows.
- Keeps large downloads and public web traffic behind nginx while the Swift server owns application logic.

## Live Access

Primary website:

```text
https://pummelchen.91.99.176.243.nip.io
```

HTTP compatibility endpoints remain available only as redirects to HTTPS:

```text
http://91.99.176.243
http://91.99.176.243:7788
```

The nip.io hostname is used because it resolves directly to the VPS IP without managing a separate DNS zone. `pummelchen.nip.io` by itself does not point to the VPS; the working hostname is `pummelchen.91.99.176.243.nip.io`.

## Current Platform Targets

- Server: Debian 13 on x86-64.
- Client: macOS 26 on Apple Silicon M1-M5.
- Server app: Swift service with local DuckDB.
- Client app: Swift macOS app/helper with local DuckDB.
- Public edge: nginx.
- Public TLS: Let's Encrypt certificate through certbot.
- Server-client communication: versioned HTTPS APIs, with HTTP/3 over QUIC as the target for bidirectional control traffic and authenticated HTTPS polling as fallback.

## Wiki Map

- [[Architecture]]
- [[Server-App]]
- [[Client-App]]
- [[DuckDB-Data-Model]]
- [[API-and-Transport]]
- [[Deployment]]
- [[Operations]]
- [[Security]]
- [[Troubleshooting]]
