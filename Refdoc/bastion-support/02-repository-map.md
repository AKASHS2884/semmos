# 2. Repository Map

## 2.1 Layout

```
bastion-support/
├── .gitignore                         ignores .DS_Store and .build/
├── .gitlab/issue_templates/
│   ├── Bug.md                         group-wide bug template
│   └── Feature.md                     group-wide feature template
├── AGENTS.md                          rules for authors and AI agents
├── docs/
│   ├── README.md                      required-reading index (the entry point)
│   ├── DEVELOPER_ONBOARDING.md        tooling, dev servers, developer tools
│   ├── PRODUCT_VISION.md              product vision and strategy (pre-draft)
│   ├── fork/
│   │   ├── FORK_STRATEGY.md           why the fork exists, relationship to upstream
│   │   └── BRANCH_STRATEGY.md         branches, tags, upstream reconciliation, protection
│   ├── guides/
│   │   └── vibe-coding-with-bastion.html  end-user guide to building apps (HTML)
│   ├── product/
│   │   └── alpha-1-roadmap.md         Alpha 1 roadmap
│   └── reference/
│       ├── AWS_DEPLOYMENT.md          the AWS servers and how to operate them
│       ├── BASTION_CHANGES_VS_V6.md   server and engine changes on top of SEMOSS 6.0.0
│       ├── DEPLOYING_BASTION_DEV.md   deploy runbook and deployment record
│       ├── DOCUMENT_METADATA.md       frontmatter properties
│       ├── EDGE_HARDENING.md          Caddy rules that stop serving the source tree
│       ├── GUARDRAIL_SEEDING.md       seed one guardrail of each type
│       ├── LOCAL_DEVELOPMENT.md       running the client locally against bastion-dev
│       ├── RELEASE_STRATEGY.md        coordinated product versioning and releases
│       ├── SEMOSS_ACCESS_CONTROL.md   permissions, users, groups, visibility
│       ├── SEMOSS_PLATFORM_OVERVIEW.md  upstream platform concepts
│       ├── SPEC_DRIVEN_DEVELOPMENT.md OpenSpec pilot (superseded)
│       ├── TERMINOLOGY.md             vocabulary
│       ├── design-system/
│       │   ├── style-guide.md         colour, type, spacing, accessibility tokens
│       │   ├── gradients.css          gradient tokens
│       │   └── Thoriva-Design-System-v4.pdf  design system deck (69 MB)
│       └── guardrail-seeding/
│           └── sample_guardrail.py    sample guardrail function
└── support-scripts/
    ├── README.md                      what each script does
    ├── deploy-bastion-dev.sh          deploy client, server and engine to bastion-dev
    ├── check-overlay-api.sh           overlay API compatibility check (runs inside the base image)
    ├── bastion-dev-ssh-access.sh      re-allow SSH after your IP changes
    ├── semoss-access.py               manage named IP rules on the security groups
    ├── bastion-local.sh               start, stop or check the local dev server
    ├── setup-issue-tracking.sh        GitLab labels, templates and boards
    └── analytics-demo.sql             build the analytics_demo database on RDS
```

## 2.2 File catalogue

Line counts and sizes are from `main` at `2ffbc83`. "Added" and "Last changed" come from `git log`. "Status" is the frontmatter `status`, with `precision` in brackets (see [3. Governance and Documentation System](03-governance-and-documentation-system.md)).

### Documentation

| File | Lines | Added | Last changed | Status | Purpose | Chapter |
|---|---|---|---|---|---|---|
| `docs/README.md` | 43 | 2026-09-15 | 2026-11-12 | none (medium) | Required-reading index for all staff and for engineering, the guides, and deprecated docs | 3 |
| `docs/reference/TERMINOLOGY.md` | 46 | 2026-09-15 | 2026-09-18 | accepted (high) | Vocabulary used across the docs | 4, 15 |
| `docs/reference/DOCUMENT_METADATA.md` | 42 | 2026-09-15 | 2026-09-15 | proposed (high) | Defines `agent_readable`, `precision`, `status` | 3 |
| `docs/reference/SEMOSS_PLATFORM_OVERVIEW.md` | 113 | 2026-09-15 | 2026-10-06 | proposed (medium) | Upstream SEMOSS concepts and capabilities | 4 |
| `docs/reference/SEMOSS_ACCESS_CONTROL.md` | 70 | 2026-09-18 | 2026-11-12 | accepted (medium) | Permissions, users and groups, visibility flags | 4 |
| `docs/PRODUCT_VISION.md` | 93 | 2026-09-15 | 2026-10-06 | pre-draft (low) | Product vision and strategy | 4 |
| `docs/product/alpha-1-roadmap.md` | 74 | 2026-09-22 | 2026-11-12 | proposed (high) | Alpha 1 roadmap and where the client has moved on | 4 |
| `docs/fork/FORK_STRATEGY.md` | 77 | 2026-09-15 | 2026-11-18 | proposed (high) | Why the fork exists, relationship to upstream, constraints | 5 |
| `docs/fork/BRANCH_STRATEGY.md` | 109 | 2026-09-15 | 2026-11-18 | draft (medium) | Branch and tag conventions, upstream reconciliation, protection rules | 5 |
| `docs/reference/RELEASE_STRATEGY.md` | 56 | 2026-09-16 | 2026-11-12 | proposed (high) | Coordinated product versioning and release lifecycle | 5 |
| `docs/reference/BASTION_CHANGES_VS_V6.md` | 245 | 2026-11-12 | 2026-11-18 | draft (high) | What bastion-server and bastion-engine change on top of SEMOSS 6.0.0 | 5 |
| `docs/DEVELOPER_ONBOARDING.md` | 61 | 2026-09-15 | 2026-11-12 | pre-draft (low) | DevSecOps tooling, development servers, developer tools | 6 |
| `docs/reference/LOCAL_DEVELOPMENT.md` | 58 | 2026-09-25 | 2026-11-12 | draft (high) | Running the client locally against bastion-dev | 6 |
| `docs/reference/AWS_DEPLOYMENT.md` | 284 | 2026-09-15 | 2026-11-18 | draft (high) | Bastion and SEMOSS dev servers: resources, access, operator reference | 8 |
| `docs/reference/EDGE_HARDENING.md` | 147 | 2026-09-23 | 2026-11-12 | draft (high) | Caddy rules that stop bastion-dev serving its source tree | 8 |
| `docs/reference/DEPLOYING_BASTION_DEV.md` | 414 | 2026-09-25 | 2026-11-18 | draft (high) | Deploy runbook, troubleshooting, base-image moves, deployment record | 9 |
| `docs/reference/GUARDRAIL_SEEDING.md` | 117 | 2026-09-23 | 2026-11-12 | draft (high) | Creating one guardrail of each type and their dependencies | 11 |
| `docs/reference/design-system/style-guide.md` | 142 | 2026-09-22 | 2026-09-22 | proposed (medium) | Colour, typography, spacing, accessibility tokens | 12 |
| `docs/reference/SPEC_DRIVEN_DEVELOPMENT.md` | 110 | 2026-09-17 | 2026-09-25 | superseded (low) | The discontinued OpenSpec pilot | 3 |
| `docs/guides/vibe-coding-with-bastion.html` | 815 | 2026-11-12 | 2026-11-18 | HTML | Building apps with the Assistant on the web and in Bastion Desktop | 12 |
| `AGENTS.md` | 5 | 2026-09-16 | 2026-09-16 | none | Succinct docs, no hard wrapping, Conventional Commits | 3 |
| `.gitlab/issue_templates/Bug.md` | 15 | 2026-11-13 | 2026-11-13 | none | Bug issue template | 3 |
| `.gitlab/issue_templates/Feature.md` | 22 | 2026-11-13 | 2026-11-13 | none | Feature issue template | 3 |
| `support-scripts/README.md` | 99 | 2026-09-15 | 2026-11-13 | none | One section per script, plus usage for `semoss-access.py` | 10 |

### Scripts and assets

| File | Lines | Added | Last changed | Language | Purpose | Chapter |
|---|---|---|---|---|---|---|
| `support-scripts/deploy-bastion-dev.sh` | 246 | 2026-09-25 | 2026-11-18 | Bash | Deploys the merged client, server and engine to bastion-dev | 7, 9, 10 |
| `support-scripts/check-overlay-api.sh` | 70 | 2026-09-25 | 2026-10-29 | Bash | Runs inside the base image and lists members the image's classes have that Bastion's copies lack | 7, 10 |
| `support-scripts/bastion-dev-ssh-access.sh` | 32 | 2026-09-30 | 2026-11-05 | Bash | Moves your named port-22 rule to your current IP, then checks SSH | 8, 10 |
| `support-scripts/semoss-access.py` | 187 | 2026-09-15 | 2026-11-03 | Python | `list`, `add`, `remove` and `selftest` for named IPv4 rules on the security groups | 8, 10 |
| `support-scripts/bastion-local.sh` | 93 | 2026-09-25 | 2026-11-12 | Bash | Start, restart, stop or check the local Bastion client dev server | 6, 10 |
| `support-scripts/setup-issue-tracking.sh` | 122 | 2026-11-13 | 2026-11-13 | Bash | GitLab labels, template project and boards for `thoriva/bastion`; dry run by default | 3, 10 |
| `support-scripts/analytics-demo.sql` | 445 | 2026-11-04 | 2026-11-04 | SQL (PostgreSQL and PostGIS) | Rebuilds the `analytics_demo` database on RDS `bastion-test-db` | 10, 11 |
| `docs/reference/guardrail-seeding/sample_guardrail.py` | 50 | 2026-09-23 | 2026-09-23 | Python | Sample guardrail used by the seeding procedure | 11 |
| `docs/reference/design-system/gradients.css` | 65 | 2026-09-22 | 2026-09-22 | CSS | Gradient design tokens | 12 |
| `docs/reference/design-system/Thoriva-Design-System-v4.pdf` | binary | 2026-09-22 | 2026-09-22 | PDF, 69 MB | Thoriva Design System v4 deck | 12 |
| `.gitignore` | 2 | 2026-09-15 | n/a | text | Ignores `.DS_Store` and `.build/` | 3 |

## 2.3 How the files reference each other

The arrows follow the Markdown links in the files. `docs/README.md` links to every document except the scripts README, which `AWS_DEPLOYMENT.md` and the deploy runbook reach.

```mermaid
flowchart LR
  IDX["docs/README.md"]
  subgraph ALL["Required reading: all staff"]
    TERM["TERMINOLOGY"]
    META["DOCUMENT_METADATA"]
    PLAT["SEMOSS_PLATFORM_OVERVIEW"]
    ACL["SEMOSS_ACCESS_CONTROL"]
    VIS["PRODUCT_VISION"]
    ROAD["alpha-1-roadmap"]
    FORK["FORK_STRATEGY"]
    BR["BRANCH_STRATEGY"]
    REL["RELEASE_STRATEGY"]
    STY["style-guide"]
  end
  subgraph ENGR["Required reading: engineering"]
    ONB["DEVELOPER_ONBOARDING"]
    AWS["AWS_DEPLOYMENT"]
    DEP["DEPLOYING_BASTION_DEV"]
    LOC["LOCAL_DEVELOPMENT"]
    EDGE["EDGE_HARDENING"]
    CHG["BASTION_CHANGES_VS_V6"]
    GRD["GUARDRAIL_SEEDING"]
  end
  subgraph SCR["support-scripts"]
    SR["README.md"]
    DS["deploy-bastion-dev.sh"]
    CO["check-overlay-api.sh"]
    BL["bastion-local.sh"]
    AD["analytics-demo.sql"]
  end
  IDX --> ALL
  IDX --> ENGR
  IDX --> GUIDE["vibe-coding-with-bastion.html"]
  IDX --> SDD["SPEC_DRIVEN_DEVELOPMENT (deprecated)"]
  BR --> FORK
  FORK --> DEP
  ACL --> CHG
  ACL --> PLAT
  ONB --> AWS
  EDGE --> AWS
  AWS --> DEP
  AWS --> CHG
  AWS --> SR
  AWS --> DS
  AWS --> AD
  DEP --> AWS
  DEP --> DS
  DEP --> CO
  LOC --> BL
  SR --> AWS
  SR --> DEP
  SR --> LOC
  STY --> PDF["Thoriva-Design-System-v4.pdf"]
  STY --> CSS["gradients.css"]
```

## 2.4 How the scripts depend on each other and on outside systems

```mermaid
flowchart LR
  DS["deploy-bastion-dev.sh"] -- "scp, then runs in a base-image container" --> CO["check-overlay-api.sh"]
  SSH["bastion-dev-ssh-access.sh"] -- "add rule" --> SA["semoss-access.py"]
  SA -- "AWS CLI, profile aws-code-deploy" --> SG["EC2 security groups"]
  DS -- "git fetch, archive" --> REPOS["engine, server, client checkouts"]
  DS -- "ssh, scp" --> EC2["bastion-dev ~/build"]
  BL -- "pnpm dev" --> CLIENT["bastion-client checkout"]
  BL["bastion-local.sh"]
  SIT["setup-issue-tracking.sh"] -- "glab api" --> GL["GitLab group thoriva/bastion"]
  AD["analytics-demo.sql"] -- "psql run on bastion-dev" --> RDS["RDS bastion-test-db"]
```

## 2.5 Which file answers which question

| Question | File |
|---|---|
| What should I read first? | `docs/README.md` |
| What does a term mean? | `docs/reference/TERMINOLOGY.md` |
| What does `status: draft` or `precision: low` mean? | `docs/reference/DOCUMENT_METADATA.md` |
| Why do we fork SEMOSS, and what may we change? | `docs/fork/FORK_STRATEGY.md` |
| Which branch do I branch from and merge to? How do upstream merges work? | `docs/fork/BRANCH_STRATEGY.md` |
| How are versions numbered and released? | `docs/reference/RELEASE_STRATEGY.md` |
| What does Bastion change in the server and engine? | `docs/reference/BASTION_CHANGES_VS_V6.md` |
| What is on AWS, and how do I get in? | `docs/reference/AWS_DEPLOYMENT.md` |
| How do I deploy bastion-dev and roll back? What was deployed when? | `docs/reference/DEPLOYING_BASTION_DEV.md` |
| Why is a path blocked by Caddy? | `docs/reference/EDGE_HARDENING.md` |
| How do I run the client locally? | `docs/reference/LOCAL_DEVELOPMENT.md`, `support-scripts/bastion-local.sh` |
| How do I create test guardrails? | `docs/reference/GUARDRAIL_SEEDING.md` |
| Which colours and fonts are allowed? | `docs/reference/design-system/style-guide.md` |
| How does a user build an app with the Assistant? | `docs/guides/vibe-coding-with-bastion.html` |
| My SSH to bastion-dev times out | `support-scripts/bastion-dev-ssh-access.sh` |
| How do I file a bug or feature? | `.gitlab/issue_templates/*` |
