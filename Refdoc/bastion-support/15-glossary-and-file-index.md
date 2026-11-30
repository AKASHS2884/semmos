# 15. Glossary and File Index

## 15.1 Glossary

| Term | Meaning in this knowledge base | Chapter |
|---|---|---|
| **Upstream** | SEMOSS, the platform Bastion forks: `Semoss` (engine), `Monolith` (server), `semoss-ui` (client), and the `quay.io/semoss/*` images | 5 |
| **Tracking fork** | A fork kept close to upstream so changes can be taken cheaply. This is how `bastion-engine` and `bastion-server` are run | 5.1 |
| **Hard fork** | A fork that diverges freely, as `bastion-client` does. Upstream changes are ported by hand | 5.1 |
| **Merge base** | `git merge-base <upstream> <ref>`: the upstream commit Bastion's branch last absorbed. The deploy treats everything changed since it as Bastion's code | 7, 10.2 |
| **Upstream sync / intake** | Merging an upstream point into `dev` with a merge commit, never a squash | 5.4 |
| **Reject unverified users** | A GitLab push rule that refuses commits by upstream authors. An Owner turns it off for an upstream-merge push | 5.4 |
| **fork-point** | A tag the target branch model wants, marking where the fork left upstream. It doesn't exist yet | 5.3, 14 |
| **Base image** | The upstream SEMOSS image in the `FROM` line of `~/build/Dockerfile`. Currently `quay.io/semoss/semoss:6.0.0-ubuntu22`, pinned by digest | 7, 8.7 |
| **Overlay** | Bastion's compiled classes, engine files and client bundle copied on top of the base image, instead of building a Bastion WAR | 7, 9.2 |
| **`semoss:validate`** | The image built on bastion-dev from the base image plus the overlay, and run by Compose as the `semoss` container | 7, 8.7 |
| **`~/build`** | `/home/ec2-user/build` on bastion-dev: the Dockerfile, Compose file, `.env`, Caddyfile, `init.sql`, overlay folders, backups and `DEPLOYED.log` | 8.9 |
| **`classes/`, `src/`, `dist/`, `engine-overlay/`** | The overlay folders in `~/build`: compiled Java, its sources, the client bundle, and engine `py/`, `meta/` and `project/` files | 7, 10.2 |
| **`playground-dist/`, `desktop-dist/`, `lib/`** | Folders in `~/build` that the script doesn't manage: the frozen retired Playground build, the Bastion Desktop DMG, and AWS modules the image lacks | 8.9 |
| **`DEPLOYED.log`** | The machine-written deploy log in `~/build`. The script appends a server line and a client line per deploy | 9, 10.2 |
| **Throwaway container** | A `docker run --rm` of the base image, used to compile and check the overlay against a pristine classpath | 10.2 |
| **Overlay API check** | `check-overlay-api.sh`: compares `javap` member lists, by erased signature, of the image's and Bastion's copies of overlaid classes | 10.3 |
| **Erased signature** | A method signature with generics removed. The JVM links by it, so the check compares it | 10.3 |
| **`NoSuchMethodError`** | The runtime error that occurs when an overlaid class lacks a member the image's code calls. It caused the 2026-09-25 rollback | 9.12, 10.3 |
| **`BASE_IMAGE`** | A deploy variable that moves the Dockerfile's `FROM` after the compile and the checks pass against the new image | 9.9 |
| **`PORTAL_ORIGIN`** | A Dockerfile setting that serves app portals from `apps.bastion-dev.thoriva.com`. It needs server `f97db5b8` or later | 9.8 |
| **Notification smss / `NOTIFICATION_DATABASE_ENABLED`** | The H2 notifications database definition, seeded into the `db` volume, and the `RDF_Map.prop` flag that enables it | 10.2 |
| **smss** | A SEMOSS definition file for an engine, database or project | 4.3 |
| **`RDF_Map.prop`** | The SEMOSS global configuration file in `/opt/semosshome` | 10.2 |
| **Reactor** | A named server command invoked through Pixel | 4.3 |
| **Pixel** | SEMOSS's command language, sent to `/engine/runPixel` | 4.3 |
| **Engine / project / insight** | SEMOSS resource types: data, model, storage or function engines; projects (apps and agents); saved insights | 4.3 |
| **`DISCOVERABLE` / `GLOBAL`** | Visibility flags. Discoverable resources can be requested; global ones can be used by everyone | 4.4 |
| **`OWNER` / `EDIT` / `READ_ONLY`** | Permission levels. The highest grant wins | 4.4 |
| **Cowork** | A perspective of the Bastion client, shipped in the client bundle. It replaced the standalone Playground app, retired 2026-10-05 | 4.2, 5 |
| **Bastion Desktop** | The desktop app shipped as a DMG through `desktop-dist/` | 8.9, 12.5 |
| **bastion-dev** | `https://bastion-dev.thoriva.com`, the Bastion development server on EC2 | 8 |
| **semoss.thoriva.com** | The reference SEMOSS instance, running the upstream image unmodified behind an IP allowlist | 8.1 |
| **Caddy** | The reverse proxy in front of `semoss`: TLS, cache headers and edge rules | 8.4, 8.16 |
| **Edge hardening** | Caddy deny rules that stop bastion-dev serving repository files | 8.16 |
| **Named rule** | A security-group rule whose description starts `semoss-access:` followed by operator names, managed by `semoss-access.py` | 10.5 |
| **`aws-code-deploy`** | The IAM user and AWS CLI profile used by the operator scripts | 8.11 |
| **IMDSv2** | The EC2 instance metadata service, version 2, required on the instances | 8.3 |
| **`bastion-test-db`** | The RDS PostgreSQL instance in Bastion's VPC that hosts `analytics_demo` | 11.4 |
| **`analytics_demo`** | A synthetic sales, marketing, support and geospatial database for reports and dashboards | 11.4, 10.8 |
| **PostGIS** | The PostgreSQL geospatial extension used by `analytics_demo` | 10.8 |
| **Guardrail** | A check applied to prompts or responses (model, prompt judge, local Python and others) | 11.1 |
| **`JUDGE_ERROR_VERDICT`** | Engine `dev` setting that decides what a judge failure does. It replaced `FAIL_OPEN` | 11.5 |
| **Round** | In the vibe-coding guide, one Assistant request-and-build cycle | 12.5 |
| **Run app / Compile and publish** | Run app updates the preview. Compile and publish copies `preview/` to `portals/` for users | 12.5 |
| **`bastion-local.sh`** | Starts the client's Vite server on port 5173, proxying `/Monolith` to bastion-dev | 6.4 |
| **fnm** | Fast Node Manager, used by the scripts to select Node 24 | 6, 10 |
| **Turbo** | The client monorepo's build runner. The deploy uses `--force` to skip its cache | 10.2 |
| **Conventional Commits** | `<type>[scope][!]: <description>` commit messages, required by `AGENTS.md` | 3.6 |
| **`agent_readable` / `precision` / `status`** | Document frontmatter: whether an AI may treat it as truth, how exact it is, and its lifecycle state | 3.4 |
| **OpenSpec** | The spec-driven development tool from the discontinued pilot | 3.8 |

## 15.2 File index

"Main" is the chapter that explains the file in depth. "Also" lists the other chapters that rely on it.

| File | Main | Also |
|---|---|---|
| `.gitignore` | 3.3 | 2 |
| `.gitlab/issue_templates/Bug.md` | 3.7 | 1, 2, 13 |
| `.gitlab/issue_templates/Feature.md` | 3.7 | 1, 2, 13 |
| `AGENTS.md` | 3.2 | 1, 2, 14 |
| `docs/README.md` | 3.5 | 1, 2, 13 |
| `docs/DEVELOPER_ONBOARDING.md` | 6.1 | 2, 14 |
| `docs/PRODUCT_VISION.md` | 4.1 | 2, 14 |
| `docs/product/alpha-1-roadmap.md` | 4.2 | 2, 14 |
| `docs/fork/FORK_STRATEGY.md` | 5.1 | 2, 9, 14 |
| `docs/fork/BRANCH_STRATEGY.md` | 5.3 | 2, 14 |
| `docs/guides/vibe-coding-with-bastion.html` | 12.5 | 2, 13 |
| `docs/reference/AWS_DEPLOYMENT.md` | 8 | 2, 7, 9, 13, 14 |
| `docs/reference/BASTION_CHANGES_VS_V6.md` | 5.6 | 2, 4, 14 |
| `docs/reference/DEPLOYING_BASTION_DEV.md` | 9 | 2, 5, 7, 10, 13, 14 |
| `docs/reference/DOCUMENT_METADATA.md` | 3.4 | 2, 14 |
| `docs/reference/EDGE_HARDENING.md` | 8.16 | 2, 13, 14 |
| `docs/reference/GUARDRAIL_SEEDING.md` | 11.2 | 2, 13, 14 |
| `docs/reference/LOCAL_DEVELOPMENT.md` | 6.3 | 2, 13, 14 |
| `docs/reference/RELEASE_STRATEGY.md` | 5.5 | 2, 14 |
| `docs/reference/SEMOSS_ACCESS_CONTROL.md` | 4.4 | 2, 13 |
| `docs/reference/SEMOSS_PLATFORM_OVERVIEW.md` | 4.3 | 2, 14 |
| `docs/reference/SPEC_DRIVEN_DEVELOPMENT.md` | 3.8 | 2 |
| `docs/reference/TERMINOLOGY.md` | 4.5 | 2, 14, 15 |
| `docs/reference/design-system/style-guide.md` | 12.2 | 2, 14 |
| `docs/reference/design-system/gradients.css` | 12.3 | 2, 14 |
| `docs/reference/design-system/Thoriva-Design-System-v4.pdf` | 12.4 | 2 |
| `docs/reference/guardrail-seeding/sample_guardrail.py` | 11.3 | 2, 13, 14 |
| `support-scripts/README.md` | 10.9 | 2, 14 |
| `support-scripts/deploy-bastion-dev.sh` | 10.2 | 2, 7, 9, 13, 14 |
| `support-scripts/check-overlay-api.sh` | 10.3 | 2, 7, 9, 14 |
| `support-scripts/bastion-dev-ssh-access.sh` | 10.4 | 2, 8, 13 |
| `support-scripts/semoss-access.py` | 10.5 | 2, 8, 13 |
| `support-scripts/bastion-local.sh` | 10.6 | 2, 6, 13, 14 |
| `support-scripts/setup-issue-tracking.sh` | 10.7 | 2, 3.9, 13, 14 |
| `support-scripts/analytics-demo.sql` | 10.8 | 2, 11.4, 13, 14 |

## 15.3 Files outside the repository that this knowledge base refers to

| File or resource | Where it lives | Chapter |
|---|---|---|
| `~/build/Dockerfile`, `docker-compose.yml`, `.env`, `Caddyfile`, `init.sql`, `lib/` | bastion-dev EC2 instance only | 8.9 |
| `~/build/DEPLOYED.log`, `*.bak-<timestamp>` backups | bastion-dev EC2 instance | 9, 10.2 |
| `~/analytics-demo.password` | bastion-dev EC2 instance | 11.4 |
| `~/.ssh/semoss-validate.pem` | Each operator's workstation | 8.11 |
| `packages/client/.env`, `.env.local` | bastion-client checkout | 6.4 |
| `bastion-client/DESIGN.md`, `libs/ui/src/styles/globals.css` | bastion-client | 12 |
| The main Bastion knowledge base | `C:\Bastion\Refdoc\Bastion-Knowledge-Base.docx` | README |
