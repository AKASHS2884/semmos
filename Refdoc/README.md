# Bastion Knowledge Base

A reference for understanding, running, building, deploying and maintaining the Bastion platform: four repositories under `C:\Bastion` (`bastion-engine`, `bastion-server`, `bastion-client`, `bastion-support`). Every non-obvious statement cites the file it came from (`repo/path:line`). Anything that could not be verified from the code is marked **Unverified**, and every **recommendation** that does not exist in the repos is labelled as such.

Status: first complete version, 2026-11-18. Analysed: engine `dev`, server `dev` (HEAD `cfa65b03`), client `main`, support `main` (HEAD `1d6ce17`). Read-only analysis; no repo was modified, nothing was built or deployed.

## The system in one paragraph

Bastion is Thoriva's fork of the open-source SEMOSS AI platform. `bastion-engine` is the Java runtime (the Pixel command language, reactors, pluggable engines for databases, models, vector stores, storage, functions and guardrails, security, agents, Python/R workers). `bastion-server` is the `Monolith` web application on Tomcat 11 that exposes it over REST and WebSockets with authentication. `bastion-client` is a React 19 monorepo whose built static files are served by Tomcat and call `/Monolith/api` on the same origin. `bastion-support` holds Bastion's docs and the scripts that deploy to the shared **bastion-dev** server, a single hand-built AWS EC2 host running Docker Compose (Caddy, the SEMOSS container, Postgres). Today the dev deployment layers Bastion's changed classes and files onto an upstream SEMOSS image. There is no CI/CD for the engine or server, and no Bastion image exists yet; [15](15-deployment-dev-and-aws.md) gives a recommended AWS container target.

## Reading order

| # | Document | What it covers |
| --- | --- | --- |
| 01 | [System overview](01-system-overview.md) | What Bastion is, the four repos, relation to SEMOSS, glossary |
| 02 | [Technology stack](02-technology-stack.md) | Languages, frameworks, libraries and versions per repo |
| 03 | [Repository map](03-repository-map.md) | Annotated trees; "where do I change X" |
| 04 | [Architecture](04-architecture.md) | Context, containers, server/engine/client components, threading, extension points |
| 05 | [Functional capabilities](05-functional-capabilities.md) | Feature catalog mapped to client, server and engine code |
| 06 | [Integration between repos](06-integration-between-repos.md) | Build-time and runtime contracts, version compatibility, change flow, upstream intake |
| 07 | [Sequence diagrams](07-sequence-diagrams.md) | Startup, login (native, OAuth), Pixel, LLM with guardrails, agents, engine creation, upload, RAG, WebSocket, scheduler, app portal, deployment |
| 08 | [Data model](08-data-model.md) | 10 system databases / 153 tables, 15 ER diagrams, table dictionary, lifecycle, backups |
| 09 | [Security and access control](09-security-access-control.md) | Auth providers, filter chain, permissions, platform roles, guardrails, FIPS, secrets, findings |
| 10 | [Configuration reference](10-configuration-reference.md) | Config files, `RDF_Map.prop` keys, environment variables, per-environment summary |
| 11 | [Build and packaging](11-build-and-packaging.md) | Maven, pnpm/Turbo, artifacts, packaging options, build issues |
| 12 | [Docker containerization](12-docker-containerization.md) | Images, hierarchy, runtime image contents, local image build, compose topology, debugging |
| 13 | [Local development](13-local-development.md) | Windows setup; all-Docker, hybrid and from-source paths; debugging; common problems |
| 14 | [CI/CD](14-ci-cd.md) | Client GitLab pipeline, inherited workflows, who builds what, branching and release |
| 15 | [Deployment: bastion-dev and AWS](15-deployment-dev-and-aws.md) | Current AWS setup, overlay deployment step by step, rollback, recommended ECR/ECS target |
| 16 | [Operations and maintenance](16-operations-maintenance.md) | Health, logs, monitoring, backup/restore, upgrades, upstream sync, troubleshooting |
| 17 | [Gaps, risks and open questions](17-gaps-risks-open-questions.md) | Every discrepancy, risk and unverified item, prioritised |

## Paths by role

| You are... | Read |
| --- | --- |
| A new developer | 01 → 03 → 04 → 13 → 07 → 05 |
| A client (UI) developer | 01 → 04 §5 → 06 §3 → 13 Path B → 11 §4 |
| A backend developer | 04 → 07 → 08 → 10 → 11 → 13 Path A |
| DevOps / operator | 12 → 14 → 15 → 16 → 10 → 17 |
| An architect / reviewer | 01 → 04 → 06 → 09 → 15 §5 → 17 |

## Conventions

- Diagrams are Mermaid (`flowchart`, `sequenceDiagram`, `erDiagram`) and render in VS Code (with a Mermaid preview extension) and GitLab. Each diagram is followed by an explanation.
- Shell is named for every command: PowerShell, Git Bash, or Linux on a host.
- Paths in citations are relative to `C:\Bastion\`.
- Secrets, account and resource ids, IP addresses and private hostnames are never reproduced; the source file and variable name are given instead.
- "Upstream" means the SEMOSS GitHub projects (`Semoss`, `Monolith`, `semoss-ui`); "Bastion-only" means code or docs that exist only in the Bastion forks.

## Supporting material

- [00-PROMPT.md](00-PROMPT.md): the brief used to produce this knowledge base, including the quality checklist.
- `_working/`: the raw per-area analysis notes (engine, server, client, support/CI/CD/deploy, containers, data model) with full evidence. The documents above were written from these.

## Keeping this current

Re-check the documents after upstream intakes, base-image moves, schema changes, or changes to `deploy-bastion-dev.sh`. The fastest-changing facts are in 14, 15 and 17. Update the status line above when you do.
