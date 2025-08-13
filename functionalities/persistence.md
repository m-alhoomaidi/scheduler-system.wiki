### Persistence

**Purpose**: Durable storage for tasks (engine) and API logs (api).

**Datastores**
- PostgreSQL (engine): `SPRING_DATASOURCE_*` in `docker-compose.yml`.
- MongoDB (api logs): `MONGO_URI` in `docker-compose.yml`.

**Primary modules**
- Engine JPA: `.domain/entity/ScheduledTask.java`, `.domain/repository/ScheduledTaskRepository.java`.
- API Mongo persistence: `apps/scheduler-api/src/infrastructure/persistence/mongo/*`.


