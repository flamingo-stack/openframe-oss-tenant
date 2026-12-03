# Openframe Data Mongo Common

Openframe Data Mongo Common is the shared domain-model module for MongoDB-backed OpenFrame services. It is published by OpenFrame OSS Library as `com.openframe.oss:openframe-data-mongo-common:7.0.11` and consumed by the tenant services through the MongoDB synchronous and reactive data modules.

The module contains reusable MongoDB document value types, embedded subdocuments, persisted-state enums, retention constants, and a custom audit JSON converter. It does not provide database connectivity or repository implementations; those responsibilities belong to the sibling MongoDB integration modules.

## Module Purpose

Openframe Data Mongo Common establishes a stable vocabulary for data persisted in MongoDB and exchanged between application, repository, and service layers. Its responsibilities are:

- Define the tenant-aware `Device` document and its nested operational, configuration, health, and security state.
- Define reusable embedded organization and contact structures.
- Define persisted state values for onboarding, tickets, operating-system update incidents, tool-agent installation, and client installation.
- Provide a deterministic conversion between MongoDB-compatible values and plain JSON text for audit payloads.
- Centralize the notification-history retention period used by MongoDB TTL indexes.

The module intentionally leaves persistence mechanics to `openframe-data-mongo-sync` and `openframe-data-mongo-reactive`. Those modules configure MongoDB, repositories, converters, indexes, retry behavior, and tenant isolation around the common types defined here.

## Position in the Data Architecture

Openframe Data Mongo Common is a library artifact assembled into tenant applications. A typical synchronous path uses the common document model, a repository from the synchronous data module, and a MongoDB deployment configured by the tenant manifests.

```mermaid
flowchart LR
    App["OpenFrame Service"] --> Model["Openframe Data Mongo Common"]
    Model --> Sync["Mongo Sync Repositories"]
    Model --> Reactive["Mongo Reactive Repositories"]
    Sync --> Mongo["MongoDB"]
    Reactive --> Mongo
    Model --> Audit["Audit JSON Text"]
    Model --> Domain["Shared API and Service Domain"]
```

### Artifact and Version

The tenant repository pins the upstream OpenFrame OSS Library artifacts at version `7.0.11`. The common module is therefore supplied at that library version rather than implemented in this tenant repository. Source links for the documented types point to the corresponding OpenFrame OSS Library revision supplied in the component headers.

## Document Model

### Device Document

`Device` is the only explicitly MongoDB-mapped root document represented in the provided component set. It maps to the `devices` collection and implements `TenantScoped`.

Its persistence contract includes:

- `id`: MongoDB identifier exposed as a `String`.
- `tenantId`: indexed tenant discriminator used for tenant-aware access.
- `machineId`: association to the machine entity used by the broader device model.
- `serialNumber`, `model`, and `osVersion`: device identity and platform metadata.
- `status`: operational status such as `ACTIVE`, `OFFLINE`, or `MAINTENANCE`.
- `type`: the device category represented by the surrounding device domain.
- `lastCheckin`: the most recent device check-in time.
- `configuration`: embedded settings and software information.
- `health`: embedded utilization, process, and alert information.

```mermaid
flowchart TD
    Device["Device document"] --> Identity["Identity and tenant fields"]
    Device --> Runtime["Status and last check-in"]
    Device --> Configuration["DeviceConfiguration"]
    Device --> Health["DeviceHealth"]
    Configuration --> Settings["Settings and network configuration"]
    Configuration --> Software["Installed software"]
    Configuration --> Security["SecuritySettings"]
    Health --> Processes["Active processes"]
    Health --> Alerts["Alert list"]
```

`tenantId` is indexed directly on the document. Tenant isolation and query enforcement are supplied by the MongoDB integration layer, so callers should not treat the common model as a substitute for tenant-aware repositories.

### Device Configuration and Health

`DeviceConfiguration` is an embedded value object containing flexible string maps for settings and network configuration, a list of installed software names, and nested `SecuritySettings`.

`DeviceHealth` is an embedded operational snapshot. It stores CPU, memory, and disk utilization as numeric values, active process names, and a list of `Alert` objects. `Alert` records an identifier, severity, message, timestamp, and resolution flag.

`SecuritySettings` captures firewall and antivirus enablement, encryption status, the last security scan value, and arbitrary security policies. The type is deliberately a data carrier; validation and interpretation of policy values belong to higher layers.

### Organization Contact Values

`Address`, `ContactPerson`, and `ContactInformation` are embedded documents, not independent collections. They support organization records without introducing separate persistence identities.

- `Address` stores street lines, city, state or province, postal code, and country.
- `ContactPerson` stores a person’s name, title, phone, and email.
- `ContactInformation` stores contacts plus physical and mailing addresses. Its contacts list defaults to an empty list, and `mailingAddressSameAsPhysical` defaults to `false`.

These classes use Lombok builders and data accessors. Their embedded nature means changes to field names or nesting can affect existing MongoDB documents and API mappings.

## State and Enumeration Vocabulary

The module uses enums where a finite persisted state is appropriate. These values should be treated as stored-data contracts: renaming or removing a value can make existing documents unreadable or change API behavior.

| Area | Type | Values |
|---|---|---|
| Client configuration | `InstallationType` | `STANDARD`, `GUI_APP`, `SERVICE` |
| Device compliance | `ComplianceState` | `COMPLIANT`, `NON_COMPLIANT`, `IN_REMEDIATION`, `UNKNOWN` |
| Device security | `SecurityState` | `COMPLIANT`, `NON_COMPLIANT`, `UNKNOWN` |
| OS update incidents | `OsUpdateIncidentSeverity` | `LOW`, `MEDIUM`, `HIGH`, `CRITICAL` |
| Ticket activity | `TicketActivityState` | `AI_WORKING`, `AWAITING_EXTERNAL`, `IDLE` |
| Ticket requester matching | `TicketRequesterMatch` | `EMAIL`, `ALIAS`, `MANUAL` |
| Tool-agent installation | `IntegratedToolInstallationTaskStatus` | `PROCESSING`, `PROCESSED`, `FAILED` |
| Tool-agent sessions | `SessionType` | `SERVICE`, `CONSOLE`, `USER` |
| Tool-agent assets | `ToolAgentAssetSource` | `TOOL_API`, `GITHUB` |

`ComplianceRequirement` complements `ComplianceState` by storing a standard, control, compliance boolean, explanatory details, and the time of the last check. It is a value object rather than a root document.

## Onboarding Progress Vocabulary

The onboarding enums define the keys used by progress records in the wider persistence layer.

`TenantOnboardingStep` represents tenant-wide initial setup in this order:

1. `MSP_SETUP`
2. `CUSTOMERS_SETUP`
3. `DEVICE_MANAGEMENT`
4. `MEET_MINGO`

`UserOnboardingStep` represents per-user setup and includes `MEET_MINGO`, `DEVICES`, `TICKETS`, `SCRIPTING`, `MONITORING`, `LOGGING`, `INCIDENTS`, and `KNOWLEDGE_MANAGEMENT`. The older `MEET_MINGO` value remains part of the persisted vocabulary for compatibility with the legacy onboarding page.

The progress records themselves are implemented in the repository layer. The common module supplies the stable step names used by those records and by frontend or service orchestration.

## Ticket and Tool-Agent Types

### Ticket Ownership and Activity

`EmailTicketOwner` is a polymorphic ticket-owner value for email-originated tickets. Its constructor rejects blank addresses, sets the owner type to `EMAIL`, and stores the address. Its Java class name is persisted in MongoDB type metadata (`owner._class`), so renaming or moving the class requires a data migration.

`TicketActivityState` communicates whether ticket work is being performed by AI, waiting on an external party, or idle. `TicketRequesterMatch` records how an email sender was matched to a directory account: primary email, alias, or manual technician selection.

### Tool-Agent Installation and Sessions

`IntegratedToolInstallationTaskStatus` represents asynchronous installation progress. `LocalFilenameConfiguration` associates a local filename with an operating system. `SessionType` distinguishes service, console, and user sessions, while `ToolAgentAssetSource` identifies whether an asset came from the tool API or GitHub.

Together these types support tool-agent installation workflows without coupling the common model to a particular scheduler, message broker, or HTTP client.

## Audit JSON Conversion

`AuditJsonTextConverter` implements Spring Data MongoDB’s `MongoValueConverter<Map<String, ?>, String>` contract. It provides two directions:

- `write` asks the conversion context to materialize the map as a BSON `Document`, then serializes it as relaxed JSON text.
- `read` parses JSON text back into a BSON `Document`, which is returned as the map-compatible value.

The writer uses explicit normalization rules:

- BSON dates become ISO-8601 `Instant` strings.
- Decimal128 values become plain decimal numbers.
- ObjectIds become hexadecimal strings.

This makes audit text stable and human-readable while avoiding extended-JSON representations for these values. The converter relies on the surrounding Spring Data MongoDB conversion context, so it should be registered and used by the MongoDB integration configuration rather than instantiated as an application-level serializer.

```mermaid
sequenceDiagram
    participant Domain as "Audit Domain Value"
    participant Context as "Mongo Conversion Context"
    participant Converter as "AuditJsonTextConverter"
    participant Store as "MongoDB Audit Field"

    Domain->>Converter: write map
    Converter->>Context: convert map to BSON Document
    Context-->>Converter: BSON Document
    Converter-->>Store: relaxed JSON text
    Store->>Converter: read JSON text
    Converter-->>Domain: parsed document map
```

## Notification Retention

`NotificationRetention.HISTORY_TTL_SECONDS` is `2,592,000` seconds, equivalent to 30 days. It is intended for the `expireAfterSeconds` value of a MongoDB TTL index on `createdAt` for notification history and read-state records.

The constant centralizes the policy without creating the index itself. Index creation belongs to the synchronous MongoDB configuration module.

## Integration Boundaries

```mermaid
flowchart TD
    Common["Openframe Data Mongo Common"] --> Documents["Documents and embedded values"]
    Common --> Enums["Persisted state enums"]
    Common --> Converter["Audit JSON converter"]
    Common --> Retention["Notification TTL constant"]
    Documents --> SyncRepo["openframe-data-mongo-sync repositories"]
    Enums --> Services["API and management services"]
    Converter --> AuditRepo["Audit persistence"]
    Retention --> IndexConfig["Mongo index configuration"]
    SyncRepo --> Database["MongoDB"]
    Services --> Database
    AuditRepo --> Database
    IndexConfig --> Database
```

The module does not define:

- Mongo client or template configuration.
- Synchronous or reactive repository interfaces beyond the common value contracts.
- Tenant-isolation interceptors or query policy.
- TTL or other physical index creation.
- REST, GraphQL, messaging, or application service endpoints.

Those concerns are intentionally provided by sibling artifacts assembled by the tenant applications.

## Compatibility and Change Guidance

Treat the following as persistence-sensitive changes:

- Renaming a MongoDB field, collection, enum value, or polymorphic class.
- Moving `EmailTicketOwner` to another package or changing its stored type identifier.
- Changing the structure of embedded organization, device, health, or security values.
- Changing date, decimal, or ObjectId formatting in audit JSON.
- Changing notification retention without coordinating the TTL index configuration.

Before making such changes, inspect repository queries, converters, API DTO mappings, migration scripts, and existing documents. Prefer additive changes and explicit migrations for data already stored in MongoDB.

## Detailed Component Guides

The module is split into focused implementation guides:

- [Audit and Retention](audit-and-retention.md) covers audit JSON conversion and the notification TTL policy.
- [Device Model](device-model.md) covers the tenant-scoped device document and its embedded health, configuration, security, and compliance vocabulary.
- [Organization and Onboarding](organization-and-onboarding.md) covers embedded organization contact values and onboarding step enums.
- [Ticket and Tool Agent](ticket-and-tool-agent.md) covers ticket ownership and activity values plus tool-agent installation and session types.
- [Client and RMM Vocabulary](client-and-rmm-vocabulary.md) covers client installation and operating-system update incident values.

## Source Components

The documented implementation is supplied by OpenFrame OSS Library at the revision referenced by the component inventory:

- [AuditJsonTextConverter](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-common/src/main/java/com/openframe/data/document/audit/AuditJsonTextConverter.java)
- [Device](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-common/src/main/java/com/openframe/data/document/device/Device.java)
- [DeviceConfiguration](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-common/src/main/java/com/openframe/data/document/device/DeviceConfiguration.java)
- [DeviceHealth](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-common/src/main/java/com/openframe/data/document/device/DeviceHealth.java)
- [ContactInformation](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-common/src/main/java/com/openframe/data/document/organization/ContactInformation.java)
- [EmailTicketOwner](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-common/src/main/java/com/openframe/data/document/ticket/EmailTicketOwner.java)
- [NotificationRetention](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-common/src/main/java/com/openframe/data/document/notification/NotificationRetention.java)

The remaining enums and value objects are in the same upstream module path and are listed in the supplied component inventory.