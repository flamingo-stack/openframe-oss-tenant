# Remoteaccess Dto

## Overview

The Remoteaccess Dto module defines the test-service data-transfer objects used to represent remote-access audit data and the technicians associated with those records. It belongs to the OpenFrame OSS Library test-service core artifact and is consumed by this repository through the `com.openframe.oss:openframe-test-service-core` dependency, pinned at version `7.0.11`.

The module is intentionally small and serialization-focused. It does not open remote-access sessions, enforce authorization, call APIs, or persist data. Instead, it supplies stable Java bean shapes that test flows can use when mapping GraphQL or API responses into typed objects.

The source files are maintained in the OpenFrame OSS Library:

- [`RemoteAccessRequestEdge.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/remoteaccess/RemoteAccessRequestEdge.java)
- [`RemoteAccessTechnician.java`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/data/dto/remoteaccess/RemoteAccessTechnician.java)

## Purpose and Scope

Remoteaccess Dto provides two complementary representations:

1. `RemoteAccessRequestEdge` models one item in a cursor-based connection. It contains the audit node and the cursor used for pagination.
2. `RemoteAccessTechnician` models the compact technician identity embedded in a remote-access session or audit row.

Together, these types support test code that needs to inspect remote-access request history while keeping pagination metadata and nested technician identity explicit.

## Architecture Overview

Remoteaccess Dto sits at the boundary between remote-access test operations and serialized response data. The test-service layer obtains a response, Jackson materializes the response into DTO instances, and test assertions inspect the resulting node and technician values.

```mermaid
flowchart LR
    TestFlow["Remote-access test flow"] --> Response["Serialized remote-access response"]
    Response --> Jackson["Jackson deserialization"]
    Jackson --> Edge["RemoteAccessRequestEdge"]
    Edge --> Audit["RemoteAccessRequestAudit"]
    Audit --> Technician["RemoteAccessTechnician"]
    Edge --> Cursor["Pagination cursor"]
```

`RemoteAccessRequestAudit` is referenced by `RemoteAccessRequestEdge`, but its definition is not part of the supplied core components. This document therefore describes it only as the audit node carried by the edge and does not infer its fields.

## Components

### RemoteAccessRequestEdge

`RemoteAccessRequestEdge` represents an individual edge in a cursor-paginated remote-access request connection.

| Field | Type | Role |
|---|---|---|
| `node` | `RemoteAccessRequestAudit` | The remote-access audit record represented by this edge. |
| `cursor` | `String` | The opaque pagination position associated with the edge. |

The class uses Lombok annotations to provide the standard DTO lifecycle:

- `@Data` generates accessors, `equals`, `hashCode`, and `toString`.
- `@Builder` supports readable fixture and test-object construction.
- `@NoArgsConstructor` supports Jackson and other bean-oriented deserializers.
- `@AllArgsConstructor` supports direct construction in tests.
- `@JsonIgnoreProperties(ignoreUnknown = true)` allows the response to contain fields that this DTO does not model.

The class does not validate the cursor or transform the audit node. It preserves the response structure so callers can apply pagination and assertions at a higher level.

### RemoteAccessTechnician

`RemoteAccessTechnician` is a compact technician identity object embedded in a remote-access session or audit row.

| Field | Type | Role |
|---|---|---|
| `id` | `String` | Technician identifier. |
| `name` | `String` | Technician display name. |

Like `RemoteAccessRequestEdge`, the class is a Jackson-friendly Lombok DTO. Unknown response properties are ignored, which keeps the test model tolerant of server-side fields added outside the two-field technician projection.

The source comment identifies this object as a technician copy embedded in a session or audit row. It should therefore be treated as a snapshot or nested representation, not as the authoritative technician entity.

## Data Flow

A typical remote-access test data flow uses the types as follows:

```mermaid
flowchart TD
    Start["Remote-access request history returned"] --> Deserialize["Deserialize connection edges"]
    Deserialize --> Edge["Create RemoteAccessRequestEdge"]
    Edge --> ReadNode["Read audit node"]
    ReadNode --> ReadTechnician["Read embedded RemoteAccessTechnician"]
    Edge --> ReadCursor["Read cursor"]
    ReadCursor --> NextPage["Use cursor for the next page"]
    ReadTechnician --> Assertions["Assert technician identity or audit details"]
    ReadNode --> Assertions
```

The DTO layer does not decide whether a next page exists. It only carries the cursor supplied by the response. Pagination control remains the responsibility of the test flow or service code that consumes the edge.

## Serialization and Compatibility

Both DTOs are designed for tolerant response handling:

- A no-argument constructor permits reflective construction during deserialization.
- Bean accessors generated by Lombok expose the fields to Jackson.
- `@JsonIgnoreProperties(ignoreUnknown = true)` prevents additional response fields from breaking deserialization.
- Nullable Java fields are not rejected by annotations in the supplied source. Required-field validation, if any, must occur in the consuming test or service layer.

The model uses `String` for identifiers and cursors. This preserves the serialized representation and avoids imposing formatting or numeric assumptions on IDs and opaque pagination tokens.

## Construction Patterns

The generated builder is appropriate for test fixtures and focused assertions:

```java
RemoteAccessTechnician technician = RemoteAccessTechnician.builder()
    .id("technician-id")
    .name("Technician")
    .build();
```

`RemoteAccessRequestEdge` can similarly be assembled with an audit node and cursor when a test needs a local fixture. The concrete fields of `RemoteAccessRequestAudit` are outside the supplied component set and should be obtained from its defining source before constructing a detailed audit fixture.

## Relationships and Boundaries

Remoteaccess Dto has a narrow relationship graph:

- `RemoteAccessRequestEdge` owns the connection-edge shape.
- `RemoteAccessRequestEdge.node` refers to `RemoteAccessRequestAudit`, which supplies the audit payload.
- `RemoteAccessTechnician` supplies nested technician identity for a session or audit row.
- The surrounding test-service code is responsible for fetching responses, controlling pagination, and asserting behavior.

No direct dependency on the tenant repository's application services is shown in the supplied component definitions. The types arrive through the OpenFrame OSS Library test-service core artifact at runtime.

## Error Handling and Unknown Fields

Remoteaccess Dto does not throw domain-specific errors and does not perform validation. Its main compatibility behavior is ignoring unknown JSON properties. This is useful for integration tests because the DTO can continue to deserialize when the server adds fields that are irrelevant to the test.

Consumers should still distinguish between:

- An absent `node`, which may indicate an incomplete or unexpected response.
- A null or empty `cursor`, whose meaning depends on the connection protocol.
- An absent technician identity, which may be valid for some audit records or may require an assertion failure in a specific test.

Those interpretations are intentionally left to the consuming test scenario because the supplied DTOs do not encode such policies.

## Testing Considerations

When using Remoteaccess Dto in tests:

1. Assert the audit node fields relevant to the scenario rather than relying on the DTO's generated `toString` output.
2. Treat cursors as opaque values and pass them back unchanged when testing pagination.
3. Verify technician `id` and `name` independently when both identity and display behavior matter.
4. Include unknown JSON properties in compatibility tests if the response contract is expected to evolve.
5. Avoid assuming that the embedded technician object is a full technician resource; the supplied model contains only an identifier and display name.

## Module Summary

Remoteaccess Dto is a lightweight contract layer for remote-access test data. `RemoteAccessRequestEdge` preserves the connection structure and pagination cursor, while `RemoteAccessTechnician` preserves the nested technician identity used by remote-access sessions or audit records. Lombok supplies the ordinary DTO mechanics, and Jackson configuration makes deserialization resilient to additional response fields. The module contains no operational remote-access behavior; its value is the stable, typed representation it gives to higher-level test flows.
