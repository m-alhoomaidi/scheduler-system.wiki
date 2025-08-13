### API Documentation

**Purpose**: Interactive Swagger/OpenAPI docs for REST endpoints.

**Where**
- Enabled in `scheduler-api` startup (see `apps/scheduler-api/src/main.ts` or module wiring).
- Basic auth credentials via `SWAGGER_USER`/`SWAGGER_PASS` in `docker-compose.yml`. default (admin/admin). the base url: http://localhost:3000/docs


