# Client App

The client package is `Client App/MCPummelchenModClient`. It provides the macOS status application, a command-line sync/watch helper, and reusable synchronization, status, control, defaults, Java, NeoForge, DuckDB, and self-update components.

## Products

- `MCPummelchenModClient`: macOS SwiftUI/AppKit status and repair app.
- `pummelchen-client-sync`: one-shot synchronization and bounded watch helper.
- `MCPummelchenModClientCore`: reusable client implementation library.

## Responsibilities

- Read supported Minecraft versions and current release metadata.
- Validate the client sync manifest and all managed paths.
- Download to temporary files, validate size and SHA-256, and replace atomically.
- Distinguish first install from repeat synchronization.
- Preserve unrelated player preferences during repeat synchronization.
- Manage Java and NeoForge versions required by supported servers.
- Maintain versioned launcher profiles and multiplayer entries.
- Record local sync, inventory, defaults, endpoint, and control state in DuckDB.
- Report client state to the server when credentials are configured.
- Verify DMG metadata and safely replace the application during self-update.

## Local state

The client uses `~/Library/Application Support/Pummelchen` for managed state and the standard Minecraft application-support directory for game content. The release DMG embeds the DuckDB dynamic library, so players do not need a separate DuckDB installation.

Client identity and bootstrap credentials are private. Tokens must not appear in source, logs, diagnostics, public release metadata, or process command arguments.

## Synchronization safety

- Refuse unsafe manifest sections, hidden names, path traversal, duplicate destinations, and untrusted URLs.
- Do not modify a verified file until the replacement has passed checksum and size validation.
- Do not synchronize while Minecraft is running unless the explicit override remains intended.
- Quarantine unmanaged conflicts during first install rather than deleting them.
- Avoid reapplying full defaults or resetting unrelated player settings during repeat sync.
- Keep sync and defaults repair idempotent.

## Self-update safety

The client only self-updates when current-release metadata contains a valid DMG URL and checksum and the installed bundle release is older. It downloads and verifies the DMG, mounts it read-only, validates the app bundle, signature, helper, embedded DuckDB library, and release marker, stages replacement, exits, installs atomically, and relaunches.

No release may claim DMG acceptance without a matching headless live-soak report for the exact artifact.

See [[Component Reference|Component-Reference]], [[Testing]], and [[Security]] for the detailed implementation map and validation requirements.
