# Ticket Repositories

## Component Reference

Ticket Repositories is implemented by two components from the OpenFrame OSS Library artifact `com.openframe.oss:openframe-data-mongo-sync:7.0.11`:

- `CustomTicketRepository` defines the persistence contract for ticket queries, keyset pagination, status operations, statistics, denormalized-field maintenance, and activity updates.
- `CustomTicketRepositoryImpl` implements that contract with Spring Data MongoDB, tenant-aware criteria, targeted updates, optimistic-concurrency safeguards, and optional outbox publication.

## Source Files

- [CustomTicketRepository](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/ticket/CustomTicketRepository.java)
- [CustomTicketRepositoryImpl](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-sync/src/main/java/com/openframe/data/repository/ticket/CustomTicketRepositoryImpl.java)

## Responsibility Boundary

The repository owns MongoDB query composition and persistence semantics. It does not expose HTTP routes, authorize requests, or define ticket API contracts. Higher-level services supply filters and lifecycle requests, while this module enforces tenant visibility, deterministic pagination, conditional status transitions, and safe partial updates.

## Runtime Constraint

`CustomTicketRepositoryImpl` is conditional on `openframe.tenant-isolation.enabled=true`. It requires a `TenantAwareMongoTemplate`; `OutboxPublisher` and `TicketAggregateSpec` are optional and enable publication of title changes when both are available.
