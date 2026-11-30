# Uday — Apps perspective and app development task breakdown

Research date: **2026-11-23**
Assignment: [Engineering Assignments, 2026-11-21](Engineering%20Assignments.md), “Uday — Apps perspective / App development”
Companions: [Executed research prompt](Uday-App-Development-Research-Prompt-2026-11-23.md) · [Evidence, repository versions and complete Refdoc coverage](Uday-App-Development-Evidence-2026-11-23.md)

## What you have been assigned

You own the experience of creating, changing, checking, recovering and releasing a Bastion app, especially for someone who does not think like a developer. The assignment is broader than fixing individual tabs: the user must understand what changed, whether their work is saved, which version they are seeing, and whether other people can use it.

The first deliverable is an informed design and implementation plan. In particular, the assignment explicitly asks for investigation and a decision about Files versus Code **before implementing a merger**. The recommendations below are proposed work, not approved product decisions or completed implementations. Configuration is explicitly low priority. There are no invented deadlines, estimates or ticket counts.

This research screened all **52 existing Refdoc artifacts**: 48 Markdown documents plus two Word and two PDF exports. Relevant sections and implementation paths in Client, Engine, Server and Support were examined deeply. The [evidence document](Uday-App-Development-Evidence-2026-11-23.md) states coverage and limits. No application code was changed or application tests run.

### Findings that affect the plan

1. **Files and Code reach the same app assets but hold separate live editor state.** Consolidation must preserve app-specific build, assistant, history and navigation behavior while respecting the editor's other consumers. Renaming or hiding a tab alone does not solve coordinated saving. [E02–E04](Uday-App-Development-Evidence-2026-11-23.md#e02--apps-composition-and-editor-roles)
2. **Subscription source syncing is unresolved.** The assignment describes local source editing and upload. The inspected implementation instead uses a local model CLI as a text relay; app tools, files, builds and preview remain on the server. Resolve whether a new architecture is intended before building a watcher/uploader. [E07](Uday-App-Development-Evidence-2026-11-23.md#e07--local-subscription-execution-discrepancy)
3. **“Saved,” “built,” “previewed,” and “published” are separate states.** Frontend BuildApp, Java reactor compilation and PublishProject are different operations. Users need accurate feedback and partial-failure recovery. [E08–E09](Uday-App-Development-Evidence-2026-11-23.md#e08--build-and-preview-lifecycle)
4. **There are source-supported consistency risks to reproduce.** saveAll skips conflicted buffers; Run then proceeds to build. Code and Files restore dirty buffers differently. These are investigation targets, not live-confirmed bugs. [E04–E06](Uday-App-Development-Evidence-2026-11-23.md#e04--save-and-refresh-safety)
5. **The assignment and local snapshot differ on Configuration, Terminal and drawer defaults.** The repositories predate the assignment. Baseline verification must precede UX changes based on either description. [E21](Uday-App-Development-Evidence-2026-11-23.md#e21--conflicts-between-assignment-docs-and-local-implementation)
6. **Current GitLab tickets and current running SEMOSS UX remain evidence gaps.** Historical source comparison was possible; a complete live backlog and present-day upstream comparison were not. Concrete follow-up tasks below cover both. [E19–E20](Uday-App-Development-Evidence-2026-11-23.md#e19--existing-gitlab-tickets-missing-evidence)

## Ownership and boundaries

Uday's scope includes the Apps journey and changes to shared components necessary to deliver it. Coordinate shared title-bar, navigation and visual conventions with Jon, and assistant/Cowork behavior with Mahir. Engine, Server and deployment owners must participate where the behavior crosses repository boundaries; this document does not assign those people new work.

Do not absorb Jon's full UI cleanup, effective-permissions redesign, catalog work, integrations backlog, mission-app deliverables or the unassigned CI/CD program. Reuse their decisions where relevant. Build only the app-development release checks needed for these changes. Existing GitLab issues should be reconciled into this plan, not duplicated merely to increase ticket volume.

## Assignment-to-task traceability

| Assignment statement | What it means in concrete work | Tasks |
|---|---|---|
| Entire app-development experience for non-technical users | Define journeys and make create → chat/edit → save → build → preview → recover → publish understandable | U01, U03, U07, U10–U12, U19, U21–U22 |
| File-system refreshes; possible title-bar control | Specify refresh scope, preserve edits and coordinate tree/buffer/history/preview updates | U06–U08, U18 |
| Subscription local file syncing | Reconcile intended architecture; implement only the selected server-relay or local-source contract | U05, U09 |
| Explore Files/Code, likely one Files tab; no implementation yet | Compare tasks, choose an option and preserve unique Code capabilities | U02–U04; U06 onward only after decision |
| Keep SMSS available to owners | Preserve separate owner capability and metadata adapter, test revocation and direct APIs | U03, U06–U07, U21 |
| Shared file-editor implementation | Inventory PROJECT/ENGINE/USER consumers and protect their capabilities | U03, U06–U08, U10, U21 |
| Read existing file-editor GitLab tickets | Obtain actual issues, identify overlap and integrate acceptance criteria | U02 |
| Drawer tabs and when information appears | Define Output/Problems visibility, failure focus and diagnostic navigation | U11, U13 |
| Terminal purpose and limitations | Document actual shell/Python path, availability, scope and session lifecycle | U14 |
| Configuration options and new-app landing; low priority | Verify target build, give bounded recommendation, avoid unnecessary redesign | U19–U20 |
| Chat attachments, selecting agents, SEMOSS comparison | Compare journeys, define attachment/model/agent contracts and coherent run feedback | U15–U18 |

## Current system and user journey

| Project | Responsibility in this assignment | Why Uday needs it |
|---|---|---|
| Client | Panels, shared editor stores/adapters, chat, drawer, terminal, SDK calls and Desktop bridge | Most visible experience and coordination of user state |
| Engine | Asset operations, Git history/restore, agents, model relay, build/publish reactors and templates | Actual effects of editing, running, restoring and releasing |
| Server | Authenticated endpoints, project metadata updates, preview/published portal serving and access filters | Backend authorization, routing and embedded-app initialization |
| Support | Product/design guidance, fork history, environment configuration, deploy procedures and user guides | Intended semantics, tested version matrix, rollout and accurate help |

The normal development loop is: create an app; choose usable resources/model; ask the assistant or edit files; reconcile unsaved and external changes; save; run BuildApp; inspect the preview and diagnostics; iterate or restore an older source revision; let an owner publish the reviewed preview. Publishing does not automatically make the app anonymously accessible.

```mermaid
flowchart LR
  User["User: chat or file edit"] --> Client["Client editor and assistant"]
  Client --> Engine["Engine: app assets and agent tools"]
  Local["Optional local subscription model"] <-->|"text model turns"| Engine
  Engine --> Assets["Server app assets"]
  Assets --> History["Git source history"]
  Assets --> Build["BuildApp"]
  Build --> Preview["Editor preview"]
  Preview --> Publish["Owner: PublishProject"]
  Publish --> Portal["Published portal"]
  Server["Server authentication and portal checks"] --> Preview
  Server --> Portal
```

The local-model arrow represents the inspected relay architecture. It does **not** represent an implemented source-file synchronization channel. Diagram placement describes responsibilities, not a complete network topology.

### Paths and states the UX must distinguish

| Item | Grounded meaning | UX consequence |
|---|---|---|
| App assets | Project's app_root/version/assets; Code and Files both reach these assets | One coherent view of the same files is required |
| Frontend source | assets/client | Saving this does not itself update the running preview |
| Preview | assets/preview, editor-accessible working build | Show whether the preview corresponds to the latest successful build |
| Published app | assets/portals, released through PublishProject | Distinguish release state from editable source |
| Java reactors | App Java content and CompileAppReactors path | Do not describe Java compile as frontend build or imply total preview isolation |
| Source history | Project version Git history, with asset-path translation | Explain whole-revision restore and separate rebuild outcomes |
| SMSS | Project metadata outside ordinary asset editing, surfaced through a synthetic smss entry | Preserve owner-only access and special save validation |
| Chat attachments | Uploaded into the chat insight and referenced by the agent run | An attached document is not automatically an app source file |
| Terminal context | Server insight/workbench shell and Python execution state | It is not the user's local OS terminal |

Sources: [E03](Uday-App-Development-Evidence-2026-11-23.md#e03--asset-roots-adapters-and-capability-overlap), [E06–E09](Uday-App-Development-Evidence-2026-11-23.md#e06--history-and-restore), [E11](Uday-App-Development-Evidence-2026-11-23.md#e11--terminal-purpose-and-lifetime), [E13](Uday-App-Development-Evidence-2026-11-23.md#e13--chat-attachments), [E15](Uday-App-Development-Evidence-2026-11-23.md#e15--smss-and-authorization-boundaries).

### Role contract to preserve

| Action | Owner | Editor | Read-only viewer | Important qualification |
|---|---|---|---|---|
| Apps Code/Files navigation | Available | Available | Hidden by Apps registration | Shared Files may serve read-only contexts elsewhere |
| Save app assets / restore source / build | Allowed by edit-capability checks | Allowed | Not allowed | Backend must enforce; do not rely only on hidden buttons |
| View editor preview | Allowed | Allowed | Denied by preview access path | Published portal has separate view authorization |
| Read/edit project SMSS | Owner capability | No owner capability | No owner capability | Verify both UI and direct request after role changes |
| Publish/unpublish | Owner only | Denied | Denied | Do not broaden ownership policy during UX cleanup |
| Configuration panel | Owner registration | Not registered for editor | Not registered for viewer | Actual panel contents differ from assignment description |
| Terminal | Context/configuration dependent | Context/configuration dependent | Must verify actual reachable path | Neither tab presence nor role label proves shell authorization |
| User Settings files | User-scoped contract | User-scoped contract | User-scoped contract | PROJECT roles do not transfer to USER files |

This summarizes the inspected paths, not every administrator bypass or deployment policy. Use dedicated accounts and direct API checks in U21. [E02](Uday-App-Development-Evidence-2026-11-23.md#e02--apps-composition-and-editor-roles), [E09](Uday-App-Development-Evidence-2026-11-23.md#e09--publish-compile-and-portal-access), [E11](Uday-App-Development-Evidence-2026-11-23.md#e11--terminal-purpose-and-lifetime), [E15](Uday-App-Development-Evidence-2026-11-23.md#e15--smss-and-authorization-boundaries).

## Files versus Code: decision brief

| User task / capability | Code today | Files today | Requirement for a single Files destination |
|---|---|---|---|
| Browse and edit app assets | App-specific explorer/store | Shared explorer/store with PROJECT adapter | Preserve one asset root and use one authoritative live state |
| Create/upload/rename/delete/save | App file operations and editor actions | Shared file operations and scope adapters | Preserve path validation, actual server-returned filenames and failure behavior |
| Tabs and unsaved changes | Code store; its own remembered identity | Files store; scoped remembered identity | Migrate tab identity deliberately; never imply remembered tabs recover dirty text |
| Rich file formats | Shared editing/viewing foundation | Shared foundation plus scope-specific integrations | Preserve editable vs view-only formats; test Office/binary save contracts |
| MCP JSON | Plain code-oriented handling | Specialized MCP editor integration | Retain necessary form/raw editing workflows |
| Owner SMSS | Not the normal Code asset adapter | Owner-only synthetic entry | Keep discoverable, separately authorized and validated |
| Assistant file changes/diffs | App-specific mutation integration | No equivalent shared instance connection in inspected Apps composition | Route events to canonical state; preserve change review |
| Run app / Run Python file | App workbench integrations | Not interchangeable with generic editor commands | Add app capabilities without showing them in unrelated resources |
| Build errors / status | Code file markers and app status integration | Generic file experience | Preserve error-to-file/line routing and correct app context |
| History and restore | Rechecks open buffers as external changes | Uses dirty warning and reloadAll | Choose one explicit dirty-buffer policy |
| Refresh | Explorer-tree refresh at Code command | Tree plus active clean buffer; separate history refresh | Define scope and outcome rather than reuse mismatched buttons |
| Shared consumers | Apps-specific orchestration | PROJECT, ENGINE and USER contexts | Avoid app-only assumptions in shared code |

Evidence: [E02–E06](Uday-App-Development-Evidence-2026-11-23.md#e02--apps-composition-and-editor-roles), [E10](Uday-App-Development-Evidence-2026-11-23.md#e10--drawer-behavior), [E15](Uday-App-Development-Evidence-2026-11-23.md#e15--smss-and-authorization-boundaries).

| Option | Advantage | Cost / unresolved problem | Recommendation |
|---|---|---|---|
| Keep separate with clearer names | Smaller immediate migration; can clarify current capabilities | Same files still have split state; names alone cannot prevent save/refresh confusion | Acceptable interim option if integration risk is high |
| Rename only | Low visible change | Does not resolve duplicate editing or architectural coordination | Insufficient as the complete response |
| One Files destination with app capabilities | Matches other perspectives and gives users one editing location | Requires shared-state, capability, history, assistant and error-navigation migration | Preferred direction, subject to U02–U04 and product decision P02 |

The proposed implementation approach is a shared editor core with resource adapters and explicit optional app capabilities. It is not a replacement editor built only for Apps, and it should not leak Build/Publish into User Settings or model/resource files. The canonical state can also be introduced while temporarily retaining two navigation entries if that is the safer approved migration.

## Complete task list and dependency sequence

Priority means proposed delivery order, not a production severity label. All implementation tasks below are future work; this research executed the documentation request.

| ID | Task / output | Priority | Prerequisites |
|---|---|---|---|
| U01 | Confirm target baseline and end-to-end user journeys | First | None |
| U02 | Reconcile existing GitLab file-editor issues | First | U01 |
| U03 | Define file scopes, capabilities and permission contracts | First | U01 |
| U04 | Decide Files/Code destination and migration boundaries | Decision | U02, U03 |
| U05 | Resolve subscription relay versus local-source architecture | Decision | U01, U03 |
| U06 | Establish shared editor state and app capability integration | High; conditional design | U04 |
| U07 | Make editing, saving and CRUD behavior dependable | High | U03, U06 |
| U08 | Implement coherent refresh and external-change handling | High | U07 |
| U09 | Deliver the approved relay/sync contract and recovery | High; selected path only | U05, U08 |
| U10 | Unify history, diff and safe restore behavior | High | U07, U08 |
| U11 | Make build and preview state reliable and understandable | High | U07, U08; U09 if local-source build input is selected |
| U12 | Clarify and harden publish/unpublish experience | High | U03, U11 |
| U13 | Define drawer visibility and actionable diagnostics | Normal | U06, U11 |
| U14 | Define terminal purpose, availability and lifecycle | Normal | U01, U03 |
| U15 | Compare chat with a pinned SEMOSS experience and decide UX | Discovery | U01, U02 |
| U16 | Complete attachment/context behavior for supported models | Normal | U05, U15 |
| U17 | Clarify model, agent and resource selection | Normal | U03, U15 |
| U18 | Integrate assistant progress, file changes and recovery | High | U08, U09, U11, U13, U16, U17 |
| U19 | Complete new-app onboarding and first successful preview | High | U11, U12, U16, U17 |
| U20 | Give bounded Configuration recommendation | Low | U01, U19 |
| U21 | Verify shared consumers, permissions and novice journeys | Release gate | Applicable implementation tasks U06–U19 |
| U22 | Deliver documentation, release evidence and handoff | Release gate | U21; U20 decision may be deferred |

**Wave 1 — establish facts:** U01, then U02/U03; begin U05 and U15 discovery as their evidence becomes available. No reason to wait for visual polish to resolve the architecture discrepancy.

**Wave 2 — agree contracts:** U04 and U05 decisions; role and file-state contract; chat decision from U15. Terminal discovery U14 can proceed independently. Product approval here means an agreed implementation direction, not permission to perform the present documentation task.

**Wave 3 — protect work:** U06 → U07 → U08; then U09 and U10. Integrate U11 once build inputs and saving are unambiguous. Prove dirty-buffer behavior before moving visible navigation.

**Wave 4 — complete the development loop:** U12/U13, U16/U17, then U18/U19. Implement the approved task slices with shared-component checks throughout.

**Wave 5 — verify and deliver:** U21 → U22. Keep U20 bounded and defer its implementation if it competes with reliability. An unresolved local-sync decision blocks that branch, not unrelated server-model editor improvements.

## Detailed task cards

Each card separates inspected behavior from proposed work. “Acceptance” describes evidence to collect during future implementation, not checks already passed. Source links point to implementation entry points and fuller citations in the evidence register.

### U01 — Confirm target baseline and user journeys

**Problem and current evidence.** The assignment is dated after all four local HEADs. Some Support records describe integration not present in the local Engine revision. Configuration, subscription behavior and terminal descriptions diverge. Planning against a presumed deployment could solve the wrong problem. [E01](Uday-App-Development-Evidence-2026-11-23.md#e01--assignment-and-scope), [E21](Uday-App-Development-Evidence-2026-11-23.md#e21--conflicts-between-assignment-docs-and-local-implementation).

**Work in order:**
1. Record intended client/engine/server/support revisions, template/system-app versions and deployment environment. Preserve existing local modifications.
2. Obtain owner, editor and viewer test accounts and a disposable app. Record browser/Desktop and supported OS paths.
3. Observe create, chat-edit, manual edit, Run, preview, history restore, publish and unpublish. Record the actual initial panel, available controls and error states.
4. Define two representative journeys: a novice building through chat and an owner reviewing/manual-editing before release. Add an editor collaborating without publishing rights.
5. Agree success outcomes and prioritize reproduced blockers; label version mismatches separately from feature gaps.

**Output and affected areas.** A tested version matrix, journey map and reproducible baseline evidence across all four repositories.

**Acceptance and verification.** Each observed result identifies its environment and role. A failed build, denied operation and absent terminal configuration are recorded accurately. No source-inferred behavior is marked runtime-verified.

**Dependencies / questions.** None. Evidence gaps G01/G04; product P01/P14. Do not wait for a preferred UI layout to establish this baseline.

### U02 — Review and reconcile existing GitLab editor issues

**Problem and current evidence.** The assignment explicitly requires this review. Current issue contents were inaccessible in this session. Historical issue numbers do not substitute for the editor backlog. [E19](Uday-App-Development-Evidence-2026-11-23.md#e19--existing-gitlab-tickets-missing-evidence).

**Work in order:**
1. Obtain authenticated read access or an authorized export of relevant client and cross-repository issues, including linked discussions and merge requests.
2. Search by Files, Code, editor, save, refresh, history, SMSS, upload, rename, conflicts, attachments and app development; include unlabeled issues identified by maintainers.
3. For each issue record URL, description, affected role/resource, reproduction, intended outcome, current status and target version.
4. Map each issue to one task in this plan, noting dependencies and duplicate symptoms. Reproduce important claims against U01's baseline.
5. Amend this breakdown where existing acceptance criteria contradict assumptions. Create new issues only for actual untracked work.

**Output and affected areas.** A backlog crosswalk with a disposition for every relevant issue; implementation tickets can reference it.

**Acceptance and verification.** No issue is declared closed or implemented from a commit title alone. No duplicate ticket is created without checking overlap. File-editor requirements from actual discussions are reflected in U04/U07/U10/U21.

**Dependencies / questions.** U01. G02 blocks claiming the assignment's ticket-review requirement is complete and finalizing the merger scope. This is a repository-access request, not a product policy question.

### U03 — Define scope, permission and capability contracts

**Problem and current evidence.** The shared editor handles PROJECT, ENGINE and USER scopes. App assets, project SMSS, insight attachments and generated preview are different kinds of data. Owners alone get project SMSS; editor access permits source/build operations but not publishing. [E03](Uday-App-Development-Evidence-2026-11-23.md#e03--asset-roots-adapters-and-capability-overlap), [E15](Uday-App-Development-Evidence-2026-11-23.md#e15--smss-and-authorization-boundaries).

**Work in order:**
1. Inventory every Files consumer, including User Settings, and its adapter, scope identity, formats, history and write capabilities.
2. Write a capability matrix for ordinary assets, SMSS, history, Python Run File, app Run, assistant changes and publishing.
3. Trace authorization at the client, API and Engine levels. Include role revocation during an open tab and stale requests arriving after resource changes.
4. Define normalized paths and identity keys using scope plus resource ID. Keep synthetic metadata entries separate from asset APIs.
5. Record differences in concurrency and save contracts, including project versus engine SMSS version handling.

**Output and affected areas.** Shared-editor contract covering FilesView, file-workbench adapters, project APIs and server/engine permission handlers.

**Acceptance and verification.** Owner SMSS remains accessible; an editor cannot retrieve/save it through direct requests. USER files cannot inherit app capabilities or leak into another user's state. Role loss invalidates sensitive state and prevents late saves without silently claiming success.

**Dependencies / questions.** U01; reconcile U02 findings as they arrive. Runtime V01/V02. P11 only where intended resource-policy UX remains unclear; do not ask the PO to rediscover existing owner-only rules.

### U04 — Decide Files versus Code before migration

**Problem and current evidence.** Same app assets and shared store machinery appear in two separately stateful experiences. Code has app orchestration that a generic Files tab does not automatically inherit. [E02–E06](Uday-App-Development-Evidence-2026-11-23.md#e02--apps-composition-and-editor-roles).

**Work in order:**
1. Validate the capability comparison above against U01 and the actual GitLab issues.
2. Walk concrete tasks through keep-separate, rename and consolidate options: edit code, update MCP JSON, edit SMSS as owner, inspect an image, restore, run and follow a build error.
3. Recommend one Files destination with optional app capabilities if preservation can be demonstrated; document any reason to retain two destinations temporarily.
4. Specify navigation, initial tab, keyboard commands, remembered state and links that currently target PROJECT_CODE.
5. Agree migration slices and rollback conditions before changing the tab structure.

**Output and affected areas.** A bounded decision record and annotated user-flow prototype, covering Apps definitions, Code workspace, Files and shared navigation.

**Acceptance and verification.** The chosen option accounts for every unique capability and every shared consumer. Owners retain SMSS; novice users know where to edit; build errors still open the right file. The decision is explicit rather than inferred from “probably” in the assignment.

**Dependencies / questions.** U02/U03. P02 blocks navigation/consolidation implementation. Discovery and isolated reliability fixes can continue without a merger decision.

### U05 — Resolve the subscription development architecture

**Problem and current evidence.** The assignment says local source is pushed to the server. Current Desktop code launches a controlled local CLI, exchanges model-turn text and leaves app tools/files/builds on the server. No inspected implementation establishes a project-source watcher/uploader. [E07](Uday-App-Development-Evidence-2026-11-23.md#e07--local-subscription-execution-discrepancy).

**Work in order:**
1. Confirm whether another intended branch or released feature implements local editing; inspect that exact version if supplied.
2. Explain three distinct paths: browser with server model; Desktop with server model; Desktop with subscription model relay.
3. Ask whether the requested outcome is reliable relay-driven server editing or a new local-source workflow. Do not equate a local model subscription with local file ownership.
4. For relay, document the server source of truth and user-visible reconnect/CLI failure semantics.
5. For true local editing, define direction, source of truth, project-folder mapping, exclusions, deletion/rename rules, binary handling, conflict policy, permissions, reconnect and build synchronization boundaries before implementation.

**Output and affected areas.** Architecture decision covering Desktop bridge, desktop-turns, Engine model/agent relay and any proposed source transport.

**Acceptance and verification.** One approved diagram identifies where files are edited and stored, where tools run and what crosses the boundary. Both attachment limitations and platform support are explicit. No local watcher is estimated as a small UI fix without its transport/conflict contract.

**Dependencies / questions.** U01/U03. P01 and G01 are blocking for U09's implementation branch; P09/P13 affect supported behavior.

### U06 — Establish shared editor state and app capabilities

**Problem and current evidence.** Code and Files instantiate separate stores. Assistant updates target Code; Run saves through that store. A one-tab UI must not leave disconnected buffers behind. [E02–E05](Uday-App-Development-Evidence-2026-11-23.md#e02--apps-composition-and-editor-roles).

**Work in order:**
1. Choose resource-scoped ownership for the canonical live store under U04's decision.
2. Separate generic read/write/rename/history/SMSS adapters from optional app functions: Run, assistant change review, build markers and status.
3. Connect both navigation paths to the chosen state during migration; remove duplicate listeners/providers only when their consumers have moved.
4. Migrate remembered tab keys without promising recovery of unsaved text. Decide what happens to open tabs and old navigation targets.
5. Update problem links, commands, preview controls, leave guards and app-specific editor decorations.
6. Verify resource switching and ownership changes dispose only the intended state.

**Output and affected areas.** File-workbench, app-file-workbench, FilesView/useFileBrowser, Code workbench/workspace and panel definitions.

**Acceptance and verification.** Editing a file through any retained app entry produces one dirty buffer. Assistant changes, history restore and refresh reach that state. Run sees the same edits the user sees. ENGINE and USER consumers do not receive app-only controls. A late response for App A cannot mutate App B.

**Dependencies / questions.** U04; U03 contract. P02. Test store identity and cross-consumer behavior before removing navigation entries.

### U07 — Make editing, saving and file operations dependable

**Problem and current evidence.** The editor supports multiple save paths. Text, Office and SMSS operations are not one atomic transaction. Conflicted tabs are skipped by saveAll, and the asset save API does not supply comprehensive expected-revision protection. [E04](Uday-App-Development-Evidence-2026-11-23.md#e04--save-and-refresh-safety), [E15](Uday-App-Development-Evidence-2026-11-23.md#e15--smss-and-authorization-boundaries).

**Work in order:**
1. Define visible states: clean, dirty, saving, saved, save failed and conflict. Distinguish saving some files from saving all.
2. Verify create/upload/rename/delete, nested paths, collisions, case behavior and server-returned actual filenames. Refresh the correct tree and open-tab paths.
3. Preserve edits after failed writes; surface which items succeeded when mixed save types partially fail.
4. Reproduce multi-user same-file updates and determine whether expected-revision support is needed server-side. Do not market a client warning as a concurrency guarantee.
5. Specify explicit keep/reload/overwrite behavior for conflicts and confirmation for destructive operations.
6. Preserve special SMSS validation and owner checks; verify viewer-only formats cannot accidentally invoke unsupported save paths.

**Output and affected areas.** Shared store, format editors, app-assets and Files adapters, asset reactors and SMSS endpoints.

**Acceptance and verification.** Save failure leaves recoverable content. Rename preserves the correct buffer identity. Conflicts are never silently overwritten by Save All. Partial success names unsaved items. Closing/navigating with dirty content follows an explicit policy, including role-change interruption.

**Dependencies / questions.** U03/U06. P04/P05 set user-visible policy; V02/V03 establish technical concurrency and format behavior.

### U08 — Implement coherent refresh and external-change handling

**Problem and current evidence.** Code's refresh is tree-oriented; Files refresh reloads only the active clean file, or history when viewing history. Recognized assistant mutations update Code separately. A title-bar icon alone cannot reconcile these scopes. [E04–E05](Uday-App-Development-Evidence-2026-11-23.md#e04--save-and-refresh-safety).

**Work in order:**
1. Define refresh targets: tree, selected clean buffer, other open clean buffers, history, resource metadata and preview. Specify which are included in the main action.
2. Route manual refresh and known mutations through a common resource-aware invalidation contract.
3. Preserve dirty buffers; flag server changes and missing/renamed files with actionable resolution.
4. Handle slow requests, resource switches, duplicate events and permission loss so older results cannot overwrite newer state.
5. Add progress/failure feedback and a retry path. Avoid remounting the entire workbench just to refresh a list.
6. Place the control according to shared title-bar conventions after its behavior is agreed. Keep preview reload distinct from source refresh.

**Output and affected areas.** Files/Code commands, store externalChange, history reload, project layout and shared title commands.

**Acceptance and verification.** An external server change becomes visible without losing local edits. Dirty deletion and rename cases remain recoverable. Refreshing App A cannot replace App B's tree. A successful metadata refresh does not unnecessarily end terminal/chat sessions. A failed refresh says what remains stale.

**Dependencies / questions.** U07. P03 determines control placement and breadth; V04 covers races and lifecycle. Title-bar location is a proposal in the assignment, not a fixed requirement.

### U09 — Deliver the selected relay or source-sync contract

**Problem and current evidence.** A novice needs confidence that the next build uses the intended files. The implementation path depends on U05; creating both architectures would expand scope without authorization. [E07](Uday-App-Development-Evidence-2026-11-23.md#e07--local-subscription-execution-discrepancy).

**Work in order, relay path:**
1. Explain that local subscription inference drives server-side app changes.
2. Verify CLI readiness, busy state, pending turns, cancellation, navigation cleanup, authentication expiry and reconnect.
3. Ensure successful server file changes invalidate the editor and failed turns do not claim files were changed.
4. Provide actionable recovery without duplicating already-completed server tool effects.

**Work in order, only if true local-source sync is selected:**
1. Implement authenticated app/folder binding and agreed path containment/exclusions.
2. Stage changed files with version checks, batching, rename/delete semantics and clear per-file errors.
3. Reconcile concurrent server/assistant changes, reconnect and interrupted uploads without silent last-writer-wins behavior.
4. Make Build wait for the agreed sync completion boundary and identify the uploaded revision. Protect generated output and local credentials according to the approved contract.
5. Revoke writes immediately when permissions or binding change.

**Output and affected areas.** Desktop runner/bridge, desktop-turns and agent integration; new transport/server work only for the approved source-sync branch.

**Acceptance and verification.** The user can distinguish model unavailable, server disconnected, pending changes, conflict and ready-to-build. Retry does not falsely duplicate completed edits. No local-source status is displayed for a model-only relay.

**Dependencies / questions.** U05/U08. P01/P13; V05. The local-source branch is a conditional project-sized feature, not a confirmed existing implementation defect.

### U10 — Unify history, diff and safe restore

**Problem and current evidence.** The two app editors handle dirty buffers differently on restore. Project revision restore rebuilds preview separately and may report source success with build failure. A file-filtered history view still invokes project revision restore. [E06](Uday-App-Development-Evidence-2026-11-23.md#e06--history-and-restore).

**Work in order:**
1. Explain timeline entries, file filters, diffs and source revision selection in user terms.
2. Make whole-project restore scope explicit; do not imply that selecting a file changes only that file.
3. Adopt one dirty-buffer policy: save first, preserve as conflicts, or explicitly discard selected work. Never silently mix the existing two behaviors.
4. Show restore progress and separate source restoration from optional preview rebuild.
5. Refresh tree/history and reconcile all open buffers, including removed/renamed paths.
6. Explain whether the latest preview is stale after a failed rebuild and that publishing requires a separate owner action.
7. Keep SMSS and published-release rollback outside source-history claims unless explicitly implemented.

**Output and affected areas.** Files history, Code workspace, shared store and ProjectCommitRestoreReactor.

**Acceptance and verification.** Restoring from a file-filtered view warns about project scope. Dirty content follows the chosen policy. A successful source restore with failed build is reported as partial success, not “nothing happened.” Published release is not automatically changed by a call to PublishProject during restore.

**Dependencies / questions.** U07/U08; integrate rebuild verification with U11. P04/P06; V06. Verify actual Git-tracked generated content before promising complete release isolation.

### U11 — Make build and preview reliable

**Problem and current evidence.** Run saves through the Code store, then builds. saveAll can skip conflicts. BuildApp has server-side staging/locking and preserves the last successful preview on failure, but a stale preview can still look current to a user. [E04](Uday-App-Development-Evidence-2026-11-23.md#e04--save-and-refresh-safety), [E08](Uday-App-Development-Evidence-2026-11-23.md#e08--build-and-preview-lifecycle).

**Work in order:**
1. Define a pre-build contract: exact save set, unresolved-conflict behavior and pending sync behavior.
2. Reproduce Run with dirty Files content and conflicted buffers; ensure the build cannot claim to include skipped edits.
3. Show saving, building, success, failure and stale-preview states; retain last-good preview with a clear explanation.
4. Correlate build requests/results with app identity and, where feasible, source revision/digest. Reject stale callbacks after switching apps.
5. Handle builder unavailability, timeout, malformed output, absent client source and asset-base issues without losing the last useful preview.
6. Refresh the embedded preview after successful installation; keep plain preview reload separate from rebuild.
7. Expose a concise failure message and an accessible route to diagnostics.

**Output and affected areas.** use-run-app, app-build API, build stores, BuildAppReactor, preview renderer and portal route.

**Acceptance and verification.** The preview corresponds to the reported successful build. Conflicts or failed saves cannot silently produce a misleading “latest changes built” outcome. A failed rebuild leaves the last-good preview labeled appropriately. A delayed result from a previous app is ignored.

**Dependencies / questions.** U07/U08; U09 if local files are build inputs. P05/P06; V07. Proposed revision labeling requires an explicit API contract if the current response lacks it.

### U12 — Clarify publishing, unpublishing and sharing

**Problem and current evidence.** Owner-only PublishProject releases preview into portals. CompileAppReactors compiles Java. Current combined action naming can blur these effects. Published access remains subject to authorization. [E09](Uday-App-Development-Evidence-2026-11-23.md#e09--publish-compile-and-portal-access).

**Work in order:**
1. Document exact effects of Run, preview reload, Java compile, Publish and Unpublish.
2. Ensure the owner knows which successful preview will be released and whether source has changed since that build.
3. Label combined operations by their actual effects; handle compile-success/publish-failure and build-success/publish-failure separately.
4. Preserve the previous released portal on failed release and provide a retry of only the necessary step.
5. Make unpublish consequences explicit: remove released availability while retaining development source/preview according to current contracts.
6. Verify published-link access for allowed users and unauthorized users; do not equate release with public sharing.
7. Explain the Java/shared-runtime limitation when relevant to apps that use custom reactors.

**Output and affected areas.** Publish controls/API, Publish/Unpublish reactors, portal endpoint/filter and user guide.

**Acceptance and verification.** Editors can build but cannot publish via UI or direct calls. Owners can release a reviewed preview. Failure does not claim a new release. Unpublish leaves development work usable. Java compile is not labeled as frontend compilation.

**Dependencies / questions.** U03/U11. P06 decides stale-preview release policy and language; V08 verifies permissions and partial failures. No broader access-control redesign is included.

### U13 — Make the drawer contextual and actionable

**Problem and current evidence.** Apps registers Output and Problems, but runtime drawer starts closed with no tabs. Explicit Run opens Output and failure surfaces Problems. Assistant builds record results without necessarily stealing focus. Problems currently routes files into PROJECT_CODE. [E10](Uday-App-Development-Evidence-2026-11-23.md#e10--drawer-behavior).

**Work in order:**
1. Define an event table for initial load, explicit Run, assistant build, failure, success, dismissal and app switch.
2. Decide which events open/focus the drawer, whether user dismissal persists for the session, and how errors remain discoverable.
3. Show app/build identity, time, result and diagnostics; distinguish final output from any future live log stream.
4. Route problems to the canonical file editor and valid line; provide a fallback when parsing or file lookup fails.
5. Preserve useful geometry without leaking content from another resource.
6. Keep Terminal in its separate tool surface unless a separate product decision changes that architecture.

**Output and affected areas.** Drawer slice, build result store, Output/Problems panels, command controls and file navigation.

**Acceptance and verification.** First load is understandable without empty diagnostic noise. A failed explicit build has an obvious next step. Assistant background activity follows the agreed focus rule. Problem links work after consolidation and missing files fail gracefully. Switching apps clears or isolates results.

**Dependencies / questions.** U06/U11. P07; V09. Durable build history or real-time streaming is a separate capability, not assumed in this task.

### U14 — Define terminal purpose, limits and lifecycle

**Problem and current evidence.** Input is shell text wrapped in Command on the server; Python Run File uses a different API. Chroot/instance flags govern availability. Terminal state belongs to a resource workbench; stopping UI polling does not establish server-process cancellation. [E11](Uday-App-Development-Evidence-2026-11-23.md#e11--terminal-purpose-and-lifetime).

**Work in order:**
1. Identify supported user tasks and commands in the target environment, execution directory and relation to app files.
2. Distinguish Shell, Run Python File and frontend Run App in labels/help. Explain whether running a file uses current buffer text.
3. Verify disabled/chroot-missing/permission-denied behavior and expose an understandable unavailable state.
4. Document resource switch, role change, successful refresh, failed refresh and window/navigation effects on sessions.
5. Test long-running jobs, stdin prompts, disconnect and cancellation; name exactly what Stop terminates.
6. Decide how prominently novices should see Terminal and whether advanced help is sufficient.
7. Ensure terminal-induced file changes can be refreshed safely without assuming every command creates a Git commit.

**Output and affected areas.** Terminal console/API, execution/session stores, lifecycle ADR, CommandReactor and CmdExecUtil; concise user-facing help.

**Acceptance and verification.** Users can identify where commands run. Unavailable shell features produce actionable explanations. No button claims to kill a server process if it only stops polling. Session teardown cannot silently imply a job was cancelled. App Build remains a distinct action.

**Dependencies / questions.** U01/U03. P08; V10/G04. The interaction is not an unrestricted local terminal and must not be documented as a raw Pixel REPL.

### U15 — Compare chat with SEMOSS and agree the desired flow

**Problem and current evidence.** Bastion already has attachments, models, App Builder/custom agents and app-context integration. Historical upstream-base code has similar composer limits and agent selection, but a full current SEMOSS journey was not verified. [E13–E14](Uday-App-Development-Evidence-2026-11-23.md#e13--chat-attachments), [E20](Uday-App-Development-Evidence-2026-11-23.md#e20--semoss-comparison-preliminary-version-limited).

**Work in order:**
1. Pin the actual SEMOSS revision/demo and identify the comparable surface: Apps assistant versus general chat/Playground.
2. Run identical tasks: attach a design brief, ask for an app change, choose an agent/model, review changed files, recover from failure and build.
3. Compare discovery, defaults, context visibility, attachments, status, cancellation, recovery and permissions. Record versioned observations.
4. Retain useful established Bastion behavior; propose changes only where they improve the novice journey.
5. Agree a simple default path and an advanced path without requiring users to understand engine IDs or tool routing.
6. Coordinate shared chat conventions with Cowork work and avoid taking over its feature backlog.

**Output and affected areas.** Versioned comparison matrix, desired chat flow and scoped backlog feeding U16–U18.

**Acceptance and verification.** Every comparative claim has a revision or observed demo. Historical baseline findings are clearly labeled. “Match SEMOSS” is translated into specific user outcomes, not a vague mandate to copy its entire UI.

**Dependencies / questions.** U01/U02. G03; P10/P14. Existing local source supports a preliminary comparison; current upstream evaluation remains open.

### U16 — Make attachment and context behavior clear

**Problem and current evidence.** The composer permits up to five files, 10 MiB each, with previews/chips and draft recovery. Files upload to the chat insight. Subscription-model turns reject attachments; Desktop with a server model is a different case. [E13](Uday-App-Development-Evidence-2026-11-23.md#e13--chat-attachments).

**Work in order:**
1. Define supported formats per model path and explain attachment use versus app source import.
2. Preserve select, paste, drag/drop, removal, thumbnails and keyboard-accessible controls.
3. Validate limits before upload and align messages with backend/model constraints; handle partial upload, duplicate names and network failure.
4. Keep draft and pending files recoverable when submission fails; avoid reuploading or reusing references incorrectly on retry.
5. Explain the subscription limitation before users select an unsupported path. If richer input is desired, treat conversion/transport as an explicitly approved feature.
6. Define retention/reuse visibility with the product owner only where the current product contract is missing.
7. Verify that switching model/agent or clearing a draft has predictable effects on queued attachments.

**Output and affected areas.** Assistant composer, upload API, assistant slice, desktop-turns and model-capability feedback.

**Acceptance and verification.** Oversized/sixth files produce clear feedback; failed submit retains recoverable work. An attachment is not shown as an app source file unless an explicit import/copy action occurs. Unsupported subscription attachments are blocked consistently at UI and send path without affecting supported server-model usage.

**Dependencies / questions.** U05/U15. P09; V11. Model-specific format support cannot be inferred solely from the file picker accepting a file.

### U17 — Clarify models, agents and app resources

**Problem and current evidence.** App Builder is the default agent; model and custom-agent selections are separate. App resources influence model availability and agent context. Actual enforcement depends on server policy and must not be inferred from picker contents. [E14](Uday-App-Development-Evidence-2026-11-23.md#e14--models-agents-and-resources).

**Work in order:**
1. Label model choice as inference/provider choice and agent choice as behavior/tool workflow.
2. Make the default App Builder path usable without custom-agent knowledge.
3. Define unavailable, restricted, deleted and desktop-not-ready model states, including dependency lookup failure.
4. Decide how changing agent/model affects the existing conversation, draft and active run; prevent confusing mid-run effective changes.
5. Preserve custom-agent instructions and explain whether the chosen agent supports app editing/building.
6. Verify app resource selection against actual backend enforcement and role capability; explain failures in user terms.
7. Avoid putting access-control implementation details in the everyday novice flow.

**Output and affected areas.** Assistant settings/slice, app-assistant-models, app context/harness and Resources UI.

**Acceptance and verification.** A novice can use the default path. A custom agent remains distinguishable from a model. Missing or unauthorized dependencies fail safely and understandably. UI filtering does not replace direct backend authorization tests. Switching selection does not retroactively relabel an in-flight run.

**Dependencies / questions.** U03/U15. P10/P11; V12. Resource placement in Configuration is deferred to U20 and is not a prerequisite.

### U18 — Integrate assistant actions, progress and recovery

**Problem and current evidence.** Successful recognized file tools drive Code refresh/conflicts; recognized build tools update preview and build records. Failed/cancelled tools and unrecognized mutations need accurate treatment. The desired outcome is one coherent app state across chat and manual editing. [E05](Uday-App-Development-Evidence-2026-11-23.md#e05--assistant-mutations-and-build-feedback), [E07](Uday-App-Development-Evidence-2026-11-23.md#e07--local-subscription-execution-discrepancy).

**Work in order:**
1. Show understandable states: waiting for model, editing files, building, waiting for user, completed, failed and cancelled, only when the underlying events support them.
2. Normalize successful mutation events into the canonical store using actual returned paths and resource identity.
3. Preserve local edits as conflicts; expose reviewable changes instead of silently replacing dirty content.
4. Integrate build results with preview and the drawer without unnecessary focus changes.
5. Handle retry, disconnect, permission loss and navigation with explicit partial-completion messages.
6. Verify tool-name aliases and fallback refresh when supported operations do not emit a recognized fine-grained change.
7. Make “cancelled” precise: distinguish cancelled inference, completed file writes and an already-running build.

**Output and affected areas.** Assistant run store, mutation interpretation, canonical editor, desktop relay and build feedback.

**Acceptance and verification.** A failed run cannot claim all changes were undone if some writes completed. Assistant and user edits remain recoverable. New/renamed paths open correctly. Retrying does not blindly repeat completed side effects. Late events cannot affect a newly selected app.

**Dependencies / questions.** U08/U09/U11/U13/U16/U17. P05/P07; V04/V05/V13. This is orchestration of the app journey, not a new general agent framework.

### U19 — Complete new-app onboarding and first preview

**Problem and current evidence.** Creation, icon and dependency setup have separate success/failure boundaries. Navigation goes to the app route, while initial panel behavior must be observed. The React template mounts its provider directly, whereas bootstrap guidance describes waiting for embedded authentication. [E12](Uday-App-Development-Evidence-2026-11-23.md#e12--configuration-and-creation-mismatch), [E16](Uday-App-Development-Evidence-2026-11-23.md#e16--new-app-bootstrap-and-templates).

**Work in order:**
1. Agree the first useful action after creation: start building, describe the app, or finish necessary resources.
2. Separate successful app creation from failed optional icon/dependency follow-up so retries do not create duplicate apps.
3. Verify the generated template, model/resource availability and app-builder context on the target deployment.
4. Reproduce first-preview embedded-auth initialization; align template and bootstrap guidance if the mismatch affects runtime.
5. Guide the user through first request, changed files, Run, preview and owner publication with concise empty states.
6. Check newly created and older apps so template fixes are not assumed to migrate existing source automatically.

**Output and affected areas.** Create dialog/projects API, navigation, system template/bootstrap, embedded auth and novice guide.

**Acceptance and verification.** A new app reaches a working preview on supported paths. Partial setup failure leaves the created app recoverable. The initial panel has an obvious next action. Authentication initialization does not race the first embedded API request. Required resources are explained before an avoidable failed run.

**Dependencies / questions.** U11/U12/U16/U17. P12/P14; V14/G01. Template deployment may require updating persisted system content, not just a new client bundle.

### U20 — Give a bounded Configuration recommendation

**Problem and current evidence.** The assignment calls Configuration icon-only and leans toward retaining it. The inspected panel includes additional reactor, update and MCP-related content. The target build must settle this discrepancy. This is explicitly low priority. [E12](Uday-App-Development-Evidence-2026-11-23.md#e12--configuration-and-creation-mismatch).

**Work in order:**
1. Confirm actual target contents and initial app landing behavior using U01/U19.
2. Compare the three requested options: retain Configuration; move Resources into it; move icon elsewhere and remove it.
3. Account for owner restriction, resource discovery, reactor/ZIP operations and new-app navigation.
4. Recommend retaining Configuration provisionally, with clearer grouping only if the verified content warrants it.
5. Record a small follow-up only if there is a concrete usability problem. Defer implementation when reliability work remains.

**Output and affected areas.** Short decision note; optional bounded changes to Configuration/create navigation after agreement.

**Acceptance and verification.** All existing capabilities have a destination; no owner controls disappear; new-app landing remains useful. The recommendation is based on the target build and respects the low priority.

**Dependencies / questions.** U01/U19. P12. Do not turn this into a settings architecture overhaul or block U21/U22 on cosmetic work.

### U21 — Verify shared consumers, permissions and novice journeys

**Problem and current evidence.** Most risk lies across boundaries: shared editors, separate roles, desktop/server paths, asynchronous events and build/publish effects. Existing unit tests provide starting points but were not executed during research. [E17](Uday-App-Development-Evidence-2026-11-23.md#e17--existing-tests-as-future-verification-entry-points).

**Work in order:**
1. Extend targeted existing tests for changed behavior; avoid tests that merely mirror implementation.
2. Run the shared-consumer and end-to-end matrix below against the agreed version set.
3. Reproduce concurrency with two sessions and dirty local work; exercise network failure and stale events.
4. Use owner/editor/viewer accounts and direct API calls for restricted operations.
5. Observe representative novices completing the agreed journeys without coaching; record confusion separately from defects.
6. Resolve blocking failures, document remaining limitations and obtain the agreed acceptance evidence.

**Output and affected areas.** Focused tests, runtime evidence and task-to-acceptance traceability across the changed repositories.

**Acceptance and verification.** No silent data loss in tested conflict/refresh/restore cases. No owner capability leaks. App features do not break ENGINE/USER Files. Build, preview and publish outcomes are distinguishable. Supported Desktop and browser paths meet their respective contracts.

**Dependencies / questions.** Applicable implementation tasks U06–U19. P13/P14 define platform and success scope. Deferred low-priority Configuration work is recorded, not treated as an undisclosed failure.

### U22 — Deliver docs, rollout evidence and handoff

**Problem and current evidence.** Client bundles, Java changes, system app/templates and persisted volumes deploy differently. Documentation must match the delivered behavior rather than repeat outdated terminal, sync or Configuration descriptions. [E18](Uday-App-Development-Evidence-2026-11-23.md#e18--deployment-and-maintenance-context).

**Work in order:**
1. Record completed task slices, resolved decisions, known limitations and actual GitLab links.
2. Update relevant user guidance: where edits live, refresh/conflicts, restore scope, Run versus Publish, terminal limits and attachment/model behavior.
3. Produce a release-impact checklist identifying client, Engine, Server and system-content changes; coordinate deployment with existing owners.
4. Record migration effects on remembered tabs, old apps and existing volume-mounted templates/system agents.
5. Verify the agreed deployment with smoke checks; retain a rollback/recovery note for changed behavior.
6. Hand off support symptoms and recovery steps, with version identifiers and evidence.

**Output and affected areas.** Support guide updates, release notes and concise verification/handoff record.

**Acceptance and verification.** Documentation describes the delivered version. No stale claim of local source sync remains if the relay path was selected. Support can distinguish build failure, old preview, denied publish, terminal unavailability and local-model failure. No app-development change is declared released merely because the client bundle was deployed.

**Dependencies / questions.** U21; G01/G04 resolved for the release target. This task coordinates delivery; it does not assign Uday ownership of the separate CI/CD initiative.

## Clarifications to take to the product owner

These are remaining decisions, not questions whose answers were already available in code. “Blocks” means it blocks the indicated future implementation choice, not the research documentation delivered here. Proposed defaults are recommendations for discussion.

| ID | Question and why it remains open | Sources already answer | Proposed default / scope effect | Blocks |
|---|---|---|---|---|
| P01 | Does “subscription file syncing” mean a new local-source editing workflow, or should the current local-model/server-files relay be made clearer and more reliable? If a newer implementation is intended, which version? | E07 establishes the inspected relay; no source uploader was established | Keep server files authoritative until a different architecture is explicitly selected; do not invent a watcher | U05/U09 branch; local-input part of U11 |
| P02 | Should Apps expose one Files destination, or retain separate destinations temporarily while state is unified? Which unique Code interactions must remain directly visible? | Both reach the same assets; Code supplies app integrations; owner SMSS exists in Files | One Files destination after capability preservation and backlog review | U04/U06 navigation design |
| P03 | Should the main refresh action refresh files only, or also metadata/history/preview? Is title-bar placement desired across perspectives? | Current controls refresh different scopes; preview reload is distinct | Scope-aware refresh with explicit feedback, preserve dirty buffers, coordinate placement with Jon | U08 control contract; not discovery |
| P04 | On source restore or external replacement, should dirty edits be saved first, preserved as conflicts, or discarded only after an explicit choice? Is whole-project restore sufficient? | Existing editors differ; restore currently operates on project revision, not a single selected file | Preserve work and explain whole-project scope; do not add file-only restore without a requirement | U07/U10 final UX |
| P05 | Should Run be blocked by unresolved conflicts/failed saves, or may users explicitly build the last server-saved version? | saveAll skips conflicts; Run then builds | Block ambiguous Run; an explicit “build saved version” could be a later advanced choice | U07/U11/U18 pre-build policy |
| P06 | Must Publish require the latest successful build with no newer source edits, or may an owner intentionally release an older reviewed preview? What language should distinguish Java compile? | Build/compile/publish differ; owner publishes; preview and release are separate static copies | Show exact preview state and require an explicit choice if source is newer; retain current role boundaries | U12 release policy; U10 messaging |
| P07 | Which events should open/focus Output or Problems, especially background assistant builds, and should dismissal be respected? | Explicit runs open diagnostics; assistant recording is quieter; initial drawer has no tabs | Show failures clearly, avoid stealing focus for routine assistant success | U13/U18 focus behavior |
| P08 | Is Terminal an advanced optional tool or part of the novice path? Which use cases must it support, and what should Stop promise? | Shell/Python paths, configuration dependence and session ownership are established | Keep discoverable as advanced; describe only proven cancellation semantics | U14 final prominence/help |
| P09 | Is text-only subscription chat acceptable, or are attachments required there? Which file types, reuse/retention expectations and model paths are product commitments? | Current five-file/10 MiB UI limits; insight uploads; subscription refusal | Preserve supported server-model attachments and explain subscription limitation; richer relay requires separate design | U16 scope; U05 architecture if richer inputs required |
| P10 | Should App Builder be the strongly guided default with custom agents advanced? What should happen to conversation context when the agent/model changes? | Agent and model differ; custom selection exists | Keep a simple default, show effective selection, apply changes predictably to future runs | U15/U17 |
| P11 | What should users understand an app's selected Resources to mean: available context, allowed dependencies, or a strict execution boundary in the target deployment? | UI selection alone is not enforcement; policies/configuration matter | Match wording to verified server policy; do not imply guarantees the environment lacks | U17 wording; backend expansion only if explicitly required |
| P12 | After baseline verification, keep Configuration and choose a better initial creation destination, or pursue one of the larger relocation options? | Local panel has more than icon; route navigation does not prove selected panel | Retain Configuration; choose a useful first-app step; defer cosmetic movement | Only U19 landing decision/U20 optional changes |
| P13 | Which browser/Desktop operating systems and model paths must be supported for this delivery? | Current Desktop main documentation does not establish all-platform support; local Windows workspace is not a product commitment | Test explicitly supported combinations; do not borrow unrequested worktree behavior | U09/U16/U21 coverage |
| P14 | What observable novice-user outcomes define completion, and which journeys are required for the first delivery? | Umbrella assignment requires end-to-end usability but supplies no measurable threshold | Require create → change → successful preview, recovery from one failure, and owner publish without technical coaching; agree participants/threshold | U01/U15/U19/U21 acceptance |

### Missing evidence: request from repository or environment owners

| ID | Exact missing item | Why it is needed | Affected tasks / closure evidence |
|---|---|---|---|
| G01 | Intended deployed revisions, system-app/template versions and any newer subscription implementation | Local repos predate assignment; descriptions conflict | U01/U05/U19: version matrix and observed target behavior |
| G02 | Authenticated GitLab editor backlog or exported issues with comments/linked MRs | Explicit assignment requirement; no current ticket contents accessible | U02/U04: issue-to-task crosswalk with current status/reproduction |
| G03 | Pinned current SEMOSS revision or accessible comparable demo | Historical comparator cannot prove today's chat UX | U15: versioned side-by-side task observations |
| G04 | Target environment configuration and test accounts | Terminal availability, resource enforcement, portal access and deployment state vary | U01/U14/U17/U21: verified settings/roles and runtime outcomes without publishing secrets |

### Engineering questions to answer by inspection and tests first

| ID | Investigation | Expected evidence and where it feeds the plan |
|---|---|---|
| V01 | Are role revocation and stale resource callbacks safe across editor, assistant, SMSS and portal paths? | Direct API and multi-session checks; U03/U06/U21 |
| V02 | Which writes have revision checks, and where can simultaneous users overwrite each other? | Request/response contract and race reproduction for assets and project/engine SMSS; U03/U07 |
| V03 | Which formats are editable, what are save payloads/limits, and how are partial multi-format saves reported? | Capability matrix and representative binary/Office/text cases; U07/U21 |
| V04 | Which file mutations produce events, and do refresh/retry callbacks protect newer edits and app identity? | Assistant/manual/terminal/external-change scenarios; U08/U18 |
| V05 | What exactly survives a desktop relay disconnect/cancel, and can retries repeat completed tool effects? | Controlled local-model failure/reconnect cases; U09/U18 |
| V06 | Which files are actually tracked/restored, including generated assets, and how does failed rebuild affect preview/release? | Disposable-app Git/restore traces and portal checks; U10 |
| V07 | Can Run proceed after skipped conflicts or edits in a separate store, and how is build input identified? | Reproduction plus targeted tests/API observation; U11 |
| V08 | Are failed publish copies, Java compile effects, release access and unpublish preserved correctly? | Owner/editor/viewer direct calls and partial-failure tests; U12 |
| V09 | Do diagnostic links, tab lifetimes and focus rules survive consolidation/resource switches? | Drawer/component and browser-level checks; U13 |
| V10 | Which commands work in deployed chroot, what directory is used, and what does cancellation terminate? | Environment-specific shell/Python/session observations; U14 |
| V11 | What formats/limits does each supported model path actually handle, and what survives upload/submit retries? | Attachment matrix and failure tests; U16 |
| V12 | Which dependency/resource restrictions are enforced by the backend, and how do model/agent changes affect active runs? | Configured backend checks and run-state tests; U17 |
| V13 | Can partial assistant completion, failed tools and late events be represented without false success/rollback claims? | Tool-event traces and recovery scenarios; U18 |
| V14 | Does the template/bootstrap auth discrepancy reproduce for a newly created embedded app? | First-preview test against pinned SDK/template/server versions; U19 |

## Verification matrix for delivery

These checks are planned, not reported as passed.

| Area | Required scenarios |
|---|---|
| Shared editor | App PROJECT, another PROJECT consumer, representative ENGINE consumer, USER Settings files; supported editable/view-only formats |
| Unsaved work | Save success/failure; mixed partial save; dirty close/navigation; dirty refresh; conflict keep/reload; rename/delete while open |
| Concurrency | Two sessions on one file; assistant versus manual edit; app switch during pending read/save/build; ownership loss |
| History | File-filtered history; whole-project restore; dirty buffers; removed files; restore success + rebuild failure; SMSS remains separate |
| Build/preview | New app; older app; no client source; failed builder; timeout; skipped-conflict reproduction; stale preview label; successful refresh |
| Publish | Owner success; editor/viewer denial; source newer than preview; failed release; Java compile partial success; unpublish; authorized link access |
| Drawer | Initial state; user Run; assistant build; failure/success; dismissed drawer; unparseable problems; missing file; resource switch |
| Terminal | Enabled and disabled environment; cwd; Python file; stdin; long job; disconnect; refresh; resource switch; role change; actual Stop effect |
| Chat | Default/custom agent; model restriction/unavailable model; select/paste/drop; size/count limits; attachment failure; draft retry; subscription limitation |
| Desktop | Supported OS/model combinations; CLI unavailable/busy; text relay failure; cancelled turn; reconnect; app switch; approved sync path if applicable |
| Onboarding | App creation partial failure; template provisioning; auth readiness; first successful preview; first publish; no duplicate app on retry |
| Accessibility/usability | Keyboard access; focus after errors; non-color-only states; clear labels; novice completion and recovery without developer terminology |

## Definition of done and handoff

The implementation assignment is complete when the approved journeys work on the pinned target versions; existing relevant GitLab issues are reconciled; the editor preserves each resource's capabilities and owner SMSS; saving/refresh/history cannot silently discard work in the verified scenarios; build/preview/release states are understandable; supported chat/model/Desktop paths recover correctly; and support guidance matches the release.

The delivery packet should contain the chosen Files/Code and subscription decisions, the task-to-issue crosswalk, meaningful tests and runtime evidence, unresolved/deferred items, and versioned rollout/recovery notes. Configuration may remain intentionally unchanged. Any newly requested local-source sync or richer subscription attachments should have explicit scope before being included in completion criteria.

**What this research completed:** the prompt, grounded task decomposition, sequence, clarification register, source evidence and complete Refdoc coverage inventory. **What remains for the delivery team:** product decisions, inaccessible backlog/current-upstream evidence, runtime verification and implementation of the approved tasks.

