### Deployment & Configuration

**Purpose**: Containerized, reproducible setup for local and production-like environments.

**Where**
- Compose: `docker-compose.yml` (Mongo, Redis, Postgres, API, Engine, OTEL stack).
- Dockerfiles: `Dockerfile.scheduler-api`, `Dockerfile.scheduler-engine`.
- Health checks: Engine actuator probed in its Dockerfile.

**Env highlights**
- API: `MONGO_URI`, `REDIS_URL`, `ENGINE_GRPC_URL`, `JWT_SECRET`, OTEL vars.
- Engine: `SPRING_DATASOURCE_*`.


