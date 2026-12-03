# Dto

The Dto module defines the small set of data-transfer objects used by the OpenFrame client service for client provisioning and metrics publication. It belongs to the `openframe-client-core` library supplied by OpenFrame OSS Library and is executed by this repository's `openframe-client` service.

The module contains two Lombok-backed Java DTOs:

- `CreateClientRequest`, which carries OAuth client grant types and scopes during client creation.
- `MetricsMessage`, which carries machine telemetry and its observation time for metrics processing.

## Module Purpose

Dto provides stable, serialization-friendly message shapes at service boundaries. The classes deliberately contain fields and accessors rather than business logic, allowing controllers, publishers, and downstream consumers to exchange typed data without coupling those components to transport-specific implementations.

The module is consumed at runtime through the pinned `com.openframe.oss:openframe-client-core` dependency from OpenFrame OSS Library, version `7.0.11`.

## Architecture Overview

Dto is a boundary model layer. Client provisioning data enters through the client-facing service path, while telemetry data is produced from machine observations and passed to metrics or messaging infrastructure.

```mermaid
flowchart LR
    Provisioning["Client Provisioning Flow"] --> CreateRequest["CreateClientRequest"]
    CreateRequest --> ClientService["OpenFrame Client Service"]
    Machine["Machine Telemetry"] --> MetricsMessage["MetricsMessage"]
    MetricsMessage --> MetricsPipeline["Metrics or Message Pipeline"]
    ClientService --> ClientCore["openframe-client-core"]
    MetricsPipeline --> ClientCore
```

The DTOs are independent of one another:

- `CreateClientRequest` models an authorization-client creation request.
- `MetricsMessage` models a machine metrics event.

## Components

### CreateClientRequest

`CreateClientRequest` is defined in the `com.openframe.client.dto.client` package. It represents the request payload used when creating a client registration.

#### Fields

| Field | Type | Meaning |
| --- | --- | --- |
| `grantTypes` | `String[]` | OAuth grant types permitted for the client. |
| `scopes` | `String[]` | OAuth scopes requested or assigned to the client. |

The class uses Lombok's `@Data` annotation. At compile time, this provides the standard accessor, mutator, equality, hash-code, and string-representation methods expected of a mutable request DTO.

Source: [CreateClientRequest.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/dto/client/CreateClientRequest.java)

### MetricsMessage

`MetricsMessage` is defined in the `com.openframe.client.dto.metrics` package. It represents a point-in-time machine telemetry message.

#### Fields

| Field | Type | Meaning |
| --- | --- | --- |
| `machineId` | `String` | Identifier of the machine that produced the observation. |
| `cpu` | `double` | CPU utilization value carried by the message. |
| `memory` | `double` | Memory utilization value carried by the message. |
| `timestamp` | `Instant` | Time at which the metrics observation was recorded. |

The `timestamp` field uses Java's `Instant`, providing an absolute time value suitable for transport across services and for ordering or aggregation in metrics processing. The class also uses Lombok's `@Data` annotation for generated accessors and value-style utility methods.

Source: [MetricsMessage.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/dto/metrics/MetricsMessage.java)

## Data Flows

### Client Creation Flow

A caller supplies permitted grant types and scopes. The client service can then use the typed request to perform client registration without exposing the internal representation of the service operation.

```mermaid
sequenceDiagram
    participant Caller
    participant Service as "OpenFrame Client Service"
    participant Request as "CreateClientRequest"
    participant Authorization as "Authorization Boundary"

    Caller->>Service: Submit grant types and scopes
    Service->>Request: Bind request fields
    Service->>Authorization: Create client from request data
    Authorization-->>Service: Return client registration result
    Service-->>Caller: Return service response
```

### Metrics Flow

MetricsMessage transports machine identity, utilization values, and an absolute timestamp as one message. The DTO does not calculate, validate, persist, or publish metrics; those responsibilities remain with the surrounding service and messaging components.

```mermaid
sequenceDiagram
    participant Agent as "Machine or Agent"
    participant Service as "OpenFrame Client Service"
    participant Message as "MetricsMessage"
    participant Pipeline as "Metrics Pipeline"

    Agent->>Service: Report CPU and memory values
    Service->>Message: Bind machine ID, values, and timestamp
    Service->>Pipeline: Publish metrics message
    Pipeline-->>Service: Accept or process message
```

## Design Characteristics

### Serialization-Oriented Models

Both classes are plain mutable Java objects with private fields and generated accessors. This makes them suitable for framework-driven request binding and message serialization.

### Separation of Concerns

The DTOs contain no service orchestration, persistence operations, validation rules, or transport code. Their responsibility is limited to representing data at a boundary.

### Temporal Consistency

`MetricsMessage` uses `Instant` rather than a local date or time. Consumers can therefore interpret the timestamp consistently regardless of the host machine's time zone.

### Array-Based Authorization Values

`CreateClientRequest` uses `String[]` for grant types and scopes. Callers and serializers should preserve the array contents as the request's authorization configuration and should not assume that the DTO itself deduplicates, sorts, or validates entries.

## Integration Boundaries

The module participates in two distinct service concerns:

| Concern | DTO | Boundary role |
| --- | --- | --- |
| Client registration | `CreateClientRequest` | Carries authorization-client capabilities into the client service. |
| Machine monitoring | `MetricsMessage` | Carries machine utilization observations toward metrics processing. |

The DTO module is part of the OpenFrame OSS Library artifact used by this repository. The repository's published service artifacts and deployment manifests provide the surrounding runtime, while these classes provide the Java data contracts needed by the client-core implementation.

## Operational Considerations

- Keep grant types and scopes aligned with the authorization behavior expected by the client-registration flow.
- Treat `machineId` as the correlation key for metrics belonging to a device.
- Produce `timestamp` values using an absolute clock and preserve them during serialization.
- Do not infer CPU or memory units from the DTO alone; the fields are numeric values, while unit conventions belong to the surrounding metrics contract.
- Do not place business rules in these classes. Add validation or transformation in the owning service boundary so the DTO remains reusable for binding and transport.

## Summary

Dto is a compact contract layer within `openframe-client-core`. `CreateClientRequest` supports authorization-client creation, and `MetricsMessage` supports time-stamped machine telemetry. Together they give the OpenFrame client service typed, framework-friendly representations for two independent integration paths while leaving processing responsibilities to the surrounding application components.
