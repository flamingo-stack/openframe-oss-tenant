# OAuth

The OAuth sub-module defines authorization-code and token-exchange payloads for the API service.

## Components

- `AuthorizationResponse` contains `code`, `state`, and `redirectUri`, with Lombok builder support.
- `GoogleTokenRequest` contains `code`, `code_verifier`, and `redirect_uri` using snake-case Java fields.
- `SocialAuthRequest` contains `code`, `codeVerifier`, and `redirectUri`, explicitly serialized as `code_verifier` and `redirect_uri` with Jackson.
- `TokenResponse` exposes `accessToken`, `refreshToken`, `tokenType`, and `expiresIn` as `access_token`, `refresh_token`, `token_type`, and `expires_in`.

```mermaid
flowchart LR
    Client["OAuth Client"] --> Request["Authorization or Token Request"]
    Request --> Security["Authentication Services"]
    Security --> Response["Authorization or Token Response"]
    Response --> Client
```

The DTOs do not perform provider calls, PKCE checks, token validation, refresh, revocation, storage, or redaction. Because these payloads carry secrets, surrounding code should avoid logging them and validate state and redirect URIs.

## Source Files

- [AuthorizationResponse.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/dto/oauth/AuthorizationResponse.java)
- [GoogleTokenRequest.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/dto/oauth/GoogleTokenRequest.java)
- [SocialAuthRequest.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/dto/oauth/SocialAuthRequest.java)
- [TokenResponse.java](https://github.com/flamingo-stack/openframe-oss-lib/blob/7a569d782b661df3a80986fb78063b66ec1c244b/openframe-api-service-core/src/main/java/com/openframe/api/dto/oauth/TokenResponse.java)
