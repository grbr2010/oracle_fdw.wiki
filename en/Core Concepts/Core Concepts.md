# Core Concepts

<cite>
**Referenced Files in This Document**
- [oracle_fdw.c](file://oracle_fdw.c)
- [oracle_fdw.h](file://oracle_fdw.h)
- [oracle_utils.c](file://oracle_utils.c)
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

## Introduction
This document explains the core concepts behind the Oracle Foreign Data Wrapper implementation. It focuses on how the extension integrates with PostgreSQL’s query executor, how connections and sessions are managed, how transactions map between PostgreSQL and Oracle, how data types are converted, and what security, memory, error-handling, and logging patterns are used. The terminology follows the codebase: `connEntry`, `srvEntry`, `envEntry`, and `oracleSession`.

The extension exposes a standard PostgreSQL FDW interface for remote Oracle tables and adds direct SQL/PLSQL invocation functions such as `oracle_execute`, `oracle_query`, `oracle_scalar`, `oracle_call`, and `oracle_exec`. These public functions share connection and session infrastructure with the foreign-table scan path but differ in their execution model: plain SQL versus anonymous PL/SQL blocks.

## Project Structure
The implementation is split into three main parts:

| File | Responsibility |
|---|---|
| `oracle_fdw.c` | PostgreSQL integration, FDW callback registration, planning, deparse, transaction callbacks, public helper functions, and SRF-based query functions. |
| `oracle_fdw.h` | Shared declarations, handle structures, type enums, parameter descriptors, and exported OCI utility interfaces. |
| `oracle_utils.c` | OCI-specific logic: environment, server, session, statement, LOB, and transaction handling. |
| `README.oracle_fdw` | Public documentation describing usage, options, behavior, and limitations. |

```mermaid
graph TB
    PG["PostgreSQL Server"]
    FDW_C["oracle_fdw.c<br/>FDW callbacks, planner, executor hooks"]
    UTILS_C["oracle_utils.c<br/>OCI calls, handles, caching"]
    HEADER["oracle_fdw.h<br/>Shared types and API"]
    ORACLE["Oracle Database"]

    PG --> FDW_C
    FDW_C --> HEADER
    FDW_C --> UTILS_C
    UTILS_C --> ORACLE
```

**Diagram sources**
- [oracle_fdw.c:400-448](file://oracle_fdw.c#L400-L448)
- [oracle_utils.c:1-50](file://oracle_utils.c#L1-L50)
- [oracle_fdw.h:1-30](file://oracle_fdw.h#L1-L30)

**Section sources**
- [oracle_fdw.c:1-120](file://oracle_fdw.c#L1-L120)
- [oracle_fdw.h:1-40](file://oracle_fdw.h#L1-L40)
- [oracle_utils.c:1-40](file://oracle_utils.c#L1-L40)
- [README.oracle_fdw:1-60](file://README.oracle_fdw#L1-L60)

## Core Components
The following components form the architectural backbone:

- **FDW callback table**: A `FdwRoutine` structure returned by `oracle_fdw_handler` maps PostgreSQL planner and executor hooks to oracle_fdw functions.
- **Plan state**: `OracleFdwState` carries per-scan configuration, remote table metadata, parameters, isolation level, and an active `oracleSession`.
- **Handle cache**: Global lists of `envEntry`, `srvEntry`, and `connEntry` cache OCI handles across queries.
- **Session wrapper**: `oracleSession` abstracts one logical Oracle connection, including statement handles and fetch state.
- **Transaction callbacks**: PostgreSQL transaction and subtransaction callbacks manage Oracle savepoints and commit/rollback semantics.
- **Public query functions**: `oracle_execute`, `oracle_query`, `oracle_scalar`, `oracle_call`, and `oracle_exec` provide direct remote execution APIs.

**Section sources**
- [oracle_fdw.c:400-448](file://oracle_fdw.c#L400-L448)
- [oracle_fdw.c:230-320](file://oracle_fdw.c#L230-L320)
- [oracle_fdw.h:40-110](file://oracle_fdw.h#L40-L110)
- [oracle_fdw.h:280-317](file://oracle_fdw.h#L280-L317)

## Architecture Overview
At a high level, a PostgreSQL query using an Oracle foreign table or a direct oracle_fdw function follows this flow:

```mermaid
sequenceDiagram
    participant Client as "PostgreSQL Client"
    participant Planner as "Planner"
    participant Executor as "Executor"
    participant FDW as "oracle_fdw.c"
    participant Cache as "Handle cache"
    participant Utils as "oracle_utils.c"
    participant OCI as "Oracle OCI"
    participant DB as "Oracle Database"

    Client->>Planner: "Foreign table scan or oracle_* call"
    Planner->>FDW: "GetForeignRelSize / GetForeignPaths / GetForeignPlan"
    FDW->>FDW: "Deparse query and build OracleFdwState"
    Executor->>FDW: "BeginForeignScan / Iteration"
    FDW->>Cache: "oracleConnectServer / oracleGetSession"
    Cache->>Utils: "Create env/srv/conn if missing"
    Utils->>OCI: "OCIEnvCreate, OCIServerAttach, OCISessionBegin"
    FDW->>Utils: "Prepare/Fetch/Execute"
    Utils->>OCI: "OCIStmtPrepare2, OCIStmtExecute, OCIStmtFetch"
    OCI-->>DB: "Remote SQL/PLSQL"
    DB-->>OCI: "Result rows"
    Utils-->>FDW: "Row values"
    FDW-->>Executor: "TupleTableSlot or text result"
```

**Diagram sources**
- [oracle_fdw.c:400-448](file://oracle_fdw.c#L400-L448)
- [oracle_fdw.c:849-1100](file://oracle_fdw.c#L849-L1100)
- [oracle_utils.c:560-760](file://oracle_utils.c#L560-L760)

## Detailed Component Analysis

### PostgreSQL FDW Callback Interface
The extension registers itself as a foreign data wrapper by returning a populated `FdwRoutine`. The most important callbacks include:

| Callback | Purpose |
|---|---|
| `GetForeignRelSize` | Estimate cost and row count. |
| `GetForeignPaths` | Generate possible execution paths. |
| `GetForeignPlan` | Build the final plan node. |
| `BeginForeignScan` | Start scanning a foreign table. |
| `IterateForeignScan` | Fetch rows from Oracle. |
| `EndForeignScan` | Clean up the scan. |
| `ExecForeignInsert/Update/Delete` | Apply DML to Oracle. |
| `ExplainForeignScan` | Explain the remote query. |

The handler function assigns these callbacks to a newly allocated `FdwRoutine` and returns it to PostgreSQL.

```mermaid
flowchart TD
    Start(["oracle_fdw_handler"]) --> Routine["Allocate FdwRoutine"]
    Routine --> ScanHooks["Assign scan hooks"]
    Routine --> ModifyHooks["Assign modify hooks"]
    Routine --> PlanHooks["Assign planner hooks"]
    Routine --> ExplainHook["Assign explain hook"]
    Routine --> ImportHook["Assign import hook when available"]
    PlanHooks --> Return(["Return FdwRoutine"])
    ScanHooks --> Return
    ModifyHooks --> Return
    ExplainHook --> Return
    ImportHook --> Return
```

**Diagram sources**
- [oracle_fdw.c:400-448](file://oracle_fdw.c#L400-L448)

**Section sources**
- [oracle_fdw.c:400-448](file://oracle_fdw.c#L400-L448)

### Connection Management Model
Connection management uses a three-level hierarchy of cached OCI handles:

| Structure | Role |
|---|---|
| `envEntry` | Per-process Oracle environment and error handle; caches NLS language and timezone. |
| `srvEntry` | Per-server connection handle and connect string; tracks connected clients. |
| `connEntry` | Per-user service context, session handle, statement list, transaction nesting, read-only flag, and DML tracking. |
| `oracleSession` | Lightweight wrapper passed through FDW code; points to cached `envEntry`, `srvEntry`, and `connEntry`. |

The global `envlist` stores `envEntry` nodes. Each `envEntry` owns a linked list of `srvEntry` nodes. Each `srvEntry` owns a linked list of `connEntry` nodes. When a new connection is needed, `oracleGetSession` searches the cache by NLS settings, connect string, and username before creating new OCI handles.

```mermaid
classDiagram
    class envEntry {
        +string nls_lang
        +string timezone
        +OCIEnv* envhp
        +OCIError* errhp
        +next
        +srvlist
    }

    class srvEntry {
        +string connectstring
        +OCIServer* srvhp
        +next
        +connlist
        +int server_version[5]
    }

    class connEntry {
        +string user
        +OCISvcCtx* svchp
        +OCISession* userhp
        +stmtHandleEntry* stmtlist
        +int xact_level
        +int readonly
        +int dml_in_transaction
        +next
    }

    class oracleSession {
        +envEntry* envp
        +srvEntry* srvp
        +connEntry* connp
        +OCIStmt* stmthp
        +int have_nchar
        +int server_version[5]
        +unsigned int last_batch
        +unsigned int fetched_rows
        +unsigned int current_row
    }

    envEntry "1" --> "*" srvEntry : "owns"
    srvEntry "1" --> "*" connEntry : "owns"
    oracleSession --> envEntry : "references"
    oracleSession --> srvEntry : "references"
    oracleSession --> connEntry : "references"
```

**Diagram sources**
- [oracle_fdw.h:40-110](file://oracle_fdw.h#L40-L110)

Key behaviors:

- Environment creation happens once per distinct NLS configuration.
- Server attachment is reused per connect string.
- User sessions are reused per username within a server entry.
- Statement handles are tracked per connection so they can be closed when needed.
- If a server appears disconnected, the cache cleans up stale entries and reconnects.
- The session wrapper avoids requiring the FDW layer to include Oracle headers directly.

**Section sources**
- [oracle_fdw.h:40-110](file://oracle_fdw.h#L40-L110)
- [oracle_utils.c:560-760](file://oracle_utils.c#L560-L760)

### Transaction Model
The transaction model maps PostgreSQL transaction boundaries onto Oracle transactions and savepoints.

#### Isolation Levels
The FDW supports three Oracle isolation modes:

| Oracle isolation mode | Meaning in oracle_fdw |
|---|---|
| `ORA_TRANS_READ_COMMITTED` | Starts a normal transaction. |
| `ORA_TRANS_READ_ONLY` | Uses Oracle read-only transaction semantics. |
| `ORA_TRANS_SERIALIZABLE` | Uses Oracle serializable transaction semantics. |

The default isolation level is serializable. For read-only scans, the code may override the effective isolation to read-only based on table options.

#### Savepoint Strategy
For nested PostgreSQL transactions, oracle_fdw creates named Oracle savepoints such as `s1`, `s2`, and so on. On subtransaction abort, it rolls back to the appropriate savepoint. On commit, it either commits or advances the savepoint boundary. The connection tracks:

- `xact_level`: nesting depth relative to the main transaction.
- `readonly`: whether the remote transaction is read-only.
- `dml_in_transaction`: whether any DML has been executed during the current remote transaction.

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> MainTransaction : "begin main transaction"
    MainTransaction --> SubTransactionNesting : "enter subtransaction"
    SubTransactionNesting --> SubTransactionNesting : "deeper nesting"
    SubTransactionNesting --> Committing : "commit subtransaction"
    SubTransactionNesting --> RollingBack : "abort subtransaction"
    Committing --> MainTransaction
    RollingBack --> SubTransactionNesting
    MainTransaction --> Committed : "commit main transaction"
    MainTransaction --> Aborted : "abort main transaction"
    Committed --> Idle
    Aborted --> Idle
```

**Diagram sources**
- [oracle_fdw.c:6615-6623](file://oracle_fdw.c#L6615-L6623)
- [oracle_utils.c:716-924](file://oracle_utils.c#L716-L924)

Important constraints:

- Two-phase commit is not implemented as a separate two-phase protocol; instead, Oracle savepoints simulate PostgreSQL subtransactions.
- Read-only transactions avoid unnecessary savepoint work where appropriate.
- Implicit commits in Oracle can invalidate savepoints; the code detects cases such as rollback failures due to missing savepoints and treats them as already committed.
- The DML tracking flag prevents closing connections while an active write transaction exists.

**Section sources**
- [oracle_fdw.c:6615-6623](file://oracle_fdw.c#L6615-L6623)
- [oracle_fdw.c:7077-7114](file://oracle_fdw.c#L7077-L7114)
- [oracle_fdw.c:7551-7567](file://oracle_fdw.c#L7551-L7567)
- [oracle_utils.c:716-924](file://oracle_utils.c#L716-L924)

### Data Type Mapping
Data type mapping covers both column descriptions and runtime conversions.

#### Column Description Mapping
When importing or describing Oracle tables, the FDW maps Oracle internal types to PostgreSQL types:

| Oracle type | PostgreSQL mapping |
|---|---|
| `VARCHAR2`, `CHAR` | Variable-length or fixed-length character types. |
| `NVARCHAR2`, `NCHAR` | National character variants. |
| `NUMBER` | Integer family or numeric depending on precision/scale. |
| `FLOAT`, `BINARYFLOAT`, `BINARYDOUBLE` | Floating-point or numeric types. |
| `RAW`, `LONGRAW`, `BLOB`, `BFILE` | Binary data mapped to bytea in import contexts. |
| `DATE` | Timestamp without time zone. |
| `TIMESTAMP` | Timestamp without time zone. |
| `TIMESTAMPTZ`, `TIMESTAMPLTZ` | Timestamp with time zone. |
| `INTERVAL YEAR TO MONTH` | Interval type. |
| `INTERVAL DAY TO SECOND` | Interval type. |
| `CLOB`, `NCLOB`, `LONG` | Text. |
| `XMLTYPE` | XML. |
| `GEOMETRY` | PostGIS geometry when enabled. |

#### Runtime Conversions
Runtime conversion includes:

- Character encoding validation via `oracleVerifyEncoding`, which rejects embedded NUL bytes and checks database encoding.
- Special handling for negative `INTERVAL DAY TO SECOND` formatting differences.
- Handling of special floating-point values represented by Oracle strings.
- UUID normalization for Oracle consumption.
- Boolean-to-number conversion for Oracle DML input.
- Geometry packing/unpacking through PostGIS helpers.
- RAW-to-bytea prefix handling for dynamic query results.

```mermaid
flowchart TD
    Start(["Remote value"]) --> CheckType["Check Oracle type"]
    CheckType --> StringTypes["Character/text types"]
    CheckType --> NumericTypes["Number/floating types"]
    CheckType --> TemporalTypes["Date/timestamp/interval"]
    CheckType --> BinaryTypes["Raw/blob/bfile"]
    CheckType --> GeometryTypes["Geometry/XML"]

    StringTypes --> Encoding["Validate encoding<br/>Reject NUL"]
    NumericTypes --> Range["Validate range/sign"]
    TemporalTypes --> Format["Format PostgreSQL-compatible string"]
    BinaryTypes --> Bytea["Map to bytea or hex"]
    GeometryTypes --> PostGIS["Use PostGIS helpers"]

    Encoding --> Output["PostgreSQL Datum"]
    Range --> Output
    Format --> Output
    Bytea --> Output
    PostGIS --> Output
```

**Diagram sources**
- [oracle_fdw.c:6850-7070](file://oracle_fdw.c#L6850-L7070)
- [oracle_fdw.c:880-960](file://oracle_fdw.c#L880-L960)
- [oracle_fdw.h:110-220](file://oracle_fdw.h#L110-L220)

**Section sources**
- [oracle_fdw.h:110-220](file://oracle_fdw.h#L110-L220)
- [oracle_fdw.c:6850-7070](file://oracle_fdw.c#L6850-L7070)
- [oracle_fdw.c:880-960](file://oracle_fdw.c#L880-L960)

### Security Considerations
Security is centered on authentication, privilege escalation risk, and safe parameter binding.

#### Authentication
- Connections use the user mapping configured for the PostgreSQL user.
- If no username is supplied, external authentication is attempted.
- Session attributes such as module, action, and driver name are set on the Oracle session for observability.
- The diagnostic function can reveal sensitive environment variables only to superusers.

#### Privilege Escalation Risk
The public functions `oracle_execute`, `oracle_query`, `oracle_scalar`, `oracle_call`, and `oracle_exec` execute arbitrary SQL or PL/SQL against Oracle using the credentials associated with the calling PostgreSQL user’s user mapping. Therefore, the extension revokes `PUBLIC` access and requires explicit `GRANT EXECUTE`.

#### SQL Injection Prevention
- Dynamic query functions accept bind parameters through a `text[]` array bound to placeholders like `:1`, `:2`, and so on.
- Direct string concatenation is avoided for user-supplied values in these APIs.
- `oracle_call` validates simple function names and enforces identifier length limits based on the remote Oracle version.
- `oracle_exec` validates placeholder usage and ensures the number of bind variables matches the block’s expectations.
- Remote statement validation distinguishes SELECT-like statements from non-query statements.

```mermaid
flowchart TD
    Start(["User calls oracle_*"]) --> Auth["Use PostgreSQL user mapping"]
    Auth --> BindParams["Bind parameters through :n placeholders"]
    BindParams --> ValidateName["Validate function/block syntax"]
    ValidateName --> Execute["Execute via OCI"]
    Execute --> Result["Return result or raise error"]
    Start --> DiagSensitive["oracle_diag shows env vars only to superuser"]
```

**Diagram sources**
- [README.oracle_fdw:100-220](file://README.oracle_fdw#L100-L220)
- [oracle_fdw.c:880-960](file://oracle_fdw.c#L880-L960)
- [oracle_fdw.c:1100-1343](file://oracle_fdw.c#L1100-L1343)

**Section sources**
- [README.oracle_fdw:100-220](file://README.oracle_fdw#L100-L220)
- [oracle_fdw.c:880-960](file://oracle_fdw.c#L880-L960)
- [oracle_fdw.c:1100-1343](file://oracle_fdw.c#L1100-L1343)

### Data Flow from PostgreSQL Queries to Oracle OCI Calls
The complete path from a PostgreSQL query to an OCI call involves several layers:

```mermaid
sequenceDiagram
    participant PG as "PostgreSQL"
    participant FDW as "oracle_fdw.c"
    participant State as "OracleFdwState"
    participant Conn as "Handle cache"
    participant Util as "oracle_utils.c"
    participant OCI as "Oracle OCI"

    PG->>FDW: "BeginForeignScan"
    FDW->>Conn: "oracleConnectServer(server)"
    Conn->>Util: "oracleGetSession(connectstring, isolation_level, user, password, nls_lang, timezone)"
    Util->>OCI: "OCIEnvCreate, OCIServerAttach, OCISessionBegin"
    FDW->>FDW: "Deparse query"
    FDW->>Util: "oraclePrepareQuery/oraclePrepareDynamic"
    Util->>OCI: "OCIStmtPrepare2"
    FDW->>Util: "oracleExecuteQuery/oracleStartDynamic"
    Util->>OCI: "OCIStmtExecute"
    loop "Rows"
        FDW->>Util: "oracleFetchNext/oracleFetchDynamic"
        Util->>OCI: "OCIStmtFetch"
        OCI-->>Util: "Column values"
        Util-->>FDW: "Converted values"
        FDW-->>PG: "TupleTableSlot or text"
    end
```

**Diagram sources**
- [oracle_fdw.c:400-448](file://oracle_fdw.c#L400-L448)
- [oracle_fdw.c:849-1100](file://oracle_fdw.c#L849-L1100)
- [oracle_utils.c:560-760](file://oracle_utils.c#L560-L760)

**Section sources**
- [oracle_fdw.c:849-1100](file://oracle_fdw.c#L849-L1100)
- [oracle_utils.c:560-760](file://oracle_utils.c#L560-L760)

### Memory Management Patterns
Memory management follows PostgreSQL conventions:

- Long-lived configuration is stored in `OracleFdwState`.
- Short-lived execution buffers use temporary memory contexts.
- Dynamic query state lives in the SRF multi-call memory context and is cleaned up by a registered reset callback.
- OCI statement handles are explicitly closed on errors to prevent remote cursors from staying open.
- The session wrapper is freed after each public function call because the underlying connection remains cached.
- Large buffer limits protect against excessive memory use in dynamic queries.

Key mechanisms:

- `queryCleanup` closes dynamic queries when the consumer stops early or cancellation occurs.
- `PG_TRY`/`PG_CATCH` wraps OCI operations so that statement handles are closed even on failure.
- Dynamic query buffers have maximum size limits to constrain prefetch memory.

**Section sources**
- [oracle_fdw.c:849-960](file://oracle_fdw.c#L849-L960)
- [oracle_fdw.c:1100-1180](file://oracle_fdw.c#L1100-L1180)
- [oracle_utils.c:30-60](file://oracle_utils.c#L30-L60)

### Error Handling Strategies
Errors are reported through PostgreSQL’s error reporting mechanism with structured error codes and details:

- OCI errors are captured and translated into FDW-specific error categories.
- Missing required options produce invalid option errors.
- Invalid values produce detailed hints.
- Embedded NUL bytes in returned strings are rejected.
- Transaction-related errors distinguish between read-only transactions and failed commits or rollbacks.
- Remote Oracle error messages are preserved in detail fields where practical.

Common error categories include:

| Category | Typical cause |
|---|---|
| `FDW_ERROR` | General FDW failure. |
| `FDW_UNABLE_TO_ESTABLISH_CONNECTION` | OCI connection or session failure. |
| `FDW_UNABLE_TO_CREATE_REPLY` | Handle allocation or attribute setting failure. |
| `FDW_UNABLE_TO_CREATE_EXECUTION` | Dynamic query preparation or placeholder mismatch. |
| `FDW_TABLE_NOT_FOUND` | Remote object not found. |
| `FDW_OUT_OF_MEMORY` | Allocation failure. |
| `FDW_SERIALIZATION_FAILURE` | Serialization conflict. |
| `FDW_UNIQUE_VIOLATION` | Unique constraint violation. |
| `FDW_DEADLOCK_DETECTED` | Deadlock detected. |
| `FDW_NOT_NULL_VIOLATION` | Null constraint violation. |
| `FDW_CHECK_VIOLATION` | Check constraint violation. |
| `FDW_FOREIGN_KEY_VIOLATION` | Foreign key constraint violation. |

**Section sources**
- [oracle_fdw.h:220-260](file://oracle_fdw.h#L220-L260)
- [oracle_fdw.c:880-960](file://oracle_fdw.c#L880-L960)
- [oracle_utils.c:716-924](file://oracle_utils.c#L716-L924)

### Logging Mechanisms
Logging uses PostgreSQL’s logging facilities:

- Debug-level messages record connection lifecycle events such as closing all Oracle connections.
- Transaction commit and rollback actions are logged at debug level.
- Savepoint operations are logged at debug level.
- Diagnostic information is exposed through `oracle_diag`, with sensitive environment variables restricted to superusers.

Recommended operational guidance:

- Enable debug logging when diagnosing connection, transaction, or statement lifecycle problems.
- Use `oracle_diag` to inspect client and server versions.
- Restrict diagnostic output containing environment variables to trusted users.

**Section sources**
- [oracle_fdw.c:520-560](file://oracle_fdw.c#L520-L560)
- [oracle_utils.c:780-820](file://oracle_utils.c#L780-L820)
- [oracle_utils.c:880-924](file://oracle_utils.c#L880-L924)

## Dependency Analysis
The main dependency relationships are:

```mermaid
graph LR
    Header["oracle_fdw.h"] --> FDW["oracle_fdw.c"]
    Header --> Utils["oracle_utils.c"]
    FDW --> Utils
    FDW --> PGAPI["PostgreSQL FDW API"]
    Utils --> OCI["Oracle OCI"]
    FDW --> Types["oraType, oraIsoLevel, paramDesc"]
    Utils --> Handles["envEntry, srvEntry, connEntry, oracleSession"]
```

**Diagram sources**
- [oracle_fdw.h:1-317](file://oracle_fdw.h#L1-L317)
- [oracle_fdw.c:1-120](file://oracle_fdw.c#L1-L120)
- [oracle_utils.c:1-50](file://oracle_utils.c#L1-L50)

Coupling observations:

- `oracle_fdw.c` depends on `oracle_fdw.h` for shared structures and exported utilities.
- `oracle_utils.c` contains all OCI-specific code and is isolated from PostgreSQL header conflicts.
- The handle cache introduces global state, which is necessary for performance but requires careful transaction-aware cleanup.
- Public functions reuse the same connection/session infrastructure as foreign table scans, reducing duplication but increasing coupling between query APIs and FDW internals.

**Section sources**
- [oracle_fdw.h:1-317](file://oracle_fdw.h#L1-L317)
- [oracle_fdw.c:1-120](file://oracle_fdw.c#L1-L120)
- [oracle_utils.c:1-50](file://oracle_utils.c#L1-L50)

## Performance Considerations
Performance-oriented design choices include:

- **Handle caching**: Environment, server, and connection handles are reused across queries to avoid repeated OCI initialization.
- **Prefetching**: Both regular scans and dynamic queries support configurable row prefetch.
- **LOB prefetch**: Large object retrieval can be tuned independently.
- **Statement reuse**: Statement handles are tracked per connection to reduce prepare overhead.
- **Selective column pushdown**: The FDW builds remote WHERE clauses and selects only needed columns where possible.
- **Buffer limits**: Dynamic query buffers are bounded to avoid unbounded memory growth.

Tuning knobs visible in the code include:

| Option | Effect |
|---|---|
| `prefetch` | Number of rows fetched per OCI fetch cycle. |
| `lob_prefetch` | Maximum LOB bytes prefetched. |
| `max_long` | Maximum size for LONG/LONGRAW handling. |
| `sample_percent` | Sampling percentage for analyze operations. |
| `isolation_level` | Oracle transaction isolation behavior. |
| `readonly` | Marks a foreign table as read-only. |

Best practices:

- Increase `prefetch` for large sequential scans, but monitor memory usage.
- Tune `lob_prefetch` when working with large CLOB/BLOB columns.
- Use read-only tables where possible to simplify transaction handling.
- Avoid unnecessary DML in read-only PostgreSQL transactions.

**Section sources**
- [oracle_fdw.c:170-220](file://oracle_fdw.c#L170-L220)
- [oracle_utils.c:30-60](file://oracle_utils.c#L30-L60)

## Troubleshooting Guide

### Common Issues and Resolutions

| Symptom | Likely Cause | Recommended Action |
|---|---|---|
| Cannot establish connection | Invalid connect string, authentication failure, or lost network connection. | Verify server, user mapping, credentials, and Oracle client environment. |
| Remote cursor stays open | Statement was not closed after an error. | Ensure `PG_TRY`/`PG_CATCH` paths close statements; check public function error handling. |
| Savepoint rollback fails | Remote transaction was implicitly committed. | Treat missing savepoint as already committed; avoid implicit commits inside critical sections. |
| RAW column becomes ASCII text | Dynamic query defines RAW as string and target is `bytea`. | Add expected bytea prefix or convert remotely. |
| Function with DML raises ORA-14551 | Query context does not allow DML inside SQL. | Use `oracle_call` or `oracle_exec` with anonymous PL/SQL blocks. |
| Parameter array is invalid | Non-one-dimensional array or wrong number of placeholders. | Pass a one-dimensional `text[]` and ensure placeholder count matches. |
| Diagnostic output reveals environment variables | Called with no argument. | Only superusers see sensitive environment variables. |

### Diagnostic Functions

| Function | Use Case |
|---|---|
| `oracle_close_connections` | Close all cached Oracle connections outside a write transaction. |
| `oracle_diag` | Inspect extension, PostgreSQL, Oracle client, and optionally Oracle server versions. |
| `oracle_execute` | Run non-result-returning statements; use cautiously inside transactions. |
| `oracle_query` | Fetch multiple rows with a typed column definition list. |
| `oracle_scalar` | Fetch a single scalar value efficiently. |
| `oracle_call` | Call a remote function with optional DML through PL/SQL. |
| `oracle_exec` | Execute arbitrary PL/SQL blocks with OUT parameters. |

**Section sources**
- [oracle_fdw.c:520-560](file://oracle_fdw.c#L520-L560)
- [oracle_fdw.c:880-1180](file://oracle_fdw.c#L880-L1180)
- [README.oracle_fdw:100-220](file://README.oracle_fdw#L100-L220)

## Conclusion
Oracle FDW implements a layered architecture that cleanly separates PostgreSQL integration, shared type definitions, and OCI-specific logic. Its core strengths are:

- A well-defined FDW callback interface that integrates with PostgreSQL’s planner and executor.
- A hierarchical handle cache using `envEntry`, `srvEntry`, and `connEntry` to minimize OCI overhead.
- A session abstraction via `oracleSession` that keeps FDW code portable across PostgreSQL and Oracle headers.
- A transaction model that maps PostgreSQL subtransactions to Oracle savepoints.
- Comprehensive type mapping, encoding validation, and specialized handling for temporal, binary, geometry, and interval data.
- Security-conscious design around user mappings, explicit grants, parameter binding, and restricted diagnostics.
- Robust error handling and debug logging to support troubleshooting.

For production use, operators should configure isolation levels carefully, tune prefetch settings, restrict execution privileges on public query functions, and monitor OCI connection and statement lifecycle through debug logs and diagnostic functions.