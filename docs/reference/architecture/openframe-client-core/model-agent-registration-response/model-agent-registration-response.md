# Model Agent Registration Response

## Overview

The Model Agent Registration Response module defines the deserialization model returned when the OpenFrame client registers an agent with the service. It is a small Rust data contract in the upstream OpenFrame client library and is consumed at runtime by this repository's OpenFrame client.

The model contains the three values required to identify the registered machine and authenticate subsequent client requests:

- `machineId`: the server-assigned or server-confirmed machine identifier.
- `clientId`: the client credential identifier.
- `clientSecret`: the client credential secret.

The type is intentionally limited to transport representation. It does not perform registration, persist credentials, refresh tokens, validate server responses, or manage client lifecycle state.

## Source And Ownership

The implementation is supplied by the `openframe_agent_lib` artifact from the OpenFrame OSS Library. This repository consumes the corresponding OpenFrame client functionality through the pinned `com.openframe.oss:openframe-client-core` ecosystem dependency at version `7.0.11`.

Source file: [agent_registration_response.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/models/agent_registration_response.rs)

The module is located at the following Rust path:

```text
openframe_oss_lib::clients::openframe_client::src::models::agent_registration_response::AgentRegistrationResponse
```

## Role In The Client Architecture

The response model sits between the registration transport layer and the services that retain or use registration credentials. The registration client performs the remote operation, while the registration service coordinates the operation with configuration and authentication services.

```mermaid
flowchart LR
    RegistrationClient["Registration Client"] -->|"Deserializes response"| ResponseModel["Agent Registration Response"]
    ResponseModel --> RegistrationService["Agent Registration Service"]
    RegistrationService --> ConfigurationService["Agent Configuration Service"]
    ConfigurationService --> PersistedState["Persisted Registration Data"]
    ResponseModel --> AuthService["Agent Auth Service"]
```

The module itself is passive. Its responsibilities end after Serde has converted a valid JSON object into an `AgentRegistrationResponse` value.

## Data Contract

The Rust definition is equivalent to the following shape:

```rust
use serde::Deserialize;

#[derive(Debug, Deserialize)]
#[serde(rename_all = "camelCase")]
pub struct AgentRegistrationResponse {
    pub machine_id: String,
    pub client_id: String,
    pub client_secret: String,
}
```

### Field Reference

| Rust field | Wire field | Type | Meaning |
| --- | --- | --- | --- |
| `machine_id` | `machineId` | `String` | Identifier associated with the registered machine. |
| `client_id` | `clientId` | `String` | Identifier used with the client credential pair. |
| `client_secret` | `clientSecret` | `String` | Secret used to authenticate the client credential pair. |

All three fields are required because they are non-optional `String` values. A response that omits one of them, supplies a non-string value, or uses incompatible field names cannot be deserialized into this type without preprocessing or a different contract.

## Serialization Naming Convention

The Rust fields use snake case, but the `rename_all = "camelCase"` attribute defines the external JSON naming convention. Consequently, the expected response uses `machineId`, `clientId`, and `clientSecret`, not `machine_id`, `client_id`, and `client_secret`.

A representative payload is:

```json
{
  "machineId": "machine-7f2c",
  "clientId": "client-42",
  "clientSecret": "secret-value"
}
```

The exact identifier and secret values are service-generated and are not defined by this module. The example is illustrative only.

## Registration Response Flow

The normal conceptual flow is a request to register an agent, followed by response decoding and credential handling. The model participates only in the response-decoding step.

```mermaid
sequenceDiagram
    participant Client as OpenFrame Client
    participant Registration as Registration Client
    participant Service as Registration Service
    participant Server as Registration API
    participant Config as Configuration Service
    Client->>Service: Start agent registration
    Service->>Registration: Build registration request
    Registration->>Server: Send registration request
    Server-->>Registration: JSON registration response
    Registration->>Registration: Deserialize Agent Registration Response
    Registration-->>Service: Return response model
    Service->>Config: Save machine and client credentials
    Config-->>Client: Registration state available
```

This flow separates protocol concerns from state-management concerns:

1. The registration client communicates with the remote endpoint.
2. Serde maps the camel-case payload to the Rust struct.
3. The registration service decides how to process the decoded values.
4. The configuration service persists or exposes values needed by later authentication.

## Component Interaction

The module's primary relationships are with the registration and configuration portions of the client. The sibling Model Agent Registration Request module represents the outbound registration contract, while the Model Agent Token Response module represents a later authentication result. Those models should not be conflated: this response carries registration credentials, not access or refresh tokens.

```mermaid
flowchart TD
    RequestModel["Model Agent Registration Request"] --> RegistrationEndpoint["Registration Endpoint"]
    RegistrationEndpoint --> ResponseModel["Model Agent Registration Response"]
    ResponseModel --> CredentialStore["Registration Credential State"]
    CredentialStore --> Authentication["Agent Authentication"]
    Authentication --> TokenModel["Model Agent Token Response"]
```

The diagram describes data-contract boundaries rather than direct method calls. The supplied component list identifies the response struct, but does not establish additional methods or a direct call graph inside this module.

## Deserialization Behavior

`AgentRegistrationResponse` derives `serde::Deserialize`, which means callers can decode it with the normal Serde JSON pipeline. The type also derives `Debug`, allowing diagnostic formatting during development or controlled troubleshooting.

The model has no custom deserializer and no explicit defaults. Therefore:

- Field matching follows the camel-case mapping supplied by the struct attribute.
- Missing required fields are deserialization errors.
- Invalid value types are deserialization errors.
- Extra fields are not represented by the struct and are not part of its public contract.
- Successful deserialization does not prove that a credential is valid; it proves only that the payload matches the declared shape.

A minimal decoding example is:

```rust
let response: AgentRegistrationResponse = serde_json::from_str(payload)?;
```

The surrounding registration client remains responsible for transport errors, HTTP status handling, authentication of the registration request, and mapping failures into its own error model.

## Credential Handling Considerations

`client_secret` is sensitive credential material. Consumers should treat it as a secret from the moment deserialization succeeds.

Recommended handling boundaries are:

- Do not include `AgentRegistrationResponse` in ordinary logs because its derived `Debug` output includes every field.
- Do not expose the complete value in diagnostic messages or telemetry.
- Persist credentials only through the client configuration service or the established secure storage path.
- Restrict access to the secret to authentication and configuration code that requires it.
- Avoid copying the secret into URLs, command-line arguments, metrics labels, or error strings.
- When troubleshooting, redact `clientSecret` and any derived credential representation.

The struct definition itself does not redact fields. Redaction is therefore a responsibility of callers and logging policy.

## Failure Modes And Recovery

The module exposes no recovery behavior. Failures generally originate at one of the surrounding boundaries:

| Boundary | Possible failure | Responsible area |
| --- | --- | --- |
| Transport | Registration endpoint unavailable or request rejected | Registration client |
| Protocol | Response is not valid JSON or has an unexpected shape | Deserialization and registration client |
| Contract | `machineId`, `clientId`, or `clientSecret` is missing or not a string | Response contract validation |
| Persistence | Credentials cannot be saved securely | Agent configuration service |
| Authentication | Returned credentials are rejected later | Agent authentication service |

A deserialization failure should not be treated as a successful registration. The caller should preserve the original error context while ensuring that any partially processed credential material is not logged or persisted incorrectly.

## Compatibility And Evolution

Because the model uses required fields, adding a new required field would be a compatibility-sensitive change for all producers. A producer may add an unrelated field without changing the fields represented here, but changing the spelling or type of an existing field would require coordinated updates.

When evolving the contract:

1. Confirm the server's wire format remains camel case.
2. Decide whether a new value is required or optional for older servers.
3. Update the Rust field and Serde attributes together.
4. Review all consumers that persist or authenticate with the response.
5. Add or update deserialization tests for complete, incomplete, and malformed payloads.
6. Verify that diagnostics continue to redact the client secret.

## Testing Guidance

Tests for this module should focus on the transport contract rather than registration orchestration. Useful cases include:

- A complete camel-case payload deserializes successfully.
- The decoded `machineId` maps to `machine_id`.
- The decoded `clientId` maps to `client_id`.
- The decoded `clientSecret` maps to `client_secret`.
- Missing required fields fail deserialization.
- Non-string field values fail deserialization.
- A payload using snake-case wire names does not silently replace the documented camel-case contract.
- Debug or error output used by tests does not leak real credential values.

## Summary

Model Agent Registration Response is the typed boundary for the result of agent registration. It defines a required three-field camel-case JSON contract and provides no business logic of its own. The registration client creates the decoded value, the registration service coordinates its use, and the configuration and authentication services manage the resulting credentials. Because the model contains a client secret and derives `Debug`, consumers must apply redaction and secure-storage practices outside the struct itself.
