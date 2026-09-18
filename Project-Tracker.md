# Project Tracker

Standard: [Task table standard](https://github.com/Pummelchen/Minecraft/blob/main/docs/task-table-standard.md).

## Tasks

| ID | Task | Type | Area | Size | Status | Owner | Next step |
| --- | --- | --- | --- | --- | --- | --- | --- |
| MC-001 | Know whether `nip.io` is on the Public Suffix List. | Investigation | Edge | S | Open | here | Fetch the Public Suffix List and check for `nip.io`, then record the answer on [Edge and TLS](Edge-and-TLS); it decides whether each project hostname gets its own Let's Encrypt rate-limit bucket. |
| MC-002 | Fix the Swift 6.3.3 build approach for the VPS. | Investigation | Build | S | Open | here | Build `--static-swift-stdlib` here and on the VPS, then record which one is the release path in `PLAN.md`. |
| MC-003 | Populate the three sheet tabs and share the spreadsheet with the service account. | Chore | Sheet | S | Blocked | operator | The spreadsheet must be populated and shared before Phase 1 can read it. |
| MC-004 | Put the Google service account and its key on the VPS. | Chore | Credentials | S | Blocked | operator | Phase 1's sheet reader is an RS256 service-account JWT; the credential does not exist yet. |
| MC-005 | Obtain a CurseForge API key. | Chore | Supply chain | S | Blocked | operator | CurseForge requires a key for programmatic access; Modrinth does not. Without it resolution covers Modrinth-hosted mods only. |
| MC-006 | Validate the Sheet column contract against real rows. | Chore | Sheet | S | Blocked | operator | Needs the three tabs from MC-003; check the contract on [Sheet Contract](Sheet-Contract) against populated rows before anything is built around it. |
| MC-007 | Pick which Minecraft version starts as the live role. | Chore | Deploy | S | Blocked | operator | The live role is a column moved by `version promote`, but it needs a starting value before the Phase 3 deploy gate means anything. |
| MC-008 | Decide whether the engine surfaces newer upstream mod builds without applying them. | Investigation | Engine | S | Parked | here | Revive when Phase 8 (feedback loops) starts; resolution stays pinned either way. |
| MC-009 | Set the concurrent validation-session cap. | Investigation | Validation | S | Parked | here | Revive once real boot behaviour is observed; the starting value is 2 and the cap trades bisection speed against host load. |
| MC-010 | Adopt a DNSSEC-signed domain instead of `nip.io`. | Chore | Edge | M | Parked | operator | Revive when the project count outgrows shared hostnames, or if MC-001 finds `nip.io` is not on the Public Suffix List. |
