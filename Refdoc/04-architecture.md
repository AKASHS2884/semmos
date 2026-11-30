# 04 — Architecture

This document describes how Bastion is structured at runtime: the system context, the containers (deployable units), the components inside the server and engine, the request lifecycle, the threading and session model, and the extension points.

Sources: `_working/analysis-engine.md` §4-5, `analysis-server.md` §5-9, `analysis-client.md` §4, `analysis-containers.md` §3, §8, `bastion-engine/docs/01_backend_architecture_overview.md`.

## 1. System context

```mermaid
flowchart TB
  U[Users in a browser]
  D[Bastion Desktop app]
  A[Local agents and SDK tools<br/>Claude Code, OpenAI-compatible clients]
  B[Bastion platform]
  IDP[Identity providers<br/>OAuth/OIDC, LDAP, SAML]
  LLM[Model providers<br/>OpenAI, Anthropic, Bedrock, Vertex, Azure OpenAI]
  DS[Enterprise data<br/>JDBC databases, vector DBs, object storage]
  EXT[SaaS integrations<br/>Microsoft Graph, GitHub App, MCP servers, web search]
  U -->|HTTPS| B
  D -->|HTTPS, loads hosted client| B
  A -->|OpenAI/Anthropic-compatible API, MCP| B
  B --> IDP
  B --> LLM
  B --> DS
  B --> EXT
```

Explanation:
- People use the web client or the desktop app (which is a window onto the hosted client).
- Local tools reach Bastion through OpenAI-, Anthropic- and Ollama-compatible endpoints and MCP (`/api/model/*`, `/api/ext/mcp/*`).
- Bastion authenticates against configured identity providers and calls model providers, data sources and SaaS APIs on the user's behalf, always through permission and guardrail checks.

## 2. Containers (deployable units)

```mermaid
flowchart LR
  subgraph Browser
    SPA[bastion-client SPA<br/>React 19, hash router]
  end
  subgraph Edge["Edge (bastion-dev: Caddy)"]
    PX[Reverse proxy, TLS, deny-list]
  end
  subgraph App["SEMOSS container (Tomcat 11, JDK 25, uid 1001)"]
    SW[SemossWeb webapp<br/>static client files]
    MON[Monolith webapp<br/>bastion-server WAR]
    ENG[Engine runtime<br/>bastion-engine shaded JAR inside the WAR]
    PYW[Python worker processes<br/>TCP]
    JW[Java worker / Rserve]
    HOME[(/opt/semosshome<br/>RDF_Map.prop, db/, project/, user/, room/)]
  end
  PG[(Postgres<br/>system databases)]
  OBJ[(Object storage<br/>MinIO / S3 / Azure / GCS — cluster mode)]
  SYNC[(Redis or ZooKeeper<br/>cluster sync, room cache)]
  SPA -->|HTTPS| PX
  PX --> SW
  PX -->|/Monolith/api, WebSocket| MON
  MON --> ENG
  ENG --> PYW
  ENG --> JW
  ENG --> HOME
  ENG -->|JDBC| PG
  ENG -.-> OBJ
  ENG -.-> SYNC
```

| Unit | What it is | Built from |
| --- | --- | --- |
| Client SPA | Static HTML/JS/CSS; base path `./`, so it runs from any folder | `bastion-client/packages/client/dist` |
| `SemossWeb` webapp | Tomcat webapp that serves the client files (`/SemossWeb/packages/client/dist/`) | upstream image content, overwritten with Bastion `dist` |
| `Monolith` webapp | Exploded `bastion-server` WAR, context path `/Monolith` | `bastion-server` + `bastion-engine` shaded JAR |
| Engine runtime | Library code inside the WAR (`WEB-INF/lib/semoss-*-shaded-dependencies.jar`), plus the SEMOSS home folder | `bastion-engine` |
| Worker processes | Python (`py/gaas_tcp_socket_server.py`), Java (`prerna.tcp.SocketServer`), Rserve; per user and per Python-backed engine | started by `ClientProcessWrapper` |
| System databases | H2 files under `db/` by default; Postgres databases in container stacks | `db/*.smss`, `CUSTOM_*` env vars |
| Object storage, sync | Optional for multi-node (`SEMOSS_IS_CLUSTER`) | `CentralCloudStorage`, `ClusterSynchronizerFactory` |

Dotted lines are optional (cluster mode). bastion-dev runs one node with no object storage or sync service.

## 3. Server components (bastion-server)

```mermaid
flowchart LR
  subgraph WAR["Monolith WAR on Tomcat (/Monolith)"]
    FL[Filter chain<br/>web.xml + PortalHostFilter]
    API["/api — MonolithApplication (45 resources)"]
    GH["/github"]
    MS["/msgraph"]
    HE["/health"]
    AC["/adminconfig"]
    SAML[SAML servlets]
    WS[WebSockets: /insightSocket, /browserSocket/id]
    PH["/public_home app portals"]
    LS[Listeners: DBLoader, UserDBLoader, UserSessionLoader]
  end
  FL --> API
  FL --> WS
  FL --> PH
  API --> ENG[Engine: InsightStore, PixelJobManager, Security utils]
  WS --> ENG
  LS --> ENG
  HE --> LS
```

| Component | Responsibility | Key classes |
| --- | --- | --- |
| Filter chain | CSRF, security headers, startup gate, first-admin redirect, credential filters (share token, API user, access keys, model API keys, local agent keys, scheduler), the login gate, portal isolation | `bastion-server/src/prerna/web/conf/*Filter.java`, `web.xml:22-545` |
| `/api` | Pixel execution, auth, sessions, config, engines/projects, uploads, permissions, admin, LLM-compatible APIs, MCP, A2A, remote browser | `NameServer`, `UserResource`, `ServerConfigurationResource`, `*AuthorizationResource`, `OpenAIEndpoints`, `MCPResource`, `A2AResource` |
| `/health` | liveness, readiness, per-database health | `HealthResource` |
| `/adminconfig` | set initial admins before any user exists | `AdminConfigService` |
| `/github`, `/msgraph` | GitHub App and Microsoft Graph integrations with their own guards (HMAC, validation token) | `GitHubService`, `MicrosoftGraph*Service` |
| WebSockets | Pixel over a socket for an insight, Claude Code transcript streaming, remote browser frames | `InsightWebsocket`, `RemoteBrowserSessionWebSocket` |
| App portals | Serve published apps from `public_home/<projectId>/...` with access checks | `PublicHomeCheckFilter`, `PortalHostFilter`, `AppPortalResource` |
| Listeners | Boot and stop the engine; ZooKeeper registration; per-session cleanup | `DBLoader`, `UserDBLoader`, `UserSessionLoader` |

## 4. Engine components (bastion-engine)

```mermaid
flowchart LR
  Server[Server resources] --> JM[PixelJobManager / PixelJobRunner]
  JM --> Ins[Insight + InsightStore + ThreadStore]
  Ins --> PR[PixelRunner<br/>SableCC lexer/parser]
  PR --> GT[GreedyTranslation]
  GT --> RF[ReactorFactory<br/>ClassGraph scan + project reactors]
  RF --> R[Reactors]
  R --> U[Utility.getEngine / getModel / getDatabase ...]
  U --> PXY[EngineProxyFactory<br/>EngineAccessGuard + guardrail pipeline + audit]
  PXY --> E[Engines: database, model, vector, storage, function, guardrail, venv, MCP]
  E --> PyW[Python TCP workers]
  R --> JW[Java worker / Rserve]
  E --> Sys[(System DBs)]
  U --> CL[ClusterUtil / CentralCloudStorage / Redis or ZK sync]
```

| Component | Responsibility | Evidence |
| --- | --- | --- |
| Pixel runtime | Parse and execute Pixel; cancellation; secret redaction of results | `PixelRunner.java:142-215,332-346`, `GreedyTranslation.java:342-420` |
| Reactor framework | Auto-discovery by ClassGraph; lookup order project reactor → expression → frame-specific → general; self-description via `ReactorDefinition` (feeds MCP tool schemas and OpenAPI) | `ReactorFactory.java:417-532,1200-1300`, `AbstractReactor.java:657-686` |
| Engines | Lazily opened on first use under a per-engine lock; system engines opened at startup | `InternalUtility.java:459-660`, `SMSSWebWatcher.java:143-285` |
| Engine proxies | Every engine call checks `@EngineAccess` against the caller (user or app), runs input/output guardrails from `pipeline.json`, logs, and sanitizes provider errors | `EngineProxyFactory.java:59-275`, `PipelineInvocationHandler.java:293-305` |
| Security | Users, access tokens, platform roles and capabilities, permission batches, model usage limits | `src/prerna/auth/*` |
| AI services | Model engines, rooms, agents and harnesses, MCP, guardrails, vector/RAG, usage limits, inference logging | `engine/impl/model`, `reactor/agent`, `engine/impl/guardrail`, `reactor/vector` |
| Workers | Python/Java/R processes over TCP; Python can call back into Java | `ClientProcessWrapper.java:162-1689`, `py/gaas_server_proxy.py` |
| Scheduler | Quartz jobs that call back into the server's `/api/schedule/executePixel` | `rpa/quartz/*`, `RunPixelJobFromDB.java:71-140` |
| Cluster | Central storage and change notifications for multi-node | `cluster/*` |
| Audit and logging | Hash-chained audit, JDBC log appenders, message masking | `usertracking/*`, `logging/*`, `log4j2.xml` |

## 5. Client architecture (bastion-client)

- **Shell** (`packages/client/ARCHITECTURE.md`): regions Activity Bar, Navigation, Edit Area, Tools, Drawer. The URL selects a *perspective* (`/app`, `/cowork`, `/agent`, `/skill`, `/model`, `/router`, `/storage`, `/database`, `/vector`, `/function`, `/guardrail`, `/notifications`, `/admin`, `/user`); each perspective lists *panels* (39 panels such as `model-chat`, `assistant`, `terminal`, `database-explorer`, `engine-guardrails`, `agent-activity`).
- **State**: Zustand stores per domain (`src/stores/*`); MobX only for Cowork.
- **API layer**: `src/api/` (~45 modules) wraps `@semoss/sdk`, which posts Pixel and calls REST routes relative to `MODULE` (`/Monolith`). Import boundaries are enforced by `scripts/client-import-boundaries.mjs`.
- **No push channel**: streaming and agent progress use HTTP polling; the SDK's WebSocket helper is unused by the main client.

## 6. Request lifecycle (summary)

1. The browser sends `POST /Monolith/api/engine/runPixel` with the session cookie and, when CSRF is on, `X-CSRF-Token`.
2. Tomcat runs the filters in `web.xml` order. Credential filters may attach a `User` to the session; `NoUserInSessionFilter` rejects `/api/*` calls with no user (401 JSON for model APIs, otherwise a 302 with a `redirect` header).
3. RESTEasy dispatches to `NameServer.runPixelSync`, which gets or creates the `Insight`, sets the user and time zone, and runs the job synchronously on the request thread.
4. The engine parses the Pixel and executes reactors; engine calls pass through access guards and guardrails.
5. `PixelStreamUtility` streams the JSON result `{insightID, pixelReturn[...]}`; errors are redacted.

Full diagrams: [07-sequence-diagrams.md](07-sequence-diagrams.md).

## 7. Threading and session model

| Aspect | Behaviour | Evidence |
| --- | --- | --- |
| Session state | Server-side `HttpSession` holds a `prerna.auth.User` (one `AccessToken` per provider); timeout 120 minutes | `web.xml:698-705`, `analysis-server.md` §8.3 |
| Insights | `InsightStore` singleton map plus a session→insight index; dropped at session end | `InsightStore.java:35-171`, `UserSessionLoader.java:96-234` |
| Per-thread context | `ThreadStore` (ThreadLocal) carries insight, session, route, job, user and project context | `ThreadStore.java:37-147` |
| Sync Pixel | Runs on the Tomcat request thread | `NameServer.java:826-866` |
| Async Pixel | Runs on a virtual thread; client polls `/result`, `/status`, `/partial`, `/console`, `/pixelJobStreaming` | `NameServer.java:889-1300` |
| Engine loading | Serialized per engine id (`ReentrantLock`, local to one JVM) | `EngineSyncUtility`, `central_cloud_storage.md:30-32` |
| Workers | One Python and one Java worker per user, plus per Python-backed engine; shut down at session end | `User.java:592-787`, `UserSessionLoader` |
| Clustering | Sticky sessions via `LOAD_BALANCER_COOKIE_NAME`; portal tokens and live agent events are in-memory per node | `NameServer.java:206`, `PortalGrants.java:90-91` |

## 8. Extension points

| Extend | How | Notes |
| --- | --- | --- |
| New reactor | Create `<PixelName>Reactor extends AbstractReactor` anywhere under `prerna`; set `keysToGet`, implement `execute()`, override `getReactorDefinition()` | Auto-registered; admin-only reactors start their description with `Admin Only: ` (`bastion-engine/AGENTS.md`) |
| Project (app) reactor | Java under the project's `assets/java`; compiled on demand and loaded by a sandboxed class loader | `Project.java:893-1000`, `docs/platform_services/project_reactor_sandbox.md` |
| New engine | Implement the type interface in `engine/api`, add the enum value, ship an `.smss` with `ENGINE_TYPE` | `IEngine.java`, `InternalUtility.loadEngine` |
| New model provider | Python client in `py/genai_client/text_generation/` + Java engine extending `AbstractPythonModelEngine` or `AbstractRESTModelEngine` | `ModelTypeEnum` |
| Guardrail on a model | Create a guardrail engine, attach via `PIPELINE pipeline.json` | `bastion-support/docs/reference/GUARDRAIL_SEEDING.md` |
| Agent harness | Register in `AgentHarnessRegistry` | `AgentHarnessRegistry.java:63-72` |
| New REST resource | Add a class under `semoss/web/services/local/` and register it in `MonolithApplication` | Remember the overlay deployment constraints: no new anonymous classes or changed method signatures on overlaid classes |
| New UI area | Add a perspective (`perspectives/<name>/definition.ts`) and panels; backend calls go in `src/api/` | `packages/client/ARCHITECTURE.md` |
| Extra reactor packages | `ADDITIONAL_REACTOR_PACKAGES` / `ADDITIONAL_REACTORS` in `RDF_Map.prop` | `RDF_Map.prop:9-10` |

## 9. Bastion vs upstream

The architecture is upstream SEMOSS. Bastion additions that change the architecture are: app portal isolation on a separate origin (`PORTAL_ORIGIN`), platform roles and capabilities in the security model, the enterprise-usage system project, desktop turn models (routing a chat turn to a user's local CLI), and the overlay deployment model, which constrains how server and engine classes may change (see [15-deployment-dev-and-aws.md](15-deployment-dev-and-aws.md)).
