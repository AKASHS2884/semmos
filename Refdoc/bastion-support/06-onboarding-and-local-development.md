# 6. Onboarding and Local Development

This chapter covers how a new engineer gets from no access to a running Bastion client on their own machine. It explains the onboarding checklist, the two development servers, the ways to run Bastion locally, how to use `support-scripts/bastion-local.sh`, and the local workflows that support staff are asked about most. [Chapter 10](10-script-reference.md) has the line-by-line reference for `bastion-local.sh`. This chapter covers how to use it.

| Source | Status in front matter | What it covers |
|---|---|---|
| `docs/DEVELOPER_ONBOARDING.md` | `status: pre-draft`, `precision: low` (`docs/DEVELOPER_ONBOARDING.md:1-5`) | Checklist, GitLab access, tools, development servers |
| `docs/reference/LOCAL_DEVELOPMENT.md` | `status: draft`, `precision: high` (`docs/reference/LOCAL_DEVELOPMENT.md:1-5`) | Runbook for `bastion-local.sh` |
| `support-scripts/bastion-local.sh` | 93 lines, executable Bash | Starts, restarts, stops and checks the local client dev server |
| `support-scripts/README.md` (section `bastion-local.sh`) | n/a | One-paragraph summary that links to the runbook (`support-scripts/README.md:3-6`) |

`pre-draft` means "placeholder or AI-generated scaffolding; not yet reviewed or edited by a human owner", and `draft` means "useful working material that has not been approved" (`docs/reference/DOCUMENT_METADATA.md:38-39`). So treat the onboarding page as a starting point, not an approved procedure. Both pages are on the engineering required-reading list (`docs/README.md:29`, `docs/README.md:32`).

## 6.1 The onboarding path

### 6.1.1 The checklist

The onboarding page has a four-item checklist (`docs/DEVELOPER_ONBOARDING.md:9-14`):

1. Confirm web access to the `bastion` GitLab project.
2. Configure `git` and/or `glab` connectivity to Bastion repos.
3. Install developer tools.
4. Confirm access to the Bastion development servers.

The rest of the page and its linked references fill in each item. The table below puts them in order and adds the evidence for each step.

| # | Step | What to do | Evidence | Done when |
|---|---|---|---|---|
| 1 | GitLab project access | Open <https://code.build.smoothglue.io/thoriva/bastion>. SmoothGlue Cloud is the third-party provider of hosted GitLab and other DevSecOps tooling that Bastion uses for project management, source control and CI/CD. | `docs/DEVELOPER_ONBOARDING.md:16-20` | The `thoriva/bastion` group page loads for you |
| 2 | Install `git` and/or `glab` | Install `git` from git-scm.com and/or `glab` from the GitLab CLI releases page. | `docs/DEVELOPER_ONBOARDING.md:24-27` | `git --version` / `glab --version` work |
| 3 | Create a personal access token | In SmoothGlue: avatar, **Edit Profile**, **Personal access tokens**, **Add new token**. Give it a name and an expiry, tick the `write_repository` and `api` scopes, then **Create token**. Copy it at once, because GitLab shows it only once. | `docs/DEVELOPER_ONBOARDING.md:29-36` | You have stored the token in a credential helper or `glab` |
| 4 | Configure `git` / `glab` | Follow Git's first-time setup and credential storage pages, or `glab`'s personal-access-token authentication. | `docs/DEVELOPER_ONBOARDING.md:38-41` | `git clone` of a Bastion repo works over HTTPS |
| 5 | Install developer tools | The team doesn't mandate tools. Early members use VS Code, Claude Code and/or Codex, Node 24 (the client requires `>=24.4.0 <25`, and the support scripts select it with `fnm`) and pnpm 10.13.1. | `docs/DEVELOPER_ONBOARDING.md:43-49` | `node -v` prints `v24.x` and `pnpm -v` prints `10.13.x` |
| 6 | Operator tooling (only if you will operate bastion-dev) | AWS CLI with the `aws-code-deploy` profile and the `~/.ssh/semoss-validate.pem` key. See [Chapter 8](08-aws-environment-and-edge.md). | `docs/DEVELOPER_ONBOARDING.md:50` | `aws sts get-caller-identity --profile aws-code-deploy` succeeds |
| 7 | Bastion account | Bastion accepts connections from any address. Self-registration is off, so ask a Bastion administrator to create your account. | `docs/DEVELOPER_ONBOARDING.md:61`, `docs/reference/AWS_DEPLOYMENT.md:70-72` | You can sign in at <https://bastion-dev.thoriva.com/> |
| 8 | SEMOSS reference server access | SEMOSS accepts only allowlisted public IPv4 addresses. Get your address from <https://checkip.amazonaws.com>, send it to your lead (who adds it with `semoss-access.py`), then register. | `docs/DEVELOPER_ONBOARDING.md:61`, `docs/reference/AWS_DEPLOYMENT.md:74-82` | <https://semoss.thoriva.com/> loads and you have registered |
| 9 | Sign-in rules | Sign in with your **username**, not your email. Usernames are case-sensitive. Passwords need an uppercase letter, a lowercase letter, a digit and one of `! @ # $ % ^ & *`. There is no self-service password reset. | `docs/reference/AWS_DEPLOYMENT.md:84-92` | Sign-in succeeds on both servers |

The "Done when" column is a suggested self-check added for support use. The source pages don't define completion criteria. The PAT's `write_repository` and `api` scopes are what both `git push` over HTTPS and `glab` need (`docs/DEVELOPER_ONBOARDING.md:35`). Never paste the token into a tracked file.

```mermaid
flowchart TD
    A["1. Open thoriva/bastion in SmoothGlue GitLab"] --> B["2. Install git and/or glab"]
    B --> C["3. Create PAT with write_repository and api scopes"]
    C --> D["4. Configure git credential storage or glab auth"]
    D --> E["5. Install Node 24, pnpm 10.13.1, fnm, editor and agent"]
    E --> F{"Will you operate bastion-dev?"}
    F -->|yes| G["6. AWS CLI profile aws-code-deploy and SSH key"]
    F -->|no| H["7. Ask an admin for a Bastion account"]
    G --> H
    H --> I["8. Send public IPv4 to lead for SEMOSS allowlist, then register"]
    I --> J["Clone repos and run the client locally, section 6.5"]
```

### 6.1.2 Repositories to clone

The onboarding page doesn't list the repositories or say where to clone them. The repositories and branches below come from the server table (`docs/DEVELOPER_ONBOARDING.md:59`) and the deploy runbook (`docs/reference/DEPLOYING_BASTION_DEV.md:21`, `docs/reference/DEPLOYING_BASTION_DEV.md:49`).

| Repository | Branch that bastion-dev runs | Role |
|---|---|---|
| `bastion-client` | `main` | Web client (`packages/client`, with Cowork), plus desktop, CLI and other packages |
| `bastion-server` | `dev` | Fork of SEMOSS `Monolith`: the Java web application and HTTP API |
| `bastion-engine` | `dev` | Fork of SEMOSS `Semoss`: the core runtime, engines and reactors |
| `bastion-support` | `main` | Docs, runbooks and operator scripts (this repository) |

**Workspace layout the scripts expect.** `bastion-local.sh` and `deploy-bastion-dev.sh` both set `WORKSPACE` to the parent of the `bastion-support` checkout. They both expect the client checkout at `<workspace>/bastion-client-shell` (`support-scripts/bastion-local.sh:11-12`, `support-scripts/deploy-bastion-dev.sh:20`). The deploy runbook makes worktrees under `<workspace>/.worktrees/` (`docs/reference/DEPLOYING_BASTION_DEV.md:59`). The directory name `bastion-client-shell` isn't explained anywhere in the repository. A checkout called `bastion-client` works too, but only if you set `CLIENT`. On the workstation used to write this chapter, `C:\Bastion` holds `bastion-client`, `bastion-server`, `bastion-engine` and `bastion-support`, and has no `bastion-client-shell` directory. So the default `CLIENT` would fail there with "No bastion-client checkout at …; set CLIENT." (`support-scripts/bastion-local.sh:78`).

```mermaid
flowchart LR
    W["workspace folder"] --> S["bastion-support"]
    W --> C["bastion-client-shell: default CLIENT"]
    W --> E["bastion-engine"]
    W --> V["bastion-server"]
    W --> T[".worktrees: optional worktrees, for example .worktrees/client"]
    S --> L["support-scripts/bastion-local.sh"]
    L -->|"WORKSPACE = two levels up from the script"| W
    L -->|"serves CLIENT/packages/client"| C
```

### 6.1.3 First tasks

The repository doesn't define a first-week task list. Assembled from the required-reading lists (`docs/README.md:11-35`) and the runbooks, a reasonable sequence for a support engineer is:

1. Read the all-staff required reading in order: terminology, document metadata, SEMOSS platform overview, access control, product vision, Alpha 1 roadmap, fork strategy, branch strategy, release strategy, style guide (`docs/README.md:13-23`).
2. Read the engineering list: developer onboarding, AWS deployment, the bastion-dev deploy runbook, local development, edge hardening, Bastion's changes against SEMOSS 6.0.0, and guardrail seeding (`docs/README.md:25-35`).
3. Sign in to both servers and compare them. SEMOSS is upstream `semoss-ui`, `Monolith` and `Semoss`, unmodified. Bastion is `bastion-client` `main` with `bastion-server` and `bastion-engine` `dev` layered over the upstream image (`docs/DEVELOPER_ONBOARDING.md:56-59`).
4. Run the client locally against bastion-dev with `bastion-local.sh` (section 6.5.1).
5. Read the Vibe Coding guide ([Chapter 12](12-design-system-and-guides.md)) and build one app on bastion-dev, so you know the App Studio lifecycle that users ask about.

## 6.2 The development servers

| Server | What it runs | URL | Access |
|---|---|---|---|
| SEMOSS | Upstream `semoss-ui`, `Monolith` and `Semoss`, unmodified. A reference for how upstream looks and behaves. | <https://semoss.thoriva.com/> | Allowlisted public IPv4 only, then self-registration |
| Bastion (bastion-dev) | `bastion-client` `main`, with `bastion-server` and `bastion-engine` `dev` layered over the upstream image | <https://bastion-dev.thoriva.com/> | Any address, account created by an admin |

Both are on the SEMOSS 6.0.0 release (`docs/DEVELOPER_ONBOARDING.md:54-59`). Local development uses bastion-dev as its backend by default: `packages/client/.env` in `bastion-client` sets `ENDPOINT=https://bastion-dev.thoriva.com` and `MODULE=/Monolith`. [Chapter 8](08-aws-environment-and-edge.md) describes the hosts, and [Chapter 9](09-deploy-runbook-and-history.md) describes what is currently deployed.

## 6.3 Local development options

There are three ways to run Bastion code locally. bastion-support documents only the first; the other two are assembled from the sibling repositories.

| Option | What runs on your machine | Backend | Documented in | When to use |
|---|---|---|---|---|
| A. Client only against bastion-dev (default) | One Vite dev server for `packages/client` on port 5173, with hot reload | bastion-dev, via the Vite proxy for `/Monolith` | `docs/reference/LOCAL_DEVELOPMENT.md:9-21` | UI work, Cowork, App Studio front end. No local Java or Docker needed. |
| B. Client against another backend | The same Vite dev server | Any server named in `packages/client/.env.local` (`ENDPOINT=https://<server>`) | `docs/reference/LOCAL_DEVELOPMENT.md:51-58`, `bastion-client/README.md:21` | Testing against a colleague's server or a local backend |
| C. Full local stack | Vite client on 5173 plus a locally built `local-monolith` image and PostgreSQL in Docker Compose, with SEMOSS on 9090 | `http://localhost:9090` | Not in bastion-support. See `bastion-server/README.md:60-132`. | Backend (`bastion-server`/`bastion-engine`) changes that you must test before deploy |

**What option A runs.** It runs only the client package. Cowork renders inside the client (bastion-client#12), so the client dev server is all you need. `bastion-client` no longer has a standalone playground package (`docs/reference/LOCAL_DEVELOPMENT.md:15-19`). Commit `f191f6a` (2026-09-29) stopped the script starting playground on 5174. The 2026-11-12 refresh (`69257c2`) removed the leftover `PLAYGROUND=1` option. The Vite proxy comes from the shared `@semoss/config` helper. When both `MODULE` and `ENDPOINT` are set, it proxies `MODULE` (`/Monolith`) to `ENDPOINT` with `changeOrigin: true` and `secure: false`, and it adds WebSocket proxying because the client passes `proxy: { ws: true }` (`bastion-client/libs/config/src/create-vite-config.ts:139-160`, `bastion-client/packages/client/vite.config.ts:94-96`). The client's fixed port is `DEV_SERVER_PORTS.client = 5173` (`bastion-client/libs/config/src/vite.constants.ts:2-3`). Vite's `loadEnv` is called with the mode and the package directory (`bastion-client/libs/config/src/create-vite-config.ts:92`), which is why an untracked `.env.local` beside `.env` overrides `ENDPOINT`.

**What option C needs.** The bastion-server README lists JDK 21, Maven 3.9.x, Docker with Compose v2, Trivy, and free host ports 9090 and 5432. It builds an image named `local-monolith` with `local-docker-testing/createLocalDockerScript.sh`, then starts it with `docker compose -f semoss-with-postgres.yml up -d` and opens `http://localhost:9090/#/` (`bastion-server/README.md:62-108`). The README still tells you to clone upstream `SEMOSS/Semoss` and `SEMOSS/Monolith` from GitHub into folders named `Semoss` and `Monolith` (`bastion-server/README.md:73-90`). For Bastion code you would need `bastion-engine` and `bastion-server` in that layout. No Bastion document confirms how to do that, so check with the team before relying on it.

```mermaid
flowchart LR
    subgraph Laptop["Your machine"]
        B["Browser at localhost port 5173"]
        V["Vite dev server, packages/client, port 5173"]
        LM["Optional: local-monolith on 9090 with PostgreSQL 5432"]
    end
    subgraph AWS["AWS"]
        BD["bastion-dev.thoriva.com /Monolith"]
    end
    B -->|"page, assets, HMR"| V
    V -->|"Option A: /Monolith proxy to ENDPOINT in .env"| BD
    V -.->|"Option B or C: ENDPOINT in .env.local"| LM
```

## 6.4 Using `bastion-local.sh`

### 6.4.1 Purpose and usage

`bastion-local.sh` runs the Bastion client on your machine. It checks whether the dev server is up, starts it if it's down, and restarts or stops it on request. It uses bastion-dev as its backend, so you don't need a local SEMOSS server (`docs/reference/LOCAL_DEVELOPMENT.md:9-11`). The header comment states the usage (`support-scripts/bastion-local.sh:2-8`):

```sh
# from the bastion-support root
./support-scripts/bastion-local.sh            # start (default): start whatever is down, leave running servers alone
./support-scripts/bastion-local.sh status     # up or down, and whether the backend proxy works
./support-scripts/bastion-local.sh restart    # stop, then start
./support-scripts/bastion-local.sh stop
CLIENT=../.worktrees/client ./support-scripts/bastion-local.sh restart   # serve another checkout
```

Any other argument prints `Usage: … [start|restart|stop|status]` and exits with code 2 (`support-scripts/bastion-local.sh:92`).

### 6.4.2 Variables

| Variable | Default | Meaning | Evidence |
|---|---|---|---|
| `WORKSPACE` | Two directories above the script, which is the parent of `bastion-support` | Where sibling checkouts live | `support-scripts/bastion-local.sh:11` |
| `CLIENT` | `$WORKSPACE/bastion-client-shell` | The `bastion-client` checkout to serve, on whatever branch it is on | `support-scripts/bastion-local.sh:12`, `docs/reference/LOCAL_DEVELOPMENT.md:38` |
| `NODE_VERSION` | `24.18.0` | Node version passed to `fnm exec` when `fnm` is installed. `.nvmrc` pins 24 (the client's `.nvmrc` holds `24.4`). | `support-scripts/bastion-local.sh:13`, `bastion-client/.nvmrc` |
| `TMPDIR` | `/tmp` if unset | Base for the log directory | `support-scripts/bastion-local.sh:14` |
| `LOGS` | `${TMPDIR%/}/bastion-local` | Log directory. The client log is `client.log`. | `support-scripts/bastion-local.sh:15`, `docs/reference/LOCAL_DEVELOPMENT.md:34` |
| `SERVICES` (internal, not overridable) | `client:client:5173` | `name:package:port` list. Only the client is run. | `support-scripts/bastion-local.sh:17-19` |

### 6.4.3 What it does, by command

**Pre-flight checks, for every command.** The script stops if `$CLIENT/packages/client` is missing ("No bastion-client checkout at $CLIENT; set CLIENT.") or if `$CLIENT/node_modules` is missing ("Dependencies missing; run: (cd '$CLIENT' && pnpm install --frozen-lockfile)") (`support-scripts/bastion-local.sh:78-79`). These checks run before the command is read, so even `stop` and `status` fail without `node_modules`.

**`start` (the default) and `restart`:**

1. It picks Node. With `fnm` installed it uses `fnm exec --using=$NODE_VERSION -- node`. Otherwise `node -v` must start with `v24.`, or it exits with "Node 24 is required; install fnm or put Node 24 on PATH." (`support-scripts/bastion-local.sh:25-34`, `support-scripts/bastion-local.sh:84`).
2. It prints what it will serve: `Serving <branch or detached> @ <short sha> from <CLIENT>` (`support-scripts/bastion-local.sh:85`).
3. For `restart` only, it stops the client first (see `stop` below) (`support-scripts/bastion-local.sh:86`).
4. It starts the client (`support-scripts/bastion-local.sh:48-64`):
   - If `http://localhost:5173/` already answers, it prints `client: already running on http://localhost:5173` and does nothing else.
   - If something is listening on 5173 but not answering (a hung server), it stops that process first.
   - It creates the log directory, then runs Vite detached with `nohup`, from `packages/client`: `node node_modules/vite/bin/vite.js --configLoader runner --mode development --port 5173 --strictPort`, with output sent to `client.log`.
   - It polls the page every 0.5 s, up to 60 times (30 s). On success it prints `client: started on http://localhost:5173  (log: …/client.log)`. Otherwise it prints `client: failed to start; last lines of …` followed by the last 15 log lines, and returns 1.
5. It runs `status` (`support-scripts/bastion-local.sh:88`).

**`status`:** If the page doesn't answer, it prints `client: DOWN (port 5173)`. If the page answers, it calls `http://localhost:5173/Monolith/api/config` through the proxy (8 s timeout) and looks for `"setupRequired"` in the reply. The script's comment explains why: "The page loading proves little: the proxy to the backend is what breaks" (`support-scripts/bastion-local.sh:66-76`). `setupRequired` is a field that bastion-server's config endpoint always returns (`bastion-server/src/prerna/semoss/web/services/config/ServerConfigurationResource.java:284`), so finding it proves the proxy reached a Bastion server. The script then prints one of:
- `client: UP on http://localhost:5173, backend reachable`
- `client: UP on http://localhost:5173, but its backend proxy fails` followed by `Check ENDPOINT in …/packages/client/.env; override it in .env.local`

**`stop`:** It finds the processes listening on TCP 5173 with `lsof`. It sends them `kill` (SIGTERM), waits up to 10 s (20 × 0.5 s), and sends `kill -9` to any that remain. It prints `client: stopped`, or `client: not running` if nothing was listening (`support-scripts/bastion-local.sh:36-46`).

```mermaid
stateDiagram-v2
    state "DOWN: nothing on 5173" as Down
    state "HUNG: port bound, no HTTP answer" as Hung
    state "UP: page answers" as Up
    state "UP and backend reachable" as Healthy
    state "UP but backend proxy fails" as ProxyFail
    [*] --> Down
    Down --> Up: start launches Vite with nohup
    Hung --> Down: start or stop kills the listener
    Up --> Healthy: status finds setupRequired
    Up --> ProxyFail: status gets no setupRequired
    ProxyFail --> Up: fix ENDPOINT then restart
    Healthy --> Down: stop or restart
    Up --> Down: stop
```

### 6.4.4 Behaviour to know

- **Detached servers.** The servers run detached, so they keep running after you close the terminal or restart an agent session (`docs/reference/LOCAL_DEVELOPMENT.md:34`). Use `stop` to end them.
- **Working tree, not a build.** Vite serves the working tree, so a branch switch in the `CLIENT` checkout takes effect at once. Use `restart` if dependencies changed, after `pnpm install --frozen-lockfile` (`docs/reference/LOCAL_DEVELOPMENT.md:44`).
- **"Up" means any HTTP answer.** `is_up` runs `curl -s` without `-f`, so a 404 or 500 also counts as up. Only a connection failure or a 3 s timeout counts as down (`support-scripts/bastion-local.sh:23`).
- **Port ownership.** `stop` kills whatever listens on 5173, even if it is not the Bastion client, for example another Vite app (`support-scripts/bastion-local.sh:22`, `support-scripts/bastion-local.sh:38-44`).
- **Sign-in.** Sign in with your bastion-dev username and password (`docs/reference/LOCAL_DEVELOPMENT.md:21`). The local client talks to the real bastion-dev database, so anything you create locally is created on bastion-dev.
- **Platform.** The requirements are Node 24 plus `curl` and `lsof`, "both included with macOS" (`docs/reference/LOCAL_DEVELOPMENT.md:46-49`). The script assumes macOS or Linux. On the Windows workstation used for this chapter (Git Bash), `lsof` and `fnm` are absent and `node` is v22. In that setup, `start` would exit at the Node 24 check. If `lsof` is missing, `pids_on` silently returns nothing (`|| true`), so `stop` would report "not running" even while a server runs.

### 6.4.5 Failure modes

| Symptom or message | Cause | Fix |
|---|---|---|
| `No bastion-client checkout at <path>; set CLIENT.` | `CLIENT` default (`<workspace>/bastion-client-shell`) doesn't exist | `CLIENT=/path/to/bastion-client ./support-scripts/bastion-local.sh` |
| `Dependencies missing; run: (cd '<CLIENT>' && pnpm install --frozen-lockfile)` | No `node_modules` in the checkout | Run the printed command with pnpm 10.13.x |
| `Node 24 is required; install fnm or put Node 24 on PATH.` | No `fnm`, and `node -v` isn't 24.x | Install `fnm` (the script uses `NODE_VERSION`, 24.18.0 by default) or put Node 24 first on `PATH` |
| `client: failed to start; last lines of …/client.log:` | Vite crashed, the `fnm` version isn't installed, or the port is taken by a process `lsof` can't see | Read the 15 printed lines and the full log in `$TMPDIR/bastion-local/client.log` |
| `client: UP …, but its backend proxy fails` | `ENDPOINT` wrong or unreachable, bastion-dev down, or the reply has no `setupRequired` | Check `ENDPOINT` in `packages/client/.env`. Override it in `.env.local` and `restart`. Check bastion-dev in a browser ([Chapter 13](13-support-playbook.md)). |
| `client: already running …` but the page shows old code | Vite is serving a different `CLIENT` checkout | `restart` with the right `CLIENT`. The start banner shows branch and sha. |
| `stop` says `not running` but the page still loads | `lsof` missing or not permitted | Kill the Vite process by hand, then install `lsof` |
| Exit code 2 with `Usage:` | Unknown command | Use `start`, `restart`, `stop` or `status` |

## 6.5 Common local workflows

### 6.5.1 Client only, against bastion-dev

1. Clone `bastion-client` and `bastion-support` side by side (section 6.1.2).
2. In the client checkout, run `pnpm install --frozen-lockfile` (`docs/reference/LOCAL_DEVELOPMENT.md:44`).
3. From the `bastion-support` root, run `./support-scripts/bastion-local.sh` (set `CLIENT` if your checkout isn't `bastion-client-shell`).
4. Read the banner (`Serving main @ <sha> from …`) and the status line. You want `backend reachable`.
5. Open <http://localhost:5173/#/> and sign in with your bastion-dev username and password.
6. Edit code. Vite hot-reloads it.
7. When you finish, run `./support-scripts/bastion-local.sh stop`.

```mermaid
sequenceDiagram
    autonumber
    participant Dev as Developer shell
    participant Script as bastion-local.sh
    participant Vite as Vite on 5173
    participant BD as bastion-dev /Monolith
    Dev->>Script: start
    Script->>Script: check CLIENT and node_modules, pick Node 24
    Script->>Vite: nohup vite --mode development --port 5173 --strictPort
    loop every 0.5 s up to 30 s
        Script->>Vite: GET /
    end
    Script->>Vite: GET /Monolith/api/config
    Vite->>BD: proxied GET /Monolith/api/config
    BD-->>Vite: JSON including setupRequired
    Vite-->>Script: JSON
    Script-->>Dev: client UP, backend reachable
```

### 6.5.2 Running a branch, merge request or worktree

Point `CLIENT` at another checkout, for example a worktree made the way the deploy runbook makes one (`docs/reference/DEPLOYING_BASTION_DEV.md:59`):

```sh
git -C bastion-client-shell worktree add ../.worktrees/client --detach gitlab/main
(cd .worktrees/client && pnpm install --frozen-lockfile)
CLIENT=../.worktrees/client ./support-scripts/bastion-local.sh restart   # from bastion-support
```

`restart` is needed when a client is already running from another checkout, because `start` leaves a running server alone (`support-scripts/bastion-local.sh:50`).

### 6.5.3 Pointing the client at a different backend

Don't change the tracked `.env`. Add an override that Git ignores, then restart (`docs/reference/LOCAL_DEVELOPMENT.md:53-58`):

```sh
echo 'ENDPOINT=https://<server>' > <client checkout>/packages/client/.env.local
./support-scripts/bastion-local.sh restart
```

Remove `.env.local` to go back to bastion-dev. The `bastion-client` README gives the same advice (`bastion-client/README.md:21`).

### 6.5.4 Full local stack (backend changes)

This workflow isn't in bastion-support, so treat it as unverified for Bastion.

1. Build and start a local backend following `bastion-server/README.md:71-110`. That gives SEMOSS on `http://localhost:9090` with PostgreSQL, native registration enabled, and named Docker volumes.
2. Set `ENDPOINT=http://localhost:9090` in `packages/client/.env.local` and keep `MODULE=/Monolith`.
3. `./support-scripts/bastion-local.sh restart`, then check that `status` says `backend reachable`.
4. Register a local account on the local server. bastion-dev accounts don't exist there.
5. Stop with `bastion-local.sh stop`, then run `docker compose -f semoss-with-postgres.yml down` (add `-v` only if you want to delete the data) (`bastion-server/README.md:112-119`).

### 6.5.5 Other client packages

`DEV_SERVER_PORTS` also reserves 5176 (browser automation), 5177 (audit log), 5178 (Chrome extension) and 5179 (enterprise usage) (`bastion-client/libs/config/src/vite.constants.ts:2-8`). `bastion-local.sh` runs only `client:client:5173` (`support-scripts/bastion-local.sh:19`). Run the others with their own package scripts in `bastion-client`.

## 6.6 Gaps and drift found in this area

- The onboarding page is `pre-draft`, `precision: low` (`docs/DEVELOPER_ONBOARDING.md:1-5`). It doesn't list the repositories to clone, the workspace layout, or the `bastion-client-shell` directory name that the scripts assume (`support-scripts/bastion-local.sh:12`).
- `LOCAL_DEVELOPMENT.md` says the script "checks whether the dev server is up … and restarts or stops it". It runs one server, but the header comment and `stop_one`/`start_one` still say "servers" (`support-scripts/bastion-local.sh:2`). That is harmless wording left over from when the script also ran playground (commit `f191f6a`).
- Node pin wording differs. The onboarding page says `>=24.4.0 <25` (`docs/DEVELOPER_ONBOARDING.md:49`), the client `.nvmrc` holds `24.4`, and the script defaults `fnm` to `24.18.0` (`support-scripts/bastion-local.sh:13`). All satisfy the client's `engines.node` (`bastion-client/package.json:42-44`), but an `fnm` install without 24.18.0 fails the start.
- The script assumes macOS (`lsof`, `curl`) (`docs/reference/LOCAL_DEVELOPMENT.md:49`). There is no Windows guidance, and on Windows a missing `lsof` makes `stop` silently ineffective (`support-scripts/bastion-local.sh:22`).
- No documented full-local (backend) workflow exists in bastion-support. The sibling README still names the upstream GitHub repositories (`bastion-server/README.md:73-78`).
- The local client uses the live bastion-dev backend. Test data created locally lands on bastion-dev, and the documentation doesn't warn about this.

## 6.7 Related chapters

- [Chapter 8](08-aws-environment-and-edge.md): bastion-dev and SEMOSS hosts, access and credentials.
- [Chapter 9](09-deploy-runbook-and-history.md): what bastion-dev currently runs.
- [Chapter 10](10-script-reference.md): line-by-line reference for `bastion-local.sh`.
- [Chapter 12](12-design-system-and-guides.md): the Vibe Coding guide, including Bastion Desktop setup.
- [Chapter 13](13-support-playbook.md): symptom-to-fix index.
