# Feature Flags Datafetcher

The Feature Flags Datafetcher module exposes the tenant-specific feature flags used by OpenFrame clients through a GraphQL query. It is implemented by `ClientFeatureFlagsDataFetcher` in the `openframe-client-core` library and runs as part of this repository's `openframe-client` service.

The datafetcher is intentionally thin: it obtains the current tenant's feature-flag map from `OpenFrameClientConfigurationService`, converts each map entry into a client-facing response object, and returns the resulting list.

## Module Scope

- **Library:** `com.openframe.oss:openframe-client-core`
- **Runtime Service:** `openframe-client`
- **Primary Class:** `com.openframe.client.datafetcher.ClientFeatureFlagsDataFetcher`
- **GraphQL Operation:** `clientFeatureFlags`
- **Configuration Source:** `OpenFrameClientConfigurationService`
- **Response Type:** `ClientFeatureFlagResponse`
- **Feature-flag value:** `ClientFeatureFlag`

The implementation is supplied by the OpenFrame OSS Library at [ClientFeatureFlagsDataFetcher.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-client-core/src/main/java/com/openframe/client/datafetcher/ClientFeatureFlagsDataFetcher.java).

## Architecture Overview

The module sits at the boundary between the GraphQL API and tenant-scoped client configuration. DGS discovers the annotated component and exposes the annotated method as a query resolver. The resolver delegates configuration lookup rather than accessing persistence directly.

```mermaid
flowchart LR
    GraphQLClient["GraphQL Client"] -->|"clientFeatureFlags query"| DgsRuntime["Netflix DGS Runtime"]
    DgsRuntime --> Fetcher["ClientFeatureFlagsDataFetcher"]
    Fetcher --> ConfigService["OpenFrameClientConfigurationService"]
    ConfigService --> TenantProvider["TenantIdProvider"]
    ConfigService --> Repository["OpenFrameClientConfigurationRepository"]
    Repository --> ConfigDocument["Tenant Client Configuration"]
    Fetcher --> Response["List of ClientFeatureFlagResponse"]
```

### Component Responsibilities

| Component | Responsibility |
| --- | --- |
| `ClientFeatureFlagsDataFetcher` | Registers the GraphQL query and maps stored flags to response DTOs. |
| `OpenFrameClientConfigurationService` | Loads the configuration for the active tenant and supplies its feature-flag map. |
| `TenantIdProvider` | Supplies the tenant identity used by configuration lookup. |
| `OpenFrameClientConfigurationRepository` | Retrieves the tenant's persisted client configuration. |
| `ClientFeatureFlag` | Represents the stored state and minimum client version for one flag. |
| `ClientFeatureFlagResponse` | Defines the GraphQL-facing name, enabled state, and minimum version fields. |

## Query Resolution Flow

The public method is `clientFeatureFlags()`. It has no arguments and returns `List<ClientFeatureFlagResponse>`.

```mermaid
sequenceDiagram
    participant Client as GraphQL Client
    participant Dgs as Netflix DGS
    participant Fetcher as ClientFeatureFlagsDataFetcher
    participant Service as OpenFrameClientConfigurationService
    participant Tenant as TenantIdProvider
    participant Repository as Configuration Repository

    Client->>Dgs: Execute clientFeatureFlags
    Dgs->>Fetcher: Invoke clientFeatureFlags()
    Fetcher->>Service: getFeatureFlags()
    Service->>Tenant: getTenantId()
    Tenant-->>Service: Active tenant identifier
    Service->>Repository: findByTenantId(tenantId)
    Repository-->>Service: Tenant configuration
    Service-->>Fetcher: Map of flag names to ClientFeatureFlag
    loop For each map entry
        Fetcher->>Fetcher: Convert entry to response DTO
    end
    Fetcher-->>Dgs: List of ClientFeatureFlagResponse
    Dgs-->>Client: GraphQL response
```

## Data Model And Mapping

The configuration service returns a map whose keys are feature-flag names and whose values contain the flag state. The datafetcher preserves the map key as the response `name` and copies two properties from the stored value:

| Stored or derived value | Response field | Mapping behavior |
| --- | --- | --- |
| Map key | `name` | Copied unchanged. |
| `ClientFeatureFlag.isEnabled()` | `enabled` | Copied as a boolean. |
| `ClientFeatureFlag.getMinVersion()` | `minVersion` | Copied as a string; the value may be absent when the stored model allows it. |

The response DTO has three fields: `name`, `enabled`, and `minVersion`. No storage object is returned directly to the GraphQL caller.

```mermaid
flowchart TD
    ConfigMap["Map<String, ClientFeatureFlag>"] --> Entry["Map Entry"]
    Entry --> Name["Entry Key to name"]
    Entry --> Flag["Entry Value"]
    Flag --> Enabled["isEnabled() to enabled"]
    Flag --> Version["getMinVersion() to minVersion"]
    Name --> Response["ClientFeatureFlagResponse"]
    Enabled --> Response
    Version --> Response
```

## Tenant Resolution And Persistence

`OpenFrameClientConfigurationService.getFeatureFlags()` first calls `get()`. The service's `get()` method resolves the active tenant configuration through `find()`, which obtains a tenant identifier from `TenantIdProvider` and queries the configuration repository with `findByTenantId(tenantId)`.

If no configuration exists for the active tenant, `get()` throws `IllegalStateException` with the message `No openframe client configuration found`. The datafetcher does not catch or translate this exception, so the surrounding GraphQL and service error handling determines how the failure is exposed to the caller.

When a configuration exists but has no feature-flag map, the service uses an empty map. Consequently, the datafetcher returns an empty list rather than a null collection.

```mermaid
flowchart TD
    Start["Feature-flag query"] --> Resolve["Resolve active tenant"]
    Resolve --> Lookup["Find configuration by tenant"]
    Lookup --> Exists{{"Configuration found?"}}
    Exists -->|"Yes"| Flags["Read featureFlags"]
    Exists -->|"No"| Failure["IllegalStateException"]
    Flags --> Present{{"Feature-flag map present?"}}
    Present -->|"Yes"| Map["Map entries to response objects"]
    Present -->|"No"| Empty["Use empty map"]
    Empty --> List["Return empty list"]
    Map --> List
```

## Runtime Integration

The class is registered with Netflix DGS through `@DgsComponent`. Its `clientFeatureFlags()` method is registered as a GraphQL query through `@DgsQuery`. Lombok's `@RequiredArgsConstructor` supplies constructor injection for `OpenFrameClientConfigurationService`.

This means the module does not create the service, tenant provider, repository, or persistence connection itself. Those dependencies must be available in the `openframe-client` application context. The module also does not define a URL route; the query is exposed through the GraphQL endpoint configured by the hosting service.

## Processing Characteristics

### Ordering

The method streams `Map.entrySet()` and collects the results with `toList()`. The response order therefore follows the iteration order of the map supplied by the configuration service. The datafetcher does not sort flag names.

### Filtering

No flags are filtered. Disabled flags and flags with a minimum-version constraint are both returned.

### Version Semantics

The datafetcher reports `minVersion` but does not compare it with a client version and does not decide whether a flag applies. Any version gating or client-side interpretation occurs outside this class.

### Mutation And Side Effects

The query path is read-only from the datafetcher's perspective. It does not modify the configuration, publish updates, write audit data, or cache results. Configuration updates are handled by other services in the OpenFrame configuration subsystem.

### Error Propagation

The datafetcher does not add error handling. Failures from tenant resolution, repository access, missing configuration, or response mapping propagate to the hosting GraphQL runtime and its configured error handling.

## Source-Level Structure

The central implementation has one injected dependency, one public query resolver, and one private mapping helper:

```java
@DgsComponent
@RequiredArgsConstructor
public class ClientFeatureFlagsDataFetcher {

    private final OpenFrameClientConfigurationService openFrameClientConfigurationService;

    @DgsQuery
    public List<ClientFeatureFlagResponse> clientFeatureFlags() {
        Map<String, ClientFeatureFlag> flags = openFrameClientConfigurationService.getFeatureFlags();
        return flags.entrySet().stream()
                .map(entry -> toResponse(entry.getKey(), entry.getValue()))
                .toList();
    }

    private ClientFeatureFlagResponse toResponse(String name, ClientFeatureFlag flag) {
        boolean enabled = flag.isEnabled();
        String minVersion = flag.getMinVersion();
        return new ClientFeatureFlagResponse(name, enabled, minVersion);
    }
}
```

## Operational Considerations

- Ensure a client configuration exists for every tenant that invokes the query.
- Treat an empty result as a valid response indicating that the active configuration has no flags, not as proof that the query failed.
- Keep the response contract stable because clients depend on the `name`, `enabled`, and `minVersion` fields.
- Preserve tenant context when invoking GraphQL so the configuration service does not read another tenant's flags.
- If flag ordering matters to a client, define that requirement explicitly; this module does not impose deterministic sorting.
- Keep persistence and tenant-resolution behavior in the configuration service rather than adding direct repository access to the datafetcher.

## Dependencies And Boundaries

The Feature Flags Datafetcher depends on the following library-level contracts:

1. Netflix DGS annotations and runtime for GraphQL component and query registration.
2. `OpenFrameClientConfigurationService` for tenant-aware configuration access.
3. `ClientFeatureFlag` for stored feature-flag values.
4. `ClientFeatureFlagResponse` for the API response shape.
5. Lombok for required-constructor generation.

The module does not own feature-flag persistence, tenant identification, GraphQL transport configuration, or feature rollout evaluation. It is an adapter that translates the configuration service's map into a GraphQL-friendly list.

## Summary

Feature Flags Datafetcher provides a small, focused read path for client feature flags. At query time, DGS invokes the resolver, the configuration service loads the active tenant's configuration, and the resolver maps each flag into a response containing its name, enabled state, and minimum client version. Missing feature maps produce an empty list, while missing tenant configurations propagate an error through the hosting GraphQL stack.
