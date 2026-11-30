# 14 — CI/CD

This document inventories every pipeline across the four repos, what actually runs, what is inherited and inactive, the artifacts and registries involved, and the branch and release strategy. Secret values are never shown; only names.

Summary: **the only pipeline Bastion runs is the client's GitLab CI, and it runs only when started manually or on a schedule. It verifies, builds and publishes a tarball; it deploys nothing.** The engine and server have no GitLab CI; their GitHub Actions workflows are inherited from upstream SEMOSS and do not run on GitLab. No Bastion image, WAR or JAR is published. Deployment to bastion-dev is a manual script (see [15](15-deployment-dev-and-aws.md)).

Sources: `bastion-client/.gitlab-ci.yml`, `bastion-engine/.github/workflows/*`, `bastion-server/.github/workflows/monolith_dev_workflow.yml`, `bastion-support/docs/fork/BRANCH_STRATEGY.md`, `RELEASE_STRATEGY.md`, `_working/analysis-support-cicd-deploy.md` §2, §7.

## 1. Inventory

| Repo | Hosting | Active CI | Inherited, inactive |
| --- | --- | --- | --- |
| bastion-engine | GitLab (`dev`) | none | 12 GitHub Actions workflows; `CODEOWNERS` `@SEMOSS/backend-reviewer` |
| bastion-server | GitLab (`dev`) | none | `monolith_dev_workflow.yml`; `CODEOWNERS` `@SEMOSS/backend-reviewer` |
| bastion-client | GitLab (`main`) | `.gitlab-ci.yml` (manual/schedule) | `.github/skills/` is an agent skill, not CI; `.gitlab/CODEOWNERS` has placeholder `@USER-GUIDE-OWNER` |
| bastion-support | GitLab (`main`) | none | — |

`Unverified`: GitLab project settings (protected branches, "pipelines must succeed" merge checks). `BRANCH_STRATEGY.md:60` requires pipelines to succeed before merge, but no pipeline runs on MRs.

## 2. Client GitLab pipeline (Bastion-authored)

```mermaid
flowchart LR
  T["Trigger: web (Run pipeline) or schedule only"] --> V
  subgraph V["Stage verify (node:24-bookworm)"]
    L[lint: biome format, biome lint <= 26 errors, design-lint --strict]
    IB[client-import-boundaries]
    TC[typecheck: tsc baseline]
    TE[test: turbo run test]
    UG[user-guide check]
    DG[design-geometry browser tests - allow_failure]
  end
  V --> B["Stage build: turbo build client, browser-automation, enterprise-usage -> bastion-client-VERSION.tar.gz"]
  B --> P1["publish:tarball (main or tag) -> GitLab generic package registry"]
  B --> P2["publish:war (BUILD_WAR=true) -> target/semossweb-VERSION.war job artifact"]
```

| Job | Stage | What it does | Gate |
| --- | --- | --- | --- |
| `lint` | verify | `biome format .`; `biome lint` errors compared with `BIOME_ERROR_BASELINE=26`; `scripts/design-lint.mjs --strict` + tests | Blocking |
| `client-import-boundaries` | verify | `pnpm lint:imports`, `pnpm test:imports` | Blocking, zero violations |
| `typecheck` | verify | `tsc --noEmit` on the client → `tsc.log`; per-file baseline (5 errors) | Blocking; artifact 1 week |
| `test` | verify | `turbo run test` | Blocking |
| `user-guide` | verify | Biome + `user-guide-check.mjs` (air-gapped assets, nav parity) | Blocking |
| `design-geometry` | verify | Chromium browser suites | `allow_failure: true` |
| `build` | build | `VERSION=${CI_COMMIT_TAG:-${CI_COMMIT_REF_SLUG}-${CI_COMMIT_SHORT_SHA}}`; tar of the 3 dists + root `index.html`; dotenv `build.env` | Artifact 1 month |
| `publish:tarball` | publish | `curl --upload-file` to `${CI_API_V4_URL}/projects/${CI_PROJECT_ID}/packages/generic/bastion-client/${VERSION}/` with `JOB-TOKEN` | default branch or tag |
| `publish:war` | publish | `mvn -s ./settings.xml clean package -Dci.version=$VERSION` | `BUILD_WAR=="true"`; artifact only (the comment claiming a Maven registry publish is wrong) |

Details: workflow rules `.gitlab-ci.yml:18-22`; pnpm store cached on `pnpm-lock.yaml`; path filters `.code-changes` / `.user-guide-changes` compare with `refs/heads/main` (GitLab 17.2+). Variables: `CI_JOB_TOKEN`, `CI_API_V4_URL`, `CI_PROJECT_ID`, `BUILD_WAR`, `BIOME_ERROR_BASELINE`. No Docker build, no registry push other than generic packages, no deploy, no secret scan, no dependency audit, no coverage threshold (`bastion-client/docs/reference/ci-enforcement.md`). Nothing consumes the published tarball today.

How to run it: GitLab → bastion-client → Build → Pipelines → Run pipeline (choose branch; add `BUILD_WAR=true` for the WAR), or create a schedule.

Local equivalents of the gates: `pnpm check`, `pnpm lint:imports`, `pnpm lint:types`, `pnpm test`, `pnpm lint:design`. lefthook runs Biome, design-lint and the import checker on pre-commit and commitlint on commit-msg.

## 3. Engine workflows (upstream GitHub Actions — inactive for Bastion)

Runners: `codebuild-semoss-github-runner[-arm64]-...` (upstream SEMOSS's AWS CodeBuild-hosted runners). Build containers: `quay.io/semoss/test-quay:ubuntu-dind` or `public.ecr.aws/docker/library/maven:3.9.9-amazoncorretto-21-debian`. Repo variables `RELEASE`, `VERSION`, `SKIP_TESTS`.

| Workflow | Triggers | Output | Secret names |
| --- | --- | --- | --- |
| `dev_workflow.yml` | push/PR `dev`/`main`; dispatch | `clean install` with `ci.version=VERSION-SNAPSHOT`; dispatch `deploy -P deploy` to Maven Central or SEMOSS Nexus; release when `RELEASE=TRUE` | `GPG_PASS_PHRASE`, `GPG_PRIVATE_KEY_2`, `NEXUS_USERNAME`, `NEUXS_PASSWORD` (typo); Maven tokens read from `vars` |
| `all-docker-builds.yml` | dispatch | dispatches ubi9, ubuntu2204, 2404, 2604 builds (omits al2023, ubi8, cuda) | `GITHUB_TOKEN` |
| `tomcat-builder.yml` | dispatch; push on `Dockerfile.tomcat` | `quay.io/semoss/tomcat-builder:<tomcat>[-fips]` multi-arch; verifies Zulu 25, FIPS config | `QUAY_ROBOT_USERNAME`, `QUAY_ROBOT_PASSWORD` |
| `python-builder.yml` | dispatch; weekly Sun 00:30; push on `Dockerfile.python`/`pyproject.toml` | `quay.io/semoss/python-builder:<py>-<cpu|gpu>` | Quay robot |
| `ubuntu2204/2404/2604.yml`, `al2023.yml`, `docker-build-ubi8/ubi9.yml` | push on Dockerfile; dispatch; nightly 01:18 UTC | `quay.io/semoss/semoss-dev:<VER>-SNAPSHOT-<os>[-fips]-<date>` + `-latest`; release `quay.io/semoss/semoss:<VER>-<os>[-fips]`; 2404/2604 smoke-test Tomcat start | Quay robot |
| `ubuntu2204_cuda.yml` | push, dispatch, nightly | single-arch CUDA image (double-dash tag bug) | Quay robot |
| `snyk-code.yml` | dispatch | Snyk Code SAST, SARIF to GitHub Security | `SNYK_TOKEN` |

## 4. Server workflow (upstream — inactive)

`monolith_dev_workflow.yml`: push/PR to `dev`/`main` and dispatch. `build_semoss` dispatches **upstream** `SEMOSS/Semoss` and waits; `build_monolith_dev` runs `mvn clean install -Dci.version=VERSION-SNAPSHOT`; `build_monolith_deploy`/`build_monolith_release` run `deploy -P deploy` and verify the FIPS library tarball has no BouncyCastle. Secrets: `GPG_PASS_PHRASE`, `GPG_PRIVATE_KEY_2`, `SEMOSS_GITHUB_TOKEN`. No Docker image is built here.

## 5. Who builds what today

| Artifact | Built by | Published to | Consumed by |
| --- | --- | --- | --- |
| Engine JAR (`org.semoss:semoss:<ver>` + `shaded-dependencies`) | developers, `mvn install` | nowhere | server build |
| Server WAR + library tarballs | developers / `createLocalDockerScript.sh` | nowhere | local `local-monolith` image |
| Client tarball | GitLab CI (manual) | GitLab generic packages | not consumed |
| Client WAR | GitLab CI with `BUILD_WAR` | job artifact | not consumed |
| Base runtime image | upstream GitHub Actions | `quay.io/semoss/semoss[-dev]` | bastion-dev `FROM`, `local-monolith` |
| `semoss:validate` | `deploy-bastion-dev.sh` on the EC2 host | local Docker on the host | bastion-dev |

```mermaid
flowchart LR
  C[Commit / MR] --> GL{GitLab}
  GL -- "client only, manual" --> CI[Client CI: verify + tarball]
  CI --> PKG[(Generic package registry)]
  PKG -. "not consumed by any deploy" .-> NONE[nothing]
  GL -- "engine, server, client refs" --> OP[Operator runs deploy-bastion-dev.sh]
  QUAY[(quay.io/semoss base image)] --> HOST
  OP --> HOST[EC2 host: compile overlay, docker build semoss:validate]
  HOST --> RUN[docker compose up: bastion-dev]
```

## 6. Branching and release

| Topic | Documented strategy | Current practice |
| --- | --- | --- |
| Branches | `main` / `upstream` / `fork-point` model (`BRANCH_STRATEGY.md:16-71`) | Engine/server integrate on `dev`; client on `main` (~20 feature branches); client `dev` frozen at `bccb037a1`; no `upstream` branch, no `fork-point` tag |
| Upstream intake | `merge/...` branch, merge commit (never squash), MR, then move the deploy base image | Followed for v6.0.0 (2026-11-05) and upstream dev (2026-11-17) |
| Client intake | Selective port from `sync/<ref>` branches | `v6.0.0` not taken |
| Versioning | Coordinated SemVer `0.1.0-alpha.0.N`, `v` tags (`RELEASE_STRATEGY.md:11-52`) | No tags in any repo; poms at `0.0.1-SNAPSHOT`; client CI uses `<slug>-<sha>` |
| Commits | Conventional Commits (support `AGENTS.md`, engine git hook, client commitlint) | Followed |
| Merge gates | Pipelines must succeed (`BRANCH_STRATEGY.md:60`) | No pipeline runs on MRs |

## 7. Recommended CI/CD target (not implemented)

Clearly a recommendation, based on gaps found:
1. Add `.gitlab-ci.yml` to engine and server: `mvn clean install` with tests on every MR, publish JAR/WAR to the GitLab Maven registry.
2. Make the client pipeline run on MRs (`merge_request_event`) and on `main`.
3. Add an image job: build a Bastion image `FROM` a digest-pinned upstream `semoss` image plus the Bastion WAR, client tarball and engine home deltas; scan with Trivy; push to GitLab Container Registry and/or Amazon ECR.
4. Deploy job: update the bastion-dev compose (or ECS service) to the new image tag, with manual approval; keep `deploy-bastion-dev.sh` as fallback.
5. Add secret detection and dependency scanning (GitLab templates), and fix inherited workflow hygiene if GitHub mirroring is ever used.

See [15-deployment-dev-and-aws.md](15-deployment-dev-and-aws.md) §5 for the matching AWS target.
