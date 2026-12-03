# Enrichment And Streams

## Overview

The Enrichment And Streams module is the event-enrichment boundary in `openframe-stream-service-core`, version `7.0.11`, from the OpenFrame OSS Library. In this repository, the library is assembled into the `openframe-stream` service. The module combines two related responsibilities:

- It enriches activity events with host and agent identity before publishing them to an outbound Kafka topic.
- It enriches integrated-tool and native OpenFrame RMM Debezium events with tenant, organization, machine, user, and execution metadata before downstream processing.
- It consumes tenant-cluster Kafka events through a shared JSON listener and delegates message interpretation to the generic processor.

The module does not expose an HTTP API. Its external contract is defined by Kafka topics, message headers, enrichment types, and the records written to backing repositories and caches during enrichment.

## Runtime Context

The implementation comes from the following upstream library artifact:

- Maven artifact: `com.openframe.oss:openframe-stream-service-core`
- Version consumed by this repository: `7.0.11`
- Runtime service in this repository: `openframe-stream`
- Source repository: [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib)

The four core components documented here are implemented in the upstream library:

- [ActivityEnrichmentService](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-stream-service-core/src/main/java/com/openframe/stream/service/ActivityEnrichmentService.java)
- [PreEnrichedDataEnrichmentService](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-stream-service-core/src/main/java/com/openframe/stream/service/PreEnrichedDataEnrichmentService.java)
- [RmmEnrichmentService](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-stream-service-core/src/main/java/com/openframe/stream/service/rmm/RmmEnrichmentService.java)
- [JsonKafkaListener](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-stream-service-core/src/main/java/com/openframe/stream/listener/JsonKafkaListener.java)

## Architecture Overview

Enrichment And Streams has two processing paths. The first is a Kafka Streams topology dedicated to Fleet MDM activity correlation. The second is a consumer-side enrichment path for integrated-tool and RMM events.

```mermaid
flowchart LR
    FleetActivity["Fleet MDM activity topic"] --> ActivityService["ActivityEnrichmentService"]
    HostActivity["Fleet MDM host activity topic"] --> ActivityService
    ActivityService --> EnrichedActivity["Enriched Fleet MDM event topic"]
    EnrichedActivity --> Downstream["Downstream stream consumers"]

    IntegratedEvents["Tenant-cluster integrated-tool topics"] --> JsonListener["JsonKafkaListener"]
    JsonListener --> GenericProcessor["Generic JSON message processor"]
    GenericProcessor --> PreEnriched["Pre-enriched data path"]
    GenericProcessor --> RmmPath["RMM results path"]
    PreEnriched --> EventProcessing["Event processing and delivery"]
    RmmPath --> EventProcessing

    Cache["Machine and organization cache"] --> RmmPath
    RmmRepositories["RMM execution and script repositories"] --> RmmPath
```

The activity path is enabled by default unless `kafka.stream.enabled` is explicitly set to `false`. The JSON listener is enabled by default for tenant-cluster mode unless `openframe.cluster.mode` is set to a different value.

## Component Responsibilities

### Activity Enrichment Service

`ActivityEnrichmentService` builds a Spring Kafka Streams topology. It reads activity records and host-activity records, correlates them by activity identifier, adds host identity, classifies the event, and publishes the result.

Its constructor-injected collaborators are Kafka serializers and deserializers:

- An input `Serde<ActivityMessage>` for activity records.
- An output `Serde<ActivityMessage>` for enriched records.
- A `Serde<HostActivityMessage>` for host-activity records.

The topic names are supplied through configuration properties rather than hard-coded topic strings.

### Pre-Enriched Data Enrichment Service

`PreEnrichedDataEnrichmentService` handles events whose producer already supplied organization, user, and tenant information. It deliberately performs no machine or agent lookup. This is appropriate for events such as organization-scoped Microsoft 365 directory audit events that do not have an agent association.

The service copies these values from `DeserializedDebeziumMessage` into `IntegratedToolEnrichedData`:

- Organization identifier.
- Organization name.
- User identifier.
- Tenant identifier.

If the incoming tenant identifier is blank, it obtains the tenant identifier from `TenantIdProvider`. The resolved value is written both to the enrichment result and back to the message. The service reports its type as `PRE_ENRICHED`.

### RMM Enrichment Service

`RmmEnrichmentService` enriches native OpenFrame RMM execution-result events. The implementation supports script results and is structured to support command results as well. Unlike an external-tool enrichment path, the event's `agentId` is treated as the OpenFrame machine identifier directly; no external tool-connection lookup is required.

The service uses:

- `MachineIdCacheService` for machine and organization information.
- `ClusterTenantIdResolver`, when available, for cluster-aware tenant resolution.
- `TenantIdProvider` as the fallback tenant source.
- `ScriptExecutionRepository` for execution initiator and execution source.
- `CommandExecutionRepository` for test-run detection when no script-execution record is available.
- `ScriptRepository` for script creation source.

The service reports its type as `RMM_RESULTS`.

### JSON Kafka Listener

`JsonKafkaListener` is the tenant-cluster consumer fan-in for integrated-tool Debezium events. It listens to four configured topics and receives a `CommonDebeziumMessage` together with the `MESSAGE_TYPE_HEADER` value. It does not enrich or transform the record itself; it delegates both the message and its message type to `GenericJsonMessageProcessor`.

The listener is conditional on `openframe.cluster.mode=tenant`, with tenant mode enabled when the property is absent. This prevents tenant-cluster topic placeholders from being required in deployments that use another cluster topology.

## Activity Correlation Flow

The activity topology correlates two streams with a five-second join window.

```mermaid
sequenceDiagram
    participant ActivityTopic as Fleet MDM activity topic
    participant HostTopic as Fleet MDM host activity topic
    participant Topology as Activity enrichment topology
    participant OutputTopic as Enriched event topic

    ActivityTopic->>Topology: Read ActivityMessage
    Topology->>Topology: Key by activity payload after id
    HostTopic->>Topology: Read HostActivityMessage
    Topology->>Topology: Reject records without activity id
    Topology->>Topology: Key by HostActivity activity id
    Topology->>Topology: Left join within five seconds
    Topology->>Topology: Copy host id to hostId and agentId
    Topology->>Topology: Add message type and type id headers
    Topology->>OutputTopic: Publish enriched ActivityMessage
```

### Input Normalization

The activity stream reads from the configured Fleet MDM activity topic and changes each record key to the activity identifier in `payload.after.id`. Records with a null value, null payload, or null `payload.after` produce a null key and are not useful for correlation.

The host-activity stream reads from the configured host-activity topic. It filters out records without a valid `payload.after` or without `activityId`, then maps each remaining record to the host activity identifier. The two streams therefore use the same correlation key even when their original Kafka keys differ.

### Join And Mutation

The topology performs a left join from activity records to host-activity records with a five-second `JoinWindows.ofTimeDifferenceWithNoGrace` window. The left side is retained when no host activity arrives within the window.

When a matching host activity contains a non-null `hostId`, the service sets:

- `Activity.hostId` to the host identifier.
- `Activity.agentId` to the string form of the same host identifier.

If the activity is malformed, the host record is absent, or `hostId` is null, the original activity is returned unchanged. These cases are logged at warning or debug level according to the severity of the condition.

### Output Headers And Classification

Before writing to the configured enriched-activities topic, the topology runs a fixed-key processor that appends two headers:

- `MESSAGE_TYPE_HEADER`, containing `FLEET_MDM_POLICY_ACTIVITY_EVENT` for `created_policy`, `edited_policy`, `deleted_policy`, and `applied_spec_policy` activity types.
- `MESSAGE_TYPE_HEADER`, containing `FLEET_MDM_EVENT` for all other activity types.
- `__TypeId__`, containing `com.openframe.kafka.model.debezium.CommonDebeziumMessage`.

The implementation adds one `MESSAGE_TYPE_HEADER` value per record. The policy classification is based on the activity type in `payload.after.activityType`.

## Debezium Event Enrichment Flow

Integrated-tool and RMM events enter through the listener and are routed by the generic message-processing layer to an enrichment strategy. The supplied components define two strategies with different assumptions about the event source.

```mermaid
flowchart TD
    Record["Common Debezium message"] --> Listener["JsonKafkaListener"]
    Listener --> Processor["Generic JSON message processor"]
    Processor --> TypeDecision{{"Enrichment type"}}
    TypeDecision -->|"Pre-enriched"| PreService["PreEnrichedDataEnrichmentService"]
    TypeDecision -->|"RMM results"| RmmService["RmmEnrichmentService"]
    PreService --> EnrichedData["IntegratedToolEnrichedData"]
    RmmService --> EnrichedData
    EnrichedData --> EventPipeline["Downstream event pipeline"]
```

### Pre-Enriched Processing

The pre-enriched strategy trusts organization and user fields already stamped by the producer. It fills the tenant from the message when present, otherwise from the current tenant provider. This makes the strategy suitable for producer-scoped audit events and avoids incorrectly associating an event with a machine that does not exist.

A null message returns an empty enrichment object. A non-null message is updated with the resolved tenant identifier so later pipeline stages see the same tenant value used in the enrichment result.

### Native RMM Processing

The RMM strategy processes the message in four conceptual stages:

1. Resolve machine information from `message.agentId`.
2. Resolve execution metadata from the Debezium `after` object.
3. Resolve script creation metadata when a script identifier is available.
4. Resolve and write the effective tenant identifier.

```mermaid
flowchart TD
    RmmMessage["RMM Debezium message"] --> MachineStage["Resolve machine by agentId"]
    MachineStage --> MachineData["Machine and organization fields"]
    RmmMessage --> ExecutionStage["Read tenantId and executionId"]
    ExecutionStage --> ExecutionLookup["Find script or command execution"]
    ExecutionLookup --> ExecutionData["User and execution source"]
    ExecutionLookup --> TestRun["Detect test run"]
    RmmMessage --> ScriptStage["Read scriptId or execution script id"]
    ScriptStage --> ScriptLookup["Find script"]
    ScriptLookup --> CreationData["Script creation source"]
    RmmMessage --> TenantStage["Resolve tenant"]
    TenantStage --> TenantData["Tenant identifier"]
    MachineData --> Result["IntegratedToolEnrichedData"]
    ExecutionData --> Result
    TestRun --> Destinations["Hide selected destinations for test runs"]
    CreationData --> Result
    TenantData --> Result
```

#### Machine Resolution

The service reads `agentId` as a machine identifier and queries `MachineIdCacheService`. When found, it copies machine identifier, hostname, and nickname into the result. It then resolves the associated organization and copies organization identifier and name when the organization is available.

An absent machine identifier results in no machine lookup. An unknown machine produces a warning and leaves machine and organization fields unset rather than failing the event.

#### Execution Resolution

The service reads `tenantId`, `executionId`, and optionally `scriptId` from the Debezium `payload.after` JSON object. If tenant or execution identifiers are missing, execution lookup is skipped.

When a script-execution record is found, the service copies:

- `initiatedBy` to the enriched user identifier.
- The execution source, defaulting to `MANUAL` when the stored source is null.

If no script-execution record is available, the service checks `CommandExecutionRepository` to determine whether the event belongs to a test run.

#### Script Metadata And Test Runs

The service uses the explicit script identifier when present. Otherwise, it uses the script identifier from the script-execution record. If a script is found, its creation source is copied to the enrichment result, defaulting to `MANUAL` when the source is null.

Test runs are marked with hidden destinations `LOKI_EVENT_LOG` and `KAFKA_PINOT`. This prevents test execution results from being sent to those destinations while preserving the event for other processing paths. A repository lookup failure is logged and does not abort the enrichment method.

#### Tenant Resolution

When a `ClusterTenantIdResolver` is available, the service resolves the tenant from the message tenant value through that resolver. Otherwise, it uses `TenantIdProvider`. The effective tenant is placed in both `IntegratedToolEnrichedData` and the source message.

## Configuration And Topic Contracts

The component code references the following configuration properties. The deployed service supplies the concrete topic names and consumer group.

| Property | Used By | Purpose |
|---|---|---|
| `kafka.stream.enabled` | `ActivityEnrichmentService` | Enables the activity Kafka Streams topology; defaults to enabled. |
| `openframe.oss-tenant.kafka.topics.inbound.fleet-mdm-activities.name` | `ActivityEnrichmentService` | Activity stream input topic. |
| `openframe.oss-tenant.kafka.topics.inbound.fleet-mdm-host-activities.name` | `ActivityEnrichmentService` | Host-activity correlation input topic. |
| `openframe.oss-tenant.kafka.topics.inbound.fleet-mdm-events.name` | `ActivityEnrichmentService`, `JsonKafkaListener` | Enriched activity output and Fleet MDM event input, depending on the component. |
| `openframe.cluster.mode` | `JsonKafkaListener` | Enables the tenant-cluster listener when set to `tenant`; defaults to tenant mode. |
| `openframe.oss-tenant.kafka.topics.inbound.meshcentral-events.name` | `JsonKafkaListener` | MeshCentral event input topic. |
| `openframe.oss-tenant.kafka.topics.inbound.fleet-mdm-query-result-events.name` | `JsonKafkaListener` | Fleet MDM query-result input topic. |
| `openframe.oss-tenant.kafka.topics.inbound.fleet-mdm-policy-membership-events.name` | `JsonKafkaListener` | Fleet MDM policy-membership input topic. |
| `spring.oss-tenant.kafka.consumer.group-id` | `JsonKafkaListener` | Consumer group for integrated-tool events. |

The activity topology uses string keys. Its input and output value serialization is explicit through the supplied Kafka `Serde` instances, which keeps the topology's serialization contract separate from the topic names.

## Failure Handling And Observability

The module favors record-level tolerance for incomplete enrichment data:

- Null activity or host-activity payloads are filtered or returned unchanged.
- Missing host information does not prevent the activity event from being published.
- Unknown machines leave machine fields unset and generate a warning.
- Missing execution identifiers skip repository enrichment.
- Repository failures during RMM execution enrichment are logged and do not escape the enrichment method.
- Missing tenant values use the configured tenant provider or cluster resolver.

The activity topology logs when it is built and when construction completes. Correlation and enrichment details are logged at debug level, while malformed or unresolved machine conditions use warning-level logging.

## Data Flow Summary

```mermaid
flowchart LR
    ActivityInput["ActivityMessage"] --> ActivityKey["Activity id key"]
    HostInput["HostActivityMessage"] --> HostKey["Activity id key"]
    ActivityKey --> Join["Five-second left join"]
    HostKey --> Join
    Join --> HostFields["hostId and agentId"]
    HostFields --> Headers["Message classification headers"]
    Headers --> ActivityOutput["Enriched activity event"]

    DebeziumInput["DeserializedDebeziumMessage"] --> SourceChoice{{"Source already enriched?"}}
    SourceChoice -->|"Yes"| DirectFields["Organization, user, tenant"]
    SourceChoice -->|"No, native RMM"| Lookups["Machine, execution, script, tenant lookups"]
    DirectFields --> EnrichmentResult["IntegratedToolEnrichedData"]
    Lookups --> EnrichmentResult
```

## Operational Considerations

### Event Ordering And Join Timing

The activity correlation depends on both records arriving within the five-second join window. Because the join has no grace period, a late host-activity record does not retroactively enrich an already emitted activity record. Consumers should therefore treat missing host fields as a valid outcome of incomplete or late correlation.

### Tenant Isolation

Tenant identifiers are resolved at the enrichment boundary and written back to the message. The pre-enriched path preserves producer-provided organization and user data, while the RMM path derives organization data from the machine cache and tenant data from the cluster-aware resolver or tenant provider.

### Test Data

Native RMM test runs are explicitly excluded from the Loki event-log and Kafka Pinot destinations. This behavior is applied after execution lookup and is independent of whether script metadata can be resolved.

### Deployment Mode

`JsonKafkaListener` is intended for tenant-cluster deployments. Deployments using another cluster mode should disable this listener through `openframe.cluster.mode` so tenant-specific topic placeholders are not required.

## Extension Guidance

Changes to this module should preserve the following contracts:

- Keep activity correlation keyed by the activity identifier from the record payload, not by an assumed original Kafka key.
- Preserve left-join behavior so activities remain observable when host metadata is absent.
- Add or update message classification headers when introducing new activity categories.
- Keep pre-enriched events free of machine lookups unless the event contract changes.
- Keep native RMM machine resolution based on the machine identifier carried in `agentId`.
- Treat missing cache or repository data as a partial-enrichment result rather than an automatic processing failure.
- Update topic and consumer-group configuration together with any listener contract changes.

## Summary

Enrichment And Streams converts raw Fleet MDM activity and Debezium events into tenant-aware, classified, and operationally useful records. `ActivityEnrichmentService` performs time-bounded activity correlation and header classification. `PreEnrichedDataEnrichmentService` preserves trusted producer metadata while filling tenant context. `RmmEnrichmentService` resolves native RMM machine, organization, execution, script, and test-run information. `JsonKafkaListener` provides the tenant-cluster entry point that feeds integrated-tool events into the shared processing pipeline.
