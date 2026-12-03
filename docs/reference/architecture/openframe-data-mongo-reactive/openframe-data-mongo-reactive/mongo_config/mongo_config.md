# Mongo Reactive Configuration

## Purpose

The Mongo Reactive Configuration sub-module activates Spring Data MongoDB repository scanning for the reactive repository package used by Openframe Data Mongo Reactive.

## Core Component

### `MongoReactiveConfig`

`MongoReactiveConfig` is a Spring `@Configuration` class with `@EnableReactiveMongoRepositories`. Its package setting is `com.openframe.data.reactive.repository`, which includes the OAuth and onboarding repository interfaces in this module.

The class contains no explicit bean methods. Spring Boot and the consuming service provide the reactive MongoDB client, database settings, conversion infrastructure, and lifecycle management.

## Runtime Behavior

```mermaid
flowchart TD
    Start["Spring Application Starts"] --> Config["Load MongoReactiveConfig"]
    Config --> Scan["Scan Reactive Repository Package"]
    Scan --> Proxies["Create Spring Data Repository Proxies"]
    Proxies --> Ready["Repositories Available to Services"]
```

Repository interfaces are converted into runtime proxies. Their methods execute through the reactive MongoDB infrastructure configured by the host application.

## Boundaries

This component does not configure MongoDB connection strings, credentials, indexes, tenant interception, or synchronous repositories. Those concerns belong to the consuming application and adjacent persistence modules.

## Source

[MongoReactiveConfig.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-data-mongo-reactive/src/main/java/com/openframe/data/config/MongoReactiveConfig.java)
