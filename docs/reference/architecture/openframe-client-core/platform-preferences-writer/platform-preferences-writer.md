# Platform Preferences Writer

The Platform Preferences Writer module translates command-line-style options into preference key-value pairs and, on macOS, writes those preferences for the active console user through the native `defaults` command. On non-macOS targets, the writer is intentionally a successful no-op so callers can use one cross-platform interface without adding platform checks.

The module is implemented in the OpenFrame client library and runs as part of the client delivered by OpenFrame OSS Tenant. Its source is maintained in [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/preferences_writer.rs).

## Purpose and Scope

Platform Preferences Writer has two focused responsibilities:

- Parse CLI arguments into preference pairs with `args_to_pairs`.
- Persist those pairs for a macOS application bundle with `write`.

It does not define preference schemas, validate application-specific keys, discover a bundle identifier, or manage preferences on Windows or Linux. Those concerns remain with the caller and the platform-specific application configuration.

## Module Location and Ownership

| Item | Value |
| --- | --- |
| Library source | `openframe-oss-lib/clients/openframe-client/src/platform/preferences_writer.rs` |
| Rust module | `openframe-oss-lib.clients.openframe-client.src.platform.preferences_writer` |
| Artifact consumed at runtime | `openframe_agent_lib` |
| Primary functions | `args_to_pairs`, `write` |
| Current repository role | Runs as part of the OpenFrame client service |
| macOS preference backend | `launchctl`, `sudo`, and `defaults` |

The repository consumes the OpenFrame OSS Library `openframe_agent_lib` at version `v0.0.5`. The module therefore belongs to the upstream client library, while its behavior is exercised by the client packaged and deployed by OpenFrame OSS Tenant.

## Architecture Overview

The module is a small adapter at the boundary between generic client configuration and operating-system preference storage. Argument normalization is platform-neutral; persistence is compiled conditionally for macOS.

```mermaid
flowchart LR
    Args["CLI argument list"] --> Parse["args_to_pairs"]
    Parse --> Pairs["Preference pairs"]
    Pairs --> Write["write"]
    Write --> Platform{"Target platform?"}
    Platform -->|"macOS"| User["Console user"]
    User --> Launch["launchctl asuser"]
    Launch --> Defaults["defaults write"]
    Launch -->|"failure"| Sudo["sudo -u fallback"]
    Sudo --> Defaults
    Platform -->|"non-macOS"| Noop["Successful no-op"]
```

### Component Responsibilities

| Component | Responsibility | Platform behavior |
| --- | --- | --- |
| `args_to_pairs` | Converts `--key value` and `--flag` forms into pairs | All targets |
| `write` | Applies pairs to an application preference domain | macOS |
| `write` | Preserves a portable call contract without side effects | Non-macOS |
| `get_console_user` | Identifies the logged-in user and UID used for the macOS command | macOS dependency |
| `launchctl` | Runs the preference operation in the console user’s launch context | macOS primary path |
| `defaults` | Writes a key and value for the specified bundle identifier | macOS command |
| `sudo` | Provides the fallback user-context execution path | macOS fallback |

## Argument Normalization

`args_to_pairs` accepts a slice of `String` values and returns borrowed `(&str, &str)` pairs. It scans from left to right and only interprets arguments beginning with `--` as preference keys.

### Supported Forms

| Input form | Result |
| --- | --- |
| `--serverUrl https://example.invalid` | `("serverUrl", "https://example.invalid")` |
| `--devMode` | `("devMode", "1")` |
| `--name value --enabled` | `("name", "value")`, then `("enabled", "1")` |
| `positional --key value` | Ignores `positional`, then emits `("key", "value")` |

A value is consumed only when the next argument exists and does not begin with `--`. Otherwise, the key is treated as a boolean-style flag and receives the string value `"1"`.

### Parsing Flow

```mermaid
flowchart TD
    Start["Read next argument"] --> Prefix{"Starts with --?"}
    Prefix -->|"no"| Skip["Ignore argument"]
    Skip --> More{"More arguments?"}
    Prefix -->|"yes"| Next{"Next argument is a value?"}
    Next -->|"yes"| EmitValue["Emit key and supplied value"]
    EmitValue --> AdvanceTwo["Advance by two"]
    Next -->|"no"| EmitFlag["Emit key with value 1"]
    EmitFlag --> AdvanceOne["Advance by one"]
    AdvanceTwo --> More
    AdvanceOne --> More
    More -->|"yes"| Start
    More -->|"no"| Done["Return pairs"]
```

### Parsing Characteristics

- The leading `--` is removed from each emitted key.
- Non-option arguments are ignored rather than returned as errors.
- A token beginning with `--` always starts a new key, so it cannot be used as a value in the immediately following position.
- The function does not validate duplicate keys, empty keys, URL syntax, or value types.
- Returned references borrow from the input slice and are valid for the lifetime of the input strings.
- An empty argument list produces an empty vector.

## macOS Preference Writing

On macOS, `write` first resolves the active console user through `get_console_user`. If no console user is available, it returns an error with the context `No console user found`.

The function then collects the incoming iterator. This gives it an opportunity to detect an empty preference set before looking up or invoking the external command path for individual entries. An empty set returns successfully without changing the preference domain.

For each `(key, value)` pair, the primary command is equivalent to:

```bash
launchctl asuser CONSOLE_UID sudo -u CONSOLE_USERNAME defaults write BUNDLE_ID KEY VALUE
```

The command is executed without a shell, so the bundle ID, key, and value are passed as discrete process arguments. If the primary command cannot be started, the function returns an error identifying the preference key. If the command starts but exits unsuccessfully, the writer retries with a simpler command:

```bash
sudo -u CONSOLE_USERNAME defaults write BUNDLE_ID KEY VALUE
```

If the fallback also fails, the function returns an error containing the key and fallback process status. Successful writes continue until every pair has been processed.

### macOS Write Sequence

```mermaid
sequenceDiagram
    participant Caller
    participant Writer as Platform Preferences Writer
    participant Session as Console User Resolver
    participant Launch as launchctl
    participant Defaults as defaults
    participant Fallback as sudo

    Caller->>Writer: write(bundle_id, preference pairs)
    Writer->>Session: get_console_user()
    Session-->>Writer: UID and username
    Writer->>Launch: asuser UID sudo -u username defaults write
    Launch->>Defaults: Write one key and value
    alt Primary command succeeds
        Defaults-->>Launch: Success
        Launch-->>Writer: Success
    else Primary command exits unsuccessfully
        Launch-->>Writer: Failure status
        Writer->>Fallback: sudo -u username defaults write
        Fallback->>Defaults: Retry one key and value
        Defaults-->>Fallback: Status
        Fallback-->>Writer: Success or failure
    end
    Writer-->>Caller: Success or contextual error
```

### Ordering and Failure Semantics

- Preferences are written sequentially in iterator order.
- A successful write does not prevent later pairs from being processed.
- A failed primary command is retried once through the fallback path.
- A failed fallback terminates the operation immediately; later pairs are not attempted.
- There is no rollback. If a later pair fails, earlier successful writes remain applied.
- The function returns success only after every pair has succeeded or when there are no pairs.

## Non-macOS Behavior

For targets other than macOS, `write` accepts the same bundle ID and preference iterator but ignores both arguments and returns `Ok(())`. This design keeps the public call shape portable while avoiding an attempt to invoke macOS-specific tools on other operating systems.

The non-macOS implementation does not persist preferences elsewhere. Callers that require Windows or Linux persistence must use a separate platform adapter rather than relying on this function to store values.

## Integration Boundaries

Platform Preferences Writer is most naturally used by client startup, installation, or GUI-related code that receives configuration in CLI form and needs to apply it to a platform application. The module itself has no direct dependency on the broader service, listener, update, or telemetry flows listed in the client module tree.

Its effective integration contract is:

1. The caller owns the argument strings and bundle identifier.
2. `args_to_pairs` produces borrowed key-value pairs.
3. The caller passes those pairs to `write`.
4. On macOS, the active console user must be discoverable and able to run `defaults`.
5. The caller handles any returned error according to its startup or configuration policy.

```mermaid
flowchart TD
    Config["Client or installer configuration"] --> Cli["CLI-style strings"]
    Cli --> Normalize["args_to_pairs"]
    Normalize --> Domain["Application bundle preference domain"]
    Domain --> Persist["write"]
    Persist --> Applied["Preferences applied"]
    Persist --> Error["Contextual error"]
```

## Error Handling and Diagnostics

The implementation uses contextual errors for operational failures:

- Missing console user: the active user cannot be resolved.
- Primary command startup failure: `launchctl` could not be started for a specific key.
- Fallback command startup failure: the fallback `sudo` command could not be started for a specific key.
- Fallback command exit failure: both write paths failed, and the returned error includes the key and process status.

Because `args_to_pairs` intentionally ignores malformed or positional tokens, parsing itself does not report errors. Validation of required options belongs at a higher layer, such as the caller’s configuration or doctor checks.

## Security Considerations

The module crosses a privilege boundary by invoking `sudo` and by selecting a console user. Maintainers should account for the following properties:

- Commands are launched directly with argument arrays rather than through shell interpolation, reducing shell metacharacter interpretation.
- Preference keys and values still reach an external process and should be treated as untrusted configuration at the caller boundary.
- The selected username and UID come from the console-user resolver rather than from CLI input.
- Preference values may contain sensitive data; callers should avoid logging raw pairs.
- The fallback path can alter behavior when the `launchctl asuser` context is unavailable, so failures should remain visible to the caller.

## Operational Constraints

The writer depends on the macOS environment being able to provide:

- A detectable console user.
- The `launchctl` executable for the primary path.
- The `sudo` executable and suitable authorization for both paths.
- The `defaults` executable.
- A valid application bundle identifier.

The module does not check whether the bundle identifier exists before writing. macOS preference-domain behavior and command exit status determine the result.

## Testing Guidance

Tests for this module should cover the pure argument conversion behavior independently from process execution:

- Key-value pairs with one or more values.
- Boolean-style flags receiving `"1"`.
- Positional arguments being ignored.
- Consecutive options, where the next option is not consumed as a value.
- Empty input.
- Duplicate keys and ordering preservation.

Platform-specific tests should verify the observable command policy through an abstraction or controlled test environment rather than modifying a developer’s real preference domain. Important cases include an empty preference iterator, successful primary execution, primary failure followed by successful fallback, and failure of both commands.

## Maintenance Notes

When changing this module, preserve the distinction between parsing and persistence. Changes to CLI syntax should be made in `args_to_pairs`; changes to user-context execution or macOS command fallback should be made in `write`. Any new platform implementation should retain the existing portable function signature and explicitly document whether it persists values or remains a no-op.

The module is part of the OpenFrame OSS Library dependency consumed by OpenFrame OSS Tenant, so changes to the upstream source or artifact version can alter client behavior without requiring a corresponding change in this repository’s service modules.
