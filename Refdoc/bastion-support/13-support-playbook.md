# 13. Support Playbook

This chapter is the quick-answer layer of the knowledge base. Each entry points to the chapter with the full explanation and to the source file it rests on.

## 13.1 Routine operations

| Task | How | Where explained |
|---|---|---|
| See what is live on bastion-dev, without signing in | `curl -s https://bastion-dev.thoriva.com/Monolith/api/config \| grep -o '"setupRequired":[a-z]*'` (Bastion's server only), and `curl -s https://bastion-dev.thoriva.com/packages/client/dist/index.html \| grep -o 'assets/index-[^"]*\.js'` (client bundle) | 8.1, 9.6 (`docs/reference/AWS_DEPLOYMENT.md:58-64`) |
| See which SHAs are deployed | `ssh -i ~/.ssh/semoss-validate.pem ec2-user@184.194.161.26 'tail -3 ~/build/DEPLOYED.log'` | 9.4 |
| Regain SSH after your IP changes | `./support-scripts/bastion-dev-ssh-access.sh` | 8.11, 10.4 |
| Give someone HTTPS access to semoss.thoriva.com | `./support-scripts/semoss-access.py add "<name>" <ipv4>` | 8.11, 10.5 |
| List current allowlist rules | `./support-scripts/semoss-access.py list` (add `SEMOSS_PORT=22` for SSH rules) | 10.5 |
| Deploy merged code | `deploy-bastion-dev.sh` with the overrides in 13.4 | 7, 9.5, 10.2 |
| Roll back the last deploy | Run the rollback command the script printed. If it didn't print one, find the timestamp with `ls -d ~/build/*.bak-*` | 9.7, 7 (Rollback) |
| Container state and logs | `cd ~/build && docker compose ps`, `docker compose logs -f semoss` | 8.10 |
| Restart only the server | `docker compose restart semoss` | 8.10 |
| Change a Caddy rule safely | Back up, edit in place, `docker exec caddy caddy validate …`, then `caddy reload …` | 8.10, 8.16 |
| Stop or start both EC2 instances | `aws ec2 stop-instances` or `start-instances --profile aws-code-deploy --region us-east-1 --instance-ids …` | 8.10 |
| Run the client locally | `./support-scripts/bastion-local.sh start`, then `status`, `restart` or `stop` | 6.4, 10.6 |
| Seed test guardrails | Follow `docs/reference/GUARDRAIL_SEEDING.md`, after reading the drift notes in 11.5 | 11.2 |
| Rebuild the analytics demo database | The command in the header of `support-scripts/analytics-demo.sql`, run on bastion-dev. It drops and recreates the database | 11.4, 10.8 |
| Set up GitLab labels and boards | `./support-scripts/setup-issue-tracking.sh` (dry run), then `APPLY=1 …` | 3.9, 10.7 |
| Record a deployment | Add an entry to `docs/reference/DEPLOYING_BASTION_DEV.md` (section "Deployment record") through an MR | 9.12 |

## 13.2 "Something is wrong on bastion-dev": first response

```mermaid
flowchart TD
  S["Report: bastion-dev is broken"] --> A{"Does /Monolith/api/config answer?"}
  A -- "No" --> B{"Did a deploy just run?"}
  B -- "Yes" --> C["docker compose logs semoss. If the cause is not obvious, run the printed rollback"]
  B -- "No" --> D["docker compose ps. Restart semoss. Check disk with docker system df"]
  A -- "Yes" --> E{"Does setupRequired appear?"}
  E -- "No" --> F["Upstream server is answering. The Bastion overlay image was not built or not used"]
  E -- "Yes" --> G{"Is the bundle name the expected one?"}
  G -- "No" --> H["Stale index.html in Caddy or the browser, or the image did not rebuild. Check docker images semoss:validate"]
  G -- "Yes" --> I{"What is failing?"}
  I -- "Every app returns 403" --> J["PORTAL_ORIGIN set with a server older than f97db5b8"]
  I -- "Agents fail with NoSuchMethodError" --> K["An overlaid upstream class replaced a newer one. Roll back"]
  I -- "No notifications" --> L["Check notificationEnabled in /api/config and the Notification smss in the db volume"]
  I -- "Other feature" --> M["Find the change in the deployment record, then check the server log for SEVERE"]
```

## 13.3 Symptom index

### Access

| Symptom | Cause | Fix | Ref |
|---|---|---|---|
| SSH to bastion-dev times out | Your public IPv4 changed. Port 22 only accepts named `/32` rules | `bastion-dev-ssh-access.sh` | 8.11, 10.4 |
| `bastion-dev-ssh-access.sh` rejects your name | The `whoami` value, for example Windows `DOMAIN\user`, fails the name pattern | Set `BASTION_SSH_NAME=<simple name>` | 10.4, 10.5 |
| AWS CLI asks for MFA, or the profile is not found | Old `aws-code-deploy-mfa` or `nexus-*` profiles | Use `aws-code-deploy`, or set `SEMOSS_AWS_PROFILE` | 8.11 |
| A new person can't open semoss.thoriva.com | It admits only allowlisted IPv4 addresses | Their lead adds them with `semoss-access.py add` | 6.2, 10.5 |
| A user sees a resource in the catalog but can't use it | It is `DISCOVERABLE`, not `GLOBAL` | The user requests access, and an EDIT or OWNER user approves | 4.4 |
| Sharing an agent or model router returns 403 | Bastion also shares its dependencies, which needs EDIT on the project | Grant EDIT or share the dependencies first | 4.4, 5.6 |
| A CODE app is missing from the Apps catalog | In Bastion it appears only after the owner publishes it | Publish the app | 4.4 |

### Deployment

| Symptom (as printed or seen) | Cause | Fix | Ref |
|---|---|---|---|
| `… is behind origin/main. Run the script from an up-to-date checkout.` | The bastion-support checkout is stale | `git pull` in bastion-support | 10.2 |
| `Client checkout is not at …` or `has uncommitted changes` | The client working tree is not the deploy ref | Use a dedicated detached worktree at the ref | 9.3 |
| `gitlab/dev` or `gitlab/main` does not resolve | The C:\Bastion clones use `origin` for GitLab | Override `ENGINE_REF`, `SERVER_REF` and `CLIENT_REF` (13.4) | 5.7, 9.3 |
| The overlay is empty, or nothing Bastion-specific deploys | `UPSTREAM_REF` points at the same remote as the refs, so the merge base equals the ref | Add an `upstream` remote and set `UPSTREAM_REF=upstream/dev` | 5.7 |
| `javac` errors on upstream classes such as `InternalUtility` (583 errors) | `dev` contains upstream code newer than the base image (since 2026-11-17) | Move `BASE_IMAGE` to the 2026-11-17 nightly, or pin `ENGINE_REF=9e659bcab3 SERVER_REF=1f818202`, or deploy the client only | 9.10 |
| `javac` errors on every import | Empty classpath from a stale script with the wrong Tomcat path | Pull bastion-support | 9.8 |
| `Deleted upstream sources can't be removed` | Bastion deleted an upstream class | Needs a rebuilt WAR or base image | 7 (overlay limits) |
| `…lack members the base image still uses` | A Bastion edit to an upstream class would remove members the image still calls | Put the change in a new class, or move `FROM` | 10.3 |
| `The base image's copies of these engine files aren't the upstream versions Bastion changed` | The image is newer than Bastion's merge base | Rebase onto the image's copy, or move `FROM` | 10.2 |
| `cannot lock ref …` in preflight | Inconsistent remote-tracking refs | `git update-ref -d <ref>` on each named ref, fetch again | 9.8 |
| `Node 24 not found` | fnm or Node 24 missing | `fnm install 24` or set `NODE_BIN` | 10.2 |
| `tar` rejects `--no-fflags` (Git Bash on Windows) | The script expects macOS bsdtar | Run from macOS or Linux with bsdtar, or WSL with bsdtar installed | 9.3, 14 |
| `Server did not come back within 5 minutes` | Tomcat failed to start | `docker compose logs semoss`, then roll back | 9.8 |
| `Live bundle …, expected …` | Cached `index.html`, or the image did not rebuild | Check Caddy cache rules and `docker images semoss:validate` | 9.8 |
| The deploy reports success but the server didn't change | A failed `docker build` is not caught by `set -e`; only a client bundle mismatch would show it | Check `docker images semoss:validate` creation time and the build output | 10.2, 14 |
| The rollback command was not printed | The script failed in its last steps | `ls -d ~/build/*.bak-*` and build the rollback from the newest set | 9.7 |

### Runtime

| Symptom | Cause | Fix | Ref |
|---|---|---|---|
| Every app portal returns 403 | `PORTAL_ORIGIN` is set but the server ref predates `f97db5b8` | Deploy a newer server, or remove the `PORTAL_ORIGIN` line from `~/build/Dockerfile` and redeploy | 9.8, 9.12 |
| Every agent fails with `NoSuchMethodError` | An older copy of an upstream class replaced the image's copy (2026-09-25) | Roll back. Keep upstream classes unmodified | 9.12, 10.3 |
| The notification bell is empty after a base-image move | H2 1.x files are refused by 6.0.0, and notifications don't migrate | Expected. The file was renamed `.h2v1` | 9.12 |
| A source file such as `.md`, `.ts` or `.json` is served from the site | Edge rule missing or reverted | Re-apply the Caddy deny rule | 8.16 |
| A blank Cowork frame after a deploy | A cached `index.html` points at removed hashed assets | Caddy `no-cache` rule for `/packages/*/dist/` | 8.16 |
| Startup log shows `ESAPI … FileNotFoundException`, `JenaXMLInput`, `ERROR_REPORT_VALVE_ENABLED`, `DEFAULT_INSIGHT_CACHE_CRON` | Known harmless messages | Ignore | 9.6 |

### Local development

| Symptom | Cause | Fix | Ref |
|---|---|---|---|
| `status` says the backend proxy fails | Wrong `ENDPOINT` in `packages/client/.env` | Override in an untracked `.env.local`, then `restart` | 6.4 |
| `start` exits at the Node check | No fnm or Node 24 (Node 22 on this workstation) | Install fnm and Node 24, or set the Node path | 6.4, 10.6 |
| `stop` does nothing | `lsof` is missing, and the error is swallowed | Install `lsof`, or stop the process on 5173 by hand | 10.6 |
| `stop` killed another program | It kills whatever listens on port 5173 | Keep 5173 free for Bastion | 10.6 |
| Local testing changed real data | The local client talks to bastion-dev's real backend | Use test accounts and test resources | 6.5 |

### Guardrails, apps and demo data

| Symptom | Cause | Fix | Ref |
|---|---|---|---|
| A Local Python guardrail never fires | `FUNCTION_PARAMETERS` uses `name`, `type` or `description` | Use `parameterName`, `parameterType` and `parameterDescription` | 11.2 |
| The Local Python engine fails to run | `sample_guardrail.py` was not uploaded to the engine's Files tab | Upload it | 11.2 |
| Guardrail settings from the doc have no effect | Keys changed in engine `dev` after 2026-11-17 (`HF_MODEL_NAME` became `MODEL_NAME`, `FAIL_OPEN` became `JUDGE_ERROR_VERDICT`) | Use the keys of the deployed engine build | 11.5 |
| Users don't see app changes | Run app updates only the preview | Compile and publish | 12.5 |
| `Nothing to publish — run the app first` | The app has never been built | Run app, then publish | 12.5 |
| The desktop model is missing in the Assistant | Not in Resources, the CLI is not signed in, or the CLI status is cached | Add it, sign in, reload | 12.5 |
| The demo data changed after a rerun | The SQL drops and recreates the database, and dates follow `current_date` | Expected | 11.4 |

### Issue tracking

| Symptom | Cause | Fix | Ref |
|---|---|---|---|
| The Triage board step fails | The `priority::` labels don't exist; the script doesn't create them | Create `priority::high`, `medium` and `low` first | 3.9, 10.7 |
| Only some engine issues were relabelled | No pagination: the script handles the first 100 results only | Rerun, or relabel the rest by hand | 10.7 |
| The Bug and Feature templates show up in every project | Intended: bastion-support is the group's template project | None | 3.7 |

## 13.4 Running the deploy from the C:\Bastion clones

The script assumes upstream folder names and remote names. In `C:\Bastion` all of them need overriding:

```sh
# once per clone: add the upstream remotes (GitHub SEMOSS)
git -C /c/Bastion/bastion-engine remote add upstream https://github.com/SEMOSS/Semoss.git
git -C /c/Bastion/bastion-server remote add upstream https://github.com/SEMOSS/Monolith.git
git -C /c/Bastion/bastion-engine fetch upstream && git -C /c/Bastion/bastion-server fetch upstream

# a clean client checkout at the deploy ref
git -C /c/Bastion/bastion-client worktree add ../.worktrees/client --detach origin/main

# deploy, from bastion-support, on macOS/Linux or a WSL with bsdtar, fnm and Node 24
ENGINE=/c/Bastion/bastion-engine SERVER=/c/Bastion/bastion-server CLIENT=/c/Bastion/.worktrees/client \
ENGINE_REF=origin/dev SERVER_REF=origin/dev CLIENT_REF=origin/main UPSTREAM_REF=upstream/dev \
./support-scripts/deploy-bastion-dev.sh
```

Until the base image moves, add `ENGINE_REF=9e659bcab3 SERVER_REF=1f818202`, or follow the base-image procedure in 9.9 (see 9.10).

## 13.5 Questions and answers

### About the repository

- **What is bastion-support?** The repository that documents and operates Bastion: required reading, fork and release rules, the AWS reference, the deploy runbook and record, operator scripts and issue templates. It has no product code (ch. 1).
- **What should a new person read first?** `docs/README.md`, in its order: terminology, metadata, the SEMOSS overview, access control, vision, roadmap, the fork, branch and release strategies, the style guide, then the engineering list (3.5).
- **Which docs are approved?** Only `TERMINOLOGY.md` and `SEMOSS_ACCESS_CONTROL.md` are `accepted`. The rest are draft, proposed, pre-draft or superseded (3.11).
- **What does `agent_readable: false` mean?** An AI agent must not treat the doc as ground truth. It applies to `PRODUCT_VISION.md` and `SPEC_DRIVEN_DEVELOPMENT.md` (3.4).
- **What commit format is required?** Conventional Commits, `<type>[scope][!]: <description>` (`AGENTS.md`). 66 of the 71 non-merge commits follow it (3.6).
- **Is spec-driven development (OpenSpec) used?** No. The pilot was discontinued on 2026-09-21 (3.8).
- **Where do bugs and features go?** Bugs go to the repo that owns the code, or to bastion-support if you're unsure. Features always go to bastion-support (3.7).

### About the fork and releases

- **Why are the client and the server or engine forked differently?** The client is a hard fork, where Bastion differentiates. The server and engine are tracking forks, which keeps taking upstream changes cheap (5.1).
- **Which branch do I merge into?** `dev` for engine and server, `main` for the client (5.3).
- **Why must upstream syncs be merge commits?** The deploy finds Bastion's files by diffing against the merge base with upstream. A squash keeps the old merge base, so upstream changes would be overlaid as if they were Bastion's (5.4, 7).
- **Why is my push of an upstream merge rejected?** GitLab's **Reject unverified users** push rule. An Owner turns it off for the push, and should turn it back on afterwards (5.4).
- **What upstream point are we on?** Engine upstream `dev` `8a0563bd62` and server `1f0d70a3`, merged on 2026-11-17. bastion-dev still runs SEMOSS 6.0.0 with engine `9e659bcab3` and server `1f818202` (5.2, 9.10).
- **Has any Bastion release been tagged?** No. No repository has tags, and the visible version is upstream's 6.0.0 (5.5).
- **Where is the list of Bastion's server and engine changes?** `docs/reference/BASTION_CHANGES_VS_V6.md`. It describes what bastion-dev runs, but parts are stale for `dev` after the 2026-11-17 merge (5.6, 14).

### About build and deployment

- **Does merging an MR deploy it?** No. An operator runs `deploy-bastion-dev.sh`; there is no CI/CD (7, 9.11).
- **What actually runs on bastion-dev?** The upstream image `quay.io/semoss/semoss:6.0.0-ubuntu22`, pinned by digest, with Bastion's compiled classes, engine `py/`, `meta/` and `project/` files, and the client bundle layered on top as `semoss:validate` (7, 8.7).
- **How does the script decide what Bastion's code is?** Added, modified and renamed files between `git merge-base <upstream> <ref>` and the ref, exported with `git archive` from the ref, never from the working tree (7, 10.2).
- **Why compile in a throwaway container?** So the classpath is the pristine base image's, not the running container's, which carries earlier overlays (10.2).
- **What does `check-overlay-api.sh` protect against?** `NoSuchMethodError` at runtime. It compares `javap` member lists of the image's and Bastion's copies of each overlaid class, using erased signatures, and blocks only on members the image still refers to (10.3).
- **When does a deploy start changing the server?** At step 7, when it seeds the Notification smss. Steps 1 to 6 only write to `/tmp`, so failures there change nothing (9.5).
- **How long is the downtime?** About a minute while Tomcat restarts, in step 9 (9.5).
- **What can't be deployed by overlay?** Deleted or renamed upstream files, `pom.xml` dependency changes, resources and non-Java files under `src/`, Python packages, and `web.xml` changes (7, 9.11).
- **Why `turbo --force` and the `<title>Bastion</title>` check?** A shared Turbo cache shipped a stale `dist` on 2026-09-30, and a stale `semoss-ui` clone was deployed once on 2026-09-23 (10.2).
- **How many backups are kept?** The last three deployments' sets of every `*.bak-*` kind, including hand-made `Caddyfile.bak-*` files (10.2, 14).
- **How do I move the base image?** Find the image's upstream commits, merge exactly those with merge commits, back up with `semoss` stopped (snapshot, `pg_dumpall`, volume tars), then deploy with `BASE_IMAGE=<image>` (9.9).

### About AWS

- **What is bastion-dev on AWS?** Instance `i-03c26184b8326941b`, a `t4g.large` (arm64) in `us-east-1a`, with Elastic IP `184.194.161.26` and security group `sg-08df8632edaf1837d`. It has a 50 GiB unencrypted gp3 root volume, IMDSv2 and no instance profile (8.3).
- **How does a request flow?** Browser, then Caddy `:443` (Let's Encrypt TLS, edge rules), then `semoss` Tomcat `:8080`, then PostgreSQL `:5432` (8.4).
- **Where does data live?** In named volumes prefixed `semoss-with-postgres_` (users, rooms, projects, `db`, Postgres, Caddy certificates). `docker compose down -v` deletes them all (8.8).
- **Which credentials are used?** The IAM user and profile `aws-code-deploy`, without MFA since 2026-11-02 (8.11).
- **What does edge hardening block?** Repository files (`*.md`, `*.json`, `*.yaml`, `*.yml`, `*.ts`, `*.tsx`) outside `/Monolith/*`, `/libs/*` and `/SemossWeb/libs/*`, plus `CODEOWNERS` and `artifact.zip`. It's a deny-list, because an allow-list broke the client (8.16).

### About local development, guardrails, design and the guide

- **Do I need a local SEMOSS server?** No. `bastion-local.sh` runs the client on port 5173 and proxies `/Monolith` to bastion-dev (6.3).
- **Where are the local logs?** `$TMPDIR/bastion-local/client.log` (6.4).
- **What must a Python guardrail return?** A dict with `pass`, and optionally `returnPrompt` and `fullDetails` (11.3).
- **Which colour values are authoritative?** The shipped values are in bastion-client (`DESIGN.md`, `libs/ui/src/styles/globals.css`). The support style guide is only `proposed` and differs in places (12.7).
- **Who is the vibe-coding guide for?** Users who build apps with the Assistant on the web and in Bastion Desktop. It covers rounds, app files, publishing and hosting (12.5).

## 13.6 Who to ask

| Area | Person (from history) |
|---|---|
| AWS, deploy script, runbook, overlay checks, SSH and security groups, demo database, issue tracking, guide | Ragesh Kizhakeyil |
| Product vision, roadmap, release strategy, design system, documentation structure, access control | Matt Keating |
| Taking upstream changes (2026-11-17 merges) | Maher Khalil (named in `docs/reference/DEPLOYING_BASTION_DEV.md`) |
| GitLab push rules (turning off Reject unverified users) | A GitLab Owner of `bastion-engine` and `bastion-server` |
