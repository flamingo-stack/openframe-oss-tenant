# Banner Printing

The Banner Printing module provides the OpenFrame client’s startup banner. Its single public function, `print`, writes a blank line, a colorized ASCII-art OpenFrame logo, and a trailing blank line to standard output. The implementation is part of the `openframe_agent_lib` artifact supplied by the OpenFrame OSS Library and executed by this repository’s `clients/openframe-client` application.

The module is presentation-only. It does not read configuration, contact a service, mutate client state, or return a status value.

## Purpose

Banner Printing gives interactive client invocations a recognizable visual identity before other command-line output appears. It combines:

- A magenta OpenFrame mark.
- A white wordmark embedded in the same ASCII-art layout.
- ANSI escape sequences for color and reset behavior.
- Newline management so the banner is visually separated from surrounding output.

The implementation source is maintained in the OpenFrame OSS Library: [`banner.rs`](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/clients/openframe-client/src/banner.rs).

## Module Location And Ownership

| Aspect | Value |
| --- | --- |
| Source module | `openframe-oss-lib.clients.openframe-client.src.banner` |
| Public component | `print` |
| Source file | `clients/openframe-client/src/banner.rs` |
| Consumed artifact | `openframe_agent_lib` |
| Runtime consumer | This repository’s `clients/openframe-client` |
| Output target | Standard output |
| Return value | `()` |

The source is owned by the OpenFrame OSS Library, while the OpenFrame OSS Tenant repository runs the resulting client artifact. This distinction matters when changing the banner: the implementation should be updated in the library source and then consumed through the tenant’s pinned artifact flow.

## Architecture Overview

Banner Printing is intentionally a leaf component. The client or CLI entrypoint may invoke it, but the function itself has no downstream application dependency beyond Rust’s formatted printing macros and the constants declared in the same source file.

```mermaid
flowchart LR
    CliEntryPoint["OpenFrame Client CLI"] -->|"invokes print()"| BannerPrinting["Banner Printing"]
    BannerPrinting -->|"writes ANSI text"| StandardOutput["Standard Output"]
    BannerPrinting -->|"uses local constants"| ColorConstants["Color Constants"]
    ColorConstants -->|"magenta, white, reset"| StandardOutput
```

## Core Component

### `print`

`print` is a zero-argument public Rust function:

```rust
pub fn print()
```

Its behavior is deterministic and consists entirely of ordered `println!` calls:

1. Print an initial blank line.
2. Print the logo and wordmark line by line.
3. Emit the reset sequence at the end of the final art line.
4. Print a final blank line.

Because the function has no parameters, callers cannot customize the text, colors, width, or output stream through this API. Any customization requires changing the implementation.

## Color And Terminal Formatting

The module defines three private string constants:

| Constant | Escape sequence | Role |
| --- | --- | --- |
| `F` | `ESC[38;2;243;87;187m` | Enables the magenta foreground color used by the logo. |
| `W` | `ESC[1;37m` | Enables bold white text used by the wordmark. |
| `R` | `ESC[0m` | Resets terminal formatting after the banner. |

The color sequences are embedded directly into the formatted strings. The `W` sequence switches the wordmark to bold white, while `F` switches subsequent content back to the magenta foreground. The final `R` sequence prevents terminal formatting from leaking into output printed after the banner.

```mermaid
flowchart TD
    Start["Start print()"] --> InitialLine["Write leading blank line"]
    InitialLine --> Magenta["Enable magenta foreground"]
    Magenta --> Logo["Write logo lines"]
    Logo --> White["Enable bold white for wordmark"]
    White --> Restore["Return to magenta within mixed lines"]
    Restore --> Reset["Reset terminal formatting"]
    Reset --> FinalLine["Write trailing blank line"]
    FinalLine --> EndState["Return unit value"]
```

## Output Composition

The output is constructed as static source literals rather than generated from a data structure. This preserves exact spacing and alignment across the logo and wordmark. The banner contains:

- A leading newline for separation from prior terminal output.
- A multi-line magenta logo positioned on the left.
- A white wordmark that begins partway through the art and continues across several lines.
- Magenta continuation segments on mixed-color lines.
- A reset code on the final logo line.
- A trailing newline for separation from later output.

The formatting is sensitive to whitespace. Removing spaces, changing line lengths, or replacing `println!` with a trimmed output mechanism can alter the visual alignment.

## Execution Flow

The normal execution path is synchronous and does not involve asynchronous work, network calls, persistence, or error recovery.

```mermaid
sequenceDiagram
    participant Cli as OpenFrame Client CLI
    participant Banner as Banner Printing
    participant Terminal as Standard Output
    Cli->>Banner: Call print()
    Banner->>Terminal: Write leading newline
    Banner->>Terminal: Write colorized ASCII-art lines
    Banner->>Terminal: Write formatting reset and trailing newline
    Banner-->>Cli: Return unit value
```

## Dependency Boundaries

Banner Printing has a deliberately narrow dependency boundary:

| Dependency or boundary | Interaction |
| --- | --- |
| CLI entrypoint | May call `print` as part of interactive startup output. |
| Rust `println!` macro | Performs each line-oriented write to standard output. |
| Terminal emulator | Interprets ANSI foreground, bold, and reset sequences. |
| OpenFrame OSS Library | Provides the source implementation and `openframe_agent_lib` artifact. |
| Client application in OpenFrame OSS Tenant | Runs the library-provided client behavior. |

There is no evidence in the provided component code that Banner Printing depends on configuration services, authentication, telemetry, logging, NATS, HTTP, or platform-specific APIs.

## Runtime Characteristics

### Determinism

For a given terminal, `print` emits the same sequence of lines and escape sequences on every invocation. It does not inspect environment variables, terminal capabilities, operating-system information, or client configuration.

### Side Effects

The only observable side effect is writing formatted text to standard output. The function does not create files, alter process state, or communicate with external systems.

### Error Handling

`print` does not expose a `Result` or an error value. Output failures, if surfaced by the underlying standard-output machinery, are not represented in the function’s public API.

### Terminal Compatibility

The banner is designed for ANSI-capable terminals. Terminals that do not interpret ANSI escape sequences may display the control sequences as literal text or omit the intended colors. The ASCII-art layout remains the functional content even when color support is unavailable.

## Maintenance Guidance

When modifying Banner Printing:

1. Preserve the public function name and zero-argument shape unless all callers are updated together.
2. Keep the final reset sequence so later terminal output is not unintentionally colored or emboldened.
3. Treat spaces as part of the rendered design and review the banner in a fixed-width terminal.
4. Keep the source literals line-oriented to preserve alignment.
5. Consider terminals without ANSI support when evaluating presentation changes.
6. Validate the change in the OpenFrame client startup path, not only by compiling the library.
7. Update the OpenFrame OSS Library source, because that repository owns `banner.rs` and supplies the consumed artifact.

## Testing Considerations

The provided component contains no dedicated test function or configurable output sink. Practical verification should therefore focus on observable output:

- Confirm the function compiles with the client library.
- Invoke the client path that displays the banner.
- Verify the logo and wordmark alignment in a monospaced terminal.
- Verify magenta and bold white formatting in an ANSI-capable terminal.
- Verify that text printed after the banner uses the terminal’s normal formatting.
- Verify that the leading and trailing blank lines remain present.

Snapshot-style testing would require introducing an injectable writer or capturing standard output, neither of which is part of the current API. Such a change should be evaluated carefully because it would alter the module’s intentionally small interface.

## Summary

Banner Printing is a compact presentation boundary for the OpenFrame client. The `print` function emits a fixed, colorized ASCII-art banner through standard output, then resets terminal formatting and returns. Its simplicity makes it low risk at runtime, while its exact whitespace and ANSI control sequences make visual regression and terminal behavior the primary maintenance concerns.
