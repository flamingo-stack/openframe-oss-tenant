# Shared Normalization

## Purpose

Shared Normalization describes the reusable pipeline used by most Event Deserializers. It is implemented by `IntegratedToolEventDeserializer` and specialized for native command and script results by `RmmResultDeserializer`.

## Integrated Tool Template

`IntegratedToolEventDeserializer` accepts a Debezium message and a `MessageType`, then performs the common sequence:

1. Read the payload's `after` node. A null row returns no normalized event.
2. Optionally transform the row with `toEventNode`.
3. Resolve the source timestamp, falling back to the Debezium payload timestamp.
4. Extract source type, source identifier, agent, tenant, and display message.
5. Build combined details from error, result, and additional detail JSON.
6. Map the source type through `EventTypeMapper`.
7. Generate a deterministic UUID from the tool, source table or collection, and event identity.
8. Populate visibility and skip-processing flags.

```mermaid
flowchart TD
    Row["Debezium after Row"] --> Transform["Optional Event Transformation"]
    Transform --> Timestamp["Source Timestamp or Processing Timestamp"]
    Timestamp --> Identity["Composite Identity or Content Hash"]
    Identity --> Mapping["Source Type to Unified Type"]
    Mapping --> Details["Error, Result, and Additional Details"]
    Details --> Message["Deserialized Debezium Message"]
```

### Identity Rules

The preferred identity is `tool_table_id_value`. If a source identifier is unavailable, the base uses a content hash based on the tool name, table or collection name, and serialized row. The resulting composite key is converted to a deterministic name-based UUID, supporting replay-safe writes.

Table metadata is read from Debezium source metadata. PostgreSQL and MySQL use `table`; MongoDB uses `collection`; `events` is the final fallback.

### Details Rules

The base creates an object containing up to three sections:

- `error`: parsed error JSON or a string fallback.
- `result`: parsed result JSON or a string fallback.
- `additional_info`: parsed object returned by `getDetails`.

Malformed optional JSON is logged and preserved as text for error or result values. Failure to build the complete object returns `{}` rather than failing the event.

### Shared Helpers

`parseStringField` rejects null, missing, and blank values. `putIfPresent` writes common Java scalar types without introducing null properties. `extractFleetTeamId` reads the Fleet fork's `team_id` discriminator for shared-cluster tenant resolution.

## Native RMM Results

`RmmResultDeserializer` handles the common shape emitted for command and saved-script execution results. It extracts `machineId`, `executionId`, stdout, stderr, exit code, execution duration, timeout state, error, failure reason, and an optional source event timestamp.

Its result section contains output, exit code, and execution duration. Its error section is created when a command timed out, returned a non-zero exit code, emitted stderr, or supplied an error. `AgentResultReport` provides a shared outcome input for higher-level classifiers.

`CommandResultDeserializer` binds the base to `COMMAND_EXECUTED`, resolves the recorded command execution by tenant, execution ID, and machine ID, and adds command, shell, privilege level, and timeout as `result.input`.

`ScriptResultDeserializer` binds the base to `SCRIPT_EXECUTED`, classifies success through `ExecutionOutcomeClassifier`, and adds the stored script as `result.input`. It removes database identity fields, null properties, and secret environment-variable values before serialization. It also produces package installation or update messages when the execution row represents a software action.

## Failure And Compatibility Behavior

Numeric exit codes and durations are written as numbers when parseable and as strings otherwise. This preserves malformed source values without discarding the event. Missing execution identity yields no specialized ID, allowing downstream policy to decide whether the record can be persisted.

## Source Files

- [IntegratedToolEventDeserializer](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-stream-service-core/src/main/java/com/openframe/stream/deserializer/IntegratedToolEventDeserializer.java)
- [RmmResultDeserializer](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-stream-service-core/src/main/java/com/openframe/stream/deserializer/RmmResultDeserializer.java)
- [CommandResultDeserializer](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-stream-service-core/src/main/java/com/openframe/stream/deserializer/CommandResultDeserializer.java)
- [ScriptResultDeserializer](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-stream-service-core/src/main/java/com/openframe/stream/deserializer/ScriptResultDeserializer.java)
