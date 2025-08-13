### Authentication

**Purpose**: Protect REST endpoints using JWT with Redis-backed session tracking.

### Key responsibilities

- Issue and verify JWT access tokens
- Guard protected routes with a JWT strategy
- Track active sessions in Redis and enforce short-lived tokens

### Where it lives

- JWT service/strategy: `apps/scheduler-api/src/infrastructure/auth/jwt-auth.service.ts`, `.jwt.strategy.ts`
- Module wiring/guards: `apps/scheduler-api/src/app.module.ts`

### Login endpoint

- Method/Path: `POST /v1/auth/login`
- Request body:
```json
{
  "username": "vrtx1234",
  "password": "vrtx1234"
}
```

- Successful response:
```json
{
  "accessToken": "<jwt>"
  
}
```

### JWT contents (example)

```json
{
  "ssuuid": "1234567890",
  "username": "vrtx1234",
  "iat": 1715043635,
  "exp": 1715044235
}
```

- `ssuid`: Session identifier (also stored in Redis)
- `iat`/`exp`: Standard issued-at and expiry seconds since epoch

### Protecting routes

In controllers, enforce authentication with the JWT guard:
```ts
@JwtAuth()
@Get('v1/tasks')
findAll() { /* ... */ }
```

### Configuration

- `JWT_SECRET`: HMAC secret for signing
- Redis session settings: `REDIS_HOST`, `REDIS_PORT`, `REDIS_PASSWORD`

### Expiry and session management
- Sliding session expiry (5 minutes inactivity window)
- Each protected request refreshes the Redis session TTL to 5 minutes
- After 5 minutes of inactivity, the session is invalid and requests return 401

### Error responses

- `401 Unauthorized`: Missing/invalid token
- `403 Forbidden`: Authenticated but lacks permission (if role checks are enabled)

