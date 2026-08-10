# Project Management

MinecraftAI uses GitHub Issues for scoped work, Milestones for phases and releases, and the GitHub Project for status, priority, ownership, risk, and approval queues.

## Milestones

| Milestone | Scope |
|---|---|
| M0 - Project Control Plane | Repository management, issue quality, project fields, and workflow hygiene. |
| M1 - AI Onboarding and Repo Navigation | Legacy milestone name currently used by GitHub for wiki accuracy, contributor guidance, and source navigation. |
| M2 - Mod Discovery and Dependency Resolution | Provider discovery, dependency resolution, candidate explanations, and throttling. |
| M3 - Compatibility Checks and Smoke Testing | Compatibility diagnostics, rejection reasons, and Minecraft smoke tests. |
| M4 - Release Build and Immutable Artifacts | Release assembly, manifests, checksums, retention, and artifact integrity. |
| M5 - Multi-Version Live/Staging Management | Version isolation, live/staging state, bootstrap, and promotion policy. |
| M6 - macOS Client Sync and Self-Update | Client synchronization, defaults, repair, Java/NeoForge, and DMG update safety. |
| M7 - DuckDB Schema, Audit, and Reporting | Migrations, health, reporting views, exports, and audit visibility. |
| M8 - Public Website, Caddy, and Downloads | Website accuracy, versioned APIs, TLS, routing, caching, and static downloads. |
| M9 - systemd, Server Supervision, and Operations | Units, timers, process boundaries, RCON, and operational procedures. |
| M10 - CI, Test Automation, and Release Evidence | Repeatable builds, tests, acceptance evidence, and release gates. |
| M11 - Production Readiness and Human Approval Gates | Security, destructive operations, production access, and final approvals. |

Milestones represent phases or releases, not individual implementation tasks.

## Labels

Issues should have one type, one priority, one risk level, and at least one area label where possible. Additional labels record production, data-loss, security, release, client-update, or destructive risk and evidence/blocker state.

The repository currently includes `ai:*` routing labels and corresponding project fields from the original automation control plane. They are workflow metadata, not a documentation system. Human-review and do-not-autocode labels remain important for production-sensitive work even though the former repository-specific documentation files have been retired.

## Current project fields

The private [Minecraft AI project](https://github.com/users/Pummelchen/projects/4) currently uses these custom fields:

| Field | Options |
|---|---|
| Status | Backlog; Ready for AI; In Progress; PR Open; Review; Blocked; Human Decision Needed; Done |
| Phase | M0 through M11, matching the GitHub milestone names above |
| Priority | P0; P1; P2; P3 |
| Owner | Codex; Human; Mixed; External |
| Risk | Low; Medium; High; Critical |
| Area | AI Onboarding; Server; Client; Shared Contracts; DuckDB; Mod Discovery; Mod Compatibility; Release Build; Headless Soak; Multi-Version; Website; Caddy; systemd; RCON; World Management; Security; CI; Docs |
| Human Review Required | Yes; No |
| Evidence Required | Yes; No |
| Codex Suitability | Safe for Codex; Needs Human Context; Do Not Autocode |

GitHub's built-in Title, Assignees, Labels, Milestone, Repository, Reviewers, Parent issue, Sub-issues progress, Created, Updated, Closed, and Linked pull requests fields are also present. Treat the live project configuration as authoritative if options change.

## Priority

- P0: security failures, release-integrity failures, data-loss risk, broken client updates, live/staging confusion, or destructive production risk.
- P1: release-gate gaps, failing core tests, mod-pipeline reliability, and test automation required for safe changes.
- P2: observability, reporting, website accuracy, documentation drift, and non-critical user experience work.
- P3: cleanup, refactoring, and developer ergonomics.

## Issue requirements

Every implementation issue should contain:

- Objective and user or operator outcome.
- Exact scope and explicit non-goals.
- Verifiable acceptance criteria.
- Relevant source, configuration, tests, contracts, or wiki pages.
- Safe validation commands, smallest first.
- Risk and production impact.
- Human approval requirement and reason.
- Expected change size and project fields.

An issue is ready for implementation only when its behavior is clear, validation is possible without fabricated evidence, and all required decisions are recorded.

## Workflow

1. Triage the issue into a milestone, priority, area, risk, owner, and evidence requirement.
2. Resolve context or policy questions before implementation begins.
3. Implement one coherent scope and link the change to the issue.
4. Record exact tests and evidence actually produced.
5. Route production-sensitive changes to human review.
6. Close the issue only after acceptance criteria and required evidence are satisfied.

## Human approval gates

Explicit operator approval is required before:

- Release activation or live-version promotion.
- Production database migration, repair, or restoration.
- World reset or destructive RCON commands.
- Caddy or systemd deployment and live service restart.
- Authentication, credential, token, certificate, or security-policy changes.
- Production client-update control or credential-bearing DMG work.
- Any operation with material data-loss or player-impact risk.

Research, documentation, test preparation, and disposable-state validation may proceed when narrowly scoped, but they do not authorize a production mutation.

## Release evidence

Release evidence must identify the exact artifact and command that produced it. Separate local/disposable evidence from evidence requiring the live host, credentials, account state, real Minecraft connectivity, or operator approval.

Never fabricate a soak report, release-health record, migration result, checksum, service status, or test result. A successful build does not prove deployment health, and API health does not prove player-facing Minecraft connectivity.

## Documentation maintenance

When source changes affect architecture, commands, tests, schema, API routes, deployment, security, or operator workflows, update the corresponding wiki page in the same change. Keep repository-local readmes and production contracts close to the code they govern; use the wiki for the complete human-readable project guide.
