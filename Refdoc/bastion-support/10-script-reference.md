# 10. Script Reference

This chapter documents every file in `support-scripts/` line by line: what each script is for, how to call it, what it needs, every variable it reads, the order in which it does things, what it reads and writes locally and remotely, how it fails, and what it leaves behind. All line references are to `bastion-support` at `b6bdef2` (2026-11-18), the last commit to touch `support-scripts/`. This chapter describes the scripts only; it does not run them.

For the end-to-end story that `deploy-bastion-dev.sh` and `check-overlay-api.sh` implement, see [Chapter 7, Build and Deployment Pipeline](07-build-and-deployment-pipeline.md). For the runbooks that call these scripts, see [Chapter 9](09-deploy-runbook-and-history.md) and [Chapter 8](08-aws-environment-and-edge.md).

## 10.1 Overview of the scripts

| File | Language | Lines | Runs where | Changes things? | Runbook |
|---|---|---|---|---|---|
| `support-scripts/deploy-bastion-dev.sh` | Bash | 246 | Workstation, then bastion-dev over SSH | Yes: rebuilds and restarts the `semoss` container on bastion-dev | `docs/reference/DEPLOYING_BASTION_DEV.md` |
| `support-scripts/check-overlay-api.sh` | POSIX `sh` | 70 | Inside a throwaway container of the base image, on bastion-dev | No (read-only check) | Called by `deploy-bastion-dev.sh` |
| `support-scripts/bastion-dev-ssh-access.sh` | Bash | 32 | Workstation | Yes: an AWS security-group rule | `docs/reference/AWS_DEPLOYMENT.md` ("Allowing SSH from a new address") |
| `support-scripts/semoss-access.py` | Python 3 | 187 | Workstation | `add`/`remove` change AWS security-group rules | `support-scripts/README.md` |
| `support-scripts/bastion-local.sh` | Bash | 93 | Workstation | Starts/stops a local Vite dev server | `docs/reference/LOCAL_DEVELOPMENT.md` |
| `support-scripts/setup-issue-tracking.sh` | Bash | 122 | Workstation | With `APPLY=1`: GitLab labels, group settings and boards | `support-scripts/README.md` |
| `support-scripts/analytics-demo.sql` | psql script | 445 | psql in a `postgres:18` container on bastion-dev, against RDS | Yes: drops and recreates the `analytics_demo` database | Header comment of the file |
| `support-scripts/README.md` | Markdown | 99 | — | — | — |

### History of `support-scripts/`

All 30 commits that touch the folder were authored by Ragesh Kizhakeyil between 2026-09-15 and 2026-11-18 (`git log -- support-scripts`). The log is ordered by commit date, so a commit authored earlier can appear among later ones: `17e13da` was authored 2026-10-29 and committed 2026-11-05, which means it was rebased before merging.

| Script | Commits (newest first) |
|---|---|
| `deploy-bastion-dev.sh` | `b6bdef2` 2026-11-18 refuse a stale script checkout, keep the base image tagged · `17e13da` move the base image with `BASE_IMAGE` · `a121b84` 2026-11-04 overlay platform projects into the project volume · `1e8acdc` 2026-10-22 keep only the last three backups · `a8b88a2` 2026-10-08 overlay the model catalog · `e1fbbbd` 2026-10-08 overlay the engine's Python · `f3511ff` 2026-10-05 stop building the retired Playground · `1e3907e` 2026-09-30 always rebuild the client · `028fe21` 2026-09-28 build on Node 24 · `d7a44e1` 2026-09-25 in-app notifications · `34efbbc` 2026-09-25 stop deploys that drop members the image uses · `0b63fa4`, `4fc038f`, `5d14a62` 2026-09-25 initial script, stale-clone check |
| `check-overlay-api.sh` | `17e13da` 2026-10-29 (use `TOMCAT_HOME`) · `46be3e2` 2026-10-08 compare erased signatures · `9eac876` 2026-10-08 block only on members image classes still refer to · `34efbbc` 2026-09-25 created |
| `bastion-dev-ssh-access.sh` | `e458d87` 2026-11-05 read the profile from `SEMOSS_AWS_PROFILE` · `164f2d1` 2026-11-03 drop the MFA prompt · `9da250f` 2026-09-30 created |
| `semoss-access.py` | `164f2d1` 2026-11-03 · `9da250f` 2026-09-30 group/port overrides · `647726d` 2026-09-15 · `6fb08e6` 2026-09-15 moved into `support-scripts/` |
| `bastion-local.sh` | `69257c2` 2026-11-12 · `f191f6a` 2026-09-29 run only the client · `0b63fa4` 2026-09-25 created |
| `setup-issue-tracking.sh` | `5be1195` 2026-11-13 created |
| `analytics-demo.sql` | `434e797` 2026-11-04 East Coast geospatial data · `edd78c0` 2026-11-04 load into `bastion-test-db` on RDS · `d144fba` 2026-11-04 load as its own login, not via `SET ROLE` · `945ded3` 2026-11-04 created |

---

## 10.2 deploy-bastion-dev.sh

### Purpose

Deploys the merged Bastion client, server and engine to bastion-dev (`https://bastion-dev.thoriva.com`) as an overlay on the upstream SEMOSS image (`support-scripts/deploy-bastion-dev.sh:2-14`). Java: every source file Bastion adds or changes relative to upstream SEMOSS is taken from the merged ref (never the working tree), compiled together, and becomes the whole of `~/build/classes` on the instance (`:5-8`). Engine files: the `py/`, `meta/` and `project/` files Bastion adds or changes become the whole of `~/build/engine-overlay`, copied over `/opt/semosshome` in the image; `project/` is also written into the persistent project volume, which hides the image's copy (`:10-14`). The client is a fresh production build of `packages/client` (`:93-109`).

### Usage

From the `bastion-support` root (`docs/reference/DEPLOYING_BASTION_DEV.md:89-93`):

```sh
# Deploy using a dedicated client worktree detached at gitlab/main
CLIENT=../.worktrees/client ./support-scripts/deploy-bastion-dev.sh

# Create that worktree once (runbook "Checkouts")
git -C bastion-client-shell worktree add ../.worktrees/client --detach gitlab/main

# Move the base image at the same time (runbook "Moving the base image")
BASE_IMAGE='quay.io/semoss/semoss-dev:6.1.0-SNAPSHOT-ubuntu22-2026-11-17@sha256:<digest>' \
  CLIENT=../.worktrees/client ./support-scripts/deploy-bastion-dev.sh

# Deploy the server and engine at the commits bastion-dev already runs (runbook, 2026-11-18 workaround)
ENGINE_REF=9e659bcab3 SERVER_REF=1f818202 CLIENT=../.worktrees/client ./support-scripts/deploy-bastion-dev.sh
```

It takes about five minutes, most of it the client build and the restart (`DEPLOYING_BASTION_DEV.md:95`). The site is down for about a minute while Tomcat restarts (`DEPLOYING_BASTION_DEV.md:110`).

### Prerequisites

| Need | Why | Evidence |
|---|---|---|
| `bastion-support` checkout at or ahead of `origin/main` | The preflight refuses an older copy of the script | `:39-42` |
| Engine, server and client clones as siblings of `bastion-support` (or `ENGINE`, `SERVER`, `CLIENT` set), each with an upstream remote (default `origin`) and the Bastion GitLab remote (default `gitlab`) | Refs default to `gitlab/dev`, `gitlab/main` and `origin/dev` | `:17-24` |
| Client checkout exactly at `CLIENT_REF` with no tracked changes | The bundle is built from the working tree | `:44-47` |
| SSH key `~/.ssh/semoss-validate.pem` (mode 600) and your current IP allowed on port 22 | Upload and remote phase | `:26-27`, `:48-49`, `DEPLOYING_BASTION_DEV.md:37-38` |
| `git`, `ssh`, `scp`, `curl`, `tar`, `shasum`, `mktemp` | Used throughout | `:40-118`, `:229-240` |
| `fnm` with Node 24 installed, or `NODE_BIN` pointing at a Node 24 `bin` directory | The client pins Node 24 | `:94-98` |
| `pnpm` on `PATH` (the repository pins pnpm 10.13.1) | Client install and build | `:103-104`, `DEPLOYING_BASTION_DEV.md:161` |
| On the instance: Docker and Compose, a running `semoss` container, `~/build` with `Dockerfile`, `classes`, `dist`, `src`, `lib` | The remote phase | `:123-226` |
| No AWS credentials | The deployment makes no AWS API calls | `DEPLOYING_BASTION_DEV.md:38` |

`COPYFILE_DISABLE=1` (`:30`) and `tar --no-xattrs --no-fflags` (`:114-116`) are there to stop macOS adding `._*` metadata files, which `javac` would then try to compile (`DEPLOYING_BASTION_DEV.md:162`). The script is written for a macOS workstation: `--no-fflags` is a bsdtar option and `shasum` ships with macOS, so on Linux or Git Bash on Windows these may need substitutes. See [Chapter 14](14-gaps-risks-and-open-questions.md).

### Variables

Environment variables the operator can set:

| Variable | Default | Meaning | Line |
|---|---|---|---|
| `WORKSPACE` | parent of the `bastion-support` checkout (`$(dirname "$0")/../..`) | Folder that holds the sibling clones | `:17` |
| `ENGINE` | `$WORKSPACE/Semoss` | bastion-engine clone | `:18` |
| `SERVER` | `$WORKSPACE/Monolith` | bastion-server clone | `:19` |
| `CLIENT` | `$WORKSPACE/bastion-client-shell` | bastion-client clone, built from its working tree | `:20` |
| `ENGINE_REF` | `gitlab/dev` | Engine ref whose Java and engine files are deployed | `:21` |
| `SERVER_REF` | `gitlab/dev` | Server ref whose Java is deployed | `:22` |
| `CLIENT_REF` | `gitlab/main` | Ref the client checkout must be at | `:23` |
| `UPSTREAM_REF` | `origin/dev` | Upstream SEMOSS branch; same remote name in engine and server | `:24` |
| `BASE_IMAGE` | empty (keep the `Dockerfile`'s `FROM`) | Image to compile against and to move `FROM` to | `:25`, `:124`, `:173` |
| `HOST_SSH` | `ec2-user@184.194.161.26` | SSH target (bastion-dev's Elastic IP) | `:26` |
| `KEY` | `$HOME/.ssh/semoss-validate.pem` | SSH private key file | `:27` |
| `URL` | `https://bastion-dev.thoriva.com` | Public URL used for verification | `:28` |
| `NODE_BIN` | the directory of `node` under `fnm exec --using=24` | Node 24 `bin` directory for the client build | `:96` |

Internal variables:

| Variable | Value | Line |
|---|---|---|
| `TS` | UTC timestamp `YYYYMMDD-HHMMSS`; suffix of every backup | `:31` |
| `STAGE` | `mktemp -d` staging directory, deleted on exit by `trap` | `:32-33` |
| `SUPPORT` | the `bastion-support` checkout the script runs from | `:39` |
| `ENGINE_SHA`, `SERVER_SHA`, `CLIENT_SHA` | short SHAs (10, 8 and 9 characters) of the three refs | `:50-52` |
| `OV_BASE` | merge base of `UPSTREAM_REF` and `ENGINE_REF` | `:76` |
| `OV_FILES`, `OV_N` | engine overlay file list and its count | `:80`, `:90` |
| `BUNDLE`, `LIVE` | built and live client entry bundle (`assets/index-*.js`) | `:230`, `:236` |
| Remote: `BASE`, `MISSING`, `STALE`, `DROPPED`, `PJ`, `N`, `NOW` | base image; overlay-check output; stale engine files; classes no longer built; overlaid `project/` files; class count; timestamp | `:124-212` |

### Step-by-step walkthrough

#### Phase 0: setup (`:15-34`)

1. `set -euo pipefail` (`:15`): any unhandled failure stops the script.
2. Resolve the variables above (`:17-28`), set `COPYFILE_DISABLE=1` (`:30`), take the timestamp `TS` (`:31`), make the staging directory and register `rm -rf "$STAGE"` on exit (`:32-33`). `say` prints a `== phase` banner (`:34`).

#### Phase 1: preflight (`:36-53`)

3. **Stale-script guard** (`:37-42`). `git fetch -q origin main` in the `bastion-support` checkout, then `git merge-base --is-ancestor origin/main HEAD`. If `origin/main` is not an ancestor of `HEAD`, the checkout is behind and the script stops. The comment records why: on 2026-11-18 a copy three weeks behind compiled against a Tomcat path the image no longer had, and `javac` reported 21,000 errors (`:37-38`).
4. **Fetch everything** (`:43`): `git fetch -q --all` in the engine, server and client clones. A remote that no longer exists or a corrupt ref store stops the script here (`DEPLOYING_BASTION_DEV.md:150`, `:163`).
5. **Client position** (`:44-45`): `rev-parse HEAD` must equal `rev-parse $CLIENT_REF`; otherwise it prints the `git checkout --detach` command to run.
6. **Client cleanliness** (`:46-47`): `git status --porcelain --untracked-files=no` must be empty. Untracked files are ignored; modified tracked files stop the deploy.
7. **SSH reachability** (`:48-49`): `ssh -o BatchMode=yes -o ConnectTimeout=10 ... true`. A failure (typically a timeout because your IP changed) points to `bastion-dev-ssh-access.sh`.
8. **Record the SHAs** (`:50-53`) and print them.

Note that the engine and server clones are not required to be checked out at their refs: everything is read from the refs with `git diff`, `git archive` and `git show`.

#### Phase 2: collect Bastion's Java sources (`:55-70`)

9. For each of `$ENGINE:$ENGINE_REF` and `$SERVER:$SERVER_REF` (`:60-61`):
   - `base=$(git merge-base "$UPSTREAM_REF" "$ref")` (`:62`): the last upstream commit Bastion's branch contains. Everything Bastion added or changed since then is "Bastion's code".
   - **Deleted-upstream check** (`:63-64`): `git diff --name-only --diff-filter=D "$base" "$ref" -- src`. If Bastion deleted any file under `src/`, stop: "Deleted upstream sources can't be removed by a class overlay". An overlay can only add or replace classes in the image; it cannot remove one.
   - **Changed Java** (`:65`): `git diff --name-only --diff-filter=AMR "$base" "$ref" -- 'src/*.java'` lists added, modified and renamed Java files. Git pathspec `*` also matches `/`, so this covers every subdirectory of `src/`.
   - If none, skip the repository (`:66`). Otherwise `git archive "$ref" $files | tar -x -C "$STAGE/java"` (`:68`) exports exactly those files at the ref, with their `src/...` paths, into one combined tree. It prints the count (`:69`).

   The `ponytail` comment (`:56-58`) states the assumption the whole design rests on: the base image must have been built from the same upstream point as the merge base. After merging newer upstream into `dev`, deploy with a matching `BASE_IMAGE`.

#### Phase 3: collect Bastion's engine files and upstream hashes (`:72-91`)

10. `OV_BASE` is the engine's merge base with upstream (`:76`). `ov_diff <filter>` (`:77`) runs `git diff --no-renames --name-only --diff-filter=<filter> "$OV_BASE" "$ENGINE_REF" -- py meta project ':(exclude)py/testing'`. Paths are relative to `/opt/semosshome`, where the image keeps the same tree (`:73`). Tests in `py/testing` stay out because nothing runs them on the instance (`:73-74`). `--no-renames` turns a rename into a delete plus an add, so the delete check also catches the old name (`:74-75`).
11. **Deleted-upstream check** (`:78-79`): `ov_diff D`; any deletion stops the deploy ("Deleted upstream engine files can't be removed by an overlay").
12. **Export** (`:80-83`): `OV_FILES=$(ov_diff AM)`, then `git archive "$ENGINE_REF" $OV_FILES | tar -x -C "$STAGE/overlay"`.
13. **Upstream hashes** (`:84-89`): for every file Bastion *modified* (`ov_diff M`), `git show "$OV_BASE:$f" | shasum -a 256` records the SHA-256 of the upstream version Bastion started from, in `sha256sum -c` format, in `$STAGE/overlay-upstream.sha256`. The instance later checks that the base image still has exactly that copy (`:150-162`).
14. Count and print the overlay files (`:90-91`).

#### Phase 4: build the client (`:93-109`)

15. **Node 24** (`:94-98`). The client's `package.json` pins `node >=24.4.0 <25` (cross-check: `bastion-client/package.json:42-45`), but pnpm only warns on a mismatch, so the script resolves fnm's Node 24 itself: `fnm exec --using=24 -- sh -c 'dirname "$(command -v node)"'`, unless `NODE_BIN` is set. It stops if `$NODE_BIN/node` isn't executable.
16. **Build** (`:99-104`). It touches `$STAGE/build-start`, then in the client checkout with `$NODE_BIN` first on `PATH` runs `pnpm install --frozen-lockfile` (output discarded) and `pnpm turbo run build --force --filter=@semoss/client --output-logs=errors-only`. `--force` bypasses turbo's cache, which every worktree of the clone shares: on 2026-09-30 a deploy shipped a day-old `dist/` that the live-bundle check then matched against itself (`:99-101`).
17. **Freshness check** (`:105-106`): `packages/client/dist/index.html` must be newer (`-nt`) than the `build-start` marker.
18. **Title check** (`:107-109`): `index.html` must contain `<title>Bastion</title>` (cross-check: `bastion-client/packages/client/index.html:12`). A stale `semoss-ui` clone shares the remote and the package name, and its build says SEMOSS; it reached bastion-dev once, on 2026-09-23 (`DEPLOYING_BASTION_DEV.md:99`).

#### Phase 5: upload (`:111-118`)

19. `git show "$ENGINE_REF:db/Notification.smss"` writes the Notification database's smss, versioned with the engine (`:112-113`).
20. Three archives (`:114-116`): `src.tgz` (the Java tree, rooted at `src`), `client-dist.tgz` (`packages/client/dist`, rooted at `dist`), `engine-overlay.tgz` (the overlay tree, rooted at `.`).
21. `scp` six files to `/tmp/` on the instance (`:117-118`): `src.tgz`, `client-dist.tgz`, `engine-overlay.tgz`, `overlay-upstream.sha256`, `check-overlay-api.sh` (from the script's own directory), and `Notification.smss`.

#### Phase 6: the `REMOTE` heredoc (`:120-227`)

22. **Invocation** (`:121`): `ssh ... TS=... ENGINE_SHA=... SERVER_SHA=... CLIENT_SHA=... OV_N=... BASE_IMAGE=... 'bash -s' <<'REMOTE'`. The heredoc delimiter is quoted, so nothing inside is expanded locally; the six values reach the remote shell as environment assignments on the remote command line. The remote script again uses `set -euo pipefail` and works in `~/build` (`:122-123`).
23. **Base image** (`:124-125`): `BASE=${BASE_IMAGE:-$(awk '/^FROM/{print $2; exit}' Dockerfile)}`, the new image if given, otherwise the current `FROM`.
24. **Compile in a throwaway container** (`:127-135`). It clears `/tmp/bastion-src` and `/tmp/bastion-out`, unpacks `src.tgz`, and runs `docker run --rm --user "$(id -u)" --entrypoint sh` on `$BASE` with `/tmp/bastion-src` mounted read-only at `/src`, `/tmp/bastion-out` at `/out`, and `~/build/lib` read-only at `/extra`. Inside: `W=$TOMCAT_HOME/webapps/Monolith/WEB-INF`, then `javac -nowarn -proc:none -d /out -cp "$W/classes:$W/lib/*:/extra/*" $(find src -name "*.java")`.
    - **Why a throwaway container of the base image** (`:127-130`): the classpath is then the one the classes will run on. The running `semoss` container already carries earlier overlays and, while `FROM` is moving, the old image.
    - **Classpath**: the image's `WEB-INF/classes`, every jar in `WEB-INF/lib`, and `~/build/lib`, which adds AWS modules the image lacks (`:130`, `AWS_DEPLOYMENT.md:174`).
    - `$TOMCAT_HOME` comes from the image's own environment, so a Tomcat version change needs no script change. `-proc:none` disables annotation processing. `--user "$(id -u)"` makes the output owned by `ec2-user`.
    - A compile error stops here, before anything on the instance has changed (`:127`).
25. **Overlay API check** (`:137-148`): `docker run --rm --entrypoint sh` of `$BASE` with `/tmp/bastion-out` at `/new` and the uploaded `check-overlay-api.sh` at `/check.sh`; its stdout becomes `MISSING`. If non-empty, the script prints the members, says "Nothing was changed", and exits 1 with the two remedies: keep upstream classes unmodified (put new code in new classes), or move `FROM` to an image built from Bastion's upstream point. The check exists because on 2026-09-25 an overlaid class without a member the image still called took down every agent with `NoSuchMethodError` (`:137-140`). See [check-overlay-api.sh](#check-overlay-apish).
26. **Engine-file hash check** (`:150-162`): if `overlay-upstream.sha256` is non-empty, `docker run` of `$BASE` runs `cd /opt/semosshome && sha256sum -c --quiet /sums 2>&1`. Any output (a file whose image copy isn't the upstream version Bastion edited, or is missing) means the image is newer and Bastion's copy would roll that file back; the script stops with "Nothing was changed".
27. **Notification smss** (`:164-169`): if `/opt/semosshome/db/Notification.smss` does not exist in the running `semoss` container, it is streamed in with `docker exec -i semoss sh -c 'cat > ...'`. The `db` directory is a persistent volume, so the H2 data lands beside it. The smss goes first because the server refuses to start with the flag on and no smss. This is the first change on the instance.
28. **Dockerfile backup and edits** (`:170-181`):
    - `cp -a Dockerfile Dockerfile.bak-$TS` (`:170`).
    - `sed -i` rewrites `^FROM .*` to `FROM $BASE`, and every `/opt/apache-tomcat-<version>/` in the file to the literal `${TOMCAT_HOME}/` (`:173`). Docker resolves `${TOMCAT_HOME}` from the base image's `ENV`, so the `COPY` destinations follow the image's Tomcat (11.0.24 in the 2026-09-10 snapshot, 11.0.27 in the 2026-10-29 build). A stale path builds fine and serves stock SEMOSS (`:171-172`).
    - If the file has no `NOTIFICATION_DATABASE_ENABLED`, append a commented `RUN printf "NOTIFICATION_DATABASE_ENABLED\ttrue\n" >> /opt/semosshome/RDF_Map.prop` (`:174-175`).
    - Widen the old `COPY --chown=1001:1001 py-overlay/ /opt/semosshome/py/` line to `COPY --chown=1001:1001 engine-overlay/ /opt/semosshome/` in place (`:176-179`); `~/build/py-overlay` is left on disk so an old `Dockerfile` backup that names it still rolls back.
    - If no line mentions `engine-overlay/`, append that `COPY` (`:180-181`).
    - Lines the script doesn't manage (the `playground-dist` and `desktop-dist` `COPY`s, `PORTAL_ORIGIN`) survive (`DEPLOYING_BASTION_DEV.md:31`).
29. **Backups** (`:183-187`): `cp -a` of `classes`, `dist`, `src` to `<name>.bak-$TS`; `engine-overlay` likewise, or an empty `engine-overlay.bak-$TS` on the first run so the rollback command stays uniform (`:184-185`). `DROPPED` lists, with `comm -23`, `.class` files in the current `classes` that the new build no longer produces, and prints them; they are removed by the swap (`:186-187`).
30. **Swap** (`:189-193`): `rm -rf classes src dist engine-overlay`; `mv /tmp/bastion-out classes`; recreate `src` from `src.tgz`; unpack `client-dist.tgz` (creates `dist`); unpack `engine-overlay.tgz` into a new `engine-overlay`.
31. **Project volume** (`:194-203`): `/opt/semosshome/project` is the persistent `semoss_project` volume, which hides the image's copy, so the overlay's `project/` files must also be written into it before the restart.
    - `PJ` lists every file under `engine-overlay/project` (`:200`).
    - Backup: the list is piped into `docker exec -i semoss tar czf - -C /opt/semosshome --ignore-failed-read -T -`, saved as `~/build/project.bak-$TS.tgz` (`:201`). Files Bastion *added* have no volume copy yet, so they are skipped and a rollback leaves them in place (`:196-197`).
    - Write: `tar cf - -C engine-overlay $PJ | docker exec -i semoss tar xf - -C /opt/semosshome` (`:203`).
    - The `ponytail` note (`:198-199`) says the base-image hash check stands in for checking the volume's copies, which the image seeded; if anything edits them on the volume, that assumption breaks.
32. **Build and recreate** (`:207`): `docker build -q -t semoss:validate . >/dev/null && docker compose up -d`. Compose recreates only the changed `semoss` service; PostgreSQL, Caddy and the named volumes are untouched (`DEPLOYING_BASTION_DEV.md:105`).
33. **DEPLOYED.log** (`:208-214`): appends two lines, `<UTC>  server  <SERVER_SHA>  full source set, engine <ENGINE_SHA> (<N> classes, <OV_N> overlay files)` and `<UTC>  client  <CLIENT_SHA>  assets/index-<hash>.js`, then prints them.
34. **Prune backups** (`:216-221`): for each backup kind (the part of every `*.bak-*` name before `.bak-`), keep the three newest by name and `rm -rf` the rest. Before this existed, backups and old images had filled 62% of the disk by 2026-10-22 (`:217`).
35. **Keep the base tagged, prune images** (`:222-226`): `docker tag "$BASE" "${BASE%@*}"` gives a base pulled by digest its tag name, so `docker image prune -f` (dangling images) and `docker builder prune -f` (build cache) don't delete it. Quay prunes snapshot tags, so a deleted base might not be pullable again for the next build or rollback (`:222-224`).

#### Phase 7: wait and verify (`:229-240`)

36. `BUNDLE` = the first `assets/index-*.js` in the local `dist/index.html` (`:230`).
37. Poll `curl -sf "$URL/Monolith/api/config"` for `"setupRequired"` up to 60 times, 5 seconds apart, about five minutes (`:231-234`). `setupRequired` is what distinguishes Bastion's server from upstream (`AWS_DEPLOYMENT.md:59`). A final check fails with "Server did not come back within 5 minutes" (`:235`).
38. Fetch `$URL/packages/client/dist/index.html` and compare its bundle name with `BUNDLE`; a mismatch exits 1 (`:236-237`). Caddy sends `Cache-Control: no-cache` for these pages, so this sees the new file (`AWS_DEPLOYMENT.md:157`).
39. Print "Live: server up, client ..." (`:238`). Warn, without failing, if `/api/config` lacks `"notificationEnabled":true` (`:239-240`).

#### Phase 8: printed rollback (`:242-246`)

40. A ready-to-paste command with this run's `TS`:

```sh
ssh -i <KEY> <HOST_SSH> 'cd ~/build && rm -rf classes dist src engine-overlay \
  && mv classes.bak-<TS> classes && mv dist.bak-<TS> dist && mv src.bak-<TS> src \
  && mv engine-overlay.bak-<TS> engine-overlay && mv Dockerfile.bak-<TS> Dockerfile \
  && docker exec -i semoss tar xzf - -C /opt/semosshome < project.bak-<TS>.tgz \
  && docker build -q -t semoss:validate . && docker compose up -d'
```

It restores the four directories and the `Dockerfile` (and with it the old `FROM`), puts back the volume's previous copies of the `project/` files Bastion changed, rebuilds and recreates. It does not remove `project/` files that were newly added, the Notification smss, or `DEPLOYED.log` lines; the runbook asks you to add a `DEPLOYED.log` line saying what you rolled back (`DEPLOYING_BASTION_DEV.md:139`). Only the last three deployments' backups exist (`:219-221`).

### Reads and writes

| Where | Reads | Writes |
|---|---|---|
| Workstation | `bastion-support` `origin/main`; engine and server refs and their merge bases; client working tree; `$KEY` | `$STAGE` (temporary, deleted on exit): `java/src/...`, `overlay/...`, `overlay-upstream.sha256`, `build-start`, `Notification.smss`, three `.tgz`; `packages/client/dist` and `node_modules` in the client checkout |
| bastion-dev `/tmp` | — | `src.tgz`, `client-dist.tgz`, `engine-overlay.tgz`, `overlay-upstream.sha256`, `check-overlay-api.sh`, `Notification.smss`; `/tmp/bastion-src`, `/tmp/bastion-out` (moved to `~/build/classes`) |
| bastion-dev `~/build` | `Dockerfile`, `lib/`, current `classes`, `dist`, `src`, `engine-overlay` | New `classes`, `src`, `dist`, `engine-overlay`; edited `Dockerfile`; `*.bak-$TS` and `project.bak-$TS.tgz`; `DEPLOYED.log` |
| `semoss` container volumes | `/opt/semosshome/db/Notification.smss` existence; volume copies of overlaid `project/` files | `db/Notification.smss` (once); overlaid `project/` files |
| Docker | `$BASE` (pulled if needed) | Image `semoss:validate`; tag `${BASE%@*}`; pruned dangling images and build cache; recreated `semoss` container |
| Public site | `/Monolith/api/config`, `/packages/client/dist/index.html` | — |

### Exit conditions and failures

| Message | Cause | Fix | Instance changed? |
|---|---|---|---|
| `... is behind origin/main. Run the script from an up-to-date checkout.` | `bastion-support` checkout older than `origin/main` (`:41-42`) | `git pull` in `bastion-support` | No |
| `fatal: ... not found` / `cannot lock ref` during fetch | A dead remote or an inconsistent ref store in a clone (`:43`) | Skip the remote with `GIT_CONFIG_COUNT=1 GIT_CONFIG_KEY_0=remote.<name>.skipFetchAll GIT_CONFIG_VALUE_0=true`, or `git update-ref -d <ref>` and refetch (`DEPLOYING_BASTION_DEV.md:150`, `:163`) | No |
| `Client checkout is not at gitlab/main. Run: ...` | Client `HEAD` differs from `CLIENT_REF` (`:44-45`) | Run the printed `git checkout --detach` | No |
| `Client checkout has uncommitted changes ...` | Modified tracked files (`:46-47`) | Commit, stash or use a clean worktree | No |
| `SSH failed. If it timed out, your IP changed ...` | No route or no rule for your IP (`:48-49`) | `./support-scripts/bastion-dev-ssh-access.sh` | No |
| `Deleted upstream sources can't be removed by a class overlay:` | Bastion deleted a file under `src/` (`:63-64`) | Restore the file, or rebuild the base image or WAR | No |
| `Deleted upstream engine files can't be removed by an overlay:` | Bastion deleted or renamed a `py/`, `meta/` or `project/` file (`:78-79`) | Restore it, or rebuild the base image | No |
| `Node 24 not found. Run: fnm install 24 (or set NODE_BIN)` | No fnm Node 24 (`:96-97`) | `fnm install 24` or set `NODE_BIN` | No |
| pnpm or turbo errors | Lockfile drift or a build error (`:103-104`) | Fix in `bastion-client` | No |
| `packages/client/dist was not rebuilt by this run ...` | `index.html` not newer than the marker (`:105-106`) | Investigate the build; never deploy a stale `dist` | No |
| `The client build isn't titled Bastion ...` | `CLIENT` points at the old `semoss-ui` clone (`:108-109`) | Point `CLIENT` at `bastion-client` | No |
| `javac` errors | A merged change doesn't compile against the base image, `dev` holds newer upstream than `FROM`, or the Tomcat path is wrong (`:133-135`) | Fix and merge; or move `FROM` (`DEPLOYING_BASTION_DEV.md:149`, `:151`, `:177-186`) | No |
| `javap read none of the new classes` | `check-overlay-api.sh` found no readable new classes (`check-overlay-api.sh:43`) | Inspect `/tmp/bastion-out` | No |
| `Bastion's copies of these classes lack members the base image still uses:` | Overlay would cause `NoSuchMethodError` (`:141-148`) | Keep the upstream class unmodified, or move `FROM` | No |
| `The base image's copies of these engine files aren't the upstream versions Bastion changed:` | The image's engine file differs from Bastion's upstream starting point (`:153-161`) | Rebase the change onto the image's copy, or move `FROM` | No |
| `docker exec` errors on the smss step | `semoss` container not running (`:168-169`) | `docker compose up -d semoss`; the script needs it running (`DEPLOYING_BASTION_DEV.md:172`) | No |
| `Server did not come back within 5 minutes; check 'docker compose logs semoss'.` | Tomcat failed to start or is slow (`:231-235`) | Read the log; roll back if unclear | Yes |
| `Live bundle X, expected Y` | Old `index.html` served, or the image didn't rebuild (`:236-237`) | `docker images semoss:validate` creation time (`DEPLOYING_BASTION_DEV.md:158`) | Yes |
| `Warning: /api/config does not report notificationEnabled ...` | Notification flag or smss missing (`:239-240`) | Check the `Dockerfile` `RUN` line and the smss | Yes (warning only) |

### Side effects

- About one minute of downtime during `docker compose up -d` (`DEPLOYING_BASTION_DEV.md:110`).
- The `semoss` container is recreated, so anything inside it but outside a volume resets: Tomcat logs, the Playwright browser cache, regenerated files (`AWS_DEPLOYMENT.md:159`).
- The persistent `db` and `project` volumes are written (`:168-169`, `:203`).
- `~/build/Dockerfile` is edited permanently (`:173-181`).
- Older backups, dangling images and the build cache are deleted (`:219-226`).
- The client checkout's `node_modules` and `dist` are rebuilt (`:103-104`).

### Caveats a supporter should know

- **A failed `docker build` does not stop the remote script.** Line `:207` is `docker build ... >/dev/null && docker compose up -d`. Under `set -e`, a failure on the left of `&&` does not exit, so the script still appends to `DEPLOYED.log`, prunes backups and tags the base, and the old container keeps running. Only the bundle comparison (`:236-237`) can catch it, and only when the client bundle changed. If the client is unchanged, a failed server build can end with "Live: server up". Check `docker images semoss:validate` for the creation time after any deploy that changed only the server or engine.
- **The project volume is written before the image is built** (`:203` before `:207`). If the build fails, the running old server already sees the new `project/` files. The printed rollback restores the volume's copies.
- **The server check proves only that a Bastion server answers** (`setupRequired`, `:232`), not which commit it runs. `DEPLOYED.log` records what was intended, not what was verified.
- **Java renames are not caught by the deleted-upstream check.** The Java collection (`:63`, `:65`) doesn't pass `--no-renames`, unlike the engine-file collection (`:77`), so an upstream Java file Bastion renamed shows as `R`, not `D`, and the old class stays in the image.
- **Non-Java files under `src/` are not deployed** (`:65` takes only `*.java`), and no warning says so.
- **Backup pruning applies to every `*.bak-*` in `~/build`** (`:219-221`), including hand-made ones such as `Caddyfile.bak-20260925-153130` and `Caddyfile.bak-20261112-150332` (`AWS_DEPLOYMENT.md:157`, `DEPLOYING_BASTION_DEV.md:279`). Only the three newest of each kind survive.
- **No lock.** Two operators deploying at once share `/tmp/src.tgz`, `/tmp/bastion-out` and the other fixed `/tmp` paths on the instance (`:117-118`, `:131`).

### Diagram

```mermaid
flowchart TD
  P1["Preflight: support at origin/main, fetch all, client at ref and clean, SSH ok"] --> J1["Java: merge-base diff per repo"]
  J1 --> J2{"Upstream file under src deleted?"}
  J2 -- yes --> STOP1["Exit 1, nothing changed"]
  J2 -- no --> J3["git archive added, modified, renamed .java into STAGE/java"]
  J3 --> E1{"Engine py, meta, project file deleted?"}
  E1 -- yes --> STOP1
  E1 -- no --> E2["git archive overlay files, hash upstream copies of modified ones"]
  E2 --> C1["Client: fnm Node 24, pnpm install, turbo build --force"]
  C1 --> C2{"dist newer than marker and titled Bastion?"}
  C2 -- no --> STOP1
  C2 -- yes --> U1["scp six files to /tmp on bastion-dev"]
  U1 --> R1["javac in throwaway container of BASE"]
  R1 --> R2{"check-overlay-api.sh output empty?"}
  R2 -- no --> STOP1
  R2 -- yes --> R3{"sha256sum of image engine files matches?"}
  R3 -- no --> STOP1
  R3 -- yes --> R4["Seed Notification.smss, back up and edit Dockerfile"]
  R4 --> R5["Back up classes, dist, src, engine-overlay"]
  R5 --> R6["Swap directories, back up and write project volume"]
  R6 --> R7["docker build semoss:validate, docker compose up -d"]
  R7 --> R8["Append DEPLOYED.log, prune backups, tag base, prune images"]
  R8 --> W1{"api/config has setupRequired within 5 min?"}
  W1 -- no --> STOP2["Exit 1, roll back"]
  W1 -- yes --> W2{"Live bundle equals built bundle?"}
  W2 -- no --> STOP2
  W2 -- yes --> W3["Print Live and the rollback command"]
```

---

## 10.3 check-overlay-api.sh

### Purpose

Runs inside a throwaway container of the deploy's base image, with the freshly compiled Bastion classes mounted at `/new`. It prints every member (method, field or constructor) that the image's copy of an overlaid class has but Bastion's copy lacks, *and* that some image class Bastion doesn't replace still refers to. Empty output means the overlay is safe (`support-scripts/check-overlay-api.sh:2-6`).

Why it exists (`:8-12`): bastion-dev overlays Bastion's classes on the base image, so Bastion's copy of an upstream class replaces the image's. If the image was built from newer upstream, image classes can still call members Bastion's copy doesn't have, and they fail at runtime with `NoSuchMethodError`. On 2026-09-25 an older `SecurityProjectUtils` took down every agent this way.

### Usage

Not run by hand. `deploy-bastion-dev.sh` uploads it to `/tmp/check-overlay-api.sh` and runs (`deploy-bastion-dev.sh:141-142`):

```sh
docker run --rm --entrypoint sh -v /tmp/bastion-out:/new:ro \
  -v /tmp/check-overlay-api.sh:/check.sh:ro "$BASE" /check.sh
```

Stdout is the list of blocking members (one `<class>|<member>` per line); stderr carries progress and the "allowed" notes, so the deploy log shows the check compared something real (`:41-42`).

### Prerequisites

- The base image must set `TOMCAT_HOME`; otherwise the script stops (`:20-21`). A wrong path would read no image members and pass everything, which is why it insists.
- The image must contain `javap` (a JDK, which the compile step also requires), `xargs`, `sed`, `awk`, `sort`, `comm`, `grep`, `find`, `cp` and `unzip` (`:24-65`).

### Variables

| Variable | Value | Line |
|---|---|---|
| `TOMCAT_HOME` | From the image; required | `:21` |
| `W` | `$TOMCAT_HOME/webapps/Monolith/WEB-INF` | `:21` |
| `/tmp/names` | Binary names of every new class, for example `prerna.util.Foo$Bar` | `:24` |
| `/tmp/image.api`, `/tmp/new.api` | Sorted `<class>|<member>` lists for the image's and Bastion's copies | `:39-40` |
| `/tmp/missing` | Members in the image's copy and not in Bastion's | `:44` |
| `/tmp/kept` | Every image class Bastion does not replace, extracted for the caller search | `:49-52` |

### How the comparison works

The check is static. It never loads or runs the classes; it reads the class files with `javap`, the JDK's class-file disassembler, and compares text.

1. **List the overlaid classes** (`:23-24`). In `/new`, every `*.class` path becomes a binary class name: strip `./` and `.class`, turn `/` into `.`. Inner classes keep their `$`.
2. **Dump each class's API with `javap`** (`api()`, `:30-37`). `xargs javap -cp <classpath> < /tmp/names` prints the declarations of each named class found on the classpath. `xargs` passes the names as arguments without a shell, so `$` in inner-class names is safe (`:26-27`). Classes the image doesn't have produce only an error on stderr, which is discarded, so they print nothing (`:27`, `:31`). Without flags, `javap` prints non-private members, so private members, which no other class can call, are not compared.
3. **Erase generics** (`:28-29`, `:31`). The `sed -e ':a' -e 's/<[^<>]*>//g' -e 'ta'` loop deletes innermost `<...>` groups repeatedly until none remain, so `java.util.List<java.lang.String>` and `java.util.List<Foo>` both become `java.util.List`. The JVM links by erased signature, so two declarations differing only in type arguments are the same member, but `javap` prints them differently. Before `46be3e2` (2026-10-08) such differences produced false alarms.
4. **Key each member by its class** (`:31-36`). `awk` treats a line matching `^[a-z ]*(class|interface|enum) ` as a class header and remembers the token after the keyword as the current class `c`. Each member line (two-space indent) is printed as `c|<member declaration>`. The result is sorted.
5. **Compare** (`:39-45`). `api "$W/classes:$W/lib/*"` gives the image's copies (the Monolith webapp's `WEB-INF/classes` and every jar in `WEB-INF/lib`); `api /new` gives Bastion's. If `new.api` is empty, `javap` read nothing, which would make the check meaningless, so it exits 1 (`:43`). `comm -23 image.api new.api` keeps lines only in the image's version. If none, exit 0 with no output (`:45`).
6. **Find who still uses each missing member** (`:47-70`). This filter was added in `9eac876` (2026-10-08).
   - Build `/tmp/kept`: unzip `prerna/*` from every `WEB-INF/lib/semoss-*.jar` (the engine jar), copy `WEB-INF/classes`, then delete every class Bastion replaces, because `javac` has already checked Bastion's classes against each other (`:47-52`).
   - For each missing member, take its simple name: strip everything from `(`, strip a trailing `;`, take the last word (`:60`). A static initializer (`{}`) is skipped (`:62`). A constructor is printed by `javap` under its fully qualified class name, so its "name" contains dots; a call site names it `<init>`, which would match everything, so the script searches for the class's internal name (`a/b/C`) instead (`:56-57`, `:63`).
   - `grep -rlaF -- "$name" .` searches the raw bytes of every kept class (`:65`). Any class that calls, reads or overrides a member carries that member's name in its constant pool, so a byte search finds every caller. It also finds unrelated classes using the same name, which only makes the check stricter (`:54-56`).
   - A member with at least one hit is printed to stdout (blocking). One with none goes to stderr as "no image class refers to, so allowed" (`:65-69`).

**Why the "still refers to" step exists** (`:14-18`): the image's engine jar relocates the AWS SDK to `shaded.software.amazon`, but the overlay compiles against the unshaded SDK jars in `~/build/lib`. So any upstream class with an AWS-typed member (for example `AWSTextractFunctionEngine`'s `textractClient`) differs from its image copy even when nothing else touches that member. A member nobody names can't fail anyone at runtime.

**Why `javap` rather than reflection** (inference; the script doesn't say): `javap` reads class files without loading them, so it needs no working classpath for the classes' dependencies, runs no static initializers, and works the same on the image's copy and on Bastion's copy.

### Exit conditions

| Outcome | Meaning | Line |
|---|---|---|
| Exit 1 with `the image sets no TOMCAT_HOME` | Image without `TOMCAT_HOME` | `:21` |
| Exit 1 with `javap read none of the new classes` | Nothing to compare | `:43` |
| Exit 0, no stdout | Safe: no missing members, or none referred to | `:45`, `:58-70` |
| Exit 0, stdout lines | Blocking members; the deploy stops | `:65-66` |

### Diagram

```mermaid
flowchart TD
  A["Class files in /new"] --> B["Binary names into /tmp/names"]
  B --> C["javap on image classpath"]
  B --> D["javap on /new"]
  C --> E["Strip generics, key by class, sort: image.api"]
  D --> F["Strip generics, key by class, sort: new.api"]
  E --> G["comm -23: members only in image copy"]
  F --> G
  G --> H{"Any missing?"}
  H -- no --> OK["Exit 0, empty output"]
  H -- yes --> I["Extract kept image classes minus replaced ones"]
  I --> J["grep member name, or class name for constructors"]
  J --> K{"Referenced?"}
  K -- yes --> L["Print to stdout: deploy stops"]
  K -- no --> M["Note on stderr: allowed"]
```

---

## 10.4 bastion-dev-ssh-access.sh

### Purpose

Lets this machine SSH to bastion-dev again after your public IP changes (`support-scripts/bastion-dev-ssh-access.sh:2`). It records your login name on bastion-dev's port-22 rule at your current public IP, using `semoss-access.py`. The name identifies your rule: the address you had before is removed only if it carries your name, so other operators' addresses are never touched (`:6-10`).

### Usage

```sh
./support-scripts/bastion-dev-ssh-access.sh
BASTION_SSH_NAME=rk ./support-scripts/bastion-dev-ssh-access.sh
SEMOSS_AWS_PROFILE=my-profile ./support-scripts/bastion-dev-ssh-access.sh
```

### Prerequisites

- AWS CLI with the `aws-code-deploy` profile (no MFA since 2026-11-02) or another profile with security-group permissions (`:7-8`, `AWS_DEPLOYMENT.md:207`).
- Python 3 and an executable `semoss-access.py` next to this script (`:23-24`).
- `curl`, `ssh`, and the bastion-dev key (`:17`, `:20`, `:27`).

### Variables

| Variable | Default | Meaning | Line |
|---|---|---|---|
| `GROUP_ID` | `sg-08df8632edaf1837d` (fixed, not overridable) | bastion-dev's security group | `:14` |
| `SEMOSS_AWS_PROFILE` → `PROFILE` | `aws-code-deploy` | AWS CLI profile | `:15` |
| `HOST_SSH` | `ec2-user@184.194.161.26` | SSH target for the final check | `:16` |
| `KEY` | `$HOME/.ssh/semoss-validate.pem` | SSH key | `:17` |
| `BASTION_SSH_NAME` → `NAME` | `$(whoami)` | Name recorded in the rule description | `:18` |
| `IP` | `curl https://checkip.amazonaws.com`, whitespace stripped | Your current public IPv4 | `:20` |

### Step-by-step walkthrough

1. `set -euo pipefail` (`:12`); resolve the variables (`:14-18`).
2. Fetch the public IP with a 10-second timeout (`:20`) and print who and from where (`:21`).
3. Call `semoss-access.py add "$NAME" "$IP"` with `SEMOSS_AWS_PROFILE=$PROFILE SEMOSS_GROUP=$GROUP_ID SEMOSS_PORT=22` (`:23-24`). That script grants the new `/32` first, then removes or renames your old rule (see below).
4. Prove the rule works: `ssh -o BatchMode=yes -o ConnectTimeout=10 -i "$KEY" "$HOST_SSH" true` (`:26-27`). Success prints "SSH to bastion-dev works." (`:28`); failure prints a hint about the key and VPNs and exits 1 (`:30-31`).

### Failures

| Message | Cause | Fix |
|---|---|---|
| `curl: ...` | No internet or `checkip` unreachable (`:20`) | Retry; check the network |
| `names may use letters, digits, space . _ @ - (64 max)` | `whoami` returned an unsupported name, for example with a backslash (`semoss-access.py:34`, `:51-55`) | Set `BASTION_SSH_NAME` |
| `expected one security group named sg-..., found 0` or an AWS error | Wrong profile or no permission (`semoss-access.py:90-105`) | Check `SEMOSS_AWS_PROFILE` |
| `The rule is in place but SSH still fails ...` | Wrong key, or you connect from another address, such as a VPN (`:30`) | Check `KEY` and `IP` |

Unnamed rules added by hand are never removed; an old unnamed address of yours must be revoked once by hand (`AWS_DEPLOYMENT.md:223-227`).

### Diagram

```mermaid
sequenceDiagram
  participant Op as Operator
  participant Chk as checkip.amazonaws.com
  participant Py as semoss-access.py
  participant EC2 as AWS EC2 API
  participant Host as bastion-dev
  Op->>Chk: GET public IP
  Chk-->>Op: IPv4
  Op->>Py: add NAME IP with group sg-08df8632edaf1837d and port 22
  Py->>EC2: describe-security-groups
  EC2-->>Py: port 22 rules
  Py->>EC2: authorize new IP, then update or revoke old rule
  Op->>Host: ssh BatchMode true
  Host-->>Op: exit 0 means SSH works
```

---

## 10.5 semoss-access.py

### Purpose

Manages "who can reach the original-SEMOSS box": the list of IPv4 rules for one TCP port on one security group, where each rule's description names the people using that address. AWS itself is the list, so there is no second copy to drift (`support-scripts/semoss-access.py:2-6`, `support-scripts/README.md:44-47`). The defaults target the original SEMOSS instance's HTTPS rule; `bastion-dev-ssh-access.sh` reuses it for bastion-dev's SSH rule by overriding the group and the port (`:23-24`).

### Usage

```sh
./support-scripts/semoss-access.py selftest                     # logic checks, no AWS calls
./support-scripts/semoss-access.py list
./support-scripts/semoss-access.py add "Example User" PUBLIC_IPV4
./support-scripts/semoss-access.py remove "Example User"
SEMOSS_PORT=22 ./support-scripts/semoss-access.py list           # SEMOSS SSH rules
SEMOSS_GROUP=sg-08df8632edaf1837d SEMOSS_PORT=22 ./support-scripts/semoss-access.py list   # bastion-dev SSH
```

Any other argument shape prints the module docstring and exits non-zero (`:172`).

### Prerequisites

Python 3, standard library only; the `aws` CLI with valid credentials; `ec2:DescribeSecurityGroups` to read and `ec2:AuthorizeSecurityGroupIngress`, `ec2:UpdateSecurityGroupRuleDescriptionsIngress` or `ec2:RevokeSecurityGroupIngress` to change (`README.md:49-60`).

### Variables and constants

| Name | Default | Meaning | Line |
|---|---|---|---|
| `SEMOSS_GROUP` → `GROUP` | `semoss-original-sg` | Group name, or an `sg-` id | `:25` |
| `SEMOSS_PORT` → `PORT` | `443` | TCP port whose rules are managed | `:26` |
| `SEMOSS_AWS_PROFILE` → `PROFILE` | `aws-code-deploy` | AWS CLI profile | `:27` |
| `REGION` | `us-east-1` (constant) | AWS region | `:28` |
| `TAG` | `semoss-access: ` | Prefix of managed descriptions | `:29` |
| `MAX_DESC` | `255` | AWS's description limit, about 10 names per IP | `:30-31` |
| `LAN` | `10/8`, `172.16/12`, `192.168/16`, `100.64/10`, `127/8`, `169.254/16` | Rejected private ranges | `:32-33` |
| `NAME_RE` | `^[A-Za-z0-9 ._@-]{1,64}$` | Allowed names | `:34` |

### Commands

| Command | Behaviour | Lines |
|---|---|---|
| `selftest` | Runs assertions on `plan`, `names_in`, `group_filter` and `parse_cidr`; prints `selftest ok`; no AWS calls | `:138-158`, `:163-164` |
| `list` | Loads the group's rules and prints one line per name and CIDR, sorted case-insensitively; unnamed rules show `(unnamed)` | `:131-135`, `:165-166` |
| `add NAME IP` | Validates both, plans and applies the steps that leave `NAME` on exactly that CIDR, then lists again | `:167-168`, `:174-183` |
| `remove NAME` | Plans and applies the steps that leave `NAME` on nothing | `:169-170`, `:174-183` |

### Step-by-step walkthrough

1. **Validate input.** `parse_cidr` (`:37-48`) parses with `ipaddress.ip_network(strict=False)`; rejects non-IPs, IPv6 ("the box has no IPv6 address"), prefixes broader than `/24`, and anything inside the `LAN` ranges. A bare address becomes `/32`. `check_name` (`:51-55`) collapses whitespace and enforces `NAME_RE`, which excludes `;`, the separator.
2. **Load** (`:102-111`). `aws ec2 describe-security-groups --filters Name=group-id|group-name,Values=<GROUP>`; the filter key is `group-id` when the value starts with `sg-` (`:98-99`). It requires exactly one group. Only permissions with `IpProtocol == tcp` and `FromPort == ToPort == PORT` count. Each IPv4 range becomes `rules[cidr] = names_in(description)`. `names_in` (`:58-60`) strips the `TAG` prefix if present and splits on `;`. A description without the prefix is still split into names.
3. **Plan** (`:67-87`). Given `rules` (CIDR → names), a name, and a target CIDR or `None`:
   - With a target: if no rule exists for it, `authorize` a new one with `[name]`; if one exists without the name (case-insensitive, `same`, `:63-64`), `describe` it with the name appended. People behind one NAT must share a rule, because AWS refuses a second rule for the same CIDR and port (`:70-72`).
   - Then for every other CIDR that lists the name: `describe` with the remaining names, or `revoke` if none remain.
   - The grant comes first, so someone moving to a new IP never has a window without access (`:70-71`). Unnamed rules are adopted when you add at their address, but never revoked (`:146-147`).
4. **Guard the description length** (`:179-181`): any step whose `TAG + "; ".join(names)` exceeds 255 characters stops the run before any change.
5. **Apply** (`:121-128`). Each step maps to one AWS call: `authorize` → `authorize-security-group-ingress`, `describe` → `update-security-group-rule-descriptions-ingress`, `revoke` → `revoke-security-group-ingress`, all with `--group-id <id> --ip-permissions <json>`. `perm` (`:114-118`) builds `[{"IpProtocol":"tcp","FromPort":PORT,"ToPort":PORT,"IpRanges":[{"CidrIp":cidr,"Description":"semoss-access: A; B"}]}]`; a revoke sends no description. Every call adds `--profile`, `--region us-east-1`, `--output json` (`:90-95`); a non-zero exit stops the script with AWS's error text.
6. **Show** the result by loading again (`:183`). If the plan was empty, it prints "already on" or "no access on record" (`:176-178`).

### Rule naming

A managed rule's description is `semoss-access: ` followed by the names joined with `; `, for example `semoss-access: rk` (`:29`, `:117`, `AWS_DEPLOYMENT.md:223`). Names are compared case-insensitively.

### Failures

| Message | Cause |
|---|---|
| `not an IP address`, `IPv4 only ...`, `... is too broad`, `... is a private/LAN address` | Input validation (`:37-48`) |
| `names may use letters, digits, ...` | Name validation (`:51-55`) |
| `expected one security group named X, found N` | Wrong group or profile (`:104-105`) |
| `too many names on <cidr> for one AWS rule description` | More than 255 characters (`:180-181`) |
| AWS CLI stderr | Credentials, permissions or a duplicate rule (`:93-94`) |

Changes are sequential, without a transaction or lock: run one operator at a time and check `list` after an AWS failure (`README.md:86-94`).

### Diagram

```mermaid
flowchart TD
  A["add NAME CIDR"] --> B{"Rule for CIDR exists?"}
  B -- no --> C["authorize CIDR with NAME"]
  B -- yes --> D{"NAME already on it?"}
  D -- no --> E["describe CIDR with names plus NAME"]
  D -- yes --> F["nothing for this CIDR"]
  C --> G["For every other CIDR naming NAME"]
  E --> G
  F --> G
  G --> H{"Other names remain?"}
  H -- yes --> I["describe with remaining names"]
  H -- no --> J["revoke the CIDR"]
```

---

## 10.6 bastion-local.sh

### Purpose

Starts, restarts, stops or reports on the local Bastion dev server: a Vite dev server for `packages/client` on port 5173, Cowork included, proxying `/Monolith` to bastion-dev (`support-scripts/bastion-local.sh:2-8`, `:17-19`, `docs/reference/LOCAL_DEVELOPMENT.md:11-21`). See [Chapter 6](06-onboarding-and-local-development.md).

### Usage

```sh
./support-scripts/bastion-local.sh            # start: start whatever is down, leave running servers alone
./support-scripts/bastion-local.sh status     # up or down, and whether the backend proxy works
./support-scripts/bastion-local.sh restart    # stop, then start
./support-scripts/bastion-local.sh stop
CLIENT=../.worktrees/client ./support-scripts/bastion-local.sh restart
```

### Prerequisites

A `bastion-client` checkout with `packages/client` and installed `node_modules` (`:78-79`); Node 24 through `fnm` or on `PATH` (`:25-34`); `lsof` and `curl` (`:22-23`); `git` (`:85`).

### Variables

| Variable | Default | Meaning | Line |
|---|---|---|---|
| `WORKSPACE` | parent of `bastion-support` | Folder with the sibling clones | `:11` |
| `CLIENT` | `$WORKSPACE/bastion-client-shell` | Client checkout | `:12` |
| `NODE_VERSION` | `24.18.0` | Version passed to `fnm exec --using` | `:13` |
| `TMPDIR` → `TMP` | `/tmp` | Temp root | `:14` |
| `LOGS` | `${TMP%/}/bastion-local` | Log directory; the log is `client.log` | `:15` |
| `SERVICES` | `client:client:5173` | `name:package:port` list | `:17-19` |

### Step-by-step walkthrough

1. **Helpers** (`:21-23`). `port_of` takes the last `:` field. `pids_on` lists PIDs listening on a TCP port with `lsof -nP -t -iTCP:<port> -sTCP:LISTEN`. `is_up` is `curl -s -o /dev/null -m 3 http://localhost:<port>/`, which succeeds on any HTTP answer.
2. **Node selection** (`node_cmd`, `:25-34`). With `fnm` on `PATH`, the command is `fnm exec --using=$NODE_VERSION -- node`; otherwise plain `node` if `node -v` starts with `v24.`; otherwise "Node 24 is required" and exit 1.
3. **Preconditions** (`:78-79`): `$CLIENT/packages/client` must exist and `$CLIENT/node_modules` must exist, or the script prints the `pnpm install --frozen-lockfile` command.
4. **Dispatch** (`:81-93`), default `start`:
   - `start`/`restart`: resolve `NODE`; print the branch (or `detached`) and short SHA being served (`:84-85`); for `restart`, `stop_one` each service first (`:86`); then `start_one` and `status_one` each (`:87-88`).
   - `stop`: `stop_one` each (`:90`). `status`: `status_one` each (`:91`). Anything else: usage and exit 2 (`:92`).
5. **`start_one`** (`:48-64`): if the port already answers, report "already running" (`:50`). If a process is bound but not answering, it is a hung server; stop it (`:51-52`). Create `$LOGS`, then in `packages/<pkg>` start `nohup $NODE node_modules/vite/bin/vite.js --configLoader runner --mode development --port <port> --strictPort` in a detached subshell, logging to `$LOGS/<name>.log` (`:53-57`). Poll `is_up` for up to 30 seconds (60 × 0.5 s, `:58`). Report success, or print the last 15 log lines and return 1 (`:59-63`).
6. **`stop_one`** (`:36-46`): `kill` the listening PIDs, wait up to 10 seconds (20 × 0.5 s), then `kill -9` any survivors.
7. **`status_one`** (`:66-76`): DOWN if the port doesn't answer. Otherwise it fetches `http://localhost:<port>/Monolith/api/config` through Vite's proxy and looks for `"setupRequired"`; the page loading proves little, because the proxy to the backend is what breaks (`:69`). If the proxy fails, it suggests checking `ENDPOINT` in `packages/<name>/.env` and overriding it in `.env.local` (`:73-74`).

The server runs detached, so it survives the terminal and agent sessions (`LOCAL_DEVELOPMENT.md:34`).

### Failures

| Message | Cause | Fix |
|---|---|---|
| `No bastion-client checkout at ...; set CLIENT.` | Wrong `CLIENT` (`:78`) | Set `CLIENT` |
| `Dependencies missing; run: ...` | No `node_modules` (`:79`) | Run the printed `pnpm install` |
| `Node 24 is required; install fnm or put Node 24 on PATH.` | No fnm and `node` isn't 24 (`:31`) | Install fnm or Node 24 |
| `client: failed to start; last lines of ...` | Vite error, or fnm lacks `NODE_VERSION` (`:62`) | Read the log; `fnm install 24.18.0` or set `NODE_VERSION` |
| `client: UP ..., but its backend proxy fails` | `ENDPOINT` wrong or bastion-dev down (`:73-74`) | Fix `.env.local`; check bastion-dev |
| `Usage: ...` (exit 2) | Unknown command (`:92`) | — |

### Diagram

```mermaid
stateDiagram-v2
  [*] --> Down
  Down --> Starting: start or restart
  Starting --> Up: port answers within 30 s
  Starting --> Failed: no answer, print log tail
  Up --> Up: start leaves it alone
  Up --> Down: stop, kill then kill -9
  Up --> Down: restart stops first
  Hung --> Down: start clears a bound but silent port
  Up --> ProxyBroken: status finds no setupRequired
```

---

## 10.7 setup-issue-tracking.sh

### Purpose

Sets up issue tracking on the `thoriva/bastion` GitLab group: the label families, `bastion-support` as the group's issue-template project, and the Triage, Components and Team load boards. Dry run by default; `APPLY=1` makes the changes. Safe to re-run, because every step skips what already exists (`support-scripts/setup-issue-tracking.sh:2-9`). See [Chapter 3](03-governance-and-documentation-system.md) for the label scheme and templates.

### Usage

```sh
./support-scripts/setup-issue-tracking.sh                       # dry run: prints "would: ..."
APPLY=1 ./support-scripts/setup-issue-tracking.sh               # apply
TEAM_USERS="alice bob" APPLY=1 ./support-scripts/setup-issue-tracking.sh
```

### Prerequisites

`glab` authenticated against `code.build.smoothglue.io` with rights to manage group labels, boards and settings, and `jq` (`:12`, `:17`, `:26`).

### Variables

| Variable | Default | Meaning | Line |
|---|---|---|---|
| `GITLAB_HOST` | `code.build.smoothglue.io` (exported for `glab`) | GitLab instance | `:12` |
| `GROUP` | `thoriva/bastion` | Group path | `:13` |
| `APPLY` | `0` | `1` makes changing calls | `:14` |
| `TEAM_USERS` | empty: active members with Developer or higher, bots excluded | Usernames for the Team load board | `:15`, `:113-116` |

### Step-by-step walkthrough

1. **Helpers** (`:17-21`). `enc` URL-encodes with `jq @uri`; `log` writes to stderr; `run` executes a changing `glab` call when `APPLY=1` (printing `+ cmd` and the first 300 bytes of the reply) and otherwise prints `would: cmd`. Read-only calls run in both modes.
2. **Cache** (`:23-30`): encoded paths for the group, `bastion-client` and `bastion-engine`; the group's own labels (`include_ancestor_groups=false`, `per_page=100`); `project_label_id` looks up a project label's id by name.
3. **Label functions** (`:32-58`):
   - `new_label name color description`: create a group label unless it exists.
   - `promote project old new color`: if the group label `new` exists, done. Else, if the project has `old`, rename it to `new` with the color, then promote it to a group label. If `old` is gone but `new` exists in the project (renamed by an earlier run), promote that. Otherwise skip.
   - `merge_into project old new`: relabel every issue (all states) carrying project label `old` with `new`, then delete `old`.
4. **Labels** (`:89-102`):
   - `type::enhancement` (`#2F7F9E`); `component:server`, `component:engine`, `component:client`, `component:infra` (`#1F4EBE`); `needs-triage` (`#EF7B45`).
   - From `bastion-client` project labels: `Agents`, `Apps`, `Databases`, `Functions`, `Guardrails`, `Models`, `Skills`, `Storage` become `resource:<lowercase>` (`#525252`); `Administration`, `Cowork`, `Resources`, `User Settings` become `area:administration`, `area:cowork`, `area:resources`, `area:user-settings` (`#717171`).
   - From `bastion-engine`: `security` is promoted unchanged (`#831345`); project labels `bug` and `tech-debt` are merged into the group labels `type::bug` and `type::maintenance`.
5. **Issue templates** (`:104-110`): look up `bastion-support`'s project id; if the group's `file_template_project_id` isn't it, set it. The templates live in `.gitlab/issue_templates` (`README.md:15-18`).
6. **Boards** (`:112-122`). Default `TEAM_USERS` from `groups/<g>/members/all` where `access_level >= 30`, `state == active`, and the username doesn't match `console` or `bot` (`:113-116`). Then `board name lists...` (`:65-85`) creates the board if missing (re-reading its id when applying), reads existing lists through GraphQL (`board_lists`, `:61-64`), and for each missing list either adds a label list (`POST groups/<g>/boards/<id>/lists` with the label's id) or an assignee list (the GraphQL `boardListCreate` mutation with the user's global id).
   - `Development` (no lists), `Triage` (`needs-triage`, `priority::high`, `priority::medium`, `priority::low`), `Components` (the four `component:` labels), `Team load` (one assignee list per user).
7. **Manual step** (`:122`): add Status lists (To do, In progress) to the Development board through the UI.

### Failures and notes

- With `set -euo pipefail` (`:10`), any failing `glab` call stops the script, including a read: looking up a label that doesn't exist for a board list (`:78`).
- The script does not create `priority::high|medium|low`, `type::bug` or `type::maintenance`; it expects them to exist as group labels already (`:101-102`, `:118`).
- Every listing uses `per_page=100` with no pagination (`:26`, `:29`, `:54`, `:114`).
- In dry run, a board that doesn't exist yet reports "would: add ... list" for each list without looking anything up (`:75`).

### Diagram

```mermaid
flowchart LR
  A["Read group labels"] --> B["new_label: type, component, needs-triage"]
  B --> C["promote client and engine project labels"]
  C --> D["merge_into: bug and tech-debt"]
  D --> E{"Template project is bastion-support?"}
  E -- no --> F["PUT file_template_project_id"]
  E -- yes --> G["Boards"]
  F --> G
  G --> H["Development, Triage, Components, Team load"]
  H --> I["Manual: Status lists on Development"]
```

---

## 10.8 analytics-demo.sql

### Purpose

Rebuilds the `analytics_demo` database on `bastion-test-db`, the PostgreSQL RDS instance in Bastion's VPC: dummy sales, marketing, support and US East Coast geospatial data for reports, dashboards, KPIs and maps. It needs Postgres 16 or later with PostGIS. Data runs from January two years back to the end of last month. Rerunning drops and recreates the database and keeps the `analytics_demo` password stored on bastion-dev (`support-scripts/analytics-demo.sql:1-2`, `README.md:38-40`). `bastion-test-db` is PostgreSQL 16.15 on `db.t3.micro`, and its security group admits only bastion-dev (`AWS_DEPLOYMENT.md:137`). See also [Chapter 11](11-guardrails-and-demo-data.md).

### How it is run (header comment, `:3-4`)

Because the database admits only bastion-dev, psql runs there. From the repository root, the operator pastes the `bastion_admin` master password from AWS Secrets Manager (the RDS-managed secret named in the header) at a silent prompt. The one-liner:

1. `read -rs PW` reads the password without echo.
2. `{ printf '%s\n' "$PW"; cat support-scripts/analytics-demo.sql; } | ssh -i ~/.ssh/semoss-validate.pem ec2-user@184.194.161.26 '...'` sends the password as the first line of stdin, followed by the SQL.
3. On bastion-dev: `IFS= read -r PGPASSWORD` consumes the first line. `f=~/analytics-demo.password`; if it is empty or missing, it is created with `umask 077; openssl rand -hex 16`, so the demo password is generated once and kept across reruns.
4. `PGPASSWORD=... DEMO_PW=$(cat $f) docker run --rm -i -e PGPASSWORD -e DEMO_PW postgres:18 psql -h bastion-test-db.cip6ueum4j2w.us-east-1.rds.amazonaws.com -U bastion_admin -d postgres -q` runs psql in a throwaway `postgres:18` container, reading the rest of stdin (the SQL).
5. `unset PW` clears the password locally.

### Variables

| psql variable | Source | Meaning | Line |
|---|---|---|---|
| `pw` | `\getenv pw DEMO_PW` | Password for the `analytics_demo` login; the script quits if unset | `:7-12` |
| `need_role`, `need_grant` | `\gset` from catalog queries | Whether to create the role, and whether the admin must be granted it | `:14`, `:20` |
| `old_pg` | `server_version_num < 170000` | Whether to define `random(int, int)` | `:41` |
| `start_date` | January 1 two years before the current year | First data day | `:45` |
| `end_date` | Last day of the previous month | Last data day | `:46` |

### Step-by-step walkthrough

1. **Safety and inputs** (`:6-12`). `\set ON_ERROR_STOP on` makes any error abort. `DEMO_PW` must be set.
2. **Role** (`:14-23`). Create `analytics_demo` with `LOGIN` if missing; set its password to `:'pw'` every run. An admin that isn't a superuser, such as RDS's master user, must hold the role to create and drop a database it owns, so if `pg_has_role(..., 'USAGE')` and `'SET'` aren't both true, `GRANT analytics_demo TO CURRENT_USER`.
3. **Database** (`:25-26`). `DROP DATABASE IF EXISTS analytics_demo WITH (FORCE)` (disconnecting sessions), then `CREATE DATABASE analytics_demo OWNER analytics_demo`.
4. **PostGIS as admin** (`:27-32`). PostGIS isn't a trusted extension, so the admin installs it before handing over, into a schema `postgis` that `analytics_demo` can only use: `CREATE SCHEMA postgis`, `CREATE EXTENSION postgis SCHEMA postgis`, `GRANT USAGE`. `search_path` is pinned to `pg_catalog` while doing so.
5. **Switch to the demo login** (`:34-38`). `\setenv PGPASSWORD :pw` and `\connect analytics_demo analytics_demo` reconnect, to the same host, as the demo login itself. The comment explains why not `SET ROLE`: a superuser session under `SET ROLE` isn't a boundary, because code the login planted in its database could `RESET ROLE` (commit `d144fba`). The database's default `search_path` becomes `public, postgis`.
6. **Determinism and compatibility** (`:39-46`). `setseed(0.42)` fixes the random sequence for a given date range. On Postgres below 17 (bastion-test-db is 16), define `random(lo int, hi int)`, which Postgres 17 has built in; it is dropped at the end (`:430-432`). Compute `start_date` and `end_date`.
7. **Schema** (`:48-153`). Twelve tables; see the ER diagram and table list below. Geometry is WGS 84 longitude/latitude (SRID 4326); point tables also carry generated `latitude`/`longitude` columns for map visuals that don't read PostGIS (`:48`).
8. **Synthetic data**, in dependency order:
   - **regions** (`:155-156`): six regions, New England, New York, Mid-Atlantic, Capital & Virginia, Carolinas, Georgia & Florida.
   - **study_area** (`:158-159`): one hand-drawn polygon, "US East Coast", that keeps generated points on land and clips region boundaries.
   - **cities** (`:161-182`): 42 metros with state, region, rounded metro population (only used for weighting) and a point.
   - **regions.boundary** (`:184-193`): `ST_VoronoiPolygons` over all city points, extended to the study area, each cell intersected with the study area, joined to the city it contains, unioned per region, polygons extracted and made `MultiPolygon`. The regions tile the coast with no gaps or overlaps.
   - **facilities** (`:195-206`): five fulfillment centers (Worcester, Edison, Hagerstown, Charlotte, Lakeland) assigned to their nearest city with the KNN operator `<->`, plus a "<city> Store" in every metro of a million or more (21 cities by the listed populations), numbered fulfillment centers first.
   - **products** (`:208-217`): 120 products; category by `i % 6` (Laptops, Monitors, Accessories, Audio, Networking, Software), tier name (Lite to Max) by `(i / 6) % 5`; list price random within the category's range, rounded to tens minus 0.01; cost is price times the category's cost ratio.
   - **customers** (`:219-258`): 6,000. Signup dates start 184 days before `start_date` and skew later (`random() ^ 0.7`), so signups speed up over time. Names come from two 24-entry arrays. Segment: 60% Consumer, 30% Small Business, 10% Enterprise. The home city is chosen by cumulative metro population. The location is the first of up to eight random points within 30 km (`ST_Project` on geography, `sqrt` for uniform area density) that falls inside the study area, falling back to the city point. The region is whichever region boundary contains the point. Ids follow signup order, so the customers signed up by a given day are ids 1..k (`:219`). Business names are "<last name> Group/Labs/...". Emails are `first.lastN@example.com`.
   - **orders** (`:260-296`): per day, a volume growing linearly from about 18 to about 45, times a monthly seasonality (peaks of 1.35 and 1.50 in November and December), times 0.8 at weekends, times noise of 0.8 to 1.2. Each order picks a customer from those signed up so far, biased towards newer ids (`k - floor(k * random() ^ 1.5)`), so old customers fade like churn. Channel: Web 50%, Mobile App 25%, Retail Store 15%, Partner 10%. Status: 3% Cancelled, 5% Returned, else Completed. Store orders go to the nearest store and ship the same day; others ship from the nearest fulfillment center in `min(7, 1 + floor(km / 250) + 0..2)` days. An order not yet shipped by `end_date` becomes Processing with no ship date; cancelled orders have no ship date.
   - **order_items** (`:298-314`): lines per order by segment (Consumer 1-3, Small Business 1-4, Enterprise 2-6); product `1 + floor(120 * random() ^ 2)`, so low ids sell more; quantity (Consumer mostly 1, Small Business 1-5, Enterprise 3-15) and discount (Consumer mostly 0, Small Business up to 10%, Enterprise 10-25%) by segment; `unit_price` is the list price.
   - **marketing_spend** (`:316-329`): monthly for five channels (Paid Search, Paid Social, Display, Affiliate, Email) with a base, 35% yearly growth, seasonality and noise; clicks are spend divided by cost per click (±10%); impressions are clicks divided by a CTR of 0.5% to 3.5%.
   - **support_tickets** (`:331-353`): about 8% of orders. Opened 0-10 days after the order (not past `end_date`) between 07:00 and 21:00. Category one of five; priority Low 35%, Medium 40%, High 20%, Urgent 5%. Resolution time is a base of 48, 24, 8 or 3 hours by priority, times 0.2 to 2.2. Tickets resolved after the cutoff have no `resolved_at` and no CSAT; 70% of resolved tickets have a CSAT of 5 minus days taken, ±1, clamped to 1-5.
   - **hex_cells** (`:355-360`): `ST_HexagonGrid(25000, ...)` in Web Mercator (EPSG:3857) over the study area, about 20 km on the ground, kept where they intersect it, transformed back to 4326.
9. **Indexes** (`:362-363`): GiST on `customers.location` and `hex_cells.geom`.
10. **Views and targets** (`:365-428`):
    - `sales_lines`: one row per order line with dates, channel, status, customer, segment, region, product and `net_revenue`, `cost`, `gross_profit`. Its comment says to count revenue only where status is Completed or Processing.
    - `sales_targets` (table) is filled from `sales_lines`: per month and region, actual booked revenue times 0.9 to 1.15, rounded to thousands (`:379-384`).
    - `monthly_kpis`: per month, orders, active customers, new customers, revenue, average order value, gross margin %, return rate %, marketing spend, CAC (spend / new customers), and year-on-year revenue % with `lag(revenue, 12)`.
    - `order_geo`: per order, the facility, ship days, straight-line distance in km, and the route line `ST_MakeLine(facility, customer)`.
    - `hex_sales`: per hexagon with customers, the customers, booked orders and revenue, for heatmaps.
11. **Finish** (`:430-445`): drop the temporary `random(int, int)` on old servers, `ANALYZE` every table, and print a row count per table.

### Roles and grants

| Object | Owner or grant | Line |
|---|---|---|
| Role `analytics_demo` | `LOGIN`, password from `DEMO_PW` | `:16-18` |
| Admin (`bastion_admin`) | Granted `analytics_demo` if it lacks `USAGE` and `SET` on it | `:20-23` |
| Database `analytics_demo` | Owned by `analytics_demo` | `:26` |
| Schema `postgis` and the PostGIS extension | Created by the admin; `analytics_demo` has `USAGE` only | `:30-32` |
| Tables, views, indexes in `public` | Created by, so owned by, `analytics_demo` | `:36-428` |

### ER diagram

```mermaid
erDiagram
  regions ||--o{ cities : "contains"
  regions ||--o{ customers : "homes"
  regions ||--o{ sales_targets : "targets"
  cities ||--o{ facilities : "hosts"
  cities ||--o{ customers : "nearest metro"
  customers ||--o{ orders : "places"
  facilities ||--o{ orders : "fulfils"
  orders ||--|{ order_items : "has lines"
  products ||--o{ order_items : "sold as"
  customers ||--o{ support_tickets : "raises"
  orders |o--o{ support_tickets : "about"
  regions {
    smallint region_id PK
    text region_name
    geometry boundary
  }
  study_area {
    text area_name PK
    geometry boundary
  }
  cities {
    smallint city_id PK
    text city_name
    char state
    smallint region_id FK
    int metro_population
    geometry location
    float8 latitude
    float8 longitude
  }
  facilities {
    smallint facility_id PK
    text facility_name
    text facility_type
    smallint city_id FK
    geometry location
    float8 latitude
    float8 longitude
  }
  customers {
    int customer_id PK
    text customer_name
    text email
    text segment
    smallint region_id FK
    smallint city_id FK
    date signup_date
    geometry location
    float8 latitude
    float8 longitude
  }
  products {
    int product_id PK
    text sku
    text product_name
    text category
    numeric unit_cost
    numeric list_price
  }
  orders {
    int order_id PK
    int customer_id FK
    date order_date
    text channel
    text status
    date ship_date
    smallint facility_id FK
  }
  order_items {
    int order_id PK, FK
    smallint line_no PK
    int product_id FK
    int quantity
    numeric unit_price
    numeric discount_pct
  }
  marketing_spend {
    date month PK
    text channel PK
    numeric spend
    int impressions
    int clicks
  }
  sales_targets {
    date month PK
    smallint region_id PK, FK
    numeric target_revenue
  }
  support_tickets {
    int ticket_id PK
    int customer_id FK
    int order_id FK
    timestamp opened_at
    timestamp resolved_at
    text category
    text priority
    smallint csat
  }
  hex_cells {
    int hex_id PK
    geometry geom
  }
```

### Load order

```mermaid
flowchart TD
  A["Check DEMO_PW, create or update role, grant to admin"] --> B["Drop and create database analytics_demo"]
  B --> C["As admin: schema postgis and extension"]
  C --> D["Reconnect as analytics_demo, setseed, polyfill random"]
  D --> E["Create 12 tables"]
  E --> F["regions, study_area, cities"]
  F --> G["Voronoi region boundaries"]
  G --> H["facilities, products, customers"]
  H --> I["orders, order_items, marketing_spend, support_tickets, hex_cells"]
  I --> J["Indexes and views, sales_targets from sales_lines"]
  J --> K["Drop polyfill, ANALYZE, row counts"]
```

### Failures

| Symptom | Cause |
|---|---|
| `Set DEMO_PW to the analytics_demo password first.` | `DEMO_PW` not passed (`:8-12`) |
| Connection timeout | Not run from bastion-dev; the RDS security group admits only bastion-dev (`:3`) |
| Authentication failure | Wrong `bastion_admin` password pasted (`:4`) |
| `permission denied to create extension` | Run as a user that can't install PostGIS (`:27-31`) |
| Any SQL error | `ON_ERROR_STOP` aborts; the database may be left partly built until the next run (`:6`) |

---

## 10.9 support-scripts/README.md

### Purpose

The folder's index: one H2 per script with a short description and a link to its runbook (`support-scripts/README.md:1-47`), plus a full reference for `semoss-access.py`: prerequisites and target, usage, operational limits and validation (`:49-100`).

### Contents

| Section | Says | Lines |
|---|---|---|
| `bastion-local.sh` | Starts, restarts, stops or checks the local dev server (client, Cowork included); links `LOCAL_DEVELOPMENT.md` | `:3-6` |
| `deploy-bastion-dev.sh` | Deploys merged client, server and engine; links `DEPLOYING_BASTION_DEV.md` | `:8-11` |
| `setup-issue-tracking.sh` | Labels, template project, boards; dry run by default; `APPLY=1`; safe to re-run | `:13-19` |
| `bastion-dev-ssh-access.sh` | Records your name on the port-22 rule of `sg-08df8632edaf1837d` at your IP, via `semoss-access.py`; removes your old address only if named; checks SSH | `:21-30` |
| `check-overlay-api.sh` | Run by the deploy in a base-image container; lists members the image's copies have and Bastion's lack | `:32-36` |
| `analytics-demo.sql` | Rebuilds `analytics_demo` on `bastion-test-db`; psql runs on bastion-dev; the header has the command | `:38-40` |
| `semoss-access.py` | Port 443 on the original SEMOSS group; `SEMOSS_GROUP` and `SEMOSS_PORT` overrides; names in rule descriptions; prerequisites, IAM actions, usage, limits, self-test | `:42-100` |

### Where the README and the scripts disagree

- It says `setup-issue-tracking.sh` sets up the `type::` and `priority::` labels (`:15`); the script creates only `type::enhancement` and relies on `priority::*`, `type::bug` and `type::maintenance` already existing (`setup-issue-tracking.sh:90-102`, `:118`).
- It describes `check-overlay-api.sh` as listing every member the image's copies have and Bastion's lack (`:34-36`); since `9eac876` the script also requires that some kept image class still refers to the member (`check-overlay-api.sh:47-70`).
- It doesn't mention that `semoss-access.py`'s usage docstring is what prints for a bad command, or that `remove` never touches unnamed rules (`semoss-access.py:146-147`, `:172`).
