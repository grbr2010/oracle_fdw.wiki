# Testing and Validation Strategies

<cite>
**Referenced Files in This Document**
- [README.oracle_fdw](file://README.oracle_fdw)
- [Makefile](file://Makefile)
- [REVIEW_feature-oracle-query.md](file://REVIEW_feature-oracle-query.md)
- [REVIEW_feature-oracle-query_f6bac80.md](file://REVIEW_feature-oracle-query_f6bac80.md)
- [doc/usage-examples.md](file://doc/usage-examples.md)
- [sql/oracle_fdw.sql](file://sql/oracle_fdw.sql)
- [sql/oracle_join.sql](file://sql/oracle_join.sql)
- [sql/oracle_import.sql](file://sql/oracle_import.sql)
- [sql/oracle_gis.sql](file://sql/oracle_gis.sql)
- [expected/oracle_fdw.out](file://expected/oracle_fdw.out)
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

## Introduction
This document defines a comprehensive testing and validation strategy for verifying migrated Oracle database-link behavior against the new `oracle_query`, `oracle_scalar`, `oracle_call`, and `oracle_exec` functions provided by the forked `oracle_fdw` extension. It focuses on functional equivalence, error equivalence, edge-case coverage, regression suites, performance benchmarking, data consistency, transaction boundary testing, concurrency, test environment setup, mock data preparation, and automated pipeline integration.

The repository already provides:
- A PostgreSQL regression framework using `sql/` scripts and `expected/*.out` baselines.
- Test setup that creates foreign servers, mappings, Oracle tables, views, materialized views, PostGIS geometry tables, and statistics.
- Review findings identifying missing DML support through plain SQL, subtransaction savepoint defects, RAW binding issues, security privileges, read-only transaction handling, and resource leaks.

These artifacts form the foundation for building equivalence tests between legacy database-link calls and the new function-based migration path.

**Section sources**
- [README.oracle_fdw](file://README.oracle_fdw)
- [Makefile](file://Makefile)
- [REVIEW_feature-oracle-query.md](file://REVIEW_feature-oracle-query.md)
- [REVIEW_feature-oracle-query_f6bac80.md](file://REVIEW_feature-oracle-query_f6bac80.md)

## Project Structure
The testing surface is organized around three layers:

| Layer | Purpose | Repository Evidence |
|---|---|---|
| SQL test definitions | Describe setup, queries, expected plan shapes, and result rows | `sql/oracle_fdw.sql`, `sql/oracle_join.sql`, `sql/oracle_import.sql`, `sql/oracle_gis.sql` |
| Expected output baselines | Freeze deterministic terminal output for regression comparison | `expected/oracle_fdw.out`, `expected/oracle_join.out`, plus additional numbered outputs |
| Build and regression orchestration | Declare extension files, documentation, and regression test names | `Makefile` |

```mermaid
flowchart TD
    Makefile["Makefile<br/>REGRESS = oracle_fdw oracle_gis oracle_import oracle_join"] --> Regression["PostgreSQL regtest runner"]
    Regression --> SetupSQL["sql/oracle_fdw.sql<br/>Setup foreign server, mapping, tables, views, stats"]
    Regression --> JoinSQL["sql/oracle_join.sql<br/>EXPLAIN and SELECT join scenarios"]
    Regression --> ImportSQL["sql/oracle_import.sql<br/>IMPORT FOREIGN SCHEMA behavior"]
    Regression --> GISQL["sql/oracle_gis.sql<br/>PostGIS geometry foreign table"]
    SetupSQL --> ExpectedFDW["expected/oracle_fdw.out"]
    JoinSQL --> ExpectedJoin["expected/oracle_join.out"]
    ImportSQL --> ExpectedImport["expected/oracle_import.out"]
    GISQL --> ExpectedGIS["expected/oracle_gis.out"]
```

**Diagram sources**
- [Makefile:1-42](file://Makefile#L1-L42)
- [sql/oracle_fdw.sql:1-200](file://sql/oracle_fdw.sql#L1-L200)
- [sql/oracle_join.sql:1-200](file://sql/oracle_join.sql#L1-L200)
- [sql/oracle_import.sql:1-40](file://sql/oracle_import.sql#L1-L40)
- [sql/oracle_gis.sql:1-56](file://sql/oracle_gis.sql#L1-L56)
- [expected/oracle_fdw.out:1-200](file://expected/oracle_fdw.out#L1-L200)
- [expected/oracle_join.out:1-200](file://expected/oracle_join.out#L1-L200)

**Section sources**
- [Makefile:1-42](file://Makefile#L1-L42)
- [sql/oracle_fdw.sql:1-200](file://sql/oracle_fdw.sql#L1-L200)
- [sql/oracle_join.sql:1-200](file://sql/oracle_join.sql#L1-L200)
- [sql/oracle_import.sql:1-40](file://sql/oracle_import.sql#L1-L40)
- [sql/oracle_gis.sql:1-56](file://sql/oracle_gis.sql#L1-L56)
- [expected/oracle_fdw.out:1-200](file://expected/oracle_fdw.out#L1-L200)
- [expected/oracle_join.out:1-200](file://expected/oracle_join.out#L1-L200)

## Core Components
For migration validation, treat the following components as test targets:

| Component | Role in Migration Validation | Relevant Test Focus |
|---|---|---|
| `oracle_execute(server, statement)` | Executes non-result-returning remote statements; used to prepare Oracle schema and seed data | DDL/DML side effects, implicit commits, error propagation |
| `oracle_query(server, stmt, params)` | Returns typed set-of-rows from arbitrary remote SQL | Functional equivalence vs. database link selects, bind parameters, column definition list, unsupported types |
| `oracle_scalar(server, stmt, params)` | Returns first column of first row as text | Scalar replacement for simple database-link function calls |
| `oracle_call(server, func, VARIADIC args)` | Calls remote functions via anonymous PL/SQL block | DML-capable function calls, OUT-like behavior through PL/SQL wrapper |
| `oracle_exec(server, block, VARIADIC args)` | Executes arbitrary remote PL/SQL blocks | Block-level control flow, placeholder usage, return value semantics |
| Foreign table scan path | Existing FDW query pushdown path | Ensure new functions do not regress existing foreign table behavior |
| Upgrade path | 1.2 to 1.3 extension upgrade | Backward compatibility, privilege revocation, installed object inventory |

Key evidence:
- The README documents the purpose and usage of these functions and distinguishes `oracle_query` (set-returning) from `oracle_scalar` (single-value).
- The review documents missing PL/SQL DML path at an earlier commit, then later adds `oracle_call` and `oracle_exec`.
- The build declares `REGRESS = oracle_fdw oracle_gis oracle_import oracle_join`, which drives the regression suite.

**Section sources**
- [README.oracle_fdw](file://README.oracle_fdw)
- [REVIEW_feature-oracle-query.md](file://REVIEW_feature-oracle-query.md)
- [REVIEW_feature-oracle-query_f6bac80.md](file://REVIEW_feature-oracle-query_f6bac80.md)
- [Makefile:1-42](file://Makefile#L1-L42)

## Architecture Overview
The testing architecture compares two execution paths for equivalent Oracle operations:

```mermaid
graph TB
    Client["PostgreSQL client or regression runner"] --> Extension["oracle_fdw extension"]
    Extension --> LegacyPath["Legacy path:<br/>database links and remote PL/SQL calls"]
    Extension --> NewPath["New path:<br/>oracle_execute / oracle_query / oracle_scalar / oracle_call / oracle_exec"]
    NewPath --> OCI["Oracle Instant Client / libclntsh"]
    LegacyPath --> OCI
    OCI --> OracleDB["Oracle Database"]
    Extension --> PGState["PostgreSQL session state,<br/>transactions, savepoints"]
    OracleDB --> OracleState["Oracle session state,<br/>savepoints, transactions"]
```

Testing validates:
- Result equivalence: same rows, columns, nullability, ordering when ordered.
- Error equivalence: same logical error conditions and acceptable differences in vendor-specific messages.
- Side-effect equivalence: same committed or rolled-back changes.
- Plan equivalence where relevant: confirm pushdown expectations are preserved.
- Resource and transaction equivalence: no connection, cursor, or savepoint leaks across normal and exceptional flows.

**Diagram sources**
- [Makefile:1-42](file://Makefile#L1-L42)
- [README.oracle_fdw](file://README.oracle_fdw)

## Detailed Component Analysis

### Functional Equivalence Testing Pattern
Functional equivalence tests should compare results between the legacy database-link approach and the new function implementation.

Recommended pattern:
1. Prepare identical Oracle state using `oracle_execute`.
2. Execute the legacy-equivalent operation.
3. Execute the new function call with the same logical inputs.
4. Compare normalized result sets.
5. Record EXPLAIN plans where query shape matters.

```mermaid
sequenceDiagram
    participant Runner as "Regression Runner"
    participant PG as "PostgreSQL"
    participant FDW as "oracle_fdw"
    participant Oracle as "Oracle Database"

    Runner->>PG: Run setup script
    PG->>FDW: oracle_execute('oracle', schema_setup)
    FDW->>Oracle: Create tables/views/stats
    Oracle-->>FDW: Success or error

    Runner->>PG: Run legacy-equivalent query
    PG->>Oracle: Database-link-style operation

    Runner->>PG: Run new function query
    PG->>FDW: oracle_query / oracle_scalar / oracle_call / oracle_exec
    FDW->>Oracle: Bind parameters and execute
    Oracle-->>FDW: Rows, scalar, or status
    FDW-->>PG: Typed result or text

    Runner->>PG: Compare normalized outputs
    Runner->>PG: Compare EXPLAIN plans if applicable
```

**Diagram sources**
- [sql/oracle_fdw.sql:1-200](file://sql/oracle_fdw.sql#L1-L200)
- [README.oracle_fdw](file://README.oracle_fdw)

Validation rules:
- Use stable sort keys when comparing sets.
- Normalize timestamps, intervals, and locale-dependent formatting.
- Treat vendor-specific error detail strings as non-equal unless explicitly version-tolerant.
- For `oracle_query`, enforce column definition lists and validate column counts.
- For `oracle_scalar`, assert NULL behavior when zero rows or NULL first column are returned.

**Section sources**
- [README.oracle_fdw](file://README.oracle_fdw)
- [sql/oracle_fdw.sql:1-200](file://sql/oracle_fdw.sql#L1-L200)

### Input/Output Comparison Strategy
Input/output comparison should cover:

| Category | Inputs | Expected Output Behavior |
|---|---|---|
| Numeric types | Integer, floating-point, fixed precision, special values | Type conversion matches declared column types; rounding and overflow behavior documented |
| Character types | ASCII, Unicode, empty strings, embedded NUL | String representation validated; embedded NUL rejected where required |
| Temporal types | DATE, TIMESTAMP WITH TIME ZONE, INTERVAL DAY TO SECOND, INTERVAL YEAR TO MONTH | Timezone and interval semantics consistent with legacy behavior |
| Binary types | RAW, BLOB, LONG RAW | Byte-for-byte equivalence; avoid hex-string interpretation bugs |
| Large objects | CLOB, NCLOB, BLOB | Prefetch and truncation behavior validated |
| Nulls | NULL bind parameters, NULL result columns | SQL NULL propagated correctly |
| Parameter arrays | Positional `:1..:N`, repeated placeholders, gap-free indices | Placeholder validation and bind count cross-checking |

Evidence from the repository shows extensive type coverage in the setup script and explicit documentation of parameter binding and result semantics.

**Section sources**
- [sql/oracle_fdw.sql:1-200](file://sql/oracle_fdw.sql#L1-L200)
- [README.oracle_fdw](file://README.oracle_fdw)

### Error Condition Validation
Error validation must distinguish:
- Logical errors: invalid function name, wrong argument count, unsupported data type.
- Remote Oracle errors: missing table, invalid identifier, DML inside pure SQL context.
- Session/resource errors: open cursors, memory allocation failures, interrupted calls.

Recommended assertions:
- Error category is preserved.
- Vendor error code is captured when meaningful.
- Error detail contains enough diagnostic information without leaking secrets.
- Errors do not leave connections, statements, or savepoints in inconsistent states.

The review identifies several error-path concerns:
- Statement-handle leaks during prepare/describe failures.
- Uninitialized `:p0` buffer in PL/SQL function-call paths.
- Placeholder validation desynchronization with alternative quoting.
- Savepoint suppression after implicit DDL commit.

**Section sources**
- [REVIEW_feature-oracle-query.md](file://REVIEW_feature-oracle-query.md)
- [REVIEW_feature-oracle-query_f6bac80.md](file://REVIEW_feature-oracle-query_f6bac80.md)

### Edge Case Coverage
Edge cases should include:

| Edge Case | Why It Matters |
|---|---|
| Zero-row result from `oracle_scalar` | Must return NULL rather than raising a confusing error |
| Multi-column result from `oracle_scalar` | Only first column of first row should be consumed |
| Empty result set from `oracle_query` | Should return an empty set with correct column metadata |
| Embedded NUL in returned string | Must be rejected according to implementation policy |
| RAW bound as binary versus hex string | Avoids misinterpreting ASCII hex digits as bytes |
| Negative INTERVAL DAY TO SECOND | Validates numeric string conversion |
| Very large LOB or long string | Validates prefetch, limits, and truncation behavior |
| Unsupported Oracle type in select list | Should fail early with a clear message |
| Invalid function name or overly long identifier | Should fail before opening unnecessary remote state |

The repository’s review notes specific failures for RAW binding, negative intervals, and uninitialized buffers, making them high-priority edge cases.

**Section sources**
- [REVIEW_feature-oracle-query.md](file://REVIEW_feature-oracle-query.md)
- [REVIEW_feature-oracle-query_f6bac80.md](file://REVIEW_feature-oracle-query_f6bac80.md)

### Transaction Boundary Testing
Transaction testing should verify:

1. Normal commit: local COMMIT commits remote changes made through the new functions.
2. Normal rollback: local ROLLBACK rolls back remote changes.
3. Subtransaction abort: nested subtransactions create and roll back appropriate remote savepoints.
4. Implicit DDL commit: Oracle DDL implicitly commits and destroys savepoints; outer transaction boundaries remain correct afterward.
5. Read-only mode: `BEGIN READ ONLY;` should not allow remote writes through new functions.
6. Connection closure during transaction: `oracle_close_connections` should respect active DML state.

```mermaid
flowchart TD
    Start(["Start PostgreSQL transaction"]) --> Level1["Level 1"]
    Level1 --> SavepointS2["Create remote savepoint s2"]
    SavepointS2 --> Level2{"Nested subtransaction?"}
    Level2 -->|Yes| Level2Tx["Level 2 subtransaction"]
    Level2Tx --> SavepointS3["Create remote savepoint s3"]
    SavepointS3 --> DML["Remote DML"]
    DML --> RollbackInner{"Rollback inner?"}
    RollbackInner -->|Yes| RollbackS3["ROLLBACK TO SAVEPOINT s3"]
    RollbackS3 --> CommitOuter["Commit outer"]
    RollbackInner -->|No| CommitOuter
    Level2 -->|No| CommitOuter
    CommitOuter --> CheckConsistency["Check Oracle consistency"]
```

**Diagram sources**
- [REVIEW_feature-oracle-query_f6bac80.md](file://REVIEW_feature-oracle-query_f6bac80.md)

**Section sources**
- [REVIEW_feature-oracle-query.md](file://REVIEW_feature-oracle-query.md)
- [REVIEW_feature-oracle-query_f6bac80.md](file://REVIEW_feature-oracle-query_f6bac80.md)

### Concurrent Access Scenarios
Concurrent testing should cover:

- Multiple PostgreSQL sessions calling the same remote function concurrently.
- Mixed readers and writers invoking `oracle_query`, `oracle_call`, and `oracle_exec`.
- Long-running scans via `oracle_query` while other sessions modify referenced objects.
- Connection pooling reuse across concurrent sessions.
- Concurrency under isolation levels supported by the foreign server configuration.

Validation criteria:
- No deadlocks on Oracle side caused by PG-level transaction coordination.
- Consistent reads where expected.
- No interleaved partial results.
- No shared-state corruption such as process-global read-only flags affecting unrelated connections.

The review highlights a process-global `readonly` flag concern, making it essential to validate multi-server or mixed-read-write concurrency.

**Section sources**
- [REVIEW_feature-oracle-query_f6bac80.md](file://REVIEW_feature-oracle-query_f6bac80.md)

### Data Consistency Validation
Data consistency checks should run after both legacy and new executions:

| Check | Description |
|---|---|
| Row-count parity | Same number of inserted, updated, or deleted rows |
| Primary-key integrity | No duplicates or orphaned references |
| Value parity | Exact byte-wise equality for binary and numeric fields |
| Null parity | Same NULL distribution per column |
| Ordering parity | Stable ordering applied before comparison |
| Metadata parity | Column types, lengths, and constraints match expectations |
| Materialized-view refresh parity | Refreshed views reflect the same base data |

The existing setup creates `TYPETEST1`, `TYPETEST2`, a view `TTV`, a materialized view `MATTES2`, and a PostGIS `GIS` table, providing a broad data-model baseline.

**Section sources**
- [sql/oracle_fdw.sql:1-200](file://sql/oracle_fdw.sql#L1-L200)
- [sql/oracle_gis.sql:1-56](file://sql/oracle_gis.sql#L1-L56)

### Regression Test Suite Design
Use the existing PostgreSQL regression framework as the backbone:

1. Keep existing `sql/oracle_fdw.sql`, `sql/oracle_join.sql`, `sql/oracle_import.sql`, and `sql/oracle_gis.sql` as baseline regression suites.
2. Add migration-equivalence test scripts, e.g., `sql/oracle_migration_equivalence.sql`.
3. Maintain corresponding `expected/oracle_migration_equivalence.out`.
4. Register new tests in `Makefile` under `REGRESS`.
5. Version-test expected outputs where Oracle versions differ, as seen with `expected/oracle_fdw_5.out`.

```mermaid
flowchart LR
    ExistingTests["Existing regression scripts"] --> Baseline["Baseline expected outputs"]
    MigrationTests["Migration equivalence scripts"] --> MigrationExpected["Migration expected outputs"]
    Baseline --> Regtest["regress driver"]
    MigrationExpected --> Regtest
    Regtest --> Pass["All outputs match"]
    Regtest --> Fail["Diff report produced"]
```

**Diagram sources**
- [Makefile:1-42](file://Makefile#L1-L42)
- [expected/oracle_fdw.out:1-200](file://expected/oracle_fdw.out#L1-L200)
- [expected/oracle_join.out:1-200](file://expected/oracle_join.out#L1-L200)

**Section sources**
- [Makefile:1-42](file://Makefile#L1-L42)
- [sql/oracle_fdw.sql:1-200](file://sql/oracle_fdw.sql#L1-L200)
- [sql/oracle_join.sql:1-200](file://sql/oracle_join.sql#L1-L200)
- [sql/oracle_import.sql:1-40](file://sql/oracle_import.sql#L1-L40)
- [sql/oracle_gis.sql:1-56](file://sql/oracle_gis.sql#L1-L56)

### Performance Benchmarking Methodology
Performance comparisons should measure:

| Metric | Measurement Approach |
|---|---|
| Execution time | Wall-clock time per query, including network round trips |
| CPU utilization | Server-side CPU usage during query execution |
| Memory consumption | Backend memory growth and peak usage |
| Network traffic | Bytes sent/received over Oracle client interface |
| Oracle-side cost | Query execution statistics from Oracle |
| I/O | Disk and temporary file usage where applicable |

Benchmark design principles:
- Warm up connections and caches before measuring.
- Repeat each workload multiple times and report median and variance.
- Separate network latency from computation where possible.
- Compare both small single-row scalar calls and larger set-returning queries.
- Include EXPLAIN plan analysis to detect regressions in pushdown behavior.
- Capture Oracle execution statistics for statements executed through `oracle_query`.

The repository demonstrates pushdown expectations in `sql/oracle_join.sql`, including EXPLAIN plans showing generated Oracle queries.

**Section sources**
- [sql/oracle_join.sql:1-200](file://sql/oracle_join.sql#L1-L200)

### Test Environment Setup
A reproducible environment should include:

| Component | Required State |
|---|---|
| PostgreSQL | Installed version matching CI, with `pg_config` available |
| Oracle client | Instant Client or full client libraries linked into `oracle_fdw.so` |
| Oracle database | Schema user `SCOTT` with password `tiger`, demo tables, views, materialized views, and PL/SQL functions/procedures |
| Extensions | `oracle_fdw` installed and upgraded to 1.3 |
| Optional extensions | `postgis` for geometry tests |
| Roles | Application roles granted `EXECUTE` on dynamic functions |
| Configuration | Foreign server `oracle` configured with `dbserver`, isolation level, NLS, timezone options |

The usage examples document a minimal setup and note the need for Oracle client libraries and environment variables such as `TWO_TASK`, `ORACLE_HOME`, and `ORACLE_SID`.

**Section sources**
- [doc/usage-examples.md](file://doc/usage-examples.md)
- [sql/oracle_fdw.sql:1-200](file://sql/oracle_fdw.sql#L1-L200)

### Mock Data Preparation
Mock data should be prepared deterministically:

1. Drop and recreate Oracle tables, views, and materialized views.
2. Insert known base rows covering all supported types.
3. Gather statistics where query planning depends on them.
4. Seed PostGIS geometry data for geometry-specific tests.
5. Create PL/SQL functions and procedures representing legacy database-link behavior.
6. Record the expected state before running migration-equivalence tests.

The existing setup script already performs this kind of initialization, including dropping existing objects, creating tables, gathering statistics, inserting timestamp rows, and creating materialized views.

**Section sources**
- [sql/oracle_fdw.sql:1-200](file://sql/oracle_fdw.sql#L1-L200)
- [sql/oracle_gis.sql:1-56](file://sql/oracle_gis.sql#L1-L56)

### Automated Testing Pipeline Integration
Automated validation should integrate the following stages:

1. **Build stage**: Compile `oracle_fdw` against the target PostgreSQL and Oracle client.
2. **Install stage**: Install extension files and shared library.
3. **Database bootstrap**: Start PostgreSQL and Oracle, create users, grant privileges, and initialize schema.
4. **Extension install**: Install and upgrade `oracle_fdw` to version 1.3.
5. **Privilege hardening**: Revoke `EXECUTE` from untrusted roles and grant only needed roles.
6. **Regression run**: Execute `make check` or equivalent regtest invocation.
7. **Equivalence run**: Execute migration-equivalence test scripts.
8. **Performance run**: Execute benchmark workloads and collect metrics.
9. **Report generation**: Produce diffs for failed tests and performance deltas.

The repository’s `Makefile` declares the regression test names, and the review mentions CI grants for `CREATE PROCEDURE`, indicating CI automation awareness.

**Section sources**
- [Makefile:1-42](file://Makefile#L1-L42)
- [REVIEW_feature-oracle-query.md](file://REVIEW_feature-oracle-query.md)

## Dependency Analysis
The testing strategy depends on several interconnected parts of the codebase:

```mermaid
graph LR
    Makefile["Makefile"] --> REGRESS["REGRESS test names"]
    REGRESS --> SQLFDW["sql/oracle_fdw.sql"]
    REGRESS --> SQLJOIN["sql/oracle_join.sql"]
    REGRESS --> SQLIMPORT["sql/oracle_import.sql"]
    REGRESS --> SQLGIS["sql/oracle_gis.sql"]
    SQLFDW --> EXPECTEDFDW["expected/oracle_fdw.out"]
    SQLJOIN --> EXPECTEDJOIN["expected/oracle_join.out"]
    SQLFDW --> README["README.oracle_fdw"]
    SQLFDW --> REVIEW["REVIEW_feature-oracle-query.md"]
    SQLFDW --> REVIEWSEC["REVIEW_feature-oracle-query_f6bac80.md"]
```

**Diagram sources**
- [Makefile:1-42](file://Makefile#L1-L42)
- [sql/oracle_fdw.sql:1-200](file://sql/oracle_fdw.sql#L1-L200)
- [sql/oracle_join.sql:1-200](file://sql/oracle_join.sql#L1-L200)
- [sql/oracle_import.sql:1-40](file://sql/oracle_import.sql#L1-L40)
- [sql/oracle_gis.sql:1-56](file://sql/oracle_gis.sql#L1-L56)
- [expected/oracle_fdw.out:1-200](file://expected/oracle_fdw.out#L1-L200)
- [expected/oracle_join.out:1-200](file://expected/oracle_join.out#L1-L200)
- [README.oracle_fdw](file://README.oracle_fdw)
- [REVIEW_feature-oracle-query.md](file://REVIEW_feature-oracle-query.md)
- [REVIEW_feature-oracle-query_f6bac80.md](file://REVIEW_feature-oracle-query_f6bac80.md)

Key dependency risks:
- Adding new SQL entry points requires corresponding expected outputs.
- Oracle version differences require separate expected outputs, as shown by the `_0`, `_1`, ..., `_5` naming convention.
- Security-related changes affect which roles can call dynamic functions and whether `PUBLIC` retains dangerous privileges.
- Transaction and savepoint changes affect all tests involving subtransactions and DDL.

**Section sources**
- [Makefile:1-42](file://Makefile#L1-L42)
- [REVIEW_feature-oracle-query.md](file://REVIEW_feature-oracle-query.md)
- [REVIEW_feature-oracle-query_f6bac80.md](file://REVIEW_feature-oracle-query_f6bac80.md)

## Performance Considerations
Performance testing should complement correctness testing because migration equivalence does not guarantee equal efficiency.

Recommendations:
- Measure end-to-end latency for scalar function replacements and bulk row retrieval.
- Validate that `oracle_query` does not fetch more data than necessary when callers use `LIMIT` or restrictive predicates.
- Monitor Oracle-side cursor counts and memory usage.
- Compare EXPLAIN output to ensure pushdown is preserved for foreign table scans and new function calls where applicable.
- Track resource cleanup after errors, especially statement handles and sessions.
- Include stress tests with many short-lived calls and fewer long-running calls.

The repository’s join tests demonstrate EXPLAIN output containing generated Oracle queries, which can be used to validate that new approaches do not unintentionally bypass pushdown.

**Section sources**
- [sql/oracle_join.sql:1-200](file://sql/oracle_join.sql#L1-L200)

## Troubleshooting Guide
Common testing problems and their likely causes:

| Symptom | Likely Cause | Validation Action |
|---|---|---|
| Tests pass locally but fail in CI | Oracle client version, environment variables, or permissions differ | Inspect `ORACLE_HOME`, `ORACLE_SID`, `TWO_TASK`, and role privileges |
| `oracle_query` raises ORA-14551 | Attempting DML inside a pure SQL context | Switch to `oracle_call` or `oracle_exec` for DML |
| Procedure with OUT parameters fails with invalid identifier | Calling procedure through `SELECT` instead of PL/SQL block | Use `oracle_exec` with anonymous block |
| RAW columns appear as ASCII hex strings | String binding interpreted incorrectly by PostgreSQL | Validate binary binding and column type mapping |
| Nested subtransaction rollback does not restore Oracle state | Savepoint tracking or implicit DDL commit issue | Reproduce nested DDL/DML scenario and inspect savepoint state |
| `oracle_close_connections` closes connections unexpectedly | Missing `dml_in_transaction` tracking | Verify whether remote DML occurred before closing |
| Read-only PostgreSQL transaction allows remote writes | `transaction_read_only` ignored during connection setup | Enforce read-only policy at connection creation |
| Open cursor limit reached after error loop | Statement handle leak on prepare/describe failure | Reproduce error-loop test and inspect open cursors |

The review documents most of these symptoms with precise locations and verification steps.

**Section sources**
- [REVIEW_feature-oracle-query.md](file://REVIEW_feature-oracle-query.md)
- [REVIEW_feature-oracle-query_f6bac80.md](file://REVIEW_feature-oracle-query_f6bac80.md)

## Conclusion
The migration from Oracle database-link calls to `oracle_query`, `oracle_scalar`, `oracle_call`, and `oracle_exec` requires a layered validation strategy:

- Use the existing PostgreSQL regression framework for baseline stability.
- Add explicit migration-equivalence tests comparing legacy and new behavior.
- Cover input/output equivalence, error equivalence, edge cases, data consistency, transaction boundaries, and concurrency.
- Treat security and resource cleanup as first-class test requirements.
- Integrate environment bootstrap, mock data preparation, privilege management, regression runs, and performance benchmarking into an automated pipeline.
- Treat the review findings as mandatory test cases until the underlying defects are resolved.

When these strategies are applied systematically, they provide strong confidence that migrated code preserves both functional behavior and operational safety compared to the original database-link approach.