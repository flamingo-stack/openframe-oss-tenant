# Models Agent Registration Response

## Overview

The Models Agent Registration Response module defines the deserialization model returned when an OpenFrame client agent registration operation succeeds. It is implemented by the `AgentRegistrationResponse` Rust struct in the OpenFrame OSS Library's client code and is consumed at runtime through the `openframe_agent_lib` artifact.

The model is intentionally small: it carries the machine identity assigned by the platform and the client credentials required for subsequent authenticated client operations. It does not perform registration, persist credentials, validate values, or make network requests.

Source implementation: [agent_registration_response.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/models/agent_registration_response.rs)

## Module Responsibilities

The Models Agent Registration Response module has four responsibilities:

- Represent the registration response as a typed Rust value.
- Deserialize JSON through Serde.
- Map camel-case wire names to Rust's snake-case field names.
- Expose the machine identifier, client identifier, and client secret to the registration flow.

The module has no public constructor or transformation function in the provided implementation. Values are created by Serde when a compatible response payload is deserialized.

## Architecture Overview

The model sits at the boundary between the remote registration API and the client-side registration workflow. The registration transport produces a JSON payload, Serde converts it into `AgentRegistrationResponse`, and a higher-level registration or configuration service can then use the resulting credentials.

```mermaid
flowchart LR
    RegistrationApi["Registration API"] -->|"JSON response"| Serde["Serde deserializer"]
    Serde -->|"typed value"| ResponseModel["AgentRegistrationResponse"]
    ResponseModel --> RegistrationFlow["Agent registration flow"]
    ResponseModel --> ConfigurationFlow["Credential configuration flow"]
```

The model is part of the `openframe-client-core` model layer supplied by the OpenFrame OSS Library. In this repository, the corresponding client runtime is assembled from the pinned `openframe_agent_lib` dependency.

## Data Model

`AgentRegistrationResponse` is a public Rust struct with three public `String` fields:

| Rust field | Wire field | Meaning | Representation |
| --- | --- | --- | --- |
| `machine_id` | `machineId` | Identifier assigned to the registered machine | String |
| `client_id` | `clientId` | Identifier for the registered client credentials | String |
| `client_secret` | `clientSecret` | Secret paired with the client identifier | String |

The struct derives `Debug` and `Deserialize`. `Debug` supports diagnostic formatting, while `Deserialize` enables conversion from supported Serde input formats. The provided implementation does not derive `Serialize`, so this type is documented as a response model rather than a request model.

## Wire Format

Because the struct uses `#[serde(rename_all = "camelCase")]`, the expected JSON property names are camel case even though the Rust fields use snake case.

```json
{
  "machineId": "machine-123",
  "clientId": "client-456",
  "clientSecret": "secret-value"
}
```

All three fields are non-optional `String` values. A payload that omits one of the required properties, uses an incompatible value type, or uses a property name that does not resolve to one of the camel-case fields will fail deserialization under the normal Serde behavior.

## Deserialization Flow

```mermaid
sequenceDiagram
    participant Api as Registration API
    participant Client as Client registration code
    participant Serde as Serde
    participant Model as Response model
    Api-->>Client: Registration JSON
    Client->>Serde: Deserialize response body
    Serde->>Model: Populate machineId, clientId, clientSecret
    Model-->>Client: AgentRegistrationResponse
    Client->>Client: Continue credential handling
```

The model does not determine whether registration succeeded. That decision belongs to the transport and registration workflow. The model represents the successful response shape once the caller has received a payload suitable for deserialization.

## Component Relationships

The module is closely related to the client registration and configuration portions of the client runtime:

- A registration client or registration service is expected to receive the response from the remote registration operation.
- The response model supplies the machine and client credential values needed by subsequent client setup.
- A configuration service may persist or expose those values, but persistence is outside this module.
- An authentication client may later use the resulting client credentials, but authentication behavior is outside this module.

These relationships are architectural boundaries rather than additional behavior implemented by `AgentRegistrationResponse`.

```mermaid
flowchart TD
    RegistrationRequest["Registration request"] --> RegistrationService["Registration workflow"]
    RegistrationService --> RegistrationResponse["AgentRegistrationResponse"]
    RegistrationResponse --> MachineIdentity["machineId"]
    RegistrationResponse --> ClientIdentity["clientId"]
    RegistrationResponse --> ClientSecret["clientSecret"]
    MachineIdentity --> Configuration["Client configuration"]
    ClientIdentity --> Authentication["Future authentication"]
    ClientSecret --> Authentication
```

## Field Semantics

### Machine Identifier

`machine_id` contains the platform-assigned identity of the machine being registered. It is represented as a `String` and is exposed publicly for downstream registration and configuration logic.

### Client Identifier

`client_id` identifies the client credential pair returned by registration. It is distinct from `machine_id`: the former identifies credentials, while the latter identifies the registered machine.

### Client Secret

`client_secret` contains the secret associated with `client_id`. Because it is credential material, callers should avoid logging it or including it in diagnostic output. The model itself derives `Debug`, so callers must take care when formatting the value for logs or error reports.

## Error Boundaries

The model defines the expected successful response shape but does not define custom error handling. Deserialization failures can arise when:

- `machineId`, `clientId`, or `clientSecret` is absent.
- A property has a value that cannot be converted to a `String`.
- The payload uses incompatible field names or structure.
- The response body is malformed before Serde processes it.

Callers are responsible for deciding whether to retry registration, report a protocol error, quarantine invalid configuration, or stop the client. No retry, redaction, validation, or fallback behavior is present in the provided file.

## Security Considerations

The model contains a client secret and should be handled as sensitive data:

- Do not emit the complete struct through debug logging in production paths.
- Do not expose `client_secret` in telemetry, user-facing errors, or support bundles.
- Persist the secret only through the client configuration mechanism intended for protected registration data.
- Apply transport and storage protections in the layers that receive or retain the model.

These safeguards are caller responsibilities because the struct is a plain data model and does not implement redaction or secure storage.

## Runtime Dependencies

The source file has one direct code dependency:

- `serde::Deserialize`, used to derive response deserialization.

At the repository level, the client runtime consumes the `openframe_agent_lib` Cargo artifact from the OpenFrame OSS Library. The module itself has no dependency on HTTP, NATS, databases, filesystem storage, or platform-specific APIs.

## Processing Invariants

The implementation establishes the following invariants after successful deserialization:

1. A response value contains all three declared fields.
2. Each field is represented as a Rust `String`.
3. The source payload's camel-case names map to snake-case Rust fields.
4. The value is a response representation, not a request builder or serializer contract.

The implementation does not establish semantic invariants such as whether an identifier is globally unique, whether a secret is non-empty, or whether the credentials are currently valid. Those checks, if required, belong to the registration or authentication layers.

## Testing Guidance

Tests for this module should focus on the serialization boundary and credential safety:

- Deserialize a valid camel-case payload and assert all three field values.
- Verify that missing required properties produce an error.
- Verify that incompatible property types produce an error.
- Verify that snake-case wire names are not silently substituted for the documented camel-case names.
- Ensure diagnostic and telemetry paths do not expose `client_secret`.

The provided source contains no tests, custom validation, or redacted debug implementation. Integration tests should exercise the registration workflow separately from this data model so transport, persistence, and authentication failures remain distinguishable.

## Summary

Models Agent Registration Response is the typed response boundary for successful agent registration. Its `AgentRegistrationResponse` struct uses Serde's camel-case mapping to decode `machineId`, `clientId`, and `clientSecret` into public Rust fields. The module is deliberately limited to data representation; registration orchestration, credential persistence, authentication, error handling, and secret protection remain responsibilities of the surrounding client services.
