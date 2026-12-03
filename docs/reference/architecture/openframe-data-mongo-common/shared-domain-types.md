# Shared Domain Types

The Shared Domain Types module contains the small, cross-cutting value types, enumerations, persistence constants, and conversion logic used by OpenFrame's MongoDB-backed domain model. The module is supplied by the `openframe-data-mongo-common` artifact from OpenFrame OSS Library version `7.0.11` and is consumed by the tenant services that persist or exchange audit, notification, ticket, operating-system-update, and tool-agent data.

Unlike a service module, Shared Domain Types does not expose an application entry point or orchestrate a workflow. Its responsibility is to make shared domain vocabulary and serialization behavior consistent across repositories, APIs, persistence adapters, and background processing.

## Module Scope

The module contains twelve core components in the following areas:

| Area | Components | Responsibility |
|---|---|---|
| Audit Persistence | `AuditJsonTextConverter` | Converts MongoDB values between JSON text and `Map<String, ?>` values. |
| Client Configuration | `InstallationType` | Identifies the installation mode used by an OpenFrame client. |
| Notifications | `NotificationRetention` | Defines the shared notification-history TTL. |
| Operating System Updates | `OsUpdateIncidentSeverity` | Classifies the urgency of an OS-update incident. |
| Ticketing | `EmailTicketOwner`, `TicketActivityState`, `TicketRequesterMatch` | Represents an email ticket owner and ticket workflow or requester-matching states. |
| Tool Agent | `IntegratedToolInstallationTaskStatus`, `LocalFilenameConfiguration`, `SessionType`, `ToolAgentAssetSource` | Describes integrated-tool installation progress, local filenames, session context, and asset origin. |

All Java types are defined in the OpenFrame OSS Library source repository. The tenant repository assembles them through the pinned Maven dependency rather than defining duplicate tenant-local versions.

## Architecture Overview

Shared Domain Types sits at the boundary between domain behavior and persistence. Enumerations provide stable values for state and classification, the configuration object carries platform-specific filename information, and the converter adapts structured MongoDB values to text fields such as audit payloads.

```mermaid
flowchart LR
    Services["OpenFrame Services"] --> DomainTypes["Shared Domain Types"]
    DomainTypes --> MongoCommon["MongoDB Common Model"]
    MongoCommon --> MongoStore["MongoDB Persistence"]
    DomainTypes --> Messaging["API And Messaging Payloads"]
    DomainTypes --> ClientConfig["Client Configuration"]
    classDef shared stroke-width:2px
    classDef external stroke-dasharray:4 2
    class DomainTypes shared
    class MongoCommon,MongoStore,Messaging,ClientConfig external
```

The module is intentionally data-oriented. It does not decide when a ticket changes state, when an OS update is scheduled, or how an integrated tool is installed. Those decisions belong to service and orchestration modules; Shared Domain Types supplies the values those modules exchange and persist.

## Dependency And Ownership Model

The runtime dependency chain is:

1. The tenant build pins `com.openframe.oss:openframe-data-mongo-common` at version `7.0.11`.
2. That artifact supplies the classes documented here.
3. Tenant-side services use the classes in repositories, converters, controllers, message handlers, and configuration code.
4. MongoDB stores values produced by the shared model and converter.

```mermaid
flowchart TD
    TenantBuild["Tenant Build"] --> Artifact["openframe-data-mongo-common 7.0.11"]
    Artifact --> SharedTypes["Shared Domain Types"]
    SharedTypes --> Persistence["MongoDB Repositories"]
    SharedTypes --> Services["Domain Services"]
    SharedTypes --> Messages["API And Event Messages"]
```

The source implementation is maintained in the OpenFrame OSS Library. Source links in the tables below point to the exact library files represented by this module.

## Audit JSON Conversion

`AuditJsonTextConverter` implements Spring Data MongoDB's `MongoValueConverter<Map<String, ?>, String>` contract. It provides two directions:

- `read(String json, MongoConversionContext context)` parses JSON text into a BSON `Document` and returns it as a map-compatible value.
- `write(Map<String, ?> values, MongoConversionContext context)` delegates object mapping to the Mongo conversion context, then serializes the resulting `Document` into JSON text.

The writer uses relaxed JSON output with explicit representations for values that commonly vary between BSON and JSON:

| Value | Output Representation |
|---|---|
| Dates | ISO-8601 text generated from epoch milliseconds through `Instant`. |
| Decimal128 values | Plain decimal numbers without scientific-notation formatting. |
| Object IDs | Hexadecimal strings. |
| Other mapped values | BSON `Document` values produced by the supplied conversion context. |

This makes audit text more portable and readable than a BSON-specific representation while retaining the Mongo conversion context's mapping behavior.

```mermaid
sequenceDiagram
    participant Model as Domain Model
    participant Converter as Audit JSON Converter
    participant Context as Mongo Conversion Context
    participant Store as MongoDB Document
    Model->>Converter: write map of audit values
    Converter->>Context: map values to a Document
    Context-->>Converter: converted Document
    Converter->>Store: serialize relaxed JSON text
    Store-->>Converter: stored text when reading
    Converter->>Store: parse JSON text
    Store-->>Converter: Document-backed map
    Converter-->>Model: restored audit values
```

The converter uses a null `TypeInformation<Document>` value deliberately when writing. The conversion context therefore produces the document without an additional type hint from this converter.

**Source:** [`AuditJsonTextConverter.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-common/src/main/java/com/openframe/data/document/audit/AuditJsonTextConverter.java)

## Client Installation Types

`InstallationType` defines the supported client installation modes:

| Value | Meaning |
|---|---|
| `STANDARD` | The standard OpenFrame client installation. |
| `GUI_APP` | A GUI application installation. |
| `SERVICE` | A service-oriented installation. |

Because this is an enum, serialized consumers should treat the values as a controlled vocabulary. Adding or renaming a value can affect persisted configuration, client update logic, and compatibility with services that deserialize the value.

**Source:** [`InstallationType.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-common/src/main/java/com/openframe/data/document/clientconfiguration/InstallationType.java)

## Notification Retention

`NotificationRetention.HISTORY_TTL_SECONDS` is the shared notification retention constant. Its value is `2,592,000` seconds, equivalent to 30 days. The constant is intended for the MongoDB TTL index's `expireAfterSeconds` setting on the `createdAt` field of notification history and read-state records.

```mermaid
flowchart TD
    Created["Notification Created"] --> CreatedAt["createdAt Timestamp"]
    CreatedAt --> TtlIndex["MongoDB TTL Index"]
    TtlIndex --> ThirtyDays["30 Days"]
    ThirtyDays --> Expired["Notification History Expires"]
```

Keeping the value in a shared class prevents notification producers, repositories, and index configuration from drifting to different retention periods.

**Source:** [`NotificationRetention.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-common/src/main/java/com/openframe/data/document/notification/NotificationRetention.java)

## Operating System Update Severity

`OsUpdateIncidentSeverity` classifies an operating-system update incident using four levels:

- `LOW`
- `MEDIUM`
- `HIGH`
- `CRITICAL`

The enum is a classification value, not a prioritization algorithm. Scheduling, escalation, user notification, and remediation behavior must be implemented by the OS-update services that consume it.

**Source:** [`OsUpdateIncidentSeverity.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-common/src/main/java/com/openframe/data/document/rmm/osupdate/OsUpdateIncidentSeverity.java)

## Ticket Domain Types

### Email Ticket Owner

`EmailTicketOwner` is a concrete `TicketOwner` specialization for an email address. Its constructor:

1. Requires the address to contain non-whitespace text by calling `Assert.hasText`.
2. Sets the inherited owner type to `TicketOwnerType.EMAIL`.
3. Stores the supplied address.

Lombok supplies getter, `toString`, equality, hash-code, and protected no-argument-constructor behavior. The protected no-argument constructor supports persistence frameworks while the public constructor enforces the normal creation invariant.

The source explicitly warns that the Java class name is stored data in the `owner._class` field. Renaming or moving this class therefore requires a data migration. This is a persistence-compatibility constraint, not merely a source-level refactoring concern.

**Source:** [`EmailTicketOwner.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-common/src/main/java/com/openframe/data/document/ticket/EmailTicketOwner.java)

### Ticket Activity State

`TicketActivityState` describes the current activity posture of a ticket:

| Value | Interpretation |
|---|---|
| `AI_WORKING` | AI-driven processing is active. |
| `AWAITING_EXTERNAL` | Progress is waiting on an external party or system. |
| `IDLE` | No active processing is recorded. |

These values express state; they do not themselves perform transitions or enforce allowed state sequences.

**Source:** [`TicketActivityState.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-common/src/main/java/com/openframe/data/document/ticket/TicketActivityState.java)

### Ticket Requester Match

`TicketRequesterMatch` records how an email ticket sender was matched to a directory account:

| Value | Meaning |
|---|---|
| `EMAIL` | The sender matched the account's primary address. |
| `ALIAS` | The sender matched one of the account's other addresses. |
| `MANUAL` | A technician selected the account manually. |

The value preserves provenance for requester identity resolution and allows downstream systems to distinguish an automatic primary-address match from an alias or technician decision.

**Source:** [`TicketRequesterMatch.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-common/src/main/java/com/openframe/data/document/ticket/TicketRequesterMatch.java)

## Tool-Agent Domain Types

### Integrated Tool Installation Status

`IntegratedToolInstallationTaskStatus` represents the lifecycle of an integrated-tool installation task:

```mermaid
stateDiagram-v2
    [*] --> PROCESSING
    PROCESSING --> PROCESSED
    PROCESSING --> FAILED
    PROCESSED --> [*]
    FAILED --> [*]
```

The states are:

- `PROCESSING`: the installation task is in progress.
- `PROCESSED`: the task completed successfully.
- `FAILED`: the task ended unsuccessfully.

Retry and recovery policy are outside this type. A service may decide whether a failed task can be retried, but the shared enum only records the outcome.

**Source:** [`IntegratedToolInstallationTaskStatus.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-common/src/main/java/com/openframe/data/document/toolagent/IntegratedToolInstallationTaskStatus.java)

### Local Filename Configuration

`LocalFilenameConfiguration` is a mutable data object with two fields:

| Field | Purpose |
|---|---|
| `filename` | The local filename associated with the tool-agent asset or operation. |
| `os` | The operating-system identifier for which the filename applies. |

Lombok's `@Data` annotation provides accessors, mutators, equality, hash code, and a string representation. The object is suitable for configuration payloads where a filename differs by operating system.

**Source:** [`LocalFilenameConfiguration.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-common/src/main/java/com/openframe/data/document/toolagent/LocalFilenameConfiguration.java)

### Session Type

`SessionType` identifies the operating context in which a tool agent session runs:

- `SERVICE`: a background service session.
- `CONSOLE`: a console or terminal session.
- `USER`: a user-session context.

The value lets services and persistence models distinguish execution context without embedding platform-specific logic in the shared type.

**Source:** [`SessionType.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-common/src/main/java/com/openframe/data/document/toolagent/SessionType.java)

### Tool-Agent Asset Source

`ToolAgentAssetSource` identifies where a tool-agent asset was obtained:

| Value | Source |
|---|---|
| `TOOL_API` | The asset came from the tool API. |
| `GITHUB` | The asset came from GitHub. |

The enum records origin and does not implement download behavior, authentication, or fallback selection.

**Source:** [`ToolAgentAssetSource.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-common/src/main/java/com/openframe/data/document/toolagent/ToolAgentAssetSource.java)

## Data And Process Flows

### Audit Persistence Flow

1. A service assembles audit values as a map.
2. Spring Data invokes `AuditJsonTextConverter.write` for the mapped field.
3. The conversion context creates a BSON `Document`.
4. The converter serializes dates, decimals, and object IDs using the configured portable representations.
5. MongoDB stores the JSON text.
6. During reads, `AuditJsonTextConverter.read` parses the text back into a document-backed map.

### Notification Expiration Flow

1. A notification history record is written with `createdAt`.
2. MongoDB evaluates the TTL index configured with `HISTORY_TTL_SECONDS`.
3. After 30 days, MongoDB removes the expired history or read-state record.
4. Application services do not need to run a separate cleanup loop for this retention rule.

### Tool-Agent Installation Flow

1. A service creates an installation task and marks it `PROCESSING`.
2. The service resolves the local filename and operating-system context through `LocalFilenameConfiguration`.
3. The asset origin is recorded as `TOOL_API` or `GITHUB`.
4. The task is finalized as `PROCESSED` or `FAILED`.
5. Other services can use the status and source values for reporting, retries, or diagnostics.

## Compatibility And Change Guidance

Shared domain types are persistence-facing contracts. Changes should be reviewed for both source compatibility and stored-data compatibility.

- Preserve enum spellings once values are persisted or exchanged through APIs and messages.
- Treat additions to enums as compatibility changes for clients that validate a closed set of values.
- Do not rename or move `EmailTicketOwner` without planning a MongoDB migration for stored class metadata.
- Preserve the 30-day notification retention behavior unless index configuration and operational expectations are updated together.
- Keep audit JSON representations stable where consumers depend on text comparisons, exports, or downstream parsing.
- Use the shared types instead of creating parallel service-local enums or constants.
- Keep orchestration, validation workflows, retry policy, and transport concerns in their owning service modules.

## Summary

Shared Domain Types provides the stable vocabulary that connects OpenFrame's MongoDB model and service workflows. It standardizes audit serialization, client installation modes, notification retention, OS-update severity, ticket ownership and activity, requester matching, and tool-agent installation metadata. Its small surface area has broad impact because these values cross persistence and service boundaries; changes should therefore be treated as domain-contract changes rather than isolated utility edits.
