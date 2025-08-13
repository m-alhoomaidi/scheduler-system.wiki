### SSUUID (Scheduler System Unique User ID)

**What it is**
- A global, immutable identifier for a user within the scheduler system.
- Designed to be portable across services and databases to correlate data without exposing database-specific IDs.

**Why it exists**
- In a microservices architecture with multiple datastores (MongoDB, PostgreSQL, Redis), we need a stable identity key that travels across boundaries so logs, tasks, sessions, and audit records all refer to the same user.

**Where it is used**
- API logs (MongoDB): each log entry includes `ssuuid`.
- Idempotency records (MongoDB): stored alongside `requestId`.
- Task queue metadata (MongoDB): requests enqueued per `ssuuid`.
- Engine tasks (PostgreSQL): `scheduled_tasks` table has an indexed `ssuuid` column and queries filter by it.
- Sessions/JWT: embedded in issued tokens so each request carries the identity.

**Lifecycle**
- Generated when a user is created in the API service.
- Propagated via JWT claims and request context.
- Never mutated; used as the partition/filter key throughout the system.

**Validation/Constraints**
- The engine validates `ssuuid` on incoming gRPC calls (allowed chars: `[A-Za-z0-9-_]`, max length 50).
- Limits such as max tasks per `ssuuid` are configurable (see `SchedulerConfig.security.maxTasksPerSsuuid`).

**Design guidelines**
- Treat `ssuuid` as the canonical user identifier across services.
- Do not use database-generated IDs for cross-service correlation.
- Ensure tokens always include the `ssuuid` claim; middleware should populate request context from it.


