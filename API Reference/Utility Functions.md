# Utility Functions

<cite>
**Referenced Files in This Document**
- [oracle_fdw.h](file://oracle_fdw.h)
- [oracle_utils.c](file://oracle_utils.c)
- [oracle_fdw.c](file://oracle_fdw.c)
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
This document describes the utility functions and internal APIs exposed by Oracle FDW that are relevant to extension developers working with Oracle connections, query execution, data conversion helpers, diagnostics, and administrative operations. It focuses on:

- Connection management through session handles and transaction callbacks.
- Status checking utilities for statement lifecycle and DML tracking.
- Diagnostic and administrative functions such as connection closing, version reporting, and geometry-type introspection.
- Helper APIs for dynamic queries, LOB handling, encoding validation, placeholder checks, and column-type detection.
- Public SQL-level functions that expose monitoring and diagnostic capabilities.
- Version compatibility information derived from the header and public documentation.

The scope is limited to what is defined or declared across the main source files and header; implementation details are summarized at a conceptual level without reproducing source code.

**Section sources**
- [README.oracle_fdw:1-60](file://README.oracle_fdw#L1-L60)

## Project Structure
Oracle FDW splits Oracle-specific code to avoid conflicting PostgreSQL and OCI headers in the same translation unit:

- `oracle_fdw.h` declares shared types, enums, structures, and the external API surface used by both the FDW core and utility layer.
- `oracle_utils.c` implements OCI-backed utilities: connection/session management, query preparation/execution, dynamic query support, LOB handling, diagnostics, and import helpers.
- `oracle_fdw.c` implements the PostgreSQL FDW entry points and SQL-callable functions such as `oracle_close_connections`, `oracle_diag`, `oracle_execute`, `oracle_query`, `oracle_scalar`, `oracle_call`, and `oracle_exec`.

```mermaid
graph TB
    A["oracle_fdw.h<br/>Shared types, enums, and extern declarations"] --> B["oracle_utils.c<br/>OCI-backed utilities"]
    A --> C["oracle_fdw.c<br/>FDW hooks and SQL functions"]
    B --> D["Oracle Client Library (OCI)"]
    C --> E["PostgreSQL FDW Framework"]
```

**Diagram sources**
- [oracle_fdw.h:1-120](file://oracle_fdw.h#L1-L120)
- [oracle_fdw.c:314-322](file://oracle_fdw.c#L314-L322)

**Section sources**
- [oracle_fdw.h:1-120](file://oracle_fdw.h#L1-L120)
- [oracle_fdw.c:314-322](file://oracle_fdw.c#L314-L322)

## Core Components
This section summarizes the public utility API surface declared in the shared header and implemented in the utility module. The functions are grouped by responsibility.

### Connection Management
- `oracleGetSession(connectstring, isolation_level, user, password, nls_lang, timezone, have_nchar, tablename, curlevel)`
  - Purpose: Acquire an `oracleSession` handle from a cache, creating environment/server/session handles when needed.
  - Parameters:
    - `connectstring`: Oracle connect string.
    - `isolation_level`: One of `ORA_TRANS_READ_COMMITTED`, `ORA_TRANS_READ_ONLY`, `ORA_TRANS_SERIALIZABLE`.
    - `user`, `password`: Authentication credentials.
    - `nls_lang`, `timezone`: Oracle client NLS/timezone settings.
    - `have_nchar`: Whether NCHAR support is available.
    - `tablename`: Used for context in diagnostics and error messages.
    - `curlevel`: Current PostgreSQL transaction/subtransaction nesting level.
  - Returns: Heap-allocated `oracleSession *`.

- `oracleCloseStatement(session)`
  - Purpose: Close the statement handle associated with the session.

- `oracleCloseConnections()`
  - Purpose: Close all open Oracle connections in the current PostgreSQL session.
  - SQL exposure: Also exposed as `oracle_close_connections()`.

- `oracleShutdown()`
  - Purpose: Shut down the Oracle client environment and clean up cached state.

- `oracleCancel()`
  - Purpose: Cancel long-running OCI operations where applicable.

- Transaction integration helpers:
  - `oracleSetDmlInTransaction(session)`
    - Marks the current remote transaction as having performed DML.
  - `oracleDmlInTransaction()`
    - Checks whether DML has been executed in the current remote transaction.
  - `oracleEndTransaction(arg, is_commit, silent)`
    - PostgreSQL transaction callback; ends or commits the remote transaction.
  - `oracleEndSubtransaction(arg, nest_level, is_commit)`
    - Subtransaction callback; manages savepoints and rollback boundaries.

**Section sources**
- [oracle_fdw.h:233-286](file://oracle_fdw.h#L233-L286)
- [oracle_utils.c:110-120](file://oracle_utils.c#L110-L120)
- [oracle_utils.c:721-740](file://oracle_utils.c#L721-L740)
- [oracle_fdw.c:316-322](file://oracle_fdw.c#L316-L322)

### Status Checking Utilities
- `oracleIsStatementOpen(session)`
  - Purpose: Check whether a statement handle remains open for the session.
  - Returns: Nonzero if open, zero otherwise.

These utilities allow callers to detect resource lifecycle state before issuing further OCI calls.

**Section sources**
- [oracle_fdw.h:258-262](file://oracle_fdw.h#L258-L262)

### Query Preparation, Execution, and Fetching
- `oraclePrepareQuery(session, query, oraTable, prefetch, lob_prefetch)`
  - Purpose: Prepare a regular foreign scan query with column metadata.
- `oracleExecuteQuery(session, oraTable, paramList, prefetch)`
  - Purpose: Execute a prepared query with optional parameter binding.
  - Returns: Number of rows affected or available depending on context.
- `oracleFetchNext(session, prefetch)`
  - Purpose: Fetch the next row batch according to prefetch configuration.
  - Returns: Number of rows fetched in the current call.

These functions coordinate with `oraTable` and `paramDesc` structures to map Oracle columns and bind parameters into PostgreSQL execution.

**Section sources**
- [oracle_fdw.h:262-271](file://oracle_fdw.h#L262-L271)

### Dynamic Query API
Dynamic queries provide a flexible way to execute ad hoc statements and retrieve results without full table metadata upfront.

- `oraclePrepareDynamic(session, query, nparams, params, prefetch, define_cols)`
  - Purpose: Prepare a dynamic query with bind parameters and result-column definition control.
  - Returns: `dynState *` representing prepared state.
- `oracleStartDynamic(session, state)`
  - Purpose: Start execution of the prepared dynamic query.
- `oracleFetchDynamic(session, state, values)`
  - Purpose: Fetch one row into the provided array of value strings.
  - Returns: Nonzero while more rows exist.
- `oracleCloseDynamic(session, state)`
  - Purpose: Release dynamic query resources.
- Type-helpers for dynamic results:
  - `oracleColIsRaw(state, col)`
  - `oracleColIsIntervalDS(state, col)`
  - `oracleColIsNumberOrFloat(state, col)`

These helpers enable safe casting and formatting decisions for RAW, interval day-to-second, and numeric/float-like columns.

**Section sources**
- [oracle_fdw.h:271-286](file://oracle_fdw.h#L271-L286)

### PL/SQL Block Execution
- `oraclePrepareBlock(session, block, nargs, args, nbinds, call)`
  - Purpose: Prepare an anonymous PL/SQL block with input/output binds.
- `oracleExecuteBlock(session, call)`
  - Purpose: Execute the prepared block and return output as text.
- `oracleFreeBlock(session, call)`
  - Purpose: Free allocated block buffers.

These functions encapsulate OCI bind/callback patterns for PL/SQL invocation.

**Section sources**
- [oracle_fdw.h:271-286](file://oracle_fdw.h#L271-L286)

### Data Conversion and Validation Helpers
- `oracleVerifyEncoding(value, len)`
  - Purpose: Validate that a byte sequence is valid under the expected Oracle encoding.
- `oracleGetLob(session, locptr, type, value, value_len)`
  - Purpose: Read LOB data referenced by a locator into a caller-owned buffer.
- Geometry helpers:
  - `oracleGetGeometryType(session)`
    - Returns a pointer to the Oracle GEOMETRY type descriptor for later use.
  - Additional geometry conversion functions are declared elsewhere and are part of the GIS integration layer.

These helpers abstract Oracle-specific conversions and memory ownership rules for large objects.

**Section sources**
- [oracle_fdw.h:271-286](file://oracle_fdw.h#L271-L286)

### Diagnostics and Administrative Functions
- `oracleClientVersion(major, minor, update, patch, port_patch)`
  - Purpose: Retrieve the Oracle client library version components.
- `oracleServerVersion(session, major, minor, update, patch, port_patch)`
  - Purpose: Retrieve the connected Oracle server version via the session.
- `oracleExplain(session, query, nrows, plan)`
  - Purpose: Obtain the Oracle EXPLAIN plan for a query and return it as an array of lines.
- SQL-level diagnostics:
  - `oracle_close_connections()` closes all open Oracle connections in the session.
  - `oracle_diag(name)` returns versions and environment details; optionally includes server version when a server name is provided.

These functions are useful for debugging, deployment verification, and performance profiling.

**Section sources**
- [oracle_fdw.h:271-286](file://oracle_fdw.h#L271-L286)
- [README.oracle_fdw:60-120](file://README.oracle_fdw#L60-L120)

### Placeholder and Parameter Handling
- `oracleCheckPlaceholders(query, base, maxnum, p_style, nocc)`
  - Purpose: Validate and count placeholders in a query using a specified placeholder style.
  - Parameters:
    - `query`: Query text to validate.
    - `base`: Starting index for placeholder numbering.
    - `maxnum`: Maximum allowed placeholder number.
    - `p_style`: Placeholder syntax identifier.
    - `nocc`: Output pointer receiving occurrence count.
  - Returns: Status indicating validity and count of placeholders found.

This function supports safe generation and validation of bind-parameterized statements.

**Section sources**
- [oracle_fdw.h:271-286](file://oracle_fdw.h#L271-L286)

### Import and Metadata Helpers
- `oracleDescribe(session, dblink, schema, table, pgname, max_long, has_geometry)`
  - Purpose: Describe an Oracle table and populate column metadata for FDW usage.
- `oracleGetImportColumn(session, dblink, schema, limit_to, tabname, colname, type, charlen, typeprec, typescale, nullable, key, skip_tables, skip_views, skip_matviews)`
  - Purpose: Iterate over importable columns, filtering tables/views/matviews as requested.
  - Returns: Status indicating success or failure.

These functions support metadata discovery and migration workflows.

**Section sources**
- [oracle_fdw.h:271-286](file://oracle_fdw.h#L271-L286)

### Memory and Error Utilities
- Allocation wrappers:
  - `oracleAlloc(size)`
  - `oracleRealloc(p, size)`
  - `oracleFree(p)`
- Error helpers:
  - `oracleError_d`, `oracleError_sd`, `oracleError_ssdh`, `oracleError_ih`, `oracleError_ii`, `oracleError_i`, `oracleError`
- Debugging:
  - `oracleDebug2(message)`

These utilities standardize memory allocation and error reporting across the extension.

**Section sources**
- [oracle_fdw.h:286-317](file://oracle_fdw.h#L286-L317)

## Architecture Overview
The utility layer sits between PostgreSQL’s FDW framework and the Oracle Client Interface (OCI). The session object (`oracleSession`) encapsulates environment, server, and connection handles, along with per-query state such as prefetch counts and fetch position.

```mermaid
sequenceDiagram
    participant PG as "PostgreSQL"
    participant FDW as "oracle_fdw.c"
    participant UTIL as "oracle_utils.c"
    participant OCI as "Oracle Client Library"

    PG->>FDW: Call oracle_get_session()
    FDW->>UTIL: oracleGetSession(...)
    UTIL->>OCI: Create env/server/session handles
    UTIL-->>FDW: Return oracleSession *
    FDW->>UTIL: oraclePrepareQuery(...)
    UTIL->>OCI: Prepare statement
    FDW->>UTIL: oracleExecuteQuery(...)
    UTIL->>OCI: Execute statement
    loop Fetch rows
      FDW->>UTIL: oracleFetchNext(...)
      UTIL->>OCI: Fetch row batch
      UTIL-->>FDW: Row data
    end
    FDW->>UTIL: oracleCloseStatement(...)
    UTIL->>OCI: Free statement handle
```

**Diagram sources**
- [oracle_fdw.h:233-286](file://oracle_fdw.h#L233-L286)
- [oracle_utils.c:110-120](file://oracle_utils.c#L110-L120)

## Detailed Component Analysis

### Connection Lifecycle and Transaction Integration
The connection lifecycle is managed through session caching and transaction callbacks. On first access, the utility creates Oracle environment and server handles, then looks up or creates a session bound to a specific user and connect string. Isolation levels are translated to OCI transaction modes.

```mermaid
flowchart TD
    Start(["Acquire Session"]) --> CheckCache["Search cached environment/server/session"]
    CheckCache --> Found{"Found?"}
    Found -->|Yes| UseSession["Reuse existing oracleSession"]
    Found -->|No| CreateEnv["Create OCIEnv and OCIError"]
    CreateEnv --> SetOracleEnv["Configure NLS and timezone"]
    SetOracleEnv --> CreateServer["Create OCIServer"]
    CreateServer --> CreateSession["Create OCISession"]
    CreateSession --> CacheEntry["Add to envlist/srvlist/connlist"]
    CacheEntry --> UseSession
    UseSession --> ApplyIsolation["Apply transaction isolation level"]
    ApplyIsolation --> End(["Return oracleSession"])
```

**Diagram sources**
- [oracle_utils.c:110-120](file://oracle_utils.c#L110-L120)

Key behaviors:
- Environment and server handles are cached per NLS and connect string to reduce overhead.
- Transaction callbacks ensure remote transactions mirror PostgreSQL commit/rollback semantics.
- DML tracking allows enforcing read-only constraints and detecting implicit commits caused by DDL.

**Section sources**
- [oracle_utils.c:110-120](file://oracle_utils.c#L110-L120)
- [oracle_fdw.h:233-286](file://oracle_fdw.h#L233-L286)

### Dynamic Query Processing Flow
Dynamic queries prepare a statement once and then fetch rows iteratively. Column metadata and buffer sizes are maintained in `dynState`, and helper predicates determine how to format or convert returned values.

```mermaid
flowchart TD
    DPStart["oraclePrepareDynamic(...)"] --> DynState["Allocate dynState"]
    DynState --> DefineCols["Define columns and buffers"]
    DefineCols --> ExecStart["oracleStartDynamic(...)"]
    ExecStart --> Loop{"More rows?"}
    Loop -->|Yes| FetchRow["oracleFetchDynamic(...)"]
    FetchRow --> Convert["Use oracleColIs* helpers"]
    Convert --> NextRow["Return values[]"]
    NextRow --> Loop
    Loop -->|No| Cleanup["oracleCloseDynamic(...)"]
    Cleanup --> DPEnd(["Done"])
```

**Diagram sources**
- [oracle_fdw.h:271-286](file://oracle_fdw.h#L271-L286)

**Section sources**
- [oracle_fdw.h:271-286](file://oracle_fdw.h#L271-L286)

### PL/SQL Block Execution Flow
Anonymous PL/SQL blocks are prepared with input and output bind variables. The utility manages indicator and length arrays outside the stack to avoid undefined behavior during OCI callbacks.

```mermaid
sequenceDiagram
    participant Caller as "Caller"
    participant Util as "oracle_utils.c"
    participant OCI as "Oracle Client Library"

    Caller->>Util: oraclePrepareBlock(block, args, nbinds, call)
    Util->>OCI: Allocate bind handles and buffers
    Caller->>Util: oracleExecuteBlock(call)
    Util->>OCI: Execute block with binds
    OCI-->>Util: Output bind value
    Util-->>Caller: Text output
    Caller->>Util: oracleFreeBlock(call)
    Util->>OCI: Free bind handles and buffers
```

**Diagram sources**
- [oracle_fdw.h:271-286](file://oracle_fdw.h#L271-L286)

**Section sources**
- [oracle_fdw.h:271-286](file://oracle_fdw.h#L271-L286)

### SQL-Level Diagnostic Functions
The following SQL functions are exposed by the extension:

| Function | Signature Summary | Parameters | Return Value | Usage Notes |
|---|---|---|---|---|
| `oracle_close_connections` | `oracle_close_connections()` | None | `void` | Closes all open Oracle connections in the current PostgreSQL session. Useful after long-running maintenance tasks. |
| `oracle_diag` | `oracle_diag(name DEFAULT NULL)` | Optional foreign server name | `text` | Reports extension version, PostgreSQL server version, and Oracle client version. With no argument or NULL, also prints relevant environment variables. With a server name, adds the Oracle server version. |
| `oracle_execute` | `oracle_execute(server, stmt)` | Server name, SQL statement | `void` | Executes non-result-returning statements remotely (typically DDL). Avoid inside multi-statement transactions due to implicit commits in Oracle. |
| `oracle_query` | `oracle_query(server, stmt, params DEFAULT NULL)` | Server name, query, optional parameter array | `SETOF record` | Executes a remote query returning multiple rows/columns; caller must declare result columns. |
| `oracle_scalar` | `oracle_scalar(server, stmt, params DEFAULT NULL)` | Server name, query, optional parameter array | `text` | Executes a remote query returning a single value; returns the first column of the first row as text. |
| `oracle_call` | `oracle_call(server, func, VARIADIC args DEFAULT NULL)` | Server name, function name, arguments | `text` | Calls remote functions or procedures that may modify data. |
| `oracle_exec` | `oracle_exec(server, block, VARIADIC args DEFAULT NULL)` | Server name, PL/SQL block, arguments | `text` | Executes arbitrary PL/SQL blocks. |

These functions are documented in the project README and registered in the FDW core.

**Section sources**
- [README.oracle_fdw:60-180](file://README.oracle_fdw#L60-L180)
- [oracle_fdw.c:314-322](file://oracle_fdw.c#L314-L322)

## Dependency Analysis
The utility API depends on:

- Shared header definitions for types and enums:
  - `oraIsoLevel`, `oraType`, `oraBindType`, `oracleSession`, `dynState`, `oraBlock`, `ora_geometry`, and related structures.
- PostgreSQL FDW framework:
  - Callbacks and error contexts integrated in `oracle_fdw.c`.
- Oracle Client Interface:
  - OCI handles and functions invoked within `oracle_utils.c`.

```mermaid
graph LR
    H["oracle_fdw.h"] --> U["oracle_utils.c"]
    H --> F["oracle_fdw.c"]
    U --> O["Oracle Client Library (OCI)"]
    F --> P["PostgreSQL FDW Framework"]
```

**Diagram sources**
- [oracle_fdw.h:233-317](file://oracle_fdw.h#L233-L317)
- [oracle_utils.c:1-120](file://oracle_utils.c#L1-L120)
- [oracle_fdw.c:314-322](file://oracle_fdw.c#L314-L322)

**Section sources**
- [oracle_fdw.h:233-317](file://oracle_fdw.h#L233-L317)

## Performance Considerations
- Prefetch tuning:
  - `prefetch` and `lob_prefetch` parameters influence memory usage and round-trips. Larger prefetch reduces OCI calls but increases memory consumption.
- Buffer limits:
  - Dynamic query implementations enforce maximum buffer sizes to prevent excessive memory growth.
- Statement lifecycle:
  - Always close statements via `oracleCloseStatement` and dynamic states via `oracleCloseDynamic` to release OCI resources promptly.
- Connection reuse:
  - Session caching minimizes repeated environment and server handle creation.

Recommendations:
- Choose conservative prefetch sizes for large LOBs.
- Avoid holding sessions open longer than necessary.
- Use `oracle_close_connections()` after intensive batch operations.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common operational issues and how the utilities help diagnose them:

- Stale or leaked OCI handles:
  - Use `oracle_is_statement_open`-equivalent status checks and explicitly close statements.
  - Call `oracle_close_connections()` to reset session state.
- Encoding errors:
  - Validate input strings with `oracleVerifyEncoding` before passing to Oracle.
- Large LOB reads failing:
  - Ensure correct use of `oracleGetLob` and appropriate buffer sizing.
- Version mismatches:
  - Compare `oracleClientVersion` and `oracleServerVersion` outputs against expected deployments.
- Unexpected DML behavior:
  - Track DML with `oracleSetDmlInTransaction` and check with `oracleDmlInTransaction`.

Administrative actions:
- Run `oracle_diag()` to collect environment and version information.
- Review EXPLAIN plans with `oracleExplain` to understand remote query execution characteristics.

**Section sources**
- [oracle_fdw.h:258-286](file://oracle_fdw.h#L258-L286)
- [README.oracle_fdw:60-120](file://README.oracle_fdw#L60-L120)

## Conclusion
Oracle FDW exposes a robust set of utility functions for managing Oracle connections, executing queries, handling LOBs and geometry data, validating encodings, and diagnosing system state. Extension developers should prefer the documented session and query APIs, carefully manage resource lifecycles, and leverage diagnostic functions to monitor performance and compatibility. For SQL-level operations, use the provided functions to execute remote queries and PL/SQL safely, and consult the README for behavioral expectations and limitations.

[No sources needed since this section summarizes without analyzing specific files]