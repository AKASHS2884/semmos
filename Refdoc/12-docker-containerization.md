# 12 — Docker Containerization

This document explains every image and compose file, how the images are layered, what is inside the runtime image, how to build images locally, how containers are configured and persisted, and how to debug them. How to *run* the stacks step by step is in [13-local-development.md](13-local-development.md); deploying to bastion-dev and AWS is in [15-deployment-dev-and-aws.md](15-deployment-dev-and-aws.md).

Key fact first: **all Dockerfiles, compose files and image workflows are unchanged upstream SEMOSS**, and the upstream images contain upstream SEMOSS code, not Bastion code. Bastion code reaches a container in only two ways: the local `local-monolith` image (server WAR layered on an upstream image) and the overlay build on bastion-dev.

Sources: `bastion-engine/docker/*`, `bastion-engine/docker-compose-examples/*`, `bastion-server/local-docker-testing/*`, `bastion-engine/docs/cloud_and_cluster/*`, `_working/analysis-containers.md`. Docker was not running during analysis, so image sizes are `Unverified`.

## 1. Inventory

| File | Kind | Notes |
| --- | --- | --- |
| `bastion-engine/docker/Dockerfile.tomcat` | Builder → `quay.io/semoss/tomcat-builder` | Ubuntu 22.04, Zulu JDK 25, Tomcat 11.0.27, Maven 3.10.0, optional BC-FIPS |
| `bastion-engine/docker/Dockerfile.python` | Builder → `quay.io/semoss/python-builder` | uv, CPython 3.14, `semossvenv` |
| `bastion-engine/docker/Dockerfile.ubuntu22.04` | Final runtime image (reference) | Used by the compose examples |
| `Dockerfile.ubuntu24.04`, `Dockerfile.ubuntu26.04` | Final | Newer Ubuntu bases |
| `Dockerfile.ubi8`, `Dockerfile.ubi9` | Final | Red Hat UBI; no Playwright |
| `Dockerfile.al2023` | Final | Amazon Linux 2023; fakechroot built from source; no Playwright |
| `Dockerfile.nvidia.cuda.12.5.1.ubuntu22.04` | Final | CUDA runtime, GPU Python; no Playwright |
| `Dockerfile.dind` | Utility | Ubuntu + Docker CE for CI jobs |
| `FIPS.README.md`, `SSHJ-FIPS.md`, `update_ensurepip.py` | Docs / helper | FIPS design; pip bootstrap fix |
| `bastion-server/local-docker-testing/Dockerfile` (+ `.fips`) | Local image `local-monolith` (`-fips`) | Local WAR on the published image |
| `createLocalDockerScript.sh`, `createLocalFipsDockerScript.sh`, `fips-check.sh` | Scripts | Maven + `docker build` + Trivy; FIPS check |
| `bastion-engine/docker-compose-examples/semoss-with-postgres{,-minio,-minio-redis,-minio-zk}.yml` | Compose | Published upstream image |
| `bastion-engine/docker-compose-examples/engines/*.yml` | Compose | Optional services (Chroma, Weaviate, OpenSearch, pgvector, ClickHouse, MinIO, SFTP, mail, unoserver, node-builder) |
| `bastion-server/local-docker-testing/local-docker-compose{,-fips}/*.yml`, `init.sql`, `init-bucket.sh` | Compose | `image: local-monolith` |
| bastion-dev `~/build/Dockerfile`, `docker-compose.yml`, `Caddyfile` | Host-only | Not in any repo |

The client repo has no Dockerfile; there is no separate client or Nginx container. No repo has a `.dockerignore`.

## 2. Image hierarchy

```mermaid
flowchart TD
  UB["ubuntu:22.04<br/>public.ecr.aws/docker/library"] --> TB["quay.io/semoss/tomcat-builder<br/>11.0.27 / 11.0.27-fips"]
  UB --> PB["quay.io/semoss/python-builder<br/>3.14-cpu / 3.14-gpu"]
  SA[("github.com/SEMOSS/semoss-artifacts<br/>update_latest_dev.sh")]
  MVN[("Maven Central / Sonatype<br/>upstream org.semoss artifacts")] --> SA
  TB -- "COPY /opt, JDK, Copilot CLI" --> OS
  PB -- "COPY /usr/lib/python" --> OS
  SA -- "engine, Monolith WAR, SemossWeb, semosshome" --> OS
  subgraph OS["Final images: quay.io/semoss/semoss-dev (snapshot) or quay.io/semoss/semoss (release)"]
    U22[ubuntu22]
    U24[ubuntu24]
    U26[ubuntu26]
    UBI8[ubi8]
    UBI9[ubi9]
    AL[al2023]
    CUDA[ubuntu22-cuda]
  end
  U22 -- "FROM 6.1.0-SNAPSHOT-ubuntu22-latest" --> LM["local-monolith (local only)"]
  U22 -- "FROM ...-fips-latest" --> LMF["local-monolith-fips (local only)"]
  U22 -. "FROM pinned 6.0.0 digest (host-only Dockerfile)" .-> SV["semoss:validate (bastion-dev)"]
  WAR["bastion-server target/monolith-*.war<br/>(includes bastion-engine shaded jar)"] --> LM
  WAR --> LMF
  OVL["deploy-bastion-dev.sh overlays:<br/>classes, engine-overlay, client dist, lib"] -.-> SV
```

How to read it:
- Two builder images supply the JDK/Tomcat/Maven layer and the Python layer.
- Each final OS image copies from both builders and, at build time, clones `semoss-artifacts` and runs `update_latest_dev.sh`, which downloads the published **upstream** engine, Monolith WAR, SemossWeb client and semosshome (`Dockerfile.ubuntu22.04:46-79`, `FIPS.README.md:163-170`).
- Bastion-specific images exist only locally (`local-monolith`) and on bastion-dev (`semoss:validate`). Dotted inputs are not in any repo.

### 2.1 Tags and registries

| Image | Tag pattern | Built by |
| --- | --- | --- |
| `quay.io/semoss/tomcat-builder` | `11.0.27[-fips]`, release `11.0.27-<VERSION>[-fips]` | upstream GitHub Actions `tomcat-builder.yml` |
| `quay.io/semoss/python-builder` | `3.14-cpu`, `3.14-gpu`, release `-<VERSION>` | `python-builder.yml` (weekly, cpu only) |
| `quay.io/semoss/semoss-dev` | `<VERSION>-SNAPSHOT-<os>[-fips]-YYYY-MM-DD` and `...-latest` | per-OS workflows, nightly |
| `quay.io/semoss/semoss` | `<VERSION>-<os>[-fips]` (e.g. `6.0.0-ubuntu22`) | per-OS workflows on release |
| `local-monolith`, `local-monolith-fips` | `latest` | developer scripts |
| `semoss:validate` | fixed | `deploy-bastion-dev.sh` on the host (arm64) |

Upstream images are multi-arch (amd64 + arm64). Snapshot tags are pruned by Quay over time; pin by digest for anything long-lived (bastion-dev does).

## 3. Inside the runtime image (`Dockerfile.ubuntu22.04`)

Stages: `tomcat_builder` (adds the GitHub Copilot CLI), `mavenpuller` (clones semoss-artifacts, fills `/opt/semosshome` and `webapps`, creates user 1001), `final`.

| Item | Value |
| --- | --- |
| JDK | Zulu 25 at `/usr/lib/jvm/zulu25` |
| Tomcat | `/opt/apache-tomcat-11.0.27` (`TOMCAT_HOME`); `start.sh` = `exec catalina.sh run` (foreground PID 1) |
| Webapps | `Monolith` (exploded WAR, context `/Monolith`) and `SemossWeb` (client) |
| SEMOSS home | `/opt/semosshome` (`RDF_Map.prop`, `db/`, `project/`, `config/`, `js/node_env`) |
| Start scripts | `/opt/semoss-artifacts/artifacts/scripts` on PATH: `runCS.sh`, `runConfiguration.sh`, `setMaxPostSize.sh`, `build_chroot_template.sh`, `update_latest_dev.sh` |
| Python | `/usr/lib/python/semossvenv` (CPython 3.14), first on PATH |
| Node | 24.22.1 at `/opt/node` (`NODE_HOME`) |
| Tools | rclone, Copilot CLI, Playwright system deps (Ubuntu images only), debootstrap/fakechroot (chroot sandbox at `/opt/chroot`), vim, nano, lsof |
| User | `USER 1001` (user `default`, group 0, OpenShift-friendly) |
| Port | Tomcat 8080 (not declared with `EXPOSE`) |
| Volumes, healthcheck | none declared |
| CMD | `bash -c "exec $TOMCAT_HOME/bin/start.sh"` — compose overrides it with `runCS.sh` so environment variables are applied |
| JVM memory, debug | Not set in any repo file; heap defaults to the JDK container default (~25% of the memory limit) unless semoss-artifacts scripts set it (`Unverified`) |
| Tomcat env substitution | `setenv.sh` enables `EnvironmentPropertySource`, so `${VAR}` in `server.xml`/`context.xml` reads container env |

Other OS variants: Ubuntu 24/26 drop a few apt packages; UBI 8/9 use yum and EPEL and have no Playwright or debootstrap; AL2023 builds fakechroot from source and has no Playwright; CUDA uses `nvidia/cuda:12.5.1-runtime-ubuntu22.04` and `python-builder:3.14-gpu` (which the weekly job does not build). Images without Playwright probably cannot run browser automation or PDF export (`Unverified`).

## 4. The local image `local-monolith`

`bastion-server/local-docker-testing/Dockerfile`:

1. `FROM quay.io/semoss/semoss-dev:6.1.0-SNAPSHOT-ubuntu22-latest`.
2. As root: save the image's `webapps/Monolith/WEB-INF/web.xml`, delete the Monolith webapp, copy `target/monolith-*.war`, unzip it into `webapps/Monolith`, **restore the saved `web.xml`**, `chown default:root`.
3. Install Node 24.22.1 (SHA-checked), copy `target/docker-js` (the engine's `js/`) to `/opt/semosshome/js`, `npm ci --omit=dev`, seed `AGENT_DEFAULT_TOOLS_ENABLE_NODE false`.
4. `USER 1001`.

What this image does and does not contain:

| Bastion change | In `local-monolith`? |
| --- | --- |
| Engine Java (via the shaded jar inside the WAR) | Yes |
| Server Java | Yes |
| Server `web.xml` changes | **No** (the image's `web.xml` is restored) |
| Engine `py/`, `meta/`, `project/`, `db/*.smss`, `RDF_Map.prop`, Python dependencies | **No** (base image's `/opt/semosshome` and venv) |
| Bastion client | **No** (upstream SemossWeb) — `docker cp` it in (see [13](13-local-development.md)) |

`Dockerfile.fips` is the same on the `-fips` base, without Node, and fails the build if BouncyCastle jars are in the WAR or `$JAVA_HOME/lib/fips` is missing.

## 5. Building images locally

### 5.1 `local-monolith` (recommended for Bastion code)

PowerShell, from `C:\Bastion` (equivalent to `createLocalDockerScript.sh`, which cannot run unmodified because it expects `../../Semoss` and `../Monolith`):

```powershell
cd C:\Bastion\bastion-engine;  mvn clean install -U -DskipTests=true
cd C:\Bastion\bastion-server;  mvn clean install -U -DskipTests=true
if (Test-Path target\docker-js) { Remove-Item -Recurse -Force target\docker-js }
Copy-Item -Recurse ..\bastion-engine\js target\docker-js
if (Test-Path target\docker-js\node_env\node_modules) { Remove-Item -Recurse -Force target\docker-js\node_env\node_modules }
docker build -f local-docker-testing/Dockerfile -t local-monolith .
```

Optional scan (what the script does): `trivy image --severity HIGH,CRITICAL --scanners vuln --output results.txt local-monolith:latest`.

To use the upstream script itself from Git Bash: create junctions `C:\Bastion\Semoss` → `bastion-engine` and `C:\Bastion\Monolith` → `bastion-server`, convert the script to LF (`sed 's/\r$//' createLocalDockerScript.sh > /tmp/build.sh`), install Trivy, and run it from `local-docker-testing/`.

### 5.2 FIPS variant

```bash
# Git Bash, from bastion-server (after the engine is installed)
mvn clean install -U -DskipTests=true -P dev,fips
docker build -f local-docker-testing/Dockerfile.fips -t local-monolith-fips .
bash local-docker-testing/fips-check.sh --image local-monolith-fips
```

### 5.3 Upstream images (rarely needed)

Build arguments are set by the upstream workflows; locally, for example:

```bash
# Git Bash, from bastion-engine
docker build -f docker/Dockerfile.tomcat --build-arg BASE_REGISTRY=public.ecr.aws/docker/library -t tomcat-builder:11.0.27 docker
docker build -f docker/Dockerfile.ubuntu22.04 --build-arg SEMOSS_VERSION=<version> -t semoss:ubuntu22 docker
```

These pull upstream artifacts from the network and do not include Bastion code (`Unverified` arguments beyond those shown in the Dockerfiles).

## 6. Compose topology

Four variants exist in both `bastion-engine/docker-compose-examples` (published image) and `bastion-server/local-docker-testing/local-docker-compose` (`local-monolith`), plus FIPS copies.

| Variant | Services | Nodes | Host ports |
| --- | --- | --- | --- |
| `semoss-with-postgres.yml` | `semoss`, `db` (postgres:18, container `postgres`) | 1 | 9090→8080, 5432 |
| `semoss-with-postgres-minio.yml` | + `minio` | 1 | + 9000 (S3), 9001 (console) |
| `semoss-with-postgres-minio-redis.yml` | `semoss1`, `semoss2`, `db`, `minio`, `redis:7`, `redis-ui` (RedisInsight) | 2 | 9090, 9091, 5432, 9000, 9001, 6379, 5540 |
| `semoss-with-postgres-minio-zk.yml` | `semoss1`, `semoss2`, `db`, `minio`, `zookeeper:3.9` | 2 | 9090, 9091, 5432, 9000, 9001, 2181 |

```mermaid
flowchart LR
  B((Browser on host))
  subgraph net["external network semoss-net"]
    S1["semoss1 :8080<br/>cmd runCS.sh, uid 1001"]
    S2["semoss2 :8080"]
    DB[("db / postgres:18 :5432<br/>vol pgdata")]
    MN[("minio :9000 / :9001<br/>vol minio_data, bucket semoss")]
    RD[("redis:7 :6379<br/>vol redis_data")]
    RI["redis-ui :5540"]
  end
  B -- "9090" --> S1
  B -- "9091" --> S2
  B -- "9001" --> MN
  B -- "5540" --> RI
  S1 -- "JDBC (8 system DBs)" --> DB
  S2 -- JDBC --> DB
  S1 -- "push/pull assets" --> MN
  S2 -- "push/pull assets" --> MN
  S1 <-- "sync notifications, room cache, run lease" --> RD
  S2 <-- "sync" --> RD
  RI --> RD
```

How to read it: each SEMOSS node publishes Tomcat 8080 on its own host port; both share one Postgres for system databases, MinIO as central asset storage, and Redis for change notifications (`RedisClusterSynchronizer`), room caching and the agent turn lock. The ZooKeeper variant swaps Redis for `zookeeper:3.9` (sync only). Single-node variants have only `semoss` + `db` (+ `minio`).

Common details:
- The external network must exist first: `docker network create semoss-net`.
- `init.sql` creates `semoss_localmaster`, `semoss_modellogs`, `semoss_prompt`, `semoss_scheduler`, `semoss_security`, `semoss_themes`, `semoss_usertracking`, `semoss_audit` on first start only.
- MinIO's entrypoint starts the server, sleeps 10 s, then runs `init-bucket.sh` to create bucket `semoss`.
- Healthchecks exist for db, minio, redis and zookeeper; **the SEMOSS service has none**. In the cluster files `semoss2` waits only for `semoss1` to start.
- `user: "1001:1001"` in compose vs `1001:0` ownership in the image works today but is fragile.
- Credentials are placeholders in the YAML; there is no `.env` or secrets mechanism.
- All variants use the same container names and ports, so run one at a time.

Optional services in `engines/` join `semoss-net` and are reached by container name: Chroma (8000), Weaviate (8081), OpenSearch (9200/5601), pgvector (5433), ClickHouse (8123), MinIO (9100), SFTP (2222), GreenMail (3025...), unoserver (`UNOSERVER=http://semoss-unoserver:8080`), node-builder (`NODE_SERVER_ENDPOINT=http://semoss-node-builder:3000`). Starting one does not register an engine; do that in the app.

## 7. Container configuration

| Topic | How it works |
| --- | --- |
| Config source | Baked into the image (`/opt/semosshome`, WAR, `web.xml`). Compose mounts only data volumes and init scripts |
| Env → config | `runCS.sh` (external, `Unverified`) applies `CUSTOM_*`, `ENABLE_NATIVE*`, `REDIRECT`, `SETSOCIAL`, `SEMOSS_MAX_POST_SIZE` etc.; engine code reads cluster/storage/Redis/secret variables directly. See [10-configuration-reference.md](10-configuration-reference.md) §4 |
| Secrets | Plain env in compose; `.env` on bastion-dev. Recommended: Docker secrets or a secret store (`SECRET_STORE_TYPE`) |
| Persistence (single node, no object storage) | Volumes for `/opt/semosshome/{db,project,model,vector,storage,function,guardrail}`; bastion-dev also persists `user` and `room` |
| Persistence (cloud mode) | Assets in MinIO/S3 plus Postgres; local folders are working copies |
| Volume shadowing | A named volume over `/opt/semosshome/project` hides new platform projects shipped in a newer image; they must be copied into the volume (the deploy script does this) |
| Logs | `docker logs` / `docker compose logs -f semoss` (Tomcat stdout); files in `$TOMCAT_HOME/logs` (not persisted) |
| Readiness | No Docker healthcheck. Use `GET /Monolith/health/ready` (200 when started) or `GET /Monolith/api/config` (scripts check for `"setupRequired"`); the log line `Server startup in` |
| JVM options | Not set; add `JAVA_OPTS`/`CATALINA_OPTS` or `JAVA_TOOL_OPTIONS` in an override (recommendation) |
| Debug port | Not configured. Recommendation: `JAVA_TOOL_OPTIONS: "-agentlib:jdwp=transport=dt_socket,server=y,suspend=n,address=*:5005"` and `ports: ["5005:5005"]` in a local override |

### 7.1 Container startup sequence

```mermaid
sequenceDiagram
  participant DC as docker compose
  participant PG as postgres (db)
  participant MI as minio
  participant RS as redis / zookeeper
  participant S as semoss container (uid 1001)
  participant T as Tomcat JVM
  DC->>PG: start, first init runs init.sql (8 DBs)
  PG-->>DC: healthy (pg_isready)
  DC->>MI: start, init-bucket.sh creates "semoss"
  MI-->>DC: healthy
  DC->>RS: start
  RS-->>DC: healthy
  DC->>S: run "bash -c runCS.sh"
  Note over S: runCS.sh applies env to RDF_Map.prop, social.properties, system smss, maxPostSize (Unverified)
  S->>T: catalina.sh run (setenv.sh, FIPS options on -fips images)
  T->>T: deploy Monolith and SemossWeb, DBLoader loads RDF_Map.prop
  T->>PG: open system DBs via JDBC
  T->>MI: cloud mode: pull engines/projects
  T->>RS: register node (HOST_IP), subscribe to sync
  T-->>DC: "Server startup in ..." (no HEALTHCHECK)
```

## 8. Debugging containers

| Task | Command |
| --- | --- |
| Follow logs | `docker compose -f <file> logs -f semoss` |
| Shell in | `docker exec -it semoss bash` (add `-u 0` for root) |
| Tomcat log files | `docker exec semoss ls $TOMCAT_HOME/logs` |
| Check readiness | `curl -s http://localhost:9090/Monolith/health/ready` and `/Monolith/health/details` |
| Inspect config | `docker exec semoss cat /opt/semosshome/RDF_Map.prop` |
| Restart one service | `docker compose -f <file> up -d --force-recreate semoss` |
| Reset everything | `docker compose -f <file> down -v` (deletes volumes) |
| FIPS check | `bash local-docker-testing/fips-check.sh semoss` |

## 9. Security and hardening

| Area | Status |
| --- | --- |
| Non-root | Final images run as 1001; builders as root |
| Base images | Full distros with editors, git, curl, rclone, Maven, compilers in builder stages; UBI `:latest`, Copilot CLI `latest`, uv unpinned |
| Reproducibility | Images clone semoss-artifacts `HEAD` and download a pyproject from upstream `dev` at build time; nightly `no-cache` rebuilds mean the same tag can change daily — pin by digest |
| Integrity | Node and BC-FIPS jars SHA-checked; `curl | bash` installers for rustup, uv and rclone |
| Scanning | Trivy in the local scripts only; the inherited Snyk workflow is SAST, not container scanning, and does not run on GitLab |
| FIPS | Build-time switch; verify with `fips-check.sh` (see [09](09-security-access-control.md) §8) |
| Secrets in layers | None in Dockerfiles; placeholders in compose |
| Edge | SemossWeb serves the whole client tree unless an edge proxy filters it (Caddy deny-list on bastion-dev) |

## 10. Windows pitfalls

- `core.autocrlf=true` gives CRLF `.sh` files: scripts fail in Git Bash (`set -e\r`), and the CRLF `init-bucket.sh` mounted into MinIO probably fails to create the bucket. Fix: `git config core.autocrlf input` and re-checkout, or `dos2unix`.
- Scripts hard-code `../../Semoss` and `../Monolith`.
- `trivy` must be on PATH for the upstream script.
- Port conflicts: 9000 (MinIO vs SonarQube vs ClickHouse), 5432 (local Postgres), 8080.
- Give Docker Desktop enough memory (8 GB or more recommended; the dev host has 8 GiB total — sizing `Unverified`).
