# Security

The Swift/DuckDB system should keep the public attack surface small.

## Public Exposure

- nginx is public.
- The Swift server binds to localhost.
- DuckDB files are never exposed directly.
- Write APIs require authentication.
- Downloads are served as static files.

## Secrets

Secrets should be stored outside git and outside public website roots.

Examples:

- Client API token.
- RCON password.
- Signing material.
- Any future deployment token.

## API Safety

- Bound request body sizes.
- Validate client IDs.
- Validate release IDs.
- Reject path traversal.
- Keep control event payloads small.
- Do not allow arbitrary file writes from client requests.

## File Safety

- Release files must be immutable after activation.
- Client downloads must be checksum verified.
- Server-side jobs must write audit records.
- Backups should exist before destructive operations.

## Client Safety

- The client app should provide repair and sync flows through native UI and helper components.
- The client app should not store server write tokens in readable logs.
- The GUI should clearly show when a repair or sync is running.
