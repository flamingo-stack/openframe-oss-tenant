# OIDC

The OIDC sub-module models provider discovery and user-information payloads.

## Components

- `OpenIDConfiguration` describes issuer, authorization, token, userinfo, and JWKS endpoints plus supported response types, subject types, signing algorithms, scopes, authentication methods, and claims. Jackson maps Java names to OIDC snake-case names.
- `UserInfo` carries `sub`, profile claims, `emailVerified`, and optional `error` and `errorDescription`. `@JsonInclude(NON_NULL)` omits absent properties.
- `UserInfoRequest` carries `userId`, `email`, `firstName`, and `lastName` with builder support.

```mermaid
flowchart LR
    Provider["OIDC Provider"] --> Discovery["OpenID Configuration"]
    Client["OIDC Client"] --> Discovery
    Provider --> UserInfo["User Info"]
    UserInfo --> Api["OpenFrame API"]
    Api --> Request["User Info Request"]
```

These classes do not discover providers, validate tokens or signatures, retrieve JWKS documents, authorize users, or persist identities. Those responsibilities belong to the surrounding API and security layers.

## Source Files

- [OpenIDConfiguration.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/dto/oidc/OpenIDConfiguration.java)
- [UserInfo.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/dto/oidc/UserInfo.java)
- [UserInfoRequest.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/dto/oidc/UserInfoRequest.java)
