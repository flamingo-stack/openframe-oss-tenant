# Logging Configuration Controller

## Purpose

Logging Configuration Controller exposes approved Logback XML resources packaged under the `logging/` classpath directory. Downstream services can fetch a logging configuration over HTTP, including nested logging resources resolved back through the Config service.

Source: [LoggingConfigController.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-config-core/src/main/java/com/openframe/config/controller/LoggingConfigController.java)

## Endpoint

The controller is mapped to `/logging`. Its resource operation is:

| Method | Path | Success response | Missing or invalid resource |
|---|---|---|---|
| `GET` | `/logging/{filename}` | UTF-8 XML with `application/xml` | HTTP 404 |

Only filenames matching `[a-z0-9-]+\\.xml` are accepted. The resource is then resolved below `logging/` on the classpath. Both validation and existence checks are required before content is returned.

## Request Flow

```mermaid
flowchart TD
    Request["GET /logging/{filename}"] --> Validate["Validate XML filename"]
    Validate -->|"Invalid"| NotFound["404 Not Found"]
    Validate -->|"Valid"| Lookup["Load logging/{filename}"]
    Lookup -->|"Missing"| NotFound
    Lookup -->|"Found"| Read["Read UTF-8 XML"]
    Read --> Rewrite["Rewrite resource includes"]
    Rewrite --> Response["200 application/xml"]
```

## Include Rewriting

Logback files may contain includes expressed as `resource="logging/...`. Because a downstream service loads the returned file over HTTP, the controller replaces that classpath include prefix with a URL rooted at the current request context and `/logging/`. This causes subsequent resource resolution to return to the Config service rather than relying on the downstream service having the same classpath resources.

The URL is built from the servlet request context path, so the behavior remains compatible with a deployment mounted below the root context.

## Security and Failure Behavior

The allow-list prevents the path variable from reaching unrelated classpath resources. Invalid names and absent files are indistinguishable to callers and produce 404 responses, while a warning records the requested filename. Resource-read `IOException` values are wrapped in `UncheckedIOException` with the resource path for diagnosis.

The shown component focuses on resource validation and delivery. Authentication, authorization, rate limiting, and external routing are responsibilities of the host service and deployment boundary.
