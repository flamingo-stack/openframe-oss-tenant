# Feature Flags Datafetcher

The Feature Flags Datafetcher module exposes the client feature-flag configuration through a GraphQL query. It belongs to the OpenFrame client Java service and acts as the boundary between the client configuration service and the GraphQL response model consumed by OpenFrame clients.

The implementation is supplied by the `com.openframe.oss:openframe-client-core` library at runtime. The source file is available in [ClientFeatureFlagsDataFetcher.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/datafetcher/ClientFeatureFlagsDataFetcher.java).

## Purpose And Responsibilities

The Feature Flags Datafetcher has four responsibilities:

1. Register a GraphQL component with the Netflix DGS framework.
2. Handle the `clientFeatureFlags` GraphQL query.
3. Obtain the configured feature flags from `OpenFrameClientConfigurationService`.
4. Convert each internal `ClientFeatureFlag` value into a `ClientFeatureFlagResponse` containing its name, enabled state, and minimum client version.

It does not persist flags, evaluate rollout rules, compare client versions, or mutate configuration. Those concerns remain outside the datafetcher.

## Architecture Overview

The module is intentionally thin. GraphQL invokes the datafetcher, the datafetcher delegates retrieval to the client configuration service, and the returned map is transformed into response DTOs.

```mermaid
flowchart LR
    Client["OpenFrame Client"] -->|"GraphQL query: clientFeatureFlags"| Dgs["Netflix DGS Runtime"]
    Dgs -->|"Invokes @DgsQuery"| Fetcher["ClientFeatureFlagsDataFetcher"]
    Fetcher -->|"getFeatureFlags()"| Config["OpenFrameClientConfigurationService"]
    Config --> Flags["Map of ClientFeatureFlag values"]
    Fetcher --> Response["List of ClientFeatureFlagResponse values"]
    Response --> Dgs
    Dgs --> Client
```

The datafetcher is part of the `openframe-client` service deployed by this repository. Its implementation and response model come from the OpenFrame OSS Library, while the service configuration and GraphQL runtime provide the execution environment.

## Component Relationships

| Component | Role | Relationship To This Module |
|---|---|---|
| `ClientFeatureFlagsDataFetcher` | GraphQL query handler | Owns the public query method and response mapping |
| `OpenFrameClientConfigurationService` | Configuration access service | Supplies the feature-flag map through `getFeatureFlags()` |
| `ClientFeatureFlag` | Internal configuration value | Provides `enabled` and `minVersion` values |
| `ClientFeatureFlagResponse` | API response DTO | Carries the flag name and values returned to the client |
| Netflix DGS | GraphQL integration framework | Discovers the component and exposes the query |

## Query Processing Flow

The query takes no arguments. The datafetcher requests all available flags and converts the map entries into a list.

```mermaid
sequenceDiagram
    participant Client as OpenFrame Client
    participant DGS as Netflix DGS Runtime
    participant Fetcher as Feature Flags Datafetcher
    participant Config as Client Configuration Service

    Client->>DGS: Query clientFeatureFlags
    DGS->>Fetcher: Invoke clientFeatureFlags()
    Fetcher->>Config: getFeatureFlags()
    Config-->>Fetcher: Map of flag names and configuration values
    loop For each flag entry
        Fetcher->>Fetcher: Copy name, enabled, and minVersion
    end
    Fetcher-->>DGS: List of ClientFeatureFlagResponse values
    DGS-->>Client: GraphQL response
```

## Query Handler

`ClientFeatureFlagsDataFetcher` is annotated with `@DgsComponent`, allowing Netflix DGS to discover it as a GraphQL component. Its `clientFeatureFlags()` method is annotated with `@DgsQuery`, making the method available under the `clientFeatureFlags` query field.

The class uses constructor injection through Lombok's `@RequiredArgsConstructor`. The only dependency is `OpenFrameClientConfigurationService`, which keeps retrieval separate from GraphQL and mapping concerns.

### Query Contract

The implementation establishes the following behavior:

- **Field name:** `clientFeatureFlags`
- **Arguments:** none
- **Return shape:** a list of `ClientFeatureFlagResponse` objects
- **Source:** the map returned by `OpenFrameClientConfigurationService.getFeatureFlags()`
- **Mapping:** the map key becomes `name`; the value supplies `enabled` and `minVersion`

A representative response contains the following fields:

```json
{
  "name": "exampleFlag",
  "enabled": true,
  "minVersion": "1.2.0"
}
```

The exact GraphQL schema exposure and field selection are assembled by the surrounding OpenFrame client application and DGS configuration. This module supplies the query handler and DTO rather than a standalone schema file.

## Data Transformation

The transformation is performed by the private `toResponse` method. For each map entry:

1. The entry key is read as the feature-flag name.
2. `ClientFeatureFlag.isEnabled()` supplies the Boolean state.
3. `ClientFeatureFlag.getMinVersion()` supplies the optional minimum client version.
4. A new `ClientFeatureFlagResponse` is created with those three values.

```mermaid
flowchart TD
    Start["Feature flag map entry"] --> Name["Read map key as name"]
    Name --> Value["Read ClientFeatureFlag value"]
    Value --> Enabled["Read enabled"]
    Enabled --> Version["Read minVersion"]
    Version --> Create["Create ClientFeatureFlagResponse"]
    Create --> Append["Append to result list"]
```

The internal model contains only `enabled` and `minVersion`, whereas the response adds the map key as `name`. This makes the response self-describing and avoids exposing the map representation directly through the API.

## Response Model

`ClientFeatureFlagResponse` is a Lombok data class with these properties:

| Field | Type | Meaning |
|---|---|---|
| `name` | `String` | Name of the feature flag, derived from the configuration map key |
| `enabled` | `boolean` | Whether the feature is enabled in the returned configuration |
| `minVersion` | `String` | Minimum client version associated with the flag, when configured |

The DTO supports no-argument construction, all-argument construction, builders, getters, setters, and generated value methods through Lombok annotations. The datafetcher uses the all-argument constructor directly.

## Runtime Behavior And Edge Cases

### Empty Configuration

If `getFeatureFlags()` returns an empty map, the stream produces an empty list. The query therefore returns no feature flags rather than a null collection, assuming the configuration service returns a non-null map.

### Map Ordering

The implementation iterates over `Map.entrySet()`. The response order is consequently determined by the map implementation returned by the configuration service. Consumers should not rely on a particular ordering unless that service deliberately supplies an ordered map.

### Minimum Version

The datafetcher copies `minVersion` without parsing or comparing it. A client or another layer must decide how to interpret the version value. The datafetcher also does not automatically disable a flag when the requesting client is older than the configured minimum version.

### Null Values

The mapping method reads the `ClientFeatureFlag` value directly and calls `isEnabled()` and `getMinVersion()`. A null flag value would therefore fail during mapping. The configuration service is expected to provide valid, non-null flag values. A null `minVersion` can be represented because the response field is a `String`.

### Exceptions

The datafetcher does not catch exceptions from `getFeatureFlags()` or from mapping. Failures are propagated to the GraphQL runtime, which applies the surrounding service's standard GraphQL error handling.

## Dependency And Ownership Boundaries

The Feature Flags Datafetcher is a library-provided component consumed by the tenant's `openframe-client` service:

```mermaid
flowchart TD
    Tenant["OpenFrame OSS Tenant"] --> Service["openframe-client service"]
    Service --> Library["OpenFrame OSS Library: openframe-client-core"]
    Library --> Handler["ClientFeatureFlagsDataFetcher"]
    Handler --> Config["Client configuration service"]
    Handler --> Model["ClientFeatureFlagResponse"]
```

The source implementation is owned by the OpenFrame OSS Library, not duplicated in the tenant repository. The tenant supplies the service assembly, deployment configuration, and runtime dependencies that allow the component to serve requests.

## Operational Considerations

- Ensure the client configuration service is available in the application context so constructor injection can create the datafetcher.
- Ensure the GraphQL DGS runtime is enabled for the `openframe-client` service.
- Keep feature-flag names unique in the configuration map; duplicate names cannot be represented because the map key is the response identity.
- Treat `minVersion` as metadata unless the client-side contract explicitly defines version comparison behavior.
- Monitor GraphQL errors from the surrounding service when configuration retrieval fails, because this class intentionally does not provide fallback behavior.

## Testing Considerations

Tests for this module should verify:

1. A map entry is transformed into a response with the expected name, enabled state, and minimum version.
2. Multiple entries produce one response per map entry.
3. An empty map produces an empty list.
4. The datafetcher calls `getFeatureFlags()` when the query is executed.
5. The GraphQL field is exposed as `clientFeatureFlags` through DGS integration.
6. A null minimum version is preserved as a nullable response value.

Integration tests should execute the GraphQL query through the application context rather than testing only the private mapping helper. This confirms component discovery, dependency injection, query naming, and serialization together.

## Source Reference

- [ClientFeatureFlagsDataFetcher.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/datafetcher/ClientFeatureFlagsDataFetcher.java) — library implementation of the datafetcher.
