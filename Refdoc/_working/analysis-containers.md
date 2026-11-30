# Analysis: Docker containerization (Phase 2b working notes)

Scope: every Dockerfile, compose file, image build script and image workflow in `bastion-engine`, `bastion-server`, `bastion-client` and `bastion-support`, plus what the repos and docs say about running containers on the dev server, AWS and multi-node. Evidence is cited as `repo/path:line`. This is a read-only analysis; nothing was built or run. Secrets are never copied: credentials in compose files are referred to by variable name only. IP addresses, AWS account and resource IDs, and SSH key names that appear in support docs are deliberately left out.

Snapshot (2026-11-18): `bastion-engine` `dev` @ `518a6a719`, `bastion-server` `dev` @ `cfa65b03`, `bastion-client` `main` @ `ef2e5f9c5`, `bastion-support` `main` @ `1d6ce17`. All four `origin` remotes point at the Bastion GitLab group (`git remote -v`). Local tooling: Docker CLI 29.9.2 and Compose v5.6.1 are installed. The Docker Desktop engine was not running (`docker images` returned "failed to connect ... dockerDesktopLinuxEngine"), so no image was inspected and sizes are `Unverified`.

## 1. Headline findings

1. **All Docker assets are unchanged upstream SEMOSS.** Every commit touching `bastion-engine/docker`, `docker-compose-examples`, `.github` and `bastion-server/local-docker-testing`, `.github` is an upstream SEMOSS commit: upstream PR numbers such as `(#3234)`, or upstream authors (`git log -- docker local-docker-testing .github`). Bastion has not added or modified any Dockerfile, compose file or image workflow. `BASTION_CHANGES_VS_V6.md` lists no container changes. It mentions only compatibility shims for the dev-server base image (`bastion-support/docs/reference/BASTION_CHANGES_VS_V6.md:177,209,216`).
2. **The engine Dockerfiles do not build from the local source tree.** They `git clone https://github.com/SEMOSS/semoss-artifacts` and run its `update_latest_dev.sh` (`bastion-engine/docker/Dockerfile.ubuntu22.04:72-74`, `Dockerfile.ubi9:69-71`, `Dockerfile.al2023:76-78`). The script "resolves `org.semoss:monolith` from Sonatype and unpacks the war and the libraries tarball into `$TOMCAT_HOME/webapps/Monolith`" (`bastion-engine/docker/FIPS.README.md:163-170`). The build context `./docker` (`.github/workflows/ubuntu2204.yml:264`) holds only Dockerfiles and helpers. **The images contain upstream SEMOSS, not Bastion code.**
3. **Images are published only to `quay.io/semoss/*`, by GitHub Actions on SEMOSS's AWS CodeBuild-backed runners** (`runs-on: codebuild-semoss-github-runner-...`, secrets `QUAY_ROBOT_USERNAME` / `QUAY_ROBOT_PASSWORD`). Bastion is hosted on GitLab, and `bastion-engine` and `bastion-server` have no `.gitlab-ci.yml`, so these workflows never run for Bastion. `monolith_dev_workflow.yml` even dispatches the upstream `SEMOSS/Semoss` repo (`bastion-server/.github/workflows/monolith_dev_workflow.yml:41-49`). No repo has a Bastion-owned registry, image tag or image pipeline.
4. **Bastion code reaches a container in two ways only:**
   - **Local:** `bastion-server/local-docker-testing/createLocalDockerScript.sh` runs Maven on the engine and server, then layers the WAR onto `quay.io/semoss/semoss-dev:6.1.0-SNAPSHOT-ubuntu22-latest`.
   - **Dev server:** `bastion-support/support-scripts/deploy-bastion-dev.sh` adds class/file overlays onto an upstream image. It uses a Dockerfile, `docker-compose.yml` and `Caddyfile` that live only on the EC2 host in `~/build`.
5. **The client UI is not in any repo Dockerfile.** Upstream images carry upstream SemossWeb via `semoss-artifacts`. Bastion's client gets into a container in one of two ways:
   - `docker cp` into `webapps/SemossWeb/packages/client/dist` (`bastion-client/docs/deployment/local-container.md:21-26`).
   - The host-only dev-server Dockerfile `COPY`s `dist` to the same place (`bastion-client/docs/deployment/bastion-dev.md:145`, `bastion-support/support-scripts/deploy-bastion-dev.sh:192,207`).

   Client CI only produces a tarball or WAR (`bastion-client/.gitlab-ci.yml:1-10,187-245`).
6. **No AWS container deployment exists in the repos:** no ECR push, ECS task definition, EKS manifest, Helm chart, Terraform, CloudFormation or CDK. The dev environment is one hand-built EC2 instance running `docker compose` with the services `db`, `semoss` and `caddy`, driven over SSH (section 9).
7. **Windows blockers for the local path** (section 7.4):
   - The scripts `cd ../../Semoss` and `../Monolith`, upstream folder names that don't exist under `C:\Bastion`.
   - The working tree has CRLF line endings (`core.autocrlf=true`). `file` reports CRLF for `createLocalDockerScript.sh`, `createLocalFipsDockerScript.sh`, `fips-check.sh` and both copies of `init-bucket.sh`.
   - Trivy is required: the scripts run with `set -e`.

## 2. Inventory of container files

| File | Kind | Origin | Notes |
| --- | --- | --- | --- |
| `bastion-engine/docker/Dockerfile.tomcat` | Builder image | upstream | JDK + Tomcat + Maven, optional FIPS |
| `bastion-engine/docker/Dockerfile.python` | Builder image | upstream | uv-managed CPython + `semossvenv` |
| `bastion-engine/docker/Dockerfile.ubuntu22.04` | Final runtime image | upstream | Default flavour; the compose files use it |
| `bastion-engine/docker/Dockerfile.ubuntu24.04` | Final runtime image | upstream | Base tag and fewer apt packages |
| `bastion-engine/docker/Dockerfile.ubuntu26.04` | Final runtime image | upstream | Same as 24.04 except base tag |
| `bastion-engine/docker/Dockerfile.ubi8` / `Dockerfile.ubi9` | Final runtime image | upstream | Red Hat UBI |
| `bastion-engine/docker/Dockerfile.al2023` | Final runtime image | upstream | Amazon Linux 2023; fakechroot built from source |
| `bastion-engine/docker/Dockerfile.nvidia.cuda.12.5.1.ubuntu22.04` | Final runtime image | upstream | CUDA 12.5.1 runtime, GPU Python |
| `bastion-engine/docker/Dockerfile.dind` | Utility image | upstream | Ubuntu + Docker CE. Probably the CI job container `quay.io/semoss/test-quay:ubuntu-dind` (Unverified) |
| `bastion-engine/docker/update_ensurepip.py` | Build helper | upstream | Used by `Dockerfile.python` |
| `bastion-engine/docker/FIPS.README.md`, `SSHJ-FIPS.md` | Docs | upstream | FIPS design and SSHJ algorithm policy |
| `bastion-server/local-docker-testing/Dockerfile` | Local dev image `local-monolith` | upstream | Puts the local WAR on the published image |
| `bastion-server/local-docker-testing/Dockerfile.fips` | Local dev image `local-monolith-fips` | upstream | FIPS twin |
| `bastion-server/local-docker-testing/createLocalDockerScript.sh`, `createLocalFipsDockerScript.sh` | Build scripts | upstream | Maven + `docker build` + Trivy |
| `bastion-server/local-docker-testing/fips-check.sh` | Diagnostic | upstream | Exercises JCA providers in a container or image |
| `bastion-engine/docker-compose-examples/semoss-with-postgres{,-minio,-minio-redis,-minio-zk}.yml` | Compose | upstream | Use the published image |
| `bastion-engine/docker-compose-examples/engines/*.yml` (8) + `engines/semoss-maintained/{unoserver,node-builder}/*.yml` | Compose | upstream | Optional supporting services on `semoss-net` |
| `bastion-engine/docker-compose-examples/sonarqube/sonarcube.yml` | Compose | upstream | SonarQube Community on host port 9000 (collides with MinIO's 9000) |
| `bastion-engine/test/resources/compose.yaml` | Compose (tests) | upstream | One `atmoz/sftp` service with a hard-coded `/mnt/c/ws/docker/...` bind mount; developer-specific |
| `bastion-server/local-docker-testing/local-docker-compose/*.yml` (4) + `init.sql`, `init-bucket.sh` | Compose | upstream | `image: local-monolith` |
| `bastion-server/local-docker-testing/local-docker-compose-fips/*.yml` (4) | Compose | upstream | `image: local-monolith-fips` |
| `bastion-engine/.github/workflows/{tomcat-builder,python-builder,ubuntu2204,ubuntu2404,ubuntu2604,ubuntu2204_cuda,al2023,docker-build-ubi8,docker-build-ubi9,all-docker-builds,snyk-code}.yml` | GitHub Actions | upstream | Don't run on Bastion GitLab |
| `bastion-client` | none | - | No Dockerfile or compose. `libs/ui/dist/dockerfile-*.js` is a syntax-highlighter chunk |
| `bastion-support` | none in the repo | - | `deploy-bastion-dev.sh` edits and builds a Dockerfile that exists only on the dev host |

No repo has a `.dockerignore`.

## 3. Dockerfiles in detail

### 3.1 `Dockerfile.tomcat` (builder: `quay.io/semoss/tomcat-builder`)

| Item | Value | Evidence |
| --- | --- | --- |
| Base | `${BASE_REGISTRY}/${BASE_IMAGE}:${BASE_TAG}`, default `docker.io/ubuntu:22.04`. CI passes `BASE_REGISTRY=public.ecr.aws/docker/library` | `bastion-engine/docker/Dockerfile.tomcat:6-8,52`; `.github/workflows/tomcat-builder.yml:128` |
| Stages | `builder` (Ubuntu), then `final` = `FROM scratch` + `COPY --from=builder / /`, flattening to one layer | `Dockerfile.tomcat:52,251,265` |
| JDK | Azul Zulu 25 (`AZUL_ZULU_VERSION=25.38.109`, `JDK_VERSION=25.0.5.0.3`) at `JAVA_HOME=/usr/lib/jvm/zulu25`, installed by `install_java.sh` from the cloned `semoss-artifacts` | `:11-13,89-106` |
| Tomcat | `11.0.27` from archive.apache.org into `/opt/apache-tomcat-11.0.27`. `webapps/*` is emptied; `conf/server.xml` and `conf/web.xml` are replaced with the semoss-artifacts copies; `config.sh` runs (content Unverified) | `:49-50,107-119` |
| Maven | 3.10.0 at `/opt/apache-maven-3.10.0` | `:46,125-130` |
| `setenv.sh` | Sets `CATALINA_PID` and `-Dorg.apache.tomcat.util.digester.PROPERTY_SOURCE=...EnvironmentPropertySource`, so `${VAR}` in `server.xml`/`context.xml` resolves from container env | `:120-124` |
| Scripts | `$TOMCAT_HOME/bin/start.sh` = `exec catalina.sh run` (foreground, PID 1); `stop.sh` = `shutdown.sh -force` | `:132-136` |
| FIPS switch | `ARG FIPS_ENABLED=false`. When `true`, the build does four things in order (detail below this table) | `:30-43,147-249` |
| Labels / ENV | `LABEL org.semoss.fips=${FIPS_ENABLED}`; `ENV SEMOSS_FIPS`, `TOMCAT_HOME`, `JAVA_HOME`, `PATH` | `:256-264` |
| WORKDIR / CMD | `$TOMCAT_HOME/webapps`; `CMD ["start.sh"]` | `:266-268` |
| USER / EXPOSE / VOLUME / HEALTHCHECK | none; runs as root (a builder image) | whole file |

What `FIPS_ENABLED=true` does, in order:

1. Downloads `bc-fips 2.1.3`, `bctls-fips 2.1.24`, `bcpkix-fips 2.1.13` and `bcutil-fips 2.1.8` into `$JAVA_HOME/lib/fips`, checked against SHA-256 hashes pinned in the Dockerfile.
2. Converts `cacerts` to a BCFKS store, `cacerts.bcfks`.
3. Writes a separate `java.security.fips`: providers BCFIPS, then BCJSSE (`fips:BCFIPS`), then SUN, with KMF/TMF set to PKIX. The JDK default `java.security` is left untouched.
4. Appends to `setenv.sh`:
   - a CLASSPATH prepend for the FIPS jars;
   - `-Djava.security.properties==...java.security.fips` and `-Dorg.bouncycastle.fips.approved_only=true`;
   - BCFKS truststore `-D` options;
   - defaults `SESSION_SECURE_RANDOM_PROVIDER=BCFIPS` and `SESSION_SECURE_RANDOM_ALGORITHM=DEFAULT`.

The FIPS truststore password is the JDK default store password, hard-coded in `setenv.sh` (`:170-171,242`). It protects a public CA bundle only.

### 3.2 `Dockerfile.python` (builder: `quay.io/semoss/python-builder`)

| Item | Value | Evidence |
| --- | --- | --- |
| Base | `${BASE_REGISTRY}/${BASE_IMAGE}:${BASE_TAG}`, with no defaults in the file. CI defaults to `public.ecr.aws/docker/library/ubuntu:22.04` | `bastion-engine/docker/Dockerfile.python:9-13`; `.github/workflows/python-builder.yml:42-44` |
| Builder stage | build-essential, libssl-dev, clang, git; Rust via rustup; `uv`, deliberately unpinned | `:22-56` |
| Python | `uv python install ${PYTHON_VERSION}` (CI uses `3.14`) into `UV_PYTHON_INSTALL_DIR=/usr/lib/python`. pip is forced to `>=26.2.2`. `update_ensurepip.py` swaps the bundled ensurepip wheel (and checks certifi `>=2026.10.19`). venv at `/usr/lib/python/semossvenv` | `:48-71`; `bastion-engine/docker/update_ensurepip.py:136-172` |
| Packages | `ADD https://raw.githubusercontent.com/SEMOSS/Semoss/refs/heads/dev/py/install_config/pyproject.toml`, then `uv pip install ".[${COMPUTE_TYPE}]"` (`cpu`/`gpu`) plus `levenshtein`. **This uses upstream SEMOSS `dev`'s pyproject, not `bastion-engine/py/install_config/pyproject.toml`.** | `:75-80` |
| Final stage | Same base. Copies `/usr/lib/python`; installs `tesseract-ocr` and `ca-certificates`; sets `VIRTUAL_ENV` and `PATH`; `WORKDIR /opt`; `CMD ["bash"]` | `:82-99` |

### 3.3 Final runtime images (`Dockerfile.ubuntu22.04` as the reference)

Stages:

| Stage | FROM | Purpose | Evidence |
| --- | --- | --- | --- |
| `tomcat_builder` | `quay.io/semoss/tomcat-builder:${TOMCAT_VERSION}${TOMCAT_TAG_SUFFIX}` (`11.0.27` or `11.0.27-fips`) | Adds the GitHub Copilot CLI (`COPILOT_VERSION=latest`, arch-aware via `TARGETARCH`) at `/usr/local/bin/copilot` | `bastion-engine/docker/Dockerfile.ubuntu22.04:6-43` |
| `mavenpuller` | `${BASE_REGISTRY}/${BASE_IMAGE}:${BASE_TAG}` (default `docker.io/ubuntu:22.04`) | See the step list below | `:46-86` |
| `final` | the same OS base | Assembles JDK, tools, `/opt` and Python, then sets `USER 1001` (contents in the next table) | `:88-200` |

What `mavenpuller` does:

1. Copies `/opt` and the JDK from the builder.
2. Clones `semoss-artifacts` into `/opt/semoss-artifacts`.
3. Runs `update_latest_dev.sh`, which reads `SEMOSS_VERSION` and `SEMOSS_FIPS`. It fills `/opt/semosshome` and `$TOMCAT_HOME/webapps`.
4. Disables Tomcat jar scanning (`jarsToSkip=*.jar,`).
5. Creates the user with `useradd -u 1001 -g 0 default` and runs `chown -R 1001:0 /opt`.

Contents of the final image:

| Item | Value | Evidence |
| --- | --- | --- |
| JDK | Zulu 25 at `/usr/lib/jvm/zulu25` | `:18,105` |
| Tomcat | `/opt/apache-tomcat-11.0.27` (`TOMCAT_HOME`) | `:98` |
| Maven | `/opt/apache-maven-3.10.0`, on PATH (the Playwright install uses it) | `:19,100,179` |
| SEMOSS home | `/opt/semosshome`, holding `RDF_Map.prop`, `db/`, `project/`, `config/Chromedriver` and, if present, `js/node_env`. `RDF_Map.prop` is at `/opt/semosshome/RDF_Map.prop` | `:71,76,158-165` |
| Webapps | `Monolith` (exploded WAR) and `SemossWeb` (upstream client), placed by `update_latest_dev.sh`. The dev host also serves SemossWeb at `/` (`bastion-support/docs/reference/EDGE_HARDENING.md:19-30`) | `bastion-server/local-docker-testing/Dockerfile:8-9`; `bastion-client/docs/deployment/local-container.md:22,28` (in-image layout Unverified) |
| Startup scripts | `/opt/semoss-artifacts/artifacts/scripts` (on PATH and WORKDIR): `runCS.sh`, `runConfiguration.sh`, `setMaxPostSize.sh`, `build_chroot_template.sh`, `update_latest_dev.sh` | `:100,199`; compose `command: runCS.sh`; `bastion-client/docs/deployment/bastion-dev.md:41-44` |
| Python | `/usr/lib/python/semossvenv` (`VIRTUAL_ENV`, first on PATH), CPython 3.14 | `:99-100,123` |
| Node | Node `24.22.1` (sha256-verified) at `/opt/node-v24.22.1`, symlinked as `/opt/node` (`NODE_HOME`); npm `11.x`. Runs `npm ci` of `/opt/semosshome/js/node_env` when present. Seeds `AGENT_DEFAULT_TOOLS_ENABLE_NODE\tfalse` into `RDF_Map.prop` | `:134-165` |
| Other tools | rclone, Copilot CLI, Playwright Linux deps (semoss-artifacts `install_Playwright_linux_dependencies.sh` + `playwright-pom.xml`), `debootstrap fakechroot fakeroot uidmap util-linux`, vim, nano, lsof | `:110-113,176-186` |
| Chroot | `/opt/chroot`; template baked at build time by `build_chroot_template.sh /opt/chroot`, which writes `.template/.ready` | `:84,188-191` |
| ENV | `JAVA_HOME`, `TOMCAT_VERSION`, `TOMCAT_HOME`, `VIRTUAL_ENV`, `PATH`, `LANG`/`LANGUAGE`/`LC_ALL=en_US.UTF-8`, `NODE_HOME=/opt/node`, `DEBIAN_FRONTEND` | `:96-108,139` |
| USER | `1001` (user `default`, primary group `0`; arbitrary-UID/OpenShift friendly) | `:193-197` |
| EXPOSE | None declared. Tomcat listens on 8080, as compose `"9090:8080"` and `HOST_IP: 'semoss1:8080'` show. The connector is defined by semoss-artifacts `server.xml` (Unverified) | compose files |
| VOLUME / HEALTHCHECK | None declared | whole file |
| CMD | `["bash","-c","exec $TOMCAT_HOME/bin/start.sh"]`: plain Tomcat, with no env-to-config processing. Compose overrides it with `runCS.sh` | `:200` |
| JVM memory / debug | Nothing sets `-Xmx`/`-Xms` or a JDWP port anywhere in the repos (grep for `Xmx`, `jdwp`, `JAVA_OPTS` finds only OpenSearch's options). The heap is the JDK container default (about 25% of the container memory limit) unless semoss-artifacts `config.sh`/`runCS.sh` sets it (Unverified) | grep |

Differences in the other final images (from `diff`):

| File | Differences from ubuntu22.04 |
| --- | --- |
| `Dockerfile.ubuntu24.04` | `BASE_TAG=24.04`. The final apt line drops `ca-certificates openssl libssl3` (line 110) |
| `Dockerfile.ubuntu26.04` | Same as 24.04 except `BASE_TAG=26.04` |
| `Dockerfile.nvidia.cuda.12.5.1.ubuntu22.04` | Base `nvidia/cuda:12.5.1-runtime-ubuntu22.04` (CI passes `BASE_REGISTRY=public.ecr.aws`). Copilot x64 only. Python from `python-builder:3.14-gpu`. **No Playwright step.** No `MAVEN_ARGS` |
| `Dockerfile.ubi9` | Base `registry.access.redhat.com/ubi9/ubi:latest`; `yum`; adds `procps-ng tar gzip`. Locale via `glibc-langpack-en` + `localedef`. EPEL 9 for `fakechroot fakeroot`. No Playwright and no debootstrap. User `default`'s home is `/opt/semosshome` (`Dockerfile.ubi9:77,162-176`) |
| `Dockerfile.ubi8` | Same as ubi9, with `ubi8/ubi`, EPEL 8 and no `--allowerasing` |
| `Dockerfile.al2023` | Base `public.ecr.aws/amazonlinux/amazonlinux:2023`; `dnf`. Extra `fakechroot_builder` stage compiles fakechroot from GitHub source with `CFLAGS=-D_STAT_VER=1` (glibc 2.34) and copies it to `/usr/local`. No Playwright and no debootstrap (`Dockerfile.al2023:92-135,216`) |

Observations:
- The UBI and AL2023 images copy a Python tree built on Ubuntu 22.04 (`python-builder.yml:44`). uv's CPython builds are relocatable, but compiled wheels in `semossvenv` that link Ubuntu system libraries may fail on RHEL/AL2023. Unverified: check with `ldd` inside a built image.
- The CUDA image depends on `python-builder:3.14-gpu`. The weekly scheduled run builds `cpu` only (`python-builder.yml:41`), so the gpu tag exists only if someone dispatched the workflow manually with `compute_type=gpu`.
- Images without Playwright deps (ubi8, ubi9, al2023, cuda) probably can't run browser automation or PDF export (Unverified).

### 3.4 `Dockerfile.dind`

Ubuntu 22.04 with Docker CE, CLI, containerd, buildx and the compose plugin from download.docker.com; `CMD ["bash"]`. The usage comment mounts the host Docker socket read-only (`bastion-engine/docker/Dockerfile.dind:1-20`). No workflow builds it. The CI job containers are `quay.io/semoss/test-quay:ubuntu-dind[-arm64]` (`tomcat-builder.yml:94,99`); whether this file produces them is Unverified.

### 3.5 `bastion-server/local-docker-testing/Dockerfile` (image `local-monolith`)

| Step | Detail | Evidence |
| --- | --- | --- |
| Base | `quay.io/semoss/semoss-dev:6.1.0-SNAPSHOT-ubuntu22-latest` (ubi8 alternative commented out) | `bastion-server/local-docker-testing/Dockerfile:1-2` |
| WAR swap | `USER root`. Saves the image's `webapps/Monolith/WEB-INF/web.xml` as `/opt/original_web.xml` and deletes `webapps/Monolith`. Copies `target/monolith-*.war` (locally `monolith-0.0.1-SNAPSHOT.war`, because `ci.version` defaults to `0.0.1-SNAPSHOT`, `bastion-server/pom.xml:34`) and unzips it into `webapps/Monolith`. **Restores the image's original `web.xml`**, then `chown default:root` | `:4-21` |
| Why web.xml is restored | The repo `web.xml` holds Windows dev paths, e.g. `log4jConfiguration` = `file:///C:/workspace/Semoss/log4j2.xml` and `file-upload` = `C:\\workspace\\Semoss\\` (`bastion-server/WebContent/WEB-INF/web.xml:656-681`). The image's copy points at container paths. Consequence: **changes to filters or servlets in the repo `web.xml` don't reach the local container** (also noted in `bastion-engine/docs/cloud_and_cluster/docker_deployment.md:40-42`) | |
| Node | Installs Node 24.22.1 again at `/opt/node` ("until the published semoss-dev base carries it") | `:23-46` |
| JS env | `COPY target/docker-js /opt/semosshome/js` (staged from the engine's `js/`), `npm ci --omit=dev`, then seeds `AGENT_DEFAULT_TOOLS_ENABLE_NODE false` | `:48-59` |
| USER | `1001` | `:61` |
| Not replaced | The engine code is the `semoss-<ver>-shaded-dependencies.jar` inside the WAR (`bastion-server/pom.xml:657-660`), taken from the local `~/.m2` after `mvn install` of the engine, so engine Java changes do arrive. `/opt/semosshome` (py, db smss, project, `RDF_Map.prop`, `social.properties`), the Python venv and SemossWeb all stay the base image's upstream copies | inferred from the file |

### 3.6 `Dockerfile.fips` (image `local-monolith-fips`)

The base is `quay.io/semoss/semoss-dev:6.1.0-SNAPSHOT-ubuntu22-fips-latest`, with the same WAR swap. The build then fails if `$JAVA_HOME/lib/fips` is missing, or if any `WEB-INF/lib/bc*.jar` is present ("build with -P dev,fips"). There is no Node layer (`bastion-server/local-docker-testing/Dockerfile.fips:1-28`). The `fips` profile marks `bc-fips` as `provided` (`bastion-server/pom.xml:430-436`).

## 4. Image hierarchy, tags and registries

```mermaid
flowchart TD
    UB["ubuntu:22.04<br/>public.ecr.aws/docker/library"] --> TB["quay.io/semoss/tomcat-builder<br/>11.0.27 / 11.0.27-fips"]
    UB --> PB["quay.io/semoss/python-builder<br/>3.14-cpu / 3.14-gpu"]
    SA[("github.com/SEMOSS/semoss-artifacts<br/>update_latest_dev.sh")]
    MVN[("Sonatype / Maven<br/>upstream org.semoss artifacts")] --> SA
    TB -- "COPY /opt, zulu25, copilot" --> OS
    PB -- "COPY /usr/lib/python" --> OS
    SA -- "engine, Monolith WAR,<br/>SemossWeb, semosshome" --> OS
    subgraph OS["Final images: quay.io/semoss/semoss-dev (snapshot) or quay.io/semoss/semoss (release)"]
      U22[ubuntu22]
      U24[ubuntu24]
      U26[ubuntu26]
      UBI8[ubi8]
      UBI9[ubi9]
      AL[al2023]
      CUDA[ubuntu22-cuda]
    end
    U22 -- "FROM 6.1.0-SNAPSHOT-ubuntu22-latest" --> LM["local-monolith<br/>(local only)"]
    U22 -- "FROM 6.1.0-SNAPSHOT-ubuntu22-fips-latest" --> LMF["local-monolith-fips<br/>(local only)"]
    U22 -. "FROM pinned release/snapshot digest<br/>(Dockerfile on EC2 host only)" .-> SV["semoss:validate<br/>(bastion-dev host)"]
    WAR["bastion-server target/monolith-*.war<br/>(contains bastion-engine shaded jar)"] --> LM
    WAR --> LMF
    OVL["deploy-bastion-dev.sh overlays:<br/>classes, engine-overlay, client dist, lib"] -.-> SV
```

How the diagram reads:
- `ubuntu:22.04` is the base of both builder images.
- `tomcat-builder` supplies the JDK, Tomcat and Maven, plus the FIPS providers in its `-fips` tag. `python-builder` supplies the Python tree.
- Each final OS image starts from its own OS base, copies from both builders, and pulls the upstream SEMOSS payload through `semoss-artifacts` from Maven at build time.
- Bastion-specific images exist only in two places:
  - **Locally:** `local-monolith` and `local-monolith-fips`, which add the local WAR to the published ubuntu22 snapshot.
  - **On the dev host:** `semoss:validate`, an upstream image plus overlays.
- Dotted arrows mark inputs that are in no repo.

Tags, from the workflows. `vars.VERSION` and `vars.RELEASE` are GitHub repository variables of upstream SEMOSS.

| Image | Tag pattern | Workflow and trigger | Arch |
| --- | --- | --- | --- |
| `quay.io/semoss/tomcat-builder` | `${TOMCAT_VERSION}[-fips]`, plus `${TOMCAT_VERSION}-${VERSION}[-fips]` on release | `tomcat-builder.yml`: push to `dev`/`main` touching the Dockerfile, or manual | amd64 + arm64 manifest list (`:87-99,239-256`) |
| `quay.io/semoss/python-builder` | `${PYTHON_VERSION}-${COMPUTE_TYPE}` (`3.14-cpu`); release adds `-${VERSION}` | `python-builder.yml`: weekly Sunday 00:30 UTC, push, or manual | cpu: amd64 + arm64; gpu: amd64 (`:28-29,51-65,147-155`) |
| `quay.io/semoss/semoss-dev` | `${VERSION}-SNAPSHOT-<os>-YYYY-MM-DD` and `...-<os>-latest`; FIPS `...-<os>-fips-<date or latest>`. `<os>` is `ubuntu22`, `ubuntu24`, `ubuntu26`, `ubi8`, `ubi9` or `al2023` | Per-OS workflows: nightly `18 1 * * *` (ubuntu26 at `48 1 * * *`), push, or manual | amd64 + arm64 |
| `quay.io/semoss/semoss` | `${VERSION}-<os>[-fips]` | Same workflows when `vars.RELEASE == TRUE` | amd64 + arm64 |
| CUDA | `semoss-dev:${VERSION}-SNAPSHOT--ubuntu22-cuda[-fips]-<date or latest>` (double dash in the tag); release `semoss:${VERSION}-ubuntu22-cuda[-fips]` | `ubuntu2204_cuda.yml`: single-arch, legacy `build-push-action@v2`. Only the `vars.RELEASE == 'FALSE'` and `== 'TRUE'` branches build, so any other value builds nothing | amd64 (`:49-97`) |
| `local-monolith`, `local-monolith-fips` | implicit `latest` | Developer scripts | host arch |
| `semoss:validate` | fixed tag | `deploy-bastion-dev.sh:207` on the dev host | arm64 (t4g host) |

How the builds run:
- Every per-OS build uses `pull: true` and `no-cache: true`, pushes by digest, and then merges a manifest list (`ubuntu2204.yml:220-325`).
- `ubuntu2404.yml` and `ubuntu2604.yml` also smoke-test the image: OS version, Java 25, and `Server startup in` within 5 minutes of `docker run` (`ubuntu2404.yml:113-157`).
- `tomcat-builder.yml` asserts the FIPS and non-FIPS images really differ (`:136-189`).
- `all-docker-builds.yml` dispatches only `docker-build-ubi9.yml ubuntu2204.yml ubuntu2404.yml ubuntu2604.yml` (`:29`). It leaves out al2023, ubi8 and CUDA. The engine doc wrongly calls it the "Application image build orchestration" for all images (`bastion-engine/docs/cloud_and_cluster/github_actions_workflows.md:11`).
- The tomcat-builder arm64 leg depends on `install_java.sh` choosing the aarch64 tarball (`tomcat-builder.yml:73-76`).

Related non-image CI:
- `bastion-engine/.github/workflows/dev_workflow.yml` builds and deploys the engine JAR to Maven/Nexus (`:163-181`) using a `maven:3.9.9-amazoncorretto-21-debian` container. Note that CI compiles on Java 21 while the images run Java 25.
- `monolith_dev_workflow.yml` deploys the WAR. These are the artifacts `update_latest_dev.sh` later downloads (`FIPS.README.md:45-72,163-170`).

## 5. FIPS 140-3 design (from `FIPS.README.md` and `SSHJ-FIPS.md`, checked against code)

- **What is validated:** the module is BC-FJA `bc-fips`; the companion jars are outside the boundary (`bastion-engine/docker/FIPS.README.md:7-21`).
- **Two switches must agree:** the `-fips` tomcat base supplies BC on the system classloader, and the `libraries-fips` tarball keeps BouncyCastle out of `WEB-INF/lib`. Otherwise you get two copies of BC (ClassCastException) or none (`:24-43`). CI publishes `monolith-<ver>.war`, `-libraries.tar.gz` and `-libraries-fips.tar.gz` (`:45-72`). Locally the Maven `-P dev,fips` profile does the same job (`:288-303`; `createLocalFipsDockerScript.sh:17`).
- **Session IDs:** semoss-artifacts `context-*.xml` uses `${SESSION_SECURE_RANDOM_PROVIDER:-}` and `${SESSION_SECURE_RANDOM_ALGORITHM:-SHA1PRNG}`. The FIPS `setenv.sh` defaults them to BCFIPS/DEFAULT, and the FIPS compose files set them explicitly (`FIPS.README.md:181-205`; `local-docker-compose-fips/semoss-with-postgres.yml:12-15`).
- **Limits:** SUN stays registered, so MD5 still works and has to be caught in code review (`FIPS.README.md:207-229`). Credentials must be at least 14 characters, because PBKDF2 under SCRAM-SHA-256 enforces a 112-bit floor. This applies to Postgres, MinIO/S3 keys and `PM_SEMOSS_EXECUTE_SQL_ENCRYPTION_PASSWORD`. Ciphertext from `PBEncryptionUtility` made on a non-FIPS deployment with a short password can't be decrypted under FIPS (`:252-275`). SFTP (SSHJ 0.41.0) switches to a restricted algorithm list when `approved_only` or `SEMOSS_FIPS=true` is set (`:277-286`; `SSHJ-FIPS.md`). `SEMOSS_FIPS` is read in engine code (grep `System.getenv("SEMOSS_FIPS")`).
- **Verification:** `bastion-server/local-docker-testing/fips-check.sh` compiles and runs `FipsCheck.java` inside a container (`docker exec`, default container `semoss`) or an image (`--image`). It sources `setenv.sh`, then checks provider order, BCFIPS SecureRandom/SHA-256, AES-GCM, PBKDF2, rejection of sub-112-bit passwords, BCFKS truststore loading, PKIX/BCJSSE defaults, `SSLContext.getDefault()`, and session-id provider resolution through Tomcat's `IntrospectionUtils`. It also reports which provider serves MD5 (`fips-check.sh:1-40,185-195`).
- **Discrepancy:** `local-docker-compose-fips/README.md:80-87` says to check the providers with `grep "^security.provider" $JAVA_HOME/conf/security/java.security`. The Dockerfile leaves that file untouched and writes `java.security.fips` instead (`Dockerfile.tomcat:176-214`; `tomcat-builder.yml:175`), so the documented command shows the stock providers. Use `java.security.fips` or `fips-check.sh`.
- **Discrepancy:** `FIPS.README.md:302-303` says the prefixed project names let FIPS and non-FIPS stacks run side by side. Both sets use the same fixed `container_name`s (`semoss`, `postgres`, `minio`...) and host ports, so they can't run at the same time; only their volumes are separate.

## 6. Compose files

### 6.1 Engine examples (`bastion-engine/docker-compose-examples`) and server local stacks (`bastion-server/local-docker-testing/local-docker-compose`)

The two sets are near-identical copies. Per `diff`, the server set:
- uses `image: local-monolith` with no `pull_policy: always`;
- adds `NETTY_PYTHON: 'true'` and `NATIVE_PY_SERVER: 'true'`;
- differs only in quoting and comments otherwise.

The FIPS set (`local-docker-compose-fips`) adds `image: local-monolith-fips`, the `local-monolith-fips-` project prefix, `SESSION_SECURE_RANDOM_*`, 14+-character placeholder passwords, and `../local-docker-compose/init.sql` / `init-bucket.sh` paths (README `:3-11,46-71`).

| Variant | Services (image) | Nodes | Volumes | Host ports |
| --- | --- | --- | --- | --- |
| `semoss-with-postgres.yml` | `semoss` (SEMOSS image), `db` (`postgres:18`, container `postgres`) | 1 | `semoss_db`, `semoss_project`, `semoss_model`, `semoss_vector`, `semoss_storage`, `semoss_function`, `semoss_guardrail` mounted at `/opt/semosshome/{db,project,model,vector,storage,function,guardrail}`; `pgdata` at `/var/lib/postgresql`; `./init.sql` read-only at `/docker-entrypoint-initdb.d/` | 9090 to 8080, 5432 |
| `semoss-with-postgres-minio.yml` | + `minio` (`pgsty/minio:RELEASE.2026-08-04T00-00-00Z`) | 1 | `pgdata`, `minio_data` (no semosshome volumes: MinIO is the durable store) | + 9000 (S3), 9001 (console) |
| `semoss-with-postgres-minio-redis.yml` | `semoss1`, `semoss2`, `db`, `minio`, `redis` (`redis:7`), `redis-ui` (`redis/redisinsight:latest`) | 2 | `pgdata`, `minio_data`, `redis_data` | 9090, 9091, 5432, 9000, 9001, 6379, 5540 |
| `semoss-with-postgres-minio-zk.yml` | `semoss1`, `semoss2`, `db`, `minio`, `zookeeper` (`zookeeper:3.9`) | 2 | `pgdata`, `minio_data`, `zk_data`, `zk_datalog` | 9090, 9091, 5432, 9000, 9001, 2181 |

Common to all variants:
- **Network:** external network `semoss-net`. It must exist first: `docker network create semoss-net` (`local-docker-compose/semoss-with-postgres.yml:155-160`; engine README `:46-53`).
- **Discrepancy:** `bastion-engine/docs/deployment/docker_configuration.md:13` and `docs/cloud_and_cluster/docker_deployment.md:62` say Monolith's local examples "create their own Compose network". They join the external `semoss-net` too.
- **SEMOSS service:** `user: "1001:1001"`. The image's user is `1001:0` and the files are `chown 1001:0`, so access through group permissions would break. It works because the files are owner-1001 and the volumes start empty (Unverified, but no errors are reported in the docs). The service runs `command: /bin/bash -c "runCS.sh"`.
- **Healthchecks:**
  - `db`: `pg_isready -U <user>`, 10s interval.
  - `minio`: `curl -f http://localhost:9000/minio/health/live`, 30s interval.
  - `redis`: `redis-cli ping`.
  - `zookeeper`: `echo ruok | nc localhost 2181 | grep imok`.
  - The SEMOSS service has none.
- **Startup order:** `depends_on` with `condition: service_healthy` for db, minio and redis/zookeeper. In the cluster files, `semoss2` overrides the anchored `depends_on` with a plain `- semoss1`, so it waits only for semoss1 to start, not for it to be healthy or for the dependencies (`semoss-with-postgres-minio-redis.yml:148-155`).
- **MinIO bucket:** MinIO's entrypoint runs `docker-entrypoint.sh minio server /data --console-address :9001 &`, sleeps 10 seconds, then runs the mounted `init-bucket.sh`, which uses `mc` to create bucket `semoss` (`:183-206`; `init-bucket.sh`).
- **Databases:** `init.sql` creates `semoss_localmaster`, `semoss_modellogs`, `semoss_prompt`, `semoss_scheduler`, `semoss_security`, `semoss_themes`, `semoss_usertracking` and `semoss_audit` on first init only.
- **Credentials:** placeholder credentials sit in the YAML (`POSTGRES_PASSWORD`, `CUSTOM_*_PASSWORD`, `MINIO_ROOT_PASSWORD`, `MINIO_SECRET_KEY`). There is no `.env` or secrets mechanism.
- **Discrepancy:** the engine README line 79 says the container names are `semoss`, `db`, `minio`. The Postgres container name is `postgres`; `db` is the service name.

Environment the SEMOSS service is given (shared `x-semoss-env` anchor in the cluster files):

| Group | Variables |
| --- | --- |
| Auth/social | `SETSOCIAL`, `ENABLE_NATIVE`, `ENABLE_NATIVE_REGISTRATION`, `ENABLE_NATIVE_ACCESS_KEY_ALLOWED`, `OPTIONAL_COOKIES`, `REDIRECT` (per node, e.g. `http://localhost:9090/#/`), `FE_ROUTE=/Monolith` |
| Python/R | `NETTY_PYTHON`, `NATIVE_PY_SERVER` (server set only), `SMSS_PYTHONHOME=/usr/lib/python/semossvenv`, `R_ON=false` |
| System DB toggles | `MODEL_INFERENCE_LOGS_ENABLED`, `USER_TRACKING_ENABLED`, `PROMPT_DB_ENABLED`, `AUDIT_LOGS_DATABASE_ENABLED` |
| System DB connections | `CUSTOM_{LM,MODEL_INFERENCE_LOGS,PROMPT,SCHEDULER,SECURITY,THEMES,USER_TRACKING,AUDITLOGS}_{RDBMS_TYPE,DRIVER,DATABASE,SCHEMA,USERNAME,PASSWORD,CONNECTION_URL}`, with JDBC URLs like `jdbc:postgresql://db:5432/semoss_<name>?currentSchema=public` |
| Chroot | `CHROOT_ENABLE`, `CHROOT_DIR=/opt/chroot`, `CHROOT_SYMLINK_PATHS=/usr/lib/python`, `FAKECHROOT_EXCLUDE_PATH=/dev` |
| Node agent tool | `NODE_HOME=/opt/node`, `AGENT_DEFAULT_TOOLS_ENABLE_NODE=true` |
| SEMOSS-maintained services | `UNOSERVER=http://semoss-unoserver:8080`, `NODE_SERVER_ENDPOINT=http://semoss-node-builder:3000` |
| Cloud storage | `SEMOSS_IS_CLUSTER=true`, `SEMOSS_STORAGE_PROVIDER=minio`, `MINIO_REGION`, `MINIO_BUCKET=semoss`, `MINIO_ACCESS_KEY`, `MINIO_SECRET_KEY`, `MINIO_ENDPOINT=http://minio:9000` |
| Redis | `SEMOSS_IS_CLUSTER_REDIS=true` (cluster sync), `REDIS_ENABLED=true` (room cache and agent run queue), `REDIS_HOST=redis`, `REDIS_PORT=6379` |
| ZooKeeper | `SEMOSS_IS_CLUSTER_ZK=true`, `ZK_SERVER=zookeeper:2181` |
| Node identity | `HOST_IP` (`semoss1:8080` / `semoss2:8080`), unique per node. Without it the engine generates a random id (`semoss-with-postgres-minio-zk.yml:115-116`; `AppCloudClientProperties.java:48-56`) |

```mermaid
flowchart LR
    subgraph host["Docker host (localhost)"]
      B((Browser))
    end
    subgraph net["external network semoss-net"]
      S1["semoss1<br/>image local-monolith or semoss-dev<br/>:8080 (cmd runCS.sh)"]
      S2["semoss2<br/>:8080"]
      DB[("db / postgres:18<br/>:5432<br/>vol pgdata")]
      MN[("minio<br/>:9000 S3, :9001 console<br/>vol minio_data")]
      RD[("redis:7<br/>:6379<br/>vol redis_data")]
      RI["redis-ui<br/>RedisInsight :5540"]
    end
    B -- "9090" --> S1
    B -- "9091" --> S2
    B -- "9001" --> MN
    B -- "5540" --> RI
    S1 -- "JDBC (8 system DBs)" --> DB
    S2 -- JDBC --> DB
    S1 -- "push/pull assets (rclone/S3)" --> MN
    S2 -- "push/pull assets" --> MN
    S1 <-- "sync notifications, room cache, run lease" --> RD
    S2 <-- "sync notifications" --> RD
    RI --> RD
```

The diagram shows the two-node Redis stack:
- Each node publishes container port 8080 on its own host port.
- Both nodes keep their system databases in the one Postgres and use MinIO as central asset storage (`CentralCloudStorage`).
- Both coordinate through Redis: `RedisClusterSynchronizer` for asset change notifications, `RoomMessageStore` and `ClusterRoomTurnLock` for rooms and agents (`bastion-engine/docs/cloud_and_cluster/cluster_synchronization.md:9-45`).
- The ZooKeeper variant replaces `redis`/`redis-ui` with `zookeeper:3.9` on 2181 (`ZKClusterSynchronizer`). It provides no room or agent Redis features.
- The single-node variants have only `semoss` + `db` (+ `minio`). The basic variant keeps SEMOSS assets in the seven `semoss_*` volumes instead of MinIO.

### 6.2 Supporting engines (`bastion-engine/docker-compose-examples/engines/`)

All of these join the external `semoss-net`. SEMOSS-in-Docker reaches them by container name on the internal port.

| File | Image | Container | Host:container ports | Volumes | Healthcheck |
| --- | --- | --- | --- | --- | --- |
| `semoss-chroma.yml` | `chromadb/chroma:1.0.0` | `semoss-chroma` | 8000:8000 | `chroma-data` | none |
| `semoss-weaviate.yml` | `semitechnologies/weaviate:1.38.6` | `semoss-weaviate` | 8081:8080, 50051 (gRPC) | `weaviate-data` | none; API-key auth |
| `semoss-opensearch.yml` | `opensearchproject/opensearch:2.19.5` + dashboards | `semoss-opensearch(-dashboards)` | 9200, 9600, 5601 | `opensearch-data` | none; `OPENSEARCH_INITIAL_ADMIN_PASSWORD` overridable from env/.env |
| `semoss-pgvector.yml` | `pgvector/pgvector:pg18` | `semoss-pgvector` | 5433:5432 | `pgvector-data` | `pg_isready` |
| `semoss-clickhouse.yml` | `clickhouse:25.8` | `semoss-clickhouse` | 8123, 9010:9000 | data and logs | wget `/ping` |
| `semoss-minio.yml` | `pgsty/minio` + one-shot `pgsty/mc` `createbucket` | `semoss-minio` | 9100:9000, 9101:9001 | `minio-data` | `mc ready local` |
| `semoss-sftp.yml` | `atmoz/sftp:alpine` | `semoss-sftp` | 2222:22 | `sftp-data` at `/home/foo` | `nc -z` |
| `semoss-mail.yml` | `greenmail/standalone:2.1.13` | `semoss-mail` | 3025/3110/3143/3465/3995/3993, 8085:8080 | in-memory | readiness URL |
| `semoss-maintained/unoserver/semoss-unoserver.yml` | `quay.io/semoss/unoserver:latest` (amd64 only) | `semoss-unoserver` | 8082:8080 | - | none |
| `semoss-maintained/node-builder/semoss-node-builder.yml` | `quay.io/semoss/smss-node-builder:latest` | `semoss-node-builder` | 3000 | - | none |

Starting one of these doesn't register an engine in SEMOSS; that is done in the app (`docker_deployment.md:62`).

### 6.3 Dev-server compose (not in any repo)

From `bastion-support/docs/reference/AWS_DEPLOYMENT.md:149-190` (dated observations):
- **Services:** `db` (`postgres:18`), `semoss` (`semoss:validate`) and `caddy` (`caddy:2-alpine`), all `restart: always`. Only Caddy publishes host ports (80, 443).
- **Volumes:** named volumes prefixed `semoss-with-postgres_`, which suggests the host file derives from the engine's `semoss-with-postgres.yml`. They include `/opt/semosshome/user` and `/opt/semosshome/room`.
- **Config files:** `.env` holds `HOST` and the Postgres password. `Caddyfile` is bind-mounted as a single file.
- **Not persisted:** Tomcat logs, the Playwright browser cache and regenerated startup files reset when the container is recreated.
- **Unverified:** the exact contents of `~/build/docker-compose.yml`, Dockerfile and Caddyfile, which exist only on the host.

### 6.4 Other compose

- `bastion-engine/test/resources/compose.yaml`: SFTP test fixture with a developer-specific bind path.
- `sonarqube/sonarcube.yml`: `sonarqube:community` on 9000 with three named volumes.

## 7. Scripts and the local developer workflow

### 7.1 `createLocalDockerScript.sh`, step by step

1. `set -e`, then `cd ../../Semoss` and `mvn clean install -U -DskipTests=true`. This installs the engine (including the shaded-dependencies jar) into `~/.m2` (`createLocalDockerScript.sh:9-11`).
2. `cd ../Monolith` and `mvn clean install -U -DskipTests=true`, which produces `target/monolith-<ver>.war` (`:13-16`).
3. Stages `../Semoss/js` into `target/docker-js` without `node_modules` (`:18-21`).
4. `docker build --no-cache -f local-docker-testing/Dockerfile -t local-monolith .`, with the server repo root as context (`:23-25`).
5. `trivy image --severity HIGH,CRITICAL --scanners vuln --output results.txt local-monolith:latest`. If Trivy isn't installed, `set -e` makes the script fail after the image was already built (`:30-32`).

`createLocalFipsDockerScript.sh` does the same with `-P dev,fips` and `Dockerfile.fips`, tagging `local-monolith-fips`. It skips the js staging. `--push` retags to `${IMAGE_TAG:-local-monolith-fips}` and pushes; this is the only push logic in any repo (`createLocalFipsDockerScript.sh:17-30`).

### 7.2 Other scripts

- `bastion-support/support-scripts/bastion-local.sh` **doesn't use Docker at all.** It starts, stops or checks status of the Vite dev server for `packages/client` on port 5173. It proxies `/Monolith` to `ENDPOINT` in `packages/client/.env`, which defaults to the bastion-dev site, and health-checks `/Monolith/api/config` for `"setupRequired"` (`bastion-local.sh:17-19,48-76`; `LOCAL_DEVELOPMENT.md:13-21,51-58`; `bastion-client/packages/client/.env:3,6`).
- The Vite proxy target comes from `env.ENDPOINT` and the module from `env.MODULE` (`libs/config/src/create-vite-config.ts:140-155`). The build uses `base: "./"` (`:125`), so the bundle can be served from any path.
- `bastion-client/docs/deployment/local-container.md` builds the client (`pnpm exec turbo run build --filter=@semoss/client`). It then `docker exec -u 0 semoss` to empty `.../webapps/SemossWeb/packages/client/dist`, `docker cp`s `packages/client/dist/.` into it, and `chown 1001:1001`. The result is served at `http://localhost:9090/SemossWeb/packages/client/dist/#/`. This lives in the writable layer, so recreating the container loses it (`:12-33`).
- **Discrepancy:** that doc hard-codes `/opt/apache-tomcat-11.0.24`, but current images use 11.0.27 (`Dockerfile.ubuntu22.04:9`). Use `$TOMCAT_HOME`.

### 7.3 Developer commands on Windows (Docker Desktop with the WSL2 backend)

Prerequisites: Docker Desktop running on the WSL2 backend; JDK and Maven matching the engine/server poms (covered elsewhere in the KB); about 10 GB of free disk for the base image (size Unverified). Shell scripts should run in Git Bash or WSL.

Path A1, the published upstream image with no Bastion code (PowerShell):

```powershell
docker network create semoss-net
cd C:\Bastion\bastion-engine\docker-compose-examples
docker compose -f semoss-with-postgres.yml up -d
docker compose -f semoss-with-postgres.yml logs -f semoss
# open http://localhost:9090/#/  and register (native registration is enabled)
```

Path A2, Bastion engine and server in `local-monolith`. The script can't run as-is because it expects sibling folders `Semoss` and `Monolith`. These are the equivalent manual steps (PowerShell):

```powershell
cd C:\Bastion\bastion-engine;  mvn clean install -U -DskipTests=true
cd C:\Bastion\bastion-server;  mvn clean install -U -DskipTests=true
if (Test-Path target\docker-js) { Remove-Item -Recurse -Force target\docker-js }
Copy-Item -Recurse ..\bastion-engine\js target\docker-js
if (Test-Path target\docker-js\node_env\node_modules) { Remove-Item -Recurse -Force target\docker-js\node_env\node_modules }
docker build -f local-docker-testing/Dockerfile -t local-monolith .
docker network create semoss-net   # once; ignore "already exists"
cd local-docker-testing\local-docker-compose
docker compose -f semoss-with-postgres.yml up -d
```

To use the script itself from Git Bash, either create junctions `C:\Bastion\Semoss` and `C:\Bastion\Monolith` pointing at the Bastion repos (PowerShell: `New-Item -ItemType Junction -Path C:\Bastion\Semoss -Target C:\Bastion\bastion-engine`, and the same for Monolith), or edit a copy outside the repo. Then convert it to LF (`sed 's/\r$//' createLocalDockerScript.sh > /tmp/build.sh`) and run it from `local-docker-testing/`.

Rebuilding after a change:

| Changed | What to do |
| --- | --- |
| Engine Java (`bastion-engine/src`) | `mvn install` the engine and then the server (the WAR bundles the shaded engine jar), rebuild `local-monolith`, then `docker compose -f <file> up -d --force-recreate semoss` |
| Server Java | `mvn install` the server, rebuild the image, recreate the container |
| Server `web.xml` | Not picked up: the Dockerfile restores the image's `web.xml` (`Dockerfile:6-19`). Test by editing inside the container, or change the Dockerfile locally |
| Engine `py/`, `meta/`, `project/`, `db/*.smss`, `RDF_Map.prop`, Python dependencies | Not picked up by `local-monolith`, which keeps the base image's `/opt/semosshome` and venv. Copy the files in with `docker cp`, or add a `COPY` in a local Dockerfile variant. Note that the `project` volume hides the image's copy in the basic variant |
| Client | Build it, then `docker cp` into `SemossWeb/packages/client/dist` (7.2). Or use Path B: Vite dev server on 5173 with `ENDPOINT=http://localhost:9090` in `packages/client/.env.local` and `MODULE=/Monolith` |

Resetting:
- `docker compose -f <file> down` stops and keeps the volumes. `down -v` deletes every named volume (Postgres data, SEMOSS assets, MinIO).
- Changing `POSTGRES_PASSWORD` or `init.sql` only takes effect on a fresh `pgdata` volume, so it needs `down -v`.
- The variants share fixed container names and ports, so `down` one before bringing up another (`local-docker-compose/README.md:89-98`).

Logs and debugging:
- `docker compose -f <file> logs -f semoss` (or `semoss1`/`semoss2`) shows Tomcat stdout, since `catalina.sh run` runs in the foreground.
- Tomcat logs are in `$TOMCAT_HOME/logs` inside the container (`AWS_DEPLOYMENT.md:178`). Shell in with `docker exec -it semoss bash` (`-u 0` for root).
- No JDWP port is configured anywhere. To debug, add for example `JAVA_TOOL_OPTIONS: "-agentlib:jdwp=transport=dt_socket,server=y,suspend=n,address=*:5005"` and `ports: ["5005:5005"]` in a local override. This is a recommendation, not repo behaviour.

### 7.4 Windows pitfalls verified in the working tree

- `core.autocrlf=true` in `bastion-server`, and `file` reports CRLF for every `.sh` above.
  - The scripts fail in Git Bash: `set -e\r` is an invalid option.
  - `init-bucket.sh` is bind-mounted into the Linux MinIO container and run by `/bin/sh`. With CRLF the `mc` commands get a trailing `\r`, so the bucket is probably not created (Unverified).
  - Fix with `git config core.autocrlf input` plus a fresh checkout, or with `dos2unix`. The repos have no `.gitattributes` forcing LF.
- The scripts hard-code the upstream folder names (`../../Semoss`, `../Monolith`).
- `trivy` must be on PATH, or the script exits non-zero.
- Port conflicts: 9000 (MinIO vs SonarQube vs ClickHouse native), 5432 (local Postgres), 8000, 8080.
- `unoserver` is amd64-only; on arm hosts it runs under emulation.

## 8. Container runtime configuration

| Topic | Finding | Evidence |
| --- | --- | --- |
| Config lookup order | Engine code reads `RDF_Map.prop` (through DIHelper) first and falls back to container environment variables. Examples: `SEMOSS_IS_CLUSTER`, `SEMOSS_STORAGE_PROVIDER`, `REMOTE_RSERVE`, `LOAD_ENGINES_LOCALLY`, clustered scheduler, Redis keys, `HOST_IP` (env only), `SEMOSS_FIPS`, `LIVEKIT_*`, `HF_HOME`, `R_HOME` | `bastion-engine/src/prerna/cluster/util/ClusterUtil.java:66-111`; `src/prerna/redis/RedisConnectionConfig.java:45-55,332-338`; `src/prerna/cluster/util/clients/AppCloudClientProperties.java:48-56` |
| Env consumed only by startup scripts | No Java code in either repo reads `SETSOCIAL`, `REDIRECT`, `ENABLE_NATIVE*`, `OPTIONAL_COOKIES`, `FE_ROUTE`, `CUSTOM_*` (system DB connections), `NETTY_PYTHON`, `NATIVE_PY_SERVER`, `SMSS_PYTHONHOME`, `R_ON` or `SEMOSS_MAX_POST_SIZE`. They must be consumed by semoss-artifacts `runCS.sh`/`runConfiguration.sh`, which presumably rewrite `RDF_Map.prop`, `social.properties` and the system-DB `.smss` files at startup. **Unverified**: the scripts are not in any repo, and the engine docs point to the upstream `SEMOSS-deployment` repo (`docker_deployment.md:64-66`). This is why compose overrides CMD with `runCS.sh`: plain `start.sh` ignores all of these | grep across `bastion-engine/src`, `bastion-server/src`; `bastion-client/docs/deployment/bastion-dev.md:44` |
| `SEMOSS_MAX_POST_SIZE` | Applied by `setMaxPostSize.sh` only when the container starts through `runConfiguration.sh` or `runCS.sh` | `bastion-client/docs/deployment/bastion-dev.md:38-44` |
| Tomcat env substitution | `${VAR:-default}` in `server.xml`/`context.xml` resolves from env (`EnvironmentPropertySource`) | `Dockerfile.tomcat:121-124` |
| Baked vs mounted | Everything is baked into the image (`/opt/semosshome`, `RDF_Map.prop`, WAR, `web.xml`). The compose files mount no config, only data volumes and `init.sql`/`init-bucket.sh`. The dev host bakes extra config through Dockerfile `RUN` lines (e.g. `NOTIFICATION_DATABASE_ENABLED`, `PORTAL_ORIGIN`) | `deploy-bastion-dev.sh:174-175`; `DEPLOYING_BASTION_DEV.md:23-29` |
| Secrets | Plain env values in compose YAML locally; a `.env` file on the dev host (`HOST`, Postgres password). No Docker secrets, Vault or AWS Secrets Manager integration in the containers. Secrets Manager holds only the RDS test-DB master password | `AWS_DEPLOYMENT.md:137,168-170` |
| Persistence | Single node without object storage: mount `/opt/semosshome/{db,project,model,vector,storage,function,guardrail}`. The dev host also keeps `user` and `room`. Cloud mode: assets in MinIO/S3 plus Postgres. Notifications live in H2 under the `db` volume on the dev host | compose; `AWS_DEPLOYMENT.md:156`; `DEPLOYING_BASTION_DEV.md:190` |
| Volume shadowing | A named volume over `/opt/semosshome/project` hides the image's copy after first use, so new platform projects in a new image don't appear unless they are written into the volume (`deploy-bastion-dev.sh` does this) | `deploy-bastion-dev.sh:10-14,194-203` |
| Logs | Tomcat stdout through `docker logs`; files in `$TOMCAT_HOME/logs`, not persisted | `AWS_DEPLOYMENT.md:156,178` |
| JVM memory | Not set in any repo file (see 3.3). The dev host is a t4g.large with 8 GiB | `AWS_DEPLOYMENT.md:133` |
| Cluster settings | Configure one of `SEMOSS_IS_CLUSTER_REDIS` / `SEMOSS_IS_CLUSTER_ZK`. If both are set, the factory prefers Redis and logs a warning. `REDIS_ENABLED` separately turns on room caching and the agent run queue; `REDIS_SENTINEL_ENABLED` / `REDIS_MASTER_NAME` enable HA | `cluster_synchronization.md:9-22,36-44`; `RedisConnectionConfig.java:52-55`; `bastion-engine/RDF_Map.prop:240-252` |
| Health endpoint | None in Docker. Scripts and docs use `GET /Monolith/api/config` (the `"setupRequired"` key identifies the Bastion server) | `deploy-bastion-dev.sh:231-235`; `bastion-local.sh:70` |

```mermaid
sequenceDiagram
    participant DC as docker compose
    participant PG as postgres (db)
    participant MI as minio
    participant RS as redis / zookeeper
    participant S as semoss container (uid 1001)
    participant T as Tomcat JVM
    DC->>PG: start; first init runs init.sql (8 DBs)
    PG-->>DC: healthy (pg_isready)
    DC->>MI: start minio server; after 10s init-bucket.sh creates "semoss"
    MI-->>DC: healthy (/minio/health/live)
    DC->>RS: start
    RS-->>DC: healthy (ping / ruok)
    DC->>S: run "bash -c runCS.sh" (overrides CMD start.sh)
    Note over S: runCS.sh (semoss-artifacts, Unverified):<br/>apply env to RDF_Map.prop, social.properties,<br/>system DB smss, maxPostSize
    S->>T: catalina.sh run (setenv.sh: env property source, FIPS options if -fips)
    T->>T: deploy webapps/Monolith and SemossWeb
    T->>T: DBLoader loads /opt/semosshome/RDF_Map.prop
    T->>PG: connect LocalMaster, Security, Scheduler, ... via JDBC
    T->>MI: cloud mode: pull engines/projects (rclone/S3)
    T->>RS: register node (HOST_IP), subscribe to sync
    T-->>DC: log "Server startup in ..." (no HEALTHCHECK)
    DC->>S: semoss2 started after semoss1 has started (not healthy)
```

The sequence:
- Compose starts the dependencies in `depends_on` order and waits for their healthchecks.
- The SEMOSS container's `runCS.sh` turns environment variables into SEMOSS config files. This step is inferred, because the script is not in any repo.
- It then runs Tomcat in the foreground. The Monolith webapp's `DBLoader` loads `RDF_Map.prop` (`bastion-server/src/prerna/web/conf/DBLoader.java:198-199,370`) and opens the system databases.
- In cloud mode it syncs assets from MinIO and registers with the sync backend.
- The only readiness signal is the `Server startup in` log line (used by `ubuntu2404.yml:136-140`) or a `GET /Monolith/api/config`.

## 9. Cloud, AWS and multi-node: docs vs code

What the docs say:
- **Engine docs** describe local Docker only, multi-node sync (Redis/ZooKeeper plus central storage) and the workflow map. For Kubernetes and infrastructure they defer to the external upstream `SEMOSS-deployment` repo (`bastion-engine/docs/cloud_and_cluster/docker_deployment.md:64-66`; `docs/deployment/docker_configuration.md:29-31`; `cluster_synchronization.md:47`; `central_cloud_storage.md:43-49`). Their sync and storage descriptions match the code (`ClusterSynchronizerFactory`, `RedisClusterSynchronizer`, `ZKClusterSynchronizer`, `CentralCloudStorage`). JVM `ReentrantLock`s are local only, not distributed (`central_cloud_storage.md:29-31`).
- **`AWS_DEPLOYMENT.md`** (Bastion-only):
  - Two hand-built environments in `us-east-1`, tagged `ManagedBy=manual-claude` and "not managed by Terraform" (`:117-119`).
  - Each has one VPC with a single public subnet, an internet gateway, a security group (443/80 open; 22 limited to operator `/32`s), one arm64 EC2 instance (Bastion `t4g.large`, 50 GiB gp3, unencrypted), and an Elastic IP. There is no NAT, no load balancer and no instance profile (`:117-147`).
  - DNS is GoDaddy A records; TLS is Caddy with Let's Encrypt (`:252-269`).
  - A `db.t3.micro` PostgreSQL 16 RDS instance holds test data only; the SEMOSS system DBs run in the `postgres:18` container (`:135-137,149-162`).
  - Base image: `quay.io/semoss/semoss:6.0.0-ubuntu22`, pinned by digest (`:35-46`).
  - Nothing is backed up regularly, and updates are manual (`:106-111`).
- **`DEPLOYING_BASTION_DEV.md`** and `deploy-bastion-dev.sh` describe the actual container deployment (sequence below).

What `deploy-bastion-dev.sh` does:
1. Preflight: fetch the repos, check the client ref is clean, check SSH (`deploy-bastion-dev.sh:36-53`).
2. Diff engine and server refs against their merge base with upstream, and `git archive` the added or changed `src/*.java` and the engine `py/`, `meta/` and `project/` files. Stop on upstream deletions (`:55-91`).
3. Build the client with Node 24 using `--force`, and assert `<title>Bastion</title>` (`:93-109`).
4. `scp` the archives (`:111-118`).
5. On the host: `javac` inside a throwaway container of the base image, against `WEB-INF/classes`, `WEB-INF/lib/*` and `~/build/lib` (`:131-135`).
6. Check overlay API compatibility with `check-overlay-api.sh`, and check the upstream file hashes (`:141-162`).
7. Seed `Notification.smss` into the db volume (`:168-169`).
8. Rewrite the Dockerfile `FROM` and Tomcat paths, and add the notification and engine-overlay lines (`:170-181`).
9. Back up, swap the directories, and write the `project/` files into the volume (`:183-203`).
10. `docker build -q -t semoss:validate . && docker compose up -d` (`:207`).
11. Append to `DEPLOYED.log`, prune to 3 backups, prune images (`:208-226`).
12. Poll `/Monolith/api/config` for 5 minutes and compare the live bundle name (`:229-240`). The script prints the rollback command at the end.

Known constraint: since 2026-11-17 the `dev` branches are ahead of the 6.0.0 base image, so server and engine deployments need `BASE_IMAGE=<matching semoss-dev snapshot>` (`DEPLOYING_BASTION_DEV.md:177-186`).

| Capability | Status in the repos | Evidence |
| --- | --- | --- |
| Building a Bastion image in CI | Absent. No GitLab CI in engine or server; client CI only makes a tarball/WAR, triggered manually or on schedule | `bastion-client/.gitlab-ci.yml:12-22,187-245` |
| Registry push (ECR or other) | Absent for Bastion. Upstream pushes to quay.io; the only local push option is `createLocalFipsDockerScript.sh --push` | workflows; `createLocalFipsDockerScript.sh:27-30` |
| AWS compute for containers | Documented only: one EC2 host with Docker Engine 25 and Compose 2.39, built by hand | `AWS_DEPLOYMENT.md:117-162` |
| ECS/Fargate task definitions, EKS manifests, Helm | Absent (no `*.tf`, CloudFormation, `k8s`, Helm or task-definition files found). Upstream `SEMOSS-deployment` is referenced but not vendored | file search; `docker_deployment.md:66` |
| IaC | Absent. Explicitly "not managed by Terraform" | `AWS_DEPLOYMENT.md:119` |
| Deployment automation | `deploy-bastion-dev.sh`, run from an operator workstation over SSH, with no AWS API calls. Helper scripts: `bastion-dev-ssh-access.sh` and `semoss-access.py` (security-group rules) | `DEPLOYING_BASTION_DEV.md:188-194` ("There is no CI/CD") |
| Multi-node in AWS | Not deployed. The code and the compose examples support Redis/ZooKeeper sync with MinIO/S3 storage; the AWS environment runs a single node | compose; `AWS_DEPLOYMENT.md:106-108` |
| Persistent storage | Docker named volumes on the instance's root EBS volume (deleted on termination). No EFS and no S3 for SEMOSS assets | `AWS_DEPLOYMENT.md:133,156` |
| Health checks and load balancing | No ALB or target group. Caddy proxies `:443` to `semoss:8080` | `AWS_DEPLOYMENT.md:151-155` |
| Edge hardening | Caddy rules return 404 for source files that the SemossWeb webapp would otherwise serve (`*.md`, `*.json`, `*.yaml`, `*.ts`, `/libs/*`, ...), and set `Cache-Control: no-cache` on bundle HTML | `bastion-support/docs/reference/EDGE_HARDENING.md:17-60`; `AWS_DEPLOYMENT.md:155` |

Plainly stated:
- **What exists for AWS:** a documented, manually built single EC2 host running Docker Compose, with an SSH- and script-driven overlay deployment.
- **What is absent:** registry push of Bastion images, ECS, EKS, IaC, autoscaling, managed TLS through ACM/ALB, EFS/S3 persistence for SEMOSS home, ElastiCache/ZooKeeper, CloudWatch integration and backups.

## 10. How the client UI gets into a container

| Context | Mechanism | Path served | Evidence |
| --- | --- | --- | --- |
| Published upstream images | `update_latest_dev.sh` installs upstream SemossWeb | `/SemossWeb/...` (also `/` on the dev host) | `Dockerfile.ubuntu22.04:74` (Unverified contents); `EDGE_HARDENING.md:19-30` |
| Local container | `docker cp` of `packages/client/dist` into `webapps/SemossWeb/packages/client/dist`; temporary writable layer | `http://localhost:9090/SemossWeb/packages/client/dist/#/` | `bastion-client/docs/deployment/local-container.md:18-33` |
| Hybrid local | Vite dev server on 5173 proxies `/Monolith` (with WebSockets) to `ENDPOINT` | `http://localhost:5173/#/` | `bastion-local.sh`; `create-vite-config.ts:140-155` |
| Dev server | `deploy-bastion-dev.sh` uploads `dist` to `~/build/dist`; the host Dockerfile `COPY`s it into `${TOMCAT_HOME}/webapps/SemossWeb/packages/client/dist/` in `semoss:validate`; Caddy fronts Tomcat | `/packages/client/dist/` | `deploy-bastion-dev.sh:115,173,192,207,236`; `bastion-client/docs/deployment/bastion-dev.md:145` |
| CI artifact | Tarball `bastion-client-<ver>.tar.gz` (client, browser-automation, enterprise-usage dists + `index.html`) in the GitLab generic package registry. "The image build COPYs [it] into the SEMOSS container", but no such image build exists in any repo. The optional WAR (`BUILD_WAR=true`) is for external Tomcats | `bastion-client/.gitlab-ci.yml:1-6,187-245` |

There is no separate Nginx or client container.

## 11. Security and hardening

| Area | Finding | Evidence |
| --- | --- | --- |
| Non-root | Final images run as `USER 1001` (group 0). The local Dockerfiles switch to root for the WAR swap and back to 1001. Builder images run as root | `Dockerfile.ubuntu22.04:197`; `local-docker-testing/Dockerfile:4,61` |
| Base images | Full distro bases (Ubuntu, UBI, AL2023, nvidia/cuda), not distroless. They carry vim, nano, git, curl, rclone, Maven, Copilot CLI, the Docker-free chroot toolchain and compilers in builder stages. UBI uses `:latest`; the Copilot CLI is `latest`; uv is unpinned on purpose. The unoserver and node-builder images are `:latest` | Dockerfiles |
| Reproducibility | `git clone` of semoss-artifacts `HEAD` and `ADD` of a pyproject from upstream `dev` at build time; nightly `no-cache` rebuilds. The same tag can hold different content from one day to the next, and Quay prunes snapshot tags (`AWS_DEPLOYMENT.md:111`). The dev host pins its base by digest | `Dockerfile.ubuntu22.04:72`; `Dockerfile.python:77` |
| Integrity | Node tarball checked against its SHASUMS (fetched from the same origin); BC-FIPS jars checked against SHA-256 hashes pinned in the Dockerfile; `curl ... \| bash` installers for rustup, uv and rclone | Dockerfiles |
| Scanning | `snyk-code.yml` is Snyk **Code** (SAST) on manual dispatch with `continue-on-error`, uploading SARIF to GitHub; it doesn't scan containers. Container CVE scanning happens only in the local scripts via Trivy (HIGH/CRITICAL to `results.txt`). Upstream commit messages mention "image and Snyk scans" (`fb6d112cb`). None of this runs on Bastion GitLab | `bastion-engine/.github/workflows/snyk-code.yml:1-36`; `createLocalDockerScript.sh:30-32` |
| FIPS | A build-time switch with verification in CI and a runtime check script. Constraints are in section 5 | section 5 |
| Secrets in layers | No secrets are baked into the repo Dockerfiles. Compose files carry placeholder credentials in plain text. Native registration and access keys are enabled in every example ("local/dev only") | compose READMEs |
| Edge | Without the dev-host Caddy rules, the SemossWeb webapp built with `warSourceDirectory=${basedir}` would serve the whole client repo (lockfile, sources, docs) | `EDGE_HARDENING.md:17-37` |
| Docker socket | `Dockerfile.dind` usage mounts the host socket (CI tooling only) | `Dockerfile.dind:1` |
| Host | IMDSv2 required, no instance profile, unencrypted root EBS, SSH limited to `/32`s, and an IAM user's long-term keys used without MFA for operator actions | `AWS_DEPLOYMENT.md:133,205-207` |

## 12. Additional topics found

- **Agent execution sandboxing:** chroot templates (`/opt/chroot`, fakechroot/fakeroot, `CHROOT_*` env) and the Node `ExecuteNodeCode` tool environment (`/opt/node`, `js/node_env`, `AGENT_DEFAULT_TOOLS_ENABLE_NODE`) are built into every image. The GitHub Copilot CLI is installed in every final image.
- **Playwright/browser automation:** the system deps are installed in the Ubuntu images only. The browsers (about 1.5 GB) download at first use and again after every container recreate (`AWS_DEPLOYMENT.md:108,157`).
- **SEMOSS-maintained sidecars:** `unoserver` handles document conversion and `smss-node-builder` builds project client apps. Both are reached through `UNOSERVER` / `NODE_SERVER_ENDPOINT` on `semoss-net`.
- **Overlay model on bastion-dev:** compatibility guards (`check-overlay-api.sh`, upstream hash checks) prevent `NoSuchMethodError` regressions. Overlays can't deliver deleted files, Maven dependency changes, Python packages or resources (`DEPLOYING_BASTION_DEV.md:188-194`).
- **Multi-arch:** upstream images are amd64 + arm64, and the dev host is arm64 (Graviton).

## 13. Gaps, discrepancies and open questions

1. Unverified: the semoss-artifacts scripts (`runCS.sh`, `runConfiguration.sh`, `update_latest_dev.sh`, `config.sh`, `server.xml`, `context-*.xml`, `build_chroot_template.sh`). These define env handling, ports, JVM options and the webapp layout. Confirm by cloning `github.com/SEMOSS/semoss-artifacts` or by inspecting a running container.
2. Unverified: image sizes and build times. The daemon wasn't running, and the repos record no numbers.
3. Unverified: the dev host's `~/build/Dockerfile`, `docker-compose.yml` and `Caddyfile` are not version-controlled. **Risk: the production-like deployment definition lives on one host.**
4. Doc vs code: the engine docs say the Monolith local stacks create their own network, but they use external `semoss-net`.
5. Doc vs code: the FIPS compose README's provider check greps the wrong file.
6. Doc vs code: `FIPS.README.md` says the FIPS and non-FIPS stacks can run side by side; the fixed container names prevent it.
7. Doc vs code: `local-container.md` hard-codes Tomcat 11.0.24 while the images use 11.0.27.
8. Doc vs code: the engine README says container `db` where the container is named `postgres`.
9. Doc vs code: the client CI says "the image build COPYs" its tarball, but no such image build exists.
10. Doc vs code: `github_actions_workflows.md` implies `all-docker-builds` covers every image; it skips al2023, ubi8 and CUDA.
11. Scripts are not portable to the Bastion layout (`../../Semoss`, `../Monolith`), and CRLF line endings break `.sh` files on Windows.
12. `local-monolith` doesn't pick up the engine's `py/`, `meta/`, `project/`, `db/` or `RDF_Map.prop` changes, the server's `web.xml`, or Bastion Python dependencies. `python-builder` installs upstream `dev`'s `pyproject.toml`, not Bastion's.
13. `semoss2` waits only for `semoss1` to have started; the SEMOSS services have no healthcheck.
14. `user: "1001:1001"` in compose vs `1001:0` ownership in the image: works today, but the group mismatch is fragile.
15. `python-builder:3.14-gpu` may not exist (the CUDA build depends on it). Compatibility of Ubuntu-built Python inside UBI/AL2023 is unverified.
16. Recommendation (not implemented anywhere): build a Bastion image in GitLab CI.
    - Starting point: `FROM` a digest-pinned `semoss` release, then `COPY` the Bastion WAR, client tarball and engine semosshome deltas. Or build `Dockerfile.ubuntu22.04` with a Bastion `update_latest_dev.sh` equivalent.
    - CI steps: scan with Trivy, push to GitLab Container Registry or ECR, and run with compose on EC2 or on ECS.
    - Supporting services: RDS Postgres, S3 as `SEMOSS_STORAGE_PROVIDER`, ElastiCache Redis for multi-node, Secrets Manager for the `CUSTOM_*_PASSWORD` / storage keys, and an ALB with ACM health-checking `/Monolith/api/config`.
    - This belongs in documents 15 and 17 as a recommended target, clearly marked as not present.

---

# Agent summary

## Summary (for the coordinator)

I couldn't write `C:\Bastion\Refdoc\_working\analysis-containers.md` because Write is blocked for subagents. Please save everything after this summary, starting at "# Analysis: Docker containerization", to that path. I didn't change any repo and didn't build or run any container. Docker CLI 29.9.2 and Compose v5.6.1 are installed, but the Docker Desktop daemon wasn't running, so image sizes and in-image contents could not be checked.

**Key facts**
- Every Dockerfile, compose file and image workflow is unchanged upstream SEMOSS. `git log` shows no Bastion commits on those paths.
- The engine Dockerfiles `git clone github.com/SEMOSS/semoss-artifacts` and run `update_latest_dev.sh`. That script pulls the published upstream engine, WAR, SemossWeb client and semosshome from Maven. The images therefore contain upstream code, never Bastion code.
- Chain: `tomcat-builder` (Ubuntu 22.04, Zulu 25, Tomcat 11.0.27, Maven 3.10.0, optional BC-FIPS) and `python-builder` (uv, CPython 3.14, `semossvenv`) feed seven final OS images (ubuntu22/24/26, ubi8/9, al2023, cuda). All run as `USER 1001` with no EXPOSE, VOLUME or HEALTHCHECK.
- Images are published only to `quay.io/semoss/*`, by GitHub Actions on SEMOSS's CodeBuild runners. These workflows don't run on Bastion's GitLab, and Bastion has no registry, no image pipeline and no CI/CD.
- Bastion code reaches a container in two ways only:
  - **Locally:** `createLocalDockerScript.sh` layers the local WAR onto `semoss-dev:6.1.0-SNAPSHOT-ubuntu22-latest`.
  - **On the dev server:** `deploy-bastion-dev.sh` adds class/file overlays to an upstream image (`semoss:validate`), using a Dockerfile, compose file and Caddyfile that exist only on the EC2 host.
- The client UI is never in a repo Dockerfile. It gets in by `docker cp` (local) or by the host Dockerfile's `COPY` into `webapps/SemossWeb/packages/client/dist`.
- Nothing exists for AWS container deployment: no ECR, ECS, EKS, Helm or IaC. The dev environment is one hand-built EC2 host running compose (`db`, `semoss`, `caddy`).
- Windows breaks the local scripts:
  - They `cd ../../Semoss` and `../Monolith`, which don't exist under `C:\Bastion`.
  - The working tree has CRLF line endings (`core.autocrlf=true`), which breaks the `.sh` files, including `init-bucket.sh` mounted into MinIO.
  - The script requires Trivy.

**Open questions**
- What `runCS.sh`, `update_latest_dev.sh`, `server.xml` and `config.sh` in semoss-artifacts actually do, including the env-to-RDF_Map/social.properties rewriting and JVM heap settings.
- The real image sizes.
- Whether the Ubuntu-built Python works inside the UBI and AL2023 images.
- Whether `python-builder:3.14-gpu` exists.
- The contents of the dev host's `~/build` Dockerfile and compose file.

---

