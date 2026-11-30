# 06 — Integration Between the Four Repos

This document explains how the four repos depend on each other at build time and at runtime, what contracts connect them, and how a change flows from a commit to a running environment.

Sources: `bastion-server/pom.xml:655-660`, `bastion-engine/pom.xml:140-255`, `bastion-client/pom.xml`, `bastion-client/libs/config/src/create-vite-config.ts`, `bastion-support/support-scripts/deploy-bastion-dev.sh`, `_working/analysis-support-cicd-deploy.md` §2-3, `analysis-containers.md` §1, §10.

## 1. Dependency overview

```mermaid
flowchart LR
  subgraph Build["Build time"]
    EJ["bastion-engine<br/>mvn install<br/>semoss-VER-shaded-dependencies.jar"]
    SW["bastion-server<br/>mvn package<br/>monolith-VER.war"]
    CD["bastion-client<br/>pnpm turbo build<br/>packages/*/dist"]
    EU["enterprise-usage dist"]
  end
  subgraph Run["Runtime (SEMOSS container)"]
    MON["webapps/Monolith"]
    SWEB["webapps/SemossWeb/packages/client/dist"]
    HOME["/opt/semosshome (engine runtime files)"]
  end
  EJ -- "Maven dependency, same ci.version" --> SW
  SW -- "WAR unpacked" --> MON
  CD -- "copied" --> SWEB
  EU -- "sync:enterprise-usage commits into engine project/platform__enterprise-usage" --> HOME
  EJ -. "py/, meta/, project/, db/*.smss (not in the WAR)" .-> HOME
  SUP["bastion-support scripts"] -. "assemble and deploy" .-> Run
```

How to read it:
- The engine JAR is a Maven dependency of the server WAR; both must use the same `ci.version` (default `0.0.1-SNAPSHOT`).
- The client is never compiled into Java artifacts. Its `dist` is copied into the Tomcat `SemossWeb` webapp.
- The engine's non-Java runtime files (Python, metadata, system projects, `.smss` files) belong in the SEMOSS home folder, not in the WAR. Getting them into a container requires a separate step (an overlay or a custom image).
- The enterprise-usage client app is shipped through the engine repo: `pnpm sync:enterprise-usage` copies its build into `project/platform__enterprise-usage/app_root/version/assets/portals` in the engine.

## 2. Build-time contracts

| From | To | Contract | Evidence |
| --- | --- | --- | --- |
| engine | server | `org.semoss:semoss:${ci.version}` with classifier `shaded-dependencies`; the shade plugin relocates `io.netty` and `software.amazon` to `shaded.*`, so the server must use that classifier | `bastion-server/pom.xml:655-660`, `bastion-engine/pom.xml:140-255` |
| engine | server | Security pins are duplicated in the server pom because the engine's `dependencyManagement` is not inherited | `bastion-server/pom.xml:41-75,522-653` |
| engine | server | `Log4j2Plugins.dat` copied from `../Semoss/...` with `failonerror=false` (silently skipped in the `C:\Bastion` layout) | `bastion-server/pom.xml:208-220` |
| client | engine | `sync:enterprise-usage` with `ENGINE` env (default `../Semoss`) | `bastion-client/scripts/sync-enterprise-usage.mjs:1-50` |
| client | server/Tomcat | Static WAR `org.semoss:semossweb` (BastionWeb) with an allow-list of `index.html`, `packages/client/dist/**`, `packages/browser-automation/dist/**` | `bastion-client/pom.xml:4-9,108-135` |
| Maven repos | engine, server | Maven Central, Central snapshots and upstream's `maven.semoss.org/repository/3rdPartyJARs` (no Bastion registry) | `bastion-server/pom.xml:489-520`, `bastion-engine/pom.xml:690-712` |

## 3. Runtime contracts

| Contract | Description | Evidence |
| --- | --- | --- |
| HTTP base path | Client calls everything relative to `MODULE` (default `/Monolith`): `${MODULE}/api/...` | `libs/sdk/src/api/base.ts:27,136`, `App.tsx:39-41` |
| Same origin | The client and `/Monolith` must share an origin (Tomcat or Caddy), because auth is a session cookie; CORS is disabled in `web.xml` | `web.xml:90-124` (commented CorsFilter) |
| Pixel | `POST /api/engine/runPixel` (form `expression`, `insightId`, `tz`) returning `{insightID, pixelReturn[]}`; most features are Pixel | `NameServer.java:162-866` |
| Async/polling | `/api/engine/runPixelAsync`, `/result`, `/partial`, `/console`, `/pixelJobStreaming`, `/agentRunStreaming` | `NameServer.java:889-1300` |
| CSRF | When `config.csrf` is true, fetch `X-CSRF-Token` via `GET /api/config/fetchCsrf` and send it on modifying requests | `CustomRestCsrfPreventionFilter.java`, client `fetch.ts:191-250` |
| Config | `GET /api/config` returns logins, providers, `csrf`, `setupRequired`, theme | `ServerConfigurationResource.java:85-450` |
| Reactor definitions | Reactors self-describe through `getReactorDefinition()`; used for MCP tools and OpenAPI | `AbstractReactor.java:657-686` |
| WebSocket | `/insightSocket?insightId=` (available, unused by the main client), `/browserSocket/{id}` (browser-automation) | `InsightWebsocket.java`, `RemoteBrowserSessionWebSocket.java` |
| SEMOSS home | `RDF-MAP` context param points to `RDF_Map.prop`; in containers `/opt/semosshome/RDF_Map.prop` | `DBLoader.java:151` |

## 4. Version compatibility

- There is no shared version number across repos. All poms use `${ci.version}` defaulting to `0.0.1-SNAPSHOT`; the client CI version is the tag or `<ref-slug>-<sha>`.
- Compatibility is managed by branch: engine and server `dev` must match each other, and the client `main` must match the server's API. A recent client commit fixed compatibility with the 2026-11-17 SEMOSS server (`099dde4c5`).
- The deployed base image must match the engine and server source level. Since the 2026-11-17 upstream merge, engine/server `dev` no longer compile against the 6.0.0 base (583 errors) and need `BASE_IMAGE` set to a matching 6.1.0 snapshot (`DEPLOYING_BASTION_DEV.md:177-186`).
- The overlay deployment adds a stricter contract: overlaid classes must keep the method signatures the base image's other classes call, and must not add anonymous classes. This is checked by `check-overlay-api.sh`.

## 5. How a change flows today

```mermaid
flowchart LR
  subgraph Dev["Developer"]
    CE[Change engine Java/py/project] --> ME[MR to bastion-engine dev]
    CS[Change server Java] --> MS[MR to bastion-server dev]
    CC[Change client] --> MC[MR to bastion-client main]
  end
  MC -. "optional manual pipeline" .-> CI[GitLab CI: verify + tarball]
  ME --> OP[Operator runs deploy-bastion-dev.sh]
  MS --> OP
  MC --> OP
  OP --> DIFF[Diff vs upstream merge base, git archive changed files, build client]
  DIFF --> HOST[bastion-dev EC2: javac overlay, docker build semoss:validate, compose up]
  HOST --> VERIFY[Poll /Monolith/api/config, compare bundle]
```

Steps:
1. Changes land through GitLab merge requests (engine/server on `dev`, client on `main`). No pipeline gates them; the client pipeline must be started manually.
2. An operator runs `bastion-support/support-scripts/deploy-bastion-dev.sh` from a workstation.
3. The script diffs each Java repo against its upstream merge base, archives changed `*.java` and engine `py/`, `meta/`, `project/` files, and builds the client.
4. On the EC2 host it compiles the Java against the base image's classes, checks API compatibility and upstream file hashes, rebuilds `semoss:validate`, restarts compose and verifies.

Full detail: [15-deployment-dev-and-aws.md](15-deployment-dev-and-aws.md).

## 6. Upstream intake (how the repos stay in sync with SEMOSS)

| Repo | Method | Last intakes |
| --- | --- | --- |
| engine | `merge/...` branch, merge commit (never squash), MR into `dev` | v6.0.0 on 2026-11-05 (!73); upstream dev `8a0563bd62` on 2026-11-17 (!92) |
| server | same | v6.0.0 (!13); upstream dev `1f0d70a3` on 2026-11-17 (!19) |
| client | selective port from `sync/<ref>` branches | upstream `v6.0.0` not taken |

After an engine/server intake, the deploy base image must move to one built from the same upstream point (`DEPLOYING_BASTION_DEV.md:166-175`).
