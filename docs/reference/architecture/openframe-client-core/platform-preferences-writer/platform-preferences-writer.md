# Platform Preferences Writer

The Platform Preferences Writer module provides a small, cross-platform boundary for translating command-line-style options into preference key-value pairs and, on macOS, persisting those preferences for the currently logged-in console user. It is part of the OpenFrame Client runtime supplied by the OpenFrame OSS Library artifact `openframe_agent_lib`.

The module exposes two operations:

- `args_to_pairs` parses `--key value` and flag-style `--key` arguments.
- `write` persists the resulting pairs through macOS preference commands, while intentionally doing nothing on other operating systems.

Source implementation: [Platform Preferences Writer source](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/platform/preferences_writer.rs)

## Purpose And Scope

Platform Preferences Writer isolates operating-system-specific preference persistence from callers. Callers can prepare a consistent list of string pairs without branching on the target operating system. Compilation selects the implementation of `write`:

- On macOS, the module locates the console user and invokes the macOS `defaults` command in that user's session.
- On non-macOS targets, `write` returns success without changing system state.
- Argument conversion is available on every target because `args_to_pairs` has no operating-system-specific implementation.

The module does not define a preference schema, validate bundle identifiers, validate preference keys, or interpret value types. Values remain strings and are passed to the platform command as supplied.

## Architecture Overview

```mermaid
flowchart LR
    Args["CLI-style arguments"] --> Parser["args_to_pairs"]
    Parser --> Pairs["Preference pairs"]
    Bundle["Bundle identifier"] --> Writer["write"]
    Pairs --> Writer
    Writer --> Platform{"Target operating system?"}
    Platform -->|"macOS"| User["Console user"]
    User --> Launchctl["launchctl asuser"]
    Launchctl --> Defaults["defaults write"]
    Launchctl -->|"Failure"| Sudo["sudo -u fallback"]
    Sudo --> Defaults
    Platform -->|"Non-macOS"| Noop["Successful no-op"]
```

The parser and writer are separate stages. This lets a caller reuse the parsed representation, skip persistence when no preferences are present, and keep platform behavior behind one function boundary.

## Public Components

### `args_to_pairs`

`args_to_pairs(args: &[String]) -> Vec<(&str, &str)>` scans an argument slice from left to right and returns borrowed string slices into the original arguments.

Parsing behavior:

| Input pattern | Result |
| --- | --- |
| `--serverUrl https://example.invalid` | `("serverUrl", "https://example.invalid")` |
| `--devMode` | `("devMode", "1")` |
| `--first one --second two` | Two ordered pairs, one for each option |
| `positional --flag` | The positional argument is ignored, and `flag` becomes `"1"` |
| `--key --next` | `key` becomes `"1"`; `next` is parsed independently |
| `value` | The non-option argument is ignored |

The parser recognizes an option only when the argument begins with `--`. It removes exactly that prefix. A following argument is treated as the value only when it exists and does not itself begin with `--`; otherwise, the option receives the string value `"1"`.

The function does not:

- reject malformed or duplicate options;
- support short options such as `-v`;
- split `--key=value` syntax;
- preserve positional arguments;
- allocate new key or value strings in the returned pairs.

Because the result borrows from `args`, the argument vector must remain alive while the pairs are used.

### `write`

`write(bundle_id, prefs)` accepts a bundle identifier and any iterable of borrowed key-value pairs. Its behavior is target-specific.

On macOS, the function:

1. Resolves the current console user through `get_console_user`.
2. Returns success immediately when the preference iterator produces no pairs.
3. Writes each pair with `launchctl asuser`, `sudo`, and `defaults write`.
4. If the `launchctl` command exits unsuccessfully, retries the same write through a direct `sudo -u` invocation.
5. Returns an error if command construction or execution fails, or if both the primary and fallback commands fail.

On non-macOS targets, the function ignores both arguments and returns `Ok(())`. This makes callers portable, but it also means successful completion on those targets does not indicate that preferences were persisted.

## macOS Write Flow

```mermaid
sequenceDiagram
    participant Caller
    participant Writer as Platform Preferences Writer
    participant Session as Console User Resolver
    participant Launch as launchctl
    participant Defaults as defaults
    participant Fallback as sudo

    Caller->>Writer: write(bundle_id, preferences)
    Writer->>Session: get_console_user()
    Session-->>Writer: UID and username
    alt no preferences
        Writer-->>Caller: Ok
    else preferences exist
        loop each key-value pair
            Writer->>Launch: asuser UID sudo -u username defaults write
            alt primary command succeeds
                Launch->>Defaults: write preference
                Defaults-->>Launch: success
            else primary command fails
                Launch-->>Writer: unsuccessful status
                Writer->>Fallback: sudo -u username defaults write
                Fallback->>Defaults: write preference
                alt fallback succeeds
                    Defaults-->>Fallback: success
                else fallback fails
                    Fallback-->>Writer: unsuccessful status
                    Writer-->>Caller: error
                end
            end
        end
        Writer-->>Caller: Ok
    end
```

The primary command explicitly enters the console user's launch session before invoking `defaults`. The fallback omits `launchctl asuser` and runs `defaults` directly as the console user. The fallback is attempted per preference, so a failed primary write does not immediately abort if the direct command succeeds.

## Data And Control Flow

```mermaid
flowchart TD
    Start["Argument slice"] --> Scan["Scan from left to right"]
    Scan --> Option{"Argument starts with --?"}
    Option -->|"No"| Advance["Advance by one"]
    Advance --> Scan
    Option -->|"Yes"| Value{"Next argument is a value?"}
    Value -->|"Yes"| Pair["Emit key and supplied value"]
    Value -->|"No"| Flag["Emit key and value 1"]
    Pair --> Continue["Advance past key and value"]
    Flag --> ContinueOne["Advance past key"]
    Continue --> Scan
    ContinueOne --> Scan
    Scan --> Finish["Return ordered pairs"]
```

When the pairs reach `write`, the iterable is collected into a vector before any command is executed. This has two observable effects:

- An empty input can be detected before command execution.
- The input is stabilized for iteration, so each pair is processed once in the collected order.

## Dependency Relationships

The module has a deliberately narrow dependency surface:

| Dependency | Role | Availability |
| --- | --- | --- |
| `anyhow` | Adds context and constructs errors on macOS | macOS write implementation |
| `std::process::Command` | Starts `launchctl`, `sudo`, and `defaults` | macOS write implementation |
| `get_console_user` | Supplies the console user's UID and username | macOS write implementation |
| macOS `launchctl` | Runs the preference write inside the user's launch session | Runtime dependency on macOS |
| macOS `defaults` | Stores the preference under the specified bundle identifier | Runtime dependency on macOS |
| `sudo` | Runs the write as the console user and provides the fallback path | Runtime dependency on macOS |

The `get_console_user` dependency belongs to the client's platform user-session functionality. Platform Preferences Writer consumes its user identity; it does not discover or manage sessions itself.

## Error Handling

The macOS implementation reports errors at the point where they occur:

- If no console user is available, the error is annotated as `No console user found`.
- If starting the primary command fails, the error identifies the preference key being written.
- If starting the fallback command fails, the error likewise identifies the key.
- If both commands run but return failure statuses, the function returns an error containing the key and fallback status.

A successful write of one pair does not provide transactional guarantees for later pairs. If a later pair fails, earlier pairs may already have been persisted. Callers that require all-or-nothing behavior must provide their own rollback or reconciliation strategy.

## Operational Considerations

### User Context

Preference writes are performed for the resolved console user rather than for the service account that may be running the OpenFrame Client. This is important for GUI applications and per-user macOS preferences. If no console user can be resolved, the operation fails on macOS.

### Empty Preference Sets

An empty preference iterable returns success on macOS without resolving a console user or invoking a subprocess. On non-macOS targets, all calls are successful no-ops regardless of whether the input is empty.

### Ordering And Duplicate Keys

Pairs are processed in input order. The module does not deduplicate keys. If duplicate keys are supplied, each `defaults write` command is attempted in sequence, and the platform's resulting value is determined by the order in which the commands complete.

### Value Representation

The implementation passes values as command arguments. It does not parse booleans, numbers, arrays, or dictionaries into native `defaults` types. A caller that needs typed preference values must account for how the macOS `defaults` command interprets the supplied argument form.

### Privilege And Security

The write path invokes `sudo` and therefore depends on the host's privilege configuration and execution context. Preference keys, values, and bundle identifiers are passed as arguments rather than concatenated into a shell command, so the module does not use shell interpolation. Callers should still avoid placing secrets in preferences or command arguments because process execution and system logging policies may expose argument data.

## Typical Integration Pattern

A caller can combine parsing and persistence as follows:

```rust
let pairs = args_to_pairs(&args);
write("com.example.OpenFrameClient", pairs)?;
```

The example illustrates the module contract rather than a repository-specific bundle identifier. In production, callers should provide the bundle identifier associated with the application whose preferences are being managed and keep the source `args` alive until `pairs` is no longer needed.

## Testing And Maintenance Guidance

Behavioral tests should cover both pure parsing and platform-specific command behavior:

- options with values;
- flag options that receive `"1"`;
- positional arguments and standalone values;
- adjacent options where one option must not consume the next option as its value;
- empty preference iterators;
- successful primary writes;
- fallback writes after a failed `launchctl` invocation;
- failure when both write paths fail;
- non-macOS successful no-op behavior;
- borrowed-result lifetime expectations for `args_to_pairs`.

When changing the module, preserve the distinction between parsing and persistence. Changes to the parser can affect every caller that derives preferences from CLI arguments, while changes to the macOS command sequence can affect user-session behavior, privilege requirements, and GUI application configuration.

## Limitations

Platform Preferences Writer is intentionally a low-level adapter. It does not provide preference reads, schema validation, type conversion, atomic multi-key updates, rollback, retry backoff, or persistence verification. Those concerns belong to the caller or to a higher-level configuration service.
