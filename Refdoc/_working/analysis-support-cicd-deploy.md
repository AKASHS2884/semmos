# Analysis: bastion-support, CI/CD, integration chain, deployment, release and fork strategy

Evidence is cited as `repo/path:line`. Secrets, the AWS account id, VPC/SG/instance/volume/snapshot ids, IPs and the RDS endpoint appearing in source docs are not copied; refer to file and variable name.

## 0. Headline facts

1. All four repos are on GitLab SmoothGlue (`code.build.smoothglue.io/thoriva/bastion/*`); local clones have only `origin` = GitLab, no GitHub upstream remote (`bastion-support/docs/DEVELOPER_ONBOARDING.md:18-20`). Engine/server default branch `dev`; client/support `main`. No repo has any tag.
2. The only Bastion pipeline is `bastion-client/.gitlab-ci.yml`, manual or scheduled only (`:18-22`). It verifies, builds a tarball, publishes to the GitLab generic package registry; deploys nothing.
3. `bastion-engine` and `bastion-server` have no `.gitlab-ci.yml`; their `.github/workflows/*` are inherited upstream (AWS CodeBuild runners, push to Quay/Maven Central, dispatch `SEMOSS/Semoss`) and do not run on GitLab. `Unverified:` GitLab project CI settings.
4. No Bastion image/WAR/JAR is produced for deployment. bastion-dev runs the upstream image `quay.io/semoss/semoss:6.0.0-ubuntu22` with Bastion's changed Java (compiled on the host), engine `py/`, `meta/`, `project/` files and the client `dist/` layered on into a local `semoss:validate` tag, via `deploy-bastion-dev.sh` over SSH from an operator laptop (`DEPLOYING_BASTION_DEV.md:27-31`). "There is no CI/CD" (`DEPLOYING_BASTION_DEV.md:194`).
5. AWS is hand-built (tag `ManagedBy=manual-claude`, no Terraform; `AWS_DEPLOYMENT.md:119`): EC2, EIP, SG, RDS Postgres, Secrets Manager. No Terraform/CloudFormation/CDK/Helm/K8s/ECS/EKS/ECR push/ALB/CloudFront/Route 53/CloudWatch. In code the engine uses AWS SDK for S3 storage, S3 Vectors, Bedrock, Textract, Transcribe, Secrets Manager, Athena.
6. Documented branch strategy (`main`/`upstream`/`fork-point`) and coordinated release strategy are not in use; no release cut (`RELEASE_STRATEGY.md:56`).
7. Since the 2026-11-17 upstream `dev` merges, engine/server `dev` fail to compile against the 6.0.0 base; deployments need a matching `BASE_IMAGE` or pinned refs.

## 1. bastion-support

### 1.1 Identity

`origin` = GitLab `thoriva/bastion/bastion-support`, single branch `main`; 102 commits 2026-09-15 → 2026-11-18 (HEAD `1d6ce17`). Recent: stale-checkout guard and base-image tagging (`b6bdef2`), `BASE_IMAGE` support (`17e13da`), `SEMOSS_AWS_PROFILE` (`e458d87`), issue-tracking setup (`5be1195`). Bastion-only, no upstream (`docs/fork/FORK_STRATEGY.md:28`). Agent rules: succinct docs, no hard wrapping, Conventional Commits (`AGENTS.md:3-5`).

### 1.2 Document catalogue (frontmatter defined in `docs/reference/DOCUMENT_METADATA.md:19-42`)

| Doc | Status/precision | Key content | Notes |
| --- | --- | --- | --- |
| `docs/README.md` | medium | Required reading order for staff and engineering; spec-driven doc deprecated (`:10-43`) | |
| `DEVELOPER_ONBOARDING.md` | pre-draft/low | GitLab PAT scopes `write_repository`, `api`; Node `>=24.4.0 <25` via fnm, pnpm 10.13.1, AWS CLI profile `aws-code-deploy`, SSH key `~/.ssh/semoss-validate.pem`; two servers on 6.0.0 (`:16-61`) | |
| `PRODUCT_VISION.md` | pre-draft | Promise (`:37`); pillars governance, harness, build/deploy/runtime (`:51-73`); non-goal: no vertical features (`:89`) | Mostly placeholders |
| `product/alpha-1-roadmap.md` | proposed/high | `0.1.0-alpha.0.1`..`alpha.1` plan (`:42-64`); 2026-11-12 status: never tagged, Activity Bar changed, Store folded into catalogs, macOS Bastion Desktop shipped (`:66-74`) | |
| `fork/FORK_STRATEGY.md` | proposed/high | Client hard fork; server and engine tracking forks (`:20-24`); intake priorities (`:45-50`); upstream bases as of 2026-11-18 (`:52-62`); folded upstream packages terminal and playground (`:68-77`) | |
| `fork/BRANCH_STRATEGY.md` | draft/medium | Target model (`:16-71`) vs current practice (`:73-82`); TODOs (`:84-109`) | |
| `reference/RELEASE_STRATEGY.md` | proposed/high | Coordinated SemVer, pre-alpha → final, `v`-prefixed tags (`:11-52`); nothing released (`:56`) | |
| `reference/AWS_DEPLOYMENT.md` | draft/high | Environments, versions, access, operator reference | Contains ids/IPs; do not copy |
| `reference/DEPLOYING_BASTION_DEV.md` | draft/high | Runbook, troubleshooting, base-image move, deployment record 2026-09-25 → 2026-11-18 | |
| `reference/LOCAL_DEVELOPMENT.md` | draft/high | Client-only Vite on `:5173` proxying `/Monolith` to bastion-dev (`:13-21`) | |
| `reference/EDGE_HARDENING.md` | draft/high | Caddy deny-list (`:44-63`); why allow-list failed (`:78-96`); gaps (`:140-147`) | |
| `reference/SEMOSS_ACCESS_CONTROL.md` | accepted | Permission levels, groups, `GLOBAL`/`DISCOVERABLE`, Bastion deltas (`:21-70`) | For doc 09 |
| `reference/SEMOSS_PLATFORM_OVERVIEW.md` | proposed | Upstream repos, client apps, project/engine types, reactors (`:13-114`) | Glossary source |
| `reference/BASTION_CHANGES_VS_V6.md` | draft/high | Server/engine delta vs `v6.0.0` at 2026-11-11 (`:13-24`); behaviour changes (`:28-39`); new reactors and settings (`:221-239`) | Predates 11-17 merges (`:11`) |
| `reference/GUARDRAIL_SEEDING.md` + `sample_guardrail.py` | draft/high | `CreateGuardrailEngine` Pixel for 8 guardrail types; prerequisites; pitfalls (`:15-117`) | Docstring cites non-existent `dev-scripts/seed-guardrails.md` |
| `reference/design-system/*` | proposed | Tokens, typography, motion, WCAG 2.2 AA; ~69 MB PDF committed | |
| `reference/TERMINOLOGY.md` | accepted | Names, roles, hard fork, tracking fork, fork point (`:13-46`) | |
| `reference/SPEC_DRIVEN_DEVELOPMENT.md` | superseded | OpenSpec pilot, discontinued | |
| `guides/vibe-coding-with-bastion.html` | — | Web and Desktop app building, desktop subscriptions, hosting | |
| `.gitlab/issue_templates/Bug.md`, `Feature.md` | — | Labels `type::bug`/`type::feature` + `needs-triage`; components server/engine/client/infra | `Bug.md:13` names an undocumented `bastion-demo` server |

### 1.3 Support scripts

All Bash/Python, macOS-first (`lsof`, `shasum`, `fnm`, `COPYFILE_DISABLE`); on Windows need Git Bash or WSL. None executed.

**`deploy-bastion-dev.sh`** (246 lines). Env vars (`:17-28`): `WORKSPACE` (parent of bastion-support), `ENGINE` (`$WORKSPACE/Semoss`), `SERVER` (`$WORKSPACE/Monolith`), `CLIENT` (`$WORKSPACE/bastion-client-shell`), `ENGINE_REF`/`SERVER_REF` (`gitlab/dev`), `CLIENT_REF` (`gitlab/main`), `UPSTREAM_REF` (`origin/dev`), `BASE_IMAGE` (empty = keep Dockerfile `FROM`), `HOST_SSH` (literal user@EIP), `KEY`, `URL`, `NODE_BIN`.

1. Preflight (`:36-53`): refuses a bastion-support checkout behind `origin/main`; `fetch --all` in the three repos; client must be at `CLIENT_REF` with no tracked changes; BatchMode SSH check.
2. Collect Java (`:55-70`): diff `merge-base(UPSTREAM_REF, REF)..REF` over `src`; abort on deletions; `git archive` added/modified/renamed `*.java`.
3. Collect engine files (`:72-91`): diff `py meta project` (excluding `py/testing`, `--no-renames`); abort on deletions; record SHA-256 of the upstream version of every modified file.
4. Build client (`:93-109`): fnm Node 24, `pnpm install --frozen-lockfile`, `turbo run build --force --filter=@semoss/client`; refuse stale `dist/` or `<title>` not Bastion.
5. Upload (`:111-118`): `scp` tarballs, hash file, `check-overlay-api.sh`, `Notification.smss` (from `ENGINE_REF`) to `/tmp`.
6. Remote phase in `~/build` (`:121-227`): `javac` in a throwaway `BASE` container against `WEB-INF/classes`, `lib/*`, `~/build/lib` (`:131-135`); overlay API check (`:141-148`); upstream hash check `sha256sum -c` in `/opt/semosshome` (`:153-162`); seed `Notification.smss` into db volume if missing; back up Dockerfile, rewrite `FROM` and Tomcat paths to `${TOMCAT_HOME}`, append `NOTIFICATION_DATABASE_ENABLED true` to `RDF_Map.prop` and the `engine-overlay` `COPY` line once (`:168-181`); back up `classes`, `dist`, `src`, `engine-overlay` as `*.bak-<TS>` (`:183-187`); swap in new dirs; back up `project/` and write into the running container's project volume (`:189-203`); `docker build -t semoss:validate` then `docker compose up -d` (`:207`); append two `DEPLOYED.log` lines (`:208-214`); keep three backups, tag base image, prune images and builder cache (`:216-226`).
7. Verify (`:229-240`): poll `/Monolith/api/config` for `setupRequired` (60 × 5 s); compare live bundle name with built; warn if `notificationEnabled` not true.
8. Print rollback (`:242-246`). No AWS calls.

**`check-overlay-api.sh`**: `javap` each overlaid class, image copy vs Bastion's, generics stripped (`:20-44`); for each member the image has and Bastion's lacks, byte-grep remaining `prerna/*` classes and `WEB-INF/classes` for callers (`:47-70`). Exists because of the 2026-09-25 `NoSuchMethodError` outage and SDK relocation to `shaded.software.amazon` (`:8-18`).

**`bastion-local.sh`**: `start|restart|stop|status` (`:81-93`); env `CLIENT`, `NODE_VERSION=24.18.0`, `LOGS=$TMPDIR/bastion-local` (`:11-15`); runs Vite on `:5173` `--mode development --strictPort` via `nohup` (`:19`, `:48-64`); `status` probes `/Monolith/api/config` through the proxy (`:66-76`); requires `node_modules` and `packages/client` (`:78-79`).

**`bastion-dev-ssh-access.sh`**: literal SG id (`:14`), `SEMOSS_AWS_PROFILE` (default `aws-code-deploy`), `BASTION_SSH_NAME` (default `whoami`) (`:14-18`); gets public IP from `checkip.amazonaws.com`, calls `semoss-access.py add` with `SEMOSS_GROUP=<sg>` `SEMOSS_PORT=22`, tests SSH (`:20-32`).

**`semoss-access.py`** (stdlib only): manages named ingress rules on one SG/port with description `semoss-access: <names>` (`:25-35`); env `SEMOSS_GROUP` (default `semoss-original-sg`), `SEMOSS_PORT` (443), `SEMOSS_AWS_PROFILE`; region fixed `us-east-1`; commands `list|add|remove|selftest`; IPv4 only, `/24` or narrower, rejects LAN ranges (`:37-48`); grants before revoking (`:67-87`); calls `aws ec2 describe-security-groups`, `authorize-security-group-ingress`, `update-security-group-rule-descriptions-ingress`, `revoke-security-group-ingress` (`:90-128`).

**`setup-issue-tracking.sh`**: `glab api` + `jq`; `GITLAB_HOST`, `GROUP=thoriva/bastion`, `APPLY=1` (else dry run), `TEAM_USERS` (`:12-15`); creates `type::`, `component:`, `needs-triage`, `resource:`, `area:` labels, merges old engine labels (`:89-102`); makes bastion-support the group template project (`:104-110`); creates Development, Triage, Components, Team load boards (`:112-122`).

**`analytics-demo.sql`**: rebuilds PostGIS database `analytics_demo` on RDS `bastion-test-db` (role, `postgis` schema, 12 tables, 4 views, seeded `setseed(0.42)`); run on bastion-dev via `docker run postgres:18 psql` with master password from Secrets Manager (`:1-50`).

## 2. CI/CD inventory

### 2.1 GitHub vs GitLab

| Repo | Hosting | CI that runs | Inherited, inert |
| --- | --- | --- | --- |
| bastion-engine | GitLab (`dev`) | none | 12 GitHub workflows + `CODEOWNERS` `@SEMOSS/backend-reviewer` |
| bastion-server | GitLab (`dev`) | none | `monolith_dev_workflow.yml` + `CODEOWNERS` `@SEMOSS/backend-reviewer` |
| bastion-client | GitLab (`main`) | `.gitlab-ci.yml` | `.github/skills/react-form-builder/SKILL.md` (agent skill); `.gitlab/CODEOWNERS` placeholder |
| bastion-support | GitLab (`main`) | none | — |

### 2.2 Engine workflows (upstream GitHub Actions)

Runners `codebuild-semoss-github-runner[-arm64]-<run_id>-<attempt>` (AWS CodeBuild-hosted). Build containers `quay.io/semoss/test-quay:ubuntu-dind[-arm64]` or `public.ecr.aws/docker/library/maven:3.9.9-amazoncorretto-21-debian`. Repo vars `RELEASE`, `VERSION`, `SKIP_TESTS`; Maven repo tokens are read from `vars` not secrets (`dev_workflow.yml:20-23`).

| Workflow | Triggers | Jobs / output | Secret names |
| --- | --- | --- | --- |
| `dev_workflow.yml` | push/PR `dev`/`main`; dispatch | `build_dev`: set `ci.version=VERSION-SNAPSHOT`, `mvn -s settings.xml clean install` (`:92-110`). `build_deploy` (dispatch): `mvn deploy -P deploy` on dev/main; other branches curl JAR to SEMOSS Nexus (`:120-189`). `build_release` (`RELEASE=TRUE`) (`:190-226`) | `GPG_PASS_PHRASE`, `GPG_PRIVATE_KEY_2`, `NEXUS_USERNAME`, `NEUXS_PASSWORD` (sic) |
| `all-docker-builds.yml` | dispatch (`ref`) | `gh workflow run` ubi9, ubuntu2204, 2404, 2604 (`:29`); omits al2023, ubi8, cuda | `GITHUB_TOKEN` |
| `tomcat-builder.yml` | dispatch (`version` default 11.0.27); push on `docker/Dockerfile.tomcat` | Matrix amd64/arm64 × standard/FIPS → `quay.io/semoss/tomcat-builder`; verifies Zulu 25, `TOMCAT_HOME`, FIPS provider; tags `:<tomcat>[-fips]`, release `:<tomcat>-<VERSION>[-fips]` (`:16-209`) | `QUAY_ROBOT_USERNAME`, `QUAY_ROBOT_PASSWORD` |
| `python-builder.yml` | dispatch; weekly Sun 00:30; push on `Dockerfile.python`, `pyproject.toml` | `quay.io/semoss/python-builder:<py>-<cpu|gpu>[-VERSION]`; CPU multi-arch, GPU amd64 (`:39-164`) | Quay robot |
| `ubuntu2204/2404/2604.yml`, `al2023.yml`, `docker-build-ubi8/ubi9.yml` | push on Dockerfile; dispatch; nightly 01:18 UTC (2604 at 01:48) | Release `quay.io/semoss/semoss:<VERSION>-<os>[-fips]`; else `quay.io/semoss/semoss-dev:<VERSION>-SNAPSHOT-<os>[-fips]-<date>` + `-latest`; multi-arch, FIPS legs (`ubuntu2204.yml:33-161`); 2404/2604 verify Java 25 and Tomcat startup (`ubuntu2404.yml:116-157`) | Quay robot |
| `ubuntu2204_cuda.yml` | push, dispatch, nightly | Single-arch, `build-push-action@v2`; tag double dash `-SNAPSHOT--ubuntu22-cuda` (`:55-97`) | Quay robot |
| `snyk-code.yml` | dispatch | `snyk code test --org=semoss`, SARIF to GitHub Security (`:22-35`) | `SNYK_TOKEN` |

### 2.3 Server workflow `monolith_dev_workflow.yml`

Push/PR `dev`/`main`, dispatch; unused `IMAGE=registry.gitlab.com/finestructure/pipeline-trigger:2.9.0` (`:16`). `build_semoss` dispatches upstream `SEMOSS/Semoss` `dev_workflow.yml` and waits (`SEMOSS_GITHUB_TOKEN`, `:41-49`). `build_monolith_dev` `mvn clean install -Dci.version=VERSION-SNAPSHOT` (`:51-80`). `build_monolith_deploy` (dispatch) `deploy -P deploy` + check FIPS libraries tarball has no BouncyCastle (`:88-155`). `build_monolith_release` same with `VERSION` (`:163-224`). Secrets `GPG_PASS_PHRASE`, `GPG_PRIVATE_KEY_2`, `SEMOSS_GITHUB_TOKEN`.

### 2.4 Client GitLab pipeline

See `analysis-client.md` §6. Header says it replaces an inherited pipeline that ran `nx` on Node 18 and deployed to SEMOSS's Maven Central coordinates (`:8-10`). Web/schedule only; `node:24-bookworm`; verify (lint at `BIOME_ERROR_BASELINE=26`, import boundaries, typecheck baseline, test, user-guide air-gap check, design-geometry allow_failure), build (client, browser-automation, enterprise-usage → `bastion-client-<VERSION>.tar.gz`), publish (`publish:tarball` to generic packages on default branch/tag; `publish:war` with `BUILD_WAR=true` → job artifact only, despite comment).

### 2.5 Who builds what today

| Artifact | Built by | Published to | Consumed by |
| --- | --- | --- | --- |
| Engine JAR `org.semoss:semoss:<ci.version>` + `shaded-dependencies` classifier (`bastion-engine/pom.xml:7-9,151-152`) | Developers `mvn install` locally | Nowhere | Server `pom.xml:655-659` |
| Server WAR `org.semoss:monolith` + `libraries[-fips].tar.gz` (`bastion-server/pom.xml:7-10,316-345`) | `local-docker-testing/createLocalDockerScript.sh` locally | Nowhere | Local `local-monolith` image only |
| Client tarball | GitLab CI (manual) | GitLab generic packages | Not consumed |
| Client WAR `org.semoss:semossweb` | CI with `BUILD_WAR` | Job artifact | Not consumed |
| Base runtime image | Upstream SEMOSS GitHub Actions | `quay.io/semoss/semoss[-dev]` | bastion-dev `FROM`; server `local-docker-testing/Dockerfile:1` (`6.1.0-SNAPSHOT-ubuntu22-latest`) |
| `semoss:validate` | `deploy-bastion-dev.sh` on EC2 host | Local Docker only | bastion-dev compose service `semoss` |

## 3. Integration chain

- Server WAR depends on `org.semoss:semoss:${ci.version}:shaded-dependencies` (`bastion-server/pom.xml:655-659`); both default `0.0.1-SNAPSHOT` (engine `pom.xml:33`, server `pom.xml:34`).
- Server resolves from Maven Central, Central Portal snapshots and `maven.semoss.org/repository/3rdPartyJARs` (`server pom.xml:489-520`); no Bastion Maven registry.
- `deploy` profile packages only `semoss-${ci.version}.jar` in `WEB-INF/lib`; other jars ship in the libraries tarball (`:310-312`).
- Server build copies `../Semoss/src/main/resources/.../Log4j2Plugins.dat` with `failonerror=false` (`:208-220`); silently no-op in the `C:\Bastion` layout.
- Upstream images don't build from local sources: the `mavenpuller` stage clones `github.com/SEMOSS/semoss-artifacts` and runs `update_latest_dev.sh` to pull published Maven artifacts for `SEMOSS_VERSION`/`SEMOSS_FIPS` (`bastion-engine/docker/Dockerfile.ubuntu22.04:46-79`). Final image `CMD start.sh` as user 1001 (`:197-200`). `Unverified:` exact script contents (external repo).
- Client is served from Tomcat webapp `SemossWeb`; on bastion-dev `dist/` is copied to `${TOMCAT_HOME}/webapps/SemossWeb/packages/client/dist/` (`bastion-client/docs/deployment/bastion-dev.md:145`). Browser calls `/Monolith` same-origin through Caddy. Locally Vite proxies `/Monolith` to `ENDPOINT`.
- On bastion-dev integration is a class overlay: Bastion's diff-vs-upstream Java from engine and server compiled together into `WEB-INF/classes`, replacing image copies; the image's `semoss-*.jar` stays (`DEPLOYING_BASTION_DEV.md:27`). Overlay can't deploy `pom.xml` dependency changes, resources, Python packages or deletions (`:192`). Extra AWS SDK jars are hand-placed in `~/build/lib` (`AWS_DEPLOYMENT.md:174`), unversioned.

```mermaid
flowchart LR
  subgraph Upstream["Upstream SEMOSS (GitHub)"]
    US[Semoss / Monolith / semoss-ui]
    GHA[GitHub Actions on CodeBuild runners]
    Q[(quay.io/semoss/semoss:6.0.0-ubuntu22)]
    US --> GHA --> Q
  end
  subgraph GitLab["GitLab SmoothGlue (thoriva/bastion)"]
    BE[bastion-engine dev]
    BS[bastion-server dev]
    BC[bastion-client main]
    GLCI[client .gitlab-ci.yml - manual or schedule]
    PKG[(Generic package bastion-client-VERSION.tar.gz)]
    BC --> GLCI --> PKG
  end
  US -. "merge/* intake branches" .-> BE
  US -. intake .-> BS
  subgraph WS["Operator workstation"]
    DS[deploy-bastion-dev.sh]
  end
  BE -- "git archive: changed src/*.java, py/ meta/ project/" --> DS
  BS -- "git archive: changed src/*.java" --> DS
  BC -- "pnpm turbo build @semoss/client" --> DS
  subgraph EC2["bastion-dev EC2 ~/build"]
    JC[javac in throwaway base container + overlay checks]
    IMG[docker build semoss:validate]
    RUN[docker compose up -d]
  end
  DS -- "scp + ssh" --> JC --> IMG --> RUN
  Q -- "FROM" --> IMG
  PKG -. "not consumed today" .-> EC2
```

## 4. Dev-server deployment (bastion-dev)

### 4.1 Topology (from docs; not verified against the live host)

- Request path: browser → bastion-dev DNS (GoDaddy A record, TTL 600) → Elastic IP → IGW → SG → Caddy `:443` (Let's Encrypt; `:80` redirect/ACME) → `semoss:8080` (Tomcat) → `postgres:5432` (`AWS_DEPLOYMENT.md:150-156,259-262`).
- Containers `caddy:2-alpine` (2.11.4), `semoss` (`semoss:validate`), `postgres:18`, all `restart: always`; only Caddy publishes host ports (`:156-163`).
- Compose service name conflict: client doc says `db`, `semoss`, `caddy` (`bastion-client/docs/deployment/bastion-dev.md:145`); runbook uses `docker exec postgres` (`DEPLOYING_BASTION_DEV.md:172`).
- Named volumes `semoss-with-postgres_*` incl. `/opt/semosshome/user`, `room`, `project`; Tomcat logs and Playwright cache ephemeral (`AWS_DEPLOYMENT.md:159`).
- Host: `t4g.large` arm64, Amazon Linux 2023, Docker 25.0.16, Compose 2.39.1, 50 GiB unencrypted gp3, IMDSv2, no instance profile (`:135,161`).
- `/home/ec2-user/build`: `docker-compose.yml`, `.env` (`HOST`, Postgres password — secret), `Caddyfile` (not in git), `init.sql` (creates 8 DBs), `Dockerfile`, `dist/`, `classes/`, `src/`, `lib/`, `engine-overlay/`, `playground-dist/`, `desktop-dist/`, `DEPLOYED.log` (`:166-175`).
- Not managed by the script: `PORTAL_ORIGIN` (app portals on `apps.` subdomain), playground/desktop `COPY`s (`DEPLOYING_BASTION_DEV.md:31`).
- SSH as `ec2-user`, port 22 limited to operator `/32`s (`AWS_DEPLOYMENT.md:141-145`).

```mermaid
flowchart TB
  U[Browser] -->|HTTPS 443 / HTTP 80| DNS[GoDaddy DNS: bastion-dev, apps.bastion-dev]
  DNS --> EIP[Elastic IP] --> SG[Security group: 443/80 open, 22 operator /32]
  OP[Operator laptop] -->|SSH 22| SG
  subgraph EC2["EC2 t4g.large AL2023 - docker compose in ~/build"]
    C[caddy:2-alpine TLS, deny-list] -->|reverse_proxy :8080| S[semoss: semoss:validate Tomcat 11.0.27, Java 25, Py 3.14]
    S -->|JDBC 5432| P[(postgres:18 system DBs)]
    S --- V[(named volumes: db, project, user, room)]
    P --- PV[(postgres volume)]
  end
  SG --> C
  S -->|JDBC| RDS[(RDS PostgreSQL 16 bastion-test-db: analytics_demo)]
  S -->|outbound| EXT[Model providers, huggingface.co, Quay]
```

### 4.2 Rollback, backups, verification

- Script prints restore commands for the `*.bak-<TS>` set + `project.bak` tarball (`deploy-bastion-dev.sh:242-246`); keeps last three (`:216-221`).
- Data in volumes isn't reverted; schema migrations during a base-image move aren't undone — take an EBS snapshot and `pg_dumpall` first (`DEPLOYING_BASTION_DEV.md:172`). No scheduled snapshots (`AWS_DEPLOYMENT.md:108`).
- Verification: `setupRequired` probe, bundle-name match, `docker compose logs semoss | grep SEVERE` (`DEPLOYING_BASTION_DEV.md:116-127`).
- Live state (2026-11-18): server `1f818202`, engine `9e659bcab3` on base 6.0.0; client manual hotfix `a7fb56033`; 41 client commits on `main` not deployed (`:198-212`).
- Base-image move: since 2026-11-17 `dev` needs `BASE_IMAGE` = matching 6.1.0 snapshot, or pinned refs (`:177-186`).

### 4.3 Client runbook staleness (`bastion-client/docs/deployment/bastion-dev.md`, reviewed 2026-10-14)

Says Java compiled "inside the running container" (`:115`) — now a throwaway container; says backups not pruned (`:172`) — now kept three; lists only `py/`, `meta/` (`:21`) — `project/` now included; shows `semoss-dev:6.0.0-SNAPSHOT` base and Tomcat 11.0.24 paths (`:145`). Worth keeping: Tomcat `maxPostSize` (Office saves fail > ~1.5 MB; `SEMOSS_MAX_POST_SIZE` only via `runConfiguration.sh`/`runCS.sh`, not `start.sh`, `:36-44`); workspace remote naming (`gitlab` = Bastion, `origin` = upstream, `:48-62`).

## 5. AWS

### 5.1 Documented (`AWS_DEPLOYMENT.md`)

- One account, `us-east-1`, hand-built, no Terraform (`:119`).
- Bastion env (`semoss-validate` tag): own VPC (`10.30.0.0/16`), one public subnet, IGW, route table, SG, `t4g.large`, EIP, key pair `semoss-validate`.
- SEMOSS reference env (`semoss-original` tag): same layout in its own VPC with `t4g.medium`.
- No NAT, no load balancers (`:121-135`).
- RDS `bastion-test-db` PostgreSQL 16 `db.t3.micro`, private, SG allows only bastion-dev; master password in Secrets Manager (`:137`).
- IAM user `aws-code-deploy` with long-term keys, no MFA (`:207`).
- Ops: stop/start via `aws ec2` (`:196-203`); EBS snapshots before upgrades (`:244,250`); DNS at GoDaddy, not Route 53 (`:260`); teardown order (`:271-284`).

```mermaid
flowchart TB
  subgraph Acct["AWS account us-east-1 (hand-built, ManagedBy=manual-claude)"]
    subgraph V1["VPC semoss-validate (Bastion)"]
      PS1[Public subnet] --> I1[EC2 t4g.large bastion-dev: Caddy + semoss + postgres]
      I1 --- E1[EIP]
      SG1[SG: 443/80 any, 22 operators] --- I1
      R1[(RDS PostgreSQL 16 bastion-test-db)] ---|SG: from bastion-dev only| I1
    end
    subgraph V2["VPC semoss-original (SEMOSS reference)"]
      PS2[Public subnet] --> I2[EC2 t4g.medium: upstream image]
      I2 --- E2[EIP]
      SG2[SG: 443 named IP allowlist, 22 operators] --- I2
    end
    SM[Secrets Manager: RDS master secret]
    IAM[IAM user aws-code-deploy]
  end
  GD[GoDaddy DNS] --> E1
  GD --> E2
  LE[Let's Encrypt] -. ACME over 80 .-> I1
  IAM -. "semoss-access.py / ssh-access script" .-> SG1
  IAM -.-> SG2
  R1 -. password .- SM
```

### 5.2 Implemented vs documented vs absent

| Service | Scripts/workflows | Engine runtime code | Documented only | Absent |
| --- | --- | --- | --- | --- |
| EC2 / SG / EIP / VPC | `semoss-access.py`, `bastion-dev-ssh-access.sh` (SG ingress API only) | — | Inventory, teardown | Provisioning code |
| RDS | `analytics-demo.sql` (psql via SSH) | Generic JDBC | Instance details | — |
| Secrets Manager | Manual password lookup | `AwsSecretsManagerUtil`, `SecretsFactory` (`SECRET_STORE_TYPE`) (`bastion-engine/src/prerna/io/connector/secrets/SecretsFactory.java:52-57`) | — | Not configured on bastion-dev (`Unverified`) |
| S3 | — | `S3StorageEngine`; central storage `STORAGE_PROVIDER` = AZURE (also default when unset), AWS/S3, MINIO, GCS, LOCAL_FILE_SYSTEM (`bastion-engine/src/prerna/cluster/util/clients/CentralCloudStorage.java:166-263`); `AwsS3VectorDatabaseEngine` | — | No Bastion bucket |
| Bedrock, Textract, Transcribe, Athena | — | pom artifacts `bedrock`, `textract`, `transcribe`, `athena-jdbc-uber`, `s3`, `secretsmanager`, shaded to `shaded.software.amazon` (`bastion-engine/pom.xml:231`) | `BASTION_CHANGES_VS_V6.md:102-104,163-165` | — |
| ECR | Pulls only (`public.ecr.aws/...`) | — | — | No push, no private repos |
| CodeBuild | Upstream runner labels | — | — | Not Bastion-controlled |
| ECS, EKS, Fargate, ALB/ELB, CloudFront, Route 53, ElastiCache, SSM, CloudWatch | — | — | — | Absent |
| Terraform, CloudFormation, CDK, Helm, Kubernetes | — | — | Upstream points to external `SEMOSS/SEMOSS-deployment` (`bastion-engine/docs/cloud_and_cluster/README.md:12`) | Absent |

Recommendation (label as recommended in doc 15): build a real Bastion image in GitLab CI from engine+server WARs and client tarball, push to GitLab registry or ECR; run on ECS Fargate (or Compose on EC2 as interim) behind ALB + ACM; RDS PostgreSQL for system DBs; S3 (`STORAGE_PROVIDER=S3`) for assets; ElastiCache Redis for `SEMOSS_IS_CLUSTER_REDIS`; Secrets Manager (`SECRET_STORE_TYPE`); CloudWatch logs; all as IaC.

### 5.3 Engine cloud and cluster docs (upstream content)

- State: system DBs hold metadata; model-inference DB holds rooms and runs; asset files have local working copies + central storage; Redis or ZooKeeper (`IClusterSynchronizer`) carries change notifications; optional Redis room cache (`ROOM_MESSAGE_REDIS_TTL_HOURS`, default 1) and `ClusterRoomTurnLock` (`AGENT_RUN_QUEUE_ENABLED`, `AGENT_RUN_ACTIVE_TTL_MS`); live agent events and frames are process-local (`docs/cloud_and_cluster/README.md:14-27`; `cluster_synchronization.md:33-42`).
- Flags `SEMOSS_IS_CLUSTER`, `SEMOSS_IS_CLUSTER_REDIS`, `SEMOSS_IS_CLUSTER_ZK` (Redis wins); compose examples use `HOST_IP` (`cluster_synchronization.md:7-15`).
- `ReentrantLock` in `EngineSyncUtility`/`ProjectSyncUtility` is not distributed (`central_cloud_storage.md:30-32`).
- Compose examples `docker-compose-examples/semoss-with-postgres[-minio][-redis|-zk].yml`, network `semoss-net`, ports 9090/9091, 5432 (`docker_deployment.md`; `deployment/docker_configuration.md:9-23`).
- Kubernetes deferred to external `SEMOSS-deployment`. `github_actions_workflows.md` describes upstream CI accurately.
- Unchanged upstream; bastion-dev is single-node, no cluster flags (`Unverified:` its compose env).

### 5.4 Edge hardening

The upstream image's `SemossWeb` is the entire client repository. Caddy returns 404 for `*.md`, `*.json`, `*.yaml`, `*.yml`, `*.ts`, `*.tsx` (except under `/Monolith/*`), `/libs/*`, `/CODEOWNERS`, `/artifact.zip`, on `/` and `/SemossWeb`, and adds `Cache-Control: no-cache` to the bundle `index.html` (`EDGE_HARDENING.md:44-63`). Gaps: Caddyfile not in git; `apps.` site block unrecorded; Tomcat `:8080` inside the Docker network still serves the tree; SEMOSS reference instance not covered; nobody re-checked whether 6.0.0 still carries the tree (`:127-147`). Real fix: client `pom.xml` allow-list (`bastion-client/pom.xml:108-135`), but bastion-dev doesn't use that WAR.

## 6. Local development

- `LOCAL_DEVELOPMENT.md` covers only local client against remote bastion-dev: `pnpm install --frozen-lockfile`; `./support-scripts/bastion-local.sh [start|status|restart|stop]`; open `http://localhost:5173/#/`, sign in with a bastion-dev username (case-sensitive); override backend in `packages/client/.env.local` `ENDPOINT=https://<server>` (`:25-58`). Requires Node 24, `curl`, `lsof`; Windows not addressed (`lsof` not in Git Bash; use WSL or run `pnpm dev:client` directly).
- Production-build check (`bastion-client/docs/deployment/local-container.md`): `docker cp` built `dist` into a running `semoss` container on 9090 at `/opt/apache-tomcat-11.0.24/...` — stale for 6.x images (11.0.27); use `$TOMCAT_HOME`.
- Full local backend: `bastion-server/local-docker-testing/createLocalDockerScript.sh` assumes sibling dirs `../../Semoss` and `../Monolith` (`:10-16`), fails unmodified in `C:\Bastion`; runs `mvn clean install -U -DskipTests`, stages `Semoss/js`, `docker build -t local-monolith`, then Trivy (`:9-31`). Dockerfile `FROM quay.io/semoss/semoss-dev:6.1.0-SNAPSHOT-ubuntu22-latest` replaces the Monolith webapp but keeps the image's `web.xml`, adds Node 24.22.1 (`local-docker-testing/Dockerfile:1-61`). FIPS variant `-P dev,fips`, optional `--push`.

## 7. Release, branching, fork sync, maintenance

- Versioning: every `pom.xml` uses `${ci.version}` default `0.0.1-SNAPSHOT`, coordinates under `org.semoss` (incl. client `semossweb`, contrary to CI comment, `bastion-client/pom.xml:4-6` vs `.gitlab-ci.yml:236`). Client CI version = tag or `<slug>-<sha>`. Documented SemVer `0.1.0-alpha.0.N` unused.
- Branches in practice: engine/server integrate on `dev` (remote branches engine `fix/s3-vectors-nonfilterable-content`, server `fix/profile-pat-password`); client on `main` with ~20 feature/`worktree-*`/`ts-*` branches; client `dev` frozen at `bccb037a1`. No `upstream` branch, no `fork-point` tag (`BRANCH_STRATEGY.md:73-82`).
- Upstream intake (tracking forks): fetch GitHub upstream into a local remote; create `merge/...` branch; merge with a merge commit (never squash; deploy script and `git log main..upstream` depend on upstream history); Owner disables "Reject unverified users" for the push; merge MR; move deploy base image to one built from the same upstream point (`DEPLOYING_BASTION_DEV.md:166-175`).
- Last intakes: v6.0.0 on 2026-11-05 (engine !73, server !13); upstream `dev` on 2026-11-17 (engine !92 at `8a0563bd62`, server !19 at `1f0d70a3`), kept 2026-11-18 (`FORK_STRATEGY.md:56-62`).
- Client (hard fork): selective porting from `sync/<ref>` branches; `v6.0.0` (`5e202bdba`) not taken; folded packages ported by hand (`FORK_STRATEGY.md:58,68-77`).
- Documented maintenance: SEMOSS reference upgrade with backup/rollback (`AWS_DEPLOYMENT.md:239-250`); base-image move (`DEPLOYING_BASTION_DEV.md:166-186`); Caddy validate/reload (`AWS_DEPLOYMENT.md:187-192`); adding a hostname (`:264-269`); SSH/IP allowlisting (`:209-227`); issue triage (`setup-issue-tracking.sh`). No Bastion image patch cadence; inherits upstream nightly/weekly Quay builds only when `FROM` is moved.

## 8. Gaps, discrepancies, risks

1. No CI on engine/server; GitHub workflows inert and would build upstream (server dispatches `SEMOSS/Semoss`); yet `BRANCH_STRATEGY.md:60` requires pipelines to succeed before merge. Java compiles only at deploy time on the instance.
2. Client CI is opt-in; MRs never gated (`.gitlab-ci.yml:18-22`).
3. Deployed artifact not reproducible from git: `semoss:validate` depends on unversioned instance Dockerfile, Caddyfile, `lib/`, `playground-dist`, `desktop-dist`, `.env`. Rebuilding the host loses edge rules (`EDGE_HARDENING.md:142-145`).
4. No backups, no IaC, no monitoring; single host SPOF; unencrypted root volume (`AWS_DEPLOYMENT.md:135`); IAM user with long-term keys, no MFA (`:207`).
5. Deploy-script defaults don't match `C:\Bastion` (dir names `Semoss`/`Monolith`/`bastion-client-shell`; remotes `gitlab/*` for Bastion and `origin/*` for upstream, but clones have only `origin`=GitLab). `UPSTREAM_REF=origin/dev` would resolve to Bastion's own `dev`, making the overlay empty. Fix: set all vars explicitly and add a GitHub upstream remote.
6. Doc vs script: `DEPLOYING_BASTION_DEV.md:106` says three `DEPLOYED.log` lines, script writes two (`:210-213`); script header says compiles "inside the running container" (`:5-7`), actually throwaway container (`:131-135`); client runbook stale (§4.3); `EDGE_HARDENING.md:133-135` says "four dist trees" but pom allow-lists two; CI tarball also includes enterprise-usage (`.gitlab-ci.yml:205`).
7. `publish:war` comment wrong (only `package` runs); client `deploy` profile still has GPG/central-publishing (`pom.xml:245-304`).
8. `dev` can't deploy on 6.0.0 (583 compile errors) until `BASE_IMAGE` moved (`DEPLOYING_BASTION_DEV.md:179-186`); notifications in H2 on the volume, not Postgres (`:191`); overlay can't express deletions or dependency changes (`:192`).
9. CSRF filter commented out in the base image; portal host check moved out of it (bastion-server !14). 2026-11-16 review: cookies have no `SameSite`, two MS Graph calls lack CSRF tokens (`DEPLOYING_BASTION_DEV.md:237,279`).
10. Server build copies from `../Semoss` with `failonerror=false` (`pom.xml:211-216`); `local-docker-testing` assumes upstream dir names and builds on 6.1.0-SNAPSHOT while dev runs 6.0.0.
11. Inherited engine workflow hygiene: Maven Central creds as `vars`; `NEUXS_PASSWORD` typo; CUDA double-dash tag; `all-docker-builds` omits al2023/ubi8/cuda.
12. Strategy docs vs practice: branch/release/fork-point strategy not followed; no release tagged; alpha-1 date passed; branch-strategy TODOs still open (`BRANCH_STRATEGY.md:63,70`).
13. Source-doc hygiene: docs/scripts contain AWS account id, resource ids, IPs, RDS endpoint, a personal name+IP example (`AWS_DEPLOYMENT.md:119-133`; `deploy-bastion-dev.sh:26`; `bastion-dev-ssh-access.sh:14-16`; `semoss-access.py:9-10`; `analytics-demo.sql:3-4`). KB must not copy them.
14. Repo hygiene: ~69 MB design PDF in bastion-support; `Bug.md` names undocumented `bastion-demo`; client CODEOWNERS placeholder; engine/server CODEOWNERS still `@SEMOSS/backend-reviewer`.
15. Unverified: GitLab project CI settings and protected branches; live compose file, Caddyfile, `.env` keys; what `update_latest_dev.sh` pulls; whether 6.0.0 image ships the client source tree; whether the generic package registry holds tarballs.

## 9. Other topics

- Overlay safety engineering: merge-base diffing, `javap` API compatibility check, upstream-hash checks, stale-checkout guard — unique to Bastion.
- App portals on a separate origin (`PORTAL_ORIGIN`, `apps.` host, own Caddy site, `PortalHostFilter`, app tokens up to 12 h) (`BASTION_CHANGES_VS_V6.md:64-68`).
- Bastion Desktop DMG served from `desktop-dist/`; desktop-subscription turns guarded server-side.
- Issue tracking: group labels and boards, bastion-support as template project.
- Guardrail seeding is a repeatable environment bootstrap (GUARDRAIL_SEEDING).
- Test data: `analytics_demo` on RDS for dashboards and maps.
