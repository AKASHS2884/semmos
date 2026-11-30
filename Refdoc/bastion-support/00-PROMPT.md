# Prompt: bastion-support Knowledge Base

## Goal

Produce a complete, evidence-based knowledge base for the `C:\Bastion\bastion-support` repository and publish it as **one separate Word document**, `C:\Bastion\Refdoc\Bastion-Support-Knowledge-Base.docx`, alongside the existing Bastion knowledge base. The reader is the person who will support the Bastion project. After reading, or searching, the document they must be able to answer:

- What bastion-support is, why it exists, and how it manages the other three repositories (`bastion-engine`, `bastion-server`, `bastion-client`).
- What every file and script in the repository is, what it does, how it does it (step by step), what it reads and writes, what it needs, and how it fails.
- How Bastion is built, packaged and deployed end to end: from merged code, through the overlay on the upstream SEMOSS image, to the running bastion-dev server on AWS.
- How the fork of SEMOSS is managed: branches, releases, upstream merges, and the changes Bastion carries.
- How to operate, troubleshoot, roll back and extend all of it.

## Ground rules

1. **Evidence only.** Every statement comes from a file in `bastion-support`, its git history, or a cross-check in the sibling repositories. Cite the source as `path:line` or `path` (section). Do not invent hosts, IDs, versions or behaviours. Where a document and a script disagree, say so and trust the script.
2. **Read everything.** All 35 tracked files, including `.gitignore`, `.gitlab/issue_templates/*`, `AGENTS.md`, the HTML guide, the CSS and the Python sample. Sample the 69 MB design-system PDF (cover, contents and representative pages).
3. **Do not modify** `bastion-support`, the other repositories, or the existing files in `C:\Bastion\Refdoc`. New sources go only in `C:\Bastion\Refdoc\bastion-support\`. The one new Word file goes in `C:\Bastion\Refdoc\`.
4. **No secrets.** Don't reproduce passwords, keys or tokens. Account IDs, instance IDs, hostnames and IP addresses that the repository already documents may be quoted, because the reader operates these systems.
5. **Explain the how.** For scripts, walk through the logic in order: inputs, environment variables and defaults, each phase, the commands it runs locally and remotely, what it checks, its exit conditions, its outputs, and the rollback.
6. **Diagrams.** Use Mermaid (flowchart, sequence, state, gantt or timeline as appropriate). Each diagram must parse in Mermaid 11. Don't use `;` inside sequence messages, keep node IDs alphanumeric, and quote labels that contain punctuation.
7. **Searchable.** Use consistent headings and terms (see the glossary), name each file in full where it is discussed, and end with a support Q&A and an index of files to chapters.

## Phases

| Phase | Work |
|---|---|
| 0. Inventory | List every tracked file with size and line count. Read the git history: authors, commit types, timeline, merged branches. |
| 1. Deep analysis | Analyse the files in five parallel streams: (A) governance, documentation system and product context; (B) fork, branch and release management and the changes against v6; (C) the AWS environment, edge hardening and the deploy runbook; (D) every script, line by line, and the end-to-end build and deploy pipeline; (E) onboarding, local development, guardrails, demo data, the design system and the guides. Each stream also returns support Q&A, and gaps and risks. |
| 2. Synthesis | Write the overview, the repository map, the support playbook, gaps and risks, and the glossary and index. Cross-link the chapters. |
| 3. Verify | Check that every file is covered, every Mermaid block parses, every internal link resolves, and that there are no secrets. |
| 4. Publish | Render the diagrams and build the single Word document, with title page, table of contents, numbered chapters, tables and diagrams. Refresh the table of contents in Word, export a PDF for visual QA, and inspect sample pages. |

## Deliverables (in reading order)

| # | File | Content |
|---|---|---|
| — | `README.md` | Introduction, how to read and search this document, and its relation to the main knowledge base |
| 01 | `01-overview-and-role.md` | What bastion-support is, how it governs the other three repos, who maintains it, and a history timeline |
| 02 | `02-repository-map.md` | Every file: path, size, type, purpose, metadata status, audience, and the links between docs and scripts |
| 03 | `03-governance-and-documentation-system.md` | `AGENTS.md`, document metadata, the docs index, issue templates, commit conventions, spec-driven development, issue tracking setup |
| 04 | `04-product-and-platform-context.md` | Product vision, Alpha 1 roadmap, the SEMOSS platform overview, access control, terminology |
| 05 | `05-fork-branch-and-release-management.md` | Fork strategy, branch strategy, release strategy, Bastion's changes against SEMOSS 6.0.0 |
| 06 | `06-onboarding-and-local-development.md` | Developer onboarding, local development, `bastion-local.sh` |
| 07 | `07-build-and-deployment-pipeline.md` | End to end: refs, collection, client build, overlay compile, safety checks, image, compose, verification, rollback |
| 08 | `08-aws-environment-and-edge.md` | AWS resources, network, hosts, containers, volumes, DNS and TLS, credentials, access, upgrades, edge hardening |
| 09 | `09-deploy-runbook-and-history.md` | The bastion-dev runbook explained, troubleshooting, moving the base image, current state, deployment record |
| 10 | `10-script-reference.md` | Each script line by line: `deploy-bastion-dev.sh`, `check-overlay-api.sh`, `bastion-dev-ssh-access.sh`, `semoss-access.py`, `bastion-local.sh`, `setup-issue-tracking.sh`, `analytics-demo.sql` |
| 11 | `11-guardrails-and-demo-data.md` | Guardrail seeding, `sample_guardrail.py`, the analytics demo database |
| 12 | `12-design-system-and-guides.md` | Style guide, `gradients.css`, the Thoriva Design System PDF, the vibe-coding guide (HTML) |
| 13 | `13-support-playbook.md` | Day-to-day operations, a symptom-to-fix index, and Q&A for "how do I…" and "why does…" questions |
| 14 | `14-gaps-risks-and-open-questions.md` | Documentation drift, single points of failure, security and operational risks, open questions |
| 15 | `15-glossary-and-file-index.md` | Terms, and an index from each file to the chapters that cover it |
| A | `00-PROMPT.md` | This brief, as an appendix |

## Quality checklist

- [ ] All 35 tracked files are covered, each in the file index.
- [ ] Each script has a purpose, a usage line, a variables table, a step-by-step walkthrough, a failure table and a diagram.
- [ ] The build and deploy pipeline has a sequence diagram from workstation to live site, plus the rollback.
- [ ] Deployment history and the current blocker (`dev` ahead of the base image) are stated with dates.
- [ ] Mismatches between documents and scripts are listed.
- [ ] Every Mermaid diagram parses, and every internal link resolves.
- [ ] No secrets are reproduced.
- [ ] The Word document has a table of contents, numbered chapters and readable diagrams, and the existing Refdoc files are unchanged.
