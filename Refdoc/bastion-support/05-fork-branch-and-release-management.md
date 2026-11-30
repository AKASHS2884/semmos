# 5. Fork, Branch and Release Management

This chapter explains how Bastion relates to upstream SEMOSS, how the three product repositories are branched and merged, how upstream changes are brought in, how releases are meant to be versioned, and exactly what Bastion has changed on top of SEMOSS 6.0.0. It closes with a check of the local clones under `C:\Bastion` against what the documents assume, and with step-by-step procedures.

Sources, read in full: `docs/fork/FORK_STRATEGY.md`, `docs/fork/BRANCH_STRATEGY.md`, `docs/reference/RELEASE_STRATEGY.md`, `docs/reference/BASTION_CHANGES_VS_V6.md`. Supporting: `docs/reference/DEPLOYING_BASTION_DEV.md` (sections "What gets deployed", "Moving the base image", "`dev` is ahead of the base image", "Deployment record"), `support-scripts/deploy-bastion-dev.sh`, and read-only git inspection of `bastion-engine`, `bastion-server`, `bastion-client` and `bastion-support` on 2026-11-19.

| Document | Frontmatter status / precision | Last changed (bastion-support git) |
|---|---|---|
| `docs/fork/FORK_STRATEGY.md` | `proposed` / `high` (`docs/fork/FORK_STRATEGY.md:1-5`) | `0dfee11` 2026-11-18, "record keeping the 2026-11-17 upstream merges" |
| `docs/fork/BRANCH_STRATEGY.md` | `draft` / `medium` (`docs/fork/BRANCH_STRATEGY.md:1-5`) | `eb0393d` 2026-11-18 |
| `docs/reference/RELEASE_STRATEGY.md` | `proposed` / `high` (`docs/reference/RELEASE_STRATEGY.md:1-5`) | `69257c2` 2026-11-12 |
| `docs/reference/BASTION_CHANGES_VS_V6.md` | `draft` / `high` (`docs/reference/BASTION_CHANGES_VS_V6.md:1-5`) | `0dfee11` 2026-11-18 |

All four are strategy or reference documents. Two of them (branch and release) describe a target that the repositories do not yet follow; each says so in its own "Current practice" or "Status" section (`docs/fork/BRANCH_STRATEGY.md:73-82`, `docs/reference/RELEASE_STRATEGY.md:54-56`). Throughout this chapter, **target** means what the strategy prescribes and **practice** means what git history shows.

## 5.1 Why a fork, and how Bastion relates to upstream SEMOSS

### 5.1.1 The decision

Bastion is "a SEMOSS-based AI governance and citizen-development product that Thoriva will maintain" (`docs/fork/FORK_STRATEGY.md:11`). The fork exists to do two things at once (`docs/fork/FORK_STRATEGY.md:13-14`):

- differentiate from SEMOSS through substantial changes to the **client** experience;
- keep the cost of future upstream integration low by preserving upstream behaviour in the **server** and **engine** wherever practical.

That split produces two different fork models (`docs/fork/FORK_STRATEGY.md:20-24`):

| Bastion repo | SEMOSS upstream repo | Fork model | Intended divergence |
|---|---|---|---|
| `bastion-client` | `semoss-ui` | Hard fork | High: the primary place for product differentiation and UI restructuring |
| `bastion-server` | `Monolith` | Tracking fork | Low: preserve upstream behaviour and interfaces where practical |
| `bastion-engine` | `Semoss` | Tracking fork | Low: change only when Bastion requirements cannot be met cleanly elsewhere |

A **tracking fork** is meant to stay close to upstream so that upstream releases can be merged in regularly. A **hard fork** accepts large divergence and takes upstream changes only selectively.

### 5.1.2 Project structure

All Bastion source lives under one GitLab project, `bastion`, with three product repositories plus `bastion-support` for documentation and operations scripts (`docs/fork/FORK_STRATEGY.md:28-36`). The GitLab host is `code.build.smoothglue.io/thoriva/bastion` (SmoothGlue Cloud hosted GitLab, `docs/DEVELOPER_ONBOARDING.md:18-20`).

```mermaid
flowchart LR
  subgraph GH["GitHub: SEMOSS upstream"]
    U1["Semoss (Java engine)"]
    U2["Monolith (WAR server)"]
    U3["semoss-ui (React client)"]
  end
  subgraph GL["GitLab: thoriva/bastion"]
    B1["bastion-engine, integrates on dev"]
    B2["bastion-server, integrates on dev"]
    B3["bastion-client, integrates on main"]
    B4["bastion-support, docs and scripts"]
  end
  Q["quay.io/semoss/semoss base image"]
  D["bastion-dev instance"]
  U1 -->|"tracking fork, merge commits"| B1
  U2 -->|"tracking fork, merge commits"| B2
  U3 -->|"hard fork, selective ports"| B3
  U1 -->|"upstream builds"| Q
  U2 -->|"upstream builds"| Q
  Q -->|"Dockerfile FROM"| D
  B1 -->|"overlay of changed Java, py, meta, project"| D
  B2 -->|"overlay of changed Java"| D
  B3 -->|"production client build"| D
  B4 -->|"deploy-bastion-dev.sh"| D
```

The diagram shows why the fork relationship matters operationally: bastion-dev does not run a Bastion-built WAR. It runs the upstream image with Bastion's changed files layered on top, and the set of changed files is computed by diffing each repository against its merge base with upstream (`docs/reference/DEPLOYING_BASTION_DEV.md:27-29`). So the git relationship between `dev` and upstream directly decides what is deployed (section 5.3.5).

### 5.1.3 Upstream intake policy

Intake is managed per repository, for every upstream major, minor and patch release (`docs/fork/FORK_STRATEGY.md:40-43`):

- `Semoss` and `Monolith` are evaluated with the goal of keeping `bastion-engine` and `bastion-server` closely aligned.
- `semoss-ui` is evaluated, and `bastion-client` takes changes selectively, only when they support Bastion's scope and don't undermine intentional client divergence.

Default priorities, in order (`docs/fork/FORK_STRATEGY.md:45-50`):

1. security fixes first;
2. preserve upstream engine and server bug fixes;
3. evaluate every other upstream feature against Bastion's product scope;
4. require explicit analysis for breaking API, data or deployment changes.

### 5.1.4 Approved baselines (current upstream base)

No `fork-point` tag was ever cut (`docs/fork/FORK_STRATEGY.md:54`). Instead the strategy records the upstream base of each repo as of 2026-11-18 (`docs/fork/FORK_STRATEGY.md:56-60`):

| Bastion repo | Upstream | Current upstream base | Previous base |
|---|---|---|---|
| `bastion-client` | `https://github.com/SEMOSS/semoss-ui.git` | `bccb037a1` (2026-09-09), merge base of `main` with upstream `dev`. `v6.0.0` (`5e202bdba`) not yet taken | none |
| `bastion-server` | `https://github.com/SEMOSS/Monolith.git` | upstream `dev` at `1f0d70a3` (2026-11-16), 17 commits past `v6.0.0`, merged 2026-11-17 (bastion-server!19) | `v6.0.0` = `e6e5ce61`, merged 2026-11-05 (bastion-server!13) |
| `bastion-engine` | `https://github.com/SEMOSS/Semoss.git` | upstream `dev` at `8a0563bd62` (2026-11-16), 67 commits past `v6.0.0`, merged 2026-11-17 (bastion-engine!92) | `v6.0.0` = `dc3976e3fe`, merged 2026-11-05 (bastion-engine!73) |

The 2026-11-17 merges took unreleased upstream `dev`, "not a release as this strategy intends"; the team decided on 2026-11-18 to keep them (`docs/fork/FORK_STRATEGY.md:62`). Verified locally: `bccb037a1`, `e6e5ce61`, `1f0d70a3`, `dc3976e3fe` and `8a0563bd62` all exist, `8a0563bd62` and `1f0d70a3` are ancestors of the respective `dev` heads, and `git rev-list --count` gives exactly 67 (`dc3976e3fe..8a0563bd62`) and 17 (`e6e5ce61..1f0d70a3`). `5e202bdba` (client `v6.0.0`) is absent from the local client clone, consistent with "not yet taken".

### 5.1.5 Upstream client packages folded into `bastion-client`

Bastion builds one client app. Two upstream sibling packages were folded into it, which means their upstream changes **no longer arrive by merge** and must be ported by hand (`docs/fork/FORK_STRATEGY.md:70-77`):

| Upstream package | Now lives in `bastion-client` | Standalone app | Issue |
|---|---|---|---|
| `packages/terminal` (`@semoss/terminal`) | `packages/client/src/components/terminal/` (the Pixel REPL behind the engine, project and workspace terminal panels) | Dropped; the base image still serves `packages/terminal/dist/` but nothing links to it | bastion-client#16 |
| `packages/playground` | `packages/client` (Cowork) | Dropped; bastion-dev still serves a frozen build from `~/build/playground-dist` | bastion-client#12 |

When taking `semoss-ui`, diff upstream `packages/terminal/src/components/{terminal-console,terminal-console-panel,terminal}/`, `types.ts` and `utility/{pixel,resizable}.ts` against the new location (`docs/fork/FORK_STRATEGY.md:77`). Verified: `packages/client/src/components/terminal/` exists in `bastion-client`, and neither `packages/terminal` nor `packages/playground` is tracked any more. The current client workspace packages are `auditlog`, `browser-automation`, `chrome-extension`, `cli`, `client`, `desktop`, `enterprise-usage` and `vscode-extension` (from `git ls-files` of `packages/*/package.json`).

Feature decisions apply across every surface: "Hiding a UI entry point does not make a feature unavailable" (`docs/fork/FORK_STRATEGY.md:66`). A feature removed in the client may still be reachable through the server or engine API.

## 5.2 Repositories, remotes and naming

### 5.2.1 Names in use

The same repository goes by several names depending on where you look. Search for all of them.

| Product name (GitLab) | Upstream name (GitHub) | Default checkout dir in `deploy-bastion-dev.sh` | Local clone in this workspace | Integration branch (practice) |
|---|---|---|---|---|
| `bastion-engine` | `Semoss` | `<workspace>/Semoss` (`support-scripts/deploy-bastion-dev.sh:18`) | `C:\Bastion\bastion-engine` | `dev` |
| `bastion-server` | `Monolith` | `<workspace>/Monolith` (`support-scripts/deploy-bastion-dev.sh:19`) | `C:\Bastion\bastion-server` | `dev` |
| `bastion-client` | `semoss-ui` | `<workspace>/bastion-client-shell` (`support-scripts/deploy-bastion-dev.sh:20`) | `C:\Bastion\bastion-client` | `main` |
| `bastion-support` | none | the script's own repo (`support-scripts/deploy-bastion-dev.sh:39`) | `C:\Bastion\bastion-support` | `main` |

The client package is still named `@semoss/client` and the root package `semoss` (`bastion-client/packages/client/package.json`, `bastion-client/package.json`). The deploy script checks the built page title is `Bastion` precisely because a stale `semoss-ui` clone "shares the remote and package name" and once reached bastion-dev, on 2026-09-23 (`docs/reference/DEPLOYING_BASTION_DEV.md:99`).

### 5.2.2 Documented remote convention

The runbook and script assume, in the engine and server clones, two remotes:

| Remote | Points to | Evidence |
|---|---|---|
| `gitlab` | GitLab `thoriva/bastion/<repo>` | default refs `gitlab/dev` and `gitlab/main` (`support-scripts/deploy-bastion-dev.sh:21-23`, `docs/reference/DEPLOYING_BASTION_DEV.md:50-52`) |
| `origin` | GitHub upstream SEMOSS | `UPSTREAM_REF=origin/dev`, "upstream SEMOSS, same remote name in engine and server" (`support-scripts/deploy-bastion-dev.sh:24`, `docs/reference/DEPLOYING_BASTION_DEV.md:53`); "Upstream is the GitHub remote's `dev` in local clones" (`docs/fork/BRANCH_STRATEGY.md:78`) |

For `bastion-support` itself the script uses `origin` = GitLab (`support-scripts/deploy-bastion-dev.sh:40-41`), the opposite meaning of `origin`. The deployment record also mentions a `fork` remote in an operator's `Semoss` clone, whose deletion broke a preflight on 2026-11-18 (`docs/reference/DEPLOYING_BASTION_DEV.md:208`). No document explains how to set the remotes up; onboarding covers GitLab access and tokens only (`docs/DEVELOPER_ONBOARDING.md:16-41`). Section 5.7 compares this with the actual clones.

## 5.3 Branch model per repository

### 5.3.1 Target model: tracking forks (`bastion-server`, `bastion-engine`)

From `docs/fork/BRANCH_STRATEGY.md:18-27`:

| Ref | Purpose | Push access |
|---|---|---|
| `main` | Default branch, Bastion's integrated code | No direct pushes; MRs merged by Maintainers |
| `upstream` | Continuously synced mirror of the upstream branch | Upstream sync job only |
| `fork-point/<short-sha>` tag | Marks the approved fork point, never moved | Maintainers |
| feature branches and `sync/<upstream-ref>` branches | Day-to-day work and upstream intake | Developers |

How the model is meant to work: `main` and `upstream` both start at the fork point. Because `upstream` advances only by sync, `git log main..upstream` lists upstream changes not yet taken, and `git log upstream..main` lists Bastion's divergence; a growing `upstream..main` is "a signal to investigate" (`docs/fork/BRANCH_STRATEGY.md:25`). Sync branches are named after the upstream tag or commit evaluated, for example `sync/Monolith-v2.9.0` (`docs/fork/BRANCH_STRATEGY.md:27`).

Reconciliation rules (`docs/fork/BRANCH_STRATEGY.md:33-36`):

- a sync is a curated subset of upstream commits, not a wholesale merge;
- sync branches merge into `main` with **merge commits, never squashed or rebased**, because new SHAs would make `main..upstream` keep listing taken commits;
- the Developer who owns the sync branch resolves conflicts before opening the MR; a Maintainer reviews and merges;
- known limitation: nothing distinguishes an unreviewed upstream commit from a reviewed-and-rejected one.

### 5.3.2 Target model: hard fork (`bastion-client`)

From `docs/fork/BRANCH_STRATEGY.md:40-54`:

| Ref | Purpose | Push access |
|---|---|---|
| `main` | Default branch, Bastion's integrated code | No direct pushes; MRs merged by Maintainers |
| `fork-point/<short-sha>` tag | Approved fork point, never moved | Maintainers |
| `sync/<upstream-ref>` branches | Staging branch for evaluating one upstream release, for example `sync/semoss-ui-v4.2.0` | Developers |
| feature branches | Day-to-day work | Developers |

There is no `upstream` branch, because mirroring upstream for a deliberately divergent client "produces no actionable signal" (`docs/fork/BRANCH_STRATEGY.md:47`). Worth-taking changes are ported from the sync branch to `main` in an ordinary MR, by cherry-pick or by reimplementation (`docs/fork/BRANCH_STRATEGY.md:53`).

### 5.3.3 Protection and access (all repos)

From `docs/fork/BRANCH_STRATEGY.md:58-71`:

- `main`: force push disabled, pipelines must succeed before merge, review and approval required (rule configuration still to be defined by Ragesh).
- **Feature branches are squash-merged**, one commit per feature; sync branches are not.
- `upstream`: force push disabled; a non-fast-forward sync means upstream rewrote history and must be investigated.
- One `fork-point` tag per repo, cut once; re-baselining is not defined.
- No revert or hotfix process is defined.
- Feature-branch naming is still "to define"; post-merge cleanup is GitLab's "Delete source branch when merge request is accepted" as the project default.

### 5.3.4 Current practice

The strategy admits the repos don't follow it yet (as of 2026-11-12, `docs/fork/BRANCH_STRATEGY.md:75-82`). Git confirms each point:

| Target | Practice | Evidence |
|---|---|---|
| Integrate on `main` | `bastion-server` and `bastion-engine` integrate on `dev`, the GitLab default branch | `docs/fork/BRANCH_STRATEGY.md:77`; local `origin/HEAD -> origin/dev` in both clones |
| `upstream` branch and `fork-point/*` tag | None exist | `docs/fork/BRANCH_STRATEGY.md:78`; `git branch -a` and `git tag --list` show neither (0 tags in all four clones) |
| `sync/<upstream-ref>` branches | `merge/semoss-v6.0.0`, `merge/monolith-v6.0.0` (6.0.0 intake), then `merge/semoss-2026-11-17`, `merge/monolith-2026-11-17` (named by date because they took upstream `dev`) | `docs/fork/BRANCH_STRATEGY.md:79-80`; engine `24a628ca1`, `7084efb72`; server `394e58aa`, `cfa65b03` |
| Feature branches squash-merged | Not squashed: on 2026-11-11 the engine had 162 commits from 84 MRs | `docs/fork/BRANCH_STRATEGY.md:81`; `git rev-list --no-merges --count dc3976e3fe..c414526df` = 162 |
| Client integrates on `main` | Yes; client `dev` stays at `bccb037a1` | `docs/fork/BRANCH_STRATEGY.md:82`; local `origin/dev` = `bccb037a1` = `merge-base main origin/dev` |
| No direct pushes to the integration branch | Engine `dev` tip has two non-merge commits on the first-parent line (`4b710e5e1`, `518a6a719`, authored 2026-11-14, committed 2026-11-18 by Matthew Keating), which cancel out (`git diff 7084efb72 518a6a719` is empty). Client `main` has a run of non-merge first-parent commits (for example `d2577b4e5`, `df6a8402d`, `d392ed02f`, 2026-11-16 to 17) | `git log --first-parent` in both clones; whether these were direct pushes or fast-forward MR merges cannot be told from git alone |
| No hotfix process | An ad hoc branch `hotfix/app-tab-refresh-on-3f8f7655c` (`a7fb56033`) was deployed to bastion-dev on 2026-11-18 and deleted afterwards | `docs/reference/DEPLOYING_BASTION_DEV.md:202-206` |

### 5.3.5 Branch naming observed in history

No naming convention is defined (`docs/fork/BRANCH_STRATEGY.md:70`), but the MR merge commits show a de facto Conventional-Commits-style prefix, matching the commit-message rule in `AGENTS.md:5`. Counts are the first word before `/` in `Merge branch '<name>'` subjects on the first-parent line (all history, so they include upstream's own merges in the client):

| Repo | Prefixes seen (count) | Examples |
|---|---|---|
| `bastion-engine` | `fix` 48, `feat` 36, `merge` 2, `revert` 1, `chore` 1, early unprefixed `guardrail-catalog-and-model-key` | `fix/desktop-turn-framing`, `feat/platform-roles`, `merge/semoss-2026-11-17` |
| `bastion-server` | `fix` 7, `feat` 7, `bastion` 2, `merge` 2 | `bastion/initial-admin-bootstrap` (first Bastion MR, `1b420a6e`, 2026-09-14), `fix/portal-check-without-csrf` |
| `bastion-client` | `feat` 99, `fix` 85, `shell-converge` 15, `refactor` 11, `docs` 10, `chore` 6, `test` 3, `perf` 2, issue-numbered branches such as `fix/78-placeholder-model-id` | remote branches also include `worktree-*`, `ts-*` and nested `feat/ui-layout-refactor/04-title-bar-create-button-v5` |

Merged branches mostly disappear from the remote (only `origin/fix/s3-vectors-nonfilterable-content` and `origin/fix/profile-pat-password` remain in engine and server), consistent with the "delete source branch" default; the client keeps 22 non-default remote branches.

### 5.3.6 Merge versus squash, and why it matters for the overlay deploy

The strategy's reason for merge commits on syncs is bookkeeping (`main..upstream`). The runbook adds a harder, operational reason: "Use merge commits, not squashes, because the script finds Bastion's files from upstream's history" (`docs/reference/DEPLOYING_BASTION_DEV.md:171`).

How the script does it:

1. For each of engine and server it computes `base=$(git merge-base "$UPSTREAM_REF" "$ref")` (`support-scripts/deploy-bastion-dev.sh:62`).
2. Any file deleted between `base` and `ref` under `src` stops the deploy, because an overlay can't remove a class from the image (`support-scripts/deploy-bastion-dev.sh:63-64`).
3. Every added, modified or renamed `src/*.java` between `base` and `ref` is archived from the ref and compiled (`support-scripts/deploy-bastion-dev.sh:65-68`).
4. The engine's `py/`, `meta/` and `project/` overlay uses the same merge base, with `--no-renames` so a rename shows as a delete plus an add (`support-scripts/deploy-bastion-dev.sh:76-80`).
5. For each modified engine file it hashes the upstream copy at the merge base; on the instance the base image must still hold exactly that copy (`support-scripts/deploy-bastion-dev.sh:84-89`).

```mermaid
flowchart TD
  A["Upstream sync lands on dev"] --> B{"How was it merged?"}
  B -->|"merge commit"| C["Upstream commits become ancestors of dev"]
  B -->|"squash or rebase"| D["Upstream content arrives under new SHAs"]
  C --> E["merge-base of UPSTREAM_REF and dev moves to the synced upstream commit"]
  D --> F["merge-base stays at the old upstream point"]
  E --> G["Diff contains only Bastion's own files"]
  F --> H["Diff contains Bastion's files plus every upstream change since the old point"]
  G --> I["Overlay compiles against a matching base image"]
  H --> J["Deleted upstream files trip the delete check, and upstream code is pushed over the image as if it were Bastion's"]
```

So squashing a **sync** corrupts the deploy diff. Squashing a **feature** branch (the target rule) is harmless to the overlay because it does not move the merge base; it only affects history readability.

The same mechanism explains the base-image rule: "The overlay only works while engine and server `dev`'s merge base with upstream is the commit the `FROM` image was built from" (`docs/reference/DEPLOYING_BASTION_DEV.md:168`). Merging new upstream into `dev` moves the merge base; the image must move with it (section 5.4.5).

### 5.3.7 History as a picture (engine; the server is the same shape)

```mermaid
%%{init: {"gitGraph": {"mainBranchName": "upstream"}}}%%
gitGraph
  commit id: "upstream before fork"
  branch dev
  checkout dev
  commit id: "Bastion MRs Sep to Oct"
  branch feature
  checkout feature
  commit id: "feature commits"
  checkout dev
  merge feature id: "MR merge commit"
  checkout upstream
  commit id: "dc3976e3fe" tag: "v6.0.0"
  checkout dev
  branch mergev6
  checkout mergev6
  merge upstream id: "2723bb49b"
  commit id: "review fixes in !73"
  checkout dev
  merge mergev6 id: "24a628ca1"
  commit id: "MRs to 9e659bcab"
  checkout upstream
  commit id: "8a0563bd62 upstream dev"
  checkout dev
  branch merge1117
  checkout merge1117
  merge upstream id: "a55de60ea"
  checkout dev
  merge merge1117 id: "7084efb72"
  commit id: "4b710e5e1"
  commit id: "518a6a719 revert"
```

`mergev6` stands for `merge/semoss-v6.0.0` and `merge1117` for `merge/semoss-2026-11-17` (gitGraph names can't contain slashes). Commit IDs are real engine SHAs: `2723bb49b` "Merge SEMOSS v6.0.0 (dc3976e3fe) into dev" (2026-11-04), `24a628ca1` the MR merge (2026-11-05), `a55de60ea` "Merge SEMOSS dev (8a0563bd62) into dev" and `7084efb72` the MR merge (2026-11-17, Maher Khalil). bastion-dev runs `9e659bcab3`, the first parent of `7084efb72` (`docs/reference/DEPLOYING_BASTION_DEV.md:179`).

## 5.4 How upstream changes are merged in

### 5.4.1 Two procedures exist

| | Target (`docs/fork/BRANCH_STRATEGY.md`) | Practice (`docs/reference/DEPLOYING_BASTION_DEV.md` "Moving the base image") |
|---|---|---|
| What is taken | One upstream release tag, curated subset | The exact upstream commits the next base image was built from |
| Branch | `sync/<upstream-ref>` | `merge/<upstream>-<version or date>` |
| Target branch | `main` | `dev` |
| Merge style | Merge commit | Merge commit |
| Trigger | Every upstream major, minor or patch release | Moving `FROM` to a newer image |

The runbook procedure is the one actually used, and it binds intake to the base image because the overlay requires them to match.

### 5.4.2 Tracking forks, step by step (as practised)

From `docs/reference/DEPLOYING_BASTION_DEV.md:166-175`, with the git commands that the 2026-11 merges show:

1. **Find the image's upstream commits.** A release image is built from `v<version>` in each repo. For a snapshot image, read `build.date` from `META-INF/maven/org.semoss/semoss/pom.properties` inside the image's `semoss-*.jar`; the engine commit is the last upstream `dev` commit before that time (confirm its new classes are in the jar), and the server commit is the last `Monolith` upstream `dev` commit before the same time (`docs/reference/DEPLOYING_BASTION_DEV.md:170`).
2. **Create a merge branch from `dev`** named for the intake, for example `merge/semoss-v6.0.0` or `merge/semoss-2026-11-17` (`docs/fork/BRANCH_STRATEGY.md:79-80`).
3. **Merge exactly those commits** with a merge commit, reconciling Bastion's changes with upstream's. Check the engine's `py/` overlay against the image's Python version (`docs/reference/DEPLOYING_BASTION_DEV.md:171`). The real merge commits record their conflict resolution "by area" in the message body: for example engine `a55de60ea` lists guardrails, engine proxy, access requests, security utils, admin, reactor definitions, masking, zip, line endings, `meta/model.json`, `pom.xml` and tests, and server `148a3538` lists `MonolithApplication`, `EngineRouteResource`, `ResourceUtility`/`NoUserExistsFilter`, `AdminUserAuthorizationResource`, `ProjectAuthorizationResource`, `FileUploader`, tests and `pom.xml` (git: `git log -1 --format=%B a55de60ea` and `148a3538`). Copy that practice.
4. **Push the branch.** GitLab's **Reject unverified users** push rule refuses the push because the branch carries commits by upstream committers, so an Owner must turn that rule off on `bastion-engine` and `bastion-server` for the push (`docs/reference/DEPLOYING_BASTION_DEV.md:171`). Turn it back on afterwards (the runbook implies "for the push"; it doesn't state the re-enable step explicitly).
5. **Open an MR into `dev`** and merge it with a merge commit, never a squash (`docs/fork/BRANCH_STRATEGY.md:34`, `docs/reference/DEPLOYING_BASTION_DEV.md:171`). The 6.0.0 merge MR (!73) also collected review fixes before merging (`docs/reference/BASTION_CHANGES_VS_V6.md:181-195`).
6. **Back up bastion-dev with `semoss` stopped**: EBS snapshot of the root volume, `docker exec postgres pg_dumpall -U myuser`, and a tar of each `semoss_*` volume, then start `semoss` again. Newer SEMOSS may migrate system databases at startup, which the printed rollback doesn't undo (`docs/reference/DEPLOYING_BASTION_DEV.md:172`).
7. **Deploy with `BASE_IMAGE=<image>`.** The compile and both overlay checks run against that image before anything changes; the script then sets `FROM` (`docs/reference/DEPLOYING_BASTION_DEV.md:173`).

Quay prunes old snapshot tags, so the script keeps each base image tagged on the instance (`docs/reference/DEPLOYING_BASTION_DEV.md:175`).

```mermaid
flowchart TD
  S1["Pick target image: release tag or snapshot"] --> S2["Find upstream engine and server commits it was built from"]
  S2 --> S3["Branch merge/... from dev"]
  S3 --> S4["git merge the exact upstream commit, resolve conflicts by area"]
  S4 --> S5{"Push accepted?"}
  S5 -->|"no: Reject unverified users"| S6["Owner disables the push rule on engine and server"]
  S6 --> S7["Push the branch"]
  S5 -->|"yes"| S7
  S7 --> S8["MR into dev, review, merge commit not squash"]
  S8 --> S9["Back up bastion-dev with semoss stopped"]
  S9 --> S10["deploy-bastion-dev.sh with BASE_IMAGE set"]
  S10 --> S11{"Compile and overlay checks pass?"}
  S11 -->|"no"| S12["Nothing changed on the instance, fix on dev and retry"]
  S11 -->|"yes"| S13["FROM moved, overlay deployed, record in DEPLOYED.log"]
```

### 5.4.3 Hard fork (`bastion-client`) intake

Target procedure (`docs/fork/BRANCH_STRATEGY.md:47-54`):

1. Cut `sync/semoss-ui-<version>` from the upstream tag.
2. Evaluate the release against Bastion's scope (`docs/fork/FORK_STRATEGY.md:43`).
3. Port worth-taking changes into `main` by MR, by cherry-pick or reimplementation.
4. Port `packages/terminal` changes by hand into `packages/client/src/components/terminal/` (`docs/fork/FORK_STRATEGY.md:77`).

Practice: no client intake has happened since the fork; the client base is still `bccb037a1` and `v6.0.0` is "not yet taken" (`docs/fork/FORK_STRATEGY.md:58`). The client did take a compatibility MR, `fix/semoss-2026-11-17-compat` (`961dd4573`, 2026-11-17), when engine and server took upstream `dev`. Historical client merges such as "Merge branch 'dev' of github.com:SEMOSS/semoss-ui into dev" (`2e1d062b6`, 2026-09-01) are upstream's own, before the fork.

### 5.4.4 What the 2026-11-17 intake did to Bastion's changes

The intake was not neutral. The merge commit `a55de60ea` states that several Bastion features were **replaced by upstream's versions** (git: `git log -1 --format=%B a55de60ea`):

- Guardrails: upstream's fail-closed `JUDGE_ERROR_VERDICT`, Python timeouts (`TIMEOUT_SECONDS`), `BLOCK`/`PASS` only, `CATALOG_NAME` with `MODEL_NAME` as the HuggingFace repository. "Bastion's timeout plumbing, legacy decision words, HF_MODEL_NAME, UpdateGuardrailModel, GUARDRAIL_DEPTH and skipToolResults are removed. The guardrail config version lock and judgeModelIdOf stay."
- Access requests: upstream's `GetMy` and `WithdrawMy{Engine,Project}AccessRequest` replace `MyAccessRequest` and `WithdrawAccessRequest`.
- Security utils: Bastion's platform roles stay in place of upstream's publisher flag; anonymous users are gone.
- Upstream already carried Bastion's fixes for `SemossDate`, `EngineUtility`, cloud storage, the AWS function engines, Python sockets and the `DAY` alias.

Confirmed in the tree: at `dev` HEAD, `UpdateGuardrailModelReactor.java`, `MyAccessRequestReactor.java`, `WithdrawAccessRequestReactor.java` and `SecurityAccessRequestUtils.java` no longer exist (they do at `9e659bcab`); `HF_MODEL_NAME`, `skipToolResults`, `GUARDRAIL_DEPTH` and `FAIL_OPEN` have no matches under `src` at HEAD; upstream's `WithdrawMyEngineAccessRequestReactor.java`, `WithdrawMyProjectAccessRequestReactor.java`, `GetMyEngineAccessRequestReactor.java` and `GetMyProjectAccessRequestReactor.java` exist. `docs/reference/BASTION_CHANGES_VS_V6.md:11` warns that the comparison predates this merge; section 5.6.9 lists the catalogue entries it invalidates.

### 5.4.5 `dev` is ahead of the base image (since 2026-11-17)

Because of the merge above, `dev` no longer matches the 6.0.0 image:

- bastion-dev runs 6.0.0 with engine `9e659bcab3` and server `1f818202`, the first parents of the merges; against 6.0.0, `dev` fails to compile with 583 errors on upstream classes such as `InternalUtility` (`docs/reference/DEPLOYING_BASTION_DEV.md:179`).
- On 2026-11-18 the team kept the merges, so the next server and engine deployment needs a matching image (`docs/reference/DEPLOYING_BASTION_DEV.md:181`): either the nightly `quay.io/semoss/semoss-dev:6.1.0-SNAPSHOT-ubuntu22-2026-11-17` (pinned by digest in the runbook; engine `build.date` 2026-11-16 21:30:05 UTC; same Tomcat, Java, Python and H2 as 6.0.0; `dev` compiles and passes both overlay checks; already tagged on the instance), or the 6.1.0 release image once upstream releases it, after merging its tags (`docs/reference/DEPLOYING_BASTION_DEV.md:183-184`).
- Until then deploy only the client, or pin `ENGINE_REF=9e659bcab3 SERVER_REF=1f818202` (`docs/reference/DEPLOYING_BASTION_DEV.md:186`).

Local check: server `dev` is still exactly `cfa65b03` (no commits after the merge); engine `dev` is `518a6a719`, two net-zero commits past `7084efb72`.

## 5.5 Release strategy

### 5.5.1 Versioning

- **One coordinated product version** across `bastion-client`, `bastion-server` and `bastion-engine`; each repo gets the same tag (`docs/reference/RELEASE_STRATEGY.md:11`).
- **Semantic Versioning**: major = incompatible, minor = backward-compatible functionality, patch = backward-compatible fixes. Before `1.0.0`, public interfaces may change incompatibly between minors (`docs/reference/RELEASE_STRATEGY.md:15-21`).
- **Labels**: manifests and APIs carry the bare version (`0.1.0-beta.1`); git tags and human-facing labels add `v` (`v0.1.0-beta.1`) (`docs/reference/RELEASE_STRATEGY.md:52`).

### 5.5.2 Lifecycle

| Stage | Version form | Meaning |
|---|---|---|
| Pre-alpha | `0.1.0-alpha.0.N` | Active integration; unstable, internal use |
| Alpha | `0.1.0-alpha.N` | Usable but feature-incomplete |
| Beta | `0.1.0-beta.N` | Feature-complete; testing and stabilisation remain |
| Release candidate | `0.1.0-rc.N` | Production candidate; only release-blocking fixes |
| Final | `0.1.0` | Approved for production |

Source: `docs/reference/RELEASE_STRATEGY.md:27-33`. Counters start at 1, a new stage restarts at 1, a new target version restarts the lifecycle, and stages may be skipped (`docs/reference/RELEASE_STRATEGY.md:25`, `:35`). The illustrative sequence is `0.1.0-alpha.0.1`, `0.1.0-alpha.0.2`, `0.1.0-alpha.1`, `0.1.0-alpha.2`, `0.1.0-beta.1`, `0.1.0-beta.2`, `0.1.0-rc.1`, `0.1.0` (`docs/reference/RELEASE_STRATEGY.md:39-48`).

```mermaid
stateDiagram-v2
  [*] --> PreAlpha
  PreAlpha --> PreAlpha : next 0.1.0-alpha.0.N
  PreAlpha --> Alpha
  Alpha --> Alpha : next 0.1.0-alpha.N
  Alpha --> Beta
  Beta --> Beta : next 0.1.0-beta.N
  Beta --> RC
  RC --> RC : next 0.1.0-rc.N
  RC --> Final
  PreAlpha --> Beta : stage skipped
  Alpha --> RC : stage skipped
  Final --> [*]
  PreAlpha : 0.1.0-alpha.0.N, internal
  Alpha : 0.1.0-alpha.N, feature-incomplete
  Beta : 0.1.0-beta.N, feature-complete
  RC : 0.1.0-rc.N, blocking fixes only
  Final : 0.1.0, production
```

### 5.5.3 Status and what exists today

- No release has been cut; as of 2026-11-12 none of the three product repos has a tag on GitLab (`docs/reference/RELEASE_STRATEGY.md:56`). Locally, all four clones have zero tags (`git tag --list`), so even upstream tags such as `v6.0.0` are not present locally.
- Manifest versions don't carry a Bastion version: engine and server `pom.xml` use `<version>${ci.version}</version>` with `ci.version` `0.0.1-SNAPSHOT` (`bastion-engine/pom.xml:9`, `:33`; `bastion-server/pom.xml:9`, `:34`); the client root `package.json` and `packages/client/package.json` have no `version` field.
- The client's GitLab pipeline already understands tags: `VERSION="${CI_COMMIT_TAG:-${CI_COMMIT_REF_SLUG}-${CI_COMMIT_SHORT_SHA}}"` and it uploads `bastion-client-${VERSION}.tar.gz` to the project's generic package registry on the default branch or a tag (`bastion-client/.gitlab-ci.yml:202`, `:210`, `:221-231`). But nothing starts automatically: only web-triggered or scheduled pipelines run (`bastion-client/.gitlab-ci.yml:12-22`). The engine and server carry only upstream's `.github/workflows/*`, which GitLab does not run.
- The version a user sees is upstream's: the About dialog's version and build time come from the base image (`docs/reference/DEPLOYING_BASTION_DEV.md:168`), and after the 2026-11-18 deploy `/api/config` reported `6.0.0` (`docs/reference/DEPLOYING_BASTION_DEV.md:210`).

### 5.5.4 Environments

Only one environment is documented: **bastion-dev**, deployed from an operator's workstation with `support-scripts/deploy-bastion-dev.sh`; "There is no CI/CD" (`docs/reference/DEPLOYING_BASTION_DEV.md:194`). The deployed refs are client `gitlab/main`, server `gitlab/dev`, engine `gitlab/dev` (`docs/reference/DEPLOYING_BASTION_DEV.md:19-23`), and "Merging an MR doesn't deploy it; someone has to run the script" (`docs/reference/DEPLOYING_BASTION_DEV.md:25`). The deployed SHAs are recorded in `~/build/DEPLOYED.log` on the instance (`docs/reference/DEPLOYING_BASTION_DEV.md:64`). The release strategy names no staging or production environment and doesn't map lifecycle stages to environments.

## 5.6 Catalogue of Bastion's changes vs SEMOSS 6.0.0

All of this section comes from `docs/reference/BASTION_CHANGES_VS_V6.md` unless marked otherwise. MR numbers are GitLab merge requests in the named repo. "Why" gives the reason the document states or the problem it describes; "Not stated" means the document gives none.

### 5.6.1 Scope and size

The comparison was made on 2026-11-11: GitLab `dev` against upstream `v6.0.0`, after both repos merged `v6.0.0` on 2026-11-05, so everything listed is Bastion's own work, and every commit came through an MR (`docs/reference/BASTION_CHANGES_VS_V6.md:9`). It predates the 2026-11-17 upstream `dev` merges (`docs/reference/BASTION_CHANGES_VS_V6.md:11`). bastion-client is not part of it (`docs/reference/BASTION_CHANGES_VS_V6.md:245`).

| | bastion-server | bastion-engine |
|---|---|---|
| GitHub upstream | `SEMOSS/Monolith` | `SEMOSS/Semoss` |
| Upstream base | `v6.0.0` = `e6e5ce61` (2026-10-31) | `v6.0.0` = `dc3976e3` (2026-11-01) |
| GitLab `dev` compared | `394e58aa` (2026-11-05) | `c414526d` (2026-11-11) |
| MRs merged | 12 plus the v6 merge | 84 plus the v6 merge |
| Commits excluding merges | 23 | 162 |
| Source files changed / added | 17 / 6 | 111 / 32 |
| Source lines | +1,834 / −208 | +8,927 / −1,270 |
| Built app files (portal bundles) | none | 156 files, 148 new |
| Test files changed / added | 0 / 10 | 28 / 80 |
| Test lines | +1,495 | +12,052 / −146 |

Source: `docs/reference/BASTION_CHANGES_VS_V6.md:13-26`. Verified locally: 13 server and 85 engine MR merges on the first-parent line up to those SHAs (12 + 1 and 84 + 1), 23 and 162 non-merge commits.

### 5.6.2 Behaviour that now differs from 6.0.0

| Area | What differs | Repo | MRs |
|---|---|---|---|
| Store | A CODE app is not listed until its owner publishes it; System section shows platform apps only (no skills, MCP tools, agents or templates) | engine | !70, !75, !76, !77 |
| App builds | `BuildApp` builds a private preview; `BuildAndPublishApp` = `BuildApp` + `PublishProject` | engine | !70 |
| Agent runs | A run without a project (Cowork) loses `BashCommand`, `ExecuteNodeCode`, `ExecutePythonCode` and the `git_commit` hook; `claude_code` and Copilot harnesses refused; runtime callers like `BuildPptx` can't run an excluded tool | engine | !59, !73 |
| Automations | Can't be started or resumed from a run bound to an App Studio app; cancel and stop still work | engine | !73 |
| `RunAgent` | Running against a project needs edit access | engine | !49 |
| Guardrails | Judge error, timeout or unreadable `pipeline.json` blocks the call; `FAIL_OPEN=true` in the SMSS opts a prompt guardrail out | engine | !26, !29 |
| Tool results | Input guardrails screen tool results by default; v6's tool-continuation skip only when every tool result came from a platform-run tool | engine | !36, !73 |
| Prompt Injection | Guardrails saved with older words (`ALLOW`, `SAFE`) still load; v6 accepts only `BLOCK`/`PASS` | engine | !73 |
| Asset deletes | Empty file list throws unless `deleteAll=true` | engine | !27 |
| Sharing | Dependencies always get read-only; propagate endpoints need project edit access; refused share returns 403 | server, engine | server !4, !13; engine !9 |

Source: `docs/reference/BASTION_CHANGES_VS_V6.md:28-39`.

### 5.6.3 bastion-server changes

| Area | What changed | Files / classes | Why (as documented) | MR |
|---|---|---|---|---|
| First-run setup | `POST auth/createInitialAdmin` creates a working native admin on an empty server; config response adds `setupRequired` | `src/prerna/auth/SecurityBootstrapUtils.java` (verified) | Upstream's flow creates an admin nobody can log in to | !1 |
| Sign-in | `POST /auth/user/verifyPassword`; Profile re-checks password before showing an access key; 5 attempts per account per 5 minutes | `src/prerna/semoss/web/services/local/auth/PasswordVerificationResource.java:79` (verified) | Re-check the password before an access key is shown | !7 |
| Sharing | `propagateProjectDependencyPermissions` supports `dryRun`, needs project edit, always grants read-only; admin version; `propagateDependencies` on `approveProjectUserAccessRequest` | `ProjectAuthorizationResource` | Not stated | !4 |
| Sharing | Endpoints moved onto the engine's `ProjectDependencyPropagation` | engine `src/prerna/auth/utils/ProjectDependencyPropagation.java` (verified) | Bastion-owned class after an outage (see engine !10) | !5 |
| Sharing | Router model sharing: `propagateEngineDependencyPermissions`, `...GroupPermissions`, `...PermissionsToMembers`, each with admin version | engine `EngineDependencyPropagation` (verified) | Share the models behind a router | !9 |
| Engine settings | Editing `ENGINE_DISPLAY_NAME` in the SMSS editor updates catalog, sidebar and header | `EngineRouteResource` | Not stated | !2 |
| Engine settings | `updateSmssFile` takes `expectedVersion`, returns 409 if settings changed since opened | `EngineRouteResource`, engine `SmssVersion` | Refuse a save over settings changed since they were opened | !6 |
| Engine lists | `getEngines` forwards `engineSubtypes` and `excludeEngineSubtypes` | | Not stated | !8 |
| Agents | A2A agent card reads `skill_id` from `CONFIG_JSON.skills[]` | `A2AResource` | Attached skills showed a placeholder | !3 |
| App portals | `POST /api/app/portal`, `PortalGrants`, `PortalHostFilter`; with `PORTAL_ORIGIN` set, apps run on a separate host with a one-user, one-app token for a short endpoint list; token at most 12 h, ticket single-use within 60 s | `src/prerna/web/conf/PortalGrants.java:66`, `src/prerna/web/conf/PortalHostFilter.java`, `src/prerna/semoss/web/services/local/AppPortalResource.java` (verified) | Run apps on a separate host with narrowly scoped tokens | !10 |
| App portals | CSRF filter partly rewritten without anonymous classes | CSRF filter | The bastion-dev overlay check rejected anonymous classes | !11 |
| App portals | Editor-only preview: `preview=true` on `/api/app/portal`, served from `/public_home/<id>/preview/`; viewers get 403 | `AppPortalResource` | Editors preview an app before publishing | !12 |
| Build | JUnit, Mockito and Surefire test setup | `pom.xml` | Upstream server has no test source set | !7 |
| v6 merge | Propagate endpoints read per-user `usageLimit` JSON like v6's grant endpoints | | v6 removed per-grant limit fields | !13 |
| v6 merge | Sharing refusals return 403 (bad session still 401) | | Match v6's respond helpers | !13 |
| v6 merge | Tests use a real signed-in user; accidentally committed `.build/` removed | | Not stated | !13 |
| After comparison | Portal host check runs without the CSRF filter | | Base image leaves the CSRF filter commented out, so `PORTAL_ORIGIN` failed on bastion-dev | !14 |
| After comparison | Apps on the portal host can call `isAdminUser` | | Not stated | !15 |

Sources: `docs/reference/BASTION_CHANGES_VS_V6.md:41-78`, `:216-217`. `PORTAL_ORIGIN` needs server `f97db5b8` or later, otherwise every app portal returns 403 (`docs/reference/DEPLOYING_BASTION_DEV.md:193`); `f97db5b8` exists locally ("fix(portal): run the portal check without the CSRF filter", 2026-11-12).

### 5.6.4 bastion-engine changes: guardrails

| Area | What changed | Files / classes | Why | MR |
|---|---|---|---|---|
| Setup | HuggingFace model stored in its own `HF_MODEL_NAME` key | `AbstractGuardrailReactorFunctionEngine`, `UploadEngineReactor` (commit `2d3d8bed0`) | GLiNER and Prompt Injection tried to load their catalog name | !1, !2 |
| Setup | Prompt Injection guardrail in the catalog; `UpdateGuardrailModel` repairs an existing guardrail | `UpdateGuardrailModelReactor` (added by `2d3d8bed0`, removed 2026-11-17) | Repair an existing guardrail | !2 |
| Setup | `UploadEngine` honours `engineTypes`, so a model zip on the guardrail page is refused | `src/prerna/reactor/engine/UploadEngineReactor.java` | A model zip could be uploaded on the guardrail page | !2 |
| Setup | GLiNER masking leak on overlapping spans fixed; guardrail no longer recurses through the engine it guards | | Masking leak, recursion | !2 |
| Setup | `ListDownloadedModels` lists the server's HuggingFace cache | `src/prerna/reactor/guardrail/ListDownloadedModelsReactor.java` (verified) | Not stated | !3 |
| Setup | `ListUnattachableGuardrails` reports guardrails that would judge with the model they guard | `src/prerna/reactor/model/ListUnattachableGuardrailsReactor.java` (verified) | A guardrail would judge with the model it guards | !5 |
| Setup | `*` rule no longer screens lifecycle calls such as `close()` | | Not stated | !6 |
| Setup | Guardrail config saves use a version check; moved with v6 (#3226) to `GetEngineGuardrailConfig`/`UpdateEngineGuardrailConfig` | | Prevent overwriting another's change | !33, !73 |
| Security | Python injection in Detoxify and GLiNER closed | | A crafted prompt could run code on the server | !26 |
| Security | Policy Compliance judge error blocks; unreadable `pipeline.json` throws; input mappings without an argument rejected | | Not stated | !26 |
| Security | Python guardrail calls time out after `TIMEOUT_SECONDS` (default 30) and block | | Could previously wait up to 24 hours | !29 |
| Security | Tool results screened by default; a rule can set `skipToolResults: true`, only for platform-run tools | | Replaced an earlier opt-in | !16, !36 |

Source: `docs/reference/BASTION_CHANGES_VS_V6.md:82-98`.

### 5.6.5 bastion-engine changes: models, routers, sharing, skills

| Area | What changed | Files / classes | Why | MR |
|---|---|---|---|---|
| Models | `ListBedrockModels` and `BedrockModelResolver` resolve invocation ids from the account | `src/prerna/reactor/model/ListBedrockModelsReactor.java`, `src/prerna/reactor/model/BedrockModelResolver.java` (verified) | Inference-profile-only models | !35 |
| Models | Bedrock falls back to Converse when `ConverseStream` returns no events | | `ConverseStream` returned no events | !40 |
| Models | Bedrock stream may stay silent up to 5 minutes, not 60 s | | Not stated | !68 |
| Models | Multiple capabilities per model; picker tags derived from them | | Not stated | !55 |
| Models | Word attachments sent as text to Anthropic, Gemini, OpenAI Chat Completions; files unzipping past 50 MB refused | | Not stated | !57 |
| Models | `AskRoom` and `RunAgent` take optional `timeZone` | | Model knows user's local time | !15 |
| Models | Follow-up suggestions empty for a room with no saved messages, scoped to the reply without room tools | | Not stated | !8, !14 |
| Routers | Subtype filter before paging; a router can't route to another router | | Not stated | !51 |
| Routers | `GetModelRouterOverview` read-only view | `src/prerna/reactor/model/GetModelRouterOverviewReactor.java` (verified) | Router Overview tab | !52 |
| Routers | Router can be created with no routes | | Not stated | !53 |
| Routers | Sharing a router shares the models behind it | `src/prerna/auth/utils/EngineDependencyPropagation.java` (verified) | Not stated | !54 |
| Routers | Routers tagged `text-generation` | | So routers appear in chat model pickers | !56 |
| Sharing | Agent sharing walks sub-dependencies and grants read-only; moved to Bastion-owned `ProjectDependencyPropagation` | `src/prerna/auth/utils/ProjectDependencyPropagation.java` (verified) | First version caused a bastion-dev outage | !9, !10 |
| Sharing | `RequestProjectDependencies`, `GetProjectDependencyAccess` | `src/prerna/reactor/security/RequestProjectDependenciesReactor.java`, `GetProjectDependencyAccessReactor.java` (verified) | Viewers need access to an agent's dependencies | !11, !12 |
| Sharing | Links to deleted projects and engines dropped | | Not stated | !17 |
| Sharing | `MyAccessRequest`, `WithdrawAccessRequest` | added by `55ca28197`, replaced 2026-11-17 by upstream's `GetMy*`/`WithdrawMy*` | Requesters see and withdraw requests | !19 |
| Sharing | `RunAgent` needs project edit; `SetProjectDependencies` needs view on each dependency | | Not stated | !49 |
| Sharing | Admins can edit details of, and delete, Skills and Workspaces they don't own | | Not stated | !50 |
| Skills | Skill access enforced at run time and in room tool listing; `SkillStager` caching and concurrency fixed | `src/prerna/reactor/agent/skill/SkillStager.java` | Not stated | !7 |
| Skills | `platform__security` skill for handling untrusted input | `project/platform__security.smss` (verified) | Tell app builders how to handle untrusted input | !58 |
| Skills | Server-decided tool profiles `BUILDER` and `COWORK`, inherited by subagents | | Not stated | !59 |
| Skills | App Building agent's edits committed, visible in Version History | | Edits show in Version History | !69 |
| Skills | Chroot terminal commands get the configured Python `PATH` | | Not stated | !18 |

Source: `docs/reference/BASTION_CHANGES_VS_V6.md:100-133`.

### 5.6.6 bastion-engine changes: App Studio, desktop, files, vectors, AWS, misc

| Area | What changed | Files / classes | Why | MR |
|---|---|---|---|---|
| App Studio resources | `SetProjectDependencies` stores each dependency's real type; new CODE apps start with `RESTRICT_RESOURCES` on | | Not stated | !64 |
| App Studio enforcement | `StudioResourcePolicy` checks each engine call against the app's resource list; build runs bound to the app | `src/prerna/engine/impl/pipeline/StudioResourcePolicy.java` (mode property `APP_STUDIO_RESOURCE_ENFORCEMENT` at `:85`, verified) | Check engine calls against the app's resource list | !63 |
| Running apps | Portal insight bound to its app; a running app can't start a build run; `apps` enforcement mode | | Not stated | !65 |
| Preview and publish | `BuildApp` private preview, owner-only `PublishProject`, `UnpublishProject`, Store listing by `STORE_RELEASED` | `src/prerna/reactor/project/BuildAppReactor.java`, `UnpublishProjectReactor.java`; `STORE_RELEASED` at `src/prerna/auth/utils/SecurityProjectUtils.java:138` (verified) | The agent published every app it built to the Store (`docs/reference/DEPLOYING_BASTION_DEV.md:29`) | !70 |
| Agent instructions | React template's `CLAUDE.md` no longer tells agents to publish | | Agents should not publish | !72 |
| Desktop subscriptions | `CheckDesktopSubscriptionPrompt` applies guardrails, inference logs and audit rows to Claude Code or Codex turns run on the user's machine | `src/prerna/reactor/model/CheckDesktopSubscriptionPromptReactor.java` (verified) | Guardrails and audit although the model runs on the user's machine | !61 |
| Desktop subscriptions | Same checks for apps; `ask-model.ts` in the React template | | Not stated | !66 |
| Desktop subscriptions | App Studio Assistant can run on a desktop subscription | `DesktopTurnModelEngine`, `DesktopTurnRegistry` (`src/prerna/engine/impl/model/`), `src/prerna/reactor/agent/AnswerDesktopTurnReactor.java` (verified) | Not stated | !67 |
| Files | Empty asset delete no longer wipes the folder; "new file" no longer overwrites; detached skills pruned from staging | | An empty delete wiped the folder | !27 |
| Files | Unzip rejects zip-slip and zip bombs before writing; threads no longer share a buffer | | Zip-slip, zip bombs, shared buffer | !28 |
| Secrets | Secrets masked in logged Python init commands | | Secrets appeared in logged init commands | !41 |
| Secrets | Log masking matches secret key name shapes | | Match key shapes, not only an exact list | !46 |
| Vector DBs | Uploads use the engine's saved chunking strategy by default | | Not stated | !25 |
| Vector DBs | S3 Vectors keeps chunk text out of filterable metadata | | Not stated | !47 |
| Vector DBs | S3 Vectors `PutVectors` in batches of 100; OpenAI embedding models with pricing in catalog | `meta/model.json` | Not stated | !48 |
| AWS functions | Textract, Transcribe, Bedrock SDKs shaded into the shaded-dependencies jar | `pom.xml` | `NoClassDefFoundError` | !43, !44, !45 |
| AWS functions | Textract and Transcribe accept S3 storage, also behind the guardrail proxy | | S3 inputs | !43, !45 |
| Notifications | `MarkAllNotificationsRead` (now calls v6's `markAllNotificationsRead`), `GetUserDisplayNames` | `src/prerna/reactor/notification/MarkAllNotificationsReadReactor.java`, `src/prerna/reactor/security/GetUserDisplayNamesReactor.java` (verified) | Not stated | !13, !73 |
| Audit | `AuditLogsReport` whole-range summary stats plus token usage per model and time bucket | `src/prerna/logging/AuditLogsReportReactor.java` | Not stated | !23, !24 |
| Store | `onlyStoreListed` on `MyProjects`/`MyEngines`; `GetUserRoomsWithFiles` | `src/prerna/engine/impl/model/inferencetracking/reactors/GetUserRoomsWithFilesReactor.java` (verified) | Not stated | !31 |
| Sign-in | GitLab sign-in placeholders in `social.properties` | | Not stated | !22 |
| SMSS | `SmssVersion`, the fingerprint behind the server's SMSS save check | `src/prerna/engine/impl/SmssVersion.java` (verified) | 409 on stale save | !34 |
| Deploy compat | Kept `EngineUtility` members the base image still calls | `src/prerna/util/EngineUtility.java` | Overlay check / `NoSuchMethodError` | !39 |
| Deploy compat | Kept v6's `SkillStager.unstage` signature | `SkillStager` | Overlay check passes | !73 |
| Tests | Repaired base-folder caching, dead reflection tests, `AgentRunnerLifecycleHookTest` | | Not stated | !37, !38, !62 |

Source: `docs/reference/BASTION_CHANGES_VS_V6.md:135-179`.

### 5.6.7 Fixes made while merging v6.0.0 (engine !73)

| Fix | Detail |
|---|---|
| Critical: Cowork runs could execute code | v6 added `ExecutePythonCode` (not excluded by COWORK) and `BuildPptx` ran `ExecuteNodeCode` outside the per-call policy check. COWORK now excludes all three code tools, `executeDefaultTool` refuses any excluded tool, and the PPTX workflow isn't offered when `ExecuteNodeCode` is excluded |
| App binding on the room's code insight | `AgentCodeExecutionContext.refresh` (`src/prerna/reactor/agent/runtime/AgentCodeExecutionContext.java`, verified) copies the binding, so `run_pixel` callbacks stay within the app's resource list |
| Binding on continuations and resumes | `AgentRunRequest` stores the binding in `REQUEST_JSON` and `AgentRunExecutor` restores it (`src/prerna/reactor/agent/run/`); a run that can't recover its binding fails |
| Automations from a bound run | `StudioResourcePolicy.refuseAutomationFromBoundRun` (`StudioResourcePolicy.java:260`, verified) refuses in every mode |
| Prompt Injection saved with `ALLOW` | v6's `GuardrailVerdict.parse` takes only `BLOCK`/`PASS`; bastion-dev's two Prompt Injection guardrails would have blocked every model they guard, so older words were also read |
| Tool continuations | v6's `skipOnToolContinuation*` judged by message shape; now also requires every tool result to be platform-executed |
| PPTX vision model | `SemossPptxInspector` (`src/prerna/util/pptx/SemossPptxInspector.java`, verified) compared capability list as a string; a list holding `TEXT_GENERATION` now passes |
| Restore | Only CODE apps are rebuilt; a failed rebuild is a warning (previously an error after commit, retry stacked a second revert) |
| v6 APIs | Propagation passes v6's `ModelUsageLimit` to `addEngineUser`; access-request notifications go to `DisplaySurface.BELL` |
| Build | License headers added that v6's build writes, so builds stop dirtying the tree |
| Tests | About ten test classes follow v6 (25-argument `doRecordMessage`, transactional renames, 4-argument `resolveSkills`, platform-executed tool results, built-in guardrail reactors only #3015, security skill sharing the security database id) |

Source: `docs/reference/BASTION_CHANGES_VS_V6.md:181-195`.

### 5.6.8 Since the v6.0.0 merge, after the comparison, and no longer different

| Area | Change | MR |
|---|---|---|
| Enterprise Usage & Activity system app | Registered platform app with committed portal build (`project/platform__enterprise-usage*`, 185 tracked files, verified); Console or Narrative layout saved as `overview_layout`; Console filter buttons; audit trend; Needs-attention alerts removed | engine !74, !78, !79, !80, !82 |
| Enterprise Usage fixes | `index.html` carries `semoss-env` (no endless spinner); viewer time zone with exact DST; ISO-8601 instants; `DAY` alias quoted for H2 2.x | engine !81, !83, !84 |
| Store | `MyProjects(onlyStoreListed)` matched a folder prefix never in a project id; now matches registered system apps | engine !75, !76, !77 |
| Dates | `SemossDate` uses the zone offset at the stored time | engine !85 |
| Desktop models | System prompt tells desktop models Bastion holds the files and runs the tools (8 of 8 runs used Bastion's tools vs 3 of 8 failures before) | engine !86 |
| After comparison (2026-11-12) | Portal check without CSRF filter; `isAdminUser` from portal host; App Studio skills require `waitForEmbedAuth`; Enterprise Usage waits for its app token | server !14, !15; engine !87, !88 |
| No longer a difference | Grok 4.7 in catalog; SEMOSS #2998 taken early; pre-v6 compatibility shims; notification display names (merged then reverted) | engine !42, !32, !30/!60/!71, !20/!21 |
| Not included | Upstream post-6.0.0 commits (as of 2026-11-11: 6 server, 39 engine); engine !4 closed (replaced by !3); bastion-client | |

Sources: `docs/reference/BASTION_CHANGES_VS_V6.md:197-219`, `:205-210`, `:241-245`.

**Reference lists** (`docs/reference/BASTION_CHANGES_VS_V6.md:223-239`). New system app: `platform__enterprise-usage`. New engine reactors: `AnswerDesktopTurn`, `BuildApp`, `CheckDesktopSubscriptionPrompt`, `GetModelRouterOverview`, `GetProjectDependencyAccess`, `GetUserDisplayNames`, `GetUserRoomsWithFiles`, `ListBedrockModels`, `ListDownloadedModels`, `ListUnattachableGuardrails`, `MarkAllNotificationsRead`, `MyAccessRequest`, `RequestProjectDependencies`, `UnpublishProject`, `UpdateGuardrailModel`, `WithdrawAccessRequest`.

| Setting | Where | What it does | Still in `dev`? |
|---|---|---|---|
| `PORTAL_ORIGIN` | Server property | Moves app portals to their own host; unset keeps them on Bastion's origin | Yes (`PortalGrants.java:66`) |
| `APP_STUDIO_RESOURCE_ENFORCEMENT` | Engine property | `off` (unset), `shadow`, `agents`, `apps`; unknown means `shadow` | Yes (`StudioResourcePolicy.java:85`) |
| `RESTRICT_RESOURCES` | Project metakey | "Restrict to selected resources" switch | not checked |
| `STORE_RELEASED` | Project metakey | Marks a CODE app released to the Store | Yes (`SecurityProjectUtils.java:138`) |
| `overview_layout` | Project metakey | Enterprise Usage layout `console` or `narrative` | not checked |
| `DESKTOP_SUBSCRIPTION` | Engine metakey | Marks a desktop-subscription model | not checked |
| `HF_MODEL_NAME` | Guardrail SMSS | HuggingFace repository to load | **No**, removed 2026-11-17 (upstream `MODEL_NAME`) |
| `TIMEOUT_SECONDS` | Guardrail SMSS | Python guardrail time limit, default 30 | Yes, as upstream's implementation (`AbstractPythonGuardrailReactorFunctionEngine.java`) |
| `skipToolResults` | Guardrail `pipeline.json` | Lets a rule skip results from platform-run tools | **No**, removed 2026-11-17 |

### 5.6.9 Spot-check and drift since 2026-11-17

Spot-check of named classes and files against `dev` HEAD (engine `518a6a719`, server `cfa65b03`), by `git ls-files` and `git grep`:

| Named in the catalogue | Found at |
|---|---|
| `ProjectDependencyPropagation` | `bastion-engine/src/prerna/auth/utils/ProjectDependencyPropagation.java` |
| `StudioResourcePolicy`, `refuseAutomationFromBoundRun` | `bastion-engine/src/prerna/engine/impl/pipeline/StudioResourcePolicy.java:85`, `:260` |
| `BedrockModelResolver` | `bastion-engine/src/prerna/reactor/model/BedrockModelResolver.java` |
| `SmssVersion` | `bastion-engine/src/prerna/engine/impl/SmssVersion.java` |
| `DesktopTurnRegistry`, `DesktopTurnModelEngine` | `bastion-engine/src/prerna/engine/impl/model/` |
| `PortalGrants` (`PORTAL_ORIGIN`), `PortalHostFilter` | `bastion-server/src/prerna/web/conf/PortalGrants.java:66`, `PortalHostFilter.java` |
| `createInitialAdmin`, `verifyPassword` | `bastion-server/src/prerna/auth/SecurityBootstrapUtils.java:49`, `bastion-server/src/prerna/semoss/web/services/local/auth/PasswordVerificationResource.java:79` |
| `platform__enterprise-usage`, `platform__security` | `bastion-engine/project/` |
| `UpdateGuardrailModel`, `MyAccessRequest`, `WithdrawAccessRequest` | **Not found**: removed by the 2026-11-17 merge `a55de60ea` (present at `9e659bcab`) |

Catalogue entries invalidated by the 2026-11-17 merge (per its commit message and the tree): `HF_MODEL_NAME` (!1, !2), `UpdateGuardrailModel` (!2), Bastion's guardrail timeout plumbing (!29, replaced by upstream's `TIMEOUT_SECONDS`), legacy Prompt Injection decision words (!73), `skipToolResults` (!16, !36), `GUARDRAIL_DEPTH`, `FAIL_OPEN`, and `MyAccessRequest`/`WithdrawAccessRequest` (!19). The behaviour may still be similar through upstream's equivalents, but the names, keys and reactors in `docs/reference/BASTION_CHANGES_VS_V6.md:84-98`, `:123`, `:225`, `:237-239` no longer describe `dev`. bastion-dev itself still runs the pre-merge `9e659bcab3`, so the catalogue still describes what is deployed.

## 5.7 Local-clone reality check (2026-11-19)

Commands run, all read-only with stdin from `/dev/null`: `git remote -v`, `git branch -a`, `git tag --list`, `git log --oneline -15 --first-parent HEAD`, `git status -sb`.

### 5.7.1 What the clones contain

| | `bastion-engine` | `bastion-server` | `bastion-client` | `bastion-support` |
|---|---|---|---|---|
| Remotes | `origin` = `code.build.smoothglue.io/thoriva/bastion/bastion-engine.git` only | `origin` = GitLab `bastion-server.git` only | `origin` = GitLab `bastion-client.git` only | `origin` = GitLab `bastion-support.git` only |
| Local branches | `dev` | `dev` | `main` | `main` |
| Remote branches | `origin/dev`, `origin/fix/s3-vectors-nonfilterable-content` | `origin/dev`, `origin/fix/profile-pat-password` | `origin/main`, `origin/dev` and 21 feature or experiment branches | `origin/main` |
| Tags | none | none | none | none |
| HEAD | `518a6a719` revert (2026-11-18 commit) | `cfa65b03` merge `merge/monolith-2026-11-17` | `ef2e5f9c5` merge `fix/desktop-model-attachments` (2026-11-18) | `2ffbc83` merge `docs/vibe-guide-lifecycle` |
| Tracking | `dev...origin/dev`, in sync | in sync | in sync | in sync |
| Working tree | 1 modified test (`test/prerna/collaboration/BrainTopicVotesUnitTests.java`) | 2 modified files (`src/prerna/web/conf/PortalGrants.java`, `EngineDependencyPropagationResourceTest.java`) | clean | clean |

Last 15 first-parent commits, summarised: engine shows `4b710e5e1`/`518a6a719`, the `merge/semoss-2026-11-17` merge, then MRs from `feat/platform-roles` back to `feat/enterprise-usage-filter-buttons-portal`; server shows `merge/monolith-2026-11-17`, `feat/platform-roles`, three portal fixes, `merge/monolith-v6.0.0`, then MRs back to `feat/dependency-aware-sharing`; client shows MR merges into `main` from 2026-11-16 to 18 interleaved with direct (non-merge) first-parent commits.

### 5.7.2 Mismatches with the documents

| Documents assume | Local reality | Consequence |
|---|---|---|
| `gitlab` remote = GitLab, refs `gitlab/dev`, `gitlab/main` (`support-scripts/deploy-bastion-dev.sh:21-23`) | No `gitlab` remote; GitLab is `origin` | Default refs don't resolve; the script exits under `set -e` at `rev-parse` (`support-scripts/deploy-bastion-dev.sh:50-52`) |
| `origin` = GitHub upstream, `UPSTREAM_REF=origin/dev` (`support-scripts/deploy-bastion-dev.sh:24`, `docs/fork/BRANCH_STRATEGY.md:78`) | `origin/dev` is GitLab `dev`; no upstream remote at all | If someone sets `ENGINE_REF=origin/dev` and leaves `UPSTREAM_REF` alone, `merge-base` returns the ref itself and the Java diff is empty (`support-scripts/deploy-bastion-dev.sh:62-66`); the run should then fail at the `tar ... src` step (`:114`) rather than deploy, but the overlay logic is meaningless without an upstream remote |
| Checkout dirs `Semoss`, `Monolith`, `bastion-client-shell` (`support-scripts/deploy-bastion-dev.sh:18-20`) | `bastion-engine`, `bastion-server`, `bastion-client` | Set `ENGINE`, `SERVER`, `CLIENT` explicitly |
| Upstream tags (`v6.0.0`) and upstream `dev` reachable to compute merge bases | No tags, no upstream refs; upstream commits exist only as ancestors already merged | Can't see `main..upstream` or newer upstream; can't run the "find the image's upstream commits" step without adding a remote |
| Client `v6.0.0` = `5e202bdba` | Object absent locally | Expected: never taken, and no upstream remote |
| Strategy's `main`/`upstream`/`fork-point` model | `dev` (engine, server), `main` (client); no `upstream` branch or `fork-point` tag | Matches "Current practice", not the target |
| "Every commit came in through a merge request" (`docs/reference/BASTION_CHANGES_VS_V6.md:9`, as of 2026-11-11) | Engine `dev` has two non-merge first-parent commits committed 2026-11-18; client `main` has many | Either direct pushes are allowed or MRs are fast-forwarded; the target "No direct pushes" (`docs/fork/BRANCH_STRATEGY.md:20`) isn't enforced visibly |
| Java comes from the ref, not the working tree (`docs/reference/DEPLOYING_BASTION_DEV.md:47-48`) | Server working tree has an uncommitted change to `PortalGrants.java` | Not deployed until committed and merged; don't mistake the local file for what runs |

### 5.7.3 Making a clone match the runbook

The documents don't give remote-setup commands. Two ways follow directly from the variables the script exposes (`docs/reference/DEPLOYING_BASTION_DEV.md:45-54`); either works, and neither has been run here:

- **Rename to the documented convention** (per engine and server clone): `git remote rename origin gitlab`, then `git remote add origin https://github.com/SEMOSS/Semoss.git` (or `Monolith.git`), then `git fetch --all`. The client needs only `gitlab` for `CLIENT_REF=gitlab/main`.
- **Keep the clone as is and override**: add the upstream as, say, `upstream` and run with `ENGINE=../bastion-engine SERVER=../bastion-server CLIENT=<client worktree> ENGINE_REF=origin/dev SERVER_REF=origin/dev CLIENT_REF=origin/main UPSTREAM_REF=upstream/dev`. Note that `UPSTREAM_REF` is one name for both engine and server (`support-scripts/deploy-bastion-dev.sh:24`), so both clones must use the same upstream remote name.

Either way, the script runs `git fetch --all` in each clone (`support-scripts/deploy-bastion-dev.sh:43`), so an extra stale remote (like the deleted `fork` remote in the 2026-11-18 record) can break preflight.

## 5.8 Practical procedures

### 5.8.1 Start a feature

1. Branch from the integration branch: `dev` in `bastion-engine`/`bastion-server`, `main` in `bastion-client` (`docs/fork/BRANCH_STRATEGY.md:77`, `:82`). Use a Conventional-Commits-style prefix (`feat/`, `fix/`, `refactor/`, `docs/`, `chore/`) as history does (section 5.3.5); there is no formal rule yet (`docs/fork/BRANCH_STRATEGY.md:70`).
2. Write Conventional Commits messages (`AGENTS.md:5`).
3. In engine and server, prefer new classes over editing upstream ones: a changed upstream class must keep every member the base image still calls, or the overlay check stops the deploy (`docs/reference/DEPLOYING_BASTION_DEV.md:153`); never delete or rename an upstream file, because an overlay can't remove it (`docs/reference/DEPLOYING_BASTION_DEV.md:152`, `:154`). Avoid constructs the overlay check rejects, such as the anonymous classes that forced server !11 (`docs/reference/BASTION_CHANGES_VS_V6.md:67`).
4. Open an MR into the integration branch. Target rules: pipeline green, review and approval, squash for features (`docs/fork/BRANCH_STRATEGY.md:60`, `:63`); practice: merge commits. Delete the source branch on merge (`docs/fork/BRANCH_STRATEGY.md:71`).
5. Remember that merging doesn't deploy (`docs/reference/DEPLOYING_BASTION_DEV.md:25`).

### 5.8.2 Sync upstream into a tracking fork

Follow section 5.4.2. Short checklist:

1. Decide the target image first; the merge must match it (`docs/reference/DEPLOYING_BASTION_DEV.md:168`).
2. Make sure the clone has an upstream remote (section 5.7.3) and fetch tags.
3. `git switch -c merge/semoss-<version> origin-or-gitlab/dev`, then `git merge <upstream commit or tag>`; resolve conflicts and summarise them by area in the merge message (pattern: `a55de60ea`, `148a3538`).
4. Build and test locally; check the engine's `py/` overlay on the image's Python version.
5. Ask an Owner to disable **Reject unverified users** on the repo, push, then re-enable.
6. MR into `dev`, merged with a merge commit.
7. Do the same for `Monolith` at the matching server commit.
8. Port any client compatibility changes (as `fix/semoss-2026-11-17-compat` did).
9. Back up and deploy with `BASE_IMAGE` (`docs/reference/DEPLOYING_BASTION_DEV.md:172-173`).
10. Update `docs/fork/FORK_STRATEGY.md` "Approved baselines" and `docs/reference/BASTION_CHANGES_VS_V6.md`, as the team did on 2026-11-18 (`0dfee11`).

### 5.8.3 Take a `semoss-ui` release into `bastion-client`

1. Cut `sync/semoss-ui-<version>` from the upstream tag (`docs/fork/BRANCH_STRATEGY.md:47`).
2. Evaluate against scope and the four default priorities (`docs/fork/FORK_STRATEGY.md:45-50`).
3. Port worth-taking changes to `main` by MR, by cherry-pick or reimplementation (`docs/fork/BRANCH_STRATEGY.md:53`).
4. Hand-port terminal changes into `packages/client/src/components/terminal/` (`docs/fork/FORK_STRATEGY.md:77`); playground changes have no target, because Cowork replaced it.

### 5.8.4 Cut a release (target process, never yet done)

The strategy defines versions and tags but not the mechanics. Assembled from the documents:

1. Choose the version and stage, for example `0.1.0-alpha.0.1` (`docs/reference/RELEASE_STRATEGY.md:27-48`).
2. Pick the three commits that are deployed and verified together; `~/build/DEPLOYED.log` records the deployed SHAs (`docs/reference/DEPLOYING_BASTION_DEV.md:64`).
3. Tag each of `bastion-client`, `bastion-server` and `bastion-engine` with the same `v`-prefixed tag (`docs/reference/RELEASE_STRATEGY.md:11`, `:52`), for example `git tag -a v0.1.0-alpha.0.1 <sha>` and push the tag.
4. For the client, run the pipeline on the tag from the GitLab UI; it builds `bastion-client-v0.1.0-alpha.0.1.tar.gz` and publishes it to the generic package registry (`bastion-client/.gitlab-ci.yml:18-22`, `:202`, `:221-231`).
5. Decide where the bare version appears in manifests; today none carries it (section 5.5.3).

```mermaid
flowchart LR
  R1["Merged and deployed refs on bastion-dev"] --> R2["Verify, record SHAs from DEPLOYED.log"]
  R2 --> R3["Choose version, e.g. 0.1.0-alpha.0.1"]
  R3 --> R4["Tag engine, server and client with v0.1.0-alpha.0.1"]
  R4 --> R5["Run client pipeline on the tag from the GitLab UI"]
  R5 --> R6["bastion-client tarball in the package registry"]
  R4 --> R7["Next stage or patch restarts counters"]
```

### 5.8.5 Check what is merged but not deployed

From `docs/reference/DEPLOYING_BASTION_DEV.md:64-71`: read the last lines of `~/build/DEPLOYED.log` on the instance, then `git log --oneline <deployed-sha>..<integration ref>` in each clone. As of 2026-11-18 the 41 commits on client `main` since `3f8f7655c` were not deployed (`docs/reference/DEPLOYING_BASTION_DEV.md:206`), and engine and server are held at `9e659bcab3`/`1f818202` until the base image moves (section 5.4.5).

## 5.9 Open questions carried by the strategy documents

From `docs/fork/BRANCH_STRATEGY.md:84-109`:

- how to mark upstream commits as deliberately declined, so `main..upstream` is a real backlog;
- whether a `fork-point` tag can be re-cut, and what happens to history and open branches;
- the MR approval rule for `main` (approvers, number, whether it covers sync merges);
- the revert and hotfix process;
- whether to move the repos to the strategy or rewrite the strategy to match practice.

See chapter 14 for the consolidated list of gaps and risks, chapter 7 for how the overlay is built, and chapter 9 for the deploy runbook and the deployment record.
