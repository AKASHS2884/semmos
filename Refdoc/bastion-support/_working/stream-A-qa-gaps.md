# Stream A (governance, product) - Q&A and gaps
## Q&A
1. Which repo should a bug be filed in? The repo that owns the code; if unsure, bastion-support and triage moves it (`.gitlab/issue_templates/Bug.md:1`). Features always go in bastion-support (`.gitlab/issue_templates/Feature.md:1`).
2. Why do Bug/Feature templates appear in every project? setup-issue-tracking.sh sets the group's file_template_project_id to bastion-support (`support-scripts/setup-issue-tracking.sh:104-110`).
3. Is setup-issue-tracking.sh safe to run? Dry run by default (prints `would:` lines); APPLY=1 applies; every step skips what exists (`:6-7,19-21`).
4. Does it create milestones or priority:: labels? No. Creates type::enhancement, component: labels, needs-triage; promotes client/engine labels to resource:, area:, security; folds engine bug/tech-debt into type::bug/type::maintenance. Expects type::bug, type::feature, type::maintenance and the three priority:: labels to exist (`:89-102,118`).
5. Which boards? Development (no lists; add Status lists by hand), Triage (needs-triage + priority::high/medium/low), Components (server, engine, client, infra), Team load (assignee list per TEAM_USERS or per active Developer+ non-bot member) (`:112-122`).
6. agent_readable: false? An AI agent should not treat the doc as ground truth (`docs/reference/DOCUMENT_METADATA.md:21-24`); only PRODUCT_VISION.md and SPEC_DRIVEN_DEVELOPMENT.md.
7. Which docs are approved? Only TERMINOLOGY.md and SEMOSS_ACCESS_CONTROL.md are `accepted`.
8. Commit format? Conventional Commits (`AGENTS.md:5`); 66 of 71 non-merge commits comply.
9. Is OpenSpec in use? No; pilot discontinued 2026-09-21, superseded 2026-09-25 (`docs/reference/SPEC_DRIVEN_DEVELOPMENT.md:1-10`).
10. Was Alpha 1 released? No; Oct 16 0.1.0-alpha.1 passed with nothing tagged (`docs/product/alpha-1-roadmap.md:66-74`); no local clone has tags.
11. What is a reactor? A named server command (e.g. ListSkills) invoked as a Pixel statement sent to POST /engine/runPixel (`docs/reference/SEMOSS_PLATFORM_OVERVIEW.md:114`, `docs/reference/GUARDRAIL_SEEDING.md:27`, `bastion-server/src/prerna/semoss/web/services/local/NameServer.java:161-165`).
12. Visible in catalog but unusable? DISCOVERABLE but not GLOBAL; must request access, approved by EDIT/OWNER (`docs/reference/SEMOSS_ACCESS_CONTROL.md:54-60`).
13. Group grant vs direct grant? Highest wins: OWNER > EDIT > READ_ONLY (`SEMOSS_ACCESS_CONTROL.md:39`).
14. Sharing an agent returns 403? Bastion propagates dependency shares READ_ONLY and needs EDIT on the project; refusal is 403 (`SEMOSS_ACCESS_CONTROL.md:67`, `BASTION_CHANGES_VS_V6.md:39`).
15. CODE app missing from Apps catalog? Shows only after owner publishes (`SEMOSS_ACCESS_CONTROL.md:70`, `BASTION_CHANGES_VS_V6.md:140`).
## Gaps
- support-scripts/README.md:15-16 says the script sets up type:: and priority:: labels; it only creates type::enhancement and the Triage board fails without priority:: labels (`setup-issue-tracking.sh:78,118`).
- No pagination (per_page=100) (`:26,29,54,114`); merge_into relabels first 100 then deletes old label (`:57`); no rollback.
- set -euo pipefail aborts mid-run leaving partial state (`:10`).
- Open: GitLab behaviour when adding nonexistent type::bug/type::maintenance (`:55`); required GitLab role/tier not stated.
- needs-triage asks for epic and milestone (`:92`) but nothing creates them.
- Hard-wrapping despite AGENTS.md:4 in support-scripts/README.md, EDGE_HARDENING.md (11-15), GUARDRAIL_SEEDING.md (9-11), some lines in DEPLOYING_BASTION_DEV.md, LOCAL_DEVELOPMENT.md, AWS_DEPLOYMENT.md.
- 5 non-conventional commits (3 after AGENTS.md); `tools:` type; scopes docs(deploy) vs docs(deployment).
- DOCUMENT_METADATA.md itself only `proposed`; no owner/approval step; one status change ever (977c625).
- SPEC_DRIVEN_DEVELOPMENT.md superseded but names no replacement (required by DOCUMENT_METADATA.md:42); `specs/: ???` placeholder (:84).
- SEMOSS_PLATFORM_OVERVIEW.md:99 says INSIGHT, code enum INSIGHTS; NOTEBOOK, AUTOMATION undocumented (`bastion-engine/src/prerna/project/api/IProject.java:77-78`); engine enum has VENV, PROJECT (`IEngine.java:50-56`).
- Pixel mentioned once (:66), never defined; Playground/Terminal described upstream-only (Playground retired 2026-10-05, Terminal folded into client, `docs/fork/FORK_STRATEGY.md:74`).
- PRODUCT_VISION.md mostly placeholders yet required reading (`docs/README.md:18`).
- Alpha 1 roadmap historical but precision: high; stray text (:38), undecided "?" (:60).
- Product-owned docs stale since 2026-10-06 (all later commits by one author); no CODEOWNERS.
- TERMINOLOGY.md missing resource, reactor, Pixel, perspective, Cowork, Bastion Desktop, Routers.
