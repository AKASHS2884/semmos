# Stream B (fork, branch, release) - Q&A and gaps
## Q&A
1. Why are client and server/engine forked differently? Client is a hard fork (high divergence, differentiation lives there); server/engine are tracking forks to keep intake cheap (`docs/fork/FORK_STRATEGY.md:13-24`).
2. Which branch do I merge into? `dev` for engine/server, `main` for client; the main/upstream/fork-point model isn't in use (`docs/fork/BRANCH_STRATEGY.md:75-82`).
3. Why merge commits not squashes for upstream syncs? Deploy diffs against `git merge-base $UPSTREAM_REF $ref`; a squash leaves the merge base old so upstream changes get overlaid as Bastion's (`docs/reference/DEPLOYING_BASTION_DEV.md:171`, `support-scripts/deploy-bastion-dev.sh:62-66`).
4. Upstream merge push rejected? GitLab "Reject unverified users" push rule; an Owner turns it off on bastion-engine/bastion-server for the push (`DEPLOYING_BASTION_DEV.md:171`).
5. Current upstream base? Engine upstream dev 8a0563bd62 (67 past v6.0.0), server 1f0d70a3 (17 past), merged 2026-11-17; client still on bccb037a1 (v6.0.0 not taken) (`docs/fork/FORK_STRATEGY.md:56-60`).
6. Why can't I deploy dev? 583 compile errors vs 6.0.0; BASE_IMAGE nightly or pin ENGINE_REF=9e659bcab3 SERVER_REF=1f818202 (`DEPLOYING_BASTION_DEV.md:179-186`).
7. How to take a newer SEMOSS? Find the image's upstream commits, merge exactly those on a merge/... branch with a merge commit, back up with semoss stopped, deploy with BASE_IMAGE (`DEPLOYING_BASTION_DEV.md:170-173`).
8. Version scheme? One SemVer across three repos: 0.1.0-alpha.0.N -> alpha -> beta -> rc -> final; tags `v`-prefixed (`docs/reference/RELEASE_STRATEGY.md:11-52`).
9. Any release tagged? No (`RELEASE_STRATEGY.md:56`); zero tags locally; About/api/config show upstream 6.0.0.
10. Upstream terminal/playground changes? Folded into packages/client; port by hand to packages/client/src/components/terminal/; Playground replaced by Cowork (`FORK_STRATEGY.md:70-77`).
11. List of Bastion server/engine changes? `docs/reference/BASTION_CHANGES_VS_V6.md` (as of 2026-11-11; predates 2026-11-17 merge) (`:9-11`).
12. Does merging deploy? No (`DEPLOYING_BASTION_DEV.md:25`, `:64`).
13. Why refuse deleted/renamed upstream file? An overlay can't remove a file from the base image (`deploy-bastion-dev.sh:63-64`, `:78-79`).
## Gaps
- BASTION_CHANGES_VS_V6 stale for dev: merge a55de60ea (2026-11-17) removed HF_MODEL_NAME, UpdateGuardrailModel, skipToolResults, GUARDRAIL_DEPTH, legacy decision words, Bastion timeout plumbing (-> upstream TIMEOUT_SECONDS); MyAccessRequest/WithdrawAccessRequest replaced by upstream GetMy*/WithdrawMy*. Reactor/settings lists at `BASTION_CHANGES_VS_V6.md:84-98`, `:123`, `:225`, `:237-239` stale for dev but still describe bastion-dev (9e659bcab3).
- Local clones: only origin=GitLab, no upstream remote; defaults gitlab/* don't resolve; ENGINE_REF=origin/dev with UPSTREAM_REF=origin/dev gives an empty overlay diff (merge base = ref); no doc explains remote setup.
- Checkout dir names differ (Semoss/Monolith/bastion-client-shell vs bastion-engine/bastion-server/bastion-client); `origin` means GitLab in bastion-support but upstream for engine/server in the docs.
- Direct commits: engine dev 4b710e5e1 and 518a6a719 (2026-11-18, cancel out); client main many direct first-parent commits; contradicts "No direct pushes" (`BRANCH_STRATEGY.md:20`) and BASTION_CHANGES_VS_V6.md:9.
- Squash rule (`BRANCH_STRATEGY.md:60`) vs practice merge commits (`:81`); doc doesn't warn squash breaks overlay.
- "Pipelines must succeed" unenforceable: client pipeline web/schedule only (`bastion-client/.gitlab-ci.yml:12-22`); engine/server only upstream .github/workflows; "There is no CI/CD".
- No hotfix process yet hotfix deployed by hand 2026-11-18 (`DEPLOYING_BASTION_DEV.md:202-206`).
- Intake took unreleased upstream dev against release-based policy (`FORK_STRATEGY.md:62`); branches named merge/* not sync/*.
- No fork-point tag or upstream branch; BRANCH_STRATEGY.md:62 contradicts :78 and FORK_STRATEGY.md:54.
- Release strategy incomplete: no environments, who tags; poms ci.version 0.0.1-SNAPSHOT (`bastion-engine/pom.xml:33`, `bastion-server/pom.xml:34`); client package.json no version; user-visible version is upstream 6.0.0.
- Push-rule disable has no recorded re-enable step.
- bastion-client not in change catalogue (`BASTION_CHANGES_VS_V6.md:245`).
- Uncommitted local changes in server clone (PortalGrants.java + test) and engine clone (one test) - not deployed (script reads refs).
- Open TODOs in BRANCH_STRATEGY.md:84-109.
