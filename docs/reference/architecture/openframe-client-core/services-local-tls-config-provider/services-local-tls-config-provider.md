# Services Local Tls Config Provider

## Overview

The Services Local Tls Config Provider module creates a Rustls client configuration for development connections that use a locally generated certificate authority, such as a `mkcert` CA. It belongs to the OpenFrame client implementation supplied by the OpenFrame OSS Library and is consumed at runtime by this repository's OpenFrame client.

The module is intentionally narrow:

1. It reads the local CA certificate path from the initial configuration.
2. It validates that the configured file exists.
3. It parses the PEM-encoded certificate or certificates.
4. It adds the certificates to a new Rustls root store.
5. It returns a client configuration with root certificate validation and no client-certificate authentication.

The implementation is defined in the upstream source file [local_tls_config_provider.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/services/local_tls_config_provider.rs).

## Role In The OpenFrame Client

The provider is an adapter between persisted initial configuration and the TLS stack used by the OpenFrame client. It does not discover certificates, generate certificates, write configuration, establish a network connection, or perform authentication itself. Those responsibilities remain with the surrounding client services and connection code.

The module runs from the `openframe_agent_lib` implementation supplied by the OpenFrame OSS Library, pinned by this repository at version `v0.0.5`. The tenant repository packages and runs that client as part of its service deployment.

```mermaid
flowchart LR
    Config["Initial Configuration"] --> Provider["Local Tls Config Provider"]
    Provider --> Path["Configured CA Path"]
    Path --> Pem["PEM Certificate File"]
    Pem --> Store["Rustls Root Certificate Store"]
    Store --> ClientConfig["Rustls Client Configuration"]
    ClientConfig --> Client["Development Client Connection"]
```

## Architecture

### Main Components

| Component | Responsibility |
|---|---|
| `LocalTlsConfigProvider` | Holds an `InitialConfigurationService` and coordinates local TLS configuration creation. |
| `LocalTlsConfigProvider::new` | Constructs a provider from an existing initial-configuration service. |
| `LocalTlsConfigProvider::create_tls_config` | Resolves, reads, parses, and trusts the configured local CA certificate. |
| `LocalTlsConfigProvider::get_certificate_path` | Reads and validates `local_ca_cert_path` from persisted initial configuration. |
| `InitialConfigurationService` | Supplies the configured local CA certificate path through `get_local_ca_cert_path`. |
| `ClientConfig` | Rustls client configuration returned to the caller. |
| `RootCertStore` | In-memory trust store populated from the PEM certificates. |

`get_certificate_path` is a private helper rather than a public module component, but it is central to the provider's validation and error behavior.

### Dependency Boundary

The provider depends on the following implementation-level facilities:

- The client's `InitialConfigurationService` for persisted configuration access.
- `async_nats::rustls::ClientConfig` and `RootCertStore` for the TLS configuration model used by the client.
- `rustls_pemfile` for PEM certificate parsing.
- The standard filesystem and path APIs for reading and validating the certificate file.
- `anyhow` for contextual error propagation.
- `tracing` for operational log messages.

It does not depend on a private key, a client certificate, a network socket, NATS connection state, or an authentication token.

## Public API

### `LocalTlsConfigProvider::new`

```rust
pub fn new(initial_configuration_service: InitialConfigurationService) -> Self
```

Constructs a provider and stores the supplied initial-configuration service. Construction performs no filesystem access and does not validate the configured certificate path. Validation is deferred until `create_tls_config` is called.

### `LocalTlsConfigProvider::create_tls_config`

```rust
pub fn create_tls_config(&self) -> anyhow::Result<ClientConfig>
```

Builds a client-side Rustls configuration using the configured local CA certificate. The returned configuration:

- Starts with an empty root certificate store.
- Adds every certificate parsed from the configured PEM file.
- Uses the populated store for server certificate validation.
- Enables no client authentication through `with_no_client_auth`.

The method returns an error instead of an incomplete configuration if the path is missing, the file cannot be read, the PEM cannot be parsed, or a certificate cannot be added to the root store.

## Processing Flow

The complete operation is synchronous and runs in the caller's context. No background task or retry loop is created by this module.

```mermaid
flowchart TD
    Start["create_tls_config called"] --> Resolve["Read local CA path from initial configuration"]
    Resolve --> Empty{{"Path configured?"}}
    Empty -->|"No"| Missing["Return missing-path error"]
    Empty -->|"Yes"| Exists{{"Certificate file exists?"}}
    Exists -->|"No"| NotFound["Return non-existent-file error"]
    Exists -->|"Yes"| Read["Read certificate file"]
    Read --> ReadOk{{"File read successfully?"}}
    ReadOk -->|"No"| ReadError["Return contextual read error"]
    ReadOk -->|"Yes"| Parse["Parse PEM certificates"]
    Parse --> ParseOk{{"PEM parsed successfully?"}}
    ParseOk -->|"No"| ParseError["Return contextual parse error"]
    ParseOk -->|"Yes"| Add["Add certificates to root store"]
    Add --> AddOk{{"All certificates accepted?"}}
    AddOk -->|"No"| AddError["Return root-store error"]
    AddOk -->|"Yes"| Build["Build client config without client auth"]
    Build --> Done["Return ClientConfig"]
```

## Certificate Resolution

`get_certificate_path` obtains the path by calling `InitialConfigurationService::get_local_ca_cert_path`. It applies two explicit checks:

1. An empty string is rejected with an error stating that `local_ca_cert_path` is not set in the initial configuration.
2. A non-empty path is converted to a `PathBuf` and checked with `exists`. A path that does not identify an existing file is rejected with an error containing the configured value.

The method logs the resolution process and the selected path. The provider does not canonicalize the path, verify that it is a regular file, inspect its extension, or create a fallback path. Consequently, filesystem and parser behavior remains the source of truth after the existence check.

## TLS Configuration Construction

After the path is validated, `create_tls_config` performs the following steps:

1. Reads the entire certificate file with `fs::read`.
2. Wraps the bytes in an in-memory `Cursor`.
3. Uses `rustls_pemfile::certs` to parse one or more PEM certificates.
4. Creates an empty `RootCertStore`.
5. Adds each parsed certificate to the store.
6. Builds a `ClientConfig` with the populated store and no client authentication.

This means the configured file can contain multiple PEM certificates, and all successfully parsed certificates are considered for server trust. The provider does not add platform roots or the default public certificate authorities to this store; it constructs the store from the configured file alone.

## Error Behavior

Errors are returned as `anyhow::Result` values and preserve operation-specific context:

| Condition | Resulting behavior |
|---|---|
| `local_ca_cert_path` is empty | Returns an error that the path is not set. |
| Configured path does not exist | Returns an error identifying the non-existent path. |
| File read fails | Returns an error indicating that the CA certificate could not be read, including the path. |
| PEM parsing fails | Returns an error indicating that the certificate could not be parsed. |
| A certificate cannot be added to the root store | Returns an error indicating that the CA certificate could not be added. |

The method does not silently fall back to system trust, skip malformed certificates, or return a partially populated configuration. A failure in any certificate-addition step aborts configuration creation.

## Operational Logging

The provider emits informational messages for the major resolution and construction steps:

- Beginning development TLS configuration creation.
- The certificate path selected for use.
- Beginning resolution of the development CA path.
- The path read from initial configuration.

These messages describe paths and control flow. The implementation does not log certificate contents or private key material. Because the provider uses `info`-level logging, deployment logging configuration determines whether these messages are visible.

## Security Model

The module establishes trust for a local development CA; it does not disable certificate verification. The resulting configuration still uses a root certificate store, but the store is explicitly populated from the configured local CA file.

The configuration uses `with_no_client_auth`, so the client does not present a client certificate as part of the TLS handshake. Server-side authentication, application authentication, and authorization are outside this module's scope.

Operators should therefore treat `local_ca_cert_path` as security-sensitive configuration. Pointing it at an unintended certificate authority can cause the client to trust servers issued by that authority. The implementation itself does not impose ownership, permissions, or content-policy checks on the file beyond existence, readability, and certificate parsing.

## Lifecycle And Usage Pattern

A typical lifecycle is:

```mermaid
sequenceDiagram
    participant Service as "Client Service"
    participant Provider as "Local Tls Config Provider"
    participant Initial as "Initial Configuration Service"
    participant File as "Local CA File"
    participant Rustls as "Rustls"
    Service->>Provider: Construct with InitialConfigurationService
    Service->>Provider: create_tls_config()
    Provider->>Initial: get_local_ca_cert_path()
    Initial-->>Provider: local_ca_cert_path
    Provider->>File: Read PEM certificate bytes
    File-->>Provider: Certificate data
    Provider->>Rustls: Populate RootCertStore
    Rustls-->>Provider: ClientConfig without client auth
    Provider-->>Service: Return ClientConfig or error
```

Construction can occur before local configuration is complete because `new` does not resolve the path. Callers must invoke `create_tls_config` only when the initial configuration is expected to contain a valid local CA path.

## Integration Considerations

### Configuration Prerequisites

Before invoking `create_tls_config`, the surrounding client must have a persisted initial configuration with a non-empty `local_ca_cert_path`. The referenced file must exist and contain certificates in a PEM format accepted by `rustls_pemfile`.

### Connection Ownership

The provider returns configuration but does not apply it to a connection. The caller is responsible for passing the returned `ClientConfig` to the relevant client or transport construction path. Connection retries, endpoint selection, and runtime reconnection are not implemented here.

### Environment Scope

The log messages identify this as a development TLS path. The module should therefore be used where a local CA is intentionally configured, rather than as a general replacement for production trust-store management. Production behavior depends on which caller selects this provider and how that caller supplies its certificate configuration.

## Testing And Diagnostics Guidance

When diagnosing a failure, check the following in order:

1. Confirm that initial configuration is readable by `InitialConfigurationService`.
2. Confirm that `local_ca_cert_path` is non-empty.
3. Confirm that the process can access the path and that the path exists in the process's filesystem namespace.
4. Confirm that the file contains PEM-encoded certificates rather than a private key or a binary certificate format.
5. Confirm that every certificate can be accepted by the Rustls root store.
6. Confirm that the caller uses the returned `ClientConfig` for the intended development connection.

The module's logs identify the selected path, while the returned error context identifies the failing phase. No retry or repair behavior is performed automatically, so remediation belongs to the caller or deployment configuration.

## Summary

Services Local Tls Config Provider is a small, fail-fast TLS configuration boundary for OpenFrame client development connections. It converts a persisted local CA path into a Rustls `ClientConfig`, trusts only certificates loaded from that file, and deliberately omits client-certificate authentication. Its primary dependencies are `InitialConfigurationService`, filesystem access, PEM parsing, and Rustls; network connection management and application authentication remain outside the module.
