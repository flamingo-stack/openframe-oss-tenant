# Dto

The Dto module contains the small request and message objects used by the OpenFrame Client Java service. It defines the data contracts for client creation requests and machine metrics messages, while leaving transport, validation, persistence, and business orchestration to the surrounding client-core components.

The module is provided by the `com.openframe.oss:openframe-client-core` library from OpenFrame OSS Library. This repository runs that library through the OpenFrame Client service.

## Purpose And Scope

Dto provides two focused contracts:

- `CreateClientRequest` represents the client-creation parameters accepted by the client-facing service.
- `MetricsMessage` represents a machine metrics event containing identity, resource measurements, and event time.

The classes are Lombok `@Data` objects. Lombok supplies the usual accessors and object methods at build time, so the DTOs remain mutable JavaBeans suitable for framework binding and message serialization.

## Architecture Overview

Dto is a leaf data-contract module. Higher-level controllers, listeners, publishers, and services can create or consume these objects, but the DTOs do not call other application components.

```mermaid
flowchart LR
    ClientService["OpenFrame Client Service"] --> ClientRequest["CreateClientRequest"]
    ClientService --> MetricsMessage["MetricsMessage"]
    ClientRequest --> ClientContract["Client Creation Contract"]
    MetricsMessage --> MetricsContract["Machine Metrics Contract"]
    ClientContract --> Transport["HTTP or Framework Binding"]
    MetricsContract --> Messaging["Metrics Event Transport"]
```

## Component Inventory

| Component | Package | Responsibility |
| --- | --- | --- |
| `CreateClientRequest` | `com.openframe.client.dto.client` | Carries grant types and scopes when a client is created. |
| `MetricsMessage` | `com.openframe.client.dto.metrics` | Carries a machine identifier, CPU and memory measurements, and an `Instant` timestamp. |

## Create Client Request

`CreateClientRequest` is the client-management request DTO. It contains two string arrays:

- `grantTypes`: the OAuth or authorization grant types assigned to the client.
- `scopes`: the permissions or scopes assigned to the client.

The class does not impose validation, defaults, normalization, or authorization policy. Those concerns belong to the consuming controller or service layer. Because the fields are arrays, callers can preserve an ordered collection of values and serializers can bind repeated JSON values directly.

### Data Shape

```json
{
  "grantTypes": ["client_credentials"],
  "scopes": ["metrics:write"]
}
```

The example illustrates the field names and value types represented by the class. The DTO itself does not guarantee that a particular grant type or scope is supported.

### Source

[`CreateClientRequest.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/dto/client/CreateClientRequest.java)

## Metrics Message

`MetricsMessage` is the machine-observation message DTO. It contains:

- `machineId`: identifies the machine that produced the observation.
- `cpu`: a numeric CPU measurement represented as a Java `double`.
- `memory`: a numeric memory measurement represented as a Java `double`.
- `timestamp`: the observation time represented as `java.time.Instant`.

The class models a single observation rather than an aggregation window. The unit and interpretation of `cpu` and `memory` are defined by the producing and consuming metrics pipeline; this DTO only carries the numeric values. Using `Instant` keeps the timestamp timezone-independent and makes it suitable for serialized event payloads.

### Data Shape

```json
{
  "machineId": "machine-123",
  "cpu": 42.5,
  "memory": 68.25,
  "timestamp": "2026-01-15T12:30:00Z"
}
```

The timestamp example uses the standard ISO-8601 representation commonly used when an `Instant` is serialized. The DTO does not itself enforce a timestamp freshness window or measurement range.

### Source

[`MetricsMessage.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/dto/metrics/MetricsMessage.java)

## Data Flow

The two DTOs serve different integration paths. Client creation carries configuration into a request-handling path, while metrics carry a time-stamped observation into an event or telemetry path.

```mermaid
sequenceDiagram
    participant Caller as "Client or Service Caller"
    participant API as "Client API"
    participant Request as "CreateClientRequest"
    participant Metrics as "MetricsMessage"
    participant Pipeline as "Client Processing Pipeline"

    Caller->>API: Submit client creation data
    API->>Request: Bind grant types and scopes
    Request-->>Pipeline: Provide client configuration
    Pipeline-->>API: Return creation outcome
    Caller->>Metrics: Produce machine observation
    Metrics->>Pipeline: Publish machine ID, measurements, and timestamp
    Pipeline-->>Metrics: Consume or route metrics event
```

## Serialization And Binding

Both classes are plain Java objects with private fields and Lombok-generated accessors. This structure supports common Spring and Jackson-style binding patterns used by the surrounding OpenFrame Client service:

- JSON property names correspond to the Java field names by default.
- Array fields bind to JSON arrays of strings.
- Primitive `double` fields are always represented as numeric values when serialized.
- `Instant` requires the application serialization configuration to use a compatible time representation, typically an ISO-8601 string.
- Nullability, unknown-property handling, and validation behavior are controlled by the consuming application configuration rather than by these classes.

## Design Considerations

### Validation Boundary

The DTOs intentionally contain no validation annotations or domain logic. Consumers should validate required values, permitted grant types, scope combinations, machine identity, measurement ranges, and timestamp requirements before applying the data.

### Mutability

The Lombok `@Data` annotation generates setters, making both DTOs mutable after construction. This is convenient for framework deserialization but means a message should be treated as mutable until it has crossed the relevant validation or publication boundary.

### Numeric Semantics

`cpu` and `memory` use primitive `double` values. They cannot represent `null`; an absent measurement is therefore not distinguishable from a default numeric value at the Java field level. Producers and consumers should agree on whether zero is a valid measurement and how invalid or unavailable readings are represented.

### Timestamp Semantics

`timestamp` identifies when the measurement was created or reported, depending on the producer contract. Consumers should document that interpretation and avoid silently treating it as server receipt time.

## Dependency Context

The Dto module is part of the pinned OpenFrame OSS Library dependency consumed by this repository:

- Artifact: `com.openframe.oss:openframe-client-core`
- Version: `7.0.11`
- Source repository: [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib)

The module itself has no visible application-service dependency. Its role is to provide stable, serializable shapes that other client-core components can use at API or messaging boundaries.

## Maintenance Guidance

When changing either DTO, review all producers, consumers, serializers, and external contracts together. In particular:

1. Preserve existing property names unless a coordinated contract migration is planned.
2. Treat changes to array element types, numeric semantics, or timestamp representation as compatibility-sensitive.
3. Add validation at the service boundary when a field becomes required or constrained.
4. Update message consumers and sample payloads when adding or renaming fields.
5. Keep DTOs free of business behavior so transport and domain concerns remain separated.
