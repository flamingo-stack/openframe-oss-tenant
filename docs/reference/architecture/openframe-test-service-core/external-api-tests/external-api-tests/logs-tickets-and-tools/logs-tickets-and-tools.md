# Logs, Tickets, and Tools Tests

This sub-module covers three distinct External API surfaces: Pinot-backed logs, principal-aware tickets, and the read-only integrated-tool registry.

## Logs

`ExternalLogsTest` verifies paginated log listing, filter metadata, severity filtering, detail lookup using the five-field composite key, missing required parameters, and unknown-event errors. Empty log data is valid for a tenant, but page metadata and returned fields must remain structurally correct. Pinot query failures are the only expected infrastructure-specific `503` condition for these reads.

## Tickets

`ExternalTicketsTest` covers creation, detail reads, search, updates, statuses, tags, filters, statistics, assignment, internal notes, note updates and deletion, transitions, unlinking, unknown IDs, and title validation.

Tickets are principal-aware: the gateway derives `X-User-Id` from the validated API key, and ticket note authorship must resolve to that principal rather than a caller-provided value. The suite only performs advertised status transitions. Teardown follows the valid state path from the created ticket to `RESOLVED` and then `ARCHIVED`, because direct transition to archived is not accepted for a fresh ticket.

```mermaid
flowchart LR
    Key["Validated API Key"] --> Principal["Derived User Principal"]
    Principal --> Ticket["Ticket Operations"]
    Ticket --> Notes["Author-aware Notes"]
    Ticket --> Status["Advertised Status Transitions"]
    Status --> Cleanup["Resolved then Archived"]
```

Statistics must expose a non-negative total and status-definition counts whose sum does not exceed that total. Ticket list projections and single-ticket reads intentionally differ: the single read must materialize tags, notes, and attachments.

## Tools

`ExternalToolsTest` validates the unpaginated, read-only integrated-tool registry. It checks usable tool identity and enabled fields, filter metadata, enabled filtering, and category filtering by round-tripping a value advertised by the filters endpoint.

## Source

- [ExternalLogsTest.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/external/ExternalLogsTest.java)
- [ExternalTicketsTest.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/external/ExternalTicketsTest.java)
- [ExternalToolsTest.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-test-service-core/src/main/java/com/openframe/test/tests/external/ExternalToolsTest.java)
