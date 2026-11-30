# bastion-support Knowledge Base

## What this document is

This is the support knowledge base for the **bastion-support** repository (`C:\Bastion\bastion-support`, GitLab `thoriva/bastion/bastion-support`). bastion-support contains no product code. It is the repository that **runs the Bastion project**: the required-reading documentation, the fork and release rules, the AWS environment reference, the deployment runbook and its history, and the operator scripts that build and deploy Bastion to `bastion-dev`.

Every statement here comes from a file in bastion-support, its git history, or a read-only cross-check against the sibling repositories. Citations take the form `path:line` or `path` (section), relative to the repository root unless another repository is named.

It complements the main **Bastion Platform Knowledge Base** (`C:\Bastion\Refdoc\Bastion-Knowledge-Base.docx`), which covers the engine, server and client code, the data model, and containers. This document goes deep on bastion-support only.

## Snapshot

| Item | Value |
|---|---|
| Repository | `bastion-support`, branch `main` at `2ffbc83` (pulled 2026-11-19) |
| Tracked files | 35: 25 Markdown, 1 HTML guide, 1 PDF, 1 CSS, 1 Python sample, 5 shell scripts, 1 Python script, 1 SQL script (plus `.gitignore`) |
| History | 108 commits, 2026-09-15 to 2026-11-18. Authors: Ragesh Kizhakeyil (90), Matt Keating (16 + 2 as Matthew Keating) |
| Agent instructions | `AGENTS.md`: succinct docs, no hard-wrapped Markdown, Conventional Commits |

## How to read it

| If you need to… | Read |
|---|---|
| Understand what the repository is for and how it governs the other repos | [1. Overview and Role](01-overview-and-role.md), [3. Governance and Documentation System](03-governance-and-documentation-system.md) |
| Find a file and learn what it does | [2. Repository Map](02-repository-map.md), [15. Glossary and File Index](15-glossary-and-file-index.md) |
| Understand the product and the upstream platform | [4. Product and Platform Context](04-product-and-platform-context.md) |
| Work with the fork, branches, upstream merges and releases | [5. Fork, Branch and Release Management](05-fork-branch-and-release-management.md) |
| Set up a machine and run Bastion locally | [6. Onboarding and Local Development](06-onboarding-and-local-development.md) |
| Understand how Bastion is built and deployed | [7. Build and Deployment Pipeline](07-build-and-deployment-pipeline.md) |
| Operate the AWS servers | [8. AWS Environment and Edge](08-aws-environment-and-edge.md) |
| Deploy, verify or roll back bastion-dev | [9. Deploy Runbook and Deployment History](09-deploy-runbook-and-history.md) |
| Know exactly what a script does, line by line | [10. Script Reference](10-script-reference.md) |
| Seed guardrails or load demo data | [11. Guardrails and Demo Data](11-guardrails-and-demo-data.md) |
| Apply the design system or explain the vibe-coding guide | [12. Design System and Guides](12-design-system-and-guides.md) |
| Answer a support question or fix a symptom | [13. Support Playbook](13-support-playbook.md) |
| Know what is risky, out of date or undecided | [14. Gaps, Risks and Open Questions](14-gaps-risks-and-open-questions.md) |

## Searching

In Word, use **Ctrl+F** or the Navigation pane. Useful search terms:
- a file name, such as `deploy-bastion-dev.sh` or `AWS_DEPLOYMENT.md`
- an error message as printed by a script, such as `Nothing was changed`
- an environment variable, such as `BASE_IMAGE` or `SEMOSS_AWS_PROFILE`
- a glossary term, such as *overlay*, *base image* or *merge base*

Each chapter names files in full, and chapter 13 groups questions by symptom.

## Conventions

- `~/build` means `/home/ec2-user/build` on the bastion-dev EC2 instance.
- "Upstream" means SEMOSS: the engine repository `Semoss`, the server repository `Monolith`, and the client repository `semoss-ui`. Bastion's repositories are `bastion-engine`, `bastion-server` and `bastion-client`.
- Hostnames, IP addresses and AWS resource IDs are quoted where bastion-support already documents them. Passwords, keys and tokens are never reproduced.
