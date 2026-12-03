# Platform Preferences Writer

The Platform Preferences Writer module provides a small, platform-aware boundary for translating command-line-style options into preference key-value pairs and persisting those preferences on macOS. It is implemented in the OpenFrame client library and runs as part of the client packaged by OpenFrame OSS Tenant.

The module has two responsibilities:

- `args_to_pairs` parses `--key value` and flag-style `--key` arguments.
- `write` applies the resulting pairs to a macOS application preference domain identified by a bundle ID.

On non-macOS targets, `write` intentionally performs no operation and succeeds. The implementation source is in [OpenFrame OSS Library `preferences_writer.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/preferences_writer.rs).

## Module Role

Platform Preferences Writer is a leaf-style platform utility within the OpenFrame client core. It does not own preference discovery, application lifecycle management, or user-session detection. Instead, it delegates console-user lookup to the client’s platform user-session functionality and delegates persistence to the operating system’s `defaults` command on macOS.

```mermaid
flowchart LR
    ClientConfig["Client Configuration or CLI Input"] --> Args["args_to_pairs"]
    Args --> Pairs["Preference Pairs"]
    Pairs --> Writer["write"]
    Writer --> Session["Console User Lookup"]
    Writer --> Defaults["macOS defaults Command"]
    Defaults --> Domain["Application Preference Domain"]
    Writer --> NoOp["Non-macOS No-Op"]
```

## Public Components

### `args_to_pairs`

`args_to_pairs` accepts a slice of `String` values and returns borrowed key-value pairs as `Vec<(&str, &str)>`.

Its parsing rules are:

1. An argument beginning with `--` is treated as a preference key after removing the leading two hyphens.
2. If the next argument exists and does not begin with `--`, it becomes the key’s value.
3. If the key has no following value, it becomes a flag with the string value `"1"`.
4. Arguments that do not begin with `--` and are not consumed as values are ignored.
5. Parsing proceeds from left to right and consumes a value together with its key.

For example:

```text
Input:  ["--serverUrl", "https://example.invalid", "--devMode"]
Output: [("serverUrl", "https://example.invalid"), ("devMode", "1")]
```

The function does not validate key names, normalize values, reject duplicates, or interpret quoting. Those concerns remain with the caller and with the receiving preference system.

### `write`

`write` accepts a bundle ID and an iterable of string key-value pairs. Its behavior is conditional at compile time:

- On macOS, it finds the active console user and writes each pair to the application’s preference domain.
- On other operating systems, it ignores both arguments and returns success without changing system state.

On macOS, an empty preference collection returns immediately. This avoids console-user lookup and avoids spawning any operating-system commands when there is nothing to write.

## Architecture And Dependencies

The module sits between client-level configuration and macOS user-scoped preferences. Its only direct dependency visible in the implementation is the platform user-session lookup used to obtain the console user’s numeric UID and username. The command execution path uses standard process invocation rather than a shell pipeline.

```mermaid
flowchart TD
    Input["Preference Key-Value Pairs"] --> Empty{"Any Pairs?"}
    Empty -->|"No"| Success["Return Success"]
    Empty -->|"Yes"| Platform{"macOS Build?"}
    Platform -->|"No"| Success
    Platform -->|"Yes"| User["get_console_user"]
    User --> Identity["UID And Username"]
    Identity --> Launchctl["launchctl asuser"]
    Launchctl --> Defaults["defaults write"]
    Defaults --> Result{"Command Succeeded?"}
    Result -->|"Yes"| Next["Process Next Pair"]
    Result -->|"No"| Fallback["sudo defaults write"]
    Fallback --> FallbackResult{"Fallback Succeeded?"}
    FallbackResult -->|"Yes"| Next
    FallbackResult -->|"No"| Error["Return Error"]
    Next --> More{"More Pairs?"}
    More -->|"Yes"| Launchctl
    More -->|"No"| Success
```

### Dependency Boundaries

| Boundary | Responsibility | Platform Preferences Writer’s Use |
|---|---|---|
| Client argument handling | Supplies raw command-line-style arguments | May provide input to `args_to_pairs` |
| Platform user session | Identifies the active desktop user | Supplies the UID and username on macOS |
| `launchctl` | Runs a command in a user launch context | Primary macOS execution path |
| `sudo` | Runs the fallback command as the console user | Secondary execution path |
| `defaults` | Writes application preference values | Persists each key-value pair |
| Non-macOS target | Provides compile-time portability | Receives a successful no-op from `write` |

## Preference Write Flow

The macOS implementation first resolves the console user. If no console user is available, the operation fails before any preference is written. This is important for service or headless contexts where no interactive user session exists.

For each preference pair, the primary command is equivalent to:

```bash
launchctl asuser USER_UID sudo -u USERNAME defaults write BUNDLE_ID KEY VALUE
```

The implementation passes each argument separately to `Command`; it does not construct a shell command string. If the primary command cannot be started, the error is annotated with the affected preference key. If the command starts but exits unsuccessfully, the implementation tries a fallback equivalent to:

```bash
sudo -u USERNAME defaults write BUNDLE_ID KEY VALUE
```

If the fallback also exits unsuccessfully, `write` returns an error identifying the key and fallback status. Earlier successful writes are not rolled back, so a failure partway through a multi-pair operation can leave a partially updated preference domain.

```mermaid
sequenceDiagram
    participant Caller
    participant Writer as Platform Preferences Writer
    participant Session as Console User
    participant Launch as launchctl
    participant Defaults as defaults

    Caller->>Writer: write(bundle_id, preferences)
    Writer->>Session: get_console_user()
    Session-->>Writer: UID and username
    loop For each preference pair
        Writer->>Launch: asuser, sudo, defaults write
        alt Primary command succeeds
            Launch-->>Writer: Success
        else Primary command fails
            Launch-->>Writer: Non-success status
            Writer->>Defaults: sudo defaults write
            alt Fallback succeeds
                Defaults-->>Writer: Success
            else Fallback fails
                Defaults-->>Writer: Failure
                Writer-->>Caller: Error for preference key
            end
        end
    end
    Writer-->>Caller: Success
```

## Argument Conversion Semantics

The parser is intentionally permissive and is best understood as a small adapter rather than a complete command-line parser.

| Input Pattern | Result | Explanation |
|---|---|---|
| `--serverUrl https://example.invalid` | `("serverUrl", "https://example.invalid")` | The next non-option is consumed as the value. |
| `--devMode` | `("devMode", "1")` | A missing value becomes a flag value. |
| `--first one --second two` | Two pairs | Each option consumes its adjacent value. |
| `plain-text` | No pair | Non-option input is skipped. |
| `--first --second` | `("first", "1")`, `("second", "1")` | An option immediately followed by another option is treated as flag-only. |
| `--key` followed by an empty string | `("key", "")` | An empty string does not start with `--`, so it is consumed as a value. |

Because returned slices reference the input strings, the input argument vector must remain alive while the returned pairs are used. The function allocates the result vector but does not allocate new key or value strings.

## Error Handling And Operational Behavior

### Successful Paths

- Empty preferences return success without looking up a user.
- Non-macOS builds return success without performing any write.
- A macOS write succeeds when every pair is accepted by either the primary command or its fallback.

### Failure Paths

- No console user is available: the user lookup error is wrapped with `No console user found`.
- The primary process cannot be started: the error identifies the preference key and indicates that the preference write failed to start.
- Both primary and fallback commands fail: the function returns an error containing the affected key and fallback status.

The module does not provide retries beyond its one fallback attempt, does not report which earlier pairs were already written, and does not expose command output. Callers that need transactional behavior or detailed diagnostics must add that behavior outside this module.

## Platform And Security Considerations

The macOS path deliberately targets the active console user rather than the account running the OpenFrame client process. This allows a service-oriented client to write preferences for the interactive application user.

The implementation invokes `launchctl`, `sudo`, and `defaults` with discrete argument arrays. Values are therefore passed to the process API as arguments rather than interpolated into a shell command. Nevertheless, callers should treat bundle IDs, keys, and values as external input and apply their own validation policy where appropriate.

The operation may require elevated privileges depending on the execution context and the selected user. A missing or unusable console session is an expected failure condition for headless installations, not evidence that the preference key itself is invalid.

## Relationship To The OpenFrame Client

Platform Preferences Writer supports client platform behavior such as applying launch-time or application-specific settings. It is complementary to, rather than a replacement for, the client’s broader configuration, directory, user-session, and service modules:

- Configuration services determine which settings should be applied.
- Argument conversion turns option-shaped input into preference pairs.
- Platform user-session support identifies the interactive account on macOS.
- Platform Preferences Writer persists the pairs in the application preference domain.
- Application startup or update flows observe those preferences later.

The module is part of the `openframe-client-core` library supplied by OpenFrame OSS Library at version `v0.0.5` under the `openframe_agent_lib` artifact, as consumed by OpenFrame OSS Tenant. The repository’s client image packages the resulting client runtime; this utility itself does not define an HTTP endpoint, message subject, database schema, or Kubernetes resource.

## Maintenance Guidance

When changing this module, preserve the following contracts unless the callers are updated together:

- Keep `args_to_pairs`’s borrowed return values valid for the lifetime of the input arguments.
- Preserve the distinction between an option with a value and a flag represented by `"1"`.
- Keep non-macOS compilation behavior successful and side-effect free.
- Avoid changing the console-user targeting behavior without reviewing service and GUI execution contexts.
- Retain per-key error context so failures can be diagnosed when multiple preferences are written.
- Consider partial-write behavior when adding validation, retries, or batching.

## Source Reference

The authoritative implementation is maintained in OpenFrame OSS Library:

- [Platform Preferences Writer source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/preferences_writer.rs)
