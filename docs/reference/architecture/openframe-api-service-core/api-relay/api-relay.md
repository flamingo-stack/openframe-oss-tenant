# Api Relay

## Overview

The Api Relay module is the GraphQL relay integration for the OpenFrame API service. It connects GraphQL Relay node identifiers and interface types to the domain services and repositories that can resolve them.

The module has two responsibilities:

- Register `NodeLoader` beans for domain objects exposed through Relay-style global node lookup.
- Resolve the GraphQL `AssignableTarget` interface to a concrete GraphQL type at runtime.

The implementation is supplied by the OpenFrame OSS Library artifact `com.openframe.oss:openframe-api-service-core` version `7.0.11` and runs in this repository's `openframe/services/openframe-api` service.

## Architecture Overview

Api Relay sits between the GraphQL runtime and the API domain and data layers. GraphQL supplies a node type and raw identifier, the registered loader delegates lookup to an application service or repository, and the result is returned as the corresponding domain object or API response.

```mermaid
flowchart LR
    Client["GraphQL Client"] --> Runtime["GraphQL Relay Runtime"]
    Runtime --> Loaders["ApiNodeLoaderConfiguration"]
    Loaders --> Services["API Services and Repositories"]
    Services --> Data["Domain Documents and API Responses"]
    Runtime --> Resolver["AssignableTargetTypeResolver"]
    Resolver --> Types["Organization, Machine, Ticket, or KnowledgeBaseItem"]
```

### Runtime Components

| Component | Responsibility | Source |
|---|---|---|
| `ApiNodeLoaderConfiguration` | Declares Spring beans that map Relay `NodeType` values and raw IDs to lookup functions. | [ApiNodeLoaderConfiguration.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/relay/ApiNodeLoaderConfiguration.java) |
| `AssignableTargetTypeResolver` | Resolves the concrete GraphQL type for the `AssignableTarget` interface using Java runtime type checks. | [AssignableTargetTypeResolver.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/relay/AssignableTargetTypeResolver.java) |

## Relay Node Loading

`ApiNodeLoaderConfiguration` is a Spring `@Configuration` class. Each `@Bean` method creates a `LookupNodeLoader` for a specific `NodeType`. The loader receives a raw Relay identifier and delegates to an existing service method, repository, or adapter function.

The module deliberately keeps lookup policy in the underlying services. It does not duplicate persistence logic, transform identifiers, or implement authorization independently, except where the selected service API already requires an authenticated principal.

### Registered Node Types

| Relay node type | Returned object | Lookup strategy |
|---|---|---|
| `MACHINE` | `Machine` | `DeviceService.findByMachineId` |
| `ORGANIZATION` | `Organization` | `OrganizationService.getOrganizationByOrganizationId` |
| `INTEGRATED_TOOL` | `IntegratedTool` | `ToolService.findById` |
| `TAG` | `Tag` | `TagService.findById` |
| `MACHINE_TAG` | `MachineTag` | Query `TagService.getMachineTagsByIds` with the raw ID and return the first result |
| `TOOL_CONNECTION` | `ToolConnection` | `ToolConnectionService.findById` |
| `INSTALLED_AGENT` | `InstalledAgent` | `InstalledAgentService.getInstalledAgent` |
| `SCRIPT` | `ScriptResponse` | `ScriptService.findById` |
| `SCRIPT_EXECUTION` | `ScriptExecutionResponse` | `ScriptExecutionService.findById` |
| `SCRIPT_SCHEDULE` | `ScriptScheduleResponse` | `ScheduleScriptService.findById` |
| `SCHEDULE_RUN` | `ScheduleRunResponse` | `ScheduleRunService.findById` |
| `TENANT` | `Tenant` | Optional `TenantRepository.findById` |
| `SOFTWARE_BUNDLE` | `SoftwareBundleResponse` | Optional `SoftwareBundleService.findById` |
| `TICKET` | `Ticket` | Optional `TicketService.getTicket` with the authenticated `AuthPrincipal` |
| `USER` | `UserResponse` | Query `UserService.getUsersByIds` with the raw ID and return the first result |
| `INVITATION` | `InvitationResponse` | `InvitationService.findOpenInvitation` |

### Lookup Flow

```mermaid
sequenceDiagram
    participant Client as "GraphQL Client"
    participant Relay as "Relay Runtime"
    participant Loader as "Node Loader"
    participant Service as "Domain Service or Repository"
    participant Store as "Data Store"

    Client->>Relay: Request node by type and raw ID
    Relay->>Loader: Load node
    Loader->>Service: Delegate lookup
    Service->>Store: Query domain data
    Store-->>Service: Optional result
    Service-->>Loader: Optional domain object
    Loader-->>Relay: Resolved node or null
    Relay-->>Client: GraphQL node response
```

## Optional Deployment Dependencies

Three node loaders support deployments where a corresponding feature is not installed:

- The tenant loader receives an `ObjectProvider<TenantRepository>`.
- The software bundle loader receives an `ObjectProvider<SoftwareBundleService>`.
- The ticket loader receives an `ObjectProvider<TicketService>`.

When the provider has no bean, the loader returns an empty `Optional` instead of preventing application startup. This allows the same API service core to operate in deployments that omit tenant, software-bundle, or ticket functionality.

The ticket lookup is also principal-aware. Its loader uses `LookupNodeLoader.byPrincipalAndRawId`, so the authenticated `AuthPrincipal` is passed to `TicketService.getTicket`. This preserves the ticket service's access-control and visibility rules rather than performing an unscoped lookup.

## Identifier and Result Semantics

Most loaders use `LookupNodeLoader.byRawId`, which associates a raw identifier with a `NodeType` and a lookup function. The underlying service determines whether the identifier exists and returns an optional result where applicable.

Two lookups adapt batch-oriented service methods to single-node Relay loading:

- `findMachineTag` wraps the raw ID in a one-element list, calls `TagService.getMachineTagsByIds`, and returns the first matching result.
- `findUser` wraps the raw ID in a one-element list, calls `UserService.getUsersByIds`, and returns the first result.

The invitation loader intentionally exposes only open invitations. The source implementation documents that accepted and revoked invitations are not nodes because the invitations list contains open invitations only.

## Assignable Target Type Resolution

`AssignableTargetTypeResolver` is a DGS component registered with `@DgsTypeResolver(name = "AssignableTarget")`. It converts a Java object into the GraphQL concrete type name used to resolve the `AssignableTarget` interface.

```mermaid
flowchart TD
    Target["AssignableTarget object"] --> OrganizationCheck{"Is Organization?"}
    OrganizationCheck -->|"yes"| Organization["Organization"]
    OrganizationCheck -->|"no"| MachineCheck{"Is Machine?"}
    MachineCheck -->|"yes"| Machine["Machine"]
    MachineCheck -->|"no"| TicketCheck{"Is Ticket?"}
    TicketCheck -->|"yes"| Ticket["Ticket"]
    TicketCheck -->|"no"| KnowledgeCheck{"Is KnowledgeBaseItem?"}
    KnowledgeCheck -->|"yes"| Knowledge["KnowledgeBaseItem"]
    KnowledgeCheck -->|"no"| Error["IllegalArgumentException"]
```

Supported mappings are:

| Java runtime type | GraphQL type name |
|---|---|
| `Organization` | `Organization` |
| `Machine` | `Machine` |
| `Ticket` | `Ticket` |
| `KnowledgeBaseItem` | `KnowledgeBaseItem` |

An object of an unsupported runtime type causes an `IllegalArgumentException` containing the object's Java class name. This fail-fast behavior makes an incomplete GraphQL type mapping visible during resolution instead of silently returning an invalid interface result.

## Integration Boundaries

Api Relay depends on services from the API service core and data components supplied by the OpenFrame OSS Library. The important boundaries are:

- **GraphQL infrastructure:** `NodeLoader`, `LookupNodeLoader`, and `NodeType` provide Relay node registration and dispatch.
- **DGS runtime:** `@DgsComponent` and `@DgsTypeResolver` register interface type resolution.
- **API services:** Device, organization, tool, tag, installed-agent, RMM, user, invitation, software-bundle, and ticket services perform domain lookups.
- **Data access:** Tenant repository access is optional, while the remaining lookups are mediated through injected services.
- **Authentication:** Ticket resolution receives `AuthPrincipal` so authorization remains inside the ticket service boundary.

```mermaid
flowchart TD
    GraphQL["GraphQL Schema"] --> RelayNodes["Relay Node Lookup"]
    GraphQL --> Assignable["AssignableTarget Interface"]
    RelayNodes --> NodeConfig["ApiNodeLoaderConfiguration"]
    Assignable --> TypeResolver["AssignableTargetTypeResolver"]
    NodeConfig --> ApiServices["API Domain Services"]
    NodeConfig --> OptionalRepo["Optional Tenant Repository"]
    TypeResolver --> DomainTypes["Domain Concrete Types"]
    ApiServices --> Persistence["Persistence and External Service Adapters"]
```

## Error and Null Behavior

- A normal lookup that finds no entity produces an empty result through the loader's optional lookup contract.
- Optional feature providers that are absent also produce an empty result, allowing startup to continue.
- Unknown `AssignableTarget` implementations throw `IllegalArgumentException`.
- The machine-tag and user adapters return an empty result when their list-based service calls return no entries.
- Ticket lookup remains subject to the principal-aware service method and therefore should not be treated as an unrestricted identifier lookup.

## Extension Guidance

To add another Relay node type:

1. Add or reuse a `NodeType` value in the GraphQL infrastructure.
2. Add a `@Bean` method to `ApiNodeLoaderConfiguration`.
3. Prefer a domain service method that already applies filtering and authorization.
4. Use `ObjectProvider` when the feature is intentionally absent in some deployments.
5. Return the domain object or API response expected by the GraphQL schema.
6. If the node participates in `AssignableTarget`, add an explicit runtime-type mapping to `AssignableTargetTypeResolver`.

When extending the `AssignableTarget` interface, update both the resolver and the GraphQL schema's concrete type set. An object can only be resolved correctly when the Java runtime mapping and GraphQL schema remain aligned.

## Source and Version Context

Api Relay is implemented in the OpenFrame OSS Library and consumed by this repository through the `openframe-api-service-core` library at version `7.0.11`. The source files documented here are pinned to commit `7a569d782b661df3a80986fb78063b66ec1c244b` in the OpenFrame OSS Library.
