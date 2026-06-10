# Architecture

## Design Rationale

This system is intentionally a single-VPS, single-operator platform. The architecture reflects three constraints: (1) Minecraft mod packs are fragile — one bad mod can crash the entire server, (2) the operator manages this alongside other work, so automation must be trustworthy, and (3) clients are macOS Apple Silicon machines that need a managed install experience.

The solution is a control-plane/project separation: `/var/minecraft_mods` holds all tooling, metadata, and artifacts; `/var/minecraft_26.1.2` holds the live Minecraft server runtime. This separation means scripts can be updated, tested, and deployed independently of the running server.

## Runtime Topology

```
┌─────────────────────────────────────────────────────────┐
│ VPS: 91.99.176.243 (Debian 13, deltasona)              │
│                                                         │
│  /var/minecraft_mods/          (control plane)          │
│    ├── scripts/                (all automation)         │
│    ├── data/minecraft_mods.sqlite  (source of truth)    │
│    ├── releases/<release-id>/  (immutable releases)     │
│    ├── site/public/            (generated status site)  │
│    ├── nginx/                  (web server config)      │
│    ├── systemd/                (service definitions)    │
│    ├── monitoring/             (Prometheus/Grafana)     │
│    └── client_log_uploads/     (diagnostic bundles)     │
│                                                         │
│  /var/minecraft_26.1.2/        (live server runtime)    │
│    ├── mods/                   (243 active jars)        │
│    ├── mods.failed/            (quarantined candidates) │
│    ├── client-package/         (242 mods, 9 RP, 1 SP)  │
│    ├── world/                  (Minecraft world data)   │
│    ├── logs/                   (server logs)            │
│    └── start.sh, run.sh       (launch scripts)         │
│                                                         │
│  Nginx :7788 → static site + /downloads + /client-logs  │
│  Minecraft :25565 → game server                         │
│  Prometheus :9090, Node Exporter :9100 (localhost)      │
│  MC Metrics :7792, Log Receiver :7791 (localhost)       │
└─────────────────────────────────────────────────────────┘
```

## Data Flow: How a Mod Goes from URL to Production

```
Phase 1: Import
  URL batch → import_url_batch.py → SQLite queue tables
  Metadata resolution via CurseForge/Modrinth APIs

Phase 2: Isolated Acceptance (mod_acceptance_lab.py)
  Candidate jar + dependency closure + 9 known-good mods
  → throwaway NeoForge server on non-live port
  → boot to "Done" or fail
  Failed → quarantine in mods.failed/<label>/
  Passed → proceed to Phase 3

Phase 3: Full-Pack Boot Test
  All 243 active mods + candidate
  → temporary server instance
  → boot to "Done" or fail

Phase 4: Headless Client Test (headless_client_lab.py)
  Real Minecraft Java client under Xvfb
  → join isolated server via quick-play
  → walk, idle 360s, capture evidence
  → pass/fail based on renderer and crash signals

Phase 5: Client Package Rebuild
  Copy candidate to client-package/mods/
  → rebuild ZIP, MRPack, sync manifest with SHA256
  → validate client dependency parity

Phase 6: Immutable Release
  Create releases/<release-id>/
  → snapshot server files, client manifest, DB, checksums
  → switch active release pointer (current-release.json)

Phase 7: Client Sync
  Clients resolve /downloads/current-release.json
  → fetch per-file manifest from /downloads/releases/<id>/
  → download only changed files, verify SHA256
```

## Component Responsibilities

### Core Automation Scripts

| Component | Responsibility | Why it exists |
|---|---|---|
| `moddb.py` | SQLite schema + CLI | Single entry point for all DB queries and exports |
| `daily_update.py` | Safe single-mod update pipeline | Automate the test-before-deploy cycle for individual updates |
| `daily_release_pipeline.py` | Full daily pipeline | Orchestrate the complete scan→test→release→deploy chain |
| `release_manager.py` | Immutable release lifecycle | Ensure releases are atomic, verifiable, and rollbackable |
| `mod_acceptance_lab.py` | Isolated mod testing | Prevent bad mods from reaching production |
| `headless_client_lab.py` | Real client validation | Catch client-only crashes that server boot tests miss |
| `generate_status_site.py` | Static site generation | Public-facing mod list and install instructions |
| `live_stats_feed.py` | Real-time VPS metrics | Browser-side live graphs without page reload |
| `minecraft_metrics_exporter.py` | Prometheus MC exporter | Alert on Minecraft-specific health signals |
| `client_log_receiver.py` | Diagnostic upload receiver | Collect crash reports from remote clients |
| `server_ops.py` | Server/mod metadata | Track multi-version state and performance profiles |
| `deploy_project.sh` | VPS deployment | Atomic deploy with quality gate and smoke tests |
| `validate_project.sh` | Local quality gate | Catch errors before they reach the VPS |

### Client Distribution Components

| Component | Responsibility |
|---|---|
| `build_mac_client_dmg.sh` | Build the unsigned DMG installer |
| `client-installer/ProgressInstaller.swift` | Native progress window UI |
| `client-installer/install-bootstrap.sh` | Bootstrap shell script run by DMG |
| `client-package/Install Mods.command` | Main installer payload (Java, mods, NeoForge) |
| `client-package/tools/pummelchen-auto-update.sh` | Background per-file sync from VPS |
| `client-package/tools/pummelchen-client-doctor.sh` | Crash log collector and uploader |
| `client-package/tools/AddPummelchenServer.java` | Idempotent servers.dat editor |

## Core Invariants

1. **Control plane and runtime are separate directories.** Scripts in `/var/minecraft_mods` operate on the server in `/var/minecraft_26.1.2` but are not inside it.
2. **SQLite is the single source of truth.** Filesystem state is derived from DB state, not the reverse.
3. **Testing is always isolated.** Acceptance tests use throwaway servers on non-live ports. The live server is never used for testing.
4. **Client and server stay in sync.** Every server-side jar must be in the client package. Parity is checked by `comm` and `check_client_manifest.py`.
5. **Generated artifacts are never source.** The status site, live-stats JSON, release directories, client ZIP, and MRPack are all regenerated from source data.
