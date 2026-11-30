# Analysis: bastion-server (SEMOSS Monolith fork)

Working notes for the Bastion knowledge base. Scope: `C:\Bastion\bastion-server`, branch `dev`, HEAD `cfa65b03` (2026-11-17). Paths are relative to `bastion-server/` unless prefixed. Evidence cited as `path:line`. Items not confirmed from code are marked `> Unverified:`. Nothing was built or run (read-only rule); test results quoted come from a pre-existing `target/` on this machine.

Sources: `pom.xml`, `libraries.xml`, `libraries-fips.xml`, `settings.xml`, `.gitignore`, `WebContent/WEB-INF/web.xml`, all of `src/prerna/web/conf/`, `src/prerna/semoss/web/app/*`, `src/prerna/semoss/web/services/config/*`, `src/prerna/semoss/web/services/local/{UserResource,NameServer,ResourceUtility,AppPortalResource,ModelEngineResource,OpenAIEndpoints}.java` (relevant parts), `src/prerna/websocket/*`, `src/prerna/remoteviewer/*`, `src/prerna/semoss/web/github/*`, `src/prerna/semoss/web/ms/*` (headers), `src/prerna/web/services/util/ModelPixelExecutor.java`, `local-docker-testing/*`, `.github/workflows/monolith_dev_workflow.yml`, `README.md`, `docs/*.md`, `scripts/generate-api`, `git log`.

## 1. Purpose and position

- `bastion-server` is the Java web/API layer, a fork of SEMOSS `Monolith`. `pom.xml:28-31` still points SCM at `github.com/SEMOSS/Monolith`, and `README.md` is entirely upstream text with no Bastion mention.
- It holds no Pixel/reactor/engine logic. Resources build an `Insight`, give the Pixel to the engine's `PixelJobManager`/`PixelJobRunner`, and stream the result back (`src/prerna/semoss/web/services/local/NameServer.java:826-866`).
- It owns:
  - Servlet filters (auth, CSRF, session, portal isolation)
  - JAX-RS apps (`/api`, `/github`, `/msgraph`, `/health`, `/adminconfig`) and the SAML servlets
  - WebSockets
  - Upload and download
  - OpenAI/Anthropic/Ollama-compatible model APIs
  - MCP and A2A endpoints
  - The startup listener `DBLoader` and session cleanup in `UserSessionLoader`
- Size: 130 Java files (about 45k lines) under `src/`, and 136 files (127 `*Test.java`) under `test/`.

## 2. Maven build

### 2.1 Coordinates

| Item | Value | Evidence |
| ---- | ----- | -------- |
| groupId / artifactId | `org.semoss` / `monolith` | `pom.xml:7-8` |
| version | `${ci.version}`, default `0.0.1-SNAPSHOT` | `pom.xml:9`, `pom.xml:34` |
| packaging | `war` | `pom.xml:10` |
| WAR | `target/monolith-<ver>.war` (finalName default) + `monolith-<ver>-classes.jar` (`attachClasses`) | `pom.xml:252`, `target/` |
| Java | source/target 21 | `pom.xml:104-112` |
| Source encoding | `cp1252` (Windows code page) | `pom.xml:35-36`, `pom.xml:110` |
| Source dirs | `src`, tests in `test` (non-standard layout) | `pom.xml:100-101` |
| Web root | `WebContent`, `WebContent/WEB-INF/web.xml` | `pom.xml:250-253` |

### 2.2 Plugins

| Plugin | Version | Purpose | Evidence |
| ------ | ------- | ------- | -------- |
| maven-compiler-plugin | 3.14.0 | Java 21 | `pom.xml:103-112` |
| maven-surefire-plugin | 3.5.2 | JUnit 5 tests in `test/` | `pom.xml:113-118` |
| license-maven-plugin (mycila) | 4.3 | `format` at `process-sources` rewrites headers on every build, then `check`; header from `src/license/header.txt`, owner "Defense Health Agency (DHA)" | `pom.xml:119-155` |
| maven-enforcer-plugin | 3.6.1 | `banDuplicatePomDependencyVersions` | `pom.xml:156-174` |
| maven-dependency-plugin | 3.6.0 | declared only | `pom.xml:175-179` |
| maven-antrun-plugin | 3.1.0 | writes `META-INF/maven/org.semoss/monolith/pom.properties` with UTC build date; copies `../Semoss/src/main/resources/.../Log4j2Plugins.dat` (`failonerror=false`) | `pom.xml:180-224` |

Notes:
- A build modifies source files through the license `format` goal.
- Several scripts hard-code upstream sibling folder names (`../Semoss`, `../Monolith`). In Bastion the folders are `bastion-engine` and `bastion-server`, so the antrun copy silently does nothing, and `createLocalDockerScript.sh` and `scripts/generate-api` need `--semoss` or renamed folders.

> Unverified: whether log4j plugin discovery still works without the copied `Log4j2Plugins.dat`. It is probably also inside the shaded semoss jar.

### 2.3 Profiles

| Profile | Activation | Effect | Evidence |
| ------- | ---------- | ------ | -------- |
| `dev` | activeByDefault | maven-war-plugin 3.4.0. `warSourceIncludes` limits WebContent to `accountLocked, error, login, logout, noUserFail, saml2, samlLogin, samlSPLogin, sessionCounterFail, setAdmin, share, startUpFail`. Fat WAR: all dependency jars in `WEB-INF/lib` (730 in the existing `target/`). | `pom.xml:237-272` |
| `deploy` | `-P deploy` | Same WAR, but `packagingExcludes %regex[WEB-INF/lib/(?!semoss-${ci.version}).*.jar]` makes a thin WAR. maven-assembly-plugin 2.5.3 builds `-libraries.tar.gz` and `-libraries-fips.tar.gz`. Also maven-gpg-plugin 3.2.8 (loopback), maven-source-plugin, maven-javadoc-plugin 2.9.1, central-publishing-maven-plugin 0.8.0 (`publishingServerId=central`). | `pom.xml:273-418` |
| `fips` | `-P dev,fips` / `-P deploy,fips` | Declares bc-fips 2.1.3, bcpkix-fips 2.1.13, bctls-fips 2.1.24 and bcutil-fips 2.1.8 as `provided`, and re-declares sshj 0.41.0 excluding `org.bouncycastle:*`, so no BC jars land in the WAR. The container supplies them from `$JAVA_HOME/lib/fips`. | `pom.xml:419-487` |
| `openapi` | used by `scripts/generate-api` | build dir `target/openapi-build` | `pom.xml:228-236` |

Naming any profile disables `activeByDefault`, hence `-P dev,fips` (`pom.xml:427-429`).

### 2.4 `libraries.xml` and `libraries-fips.xml`

- Both are assembly descriptors used only by `deploy` (`pom.xml:315-346`).
- `libraries.xml` puts `target/<finalName>/WEB-INF/lib/*` into a tar.gz under `WEB-INF/lib/`, excluding `semoss-${ci.version}*.jar` (`libraries.xml:4-15`).
- `libraries-fips.xml` also excludes `bcprov/bcpkix/bcutil-jdk18on-*` and `bc-fips/bcpkix-fips/bcutil-fips/bctls-fips-*` (`libraries-fips.xml:40-60`).
- Why: the thin WAR is byte-identical for standard and FIPS images, and the third-party jars ship as a separate layer. Both tarballs come from one build because "the docker workflows build the standard and -fips images from the same SEMOSS_VERSION" (`pom.xml:319-324`, `libraries-fips.xml:20-39`).
- CI checks that the FIPS tarball has no BC jars and that the standard one does (`.github/workflows/monolith_dev_workflow.yml:132-152`).
- The Docker image builds that consume these tarballs live in `bastion-engine/docker/*` (containers analysis).

### 2.5 Repositories and `settings.xml`

| id | URL | Notes | Evidence |
| -- | --- | ----- | -------- |
| `repo1` | `https://repo.maven.apache.org/maven2` | releases | `pom.xml:490-498` |
| `central-portal-snapshots` | `https://central.sonatype.com/repository/maven-snapshots/` | snapshots | `pom.xml:499-509` |
| `3rdPartyJARs` | `https://maven.semoss.org/repository/3rdPartyJARs` | upstream SEMOSS Nexus | `pom.xml:510-520` |

- `settings.xml` declares one server, `central`, with username `${env.MAVEN_CENTRAL_PORTAL_REPO_USERNAME}` and a password taken from an environment variable (`settings.xml:4-10`). It is used for publishing.
- There is no Bastion-private Maven repo, so the engine snapshot must come from `mvn install` of `bastion-engine` or from Central snapshots.

> Unverified: whether Bastion publishes `org.semoss:semoss` anywhere.

### 2.6 Engine dependency

`org.semoss:semoss:${ci.version}`, classifier `shaded-dependencies` (`pom.xml:655-660`). The server and engine share the `ci.version` value, which CI sets with `versions:set-property` (`monolith_dev_workflow.yml:129`) or `-Dci.version` (`monolith_dev_workflow.yml:77`). Security pins are duplicated from `Semoss/pom.xml` because the engine's `dependencyManagement` is not inherited (`pom.xml:41-75`, `pom.xml:522-653`).

### 2.7 Client UI assets

- The SPA is not in the WAR. Only static fallback pages from `WebContent/` are packaged (`pom.xml:254-267`).
- `WebContent/websocket/` (a manual WebSocket test page) and `WebContent/classes/` (`ESAPI.properties`, `fmConfigurationService*.properties`, a Guice `META-INF/services` file) are not in `warSourceIncludes`, so they don't ship.
- The client (`bastion-client`) has its own packaging. The server refers to it only through `social.properties` `redirect` / `loginRedirect` values.

> Unverified: whether ESAPI or OpenAM config is expected on the classpath at runtime. The image base may supply it.

### 2.8 Build commands (not run here)

All commands are run from `C:\Bastion\bastion-server` in Git Bash or PowerShell.

| Goal | Command | Output |
| ---- | ------- | ------ |
| Engine prerequisite | `mvn clean install -DskipTests`, run in `C:\Bastion\bastion-engine` | `~/.m2/.../semoss-<ver>-shaded-dependencies.jar` |
| Dev WAR | `mvn clean package` | `target/monolith-0.0.1-SNAPSHOT.war`, exploded `target/monolith-0.0.1-SNAPSHOT/` |
| Without tests | `mvn clean package -DskipTests` | same |
| FIPS WAR | `mvn clean package -P dev,fips` | WAR with no BC jars |
| Release (CI) | `mvn -s ./settings.xml --batch-mode versions:set-property -Dproperty=ci.version -DnewVersion=<ver> -DgenerateBackupPoms=false`, then `mvn -s ./settings.xml deploy -P deploy` | thin WAR + 2 tarballs + sources/javadoc, signed |
| OpenAPI | `scripts/generate-api [--semoss PATH] [--skip-semoss-install] [--sdk PATH]` | `target/generator/openapi.json`, `skipped.txt` (`scripts/generate-api:1-60`, `docs/openapi.md:7-10`) |

## 3. Technology stack (declared in this repo)

| Area | Library | Version | Scope | Evidence |
| ---- | ------- | ------- | ----- | -------- |
| Language | Java | 21 | | `pom.xml:108-109` |
| Servlet | `jakarta.servlet-api` | 6.1.0 | provided | `pom.xml:669-674` |
| Descriptor | Jakarta EE web-app schema | 6.0 | | `web.xml:2` |
| Tomcat API | `tomcat-catalina` | 11.0.27 | compile (packaged in the fat WAR) | `pom.xml:663-667` |
| JAX-RS | RESTEasy core + jaxb-provider | 7.0.5.Final | | `pom.xml:44`, `pom.xml:709-738` |
| WebSocket | `jakarta.websocket-api` / `-client-api` | 2.2.0 | | `pom.xml:45`, `pom.xml:691-702` |
| SAML | OpenAM `openam-federation-library` (Fedlet) | 16.1.2 | | `pom.xml:739-776` |
| A2A | `a2a-java-sdk-spec` | 1.1.0.Final | | `pom.xml:675-690` |
| JSON | Gson and `org.json` from the engine (used across resources); `json-sanitizer` 1.2.3; `parsson` 1.1.8; Jackson 3 (`tools.jackson`) pinned 3.1.8 | | `pom.xml:637-651`, `pom.xml:777-787`, `WebUtility.java:127-145` |
| OpenAPI | swagger-jaxrs2-jakarta 2.2.30, swagger-parser-v3 2.1.30 | provided | `pom.xml:788-802` |
| Crypto | BC jdk18on 1.86 (non-FIPS) and BC-FIPS 2.1.x | managed | `pom.xml:54`, `pom.xml:64-70` |
| Other pins | netty 4.1.138.Final, grpc-bom 1.79.0, sshj 0.41.0, tika 3.3.3, lz4 1.11.4, amqp-client 5.37.0, databricks-jdbc 2.8.4, jnr-posix 3.1.8 | managed | `pom.xml:52-74`, `pom.xml:522-653` |
| Windows SSO | Waffle (from the engine) | | `SemossNegotiateSecurityFilter.java:42`, `UserResource.java:2096-2131` |
| Encoding | OWASP Encoder (`Encode.forHtml`) | | `AdminStartupFilter.java:72` |
| Logging | Log4j2 with MDC (`ThreadContext`) | | `DBLoader.java:83-89`, `DBLoader.java:132-136` |
| Tests | JUnit Jupiter 6.0.0, Mockito 5.18.0, byte-buddy 1.17.6 | test | `pom.xml:61-63`, `pom.xml:803-834` |

The runtime Tomcat comes from the base image (`quay.io/semoss/semoss-dev:6.1.0-SNAPSHOT-*` in `local-docker-testing/Dockerfile:1`; Bastion images are in `bastion-engine/docker`).

## 4. Repository structure

```
bastion-server/
  pom.xml  libraries.xml  libraries-fips.xml  settings.xml  README.md  LICENSE  .gitignore
  .github/workflows/monolith_dev_workflow.yml     upstream GitHub Actions (section 12)
  docs/            endpoints.md  openapi.md  catalog-image-uploads.md
  scripts/         generate-api (bash: OpenAPI document + optional TS SDK regeneration)
  local-docker-testing/
    Dockerfile, Dockerfile.fips                  overlay local WAR on quay.io/semoss/semoss-dev base
    createLocalDockerScript.sh, createLocalFipsDockerScript.sh, fips-check.sh
    local-docker-compose/ (README, init.sql, init-bucket.sh, 4 compose variants)
    local-docker-compose-fips/ (README, 4 compose variants)
  WebContent/
    WEB-INF/web.xml
    login/ logout/ setAdmin/ noUserFail/ startUpFail/ sessionCounterFail/ accountLocked/ error/   fallback pages
    saml2/jsp/saml2error.jsp  samlLogin/  samlSPLogin/
    share/ (+ resource/tableauConnector)          share page, Tableau WDC
    websocket/                                   test page (not packaged)
    classes/                                     ESAPI, i18n, Guice service (not packaged)
  src/
    license/                       header for license plugin
    prerna/auth/                   CACReader, PIVReader, SecurityBootstrapUtils (first-admin helpers, Bastion)
    prerna/graph/utility/          MsGraphUtility
    prerna/mcp/                    MCPReaper
    prerna/remoteviewer/           RemoteBrowserSessionController (/api/browser-sessions), RemoteBrowserSessionWebSocket (/browserSocket/{id})
    prerna/semoss/web/app/         JAX-RS Applications: Monolith, Admin, GitHub, MicrosoftGraph, Health
    prerna/semoss/web/form/        FormResource (legacy RDF forms)
    prerna/semoss/web/github/      GitHub App integration
    prerna/semoss/web/ms/          Microsoft Graph subscriptions/notifications/photo
    prerna/semoss/web/openapi/     OpenApiExporter
    prerna/semoss/web/services/config/  HealthResource, ServerConfigurationResource, AdminConfigService, ServerConfig
    prerna/semoss/web/services/local/   core resources (auth, Pixel, project, engine-type routes, LLM compat, MCP, A2A, session, scheduler, share, portal)
    prerna/semoss/web/services/local/auth/  user/admin/group/batch/capability/model-usage/password-verification resources
    prerna/semoss/web/services/remote/  CentralNameServer (legacy)
    prerna/semoss/web/services/saml/    SamlVerifierServlet, IdpSSOServlet, SPSSOServlet, SamlDataObject(Mapper)
    prerna/upload/                 FileUploader, ImageUploader, CatalogImageUploader, AbstractUploader
    prerna/web/conf/               filters, listeners, PortalGrants; util/ (SSOUtil, CACTrackingUtil, UserFileLogUtil)
    prerna/web/requests/           MultiReadHttpServletRequest, OverrideParametersServletRequest
    prerna/web/services/util/      WebUtility, ModelPixelExecutor, Graph/TupleStreamingOutput, CatalogImageResponse
    prerna/websocket/              InsightWebsocket (/insightSocket), SocketSessionHandler(+Factory), FileStreamer, ClaudeCodeHistoryStreamer, WSConfigurator
  test/                            JUnit 5 mirrors of src packages; test/openapi fixtures
  target/                          build output (gitignored)
```

## 5. web.xml inventory

### 5.1 Filter chain (mapping order = execution order)

| # | Filter | Class | URL pattern | Active | Behaviour | Evidence |
| - | ------ | ----- | ----------- | ------ | --------- | -------- |
| 1 | SetCharacterEncoding | Tomcat `SetCharacterEncodingFilter` | `/*` | yes | UTF-8 | `web.xml:22-33` |
| 2 | CustomRestCsrfPreventionFilter | `prerna.web.conf.CustomRestCsrfPreventionFilter` (extends Tomcat `RestCsrfPreventionFilter`) | `/*` | yes | Runs `PortalHostFilter` first. Then, unless the path is under `excluded-paths` (`/api/model/openai, /api/ext, /api/model/anthropic, /api/model/ollama`) or is a portal request: sets session attribute `csrf=true` and applies Tomcat REST CSRF (client fetches a token with header `X-CSRF-Token: Fetch`, then sends it on modifying requests). `denyStatus=403`, `pathsAcceptingParams=/*`. Matching uses the normalized servletPath+pathInfo. | `web.xml:34-57`, `CustomRestCsrfPreventionFilter.java:56-113` |
| 3 | HeaderSecurityFilter | Tomcat `HttpHeaderSecurityFilter` | `/*` | yes | HSTS 31536000 + includeSubDomains, X-Frame-Options SAMEORIGIN, nosniff | `web.xml:58-89` |
| - | CorsFilter | Tomcat `CorsFilter` | `/*` | commented | origins `*`, credentials false | `web.xml:90-124` |
| 4 | StartUpSuccessFilter | `prerna.web.conf.StartUpSuccessFilter` | `/*` | yes | Runs `PortalHostFilter` again and clears `ThreadStore`. Skips `/health*`. Sets logging MDC. If `DBLoader.isStartupSuccess()` is false, returns `sendError(302)` with a `redirect` header to `/startUpFail/`. | `web.xml:126-133`, `StartUpSuccessFilter.java:54-116` |
| 5 | NoUserExistsFilter | `prerna.web.conf.NoUserExistsFilter` | `/api/*` | yes | While `SMSS_USER` is empty: if env `SMSS_INITIAL_ADMIN` is set, registers that id as admin; otherwise returns 302 with a `redirect` header to `/setAdmin/`. Exempt paths: `config`, `config/fetchCsrf`, `auth/createInitialAdmin`. | `web.xml:136-143`, `NoUserExistsFilter.java:57-101`, `ResourceUtility.java:76-78` |
| 6 | SessionCounterExceededFilter | `prerna.web.conf.SessionCounterExceededFilter` | `/*` | `sessionLimit=-1` so off | Caps active sessions for new users (`/sessionCounterFail/`) | `web.xml:148-160`, `SessionCounterExceededFilter.java:62-121` |
| 7 | MemoryCheckFilter | `prerna.web.conf.MemoryCheckFilter` | `/api/*` | needs RDF_Map `CHECK_MEM=true` + `USER_MEM_LIMIT` + `MEM_PROFILE_SETTINGS` | Refuses new users when free memory is low | `web.xml:163-170`, `MemoryCheckFilter.java:111-164` |
| 8 | ShareSessionFilter | `prerna.web.conf.ShareSessionFilter` | `/*` | yes | `?sessionToken=` on a request without a user. A share-session token swaps the session cookie (and the LB route cookie from RDF_Map `LOAD_BALANCER_COOKIE_NAME`). A share-auth token logs the user in. Then redirects (GET 302, POST 307) to the URL without the token, honouring env `MONOLITH_PREFIX`. | `web.xml:173-180`, `ShareSessionFilter.java:62-207` |
| 9 | ApiUserLoginFilter | `prerna.web.conf.ApiUserLoginFilter` | `/*` | needs `api_user` login enabled | `Authorization: Basic base64(clientId:secret)` for admin-created robot users. Skips `api/model/openai` and `api/ext/`. | `web.xml:183-190`, `ApiUserLoginFilter.java:65-133` |
| 10 | UserAccessKeyFilter | `prerna.web.conf.UserAccessKeyFilter` | `/*` | yes | `Bearer <oauth token>` (+ optional `Bearer-Provider` header, otherwise the only OAuth provider) checked through the provider's `<prefix>userinfo_url`. Or `Basic accessKey:secretKey` personal access keys, if `accessKeysAllowed(provider)`. Skips openai/anthropic/ext. | `web.xml:193-200`, `UserAccessKeyFilter.java:63-254` |
| 11 | OpenAIFilter | `prerna.web.conf.OpenAIFilter` | `/api/model/openai/*`, `/api/ext/*`, `/api/model/anthropic/*`, `/api/model/ollama/*` | yes | `Authorization: Bearer accessKey:secretKey`; for Anthropic, `x-api-key` | `web.xml:203-222`, `OpenAIFilter.java:56-149` |
| 12 | CodeAssistantFilter | `prerna.web.conf.CodeAssistantFilter` | same 4 patterns | yes | Only if the client IP is localhost (first value of `X-Forwarded-For`, then `X-Real-IP`, then remoteAddr). Token `accessKey:secretKey[:room-<id>]` from `Bearer` or `x-api-key`, validated against the engine's in-memory `LocalUserStore` (temporal keys for local agents). Sets request attribute `roomId`. | `web.xml:225-244`, `CodeAssistantFilter.java:54-165` |
| 13 | SchedulerFilter | `prerna.web.conf.SchedulerFilter` | `/api/schedule/*` | yes | Quartz callback. Checks a one-time `execId`, jobId and group in the scheduler DB, builds a `User` from the `userAccess` param (`PROVIDER:id,...`), removes the exec id. Unknown requests get an empty response with no status set. | `web.xml:247-254`, `SchedulerFilter.java:55-105` |
| - | SSOFilter / SPSSOFilter | `prerna.web.conf.SSOFilter` | `/api/*` | commented | SAML redirect (loginPath `/samlLogin/` or `/samlSPLogin/`) | `web.xml:256-319` |
| - | CACFilter | `prerna.web.conf.CACFilter` | `/api/*` | commented | DoD CAC client certificate | `web.xml:321-359` |
| - | PIVFilter | `prerna.web.conf.PIVFilter` | `/api/*` | commented | PIV client certificate | `web.xml:361-399` |
| - | SecurityFilter + WaffleFilter | `SemossNegotiateSecurityFilter`, `WaffleFilter` | `/api/*` | commented | Windows Negotiate/NTLM | `web.xml:401-474` |
| 14 | NoUserInSessionFilter | `prerna.web.conf.NoUserInSessionFilter` | `/api/*` | yes | The main gate. With no session user (or a user with no logins), the model/ext APIs get a 401 JSON body in OpenAI, Anthropic or Ollama error shape. Any other request with a Referer gets `sendError(302)` + `redirect` header (referer + login extension) and the user-less session is dropped. With no Referer: stores the URL in the session and does `sendRedirect` to `loginRedirect` (`social.properties`) or `/noUserFail/`. Whitelist in `ResourceUtility.allowAccessWithoutLogin`. | `web.xml:477-484`, `NoUserInSessionFilter.java:64-164`, `ResourceUtility.java:80-113` |
| 15 | AdminStartupFilter | `prerna.web.conf.AdminStartupFilter` | `/adminconfig/*` | yes | Allows the call only while `SMSS_USER` is empty; otherwise 404, or a redirect if one is set | `web.xml:486-493`, `AdminStartupFilter.java:54-82` |
| - | UserExistsFilter | | `/api/*` | commented | only pre-registered users (optional group whitelist) | `web.xml:495-509` |
| - | SetAdminSessionTimeoutFilter | | `/api/*` | commented | admin-specific timeout (120) | `web.xml:511-525` |
| 16 | PublicHomeCheckFilter | `prerna.web.conf.PublicHomeCheckFilter` | `/public_home/*` | yes | Serves app portals (`public_home/<projectId>/...`). The project must be global or `userCanViewProject`. The preview folder is editor-only. Publishes the portal if needed, supports Range requests and Tomcat sendfile, sets `Cache-Control: private, no-store`, and writes audit failures. | `web.xml:527-534`, `PublicHomeCheckFilter.java:91-150`, `233-256`, `316-342` |
| - | FilespaceAccessFilter | | | commented, class absent | | `web.xml:536-545` |

Unmapped classes in `prerna/web/conf`: `AccountLockedFilter` (redirects locked accounts to `/accountLocked/`), `TestFilter`, `UTFEncodeFilter`.

`PortalHostFilter` is not a web.xml filter. It is called from filters 2 and 4 because "deployments overlay Bastion's classes on the upstream image, whose web.xml they don't change" (`PortalHostFilter.java:73-75`, `CustomRestCsrfPreventionFilter.java:84-86`, `StartUpSuccessFilter.java:52-57`). Bastion deploys by overlaying compiled classes on an upstream image; see `bastion-support` `deploy-bastion-dev.sh` (support analysis).

### 5.2 Servlets

| Servlet | Class | Mapping | Content | Evidence |
| ------- | ----- | ------- | ------- | -------- |
| MainApplication | RESTEasy `HttpServletDispatcher` | `/api/*` (prefix `/api`) | `MonolithApplication`, 45 resource classes | `web.xml:549-564`, `MonolithApplication.java` |
| GitHubApplication | dispatcher | `/github/*` | `GitHubService`, `AdminGitHubService` | `web.xml:566-581` |
| MicrosoftGraphApplication | dispatcher | `/msgraph/*` | subscription, notification and photo services | `web.xml:583-598` |
| HealthApplication | dispatcher | `/health/*` | `HealthResource` | `web.xml:600-615` |
| SamlVerifierServlet | `prerna.semoss.web.services.saml.SamlVerifierServlet` | `/saml/config/fedletapplication` | SAML ACS; init params `useSAMLGroupWhitelist`, `useSAMLAttributeWhitelist` = false | `web.xml:617-632` |
| AdminApplication | dispatcher | `/adminconfig/*` | `AdminConfigService` | `web.xml:634-649` |
| IdpSSOServlet | `@WebServlet("/IdpSSOServlet")` | `/IdpSSOServlet` | IdP-initiated SAML | `IdpSSOServlet.java:69` |
| SPSSOServlet | `@WebServlet("/SPSSOServlet")` | `/SPSSOServlet` | SP-initiated SAML | `SPSSOServlet.java:69` |

`web.xml` is not `metadata-complete`, so `@WebServlet`, `@WebListener` and `@ServerEndpoint` are scanned.

Consequence: `/github/*`, `/msgraph/*`, `/health/*`, `/adminconfig/*`, `/insightSocket`, `/browserSocket/*` and `/public_home/*` are not behind `NoUserInSessionFilter` (which only covers `/api/*`). Each does its own checks:
- GitHub: `GitHubAdminGuard` / `GitHubProjectGuard`; the webhook checks the `X-Hub-Signature-256` HMAC (`GitHubService.java:725-750`, `GitHubAdminGuard.java:40-75`).
- MS Graph: validation token, and the notification body is used only to decide what to re-read (`MicrosoftGraphNotificationService.java:84-131`).
- WebSockets: `onOpen` checks the session user.

### 5.3 Listeners

| Order | Listener | Type | Role | Evidence |
| ----- | -------- | ---- | ---- | -------- |
| 1 | `prerna.web.conf.DBLoader` | ServletContextListener | boots the engine (section 7) | `web.xml:689-691` |
| 2 | `prerna.web.conf.UserDBLoader` | ServletContextListener | if env `ZKClient.ZK_SERVER` (or its upper case) is set, publishes the container to ZooKeeper; unpublishes on destroy | `web.xml:692-694`, `UserDBLoader.java:43-71` |
| 3 | `prerna.semoss.web.github.GitHubLifecycleListener` | ServletContextListener | stops the `github-project-sync` executor | `web.xml:695-697`, `GitHubService.java:85-110` |
| - | `prerna.web.conf.UserSessionLoader` | `@WebListener` HttpSessionListener | session-destroy cleanup (6.5) | `UserSessionLoader.java:68-234` |

### 5.4 Context params and session config

| Param | Repo value | Read at | Meaning |
| ----- | ---------- | ------- | ------- |
| `isLog4jAutoInitializationDisabled` | false | log4j-web | |
| `log4jConfiguration` | `file:///C:/workspace/Semoss/log4j2.xml` | log4j-web | developer path (`web.xml:656-659`) |
| `admin-set-publisher` | false | `DBLoader.java:154-158` | admin controls publishers |
| `admin-set-exporter` | absent, so false | `DBLoader.java:161-165` | admin controls exporters |
| `use-logout-page` | false | `DBLoader.java:168-173` | `/logout/` page instead of login |
| `custom-logout-url` | empty | `DBLoader.java:176-181` | needs `use-logout-page` |
| `file-upload` | `C:\\workspace\\Semoss\\` | uploaders/engine | upload dir |
| `temp-file-upload` | `C:\\Temp` | `AbstractUploader.java:163-164` (falls back to `java.io.tmpdir`) | temp dir |
| `RDF-MAP` | `C:/workspace/Semoss/RDF_Map.prop` | `DBLoader.java:151` | SEMOSS home properties |

Session settings: timeout 120 minutes, cookie `monolith`, `http-only=false`, `secure=false` (`web.xml:698-705`). The repo's web.xml is a developer template. The local Dockerfile keeps the base image's web.xml (`local-docker-testing/Dockerfile:6-21`), so the real container descriptor (context path `/Monolith`, the image's `RDF-MAP`, presumably `/opt/semosshome/RDF_Map.prop`) comes from the image.

> Unverified: the exact `RDF-MAP` and cookie settings in the production image's web.xml. Check `bastion-engine/docker/Dockerfile.tomcat`.

## 6. Request lifecycle

### 6.1 Filter chain diagram

```mermaid
flowchart TD
  C[Browser / SDK / agent] --> T[Tomcat connector]
  T --> F1[SetCharacterEncoding]
  F1 --> P1{PortalHostFilter<br/>PORTAL_ORIGIN set?}
  P1 -- portal host, bad token --> R401[401/403/404 JSON]
  P1 -- ok / not configured --> F2[RestCsrfPrevention<br/>unless excluded or portal]
  F2 -- bad/missing X-CSRF-Token --> R403[403]
  F2 --> F3[HttpHeaderSecurity HSTS, XFO, nosniff]
  F3 --> F4[StartUpSuccessFilter<br/>skip /health]
  F4 -- startup failed --> SF[302 redirect /startUpFail/]
  F4 --> F5[NoUserExistsFilter /api]
  F5 -- no users --> SA[302 redirect /setAdmin/ or SMSS_INITIAL_ADMIN]
  F5 --> F6[SessionCounter / MemoryCheck]
  F6 --> F8[ShareSessionFilter ?sessionToken]
  F8 --> F9[ApiUserLogin Basic]
  F9 --> F10[UserAccessKey Bearer/Basic]
  F10 --> F11[OpenAIFilter + CodeAssistantFilter<br/>model/ext paths only]
  F11 --> F13[SchedulerFilter /api/schedule]
  F13 --> F14{NoUserInSessionFilter /api<br/>user in session?}
  F14 -- no --> NU[401 JSON for model APIs<br/>else 302 redirect]
  F14 -- yes --> D[RESTEasy HttpServletDispatcher /api]
  D --> RES[Resource class e.g. NameServer]
  RES --> ENG[Engine: Insight, PixelJobRunner, reactors]
```

How to read it:
- Tomcat runs the filters in web.xml mapping order.
- `PortalHostFilter` runs inside the CSRF filter and again inside `StartUpSuccessFilter`.
- Filters 8-12 do not reject. They only try to put a `User` into the session from a share token, Basic or Bearer credentials, access keys or local agent keys.
- `NoUserInSessionFilter` is the single gate that rejects unauthenticated `/api/*` calls.
- RESTEasy routes to resources; resources run Pixel in the engine.
- Redirects are usually `sendError(302)` with a custom `redirect` header that the client follows, rather than a `Location` header.

### 6.2 Pixel execution (`POST /api/engine/runPixel`)

1. `NameServer.runPixelSync` gets the session user and returns 401 if there is none (`NameServer.java:165-202`).
2. It reads the LB route cookie (RDF_Map `LOAD_BALANCER_COOKIE_NAME`).
3. It parses `insightId`, `expression`, `tz` and `dropLogging` from JSON or form data (`NameServer.java:204-284`).
4. `insightId` empty, `new` or `undefined` creates a new `Insight`, binds it to the portal app if any, and puts it in `InsightStore`. Otherwise it loads the insight from `InsightStore` (`NameServer.java:295-325`).
5. It adds the insight to the session hash and sets the user and timezone. The default comes from `Utility.getApplicationTimeZoneId()`.
6. `runPixelJob`: `PixelJobManager.makeJob`, `jobRunner.addPixel`, `jobRunner.run()` (synchronous on the request thread), then `PixelStreamUtility.collectPixelData` as a `StreamingOutput` with no-cache headers. Errors are passed through `SecretRedactor.redactError` (`NameServer.java:826-866`).
7. With `dropLogging=true` the job is cleared. Insight cleanup is left to session end.
8. Async variant: `runPixelAsync` starts the job on a virtual thread and returns `jobId`. The job id is stored as a session attribute. Clients then poll `/result`, `/status`, `/console`, `/error`, `/partial`, `/pixelJobStreaming` and `/terminate`, each with a portal job check (`NameServer.java:889-1072`, `1073-1300`).
9. Agent runs: `POST /api/engine/agentRunStreaming` drains `AgentRunStreamService` events, scoped by user (`NameServer.java:1233-1278`).
10. Engine-type routes (`/api/model-{id}`, `/vector-{id}`, `/database-{id}` and so on) use `ResourceUtility.runPixel`, which builds a throw-away insight and maps a Pixel error to HTTP 400 (`ResourceUtility.java:335-392`). `/model-{id}/llmStreaming` produces `text/event-stream` (`ModelEngineResource.java:123-127`).

```mermaid
sequenceDiagram
  participant UI as Client
  participant F as Filter chain
  participant NS as NameServer
  participant IS as InsightStore
  participant JM as PixelJobManager/Runner (engine)
  participant PSU as PixelStreamUtility
  UI->>F: POST /Monolith/api/engine/runPixel (insightId, expression, X-CSRF-Token, cookie)
  F->>NS: request with session User
  NS->>IS: get(insightId) or put(new Insight)
  NS->>NS: PortalHostFilter.bindInsight, setUser, tz
  NS->>JM: makeJob(insightId, insight, sessionId, routeId); addPixel; run()
  JM-->>NS: PixelRunner results
  NS->>PSU: collectPixelData(runner, job)
  PSU-->>UI: 200 JSON stream {insightID, pixelReturn[...]}
  NS->>JM: setStatus COMPLETE; clearJob/removeJob (dropLogging)
```

How to read it: the request carries the session cookie and CSRF token through the filters. NameServer resolves or creates the insight, the engine runs the Pixel synchronously, and the result is streamed as JSON. Job bookkeeping is cleared afterwards.

Risk: for an existing `insightId`, `runPixelSync` does not check that the insight belongs to the caller's session or user. It calls `insight.setUser(user)` on whatever the store returns (`NameServer.java:314-330`). Insight ids are random UUIDs. This is upstream behaviour; WebSockets do check session ownership (`InsightWebsocket.java:99-104`).

### 6.3 Main REST resources (base `/Monolith/api` unless noted)

| Area | Path family | Class | Notable methods |
| ---- | ----------- | ----- | --------------- |
| Pixel | `/engine/*` | `NameServer` | `runPixel`, `runPython`, `runReactorMCP`, `getPipeline`, `runPixelAsync`, `result`, `status`, `console`, `error`, `partial`, `pixelJobStreaming`, `agentRunStreaming`, `terminate`, `downloadFile`, `all`, `add`, `e-{engine}` (legacy subresource) (`NameServer.java:107-1500`) |
| Auth/login | `/auth/*` | `UserResource` | `logins`, `logout/{provider}`, `userinfo/{provider}`, `login/{provider}` (+ named providers), `login` (native), `loginLDAP`, `changeADPassword`, `loginLinOTP`, `createUser`, `createInitialAdmin`, `createAPIUser`, `loginsAllowed`, `loginProperties`, `modifyLoginProperties/{provider}`, `modifyAllLoginProperties`, `getAllLoginProperties`, `whoami` |
| Session | `/session/*` | `SessionResource` | `active`, `cleanSession`, `cancelCleanSession`, `invalidateSession`, `insights` |
| Config | `/config`, `/config/fetchCsrf`, `/config/endpoints` | `ServerConfigurationResource` | platform flags, logins, `setupRequired`, `csrf`, theme, metakeys; runtime endpoint list (Admin* classes hidden from non-admins) (`ServerConfigurationResource.java:85-450`) |
| Engines (generic) | `/e-{engineId}/*` | `EngineRouteResource` | `type`, `updateSmssFile`, `image/upload`, `image/download` |
| Database | `/database-{id}/*` | `DatabaseEngineResource` | `type`, `reload`, `query` |
| Storage | `/storage-{id}/*` | `StorageEngineResource` | `list`, `listDetails`, `delete` |
| Model | `/model-{id}/*` | `ModelEngineResource` | `llm`, `llmStreaming` (SSE), `embeddings`, `vision` |
| Vector | `/vector-{id}/*` | `VectorEngineResource` | `query`, `listDocuments`, `removeDocument` |
| Function | `/function-{id}/*` | `FunctionEngineResource` | `execute`, `definition` |
| Project | `/project-{id}/*` | `ProjectResource` | `updateSmssFile`, `runReactor/{reactorName}`, `landing`, `downloadProjectAsset/{relPath}`, `embedLogo`, image up/download, `jdbc`, `jdbc_json`, `jdbc_csv` |
| App portal | `/app/portal` | `AppPortalResource` (Bastion) | issues portal URL + app token (`AppPortalResource.java:52-163`) |
| Upload | `/uploadFile/*` | `FileUploader` | `headerCheck`, `baseUpload`, `userAssetsUpload`, `projectAssetsUpload`, `engineAssetsUpload` |
| Images | `/images/*` | `ImageUploader` | engine, project, insight and database image upload/delete |
| Insight exec / share | `/exec/a-{appId}/i-{insightId}`, `/share/i-{insightId}` | `ExecuteInsightResource`, `ShareInsightResource` | |
| Scheduler | `/schedule/executePixel` | `SchedulerResource` | behind `SchedulerFilter` |
| Themes | `/themes/*` | `AdminThemeResource` | |
| Permissions | `/auth/{engine,project,insight,user,group,permissionBatch}/*`, `/auth/group/{engine,project,insight}/*`, `/auth/user/verifyPassword` | `*AuthorizationResource`, `PermissionBatchResource`, `PasswordVerificationResource` | about 150 methods |
| Admin | `/auth/admin/{engine,project,insight,user,group,permissionBatch,modelUsage,capability}/*` | `Admin*Resource` | e.g. `/auth/admin/user/isAdminUser`, `setUserRole`, `effectiveAccess`, `setUserLocked`; `/auth/admin/capability/setOverride` |
| LLM compatibility | `/model/openai/{v1/}chat/completions, responses, images/generations, completions, embeddings, models, models/{id}`; `/model/anthropic/v1/messages`; `/model/ollama/{api/}chat, generate, embeddings` | `OpenAIEndpoints`, `AnthropicEndpoints`, `OllamaEndpoints`, via `ModelPixelExecutor` (LLM Pixel, usage-limit 429/503) | SSE when `stream=true` (`OpenAIEndpoints.java:104-260`) |
| MCP | `/ext/mcp/{toolbox_id}/comms` (GET/POST) | `MCPResource` | |
| A2A | `/ext/a2a/workspace/{workspaceId}/.well-known/agent-card.json`, `/rpc` | `A2AResource` | RDF_Map `A2A_ENABLED`, `A2A_DEFAULT_MODEL_ID`, `A2A_AGENT_CARD_BASE_URL` (`A2AResource.java:267`, `997`, `1013`) |
| Remote browser | `/browser-sessions`, `/{id}/steps`, `/{id}/recording`, `/{id}/recording/save`, `/{id}` | `RemoteBrowserSessionController` | Playwright sessions (`RemoteBrowserSessionController.java:71-368`) |
| Legacy | `/form/*`, `/authorization/searchForUser`, `/engine/central*`, `mediawiki/tags` | `FormResource`, `AuthorizationResource`, `NameServer` | |
| GitHub (`/Monolith/github`) | `available`, `install/{app,callback,installations,repos,branches,select}`, `user/{authorize,callback}`, `project/{link,branch}`, `webhook`, `manifest/{new,callback,apps,projects,app}` | `GitHubService`, `AdminGitHubService` | |
| MS Graph (`/Monolith/msgraph`) | `notifications/messages`, `notifications/events`, `available`, `subscribe`, `renew`, `subscription`, `subscriptions`, `photo` | `MicrosoftGraph*Service` | |
| Health (`/Monolith/health`) | `/`, `/ready`, `/details` | `HealthResource` | 6.4 |
| Bootstrap (`/Monolith/adminconfig`) | `setInitialAdmins` | `AdminConfigService` | `ids` JSON list, only while there are no users (`AdminConfigService.java:54-92`) |

Error convention: `ResourceUtility.respond` / `respondAsAdmin` map `IllegalAccessException` to 403, `IllegalArgumentException` to 400 and others to 500, with `errorMessage` / `techErrorMessage`, and log endpoint, user and action (`ResourceUtility.java:188-261`). Serialization uses Gson (`WebUtility.java:127-145`, `214-240`).

### 6.4 Health endpoints

| Endpoint | Behaviour | Evidence |
| -------- | --------- | -------- |
| `GET /Monolith/health/` | liveness, always `{"status":"UP"}` 200 | `HealthResource.java:63-71` |
| `GET /Monolith/health/ready` | 200 `READY` once `DBLoader` finished a full successful startup, else 503 `NOT_READY` | `HealthResource.java:78-89`, `DBLoader.java:361` |
| `GET /Monolith/health/details` | per-resource UP/DOWN/DISABLED for localMaster, security (required), scheduler, userTracking, auditLogs, modelInferenceLogs, notification (conditional on flags); 503 if any is DOWN | `HealthResource.java:97-131` |

None of them create a session, and `StartUpSuccessFilter` lets them through even after a failed start (`HealthResource.java:42-53`, `StartUpSuccessFilter.java:88-94`). They still pass through the CSRF, header and portal filters (GET is CSRF-exempt).

### 6.5 Session end (`UserSessionLoader.sessionDestroyed`)

Session end triggers the following, in order (`UserSessionLoader.java:96-234`):
1. Logs whether the end was a logout or a timeout, and calls `removeUserMemory`.
2. Syncs user assets (`SyncUserAssetsThread`).
3. Drops every insight of the session and clears MCP locks.
4. Deletes the session cache folder.
5. Clears MCP/A2A insights.
6. Removes the agent sub-user from `LocalUserStore`.
7. Stops the user's Rserve.
8. Shuts down the Python, Java and Node worker processes.
9. Removes the chroot folder (if `CHROOT_ENABLE`).
10. Pushes room folders to cloud storage in cluster mode and evicts Redis room projections.
11. Closes Playwright sessions.
12. Records logout in user tracking and the audit trail.

## 7. Startup (`DBLoader.contextInitialized`)

Static initializer: sets `java.awt.headless=true` and `log4j2.isThreadContextMapInheritable=true` (`DBLoader.java:77-84`).

Startup, in order (`DBLoader.java:131-362`):
1. Sets MDC values `STARTUP`/`SYSTEM`.
2. Records the context path in `ChromeDriverUtility`.
3. Reads the `RDF-MAP` context param.
4. Normalizes `admin-set-publisher`, `admin-set-exporter`, `use-logout-page` and `custom-logout-url`.
5. Takes the session cookie name from `SessionCookieConfig` (default `JSESSIONID`, `monolith` in the repo's web.xml).
6. Sets `file.separator=/`.
7. `InternalUtility.loadCoreProp(rdfPropFile)`. Env var overlay onto RDF_Map is engine logic; see the engine analysis.
8. Optionally kills Rserve (`RserveUtil.R_KILL_ON_STARTUP`).
9. Pushes `ADMIN_SET_PUBLISHER`, `ADMIN_SET_EXPORTER`, `USE_LOGOUT_PAGE`, `SESSION_ID_KEY` and `CONTEXT_PATH_KEY` into DIHelper.
10. Loads engines through the file watchers named by `ENGINE_WEB_WATCHER` in RDF_Map (`<watcher>`, `_DIR`, `_EXT`, `_ETYPE`), each watcher on its own daemon thread (`DBLoader.java:364-402`).
11. Startup checks: localMaster and security are always required; scheduler unless `SCHEDULER_FORCE_DISABLE`; userTracking if `USER_TRACKING_ENABLED`; audit if `AUDIT_LOGS_DATABASE_ENABLED`; model inference logs if `MODEL_INFERENCE_LOGS_ENABLED`; notification if `NOTIFICATION_DATABASE_ENABLED`. Any failure sets `startupSuccess=false` and returns early, and `StartUpSuccessFilter` then redirects users to `/startUpFail/`.
12. Loads projects through `PROJECT_WATCHER`.
13. Runs scheduler trigger-on-load jobs.
14. `ExpiredAccessRemoval.startSchedule()` (Bastion-merged #481).
15. Pulls engine and project images from cloud storage, one thread per catalog type.
16. If `CHROOT_ENABLE`, warms the chroot template and waits for it.
17. If the Node tool is enabled, runs `npm ci` on a daemon thread.
18. `ReactorFactory.load()`.
19. Sets `startupComplete=true`, which makes readiness return 200.

After `DBLoader`: `UserDBLoader` publishes to ZooKeeper if `ZK_SERVER` is set, then `GitHubLifecycleListener` runs.

Shutdown (`DBLoader.java:404-501`) drops insights, interrupts and joins the watchers, closes loaded engines and the system DBs, shuts down Quartz, closes Playwright sessions and stops R.

## 8. Authentication and sessions

### 8.1 Providers

| Mechanism | Entry | Enabled by | Evidence |
| --------- | ----- | ---------- | -------- |
| Native username/password | `POST /api/auth/login` (form `username`, `password`, `redirect`, `disableRedirect`) | `social.properties` native login allowed | `UserResource.java:1339-1430` |
| Native registration | `POST /api/auth/createUser` | native registration allowed | `UserResource.java:1659` |
| First admin (Bastion) | `POST /api/auth/createInitialAdmin` (username, name, email, password), only while there are no users; password policy enforced first, then promoted to admin | | `UserResource.java:1730-1800`, commit `9353ca9b` |
| First admin (upstream) | env `SMSS_INITIAL_ADMIN`, or `POST /adminconfig/setInitialAdmins` | | `NoUserExistsFilter.java:66-101`, `AdminConfigService.java:61-92` |
| OAuth2/OIDC | `GET /api/auth/login/{provider}`: adfs, dropbox, github, gitlab, google, linkedin, ms/microsoft, okta, salesforce, servicenow, siteminder, surveymonkey, twitter, plus `GENERIC` for any configured prefix; dynamic `login2/{jira,salesforce,servicenow}` | `<prefix>` login allowed in `social.properties`; per-provider `<prefix>_*` keys | `UserResource.java:573-1335` |
| LDAP / AD | `POST /api/auth/loginLDAP`, `POST /api/auth/changeADPassword` | ldap allowed; `ldap_auto_add` | `UserResource.java:1436-1580` |
| LinOTP | `POST /api/auth/loginLinOTP`, `resetLinOTPFailCounter` | `linotp_auto_add`, `linotp_check_ad` | `UserResource.java:1528-1640` |
| SAML (Fedlet) | `SamlVerifierServlet` at `/saml/config/fedletapplication`, `IdpSSOServlet`, `SPSSOServlet`, optional `SSOFilter` | RDF_Map `SAML_PROP_LOC`, `SAML_FEDERATION_LOG_PATH`; fedlet home under `user.home/fedlet` | `SamlVerifierServlet.java:146`, `SSOUtil.java:237-247` |
| CAC / PIV / Windows | commented filters | web.xml | section 5.1 |
| API user (robot) | `Authorization: Basic clientId:secret`; created by `POST /api/auth/createAPIUser` (admin-only if `Utility.getApplicationAdminOnlyCreateAPIUser()`) | `api_user` allowed | `ApiUserLoginFilter.java`, `UserResource.java:1810-1840` |
| Personal access keys | `Basic accessKey:secretKey` (any path) or `Bearer accessKey:secretKey` (model/ext) | `accessKeysAllowed(provider)` | `UserAccessKeyFilter.java:200-245`, `OpenAIFilter.java:98-140` |
| OAuth bearer pass-through | `Bearer <provider token>` + `Bearer-Provider` | provider allowed and has a token filler | `UserAccessKeyFilter.java:103-199` |
| Local agent keys | localhost `Bearer`/`x-api-key` against `LocalUserStore` | | `CodeAssistantFilter.java` |
| Share token | `?sessionToken=` | share records in the security DB | `ShareSessionFilter.java` |
| Scheduler | `execId` one-time token | Quartz | `SchedulerFilter.java` |

`social.properties` keys referenced from this repo:
- `redirect` (`UserResource.java:2059`) and `loginRedirect` (through `getLoginRedirect`)
- per-provider `<prefix>_userinfo_url`, `<prefix>_beanProps`, `<prefix>_jsonPattern`, `<prefix>_auto_add` (default true), `<prefix>_sanitizeUserResponse` (`UserAccessKeyFilter.java:171-186`, `UserResource.java:1236`)
- `ldap_auto_add`, `linotp_auto_add`, `linotp_check_ad`
- logins-allowed flags such as `native`, `ldap`, `api_user` and each provider label (`getLoginsAllowed()`)
- SAML attribute names (`getSamlAttributeNames`) and the SMTP engine (`getSmtpEngine`)

Client IDs, secrets and authorize URLs are read inside the engine's token fillers (`IAccessTokenFiller`). Admins can change login properties at runtime through `/auth/modifyLoginProperties/{provider}` and `/auth/modifyAllLoginProperties`.

### 8.2 OAuth flow details

The flow is in `loginGeneric` (`UserResource.java:1192-1335`):
1. Refuses the provider unless it is allowed.
2. Resolves provider aliases.
3. Sets the default `redirect_uri` from the current callback URL.
4. Stores a `redirect` and the `disableRedirect` flag in the session.
5. On the first call: generates a UUID `state` (stored as `<prefix>oauth_state`), a PKCE verifier/challenge if the filler uses PKCE, marks the OAuth login as started (so the user-less session survives, fix `bc76868f`) and sends a 302 to the provider.
6. On the callback: checks `state` (single use; on mismatch returns 400 and writes an audit record), checks the code is ASCII, `exchangeCodeForToken`, `fillAccessToken`, `fillUserGroups`, `addAccessToken`.
7. Finishes with a redirect to the main page or the custom redirect, or, for `disableRedirect`, a self-closing HTML page with a nonce CSP.

`addAccessToken` (`UserResource.java:302-350`):
- Creates the session.
- Calls `changeSessionId()` on the first login of a non-new session (prevents session fixation).
- Auto-adds the OAuth user, validates the login (locked status, last login), loads user metadata and stores the `User` in the session (`WebUtility.setSessionUser`).
- Records user tracking and the audit login.
- Optionally loads external permissions (`EXTERNAL_PERMISSION_MANAGEMENT_ENABLED`).

The login response writes its own `Set-Cookie: <sessionCookie>=<id>; Path=<ctx>; HttpOnly`, adding `Secure; SameSite=<Utility.getSameSiteCookieValue()>` on HTTPS or in a cluster (`UserResource.java:2074-2083`).

```mermaid
sequenceDiagram
  participant B as Browser (bastion-client)
  participant M as Monolith /api/auth
  participant P as OAuth provider
  participant S as Security DB (engine)
  B->>M: GET /api/auth/login/{provider}?redirect=...
  M->>M: allowed? resolve filler; store redirect; state(+PKCE) in session
  M-->>B: 302 to provider authorize URL (state, code_challenge)
  B->>P: authenticate
  P-->>B: 302 to /api/auth/login/{provider}?code&state
  B->>M: callback (passes NoUserInSessionFilter whitelist)
  M->>M: consumeOAuthState (single use)
  M->>P: exchangeCodeForToken (+code_verifier)
  P-->>M: access/id token
  M->>P: userinfo (fillAccessToken, fillUserGroups)
  M->>S: addOAuthUser (auto_add), validateUserLogin, loadUserMetadata
  M->>M: changeSessionId; session.User = token
  M-->>B: 302 to social.properties redirect (Set-Cookie HttpOnly[, Secure SameSite])
```

How to read it: the browser starts at the provider route. The server stores the state and PKCE values and redirects to the provider. The callback comes back through the login whitelist. The server checks the state, exchanges the code, loads the profile, registers or validates the user in the security DB, rotates the session id and redirects to the client.

```mermaid
sequenceDiagram
  participant B as Browser
  participant M as Monolith
  participant DB as Security DB
  B->>M: GET /api/config (no user)
  M-->>B: config {loginsAllowed, availableProviders, setupRequired, csrf}
  B->>M: GET /api/config/fetchCsrf with X-CSRF-Token: Fetch
  M-->>B: X-CSRF-Token: <token> (session created)
  B->>M: POST /api/auth/login username,password + X-CSRF-Token
  M->>DB: SecurityNativeUserUtils.logIn
  DB-->>M: ok
  M->>M: addAccessToken -> changeSessionId, User in session
  M-->>B: 200 {success, username} or 302 redirect
```

How to read it: the native login path. The client reads config, fetches a CSRF token (which creates the session), then posts credentials. A successful login rotates the session id and stores the user.

> Unverified: the exact client CSRF handshake. The `X-CSRF-Token: Fetch` behaviour is Tomcat `RestCsrfPreventionFilter` standard; confirm in `bastion-client`.

### 8.3 Sessions and the user object

- State is server-side: `HttpSession` attribute `Constants.SESSION_USER` holds a `prerna.auth.User` (engine class) with an `AccessToken` per provider and a primary login.
- Insights are tracked per session in `InsightStore`.
- Timeout is 120 minutes (`web.xml:699`). `/api/config` returns `timeout` from the session.
- In a cluster, sticky routing uses the LB cookie named by RDF_Map `LOAD_BALANCER_COOKIE_NAME`.
- Admin checks: `SecurityAdminUtils.userIsAdmin(user)` (engine); `ResourceUtility.respondAsAdmin` (`ResourceUtility.java:234-261`); `AdminXxxUtils.getInstance(user)` returns null for non-admins; `/auth/admin/user/isAdminUser`.
- Bastion platform roles (`MEMBER` < `MAKER` < `BUILDER`) and capability overrides are documented in `docs/endpoints.md:196-206` and implemented in `AdminCapabilityResource`, `UserAuthorizationResource` `/capabilities` and `AdminUserAuthorizationResource` `setUserRole`/`effectiveAccess` (commit `5e4e0c70`).

### 8.4 App portal isolation (Bastion, "App Studio, Track C2")

- Enabled by the RDF_Map/DIHelper property `PORTAL_ORIGIN`, for example an apps subdomain origin. Unset means off (`PortalGrants.java:65-130`).
- `POST /api/app/portal` (`projectId`, `path`, `preview`) checks view rights (edit rights for the preview), prepares the preview, and returns the portal `url` plus an app `token`. The token is 32 random bytes, kept in memory for 12 h, tied to the session and revoked on session unbind. A one-time 60 s `ticket` comes with it (`AppPortalResource.java:52-163`, `PortalGrants.java:68-217`).
- On the portal host, `PortalHostFilter`:
  - accepts only `public_home/<app>/...` with an `smss_portal` cookie obtained by redeeming `?smss_ticket=`. The cookie is HttpOnly, path-scoped to the app, and `SameSite=None; Partitioned; Secure` on HTTPS;
  - accepts a small set of API paths with `Authorization: Bearer <app token>`: runPixel and async/status family, downloadFile, baseUpload, `/api/config`, `isAdminUser`;
  - refuses tricky URIs (`;`, `%2e`, `%2f`, `%5c`, dot segments);
  - wraps the request so it runs in the token's session;
  - sets `frame-ancestors <embedder>`;
  - binds every insight to the app, so jobs and files of other apps are refused.
- On Bastion's own host it refuses requests coming from the portal origin, and portal paths (`PortalHostFilter.java:77-391`, `NameServer.java:303-321`, `1078-1283`).
- Tokens are in memory per node. A cluster without sticky sessions would not find them.

> Unverified: whether `PORTAL_ORIGIN` is set in dev or AWS.

## 9. WebSockets and streaming

| Endpoint | Class | Auth | Protocol | Evidence |
| -------- | ----- | ---- | -------- | -------- |
| `ws(s)://<host>/Monolith/insightSocket?insightId=<id or new>` | `InsightWebsocket` | `WSConfigurator` copies the session `User` and HTTP session id at the handshake; refuses with no user or an insight not in this session (close code VIOLATED_POLICY) | JSON messages: `{"action":"pixel","pixel":"..."}` runs Pixel and broadcasts the recipe to all sockets of the insight; `{"action":"watch","type":"claude_code","roomId":...}` tails a room's Claude Code JSONL transcript after a room access check; `unwatch` | `InsightWebsocket.java:61-332`, `WSConfigurator.java:37-51` |
| `ws(s)://<host>/Monolith/browserSocket/{sessionId}` | `RemoteBrowserSessionWebSocket` | session user must own the remote browser session | inbound input events (validated, queued for the Playwright thread), `close-session`; outbound `frame`/`navigated` JSON from `RemoteBrowserSessionManager` | `RemoteBrowserSessionWebSocket.java:79-196` |
| SSE | `/api/model-{id}/llmStreaming`, OpenAI/Anthropic/Ollama `stream=true` | session or keys | `text/event-stream` via `StreamingOutput` | `ModelEngineResource.java:123-127`, `OpenAIEndpoints.java:252-260` |
| Polling | `/api/engine/pixelJobStreaming`, `/partial`, `/console`, `/agentRunStreaming` | session | JSON | `NameServer.java:1133-1278` |

```mermaid
sequenceDiagram
  participant B as Browser
  participant T as Tomcat WsSci
  participant W as InsightWebsocket
  participant H as SocketSessionHandler(insight)
  participant E as Insight (engine)
  participant S as ClaudeCodeHistoryStreamer
  B->>T: GET /Monolith/insightSocket?insightId=X (Upgrade, session cookie)
  T->>W: modifyHandshake: copy User + HTTP session id
  W->>W: onOpen: user? insight in session? else close(VIOLATED_POLICY)
  W->>H: addSession(ws)
  B->>W: {"action":"pixel","pixel":"..."}
  W->>E: in.setUser; runPixel
  E-->>W: PixelRunner
  W->>H: updateRecipe(json) -> broadcast to all sockets of insight
  B->>W: {"action":"watch","type":"claude_code","roomId":R}
  W->>W: canAccessRoom (RoomUtils.getOrLoadRoom)
  W->>H: startStreamer("claude_code:R", S)
  S-->>H: tailed JSONL lines -> broadcast
```

How to read it: the handshake copies the HTTP session user onto the socket. `onOpen` binds the socket to an insight the session owns. Pixel messages run in the engine and the result is broadcast to every socket on that insight. A `watch` starts a file tailer that pushes Claude Code transcript lines.

## 10. Configuration read in this repo

| Key | Kind | Read at | Effect |
| --- | ---- | ------- | ------ |
| `RDF-MAP`, `admin-set-publisher`, `admin-set-exporter`, `use-logout-page`, `custom-logout-url`, `temp-file-upload` | context params | `DBLoader.java:151-181`, `AbstractUploader.java:163` | section 5.4 |
| `SMSS_INITIAL_ADMIN` | env | `NoUserExistsFilter.java:67`, `95` | auto-register the first admin id |
| `ZK_SERVER` (ZKClient constant, either case) | env | `UserDBLoader.java:49-65` | publish the container to ZooKeeper |
| `MONOLITH_PREFIX` (`Constants.MONOLITH_PREFIX`) | env | `ShareSessionFilter.java:177-194` | external URL prefix for share redirects |
| `java.io.tmpdir`, `user.home` | system props | `AbstractUploader.java:164`, `SSOUtil.java:244-247` | temp dir, fedlet home |
| `java.awt.headless`, `log4j2.isThreadContextMapInheritable`, `file.separator=/` | system props set | `DBLoader.java:79-83`, `196` | |
| `PORTAL_ORIGIN` | RDF_Map/DIHelper | `PortalGrants.java:76` | portal host |
| `LOAD_BALANCER_COOKIE_NAME` | RDF_Map | `NameServer.java:206`, `ShareSessionFilter.java:129` | sticky route cookie |
| `CHECK_MEM`, `USER_MEM_LIMIT`, `MEM_PROFILE_SETTINGS` | RDF_Map | `MemoryCheckFilter.java:112-117` | memory gate |
| `CHROOT_ENABLE` | RDF_Map | `DBLoader.java:344`, `UserSessionLoader.java:277` | chroot sandbox |
| `ENGINE_WEB_WATCHER`, `PROJECT_WATCHER` (+ `_DIR`, `_EXT`, `_ETYPE`) | RDF_Map | `DBLoader.java:364-402` | catalog loading |
| `USE_R`, `FILE_TRANSFER_LIMIT`, `SHARED_FILE_PATH`, `DEFAULT_FRAME_TYPE` (default GRID), `DEFAULT_SCRIPTING_LANGUAGE` (default R) | RDF_Map | `ServerConfigurationResource.java:128-232` | client config |
| `EXTERNAL_PERMISSION_MANAGEMENT_ENABLED` | RDF_Map | `UserResource.java:344` | external permission sync at login |
| `EMBED_URL_LOGO` | RDF_Map | `ProjectResource.java:584` | embed logo |
| `SAML_PROP_LOC`, `SAML_FEDERATION_LOG_PATH` | RDF_Map | `SSOUtil.java:237`, `SamlVerifierServlet.java:146` | SAML |
| `WHITE_LIST_DOMAINS` | RDF_Map | `WebUtility.java:820` | redirect/domain whitelist |
| `A2A_ENABLED`, `A2A_DEFAULT_MODEL_ID`, `A2A_AGENT_CARD_BASE_URL` | RDF_Map | `A2AResource.java:267`, `997`, `1013` | A2A |
| Feature flags via engine `Utility`: `SCHEDULER_FORCE_DISABLE`, `USER_TRACKING_ENABLED`, `AUDIT_LOGS_DATABASE_ENABLED`, `MODEL_INFERENCE_LOGS_ENABLED`, `NOTIFICATION_DATABASE_ENABLED` | RDF_Map/env (engine) | `DBLoader.java:244-303`, `HealthResource.java:111-121` | startup and health |
| Filter init params (`sessionLimit`, `excluded-paths`, SSO/CAC/PIV/Waffle `autoAdd`, `logUserInfo*`, `countUserEntry*`, `customDomain`, `loginPath`, `loginUrl`, `timeout`, `useSAMLGroupWhitelist`) | web.xml | respective filters | |

The container env vars in the compose files (`CUSTOM_*` DB settings, `SEMOSS_IS_CLUSTER`, `SEMOSS_STORAGE_PROVIDER`, `MINIO_*`, `REDIS_*`, `REDIRECT`, `ENABLE_NATIVE*`, `HOST_IP`, `CHROOT_*`, `NODE_HOME`, `UNOSERVER`, `NODE_SERVER_ENDPOINT` and so on) are mapped into RDF_Map/`social.properties` by the base image start scripts (`runCS.sh`), not by this repo. See the containers and engine analyses. No secrets were copied here.

## 11. Local development

### 11.1 `local-docker-testing`

- `Dockerfile`:
  1. `FROM quay.io/semoss/semoss-dev:6.1.0-SNAPSHOT-ubuntu22-latest` (upstream published image; UBI8 alternative commented).
  2. Saves the image's `webapps/Monolith/WEB-INF/web.xml`, deletes the Monolith webapp, copies `target/monolith-*.war`, unzips it into `webapps/Monolith` and puts the saved `web.xml` back.
  3. Installs Node 24.22.1 with a SHA256 check, copies `target/docker-js` to `/opt/semosshome/js`, runs `npm ci` and seeds `AGENT_DEFAULT_TOOLS_ENABLE_NODE false` into `/opt/semosshome/RDF_Map.prop`.
  4. Runs as `USER 1001` (`local-docker-testing/Dockerfile:1-61`).
  - Implications: the context is `/Monolith`, SEMOSS home is `/opt/semosshome`, and changes to the repo `web.xml` are not tested.
- `Dockerfile.fips`: base `...-ubuntu22-fips-latest`. Fails the build if `$JAVA_HOME/lib/fips` is missing or BC jars are in the WAR. No Node layer.
- `createLocalDockerScript.sh`:
  1. `cd ../../Semoss && mvn clean install -U -DskipTests=true`
  2. `cd ../Monolith && mvn clean install -U -DskipTests=true`
  3. Stages `../Semoss/js` into `target/docker-js`.
  4. `docker build --no-cache -f local-docker-testing/Dockerfile -t local-monolith .`
  5. Runs `trivy image --severity HIGH,CRITICAL` into `results.txt`.
  - It assumes upstream folder names, so in `C:\Bastion` it fails unless the folders are renamed or symlinked.
- `createLocalFipsDockerScript.sh`: the same with `-P dev,fips`, tag `local-monolith-fips`, optional `--push` with `IMAGE_TAG`.
- `fips-check.sh [container | --image name]`: compiles and runs a Java check inside the container. It checks BCFIPS approved-only mode, that BCFIPS is provider 1, SecureRandom/SHA-256 from BCFIPS, BCFKS, AES-GCM, and the PBKDF2 floor (`fips-check.sh:1-60`).

Compose variants in `local-docker-compose/`:

| File | Stack | Nodes |
| ---- | ----- | ----- |
| `semoss-with-postgres.yml` | Monolith + Postgres | 1 |
| `semoss-with-postgres-minio.yml` | + MinIO, `SEMOSS_IS_CLUSTER=true` | 1 |
| `semoss-with-postgres-minio-redis.yml` | + Redis + RedisInsight, `RedisClusterSynchronizer` | 2 (ports 9090/9091) |
| `semoss-with-postgres-minio-zk.yml` | + ZooKeeper | 2 |

Common to all variants:
- All use `image: local-monolith`, `user 1001:1001`, `command: runCS.sh`.
- Postgres 18 with `init.sql` creating `semoss_localmaster`, `semoss_security`, `semoss_scheduler`, `semoss_themes`, `semoss_prompt`, `semoss_modellogs`, `semoss_usertracking`, `semoss_audit`.
- MinIO image `pgsty/minio` (community fork, commit `efe59ca0`) with `init-bucket.sh` creating bucket `semoss`.
- External network `semoss-net`.
- Local-only default credentials in the files (names only here) (`local-docker-compose/README.md:1-80`, `semoss-with-postgres-minio-redis.yml:1-249`).
- `local-docker-compose-fips/` has the same four variants for the FIPS image.

Commands (Git Bash, from `bastion-server/local-docker-testing`):

```bash
docker network create semoss-net        # once
bash createLocalDockerScript.sh         # needs ../../Semoss and ../Monolith layout
cd local-docker-compose
docker compose -f semoss-with-postgres.yml up -d
docker compose -f semoss-with-postgres.yml logs -f semoss
```

### 11.2 IDE or plain Tomcat

There is no repo script for a plain Tomcat run.

> Unverified recipe: install the engine jar, `mvn package`, deploy `target/monolith-<ver>` as context `/Monolith` on Tomcat 11 / JDK 21, and edit `RDF-MAP`, `log4jConfiguration`, `file-upload` and `temp-file-upload` in `web.xml` to point at a SEMOSS home (for example a copy of the `bastion-engine` runtime files). Cross-check with `bastion-support` `LOCAL_DEVELOPMENT.md`.

## 12. Tests and CI

### 12.1 Tests

- JUnit Jupiter 6 + Mockito 5 (93 files use `mockStatic`). 127 `*Test.java` classes mirror every source package, plus `test/openapi` fixtures for `OpenApiExporterTest`.
- Run with `mvn test` or a single test with `mvn -Dtest=PortalHostFilterTest test`.
- Upstream commit `abc9d5bf` "add tests for every Monolith class".
- The existing `target/surefire-reports` on this machine (not produced by me) shows 2037 tests, 6 failures and 5 errors. All are Windows-environment issues:
  - path separators: `FileUploaderTest` (5), `AbstractUploaderTest`, `WebUtilityTest`
  - symlink privilege: `ThoughtSignatureSidecarTest`
  - `UserFileLogUtilTest`
- Expect a green run on Linux. > Unverified.
- Tests are unit tests with mocks. There is no integration test against a running Tomcat.

### 12.2 `.github/workflows/monolith_dev_workflow.yml`

- Triggers: push or PR to `dev`/`main`, and `workflow_dispatch`.
- Runners: `codebuild-semoss-github-runner-*` (upstream SEMOSS AWS CodeBuild runners). Container: `public.ecr.aws/docker/library/maven:3.9.9-amazoncorretto-21-debian`.
- Jobs:
  - `build_semoss`: dispatches `SEMOSS/Semoss` `dev_workflow.yml` with `secrets.SEMOSS_GITHUB_TOKEN` and waits.
  - `build_monolith_dev` (push/PR): `mvn -s ./settings.xml --batch-mode clean install -Dci.version=${vars.VERSION}-SNAPSHOT`.
  - `build_monolith_deploy` (dispatch): imports GPG `secrets.GPG_PRIVATE_KEY_2`, runs `versions:set-property` and `deploy -P deploy -Dmaven.test.skip=${vars.SKIP_TESTS}`, then verifies the FIPS tarball.
  - `build_monolith_release` (`vars.RELEASE == 'TRUE'`): the same with a non-SNAPSHOT version.
- Variables and secrets (names only): `MAVEN_REPO_TOKEN`, `MAVEN_REPO_TOKEN_PASS`, `MAVEN_CENTRAL_PORTAL_REPO_USERNAME`, `MAVEN_CENTRAL_PORTAL_REPO_PASSWORD`, `GPG_PASS_PHRASE`, `RELEASE`, `VERSION`, `SKIP_TESTS`, `SEMOSS_GITHUB_TOKEN`, `GPG_PRIVATE_KEY_2`.
- No Docker image is built here.
- This is upstream's workflow. Bastion's remote is GitLab (`origin` = `code.build.smoothglue.io/thoriva/bastion/bastion-server.git`) and the repo has no `.gitlab-ci.yml`, so in Bastion this workflow probably never runs. > Unverified: Bastion's CI for the server; see the CI/CD analysis and `bastion-support`.

## 13. Bastion vs upstream

- Remote: `origin` on GitLab (`code.build.smoothglue.io/thoriva/bastion/bastion-server.git`). Branches are `dev` and `origin/fix/profile-pat-password`. No tags. 3506 commits.
- Upstream is merged periodically. The last merge is "Merge SEMOSS Monolith dev (1f0d70a3) into dev" through `merge/monolith-2026-11-17` (`cfa65b03`, `148a3538`); the earlier one is "Merge SEMOSS Monolith v6.0.0 (e6e5ce61)" (`1398fa9b`). GitLab-style "Merge branch ... into 'dev'" commits are Bastion; "Merge pull request #N from SEMOSS/..." commits are upstream.
- 28 non-merge commits are Bastion-only (`git log --no-merges 1f0d70a3..HEAD`, 2026-09-14 onward). They touch 46 files, +4020/-337 lines.

Bastion-only work:

| Area | Commits | Files |
| ---- | ------- | ----- |
| App portal isolation (portal host, app tokens, insight binding, editor-only preview, cross-site cookie, isAdminUser allowed, portal check without CSRF, no anonymous classes for the overlay) | `86c28df4`, `bc6fb199`, `bfe34d27`, `a9aecad7`, `e77de0ef`, `4f4661e4`, `ef87e29f`, `82140ecb`, `10b95984`, `ee9e9547`, `f97db5b8`, `86ff02d9`, `3365ce84` | `PortalGrants`, `PortalHostFilter`, `AppPortalResource`, `CustomRestCsrfPreventionFilter`, `StartUpSuccessFilter`, `PublicHomeCheckFilter`, `NameServer` + tests |
| First-admin bootstrap | `9353ca9b` | `UserResource.createInitialAdmin`, `SecurityBootstrapUtils`, `NoUserExistsFilter`, `ResourceUtility`, `AdminConfigService` |
| Platform roles and capabilities; `setUserPublisher` retired | `5e4e0c70` | `AdminCapabilityResource`, `AdminUserAuthorizationResource`, `UserAuthorizationResource`, `docs/endpoints.md` |
| Session-bound password verification | `37102335` | `PasswordVerificationResource`, `PasswordVerificationAttempts` |
| Dependency-aware sharing, v6 usage limits | `d6cccc52`, `aff49bca`, `00628125`, `b3e3a03b`, `7f5eba3e` | `EngineAuthorizationResource`, `ProjectAuthorizationResource` |
| smss save guard / rename | `bc6577a7`, `68fbba8c` | `EngineRouteResource` |
| Engine subtype filters, router model sharing | `836075b4`, `7ab50c97`, `fccc7c8a` | engine and auth resources |
| A2A `skill_id` from workspace config | `349130d6` | `A2AResource` |
| Uploads not gated on the publisher flag | `8e89e038` | `FileUploader` |

Several commit messages mention an "overlay check" (`7ab50c97`, `ef87e29f`). Bastion dev deploys by overlaying recompiled classes on the upstream base image, and it requires unchanged method signatures and no new anonymous classes. That is why `PortalHostFilter` is wired through existing filters instead of `web.xml`.

Upstream changes visible in the window include: anonymous users and `NoUserInSessionTrustedTokenFilter` removed (`8d5d6422`), secret redaction in errors (`ef2283a0`), expired-access removal (`997bc98d`), OpenAPI exporter (`2dfc36fa`), PRODUCT_HUNT login removed (`eeb0a622`), legacy playsheets removed (`e3c63f37`), and the Java worker shut down on logout (`523890ec`).

## 14. Existing docs checked against code

| Doc claim | Code reality | Evidence |
| --------- | ------------ | -------- |
| README "The WAR hosts six REST applications", including "TrustedTokenApplication `/Monolith/token`" (`README.md:195`, `240-242`) | Five RESTEasy apps. No TrustedToken class or servlet; removed with `8d5d6422`. | `web.xml:549-649`, `src/prerna/semoss/web/app/` |
| `docs/endpoints.md:290` "outside these six REST applications" | The doc's own table lists five | `docs/endpoints.md:5-11` |
| README "The repository currently has no dedicated test source tree" (`README.md:186`) | `test/` has 127 test classes run by surefire | `pom.xml:101`, `pom.xml:113-118` |
| `endpoints.md:227` legacy `/api/engine/i-{insightID}/*` subresource | Only `e-{engine}` exists in `NameServer` | `NameServer.java:1360` |
| `endpoints.md` MS Graph table | Omits `GET /msgraph/photo` | `MicrosoftGraphPhotoService.java:72` |
| README build steps `cd Semoss` / `cd ../Monolith` | Bastion folders are `bastion-engine` / `bastion-server` | README `150-160` |
| README links to SEMOSS GitHub docs throughout; no Bastion content | Upstream README unchanged | `README.md` |
| README: local Dockerfile preserves the base web.xml | Correct | `Dockerfile:6-21` |
| `docs/catalog-image-uploads.md` routes `/api/e-{id}/image/upload|download`, `/api/project-{id}/image/upload`, `projectImage/*`, `/api/images/*` | Match `EngineRouteResource:496-523`, `ProjectResource:614-733`, `ImageUploader` | consistent |
| `docs/openapi.md` `scripts/generate-api` usage and output path | Matches the script | `scripts/generate-api:1-60` |

## 15. Component view

```mermaid
flowchart LR
  subgraph Clients
    UI[bastion-client SPA]
    SDK[SDK / OpenAI-compatible tools]
    AG[Local agents e.g. Claude Code]
    GH[GitHub webhooks]
    MS[Microsoft Graph]
  end
  subgraph WAR[Monolith WAR on Tomcat 11 /Monolith]
    FL[Filter chain web.xml + PortalHostFilter]
    API[/api MonolithApplication/]
    GHA[/github GitHubApplication/]
    MSA[/msgraph MicrosoftGraphApplication/]
    HA[/health HealthApplication/]
    ADM[/adminconfig AdminApplication/]
    SAML[SAML servlets]
    WS[WebSockets insightSocket, browserSocket]
    PH[PublicHomeCheckFilter /public_home portals]
    LS[DBLoader, UserDBLoader, UserSessionLoader]
  end
  subgraph Engine[org.semoss:semoss shaded jar]
    PX[Pixel runtime and reactors]
    SEC[Security utils / SMSS_USER]
    IS[InsightStore, PixelJobManager]
    CL[ClusterUtil, ZK/Redis, storage]
  end
  UI --> FL
  SDK --> FL
  AG --> FL
  GH --> GHA
  MS --> MSA
  FL --> API
  FL --> WS
  FL --> PH
  API --> IS --> PX
  API --> SEC
  WS --> IS
  LS --> PX
  LS --> CL
  HA --> LS
```

How to read it: every client enters through the filter chain, except the webhook callers, which reach their own servlets and do their own verification. The JAX-RS apps, WebSockets and the portal filter are thin adapters over the engine jar. The listeners boot and tear down the engine runtime and cluster hooks. Health reads `DBLoader` state and the system DB registry.

## 16. Risks and gaps (for `17-gaps-risks-open-questions.md`)

1. Session cookie `http-only=false` and `secure=false` in the repo web.xml (`web.xml:700-704`). Login responses add a hardened `Set-Cookie`, but Tomcat-issued cookies (for example from `fetchCsrf`) follow web.xml. The production image's web.xml is not visible here. > Unverified.
2. `CodeAssistantFilter` treats a request as localhost based on the client-supplied `X-Forwarded-For` / `X-Real-IP` (`CodeAssistantFilter.java:147-165`). This is mitigated only by the `LocalUserStore` key check.
3. `runPixel` with an existing `insightId` does not check session or user ownership (`NameServer.java:314-330`). Upstream behaviour.
4. `UserAccessKeyFilter` discards the result of `beanProps.split(...)`, so `beanProps` is never applied to bearer logins (`UserAccessKeyFilter.java:174-177`). Upstream bug.
5. `SchedulerFilter` returns without setting a status when the exec id is invalid (`SchedulerFilter.java:65-75`).
6. The license plugin rewrites source headers on every build (`pom.xml:141-148`).
7. Scripts assume the upstream layout `../Semoss` and `../Monolith` (`pom.xml:216`, `createLocalDockerScript.sh:71-81`, `scripts/generate-api`).
8. The repo web.xml has Windows developer paths (`web.xml:656-687`) and is not what containers use.
9. CI is upstream GitHub Actions on SEMOSS runners. The Bastion GitLab repo has no CI file. Bastion's build and publish path for the server is undefined in this repo.
10. Portal tokens are in-memory per node (`PortalGrants.java:90-91`), which matters with several nodes behind a non-sticky load balancer.
11. Docs are inaccurate in the ways listed in section 14.
12. Windows test failures (section 12.1).
13. `/github`, `/msgraph`, `/insightSocket` and `/browserSocket` bypass `NoUserInSessionFilter`, by design. Each relies on its own guard.

Open questions:
- How the production or dev image sets `RDF-MAP`, `log4jConfiguration` and cookie flags.
- Where Bastion's server CI and artifact repository live.
- Whether `PORTAL_ORIGIN` is configured.
- Whether CORS is needed for the hybrid Vite setup, or whether a proxy is used (client analysis).


---

# Agent summary

I couldn't write `C:\Bastion\Refdoc\_working\analysis-server.md`. I created the `_working` directory, but the harness refused the Write call with "Subagents should return findings as text, not write report files", and I did not try to get around that. The full document is below the summary; please save it as `C:\Bastion\Refdoc\_working\analysis-server.md`. I made no changes to any repo.

**Key facts**
- **Build:** `org.semoss:monolith:${ci.version}` (default `0.0.1-SNAPSHOT`), WAR, Java 21, sources compiled as `cp1252`. The engine comes in as `org.semoss:semoss:${ci.version}:shaded-dependencies` (`pom.xml:655-660`).
- **Profiles:** `dev` (default) makes a fat WAR with about 730 jars. `deploy` makes a thin WAR holding only the semoss jar, plus `-libraries.tar.gz` and `-libraries-fips.tar.gz`. `fips` keeps BouncyCastle out of the WAR. `openapi` is used by `scripts/generate-api`.
- **Client UI:** not in the WAR. Only fallback pages (login, setAdmin, startUpFail and similar) are packaged.
- **Stack:** Tomcat 11.0.27 (compile scope), Servlet 6.1, RESTEasy 7.0.5, WebSocket 2.2, OpenAM Fedlet 16.1.2 for SAML, A2A SDK 1.1.0, JUnit 6 and Mockito 5.
- **Servlets:** five RESTEasy apps (`/api`, `/github`, `/msgraph`, `/health`, `/adminconfig`), the SAML servlets, and WebSockets `/insightSocket` and `/browserSocket/{id}`.
- **Startup:** `DBLoader` reads the `RDF-MAP` context param (a `C:/workspace` path in the repo). The local Dockerfile keeps the base image's `web.xml`.
- **Bastion-only work (28 commits since the last upstream merge):**
  - App portal isolation (`PortalGrants`/`PortalHostFilter`, `PORTAL_ORIGIN`)
  - `createInitialAdmin`
  - Platform roles and capabilities
  - Session-bound password verification
  - Dependency-aware sharing
  - Refusing an smss save over a newer one
  - Router model endpoints

**Doc and code gaps**
- README and `endpoints.md` describe a TrustedToken `/token` app that no longer exists. README says there is no test tree; there are 127 test classes.
- `endpoints.md` names a legacy `engine/i-{insightID}` locator that doesn't exist.
- The GitHub workflow is upstream's: SEMOSS CodeBuild runners and a dispatch to `SEMOSS/Semoss`. The remote is GitLab and the repo has no `.gitlab-ci.yml`.
- An existing `target/surefire-reports` (not run by me) shows 2037 tests with 11 failures, all from Windows path separators and symlink privileges.

**Risks**
- The session cookie is set non-HttpOnly and non-Secure in `web.xml`.
- `CodeAssistantFilter` trusts `X-Forwarded-For` when deciding a caller is on localhost.
- `runPixel` doesn't check that an insight id belongs to the caller's session.
- A build runs `license:format`, which rewrites source headers.

**Open questions**
- How production images set `RDF-MAP` and `log4jConfiguration`.
- Where Bastion's CI and artifact repository live.
- Whether `PORTAL_ORIGIN` is set in dev or AWS.

---

