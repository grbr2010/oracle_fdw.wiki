# Continuous Integration and Automated Testing

<cite>
**Referenced Files in This Document**   
- [ci.yml](file://.github/workflows/ci.yml)
- [install-postgres.sh](file://.github/ci/install-postgres.sh)
- [install-oracle-client.sh](file://.github/ci/install-oracle-client.sh)
- [setup-oracle.sh](file://.github/ci/setup-oracle.sh)
- [start-postgres.sh](file://.github/ci/start-postgres.sh)
- [oracle_setup.sql](file://.github/ci/oracle_setup.sql)
- [Makefile](file://Makefile)
- [README.oracle_fdw](file://README.oracle_fdw)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Project Structure](#project-structure)
3. [Core Components](#core-components)
4. [Architecture Overview](#architecture-overview)
5. [Detailed Component Analysis](#detailed-component-analysis)
6. [Dependency Analysis](#dependency-analysis)
7. [Performance Considerations](#performance-considerations)
8. [Troubleshooting Guide](#troubleshooting-guide)
9. [Conclusion](#conclusion)
10. [Appendices](#appendices)

## Introduction
This document explains the continuous integration setup for testing the Oracle Foreign Data Wrapper (FDW). The pipeline compiles and installs the extension, provisions an Oracle database service, initializes test data, starts PostgreSQL, and runs the full regression suite across a matrix of PostgreSQL and Oracle versions. It also documents how the build uses the project’s Makefile and PGXS infrastructure, how Oracle client libraries are installed, and how failures are diagnosed and reported through GitHub Actions artifacts.

The repository is a fork that adds remote query capabilities to Oracle FDW; CI validates these changes by exercising the extension against real Oracle instances.

**Section sources**
- [README.oracle_fdw:1-120](file://README.oracle_fdw#L1-L120)

## Project Structure
CI configuration lives under `.github/workflows` and `.github/ci`. The workflow orchestrates installation, environment provisioning, compilation, initialization, and regression testing. Supporting scripts handle PostgreSQL and Oracle setup, while SQL files initialize Oracle schema objects required by the tests.

```mermaid
graph TB
  A[".github/workflows/ci.yml"] --> B[".github/ci/install-postgres.sh"]
  A --> C[".github/ci/install-oracle-client.sh"]
  A --> D[".github/ci/setup-oracle.sh"]
  A --> E[".github/ci/start-postgres.sh"]
  D --> F[".github/ci/oracle_setup.sql"]
  A --> G["Makefile"]
  subgraph "Runner Environment"
    H["PostgreSQL Server"]
    I["Oracle Database Service"]
    J["Extension Build Artifacts"]
  end
  B --> H
  C --> J
  D --> I
  E --> H
  G --> J
```

**Diagram sources**
- [ci.yml:1-125](file://.github/workflows/ci.yml#L1-L125)
- [install-postgres.sh:1-12](file://.github/ci/install-postgres.sh#L1-L12)
- [install-oracle-client.sh:1-20](file://.github/ci/install-oracle-client.sh#L1-L20)
- [setup-oracle.sh:1-17](file://.github/ci/setup-oracle.sh#L1-L17)
- [start-postgres.sh:1-11](file://.github/ci/start-postgres.sh#L1-L11)
- [oracle_setup.sql:1-12](file://.github/ci/oracle_setup.sql#L1-L12)
- [Makefile:1-42](file://Makefile#L1-L42)

**Section sources**
- [ci.yml:1-125](file://.github/workflows/ci.yml#L1-L125)

## Core Components
- Workflow definition: triggers, concurrency control, job matrix, services, environment variables, steps, and artifact upload.
- PostgreSQL installer script: configures the PGDG APT repository and installs PostgreSQL, server headers, PostGIS, and runtime dependencies.
- Oracle Instant Client installer: downloads basic lite and SDK ZIPs from Oracle, sets `ORACLE_HOME`, and updates the dynamic linker.
- Oracle setup script: executes SQL via `sqlplus` inside the container to create the SCOTT user and grant privileges needed by regression tests.
- PostgreSQL startup script: initializes the data directory, exports connection parameters, starts the server, and verifies the extension can be loaded.
- Regression driver: the Makefile defines the regression suite name and ordering.

**Section sources**
- [ci.yml:1-125](file://.github/workflows/ci.yml#L1-L125)
- [install-postgres.sh:1-12](file://.github/ci/install-postgres.sh#L1-L12)
- [install-oracle-client.sh:1-20](file://.github/ci/install-oracle-client.sh#L1-L20)
- [setup-oracle.sh:1-17](file://.github/ci/setup-oracle.sh#L1-L17)
- [start-postgres.sh:1-11](file://.github/ci/start-postgres.sh#L1-L11)
- [Makefile:1-42](file://Makefile#L1-L42)

## Architecture Overview
The CI workflow runs on Ubuntu 22.04 runners. Each matrix job spins up an Oracle service container, installs PostgreSQL and Oracle Instant Client, builds and installs the extension, initializes Oracle test data, starts PostgreSQL, and finally executes the regression suite.

```mermaid
sequenceDiagram
  participant GH as "GitHub Actions"
  participant WF as "Workflow Job"
  participant PG as "PostgreSQL Installer"
  participant IC as "Instant Client Installer"
  participant ORA as "Oracle Service Container"
  participant INIT as "Oracle Setup Script"
  participant PGS as "PostgreSQL Startup Script"
  participant REG as "Regression Suite"

  GH->>WF: "Trigger push or pull_request"
  WF->>PG: "Install PostgreSQL and PostGIS"
  WF->>IC: "Install Oracle Instant Client"
  WF->>ORA: "Start Oracle service container"
  WF->>INIT: "Initialize Oracle test data"
  INIT->>ORA: "Execute SQL*Plus commands"
  WF->>PGS: "Initialize and start PostgreSQL"
  PGS->>REG: "Run regression tests"
  REG-->>WF: "Write regression output and diffs"
  WF-->>GH: "Upload failure artifacts"
```

**Diagram sources**
- [ci.yml:1-125](file://.github/workflows/ci.yml#L1-L125)
- [install-postgres.sh:1-12](file://.github/ci/install-postgres.sh#L1-L12)
- [install-oracle-client.sh:1-20](file://.github/ci/install-oracle-client.sh#L1-L20)
- [setup-oracle.sh:1-17](file://.github/ci/setup-oracle.sh#L1-L17)
- [start-postgres.sh:1-11](file://.github/ci/start-postgres.sh#L1-L11)

## Detailed Component Analysis

### CI Workflow Configuration
The workflow performs the following high-level tasks:
- Triggers on pushes and pull requests.
- Uses concurrency groups so newer commits cancel older runs for the same branch or pull request.
- Defines a single regression job with a matrix of PostgreSQL and Oracle combinations.
- Runs on `ubuntu-22.04` with a 45-minute timeout.
- Starts an Oracle service container using a healthcheck.
- Installs PostgreSQL, PostGIS, and Oracle Instant Client.
- Builds and installs the extension using PGXS.
- Initializes Oracle test data.
- Starts PostgreSQL and loads the extension.
- Runs `make installcheck`.
- Collects logs and uploads failure artifacts.

Matrix configurations:
- PostgreSQL 18 with Oracle XE 21.3.0-faststart and Oracle client 19.32.0.0.0.
- PostgreSQL 18 with Oracle Free 23.26.3-faststart and Oracle client 23.26.3.0.0.

Environment variables:
- `PG_VERSION`: selected PostgreSQL major version.
- `ORACLE_SERVICE`: PDB service name used by the Oracle image.
- `ORACLE_CLIENT`: Oracle Instant Client version string.
- `PGPORT`: port for the local PostgreSQL instance.
- `PGHOST`: Unix socket path for libpq.

Service configuration:
- Oracle container exposes port 1521 to the runner host.
- Healthcheck uses `healthcheck.sh` with retries and intervals tuned for container readiness.

```mermaid
flowchart TD
  Start(["Workflow Start"]) --> Trigger{"Push or Pull Request?"}
  Trigger -->|Yes| Matrix["Build Matrix<br/>PG x Oracle Combinations"]
  Matrix --> InstallPG["Install PostgreSQL and PostGIS"]
  Matrix --> InstallIC["Install Oracle Instant Client"]
  Matrix --> StartORA["Start Oracle Service Container"]
  StartORA --> InitORA["Initialize Oracle Test Data"]
  InitORA --> StartPG["Initialize and Start PostgreSQL"]
  StartPG --> RunReg["Run Regression Tests"]
  RunReg --> Diagnostics{"Failure or Cancelled?"}
  Diagnostics -->|Yes| Collect["Collect Logs and Artifacts"]
  Diagnostics -->|No| End(["Success"])
  Collect --> End
```

**Diagram sources**
- [ci.yml:1-125](file://.github/workflows/ci.yml#L1-L125)

**Section sources**
- [ci.yml:1-125](file://.github/workflows/ci.yml#L1-L125)

### PostgreSQL Installation and Runtime Setup
The PostgreSQL installer:
- Updates package lists and installs common utilities.
- Enables the PGDG repository.
- Installs PostgreSQL, server development headers, PostGIS, and runtime libraries such as `libaio1`.
- Adds the selected PostgreSQL binary directory to the PATH.

The PostgreSQL startup script:
- Creates a UTF-8 data directory with locale `C.UTF-8`.
- Exports `TWO_TASK` so backends connect to Oracle without explicit connection strings.
- Starts PostgreSQL with the configured port and socket path.
- Waits for readiness and loads `oracle_fdw` to validate runtime dependencies.

Connection behavior:
- The FDW relies on `dbserver ''` and inherits `TWO_TASK` from the postmaster environment.
- NLS settings are handled by the FDW at runtime.

```mermaid
flowchart TD
  A["install-postgres.sh"] --> B["APT update and PGDG repo"]
  B --> C["Install postgresql, server-dev, postgis, libaio1"]
  C --> D["Add pg bin to PATH"]
  E["start-postgres.sh"] --> F["initdb with UTF8 locale"]
  F --> G["Export TWO_TASK for Oracle access"]
  G --> H["pg_ctl start with PGPORT and PGHOST"]
  H --> I["pg_isready and LOAD oracle_fdw"]
```

**Diagram sources**
- [install-postgres.sh:1-12](file://.github/ci/install-postgres.sh#L1-L12)
- [start-postgres.sh:1-11](file://.github/ci/start-postgres.sh#L1-L11)

**Section sources**
- [install-postgres.sh:1-12](file://.github/ci/install-postgres.sh#L1-L12)
- [start-postgres.sh:1-11](file://.github/ci/start-postgres.sh#L1-L11)

### Oracle Instant Client Installation
The Oracle client installer:
- Parses the `ORACLE_CLIENT` version into major, minor, and patch components.
- Constructs the download URL for Oracle Instant Client Basic Lite and SDK ZIP packages.
- Applies a suffix for older clients when necessary.
- Extracts both ZIP archives into `/opt/oracle/instantclient_<MAJ>_<MIN>`.
- Configures the dynamic linker to locate `libclntsh`.
- Exposes `ORACLE_HOME` to subsequent build steps.

Build implications:
- The Makefile locates Oracle include paths and library directories through `ORACLE_HOME` and standard system locations.
- The shared library name differs between Windows and non-Windows platforms.

```mermaid
flowchart TD
  A["install-oracle-client.sh"] --> B["Parse ORACLE_CLIENT version"]
  B --> C["Construct download URLs for Basic Lite and SDK"]
  C --> D["Download ZIP packages"]
  D --> E["Extract into /opt/oracle/instantclient_<MAJ>_<MIN>"]
  E --> F["Configure ld.so.conf.d and run ldconfig"]
  F --> G["Export ORACLE_HOME for build steps"]
```

**Diagram sources**
- [install-oracle-client.sh:1-20](file://.github/ci/install-oracle-client.sh#L1-L20)
- [Makefile:1-42](file://Makefile#L1-L42)

**Section sources**
- [install-oracle-client.sh:1-20](file://.github/ci/install-oracle-client.sh#L1-L20)
- [Makefile:1-42](file://Makefile#L1-L42)

### Oracle Service Provisioning and Test Data Initialization
The Oracle service is started as a GitHub Actions service container:
- Image is selected from the matrix.
- Environment variable `ORACLE_PASSWORD` configures the default password.
- Port 1521 is exposed to the runner host.
- Healthcheck waits until the PDB is open before allowing the next steps to proceed.

Test data initialization:
- The setup script connects as SYSDBA inside the container.
- It switches to the selected PDB using `ORACLE_SERVICE`.
- It creates the SCOTT user and grants privileges required by regression tests.
- It verifies access to diagnostic views used by EXPLAIN VERBOSE.

```mermaid
sequenceDiagram
  participant WF as "Workflow"
  participant SVC as "Oracle Service Container"
  participant SQL as "SQL*Plus"
  participant DB as "Oracle Database"

  WF->>SVC: "Start container with ORACLE_PASSWORD"
  SVC->>SVC: "Healthcheck until PDB is ready"
  WF->>SQL: "Execute setup script"
  SQL->>DB: "ALTER SESSION SET CONTAINER = ORACLE_SERVICE"
  SQL->>DB: "CREATE USER scott and grant privileges"
  SQL->>DB: "Verify v$sql and v$sql_plan access"
  DB-->>SQL: "Statements succeed"
```

**Diagram sources**
- [ci.yml:1-125](file://.github/workflows/ci.yml#L1-L125)
- [setup-oracle.sh:1-17](file://.github/ci/setup-oracle.sh#L1-L17)
- [oracle_setup.sql:1-12](file://.github/ci/oracle_setup.sql#L1-L12)

**Section sources**
- [ci.yml:1-125](file://.github/workflows/ci.yml#L1-L125)
- [setup-oracle.sh:1-17](file://.github/ci/setup-oracle.sh#L1-L17)
- [oracle_setup.sql:1-12](file://.github/ci/oracle_setup.sql#L1-L12)

### Extension Build and Installation
The workflow pins `pg_config` to the selected PostgreSQL major version and invokes the Makefile with `ORACLE_HOME`. The Makefile:
- Declares the module and object files.
- Declares the extension name and upgrade data files.
- Declares the regression suite names and execution order.
- Discovers Oracle include and library paths through `ORACLE_HOME` and standard system locations.
- Links against the Oracle shared library appropriate for the platform.
- Integrates with PGXS unless explicitly overridden.

```mermaid
flowchart TD
  A["Workflow step"] --> B["Set PG_CONFIG to selected PG version"]
  B --> C["Invoke make with ORACLE_HOME"]
  C --> D["Makefile discovers Oracle SDK and libraries"]
  D --> E["Compile extension objects"]
  E --> F["Link against Oracle shared library"]
  F --> G["Install extension and data files"]
```

**Diagram sources**
- [ci.yml:1-125](file://.github/workflows/ci.yml#L1-L125)
- [Makefile:1-42](file://Makefile#L1-L42)

**Section sources**
- [ci.yml:1-125](file://.github/workflows/ci.yml#L1-L125)
- [Makefile:1-42](file://Makefile#L1-L42)

### Regression Test Execution
The regression suite is defined in the Makefile by the `REGRESS` variable. The workflow runs `make installcheck`, which executes the test scripts in the declared order. Output files include:
- `regression.out`: main regression log.
- `regression.diffs`: differences when expected and actual outputs diverge.
- `results/`: per-test result artifacts generated by the PGXS regression framework.

```mermaid
flowchart TD
  A["make installcheck"] --> B["Load extension"]
  B --> C["Execute regression test scripts in order"]
  C --> D{"Expected vs Actual Match?"}
  D -->|Yes| E["Pass test"]
  D -->|No| F["Generate diff and fail test"]
  E --> G["Write regression.out and results/"]
  F --> G
```

**Diagram sources**
- [Makefile:1-42](file://Makefile#L1-L42)

**Section sources**
- [Makefile:1-42](file://Makefile#L1-L42)

## Dependency Analysis
The workflow coordinates several external dependencies:
- PostgreSQL server binaries and development headers.
- PostGIS, required by the `oracle_gis` regression test.
- Oracle Instant Client runtime and SDK.
- Oracle database container image.
- Network connectivity to Oracle download URLs.

```mermaid
graph LR
  WF["Workflow"] --> PG["PostgreSQL + PostGIS"]
  WF --> IC["Oracle Instant Client"]
  WF --> ORA["Oracle Container Image"]
  PG --> EXT["oracle_fdw Extension"]
  IC --> EXT
  ORA --> TESTS["Regression Tests"]
  EXT --> TESTS
```

**Diagram sources**
- [ci.yml:1-125](file://.github/workflows/ci.yml#L1-L125)
- [install-postgres.sh:1-12](file://.github/ci/install-postgres.sh#L1-L12)
- [install-oracle-client.sh:1-20](file://.github/ci/install-oracle-client.sh#L1-L20)

**Section sources**
- [ci.yml:1-125](file://.github/workflows/ci.yml#L1-L125)
- [install-postgres.sh:1-12](file://.github/ci/install-postgres.sh#L1-L12)
- [install-oracle-client.sh:1-20](file://.github/ci/install-oracle-client.sh#L1-L20)

## Performance Considerations
- Parallel compilation: the build step uses parallel jobs based on available processors.
- Fail-fast disabled: the matrix continues even if one combination fails, preserving diagnostics for all configurations.
- Concurrency control: newer pushes cancel earlier runs for the same branch or pull request, reducing queue time.
- Timeout: each job has a 45-minute timeout to prevent runaway builds.
- No persistent cache: Oracle client ZIPs are downloaded per job. If caching is desired, consider adding a cache key based on the Oracle client version and platform.
- Single Oracle service per job: each matrix job runs its own Oracle container; this isolates test state but increases resource usage.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide

### Common Failure Points
- Oracle container not ready:
  - Symptoms: setup or initialization steps fail because the database is unavailable.
  - Causes: healthcheck retries exceeded, wrong PDB service name, network issues.
  - Checks: verify `ORACLE_SERVICE`, container health, and port mapping.

- Oracle Instant Client download failure:
  - Symptoms: ZIP download errors or missing SDK.
  - Causes: changed Oracle download structure, network timeouts, incorrect version parsing.
  - Checks: confirm `ORACLE_CLIENT` format, retry behavior, and URL construction.

- Extension build failure:
  - Symptoms: missing Oracle headers or linking errors.
  - Causes: incorrect `ORACLE_HOME`, missing SDK ZIP, incompatible Oracle client and server combinations.
  - Checks: validate `ORACLE_HOME`, presence of SDK includes, and Makefile link flags.

- PostgreSQL startup failure:
  - Symptoms: server cannot start or extension load fails.
  - Causes: insufficient permissions, missing runtime libraries, incorrect locale or data directory.
  - Checks: inspect `pgdata.log`, verify UTF-8 locale, and ensure `libclntsh` is discoverable.

- Regression test failures:
  - Symptoms: diffs appear in `regression.diffs`.
  - Causes: plan output changes, Oracle error messages differ by version, test expectations outdated.
  - Checks: compare `expected/` outputs with new results, review Oracle and PostgreSQL version-specific behavior.

### Interpreting CI Job Logs
- Review the workflow steps in the Actions tab to identify the failing stage.
- For Oracle issues, examine the container logs collected during failure.
- For PostgreSQL issues, check `pgdata.log` produced by the startup script.
- For test regressions, inspect `regression.out` and `regression.diffs`, plus any files under `results/`.

### Artifact Collection and Upload
On failure or cancellation, the workflow collects:
- PostgreSQL log file.
- Oracle container log.
- Regression output and diffs.
- Results directory.

Artifacts are uploaded with a name including the PostgreSQL version, run identifier, and job index, overwriting previous attempts within the same run.

```mermaid
flowchart TD
  A["Job Step Fails or Cancelled"] --> B{"Diagnostic Files Available?"}
  B -->|Yes| C["Copy pgdata.log"]
  C --> D["Capture Oracle container logs"]
  D --> E["Cat regression.out and regression.diffs"]
  E --> F["Upload artifacts with unique name"]
  B -->|No| G["Exit successfully after partial collection"]
```

**Diagram sources**
- [ci.yml:1-125](file://.github/workflows/ci.yml#L1-L125)

**Section sources**
- [ci.yml:1-125](file://.github/workflows/ci.yml#L1-L125)

## Conclusion
The CI pipeline integrates PostgreSQL, Oracle, and the oracle_fdw extension into a repeatable, multi-version regression process. It emphasizes isolation through per-job containers, robust initialization, and comprehensive artifact collection. Extending the matrix requires updating the workflow include list and validating regression outputs. Additional improvements such as dependency caching, notifications, and issue tracking integration can be layered on top of the existing workflow without changing the core testing logic.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### How to Trigger Tests Manually
- Push to a feature branch or open a pull request to trigger the workflow automatically.
- Use the GitHub Actions UI to rerun failed jobs or manually dispatch workflows if configured.
- To reproduce locally, install PostgreSQL, Oracle Instant Client, and an Oracle container, then follow the same sequence: install dependencies, provision Oracle, initialize data, start PostgreSQL, and run `make installcheck`.

**Section sources**
- [ci.yml:1-125](file://.github/workflows/ci.yml#L1-L125)

### Connection Parameters and Test Data Summary
- Oracle service name: selected from the matrix and passed to SQL*Plus and PostgreSQL through `TWO_TASK`.
- Oracle credentials for SCOTT: username `scott`, password `tiger`.
- PostgreSQL connection: uses Unix domain socket under `/tmp` and port `5432`.
- Required Oracle views: `v$sql` and `v$sql_plan` must be accessible to SCOTT for EXPLAIN VERBOSE tests.

**Section sources**
- [ci.yml:1-125](file://.github/workflows/ci.yml#L1-L125)
- [oracle_setup.sql:1-12](file://.github/ci/oracle_setup.sql#L1-L12)
- [start-postgres.sh:1-11](file://.github/ci/start-postgres.sh#L1-L11)