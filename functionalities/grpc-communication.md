### gRPC Communication

**Purpose**: High-performance, strongly-typed service-to-service communication between API and engine.

**Key responsibilities**    
- Define contracts in `libs/proto/scheduler.proto`.
- Implement server in engine; client in API.

**Primary modules**
- Proto: `libs/proto/scheduler.proto`
- Engine server: `.../grpc/TaskEngineGrpcService.java`
- API client types: generated under `apps/scheduler-api/dist` and used in use-cases.

### Design rationale 

- **Why gRPC for internal calls**: Contract-first, strongly typed interfaces (Protobuf), efficient binary serialization, and optional streaming provide fast and safe service-to-service communication compared to ad‑hoc REST between internal services.

- **Why enable Reflection in the engine**: It lets developers and ops discover services/methods and test calls without local `.proto` files using tools like `grpcurl`. This dramatically speeds up debugging and onboarding.

- **Production stance**: Application code uses generated stubs for type safety; Reflection is primarily for tooling and should be disabled in production environments to reduce surface area.

### Runtime flow
- API use-cases call the gRPC client to create/delete/list tasks and to ping the engine.
- Engine handles the request, persists data in Postgres, and returns status/results.

### Regeneration
- When proto changes, regenerate client/server stubs following each language toolchain. Typescript client types reside under `apps/scheduler-api/src/infrastructure/grpc/types`.


