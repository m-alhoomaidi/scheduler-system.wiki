### Core System Overview

This system is a production-ready, distributed task scheduler composed of two services:
- **scheduler-api (NestJS)**: Public REST API, auth, logging, and gRPC client.
- **scheduler-engine (Spring Boot)**: Internal gRPC server for task persistence and execution.

### Core functionalities
 - **SSUUID (global identity)**: Stable cross-service user identity used in JWT, logs, tasks, and sessions. See [SSUUID](functionalities/ssuuid.md).

- **Task Management**: Create, list, and delete scheduled tasks via REST and gRPC. See [Task Management](functionalities/task-management.md).
- **Scheduling Engine**: Cron-based native scheduler, task execution loop, cleanup, and retries. See [Scheduling Engine](functionalities/scheduling-engine.md).
- **gRPC Communication**: Typed, efficient inter-service calls. See [gRPC Communication](functionalities/grpc-communication.md).
- **Authentication**: JWT-based auth for REST endpoints. See [Authentication](functionalities/authentication.md).
- **Session Management**: Redis-backed session handling. See [Session Management](functionalities/session-management.md).
- **Idempotency**: Safe retries for create operations via `requestId` key in the request body. See [Idempotency](functionalities/idempotency.md).
- **API Logging**: Request/response auditing to MongoDB. See [API Logging](functionalities/api-logging.md).
- **Observability**: Tracing, metrics, and centralized logs (OTEL, Jaeger, Prometheus, Grafana, Loki/Promtail). See [Observability](functionalities/observability.md).
- **Persistence**: PostgreSQL for tasks, MongoDB for API logs. See [Persistence](functionalities/persistence.md).
- **API Documentation**: Swagger/OpenAPI for REST. See [API Documentation](functionalities/api-documentation.md).
- **Deployment & Configuration**: Docker, Compose, health checks. See [Deployment & Configuration](functionalities/deployment.md).
- **Validation & Security**: Input validation and guardrails in the engine and API. See [Validation & Security](functionalities/validation-and-security.md).

