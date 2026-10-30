# Testing and Quality Assurance

<cite>
**Referenced Files in This Document**
- [Makefile](file://Makefile)
- [README.oracle_fdw](file://README.oracle_fdw)
- [sql/oracle_fdw.sql](file://sql/oracle_fdw.sql)
- [sql/oracle_gis.sql](file://sql/oracle_gis.sql)
- [sql/oracle_import.sql](file://sql/oracle_import.sql)
- [sql/oracle_join.sql](file://sql/oracle_join.sql)
- [expected/oracle_fdw.out](file://expected/oracle_fdw.out)
- [expected/oracle_fdw_0.out](file://expected/oracle_fdw_0.out)
- [expected/oracle_fdw_1.out](file://expected/oracle_fdw_1.out)
- [expected/oracle_gis.out](file://expected/oracle_gis.out)
- [expected/oracle_import.out](file://expected/oracle_import.out)
- [expected/oracle_join.out](file://expected/oracle_join.out)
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
This document describes the testing and quality assurance model for the Oracle Foreign Data Wrapper extension. The regression suite is built around PostgreSQL’s `pg_regress` framework, with SQL test scripts under `sql/` and their expected outputs under `expected/`. The Makefile registers four primary test groups: core FDW behavior, PostGIS geometry handling, schema import, and join pushdown scenarios. Tests rely on a live Oracle server reachable through an Oracle foreign server named `oracle`, authenticated as user `SCOTT` with password `tiger`.

The documentation covers how to set up the Oracle environment, configure test connections, run the full regression suite, understand each test group, write new tests, update expected output, validate results across Oracle versions, and debug failing tests. It also explains how continuous integration could be added using GitHub Actions, while noting that no workflow files are present in this repository snapshot.

## Project Structure
The testing-related structure is intentionally small and focused:

- `Makefile`: Declares the module, extension metadata, Oracle client linkage, and the `REGRESS` list used by `pg_regress`.
- `sql/`: Contains SQL test scripts executed by `pg_regress`.
- `expected/`: Contains expected result files produced by `pg_regress`.
- `README.oracle_fdw`: Documents installation, usage, diagnostic functions, and connection requirements relevant to testing.

```mermaid
graph TB
    A["Makefile"] --> B["sql/oracle_fdw.sql"]
    A --> C["sql/oracle_gis.sql"]
    A --> D["sql/oracle_import.sql"]
    A --> E["sql/oracle_join.sql"]
    F["expected/oracle_fdw.out"] -. "matches" .-> B
    G["expected/oracle_gis.out"] -. "matches" .-> C
    H["expected/oracle_import.out"] -. "matches" .-> D
    I["expected/oracle_join.out"] -. "matches" .-> E
    J["README.oracle_fdw"] -. "connection and diagnostics" .-> B
```

**Diagram sources**
- [Makefile:1-42](file://Makefile#L1-L42)
- [sql/oracle_fdw.sql:1-200](file://sql/oracle_fdw.sql#L1-L200)
- [sql/oracle_gis.sql:1-56](file://sql/oracle_gis.sql#L1-L56)
- [sql/oracle_import.sql:1-40](file://sql/oracle_import.sql#L1-L40)
- [sql/oracle_join.sql:1-200](file://sql/oracle_join.sql#L1-L200)
- [expected/oracle_fdw.out:1-200](file://expected/oracle_fdw.out#L1-L200)
- [expected/oracle_gis.out:1-78](file://expected/oracle_gis.out#L1-L78)
- [expected/oracle_import.out:1-76](file://expected/oracle_import.out#L1-L76)
- [expected/oracle_join.out:1-120](file://expected/oracle_join.out#L1-L120)

**Section sources**
- [Makefile:1-42](file://Makefile#L1-L42)
- [README.oracle_fdw:1-200](file://README.oracle_fdw#L1-L200)

## Core Components
The regression suite has four main components:

| Test Group | SQL Script | Expected Output | Purpose |
|---|---|---|---|
| Core Oracle FDW | `sql/oracle_fdw.sql` | `expected/oracle_fdw.out`, plus numbered variants | Installs the extension, creates the remote Oracle schema and tables, defines foreign tables, exercises data types, LOB handling, statistics, materialized views, and dynamic query interfaces. |
| PostGIS Geometry | `sql/oracle_gis.sql` | `expected/oracle_gis.out` | Creates the PostGIS extension, maps an Oracle `MDSYS.SDO_GEOMETRY` column, inserts geometry values, and validates conversions, empty geometries, Z/M/ZM dimensions, and `UPDATE ... RETURNING`. |
| Schema Import | `sql/oracle_import.sql` | `expected/oracle_import.out` | Exercises `IMPORT FOREIGN SCHEMA` against the same Oracle schema, including table-only, view-only, and attribute-metadata queries. |
| Join Pushdown | `sql/oracle_join.sql` | `expected/oracle_join.out`, plus numbered variants | Verifies which join conditions, filters, outer joins, subqueries, and complex plans are pushed down to Oracle versus evaluated locally. |

Key behaviors verified by these scripts include:

- Extension installation and upgrade path.
- Creation of a foreign server named `oracle` and a user mapping for `SCOTT`.
- Remote object setup using `oracle_execute`.
- Foreign table definitions referencing Oracle tables such as `TYPETEST1`, `TTV`, and `MATTEST2`.
- Dynamic execution APIs: `oracle_query`, `oracle_scalar`, `oracle_call`, and `oracle_exec`.
- PostGIS-to-Oracle geometry conversion rules.
- `IMPORT FOREIGN SCHEMA` filtering options.
- Query plan inspection via `EXPLAIN (COSTS off)` to assert pushdown behavior.

**Section sources**
- [Makefile:6-6](file://Makefile#L6-L6)
- [sql/oracle_fdw.sql:1-200](file://sql/oracle_fdw.sql#L1-L200)
- [sql/oracle_gis.sql:1-56](file://sql/oracle_gis.sql#L1-L56)
- [sql/oracle_import.sql:1-40](file://sql/oracle_import.sql#L1-L40)
- [sql/oracle_join.sql:1-200](file://sql/oracle_join.sql#L1-L200)
- [expected/oracle_fdw.out:1-200](file://expected/oracle_fdw.out#L1-L200)
- [expected/oracle_gis.out:1-78](file://expected/oracle_gis.out#L1-L78)
- [expected/oracle_import.out:1-76](file://expected/oracle_import.out#L1-L76)
- [expected/oracle_join.out:1-120](file://expected/oracle_join.out#L1-L120)

## Architecture Overview
At runtime, `pg_regress` drives a PostgreSQL session that executes each SQL script, captures its output, and compares it with the corresponding file under `expected/`. The scripts establish a connection to Oracle through the `oracle_fdw` extension and execute SQL remotely using the wrapper’s helper functions.

```mermaid
sequenceDiagram
    participant Regress as "pg_regress"
    participant PG as "PostgreSQL Session"
    participant FDW as "oracle_fdw Extension"
    participant Oracle as "Oracle Server"

    Regress->>PG: Execute sql/oracle_fdw.sql
    PG->>FDW: CREATE EXTENSION oracle_fdw
    PG->>FDW: CREATE SERVER oracle
    PG->>FDW: CREATE USER MAPPING FOR CURRENT_ROLE
    PG->>FDW: oracle_execute(server, stmt)
    FDW->>Oracle: Execute DDL/DML/statistics
    Oracle-->>FDW: Result or error
    FDW-->>PG: Row(s) from Oracle
    PG-->>Regress: Captured output
    Regress->>Regress: Compare with expected/oracle_fdw.out
```

**Diagram sources**
- [Makefile:6-6](file://Makefile#L6-L6)
- [sql/oracle_fdw.sql:1-200](file://sql/oracle_fdw.sql#L1-L200)
- [expected/oracle_fdw.out:1-200](file://expected/oracle_fdw.out#L1-L200)

## Detailed Component Analysis

### Regression Test Framework Setup
The test harness is defined by the `REGRESS` variable in the Makefile. Each entry corresponds to a base name shared between `sql/<name>.sql` and `expected/<name>.out`. Additional numbered `.out` files are used when multiple expected outputs are needed for the same logical test area.

Important build-time aspects:

- The module is `oracle_fdw`.
- The extension is `oracle_fdw`.
- The regression suite includes `oracle_fdw`, `oracle_gis`, `oracle_import`, and `oracle_join`.
- Oracle client headers and libraries are located through `ORACLE_HOME` and fallback search paths.
- On non-Windows systems, the client library is linked as `clntsh`; on Windows or Cygwin, it is `oci`.

To run the complete regression suite:

1. Build the extension using the standard PostgreSQL extension build mechanism with `PGXS`.
2. Install the extension into a test database cluster.
3. Ensure the PostgreSQL service account can connect to Oracle.
4. Run `make check` from the extension directory; this invokes `pg_regress` with the registered test names.

```mermaid
flowchart TD
    Start(["Developer runs make check"]) --> Build["Build oracle_fdw with PGXS"]
    Build --> Install["Install extension into test database"]
    Install --> Configure["Configure Oracle connection environment variables"]
    Configure --> Regress["Run pg_regress with REGRESS list"]
    Regress --> Compare{"Output matches expected?"}
    Compare -->|Yes| Pass["Tests pass"]
    Compare -->|No| Diff["Inspect diff and expected output"]
    Diff --> Update["Update expected output if change is intentional"]
    Update --> Regress
```

**Diagram sources**
- [Makefile:1-42](file://Makefile#L1-L42)

**Section sources**
- [Makefile:1-42](file://Makefile#L1-L42)

### Oracle Test Environment Setup
The tests expect a remote Oracle database accessible as user `SCOTT` with password `tiger`. The server-side objects are created inside the `SCOTT` schema during test execution.

Required environment configuration:

- The PostgreSQL process must be able to locate the Oracle client SDK headers and libraries. The Makefile uses `ORACLE_HOME` and searches common Instant Client locations.
- Connection details can be supplied through Oracle naming methods. The test script comments state that `TWO_TASK`, or `ORACLE_HOME` plus `ORACLE_SID`, must be available so that the empty `dbserver` option resolves correctly.
- The foreign server `oracle` is created with isolation level `read_committed`, NCHAR support enabled, and timezone setting enabled.
- The user mapping authenticates as `SCOTT` with password `tiger`.

Connection validation tips:

- Use the diagnostic function documented in the README to inspect wrapper, PostgreSQL, and Oracle client versions, along with relevant environment variables.
- If the server name is blank, verify that the Oracle client resolution method works from the operating system user running the PostgreSQL server.
- For CI environments, prefer explicit `dbserver` values pointing at a containerized Oracle instance.

**Section sources**
- [Makefile:7-26](file://Makefile#L7-L26)
- [sql/oracle_fdw.sql:7-13](file://sql/oracle_fdw.sql#L7-L13)
- [README.oracle_fdw:1-200](file://README.oracle_fdw#L1-L200)

### Test Case 1: Core Oracle FDW Operations
The core test script performs end-to-end setup and verification:

1. Create or update the extension.
2. Create the `oracle` foreign server and user mapping.
3. Drop existing remote objects safely using exception blocks.
4. Create Oracle tables `TYPETEST1`, `TYPETEST2`, and `GIS`.
5. Create view `TTV` and materialized view `MATTEST2`.
6. Gather Oracle statistics.
7. Insert initial timestamp data.
8. Define PostgreSQL foreign tables backed by those Oracle objects.
9. Exercise dynamic query functions such as `oracle_execute`, `oracle_query`, and `oracle_scalar`.

This test covers:

- Extension versioning and upgrade.
- Remote DDL execution.
- Numeric, character, LOB, boolean, date, interval, UUID, and binary types.
- Prefetch and LOB prefetch options.
- Missing or extra columns in foreign table definitions.
- Materialized views.
- Dynamic queries against remote PL/SQL packages.

```mermaid
flowchart TD
    A["Create extension and server"] --> B["Drop existing remote objects"]
    B --> C["Create TYPETEST1, TYPETEST2, GIS"]
    C --> D["Create TTV and MATTEST2"]
    D --> E["Gather statistics"]
    E --> F["Insert initial data"]
    F --> G["Define foreign tables"]
    G --> H["Execute dynamic queries"]
    H --> I["Compare output with expected/oracle_fdw.out"]
```

**Diagram sources**
- [sql/oracle_fdw.sql:1-200](file://sql/oracle_fdw.sql#L1-L200)
- [expected/oracle_fdw.out:1-200](file://expected/oracle_fdw.out#L1-L200)

**Section sources**
- [sql/oracle_fdw.sql:1-200](file://sql/oracle_fdw.sql#L1-L200)
- [expected/oracle_fdw.out:1-200](file://expected/oracle_fdw.out#L1-L200)
- [expected/oracle_fdw_0.out:1-200](file://expected/oracle_fdw_0.out#L1-L200)
- [expected/oracle_fdw_1.out:1-200](file://expected/oracle_fdw_1.out#L1-L200)

### Test Case 2: Dynamic Queries and PL/SQL Calls
Dynamic operations are exercised primarily in the core test script. The key interfaces are:

- `oracle_execute`: Executes statements without returning rows, typically used for DDL and setup.
- `oracle_query`: Executes a remote query and returns a set of rows with caller-defined column types.
- `oracle_scalar`: Executes a query that should return a single value and returns the first column of the first row as text.
- `oracle_call`: Invoked in the project’s feature surface for calling remote procedures or functions that modify data.

The test script demonstrates:

- Creating and invoking a remote PL/SQL package.
- Passing bind parameters using positional placeholders.
- Handling NULL parameters.
- Executing parameterized queries through both `oracle_query` and `oracle_scalar`.
- Checking behavior when a query returns no rows.
- Validating that unsupported or non-query statements are rejected appropriately.

```mermaid
sequenceDiagram
    participant PG as "PostgreSQL Session"
    participant FDW as "oracle_fdw"
    participant Oracle as "Oracle Server"

    PG->>FDW: oracle_execute("oracle", package DDL)
    FDW->>Oracle: Execute package creation
    Oracle-->>FDW: Success
    PG->>FDW: oracle_scalar("oracle", scalar query with params)
    FDW->>Oracle: Execute scalar query
    Oracle-->>FDW: Single value
    FDW-->>PG: Text value
    PG->>FDW: oracle_query("oracle", set-returning query)
    FDW->>Oracle: Execute query
    Oracle-->>FDW: Rows
    FDW-->>PG: Set of rows
```

**Diagram sources**
- [sql/oracle_fdw.sql:673-735](file://sql/oracle_fdw.sql#L673-L735)
- [README.oracle_fdw:1-200](file://README.oracle_fdw#L1-L200)

**Section sources**
- [sql/oracle_fdw.sql:673-735](file://sql/oracle_fdw.sql#L673-L735)
- [README.oracle_fdw:1-200](file://README.oracle_fdw#L1-L200)

### Test Case 3: GIS Functionality
The GIS test verifies the interaction between PostgreSQL’s PostGIS extension and Oracle’s `MDSYS.SDO_GEOMETRY` type.

It performs:

- Creation of the PostGIS extension.
- Reconnection so that the FDW recognizes PostGIS.
- Definition of a foreign table with a `geometry` column mapped to Oracle’s `GIS` table.
- Insertion of point, line string, polygon, multipolygon, multiline string, null, empty, and higher-dimensional geometries.
- Updates targeting empty geometries and Z/M/ZM dimensions.
- Simple `SELECT` and `UPDATE ... RETURNING` queries over geometry columns.

Expected errors indicate supported and unsupported geometry conversions:

- Empty points and polygons produce conversion errors.
- Measure-only dimension handling is restricted.
- Valid WKT inputs produce stable spatial output.

```mermaid
flowchart TD
    A["Enable PostGIS"] --> B["Reconnect so FDW sees PostGIS"]
    B --> C["Create foreign geometry table"]
    C --> D["Insert valid geometries"]
    D --> E["Test empty geometries"]
    E --> F["Test Z/M/ZM dimensions"]
    F --> G["Run SELECT and UPDATE RETURNING"]
    G --> H["Compare with expected/oracle_gis.out"]
```

**Diagram sources**
- [sql/oracle_gis.sql:1-56](file://sql/oracle_gis.sql#L1-L56)
- [expected/oracle_gis.out:1-78](file://expected/oracle_gis.out#L1-L78)

**Section sources**
- [sql/oracle_gis.sql:1-56](file://sql/oracle_gis.sql#L1-L56)
- [expected/oracle_gis.out:1-78](file://expected/oracle_gis.out#L1-L78)

### Test Case 4: Schema Import
The import test validates `IMPORT FOREIGN SCHEMA` against the Oracle `SCOTT` schema.

It verifies:

- Importing only selected tables and materialized views.
- Controlling whether views are skipped.
- Controlling whether tables are skipped.
- Inspecting imported foreign tables and their attributes, including FDW options and inferred types.

This ensures that schema introspection, case handling, collation selection, and view/table filtering work consistently.

**Section sources**
- [sql/oracle_import.sql:1-40](file://sql/oracle_import.sql#L1-L40)
- [expected/oracle_import.out:1-76](file://expected/oracle_import.out#L1-L76)

### Test Case 5: Join Pushdown
The join test focuses on the planner’s ability to push predicates and joins to Oracle.

It covers:

- Inner joins, natural joins, left/right/full outer joins.
- Join conditions with simple equality and expressions.
- Filters applied before or after pushdown.
- Subqueries and correlated references.
- Cases that must remain local because they involve unsupported types or constructs.
- Whole-row references, system columns, `FOR UPDATE`, `WITH` clauses, and three-way joins.
- Plan inspection through `EXPLAIN (COSTS off)` to assert the generated Oracle query embedded in the plan.

The script disables merge joins to reduce nondeterminism and analyzes the main foreign table for stable plans.

```mermaid
flowchart TD
    A["Analyze foreign table"] --> B["Disable merge joins"]
    B --> C["Test pushable joins"]
    C --> D["Test pushable filters"]
    D --> E["Test non-pushable cases"]
    E --> F["Inspect EXPLAIN output"]
    F --> G["Compare with expected/oracle_join.out"]
```

**Diagram sources**
- [sql/oracle_join.sql:1-200](file://sql/oracle_join.sql#L1-L200)
- [expected/oracle_join.out:1-120](file://expected/oracle_join.out#L1-L120)

**Section sources**
- [sql/oracle_join.sql:1-200](file://sql/oracle_join.sql#L1-L200)
- [expected/oracle_join.out:1-120](file://expected/oracle_join.out#L1-L120)

## Dependency Analysis
The regression suite has clear dependencies:

- All tests depend on the installed `oracle_fdw` extension.
- The core and GIS tests depend on the Oracle server being reachable.
- The GIS test additionally depends on PostGIS being installed and recognized by the FDW after reconnection.
- The import and join tests depend on the remote schema objects created by the core test script.
- Expected outputs depend on deterministic Oracle client/server behavior, formatting, and warning messages.

```mermaid
graph TB
    Base["oracle_fdw extension"] --> Core["Core test"]
    Base --> GIS["GIS test"]
    Base --> Import["Import test"]
    Base --> Join["Join test"]
    Core --> Oracle["Oracle server"]
    GIS --> Oracle
    GIS --> PostGIS["PostGIS extension"]
    Import --> Oracle
    Join --> Oracle
```

**Diagram sources**
- [Makefile:6-6](file://Makefile#L6-L6)
- [sql/oracle_gis.sql:1-56](file://sql/oracle_gis.sql#L1-L56)
- [sql/oracle_fdw.sql:1-200](file://sql/oracle_fdw.sql#L1-L200)

**Section sources**
- [Makefile:6-6](file://Makefile#L6-L6)
- [sql/oracle_gis.sql:1-56](file://sql/oracle_gis.sql#L1-L56)
- [sql/oracle_fdw.sql:1-200](file://sql/oracle_fdw.sql#L1-L200)

## Performance Considerations
The test suite is not a benchmark suite, but several elements affect performance and determinism:

- `ANALYZE typetest1` is run before join tests to stabilize planner decisions.
- `enable_mergejoin` is disabled to avoid merge join variability.
- Oracle statistics are gathered on the test tables to improve predicate and join estimation.
- LOB prefetch and general prefetch options are configured on the foreign table.
- `EXPLAIN (COSTS off)` is used to focus on plan shape rather than cost estimates, which may vary by optimizer settings and Oracle version.

When adding new tests:

- Prefer deterministic ordering with `ORDER BY`.
- Avoid timestamps or random data unless explicitly handled.
- Keep `EXPLAIN` output stable by disabling nondeterministic planner features where appropriate.
- Record any Oracle-specific warnings or notices that may differ across versions.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide

### Common Connection Failures
Symptoms:

- Failure to create the `oracle` server.
- Errors when executing `oracle_execute`.
- Authentication failures for user `SCOTT`.

Checks:

- Verify that the PostgreSQL process user can resolve the Oracle server using the configured naming method.
- Confirm that `ORACLE_HOME`, `TWO_TASK`, or `ORACLE_SID` are available as required by your Oracle client configuration.
- Validate credentials by connecting directly to Oracle using the same OS user and Oracle client tools.
- Use the wrapper’s diagnostic function to print version information and environment variables.

**Section sources**
- [sql/oracle_fdw.sql:7-13](file://sql/oracle_fdw.sql#L7-L13)
- [README.oracle_fdw:1-200](file://README.oracle_fdw#L1-L200)

### Expected Output Mismatches
If `pg_regress` reports differences:

1. Identify the failing test name from the `REGRESS` list.
2. Open the generated diff file created next to the expected output.
3. Determine whether the difference is:
   - An intentional change requiring an updated expected file.
   - A platform-, version-, or locale-dependent format change.
   - A real bug.
4. Update the matching file under `expected/`.
5. Re-run the suite to confirm the diff disappears.

For join tests, pay attention to query-plan hashes and Oracle-generated query strings embedded in `EXPLAIN` output.

**Section sources**
- [Makefile:6-6](file://Makefile#L6-L6)
- [expected/oracle_join.out:1-120](file://expected/oracle_join.out#L1-L120)

### Oracle-Side Diagnostics
Useful approaches:

- Use `oracle_diag` to inspect wrapper and client versions.
- Use `oracle_execute` to run lightweight Oracle diagnostic queries against the remote database.
- Check whether remote objects exist in the `SCOTT` schema before rerunning tests.
- Review Oracle logs or tracing facilities if connection or authentication failures occur outside PostgreSQL.

**Section sources**
- [README.oracle_fdw:1-200](file://README.oracle_fdw#L1-L200)

### Geometry Conversion Issues
Symptoms:

- Errors converting PostGIS geometries to `SDO_GEOMETRY`.
- Unsupported empty geometry types.
- Unexpected behavior for Z, M, or ZM dimensions.

Checks:

- Confirm that the Oracle side has the `MDSYS.SDO_GEOMETRY` type available.
- Verify that the foreign table column type is `geometry`.
- Review the expected errors for empty or unsupported geometries in `expected/oracle_gis.out`.

**Section sources**
- [sql/oracle_gis.sql:1-56](file://sql/oracle_gis.sql#L1-L56)
- [expected/oracle_gis.out:1-78](file://expected/oracle_gis.out#L1-L78)

### Continuous Integration Setup
This repository snapshot does not contain GitHub Actions workflows under `.github/workflows`. To add automated testing:

- Add a workflow that checks out the repository.
- Provision a PostgreSQL server and install the extension.
- Provision an Oracle database instance or container image compatible with the expected Oracle client.
- Export required Oracle client environment variables.
- Run `make check` to execute the regression suite.
- Upload diffs for failed tests as artifacts.
- Optionally run tests against multiple Oracle versions to detect version-specific regressions.

Trigger recommendations:

- Run on pushes and pull requests to `feature/oracle-query` and `master`.
- Include a matrix job for supported Oracle client and Oracle server versions.
- Fail the job if any `pg_regress` test fails.
- Preserve artifact diffs for quick triage.

Reporting mechanisms:

- Use GitHub Actions job summaries.
- Attach `*.diff` files from `pg_regress`.
- Capture PostgreSQL logs and Oracle client trace files when diagnosing intermittent failures.

[No sources needed since this section provides general guidance]

## Conclusion
The Oracle FDW regression suite is a focused, regression-driven test harness built on `pg_regress`. It validates extension installation, remote connectivity, dynamic query APIs, geometry handling, schema import, and join pushdown behavior. The most important maintenance task is keeping `sql/` scripts and `expected/` outputs synchronized with changes to behavior, Oracle client/server versions, and PostgreSQL planning characteristics. Debugging relies on environment configuration, `pg_regress` diffs, and the extension’s diagnostic functions.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### How to Write a New Test Case
1. Add a SQL script under `sql/`, for example `sql/my_feature.sql`.
2. Prepare the expected output under `expected/`, for example `expected/my_feature.out`.
3. Register the test name in the `REGRESS` list in `Makefile`.
4. Ensure the script:
   - Sets stable message levels.
   - Creates or resets any required remote objects.
   - Uses deterministic queries and ordering.
   - Compares both result rows and plan output where applicable.
5. Run `make check` and fix any diffs.
6. Commit both the SQL script and expected output.

**Section sources**
- [Makefile:6-6](file://Makefile#L6-L6)

### Test Data Management Strategy
The suite manages test data by creating and dropping Oracle objects inside the `SCOTT` schema during test execution:

- Existing objects are dropped using exception-safe blocks.
- Tables `TYPETEST1`, `TYPETEST2`, and `GIS` are recreated.
- View `TTV` and materialized view `MATTEST2` are recreated.
- Statistics are gathered.
- Initial rows are inserted.

Guidance for extending test data:

- Keep data minimal and deterministic.
- Use explicit values instead of sequences or current timestamps.
- Place cleanup logic at the beginning of the test script.
- Avoid mutating global test state unless necessary; prefer per-test setup.

**Section sources**
- [sql/oracle_fdw.sql:1-200](file://sql/oracle_fdw.sql#L1-L200)