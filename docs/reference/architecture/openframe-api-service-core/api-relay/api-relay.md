# Api Relay

## Overview

The Api Relay module provides the GraphQL Relay integration for the OpenFrame API service. It connects Relay global node identifiers to domain objects and service-layer lookups, and resolves the GraphQL `AssignableTarget` interface to a concrete GraphQL type.

The module is implemented in the upstream OpenFrame OSS Library and runs inside this repository's `openframe-api` service. Its two responsibilities are deliberately narrow:

- `ApiNodeLoaderConfiguration` registers `NodeLoader` beans for API entities that can be addressed through Relay node lookup.
- `AssignableTargetTypeResolver` maps polymorphic assignment targets to the GraphQL type names exposed by the schema.

Source implementation:

- [ApiNodeLoaderConfiguration](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/relay/ApiNodeLoaderConfiguration.java)
- [AssignableTargetTypeResolver](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/relay/AssignableTargetTypeResolver.java)

## Architectural Role

Api Relay sits at the boundary between the GraphQL API contract and the application services that own entity retrieval. GraphQL Relay supplies a node type and an encoded or raw identifier; the registered loader delegates retrieval to the appropriate service, repository, or principal-aware operation. The returned domain object or response DTO is then available to GraphQL field resolution.

```mermaid
flowchart LR
    Client["GraphQL Client"] --> Relay["Relay Node Lookup"]
    Relay --> Registry["NodeLoader Registry"]
    Registry --> Config["ApiNodeLoaderConfiguration"]
    Config --> Services["API Services and Repositories"]
    Services --> Entity["Domain Entity or Response DTO"]
    Entity --> GraphQL["GraphQL Node Response"]
    Assignment["AssignableTarget Value"] --> TypeResolver["AssignableTargetTypeResolver"]
    TypeResolver --> Concrete["Organization, Machine, Ticket, or KnowledgeBaseItem"]
```

The module does not own persistence or business rules. It adapts existing services to the GraphQL node-loading contract and keeps polymorphic GraphQL type selection in one DGS component.

## Components

### Api Node Loader Configuration

`ApiNodeLoaderConfiguration` is a Spring `@Configuration` class. It declares `NodeLoader` beans using the shared `LookupNodeLoader` factory methods and associates each loader with a `NodeType`.

The standard loaders use one of two lookup strategies:

- Raw-ID lookup, where the identifier is passed to a service or repository method.
- Principal-and-raw-ID lookup, where the authenticated `AuthPrincipal` is also supplied so access control remains part of the ticket lookup path.

The configuration registers loaders for the following node types:

| Node Type | Returned Value | Lookup Provider | Lookup Behavior |
| --- | --- | --- | --- |
| `MACHINE` | `Machine` | `DeviceService` | Finds a machine by machine ID |
| `ORGANIZATION` | `Organization` | `OrganizationService` | Finds an organization by organization ID |
| `INTEGRATED_TOOL` | `IntegratedTool` | `ToolService` | Finds an integrated tool by ID |
| `TAG` | `Tag` | `TagService` | Finds a tag by ID |
| `MACHINE_TAG` | `MachineTag` | `TagService` | Queries machine tags using the requested ID |
| `TOOL_CONNECTION` | `ToolConnection` | `ToolConnectionService` | Finds a tool connection by ID |
| `INSTALLED_AGENT` | `InstalledAgent` | `InstalledAgentService` | Gets an installed agent by ID |
| `SCRIPT` | `ScriptResponse` | `ScriptService` | Finds a script by ID |
| `SCRIPT_EXECUTION` | `ScriptExecutionResponse` | `ScriptExecutionService` | Finds a script execution by ID |
| `SCRIPT_SCHEDULE` | `ScriptScheduleResponse` | `ScheduleScriptService` | Finds a script schedule by ID |
| `SCHEDULE_RUN` | `ScheduleRunResponse` | `ScheduleRunService` | Finds a schedule run by ID |
| `TENANT` | `Tenant` | Optional `TenantRepository` | Returns empty when the repository is not available or the ID is missing |
| `SOFTWARE_BUNDLE` | `SoftwareBundleResponse` | Optional `SoftwareBundleService` | Returns empty when the service is not available or the bundle is missing |
| `TICKET` | `Ticket` | Optional `TicketService` | Performs a principal-aware ticket lookup |
| `USER` | `UserResponse` | `UserService` | Queries users by ID and returns the first match |
| `INVITATION` | `InvitationResponse` | `InvitationService` | Finds only an open invitation |

#### Optional Deployment Features

Tenant, software-bundle, and ticket loaders use Spring `ObjectProvider` rather than mandatory constructor or method injection. This allows deployments that do not include the corresponding feature bean to start successfully. In those deployments, the loader returns an empty `Optional` instead of failing during configuration or lookup.

The invitation loader intentionally exposes only open invitations. Accepted and revoked invitations are not treated as Relay nodes because the invitation list represents open invitations only.

#### Lookup Normalization

The machine-tag and user loaders adapt batch-oriented service methods to a single-node lookup. They place the requested raw ID into a one-element list, call the service, and return the first result through a stream. A missing result therefore becomes an empty `Optional`.

```mermaid
flowchart TD
    Request["Relay Node Request"] --> Loader["Select NodeLoader by NodeType"]
    Loader --> Required["Required Provider"]
    Loader --> Optional["Optional Provider"]
    Required --> Lookup["Service Lookup"]
    Optional --> Available{"Provider Available?"}
    Available -->|"Yes"| Lookup
    Available -->|"No"| Empty["Empty Optional"]
    Lookup --> Found{"Entity Found?"}
    Found -->|"Yes"| Result["Resolved Node"]
    Found -->|"No"| Empty
```

### Assignable Target Type Resolver

`AssignableTargetTypeResolver` is a DGS component registered with `@DgsTypeResolver(name = "AssignableTarget")`. It implements runtime type resolution for the GraphQL `AssignableTarget` interface or union.

The resolver uses Java type checks and returns the corresponding GraphQL type name:

| Java Runtime Type | GraphQL Type Name |
| --- | --- |
| `Organization` | `Organization` |
| `Machine` | `Machine` |
| `Ticket` | `Ticket` |
| `KnowledgeBaseItem` | `KnowledgeBaseItem` |

If a value is not one of these supported types, the resolver throws `IllegalArgumentException` and includes the runtime class name in the error. This fail-fast behavior prevents an unsupported assignment target from being silently serialized as the wrong GraphQL type.

```mermaid
flowchart TD
    Target["AssignableTarget Value"] --> Organization{"Is Organization?"}
    Organization -->|"Yes"| OrganizationType["GraphQL Organization"]
    Organization -->|"No"| Machine{"Is Machine?"}
    Machine -->|"Yes"| MachineType["GraphQL Machine"]
    Machine -->|"No"| Ticket{"Is Ticket?"}
    Ticket -->|"Yes"| TicketType["GraphQL Ticket"]
    Ticket -->|"No"| KnowledgeBase{"Is KnowledgeBaseItem?"}
    KnowledgeBase -->|"Yes"| KnowledgeBaseType["GraphQL KnowledgeBaseItem"]
    KnowledgeBase -->|"No"| Error["IllegalArgumentException"]
```

## Request And Resolution Flows

### Relay Node Resolution

A Relay node request is routed to the loader registered for its node type. The loader delegates to the domain service rather than accessing persistence directly. This preserves service-level lookup behavior and keeps the Relay adapter independent of the underlying data store.

```mermaid
sequenceDiagram
    participant Client as "GraphQL Client"
    participant Relay as "GraphQL Relay"
    participant Loader as "NodeLoader"
    participant Service as "Domain Service"
    participant Store as "Repository or Data Service"

    Client->>Relay: Request node by type and ID
    Relay->>Loader: Resolve raw ID
    Loader->>Service: Invoke entity lookup
    Service->>Store: Read entity or response data
    Store-->>Service: Return result or no result
    Service-->>Loader: Return Optional value
    Loader-->>Relay: Return resolved node
    Relay-->>Client: Return GraphQL node
```

### Assignable Target Resolution

When GraphQL serializes an `AssignableTarget`, DGS invokes the type resolver after the target object has been loaded. The resolver returns a schema type name that determines which concrete fields are serialized.

```mermaid
sequenceDiagram
    participant GraphQL as "GraphQL Runtime"
    participant Resolver as "AssignableTargetTypeResolver"
    participant Schema as "GraphQL Schema"

    GraphQL->>Resolver: Resolve runtime target type
    Resolver->>Resolver: Check supported Java types
    Resolver-->>GraphQL: Return concrete GraphQL type name
    GraphQL->>Schema: Serialize concrete fields
```

## Integration Points

Api Relay depends on shared infrastructure supplied by the OpenFrame OSS Library:

- `com.openframe.graphql.node.LookupNodeLoader` provides factory methods for raw-ID and principal-aware loaders.
- `com.openframe.graphql.node.NodeLoader` is the loader abstraction registered with Spring.
- `com.openframe.graphql.relay.NodeType` supplies the node-type identifiers.
- API services such as `DeviceService`, `UserService`, `TicketService`, and RMM services own retrieval behavior.
- Data repositories, including `TenantRepository`, provide persistence access where a repository is the appropriate integration point.
- Netflix DGS annotations register the polymorphic type resolver with the GraphQL runtime.

The module is consumed at runtime by the `openframe-api` service in this repository through the pinned `com.openframe.oss:openframe-api-service-core` library dependency.

## Error And Absence Behavior

The module distinguishes an absent node from an unsupported polymorphic type:

- A missing entity is represented as an empty `Optional`, allowing GraphQL node resolution to report the node as unavailable.
- An unavailable optional deployment provider also produces an empty `Optional`.
- An unsupported `AssignableTarget` runtime class raises `IllegalArgumentException`, identifying a schema or implementation mismatch that requires attention.
- The ticket loader delegates principal-aware access decisions to `TicketService`, rather than bypassing authorization with a direct repository lookup.

## Extension Guidelines

When adding a new Relay node type:

1. Add or reuse a `NodeType` value in the shared GraphQL relay contract.
2. Register a `NodeLoader` bean in `ApiNodeLoaderConfiguration`.
3. Delegate retrieval to the owning service or an explicitly optional repository provider.
4. Return the domain object or API response type expected by the GraphQL schema.
5. Add a type resolver branch if the new object participates in a polymorphic GraphQL type such as `AssignableTarget`.
6. Preserve empty-result behavior for missing records and optional deployments.

When adding a new `AssignableTarget` implementation, update both the GraphQL schema and `AssignableTargetTypeResolver`. Otherwise, the runtime resolver will reject the new Java type rather than exposing an ambiguous response.

## Source Components

- [ApiNodeLoaderConfiguration source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/relay/ApiNodeLoaderConfiguration.java)
- [AssignableTargetTypeResolver source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/relay/AssignableTargetTypeResolver.java)
