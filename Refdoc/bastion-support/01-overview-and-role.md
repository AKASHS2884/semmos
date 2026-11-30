# 1. Overview and Role

## 1.1 What bastion-support is

bastion-support is the **operations and knowledge repository** of the Bastion project. Bastion is Thoriva's product built on a fork of the SEMOSS platform. The code lives in three repositories:

| Repository | Upstream it forks | Contents |
|---|---|---|
| `bastion-engine` | `Semoss` | Java engine, Pixel reactors, Python and R workers, `py/`, `meta/`, `project/` platform files |
| `bastion-server` | `Monolith` | Tomcat web application (REST API, filters, start-up) |
| `bastion-client` | `semoss-ui` | pnpm and Turbo monorepo: the Bastion web client (Cowork included), UI library, desktop app |
| **`bastion-support`** | none | Documentation, runbooks, deployment and operator scripts, issue templates |

bastion-support is never built or deployed itself. It is the place where the team writes down **how** the other three are built, released, deployed and operated, and it holds the scripts that do the deploying (`docs/README.md`, `support-scripts/README.md`).

## 1.2 What it contains

| Area | Path | What it gives the project |
|---|---|---|
| Agent and author rules | `AGENTS.md` | Writing and commit conventions for people and AI agents |
| Required reading | `docs/README.md` | Reading order for all staff and for engineering staff |
| Product | `docs/PRODUCT_VISION.md`, `docs/product/alpha-1-roadmap.md` | Vision and the Alpha 1 roadmap |
| Platform reference | `docs/reference/SEMOSS_PLATFORM_OVERVIEW.md`, `SEMOSS_ACCESS_CONTROL.md`, `TERMINOLOGY.md`, `DOCUMENT_METADATA.md` | Shared vocabulary and how upstream SEMOSS works |
| Fork management | `docs/fork/FORK_STRATEGY.md`, `docs/fork/BRANCH_STRATEGY.md`, `docs/reference/RELEASE_STRATEGY.md`, `docs/reference/BASTION_CHANGES_VS_V6.md` | Why the fork exists, how branches, tags and releases work, and what Bastion changes |
| Environments and deployment | `docs/reference/AWS_DEPLOYMENT.md`, `DEPLOYING_BASTION_DEV.md`, `EDGE_HARDENING.md`, `LOCAL_DEVELOPMENT.md`, `docs/DEVELOPER_ONBOARDING.md` | The AWS servers, the deploy runbook and record, edge rules, local development |
| Feature operations | `docs/reference/GUARDRAIL_SEEDING.md`, `guardrail-seeding/sample_guardrail.py` | How to seed guardrails on a development server |
| Design | `docs/reference/design-system/*` | Style guide, gradient tokens, the Thoriva Design System v4 PDF |
| Guides | `docs/guides/vibe-coding-with-bastion.html` | End-user guide to building apps with the Assistant |
| Operator scripts | `support-scripts/*` | Deploy, overlay check, SSH access, AWS security-group access, local dev server, issue tracking setup, demo database |
| Issue templates | `.gitlab/issue_templates/Bug.md`, `Feature.md` | Group-wide issue templates for `thoriva/bastion` |
| Historical | `docs/reference/SPEC_DRIVEN_DEVELOPMENT.md` | The discontinued OpenSpec pilot, marked superseded |

## 1.3 How bastion-support manages the Bastion project

```mermaid
flowchart LR
  subgraph SUP["bastion-support"]
    DOCS["docs: rules, strategy, reference"]
    RUN["runbooks: AWS, deploy, local"]
    SCR["support-scripts"]
    TPL[".gitlab issue templates"]
  end
  ENG["bastion-engine"]
  SRV["bastion-server"]
  CLI["bastion-client"]
  UP["Upstream SEMOSS: Semoss, Monolith, semoss-ui, quay.io images"]
  AWS["AWS: bastion-dev EC2, RDS bastion-test-db, security groups"]
  GL["GitLab group thoriva/bastion"]
  DOCS -- "fork, branch and release rules" --> ENG
  DOCS -- "fork, branch and release rules" --> SRV
  DOCS -- "fork, branch and release rules" --> CLI
  UP -- "merged into dev" --> ENG
  UP -- "merged into dev" --> SRV
  UP -- "base image FROM" --> SCR
  SCR -- "reads refs, builds, compiles" --> ENG
  SCR -- "reads refs, builds, compiles" --> SRV
  SCR -- "builds client bundle" --> CLI
  SCR -- "SSH deploy, SG rules, psql" --> AWS
  SCR -- "labels and boards via API" --> GL
  TPL -- "group issue templates" --> GL
  RUN -- "operate and record" --> AWS
```

bastion-support governs the project in five ways:

1. **It sets the rules.** Required reading, terminology, document metadata, and the fork, branch and release strategies apply to all three code repositories (`docs/README.md`).
2. **It runs the deployment.** `support-scripts/deploy-bastion-dev.sh` reads the engine, server and client checkouts at their merged refs. It builds and compiles them, then deploys them over SSH to bastion-dev. It refuses to run from a bastion-support checkout behind `origin/main` (`support-scripts/deploy-bastion-dev.sh:36-41`), so the deploy logic itself is version-controlled here.
3. **It is the audit trail.** `docs/reference/DEPLOYING_BASTION_DEV.md` (section "Deployment record") records what was deployed, when, how it was reviewed and how to roll it back. `~/build/DEPLOYED.log` on the server is the machine-written counterpart.
4. **It operates the environments.** It documents the AWS resources, the SSH allowlisting, the Caddy edge rules and SEMOSS upgrades, and its scripts change security-group rules and load the RDS demo database.
5. **It organises the work.** `support-scripts/setup-issue-tracking.sh` creates the group's labels and boards, and makes bastion-support the group's issue-template project, using the templates in `.gitlab/issue_templates`.

## 1.4 Who maintains it

| Maintainer | Commits | Focus (from history) |
|---|---|---|
| Ragesh Kizhakeyil | 90 | AWS environment, deploy runbook and script, overlay checks, SSH and security-group access, local dev script, analytics demo database, issue tracking, guides, deployment record |
| Matt Keating (also Matthew Keating) | 18 | Foundational docs, release strategy, `AGENTS.md`, spec-driven pilot, design system, product vision, Alpha 1 roadmap, access control |

Commits follow Conventional Commits (`docs:`, `docs(deploy):`, `feat(scripts):`, `fix(deploy):` and others), as `AGENTS.md` requires. Work arrives through GitLab merge requests from branches named `<type>/<topic>`, such as `docs/vibe-guide-lifecycle` and `tools/overlay-api-check`.

## 1.5 History timeline

```mermaid
timeline
  title bastion-support history 2026
  Sep 15-16 : Initial commit and SEMOSS access script : Foundational docs and AWS deployment reference : Release strategy and AGENTS.md : Move to thoriva.com hostnames
  Sep 17-22 : Spec-driven pilot added then discontinued : Reading order : Design system, Alpha 1 roadmap, product vision
  Sep 23-25 : Guardrail seeding and edge hardening : Deploy runbook and deploy script : bastion-local.sh : Overlay API check and in-app notifications
  Sep 28 - Oct 7 : Build on Node 24 : SSH re-allow script : Playground retired : Docs moved to bastion-client
  Oct 8-29 : Engine Python and model catalog overlay : Erased-signature overlay check : Keep three backups : BASE_IMAGE option
  Nov 3-5 : SSH without MFA : analytics_demo database on RDS : Project volume overlay : Move to SEMOSS 6.0.0
  Nov 12-13 : Vibe coding guide : BASTION_CHANGES_VS_V6 : Issue tracking setup and templates
  Nov 18 : Stale-checkout guard and base tag : dev moves past 6.0.0 recorded : Guide lifecycle sections
```

| Period | What changed |
|---|---|
| 2026-09-15 to 09-16 | The repository is created. `semoss-access.py` moves into `support-scripts/`. Foundational docs and the AWS deployment reference arrive, the release strategy and `AGENTS.md` follow, and hostnames move to `thoriva.com` |
| 2026-09-17 to 09-22 | The OpenSpec spec-driven pilot is added, then discontinued on 09-21. The reading order is added, then the design system, the Alpha 1 roadmap and the product vision |
| 2026-09-23 to 09-25 | Guardrail seeding and the first edge-hardening Caddy rule. On 09-25: the deploy runbook and `deploy-bastion-dev.sh`, the stale-clone title check, `bastion-local.sh`, the overlay API check and in-app notifications |
| 2026-09-28 to 10-07 | Builds use Node 24, local Cowork runs client only, the client always rebuilds, `bastion-dev-ssh-access.sh` arrives, the Playground stops shipping, and some docs move to bastion-client |
| 2026-10-08 to 10-29 | Engine `py/` and `meta/` are overlaid, the overlay check uses erased signatures and only blocks referenced members, backups are pruned to the last three, and `BASE_IMAGE` moves the base image |
| 2026-11-03 to 11-05 | SSH access drops MFA, `analytics-demo.sql` loads RDS `bastion-test-db`, `project/` files are overlaid into the project volume, `SEMOSS_AWS_PROFILE` arrives, and bastion-dev moves to SEMOSS 6.0.0 |
| 2026-11-12 to 11-13 | The vibe-coding HTML guide, a docs refresh after 6.0.0 and the portal changes, `BASTION_CHANGES_VS_V6.md`, and `setup-issue-tracking.sh` with the issue templates |
| 2026-11-18 | The deploy refuses a stale script checkout and keeps base images tagged. The 11-16 and 11-18 deployments are recorded, as is the decision to keep the 2026-11-17 upstream merges, and the guide gains more sections |

## 1.6 What bastion-support does not contain

- **No CI/CD.** Deployments run from an operator's workstation (`docs/reference/DEPLOYING_BASTION_DEV.md`, section "Limits").
- **No infrastructure as code.** The AWS resources were created by hand and are documented in `docs/reference/AWS_DEPLOYMENT.md`.
- **No server-side deployment files.** `~/build/Dockerfile`, `docker-compose.yml`, `Caddyfile`, `.env`, `init.sql` and `lib/` exist only on the EC2 instance. Their roles are described in `docs/reference/AWS_DEPLOYMENT.md` (section "Configuration and commands").
- **No product code.** All product code lives in the three code repositories.
