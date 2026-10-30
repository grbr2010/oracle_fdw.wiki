# Performance Tuning Guidelines

<cite>
**Referenced Files in This Document**   
- [README.oracle_fdw](file://README.oracle_fdw)
- [oracle_fdw.h](file://oracle_fdw.h)
- [oracle_fdw.c](file://oracle_fdw.c)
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
This document provides performance tuning guidance for the Oracle Foreign Data Wrapper implementation represented by this repository. It focuses on connection reuse, row and LOB prefetch sizing, memory allocation behavior, query pushdown, join strategy selection, monitoring through EXPLAIN output, workload-specific recommendations, benchmarking methodology, and common bottlenecks such as network latency and Oracle-side execution costs.

The guidance is derived from:
- The extension’s public documentation and options.
- The PostgreSQL FDW interface implemented in the main source file.
- Shared C structures describing sessions, connections, statements, buffers, and column metadata.
- Usage examples that illustrate result materialization and remote function call patterns.

## Project Structure
The repository implements an Oracle FDW extension with a clear separation between shared definitions and PostgreSQL-specific logic:
- `oracle_fdw.h` defines shared data structures for Oracle sessions, server entries, environment entries, dynamic query state, PL/SQL block buffers, column descriptions, and table metadata.
- `oracle_fdw.c` implements the PostgreSQL FDW API, option validation, planning and deparse logic, EXPLAIN support, transaction handling, connection management, and direct remote execution functions.
- `README.oracle_fdw` documents user-facing options, usage patterns, limitations, installation requirements, and internal behavior.
- `doc/usage-examples.md` provides practical usage examples, including local versus remote connections and the four remote execution interfaces.

```mermaid
graph TB
    PG["PostgreSQL Server"] --> FDW["oracle_fdw Extension"]
    FDW --> OCI["Oracle Client Library"]
    OCI --> ORA["Oracle Database"]
    subgraph "Extension Sources"
      H["oracle_fdw.h<br/>Shared types"]
      C["oracle_fdw.c<br/>FDW API, planning, execution"]
      R["README.oracle_fdw<br/>Options and behavior"]
      U["doc/usage-examples.md<br/>Usage patterns"]
    end
    H --> C
    R --> C
    U --> C
```

**Diagram sources**
- [oracle_fdw.h:1-120](file://oracle_fdw.h#L1-L120)
- [oracle_fdw.c:1-100](file://oracle_fdw.c#L1-L100)
- [README.oracle_fdw:1-40](file://README.oracle_fdw#L1-L40)
- [doc/usage-examples.md:1-20](file://doc/usage-examples.md#L1-L20)

**Section sources**
- [oracle_fdw.h:1-120](file://oracle_fdw.h#L1-L120)
- [oracle_fdw.c:1-100](file://oracle_fdw.c#L1-L100)
- [README.oracle_fdw:1-40](file://README.oracle_fdw#L1-L40)
- [doc/usage-examples.md:1-20](file://doc/usage-examples.md#L1-L20)

## Core Components
The most important performance-related components are:

- **Connection lifecycle and caching:** Connections are cached per PostgreSQL session and closed when the session ends. A helper function can close all cached connections outside of transactions that modify Oracle data.
- **Prefetch controls:** Row-level prefetch (`prefetch`) and LOB byte-level prefetch (`lob_prefetch`) directly control round-trip frequency and memory use.
- **Query pushdown:** WHERE conditions, ORDER BY, and selected joins can be pushed down to Oracle; EXPLAIN VERBOSE shows the generated Oracle query and plan.
- **Result materialization:** Set-returning remote query functions materialize results before PostgreSQL applies LIMIT or OFFSET.
- **Transaction isolation:** The default Oracle isolation level is serializable; read stability matters because nested-loop joins may execute the same foreign scan more than once.
- **Memory limits:** Wide columns and large LOBs reduce effective prefetch sizes; there are explicit value-size and buffer-size constraints documented in the README.

Key configuration points visible in the code and documentation include:
- Default row prefetch of 50 and maximum row prefetch of 10240.
- Default LOB prefetch of 1 MiB, configurable up to a large limit.
- `max_long`, `readonly`, `nchar`, `set_timezone`, `sample_percent`, and `dbserver`.
- EXPLAIN properties that expose the Oracle query and plan.

**Section sources**
- [README.oracle_fdw:532-780](file://README.oracle_fdw#L532-L780)
- [README.oracle_fdw:885-950](file://README.oracle_fdw#L885-L950)
- [oracle_fdw.c:186-214](file://oracle_fdw.c#L186-L214)
- [oracle_fdw.c:606-631](file://oracle_fdw.c#L606-L631)
- [oracle_fdw.c:1827-1850](file://oracle_fdw.c#L1827-L1850)

## Architecture Overview
At runtime, a PostgreSQL query involving an Oracle foreign table goes through these stages:

1. Planning phase: oracle_fdw obtains connection options, connects if needed, describes the remote table, estimates cardinality, and builds a foreign path.
2. Deparse phase: WHERE clauses, ORDER BY clauses, and sometimes joins are translated into Oracle SQL.
3. Execution phase: A prepared statement is executed; rows are fetched using the configured prefetch size.
4. Result delivery: Rows are converted to PostgreSQL values and returned through the FDW API.

```mermaid
sequenceDiagram
    participant App as "PostgreSQL Query"
    participant Planner as "oracle_fdw planner"
    participant Session as "Cached Oracle session"
    participant Oracle as "Oracle server"

    App->>Planner: "Plan foreign table scan"
    Planner->>Session: "Get or create session"
    Planner->>Oracle: "Describe remote table"
    Planner-->>App: "Foreign path with pushdown info"
    App->>Planner: "Begin execution"
    Planner->>Session: "Prepare query"
    Planner->>Oracle: "Execute query"
    loop "Fetch rows"
        Planner->>Oracle: "Fetch next batch"
        Oracle-->>Planner: "Row batch"
        Planner-->>App: "Delivered rows"
    end
    Planner->>Session: "Close statement (connection reused)"
```

**Diagram sources**
- [oracle_fdw.c:1402-1494](file://oracle_fdw.c#L1402-L1494)
- [oracle_fdw.c:1652-1819](file://oracle_fdw.c#L1652-L1819)
- [oracle_fdw.c:1827-1850](file://oracle_fdw.c#L1827-L1850)
- [oracle_fdw.c:1934-2026](file://oracle_fdw.c#L1934-L2026)

## Detailed Component Analysis

### Connection Reuse and Pool Sizing
oracle_fdw does not implement a fixed-size connection pool. Instead, it caches Oracle sessions inside the PostgreSQL backend process and closes them when the PostgreSQL session ends. The documentation states that connection creation is expensive and that `oracle_close_connections()` can close all cached connections outside of active write transactions.

Practical implications:
- **Per-backend concurrency:** Each PostgreSQL backend can hold one or more cached Oracle sessions depending on how many foreign servers and user mappings are used. There is no global pool manager exposed by the extension.
- **Maximum concurrent Oracle sessions:** Approximately equals the number of active PostgreSQL backends multiplied by the number of distinct server mappings accessed during their lifetime, bounded by what the application actually uses.
- **Tuning approach:** Size PostgreSQL `max_connections` and Oracle processes/sessions according to expected concurrent backends, not by configuring a separate pool inside oracle_fdw.
- **Connection release:** Use `oracle_close_connections()` in long-running sessions that temporarily stop accessing foreign tables, but only when no open connection has modified Oracle data.

```mermaid
flowchart TD
    Start(["PostgreSQL session starts"]) --> Connect["Access foreign table"]
    Connect --> HasCache{"Cached session exists?"}
    HasCache -->|Yes| Reuse["Reuse cached session"]
    HasCache -->|No| Create["Create Oracle session"]
    Create --> Cache["Store in per-session cache"]
    Reuse --> Execute["Execute or fetch rows"]
    Cache --> Execute
    Execute --> DML{"DML performed?"}
    DML -->|Yes| BlockClose["oracle_close_connections() blocked until transaction ends"]
    DML -->|No| AllowClose["oracle_close_connections() allowed"]
    Execute --> End(["PostgreSQL session ends"])
    BlockClose --> End
    AllowClose --> End
```

**Diagram sources**
- [README.oracle_fdw:780-885](file://README.oracle_fdw#L780-L885)
- [oracle_fdw.c:654-666](file://oracle_fdw.c#L654-L666)
- [oracle_fdw.c:727-776](file://oracle_fdw.c#L727-L776)

**Section sources**
- [README.oracle_fdw:780-885](file://README.oracle_fdw#L780-L885)
- [oracle_fdw.c:654-666](file://oracle_fdw.c#L654-L666)
- [oracle_fdw.c:727-776](file://oracle_fdw.c#L727-L776)

### Memory Allocation and Buffer Strategy
Memory behavior is driven by row prefetch, LOB prefetch, column widths, and type conversions:

- **Row prefetch:** Controlled by the `prefetch` option, defaulting to 50 and bounded by 10240. Higher values reduce round trips but increase PostgreSQL-side memory.
- **LOB prefetch:** Controlled by `lob_prefetch`, defaulting to 1 MiB. Larger values reduce extra round trips for large LOBs at the cost of memory.
- **Wide-column protection:** For wide result columns, oracle_fdw reduces the number of prefetched rows so total memory stays bounded.
- **Value limits:** Dynamic query result columns declared wider than 16383 characters are rejected; result buffers are limited to about 4 MB per query; embedded NUL bytes are rejected.
- **LONG handling:** `max_long` controls memory allocated for LONG/LONG RAW/XMLTYPE columns and should be set carefully because large values consume significant memory.

```mermaid
flowchart TD
    Start(["Start scan"]) --> ReadOpts["Read prefetch and lob_prefetch"]
    ReadOpts --> ScanType{"Scan contains LOB or geometry?"}
    ScanType -->|Geometry| DisableArray["Disable array prefetch"]
    ScanType -->|LOB| AdjustLOB["Use lob_prefetch"]
    ScanType -->|Normal| NormalPrefetch["Use prefetch"]
    AdjustLOB --> EstimateMem["Estimate row width × prefetch"]
    NormalPrefetch --> EstimateMem
    EstimateMem --> OverLimit{"Exceeds safe buffer limits?"}
    OverLimit -->|Yes| ReducePrefetch["Reduce prefetch rows"]
    OverLimit -->|No| FetchBatch["Fetch batch from Oracle"]
    ReducePrefetch --> FetchBatch
    FetchBatch --> Convert["Convert to PostgreSQL types"]
    Convert --> Deliver["Deliver rows"]
```

**Diagram sources**
- [README.oracle_fdw:740-780](file://README.oracle_fdw#L740-L780)
- [README.oracle_fdw:885-950](file://README.oracle_fdw#L885-L950)
- [oracle_fdw.c:115-117](file://oracle_fdw.c#L115-L117)
- [oracle_fdw.c:212-214](file://oracle_fdw.c#L212-L214)
- [oracle_fdw.c:4241-4274](file://oracle_fdw.c#L4241-L4274)
- [oracle_fdw.c:6331-6336](file://oracle_fdw.c#L6331-L6336)

**Section sources**
- [README.oracle_fdw:740-780](file://README.oracle_fdw#L740-L780)
- [README.oracle_fdw:885-950](file://README.oracle_fdw#L885-L950)
- [oracle_fdw.c:115-117](file://oracle_fdw.c#L115-L117)
- [oracle_fdw.c:212-214](file://oracle_fdw.c#L212-L214)
- [oracle_fdw.c:4241-4274](file://oracle_fdw.c#L4241-L4274)
- [oracle_fdw.c:6331-6336](file://oracle_fdw.c#L6331-L6336)

### Query Pushdown and Index Utilization
Pushdown effectiveness depends on whether expressions can be safely translated to Oracle SQL:

- **WHERE pushdown:** Simple conditions using supported operators and compatible PostgreSQL-to-Oracle types are translated to Oracle WHERE clauses.
- **ORDER BY pushdown:** ORDER BY can be pushed down where possible; string sorting is not pushed down because PostgreSQL and Oracle sort orders are not guaranteed to match.
- **Join pushdown:** Joins between two foreign tables on the same server can be pushed down under restrictions. Three-table joins are not pushed down.
- **Index utilization:** oracle_fdw itself does not choose Oracle indexes; Oracle’s optimizer does. Pushed-down predicates enable Oracle to use indexes. Statistics and proper Oracle indexing remain essential.
- **EXPLAIN visibility:** EXPLAIN VERBOSE exposes the Oracle query and, when supported, the Oracle execution plan, allowing verification of pushdown and index usage.

```mermaid
flowchart TD
    Start(["PostgreSQL query"]) --> Deparse["Deparse WHERE and ORDER BY"]
    Deparse --> Safe{"Expression translatable?"}
    Safe -->|Yes| PushDown["Add to Oracle query"]
    Safe -->|No| LocalFilter["Keep filter locally"]
    PushDown --> JoinCheck{"Join eligible for pushdown?"}
    JoinCheck -->|Yes| RemoteJoin["Single Oracle join"]
    JoinCheck -->|No| LocalJoin["PostgreSQL join"]
    LocalFilter --> JoinCheck
    RemoteJoin --> OracleExec["Oracle executes with its optimizer"]
    LocalJoin --> Merge["Merge local and remote plans"]
    OracleExec --> PlanInfo["EXPLAIN shows Oracle query and plan"]
    Merge --> PlanInfo
```

**Diagram sources**
- [README.oracle_fdw:950-1050](file://README.oracle_fdw#L950-L1050)
- [oracle_fdw.c:3762-3997](file://oracle_fdw.c#L3762-L3997)
- [oracle_fdw.c:4429-5171](file://oracle_fdw.c#L4429-L5171)
- [oracle_fdw.c:7578-7649](file://oracle_fdw.c#L7578-L7649)
- [oracle_fdw.c:1827-1850](file://oracle_fdw.c#L1827-L1850)

**Section sources**
- [README.oracle_fdw:950-1050](file://README.oracle_fdw#L950-L1050)
- [oracle_fdw.c:3762-3997](file://oracle_fdw.c#L3762-L3997)
- [oracle_fdw.c:4429-5171](file://oracle_fdw.c#L4429-L5171)
- [oracle_fdw.c:7578-7649](file://oracle_fdw.c#L7578-L7649)
- [oracle_fdw.c:1827-1850](file://oracle_fdw.c#L1827-L1850)

### Join Strategy Selection
Join behavior combines PostgreSQL planning with oracle_fdw pushdown rules:

- Two-table foreign joins can be pushed down if both tables share the same server, the join is a SELECT, all join conditions and WHERE clauses can be pushed down, and cross joins without conditions are excluded.
- When a join is pushed down, ORDER BY is not pushed down.
- If joins cannot be pushed down, PostgreSQL chooses among available join strategies, which may repeatedly execute a foreign scan in nested-loop joins.
- Because repeated scans can occur, the default Oracle isolation level must provide read stability.

```mermaid
classDiagram
    class OracleFdwState {
        +string dbserver
        +oraIsoLevel isolation_level
        +unsigned int prefetch
        +unsigned int lob_prefetch
        +struct oraTable* oraTable
        +oracleSession* session
    }

    class oraTable {
        +char* name
        +int ncols
        +oraColumn** cols
    }

    class oraColumn {
        +char* name
        +oraType oratype
        +char* pgname
        +Oid pgtype
        +int used
        +char* val
        +uint16_t* val_len
    }

    OracleFdwState --> oraTable : "describes"
    oraTable --> oraColumn : "contains"
```

**Diagram sources**
- [oracle_fdw.h:120-210](file://oracle_fdw.h#L120-L210)
- [oracle_fdw.c:255-270](file://oracle_fdw.c#L255-L270)

**Section sources**
- [README.oracle_fdw:1050-1120](file://README.oracle_fdw#L1050-L1120)
- [oracle_fdw.c:1585-1620](file://oracle_fdw.c#L1585-L1620)
- [oracle_fdw.c:3775-3997](file://oracle_fdw.c#L3775-L3997)

### Monitoring Metrics
The extension exposes diagnostics primarily through:

- **EXPLAIN:** Shows the actual Oracle query and, with verbose mode, the Oracle execution plan.
- **EXPLAIN VERBOSE:** Retrieves Oracle plan information from the library cache using V$SQL and V$SQL_PLAN.
- **Logging:** Several debug-level messages show planning, execution, fetching, and connection cleanup steps.
- **Diagnostic function:** `oracle_diag()` returns versions and, for superusers, relevant Oracle environment variables.

Recommended metrics:
- Monitor PostgreSQL queries that involve foreign scans.
- Use EXPLAIN to confirm WHERE and ORDER BY pushdown.
- Use EXPLAIN VERBOSE to inspect Oracle-side plan quality.
- Track long-running PostgreSQL sessions that keep Oracle connections open.
- Watch Oracle session counts and resource consumption correlated with PostgreSQL backend activity.

**Section sources**
- [README.oracle_fdw:885-950](file://README.oracle_fdw#L885-L950)
- [README.oracle_fdw:1120-1200](file://README.oracle_fdw#L1120-L1200)
- [oracle_fdw.c:1827-1850](file://oracle_fdw.c#L1827-L1850)
- [oracle_fdw.c:7121-7140](file://oracle_fdw.c#L7121-L7140)

### Workload-Specific Recommendations

#### OLTP
- Prefer small, targeted queries with strong WHERE pushdown.
- Keep `prefetch` modest unless rows are very narrow and consistently beneficial.
- Avoid calling remote scalar functions once per row; prefer bulk operations through `oracle_query`.
- Use appropriate Oracle indexes on filtered and joined columns.
- Be aware that repeated nested-loop scans against the same foreign table require read-stable isolation; consider the trade-off between serializable isolation and Oracle serialization errors.

#### OLAP
- Expect larger result sets; tune `prefetch` carefully because high values increase PostgreSQL memory.
- Increase `lob_prefetch` only if LOBs are large and frequently accessed.
- Use remote aggregation, filtering, and projection where possible to reduce data movement.
- Run ANALYZE on foreign tables, possibly using `sample_percent` for very large tables.
- Inspect EXPLAIN VERBOSE to ensure Oracle is performing the heavy lifting.

#### Mixed Workloads
- Separate high-throughput analytical workloads from interactive OLTP workloads where possible.
- Use different foreign servers or user mappings if credentials or environment settings differ significantly.
- Monitor both PostgreSQL and Oracle resources; avoid letting one workload exhaust Oracle sessions or memory.
- Review join strategies: push down eligible joins, but do not rely on three-table join pushdown.

[No sources needed since this section synthesizes previously analyzed features]

### Caching Strategies and Connection Reuse Patterns
- **Connection reuse:** oracle_fdw caches Oracle sessions per PostgreSQL backend. Long-lived backends benefit from reuse; short-lived backends incur connection overhead per session.
- **Manual connection cleanup:** Call `oracle_close_connections()` in long-running sessions that pause foreign table access, ensuring no active transaction holds a dirty connection.
- **Statement reuse:** Prepared statements are associated with sessions; closing a statement does not close the underlying connection.
- **Function calls:** Direct remote functions have their own preparation and cleanup paths, but they also use the cached session mechanism.

```mermaid
sequenceDiagram
    participant Backend as "PostgreSQL backend"
    participant FDW as "oracle_fdw"
    participant Cache as "Session cache"
    participant Oracle as "Oracle server"

    Backend->>FDW: "First foreign table access"
    FDW->>Cache: "Lookup session"
    Cache-->>FDW: "Not found"
    FDW->>Oracle: "Create session"
    FDW->>Cache: "Store session"
    Backend->>FDW: "Repeated access"
    FDW->>Cache: "Lookup session"
    Cache-->>FDW: "Found"
    FDW->>Oracle: "Reuse session"
    Backend->>FDW: "oracle_close_connections()"
    FDW->>Cache: "Close reusable sessions"
```

**Diagram sources**
- [README.oracle_fdw:780-885](file://README.oracle_fdw#L780-L885)
- [oracle_fdw.c:654-666](file://oracle_fdw.c#L654-L666)
- [oracle_fdw.c:727-776](file://oracle_fdw.c#L727-L776)

**Section sources**
- [README.oracle_fdw:780-885](file://README.oracle_fdw#L780-L885)
- [oracle_fdw.c:654-666](file://oracle_fdw.c#L654-L666)
- [oracle_fdw.c:727-776](file://oracle_fdw.c#L727-L776)

### Benchmarking Methodologies and Regression Detection
Recommended approach:
1. Establish a stable test database schema and representative datasets.
2. Capture baseline EXPLAIN plans and EXPLAIN VERBOSE outputs for critical queries.
3. Measure:
   - Total query elapsed time.
   - Network round trips and transferred rows indirectly through EXPLAIN and Oracle-side metrics.
   - PostgreSQL memory pressure during large scans.
   - Oracle session count and CPU/memory usage.
4. Change one parameter at a time:
   - `prefetch`
   - `lob_prefetch`
   - WHERE and JOIN rewriting
   - Oracle indexes
   - Isolation level when acceptable
5. Compare regression signals:
   - Worse EXPLAIN plans.
   - More rows scanned or less pushdown.
   - Increased PostgreSQL memory usage.
   - Higher Oracle contention or slower plans.
6. Automate regression checks using expected output files similar to the repository’s `expected/` directory pattern.

The repository already includes regression expectations and usage examples, making it straightforward to anchor benchmarks around observed behavior and error cases.

**Section sources**
- [doc/usage-examples.md:1-20](file://doc/usage-examples.md#L1-L20)
- [README.oracle_fdw:1200-1435](file://README.oracle_fdw#L1200-L1435)

### Common Performance Bottlenecks and Resolutions

| Symptom | Likely Cause | Resolution |
|---|---|---|
| Excessive PostgreSQL memory during large scans | High `prefetch` with wide columns or large result sets | Lower `prefetch`; rely on automatic reduction for wide columns; move filtering to Oracle. |
| Frequent Oracle round trips | Small `prefetch` or LOB data exceeding `lob_prefetch` | Increase `prefetch` cautiously; increase `lob_prefetch` for large LOBs. |
| Poor Oracle plan despite good PostgreSQL plan | Missing pushdown or missing Oracle statistics/indexes | Simplify WHERE expressions; verify pushdown with EXPLAIN; add Oracle indexes; run ANALYZE. |
| Repeated scans in nested-loop joins | PostgreSQL chose nested loop across foreign tables | Improve statistics; rewrite query; push down joins when possible; reconsider join order. |
| Serialization failures | Default serializable isolation with concurrent DML | Retry failed transactions; consider `read_committed` only after verifying consistency risks. |
| Slow scalar function calls per row | One remote call per row | Replace with bulk `oracle_query` or remote computation over multiple rows. |
| NUL-byte or oversized column errors | Unsupported text representation or too-wide declared column | Clean data on Oracle side; cast or truncate remotely; adjust PostgreSQL column declarations. |

**Section sources**
- [README.oracle_fdw:740-780](file://README.oracle_fdw#L740-L780)
- [README.oracle_fdw:885-950](file://README.oracle_fdw#L885-L950)
- [README.oracle_fdw:950-1120](file://README.oracle_fdw#L950-L1120)

## Dependency Analysis
The FDW depends on:
- PostgreSQL FDW APIs, planner, executor, GUC system, and EXPLAIN infrastructure.
- Oracle client libraries through the OCI layer defined in shared headers.
- User-defined foreign servers, user mappings, and foreign tables.
- Optional PostGIS geometry support.

```mermaid
graph LR
    PGLib["PostgreSQL Libraries"] --> FDW["oracle_fdw.c"]
    OCI["Oracle Client / OCI"] --> FDW
    Catalog["pg_foreign_server<br/>pg_user_mapping<br/>pg_foreign_table"] --> FDW
    PostGIS["PostGIS geometry support"] --> FDW
    FDW --> OracleDB["Oracle Database"]
```

**Diagram sources**
- [oracle_fdw.c:1-100](file://oracle_fdw.c#L1-L100)
- [oracle_fdw.h:1-120](file://oracle_fdw.h#L1-L120)
- [README.oracle_fdw:1200-1435](file://README.oracle_fdw#L1200-L1435)

**Section sources**
- [oracle_fdw.c:1-100](file://oracle_fdw.c#L1-L100)
- [oracle_fdw.h:1-120](file://oracle_fdw.h#L1-L120)
- [README.oracle_fdw:1200-1435](file://README.oracle_fdw#L1200-L1435)

## Performance Considerations
General tuning priorities:
1. **Maximize Oracle-side work:** Push WHERE, ORDER BY, and eligible joins to Oracle.
2. **Control round trips:** Tune `prefetch` and `lob_prefetch` based on row width, LOB size, and network latency.
3. **Protect PostgreSQL memory:** Do not blindly increase prefetch; monitor tuplestore spills and peak memory.
4. **Maintain statistics:** Run ANALYZE on foreign tables; use `sample_percent` for large tables.
5. **Choose isolation levels deliberately:** Default serializable provides read stability but may cause Oracle serialization errors under concurrency.
6. **Monitor continuously:** Use EXPLAIN and EXPLAIN VERBOSE as primary diagnostic tools.

[No sources needed since this section summarizes previously analyzed items]

## Troubleshooting Guide
When diagnosing performance issues:
- Use EXPLAIN to verify the Oracle query and check whether conditions were pushed down.
- Use EXPLAIN VERBOSE to retrieve the Oracle execution plan from V$SQL_PLAN.
- Check whether LIMIT is being applied locally instead of remotely; `oracle_query` materializes the full result before LIMIT.
- Verify that primary key columns are marked with the `key` option when UPDATE or DELETE performance matters.
- Confirm that `nchar` is not enabled unnecessarily; it has a noticeable performance impact.
- Validate that `max_long` is not set excessively for tables with large LONG-like columns.
- Avoid calling `oracle_scalar` once per row in tight loops; prefer bulk queries.
- Remember that `oracle_close_connections()` fails when any cached connection has modified Oracle data.

**Section sources**
- [README.oracle_fdw:740-780](file://README.oracle_fdw#L740-L780)
- [README.oracle_fdw:885-950](file://README.oracle_fdw#L885-L950)
- [README.oracle_fdw:1050-1120](file://README.oracle_fdw#L1050-L1120)
- [oracle_fdw.c:654-666](file://oracle_fdw.c#L654-L666)
- [oracle_fdw.c:1827-1850](file://oracle_fdw.c#L1827-L1850)

## Conclusion
Performance tuning for this Oracle FDW implementation centers on pushing work to Oracle, controlling row and LOB prefetch, protecting PostgreSQL memory, maintaining statistics, choosing isolation levels carefully, and continuously validating plans through EXPLAIN. Connection pooling is implicit through per-backend session caching rather than an explicit pool, so capacity planning should focus on PostgreSQL backend concurrency and Oracle session limits. For predictable performance, measure with EXPLAIN and EXPLAIN VERBOSE, isolate changes, and treat large result sets, LOBs, and per-row remote calls as primary optimization targets.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Key Configuration Reference
- `prefetch`: Number of rows fetched per round trip; default 50; maximum 10240.
- `lob_prefetch`: Prefetched LOB bytes; default 1 MiB; useful for large BLOB/CLOB/BFILE access.
- `max_long`: Maximum length for LONG/LONG RAW/XMLTYPE columns; affects memory allocation.
- `isolation_level`: Transaction isolation on Oracle; defaults to serializable.
- `nchar`: Enables expensive character conversion for NCHAR/NVARCHAR2; impacts performance.
- `set_timezone`: Sets Oracle session timezone from PostgreSQL timezone setting.
- `sample_percent`: Percentage of blocks sampled during ANALYZE.
- `readonly`: Disables INSERT/UPDATE/DELETE when enabled.
- `strip_zeros`: Removes ASCII zero characters from string columns during transfer.
- `dbserver`: Oracle connect string or empty string for local BEQUEATH connections.

**Section sources**
- [README.oracle_fdw:532-780](file://README.oracle_fdw#L532-L780)
- [oracle_fdw.c:186-214](file://oracle_fdw.c#L186-L214)
- [oracle_fdw.c:606-631](file://oracle_fdw.c#L606-L631)