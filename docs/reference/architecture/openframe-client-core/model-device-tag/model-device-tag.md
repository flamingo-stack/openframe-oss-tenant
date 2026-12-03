# Model Device Tag

The Model Device Tag module defines the client-side representation and command-line parsing behavior for device tags. It belongs to the Rust `openframe-client` implementation in the OpenFrame OSS Library and is consumed at runtime by this repository's OpenFrame client service.

The module has two responsibilities:

- Represent one normalized tag key and its one-or-more values.
- Convert raw command-line tag arguments into grouped `DeviceTag` values while ignoring malformed entries.

The implementation is provided by the `openframe_agent_lib` Cargo artifact, version `0.0.5`, which this repository consumes from the OpenFrame OSS Library.

## Source And Ownership

The implementation is maintained in the OpenFrame OSS Library rather than in this repository. The verified source file is [`device_tag.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/models/device_tag.rs).

| Item | Value |
| --- | --- |
| Artifact | `openframe_agent_lib` |
| Artifact version | `0.0.5` |
| Source module | `openframe-oss-lib.clients.openframe-client.src.models.device_tag` |
| Primary type | `DeviceTag` |
| Primary operation | `parse_from_cli` |
| Serialization | Serde `Serialize` and `Deserialize` |

## Role In The Client Architecture

Model Device Tag is a small boundary model between command-line configuration and the rest of the OpenFrame client. It does not perform network communication, persistence, validation against a server-side taxonomy, or tag mutation after parsing.

```mermaid
flowchart LR
    CliArgs["Raw CLI tag arguments"] --> Parser["DeviceTag::parse_from_cli"]
    Parser --> Grouped["Grouped DeviceTag values"]
    Grouped --> ClientConfig["Client configuration or registration flow"]
    ClientConfig --> ClientRuntime["OpenFrame client runtime"]
```

The broader client contains configuration, registration, authentication, and reporting services. Model Device Tag supplies a structured value to those flows when tags are accepted as client input; the supplied module code itself is intentionally independent of those services.

## Data Model

### Device Tag

`DeviceTag` is a public Rust struct with two fields:

| Field | Type | Meaning |
| --- | --- | --- |
| `key` | `String` | Trimmed tag name or grouping key. |
| `values` | `Vec<String>` | Trimmed values associated with the key, preserving input order within that key. |

The type derives the following traits:

- `Debug`, for diagnostic output.
- `Clone`, for passing tag data between client components without moving the original value.
- `Serialize` and `Deserialize`, for exchanging the model through serialized configuration or messages.
- `PartialEq`, for deterministic comparisons in tests and calling code.

A conceptual serialized representation is:

```json
{
  "key": "environment",
  "values": ["production", "critical"]
}
```

The module does not define a custom serialization format. Serde derives the representation from the public field names and types.

## Command-Line Parsing

### Input Contract

`parse_from_cli` accepts `Vec<String>` and returns `Vec<DeviceTag>`. Each input string is interpreted as a candidate `key=value` pair.

The parser uses the first equals sign as the separator. This means a value may contain additional equals signs after the first one; the implementation does not split those subsequent characters into additional fields.

```mermaid
flowchart TD
    Start["Raw tag list"] --> Iterate["Inspect each tag argument"]
    Iterate --> Separator{{"Contains first '='?"}}
    Separator -->|"No"| Skip["Ignore argument"]
    Separator -->|"Yes"| Trim["Trim key and value"]
    Trim --> Empty{{"Key or value empty?"}}
    Empty -->|"Yes"| Skip
    Empty -->|"No"| Group["Append value under key"]
    Skip --> More{{"More arguments?"}}
    Group --> More
    More -->|"Yes"| Iterate
    More -->|"No"| Build["Build DeviceTag values"]
    Build --> Finish["Return grouped tags"]
```

### Normalization Rules

For every raw argument, the parser applies these rules:

1. Find the first `=` using `split_once`.
2. Trim whitespace from the key.
3. Trim whitespace from the value.
4. Skip the argument if it has no equals sign.
5. Skip the argument if the trimmed key is empty.
6. Skip the argument if the trimmed value is empty.
7. Add the value to the vector associated with the key.
8. Emit one `DeviceTag` for each distinct key.

Examples:

| Raw argument | Result |
| --- | --- |
| `environment=production` | Key `environment`, value `production`. |
| ` environment = production ` | Key `environment`, value `production`. |
| `tier=gold=priority` | Key `tier`, value `gold=priority`. |
| `environment=production`, `environment=critical` | One key with values `production`, `critical`. |
| `environment=` | Ignored. |
| `=production` | Ignored. |
| `environment` | Ignored. |
| `   ` | Ignored. |

## Grouping And Ordering Behavior

Internally, the parser accumulates values in a `HashMap<String, Vec<String>>`. Repeated keys are therefore consolidated into a single `DeviceTag`:

```text
Input:  ["role=server", "environment=prod", "role=database"]
Output: [DeviceTag { key: "role", values: ["server", "database"] },
         DeviceTag { key: "environment", values: ["prod"] }]
```

The order of values for a repeated key follows the order in which valid arguments are processed. The order of the returned `DeviceTag` entries is not guaranteed because the final collection is produced by iterating over a `HashMap`.

Consumers must therefore treat the result as a set of grouped keys unless they impose their own ordering. If stable key ordering becomes a requirement, it should be implemented by a caller or by a deliberate change to the model's parsing strategy.

## Component Interaction

The module has one type and one associated operation. The interaction is local and synchronous.

```mermaid
sequenceDiagram
    participant Caller as Client caller
    participant Parser as DeviceTag parser
    participant Map as Key grouping map
    Caller->>Parser: parse_from_cli(raw_tags)
    loop For each raw argument
        Parser->>Parser: Split at first equals sign
        Parser->>Parser: Trim key and value
        alt Invalid or empty component
            Parser-->>Parser: Discard argument
        else Valid component
            Parser->>Map: Append value for key
        end
    end
    Parser->>Parser: Convert map entries to DeviceTag values
    Parser-->>Caller: Return grouped tags
```

## Processing Characteristics

Let `n` be the number of raw arguments and `m` be the number of distinct valid keys:

- Parsing and grouping requires expected `O(n)` map operations.
- The returned collection contains `m` `DeviceTag` values.
- The stored value count equals the number of valid input pairs, including repeated keys.
- Whitespace trimming creates normalized owned strings for accepted keys and values.
- Invalid entries are silently discarded rather than returned as errors.

The absence of an error result is an important API characteristic: callers cannot distinguish between an empty input and an input containing only malformed tag arguments without inspecting the original arguments themselves.

## Integration Boundaries

Model Device Tag sits below higher-level client workflows:

```mermaid
flowchart TD
    Arguments["Client startup arguments"] --> Configuration["Initial configuration handling"]
    Configuration --> TagParser["Model Device Tag parser"]
    TagParser --> Registration["Agent registration or client setup"]
    Registration --> Services["Client services and publishers"]
    Services --> Backend["OpenFrame backend"]
```

The module does not establish a backend connection. Authentication, registration, NATS messaging, and persistence belong to other client components. Those components may serialize or forward the resulting model, but their protocols are outside the verified source file and are not redefined here.

## Failure And Edge-Case Behavior

The parser is deliberately tolerant:

- A string without `=` is ignored.
- An empty key after trimming is ignored.
- An empty value after trimming is ignored.
- Additional equals signs remain part of the value after the first separator.
- Duplicate keys are merged rather than emitted as separate records.
- No exception or error value is produced for malformed input.
- An empty input vector returns an empty vector.

This behavior is suitable for optional command-line metadata, but callers that require strict validation should validate the original arguments before calling `parse_from_cli` or add a separate diagnostic layer.

## Testing Implications

The source file declares a companion test module at `device_tag_tests.rs`. Based on the public behavior, useful test cases include:

- A single valid `key=value` pair.
- Whitespace around both sides of the separator.
- Multiple values for one key.
- Multiple distinct keys.
- Missing separators.
- Empty keys and values.
- Values containing additional equals signs.
- Empty input.
- Equality comparisons between expected and parsed `DeviceTag` values.

Tests should not assume a stable order for distinct keys unless they explicitly sort the returned collection first. They may safely verify the order of values grouped under an individual key.

## Operational Considerations

Model Device Tag contains no secrets, handles no files, and performs no I/O. Its main operational concerns are input quality and downstream interpretation:

- Tag keys and values are normalized only by trimming outer whitespace.
- Case is preserved; `Environment` and `environment` remain different keys.
- Empty or malformed entries disappear silently.
- Duplicate values are retained; the parser does not deduplicate them.
- Returned key ordering is nondeterministic due to `HashMap` iteration.

Consumers that display tags, compare them across runs, or generate deterministic payloads should apply explicit sorting and, where appropriate, explicit deduplication after parsing.

## Summary

Model Device Tag provides a compact, serializable representation of device metadata and a forgiving command-line parser. `DeviceTag` groups trimmed values by key, while `parse_from_cli` filters malformed arguments and preserves valid value order within each key. The implementation is supplied by the OpenFrame OSS Library's `openframe_agent_lib` artifact and acts as a reusable model boundary for the OpenFrame client.