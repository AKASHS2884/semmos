# Research prompt for Uday app development assignments

## Objective

Read `Engineering Assignments.md`, dated 2026-11-21, and explain every assignment given to Uday in language useful for planning and delivery. Research the four primary Bastion repositories and every existing document under `C:/Bastion/Refdoc`. Produce a detailed, evidence-backed task breakdown in dependency order, with concrete acceptance criteria and questions that genuinely require a product-owner answer.

## Inputs and boundaries

- Primary assignment: `C:/Bastion/Refdoc/Engineering Assignments.md`, section `Uday - Apps perspective / App development`.
- Primary repositories: `C:/Bastion/bastion-client`, `C:/Bastion/bastion-engine`, `C:/Bastion/bastion-server`, and `C:/Bastion/bastion-support`.
- Supporting corpus: all existing Markdown documents, working notes, and Word/PDF knowledge-base exports under `C:/Bastion/Refdoc`.
- Use the four named repositories as the implementation baseline. Do not substitute `bastion-wt`, generated overlays, or a different SEMOSS checkout. Record branch, commit, and relevant local changes; do not pull or change branches.
- Preserve all existing files and user changes. This is research and documentation, not implementation, deployment, ticket creation, or communication with other people.
- Save new Markdown deliverables directly in `Refdoc`, using the prefix `Uday-App-Development` and research date `2026-11-23`.

## Research method

1. Read applicable `AGENTS.md` files. Inventory the complete Refdoc corpus and distinguish authoritative assignment wording, implementation evidence, explanatory documentation, historical material, and duplicated exports.
2. Extract Uday's entire assignment. Preserve the difference between explicit requirements, tentative suggestions, examples, and low-priority work. Include the umbrella responsibilities for version history, preview, publishing, and the non-technical user's end-to-end journey, even where the assignment does not supply a separate bullet.
3. Read all Refdoc documents for relevance, examining complete relevant sections. Consult the Word/PDF exports for additional material and identify overlap. Record actual coverage and extraction limits; do not claim inaccessible content was reviewed.
4. Trace the Apps perspective from registration, navigation, panel composition, and shared stores through client SDK/API calls, server endpoints and filters, engine reactors, system app agents/templates, and deployment constraints.
5. Compare Files and Code by real user task: browse, create, upload, edit, save, dirty buffers, external changes, history/diff/restore, project configuration, preview, build, publish, run, chat integration, and permissions. Identify shared consumers and the capabilities that a consolidation must preserve. Evaluate options before recommending one; do not implement a merger.
6. Investigate refresh at tree, open-buffer, metadata, build, and preview levels. Determine which operations already invalidate or refresh state and where conflicts, stale responses, or unsaved work need protection.
7. Trace desktop subscription development and localhost-to-server synchronization: source location, model execution, file transport, exclusions, timing, build inputs, conflict/recovery behavior, and runtime limitations. Distinguish browser, desktop, server-model, and subscription-model paths. Do not interpret model subscriptions as commercial subscription billing.
8. Identify the actual drawer tabs, default visibility, persisted layout behavior, contextual content, and interaction with the separate assistant/tools regions. Trace the terminal's execution language, working context, session ownership, permissions, and limitations. Do not assume it is a general operating-system shell.
9. Examine configuration and new-app landing behavior without elevating this explicitly low-priority item above reliability work.
10. Trace app chat, model/agent selection, attachments, context, file mutation tools, build feedback, guardrails, cancellation, errors, and differences from Cowork and upstream SEMOSS. Prefer checked-in primary sources. If current upstream comparison needs online evidence, use official SEMOSS sources and identify its version and limits.
11. Locate existing GitLab editor issues through available authorized tools or checked-in references. Do not fabricate issue IDs, statuses, or their contents. If unavailable, record the exact evidence gap and add a concrete retrieval task.
12. Verify source-sensitive claims against current local code. Mark hypotheses as risks requiring reproduction, documented intent as intent, and proposed work as recommendations. Do not infer runtime success from source or test names.

## Required output

Create `Uday-App-Development-Task-Breakdown-2026-11-23.md` with:

- A plain-language interpretation of the assignment, scope boundaries, and ownership dependencies.
- A mapping from every Uday assignment statement to task IDs.
- The current end-to-end workflow and the roles of Client, Engine, Server, and Support.
- A detailed Files versus Code comparison and a proposed decision with tradeoffs.
- A complete prioritized task inventory and dependency sequence, separating discovery/decisions from implementation work that depends on those decisions.
- For each task: user problem, grounded current behavior, intended outcome, ordered subtasks, affected source areas, dependencies, acceptance criteria, failure/permission cases, verification approach, and unresolved questions.
- Explicit coverage of owner SMSS access, shared-editor regression risks, refresh and sync conflicts, version history, preview/build/publish separation, drawer, terminal, configuration, and chat.
- A clarification register grouped by product decisions, missing evidence, and engineering/runtime verification. Give each question its context, what the sources already answer, remaining uncertainty, proposed default where justified, affected tasks, and whether it blocks work.
- A practical delivery sequence and definition of done. Do not invent estimates, deadlines, approved decisions, or assignments to other named people.

Create `Uday-App-Development-Evidence-2026-11-23.md` with repository snapshots, source references with verified line locations, complete Refdoc coverage, missing artifacts, and validation limits. Link the main breakdown to this evidence register. Keep source links usable from `Refdoc` and give enough detail to recheck the findings.

## Quality checks

- Account for every Uday assignment; do not silently add Jon's or other teammates' assignments to Uday's scope.
- Avoid duplicate tasks and circular dependencies. Order common state and permission contracts before consumers and polish.
- Recheck strong claims, especially source roots, save/commit behavior, build/publish authorization, version-history restore scope, and terminal execution.
- Keep code-confirmed facts, recommendations, historical documentation, and unknowns visibly distinct.
- Verify new file links, task IDs, dependency references, evidence references, Markdown structure, and whitespace.
- State accurately whether live UI checks, tests, GitLab review, and external comparisons were performed. Documentation checks are sufficient for the files created; do not change application code or run deployments.

## Execution record

This prompt was created for, and executed during, the 2026-11-23 research session. The resulting task breakdown and evidence register are companion files in the same folder. Completion means delivery of the researched planning documents; it does not mean implementation of the proposed product changes.

Delivered: [22-task breakdown and clarification register](Uday-App-Development-Task-Breakdown-2026-11-23.md) and [source evidence and complete Refdoc coverage](Uday-App-Development-Evidence-2026-11-23.md). Current GitLab issue contents, a current running SEMOSS comparison, target-deployment reconciliation and application runtime verification remain explicitly documented evidence gaps.
