### Idempotency

**Purpose**: Ensure safe retries for create operations to avoid duplicate task creation.

**How it works (API)**
- Clients may send a UUID as `requestId` in the request body when calling `POST /api/v1/tasks`.
- An interceptor checks MongoDB for an existing record with the same `requestId`.
  - If found, the previously stored JSON response is returned immediately.
  - If not found, the request is processed, and the response is stored along with request metadata.

**Primary modules**
- Interceptor: `apps/scheduler-api/src/interfaces/http/interceptors/idempotency.interceptor.ts`
- DTO: `apps/scheduler-api/src/interfaces/http/v1/dto/idempetency.dto.ts`
- Repository: `apps/scheduler-api/src/infrastructure/persistence/mongo/repositories/idempotency.repository.ts`
- Schema: `apps/scheduler-api/src/infrastructure/persistence/mongo/models/idempotency.schema.ts`

**Notes**
- Idempotency is enforced at the API layer using MongoDB.
- Use a stable, unique `requestId` per client-side intent. Reuse the same `requestId` to safely retry.


