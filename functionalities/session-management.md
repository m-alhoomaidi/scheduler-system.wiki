### Session Management

**Purpose**: Redis-backed user sessions to control authenticated access.

### At a glance

- On login, a session is created per `ssuuid` with a 5-minute TTL.
- Sliding expiration: each protected request refreshes TTL back to 5 minutes.
- Inactivity ≥ 5 minutes invalidates the session (requests return 401).
- Logout/revocation deletes the session immediately.

### Data model

- Key: `sessions:{ssuuid}`
- Value: minimal metadata (e.g., `ssuuid`, `createdAt`, optional `lastSeenAt`, `ip`, `userAgent`).

### Flow

- Guard verifies JWT, checks session existence, refreshes TTL, and proceeds.
- If the session key is missing or expired, access is denied.

### Config

- Redis connection via `REDIS_*` env variables.
- Session TTL aligned to auth policy (5 minutes).

### Notes

- Keep values small; do not store secrets or PII.
- For multi-device, use `sessions:{ssuuid}:{deviceId}`.


