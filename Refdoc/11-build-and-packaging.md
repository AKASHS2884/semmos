# 11 — Build and Packaging

This document explains how each repo is built, what artifacts are produced and how they are packaged. Container images are covered in [12-docker-containerization.md](12-docker-containerization.md); pipelines in [14-ci-cd.md](14-ci-cd.md).

Commands below were taken from the poms, `package.json` and scripts and were not executed during this analysis. Run them from the shell named.

Sources: `bastion-engine/pom.xml`, `bastion-server/pom.xml`, `libraries*.xml`, `bastion-client/package.json`, `turbo.json`, `pom.xml`, `.gitlab-ci.yml`, `_working/analysis-engine.md` §1, `analysis-server.md` §2, `analysis-client.md` §5.

## 1. Build order

```mermaid
flowchart LR
  A["1. bastion-engine<br/>mvn clean install"] --> B["2. bastion-server<br/>mvn clean package / install"]
  C["3. bastion-client<br/>pnpm install + pnpm build"]
  B --> D["4. Package for runtime<br/>local-monolith image, overlay, or WAR"]
  C --> D
```

The engine must be installed into the local Maven repository (`~/.m2`) before the server can build, because the server resolves `org.semoss:semoss:${ci.version}:shaded-dependencies`. The client is independent of both Java builds.

## 2. bastion-engine

### 2.1 Commands (PowerShell or Git Bash, in `C:\Bastion\bastion-engine`)

| Goal | Command |
| --- | --- |
| Build and install with unit tests | `mvn clean install` |
| Build and install without tests | `mvn clean install -DskipTests` |
| Run unit tests | `mvn test` |
| One test class | `mvn -Dtest=YearReactorUnitTests test` |
| Include legacy JUnit 4 and API suites | `mvn clean install -Dfullenv` |
| Release-style build (GPG, sources, javadoc, semosshome archive) | `mvn -s settings.xml deploy -P deploy` (needs GPG and publishing credentials) |

### 2.2 Artifacts (`target/`)

| Artifact | Contents | Used by |
| --- | --- | --- |
| `semoss-0.0.1-SNAPSHOT.jar` | Engine classes | — |
| `semoss-0.0.1-SNAPSHOT-shaded-dependencies.jar` | Engine classes + shaded Parquet, Hadoop, Athena and AWS SDK modules (`textract`, `transcribe`, `bedrock`, `secretsmanager`); `io.netty` and `software.amazon` relocated to `shaded.*` | Server WAR |
| `semoss-0.0.1-SNAPSHOT-tests.jar` | Test classes | — |
| `dependency-reduced-pom.xml` (repo root, git-ignored) | POM installed with the shaded artifact | Maven |
| `-P deploy` extras | sources JAR, javadoc JAR, semosshome tar.gz (`semosshome.xml` assembly) | upstream publishing |

### 2.3 Side effects of a build (know these before committing)

- `git-build-hook-maven-plugin` sets your local `core.hooksPath=hooks/` (commit-msg enforces conventional commits).
- The mycila license plugin rewrites license headers at `process-sources`.
- antrun rewrites `Log4j2Plugins.dat` in `src/main/resources` and writes `pom.properties` with the build date.
- Source encoding is `cp1252`.

### 2.4 Regenerating the Pixel parser

The parser in `src/prerna/sablecc2/` is generated from `src/postfix2.grammar` by SableCC. No Maven plugin does this; the regeneration procedure is not documented (`Unverified`). Treat the generated code as checked-in output.

## 3. bastion-server

### 3.1 Commands (in `C:\Bastion\bastion-server`)

| Goal | Command | Output |
| --- | --- | --- |
| Dev (fat) WAR | `mvn clean package` | `target/monolith-0.0.1-SNAPSHOT.war` (~730 jars in `WEB-INF/lib`) + exploded folder + `-classes.jar` |
| Without tests | `mvn clean package -DskipTests` | same |
| Install (for image scripts) | `mvn clean install -U -DskipTests=true` | same, plus `~/.m2` |
| FIPS WAR | `mvn clean package -P dev,fips` | WAR without BouncyCastle jars |
| Thin WAR + library tarballs | `mvn -s settings.xml deploy -P deploy` (or `package -P deploy` without publishing) | thin WAR (only `semoss-<ver>.jar` in `WEB-INF/lib`), `-libraries.tar.gz`, `-libraries-fips.tar.gz` |
| OpenAPI document | `scripts/generate-api [--semoss PATH] [--skip-semoss-install] [--sdk PATH]` (Git Bash) | `target/generator/openapi.json` |
| Tests | `mvn test`, `mvn -Dtest=PortalHostFilterTest test` | 127 test classes; on Windows ~11 failures from path separators and symlink privileges are expected |

Profile note: naming any profile disables the default `dev` profile, which is why FIPS uses `-P dev,fips`.

### 3.2 What is in the WAR

- `WEB-INF/classes` (server classes), `WEB-INF/lib` (engine shaded jar + dependencies), `WEB-INF/web.xml`.
- Only these `WebContent` folders: `accountLocked, error, login, logout, noUserFail, saml2, samlLogin, samlSPLogin, sessionCounterFail, setAdmin, share, startUpFail` (`pom.xml:254-267`).
- **The client SPA is not in the server WAR.**
- `WEB-INF/web.xml` from the repo contains Windows developer paths; container builds keep the base image's `web.xml` instead.

### 3.3 Thin WAR + library tarballs (why)

The `deploy` profile produces a WAR that is identical for standard and FIPS images, and ships third-party jars as a separate layer: `libraries.xml` (all jars except the semoss jar) and `libraries-fips.xml` (also excluding all BouncyCastle jars). Upstream image builds download these from Maven Central (`FIPS.README.md:45-72`). Bastion does not publish them.

## 4. bastion-client

### 4.1 Commands (Git Bash or PowerShell, in `C:\Bastion\bastion-client`)

| Goal | Command |
| --- | --- |
| Install (Node 24.x, pnpm 10.13.1 via corepack) | `pnpm install --frozen-lockfile` |
| Build everything (production) | `pnpm build` (`turbo run build`) |
| Build only the main client (and its libs) | `pnpm exec turbo run build --filter=@semoss/client` |
| Development build | `pnpm build:dev` |
| Type check (the Vite build does not type-check) | `pnpm lint:types` |
| Lint/format | `pnpm check`, `pnpm fix` |
| Design and import rules | `pnpm lint:design`, `pnpm lint:imports` |
| Tests | `pnpm test` or `pnpm --filter @semoss/client test` |
| Enterprise-usage into the engine | `ENGINE=../bastion-engine pnpm sync:enterprise-usage` (Git Bash) |
| Desktop app (macOS) | `pnpm --filter @semoss/desktop dist:mac` |
| Static WAR | `mvn -s settings.xml clean package -Dci.version=<ver>` after building the dists |

Turbo builds `libs/ui` and `libs/sdk` first (`dependsOn ^build`); caching is off (`cache: false`).

### 4.2 Artifacts

| Artifact | Contents | Where it goes |
| --- | --- | --- |
| `packages/client/dist/` | `index.html` (title Bastion), `assets/*.js` (chunks `vendor-react`, `vendor-react-router`, `vendor-mobx`, `vendor-xyflow`, `vendor-flexlayout`, `icon-assets`), `user-guide/` | Tomcat `webapps/SemossWeb/packages/client/dist/` |
| `packages/browser-automation/dist/`, `packages/enterprise-usage/dist/` | other apps | tarball; enterprise-usage via the engine project |
| `bastion-client-<VERSION>.tar.gz` (CI) | the three dists + root `index.html` | GitLab generic package registry |
| `target/semossweb-<ver>.war` (CI with `BUILD_WAR=true`) | allow-listed `index.html`, `packages/client/dist/**`, `packages/browser-automation/dist/**` | job artifact only |
| `packages/desktop/dist/Bastion.dmg` | Electron app (universal macOS) | served from `desktop-dist/` on bastion-dev |
| `.vsix`, CLI `dist/` | dev tools | — |

The build uses `base: "./"`, so the bundle works from any URL path; the runtime API prefix comes from `MODULE` baked at build time (default `/Monolith`).

## 5. Packaging options for a running system

| Option | What you build | Status |
| --- | --- | --- |
| A. Local image `local-monolith` | engine + server WAR layered on `quay.io/semoss/semoss-dev:6.1.0-SNAPSHOT-ubuntu22-latest` | Exists (`bastion-server/local-docker-testing`) |
| B. Overlay on an upstream image | changed classes and files compiled on the host into `semoss:validate` | Exists (bastion-dev, `deploy-bastion-dev.sh`) |
| C. Plain Tomcat | `Monolith` WAR + client dist (or client WAR) on Tomcat 11 + a SEMOSS home | Possible, not scripted (`Unverified` recipe in [13](13-local-development.md)) |
| D. Full Bastion image from CI | Bastion WAR + client tarball + engine home deltas, pushed to a registry | Not implemented — recommended in [15](15-deployment-dev-and-aws.md) |

## 6. Known build issues

| Issue | Workaround |
| --- | --- |
| Scripts and pom assume `../Semoss` and `../Monolith` sibling folders | Create junctions (`New-Item -ItemType Junction -Path C:\Bastion\Semoss -Target C:\Bastion\bastion-engine`, same for `Monolith`) or pass `--semoss` / env overrides |
| CRLF line endings break `.sh` scripts in Git Bash (`core.autocrlf=true`) | `git config core.autocrlf input` and re-checkout, or `dos2unix` |
| Upstream Nexus `maven.semoss.org` is required for some artifacts (`semoss-jdbc`, a JanusGraph snapshot) | Keep network access; consider mirroring |
| Java 21 compile vs JDK 25 runtime | Build with JDK 21; images run 25 |
| Client `.nvmrc` says 24.4; docs and scripts use 24.18.0 | Use 24.18.0 (`fnm exec --using=24.18.0 -- ...`) |
