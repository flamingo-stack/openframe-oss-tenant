# Datafetcher

The Datafetcher module provides the GraphQL read path for client feature flags. It is implemented by the upstream `openframe-client-core` library and runs in this repository's `openframe-client` service. The module obtains the current feature-flag configuration from `OpenFrameClientConfigurationService`, converts each stored flag into the client-facing `ClientFeatureFlagResponse` contract, and returns the resulting list through the DGS `clientFeatureFlags` query.

## Purpose and Scope

Datafetcher has one focused responsibility:

- Expose client feature flags through a GraphQL query.
- Read the authoritative flag map from `OpenFrameClientConfigurationService`.
- Preserve each flag's name while projecting its enabled state and minimum client version.
- Return an empty list when the configuration service returns an empty map.

The module does not persist flags, evaluate client-version eligibility, mutate configuration, or publish events. Version gating information is passed through as `minVersion`; consumers decide how to apply that value.

## Module Context

Datafetcher belongs to the Java `openframe-client-core` portion of the OpenFrame OSS Library. In this deployment, that library is consumed by the `openframe-client` service. The implementation is supplied by the pinned `com.openframe.oss:openframe-client-core` dependency at version `7.0.11`.

The implementation source is maintained in the upstream library:

- [ClientFeatureFlagsDataFetcher.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/datafetcher/ClientFeatureFlagsDataFetcher.java)

## Architecture Overview

The Datafetcher module is a thin adapter between the GraphQL transport layer and the client-configuration service. DGS discovers the component and binds the annotated method to the `clientFeatureFlags` query. The service owns retrieval, while the datafetcher owns response projection.

```mermaid
flowchart LR
    Client["GraphQL Client"] -->|"clientFeatureFlags query"| Dgs["Netflix DGS Runtime"]
    Dgs --> Fetcher["ClientFeatureFlagsDataFetcher"]
    Fetcher --> Config["OpenFrameClientConfigurationService"]
    Config --> Flags["Map of ClientFeatureFlag"]
    Fetcher --> Response["List of ClientFeatureFlagResponse"]
    Response --> Dgs
    Dgs --> Client
```

### Component Responsibilities

| Component | Responsibility | Relationship to Datafetcher |
|---|---|---|
| `ClientFeatureFlagsDataFetcher` | Handles the GraphQL query and maps domain flags to response objects | Core component of this module |
| `OpenFrameClientConfigurationService` | Supplies the current feature-flag map | Injected dependency and source of flag data |
| `ClientFeatureFlag` | Represents a stored flag's enabled state and minimum version | Input model read from the configuration map |
| `ClientFeatureFlagResponse` | Represents the client-facing query result | Output model produced by the datafetcher |
| Netflix DGS | Discovers `@DgsComponent` and exposes `@DgsQuery` methods | GraphQL runtime around the datafetcher |

## Core Component

### `ClientFeatureFlagsDataFetcher`

`ClientFeatureFlagsDataFetcher` is a constructor-injected DGS component. Lombok's `@RequiredArgsConstructor` generates the constructor for its final `OpenFrameClientConfigurationService` dependency.

The public query method is:

```java
@DgsQuery
public List<ClientFeatureFlagResponse> clientFeatureFlags()
```

Its behavior is deliberately deterministic with respect to the map supplied by the configuration service:

1. Call `openFrameClientConfigurationService.getFeatureFlags()`.
2. Iterate over the returned map entries.
3. Use the map key as the response flag name.
4. Read `isEnabled()` and `getMinVersion()` from the `ClientFeatureFlag` value.
5. Construct one `ClientFeatureFlagResponse` for each entry.
6. Return the collected responses as a list.

The private mapping helper is:

```java
private ClientFeatureFlagResponse toResponse(String name, ClientFeatureFlag flag)
```

It copies three values without additional transformation:

| Response field | Source value | Transformation |
|---|---|---|
| `name` | Map entry key | None |
| `enabled` | `ClientFeatureFlag.isEnabled()` | None |
| `minVersion` | `ClientFeatureFlag.getMinVersion()` | None |

## Query Processing Flow

```mermaid
sequenceDiagram
    participant Consumer as GraphQL Client
    participant Dgs as DGS Runtime
    participant Fetcher as ClientFeatureFlagsDataFetcher
    participant Service as OpenFrameClientConfigurationService
    participant Flag as ClientFeatureFlag

    Consumer->>Dgs: Execute clientFeatureFlags
    Dgs->>Fetcher: Invoke clientFeatureFlags()
    Fetcher->>Service: getFeatureFlags()
    Service-->>Fetcher: Map of flag names and values
    loop For each map entry
        Fetcher->>Flag: Read enabled and minVersion
        Fetcher->>Fetcher: Create ClientFeatureFlagResponse
    end
    Fetcher-->>Dgs: List of responses
    Dgs-->>Consumer: GraphQL result
```

## Data Mapping

The source representation is a map, so the map key is part of the data contract even though it is not stored on the `ClientFeatureFlag` value itself. The datafetcher combines the key and value into a response object.

```text
Input map entry:
  key   = feature name
  value = ClientFeatureFlag(enabled, minVersion)

Output item:
  ClientFeatureFlagResponse(name, enabled, minVersion)
```

The implementation uses Java Stream mapping and collects the results with `toList()`. No filtering, sorting, deduplication, defaulting, or feature evaluation is performed in this layer.

## Runtime Behavior

### Successful Reads

When the configuration service returns a populated map, the query returns one response item per map entry. The response preserves the flag's configured enabled state and minimum version.

### Empty Configuration

When the configuration service returns an empty map, the stream produces an empty list. This is a valid result and does not create a synthetic feature flag.

### Ordering

The datafetcher does not define an ordering policy. The output order follows the iteration order of the map returned by `getFeatureFlags()`. Callers should not rely on alphabetical ordering unless the service supplies an ordered map and that behavior is explicitly part of the service contract.

### Null Handling

The implementation does not add explicit null checks. Its behavior for a null map or a null map value is therefore determined by the configuration service's contract and the Java runtime. Configuration providers should return a usable map and valid `ClientFeatureFlag` values.

### Errors

No exception translation or fallback is implemented in the datafetcher. Exceptions raised while retrieving the map or reading a flag propagate to the surrounding GraphQL runtime, which is responsible for representing them according to the application's GraphQL error handling configuration.

## Integration Boundaries

Datafetcher sits at the intersection of three contracts:

1. **GraphQL contract** — the DGS `@DgsQuery` annotation exposes the `clientFeatureFlags` field.
2. **Configuration contract** — `OpenFrameClientConfigurationService.getFeatureFlags()` supplies a map keyed by feature name.
3. **Response contract** — `ClientFeatureFlagResponse` is the serialized representation returned to clients.

This separation keeps configuration retrieval out of the transport adapter and keeps GraphQL concerns out of the configuration service.

## Dependency Direction

```mermaid
flowchart TD
    Runtime["DGS GraphQL Runtime"] --> Fetcher["ClientFeatureFlagsDataFetcher"]
    Fetcher --> Service["OpenFrameClientConfigurationService"]
    Service --> Domain["ClientFeatureFlag"]
    Fetcher --> Contract["ClientFeatureFlagResponse"]
```

The datafetcher depends on the service abstraction and domain model for input, while it creates the DTO used for output. It has no direct persistence dependency in the shown implementation.

## Operational Considerations

- **Configuration freshness:** The query reflects whatever data `getFeatureFlags()` returns at request time; caching and refresh behavior belong to the configuration service.
- **Payload size:** Every configured map entry becomes a response item. A large flag map directly increases the GraphQL response size.
- **Version semantics:** `minVersion` is transported but not interpreted here. Version comparison and client behavior belong to the consumer or another application layer.
- **Observability:** The datafetcher contains no logging or metrics code. Any request, error, or service-level telemetry must be provided by the GraphQL runtime, service implementation, or shared infrastructure.
- **Security:** The implementation performs no authorization check itself. Access control must be established by the surrounding client service and GraphQL security configuration.

## Testing Guidance

Tests for this module should verify the observable mapping contract rather than implementation details:

1. A populated map produces one response per entry.
2. The map key is copied to the response `name` field.
3. Both enabled and minimum-version values are copied unchanged.
4. An empty map produces an empty list.
5. The configuration service is invoked once per query execution.
6. Service failures are not silently converted into an apparently successful empty response.

A focused unit test can mock `OpenFrameClientConfigurationService`, invoke `clientFeatureFlags()`, and assert the returned response values. An integration test can execute the GraphQL field through the DGS test runtime and verify the externally visible query contract.

## Change Considerations

Changes to the flag response shape affect GraphQL clients and should be coordinated with `ClientFeatureFlagResponse` and the GraphQL schema generation process. Changes to retrieval, persistence, refresh, or validation should be made in `OpenFrameClientConfigurationService` or its providers rather than adding policy to this adapter.

When adding fields, preserve the existing name, enabled state, and minimum-version mappings unless a deliberate contract migration is planned. When changing the map key semantics, update both the configuration contract and this mapping boundary together.

## Summary

Datafetcher is a small, request-time GraphQL adapter that exposes client feature flags. Its key design characteristic is separation of concerns: the configuration service supplies the map, the datafetcher projects entries into response DTOs, and DGS handles GraphQL transport. Because it performs no filtering or policy evaluation, the module remains predictable and easy to test while leaving configuration lifecycle and client-version decisions to their respective owners.
