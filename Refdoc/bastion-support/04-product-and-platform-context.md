# 4. Product and Platform Context

This chapter gives the product and platform background a support engineer needs: what Bastion is meant to be (`docs/PRODUCT_VISION.md`), what was planned for Alpha 1 and where the product actually is (`docs/product/alpha-1-roadmap.md`), how the upstream SEMOSS platform is organised (`docs/reference/SEMOSS_PLATFORM_OVERVIEW.md`), how access to resources is controlled (`docs/reference/SEMOSS_ACCESS_CONTROL.md`), and the shared vocabulary (`docs/reference/TERMINOLOGY.md`). Where a statement was cross-checked against the sibling repositories, the sibling path is given.

Reliability of the sources, from their frontmatter (chapter 3 explains the scheme):

| Document | `agent_readable` | `precision` | `status` | Last changed | How far to trust it |
|---|---|---|---|---|---|
| `docs/PRODUCT_VISION.md` | `false` | `low` | `pre-draft` | 2026-10-06 | Direction only; many sections are placeholders |
| `docs/product/alpha-1-roadmap.md` | `true` | `high` | `proposed` | 2026-11-12 | Plan is historical; the Status section is current as of 2026-11-12 |
| `docs/reference/SEMOSS_PLATFORM_OVERVIEW.md` | `true` | `medium` | `proposed` | 2026-10-06 | Good mental model of upstream SEMOSS; check type names against code |
| `docs/reference/SEMOSS_ACCESS_CONTROL.md` | `true` | `medium` | `accepted` | 2026-11-12 | Governing description, with Bastion's differences |
| `docs/reference/TERMINOLOGY.md` | `true` | `high` | `accepted` | 2026-09-18 | Authoritative |

## 4.1 Product vision and strategy

`docs/PRODUCT_VISION.md` is explicitly a *pre-draft* (`docs/PRODUCT_VISION.md:1-5`, and the index calls it "pre-draft version", `docs/README.md:18`). It was written by Matt Keating between 2026-09-15 and 2026-10-06 (`git log -- docs/PRODUCT_VISION.md`). Its purpose is to define the outcomes Bastion aims for, the pillars that organise it, and the principles and boundaries that guide decisions (`docs/PRODUCT_VISION.md:11`).

### 4.1.1 Section status

| Section | State | Content | Source |
|---|---|---|---|
| Problem and opportunity | Rough notes | Model market is fragmented, so a single-provider "one stop shop" is unattractive; frontier models from Anthropic and OpenAI at frontier prices; open-source models cheaper but slightly worse; CSP access (AWS, Azure) at a premium; Microsoft embeds less capable models at extra cost; harnesses are often ecosystem-specific; OpenRouter gives model diversity but adds cost and no governance or user tooling; privacy concerns about SaaS, CSP or on-prem hosting | `docs/PRODUCT_VISION.md:13-29` |
| Target customers and users | Placeholder only | Guidance text, no content | `docs/PRODUCT_VISION.md:31-33` |
| Product promise | Written | See 4.1.2 | `docs/PRODUCT_VISION.md:35-41` |
| Intended outcomes | "Coming soon" | none | `docs/PRODUCT_VISION.md:43-45` |
| Product pillars | Partly written | See 4.1.3 | `docs/PRODUCT_VISION.md:47-73` |
| Differentiation | "Coming soon" | Should explain how Bastion differs from SEMOSS and adjacent products | `docs/PRODUCT_VISION.md:75-77` |
| Product principles | "Coming soon" plus one bullet | "Web and local" | `docs/PRODUCT_VISION.md:79-83` |
| Boundaries and non-goals | "Coming soon" plus one bullet | Bastion is general purpose; no vertical- or customer-specific features | `docs/PRODUCT_VISION.md:85-89` |
| Footnotes | Open questions | "What is a preconfigured prompt?" and "What are hooks?" | `docs/PRODUCT_VISION.md:92-93` |

### 4.1.2 Product promise

Thoriva's promise is to "deliver one open-standards platform to build, run, and govern AI and applications", quoted from a Thoriva executive leadership brief dated 2026-09-22. Bastion, one component of Thoriva's portfolio, promises to "enable AI-assisted work and citizen application development while providing organizations with oversight and control of enterprise-wide AI use" (`docs/PRODUCT_VISION.md:37`). It combines three offerings for three audiences (`docs/PRODUCT_VISION.md:39-41`):

| Offering | Audience |
|---|---|
| AI chat and an AI workspace | Business users |
| Application development and deployment platform | Citizen developers |
| AI governance platform | Enterprise administrators |

### 4.1.3 Product pillars

The promise rests on three pillars that "together turn AI capability into governed, everyday work" (`docs/PRODUCT_VISION.md:51`).

| Pillar | What Bastion provides | Source |
|---|---|---|
| Enterprise AI Management / Runtime AI Governance | **Model Management** (model configuration, model registry, guardrails, audit and activity logging, API and MCP gateways, SDKs); **Agent Management** (agent configuration such as default models, custom instructions, preconfigured prompts, knowledge and supervisor-worker relationships; agent registry; tools access; execution limits on runs, reflections, time, subagent depth, number of subagents or spawns; hooks); **Skills Management** (definition and registry); granular **Access Controls** | `docs/PRODUCT_VISION.md:53-60` |
| Harness | Managed access to enterprise resources (databases, vector stores, files, web services such as AWS Transcribe, Azure Document Intelligence, enterprise search, ServiceNow); optional access to local resources (files, CLI tools); collaboration; guardrailed multi-agent systems | `docs/PRODUCT_VISION.md:62-69` |
| Build, Deploy, and Runtime | "Coming soon" | `docs/PRODUCT_VISION.md:71-73` |

```mermaid
flowchart TD
    PROMISE["Thoriva promise: one open-standards platform to build, run and govern AI and applications"] --> BPROM["Bastion promise: AI-assisted work and citizen development with enterprise oversight"]
    BPROM --> P1["Pillar: Enterprise AI Management"]
    BPROM --> P2["Pillar: Harness"]
    BPROM --> P3["Pillar: Build, Deploy and Runtime (coming soon)"]
    P1 --> P1A["Models, agents, skills, access controls"]
    P2 --> P2A["Enterprise and local resources, collaboration, multi-agent"]
    BPROM --> U1["Business users: AI chat and workspace"]
    BPROM --> U2["Citizen developers: build and deploy apps"]
    BPROM --> U3["Administrators: AI governance"]
```

How this maps to the running product: guardrails, models, skills, agents, storage, databases and vector stores appear as perspectives in the client (section 4.2.3), and they are SEMOSS engine and project types underneath (section 4.3.5).

## 4.2 Alpha 1 roadmap

`docs/product/alpha-1-roadmap.md` is an interim roadmap "to be used while a more comprehensive roadmap is being developed" (`docs/product/alpha-1-roadmap.md:9`). It was added on 2026-09-22 (commit `14d7ee4`), revised on 2026-10-06 (`51578d9`), and given a Status section on 2026-11-12 (`69257c2`).

### 4.2.1 Background and foundational UI decisions

The Bastion UI combines patterns from a lightweight developer IDE and an LLM desktop harness. The target shell was described in a shell specification that has since been superseded and removed from `bastion-client` (commit `22a95e2b9` in that repository); Thoriva may make design concessions because of decisions in upstream `semoss-ui` (`docs/product/alpha-1-roadmap.md:13`). Two decisions are foundational: a left-aligned navigation bar, and inside it a left-aligned activity bar for switching perspectives (`docs/product/alpha-1-roadmap.md:15-18`). The target perspectives, in activity-bar order, were Apps, Cowork, Models, Skills, Agents, Functions, MCP Servers, Storage, Databases, Vector DBs, Guardrails, App Builder and Admin Settings (`docs/product/alpha-1-roadmap.md:20-34`).

### 4.2.2 The planned releases

Alpha 1 is five releases: four pre-alpha releases, then Alpha 1 itself; capability is defined on two axes, perspectives and hosts (`docs/product/alpha-1-roadmap.md:38-40`). The version names follow the release strategy's scheme, where `0.1.0-alpha.0.N` is pre-alpha (internal, unstable) and `0.1.0-alpha.N` is alpha (usable, feature-incomplete) (`docs/reference/RELEASE_STRATEGY.md:29-30`). Only Alpha 1 has a date, Oct 16 (2026). The roadmap item table, reorganised by release (`docs/product/alpha-1-roadmap.md:42-64`):

| Release | Date | Items |
|---|---|---|
| `0.1.0-alpha.0.1` | none | Models, Skills, Guardrails, Web Host |
| `0.1.0-alpha.0.2` | none | Home, Cowork, Agents |
| `0.1.0-alpha.0.3` | none | Storage, Desktop Host |
| `0.1.0-alpha.0.4` | none | Apps, App Builder |
| `0.1.0-alpha.1` | Oct 16 | User feedback mechanism; "Issue: Claude specific metadata"; Desktop Host - Local Storage marked "?" (undecided) |
| Out of scope for Alpha 1 | n/a | Functions, MCP Servers, Databases, Vector DBs, Admin Settings, Desktop Host - Model Subscription, Resource store (browse discoverable resources and request access) |

```mermaid
flowchart LR
    R1["0.1.0-alpha.0.1: Models, Skills, Guardrails, Web Host"] --> R2["0.1.0-alpha.0.2: Home, Cowork, Agents"]
    R2 --> R3["0.1.0-alpha.0.3: Storage, Desktop Host"]
    R3 --> R4["0.1.0-alpha.0.4: Apps, App Builder"]
    R4 --> R5["0.1.0-alpha.1 (Oct 16): feedback, Claude metadata issue"]
    OUT["Out of scope: Functions, MCP Servers, Databases, Vector DBs, Admin Settings, model subscription, resource store"]
```

### 4.2.3 Status on 2026-11-12

The Status section records that the Oct 16 date passed with no release tagged, and that the client has moved on from the plan (`docs/product/alpha-1-roadmap.md:66-74`). No release tags exist in the local clones of any of the four repositories (`git tag` in each, 2026-11-19).

| Plan | What actually happened | Source |
|---|---|---|
| Activity bar of 13 target perspectives | Activity Bar is Apps, Cowork, Agents, Skills, Models, Routers, Storage, Databases, Vector, Functions and Guardrails, with Notifications below; Admin and the profile sit outside it | `docs/product/alpha-1-roadmap.md:70` |
| Storage in pre-alpha 3; Databases, Vector DBs, Functions out of scope | All four were hidden for alpha 1 on 2026-09-25 (bastion-client!28) and are visible again | `docs/product/alpha-1-roadmap.md:71` |
| Admin Settings out of scope | Exists as Admin | `docs/product/alpha-1-roadmap.md:71` |
| MCP Servers and App Builder perspectives | Not perspectives; App Studio became Apps; Routers became a perspective of its own | `docs/product/alpha-1-roadmap.md:72` |
| Resource store out of scope | Shipped as a Store, then folded into the catalogs, each listing discoverable resources with an access request (bastion-client ADR 0002, "Apps replaces the Store") | `docs/product/alpha-1-roadmap.md:73` |
| Desktop Host in pre-alpha 3; model subscription out of scope | Desktop host ships as Bastion Desktop, a macOS app, and its model subscription (Claude Code or Codex) shipped with it | `docs/product/alpha-1-roadmap.md:74` |

```mermaid
timeline
    title Alpha 1 roadmap events
    2026-09-22 : Roadmap and product vision draft added
    2026-09-25 : Storage, Databases, Vector DBs and Functions hidden for alpha 1 in bastion-client MR 28
    2026-10-06 : Roadmap maintenance update
    2026-10-16 : Planned 0.1.0-alpha.1 date passes with no tag
    2026-11-12 : Status section records where the client has moved on
```

## 4.3 SEMOSS platform overview

`docs/reference/SEMOSS_PLATFORM_OVERVIEW.md` introduces the upstream platform Bastion is forked from.

### 4.3.1 What SEMOSS is

SEMOSS is an open-source data, analytics and AI platform for connecting organisational resources, building applications, agents and reusable AI capabilities, executing data and model operations, and administering access. Its RDF and semantic-web roots remain visible in graph processing and metadata; it now supports databases, language models, vector stores, storage, functions, guardrails, app development and AI-agent workflows (`docs/reference/SEMOSS_PLATFORM_OVERVIEW.md:11`).

### 4.3.2 Repositories and roles

Of more than 50 SEMOSS repositories, three matter to Bastion; they are versioned separately but released together as a coordinated platform (`docs/reference/SEMOSS_PLATFORM_OVERVIEW.md:15-23`). Bastion forks each one (`docs/reference/TERMINOLOGY.md:22-24`).

| Upstream | Role | Implementation | Responsibility | Bastion fork |
|---|---|---|---|---|
| `semoss-ui` | client | TypeScript/React monorepo | User-facing applications, shared UI libraries, developer tools | `bastion-client` |
| `Monolith` | server | Java/Maven WAR | Web entry points, authentication, sessions, HTTP and WebSocket access, MCP integration | `bastion-server` |
| `Semoss` | engine | Java/Maven project | Data and AI integration, execution, resource management, security, caching, clustering | `bastion-engine` |

The document's own diagram is a simple stack, users to `semoss-ui` to `Monolith` to `Semoss`, and it warns that it is not a deployment, protocol, trust-boundary or execution-flow view (`docs/reference/SEMOSS_PLATFORM_OVERVIEW.md:27-40`).

```mermaid
flowchart TD
    USERS["Users, administrators and developers"] --> UI["semoss-ui (client)"]
    UI --> MONO["Monolith (server)"]
    MONO --> SEM["Semoss (engine)"]
    UI -.->|"forked as"| BC["bastion-client"]
    MONO -.->|"forked as"| BS["bastion-server"]
    SEM -.->|"forked as"| BE["bastion-engine"]
    SEM --> EXT["External systems: data sources, AI models, vector DBs, storage, identity providers, GitHub, MCP"]
```

### 4.3.3 External integrations

SEMOSS connects to relational, graph, RDF, file-based and API-exposed data sources; language and other AI models; vector databases and knowledge repositories; cloud and other storage; identity providers; GitHub repositories and webhooks; and MCP clients, servers and tools (`docs/reference/SEMOSS_PLATFORM_OVERVIEW.md:44-52`).

### 4.3.4 Client applications and developer tools

The `semoss-ui` monorepo holds several independently buildable applications and tools (`docs/reference/SEMOSS_PLATFORM_OVERVIEW.md:56-78`).

| Kind | Name | Purpose | Bastion note |
|---|---|---|---|
| Application | Main client | Browse and manage resources; create and operate apps, agents and skills; admin settings | Basis of `bastion-client` |
| Application | Playground | AI conversations; experiment with models, prompts, knowledge, workspaces and MCP tools | Bastion stopped building and shipping it on 2026-10-05 (commit "chore(deploy): stop building and shipping the retired Playground app") |
| Application | Terminal | Explore and edit files, work in app and user scopes, execute Pixel operations, inspect results and logs | Folded into the client as the Pixel REPL panels; the full terminal app was not ported (`docs/fork/FORK_STRATEGY.md:74`) |
| Application | Audit log | Inspect audit information through filters, summaries, timelines, tables and exports | |
| Application | Legacy BI | Separately packaged legacy analytics and BI interface | |
| Tool | VS Code extension | Create, package, deploy and manage SEMOSS apps and instances | |
| Tool | Browser automation extension | Run and monitor browser-automation workflows associated with Playground | |
| Tool | Command-line interface | Initialise and deploy SEMOSS apps from a terminal | |

### 4.3.5 Projects and engines

SEMOSS organises managed resources into **projects** (collections of artifacts, configuration and dependencies that users run or interact with) and **engines** (managed access to resources that projects and the platform use). The platform does not enforce the distinction, but a useful model is that users often create projects and administrators often configure engines (`docs/reference/SEMOSS_PLATFORM_OVERVIEW.md:82-90`).

Project types (`docs/reference/SEMOSS_PLATFORM_OVERVIEW.md:94-99`):

| User-facing type | `project_type` | Intended use |
|---|---|---|
| App | `CODE`, `BLOCKS` | Build, run and share applications, code-based or visual block-based |
| Agent | `WORKSPACE` | An AI assistant with instructions, models, knowledge, skills and tools |
| Skill | `SKILL` | Reusable instructions, tools, integrations and workflows for agents and apps |
| Insight | `INSIGHT` | A saved analytical, execution or interaction experience |

Engine types (`docs/reference/SEMOSS_PLATFORM_OVERVIEW.md:103-110`):

| Engine type | `engine_type` | Intended use |
|---|---|---|
| Model | `MODEL` | Connect to and use AI models |
| Database | `DATABASE` | Structured data, metadata inspection and queries |
| Vector | `VECTOR` | Knowledge resources for retrieval and semantic search |
| Storage | `STORAGE` | Browse unstructured data storage |
| Function | `FUNCTION` | Reusable functionality for apps and AI workflows |
| Guardrail | `GUARDRAIL` | Safety, compliance or reliability controls on AI interactions |

Cross-check against `bastion-engine`: the engine catalog enum is `DATABASE, STORAGE, MODEL, VECTOR, FUNCTION, GUARDRAIL`, plus `VENV` ("not really used anymore") and `PROJECT` (the kind used for projects) (`bastion-engine/src/prerna/engine/api/IEngine.java:50-56`). The project enum is `BLOCKS, CODE, WORKSPACE, SKILL, INSIGHTS, NOTEBOOK, AUTOMATION` (`bastion-engine/src/prerna/project/api/IProject.java:77-78`), so the value is spelled `INSIGHTS` in code, not `INSIGHT`, and `NOTEBOOK` and `AUTOMATION` exist but are not documented.

```mermaid
flowchart TD
    RES["Resource"] --> PROJ["Project (often user-created)"]
    RES --> ENG["Engine (often admin-configured)"]
    PROJ --> APP["App: CODE or BLOCKS"]
    PROJ --> AGT["Agent: WORKSPACE"]
    PROJ --> SKL["Skill: SKILL"]
    PROJ --> INS["Insight: INSIGHTS in code"]
    ENG --> MOD["MODEL"]
    ENG --> DB["DATABASE"]
    ENG --> VEC["VECTOR"]
    ENG --> STO["STORAGE"]
    ENG --> FUN["FUNCTION"]
    ENG --> GRD["GUARDRAIL"]
    AGT -.->|"uses"| MOD
    AGT -.->|"uses"| SKL
    APP -.->|"depends on"| ENG
```

### 4.3.6 Reactors and Pixel

Every action in Bastion is carried out by a **reactor**: a named command such as `ListSkills`, `GetModelMetadata` or `GenerateRoomName` that the SEMOSS server knows how to run. When the UI or a script asks for something (for example "CreateSkill with this name and content"), SEMOSS finds the reactor, passes it the inputs, and the reactor validates them, does the work and returns a result (`docs/reference/SEMOSS_PLATFORM_OVERVIEW.md:112-114`). The three examples exist as classes in the engine: `bastion-engine/src/prerna/reactor/agent/skill/ListSkillsReactor.java`, `bastion-engine/src/prerna/reactor/security/GetModelMetadataReactor.java` and `bastion-engine/src/prerna/reactor/model/GenerateRoomNameReactor.java`.

The overview mentions **Pixel** only once, as what the Terminal executes (`docs/reference/SEMOSS_PLATFORM_OVERVIEW.md:66`). Other documents show what it is in practice: a Pixel is a reactor call written as `Name(arg=value);`, for example `MyEngines(engineTypes=['MODEL']);` and `CreateGuardrailEngine(guardrail=[...], guardrailDetails=[...]);`, which operators run as a signed-in user (`docs/reference/GUARDRAIL_SEEDING.md:9-11,27-28,38`). The client's terminal panels are "the Pixel REPL behind the engine, project and workspace terminal panels" (`docs/fork/FORK_STRATEGY.md:74`). On the server, Pixel arrives through the `POST /engine/runPixel` resource (`bastion-server/src/prerna/semoss/web/services/local/NameServer.java:107,161-165`), and apps call `runPixel` for data queries, uploads and project Python (`docs/guides/vibe-coding-with-bastion.html:689`).

```mermaid
sequenceDiagram
    participant U as UI, app or operator
    participant S as bastion-server (Monolith)
    participant E as bastion-engine (Semoss)
    participant R as Reactor, e.g. ListSkills
    U->>S: POST engine/runPixel with ListSkills()
    S->>S: Check session and user
    S->>E: Run the Pixel in the user's insight
    E->>R: Find reactor by name and pass inputs
    R->>R: Validate inputs and check permissions
    R->>E: Result
    E->>S: Pixel response
    S->>U: JSON result
```

The middle steps (session, insight, permission checks) are summarised from the overview's description and the access-control rules below; the detailed request path is covered in the main Bastion knowledge base, not in `bastion-support`.

## 4.4 Access control model

`docs/reference/SEMOSS_ACCESS_CONTROL.md` (`status: accepted`) describes how access to **resources**, meaning SEMOSS projects and engines (`docs/reference/SEMOSS_ACCESS_CONTROL.md:11`), is controlled. The model has three dimensions: users and groups hold permissions; permissions set the level of access; visibility flags set the resource's accessibility (`docs/reference/SEMOSS_ACCESS_CONTROL.md:15-19`).

### 4.4.1 Permission levels

Each resource has an owner-managed access list; each entry gives a user or group one level (`docs/reference/SEMOSS_ACCESS_CONTROL.md:23-29`).

| Level | Can do | Engine id |
|---|---|---|
| `READ_ONLY` | Use or run it: run a model, execute a function, view an app | 3 |
| `EDIT` | Everything `READ_ONLY` can, plus modify the resource and grant `EDIT` or `READ_ONLY` | 2 |
| `OWNER` | Everything `EDIT` can, plus delete, grant `OWNER`, and change visibility | 1 |

The ids come from `bastion-engine/src/prerna/auth/AccessPermissionEnum.java:38-40`: a lower number is a higher level. Permissions can be given an **end date** (`docs/reference/SEMOSS_ACCESS_CONTROL.md:31`).

### 4.4.2 Users and groups

Users hold a permission directly; groups hold one on behalf of their members. Groups are either **identity provider groups** (assigned by the user's identity provider) or **custom groups** (assigned by a SEMOSS admin). A user with both a direct and a group permission gets the higher level: `OWNER` beats `EDIT` beats `READ_ONLY` (`docs/reference/SEMOSS_ACCESS_CONTROL.md:35-39`).

### 4.4.3 Visibility flags

Two independent booleans that the owner sets (`docs/reference/SEMOSS_ACCESS_CONTROL.md:43-58`):

| `GLOBAL` | `DISCOVERABLE` | What a user with no permission sees |
|---|---|---|
| `false` | `false` | Nothing; access only through an explicit permission |
| `false` | `true` | The resource appears in the discoverable catalog and they can request access |
| `true` | either | Usable by everyone (everyone gets `READ_ONLY`); discoverability is moot |

Discoverable is not access: a user who finds a resource can only request access, and a user with `EDIT` or `OWNER` must approve the request (`docs/reference/SEMOSS_ACCESS_CONTROL.md:60`).

```mermaid
flowchart TD
    REQ["User asks to use a resource"] --> DIR{"Direct or group permission?"}
    DIR -->|"yes"| HIGH["Effective level is the highest of direct and group (OWNER over EDIT over READ_ONLY), unless past its end date"]
    DIR -->|"no"| GLB{"GLOBAL is true?"}
    GLB -->|"yes"| RO["READ_ONLY for everyone"]
    GLB -->|"no"| DSC{"DISCOVERABLE is true?"}
    DSC -->|"yes"| CAT["Visible in catalog, can request access"]
    DSC -->|"no"| NONE["Invisible, no access"]
    CAT --> APPROVE["EDIT or OWNER holder approves or denies"]
```

### 4.4.4 How sharing works

Sharing means an `EDIT` or `OWNER` holder adding an entry to the resource's access list: `EDIT` holders can grant `EDIT` or `READ_ONLY`, only `OWNER` holders can grant `OWNER`, and only `OWNER` can change `GLOBAL` and `DISCOVERABLE` (`docs/reference/SEMOSS_ACCESS_CONTROL.md:27-29,43`). Access can also start from the other side, through a request on a discoverable resource.

```mermaid
sequenceDiagram
    participant Q as Requester
    participant C as Catalog (client)
    participant O as EDIT or OWNER holder
    participant P as Resource access list
    Q->>C: Browse discoverable resources
    C->>Q: Resource shown with Request access
    Q->>O: Access request
    Q->>C: View or withdraw own pending request (Bastion only)
    O->>P: Approve and add user at a permission level
    P->>Q: Resource now usable at that level
```

### 4.4.5 Where Bastion differs

Bastion keeps the model but changes some rules (`docs/reference/SEMOSS_ACCESS_CONTROL.md:62-70`), with the merge requests listed in `docs/reference/BASTION_CHANGES_VS_V6.md` (chapter 5):

| Rule | Detail | Source |
|---|---|---|
| Running an agent | `RunAgent` against a project needs `EDIT` on that project | `docs/reference/SEMOSS_ACCESS_CONTROL.md:66`, `docs/reference/BASTION_CHANGES_VS_V6.md:34,124` (engine !49) |
| Attaching dependencies | `SetProjectDependencies` needs access to each dependency (view access, per the changes document) | `docs/reference/SEMOSS_ACCESS_CONTROL.md:66`, `docs/reference/BASTION_CHANGES_VS_V6.md:124` |
| Sharing agents and model routers | Also shares what they depend on, always as `READ_ONLY`; propagating needs `EDIT` on the project; a refused share returns HTTP 403 | `docs/reference/SEMOSS_ACCESS_CONTROL.md:67`, `docs/reference/BASTION_CHANGES_VS_V6.md:39,77` (server !4, !13, engine !9) |
| Administrators | Can edit details of resources they don't own, and delete Skills and Workspaces they don't own | `docs/reference/SEMOSS_ACCESS_CONTROL.md:68` |
| Access requests | Requesters can see their own pending requests and withdraw them (`MyAccessRequest`, `WithdrawAccessRequest`) | `docs/reference/SEMOSS_ACCESS_CONTROL.md:69`, `docs/reference/BASTION_CHANGES_VS_V6.md:123` (engine !19) |
| CODE apps | Appear in the Apps catalog only after the owner publishes them (`PublishProject`, `UnpublishProject`) | `docs/reference/SEMOSS_ACCESS_CONTROL.md:70`, `docs/reference/BASTION_CHANGES_VS_V6.md:30,140` (engine !70) |

## 4.5 Terminology

`docs/reference/TERMINOLOGY.md` (`status: accepted`, `precision: high`) defines the shared vocabulary (`docs/reference/TERMINOLOGY.md:11`). Every term it defines:

| Group | Term | Definition | Source |
|---|---|---|---|
| Products and projects | Bastion | The product created as a fork of SEMOSS | `docs/reference/TERMINOLOGY.md:17` |
| Products and projects | SEMOSS | The overall upstream product and platform from which Bastion is forked | `docs/reference/TERMINOLOGY.md:18` |
| Products and projects | `Semoss` | The upstream engine project | `docs/reference/TERMINOLOGY.md:19` |
| Products and projects | `Monolith` | The upstream server project | `docs/reference/TERMINOLOGY.md:20` |
| Products and projects | `semoss-ui` | The upstream client project | `docs/reference/TERMINOLOGY.md:21` |
| Products and projects | `bastion-client` | Bastion's client project, forked from `semoss-ui` | `docs/reference/TERMINOLOGY.md:22` |
| Products and projects | `bastion-server` | Bastion's server project, forked from `Monolith` | `docs/reference/TERMINOLOGY.md:23` |
| Products and projects | `bastion-engine` | Bastion's engine project, forked from `Semoss` | `docs/reference/TERMINOLOGY.md:24` |
| Architectural roles | client | An application or tool that consumes capabilities exposed by the server | `docs/reference/TERMINOLOGY.md:30` |
| Architectural roles | server | The layer that exposes network interfaces to clients, handles concerns such as authentication and sessions, and coordinates access to engine capabilities | `docs/reference/TERMINOLOGY.md:31` |
| Architectural roles | engine | The backend layer that (a) integrates and manages data and AI assets and (b) executes operations against them | `docs/reference/TERMINOLOGY.md:32` |
| Fork and upstream management | hard fork | An independently maintained fork expected to diverge substantially from upstream; upstream changes may be taken selectively, but staying in sync is not an objective | `docs/reference/TERMINOLOGY.md:38` |
| Fork and upstream management | tracking fork | An independently maintained fork meant to stay closely aligned with upstream; local changes are minimised or isolated so upstream changes can be taken routinely | `docs/reference/TERMINOLOGY.md:39` |
| Fork and upstream management | fork point | The exact upstream commit a Bastion project starts from; a release or directory name is not enough unless it resolves to a recorded commit | `docs/reference/TERMINOLOGY.md:40` |

Usage conventions (`docs/reference/TERMINOLOGY.md:44-46`):

- **SEMOSS** (capitals) is the overall upstream platform; `Semoss` (code format) is the upstream engine project.
- Repository and project identifiers such as `semoss-ui` and `bastion-client` are written in code format.
- Lowercase **client**, **server** and **engine** mean architectural roles, not named projects.

Other terms that this chapter's sources use but `TERMINOLOGY.md` does not define: resource, project, engine type, project type, reactor, Pixel, perspective, activity bar, Cowork, Bastion Desktop, Routers, discoverable, `GLOBAL`. They are defined in their sections above (4.2 to 4.4) and collected in chapter 15.

## 4.6 Related chapters

- Chapter 3 explains the metadata values quoted in this chapter.
- Chapter 5 covers the fork, branch and release strategy and the full list of Bastion's changes against SEMOSS 6.0.0.
- Chapter 11 covers guardrail seeding, which uses the guardrail engine type and Pixel calls described here.
- Chapter 15 is the glossary.
