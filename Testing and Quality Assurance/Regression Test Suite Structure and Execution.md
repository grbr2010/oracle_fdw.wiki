# Regression Test Suite Structure and Execution

<cite>
**Referenced Files in This Document**
- [Makefile](file://Makefile)
- [sql/oracle_fdw.sql](file://sql/oracle_fdw.sql)
- [sql/oracle_join.sql](file://sql/oracle_join.sql)
- [sql/oracle_gis.sql](file://sql/oracle_gis.sql)
- [sql/oracle_import.sql](file://sql/oracle_import.sql)
- [expected/oracle_fdw.out](file://expected/oracle_fdw.out)
- [expected/oracle_join.out](file://expected/oracle_join.out)
- [expected/oracle_gis.out](file://expected/oracle_gis.out)
- [expected/oracle_import.out](file://expected/oracle_import.out)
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

## Introduction
This document explains the regression test suite for the Oracle Foreign Data Wrapper extension. It covers how SQL test files are organized, what each test category validates, how expected output files are structured, and how to run and interpret tests using the PostgreSQL regression harness (`pg_regress`). The focus is on making the suite understandable for contributors who need to add tests, update expected results, or diagnose failures across foreign table operations, join pushdown behavior, PostGIS geometry handling, and schema import utilities.

## Project Structure
The regression suite follows a standard PostgreSQL `contrib` layout:
- `sql/`: input scripts executed by `pg_regress`.
- `expected/`: reference outputs produced from a known-good environment.
- `Makefile`: declares the test names through the `REGRESS` variable so that `make check` runs them.

```mermaid
graph TB
    subgraph "Regression Harness"
        REG["pg_regress"]
    end

    subgraph "Input Scripts"
        SFDW["sql/oracle_fdw.sql"]
        SJON["sql/oracle_join.sql"]
        SGIS["sql/oracle_gis.sql"]
        SIMP["sql/oracle_import.sql"]
    end

    subgraph "Expected Outputs"
        EFDW["expected/oracle_fdw.out"]
        EJON["expected/oracle_join.out"]
        EGIS["expected/oracle_gis.out"]
        EIMP["expected/oracle_import.out"]
    end

    subgraph "External Systems"
        ORA["Oracle Database"]
        EXT["PostgreSQL Extensions<br/>oracle_fdw, postgis"]
    end

    REG --> SFDW
    REG --> SJON
    REG --> SGIS
    REG --> SIMP

    SFDW --> EFDW
    SJON --> EJON
    SGIS --> EGIS
    SIMP --> EIMP

    SFDW --> ORA
    SJON --> ORA
    SGIS --> ORA
    SIMP --> ORA

    SGIS --> EXT
```

**Diagram sources**
- [Makefile:1-8](file://Makefile#L1-L8)
- [sql/oracle_fdw.sql:1-10](file://sql/oracle_fdw.sql#L1-L10)
- [sql/oracle_join.sql:1-10](file://sql/oracle_join.sql#L1-L10)
- [sql/oracle_gis.sql:1-10](file://sql/oracle_gis.sql#L1-L10)
- [sql/oracle_import.sql:1-8](file://sql/oracle_import.sql#L1-L8)

**Section sources**
- [Makefile:1-8](file://Makefile#L1-L8)

## Core Components
The suite has four primary test inputs, one per feature area:

| Test name | Input script | Expected file | Purpose |
|---|---|---|---|
| `oracle_fdw` | `sql/oracle_fdw.sql` | `expected/oracle_fdw.out` | Core foreign data wrapper setup, type mapping, foreign tables, and general DML against Oracle-backed tables. |
| `oracle_join` | `sql/oracle_join.sql` | `expected/oracle_join.out` | Join planning and pushdown behavior against Oracle foreign tables. |
| `oracle_gis` | `sql/oracle_gis.sql` | `expected/oracle_gis.out` | PostGIS geometry integration with Oracle `SDO_GEOMETRY`, including error paths. |
| `oracle_import` | `sql/oracle_import.sql` | `expected/oracle_import.out` | Schema import via `IMPORT FOREIGN SCHEMA`, filtering tables/views/materialized views, and attribute metadata. |

Each input script defines its own setup, executes queries, and produces textual output that must match the corresponding `.out` file exactly.

**Section sources**
- [Makefile:1-8](file://Makefile#L1-L8)
- [sql/oracle_fdw.sql:1-10](file://sql/oracle_fdw.sql#L1-L10)
- [sql/oracle_join.sql:1-10](file://sql/oracle_join.sql#L1-L10)
- [sql/oracle_gis.sql:1-10](file://sql/oracle_gis.sql#L1-L10)
- [sql/oracle_import.sql:1-8](file://sql/oracle_import.sql#L1-L8)

## Architecture Overview
At runtime, `pg_regress` executes each registered test in isolation:

1. `make check` invokes the build system.
2. The Makefile registers the four tests via `REGRESS = oracle_fdw oracle_gis oracle_import oracle_join`.
3. For each test, `pg_regress` runs the corresponding `sql/*.sql` script against a fresh PostgreSQL instance.
4. The actual output is compared against the matching `expected/*.out` file.
5. Differences are reported as test failures; identical output means the test passes.

```mermaid
sequenceDiagram
    participant Dev as "Developer"
    participant Make as "Makefile"
    participant Regress as "pg_regress"
    participant PG as "PostgreSQL Server"
    participant Oracle as "Oracle Database"
    participant Ext as "Extensions"

    Dev->>Make: make check
    Make->>Regress: Run test "oracle_fdw"
    Regress->>PG: Execute sql/oracle_fdw.sql
    PG->>Ext: CREATE EXTENSION oracle_fdw
    PG->>Oracle: Create/drop objects via oracle_execute()
    PG-->>Regress: Actual output
    Regress->>Regess: Compare with expected/oracle_fdw.out
    Regress-->>Make: Pass or fail
    Make-->>Dev: Test result
```

**Diagram sources**
- [Makefile:1-8](file://Makefile#L1-L8)
- [sql/oracle_fdw.sql:1-10](file://sql/oracle_fdw.sql#L1-L10)

**Section sources**
- [Makefile:1-8](file://Makefile#L1-L8)

## Detailed Component Analysis

### Foreign Table Operations: `oracle_fdw`
The base test sets up the extension, server, user mapping, and Oracle objects, then exercises foreign table types, data access, and maintenance commands.

Key behaviors:
- Installs and updates the `oracle_fdw` extension.
- Creates a foreign server and user mapping.
- Uses `oracle_execute` to drop, create, and populate Oracle-side objects.
- Creates multiple foreign tables mapped to the same Oracle table with different column selections.
- Gathers Oracle statistics and inserts initial rows.
- Produces deterministic query output for regression comparison.

```mermaid
flowchart TD
    Start(["Start oracle_fdw test"]) --> SetupExt["Install oracle_fdw extension"]
    SetupExt --> SetupServer["Create server and user mapping"]
    SetupServer --> DropObjects["Drop existing Oracle objects"]
    DropObjects --> CreateObjects["Create Oracle tables, views, materialized views"]
    CreateObjects --> GatherStats["Gather Oracle table statistics"]
    GatherStats --> InsertData["Insert seed data"]
    InsertData --> CreateForeignTables["Create foreign tables"]
    CreateForeignTables --> RunQueries["Run regression queries"]
    RunQueries --> End(["End oracle_fdw test"])
```

**Diagram sources**
- [sql/oracle_fdw.sql:1-10](file://sql/oracle_fdw.sql#L1-L10)

Recommended expectations:
- All setup statements succeed without errors.
- Query output matches the expected result set ordering and formatting.
- Errors are only those intentionally validated by the test.

**Section sources**
- [sql/oracle_fdw.sql:1-10](file://sql/oracle_fdw.sql#L1-L10)
- [expected/oracle_fdw.out:1-20](file://expected/oracle_fdw.out#L1-L20)

### Join Queries: `oracle_join`
This test focuses on whether portions of joins and filters are pushed down to Oracle, and it documents both pushdown and non-pushdown cases.

Key characteristics:
- Configures display settings and verbosity for stable output.
- Analyzes the foreign table before testing to stabilize plans.
- Disables merge joins to reduce plan variability.
- Tests inner, outer, natural, semi, anti, cross joins, subqueries, CTEs, and multi-table joins.
- Includes `EXPLAIN (COSTS off)` blocks to validate query plans alongside result sets.

```mermaid
flowchart TD
    JStart(["Start oracle_join test"]) --> Configure["Configure pset, verbosity, planner options"]
    Configure --> Analyze["ANALYZE typetest1"]
    Analyze --> PushdownCases["Test cases that should be pushed down"]
    PushdownCases --> NonPushdownCases["Test cases that should not be pushed down"]
    NonPushdownCases --> MultiTableJoins["Three-way and mixed join combinations"]
    MultiTableJoins --> JEnd(["End oracle_join test"])
```

**Diagram sources**
- [sql/oracle_join.sql:1-20](file://sql/oracle_join.sql#L1-L20)

Interpretation guidance:
- A failure may indicate changed pushdown behavior, altered query plan text, or inconsistent result ordering.
- Because this test includes `EXPLAIN` output, even plan changes can cause diffs.

**Section sources**
- [sql/oracle_join.sql:1-20](file://sql/oracle_join.sql#L1-L20)
- [expected/oracle_join.out:1-20](file://expected/oracle_join.out#L1-L20)

### GIS Functionality: `oracle_gis`
This test validates PostGIS geometry integration with Oracle geometry types.

Key behaviors:
- Enables the `postgis` extension and reconnects so the foreign data wrapper recognizes PostGIS types.
- Creates a foreign table with a `geometry` column backed by an Oracle `MDSYS.SDO_GEOMETRY` table.
- Inserts various geometry shapes, including 2D, Z, M, and NULL values.
- Exercises empty geometries and unsupported dimension combinations, asserting specific error messages.
- Validates SELECT and `UPDATE ... RETURNING` behavior.

```mermaid
flowchart TD
    GStart(["Start oracle_gis test"]) --> EnablePostGIS["CREATE EXTENSION postgis and reconnect"]
    EnablePostGIS --> CreateGeoTable["Create foreign geometry table"]
    CreateGeoTable --> InsertGeometries["Insert valid and edge-case geometries"]
    InsertGeometries --> EmptyGeometryChecks["Validate empty geometry error handling"]
    EmptyGeometryChecks --> DimensionChecks["Validate unsupported dimension error handling"]
    DimensionChecks --> SelectReturning["Test SELECT and UPDATE ... RETURNING"]
    SelectReturning --> GEnd(["End oracle_gis test"])
```

**Diagram sources**
- [sql/oracle_gis.sql:1-10](file://sql/oracle_gis.sql#L1-L10)

Failure diagnostics:
- Geometry conversion errors are intentional and part of the expected output.
- If error messages differ, the failure likely reflects Oracle version differences, PostGIS behavior, or client encoding issues.

**Section sources**
- [sql/oracle_gis.sql:1-56](file://sql/oracle_gis.sql#L1-L56)
- [expected/oracle_gis.out:1-78](file://expected/oracle_gis.out#L1-L78)

### Import Utilities: `oracle_import`
This test validates `IMPORT FOREIGN SCHEMA` behavior, including selective imports and metadata inspection.

Key behaviors:
- Creates the `import` schema.
- Imports selected Oracle objects into the local schema with case and collation options.
- Demonstrates skipping tables or views/matviews.
- Inspects foreign table definitions and attribute-level foreign data wrapper options.

```mermaid
flowchart TD
    IStart(["Start oracle_import test"]) --> CreateSchema["CREATE SCHEMA import"]
    CreateSchema --> ImportFirstSet["Import tables and materialized view"]
    ImportFirstSet --> VerifyFirstSet["Verify imported foreign tables and options"]
    VerifyFirstSet --> ImportSecondSet["Re-import with skip flags"]
    ImportSecondSet --> VerifySecondSet["Verify updated foreign tables"]
    VerifySecondSet --> InspectAttributes["Inspect attribute types and FDW options"]
    InspectAttributes --> IEnd(["End oracle_import test"])
```

**Diagram sources**
- [sql/oracle_import.sql:1-15](file://sql/oracle_import.sql#L1-L15)

Interpretation guidance:
- Output order matters because the queries include `ORDER BY`.
- Attribute lists must remain stable; adding columns to underlying Oracle tables requires updating expected output.

**Section sources**
- [sql/oracle_import.sql:1-40](file://sql/oracle_import.sql#L1-L40)
- [expected/oracle_import.out:1-76](file://expected/oracle_import.out#L1-L76)

## Dependency Analysis
Tests have explicit and implicit dependencies:

- Shared Oracle objects: `oracle_fdw.sql` creates Oracle tables, views, and materialized views used by other tests.
- Local foreign tables: `oracle_fdw.sql` defines `typetest1`, `shorty`, and `longy`; `oracle_join.sql` depends on these local foreign tables.
- PostGIS dependency: `oracle_gis.sql` enables the `postgis` extension and assumes the Oracle `GIS` table exists.
- Import dependency: `oracle_import.sql` expects the Oracle objects created by the base setup to be available.

```mermaid
graph LR
    Base["oracle_fdw.sql<br/>Creates Oracle objects and local foreign tables"] --> Join["oracle_join.sql<br/>Uses local foreign tables"]
    Base --> Import["oracle_import.sql<br/>Imports Oracle objects"]
    Base --> GIS["oracle_gis.sql<br/>Requires Oracle GIS table and PostGIS"]
```

**Diagram sources**
- [sql/oracle_fdw.sql:1-10](file://sql/oracle_fdw.sql#L1-L10)
- [sql/oracle_join.sql:1-10](file://sql/oracle_join.sql#L1-L10)
- [sql/oracle_gis.sql:1-10](file://sql/oracle_gis.sql#L1-L10)
- [sql/oracle_import.sql:1-8](file://sql/oracle_import.sql#L1-L8)

Practical implications:
- Run all tests together when possible so shared state is established consistently.
- If running a subset, ensure prerequisites such as the Oracle server, credentials, and extensions are already present.
- The suite does not currently use `pg_regress` skip logic; conditional execution based on Oracle capabilities must be handled inside SQL scripts if needed.

**Section sources**
- [sql/oracle_fdw.sql:1-10](file://sql/oracle_fdw.sql#L1-L10)
- [sql/oracle_join.sql:1-10](file://sql/oracle_join.sql#L1-L10)
- [sql/oracle_gis.sql:1-10](file://sql/oracle_gis.sql#L1-L10)
- [sql/oracle_import.sql:1-8](file://sql/oracle_import.sql#L1-L8)

## Performance Considerations
- The join test stabilizes plans by disabling merge joins and analyzing the foreign table. This reduces nondeterministic plan selection but may hide optimizer changes.
- Oracle statistics gathering occurs during setup to improve remote query planning stability.
- Large LOB and geometry payloads increase round-trip overhead; keep regression datasets small enough to run quickly while still covering important code paths.
- Reconnecting after enabling PostGIS avoids caching issues in the foreign data wrapper.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide

### How to run tests
- Run all regression tests:
  - `make check`
- Run individual tests:
  - `make check TESTS=oracle_fdw`
  - `make check TESTS=oracle_join`
  - `make check TESTS=oracle_gis`
  - `make check TESTS=oracle_import`
- Run filtered subsets:
  - Provide a comma-separated list: `make check TESTS=oracle_fdw,oracle_import`

These commands are driven by the `REGRESS` declaration in the Makefile.

**Section sources**
- [Makefile:1-8](file://Makefile#L1-L8)

### Interpreting test results
- **Pass**: actual output equals the expected output.
- **Fail**: `pg_regress` reports differences between actual and expected output.
- Common diff locations:
  - Query result rows or row counts.
  - Error message text.
  - `EXPLAIN` output text.
  - Metadata queries showing foreign table attributes and options.

### Comparing actual vs expected outputs
- After regenerating output, compare the new file with the committed expected file.
- Look for:
  - Different column orderings.
  - New or missing rows.
  - Changed error messages.
  - Altered plan text in `EXPLAIN` output.
- When updating expected output, ensure the change is intentional and documented.

### Version-specific and capability-dependent tests
- The current scripts do not use `pg_regress` skip conditions. Conditional execution should be implemented directly in SQL where necessary.
- For Oracle capability checks, wrap optional features in PL/SQL checks that raise or skip tests conditionally.
- For PostGIS availability, rely on the extension creation and handle missing functionality gracefully within the script.

### Common failure causes
- Missing Oracle connection configuration:
  - Ensure the Oracle server, username, password, and database identifier are configured as the test expects.
- Extension mismatches:
  - `oracle_fdw` must be installed and updatable to the version referenced by the test.
  - `postgis` must be available for the GIS test.
- Environment differences:
  - Locale, timezone, character set, and Oracle client library versions can alter output.
- Plan instability:
  - The join test controls some planner settings; avoid changing those unless validating optimizer behavior explicitly.

**Section sources**
- [sql/oracle_fdw.sql:1-10](file://sql/oracle_fdw.sql#L1-L10)
- [sql/oracle_gis.sql:1-10](file://sql/oracle_gis.sql#L1-L10)
- [sql/oracle_join.sql:1-10](file://sql/oracle_join.sql#L1-L10)

## Conclusion
The regression suite is organized around four focused test areas: core foreign table operations, join pushdown behavior, PostGIS geometry integration, and schema import utilities. Each test pairs an input script under `sql/` with a deterministic expected output under `expected/`. The Makefile registers the tests so they run through `pg_regress`. Contributors should preserve determinism, avoid unnecessary plan variability, and update expected outputs only when behavior intentionally changes. When adding new tests, follow the existing patterns: clear setup, stable ordering, explicit error expectations, and documentation of any external dependencies.