# Uday app development — research evidence
Research date: 2026-11-23. Assignment date: 2026-11-21.

Companions: [Task breakdown](Uday-App-Development-Task-Breakdown-2026-11-23.md) · [Executed research prompt](Uday-App-Development-Research-Prompt-2026-11-23.md).

## How to interpret this evidence

The assignment defines the requested outcome. The checked-out implementation establishes what these particular local revisions do. Refdoc and Support explain intent and history; they do not prove that a deployed environment matches them. Source inspection establishes code paths, not successful runtime execution. Proposed changes in the breakdown are recommendations, not approved requirements.

All 48 pre-existing Markdown documents were inventoried and screened by headings and relevant terms; relevant sections were examined in depth. Text was extracted from both Word documents and both PDFs and cross-checked for overlapping material. This is coverage of the complete 52-file document corpus, not a claim that every paragraph or rendered page received equal scrutiny. The export layouts, screenshots, and diagrams were not visually audited.

No application changes, branch switches, pulls, deployments, issue creation, or messages to other people were performed. No application tests or live application journeys were run. Research outputs are three new Markdown files.

## Repository baseline

| Repository | Branch | Local HEAD | Commit date | Working-tree context at research start |
|---|---|---|---|---|
| Client | main | ef2e5f9c5db8b8e9e4f877f33128234c4fe645e9 | 2026-11-18 | Clean |
| Engine | dev | 518a6a71920da287b4b6ea49561b325cf73220e3 | 2026-11-14 | Existing change in BrainTopicVotesUnitTests.java |
| Server | dev | cfa65b03667b8fffffb3b967fed14f7d39d90aff | 2026-11-17 | Existing PortalGrants.java change and six test-file changes |
| Support | main | 2ffbc830e7f6b925669306b04a9b3fdea352f619 | 2026-11-18 | Clean |

These revisions predate the assignment. The Support deployment narrative describes some integration later than the local Engine HEAD. Consequently, “current” below means the inspected local snapshot, not the latest upstream or deployed product. Task U01 reconciles this before implementation.

Existing dirty paths were preserved:
- Engine: `test/prerna/collaboration/BrainTopicVotesUnitTests.java`.
- Server: `src/prerna/web/conf/PortalGrants.java`.
- Server: `test/prerna/semoss/web/services/local/auth/EngineDependencyPropagationResourceTest.java`, `PasswordVerificationAttemptsTest.java`, and `PasswordVerificationResourceTest.java` in that directory.
- Server: `test/prerna/web/conf/PortalGrantsAccess.java`, `PortalGrantsTest.java`, and `PortalInsightTest.java` in that directory.

Applicable repository guidance: [Client AGENTS](../bastion-client/AGENTS.md), [Engine AGENTS](../bastion-engine/AGENTS.md), [Support AGENTS](../bastion-support/AGENTS.md), and [Client design authority](../bastion-client/DESIGN.md). Echo-specific instructions do not apply to this work. Git inspection used command-local safe-directory settings; global Git configuration was not changed.

## E01 — Assignment and scope

[Engineering Assignments](Engineering%20Assignments.md), Uday section, lines 7–24, explicitly assigns end-to-end app development for non-technical users. It calls for refresh, subscription file syncing, investigation of Files/Code, owner SMSS access, shared-editor consideration, review of existing GitLab tickets, drawer and terminal investigation, low-priority Configuration advice, and chat/SEMOSS comparison.

The Files/Code wording is tentative and explicitly asks for investigation before implementation. Configuration is explicitly low priority, with a leaning toward retaining it. Jon's general UI work, the integration team's backlog, mission-app work, and unassigned CI/CD are outside Uday's direct assignment.

## E02 — Apps composition and editor roles

- [Apps perspective definition](../bastion-client/packages/client/src/perspectives/apps/definition.ts), lines 24–65: Code and Files are separate navigation entries restricted to OWNER/EDIT; Assistant, Terminal, Resources, and Integration are tools; Output and Problems are drawer types.
- [Code panel definition](../bastion-client/packages/client/src/panels/code/definition.ts): PROJECT_CODE identity and keepAlive.
- [Files panel definition](../bastion-client/packages/client/src/panels/files/definition.ts): FILE_EXPLORER identity and file commands.
- [Code workbench](../bastion-client/packages/client/src/perspectives/apps/code-workbench.tsx), lines 70–83 and 174–223: creates its own app-file store and supplies app-specific assistant context and provider.
- [Files view](../bastion-client/packages/client/src/components/files-view/files-view.tsx), lines 18–76: resource access, owner-only SMSS capability, identity reset on ownership change, and separate USER scope.
- [Files content](../bastion-client/packages/client/src/components/files-view/files-view-content.tsx), lines 60–119: separate browser/store, scoped remembered state, history capability and specialized MCP editing.

Inference: the shared underlying store factory does not mean Code and Files share one live store instance. This is the main architectural concern for coordinated saving and refreshing.

## E03 — Asset roots, adapters, and capability overlap

- [App file store adapter](../bastion-client/packages/client/src/stores/file-workbench/app-file-workbench.ts), lines 18–33.
- [App asset API](../bastion-client/packages/client/src/api/app-assets.ts), read/save helpers and create-file result handling.
- [Files Pixel adapter](../bastion-client/packages/client/src/components/files-view/files-view-pixels.ts), lines 24–59: PROJECT reads/saves reuse app helpers; ENGINE and USER use their own operations.
- [Code explorer](../bastion-client/packages/client/src/panels/code/code-explorer.tsx), lines 70–104: APP mode, project ID, MCP JSON handling and tree refresh.
- [File browser hook](../bastion-client/packages/client/src/components/files-view/use-file-browser.ts), lines 106–148: factory, scoped transport and synthetic SMSS adapter.
- [Shared file store](../bastion-client/packages/client/src/stores/file-workbench/file-workbench.store.ts), lines 15–18: synthetic `smss:` path.

Both app views reach the same project assets; `assets/client/` is a subset, not a different root owned exclusively by Code. SMSS is separate project metadata represented by a synthetic editor entry, not an ordinary asset file. Rich viewers and editable formats must be distinguished during migration; an available viewer does not establish writable support.

## E04 — Save and refresh safety

- [File browser hook](../bastion-client/packages/client/src/components/files-view/use-file-browser.ts), lines 174–178: refresh tree, reload only the active clean buffer.
- [Files content](../bastion-client/packages/client/src/components/files-view/files-view-content.tsx), lines 128–134: history-view refresh takes its own path.
- [Code explorer](../bastion-client/packages/client/src/panels/code/code-explorer.tsx), lines 99–104: tree refresh.
- [Shared store](../bastion-client/packages/client/src/stores/file-workbench/file-workbench.store.ts), lines 430–484, 518–520 and 569–607: separate text/Office/SMSS writes; saveAll excludes conflicts; externalChange reloads clean content and flags dirty conflicts, including an asynchronous recheck.
- [Run app](../bastion-client/packages/client/src/perspectives/apps/use-run-app.ts), lines 35–77: awaits saveAll before building, without an explicit unresolved-conflict gate at that call site.
- [Engine asset saves](../bastion-engine/src/prerna/reactor/project/fs/AbstractSaveAppAssetsReactor.java), lines 54–114: edit permission, path validation, override default, write, Git commit, cluster push.
- [Tab persistence](../bastion-client/packages/client/src/stores/file-workbench/file-workbench-storage.ts): remembered tab descriptors and active selection are not a promise to recover unsaved content after reload.

Grounded risk, not reproduced bug: Run may continue after conflicted buffers were excluded from saveAll. Separate Files edits may also be outside the Code store's save set. Client conflict detection is not complete multi-user concurrency control: these asset save calls do not carry a base revision.

## E05 — Assistant mutations and build feedback

- [Mutation interpretation](../bastion-client/packages/client/src/stores/file-workbench/assistant-file-changes.ts), lines 18–95: successful recognized file-tool responses, actual saved paths, and build-tool recognition.
- [Code workbench](../bastion-client/packages/client/src/perspectives/apps/code-workbench.tsx), lines 101–147: external-change handling updates Code's store and tree; build events record results and refresh preview after a delay.
- [Agent Git hook](../bastion-engine/src/prerna/reactor/agent/hooks/GitCommitAgentHook.java) and [hook registration](../bastion-engine/src/prerna/reactor/agent/hooks/AgentHookRegistry.java): agent lifecycle integration with commits.

Do not generalize this to every filesystem mutation or every shell command producing a commit. Unknown tool names, external writes, failed/cancelled tools, and changes outside the active store remain distinct cases to verify.

## E06 — History and restore

- [Code workspace](../bastion-client/packages/client/src/panels/code/code-workspace.tsx), lines 24–40 and 67–74: restore rechecks open tabs with externalChange; dirtyCount passed to the history component is deliberately zero.
- [Files content](../bastion-client/packages/client/src/components/files-view/files-view-content.tsx), lines 166–171 and 211–213: restore uses reloadAll and passes actual dirtyCount.
- [History UI](../bastion-client/packages/client/src/components/files-view/files-history.tsx), restore handler and dirty-warning text near lines 188 and 520.
- [History Pixel API](../bastion-client/packages/client/src/components/files-view/files-view-pixels.ts), lines 75–109: project Git history, path translation, revision restore.
- [Project restore reactor](../bastion-engine/src/prerna/reactor/project/ProjectCommitRestoreReactor.java), lines 76–121 and 141–237: edit permission, revision restoration, a new restore commit, cluster propagation, optional preview rebuild and explicit partial-success warning.
- [Build/publish reactor](../bastion-engine/src/prerna/reactor/project/BuildAndPublishAppReactor.java), lines 45–76: public execute builds and publishes; the package-level helper used by restore only invokes the build path.

Restore is a project revision operation, not a selected-file-only operation merely because history was filtered by a file. Restore's rebuild does not call PublishProject. It is also not a complete SMSS or published-release rollback feature. The scope of generated files tracked in an actual project's Git history needs runtime verification.

## E07 — Local subscription execution discrepancy

- [Desktop README](../bastion-client/packages/desktop/README.md), opening architecture description: Electron loads the hosted client.
- [CLI launcher](../bastion-client/packages/desktop/src/cli.js), lines 41–87: temporary empty working directory.
- [Claude runner](../bastion-client/packages/desktop/src/claude.js), lines 26–45: disabled tools and controlled invocation.
- [Codex runner](../bastion-client/packages/desktop/src/codex.js), lines 26–40: read-only sandbox. This does not prove that all local reads are impossible.
- [Desktop turn client](../bastion-client/packages/client/src/stores/workbench/assistant/desktop-turns.ts), lines 16–24 and 69–196: text relay, parked server turn, local CLI answer, retry/cancellation coordination.
- [Server-side model engine](../bastion-engine/src/prerna/engine/impl/model/DesktopTurnModelEngine.java), [registry](../bastion-engine/src/prerna/engine/impl/model/DesktopTurnRegistry.java), and [answer reactor](../bastion-engine/src/prerna/reactor/agent/AnswerDesktopTurnReactor.java): model-turn relay entry points.
- [Support app guide](../bastion-support/docs/guides/vibe-coding-with-bastion.html), around line 312; [Refdoc guide analysis](bastion-support/12-design-system-and-guides.md), lines 290–339: app files/tools/builds/previews stay on the server; text crosses the local-model boundary.

The inspected subscription architecture is a model relay, not an implemented localhost app-source watcher/uploader. The assignment's local-edit/push sentence could describe a newer branch, a future requirement, or a mistaken assumption. Product/engineering reconciliation is required before estimating or implementing local source sync. The local Vite development workflow, ZIP deployment, Git imports, and cluster synchronization are not evidence of that feature.

## E08 — Build and preview lifecycle

- [Run app](../bastion-client/packages/client/src/perspectives/apps/use-run-app.ts), lines 35–104: save, build, Output, Problems and success callback.
- [Build API](../bastion-client/packages/client/src/api/app-build.ts): BuildApp request and result interpretation.
- [Build reactor](../bastion-engine/src/prerna/reactor/project/BuildAppReactor.java), permission/type checks, source/build paths, staged preview installation, lock and builder timeout; around lines 108–174 and 231–286.
- [Support guide](../bastion-support/docs/guides/vibe-coding-with-bastion.html), lines 513–638: client source, preview, portals and Java lifecycle.

BuildApp produces an editor preview and does not publish. A failed build should retain the last successful preview; the UI must distinguish that old preview from the latest source. Preview reload alone neither saves source nor compiles it. A source revision/digest shown with a build is a proposed improvement, not a proven existing guarantee.

## E09 — Publish, compile, and portal access

- [Publish actions](../bastion-client/packages/client/src/components/project/project-publish-actions.ts), lines 12–47.
- [Publishing API](../bastion-client/packages/client/src/api/project-publishing.ts), lines 21–40: CompileAppReactors and PublishProject are different calls.
- [Publish reactor](../bastion-engine/src/prerna/reactor/project/PublishProjectReactor.java), lines 60–137: preview-to-portals staged release and owner-only publishing.
- [Unpublish reactor](../bastion-engine/src/prerna/reactor/project/UnpublishProjectReactor.java), lines 57–113: owner-only unpublish, preview preservation and released-portal removal.
- [Portal endpoint](../bastion-server/src/prerna/semoss/web/services/local/AppPortalResource.java), lines 67–117: preview requires edit access; published mode uses view access.
- [Portal filter](../bastion-server/src/prerna/web/conf/PublicHomeCheckFilter.java), preview checks and path containment near lines 116–127 and 312–342.

CompileAppReactors compiles Java reactors; it is not the frontend BuildApp operation. Preview and published Java execution are not necessarily isolated just because static preview and portals directories differ. “Published” must not be presented as synonymous with unrestricted anonymous access.

## E10 — Drawer behavior

- [Apps definition](../bastion-client/packages/client/src/perspectives/apps/definition.ts), lines 59–63: registered Output and Problems.
- [Drawer slice](../bastion-client/packages/client/src/stores/page/page-drawer.slice.ts), lines 57–107: initially closed with no runtime tabs; opening creates a requested tab; workbench cleanup clears state; Terminal excluded.
- [Page store](../bastion-client/packages/client/src/stores/page/page.store.ts), persistence near lines 362–366: drawer height.
- [Run app](../bastion-client/packages/client/src/perspectives/apps/use-run-app.ts): explicit runs open Output; failures surface Problems.
- [Output panel](../bastion-client/packages/client/src/panels/build-output/build-output.panel.tsx), lines 19–65: project-scoped build records.
- [Problems panel](../bastion-client/packages/client/src/panels/build-problems/build-problems.panel.tsx), lines 16–68: parsed failures/fallback and navigation to PROJECT_CODE.

Two available drawer types do not imply two visible tabs on initial load. These records are not evidence of a durable, live-streamed build-job timeline. Migration must update problem navigation if PROJECT_CODE is removed.

## E11 — Terminal purpose and lifetime

- [Terminal console](../bastion-client/packages/client/src/components/terminal/terminal-console.tsx), lines 19–29 and 191: Shell input wrapped in Command(...).
- [Terminal API](../bastion-client/packages/client/src/api/terminal.ts), lines 11–25: Python execution through Py(...).
- [Run file](../bastion-client/packages/client/src/perspectives/apps/use-run-file.ts), lines 12–42: Python-file action, distinct from building the app.
- [Execution hook](../bastion-client/packages/client/src/components/terminal/use-terminal-execution.ts), polling and abort handling near lines 84–141.
- [Terminal definition](../bastion-client/packages/client/src/panels/terminal/definition.ts), lines 28–42: kept-alive tool.
- [Terminal lifetime ADR](../bastion-client/docs/adr/0001-workbench-owned-terminal-sessions.md): resource/workbench ownership, refresh and teardown cases.
- [Command reactor](../bastion-engine/src/prerna/reactor/database/CommandReactor.java), lines 63–101, 172–186 and 211: chroot and instance flags, context and command dispatch.
- [Command executor](../bastion-engine/src/prerna/util/CmdExecUtil.java), lines 145–173: cwd handling and command execution.

The current entry is not a raw Pixel REPL and not the user's unrestricted local OS terminal. Shell availability depends on deployment configuration. Ending UI polling is not proof of killing a server process. The agent BashCommand tool's rules are a different path and must not be substituted for the interactive terminal's contract.

## E12 — Configuration and creation mismatch

- [Configuration definition](../bastion-client/packages/client/src/panels/project-settings-page/definition.ts), lines 7–18: owner-restricted panel.
- [App settings content](../bastion-client/packages/client/src/components/project/app-settings-content.tsx), lines 7–22: ProjectSettingsForm and RemoteMcpConnection.
- [Project settings form](../bastion-client/packages/client/src/components/project/project-settings-form.tsx), reactor actions near line 190 and ZIP update near line 270.
- [Create dialog](../bastion-client/packages/client/src/components/add-resource-dialogs/add-app-dialog.tsx), lines 64–119: app creation then image/dependency follow-up, partial-error handling.
- [Navigation sidebar](../bastion-client/packages/client/src/shell/navigation-sidebar.tsx), lines 337–347: navigation to the new app route.
- [Projects API](../bastion-client/packages/client/src/api/projects.ts), createCodeApp near line 492.

The inspected Configuration is not icon-only: it also exposes operational actions through composed components. Creating an app navigates to its route; that fact alone does not prove which panel is initially selected. Check the intended deployment before redesigning either behavior. ZIP update is materially different from an ordinary save: inspect its replacement/compile/publish sequence before exposing it to novices.

## E13 — Chat attachments

- [Assistant composer](../bastion-client/packages/client/src/panels/assistant/workbench-assistant-composer.tsx), lines 26–27, 155–164, 219–238 and submit/error handling: five-file limit, 10 MiB per file, previews/chips, removal, draft recovery, desktop-model refusal.
- [Assistant slice](../bastion-client/packages/client/src/stores/workbench/assistant/workbench-assistant.slice.ts), lines 995–1024 and 1086–1115: model-path checks, insight upload and media references.
- [Desktop turn client](../bastion-client/packages/client/src/stores/workbench/assistant/desktop-turns.ts), text-only constraints.

Attachments go to the chat insight, not automatically into the application's source tree. The subscription-model path rejects attachments. This is not a blanket prohibition on attachments in the Desktop application when a server model is selected. UI limits alone do not establish every model/backend's supported formats, context handling, retention or quota policy.

## E14 — Models, agents, and resources

- [Assistant settings](../bastion-client/packages/client/src/panels/assistant/workbench-assistant-settings.tsx), lines 50–151: model and agent controls, App Builder default and custom agent choice.
- [Assistant slice](../bastion-client/packages/client/src/stores/workbench/assistant/workbench-assistant.slice.ts), lines 80–82, 1031–1048 and 1086–1115: default app-builder, custom-agent prompt handling and runAgent.
- [App model selection](../bastion-client/packages/client/src/perspectives/apps/app-assistant-models.ts), lines 13–41: app resource restrictions and desktop readiness.
- [Code workbench](../bastion-client/packages/client/src/perspectives/apps/code-workbench.tsx), lines 174–201: resource context, run parameters and edit-dependent assistant permissions.
- [App Builder harness](../bastion-engine/src/prerna/reactor/agent/AppBuilderHarnessConfiguration.java), lines 136–161: current dependency context.

A model supplies inference; an agent supplies instructions/tools/workflow. Neither a selector nor a resource list is itself sufficient proof of server authorization. Older resource-guidance wording and configurable backend enforcement require environment-level reconciliation.

## E15 — SMSS and authorization boundaries

- [Files access wrapper](../bastion-client/packages/client/src/components/files-view/files-view.tsx), lines 41–53: owner capability and role-sensitive component identity.
- [SMSS save hook](../bastion-client/packages/client/src/components/settings/use-save-smss.ts), lines 57–70: project and engine API differences; engine version handling must not be assumed for project saves.
- [Project resource endpoint](../bastion-server/src/prerna/semoss/web/services/local/ProjectResource.java), lines 145–175 and 195–251: project owner authorization, validation, protected values and reopen/rollback behavior.
- [Project SMSS reactor](../bastion-engine/src/prerna/reactor/security/GetProjectSMSSReactor.java): owner-only retrieval.
- [Security overview](09-security-access-control.md): resource identities, role layers and configuration context.

The UI must preserve owner SMSS access after editor consolidation and remove stale access on role loss. Project asset history is not automatically SMSS history. Project saves should not be described as having the engine SMSS optimistic-version contract.

## E16 — New-app bootstrap and templates

- [React template entry](../bastion-engine/project/platform__react-template/app_root/version/assets/client/src/main.tsx) and [template App](../bastion-engine/project/platform__react-template/app_root/version/assets/client/src/App.tsx): direct application/provider mounting.
- [App bootstrap instructions](../bastion-engine/project/platform__app-bootstrap/app_root/version/assets/public/SKILL.md), lines 321–327 and near 542: embedded initialization guidance includes waitForEmbedAuth.
- [Refdoc guide analysis](bastion-support/12-design-system-and-guides.md), near line 427: template/embedded-auth discrepancy.

This is a source-supported integration risk for first preview, not a live reproduced failure. The referenced SKILL.md is product implementation evidence, not a workflow invoked by this research.

## E17 — Existing tests as future verification entry points

- [Shared store tests](../bastion-client/packages/client/src/stores/file-workbench/file-workbench.store.test.ts): dirty saves, conflicts, external changes, rename, Office, persisted tabs and SMSS.
- [Run-app tests](../bastion-client/packages/client/src/perspectives/apps/run-app.test.tsx).
- [App-model tests](../bastion-client/packages/client/src/perspectives/apps/app-assistant-models.test.ts).
- [Drawer Output tests](../bastion-client/packages/client/src/panels/build-output/build-output.panel.test.tsx) and [Problems tests](../bastion-client/packages/client/src/panels/build-problems/build-problems.panel.test.tsx).
- [Desktop model tests](../bastion-engine/test/prerna/engine/impl/model/DesktopTurnModelEngineUnitTests.java), [registry tests](../bastion-engine/test/prerna/engine/impl/model/DesktopTurnRegistryUnitTests.java) and [answer tests](../bastion-engine/test/prerna/reactor/agent/AnswerDesktopTurnReactorUnitTests.java).

These are starting points, not proof of complete coverage or passing tests. Select tests appropriate to actual future changes. Cross-store races, multi-user writes, role revocation, deployment flags and real preview behavior require integration/runtime checks.

## E18 — Deployment and maintenance context

- [Build and deployment pipeline](bastion-support/07-build-and-deployment-pipeline.md), project/system content and overlays near line 209.
- [Deployment history](bastion-support/09-deploy-runbook-and-history.md), volume/image constraints near line 32.
- [Support deployment reference](../bastion-support/docs/reference/DEPLOYING_BASTION_DEV.md), historical preview-refresh hotfix near line 206.
- [Local development](13-local-development.md), [configuration](10-configuration-reference.md), [operations](16-operations-maintenance.md), [support playbook](bastion-support/13-support-playbook.md).

Client changes, Java reactor changes, project templates/system apps, and persisted project volumes have different delivery paths. Updating an image does not prove existing volume-mounted system content was updated. Uday needs a release-impact checklist for app-development changes, not ownership of the team's entire CI/CD initiative.

## E19 — Existing GitLab tickets: missing evidence

The assignment requires reading existing file-editor tickets. No authenticated GitLab connector was available; plugin discovery for GitLab returned no match, and the issue list could not be read through the available web access. Therefore this research did not review current issue descriptions, acceptance criteria, assignees, comments, or statuses.

Known checked-in references are only leads:
- Historical client issue #82: preview-refresh context in the Support deployment reference.
- Desktop #54: cited by the Desktop README.
- Terminal #16 and Cowork #12: historical context in fork/support documentation.

These are not a verified list of Uday's editor tickets. U02 must obtain the actual backlog from [the client issue list](https://code.build.smoothglue.io/thoriva/bastion/bastion-client/-/issues) or an authorized export before finalizing implementation scope. Lack of access is an evidence gap, not a product decision.

## E20 — SEMOSS comparison: preliminary, version-limited

The official [SEMOSS UI repository](https://github.com/SEMOSS/semoss-ui) was consulted. Public retrieval did not establish a complete, current, running chat experience; one package listing was cached several months earlier. No assertion in the breakdown treats that listing as today's UX.

A reproducible local historical comparator is commit `bccb037a153ee76b2cdd41951edab5c653cb2d70`, dated 2026-09-09, identified in [Bastion fork strategy](../bastion-support/docs/fork/FORK_STRATEGY.md) as the shared/upstream baseline. It exists in local client Git history. Read-only git show inspection of that revision found:
- `packages/client/src/components/workbench/project/code/code-workbench.tsx`: preview/files/history/assistant composition with a bottom terminal; build-event recognition predates current BuildApp handling.
- `packages/client/src/components/workbench/assistant/workbench-assistant-composer.tsx`: attachment chips/previews and the same five-file, 10 MiB limits.
- `packages/client/src/components/workbench/assistant/workbench-assistant-settings.tsx`: App Builder default and custom agent selection.
- `packages/playground/src/components/room/room-input-menu-upload.tsx`: a room attachment entry point.

This supports comparison with the documented historical baseline only. U15 still needs a pinned current SEMOSS revision or accessible demo, and a distinction between Apps assistant and Playground/Cowork-like chat. Do not copy old layout or changed upstream code blindly into Bastion's redesigned shared workbench.

## E21 — Conflicts between assignment, docs and local implementation

| Topic | Assignment/document implication | Local evidence | Required response |
|---|---|---|---|
| Subscription files | Source edited locally and pushed | Model-only relay, server tools/files | Resolve intended architecture before sync implementation |
| Files vs Code | Two different editors | Same asset backend and factory, different live instances and integrations | Compare user capabilities and state ownership, not just visual tabs |
| Drawer default | Two tabs, one seemingly default | Two registered types; initially no runtime tabs | Specify event-driven visibility |
| Terminal | Some older docs describe a Pixel REPL | UI wraps shell text in Command; Python file action separate | Correct explanation and verify deployment availability |
| Configuration | Icon-only; new app lands there | Composed reactor/update/MCP controls; route navigation alone | Verify target build, keep priority low |
| Preview/publish | Names can suggest compilation publishes | BuildApp, Java compile, PublishProject are separate | Label exact effects and partial failures |
| Freshness | Knowledge base records integrated system | Local repos on mixed older revisions | Establish tested client/engine/server/template matrix |

## E22 — Evidence classifications and remaining limits

Confirmed locally: definitions, source call chains, permission checks in cited handlers, registered capabilities, documented directory contracts, test-file presence.

Inferred risks requiring reproduction: separate-store lost coordination; build after skipped conflicts; bootstrap/auth initialization mismatch; inconsistent restore/dirty-buffer behavior across views. These are not filed or reproduced defects in this research.

Unresolved externally: current GitLab editor backlog; intended deployed version; latest applicable SEMOSS UX; product intent for true local source editing; target operating systems; deployment-specific terminal/resource enforcement; actual multi-user timing and persisted-volume state.

Product decisions should go to the product owner. Missing access/version evidence should go to the repository or environment owner. Technical contract questions should first be answered by implementation inspection and tests; escalate only the desired user-visible policy.

## Complete Refdoc coverage

The table below lists all 48 original Markdown files. “Screened” means inventoried and searched for relevant sections; the use column records how the material informed this assignment. A background document need not create a new Uday task. Duplicate exports are listed separately afterward.

| Original Markdown file | Lines | Research use after screening |
|---|---:|---|
| [00-PROMPT.md](00-PROMPT.md) | 105 | Original research remit and evidence standards; provenance, not product requirements. |
| [01-system-overview.md](01-system-overview.md) | 106 | Four-repository roles and app-development system context. |
| [02-technology-stack.md](02-technology-stack.md) | 114 | Framework/runtime context; avoids treating all behavior as client-only. |
| [03-repository-map.md](03-repository-map.md) | 176 | Locating panels, stores, engine reactors and server endpoints. |
| [04-architecture.md](04-architecture.md) | 193 | Client/API/Engine boundaries, state and embedded app architecture. |
| [05-functional-capabilities.md](05-functional-capabilities.md) | 93 | Apps, files, agents, history and user-facing capability inventory. |
| [06-integration-between-repos.md](06-integration-between-repos.md) | 103 | SDK/Pixel, REST, Java and deployment integration boundaries. |
| [07-sequence-diagrams.md](07-sequence-diagrams.md) | 316 | Cross-check request and execution sequences; Mermaid text reviewed. |
| [08-data-model.md](08-data-model.md) | 1793 | Project/resource identities and persistence context for permissions/state. |
| [09-security-access-control.md](09-security-access-control.md) | 131 | Roles, owner/editor boundaries and backend enforcement context. |
| [10-configuration-reference.md](10-configuration-reference.md) | 154 | Deployment-dependent flags, terminal and resource policy verification. |
| [11-build-and-packaging.md](11-build-and-packaging.md) | 133 | Build outputs and different client/Java delivery paths. |
| [12-docker-containerization.md](12-docker-containerization.md) | 283 | Runtime packaging and persisted-content deployment context. |
| [13-local-development.md](13-local-development.md) | 203 | Separates developer localhost workflow from product source syncing. |
| [14-ci-cd.md](14-ci-cd.md) | 118 | Release background; no transfer of the unassigned CI/CD project to Uday. |
| [15-deployment-dev-and-aws.md](15-deployment-dev-and-aws.md) | 384 | Target-environment and release-verification context. |
| [16-operations-maintenance.md](16-operations-maintenance.md) | 129 | Recovery, diagnostics and handoff expectations. |
| [17-gaps-risks-open-questions.md](17-gaps-risks-open-questions.md) | 127 | Existing uncertainty cross-check; do not promote risks into proven defects. |
| [bastion-support/00-PROMPT.md](bastion-support/00-PROMPT.md) | 65 | Support-research scope/provenance; not implementation requirements. |
| [bastion-support/01-overview-and-role.md](bastion-support/01-overview-and-role.md) | 113 | Support role in product intent, guides and delivery. |
| [bastion-support/02-repository-map.md](bastion-support/02-repository-map.md) | 198 | Locations of guides, fork policy, deployment references and scripts. |
| [bastion-support/03-governance-and-documentation-system.md](bastion-support/03-governance-and-documentation-system.md) | 478 | Document authority and freshness; historical versus active guidance. |
| [bastion-support/04-product-and-platform-context.md](bastion-support/04-product-and-platform-context.md) | 350 | Target users, Apps journey and platform vocabulary. |
| [bastion-support/05-fork-branch-and-release-management.md](bastion-support/05-fork-branch-and-release-management.md) | 719 | Revision mismatch and historical upstream comparison baseline. |
| [bastion-support/06-onboarding-and-local-development.md](bastion-support/06-onboarding-and-local-development.md) | 302 | Developer setup versus end-user Desktop behavior; environment prerequisites. |
| [bastion-support/07-build-and-deployment-pipeline.md](bastion-support/07-build-and-deployment-pipeline.md) | 411 | System-content delivery, Java overlays and volume implications. |
| [bastion-support/08-aws-environment-and-edge.md](bastion-support/08-aws-environment-and-edge.md) | 582 | Hosting/authentication context; background, no new infrastructure task. |
| [bastion-support/09-deploy-runbook-and-history.md](bastion-support/09-deploy-runbook-and-history.md) | 467 | Versioned deployment history and persisted volume caveats. |
| [bastion-support/10-script-reference.md](bastion-support/10-script-reference.md) | 915 | Existing deployment/import tooling is distinct from product file syncing. |
| [bastion-support/11-guardrails-and-demo-data.md](bastion-support/11-guardrails-and-demo-data.md) | 267 | Model/resource and demo-context background; no blanket guardrail redesign. |
| [bastion-support/12-design-system-and-guides.md](bastion-support/12-design-system-and-guides.md) | 467 | Deeply used: app lifecycle, desktop relay, roles, attachments, terminal and templates. |
| [bastion-support/13-support-playbook.md](bastion-support/13-support-playbook.md) | 202 | Failure symptoms, operational recovery and handoff. |
| [bastion-support/14-gaps-risks-and-open-questions.md](bastion-support/14-gaps-risks-and-open-questions.md) | 123 | Known support/documentation gaps and environment uncertainty. |
| [bastion-support/15-glossary-and-file-index.md](bastion-support/15-glossary-and-file-index.md) | 111 | Terminology and source lookup. |
| [bastion-support/README.md](bastion-support/README.md) | 53 | Support corpus scope and index. |
| [bastion-support/_working/stream-A-qa-gaps.md](bastion-support/_working/stream-A-qa-gaps.md) | 34 | Working research QA; corroboration/provenance, lower authority than source. |
| [bastion-support/_working/stream-B-qa-gaps.md](bastion-support/_working/stream-B-qa-gaps.md) | 31 | Working research QA; cross-check unresolved supporting claims. |
| [bastion-support/_working/stream-C-qa-gaps.md](bastion-support/_working/stream-C-qa-gaps.md) | 42 | Working research QA; release and environment uncertainties. |
| [bastion-support/_working/stream-D-qa-gaps.md](bastion-support/_working/stream-D-qa-gaps.md) | 41 | Working research QA; supporting documentation/source discrepancies. |
| [bastion-support/_working/stream-E-qa-gaps.md](bastion-support/_working/stream-E-qa-gaps.md) | 32 | Working research QA; guide/capability gaps and limitations. |
| [Engineering Assignments.md](Engineering%20Assignments.md) | 73 | Primary scope authority; all Uday statements mapped to task IDs. |
| [README.md](README.md) | 59 | Corpus structure, provenance and navigation. |
| [_working/analysis-client.md](_working/analysis-client.md) | 274 | Client source entry points, editor/workbench and app interaction analysis. |
| [_working/analysis-containers.md](_working/analysis-containers.md) | 625 | Packaging and runtime context; background for U22. |
| [_working/analysis-data-model.md](_working/analysis-data-model.md) | 1756 | Resource identity/persistence cross-check; background for U03. |
| [_working/analysis-engine.md](_working/analysis-engine.md) | 594 | Agent/reactor, filesystem and execution entry points. |
| [_working/analysis-server.md](_working/analysis-server.md) | 834 | REST/authentication/portal boundaries and source lookup. |
| [_working/analysis-support-cicd-deploy.md](_working/analysis-support-cicd-deploy.md) | 309 | Support delivery context, provenance and deployment risks. |

### Word and PDF exports

| Export | Inspection performed | Contribution and limit |
|---|---|---|
| [Bastion Knowledge Base DOCX](Bastion-Knowledge-Base.docx) | OOXML paragraph text extracted: 4,829 paragraphs | Cross-check of top-level Markdown synthesis; no independent assignment authority; no layout audit |
| [Bastion Support Knowledge Base DOCX](Bastion-Support-Knowledge-Base.docx) | OOXML paragraph text extracted: 8,255 paragraphs | Support synthesis cross-check; no independent runtime proof; no layout audit |
| [Bastion Knowledge Base PDF](Bastion-Knowledge-Base.pdf) | Text extracted from 180 pages, approximately 344k characters | Compiled Markdown narrative and title/date checked; no visual diagram audit |
| [Bastion Support Knowledge Base PDF](Bastion-Support-Knowledge-Base.pdf) | Text extracted from 248 pages, approximately 527k characters | Compiled Support narrative checked; no visual diagram audit |

The exported title pages describe compilation from the Markdown knowledge bases. Duplicated prose is not counted as independent corroboration. PDF extraction used a local read-only text/CMap routine because standard PDF CLI tools were unavailable; visually encoded content may not be represented by that extraction.

## Documentation validation

Completed checks: all relative local links and Markdown anchors resolve; all 22 task cards and referenced task/question IDs are valid; the prerequisite graph is acyclic, including the conditional local-sync dependency; the corpus table contains all 48 original Markdown files; code fences are balanced and no trailing whitespace remains. External URLs were not treated as successfully validated merely because they are syntactically present.

Final repository status matched the initial state: Client and Support remained clean, and the pre-existing Engine/Server changes listed above remained unchanged. No application test results are claimed. The task breakdown retains explicit evidence gaps so that planning is useful without presenting inaccessible GitLab tickets or unobserved runtime behavior as facts.

