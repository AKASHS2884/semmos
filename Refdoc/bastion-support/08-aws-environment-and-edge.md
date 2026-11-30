# 8. AWS Environment and Edge

This chapter describes the two AWS development servers that bastion-support documents and operates: **bastion-dev** (Bastion, tagged `semoss-validate`) and the **SEMOSS reference instance** (`semoss-original`). It covers every AWS resource, the request path from browser to database, DNS and TLS, the containers and their data, the files in `~/build`, day-2 operations, credentials and SSH allowlisting, how SEMOSS is upgraded, the risks the documents call out, and the Caddy edge hardening on bastion-dev.

Sources: `docs/reference/AWS_DEPLOYMENT.md` (the environment reference), `docs/reference/EDGE_HARDENING.md` (the Caddy deny rules), `docs/reference/DEPLOYING_BASTION_DEV.md` (where it describes the instance), with claims cross-checked against `support-scripts/deploy-bastion-dev.sh`, `support-scripts/bastion-dev-ssh-access.sh` and `support-scripts/semoss-access.py`. How a deployment changes this environment is in [chapter 9](./09-deploy-runbook-and-history.md), and the scripts are covered line by line in [chapter 10](./10-script-reference.md).

> [!NOTE]
> The environment was checked against the running servers on 2026-09-15; hostnames and certificates again on 2026-09-16; the SEMOSS sections, instance types and AWS credentials on 2026-11-02 (SEMOSS's 6.0.0 upgrade); and Bastion's deployed revisions, hostnames and certificates on 2026-11-12 (`docs/reference/AWS_DEPLOYMENT.md:13`). Anything that changed on the instances after 2026-11-12 is only known through the deployment record (`docs/reference/DEPLOYING_BASTION_DEV.md` (Deployment record)). The document's metadata is `status: draft`, `precision: high` (`docs/reference/AWS_DEPLOYMENT.md:1-5`).

## 8.1 The two environments at a glance

| | Bastion (bastion-dev) | SEMOSS reference |
|---|---|---|
| Purpose | See Bastion's client and server changes running | See how upstream SEMOSS looks and behaves |
| URL | `https://bastion-dev.thoriva.com/` | `https://semoss.thoriva.com/` |
| AWS tag | `semoss-validate` | `semoss-original` |
| SEMOSS version | 6.0.0 release | 6.0.0 release |
| Client | Bastion's redesigned client | Upstream `semoss-ui` (entry `assets/index-WmaseUkO.js`) |
| Server | Upstream `Monolith` with `bastion-server`'s changes layered on | Upstream `Monolith` |
| Engine | Upstream `Semoss` with `bastion-engine`'s changes layered on | Upstream `Semoss` |
| Image run | `semoss:validate`, built on the instance from the 6.0.0 image | `quay.io/semoss/semoss:6.0.0-ubuntu22` directly |
| Reachable by | Anyone (443 open) | Allowlisted public IPv4 addresses only |
| Accounts | Created by an administrator; self-registration off | Register your own; self-registration on |
| First admin | `POST /Monolith/api/auth/createInitialAdmin` | `/Monolith/setAdmin/`, then registration |
| `setupRequired` in `/Monolith/api/config` | Present | Absent |
| App portals | Own host, `apps.bastion-dev.thoriva.com` | Served by the server itself |

Sources: `docs/reference/AWS_DEPLOYMENT.md:17-28`, `:52`, `:93-104`, `:162`.

Both start from the same upstream release, so differences come from Bastion's changes, not from a different SEMOSS version (`docs/reference/AWS_DEPLOYMENT.md:28`). Neither runs a `bastion-server` or `bastion-engine` WAR or jar: Bastion's server and engine changes are compiled and layered over the upstream image (`docs/reference/AWS_DEPLOYMENT.md:30-31`, `docs/reference/DEPLOYING_BASTION_DEV.md:27`). Behaviour that differs because of Bastion's code (guardrails block on failure, apps published separately from builds, Cowork runs can't execute code, sharing grants dependencies read-only) is listed in `docs/reference/BASTION_CHANGES_VS_V6.md` and summarised at `docs/reference/AWS_DEPLOYMENT.md:104`; see [chapter 5](./05-fork-branch-and-release-management.md).

### Telling the builds apart without signing in

```sh
# Bastion's server reports setupRequired; the upstream server doesn't
curl -s https://bastion-dev.thoriva.com/Monolith/api/config | grep -o '"setupRequired":[a-z]*'
# The client bundle name identifies the live client build
curl -s https://bastion-dev.thoriva.com/packages/client/dist/index.html | grep -o 'assets/index-[^"]*\.js'
```

Replace the host with `semoss.thoriva.com` (from an allowlisted address) to check SEMOSS (`docs/reference/AWS_DEPLOYMENT.md:54-66`). The deploy script uses exactly these two probes as its post-deploy check (`support-scripts/deploy-bastion-dev.sh:230-238`).

## 8.2 Deployment diagram

```mermaid
flowchart TB
  user["Browser"]
  dns["GoDaddy DNS for thoriva.com (ns29 / ns30.domaincontrol.com)"]
  le["Let's Encrypt (HTTP-01 over port 80)"]
  op["Operator workstation (aws-code-deploy profile, semoss-validate.pem)"]
  user --> dns
  subgraph acct["AWS account 258167965383, us-east-1, us-east-1a"]
    subgraph vpcB["Bastion VPC vpc-0203a3f4086e9f446 (10.30.0.0/16)"]
      igwB["igw-08a27d89640e0acb2"]
      sgB["sg-08df8632edaf1837d (443 and 80 open, 22 per-operator /32)"]
      subgraph ec2B["i-03c26184b8326941b t4g.large arm64, EIP 184.194.161.26"]
        caddyB["caddy (caddy:2-alpine) :80 :443"]
        semossB["semoss (semoss:validate) :8080"]
        pgB["postgres (postgres:18) :5432"]
      end
      rds["bastion-test-db RDS PostgreSQL 16.15 db.t3.micro, sg-051c763edabf48579"]
    end
    subgraph vpcS["SEMOSS VPC vpc-0480f37577c05bef8 (10.40.0.0/16)"]
      igwS["igw-0d6821497adad6f71"]
      sgS["sg-083dfca4a29bcd0db (443 and 22 allowlist, 80 open)"]
      subgraph ec2S["i-0dea0c6e27b9ad7c5 t4g.medium arm64, EIP 100.50.211.63"]
        caddyS["caddy :80 :443"]
        semossS["semoss (quay.io/semoss/semoss:6.0.0-ubuntu22) :8080"]
        pgS["postgres :5432"]
      end
    end
  end
  user -->|"HTTPS bastion-dev.thoriva.com"| igwB --> sgB --> caddyB --> semossB --> pgB
  semossB -.->|"test data, e.g. analytics_demo"| rds
  user -->|"HTTPS semoss.thoriva.com"| igwS --> sgS --> caddyS --> semossS --> pgS
  le -.-> caddyB
  le -.-> caddyS
  op -->|"SSH ec2-user, port 22"| sgB
  op -->|"SSH ec2-user, port 22"| sgS
```

Sources: `docs/reference/AWS_DEPLOYMENT.md:119-161`, `:252-262`. The arrow from `semoss` to `bastion-test-db` reflects that the database's security group admits only bastion-dev and holds test data (`docs/reference/AWS_DEPLOYMENT.md:137`); how SEMOSS connects to it is covered in [chapter 11](./11-guardrails-and-demo-data.md).

## 8.3 AWS resources

Both environments live in AWS account `258167965383`, region `us-east-1`. They were built by hand, are tagged `ManagedBy=manual-claude`, and are **not** managed by Terraform or any other infrastructure-as-code (`docs/reference/AWS_DEPLOYMENT.md:119`).

### 8.3.1 Network and compute resources

| Resource | Bastion (`semoss-validate`) | SEMOSS (`semoss-original`) |
|---|---|---|
| VPC | `vpc-0203a3f4086e9f446` (`10.30.0.0/16`) | `vpc-0480f37577c05bef8` (`10.40.0.0/16`) |
| Public subnet | `subnet-02d3133be545da611` (`10.30.1.0/24`) | `subnet-065b4e888ae712bf8` (`10.40.1.0/24`) |
| Internet gateway | `igw-08a27d89640e0acb2` | `igw-0d6821497adad6f71` |
| Route table | `rtb-098eb3fbccc0a069a` (`0.0.0.0/0` to the IGW) | `rtb-0ff1b1be5850ad99b` (`0.0.0.0/0` to the IGW) |
| Security group | `sg-08df8632edaf1837d` | `sg-083dfca4a29bcd0db` (the scripts address it by name, `semoss-original-sg`) |
| Instance | `i-03c26184b8326941b` | `i-0dea0c6e27b9ad7c5` |
| Instance type | `t4g.large` (2 vCPU, 8 GiB) | `t4g.medium` (2 vCPU, 4 GiB) |
| Architecture | arm64 (Graviton) | arm64 (Graviton) |
| Availability zone | `us-east-1a` | `us-east-1a` |
| Private IP | `10.30.1.103` | `10.40.1.50` |
| Elastic IP | `184.194.161.26` (`eipalloc-0383e750f9cc03daa`) | `100.50.211.63` (`eipalloc-02b95d6b76c8ac8c3`) |
| AMI | `ami-0a157bd98d97a9589` (Amazon Linux 2023.12.20260909) | `ami-02c13950b5ec1f04e` (Amazon Linux 2023.12.20260914) |
| Root volume | `vol-0100b1721af9c2556`, 50 GiB `gp3`, unencrypted, deleted on termination | `vol-0b8441ce66ba02c4e`, 50 GiB `gp3`, unencrypted, deleted on termination |
| Instance metadata | IMDSv2 required | IMDSv2 required |
| Instance profile (IAM role) | None | None |
| Key pair | `semoss-validate` (shared) | `semoss-validate` (shared) |
| NAT gateway / load balancer | None | None |
| Launched | 2026-09-11 | 2026-09-15 (UTC) |

Sources: `docs/reference/AWS_DEPLOYMENT.md:121-135`; the security-group name default is `support-scripts/semoss-access.py:25`. The unencrypted root volume is tracked as [bastion-support#2](https://code.build.smoothglue.io/thoriva/bastion/bastion-support/-/issues/2) (`docs/reference/AWS_DEPLOYMENT.md:135`).

What "no instance profile" means in practice: nothing running on the instances can call AWS APIs with instance credentials. All AWS calls in the runbooks are made from an operator workstation with the `aws-code-deploy` profile (section 8.10), and the deployment itself "makes no AWS API calls" (`docs/reference/DEPLOYING_BASTION_DEV.md:38`). IMDSv2-required means the metadata service only answers session-token requests, which limits SSRF-style metadata theft; since there is no role attached there are no role credentials to steal in any case.

### 8.3.2 The test database (Bastion VPC only)

| Property | Value |
|---|---|
| Name | `bastion-test-db` |
| Engine | PostgreSQL 16.15 (RDS) |
| Class / storage | `db.t3.micro`, 20 GiB |
| Public access | Not publicly accessible |
| Security group | `sg-051c763edabf48579`, admits only bastion-dev |
| Created | 2026-10-05 |
| Contents | Test data, such as the `analytics_demo` database loaded by `support-scripts/analytics-demo.sql` |
| Master user | `bastion_admin`; its password is in AWS Secrets Manager (not reproduced here) |

Source: `docs/reference/AWS_DEPLOYMENT.md:137`. See [chapter 11](./11-guardrails-and-demo-data.md) for the demo data.

### 8.3.3 Security groups and their rules

| Port | Bastion `sg-08df8632edaf1837d` | SEMOSS `sg-083dfca4a29bcd0db` | Purpose |
|---|---|---|---|
| 443/tcp | `0.0.0.0/0` | Named IPv4 allowlist, managed with `semoss-access.py` | Application over HTTPS |
| 80/tcp | `0.0.0.0/0` | `0.0.0.0/0` | HTTPS redirect and Let's Encrypt certificate validation |
| 22/tcp | Operators' `/32` addresses, named rules | Operators' `/32` addresses, named rules (`semoss-access.py`) | SSH as `ec2-user` |
| Egress | Unrestricted | Unrestricted | Image pulls, Playwright downloads, ACME, etc. |

| Port | `bastion-test-db` `sg-051c763edabf48579` |
|---|---|
| PostgreSQL | Admits only bastion-dev |

Sources: `docs/reference/AWS_DEPLOYMENT.md:139-147`, `:137`, `:211`.

How the named rules work: each ingress rule carries a description of the form `semoss-access: <name>` (for example `semoss-access: rk`), and `semoss-access.py add <name> <ip>` only ever replaces the rule carrying that name, so it never removes another operator's address (`docs/reference/AWS_DEPLOYMENT.md:223`). AWS caps a rule description at 255 characters, so roughly ten people can share one IP rule (`support-scripts/semoss-access.py:30-31`). `./support-scripts/semoss-access.py list` shows the SEMOSS HTTPS allowlist; prefix `SEMOSS_PORT=22` for SSH rules (`docs/reference/AWS_DEPLOYMENT.md:147`). The Bastion SSH rule is driven by `support-scripts/bastion-dev-ssh-access.sh`, which calls `semoss-access.py` with `SEMOSS_GROUP=sg-08df8632edaf1837d SEMOSS_PORT=22` (`support-scripts/bastion-dev-ssh-access.sh:14-24`).

### 8.3.4 IAM and credentials

| Item | Value | Source |
|---|---|---|
| IAM user | `aws-code-deploy` in account `258167965383` | `docs/reference/AWS_DEPLOYMENT.md:207` |
| CLI profile | `aws-code-deploy` (long-term access keys) | `docs/reference/AWS_DEPLOYMENT.md:207` |
| MFA | No longer required: on 2026-11-02 the long-term keys alone ran EC2 describe calls, security-group rule changes and an EBS snapshot | `docs/reference/AWS_DEPLOYMENT.md:207` |
| Retired profiles | `aws-code-deploy-mfa` (session profile and its MFA refresh); `nexus-new` and `nexus-mfa` no longer authenticate | `docs/reference/AWS_DEPLOYMENT.md:207` |
| Override in scripts | `SEMOSS_AWS_PROFILE` selects another profile | `support-scripts/bastion-dev-ssh-access.sh:6-7`, `:15` |
| Instance role | None (no instance profile) | `docs/reference/AWS_DEPLOYMENT.md:135` |
| SSH key | `~/.ssh/semoss-validate.pem`, permissions `600`, user `ec2-user` | `docs/reference/DEPLOYING_BASTION_DEV.md:37`, `docs/reference/AWS_DEPLOYMENT.md:145` |
| Secrets on the instance | `~/build/.env` holds `HOST` and the PostgreSQL password; treat as a secret | `docs/reference/AWS_DEPLOYMENT.md:171` |
| RDS master password | AWS Secrets Manager | `docs/reference/AWS_DEPLOYMENT.md:137` |

## 8.4 Network path

The documented request path is (`docs/reference/AWS_DEPLOYMENT.md:151-154`):

`browser -HTTPS-> <name>.thoriva.com -> Elastic IP -> internet gateway -> security group -> Caddy :443 -proxy-> semoss (Tomcat) :8080 -JDBC-> postgres :5432`

| Hop | What it does | Source |
|---|---|---|
| DNS | GoDaddy A record, TTL 600 s, resolves the name to the Elastic IP | `docs/reference/AWS_DEPLOYMENT.md:260` |
| Elastic IP / IGW | Public entry; single public subnet, no NAT, no load balancer | `docs/reference/AWS_DEPLOYMENT.md:135` |
| Security group | Filters 443/80/22 as in 8.3.3 | `docs/reference/AWS_DEPLOYMENT.md:141-145` |
| Caddy | The only container that publishes host ports; terminates TLS, applies the deny rules and cache headers, reverse-proxies to `semoss:8080` | `docs/reference/AWS_DEPLOYMENT.md:156`, `docs/reference/EDGE_HARDENING.md:44-62` |
| semoss | Tomcat on 8080, reachable only on the Docker network; serves `/Monolith` (API) and the `SemossWeb` webapp at both `/` and `/SemossWeb/` | `docs/reference/EDGE_HARDENING.md:19-25` |
| postgres | System databases over JDBC on 5432, also only on the Docker network | `docs/reference/AWS_DEPLOYMENT.md:153` |

### Request sequence

```mermaid
sequenceDiagram
  autonumber
  participant B as Browser
  participant D as GoDaddy DNS
  participant C as Caddy 443
  participant S as semoss Tomcat 8080
  participant P as postgres 5432
  B->>D: A record for bastion-dev.thoriva.com
  D-->>B: 184.194.161.26 (TTL 600)
  B->>C: TLS handshake, Let's Encrypt certificate
  B->>C: GET /packages/client/dist/index.html
  C->>C: deny-list matchers, then Cache-Control no-cache header
  C->>S: reverse_proxy semoss 8080
  S-->>C: index.html with hashed asset names
  C-->>B: 200 plus Cache-Control no-cache
  B->>C: GET /pnpm-lock.yaml
  C-->>B: 404 from source_by_extension, never reaches Tomcat
  B->>C: GET /Monolith/api/config
  C->>S: proxied, Monolith paths are exempt from the extension rule
  S->>P: JDBC query on a system database
  P-->>S: rows
  S-->>C: JSON with setupRequired and version
  C-->>B: 200
```

Sources: `docs/reference/AWS_DEPLOYMENT.md:151-157`, `docs/reference/EDGE_HARDENING.md:44-76`.

## 8.5 DNS and hostnames

| Environment | Hostname | Fallback name | Target |
|---|---|---|---|
| Bastion | `bastion-dev.thoriva.com` | `184-194-161-26.sslip.io` | EIP `184.194.161.26` |
| SEMOSS | `semoss.thoriva.com` | `100-50-211-63.sslip.io` | EIP `100.50.211.63` |
| Bastion app portals | `apps.bastion-dev.thoriva.com` | None | Bastion's EIP; own Caddy site block |

Source: `docs/reference/AWS_DEPLOYMENT.md:252-262`.

| Aspect | Detail | Source |
|---|---|---|
| DNS host | GoDaddy, name servers `ns29.domaincontrol.com`, `ns30.domaincontrol.com` | `docs/reference/AWS_DEPLOYMENT.md:260` |
| Record type and TTL | A record, 600 seconds | `docs/reference/AWS_DEPLOYMENT.md:260` |
| CAA | `thoriva.com` has a CAA record that allows Let's Encrypt to issue | `docs/reference/AWS_DEPLOYMENT.md:260` |
| Fallback names | `sslip.io` names resolve to the IP embedded in the name, so old links work without DNS | `docs/reference/AWS_DEPLOYMENT.md:260` |
| Caddy site address | `{$HOST}, <fallback> {`; `HOST` in `.env` is the `thoriva.com` name, so post-sign-in redirects use it | `docs/reference/AWS_DEPLOYMENT.md:260`, `docs/reference/EDGE_HARDENING.md:45`, `:69` |
| Portal host | `apps.bastion-dev.thoriva.com` added 2026-11-12 for `PORTAL_ORIGIN`; Caddyfile backup `Caddyfile.bak-20261112-150332` | `docs/reference/AWS_DEPLOYMENT.md:262`, `docs/reference/EDGE_HARDENING.md:67` |

### Adding a `thoriva.com` hostname

| Step | Action | Why |
|---|---|---|
| 1 | In GoDaddy, add an **A** record with the label only (e.g. `semoss`), value the EIP, TTL 600 | GoDaddy appends `thoriva.com` |
| 2 | Wait until `dig +short A <label>.thoriva.com @ns29.domaincontrol.com` returns the EIP | Let's Encrypt blocks a hostname for an hour after five failed validations, so don't touch Caddy before DNS is live |
| 3 | On the instance in `~/build`, add the old name to the Caddyfile site address after `{$HOST},` and set `HOST` in `.env` to the new name | Keeps the old name serving and makes redirects use the new one |
| 4 | `docker compose up -d`, then `curl -sI https://<label>.thoriva.com/` | Changing `HOST` recreates `semoss` and `caddy` (about 30 s); volume data is unaffected |

Source: `docs/reference/AWS_DEPLOYMENT.md:264-269`.

## 8.6 TLS

| Aspect | Detail | Source |
|---|---|---|
| Issuer | Let's Encrypt, obtained and renewed automatically by Caddy | `docs/reference/AWS_DEPLOYMENT.md:156` |
| Validation | Over port 80, which is open to `0.0.0.0/0` on both security groups | `docs/reference/AWS_DEPLOYMENT.md:144`, `:156` |
| Validity at last check | On 2026-11-12 the two main certificates ran to 2026-12-15 | `docs/reference/AWS_DEPLOYMENT.md:156` |
| Certificate storage | A named Caddy volume; `docker compose down -v` deletes it along with everything else | `docs/reference/AWS_DEPLOYMENT.md:194` |
| Rate-limit hazard | Five failed validations block a hostname for an hour | `docs/reference/AWS_DEPLOYMENT.md:267` |
| CAA | Allows Let's Encrypt | `docs/reference/AWS_DEPLOYMENT.md:260` |

Renewal depends on port 80 staying open and DNS still pointing at the EIP; if either breaks, the 2026-12-15 expiry is when users would notice.

## 8.7 Containers, images and versions

### 8.7.1 Containers

| Container | Image (Bastion) | Image (SEMOSS) | Ports | Restart | Role |
|---|---|---|---|---|---|
| `caddy` | `caddy:2-alpine` (Caddy 2.11.4) | `caddy:2-alpine` | Publishes host 80 and 443 | `always` | TLS, deny rules, cache headers, reverse proxy |
| `semoss` | `semoss:validate` (built on the instance) | `quay.io/semoss/semoss:6.0.0-ubuntu22` | 8080 on the Docker network only | `always` | Tomcat with `Monolith` and `SemossWeb` |
| `postgres` | `postgres:18` (PostgreSQL 18.6) | `postgres:18` | 5432 on the Docker network only | `always` | All SEMOSS system databases |

Sources: `docs/reference/AWS_DEPLOYMENT.md:156-162`; container names from the commands at `:190-191`, `docs/reference/DEPLOYING_BASTION_DEV.md:172`, and `support-scripts/deploy-bastion-dev.sh:168-169`.

### 8.7.2 Images and runtime versions

| Item | Value | Source |
|---|---|---|
| Base image (current) | `quay.io/semoss/semoss:6.0.0-ubuntu22`, pinned by digest `sha256:f108b73b3471e7a1904b3f34f4f0df8a4e8a5d35fe12d83cbc4dd862844ec885` in SEMOSS's `docker-compose.yml` and Bastion's `Dockerfile`; multi-arch, the instances run arm64 | `docs/reference/AWS_DEPLOYMENT.md:39-40` |
| Built / version | 2026-11-01; `/Monolith/api/config` reports `version` `6.0.0` | `docs/reference/AWS_DEPLOYMENT.md:41` |
| Runtime | Tomcat 11.0.27, Java 25.0.5, Python 3.14.10, H2 2.4.240, PostgreSQL 18.6, Ubuntu 22.04 | `docs/reference/AWS_DEPLOYMENT.md:42` |
| Upstream tags | `v6.0.0`: Semoss `dc3976e3fe`, Monolith `e6e5ce61`, semoss-ui `5e202bdbaa` | `docs/reference/AWS_DEPLOYMENT.md:44` |
| Previous base | `quay.io/semoss/semoss-dev:6.0.0-SNAPSHOT-ubuntu22-2026-09-10` (`sha256:bf009bb19c5cb8d04b4ab95bcd078bcb0fe6f43ded8e296a8ee8a58c41efa00f`): SEMOSS until 2026-11-02, Bastion until 2026-11-05; its Tomcat was 11.0.24 | `docs/reference/AWS_DEPLOYMENT.md:46`, `support-scripts/deploy-bastion-dev.sh:171-172` |
| Candidate next base | `quay.io/semoss/semoss-dev:6.1.0-SNAPSHOT-ubuntu22-2026-11-17@sha256:c00531641fa5c8245304673e0a96a4066320cd336a35df936ed765531b814a8e`, already tagged on bastion-dev | `docs/reference/DEPLOYING_BASTION_DEV.md:183` |
| Bastion image | `semoss:validate`, `docker build -t semoss:validate .` in `~/build` | `docs/reference/AWS_DEPLOYMENT.md:162`, `:235` |
| Host OS | Amazon Linux 2023 (arm64) | `docs/reference/AWS_DEPLOYMENT.md:161` |
| Docker | Docker Engine 25.0.16, Docker Compose 2.39.1 | `docs/reference/AWS_DEPLOYMENT.md:161` |

`docker system df` reports the upstream image as reclaimable because no container runs it directly. Keep it: `semoss:validate` is built on its layers, so deleting it frees nothing and forces a re-pull (`docs/reference/AWS_DEPLOYMENT.md:237`). The deploy script re-tags each base image under its own name so the image prune does not delete it, because Quay prunes snapshot tags and a lost snapshot cannot be pulled again (`support-scripts/deploy-bastion-dev.sh:222-226`, `docs/reference/DEPLOYING_BASTION_DEV.md:175`, `docs/reference/AWS_DEPLOYMENT.md:111`).

### 8.7.3 How `semoss:validate` is layered

`semoss:validate` is the upstream image plus a few `COPY` and `RUN` lines in `~/build/Dockerfile`. The chapter-7 pipeline ([chapter 7](./07-build-and-deployment-pipeline.md)) produces the inputs; here is what each line contributes.

| Dockerfile content | Managed by | Effect | Source |
|---|---|---|---|
| `FROM <base image by digest>` | `deploy-bastion-dev.sh` (rewritten every deploy, or to `BASE_IMAGE`) | The upstream 6.0.0 image | `support-scripts/deploy-bastion-dev.sh:173` |
| `COPY` of `classes/` over `WEB-INF/classes` | Script (Tomcat path rewritten to `${TOMCAT_HOME}`) | Bastion's compiled server and engine classes shadow the image's | `docs/reference/DEPLOYING_BASTION_DEV.md:27`, `:105` |
| `COPY` of `dist/` | Script (path rewritten) | Bastion client served at `/packages/client/dist/` | `docs/reference/AWS_DEPLOYMENT.md:50` |
| `COPY --chown=1001:1001 engine-overlay/ /opt/semosshome/` | Script (added on first run, or widened from the older `py-overlay` line) | Bastion's `py/`, `meta/`, `project/` files | `support-scripts/deploy-bastion-dev.sh:176-181` |
| `RUN printf "NOTIFICATION_DATABASE_ENABLED\ttrue\n" >> /opt/semosshome/RDF_Map.prop` | Script (added once) | Enables the in-app notification bell | `support-scripts/deploy-bastion-dev.sh:174-175` |
| `COPY` of `playground-dist/` | Hand (not managed) | Frozen build of the retired Playground | `docs/reference/DEPLOYING_BASTION_DEV.md:31` |
| `COPY` of `desktop-dist/` | Hand | Bastion Desktop DMG | `docs/reference/DEPLOYING_BASTION_DEV.md:31` |
| `PORTAL_ORIGIN=https://apps.bastion-dev.thoriva.com` | Hand (since 2026-11-12) | Serves app portals from their own host; needs bastion-server `f97db5b8` or later | `docs/reference/DEPLOYING_BASTION_DEV.md:31`, `:193` |

The exact `COPY` destination paths for `classes/` and `dist/` are not quoted in the documents; only that the script rewrites `/opt/apache-tomcat-<version>/` to `${TOMCAT_HOME}/` (`support-scripts/deploy-bastion-dev.sh:173`).

## 8.8 Named volumes and where data lives

Data lives in Docker named volumes prefixed `semoss-with-postgres_` (the compose project name). Anything not in a volume lives in the container's writable layer and resets when the container is recreated, which every deploy does to `semoss` (`docs/reference/AWS_DEPLOYMENT.md:158-159`, `docs/reference/DEPLOYING_BASTION_DEV.md:105`).

| Location | Kind | What lives there | Survives container recreate? | Source |
|---|---|---|---|---|
| `/opt/semosshome/user` | Named volume | Personal asset projects | Yes | `docs/reference/AWS_DEPLOYMENT.md:159` |
| `/opt/semosshome/room` | Named volume | Conversation rooms | Yes | `docs/reference/AWS_DEPLOYMENT.md:159` |
| `/opt/semosshome/project` | Named volume `semoss_project` | Platform projects (skills, MCP tool lists, React app template) plus user projects; hides the image's copy, so the deploy writes Bastion's `project/` files into it | Yes | `docs/reference/DEPLOYING_BASTION_DEV.md:29` |
| `/opt/semosshome/db` | Named volume (`db`) | `Notification.smss` and the Notification H2 database (`db/Notification/database.mv.db`), project insights H2 files, leftover `db/form_builder_engine` | Yes | `docs/reference/DEPLOYING_BASTION_DEV.md:103`, `:191`, `:299`, `docs/reference/AWS_DEPLOYMENT.md:248` |
| Other `semoss_*` volumes | Named volumes | Backed up as tarballs before upgrades; not individually listed | Yes | `docs/reference/AWS_DEPLOYMENT.md:244` |
| PostgreSQL data | Named volume | The eight SEMOSS system databases, created on first start by `init.sql` | Yes | `docs/reference/AWS_DEPLOYMENT.md:173`, `:248` |
| Caddy data | Named volume | Let's Encrypt certificates and account | Yes; lost only on `down -v` | `docs/reference/AWS_DEPLOYMENT.md:194` |
| `/etc/caddy/Caddyfile` | Read-only single-file bind mount of `~/build/Caddyfile` | Caddy configuration | Host file | `docs/reference/EDGE_HARDENING.md:41-42`, `docs/reference/AWS_DEPLOYMENT.md:187` |
| `$TOMCAT_HOME/logs` | Container layer | Tomcat logs | No | `docs/reference/AWS_DEPLOYMENT.md:159`, `:182` |
| Playwright browser cache | Container layer | About 1.5 GB of Chromium, Firefox and WebKit, downloaded on first browser automation or PDF export | No, re-downloaded after every recreate | `docs/reference/AWS_DEPLOYMENT.md:110`, `:159-160` |
| `RDF_Map.prop` and other startup-generated files | Image / container layer | Regenerated by the image's startup scripts | No | `docs/reference/AWS_DEPLOYMENT.md:159` |
| `bastion-test-db` | RDS | `analytics_demo` and other test data | Independent of the instance | `docs/reference/AWS_DEPLOYMENT.md:137` |

The full volume names are not listed in the documents; with the documented prefix, the project volume is presumably `semoss-with-postgres_semoss_project`, but confirm with `docker volume ls` before acting on it.

```mermaid
flowchart LR
  subgraph host["EC2 host, /home/ec2-user/build"]
    caddyfile["Caddyfile (bind mount, read-only)"]
    envf[".env (HOST, Postgres password)"]
    compose["docker-compose.yml"]
    initsql["init.sql"]
    inputs["Dockerfile, classes, dist, src, lib, engine-overlay, playground-dist, desktop-dist"]
  end
  subgraph img["Image semoss:validate"]
    base["quay.io/semoss/semoss:6.0.0-ubuntu22 layers"]
    over["Bastion layers: classes, dist, engine-overlay, notification RUN"]
  end
  subgraph vols["Named volumes semoss-with-postgres_*"]
    vuser["user: personal asset projects"]
    vroom["room: conversation rooms"]
    vproj["semoss_project: platform and user projects"]
    vdb["db: Notification smss and H2 files"]
    vpg["postgres data: eight system databases"]
    vcaddy["caddy data: certificates"]
  end
  subgraph ephem["Container layer, lost on recreate"]
    logs["Tomcat logs"]
    pw["Playwright browsers about 1.5 GB"]
  end
  inputs --> over
  base --> over
  over --> semossC["semoss container"]
  semossC --> vuser
  semossC --> vroom
  semossC --> vproj
  semossC --> vdb
  semossC --> logs
  semossC --> pw
  initsql --> pgC["postgres container"]
  pgC --> vpg
  caddyfile --> caddyC["caddy container"]
  caddyC --> vcaddy
  envf --> semossC
  envf --> caddyC
```

## 8.9 Files in `~/build`

Each instance keeps its deployment in `/home/ec2-user/build` (`docs/reference/AWS_DEPLOYMENT.md:166`).

| File or directory | Instances | Role | Written by | Source |
|---|---|---|---|---|
| `docker-compose.yml` | Both | Services, environment flags, volumes | Hand | `docs/reference/AWS_DEPLOYMENT.md:170` |
| `.env` | Both | `HOST` and the PostgreSQL password (secret) | Hand | `docs/reference/AWS_DEPLOYMENT.md:171` |
| `Caddyfile` | Both | Site address, reverse proxy, cache headers, deny rules (Bastion) | Hand; not version-controlled | `docs/reference/AWS_DEPLOYMENT.md:172`, `docs/reference/EDGE_HARDENING.md:142-145` |
| `init.sql` | Both | Creates the eight SEMOSS databases on first start | Hand | `docs/reference/AWS_DEPLOYMENT.md:173` |
| `Dockerfile` | Bastion | Builds `semoss:validate` | Script and hand (see 8.7.3) | `docs/reference/AWS_DEPLOYMENT.md:174` |
| `dist/` | Bastion | Client bundle | Script | `docs/reference/AWS_DEPLOYMENT.md:174`, `support-scripts/deploy-bastion-dev.sh:192` |
| `classes/` | Bastion | Compiled server and engine classes, the whole Bastion set | Script | `support-scripts/deploy-bastion-dev.sh:190` |
| `src/` | Bastion | The Java sources the classes were built from | Script | `support-scripts/deploy-bastion-dev.sh:191` |
| `lib/` | Bastion | AWS modules the image lacks, added to the compile classpath | Hand | `docs/reference/AWS_DEPLOYMENT.md:174`, `support-scripts/deploy-bastion-dev.sh:134` |
| `engine-overlay/` | Bastion | `py/`, `meta/`, `project/` overlay | Script | `support-scripts/deploy-bastion-dev.sh:193` |
| `py-overlay/` | Bastion | Older, Python-only overlay; kept so an old `Dockerfile` backup still rolls back | Left in place | `docs/reference/DEPLOYING_BASTION_DEV.md:29` |
| `playground-dist/` | Bastion | Frozen build of the retired Playground | Left as last deployed | `docs/reference/DEPLOYING_BASTION_DEV.md:31`, `:99` |
| `desktop-dist/` | Bastion | Bastion Desktop DMG | Hand | `docs/reference/AWS_DEPLOYMENT.md:174` |
| `DEPLOYED.log` | Bastion | Record of deployed refs | Script | `docs/reference/AWS_DEPLOYMENT.md:175`, `support-scripts/deploy-bastion-dev.sh:210-213` |
| `*.bak-<UTC timestamp>` | Bastion | Per-deploy backups of `classes`, `dist`, `src`, `engine-overlay`, `Dockerfile`, and `project.bak-<TS>.tgz`; hand backups such as `Caddyfile.bak-20260923-174504`, `Caddyfile.bak-20260925-153130`, `Caddyfile.bak-20261112-150332` | Script and hand | `docs/reference/DEPLOYING_BASTION_DEV.md:104`, `docs/reference/EDGE_HARDENING.md:65-67`, `:108` |
| `~/backups/v6-upgrade-20261102-211014/` | SEMOSS | Pre-6.0.0 backups (old compose file `docker-compose.yml.v5`, `pg_dumpall.sql.gz`, volume tarballs) | Hand | `docs/reference/AWS_DEPLOYMENT.md:250` |
| `~/backup-v6-20261105` | Bastion | Pre-6.0.0 `pg_dumpall` and `semoss_*` tars | Hand | `docs/reference/DEPLOYING_BASTION_DEV.md:303` |

`DEPLOYED.log` format: the documents disagree. `AWS_DEPLOYMENT.md` says "one line per deployed layer" (`:175`), the runbook says the script "records three lines" (`docs/reference/DEPLOYING_BASTION_DEV.md:106`) and tails three (`:67`). The script actually appends **two** lines per run, a `server` line that also carries the engine SHA, class count and overlay-file count, and a `client` line with the bundle name (`support-scripts/deploy-bastion-dev.sh:210-214`). Trust the script.

## 8.10 Day-2 operations

### 8.10.1 On the instance

| Task | Command | Notes | Source |
|---|---|---|---|
| Container state | `cd ~/build && docker compose ps` | | `docs/reference/AWS_DEPLOYMENT.md:180-181` |
| Server output | `docker compose logs -f semoss` | Tomcat's own logs are in `$TOMCAT_HOME/logs` inside the container | `docs/reference/AWS_DEPLOYMENT.md:182` |
| Errors since restart | `docker compose logs --since 10m semoss \| grep -E "SEVERE\|Exception" \| head` | | `docs/reference/DEPLOYING_BASTION_DEV.md:124` |
| Apply compose, `.env` or Caddyfile edits | `docker compose up -d` | Recreates changed containers only | `docs/reference/AWS_DEPLOYMENT.md:183` |
| Restart the server only | `docker compose restart semoss` | | `docs/reference/AWS_DEPLOYMENT.md:184` |
| Validate Caddyfile | `docker exec caddy caddy validate --config /etc/caddy/Caddyfile --adapter caddyfile` | Always before reload | `docs/reference/AWS_DEPLOYMENT.md:190` |
| Reload Caddy, zero downtime | `docker exec caddy caddy reload --config /etc/caddy/Caddyfile --adapter caddyfile` | Does not restart the container | `docs/reference/AWS_DEPLOYMENT.md:191`, `docs/reference/EDGE_HARDENING.md:100-106` |
| Remove containers, keep data | `docker compose down` | Named volumes stay | `docs/reference/AWS_DEPLOYMENT.md:194` |
| **Destroy everything** | `docker compose down -v` | Deletes every named volume, all application data and Caddy's certificates. Do not run. | `docs/reference/AWS_DEPLOYMENT.md:194` |
| What is deployed | `tail -3 ~/build/DEPLOYED.log` | Two lines per deploy (see 8.9) | `docs/reference/DEPLOYING_BASTION_DEV.md:67` |
| Image build time | `docker images semoss:validate` | Confirms the image rebuilt | `docs/reference/DEPLOYING_BASTION_DEV.md:158` |
| Backups left | `ls -d ~/build/*.bak-*` | Only the last three of each kind are kept | `docs/reference/DEPLOYING_BASTION_DEV.md:141` |

Edit the Caddyfile **in place**: it is bind-mounted as a single file, so a new file put in its place is not seen by the container (`docs/reference/AWS_DEPLOYMENT.md:187`). In practice that means an editor that writes into the existing file; tools that write a new file and rename it over the old one (GNU `sed -i`, `mv`) replace the inode, and the container keeps reading the old content (general Docker bind-mount behaviour, not stated in the repository). Back it up first as `Caddyfile.bak-<timestamp>` (`docs/reference/EDGE_HARDENING.md:108-109`).

### 8.10.2 From a workstation

```sh
aws ec2 stop-instances  --profile aws-code-deploy --region us-east-1 --instance-ids i-03c26184b8326941b i-0dea0c6e27b9ad7c5
aws ec2 start-instances --profile aws-code-deploy --region us-east-1 --instance-ids i-03c26184b8326941b i-0dea0c6e27b9ad7c5
```

Stopping keeps the Elastic IPs, volumes and data (`docs/reference/AWS_DEPLOYMENT.md:196-203`). All three containers use `restart: always`, so they come back with Docker when an instance starts (`docs/reference/AWS_DEPLOYMENT.md:158`).

## 8.11 Access for users and operators

### 8.11.1 Application access

| | Bastion | SEMOSS |
|---|---|---|
| Network | Any address | Allowlisted public IPv4 only |
| How to get in | Ask a Bastion administrator to create an account | 1) get your public IPv4 from `https://checkip.amazonaws.com` (not a `192.168.x.x` / `10.x.x.x` LAN address); 2) send it to your lead, who adds it with `semoss-access.py`; 3) open the URL and register |
| Address changes | n/a | Send the new address; adding it replaces your old one. Anyone behind the same public address can also reach SEMOSS |

Source: `docs/reference/AWS_DEPLOYMENT.md:68-82`.

Signing in on both: use the **username**, not the email address; usernames are case-sensitive. Passwords need an uppercase letter, a lowercase letter, a digit and one of `! @ # $ % ^ & *`. Change a password in the app or with `POST /Monolith/api/auth/user/changePassword`. Password-reset email is not configured on either server, so there is no self-service reset (`docs/reference/AWS_DEPLOYMENT.md:84-91`).

### 8.11.2 SSH allowlisting

Port 22 on both security groups is open only to operators' `/32` addresses, so SSH times out as soon as your public IPv4 changes (`docs/reference/AWS_DEPLOYMENT.md:211`).

| Environment | Command (from the `bastion-support` root) | What it does | Source |
|---|---|---|---|
| bastion-dev | `./support-scripts/bastion-dev-ssh-access.sh` | Reads your IP from `checkip.amazonaws.com`, moves the port-22 rule named after `whoami` (or `BASTION_SSH_NAME`) on `sg-08df8632edaf1837d` to it, then proves SSH works | `docs/reference/AWS_DEPLOYMENT.md:211-215`, `support-scripts/bastion-dev-ssh-access.sh:14-31` |
| SEMOSS SSH | `SEMOSS_PORT=22 ./support-scripts/semoss-access.py add "<your name>" "$(curl -s https://checkip.amazonaws.com)"` | Moves your named SSH rule | `docs/reference/AWS_DEPLOYMENT.md:217-221` |
| SEMOSS HTTPS | Same without `SEMOSS_PORT=22` | Moves your named 443 rule | `docs/reference/AWS_DEPLOYMENT.md:217` |
| Old unnamed rule | `aws ec2 revoke-security-group-ingress --group-id sg-08df8632edaf1837d --protocol tcp --port 22 --cidr <old-ip>/32 --region us-east-1 --profile aws-code-deploy` | Rules added by hand have no name; the first `add` adopts the one at your current address, but an old unnamed one must be revoked by hand after adding the new one | `docs/reference/AWS_DEPLOYMENT.md:223-227` |

Then SSH as `ssh -i ~/.ssh/semoss-validate.pem ec2-user@184.194.161.26` for bastion-dev (`docs/reference/DEPLOYING_BASTION_DEV.md:67`). Script internals are in [chapter 10](./10-script-reference.md).

## 8.12 Rebuilding the Bastion image by hand

`deploy-bastion-dev.sh` automates this ([chapter 9](./09-deploy-runbook-and-history.md)); the manual steps it replaces are (`docs/reference/AWS_DEPLOYMENT.md:229-235`):

1. Place a new client bundle in `~/build/dist/`, new classes in `~/build/classes/`, new engine files in `~/build/engine-overlay/`, or any of these.
2. Compile server classes in a throwaway container of the base image, against `WEB-INF/lib/*`, `WEB-INF/classes` and `~/build/lib` — never in the running `semoss` container, which carries earlier overlays.
3. `docker build -t semoss:validate .`, then `docker compose up -d`.

The 2026-11-18 client-only deployment was done this way (swap `dist`, rebuild) rather than by the script (`docs/reference/DEPLOYING_BASTION_DEV.md:206`).

## 8.13 Upgrading SEMOSS (the reference instance)

SEMOSS runs the upstream image unmodified, so an upgrade is a change to the `semoss` image line in `~/build/docker-compose.yml`. The 2026-11-02 upgrade from the 2026-09-10 snapshot to 6.0.0 took about a minute of downtime (`docs/reference/AWS_DEPLOYMENT.md:239-246`).

| Step | Action |
|---|---|
| 1 | Pull the new image while the old one keeps serving |
| 2 | `docker compose stop semoss`; back up: EBS snapshot of the root volume, `pg_dumpall`, a tarball of each `semoss_*` volume, saved with the old `docker-compose.yml` in `~/backups/v6-upgrade-<UTC timestamp>/` |
| 3 | Change the image line; `docker compose up -d semoss` |
| 4 | Check `/Monolith/api/config` reports the new `version` and `docker compose logs semoss` has no `SEVERE` or H2 errors |

H2 caveat: 6.0.0 moved H2 from 1.4.200 to 2.4.240 and refuses H2 1.x files. On SEMOSS every system database is in Postgres; the only H2 files were projects' insights databases, which 6.0.0 renames to `.h2v1` and recreates when each project first opens (only projects with a type and no saved insights), and an unregistered leftover, `db/form_builder_engine`, which nothing opens (`docs/reference/AWS_DEPLOYMENT.md:248`).

Rollback assets: snapshot `snap-007172b299a7faec4` and `~/backups/v6-upgrade-20261102-211014/`. Copy that folder's `docker-compose.yml.v5` over `~/build/docker-compose.yml` and `docker compose up -d semoss`. Because 6.0.0 added tables and columns, also restore `pg_dumpall.sql.gz` and the volume tarballs if the old version misbehaves; the snapshot is the last resort (`docs/reference/AWS_DEPLOYMENT.md:250`).

Bastion's own move to 6.0.0 (2026-11-05) and the general procedure for moving its base image are in [chapter 9](./09-deploy-runbook-and-history.md).

## 8.14 Tearing down an environment

Order matters; each step depends on the previous one (`docs/reference/AWS_DEPLOYMENT.md:271-284`). For Bastion, first delete `bastion-test-db`, then its DB subnet group and security group, because the database sits in Bastion's VPC.

| # | Step |
|---|---|
| 1 | Delete or repoint the GoDaddy A records (Bastion has `bastion-dev` and `apps.bastion-dev`), so no hostname points at an address someone else could be assigned |
| 2 | Disassociate and release the Elastic IP |
| 3 | Terminate the instance and wait for `terminated`; the root volume is deleted with it |
| 4 | Delete the environment's security group |
| 5 | Delete the subnet |
| 6 | Delete the route table |
| 7 | Detach and delete the internet gateway |
| 8 | Delete the VPC (also removes its default security group and main route table) |
| last | Delete the shared `semoss-validate` key pair only after both environments are gone |

## 8.15 Cost and risk notes

The documents give no cost figures; a 2026-09-15 commit removed the cost and risk tables from the AWS reference (`git log`: `6d27c14 docs: drop cost and risk tables from AWS deployment reference`). The risk statements that remain:

| Risk | Detail | Source |
|---|---|---|
| Not production, no backups | Single server each, no scheduled snapshots; only the one-off pre-6.0.0 copies exist. Don't keep anything you can't recreate | `docs/reference/AWS_DEPLOYMENT.md:108` |
| Manual updates | Merging code changes neither server; an operator rebuilds Bastion by hand | `docs/reference/AWS_DEPLOYMENT.md:109`, `docs/reference/DEPLOYING_BASTION_DEV.md:194` |
| Slow first browser action | First browser automation or PDF export downloads about 1.5 GB of browsers (a minute or two), again after each recreate; about 517 MB is Firefox and WebKit, which SEMOSS never launches | `docs/reference/AWS_DEPLOYMENT.md:110`, `:160` |
| Snapshot images disappear | Quay prunes `6.0.0-SNAPSHOT` builds; rollback relies on the instance's copy | `docs/reference/AWS_DEPLOYMENT.md:111` |
| Disk exhaustion | Before pruning, 574 backups (9 GB) and 155 old images (10 GB) filled 62% of the disk by 2026-10-22 | `docs/reference/DEPLOYING_BASTION_DEV.md:141` |
| Unencrypted root volumes | 50 GiB `gp3`, unencrypted, tracked as bastion-support#2 | `docs/reference/AWS_DEPLOYMENT.md:135` |
| Hand-built infrastructure | Tagged `ManagedBy=manual-claude`, no Terraform; rebuilding loses hand configuration such as the Caddyfile | `docs/reference/AWS_DEPLOYMENT.md:119`, `docs/reference/EDGE_HARDENING.md:142-145` |
| `down -v` | Deletes all data and certificates | `docs/reference/AWS_DEPLOYMENT.md:194` |
| Let's Encrypt lockout | One-hour block after five failed validations | `docs/reference/AWS_DEPLOYMENT.md:267` |
| Dangling DNS on teardown | A records must go first so a released EIP can't be taken over | `docs/reference/AWS_DEPLOYMENT.md:275` |
| Long-term keys without MFA | `aws-code-deploy` keys alone can change security groups and take snapshots | `docs/reference/AWS_DEPLOYMENT.md:207` |
| Shared public addresses | Everyone behind an allowlisted office or VPN address can reach SEMOSS | `docs/reference/AWS_DEPLOYMENT.md:82` |

## 8.16 Edge hardening on bastion-dev

### 8.16.1 The exposure

Tomcat serves `webapps/SemossWeb`, and on bastion-dev that directory is the whole `bastion-client` repository, not just the built bundles: the WAR is built with `warSourceDirectory=${basedir}` and an exclude list that stops at `node_modules`. The same webapp answers at `/` and `/SemossWeb/`, so each file leaked twice (`docs/reference/EDGE_HARDENING.md:17-25`). Before the rule, all of these returned 200 (`docs/reference/EDGE_HARDENING.md:27-34`):

| Path | What it gives away |
|---|---|
| `/pnpm-lock.yaml` | 601 KB: the complete dependency tree with versions |
| `/package.json`, `/turbo.json`, `/biome.json` | Build and tooling configuration |
| `/libs/**/*.ts`, `/libs/**/*.tsx` | TypeScript sources |
| `/AGENTS.md`, `/DESIGN.md`, `/README.md` | Internal engineering documentation |
| `/CODEOWNERS` | Team structure |
| `/artifact.zip` | A packaged build |

The dependency manifest is the most dangerous: it turns "find a vulnerable library" into a lookup (`docs/reference/EDGE_HARDENING.md:36-37`).

### 8.16.2 Controls, status and verification

The rule lives in `~/build/Caddyfile`, mounted read-only at `/etc/caddy/Caddyfile` in the `caddy` container; the copy of record is in `docs/reference/EDGE_HARDENING.md:44-63`.

| # | Control | Caddy matcher / mechanism | Effect | Status | How to verify | Source |
|---|---|---|---|---|---|---|
| 1 | Block source by extension | `@source_by_extension`: `path *.md *.json *.yaml *.yml *.ts *.tsx`, `not path /Monolith/*`, `respond 404` | Hides manifests, configs, docs and TS sources at any depth; API routes exempt | Live on bastion-dev since the 2026-09-23 change (pre-rule backup `Caddyfile.bak-20260923-174504`) | `/pnpm-lock.yaml`, `/SemossWeb/pnpm-lock.yaml`, `/AGENTS.md`, `/package.json` return 404 | `docs/reference/EDGE_HARDENING.md:46-50`, `:108` |
| 2 | Block source trees | `@source_trees path /libs/* /SemossWeb/libs/*`, `respond 404` | Whole `libs` tree hidden | Live | `/libs/ui/src/next/button.tsx` returns 404 | `docs/reference/EDGE_HARDENING.md:52-53` |
| 3 | Block named files | `@source_named path /CODEOWNERS /SemossWeb/CODEOWNERS /artifact.zip /SemossWeb/artifact.zip`, `respond 404` | Files with no blocked extension | Live | `/CODEOWNERS` returns 404 | `docs/reference/EDGE_HARDENING.md:55-56` |
| 4 | No-cache on bundle pages | `@bundle_html path /packages/*/dist/ /packages/*/dist/index.html` and the `/SemossWeb` equivalents, `header Cache-Control "no-cache"` | Browsers revalidate `index.html` against the `ETag` every load, so a deploy can't leave a cached page pointing at a deleted hashed asset. Hashed assets still cache | Live since 2026-09-25 (backup `Caddyfile.bak-20260925-153130`) | `curl -sI .../packages/client/dist/index.html` shows `Cache-Control: no-cache` | `docs/reference/EDGE_HARDENING.md:58-59`, `:65`, `docs/reference/AWS_DEPLOYMENT.md:157` |
| 5 | App portal site block | Second site block for `apps.bastion-dev.thoriva.com` | Serves portals from their own origin | Live since 2026-11-12 (backup `Caddyfile.bak-20261112-150332`); **not recorded** in the copy of record | Diff the live file against `EDGE_HARDENING.md` | `docs/reference/EDGE_HARDENING.md:67` |
| 6 | Only Caddy publishes ports | Compose: Tomcat 8080 and Postgres 5432 stay on the Docker network | Rules can't be bypassed from the internet | Live | `docker compose ps` shows ports only on `caddy` | `docs/reference/AWS_DEPLOYMENT.md:156` |
| 7 | TLS everywhere | Let's Encrypt via Caddy; port 80 only redirects and validates | | Live; certs to 2026-12-15 at 2026-11-12 | `curl -sI https://bastion-dev.thoriva.com/` | `docs/reference/AWS_DEPLOYMENT.md:144`, `:156` |
| 8 | SSH restricted | SG port 22 per-operator `/32`, named rules | | Live | `./support-scripts/semoss-access.py list` with `SEMOSS_PORT=22` (and `SEMOSS_GROUP` for bastion-dev) | `docs/reference/AWS_DEPLOYMENT.md:145-147` |
| 9 | No self-registration | Application setting | Accounts only via an administrator | Live on Bastion | Registration page unavailable | `docs/reference/AWS_DEPLOYMENT.md:72`, `:100` |
| 10 | IMDSv2, no instance role | EC2 settings | No instance credentials to steal | Live on both | `aws ec2 describe-instances` | `docs/reference/AWS_DEPLOYMENT.md:135` |
| 11 | Allow-listed client WAR | `bastion-client` `pom.xml` now packages only `index.html`, the four `dist` trees, `WEB-INF`, `META-INF` | The real fix | **Not effective on bastion-dev**: it runs the upstream image, which nobody has checked since 2026-11-05; assume it still carries the full tree | Inspect `webapps/SemossWeb` in the image | `docs/reference/EDGE_HARDENING.md:133-138` |
| 12 | SEMOSS reference instance | None | | **Not covered**; it runs the upstream client and has not been checked | Run the same probes against `semoss.thoriva.com` from an allowlisted address | `docs/reference/EDGE_HARDENING.md:146-147` |

Why a deny-list rather than an allow-list: a `dist` directory only ever contains `js`, `css`, `html`, `png`, `svg`, `jpg`, `gif` and `ttf`, so denying `.json`, `.md`, `.yaml`, `.ts`, `.tsx` cannot break the client, and excluding `/Monolith/*` keeps API routes safe (`docs/reference/EDGE_HARDENING.md:73-76`). An allow-list was tried first and took the client down for about 45 seconds. It passed `caddy validate` and `dist/index.html` returned 200, but `not path /packages/*/dist/*` did not match `dist/assets/index-<hash>.js`: **Caddy expands a trailing `/*` across subpaths, but a wildcard in the middle of a pattern does not cross `/`.** `/Monolith/*` worked and hid the problem. Use `path_regexp` when a wildcard is needed anywhere but the end (`docs/reference/EDGE_HARDENING.md:78-92`). The lesson: verify what must still load, using a real hashed asset rather than `index.html`, which a broken rule is most likely to keep serving (`docs/reference/EDGE_HARDENING.md:94-96`).

### 8.16.3 Changing the rule safely

1. Back up: `cp -a ~/build/Caddyfile ~/build/Caddyfile.bak-$(date -u +%Y%m%d-%H%M%S)` (naming per `docs/reference/EDGE_HARDENING.md:108`). Edit in place.
2. Validate, then reload (zero downtime): the two `docker exec caddy caddy ...` commands in 8.10.1 (`docs/reference/EDGE_HARDENING.md:100-106`).
3. Verify both directions from a workstation (`docs/reference/EDGE_HARDENING.md:111-125`):

```sh
# must be 404
for p in /pnpm-lock.yaml /SemossWeb/pnpm-lock.yaml /AGENTS.md /package.json \
         /libs/ui/src/next/button.tsx /CODEOWNERS; do
  printf '%s %s\n' "$(curl -s -o /dev/null -w '%{http_code}' https://bastion-dev.thoriva.com$p)" "$p"
done
# must be 200, including a real hashed asset
B=$(curl -s https://bastion-dev.thoriva.com/packages/client/dist/index.html | grep -o 'assets/index-[^"]*\.js' | head -1)
for p in / /packages/client/dist/index.html "/packages/client/dist/$B" /Monolith/api/config; do
  printf '%s %s\n' "$(curl -s -o /dev/null -w '%{http_code}' https://bastion-dev.thoriva.com$p)" "$p"
done
```

4. Roll back by restoring the backup and reloading again (`docs/reference/EDGE_HARDENING.md:108-109`).

### 8.16.4 Known gaps of the edge controls

| Gap | Consequence | Source |
|---|---|---|
| Mitigation only | Files remain in the image; anything reaching `semoss:8080` on the Docker network sees the whole tree | `docs/reference/EDGE_HARDENING.md:127-131` |
| Caddyfile not in version control | Exists only on the hand-built instance; rebuilding the box loses the rule silently; the doc's block is the copy of record and must be kept in step by hand | `docs/reference/EDGE_HARDENING.md:142-145` |
| Copy of record is stale | The 2026-11-12 `apps.bastion-dev` block is not in it | `docs/reference/EDGE_HARDENING.md:67` |
| SEMOSS instance unchecked | Upstream client may expose the same files | `docs/reference/EDGE_HARDENING.md:146-147` |
| CSRF filter commented out | `CustomRestCsrfPreventionFilter` is commented out on bastion-dev, where cookies also have no `SameSite` | `docs/reference/DEPLOYING_BASTION_DEV.md:237` |
| Extension list is finite | Only `.md .json .yaml .yml .ts .tsx`, `/libs/*` and four named files are blocked; other repository files (for example `.js`/`.mjs` config files or dotfiles outside `dist`) are not listed in the exposure table and have not been documented as checked | `docs/reference/EDGE_HARDENING.md:27-34`, `:46-56` (inference) |

## 8.17 Related chapters

| Topic | Chapter |
|---|---|
| Deploy runbook, rollback, base image moves, deployment record | [9](./09-deploy-runbook-and-history.md) |
| End-to-end pipeline | [7](./07-build-and-deployment-pipeline.md) |
| `deploy-bastion-dev.sh`, `bastion-dev-ssh-access.sh`, `semoss-access.py`, `check-overlay-api.sh` line by line | [10](./10-script-reference.md) |
| `bastion-test-db` and `analytics-demo.sql` | [11](./11-guardrails-and-demo-data.md) |
| Fork, branches and Bastion's changes vs 6.0.0 | [5](./05-fork-branch-and-release-management.md) |
| Gaps and risks across the repository | [14](./14-gaps-risks-and-open-questions.md) |
