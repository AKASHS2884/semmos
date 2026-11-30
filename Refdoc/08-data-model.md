# 08 — Data Model and Database Entity Diagrams

This document describes every database Bastion uses, how their schemas are created and upgraded, entity-relationship diagrams per database (split by domain so each stays readable), a column-level table dictionary with the classes that read and write each table, the other persistent stores (files, object storage, Redis), the data lifecycle, backups, and Bastion-specific schema changes.

Key facts:
- **10 system databases, 153 tables**, all H2 files by default; in containers most are pointed at PostgreSQL (`CUSTOM_*` env vars, one `semoss_*` database each). Each project adds its own `insights_database` (4 tables); each PGVector index adds 2 tables in its external Postgres.
- **No migration framework.** Schemas are declared in Java (`*OwlCreator` classes) and reconciled on every boot: missing tables are created and missing columns added, plus hand-written migrations for the security and scheduler databases. There is no schema version table, so upgrades are one-way.
- **Almost no database-enforced keys.** Relationships are implicit ID columns maintained by application code. The ER diagrams show these logical keys; section 2 lists the few real constraints.
- **Danger: on a single node, engines and projects whose `.smss` file is missing at boot have their security rows and permissions deleted.** Back up and restore the `db/` folder together with the security database.
- **Bastion's own schema footprint is small:** a `ROLE` column on users and groups, the `CAPABILITYOVERRIDE` table, a one-time backfill to `BUILDER`, and one project metakey. Everything else is upstream SEMOSS.

Sources: `bastion-engine/db/*.smss`, `bastion-engine/src/prerna/**/*OwlCreator.java` and their loaders (`AbstractSecurityUtils`, `MasterDatabaseUtility`, `SchedulerDatabaseUtility`, `ModelInferenceLogsUtils`, `AuditLogsDbUtils`, `UserTrackingUtils`, `NotificationDbUtils`, `CollaborationDbUtils`, `PromptUtils`), `bastion-server/src/prerna/web/conf/DBLoader.java`, compose files and `init.sql`, `_working/analysis-data-model.md`. Column lists were extracted mechanically from the `addTable` declarations and spot-checked against the loaders.

Notation and types: columns use the dialect-neutral names the code requests (`CLOB`, `BOOLEAN`, `TIMESTAMP`, `INT`, `BLOB`, `DOUBLE`). H2 keeps them; PostgreSQL maps them to `TEXT`, `BYTEA`, `FLOAT` (`AnsiSqlQueryUtil.java:816-956`, `PostgresQueryUtil.java:360-414`). Default user names and passwords in the smss files are not reproduced.

## 0. Database landscape

```mermaid
flowchart LR
  subgraph Always["Always loaded"]
    LM[(LocalMasterDatabase<br/>9 tables: catalog)]
    SEC[(security<br/>48 tables: users, groups, engines, projects, insights, permissions, limits, connectors)]
  end
  subgraph Default["Enabled by default"]
    SCH[(scheduler<br/>21: Quartz, jobs, automation runs)]
    MIL[(ModelInferenceLogsDatabase<br/>10: agents, rooms, messages, runs, guardrail hits)]
    AUD[(AuditLogs<br/>2: AUDIT_LOGS, SERVER_LOGS)]
    PR[(PromptDatabase<br/>3)]
    NOT[(Notification<br/>2)]
    TH[(themes<br/>2)]
  end
  subgraph Off["Off by default"]
    UT[(UserTrackingDatabase<br/>9: usage analytics, hash-chained audit)]
    COL[(Collaboration<br/>47: Brain graph, work items, routines)]
  end
  subgraph PerResource["Per resource"]
    PI[(project insights_database<br/>4 tables each)]
    PGV[(PGVector index<br/>2 tables each)]
  end
  SEC -. "ENGINEID / PROJECTID / USERID (implicit)" .-> MIL
  SEC -.-> SCH
  SEC -.-> COL
  SEC -.-> PI
  MIL -. "ROOM_ID" .-> COL
  LM -. "ENGINE catalog vs security ENGINE registry" .- SEC
```

How to read it: the two always-loaded databases must start or the server refuses to start; the optional ones are required only when their `*_ENABLED` flag is on. Dotted lines are cross-database references by ID that no database enforces — deleting an engine or project does not cascade into the other databases.

## 1. Database inventory

### 1.1 System databases (`bastion-engine/db/*.smss`)

All system databases are SEMOSS "engines", each described by an `.smss` properties file in `<SEMOSS home>/db/`. Their ids are constants in `bastion-engine/src/prerna/util/Constants.java` (lines 97, 567, 665, 668, 672, 849, 853, 1056, 1067, 1071). The fixed set is in `bastion-engine/src/prerna/util/SystemEngineRegistry.java:124-127` and `bastion-engine/src/prerna/util/SystemDefaultEngines.java:38-41`.

`SystemEngineRegistry` (upstream) only hands each system database to an allowlist of caller packages. For example, the security DB is limited to `prerna.auth`, `prerna.reactor.security`, `prerna.usertracking`, `prerna.util`, `prerna.web.conf` and a few others (`SystemEngineRegistry.java:63-92`). Code outside the allowlist goes through utility classes such as `SystemDatabaseSchemaUtils`.

| Engine id (smss) | Purpose | Engine class | Default physical store | Enabled by (RDF_Map default) | Loader / schema init |
| --- | --- | --- | --- | --- | --- |
| `LocalMasterDatabase` | Metadata catalog ("master database"): logical concepts, relations and each database engine's physical tables and columns; key-value store; X-ray configs | `H2EmbeddedServerEngine` | `db/LocalMasterDatabase/databaseNewMaster.mv.db` | always, loaded first | `MasterDatabaseUtility.initLocalMaster()` (`src/prerna/util/SMSSWebWatcher.java:150-157`) |
| `security` | Users, groups, the engines/projects/insights registry, permissions, access requests, API access keys, password policy, model usage limits, model catalog metadata, platform roles and capability overrides, third-party connector credentials (Jira, Salesforce, ServiceNow, GitHub App, Microsoft Graph) | `H2EmbeddedServerEngine` | `db/security/database.mv.db` | always, loaded second | `AbstractSecurityUtils.loadSecurityDatabase()` (`SMSSWebWatcher.java:160-168`) |
| `AuditLogs` | Structured audit events (`AUDIT_LOGS`) and server log lines (`SERVER_LOGS`), written by Log4j2 JDBC appenders | `H2EmbeddedServerEngine`, pooled 10-50 | `db/AuditLogs/database.mv.db` | `AUDIT_LOGS_DATABASE_ENABLED` (`true`, `RDF_Map.prop:205`) | `AuditLogsDbUtils.loadAuditLogsDatabase()` (`SMSSWebWatcher.java:171-182`) |
| `UserTrackingDatabase` | Usage analytics (sessions with geo-IP, engine views/uses, catalog votes, email, insight opens, queries) and a hash-chained admin/user audit trail | `H2EmbeddedServerEngine` | `db/UserTrackingDatabase/databaseNewUserTracking.mv.db` | `USER_TRACKING_ENABLED` (`false`, `RDF_Map.prop:208`), method `USER_TRACKING_METHOD GEOIP2` | `UserTrackingUtils.initUserTrackerDatabase()` (`SMSSWebWatcher.java:185-196`) |
| `themes` | Admin UI themes and saved UI blocks | `RDBMSNativeEngine` | `db/themes/database.mv.db` | always, if the smss is present | `AbstractThemeUtils.loadThemingDatabase()` (`SMSSWebWatcher.java:198-207`) |
| `scheduler` | Quartz job store (`QRTZ_*`), SEMOSS job recipes/audit trail/tags/executions, and the automation run store (`AUTOMATION_*`) | `H2EmbeddedServerEngine` | `db/scheduler/database.mv.db` | unless `SCHEDULER_FORCE_DISABLE` is true | `SchedulerDatabaseUtility.startServer()`, then `AutomationRunStore.initialize()` and `markStaleRunsInterrupted()` (`SMSSWebWatcher.java:210-225`) |
| `ModelInferenceLogsDatabase` | Agents, rooms (conversations, with the full transcript in `ROOM.MESSAGES`), messages with token and cost data, feedback, workspaces and their resources, agent runs and tool actions, guardrail hits and locks | `H2EmbeddedServerEngine` | `db/ModelInferenceLogsDatabase/database.mv.db` | `MODEL_INFERENCE_LOGS_ENABLED` (`true`, `RDF_Map.prop:203`) | `ModelInferenceLogsUtils.initModelInferenceLogsDatabase()` (`SMSSWebWatcher.java:228-240`) |
| `PromptDatabase` | Saved prompt library with metadata and tags | `RDBMSNativeEngine` | `db/PromptDatabase/database.mv.db` | `PROMPT_DB_ENABLED` (`true`, `RDF_Map.prop:204`) | `PromptUtils.loadPromptDatabase()` (`SMSSWebWatcher.java:243-253`) |
| `Notification` | In-app notification events and per-user read/dismiss state | `H2EmbeddedServerEngine`, pooled 10-50 | `db/Notification/database.mv.db` | `NOTIFICATION_DATABASE_ENABLED` (`true`, `RDF_Map.prop:206`) | `NotificationDbUtils.loadNotificationDatabase()` (`SMSSWebWatcher.java:256-266`) |
| `Collaboration` | "Brain/Work" collaboration: a per-owner Microsoft 365 mail/Teams knowledge graph (people, topics, threads, messages, memories), plus work items, tasks and inbox/agenda/expense/event/custom routines | `H2EmbeddedServerEngine`, pooled 10-50 | `db/Collaboration/database.mv.db` | `COLLABORATION_DATABASE_ENABLED` (`false`, `RDF_Map.prop:207`); model ids in `COLLAB_CLASSIFIER_ENGINE_ID` and `COLLAB_LLM_ENGINE_ID` | `CollaborationDbUtils.loadCollaborationDatabase()` (`SMSSWebWatcher.java:269-279`) |

If a flag key is missing from `RDF_Map.prop`, it defaults to `false` (`bastion-engine/src/prerna/util/Utility.java:2779-2846, 3300-3322`).

**Load order and failure behaviour.** `SMSSWebWatcher.init()` loads LocalMasterDatabase, then security. If either fails, it logs the error and returns, so no other system database loads (`SMSSWebWatcher.java:141-168`). Each optional database loads only when its flag is on and its smss file exists; a failure is logged and loading continues with the next one. `loadFirst()` then catalogs (lazy-loads) every other smss in `db/` and skips the system ones (`SMSSWebWatcher.java:296-336`).

After loading, `bastion-server/src/prerna/web/conf/DBLoader.java` checks that LocalMaster, security, the scheduler (unless force-disabled) and every enabled optional DB (user tracking, audit, inference logs, notification) actually loaded. Any missing one sets `startupSuccess = false` with a `STARTUP CHECK FAILED` log line (roughly lines 190-260). `DBLoader.java:328` also starts `ExpiredAccessRemoval.startSchedule()`.

**Physical file names** come from `CONNECTION_URL jdbc:h2:nio:@BaseFolder@/db/@ENGINE@/<file>` in each smss. `LocalMasterDatabase.smss` and `UserTrackingDatabase.smss` use `databaseNewMaster` and `databaseNewUserTracking`; the others use `database`. `@BaseFolder@` and `@ENGINE@` are substituted at load time. The repo ships no `.mv.db` for any system DB: the folders hold only `.hidden` placeholders and legacy question/properties files, so every system database starts empty on first boot.

**smss keys used by every system database** (values not reproduced): `ENGINE`, `ENGINE_TYPE`, `OWL`, `RDBMS_TYPE` (`H2_DB`), `DATABASE`, `SCHEMA` (`PUBLIC`), `DRIVER` (`org.h2.Driver`), `USERNAME`, `PASSWORD`, `CONNECTION_URL`, `USE_CONNECTION_POOLING`, `POOL_MIN_SIZE`, `POOL_MAX_SIZE`, `AUTO_COMMIT`, `DATABASE_ZONEID` (`UTC`). `AuditLogs`, `Collaboration` and `Notification` pool 10-50 connections with `AUTO_COMMIT false`, and their URLs add `query_timeout=180000;cache_size=32768`. The other databases do not pool.

**Engine classes.** `H2EmbeddedServerEngine` opens the H2 file and also starts an H2 TCP server on a port from `PortAllocator`, with `-tcpAllowOthers` (`bastion-engine/src/prerna/engine/impl/rdbms/H2EmbeddedServerEngine.java:82-85`). Any process that can reach that port can therefore attach to a running system DB, which matters for hardening. `RDBMSNativeEngine` (used by themes and PromptDatabase) is plain JDBC.

### 1.2 Other smss and database artifacts in `db/`

| Item | What it is |
| --- | --- |
| `bastion-engine/db/Default/` | Legacy RDF sample-engine resources (questions XML/properties, custom map) with no smss in `db/`, so it is not loaded. Left over from upstream SEMOSS. |
| `bastion-engine/db/SMSS/form_builder_engine.smss` and `db/form_builder_engine/` (`database.mv.db`, OWL, Solr dump) | Legacy H2 "form builder" sample engine. The smss sits in the `SMSS/` subfolder, which `SMSSWebWatcher` does not scan (it lists `*.smss` in `db/` only), so it does not load by default. |
| `bastion-engine/db/LocalMasterDatabase/*.XML/.properties`, `db/security/security_*.prop`, `db/security/whitelist` | Legacy question and custom-map files; `whitelist` is empty. |
| `bastion-engine/db/AuditLogs/app_root/version/assets/`, `db/Notification/app_root/...` | Empty asset-folder skeletons (`.hidden`). |

### 1.3 Pointing system databases at an external RDBMS (PostgreSQL / RDS)

**Mechanism 1: edit the smss.** Every system DB is an ordinary RDBMS engine. To move one, set these keys in `db/<id>.smss`: `RDBMS_TYPE` (for example `POSTGRES`), `DRIVER org.postgresql.Driver`, `CONNECTION_URL jdbc:postgresql://<host>:5432/<db>?currentSchema=public`, `DATABASE`, `SCHEMA`, `USERNAME`, `PASSWORD`. The schema code is dialect-aware (`allowsIfExistsTableSyntax()`, `getClobDataTypeName()` and similar), so the tables are created on first boot against an empty database. Quartz picks its JDBC delegate from the RDBMS type: `PostgreSQLDelegate`, `MSSQLDelegate`, `OracleDelegate`, or `StdJDBCDelegate` otherwise (`bastion-engine/src/prerna/reactor/scheduler/SchedulerDatabaseUtility.java:1907-1916`).

**Mechanism 2: container env vars.** The compose examples set `CUSTOM_<GROUP>_RDBMS_TYPE`, `_DRIVER`, `_DATABASE`, `_SCHEMA`, `_USERNAME`, `_PASSWORD` and `_CONNECTION_URL` for eight groups: `LM` (LocalMasterDatabase), `SECURITY`, `SCHEDULER`, `THEMES`, `USER_TRACKING`, `MODEL_INFERENCE_LOGS`, `PROMPT` and `AUDITLOGS` (`bastion-engine/docker-compose-examples/semoss-with-postgres.yml:42-105`; the same in the other `semoss-with-postgres*.yml` files and in `bastion-server/local-docker-testing/local-docker-compose*/`). `bastion-engine/docker-compose-examples/init.sql` creates one PostgreSQL database per group: `semoss_localmaster`, `semoss_modellogs`, `semoss_prompt`, `semoss_scheduler`, `semoss_security`, `semoss_themes`, `semoss_usertracking`, `semoss_audit`. There are no `CUSTOM_*` groups for `Notification` or `Collaboration`.

> Unverified: the code that turns `CUSTOM_*` variables into smss values is in none of the four repos (a repo-wide search for `CUSTOM_LM` or `CUSTOM_SECURITY` finds only the compose files). The image `CMD` runs `$TOMCAT_HOME/bin/start.sh` and the examples run `runCS.sh`. Both come from the external `/opt/semoss-artifacts/artifacts/scripts` bundle pulled during the image build (`bastion-engine/docker/Dockerfile.ubuntu22.04:71-74,199-200`). Reading those scripts would confirm the exact mapping and whether other keys, such as pooling, can be set the same way.

The Bastion dev server follows this pattern. PostgreSQL holds the system DBs through the image scripts, but Notification stays in H2 on the persistent `db` volume, because "the image's scripts can't configure a remote Notification database" (`bastion-support/docs/reference/DEPLOYING_BASTION_DEV.md:103,191`). `bastion-support/support-scripts/deploy-bastion-dev.sh:165-169` seeds `db/Notification.smss` into that volume.

**Secrets.** When `SECRET_STORE_ENABLED` is true, smss secret values can live in HashiCorp Vault, Azure Key Vault or AWS Secrets Manager (`SECRET_STORE_TYPE`), under the base path `SECRETS_DB_PATH` (default `semoss-db`). `SENSITIVE_KEYS` adds key names to be masked in the editors and logs (`bastion-engine/RDF_Map.prop`, "Secrets" block, about lines 262-300).

## 2. How schemas are created and migrated

**There is no migration framework.** Neither Liquibase nor Flyway is used, and there are no `.sql` DDL files for system databases. The only `.sql` file is the compose `init.sql`, which creates empty PostgreSQL databases. Schemas are code-declared and reconciled on every boot:

1. **Declaration.** Each database has an `AbstractOwlCreator` subclass whose `createColumnsAndTypes(queryUtil)` calls `addTable(...)` (`bastion-engine/src/prerna/engine/impl/owl/AbstractOwlCreator.java:100,313`). Relationships go in `writeRelations(owler)`. These relationships exist only in the engine's OWL file and are never database constraints.
2. **OWL refresh.** `needsRemake(engine)` checks whether the persisted OWL (the engine's logical metadata, `db/<id>/<id>_OWL.OWL`) lacks any declared table or column. If so, `remakeOwl(...)` rewrites it (`AbstractOwlCreator.java:356-398`). Called from, for example, `AbstractSecurityUtils.java:186-190`, `MasterDatabaseUtility.java:80`, `SchedulerDatabaseUtility.java:309`, `ModelInferenceLogsUtils.java:126`.
3. **Physical sync.** `AbstractOwlCreator.syncSchema(engine, conn, schemas[, notNullColumns])` runs `CREATE TABLE [IF NOT EXISTS]` for each declared table, then adds any declared column the live table lacks with `ALTER TABLE ... ADD`. Columns added this way are always nullable; `NOT NULL` is applied only at creation (`AbstractOwlCreator.java:118-205`). `syncIndexes(...)` creates the declared `OwlIndex` entries if they don't exist (`AbstractOwlCreator.java:214-247`). Callers: MasterDatabaseUtility:103, ModelInferenceLogsUtils:163, AuditLogsDbUtils:111, NotificationDbUtils:145, UserTrackingUtils:369, CollaborationDbUtils:544, AutomationRunStore:370 (with `NOT_NULL_COLUMNS`).
4. **Hand-written migrations.** The security DB, the scheduler, the prompt DB and the themes DB do not use `syncSchema`. They run explicit per-table create, add-column, drop-column, rename-column, index and data-migration code:
   - `AbstractSecurityUtils.initialize()` spans `bastion-engine/src/prerna/auth/utils/AbstractSecurityUtils.java:698` to about 3170. Examples: dropping obsolete indexes (726-786); dropping `ENGINE.TYPE` and `ENGINE.TOOL_APP` (825-831); renaming `ENGINEID` to `PROJECTID` in `ASSETENGINE`, `INSIGHT`, `USERINSIGHTPERMISSION` and `INSIGHTMETA` (1657, 1711, 1791, 1961); copying ENGINE rows into PROJECT (about 1380) and ENGINEPERMISSION rows into PROJECTPERMISSION (about 1497); moving the old per-user and per-grant usage-limit columns into `MODELUSAGELIMIT` (`moveModelUsageLimitColumns`, 1150 and 2088, delegating to `ModelUsageLimitColumnMigration`).
   - Seed data: `PERMISSION` gets 1=`OWNER`, 2=`EDIT`, 3=`READ_ONLY` (about 2548-2550). Platform `USERMETAKEYS` rows (default text and code generation models, playground defaults) are inserted only when missing (about 2895-2935).
   - `SchedulerDatabaseUtility.initialize()` runs `createQuartzTables`, then `repairQuartzIntegerColumns` (fixes `PRIORITY`/`INT_PROP_*` previously created as BOOLEAN), then `createSemossTables`, then adds the Quartz primary and foreign keys (`SchedulerDatabaseUtility.java:322-340, 272-286`).
5. **Schema versioning.** There is no version table. The "version" is whatever the running code declares, and upgrades are additive and idempotent. Removed columns are dropped only where code exists to drop them (`SecurityOwlCreator.REMOVED_COLUMNS = [ENGINE.TOOL_APP]`, `SecurityOwlCreator.java:49`). Removed tables are not dropped: `TOKEN` disappeared from the declarations in upstream commit `c09622b32`, but nothing removes it from existing databases.
6. **Inspecting the declared schema.** `SystemDatabaseSchemaUtils.getSystemDatabaseSchema(id)` returns the declared schema for any system DB (`bastion-engine/src/prerna/util/SystemDatabaseSchemaUtils.java:64-104`). It is exposed to admins by `AdminGetSystemDatabaseSchemaReactor`.

**Real constraints** (everything else has none):

| Database | Constraint | Evidence |
| --- | --- | --- |
| security | `MODELUSAGELIMIT.ID PRIMARY KEY` | `AbstractSecurityUtils.java:1003-1015` |
| security | `UNIQUE INDEX IX_MSGC_USER_UNIQUE` on `MS_GRAPH_CREDENTIAL(USER_ID)` | `AbstractSecurityUtils.java:3113-3118` |
| scheduler | Quartz PKs on all `QRTZ_*` tables except `QRTZ_BLOB_TRIGGERS`; FKs from `QRTZ_CRON/SIMPLE/SIMPROP_TRIGGERS` to `QRTZ_TRIGGERS` (`ON DELETE CASCADE`) and from `QRTZ_TRIGGERS` to `QRTZ_JOB_DETAILS` | `SchedulerDatabaseUtility.java:272-286, 1840-1860` |
| scheduler | PKs `AUTOMATION_RUNS(RUN_ID)`, `AUTOMATION_RUN_NODE_SOURCES(RUN_ID, NODE_ID)`, `AUTOMATION_NODE_OUTPUTS(RUN_ID, NODE_ID)`, `AUTOMATION_RUN_WAITS(WAIT_ID)`, `AUTOMATION_SAVED_RESULTS(RESULT_ID)`, `AUTOMATION_RESULT_CHUNKS(RESULT_ID, CHUNK_INDEX)` | `AutomationRunStore.java:389-430` |
| UserTrackingDatabase | `USER_AUDIT_CHAIN_STATE.CHAIN_ID PRIMARY KEY` | `usertracking/AuditChainStore.java:56-70` |

**Notable indexes:**
- security: ENGINE `GLOBAL`/`DISCOVERABLE`/`ENGINENAME`/`ENGINEID`/`ENGINEDISPLAYNAME`; PROJECT on the same columns; `*PERMISSION` on `PERMISSION`, the resource id and `USERID`; `*PREFERENCE` on `USERID` and the resource id; `INSIGHT` on `LASTMODIFIEDON`/`GLOBAL`/`PROJECTID`/`INSIGHTID`; `MODELUSAGELIMIT_SUBJECT_INDEX`; `MODELUSAGELIMITRULE_LIMITID_INDEX`; `PERMISSION_ID_NAME_INDEX`; `SMSS_USER_ID_INDEX`; `USERMETA_USERID_INDEX`; `IX_GHPL_REPO`/`IX_GHPL_INSTALL`; `IX_MSGS_USER` (`AbstractSecurityUtils.java:849-3160`).
- LocalMaster: 11 indexes (`MasterDatabaseUtility.java:106-117`).
- ModelInferenceLogs: 26 indexes, including the usage-limit counter indexes `MESSAGE_USER_AGENT_DATE_INDEX` and `MESSAGE_BILLED_AGENT_DATE_INDEX`, and the guardrail indexes (`ModelInferenceLogsUtils.java:183-219`).
- AuditLogs: 8 indexes (`AuditLogsDbUtils.java:116-123`).
- Notification: 6 indexes (`NotificationDbUtils.java:148-156`).
- UserTracking: 8 indexes on `USER_AUDIT_EVENTS` (`UserTrackingOwlCreator.java:179-186`).
- Collaboration: about 70 owner-scoped indexes (`CollaborationDbUtils.java:569-705`).
- Prompt: `PROMPTMETA_PROMPT_ID_INDEX` (`PromptUtils.java:162`).

**Schema bugs and dead code found:**
- `AbstractSecurityUtils.java:2010-2014`: when the dialect supports `IF NOT EXISTS`, `INSIGHTFRAMES_PROJECTID_INDEX` and `INSIGHTFRAMES_INSIGHTID_INDEX` are created on `INSIGHTMETA` instead of `INSIGHTFRAMES`. The `else` branch (2021-2027) uses the right table. H2 and PostgreSQL both take the buggy branch.
- `ModelInferenceLogsUtils.java:140-176`: `roomIdColumnWasAdded` and `modelIdColumnWasAdded` are never set to `true`, so the `ROOM_ID` and `MODEL_ID` backfills (`migrateRoomAndMessageIds`, `migrateAgentAndModelIds`) are unreachable.
- `SecurityOwlCreator.java:571` declares an OWL relation to `WORKSPACEENGINE`, but no such table is declared or created. It is a stale relation.
- `AbstractSecurityUtils.java:2419-2496`: the access-request tables are created with a trailing space in the name (`"ENGINEACCESSREQUEST "`). It is harmless in practice.

## 3. Domains

| Domain | Tables (database) |
| --- | --- |
| Users and authentication | `SMSS_USER`, `USERMETA`, `USERMETAKEYS`, `PASSWORD_RULES`, `PASSWORD_HISTORY`, `PASSWORD_RESET`, `SESSION_SHARE` (security); `USER_TRACKING` (UserTracking) |
| API keys and tokens | `SMSS_USER_ACCESS_KEYS` (security); `TOKEN` was removed upstream (still present in older databases) |
| Groups, roles and permissions | `PERMISSION`, `SMSS_GROUP`, `CUSTOMGROUPASSIGNMENT`, `GROUPMANAGERS`, `CAPABILITYOVERRIDE`, `ENGINEPERMISSION`, `PROJECTPERMISSION`, `USERINSIGHTPERMISSION`, `GROUPENGINEPERMISSION`, `GROUPPROJECTPERMISSION`, `GROUPINSIGHTPERMISSION`, `PROJECTENGINEPERMISSION`, `ENGINEACCESSREQUEST`, `PROJECTACCESSREQUEST`, `INSIGHTACCESSREQUEST` (security) |
| Engines (databases, models, vectors, storage, functions, guardrails, venvs) | `ENGINE`, `ENGINEMETA`, `ENGINEMETAKEYS`, `USERENGINEPREFERENCE`, `MODELMETADATA` (security) |
| Projects (apps, skills, workspaces, agents) | `PROJECT`, `PROJECTMETA`, `PROJECTMETAKEYS`, `USERPROJECTPREFERENCE`, `PROJECTDEPENDENCIES`, `ASSETENGINE` (security); `insights_database` per project |
| Insights | `INSIGHT`, `INSIGHTMETA`, `INSIGHTMETAKEYS`, `INSIGHTFRAMES`, `USERINSIGHTPREFERENCE` (security); `QUESTION_ID`, `INSIGHTMETA`, `PARAMETER_ID`, `UI` (per-project insights DB) |
| Model usage and limits | `MODELUSAGELIMIT`, `MODELUSAGELIMITRULE` (security); `MESSAGE` token and cost columns (ModelInferenceLogs); Redis `{semoss-model-usage}|*` counters |
| AI conversations and agents | `AGENT`, `ROOM`, `MESSAGE`, `FEEDBACK`, `WORKSPACE`, `WORKSPACE_RESOURCE`, `AGENT_RUN`, `AGENT_RUN_ACTION` (ModelInferenceLogs) |
| Guardrails | `GUARDRAIL_HIT`, `GUARDRAIL_LOCK` (ModelInferenceLogs); `AUDIT_LOGS.GUARDRAIL_ACTION` |
| Audit | `AUDIT_LOGS`, `SERVER_LOGS` (AuditLogs); `USER_AUDIT_EVENTS`, `USER_AUDIT_CHAIN_STATE` (UserTracking); `SMSS_AUDIT_TRAIL` (scheduler); `WORK_ITEM_HISTORY`, `BRAIN_CHANGE` (Collaboration) |
| Usage analytics | `ENGINE_VIEWS`, `ENGINE_USES`, `USER_CATALOG_VOTES`, `EMAIL_TRACKING`, `INSIGHT_OPENS`, `QUERY_TRACKING` (UserTracking) |
| Collaboration, inbox and routines | all 47 Collaboration tables |
| Notifications | `NOTIFICATION_EVENT`, `NOTIFICATION_USER_STATE` (Notification) |
| Scheduler and automation | `QRTZ_*`, `SMSS_JOB_RECIPES`, `SMSS_JOB_TAGS`, `SMSS_EXECUTION`, `SMSS_AUDIT_TRAIL`, `AUTOMATION_*` (scheduler) |
| Catalog and metadata | `CONCEPT`, `CONCEPTMETADATA`, `ENGINE`, `ENGINECONCEPT`, `ENGINERELATION`, `RELATION`, `METAMODELPOSITION`, `KVSTORE`, `XRAYCONFIGS` (LocalMaster) |
| Prompts and themes | `PROMPT`, `PROMPTMETA`, `PROMPTMETAKEYS` (Prompt); `ADMIN_THEME`, `BLOCKS_TABLE` (themes) |
| External connectors | `JIRA_CONNECTIONS`, `SALESFORCE_CONNECTIONS`, `SERVICENOW_CONNECTIONS`, `GITHUB_APP`, `GITHUB_PROJECT_LINK`, `MS_GRAPH_CREDENTIAL`, `MS_GRAPH_SUBSCRIPTION` (security) |
| Vector and document metadata | files under `vector/<name>__<id>/schema/<indexClass>/documents/`; for PGVector, an embeddings table and a metadata table per index in the external PostgreSQL |

## 4. ER diagrams

Notation: `PK` marks the logical key the code uses (only the keys listed in section 2 are enforced); `FK` marks an ID column that references another table, which is implicit unless section 2 says otherwise. Attribute types are simplified to `string`, `int`, `bigint`, `bool`, `ts` (timestamp), `clob` and `blob`. Users are identified by `(ID, TYPE)`, where `TYPE` is the login provider (for example NATIVE or MS). Groups are identified by `(ID, TYPE)`, where `TYPE` is the identity provider, or custom for admin-made groups.

### 4.1 security: engines, models and usage limits

```mermaid
erDiagram
    ENGINE {
        string ENGINEID PK
        string ENGINENAME
        string ENGINETYPE "DATABASE MODEL VECTOR STORAGE FUNCTION GUARDRAIL VENV"
        string ENGINESUBTYPE
        bool GLOBAL
        bool DISCOVERABLE
        string CREATEDBY
    }
    ENGINEMETA {
        string ENGINEID FK
        string METAKEY
        clob METAVALUE
        int METAORDER
    }
    ENGINEMETAKEYS {
        string METAKEY PK
        string SINGLEMULTI
        int DISPLAYORDER
    }
    MODELMETADATA {
        string ENGINEID FK
        string MODELID
        string MODELPROVIDER
        string CAPABILITY
        bigint CONTEXTWINDOW
        clob PRICING
    }
    ENGINEPERMISSION {
        string ENGINEID FK
        string USERID FK
        int PERMISSION FK
        ts ENDDATE
    }
    USERENGINEPREFERENCE {
        string ENGINEID FK
        string USERID FK
        bool FAVORITE
        bool VISIBILITY
    }
    ENGINEACCESSREQUEST {
        string ID PK
        string ENGINEID FK
        string REQUEST_USERID FK
        int PERMISSION
        string APPROVER_DECISION
    }
    MODELUSAGELIMIT {
        string ID PK "enforced"
        string ENGINEID FK "null means all models"
        string LIMITTYPE "USER TEAM PROJECT PUBLIC PLATFORM MODEL"
        string SUBJECTID "user, group or project id"
        bool UNLIMITED
    }
    MODELUSAGELIMITRULE {
        string LIMITID FK
        string METRIC
        bigint AMOUNT
        string LIMITWINDOW
    }
    SMSS_USER {
        string ID PK
        string TYPE PK
    }
    PERMISSION {
        int ID PK "1 OWNER 2 EDIT 3 READ_ONLY"
        string NAME
    }
    ENGINE ||--o{ ENGINEMETA : has
    ENGINEMETAKEYS ||--o{ ENGINEMETA : "defines key"
    ENGINE ||--o| MODELMETADATA : "catalog data"
    ENGINE ||--o{ ENGINEPERMISSION : grants
    SMSS_USER ||--o{ ENGINEPERMISSION : holds
    PERMISSION ||--o{ ENGINEPERMISSION : level
    ENGINE ||--o{ USERENGINEPREFERENCE : prefs
    SMSS_USER ||--o{ USERENGINEPREFERENCE : sets
    ENGINE ||--o{ ENGINEACCESSREQUEST : requested
    ENGINE ||--o{ MODELUSAGELIMIT : limited
    MODELUSAGELIMIT ||--|{ MODELUSAGELIMITRULE : rules
```

Explanation:
- `ENGINE` is the registry row for every non-project engine. `ENGINETYPE` separates databases, models, vectors and the other kinds.
- `ENGINEMETA` holds catalog metadata (description, tags and so on), and `ENGINEMETAKEYS` defines the allowed keys and how the UI shows them.
- `MODELMETADATA` holds model-catalog facts for model engines (provider, capability, context window, pricing).
- `ENGINEPERMISSION` is a user's direct grant. `PERMISSION` resolves the numeric level, and `ENDDATE` makes the grant expire.
- `USERENGINEPREFERENCE` stores a user's favorites and visibility per engine.
- `ENGINEACCESSREQUEST` is the request and approval workflow.
- `MODELUSAGELIMIT` is one limit per key (user, team, project, public, platform or model). Its `MODELUSAGELIMITRULE` rows (metric, amount, window) must all have room for a call to proceed. `SUBJECTID` points at a user, group or project depending on `LIMITTYPE` (polymorphic). The relations come from `SecurityOwlCreator.java:566-572`.

### 4.2 security: projects and insights

```mermaid
erDiagram
    PROJECT {
        string PROJECTID PK
        string PROJECTNAME
        string TYPE "APP SKILL WORKSPACE etc"
        bool GLOBAL
        bool DISCOVERABLE
        bool IS_TEMPLATE
        ts PORTALPUBLISHED
    }
    PROJECTMETA {
        string PROJECTID FK
        string METAKEY
        clob METAVALUE
    }
    PROJECTPERMISSION {
        string PROJECTID FK
        string USERID FK
        int PERMISSION FK
        ts ENDDATE
    }
    USERPROJECTPREFERENCE {
        string PROJECTID FK
        string USERID FK
        bool FAVORITE
    }
    PROJECTDEPENDENCIES {
        string PROJECTID FK
        string ENGINEID FK
        string ENGINETYPE
        string TYPE
    }
    PROJECTENGINEPERMISSION {
        string PROJECTID FK
        string ENGINEID FK
        int PERMISSION
        ts ENDDATE
    }
    ASSETENGINE {
        string PROJECTID FK "user asset project"
        string USERID FK
        string TYPE
    }
    PROJECTACCESSREQUEST {
        string ID PK
        string PROJECTID FK
        string REQUEST_USERID FK
    }
    INSIGHT {
        string PROJECTID PK
        string INSIGHTID PK
        string INSIGHTNAME
        bool GLOBAL
        clob RECIPE
        bool CACHEABLE
    }
    INSIGHTMETA {
        string PROJECTID FK
        string INSIGHTID FK
        string METAKEY
        clob METAVALUE
    }
    INSIGHTFRAMES {
        string PROJECTID FK
        string INSIGHTID FK
        string TABLENAME
        string COLUMNNAME
    }
    USERINSIGHTPERMISSION {
        string PROJECTID FK
        string INSIGHTID FK
        string USERID FK
        int PERMISSION FK
    }
    USERINSIGHTPREFERENCE {
        string PROJECTID FK
        string INSIGHTID FK
        string USERID FK
    }
    INSIGHTACCESSREQUEST {
        string ID PK
        string PROJECTID FK
        string INSIGHTID FK
    }
    ENGINE {
        string ENGINEID PK
    }
    PROJECT ||--o{ PROJECTMETA : has
    PROJECT ||--o{ PROJECTPERMISSION : grants
    PROJECT ||--o{ USERPROJECTPREFERENCE : prefs
    PROJECT ||--o{ PROJECTDEPENDENCIES : "depends on"
    ENGINE ||--o{ PROJECTDEPENDENCIES : "used by"
    PROJECT ||--o{ PROJECTENGINEPERMISSION : "app access"
    ENGINE ||--o{ PROJECTENGINEPERMISSION : "granted to app"
    PROJECT ||--o{ ASSETENGINE : "user asset"
    PROJECT ||--o{ PROJECTACCESSREQUEST : requested
    PROJECT ||--o{ INSIGHT : contains
    INSIGHT ||--o{ INSIGHTMETA : has
    INSIGHT ||--o{ INSIGHTFRAMES : frames
    INSIGHT ||--o{ USERINSIGHTPERMISSION : grants
    INSIGHT ||--o{ USERINSIGHTPREFERENCE : prefs
    INSIGHT ||--o{ INSIGHTACCESSREQUEST : requested
```

Explanation:
- `PROJECT` is the registry of apps, skills, workspaces and templates. `PORTALPUBLISHED` records when the app was published to the store.
- `PROJECTDEPENDENCIES` lists the engines an app uses.
- `PROJECTENGINEPERMISSION` grants an app (not a user) access to an engine. It came from upstream after v6, commit `432e50ceb`.
- `ASSETENGINE` maps a user to their private "user asset" project, stored under `user/`.
- An insight is identified by `(PROJECTID, INSIGHTID)`. `INSIGHT.RECIPE` holds the Pixel recipe, and `INSIGHTFRAMES` describes the frames the recipe creates.
- The relations come from `SecurityOwlCreator.java:574-607`.

### 4.3 security: users, groups, roles and credentials

```mermaid
erDiagram
    SMSS_USER {
        string ID PK
        string TYPE PK "login provider"
        string NAME
        string EMAIL
        string PASSWORD "PBKDF2 hash, native only"
        string SALT
        bool ADMIN
        bool PUBLISHER "retired by Bastion roles"
        bool EXPORTER
        bool LOCKED
        string ROLE "Bastion: MEMBER MAKER BUILDER"
        ts LASTLOGIN
    }
    USERMETA {
        string USERID FK
        string TYPE FK
        string METAKEY
        clob METAVALUE
    }
    SMSS_USER_ACCESS_KEYS {
        string ID PK
        string USERID FK
        string TYPE FK
        string ACCESSKEY
        string SECRETKEY "salted hash"
        ts LASTUSED
    }
    PASSWORD_HISTORY {
        string ID PK
        string USERID FK
        string TYPE FK
        ts DATE_ADDED
    }
    PASSWORD_RESET {
        string EMAIL
        string TYPE
        string TOKEN
        ts DATE_ADDED
    }
    SESSION_SHARE {
        string SHARE_VAL PK
        string SESSION_VAL
        string USERID FK
        bool USE_VALID
    }
    SMSS_GROUP {
        string ID PK
        string TYPE PK "idp or custom"
        clob DESCRIPTION
        string ROLE "Bastion"
    }
    CUSTOMGROUPASSIGNMENT {
        string GROUPID FK
        string USERID FK
        string TYPE FK
        ts ENDDATE
    }
    GROUPMANAGERS {
        string GROUPID FK
        string USERID FK
        string TYPE FK
    }
    GROUPENGINEPERMISSION {
        string ID FK "group id"
        string TYPE FK "group type"
        string ENGINEID FK
        int PERMISSION
    }
    GROUPPROJECTPERMISSION {
        string ID FK
        string TYPE FK
        string PROJECTID FK
        int PERMISSION
    }
    GROUPINSIGHTPERMISSION {
        string ID FK
        string TYPE FK
        string PROJECTID FK
        string INSIGHTID FK
        int PERMISSION
    }
    CAPABILITYOVERRIDE {
        string PRINCIPALTYPE "USER or GROUP"
        string PRINCIPALID FK
        string PRINCIPALIDTYPE FK
        string CAPABILITY
        string EFFECT "ALLOW or DENY"
    }
    SMSS_USER ||--o{ USERMETA : has
    SMSS_USER ||--o{ SMSS_USER_ACCESS_KEYS : "API keys"
    SMSS_USER ||--o{ PASSWORD_HISTORY : history
    SMSS_USER ||--o{ SESSION_SHARE : shares
    SMSS_USER ||--o{ CUSTOMGROUPASSIGNMENT : member
    SMSS_GROUP ||--o{ CUSTOMGROUPASSIGNMENT : members
    SMSS_GROUP ||--o{ GROUPMANAGERS : managers
    SMSS_USER ||--o{ GROUPMANAGERS : manages
    SMSS_GROUP ||--o{ GROUPENGINEPERMISSION : grants
    SMSS_GROUP ||--o{ GROUPPROJECTPERMISSION : grants
    SMSS_GROUP ||--o{ GROUPINSIGHTPERMISSION : grants
    SMSS_USER ||--o{ CAPABILITYOVERRIDE : overrides
    SMSS_GROUP ||--o{ CAPABILITYOVERRIDE : overrides
```

Explanation:
- `SMSS_USER` holds every login (native and SSO). Native passwords are PBKDF2-HMAC-SHA256 with 210,000 iterations (`AbstractSecurityUtils.java:164-170`).
- `SMSS_USER_ACCESS_KEYS` holds personal access keys. The secret is stored with a salt (`SecurityUserAccessKeyUtils.java:201,272`).
- `PASSWORD_RULES` (not drawn) is a single-row policy table. `PASSWORD_RESET` holds pending reset tokens. `SESSION_SHARE` holds one-time session or auth share links.
- Group grants use the composite group key `(ID, TYPE)` (`SecurityOwlCreator.java:612-626`). Custom group membership can expire through `ENDDATE`.
- Bastion adds `ROLE` on users and groups, plus `CAPABILITYOVERRIDE`, which allows or denies a single `PlatformCapability` (`USE_COWORK`, `CREATE_APP`, `CREATE_AGENT`, `CREATE_MODEL`, `CREATE_SKILL`, `CREATE_FUNCTION`, `CREATE_DATABASE`, `CREATE_VECTOR`, `CREATE_STORAGE`, `CREATE_GUARDRAIL`; `bastion-engine/src/prerna/auth/PlatformCapability.java:38-39`). Roles are `MEMBER`, `MAKER` and `BUILDER` (`bastion-engine/src/prerna/auth/PlatformRole.java:42-45`).
- How effective access combines (highest of direct and group grants, plus the GLOBAL and DISCOVERABLE flags) is in `bastion-support/docs/reference/SEMOSS_ACCESS_CONTROL.md`.

### 4.4 security: external connectors

```mermaid
erDiagram
    GITHUB_APP {
        bigint APP_ID PK
        string SLUG
        string OWNER_LOGIN
        clob CLIENT_SECRET
        clob WEBHOOK_SECRET
        clob PRIVATE_KEY
    }
    GITHUB_PROJECT_LINK {
        string PROJECT_ID FK
        bigint APP_ID FK
        bigint INSTALLATION_ID
        bigint REPO_ID
        string BRANCH
    }
    MS_GRAPH_CREDENTIAL {
        string USER_ID PK "unique index"
        string USER_EMAIL
        clob ACCESS_TOKEN
        clob REFRESH_TOKEN
    }
    MS_GRAPH_SUBSCRIPTION {
        string SUBSCRIPTION_ID PK
        string USER_ID FK
        string RESOURCE
        ts EXPIRATION
    }
    JIRA_CONNECTIONS {
        string ID PK
        string ALIAS
        string CLIENTID
        string CLIENTSECRET
    }
    SALESFORCE_CONNECTIONS {
        string ID PK
        string CLIENTID
        string CLIENTSECRET
    }
    SERVICENOW_CONNECTIONS {
        string ID PK
        string INSTANCEURL
        string CLIENTSECRET
    }
    PROJECT {
        string PROJECTID PK
    }
    SMSS_USER {
        string ID PK
    }
    GITHUB_APP ||--o{ GITHUB_PROJECT_LINK : installs
    PROJECT ||--o| GITHUB_PROJECT_LINK : "linked repo"
    SMSS_USER ||--o| MS_GRAPH_CREDENTIAL : "OAuth tokens"
    SMSS_USER ||--o{ MS_GRAPH_SUBSCRIPTION : webhooks
```

Explanation:
- `GITHUB_APP` stores a registered GitHub App, and `GITHUB_PROJECT_LINK` binds a project to a repo, branch and subfolder.
- `MS_GRAPH_CREDENTIAL` holds a user's Microsoft Graph tokens (used by Collaboration), and `MS_GRAPH_SUBSCRIPTION` holds Graph change-notification subscriptions.
- The Jira, Salesforce and ServiceNow tables store OAuth client registrations. Relations come from `SecurityOwlCreator.java:629-634`.
- > Unverified: I found no encryption call for `CLIENTSECRET`, `PRIVATE_KEY`, `ACCESS_TOKEN` or `REFRESH_TOKEN` in `SecurityExternalConnectorsUtils` or `AbstractSecurityUtils`. If these are stored in plaintext, the security DB is a high-value secret store. Confirm by reading the insert paths in `SecurityExternalConnectorsUtils` and `GitHubAppClient`.

### 4.5 LocalMasterDatabase (catalog)

```mermaid
erDiagram
    ENGINE {
        string ID PK "engine id"
        string ENGINENAME
        string TYPE
        ts MODIFIEDDATE
    }
    CONCEPT {
        string LOCALCONCEPTID PK
        string CONCEPTUALNAME
        string LOGICALNAME
        string GLOBALID
    }
    ENGINECONCEPT {
        string ENGINE FK
        string LOCALCONCEPTID FK
        string PHYSICALNAMEID PK
        string PHYSICALNAME "table or column"
        string PARENTPHYSICALNAMEID
        bool PK_COLUMN "column named PK in the table"
        string PROPERTY_TYPE
    }
    CONCEPTMETADATA {
        string PHYSICALNAMEID FK
        string METAKEY
        clob METAVALUE
    }
    ENGINERELATION {
        string RELATIONID FK
        string ENGINE FK
        string SOURCECONCEPTID FK
        string TARGETCONCEPTID FK
        string RELATIONNAME
    }
    RELATION {
        string ID PK
        string SOURCEID FK
        string TARGETID FK
    }
    METAMODELPOSITION {
        string ENGINEID FK
        string TABLENAME
        float XPOS
        float YPOS
    }
    KVSTORE {
        string K PK
        string V
    }
    XRAYCONFIGS {
        string FILENAME PK
        clob CONFIG
    }
    ENGINE ||--o{ ENGINECONCEPT : "physical schema"
    ENGINE ||--o{ ENGINERELATION : joins
    CONCEPT ||--o{ ENGINECONCEPT : "logical concept"
    ENGINECONCEPT ||--o{ CONCEPTMETADATA : metadata
    ENGINECONCEPT ||--o{ ENGINERELATION : "source/target"
    RELATION ||--o{ ENGINERELATION : instance
    CONCEPT ||--o{ RELATION : "source/target"
    ENGINE ||--o{ METAMODELPOSITION : layout
```

Explanation:
- When a database engine is added, its OWL (tables, columns, joins) is copied into the LocalMaster. `ENGINECONCEPT` is one row per physical table or column, linked to a cross-engine logical `CONCEPT`. `ENGINERELATION` holds engine-level joins, which are instances of global `RELATION`s.
- `CONCEPTMETADATA` stores descriptions and logical names per physical item. `METAMODELPOSITION` stores the metamodel diagram layout.
- `KVSTORE` is used by `LocalMasterConceptIdHash`. `XRAYCONFIGS` is created separately because it is not in the OWL (`MasterDatabaseUtility.java:118-140`).
- This `ENGINE` table is not the security `ENGINE` table. Relations come from `LocalMasterOwlCreator.java:121-135`.

### 4.6 scheduler: Quartz job store

```mermaid
erDiagram
    QRTZ_JOB_DETAILS {
        string SCHED_NAME PK
        string JOB_NAME PK
        string JOB_GROUP PK
        string JOB_CLASS_NAME
        bool IS_DURABLE
        blob JOB_DATA
    }
    QRTZ_TRIGGERS {
        string SCHED_NAME PK
        string TRIGGER_NAME PK
        string TRIGGER_GROUP PK
        string JOB_NAME FK
        string JOB_GROUP FK
        bigint NEXT_FIRE_TIME
        string TRIGGER_STATE
        string TRIGGER_TYPE
    }
    QRTZ_CRON_TRIGGERS {
        string SCHED_NAME PK
        string TRIGGER_NAME PK
        string TRIGGER_GROUP PK
        string CRON_EXPRESSION
        string TIME_ZONE_ID
    }
    QRTZ_SIMPLE_TRIGGERS {
        string SCHED_NAME PK
        string TRIGGER_NAME PK
        string TRIGGER_GROUP PK
        bigint REPEAT_INTERVAL
    }
    QRTZ_SIMPROP_TRIGGERS {
        string SCHED_NAME PK
        string TRIGGER_NAME PK
        string TRIGGER_GROUP PK
    }
    QRTZ_BLOB_TRIGGERS {
        string SCHED_NAME
        string TRIGGER_NAME
        string TRIGGER_GROUP
        blob BLOB_DATA
    }
    QRTZ_FIRED_TRIGGERS {
        string SCHED_NAME PK
        string ENTRY_ID PK
        string INSTANCE_NAME
        string STATE
    }
    QRTZ_SCHEDULER_STATE {
        string SCHED_NAME PK
        string INSTANCE_NAME PK
        bigint LAST_CHECKIN_TIME
    }
    QRTZ_LOCKS {
        string SCHED_NAME PK
        string LOCK_NAME PK
    }
    QRTZ_CALENDARS {
        string SCHED_NAME PK
        string CALENDAR_NAME PK
    }
    QRTZ_PAUSED_TRIGGER_GRPS {
        string SCHED_NAME PK
        string TRIGGER_GROUP PK
    }
    QRTZ_JOB_DETAILS ||--o{ QRTZ_TRIGGERS : "FK enforced"
    QRTZ_TRIGGERS ||--o| QRTZ_CRON_TRIGGERS : "FK cascade"
    QRTZ_TRIGGERS ||--o| QRTZ_SIMPLE_TRIGGERS : "FK cascade"
    QRTZ_TRIGGERS ||--o| QRTZ_SIMPROP_TRIGGERS : "FK cascade"
    QRTZ_TRIGGERS ||--o| QRTZ_BLOB_TRIGGERS : "implicit"
```

Explanation:
- This is the standard Quartz 2 JDBC job store (`quartz.properties`: `JobStoreTX`, `tablePrefix=QRTZ_`, HikariCP, 10 threads). Quartz itself reads and writes these tables.
- `SchedulerFactorySingleton.setUpQuartzProperties` sets the JDBC URL, user and delegate from the scheduler smss. It turns on `isClustered=true` and `instanceId=AUTO` only when `SEMOSS_SCHEDULER_IS_CLUSTER` is true (`bastion-engine/src/prerna/reactor/scheduler/SchedulerFactorySingleton.java:104-118`; `bastion-engine/src/prerna/cluster/util/ClusterUtil.java:105-110`).
- Primary and foreign keys are added by `SchedulerDatabaseUtility.java:272-286`. Column type constants such as `VARCHAR (120)` come from `SchedulerConstants`.

### 4.7 scheduler: SEMOSS jobs and automation runs

```mermaid
erDiagram
    SMSS_JOB_RECIPES {
        string JOB_ID PK "= QRTZ_TRIGGERS.JOB_NAME"
        string JOB_GROUP PK
        string USER_ID
        string CRON_EXPRESSION
        blob PIXEL_RECIPE
        blob PIXEL_RECIPE_PARAMETERS
        bool TRIGGER_ON_LOAD
    }
    SMSS_JOB_TAGS {
        string JOB_ID FK
        string JOB_TAG
    }
    SMSS_EXECUTION {
        string EXEC_ID PK
        string JOB_ID FK
        string JOB_GROUP FK
    }
    SMSS_AUDIT_TRAIL {
        string JOB_ID FK
        string JOB_GROUP FK
        ts EXECUTION_START
        ts EXECUTION_END
        bool SUCCESS
        bool IS_LATEST
        clob SCHEDULER_OUTPUT
    }
    AUTOMATION_RUNS {
        string RUN_ID PK "enforced"
        string PROJECT_ID "security PROJECT"
        string AUTOMATION_ID
        string STATUS
        string TRIGGER_TYPE
        ts STARTED_AT
        ts LAST_HEARTBEAT
    }
    AUTOMATION_RUN_NODE_SOURCES {
        string RUN_ID PK
        string NODE_ID PK
        string SOURCE_HASH
        clob SOURCE_CODE
    }
    AUTOMATION_NODE_OUTPUTS {
        string RUN_ID PK
        string NODE_ID PK
        string STATUS
        string ROOM_ID "inference logs ROOM"
        string AGENT_RUN_ID "inference logs AGENT_RUN"
        string MODEL_MESSAGE_ID
        clob OUTPUT_VALUE
    }
    AUTOMATION_RUN_WAITS {
        string WAIT_ID PK
        string RUN_ID FK
        string NODE_ID
        string WAIT_TYPE
        string STATUS
        ts EXPIRES_AT
    }
    AUTOMATION_SAVED_RESULTS {
        string RESULT_ID PK
        string RUN_ID FK
        string NODE_ID
        string PROJECT_ID
        ts RETAIN_UNTIL
    }
    AUTOMATION_RESULT_CHUNKS {
        string RESULT_ID PK
        int CHUNK_INDEX PK
        clob CHUNK_VALUE
    }
    SMSS_JOB_RECIPES ||--o{ SMSS_JOB_TAGS : tags
    SMSS_JOB_RECIPES ||--o{ SMSS_EXECUTION : executions
    SMSS_JOB_RECIPES ||--o{ SMSS_AUDIT_TRAIL : history
    AUTOMATION_RUNS ||--o{ AUTOMATION_RUN_NODE_SOURCES : "node code"
    AUTOMATION_RUNS ||--o{ AUTOMATION_NODE_OUTPUTS : outputs
    AUTOMATION_RUNS ||--o{ AUTOMATION_RUN_WAITS : waits
    AUTOMATION_RUNS ||--o{ AUTOMATION_SAVED_RESULTS : results
    AUTOMATION_SAVED_RESULTS ||--|{ AUTOMATION_RESULT_CHUNKS : chunks
```

Explanation:
- `SMSS_JOB_RECIPES` is the SEMOSS view of a scheduled Pixel job. Its `JOB_ID` is joined to `QRTZ_TRIGGERS.JOB_NAME` (`SchedulerDatabaseUtility.java:205-208`). `SMSS_AUDIT_TRAIL` holds per-execution history, and `IS_LATEST` flags the newest row.
- The `AUTOMATION_*` tables are the run store for project automations (node graphs). They hold definition and input snapshots, per-node source code and outputs, human or agent waits, and chunked saved results.
- At boot, `AutomationRunStore.markStaleRunsInterrupted()` marks runs left in progress as interrupted (`SMSSWebWatcher.java:218-219`). Relations come from `SchedulerOwlCreator.java:417-433`.

### 4.8 ModelInferenceLogsDatabase (AI conversations, agents and guardrails)

```mermaid
erDiagram
    AGENT {
        string AGENT_ID PK
        string AGENT_NAME
        string AGENT_TYPE
    }
    WORKSPACE {
        string WORKSPACE_ID PK
        string OWNER
        clob SYSTEM_PROMPT
        clob CONFIG_JSON
        bool IS_ACTIVE
    }
    WORKSPACE_RESOURCE {
        string WORKSPACE_RESOURCE_ID PK
        string WORKSPACE_ID FK
        string RESOURCE_ID "engine/project/prompt id"
        string RESOURCE_TYPE
    }
    ROOM {
        string ROOM_ID PK
        string INSIGHT_ID "legacy key"
        string USER_ID
        string PROJECT_ID
        string AGENT_ID FK
        string MODEL_ID "security ENGINE"
        string WORKSPACE_ID FK
        string PARENT_ROOM_ID FK
        clob MESSAGES "durable transcript"
        bool IS_ACTIVE "soft delete"
    }
    MESSAGE {
        string MESSAGE_ID PK
        string MESSAGE_TYPE PK "INPUT or RESPONSE"
        string ROOM_ID FK
        string AGENT_ID FK
        string MODEL_ID
        string USER_ID
        int INPUT_TOKENS
        int OUTPUT_TOKENS
        bigint COST_MICROS
        string BILLED_SOURCE_TYPE
        string BILLED_SUBJECT_ID
        blob MESSAGE_DATA
    }
    FEEDBACK {
        string MESSAGE_ID FK
        string MESSAGE_TYPE FK
        clob FEEDBACK_TEXT
        bool RATING
    }
    AGENT_RUN {
        string RUN_ID PK
        string PARENT_RUN_ID FK
        string ROOM_ID FK
        string WORKSPACE_ID FK
        string STATUS
        string INPUT_MESSAGE_ID FK
        string FINAL_OUTPUT_MESSAGE_ID FK
    }
    AGENT_RUN_ACTION {
        string ACTION_ID PK
        string RUN_ID FK
        string ROOM_ID FK
        string TOOL_NAME
        string STATUS "approval state"
        clob RESULT
    }
    GUARDRAIL_HIT {
        string HIT_ID PK
        string ENGINE_ID "guarded engine"
        string GUARDRAIL_ENGINE_ID
        string ROOM_ID FK
        string USER_ID
        string ACTION
        ts DATE_CREATED
    }
    GUARDRAIL_LOCK {
        string LOCK_ID PK
        string ENGINE_ID
        string LIMIT_ID
        string USER_ID
        ts LOCKED_UNTIL
    }
    AGENT ||--o{ ROOM : drives
    WORKSPACE ||--o{ WORKSPACE_RESOURCE : contains
    WORKSPACE ||--o{ ROOM : scopes
    ROOM ||--o{ ROOM : "parent of"
    ROOM ||--o{ MESSAGE : logs
    MESSAGE ||--o| FEEDBACK : rated
    ROOM ||--o{ AGENT_RUN : runs
    AGENT_RUN ||--o{ AGENT_RUN : "sub-run"
    AGENT_RUN ||--o{ AGENT_RUN_ACTION : "tool calls"
    ROOM ||--o{ GUARDRAIL_HIT : hits
```

Explanation:
- `ROOM` is a conversation. Its `MESSAGES` CLOB is the durable transcript, while Redis holds only a disposable hot copy (`bastion-engine/docs/cloud_and_cluster/cluster_synchronization.md`).
- `MESSAGE` is one row per model input or response, with token counts, `COST_MICROS` and billing attribution. The model usage guard seeds its counters from these rows (`ModelUsageGuard.java:734`; indexes at `ModelInferenceLogsUtils.java:189-191`).
- `AGENT_RUN` and `AGENT_RUN_ACTION` persist agent executions and tool calls, including approval decisions (`reactor/agent/run/AgentRunStore`, `AgentRunActionStore`).
- `GUARDRAIL_HIT` counts guardrail triggers. `GUARDRAIL_LOCK` locks a user out of an engine until `LOCKED_UNTIL`; it is checked on every call to an engine that has limits (index comments at `ModelInferenceLogsUtils.java:212-218`).
- The creator declares no relations. All links here are implicit ID columns, and several point into the security DB (`MODEL_ID`, `PROJECT_ID`, `ENGINE_ID`, `USER_ID`).

### 4.9 AuditLogs

```mermaid
erDiagram
    AUDIT_LOGS {
        string LOG_ID PK
        string REQUEST_ID
        string SESSION_ID
        string USER_ID
        string PROJECT_ID
        string INSIGHT_ID
        string ROOM_ID
        string ENGINE_ID
        string ENGINE_TYPE
        string METHOD_NAME
        string GUARDRAIL_ACTION
        string BILLED_SUBJECT_ID
        clob REQUEST
        clob RESPONSE
        int NUMBER_OF_TOKENS_IN_PROMPT
        int NUMBER_OF_TOKENS_IN_RESPONSE
        ts LOG_TIMESTAMP
    }
    SERVER_LOGS {
        string LOG_ID PK
        string REQUEST_ID
        string SESSION_ID
        string USER_ID
        string LEVEL
        string LOGGER_NAME
        ts LOG_TIMESTAMP
        clob MESSAGE
    }
    AUDIT_LOGS }o--o{ SERVER_LOGS : "same REQUEST_ID (implicit)"
```

Explanation:
- `AUDIT_LOGS` holds one row per engine call (model, database, vector and so on), with the request and response, tokens and guardrail outcome. It is written by the `EngineLogger` async logger through `AuditLogsJDBCAppender` (`bastion-engine/log4j2.xml:37-46`).
- `SERVER_LOGS` holds every log line from the `prerna` logger at INFO and above, plus root WARN and above, written by `ServerLogsJDBCAppender` into the AuditLogs DB (`log4j2.xml:32-58`; `bastion-engine/src/prerna/logging/ServerLogsJDBCAppender.java`, `targetDatabase()`).
- The two tables correlate through `REQUEST_ID` and `SESSION_ID`. Reports come from `AuditLogsDbUtils` and `AuditLogsReportReactor`, and Bastion's Enterprise Usage app reads them.

### 4.10 UserTrackingDatabase

```mermaid
erDiagram
    USER_TRACKING {
        string SESSIONID PK
        string USERID
        string TYPE
        ts CREATED_ON
        ts ENDED_ON
        string IP_ADDR
        string IP_COUNTRY
    }
    ENGINE_VIEWS {
        string ENGINEID
        date DATE
        int VIEWS
    }
    ENGINE_USES {
        string ENGINEID
        string PROJECTID
        string INSIGHTID
        date DATE
    }
    USER_CATALOG_VOTES {
        string USERID
        string TYPE
        string ENGINEID
        int VOTE
    }
    INSIGHT_OPENS {
        string INSIGHTID
        string USERID
        ts OPENED_ON
    }
    QUERY_TRACKING {
        string ID PK
        string USERID
        string DATABASEID
        clob QUERY_EXECUTED
        bigint TOTAL_EXECUTION_TIME
    }
    EMAIL_TRACKING {
        string ID PK
        ts SENT_TIME
        bool SUCCESSFUL
        string E_SUBJECT
    }
    USER_AUDIT_EVENTS {
        string EVENT_ID PK
        bigint AUDIT_SEQUENCE
        string EVENT_TYPE
        string ACTOR_USER_ID
        string SUBJECT_USER_ID
        string TARGET_ID
        clob OLD_VALUE
        clob NEW_VALUE
        string HASH_PREVIOUS
        string HASH_CURRENT
    }
    USER_AUDIT_CHAIN_STATE {
        string CHAIN_ID PK "GLOBAL"
        bigint LAST_SEQUENCE
        string LAST_HASH
    }
    USER_AUDIT_CHAIN_STATE ||--o{ USER_AUDIT_EVENTS : "chain head"
```

Explanation:
- The analytics tables are keyed by security IDs (`ENGINEID`, `USERID`, `INSIGHTID`) without constraints. They are written by `UserTrackingUtils`, `EngineViewsUtils`, `EngineUsageUtils` and `UserCatalogVoteUtils`.
- `USER_AUDIT_EVENTS` is a tamper-evident trail: each row stores a SHA-256 hash chained to the previous one, and session ids are hashed (`UserAuditTrailUtils.java:278-300, 896-1024`). `USER_AUDIT_CHAIN_STATE` stores the chain head (`AuditChainStore.java:50-80`).
- The trail is written only when `USER_TRACKING_ENABLED` is true (`UserAuditTrailUtils.java:265`). The default in `RDF_Map.prop` is `false`; the compose examples set it to `true`.

### 4.11 Notification, PromptDatabase and themes

```mermaid
erDiagram
    NOTIFICATION_EVENT {
        string NOTIFICATION_ID PK
        string TYPE
        string SCOPE_TYPE
        string SCOPE_ID
        string AUDIENCE_TYPE "USER GROUP ALL"
        string AUDIENCE_ID
        string TARGET_TYPE
        string TARGET_ID
        string DISPLAY_SURFACE "e.g. BELL"
        ts CREATED_AT
    }
    NOTIFICATION_USER_STATE {
        string NOTIFICATION_ID FK
        string USER_ID
        string USER_TYPE
        bool IS_READ
        bool IS_DISMISSED
    }
    PROMPT {
        string ID PK
        int VERSION
        string TITLE
        clob CONTEXT
        string CREATED_BY
        bool IS_LATEST
        bool GLOBAL
    }
    PROMPTMETA {
        string PROMPT_ID FK
        string METAKEY FK
        clob METAVALUE
    }
    PROMPTMETAKEYS {
        string METAKEY PK
        string SINGLEMULTI
    }
    ADMIN_THEME {
        string ID PK
        string THEME_NAME
        clob THEME_MAP
        bool IS_ACTIVE
    }
    BLOCKS_TABLE {
        string ID PK
        string NAME
        string SECTION
        clob BLOCK_JSON
        bool IS_LATEST
    }
    NOTIFICATION_EVENT ||--o{ NOTIFICATION_USER_STATE : "per user"
    PROMPT ||--o{ PROMPTMETA : tags
    PROMPTMETAKEYS ||--o{ PROMPTMETA : "defines key"
```

Explanation:
- A notification event is addressed to an audience (a user, a group, or everyone) about a target (for example an engine or project). Each user's read and dismiss state is a separate row.
- Prompts are versioned, with `IS_LATEST` marking the current version.
- `ADMIN_THEME` holds UI themes, at most one of them active, and `BLOCKS_TABLE` holds reusable UI blocks.
- These tables are written by `NotificationDbUtils`/`NotificationService`, `PromptUtils`, and `AdminThemeUtils`/`PlaygroundThemeUtils`.

### 4.12 Collaboration: owners, sources, jobs and routines

Every Collaboration table starts with `OWNER_ID` and `OWNER_TYPE`, a security user `(ID, TYPE)` (`CollaborationOwlCreator.java:56-57`). All data is scoped by owner, and the indexes lead with these two columns.

```mermaid
erDiagram
    COLLAB_OWNER {
        string OWNER_ID PK
        string OWNER_TYPE PK
        string MS_USER_ID
        string MS_UPN
        string STATUS
        clob ORG_DOMAINS_JSON
    }
    SOURCE_CONNECTION {
        string OWNER_ID FK
        string OWNER_TYPE FK
        string SOURCE PK "mail teams calendar"
        bool ENABLED
        bool REAUTH_NEEDED
    }
    COLLAB_JOB {
        string OWNER_ID FK
        string JOB_ID PK
        string KIND "import or classify"
        string STATUS
        int PROGRESS
    }
    BRAIN_SETTINGS {
        string OWNER_ID FK
        int SYNC_EVERY_MINUTES
        bool MEMORY_USE
        clob ASSISTANT_SKILLS_JSON
    }
    BRAIN_PROFILE {
        string OWNER_ID FK
        string DISPLAY_NAME
        string TIMEZONE
        clob STYLE_SUMMARY
    }
    WORK_INBOX_ROUTINE {
        string OWNER_ID FK
        string ROUTINE_ID
        clob SETTINGS_JSON
        string RUN_STATUS
        string ROOM_ID "inference logs ROOM"
        string RUN_ID "AUTOMATION_RUNS"
    }
    WORK_CUSTOM_ROUTINE {
        string OWNER_ID FK
        string ROUTINE_ID PK
        clob SETTINGS_JSON
        string ROOM_ID
        string RUN_ID
    }
    COLLAB_OWNER ||--o{ SOURCE_CONNECTION : sources
    COLLAB_OWNER ||--o{ COLLAB_JOB : jobs
    COLLAB_OWNER ||--o| BRAIN_SETTINGS : settings
    COLLAB_OWNER ||--o| BRAIN_PROFILE : profile
    COLLAB_OWNER ||--o| WORK_INBOX_ROUTINE : routine
    COLLAB_OWNER ||--o{ WORK_CUSTOM_ROUTINE : routines
```

Explanation:
- `COLLAB_OWNER` links a SEMOSS user to their Microsoft 365 identity. Their Graph tokens live in security `MS_GRAPH_CREDENTIAL`.
- `SOURCE_CONNECTION` records per-source sync health. `COLLAB_JOB` holds background import and classification jobs, so the UI can poll them and restarts are visible.
- There is one routine table per kind: `WORK_INBOX_ROUTINE`, `WORK_AGENDA_ROUTINE`, `WORK_EXPENSE_ROUTINE` and `WORK_EVENT_PLANNING_ROUTINE` hold one row per owner, while `WORK_CUSTOM_ROUTINE` holds many, told apart by `ROUTINE_ID` (`CollaborationOwlCreator.java:99-120`). Routine runs execute as automations (scheduler `AUTOMATION_RUNS`) and post into a room.

### 4.13 Collaboration: Brain knowledge graph

```mermaid
erDiagram
    BRAIN_ACCOUNT {
        string ACCOUNT_ID PK
        string NAME
        string KIND
        clob DOMAINS_JSON
    }
    BRAIN_PERSON {
        string PERSON_ID PK
        string EMAIL_NORM
        string ACCOUNT_ID FK
        string RELATIONSHIP
        bool IS_VIP
        int STRENGTH
    }
    BRAIN_PERSON_ADDRESS {
        string PERSON_ID FK
        string KIND
        string VALUE_NORM
    }
    BRAIN_TOPIC {
        string TOPIC_ID PK
        string NAME
        string ACCOUNT_ID FK
        string STATUS
        string MERGE_CANDIDATE_ID FK
    }
    BRAIN_TOPIC_PERSON {
        string TOPIC_ID FK
        string PERSON_ID FK
        string STATE
    }
    BRAIN_TOPIC_NOTE {
        string NOTE_ID PK
        string TOPIC_ID FK
        clob TEXT
    }
    BRAIN_TOPIC_ROOM {
        string TOPIC_ID FK
        string ROOM_ID "inference logs ROOM"
    }
    BRAIN_TOPIC_FILE {
        string TOPIC_ID FK
        string DRIVE_ID
        string ITEM_ID
    }
    BRAIN_TOPIC_FOLDER {
        string TOPIC_ID FK
        string FOLDER_ID FK
    }
    BRAIN_MAIL_FOLDER {
        string FOLDER_ID PK
        string PARENT_ID FK
        string NAME
    }
    BRAIN_THREAD {
        string THREAD_ID PK
        string THREAD_KEY
        string SOURCE
        string SUBJECT
        string ROOM_ID
        clob SUMMARY
    }
    BRAIN_THREAD_ALIAS {
        string THREAD_KEY PK
        string THREAD_ID FK
    }
    BRAIN_THREAD_TOPIC {
        string THREAD_ID FK
        string TOPIC_ID FK
        int CONFIDENCE
        bool IS_PRIMARY
    }
    BRAIN_THREAD_PARTICIPANT {
        string THREAD_ID FK
        string PERSON_ID FK
        bool INCLUDED
    }
    BRAIN_MESSAGE {
        string MESSAGE_KEY PK
        string THREAD_ID FK
        string GRAPH_ID
        string SENDER_PERSON_ID FK
        string DECISION
        string RULE_ID FK
    }
    BRAIN_RULE {
        string RULE_ID PK
        string KIND
        string TOPIC_ID FK
        string PERSON_ID FK
    }
    BRAIN_MEMORY {
        string MEMORY_ID PK
        string KIND
        clob TEXT
        string REPLACES_ID FK
        string SOURCE_THREAD_ID FK
    }
    BRAIN_MEMORY_LINK {
        string MEMORY_ID FK
        string REF_TYPE
        string REF_ID
    }
    BRAIN_ACCOUNT ||--o{ BRAIN_PERSON : employs
    BRAIN_ACCOUNT ||--o{ BRAIN_TOPIC : about
    BRAIN_PERSON ||--o{ BRAIN_PERSON_ADDRESS : addresses
    BRAIN_TOPIC ||--o{ BRAIN_TOPIC_PERSON : people
    BRAIN_PERSON ||--o{ BRAIN_TOPIC_PERSON : topics
    BRAIN_TOPIC ||--o{ BRAIN_TOPIC_NOTE : notes
    BRAIN_TOPIC ||--o{ BRAIN_TOPIC_ROOM : rooms
    BRAIN_TOPIC ||--o{ BRAIN_TOPIC_FILE : files
    BRAIN_TOPIC ||--o{ BRAIN_TOPIC_FOLDER : folders
    BRAIN_MAIL_FOLDER ||--o{ BRAIN_TOPIC_FOLDER : mapped
    BRAIN_THREAD ||--o{ BRAIN_THREAD_ALIAS : aliases
    BRAIN_THREAD ||--o{ BRAIN_THREAD_TOPIC : filed
    BRAIN_TOPIC ||--o{ BRAIN_THREAD_TOPIC : threads
    BRAIN_THREAD ||--o{ BRAIN_THREAD_PARTICIPANT : participants
    BRAIN_PERSON ||--o{ BRAIN_THREAD_PARTICIPANT : in
    BRAIN_THREAD ||--o{ BRAIN_MESSAGE : messages
    BRAIN_PERSON ||--o{ BRAIN_MESSAGE : sent
    BRAIN_RULE ||--o{ BRAIN_MESSAGE : decided
    BRAIN_MEMORY ||--o{ BRAIN_MEMORY_LINK : links
```

Explanation:
- Brain builds a per-owner graph from Microsoft 365: accounts (organisations), people, topics, threads and messages. It stores message metadata (`GRAPH_ID`, folder, flags), not message bodies.
- Threads are filed into topics with a confidence score (`BRAIN_THREAD_TOPIC`). Rejected filings are kept in `BRAIN_THREAD_TOPIC_REJECTION`, which is not drawn.
- `BRAIN_RULE` holds owner rules (always or never file, exclude a sender) that decide messages. `BRAIN_MEMORY` holds learned facts with provenance.
- Not drawn: `BRAIN_TOPIC_REVIEW` (topic review drafts), `BRAIN_REVIEW` (items waiting for the owner to decide), `BRAIN_CHANGE` (an audit of graph edits), `BRAIN_OWN_MAIL` (the owner's sent mail markers), `BRAIN_THREAD_ROOM` and `BRAIN_MEMORY_SCAN`.
- Code: `collaboration/CollaborationDbUtils`, `BrainTopicUtils`, `BrainTopicChangeUtils`, `BrainThreadClassifier`, `BrainMailImport`, `BrainPeopleUtils`, `BrainResetUtils` (which deletes an owner's data).

### 4.14 Collaboration: Work (items, steps and tasks)

```mermaid
erDiagram
    WORK_ITEM {
        string ITEM_ID PK
        string THREAD_ID FK
        string SOURCE
        string TITLE
        string STATUS
        string PRIORITY
        string ROOM_ID
        string ASSIGNEE_PERSON_ID FK
        string LINK_TOPIC_ID FK
        string DEDUPE_KEY
    }
    WORK_ITEM_HISTORY {
        string HISTORY_ID PK
        string ITEM_ID FK
        string FIELD
        string OLD_VALUE
        string NEW_VALUE
    }
    WORK_THREAD_STEP {
        string STEP_ID PK
        string THREAD_ID FK
        string ITEM_ID FK
        string TASK_ID FK
        string STEP_OWNER_ID FK
        string STATUS
    }
    WORK_TASK {
        string TASK_ID PK
        string TITLE
        string STATUS
        string PERSON_ID FK
        string WAITING_ON_PERSON_ID FK
        string ROOM_ID
    }
    WORK_TASK_TOPIC {
        string TASK_ID FK
        string TOPIC_ID FK
        bool IS_PRIMARY
    }
    WORK_TASK_THREAD {
        string TASK_ID FK
        string THREAD_ID FK
    }
    WORK_TASK_ROOM {
        string TASK_ID FK
        string ROOM_ID
    }
    WORK_TASK_UPDATE {
        string UPDATE_ID PK
        string TASK_ID FK
        string THREAD_ID FK
        clob TEXT
    }
    WORK_CANDIDATE {
        string CANDIDATE_ID PK
        string THREAD_ID FK
        string TOPIC_ID FK
        string RESULT
        string RESULT_REF
    }
    WORK_STEP_EVIDENCE {
        string STEP_ID FK
        string CANDIDATE_ID FK
        string THREAD_ID FK
    }
    WORK_THREAD_FACT {
        string FACT_ID PK
        string THREAD_ID FK
        clob TEXT
    }
    WORK_OPEN_ROOM {
        string THREAD_ID FK
        string ROOM_ID
        bool PINNED
    }
    BRAIN_THREAD {
        string THREAD_ID PK
    }
    BRAIN_THREAD ||--o{ WORK_ITEM : raises
    WORK_ITEM ||--o{ WORK_ITEM_HISTORY : history
    BRAIN_THREAD ||--o{ WORK_THREAD_STEP : steps
    WORK_ITEM ||--o{ WORK_THREAD_STEP : steps
    WORK_TASK ||--o{ WORK_THREAD_STEP : groups
    WORK_TASK ||--o{ WORK_TASK_TOPIC : topics
    WORK_TASK ||--o{ WORK_TASK_THREAD : threads
    WORK_TASK ||--o{ WORK_TASK_ROOM : rooms
    WORK_TASK ||--o{ WORK_TASK_UPDATE : updates
    BRAIN_THREAD ||--o{ WORK_CANDIDATE : extracted
    WORK_THREAD_STEP ||--o{ WORK_STEP_EVIDENCE : evidence
    WORK_CANDIDATE ||--o{ WORK_STEP_EVIDENCE : supports
    BRAIN_THREAD ||--o{ WORK_THREAD_FACT : facts
    BRAIN_THREAD ||--o{ WORK_OPEN_ROOM : "open chat"
```

Explanation:
- Work turns mail and Teams threads into actionable items. The model extracts `WORK_CANDIDATE` asks from messages, which are reconciled into `WORK_THREAD_STEP`s (with `WORK_STEP_EVIDENCE`) and grouped into `WORK_TASK`s.
- `WORK_ITEM` is the inbox item, with `WORK_ITEM_HISTORY` as its change log. `WORK_OPEN_ROOM` tracks the chat rooms opened per thread.
- The `WORK_TASK*` and `WORK_CANDIDATE`/`WORK_STEP_EVIDENCE` tables are new since upstream `v6.0.0` (upstream commits such as `0b7e97bc8`). Code: `collaboration/WorkTaskUtils`, `WorkPipeline`, `WorkReconcile`, `WorkItemUtils`, `CollaborationDbUtils`.

### 4.15 Per-project insights database and PGVector tables

```mermaid
erDiagram
    QUESTION_ID {
        string ID PK "insight id"
        string QUESTION_NAME
        string QUESTION_LAYOUT
        clob QUESTION_MAKEUP
        bool HIDDEN_INSIGHT
        bool CACHEABLE
        string QUESTION_PKQL "VARCHAR ARRAY recipe"
        string SCHEMA_NAME
    }
    INSIGHTMETA_P {
        string INSIGHTID FK
        string METAKEY
        clob METAVALUE
    }
    PARAMETER_ID {
        string PARAMETER_ID PK
        string PARAMETER_LABEL
        string PARAMETER_QUERY
        int QUESTION_ID_FK FK
    }
    UI {
        int QUESTION_ID_FK FK
        clob UI_DATA
    }
    PGV_EMBEDDINGS {
        int ID PK "identity"
        vector EMBEDDING
        string SOURCE "document"
        string DIVIDER
        string PART
        int TOKENS
        string CONTENT
    }
    PGV_METADATA {
        int ID PK
        string SOURCE FK
        string ATTRIBUTE
        string STR_VALUE
        int INT_VALUE
    }
    QUESTION_ID ||--o{ INSIGHTMETA_P : meta
    QUESTION_ID ||--o{ PARAMETER_ID : params
    QUESTION_ID ||--o| UI : ui
    PGV_EMBEDDINGS }o--o{ PGV_METADATA : "by SOURCE"
```

Explanation:
- Each project has `project/<name>__<id>/insights_database.mv.db` (H2 by default; `RDBMS_INSIGHTS_TYPE` can select SQLite). It holds the project's saved insights: `QUESTION_ID` stores the recipe, and the diagram's `INSIGHTMETA_P` is that database's own `INSIGHTMETA` table, distinct from the one in security.
- These tables are created by `InsightsRDBMSUtils.runInsightCreateTableQueries` (`bastion-engine/src/prerna/util/InsightsRDBMSUtils.java:97-190`; duplicated in `SmssUtilities.java:713-791`). Their keys are on the smss as `RDBMS_INSIGHTS` and `RDBMS_INSIGHTS_TYPE` (for example `bastion-engine/project/platform__database.smss`).
- Security `INSIGHT` mirrors these rows for search and permissions. `.mosfet` recipe files in the project folder can rebuild this database (`RecreateInsightsDatabaseFromMosfetFiles`).
- A PGVector engine creates one embeddings table and one metadata table per index in its external PostgreSQL (`bastion-engine/src/prerna/util/sql/PGVectorQueryUtil.java:68-78`; `PGVectorDatabaseEngine.java:240-246`). `PGV_EMBEDDINGS` and `PGV_METADATA` are placeholder names; the real names come from the engine.

## 5. Table dictionary (columns, purpose and code)

Writers and readers are the classes with the most SQL or selector references to each table (counted across `bastion-engine/src/prerna` and `bastion-server/src`), plus the loader. Paths are relative to `bastion-engine/src/prerna/` and line numbers point at `addTable`. Types: `V(n)` = VARCHAR(n), `TS` = timestamp, `BOOL` = boolean.

### 5.1 security (`auth/utils/SecurityOwlCreator.java`, loader `auth/utils/AbstractSecurityUtils.java:185,698`)

| Table | Line | Purpose | Main writers / readers | Columns |
| --- | --- | --- | --- | --- |
| `ENGINE` | 76 | Registry of all non-project engines | `SecurityEngineUtils`, `SecurityAdminUtils`, `SecurityProjectUtils` | ENGINEID V(255), ENGINENAME V(255), ENGINEDISPLAYNAME V(255), GLOBAL BOOL, DISCOVERABLE BOOL, ENGINETYPE V(255), ENGINESUBTYPE V(255), COST V(255), CREATEDBY V(255), CREATEDBYTYPE V(255), DATECREATED TS |
| `ENGINEMETA` | 89 | Engine catalog metadata | `SecurityEngineUtils` | ENGINEID V(255), METAKEY V(255), METAVALUE CLOB, METAORDER INT |
| `MODELMETADATA` | 95 | Model catalog facts | `AbstractSecurityUtils`, model catalog reactors | ENGINEID V(255), MODELID V(255), CATALOGMODELKEY V(255), MODELPROVIDER V(255), SERVINGPROVIDER V(255), CAPABILITY V(255), FAMILY V(255), INPUTMODALITIES CLOB, OUTPUTMODALITIES CLOB, CONTEXTWINDOW BIGINT, MAXOUTPUTTOKENS BIGINT, BUILTINTOOLS CLOB, ATTACHMENT BOOL, REASONING BOOL, TOOLCALL BOOL, STRUCTUREDOUTPUT BOOL, TEMPERATURE BOOL, KNOWLEDGECUTOFF V(255), RELEASEDATE V(255), SUPPORTEDPARAMETERS CLOB, REASONINGCONFIG CLOB, BENCHMARKS CLOB, PRICING CLOB |
| `ENGINEPERMISSION` | 120 | User grants on engines | `SecurityUserEngineUtils`, `SecurityEngineUtils`, `SecurityAdminUtils`, `ExpiredAccessRemoval` | ENGINEID V(255), USERID V(255), PERMISSION INT, PERMISSIONGRANTEDBY V(255), PERMISSIONGRANTEDBYTYPE V(255), DATEADDED TS, ENDDATE TS |
| `USERENGINEPREFERENCE` | 129 | Favorites and visibility per engine | `SecurityEngineUtils` | ENGINEID V(255), USERID V(255), TYPE V(255), FAVORITE BOOL, VISIBILITY BOOL |
| `MODELUSAGELIMIT` | 141 | One usage limit per key | `AbstractSecurityUtils`, `ModelUsageLimitColumnMigration`, `engine/impl/model/usage/ModelUsageGuard` | ID V(255) PK, ENGINEID V(255), LIMITTYPE V(20), SUBJECTID V(255), SUBJECTTYPE V(255), UNLIMITED BOOL, DATEADDED TS, ADDEDBYID V(255), ADDEDBYTYPE V(255), DATEMODIFIED TS, MODIFIEDBYID V(255), MODIFIEDBYTYPE V(255) |
| `MODELUSAGELIMITRULE` | 158 | A limit's rules (tokens, micro-dollars or ms per window) | as above | LIMITID V(255), METRIC V(20), AMOUNT BIGINT, LIMITWINDOW V(20), WINDOWLENGTH INT, COUNTS V(20) |
| `PROJECT` | 166 | Project registry | `SecurityProjectUtils`, `SecurityAdminUtils`, `SecurityInsightUtils` | PROJECTID V(255), PROJECTNAME V(255), PROJECTDISPLAYNAME V(255), GLOBAL BOOL, DISCOVERABLE BOOL, IS_TEMPLATE BOOL, TYPE V(255), COST V(255), CATALOGNAME V(255), PORTALPUBLISHED TS, PORTALPUBLISHEDUSER V(255), PORTALPUBLISHEDTYPE V(255), REACTORSCOMPILED TS, REACTORSCOMPILEDUSER V(255), REACTORSCOMPILEDTYPE V(255), CREATEDBY V(255), CREATEDBYTYPE V(255), DATECREATED TS, DATELASTEDITED TS |
| `PROJECTPERMISSION` | 187 | User grants on projects | `SecurityProjectUtils`, `SecurityUserProjectUtils` | PROJECTID V(255), USERID V(255), PERMISSION INT, PERMISSIONGRANTEDBY V(255), PERMISSIONGRANTEDBYTYPE V(255), DATEADDED TS, ENDDATE TS |
| `USERPROJECTPREFERENCE` | 196 | Favorites per project | `SecurityProjectUtils` | PROJECTID V(255), USERID V(255), TYPE V(255), FAVORITE BOOL, VISIBILITY BOOL |
| `PROJECTMETA` | 203 | Project metadata (for example Bastion's `overview_layout`) | `SecurityProjectUtils` | PROJECTID V(255), METAKEY V(255), METAVALUE CLOB, METAORDER INT |
| `PROJECTDEPENDENCIES` | 209 | Engines a project uses | `SecurityProjectUtils`, `ProjectDependencyPropagation` | PROJECTID V(255), ENGINEID V(255), ENGINETYPE V(255), USERID V(255), TYPE V(255), DATEADDED TS |
| `ASSETENGINE` | 217 | User to personal asset project | `UserAssetUtils` | PROJECTID V(255), USERID V(255), TYPE V(255) |
| `INSIGHT` | 222 | Insight registry and recipe | `SecurityInsightUtils`, `SecurityAdminUtils` | INSIGHTID V(255), PROJECTID V(255), INSIGHTNAME V(255), GLOBAL BOOL, EXECUTIONCOUNT BIGINT, CREATEDON TS, LASTMODIFIEDON TS, LAYOUT V(255), CACHEABLE BOOL, CACHEMINUTES INT, CACHECRON V(25), CACHEDON TS, CACHEENCRYPT BOOL, RECIPE CLOB, SCHEMANAME V(255) |
| `USERINSIGHTPERMISSION` | 239 | User grants on insights | `SecurityUserInsightUtils`, `SecurityInsightUtils` | INSIGHTID V(255), USERID V(255), PROJECTID V(255), PERMISSION INT, PERMISSIONGRANTEDBY V(255), PERMISSIONGRANTEDBYTYPE V(255), DATEADDED TS, ENDDATE TS |
| `USERINSIGHTPREFERENCE` | 249 | Favorites per insight | `SecurityInsightUtils` | INSIGHTID V(255), USERID V(255), TYPE V(255), PROJECTID V(255), FAVORITE BOOL, VISIBILITY BOOL |
| `INSIGHTMETA` | 257 | Insight metadata | `SecurityInsightUtils` | INSIGHTID V(255), PROJECTID V(255), METAKEY V(255), METAVALUE CLOB, METAORDER INT |
| `INSIGHTFRAMES` | 264 | Frames and columns an insight creates | `SecurityInsightUtils` | INSIGHTID V(255), PROJECTID V(255), TABLENAME V(255), TABLETYPE V(255), COLUMNNAME V(255), COLUMNTYPE V(255), ADDITIONALTYPE V(255) |
| `SMSS_USER` | 273 | User accounts | `SecurityAdminUtils`, `SecurityQueryUtils`, `SecurityNativeUserUtils`, `PlatformAccessUtils` | ID V(255), NAME V(255), EMAIL V(255), TYPE V(255), PASSWORD V(255), SALT V(255), USERNAME V(255), ADMIN BOOL, PUBLISHER BOOL, EXPORTER BOOL, DATECREATED TS, LASTLOGIN TS, LASTPASSWORDRESET TS, LOCKED BOOL, PHONE V(255), PHONEEXTENSION V(255), COUNTRYCODE V(255), ROLE V(255) |
| `SMSS_USER_ACCESS_KEYS` | 293 | Personal API access keys | `SecurityUserAccessKeyUtils` | ID V(255), USERID V(255), TYPE V(255), ACCESSKEY V(255), SECRETKEY V(255), SECRETSALT V(255), DATECREATED TS, LASTUSED TS, TOKENNAME V(255), TOKENDESCRIPTION V(500) |
| `PERMISSION` | 306 | Permission levels (seeded with 1, 2, 3) | `AbstractSecurityUtils`, `PermissionBatchUtils` | ID INT, NAME V(255) |
| `PASSWORD_RULES` | 310 | Native password policy | `AbstractSecurityUtils`, `auth/PasswordRequirements` | PASS_LENGTH INT, REQUIRE_UPPER BOOL, REQUIRE_LOWER BOOL, REQUIRE_NUMERIC BOOL, REQUIRE_SPECIAL BOOL, EXPIRATION_DAYS INT, ADMIN_RESET_EXPIRATION BOOL, ALLOW_USER_PASS_CHANGE BOOL, PASS_REUSE_COUNT INT, DAYS_TO_LOCK INT, DAYS_TO_LOCK_WARNING INT |
| `PASSWORD_HISTORY` | 323 | Prior hashes for reuse checks | `SecurityNativeUserUtils` | ID V(255), USERID V(255), TYPE V(255), PASSWORD V(255), SALT V(255), DATE_ADDED TS |
| `PASSWORD_RESET` | 331 | Pending reset tokens | `SecurityPasswordResetUtils` | EMAIL V(255), TYPE V(255), TOKEN V(255), DATE_ADDED TS |
| `SESSION_SHARE` | 337 | One-time session/auth share links | `SecurityShareSessionUtils` | SHARE_VAL V(255), SESSION_VAL V(255), ROUTE_VAL V(255), DATE_ADDED TS, IS_SESSION_SHARE BOOL, IS_AUTH_SHARE BOOL, DATE_USED TS, USE_VALID BOOL, USERID V(255), TYPE V(255) |
| `ENGINEACCESSREQUEST` | 349 | Access requests for engines | `SecurityEngineUtils`, `OwnAccessRequests` | ID V(255), REQUEST_USERID V(255), REQUEST_TYPE V(255), REQUEST_TIMESTAMP TS, ENGINEID V(255), PERMISSION INT, REQUEST_REASON CLOB, APPROVER_USERID V(255), APPROVER_TYPE V(255), APPROVER_DECISION V(255), APPROVER_TIMESTAMP TS, SUBMITTED_BY_USERID V(255), SUBMITTED_BY_TYPE V(255) |
| `PROJECTACCESSREQUEST` | 364 | Access requests for projects | `SecurityProjectUtils` | same as above with PROJECTID instead of ENGINEID |
| `INSIGHTACCESSREQUEST` | 379 | Access requests for insights | `SecurityInsightUtils` | same as above with PROJECTID and INSIGHTID |
| `USERMETA` | 395 | Per-user settings (for example default models) | `SecurityUserUtils`, `prompt/PromptUtils` | USERID V(255), TYPE V(255), METAKEY V(255), METAVALUE CLOB, METAORDER INT |
| `SMSS_GROUP` | 402 | Groups (identity provider and custom) | `AdminSecurityGroupUtils`, `SecurityGroup*Utils` | ID V(255), TYPE V(255), DESCRIPTION CLOB, DATEADDED TS, USERID V(255), USERIDTYPE V(255), ROLE V(255) |
| `CAPABILITYOVERRIDE` | 411 | Bastion per-user/group capability allow or deny | `PlatformAccessUtils`, `AbstractSecurityUtils` | PRINCIPALTYPE V(255), PRINCIPALID V(255), PRINCIPALIDTYPE V(255), CAPABILITY V(255), EFFECT V(255), GRANTEDBY V(255), GRANTEDBYTYPE V(255), DATEADDED TS |
| `CUSTOMGROUPASSIGNMENT` | 421 | Custom group membership | `AdminSecurityGroupUtils`, `EffectivePermissionUtils`, `ExpiredAccessRemoval` | GROUPID V(255), USERID V(255), TYPE V(255), DATEADDED TS, ENDDATE TS, PERMISSIONGRANTEDBY V(255), PERMISSIONGRANTEDBYTYPE V(255) |
| `GROUPMANAGERS` | 430 | Who manages a group | `SecurityGroupManagerUtils` | GROUPID V(255), USERID V(255), TYPE V(255), DATEADDED TS, PERMISSIONGRANTEDBY V(255), PERMISSIONGRANTEDBYTYPE V(255) |
| `GROUPENGINEPERMISSION` | 438 | Group grants on engines | `SecurityGroupEngineUtils` | ID V(255), TYPE V(255), ENGINEID V(255), PERMISSION INT, DATEADDED TS, ENDDATE TS, PERMISSIONGRANTEDBY V(255), PERMISSIONGRANTEDBYTYPE V(255) |
| `PROJECTENGINEPERMISSION` | 448 | App (project) grants on engines | `SecurityProjectEngineUtils`, `ExpiredAccessRemoval` | PROJECTID V(255), ENGINEID V(255), PERMISSION INT, DATEADDED TS, ENDDATE TS, PERMISSIONGRANTEDBY V(255), PERMISSIONGRANTEDBYTYPE V(255) |
| `GROUPPROJECTPERMISSION` | 457 | Group grants on projects | `SecurityGroupProjectUtils` | ID V(255), TYPE V(255), PROJECTID V(255), PERMISSION INT, DATEADDED TS, ENDDATE TS, PERMISSIONGRANTEDBY V(255), PERMISSIONGRANTEDBYTYPE V(255) |
| `GROUPINSIGHTPERMISSION` | 467 | Group grants on insights | `SecurityGroupInsightsUtils` | ID V(255), TYPE V(255), PROJECTID V(255), INSIGHTID V(255), PERMISSION INT, DATEADDED TS, ENDDATE TS, PERMISSIONGRANTEDBY V(255), PERMISSIONGRANTEDBYTYPE V(255) |
| `JIRA_CONNECTIONS` | 478 | Jira OAuth clients | `SecurityExternalConnectorsUtils`, `SecurityAdminExternalConnectorsUtils` | ID V(255), ALIAS V(255), CLIENTID V(255), CLIENTSECRET V(255), SCOPE V(1000), USERPROFILEURL V(255) |
| `SALESFORCE_CONNECTIONS` | 486 | Salesforce OAuth clients | as above | ID V(255), ALIAS V(255), CLIENTID V(255), CLIENTSECRET V(255) |
| `SERVICENOW_CONNECTIONS` | 492 | ServiceNow OAuth clients | as above | ID V(255), INSTANCEURL V(255), ALIAS V(255), CLIENTID V(255), CLIENTSECRET V(255), USERPROFILEURL V(255) |
| `GITHUB_APP` | 500 | Registered GitHub App | `SecurityExternalConnectorsUtils`, `io/connector/github/GitHubAppClient` | APP_ID BIGINT, SLUG V(255), APP_NAME V(255), OWNER_LOGIN V(255), HTML_URL V(500), WEBHOOK_URL V(500), CLIENT_ID V(255), CLIENT_SECRET CLOB, WEBHOOK_SECRET CLOB, PRIVATE_KEY CLOB, CREATED_ON TS, UPDATED_ON TS |
| `GITHUB_PROJECT_LINK` | 514 | Project-to-repo binding | as above | PROJECT_ID V(255), APP_ID BIGINT, INSTALLATION_ID BIGINT, REPO_ID BIGINT, REPO_FULL_NAME V(511), BRANCH V(255), SUBDIR V(1024), CREATED_ON TS, UPDATED_ON TS |
| `MS_GRAPH_CREDENTIAL` | 525 | User's Microsoft Graph tokens | `SecurityExternalConnectorsUtils`, Collaboration | USER_ID V(255), USER_EMAIL V(255), ACCESS_TOKEN CLOB, REFRESH_TOKEN CLOB, TOKEN_EXPIRATION TS, CREATED_ON TS, UPDATED_ON TS |
| `MS_GRAPH_SUBSCRIPTION` | 534 | Graph webhook subscriptions | `SecurityExternalConnectorsUtils` | SUBSCRIPTION_ID V(255), USER_ID V(255), USER_PROVIDER V(255), USER_EMAIL V(255), CLIENT_STATE V(255), RESOURCE V(500), CHANGE_TYPE V(255), NOTIFICATION_URL V(500), EXPIRATION TS, ACCESS_TOKEN CLOB, REFRESH_TOKEN CLOB, TOKEN_EXPIRATION TS, CREATED_ON TS, UPDATED_ON TS |
| `ENGINEMETAKEYS`, `PROJECTMETAKEYS`, `INSIGHTMETAKEYS`, `USERMETAKEYS` | 555 (loop) | Allowed metadata keys and their UI display | `SecurityEngineUtils`, `SecurityProjectUtils`, `SecurityInsightUtils`, `SecurityUserUtils` | METAKEY V(255), SINGLEMULTI V(255), DISPLAYORDER INT, DISPLAYOPTIONS V(255), DEFAULTVALUES V(500) |

Legacy table: `TOKEN` (IPADDR, VAL, DATEADDED, CLIENTID) existed in `v6.0.0` and was removed from the declaration by upstream commit `c09622b32`. It is not dropped from existing databases.

### 5.2 LocalMasterDatabase (`masterdatabase/utility/LocalMasterOwlCreator.java`, loader `MasterDatabaseUtility.java:75-140`)

| Table | Line | Purpose | Code | Columns |
| --- | --- | --- | --- | --- |
| `CONCEPT` | 56 | Cross-engine logical concepts | `MasterDatabaseUtility`, `AddToMasterDB`, `DeleteFromMasterDB` | LOCALCONCEPTID V(255), CONCEPTUALNAME V(255), LOGICALNAME V(255), DOMAINNAME V(255), GLOBALID V(255) |
| `CONCEPTMETADATA` | 63 | Metadata per physical item | `MasterDatabaseUtility` | PHYSICALNAMEID V(255), METAKEY V(800), METAVALUE CLOB |
| `ENGINE` | 68 | Engines known to the catalog | `MasterDatabaseUtility` | ID V(255), ENGINENAME V(255), MODIFIEDDATE TS, TYPE V(255) |
| `ENGINECONCEPT` | 74 | Physical tables and columns per engine | `MasterDatabaseUtility` | ENGINE V(255), PARENTSEMOSSNAME V(255), SEMOSSNAME V(255), PARENTPHYSICALNAME V(255), PARENTPHYSICALNAMEID V(255), PHYSICALNAME V(255), PHYSICALNAMEID V(255), PARENTLOCALCONCEPTID V(255), LOCALCONCEPTID V(255), PK BOOL, IGNORE_DATA BOOL, ORIGINAL_TYPE V(255), PROPERTY_TYPE V(255), ADDITIONAL_TYPE V(255) |
| `ENGINERELATION` | 90 | Joins per engine | `MasterDatabaseUtility` | RELATIONID V(255), ENGINE V(255), INSTANCERELATIONID V(255), SOURCECONCEPTID V(255), TARGETCONCEPTID V(255), SOURCEPROPERTY V(255), TARGETPROPERTY V(255), RELATIONNAME V(255) |
| `KVSTORE` | 100 | Key-value store | `util/LocalMasterConceptIdHash` | K V(800), V V(800) |
| `RELATION` | 104 | Global concept relations | `MasterDatabaseUtility` | ID V(255), SOURCEID V(255), TARGETID V(255), GLOBALID V(255) |
| `METAMODELPOSITION` | 110 | Metamodel diagram layout | `MasterDatabaseUtility` | ENGINEID V(255), TABLENAME V(255), XPOS FLOAT, YPOS FLOAT |
| `XRAYCONFIGS` | (MasterDatabaseUtility:126) | X-ray configs, not in the OWL | `MasterDatabaseUtility` | FILENAME varchar(800), CONFIG CLOB |

### 5.3 scheduler (`reactor/scheduler/SchedulerOwlCreator.java`, loaders `SchedulerDatabaseUtility.java:304-340` and `reactor/automation/run/AutomationRunStore.java:350-430`)

| Table | Line | Purpose | Code | Columns |
| --- | --- | --- | --- | --- |
| `QRTZ_CALENDARS` | 158 | Quartz calendars | Quartz | SCHED_NAME V(120), CALENDAR_NAME V(200), CALENDAR IMAGE |
| `QRTZ_CRON_TRIGGERS` | 163 | Cron triggers | Quartz, `SchedulerDatabaseUtility` | SCHED_NAME V(120), TRIGGER_NAME V(200), TRIGGER_GROUP V(200), CRON_EXPRESSION V(120), TIME_ZONE_ID V(80) |
| `QRTZ_FIRED_TRIGGERS` | 170 | Currently firing triggers | Quartz | SCHED_NAME V(120), ENTRY_ID V(95), TRIGGER_NAME V(200), TRIGGER_GROUP V(200), INSTANCE_NAME V(200), FIRED_TIME BIGINT, SCHED_TIME BIGINT, PRIORITY INT, STATE V(16), JOB_NAME V(200), JOB_GROUP V(200), IS_NONCONCURRENT BOOL, REQUESTS_RECOVERY BOOL |
| `QRTZ_PAUSED_TRIGGER_GRPS` | 185 | Paused trigger groups | Quartz | SCHED_NAME V(120), TRIGGER_GROUP V(200) |
| `QRTZ_SCHEDULER_STATE` | 189 | Scheduler instances (cluster check-in) | Quartz | SCHED_NAME V(120), INSTANCE_NAME V(200), LAST_CHECKIN_TIME BIGINT, CHECKIN_INTERVAL BIGINT |
| `QRTZ_LOCKS` | 195 | Row locks | Quartz | SCHED_NAME V(120), LOCK_NAME V(40) |
| `QRTZ_JOB_DETAILS` | 199 | Job definitions | Quartz, `SchedulerDatabaseUtility` | SCHED_NAME V(120), JOB_NAME V(200), JOB_GROUP V(200), description V(250), JOB_CLASS_NAME V(250), IS_DURABLE BOOL, IS_NONCONCURRENT BOOL, IS_UPDATE_DATA BOOL, REQUESTS_RECOVERY BOOL, JOB_DATA IMAGE |
| `QRTZ_SIMPLE_TRIGGERS` | 211 | Simple triggers | Quartz | SCHED_NAME, TRIGGER_NAME, TRIGGER_GROUP, REPEAT_COUNT BIGINT, REPEAT_INTERVAL BIGINT, TIMES_TRIGGERED BIGINT |
| `QRTZ_SIMPROP_TRIGGERS` | 219 | Property triggers | Quartz | SCHED_NAME, TRIGGER_NAME, TRIGGER_GROUP, STR_PROP_1..3 V(512), INT_PROP_1..2 INT, LONG_PROP_1..2 BIGINT, DEC_PROP_1..2 NUMERIC(13,4), BOOL_PROP_1..2 BOOL |
| `QRTZ_BLOB_TRIGGERS` | 235 | Blob triggers | Quartz | SCHED_NAME, TRIGGER_NAME, TRIGGER_GROUP, BLOB_DATA IMAGE |
| `QRTZ_TRIGGERS` | 241 | All triggers | Quartz, `SchedulerDatabaseUtility` | SCHED_NAME, TRIGGER_NAME, TRIGGER_GROUP, JOB_NAME, JOB_GROUP, description V(250), NEXT_FIRE_TIME BIGINT, PREV_FIRE_TIME BIGINT, PRIORITY INT, TRIGGER_STATE V(16), TRIGGER_TYPE V(8), START_TIME BIGINT, END_TIME BIGINT, CALENDAR_NAME V(200), MISFIRE_INSTR SMALLINT, JOB_DATA IMAGE |
| `SMSS_JOB_RECIPES` | 259 | SEMOSS scheduled Pixel jobs | `SchedulerDatabaseUtility`, scheduler reactors | USER_ID V(120), JOB_ID V(200), JOB_NAME V(200), JOB_GROUP V(200), CRON_EXPRESSION V(250), CRON_TIMEZONE V(120), PIXEL_RECIPE BLOB, PIXEL_RECIPE_PARAMETERS BLOB, JOB_CATEGORY V(200), TRIGGER_ON_LOAD BOOL, UI_STATE BLOB |
| `SMSS_AUDIT_TRAIL` | 272 | Job execution history | `SchedulerDatabaseUtility` | JOB_ID V(200), JOB_GROUP V(200), EXECUTION_START TS, EXECUTION_END TS, EXECUTION_DELTA V(255), SUCCESS BOOL, IS_LATEST BOOL, SCHEDULER_OUTPUT CLOB |
| `SMSS_JOB_TAGS` | 282 | Job tags | `SchedulerDatabaseUtility` | JOB_ID V(200), JOB_TAG V(200) |
| `SMSS_EXECUTION` | 286 | Execution id to job | `SchedulerDatabaseUtility:212-213` | EXEC_ID V(200), JOB_ID V(200), JOB_GROUP V(200) |
| `AUTOMATION_RUNS` | 291 | Automation run header | `AutomationRunStore` | RUN_ID V(255), PROJECT_ID V(255), AUTOMATION_ID V(255), DEFINITION_VERSION INTEGER, DEFINITION_HASH V(255), DEFINITION_SNAPSHOT CLOB, INPUT_SNAPSHOT CLOB, STATUS V(50), TRIGGER_TYPE V(50), STARTED_AT TS, COMPLETED_AT TS, FAILED_NODE_ID V(255), errorMessage CLOB, LAST_HEARTBEAT TS, TOTAL_NODES INTEGER, COMPLETED_NODES INTEGER, CREATED_BY V(255), CANCEL_REQUESTED BOOL, RESULT_SUMMARY V(2000) |
| `AUTOMATION_RUN_NODE_SOURCES` | 312 | Per-node source code snapshot | `AutomationRunStore` | RUN_ID V(255), NODE_ID V(255), SOURCE_HASH V(255), SOURCE_CODE CLOB |
| `AUTOMATION_NODE_OUTPUTS` | 318 | Per-node status and output | `AutomationRunStore`, `AutomationFrameOutput` | RUN_ID, NODE_ID, NODE_LABEL V(500), EXECUTION_ORDER INTEGER, STATUS V(50), STARTED_AT TS, COMPLETED_AT TS, DURATION_MS BIGINT, OUTPUT_VAR_NAME V(255), OUTPUT_KIND V(50), OUTPUT_VALUE CLOB, OUTPUT_PREVIEW V(2000), ROOM_ID V(50), WORKSPACE_ID V(50), MODEL_MESSAGE_ID V(50), AGENT_RUN_ID V(50), PARENT_NODE_ID V(255), ITERATION_INDEX INTEGER, SOURCE_NODE_ID V(255), errorMessage CLOB |
| `AUTOMATION_RUN_WAITS` | 340 | Human or agent waits | `AutomationRunStore` | WAIT_ID V(255), RUN_ID, NODE_ID, WAIT_TYPE V(50), AGENT_RUN_ID V(50), ROOM_ID V(50), RESUME_NODE_ID V(255), STATUS V(50), CREATED_BY V(255), STARTED_AT TS, EXPIRES_AT TS, RESOLVED_AT TS, RESOLVED_BY V(255) |
| `AUTOMATION_SAVED_RESULTS` | 355 | Saved node results | `AutomationRunStore` | RESULT_ID V(255), PROJECT_ID, RUN_ID, NODE_ID, PARENT_NODE_ID, ITERATION_INDEX INTEGER, RESULT_KIND V(50), FORMAT_VERSION INTEGER, ROW_COUNT BIGINT, BYTE_COUNT BIGINT, CHECKSUM V(255), CREATED_AT TS, RETAIN_UNTIL TS, CAPTURE_STATE V(50), RESULT_ROLE V(50), LOGICAL_NAME V(255), PAYLOAD_VALUE CLOB |
| `AUTOMATION_RESULT_CHUNKS` | 374 | Result payload chunks | `AutomationRunStore` | RESULT_ID V(255), CHUNK_INDEX INTEGER, FIRST_ROW_INDEX BIGINT, CHUNK_ROW_COUNT INTEGER, BYTE_COUNT BIGINT, CHECKSUM V(255), CHUNK_VALUE CLOB |

Notes: the column names `description` and `errorMessage` are mixed case, which matters on PostgreSQL if they are ever quoted. `SMSS_EXECUTION`, `SMSS_JOB_TAGS` and the automation tables are reached through constants (`SchedulerConstants`, `AutomationConstants`).

### 5.4 ModelInferenceLogsDatabase (`engine/impl/model/inferencetracking/ModelInferenceLogsOwlCreator.java`, loader `ModelInferenceLogsUtils.java:120-219`)

| Table | Line | Purpose | Code | Columns |
| --- | --- | --- | --- | --- |
| `AGENT` | 60 | Agent/model identities used in rooms | `ModelInferenceLogsUtils`, `reactor/agent/run/AgentRunStore` | AGENT_ID V(50), AGENT_NAME V(255), DESCRIPTION V(255), AGENT_TYPE V(50), AUTHOR V(255), DATE_CREATED TS |
| `ROOM` | 68 | Conversations and the durable transcript | `ModelInferenceLogsUtils`, `engine/impl/model/RoomMessageStore`, `AgentRunStore`, `collaboration/BrainThreadRoomUtils` | INSIGHT_ID V(50), ROOM_ID V(50), ROOM_NAME V(255), ROOM_CONTEXT CLOB, USER_ID V(255), USER_NAME V(255), USER_EMAIL_ID V(50), AGENT_TYPE V(50), AGENT_ID V(50), IS_ACTIVE BOOL, DATE_CREATED TS, UPDATED_AT TS, PROJECT_ID V(50), PROJECT_NAME V(255), MODEL_ID V(255), MESSAGES CLOB, PINNED BOOL, OPTIONS CLOB, SHARE_ID V(255), WORKSPACE_ID V(255), PARENT_ROOM_ID V(50) |
| `MESSAGE` | 91 | Each model input and response, with usage | `ModelInferenceLogsUtils` (`doRecordMessage`), `GetRoomMessages*Reactor`, `ModelUsageGuard` | MESSAGE_ID V(50), TRANSACTION_ID V(50), MESSAGE_TYPE V(50), MESSAGE_DATA BLOB, MESSAGE_TOKENS INT, INPUT_TOKENS INT, OUTPUT_TOKENS INT, THINKING_TOKENS INT, CACHE_READ_TOKENS INT, CACHE_CREATION_TOKENS INT, MESSAGE_METHOD V(50), RESPONSE_TIME DOUBLE, DATE_CREATED TS, AGENT_ID V(50), MODEL_ID V(50), INSIGHT_ID V(50), ROOM_ID V(50), SESSIONID V(255), USER_ID V(255), USER_NAME V(255), USER_EMAIL_ID V(50), USER_TYPE V(255), BILLED_SOURCE_TYPE V(20), BILLED_SUBJECT_ID V(255), BILLED_SUBJECT_TYPE V(255), COST_MICROS BIGINT |
| `FEEDBACK` | 125 | Thumbs up/down and text on a message | `ModelInferenceLogsUtils:2222` | MESSAGE_ID V(50), MESSAGE_TYPE V(50), FEEDBACK_TEXT CLOB, FEEDBACK_DATE TS, RATING BOOL |
| `WORKSPACE` | 136 | User workspaces (context, system prompt) | `ModelInferenceLogsUtils`, `AbstractWorkspaceReactor` | WORKSPACE_ID V(255), OWNER V(255), NAME V(255), DESCRIPTION CLOB, SYSTEM_PROMPT CLOB, CONFIG_JSON CLOB, IS_ACTIVE BOOL, DATE_CREATED TS, DATE_UPDATED TS |
| `WORKSPACE_RESOURCE` | 147 | Resources attached to a workspace | `ModelInferenceLogsUtils` | WORKSPACE_RESOURCE_ID V(255), WORKSPACE_ID V(255), RESOURCE_ID V(255), RESOURCE_TYPE V(255), RESOURCE_SUBTYPE V(255) |
| `AGENT_RUN` | 154 | Agent executions | `reactor/agent/run/AgentRunStore`, `AgentRunService`, `ClusterRoomTurnLock` | RUN_ID V(50), PARENT_RUN_ID V(50), ROOM_ID V(50), WORKSPACE_ID V(255), MODEL_ID V(255), HARNESS_TYPE V(50), JOB_ID V(50), STATUS V(50), INPUT CLOB, REQUEST_JSON CLOB, PROGRESS_JSON CLOB, INPUT_MESSAGE_ID V(50), FINAL_OUTPUT CLOB, FINAL_OUTPUT_MESSAGE_ID V(50), ERROR_MESSAGE CLOB, DATE_CREATED TS, STARTED_AT TS, COMPLETED_AT TS, USER_ID V(255), USER_TYPE V(255) |
| `AGENT_RUN_ACTION` | 176 | Tool calls and approvals | `reactor/agent/run/AgentRunActionStore` | ACTION_ID V(50), RUN_ID V(50), ROOM_ID V(50), PARENT_MESSAGE_ID V(50), TOOL_CALL_ID V(255), TOOL_NAME V(255), TOOL_ARGS CLOB, EDITED_ARGS CLOB, TOOL_META CLOB, HAS_UI V(50), UI_URL CLOB, STATUS V(50), RESULT CLOB, TOOL_STATUS V(50), DATE_CREATED TS, DECIDED_AT TS, USER_ID V(255) |
| `GUARDRAIL_HIT` | 196 | Guardrail triggers | `ModelInferenceLogsUtils` | HIT_ID V(50), ENGINE_ID V(50), CHECK_ID V(255), GUARDRAIL_ENGINE_ID V(50), METHOD_NAME V(255), PHASE V(50), ACTION V(50), ROOM_ID V(50), INSIGHT_ID V(50), USER_ID V(255), USER_TYPE V(255), DATE_CREATED TS |
| `GUARDRAIL_LOCK` | 211 | Temporary lockouts after repeated hits | `ModelInferenceLogsUtils` | LOCK_ID V(50), ENGINE_ID V(50), LIMIT_ID V(255), USER_ID V(255), USER_TYPE V(255), LOCKED_AT TS, LOCKED_UNTIL TS, CLEARED_AT TS, CLEARED_BY_ID V(255), CLEARED_BY_TYPE V(255) |

### 5.5 AuditLogs (`engine/logging/AuditLogsDbOwlCreator.java`, loader `AuditLogsDbUtils.java:95-125`)

| Table | Line | Purpose | Code | Columns |
| --- | --- | --- | --- | --- |
| `AUDIT_LOGS` | 55 | Engine-call audit events | written by `logging/AuditLogsJDBCAppender`; read by `AuditLogsDbUtils`, `AuditLogsReportReactor`, `ExportAuditLogsReportReactor` | LOG_ID, REQUEST_ID, IS_SUCCESS BOOL, SESSION_ID, USER_ID, USER_NAME, USER_TYPE, SPAN_ID, INSIGHT_ID, PROJECT_ID, PROJECT_NAME, ROOM_ID, ENGINE_ID, ENGINE_NAME, ENGINE_TYPE, METHOD_NAME, ENGINE_SUBTYPE, INPUT_REACTOR_NAME, OUTPUT_REACTOR_NAME, GUARDRAIL_ACTION, BILLED_SOURCE_TYPE, BILLED_SUBJECT_ID, BILLED_SUBJECT_TYPE (all V(255)), MESSAGE CLOB, REQUEST CLOB, RESPONSE CLOB, NUMBER_OF_TOKENS_IN_PROMPT INT, NUMBER_OF_TOKENS_IN_RESPONSE INT, NUMBER_OF_CACHE_READ_TOKENS INT, NUMBER_OF_CACHE_CREATION_TOKENS INT, REQUEST_START_TIME TS, RESPONSE_END_TIME TS, LOG_LEVEL V(255), LOG_TIMESTAMP TS, LOGGER_NAME V(255), LOGGER_LOCATION V(255) |
| `SERVER_LOGS` | 93 | Application log lines | written by `logging/ServerLogsJDBCAppender` | LOG_ID V(255), SESSION_ID V(255), REQUEST_ID V(255), USER_ID V(255), USER_TYPE V(255), LEVEL V(50), LOGGER_NAME V(255), LOGGER_LOCATION V(255), THREAD_NAME V(255), LOG_TIMESTAMP TS, MESSAGE CLOB |

### 5.6 UserTrackingDatabase (`usertracking/UserTrackingOwlCreator.java`, loader `UserTrackingUtils.java:355-375`)

| Table | Line | Purpose | Code | Columns |
| --- | --- | --- | --- | --- |
| `USER_TRACKING` | 56 | Login sessions with geo-IP | `UserTrackingUtils`, `geoip2/Geoip2UserTrackingUtils`, `UserActivityReactor` | SESSIONID, USERID, TYPE, CREATED_ON TS, ENDED_ON TS, IP_ADDR, IP_LAT, IP_LONG, IP_COUNTRY, IP_STATE, IP_CITY |
| `ENGINE_VIEWS` | 69 | Daily engine view counts | `EngineViewsUtils` | ENGINEID V(255), DATE DATE, VIEWS INT |
| `ENGINE_USES` | 74 | Engine used by an insight | `EngineUsageUtils` | ENGINEID, INSIGHTID, PROJECTID, DATE DATE |
| `USER_CATALOG_VOTES` | 80 | Catalog up/down votes | `UserCatalogVoteUtils`, `VoteEngineReactor` | USERID, TYPE, ENGINEID, VOTE INT, LAST_MODIFIED TS |
| `EMAIL_TRACKING` | 87 | Emails sent by the platform | user-tracking utils (through constants) | ID, SENT_TIME TS, SUCCESSFUL BOOL, E_FROM, E_TO CLOB, E_CC CLOB, E_BCC CLOB, E_SUBJECT V(1000), BODY CLOB, ATTACHMENTS CLOB, IS_HTML BOOL |
| `INSIGHT_OPENS` | 100 | Insight open events | user-tracking utils | INSIGHTID, USERID, OPENED_ON TS, ORIGIN V(2000) |
| `QUERY_TRACKING` | 106 | Queries run against databases | user-tracking utils | ID, USERID, USERTYPE, DATABASEID, QUERY_EXECUTED CLOB, START_TIME TS, END_TIME TS, TOTAL_EXECUTION_TIME BIGINT, FAILED_EXECUTION BOOL |
| `USER_AUDIT_EVENTS` | 117 | Hash-chained admin/user audit trail | `UserAuditTrailUtils`, `AdminUserAuditEventsReactor`, `ResourceAuditReadService` | EVENT_ID V(255), AUDIT_SEQUENCE BIGINT, EVENT_TIME TS, EVENT_OCCURRED_TIME TS, EVENT_TYPE, ACTION, STATUS V(50), CATEGORY V(100), SEVERITY V(50), ACTOR_USER_ID, ACTOR_USER_TYPE, ACTOR_USER_NAME, ACTOR_IS_ADMIN BOOL, SUBJECT_USER_ID, SUBJECT_USER_TYPE, SUBJECT_USER_NAME, SESSION_ID_HASH, REQUEST_ID, IP_ADDR, USER_AGENT V(1000), HTTP_METHOD V(20), REQUEST_PATH V(2000), HTTP_STATUS INT, TARGET_TYPE, TARGET_ID, TARGET_NAME V(1000), PROJECT_ID, ENGINE_ID, INSIGHT_ID, ROOM_ID, OLD_VALUE CLOB, NEW_VALUE CLOB, DETAILS CLOB, ERROR_CODE, ERROR_MESSAGE CLOB, SOURCE_APP V(100), SOURCE_MODULE, SOURCE_CLASS, HASH_PREVIOUS V(100), HASH_CURRENT V(100) |
| `USER_AUDIT_CHAIN_STATE` | (AuditChainStore:63) | Chain head | `AuditChainStore` | CHAIN_ID V(50) PK, LAST_SEQUENCE BIGINT NOT NULL, LAST_HASH V(100) |

### 5.7 PromptDatabase, Notification and themes

| Table | Creator:line | Purpose | Code | Columns |
| --- | --- | --- | --- | --- |
| `PROMPT` | `prompt/PromptOwlCreator.java:55` | Saved prompts (versioned) | `PromptUtils` | ID V(255), TITLE V(255), CONTEXT CLOB, VERSION INT, INTENT V(255), CREATED_BY V(255), DATE_CREATED TS, IS_LATEST BOOL, GLOBAL BOOL |
| `PROMPTMETA` | :66 | Prompt tags and metadata | `PromptUtils` | PROMPT_ID V(255), METAKEY V(255), METAVALUE CLOB, METAORDER INT |
| `PROMPTMETAKEYS` | :72 | Allowed prompt meta keys | `PromptUtils` | METAKEY, SINGLEMULTI, DISPLAYORDER INT, DISPLAYOPTIONS, DEFAULTVALUES V(500) |
| `NOTIFICATION_EVENT` | `notifications/NotificationOwlCreator.java:54` | Notification events | `NotificationDbUtils`, `NotificationService` | NOTIFICATION_ID V(50), TYPE V(50), SCOPE_TYPE V(20), SCOPE_ID V(50), AUDIENCE_TYPE V(20), AUDIENCE_ID V(255), AUDIENCE_USER_TYPE V(50), TITLE V(255), MESSAGE CLOB, PRIORITY V(20), DISPLAY_SURFACE V(20), SOURCE_TYPE V(20), SOURCE_ID V(50), TARGET_TYPE V(30), TARGET_ID V(50), METADATA_JSON CLOB, CREATED_BY V(255), CREATED_AT TS |
| `NOTIFICATION_USER_STATE` | :73 | Per-user read/dismiss state | `NotificationDbUtils` | NOTIFICATION_ID V(50), USER_ID V(255), USER_TYPE V(50), IS_READ BOOL, READ_AT TS, IS_DISMISSED BOOL, DISMISSED_AT TS |
| `ADMIN_THEME` | `theme/ThemeOwlCreator.java:54` | UI themes | `AdminThemeUtils`, `PlaygroundThemeUtils` | ID V(255), THEME_NAME V(255), THEME_MAP CLOB, IS_ACTIVE BOOL |
| `BLOCKS_TABLE` | :60 | Saved UI blocks | `ThemeDbTable`, `AbstractThemeUtils` | ID V(255), NAME V(255), SECTION V(255), HOVER_TEXT V(500), BLOCK_JSON CLOB, DATE_ADDED TS, IS_LATEST BOOL, CREATED_BY V(255) |

### 5.8 Collaboration (`collaboration/CollaborationOwlCreator.java`, loader `CollaborationDbUtils.java:495-710`)

Every table also has `OWNER_ID V(255)` and `OWNER_TYPE V(50)`. They are omitted from the column lists below. The main code for every table is `CollaborationDbUtils`, plus the classes named.

| Table | Line | Purpose | Other code | Columns |
| --- | --- | --- | --- | --- |
| `COLLAB_OWNER` | 64 | Owner and Microsoft identity | `BrainResetUtils` | MS_USER_ID, MS_UPN, STATUS V(20), ORG_NAME, ORG_DOMAINS_JSON CLOB, CREATED_AT, UPDATED_AT |
| `SOURCE_CONNECTION` | 74 | Per-source sync state | `BrainSync` | SOURCE V(50), ENABLED BOOL, LAST_EVENT_AT, LAST_ERROR CLOB, LAST_ERROR_AT, REAUTH_NEEDED BOOL, CREATED_AT, UPDATED_AT |
| `COLLAB_JOB` | 86 | Background import/classify jobs | `BrainTopicOnboarding` | JOB_ID V(50), KIND V(20), STATUS V(20), STEP V(50), PROGRESS INT, PARAMS_JSON, COUNTS_JSON, ERROR (CLOB), STARTED_AT, FINISHED_AT |
| `WORK_INBOX_ROUTINE`, `WORK_AGENDA_ROUTINE`, `WORK_EXPENSE_ROUTINE`, `WORK_EVENT_PLANNING_ROUTINE`, `WORK_CUSTOM_ROUTINE` | 103 (loop) | Routine settings and last run | `WorkInboxRoutine`, `WorkAgendaRoutine`, `WorkExpenseRoutine`, `WorkEventPlanningRoutine`, `WorkCustomRoutine`, `WorkRoutine` | ROUTINE_ID V(50), SETTINGS_JSON CLOB, ENABLED BOOL, LAST_DATE V(20), RUN_STATUS V(20), STARTED_AT, FINISHED_AT, LAST_SUCCESS_AT, ROOM_ID V(50), RUN_ID V(50), SUMMARY CLOB, ERROR CLOB, ERROR_CAUSE V(20), UPDATED_AT |
| `BRAIN_PROFILE` | 122 | Owner profile and writing style | | DISPLAY_NAME, EMAIL, ROLE, ROLE_STATE, ROLE_NOTE, ORG, TIMEZONE, WORKING_HOURS_JSON, STYLE_SUMMARY, STYLE_STATE, STYLE_EXAMPLES_JSON, STYLE_VARIANTS_JSON, STYLE_PENDING_JSON, STYLE_LEARNED_AT, UPDATED_AT |
| `BRAIN_SETTINGS` | 142 | Owner settings | | FILE_AT INT, ASK_AT INT, VERSION INT, MEMORY_USE, MEMORY_LEARN, DRAFT_FOLDER_ID, DRAFT_FOLDER_NAME, DRAFT_FONT, DRAFT_FONT_SIZE, DRAFT_SIGNATURE_HTML, DRAFT_SIGNATURE_ON, ASSISTANT_SKILLS_JSON, SYNC_EVERY_MINUTES, TOPIC_WATCH_HOURS, WORK_CLOSE_ACROSS, SETUP_DONE_AT, WORK_BUILD_JSON, UPDATED_AT |
| `BRAIN_TOPIC_REVIEW` | 176 | Topic review drafts | `BrainTopicReviewUtils` | REVIEW_ID, REVISION, DRAFT_JSON, APPLIED_REVISION, RESULT_JSON, FILING_JOB_ID, CREATED_AT, UPDATED_AT |
| `BRAIN_ACCOUNT` | 188 | Organisations | | ACCOUNT_ID, NAME, KIND, DOMAINS_JSON, COLOR, STATUS, CREATED_AT, UPDATED_AT |
| `BRAIN_PERSON` | 198 | People | `BrainPeopleUtils`, `BrainSenderTyping` | PERSON_ID, EMAIL_NORM, DIRECTORY_ID, DISPLAY_NAME, GIVEN_NAME, SURNAME, JOB_TITLE, DEPARTMENT, COMPANY, DIRECTORY_CHECKED_AT, ACCOUNT_ID, RELATIONSHIP, RELATIONSHIP_STATE, IS_VIP, NEVER_INGEST, CHANNELS_JSON, STRENGTH, LAST_CONTACT_AT, FOLLOW_STATE, FOLLOW_REASON, CREATED_AT, UPDATED_AT |
| `BRAIN_PERSON_ADDRESS` | 223 | Person addresses | `BrainPeopleUtils` | PERSON_ID, KIND, VALUE_NORM, CREATED_AT |
| `BRAIN_TOPIC` | 232 | Topics | `BrainTopicUtils`, `BrainTopicChangeUtils`, `BrainTopicReviewStructure` | TOPIC_ID, NAME, SHORT_NAME, KIND, ACCOUNT_ID, DESCRIPTION, KEYWORDS_JSON, CALENDAR_SERIES_JSON, COLOR, STATUS, ORIGIN, SUGGEST_REASON, MERGE_CANDIDATE_ID, LAST_ACTIVITY_AT, CREATED_AT, UPDATED_AT |
| `BRAIN_TOPIC_NOTE` | 252 | Topic notes | `BrainTopicUtils` | NOTE_ID, TOPIC_ID, KIND, TEXT, RESOLUTION, STATE, ORIGIN, SOURCE_REF, CREATED_AT, UPDATED_AT |
| `BRAIN_TOPIC_PERSON` | 264 | Topic membership | `BrainTopicUtils` | TOPIC_ID, PERSON_ID, STATE, ORIGIN, ROLE_LABEL, ENGAGEMENT, REASON, CHANGED_BY, CHANGED_AT, IS_VIP |
| `BRAIN_TOPIC_ROOM` | 278 | Topic to chat room | `BrainTopicRoomUtils` | ROOM_ID, TOPIC_ID, STATE, ORIGIN, CHANGED_AT |
| `BRAIN_TOPIC_FOLDER` | 286 | Topic to mail folder | | TOPIC_ID, FOLDER_ID, ORIGIN, CREATED_AT |
| `BRAIN_TOPIC_FILE` | 294 | Topic to OneDrive/Teams file | `BrainTopicFiles` | TOPIC_ID, DRIVE_ID, ITEM_ID, NAME, WEB_URL, SOURCE, CREATED_AT |
| `BRAIN_OWN_MAIL` | 306 | Owner's sent mail markers | `BrainResetUtils` | MESSAGE_KEY, KIND, SENT_AT |
| `BRAIN_MAIL_FOLDER` | 312 | Mail folder tree | `BrainMailFolders` | FOLDER_ID, PARENT_ID, NAME, PATH, KIND, TOTAL, ROLE, UPDATED_AT |
| `BRAIN_THREAD` | 327 | Mail/Teams threads | `BrainThreadClassifier` | THREAD_ID, THREAD_KEY, SOURCE, SUBJECT, MUTED, AUTOMATED, AUTOMATED_OVERRIDE, ROOM_ID, GOAL, SUMMARY, SUMMARY_REF, SUMMARY_AT, MESSAGE_COUNT, LAST_MESSAGE_AT, CREATED_AT, WORK_REF, SORT_FAILS |
| `BRAIN_THREAD_TOPIC` | 352 | Thread filed into topic | `BrainTopicChangeUtils` | THREAD_ID, TOPIC_ID, SOURCE, CONFIDENCE, IS_PRIMARY, SIGNALS_JSON, CLASSIFIER_VERSION, CHANGED_BY, CHANGED_AT |
| `BRAIN_THREAD_TOPIC_REJECTION` | 364 | Rejected filings | `BrainTopicChangeUtils` | THREAD_ID, TOPIC_ID, CHANGED_BY, CHANGED_AT |
| `BRAIN_THREAD_PARTICIPANT` | 370 | Thread participants | `BrainThreadClassifier` | THREAD_ID, PERSON_ID, ROLES_JSON, INCLUDED, EXCLUDED_BY, EXCLUDED_RULE_ID, EXCLUDED_AT, HIDDEN_COUNT, FIRST_SEEN_AT, LAST_SEEN_AT |
| `BRAIN_THREAD_ALIAS` | 384 | Alternate thread keys | | THREAD_KEY, THREAD_ID, CREATED_AT |
| `BRAIN_THREAD_ROOM` | 391 | Thread to room | `BrainThreadRoomUtils` | ROOM_ID, THREAD_ID, STATE, ORIGIN, SEEN_REF, SEEN_AT, CHANGED_AT |
| `BRAIN_MESSAGE` | 401 | Message metadata and filing decision | `BrainTopicBodySearch`, `BrainMailImport` | MESSAGE_KEY, THREAD_ID, GRAPH_ID, SENDER_PERSON_ID, FOLDER, RECEIVED_AT, DECISION, RULE_ID, CLASSIFIED_AT, CLASSIFIER_VERSION, TO_ME, BULK, MEETING, AUTO, CATEGORIES_JSON, FLAGGED, IMPORTANCE, ATTACHMENTS, SYNC_PENDING |
| `BRAIN_RULE` | 431 | Owner rules | | RULE_ID, KIND, VALUE, TOPIC_ID, PERSON_ID, CHANNEL, NOTE, CREATED_BY, CREATED_AT, DISABLED_AT |
| `BRAIN_REVIEW` | 443 | Items for the owner to review | | REVIEW_ID, KIND, REF_TYPE, REF_ID, DETAIL_JSON, STATUS, CREATED_AT, RESOLVED_AT, RESOLVED_BY, RESOLUTION_JSON |
| `BRAIN_CHANGE` | 455 | Change log of graph edits | | CHANGE_ID, ENTITY_TYPE, ENTITY_ID, FIELD, OLD_VALUE, NEW_VALUE, ACTOR, AT, SNAPSHOT_JSON |
| `BRAIN_MEMORY` | 470 | Learned memories | `BrainTopicChangeUtils` | MEMORY_ID, KIND, TEXT, STATE, ORIGIN, CONFIRMED, PINNED, REPLACES_ID, EXPIRES_AT, SOURCE_KIND, SOURCE_THREAD_ID, SOURCE_ROOM_ID, SOURCE_REF, SOURCE_PERSON_ID, SOURCE_LABEL, CREATED_AT, UPDATED_AT, CONFIRMED_AT |
| `BRAIN_MEMORY_LINK` | 495 | Memory references | | MEMORY_ID, REF_TYPE, REF_ID, CREATED_AT |
| `BRAIN_MEMORY_SCAN` | 502 | Memory extraction progress per room | | ROOM_ID, THREAD_ID, LAST_MESSAGE_ID, STATUS, ERROR, SCANNED_AT |
| `WORK_ITEM` | 512 | Work inbox items | `WorkItemUtils`, `BrainMailImport` | ITEM_ID, THREAD_ID, SOURCE, SOURCE_REF, ACTOR_TYPE, ACTOR_ID, ACTOR_NAME, TITLE, KIND, ASK_TYPE, ORIGIN, PRIORITY, SCORE, REASONS_JSON, DUE_AT, RECEIVED_AT, PROCESSED_AT, STATUS, CLOSED_REASON, CLOSED_RULE_ID, SNOOZE_UNTIL, ROOM_ID, ASSIGNEE_PERSON_ID, LINK_TOPIC_ID, CLASSIFIER_VERSION, SIGNALS_JSON, DEDUPE_KEY, SUGGESTED, CLOSED_AT, CREATED_AT, UPDATED_AT |
| `WORK_ITEM_HISTORY` | 547 | Item change history | | HISTORY_ID, ITEM_ID, CHANGED_BY, CHANGED_AT, FIELD, OLD_VALUE, NEW_VALUE, REASON, CHANGE_ID |
| `WORK_OPEN_ROOM` | 560 | Rooms opened per thread | `WorkRoomUtils` | THREAD_ID, ROOM_ID, OPENED_AT, LAST_ACTIVE_AT, PINNED |
| `WORK_THREAD_STEP` | 568 | Next steps on a thread | `WorkTaskUtils`, `WorkReconcile` | STEP_ID, THREAD_ID, TEXT, KIND, STATUS, STEP_OWNER_ID, DUE_AT, ITEM_ID, LINK_TOPIC_ID, ORIGIN, EDITED, OWNER_SET_AT, CREATED_AT, UPDATED_AT, TASK_ID, CLOSED_BY, STALE_AT, NOTE |
| `WORK_TASK` | 594 | Tasks grouping steps | `WorkTaskUtils` | TASK_ID, KIND, TITLE, DESCRIPTION, STATUS, ONGOING, NEXT_STEP, WAITING_ON_PERSON_ID, PERSON_ID, DUE_AT, PRIORITY, ORIGIN, STATE, CREATED_AT, UPDATED_AT, CLOSED_AT, SORT_ORDER, ROOM_ID |
| `WORK_TASK_TOPIC` / `WORK_TASK_THREAD` / `WORK_TASK_ROOM` | 620 / 627 / 635 | Task links | `WorkTaskUtils` | TASK_ID with TOPIC_ID and IS_PRIMARY; THREAD_ID, ORIGIN and STATE; or ROOM_ID; plus CREATED_AT |
| `WORK_TASK_UPDATE` | 641 | Task progress updates | | UPDATE_ID, TASK_ID, KIND, TEXT, THREAD_ID, SOURCE_REF, MESSAGE_AT, ORIGIN, STATE, CREATED_AT |
| `WORK_CANDIDATE` | 654 | Model-extracted asks | `WorkPipeline` | CANDIDATE_ID, THREAD_ID, MESSAGE_REF, MESSAGE_AT, KIND, TEXT, QUOTE, DUE_AT, ASSIGNEE, ASKED_BY, ADDRESSING_JSON, TOPIC_ID, RESULT, RESULT_REF, DROP_REASON, EXTRACTED_AT, RECONCILED_AT |
| `WORK_STEP_EVIDENCE` | 675 | Evidence that a candidate supports a step | | STEP_ID, CANDIDATE_ID, THREAD_ID, MESSAGE_REF, ROLE, CREATED_AT |
| `WORK_THREAD_FACT` | 684 | Facts per thread | `WorkThreadInsights` | FACT_ID, THREAD_ID, TEXT, FROM_LABEL, STATUS, SOURCE_PERSON_ID, CREATED_AT, UPDATED_AT |

### 5.9 Table counts

| Database | Tables |
| --- | --- |
| security | 48 (44 declared individually plus 4 `*METAKEYS` tables from a loop) |
| LocalMasterDatabase | 9 (8 in the OWL plus `XRAYCONFIGS`) |
| scheduler | 21 (11 Quartz, 4 SEMOSS jobs, 6 automation) |
| ModelInferenceLogsDatabase | 10 |
| AuditLogs | 2 |
| UserTrackingDatabase | 9 (8 in the OWL plus `USER_AUDIT_CHAIN_STATE`) |
| PromptDatabase | 3 |
| Notification | 2 |
| themes | 2 |
| Collaboration | 47 (42 declared individually plus 5 routine tables from a loop) |
| **Total, system DBs** | **153** |
| Per project `insights_database` | 4 |
| Per PGVector index | 2 |

## 6. Other persistent stores

### 6.1 SEMOSS home layout (`BaseFolder`; `/opt/semosshome` in images)

Folder names are constants in `bastion-engine/src/prerna/util/Constants.java:372-392`. The watchers that load each folder are configured in `bastion-engine/RDF_Map.prop:15-59`.

| Path | Contents | Persist? |
| --- | --- | --- |
| `db/` | System DB smss and H2 files; each database engine's `<name>__<id>.smss` and `<name>__<id>/` folder (OWL file, H2/SQLite data for uploaded databases, insight images) | Yes. Critical even when the system DBs are external, because database engine smss files and their deletion on boot depend on it (see 7.3). |
| `project/` | `<name>__<id>.smss` per project and a `<name>__<id>/` folder holding `insights_database.mv.db`, `app_root/version/assets/` (app code and assets), `.mosfet` insight recipes and the portal build. The repo seeds 42 `platform__*` system projects (42 smss files, 36 folders, in `bastion-engine/project/`). | Yes |
| `model/`, `vector/`, `storage/`, `function/`, `guardrail/`, `venv/` | One smss per engine and an engine folder. For vectors: `vector/<name>__<id>/schema/<indexClass>/documents/` (source files), the index files (for example FAISS) and `py/` (`engine/impl/vector/AbstractVectorDatabaseEngine.java:94-205`). A guardrail's `pipeline.json`. A venv's Python environment. | Yes |
| `user/` | Per-user asset projects (`user/<name>__<id>/app_root/...`), linked through security `ASSETENGINE` (`util/AssetUtility.java:379-409`; `auth/utils/UserAssetUtils.java:95-132`) | Yes |
| `room/` | Per-room working files for agents and attachments (`Constants.ROOM_FOLDER`; synced as `semoss-room` in cluster mode, `cluster/util/clients/CentralCloudStorage.java:1870-1884`) | Yes, if agents or attachments are used |
| `InsightCache/` (`INSIGHT_CACHE_DIR`, `CSV_INSIGHT_CACHE_FOLDER CSV_Insights`) | Cached insight results and frame exports (`ds/py/PandasFrame.java:216,1080-1140`; `auth/User.java:581-775`) | No (rebuildable cache) |
| `RDF_Map.prop`, `social.properties`, `quartz.properties`, `log4j2.xml` | Runtime configuration | From the image or mounted config |
| `$CATALINA_BASE/logs/semossLog.log` (rolling daily and at 250 MB, up to 1000 files) | File log (`log4j2.xml:14-28`) | Optional |
| `py/`, `R/`, `js/node_env/`, `config/`, `emailTemplates/` | Runtime code and assets shipped with the engine | Image |

The `semoss-with-postgres.yml` compose example persists `db`, `project`, `model`, `vector`, `storage`, `function` and `guardrail` as named volumes (`docker-compose-examples/semoss-with-postgres.yml:107-114`). `user/` and `room/` are not mounted there.

> Unverified: whether that omission loses user assets and room files on container recreation. Check the external image scripts, or test it.

### 6.2 Object storage (cluster mode)

With `SEMOSS_IS_CLUSTER`, `CentralCloudStorage` pushes and pulls engine, project, user and room folders to S3-compatible or cloud storage (MinIO in the examples). The containers or buckets are `semoss-db`, `semoss-storage`, `semoss-model`, `semoss-vector`, `semoss-function`, `semoss-guardrail`, `semoss-venv`, `semoss-project`, `semoss-user`, `semoss-room`, plus `*imagecontainer` buckets for images (`cluster/util/clients/CentralCloudStorage.java:81-118`; `bastion-engine/docs/cloud_and_cluster/central_cloud_storage.md`).

System database tables are not in object storage. In a cluster they must be in a shared RDBMS.

### 6.3 Redis and ZooKeeper

- **Asset change notifications:** `RedisClusterSynchronizer` or `ZKClusterSynchronizer`, selected by `SEMOSS_IS_CLUSTER_REDIS` or `SEMOSS_IS_CLUSTER_ZK`. They carry coordination messages only, never asset content (`docs/cloud_and_cluster/cluster_synchronization.md`).
- **Room transcript hot copy:** `RoomMessageStore` and `RoomMessageRedisClient`. It is disposable, with a sliding TTL of `ROOM_MESSAGE_REDIS_TTL_HOURS` (default 1). The durable copy is `ROOM.MESSAGES`.
- **Per-room agent turn lease:** `ClusterRoomTurnLock` (prefix `agent-room:`), TTL `AGENT_RUN_ACTIVE_TTL_MS`.
- **Model usage counters:** `RedisModelUsageCounterStore`, key prefix `{semoss-model-usage}|`. Counters are seeded from `MESSAGE` when missing (`engine/impl/model/usage/RedisModelUsageCounterStore.java:71,319`). Without Redis, `LocalModelUsageCounterStore` keeps them in memory.
- Redis connection keys are `REDIS_ENABLED`, `REDIS_HOST`, `REDIS_PORT`, sentinel and cluster options (`RDF_Map.prop`, Redis block). Nothing in Redis needs backing up.

### 6.4 Frames and in-memory state

Insight frames are in-memory or temporary engines: H2 or SQLite grids (`DEFAULT_GRID_TYPE H2_DB`, `RDF_Map.prop:141`), Pandas frames in the Python worker, and R frames. They live for the length of a user session or insight. Saved insights persist only their recipe (Pixel), in security `INSIGHT.RECIPE`, the project insights DB and `.mosfet` files, and they are re-executed on load. Agent event buffers are process-local and not durable (`cluster_synchronization.md`).

## 7. Data lifecycle

### 7.1 Creation at startup

1. `DBLoader.contextInitialized` loads `RDF_Map.prop`, then runs the smss watchers (`bastion-server/src/prerna/web/conf/DBLoader.java:175-200,365-400`).
2. `SMSSWebWatcher.init()` loads LocalMaster, then security, then the optional system DBs. Each loader refreshes its OWL, syncs tables, columns and indexes, and runs data migrations and seeds (sections 1.1 and 2).
3. Security runs further one-off backfills, among them `updateUserTypeEnum()` (`AbstractSecurityUtils.java:194`) and Bastion's `PlatformRoleMigration`, which sets existing users to `BUILDER` once when `SMSS_USER.ROLE` is first added (`auth/utils/PlatformRoleMigration.java:45`).
4. The scheduler starts Quartz. Automation runs that were in progress are marked interrupted.
5. The startup checks run. `ExpiredAccessRemoval.startSchedule()` begins a per-minute sweep (`DBLoader.java:328`).
6. All other engines and projects are cataloged lazily.

### 7.2 Retention and cleanup jobs found

| Job | What it removes | Evidence |
| --- | --- | --- |
| `ExpiredAccessRemoval` (every server, every minute, randomized start) | Grants and custom group memberships whose `ENDDATE` has passed, across `ENGINEPERMISSION`, `GROUPENGINEPERMISSION`, `PROJECTENGINEPERMISSION`, `PROJECTPERMISSION`, `GROUPPROJECTPERMISSION`, `USERINSIGHTPERMISSION`, `GROUPINSIGHTPERMISSION` and `CUSTOMGROUPASSIGNMENT`, together with each grant's usage limit. Every removal is audited with SEMOSS as the actor. | `bastion-engine/src/prerna/auth/utils/ExpiredAccessRemoval.java:30-74` (upstream after v6, commit `ba61f454a`) |
| Boot-time orphan removal (single node only) | Security and LocalMaster rows for database engines, other engines and projects whose smss is missing on disk | `SMSSWebWatcher.java:338-355`, `SMSSNoInitEngineWatcher.java:163-174`, `ProjectWatcher.java:183-196`; the cascade is in `SecurityEngineUtils.deleteEngine` (`SecurityEngineUtils.java:1142-1148`) |
| Room delete | Soft delete only (`ROOM.IS_ACTIVE=false`) | `ModelInferenceLogsUtils.java:1334` |
| Workspace delete | Hard delete of `WORKSPACE` and `WORKSPACE_RESOURCE` rows | `ModelInferenceLogsUtils.java:2814-2817` |
| Collaboration reset | Deletes an owner's Brain data | `collaboration/BrainResetUtils` |
| Redis | TTL expiry on room projections and leases | section 6.3 |

**No retention found** for `AUDIT_LOGS`, `SERVER_LOGS`, `MESSAGE`, `ROOM` (soft-deleted rows stay), `AGENT_RUN*`, `GUARDRAIL_HIT`, `USER_TRACKING`, `QUERY_TRACKING`, `USER_AUDIT_EVENTS`, `NOTIFICATION_EVENT` or `SMSS_AUDIT_TRAIL`. `AUTOMATION_SAVED_RESULTS.RETAIN_UNTIL` is written (`AutomationRunStore.java:1359`), but I found no purge that reads it. `SERVER_LOGS` receives every `prerna` INFO line (`log4j2.xml:47-58`), so it is the fastest-growing table.

> Unverified: whether a purge exists in reactors not searched. Confirm with a search for `RETAIN_UNTIL <` or `DELETE FROM AUDIT_LOGS`.

### 7.3 What must persist in containers and cloud

- **System databases.** Either the H2 files on the `db` volume or external PostgreSQL/RDS. In a cluster they must be external and shared, because H2 files cannot be shared between nodes.
- **Notification and Collaboration.** These have no env-var path to an external database, so in the Bastion dev setup they stay in H2 on the `db` volume.
- **The `db/` volume, even with external system DBs.** It holds every database engine's smss and folder. If smss files are missing at boot on a single node, the server deletes those engines' security rows and permissions (section 7.2). Mounting an empty `db/` against a populated external security DB destroys data.
- **Project, engine and user folders.** `project/`, `model/`, `vector/`, `storage/`, `function/`, `guardrail/`, `venv/`, `user/`, `room/` (volumes or EFS), or object storage in cluster mode.
- **Not needed:** `InsightCache/`, Redis, and the Tomcat log files (except for forensics).

### 7.4 Backup considerations

- **H2.** Copy `*.mv.db` only with the server stopped, or use H2 `BACKUP TO` or `SCRIPT` online. The embedded TCP server permits this, but I did not verify a procedure.
- **H2 versions.** The 6.0.0 image moved to H2 2.4.240. It cannot read H2 1.x files, and 1.4.200 cannot read files that 2.x wrote. Restoring across that boundary needs an export and import (`bastion-support/docs/reference/DEPLOYING_BASTION_DEV.md:289-303`).
- **PostgreSQL.** The dev server uses `pg_dumpall` plus tars of each `semoss_*` volume and an EBS snapshot (`DEPLOYING_BASTION_DEV.md:172`).
- **Restore order.** Back up the security DB and `db/` together, then restore both, so the smss set matches the security rows (see 7.3).
- **Schema upgrades are one-way.** Startup migrations are additive, and rolling back the image does not undo new columns or tables. Restore the backups to roll back (`DEPLOYING_BASTION_DEV.md:172`).

## 8. Bastion-specific schema changes

The comparison is `git diff dc3976e3..HEAD` (upstream `v6.0.0` against GitLab `dev` at the analysis date), with schema changes extracted by parsing old and new creators. Since 2026-11-17, `dev` also includes 67 unreleased upstream engine commits (`BASTION_CHANGES_VS_V6.md:15`). I told the two apart by commit style: upstream commits carry GitHub PR numbers `(#NNNN)`, while Bastion commits have none and appear in GitLab merge requests.

| Change | Database / table | Origin | Evidence |
| --- | --- | --- | --- |
| Added `ROLE V(255)` to `SMSS_USER` and `SMSS_GROUP`; new table `CAPABILITYOVERRIDE`; capability resolution | security | **Bastion** | commit `2350b91ef` "feat(access): store roles and overrides and resolve a user's capabilities"; `PlatformRole.java` (`448cc9119`), `PlatformAccessUtils.java` |
| One-time backfill: existing users become `BUILDER` when `ROLE` is first added | security | **Bastion** | `0af8f5fc9`, `PlatformRoleMigration.java:45`; follow-ups `b9b69ec81`, `448b71ea6` |
| Overrides carried over or cleared when users or groups are deleted or renamed; admin API for roles and overrides; publisher flag retired | security | **Bastion** | `4dff29189`, `ef990081f` |
| `overview_layout` project metakey (Enterprise Usage layout) registered | security `PROJECTMETAKEYS` / `PROJECTMETA` | **Bastion** | `bf7a45ed9`; `BASTION_CHANGES_VS_V6.md:199,235` |
| Enterprise Usage reports read `AUDIT_LOGS` (summary stats, token usage per model per bucket, H2 2.x `DAY` alias fix) | AuditLogs (query only) | **Bastion** | `AuditLogsDbUtils.java` (`62b4c219f`, `444171502`); `BASTION_CHANGES_VS_V6.md:170,200` |
| New table `PROJECTENGINEPERMISSION`; `ENGINE.TOOL_APP` dropped | security | upstream dev | `432e50ceb (#3323)` |
| `TOKEN` table removed from the schema | security | upstream dev | `c09622b32 (#3297)` |
| Quartz `PRIORITY` and `INT_PROP_*` changed from BOOLEAN to INT, with a repair step | scheduler | upstream dev | `d1fceb338 (#3289)`, `SchedulerDatabaseUtility.repairQuartzIntegerColumns` |
| `ExpiredAccessRemoval` sweep | security (data) | upstream dev | `ba61f454a (#3324)` |
| New Collaboration tables `BRAIN_TOPIC_FILE`, `BRAIN_OWN_MAIL`, `WORK_TASK*`, `WORK_CANDIDATE`, `WORK_STEP_EVIDENCE`, plus new columns on `BRAIN_PROFILE`, `BRAIN_SETTINGS`, `BRAIN_THREAD`, `WORK_THREAD_STEP` | Collaboration | upstream dev | `476b4d5d2 (#3245)` through `92ac31107 (#3329)` |

**Conclusions:**
- The data model is overwhelmingly unchanged upstream SEMOSS. The Collaboration database already existed in `v6.0.0`, so it is upstream, not Bastion-only.
- Bastion's own schema footprint is the platform roles and capabilities model (two columns, one table and one backfill) and one project metakey.
- `BASTION_CHANGES_VS_V6.md` was compared on 2026-11-11 and does not yet list the role and capability schema changes from 2026-11-12/13. Record this in the gaps document.
- `DOCUMENT_METADATA.md` covers Markdown front matter (`agent_readable`, `precision`, `status`), not database metadata. It contains nothing about the data model.
- `SEMOSS_ACCESS_CONTROL.md` describes the permission semantics behind the `*PERMISSION` tables and the GLOBAL/DISCOVERABLE flags. Its Bastion differences are rules enforced in code, not schema changes.

## 9. Additional significant topics

- **Startup gate.** The server marks startup failed when any enabled system DB fails to load (`DBLoader.java:190-260`). Turning on a flag such as `NOTIFICATION_DATABASE_ENABLED` without its smss fails startup, which is why `deploy-bastion-dev.sh` seeds the smss first.
- **Embedded H2 TCP servers.** Each `H2EmbeddedServerEngine` opens a TCP port with `-tcpAllowOthers` (`H2EmbeddedServerEngine.java:82-85`). Container networks should not expose these ports.
- **Clustered scheduler.** Quartz clustering is off unless `SEMOSS_SCHEDULER_IS_CLUSTER=true` (`ClusterUtil.java:105-110`). Several nodes sharing a scheduler DB without this flag could fire jobs twice. `ExpiredAccessRemoval` is designed to run on every node.
- **Cross-database implicit keys.** Many links cross database boundaries and are never enforced. Examples: Collaboration `ROOM_ID` to ModelInferenceLogs `ROOM`; `AUTOMATION_NODE_OUTPUTS.AGENT_RUN_ID` to `AGENT_RUN`; `MESSAGE.MODEL_ID` and `GUARDRAIL_HIT.ENGINE_ID` to security `ENGINE`; `OWNER_ID`/`USER_ID` to security `SMSS_USER`. Deleting an engine or project does not cascade into those databases.
- **Two `ENGINE` and two `INSIGHTMETA` tables.** security `ENGINE` (registry) differs from LocalMaster `ENGINE` (catalog); security `INSIGHTMETA` differs from each project's `INSIGHTMETA`.
- **Sensitive data at rest.** These tables hold sensitive data: `SMSS_USER` (password hashes), `SMSS_USER_ACCESS_KEYS` (hashed secrets), the connector client secrets and OAuth tokens (encryption not found), `AUDIT_LOGS.REQUEST`/`RESPONSE` (full prompts and responses), `EMAIL_TRACKING.BODY`, `MESSAGE.MESSAGE_DATA` and `ROOM.MESSAGES`. Backups and external RDS instances need encryption at rest.
- **Dialect.** Schemas work on H2, PostgreSQL and others through `AbstractSqlQueryUtil`. The examples show only H2 and PostgreSQL. Mixed-case columns (`description`, `errorMessage`) and the H2 `VARCHAR ARRAY` type in the project insights DB (`InsightsRDBMSUtils.java` QUESTION_ID types) are portability edge cases.

## 10. Open questions (tracked in 17-gaps-risks-open-questions.md)

1. > Unverified: the mapping from `CUSTOM_*` env vars to smss lives in the external `semoss-artifacts` scripts (`start.sh`, `runCS.sh`). Is there a supported way to point `Notification` and `Collaboration` at PostgreSQL other than editing their smss?
2. > Unverified: are connector `CLIENTSECRET`, `PRIVATE_KEY`, `WEBHOOK_SECRET`, `ACCESS_TOKEN` and `REFRESH_TOKEN` encrypted before they are stored? No encryption call was found.
3. There is no retention or purge for logs, inference messages, rooms or analytics, and `RETAIN_UNTIL` is never enforced. What retention policy does Bastion need, for example for `SERVER_LOGS` growth?
4. Single-node boot deletes the security rows of engines and projects whose smss files are missing. This risk applies to any deployment with external system DBs; document it in operations and consider guarding it.
5. `user/` and `room/` are not mounted in the PostgreSQL compose example. Are they persisted in Bastion's dev and AWS deployments?
6. Schema bugs to report upstream: the `INSIGHTFRAMES` indexes created on `INSIGHTMETA` (`AbstractSecurityUtils.java:2010-2014`); the unreachable `ROOM_ID`/`MODEL_ID` backfill (`ModelInferenceLogsUtils.java:140-176`); the stale `WORKSPACEENGINE` relation (`SecurityOwlCreator.java:571`); the legacy `TOKEN` table is never dropped.
7. `USER_TRACKING_ENABLED` defaults to `false`, which disables the hash-chained admin audit trail (`USER_AUDIT_EVENTS`). Should Bastion enable it by default for compliance?
8. `BASTION_CHANGES_VS_V6.md` is missing the 2026-11-12/13 roles and capabilities schema changes.
9. There is no schema version table, so a restore after an upgrade must restore data. A rollback cannot be scripted.
10. Legacy `db/Default/` and `db/SMSS/form_builder_engine*` are unused sample artifacts and could be removed from the image.
