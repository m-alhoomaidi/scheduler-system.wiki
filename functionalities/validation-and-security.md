### Validation & Security

**Purpose**: Enforce input constraints and secure operations across services.

**Where**
- Engine validation/audit: `.service/TaskValidationService.java` (and usage in `TaskEngineGrpcService`).
- API guards: JWT strategy and guards in `apps/scheduler-api/src/infrastructure/auth/*`.
- Limits and constraints: `.config/SchedulerConfig.java` (e.g., max lengths, concurrency).


