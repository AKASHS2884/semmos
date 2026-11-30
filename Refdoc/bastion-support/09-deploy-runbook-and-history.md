# 9. Deploy Runbook and Deployment History

This chapter explains, for an operator, how Bastion's merged code reaches bastion-dev (`https://bastion-dev.thoriva.com/`): what is deployed, how the overlay works, what you need before you start, how to review what you are about to ship, what the deploy script does in its twelve steps, how to verify and roll back, how to fix the known failures, how to move the base image, where things stand since 2026-11-17, and the complete recorded deployment history with its incidents and lessons.

Sources: `docs/reference/DEPLOYING_BASTION_DEV.md` (the runbook, `status: draft`, `precision: high`, lines 1-5), checked against `support-scripts/deploy-bastion-dev.sh`, plus `docs/reference/AWS_DEPLOYMENT.md` and the git history of `bastion-support`. The environment itself is in [chapter 8](./08-aws-environment-and-edge.md); each script line is explained in [chapter 10](./10-script-reference.md); the whole pipeline from merge to live site is drawn in [chapter 7](./07-build-and-deployment-pipeline.md).

## 9.1 What gets deployed

| Layer | Repository | Deployed ref (default) | What reaches the server | How it is applied | Source |
|---|---|---|---|---|---|
| client | `bastion-client` | `gitlab/main` | Production build of `packages/client` (`@semoss/client`), Cowork included | `~/build/dist/`, copied into the image | `docs/reference/DEPLOYING_BASTION_DEV.md:21`, `support-scripts/deploy-bastion-dev.sh:103-104` |
| server | `bastion-server` | `gitlab/dev` | Every `src/**/*.java` Bastion adds or changes relative to upstream SEMOSS (`Monolith`) | Compiled with the engine's sources into `~/build/classes`, copied over `WEB-INF/classes` | `docs/reference/DEPLOYING_BASTION_DEV.md:22`, `:27` |
| engine | `bastion-engine` | `gitlab/dev` | Same as the server for Java, plus every `py/`, `meta/` and `project/` file Bastion adds or changes (not `py/testing`) | Java into `~/build/classes`; files into `~/build/engine-overlay` over `/opt/semosshome`; `project/` also written into the `semoss_project` volume | `docs/reference/DEPLOYING_BASTION_DEV.md:23`, `:29` |
| Notification DB | `bastion-engine` | `ENGINE_REF:db/Notification.smss` | The smss file and a `RUN` line enabling the flag | Copied once into the `db` volume; `RUN` line appended once | `support-scripts/deploy-bastion-dev.sh:112-113`, `:164-175` |
| Not managed | — | — | `playground-dist/` (frozen retired Playground), `desktop-dist/` (Desktop DMG), `PORTAL_ORIGIN` line | Hand-maintained `Dockerfile` lines that survive every deploy | `docs/reference/DEPLOYING_BASTION_DEV.md:31` |

Merging an MR does not deploy it; someone has to run the script (`docs/reference/DEPLOYING_BASTION_DEV.md:25`). There is no CI/CD; the deployment runs from an operator's workstation (`docs/reference/DEPLOYING_BASTION_DEV.md:194`).

## 9.2 The overlay model

bastion-dev does not run a Bastion-built WAR. It runs the upstream image `quay.io/semoss/semoss:6.0.0-ubuntu22` (pinned by digest in the `Dockerfile`'s `FROM`) with Bastion's compiled classes layered over `WEB-INF/classes` and Bastion's engine files layered over `/opt/semosshome` (`docs/reference/DEPLOYING_BASTION_DEV.md:27-29`).

| Principle | How it works | Why | Source |
|---|---|---|---|
| Bastion's delta, not a whole build | For each of engine and server, `git merge-base UPSTREAM_REF REF` finds where Bastion branched from upstream; `git diff --diff-filter=AMR` from there lists Bastion's added, modified and renamed Java files; `git archive REF` exports them | Only Bastion's files need compiling; the image supplies everything else | `support-scripts/deploy-bastion-dev.sh:60-70` |
| From the ref, not the working tree | Java and engine files come from `ENGINE_REF`/`SERVER_REF` via `git archive`; only the client is built from the working tree | Reproducible from SHAs | `docs/reference/DEPLOYING_BASTION_DEV.md:47-49` |
| Full set every time | The compiled set becomes the whole of `~/build/classes`; the engine set the whole of `~/build/engine-overlay` | Earlier hand patches let `~/build/classes` and `~/build/src` drift from `dev` (found on 2026-09-25) | `docs/reference/DEPLOYING_BASTION_DEV.md:27`, `:414` |
| Compile against the pristine base | `javac` runs in a throwaway `docker run --rm` of the base image, classpath `WEB-INF/classes`, `WEB-INF/lib/*` and `~/build/lib` | The running `semoss` container carries earlier overlays and, while `FROM` moves, the old image | `support-scripts/deploy-bastion-dev.sh:127-135` |
| Overlay can add or replace, never remove | Deleted upstream sources or engine files stop the deploy | A `COPY` cannot delete a file from a lower layer | `support-scripts/deploy-bastion-dev.sh:63-64`, `:78-79` |
| Replaced classes must keep the image's API | `check-overlay-api.sh` lists members the image's copy has, Bastion's copy lacks, and some unreplaced image class refers to | Otherwise `NoSuchMethodError` at runtime (2026-09-25) | `support-scripts/check-overlay-api.sh:1-17` |
| Replaced engine files must be based on the image's copy | The upstream SHA-256 of each modified file is checked against the image with `sha256sum -c` | Otherwise Bastion's copy rolls a newer upstream file back | `support-scripts/deploy-bastion-dev.sh:84-89`, `:150-162` |
| Persistent volume shadows the image | `/opt/semosshome/project` is the `semoss_project` volume, so `project/` files are also written into the volume before restart | Without it the App Building agent kept the base image's `node-builder` tools and published every app to the Store | `docs/reference/DEPLOYING_BASTION_DEV.md:29` |
| Alignment invariant | Works only while engine and server `dev`'s merge base with upstream is the commit the `FROM` image was built from | Both checks fail by design otherwise | `docs/reference/DEPLOYING_BASTION_DEV.md:168`, `:190` |

What the overlay cannot carry: resources, `pom.xml` dependencies, Python packages (the image's virtualenv is fixed), or anything outside `src/**/*.java` and the engine's `py/`, `meta/`, `project/` (`docs/reference/DEPLOYING_BASTION_DEV.md:192`). The About dialog's version and build time come from the image, not from Bastion (`docs/reference/DEPLOYING_BASTION_DEV.md:168`).

## 9.3 Prerequisites

### 9.3.1 Access

| Need | Detail | Source |
|---|---|---|
| SSH key | `~/.ssh/semoss-validate.pem`, mode `600` (`KEY` overrides) | `docs/reference/DEPLOYING_BASTION_DEV.md:37`, `support-scripts/deploy-bastion-dev.sh:27` |
| SSH allowlist | Your current public IPv4 on port 22 of `sg-08df8632edaf1837d`; fix with `./support-scripts/bastion-dev-ssh-access.sh` (uses the `aws-code-deploy` profile) | `docs/reference/DEPLOYING_BASTION_DEV.md:38`, [chapter 8](./08-aws-environment-and-edge.md) |
| Target | `HOST_SSH=ec2-user@184.194.161.26`, `URL=https://bastion-dev.thoriva.com` (both overridable) | `support-scripts/deploy-bastion-dev.sh:26`, `:28` |
| AWS API | None during the deploy | `docs/reference/DEPLOYING_BASTION_DEV.md:38` |

### 9.3.2 Tools

| Tool | Why | Source |
|---|---|---|
| Git | Fetch, merge-base, diff, archive | `docs/reference/DEPLOYING_BASTION_DEV.md:39` |
| Node 24 via `fnm` (or `NODE_BIN` pointing at a Node 24 `bin`) | The client pins Node 24; the script refuses to build otherwise | `support-scripts/deploy-bastion-dev.sh:94-98` |
| `pnpm` 10 | The repo pins pnpm 10.13.1; a global pnpm 11 hands off to it | `docs/reference/DEPLOYING_BASTION_DEV.md:39`, `:161` |
| `curl`, `ssh`, `scp` | Health checks and transfer | `docs/reference/DEPLOYING_BASTION_DEV.md:39` |
| `shasum`, a `tar` that accepts `--no-xattrs --no-fflags` | Used by the script but not listed in the runbook (bsdtar flags; the script is written for macOS, see `COPYFILE_DISABLE`) | `support-scripts/deploy-bastion-dev.sh:30`, `:88`, `:114-116` |

> [!WARNING]
> Cross-check on the Windows workstation that holds `C:\Bastion` (2026-11-19): Git Bash's `tar` is GNU tar 1.35, which rejects `--no-fflags` (`tar: unrecognized option '--no-fflags'`), `fnm` is not installed, and the `node` on `PATH` is Node 22. Run as is, the script would stop at step 3 (`Node 24 not found`) and, after that is fixed, at step 4's `tar`. Both are before anything on the instance changes. The runbook does not document Windows; use macOS, Linux or WSL with Node 24, or treat this as an open question (see [chapter 14](./14-gaps-risks-and-open-questions.md)).

### 9.3.3 Checkouts and environment variables

Run the script from a `bastion-support` checkout at or ahead of `origin/main`; it fetches `origin main` and stops otherwise (`support-scripts/deploy-bastion-dev.sh:39-42`). Sibling checkouts are read from the workspace that contains `bastion-support` (`WORKSPACE`, default the parent of the repository, `support-scripts/deploy-bastion-dev.sh:17`).

| Variable | Default | Notes | Source |
|---|---|---|---|
| `WORKSPACE` | Parent directory of `bastion-support` | Base for the three defaults below | `support-scripts/deploy-bastion-dev.sh:17` |
| `ENGINE` | `<workspace>/Semoss` | bastion-engine clone; Java and overlay come from `ENGINE_REF` | `:18` |
| `SERVER` | `<workspace>/Monolith` | bastion-server clone; Java from `SERVER_REF` | `:19` |
| `CLIENT` | `<workspace>/bastion-client-shell` | Must be checked out at `CLIENT_REF` with no tracked changes | `:20`, `:44-47` |
| `ENGINE_REF` | `gitlab/dev` | | `:21` |
| `SERVER_REF` | `gitlab/dev` | | `:22` |
| `CLIENT_REF` | `gitlab/main` | | `:23` |
| `UPSTREAM_REF` | `origin/dev` | Upstream SEMOSS remote, same name in engine and server clones | `:24` |
| `BASE_IMAGE` | empty (keep the `Dockerfile`'s `FROM`) | Moves `FROM`; see 9.9 | `:25` |
| `HOST_SSH` | `ec2-user@184.194.161.26` | | `:26` |
| `KEY` | `$HOME/.ssh/semoss-validate.pem` | | `:27` |
| `URL` | `https://bastion-dev.thoriva.com` | | `:28` |
| `NODE_BIN` | `fnm exec --using=24` result | | `:96` |

The script's defaults assume the author's layout: clones named `Semoss`, `Monolith` and `bastion-client-shell`, with GitLab as remote `gitlab` and upstream SEMOSS as `origin`.

### 9.3.4 Running from the `C:\Bastion` layout

The clones under `C:\Bastion` differ from those defaults (checked 2026-11-19): the folders are `bastion-engine`, `bastion-server` and `bastion-client`; each has a single remote, `origin`, pointing at GitLab (`https://code.build.smoothglue.io/thoriva/bastion/<repo>.git`); and there is **no upstream SEMOSS remote**. The upstream repositories are `https://github.com/SEMOSS/Semoss.git` and `https://github.com/SEMOSS/Monolith.git` (`docs/fork/FORK_STRATEGY.md:59-60`).

One-time setup (Git Bash, or the equivalent paths on macOS/WSL):

```sh
git -C /c/Bastion/bastion-engine remote add upstream https://github.com/SEMOSS/Semoss.git
git -C /c/Bastion/bastion-server remote add upstream https://github.com/SEMOSS/Monolith.git
# dedicated, detached client checkout so your own branch can stay where it is
git -C /c/Bastion/bastion-client worktree add /c/Bastion/.worktrees/client --detach origin/main
```

Each deployment:

```sh
cd /c/Bastion/bastion-support
git -C /c/Bastion/.worktrees/client fetch -q origin && git -C /c/Bastion/.worktrees/client checkout --detach origin/main
ENGINE=/c/Bastion/bastion-engine \
SERVER=/c/Bastion/bastion-server \
CLIENT=/c/Bastion/.worktrees/client \
ENGINE_REF=origin/dev SERVER_REF=origin/dev CLIENT_REF=origin/main \
UPSTREAM_REF=upstream/dev \
./support-scripts/deploy-bastion-dev.sh
```

While `dev` is ahead of the base image (9.10), replace `ENGINE_REF=origin/dev SERVER_REF=origin/dev` with `ENGINE_REF=9e659bcab3 SERVER_REF=1f818202` (`docs/reference/DEPLOYING_BASTION_DEV.md:186`), or add `BASE_IMAGE=` with a matching image after the backup in 9.9 step 3. The equivalent from the runbook's own layout is `CLIENT=../.worktrees/client ./support-scripts/deploy-bastion-dev.sh` (`docs/reference/DEPLOYING_BASTION_DEV.md:89-93`).

## 9.4 Reviewing the delta

"Only deploy what you've looked at" (`docs/reference/DEPLOYING_BASTION_DEV.md:64`).

| Step | Command (runbook names; substitute the `C:\Bastion` folders and `origin` refs) | Pass criterion | Source |
|---|---|---|---|
| What is live | `ssh -i ~/.ssh/semoss-validate.pem ec2-user@184.194.161.26 'tail -3 ~/build/DEPLOYED.log'` | Read the deployed SHAs | `docs/reference/DEPLOYING_BASTION_DEV.md:67` |
| Client range | `git -C bastion-client-shell log --oneline <deployed-client-sha>..gitlab/main` | You know every commit | `:68` |
| Server range | `git -C Monolith log --oneline <deployed-server-sha>..gitlab/dev` | | `:69` |
| Engine range | `git -C Semoss log --oneline <deployed-engine-sha>..gitlab/dev` | | `:70` |
| Install | `pnpm install --frozen-lockfile` (in the client deploy checkout) | Lockfile consistent | `:76` |
| Tests | `pnpm test` | Every package passes | `:77` |
| Types | `pnpm lint:types` | "none new" relative to the baseline | `:78` |
| Design lint | `pnpm lint:design` | Clean | `:79` |
| Biome on the delta | `pnpm exec biome check $(git diff --name-only <deployed-client-sha> HEAD -- '*.ts' '*.tsx')` | Clean on changed files | `:80` |

Run Biome only on changed files: a repository-wide `pnpm check` fails on about 900 existing errors in untouched code (`libs/renderer`, `packages/vscode-extension`) (`docs/reference/DEPLOYING_BASTION_DEV.md:83`). No separate Java check is needed, because the script compiles every Bastion source before changing anything (`docs/reference/DEPLOYING_BASTION_DEV.md:85`). Recorded reviews also included a code or security review and noted known pre-existing test failures (for example 6 failures in `perspectives/registry.test.ts`, `workbench-scope.test.ts` and `navigation-sidebar.drawer.test.tsx` that also fail at `c773b5601`, `docs/reference/DEPLOYING_BASTION_DEV.md:232`).

## 9.5 The twelve steps

The deployment takes about five minutes, mostly the client build and the server restart; the site is down for about a minute during step 9 (`docs/reference/DEPLOYING_BASTION_DEV.md:95`, `:110`). Line-level detail is in [chapter 10](./10-script-reference.md).

| # | Step | Where | Changes the instance? | Stops when (message) | Script lines |
|---|---|---|---|---|---|
| 1 | Preflight: `bastion-support` not behind `origin/main`; `fetch --all` in all three clones; client at `CLIENT_REF` and clean; SSH works; print SHAs | Workstation | No | "... is behind origin/main", "Client checkout is not at ...", "Client checkout has uncommitted changes", "SSH failed" | `:36-53` |
| 2 | Collect Bastion's Java (merge-base diff, `git archive`) and engine `py/ meta/ project/` files; record upstream SHA-256 of each modified engine file | Workstation | No | "Deleted upstream sources can't be removed by a class overlay", "Deleted upstream engine files can't be removed by an overlay" | `:55-91` |
| 3 | Build the client with Node 24, `pnpm install --frozen-lockfile`, `turbo run build --force --filter=@semoss/client`; prove `dist/index.html` is newer than the run start; require `<title>Bastion</title>` | Workstation | No | "Node 24 not found", "packages/client/dist was not rebuilt", "The client build isn't titled Bastion" | `:93-109` |
| 4 | Upload `src.tgz`, `client-dist.tgz`, `engine-overlay.tgz`, `overlay-upstream.sha256`, `check-overlay-api.sh`, `Notification.smss` to `/tmp` | Instance `/tmp` | Only `/tmp` | `scp` failure | `:111-118` |
| 5 | Compile all sources with `javac` in a throwaway container of `BASE` | Instance, throwaway container | Only `/tmp` | `javac` errors | `:124-135` |
| 6 | Overlay checks: missing members (`check-overlay-api.sh`), then engine-file SHA-256 against the image | Instance, throwaway containers | Only `/tmp` | "Bastion's copies of these classes lack members...", "The base image's copies of these engine files aren't the upstream versions..." | `:137-162` |
| 7 | Enable notifications: copy `Notification.smss` into the `db` volume if absent; append the `RUN` line if absent | Running `semoss` container, `Dockerfile` | **Yes** (idempotent) | — | `:164-169`, `:174-175` |
| 8 | Back up `Dockerfile`, `classes`, `dist`, `src`, `engine-overlay` as `*.bak-<TS>`, and the volume's copies of overlaid `project/` files as `project.bak-<TS>.tgz`; list classes no longer built | `~/build` | Yes (adds backups) | — | `:170`, `:183-187`, `:200-201` |
| 9 | Swap and rebuild: rewrite `FROM` and Tomcat `COPY` paths, add or widen the `engine-overlay` `COPY`; replace the four directories; write `project/` into the volume; `docker build -q -t semoss:validate .`; `docker compose up -d` (recreates only `semoss`) | `~/build`, volume, Docker | **Yes; about 1 minute downtime** | `docker build` failure | `:173`, `:176-181`, `:189-207` |
| 10 | Record two lines in `DEPLOYED.log` (server line with engine SHA, class and overlay counts; client line with bundle) | `~/build/DEPLOYED.log` | Yes | — | `:208-214` |
| 11 | Prune: keep the newest three `*.bak-*` of each kind; tag the base image by name; `docker image prune -f`, `docker builder prune -f` | `~/build`, Docker | Yes | — | `:216-226` |
| 12 | Wait up to 5 minutes (60 × 5 s) for `/Monolith/api/config` to contain `setupRequired`; compare the live bundle name with the built one; warn if `notificationEnabled` is not `true`; print the rollback command | Workstation | No | "Server did not come back within 5 minutes", "Live bundle ..., expected ..." | `:229-246` |

Two documentation mismatches here (trust the script): the runbook says step 10 records "three lines" (`docs/reference/DEPLOYING_BASTION_DEV.md:106`) but the script writes two (`support-scripts/deploy-bastion-dev.sh:210-213`); and the script's header comment says sources are "compiled together inside the running container" (`support-scripts/deploy-bastion-dev.sh:6-7`), whereas the code compiles in a throwaway container of the base image (`:127-135`), as the runbook says.

### Deploy flow with safe and unsafe phases

```mermaid
flowchart TD
  start(["Operator runs deploy-bastion-dev.sh"])
  subgraph safe["Safe phase: nothing on the instance changes except /tmp"]
    s1["1 Preflight: support repo current, fetch, client at ref and clean, SSH"]
    s2["2 Collect Java and engine files, record upstream hashes"]
    s3["3 Build client with Node 24, title must be Bastion"]
    s4["4 Upload archives to /tmp"]
    s5["5 javac in throwaway container of BASE"]
    s6["6 Overlay checks: missing members, engine file hashes"]
  end
  subgraph unsafe["Changing phase: instance state changes"]
    s7["7 Seed Notification smss, add RUN line"]
    s8["8 Back up Dockerfile, classes, dist, src, engine-overlay, project tgz"]
    s9["9 Swap dirs, write project files to volume, docker build, compose up -d"]
    s10["10 Append two lines to DEPLOYED.log"]
    s11["11 Prune old backups, tag base, prune images and cache"]
  end
  subgraph verify["Verify from workstation"]
    s12["12 Wait for api config, compare live bundle, check notificationEnabled"]
  end
  stop1(["Stop: fix and rerun, instance untouched"])
  stop2(["Stop: roll back with backups of this TS"])
  done(["Print rollback command, then sign in and test"])
  start --> s1 --> s2 --> s3 --> s4 --> s5 --> s6 --> s7 --> s8 --> s9 --> s10 --> s11 --> s12
  s1 -.->|fails| stop1
  s2 -.->|deleted upstream file| stop1
  s3 -.->|wrong Node, stale or non-Bastion build| stop1
  s5 -.->|javac error| stop1
  s6 -.->|API or hash mismatch| stop1
  s9 -.->|docker build fails| stop2
  s12 -.->|not up in 5 min or bundle mismatch| stop2
  s12 --> done
```

Note that a failure in steps 9 to 12 exits before the rollback command is printed (the `cat <<EOF` is the last statement, `support-scripts/deploy-bastion-dev.sh:242-246`), so find the timestamp with `ls -d ~/build/*.bak-*` and build the command from the template in 9.7.

## 9.6 Verification

The script's last check proves the server answers and the client is the new build (`docs/reference/DEPLOYING_BASTION_DEV.md:114`). Then:

| Check | Command | Expect | Source |
|---|---|---|---|
| Bastion server | `curl -s https://bastion-dev.thoriva.com/Monolith/api/config \| grep -o '"setupRequired":[a-z]*'` | Present | `docs/reference/DEPLOYING_BASTION_DEV.md:118` |
| Client bundle | `curl -s https://bastion-dev.thoriva.com/packages/client/dist/index.html \| grep -o 'assets/index-[^"]*\.js'` | The bundle the script built | `:121` |
| Server log | `ssh ... 'cd ~/build && docker compose logs --since 10m semoss \| grep -E "SEVERE\|Exception" \| head'` | No new `SEVERE` | `:124` |
| Notifications | `/Monolith/api/config` | `notificationEnabled: true` | `:110` |
| Version | `/Monolith/api/config` | `version` 6.0.0 (from the image) | `docs/reference/AWS_DEPLOYMENT.md:41` |
| Feature | Sign in and check what you deployed | Works | `docs/reference/DEPLOYING_BASTION_DEV.md:129` |

Normal startup noise, present on every start: `ERROR_REPORT_VALVE_ENABLED is not enabled`, `JenaXMLInput ... accessExternalDTD`, `ESAPI ... FileNotFoundException`, `DEFAULT_INSIGHT_CACHE_CRON value '' is not a valid cron expression` (`docs/reference/DEPLOYING_BASTION_DEV.md:127`). Recorded deployments repeatedly note that no signed-in check was recorded (2026-11-12, 2026-11-16 15:23, 2026-11-18), so treat the signed-in check as the step most often skipped.

## 9.7 Rollback

The script prints the exact command for the backup it made (`docs/reference/DEPLOYING_BASTION_DEV.md:133-137`, `support-scripts/deploy-bastion-dev.sh:242-246`):

```sh
ssh -i ~/.ssh/semoss-validate.pem ec2-user@184.194.161.26 'cd ~/build && rm -rf classes dist src engine-overlay && mv classes.bak-<TS> classes && mv dist.bak-<TS> dist && mv src.bak-<TS> src && mv engine-overlay.bak-<TS> engine-overlay && mv Dockerfile.bak-<TS> Dockerfile && docker exec -i semoss tar xzf - -C /opt/semosshome < project.bak-<TS>.tgz && docker build -q -t semoss:validate . && docker compose up -d'
```

| Part | What it restores |
|---|---|
| `rm -rf` and four `mv` | The previous `classes`, `dist`, `src`, `engine-overlay` |
| `mv Dockerfile.bak-<TS> Dockerfile` | The previous `FROM`, `COPY` paths and overlay lines (so it also undoes a `BASE_IMAGE` move) |
| `docker exec -i semoss tar xzf - ... < project.bak-<TS>.tgz` | The volume's previous copies of `project/` files Bastion changed; files Bastion **added** stay |
| `docker build` and `compose up -d` | Rebuilds `semoss:validate` and recreates `semoss` |

| Rule | Detail | Source |
|---|---|---|
| Data is untouched | Data lives in named volumes | `docs/reference/DEPLOYING_BASTION_DEV.md:139` |
| But migrations are not undone | Newer SEMOSS may migrate system databases at startup; after a base-image move also restore `pg_dumpall` and volume tars (and as last resort the EBS snapshot); H2 1.4.200 cannot read files 6.0.0 wrote | `docs/reference/DEPLOYING_BASTION_DEV.md:172`, `:303` |
| Only three backups kept | Older rollback commands stop working; `ls -d ~/build/*.bak-*` lists what's left | `docs/reference/DEPLOYING_BASTION_DEV.md:141` |
| Record it | Add a line to `DEPLOYED.log` saying what you rolled back and why | `docs/reference/DEPLOYING_BASTION_DEV.md:139` |
| `semoss` must be running | The `docker exec semoss` restore needs the container up | `support-scripts/deploy-bastion-dev.sh:245` (inference) |
| Client-only hand rollback | `cd ~/build && rm -rf dist && mv dist.bak-<TS> dist && docker build -q -t semoss:validate . && docker compose up -d` | `docs/reference/DEPLOYING_BASTION_DEV.md:212` |

```mermaid
flowchart TD
  a(["Problem after deploy"]) --> b{"Rollback command printed?"}
  b -->|yes| d["Use printed command"]
  b -->|"no, script exited early"| c["ssh and run ls -d ~/build/*.bak-* to find TS"]
  c --> e{"TS within last three deployments?"}
  e -->|no| f["Restore by hand from older state or redeploy a known good ref"]
  e -->|yes| d
  d --> g["Restore dirs and Dockerfile, untar project tgz into volume, docker build, compose up -d"]
  g --> h{"Did the deploy move FROM or migrate data?"}
  h -->|no| i["Verify api config, bundle, logs"]
  h -->|yes| j["semoss stopped, restore pg_dumpall and semoss volume tars, snapshot last resort"]
  j --> i
  i --> k["Append rollback line to DEPLOYED.log and update the deployment record"]
```

The rollback was used once in anger: on 2026-09-25 the third deployment was rolled back about 25 minutes later with the printed command (`docs/reference/DEPLOYING_BASTION_DEV.md:390`).

## 9.8 Troubleshooting by phase

Every row of the runbook's table (`docs/reference/DEPLOYING_BASTION_DEV.md:143-164`), regrouped by the step where it appears. "Instance untouched" means the failure happens before step 7.

### Before running (review)

| Symptom | Cause and fix | Instance |
|---|---|---|
| `lint:types` reports a new error about a missing prop from `@semoss/ui` | The client checks against `libs/ui/dist/types`, which can predate the change that added the prop. Run `pnpm --filter @semoss/ui build` and recheck; the deploy build isn't affected because `turbo run build --force` rebuilds `libs/ui` (`:164`) | Untouched |

### Step 1, preflight

| Symptom | Cause and fix | Instance |
|---|---|---|
| `SSH failed` | Public IP changed; run `./support-scripts/bastion-dev-ssh-access.sh` (`:147`) | Untouched |
| `Client checkout is not at gitlab/main` | Run the `git checkout --detach` the script prints, in the deploy checkout (`:148`) | Untouched |
| `Client checkout has uncommitted changes` | Tracked changes in the deploy checkout; the bundle would not match the ref (`support-scripts/deploy-bastion-dev.sh:46-47`) | Untouched |
| `... is behind origin/main` | Stale `bastion-support`; pull. Added after a three-week-old copy compiled against a Tomcat path the image no longer had and reported 21,000 javac errors on 2026-11-18 (`support-scripts/deploy-bastion-dev.sh:37-42`) | Untouched |
| `repository 'https://github.com/RK1983US/Semoss.git/' not found` | A remote in that clone no longer exists. Skip it without changing the clone: `GIT_CONFIG_COUNT=1 GIT_CONFIG_KEY_0=remote.fork.skipFetchAll GIT_CONFIG_VALUE_0=true` (`:150`) | Untouched |
| `cannot lock ref 'refs/remotes/origin/...': is at X but expected Y` | Inconsistent ref store breaks `fetch --all`. Delete each named remote-tracking ref with `git update-ref -d <ref>`, fetch, rerun (`:163`) | Untouched |

### Step 2, collect

| Symptom | Cause and fix | Instance |
|---|---|---|
| `Deleted upstream sources can't be removed` | Bastion deleted an upstream class; needs a rebuilt WAR or base image (`:152`) | Untouched |
| `Deleted upstream engine files can't be removed by an overlay` | Bastion deleted or renamed an upstream `py/`, `meta/` or `project/` file; needs a rebuilt base image (`:154`) | Untouched |

### Step 3, client build

| Symptom | Cause and fix | Instance |
|---|---|---|
| `Node 24 not found` | Run `fnm install 24`, or set `NODE_BIN` to a Node 24 `bin` (`:159`) | Untouched |
| `WARN Unsupported engine: wanted node >=24.4.0 <25` | Built on another Node; older script copies used `PATH`'s `node`; pull the current script (`:160`) | Untouched |
| `The "pnpm" field in package.json is no longer read by pnpm` | Harmless: global pnpm 11 hands off to the pinned pnpm 10.13.1, which applies `pnpm.overrides` from the lockfile (`:161`) | Untouched |
| `The client build isn't titled Bastion` | `CLIENT` points at the stale `semoss-ui` clone, which shares the remote and package name; it reached bastion-dev once, on 2026-09-23 (`:99`, `support-scripts/deploy-bastion-dev.sh:107-109`) | Untouched |
| `packages/client/dist was not rebuilt by this run` | Build produced no new `index.html`; `--force` was added after a 2026-09-30 deploy shipped a day-old `dist/` from turbo's shared cache (`support-scripts/deploy-bastion-dev.sh:99-106`) | Untouched |

### Steps 4 and 5, upload and compile

| Symptom | Cause and fix | Instance |
|---|---|---|
| `javac` reports `._Something.java` | macOS metadata in an archive; the script sets `COPYFILE_DISABLE=1` and `--no-xattrs`; use the current script (`:162`) | Untouched |
| `tar: unrecognized option '--no-fflags'` | GNU tar (for example Git Bash on Windows); not in the runbook. Run on macOS, or a host whose `tar` is bsdtar (observed 2026-11-19) | Untouched |
| `javac` errors | A merged change doesn't compile against the image; fix and merge first. If the missing symbols are upstream classes such as `InternalUtility`, `dev` holds newer upstream than `FROM` (9.10) (`:149`) | Untouched |
| `javac` errors for every import, even `log4j` and `gson` | Empty classpath because the script's Tomcat path isn't the image's; preflight now refuses a stale `bastion-support` checkout (`:151`) | Untouched |

### Step 6, overlay checks

| Symptom | Cause and fix | Instance |
|---|---|---|
| `Bastion's copies of these classes lack members the base image still uses` | A Bastion change touched an upstream class and the image is newer than `dev`'s upstream point. Leave the upstream class unmodified and put the change in a new class, or move `FROM` to an image built from `dev`'s upstream point (`:153`) | Untouched |
| `The base image's copies of these engine files aren't the upstream versions Bastion changed` | Image newer than `dev`; rebase the change onto the image's copy, or move `FROM` (`:155`) | Untouched |

### Steps 9 to 12, restart and verification

| Symptom | Cause and fix | Instance |
|---|---|---|
| `Server did not come back within 5 minutes` | Read `docker compose logs semoss`; if the cause isn't obvious, roll back (`:156`) | **Changed** |
| Every app shows 403 after a deploy | Server ref predates bastion-server!14 (`f97db5b8`) while `PORTAL_ORIGIN` is set. Deploy a newer server ref, or delete the `PORTAL_ORIGIN` line from `~/build/Dockerfile` and redeploy (`:157`) | **Changed** |
| `Live bundle ..., expected ...` | Caddy or the browser serves an old `index.html`, or the image didn't rebuild; check `docker images semoss:validate` creation time (`:158`) | **Changed** |
| `Warning: /api/config does not report notificationEnabled` | The bell stays hidden; check the `RUN` line and `db/Notification.smss` (`support-scripts/deploy-bastion-dev.sh:239-240`) | **Changed** |

## 9.9 Moving the base image

The overlay works only while engine and server `dev`'s merge base with upstream is the commit the `FROM` image was built from (`docs/reference/DEPLOYING_BASTION_DEV.md:168`).

| Step | Action | Detail | Source |
|---|---|---|---|
| 1 | Find the image's upstream commits | A release image is built from `v<version>` in each repo. For a snapshot, read `build.date` in `META-INF/maven/org.semoss/semoss/pom.properties` inside the image's `semoss-*.jar`; the engine commit is the last `origin/dev` commit before it (confirm its added classes are in the jar); the server commit is the last `Monolith` `origin/dev` commit before the same time | `:170` |
| 2 | Merge exactly those commits into engine and server `dev` | Reconcile Bastion's changes; check the `py/` overlay on the image's Python. Use merge commits, not squashes (the script finds Bastion's files from upstream history). GitLab's **Reject unverified users** push rule refuses upstream committers, so an Owner must turn it off on `bastion-engine` and `bastion-server` for the push | `:171` |
| 3 | Back up with `semoss` stopped | EBS snapshot of the root volume, `docker exec postgres pg_dumpall -U myuser`, a tar of each `semoss_*` volume; then start `semoss` again because the script needs it running | `:172` |
| 4 | Deploy with `BASE_IMAGE=<image>` | Compile and both overlay checks run against that image (pulled if needed) before anything changes; `FROM` is set to it; `COPY` paths follow the image's `TOMCAT_HOME`; the printed rollback restores the old `FROM` | `:173`, `support-scripts/deploy-bastion-dev.sh:124`, `:173` |

Quay prunes old snapshot tags, so the script keeps every base image tagged on the instance under its own name (`docker tag "$BASE" "${BASE%@*}"`), and its prune doesn't remove it; delete old ones by hand if disk gets tight (`docs/reference/DEPLOYING_BASTION_DEV.md:175`, `support-scripts/deploy-bastion-dev.sh:222-226`).

The one recorded move, 2026-11-05 (snapshot 2026-09-10 to 6.0.0), needed a manual H2 step: 6.0.0 refuses H2 1.x files, and restarting the old server would have recreated the Notification database, so `db/Notification/database.mv.db` was renamed to `database.mv.db.h2v1` once the script reached `docker build`; 6.0.0 then created a fresh H2 2.x file and old notifications were lost (`docs/reference/DEPLOYING_BASTION_DEV.md:299`).

## 9.10 Current state: `dev` is ahead of the base image (since 2026-11-17)

| Fact | Value | Source |
|---|---|---|
| Merge | 2026-11-17, Maher Khalil merged upstream `dev` (not a release) into both `dev` branches | `docs/reference/DEPLOYING_BASTION_DEV.md:179` |
| Engine `dev` | `8a0563bd62`, 67 commits past `v6.0.0` (bastion-engine!92) | `:179` |
| Server `dev` | `1f0d70a3`, 17 commits past `v6.0.0` (bastion-server!19) | `:179` |
| Running on bastion-dev | 6.0.0 image with engine `9e659bcab3` and server `1f818202`, the first parents of those merges | `:179` |
| Symptom | Against 6.0.0, `dev` fails to compile with 583 errors on upstream classes such as `InternalUtility` | `:179` |
| Decision, 2026-11-18 | Keep the merges rather than revert; the next server and engine deployment needs a matching base image via 9.9 steps 3 and 4 | `:181` |
| Client | Live is `a7fb56033` (hotfix on `3f8f7655c`); 41 commits on client `main` since `3f8f7655c` are not deployed | `:206` |

| Option | What to do | Pros | Cons / prerequisites | Source |
|---|---|---|---|---|
| A. Nightly image | `BASE_IMAGE=quay.io/semoss/semoss-dev:6.1.0-SNAPSHOT-ubuntu22-2026-11-17@sha256:c00531641fa5c8245304673e0a96a4066320cd336a35df936ed765531b814a8e` | Built from those commits (engine `build.date` 2026-11-16 21:30:05 UTC); same Tomcat, Java, Python, H2 as 6.0.0; `dev` compiles and passes both overlay checks; already tagged on the instance | Snapshot, not a release; back up first (9.9 step 3); possible DB migration | `:183` |
| B. Wait for 6.1.0 | Merge the 6.1.0 tags, deploy with that release image | A release | Timing depends on upstream | `:184` |
| C. Client only | Deploy only the client (by hand, as on 2026-11-18) | No server risk | Server and engine changes since 2026-11-17 stay undeployed; the script has no client-only mode | `:186`, `:206` |
| D. Pin refs | `ENGINE_REF=9e659bcab3 SERVER_REF=1f818202` | Uses the script and its checks; redeploys the live server/engine plus the new client | Freezes server and engine | `:186` |

```mermaid
stateDiagram-v2
  [*] --> SnapshotAligned
  SnapshotAligned : FROM semoss-dev 6.0.0-SNAPSHOT 2026-09-10 and dev branched from that upstream point
  ReleaseAligned : FROM semoss 6.0.0-ubuntu22 and dev merged v6.0.0
  DevAhead : FROM still 6.0.0 but dev holds upstream dev past v6.0.0
  PinnedDeploys : client by hand or ENGINE_REF and SERVER_REF pinned to first parents
  NightlyAligned : FROM 6.1.0-SNAPSHOT 2026-11-17 nightly
  Release610Aligned : FROM 6.1.0 release after merging its tags
  SnapshotAligned --> ReleaseAligned : 2026-11-05 merge v6.0.0 then BASE_IMAGE move
  ReleaseAligned --> DevAhead : 2026-11-17 upstream dev merged
  DevAhead --> DevAhead : default deploy stops at javac or overlay check
  DevAhead --> PinnedDeploys : 2026-11-18 decision, deploy client only meanwhile
  PinnedDeploys --> NightlyAligned : option A, back up then BASE_IMAGE nightly
  PinnedDeploys --> Release610Aligned : option B, upstream releases 6.1.0
  NightlyAligned --> Release610Aligned : later merge of 6.1.0 tags
```

## 9.11 Limits

| Limit | Detail | Source |
|---|---|---|
| Base image moves only with `dev` | Moving `FROM` without first merging the image's upstream commits fails the compile or overlay checks, by design | `docs/reference/DEPLOYING_BASTION_DEV.md:190` |
| Notifications in H2 | On the `db` volume, not PostgreSQL, because the image's scripts can't configure a remote Notification database. To turn them off, delete the `RUN` line under `# In-app notifications` in `~/build/Dockerfile` and redeploy; the smss can stay | `:191` |
| What the overlay carries | Only Java under `src/` and the engine's `py/`, `meta/`, `project/`; not resources, `pom.xml` dependencies, Python packages | `:192` |
| Rollback of added `project/` files | Restores changed ones, leaves added ones | `:192` |
| `PORTAL_ORIGIN` needs bastion-server `f97db5b8`+ | The image comments out the CSRF filter that used to run the portal host check; bastion-server!14 runs it on its own; older refs make every portal 403 | `:193` |
| No CI/CD | Runs from a workstation | `:194` |
| Renamed Java files | Java collection does not use `--no-renames` (unlike engine files), so a renamed upstream class is collected under its new name and its old class stays in the image unflagged | `support-scripts/deploy-bastion-dev.sh:63-65` vs `:75-77` (inference) |

## 9.12 Deployment record

The runbook's record (`docs/reference/DEPLOYING_BASTION_DEV.md:196-414`) documents selected deployments; many others exist only in `~/build/DEPLOYED.log` on the instance. All times UTC. "Unrecorded" rows are deployments the record mentions without an entry.

### 9.12.1 Timeline table

| Date / time | Client ref (bundle) | Server ref | Engine ref | Result | Notable incidents and lessons | Source |
|---|---|---|---|---|---|---|
| 2026-09-11 | — | — | — | bastion-dev launched | Base `semoss-dev:6.0.0-SNAPSHOT-ubuntu22-2026-09-10` | `docs/reference/AWS_DEPLOYMENT.md:46`, `:133` |
| 2026-09-23 | stale `semoss-ui` build | — | — | Wrong client reached bastion-dev | Led to the `<title>Bastion</title>` check (commit `4fc038f`). Same day: Caddy deny rule for exposed source (backup `Caddyfile.bak-20260923-174504`); an allow-list attempt first took the client down about 45 s | `docs/reference/DEPLOYING_BASTION_DEV.md:99`, `docs/reference/EDGE_HARDENING.md:78-82`, `:108` |
| 2026-09-25 #1 | `bc47a6a01` (`index-DUvJmrcL.js`) | `9abed7eb` (25 sources, 40 classes) | `d549332aeb` | Success | Drift found: `~/build/src` lacked `EngineRouteResource`, `ListDownloadedModelsReactor`, `ListUnattachableGuardrailsReactor` and held an old `PipelineInvocationHandler`; now built from `dev` byte for byte. 1,030 client tests passed. Follow-up: `resolveShellContext` falls back to Cowork for hidden perspectives | `docs/reference/DEPLOYING_BASTION_DEV.md:403-414` |
| 2026-09-25 #2 | `11911e93a` (`index-DTu-AwYQ.js`) | `9abed7eb` | `d549332aeb` | Success | bastion-client!28 hides alpha-1 perspectives | `:392-401` |
| 2026-09-25 (15:31) | — | — | — | Caddy change | `Cache-Control: no-cache` on bundle pages after Cowork's playground frame went blank from a cached `index.html` (backup `Caddyfile.bak-20260925-153130`) | `docs/reference/AWS_DEPLOYMENT.md:157` |
| 2026-09-25 #3 | `8b4752369` | `d8b44925` | `8de49b67f2` | **Rolled back** after about 25 min | `NoSuchMethodError: SecurityProjectUtils.getReactorCompilationTimestamp(String)`: bastion-engine!9's older copy of `SecurityProjectUtils` (returns `SemossDate`) replaced the image's (returns `LocalDateTime`); every agent failed to load. Led to the step-6 overlay API check (commit `34efbbc`) | `docs/reference/DEPLOYING_BASTION_DEV.md:388-390` |
| 2026-09-25 #4 | `8b4752369` (`index-vrpO7uPc.js`) | `ab35dfac` (44 classes) | `e3c5f01160` | Success | Dependency-aware sharing with the logic in a new class, `ProjectDependencyPropagation`, so the upstream security utils stay the image's own | `:378-386` |
| 2026-09-25 18:28 to 09-26 01:04 | 7 deployments | | | Unrecorded | `DEPLOYED.log` only | `:376` |
| 2026-09-26 01:40 | `92aca0892` (`index-D3qw_u3X.js`) | `ab35dfac` (48 classes) | `2772c142dc` | Success | bastion-client!38 escapes chart tooltip data (XSS). 1,091 tests, typecheck at 303 baseline | `:363-374` |
| 2026-09-26 01:58 | `64e6144e2` | | | Unrecorded | bastion-client!39 (10-row page size) | `:361` |
| 2026-09-28 16:07 | `c6146fc7a` (`index-DZEOteqo.js`) | `ab35dfac` (48) | `2772c142dc` | Success | Built on Node v26.5.0 because the script used `PATH`'s `node`; now uses fnm's Node 24 (commit `028fe21`) | `:344-359` |
| 2026-09-30 16:29 | `a2d136f26` (`index-D-cz8JCH.js`) | `ab35dfac` (54) | `bf5508faef` (28 sources) | Success | bastion-client!66: panel dragging opt-in. Same day a deploy shipped a day-old `dist/` from turbo's cache; led to `--force` and the freshness check | `:327-342`, `support-scripts/deploy-bastion-dev.sh:99-101` |
| 2026-10-01 20:26 | `4cae96c1f` | | | Unrecorded | bastion-client!73 | `docs/reference/DEPLOYING_BASTION_DEV.md:321` |
| 2026-10-02 02:27 | `766693dd4` | | `bf5508faef` | Unrecorded | | `:321` |
| 2026-10-02 02:29 | `766693dd4` (`index-Dirptst-.js`) | `ab35dfac` (59) | `a211c66c54` | Success | bastion-engine!19 access-request reactors; overlay check 59 classes, 421 members. Pending/withdraw flow not exercised | `:305-325` |
| 2026-10-22 | — | — | — | Disk at 62% | 574 backups (9 GB) and 155 images (10 GB); led to keep-last-three pruning (commit `1e8acdc`) | `:141` |
| 2026-11-05 14:21 | `5e85f9fa8` (`index-B6otfy1C.js`) | `394e58aa` (237 classes) | `24a628ca1f` (20 overlay files) | Success, **base moved to 6.0.0** | Tomcat 11.0.27, Java 25.0.5, Python 3.14.10, H2 2.4.240. Notification H2 file renamed `.h2v1`; old notifications lost. Backups `*.bak-20261105-142001`, `~/backup-v6-20261105`, `snap-0db4d7c0b3aa3a471`. Not checked: dependency sharing, unreachable guardrail judge, desktop-subscription turn | `:287-303` |
| 2026-11-08 to 11-12 | 17 deployments | | `556ada8bac` on 11-08 | Unrecorded | Overlay grew from 20 to 206 files | `:281` |
| 2026-11-12 15:04 to 16:11 | — | hot patch, then `f97db5b8` | — | Incident | `PORTAL_ORIGIN` added (15:04) made every portal 403 because `PortalHostFilter` ran only inside the commented-out CSRF filter; line removed 3 min later; hot-patched `StartUpSuccessFilter` at 15:13; fix bastion-server!14 deployed by the script from 16:11 | `:279` |
| 2026-11-12 17:02 | `c773b5601` (`index-BujgIHxJ.js`) | `0627fea5` (247 classes) | `3ccf43832f` (206 files) | Success | bastion-server!14/!15, bastion-engine!87/!88 for portals on `apps.bastion-dev.thoriva.com`. No signed-in portal check recorded | `:269-285` |
| 2026-11-13 15:18, 19:40, 20:12 | 3 deployments | to `1f818202` | to `9e659bcab3` (288 classes) | Unrecorded | | `:258` |
| 2026-11-16 02:02 | `5c054f7d1` (`index-BNd-2DyJ.js`) | `1f818202` | `9e659bcab3` | Success | 15 commits from Matt Keating incl. !248/!249 (in-app user guide). Review flagged unsanitised markdown (fixed by !250). 4,284 tests | `:243-267` |
| 2026-11-16 15:23 | `3f8f7655c` (`index-BkqdbxQ2.js`) | `1f818202` | `9e659bcab3` | Success after one preflight failure | First attempt: `cannot lock ref` on four `semoss-ui` tracking refs. !250 closes stored-XSS via `rehype-sanitize`; !251/!252 connectors. Follow-ups: `joinUrl`/`webLink` without `safeHttpsUrl`; `/msgraph` calls without CSRF token | `:214-241` |
| 2026-11-17 | — | `dev` to `1f0d70a3` | `dev` to `8a0563bd62` | No deploy | Upstream `dev` merged; `dev` now ahead of the base image | `:179` |
| 2026-11-18 (before 16:57) | — | — | — | Two script runs stopped, instance unchanged | Run 1: preflight on the deleted `fork` remote in `Semoss`. Run 2: stale `bastion-support` checkout gave javac an empty classpath; with the current script `dev` still fails on the 2026-11-17 merges. Led to the behind-`origin/main` refusal and base-image tagging (commit `b6bdef2`) | `:208`, `support-scripts/deploy-bastion-dev.sh:37-38` |
| 2026-11-18 16:57 | `a7fb56033` on `hotfix/app-tab-refresh-on-3f8f7655c` (`index-D2nIk8eE.js`) | `1f818202` unchanged | `9e659bcab3` unchanged | Success, **by hand**, client only | bastion-client!262 (issue #82). Rollback `dist.bak-20261118-165732`. No signed-in App-tab check recorded. Team decided the same day to keep the 2026-11-17 merges | `:198-212`, `:181` |

### 9.12.2 Deployment gantt

```mermaid
gantt
  title bastion-dev base image, alignment and recorded deployments
  dateFormat YYYY-MM-DD
  axisFormat %m-%d
  section Base image
  semoss-dev 6.0.0-SNAPSHOT 2026-09-10 :done, base1, 2026-09-11, 2026-11-05
  semoss 6.0.0 release :active, base2, 2026-11-05, 2026-11-19
  section Server and engine dev
  dev aligned with FROM :done, al1, 2026-09-11, 2026-11-17
  dev ahead of FROM, client only :crit, al2, 2026-11-17, 2026-11-19
  section Incidents
  Stale semoss-ui client and Caddy deny rule :milestone, i1, 2026-09-23, 0d
  NoSuchMethodError rollback :milestone, i2, 2026-09-25, 0d
  Disk at 62 percent :milestone, i3, 2026-10-22, 0d
  PORTAL_ORIGIN 403s :milestone, i4, 2026-11-12, 0d
  section Recorded deployments
  Four deploys incl one rollback :milestone, d1, 2026-09-25, 0d
  Chart tooltip XSS fix :milestone, d2, 2026-09-26, 0d
  UI refactor on Node 26 :milestone, d3, 2026-09-28, 0d
  Panel drag opt-in :milestone, d4, 2026-09-30, 0d
  Access requests :milestone, d5, 2026-10-02, 0d
  Move to 6.0.0 and H2 rename :milestone, d6, 2026-11-05, 0d
  App portals host :milestone, d7, 2026-11-12, 0d
  User guide, then connectors :milestone, d8, 2026-11-16, 0d
  Hand client hotfix :milestone, d9, 2026-11-18, 0d
```

### 9.12.3 Lessons turned into controls

| Incident | Control now in place | Where | Commit (bastion-support) |
|---|---|---|---|
| Stale `semoss-ui` clone deployed (2026-09-23) | Build must be titled `Bastion` | Step 3, `support-scripts/deploy-bastion-dev.sh:107-109` | `4fc038f` |
| `~/build/src` drifted from running classes (found 2026-09-25) | Full source set from the ref every time | Step 2 and 9 | `5d14a62` (runbook and script) |
| `NoSuchMethodError` took down all agents (2026-09-25) | `check-overlay-api.sh` before the swap | Step 6 | `34efbbc` |
| Cached `index.html` pointed at deleted asset (2026-09-25) | `Cache-Control: no-cache` on bundle pages | Caddyfile | (instance only) |
| Build on Node 26 (2026-09-28) | fnm Node 24 required | Step 3 | `028fe21` |
| Day-old `dist/` shipped from turbo cache (2026-09-30) | `turbo run build --force` and freshness check | Step 3, `:99-106` | `1e3907e` |
| Python and catalog fixes never reached the server | Engine `py/` then `meta/` overlay | Steps 2 and 9 | `e1fbbbd`, `a8b88a2` |
| App Building agent kept base `node-builder` tools | `project/` written into the volume | Step 9 | `a121b84` |
| Disk 62% full (2026-10-22) | Keep last three backups, prune images and cache | Step 11 | `1e8acdc` |
| Base image moves needed hand editing | `BASE_IMAGE` and `${TOMCAT_HOME}` paths | Steps 5, 6, 9 | `17e13da` |
| Stale script copy, 21,000 javac errors (2026-11-18) | Refuse a `bastion-support` behind `origin/main`; keep base tagged | Steps 1 and 11 | `b6bdef2` |
| `PORTAL_ORIGIN` 403s (2026-11-12) | Documented prerequisite (server `f97db5b8`+); no script check | Troubleshooting and Limits | — |

Commit IDs are from `git log -- docs/reference/DEPLOYING_BASTION_DEV.md support-scripts/deploy-bastion-dev.sh` in `bastion-support`.

## 9.13 Related chapters

| Topic | Chapter |
|---|---|
| AWS resources, containers, volumes, Caddy edge rules | [8](./08-aws-environment-and-edge.md) |
| Pipeline overview and sequence diagram | [7](./07-build-and-deployment-pipeline.md) |
| Line-by-line `deploy-bastion-dev.sh` and `check-overlay-api.sh` | [10](./10-script-reference.md) |
| Upstream merges, branches and the changes vs 6.0.0 | [5](./05-fork-branch-and-release-management.md) |
| Day-to-day symptom index | [13](./13-support-playbook.md) |
| Gaps and open questions | [14](./14-gaps-risks-and-open-questions.md) |
