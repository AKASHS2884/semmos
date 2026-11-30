# 10 — Configuration Reference

This document lists the configuration files, keys and environment variables that control Bastion, where each is read, and how configuration is supplied locally, in containers and on bastion-dev. Secret values are never shown; only names.

Sources: `bastion-engine/RDF_Map.prop`, `social.properties`, `quartz.properties`, `log4j2.xml`, `bastion-server/WebContent/WEB-INF/web.xml`, `bastion-client/packages/client/.env`, compose files, `_working/analysis-engine.md` §6, `analysis-server.md` §5.4, §10, `analysis-containers.md` §6, §8.

## 1. How configuration is layered

```mermaid
flowchart TB
  WX["web.xml context params<br/>RDF-MAP path, log4jConfiguration, upload dirs"] --> DB[DBLoader]
  RM["RDF_Map.prop<br/>(SEMOSS home)"] --> DI[DIHelper]
  DB --> DI
  ENV["Container env vars"] -->|"runCS.sh rewrites files at start (Unverified)"| RM
  ENV -->|"read directly by code when key missing in RDF_Map"| CODE[Engine code: ClusterUtil, Redis, storage, secrets]
  DI --> CODE
  SP["social.properties"] --> AUTH[Login providers]
  SMSS["db/*.smss, engine .smss"] --> ENG[Engines and system DBs]
  ENV -->|"CUSTOM_* via runCS.sh (Unverified)"| SMSS
  DOTENV["client .env / .env.local"] --> VITE["Vite build and dev proxy (MODULE, ENDPOINT)"]
```

- `web.xml` gives the path to `RDF_Map.prop` (`RDF-MAP` context param, `DBLoader.java:151`). In containers the image's `web.xml` points to `/opt/semosshome/RDF_Map.prop`.
- `RDF_Map.prop` is loaded into `DIHelper`. Code reads keys through `Utility.getDIHelperProperty`; for cluster, Redis, storage and secret keys it falls back to environment variables (`ClusterUtil.java:66-111`, `AbstractSecrets.java:44`).
- In containers, the start script `runCS.sh` (from the external `SEMOSS/semoss-artifacts` repo) is expected to turn environment variables such as `CUSTOM_*`, `ENABLE_NATIVE*`, `REDIRECT`, `SETSOCIAL` into `RDF_Map.prop`, `social.properties` and system `.smss` settings. No repo contains that script, so its exact mapping is `Unverified`. Plain `start.sh` ignores these variables — compose overrides the command with `runCS.sh`.

## 2. Configuration files

| File | Repo / container location | Purpose |
| --- | --- | --- |
| `RDF_Map.prop` | `bastion-engine/` (dev); `/opt/semosshome/` (container) | Core platform configuration (§3) |
| `social.properties` | same folder (`SOCIAL` key) | Login providers: native, ms, google, okta, keycloak, gitlab, github, adfs, saml, ldap, siteminder, cac, linotp, smtp ... |
| `db/*.smss` | SEMOSS home `db/` | System database connections (`ENGINE_TYPE`, `RDBMS_TYPE`, `CONNECTION_URL` with `@BaseFolder@` tokens) |
| Engine/project `.smss` | `database/`, `model/`, `vector/`, `storage/`, `function/`, `guardrail/`, `project/` | Per-engine settings, optional `PIPELINE pipeline.json` |
| `quartz.properties` | SEMOSS home | Quartz scheduler template (JobStoreTX, `QRTZ_` prefix, 10 threads, not clustered) |
| `log4j2.xml` | SEMOSS home / `log4jConfiguration` | Console, rolling `${catalina.base}/logs/semossLog.log` (250 MB, daily), JDBC appenders to ServerLogs and AuditLogs |
| `config.properties` | `bastion-engine/` | Placeholder values for tests and legacy frames |
| `ESAPI.properties` | `bastion-engine/src/esapi/` | ESAPI settings |
| `web.xml` | `bastion-server/WebContent/WEB-INF/` (template) | Filters, servlets, session timeout/cookie, context params (§5) |
| `server.xml`, `context.xml`, `setenv.sh` | Tomcat in the image (from semoss-artifacts) | Connector (port 8080), session id randomness, FIPS options; `${VAR}` resolves from env |
| `packages/client/.env` / `.env.local` | `bastion-client/` | `ENDPOINT`, `MODULE`, `VITE_THEME_TITLE`, `VITE_DOCUMENTATION_URL` |
| `docker-compose*.yml`, `init.sql` | `bastion-engine/docker-compose-examples/`, `bastion-server/local-docker-testing/` | Container env and system DB creation |
| `~/build/.env`, `Caddyfile`, `docker-compose.yml`, `Dockerfile` | bastion-dev host only | Dev deployment (not in git) |

## 3. Key `RDF_Map.prop` settings

Line numbers refer to `bastion-engine/RDF_Map.prop`.

| Key | Default | Purpose | Line |
| --- | --- | --- | --- |
| `BaseFolder` | `C:\workspace\Semoss` (change for your machine) | SEMOSS home; replaces `@BaseFolder@` in smss files | 4 |
| `INSIGHT_CACHE_DIR`, `CSV_INSIGHT_CACHE_FOLDER` | home/InsightCache | Insight cache | 5-6 |
| `SOCIAL`, `EMAIL_TEMPLATES` | home paths | Login config file, mail templates | 7-8 |
| `ADDITIONAL_REACTORS`, `ADDITIONAL_REACTOR_PACKAGES` | reactors.json, empty | Extra reactors | 9-10 |
| `ENGINE_WEB_WATCHER`, `PROJECT_WATCHER` (+ `_DIR`, `_EXT`, `_ETYPE`) | 6 watchers; ProjectWatcher | Folders watched for `.smss` files at boot | 15-55 |
| `SAMESITE_COOKIE`, `WHITE_LIST_DOMAINS`, `BLACK_LIST_DOMAINS` | none, empty | Cookie and URL rules | 67-71 |
| `USE_PYTHON`, `PYTHONHOME` | true, home/py/install_config/.venv | Python workers | 85-86 |
| `USE_R`, `R_CONNECTION_JRI`, `IS_USER_RSERVE`, `R_USER_CONNECTION_TYPE`, `RSERVE_CONNECTION_POOL_SIZE`, `R_KILL_ON_STARTUP` | false, false, false, pooled, 12, true | R integration | 94-109 |
| `NODE_HOME`, `NODE_ENV_DIR` | Windows paths | Node agent tool | 114-115 |
| `DISABLE_*_TERMINAL`, `TERMINAL_MODE` | empty, cmd | Terminals | 120-132 |
| `DEFAULT_FRAME_TYPE`, `DEFAULT_SCRIPTING_LANGUAGE`, `DEFAULT_INSIGHTS_RDBMS` | GRID, R, H2_DB | Defaults | 139-148 |
| `FRAME_SIZE_LIMIT`, `PIVOT_ROW_MAX`, `PIVOT_COL_MAX` | -1, 1000, 100 | Size limits | 152-157 |
| `FILE_TRANSFER_LIMIT` | 5000 | Upload limit | 168 |
| `NODE_SERVER_ENDPOINT` | empty | node-builder service for building apps | 183 |
| `SCHEDULER_ENDPOINT`, `SCHEDULER_KEYSTORE*` | `http://localhost:8080/Monolith` | Quartz callback URL | 189-192 |
| `MODEL_INFERENCE_LOGS_ENABLED`, `PROMPT_DB_ENABLED`, `AUDIT_LOGS_DATABASE_ENABLED`, `NOTIFICATION_DATABASE_ENABLED`, `COLLABORATION_DATABASE_ENABLED`, `USER_TRACKING_ENABLED`, `USER_TRACKING_METHOD` | true, true, true, true, false, false, GEOIP2 | System DB switches; enabled ones are required at startup | 203-209 |
| `COLLAB_CLASSIFIER_ENGINE_ID`, `COLLAB_LLM_ENGINE_ID` | empty | Collaboration models | 214-215 |
| `AGENT_DEFAULT_TOOLS_ENABLE_NODE`, `A2A_ENABLED` | false, false | Agents | 220-223 |
| `ROOM_MESSAGE_STORE_LOCK_TTL_MS` / `_WAIT_MS`, `AGENT_RUN_ACTIVE_TTL_MS`, `AGENT_RUN_WAIT_TIMEOUT_MS` | 300000, 5000, 300000, 3600000 | Room and agent run coordination | 229-234 |
| `REDIS_ENABLED`, `REDIS_HOST`, `REDIS_PORT`, `REDIS_TIMEOUT_MS`, `REDIS_SENTINEL_*`, `REDIS_CLUSTER_*` | false, localhost, 6379, 2000 | Shared Redis (room cache, agent queue, usage counters) | 240-263 |
| `SENSITIVE_KEYS`, `SECRET_STORE_ENABLED`, `SECRET_STORE_TYPE`, `SECRETS_*_PATH` | empty, false, empty, `semoss-*` | Secret store | 269-281 |
| `VAULT_ADDR`, `VAULT_TOKEN`, `AZURE_*`, `AWS_SECRETS_MANAGER_*` | empty | Secret store credentials | 284-304 |
| `SAML_PROP_LOC`, `SAML_FEDERATION_LOG_PATH` | paths | SAML | 310-311 |
| `PM_SEMOSS_EXECUTE_SQL_ENCRYPTION_PASSWORD` | committed value (change it) | postMessage SQL encryption | 314 |
| `VIRUS_SCANNING_*`, `CLAMAV_*` | false, ClamAV, 3310 | Upload scanning | 317-321 |
| `ADMIN_ONLY_*` (add, delete, access, public, discoverable per resource type) | false | Admin-only restrictions | 326-366 |

Keys read by code but not present in the file (defaults live at each call site; `Unverified` per key): `Xms`/`Xmx`, `ULIMIT_PROCESS`, `MVN_HOME`, `CUSTOM_REACTOR_EXECUTION`, `CHROOT_ENABLE`/`CHROOT_DIR`, `SANDBOX_MODE`, `SCHEDULER_FORCE_DISABLE`, `MONOLITH_ROUTE`, `LOAD_BALANCER_COOKIE_NAME`, `LOG_HASH_SALT`, `GIT_PROVIDER`, `CFG_CLAUDE_CLI_PATH`, `GITHUB_COPILOT_CLI_PATH`, `WEB_SEARCH_ENABLED`, `MAX_USER_LIMIT`, `EXTERNAL_DATABASE_MANAGEMENT_*`, `EXTERNAL_PERMISSION_MANAGEMENT_*`, `DEFAULT_TIME_ZONE`, `PORTAL_ORIGIN` (Bastion), `CHECK_MEM`, `USER_MEM_LIMIT`, `MEM_PROFILE_SETTINGS`, `A2A_DEFAULT_MODEL_ID`, `A2A_AGENT_CARD_BASE_URL`, `EMBED_URL_LOGO`, `SHARED_FILE_PATH`.

## 4. Environment variables

### 4.1 Read directly by engine or server code

| Variable | Purpose | Read at |
| --- | --- | --- |
| `SEMOSS_IS_CLUSTER`, `SEMOSS_STORAGE_PROVIDER`, `REMOTE_RSERVE`, `SEMOSS_LOAD_ENGINES_LOCALLY`, `SEMOSS_SCHEDULER_IS_CLUSTER`, `SCHEDULER_EXECUTOR` | Cluster mode and central storage (provider: AZURE default, AWS/S3, MINIO, GCS, LOCAL_FILE_SYSTEM) | `ClusterUtil.java:71-143`, `CentralCloudStorage.java:166-263` |
| `SEMOSS_IS_CLUSTER_REDIS`, `SEMOSS_IS_CLUSTER_ZK`, `ZK_SERVER`, `HOST_IP` | Cluster sync (Redis preferred if both); node identity | `ClusterSynchronizerFactory.java:54-89`, `AppCloudClientProperties.java:48-56`, `UserDBLoader.java:49-65` |
| `MINIO_*`, `AZ_*`, `GCS_*`/`GCP_*`, `*_CONTAINER_PREFIX` | Storage provider credentials and buckets | `AppCloudClientProperties` |
| `REDIS_*` | Redis connection (also in RDF_Map) | `RedisConnectionConfig.java:44-55,332-338` |
| `SMSS_INITIAL_ADMIN` | Auto-register the first admin id | `NoUserExistsFilter.java:67,95` |
| `MONOLITH_PREFIX`, `MONOLITH_ROUTE` | External URL prefix / route | `ShareSessionFilter.java:177-194`, `Utility.java:3009` |
| `SEMOSS_FIPS` | FIPS mode for SFTP | `SFTPStorageEngine.java:167` |
| `R_HOME`, `R_LIBS`, `REMOTE_RSERVE_IP`, `PYTHONHOME`, `PY_HOME`, `NODE_HOME`, `JAVA_HOME` | Worker launch | `RSingleton.java`, `PyUtils.java:319-324`, `ClientProcessWrapper.java` |
| `LIVEKIT_URL`, `LIVEKIT_KEY`, `LIVEKIT_SECRET` | Voice | `LiveKitController.java:137-145` |
| `UNOSERVER`, `UNOSERVER_TIMEOUT_SECONDS` | Document conversion service | `Unoserver.java:107,123` |
| `REMOTE_BROWSER_BLOCK_PRIVATE_NETWORKS` | Remote browser SSRF guard | `RemoteBrowserUrlSafetyValidator.java:112` |
| `HF_HOME`, `HF_HUB_CACHE`, `HUGGINGFACE_HUB_CACHE` | Model download cache | `ListDownloadedModelsReactor.java:110-114` |
| Secret-store keys | Fallback per key | `AbstractSecrets.java:44` |
| `SESSION_SECURE_RANDOM_PROVIDER`, `SESSION_SECURE_RANDOM_ALGORITHM` | Tomcat session id randomness (FIPS) | image `context.xml` / `setenv.sh` |

### 4.2 Consumed by the container start script (`runCS.sh`, Unverified)

No Java code reads these; compose files pass them and `runCS.sh` applies them:

| Group | Variables |
| --- | --- |
| Auth | `SETSOCIAL`, `ENABLE_NATIVE`, `ENABLE_NATIVE_REGISTRATION`, `ENABLE_NATIVE_ACCESS_KEY_ALLOWED`, `OPTIONAL_COOKIES`, `REDIRECT`, `FE_ROUTE` |
| Python / R | `NETTY_PYTHON`, `NATIVE_PY_SERVER`, `SMSS_PYTHONHOME`, `R_ON` |
| System DB toggles | `MODEL_INFERENCE_LOGS_ENABLED`, `USER_TRACKING_ENABLED`, `PROMPT_DB_ENABLED`, `AUDIT_LOGS_DATABASE_ENABLED` |
| System DB connections | `CUSTOM_{LM,MODEL_INFERENCE_LOGS,PROMPT,SCHEDULER,SECURITY,THEMES,USER_TRACKING,AUDITLOGS}_{RDBMS_TYPE,DRIVER,DATABASE,SCHEMA,USERNAME,PASSWORD,CONNECTION_URL}` |
| Chroot | `CHROOT_ENABLE`, `CHROOT_DIR`, `CHROOT_SYMLINK_PATHS`, `FAKECHROOT_EXCLUDE_PATH` |
| Tomcat | `SEMOSS_MAX_POST_SIZE` (via `setMaxPostSize.sh`, only with `runCS.sh`/`runConfiguration.sh`) |
| Services | `NODE_SERVER_ENDPOINT`, `AGENT_DEFAULT_TOOLS_ENABLE_NODE` |

### 4.3 Build and tooling

| Variable | Used by |
| --- | --- |
| `MAVEN_CENTRAL_PORTAL_REPO_USERNAME`, `MAVEN_CENTRAL_PORTAL_REPO_PASSWORD` | `settings.xml` (publishing only) |
| `ENDPOINT`, `MODULE` | client Vite dev proxy target and runtime prefix |
| `ENGINE` | `pnpm sync:enterprise-usage` (path to engine repo) |
| `CHROME_PATH` | client browser test suites |
| `BUILD_WAR`, `BIOME_ERROR_BASELINE` | client GitLab CI |
| `WORKSPACE`, `ENGINE`, `SERVER`, `CLIENT`, `*_REF`, `UPSTREAM_REF`, `BASE_IMAGE`, `HOST_SSH`, `KEY`, `URL`, `NODE_BIN` | `deploy-bastion-dev.sh` |
| `CLIENT`, `NODE_VERSION`, `LOGS` | `bastion-local.sh` |
| `SEMOSS_AWS_PROFILE`, `SEMOSS_GROUP`, `SEMOSS_PORT`, `BASTION_SSH_NAME` | `semoss-access.py`, `bastion-dev-ssh-access.sh` |
| `BASTION_URL` | desktop app server URL |
| `ACCESS_KEY`, `SECRET_KEY` | `@semoss/cli` |

## 5. `web.xml` context parameters (server)

| Param | Repo value | Meaning |
| --- | --- | --- |
| `RDF-MAP` | `C:/workspace/Semoss/RDF_Map.prop` | Path to the core properties file |
| `log4jConfiguration` | `file:///C:/workspace/Semoss/log4j2.xml` | Log configuration |
| `file-upload`, `temp-file-upload` | `C:\\workspace\\Semoss\\`, `C:\\Temp` | Upload folders |
| `admin-set-publisher`, `admin-set-exporter` | false | Admin controls publishers/exporters |
| `use-logout-page`, `custom-logout-url` | false, empty | Logout behaviour |
| Session config | 120 min, cookie `monolith`, `http-only=false`, `secure=false` | Developer template; containers use the image's `web.xml` |

For a local Tomcat run, edit these four paths to point at your SEMOSS home (for example `C:/Bastion/bastion-engine`).

## 6. Per-environment summary

| Setting | Local (from source) | Local Docker compose | bastion-dev |
| --- | --- | --- | --- |
| SEMOSS home | `bastion-engine` repo folder | `/opt/semosshome` in the image | `/opt/semosshome` in `semoss:validate`, with named volumes |
| System DBs | H2 under `db/` | Postgres 18 (`init.sql` creates 8 DBs) via `CUSTOM_*` | `postgres:18` container; notifications in H2 on the db volume |
| Login | `social.properties` | `ENABLE_NATIVE*`, `REDIRECT` env | host `.env` + baked config (`Unverified`) |
| Storage | local files | volumes, or MinIO with `SEMOSS_IS_CLUSTER=true` | named volumes on EBS |
| Cluster | off | Redis or ZooKeeper variants (2 nodes) | off |
| TLS / edge | none | none (ports 9090/9091) | Caddy + Let's Encrypt |
| Extra Bastion settings | — | — | `NOTIFICATION_DATABASE_ENABLED`, `PORTAL_ORIGIN` added via host Dockerfile |
