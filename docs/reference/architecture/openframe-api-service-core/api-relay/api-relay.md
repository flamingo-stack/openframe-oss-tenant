# Api Relay

## Overview

The Api Relay module is the GraphQL Relay integration layer for the OpenFrame API service. It connects Relay-style global node identifiers and GraphQL interface resolution to the domain services and repositories that own the underlying data.

The module is supplied by the `com.openframe.oss:openframe-api-service-core` artifact from OpenFrame OSS Library, pinned by this repository to version `7.0.11`. It runs inside the OpenFrame API service rather than defining a standalone process.

Api Relay has two responsibilities:

- Register `NodeLoader` beans that resolve Relay node IDs into domain objects or API response DTOs.
- Resolve the GraphQL `AssignableTarget` interface to the concrete GraphQL type represented by a domain object.

Source implementation:

- [ApiNodeLoaderConfiguration.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/relay/ApiNodeLoaderConfiguration.java)
- [AssignableTargetTypeResolver.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/relay/AssignableTargetTypeResolver.java)

## Architecture Overview

Api Relay sits between the GraphQL DGS runtime and the API service layer. A Relay node lookup enters through a registered `NodeLoader`, which delegates lookup to the appropriate service or repository. A GraphQL object implementing `AssignableTarget` is resolved through the DGS type resolver.

```mermaid
flowchart LR
    Client["GraphQL Client"] --> Runtime["GraphQL DGS Runtime"]
    Runtime --> Node["NodeLoader Registry"]
    Node --> Relay["ApiNodeLoaderConfiguration"]
    Relay --> Services["API Services and Repositories"]
    Services --> Data["Domain Documents and Response DTOs"]
    Runtime --> TypeResolver["AssignableTargetTypeResolver"]
    TypeResolver --> GraphQLTypes["Organization, Machine, Ticket, or KnowledgeBaseItem"]
```

The module does not own persistence. It supplies adapter functions that reuse existing service APIs, preserving service-level lookup rules and, where required, authorization context.

## Node Loading

`ApiNodeLoaderConfiguration` is a Spring `@Configuration` class. Each bean method registers a `NodeLoader` for a Relay `NodeType`. Most loaders use `LookupNodeLoader.byRawId`, which maps the raw Relay identifier directly to a service lookup function.

### Direct Service Lookups

The following node types delegate directly to a domain service:

| Relay node type | Returned value | Lookup source |
| --- | --- | --- |
| `MACHINE` | `Machine` | `DeviceService.findByMachineId` |
| `ORGANIZATION` | `Organization` | `OrganizationService.getOrganizationByOrganizationId` |
| `INTEGRATED_TOOL` | `IntegratedTool` | `ToolService.findById` |
| `TAG` | `Tag` | `TagService.findById` |
| `TOOL_CONNECTION` | `ToolConnection` | `ToolConnectionService.findById` |
| `INSTALLED_AGENT` | `InstalledAgent` | `InstalledAgentService.getInstalledAgent` |
| `SCRIPT` | `ScriptResponse` | `ScriptService.findById` |
| `SCRIPT_EXECUTION` | `ScriptExecutionResponse` | `ScriptExecutionService.findById` |
| `SCRIPT_SCHEDULE` | `ScriptScheduleResponse` | `ScheduleScriptService.findById` |
| `SCHEDULE_RUN` | `ScheduleRunResponse` | `ScheduleRunService.findById` |

Each lookup returns an `Optional`, allowing the Relay layer to represent an absent or unknown node without manufacturing a placeholder object.

### Collection-Based Lookups

Some services expose batch-oriented APIs rather than a single-ID method. The configuration adapts those APIs by creating a one-item ID list and selecting the first result:

- `MACHINE_TAG` uses `TagService.getMachineTagsByIds`.
- `USER` uses `UserService.getUsersByIds`.

This keeps node loading compatible with existing service contracts while retaining an `Optional` result when no matching item is returned.

### Optional Deployment Capabilities

Tenant, software bundle, and ticket support is deployment-sensitive. Their loaders receive Spring `ObjectProvider` instances so the configuration can remain active when the corresponding bean is not installed:

- `TENANT` uses `TenantRepository` when available.
- `SOFTWARE_BUNDLE` uses `SoftwareBundleService` when available.
- `TICKET` uses `TicketService` when available.

When a provider has no bean, the loader returns an empty `Optional`. This is different from treating a missing domain record as an error and allows shared API deployments to omit optional capabilities safely.

The ticket loader uses `LookupNodeLoader.byPrincipalAndRawId`. It passes the authenticated `AuthPrincipal` to `TicketService.getTicket`, so ticket node resolution can apply the caller's authorization and tenant context.

### Invitation Semantics

The `INVITATION` loader calls `InvitationService.findOpenInvitation`. Accepted and revoked invitations are deliberately excluded from node lookup because the invitation list exposes open invitations only. The Relay node behavior therefore follows the lifecycle policy implemented by the invitation service rather than exposing every invitation record.

## Assignable Target Type Resolution

`AssignableTargetTypeResolver` is a DGS component registered with `@DgsTypeResolver(name = "AssignableTarget")`. It maps runtime Java objects to GraphQL concrete type names using ordered `instanceof` checks:

| Java runtime type | GraphQL type |
| --- | --- |
| `Organization` | `Organization` |
| `Machine` | `Machine` |
| `Ticket` | `Ticket` |
| `KnowledgeBaseItem` | `KnowledgeBaseItem` |

The resolver throws `IllegalArgumentException` for an object outside this supported set. This fail-fast behavior makes schema drift visible instead of silently returning an invalid or ambiguous GraphQL type.

```mermaid
flowchart TD
    Target["AssignableTarget value"] --> CheckOrg{{"Is Organization?"}}
    CheckOrg -->|"yes"| Org["GraphQL Organization"]
    CheckOrg -->|"no"| CheckMachine{{"Is Machine?"}}
    CheckMachine -->|"yes"| Machine["GraphQL Machine"]
    CheckMachine -->|"no"| CheckTicket{{"Is Ticket?"}}
    CheckTicket -->|"yes"| Ticket["GraphQL Ticket"]
    CheckTicket -->|"no"| CheckKnowledge{{"Is KnowledgeBaseItem?"}}
    CheckKnowledge -->|"yes"| Knowledge["GraphQL KnowledgeBaseItem"]
    CheckKnowledge -->|"no"| Error["IllegalArgumentException"]
```

## Request And Resolution Flow

A typical Relay lookup follows this sequence:

```mermaid
sequenceDiagram
    participant Client as "GraphQL Client"
    participant Dgs as "GraphQL DGS Runtime"
    participant Loader as "NodeLoader"
    participant Service as "Domain Service"
    participant Store as "Repository or Data Store"

    Client->>Dgs: Request node by global identifier
    Dgs->>Loader: Decode node type and raw ID
    Loader->>Service: Invoke type-specific lookup
    Service->>Store: Read domain data
    Store-->>Service: Return record or no result
    Service-->>Loader: Return object or Optional.empty
    Loader-->>Dgs: Resolve Relay node
    Dgs-->>Client: Return GraphQL node or null
```

For a ticket lookup, the loader additionally receives the authenticated principal before invoking the ticket service. For an `AssignableTarget` field, the DGS runtime invokes the type resolver after the object has been loaded, allowing GraphQL to select the correct concrete type.

## Dependencies And Integration Points

Api Relay depends on the following platform capabilities:

- Spring configuration and dependency injection for bean registration.
- Netflix DGS for GraphQL components and interface type resolution.
- OpenFrame GraphQL Relay infrastructure, including `NodeLoader`, `LookupNodeLoader`, and `NodeType`.
- OpenFrame API services for domain-specific lookup behavior.
- OpenFrame data repositories for optional tenant lookup.
- OpenFrame security authentication for principal-aware ticket resolution.

The module is consumed at runtime by the OpenFrame API service assembled from the OpenFrame OSS Library artifact. It does not publish a separate API or persistence schema.

## Error And Absence Behavior

Api Relay distinguishes between an absent node and an unsupported polymorphic type:

- Missing records normally become an empty `Optional` from a loader and are handled by the Relay runtime as an unresolved node.
- Missing optional deployment beans also produce an empty `Optional` rather than preventing application startup.
- An unsupported `AssignableTarget` runtime class raises `IllegalArgumentException`, indicating a programming or schema integration error.
- Ticket lookup is principal-aware, so an inaccessible ticket can be absent according to the ticket service's authorization behavior.

## Maintenance Considerations

When adding a new Relay node type:

1. Add a `NodeLoader` bean to `ApiNodeLoaderConfiguration`.
2. Prefer an existing domain service lookup method over direct repository access.
3. Use `ObjectProvider` when the capability is optional across deployments.
4. Preserve principal-aware lookup for tenant- or user-scoped records.
5. Add the corresponding GraphQL schema type and ensure the `NodeType` value matches it.

When adding a new `AssignableTarget` implementation:

1. Add the Java runtime class to `AssignableTargetTypeResolver`.
2. Return the exact GraphQL concrete type name declared in the schema.
3. Verify that the object can be produced by the relevant data fetchers and services.
4. Keep the exception behavior for unknown types so unsupported schema changes are detected early.

## Scope And Source Boundary

The Api Relay module contains two core components in `openframe-api-service-core`:

- `ApiNodeLoaderConfiguration`, which registers Relay node loaders and adapts service lookups.
- `AssignableTargetTypeResolver`, which maps assignable domain objects to GraphQL concrete types.

The implementation is maintained in the OpenFrame OSS Library repository and consumed here through the pinned `7.0.11` Maven dependency. Service implementations, GraphQL schema definitions, repositories, and data fetchers remain outside this module and are referenced through their injected contracts.