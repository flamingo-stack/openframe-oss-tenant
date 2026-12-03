# Client And Rmm Vocabulary

## Overview

The Client And Rmm Vocabulary module defines the small, stable set of enumerated values used by OpenFrame to describe client installation modes and operating-system update incident severity. It is implemented in the shared `openframe-data-mongo-common` library and consumed by this tenant at version `7.0.11`.

Although the module contains only two enums, these values form part of the domain vocabulary shared across persistence, RMM services, API processing, event handling, and client lifecycle workflows. Keeping them centralized prevents each service from inventing incompatible strings for the same concepts.

The module belongs to [OpenFrame Data Mongo Common](openframe-data-mongo-common.md), which supplies the shared document model used by the tenant.

## Responsibilities

The Client And Rmm Vocabulary module has two responsibilities:

- Describe how an OpenFrame client is installed: `STANDARD`, `GUI_APP`, or `SERVICE`.
- Classify the severity of an operating-system update incident: `LOW`, `MEDIUM`, `HIGH`, or `CRITICAL`.

It does not perform validation, persistence, transport, scheduling, update execution, or UI rendering. Those behaviors belong to the services and repositories that use these values.

## Module Contents

| Type | Package | Values | Domain Meaning |
| --- | --- | --- | --- |
| `InstallationType` | `com.openframe.data.document.clientconfiguration` | `STANDARD`, `GUI_APP`, `SERVICE` | The installation form used by the OpenFrame client. |
| `OsUpdateIncidentSeverity` | `com.openframe.data.document.rmm.osupdate` | `LOW`, `MEDIUM`, `HIGH`, `CRITICAL` | The operational impact or urgency assigned to an OS update incident. |

Both types are Java enums. Their identifiers are the serialized vocabulary exposed to Java consumers and should be treated as stable contract values.

## Architecture Overview

The enums sit at the shared-domain boundary. Client lifecycle code uses `InstallationType`, while RMM operating-system update code uses `OsUpdateIncidentSeverity`. Persistence and API layers can depend on the same definitions without duplicating the allowed value set.

```mermaid
flowchart LR
    Tenant["OpenFrame OSS Tenant"] --> Library["OpenFrame Data Mongo Common"]
    Library --> Vocabulary["Client And Rmm Vocabulary"]
    Vocabulary --> Install["Installation Type"]
    Vocabulary --> Severity["OS Update Incident Severity"]
    Install --> Client["Client Lifecycle And Update Flows"]
    Severity --> Rmm["RMM OS Update Flows"]
    Client --> Storage["Mongo Documents And Repositories"]
    Rmm --> Storage
```

The tenant consumes the library as the Maven artifact `com.openframe.oss:openframe-data-mongo-common`, pinned to `7.0.11`. The vocabulary is therefore maintained in the library source rather than reimplemented in tenant services.

## Installation Type

`InstallationType` is declared in `com.openframe.data.document.clientconfiguration`:

- `STANDARD` represents the standard client installation path.
- `GUI_APP` represents installation as a graphical application.
- `SERVICE` represents installation as an operating-system service.

The enum gives client installation and updater workflows a common discriminator. In the wider client domain, installation mode can influence which launcher, updater, process-management strategy, or platform integration is selected. The enum itself intentionally contains no platform-specific behavior.

### Installation Type Flow

```mermaid
flowchart TD
    Detect["Detect Or Read Client Installation"] --> Mode["Installation Type"]
    Mode --> Standard["STANDARD"]
    Mode --> Gui["GUI_APP"]
    Mode --> Service["SERVICE"]
    Standard --> ClientFlow["Select Client Lifecycle Behavior"]
    Gui --> ClientFlow
    Service --> ClientFlow
    ClientFlow --> Persist["Persist Or Publish Client State"]
```

### Source Definition

The authoritative definition is [`InstallationType.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-common/src/main/java/com/openframe/data/document/clientconfiguration/InstallationType.java) in the OpenFrame OSS Library.

```java
package com.openframe.data.document.clientconfiguration;

public enum InstallationType {
    STANDARD,
    GUI_APP,
    SERVICE
}
```

## OS Update Incident Severity

`OsUpdateIncidentSeverity` is declared in `com.openframe.data.document.rmm.osupdate` and provides an ordered operational classification:

- `LOW` indicates limited impact or urgency.
- `MEDIUM` indicates a material issue that should be addressed through normal operational handling.
- `HIGH` indicates elevated impact or urgency and may require prioritization.
- `CRITICAL` indicates the highest impact or urgency and should receive immediate attention according to the consuming workflow.

The enum defines labels, not escalation policy. Consumers decide how a severity affects notifications, dashboards, queues, remediation, or reporting. The declaration does not itself guarantee that enum declaration order is used as a numeric priority; consumers should use explicit policy when ordering is required.

### OS Update Incident Flow

```mermaid
flowchart TD
    Report["OS Update Result Or Incident"] --> Classify["Classify Incident"]
    Classify --> Low["LOW"]
    Classify --> Medium["MEDIUM"]
    Classify --> High["HIGH"]
    Classify --> Critical["CRITICAL"]
    Low --> Handle["RMM Incident Handling"]
    Medium --> Handle
    High --> Handle
    Critical --> Handle
    Handle --> Record["Persist, Publish, Or Report"]
```

### Source Definition

The authoritative definition is [`OsUpdateIncidentSeverity.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-common/src/main/java/com/openframe/data/document/rmm/osupdate/OsUpdateIncidentSeverity.java) in the OpenFrame OSS Library.

```java
package com.openframe.data.document.rmm.osupdate;

public enum OsUpdateIncidentSeverity {
    LOW,
    MEDIUM,
    HIGH,
    CRITICAL
}
```

## Component Interaction

The vocabulary is shared by distinct functional areas rather than forming a runtime service of its own. The following interaction model shows the boundary between value definition and behavior:

```mermaid
sequenceDiagram
    participant Client as Client Lifecycle
    participant Type as Installation Type
    participant Rmm as RMM OS Update Flow
    participant Severity as OS Update Severity
    participant Store as Document Persistence
    Client->>Type: Read or assign installation mode
    Type-->>Client: STANDARD, GUI_APP, or SERVICE
    Client->>Store: Store client configuration state
    Rmm->>Severity: Classify update incident
    Severity-->>Rmm: LOW, MEDIUM, HIGH, or CRITICAL
    Rmm->>Store: Store or publish incident state
```

## Data And Contract Considerations

### Stable Identifiers

Enum names are the contract values. Consumers should persist and exchange the exact uppercase identifiers shown in the source definitions. Renaming a value can make existing documents unreadable or cause incompatible API and event payloads.

### Unknown Values

The current Java definitions do not include an `UNKNOWN` or fallback member. Readers and serializers should therefore handle malformed, missing, or future values according to the contract of the consuming component rather than silently mapping them to a valid value.

### Ordering

Neither enum declares an explicit numeric priority. In particular, the declaration order of `OsUpdateIncidentSeverity` should not automatically be interpreted as a business ranking unless a consumer explicitly documents that convention.

### Serialization Boundary

The source files define Java enum constants only; they do not configure JSON, MongoDB, GraphQL, or message serialization. The effective wire or storage representation is determined by the consuming mapper and document or transport contract. Any change to serialization behavior should be reviewed together with existing stored data and published messages.

## Dependency And Ownership Model

```mermaid
flowchart TD
    App["Tenant Applications"] --> TenantModules["Tenant Services And Repositories"]
    TenantModules --> MongoCommon["openframe-data-mongo-common 7.0.11"]
    MongoCommon --> ClientVocabulary["InstallationType"]
    MongoCommon --> RmmVocabulary["OsUpdateIncidentSeverity"]
    ClientVocabulary --> ClientContract["Client Configuration Contract"]
    RmmVocabulary --> RmmContract["RMM OS Update Contract"]
```

The owning source is the OpenFrame OSS Library. This tenant consumes the compiled library artifact and does not own the enum declarations. Changes should therefore be coordinated at the library version boundary before updating tenant dependencies.

## Usage Guidance

- Use `InstallationType` wherever code needs to distinguish standard, graphical-application, and service-based client installation.
- Use `OsUpdateIncidentSeverity` wherever an OS update incident needs a shared severity label.
- Pass the enums through domain and persistence boundaries instead of duplicating string constants.
- Do not add behavior, platform detection, or escalation logic to these enums without evidence that the shared vocabulary should own that responsibility.
- Preserve existing identifiers when extending the vocabulary; additions can affect serializers, persisted documents, API clients, and downstream event consumers.
- When changing an enum, inspect client configuration, OS update, repository, API, event, and test consumers before releasing a new library version.

## Operational Implications

The module is small but high leverage because it is imported by code that spans multiple execution paths:

1. A client configuration or lifecycle workflow determines an installation mode.
2. The selected mode is stored or used to choose client management behavior.
3. An OS update workflow records an incident and assigns a severity.
4. RMM services, persistence adapters, reporting, and notifications consume the shared value.
5. The tenant packages those behaviors into its application services and deployment artifacts.

A vocabulary change can therefore be source-compatible for one consumer while still being data-incompatible for another. Treat enum additions and renames as domain-contract changes, not as local implementation details.

## Testing Considerations

Tests for consumers should verify at least the following:

- Every supported `InstallationType` selects the intended client lifecycle behavior.
- Every supported `OsUpdateIncidentSeverity` is accepted by the relevant OS update workflow.
- Persistence and transport mappings preserve the exact enum identifier.
- Existing documents and messages remain readable after library upgrades.
- Invalid or missing values follow the consuming component's documented error policy.
- Any severity ordering or escalation rule is tested explicitly rather than inferred from declaration order.

## Related Module Context

[OpenFrame Data Mongo Common](openframe-data-mongo-common.md) is the verified parent module documentation available in this documentation set. The broader tenant also contains client, API, RMM, repository, and test modules, but this page intentionally documents only the two shared vocabulary types shown in the supplied core components.
