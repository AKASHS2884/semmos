# Stream D (scripts, pipeline) - Q&A and gaps
## Q&A
1. Does merging deploy? No; operator runs deploy-bastion-dev.sh (`DEPLOYING_BASTION_DEV.md:25`, `:194`).
2. Which Java is deployed? `git merge-base origin/dev <ref>`, then A/M/R `src/*.java` between base and ref, exported with git archive from the ref (`deploy-bastion-dev.sh:60-68`).
3. Why compile in a throwaway container? Pristine base-image classpath; the running container carries earlier overlays/old image (`:127-135`).
4. What does check-overlay-api.sh compare? javap of image vs Bastion copy, generics stripped (erased signatures), `comm -23`; blocks only if the member name appears in bytes of a kept image class (`check-overlay-api.sh:30-70`).
5. Why only members still referred to? Image shades AWS SDK (shaded.software.amazon), overlay compiles against unshaded SDK (`check-overlay-api.sh:14-18`).
6. "base image's copies ... aren't the upstream versions Bastion changed"? Image newer than merge base; rebase onto image copy or move FROM (`deploy-bastion-dev.sh:150-161`).
7. Why write project/ into the container? /opt/semosshome/project is a persistent volume hiding the image copy (`:194-203`).
8. How are notifications enabled? Seed db/Notification.smss once, then RUN line adds NOTIFICATION_DATABASE_ENABLED true to RDF_Map.prop (`:164-175`).
9. Roll back? Printed command; last three deployments only (`:216-221`, `:242-246`).
10. Why turbo --force? Shared cache across worktrees shipped a stale dist on 2026-09-30 (`:99-106`).
11. Why check <title>Bastion</title>? Stale semoss-ui clone shares remote and package name (`:107-109`).
12. Why can't dev deploy? 2026-11-17 upstream merge -> 583 errors vs 6.0.0; BASE_IMAGE nightly or pin refs.
13. SSH timeout? `./support-scripts/bastion-dev-ssh-access.sh` (grant first, then SSH check) (`bastion-dev-ssh-access.sh:14-31`).
14. How does semoss-access.py know whose rule? Description `semoss-access: name1; name2`, case-insensitive; unnamed rules adopted on add, never revoked (`semoss-access.py:29`, `:58-87`, `:146-147`).
15. Which AWS calls? describe-security-groups, authorize-security-group-ingress, update-security-group-rule-descriptions-ingress, revoke-security-group-ingress; profile aws-code-deploy, us-east-1 (`semoss-access.py:90-128`).
16. Local dev backend? Vite proxies /Monolith to ENDPOINT in packages/client/.env (bastion-dev); status checks setupRequired (`bastion-local.sh:66-76`, `LOCAL_DEVELOPMENT.md:21`).
17. setup-issue-tracking.sh safe? Dry run unless APPLY=1; idempotent (`setup-issue-tracking.sh:6-7`, `:19-21`).
18. analytics_demo load? psql in postgres:18 container on bastion-dev; admin creates role, DB, PostGIS (schema postgis), reconnects as analytics_demo (`analytics-demo.sql:3-4`, `:14-38`).
19. Reproducible? Only within a month: setseed(0.42) but dates from current_date (`analytics-demo.sql:39-46`).
## Gaps
- `docker build ... && docker compose up -d` (`deploy-bastion-dev.sh:207`): failed build doesn't trip set -e; script still logs DEPLOYED.log, prunes, tags; bundle check only catches it if the client changed -> failed server-only build can report success.
- Project volume (`:203`) and smss (`:168-169`) written before docker build; failed build leaves old server with new project files; rollback doesn't remove added files/smss.
- Server check only greps setupRequired (`:232`); doesn't verify commit; DEPLOYED.log records intent.
- Java renames slip through (no --no-renames `:63`, `:65` vs `:77`).
- Non-Java files under src/ silently not deployed (`:65`).
- Prune covers all *.bak-* incl. hand Caddyfile backups (`:219-221`).
- No lock; concurrent deploys share fixed /tmp paths (`:117-118`, `:131`).
- Likely macOS-only: tar --no-fflags (bsdtar), shasum (`:88`, `:114-116`) (inferred).
- Defaults vs C:\Bastion clones mismatch (`:18-24`).
- Edge cases: zero Java changes -> missing $STAGE/java/src for tar (`:114`) and javap read none (`check-overlay-api.sh:43`); first-ever run fails cp -a classes/dist/src (`:183`).
- check-overlay-api.sh blind spots: declared members only (not inherited); leftover type-variable names, throws/modifier differences -> false positives; caller search only prerna/* in semoss-*.jar + WEB-INF/classes; unzip failures swallowed (`:50`).
- Runbook drift: "three lines" (`DEPLOYING_BASTION_DEV.md:106`) vs two; tools list omits fnm, shasum (`:39`); variables table omits HOST_SSH, KEY, URL, NODE_BIN, WORKSPACE (`:45-54`); "last run 2026-11-12" stale.
- README drift: type::/priority:: claim (`support-scripts/README.md:15`); check-overlay description omits "still referred to" filter (`:34-36`).
- setup-issue-tracking.sh no pagination.
- bastion-local.sh: NODE_VERSION default 24.18.0 (`:13`) vs bastion-client/.nvmrc 24.4; failure only in background log; stop kills whatever listens on 5173 (`:41-44`); needs lsof; status_one builds .env path from $name not $pkg (`:74`) latent bug.
- bastion-dev-ssh-access.sh: GROUP_ID hard-coded (`:14`); Windows DOMAIN\user fails NAME_RE (`semoss-access.py:34`); needs executable semoss-access.py and python3.
- semoss-access.py: description without prefix parsed as names and rewritten on adopt (`:58-60`); no lock (`README.md:91-92`).
- analytics-demo.sql: customers.region_id NOT NULL from ST_Intersects could abort load (`:240-256`); monthly_kpis divides without nullif (`:402-403`); DEMO_PW/PGPASSWORD visible via docker inspect during load (`:4`).
