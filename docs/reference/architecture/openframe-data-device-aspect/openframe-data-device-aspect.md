# Openframe Data Device Aspect

## Purpose

The Openframe Data Device Aspect module keeps device search and analytics projections synchronized with transactional device, tag, and tag-assignment data. It is delivered by the OpenFrame OSS Library as `com.openframe.oss:openframe-data-device-aspect` version `7.0.11` and runs inside this repository's Spring services.

The module observes repository and writer operations rather than requiring each caller to publish a projection event explicitly. After successful machine and tag writes, and before selected tag-assignment deletions, it assembles a tenant-aware `MachinePinotMessage` and publishes it to the configured outbound devices Kafka topic.

The implementation is provided by the OpenFrame OSS Library:

- [MachineTagEventAspect](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-device-aspect/src/main/java/com/openframe/data/aspect/MachineTagEventAspect.java)
- [MachineTagEventServiceImpl](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-device-aspect/src/main/java/com/openframe/data/service/impl/MachineTagEventServiceImpl.java)

## Architectural Role

The module is an integration boundary between Mongo-backed device data and downstream device projections. Its responsibilities are deliberately split:

- `MachineTagEventAspect` detects persistence operations through Spring AOP and delegates them.
- `MachineTagEventServiceImpl` loads the related machine, tags, and assignments, constructs the projection message, and publishes it.
- `MachineRepository`, `TagRepository`, and `TagAssignmentRepository` provide the current state needed to create a complete projection.
- `TenantIdProvider` supplies tenant isolation metadata.
- `OssTenantRetryingKafkaProducer` publishes to the configured outbound topic with the tenant application's retrying Kafka behavior.

```mermaid
flowchart LR
    Write["Machine or tag repository write"] --> Aspect["MachineTagEventAspect"]
    Aspect --> Service["MachineTagEventServiceImpl"]
    Service --> MachineRepo["MachineRepository"]
    Service --> TagRepo["TagRepository"]
    Service --> AssignmentRepo["TagAssignmentRepository"]
    Service --> Tenant["TenantIdProvider"]
    Service --> Message["MachinePinotMessage"]
    Message --> Producer["OssTenantRetryingKafkaProducer"]
    Producer --> Kafka["Outbound devices Kafka topic"]
    Kafka --> Pinot["Device projection consumers"]
```

## Activation And Configuration

Both the aspect and service are Spring beans guarded by the same property:

```yaml
openframe:
  device:
    aspect:
      enabled: true
```

The property defaults to enabled when it is absent. Set `openframe.device.aspect.enabled` to `false` to disable both interception and event processing.

The service reads the destination from the configuration property below:

```yaml
openframe:
  oss-tenant:
    kafka:
      topics:
        outbound:
          devices-topic: <topic-name>
```

The running tenant deployment supplies MongoDB, Kafka, and the other data services through the repository's service configuration. This module itself does not create a database schema or expose an HTTP endpoint.

## Event Flow

### Machine Save

`MachineRepository.save(..)` is observed after the repository returns. The original `Machine` argument is passed to `processMachineSave`, which reloads its device tags and publishes a complete projection message. `saveAll(..)` follows the same process for each supplied machine.

`MachineWriter.update(..)` is also observed after return. The advice only proceeds when the result is an `Optional<MachineWriteResult>`, and it publishes the `after()` machine image. An empty result produces no event because no device was changed.

```mermaid
sequenceDiagram
    participant Caller
    participant Aspect as "MachineTagEventAspect"
    participant Service as "MachineTagEventServiceImpl"
    participant Repositories as "Device repositories"
    participant Kafka as "Kafka producer"

    Caller->>Aspect: save or update machine
    Aspect->>Service: process machine after success
    Service->>Repositories: load assignments and tags
    Service->>Service: build MachinePinotMessage
    Service->>Kafka: publish keyed by machine ID
    Kafka-->>Caller: asynchronous delivery path
```

### Tag-Assignment Save

A single tag-assignment save is processed only when its entity type is `DEVICE`. The service finds the associated machine, reloads all of its device tags, and emits the complete machine projection. Batch saves are filtered to device assignments and deduplicated by `entityId`, preventing multiple messages for the same machine within one batch.

Assignments for other entity types are ignored because this module publishes device projections only.

### Tag Save

A tag save can affect every machine using that tag. The service finds all device assignments for the tag, reloads each affected machine and its complete tag set, and publishes one projection per machine. This ensures that a tag key or other tag metadata change is reflected for every device that references it.

For `saveAll`, each supplied tag is processed and each tag's affected machines are refreshed.

### Tag-Assignment Delete

The two delete pointcuts use around advice so the service can calculate the projection before the repository removes the assignment:

- `deleteByEntityIdAndTagIdAndEntityType(..)` handles one device assignment. For `DEVICE` assignments, it loads the current machine and removes the deleted tag from the assignment and tag lists used to build the outgoing message.
- `deleteByTagId(..)` finds every affected device before the bulk delete and publishes a projection for each machine with the deleted tag excluded.

The repository operation is always allowed to proceed after the pre-delete processing attempt. If the pre-delete processing fails, the error is logged and the delete still executes.

```mermaid
flowchart TD
    Delete["Tag assignment delete"] --> Kind{"Device assignment?"}
    Kind -->|"No"| Proceed["Proceed with repository delete"]
    Kind -->|"Yes"| Load["Load affected machine or machines"]
    Load --> Exclude["Exclude removed tag"]
    Exclude --> Build["Build post-delete projection"]
    Build --> Publish["Publish MachinePinotMessage"]
    Publish --> Proceed
```

## Projection Message Construction

`MachineTagEventServiceImpl` builds a `MachinePinotMessage` from the machine and related tag state. The message contains:

- Tenant ID from `TenantIdProvider`.
- Machine ID and organization ID.
- Device type and status when present.
- Connectivity derived from the machine telemetry status.
- Agent version key and operating-system type.
- Tag key names.
- Tag key-value facets formatted as `key:value`.
- Directory source names.
- Directory user-link name, using `NONE` when the machine has no directory user link.
- Current ingestion time in milliseconds.

Tag assignments are resolved by tag ID. A tag can contribute multiple values, producing multiple `key:value` entries. Duplicate assignment IDs are handled deterministically when the assignment map is constructed.

The delete paths use a specialized builder that accepts pre-resolved tags and assignments. This is important because the repository still contains the assignment while the around advice runs; explicitly excluding the deleted tag makes the emitted projection represent the intended post-delete state.

## Failure Handling And Delivery Semantics

The module favors persistence continuity over failing the original database operation:

- After-returning advice catches processing exceptions and logs them.
- Machine and tag processing methods catch their own exceptions and log failures.
- A missing machine for a tag or assignment event results in a warning and no publication.
- A failed lookup for machines affected by a tag returns an empty list, preventing publication for unknown targets.
- Bulk processing isolates individual affected machines where the implementation has a per-machine try/catch.
- Around advice rethrows failures from tag saves, preserving the repository save failure semantics, while delete advice proceeds after its pre-delete attempt.

The exact at-least-once or retry behavior of Kafka publication is delegated to `OssTenantRetryingKafkaProducer`. Consumers should treat machine projection messages as refreshes of the current device state and should tolerate repeated messages.

## Repository Operation Matrix

| Operation | Advice | Eligibility | Projection behavior |
| --- | --- | --- | --- |
| Machine save | After returning | Every machine save | Publish one complete machine projection |
| Machine writer update | After returning | A present `MachineWriteResult` | Publish the `after()` machine image |
| Machine save all | After returning | Every supplied machine | Publish one message per machine |
| Tag-assignment save | After returning | `entityType == DEVICE` | Refresh the assigned machine |
| Tag-assignment save all | After returning | Device assignments only | Refresh each affected machine once |
| Tag-assignment delete by entity and tag | Around | `entityType == DEVICE` | Publish with the removed assignment excluded |
| Tag-assignment delete by tag | Around | All matching tag deletes | Refresh every affected machine without the tag |
| Tag save | Around | Tags with an ID | Refresh all machines using the tag |
| Tag save all | Around | Tags with IDs | Refresh machines affected by each tag |

## Integration With The Tenant Services

The module is a library capability consumed by the tenant's Spring applications. Device repositories and domain documents come from the OpenFrame data libraries, while Kafka infrastructure and the `MachinePinotMessage` contract come from the OpenFrame OSS Library dependency set. The tenant service configuration supplies the Kafka topic and data-source connectivity.

Operationally, the path is:

1. A tenant service writes a machine, tag, or device tag assignment.
2. Spring AOP invokes the matching aspect advice.
3. The service resolves the machine's current tags and per-device assignment values.
4. The service adds tenant and device metadata to `MachinePinotMessage`.
5. The retrying producer publishes the message using the machine ID as the Kafka key.
6. Downstream stream or analytics consumers update the device projection used for filtering and reporting.

## Maintenance Guidance

When changing this module, preserve the following invariants:

- Device projections must include the complete tag set, not only the changed tag.
- Non-device tag assignments must not produce device events.
- Delete events must exclude the deleted assignment even though around advice runs before the repository delete.
- Machine writer updates must publish the post-update image from `MachineWriteResult.after()`.
- Tenant ID and machine ID must remain present in every published projection.
- A tag metadata change must refresh every machine assigned to that tag.
- Repository operations should not be made dependent on successful asynchronous projection publication unless that behavior is an explicit design change.

The authoritative implementation and source history are maintained in the [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib).