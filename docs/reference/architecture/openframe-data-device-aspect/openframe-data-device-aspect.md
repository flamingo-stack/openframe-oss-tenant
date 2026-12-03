# Openframe Data Device Aspect

## Purpose

The Openframe Data Device Aspect module keeps device-oriented analytical data synchronized with the device and tag repositories. It observes successful persistence operations for machines, tags, and device tag assignments, reconstructs the affected machine view, and publishes a `MachinePinotMessage` to the configured Kafka topic.

The module is delivered by the OpenFrame OSS Library as Maven artifact `com.openframe.oss:openframe-data-device-aspect:7.0.11` and is consumed by this tenant service at runtime. The implementation is upstream library code, while the tenant supplies the application configuration and infrastructure endpoints used by the library.

## Responsibilities

The module has two cooperating responsibilities:

- **Persistence interception:** `MachineTagEventAspect` detects repository and writer operations through Spring AOP.
- **Event construction and publication:** `MachineTagEventServiceImpl` resolves the affected machine, tags, and assignments, builds a denormalized `MachinePinotMessage`, and publishes it with the machine ID as the Kafka key.

The resulting message contains the machine identity and operational state together with tag facets, directory information, tenant context, and ingestion time. This allows downstream Pinot ingestion and device queries to observe a current machine representation without requiring every consumer to join the transactional collections independently.

## Architecture Overview

```mermaid
flowchart LR
    MachineRepo["Machine Repository"] -->|"save or saveAll"| Aspect["MachineTagEventAspect"]
    MachineWriter["Machine Writer"] -->|"update"| Aspect
    TagRepo["Tag Repository"] -->|"save or saveAll"| Aspect
    AssignmentRepo["Tag Assignment Repository"] -->|"save, saveAll, or delete"| Aspect
    Aspect -->|"delegates"| Service["MachineTagEventServiceImpl"]
    Service -->|"reads machine, tags, and assignments"| Data["Device and Tag Data"]
    Service -->|"publishes keyed event"| Kafka["Kafka Devices Topic"]
    Kafka --> Pinot["Pinot Device Read Model"]
```

The aspect is enabled by default. Both the aspect and its service implementation are conditional on `openframe.device.aspect.enabled=true`; setting the property to `false` disables this synchronization component.

## Components

### Machine Tag Event Aspect

Source: [MachineTagEventAspect.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-device-aspect/src/main/java/com/openframe/data/aspect/MachineTagEventAspect.java)

`MachineTagEventAspect` is a Spring `@Aspect` and `@Component` with constructor-injected dependencies. It does not publish messages directly. Instead, it translates persistence join points into calls on `MachineTagEventService`.

The advice methods are deliberately split between `@AfterReturning` and `@Around`:

- `@AfterReturning` is used for machine and tag-assignment saves, so processing starts only after the repository operation returns successfully.
- `@Around` is used for tag saves and deletes, where the implementation needs to continue the operation explicitly or capture the state that will be removed.
- Exceptions raised while handling machine or assignment callbacks are logged and contained by the advice. Tag-save advice rethrows failures from the intercepted operation after logging, preserving repository failure behavior.

### Machine Tag Event Service Implementation

Source: [MachineTagEventServiceImpl.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-device-aspect/src/main/java/com/openframe/data/service/impl/MachineTagEventServiceImpl.java)

`MachineTagEventServiceImpl` contains the event-generation policy. It depends on:

- `MachineRepository` to resolve the current machine document.
- `TagAssignmentRepository` to find device assignments and affected machine IDs.
- `TagRepository` to resolve tag documents.
- `OssTenantRetryingKafkaProducer` to publish retry-capable Kafka messages.
- `TenantIdProvider` to add tenant isolation context to each message.

The outbound topic is read from `openframe.oss-tenant.kafka.topics.outbound.devices-topic`.

## Intercepted Operations

| Persistence operation | Advice | Resulting behavior |
| --- | --- | --- |
| `MachineRepository.save` | `afterMachineSave` | Publishes the saved machine with its current device tags. |
| `MachineWriter.update` | `afterMachineWriterUpdate` | Publishes the post-update machine document when the result contains a `MachineWriteResult`; empty results produce no event. |
| `MachineRepository.saveAll` | `afterMachineSaveAll` | Publishes one machine event per input machine. |
| `TagAssignmentRepository.save` | `afterTagAssignmentSave` | Processes only assignments whose entity type is `DEVICE`. |
| `TagAssignmentRepository.saveAll` | `afterTagAssignmentSaveAll` | Processes device assignments and de-duplicates by machine ID. |
| `TagAssignmentRepository.deleteByEntityIdAndTagIdAndEntityType` | `aroundTagAssignmentDelete` | For a device assignment, publishes the machine view with the removed assignment excluded, then proceeds with deletion. |
| `TagAssignmentRepository.deleteByTagId` | `aroundTagAssignmentDeleteByTagId` | Finds all affected machines, publishes each machine without the deleted tag, then proceeds with bulk deletion. |
| `TagRepository.save` | `aroundTagSave` | Proceeds with the save, then republishes every machine associated with the saved tag when the tag has an ID. |
| `TagRepository.saveAll` | `aroundTagSaveAll` | Captures identifiable tag inputs, proceeds with the save, and republishes the returned tags that correspond to captured IDs. |

## Event Processing Flows

### Machine Save or Update

A machine save is converted into a complete machine projection. The service looks up all `DEVICE` assignments, resolves their tag documents, and creates one message keyed by `machineId`.

```mermaid
sequenceDiagram
    participant Repository as "Machine Repository"
    participant Aspect as "Machine Tag Event Aspect"
    participant Service as "Machine Tag Event Service"
    participant Kafka as "Kafka Producer"

    Repository->>Aspect: Save machine successfully
    Aspect->>Service: processMachineSave(machine)
    Service->>Service: Resolve device tags and assignments
    Service->>Service: Build MachinePinotMessage
    Service->>Kafka: Publish to devices topic with machine ID key
```

For `MachineWriter.update`, the service uses the `after()` value from `MachineWriteResult`. This ensures the event represents the post-update document rather than the pre-update image. An empty or incompatible return value is ignored.

### Tag Assignment Save

For a single assignment, the service first checks `TagEntityType.DEVICE`. Non-device assignments are ignored. For a device assignment, it loads the associated machine and all current device tags, then publishes a complete machine message. Batch assignment saves use a set of processed machine IDs so multiple assignments for the same machine produce at most one message per intercepted batch.

### Tag Assignment Delete

Delete handling occurs before the repository operation proceeds. This ordering is important because the service needs to query the current assignments and explicitly remove the soon-to-be-deleted tag from the outgoing projection.

For a single device assignment deletion, the service:

1. Loads the machine.
2. Loads current device assignments.
3. Removes the specified tag ID from the assignment and tag lists.
4. Builds and publishes the resulting machine projection.
5. Allows the repository delete to continue.

For deletion by tag ID, it first finds every device machine using the tag and repeats the projection process independently for each affected machine. A failure for one machine is logged without preventing processing of the remaining machines.

### Tag Save

A tag save can affect every machine assigned to that tag, especially when a tag key changes. The service finds affected machine IDs, resolves each machine's current tag state, and republishes a complete message for each machine. Batch tag saves apply the same behavior to each returned tag corresponding to an identifiable input tag.

## Published Message

`MachinePinotMessage` is assembled from the machine document and the current tag state. The fields populated by this module are:

| Message field | Source or transformation |
| --- | --- |
| `tenantId` | `TenantIdProvider.getTenantId()` |
| `machineId` | `Machine.machineId` |
| `organizationId` | `Machine.organizationId` |
| `deviceType` | Machine type name, or `null` |
| `status` | Machine status name, or `null` |
| `connectivity` | Machine telemetry status name, or `null` |
| `agentVersionKey` | `Machine.agentVersionKey` |
| `osType` | Machine operating-system type name, or `null` |
| `tags` | Non-null tag keys associated with the machine |
| `tagKeyValues` | Values formatted as `tag-key:value` |
| `directorySources` | Directory source enum names, or an empty list |
| `directoryUserLink` | Directory user-link enum name, or `NONE` |
| `ingestionTime` | Current epoch time in milliseconds |

Tag keys are included in `tags` when non-null. Assignment values are included in `tagKeyValues` only when the assignment has non-empty values. If multiple assignments reference the same tag ID, the first assignment encountered wins when constructing the lookup map.

## Data Resolution and Tenant Context

The service intentionally builds a denormalized message from multiple repositories:

```mermaid
flowchart TD
    Machine["Machine Document"] --> Projection["MachinePinotMessage"]
    Assignments["Device Tag Assignments"] --> Projection
    Tags["Tag Documents"] --> Projection
    Tenant["Tenant ID Provider"] --> Projection
    Projection --> Topic["Configured Devices Topic"]
```

All assignment queries used for device projections are constrained by `TagEntityType.DEVICE`. This prevents tags belonging to other entity types from leaking into the machine read model. The tenant ID is obtained at publication time, so the message carries the tenant context of the active application operation.

## Configuration

The module uses these configuration properties:

| Property | Role | Default behavior |
| --- | --- | --- |
| `openframe.device.aspect.enabled` | Enables the aspect and service bean | Enabled when absent; disable with `false`. |
| `openframe.oss-tenant.kafka.topics.outbound.devices-topic` | Destination Kafka topic for machine projection events | Must be supplied by the application configuration. |

The producer is `OssTenantRetryingKafkaProducer`, so delivery is delegated to the tenant's retry-capable Kafka producer implementation. The module itself does not define a REST endpoint, scheduler, database migration, or Kafka consumer.

## Failure and Consistency Semantics

- Machine, assignment, and tag event handlers log processing exceptions rather than propagating them through the original save callback.
- Tag save advice rethrows exceptions from the intercepted operation, so a failed repository save remains a failed save.
- A missing machine causes the related assignment or tag event to be skipped with a warning.
- A missing machine during bulk tag deletion does not stop processing of other affected machines.
- Repository state and the analytical projection are eventually consistent. The event is generated around repository operations and delivered asynchronously through Kafka; consumers should not assume that the projection is updated in the same transaction.
- Delete events are constructed from the pre-delete assignment state with the deleted relationship removed manually. This avoids publishing a stale tag facet after the database delete completes.

## Integration Boundaries

The module sits between the persistence layer and the streaming/read-model pipeline:

1. Device and tag repositories perform writes.
2. Spring AOP invokes the aspect after successful saves or around deletes.
3. The event service reads related entities and builds a complete device projection.
4. The retrying Kafka producer publishes to the configured outbound devices topic.
5. Downstream stream processing and Pinot ingestion consume the message to maintain device-oriented analytics.

The tenant repository supplies the runtime Kafka and data-source configuration. The domain types, repositories, service contract, message model, and producer implementation are supplied by the OpenFrame OSS Library at version `7.0.11`.

## Operational Considerations

- Keep `openframe.device.aspect.enabled` enabled in deployments that require device and tag changes to reach the analytical read model.
- Verify that `openframe.oss-tenant.kafka.topics.outbound.devices-topic` resolves to the topic consumed by the device stream pipeline.
- Monitor logs for `Error processing`, `Error sending machine event`, and `Machine not found` messages; these indicate projection gaps or dependency failures.
- Because tag changes can fan out to many machines, monitor Kafka throughput and repository query load when updating or deleting widely assigned tags.
- Preserve the machine ID as the Kafka key. The service uses it to group related updates for a device in downstream processing.

## Source Components

- [MachineTagEventAspect.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-device-aspect/src/main/java/com/openframe/data/aspect/MachineTagEventAspect.java)
- [MachineTagEventServiceImpl.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-device-aspect/src/main/java/com/openframe/data/service/impl/MachineTagEventServiceImpl.java)
