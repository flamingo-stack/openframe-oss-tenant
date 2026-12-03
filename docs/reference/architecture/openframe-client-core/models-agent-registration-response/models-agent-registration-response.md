# Models Agent Registration Response

The Models Agent Registration Response module defines the deserialization model returned when an OpenFrame client successfully registers an agent. It is a small Rust data-transfer object with three server-issued identifiers and credentials: the machine identifier, client identifier, and client secret.

The model is implemented in the OpenFrame OSS Library's `openframe-client` crate and is consumed at runtime by this repository's client application through the `openframe_agent_lib` artifact. Its source is [agent_registration_response.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/models/agent_registration_response.rs).

## Purpose And Scope

`AgentRegistrationResponse` is the response-side contract for agent registration. It provides a strongly typed representation of the JSON returned by the registration endpoint so that registration services can persist or forward the resulting identity and credentials.

The module deliberately contains no business logic, network handling, persistence, validation methods, or credential-generation logic. Those responsibilities belong to the registration client and registration services around it. The model's responsibility is limited to:

- Representing the registration response in Rust.
- Mapping camel-case wire fields to Rust's snake-case field names.
- Supporting Serde deserialization from a response payload.
- Providing debug formatting through the derived `Debug` implementation.

## Module Context

The model sits in the client model layer. A typical registration flow connects the registration client, registration service, configuration service, and authentication service around this response object.

```mermaid
flowchart LR
    RegistrationClient["Registration Client"] -->|"HTTP response JSON"| ResponseModel["Agent Registration Response"]
    ResponseModel -->|"machine identity and credentials"| RegistrationService["Agent Registration Service"]
    RegistrationService -->|"persist registration data"| ConfigurationService["Agent Configuration Service"]
    ConfigurationService -->|"credentials for later authentication"| AuthService["Agent Auth Service"]
```

The surrounding components are identified in the module tree as follows:

- **Registration Client** performs registration requests and receives the server response.
- **Agent Registration Service** coordinates registration and reads or writes persisted registration credentials.
- **Agent Configuration Service** exposes machine, client, refresh-token, and registration-credential configuration operations.
- **Agent Auth Service** uses the resulting registration state during initial authentication or reauthentication.

Only `AgentRegistrationResponse` is implemented by this module. The surrounding services are consumers in the broader OpenFrame client architecture, not additional definitions in this file.

## Data Model

The model contains three required `String` fields:

| Rust Field | Wire Field | Meaning | Required |
| --- | --- | --- | --- |
| `machine_id` | `machineId` | Server-assigned or server-recognized identity of the enrolled machine | Yes |
| `client_id` | `clientId` | Client identifier used by subsequent client authentication flows | Yes |
| `client_secret` | `clientSecret` | Client credential returned for authenticated client operations | Yes |

Because every field is non-optional, a successfully deserialized response must contain all three values in a form accepted by Serde as a string. The model does not define defaults or fallback behavior.

## Rust Definition

The implementation derives `Debug` and `Deserialize` and applies a type-level camel-case naming policy:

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

### Serialization Naming Contract

The `rename_all = "camelCase"` attribute maps Rust field names to the names used by the registration API. In particular, `client_secret` is read from `clientSecret`, not `client_secret`.

The source derives `Deserialize`, but not `Serialize`. This is an input model for server responses rather than an outbound request model. Code that needs to send registration data uses a separate request model or client-specific request representation.

## Response Shape

A compatible JSON response has the following shape:

```json
{
  "machineId": "machine-123",
  "clientId": "client-456",
  "clientSecret": "secret-value"
}
```

The example illustrates the wire naming only. The model does not document a particular identifier format, length, prefix, or secret encoding; those properties are controlled by the registration service that produces the response.

## Deserialization Flow

The response model is populated after the registration client receives an HTTP response. Serde applies the camel-case mapping while constructing the Rust value.

```mermaid
flowchart TD
    Receive["Receive registration response"] --> Parse["Deserialize JSON with Serde"]
    Parse --> Names["Map camelCase fields"]
    Names --> Required["Require three string fields"]
    Required --> Model["Construct AgentRegistrationResponse"]
    Model --> Consume["Registration workflow consumes credentials"]
    Parse -->|"invalid JSON or missing or invalid field"| Error["Deserialization error"]
```

The model itself does not classify errors or retry registration. A deserialization failure is returned to the caller responsible for handling the registration operation.

## Component Interaction

The response participates in the registration boundary as a value object:

```mermaid
sequenceDiagram
    participant Client as Registration Client
    participant Model as Response Model
    participant Service as Registration Service
    participant Config as Configuration Service
    Client->>Service: Return registration HTTP result
    Service->>Model: Deserialize response payload
    Model-->>Service: AgentRegistrationResponse
    Service->>Config: Save machine and client registration data
    Config-->>Service: Persisted registration state
```

This interaction describes the architectural role of the model. The source file defines no methods, constructor, persistence operation, or HTTP call; those steps are performed by the surrounding client and service components.

## Lifecycle And Data Handling

The response is most relevant during initial enrollment and credential setup:

1. The client sends a registration request through its registration client.
2. The server returns the machine identity, client identifier, and client secret.
3. Serde converts the camel-case payload into `AgentRegistrationResponse`.
4. The registration service interprets the model and passes registration data to configuration management.
5. Later authentication and client operations use the persisted registration state rather than reconstructing this response.

```mermaid
stateDiagram-v2
    [*] --> AwaitingResponse
    AwaitingResponse --> Deserializing: Registration response received
    Deserializing --> RegistrationDataReady: All fields decoded
    Deserializing --> RegistrationFailed: Payload invalid or incomplete
    RegistrationDataReady --> Persisted: Configuration service stores data
    Persisted --> AvailableForAuthentication
    RegistrationFailed --> [*]
    AvailableForAuthentication --> [*]
```

The model does not retain state beyond its field values and does not define a lifecycle transition of its own.

## Error And Compatibility Considerations

### Missing Fields

All three fields are required by the Rust type. A payload that omits `machineId`, `clientId`, or `clientSecret` cannot be fully deserialized into the model without external defaults or preprocessing.

### Wrong Field Names

The expected wire names are camel case. A producer returning snake-case names is not equivalent to the documented contract unless another layer normalizes the payload before deserialization.

### Wrong Value Types

Each field is a `String`. Numeric, object, array, or null values are not represented by this model's declared type and may cause deserialization to fail.

### Secret Exposure

`client_secret` is publicly readable and the struct derives `Debug`. Callers should treat instances and debug output as sensitive. The model does not redact the secret, implement secure clearing, or control logging. Logging policy belongs to the registration and authentication layers.

## Relationship To Nearby Models

The module tree places this model next to related registration and authentication models:

- **Models Agent Registration** represents the registration request side of the exchange.
- **Models Agent Token Response** represents token data returned by authentication or token operations.
- **Services Agent Registration** coordinates registration and persisted credentials.
- **Services Agent Configuration** stores and retrieves registration data and tokens.
- **Services Agent Auth** performs initial authentication and reauthentication.

These relationships explain how the response fits into the client, but they are not duplicated here because their implementations belong to their respective modules.

## Maintenance Guidance

When changing this model, preserve the external registration contract unless the server API is intentionally versioned at the same time. In particular:

- Keep the camel-case mapping aligned with the API payload.
- Treat additions as compatibility changes because consumers may expect the current response shape.
- Consider whether a newly added field should be optional before making it required.
- Avoid logging complete values because `client_secret` is credential material.
- Update the surrounding registration and configuration flows if field semantics change.

## Summary

Models Agent Registration Response is the typed boundary between the registration API response and the OpenFrame client registration workflow. Its single public type, `AgentRegistrationResponse`, decodes the required `machineId`, `clientId`, and `clientSecret` fields into Rust's `machine_id`, `client_id`, and `client_secret` fields. The implementation is intentionally minimal: Serde performs mapping and deserialization, while registration, persistence, authentication, error handling, and secret protection remain responsibilities of surrounding components.
