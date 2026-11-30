# 15 — Deployment: bastion-dev and AWS

This document explains how Bastion is deployed today (the bastion-dev server on AWS), step by step with rollback, and then gives a recommended path for deploying Bastion containers to AWS properly. Everything in §1-4 is taken from repo scripts and docs; everything in §5-6 is a **recommendation that does not exist in the repos yet** and is labelled as such.

Account ids, resource ids, IP addresses, hostnames, endpoints and key material that appear in the source docs are deliberately not copied. Look them up in `bastion-support/docs/reference/AWS_DEPLOYMENT.md` with appropriate access.

Sources: `bastion-support/support-scripts/deploy-bastion-dev.sh`, `check-overlay-api.sh`, `bastion-dev-ssh-access.sh`, `semoss-access.py`, `bastion-support/docs/reference/DEPLOYING_BASTION_DEV.md`, `AWS_DEPLOYMENT.md`, `EDGE_HARDENING.md`, `bastion-client/docs/deployment/bastion-dev.md`, `bastion-engine/docs/cloud_and_cluster/*`, `_working/analysis-support-cicd-deploy.md` §3-5, `analysis-containers.md` §9.

## 1. What exists today

| Capability | Status |
| --- | --- |
| Environments | Two hand-built single-host environments in one AWS account, `us-east-1`: **bastion-dev** (Bastion) and a SEMOSS reference instance. Tagged `ManagedBy=manual-claude`, "not managed by Terraform" (`AWS_DEPLOYMENT.md:117-135`) |
| Compute | One EC2 `t4g.large` (arm64, Amazon Linux 2023, Docker 25, Compose 2.39, 50 GiB gp3 unencrypted, IMDSv2, no instance profile) |
| Networking | Own VPC, one public subnet, internet gateway, security group (443/80 open; 22 limited to operator `/32`s), Elastic IP; no NAT, no load balancer |
| DNS / TLS | GoDaddy A records; Caddy 2 with Let's Encrypt |
| Containers | `docker compose` in `~/build`: `caddy` (`caddy:2-alpine`), `semoss` (`semoss:validate`), Postgres 18; all `restart: always`; only Caddy publishes ports |
| System databases | Postgres 18 container; Notification in H2 on the `db` volume |
| RDS | `bastion-test-db` PostgreSQL 16 `db.t3.micro`, private, test data only (`analytics_demo`); master password in Secrets Manager |
| Image | Upstream `quay.io/semoss/semoss:6.0.0-ubuntu22` pinned by digest + Bastion overlays → `semoss:validate` |
| Deployment | `deploy-bastion-dev.sh` from an operator workstation over SSH. "There is no CI/CD" (`DEPLOYING_BASTION_DEV.md:194`) |
| Backups | None scheduled; manual EBS snapshot and `pg_dumpall` before risky changes |
| Monitoring | None (no CloudWatch) |
| Host-only files | `docker-compose.yml`, `.env` (secrets), `Caddyfile`, `Dockerfile`, `lib/` (extra AWS SDK jars), `playground-dist/`, `desktop-dist/` — not in any repo |

Not present anywhere in the four repos: ECR push, ECS/Fargate task definitions, EKS manifests, Helm, Terraform/CloudFormation/CDK, ALB/ACM, Route 53, CloudFront, ElastiCache, EFS, S3 for SEMOSS assets, CloudWatch integration, IaC.

### 1.1 Deployment diagram (bastion-dev)

```mermaid
flowchart TB
  U[Browser] -->|HTTPS 443 / HTTP 80| DNS[GoDaddy DNS: bastion-dev, apps.bastion-dev]
  DNS --> EIP[Elastic IP] --> SG[Security group: 443/80 open, 22 operator /32]
  OP[Operator workstation] -->|SSH 22, key pair| SG
  subgraph EC2["EC2 t4g.large, Amazon Linux 2023, docker compose in ~/build"]
    C[caddy:2-alpine<br/>TLS, deny-list, no-cache on index.html] -->|reverse_proxy :8080| S[semoss: semoss:validate<br/>Tomcat 11.0.27, JDK 25, Python 3.14]
    S -->|JDBC 5432| P[(postgres:18<br/>system DBs)]
    S --- V[(named volumes: db, project, user, room ...)]
    P --- PV[(postgres volume)]
  end
  SG --> C
  S -->|JDBC| RDS[(RDS PostgreSQL 16<br/>analytics_demo test data)]
  S -->|outbound| EXT[Model providers, Hugging Face, Quay]
  SM[Secrets Manager: RDS master secret] -.- RDS
```

How to read it: only Caddy is reachable from the internet; it terminates TLS, blocks source-tree files, and proxies to Tomcat in the `semoss` container. System databases live in the Postgres container on the same host; RDS holds demo data only. Operators reach the host by SSH from allowlisted addresses. App portals use the `apps.` subdomain (`PORTAL_ORIGIN`).

### 1.2 AWS account layout

```mermaid
flowchart TB
  subgraph Acct["AWS account, us-east-1 (hand-built)"]
    subgraph V1["VPC semoss-validate (Bastion)"]
      I1[EC2 t4g.large bastion-dev] --- E1[EIP]
      SG1[SG 443/80 any, 22 operators] --- I1
      R1[(RDS PostgreSQL 16)] ---|SG: from bastion-dev only| I1
    end
    subgraph V2["VPC semoss-original (SEMOSS reference)"]
      I2[EC2 t4g.medium upstream image] --- E2[EIP]
      SG2[SG 443 named-IP allowlist, 22 operators] --- I2
    end
    SM[Secrets Manager]
    IAM[IAM user for operator scripts]
  end
  GD[GoDaddy DNS] --> E1
  GD --> E2
  IAM -. "semoss-access.py: SG ingress rules" .-> SG1
  IAM -.-> SG2
```

## 2. The overlay deployment model

Instead of building a full Bastion image, bastion-dev runs the upstream image with Bastion's changes layered on top:

- Changed `*.java` files from engine and server (diff against the upstream merge base) are compiled on the host, together, against the image's own classes and jars, into `WEB-INF/classes` — which Tomcat loads before `WEB-INF/lib`, so they replace the upstream classes. The image's `semoss-*.jar` stays in place.
- Changed engine `py/`, `meta/`, `project/` files are copied into `/opt/semosshome` (`engine-overlay/`) and project files are written into the project volume.
- The client `dist` is copied into `webapps/SemossWeb/packages/client/dist`.

Consequences:
- Cannot deploy: deleted files, Maven dependency changes, resource files, Python package changes (`DEPLOYING_BASTION_DEV.md:192`). Extra jars are hand-placed in `~/build/lib`.
- Overlaid classes must keep every method signature other upstream classes call, and must not add anonymous classes — enforced by `check-overlay-api.sh` (javap comparison) after the 2026-09-25 `NoSuchMethodError` outage. This is why, for example, `PortalHostFilter` is called from existing filters instead of being added to `web.xml`.
- The engine/server source must match the base image version. Since 2026-11-17, `dev` is ahead of 6.0.0 (583 compile errors) and needs `BASE_IMAGE` set to a matching 6.1.0 snapshot or pinned refs (`DEPLOYING_BASTION_DEV.md:177-186`).

## 3. Deploying to bastion-dev step by step

### 3.1 Prerequisites

- GitLab access to all four repos; an SSH key for the host (path configured by `KEY`); AWS CLI profile for the security-group helper (`SEMOSS_AWS_PROFILE`, default `aws-code-deploy`).
- Node 24.x via fnm (the script resolves `NODE_BIN`), pnpm 10.13.1.
- Git Bash or WSL on Windows (the scripts are macOS-first: `shasum`, `COPYFILE_DISABLE`, fnm).
- Your public IP allowlisted for SSH:

  ```bash
  # Git Bash / WSL, from bastion-support
  ./support-scripts/bastion-dev-ssh-access.sh       # adds <your-ip>/32 on port 22 via semoss-access.py
  python3 support-scripts/semoss-access.py list     # SEMOSS_GROUP / SEMOSS_PORT select the rule set
  ```

### 3.2 Configure the script for the `C:\Bastion` layout

The defaults (`deploy-bastion-dev.sh:17-28`) assume folders `Semoss`, `Monolith`, `bastion-client-shell` and remotes `gitlab` (Bastion) and `origin` (upstream). The `C:\Bastion` clones have only `origin` = GitLab, so with defaults `UPSTREAM_REF=origin/dev` would resolve to Bastion's own `dev`, the merge base would equal HEAD and **the overlay would be empty**. Fix it:

```bash
# Git Bash: add the upstream GitHub remotes once
git -C /c/Bastion/bastion-engine remote add upstream https://github.com/SEMOSS/Semoss.git
git -C /c/Bastion/bastion-server remote add upstream https://github.com/SEMOSS/Monolith.git
git -C /c/Bastion/bastion-engine fetch upstream
git -C /c/Bastion/bastion-server fetch upstream
```

Then run with explicit variables:

```bash
cd /c/Bastion/bastion-support
WORKSPACE=/c/Bastion \
ENGINE=/c/Bastion/bastion-engine \
SERVER=/c/Bastion/bastion-server \
CLIENT=/c/Bastion/bastion-client \
ENGINE_REF=origin/dev SERVER_REF=origin/dev CLIENT_REF=origin/main \
UPSTREAM_REF=upstream/dev \
BASE_IMAGE=<digest-pinned image matching the source level> \
./support-scripts/deploy-bastion-dev.sh
```

`UPSTREAM_REF` is used for both Java repos ("same remote name in engine and server", `deploy-bastion-dev.sh:24,62,76`), which is why both repos get a remote with the same name (`upstream`). `HOST_SSH`, `KEY` and `URL` must be set to the values in `AWS_DEPLOYMENT.md`/`DEPLOYING_BASTION_DEV.md` if they differ from the script defaults.

### 3.3 What the script does

1. **Preflight** (`:36-53`): refuses a bastion-support checkout behind `origin/main`; `git fetch --all` in the three repos; the client checkout must be exactly at `CLIENT_REF` with no tracked changes; BatchMode SSH check.
2. **Collect Java** (`:55-70`): `merge-base(UPSTREAM_REF, REF)..REF` over `src`; abort on deletions; `git archive` added/modified/renamed `*.java`.
3. **Collect engine files** (`:72-91`): same diff over `py meta project` (excluding `py/testing`); abort on deletions; record the SHA-256 of each modified file's upstream version.
4. **Build the client** (`:93-109`): `pnpm install --frozen-lockfile`, `turbo run build --force --filter=@semoss/client`; refuse a stale `dist` or a title other than `Bastion`.
5. **Upload** (`:111-118`): `scp` archives, hash file, `check-overlay-api.sh`, `Notification.smss` to `/tmp` on the host.
6. **On the host** (`:121-227`, in `~/build`):
   1. `javac` in a throwaway container of the base image against `WEB-INF/classes`, `WEB-INF/lib/*`, `~/build/lib`.
   2. `check-overlay-api.sh` (API compatibility) and `sha256sum -c` of upstream files in `/opt/semosshome`.
   3. Seed `Notification.smss` into the db volume if missing; back up the Dockerfile; rewrite `FROM` (from `BASE_IMAGE`) and Tomcat paths to `${TOMCAT_HOME}`; append `NOTIFICATION_DATABASE_ENABLED true` and the engine-overlay `COPY` once.
   4. Back up `classes`, `dist`, `src`, `engine-overlay` as `*.bak-<UTC timestamp>`; swap in the new folders; back up `project/` and write it into the running container's project volume.
   5. `docker build -t semoss:validate .` and `docker compose up -d`.
   6. Append two lines to `DEPLOYED.log`; keep three backups; tag the base image; prune images and builder cache.
7. **Verify** (`:229-240`): poll `/Monolith/api/config` for `setupRequired` (60 × 5 s); compare the live bundle name with the built one; warn if `notificationEnabled` is not true.
8. **Print the rollback command** (`:242-246`).

### 3.4 Verify after a deploy

```bash
curl -s https://<bastion-dev host>/Monolith/api/config | grep -o '"setupRequired":[a-z]*'
curl -s https://<bastion-dev host>/Monolith/health/ready
ssh <host> 'cd ~/build && docker compose logs --since 10m semoss | grep -E "SEVERE|STARTUP CHECK FAILED"'
ssh <host> 'tail -n 4 ~/build/DEPLOYED.log'
```

Then hard-reload the client and check the bundle loads.

### 3.5 Roll back

1. Run the restore command the script printed: it moves the `*.bak-<TS>` set (`classes`, `dist`, `src`, `engine-overlay`, Dockerfile) back and restores the `project.bak` tarball, then rebuilds and restarts.
2. Only the last three backup sets are kept.
3. **Data is not rolled back.** Startup schema migrations are additive and one-way. Before risky deploys (especially base-image moves), take an EBS snapshot and `pg_dumpall` of the Postgres container, and tar the `semoss_*` volumes (`DEPLOYING_BASTION_DEV.md:172`).

### 3.6 Moving the base image (after an upstream intake)

1. Pick an upstream image built from the same upstream commit you merged (snapshot tags are pruned; pin by digest).
2. Snapshot EBS and dump Postgres.
3. Deploy with `BASE_IMAGE=<that digest>`; the script tags the base image locally so it survives pruning.
4. Watch for schema migrations and H2 version changes (H2 2.x cannot read 1.x files).

### 3.7 Edge (Caddy) changes

The Caddyfile is host-only. Validate and reload in the container (`AWS_DEPLOYMENT.md:187-192`); the deny-list rules are in `EDGE_HARDENING.md:44-63`. Adding a hostname: DNS A record → Caddy site block → reload (`AWS_DEPLOYMENT.md:264-269`).

## 4. Known issues with the current deployment

| Issue | Impact |
| --- | --- |
| Deployment definition (Dockerfile, compose, Caddyfile, `.env`, `lib/`) lives only on the host | Host loss = rebuild from memory; edge rules lost |
| No CI, no image registry for Bastion | Builds are not reproducible from git |
| Single host, no backups, no monitoring | Single point of failure; data loss risk |
| Unencrypted root volume; IAM user with long-term keys, no MFA | Security posture |
| Overlay limitations | Cannot ship dependency changes, deletions or Python packages |
| `dev` ahead of the 6.0.0 base | Deploys need `BASE_IMAGE` or pinned refs |
| Client runbook partly stale (`bastion-client/docs/deployment/bastion-dev.md`, reviewed 2026-10-14) | Follow the script and `DEPLOYING_BASTION_DEV.md` instead |
| 41 client commits on `main` not deployed; last client deploy was a manual hotfix (`DEPLOYING_BASTION_DEV.md:198-212`) | Drift |

## 5. Recommended: deploying Bastion containers to AWS (not implemented)

> Recommendation. Nothing in this section exists in the repos today. It is designed from what the code supports (Postgres system DBs via `CUSTOM_*`, `SEMOSS_STORAGE_PROVIDER=S3`, Redis cluster sync, Secrets Manager secret store, `/health/ready`) and from the gaps above. Validate each step in a non-production account first.

### 5.1 Target architecture

```mermaid
flowchart TB
  U[Users] --> R53[Route 53 / DNS]
  R53 --> ALB[Application Load Balancer<br/>ACM certificate, HTTPS 443<br/>sticky sessions]
  subgraph VPC["VPC (2+ AZs)"]
    subgraph Pub["Public subnets"]
      ALB
      NAT[NAT gateway]
    end
    subgraph Priv["Private subnets"]
      ECS["ECS service (Fargate or EC2)<br/>Bastion image, 1..N tasks<br/>port 8080, health /Monolith/health/ready"]
      EFS[(EFS: /opt/semosshome/db, project, user, room ...)]
      RDS[(RDS PostgreSQL<br/>semoss_* system DBs)]
      REDIS[(ElastiCache Redis<br/>cluster sync, room cache, usage counters)]
    end
  end
  ECR[(Amazon ECR<br/>bastion image)] --> ECS
  ALB --> ECS
  ECS --> EFS
  ECS --> RDS
  ECS --> REDIS
  ECS --> S3[(S3 bucket<br/>SEMOSS_STORAGE_PROVIDER=S3)]
  ECS --> SMG[Secrets Manager<br/>DB, Redis, storage, provider keys]
  ECS --> CW[CloudWatch Logs / metrics]
  ECS --> NAT --> LLM[Model providers, Bedrock]
  GL[GitLab CI] -->|docker push| ECR
```

Explanation:
- The ALB terminates TLS with an ACM certificate, applies the source-file deny-list (as listener rules or via a small proxy sidecar), and health-checks `/Monolith/health/ready`. Sticky sessions are required: sessions, insights, portal tokens and live agent events are per node.
- ECS runs the Bastion image in private subnets. Start with **one task**; scale out only after cluster mode (S3 + Redis) is configured and tested.
- RDS PostgreSQL hosts the system databases (one database per `CUSTOM_*` group, as in `init.sql`). Notification and Collaboration have no env-var path and stay H2 on EFS (or edit their smss).
- EFS persists the SEMOSS home folders that must survive task replacement (`db/` is critical even with external system DBs — see [08](08-data-model.md) §7.3). In cluster mode S3 is the central asset store and local folders are working copies.
- ElastiCache Redis provides cluster sync (`SEMOSS_IS_CLUSTER_REDIS=true`), room caching and usage counters (`REDIS_ENABLED=true`).
- Secrets Manager holds DB, Redis, storage and model-provider credentials, injected as ECS task secrets; the engine can also read secrets at runtime (`SECRET_STORE_TYPE=AWS_SECRETS_MANAGER`).
- An interim option with less change: keep Compose on one EC2 host but pull a CI-built image from ECR and move the system DBs to RDS (§5.6).

### 5.2 Step 1 — build a real Bastion image

Example Dockerfile (recommendation, modelled on `bastion-server/local-docker-testing/Dockerfile`; save it outside the upstream-owned `docker/` folder, e.g. `bastion-support/deploy/Dockerfile.bastion`):

```dockerfile
# Pin the upstream base image by digest; it must match the engine/server source level
ARG BASE_IMAGE=quay.io/semoss/semoss@sha256:<digest>
FROM ${BASE_IMAGE}
USER root
# 1. Server WAR (contains the bastion-engine shaded jar); keep the image's container web.xml
COPY bastion-server/target/monolith-*.war /tmp/monolith.war
RUN cp $TOMCAT_HOME/webapps/Monolith/WEB-INF/web.xml /opt/original_web.xml \
 && rm -rf $TOMCAT_HOME/webapps/Monolith && mkdir -p $TOMCAT_HOME/webapps/Monolith \
 && cd $TOMCAT_HOME/webapps/Monolith && jar -xf /tmp/monolith.war && rm /tmp/monolith.war \
 && cp /opt/original_web.xml WEB-INF/web.xml
# 2. Engine runtime deltas that are not in the WAR
COPY bastion-engine/py/       /opt/semosshome/py/
COPY bastion-engine/meta/     /opt/semosshome/meta/
COPY bastion-engine/project/  /opt/semosshome/project/
# 3. Bastion client, replacing the upstream client tree (also removes the source-tree exposure)
RUN rm -rf $TOMCAT_HOME/webapps/SemossWeb && mkdir -p $TOMCAT_HOME/webapps/SemossWeb/packages/client
COPY bastion-client/packages/client/dist/ $TOMCAT_HOME/webapps/SemossWeb/packages/client/dist/
COPY bastion-client/index.html            $TOMCAT_HOME/webapps/SemossWeb/index.html
RUN chown -R 1001:0 /opt/semosshome $TOMCAT_HOME/webapps
USER 1001
CMD ["bash", "-c", "runCS.sh"]
```

Notes: the build context is `C:\Bastion` (all four repos). Python dependency changes in Bastion's `pyproject.toml` are not applied by this file (the base venv comes from upstream); add a `uv pip install` step if needed. Validate that `runCS.sh` is on the PATH in the base image (`Unverified`).

Build and test locally (PowerShell):

```powershell
cd C:\Bastion\bastion-engine; mvn clean install -DskipTests
cd C:\Bastion\bastion-server; mvn clean package -DskipTests
cd C:\Bastion\bastion-client; pnpm install --frozen-lockfile; pnpm exec turbo run build --filter=@semoss/client
cd C:\Bastion
docker buildx build --platform linux/arm64,linux/amd64 -f bastion-support/deploy/Dockerfile.bastion -t bastion:local --load .
```

(`--load` works with one platform; use `--push` for multi-arch to a registry.) Run it with the server's compose file by changing `image: local-monolith` to `image: bastion:local`.

### 5.3 Step 2 — push to Amazon ECR

```bash
# Git Bash / WSL with AWS CLI v2; replace placeholders
AWS_REGION=us-east-1
ACCOUNT=<account-id>
REPO=bastion
TAG=$(git -C /c/Bastion/bastion-server rev-parse --short HEAD)
aws ecr create-repository --repository-name $REPO --image-scanning-configuration scanOnPush=true --region $AWS_REGION   # once
aws ecr get-login-password --region $AWS_REGION | docker login --username AWS --password-stdin $ACCOUNT.dkr.ecr.$AWS_REGION.amazonaws.com
docker tag bastion:local $ACCOUNT.dkr.ecr.$AWS_REGION.amazonaws.com/$REPO:$TAG
docker push $ACCOUNT.dkr.ecr.$AWS_REGION.amazonaws.com/$REPO:$TAG
```

In CI, do the same from a GitLab job using OIDC to assume an IAM role (no long-term keys).

### 5.4 Step 3 — data services

1. **RDS PostgreSQL** (Multi-AZ for production, storage encrypted): create databases `semoss_localmaster`, `semoss_security`, `semoss_scheduler`, `semoss_themes`, `semoss_prompt`, `semoss_modellogs`, `semoss_usertracking`, `semoss_audit` (same as `local-docker-compose/init.sql`). Use passwords of 14+ characters if FIPS images are used.
2. **EFS** file system with an access point owned by uid 1001 / gid 0; mount targets in each private subnet.
3. **S3 bucket** for central storage (block public access, SSE enabled) if running more than one task.
4. **ElastiCache Redis** (cluster mode disabled is simplest; enable TLS/AUTH) if running more than one task.
5. **Secrets Manager** entries for the DB password(s), Redis auth, and model-provider keys.

### 5.5 Step 4 — ECS service

Task definition essentials (JSON excerpt, recommendation):

```json
{
  "family": "bastion",
  "requiresCompatibilities": ["FARGATE"],
  "networkMode": "awsvpc",
  "cpu": "4096", "memory": "16384",
  "runtimePlatform": { "cpuArchitecture": "ARM64", "operatingSystemFamily": "LINUX" },
  "executionRoleArn": "arn:aws:iam::<account>:role/bastionTaskExecution",
  "taskRoleArn": "arn:aws:iam::<account>:role/bastionTask",
  "containerDefinitions": [{
    "name": "semoss",
    "image": "<account>.dkr.ecr.us-east-1.amazonaws.com/bastion:<tag>",
    "user": "1001",
    "portMappings": [{ "containerPort": 8080 }],
    "environment": [
      { "name": "CUSTOM_SECURITY_RDBMS_TYPE", "value": "POSTGRES" },
      { "name": "CUSTOM_SECURITY_DRIVER", "value": "org.postgresql.Driver" },
      { "name": "CUSTOM_SECURITY_CONNECTION_URL", "value": "jdbc:postgresql://<rds-endpoint>:5432/semoss_security?currentSchema=public" },
      { "name": "MODEL_INFERENCE_LOGS_ENABLED", "value": "true" },
      { "name": "AUDIT_LOGS_DATABASE_ENABLED", "value": "true" },
      { "name": "ENABLE_NATIVE", "value": "true" },
      { "name": "REDIRECT", "value": "https://<host>/SemossWeb/packages/client/dist/#/" },
      { "name": "SEMOSS_MAX_POST_SIZE", "value": "<bytes>" }
    ],
    "secrets": [
      { "name": "CUSTOM_SECURITY_PASSWORD", "valueFrom": "arn:aws:secretsmanager:...:secret:bastion/db" }
    ],
    "mountPoints": [
      { "sourceVolume": "semosshome-db", "containerPath": "/opt/semosshome/db" },
      { "sourceVolume": "semosshome-project", "containerPath": "/opt/semosshome/project" }
    ],
    "logConfiguration": { "logDriver": "awslogs", "options": {
      "awslogs-group": "/ecs/bastion", "awslogs-region": "us-east-1", "awslogs-stream-prefix": "semoss" } },
    "healthCheck": { "command": ["CMD-SHELL", "curl -fs http://localhost:8080/Monolith/health/ready || exit 1"],
      "interval": 30, "timeout": 5, "retries": 5, "startPeriod": 600 }
  }],
  "volumes": [
    { "name": "semosshome-db", "efsVolumeConfiguration": { "fileSystemId": "<fs-id>", "transitEncryption": "ENABLED",
      "authorizationConfig": { "accessPointId": "<ap-id>", "iam": "ENABLED" } } }
  ]
}
```

Repeat the `CUSTOM_<GROUP>_*` variables for `LM`, `SCHEDULER`, `THEMES`, `PROMPT`, `MODEL_INFERENCE_LOGS`, `USER_TRACKING`, `AUDITLOGS` (see [10](10-configuration-reference.md) §4.2), and add volumes for `model`, `vector`, `storage`, `function`, `guardrail`, `user`, `room`. The `CUSTOM_*` → smss mapping is done by `runCS.sh` from the external semoss-artifacts repo (`Unverified`); confirm against a running container before relying on it. `curl` is present in the Ubuntu images (verify for others). Set a generous `startPeriod`: startup loads system DBs, projects and reactors.

Service: ECS service with desired count 1, ALB target group (HTTP 8080, health check path `/Monolith/health/ready`, stickiness enabled, deregistration delay ~60 s), deployment circuit breaker with rollback enabled. Task role permissions: S3 bucket access, Bedrock (if used), Secrets Manager read for the secrets used at runtime; execution role: ECR pull, CloudWatch Logs, Secrets Manager for task secrets.

### 5.6 Interim option — Compose on EC2 with an ECR image

Closest to today, much less change:
1. Build and push the image (§5.2-5.3) from CI.
2. Give the EC2 instance an instance profile with ECR read (replace operator keys).
3. Move `docker-compose.yml`, `Caddyfile` and a `.env.example` (no secrets) into a repo (e.g. `bastion-support/deploy/`).
4. On the host: `aws ecr get-login-password | docker login ...`, set `image: <ecr>/bastion:<tag>` in compose, `docker compose pull && docker compose up -d`.
5. Point the `CUSTOM_*` variables at RDS instead of the Postgres container (migrate with `pg_dump`/`pg_restore`).
6. Enable EBS encryption (snapshot → encrypted copy → new volume), schedule snapshots with AWS Backup / DLM, ship logs to CloudWatch with the awslogs driver.

### 5.7 Rolling out and rolling back (target)

| Action | ECS | Compose on EC2 |
| --- | --- | --- |
| Deploy | Register a new task definition revision with the new image tag; `aws ecs update-service --cluster <c> --service bastion --task-definition bastion:<rev>` | Change the tag; `docker compose pull && docker compose up -d` |
| Verify | Target group healthy; `/Monolith/health/details`; CloudWatch logs for `STARTUP CHECK FAILED` | same |
| Roll back | Circuit breaker auto-rollback, or update the service to the previous revision | previous tag; `up -d` |
| Data | Restore RDS snapshot + EFS backup together (schema migrations are one-way) | restore volumes + DB dump |

### 5.8 Sizing notes

bastion-dev runs on `t4g.large` (2 vCPU, 8 GiB). Each signed-in user may get a Python and a Java worker process, and Python-backed engines start their own processes, so memory grows with concurrent users and engines. The JVM heap is not set explicitly (default ~25% of the container limit); set `-Xmx` through `JAVA_OPTS`/`CATALINA_OPTS` when moving to larger tasks (`Unverified` which variable the start scripts honour). Start with 4 vCPU / 16 GiB per task for a small team and measure.

## 6. Recommended hardening checklist for any AWS deployment

- [ ] Deployment definition (Dockerfile, compose or task definition, proxy config) in git; no host-only files.
- [ ] Image built by CI from tagged commits, scanned, pushed to ECR, pinned by digest.
- [ ] TLS at ALB (ACM) or Caddy; HSTS (already set by the server filter).
- [ ] Source-tree exposure removed (replace `SemossWeb` with only the built `dist`, as in §5.2).
- [ ] CSRF filter enabled in the deployed `web.xml`; session cookie `HttpOnly`, `Secure`, `SameSite`.
- [ ] System DBs on RDS with encryption, automated backups, Multi-AZ for production.
- [ ] EFS/EBS encrypted; AWS Backup plan covering RDS + EFS/EBS together.
- [ ] Secrets in Secrets Manager; no plain-text `.env` on hosts; rotate the committed engine defaults (`PM_SEMOSS_EXECUTE_SQL_ENCRYPTION_PASSWORD`, H2 credentials).
- [ ] Instance/task roles instead of IAM users with long-term keys; MFA for humans.
- [ ] H2 embedded TCP ports (`-tcpAllowOthers`) not reachable outside the task/host.
- [ ] CloudWatch logs and alarms (5xx rate, unhealthy targets, `/health/details` DOWN, disk/memory).
- [ ] Sticky sessions if more than one task; cluster mode (S3 + Redis, `SEMOSS_SCHEDULER_IS_CLUSTER=true`) tested before scaling.
- [ ] Guardrails seeded (`GUARDRAIL_SEEDING.md`) and first admin created through `createInitialAdmin`.
