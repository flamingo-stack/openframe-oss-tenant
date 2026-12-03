# Execution And Operating-System Events

## Purpose

Execution And Operating-System Events normalize native OpenFrame command and script results together with device-reported operating-system update history. These events combine source outcome fields with stored execution or update metadata for operational logs.

## Native Commands

`CommandResultDeserializer` binds command results to `COMMAND_EXECUTED` and emits the fixed source type for a completed command. Messages distinguish normal completion from timeout and include the exit code when available. The shared RMM base records stdout as output and translates stderr, error, failure reason, exit code, and timeout into error details.

The command deserializer looks up the matching `CommandExecution` using tenant ID, execution ID, and machine ID. If found, the result's `input` object records the dispatched command, shell, privilege level, and timeout. The lookup is enrichment only; failure to find the row does not prevent the execution result from being normalized.

## Saved Scripts

`ScriptResultDeserializer` binds results to `SCRIPT_EXECUTED` and chooses the finished or failed source type with `ExecutionOutcomeClassifier`. It uses execution and script repositories to produce a useful message, including package installation or update wording when the script is associated with a software action.

The result `input` object is a sanitized copy of the stored script. Identity fields and content hash are removed, null values are omitted, and values for secret environment variables are deleted. This prevents execution logs from exposing secret configuration.

## Operating-System Updates

`OsUpdateHistoryEventDeserializer` represents one device install or uninstall from update history. It derives install or uninstall success and failure source types from `operation` and `result`, uses `machineId` plus `entryKey` for replay-stable identity, and uses `installedAt` rather than report time for the event timestamp. Details preserve update identifier, operation, result, and error code.

```mermaid
flowchart LR
    Result["Execution Result"] --> Rmm["RMM Result Base"]
    Command["Command Specialization"] --> Rmm
    Script["Script Specialization"] --> Rmm
    Rmm --> Logs["Normalized Execution Log"]
    Update["OS Update History"] --> OsType["Install or Uninstall Classification"]
    OsType --> Logs
    Command --> CommandStore["Command Execution Lookup"]
    Script --> ScriptStore["Script and Execution Lookup"]
```

## Error Semantics

A non-zero exit code, timeout, stderr, or explicit error creates an error section. Script failure is determined by the shared outcome classifier, allowing timeout and other agent result conditions to follow the same policy. OS update failures are limited to the failed and aborted result values defined by the update model.

## Source Files

- [CommandResultDeserializer](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-stream-service-core/src/main/java/com/openframe/stream/deserializer/CommandResultDeserializer.java)
- [ScriptResultDeserializer](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-stream-service-core/src/main/java/com/openframe/stream/deserializer/ScriptResultDeserializer.java)
- [OsUpdateHistoryEventDeserializer](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-stream-service-core/src/main/java/com/openframe/stream/deserializer/OsUpdateHistoryEventDeserializer.java)
