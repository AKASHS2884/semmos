# Stream C (AWS, runbook) - Q&A and gaps
## Q&A
1. bastion-dev vs semoss.thoriva.com? Both run SEMOSS 6.0.0 image; bastion-dev layers Bastion client/classes/engine files, is open to any address with self-registration off; SEMOSS is unmodified behind an IP allowlist (`docs/reference/AWS_DEPLOYMENT.md:17-28`, `:93-102`).
2. Which build is live without signing in? `curl -s https://bastion-dev.thoriva.com/Monolith/api/config | grep -o '"setupRequired":[a-z]*'` (Bastion only); grep `assets/index-*.js` from `/packages/client/dist/index.html` (`AWS_DEPLOYMENT.md:58-64`).
3. AWS resources? i-03c26184b8326941b, t4g.large arm64 us-east-1a, EIP 184.194.161.26, sg-08df8632edaf1837d, vpc-0203a3f4086e9f446, 50 GiB unencrypted gp3, IMDSv2, no instance profile (`AWS_DEPLOYMENT.md:121-135`).
4. SSH times out? IP changed; run `./support-scripts/bastion-dev-ssh-access.sh` (`AWS_DEPLOYMENT.md:209-215`).
5. Credentials/MFA? IAM user/profile aws-code-deploy, account 258167965383; no MFA since 2026-11-02; nexus-* and aws-code-deploy-mfa retired (`AWS_DEPLOYMENT.md:207`).
6. Apply a Caddyfile change? Back up, edit in place (single-file bind mount), `docker exec caddy caddy validate ...` then `caddy reload ...` (`AWS_DEPLOYMENT.md:187-192`, `EDGE_HARDENING.md:100-109`).
7. What does edge hardening block? 404 for *.md *.json *.yaml *.yml *.ts *.tsx outside /Monolith/*, /libs/*, /SemossWeb/libs/*, CODEOWNERS, artifact.zip (`EDGE_HARDENING.md:44-63`).
8. Why not an allow-list? It took the client down ~45 s; mid-path wildcard doesn't cross `/` (`EDGE_HARDENING.md:78-92`).
9. Where does data live? Named volumes `semoss-with-postgres_*` (user, room, project, db, postgres, caddy certs); Tomcat logs, Playwright cache, regenerated files are lost on recreate; `down -v` deletes all (`AWS_DEPLOYMENT.md:159`, `:194`).
10. Does merging deploy? No; operator runs deploy-bastion-dev.sh; no CI/CD (`DEPLOYING_BASTION_DEV.md:25`, `:194`).
11. Deploy from C:\Bastion clones? Add upstream remotes; `ENGINE=/c/Bastion/bastion-engine SERVER=/c/Bastion/bastion-server CLIENT=/c/Bastion/.worktrees/client ENGINE_REF=origin/dev SERVER_REF=origin/dev CLIENT_REF=origin/main UPSTREAM_REF=upstream/dev ./support-scripts/deploy-bastion-dev.sh` (`deploy-bastion-dev.sh:17-24`).
12. When does the deploy start changing the instance? Step 7 (Notification smss); steps 1-6 write only /tmp (`deploy-bastion-dev.sh:127-169`).
13. Why the 2026-09-25 third deployment rollback? Older SecurityProjectUtils replaced image's -> NoSuchMethodError; check-overlay-api.sh added (`DEPLOYING_BASTION_DEV.md:388-390`).
14. Every app portal 403? PORTAL_ORIGIN set with server older than f97db5b8 (`DEPLOYING_BASTION_DEV.md:157`, `:279`).
15. How to roll back? Printed command; last 3 backups only; base-image moves need pg_dumpall/volume restores (`DEPLOYING_BASTION_DEV.md:133-141`, `:303`).
16. Why can't dev be deployed? 2026-11-17 upstream merges, 583 compile errors vs 6.0.0; kept 2026-11-18 (`DEPLOYING_BASTION_DEV.md:177-186`).
17. Options? BASE_IMAGE 6.1.0-SNAPSHOT 2026-11-17 nightly (tagged on instance), wait for 6.1.0, client only, or pin ENGINE_REF=9e659bcab3 SERVER_REF=1f818202 (`:183-186`).
18. Notifications in 6.0.0 move? H2 2.x refuses 1.x; file renamed .h2v1; old notifications lost (`:299`).
19. SEMOSS upgrade/rollback? Pull, stop, snapshot+pg_dumpall+tars, change image line; rollback docker-compose.yml.v5 from ~/backups/v6-upgrade-20261102-211014/, snapshot snap-007172b299a7faec4 last resort (`AWS_DEPLOYMENT.md:239-250`).
## Gaps
- DEPLOYED.log line count disagrees: "one line per layer" (`AWS_DEPLOYMENT.md:175`), "three lines" (`DEPLOYING_BASTION_DEV.md:106`, tail -3 :67); script writes two (`deploy-bastion-dev.sh:210-214`).
- Script header says compile "inside the running container" (`deploy-bastion-dev.sh:6-7`); code uses throwaway base-image container (`:127-135`).
- Runbook "Last run end to end on 2026-11-12" stale (`DEPLOYING_BASTION_DEV.md:15`).
- Prune keeps newest 3 of every *.bak-* kind including hand-made Caddyfile.bak-* (`deploy-bastion-dev.sh:219-221`); could delete Caddyfile.bak-20260923-174504 named for rollback in EDGE_HARDENING.md:108 (inferred).
- Rollback command not printed when failing in steps 9-12 (`deploy-bastion-dev.sh:235-246`); find TS with `ls -d ~/build/*.bak-*`.
- DEPLOYED.log written before health verified (`:210-213` before `:229-237`).
- Notification smss written before backups (`:168-169` vs `:170`).
- Java renames not caught: `--diff-filter=AMR` without `--no-renames` (`:63-65` vs `:77`).
- Windows unsupported, undocumented: Git Bash tar rejects `--no-fflags` (`:114-116`), no fnm, Node v22 here; tool list (`DEPLOYING_BASTION_DEV.md:39`) omits fnm, shasum, bsdtar.
- Local clones vs defaults mismatch (remotes and folder names) (`deploy-bastion-dev.sh:18-24`).
- Caddyfile not version-controlled; copy of record stale (missing apps.bastion-dev block) (`EDGE_HARDENING.md:67`, `:142-145`).
- SEMOSS instance edge not checked for source exposure (`EDGE_HARDENING.md:146-147`, `:136`).
- Edge deny-list finite (.js/.mjs config, dotfiles not shown checked).
- CSRF filter commented out, no SameSite (`DEPLOYING_BASTION_DEV.md:237`); joinUrl/webLink without safeHttpsUrl (`:236`).
- No scheduled backups, unencrypted root volumes (bastion-support#2), no Terraform (`AWS_DEPLOYMENT.md:108`, `:119`, `:135`).
- Long-term IAM keys without MFA can change SGs and snapshot (`AWS_DEPLOYMENT.md:207`).
- Deployment record holes: ~30+ only in DEPLOYED.log; signed-in checks "not recorded"; 2026-11-18 hand deploy may not have updated DEPLOYED.log.
- Small: docker-compose.yml.v5 naming (`AWS_DEPLOYMENT.md:250`); Tomcat 11.0.27 date comment (`deploy-bastion-dev.sh:171-172`); volume names and COPY destinations undocumented.
- No cost figures (removed in 6d27c14, 2026-09-15).
