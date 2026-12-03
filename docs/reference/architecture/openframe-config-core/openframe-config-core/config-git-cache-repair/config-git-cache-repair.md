# Config Git Cache Repair

## Purpose

Config Git Cache Repair repairs a persistent Spring Cloud Config Git clone during application startup. It addresses stale JGit lock files and interrupted branch switches that can prevent later configuration requests from succeeding.

Source: [ConfigGitCacheRepair.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-config-core/src/main/java/com/openframe/config/core/ConfigGitCacheRepair.java)

## Activation and Lifecycle

The component is conditional on `spring.cloud.config.server.git.basedir`. When active, its `@PostConstruct` method runs before the application begins accepting requests. The configured value is injected as the cache directory path.

```mermaid
flowchart TD
    Start["Bean Initialization"] --> Active{"Git basedir property present?"}
    Active -->|"No"| Skip["Component not created"]
    Active -->|"Yes"| Inspect["Inspect cache directory"]
    Inspect --> GitDir{".git directory exists?"}
    GitDir -->|"No"| Continue["Continue startup"]
    GitDir -->|"Yes"| Repair["Remove locks and repair worktree"]
    Repair --> Continue
    Repair --> Failure["Repair failed"]
    Failure --> Wipe["Delete cache for later re-clone"]
```

## Repair Algorithm

1. Resolve `.git` below the configured cache directory.
2. Return without changes if the Git directory is absent.
3. Walk the Git directory and delete regular files whose names end with `.lock`.
4. Open the repository with JGit and inspect its status.
5. If dirty, perform a hard reset and force-clean untracked files and directories.
6. If any repair step fails, recursively delete the cache directory.

The wipe is intentional: Spring Cloud Config can recreate the clone after `.git` is gone, whereas a partially checked-out persistent clone may continue failing on every request.

## Data Loss and Operational Considerations

Hard reset and force-clean discard local changes in the cache. This is appropriate because the directory is a disposable working copy of remote configuration, not an authoring repository. Operators should treat the configured cache directory as managed application state and ensure the process has permission to remove stale locks and recreate files.

Warnings identify stale locks, dirty caches, repair failures, and the cache path involved. A failure to wipe the cache is converted to an unchecked I/O exception and can prevent successful startup, making filesystem permissions a prerequisite for recovery.
