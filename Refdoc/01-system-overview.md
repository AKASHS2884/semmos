# 01 — System Overview

Bastion is Thoriva's AI application platform, built as a fork of the open-source SEMOSS platform. It spans four Git repositories: a Java engine, a Java web/API server, a React client, and a support repo of docs and scripts. This document explains what each repo is, how they relate to upstream SEMOSS, and the vocabulary used across the rest of this knowledge base.

Sources: `bastion-engine/README.md`, `bastion-server/README.md`, `bastion-client/README.md`, `bastion-support/docs/README.md`, `bastion-support/docs/PRODUCT_VISION.md`, `bastion-support/docs/fork/FORK_STRATEGY.md`, `bastion-support/docs/reference/TERMINOLOGY.md`, `bastion-support/docs/reference/SEMOSS_PLATFORM_OVERVIEW.md`, `_working/analysis-*.md`.

## 1. What Bastion is

- **The platform.** SEMOSS (Semantic Open Source Software) brings models, databases, vector stores, storage providers and custom functions into a common framework for building AI assistants, apps and analytics (`bastion-engine/README.md`). Bastion adds Thoriva's product layer on top: a rebuilt user interface, platform roles, app portal isolation, guardrail hardening, enterprise usage reporting, a desktop app and more (`bastion-support/docs/reference/BASTION_CHANGES_VS_V6.md`).
- **Product pillars** (`PRODUCT_VISION.md:51-73`, pre-draft): governance (who can use what, with guardrails and audit), the agent harness (agents, skills, tools, MCP), and build/deploy/runtime for apps. A stated non-goal is building vertical, industry-specific features (`:89`).
- **Status.** Pre-alpha. No release has been tagged in any repo (`RELEASE_STRATEGY.md:56`; `git tag` is empty in all four). The planned version line is `0.1.0-alpha.0.N` (`product/alpha-1-roadmap.md:42-64`).

## 2. The four repositories

| Repo | Upstream equivalent | Fork type | Default branch | Role |
| --- | --- | --- | --- | --- |
| `bastion-engine` | `SEMOSS/Semoss` | Tracking fork (regular upstream merges) | `dev` | Core runtime: Pixel language, reactors, engines (database, model, vector, storage, function, guardrail, venv, MCP), security, audit, agents, rooms, Python and R workers, the SEMOSS home template, upstream Dockerfiles |
| `bastion-server` | `SEMOSS/Monolith` | Tracking fork | `dev` | Web/API layer packaged as the `Monolith` WAR on Tomcat: servlet filters, authentication, REST apps, WebSockets, health endpoints, startup listener |
| `bastion-client` | `SEMOSS/semoss-ui` | Hard fork (selective porting only) | `main` | React/TypeScript pnpm monorepo: the main web client plus desktop (Electron), enterprise-usage, browser-automation, Chrome extension, CLI and VS Code extension |
| `bastion-support` | none | Bastion-only | `main` | Product, fork, release and deployment references, plus operator scripts (`deploy-bastion-dev.sh`, `bastion-local.sh`, security-group helpers) |

Fork terms come from `FORK_STRATEGY.md:20-24` and `TERMINOLOGY.md:13-46`. All four are hosted on GitLab under `thoriva/bastion/*`, and the local clones have only `origin` pointing to GitLab (no upstream remote).

```mermaid
flowchart LR
  subgraph Upstream["Upstream SEMOSS (GitHub)"]
    US1[Semoss]
    US2[Monolith]
    US3[semoss-ui]
    QI[(quay.io/semoss images)]
  end
  subgraph Bastion["Bastion (GitLab thoriva/bastion)"]
    E[bastion-engine]
    S[bastion-server]
    C[bastion-client]
    SUP[bastion-support]
  end
  US1 -. "merge/* intake" .-> E
  US2 -. "merge/* intake" .-> S
  US3 -. "selective port" .-> C
  E -- "shaded JAR dependency" --> S
  C -- "static dist served by Tomcat SemossWeb, calls /Monolith/api" --> S
  SUP -- "scripts build, overlay and deploy" --> E
  SUP --> S
  SUP --> C
  QI -- "base image for every container" --> SUP
```

How to read it:
- Dotted arrows are code intake from upstream. The engine and server merge upstream periodically; the client only ports selected changes.
- The server depends on the engine at build time (Maven).
- The client is a static bundle that the browser loads and that calls the server's `/Monolith/api` routes.
- The support repo's scripts tie everything together for local runs and the dev deployment, on top of an upstream base image.

## 3. Runtime picture in one paragraph

A browser loads the static client bundle from Tomcat (`SemossWeb` webapp). The client calls `/Monolith/api/...` on the same origin. The `Monolith` webapp runs a filter chain (CSRF, security headers, startup check, authentication), then dispatches to a REST resource. Most features are Pixel commands posted to `/api/engine/runPixel`; the server hands them to the engine's job runner, which parses the Pixel, finds a reactor for each operation and executes it. Reactors reach databases, models, vector stores and storage only through permission- and guardrail-checked engine proxies. System metadata (users, permissions, engines, projects, audit, inference logs, scheduler) lives in a set of system databases (H2 by default, Postgres in containers). Python and R work runs in separate worker processes over TCP. Detail: [04-architecture.md](04-architecture.md).

## 4. Bastion vs upstream: where the differences are

| Area | Status | Detail |
| --- | --- | --- |
| Client UI | Bastion rewrite | New shell (Activity Bar, perspectives, panels), Thoriva design system, Cowork, Apps replacing the Store, desktop app, enterprise usage; renderer, i18n, playground and terminal packages removed (`analysis-client.md` §9) |
| Server | Upstream + Bastion features | App portal isolation (`PortalGrants`, `PortalHostFilter`, `PORTAL_ORIGIN`), first-admin bootstrap (`createInitialAdmin`), platform roles and capabilities, session-bound password verification, dependency-aware sharing (28 Bastion-only commits since the last upstream merge) |
| Engine | Upstream + Bastion features | Platform roles (MEMBER/MAKER/BUILDER), enterprise usage system app, guardrail hardening, desktop turn models, router access, S3 Vectors fixes, secret masking (92 Bastion merges) |
| Docker images and compose | Unchanged upstream | No Bastion commits on `docker/`, `docker-compose-examples/`, `local-docker-testing/` |
| CI/CD | Mostly absent | Only the client has a (manual) GitLab pipeline; engine/server GitHub workflows are inherited and do not run |
| Deployment | Bastion-only | Overlay deployment of changed classes and files onto an upstream image on one EC2 host |

## 5. Glossary

| Term | Meaning |
| --- | --- |
| Pixel | SEMOSS's command language. Expressions such as `GetUserInfo();` or `LLM(engine=..., command=...)` are parsed by a SableCC grammar (`bastion-engine/src/postfix2.grammar`) and executed as reactors |
| Reactor | A Java class (`*Reactor extends AbstractReactor`) that implements one Pixel operation. Discovered automatically by a ClassGraph scan (`ReactorFactory.java:417-532`) |
| Engine | A pluggable resource with a catalog type: DATABASE, MODEL, VECTOR, STORAGE, FUNCTION, GUARDRAIL, VENV (`IEngine.java:51-57`). Defined by an `.smss` file |
| `.smss` | A Java properties file describing an engine or project: id, alias, implementation class, connection settings, optional guardrail `PIPELINE` |
| Project | A container for an app, skill, notebook, workspace or automation (`PROJECT_ENUM_TYPE`: BLOCKS, CODE, WORKSPACE, SKILL, INSIGHTS, NOTEBOOK, AUTOMATION). System projects are named `platform__*` |
| Insight | The execution context for Pixel: user, variables, frames, recipe. Held in `InsightStore` and tied to the HTTP session |
| Frame | An in-memory or embedded table (H2/SQLite grid, pandas, R data.table, graph) used for data manipulation |
| SEMOSS home | The runtime folder (`/opt/semosshome` in containers, the `bastion-engine` repo root for development) holding `RDF_Map.prop`, `social.properties`, `db/`, `project/` and engine folders |
| `RDF_Map.prop` | Core configuration file loaded at startup into `DIHelper` |
| `social.properties` | Login provider configuration (native, OAuth providers, LDAP, SAML, ...) |
| System databases | LocalMaster, security, scheduler, themes, AuditLogs, UserTracking, ModelInferenceLogs, Prompt, Notification, Collaboration. See [08-data-model.md](08-data-model.md) |
| Guardrail | An engine that checks model input or output (PII, toxicity, prompt injection, policy). Attached to a model through a `pipeline.json` |
| Room | A conversation container for model chats and agent runs, with message history and files |
| Cowork | The Bastion client perspective for rooms, chat and agents (`/cowork`) |
| Agent harness | The loop that runs an agent: `semoss` (Java), `claude_code` (Claude Agent SDK), GitHub Copilot, inbox brief (`AgentHarnessRegistry.java:63-72`) |
| MCP | Model Context Protocol. SEMOSS exposes Pixel, Python, engines and skills as MCP tools and can call remote MCP servers |
| Platform role | Bastion's MEMBER < MAKER < BUILDER role ladder, plus grantable capabilities such as `CREATE_GUARDRAIL` and `USE_COWORK` |
| App portal | A published app served on a separate origin (`PORTAL_ORIGIN`) with its own short-lived app token |
| Overlay deployment | Bastion's dev deployment method: compile changed Java and copy changed files onto an upstream image rather than building a full image |
| Tracking fork / hard fork | Tracking fork: upstream is merged regularly with merge commits. Hard fork: upstream changes are ported selectively |
| bastion-dev | The shared development server: one EC2 instance running Caddy, the SEMOSS container and Postgres |

## 6. Where to go next

| If you want to... | Read |
| --- | --- |
| Know the stack and versions | [02-technology-stack.md](02-technology-stack.md) |
| Find code | [03-repository-map.md](03-repository-map.md) |
| Understand how it works | [04-architecture.md](04-architecture.md), [07-sequence-diagrams.md](07-sequence-diagrams.md) |
| Run it locally | [13-local-development.md](13-local-development.md) |
| Deploy it | [12-docker-containerization.md](12-docker-containerization.md), [15-deployment-dev-and-aws.md](15-deployment-dev-and-aws.md) |
| Keep it healthy | [16-operations-maintenance.md](16-operations-maintenance.md), [17-gaps-risks-open-questions.md](17-gaps-risks-open-questions.md) |
