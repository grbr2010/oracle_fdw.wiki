# Test Framework Setup and Environment Configuration

<cite>
**Referenced Files in This Document**
- [README.oracle_fdw](file://README.oracle_fdw)
- [Makefile](file://Makefile)
- [sql/oracle_import.sql](file://sql/oracle_import.sql)
- [.github/workflows/ci.yml](file://.github/workflows/ci.yml)
- [.github/ci/start-postgres.sh](file://.github/ci/start-postgres.sh)
- [.github/ci/setup-oracle.sh](file://.github/ci/setup-oracle.sh)
- [.github/ci/oracle_setup.sql](file://.github/ci/oracle_setup.sql)
- [doc/usage-examples.md](file://doc/usage-examples.md)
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
This document explains how to set up the Oracle FDW test framework for local development and CI/CD environments. It covers:

- The PostgreSQL `pg_regress` integration through PGXS.
- Required environment variables for Oracle connectivity, including `ORACLE_HOME`, `LD_LIBRARY_PATH`, and `TNS_ADMIN`.
- Test database setup using `oracle_import.sql`, including prerequisite objects and schema import behavior.
- Connection configuration for testing: foreign server definitions, user mappings, and security credentials.
- Makefile targets for running tests, including `make check`, `make installcheck`, and version-specific execution.
- Troubleshooting common setup issues such as Oracle client library loading failures, permission problems, and network connectivity issues.
- Differences between local development and CI/CD environments.

The test suite is a standard PGXS regression suite. It does not define custom test harness logic; instead, it relies on PostgreSQL’s built-in regression framework to execute SQL test scripts against an Oracle-backed PostgreSQL instance.

## Project Structure
The test framework consists of:

| Area | Purpose | Key Files |
|---|---|---|
| Regression suite definition | Declares which test scripts PGXS should run | [Makefile](file://Makefile) |
| Regression input scripts | SQL scripts executed by `pg_regress` | [sql/oracle_import.sql](file://sql/oracle_import.sql), plus other scripts referenced in the Makefile |
| Expected output files | Baseline outputs compared with actual results | Files under `expected/` |
| CI orchestration | Installs PostgreSQL, Oracle, builds the extension, initializes Oracle, starts PostgreSQL, runs tests, and collects artifacts | [.github/workflows/ci.yml](file://.github/workflows/ci.yml) |
| Oracle initialization | Creates the SCOTT user and grants privileges required by tests | [.github/ci/oracle_setup.sql](file://.github/ci/oracle_setup.sql) |
| Oracle bootstrap script | Runs Oracle initialization inside the container and validates prerequisites | [.github/ci/setup-oracle.sh](file://.github/ci/setup-oracle.sh) |
| PostgreSQL bootstrap script | Initializes the database cluster, exports Oracle connectivity variables, starts the server, loads the extension, and waits for readiness | [.github/ci/start-postgres.sh](file://.github/ci/start-postgres.sh) |
| User documentation | Explains minimal setup, usage examples, and environment requirements | [README.oracle_fdw](file://README.oracle_fdw), [doc/usage-examples.md](file://doc/usage-examples.md) |

```mermaid
flowchart TD
    Dev["Developer or CI Runner"] --> Build["Build oracle_fdw<br/>with ORACLE_HOME and PG_CONFIG"]
    Build --> Install["Install extension into PostgreSQL"]
    Install --> OracleSetup["Initialize Oracle test data<br/>and grant SCOTT privileges"]
    OracleSetup --> PostgresInit["Initialize PostgreSQL cluster"]
    PostgresInit --> StartServer["Start PostgreSQL with TWO_TASK"]
    StartServer --> LoadExtension["Load oracle_fdw"]
    LoadExtension --> RunRegress["Run pg_regress via make installcheck"]
    RunRegress --> Compare["Compare output with expected/"]
    Compare --> Report["Report pass/fail and collect artifacts"]
```

**Diagram sources**
- [.github/workflows/ci.yml:1-125](file://.github/workflows/ci.yml#L1-L125)
- [.github/ci/start-postgres.sh:1-11](file://.github/ci/start-postgres.sh#L1-L11)
- [.github/ci/setup-oracle.sh:1-17](file://.github/ci/setup-oracle.sh#L1-L17)
- [Makefile:1-42](file://Makefile#L1-L42)

**Section sources**
- [Makefile:1-42](file://Makefile#L1-L42)
- [.github/workflows/ci.yml:1-125](file://.github/workflows/ci.yml#L1-L125)

## Core Components

### PGXS and Regression Suite Definition
The Makefile declares:

- `REGRESS`: the list of regression test names. For this project, the regression suite includes `oracle_fdw`, `oracle_gis`, `oracle_import`, and `oracle_join`.
- `PGXS`: included when `NO_PGXS` is not defined, enabling standard PostgreSQL extension build and test rules.
- `ORACLE_SHLIB`: selected as `clntsh` on Unix-like platforms and `oci` on Windows/Cygwin.
- Include and link paths that use `ORACLE_HOME`, plus optional discovery of Instant Client installations in standard system paths.

```mermaid
flowchart TD
    Makefile["Makefile"] --> REGRESS["REGRESS variable<br/>oracle_fdw oracle_gis oracle_import oracle_join"]
    Makefile --> PGXS["PGXS inclusion"]
    Makefile --> ORACLE_HOME["ORACLE_HOME used for build and link"]
    Makefile --> SHLIB["ORACLE_SHLIB selection<br/>clntsh or oci"]
    REGRESS --> PGReg["PostgreSQL pg_regress"]
```

**Diagram sources**
- [Makefile:1-42](file://Makefile#L1-L42)

**Section sources**
- [Makefile:1-42](file://Makefile#L1-L42)

### Regression Input Script: `oracle_import.sql`
The `oracle_import.sql` script demonstrates importing metadata from an existing Oracle schema into PostgreSQL using `IMPORT FOREIGN SCHEMA`. Its key behaviors are:

1. Sets `client_min_messages = WARNING`.
2. Creates the `import` schema.
3. Imports only selected Oracle objects (`typetest1`, `ttv`, `mattest2`) from the Oracle schema `SCOTT` into the PostgreSQL schema `import`.
4. Uses options:
   - `case 'lower'` to map Oracle identifiers to lowercase PostgreSQL names.
   - `collation 'C'` to select a specific collation.
   - `skip_views 'true'` during the first import phase so only tables and materialized views are imported.
5. Queries PostgreSQL catalogs to confirm which foreign tables were created.
6. Performs a second import where only the view is imported by skipping tables and materialized views.
7. Inspects column attributes for the imported objects.

This script assumes:

- A foreign server named `oracle` exists.
- An Oracle user mapping exists for the current PostgreSQL role.
- The Oracle schema `SCOTT` contains the referenced objects.

```mermaid
flowchart TD
    Start["Start oracle_import.sql"] --> SetMessages["Set client_min_messages to WARNING"]
    SetMessages --> CreateSchema["Create import schema"]
    CreateSchema --> ImportObjects["Import SELECTED Oracle objects<br/>from SCOTT into import"]
    ImportObjects --> QueryCatalog1["List created foreign tables"]
    QueryCatalog1 --> ImportViewOnly["Import view-only by skipping tables and materialized views"]
    ImportViewOnly --> QueryCatalog2["Inspect column attributes"]
    QueryCatalog2 --> End["End oracle_import.sql"]
```

**Diagram sources**
- [sql/oracle_import.sql:1-40](file://sql/oracle_import.sql#L1-L40)

**Section sources**
- [sql/oracle_import.sql:1-40](file://sql/oracle_import.sql#L1-L40)

### Oracle Prerequisites: SCOTT User and Privileges
The CI Oracle setup creates the SCOTT user and grants the privileges needed by the regression tests:

- `CREATE SESSION`
- `CREATE TABLE`
- `CREATE VIEW`
- `CREATE MATERIALIZED VIEW`
- `CREATE PROCEDURE`
- `SELECT` on `sys.v_$sql` and `sys.v_$sql_plan` for `EXPLAIN VERBOSE`.

These privileges are granted in the selected PDB service configured by the CI matrix.

**Section sources**
- [.github/ci/oracle_setup.sql:1-12](file://.github/ci/oracle_setup.sql#L1-L12)
- [.github/ci/setup-oracle.sh:1-17](file://.github/ci/setup-oracle.sh#L1-L17)

### PostgreSQL Bootstrap and Oracle Connectivity Variables
The PostgreSQL bootstrap script performs:

1. Initializing the database cluster with UTF-8 encoding and locale `C.UTF-8`.
2. Exporting `TWO_TASK` so backends inherit the Oracle connect string.
3. Starting PostgreSQL with the appropriate port and control directory.
4. Waiting for the server to be ready.
5. Loading the `oracle_fdw` extension to validate runtime dependencies.

```mermaid
sequenceDiagram
    participant Init as "start-postgres.sh"
    participant OS as "Operating System"
    participant PG as "PostgreSQL Server"
    participant OCI as "Oracle Client"

    Init->>OS: Initialize cluster with UTF-8
    Init->>OS: Export TWO_TASK
    Init->>PG: Start pg_ctl
    PG-->>Init: Server ready
    Init->>PG: LOAD oracle_fdw
    PG->>OCI: Resolve Oracle client libraries
    OCI-->>PG: Runtime dependency satisfied
```

**Diagram sources**
- [.github/ci/start-postgres.sh:1-11](file://.github/ci/start-postgres.sh#L1-L11)

**Section sources**
- [.github/ci/start-postgres.sh:1-11](file://.github/ci/start-postgres.sh#L1-L11)

## Architecture Overview
The test architecture connects three main layers:

1. **PGXS regression layer**: `make installcheck` invokes PostgreSQL’s regression framework, executing each script listed in `REGRESS`.
2. **PostgreSQL layer**: The test database runs locally (or in CI) and loads `oracle_fdw`.
3. **Oracle layer**: A containerized Oracle database provides the remote schema, tables, views, and materialized views used by the regression tests.

```mermaid
graph TB
    subgraph "Regression Layer"
        Regress["pg_regress via PGXS"]
        Scripts["SQL test scripts"]
        Expected["Expected output files"]
    end

    subgraph "PostgreSQL Layer"
        Cluster["PostgreSQL cluster"]
        Extension["oracle_fdw extension"]
        ForeignServer["Foreign server 'oracle'"]
        Mapping["User mapping"]
    end

    subgraph "Oracle Layer"
        Container["Oracle container"]
        PDB["PDB service"]
        SCOTT["SCOTT schema"]
    end

    Regress --> Scripts
    Scripts --> Cluster
    Cluster --> Extension
    Extension --> ForeignServer
    ForeignServer --> Mapping
    Mapping --> Container
    Container --> PDB
    PDB --> SCOTT
```

**Diagram sources**
- [.github/workflows/ci.yml:1-125](file://.github/workflows/ci.yml#L1-L125)
- [Makefile:1-42](file://Makefile#L1-L42)
- [.github/ci/start-postgres.sh:1-11](file://.github/ci/start-postgres.sh#L1-L11)
- [.github/ci/setup-oracle.sh:1-17](file://.github/ci/setup-oracle.sh#L1-L17)
- [.github/ci/oracle_setup.sql:1-12](file://.github/ci/oracle_setup.sql#L1-L12)

## Detailed Component Analysis

### Environment Variables for Oracle Connectivity
The following environment variables are relevant to building, installing, and running the Oracle FDW test framework:

| Variable | Role | Where It Is Used | Notes |
|---|---|---|---|
| `ORACLE_HOME` | Points to the Oracle client installation used to build and link `oracle_fdw` | Makefile build/link, CI build/install steps | Must match the client used at runtime. |
| `LD_LIBRARY_PATH` | Helps the runtime loader find Oracle shared libraries | Local development and CI environments | Not exported by the PostgreSQL bootstrap script itself, but required if the loader cannot discover the client automatically. |
| `TNS_ADMIN` | Directory containing TNS configuration files | Oracle client configuration | Used by the Oracle client; the README mentions it among environment variables inspected by diagnostic functions. |
| `TWO_TASK` | Default Oracle connect string for local connections | PostgreSQL bootstrap script | The regression server uses `dbserver ''`, meaning BEQUEATH connections, so `TWO_TASK` must be available to the PostgreSQL process. |
| `ORACLE_SID` | Oracle SID used for legacy local connections | Documentation references | Alternative to `TNS_ADMIN` when using SID-based local connections. |
| `LDAP_ADMIN` | LDAP-related Oracle client environment variable | Documentation references | Mentioned alongside Oracle client diagnostics. |
| `PG_CONFIG` | Path to `pg_config` for the target PostgreSQL version | CI build/install and manual test execution | Ensures PGXS points to the correct PostgreSQL installation. |
| `PGPORT` | PostgreSQL port | CI and local testing | Defaults to `5432` in CI unless overridden. |
| `PGHOST` | PostgreSQL host or socket directory | CI | CI uses a temporary directory for sockets. |

Important details:

- The Makefile derives include and library search paths from `ORACLE_HOME`.
- On Unix-like systems, `ORACLE_SHLIB` is `clntsh`; on Windows/Cygwin, it is `oci`.
- The README states that `oracle_diag()` can show Oracle client, PostgreSQL, and `oracle_fdw` versions, and superusers can see environment variables including `ORACLE_HOME`, `ORACLE_SID`, `TNS_ADMIN`, `TWO_TASK`, and `LDAP_ADMIN`.
- The usage examples document explicitly sets `ORACLE_HOME` and `LD_LIBRARY_PATH` for local development.

**Section sources**
- [Makefile:1-42](file://Makefile#L1-L42)
- [README.oracle_fdw:218-218](file://README.oracle_fdw#L218-L218)
- [README.oracle_fdw:1053-1104](file://README.oracle_fdw#L1053-L1104)
- [doc/usage-examples.md:38-38](file://doc/usage-examples.md#L38-L38)
- [doc/usage-examples.md:471-502](file://doc/usage-examples.md#L471-L502)
- [.github/ci/start-postgres.sh:1-11](file://.github/ci/start-postgres.sh#L1-L11)

### Test Database Setup Using `oracle_import.sql`
The `oracle_import.sql` script does not create the base SCOTT schema. Instead, it imports selected objects from an already prepared Oracle `SCOTT` schema. Therefore, the full test database setup has two stages:

1. **Oracle side preparation:**
   - Ensure the Oracle PDB is reachable through the configured service name.
   - Ensure the SCOTT user exists with sufficient privileges.
   - Ensure the objects referenced by the test scripts exist:
     - Tables and views under `SCOTT`.
     - At least `typetest1`, `ttv`, and `mattest2` for `oracle_import.sql`.
     - Objects required by other regression scripts such as `oracle_fdw`, `oracle_gis`, and `oracle_join`.

2. **PostgreSQL side preparation:**
   - Create the `oracle_fdw` extension.
   - Create a foreign server named `oracle`.
   - Create a user mapping for the PostgreSQL role that will run the tests.
   - Optionally grant `EXECUTE` on the dynamic query functions to roles that need them.

The script then:

- Imports tables and materialized views from `SCOTT` into the PostgreSQL `import` schema.
- Verifies catalog entries for foreign tables.
- Reimports only the view while skipping tables and materialized views.
- Inspects column metadata for the imported objects.

```mermaid
flowchart TD
    OracleSide["Oracle SCOTT schema exists"] --> PGSetup["PostgreSQL setup:<br/>extension, server, mapping"]
    PGSetup --> ImportPhase1["Import tables and materialized views"]
    ImportPhase1 --> Verify1["Verify foreign table catalog entries"]
    Verify1 --> ImportPhase2["Import view only"]
    ImportPhase2 --> InspectColumns["Inspect imported column attributes"]
```

**Diagram sources**
- [sql/oracle_import.sql:1-40](file://sql/oracle_import.sql#L1-L40)

**Section sources**
- [sql/oracle_import.sql:1-40](file://sql/oracle_import.sql#L1-L40)

### Connection Configuration for Testing
For testing, the repository uses a minimal foreign server and user mapping pattern:

- **Foreign server:** Named `oracle`. In examples, `dbserver ''` is used to indicate a local BEQUEATH connection. Remote connections use a connect string such as `//host:port/SERVICE`.
- **User mapping:** Maps the current PostgreSQL role to an Oracle user, typically `SCOTT` with password `tiger` in the examples.
- **Security:** Since `oracle_execute`, `oracle_query`, `oracle_scalar`, `oracle_call`, and `oracle_exec` can execute arbitrary SQL with the mapping’s credentials, they are revoked from `PUBLIC` after extension creation or upgrade. Tests should grant `EXECUTE` only to roles that require it.

Recommended configuration steps:

1. Create the extension.
2. Create the foreign server `oracle` with the appropriate `dbserver` option.
3. Create a user mapping for the PostgreSQL role that will run tests.
4. Grant `EXECUTE` on dynamic query functions only to roles that need them.
5. Ensure the PostgreSQL process can resolve the Oracle client and connect string.

```mermaid
flowchart TD
    Ext["CREATE EXTENSION oracle_fdw"] --> Server["CREATE SERVER oracle<br/>OPTIONS (dbserver ...)"]
    Server --> Mapping["CREATE USER MAPPING FOR CURRENT_USER SERVER oracle"]
    Mapping --> Security["Grant EXECUTE on dynamic query functions"]
    Security --> Connect["PostgreSQL connects to Oracle"]
```

**Diagram sources**
- [doc/usage-examples.md:1-38](file://doc/usage-examples.md#L1-L38)
- [README.oracle_fdw:201-218](file://README.oracle_fdw#L201-L218)

**Section sources**
- [doc/usage-examples.md:1-38](file://doc/usage-examples.md#L1-L38)
- [README.oracle_fdw:201-218](file://README.oracle_fdw#L201-L218)

### Makefile Targets for Running Tests
The Makefile defines the regression suite through the `REGRESS` variable. PGXS translates this into `pg_regress` invocations.

| Target | Behavior | Typical Use |
|---|---|---|
| `make check` | Builds the extension and runs the regression suite using the current PostgreSQL installation selected by PGXS. | Quick local validation when `PG_CONFIG` is correct. |
| `make installcheck` | Assumes the extension is already installed and runs the regression suite against a running PostgreSQL server. | Standard test target used by CI. |
| Version-specific execution | Controlled by `PG_CONFIG` and environment variables such as `PGPORT`, `PGHOST`, and `TWO_TASK`. | Useful when multiple PostgreSQL installations exist. |

CI-specific notes:

- CI installs PostgreSQL and PostGIS, installs the Oracle Instant Client, builds and installs `oracle_fdw`, initializes Oracle, starts PostgreSQL, and finally runs `make installcheck`.
- CI pins `PG_CONFIG` to the selected PostgreSQL major version.
- CI exports `TWO_TASK` before starting PostgreSQL so backends inherit the Oracle service name.

```mermaid
flowchart TD
    Developer["Developer"] --> Check["make check"]
    Developer --> InstallCheck["make installcheck"]
    CI["CI job"] --> Build["make ORACLE_HOME=... PG_CONFIG=..."]
    Build --> Install["sudo make install ORACLE_HOME=... PG_CONFIG=..."]
    Install --> InitOracle["Initialize Oracle"]
    InitOracle --> InitPG["Initialize PostgreSQL"]
    InitPG --> RunTests["make installcheck"]
```

**Diagram sources**
- [.github/workflows/ci.yml:1-125](file://.github/workflows/ci.yml#L1-L125)
- [Makefile:1-42](file://Makefile#L1-L42)

**Section sources**
- [Makefile:1-42](file://Makefile#L1-L42)
- [.github/workflows/ci.yml:1-125](file://.github/workflows/ci.yml#L1-L125)

## Dependency Analysis
The test framework depends on several external components:

```mermaid
graph LR
    PGXS["PGXS"] --> Regress["pg_regress"]
    Regress --> SQLScripts["SQL test scripts"]
    SQLScripts --> OracleFDW["oracle_fdw extension"]
    OracleFDW --> OracleClient["Oracle client libraries"]
    OracleClient --> OracleDB["Oracle database"]
    CI[".github/workflows/ci.yml"] --> Build["Build and install"]
    CI --> OracleSetup["Oracle setup"]
    CI --> PostgresSetup["PostgreSQL setup"]
```

**Diagram sources**
- [.github/workflows/ci.yml:1-125](file://.github/workflows/ci.yml#L1-L125)
- [Makefile:1-42](file://Makefile#L1-L42)
- [.github/ci/start-postgres.sh:1-11](file://.github/ci/start-postgres.sh#L1-L11)
- [.github/ci/setup-oracle.sh:1-17](file://.github/ci/setup-oracle.sh#L1-L17)

Key dependencies:

- **PostgreSQL:** Requires headers and PGXS to build the extension and `pg_regress` to run tests.
- **Oracle client:** Required at build time for headers and linking, and at runtime for OCI calls.
- **Oracle database:** Provides the remote schema and data accessed through `oracle_fdw`.
- **Container tooling:** CI uses Docker to run Oracle and inspect logs.

**Section sources**
- [.github/workflows/ci.yml:1-125](file://.github/workflows/ci.yml#L1-L125)
- [Makefile:1-42](file://Makefile#L1-L42)

## Performance Considerations
Although this section focuses on test setup rather than query performance, the test framework implicitly exercises several performance-sensitive behaviors:

- `oracle_import.sql` verifies metadata import and catalog inspection, which can be sensitive to schema size and object count.
- The README discusses `prefetch`, `lob_prefetch`, result materialization, and memory limits for dynamic queries.
- CI uses lightweight Oracle images and Fast Start variants to reduce startup time.
- CI sets concurrency flags during build but runs `make installcheck` sequentially through PGXS.

For local development:

- Avoid unnecessarily large Oracle schemas when running the full regression suite.
- Use targeted test execution when debugging a single script.
- Keep Oracle client and PostgreSQL versions aligned with the supported matrix documented in the repository.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide

### Oracle Client Library Loading Failures
Symptoms:

- Build fails because Oracle headers or libraries are not found.
- Runtime fails because the Oracle shared library cannot be loaded.

Checks:

1. Confirm `ORACLE_HOME` points to a valid Oracle client installation.
2. Confirm `LD_LIBRARY_PATH` includes the Oracle client library directory when the loader cannot find it automatically.
3. Confirm `ORACLE_SHLIB` matches the platform: `clntsh` on Unix-like systems, `oci` on Windows/Cygwin.
4. Confirm the PostgreSQL process can access the same client libraries as the build process.
5. Verify the installed extension links against the expected Oracle client.

**Section sources**
- [Makefile:1-42](file://Makefile#L1-L42)
- [README.oracle_fdw:1104-1104](file://README.oracle_fdw#L1104-L1104)
- [doc/usage-examples.md:471-502](file://doc/usage-examples.md#L471-L502)

### Permission Problems in Oracle
Symptoms:

- SCOTT login fails.
- EXPLAIN VERBOSE fails due to missing privileges.
- Import operations fail because SCOTT lacks DDL privileges.

Checks:

1. Ensure SCOTT is created in the selected PDB service.
2. Ensure SCOTT has `CREATE SESSION`, `CREATE TABLE`, `CREATE VIEW`, `CREATE MATERIALIZED VIEW`, and `CREATE PROCEDURE`.
3. Ensure SCOTT has `SELECT` on `sys.v_$sql` and `sys.v_$sql_plan`.
4. Validate that SCOTT can log in using the expected credentials and service name.

**Section sources**
- [.github/ci/oracle_setup.sql:1-12](file://.github/ci/oracle_setup.sql#L1-L12)
- [.github/ci/setup-oracle.sh:1-17](file://.github/ci/setup-oracle.sh#L1-L17)

### Network Connectivity Issues
Symptoms:

- Oracle connection fails.
- `dbserver ''` works locally but remote connections do not.
- CI fails after PostgreSQL starts but before tests complete.

Checks:

1. Confirm the Oracle container or server is listening on the expected port.
2. Confirm the Oracle service name matches `ORACLE_SERVICE` in CI or the intended service name locally.
3. Confirm `TWO_TASK` is exported before PostgreSQL starts when using BEQUEATH connections.
4. Confirm the PostgreSQL bootstrap script starts successfully and reports readiness.
5. In CI, verify the Oracle service health command succeeds before initialization SQL runs.

**Section sources**
- [.github/ci/start-postgres.sh:1-11](file://.github/ci/start-postgres.sh#L1-L11)
- [.github/workflows/ci.yml:1-125](file://.github/workflows/ci.yml#L1-L125)

### Missing Test Objects in Oracle Schema
Symptoms:

- `oracle_import.sql` fails because referenced objects do not exist.
- Other regression scripts fail because expected tables, views, or materialized views are missing.

Checks:

1. Confirm the SCOTT schema exists.
2. Confirm `typetest1`, `ttv`, and `mattest2` exist for `oracle_import.sql`.
3. Confirm other regression scripts have their required Oracle objects present.
4. Do not assume that `.github/ci/oracle_setup.sql` alone creates all test data; it only creates SCOTT and grants privileges.

**Section sources**
- [sql/oracle_import.sql:1-40](file://sql/oracle_import.sql#L1-L40)
- [.github/ci/oracle_setup.sql:1-12](file://.github/ci/oracle_setup.sql#L1-L12)

### Dynamic Query Function Permissions
Symptoms:

- Tests or applications receive permission errors when calling dynamic query functions.
- Functions work as superuser but fail for normal roles.

Checks:

1. Remember that `oracle_execute`, `oracle_query`, `oracle_scalar`, `oracle_call`, and `oracle_exec` are revoked from `PUBLIC`.
2. Grant `EXECUTE` explicitly to roles that need these functions.
3. Ensure the Oracle user mapping has the necessary Oracle privileges.

**Section sources**
- [README.oracle_fdw:201-218](file://README.oracle_fdw#L201-L218)
- [doc/usage-examples.md:1-38](file://doc/usage-examples.md#L1-L38)

## Conclusion
The Oracle FDW test framework is a PGXS-driven regression suite that integrates PostgreSQL, `oracle_fdw`, and an Oracle database. Successful setup requires:

- A working Oracle client installation with `ORACLE_HOME` correctly configured.
- Optional but often necessary `LD_LIBRARY_PATH` and `TNS_ADMIN` settings.
- A PostgreSQL cluster started with `TWO_TASK` pointing to the Oracle service when using local BEQUEATH connections.
- An Oracle SCOTT user with sufficient privileges.
- A foreign server and user mapping configured for the test role.
- Correct use of `make check` and `make installcheck`, with `PG_CONFIG` pinned to the intended PostgreSQL version.

Local development should mirror the CI pipeline as closely as possible, especially regarding Oracle client versions, PostgreSQL versions, and the Oracle service name. When troubleshooting, start by validating the Oracle client library path, Oracle connectivity, SCOTT privileges, and PostgreSQL readiness before inspecting individual regression outputs.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### CI Matrix Summary
The CI workflow tests:

- PostgreSQL 18.
- Oracle XE 21.3.0 with service `XEPDB1` and Oracle Instant Client `19.32.0.0.0`.
- Oracle Free 23.26.3 with service `FREEPDB1` and Oracle Instant Client `23.26.3.0.0`.

It also:

- Exposes Oracle port `1521` to the runner.
- Waits for the Oracle container health check.
- Initializes Oracle through SQL*Plus.
- Starts PostgreSQL with UTF-8 encoding and trust authentication.
- Runs the regression suite and uploads artifacts on failure.

**Section sources**
- [.github/workflows/ci.yml:1-125](file://.github/workflows/ci.yml#L1-L125)