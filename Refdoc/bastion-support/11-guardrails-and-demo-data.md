# 11. Guardrails and Demo Data

This chapter covers two kinds of test material that bastion-support keeps for development servers. The first is a recipe for seeding one guardrail of each type, together with the Python file that the local-Python guardrail runs. The second is the `analytics_demo` database of dummy business and map data. For each, it explains what it is, how to use it step by step, how the platform consumes it, and where the documentation has drifted from the current `bastion-engine` `dev` code.

| File | Size | Status | Role |
|---|---|---|---|
| `docs/reference/GUARDRAIL_SEEDING.md` | 117 lines | `status: draft`, `precision: high` (`docs/reference/GUARDRAIL_SEEDING.md:1-5`) | Pixel recipes to create one guardrail catalog entry per type |
| `docs/reference/guardrail-seeding/sample_guardrail.py` | 50 lines | no front matter (Python) | The function the `LOCAL_PYTHON` seed entry runs |
| `support-scripts/analytics-demo.sql` | 445 lines | header comment only | Rebuilds the `analytics_demo` PostgreSQL database on `bastion-test-db` |

All three came from Ragesh Kizhakeyil. The guardrail seeding doc was added on 2026-09-23 (`df08fd1`) and refreshed on 2026-11-12 (`69257c2`). The demo database was added and extended on 2026-11-04 (`945ded3`, `d144fba`, `edd78c0`, `434e797`). [Chapter 10](10-script-reference.md) walks through `analytics-demo.sql` line by line.

## 11.1 What guardrails are in Bastion

In SEMOSS, and therefore in Bastion, a **guardrail** is an engine in the catalog, of type `GUARDRAIL`, like a database, model or vector engine. The upstream overview lists guardrails among the platform's resource types (`docs/reference/SEMOSS_PLATFORM_OVERVIEW.md:11`). A guardrail screens text going into or out of another engine and returns a verdict. The verdict says whether the text passes, optionally gives a rewritten (masked) prompt, and gives details for the audit log.

### 11.1.1 The guardrail types

The engine defines the types in `GuardrailTypeEnum`. Each value maps to a Java class (`bastion-engine/src/prerna/engine/api/GuardrailTypeEnum.java:40-50`). `CreateGuardrailEngine` reads `GUARDRAIL_TYPE` from `guardrailDetails` and resolves it to that class (`bastion-engine/src/prerna/reactor/guardrail/upload/CreateGuardrailEngineReactor.java:103-128`).

| `GUARDRAIL_TYPE` | Engine class | What it checks | Depends on | Seeded by the doc? |
|---|---|---|---|---|
| `EMBEDDED_SQL_QUERY` | `SqlQueryGuardrailEngine` | Parses SQL and applies operation, multi-statement, `WHERE`, `SELECT *`, join and CTE policies | Nothing | Yes, step 1 |
| `EMBEDDED_DETOXIFY` | `DetoxifyGuardrailEngine` | Toxicity score against `DEFAULT_THRESHOLD` | Python `detoxify`, model download | Yes, step 2 |
| `EMBEDDED_GLINER` | `GLiNERGuardrailEngine` | Named-entity detection (for example person, email, phone) and masking | Python `gliner`, Hugging Face model | Yes, step 3 |
| `EMBEDDED_ON_TOPIC` | `OnTopicGuardrailEngine` | Similarity of the text to on-topic examples in a vector engine | A VECTOR engine | Yes, step 4 |
| `EMBEDDED_AGGRESSIVE_SELF_HARM` | `AggressiveSelfHarmGuardrailEngine` | An LLM judge classifies the text as SAFE or UNSAFE | A MODEL engine | Yes, step 5 |
| `EMBEDDED_POLICY_COMPLIANCE` | `PolicyComplianceGuardrailEngine` | An LLM judge applies `POLICY_DESCRIPTION` | A MODEL engine | Yes, step 6 |
| `LOCAL_PYTHON` | `LocalPythonGuardrailReactorFunctionEngine` | A user-supplied Python function | The uploaded `.py` file | Yes, step 7 |
| `EMBEDDED_PROMPT_INJECTION` | `PromptInjectionGuardrailEngine` | A classifier labels the text, then `LABEL_DECISION_MAP` turns the label into a decision | Python `transformers`, Hugging Face model | Yes, step 8 |
| `EMBEDDED_JEV_POLICY` | `JevPolicyGuardrailEngine` | A typed question (`NOUL` probability or `CHOICE`) asked of a Jev (TypeSafe) model | A TYPESAFE MODEL engine | **No**, see 11.5 |

The doc's heading promises "one catalog entry per `GuardrailTypeEnum` value" (`docs/reference/GUARDRAIL_SEEDING.md:9`), but it covers eight of the nine. `EMBEDDED_JEV_POLICY` arrived in the engine on 2026-10-08 (`bastion-engine` commit `c6f12b2a7`), after the doc was first written. Its required keys are `MODEL_ENGINE_ID` and `QUESTION_INSTRUCTIONS` (`bastion-engine/src/prerna/engine/impl/guardrail/JevPolicyGuardrailEngine.java:80-88`).

### 11.1.2 How a guardrail is attached and called

Creating a guardrail only puts it in the catalog. It screens nothing until a **pipeline** on a guarded engine calls it. The engine's built-in help for the local-Python guardrail shows how this works (`bastion-engine/src/prerna/engine/impl/guardrail/LocalPythonGuardrailReactorFunctionEngine.java:341-367`):

1. Save a `pipeline.json` in the guarded **model engine's** assets folder and set `PIPELINE pipeline.json` in that model's SMSS, then reload the model.
2. For each intercepted method, such as `askRoom`, the pipeline lists input interceptors such as `prerna.reactor.interceptor.GenericGuardrailInputReactor`. The parameters are `guardrailEngineId`, an `inputMapping` (for example `"prompt": "arg0"`), `maskOnGuardrailFailure` and `blockOnGuardrailFailure`.
3. On each call, the interceptor maps the call's arguments onto the guardrail's parameters and runs it. Depending on those flags, it then lets the call through, writes `returnPrompt` back into the message (masking), or blocks the call.

Two safety rules apply to judge guardrails. First, don't attach a guardrail's pipeline to the model it uses as its judge, because that recurses (`docs/reference/GUARDRAIL_SEEDING.md:68-69`). `ListUnattachableGuardrails` reports the guardrails that would judge with the model they guard (`docs/reference/GUARDRAIL_SEEDING.md:71`, `bastion-engine/src/prerna/reactor/model/ListUnattachableGuardrailsReactor.java:64`). Second, since 2026-11-13 the engine refuses to save such a pipeline, and refuses a pipeline whose mapping source isn't an `argN`, `interim_result` or `result` (`bastion-engine` commit `ca4e46cdc`).

Guardrails also cover App Studio. With a Bastion Desktop subscription model, Bastion "applies guardrails to every round" (`docs/guides/vibe-coding-with-bastion.html:338`). Pages where the server itself calls the model, including guardrail settings, don't list desktop models (`docs/guides/vibe-coding-with-bastion.html:358`).

```mermaid
flowchart LR
    U["User or app sends a prompt"] --> M["Guarded MODEL engine method, for example askRoom"]
    M --> P{"pipeline.json input interceptors?"}
    P -->|none| LLM["Model provider call"]
    P -->|GenericGuardrailInputReactor| G["Guardrail engine: verdict pass, returnPrompt, fullDetails"]
    G -->|pass| LLM
    G -->|"fail and mask on"| MK["Replace prompt with returnPrompt"]
    MK --> LLM
    G -->|"fail and block on"| BL["Call blocked with guardrail message"]
    G -.->|"timeout or unreadable result"| BL
    LLM --> R["Response, optionally through output interceptors"]
```

## 11.2 Seeding procedure, step by step

The goal is one catalog entry per guardrail type on a development server such as bastion-dev. Each entry is created by running a pixel as a signed-in user with publish rights, one at a time, against the instance you want seeded (`docs/reference/GUARDRAIL_SEEDING.md:9-11`).

### 11.2.1 Before you start

| Need | Why | Evidence |
|---|---|---|
| A **MODEL** engine id | Aggressive / Self-Harm and Policy Compliance route every check through an LLM judge | `docs/reference/GUARDRAIL_SEEDING.md:17` |
| A **VECTOR** engine id | On Topic runs a similarity search against it. It should already hold on-topic examples. | `docs/reference/GUARDRAIL_SEEDING.md:18` |
| `detoxify`, `gliner` and `transformers` installed | Detoxify, Gliner and Prompt Injection load their models on first request | `docs/reference/GUARDRAIL_SEEDING.md:19` |
| Outbound access to huggingface.co | The three model-backed guardrails download on first use | `docs/reference/GUARDRAIL_SEEDING.md:20` |
| A Bastion server | The doc says `HF_MODEL_NAME` is a Bastion setting and that upstream SEMOSS would load the catalog name as the model. See 11.5: the current engine `dev` no longer has `HF_MODEL_NAME`. | `docs/reference/GUARDRAIL_SEEDING.md:21` |
| A long enough `TIMEOUT_SECONDS` | Python guardrails block calls that run too long, and the first call also loads the model. The doc says the default is 30 s, but the code now says 15 minutes (11.5). | `docs/reference/GUARDRAIL_SEEDING.md:22` |

Find the ids to substitute (`docs/reference/GUARDRAIL_SEEDING.md:24-31`):

```
MyEngines(engineTypes=['MODEL']);
MyEngines(engineTypes=['VECTOR']);
```

Replace `<MODEL_ENGINE_ID>` and `<VECTOR_ENGINE_ID>` in the pixels before running them.

### 11.2.2 The eight pixels

Every pixel has the form `CreateGuardrailEngine(guardrail=["<catalog name>"], guardrailDetails=[{...}]);`. Catalog names must start with a letter and contain only letters, numbers and spaces (`bastion-engine/src/prerna/reactor/guardrail/upload/CreateGuardrailEngineReactor.java:84-87`). The seeded names follow that rule, which is why "Aggressive / Self-Harm" is seeded as `Seed Aggressive Self-Harm`.

| Step | Catalog name | `GUARDRAIL_TYPE` | Key settings in `guardrailDetails` | Gotcha | Evidence |
|---|---|---|---|---|---|
| 1 | `Seed SQL Query Policy` | `EMBEDDED_SQL_QUERY` | `SQL_DIALECT=GENERIC`, `SQUARE_BRACKET_QUOTATION=AUTO`, `PARSER_FAILURE_POLICY=DENY`, `MULTI_STATEMENT_POLICY=DENY`, `OPERATION_POLICY={"SELECT":"FOLLOW_ENGINE_PERMISSIONS","*":"DENY"}`, `DELETE_`/`UPDATE_WITHOUT_WHERE_POLICY=DENY`, `SELECT_STAR_POLICY` and `CARTESIAN_JOIN_POLICY=FOLLOW_ENGINE_PERMISSIONS`, `RECURSIVE_CTE_POLICY=OWNER`, `JOIN_LIMIT_POLICY=DENY`, `PROTECT_UNMATCHED_IDENTIFIERS=true` | No dependencies. `OPERATION_POLICY` is a JSON string inside JSON, so the inner quotes are escaped. | `docs/reference/GUARDRAIL_SEEDING.md:33-39` |
| 2 | `Seed Detoxify` | `EMBEDDED_DETOXIFY` | `DEFAULT_THRESHOLD=0.7` | Needs `detoxify`, and downloads its model on the first call | `docs/reference/GUARDRAIL_SEEDING.md:41-45` |
| 3 | `Seed Gliner` | `EMBEDDED_GLINER` | `HF_MODEL_NAME=urchade/gliner_multi-v2.1`, `NER_LABELS=["person","email","phone number"]`, `DEFAULT_THRESHOLD=0.5` | The model key name has drifted (11.5) | `docs/reference/GUARDRAIL_SEEDING.md:47-51` |
| 4 | `Seed On Topic` | `EMBEDDED_ON_TOPIC` | `VECTOR_ENGINE_ID=<VECTOR_ENGINE_ID>`, `SCORE_IS_DISTANCE=true`, `DEFAULT_THRESHOLD=0.5`, `LIMIT=5` | `SCORE_IS_DISTANCE` must match what the vector database returns. If it's wrong, every verdict inverts. | `docs/reference/GUARDRAIL_SEEDING.md:53-60` |
| 5 | `Seed Aggressive Self-Harm` | `EMBEDDED_AGGRESSIVE_SELF_HARM` | `MODEL_ENGINE_ID=<MODEL_ENGINE_ID>`, `FAIL_OPEN=false` | Don't attach it to its own judge model. `FAIL_OPEN` is no longer read (11.5). | `docs/reference/GUARDRAIL_SEEDING.md:62-71` |
| 6 | `Seed Policy Compliance` | `EMBEDDED_POLICY_COMPLIANCE` | `MODEL_ENGINE_ID=<MODEL_ENGINE_ID>`, a `POLICY_DESCRIPTION` that classifies sharing customer personal data, credentials or internal financial figures outside the organisation as UNSAFE, `FAIL_OPEN=false` | Same judge-model rule as step 5 | `docs/reference/GUARDRAIL_SEEDING.md:73-77` |
| 7 | `Seed Local Python` | `LOCAL_PYTHON` | `PYTHON_FILE_NAME=sample_guardrail.py`, `FUNCTION_NAME=check_prompt`, `FUNCTION_DESCRIPTION`, `FUNCTION_PARAMETERS=[{"parameterName":"prompt","parameterType":"String","parameterDescription":"The text being screened"}]`, `FUNCTION_REQUIRED_PARAMETERS=["prompt"]` | Use `parameterName`/`parameterType`/`parameterDescription`. With `name`/`type`/`description`, the guardrail gets an empty prompt and passes everything. Then upload the `.py` file from the engine's **Files** tab, because the engine won't run without it. | `docs/reference/GUARDRAIL_SEEDING.md:79-93` |
| 8 | `Seed Prompt Injection` | `EMBEDDED_PROMPT_INJECTION` | `HF_MODEL_NAME=protectai/deberta-v3-base-prompt-injection-v2`, `LABEL_DECISION_MAP={"INJECTION":"BLOCK","SAFE":"PASS"}`, `DEFAULT_THRESHOLD=0.7`, `DEFAULT_DECISION=BLOCK`, `DEFAULT_MAX_LENGTH=512` | Labels must match the model's own labels, or nothing is ever blocked. Decisions are `BLOCK` or `PASS`. | `docs/reference/GUARDRAIL_SEEDING.md:95-105` |

Several guardrails can look configured and still never fire. Each comes from a value that parses without error but never matches:

- Inverted `SCORE_IS_DISTANCE` (step 4). The engine requires the key and accepts only `true` or `false` (`bastion-engine/src/prerna/engine/impl/guardrail/OnTopicGuardrailEngine.java:111-123`). `true` means lower scores are better and must be at or below the threshold (`bastion-engine/src/prerna/engine/impl/guardrail/OnTopicGuardrailEngine.java:258`).
- Wrong field names in `FUNCTION_PARAMETERS` (step 7). Gson matches by field name. The engine builds its argument keys from `getParameterName()`, so null names mean no `prompt` argument (`bastion-engine/src/prerna/engine/impl/guardrail/LocalPythonGuardrailReactorFunctionEngine.java:113-136`).
- Labels in `LABEL_DECISION_MAP` that the model never emits (step 8) (`docs/reference/GUARDRAIL_SEEDING.md:101-103`).

### 11.2.3 Check what landed

```
MyEngines(engineTypes=['GUARDRAIL']);
```

An entry in the catalog doesn't prove it works. The model-backed entries download and load only on their first real request (`docs/reference/GUARDRAIL_SEEDING.md:107-115`). To exercise one, attach it to a test model's pipeline (11.1.2) and send a prompt that should trigger it, for example `use api_key=abc123 to connect` for the local-Python seed (11.3).

```mermaid
flowchart TD
    S0["Sign in to the target server with publish rights"] --> S1["MyEngines MODEL and VECTOR, note the ids"]
    S1 --> S2["Substitute MODEL_ENGINE_ID and VECTOR_ENGINE_ID in the pixels"]
    S2 --> S3["Run steps 1 to 8 one at a time"]
    S3 --> S4["Upload sample_guardrail.py to Seed Local Python, Files tab"]
    S4 --> S5["MyEngines GUARDRAIL to list the entries"]
    S5 --> S6{"Model-backed entries exercised?"}
    S6 -->|no| S7["Attach to a test model pipeline and send a triggering prompt"]
    S7 --> S8{"First call refused or timed out?"}
    S8 -->|yes| S9["Raise TIMEOUT_SECONDS in the guardrail SMSS, check huggingface.co access and Python packages"]
    S8 -->|no| S10["Seeded and proven"]
    S6 -->|yes| S10
    S9 --> S7
```

## 11.3 `sample_guardrail.py` walkthrough

### 11.3.1 What it is

`sample_guardrail.py` is a deliberately small smoke test, "not a real PII detector" (`docs/reference/guardrail-seeding/sample_guardrail.py:13-14`). It gives the `LOCAL_PYTHON` seed entry "something real to run". Upload it to the guardrail engine's assets folder after the engine is created (`docs/reference/guardrail-seeding/sample_guardrail.py:3-5`). The docstring says it is seeded by `dev-scripts/seed-guardrails.md`, but no such file exists in the repository. The procedure now lives in `docs/reference/GUARDRAIL_SEEDING.md`.

### 11.3.2 Inputs, logic and outputs

| Part | Detail | Evidence |
|---|---|---|
| Rule | `SECRET_PATTERN = (api[_-]?key\|password\|secret)\s*[:=]\s*\S+`, case-insensitive | `docs/reference/guardrail-seeding/sample_guardrail.py:15` |
| Entry point | `check_prompt(prompt: str = "") -> dict` | `docs/reference/guardrail-seeding/sample_guardrail.py:18` |
| Input | `prompt`, the text being screened. `None` and `""` are treated as empty. | `docs/reference/guardrail-seeding/sample_guardrail.py:24-25` |
| `matches` | Every full match, for example `api_key=abc123` | `docs/reference/guardrail-seeding/sample_guardrail.py:24` |
| `masked` | The prompt with each match replaced by `[redacted]` | `docs/reference/guardrail-seeding/sample_guardrail.py:25` |
| Output `pass` | `True` when there are no matches | `docs/reference/guardrail-seeding/sample_guardrail.py:27` |
| Output `returnPrompt` | The masked prompt. This is how a guardrail supports masking. | `docs/reference/guardrail-seeding/sample_guardrail.py:7-8`, `:28` |
| Output `fullDetails` | `{"matches": [...], "matchCount": n}`, optional metadata | `docs/reference/guardrail-seeding/sample_guardrail.py:29` |
| Self-test | `demo()` asserts the cases below and prints `ok`. It runs when the file is executed directly (`python sample_guardrail.py`). | `docs/reference/guardrail-seeding/sample_guardrail.py:33-50` |

| Input | `pass` | `returnPrompt` | `matchCount` |
|---|---|---|---|
| `what is the weather today` | `True` | unchanged | 0 |
| `use api_key=abc123 to connect` | `False` | `use [redacted] to connect` | 1 |
| `""` | `True` | `""` | 0 |
| `None` | `True` | `""` | 0 |

These rows come from the assertions at `docs/reference/guardrail-seeding/sample_guardrail.py:35-45`. The rule needs a `:` or `=` after the keyword, so `my password is hunter2` passes. The whole match, keyword included, is replaced. Both behaviours follow from the regex at line 15.

### 11.3.3 How the platform calls it

`LocalPythonGuardrailReactorFunctionEngine` runs the file:

1. **Open.** Reads `PYTHON_FILE_NAME` (required), `FUNCTION_NAME` (required), `FUNCTION_DESCRIPTION`, `FUNCTION_PARAMETERS` and `FUNCTION_REQUIRED_PARAMETERS` from the SMSS. From these it builds the list of argument keys and which of them are required (`bastion-engine/src/prerna/engine/impl/guardrail/LocalPythonGuardrailReactorFunctionEngine.java:94-136`, key names at `bastion-engine/src/prerna/engine/api/IFunctionEngine.java:43-46`). The base class sets the engine directory to the guardrail's **assets folder** and reads `TIMEOUT_SECONDS` and `TIMEOUT_MESSAGE` (`bastion-engine/src/prerna/engine/impl/guardrail/AbstractPythonGuardrailReactorFunctionEngine.java:78-101`).
2. **Start Python.** On first use it starts a Python process for the engine. The startup script adds the assets folder and its `py/` subfolder to `sys.path`, changes into the folder, and runs `exec(open('<assets>/sample_guardrail.py').read())`. It then runs any `INIT_FUNCTION_ENGINE` commands (`bastion-engine/src/prerna/engine/impl/guardrail/LocalPythonGuardrailReactorFunctionEngine.java:145-167`). This is why the engine "will not run until that file is in place" (`docs/reference/GUARDRAIL_SEEDING.md:92-93`).
3. **Execute.** Maps the incoming nouns, or the positional row, onto keyword arguments, keeping their types. It builds `check_prompt(**{'prompt': '...'})` and runs it with the timeout (`bastion-engine/src/prerna/engine/impl/guardrail/LocalPythonGuardrailReactorFunctionEngine.java:170-183`, `:246-277`).
4. **Hydrate.** The result must be a dict containing `pass`, or the call errors. `pass` may be a boolean or a string that parses as one. If `returnPrompt` is missing, the submitted `prompt` is used. `fullDetails` passes through to the verdict (`bastion-engine/src/prerna/engine/impl/guardrail/LocalPythonGuardrailReactorFunctionEngine.java:210-238`, `:294-303`).

```mermaid
sequenceDiagram
    autonumber
    participant Call as Guarded model call
    participant Int as GenericGuardrailInputReactor
    participant Eng as LocalPython guardrail engine
    participant Py as Python process
    Call->>Int: askRoom with InputMessage as arg0
    Int->>Eng: execute with prompt mapped from arg0
    Eng->>Py: start once, exec sample_guardrail.py from the assets folder
    Eng->>Py: check_prompt with kwargs prompt, under TIMEOUT_SECONDS
    Py-->>Eng: dict with pass, returnPrompt and fullDetails
    Eng->>Eng: require pass, default returnPrompt to the prompt
    Eng-->>Int: GuardrailNounMetadata verdict
    alt pass is true
        Int-->>Call: continue unchanged
    else pass is false and masking on
        Int-->>Call: continue with returnPrompt written back
    else pass is false and blocking on
        Int-->>Call: blocked
    end
```

## 11.4 The analytics demo dataset

### 11.4.1 Purpose

`support-scripts/analytics-demo.sql` rebuilds the `analytics_demo` database on `bastion-test-db` (RDS). It holds dummy sales, marketing, support and geospatial data "for reports, dashboards, KPIs and maps" (`support-scripts/analytics-demo.sql:1`). The data runs from January two years back to the end of last month, across the US East Coast (`support-scripts/analytics-demo.sql:2`). It is seeded with `setseed(0.42)` (`support-scripts/analytics-demo.sql:39`), so every rebuild produces the same data ("is the same on every rebuild", commit `945ded3`). `bastion-test-db` is a PostgreSQL 16.15 RDS instance in Bastion's VPC, not publicly accessible, whose security group admits only bastion-dev (`docs/reference/AWS_DEPLOYMENT.md:137`).

**Who uses it.** The repository says only that it exists for building and testing reports, dashboards, KPIs and maps (`support-scripts/analytics-demo.sql:1`, `support-scripts/README.md:40`). In practice that means anyone who demos or tests Bastion's data, app-building and BI features on bastion-dev and needs realistic, repeatable data. The repository doesn't document how `analytics_demo` is connected to Bastion as a database engine (see 11.6).

### 11.4.2 What it contains

| Kind | Objects | Notes from the file |
|---|---|---|
| Geography | `regions`, `study_area`, `cities`, `facilities`, `hex_cells` | WGS 84 (SRID 4326). Point tables also carry latitude and longitude columns for map visuals that don't read PostGIS (`support-scripts/analytics-demo.sql:48`). Regions are unions of the cities' Voronoi cells, clipped to the East Coast outline (`:184`). There are 25 km hexagons for heatmaps (`:355`). Commit `434e797` adds 42 cities, six regions, five fulfilment centres and 21 stores. |
| Business | `customers`, `products`, `orders`, `order_items`, `marketing_spend`, `sales_targets`, `support_tickets` | Daily volume grows from about 18 to about 45 orders, peaks in Nov/Dec and dips at weekends (`:260`). About 8% of orders raise a ticket (`:331`). Targets sit 10% below to 15% above actual sales (`:379`). |
| Views | `sales_lines`, `monthly_kpis`, `order_geo`, `hex_sales` | `sales_lines`: count revenue only where status is `Completed` or `Processing` (`:377`). `order_geo`: route and distance per order (`:420`). `hex_sales`: heatmap (`:428`). |

### 11.4.3 How it is loaded (high level)

The header comment holds the one-line command (`support-scripts/analytics-demo.sql:3-4`). In outline:

1. From the `bastion-support` root, the operator types the `bastion_admin` password, which they retrieve from AWS Secrets Manager, at a silent prompt. Don't paste it anywhere else.
2. The password, followed by the SQL file, is piped over SSH to bastion-dev (`ec2-user@184.194.161.26`, key `~/.ssh/semoss-validate.pem`).
3. On bastion-dev, the remote shell reads the first line as the admin password. It creates `~/analytics-demo.password` (random hex, mode 600) if it doesn't exist, so the `analytics_demo` login password survives reruns (`support-scripts/analytics-demo.sql:2`).
4. A throwaway `postgres:18` container runs `psql` against `bastion-test-db.cip6ueum4j2w.us-east-1.rds.amazonaws.com` as `bastion_admin`.
5. The script creates or updates the `analytics_demo` role. It drops and recreates the database (`DROP DATABASE … WITH (FORCE)`), installs PostGIS into a `postgis` schema as admin, then reconnects as `analytics_demo` to load the data, so a `SET ROLE` session isn't the security boundary (`support-scripts/analytics-demo.sql:13-37`).
6. It ends with `ANALYZE` and a row count per table (`support-scripts/analytics-demo.sql:433-445`).

```mermaid
sequenceDiagram
    autonumber
    participant Op as Operator workstation
    participant BD as bastion-dev EC2
    participant PG as postgres 18 container
    participant RDS as bastion-test-db RDS
    Op->>Op: read admin password silently
    Op->>BD: ssh, stdin carries the password line then the SQL file
    BD->>BD: create analytics-demo.password if missing
    BD->>PG: docker run psql with PGPASSWORD and DEMO_PW
    PG->>RDS: as bastion_admin, create role, drop and create database, install PostGIS
    PG->>RDS: reconnect as analytics_demo, create tables, load data, create views
    RDS-->>PG: row counts per table
    PG-->>Op: row counts printed
```

Rerunning is destructive by design: it drops and recreates the whole database (`support-scripts/analytics-demo.sql:2`, `:25-26`). Anything users built inside `analytics_demo` is lost. Bastion apps or engines that point at it keep working, because the role and password are kept.

## 11.5 Drift between the seeding doc and current `bastion-engine` `dev`

The seeding doc was last refreshed on 2026-11-12. The engine changed after that, on 2026-11-13 (`ca4e46cdc`) and in the 2026-11-17 upstream merge (`7084efb72`). Which column applies on a server depends on the engine build deployed there; see [Chapter 9](09-deploy-runbook-and-history.md).

| Doc says | Current engine `dev` | Effect | Evidence |
|---|---|---|---|
| Gliner and Prompt Injection take `HF_MODEL_NAME`, a Bastion-only setting | `HF_MODEL_NAME` isn't in `bastion-engine/src` or `bastion-server/src`. Both engines read `MODEL_NAME` as the Hugging Face repository. | On a server built from current `dev`, the seed pixels' `HF_MODEL_NAME` is ignored. The engine falls back to whatever `MODEL_NAME` holds, which is the failure the doc warns about for upstream. Whether `guardrailDetails` can override `MODEL_NAME` wasn't verified. | `docs/reference/GUARDRAIL_SEEDING.md:21`, `bastion-engine/src/prerna/engine/impl/guardrail/GLiNERGuardrailEngine.java:53`, `:73`, `:289`, `bastion-engine/src/prerna/engine/impl/guardrail/PromptInjectionGuardrailEngine.java:55`, `:86`. Added in `2d3d8bed0` (2026-09-23), absent after merge `7084efb72` (2026-11-17). |
| `UpdateGuardrailModel` repairs a wrong model setting | No `UpdateGuardrailModel` reactor in `bastion-engine/src` | The documented repair isn't available on current `dev` | `docs/reference/GUARDRAIL_SEEDING.md:117` |
| `FAIL_OPEN` (`false` blocks, `true` passes) when the judge errors | `FAIL_OPEN` isn't read anywhere. `JUDGE_ERROR_VERDICT` (`BLOCK` default, or `PASS`) replaced it on 2026-10-21. | `FAIL_OPEN=false` in steps 5 and 6 is ignored. The default `BLOCK` gives the same result, but `FAIL_OPEN=true` would silently not fail open. | `docs/reference/GUARDRAIL_SEEDING.md:65`, `:71`, `:76`, `bastion-engine/src/prerna/engine/impl/guardrail/PromptGuardrailEngine.java:67`, `:90`, `bastion-engine` commit `02a933b21` |
| "A judge reply that says neither SAFE nor UNSAFE passes either way" | An answer naming neither now follows `JUDGE_ERROR_VERDICT` (fail closed by default) | Unclear judge replies are now blocked by default | `docs/reference/GUARDRAIL_SEEDING.md:71`, `bastion-engine/src/prerna/engine/impl/guardrail/PromptGuardrailEngine.java:123-124`, commit `ca4e46cdc` |
| `TIMEOUT_SECONDS` default is 30 s | Default is 15 minutes (`Duration.ofMinutes(15)`). A timed-out check blocks with "The guardrail did not respond in time, so the request was blocked." The `30` in the code is the Python process idle timeout, not the call timeout. | First-call refusals because of the 30 s limit should no longer happen on current `dev` | `docs/reference/GUARDRAIL_SEEDING.md:22`, `bastion-engine/src/prerna/engine/impl/guardrail/AbstractPythonGuardrailReactorFunctionEngine.java:59-63`, `:136-139` |
| Pre-6.0.0 decision words such as `ALLOW` still load | `GuardrailVerdict.parse` accepts only `BLOCK` or `PASS`, and Prompt Injection uses it for `DEFAULT_DECISION` and the label map | Older guardrails saved with `ALLOW` would fail to load on current `dev` | `docs/reference/GUARDRAIL_SEEDING.md:105`, `bastion-engine/src/prerna/engine/impl/guardrail/GuardrailVerdict.java:48-56`, `bastion-engine/src/prerna/engine/impl/guardrail/PromptInjectionGuardrailEngine.java:117`, `:268` |
| Seeds "one catalog entry per `GuardrailTypeEnum` value" | There are nine values, including `EMBEDDED_JEV_POLICY` | No seed recipe for JEV Policy | `docs/reference/GUARDRAIL_SEEDING.md:9`, `bastion-engine/src/prerna/engine/api/GuardrailTypeEnum.java:45` |

The keys the doc uses for SQL, Detoxify, On Topic, Policy Compliance, Local Python and Prompt Injection (`LABEL_DECISION_MAP`, `DEFAULT_DECISION`, `DEFAULT_MAX_LENGTH`) were all found in the current engine classes.

## 11.6 Gaps and support notes

- `sample_guardrail.py` names a nonexistent `dev-scripts/seed-guardrails.md` (`docs/reference/guardrail-seeding/sample_guardrail.py:3`).
- The seeding doc doesn't show how to attach a seeded guardrail to a model (`pipeline.json`). The engine's built-in help is the only source (`bastion-engine/src/prerna/engine/impl/guardrail/LocalPythonGuardrailReactorFunctionEngine.java:341-367`).
- Nothing records which guardrails are currently seeded on bastion-dev. The deploy record notes that "a guardrail with an unreachable judge" wasn't checked (`docs/reference/DEPLOYING_BASTION_DEV.md:301`).
- `analytics_demo` has no documented Bastion database-engine registration (host, port, user, which catalog entry) and no named owner. Its admin password is held only in Secrets Manager (`docs/reference/AWS_DEPLOYMENT.md:137`).
- The `analytics_demo` login password lives in a file on bastion-dev (`~/analytics-demo.password`). If the instance is rebuilt, a rerun creates a new password, and any Bastion engine using the old one breaks.

## 11.7 Related chapters

- [Chapter 8](08-aws-environment-and-edge.md): `bastion-test-db`, VPC, security groups and Secrets Manager.
- [Chapter 9](09-deploy-runbook-and-history.md): which engine build bastion-dev runs, which decides which drift column applies.
- [Chapter 10](10-script-reference.md): `analytics-demo.sql` line by line.
- [Chapter 14](14-gaps-risks-and-open-questions.md): consolidated gaps.
