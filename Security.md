# Security

The Swift/DuckDB system should keep the public attack surface small.

## Public Exposure

- nginx is public.
- The Swift server binds to localhost.
- DuckDB files are never exposed directly.
- Write APIs require authentication.
- Downloads are served as static files.
- HTTPS is served through Let's Encrypt on `pummelchen.91.99.176.243.nip.io`.
- Raw IP HTTP access and old port `7788` are redirect-only compatibility endpoints. Application content is served over HTTPS.

## Secrets

Secrets should be stored outside git and outside public website roots.

Examples:

- Client API token.
- RCON password.
- Signing material.
- Any deployment token.

## API Safety

- Bound request body sizes.
- Bound WebTransport control stream payloads to 512 KiB.
- Bound stored control event payloads to 16 KiB.
- Validate client IDs.
- Validate release IDs.
- Reject path traversal.
- Keep control event payloads small.
- Do not trust or echo QUIC datagram payloads; production control traffic uses authenticated WebTransport streams.
- Do not allow arbitrary file writes from client requests.
- Compare bearer tokens without early-exit string comparison.
- Redact bearer tokens, client secrets, and RCON passwords from server-visible errors.
- Keep API cache headers at `no-store`.

## File Safety

- Release files must be immutable after activation.
- Client downloads must be checksum verified.
- Server-side jobs must write audit records.
- Backups should exist before destructive operations.
- Client sync manifests reject hidden filenames, parent traversal, mismatched URL paths, and unsafe section/name combinations.

## TLS Operations

Certificate and renewal checks:

```text
certbot certificates
systemctl is-active certbot.timer
certbot renew --dry-run
```

The nginx config should not depend on untracked certbot snippet files. The tracked vhost contains the active TLS settings and certificate paths.

## Client Safety

- The client app should provide repair and sync flows through native UI and helper components.
- The client app should not store server write tokens in readable logs.
- The GUI should clearly show when a repair or sync is running.
