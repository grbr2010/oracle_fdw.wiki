# Debugging and Testing

<cite>
**Referenced Files in This Document**   
- [README.oracle_fdw](file://README.oracle_fdw)
- [Makefile](file://Makefile)
- [oracle_fdw.h](file://oracle_fdw.h)
- [oracle_fdw.c](file://oracle_fdw.c)
- [oracle_utils.c](file://oracle_utils.c)
- [oracle_gis.c](file://oracle_gis.c)
- [sql/oracle_fdw.sql](file://sql/oracle_fdw.sql)
- [expected/oracle_fdw.out](file://expected/oracle_fdw.out)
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
This document explains how to debug and test the Oracle FDW extension during development. It focuses on:

- Debugging C code with PostgreSQL debug symbols, GDB integration, and extension logging.
- The regression test framework, including `sql/` input files and `expected/` expected output files.
- Debugging Oracle connectivity, OCI error handling, and transaction state issues.
- Performance profiling for query execution, connection management, and data conversion.
- Writing new regression tests, updating expected outputs, and validating changes across Oracle versions.
- Practical troubleshooting steps for connection failures, memory leaks, and incorrect type conversions.

The repository provides a forked version of `oracle_fdw` with additional remote query functions and fixes for security, transaction handling, and data conversion.

**Section sources**
- [README.oracle_fdw:1-120](file://README.oracle_fdw#L1-L120)

## Project Structure
The relevant parts for debugging and testing are:

| Area | Purpose |
|---|---|
| `oracle_fdw.c` | PostgreSQL-side foreign-data wrapper logic, SQL function bindings, planner/integration hooks, and PG-level diagnostics. |
| `oracle_utils.c` | Oracle Client Interface (OCI) calls, connection/session caching, statement lifecycle, transaction control, and data conversion helpers. |
| `oracle_gis.c` | PostGIS geometry/SDO_GEOMETRY conversion and related error reporting. |
| `oracle_fdw.h` | Shared structures for connections, statements, dynamic queries, columns, tables, and binding types. |
| `sql/` | Regression test inputs executed by the PostgreSQL regression harness. |
| `expected/` | Expected output snapshots matched against actual regression output. |
| `Makefile` | Build configuration, Oracle include/library discovery, shared library linking, and regression test registration. |
| `doc/usage-examples.md` | Usage examples that also document supported toolchain versions and example environments. |

```mermaid
graph TB
    A["PostgreSQL Server"] --> B["oracle_fdw.c<br/>FDW API, SQL functions, planner hooks"]
    B --> C["oracle_fdw.h<br/>Shared types and structures"]
    B --> D["oracle_utils.c<br/>OCI calls, sessions, transactions, conversion"]
    D --> E["Oracle Client / Oracle Database"]
    B --> F["oracle_gis.c<br/>PostGIS SDO_GEOMETRY conversion"]
    G["Regression Tests"] --> H["sql/*.sql<br/>Test inputs"]
    H --> I["expected/*.out<br/>Expected output"]
    J["Makefile"] --> K["Build oracle_fdw shared library"]
    J --> L["REGRESS test list"]
```

**Diagram sources**
- [oracle_fdw.c:1-120](file://oracle_fdw.c#L1-L120)
- [oracle_fdw.h:1-200](file://oracle_fdw.h#L1-L200)
- [oracle_utils.c:1-200](file://oracle_utils.c#L1-L200)
- [oracle_gis.c:1-200](file://oracle_gis.c#L1-L200)
- [Makefile:1-42](file://Makefile#L1-L42)

**Section sources**
- [Makefile:1-42](file://Makefile#L1-L42)
- [oracle_fdw.h:1-200](file://oracle_fdw.h#L1-L200)

## Core Components
For debugging and testing, the most important components are:

### Foreign Data Wrapper Entry Point and SQL Functions
`oracle_fdw.c` is the main PostgreSQL-facing module. It includes the PostgreSQL headers, FDW API, catalog access, optimizer integration, error reporting utilities, memory management, and the module magic declaration. It defines options and integrates with PostgreSQL’s planner and executor.

Key responsibilities for debugging:
- SQL function entry points such as `oracle_execute`, `oracle_query`, `oracle_scalar`, `oracle_call`, and `oracle_exec`.
- Option parsing and validation for server and table options.
- Error translation from OCI to PostgreSQL errors.
- Interaction with PostgreSQL’s transaction manager and explain infrastructure.

**Section sources**
- [oracle_fdw.c:1-200](file://oracle_fdw.c#L1-L200)
- [README.oracle_fdw:40-120](file://README.oracle_fdw#L40-L120)

### OCI Session and Transaction Management
`oracle_utils.c` contains the OCI layer. It manages:
- Environment, server, session, and statement handle caches.
- Connection lookup and creation through `oracleGetSession`.
- Isolation level mapping between PostgreSQL and OCI.
- Savepoints and transaction boundaries.
- Statement preparation, execution, fetching, and cleanup.
- LOB locators and large-object chunking.
- Centralized OCI error retrieval and formatting.

Debugging focus areas:
- Connection cache keys (`nls_lang`, timezone, connect string).
- Transaction nesting and `dml_in_transaction` tracking.
- OCI status codes and error messages.
- Memory allocation around bind buffers, result buffers, and LOB chunks.

**Section sources**
- [oracle_utils.c:1-200](file://oracle_utils.c#L1-L200)
- [oracle_utils.c:700-910](file://oracle_utils.c#L700-L910)
- [oracle_utils.c:1370-1450](file://oracle_utils.c#L1370-L1450)
- [oracle_utils.c:1600-1850](file://oracle_utils.c#L1600-L1850)
- [oracle_utils.c:2200-2450](file://oracle_utils.c#L2200-L2450)
- [oracle_utils.c:2900-3200](file://oracle_utils.c#L2900-L3200)
- [oracle_utils.c:4000-4120](file://oracle_utils.c#L4000-L4120)

### Shared Data Structures
`oracle_fdw.h` defines the shared internal structures used by both the PostgreSQL side and the OCI side. Important structures include:

| Structure | Purpose |
|---|---|
| `connEntry` | Per-user cached Oracle session with transaction state fields like `xact_level`, `readonly`, and `dml_in_transaction`. |
| `srvEntry` | Per-server cached entry holding connection strings, server handles, and per-server Oracle version information. |
| `envEntry` | Per-environment cache entry holding NLS settings, timezone, environment handle, and error handle. |
| `oracleSession` | Lightweight handle passed through FDW layers, referencing environment, server, connection, statement, prefetch counters, and fetched row state. |
| `dynState` | Execution state for dynamically prepared queries, including column metadata, prefetch buffers, indicators, lengths, and parameters. |
| `oraBlock` | Persistent buffers for anonymous PL/SQL blocks to keep indicator and length pointers alive across OCI calls. |
| `oraColumn` and `oraTable` | Oracle-to-PostgreSQL column and table descriptions, including type mappings and value buffers. |

These structures are central when inspecting connection state, transaction state, or data buffers under a debugger.

**Section sources**
- [oracle_fdw.h:1-200](file://oracle_fdw.h#L1-L200)

### Geometry Conversion and Error Reporting
`oracle_gis.c` implements conversion between PostGIS geometry and Oracle `SDO_GEOMETRY`. It uses an internal `checkerr` helper to convert OCI status into PostgreSQL errors and reports detailed messages for unsupported geometry shapes, coordinate collections, element info arrays, and buffer size mismatches.

Debugging focus:
- Geometry type enumeration and interpretation values.
- Ordinate and element-info collection traversal.
- Size checks and mismatch diagnostics.
- Error propagation using the same error-reporting pattern used elsewhere in the extension.

**Section sources**
- [oracle_gis.c:140-160](file://oracle_gis.c#L140-L160)
- [oracle_gis.c:410-530](file://oracle_gis.c#L410-L530)
- [oracle_gis.c:620-850](file://oracle_gis.c#L620-L850)
- [oracle_gis.c:1480-1505](file://oracle_gis.c#L1480-L1505)

## Architecture Overview
At runtime, a PostgreSQL query involving an Oracle foreign table follows this path:

```mermaid
sequenceDiagram
    participant PG as "PostgreSQL"
    participant FDW as "oracle_fdw.c"
    participant UTIL as "oracle_utils.c"
    participant OCI as "Oracle Client"
    participant DB as "Oracle Database"

    PG->>FDW: "Plan and execute foreign table query"
    FDW->>UTIL: "oracleGetSession(connectstring, isolation, user, password)"
    UTIL->>OCI: "Create or reuse environment/server/session handles"
    OCI-->>UTIL: "Connection established"
    FDW->>UTIL: "Prepare query / describe columns"
    UTIL->>OCI: "Parse, define select columns, prepare statement"
    OCI-->>UTIL: "Statement ready"
    FDW->>UTIL: "Fetch rows"
    UTIL->>OCI: "Execute and fetch with prefetch"
    OCI-->>UTIL: "Rows, lengths, indicators"
    UTIL-->>FDW: "Converted PostgreSQL values"
    FDW-->>PG: "Result rows"
```

**Diagram sources**
- [oracle_fdw.c:1-120](file://oracle_fdw.c#L1-L120)
- [oracle_utils.c:100-200](file://oracle_utils.c#L100-L200)
- [oracle_utils.c:1600-1850](file://oracle_utils.c#L1600-L1850)
- [oracle_utils.c:2200-2450](file://oracle_utils.c#L2200-L2450)

## Detailed Component Analysis

### Debugging C Code with PostgreSQL Debug Symbols and GDB
When developing `oracle_fdw`, you should build PostgreSQL and the extension with debug symbols so that GDB can show source lines, variable names, and stack traces.

Recommended workflow:
1. Build PostgreSQL with debug information.
2. Build `oracle_fdw` with debug information.
3. Start the PostgreSQL server in a way that lets GDB attach.
4. Run a failing query or regression test.
5. Attach GDB to the backend process handling the query.
6. Set breakpoints at key locations:
   - FDW planning and execution paths in `oracle_fdw.c`.
   - Session acquisition in `oracle_utils.c`.
   - Statement preparation and fetch loops.
   - Data conversion and geometry conversion paths.
7. Inspect shared structures from `oracle_fdw.h`:
   - `oracleSession` for statement and prefetch state.
   - `connEntry` for transaction state and connection identity.
   - `dynState` for dynamic query buffers and column metadata.
8. Use PostgreSQL logging to correlate C-level events with SQL-level behavior.

Because the extension uses standard PostgreSQL error and logging facilities, enabling appropriate log levels can help narrow down whether an issue occurs in planning, execution, OCI communication, or data conversion.

**Section sources**
- [oracle_fdw.c:1-120](file://oracle_fdw.c#L1-L120)
- [oracle_fdw.h:1-200](file://oracle_fdw.h#L1-L200)
- [oracle_utils.c:100-200](file://oracle_utils.c#L100-L200)

### Logging Mechanisms Within the Extension
The extension reports problems using PostgreSQL’s error-reporting macros and converts OCI status codes into PostgreSQL errors. The common pattern is:

- OCI calls return status codes.
- A helper retrieves the Oracle error message and code.
- The extension raises a PostgreSQL error with a descriptive message.

In `oracle_utils.c`, there is centralized OCI error retrieval. In `oracle_gis.c`, a similar helper converts OCI results into PostgreSQL errors. This design means that most OCI-related failures surface as PostgreSQL errors with context about the operation that failed.

Practical debugging steps:
- Enable PostgreSQL server log output at a level that captures warnings and errors.
- Reproduce the failure.
- Look for messages mentioning OCI, session, transaction, statement, fetch, or conversion.
- If needed, add temporary diagnostic logging around the relevant function call chain while keeping production-safe assumptions in mind.

**Section sources**
- [oracle_utils.c:4000-4120](file://oracle_utils.c#L4000-L4120)
- [oracle_gis.c:1480-1505](file://oracle_gis.c#L1480-L1505)

### Regression Test Framework
The regression tests use the PostgreSQL regression harness. The `Makefile` registers the test suite by listing test names in the `REGRESS` variable. Each test name corresponds to:

- An input file under `sql/`.
- An expected output file under `expected/`.

For example:

| Test Name | Input File | Expected Output |
|---|---|---|
| `oracle_fdw` | `sql/oracle_fdw.sql` | `expected/oracle_fdw.out` |
| `oracle_gis` | `sql/oracle_gis.sql` | `expected/oracle_gis.out` |
| `oracle_import` | `sql/oracle_import.sql` | `expected/oracle_import.out` |
| `oracle_join` | `sql/oracle_join.sql` | `expected/oracle_join.out` |

The primary test file `sql/oracle_fdw.sql` installs the extension, creates a foreign server, creates a user mapping, sets up Oracle objects, gathers statistics, inserts initial data, and then exercises many data types and query patterns. The expected output file records the exact output produced by these commands.

To run the regression tests:
1. Ensure PostgreSQL and Oracle client libraries are configured correctly.
2. Build the extension.
3. Invoke the PostgreSQL regression harness with the `oracle_fdw` test group.
4. Compare actual output with `expected/oracle_fdw.out`.
5. If behavior changes intentionally, update the expected output file.

**Section sources**
- [Makefile:1-42](file://Makefile#L1-L42)
- [sql/oracle_fdw.sql:1-200](file://sql/oracle_fdw.sql#L1-L200)
- [expected/oracle_fdw.out:1-200](file://expected/oracle_fdw.out#L1-L200)

### Interpreting Test Results
A successful test means the actual output matches the expected file exactly. Differences usually indicate:

- A change in error message wording.
- A change in column order or row ordering.
- A change in numeric formatting or timestamp representation.
- A difference caused by Oracle version-specific behavior.
- A bug introduced by recent changes.

When updating expected output:
1. Confirm that the new output is intentional.
2. Check whether the difference is due to Oracle version differences.
3. Update only the affected expected file.
4. Run the full regression suite to ensure no other tests regress.
5. Document the reason for the change if it affects users.

**Section sources**
- [expected/oracle_fdw.out:1-200](file://expected/oracle_fdw.out#L1-L200)

### Debugging Oracle Connectivity Issues
Common connectivity symptoms include:
- Failure to create a session.
- Authentication failures.
- Missing Oracle client libraries.
- Incorrect `dbserver`, `TWO_TASK`, `ORACLE_HOME`, or `ORACLE_SID`.
- NLS or timezone configuration problems.

How the code helps diagnose these issues:
- `oracleGetSession` accepts connect string, isolation level, user, password, NLS language, timezone, and other flags.
- It looks up or creates environment and server handles based on NLS and connection context.
- It maps PostgreSQL isolation levels to OCI isolation modes.
- It performs repeated OCI operations and reports errors through the centralized error helper.

Recommended debugging steps:
1. Verify that the PostgreSQL server process can find the Oracle client libraries.
2. Confirm that environment variables required by Oracle are set for the server process.
3. Test the Oracle connection outside PostgreSQL using the same credentials and connect string.
4. Check the foreign server options and user mapping options.
5. Use `oracle_diag` to inspect extension, PostgreSQL, and Oracle client versions and selected environment variables.
6. Inspect session acquisition and OCI error messages during the failure.

**Section sources**
- [oracle_utils.c:100-200](file://oracle_utils.c#L100-L200)
- [README.oracle_fdw:40-120](file://README.oracle_fdw#L40-L120)
- [doc/usage-examples.md:1-80](file://doc/usage-examples.md#L1-L80)

### Debugging OCI Error Handling
OCI errors are typically reported after calling OCI functions and checking their status. The extension retrieves the Oracle error message and code, then raises a PostgreSQL error with a meaningful message.

Key debugging observations:
- Many OCI calls pass the environment error handle.
- Status values include success, success with info, and error conditions.
- Geometry conversion has its own detailed error messages for unsupported types and malformed data.
- Errors may originate from connection setup, statement preparation, binding, execution, or fetching.

Useful debugging flow:

```mermaid
flowchart TD
    Start(["OCI Call"]) --> CheckStatus{"Status indicates success?"}
    CheckStatus -->|Yes| Continue["Continue processing"]
    CheckStatus -->|No| GetError["Retrieve Oracle error message and code"]
    GetError --> MapError["Map to PostgreSQL error"]
    MapError --> Report["Raise PostgreSQL error with context"]
    Report --> End(["Failure observed by caller"])
    Continue --> End
```

**Diagram sources**
- [oracle_utils.c:4000-4120](file://oracle_utils.c#L4000-L4120)
- [oracle_gis.c:1480-1505](file://oracle_gis.c#L1480-L1505)

**Section sources**
- [oracle_utils.c:4000-4120](file://oracle_utils.c#L4000-L4120)
- [oracle_gis.c:1480-1505](file://oracle_gis.c#L1480-L1505)

### Debugging Transaction State Problems
The extension tracks transaction state per connection. The connection structure stores:

- `xact_level`: transaction nesting depth.
- `readonly`: whether the current remote transaction is read-only.
- `dml_in_transaction`: whether data-modifying operations have occurred in the current remote transaction.

This matters because:
- Some Oracle operations implicitly commit.
- Remote DML must be coordinated with PostgreSQL transaction semantics.
- Savepoints and subtransactions require careful handling of OCI transaction boundaries.
- The fork includes fixes for transaction handling, as noted in the recent commits.

Typical debugging steps:
1. Identify whether the problem occurs during connection creation, savepoint creation, DML execution, or transaction end.
2. Inspect `connEntry` fields for unexpected nesting or dirty-state transitions.
3. Check whether implicit commits from DDL or remote procedures affect the expected transaction boundary.
4. Validate isolation level options and their mapping to OCI modes.

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> MainTransaction : "start main transaction"
    MainTransaction --> Subtransaction : "create subtransaction"
    Subtransaction --> MainTransaction : "commit subtransaction"
    MainTransaction --> ReadWrite : "execute DML"
    ReadWrite --> MainTransaction : "commit"
    MainTransaction --> ReadOnly : "read-only query"
    ReadOnly --> MainTransaction : "finish"
    MainTransaction --> Terminated : "error or rollback"
    Subtransaction --> Terminated : "error or rollback"
```

**Diagram sources**
- [oracle_fdw.h:1-200](file://oracle_fdw.h#L1-L200)
- [oracle_utils.c:700-910](file://oracle_utils.c#L700-L910)

**Section sources**
- [oracle_fdw.h:1-200](file://oracle_fdw.h#L1-L200)
- [oracle_utils.c:700-910](file://oracle_utils.c#L700-L910)

### Performance Profiling Methods
Performance bottlenecks in Oracle FDW can appear in three main areas:

1. **Query execution**
   - Remote statement preparation.
   - Column description and type mapping.
   - Row fetching and prefetch behavior.
   - Network round trips between PostgreSQL and Oracle.

2. **Connection management**
   - Reusing cached environments, servers, and sessions.
   - Creating new connections when environment or connection parameters change.
   - Managing statement handles and LOB locators.

3. **Data conversion**
   - Converting Oracle types to PostgreSQL types.
   - Handling LOBs and large result sets.
   - Converting geometry data through `oracle_gis.c`.

Profiling guidance:
- Use PostgreSQL performance monitoring tools such as `pg_stat_statements` to identify expensive queries involving Oracle foreign tables.
- Use system profilers to collect CPU profiles for the PostgreSQL backend process running the query.
- Add timing logs around session acquisition, statement preparation, fetch loops, and conversion routines.
- Reduce `prefetch` or adjust LOB prefetch settings if memory usage or network overhead is excessive.
- Compare behavior across Oracle versions; some performance characteristics depend on Oracle client and server versions.

**Section sources**
- [oracle_fdw.h:1-200](file://oracle_fdw.h#L1-L200)
- [oracle_utils.c:1-200](file://oracle_utils.c#L1-L200)
- [oracle_gis.c:1-200](file://oracle_gis.c#L1-L200)

### Writing New Regression Tests
To add a new regression test:

1. Create a new SQL file under `sql/`.
2. Include setup commands such as creating or dropping remote objects safely.
3. Exercise the feature being tested, including normal cases and error cases.
4. Add the test name to the `REGRESS` list in `Makefile`.
5. Run the regression harness to generate the actual output.
6. Compare the generated output with the intended behavior.
7. Copy or update the corresponding expected output file under `expected/`.
8. Verify that all existing tests still pass.

Existing test patterns to follow:
- `sql/oracle_fdw.sql` demonstrates setting up foreign servers, user mappings, remote tables, and exercising many Oracle types.
- `doc/usage-examples.md` documents example workflows for `oracle_execute`, `oracle_query`, `oracle_scalar`, `oracle_call`, and `oracle_exec`.

**Section sources**
- [Makefile:1-42](file://Makefile#L1-L42)
- [sql/oracle_fdw.sql:1-200](file://sql/oracle_fdw.sql#L1-L200)
- [doc/usage-examples.md:1-200](file://doc/usage-examples.md#L1-L200)

### Updating Expected Outputs
Update expected outputs when:
- The feature behavior changes intentionally.
- Error message wording changes.
- Query result format changes.
- Oracle version-specific output differs.

Before updating:
- Confirm the change is correct and documented.
- Check whether the difference is acceptable across Oracle versions.
- Run the complete regression suite after updating.
- Avoid updating expected output just to hide bugs.

**Section sources**
- [expected/oracle_fdw.out:1-200](file://expected/oracle_fdw.out#L1-L200)

### Validating Changes Across Different Oracle Versions
The documentation notes support for multiple Oracle versions and toolchains, including Oracle Database 21c Express Edition, Oracle Instant Client 19.30, and Oracle AI Database 23.26 Free with Instant Client 23.26. When validating changes:

1. Test against the minimum supported Oracle version.
2. Test against newer Oracle versions where possible.
3. Pay attention to error message differences and type behavior differences.
4. Keep expected output files separate when version-specific differences matter.
5. Document any version-dependent behavior in comments or release notes.

**Section sources**
- [doc/usage-examples.md:1-30](file://doc/usage-examples.md#L1-L30)

## Dependency Analysis
The extension has clear separation between PostgreSQL-facing logic, OCI-facing logic, and shared types.

```mermaid
graph LR
    PGAPI["PostgreSQL API"] --> FDW["oracle_fdw.c"]
    FDW --> HDR["oracle_fdw.h"]
    FDW --> UTIL["oracle_utils.c"]
    FDW --> GIS["oracle_gis.c"]
    UTIL --> OCI["Oracle Client Interface"]
    GIS --> OCI
```

**Diagram sources**
- [oracle_fdw.c:1-120](file://oracle_fdw.c#L1-L120)
- [oracle_fdw.h:1-200](file://oracle_fdw.h#L1-L200)
- [oracle_utils.c:1-200](file://oracle_utils.c#L1-L200)
- [oracle_gis.c:1-200](file://oracle_gis.c#L1-L200)

Coupling and cohesion observations:
- `oracle_fdw.c` depends on PostgreSQL internals and orchestrates FDW operations.
- `oracle_utils.c` encapsulates OCI dependencies, making it easier to debug connection and transaction state without mixing PG planner logic.
- `oracle_gis.c` is specialized for geometry conversion and is decoupled from general FDW execution.
- `oracle_fdw.h` provides shared definitions that reduce duplication and keep data layout consistent across modules.

Potential circular dependency risk:
- Headers are split so that PostgreSQL and Oracle headers do not need to be included together in one translation unit.
- The shared header avoids direct OCI inclusion in the main FDW file.

**Section sources**
- [oracle_fdw.c:1-120](file://oracle_fdw.c#L1-L120)
- [oracle_fdw.h:1-200](file://oracle_fdw.h#L1-L200)
- [oracle_utils.c:1-200](file://oracle_utils.c#L1-L200)
- [oracle_gis.c:1-200](file://oracle_gis.c#L1-L200)

## Performance Considerations
General recommendations for performance-oriented debugging:

- Prefer pushdown-friendly predicates and column lists where possible.
- Avoid fetching unnecessarily large LOBs unless required.
- Tune prefetch settings based on workload characteristics.
- Monitor Oracle client and server versions, as behavior can vary.
- Profile backend processes rather than relying only on SQL-level statistics when diagnosing C-layer bottlenecks.
- Use regression tests to detect performance regressions through measurable changes in query plans, result sizes, or error patterns.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide

### Connection Failures
Symptoms:
- Cannot create a foreign server or user mapping.
- Queries fail immediately with connection or authentication errors.
- `oracle_diag` shows missing or incorrect environment variables.

Checks:
- Verify Oracle client libraries are available to the PostgreSQL server.
- Confirm `dbserver`, `user`, and `password` options.
- Confirm `TWO_TASK`, `ORACLE_HOME`, and `ORACLE_SID` if required.
- Test the Oracle connection directly.
- Review session acquisition and OCI error messages.

**Section sources**
- [oracle_utils.c:100-200](file://oracle_utils.c#L100-L200)
- [README.oracle_fdw:40-120](file://README.oracle_fdw#L40-L120)
- [doc/usage-examples.md:1-80](file://doc/usage-examples.md#L1-L80)

### Memory Leaks
Symptoms:
- Increasing memory usage over time.
- Long-running sessions retain OCI handles or LOB locators.
- Unexpected growth in statement or connection caches.

Checks:
- Inspect statement handle registration and cleanup.
- Inspect LOB locator registration and cleanup.
- Review connection teardown and environment removal.
- Use memory profiling tools attached to the PostgreSQL backend.
- Add targeted diagnostic logs around allocation and deallocation paths.

Relevant implementation areas:
- Statement and LOB handle entries.
- Connection and environment caches.
- Dynamic query buffers and prefetch storage.

**Section sources**
- [oracle_utils.c:1-200](file://oracle_utils.c#L1-L200)
- [oracle_fdw.h:1-200](file://oracle_fdw.h#L1-L200)

### Incorrect Type Conversions
Symptoms:
- Wrong numeric precision or scale.
- Date/timezone mismatches.
- Binary or LOB data truncated.
- Geometry data rejected or corrupted.

Checks:
- Inspect Oracle type mapping and PostgreSQL target type.
- Check indicator and length handling for NULL and variable-length values.
- For geometry, validate geometry type, element info, and ordinate collections.
- Compare actual output with expected output in regression tests.

Relevant implementation areas:
- Column and table descriptions.
- Dynamic query buffers.
- Geometry conversion error paths.

**Section sources**
- [oracle_fdw.h:1-200](file://oracle_fdw.h#L1-L200)
- [oracle_gis.c:410-850](file://oracle_gis.c#L410-L850)

### Transaction State Problems
Symptoms:
- Unexpected commits or rollbacks.
- Remote DML conflicting with PostgreSQL transaction expectations.
- Savepoint errors or inconsistent transaction state.

Checks:
- Inspect `xact_level`, `readonly`, and `dml_in_transaction`.
- Review savepoint and transaction end paths.
- Check whether remote DDL or procedures cause implicit commits.
- Validate isolation level mapping.

**Section sources**
- [oracle_fdw.h:1-200](file://oracle_fdw.h#L1-L200)
- [oracle_utils.c:700-910](file://oracle_utils.c#L700-L910)

## Conclusion
Effective debugging and testing of Oracle FDW requires understanding three layers:

1. PostgreSQL-side FDW logic in `oracle_fdw.c`.
2. Oracle Client Interface logic in `oracle_utils.c`.
3. Shared data structures in `oracle_fdw.h`, with specialized conversion logic in `oracle_gis.c`.

Use debug symbols and GDB to inspect connection, statement, transaction, and buffer state. Use PostgreSQL logging to correlate SQL-level failures with C-level diagnostics. Use the regression test framework to validate correctness across scenarios and Oracle versions. Focus troubleshooting on connection setup, OCI error handling, transaction state, and data conversion paths.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Common Files and Their Debugging Role
| File | Primary Debugging Role |
|---|---|
| `oracle_fdw.c` | FDW entry points, SQL functions, planner integration, PG-level diagnostics. |
| `oracle_utils.c` | OCI calls, session caching, transaction control, data conversion helpers. |
| `oracle_gis.c` | Geometry conversion and detailed OCI error reporting. |
| `oracle_fdw.h` | Shared structures for sessions, statements, dynamic queries, and column/table metadata. |
| `sql/oracle_fdw.sql` | Main regression test input covering extension setup and type coverage. |
| `expected/oracle_fdw.out` | Expected output snapshot for the main regression test. |
| `Makefile` | Build configuration and regression test registration. |
| `doc/usage-examples.md` | Toolchain and Oracle version context plus usage examples. |

**Section sources**
- [oracle_fdw.c:1-200](file://oracle_fdw.c#L1-L200)
- [oracle_utils.c:1-200](file://oracle_utils.c#L1-L200)
- [oracle_gis.c:1-200](file://oracle_gis.c#L1-L200)
- [oracle_fdw.h:1-200](file://oracle_fdw.h#L1-L200)
- [sql/oracle_fdw.sql:1-200](file://sql/oracle_fdw.sql#L1-L200)
- [expected/oracle_fdw.out:1-200](file://expected/oracle_fdw.out#L1-L200)
- [Makefile:1-42](file://Makefile#L1-L42)
- [doc/usage-examples.md:1-80](file://doc/usage-examples.md#L1-L80)