# 14. Gaps, Risks and Open Questions

This chapter collects what the analysis found to be out of date, fragile, risky or undecided. Severity is a support judgement: **High** can break bastion-dev or lose data, **Medium** misleads an operator or weakens a safety check, **Low** is a cosmetic or documentation fault. Items marked *inferred* come from reading the code, not from a documented incident.

## 14.1 Summary

```mermaid
flowchart LR
  subgraph H["High"]
    H1["Failed docker build reported as success"]
    H2["dev cannot deploy on the 6.0.0 base"]
    H3["No scheduled backups, unencrypted volumes"]
    H4["Script defaults do not match the local clones"]
  end
  subgraph M["Medium"]
    M1["Runbook and README drift from the script"]
    M2["Guardrail and change docs stale for dev"]
    M3["Overlay check blind spots"]
    M4["Pruning deletes hand-made backups"]
    M5["Branch rules not enforced"]
  end
  subgraph L["Low"]
    L1["Hard-wrapped Markdown"]
    L2["Placeholder product docs"]
    L3["Design token drift"]
  end
```

## 14.2 Deployment script (`support-scripts/deploy-bastion-dev.sh`)

| # | Finding | Severity | Evidence |
|---|---|---|---|
| D1 | `docker build -q -t semoss:validate . >/dev/null && docker compose up -d` does not trip `set -e` when the build fails. The script then writes `DEPLOYED.log`, prunes backups and tags the base. Only a client bundle mismatch would reveal it, so a failed server-only deploy can report success. | High (inferred) | `deploy-bastion-dev.sh:207`, `:229-237` |
| D2 | The project volume (`:203`) and the Notification smss (`:168-169`) are written before `docker build`. A failed build leaves the old server running with new `project/` files, and the rollback doesn't remove added files. | Medium | `deploy-bastion-dev.sh:164-207` |
| D3 | `DEPLOYED.log` is written before the health wait, so it records intent, not verified state. The server check only looks for `setupRequired` and doesn't check the deployed commit. | Medium | `:210-213`, `:229-237` |
| D4 | The rollback command is printed only at the very end. If the script fails in the last steps, the operator must reconstruct it from `ls -d ~/build/*.bak-*`. | Medium | `:242-246` |
| D5 | Java collection doesn't use `--no-renames`, unlike engine files. A renamed upstream Java class slips past the deleted-file check, and the old class stays in the image. | Medium (inferred) | `:63-65` vs `:77` |
| D6 | Non-Java files under `src/` are silently not deployed. | Medium | `:65` |
| D7 | Pruning keeps the newest three of every `*.bak-*` kind, including hand-made `Caddyfile.bak-*`. That can delete the pre-rule Caddyfile which `EDGE_HARDENING.md` names for rollback. | Medium (inferred) | `:219-221`, `docs/reference/EDGE_HARDENING.md:108` |
| D8 | There is no lock, and concurrent deploys share fixed `/tmp` paths on the host. | Low | `:117-118`, `:131` |
| D9 | The script needs macOS tooling: `tar --no-fflags` (bsdtar), `shasum` and fnm. On this Windows workstation Git Bash tar rejects `--no-fflags`, and there is no fnm and only Node 22. | High for Windows operators | `:88`, `:96-97`, `:114-116` |
| D10 | The defaults assume folders `Semoss`, `Monolith` and `bastion-client-shell`, with remotes `gitlab` (Bastion) and `origin` (upstream). The C:\Bastion clones are `bastion-*` with `origin` as GitLab and no upstream remote. Setting `ENGINE_REF=origin/dev` while leaving `UPSTREAM_REF=origin/dev` gives an empty overlay. | High | `:17-24`, chapter 5.7 |
| D11 | Edge cases: a deploy with zero Java changes fails (no `java/src` to tar, and `javap read none`). A first-ever run fails at `cp -a classes dist src`. | Low | `:114`, `:183`, `check-overlay-api.sh:43` |
| D12 | The header comment says sources compile "inside the running container", but the code uses a throwaway base-image container. | Low | `:6-7` vs `:127-135` |

## 14.3 Overlay check (`support-scripts/check-overlay-api.sh`)

| # | Finding | Severity | Evidence |
|---|---|---|---|
| O1 | It compares declared members only, so inherited members lost through a superclass change aren't seen. | Medium | `check-overlay-api.sh:30-70` |
| O2 | Generic stripping leaves type-variable names, and `throws` or modifier differences can produce false positives (safe, but noisy). | Low | same |
| O3 | The caller search covers only `prerna/*` in `semoss-*.jar` plus `WEB-INF/classes`. Callers elsewhere aren't checked. | Medium | same |
| O4 | `unzip` failures are swallowed (`|| true`), which would silently weaken the check. | Medium | `:50` |

## 14.4 Environment and security

| # | Finding | Severity | Evidence |
|---|---|---|---|
| E1 | There are no scheduled backups, root volumes are unencrypted (bastion-support#2), and the resources were hand-built with no infrastructure as code. | High | `docs/reference/AWS_DEPLOYMENT.md:108`, `:119`, `:135` |
| E2 | Long-term IAM keys of `aws-code-deploy` work without MFA and can change security groups and take snapshots. | Medium | `AWS_DEPLOYMENT.md:207` |
| E3 | The CSRF filter is commented out on bastion-dev, and cookies have no `SameSite`. Client follow-ups (`joinUrl` and `webLink` without `safeHttpsUrl`) are open. | Medium | `docs/reference/DEPLOYING_BASTION_DEV.md:236-237` |
| E4 | `~/build/Dockerfile`, `docker-compose.yml`, the `Caddyfile` and `lib/` are not version-controlled. The copy of record of the Caddyfile lacks the 2026-11-12 `apps.bastion-dev` block, and the `COPY` destinations and full volume names are undocumented. | High | `docs/reference/EDGE_HARDENING.md:67`, `:142-145` |
| E5 | The edge deny-list is finite: other extensions and dotfiles are not shown as checked. The SEMOSS instance's edge hasn't been checked for source exposure. | Medium | `EDGE_HARDENING.md:27-56`, `:136`, `:146-147` |
| E6 | `analytics-demo.sql` passes `DEMO_PW` and `PGPASSWORD` as container environment variables on the host, visible to `docker inspect` during the load. The demo login password exists only in a file on bastion-dev. | Low | `support-scripts/analytics-demo.sql:4` |
| E7 | The local client talks to bastion-dev's real backend, and the docs don't warn that local testing changes shared data. | Medium | `docs/reference/LOCAL_DEVELOPMENT.md:11-21` |

## 14.5 Process and fork management

| # | Finding | Severity | Evidence |
|---|---|---|---|
| P1 | Since 2026-11-17 engine and server `dev` can't deploy on the 6.0.0 base (583 compile errors). The team decided on 2026-11-18 to keep the merges, so the base image must move. | High (current blocker) | `DEPLOYING_BASTION_DEV.md:177-186` |
| P2 | There is no CI/CD, and the client pipeline runs only from the web UI or a schedule. "Pipelines must succeed" can't be enforced. | Medium | `bastion-client/.gitlab-ci.yml:12-22`, `docs/fork/BRANCH_STRATEGY.md:60` |
| P3 | Direct commits exist on engine `dev` (`4b710e5e1`, `518a6a719`, 2026-11-18) and client `main`, against "No direct pushes". | Medium | `BRANCH_STRATEGY.md:20` |
| P4 | The squash rule in the target model contradicts practice (merge commits), and the doc doesn't warn that squashing a sync breaks the overlay. | Medium | `BRANCH_STRATEGY.md:60`, `:81` |
| P5 | There is no hotfix process, yet a hotfix branch was deployed by hand on 2026-11-18. | Medium | `DEPLOYING_BASTION_DEV.md:202-206` |
| P6 | The 2026-11-17 intake took unreleased upstream `dev`, against the release-based policy. Branches are named `merge/*`, not `sync/*`. | Low | `docs/fork/FORK_STRATEGY.md:62` |
| P7 | There is no `fork-point` tag or `upstream` branch, which contradicts `BRANCH_STRATEGY.md:62`. | Low | `BRANCH_STRATEGY.md:62`, `:78` |
| P8 | The release strategy defines no environments and no owner of tagging. No manifest carries a Bastion version (poms say `0.0.1-SNAPSHOT`), and nothing is tagged. | Medium | `docs/reference/RELEASE_STRATEGY.md`, `bastion-engine/pom.xml:33`, `bastion-server/pom.xml:34` |
| P9 | The push-rule step ("turn off Reject unverified users") has no recorded step to turn it back on. | Medium | `DEPLOYING_BASTION_DEV.md:171` |
| P10 | The deployment record has gaps: about 30 deployments exist only in `DEPLOYED.log`, and signed-in checks are often "not recorded". | Medium | `DEPLOYING_BASTION_DEV.md:258`, `:281`, `:321` |
| P11 | The local clones carry uncommitted changes: server `PortalGrants.java` plus a test, and one engine test. They aren't deployed, because the script reads refs. | Info | chapter 5.7 |

## 14.6 Documentation drift

| # | Finding | Severity | Evidence |
|---|---|---|---|
| R1 | `BASTION_CHANGES_VS_V6.md` is stale for `dev`. The 2026-11-17 merge removed `HF_MODEL_NAME`, `UpdateGuardrailModel`, `skipToolResults`, `GUARDRAIL_DEPTH` and the access-request reactors. It still describes what bastion-dev runs. | Medium | `docs/reference/BASTION_CHANGES_VS_V6.md:84-98`, `:123`, `:225`, `:237-239` |
| R2 | `GUARDRAIL_SEEDING.md` is stale for `dev`: `MODEL_NAME`, `JUDGE_ERROR_VERDICT` (default BLOCK) and a 15-minute `TIMEOUT_SECONDS`. Legacy `ALLOW` is rejected and `EMBEDDED_JEV_POLICY` isn't seeded. `sample_guardrail.py:3` names a file that doesn't exist. | Medium | chapter 11.5 |
| R3 | `DEPLOYED.log` line count: "one line per layer" (AWS doc), "three lines" (runbook), while the script writes two. | Low | `AWS_DEPLOYMENT.md:175`, `DEPLOYING_BASTION_DEV.md:106`, `deploy-bastion-dev.sh:210-214` |
| R4 | The runbook says it was "last run end to end on 2026-11-12" (stale). Its tool list omits fnm, `shasum` and bsdtar, and its variables table omits `HOST_SSH`, `KEY`, `URL`, `NODE_BIN` and `WORKSPACE`. | Medium | `DEPLOYING_BASTION_DEV.md:15`, `:39`, `:45-54` |
| R5 | `support-scripts/README.md` says the issue script sets up `type::` and `priority::` labels; it creates only `type::enhancement`, and the Triage board needs the `priority::` labels to exist. It also omits the "still referred to" filter of the overlay check. | Medium | `support-scripts/README.md:15`, `:34-36` |
| R6 | `setup-issue-tracking.sh` has no pagination (`per_page=100`), so `merge_into` can relabel only the first 100 issues and then delete the old label. Under `set -euo pipefail` it aborts mid-run with no undo. | Medium | `setup-issue-tracking.sh:10`, `:26`, `:57` |
| R7 | `bastion-local.sh`: the `NODE_VERSION` default 24.18.0 differs from `.nvmrc` 24.4. `stop` kills any process on 5173, `is_up` counts any HTTP response, `status_one` builds the `.env` path from `$name`, and it needs `lsof`. | Low | `bastion-local.sh:13`, `:22-23`, `:41-44`, `:74` |
| R8 | `SEMOSS_PLATFORM_OVERVIEW.md` says `INSIGHT`, while the code enum is `INSIGHTS`; `NOTEBOOK` and `AUTOMATION` are undocumented, and Pixel is never defined. | Low | `:99`, `bastion-engine/src/prerna/project/api/IProject.java:77-78` |
| R9 | `PRODUCT_VISION.md` is mostly placeholders but is required reading. The Alpha 1 roadmap is historical but marked `precision: high`. | Low | `docs/README.md:18`, `docs/product/alpha-1-roadmap.md` |
| R10 | `TERMINOLOGY.md` lacks resource, reactor, Pixel, perspective, Cowork, Bastion Desktop and Routers. | Low | `docs/reference/TERMINOLOGY.md` |
| R11 | Hard-wrapped Markdown, despite `AGENTS.md`, in `support-scripts/README.md`, `EDGE_HARDENING.md` and `GUARDRAIL_SEEDING.md`. | Low | `AGENTS.md:4` |
| R12 | `DOCUMENT_METADATA.md` itself is only `proposed`, and there is no owner or approval step. A superseded doc names no replacement. | Low | `docs/reference/DOCUMENT_METADATA.md:42` |
| R13 | Design drift: `gradients.css` has no gradients, the style guide differs from the shipped `globals.css`, and the font policy conflicts (PDF Space Grotesk, style guide system fonts). | Low | chapter 12.7 |
| R14 | `DEVELOPER_ONBOARDING.md` is pre-draft, with no repo list, clone layout or first tasks. No full-local (server plus engine) workflow is documented. | Medium | chapter 6.6 |

## 14.7 Open questions

1. Which GitLab tier and role does `setup-issue-tracking.sh` need for group file templates, assignee board lists and scoped labels?
2. Who owns the documents? There is no CODEOWNERS file or review rule, and product-owned docs haven't changed since 2026-10-06.
3. Will the team adopt the target branch model (`main`, `upstream`, `fork-point`), or rewrite `BRANCH_STRATEGY.md` to match practice?
4. When will bastion-dev move to the 2026-11-17 nightly or to 6.1.0, and who runs the base-image procedure?
5. Where should `~/build/Dockerfile`, `docker-compose.yml`, the `Caddyfile` and `lib/` be version-controlled?
6. Is a CI/CD pipeline or infrastructure as code planned (the main knowledge base, chapter 15, sketches an ECR and ECS target)?
7. Who owns `analytics_demo`, and how is it registered as a Bastion database engine?

## 14.8 Suggested first fixes

| Priority | Fix | Addresses |
|---|---|---|
| 1 | Make the remote block fail on a failed build (`docker build … || exit 1`), and write `DEPLOYED.log` after the health check | D1, D3 |
| 2 | Print the rollback command right after the backups are made | D4 |
| 3 | Document the C:\Bastion overrides and upstream remote setup in the runbook, and support GNU tar | D9, D10 |
| 4 | Commit sanitised copies of `~/build/Dockerfile`, `docker-compose.yml` and the `Caddyfile` | E4 |
| 5 | Add `--no-renames` to the Java collection, and exclude hand-made backups from pruning | D5, D7 |
| 6 | Refresh `BASTION_CHANGES_VS_V6.md`, `GUARDRAIL_SEEDING.md` and the README after the base-image move | R1, R2, R5 |
| 7 | Schedule EBS snapshots and `pg_dumpall`, and encrypt the volumes | E1 |
