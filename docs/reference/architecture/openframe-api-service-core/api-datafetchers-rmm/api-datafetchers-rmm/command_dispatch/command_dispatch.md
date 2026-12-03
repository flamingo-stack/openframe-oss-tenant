# Command Dispatch

The Command Dispatch area exposes the GraphQL mutation boundary for ad-hoc RMM command execution. It is implemented by `CommandDataFetcher` in `com.openframe.oss:openframe-api-service-core` version `7.0.11` and runs in this repository's `openframe-api` service.

## Responsibilities

`CommandDataFetcher` registers three validated DGS mutations and delegates all command behavior to `CommandDispatchService`:

| Mutation | Input | Delegation |
| --- | --- | --- |
| `runCommand` | `RunCommandInput` | Runs one command with the authenticated user ID. |
| `batchRunCommand` | `BatchRunCommandInput` | Runs a command across a batch with the authenticated user ID. |
| `cancelExecution` | `CancelExecutionInput` | Requests cancellation of an execution. |

Every operation returns `DispatchResponse`. The fetcher does not implement transport, persistence, retries, execution state, or cancellation rules.

## Request Flow

```mermaid
sequenceDiagram
    participant Client as GraphQL Client
    participant Fetcher as CommandDataFetcher
    participant Security as Spring Security
    participant Service as CommandDispatchService
    Client->>Fetcher: Submit validated mutation
    Fetcher->>Security: Read authenticated JWT for user-scoped calls
    Security-->>Fetcher: Return AuthPrincipal identifier
    Fetcher->>Service: Delegate command or cancellation
    Service-->>Fetcher: Return DispatchResponse
    Fetcher-->>Client: Serialize GraphQL result
```

The resolver obtains the current user by reading `SecurityContextHolder`, adapting the JWT with `AuthPrincipal.fromJwt`, and passing `getId()` to command and batch dispatch. Cancellation receives no explicit user ID in this component; its authorization semantics belong to the service and surrounding security configuration.

## Validation And Security

The class is a DGS component annotated with `@Validated`; all three input arguments use `@Valid`. GraphQL binding and Jakarta Bean Validation reject malformed requests before service invocation. The implementation assumes an authenticated JWT principal and has no anonymous fallback.

The source implementation is maintained in the [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/datafetcher/rmm/CommandDataFetcher.java).