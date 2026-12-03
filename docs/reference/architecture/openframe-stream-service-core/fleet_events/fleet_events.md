# Fleet Events

## Purpose

Fleet Events normalize Fleet MDM activity and result records. They preserve Fleet identifiers, propagate shared-cluster tenant context, and use Fleet MDM cache services to add policy or query metadata.

## Activity Events

`FleetEventDeserializer` reads `agentId`, `activity_type`, `id`, `details`, and `created_at`. It maps activity types to readable messages through `FleetActivityTypeMapping`, falling back to the raw details value. The Fleet fork's `team_id` becomes the tenant discriminator. The source timestamp is parsed as ISO 8601.

`FleetPolicyActivityDeserializer` applies the same basic extraction but specializes policy activity. It extracts `policy_id` from details, obtains policy metadata from `FleetMdmCacheService`, and appends policy name, query, resolution, description, platform, and criticality to the result. `edited_policy` and `deleted_policy` events evict the relevant cached policy before lookup. In a shared cluster, `ClusterTenantIdResolver` converts `team_id` to the tenant used by the Fleet API.

## Policy Membership

`FleetPolicyMembershipEventDeserializer` uses `host_id` as the agent identity and combines `policy_id` and `host_id` for the event identity. The `passes` field maps to pass or fail source event types. Successful checks place policy metadata in `result`; failed checks place the same metadata in `error`. Timestamps prefer `updated_at` and fall back to `created_at`.

## Query Results

`FleetQueryResultEventDeserializer` identifies the executing host with `host_id`, assigns the scheduled-query source type, and uses the result `id` as the event identity. It resolves `query_id` through the Fleet cache. Query metadata enriches both successful output and error output with the query text, while messages distinguish failed, successful, and merely received results.

## Host Software CDC

`FleetHostSoftwareDeserializer` is intentionally minimal. Host software tables do not contain `team_id`; downstream `DeviceSoftwareHandler` resolves tenancy from `host_id`. The deserializer accepts `after` for normal records and `before` for deletes, then returns the Fleet type and payload timestamp so software reconciliation can process the row.

```mermaid
flowchart LR
    FleetRow["Fleet CDC Row"] --> Activity["Activity Deserializer"]
    FleetRow --> Policy["Policy Deserializer"]
    FleetRow --> Membership["Membership Deserializer"]
    FleetRow --> Query["Query Result Deserializer"]
    FleetRow --> Software["Host Software Marker"]
    Policy --> Cache["Fleet MDM Cache"]
    Membership --> Cache
    Query --> Cache
    Cache --> Output["Normalized Event"]
    Activity --> Output
    Software --> Reconcile["Device Software Handler"]
```

## Tenant Resolution

Fleet events carry `team_id` when the shared-database Fleet fork is enabled. Policy and query lookups resolve that value through `ClusterTenantIdResolver` before calling the Fleet cache. In per-tenant deployments, the resolver is absent and the deployment identity supplies the tenant context.

## Source Files

- [FleetEventDeserializer](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-stream-service-core/src/main/java/com/openframe/stream/deserializer/FleetEventDeserializer.java)
- [FleetHostSoftwareDeserializer](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-stream-service-core/src/main/java/com/openframe/stream/deserializer/FleetHostSoftwareDeserializer.java)
- [FleetPolicyActivityDeserializer](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-stream-service-core/src/main/java/com/openframe/stream/deserializer/FleetPolicyActivityDeserializer.java)
- [FleetPolicyMembershipEventDeserializer](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-stream-service-core/src/main/java/com/openframe/stream/deserializer/FleetPolicyMembershipEventDeserializer.java)
- [FleetQueryResultEventDeserializer](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-stream-service-core/src/main/java/com/openframe/stream/deserializer/FleetQueryResultEventDeserializer.java)
