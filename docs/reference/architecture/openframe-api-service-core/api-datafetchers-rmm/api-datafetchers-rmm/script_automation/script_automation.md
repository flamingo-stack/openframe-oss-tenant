# Script Automation

The Script Automation area is the GraphQL surface for reusable scripts, saved script schedules, device targeting, manual dispatch, execution history, and schedule runs. Its four fetchers are supplied by `com.openframe.oss:openframe-api-service-core` version `7.0.11`.

## Components

- `ScriptDataFetcher` handles script lookup, counted lists, filters, CRUD, archive lifecycle, manual and batch dispatch, tags, authors, and masked environment variables.
- `ScriptScheduleDataFetcher` handles schedule CRUD, archive lifecycle, immediate runs, explicit device assignment, criteria-based targeting, available and assigned device connections, and masked custom parameters.
- `ScriptExecutionDataFetcher` provides execution history for scripts, schedules, and software actions, plus initiator, script-name, machine, stdout, and stderr fields.
- `ScheduleRunDataFetcher` lists runs for a saved schedule and resolves run initiators.

## Resource Flow

```mermaid
flowchart TD
    Script["Script Definition"] --> Schedule["Script Schedule"]
    Schedule --> Devices["Assigned or Criteria Devices"]
    Script --> Dispatch["Manual Dispatch"]
    Schedule --> Scheduled["Scheduled Dispatch"]
    Dispatch --> Execution["Execution History"]
    Scheduled --> Execution
    Schedule --> Runs["Schedule Runs"]
    Execution --> Output["Audited Output"]
```

## API Patterns

Resolvers decode typed Relay global IDs for scripts, schedules, executions, users, tags, and machines before calling services. Filter facet IDs are re-encoded before being returned to clients. Cursor arguments are converted through resource-specific mappers, and counted connections preserve search, sort, and filter behavior.

Nested users, tags, scripts, and machines use request-scoped DataLoaders. Script bodies and execution output are audited when viewed. Secret environment-variable values are replaced with `null`; non-secret values remain visible. Authenticated mutations pass the current user to creation, dispatch, and device-assignment services.

Tenant scoping and execution behavior are owned by the service layer. The fetchers are transport adapters and do not implement persistence, scheduling, dispatch delivery, or authorization policy.

See the [OpenFrame OSS Library source directory](https://github.com/flamingo-stack/openframe-oss-lib/tree/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/datafetcher/rmm) for the supplied implementations.