### Scheduling Engine

**Purpose**: Execute tasks on a cron schedule with native Java scheduling and manage lifecycle.

**Key responsibilities**
- Compute next execution with a custom cron parser.
- Execute pending tasks using a thread pool.
- Periodic cleanup of old/completed tasks.
- Guard against runaway executions; support basic retry hooks.

**Primary modules (engine)**
- Scheduler loop: `scheduling/SystemScheduler.java`
- Cron parser: `.scheduling/CronExpression.java`
- Execution service: `service/TaskExecutionService.java`
- Task entity/repo: `domain/entity/ScheduledTask.java`, `domain/repository/ScheduledTaskRepository.java`

**Configuration**
- See `apps/scheduler-engine/src/main/resources/application.yml` and `config/SchedulerConfig.java` (thread pool, intervals, limits).


