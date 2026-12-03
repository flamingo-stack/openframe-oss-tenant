# Api Datafetchers Rmm

The Api Datafetchers Rmm module is the GraphQL presentation layer for remote monitoring and management (RMM) capabilities in the OpenFrame API service. It is implemented in the upstream OpenFrame OSS Library and consumed by this repository's `openframe-api` service.

The module exposes DGS queries, mutations, and field resolvers for ad-hoc commands, operating-system updates, scripts and schedules, software inventory and deployment, and vulnerability inventory. Resolver methods translate GraphQL inputs into service-layer requests, enforce Relay identifier conventions, obtain the authenticated user when an operation is user-attributed, and shape results as connections or asynchronously loaded fields.

## Source And Runtime Context

The fetchers are supplied by `com.openframe.oss:openframe-api-service-core` version `7.0.11`, from the OpenFrame OSS Library. The source files are maintained in that library rather than this repository. The API service assembles them into the OpenFrame API application.

The fetchers are conditionally registered by feature flags for OS update and software functionality. Their service dependencies provide tenant scoping, persistence, dispatch, inventory, and device-query behavior; the fetchers themselves remain thin orchestration adapters.

## Architecture Overview

```mermaid
flowchart LR
    Client["GraphQL Client"] --> Gateway["OpenFrame Gateway"]
    Gateway --> Api["OpenFrame API"]
    Api --> Fetchers["Api Datafetchers Rmm"]
    Fetchers --> Services["RMM Services"]
    Services --> Repositories["RMM Repositories and Read Models"]
    Services --> Dispatch["Command and Package Dispatch"]
    Fetchers --> Loaders["GraphQL DataLoaders"]
    Loaders --> Devices["Machines and Users"]
```

## Functional Areas

| Area | Responsibility | Documentation |
| --- | --- | --- |
| Command Dispatch | Runs commands for one or many machines and cancels executions. | [Command Dispatch](api-datafetchers-rmm/command_dispatch/command_dispatch.md) |
| OS Update Management | Reads device OS state, updates, history, versions, policies, and policy assignments. | [OS Update Management](api-datafetchers-rmm/os_update_management/os_update_management.md) |
| Script Automation | Manages scripts, schedules, execution history, device assignments, and scheduled runs. | [Script Automation](api-datafetchers-rmm/script_automation/script_automation.md) |
| Software And Vulnerability Management | Manages software inventory, bundles, schedules, install/update actions, and vulnerabilities. | [Software And Vulnerability Management](api-datafetchers-rmm/software_and_vulnerability_management/software_and_vulnerability_management.md) |

## Request Processing Patterns

### GraphQL Resolution

Each fetcher is a DGS component. Top-level methods are annotated with `@DgsQuery` or `@DgsMutation`; nested object fields use `@DgsData`. Inputs are passed to dedicated services after validation and, where applicable, mapping into cursor pagination, sorting, and domain filters.

```mermaid
flowchart TD
    Request["GraphQL Request"] --> Resolver["DGS Resolver"]
    Resolver --> Validate["Validate Input"]
    Validate --> Decode["Decode Relay IDs and Build Criteria"]
    Decode --> Service["Invoke Tenant-Scoped Service"]
    Service --> Shape["Map Result to GraphQL DTO or Connection"]
    Shape --> Response["GraphQL Response"]
```

### Relay IDs And Tenant Context

Script, schedule, software bundle, machine, user, and execution identifiers are commonly represented as Relay global IDs at the GraphQL boundary. Resolver methods decode those IDs before calling services and re-encode facet values or returned identifiers when needed. Authenticated mutations obtain the current user from the Spring Security JWT or `AuthPrincipal`; tenant scoping is delegated to the relevant service layer.

### Pagination And Filtering

Connection-based queries accept forward or backward cursor arguments such as `first`, `after`, `last`, and `before`. Mappers or the shared page-cursor utilities convert these values into service pagination. Many list queries also accept search, sort, and filter inputs, while companion filter queries provide dashboard facets.

### Batched Field Resolution

Nested machine, user, script, tag, count, and related-object fields use request-scoped DataLoaders where available. This batches repeated lookups and avoids N+1 queries. OS update queries also pass device scope through GraphQL local context so count fields reflect the scope used by the parent list query.

## Feature Gates

- OS update fetchers are enabled when `openframe.rmm.os-update.enabled` is `true`.
- Software, script-adjacent software, and vulnerability fetchers are enabled when `openframe.rmm.software.enabled` is `true`.
- Command and script execution paths rely on the API service's normal authentication and tenant-scoping configuration.

## Security And Audit Behavior

Mutations that dispatch commands, scripts, packages, or schedule changes attribute work to the authenticated user. Sensitive output fields such as script bodies, script execution standard output and error output, and software-action output are protected with audit annotations. Script and schedule environment variables mask secret values before they are returned.

## Dependencies And Data Flow

```mermaid
flowchart LR
    Query["Queries and Mutations"] --> Mapper["GraphQL Mappers and Relay Codec"]
    Mapper --> Domain["RMM Domain Services"]
    Domain --> Data["Mongo Data and Read Models"]
    Domain --> Messaging["Dispatch and Event Messaging"]
    Domain --> External["Fleet and Package Sources"]
    Data --> Result["Connection or DTO Result"]
    Messaging --> Result
    External --> Result
```

The module depends on shared API DTOs, GraphQL mappers, Relay codecs, authentication, audit support, device services, RMM services, and the data/repository layers supplied by the OpenFrame OSS Library. It does not define persistence or dispatch protocols itself.

## Maintenance Guidance

When changing a resolver, preserve the boundary responsibilities described above: validate GraphQL inputs, decode external identifiers before service calls, retain tenant and user context, use cursor mappers consistently, and batch nested lookups through existing DataLoaders. Verify the corresponding schema contract and service implementation in the OpenFrame OSS Library before adding a new route or field.

## Component Inventory

The module contains 17 fetcher components: command dispatch; OS state, updates, policies, and versions; script and schedule management; script execution history; software inventory, bundles, actions, installation/update operations, and schedules; display-name normalization; and vulnerability inventory. Detailed responsibilities and operation groupings are documented in the linked area pages above.
