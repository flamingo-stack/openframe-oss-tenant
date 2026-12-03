# Dto

The Dto module contains the small Java data-transfer objects used by the OpenFrame client service to exchange structured data across client-management and metrics flows. It is delivered by the `com.openframe.oss:openframe-client-core` library at version `7.0.11` and is run by this repository's `openframe/services/openframe-client` service.

The module currently defines two Lombok-backed mutable DTOs:

- `CreateClientRequest`, which carries client authorization grant types and scopes.
- `MetricsMessage`, which carries machine telemetry and its collection time.

The classes are intentionally lightweight. They contain fields only and rely on Lombok `@Data` to provide accessors, mutators, equality, hash-code, and string representation methods.

## Architecture Overview

Dto sits at the boundary between service logic and serialized messages or request payloads. Callers construct a DTO, populate its fields, and pass it to the relevant client or messaging component. Serialization and transport are provided by the surrounding OpenFrame client service rather than by the DTO classes themselves.

```mermaid
flowchart LR
    Caller["Client Service Caller"] -->|"creates or receives"| Dto["Dto Module"]
    Dto --> Request["CreateClientRequest"]
    Dto --> Metrics["MetricsMessage"]
    Request -->|"client request payload"| ClientFlow["Client Management Flow"]
    Metrics -->|"telemetry message"| MetricsFlow["Metrics Flow"]
    ClientFlow --> Transport["Service Transport and Serialization"]
    MetricsFlow --> Transport
```

### Runtime Context

The Dto module is part of the OpenFrame OSS Library dependency consumed by OpenFrame OSS Tenant. The tenant service publishes and runs the `openframe-client` application, while the DTO definitions are supplied by the library artifact. This separation keeps transport-facing shapes reusable across the service implementation and its integrations.

The repository's dependency facts identify the library dependency as:

- Artifact: `com.openframe.oss:openframe-client-core`
- Pinned version: `7.0.11`
- Source repository: [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib)
- Runtime service: `openframe/services/openframe-client`

## Components

### Create Client Request

`CreateClientRequest` is the request model for creating or configuring a client authorization record.

**Package:** `com.openframe.client.dto.client`

**Fields:**

| Field | Type | Meaning |
|---|---|---|
| `grantTypes` | `String[]` | Authorization grant types accepted by the client. |
| `scopes` | `String[]` | Authorization scopes requested or permitted for the client. |

Because both properties are arrays, the request can represent multiple grant types and scopes without imposing a fixed vocabulary in the DTO itself. Validation, defaulting, and authorization policy remain responsibilities of the consuming service layer.

The source definition is available in the [OpenFrame OSS Library `CreateClientRequest.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/dto/client/CreateClientRequest.java).

### Metrics Message

`MetricsMessage` is the telemetry model used to associate host resource measurements with a machine and a point in time.

**Package:** `com.openframe.client.dto.metrics`

**Fields:**

| Field | Type | Meaning |
|---|---|---|
| `machineId` | `String` | Identifier of the machine that produced the measurement. |
| `cpu` | `double` | CPU measurement reported for the machine. |
| `memory` | `double` | Memory measurement reported for the machine. |
| `timestamp` | `Instant` | Time at which the measurement was captured or reported. |

The DTO does not define units, normalization, ranges, or aggregation behavior for `cpu` and `memory`. Those conventions must be established by the producer and consumer of the metrics flow. `Instant` provides an absolute UTC-based point in time suitable for transport and correlation across services.

The source definition is available in the [OpenFrame OSS Library `MetricsMessage.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/dto/metrics/MetricsMessage.java).

## Data Flow

The two DTOs serve different boundaries. Client creation is request-oriented, while metrics are observation-oriented.

```mermaid
sequenceDiagram
    participant Caller as "Client Service Caller"
    participant Request as "CreateClientRequest"
    participant Client as "Client Management Flow"
    participant Agent as "Machine or Agent"
    participant Message as "MetricsMessage"
    participant Metrics as "Metrics Flow"

    Caller->>Request: Populate grant types and scopes
    Request->>Client: Submit client request payload
    Client-->>Caller: Return processing result
    Agent->>Message: Populate machine metrics and timestamp
    Message->>Metrics: Publish telemetry message
    Metrics-->>Caller: Expose or process telemetry outcome
```

## Serialization And Compatibility

The DTO classes contain no explicit serialization annotations or custom conversion logic. Their compatibility characteristics therefore come from the surrounding application configuration and serializer:

- Property names are derived from the Java field names.
- Array-valued properties represent ordered collections of strings.
- Numeric metrics use Java primitive `double`, so a value is always present at the object level and may use the serializer's representation for floating-point values.
- `timestamp` uses `java.time.Instant` and depends on the configured serialization format for date-time values.
- Lombok-generated methods make the DTOs convenient for binding frameworks, tests, and application code, but do not themselves define a wire format.

When changing either DTO, review the corresponding request or message consumers and any serializer configuration in the client service. Changes to field names, types, nullability expectations, or timestamp formatting can affect compatibility even though the DTO classes remain structurally simple.

## Design Responsibilities And Boundaries

The Dto module is deliberately limited to data shape:

- It defines transport-facing fields and their Java types.
- It does not validate grant types, scopes, machine identifiers, or metric ranges.
- It does not authenticate requests or authorize scopes.
- It does not publish messages or call external services.
- It does not calculate CPU or memory measurements.
- It does not persist client records or telemetry.

Those behaviors belong to the client service, its transport configuration, and the downstream components that consume these models.

## Maintenance Guidance

When extending the module:

1. Preserve the package-level distinction between client request models and metrics messages.
2. Prefer explicit, stable field names because they are likely to become serialized property names.
3. Document units and valid ranges for new metric fields at the producer or contract boundary.
4. Treat renaming or changing a field type as a compatibility change.
5. Verify both request binding and message serialization in the `openframe-client` runtime after modifying a DTO.

## Source And Ownership

The documented classes are maintained in the [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib), not in the tenant repository itself. OpenFrame OSS Tenant consumes them through the pinned `com.openframe.oss:openframe-client-core:7.0.11` dependency and runs them as part of the `openframe-client` service.
