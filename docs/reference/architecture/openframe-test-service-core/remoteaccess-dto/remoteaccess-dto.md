# Remoteaccess Dto

## Overview

The Remoteaccess Dto module contains the Java data-transfer objects used by the OpenFrame test service to represent remote-access data returned by API operations. It is part of the `com.openframe.oss:openframe-test-service-core` artifact from the OpenFrame OSS Library and is consumed by this repository through the OpenFrame test service.

The module currently defines two transport-oriented models:

- `RemoteAccessRequestEdge`, which represents one cursor-based connection edge.
- `RemoteAccessTechnician`, which represents the technician snapshot embedded in a remote-access session or audit record.

These classes are intentionally lightweight. They provide JSON-compatible state and object construction helpers rather than business logic, persistence behavior, or remote-access session orchestration.

## Module Location and Ownership

The implementation is supplied by the OpenFrame OSS Library rather than defined locally in OpenFrame OSS Tenant. The source files are:

- [`RemoteAccessRequestEdge.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/remoteaccess/RemoteAccessRequestEdge.java)
- [`RemoteAccessTechnician.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/remoteaccess/RemoteAccessTechnician.java)

The dependency is pinned by the repository ecosystem metadata to version `7.0.11` for the OpenFrame OSS Library family. The source links above identify the reviewed library revision for these DTO definitions.

## Architecture Overview

Remoteaccess Dto sits at the boundary between API-shaped remote-access data and test-service code. A serialized response can contain a connection edge, a remote-access audit node, and an embedded technician snapshot. Jackson maps the response into these DTOs, while Lombok supplies the standard Java object methods and builders used by tests and helper code.

```mermaid
flowchart LR
    ApiResponse["Remote-access API response"] --> Jackson["Jackson deserialization"]
    Jackson --> Edge["RemoteAccessRequestEdge"]
    Edge --> Audit["RemoteAccessRequestAudit node"]
    Audit --> Technician["RemoteAccessTechnician snapshot"]
    Edge --> Cursor["Pagination cursor"]
    Edge --> TestFlow["OpenFrame test-service flow"]
```

The `RemoteAccessRequestAudit` type is referenced by `RemoteAccessRequestEdge` but is not one of the core components supplied for this module. Its fields and lifecycle are therefore outside the documented scope of Remoteaccess Dto.

## Core Components

### RemoteAccessRequestEdge

`RemoteAccessRequestEdge` models one item in a cursor-based remote-access request connection. It has two fields:

| Field | Type | Responsibility |
| --- | --- | --- |
| `node` | `RemoteAccessRequestAudit` | Holds the remote-access request or audit payload associated with the edge. |
| `cursor` | `String` | Holds the pagination cursor associated with the edge. |

The class uses Lombok `@Data`, `@Builder`, `@NoArgsConstructor`, and `@AllArgsConstructor`. As a result, it supports bean-style accessors, value-oriented utility methods, no-argument construction, all-argument construction, and fluent builder creation. Jackson `@JsonIgnoreProperties(ignoreUnknown = true)` allows the test service to deserialize responses that contain fields not represented by the current DTO.

### RemoteAccessTechnician

`RemoteAccessTechnician` is a compact technician snapshot intended to be embedded in a remote-access session or audit row. It has two fields:

| Field | Type | Responsibility |
| --- | --- | --- |
| `id` | `String` | Identifies the technician. |
| `name` | `String` | Provides the technician display name. |

The class uses the same Lombok and Jackson annotations as `RemoteAccessRequestEdge`. The model is therefore suitable for both deserialization of API payloads and construction of expected values in automated tests. The source comment explicitly describes it as the technician copy embedded in a session or audit row, which indicates that it is a transport snapshot rather than a live technician entity.

## Data Flow

The typical data flow is deserialization first, followed by test assertions or higher-level test operations. No mutation, validation, pagination calculation, or API invocation is implemented by these classes.

```mermaid
flowchart TD
    Payload["Serialized remote-access payload"] --> EdgeDecode["Deserialize edge"]
    EdgeDecode --> NodeDecode["Deserialize audit node"]
    NodeDecode --> TechnicianDecode["Deserialize technician snapshot"]
    EdgeDecode --> CursorRead["Read cursor"]
    TechnicianDecode --> Assertions["Test assertions"]
    CursorRead --> Pagination["Connection pagination checks"]
```

## Serialization Behavior

Both DTOs are configured with `@JsonIgnoreProperties(ignoreUnknown = true)`. This has two important effects:

1. Known fields can be populated from JSON using their Java property names.
2. Additional response fields do not cause deserialization to fail.

The permissive behavior is useful for integration and end-to-end tests because API responses can evolve independently of the test DTO projection. It also means that these classes do not guarantee that every field returned by the remote-access API is represented locally.

## Construction and Equality

Lombok provides the common construction and comparison behavior needed by test code:

- `@Builder` supports readable fixture creation.
- `@NoArgsConstructor` supports Jackson and framework-style construction.
- `@AllArgsConstructor` supports direct complete-object construction.
- `@Data` generates getters, setters, `equals`, `hashCode`, and `toString`.

Because the classes are mutable data containers, callers should treat them as response models and avoid using them as long-lived domain state.

## Boundaries and Non-Responsibilities

Remoteaccess Dto does not:

- Start, stop, or monitor remote-access sessions.
- Enforce authorization or technician permissions.
- Resolve devices, organizations, or technicians.
- Perform pagination requests or interpret cursor semantics.
- Persist remote-access requests or audit records.
- Validate required fields beyond whatever validation occurs in the consuming test or service layer.

Those concerns belong to the API, service, test-flow, or persistence components that consume these models. The DTO layer only defines the shape of the data crossing those boundaries.

## Maintenance Considerations

When the remote-access API adds fields, the current classes will continue to deserialize successfully because unknown properties are ignored. A field should be added to one of these DTOs only when test behavior needs to inspect, construct, or assert that value.

When changing a field name or type, review both the serialized API contract and every test fixture that uses the Lombok-generated builder or accessors. In particular, changes to `cursor` can affect connection pagination assertions, while changes to `RemoteAccessTechnician` can affect equality-based assertions for embedded technician snapshots.

## Summary

Remoteaccess Dto is a small, permissive transport layer for remote-access test data. `RemoteAccessRequestEdge` supplies the connection-edge and cursor structure, while `RemoteAccessTechnician` supplies the embedded technician identity and display name. Both models are defined in the OpenFrame OSS Library test-service artifact and rely on Jackson for tolerant deserialization and Lombok for boilerplate reduction.
