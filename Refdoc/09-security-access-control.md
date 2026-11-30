# 09 — Security and Access Control

This document covers authentication, sessions and CSRF, the permission model, platform roles, engine access checks, guardrails, FIPS, edge hardening, secrets handling and audit. Security risks found during analysis are summarised at the end and tracked in [17-gaps-risks-open-questions.md](17-gaps-risks-open-questions.md).

Sources: `_working/analysis-server.md` §5, §8, §16, `analysis-engine.md` §4.3, §6, §9, `analysis-containers.md` §5, §11, `bastion-support/docs/reference/SEMOSS_ACCESS_CONTROL.md`, `EDGE_HARDENING.md`, `bastion-engine/docker/FIPS.README.md`.

## 1. Authentication mechanisms

| Mechanism | Entry point | Enabled by | Evidence |
| --- | --- | --- | --- |
| Native username/password | `POST /api/auth/login` | `native` login in `social.properties` | `UserResource.java:1339-1430` |
| Native registration | `POST /api/auth/createUser` | native registration allowed (`ENABLE_NATIVE_REGISTRATION` in compose) | `UserResource.java:1659` |
| First admin (Bastion) | `POST /api/auth/createInitialAdmin` — only while no users exist; password policy enforced | — | `UserResource.java:1730-1800` |
| First admin (upstream) | env `SMSS_INITIAL_ADMIN`, or `POST /adminconfig/setInitialAdmins` | — | `NoUserExistsFilter.java:66-101`, `AdminConfigService.java:61-92` |
| OAuth2/OIDC | `GET /api/auth/login/{provider}` (adfs, github, gitlab, google, ms, okta, salesforce, servicenow, siteminder, generic ...) with state and PKCE | `<prefix>_*` keys in `social.properties` | `UserResource.java:573-1335` |
| LDAP / Active Directory | `POST /api/auth/loginLDAP`, `changeADPassword` | `ldap` | `UserResource.java:1436-1580` |
| LinOTP | `POST /api/auth/loginLinOTP` | `linotp` | `UserResource.java:1528-1640` |
| SAML 2 (OpenAM Fedlet) | `/saml/config/fedletapplication`, `IdpSSOServlet`, `SPSSOServlet` | `SAML_PROP_LOC` | `SamlVerifierServlet.java:146` |
| CAC / PIV / Windows Negotiate | filters exist but are commented out in `web.xml` | edit `web.xml` | `web.xml:321-474` |
| API (robot) users | `Authorization: Basic clientId:secret` | `api_user` login; `ADMIN_ONLY_CREATE_API_USER` | `ApiUserLoginFilter.java` |
| Personal access keys | `Basic accessKey:secretKey`, or `Bearer accessKey:secretKey` on model/ext APIs | `accessKeysAllowed(provider)` | `UserAccessKeyFilter.java:200-245`, `OpenAIFilter.java` |
| OAuth bearer pass-through | `Bearer <token>` + `Bearer-Provider` (used for embedding) | provider token filler | `UserAccessKeyFilter.java:103-199` |
| Local agent keys | localhost-only `Bearer` / `x-api-key` validated against `LocalUserStore` | — | `CodeAssistantFilter.java` |
| Share token | `?sessionToken=` | share records | `ShareSessionFilter.java` |
| Scheduler | one-time `execId` | Quartz | `SchedulerFilter.java` |

Admins can change login properties at runtime through `/api/auth/modifyLoginProperties/{provider}`.

## 2. Filter chain (security order)

Tomcat runs filters in `web.xml` mapping order (`bastion-server/WebContent/WEB-INF/web.xml:22-545`):

1. `SetCharacterEncoding` (UTF-8)
2. `CustomRestCsrfPreventionFilter` — runs `PortalHostFilter` first, then Tomcat REST CSRF except for `/api/model/openai`, `/api/ext`, `/api/model/anthropic`, `/api/model/ollama` and portal requests (403 on a bad token)
3. `HeaderSecurityFilter` — HSTS (1 year, includeSubDomains), `X-Frame-Options: SAMEORIGIN`, `nosniff`
4. `StartUpSuccessFilter` — redirects to `/startUpFail/` if startup failed (skips `/health`)
5. `NoUserExistsFilter` — redirects to `/setAdmin/` until the first user exists
6. `SessionCounterExceededFilter` (off: `sessionLimit=-1`), `MemoryCheckFilter` (needs `CHECK_MEM`)
7. Credential filters that may attach a user: `ShareSessionFilter`, `ApiUserLoginFilter`, `UserAccessKeyFilter`, `OpenAIFilter`, `CodeAssistantFilter`, `SchedulerFilter`
8. `NoUserInSessionFilter` — the single gate for `/api/*`: 401 JSON for model APIs, otherwise a 302 with a `redirect` header or a redirect to `loginRedirect`
9. `AdminStartupFilter` (`/adminconfig/*` only while no users), `PublicHomeCheckFilter` (`/public_home/*` app portals)

`CorsFilter` is commented out, so the client must be served from the same origin as `/Monolith`. `/github`, `/msgraph`, `/health`, `/adminconfig`, `/insightSocket`, `/browserSocket` and `/public_home` are outside `NoUserInSessionFilter` and rely on their own checks (HMAC for GitHub webhooks, Graph validation tokens, WebSocket `onOpen` user checks).

## 3. Sessions and CSRF

- Server-side `HttpSession` holding a `prerna.auth.User`; timeout 120 minutes; cookie name `monolith` in the repo `web.xml` (`web.xml:698-705`).
- Login rotates the session id (`changeSessionId`) and writes `Set-Cookie ...; HttpOnly`, adding `Secure; SameSite=<SAMESITE_COOKIE>` on HTTPS or in a cluster (`UserResource.java:2074-2083`).
- The repo `web.xml` sets the session cookie `http-only=false`, `secure=false`. Containers use the base image's `web.xml` instead (the repo file is a developer template), so the production values are `Unverified`.
- CSRF: the client fetches a token with `X-CSRF-Token: Fetch` on `GET /api/config/fetchCsrf` and sends it on every non-GET request when `config.csrf` is true. On bastion-dev the CSRF filter is reported commented out in the base image's `web.xml`, and the portal host check was moved out of it so portal isolation still works (`DEPLOYING_BASTION_DEV.md:237,279`).

## 4. Permission model

From `bastion-support/docs/reference/SEMOSS_ACCESS_CONTROL.md:21-70` and `bastion-engine/src/prerna/auth/*`:

| Concept | Meaning |
| --- | --- |
| Resources | Engines (database, model, vector, storage, function, guardrail, venv), projects, insights |
| Permission levels | Owner (1), Editor (2), Read-only/User (3) per user or group on each resource |
| Visibility | `GLOBAL` (public to all users) and `DISCOVERABLE` (listed, access on request) flags per resource |
| Groups | User groups with permissions on engines, projects and insights (`/api/auth/group/*`) |
| Permission batches | All permission changes go through `PermissionBatchUtils` (`src/prerna/auth/access/AGENTS.md`) |
| Access requests | Users can request access; owners approve; emails from `emailTemplates/` |
| Expiring access | Permissions can expire; `ExpiredAccessRemoval` runs on a schedule from startup |
| Admin-only switches | `ADMIN_ONLY_*` keys restrict add/delete/public/discoverable per resource type (`RDF_Map.prop:326-366`) |
| Dependency-aware sharing (Bastion) | Sharing an app or agent checks and offers access to the engines it depends on |
| Owner-only connection settings (Bastion) | Only owners see and change connection settings (`GetEngineSMSS`; client ADR 0004) |

### 4.1 Platform roles and capabilities (Bastion)

- Roles `MEMBER` < `MAKER` < `BUILDER` (`bastion-engine/src/prerna/auth/PlatformRole.java:42-45`) control what a user may create.
- Capabilities such as the grant-only `CREATE_GUARDRAIL` and `USE_COWORK` (`PlatformCapability.java:38-39`) can be overridden per user (`/auth/admin/capability/setOverride`).
- Admin endpoints: `setUserRole`, `effectiveAccess` (`AdminUserAuthorizationResource`); users see their own via `/auth/user/capabilities`. Upgrades backfill roles; the old publisher flag was retired.

### 4.2 Engine access enforcement

Every engine and project interface method carries `@EngineAccess` (`bastion-engine/src/prerna/engine/api/EngineAccess.java`). `Utility.getModel/getDatabase/...` return proxies (`EngineProxyFactory.java:59-275`) whose handler checks the signed-in user or the calling app before every call (`PipelineInvocationHandler.java:293-305`). Apps can be granted permission on an engine for their custom reactors (`EngineCallAppPermission`). Doc: `bastion-engine/docs/platform_services/engine_access.md`.

## 5. Guardrails

- Guardrail engines (`.smss` in `guardrail/`): aggressive self-harm, Detoxify toxicity, GLiNER PII, Jev policy, on-topic, prompt injection, policy compliance, SQL query, and custom local Python.
- Attached to a model or engine through `PIPELINE pipeline.json`, executed by `GenericGuardrailInputReactor` / `GenericGuardrailOutputReactor`.
- Bastion hardening: fail-closed with timeouts (`ca4e46cdc`), guardrail catalog and config versioning, hit limits that close rooms or lock users (`GuardrailHitLimits.java`).
- Seeding the standard guardrails in a new environment: `bastion-support/docs/reference/GUARDRAIL_SEEDING.md` (`CreateGuardrailEngine` Pixel for 8 types).

## 6. App portal isolation (Bastion)

When `PORTAL_ORIGIN` is set, published apps run on a separate origin with a 12-hour, session-bound app token and a one-time 60-second ticket. On the portal host, only `public_home/<app>/...` and a small set of API paths are allowed; tricky URIs (`;`, `%2e`, `%2f`, `%5c`, dot segments) are refused; every insight is bound to the app so it cannot reach other apps' jobs or files; `frame-ancestors` is set. On the main host, requests from the portal origin and portal paths are refused (`PortalHostFilter.java:77-391`). Tokens are in memory per node.

## 7. Secrets handling

| Topic | Behaviour |
| --- | --- |
| Secret store | `SECRET_STORE_ENABLED`, `SECRET_STORE_TYPE` = HASHICORP_VAULT, AZURE_KEYVAULT or AWS_SECRETS_MANAGER (`RDF_Map.prop:269-304`, `SecretsFactory.java:52-57`); blank AWS keys use the default AWS credential chain |
| Redaction | `SecretRedactor` and `SensitiveKeys` redact Pixel results and errors; `DIHelper.getConcealedRDFMapContents` hides sensitive keys in the admin RDF viewer; log messages masked with `%maskMsg` |
| Containers | Credentials are plain env values in compose YAML locally and a `.env` file on bastion-dev. No Docker secrets or Secrets Manager integration for container env |
| Committed credentials (values not copied) | `PM_SEMOSS_EXECUTE_SQL_ENCRYPTION_PASSWORD` in `bastion-engine/RDF_Map.prop:314`; H2 credentials in `db/*.smss` and `project/*.smss`; tracked `rpa/rpa.password`; placeholder values in `config.properties` and compose files |
| Accidental commits | `RDF_Map.prop` and `social.properties` are tracked but listed in `.gitignore`; `dev-scripts/set-assume-unchanged.ps1` hides local edits — run it before putting real secrets in these files |

## 8. FIPS 140-3 mode

- Build-time switch: the `-fips` tomcat-builder base supplies BC-FIPS on the system classpath with a separate `java.security.fips` (providers BCFIPS, BCJSSE, SUN) and BCFKS truststore; the server must be built with `-P dev,fips` (or the `libraries-fips` tarball) so no BouncyCastle jars are in `WEB-INF/lib` (`FIPS.README.md:24-72`, `bastion-server/pom.xml:419-487`).
- Runtime: `-Dorg.bouncycastle.fips.approved_only=true`; session ids from BCFIPS (`SESSION_SECURE_RANDOM_*`); SFTP restricts algorithms when `SEMOSS_FIPS=true`.
- Limits: SUN stays registered (MD5 still available — catch in review); passwords must be at least 14 characters (PBKDF2 112-bit floor) for Postgres, MinIO/S3 keys and `PM_SEMOSS_EXECUTE_SQL_ENCRYPTION_PASSWORD`.
- Verify: `bastion-server/local-docker-testing/fips-check.sh [container | --image name]`. The FIPS compose README's `grep java.security` check reads the wrong file; use `java.security.fips` or the script.

## 9. Edge hardening (bastion-dev)

The upstream image's `SemossWeb` webapp contains the whole client repository (sources, lockfile, docs). Caddy on bastion-dev returns 404 for `*.md`, `*.json`, `*.yaml`, `*.yml`, `*.ts`, `*.tsx` outside `/Monolith/*`, for `/libs/*`, `/CODEOWNERS` and `/artifact.zip`, and sets `Cache-Control: no-cache` on the bundle `index.html` (`EDGE_HARDENING.md:44-63`). The Caddyfile is not in git, Tomcat `:8080` inside the Docker network still serves the tree, and the real fix — the client `pom.xml` allow-list WAR — is not what bastion-dev runs.

## 10. Audit and monitoring of user activity

- `AuditLogs` database via `AuditLogsJDBCAppender` and the hash-chained `AuditChainStore` (`usertracking/`); login, logout, failed OAuth state and portal failures are audited.
- `UserTrackingDatabase` (off by default; `USER_TRACKING_METHOD GEOIP2` uses `GeoIp2Artifacts/`).
- Model inference logs and guardrail hits (`ModelInferenceLogsDatabase`, `GuardrailHitStore`).
- Enterprise usage reporting (Bastion) through the `platform__enterprise-usage` app.

## 11. Security findings to track

| # | Finding | Evidence |
| --- | --- | --- |
| 1 | Repo `web.xml` session cookie `http-only=false`, `secure=false` (production values come from the image) | `web.xml:700-704` |
| 2 | `CodeAssistantFilter` decides "localhost" from client-supplied `X-Forwarded-For` / `X-Real-IP` (mitigated by the key check) | `CodeAssistantFilter.java:147-165` |
| 3 | `runPixel` does not check that an existing `insightId` belongs to the caller (upstream) | `NameServer.java:314-330` |
| 4 | CSRF filter disabled in the bastion-dev base image; cookies without `SameSite`; two MS Graph calls without CSRF tokens (2026-11-16 review) | `DEPLOYING_BASTION_DEV.md:237,279` |
| 5 | Committed credentials in engine config and smss files | §7 |
| 6 | Desktop CLI relay runs the user's local Claude Code / Codex (consent prompt per session) — a notable trust boundary | `packages/desktop/src/main.js:173-258` |
| 7 | 118 client files build Pixel strings outside `src/api/` (Pixel-injection review surface) | `packages/client/ARCHITECTURE.md` |
| 8 | AWS operator IAM user with long-term keys and no MFA; unencrypted root volume | `AWS_DEPLOYMENT.md:135,207` |
| 9 | Caddyfile and edge rules not version-controlled | `EDGE_HARDENING.md:140-147` |
