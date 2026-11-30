# 07 — Sequence Diagrams

This document shows the main runtime flows as Mermaid sequence diagrams, each followed by an explanation and code references. Steps that were inferred rather than traced line by line are marked `Unverified`.

Sources: `_working/analysis-server.md` §6-9, `analysis-engine.md` §4-5, `analysis-client.md` §4, `analysis-containers.md` §8, `analysis-support-cicd-deploy.md` §1.3.

## 1. Server startup

```mermaid
sequenceDiagram
  participant T as Tomcat
  participant D as DBLoader (server)
  participant H as DIHelper
  participant W as SMSSWebWatcher / watchers
  participant S as SystemEngineRegistry
  participant Q as Quartz
  participant RF as ReactorFactory
  T->>D: contextInitialized
  D->>D: read RDF-MAP context param, cookie name, admin flags
  D->>H: loadCoreProp(RDF_Map.prop)
  D->>W: for each ENGINE_WEB_WATCHER: init() + daemon thread
  W->>S: open LocalMaster, security, AuditLogs, UserTracking, themes, scheduler, ModelInferenceLogs, Prompt, Notification, Collaboration
  W->>W: catalog other .smss files (not opened)
  D->>D: required-DB checks (failure: startupSuccess=false, return)
  D->>W: PROJECT_WATCHER
  D->>Q: executeAllTriggerOnLoads, ExpiredAccessRemoval schedule
  D->>D: pull engine images, chroot template, npm ci (optional)
  D->>RF: load()
  D->>D: startupComplete=true (/health/ready returns 200)
```

Explanation: `DBLoader` (`bastion-server/src/prerna/web/conf/DBLoader.java:131-362`) loads `RDF_Map.prop`, starts the file watchers, opens only the system databases and catalogs everything else for lazy loading. If a required database (LocalMaster, security, scheduler unless disabled, plus any enabled audit/tracking/inference/notification DB) fails, startup stops early and every request is redirected to `/startUpFail/` by `StartUpSuccessFilter`. Readiness (`/health/ready`) turns 200 only after `ReactorFactory.load()`.

## 2. Native login and session

```mermaid
sequenceDiagram
  participant B as Browser (client SPA)
  participant M as Monolith
  participant DB as Security DB
  B->>M: GET /Monolith/api/config
  M-->>B: {logins, availableProviders, setupRequired, csrf, theme}
  B->>M: GET /api/config/fetchCsrf (X-CSRF-Token: Fetch)
  M-->>B: X-CSRF-Token header (creates session)
  B->>M: POST /api/auth/login username, password, disableRedirect + X-CSRF-Token
  M->>DB: SecurityNativeUserUtils.logIn
  DB-->>M: ok (or locked / invalid)
  M->>M: addAccessToken: changeSessionId, User in session, audit + tracking
  M-->>B: 200 {success, username}, Set-Cookie HttpOnly (+ Secure, SameSite on HTTPS)
  B->>M: POST /api/engine/runPixel GetUserInfo(), insightId=new
  M-->>B: user info, roles
```

Explanation: the client decides whether the user is logged in from `/api/config` (`packages/client/src/api/auth.ts:9-32`). The CSRF fetch creates the session; login rotates the session id to prevent fixation (`UserResource.java:302-350`). Cookie hardening comes from the login response (`UserResource.java:2074-2083`); cookies issued by Tomcat follow the deployed `web.xml`.

## 3. OAuth / OIDC login

```mermaid
sequenceDiagram
  participant B as Browser
  participant M as Monolith /api/auth
  participant P as OAuth provider
  participant S as Security DB
  B->>M: GET /api/auth/login/{provider}?redirect=...
  M->>M: provider allowed? store redirect, state (+PKCE) in session
  M-->>B: 302 to provider authorize URL
  B->>P: authenticate
  P-->>B: 302 back with code, state
  B->>M: GET /api/auth/login/{provider}?code&state
  M->>M: consume state (single use, mismatch = 400 + audit)
  M->>P: exchange code for token (+code_verifier)
  M->>P: userinfo, groups
  M->>S: add OAuth user (auto_add), validate login, load metadata
  M->>M: changeSessionId, User in session
  M-->>B: 302 to social.properties redirect (or self-closing page)
```

Explanation: implemented in `UserResource.loginGeneric` (`UserResource.java:1192-1335`). Provider settings (`<prefix>_client_id`, `_userinfo_url`, `_auto_add` ...) live in `social.properties`. Providers include adfs, github, gitlab, google, ms, okta, salesforce, servicenow, siteminder and a generic prefix.

## 4. Pixel execution (synchronous)

```mermaid
sequenceDiagram
  participant UI as Client
  participant F as Filter chain
  participant NS as NameServer
  participant IS as InsightStore
  participant JR as PixelJobRunner
  participant P as PixelRunner / GreedyTranslation
  participant RF as ReactorFactory
  participant Re as Reactor
  participant X as Engine proxy
  UI->>F: POST /Monolith/api/engine/runPixel (expression, insightId, cookie, X-CSRF-Token)
  F->>NS: request with session User
  NS->>IS: get(insightId) or create new Insight
  NS->>JR: makeJob + addPixel + run() on request thread
  JR->>P: insight.runPixel -> lexer/parser -> AST
  P->>RF: getReactor(insight, name, parent, frame)
  RF-->>P: project reactor or frame/general reactor
  P->>Re: execute()
  Re->>X: Utility.getDatabase/getModel(...).call()
  X->>X: EngineAccessGuard.check, input guardrails
  X-->>Re: result (output guardrails, audit)
  Re-->>P: NounMetadata
  P-->>NS: results (secrets redacted)
  NS-->>UI: 200 streamed JSON {insightID, pixelReturn[]}
```

Explanation: `NameServer.runPixelSync` (`NameServer.java:162-330,826-866`) resolves the insight and runs the job. Each Pixel operation becomes a reactor (`GreedyTranslation.java:342-420`). Reactors reach engines only through proxies that check `@EngineAccess` and run guardrails (`PipelineInvocationHandler.java:293-305`). Note: for an existing `insightId`, the server does not check that the insight belongs to the caller's session (upstream behaviour; see [17](17-gaps-risks-open-questions.md)).

## 5. LLM call with guardrails, usage limits and inference logging

```mermaid
sequenceDiagram
  participant UI as Client (model-chat / Cowork)
  participant NS as NameServer
  participant LR as LLMReactor
  participant PX as Guarded model proxy
  participant GR as Guardrail engines (pipeline.json)
  participant ME as AbstractModelEngine
  participant UG as ModelUsageGuard
  participant PY as Python worker (genai_client)
  participant LLM as Model provider
  participant LG as Inference logs worker
  UI->>NS: runPixel LLM(engine=id, command=..., room=...)
  NS->>LR: execute()
  LR->>PX: Utility.getModel(id).askRoom(...)
  PX->>PX: EngineAccessGuard (user/app may use model?)
  PX->>GR: input guardrails (PII, prompt injection, policy...)
  GR-->>PX: pass / block (fail-closed with timeout)
  PX->>ME: askRoom
  ME->>UG: admit -> reserve ticket (limit exceeded = refuse)
  ME->>PY: TCP payload
  PY->>LLM: provider API call
  LLM-->>PY: completion
  PY-->>ME: response
  ME->>UG: bill ticket (or release on failure)
  ME->>LG: async inference log (ModelInferenceLogsDatabase)
  ME-->>PX: response
  PX->>GR: output guardrails
  PX-->>LR: response (provider errors sanitized)
  LR-->>UI: pixelReturn
```

Explanation: `LLMReactor` (`reactor/model/LLMReactor.java:87-115`) calls `askRoom` on the guarded proxy (`Utility.java:1154-1159`, `EngineProxyFactory.java:59-110`). Usage limits are reserved before and billed after the call (`AbstractModelEngine.java:~550-612`). Logs are written asynchronously when `MODEL_INFERENCE_LOGS_ENABLED` (`AbstractModelEngine.java:622,918`). Guardrail hits can close rooms or lock users (`GuardrailHitLimits.java`). The OpenAI/Anthropic-compatible endpoints take the same path through `ModelPixelExecutor`, returning 429/503 when usage limits apply.

## 6. Agent run (Cowork)

```mermaid
sequenceDiagram
  participant UI as Client (Cowork)
  participant NS as NameServer
  participant AR as RunAgentReactor / AgentRunner
  participant H as Harness (semoss, claude_code, copilot)
  participant S as AgentRunStreamService
  UI->>NS: runPixel RunAgent(..., wait=false) + X-CSRF-Token
  NS->>AR: execute()
  AR->>H: dispatch run (async)
  AR-->>UI: {runId}
  loop until terminal status
    UI->>NS: POST /api/engine/agentRunStreaming {runId}
    NS->>S: drain events for this user
    S-->>UI: {run snapshot, events, droppedEvents}
  end
  H->>H: tool calls (Pixel MCP, skills, models) through guarded proxies
```

Explanation: the client polls; there is no push channel (`packages/client/src/stores/workbench/assistant/workbench-assistant.slice.ts:75,422`, `NameServer.java:1233-1278`). Harnesses are registered in `AgentHarnessRegistry.java:63-72`. Cowork runs need the `USE_COWORK` capability. In a cluster, live run events are process-local; Redis provides room caching and a turn lock (`AGENT_RUN_QUEUE_ENABLED`).

## 7. Engine (data source) creation

```mermaid
sequenceDiagram
  participant UI as Client (/database/new etc.)
  participant NS as NameServer
  participant CR as Create*Engine reactor
  participant SEC as SecurityEngineUtils
  participant FS as SEMOSS home (engine folder + .smss)
  participant CS as CentralCloudStorage (cluster)
  UI->>NS: runPixel Create<Type>Engine(name, connection details ...)
  NS->>CR: execute()
  CR->>CR: admin-only / capability checks (ADMIN_ONLY_* , platform role)
  CR->>FS: write <name>__<id>.smss and assets
  CR->>CR: open engine (test connection)
  CR->>SEC: register engine, owner permission
  CR-->>CS: push engine folder (when SEMOSS_IS_CLUSTER)
  CR-->>UI: engine id
```

Explanation: the exact reactor names per type are listed in `bastion-client/docs/reference/create-*-parameters.md` (database, model, vector, storage, function, guardrail, router, agent, skill). The flow above is the general pattern (`Unverified` per type). Connection settings are visible only to owners (client ADR 0004, server owner-only `GetEngineSMSS`).

## 8. File upload

```mermaid
sequenceDiagram
  participant UI as Client
  participant FU as FileUploader (/api/uploadFile/*)
  participant AV as ClamAV (optional)
  participant FS as Insight/user/project/engine folder
  participant NS as NameServer
  UI->>FU: multipart POST baseUpload | userAssetsUpload | projectAssetsUpload | engineAssetsUpload (+ X-CSRF-Token)
  FU->>FU: session user, permission on target, size limit (FILE_TRANSFER_LIMIT)
  FU->>AV: scan (VIRUS_SCANNING_ENABLED)
  FU->>FS: write file (temp-file-upload dir first)
  FU-->>UI: [{fileName, fileLocation}]
  UI->>NS: runPixel using the uploaded path (e.g. ingest, import)
```

Explanation: uploaders are in `bastion-server/src/prerna/upload/`. Uploads are no longer gated on the publisher flag (Bastion `8e89e038`). Large Office saves instead go through `runPixel` form posts and are limited by Tomcat `maxPostSize` (about 1.5 MB of file by default).

## 9. Vector ingestion and RAG query

```mermaid
sequenceDiagram
  participant UI as Client (/vector)
  participant NS as NameServer
  participant ING as CreateEmbeddingsFromDocumentsReactor
  participant VE as Vector engine (proxy)
  participant PY as Python worker (chunk + embed)
  participant EMB as Embedding model engine
  participant VS as Vector store (FAISS, pgvector, S3 Vectors ...)
  UI->>NS: upload documents, then runPixel CreateEmbeddingsFromDocuments(engine, filePaths)
  NS->>ING: execute()
  ING->>VE: addDocument(...)
  VE->>PY: extract, chunk
  PY->>EMB: embed chunks
  PY->>VS: upsert vectors + metadata
  UI->>NS: runPixel VectorDatabaseQuery(engine, command, limit)
  NS->>VE: query (access guard)
  VE->>VS: similarity search (+ rerank)
  VS-->>UI: matching chunks
  UI->>NS: LLM(..., context = chunks) (see flow 5)
```

Explanation: reactors in `reactor/vector/`; engines extend `AbstractVectorDatabaseEngine`, which starts a Python process for chunking and embedding (`:831`). Document-level access filters live in `vector/interceptor`. Exact Pixel parameter names: see the reactor definitions (`Unverified` here).

## 10. WebSocket Pixel and transcript streaming

```mermaid
sequenceDiagram
  participant B as Browser
  participant T as Tomcat WebSocket
  participant W as InsightWebsocket
  participant H as SocketSessionHandler (per insight)
  participant E as Insight (engine)
  B->>T: GET /Monolith/insightSocket?insightId=X (Upgrade, session cookie)
  T->>W: handshake copies session User + session id
  W->>W: onOpen: user present and insight in this session? else close
  B->>W: {"action":"pixel","pixel":"..."}
  W->>E: runPixel
  W->>H: broadcast recipe to all sockets on the insight
  B->>W: {"action":"watch","type":"claude_code","roomId":R}
  W->>H: start transcript tailer -> push lines
```

Explanation: `InsightWebsocket.java:61-332`, `WSConfigurator.java:37-51`. The main Bastion client does not use this socket today (it polls). browser-automation uses `/browserSocket/{id}` for remote browser frames.

## 11. Scheduled job

```mermaid
sequenceDiagram
  participant Q as Quartz (scheduler DB, JobStoreTX)
  participant J as RunPixelJobFromDB
  participant M as Monolith
  participant SF as SchedulerFilter
  participant SR as SchedulerResource
  Q->>J: trigger fires
  J->>M: GET SCHEDULER_ENDPOINT/api/config/fetchCsrf
  J->>M: POST /api/schedule/executePixel (execId, jobId, group, userAccess, pixel)
  M->>SF: check one-time execId in scheduler DB, build User
  SF->>SR: executePixel as that user
  SR-->>J: result
```

Explanation: the job calls back into the server over HTTP (`RunPixelJobFromDB.java:71-72,107-140`) at `SCHEDULER_ENDPOINT` (default `http://localhost:8080/Monolith`). In a container the endpoint must point at the Tomcat port inside the container. Admin jobs are managed under `/admin/jobs` in the client.

## 12. App portal (published app) load

```mermaid
sequenceDiagram
  participant B as Browser (Bastion origin)
  participant M as Monolith
  participant PG as PortalGrants
  participant AP as Browser (portal origin, PORTAL_ORIGIN)
  participant PH as PortalHostFilter / PublicHomeCheckFilter
  B->>M: POST /api/app/portal {projectId, path, preview}
  M->>PG: check view (or edit for preview), issue app token (12 h) + one-time ticket (60 s)
  M-->>B: {url (portal origin), token}
  B->>AP: open url?smss_ticket=...
  AP->>PH: redeem ticket -> smss_portal cookie (HttpOnly, path-scoped)
  PH-->>AP: public_home/<projectId>/... files (frame-ancestors set)
  AP->>PH: /api/engine/runPixel with Authorization: Bearer <app token>
  PH->>M: run in the token's session, insight bound to this app
```

Explanation: Bastion-only feature, enabled when `PORTAL_ORIGIN` is set (`PortalGrants.java:65-217`, `PortalHostFilter.java:77-391`, `AppPortalResource.java:52-163`). Tokens are in memory per node, so a multi-node deployment needs sticky sessions. Without `PORTAL_ORIGIN`, apps are served from `/public_home/` on the main origin.

## 13. Dev deployment (overlay)

```mermaid
sequenceDiagram
  participant OP as Operator workstation
  participant GL as GitLab repos
  participant H as bastion-dev EC2 (~/build)
  participant D as Docker (compose)
  OP->>GL: fetch engine, server, client, support
  OP->>OP: diff vs upstream merge base, git archive changed *.java, py/meta/project, build client
  OP->>H: scp archives, hash file, check-overlay-api.sh
  H->>H: javac in throwaway base container, javap API check, upstream hash check
  H->>H: back up classes/dist/src/engine-overlay, rewrite Dockerfile FROM
  H->>D: docker build -t semoss:validate, docker compose up -d
  OP->>H: poll /Monolith/api/config (setupRequired), compare bundle name
```

Explanation: `bastion-support/support-scripts/deploy-bastion-dev.sh` (246 lines). Full step list, rollback and constraints: [15-deployment-dev-and-aws.md](15-deployment-dev-and-aws.md).
