# Report: bastion-engine analysis (Java core and runtime)

**Saving the file.** I couldn't save `C:\Bastion\Refdoc\_working\analysis-engine.md`: the harness blocks Write for subagents. Per your instruction, the full analysis is below for the main session to save as-is. Nothing in any repo was changed.

## Summary (≤350 words)

**Key facts**
- **Coordinates.** Still the upstream `org.semoss:semoss:${ci.version}`, default `0.0.1-SNAPSHOT`, built for Java 21 (`pom.xml:6-8,33,256-298`). Runtime images use JDK 25 (`docker/Dockerfile.tomcat:13`).
- **Shading.** `maven-shade-plugin` attaches a `shaded-dependencies` JAR. It bundles only Parquet, Hadoop, Athena and four AWS SDK modules, and moves `io.netty` and `software.amazon` to `shaded.*` package names (`pom.xml:140-255`). It also generates `dependency-reduced-pom.xml`, which is git-ignored.
- **How the server uses it.** `bastion-server/pom.xml:655-660` depends on that classifier, so both repos must use the same `ci.version`.
- **Pixel.** The live grammar is `src/postfix2.grammar` (SableCC into `prerna.sablecc2`). `src/postfix.grammar` is an orphan: its package `prerna.sablecc` does not exist.
- **Reactors.** A ClassGraph scan of `prerna` (plus `ADDITIONAL_REACTOR_PACKAGES`) registers every `*Reactor` class automatically (`ReactorFactory.java:417-532`). Project reactors take priority (`Insight.java:803-836`).
- **Startup.** The server's `DBLoader` loads `RDF_Map.prop`, then the engine watchers. Engines are only catalogued at startup and load on first use. Every engine is wrapped in a permission and guardrail proxy.
- **Python and R.** Java talks to them over TCP worker processes (`ClientProcessWrapper`, `gaas_tcp_socket_server.py`, `prerna.tcp.SocketServer`). There is no Jep.
- **Bastion vs upstream.** Upstream SEMOSS is merged in regularly ("Merge SEMOSS dev/v6.0.0"). 92 branches have gone through GitLab merges: platform roles, enterprise usage, app studio, desktop models, guardrail hardening, S3 Vectors and more.

**What I produced**
- This report only. The text from "# Analysis: bastion-engine" onward is the intended content of `C:\Bastion\Refdoc\_working\analysis-engine.md`.

**Open questions and unverified items**
- Which artifacts resolve only from `maven.semoss.org`.
- Whether `semosshome.xml` leaving out the Notification and Collaboration DBs breaks startup when those DBs are enabled.
- How the server wires `A2A_ENABLED`.
- Whether the Java 21 compile target versus the JDK 25 runtime is intentional.

**Security notes (values not copied)**
- `PM_SEMOSS_EXECUTE_SQL_ENCRYPTION_PASSWORD` has a value committed in `RDF_Map.prop:314`.
- H2 credentials are committed in `db/*.smss` and `project/*.smss`.
- `rpa/rpa.password` is tracked in git (not read).
- `config.properties` holds placeholder test credentials.

---

# Analysis: bastion-engine (Java core and runtime)

Scope: the Java core and runtime of `C:\Bastion\bastion-engine`, branch `dev`, last commit 2026-11-14. Paths are relative to `bastion-engine/` unless another repo is named. Containers, DB schemas, the server, the client and CI/AWS are covered by other analyses and only pointed to here.

## 1. Purpose, Maven build and artifacts

### 1.1 Purpose
- A Java library holding the SEMOSS core runtime:
  - the Pixel language and reactors;
  - the engine abstraction and its implementations: database, model, vector, storage, function, guardrail, venv and MCP;
  - projects, insights, frames and query structs;
  - security and permission utilities, audit, and usage tracking;
  - AI features: agents, MCP, rooms, collaboration and guardrails;
  - Python (`py/`) and R (`R/`) worker code;
  - the template for the runtime "SEMOSS home" folder at the repo root.
- It has no web layer. Servlets, REST and the startup listener live in `bastion-server` (for example `bastion-server/src/prerna/web/conf/DBLoader.java`).
- `README.md:7` and `README.md:162` describe the same split.
- Upstream status: unchanged SEMOSS architecture, with Bastion changes listed in section 8.

### 1.2 Build
| Item | Value | Evidence |
| --- | --- | --- |
| Coordinates | `org.semoss:semoss:${ci.version}`, default `0.0.1-SNAPSHOT` | `pom.xml:6-8,33` |
| Java | source/target 21, `-proc:full`, explicit Log4j2 `PluginProcessor` | `pom.xml:256-298` |
| Layout | `sourceDirectory=src`, `testSourceDirectory=test`; resources are `src/**` without `*.java`; test resources in `test/resources` | `pom.xml:116-137` |
| Encoding | cp1252 | `pom.xml:34-35` |
| Size | about 3,534 main Java files, 748 in `test`, 69 in `test_legacy`; about 236 `<dependency>` entries | file counts |

Plugins:

| Plugin | Version | Role | Evidence |
| --- | --- | --- | --- |
| `maven-shade-plugin` | 3.6.0 | See 1.3 | `pom.xml:140-255` |
| `maven-enforcer-plugin` | 3.6.1 | Rules `banDuplicatePomDependencyVersions` and `dependencyConvergence` | `pom.xml:299-314` |
| `license-maven-plugin` (mycila) | 4.3 | Rewrites license headers (DHA 2015) at `process-sources` and checks them | `pom.xml:315-351` |
| `maven-antrun-plugin` | 3.1.0 | Writes `pom.properties` with `ci.version` and a UTC `build.date`; copies `Log4j2Plugins.dat` back into `src/main/resources` | `pom.xml:357-399` |
| `git-build-hook-maven-plugin` | 3.5.0 | Sets local `core.hooksPath=hooks/`; `hooks/commit-msg` enforces conventional commits | `pom.xml:470-487`, `hooks/README.md` |
| `maven-surefire-plugin`, `jacoco-maven-plugin` | managed | Unit tests and coverage | `pom.xml:432-469` |

Profiles:

| Profile | Activation | Adds |
| --- | --- | --- |
| `dev` | default | test-jar, surefire, jacoco, git hooks |
| `deploy` | `-P deploy` | `semosshome.xml` tar.gz assembly, GPG signing, sources and javadoc JARs, `central-publishing-maven-plugin` 0.8.0 (`publishingServerId=central`) — `pom.xml:492-632` |
| `fullenv` | `-Dfullenv` | JUnit 4 and vintage, adds `test_legacy`, runs the `prerna/testing` API suites — `pom.xml:633-689` |

Side effects of a build: it changes local git config, license headers and `Log4j2Plugins.dat`.

### 1.3 Shading and the dependency-reduced POM
- **Execution.** `dependency-fix`, `shadedArtifactAttached=true`, classifier `shaded-dependencies`.
- **Included artifacts:** `org.apache.parquet:*`, `org.apache.hadoop:*`, `com.amazon.athena:athena-jdbc-uber`, and the AWS SDK modules `textract`, `transcribe`, `bedrock`, `secretsmanager`.
- **Why the AWS modules are included.** The `software.amazon` relocation rewrites SEMOSS's own calls, so every AWS service SEMOSS calls must be shaded too (comment at `pom.xml:156-160`).
- **Relocations:** `io.netty` and `software.amazon` become `shaded.io.netty` and `shaded.software.amazon`.
- **Stripped:** signature files and bundled Jackson.
- **Manifest:** `Build-Date` and `CI-Version`.
- **`dependency-reduced-pom.xml`** (repo root, about 112 KB) is generated by `createDependencyReducedPom=true`. It is git-ignored (`.gitignore`). It is the POM installed with the shaded artifact, minus the dependencies already shaded in.

### 1.4 Artifacts and consumption
- `target/` holds `semoss-0.0.1-SNAPSHOT.jar`, `-shaded-dependencies.jar` and `-tests.jar`. `-P deploy` also produces the sources and javadoc JARs and the semosshome archive.
- `bastion-server/pom.xml:655-660` consumes the `shaded-dependencies` classifier. The server's default is also `0.0.1-SNAPSHOT` (`bastion-server/pom.xml:34`).
- CI sets the version with `mvn versions:set-property -Dproperty=ci.version` and then runs `clean install` or `deploy -P deploy` (`.github/workflows/dev_workflow.yml:109-110,168-172,225-226`). See the CI analysis.

### 1.5 Repositories and settings.xml
- `pom.xml:690-712` declares `repo1` (Maven Central) and `3rdPartyJARs` (`https://maven.semoss.org/repository/3rdPartyJARs`), so the build still depends on upstream SEMOSS's Nexus.
- Non-Central artifacts include `org.semoss:semoss-jdbc:0.0.1` (`pom.xml:887`) and `janusgraph-core 1.2.0-20260818-222253.cbd6fc2` (`pom.xml:2470`).
- `settings.xml` has one server, `central`. Its credentials come from env vars `MAVEN_CENTRAL_PORTAL_REPO_USERNAME` and `MAVEN_CENTRAL_PORTAL_REPO_PASSWORD`. It has no mirrors.
- The OSSRH `distributionManagement` block is commented out (`pom.xml:92-94`).
- > Unverified: which artifacts resolve only from `maven.semoss.org`. Confirm with `mvn -X dependency:resolve`.

## 2. Technology stack

| Area | Library and version | Evidence |
| --- | --- | --- |
| Language | Java 21 target; Docker runtime JDK 25.0.5 | `pom.xml:262`, `docker/Dockerfile.tomcat:13` |
| Logging | Log4j2 2.26.1 (async, Disruptor 3.4.4), `log4j-slf4j2-impl` | `pom.xml` properties, `:1556-1598` |
| JSON | Jackson 2.22.4, Jackson 3 (`tools.jackson`) 3.1.8, Gson 2.14.0, `org.json` | properties, `:3115` |
| Servlet and REST APIs | jakarta.servlet 6.1.0, jakarta.ws.rs 4.0.0, swagger-annotations 2.2.30 | `:893,2238,2084` |
| Embedded DB and pool | H2 2.4.240, SQLite 3.43.2.1, HikariCP 7.0.2 | `:1403,2152,1222` |
| JDBC drivers | Postgres 42.7.14, MSSQL 11.2.4, MariaDB 2.7.14, Redshift, Trino 476, Snowflake 4.3.4, ClickHouse 0.9.8, Databricks 2.8.4, Athena 3.6.0, Neo4j, Elastic and OpenSearch SQL | `:1979-3109` |
| RDF and graph | RDF4J 5.3.2, Sesame 2.7.12, Jena 6.2.0, TinkerPop 3.7.7, JanusGraph | properties |
| Office and documents | POI 5.5.1, docx4j 11.5.14, PDFBox 3.0.8, Tika 3.3.3, flying-saucer-pdf 10.0.0, commonmark 0.28.0 | properties |
| Scheduling | Quartz 2.5.2 | `:1941` |
| Cluster | ZooKeeper 3.9.6, Curator 5.9.0, Jedis 7.5.3 (Redis) | `:2794,2810,1299` |
| Cloud | AWS SDK BOM 2.33.7, Google `libraries-bom` 26.50.0, Azure identity, Key Vault, Blob, Form Recognizer, MSAL4J 1.22.0; Vault driver 6.2.2 | `:741,733,2256-2360,2890` |
| AI and MCP | MCP Java SDK `io.modelcontextprotocol.sdk:mcp` 2.0.1, LiveKit server 0.10.1, Weaviate client 6.3.0, pgvector 0.1.6 | `:3367,3449,3008,1985` |
| Browser and automation | Playwright 1.58.0, Selenium 4.35.0 | `:3349,2216` |
| Security | ESAPI 2.6.2.0, OWASP encoder, OWASP HTML sanitizer, BouncyCastle FIPS (bc-fips 2.1.3, bcpkix 2.1.13, bcutil 2.1.8) and non-FIPS 1.86, ClamAV client, jbcrypt | properties, `:2737-2930` |
| Classpath and git | ClassGraph 4.8.184, ASM 9.9.1, JGit 7.4.0, github-api 1.330, maven-core and invoker (for compiling project reactors) | `:2464,3418,2013,2622` |
| R | JRI 0.9-7, REngine and Rserve | `:1808-1820` |
| Tests | JUnit 6.0.0 (Jupiter and Platform Suite), Mockito 5.18.0, Testcontainers 1.21.4, jimfs 1.3.1 | `:3547-3614` |

**Python** (`py/install_config/pyproject.toml`):
- Project `semoss` 6.0.0, `requires-python >=3.14`, managed with uv. Torch comes from separate CPU and cu126 indexes.
- Key packages: `anthropic[bedrock,vertex]==2.4.0`, `openai[bedrock]==3.35.1`, `google-genai==2.34.0`, `claude-agent-sdk==0.2.178`, `github-copilot-sdk==0.3.0`, langchain and langgraph, `faiss-cpu`, `sentence-transformers`, `transformers`, `detoxify`, `gliner`, `docling`, `pandas==3.0.6`, `livekit`.
- uv overrides pin some packages for CVE fixes.
- Docker builds Python 3.14 (`docker/Dockerfile.python:58-66`).

**R:** `R/` holds analytics routines (FuzzyJoin, XRay, DQ and others). It runs through Rserve or JRI (`src/prerna/engine/impl/r/*`).

**Node:** `js/gaas_node_worker.js` and `js/node_env`. Configured by `NODE_HOME` and `NODE_ENV_DIR` (`RDF_Map.prop:114-115`) and used by `src/prerna/ds/node/NodeUtils.java`.

**How Java talks to Python, R and Java workers.** All over TCP sockets; there is no Jep (grep found no `import jep`).
- **The wrapper.** `ClientProcessWrapper.createProcessAndClient` (`src/prerna/om/ClientProcessWrapper.java:162,196`) chooses a port, launches a process and connects a `SocketClient` (`src/prerna/tcp/client/SocketClient.java`) that exchanges `PayloadStruct` messages.
- **Python process.** `py/gaas_tcp_socket_server.py` (`ClientProcessWrapper.java:932`).
- **Java worker process.** `java ... prerna.tcp.SocketServer <dir> <RDF_Map> <port>` (`ClientProcessWrapper.java:700-733`). It honours `Xms`, `Xmx` and `ULIMIT_PROCESS`, and runs R and socket reactors (commit `61175cb6f`).
- **Per-user processes.** `User.java:592,612` starts the Python process and `User.java:767,787` the Java worker.
- **Per-engine processes.** Python-backed engines start their own process: `AbstractPythonModelEngine.java:193`, `AbstractVectorDatabaseEngine.java:831`, `LocalPythonFunctionEngine.java:176`, `AbstractPythonGuardrailReactorFunctionEngine.java:165`, `ClaudeCodeManager.java:280`, `GitHubCopilotPyManager.java:283`.
- **Python calling back into Java.** Python calls Java reactors and engines back through `py/gaas_server_proxy.py` (doc: `docs/platform_services/java_python_communication.md`).

## 3. Source tree map

| Package (`src/prerna/`) | Files | Purpose |
| --- | --- | --- |
| `reactor` | 1,647 | Every Pixel reactor, grouped by domain: `frame` 232, `agent` 163, `collaboration` 142, `database` 103, `qs` 85, `insights` 85, `project` 78, `security` 58, `playwright` 58, `export` 58, `panel` 56, `automation` 50, `task`, `model` 40, `engine`, `vector`, `storage`, `scheduler`, `room`, `venv`, `guardrail`, `interceptor`. `ReactorFactory`, `AbstractReactor`, `ReactorDefinition` sit at the root |
| `engine` | 370 | `api` holds the interfaces (`IEngine`, `IDatabaseEngine`, `IModelEngine`, `IVectorDatabaseEngine`, `IStorageEngine`, `IFunctionEngine`, `IVenvEngine`, `IMCP`, `EngineAccess`). `impl` holds rdbms, rdf, tinker, neo4j, json, web, model, vector, storage, function, guardrail, venv, pipeline (proxies), r, and MCP (`InternalMCP`, `RemoteMCP`, `SkillMCP`, `MCPFactory`) |
| `sablecc2` | 307 | Pixel lexer, parser and nodes (generated), `PixelRunner`, `LazyTranslation` and `GreedyTranslation`, `comm` (`PixelJobManager` and `PixelJobRunner`), `om` (`NounMetadata`, `PixelDataType`) |
| `io` | 273 | Connectors: secrets (Vault, Azure Key Vault, AWS Secrets Manager), MS Graph and Outlook, Couch, and more |
| `util` | 237 | `DIHelper` (package-private), `Utility`, `InternalUtility`, `Constants`, `Settings`, watchers, class loaders (`SemossClassLoader`, `SandboxedClassLoader`), `sql/RdbmsTypeEnum` |
| `auth` | 135 | `User`, `AccessToken`, `AuthProvider`, `PlatformRole` and `PlatformCapability`, `access` (permission batches, model usage limits), `utils` (`Security*Utils`, `PermissionBatchUtils`) |
| `query` | 114 | QueryStruct model, SQL, SPARQL and Gremlin interpreters, parsers |
| `collaboration` | 111 | "Brain" collaboration: mail and Graph import, classifier, memory, work items, digital twin |
| `ds` | 48 | Frames: H2/SQLite grid (`rdbms`), `PandasFrame` (`py`), `RDataTable` (`r`), `NativeFrame`, `TinkerFrame`, Node utilities |
| `usertracking`, `logging` | 39, 28 | Audit chain, Log4j appenders `AuditLogsJDBCAppender` and `ServerLogsJDBCAppender`, the `MaskMsg` and `HashMdc` converters, audit reports |
| `cluster` | 27 | `ClusterUtil`, `CentralCloudStorage`, Redis and ZooKeeper synchronizers, NGINX listeners |
| `om` | 28 | `Insight`, `InsightStore`, `ThreadStore`, `ClientProcessWrapper`, `Pixel` and `PixelList` |
| `project` | 15 | `IProject` and `Project`, custom-reactor compilation (`ProjectReactorHelper`), notebooks, portals |
| `rdf`, `poi`, `forms`, `date`, `theme`, `notifications`, `prompt`, `masterdatabase`, `wikidata` | small | Domain helpers |
| `rpa` | 4 | `quartz/QuartzUtil`, `SchedulerUtil`, job `RunPixelJobFromDB`, `config/JobConfigKeys` |
| `tcp` | 14 | `SocketServer` (Java worker), client, `PayloadStruct` |
| `remoteviewer`, `livekit`, `playground`, `openapi`, `redis`, `zookeeper`, `security` | small | Remote browser sessions, LiveKit voice, playground preferences, OpenAPI contracts, Redis connection factory, ZooKeeper engine, HTTP helpers, `SecretRedactor`, `UrlAccessRules` |

Other source items:
- `src/postfix2.grammar` (Pixel grammar), `src/postfix.grammar` (legacy, orphan), `src/builder.bat` (legacy Windows configurator calling `prerna.configure.Me`).
- `src/esapi/` (ESAPI properties), `src/license/` (header template), `src/main/resources` (Log4j plugin cache).

### 3.1 Runtime home folder (repo root)
| Path | Purpose |
| --- | --- |
| `RDF_Map.prop` | Core configuration read into `DIHelper` (section 6). Tracked, but listed in `.gitignore`; `dev-scripts/set-assume-unchanged.ps1:15-16` hides local edits |
| `social.properties` | Login provider settings: native, ms, google, okta, keycloak, gitlab, github, adfs, saml, ldap, siteminder, cac, linotp, smtp and more. Pointed to by `SOCIAL` (`RDF_Map.prop:7`). Detail is in the security analysis |
| `config.properties` | Placeholder connection values for tests and legacy frames (for example `PostgresFrame`) |
| `quartz.properties` | Quartz template: `JobStoreTX`, `QRTZ_` prefix, HikariCP datasource `myDS`, 10 threads, `isClustered=false`. `SchedulerFactorySingleton.java:50` fills the URL, driver and user from the `scheduler` DB |
| `log4j2.xml` | Console, rolling file `${catalina.base}/logs/semossLog.log` (250 MB per file, daily), the `ServerLogsJDBCAppender` and `AuditLogsJDBCAppender` DB appenders, and an `EngineLogger` async logger. Messages are masked through `%maskMsg` |
| `semosshome.xml` | Assembly for the `-P deploy` semosshome tar.gz. Covers config, the system DBs, storage, model, function, vector, guardrail, project, user, room, export, py (no venv or tests), js, images, InsightCache, R, rpa, GeoIp2Artifacts, emailTemplates, meta |
| `db/` | System engines as `.smss` files plus H2 folders: `LocalMasterDatabase`, `security`, `scheduler`, `themes`, `AuditLogs`, `UserTrackingDatabase`, `ModelInferenceLogsDatabase`, `PromptDatabase`, `Notification`, `Collaboration`, `form_builder_engine`. Most are `H2EmbeddedServerEngine` at `jdbc:h2:nio:@BaseFolder@/db/@ENGINE@/...` |
| `project/` | 42 `platform__*` system projects (SKILL and other types). Examples: agent-run, app-builder, mcp, pptx, docx, xlsx, security, web-search, workflow-automation, enterprise-usage, room, permissions, react-template. Each has an `.smss` with an H2 insights DB and an optional `PIPELINE` |
| `storage/`, `model/`, `vector/`, `function/`, `guardrail/` | Empty folders watched for engine `.smss` files (`RDF_Map.prop:23-46`) |
| `user/`, `room/` | Per-user asset projects and room file spaces, created at runtime |
| `InsightCache/CSV_Insights` | Insight cache (`INSIGHT_CACHE_DIR`, `CSV_INSIGHT_CACHE_FOLDER`) |
| `emailTemplates/` | HTML mail templates: access approval, password reset, account lock, smss update |
| `images/`, `pictures/` | Stock engine and project images, embed logo, legacy UI icons |
| `meta/` | `builtin-tools.json` and `.md` (agent built-in tools), `model.json` (static model catalog) |
| `GeoIp2Artifacts/` | GeoLite2-City database for `USER_TRACKING_METHOD GEOIP2` |
| `export/` | Export templates and output folders |
| `rpa/` | `rpa.properties` (a unit-test marker) and `rpa.password` (tracked; not read) |
| `config/` | `CACauth`, `Chromedriver`, `docx4j` |
| `help/` | Legacy help text |
| `js/` | Node worker and environment |
| `py/`, `R/` | Worker code |
| `hooks/` | Git hooks |
| `dev-scripts/` | `set-assume-unchanged.ps1` |
| `script_dev/` | `unpack_war.sh`, `unpack_lib.sh` |
| `utility_scripts/` | `generate_stock_engine_images.py` |
| `ExploreInstanceDefaultWidget.json`, `reactorToWidget.csv`, `pmd.pmd`, `testBuild.xml` | Legacy and helper files |
| `docker/`, `docker-compose-examples/`, `.github/workflows/` | Covered by the containers and CI analyses |

## 4. Core concepts as implemented

### 4.1 Pixel language
- **Grammar.** `src/postfix2.grammar` (314 lines, `Package prerna.sablecc2`) generates `sablecc2/lexer` (`lexer.dat`), `parser`, `node` and `analysis`.
- **Legacy grammar.** `src/postfix.grammar` (`Package prerna.sablecc`) has no matching package and is legacy.
- **SableCC generator.** `.gitignore` ignores `/src/org/sablecc/**`. > Unverified: how the parser is regenerated; no SableCC plugin is in the pom.
- **Parse.** `PixelRunner.runPixel` (`src/prerna/sablecc2/PixelRunner.java:142-215`) runs `PixelPreProcessor.preProcessPixel`, then `new Parser(new Lexer(InterruptiblePushbackReader))`, then `tree.apply(new GreedyTranslation(this, insight))`. Cancellation goes through `cancelRequested`. Results are redacted through `SecretRedactor` (`PixelRunner.java:332-346`).
- **Execute.** `GreedyTranslation.deInitReactor` (`GreedyTranslation.java:342-420`):
  - A child of an `Assimilator` becomes a lambda.
  - A reactor that can merge into a parent query-struct reactor is merged lazily.
  - Otherwise it calls `curReactor.execute()` (`:364`).
  - Output goes to the parent's current row, or to the `PixelPlanner`.
  - Frames over the size limit throw `FRAME_SIZE_LIMIT_EXCEEDED` (`:390-401`).
- **Reactor lookup.** `LazyTranslation.getReactor` calls `ReactorFactory.getReactor(insight, id, curReactor, currentFrame)` (`LazyTranslation.java:1340-1344`).

### 4.2 Reactors
- **Interface.** `IReactor` (`src/prerna/reactor/IReactor.java:43`) defines `execute()` (returns `NounMetadata`), `In`, `Out`, `mergeUp`, `updatePlan` and `getStoreMap`.
- **Base class.** `AbstractReactor` (2,738 lines) supplies `keysToGet` and `keyRequired`, `organizeKeys` and `getReactorDefinition()`. `startDefinition()` is at `AbstractReactor.java:657-686`.
- **Registration** (`ReactorFactory.java:417-532`):
  - The static initializer runs `createReactorHash` (legacy aliases) and `loadAdditionalReactor(ADDITIONAL_REACTORS json)`.
  - It then runs a ClassGraph scan of `prerna` plus `ADDITIONAL_REACTOR_PACKAGES` for non-abstract `IReactor` classes.
  - Each class is named by `ReactorNames.pixelName` (simple name without "Reactor").
  - Classes in `*.frame.<type>` packages go to the `h2FrameHash`, `rFrameHash`, `pandasFrameHash` and `tinkerFrameHash` maps.
  - The Javadoc at `:539-569` says: do not add entries by hand; 17 aliases remain.
  - `ReactorFactory.load()` warms the factory at the end of server startup (`bastion-server/.../DBLoader.java:356`).
- **Lookup order** (`ReactorFactory.java:1200-1300`):
  1. Insight or project reactor: `Insight.getReactor` checks the context project, then the insight's project (`Insight.java:803-836`).
  2. Expression hash.
  3. The frame-specific hash for the current frame type.
  4. The general hash.
- **Adding a reactor.**
  - Write `<PixelName>Reactor extends AbstractReactor` anywhere under `prerna`.
  - Set `keysToGet` and override `execute()`.
  - Override `getReactorDefinition()` to give the description, keys and output. These feed MCP tools, help text and the OpenAPI export. Admin-only reactors start their description with "Admin Only: " (`AGENTS.md`).
- **Project custom reactors.** `Project.getReactor` (`src/prerna/project/impl/Project.java:893-1000`) compiles and loads `assets/java` from the project and checks freshness against `SecurityProjectUtils.getReactorCompilationTimestamp`.
  - Maven builds use `MVN_HOME` (`ProjectReactorHelper.java:360-386`).
  - Code loads through `SemossClassLoader`, `SemossProjectJarClassLoader` and `SemossJarClassLoader`.
  - The sandbox blocks protected packages (`:262-264`) and rewrites bytecode (`docs/platform_services/project_reactor_sandbox.md`).
  - `CUSTOM_REACTOR_EXECUTION` can run them on the socket worker (`Project.java:993`).

### 4.3 Engines
- **Catalog types:** `IEngine.CATALOG_TYPE` = DATABASE, STORAGE, MODEL, VECTOR, FUNCTION, GUARDRAIL, VENV, PROJECT (`src/prerna/engine/api/IEngine.java:51-57`).
- **Implementations by type:**

| Type | Implementations (enum) |
| --- | --- |
| Database | `RDBMSNativeEngine`, `H2EmbeddedServerEngine`, `MultiRDBMSNativeEngine` (30 `RdbmsTypeEnum` values: Athena, BigQuery, ClickHouse, Databricks, DB2, H2, Hive, MariaDB, MySQL, OpenSearch, Oracle, Postgres, Redshift, SAP HANA, Snowflake, Spark, SQLite, SQL Server, Synapse, Teradata, Trino and others — `src/prerna/util/sql/RdbmsTypeEnum.java`); RDF (`RDFFileSesameEngine`, Jena TDB, RDF4J); `TinkerEngine` and `JanusEngine`; `Neo4jEngine`; `DataStaxGraphEngine`; `JsonAPIEngine`; `WebScrapeEngine`; `RNativeEngine` |
| Model (`ModelTypeEnum`) | ANTHROPIC, AZURE_OPEN_AI, BEDROCK, OPEN_AI, VERTEX, TYPESAFE, EMBEDDED, TEXT_GENERATION (all `AbstractPythonModelEngine`); TEXT_EMBEDDINGS, `OpenAiChatCompletionRestEngine`, `VertexAIChatCompletionRestEngine`, `TextGenerationInferenceRestEngine` (`AbstractRESTModelEngine`); MODEL_ROUTER (`ModelRouterEngine`); REMOTE (`RemoteModelEngine`); `DesktopTurnModelEngine` |
| Vector | AWS_S3 (S3 Vectors), AZURE_AI_SEARCH, CHROMA, ELASTIC_SEARCH, FAISS, MILVUS, OPEN_SEARCH, PGVECTOR, PINECONE, PROXY, WEAVIATE |
| Storage | S3 and native S3, MinIO, Ceph, Azure Blob (plus native), GCS (plus native), local FS, SFTP, SMB/JCIFS, SharePoint, Teams, RClone variants |
| Function | LOCAL_PYTHON, REST, STREAM_REST, BING_SEARCH, BRAVE_SEARCH, SERVICE_NOW, SMTP, POP3, IMAP, Exchange, OPENAI_TRANSCRIBE, AWS_TEXTRACT, AWS_TRANSCRIBE, GOOGLE_OCR, the custom-embeddings variants, IMAGE_DESCRIPTION |
| Guardrail | Embedded aggressive-self-harm, Detoxify, GLiNER (PII), Jev policy, on-topic, prompt-injection, policy-compliance, SQL query; LOCAL_PYTHON |
| Venv | `PythonVenvEngine` (watcher commented out, `RDF_Map.prop:48-51`) |

- **`.smss` files** are Java properties, for example `db/security.smss`:
  - `ENGINE` (id) and `ENGINE_ALIAS`;
  - `ENGINE_TYPE` (implementation class);
  - `RDBMS_TYPE`, `DRIVER`, `CONNECTION_URL` with `@BaseFolder@` and `@ENGINE@` tokens;
  - pooling keys;
  - an optional `PIPELINE pipeline.json` (guardrail pipeline).
- **Project `.smss` files** use `PROJECT`, `PROJECT_TYPE prerna.project.impl.Project`, `PROJECT_ENUM_TYPE` (BLOCKS, CODE, WORKSPACE, SKILL, INSIGHTS, NOTEBOOK, AUTOMATION — `IProject.java:77-78`) and `RDBMS_INSIGHTS`.
- **Loading** (sequence in 4.6):
  - Watchers only catalog engines at startup.
  - The first `Utility.getEngine`, `getDatabase` or `getModel` call goes through `InternalUtility.baseGetEngine`. It takes a per-engine `ReentrantLock` (`EngineSyncUtility`), pulls the engine from cloud storage when `IS_CLUSTER` is set, and calls `loadEngine` (`InternalUtility.java:459-560,585-660`).
  - `loadEngine` refuses system engines (`:461-465`), instantiates `ENGINE_TYPE` and calls `open(smss)`. It stores the engine in `DIHelper` engine properties, syncs databases into LocalMaster and registers the engine in security (`SecurityEngineUtils.addEngine`).
  - System engines load through `SystemEngineRegistry.loadSystemEngine` from `SMSSWebWatcher.init` (`SMSSWebWatcher.java:143-285`).
- **Permission and guardrail proxy.** `Utility.getModel` wraps the engine with `EngineProxyFactory.createGuardedModelEngine` (`Utility.java:1154-1159`; `EngineProxyFactory.java:59-110`). There are equivalent proxies for database, storage, function, vector, project and venv (`:143-275`). `PipelineInvocationHandler.invoke` (`PipelineInvocationHandler.java:293-305`):
  1. `EngineAccessGuard.check`: every interface method carries `@EngineAccess` (`src/prerna/engine/api/EngineAccess.java`), checked against the signed-in user or the app that is calling.
  2. `checkAppResource`.
  3. `invokeWithPipeline`: the guardrail input and output reactors from `pipeline.json`, plus engine audit logging. Methods marked `@IgnoreEngineLogging` skip it.
  4. Provider errors are sanitized.
  - Bastion and upstream added this in commits `432e50ceb` ("check every engine and project call against the caller's permission") and `638aa717f`.

### 4.4 Projects, insights and frames
- **`Insight`** (`src/prerna/om/Insight.java`) is the execution context. It holds the user, the variable and noun store, frames, the recipe (`PixelList`) and the project context.
  - `runPixel` loops over expressions with one `PixelRunner` and stops on a halting `SemossPixelException` (`:279-372`).
  - `runPixelWithContext` pins the project id in `ThreadStore` so parallel MCP calls each keep their own context (`:325-333`).
- **`InsightStore`** is a singleton `ConcurrentHashMap` of insights plus a session-to-insight index (`InsightStore.java:35-171`).
- **Frames:** `DEFAULT_FRAME_TYPE GRID` (H2 or SQLite), R, NATIVE, GRAPH, PY (`RDF_Map.prop:139-148`). Classes are in `src/prerna/ds/*`.

### 4.5 Threading and session model
- **Per-thread context.** `ThreadStore` is a `ThreadLocal` map holding insightId, sessionId, routeId, jobId, user, scheduler mode, local host, port and protocol, and the context-project override (`src/prerna/om/ThreadStore.java:37-147`).
- **Job runner.** `PixelJobRunner.run` sets `ThreadStore` and calls `insight.runPixel` (`PixelJobRunner.java:83-105`).
- **Job manager.** `PixelJobManager` (singleton) tracks jobs, stdout, stream output and partial output, and handles cancel (`interruptThread`, `:284-300`).
- **Synchronous runs.** The server's sync `/runPixel` creates or looks up the insight in `InsightStore`, links it to the session, then calls `manager.makeJob(...)` and `jobRunner.run()` on the request thread (`bastion-server/src/prerna/semoss/web/services/local/NameServer.java:162-198,826-836`).
- **Other threads.** Engine loads are serialized per engine id. Watchers run as daemon threads (`DBLoader.java:391`). Per-user Python and Java worker processes live on `User`.

### 4.6 Startup sequence
Driven by `bastion-server/src/prerna/web/conf/DBLoader.java:131-362`:
1. Load `RDF_Map.prop` (`InternalUtility.loadCoreProp`, `:200`; `DIHelper.loadCoreProp`, `DIHelper.java:517-528`).
2. Kill stray Rserve processes when `R_KILL_ON_STARTUP` is set.
3. Set local properties.
4. `loadSmss(ENGINE_WEB_WATCHER)`: for each watcher name, read `<name>`, `_DIR`, `_EXT` and `_ETYPE`, call `init()`, and start a daemon thread (`:364-402`). `SMSSWebWatcher.init` loads LocalMaster, security, AuditLogs, UserTracking, themes, scheduler, ModelInferenceLogs, Prompt, Notification and Collaboration first.
5. Required-engine checks (`:225-310`): localmaster, security, scheduler (unless `SCHEDULER_FORCE_DISABLE`), and userTracking, audit, inference and notification when enabled. If any fails, startup returns early and readiness stays false.
6. `loadSmss(PROJECT_WATCHER)`.
7. Run Quartz `executeAllTriggerOnLoads`.
8. Start the `ExpiredAccessRemoval` schedule.
9. Pull engine images in threads.
10. Warm the chroot template if enabled.
11. Install the Node environment if enabled.
12. `ReactorFactory.load()`, then `startupComplete=true`.

### 4.7 Draft Mermaid diagrams

```mermaid
flowchart LR
  Server[bastion-server WAR<br/>NameServer /runPixel, DBLoader] --> JM[PixelJobManager / PixelJobRunner]
  JM --> Ins[Insight + InsightStore + ThreadStore]
  Ins --> PR[PixelRunner<br/>SableCC lexer/parser]
  PR --> GT[GreedyTranslation]
  GT --> RF[ReactorFactory<br/>ClassGraph scan + project reactors]
  RF --> R[Reactors]
  R --> U[Utility.getEngine/getModel...]
  U --> PX[EngineProxyFactory<br/>EngineAccessGuard + guardrail pipeline + audit]
  PX --> E[Engines: DB / Model / Vector / Storage / Function / Guardrail]
  E --> PyW[Python TCP workers<br/>gaas_tcp_socket_server.py]
  R --> JW[Java worker prerna.tcp.SocketServer / Rserve]
  E --> Sys[(System H2 DBs: security, LocalMaster, scheduler, audit, inference logs...)]
  U --> CL[ClusterUtil / CentralCloudStorage<br/>Redis or ZK sync]
```

How to read it:
- The server hands Pixel to the job manager, which runs it in an insight.
- The runner parses the Pixel. The translation finds each reactor through the factory and executes it.
- Reactors reach engines only through the getters in `Utility`. Those getters return permission- and guardrail-checked proxies.
- Python-backed engines and per-user code run in TCP worker processes.
- In cluster mode, engines and projects are pulled from central storage.

```mermaid
sequenceDiagram
  participant C as Client
  participant NS as NameServer (/api/engine/runPixel)
  participant JR as PixelJobRunner
  participant I as Insight
  participant P as PixelRunner
  participant T as GreedyTranslation
  participant F as ReactorFactory
  participant Re as Reactor
  participant X as Engine proxy
  C->>NS: POST expression, insightId
  NS->>NS: session User, InsightStore get/put
  NS->>JR: makeJob(insightId, insight, session, route).run()
  JR->>JR: ThreadStore set insight/session/user/job
  JR->>I: runPixel(runner, pixels)
  I->>P: runPixel(expr)
  P->>P: preProcess, Lexer/Parser -> AST
  P->>T: tree.apply(translation)
  T->>F: getReactor(insight, id, parent, frame)
  F-->>T: project reactor or frame/general reactor
  T->>Re: execute()
  Re->>X: Utility.getModel/getDatabase(...).method()
  X->>X: EngineAccessGuard.check, pipeline input guardrails
  X-->>Re: result (output guardrails, audit)
  Re-->>T: NounMetadata -> parent row / planner
  P-->>NS: results (secrets redacted)
  NS-->>C: PixelStreamUtility.collectPixelData JSON
```

How to read it: a synchronous call runs on the request thread. Each operation in the Pixel becomes a reactor instance, and every engine call made inside a reactor passes the access guard and the guardrail pipeline.

```mermaid
sequenceDiagram
  participant D as DBLoader (server)
  participant H as DIHelper
  participant W as SMSSWebWatcher/SMSSNoInitEngineWatcher
  participant S as SystemEngineRegistry
  participant U as Utility/InternalUtility
  participant C as ClusterUtil
  D->>H: loadCoreProp(RDF_Map.prop)
  D->>W: per ENGINE_WEB_WATCHER entry: setFolder/ext/type, init(), daemon run()
  W->>S: loadSystemEngine(localmaster, security, scheduler, audit, ...)
  W->>U: catalogEngineByType(smss) for the other .smss (no open)
  D->>D: required-DB checks, then ProjectWatcher, Quartz trigger-on-load
  D->>D: ReactorFactory.load()
  Note over U: later, on first use
  U->>U: baseGetEngine: per-engine lock
  U->>C: pullEngine(id) if IS_CLUSTER
  U->>U: loadEngine: new ENGINE_TYPE().open(smss); DIHelper put; SecurityEngineUtils.addEngine
  U-->>U: wrap in EngineProxyFactory proxy
```

How to read it: startup opens only the system engines. Every other engine is catalogued at startup and opened lazily on first use, under a lock, after a cluster pull when needed.

## 5. AI features

- **Model engines.** Listed in 4.3. Python clients live in `py/genai_client/` (`text_generation/{openai,anthropic,bedrock,google,google_genai,ask_sage}`, embedders, tokenizers, typesafe, `usage_ceiling.py`).
  - Call flow: `LLMReactor` → `Utility.getModel` (proxy) → `room.ask` (`src/prerna/reactor/model/LLMReactor.java:87-115`) → `AbstractModelEngine.askRoom` (`AbstractModelEngine.java:466`).
  - Other model reactors: `LLM2`, `AskRoom`, `Embeddings`, `Vision`, `TypeSafe`, `OpenAIPassthrough`, `ModelRouter` config, `ListBedrockModels`, static model catalog (`src/prerna/reactor/model/`).
- **Usage limits.**
  - Before each call, `ModelUsageRestrictionUtility.admit` calls `ModelUsageGuard` and reserves a ticket. The call is billed afterwards, or the ticket is released on failure (`AbstractModelEngine.java:~550-612`).
  - Counter stores: `LocalModelUsageCounterStore` and `RedisModelUsageCounterStore` (`src/prerna/engine/impl/model/usage/`).
  - Limits are set per user, team, public or model total through permission batches (`src/prerna/auth/access/ModelUsageLimit*`). Docs: `docs/model_usage_limits/*`.
- **Inference logging.** Inference logs are written in `ModelEngineInferenceLogsWorker` threads (`AbstractModelEngine.java:622,918`) into `ModelInferenceLogsDatabase`. Switch: `MODEL_INFERENCE_LOGS_ENABLED` (`RDF_Map.prop:203`). Code: `inferencetracking/` (`ModelInferenceLogsUtils`, `GuardrailHitStore`).
- **Guardrails.**
  - Guardrail engines are `.smss` files in `guardrail/` (watcher `RDF_Map.prop:43-46`).
  - A model or engine is guarded through `PIPELINE pipeline.json` in its assets, built from `GenericGuardrailInputReactor` and `GenericGuardrailOutputReactor` (`src/prerna/reactor/interceptor/`).
  - Hit limits can close rooms or lock users (`pipeline/GuardrailHitLimits.java`).
  - Checks are fail-closed with timeouts (commit `ca4e46cdc`).
  - Docs: `docs/engines/guardrail_pipelines.md`, `jev_policy_guardrail.md`.
- **Agents.**
  - `RunAgentReactor` and `AgentRunner` dispatch to harnesses registered in `AgentHarnessRegistry`: `semoss` (Java loop in `SemossAgentHarness`), `claude_code` (`ClaudeCodeAgentHarness` via `claude-agent-sdk`), the GitHub Copilot harness, and `InboxBriefHarness` (`src/prerna/reactor/agent/AgentHarnessRegistry.java:63-72`).
  - Agents also have skills (SKILL projects: `reactor/agent/skill/`), subagents and delegation, hooks, run streams, and OS sandboxing of CLI agents (`reactor/agent/sandbox/` using Landlock and sandbox-exec; `py/sandbox_launcher.py`).
  - Automation runtime: `reactor/automation/` (has its own `AGENTS.md`).
  - Settings: `AGENT_RUN_ACTIVE_TTL_MS` and `AGENT_RUN_WAIT_TIMEOUT_MS` (`RDF_Map.prop:233-234`); `USE_COWORK` capability required (commit `177bcdedc`).
- **MCP.**
  - Engine side: `IMCP`, `InternalMCP`, `RemoteMCP`, `SkillMCP`, `MCPFactory` (`src/prerna/engine/impl/`).
  - Reactors: `MakePixelMCP`, `MakePythonMCP`, `MakeEngineMCP`, `MakeRoomPixelMCP`, `RunMCPTool`, `SetRemoteMCP`, `InitMCP` (`reactor/agent/mcp/`). Tool schemas come from `ReactorDefinition`.
  - The server has `prerna/mcp/MCPReaper.java` and an `A2AResource` behind `A2A_ENABLED`.
- **Rooms.**
  - `Room`, `RoomMessageStore`, `RoomMessageRedisClient` and `RoomSystemPrompt` (`src/prerna/engine/impl/model/`).
  - Transcript locking: `ROOM_MESSAGE_STORE_LOCK_TTL_MS` and `ROOM_MESSAGE_STORE_LOCK_WAIT_MS`.
  - Room files: `room/` and `reactor/room/fs`, synced to the `semoss-room` blob.
  - Doc: `docs/pixel/ask_room.md`.
- **Collaboration ("Brain").**
  - `src/prerna/collaboration/*` and `reactor/collaboration/*` cover mail and Graph import, classification, memory, work items, routines, OneDrive and Teams links, and the digital twin.
  - Settings: `COLLABORATION_DATABASE_ENABLED false` and the `COLLAB_*` keys (`RDF_Map.prop:207,214-215`). Docs: `docs/collaboration-*.md`.
- **Vector and RAG.**
  - Ingest: `CreateEmbeddingsFromDocumentsReactor` and `CreateEmbeddingsFromVectorCSVFileReactor`.
  - Query: `VectorDatabaseQueryReactor`, `RerankReactor`, plus list and remove reactors (`src/prerna/reactor/vector/`).
  - Engines extend `AbstractVectorDatabaseEngine`, which starts a Python process for chunking and embedding (`py/vector_database`, faiss) at `:831`. Document-subset interceptors live in `vector/interceptor`.
  - Bastion branch `fix/s3-vectors-*` added S3 Vectors fixes.
- **RPA and scheduler.**
  - Quartz is configured from `quartz.properties` plus the `scheduler` DB (`SchedulerFactorySingleton`).
  - The job `RunPixelJobFromDB` fetches a CSRF token from `SCHEDULER_ENDPOINT` + `/api/config/fetchCsrf`, then POSTs `/api/schedule/executePixel` (`src/prerna/rpa/quartz/jobs/insight/RunPixelJobFromDB.java:71-72,107-140`). It can use a keystore (`SCHEDULER_KEYSTORE*`).
  - Reactors: `reactor/scheduler/*`.
  - Cluster settings: `SEMOSS_SCHEDULER_IS_CLUSTER` and `SCHEDULER_EXECUTOR` (`ClusterUtil.java` getenv at `:112,143`).
  - The legacy `JobSchedulerWatcher` is commented out (`RDF_Map.prop:57-59`).
- **Cluster sync.**
  - `ClusterSynchronizerFactory` picks Redis or ZooKeeper from `SEMOSS_IS_CLUSTER_REDIS` or `SEMOSS_IS_CLUSTER_ZK`, and refuses both at once (`src/prerna/cluster/sync/impl/ClusterSynchronizerFactory.java:54-89`).
  - Redis connection settings: `REDIS_*`, including Sentinel and Cluster (`src/prerna/redis/RedisConnectionConfig.java:44-55`, `RDF_Map.prop:240-263`).
  - ZooKeeper: `ZKClient`, `ZKCuratorUtility`.
  - NGINX listeners for app and domain routing.
- **Cloud storage.**
  - `CentralCloudStorage` stores blobs named `semoss-db`, `-storage`, `-model`, `-vector`, `-function`, `-guardrail`, `-venv`, `-project`, `-user`, `-room`, plus image containers (`CentralCloudStorage.java:81-100`).
  - The provider comes from `SEMOSS_STORAGE_PROVIDER`: AZURE (default), AWS/S3, MINIO, GCS/GCP/GOOGLE, or LOCAL_FILE_SYSTEM (`:166-263`). Provider keys are `AZ_*`, `MINIO_*`, `GCS_*`/`GCP_*` and the `*_CONTAINER_PREFIX` keys, read from env through `AppCloudClientProperties`.
  - More: `docs/cloud_and_cluster/*`; deep dive in the AWS analysis.
- **Other AI-adjacent features:**
  - Prompt DB and reactors (`PROMPT_DB_ENABLED`).
  - Remote browser (`remoteviewer`, Playwright, `REMOTE_BROWSER_BLOCK_PRIVATE_NETWORKS`).
  - LiveKit voice (`LIVEKIT_URL`, `LIVEKIT_KEY`, `LIVEKIT_SECRET` from env or DIHelper; `LiveKitController.java:137-145`).
  - Web search (`WEB_SEARCH_ENABLED`).
  - Claude Code and GitHub Copilot CLIs (`CFG_CLAUDE_CLI_PATH`, `GITHUB_COPILOT_CLI_PATH`).

## 6. Configuration

`DIHelper` is package-private (`src/prerna/util/DIHelper.java:62`). Code reads settings through `Utility.getDIHelperProperty` and sets them through `InternalUtility` (commit `dcedaef46`). The code reads about 260 distinct keys.

### 6.1 Important `RDF_Map.prop` keys
| Key | Default in file | Purpose | Line |
| --- | --- | --- | --- |
| `BaseFolder` | `C:\workspace\Semoss` | SEMOSS home; replaces `@BaseFolder@` in smss files | 4 |
| `INSIGHT_CACHE_DIR`, `CSV_INSIGHT_CACHE_FOLDER` | home/InsightCache | Insight cache | 5-6 |
| `SOCIAL`, `EMAIL_TEMPLATES` | home paths | Auth config file, mail templates | 7-8 |
| `ADDITIONAL_REACTORS`, `ADDITIONAL_REACTOR_PACKAGES` | reactors.json, empty | Extra reactors and packages for `ReactorFactory` | 9-10 |
| `ENGINE_WEB_WATCHER`, `PROJECT_WATCHER` | 6 watchers; `ProjectWatcher` | Watchers started at boot; each has `<name>`, `_DIR`, `_EXT`, `_ETYPE` keys | 15-55 |
| `SAMESITE_COOKIE`, `WHITE_LIST_DOMAINS`, `BLACK_LIST_DOMAINS` | none, empty | Cookie and URL rules | 67-71 |
| `USE_PYTHON`, `PYTHONHOME` | true, home/py/install_config/.venv | Python workers | 85-86 |
| `USE_R`, `R_CONNECTION_JRI`, `IS_USER_RSERVE`, `R_USER_CONNECTION_TYPE`, `RSERVE_CONNECTION_POOL_SIZE`, `R_KILL_ON_STARTUP`, `NETTY_R` | false / false / false / pooled / 12 / true / false | R integration | 94-109 |
| `NODE_HOME`, `NODE_ENV_DIR` | Windows paths | Node tooling | 114-115 |
| `DISABLE_*_TERMINAL`, `TERMINAL_MODE` | empty, cmd | Terminals | 120-132 |
| `PROJECT_REACTOR_SHARED_PACKAGES` | empty | Libraries shared with sandboxed project reactors | 127 |
| `DEFAULT_FRAME_TYPE`, `DEFAULT_GRID_TYPE`, `DEFAULT_SCRIPTING_LANGUAGE`, `DEFAULT_INSIGHTS_RDBMS` | GRID, H2_DB, R, H2_DB | Frame defaults | 139-148 |
| `FRAME_SIZE_LIMIT`, `PIVOT_ROW_MAX`, `PIVOT_COL_MAX` | -1, 1000, 100 | Size limits | 152-157 |
| `FILE_TRANSFER_LIMIT` | 5000 | Upload limit | 168 |
| `PLAYWRIGHT_EXPORT`, `EXPORT_SEMOSS_LOGO` | true | Export | 176-177 |
| `NODE_SERVER_ENDPOINT` | empty | node-builder service for BuildAndPublishApp | 183 |
| `SCHEDULER_ENDPOINT`, `SCHEDULER_KEYSTORE*` | `http://localhost:8080/Monolith` | Scheduler callback | 189-192 |
| `MODEL_INFERENCE_LOGS_ENABLED`, `PROMPT_DB_ENABLED`, `AUDIT_LOGS_DATABASE_ENABLED`, `NOTIFICATION_DATABASE_ENABLED`, `COLLABORATION_DATABASE_ENABLED`, `USER_TRACKING_ENABLED`, `USER_TRACKING_METHOD` | true, true, true, true, false, false, GEOIP2 | System DB switches; startup checks depend on them | 203-209 |
| `COLLAB_CLASSIFIER_ENGINE_ID`, `COLLAB_LLM_ENGINE_ID` | empty | Collaboration models | 214-215 |
| `AGENT_DEFAULT_TOOLS_ENABLE_NODE`, `A2A_ENABLED` | false, false | Agents | 220-223 |
| `ROOM_MESSAGE_STORE_LOCK_*`, `AGENT_RUN_*` | 300000 / 5000 / 300000 / 3600000 | Room and run coordination | 229-234 |
| `REDIS_ENABLED`, `HOST`, `PORT`, `TIMEOUT_MS`, `SENTINEL_*`, `CLUSTER_*` | false, localhost, 6379, 2000 | Shared Redis | 240-263 |
| `SENSITIVE_KEYS`, `SECRET_STORE_ENABLED`, `SECRET_STORE_TYPE`, `SECRETS_*_PATH` | empty, false, empty, `semoss-*` | Secret store (HASHICORP_VAULT, AZURE_KEYVAULT or AWS_SECRETS_MANAGER) | 269-281 |
| `VAULT_ADDR`, `VAULT_TOKEN`, `AZURE_*`, `AWS_SECRETS_MANAGER_*` | empty | Secret store credentials (blank means the default AWS credential chain) | 284-304 |
| `SAML_PROP_LOC`, `SAML_FEDERATION_LOG_PATH` | paths | SAML | 310-311 |
| `PM_SEMOSS_EXECUTE_SQL_ENCRYPTION_PASSWORD` | value committed (not copied) | postMessage SQL encryption | 314 |
| `VIRUS_SCANNING_*`, `CLAMAV_*` | false, ClamAV, 3310 | Upload scanning | 317-321 |
| `ADMIN_ONLY_*` (project, insight, DB, model, storage, vector, function, guardrail: add, delete, access, public, discoverable) | false | Admin-only restrictions; code also reads `ADMIN_ONLY_SKILL_*`, `_VENV_*`, `_WORKSPACE_*` and `ADMIN_ONLY_CREATE_API_USER`, which the file does not list | 326-366 |
| `SEMOSS_URI`, `TYPE_QUERY` | — | RDF | 371-376 |
| `H2_DB_KEYWORDS`, `SQLITE_KEYWORDS`, `MYSQL_KEYWORDS`, `SQL_SERVER_KEYWORDS`, `PROBHIBITED_HEADERS` | lists | Reserved words | 382-392 |

Keys read by code but missing from the file:
- **Process and runtime:** `Xms`/`Xmx`, `ULIMIT_PROCESS`, `MVN_HOME`, `CUSTOM_REACTOR_EXECUTION`, `JAVA_FORCE_PORT`/`FORCE_PORT`.
- **Sandbox and chroot:** `CHROOT_ENABLE`/`CHROOT_DIR`, `SANDBOX_MODE`/`SANDBOX_PATH`.
- **Scheduler and cluster:** `SCHEDULER_FORCE_DISABLE`, `MONOLITH_ROUTE`, `LOAD_BALANCER_COOKIE_NAME`.
- **Logging and git:** `LOG_HASH_SALT`, `GIT_PROVIDER`/`GIT_DEFAULT_BRANCH`/`GIT_TRUSTED_REPO`.
- **Agent CLIs:** `CFG_CLAUDE_CLI_PATH`, `GITHUB_COPILOT_CLI_PATH`.
- **Other:** `WEB_SEARCH_ENABLED`, `MAX_USER_LIMIT`, the `EXTERNAL_DATABASE_MANAGEMENT_*` and `EXTERNAL_PERMISSION_MANAGEMENT_*` families, `DEFAULT_INSIGHT_CACHE_*`, `DEFAULT_TIME_ZONE`.
- They come from `Utility.getDIHelperProperty` call sites; defaults live at each call site. > Unverified: the default for each one; it needs a per-key review.

### 6.2 Environment variables read by code
| Variable | Purpose | Read at |
| --- | --- | --- |
| `SEMOSS_IS_CLUSTER`, `SEMOSS_STORAGE_PROVIDER`, `REMOTE_RSERVE`, `SEMOSS_LOAD_ENGINES_LOCALLY`, `SEMOSS_SCHEDULER_IS_CLUSTER`, `SCHEDULER_EXECUTOR` | Cluster mode. Each is read from DIHelper first, then env | `src/prerna/cluster/util/ClusterUtil.java:71,78,85,93,112,143` |
| `SEMOSS_IS_CLUSTER_REDIS`, `SEMOSS_IS_CLUSTER_ZK`, `zk`, `host` and other ZK keys, `HOST_IP`, the `AZ_*`, `MINIO_*`, `GCS_*` and `*_CONTAINER_PREFIX` families | Sync and storage | `ClusterSynchronizerFactory.java:54-58`, `ZKClient.java:90-96,177`, `AppCloudClientProperties.java:48-55`, `InternalUtility.java:661` |
| `MONOLITH_ROUTE` | Optional route path (falls back to env) | `Utility.java:3009` |
| `R_HOME`, `R_LIBS`, `REMOTE_RSERVE_IP` | R | `RSingleton.java:95-96,154`, `RRemoteRserve.java:46-47` |
| `PYTHONHOME`, `PY_HOME`, `NODE_HOME`, `JAVA_HOME` | Worker launch | `PyUtils.java:319-324`, `ClientProcessWrapper.java:678,1586,1684-1689` |
| `SEMOSS_FIPS` | FIPS mode for SFTP | `SFTPStorageEngine.java:167` |
| `LIVEKIT_*`, `UNOSERVER`, `UNOSERVER_TIMEOUT_SECONDS`, `REMOTE_BROWSER_BLOCK_PRIVATE_NETWORKS`, `HF_HOME`, `HF_HUB_CACHE`, `HUGGINGFACE_HUB_CACHE`, `AGENT_DEFAULT_TOOLS_ENABLE_NODE`, the `COUCH_*` keys | Feature-specific | `LiveKitController.java:137-145`, `Unoserver.java:107,123`, `RemoteBrowserUrlSafetyValidator.java:112`, `ListDownloadedModelsReactor.java:110-114`, `NodeUtils.java:83`, `CouchUtil.java:114-125` |
| Secret-store keys | `AbstractSecrets` falls back to env per key | `src/prerna/io/connector/secrets/AbstractSecrets.java:44` |
| `MAVEN_CENTRAL_PORTAL_REPO_*` | Publishing | `settings.xml` |

Other config files: `social.properties`, `quartz.properties`, `log4j2.xml` and `config.properties` (see 3.1), plus `src/esapi/ESAPI.properties`.

## 7. Tests
- **Layout and frameworks.**
  - `test/prerna/**`: 748 files mirroring `src`. 720 use JUnit Jupiter, 371 Mockito, 3 Testcontainers. Shared base: `test/prerna/SemossUnitTest.java`.
  - `test/prerna/testing/**`: API suites (`AbstractBaseSemossApiTests`, `AllTests`, `ApiSemossTest*Utils`) that need a running environment. The default build excludes them (`pom.xml:441-444`).
  - `test_legacy/**`: 69 JUnit 4 files, run only with `-Dfullenv`.
  - Python tests: `py/genai_client/tests/*`, `py/testing`, `py/vector_database/tests`.
- **Running tests** (Git Bash or PowerShell, from `C:\Bastion\bastion-engine`):
  - `mvn test` runs the selection matching `*UnitTests`, `*Test` and `*Tests`, in parallel.
  - `mvn -Dtest=YearReactorUnitTests test` runs one class (`README.md:171-175`).
  - `mvn clean install -DskipTests` builds without tests.
  - `mvn clean install -Dfullenv` adds the legacy and API suites.
  - Coverage report: `target/site/jacoco` (jacoco report at `verify`).
- Commit `bb3877988` ("run the unit tests in the build") made unit tests part of the normal build.

## 8. Bastion vs upstream

**Remote and branches.** `origin` is `https://code.build.smoothglue.io/thoriva/bastion/bastion-engine.git` (no credentials embedded). Branches: `dev`, `origin/dev`, `origin/fix/s3-vectors-nonfilterable-content`. The repo has no GitLab CI file of its own; the `.github/workflows/*` are inherited from upstream (see the CI analysis).

**Merge model.**
- Upstream SEMOSS is merged in periodically as GitLab MRs:
  - `a55de60ea` "Merge SEMOSS dev (8a0563bd62) into dev", through MR branch `merge/semoss-2026-11-17` (`7084efb72`);
  - `2723bb49b` "Merge SEMOSS v6.0.0 (dc3976e3fe)", through `merge/semoss-v6.0.0` (`24a628ca1`).
- Commits ending in `(#NNNN)` are upstream SEMOSS PRs.
- Bastion work arrives as GitLab feature merges. The first-parent history has 92 `Merge branch` entries since about 2026-09-23 (36 `feat/*`, 48 `fix/*`).

**Notable Bastion areas:**
- **Platform roles and capabilities.** MEMBER, MAKER and BUILDER, plus the grant-only `CREATE_GUARDRAIL` (`src/prerna/auth/PlatformRole.java:42-45`, `PlatformCapability.java:38-39`). Also an admin API, overrides, a backfill on upgrade, retirement of the publisher flag, and `USE_COWORK` for Cowork runs. Commits `448cc9119`..`ef990081f`, merge `9e659bcab`.
- **Upload safety.** An app upload that is refused never deletes an existing project (`fix/upload-refusal-keeps-project`, `1cb044d21`).
- **Enterprise usage portal.** A system app plus audit trends, filters, local times and an env tag (`feat/enterprise-usage-*`; `project/platform__enterprise-usage`).
- **Store and app studio.** Store filters and system project ids, app studio resources and enforcement, app portal isolation, preview publish, build-and-publish overlay compatibility.
- **Desktop models.** Desktop turn models and subscription check (`DesktopTurnModelEngine`, `CheckDesktopSubscriptionPromptReactor`).
- **Guardrails.** Catalog and model key, timeouts, fail-closed tool results, wildcard lifecycle, listing downloaded and unattachable guardrails, guardrail config version, smss version (`SmssVersion.java`).
- **Model work.** Router access cascade, router overview, model capability tags, Bedrock model resolution and timeouts, Grok catalog entry.
- **Security hygiene.** Masking secrets in logs and model init, shading Textract, unzip, asset and skill safety, dependency-aware sharing and access requests.
- **Engine fixes.** S3 Vectors batching and non-filterable content.

**Root `AGENTS.md` rules:**
- A user is always the pair (id, login type).
- Reactors describe themselves through `getReactorDefinition()`; the old description methods are deprecated; admin-only descriptions start with `Admin Only: `.
- Package guides: `src/prerna/auth/access/AGENTS.md` (permission batch model) and `src/prerna/reactor/automation/AGENTS.md`.

The authoritative Bastion change list is in `bastion-support/docs/reference/BASTION_CHANGES_VS_V6.md` (support-repo analysis).

### 8.1 Existing `docs/` (84 .md files)

Index (from `docs/README.md`):
- `00_introduction_to_semoss.md`, `01_backend_architecture_overview.md`
- `agents/*`: README, semoss_harness, agent_configuration, agent_runs, mcp_tools, skills, workbench defaults, pptx
- `claude_code/`
- `cloud_and_cluster/*`: central storage, cluster sync, docker, GitHub Actions
- `concepts/*`: pixel_language, reactor_framework, engine_abstraction, insight_object, data_frames_and_query_struct
- `deployment/docker_configuration.md`
- `development_guides/*`
- `engines/*`: database, model, vector, storage, function, guardrail_pipelines, jev_policy, project, sharepoint/teams
- `how-to-guides/*`
- `integrations/monolith_*`
- `model_usage_limits/*`
- `pixel/ask_room.md`
- `platform_services/*`: auth, engine_access, internal_databases, java_python_communication, project_reactor_sandbox, secret_settings
- `python_gaas_tools/*`, `python_genai_client/*`
- `collaboration-*.md`

Checked against code:
- **Correct:** the README and onboarding say JDK 21 and Maven 3.9.x, and that `ci.version` must match (`README.md:136,162`), which agrees with the pom. The Java–Python TCP description matches `ClientProcessWrapper` and `gaas_tcp_socket_server.py`. The project-sandbox doc matches the class loaders. `writing_custom_reactors.md` covers `ReactorDefinition`.
- **Gaps and staleness:**
  - `concepts/pixel_language.md` hedges ("`ReactorFactory` might be involved", around line 93). It never names `src/postfix2.grammar`, and does not say reactors are found by a ClassGraph scan.
  - `concepts/reactor_framework.md` does not mention `ReactorDefinition`.
  - The README and docs link to github.com/SEMOSS (Monolith, semoss-ui, SEMOSS-deployment), not the Bastion GitLab repos.
  - The runtime image uses JDK 25 while the docs and compiler say 21.

## 9. Other significant topics
- **Engine access model.** `@EngineAccess` is on every engine and project method. Apps can be given permission on an engine for their custom reactors (`EngineCallAppPermission`). Doc: `docs/platform_services/engine_access.md`.
- **Permission batches.** All permission changes are saved through `PermissionBatchUtils` (`src/prerna/auth/access/AGENTS.md`).
- **Secret redaction.** `SecretRedactor` and `SensitiveKeys` redact Pixel results and errors. `DIHelper.getConcealedRDFMapContents` hides sensitive keys (`DIHelper.java:68,575-610`). Log messages are masked through `%maskMsg`.
- **Audit.** `usertracking/AuditChainStore` (hash-chained audit) and DB log appenders into `AuditLogs`.
- **Chroot and sandbox for user processes:** `CHROOT_ENABLE`, `ChrootTemplate`, `SymlinkHelper`, `ENABLE_BINDFS`.
- **Upstream MHS heritage.** The license owner is "Defense Health Agency (DHA)". The history goes back to 2014.

## 10. Open questions, risks, unverified items
1. Which dependencies resolve only from `maven.semoss.org` (an external SPOF for builds).
2. How Pixel lexer and parser regeneration from `postfix2.grammar` is done (no SableCC plugin); whether `postfix.grammar` can be deleted.
3. The `semosshome.xml` assembly leaves out the `Notification` and `Collaboration` DBs while `NOTIFICATION_DATABASE_ENABLED` is true. Does the deploy-profile home archive fail the startup check? (`DBLoader.java:293-300`)
4. Java 21 compile target versus JDK 25 runtime image: intentional?
5. **Committed credentials (values not reproduced):** `RDF_Map.prop:314`; H2 credentials in `db/*.smss` and `project/*.smss`; tracked `rpa/rpa.password`; placeholder values in `config.properties`.
6. `RDF_Map.prop` and `social.properties` are tracked but listed in `.gitignore`. They depend on `set-assume-unchanged.ps1`, so local secrets could be committed by accident.
7. How the server wires `A2A_ENABLED`, and which MCP and A2A HTTP endpoints exist (server analysis).
8. Defaults of the roughly 100 keys read by code but missing from `RDF_Map.prop` need a per-key audit for `10-configuration-reference.md`.
9. A build sets git `core.hooksPath` and rewrites tracked files (license headers, `Log4j2Plugins.dat`). Document this for developers.
