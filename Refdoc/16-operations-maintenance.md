# 16 — Operations and Maintenance

This is the runbook for keeping Bastion healthy: health checks, logs, monitoring, backup and restore, upgrades, syncing with upstream SEMOSS, releases, routine checks and troubleshooting.

Sources: `bastion-server/src/prerna/semoss/web/services/config/HealthResource.java`, `DBLoader.java`, `bastion-engine/log4j2.xml`, `bastion-support/docs/reference/DEPLOYING_BASTION_DEV.md`, `AWS_DEPLOYMENT.md`, `FORK_STRATEGY.md`, `RELEASE_STRATEGY.md`, `setup-issue-tracking.sh`, `_working/analysis-*.md`.

## 1. Health checks

| Endpoint | Meaning | Use for |
| --- | --- | --- |
| `GET /Monolith/health/` | Always `{"status":"UP"}` while Tomcat serves the webapp | Liveness |
| `GET /Monolith/health/ready` | 200 `READY` after a fully successful startup (`startupComplete`), else 503 | Readiness, load balancer health check |
| `GET /Monolith/health/details` | UP/DOWN/DISABLED for localMaster, security, scheduler, userTracking, auditLogs, modelInferenceLogs, notification; 503 if any enabled one is DOWN | Alerting, diagnosis |
| `GET /Monolith/api/config` | Public config; scripts check for `"setupRequired"` | Deployment smoke test |

Health endpoints create no session and pass `StartUpSuccessFilter` even after a failed start (`HealthResource.java:42-131`).

## 2. Logs

| Log | Where |
| --- | --- |
| Tomcat stdout (startup, `STARTUP CHECK FAILED`, SEVERE) | `docker compose logs -f semoss` |
| Rolling file `semossLog.log` (250 MB per file, daily, up to 1000 files) | `${catalina.base}/logs` = `$TOMCAT_HOME/logs` in the container (not persisted on bastion-dev) |
| Server log lines in the database | `AuditLogs.SERVER_LOGS` (every `prerna` INFO line — fastest-growing table) |
| Audit events | `AuditLogs.AUDIT_LOGS`, `UserTrackingDatabase.USER_AUDIT_EVENTS` (if enabled) |
| Model calls | `ModelInferenceLogsDatabase` (`MESSAGE`, `ROOM`, `AGENT_RUN*`, `GUARDRAIL_HIT`) |
| Deploy history | `~/build/DEPLOYED.log` on bastion-dev |
| Edge | Caddy container logs |

Log messages are masked for secrets (`%maskMsg`). Logging context (MDC) includes the user and session for request threads.

## 3. Monitoring

Nothing is monitored today. Minimum recommendation:
- External uptime check on `/Monolith/health/ready` (and `/health/details` for DB status).
- Container restarts and OOM kills (`docker events`, `docker inspect --format '{{.State.OOMKilled}}' semoss`).
- Host disk usage (Docker images, volumes, Playwright cache, H2/Postgres growth) and memory.
- Growth of `SERVER_LOGS`, `AUDIT_LOGS`, `MESSAGE` (no retention exists).
- On AWS: CloudWatch agent or awslogs driver, alarms on 5xx and unhealthy targets ([15](15-deployment-dev-and-aws.md) §6).

## 4. Backup and restore

| Data | How to back up | Notes |
| --- | --- | --- |
| Postgres system DBs | `docker exec <postgres container> pg_dumpall -U <user> > dump.sql` | Name of the Postgres container/service differs between docs (`postgres` vs `db`); check `docker compose ps` |
| H2 system DBs (Notification, others in non-Postgres setups) | Stop the server and copy `*.mv.db`, or H2 `BACKUP TO` / `SCRIPT` online (`Unverified` procedure) | H2 2.x cannot read 1.x files and vice versa |
| SEMOSS home volumes (`db`, `project`, `model`, `vector`, `storage`, `function`, `guardrail`, `user`, `room`) | `docker run --rm -v <vol>:/v -v $PWD:/b alpine tar czf /b/<vol>.tgz -C /v .` | Volume names are prefixed (e.g. `semoss-with-postgres_*`) |
| Whole host | EBS snapshot (do this before every base-image move) | None scheduled today |
| Host-only config | Copy `~/build/{docker-compose.yml,Caddyfile,Dockerfile,.env,lib}` to secure storage | Until it is in git |

Restore rules:
- Restore the `db/` folder and the security database **together**. On a single node, engines and projects whose `.smss` is missing at boot have their security rows and permissions deleted ([08](08-data-model.md) §7.2-7.3).
- Schema migrations at startup are additive and one-way; rolling back an image does not undo them. Roll back data by restoring the backup taken before the upgrade.

## 5. Upgrades

| Component | How | Watch out for |
| --- | --- | --- |
| Upstream SEMOSS (engine, server) | Intake procedure §6 | Base image must move to the same upstream point |
| Base image / Java / Tomcat / Python | Comes with the upstream image; pick a digest from `quay.io/semoss/semoss[-dev]` and redeploy with `BASE_IMAGE` | Snapshot tags are pruned; image contents change nightly for `-latest` tags; schema migrations |
| JDK for builds | 21 (pom target) | Images run 25; keep code compatible with both |
| Engine/server dependencies | Edit `pom.xml`; server duplicates security pins from the engine | Cannot be deployed by the overlay — needs a full image |
| Python packages | `py/install_config/pyproject.toml` (uv) | Upstream images install upstream's pyproject; overlay cannot deliver package changes |
| Client dependencies | `pnpm update` within ranges; lockfile is protected (`AGENTS.md`) | Run all gates (`pnpm check`, `lint:types`, `lint:design`, `test`, `build`) |
| Node / pnpm | `package.json` `engines`, `packageManager`, `.nvmrc` | `.nvmrc` (24.4) and docs (24.18.0) disagree |
| Caddy / Postgres images | Change tag in host compose; `docker compose pull && up -d` | Postgres major upgrades need dump/restore |

There is no Bastion-owned image patch cadence: CVE fixes arrive only when someone moves `FROM` to a newer upstream image. Plan a monthly base-image move with a Trivy scan.

## 6. Syncing with upstream SEMOSS

Engine and server are tracking forks; the client is a hard fork (`FORK_STRATEGY.md:20-24`).

Engine / server intake (from `DEPLOYING_BASTION_DEV.md:166-175`):

```bash
# Git Bash; once: git remote add upstream https://github.com/SEMOSS/Semoss.git  (Monolith for the server)
git -C /c/Bastion/bastion-engine fetch upstream
git -C /c/Bastion/bastion-engine checkout -b merge/semoss-$(date +%F) origin/dev
git -C /c/Bastion/bastion-engine merge --no-ff upstream/dev      # or a release tag such as v6.1.0
# resolve conflicts, build and test: mvn clean install
git -C /c/Bastion/bastion-engine push origin HEAD
```

1. Never squash: the deploy script and `git log main..upstream` depend on upstream history being present.
2. Upstream commits are unsigned by Bastion users: a GitLab Owner temporarily disables "Reject unverified users" for the push.
3. Open and merge the MR into `dev`.
4. Do the same for the server (`SEMOSS/Monolith`).
5. Move the deploy base image to one built from the same upstream point; redeploy.
6. Update `bastion-support/docs/fork/FORK_STRATEGY.md` (upstream bases) and `BASTION_CHANGES_VS_V6.md` (delta list).

Client: port selected upstream changes from `sync/<ref>` branches; folded upstream packages (terminal, playground) must be ported by hand (`FORK_STRATEGY.md:58,68-77`).

## 7. Releases

Documented (`RELEASE_STRATEGY.md:11-52`): coordinated SemVer across repos, pre-alpha `0.1.0-alpha.0.N` → alpha → beta → final, `v`-prefixed tags. Current state: nothing has been tagged in any repo and all poms are `0.0.1-SNAPSHOT`. To cut the first release, at minimum: tag the four repos at a known-good deployed state, record the base image digest, and publish the client tarball for that tag (the client CI uses the tag as `VERSION`).

## 8. Routine maintenance checklist

| Frequency | Task |
| --- | --- |
| Every deploy | Snapshot/dump if the base image or schema changes; verify `/health/ready` and `/health/details`; check logs for SEVERE; record in `DEPLOYED.log` |
| Weekly | Check disk usage (`docker system df`, volumes); prune unused images; review `DEPLOYED.log` vs `main`/`dev` drift |
| Monthly | Move to a newer upstream base image after Trivy scan; review SSH/IP allowlists (`semoss-access.py list`); rotate operator keys |
| Monthly | Review growth of `SERVER_LOGS`, `AUDIT_LOGS`, `MESSAGE`; archive or purge per your retention policy (none exists in code) |
| Quarterly | Upstream intake; test restore from backup; review platform roles and admin users |
| As needed | Re-seed guardrails in new environments (`GUARDRAIL_SEEDING.md`); manage GitLab labels/boards (`setup-issue-tracking.sh`, `APPLY=1`) |

## 9. Troubleshooting playbook

| Symptom | Likely cause | Action |
| --- | --- | --- |
| All pages redirect to `/startUpFail/`; `/health/ready` 503 | A required system DB failed (`STARTUP CHECK FAILED`) | Check DB connectivity/credentials; an enabled DB flag without its smss (e.g. `NOTIFICATION_DATABASE_ENABLED` without `Notification.smss`); `/health/details` shows which |
| Redirect to `/setAdmin/`, `setupRequired: true` | No users | Create the first admin (`createInitialAdmin`, `SMSS_INITIAL_ADMIN`) |
| `NoSuchMethodError` / `NoClassDefFoundError` after deploy | Overlay class incompatible with the base image | Roll back; run `check-overlay-api.sh`; avoid changed signatures and new anonymous classes, or move the base image |
| Hundreds of compile errors during deploy | Source ahead of base image | Set `BASE_IMAGE` to a matching snapshot or pin refs |
| Empty overlay ("nothing to deploy") | `UPSTREAM_REF` resolves to Bastion's own branch | Add the `upstream` remote and pass `UPSTREAM_REF=upstream/dev` ([15](15-deployment-dev-and-aws.md) §3.2) |
| Container restart loop | OOM, bad config, port conflict | `docker inspect` (OOMKilled), `docker compose logs`, raise memory, set heap |
| Engines or apps missing after restart | `.smss` files missing on the `db`/`project` volume (single node deletes their security rows) | Restore `db/` + security DB together |
| New platform projects missing after an image upgrade | Named `project` volume hides the image's copy | Copy new `platform__*` projects into the volume (the deploy script does this) |
| 403 on POST | Missing CSRF token | Fetch `/api/config/fetchCsrf` first; check client `config.csrf` |
| 401 JSON on `/api/model/openai/*` | Missing/invalid access key | Use `Authorization: Bearer accessKey:secretKey` |
| Office file save fails | Tomcat `maxPostSize` | Set `SEMOSS_MAX_POST_SIZE` (with `runCS.sh`) |
| Model calls return 429/503 | Model usage limits | Check `/auth/admin/modelUsage/*` and the user's limits |
| Agent run stuck | Run lease, Redis unavailable, harness CLI missing | Check `AGENT_RUN_*` settings, Redis, `CFG_CLAUDE_CLI_PATH`/`GITHUB_COPILOT_CLI_PATH` |
| Browser automation / PDF export fails on UBI/AL2023/CUDA images | No Playwright system deps there | Use an Ubuntu image |
| Source files (`*.md`, `*.ts`) downloadable from the site | SemossWeb contains the client repo tree | Edge deny-list or ship only `dist` ([15](15-deployment-dev-and-aws.md) §5.2) |
| Slow first start after recreate | Playwright browsers (~1.5 GB) re-download; chroot template | Expected; persist caches if needed |
