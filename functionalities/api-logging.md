### API Logging

**Purpose**: Persist REST request/response metadata to MongoDB for observability, debugging, auditing, and performance analysis.

### Where it lives

- Interceptor: `apps/scheduler-api/src/interfaces/http/v1/interceptors/logging.interceptor.ts`
- HTTP layer: `apps/scheduler-api/src/interfaces/http/*`
- Persistence: `apps/scheduler-api/src/infrastructure/persistence/mongo/*`
- MongoDB: `docker-compose.yml` service `vrtx-mongodb`, configured via `MONGO_URI`

### How it works

- A global NestJS interceptor wraps every REST request.
- It captures request context, forwards the call, measures duration, then persists a log entry with request/response metadata.
- Errors are captured with status and minimal error details before being rethrown to the caller.
- Persistence is non-blocking to avoid impacting p99 latency.

Registering the interceptor (conceptual):
```ts
{
  provide: APP_INTERCEPTOR,
  useClass: LoggingInterceptor,
}
```

### Captured fields (typical)

- requestId: Correlation ID from `x-request-id` header or generated UUID
- timestamp: ISO date when the request was received
- method / path / route: HTTP method, raw path, and matched route template
- query / params: Truncated to a safe size
- headers (allowlist): `user-agent`, `x-request-id`, `x-forwarded-for` (never `authorization` or cookies)
- userId: If authenticated
- ip: Remote address as seen by the API
- requestBodySize / responseBodySize: In bytes, not full bodies by default
- statusCode: Final HTTP status
- durationMs: End-to-end time
- error: `name`, `message` (trimmed), and a stable `stackHash` when applicable
- service / environment: E.g., `scheduler-api` and `development|staging|production`
