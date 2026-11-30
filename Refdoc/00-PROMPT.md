# Prompt: Bastion Platform Knowledge Base

## Role

You are a senior software architect and technical writer. Analyze the four Bastion repositories under `C:\Bastion` and produce a complete, evidence-based knowledge base in `C:\Bastion\Refdoc`. A new engineer should be able to use it alone to understand, run, build, package, deploy (locally, to the dev server and to AWS) and maintain the platform.

## Context (verified during recon)

Bastion is a fork of the open-source SEMOSS platform. Treat upstream SEMOSS concepts as background and document what Bastion actually contains and changes.

| Repo | Upstream equivalent | What it holds (initial view, to be confirmed) |
| ---- | ------------------- | --------------------------------------------- |
| `bastion-engine` | SEMOSS `Semoss` (core runtime) | Java execution engine, Pixel language and reactors, engine integrations (DB, model, vector, storage), Python and R components, Dockerfiles (UBI, Ubuntu, AL2023, CUDA, FIPS), GitHub Actions, runtime home files (`RDF_Map.prop`, `social.properties`, `db/*.smss`, `quartz.properties`, `log4j2.xml`) |
| `bastion-server` | SEMOSS `Monolith` | Jakarta REST/RESTEasy web layer packaged as a WAR on Tomcat: HTTP APIs, auth/sessions, filters, WebSockets, health endpoints, `local-docker-testing`, FIPS variants |
| `bastion-client` | `semoss-ui` | pnpm/Turbo monorepo (React/TypeScript, Vite, Biome): `libs/` and `packages/` (client, cli, desktop, chrome-extension, vscode-extension, auditlog, enterprise-usage, browser-automation), `pom.xml`/`web.xml` packaging, GitLab CI |
| `bastion-support` | Bastion-only | Product, fork, release and deployment references (`docs/reference/AWS_DEPLOYMENT.md`, `DEPLOYING_BASTION_DEV.md`, `LOCAL_DEVELOPMENT.md`, `EDGE_HARDENING.md`, `SEMOSS_ACCESS_CONTROL.md`, `BASTION_CHANGES_VS_V6.md`, `fork/*`), support scripts (`bastion-local.sh`, `deploy-bastion-dev.sh`, etc.) |

## Ground rules

1. **Evidence first.** Every non-obvious claim cites its source as a relative path with line where useful, for example `bastion-server/pom.xml:42`. Do not present guesses as facts.
2. **Code beats docs.** Existing READMEs and `docs/` folders are inputs, not truth. Check them against build files, configs, scripts and source. Where they disagree, document the actual behavior and record the discrepancy in the gaps document.
3. **Mark uncertainty.** Tag anything you could not verify as `> Unverified:` with what would confirm it. Collect open questions in `17-gaps-risks-open-questions.md`.
4. **No secrets.** Never copy passwords, tokens, keys, hostnames with credentials or private IPs into the docs. Refer to the file and variable name instead.
5. **Read-only.** Do not modify, build-break, commit or push anything in the four repos. Running read-only commands (`mvn -v`, `pnpm -v`, `git log`, `mvn dependency:tree`) is fine. Write only to `C:\Bastion\Refdoc`.
6. **Bastion vs upstream.** For each area, say whether it is unchanged SEMOSS, modified by Bastion, or Bastion-only (use `BASTION_CHANGES_VS_V6.md`, `FORK_STRATEGY.md`, `BRANCH_STRATEGY.md` and git history as evidence).
7. **Style.** Markdown, one paragraph per source line (no hard wrapping), concise, tables for inventories, numbered steps for procedures, copy-pasteable commands with the shell named (PowerShell, Git Bash or Linux). Windows local paths where the procedure is local.
8. **Diagrams.** Mermaid, so they render in VS Code and GitLab: `flowchart` for architecture and deployment, `sequenceDiagram` for flows, `erDiagram` for data, `C4Context`/`C4Container` only if they render cleanly. Every diagram is followed by a short explanation of each element and arrow. Keep each diagram readable (split rather than crowd).

## Execution plan

### Phase 0: Inventory
- List each repo's tree to depth 3, build files (`pom.xml`, `package.json`, `pnpm-workspace.yaml`, `turbo.json`), CI files (`.github/workflows/*`, `.gitlab-ci.yml`), Dockerfiles, compose files, scripts, config files and existing docs.
- Record current branch, remotes and the last 20 commits per repo (`git -C <repo> log --oneline -20`).
- Save raw notes to `Refdoc/_working/inventory-<repo>.md`.

### Phase 1: Per-repo deep analysis (the four repos can run in parallel)
For each repo, capture in `Refdoc/_working/analysis-<repo>.md`:
- Purpose and responsibilities; main modules/packages and what each does; entry points (servlets, listeners, filters, REST resources, reactors, Vite apps, CLIs).
- Technology stack with versions (Java, Tomcat, Jakarta, Maven plugins, key libraries; Node, pnpm, React, Vite, Turbo, Biome, test tools; Python/R runtimes and packages).
- Build: commands, profiles, artifacts produced (JAR, WAR, static bundle, Docker image), where they land, and their dependencies on the other repos.
- Configuration: every config file and env var, what it controls, defaults, where it is read in code.
- Tests: frameworks, how to run, coverage of critical paths.
- Functional capabilities as seen in code (features catalog).
- Additional topics discovered: anything significant not named in this prompt (for example agents, guardrails, MCP, RPA, rooms, desktop/Chrome/VS Code clients, CLI, audit and usage tooling). Record it, and it gets its own section or document.
- Infrastructure facts come only from code, scripts, workflows and repo docs. Never assume a cloud service. If the repos don't define something, say so explicitly.

### Phase 2: Cross-repo integration
- How the engine JAR is consumed by the server WAR (Maven coordinates, versions, `settings.xml` repositories).
- How the client bundle is built and served (packaged into the WAR, separate container, or reverse proxy), and how it calls the backend (`ENDPOINT`, `MODULE`, proxying, auth cookies, WebSockets).
- How Python/R, Redis/ZooKeeper, object storage, databases and model providers attach at runtime.
- How `bastion-support` scripts and docs drive local runs and dev/AWS deployment.
- End-to-end build-to-deploy chain from commit to running environment.

### Phase 2b: Docker containerization
Capture in `Refdoc/_working/analysis-containers.md`:
- Every Dockerfile (`bastion-engine/docker/*`, `bastion-server/local-docker-testing/Dockerfile*`, any in `bastion-client`), every compose file (`bastion-engine/docker-compose-examples/*`, `bastion-server/local-docker-testing/local-docker-compose*`) and every image build script or workflow (`createLocalDockerScript.sh`, `createLocalFipsDockerScript.sh`, `all-docker-builds.yml`, `tomcat-builder.yml`, `python-builder.yml`, etc.).
- The image hierarchy: base image → OS/runtime layers (JDK, Tomcat, Python, R, CUDA, FIPS) → engine layer → server WAR → client static assets. Which image is final, which are builder or base images, and which tags and registries are used.
- Each image's contents and layout: install paths, the SEMOSS home directory, `RDF_Map.prop` location, WAR deployment path, exposed ports, entrypoint/CMD, healthcheck, user (root or non-root), volumes, and required or optional env vars.
- Compose topology: services (app, database, Redis/ZooKeeper, object storage such as MinIO, proxy), networks, volumes, port mappings, startup order and the data that persists.
- How the client is put into a container (baked into the WAR image, its own Nginx image, or served by a proxy).
- Image size, build time, and security points (FIPS mode, base image patching, Snyk scanning, secrets kept out of image layers).

### Phase 3: Data model
- Identify every database the platform creates or uses (for example `LocalMasterDatabase`, security DB, `AuditLogs`, `Collaboration`, `ModelInferenceLogsDatabase`, scheduler/Quartz) from `db/*.smss`, DDL, migration or init code.
- Extract tables, key columns, primary/foreign keys and relationships into `erDiagram`s, one diagram per database, with a table dictionary explaining each table's purpose and which code writes and reads it.

### Phase 4: Write the documents (sequence below)
### Phase 5: Verify
- Cross-check every command and path against the repos; run safe version/help commands to confirm.
- Validate Mermaid syntax; make sure every relative link resolves.
- Run a final review pass for contradictions between documents, missing citations and leaked secrets.

## Deliverables in reading order (`C:\Bastion\Refdoc`)

| # | File | Must contain |
| - | ---- | ------------ |
| 00 | `README.md` | Purpose of the knowledge base, reading order, audience paths (new developer, DevOps, architect), one-paragraph system summary, doc status and date. |
| 01 | `01-system-overview.md` | What Bastion is, relation to SEMOSS, product goals (from `PRODUCT_VISION.md`), the four repos and their roles, glossary (Pixel, reactor, engine, project, insight, frame, `.smss`, guardrail, etc.). |
| 02 | `02-technology-stack.md` | Per-repo and cross-cutting stack tables: language, framework, library, version, purpose, source file. Runtime prerequisites. |
| 03 | `03-repository-map.md` | Annotated tree for each repo (depth 2-3), key directories and files, where to find what ("I want to change X, look in Y"). |
| 04 | `04-architecture.md` | Context diagram (users, clients, external systems), container diagram (client, Tomcat/WAR, engine runtime, Python/R, databases, storage, cache/cluster, model providers), component view of server and engine, request lifecycle, threading/session model, extension points (new reactor, new engine, new UI package). |
| 05 | `05-functional-capabilities.md` | Feature catalog grouped by domain (AI/models, data and engines, vector/RAG, apps and insights, agents/automation, collaboration, admin/security, audit/usage), with where each is implemented in client, server and engine. |
| 06 | `06-integration-between-repos.md` | Build-time and runtime dependency diagram across the four repos, versioning and compatibility, contracts (REST, Pixel, WebSocket), how a change flows across repos. |
| 07 | `07-sequence-diagrams.md` | At least: login/authentication and session; Pixel execution request; LLM/model call including guardrails and usage logging; data source/engine creation; file upload to storage; vector ingest and RAG query; WebSocket/streaming response; scheduled job; app/insight load. Each with explanation and code references. |
| 08 | `08-data-model.md` | Database inventory, `erDiagram` per database, table dictionary, data ownership, retention, how schemas are created and migrated. |
| 09 | `09-security-access-control.md` | Auth providers and config, sessions/CSRF/CORS, permission model for engines/projects/insights, admin roles, FIPS, edge hardening, secrets handling, audit logging. |
| 10 | `10-configuration-reference.md` | Every config file and env var by repo: key, meaning, default, required/optional, read at `file:line`. Local vs dev vs AWS values (as variable names, no secrets). |
| 11 | `11-build-and-packaging.md` | Step-by-step builds for engine, server, client; artifacts and their contents; Docker image variants and how they are built; FIPS builds; dependency/repository setup (`settings.xml`, `.npmrc`). |
| 12 | `12-docker-containerization.md` | **Containerization in depth.** An image hierarchy diagram (base → runtime → engine → server → client) and a table of every Dockerfile: purpose, base image, final or intermediate, ports, entrypoint, env vars, volumes, size. A guided reading of the main production Dockerfile. How to build each image locally (commands for PowerShell and Git Bash, build args, tags), including FIPS and CUDA variants. The compose topology as a diagram (services, networks, volumes, ports) with a per-service explanation. Container configuration: env vars and mounted config versus files baked into the image, and how secrets are injected. Data persistence and volumes. Health checks, logs (`docker logs`, log paths in the container), and shelling in to debug. Image tagging, versioning and registries. Hardening: non-root user, minimal base, scanning, FIPS. |
| 13 | `13-local-development.md` | Prerequisites with versions for Windows (JDK, Maven, Node, pnpm, Docker Desktop with WSL2); clone/layout; build order. **Path A: everything in Docker locally.** Build or pull the images, `docker compose up`, first login, seed data and guardrails, stop/reset/clean volumes, and rebuild after a code change in engine, server or client. **Path B: hybrid.** Backend in Docker and the client on the Vite dev server (`ENDPOINT`/`MODULE` in `.env.local`). **Path C: from source/IDE.** Tomcat plus WAR, with the engine JAR installed locally. Debugging (remote JVM debug port in a container, logs). Common errors and fixes (ports, memory limits, WSL file permissions, line endings). Verified against `LOCAL_DEVELOPMENT.md`, `bastion-local.sh`, client `docs/deployment/local-container.md` and server `local-docker-testing/*`. |
| 14 | `14-ci-cd.md` | Every pipeline (GitHub Actions and GitLab CI): triggers, jobs, artifacts, the Docker images built and pushed, registries (GHCR, GitLab registry, Amazon ECR), image tags, required secrets (names only), branch and release strategy. A pipeline flow diagram from commit to image in the registry to deployed container. |
| 15 | `15-deployment-dev-and-aws.md` | Deployment diagrams for the dev server and AWS (VPC, subnets, security groups, ALB with TLS through ACM, compute, RDS or other databases, S3 for object storage, ElastiCache Redis or ZooKeeper, Secrets Manager or Parameter Store, CloudWatch logs and metrics). **Container deployment to AWS, step by step.** Create the ECR repositories and push images (`aws ecr get-login-password`, `docker tag`, `docker push`). Run the containers on the compute option the repos actually use or document: ECS on Fargate or EC2 (task definition, service, target group, health check path, autoscaling), EKS (manifests or Helm if present), or Docker Compose on EC2. Then wire env vars and secrets, mount persistent storage (EFS or EBS for SEMOSS home, S3 for files), cluster several nodes (Redis or ZooKeeper sync), set up DNS and TLS, deploy a new image version, roll back, and size the environment. Clearly separate what the repos implement (scripts, IaC, workflows) from what is only documented or recommended, and recommend a target if no AWS container setup exists. Based on `AWS_DEPLOYMENT.md`, `DEPLOYING_BASTION_DEV.md`, `EDGE_HARDENING.md`, `deploy-bastion-dev.sh`, client `docs/deployment/*`, engine `docs/cloud_and_cluster/*` and `docs/deployment/docker_configuration.md`. |
| 16 | `16-operations-maintenance.md` | Health endpoints, logs and locations (host and container), monitoring, backup/restore (databases, volumes, S3), upgrades of Java/Tomcat/Node/dependencies and base images, image rebuild and patch cadence, syncing with upstream SEMOSS (fork strategy), release process, routine maintenance checklist, troubleshooting playbook (including container restart loops, OOM kills and failing health checks). |
| 17 | `17-gaps-risks-open-questions.md` | Doc-vs-code discrepancies, unverified items, technical debt, security risks, single points of failure, and recommended next steps, each with evidence. |

## Quality checklist (must pass before finishing)
- [ ] All 18 files exist, follow the order above, and link to each other where relevant.
- [ ] The Docker build, local compose and AWS container deployment steps are complete enough to follow end to end, and every step is marked as verified here, taken from repo scripts, or recommended.
- [ ] Every document opens with a 2-3 line summary and "Sources" list.
- [ ] Every diagram renders and has an explanation.
- [ ] Every command was checked against the repo; anything not runnable here is marked `Unverified`.
- [ ] No secrets, credentials or private endpoints appear.
- [ ] Bastion-specific vs upstream SEMOSS is stated for each major area.
- [ ] `17-gaps-risks-open-questions.md` captures every uncertainty raised elsewhere.
