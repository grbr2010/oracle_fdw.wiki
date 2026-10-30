# FDW Architecture and Callback Interfaces

<cite>
**Referenced Files in This Document**
- [oracle_fdw.c](file://oracle_fdw.c)
- [oracle_fdw.h](file://oracle_fdw.h)
- [Makefile](file://Makefile)
- [oracle_fdw.control](file://oracle_fdw.control)
- [README.oracle_fdw](file://README.oracle_fdw)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Project Structure](#project-structure)
3. [Extension Initialization and Registration](#extension-initialization-and-registration)
4. [FDW Callback Interface Overview](#fdw-callback-interface-overview)
5. [Planning Phase: Size, Paths, and Plans](#planning-phase-size-paths-and-plans)
6. [Execution Phase: Scan Lifecycle](#execution-phase-scan-lifecycle)
7. [Query Deparsing and Pushdown Logic](#query-deparsing-and-pushdown-logic)
8. [Data Model and State Structures](#data-model-and-state-structures)
9. [Modify Operations](#modify-operations)
10. [Diagnostics, Analysis, and Schema Import](#diagnostics-analysis-and-schema-import)
11. [Architecture Diagrams](#architecture-diagrams)
12. [Performance Considerations](#performance-considerations)
13. [Troubleshooting Guide](#troubleshooting-guide)
14. [Conclusion](#conclusion)

## Introduction
This document explains the Foreign Data Wrapper architecture implemented by `oracle_fdw`. It focuses on how the extension integrates with PostgreSQL’s query planner and executor through the FDW callback interface, how remote Oracle queries are generated and executed, and how data flows from SQL statements through FDW callbacks to Oracle OCI calls.

`oracle_fdw` is a PostgreSQL extension that exposes Oracle tables as foreign tables. During planning, it classifies WHERE conditions into those that can be pushed down to Oracle and those that must remain local. During execution, it prepares and executes an Oracle statement, fetches rows through OCI, converts them into PostgreSQL tuples, and returns them to the executor.

The fork described in the project README adds functions for direct Oracle queries and PL/SQL invocation, but this document concentrates on the FDW layer: handler registration, validator logic, planning callbacks, execution callbacks, and the connection/query lifecycle.

**Section sources**
- [README.oracle_fdw:1-40](file://README.oracle_fdw#L1-L40)

## Project Structure
At build time, `oracle_fdw` compiles three C objects:
- `oracle_fdw.o`: FDW logic, planner callbacks, executor callbacks, deparse helpers, modify operations, diagnostics, and schema import.
- `oracle_utils.o`: Shared utilities between FDW and GIS components.
- `oracle_gis.c`: PostGIS geometry support.

The module is registered under the control file and linked against the Oracle client library.

```mermaid
graph TB
    PG["PostgreSQL Server"]
    MOD["Shared Library<br/>oracle_fdw.so"]
    OCI["Oracle Client Library<br/>OCI"]
    ORA["Oracle Database"]

    PG --> MOD
    MOD --> OCI
    OCI --> ORA
```

**Diagram sources**
- [Makefile:1-42](file://Makefile#L1-L42)

Key repository artifacts:
- `oracle_fdw.c`: Main FDW implementation.
- `oracle_fdw.h`: Shared type definitions for Oracle sessions, table/column metadata, bind buffers, and dynamic query state.
- `oracle_fdw.control`: Extension metadata including default version and module path.
- `Makefile`: Build rules, object files, Oracle include/library paths, and shared library name.
- `README.oracle_fdw`: User-facing documentation, including handler and validator functions exposed by the extension.

**Section sources**
- [Makefile:1-42](file://Makefile#L1-L42)
- [oracle_fdw.control:1-4](file://oracle_fdw.control#L1-L4)
- [oracle_fdw.h:1-120](file://oracle_fdw.h#L1-L120)
- [README.oracle_fdw:60-100](file://README.oracle_fdw#L60-L100)

## Extension Initialization and Registration
### Module Magic and Entry Point
The extension registers itself using PostgreSQL’s module mechanism. On supported versions, it uses `PG_MODULE_MAGIC_EXT`; otherwise, it falls back to `PG_MODULE_MAGIC`. The load-time initializer `_PG_init` performs compatibility checks and registers a process-exit hook.

### Handler Function
The function `oracle_fdw_handler` allocates and fills a `FdwRoutine` structure. It assigns pointers to all implemented FDW callbacks. Unimplemented optional callbacks remain unset, allowing PostgreSQL to use its default behavior or reject unsupported operations.

### Validator Function
The function `oracle_fdw_validator` validates options attached to the foreign data wrapper, server, user mapping, and foreign table. It iterates over provided options, checks allowed contexts, and raises errors for unknown or invalid values.

```mermaid
flowchart TD
    Start(["Extension Load"]) --> Init["_PG_init"]
    Init --> CheckVersion["Check PostgreSQL version"]
    CheckVersion -->|Unsupported| Error["Raise error"]
    CheckVersion --> RegisterExit["Register process exit hook"]
    RegisterExit --> End(["Initialization Complete"])
```

**Diagram sources**
- [oracle_fdw.c:1365-1385](file://oracle_fdw.c#L1365-L1385)

**Section sources**
- [oracle_fdw.c:314-370](file://oracle_fdw.c#L314-L370)
- [oracle_fdw.c:448-520](file://oracle_fdw.c#L448-L520)
- [oracle_fdw.c:493-520](file://oracle_fdw.c#L493-L520)
- [oracle_fdw.c:1365-1385](file://oracle_fdw.c#L1365-L1385)

## FDW Callback Interface Overview
The FDW layer implements the following core interfaces:

| Callback | Purpose | Implementation Notes |
|---|---|---|
| `GetForeignRelSize` | Estimate tuple count, width, and cost; prepare FDW state | Connects remotely, obtains table metadata, classifies conditions, estimates selectivity |
| `GetForeignPaths` | Add candidate paths | Adds a single foreign scan path using stored costs |
| `GetForeignPlan` | Create `ForeignScan` plan node | Serializes FDW state, builds remote query, marks used columns |
| `BeginForeignScan` | Initialize execution state | Deserializes plan data, establishes Oracle session, prepares statement |
| `IterateForeignScan` | Fetch next row | Executes statement lazily, fetches rows, converts to PostgreSQL tuples |
| `EndForeignScan` | Clean up | Closes Oracle statement and frees session |
| `ReScanForeignScan` | Restart scan | Closes statement and resets counters |
| `ExplainForeignScan` | Explain output | Shows generated Oracle query and optionally EXPLAIN PLAN |
| `AnalyzeForeignTable` | Sample analysis | Returns sample acquisition function and fake page count |
| `AddForeignUpdateTargets` | Add resjunk columns for updates/deletes | Marks primary key columns defined with the `key` option |
| `PlanForeignModify` | Plan DML | Generates DML statements for insert/update/delete |
| `ExecForeignInsert` / `ExecForeignUpdate` / `ExecForeignDelete` | Execute DML | Prepares and executes parameterized Oracle statements |
| `IsForeignRelUpdatable` | Report updatable commands | Honors the `readonly` option |
| `ImportForeignSchema` | Generate foreign table definitions | Queries Oracle metadata and emits CREATE FOREIGN TABLE statements |

**Section sources**
- [oracle_fdw.c:332-370](file://oracle_fdw.c#L332-L370)
- [oracle_fdw.c:448-480](file://oracle_fdw.c#L448-L480)

## Planning Phase: Size, Paths, and Plans
### GetForeignRelSize
`oracleGetForeignRelSize` is the first FDW callback invoked during base-relation planning. Its responsibilities include:

1. Determining the effective user for permission checks.
2. Obtaining FDW state through `getFdwState`, which connects to Oracle and retrieves the remote table description.
3. Recording the PostgreSQL relation ID on each column so joins across multiple Oracle tables can track column ownership.
4. Deparsing WHERE conditions and separating them into:
   - Remote conditions, pushed to Oracle.
   - Local conditions, evaluated by PostgreSQL.
5. Attempting to push ORDER BY pathkeys to Oracle via `pushdownOrderBy`.
6. Estimating row counts using PostgreSQL statistics when available.
7. Assigning startup and total costs.
8. Storing the FDW state in `baserel->fdw_private`.

### GetForeignPaths
`oracleGetForeignPaths` creates exactly one foreign scan path. It uses the row estimate, startup cost, total cost, usable pathkeys, lateral relation information, and platform-specific fields added by version guards.

### GetForeignJoinPaths
When join pushdown is enabled, `oracleGetForeignJoinPaths` considers two-way SELECT joins. It rejects UPDATE/DELETE, FOR UPDATE scans, non-simple relations, and already-considered joins. It estimates result rows based on outer and inner relation statistics and adds a foreign join path.

### GetForeignPlan
`oracleGetForeignPlan` constructs the final `ForeignScan` plan node. For base relations:
- It determines whether primary key columns are needed.
- It detects `FOR UPDATE` or `FOR KEY SHARE` locking requirements.
- It checks for AFTER triggers and marks all columns used when present.
- It generates the remote query through `createQuery`.
- It validates selected column types against Oracle types.
- It serializes plan data into `fdw_private`.

For join relations (when supported):
- It builds the target list to deparse.
- It removes local conditions from the outer plan to avoid double evaluation.
- It constructs a synthetic `oraTable` representing the join result.

```mermaid
sequenceDiagram
    participant Planner as "PostgreSQL Planner"
    participant FDW as "oracle_fdw"
    participant Oracle as "Oracle Server"

    Planner->>FDW: "GetForeignRelSize"
    FDW->>Oracle: "Describe table and classify conditions"
    FDW-->>Planner: "Estimates and fdw_private"

    Planner->>FDW: "GetForeignPaths"
    FDW-->>Planner: "ForeignPath"

    Planner->>FDW: "GetForeignPlan"
    FDW->>FDW: "Deparse remote query"
    FDW-->>Planner: "ForeignScan plan"
```

**Diagram sources**
- [oracle_fdw.c:1396-1488](file://oracle_fdw.c#L1396-L1488)
- [oracle_fdw.c:1490-1643](file://oracle_fdw.c#L1490-L1643)
- [oracle_fdw.c:1645-1795](file://oracle_fdw.c#L1645-L1795)

**Section sources**
- [oracle_fdw.c:1396-1488](file://oracle_fdw.c#L1396-L1488)
- [oracle_fdw.c:1490-1643](file://oracle_fdw.c#L1490-L1643)
- [oracle_fdw.c:1645-1795](file://oracle_fdw.c#L1645-L1795)

## Execution Phase: Scan Lifecycle
### BeginForeignScan
`oracleBeginForeignScan` deserializes plan data, resolves the Oracle session, and prepares the statement. It handles read-only transaction mode and passes the current transaction nesting level to maintain correct Oracle transaction state.

### IterateForeignScan
`oracleIterateForeignScan` is called repeatedly by the executor:
- On the first call, if no Oracle statement is open, it binds parameters, prepares the query, and executes it.
- Subsequent calls fetch the next row through `oracleFetchNext`.
- Each fetched row is converted into a PostgreSQL virtual tuple.
- When no more rows exist, the Oracle statement is closed.

### EndForeignScan
`oracleEndForeignScan` closes the active Oracle statement and releases the session pointer.

### ReScanForeignScan
`oracleReScanForeignScan` closes any open statement and resets the row counter, allowing the next iteration cycle to restart the scan.

```mermaid
flowchart TD
    Begin["BeginForeignScan"] --> Deserialize["Deserialize plan data"]
    Deserialize --> Prepare["Prepare Oracle statement"]
    Prepare --> Iterate["IterateForeignScan"]
    Iterate --> FirstCall{"First call?"}
    FirstCall -->|Yes| BindParams["Bind parameters"]
    BindParams --> Execute["Execute query"]
    FirstCall -->|No| Fetch["Fetch next row"]
    Execute --> Fetch
    Fetch --> HasRow{"Row available?"}
    HasRow -->|Yes| Convert["Convert to PostgreSQL tuple"]
    Convert --> ReturnSlot["Return slot"]
    HasRow -->|No| CloseStmt["Close statement"]
    CloseStmt --> ReturnNull["Return empty slot"]
    ReturnSlot --> Iterate
    ReturnNull --> End["EndForeignScan"]
```

**Diagram sources**
- [oracle_fdw.c:1856-1955](file://oracle_fdw.c#L1856-L1955)
- [oracle_fdw.c:1958-2016](file://oracle_fdw.c#L1958-L2016)
- [oracle_fdw.c:2018-2050](file://oracle_fdw.c#L2018-L2050)

**Section sources**
- [oracle_fdw.c:1856-1955](file://oracle_fdw.c#L1856-L1955)
- [oracle_fdw.c:1958-2016](file://oracle_fdw.c#L1958-L2016)
- [oracle_fdw.c:2018-2050](file://oracle_fdw.c#L2018-L2050)

## Query Deparsing and Pushdown Logic
### Condition Classification
During planning, `deparseWhereConditions` separates expressions into remote and local clauses. Only expressions that can be safely translated to Oracle are included in the remote WHERE clause. Unsupported expressions remain in PostgreSQL’s restriction list.

### Column Selection
`createQuery` builds the SELECT list dynamically:
- It inspects the target list and WHERE conditions to mark used columns.
- It avoids unnecessary column transfer by selecting only required columns.
- It applies special handling for Oracle types such as XML, timestamp with local time zone, and NCLOB.

### FROM Clause Generation
The FROM expression is generated through `deparseFromExprForRel`, which supports base relations and join relations. For joins, the helper reconstructs a join-friendly table representation.

### ORDER BY Pushdown
`pushdownOrderBy` evaluates whether ORDER BY pathkeys can be pushed to Oracle. If successful, `createQuery` appends the ORDER BY clause.

### Parameter Handling
Parameters are bound lazily at execution time. Unused parameters are removed before hashing the query string, which helps Oracle reuse prepared statements and improves EXPLAIN integration.

```mermaid
flowchart TD
    Start["Deparse Query"] --> InspectTarget["Inspect target list"]
    InspectTarget --> MarkUsed["Mark used columns"]
    MarkUsed --> SelectList["Build SELECT list"]
    SelectList --> FromClause["Generate FROM clause"]
    FromClause --> WhereClause{"Remote WHERE exists?"}
    WhereClause -->|Yes| AppendWhere["Append WHERE"]
    WhereClause -->|No| OrderByCheck["Check ORDER BY pushdown"]
    AppendWhere --> OrderByCheck
    OrderByCheck --> OrderExists{"Pushable ORDER BY?"}
    OrderExists -->|Yes| AppendOrder["Append ORDER BY"]
    OrderExists -->|No| ForUpdateCheck{"Modification scan?"}
    AppendOrder --> ForUpdateCheck
    ForUpdateCheck --> ForUpdate{"FOR UPDATE needed?"}
    ForUpdate -->|Yes| AppendForUpdate["Append FOR UPDATE"]
    ForUpdate -->|No| HashQuery["Hash query and add comment"]
    AppendForUpdate --> HashQuery
    HashQuery --> End["Return remote query"]
```

**Diagram sources**
- [oracle_fdw.c:3540-3680](file://oracle_fdw.c#L3540-L3680)

**Section sources**
- [oracle_fdw.c:3540-3680](file://oracle_fdw.c#L3540-L3680)

## Data Model and State Structures
### Oracle Session and Connection State
The header defines structures for environment, server, connection, and session entries. These allow multiplexing Oracle sessions over server connections while tracking transaction state, read-only mode, and DML activity.

### Dynamic Query State
`dynState` holds buffers for dynamic query execution, including column names, Oracle types, null indicators, lengths, prefetch buffers, and bind parameters.

### Table and Column Metadata
`oraColumn` stores Oracle and PostgreSQL column attributes, including data type mappings, scale, usage flags, primary-key flags, and conversion buffers. `oraTable` represents a remote Oracle table with its columns.

### Transaction and Binding Helpers
The codebase includes structures and helpers for anonymous PL/SQL blocks, bind types, and parameter descriptions. These support both FDW scans and the fork’s additional Oracle query/PL/SQL functions.

```mermaid
classDiagram
    class oracleSession {
        +envEntry envp
        +srvEntry srvp
        +connEntry connp
        +stmthp
        +have_nchar
        +server_version[5]
        +last_batch
        +fetched_rows
        +current_row
    }

    class dynState {
        +ncols
        +ndef
        +prefetch
        +colname
        +coltype
        +ind
        +len
        +buf
        +buf_size
        +param_ind
    }

    class oraColumn {
        +name
        +oratype
        +scale
        +pgname
        +pgattnum
        +pgtype
        +pgtypmod
        +used
        +strip_zeros
        +pkey
        +val
        +val_size
        +val_len
        +val_len4
        +val_null
        +varno
    }

    class oraTable {
        +name
        +pgname
        +ncols
        +npgcols
        +cols
    }

    oracleSession --> dynState : "uses for dynamic queries"
    oraTable --> oraColumn : "contains"
```

**Diagram sources**
- [oracle_fdw.h:12-120](file://oracle_fdw.h#L12-L120)

**Section sources**
- [oracle_fdw.h:12-120](file://oracle_fdw.h#L12-L120)

## Modify Operations
### Updatability
`oracleIsForeignRelUpdatable` returns zero when the foreign table has the `readonly` option set. Otherwise, it reports support for update, insert, and delete.

### Update Targets
`oracleAddForeignUpdateTargets` adds primary key columns as resjunk entries when the `key` option is enabled. This enables Oracle-side row identification for UPDATE and DELETE.

### DML Execution
Modify operations share common patterns:
- Resolve FDW state.
- Build the appropriate SQL statement.
- Prepare the statement.
- Bind parameters from PostgreSQL tuples.
- Execute the statement.
- Close the statement after completion.

```mermaid
sequenceDiagram
    participant Executor as "PostgreSQL Executor"
    participant FDW as "oracle_fdw Modify Path"
    participant Oracle as "Oracle Server"

    Executor->>FDW: "ExecForeignInsert/Update/Delete"
    FDW->>FDW: "Build DML query"
    FDW->>Oracle: "Prepare statement"
    FDW->>Oracle: "Bind parameters"
    FDW->>Oracle: "Execute statement"
    Oracle-->>FDW: "Row count/status"
    FDW-->>Executor: "Tuple status"
```

**Diagram sources**
- [oracle_fdw.c:2052-2140](file://oracle_fdw.c#L2052-L2140)
- [oracle_fdw.c:2440-2470](file://oracle_fdw.c#L2440-L2470)
- [oracle_fdw.c:2620-2660](file://oracle_fdw.c#L2620-L2660)
- [oracle_fdw.c:2720-2790](file://oracle_fdw.c#L2720-L2790)

**Section sources**
- [oracle_fdw.c:2052-2140](file://oracle_fdw.c#L2052-L2140)
- [oracle_fdw.c:2440-2470](file://oracle_fdw.c#L2440-L2470)
- [oracle_fdw.c:2620-2660](file://oracle_fdw.c#L2620-L2660)
- [oracle_fdw.c:2720-2790](file://oracle_fdw.c#L2720-L2790)

## Diagnostics, Analysis, and Schema Import
### AnalyzeForeignTable
`oracleAnalyzeForeignTable` supplies a sample acquisition function and marks the foreign table as analyzed by returning a positive page count. This allows the planner to treat the table as having statistics.

### ExplainForeignScan
`oracleExplainForeignScan` prints the generated Oracle query. In verbose mode, it also requests the Oracle EXPLAIN PLAN and appends each line to the explain output.

### ImportForeignSchema
`oracleImportForeignSchema` connects to Oracle, reads metadata, validates import options, and returns a list of CREATE FOREIGN TABLE statements. It supports case folding, collation selection, readonly mode, DBLINK usage, MAX_LONG limits, sampling percentages, prefetch settings, LOB prefetch, timezone configuration, and skipping tables, views, or materialized views.

**Section sources**
- [oracle_fdw.c:1816-1870](file://oracle_fdw.c#L1816-L1870)
- [oracle_fdw.c:2862-3050](file://oracle_fdw.c#L2862-L3050)

## Architecture Diagrams
### High-Level System Architecture
```mermaid
graph TB
    subgraph "PostgreSQL"
        QP["Query Planner"]
        QE["Query Executor"]
        FDW_LAYER["oracle_fdw FDW Layer"]
    end

    subgraph "Oracle Integration"
        OCI_LAYER["Oracle Client API"]
        ORACLE_DB["Oracle Database"]
    end

    QP --> FDW_LAYER
    QE --> FDW_LAYER
    FDW_LAYER --> OCI_LAYER
    OCI_LAYER --> ORACLE_DB
```

**Diagram sources**
- [oracle_fdw.c:314-520](file://oracle_fdw.c#L314-L520)
- [oracle_fdw.c:1396-1795](file://oracle_fdw.c#L1396-L1795)
- [oracle_fdw.c:1856-2050](file://oracle_fdw.c#L1856-L2050)

### FDW Callback Chain for a Simple SELECT
```mermaid
sequenceDiagram
    participant Client as "Client"
    participant Planner as "Planner"
    participant Executor as "Executor"
    participant FDW as "oracle_fdw"
    participant Oracle as "Oracle"

    Client->>Planner: "SELECT ..."
    Planner->>FDW: "GetForeignRelSize"
    FDW->>Oracle: "Describe table"
    FDW-->>Planner: "Estimates"
    Planner->>FDW: "GetForeignPaths"
    FDW-->>Planner: "ForeignPath"
    Planner->>FDW: "GetForeignPlan"
    FDW-->>Planner: "ForeignScan"
    Planner->>Executor: "Plan"
    Executor->>FDW: "BeginForeignScan"
    FDW->>Oracle: "Prepare statement"
    loop "IterateForeignScan"
        Executor->>FDW: "IterateForeignScan"
        FDW->>Oracle: "Fetch row"
        Oracle-->>FDW: "Row data"
        FDW-->>Executor: "PostgreSQL tuple"
    end
    Executor->>FDW: "EndForeignScan"
    FDW->>Oracle: "Close statement"
```

**Diagram sources**
- [oracle_fdw.c:1396-1795](file://oracle_fdw.c#L1396-L1795)
- [oracle_fdw.c:1856-2050](file://oracle_fdw.c#L1856-L2050)

## Performance Considerations
### Query Planning
- Row estimates rely on PostgreSQL statistics when available. If statistics are missing, the planner uses conservative defaults.
- Startup cost is intentionally high to discourage unnecessary re-planning or aggressive local processing.
- Total cost is estimated linearly with returned rows, reflecting network and conversion overhead.

### Query Execution
- Lazy preparation: the Oracle statement is prepared only on the first `IterateForeignScan` call.
- Prefetching: configurable prefetch reduces round trips by fetching multiple rows per OCI call.
- Geometry optimization: when geometry columns are involved, array prefetching is disabled because geometry handling requires special care.
- Column minimization: only used columns are selected, reducing network and conversion work.
- Parameter cleanup: unused parameters are removed from the query hash, improving Oracle library cache reuse.

### Transaction and Connection Management
- Read-only transaction mode can be enforced through PostgreSQL configuration.
- Connection state tracks transaction nesting level, read-only status, and DML activity.
- Statements are closed at scan end or restart to avoid resource leaks.

**Section sources**
- [oracle_fdw.c:1396-1488](file://oracle_fdw.c#L1396-L1488)
- [oracle_fdw.c:1958-2016](file://oracle_fdw.c#L1958-L2016)
- [oracle_fdw.c:3290-3680](file://oracle_fdw.c#L3290-L3680)
- [oracle_fdw.h:12-120](file://oracle_fdw.h#L12-L120)

## Troubleshooting Guide
### Common Issues
- **Unsupported PostgreSQL minor version**: The initializer rejects known incompatible PostgreSQL minor releases and suggests upgrading.
- **Missing required options**: Validators and state construction raise errors when required options such as the remote table name are absent.
- **Type mismatches**: Selected columns are validated against Oracle types during plan construction.
- **Geometry columns**: Prefetching is disabled automatically when geometry types are detected.
- **Read-only restrictions**: If the foreign table is marked readonly, modification callbacks report no updatable commands.

### Diagnostic Tools
- Use `EXPLAIN` with `VERBOSE` to see the generated Oracle query and the Oracle EXPLAIN PLAN.
- Use diagnostic functions documented in the README to inspect wrapper versions, server versions, and environment variables.
- Enable DEBUG logging to trace planning, execution, and Oracle interaction details.

**Section sources**
- [oracle_fdw.c:1365-1385](file://oracle_fdw.c#L1365-L1385)
- [oracle_fdw.c:493-520](file://oracle_fdw.c#L493-L520)
- [oracle_fdw.c:1826-1870](file://oracle_fdw.c#L1826-L1870)
- [README.oracle_fdw:60-120](file://README.oracle_fdw#L60-L120)

## Conclusion
`oracle_fdw` integrates tightly with PostgreSQL’s FDW framework by implementing the full planning and execution callback chain. It transforms PostgreSQL queries into optimized Oracle statements, pushes supported conditions and ordering to the remote database, and streams results back to the executor with careful attention to type safety, transaction state, and performance.

The most important architectural principles are:
- Separate planning concerns from execution concerns.
- Minimize remote data transfer by selecting only needed columns.
- Push down WHERE and ORDER BY whenever safe.
- Manage Oracle sessions and statements consistently across planning, execution, restart, and cleanup phases.
- Provide diagnostics and validation to make configuration and debugging predictable.