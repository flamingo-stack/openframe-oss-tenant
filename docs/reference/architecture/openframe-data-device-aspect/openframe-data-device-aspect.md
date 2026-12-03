# Openframe Data Device Aspect

## Purpose

The Openframe Data Device Aspect module keeps device search and analytics projections synchronized with transactional device and tag data. It is delivered by the `com.openframe.oss:openframe-data-device-aspect` library at version `7.0.11`, which this repository consumes from OpenFrame OSS Library.

The module observes persistence operations involving machines, tags, and device tag assignments. After a relevant write, or immediately before a relevant delete, it reconstructs the affected device's denormalized state and publishes a `MachinePinotMessage` to the configured outbound devices Kafka topic. Downstream stream processing can then update the device analytics projection in Pinot without requiring each caller to implement synchronization logic.

The implementation is supplied by the upstream library:

- [MachineTagEventAspect.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-device-aspect/src/main/java/com/openframe/data/aspect/MachineTagEventAspect.java)
- [MachineTagEventServiceImpl.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-device-aspect/src/main/java/com/openframe/data/service/impl/MachineTagEventServiceImpl.java)

## Architecture Overview

The module has two runtime layers:

1. `MachineTagEventAspect` is the interception layer. Spring AOP advice identifies repository and writer operations and delegates to the event service.
2. `MachineTagEventServiceImpl` is the synchronization layer. It loads the current machine, tag, and assignment state, creates a projection message, and publishes it through the tenant-aware retrying Kafka producer.

```mermaid
flowchart LR
    Write["Machine, Tag, or TagAssignment write"] --> Aspect["MachineTagEventAspect"]
    Aspect --> Service["MachineTagEventServiceImpl"]
    Service --> Repositories["Machine, Tag, and TagAssignment repositories"]
    Service --> Message["MachinePinotMessage"]
    Message --> Producer["OssTenantRetryingKafkaProducer"]
    Producer --> Kafka["Outbound devices Kafka topic"]
    Kafka --> Projection["Device analytics and Pinot projection"]
```

Both Spring beans are conditional on `openframe.device.aspect.enabled=true`. The condition defaults to enabled when the property is absent. Disabling the property removes both the interception and event-processing components from the application context.

## Event Lifecycle

### Successful Writes

Repository save advice runs after the underlying operation returns successfully. This ordering ensures that normal save and save-all handlers read the persisted state when they resolve related tags and assignments.

For field-scoped machine writes through `MachineWriter.update`, the aspect accepts an `Optional<MachineWriteResult>`. If a write produced a result, it publishes the `after()` machine image. Empty results are treated as no-op writes and do not produce an event.

```mermaid
sequenceDiagram
    participant Caller
    participant Repo as "Spring repository or MachineWriter"
    participant Aspect as "MachineTagEventAspect"
    participant Service as "MachineTagEventServiceImpl"
    participant Store as "Device repositories"
    participant Kafka as "Kafka producer"

    Caller->>Repo: Save or update device data
    Repo-->>Aspect: Successful return
    Aspect->>Service: Process affected entity
    Service->>Store: Load machine, tags, and assignments
    Store-->>Service: Current device state
    Service->>Kafka: Publish MachinePinotMessage
    Kafka-->>Service: Publish result
```

### Deletes

Tag-assignment deletes use around advice because the deleted assignment is no longer available after the repository call. The service therefore reads the current assignments before deletion, excludes the assignment being removed, and publishes a message representing the post-delete state. Bulk deletion by tag follows the same approach for every affected machine.

### Error Isolation

The aspect logs interception and delegation failures rather than allowing an event-processing exception to change the result of a completed machine or tag save. The tag save around advice is different: if its delegated processing throws, it logs and rethrows the exception. The service itself also catches and logs failures in individual event paths, and bulk tag deletion isolates failures per machine so one device does not prevent processing of the others.

## Component Responsibilities

### MachineTagEventAspect

`MachineTagEventAspect` is a Spring `@Aspect` and `@Component` with constructor-injected dependencies. Its advice covers the following operations:

| Operation | Advice | Delegated action |
|---|---|---|
| `MachineRepository.save` | `@AfterReturning` | Process one machine after save |
| `MachineWriter.update` | `@AfterReturning` | Process the post-update machine image when present |
| `MachineRepository.saveAll` | `@AfterReturning` | Process every saved machine |
| `TagAssignmentRepository.save` | `@AfterReturning` | Process one device tag assignment |
| `TagAssignmentRepository.saveAll` | `@AfterReturning` | Process device assignments, grouped by machine |
| `TagAssignmentRepository.deleteByEntityIdAndTagIdAndEntityType` | `@Around` | Publish a pre-delete projection for one device assignment |
| `TagAssignmentRepository.deleteByTagId` | `@Around` | Publish pre-delete projections for all affected devices |
| `TagRepository.save` | `@Around` | Proceed with the save, then process an identified tag |
| `TagRepository.saveAll` | `@Around` | Proceed with the save, then process returned identified tags |

The delete advice only treats an entity type whose string form is `DEVICE` as a device projection change. This prevents non-device tag assignments from causing device messages.

### MachineTagEventServiceImpl

`MachineTagEventServiceImpl` implements the event service contract and owns the data-rehydration and publication logic. It depends on:

- `MachineRepository` for machine lookup by `machineId`.
- `TagAssignmentRepository` for device-to-tag relationships and affected-machine discovery.
- `TagRepository` for resolving tag definitions.
- `OssTenantRetryingKafkaProducer` for retry-capable Kafka publication.
- `TenantIdProvider` for the tenant identifier placed in each message.

The outbound topic is injected from `openframe.oss-tenant.kafka.topics.outbound.devices-topic`. The machine ID is used as the Kafka message key, preserving a stable partitioning key for updates to the same device.

## Message Construction

Every published message is a `MachinePinotMessage`. The service combines the machine document with resolved device tag data and selected directory fields.

| Message field | Source or transformation |
|---|---|
| `tenantId` | Current value from `TenantIdProvider` |
| `machineId` | `Machine.machineId` |
| `organizationId` | `Machine.organizationId` |
| `deviceType` | String form of `Machine.type`, or null |
| `status` | String form of `Machine.status`, or null |
| `connectivity` | Name of `Machine.telemetryStatus`, or null |
| `agentVersionKey` | `Machine.agentVersionKey` |
| `osType` | Name of `Machine.osType`, or null |
| `tags` | Non-null tag keys associated with the machine |
| `tagKeyValues` | `tag key:value` entries derived from assignment values |
| `directorySources` | Enum names from `Machine.directorySources` |
| `directoryUserLink` | Enum name from `Machine.directoryUserLink`, or `NONE` |
| `ingestionTime` | Current epoch time in milliseconds |

Tag keys and assignments are resolved separately. Assignments are indexed by tag ID, and duplicate assignment IDs retain the first encountered assignment. A tag with a null key is omitted from `tags`; assignment values are still iterated only when a matching tag is available in the resolved tag list.

The directory user link deliberately uses `DirectoryUserLink.NONE` instead of null when no link exists. This allows downstream user-facet counts to include machines without a directory link rather than dropping those records.

## Event Scenarios

### Machine Save

A machine save resolves all device tag assignments and their tag documents, builds a complete message, and publishes it under the machine ID. `saveAll` repeats this operation for each machine in the input iterable.

### Machine Writer Update

A `MachineWriter.update` result is expected to be an `Optional<MachineWriteResult>`. Only a present result produces a message, and the service publishes the result's post-update document. This is important for field-scoped writes because Pinot must receive the values after the update rather than the pre-update image.

### Device Tag Assignment Save

A single assignment is processed only when its `TagEntityType` is `DEVICE`. The service loads the associated machine and publishes the machine with its complete current tag set. For bulk assignment saves, non-device assignments are skipped and only one message is published per affected machine ID.

### Tag Save

A tag save can affect every machine assigned that tag, particularly when the tag key changes. The service finds device assignments for the tag, loads each affected machine, resolves its complete tag set, and publishes one message per machine. The aspect's single-tag handler only delegates for an identified tag.

### Device Tag Assignment Delete

For a single assignment delete, the service loads the machine and current device assignments, removes the deleted tag ID from the in-memory projection, resolves the remaining tags, and publishes the resulting message before the repository delete proceeds.

For deletion by tag ID, the service first discovers all affected device IDs. It then performs the same reconstruction independently for each machine, logging an error for an individual machine without aborting the remaining machines.

```mermaid
flowchart TD
    Delete["Tag assignment delete"] --> Kind{"Device assignment?"}
    Kind -->|"No"| Proceed["Proceed without device event"]
    Kind -->|"Yes"| Load["Load machine and current assignments"]
    Load --> Exclude["Exclude deleted tag assignment"]
    Exclude --> Resolve["Resolve remaining tag definitions"]
    Resolve --> Build["Build post-delete MachinePinotMessage"]
    Build --> Publish["Publish with machine ID key"]
    Publish --> Proceed
```

## Integration With the Tenant Service

The module is a library component assembled into the tenant's Java services rather than a standalone process. The repository's ecosystem metadata records the dependency on OpenFrame OSS Library version `7.0.11`. The event path uses the tenant's Kafka configuration and is intended to feed the device stream and analytics infrastructure.

At deployment time, the tenant configuration supplies the outbound devices topic and the Kafka connection used by the producer. The module does not expose HTTP endpoints, create scheduled jobs, or own a database. Its observable boundary is the Kafka message emitted after device-related persistence changes.

## Configuration

The primary controls are:

| Property | Required behavior |
|---|---|
| `openframe.device.aspect.enabled` | Set to `true` to enable the aspect and service. It defaults to enabled when absent. |
| `openframe.oss-tenant.kafka.topics.outbound.devices-topic` | Names the Kafka topic receiving `MachinePinotMessage` events. |

The effective Kafka producer behavior, retry policy, serialization, and tenant context are provided by the surrounding OpenFrame libraries and application configuration.

## Operational Considerations

- **Consistency:** Save handlers publish a reconstructed device view, not a minimal change record. Consumers can replace or merge the device projection from one message.
- **Ordering:** The machine ID is used as the Kafka key, which supports stable per-machine ordering when the producer and topic configuration preserve Kafka partition ordering.
- **Delete timing:** Assignment deletes publish before repository deletion so the service can still inspect the affected assignment set. The published payload explicitly excludes the soon-to-be-deleted association.
- **Bulk operations:** Bulk assignment deletion and tag changes can produce one message per affected machine. Monitor topic throughput when changing widely used tags.
- **Failure visibility:** Failures are logged with machine or tag identifiers where available. Because processing is generally best effort, operational monitoring should include producer errors and missing projection updates.
- **Feature control:** Disable `openframe.device.aspect.enabled` when the application must perform writes without publishing device projection events, such as controlled maintenance or migration workflows.

## Summary

Openframe Data Device Aspect centralizes device projection synchronization around repository boundaries. `MachineTagEventAspect` detects machine, tag, and device-assignment mutations, while `MachineTagEventServiceImpl` resolves the authoritative post-change view and publishes it as a tenant-scoped `MachinePinotMessage`. This separation keeps persistence code focused on transactional data and gives downstream analytics consumers a consistent device-oriented event stream.
