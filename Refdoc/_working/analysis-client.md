# Analysis: bastion-client

Scope: `C:\Bastion\bastion-client`, branch `main`, remote `origin` = `https://code.build.smoothglue.io/thoriva/bastion/bastion-client.git`. Paths are relative to `bastion-client/`. Analysed 2026-11-18, read-only.

## 1. Summary

- Private pnpm/Turbo monorepo (`package.json:2`): 4 libs (`config`, `sdk`, `ui`, `shared`) and 8 packages.
- Product is `packages/client`: React 19.2 SPA, Vite 8.2 (rolldown), Tailwind 4, Radix/shadcn kit in `@semoss/ui/next`, Zustand (MobX only in Cowork), hash router (react-router 8.3.0). No MUI (0 `@mui` entries in the lockfile).
- Talks to bastion-server (Monolith) only through relative `${MODULE}/api/...` URLs via `@semoss/sdk`; most features are Pixel strings posted to `/api/engine/runPixel`.
- Production output is static `packages/client/dist/` with relative base `./`, served by Tomcat from the `SemossWeb` webapp. The optional WAR (`pom.xml`) wraps the same static payload; no Java.
- CI is GitLab only, manual or scheduled: verify, build, publish a tarball to the project's generic package registry, optional WAR. No CI deploy and no Dockerfile in this repo. bastion-dev is updated by `bastion-support/support-scripts/deploy-bastion-dev.sh`.
- Fork point `32f12ef7f` (2026-09-10); 1,455 commits since.

## 2. Workspace setup

### 2.1 Root `package.json`

| Item | Value | Evidence |
| --- | --- | --- |
| packageManager | `pnpm@10.13.1` | `package.json:43` |
| engines | pnpm `~10.13.0`, node `>=24.4.0 <25` | `package.json:44-47` |
| devDeps | biome `2.2.0`, commitlint `^19.8.1`, lefthook `^1.12.2`, turbo `^2.9.14` (2.9.16 installed), typescript `~6.0.0` (6.0.3 installed), jsdom `~22.1.0` | `package.json:31-41` |
| overrides | flatted 3.4.2, `@crxjs/vite-plugin>rollup` 2.80.0, `archiver-utils>lodash` 4.18.1, `mocha>serialize-javascript` 7.0.5, ooxml-ui 1.49.0, ooxml-core 1.48.1 | `package.json:48-56` |
| packageExtensions | `@hookform/resolvers@3` gets peer `zod ^3.23.0` | `package.json:57-63` |

Scripts (`package.json:5-28`):

| Script | What it runs |
| --- | --- |
| `prepare` | `lefthook install` |
| `dev` / `dev:client` | `turbo run dev` / `turbo run dev --filter=@semoss/client...` |
| `build` / `build:dev` | `turbo run build` / `build:dev` |
| `test` / `test:watch` | `turbo run test` / `test:watch` |
| `check` | `scripts/check.mjs` (Biome check + import-boundary checker) |
| `fix` | `biome check --write` |
| `lint:imports` / `test:imports` | `scripts/client-import-boundaries.mjs` and its tests |
| `lint:design` / `test:design` | `scripts/design-lint.mjs` and its tests |
| `test:{design,editor,office,profile,resources}:browser` | `node --test` suites in `packages/client/verification/*`; need Chromium (`CHROME_PATH`) |
| `lint:types` / `test:types` | `scripts/typecheck-baseline.mjs` |
| `sync:enterprise-usage` | `scripts/sync-enterprise-usage.mjs` |

### 2.2 Workspace files

| File | Content / meaning |
| --- | --- |
| `pnpm-workspace.yaml` | `packages/*`, `libs/*`, `packages/vscode-extension/src/webviews/*` |
| `turbo.json` | `concurrency: 20`; `build`/`build:dev` `dependsOn ^build`, `cache: false`, inputs `$TURBO_DEFAULT$` + `.env*`, outputs `dist/**`; `dev` persistent, uncached; `test` `dependsOn ^test`. `lint`, `format`, `check-types` tasks match no package script (packages use `type-check`, `.gitlab-ci.yml:137-138`). |
| `.npmrc` | Only `auto-install-peers=true`; public npm registry, no token. |
| `.nvmrc` | `24.4`; `AGENTS.md:28-37` recommends `fnm exec --using=24.18.0`. |
| `.pnpmfile-approve.json` | `onlyBuiltDependencies: ["esbuild"]`; Electron postinstall skipped, desktop `start` runs `electron/install.js`. |
| `pnpm-lock.yaml` | lockfile v9.0, ~15.9k lines; protected (`AGENTS.md:237-240`). |
| `biome.json` | js/jsx/ts/tsx/json/css (not `package.json`); 4-space indent, double quotes, semicolons, trailing commas, 80 cols; recommended + complexity/correctness/style/suspicious/a11y/nursery, `noConsole` off; import groups packages → `@semoss/**` → aliases → paths; overrides for `packages/client/src/**`. |
| `lefthook.yml` | pre-commit: `biome check --write` on staged (re-staged), `design-lint.mjs` on staged ts/tsx/css, import checker when client files change. commit-msg: `commitlint --edit` and `design-test-coverage.mjs` (staged `DESIGN.md` requires `docs/design-test-coverage.md` unless trailer `Design-Coverage: wording-only`). pre-push build commented out. |
| `commitlint.config.ts` | `config-conventional`; skips messages containing "merge"/"merged". |
| `settings.xml` | Maven server `central` via `MAVEN_CENTRAL_PORTAL_REPO_USERNAME` and a password env var. Upstream leftover. |
| `.gitignore` | `dist`, `target`, `WEB-INF/`, `*.local`, `docs/plans/`, `.claude/`, `*.vsix`, `out/` |

## 3. Packages and libs

| Path | Name / version | Purpose | Key deps | Build output | Internal deps | Bastion status |
| --- | --- | --- | --- | --- | --- | --- |
| `libs/config` | `@semoss/config` 1.0.0-beta.1 | `createViteConfig`, `createViteLibConfig`, `DEV_SERVER_PORTS`, `tsconfig.base.json`; consumed from source | `@vitejs/plugin-react ^6`, `@tailwindcss/vite ^4.3.3`, `rolldown ~1.2.3`, `unplugin-dts`, `vite-plugin-svgr`; peers vite ^8, vitest ^4.1 | none | — | Upstream, modified |
| `libs/sdk` | `@semoss/sdk` 1.0.0-beta.47 | Backend client: `Env`, `get`/`post`, `runPixel(Async)`, `partial`, CSRF, auth, upload, `Insight`, agent runs, `InsightWebSocket`; `./react` adds `usePixel`, `useInsight`, `useWebSocket`, `waitForEmbedAuth`; ships `skills/` | Vite lib mode; React peer optional | `dist/index.mjs`, `dist/js-frameworks/react/index.mjs`, `dist/types` | config (dev) | Upstream, modified |
| `libs/ui` | `@semoss/ui` 1.0.0-beta.3 | Component kit, entries `.` and `./next` (re-exports `useForm`, `z`, `zodResolver`) | Radix 1.x, cva, `sonner`, `cmdk`, Monaco 0.45, Shiki 3, KaTeX, `react-markdown 9.0.1` + `rehype-sanitize`, `lucide-react ^0.545` | `dist/index.mjs`, `dist/next.mjs` | config | Restyled for Bastion |
| `libs/shared` | `@semoss/shared` 1.0.0-beta.1 | Shared components (file explorer, flex layout, catalog avatar, engine icons), assets, utilities, `globals.css`; from source | Sandpack, Monaco, ECharts 5, flexlayout-react, Iconify | none | sdk, ui | Modified |
| `packages/client` | `@semoss/client` | Main SPA (section 4) | react 19.2.8, vite ^8.2.1, react-router 8.3.0, zustand ^5, mobx 6.3.7, react-hook-form, zod ^3.23, lexical 0.39, @xyflow/react 12, mermaid 11, dompurify 3, docx/pptx/xlsx viewers, i18next (pptx viewer only) | `packages/client/dist/` | sdk, shared, ui | Bastion rewrite |
| `packages/browser-automation` | 0.1.0 | Remote-browser harness for Playwright over WebSocket (`src/hooks/useBrowserSocket.ts:125`); MCP manifest `mcp/pixel_mcp.json` | React 19, Vite 8, Tailwind 4, ESLint 9 | `dist/` (in WAR and tarball) | sdk, ui | Upstream |
| `packages/enterprise-usage` | 0.1.0 | Admin "Enterprise Usage & Activity" app using `AdminGetEnterpriseUsage`, `...Detail`, `...FilterOptions`, `AdminExportEnterpriseUsage` reactors | React 19, Vite 8, ECharts 5 | `dist/` → engine `project/platform__enterprise-usage/app_root/version/assets/portals` | sdk, shared, ui | Bastion-only |
| `packages/auditlog` | `@semoss/auditlog-package` 1.0.0 | Audit log dashboard | React 19, MobX, react-router 8.3 | `dist/` (not shipped by CI) | sdk, shared, ui | Upstream |
| `packages/desktop` | `@semoss/desktop` 0.1.0, productName Bastion | Electron window onto a server-hosted client, plus local Claude Code / Codex CLI relay | electron ^44.9.3, electron-builder ^26.15.3 | `dist/Bastion.dmg` (macOS universal) | none | Bastion-only |
| `packages/chrome-extension` | `workshop-automation-extension` 1.0.0 | Chrome MV3 extension running Playwright scripts | Vite 7, `@crxjs/vite-plugin ^2.4` | `dist/` | sdk, ui | Upstream |
| `packages/cli` | `@semoss/cli` 1.0.0-beta.15 | oclif CLI `init`, `deploy`; env `MODULE`, `ACCESS_KEY`, `SECRET_KEY` | @oclif/core 3, adm-zip, dotenv, listr; node >=20 | `dist/` (`tsc -b`) | sdk | Upstream |
| `packages/vscode-extension` | `semoss-vscode` 0.0.5 | Zip/deploy `client`/`portals`/`py` folders and `.smss` files, authorize/select instances, create app, chatbot webview | esbuild → `out/main.js`, `vsce package`; nested `src/webviews/chatbot-react` (Vite 5) | `out/`, `.vsix` | sdk | Upstream |

Dev ports (`libs/config/src/vite.constants.ts:2-8`): client 5173, browser-automation 5176, auditlog 5177, chrome-extension 5178, enterprise-usage 5179; `strictPort: true` (`create-vite-config.ts:143-146`).

Shared Vite config (`libs/config/src/create-vite-config.ts`): `base: "./"` (line 125); defines `import.meta.env.MODULE` (line 129); minify in production only; dev proxy `{[MODULE]: {target: ENDPOINT, changeOrigin, secure:false, preserveHeaderKeyCase, ws?}}` (lines 139-158); Vitest defaults jsdom, globals, `vmForks`, 10 s timeouts (lines 29-43).

```mermaid
flowchart LR
  sdk["libs/sdk"]; ui["libs/ui"]; shared["libs/shared"]
  client["packages/client"]; ba["browser-automation"]; eu["enterprise-usage"]; al["auditlog"]
  cx["chrome-extension"]; cli["cli"]; vsc["vscode-extension"]; desk["desktop (Electron)"]
  shared-->sdk; shared-->ui
  client-->sdk; client-->ui; client-->shared
  ba-->sdk; ba-->ui
  eu-->sdk; eu-->ui; eu-->shared
  al-->sdk; al-->ui; al-->shared
  cx-->sdk; cx-->ui
  cli-->sdk; vsc-->sdk
  desk-. "loads served client URL at runtime" .->client
```

Solid arrows are `workspace:*` runtime dependencies; `libs/config` (devDependency of every Vite member) omitted. `sdk` and `ui` build to `dist/` first (`^build`); `shared` and `config` are consumed from source. Desktop has no build-time link to the client.

## 4. Main client (`packages/client`)

### 4.1 Boot sequence

1. `src/main.tsx:13-27` awaits `waitForEmbedAuth()` (only when iframed with `SMSS_EMBED_AUTH`: waits up to 4 s for a postMessage with bearer token and provider, `libs/sdk/src/utility/embed-auth.ts:3-6`), then renders `<App/>` in an ErrorBoundary.
2. `src/App.tsx:39-41` sets `Env.MODULE = import.meta.env.MODULE || "/Monolith"`. The SDK also reads the `<script id="semoss-env">` JSON tag (`libs/sdk/src/env.ts:21-55,186-187`); `App.tsx:54-66` reads it again.
3. `configStore.initialize()` → `GET ${MODULE}/api/config` (`src/api/auth.ts:9-32`). Logged in = `logins` non-empty. Sets `CSRF.isEnabled`/`Env.CSRF` from `config.csrf` (`src/stores/config/config.store.ts:123-142`).
4. `sessionStore.initialize(loggedIn)` runs `GetUserInfo();` in a `new` insight (`src/stores/session/session.store.ts:104-140`). If not logged in, status `MISSING AUTHENTICATION` and `AuthenticatedLayout` redirects to `/login` (`src/pages/authenticated-layout.tsx:9-14`).
5. `app-wrapper.tsx` sets title/favicon from theme, renders `LoadingScreen`, `CookieWrapper`, `Router`.

### 4.2 Routing / page map

`createHashRouter(ROOT_ROUTES)` (`src/pages/router.tsx:7`); URLs look like `.../dist/#/cowork`.

| Route | Page / perspective | Evidence |
| --- | --- | --- |
| `/login`, `/cookie-notice`, `/privacy-notice` | Public | `root.routes.tsx:96-98` |
| `/s/:projectId/*` | Shared app view outside the shell | `root.routes.tsx:66-88` |
| `/` | → `/cowork` | `root.routes.tsx:25-28` |
| `/templates` | Template catalogue | `:32` |
| `/notebook/*` | Legacy project links | `:35` |
| `/mockups/*` | Dev builds only | `:41-43` |
| `*` | → `/cowork` | `:48` |
| Activity Bar top | `/app`, `/cowork` (`new`, `:roomId`), `/agent`, `/skill`, `/model`, `/router`, `/storage`, `/database`, `/vector`, `/function`, `/guardrail` | `src/perspectives/registry.ts:23-37` |
| Activity Bar bottom | `/notifications` | `registry.ts:37` |
| Other | `/admin` (`requiresAdmin`), `/user` | `registry.ts:47-52`, `perspectives/admin/definition.ts:7-16` |
| Resource perspectives | `index` catalog, `new` creation, `:projectId`/`:engineId` workbench, `*` not found | `src/pages/resource-routes.tsx:128-194` |

Admin sub-sections (`src/components/settings/settings.constants.ts:35-217`): resources (`app|database|function|guardrail|model|storage|vector/:id`), jobs (`jobs`, `add-new-job`, `edit-job/:id`), people and access (`members`, `team-permissions`, `service-accounts`), configuration (`social-properties`), tools (`admin-query`, `admin-theme`, `view-rdf-map`, `llm-feedback`).

### 4.3 Architecture and state

- Layout (`packages/client/ARCHITECTURE.md`): shell regions Activity Bar, Navigation, Edit Area, Tools, Drawer. URL selects a perspective (`perspectives/<name>/definition.ts`); a perspective lists panels (`panels/<panel>/definition.ts` + lazy `<panel>.panel.tsx`); workbenches in `workbench/`.
- 39 panels, e.g. `model-chat`, `assistant`, `terminal`, `files`, `database-explorer`, `vector-documents`, `engine-guardrails`, `agent-activity`, `cowork-room`, `project-mcp-configuration`, `profile-connectors`.
- Zustand stores in `src/stores/*`: config, session, page, workbench (assistant slice), model-chat, file-workbench, database-workbench, terminal-sessions, terminal-runs, app-builds, logins. MobX only in `stores/cowork/*`.
- Import rules enforced by `scripts/client-import-boundaries.mjs`; backend calls should live in `src/api/` (~45 modules), but 118 production files still build Pixel outside `api/` (`ARCHITECTURE.md`, Known deviations).
- ~1,812 TS files in `src`.
- Features: Cowork rooms and chat, agents (durable runs), skills (SKILL.md), models and routers, storage, databases, vector DBs, functions, guardrails, Apps (App Studio, code workbench, BuildApp), notifications, jobs, integrated Terminal (Python via Pixel), Office viewers/editors, MCP (`api/engine-mcp.ts`, `api/remote-mcp.ts`, `/api/ext/mcp/${id}/comms`), Microsoft/Google connectors (`api/ms-graph.ts`, `api/connectors.ts`), user access keys/PAT (`/api/auth/user/*AccessKey*`), desktop model relay (`hooks/use-desktop-model-relay.ts`), in-app user guide at `dist/user-guide/`.

### 4.4 Backend communication

| Concern | Behaviour | Evidence |
| --- | --- | --- |
| Base URL | Relative `${Env.MODULE}/api/...`; no absolute host in production | `libs/sdk/src/api/base.ts:27,136` |
| Env vars | `ENDPOINT` (dev proxy target only), `MODULE` (proxy key and runtime prefix). Tracked `packages/client/.env` sets `ENDPOINT` to the shared bastion-dev server, `MODULE=/Monolith`, `VITE_THEME_TITLE=Bastion`. Overrides in gitignored `.env.local`. | `packages/client/.env`, `AGENTS.md:39-44` |
| Pixel | `POST ${MODULE}/api/engine/runPixel`, form-urlencoded `expression`, `insightId`, `tz`; retries once in a `new` insight if missing | `base.ts:62-158`, `utility/fetch.ts:213-240` |
| Async/streaming | `runPixelAsync`, `/api/engine/result`, `/partial`, `/console`, `/pixelJobStreaming`; agent runs `RunAgent(... wait=false)` polled via `POST /api/engine/agentRunStreaming {runId}` | `base.ts:164-349`, `api/agent.ts:90-129` |
| WebSockets | SDK has `InsightWebSocket` (`ws(s)://<host>${MODULE}/insightSocket?insightId=`) but no client code uses it; only browser-automation opens WebSockets; Vite proxy `ws:true` | `libs/sdk/src/api/websocket.ts:52-56`, `vite.config.ts:96` |
| Auth | `POST /api/auth/login` (`disableRedirect`), `/api/auth/login/{provider}` (OAuth), `loginLDAP`, `loginLinOTP`, `logout/all`, `userinfo/{provider}`; same-origin session cookie; optional `authorization: Basic` (ACCESS_KEY:SECRET_KEY, dev) or `Bearer` + `Bearer-Provider` (embed) | `src/api/auth.ts:55-70`, `fetch.ts:100-160` |
| CSRF | If `config.csrf`, non-GET requests fetch token (`GET /api/config/fetchCsrf`, `X-CSRF-Token: fetch`) then send `X-CSRF-Token` (fix `bbb173b7c`) | `fetch.ts:191-250` |
| Other REST | `/api/auth/admin/*`, `/api/auth/user/*`, `/api/auth/group/*`, `/api/themes/*`, `/api/uploadFile/{base,engineAssets,projectAssets,userAssets}Upload`, `/api/images/projectImage/upload`, `/api/e-{id}/updateSmssFile`, `/api/project-{id}/updateSmssFile`, `/api/app/portal`, `/api/engine/downloadFile` | `src/api/*` |
| Limits | Office saves via `runPixel` form posts are capped by Tomcat `maxPostSize` (default 2 MB ≈ 1.5 MB file) | `docs/deployment/bastion-dev.md:38-44` |

```mermaid
sequenceDiagram
  participant B as Browser (client SPA)
  participant V as Vite dev proxy / same-origin edge
  participant M as Monolith (Tomcat /Monolith)
  B->>V: GET /Monolith/api/config
  V->>M: forward (dev: to ENDPOINT, changeOrigin)
  M-->>B: config {logins, csrf, theme, providers}
  alt not logged in
    B->>M: POST /Monolith/api/auth/login (form, disableRedirect)
    M-->>B: Set-Cookie session
  end
  B->>M: POST /api/engine/runPixel expression=GetUserInfo(); insightId=new
  M-->>B: {insightID, pixelReturn[]}
  opt csrf enabled and mutating request
    B->>M: GET /api/config/fetchCsrf (X-CSRF-Token: fetch)
    M-->>B: X-CSRF-Token header (cached)
  end
  B->>M: POST /api/engine/runPixel RunAgent(..., wait=false) + X-CSRF-Token
  M-->>B: {runId}
  loop until terminal status
    B->>M: POST /api/engine/agentRunStreaming runId
    M-->>B: {run snapshot, events, droppedEvents}
  end
```

In dev the proxy forwards `MODULE` to `ENDPOINT`; deployed, the SPA and `/Monolith` share an origin (Tomcat or Caddy). Agent progress is polled; no push channel.

## 5. Build and packaging

- Client build: `pnpm exec turbo run build --filter=@semoss/client` → `vite build --configLoader runner --mode production`; Turbo builds `ui`, `sdk` first. Output `packages/client/dist/` (`index.html` titled Bastion, `assets/index-*.js`). Manual chunks `vendor-react`, `vendor-react-router`, `vendor-mobx`, `vendor-xyflow`, `vendor-flexlayout`, `icon-assets` (`vite.config.ts:117-161`); pptx CSS scoping plugin (`:28-66`); `copy-user-guide` copies `docs/user-guide` → `dist/user-guide` (`:72-90`). The build does not type-check (`AGENTS.md:45-47`).
- Root `index.html`: JS redirect to `packages/client/dist/` preserving the hash (`index.html:5-10`).
- `pom.xml`: `org.semoss:semossweb:${ci.version}` (default `0.0.1-SNAPSHOT`), packaging `war`, name `BastionWeb` (`pom.xml:4-9,35`). Default profile `dev` (`:55-140`): maven-antrun 3.1.0 writes `pom.properties` with build date; maven-war-plugin 3.3.1 with `warSourceDirectory=${basedir}` and allow-list keeping only `index.html`, `packages/client/dist/**`, `packages/browser-automation/dist/**`, `WEB-INF/**`, `META-INF/**` (`:108-135`). Profile `deploy` (`:141-307`): gpg, sources, javadoc, `central-publishing-maven-plugin` 0.8.0 (upstream leftover). `web.xml` is an empty `<web-app>` display-name `BastionWeb`. > Unverified: WAR context path; deployed images use `SemossWeb`.
- Deployed serving: server image hosts the client at `/opt/apache-tomcat-11.0.24/webapps/SemossWeb/packages/client/dist/`. Local: `http://localhost:9090/SemossWeb/packages/client/dist/#/`. bastion-dev: `<host>/packages/client/dist/` behind Caddy. Desktop DMG at `.../SemossWeb/packages/desktop/dist/Bastion.dmg` on bastion-dev.
- Enterprise-usage: `pnpm sync:enterprise-usage` (`ENGINE`, default `../Semoss`) builds and copies `dist/` into the engine repo's `project/platform__enterprise-usage/app_root/version/assets/portals`, where it is committed (`scripts/sync-enterprise-usage.mjs:1-50`).
- Desktop: `pnpm --filter @semoss/desktop start`. Server URL from `--server=`, then `config.json` `server`, then `BASTION_URL`, then bastion-dev default (`src/main.js:34-40`); origin-locked (`src/urls.js`); `contextIsolation` + `sandbox` (`main.js:77-79`). Preload exposes `bastionDesktop.{cliStatus,runCli,cancelCli}` (`preload.cjs`), running local `claude -p` with no tools/settings and Anthropic key env vars removed (`claude.js:31-53`), or `codex` read-only sandbox, after a per-session consent dialog (`main.js:173-258`). `dist:mac` builds a universal DMG.

```mermaid
flowchart LR
  dev["Developer / GitLab runner<br/>node:24-bookworm"] --> inst["pnpm install --frozen-lockfile"]
  inst --> tb["turbo run build<br/>ui, sdk → client, browser-automation, enterprise-usage"]
  tb --> dist["packages/*/dist + index.html"]
  dist --> tar["bastion-client-VERSION.tar.gz"]
  tar --> reg["GitLab generic package registry<br/>(main or tag)"]
  tar --> war["optional: mvn package → target/semossweb-VERSION.war<br/>(BUILD_WAR=true, job artifact)"]
  dist --> script["bastion-support deploy-bastion-dev.sh<br/>(builds client itself, scp to EC2)"]
  script --> img["docker build semoss:validate<br/>COPY dist → webapps/SemossWeb/packages/client/dist"]
  img --> run["docker compose up (db, semoss, caddy)"]
  dist --> local["local: docker cp into container 'semoss'<br/>(writable layer only)"]
  eu["enterprise-usage dist"] --> eng["sync:enterprise-usage → engine repo portals/"]
```

CI artifacts and the deploy script are separate paths; nothing consumes the tarball/WAR for bastion-dev. Local `docker cp` is lost on `docker compose down`.

## 6. CI/CD

### 6.1 `.gitlab-ci.yml`

Triggers: only `CI_PIPELINE_SOURCE` `web` or `schedule` (`:18-22`). Stages verify, build, publish. Image `node:24-bookworm`; `before_script` corepack, pnpm store `.pnpm-store` (cached by lockfile), `pnpm install --frozen-lockfile` (`:29-50`). Path filters `.code-changes`/`.user-guide-changes` vs `refs/heads/main`, always on `main` and tags (`:61-95`).

| Job | Stage | What it does | Gate |
| --- | --- | --- | --- |
| `lint` | verify | `biome format .`; `biome lint` errors vs `BIOME_ERROR_BASELINE=26`; `design-lint.mjs --strict` + tests | Blocking |
| `client-import-boundaries` | verify | `pnpm lint:imports`, `pnpm test:imports` | Blocking, zero violations |
| `typecheck` | verify | client `tsc --noEmit` → `tsc.log`; `typecheck-baseline.mjs --from tsc.log` (baseline 5 files × 1 error) | Blocking; artifact 1 week |
| `test` | verify | `turbo run test` | Blocking |
| `user-guide` | verify | Biome on `docs/user-guide`; `user-guide-check.mjs` | Blocking |
| `design-geometry` | verify | Chromium browser suites | `allow_failure: true` |
| `build` | build | Turbo build client, browser-automation, enterprise-usage; `VERSION=${CI_COMMIT_TAG:-${CI_COMMIT_REF_SLUG}-${CI_COMMIT_SHORT_SHA}}`; tar `out/`; dotenv `build.env` | Artifact 1 month |
| `publish:tarball` | publish | `curl --upload-file` to `${CI_API_V4_URL}/projects/${CI_PROJECT_ID}/packages/generic/bastion-client/${VERSION}/...` with `JOB-TOKEN` | main or tag |
| `publish:war` | publish | Installs maven, `mvn -s ./settings.xml clean package -Dci.version=$VERSION` | `BUILD_WAR=="true"`; artifact `target/*.war` 1 month |

Variables (names only): `CI_JOB_TOKEN`, `BUILD_WAR`, `BIOME_ERROR_BASELINE`; `settings.xml` uses `MAVEN_CENTRAL_PORTAL_REPO_*`. No Docker builds, no deploy jobs, no secret scan, no dependency audit, no coverage threshold (`docs/reference/ci-enforcement.md`).

### 6.2 `.github` and CODEOWNERS

`.github/` holds only `skills/react-form-builder/SKILL.md`. Upstream workflows were deleted after the fork; GitHub Actions does nothing here. `.gitlab/CODEOWNERS` has `/docs/user-guide/ @USER-GUIDE-OWNER` (placeholder).

## 7. Deployment docs (checked)

`docs/deployment/bastion-dev.md` (draft, reviewed 2026-10-14): `bastion-support/support-scripts/deploy-bastion-dev.sh` deploys client (`CLIENT_REF=gitlab/main`) and server/engine class overlays (`gitlab/dev`) over SSH to an EC2 host. It requires a clean client tree matching the ref, runs a fresh build, asserts `<title>Bastion</title>`, backs up `Dockerfile`/`classes`/`dist`/`src`/`engine-overlay` under `~/build` with a UTC timestamp, rebuilds image `semoss:validate`, runs `docker compose up -d` (services `db`, `semoss`, `caddy`), appends `DEPLOYED.log`, polls `/Monolith/api/config` for up to 5 minutes and compares bundle names. Base image `quay.io/semoss/semoss-dev:6.0.0-SNAPSHOT-ubuntu22-2026-09-10`. Rollback restores the backup set. Discrepancies: the doc's workspace/repo names (`bastion-client-shell`, `Monolith`, `Semoss`, remote `gitlab`) differ from the `C:\Bastion\bastion-*` clones with remote `origin` (override `CLIENT`, `ENGINE`, `SERVER` and refs); the image still copies a frozen `playground-dist`; browser-automation is not deployed by the script.

`docs/deployment/local-container.md`: build with `fnm exec --using=24.18.0 -- pnpm exec turbo run build --filter=@semoss/client`; in Git Bash `docker exec -u 0 semoss rm/mkdir $DIST`, `docker cp packages/client/dist/. semoss:$DIST/`, `chown 1001:1001`, with `DIST=/opt/apache-tomcat-11.0.24/webapps/SemossWeb/packages/client/dist`; open `http://localhost:9090/SemossWeb/packages/client/dist/#/`. Lost on `docker compose down`. > Unverified here: container name and port depend on the server's compose setup.

## 8. Testing, linting, design checks, local dev

- Vitest 4.1 + jsdom + Testing Library. Test files: client ~522, ui 39, enterprise-usage 39, sdk 23, shared 10, desktop 4 (node `--test`), 0 for browser-automation, auditlog, cli. Browser suites in `packages/client/verification/{design-geometry,editor-rendering,office-files,profile-pat,resource-overview,resources-workspace}`.
- Ratchets: Biome 26 errors; tsc baseline 5 (`scripts/typecheck-baseline.json`); design-lint 57 files baselined (`scripts/design-lint-baseline.json`), rules include `no-arbitrary-z-index`, `no-arbitrary-font-size`, `no-new-a11y-suppression`, `no-unescaped-pixel-arg`.
- `DESIGN.md` (~67 KB) Bastion design system (tokens, primary `#265CDE`, typography, shell regions, a11y); `AGENTS.md` conventions and protected files (`pnpm-lock.yaml`, `pom.xml`, `settings.xml`, `*.local`); `GLOSSARY.md`; per-package `AGENTS.md`; `packages/client/ARCHITECTURE.md`; `docs/design-test-coverage.md`.
- Local dev on Windows: install fnm/nvm with Node 24.18.0; `fnm exec --using=24.18.0 -- pnpm install --frozen-lockfile`; create `packages/client/.env.local` with `ENDPOINT=http://localhost:9090` and `MODULE=/Monolith` (or omit to use shared bastion-dev); `pnpm dev:client`; open `http://localhost:5173/#/`. Before handoff: `pnpm check`, `pnpm lint:types`, `pnpm lint:design`, `pnpm test`, `pnpm build`.

## 9. Bastion vs semoss-ui

6,613 commits total (first 2023-06-14). Fork begins `32f12ef7f` (2026-09-10, "feat(bastion): rebrand the SEMOSS client to Thoriva's design system"), parent `bccb037a1` (upstream React 19 migration). 1,455 commits since; peak 2026-10 (727). No upstream remote; 24 remote branches.

Since fork: `packages/client` +1,482 / −779 files. Removed `libs/renderer` (401), `libs/i18n` (160), `packages/playground` (88), `packages/terminal` (28), `.github/workflows` (4), root `CODEOWNERS`. Added `packages/enterprise-usage` (127), `packages/desktop` (16), `docs/user-guide` (22), `docs/reference` (12), `docs/adr` (4), `docs/deployment` (2), `GLOSSARY.md`, scripts `typecheck-baseline*`, `user-guide-check*`, `sync-enterprise-usage`. Modified `.gitlab-ci.yml` (rewritten), `pom.xml`, `web.xml`, `index.html`, `biome.json`, `lefthook.yml`, `package.json`, `AGENTS.md`, `DESIGN.md`, `README.md`.

Recent themes: shared engine configuration form/lifecycle across model, agent, function, database, vector, guardrail, storage, router; Microsoft/Google connector accounts; CSRF-on-every-change fix; markdown HTML sanitizing; GitHub App feature and Specifications tab removed; SKILL.md sync and agent activity panels; compatibility fix with 2026-11-17 SEMOSS server (`099dde4c5`).

`docs/adr`: 0001 Workbench-owned Terminal sessions; 0002 Apps replaces the Store; 0003 Coordinated SKILL.md saves client-side; 0004 Only owners see and change connection settings (matches server owner-only `GetEngineSMSS`). `docs/reference`: `ci-enforcement.md`, `client-gaps.md` (no first-admin setup UI although server `dev` adds `auth/createInitialAdmin` and `setupRequired`), `engineering-standards.md`, `create-{agent,database,function,guardrail,model,router,skill,storage,vector}-parameters.md`. `docs/product`: `design-system/gradients.css`. `docs/user-guide`: static HTML guide (index + 19 pages), shipped in the build, air-gap safe.

## 10. Other topics

- Embed auth: iframe with `SMSS_EMBED_AUTH`, host passes bearer token by postMessage (`libs/sdk/src/utility/embed-auth.ts`).
- MCP: engine/project MCP configuration and remote MCP connections (`src/api/engine-mcp.ts`, `remote-mcp.ts`, `/api/ext/mcp/{id}/comms`); browser-automation Pixel MCP manifest.
- Desktop CLI relay routes a chat turn to the user's local Claude Code or Codex with consent prompts: notable security surface.
- Upstream leftovers: `packages/auditlog/.env` (port 9090, malformed `VITE_EMBEDDING_MODEL` line), chrome-extension README and `browser-automation/mcp` reference the retired Playground, `settings.xml`/`deploy` profile still target Maven Central.

## 11. Gaps, risks, discrepancies

1. `publish:war` comment says it publishes to the project's Maven registry, but it only runs `mvn package`; WAR is a job artifact only (`.gitlab-ci.yml:233-252`). Comment says "never under org.semoss" but `pom.xml:4` keeps `groupId org.semoss`.
2. WAR excludes `packages/enterprise-usage/dist`; tarball includes it (`pom.xml:108-113` vs `.gitlab-ci.yml:205`).
3. Tracked `.env` points dev at the shared bastion-dev server.
4. Turbo build caching off; `check-types`/`lint`/`format` turbo tasks match no scripts.
5. Pipelines manual only; lint/type/design gates are baselines, not zero.
6. CODEOWNERS owner is a placeholder.
7. `.nvmrc` 24.4 vs docs 24.18.0.
8. `pom.xml` source encoding `cp1252`, `sourceDirectory` `packages` (harmless leftovers).
9. 118 files build Pixel strings outside `api/` (Pixel-injection review surface); `no-unescaped-pixel-arg` baselined.
10. Desktop signed with a personal Apple Developer ID; SSO blocked by origin lock; voice input not in Electron.
11. Tomcat default `maxPostSize` breaks Office saves > ~1.5 MB; `start.sh` ignores `SEMOSS_MAX_POST_SIZE`.
12. No first-admin setup screen although server supports it.
13. bastion-dev doc uses old SEMOSS V2 workspace layout and `gitlab` remote name.
14. > Unverified: WAR context path in a real Tomcat deployment.
15. > Unverified: whether any environment consumes the published tarball.
