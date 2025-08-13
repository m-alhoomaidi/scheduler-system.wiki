### Task Management

**Purpose**: Manage scheduled tasks end-to-end: create, list (with pagination where applicable), and delete.    

**Key responsibilities**
- Validate inputs and authenticate requests (REST).
- Register tasks in the engine via gRPC.
- Provide list and delete operations.

**Primary modules**
- API: `apps/scheduler-api/src/interfaces/http`, `apps/scheduler-api/src/application/use-cases`
- Engine: `apps/scheduler-engine/src/main/java/.grpc/TaskEngineGrpcService.java`

**Notes**
- Task message and `ssuuid` are validated in the engine before persistence.
- Initial `cron_expression` is set server-side (see Scheduling Engine).


