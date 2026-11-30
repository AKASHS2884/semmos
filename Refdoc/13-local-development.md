# 13 — Local Development (Windows)

This is a step-by-step guide to running Bastion on a Windows machine with the repos at `C:\Bastion\bastion-*`. It covers three paths:
- **A. Everything in Docker** — the full stack on your laptop.
- **B. Hybrid** — backend in Docker (or a shared server), client on the Vite dev server with hot reload.
- **C. From source in an IDE** — Tomcat running the WAR directly.

Commands come from repo scripts and docs and were not executed during this analysis. Steps that are not backed by a repo script are marked `Unverified` or "recommendation".

Sources: `bastion-support/docs/reference/LOCAL_DEVELOPMENT.md`, `bastion-support/support-scripts/bastion-local.sh`, `bastion-client/README.md`, `bastion-client/AGENTS.md`, `bastion-client/docs/deployment/local-container.md`, `bastion-server/local-docker-testing/*`, `bastion-engine/docker-compose-examples/*`, `_working/analysis-containers.md` §7, `analysis-server.md` §11.

## 1. Prerequisites

| Tool | Version | Notes |
| --- | --- | --- |
| Git for Windows (Git Bash) | current | Needed for the `.sh` scripts |
| JDK | 21 (e.g. Temurin or Zulu 21) | Engine and server compile target |
| Maven | 3.9.x | `mvn -v` should show Java 21 |
| Node.js | 24.18.0 (range `>=24.4.0 <25`) | Use fnm or nvm-windows |
| pnpm | 10.13.1 | `corepack enable` then `corepack prepare pnpm@10.13.1 --activate` |
| Docker Desktop | current, WSL2 backend | Allocate 8 GB+ memory (recommendation) |
| Trivy | optional | Only if you run the upstream image script unchanged |
| GitLab access | PAT with `write_repository`, `api` | `bastion-support/docs/DEVELOPER_ONBOARDING.md:16-61` |

### 1.1 One-time repo setup

```powershell
# PowerShell
cd C:\Bastion
# Keep LF endings so .sh scripts work inside Linux containers and Git Bash
git -C bastion-server config core.autocrlf input
git -C bastion-engine config core.autocrlf input
# Re-checkout to apply (only if you have no local changes!)
git -C bastion-server checkout -- .
git -C bastion-engine checkout -- .
# Junctions so upstream scripts that expect ../Semoss and ../Monolith work
New-Item -ItemType Junction -Path C:\Bastion\Semoss   -Target C:\Bastion\bastion-engine
New-Item -ItemType Junction -Path C:\Bastion\Monolith -Target C:\Bastion\bastion-server
```

Also, before putting real credentials in `bastion-engine/RDF_Map.prop` or `social.properties`, run `bastion-engine/dev-scripts/set-assume-unchanged.ps1` so Git ignores your local edits.

Be aware that a Maven build of the engine sets your `core.hooksPath` and rewrites license headers; see [11-build-and-packaging.md](11-build-and-packaging.md) §2.3.

## 2. Path A — everything in Docker

### A1. Quick start with the published upstream image (no Bastion code)

Good for seeing the platform run and testing infrastructure; it contains upstream SEMOSS only.

```powershell
docker network create semoss-net
cd C:\Bastion\bastion-engine\docker-compose-examples
docker compose -f semoss-with-postgres.yml up -d
docker compose -f semoss-with-postgres.yml logs -f semoss
```

Wait for `Server startup in` in the log, then open `http://localhost:9090/` (upstream client) and register (native registration is enabled in the examples). Check readiness: `curl http://localhost:9090/Monolith/health/ready`.

### A2. Bastion engine + server in `local-monolith`

1. Build the engine and server and the image (PowerShell):

   ```powershell
   cd C:\Bastion\bastion-engine;  mvn clean install -U -DskipTests=true
   cd C:\Bastion\bastion-server;  mvn clean install -U -DskipTests=true
   if (Test-Path target\docker-js) { Remove-Item -Recurse -Force target\docker-js }
   Copy-Item -Recurse ..\bastion-engine\js target\docker-js
   if (Test-Path target\docker-js\node_env\node_modules) { Remove-Item -Recurse -Force target\docker-js\node_env\node_modules }
   docker build -f local-docker-testing/Dockerfile -t local-monolith .
   ```

   Or, with the junctions from §1.1, run the upstream script in Git Bash: `cd /c/Bastion/bastion-server/local-docker-testing && bash createLocalDockerScript.sh` (needs Trivy).

2. Start the stack:

   ```powershell
   docker network create semoss-net   # once; ignore "already exists"
   cd C:\Bastion\bastion-server\local-docker-testing\local-docker-compose
   docker compose -f semoss-with-postgres.yml up -d
   docker compose -f semoss-with-postgres.yml logs -f semoss
   ```

3. Put the Bastion client into the container (the image ships the upstream client). In Git Bash, from `C:\Bastion\bastion-client`:

   ```bash
   fnm exec --using=24.18.0 -- pnpm install --frozen-lockfile
   fnm exec --using=24.18.0 -- pnpm exec turbo run build --filter=@semoss/client
   DIST='/opt/apache-tomcat-11.0.27/webapps/SemossWeb/packages/client/dist'   # $TOMCAT_HOME in the image; older docs say 11.0.24
   docker exec -u 0 semoss rm -rf "$DIST"
   docker exec -u 0 semoss mkdir -p "$DIST"
   docker cp packages/client/dist/. semoss:"$DIST"/
   docker exec -u 0 semoss chown -R 1001:1001 "$DIST"
   ```

   Confirm the Tomcat path first with `docker exec semoss bash -c 'echo $TOMCAT_HOME'`.

4. Open `http://localhost:9090/SemossWeb/packages/client/dist/#/`.

5. First login: on an empty system the server redirects to setup. Create the first admin with native registration, or set `SMSS_INITIAL_ADMIN` in the compose environment, or call `POST /Monolith/api/auth/createInitialAdmin` (Bastion; the client has no setup screen yet).

6. Optional: seed the standard guardrails with the Pixel in `bastion-support/docs/reference/GUARDRAIL_SEEDING.md`.

The copied client lives in the container's writable layer and is lost on `docker compose down` or recreate; repeat step 3.

### A3. Multi-node variants

Use `semoss-with-postgres-minio.yml` (MinIO object storage), `semoss-with-postgres-minio-redis.yml` (2 nodes on 9090/9091 + Redis + RedisInsight on 5540) or `semoss-with-postgres-minio-zk.yml` (2 nodes + ZooKeeper). Run only one variant at a time (same container names and ports). MinIO console: `http://localhost:9001`.

### A4. Rebuild after a change

| You changed | Do this |
| --- | --- |
| Engine Java | `mvn install` engine, then server; rebuild `local-monolith`; `docker compose -f <file> up -d --force-recreate semoss` |
| Server Java | `mvn install` server; rebuild image; recreate container |
| Server `web.xml` | Not picked up (the image's `web.xml` is restored). Edit inside the container or adjust a local Dockerfile |
| Engine `py/`, `meta/`, `project/`, `db/*.smss`, `RDF_Map.prop`, Python deps | Not picked up by `local-monolith`. `docker cp` the files into `/opt/semosshome/...` or add `COPY` lines to a local Dockerfile variant. A `project` volume hides the image's copy |
| Client | Rebuild and repeat A2 step 3, or use Path B |

### A5. Stop and reset

```powershell
docker compose -f semoss-with-postgres.yml down       # keep data
docker compose -f semoss-with-postgres.yml down -v    # delete all volumes (Postgres, SEMOSS assets, MinIO)
```

Changing `POSTGRES_PASSWORD` or `init.sql` needs `down -v` (they apply only to a fresh `pgdata` volume).

## 3. Path B — hybrid: Vite client against a backend

Fastest loop for UI work. The Vite dev server on `http://localhost:5173` proxies `${MODULE}` (`/Monolith`) to `ENDPOINT`, including WebSockets (`libs/config/src/create-vite-config.ts:139-158`).

1. Install (Git Bash or PowerShell, in `C:\Bastion\bastion-client`):

   ```bash
   fnm exec --using=24.18.0 -- pnpm install --frozen-lockfile
   ```

2. Choose the backend in `packages/client/.env.local` (git-ignored; do not edit the tracked `.env`):

   ```ini
   # Local Docker backend from Path A
   ENDPOINT=http://localhost:9090
   MODULE=/Monolith
   ```

   Without `.env.local`, the tracked `.env` points at the **shared bastion-dev server** — you will be working against shared data with your bastion-dev username (case-sensitive).

3. Start the client:

   ```bash
   pnpm dev:client
   ```

   Or use `bastion-support/support-scripts/bastion-local.sh start|status|restart|stop` (Git Bash/WSL; it relies on `lsof` and `nohup`, which Git Bash lacks, so `pnpm dev:client` is simpler on Windows).

4. Open `http://localhost:5173/#/`.

5. Before handing off client work: `pnpm check`, `pnpm lint:types`, `pnpm lint:design`, `pnpm test`, `pnpm build` (`bastion-client/AGENTS.md`).

## 4. Path C — from source with Tomcat (Unverified recipe)

There is no repo script for this; it follows from `web.xml` and `DBLoader`.

1. Install JDK 21 and Tomcat 11.0.27.
2. `mvn clean install -DskipTests` in `bastion-engine`, then `mvn clean package -DskipTests` in `bastion-server`.
3. Use the `bastion-engine` folder as the SEMOSS home. In `bastion-engine/RDF_Map.prop` set `BaseFolder` to `C:\Bastion\bastion-engine` (and fix other Windows paths such as `NODE_HOME`, `PYTHONHOME`).
4. Python: create the venv expected by `PYTHONHOME` (`py/install_config/.venv`) with uv and `py/install_config/pyproject.toml`, or set `USE_PYTHON false` for a minimal start.
5. Edit `bastion-server/target/monolith-0.0.1-SNAPSHOT/WEB-INF/web.xml`: `RDF-MAP` → `C:/Bastion/bastion-engine/RDF_Map.prop`, `log4jConfiguration` → `file:///C:/Bastion/bastion-engine/log4j2.xml`, `file-upload`, `temp-file-upload`.
6. Deploy the exploded folder to Tomcat as context `/Monolith` (copy to `webapps/Monolith`, or add a context XML).
7. Serve the client with Path B (`ENDPOINT=http://localhost:8080`), or copy `packages/client/dist` to `webapps/SemossWeb/packages/client/dist`.
8. Start Tomcat (`catalina.bat run`) and watch for `STARTUP CHECK FAILED` in the log. System DBs are created as H2 files under `db/` on first boot.

IDE: import `bastion-engine` and `bastion-server` as Maven projects (non-standard layout: sources in `src`, tests in `test`, encoding cp1252), and run Tomcat from the IDE with the exploded WAR.

## 5. Debugging

| Need | How |
| --- | --- |
| Java debugger in Docker | Recommendation: add `JAVA_TOOL_OPTIONS: "-agentlib:jdwp=transport=dt_socket,server=y,suspend=n,address=*:5005"` and `ports: ["5005:5005"]` in a compose override; attach the IDE to `localhost:5005` |
| Java debugger in Tomcat | `catalina.bat jpda run` (port 8000) |
| Logs | `docker compose logs -f semoss`; `$TOMCAT_HOME/logs` in the container; `semossLog.log` |
| Health | `/Monolith/health/`, `/health/ready`, `/health/details` |
| Config check | `GET /Monolith/api/config` (look for `setupRequired`, `csrf`, `logins`) |
| Shell | `docker exec -it semoss bash` |
| Single tests | engine `mvn -Dtest=<Class> test`; server `mvn -Dtest=<Class> test`; client `pnpm --filter @semoss/client test` |

## 6. Common problems

| Symptom | Cause and fix |
| --- | --- |
| `set: -e\r: invalid option` | CRLF line endings — see §1.1 |
| `cd: ../../Semoss: No such file or directory` | Upstream folder names — create the junctions in §1.1 |
| MinIO bucket `semoss` missing | CRLF `init-bucket.sh`; fix line endings and `down -v` |
| Redirect to `/startUpFail/` | A required system DB failed to load (`STARTUP CHECK FAILED` in logs); often an enabled DB flag without its smss, or wrong DB credentials |
| Redirect to `/setAdmin/` or `setupRequired: true` | No users yet — create the first admin (A2 step 5) |
| 403 on POST requests | Missing CSRF token; the client fetches it when `config.csrf` is true. External scripts must call `/api/config/fetchCsrf` first |
| Office files fail to save above ~1.5 MB | Tomcat `maxPostSize`; set `SEMOSS_MAX_POST_SIZE` (works only when the container starts with `runCS.sh`) |
| Port already allocated | 9090/9091/5432/9000/9001 in use; stop the other stack or local Postgres |
| Client shows old UI after `docker cp` | Browser cache — hard reload; on bastion-dev Caddy sets `no-cache` on `index.html` |
| Server test failures on Windows | Expected (~11, path separators and symlinks); run on Linux/WSL to confirm |
| Type errors not caught by `pnpm build` | The Vite build does not type-check; run `pnpm lint:types` |
