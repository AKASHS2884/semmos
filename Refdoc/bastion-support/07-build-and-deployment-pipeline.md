# 7. Build and Deployment Pipeline

This chapter tells the whole story of how Bastion code gets from a merged merge request to the running bastion-dev server at <https://bastion-dev.thoriva.com>. It is written for someone new to the project. The mechanics of each script, line by line, are in [Chapter 10, Script Reference](10-script-reference.md); the runbook, troubleshooting and the deployment record are in [Chapter 9](09-deploy-runbook-and-history.md); the AWS host, containers and volumes are in [Chapter 8](08-aws-environment-and-edge.md).

## 7.1 The pipeline in one paragraph

Bastion does not build its own server WAR or its own image from scratch. bastion-dev runs the **upstream SEMOSS image** (`quay.io/semoss/semoss:6.0.0-ubuntu22`, pinned by digest in the instance's `Dockerfile`) with Bastion's work **overlaid** on it: Bastion's compiled Java classes over `WEB-INF/classes`, Bastion's engine files over `/opt/semosshome`, and Bastion's client bundle (`docs/reference/DEPLOYING_BASTION_DEV.md:27-29`). An operator runs one script, `support-scripts/deploy-bastion-dev.sh`, from their workstation. It works out which files are "Bastion's code" by diffing each repository's merged ref against its merge base with upstream, builds the client, uploads everything to the instance, compiles the Java inside a throwaway container of the base image, runs safety checks that prove the overlay won't break the image, and only then backs up, swaps the inputs, rebuilds the local image `semoss:validate` and recreates the `semoss` container. It finishes by checking the live site and printing a rollback command. There is no CI/CD: merging an MR does not deploy it (`DEPLOYING_BASTION_DEV.md:25`, `:194`).

## 7.2 Stages at a glance

| # | Stage | Where | Script lines | Stops the deploy when |
|---|---|---|---|---|
| 1 | Merge to `dev` (engine, server) or `main` (client) | GitLab | — | — |
| 2 | Preflight: support checkout current, fetch, client at ref and clean, SSH works | Workstation | `deploy-bastion-dev.sh:36-53` | Any check fails |
| 3 | Collect Bastion's Java (merge-base diff, `git archive`) | Workstation | `:55-70` | Bastion deleted an upstream file under `src/` |
| 4 | Collect engine overlay files and upstream hashes | Workstation | `:72-91` | Bastion deleted or renamed an upstream `py/`, `meta/` or `project/` file |
| 5 | Client production build | Workstation | `:93-109` | No Node 24, build error, stale `dist`, title not `Bastion` |
| 6 | Upload six files to `/tmp` | Workstation → host | `:111-118` | `scp` fails |
| 7 | Compile Java against the base image's classpath | Throwaway container | `:127-135` | Any `javac` error |
| 8 | Overlay API check (`check-overlay-api.sh`) | Throwaway container | `:137-148` | Bastion's class lacks a member image classes still use |
| 9 | Engine-file hash check | Throwaway container | `:150-162` | The image's copy isn't the upstream version Bastion edited |
| 10 | Notification smss, `Dockerfile` edits, backups | Host, `semoss` container | `:164-187` | — |
| 11 | Swap inputs, write project volume | Host, `semoss` container | `:189-203` | — |
| 12 | `docker build` + `docker compose up -d` | Host | `:207` | `compose up` fails (see the build caveat below) |
| 13 | `DEPLOYED.log`, prune backups, tag base, prune images | Host | `:208-226` | — |
| 14 | Wait for `/Monolith/api/config`, compare live bundle | Workstation → public URL | `:229-240` | No answer in 5 minutes, or bundle mismatch |
| 15 | Print rollback | Workstation | `:242-246` | — |

Everything up to stage 9 is read-only on the instance: "Nothing was changed" is what the script prints when one of those checks fails (`:146`, `:159`).

## 7.3 End-to-end sequence

```mermaid
sequenceDiagram
  autonumber
  participant Dev as Developer
  participant GL as GitLab
  participant Op as Operator workstation
  participant Host as bastion-dev host
  participant Tmp as Throwaway base-image container
  participant Sem as semoss container
  participant Web as Public site via Caddy
  Dev->>GL: Merge MR into engine or server dev, or client main
  Note over GL: Merging does not deploy
  Op->>GL: fetch bastion-support origin main and all remotes of the three clones
  Op->>Op: Check support checkout, client at gitlab/main and clean
  Op->>Host: ssh BatchMode true
  Op->>Op: merge-base diff, git archive Java and engine files, hash upstream copies
  Op->>Op: fnm Node 24, pnpm install, turbo build --force, title check
  Op->>Host: scp src.tgz, client-dist.tgz, engine-overlay.tgz, hashes, check script, Notification.smss
  Op->>Host: ssh bash -s with the REMOTE heredoc
  Host->>Tmp: docker run BASE, javac against WEB-INF classes and lib plus build lib
  Tmp-->>Host: compiled classes in /tmp/bastion-out
  Host->>Tmp: docker run BASE with check-overlay-api.sh
  Tmp-->>Host: empty output means safe
  Host->>Tmp: docker run BASE, sha256sum -c of modified engine files
  Tmp-->>Host: empty output means safe
  Host->>Sem: seed db Notification.smss if missing
  Host->>Host: back up and edit Dockerfile, back up classes dist src engine-overlay
  Host->>Host: swap in new classes, src, dist, engine-overlay
  Host->>Sem: back up then write overlaid project files into the project volume
  Host->>Host: docker build -t semoss:validate
  Host->>Sem: docker compose up -d recreates semoss
  Host->>Host: append DEPLOYED.log, prune backups, tag base, prune images
  loop Up to 60 times, 5 s apart
    Op->>Web: GET /Monolith/api/config
    Web-->>Op: JSON with setupRequired once Tomcat is up
  end
  Op->>Web: GET /packages/client/dist/index.html
  Web-->>Op: bundle name must equal the built one
  Op->>Op: print Live and the rollback command
```

## 7.4 From merge to a deployable ref

### Which branch of which repository

| Layer | Repository | Local clone name the script expects | Deployed ref | What reaches the server |
|---|---|---|---|---|
| client | `bastion-client` | `bastion-client-shell` | `gitlab/main` | Production build of `packages/client`, Cowork included |
| server | `bastion-server` (upstream: Monolith) | `Monolith` | `gitlab/dev` | Every `src/**/*.java` Bastion adds or changes relative to upstream |
| engine | `bastion-engine` (upstream: Semoss) | `Semoss` | `gitlab/dev` | Same as the server, plus every `py/`, `meta/` and `project/` file Bastion adds or changes, except `py/testing` |

Sources: `DEPLOYING_BASTION_DEV.md:19-23`, `deploy-bastion-dev.sh:17-24`.

### Remotes

The script assumes two remotes in each engine and server clone (`deploy-bastion-dev.sh:21-24`):

- `gitlab`: Bastion's GitLab project (`code.build.smoothglue.io/thoriva/bastion/...`). `gitlab/dev` and `gitlab/main` are the deployed refs.
- `origin`: upstream SEMOSS. `origin/dev` is `UPSTREAM_REF`, "same remote name in engine and server" (`:24`).

Cross-check: in the `C:\Bastion` clones used for this knowledge base, `origin` points at GitLab and there is no upstream remote (`git remote -v` in `bastion-engine`, `bastion-server`, `bastion-client`), and the folders are named `bastion-engine`, `bastion-server` and `bastion-client`, not `Semoss`, `Monolith` and `bastion-client-shell`. Deploying from such a workspace needs `ENGINE`, `SERVER`, `CLIENT`, the three `*_REF` variables and an upstream remote for `UPSTREAM_REF`.

### Checkouts

- **Engine and server:** the working tree doesn't matter. Everything is read from the refs with `git diff`, `git archive` and `git show` (`deploy-bastion-dev.sh:5-8`, `:62-68`, `:76-88`, `:113`).
- **Client:** the bundle is built from the working tree, so the checkout must be exactly at `CLIENT_REF` with no modified tracked files (`:44-47`). The runbook recommends a dedicated detached worktree so your feature branch can stay where it is: `git -C bastion-client-shell worktree add ../.worktrees/client --detach gitlab/main` (`DEPLOYING_BASTION_DEV.md:56-60`).
- **bastion-support itself:** must be at or ahead of `origin/main`, so nobody runs an old copy of the script (`:37-42`).

### Reviewing what you are about to deploy

The runbook asks the operator to review the delta first: read the last lines of `~/build/DEPLOYED.log` for the deployed SHAs, `git log` each repository from there to its ref, and in the client run `pnpm test`, `pnpm lint:types` ("none new" against the baseline), `pnpm lint:design`, and Biome on the changed files only (`DEPLOYING_BASTION_DEV.md:62-83`). A separate Java check isn't needed because the script compiles everything before it changes the instance (`:85`).

## 7.5 What counts as "Bastion's code": the merge-base diff

The key idea is that Bastion's engine and server `dev` branches are upstream SEMOSS plus Bastion's commits. The script finds the last upstream commit each branch contains:

```sh
base=$(git -C "$repo" merge-base "$UPSTREAM_REF" "$ref")      # deploy-bastion-dev.sh:62
```

Everything that differs between `base` and the ref is Bastion's. The script turns that into three lists:

| List | Command (simplified) | Used for | Lines |
|---|---|---|---|
| Deleted Java-side files | `git diff --name-only --diff-filter=D base ref -- src` | Stop: an overlay can't delete a class from the image | `:63-64` |
| Added, modified, renamed Java | `git diff --name-only --diff-filter=AMR base ref -- 'src/*.java'` | Exported with `git archive` and compiled | `:65-68` |
| Engine files | `git diff --no-renames --name-only --diff-filter=D|AM|M OV_BASE ENGINE_REF -- py meta project ':(exclude)py/testing'` | Stop on deletes; export adds and modifications; hash the upstream copy of modifications | `:76-89` |

Two consequences follow, and they explain most of the pipeline's rules:

1. **The base image must have been built from that same upstream point.** Bastion's copy of an upstream file was edited from the version at the merge base. If the image holds a newer upstream version, Bastion's copy would roll it back, and Bastion's compiled classes may not match the image's other classes (`:56-58`, `DEPLOYING_BASTION_DEV.md:168`). Stages 7 to 9 check exactly this.
2. **Upstream history must be preserved.** Upstream merges into `dev` must be real merge commits, not squashes, because the script finds Bastion's files from upstream's history (`DEPLOYING_BASTION_DEV.md:171`).

Because the whole set is collected every time, `~/build/classes` is rebuilt from scratch and always matches the ref exactly. Earlier hand patches, which let the server drift from `dev`, can't survive a deploy (`DEPLOYING_BASTION_DEV.md:27`, `deploy-bastion-dev.sh:7-8`). Classes the new set no longer produces are listed and removed (`:186-189`).

## 7.6 Client production build

The client is the only layer built on the workstation (`deploy-bastion-dev.sh:93-109`):

1. **Node 24 from fnm.** The client pins `node >=24.4.0 <25` (cross-check `bastion-client/package.json:42-45`), but pnpm only warns on a mismatch, so the script asks fnm for Node 24's `bin` directory and puts it first on `PATH` (`:94-98`). `NODE_BIN` overrides it.
2. **Install and build.** `pnpm install --frozen-lockfile`, then `pnpm turbo run build --force --filter=@semoss/client --output-logs=errors-only` (`:103-104`). `--force` matters: turbo's cache is shared by every worktree of the clone, and on 2026-09-30 a cached day-old `dist/` was shipped (`:99-101`). Turbo also rebuilds `libs/ui` this way (`DEPLOYING_BASTION_DEV.md:164`).
3. **Prove it is new.** `dist/index.html` must be newer than a marker touched before the build (`:102`, `:105-106`).
4. **Prove it is Bastion.** `index.html` must contain `<title>Bastion</title>` (`:107-109`). The old `semoss-ui` clone shares the remote and package name (`@semoss/client`), and its build says SEMOSS; it reached bastion-dev once, on 2026-09-23 (`DEPLOYING_BASTION_DEV.md:99`).

The standalone Playground app is retired: Cowork lives in the client, and `~/build/playground-dist` stays as last deployed because the `Dockerfile` still `COPY`s it (`deploy-bastion-dev.sh:204-205`, commit `f3511ff`).

## 7.7 Compiling server and engine against the base image

The Java from both repositories is compiled together, on the instance, inside a throwaway container of the base image (`deploy-bastion-dev.sh:127-135`):

```sh
docker run --rm --user "$(id -u)" --entrypoint sh \
  -v /tmp/bastion-src:/src:ro -v /tmp/bastion-out:/out -v "$PWD/lib:/extra:ro" "$BASE" \
  -c 'W=$TOMCAT_HOME/webapps/Monolith/WEB-INF && cd /src &&
      javac -nowarn -proc:none -d /out -cp "$W/classes:$W/lib/*:/extra/*" $(find src -name "*.java")'
```

- **Why the base image and not the running container:** the classpath is then exactly the one the classes will run on. The running `semoss` container carries earlier overlays and, while `FROM` is moving, the old image (`:128-130`).
- **Classpath:** the Monolith webapp's `WEB-INF/classes` and `WEB-INF/lib/*` in the image, plus `~/build/lib`, which holds AWS modules the image lacks (`:130`, `AWS_DEPLOYMENT.md:174`).
- **`$TOMCAT_HOME`** comes from the image, so the Tomcat path is never hard-coded. A hard-coded path in an old copy of the script once produced an empty classpath and 21,000 `javac` errors (`:37-38`, `DEPLOYING_BASTION_DEV.md:151`).
- **`BASE`** is `BASE_IMAGE` if set, otherwise the `Dockerfile`'s current `FROM` (`:124`). A new base image is pulled on first use.

A compile error ends the deploy here, with nothing changed on the instance (`:127`).

## 7.8 Overlay safety checks

An overlay replaces files in an image that Bastion didn't build. Three checks make sure the replacement is safe, and all three run against the **pristine** base image, never the running container.

| Check | Question it answers | How | Why it exists |
|---|---|---|---|
| Compile | Does Bastion's code link against the image's libraries and classes? | `javac` with the image's classpath (`:133-135`) | Catches API drift at build time |
| Overlay API (`check-overlay-api.sh`) | Does each replaced class still provide every member that other image classes use? | `javap` dumps of the image's copy and Bastion's copy, generics erased, compared with `comm`; each missing member is kept only if its name occurs in the constant pool of a kept image class (`check-overlay-api.sh:23-70`) | On 2026-09-25 an older `SecurityProjectUtils` without a member the image called took down every agent with `NoSuchMethodError` (`check-overlay-api.sh:11-12`) |
| Engine-file hashes | Is the image's copy of each upstream engine file Bastion modified still exactly the version Bastion edited? | SHA-256 of `git show OV_BASE:<file>` on the workstation, checked with `sha256sum -c` in the image's `/opt/semosshome` (`deploy-bastion-dev.sh:84-89`, `:150-162`) | Otherwise Bastion's copy would silently roll back a newer upstream file |

The API check deliberately ignores members no kept class names, because the image's engine jar shades the AWS SDK (`shaded.software.amazon`) while the overlay compiles against the unshaded SDK, so AWS-typed members always look different (`check-overlay-api.sh:14-18`). See [Chapter 10](10-script-reference.md#check-overlay-apish) for the algorithm.

When a check fails, the script names both ways forward: keep upstream classes and files unmodified (put new code in new classes), or move `FROM` to an image built from Bastion's upstream point (`deploy-bastion-dev.sh:146`, `:159`).

## 7.9 Image layering: what `semoss:validate` is made of

`semoss:validate` is built on the instance from `~/build/Dockerfile`. That `Dockerfile` is not tracked in any repository; what is known comes from the script's edits and the runbooks.

| Layer | Source in `~/build` | Destination in the image | Managed by | Evidence |
|---|---|---|---|---|
| `FROM` | — | upstream SEMOSS image, by digest | Script rewrites it to `BASE` | `deploy-bastion-dev.sh:173`, `AWS_DEPLOYMENT.md:37-38` |
| Bastion classes | `classes/` | `${TOMCAT_HOME}/webapps/Monolith/WEB-INF/classes` (over the image's copy) | Script (content, and the Tomcat path in `COPY`) | `DEPLOYING_BASTION_DEV.md:27`, `deploy-bastion-dev.sh:171-173`, `check-overlay-api.sh:21` |
| AWS modules | `lib/` | Input to the image; also on the compile classpath | Hand-placed | `AWS_DEPLOYMENT.md:174`, `deploy-bastion-dev.sh:130` |
| Client bundle | `dist/` | Served at `/packages/client/dist/` (Tomcat path under `${TOMCAT_HOME}`; the exact `COPY` line isn't in the repo) | Script (content, Tomcat path) | `AWS_DEPLOYMENT.md:50`, `deploy-bastion-dev.sh:173`, `:236` |
| Engine overlay | `engine-overlay/` | `/opt/semosshome/` (`--chown=1001:1001`) | Script adds or widens the line | `deploy-bastion-dev.sh:176-181` |
| Notification flag | — | `RUN printf "NOTIFICATION_DATABASE_ENABLED\ttrue\n" >> /opt/semosshome/RDF_Map.prop` | Script appends once | `deploy-bastion-dev.sh:174-175` |
| Playground | `playground-dist/` | Frozen build of the retired Playground | Not managed | `DEPLOYING_BASTION_DEV.md:31` |
| Desktop | `desktop-dist/` | Bastion Desktop DMG | Not managed | `DEPLOYING_BASTION_DEV.md:31` |
| Portal origin | — | `PORTAL_ORIGIN=https://apps.bastion-dev.thoriva.com` (since 2026-11-12) | Not managed | `DEPLOYING_BASTION_DEV.md:31` |

`~/build/src` is the record of the Java sources that produced `classes` (`DEPLOYING_BASTION_DEV.md:27`). The script rewrites only `FROM`, the Tomcat paths in `COPY` lines, and its own notification and overlay lines, so the unmanaged lines survive every deploy (`DEPLOYING_BASTION_DEV.md:31`).

```mermaid
flowchart BT
  L0["FROM upstream SEMOSS image, pinned by digest"]
  L1["COPY classes over Monolith WEB-INF/classes"]
  L2["COPY lib, AWS modules the image lacks"]
  L3["COPY dist, the Bastion client bundle"]
  L4["COPY engine-overlay over /opt/semosshome"]
  L5["RUN append NOTIFICATION_DATABASE_ENABLED to RDF_Map.prop"]
  L6["Unmanaged lines: playground-dist, desktop-dist, PORTAL_ORIGIN"]
  IMG["Image semoss:validate"]
  L0 --> L1 --> L2 --> L3 --> L4 --> L5 --> L6 --> IMG
  V1[("Volume db: Notification.smss and H2 data")] -.-> RUN["Container semoss"]
  V2[("Volume project: platform projects, overlaid in place")] -.-> RUN
  IMG --> RUN
```

The order of `COPY` lines in the real `Dockerfile` is not documented; the diagram shows the layers, not their exact order.

### Why the project volume needs special handling

`/opt/semosshome/project` is the persistent `semoss_project` volume, and a volume hides whatever the image has at that path. Copying `engine-overlay/project/...` into the image therefore has no visible effect. So the script also writes those files into the volume through the running container, after backing up the volume's current copies (`deploy-bastion-dev.sh:194-203`). Until it did, the App Building agent kept the base image's `node-builder` tools and published every app to the Store (`DEPLOYING_BASTION_DEV.md:29`).

### Why notifications need two steps

The image's startup scripts have no switch for the Notification database. The script seeds `db/Notification.smss` (from the engine at `ENGINE_REF`) into the persistent `db` volume once, then turns the flag on in the image's `RDF_Map.prop` at build time. The smss goes first because the server refuses to start with the flag on and no smss (`deploy-bastion-dev.sh:164-175`). Notifications live in H2 on that volume, not in PostgreSQL (`DEPLOYING_BASTION_DEV.md:191`).

## 7.10 File flow

```mermaid
flowchart LR
  subgraph WS["Workstation"]
    R1["engine and server refs"] -->|"git archive"| S1["STAGE/java/src"]
    R2["engine ref py meta project"] -->|"git archive"| S2["STAGE/overlay"]
    R3["engine OV_BASE copies"] -->|"shasum"| S3["overlay-upstream.sha256"]
    R4["engine ref db/Notification.smss"] -->|"git show"| S4["STAGE/Notification.smss"]
    R5["client working tree"] -->|"turbo build"| S5["packages/client/dist"]
    S1 --> T1["src.tgz"]
    S2 --> T2["engine-overlay.tgz"]
    S5 --> T3["client-dist.tgz"]
  end
  subgraph HT["bastion-dev /tmp"]
    H1["/tmp/src.tgz"]
    H2["/tmp/engine-overlay.tgz"]
    H3["/tmp/client-dist.tgz"]
    H4["/tmp/overlay-upstream.sha256"]
    H5["/tmp/check-overlay-api.sh"]
    H6["/tmp/Notification.smss"]
    H7["/tmp/bastion-out"]
  end
  subgraph HB["~/build"]
    B1["classes"]
    B2["src"]
    B3["dist"]
    B4["engine-overlay"]
    B5["Dockerfile"]
    B6["*.bak-TS and project.bak-TS.tgz"]
    B7["DEPLOYED.log"]
  end
  subgraph IM["Image and volumes"]
    I1["WEB-INF/classes"]
    I2["client bundle"]
    I3["/opt/semosshome overlay"]
    I4["project volume"]
    I5["db volume"]
  end
  T1 -->|"scp"| H1
  T2 -->|"scp"| H2
  T3 -->|"scp"| H3
  S3 -->|"scp"| H4
  S4 -->|"scp"| H6
  H1 -->|"javac in base container"| H7
  H7 -->|"mv"| B1
  H1 -->|"tar x"| B2
  H3 -->|"tar x"| B3
  H2 -->|"tar x"| B4
  H4 -.->|"sha256sum -c"| I3
  H5 -.->|"overlay check"| H7
  B1 -->|"docker build"| I1
  B3 -->|"docker build"| I2
  B4 -->|"docker build"| I3
  B4 -->|"docker exec tar"| I4
  H6 -->|"docker exec cat"| I5
```

## 7.11 Recreating the container

`docker compose up -d` in `~/build` recreates only the `semoss` service, because only its image changed. PostgreSQL, Caddy and the named volumes are untouched (`DEPLOYING_BASTION_DEV.md:105`). The site is down for about a minute while Tomcat starts (`DEPLOYING_BASTION_DEV.md:110`). Anything inside the container but outside a volume, such as Tomcat logs and the Playwright browser cache, resets (`AWS_DEPLOYMENT.md:159`).

**Caveat.** The build and the recreate are one line, `docker build -q -t semoss:validate . >/dev/null && docker compose up -d` (`deploy-bastion-dev.sh:207`). Under `set -e`, a failing command on the left of `&&` doesn't stop the script, so a failed build skips the recreate but the script carries on to `DEPLOYED.log` and pruning. The bundle check below catches this only if the client bundle changed.

## 7.12 Verification

The script checks two things from the workstation (`deploy-bastion-dev.sh:229-240`):

1. **The server answers as Bastion.** It polls `https://bastion-dev.thoriva.com/Monolith/api/config` up to 60 times, 5 seconds apart, for `"setupRequired"`, which Bastion's server reports and upstream's doesn't (`AWS_DEPLOYMENT.md:59`).
2. **The live client is the new build.** The `assets/index-*.js` name in the live `/packages/client/dist/index.html` must equal the one just built. Caddy sends `Cache-Control: no-cache` for these pages, so a stale `index.html` is not served from a browser or proxy cache (`AWS_DEPLOYMENT.md:157`).

It warns, without failing, if `/api/config` doesn't report `"notificationEnabled":true`. The runbook adds a log scan for `SEVERE` or `Exception` since the restart, a list of harmless startup messages, and a signed-in check of the deployed feature (`DEPLOYING_BASTION_DEV.md:112-129`).

Neither check proves which server commit is running; `DEPLOYED.log` records what the script intended to deploy (`deploy-bastion-dev.sh:210-213`).

## 7.13 Rollback

Every deploy makes a matching set of backups in `~/build`, all suffixed with the same UTC timestamp `TS`: `classes.bak-TS`, `dist.bak-TS`, `src.bak-TS`, `engine-overlay.bak-TS` (empty on the first run), `Dockerfile.bak-TS`, and `project.bak-TS.tgz` with the volume's previous copies of the overlaid `project/` files (`deploy-bastion-dev.sh:170`, `:183-185`, `:201`). The script prints the exact rollback command at the end (`:242-246`):

```sh
ssh -i ~/.ssh/semoss-validate.pem ec2-user@184.194.161.26 'cd ~/build && rm -rf classes dist src engine-overlay && mv classes.bak-<TS> classes && mv dist.bak-<TS> dist && mv src.bak-<TS> src && mv engine-overlay.bak-<TS> engine-overlay && mv Dockerfile.bak-<TS> Dockerfile && docker exec -i semoss tar xzf - -C /opt/semosshome < project.bak-<TS>.tgz && docker build -q -t semoss:validate . && docker compose up -d'
```

What a rollback does and doesn't do:

| Restored | Not restored |
|---|---|
| Classes, client bundle, source record, engine overlay | `project/` files Bastion newly added stay in the volume (`deploy-bastion-dev.sh:196-197`) |
| The `Dockerfile`, including the old `FROM` (`DEPLOYING_BASTION_DEV.md:173`) | The seeded `db/Notification.smss` |
| The volume's previous copies of changed `project/` files | `DEPLOYED.log`: add a line by hand saying what you rolled back and why (`DEPLOYING_BASTION_DEV.md:139`) |
| — | Database changes: data lives in named volumes and PostgreSQL. A newer SEMOSS may migrate system databases at startup, which this rollback doesn't undo (`DEPLOYING_BASTION_DEV.md:172`) |

The old base image is still available for the rollback's rebuild, because every base the script uses stays tagged on the instance (`deploy-bastion-dev.sh:222-225`).

## 7.14 Pruning

Unbounded backups and old images had filled 62% of the 50 GiB disk by 2026-10-22: 574 backups (9 GB) and 155 old images (10 GB) (`DEPLOYING_BASTION_DEV.md:141`). Since `1e8acdc` the script ends each deploy with (`deploy-bastion-dev.sh:216-226`):

1. For each backup kind (`classes`, `dist`, `src`, `engine-overlay`, `Dockerfile`, `project`, and any other `*.bak-*` in `~/build`), keep the three newest and delete the rest. A rollback command older than three deployments no longer works; `ls -d ~/build/*.bak-*` shows what's left.
2. `docker tag "$BASE" "${BASE%@*}"` so a base pulled by digest has a tag and isn't treated as dangling. Quay prunes snapshot tags, so a deleted base might not be pullable again (`:222-224`).
3. `docker image prune -f` and `docker builder prune -f`: untagged images, whose layers would otherwise linger as build cache, and the build cache itself.

Old base images are never deleted automatically: "delete old ones by hand if disk gets tight" (`:224`). Don't remove the image `semoss:validate` is built on even though `docker system df` lists it as reclaimable (`AWS_DEPLOYMENT.md:237`).

## 7.15 What the overlay can and cannot deploy

| Change | Deployed by the script? | Why | Evidence |
|---|---|---|---|
| Client code in `bastion-client` | Yes, as a fresh production build | — | `deploy-bastion-dev.sh:93-109` |
| New Java class under `src/` | Yes | Added files are collected | `:65` |
| Modified upstream Java class | Yes, if it keeps every member image classes use | API check | `:137-148` |
| Deleted upstream file under `src/` | No | An overlay can't remove a class | `:63-64` |
| Renamed upstream Java file | Partly: the new file deploys, the old class stays in the image | The Java diff doesn't use `--no-renames` | `:63`, `:65` |
| Non-Java file under `src/` (properties, XML) | No, silently | Only `*.java` is collected | `:65` |
| `pom.xml` dependency changes | No | The image's jars are fixed | `DEPLOYING_BASTION_DEV.md:192` |
| Added or modified `py/`, `meta/`, `project/` file | Yes, if the image's copy is the upstream version Bastion edited | Hash check | `:80-89`, `:150-162` |
| Deleted or renamed upstream `py/`, `meta/`, `project/` file | No | An overlay can't remove the image's copy | `:78-79` |
| `py/testing` | No | Excluded; nothing runs tests on the instance | `:73-77` |
| Python packages | No | The image's virtualenv is fixed | `DEPLOYING_BASTION_DEV.md:192` |
| Other engine files (resources, other `db/` entries, `RDF_Map.prop` beyond the notification flag) | No | Outside the overlay paths | `DEPLOYING_BASTION_DEV.md:192` |
| `docker-compose.yml`, `.env`, `Caddyfile` | No | Edited on the instance; `docker compose up -d` or a Caddy reload applies them | `AWS_DEPLOYMENT.md:183-192` |
| A `dev` branch that merged newer upstream | Only with `BASE_IMAGE` set to an image built from that upstream point | The compile and both checks fail against an older image, by design | `DEPLOYING_BASTION_DEV.md:166-190` |

```mermaid
flowchart TD
  Q0{"What does the change touch?"}
  Q0 -->|"bastion-client"| OKC["Deployable: client build"]
  Q0 -->|"Java under src"| Q1{"Deletes or renames an upstream file?"}
  Q0 -->|"py, meta or project"| Q4{"Deletes or renames an upstream file?"}
  Q0 -->|"pom, Python packages, other engine files, resources"| NO1["Not deployable by overlay: needs a new base image"]
  Q0 -->|"compose, env, Caddyfile"| MAN["Edit on the instance by hand"]
  Q1 -->|"yes"| NO2["Stopped: can't remove from image"]
  Q1 -->|"no"| Q2{"Only .java files?"}
  Q2 -->|"no"| WARN["Non-Java files are silently left out"]
  Q2 -->|"yes"| Q3{"Compiles against base image classpath?"}
  Q3 -->|"no"| Q6{"Missing symbols are upstream classes?"}
  Q6 -->|"yes"| MOVE["dev is ahead of FROM: deploy with BASE_IMAGE"]
  Q6 -->|"no"| FIX["Fix the code and merge again"]
  Q3 -->|"yes"| Q5{"Replaced classes keep members image classes use?"}
  Q5 -->|"no"| NEWC["Leave upstream class unchanged, put code in a new class, or move FROM"]
  Q5 -->|"yes"| OKJ["Deployable"]
  Q4 -->|"yes"| NO3["Stopped: needs a rebuilt base image"]
  Q4 -->|"no"| Q7{"In py/testing?"}
  Q7 -->|"yes"| SKIP["Not deployed"]
  Q7 -->|"no"| Q8{"Image copy equals the upstream version Bastion edited?"}
  Q8 -->|"no"| REB["Rebase onto the image copy, or move FROM"]
  Q8 -->|"yes"| OKE["Deployable, project files also go into the volume"]
```

## 7.16 Moving the base image, and the current blocker

The overlay only works while the merge base of engine and server `dev` with upstream is the commit the `FROM` image was built from (`DEPLOYING_BASTION_DEV.md:168`). Moving to a newer image means: find the image's upstream commits, merge exactly those into both `dev` branches with merge commits, back up with `semoss` stopped (EBS snapshot, `pg_dumpall`, volume tarballs), then deploy with `BASE_IMAGE=<image>` so the compile and both checks run against it before anything changes (`DEPLOYING_BASTION_DEV.md:170-175`). See [Chapter 9](09-deploy-runbook-and-history.md) for the procedure.

**Current state (as documented on 2026-11-18).** On 2026-11-17 upstream `dev` (not a release) was merged into both `dev` branches: engine `8a0563bd62`, 67 commits past `v6.0.0`, and server `1f0d70a3`, 17 past. bastion-dev still runs the 6.0.0 base with engine `9e659bcab3` and server `1f818202`. Against 6.0.0, `dev` fails to compile with 583 errors. On 2026-11-18 the team kept the merges, so the next server and engine deploy needs a matching base image: the nightly `quay.io/semoss/semoss-dev:6.1.0-SNAPSHOT-ubuntu22-2026-11-17` (pinned by digest, already tagged on the instance, against which `dev` compiles and passes both checks) or a future 6.1.0 release. Until then, deploy only the client, or set `ENGINE_REF=9e659bcab3 SERVER_REF=1f818202` (`DEPLOYING_BASTION_DEV.md:177-186`). The 2026-11-18 client hotfix was deployed by hand, not by the script (`DEPLOYING_BASTION_DEV.md:198-212`).

## 7.17 How the local dev loop relates

`support-scripts/bastion-local.sh` is the inner loop; `deploy-bastion-dev.sh` is the outer one.

| | Local dev loop | Deploy |
|---|---|---|
| Script | `bastion-local.sh` | `deploy-bastion-dev.sh` |
| Client source | Working tree of any branch (`bastion-local.sh:85` prints which) | Exactly `CLIENT_REF`, clean (`deploy-bastion-dev.sh:44-47`) |
| Client build | Vite dev server with hot reload, `--mode development`, port 5173 (`bastion-local.sh:55-57`) | `turbo run build --force`, production `dist` (`deploy-bastion-dev.sh:103-104`) |
| Server and engine | bastion-dev's, reached through Vite's `/Monolith` proxy to `ENDPOINT` in `packages/client/.env` (`LOCAL_DEVELOPMENT.md:21`) | Compiled from the refs and overlaid |
| Node | fnm `24.18.0` or Node 24 on `PATH` (`bastion-local.sh:13`, `:25-34`) | fnm Node 24 or `NODE_BIN` (`deploy-bastion-dev.sh:96`) |
| Health check | `/Monolith/api/config` contains `setupRequired` through the proxy (`bastion-local.sh:70`) | The same endpoint on the public URL (`deploy-bastion-dev.sh:232`) |

So a client change can be tried locally against the real bastion-dev backend before it is merged and deployed. A server or engine change can't be tried this way: the local loop always uses the deployed backend. Use a separate client worktree for deploying, so the deploy's detached checkout doesn't disturb the branch you develop on (`DEPLOYING_BASTION_DEV.md:56-60`, `LOCAL_DEVELOPMENT.md:41`). See [Chapter 6](06-onboarding-and-local-development.md).

## 7.18 How the pipeline evolved

```mermaid
timeline
  title deploy-bastion-dev.sh and check-overlay-api.sh
  2026-09-25 : Runbook and script created : Client title check against the stale clone : Overlay API check after the NoSuchMethodError outage : In-app notifications
  2026-09-28 : Client built on Node 24
  2026-09-30 : Client always rebuilt with turbo force
  2026-10-05 : Retired Playground no longer built
  2026-10-08 : Engine Python overlay : Model catalog overlay : API check compares erased signatures : API check blocks only members still referred to
  2026-10-22 : Only the last three backups kept
  2026-11-04 : Platform projects written into the project volume
  2026-11-05 : BASE_IMAGE moves FROM, Tomcat path from TOMCAT_HOME
  2026-11-18 : Refuses a stale bastion-support checkout : Base image kept tagged
```

Sources: `git log -- support-scripts/deploy-bastion-dev.sh support-scripts/check-overlay-api.sh` (commits `5d14a62`, `4fc038f`, `34efbbc`, `d7a44e1`, `028fe21`, `1e3907e`, `f3511ff`, `e1fbbbd`, `a8b88a2`, `46be3e2`, `9eac876`, `1e8acdc`, `a121b84`, `17e13da`, `b6bdef2`).

## 7.19 Summary for a newcomer

- **Merging is not deploying.** Someone runs `deploy-bastion-dev.sh` from a workstation; there is no CI/CD.
- **"Bastion's code" is the diff from the merge base with upstream.** Only added and changed Java under `src/` and engine files under `py/`, `meta/` and `project/` travel.
- **The base image is the contract.** Everything is compiled and checked against the exact image in `FROM`. When `dev` takes newer upstream, the base image has to move with it.
- **Nothing changes on the instance until the compile and all checks pass.** Then the script backs up, swaps, rebuilds `semoss:validate` and recreates only the `semoss` container.
- **Rollback is one printed command**, valid for the last three deployments.
- **Deletes, resources, dependencies and Python packages are out of scope** for the overlay.
