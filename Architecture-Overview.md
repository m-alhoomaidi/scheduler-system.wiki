### Scheduler-api 

In scheduler-api, we use Hexagonal (Ports & Adapters) architecture.
The key idea: keep business logic clean, and make all I/O pieces “plug-and-play” via adapters.
That means we can plug in or unplug an adapter (database, cache, gRPC) without changing use cases.

What this gives us
Swap adapters easily: Today our repositories use MongoDB; tomorrow we can switch to Postgres by adding new adapters and changing wiring only.
Stable core: Use cases depend on ports (interfaces), not on Mongo, Redis, or gRPC details.
Testable: We can test use cases with in-memory fakes instead of real DBs.

Example: Replace MongoDB with Postgres
1) Implement Postgres repositories that satisfy the same ports:
UserRepositoryPort, ApiLogRepositoryPort, ScheduledTaskQueueRepositoryPort, IdempotencyPort.
2) Keep the domain and use cases unchanged.
3) Update the DI binding (in infrastructure wiring) to point ports to the new Postgres adapters.
4) Deploy—no changes in controllers or use cases required.

Current adapters (outbound) we can swap later
MongoDB repositories (can be replaced with Postgres)
Redis session service
gRPC client to the engine
Logger and JWT auth
Inbound adapters (how requests enter): HTTP controllers + guards/interceptors.


### Scheduler-engine architecture 

- **We use a pragmatic layered Spring Boot architecture**, not full hexagonal/clean.
- Layers are clear and simple:
  - **gRPC API layer**: `TaskEngineGrpcService` exposes the proto service.
  - **Service layer**: orchestration and business rules in `service/` and `scheduling/`.
  - **Persistence layer**: Spring Data JPA repository with Flyway migrations.
  - **Domain model**: JPA entities and enums.

### Why this choice 
- **Fit for purpose**: The engine is an internal service focused on task execution and scheduling; Spring Boot’s layering is fast to build and maintain.
- **Leverages Spring**: JPA, scheduling, validation, and observability integrate smoothly without extra abstraction.
- **Trade-off accepted**: JPA annotations live in entities (domain knows persistence). It’s not pure hex, but it keeps the codebase small and straightforward.


