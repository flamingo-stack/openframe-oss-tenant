# Banner

The Banner module provides the OpenFrame client’s startup banner. It is a deliberately small presentation component in the Rust client library: one public function writes a colored, multi-line ASCII logo to standard output and then restores terminal formatting.

The implementation runs from the `openframe_agent_lib` artifact supplied by OpenFrame OSS Library. OpenFrame OSS Tenant consumes that artifact at version `v0.0.5`; therefore, this module is executed as part of the tenant’s client runtime rather than being implemented in this repository.

## Module Location and Ownership

- **Runtime artifact:** `openframe_agent_lib`
- **Owning repository:** [OpenFrame OSS Library](https://github.com/flamingo-stack/openframe-oss-lib)
- **Source file:** `clients/openframe-client/src/banner.rs`
- **Pinned source revision:** `7a569d782b661df3a80986fb78063b66ec1c244b`
- **Tenant dependency:** `openframe_agent_lib` version `v0.0.5`
- **Public component:** `banner::print`

The verified implementation is available in [banner.rs](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/banner.rs).

## Purpose

The Banner module establishes client identity at a human-facing terminal boundary. Its responsibilities are limited to:

1. Emitting a leading blank line.
2. Printing the OpenFrame ASCII logo across multiple lines.
3. Applying the module’s pink and white ANSI styles to portions of the logo.
4. Resetting terminal styling before the output ends.
5. Emitting a trailing blank line.

It does not authenticate, load configuration, contact a server, persist data, report metrics, or control the client lifecycle.

## Architecture Overview

The module is a leaf presentation component. The client entrypoint or another startup coordinator can invoke `print`, while the function depends only on Rust’s standard output macros and ANSI escape sequences. No application service or external data source is required.

```mermaid
flowchart LR
    Entrypoint["Client Startup Coordinator"] -->|"calls banner::print()"| Banner["Banner Module"]
    Banner -->|"println! output"| Terminal["User Terminal"]
    Banner -->|"ANSI styling"| Terminal
```

Because the module has no return value and no state, its observable result is the terminal output produced during the call.

## Public API

### `print`

```rust
pub fn print()
```

`print` accepts no arguments and returns the unit value `()`. It performs synchronous writes through `println!`. The function does not expose an error result, so output failures are not represented in its API.

| Property | Behavior |
|---|---|
| Inputs | None |
| Output value | `()` |
| Side effect | Writes the banner to standard output |
| State | Stateless |
| Configuration | None read by the function |
| Network access | None |
| Persistence | None |
| Concurrency controls | None |

## Rendering Pipeline

The source defines three private string constants and uses them in the output statements:

- `F` selects a pink foreground using a 24-bit ANSI color sequence.
- `W` selects bold white text.
- `R` resets terminal attributes with the standard ANSI reset sequence.

The logo is emitted line by line. Pink is the default logo color for the main artwork, while selected text-shaped portions are switched to bold white. The final line includes `R`, ensuring that subsequent terminal output is not expected to inherit the banner’s formatting.

```mermaid
sequenceDiagram
    participant C as Client Startup
    participant P as banner::print
    participant T as Terminal
    C->>P: Invoke with no arguments
    P->>T: Write leading blank line
    P->>T: Select pink foreground
    P->>T: Select bold white for highlighted segments
    P->>T: Write ASCII logo lines
    P->>T: Reset terminal attributes
    P->>T: Write trailing blank line
    P-->>C: Return unit value
```

## Detailed Behavior

### Output Ordering

The output order is fixed:

1. `println!()` writes an empty line before the artwork.
2. Logo lines write the left-hand graphic and the white-highlighted wordmark portions.
3. The final artwork line appends the reset sequence.
4. `println!()` writes an empty line after the artwork.

This ordering gives the banner visual separation from messages printed before and after startup.

### Color and Terminal Compatibility

The color prefix uses a true-color ANSI sequence with RGB values corresponding to the module’s pink brand color. The white prefix enables bold white text. Terminals that understand ANSI styling render the intended colors; terminals that do not support ANSI escape sequences may display the escape characters as literal control text or ignore the styling.

The function does not detect terminal capabilities, inspect whether output is interactive, or provide a plain-text mode. Any caller that needs non-interactive or machine-readable output must avoid invoking the presentation function or handle terminal output at a higher layer.

### Formatting Safety

The reset sequence is written at the end of the banner. This is important because ANSI state is terminal-global: without a reset, later client logs or shell prompts could inherit the banner’s foreground color or bold attribute.

The implementation does not use interpolated user input. Its output is composed entirely of compile-time string literals and fixed formatting instructions.

## Process Flow

```mermaid
flowchart TD
    Start["Call print()"] --> Open["Write leading blank line"]
    Open --> Pink["Enable pink foreground"]
    Pink --> Logo["Write fixed ASCII logo"]
    Logo --> White["Apply bold white to highlighted segments"]
    White --> Reset["Reset terminal attributes"]
    Reset --> Close["Write trailing blank line"]
    Close --> Done["Return ()"]
```

The diagram describes presentation sequencing, not a recoverable workflow. There are no branches, retries, asynchronous tasks, or domain decisions inside the module.

## Integration with the Client

The Banner module belongs under the OpenFrame client’s broader startup surface. In a normal interactive launch, a startup coordinator can call `banner::print` before configuration messages, diagnostics, authentication progress, or service activity are displayed. The banner itself does not determine whether the client is configured or authenticated.

The surrounding client modules are responsible for concerns such as:

- Parsing command-line input.
- Loading client configuration.
- Establishing authentication and registration state.
- Starting background services and listeners.
- Initializing logging and metrics.

Keeping those concerns outside Banner preserves a simple boundary: Banner presents identity, while the rest of the client performs work.

## Dependency and Data Flow

```mermaid
flowchart TD
    Library["OpenFrame OSS Library"] -->|"publishes openframe_agent_lib v0.0.5"| Tenant["OpenFrame OSS Tenant"]
    Tenant -->|"runs OpenFrame client"| Startup["Client Startup"]
    Startup -->|"invokes print()"| Presentation["Banner Presentation"]
    Presentation -->|"fixed strings and ANSI codes"| Stdout["Standard Output"]
    Presentation -.->|"no request or payload"| Services["Network And Persistence Services"]
```

The dashed relationship indicates that Banner does not exchange data with network or persistence services. It is intentionally independent of the client’s runtime state.

## Operational Characteristics

- **Execution cost:** Low and proportional to the fixed number of output lines.
- **Memory behavior:** Uses fixed string literals; it does not allocate application data structures for the logo.
- **Blocking behavior:** Uses synchronous standard output writes through `println!`; terminal or pipe backpressure can affect the caller’s progress.
- **Repeatability:** Calling `print` repeatedly emits the complete banner each time.
- **Idempotence:** It has no state to mutate, although each call produces another visible output block.
- **Failure reporting:** The public signature provides no error channel.
- **Security boundary:** It prints no secrets, configuration values, identifiers, or user-provided content.

## Testing and Verification Considerations

The function is deterministic, so verification can focus on captured standard output. A suitable test strategy is to validate the following observable properties when the surrounding client’s test harness supports output capture:

- The output begins and ends with a blank line.
- The fixed logo text is present.
- The pink, white, and reset ANSI sequences occur in the expected regions.
- The function returns successfully without requiring configuration or network services.
- Repeated calls produce repeated, equivalent output blocks.

The available symbol metadata identifies `print` as a public function in `banner.rs`, but does not record a verified caller or test reference in the current partial graph snapshot. That absence should not be interpreted as proof that no caller exists.

## Maintenance Guidance

Changes to this module should preserve the following invariants:

1. Keep `R` at the end of the rendered banner so terminal attributes are restored.
2. Keep the function free of tenant-specific configuration and service dependencies.
3. Keep user-controlled values out of the fixed startup artwork.
4. Preserve a plain, synchronous API unless callers are deliberately migrated.
5. Validate ANSI changes in both an ANSI-capable terminal and a captured-output context.
6. Update the pinned source reference in this documentation if the implementation revision changes.

The Banner module is small by design. New startup behavior should be placed in the appropriate client service or entrypoint module rather than expanding this presentation helper.