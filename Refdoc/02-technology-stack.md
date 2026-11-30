# 02 — Technology Stack

This document lists the languages, frameworks, libraries and runtime tools used by each repo, with versions and the file that defines them. Versions are as of 2026-11-18 on engine `dev`, server `dev`, client `main`.

Sources: `bastion-engine/pom.xml`, `bastion-engine/py/install_config/pyproject.toml`, `bastion-server/pom.xml`, `bastion-client/package.json` and package manifests, `bastion-engine/docker/*`, `_working/analysis-*.md`.

## 1. Runtime prerequisites at a glance

| Tool | Version | Needed for | Defined in |
| --- | --- | --- | --- |
| JDK | 21 to compile; Zulu 25.0.5 in container images | engine, server | `bastion-engine/pom.xml:256-298`, `bastion-server/pom.xml:104-112`, `bastion-engine/docker/Dockerfile.tomcat:11-13` |
| Maven | 3.9.x documented; 3.10.0 in images; CI uses `maven:3.9.9-amazoncorretto-21` | engine, server | `bastion-engine/README.md:136`, `Dockerfile.tomcat:46` |
| Apache Tomcat | 11.0.27 | runs the WARs | `Dockerfile.tomcat:49-50`, `bastion-server/pom.xml:663-667` |
| Python | 3.14 (uv-managed) | engine workers, model clients, vector processing | `pyproject.toml` (`requires-python >=3.14`), `Dockerfile.python` |
| R | optional (`USE_R false` by default) | analytics routines via Rserve/JRI | `RDF_Map.prop:94-109` |
| Node.js | 24.x (`>=24.4.0 <25`; docs recommend 24.18.0; images ship 24.22.1) | client build; agent Node tool in the engine | `bastion-client/package.json:44-47`, `.nvmrc`, `Dockerfile.ubuntu22.04:134-165` |
| pnpm | 10.13.1 | client | `bastion-client/package.json:43` |
| Docker / Compose | Docker Desktop (WSL2) locally; Docker 25 + Compose 2.39 on bastion-dev | containers | `AWS_DEPLOYMENT.md:161` |
| PostgreSQL | 18 (containers); RDS 16 for test data | system databases in containers | compose files, `AWS_DEPLOYMENT.md:137` |

Note: the engine and server compile for Java 21 while every container image runs JDK 25. This is not documented as intentional; see [17-gaps-risks-open-questions.md](17-gaps-risks-open-questions.md).

## 2. bastion-engine (Java core)

| Area | Library and version | Evidence |
| --- | --- | --- |
| Build | Maven, `org.semoss:semoss:${ci.version}` (default `0.0.1-SNAPSHOT`), shade 3.6.0, enforcer 3.6.1, mycila license 4.3, antrun 3.1.0, git-build-hook 3.5.0, surefire, jacoco | `pom.xml:6-8,140-487` |
| Language parser | SableCC-generated Pixel lexer/parser (`prerna.sablecc2`) | `src/postfix2.grammar` |
| Logging | Log4j2 2.26.1 (async, Disruptor 3.4.4) | `pom.xml` properties |
| JSON | Jackson 2.22.4 and Jackson 3 (`tools.jackson`) 3.1.8, Gson 2.14.0, `org.json` | `pom.xml` |
| Servlet/REST APIs | jakarta.servlet 6.1.0, jakarta.ws.rs 4.0.0, swagger-annotations 2.2.30 | `pom.xml:893,2238,2084` |
| Embedded DB and pooling | H2 2.4.240, SQLite 3.43.2.1, HikariCP 7.0.2 | `pom.xml:1403,2152,1222` |
| JDBC drivers | Postgres 42.7.14, SQL Server 11.2.4, MariaDB 2.7.14, Redshift, Trino 476, Snowflake 4.3.4, ClickHouse 0.9.8, Databricks 2.8.4, Athena 3.6.0, Neo4j, Elastic/OpenSearch SQL (30 RDBMS types in `RdbmsTypeEnum`) | `pom.xml:1979-3109` |
| RDF and graph | RDF4J 5.3.2, Sesame 2.7.12, Jena 6.2.0, TinkerPop 3.7.7, JanusGraph | `pom.xml` |
| Documents | POI 5.5.1, docx4j 11.5.14, PDFBox 3.0.8, Tika 3.3.3, flying-saucer-pdf 10.0.0, commonmark 0.28.0 | `pom.xml` |
| Scheduling | Quartz 2.5.2 | `pom.xml:1941` |
| Cluster | ZooKeeper 3.9.6, Curator 5.9.0, Jedis 7.5.3 (Redis) | `pom.xml:2794,2810,1299` |
| Cloud SDKs | AWS SDK BOM 2.33.7 (S3, Bedrock, Textract, Transcribe, Secrets Manager, Athena — shaded to `shaded.software.amazon`), Google libraries-bom 26.50.0, Azure identity/Key Vault/Blob/Form Recognizer, MSAL4J 1.22.0, Vault driver 6.2.2 | `pom.xml:741,733,2256-2360,2890` |
| AI and MCP | MCP Java SDK 2.0.1, LiveKit server 0.10.1, Weaviate client 6.3.0, pgvector 0.1.6 | `pom.xml:3367,3449,3008,1985` |
| Browser automation | Playwright 1.58.0, Selenium 4.35.0 | `pom.xml:3349,2216` |
| Security | ESAPI 2.6.2.0, OWASP encoder and HTML sanitizer, BouncyCastle 1.86 and BC-FIPS 2.1.x, ClamAV client, jbcrypt | `pom.xml:2737-2930` |
| Classpath and git | ClassGraph 4.8.184, ASM 9.9.1, JGit 7.4.0, github-api 1.330, maven-invoker (project reactor compilation) | `pom.xml` |
| R bridge | JRI 0.9-7, REngine, Rserve | `pom.xml:1808-1820` |
| Tests | JUnit 6.0.0 (Jupiter), Mockito 5.18.0, Testcontainers 1.21.4, jimfs 1.3.1 | `pom.xml:3547-3614` |

Size: about 3,534 main Java files, 748 test files, ~236 dependencies.

### 2.1 Engine Python (`py/install_config/pyproject.toml`)

- Project `semoss` 6.0.0, Python `>=3.14`, managed with uv; torch from separate CPU and CUDA 12.6 indexes.
- Model clients: `anthropic[bedrock,vertex]==2.4.0`, `openai[bedrock]==3.35.1`, `google-genai==2.34.0`.
- Agents: `claude-agent-sdk==0.2.178`, `github-copilot-sdk==0.3.0`, langchain, langgraph.
- Retrieval and NLP: `faiss-cpu`, `sentence-transformers`, `transformers`, `docling`, `gliner` (PII), `detoxify` (toxicity).
- Data: `pandas==3.0.6`. Voice: `livekit`.
- Java talks to Python over TCP sockets (`py/gaas_tcp_socket_server.py`), not Jep.

Caution: the upstream `python-builder` image installs the pyproject from upstream SEMOSS `dev`, not Bastion's file (`Dockerfile.python:75-80`).

## 3. bastion-server (web/API)

| Area | Library | Version | Evidence |
| --- | --- | --- | --- |
| Build | Maven WAR `org.semoss:monolith:${ci.version}`; war 3.4.0, assembly 2.5.3, license 4.3, enforcer 3.6.1 | — | `pom.xml:7-10,237-418` |
| Servlet | jakarta.servlet-api (provided), web-app schema 6.0 | 6.1.0 | `pom.xml:669-674` |
| Container API | tomcat-catalina (compile scope) | 11.0.27 | `pom.xml:663-667` |
| REST | RESTEasy core + jaxb-provider | 7.0.5.Final | `pom.xml:709-738` |
| WebSocket | jakarta.websocket-api / client-api | 2.2.0 | `pom.xml:691-702` |
| SAML | OpenAM federation library (Fedlet) | 16.1.2 | `pom.xml:739-776` |
| Agent-to-agent | a2a-java-sdk-spec | 1.1.0.Final | `pom.xml:675-690` |
| JSON | Gson, `org.json` (from engine), json-sanitizer 1.2.3, parsson 1.1.8, Jackson 3.1.8 | — | `pom.xml:637-651,777-787` |
| OpenAPI | swagger-jaxrs2-jakarta 2.2.30, swagger-parser-v3 2.1.30 | provided | `pom.xml:788-802` |
| Crypto | BouncyCastle 1.86, BC-FIPS 2.1.x (`fips` profile) | — | `pom.xml:419-487` |
| Windows SSO | Waffle (from engine; filters commented out) | — | `web.xml:401-474` |
| Tests | JUnit Jupiter 6.0.0, Mockito 5.18.0 | test | `pom.xml:803-834` |

## 4. bastion-client (TypeScript)

| Area | Library | Version | Evidence |
| --- | --- | --- | --- |
| Monorepo | pnpm workspaces, Turbo | 10.13.1, 2.9.16 | `package.json`, `turbo.json` |
| Language | TypeScript | 6.0.3 | `package.json:31-41` |
| UI framework | React | 19.2.8 | `packages/client/package.json` |
| Build | Vite (rolldown) | 8.2.x | `libs/config/src/create-vite-config.ts` |
| Styling | Tailwind CSS | 4.x | `@tailwindcss/vite ^4.3.3` |
| Components | Radix UI + shadcn-style kit in `@semoss/ui/next`, cva, sonner, cmdk, lucide-react | 1.x | `libs/ui/package.json` |
| Routing | react-router (hash router) | 8.3.0 | `src/pages/router.tsx:7` |
| State | Zustand (MobX 6.3.7 only in Cowork) | 5.x | `src/stores/*` |
| Forms | react-hook-form + zod | zod ^3.23 | `libs/ui` re-exports |
| Editors and viewers | Monaco 0.45, Lexical 0.39, Shiki 3, KaTeX, mermaid 11, @xyflow/react 12, ECharts 5, docx/pptx/xlsx viewers, dompurify 3 | — | package manifests |
| Lint/format | Biome | 2.2.0 | `biome.json` |
| Tests | Vitest 4.1, jsdom, Testing Library; node `--test` browser suites with Chromium | — | `libs/config` |
| Git hooks | lefthook, commitlint (conventional) | 1.12, 19.8 | `lefthook.yml`, `commitlint.config.ts` |
| Desktop | Electron, electron-builder | 44.9.3, 26.15.3 | `packages/desktop/package.json` |
| CLI | oclif | 3.x | `packages/cli/package.json` |
| Packaging | Maven WAR wrapper (static files only) | war 3.3.1 | `pom.xml` |

No MUI is used anywhere (zero `@mui` entries in the lockfile).

## 5. Containers and infrastructure

| Item | Value | Evidence |
| --- | --- | --- |
| Builder images | `quay.io/semoss/tomcat-builder` (Ubuntu 22.04, Zulu 25, Tomcat 11.0.27, Maven 3.10.0, optional BC-FIPS), `quay.io/semoss/python-builder` (CPython 3.14, `semossvenv`) | `Dockerfile.tomcat`, `Dockerfile.python` |
| Final images | Ubuntu 22.04/24.04/26.04, UBI 8/9, Amazon Linux 2023, CUDA 12.5.1; published as `quay.io/semoss/semoss[-dev]` | `bastion-engine/docker/*` |
| Supporting services | Postgres 18, MinIO (`pgsty/minio`), Redis 7, ZooKeeper 3.9, optional Chroma, Weaviate, OpenSearch, pgvector, ClickHouse, SFTP, GreenMail, unoserver, node-builder | `docker-compose-examples/*` |
| Edge (bastion-dev) | Caddy 2 (`caddy:2-alpine`), Let's Encrypt | `AWS_DEPLOYMENT.md:156-163` |
| Cloud | AWS EC2 (t4g, arm64), Elastic IP, security groups, RDS PostgreSQL 16, Secrets Manager; DNS at GoDaddy | `AWS_DEPLOYMENT.md` |
| CI | GitLab CI (client only, `node:24-bookworm`); inherited GitHub Actions (engine/server, inactive) | `.gitlab-ci.yml`, `.github/workflows/*` |
| Security scanning | Trivy (local image scripts), Snyk Code (inherited workflow, manual) | `createLocalDockerScript.sh:30-32`, `snyk-code.yml` |

## 6. Bastion vs upstream

The stack is upstream SEMOSS except for the client, where Bastion moved to Tailwind 4 + Radix/shadcn, Zustand, React 19, Vite 8 and Biome, removed i18n and renderer libraries, and added Electron. The engine and server stacks track upstream through merges; Bastion has not changed Java, Tomcat, or base image versions independently.
