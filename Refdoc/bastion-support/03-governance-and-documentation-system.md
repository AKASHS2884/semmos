# 3. Governance and Documentation System

This chapter explains how `bastion-support` governs the Bastion project: the rules in `AGENTS.md`, the frontmatter metadata scheme, the documentation index in `docs/README.md`, the GitLab issue templates, the commit conventions as practised in the git history, the (discontinued) spec-driven development process, the `support-scripts/setup-issue-tracking.sh` script that configures issue tracking for the whole `thoriva/bastion` GitLab group, and how the documentation is maintained in practice. It ends with a table of the metadata on every Markdown file in the repository.

Sources read in full for this chapter: `AGENTS.md`, `.gitignore`, `.gitlab/issue_templates/Bug.md`, `.gitlab/issue_templates/Feature.md`, `docs/README.md`, `docs/reference/DOCUMENT_METADATA.md`, `docs/reference/TERMINOLOGY.md`, `docs/reference/SPEC_DRIVEN_DEVELOPMENT.md`, `support-scripts/setup-issue-tracking.sh`, the `setup-issue-tracking.sh` section of `support-scripts/README.md`, the frontmatter of every tracked `.md` file, and `git log` of `bastion-support` (108 commits, 2026-09-15 to 2026-11-18).

## 3.1 Governance at a glance

`bastion-support` governs the project through five mechanisms. None of them is enforced by CI (the repository has no `.gitlab-ci.yml`; the tracked files are listed in chapter 2); they are conventions plus one configuration script.

| Mechanism | Where it lives | What it governs | Enforced by |
|---|---|---|---|
| Agent and author rules | `AGENTS.md:3-5` | Writing style, Markdown wrapping, commit message format | Convention (humans and AI agents read it) |
| Document metadata | `docs/reference/DOCUMENT_METADATA.md` (Properties) | How mature and trustworthy each document is | Convention (frontmatter on each doc) |
| Documentation index | `docs/README.md` | What everyone must read, in which order, and what is deprecated | Convention |
| Issue templates and labels | `.gitlab/issue_templates/*.md`, `support-scripts/setup-issue-tracking.sh` | How bugs and features are filed and triaged across all four repos | GitLab group settings applied by the script |
| Shared vocabulary | `docs/reference/TERMINOLOGY.md` | Names of products, projects, roles and fork concepts | Convention (status `accepted`) |

```mermaid
flowchart TD
    AG["AGENTS.md (style and commit rules)"] --> AUTH["Authors and AI agents"]
    META["DOCUMENT_METADATA.md (frontmatter scheme)"] --> DOCS["docs/*.md"]
    TERM["TERMINOLOGY.md (vocabulary)"] --> DOCS
    IDX["docs/README.md (index and reading order)"] --> DOCS
    AUTH --> DOCS
    AUTH --> COMMITS["Conventional Commits on main"]
    SCRIPT["setup-issue-tracking.sh"] --> GROUP["GitLab group thoriva/bastion"]
    TPL[".gitlab/issue_templates (Bug, Feature)"] --> GROUP
    GROUP --> REPOS["bastion-client, bastion-server, bastion-engine, bastion-support issues"]
```

## 3.2 `AGENTS.md`: the repository rules

`AGENTS.md` is five lines long and has no frontmatter. It was added by Matt Keating on 2026-09-16 (commit `11f0a3b`, "docs: add repository agent instructions") and has not changed since (`git log -- AGENTS.md`). Its three rules apply to people and to AI coding agents alike.

| # | Rule | Source | What it means in practice |
|---|---|---|---|
| 1 | Keep documentation succinct, without unnecessary detail or filler | `AGENTS.md:3` | Short reference pages; the repository's docs favour tables and bullets |
| 2 | Do not hard-wrap Markdown paragraphs; one paragraph per source line, rely on soft wrap | `AGENTS.md:4` | Diffs show whole-paragraph changes; editors must not reflow to 80 columns |
| 3 | Commit messages follow Conventional Commits: `<type>[optional scope][!]: <description>`, concise and imperative; prefer `feat`, `fix`, `docs`, `refactor`, `test`, `build`, `ci`, `chore`; mark breaking changes with `!` or a `BREAKING CHANGE:` footer | `AGENTS.md:5` | See section 3.6 for how well the history follows it |

Compliance with rule 2 is uneven. A scan of the tracked Markdown for paragraphs whose lines break at 55-85 characters finds hard-wrapped prose in `support-scripts/README.md` (for example lines 5-6 and 15-19), `docs/reference/EDGE_HARDENING.md` (for example lines 11-15 and 19-22) and `docs/reference/GUARDRAIL_SEEDING.md` (lines 9-11), with a few instances in `docs/reference/DEPLOYING_BASTION_DEV.md`, `docs/reference/LOCAL_DEVELOPMENT.md` and `docs/reference/AWS_DEPLOYMENT.md`. These were all written after `AGENTS.md` existed (chapter 14 lists this as drift).

The sibling repositories carry their own `AGENTS.md` files (for example `bastion-client/AGENTS.md` and per-package files under `bastion-client/packages/*/AGENTS.md`, and `bastion-engine/AGENTS.md`), so the rule set in `bastion-support/AGENTS.md` governs this repository only; it is not imported by the others.

## 3.3 `.gitignore`

`.gitignore` has two entries: `.DS_Store` (macOS Finder metadata, `.gitignore:1`) and `.build/` (`.gitignore:2`). The first came with the foundational docs commit `47d240f` (2026-09-15); `.build/` was added with `bastion-local.sh` in commit `0b63fa4` (2026-09-25), the scratch directory the local and deploy tooling writes into (chapters 6 and 7).

## 3.4 The document metadata scheme

`docs/reference/DOCUMENT_METADATA.md` defines three YAML frontmatter properties that tell humans and AI agents how mature and reliable a document is. Its stated reason is that the teams "rely heavily on agentic coding" (`docs/reference/DOCUMENT_METADATA.md:11-13`). The document itself is `agent_readable: true`, `precision: high`, `status: proposed` (`docs/reference/DOCUMENT_METADATA.md:1-5`): the scheme is in universal use but has never been marked `accepted`.

### 3.4.1 `agent_readable`

A boolean: is the document reliable and well-formed enough for an AI agent to treat as authoritative context (`docs/reference/DOCUMENT_METADATA.md:19-24`).

| Value | Meaning |
|---|---|
| `true` | Safe for an agent to read and rely on when reasoning about Bastion |
| `false` | Exploratory, incomplete or not ready to be ground truth; may still help human readers |

### 3.4.2 `precision`

How rigorously verified the content is (`docs/reference/DOCUMENT_METADATA.md:26-32`).

| Value | Meaning |
|---|---|
| `low` | Rough or exploratory notes; may contain unverified claims, open questions or placeholders |
| `medium` | Reasonably vetted; may still have gaps or unresolved details |
| `high` | Thoroughly reviewed and verified; can be treated as precise |

### 3.4.3 `status`

Lifecycle state, declared only by "documents that require lifecycle tracking" (`docs/reference/DOCUMENT_METADATA.md:34-42`). `status` is therefore optional; `docs/README.md` omits it.

| Value | Meaning |
|---|---|
| `pre-draft` | Placeholder or AI-generated scaffolding; not yet reviewed or edited by a human owner |
| `draft` | Useful working material that has not been approved |
| `proposed` | Ready for review and approval |
| `accepted` | Approved and governing current work |
| `superseded` | Kept for history but replaced by a named document |

The scheme defines no owner, reviewer or approval step for moving between states. The git history shows exactly one status transition since the scheme was introduced: `docs/reference/SPEC_DRIVEN_DEVELOPMENT.md` went from `draft` to `superseded` on 2026-09-25 (commit `977c625`, "docs: changed status"). Every other document still carries the status it was created with (`git log -G'status:'`).

```mermaid
stateDiagram-v2
    state "pre-draft" as PreDraft
    state "draft" as Draft
    state "proposed" as Proposed
    state "accepted" as Accepted
    state "superseded" as Superseded
    [*] --> PreDraft : scaffolding or AI-generated
    PreDraft --> Draft : human owner edits
    Draft --> Proposed : ready for review
    Proposed --> Accepted : approved
    Accepted --> Superseded : replaced by a named document
    Draft --> Superseded : SPEC_DRIVEN_DEVELOPMENT.md on 2026-09-25
```

The last transition is the only one that has actually happened, and it skipped the intermediate states. The pilot document names no replacement document, which the `superseded` definition requires (`docs/reference/DOCUMENT_METADATA.md:42`).

### 3.4.4 How to read the combination

| Combination | How a support engineer should treat the document | Examples |
|---|---|---|
| `true` / `high` / `accepted` | Authoritative | `TERMINOLOGY.md` |
| `true` / `high` / `draft` | Precise operational record, still evolving; trust scripts where they disagree | `DEPLOYING_BASTION_DEV.md`, `AWS_DEPLOYMENT.md`, `EDGE_HARDENING.md` |
| `true` / `medium` / `accepted` or `proposed` | Good mental model, check details | `SEMOSS_ACCESS_CONTROL.md`, `SEMOSS_PLATFORM_OVERVIEW.md` |
| `true` / `low` / `pre-draft` | Agents may read it, but contents are unreviewed | `DEVELOPER_ONBOARDING.md` |
| `false` / `low` / `pre-draft` or `superseded` | Do not rely on it | `PRODUCT_VISION.md`, `SPEC_DRIVEN_DEVELOPMENT.md` |

## 3.5 The documentation index (`docs/README.md`)

`docs/README.md` is the entry point to the documentation (`agent_readable: true`, `precision: medium`, no `status`, `docs/README.md:1-4`). It is the most frequently edited governance file: 13 non-merge commits between 2026-09-15 and 2026-11-12 by both maintainers (`git log -- docs/README.md`). It groups documents into four lists, each in suggested reading order.

| Section | Audience | Documents (in order) | Source |
|---|---|---|---|
| Required reading | All product and engineering staff | Terminology; Document metadata; SEMOSS platform overview; SEMOSS access control model; Product vision and strategy (marked *pre-draft*); Alpha 1 roadmap; Fork strategy; Branch strategy; Release strategy; Style guide | `docs/README.md:10-23` |
| Required reading (engineering) | Engineering staff | Developer onboarding; AWS deployment; Deploying Bastion to bastion-dev; Running Bastion locally; Edge hardening; Bastion's changes vs SEMOSS 6.0.0; Guardrail seeding | `docs/README.md:25-35` |
| Guides | Anyone building apps | Vibe coding with Bastion (HTML, open in a browser) | `docs/README.md:37-39` |
| Deprecated (no longer valid/in use) | History only | Spec-driven development (OpenSpec pilot) | `docs/README.md:41-43` |

How the index is structured and grew:

- Directory layout follows document kind: `docs/` root for broad documents (vision, onboarding), `docs/fork/` for fork and branch strategy, `docs/product/` for roadmaps, `docs/reference/` for reference material, `docs/reference/design-system/` and `docs/reference/guardrail-seeding/` for assets, and `docs/guides/` for the HTML guide. `RELEASE_STRATEGY.md` was moved from `docs/` into `docs/reference/` on 2026-09-16 (commit `516fb29`, "docs: moves file to appropriate directory").
- The "Deprecated" section was created on 2026-09-21 when the spec-driven pilot was discontinued (commit `429d0ce`).
- The split into all-staff and engineering reading lists, and the entries for the deploy runbook, local development, edge hardening and Bastion's changes vs 6.0.0, were added in the 2026-11-12 refresh after SEMOSS 6.0.0 (commit `69257c2`).
- Every tracked `.md` under `docs/` is linked from the index. Files outside `docs/` (`AGENTS.md`, `support-scripts/README.md`, the issue templates) and the non-Markdown assets (the design-system PDF, `gradients.css`, `sample_guardrail.py`) are not indexed there; they are reached from the documents that use them.
- Three documents about resource-creation fields (`docs/reference/resource-info/agent-fields.md`, `guardrail-fields.md`, `skill-fields.md`) were added and removed on the same day, 2026-10-06 (commits `d343d44` and `4e25ac2`, "docs: removes docs that will be placed in bastion-client"), so they never entered the index.

## 3.6 Commit conventions in practice

### 3.6.1 What the history shows

The repository has 108 commits: 71 non-merge commits and 37 merge commits (`git log --no-merges` and `git log --merges`). Classifying the 71 non-merge subjects against the `AGENTS.md:5` pattern:

| Type (scope) | Count | Notes |
|---|---|---|
| `docs` (no scope) | 29 | Most of Matt Keating's commits and the large refreshes |
| `docs(guides)` | 6 | The vibe-coding HTML guide, 2026-11-12 and 2026-11-18 |
| `docs(deploy)` | 5 | Deployment records |
| `docs(aws)` | 2 | AWS access and edge rules |
| `docs(specs)`, `docs(fork)`, `docs(design)`, `docs(deployment)` | 1 each | `docs(deployment)` and `docs(deploy)` are two spellings of one scope |
| `fix(deploy)` | 5 | Deploy script fixes |
| `fix(support)` | 2 | SSH access and AWS profile fixes |
| `fix(scripts)` | 1 | `analytics-demo.sql` login fix |
| `feat(scripts)` | 4 | Demo data and `setup-issue-tracking.sh` |
| `feat(deploy)` | 3 | Deploy overlay features |
| `feat` (no scope) | 2 | Notifications and overlay API check |
| `chore(deploy)`, `chore` | 1 each | Playground removal, moving the access utility |
| `tools` | 1 | `tools: add bastion-local.sh ...` (2026-09-25); `tools` is not one of the preferred types |
| Not conventional | 5 | `Initial commit` (2026-09-15, before `AGENTS.md`), `Edit SEMOSS_ACCESS_CONTROL.md` (2026-09-18, GitLab web editor), and three on 2026-09-29/30 (`Run only the client for local Cowork...`, `Always rebuild the client...`, `Add a script that re-allows your SSH...`) |

No commit uses `!` or a `BREAKING CHANGE:` footer. Documentation dominates: 46 of the 71 non-merge commits are a `docs` type.

### 3.6.2 Branches and merge requests

Two working styles coexist (`git log --first-parent`):

- Matt Keating (16 commits) and Matthew Keating (2 commits; a second author name, probably the same person using the GitLab web editor, since one subject is the editor default `Edit SEMOSS_ACCESS_CONTROL.md`) commit directly to `main`.
- Ragesh Kizhakeyil (53 commits) works on short-lived branches merged through GitLab merge requests; all 37 merge commits are his, with GitLab's default subject `Merge branch '<branch>' into 'main'`. Branch names mirror commit types: `docs/` (20 merges), `fix/` (7), `feat/` (6), `chore/` (2) and `tools/` (2), for example `docs/deploy-record-2026-10-02`, `fix/deploy-upstream-base`, `chore/issue-tracking-setup`.

Only `main` exists locally and on `origin` (`git branch -a`); no merged branch remains.

```mermaid
flowchart LR
    MK["Matt Keating: product and reference docs"] -->|"direct commit"| MAIN["main"]
    RK["Ragesh Kizhakeyil: ops docs and scripts"] --> BR["branch type/slug"]
    BR --> MR["GitLab merge request"]
    MR -->|"Merge branch ... into main"| MAIN
```

## 3.7 Issue templates

The two templates were added on 2026-11-13 together with `setup-issue-tracking.sh` (commit `5be1195`, "feat(scripts): set up issue tracking labels, templates and boards"). The script makes `bastion-support` the group's file-template project, so these templates appear in the issue form of every project in `thoriva/bastion`, not only in `bastion-support` (`support-scripts/setup-issue-tracking.sh:104-110`, `support-scripts/README.md:15-19`). None of the sibling repositories has its own `.gitlab/issue_templates` (`git ls-files` in each).

### 3.7.1 `Bug.md`

| Part | Content | Source |
|---|---|---|
| Routing note (HTML comment) | File the bug in the repo that owns the code; if unsure, file it in `bastion-support` and triage will move it | `.gitlab/issue_templates/Bug.md:1` |
| What happened | Free text | `.gitlab/issue_templates/Bug.md:3` |
| What you expected | Free text | `.gitlab/issue_templates/Bug.md:5` |
| Steps to reproduce | Numbered list | `.gitlab/issue_templates/Bug.md:7-9` |
| Where | Server (`bastion-dev`, `bastion-demo` or local) and version or commit | `.gitlab/issue_templates/Bug.md:11-13` |
| Quick action | `/label ~"type::bug" ~needs-triage` | `.gitlab/issue_templates/Bug.md:15` |

### 3.7.2 `Feature.md`

| Part | Content | Source |
|---|---|---|
| Routing note (HTML comment) | Features and enhancements live in `bastion-support`; for an improvement to something that exists, change the label to `~"type::enhancement"` | `.gitlab/issue_templates/Feature.md:1` |
| Problem | Who needs this, and why | `.gitlab/issue_templates/Feature.md:3-5` |
| Proposed behaviour | Free text | `.gitlab/issue_templates/Feature.md:7` |
| Acceptance criteria | Checklist | `.gitlab/issue_templates/Feature.md:9-11` |
| Components | Tick `server`, `engine`, `client`, `infra`; triage adds the matching `component:` labels | `.gitlab/issue_templates/Feature.md:13-20` |
| Quick action | `/label ~"type::feature" ~needs-triage` | `.gitlab/issue_templates/Feature.md:22` |

The routing rule is asymmetric: bugs go to the repo that owns the code, while features and enhancements are centralised in `bastion-support`. Both templates apply `needs-triage`, which feeds the Triage board created by the script (section 3.9.6).

```mermaid
flowchart TD
    REPORTER["Reporter"] --> KIND{"Bug or feature?"}
    KIND -->|"Bug, owning repo known"| OWN["Issue in bastion-client, -server or -engine using Bug template"]
    KIND -->|"Bug, repo unknown"| SUP1["Issue in bastion-support using Bug template"]
    KIND -->|"Feature or enhancement"| SUP2["Issue in bastion-support using Feature template"]
    OWN --> LBL["Labels type::bug and needs-triage"]
    SUP1 --> LBL
    SUP2 --> LBL2["Labels type::feature or type::enhancement and needs-triage"]
    LBL --> TRIAGE["Triage board: needs-triage list"]
    LBL2 --> TRIAGE
    TRIAGE --> SET["Triage sets priority, component, epic, milestone and moves the issue if needed"]
    SET --> PRI["Triage board priority lists"]
    SET --> COMP["Components board"]
    SET --> LOAD["Team load board by assignee"]
```

## 3.8 Spec-driven development (discontinued pilot)

`docs/reference/SPEC_DRIVEN_DEVELOPMENT.md` describes an OpenSpec pilot. It is `agent_readable: false`, `precision: low`, `status: superseded` (`docs/reference/SPEC_DRIVEN_DEVELOPMENT.md:1-5`) and opens with a "Discontinued" callout: the team may revisit spec-driven development when the product is more mature or stable (`docs/reference/SPEC_DRIVEN_DEVELOPMENT.md:9-10`). It is listed under "Deprecated" in the index (`docs/README.md:41-43`). History: added 2026-09-17 (`8e70bb9`), reading order added and pilot discontinued 2026-09-21 (`0020f81`, `429d0ce`), status changed to `superseded` 2026-09-25 (`977c625`), all by Matt Keating. No `openspec/` or `.agents/` directory is tracked in any of the four repositories (`git ls-files`), so the pilot left no artifacts in code. The process is documented here because the document is still in the repository and may be revived.

### 3.8.1 Goal and tool choice

The intent was to make behaviour explicit before implementation and keep a description of system behaviour in sync with what ships, with specs eventually the single source of truth (`docs/reference/SPEC_DRIVEN_DEVELOPMENT.md:14-19`). The team compared Spec Kit and OpenSpec and chose OpenSpec (`docs/reference/SPEC_DRIVEN_DEVELOPMENT.md:23-30`):

| Attribute | Spec Kit | OpenSpec |
|---|---|---|
| Spec structure | Dispersed across files per feature | Unified single source of truth document |
| Iteration speed | Comprehensive, more structured phases | Lightweight, less structure |
| Project fit | Greenfield, complex multi-feature | Brownfield, legacy modernisation, incremental |
| Integration | GitHub-native, extension system | Repository-agnostic, AI-agent focused |

OpenSpec is installed per repository as skills under `.agents/skills/`, plus an optional CLI for validation (`docs/reference/SPEC_DRIVEN_DEVELOPMENT.md:51-58`).

### 3.8.2 When to write a spec

| Write a spec for | Do not write a spec for |
|---|---|
| A new user-facing capability or workflow | Documentation-only edits |
| A change to an interaction, validation rule, permission, API contract or error response | Code structure and library choices |
| A security, privacy, reliability or compatibility constraint | Code cleanup with no behaviour change |
| A bug fix that changes expected behaviour and needs regression protection | Dependency maintenance with no behaviour change; trivial fixes already covered by a spec |

Source: `docs/reference/SPEC_DRIVEN_DEVELOPMENT.md:32-49`.

### 3.8.3 The loop: stages, artifacts and who does what

| Step | Command | Context | Artifacts | Who | Commit |
|---|---|---|---|---|---|
| 1. Explore | `/openspec-explore` | Fresh session | None (exploration) | Developer with an AI agent | none |
| 2. Propose | `/openspec-propose` | Same session | `proposal.md`, `specs/` (delta specs), `design.md`, `tasks.md` | Developer with the agent | none |
| 3. Review | n/a | Same session | Reviewed proposal; optional `openspec validate <change-id> --strict` | At least one teammate reviews and accepts proposals and delta specs | `docs` commit of the plan files |
| 4. Apply | `/openspec-apply-change` | Fresh session | Code changes, `tasks.md` boxes checked | Developer with the agent | usually `feat` |
| 5. Archive | `/openspec-archive-change` | Same session as Apply | Main specs updated, change folder moved to the archive; optional `openspec validate --archived` | Developer | `docs` commit |

Sources: the step table at `docs/reference/SPEC_DRIVEN_DEVELOPMENT.md:71-77`; artifact reading order `proposal.md` (why and what), `specs/` (left as "???" in the document), `design.md` (technical approach), `tasks.md` (implementation checklist) at `docs/reference/SPEC_DRIVEN_DEVELOPMENT.md:79-86`; validation at `docs/reference/SPEC_DRIVEN_DEVELOPMENT.md:88-96`; review rule at `docs/reference/SPEC_DRIVEN_DEVELOPMENT.md:98-104`. The document stresses archiving after implementation, because that is what keeps the specs in sync with the code (`docs/reference/SPEC_DRIVEN_DEVELOPMENT.md:62-63`), and warns not to treat AI-generated artifacts as approved merely because they validate (`docs/reference/SPEC_DRIVEN_DEVELOPMENT.md:102`).

```mermaid
flowchart LR
    S1["1 Explore (fresh session)"] --> S2["2 Propose: proposal.md, specs, design.md, tasks.md"]
    S2 --> S3["3 Review by a teammate, docs commit"]
    S3 -->|"optional"| V1["openspec validate change-id --strict"]
    S3 --> S4["4 Apply (fresh session), feat commit"]
    S4 --> S5["5 Archive: update main specs, docs commit"]
    S5 -->|"optional"| V2["openspec validate --archived"]
```

## 3.9 `setup-issue-tracking.sh` walkthrough

### 3.9.1 Purpose and usage

`support-scripts/setup-issue-tracking.sh` (122 lines, added 2026-11-13 in commit `5be1195`) configures issue tracking for the `thoriva/bastion` GitLab group: the label families, `bastion-support` as the group's issue-template project, and the Triage, Components and Team load boards (`support-scripts/setup-issue-tracking.sh:2-4`). It is a dry run by default and only reads; `APPLY=1` makes the changes; it is safe to re-run because every step skips what exists (`support-scripts/setup-issue-tracking.sh:6-7`).

```bash
# Dry run: prints "would: ..." for each change
bash support-scripts/setup-issue-tracking.sh
# Apply the changes
APPLY=1 bash support-scripts/setup-issue-tracking.sh
# Restrict the Team load board to named users
TEAM_USERS="alice bob" APPLY=1 bash support-scripts/setup-issue-tracking.sh
```

It creates no milestones and no epics. The `needs-triage` label's description tells triagers to set "priority, components, epic, milestone" (`support-scripts/setup-issue-tracking.sh:92`), but the script only provides labels and boards.

### 3.9.2 Requirements

| Need | Why | Source |
|---|---|---|
| `bash` with `set -euo pipefail` | Any failed command or unset variable aborts the run | `support-scripts/setup-issue-tracking.sh:1,10` |
| `glab` authenticated to the GitLab host | Every read and write is a `glab api` REST or GraphQL call | throughout |
| `jq` | URL-encoding (`@uri`) and JSON parsing | `support-scripts/setup-issue-tracking.sh:17` and throughout |
| `grep`, `tr`, `head` | Label and list matching, lowercasing, trimming output | `support-scripts/setup-issue-tracking.sh:20,27,74,94` |
| GitLab rights to manage group labels, boards and group settings, and project labels and issues in `bastion-client` and `bastion-engine` | The calls it makes (the required role is not stated in the script) | `support-scripts/setup-issue-tracking.sh:34,42,47,55,57,69,79,109` |

### 3.9.3 Variables

| Variable | Default | Effect | Source |
|---|---|---|---|
| `GITLAB_HOST` | `code.build.smoothglue.io` | Exported so `glab` talks to this host | `support-scripts/setup-issue-tracking.sh:12` |
| `GROUP` | `thoriva/bastion` | Group path; project paths are derived from it | `support-scripts/setup-issue-tracking.sh:13` |
| `APPLY` | `0` | `1` performs changing calls; anything else prints them | `support-scripts/setup-issue-tracking.sh:14,19-21` |
| `TEAM_USERS` | empty | Space-separated usernames for the Team load board; empty means active group members with access level 30 (Developer) or higher whose username does not match `console` or `bot` | `support-scripts/setup-issue-tracking.sh:8-9,15,113-116` |
| `G`, `CLIENT`, `ENGINE` | derived | URL-encoded paths of the group, `bastion-client` and `bastion-engine` | `support-scripts/setup-issue-tracking.sh:23-25` |
| `GROUP_LABELS` | derived | Snapshot of the group's own label names (first 100, ancestors excluded), taken once at start | `support-scripts/setup-issue-tracking.sh:26` |

### 3.9.4 Helper functions

| Function | What it does | Idempotency check | Source |
|---|---|---|---|
| `enc` | URL-encodes a string with `jq @uri` | n/a | `:17` |
| `log` | Writes to stderr | n/a | `:18` |
| `run` | With `APPLY=1` logs `+ cmd`, runs it and prints the first 300 bytes of the response; otherwise logs `would: cmd` | n/a | `:19-21` |
| `has_group_label` | Exact-line match against the `GROUP_LABELS` snapshot | n/a | `:27` |
| `project_label_id` | Looks up a project label id by exact name | n/a | `:28-30` |
| `new_label name color description` | Creates a group label | Skips if the group label exists | `:32-35` |
| `promote project old new color` | Renames a project label to `new` with `color`, then promotes it to a group label | Skips if `new` is already a group label; if `old` is gone but `new` exists as a project label (renamed by an earlier run), only promotes; if neither exists, logs `skip` | `:37-48` |
| `merge_into project old new` | For every issue (all states, first 100) carrying project label `old`, adds group label `new` and removes `old`, then deletes the project label | Logs `ok` and stops if `old` no longer exists | `:50-58` |
| `board_id name` | Finds a group board id by name | n/a | `:60` |
| `board_lists id` | GraphQL query returning the label titles and assignee usernames of a board's lists | n/a | `:61-64` |
| `board name spec...` | Creates the board if missing, then adds one list per `label:<name>` or `user:<username>` spec | Skips lists whose label title or username already exists on the board; in a dry run, a board that does not exist yet reports `would: add` for each list | `:65-85` |

### 3.9.5 Phase by phase

The run prints a banner naming the group, host and mode (`support-scripts/setup-issue-tracking.sh:87`), then three phases.

**Phase 1, labels** (`support-scripts/setup-issue-tracking.sh:89-102`):

| Label | Colour | How it is made | Description or origin |
|---|---|---|---|
| `type::enhancement` | `#2F7F9E` | `new_label` | "Improves an existing capability" |
| `component:server`, `component:engine`, `component:client`, `component:infra` | `#1F4EBE` | `new_label` (loop) | "Code or infrastructure this work changes" |
| `needs-triage` | `#EF7B45` | `new_label` | "Not triaged yet: set priority, components, epic, milestone" |
| `resource:agents`, `resource:apps`, `resource:databases`, `resource:functions`, `resource:guardrails`, `resource:models`, `resource:skills`, `resource:storage` | `#525252` | `promote` from `bastion-client` project labels `Agents`, `Apps`, ... `Storage` (lowercased with `tr`) | Existing client labels become group labels |
| `area:administration`, `area:cowork`, `area:resources`, `area:user-settings` | `#717171` | `promote` from `bastion-client` labels `Administration`, `Cowork`, `Resources`, `User Settings` | Existing client labels become group labels |
| `security` | `#831345` | `promote` from `bastion-engine` label `security` (same name, so promoted without a rename) | Existing engine label becomes a group label |
| `type::bug` | n/a | `merge_into` from `bastion-engine` label `bug` | Engine issues relabelled, then project label `bug` deleted |
| `type::maintenance` | n/a | `merge_into` from `bastion-engine` label `tech-debt` | Engine issues relabelled, then project label `tech-debt` deleted |

Labels the script relies on but never creates: `type::bug` and `type::maintenance` (targets of `merge_into`), `type::feature` (applied by `Feature.md:22`), and `priority::high`, `priority::medium`, `priority::low` (lists on the Triage board, `:118`). `support-scripts/README.md:15-16` says the script sets up the `type::` and `priority::` labels; the script creates only `type::enhancement`. These labels must already exist at group level (the board step looks each label up with `GET groups/:id/labels/:name`, `:78`).

**Phase 2, issue templates** (`support-scripts/setup-issue-tracking.sh:104-110`): reads the `bastion-support` project id, reads the group's `file_template_project_id`, and if they differ sets the group's `file_template_project_id` to `bastion-support`. This is how `.gitlab/issue_templates/Bug.md` and `Feature.md` become available to every project in the group.

**Phase 3, boards** (`support-scripts/setup-issue-tracking.sh:112-122`):

| Board | Lists created | Purpose |
|---|---|---|
| Development | none | General development board; the script ends by telling the operator to add Status lists (To do, In progress) by hand from Add list, Status (`:122`) |
| Triage | `needs-triage`, `priority::high`, `priority::medium`, `priority::low` | Untriaged intake, then work by priority |
| Components | `component:server`, `component:engine`, `component:client`, `component:infra` | Work by part of the system |
| Team load | One assignee list per `TEAM_USERS` user | Work in flight per person |

Label lists are created with REST (`POST groups/:id/boards/:board/lists` with `label_id`, `:78-79`); assignee lists use the GraphQL `boardListCreate` mutation with the user's global id (`:80-82`).

```mermaid
flowchart TD
    START["Start: set -euo pipefail, read GITLAB_HOST, GROUP, APPLY, TEAM_USERS"] --> SNAP["Encode paths and snapshot group labels"]
    SNAP --> L1["new_label: type::enhancement, component x4, needs-triage"]
    L1 --> L2["promote client labels to resource:* and area:*"]
    L2 --> L3["promote engine label security"]
    L3 --> L4["merge_into engine bug to type::bug and tech-debt to type::maintenance"]
    L4 --> T1{"Group template project is bastion-support?"}
    T1 -->|"yes"| B0["ok"]
    T1 -->|"no"| T2["PUT group file_template_project_id"]
    T2 --> B0
    B0 --> U{"TEAM_USERS set?"}
    U -->|"no"| U2["Derive active Developer+ members, excluding bots"]
    U -->|"yes"| BD
    U2 --> BD["board Development, Triage, Components, Team load"]
    BD --> MAN["Print manual step: add Status lists to Development"]
    MODE{"APPLY = 1?"}
    L1 -.-> MODE
    MODE -.->|"yes"| DO["Run the call, print 300 bytes of response"]
    MODE -.->|"no"| SAY["Print would: call"]
```

### 3.9.6 API calls

| Method | Endpoint | Purpose | Changes state | Source |
|---|---|---|---|---|
| GET | `groups/:g/labels?per_page=100&include_ancestor_groups=false` | Snapshot group labels | no | `:26` |
| GET | `projects/:p/labels?per_page=100&include_ancestor_groups=false` | Find a project label id | no | `:29` |
| POST | `groups/:g/labels` (`name`, `color`, `description`) | Create a group label | yes | `:34` |
| PUT | `projects/:p/labels/:id` (`new_name`, `color`) | Rename a project label | yes | `:42` |
| PUT | `projects/:p/labels/:id/promote` | Promote a project label to the group | yes | `:47` |
| GET | `projects/:p/issues?state=all&per_page=100&labels=:old` | Issues to relabel | no | `:54` |
| PUT | `projects/:p/issues/:iid` (`add_labels`, `remove_labels`) | Relabel an issue | yes | `:55` |
| DELETE | `projects/:p/labels/:id` | Delete the old project label | yes | `:57` |
| GET | `projects/thoriva%2Fbastion%2Fbastion-support` | Template project id | no | `:105` |
| GET | `groups/:g?with_projects=false` | Current `file_template_project_id` | no | `:106` |
| PUT | `groups/:g` (`file_template_project_id`) | Set the template project | yes | `:109` |
| GET | `groups/:g/members/all?per_page=100` | Default Team load users | no | `:114` |
| GET | `groups/:g/boards` | Find a board by name | no | `:60` |
| POST | `groups/:g/boards` (`name`) | Create a board | yes | `:69` |
| GraphQL query | `group { board { lists { label assignee } } }` | Existing lists on a board | no | `:62` |
| GET | `groups/:g/labels/:name` | Label id for a label list | no | `:78` |
| POST | `groups/:g/boards/:id/lists` (`label_id`) | Add a label list | yes | `:79` |
| GET | `users?username=:u` | User id for an assignee list | no | `:81` |
| GraphQL mutation | `boardListCreate(boardId, assigneeId)` | Add an assignee list | yes | `:82` |

### 3.9.7 Idempotency, failure and rollback

| Situation | Behaviour | Source |
|---|---|---|
| Re-run after a full apply | Every step logs `ok:`; no changing call is made | `:33,39,53,74,107` |
| Run interrupted between rename and promote | Next run finds the renamed project label and only promotes it | `:43-46` |
| Client label already gone and never renamed | Logs `skip: no label ...` and continues | `:45` |
| Board missing in a dry run | Logs `would:` for the board and each list; no list ids are looked up | `:68-75` |
| Any `glab` call fails (auth, permissions, 404 on a missing `priority::` label, 409 on a duplicate) | `set -euo pipefail` aborts the run; the steps already applied stay applied | `:10` |
| More than 100 group labels, labelled issues, members or boards on one page | Only the first page is read (`per_page=100`, no pagination); `merge_into` would relabel at most 100 issues and then delete the old label | `:26,29,54,114` |
| Rollback | None is provided; renames, promotions, deletions of project labels and the template-project setting have to be reversed by hand in GitLab | script has no undo path |

## 3.10 How the documentation is maintained

There is no documented owner, review step or schedule for the documentation (no `CODEOWNERS`, no CI). The git history shows how it is maintained in practice.

| Maintainer | Non-merge commits | Active | Main areas | Style |
|---|---|---|---|---|
| Matt Keating (plus two commits as "Matthew Keating") | 18 | 2026-09-15 to 2026-10-06 | Foundational docs, metadata scheme, terminology, platform overview, access control, product vision, Alpha 1 roadmap, release strategy, spec-driven pilot, design system, `AGENTS.md` | Direct commits to `main` |
| Ragesh Kizhakeyil | 53 | 2026-09-15 to 2026-11-18 | AWS and deploy docs, deployment records, edge hardening, local development, guardrail seeding, Bastion's changes vs 6.0.0, every script, the vibe-coding guide, issue tracking | Branch plus merge request |

Cadence by ISO week (non-merge commits): W38 19, W39 16, W40 6, W41 9, W42 0, W43 1, W44 1, W45 8, W46 3, W47 8. Since 2026-10-06 every commit is Ragesh Kizhakeyil's, so the product-owned documents (`PRODUCT_VISION.md`, `SEMOSS_PLATFORM_OVERVIEW.md`, `TERMINOLOGY.md`, `DOCUMENT_METADATA.md`, `style-guide.md`) have not changed in six weeks or more, while operational documents are updated with each deployment (deployment-record commits on 2026-09-25, 09-28, 09-30, 10-01, 11-05 and 11-18). Large cross-document refreshes happen after platform events, notably commit `69257c2` on 2026-11-12, which touched 15 files after the move to SEMOSS 6.0.0.

```mermaid
timeline
    title Governance and documentation milestones in bastion-support
    2026-09-15 : Initial commit and foundational docs with metadata scheme and terminology
    2026-09-16 : AGENTS.md added and release strategy added
    2026-09-17 : Spec-driven development pilot documented
    2026-09-21 : Pilot discontinued and Deprecated section added to the index
    2026-09-22 : Alpha 1 roadmap, product vision draft and design system
    2026-09-25 : Pilot status set to superseded and deploy runbook added
    2026-10-06 : Resource-field docs added then removed and last product-doc maintenance
    2026-11-12 : Post SEMOSS 6.0.0 refresh of 15 files and vibe-coding guide
    2026-11-13 : Issue templates and setup-issue-tracking.sh
    2026-11-18 : Latest deployment records and guide updates
```

## 3.11 Metadata of every Markdown file

All 23 tracked `.md` files, with frontmatter as committed, line counts (`wc -l`), first and last non-merge commit dates and authors (`git log --follow`).

| File | `agent_readable` | `precision` | `status` | Lines | Added | Last changed | Commits | Authors |
|---|---|---|---|---|---|---|---|---|
| `AGENTS.md` | none | none | none | 5 | 2026-09-16 | 2026-09-16 | 1 | Matt Keating |
| `.gitlab/issue_templates/Bug.md` | none | none | none | 15 | 2026-11-13 | 2026-11-13 | 1 | Ragesh Kizhakeyil |
| `.gitlab/issue_templates/Feature.md` | none | none | none | 22 | 2026-11-13 | 2026-11-13 | 1 | Ragesh Kizhakeyil |
| `docs/README.md` | `true` | `medium` | none | 43 | 2026-09-15 | 2026-11-12 | 13 | Matt Keating, Ragesh Kizhakeyil |
| `docs/DEVELOPER_ONBOARDING.md` | `true` | `low` | `pre-draft` | 61 | 2026-09-15 | 2026-11-12 | 4 | Matt Keating, Ragesh Kizhakeyil |
| `docs/PRODUCT_VISION.md` | `false` | `low` | `pre-draft` | 93 | 2026-09-15 | 2026-10-06 | 3 | Matt Keating |
| `docs/fork/BRANCH_STRATEGY.md` | `true` | `medium` | `draft` | 109 | 2026-09-15 | 2026-11-18 | 3 | Matt Keating, Ragesh Kizhakeyil |
| `docs/fork/FORK_STRATEGY.md` | `true` | `high` | `proposed` | 77 | 2026-09-15 | 2026-11-18 | 5 | Matt Keating, Ragesh Kizhakeyil |
| `docs/product/alpha-1-roadmap.md` | `true` | `high` | `proposed` | 74 | 2026-09-22 | 2026-11-12 | 3 | Matt Keating, Ragesh Kizhakeyil |
| `docs/reference/AWS_DEPLOYMENT.md` | `true` | `high` | `draft` | 284 | 2026-09-15 | 2026-11-18 | 15 | Ragesh Kizhakeyil |
| `docs/reference/BASTION_CHANGES_VS_V6.md` | `true` | `high` | `draft` | 245 | 2026-11-12 | 2026-11-18 | 2 | Ragesh Kizhakeyil |
| `docs/reference/DEPLOYING_BASTION_DEV.md` | `true` | `high` | `draft` | 414 | 2026-09-25 | 2026-11-18 | 21 | Ragesh Kizhakeyil |
| `docs/reference/DOCUMENT_METADATA.md` | `true` | `high` | `proposed` | 42 | 2026-09-15 | 2026-09-15 | 1 | Matt Keating |
| `docs/reference/EDGE_HARDENING.md` | `true` | `high` | `draft` | 147 | 2026-09-23 | 2026-11-12 | 3 | Ragesh Kizhakeyil |
| `docs/reference/GUARDRAIL_SEEDING.md` | `true` | `high` | `draft` | 117 | 2026-09-23 | 2026-11-12 | 2 | Ragesh Kizhakeyil |
| `docs/reference/LOCAL_DEVELOPMENT.md` | `true` | `high` | `draft` | 58 | 2026-09-25 | 2026-11-12 | 3 | Ragesh Kizhakeyil |
| `docs/reference/RELEASE_STRATEGY.md` | `true` | `high` | `proposed` | 56 | 2026-09-16 | 2026-11-12 | 4 | Matt Keating, Ragesh Kizhakeyil |
| `docs/reference/SEMOSS_ACCESS_CONTROL.md` | `true` | `medium` | `accepted` | 70 | 2026-09-18 | 2026-11-12 | 3 | Matt Keating, Matthew Keating, Ragesh Kizhakeyil |
| `docs/reference/SEMOSS_PLATFORM_OVERVIEW.md` | `true` | `medium` | `proposed` | 113 | 2026-09-15 | 2026-10-06 | 3 | Matt Keating |
| `docs/reference/SPEC_DRIVEN_DEVELOPMENT.md` | `false` | `low` | `superseded` | 110 | 2026-09-17 | 2026-09-25 | 4 | Matt Keating, Matthew Keating |
| `docs/reference/TERMINOLOGY.md` | `true` | `high` | `accepted` | 46 | 2026-09-15 | 2026-09-18 | 2 | Matt Keating |
| `docs/reference/design-system/style-guide.md` | `true` | `medium` | `proposed` | 142 | 2026-09-22 | 2026-09-22 | 1 | Matt Keating |
| `support-scripts/README.md` | none | none | none | 99 | 2026-09-15 | 2026-11-13 | 10 | Ragesh Kizhakeyil |

Summary of the 19 documents under `docs/` that carry frontmatter: `agent_readable` is `true` on 17 and `false` on 2 (`PRODUCT_VISION.md`, `SPEC_DRIVEN_DEVELOPMENT.md`); `precision` is `high` on 11, `medium` on 5 and `low` on 3; `status` is `draft` on 7, `proposed` on 6, `accepted` on 2, `pre-draft` on 2, `superseded` on 1, and absent on `docs/README.md`. Only `TERMINOLOGY.md` and `SEMOSS_ACCESS_CONTROL.md` are `accepted`. The four files outside `docs/` (`AGENTS.md`, the two issue templates and `support-scripts/README.md`) have no frontmatter; the issue templates cannot carry it, because GitLab inserts the file text into the issue body.

## 3.12 Related chapters

- Chapter 2 maps every file; chapter 4 covers the product and platform documents indexed here.
- Chapter 5 covers fork, branch and release strategy (`docs/fork/*`, `RELEASE_STRATEGY.md`).
- Chapter 10 gives the script reference, including `setup-issue-tracking.sh` alongside the other scripts.
- Chapter 14 collects the drift and risks found in this chapter.
