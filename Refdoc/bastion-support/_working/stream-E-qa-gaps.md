# Stream E (onboarding, guardrails, design) - Q&A and gaps
## Q&A
1. Need a local SEMOSS server? No; bastion-local.sh runs only the client Vite server on 5173 and proxies /Monolith to bastion-dev (`docs/reference/LOCAL_DEVELOPMENT.md:11-21`).
2. Local client logs? `$TMPDIR/bastion-local/client.log` (`support-scripts/bastion-local.sh:14-15`).
3. status "backend proxy fails"? Check ENDPOINT in packages/client/.env, override in untracked .env.local, restart (`LOCAL_DEVELOPMENT.md:51-58`).
4. Serve another branch/worktree? `CLIENT=../.worktrees/client ./support-scripts/bastion-local.sh restart` after `pnpm install --frozen-lockfile` (`LOCAL_DEVELOPMENT.md:38-44`).
5. PAT scopes? write_repository and api (`docs/DEVELOPER_ONBOARDING.md:35`).
6. Can't reach semoss.thoriva.com? IP allowlist; lead adds with semoss-access.py (`AWS_DEPLOYMENT.md:74-82`).
7. Local Python guardrail never fires? FUNCTION_PARAMETERS uses name/type/description instead of parameterName/parameterType/parameterDescription (`GUARDRAIL_SEEDING.md:85-90`).
8. Seeded Local Python engine fails to run? sample_guardrail.py not uploaded to the engine's assets (Files tab) (`GUARDRAIL_SEEDING.md:92-93`).
9. Python guardrail return? dict with `pass` (required), optional `returnPrompt`, `fullDetails` (`sample_guardrail.py:7-8`).
10. Rerunning analytics-demo.sql loses data? Yes, drops and recreates; password file kept (`analytics-demo.sql:2`, `:25-26`).
11. Users don't see app changes? Run app updates preview only; Compile and publish copies preview/ to portals/ and doesn't build first (`vibe-coding-with-bastion.html:547`, `:618-632`).
12. "Nothing to publish — run the app first"? App never built; Run app then publish (`:743`).
13. Desktop model missing? Not in Resources, CLI not signed in, or cached CLI status; add, sign in, reload (`:728`, `:342-357`).
14. Authoritative colours? style-guide.md is proposed; shipped values in bastion-client/DESIGN.md (claims authority, `DESIGN.md:280`) and libs/ui/src/styles/globals.css.
## Gaps
- GUARDRAIL_SEEDING vs engine dev: HF_MODEL_NAME/UpdateGuardrailModel gone (MODEL_NAME); FAIL_OPEN replaced by JUDGE_ERROR_VERDICT (default BLOCK); unclear judge reply follows JUDGE_ERROR_VERDICT; TIMEOUT_SECONDS default 15 min not 30 s; legacy ALLOW rejected; EMBEDDED_JEV_POLICY not seeded. Depends on deployed engine build.
- sample_guardrail.py:3 names nonexistent dev-scripts/seed-guardrails.md.
- No guardrail attach procedure (pipeline.json); only engine help text.
- bastion-local.sh default CLIENT bastion-client-shell (`:12`) doesn't exist under C:\Bastion.
- bastion-local.sh macOS-only (lsof; stop silently does nothing without it `:22`); no lsof/fnm, node v22 on this workstation.
- stop kills any process on 5173 (`:38-44`); is_up counts any HTTP response (`:23`); stop/status require node_modules (`:78-79`).
- Node pins differ: onboarding >=24.4.0 <25, .nvmrc 24.4, script 24.18.0.
- No full-local workflow documented; bastion-server/README.md:73-78 clones upstream.
- Local runs write to live bastion-dev backend - not warned.
- DEVELOPER_ONBOARDING.md pre-draft, no repo list or first tasks.
- Design drift: gradients.css has no gradients; style guide vs shipped globals.css values; client copy adds --grey-45; font policy conflicts (PDF Space Grotesk, style guide system fonts, guide Google Fonts); guide colours differ.
- Vibe guide: no status metadata; Google Fonts despite Confidential; own limits table (personal Apple Developer ID, bastion-dev default, missing waitForEmbedAuth, in-memory tokens).
- analytics_demo: no registration docs, no owner; password only on bastion-dev.
- 69 MB PDF in Git; no UI component guidance.
