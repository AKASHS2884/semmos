# 17 — Gaps, Risks and Open Questions

This document collects every discrepancy, risk, unverified item and recommendation raised in the other documents, with evidence. Severity is a judgement for prioritisation: **High** (security exposure or likely data loss/outage), **Medium** (reliability, maintainability or misleading docs with real impact), **Low** (hygiene).

Sources: `_working/analysis-*.md` gap sections and the documents 01-16.

## 1. Delivery, CI/CD and deployment

| # | Sev | Finding | Evidence | Recommendation |
| --- | --- | --- | --- | --- |
| D1 | High | No CI on engine or server; client CI runs only manually/scheduled, so no merge request is gated, despite "pipelines must succeed" | no `.gitlab-ci.yml` in engine/server; `bastion-client/.gitlab-ci.yml:18-22`; `BRANCH_STRATEGY.md:60` | Add MR pipelines (build + tests) for all repos ([14](14-ci-cd.md) §7) |
| D2 | High | The deployed artifact cannot be reproduced from git: host-only Dockerfile, compose, Caddyfile, `.env`, `lib/`, `playground-dist`, `desktop-dist` | `EDGE_HARDENING.md:142-145`, `AWS_DEPLOYMENT.md:166-175` | Move deployment files into a repo; build images in CI |
| D3 | High | Single EC2 host, no backups, no monitoring, no IaC | `AWS_DEPLOYMENT.md:106-119` | AWS Backup/DLM snapshots, monitoring, IaC ([15](15-deployment-dev-and-aws.md) §5-6) |
| D4 | Medium | No Bastion image/WAR/JAR is published; upstream images contain upstream code only | `Dockerfile.ubuntu22.04:46-79` | Build a Bastion image ([15](15-deployment-dev-and-aws.md) §5.2) |
| D5 | Medium | Overlay deployment cannot ship deletions, dependency changes, resources or Python packages, and constrains code changes (signatures, anonymous classes) | `DEPLOYING_BASTION_DEV.md:192`, `check-overlay-api.sh` | Replace with full images |
| D6 | Medium | Deploy-script defaults (folders `Semoss`/`Monolith`/`bastion-client-shell`, remotes `gitlab`/`origin`) do not match the `C:\Bastion` clones; with defaults `UPSTREAM_REF` resolves to Bastion `dev` and the overlay is empty | `deploy-bastion-dev.sh:17-28,62,76` | Use the overrides in [15](15-deployment-dev-and-aws.md) §3.2; update defaults |
| D7 | Medium | Engine/server `dev` cannot deploy on the 6.0.0 base (583 compile errors) without `BASE_IMAGE` | `DEPLOYING_BASTION_DEV.md:177-186` | Move base image to a matching 6.1.0 snapshot |
| D8 | Medium | Client deployment drift: 41 commits on `main` undeployed; last deploy was a manual hotfix | `DEPLOYING_BASTION_DEV.md:198-212` | Deploy from CI-built artifacts |
| D9 | Low | Client CI tarball and WAR are not consumed by anything; `publish:war` comment claims a registry publish that does not happen; WAR omits enterprise-usage | `.gitlab-ci.yml:205,233-252`, `bastion-client/pom.xml:108-113` | Fix comment; decide on one artifact |
| D10 | Low | Inherited GitHub workflows: Maven creds in `vars`, `NEUXS_PASSWORD` typo, CUDA double-dash tag, `all-docker-builds` omits al2023/ubi8/cuda; server workflow dispatches upstream `SEMOSS/Semoss` | `analysis-support-cicd-deploy.md` §2.2-2.3 | Delete or archive if unused |
| D11 | Low | Branch, release and fork-point strategy documented but not followed; no tags; alpha-1 date passed | `BRANCH_STRATEGY.md:73-82`, `RELEASE_STRATEGY.md:56` | Tag a baseline; align docs to practice |

## 2. Security

| # | Sev | Finding | Evidence | Recommendation |
| --- | --- | --- | --- | --- |
| S1 | High | CSRF filter commented out in the bastion-dev base image; cookies without `SameSite`; two MS Graph calls lack CSRF tokens (2026-11-16 review) | `DEPLOYING_BASTION_DEV.md:237,279` | Ship a Bastion `web.xml` with CSRF enabled and hardened cookies |
| S2 | High | Committed credentials: `PM_SEMOSS_EXECUTE_SQL_ENCRYPTION_PASSWORD` (`RDF_Map.prop:314`), H2 credentials in `db/*.smss` and `project/*.smss`, tracked `rpa/rpa.password` | `analysis-engine.md` §10 | Rotate per environment; inject via env/secret store |
| S3 | High | Source tree served: the upstream `SemossWeb` webapp contains the client repo (sources, lockfile, docs); only the host Caddy deny-list protects it; Tomcat 8080 inside Docker still serves it | `EDGE_HARDENING.md:17-37,127-147` | Ship only `dist` (allow-list WAR or image §5.2) |
| S4 | Medium | Repo `web.xml` session cookie `http-only=false`, `secure=false` (production uses the image's file — values unverified) | `bastion-server/WebContent/WEB-INF/web.xml:700-704` | Verify deployed values; fix |
| S5 | Medium | `runPixel` does not check that an existing `insightId` belongs to the caller (insight ids are random UUIDs; upstream behaviour) | `NameServer.java:314-330` | Add ownership check (report upstream) |
| S6 | Medium | `CodeAssistantFilter` trusts client-supplied `X-Forwarded-For` / `X-Real-IP` for "localhost" (mitigated by key check) | `CodeAssistantFilter.java:147-165` | Use `remoteAddr` only, or trusted proxy list |
| S7 | Medium | H2 embedded servers open TCP ports with `-tcpAllowOthers` | `H2EmbeddedServerEngine.java:82-85` | Ensure not reachable outside the container |
| S8 | Medium | AWS operator IAM user with long-term keys, no MFA; unencrypted root EBS; no instance profile | `AWS_DEPLOYMENT.md:133-135,207` | Roles + MFA; encrypt volumes |
| S9 | Medium | Connector secrets and OAuth tokens (`CLIENTSECRET`, `ACCESS_TOKEN`, `REFRESH_TOKEN`, ...) stored without encryption found; prompts/responses stored in `AUDIT_LOGS`, `MESSAGE`, `ROOM` | `analysis-data-model.md` §9 | Verify; encrypt at rest (RDS/EBS encryption at minimum) |
| S10 | Medium | Desktop app relays chat turns to the user's local Claude Code / Codex (consent per session); signed with a personal Apple Developer ID | `packages/desktop/src/main.js:173-258`, desktop README | Organisational signing; threat-model the relay |
| S11 | Medium | 118 client files build Pixel strings outside `src/api/`; `no-unescaped-pixel-arg` rule baselined | `packages/client/ARCHITECTURE.md` | Burn down the baseline |
| S12 | Low | `RDF_Map.prop`/`social.properties` tracked but in `.gitignore`; relies on `set-assume-unchanged.ps1` | `analysis-engine.md` §10 | Template files + untracked local copies |
| S13 | Low | Source docs and scripts contain account id, resource ids, IPs, RDS endpoint, a personal name/IP example | `AWS_DEPLOYMENT.md:119-133`, `deploy-bastion-dev.sh:26`, `semoss-access.py:9-10`, `analytics-demo.sql:3-4` | Move to a private ops vault |
| S14 | Low | Portal tokens and live agent events in memory per node | `PortalGrants.java:90-91` | Sticky sessions; document |

## 3. Data

| # | Sev | Finding | Evidence | Recommendation |
| --- | --- | --- | --- | --- |
| DA1 | High | On a single node, engines/projects whose `.smss` is missing at boot have their security rows and permissions deleted; mounting an empty `db/` against a populated security DB destroys permissions | `SMSSWebWatcher.java:338-355`, `SecurityEngineUtils.java:1142-1148` | Back up/restore `db/` with the security DB; consider a guard |
| DA2 | Medium | No migration framework or schema version table; upgrades one-way | `AbstractOwlCreator.java`, `analysis-data-model.md` §2 | Snapshot before upgrades |
| DA3 | Medium | No retention for `SERVER_LOGS`, `AUDIT_LOGS`, `MESSAGE`, `ROOM`, analytics; `RETAIN_UNTIL` never enforced | `analysis-data-model.md` §7.2 | Define retention; purge jobs |
| DA4 | Medium | Notification and Collaboration have no env-var path to Postgres (stay H2 on a volume) | `DEPLOYING_BASTION_DEV.md:103,191` | Edit smss or extend start scripts |
| DA5 | Medium | `user/` and `room/` are not mounted in the Postgres compose example | `docker-compose-examples/semoss-with-postgres.yml:107-114` | Add volumes |
| DA6 | Medium | Clustered scheduler off unless `SEMOSS_SCHEDULER_IS_CLUSTER=true`; multiple nodes could fire jobs twice | `ClusterUtil.java:105-110` | Set it in clusters |
| DA7 | Low | Schema bugs: INSIGHTFRAMES indexes created on INSIGHTMETA; unreachable ROOM_ID/MODEL_ID backfill; stale WORKSPACEENGINE relation; legacy TOKEN table never dropped | `AbstractSecurityUtils.java:2010-2014`, `ModelInferenceLogsUtils.java:140-176`, `SecurityOwlCreator.java:571` | Report upstream |
| DA8 | Low | `USER_TRACKING_ENABLED=false` disables the hash-chained admin audit trail | `RDF_Map.prop:208` | Decide for compliance |
| DA9 | Low | Legacy `db/Default/`, `db/SMSS/form_builder_engine*` unused | `analysis-data-model.md` §1.2 | Remove |

## 4. Build and local development

| # | Sev | Finding | Evidence | Recommendation |
| --- | --- | --- | --- | --- |
| B1 | Medium | Scripts and pom assume `../Semoss` / `../Monolith` (silent no-op `Log4j2Plugins.dat` copy with `failonerror=false`) | `bastion-server/pom.xml:208-220`, `createLocalDockerScript.sh:10-16`, `scripts/generate-api` | Parameterise; junction workaround in [13](13-local-development.md) |
| B2 | Medium | CRLF line endings (`core.autocrlf=true`) break `.sh` scripts and the MinIO `init-bucket.sh`; no `.gitattributes` | `analysis-containers.md` §7.4 | Add `.gitattributes` with `*.sh text eol=lf` |
| B3 | Medium | `local-monolith` does not include engine `py/meta/project/db`, `RDF_Map.prop`, server `web.xml` or Bastion Python deps; `python-builder` installs upstream `dev`'s pyproject | `local-docker-testing/Dockerfile`, `Dockerfile.python:75-80` | Bastion image §5.2 |
| B4 | Medium | Build depends on upstream Nexus `maven.semoss.org` (e.g. `semoss-jdbc`, JanusGraph snapshot) | `bastion-engine/pom.xml:690-712,887,2470` | Mirror critical artifacts |
| B5 | Low | Java 21 compile target vs JDK 25 runtime images | `pom.xml:262`, `Dockerfile.tomcat:13` | Decide and document |
| B6 | Low | Builds modify the working tree (license headers, `Log4j2Plugins.dat`, git `core.hooksPath`); cp1252 source encoding | `bastion-engine/pom.xml:315-487` | Document (done in [11](11-build-and-packaging.md)) |
| B7 | Low | Pixel parser regeneration from `postfix2.grammar` undocumented; `postfix.grammar` orphan | `analysis-engine.md` §4.1 | Document or remove |
| B8 | Low | Client: tracked `.env` points dev at the shared bastion-dev server; Turbo build cache off; turbo tasks `lint`/`format`/`check-types` match no scripts; `.nvmrc` 24.4 vs docs 24.18.0 | `analysis-client.md` §11 | Default to localhost; tidy config |
| B9 | Low | Windows server test failures (~11, path separators/symlinks) | `analysis-server.md` §12.1 | Fix tests or run in WSL |
| B10 | Low | No Docker healthcheck on SEMOSS services; `semoss2` waits only for `semoss1` start; `user: "1001:1001"` vs `1001:0` ownership | compose files | Add healthcheck on `/Monolith/health/ready` |

## 5. Documentation discrepancies (repo docs vs code)

| # | Doc | Says | Code reality |
| --- | --- | --- | --- |
| DOC1 | `bastion-server/README.md`, `docs/endpoints.md` | Six REST apps incl. TrustedToken `/token` | Five; TrustedToken removed (`8d5d6422`) |
| DOC2 | `bastion-server/README.md:186` | No test source tree | 127 test classes |
| DOC3 | `bastion-server/docs/endpoints.md:227` | `/api/engine/i-{insightID}/*` | Only `e-{engine}` exists |
| DOC4 | Engine/server READMEs | Build with `cd Semoss` / `cd ../Monolith`, link to SEMOSS GitHub | Bastion folders and GitLab repos |
| DOC5 | `bastion-client/docs/deployment/bastion-dev.md` | Compile inside running container; backups not pruned; only `py/`,`meta/`; Tomcat 11.0.24 paths; compose service `db` | Throwaway container; 3 backups kept; `project/` too; 11.0.27; runbook uses `postgres` |
| DOC6 | `bastion-client/docs/deployment/local-container.md` | `/opt/apache-tomcat-11.0.24` | 11.0.27 (`$TOMCAT_HOME`) |
| DOC7 | `DEPLOYING_BASTION_DEV.md:106` | Three `DEPLOYED.log` lines | Two |
| DOC8 | `EDGE_HARDENING.md:133-135` | Four dist trees in the WAR | Two allow-listed |
| DOC9 | Engine docs `docker_configuration.md:13`, `docker_deployment.md:62` | Monolith stacks create their own network | External `semoss-net` |
| DOC10 | FIPS compose README `:80-87` | Check providers in `java.security` | Providers are in `java.security.fips` |
| DOC11 | `FIPS.README.md:302-303` | FIPS and non-FIPS stacks run side by side | Fixed container names prevent it |
| DOC12 | Engine README `:79` | Container `db` | Container `postgres` (service `db`) |
| DOC13 | `github_actions_workflows.md:11` | `all-docker-builds` builds all images | Omits al2023, ubi8, cuda |
| DOC14 | `BASTION_CHANGES_VS_V6.md` (2026-11-11) | Delta list | Missing 2026-11-12/13 roles/capabilities schema changes and post-11-17 merges |
| DOC15 | `concepts/pixel_language.md`, `reactor_framework.md` | Vague about ReactorFactory; no `ReactorDefinition` | ClassGraph scan; `getReactorDefinition()` |
| DOC16 | `GUARDRAIL_SEEDING` `sample_guardrail.py:3` | `dev-scripts/seed-guardrails.md` | Does not exist |
| DOC17 | (resolved) system project count | 42 vs 78 `platform__*` entries | Verified: 42 `platform__*.smss` project definitions and 36 project folders (78 entries in total) in `bastion-engine/project/`; 6 smss have no folder in the repo |

## 6. Product gaps

| # | Finding | Evidence |
| --- | --- | --- |
| P1 | No first-admin setup screen in the client, although the server supports `createInitialAdmin` / `setupRequired` | `bastion-client/docs/reference/client-gaps.md` |
| P2 | Office saves limited by Tomcat `maxPostSize`; `SEMOSS_MAX_POST_SIZE` ignored by default `start.sh` | `bastion-client/docs/deployment/bastion-dev.md:36-44` |
| P3 | Main client polls for streaming/agent progress; WebSocket helper unused | `analysis-client.md` §4.4 |
| P4 | UBI/AL2023/CUDA images lack Playwright deps (browser automation, PDF export) | `analysis-containers.md` §3.3 |
| P5 | CODEOWNERS placeholder (`@USER-GUIDE-OWNER`) and upstream owners (`@SEMOSS/backend-reviewer`) | `.gitlab/CODEOWNERS`, engine/server CODEOWNERS |

## 7. Open questions (Unverified)

1. What exactly do the external `SEMOSS/semoss-artifacts` scripts do (`runCS.sh`, `runConfiguration.sh`, `update_latest_dev.sh`, `config.sh`, `server.xml`, `context-*.xml`)? They define env→config mapping, JVM heap, ports and the webapp layout. Confirm by cloning the repo or inspecting a running container.
2. What are the deployed `web.xml` values (RDF-MAP, cookie flags, CSRF filter) in the base images?
3. What do the bastion-dev host files contain (`~/build/docker-compose.yml`, `Dockerfile`, `Caddyfile`, `.env` keys)? Are `user/` and `room/` volumes present?
4. Is `PORTAL_ORIGIN` set on bastion-dev? (Docs say the `apps.` subdomain is used.)
5. GitLab project settings: protected branches, merge checks, any project-level CI?
6. Does the GitLab generic package registry hold client tarballs; is anything meant to consume them?
7. Which Maven artifacts resolve only from `maven.semoss.org`?
8. Does the 6.0.0 image still ship the full client source tree in `SemossWeb`?
9. Who owns the `bastion-demo` server named in `Bug.md`?
10. Image sizes and build times (Docker was not running during analysis).
11. Does the Ubuntu-built Python venv work in UBI/AL2023 images; does `python-builder:3.14-gpu` exist?
12. Is the Java 21 target with JDK 25 runtime intentional?
13. Are connector secrets encrypted before storage?
14. Does `semosshome.xml` (deploy-profile home archive) omitting Notification/Collaboration break startup when those are enabled?
15. Exact Pixel names and parameters for engine creation and vector ingestion per type (see `bastion-client/docs/reference/create-*-parameters.md`).

## 8. Suggested priority order

1. S1, S2, S3, S8 — security exposure on the shared server.
2. D2, D3, DA1 — make the deployment reproducible and backed up; protect against permission loss.
3. D1, D4 — CI on every repo and a real Bastion image.
4. Then the AWS target architecture ([15](15-deployment-dev-and-aws.md) §5) and the remaining Medium items.
