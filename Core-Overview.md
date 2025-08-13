### Core System Overview

This system is a production-ready, distributed task scheduler composed of two services:
- **scheduler-api (NestJS)**: Public REST API, auth, logging, and gRPC client.
- **scheduler-engine (Spring Boot)**: Internal gRPC server for task persistence and execution.

### Core functionalities
 - **SSUUID (global identity)**: Stable cross-service user identity used in JWT, logs, tasks, and sessions. See [[functionalities/ssuuid|SSUUID]].

 - **Task Management**: Create, list, and delete scheduled tasks via REST and gRPC. See [[functionalities/task-management|Task Management]].
 - **Scheduling Engine**: Cron-based native scheduler, task execution loop, cleanup, and retries. See [[functionalities/scheduling-engine|Scheduling Engine]].
 - **gRPC Communication**: Typed, efficient inter-service calls. See [[functionalities/grpc-communication|gRPC Communication]].
 - **Authentication**: JWT-based auth for REST endpoints. See [[functionalities/authentication|Authentication]].
 - **Session Management**: Redis-backed session handling. See [[functionalities/session-management|Session Management]].
 - **Idempotency**: Safe retries for create operations via `requestId` key in the request body. See [[functionalities/idempotency|Idempotency]].
 - **API Logging**: Request/response auditing to MongoDB. See [[functionalities/api-logging|API Logging]].
 - **Observability**: Tracing, metrics, and centralized logs (OTEL, Jaeger, Prometheus, Grafana, Loki/Promtail). See [[functionalities/observability|Observability]].
 - **Persistence**: PostgreSQL for tasks, MongoDB for API logs. See [[functionalities/persistence|Persistence]].
 - **API Documentation**: Swagger/OpenAPI for REST. See [[functionalities/api-documentation|API Documentation]].
 - **Deployment & Configuration**: Docker, Compose, health checks. See [[functionalities/deployment|Deployment & Configuration]].
 - **Validation & Security**: Input validation and guardrails in the engine and API. See [[functionalities/validation-and-security|Validation And Security]].

