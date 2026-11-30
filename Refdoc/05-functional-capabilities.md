# 05 — Functional Capabilities

This is a catalog of what Bastion can do, grouped by domain, with where each capability lives in the client, server and engine. "Client" paths are relative to `bastion-client/packages/client/src`, "engine" to `bastion-engine/src/prerna`, "server" to `bastion-server/src/prerna`.

Sources: `_working/analysis-client.md` §4, `analysis-engine.md` §4-5, §9, `analysis-server.md` §6.3, §8-9, `bastion-support/docs/reference/BASTION_CHANGES_VS_V6.md`.

## 1. AI and models

| Capability | Client | Server | Engine | Notes |
| --- | --- | --- | --- | --- |
| Model catalog and chat | `/model` perspective, `model-chat` panel | `/api/model-{id}/llm`, `llmStreaming` (SSE), `embeddings`, `vision` | `engine/impl/model/*`, `reactor/model/LLMReactor` | Providers: Anthropic, Azure OpenAI, Bedrock, OpenAI, Vertex, TypeSafe, embedded, TGI, REST variants, remote |
| Model router | `/router` perspective | router endpoints | `ModelRouterEngine` | Bastion: router access cascade and overview |
| OpenAI/Anthropic/Ollama-compatible APIs | — | `/api/model/openai/v1/*`, `/api/model/anthropic/v1/messages`, `/api/model/ollama/*` | `ModelPixelExecutor` → LLM Pixel | Lets external tools use Bastion models with access keys; usage limits return 429/503 |
| Usage limits | admin settings | `/auth/admin/modelUsage/*` | `ModelUsageGuard`, `auth/access/ModelUsageLimit*` | Per user, team, public or model total; local or Redis counters |
| Inference logging | admin `llm-feedback` | — | `ModelEngineInferenceLogsWorker`, `inferencetracking/` | `MODEL_INFERENCE_LOGS_ENABLED` |
| Desktop models (Bastion) | `hooks/use-desktop-model-relay.ts` | — | `DesktopTurnModelEngine`, `CheckDesktopSubscriptionPromptReactor` | Routes a chat turn to the user's local Claude Code / Codex via the desktop app |
| Prompts | — | — | `prompt/`, Prompt DB | `PROMPT_DB_ENABLED` |

## 2. Agents, skills and automation

| Capability | Client | Server | Engine |
| --- | --- | --- | --- |
| Cowork rooms and chat | `/cowork` (`new`, `:roomId`), `cowork-room` panel, MobX stores | `/api/engine/runPixel`, `/agentRunStreaming` | `Room`, `RoomMessageStore`, `reactor/room/*` |
| Agents (durable runs) | `/agent` perspective, `agent-activity` panel | `agentRunStreaming` polling | `RunAgentReactor`, `AgentRunner`, harnesses `semoss`, `claude_code`, GitHub Copilot, `InboxBriefHarness` |
| Skills (SKILL.md) | `/skill` perspective, coordinated SKILL.md saves (ADR 0003) | — | SKILL projects, `reactor/agent/skill/` |
| Agent sandboxing | — | — | `reactor/agent/sandbox/` (Landlock, sandbox-exec), chroot (`CHROOT_ENABLE`) |
| MCP tools | `project-mcp-configuration` panel, `api/engine-mcp.ts`, `api/remote-mcp.ts` | `/api/ext/mcp/{toolbox_id}/comms` | `InternalMCP`, `RemoteMCP`, `SkillMCP`, `reactor/agent/mcp/*` (tool schemas from `ReactorDefinition`) |
| Agent-to-agent (A2A) | — | `/api/ext/a2a/workspace/{id}/.well-known/agent-card.json`, `/rpc` | `A2A_ENABLED` |
| Automation / workflows | — | — | `reactor/automation/` |
| Scheduled jobs | admin `jobs` | `/api/schedule/executePixel` (Quartz callback) | `rpa/quartz/*` |
| Remote browser | browser-automation package | `/api/browser-sessions`, `/browserSocket/{id}` | `remoteviewer/`, Playwright |
| Terminal | `terminal` panel (Python via Pixel; ADR 0001) | Pixel | Python worker |

## 3. Data, engines and retrieval

| Capability | Client | Server | Engine |
| --- | --- | --- | --- |
| Database catalog and query | `/database`, `database-explorer` | `/api/database-{id}/query`, `reload` | `RDBMSNativeEngine` and 30 RDBMS types, RDF, graph, Neo4j, JSON API, web scrape |
| Storage catalog | `/storage`, `files` panel | `/api/storage-{id}/list`, `delete` | S3, MinIO, Ceph, Azure Blob, GCS, local FS, SFTP, SMB, SharePoint, Teams, RClone |
| Vector databases and RAG | `/vector`, `vector-documents` panel | `/api/vector-{id}/query`, `listDocuments`, `removeDocument` | Chroma, FAISS, Milvus, OpenSearch, Elastic, pgvector, Pinecone, Weaviate, Azure AI Search, AWS S3 Vectors; ingestion and rerank reactors |
| Functions | `/function` | `/api/function-{id}/execute` | Local Python, REST, web search, ServiceNow, mail, Textract, Transcribe, OCR, image description |
| Frames and analytics | notebooks, apps | Pixel | `ds/*` (H2/SQLite grid, pandas, R), `query/*` |
| Uploads | upload dialogs | `/api/uploadFile/*`, `/api/images/*` | virus scanning optional (`VIRUS_SCANNING_*`, ClamAV) |
| Office files | docx/pptx/xlsx viewers and editors | Pixel form posts (limited by Tomcat `maxPostSize`) | POI, docx4j, `platform__pptx/docx/xlsx` projects |

## 4. Apps and portals

| Capability | Client | Server | Engine |
| --- | --- | --- | --- |
| Apps catalog (replaces Store, ADR 0002) | `/app` perspective, templates | `/api/project-{id}/*` | projects (BLOCKS, CODE, WORKSPACE, ...) |
| App Studio / code workbench | workbench, BuildApp | `/api/project-{id}/runReactor/{name}` | project reactors (sandboxed), `NODE_SERVER_ENDPOINT` node-builder |
| App portal isolation (Bastion) | `/api/app/portal` call | `AppPortalResource`, `PortalHostFilter`, `PortalGrants`, `PublicHomeCheckFilter` | `PORTAL_ORIGIN` setting |
| Sharing | `/s/:projectId/*` | `/api/share/i-{insightId}`, `ShareSessionFilter` | dependency-aware sharing (Bastion) |
| Embedding | `SMSS_EMBED_AUTH` iframe auth | Bearer + `Bearer-Provider` | — |

## 5. Collaboration

| Capability | Where |
| --- | --- |
| "Brain" collaboration: mail and Graph import, classification, memory, work items, routines, digital twin | engine `collaboration/*`, `reactor/collaboration/*`; `COLLABORATION_DATABASE_ENABLED` (default false) |
| Microsoft/Google connectors | client `api/ms-graph.ts`, `api/connectors.ts`, `profile-connectors` panel; server `/msgraph/*` |
| GitHub App integration | server `/github/*` (client GitHub App feature removed recently) |
| Notifications | client `/notifications`; engine Notification DB (`NOTIFICATION_DATABASE_ENABLED`) |
| Voice | LiveKit (`LIVEKIT_*`) |

## 6. Administration, security and governance

| Capability | Client | Server | Engine |
| --- | --- | --- | --- |
| Login providers | `/login` | `/api/auth/login*` (native, OAuth/OIDC, LDAP, LinOTP, SAML) | `social.properties`, token fillers |
| First-admin setup (Bastion server; no client screen yet) | — | `POST /api/auth/createInitialAdmin`, `SMSS_INITIAL_ADMIN`, `/adminconfig/setInitialAdmins` | `SecurityBootstrapUtils` |
| Members, groups, permissions | `/admin/members`, `team-permissions` | `/api/auth/{engine,project,insight,user,group,permissionBatch}/*` | `auth/utils/*`, permission batches |
| Platform roles and capabilities (Bastion) | admin | `/auth/admin/capability/*`, `setUserRole`, `effectiveAccess` | `PlatformRole` (MEMBER, MAKER, BUILDER), `PlatformCapability` |
| Service accounts / API users | `/admin/service-accounts` | `createAPIUser`, `ApiUserLoginFilter` | — |
| Personal access keys | `/user` | `UserAccessKeyFilter`, `/api/auth/user/*AccessKey*` | — |
| Guardrails | `/guardrail` perspective, `engine-guardrails` panel | — | guardrail engines and pipelines; hit limits can close rooms or lock users |
| Audit and enterprise usage (Bastion) | enterprise-usage app (`platform__enterprise-usage`), auditlog app | — | AuditLogs DB, `AuditChainStore`, `AdminGetEnterpriseUsage*` reactors |
| Social properties and RDF map viewers | `/admin/social-properties`, `view-rdf-map` | `/auth/modifyLoginProperties/*` | `DIHelper.getConcealedRDFMapContents` |
| Themes | `/admin/admin-theme` | `/api/themes/*` | themes DB |
| Admin query | `/admin/admin-query` | Pixel | — |
| Health | — | `/health`, `/health/ready`, `/health/details` | DBLoader state |

## 7. Developer tooling

| Tool | Package | What it does |
| --- | --- | --- |
| `@semoss/cli` | `packages/cli` | `init` and `deploy` of apps with access keys |
| VS Code extension | `packages/vscode-extension` | Zip/deploy client, portals, py folders and `.smss` files; chatbot webview |
| Chrome extension | `packages/chrome-extension` | Runs Playwright scripts (upstream; refers to the removed Playground) |
| Desktop app | `packages/desktop` | Electron window onto a hosted client; local CLI relay with consent prompts |
| OpenAPI export | server `scripts/generate-api` | Generates `openapi.json` and optionally a TS SDK |
| In-app user guide | `docs/user-guide` | Static HTML shipped in the client build (air-gap safe) |
