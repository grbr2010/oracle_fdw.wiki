# Coding Standards and Conventions

<cite>
**Referenced Files in This Document**
- [oracle_fdw.c](file://oracle_fdw.c)
- [oracle_utils.c](file://oracle_utils.c)
- [oracle_gis.c](file://oracle_gis.c)
- [oracle_fdw.h](file://oracle_fdw.h)
- [README.oracle_fdw](file://README.oracle_fdw)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Project Structure](#project-structure)
3. [Core Components](#core-components)
4. [Architecture Overview](#architecture-overview)
5. [Detailed Component Analysis](#detailed-component-analysis)
6. [C Code Style Guidelines](#c-code-style-guidelines)
7. [Naming Conventions](#naming-conventions)
8. [Parameter Ordering and Return Value Patterns](#parameter-ordering-and-return-value-patterns)
9. [Error Handling and Propagation](#error-handling-and-propagation)
10. [Memory Management Practices](#memory-management-practices)
11. [Module Responsibilities](#module-responsibilities)
12. [Extending Functionality Safely](#extending-functionality-safely)
13. [Oracle Type Conversion Standards](#oracle-type-conversion-standards)
14. [Performance Considerations](#performance-considerations)
15. [Troubleshooting Guide](#troubleshooting-guide)
16. [Conclusion](#conclusion)

## Introduction

This document defines the coding standards, architectural conventions, and internal organization rules for contributors working on Oracle FDW. It is intended to help maintain consistency across `oracle_fdw.c`, `oracle_utils.c`, `oracle_gis.c`, and the shared header `oracle_fdw.h`.

The project is a PostgreSQL extension that implements an Oracle Foreign Data Wrapper. The fork adds functions for executing remote Oracle queries and PL/SQL while preserving the upstream FDW behavior for foreign tables, pushdown, EXPLAIN support, and type conversion.

The codebase follows these broad principles:

- Keep PostgreSQL-specific logic in `oracle_fdw.c`.
- Keep OCI-specific logic in `oracle_utils.c` and `oracle_gis.c`.
- Share only stable data structures and function declarations through `oracle_fdw.h`.
- Avoid including PostgreSQL and Oracle headers together in the same translation unit when possible.
- Use explicit error codes rather than ad hoc integer return values.
- Cache expensive Oracle handles at environment, server, and connection levels.
- Treat LOB locators as long-lived resources attached to statements.
- Make backward compatibility with existing options, SQL functions, and catalog metadata a first-class concern.

**Section sources**
- [README.oracle_fdw:1-60](file://README.oracle_fdw#L1-L60)
- [oracle_fdw.h:1-20](file://oracle_fdw.h#L1-L20)

## Project Structure

The repository contains four main C source files plus a shared header:

| File | Responsibility |
|---|---|
| `oracle_fdw.c` | PostgreSQL FDW API implementation, query planning, deparse, option validation, DML planning, callback registration, and public SQL functions exposed by the extension. |
| `oracle_utils.c` | Oracle Client Interface (OCI) utilities, session caching, statement lifecycle, LOB handling, dynamic query execution, transaction callbacks, and Oracle version diagnostics. |
| `oracle_gis.c` | Conversion between Oracle `SDO_GEOMETRY` and PostGIS EWKB, SRID mapping, geometry unpacking, and binary buffer construction. |
| `oracle_fdw.h` | Shared types, enums, cached handle structures, column/table descriptions, parameter descriptors, error codes, and external function declarations. |

```mermaid
graph TB
    PG["PostgreSQL Server<br/>FDW API"] --> ORA_FDW["oracle_fdw.c<br/>FDW Implementation"]
    ORA_FDW --> ORA_UTILS["oracle_utils.c<br/>OCI Utilities"]
    ORA_FDW --> ORA_GIS["oracle_gis.c<br/>Spatial Conversion"]
    ORA_UTILS --> OCI["Oracle OCI"]
    ORA_GIS --> OCI
    ORA_FDW --> ORA_HEADER["oracle_fdw.h<br/>Shared Types and Declarations"]
    ORA_UTILS --> ORA_HEADER
    ORA_GIS --> ORA_HEADER
```

**Diagram sources**
- [oracle_fdw.c:300-420](file://oracle_fdw.c#L300-L420)
- [oracle_utils.c:80-120](file://oracle_utils.c#L80-L120)
- [oracle_gis.c:1-50](file://oracle_gis.c#L1-L50)
- [oracle_fdw.h:25-120](file://oracle_fdw.h#L25-L120)

**Section sources**
- [oracle_fdw.c:1-60](file://oracle_fdw.c#L1-L60)
- [oracle_utils.c:1-40](file://oracle_utils.c#L1-L40)
- [oracle_gis.c:1-40](file://oracle_gis.c#L1-L40)
- [oracle_fdw.h:1-20](file://oracle_fdw.h#L1-L20)

## Core Components

### FDW Core (`oracle_fdw.c`)

`oracle_fdw.c` is the primary integration point with PostgreSQL. Its responsibilities include:

- Defining valid FDW, server, user mapping, table, and attribute options.
- Implementing the FDW handler and validator.
- Planning foreign scans, join paths, and DML operations.
- Deparsing PostgreSQL expressions into Oracle SQL.
- Converting PostgreSQL tuples into Oracle bind parameters.
- Managing subtransaction and exit callbacks.
- Exposing extension functions such as `oracle_query`, `oracle_scalar`, `oracle_call`, and `oracle_exec`.
- Maintaining per-planning/per-execution state through `OracleFdwState`.

Key patterns visible in the file:

- Option names are defined as uppercase macros prefixed with `OPT_`.
- Public entry points use `PGDLLEXPORT Datum` and `PG_FUNCTION_ARGS`.
- Internal planner and executor helpers are declared `static void`.
- State is serialized between planning and execution phases.
- PostgreSQL version differences are handled with preprocessor guards around feature availability.

**Section sources**
- [oracle_fdw.c:160-220](file://oracle_fdw.c#L160-L220)
- [oracle_fdw.c:300-420](file://oracle_fdw.c#L300-L420)
- [oracle_fdw.c:447-520](file://oracle_fdw.c#L447-L520)

### OCI Utilities (`oracle_utils.c`)

`oracle_utils.c` owns all direct interactions with Oracle’s C interface. Its responsibilities include:

- Creating and caching Oracle environments, server handles, and user sessions.
- Managing statement handles and LOB locator lists.
- Preparing and executing queries, calls, and anonymous PL/SQL blocks.
- Supporting dynamic result sets through `dynState`.
- Tracking whether a remote transaction has performed DML.
- Providing version inspection for client and server.
- Normalizing NULL indicators, lengths, and buffers for fetched columns.

Important design elements:

- Handle caches are linked lists rooted in static variables: `envlist`, statement entries, and LOB locator entries.
- OCI errors are centralized through `checkerr`, which captures messages into a module-level buffer.
- Session acquisition supports isolation level mapping and NLS/timezone setup.
- Large object access uses chunked reading constants such as `LOB_CHUNK_SIZE`.

**Section sources**
- [oracle_utils.c:1-120](file://oracle_utils.c#L1-L120)
- [oracle_utils.c:120-280](file://oracle_utils.c#L120-L280)
- [oracle_utils.c:721-760](file://oracle_utils.c#L721-L760)

### Spatial Support (`oracle_gis.c`)

`oracle_gis.c` converts between Oracle SDO geometry and PostGIS EWKB. Its responsibilities include:

- Parsing Oracle geometry type codes.
- Mapping SRIDs between Oracle and EPSG identifiers.
- Unpacking element info and ordinate arrays.
- Writing binary EWKB streams.
- Allocating and freeing `ora_geometry` objects.
- Loading an optional SRID map file from the extension share directory.

Design notes:

- Geometry parsing is layered: high-level helpers call lower-level `ewkb*Len` and `ewkb*Fill` routines.
- Numeric conversions between Oracle `OCINumber` and C types go through helper macros that wrap `checkerr`.
- The SRID map is loaded once and reused; missing files are treated as empty maps rather than fatal errors.

**Section sources**
- [oracle_gis.c:1-60](file://oracle_gis.c#L1-L60)
- [oracle_gis.c:120-200](file://oracle_gis.c#L120-L200)
- [oracle_gis.c:200-240](file://oracle_gis.c#L200-L240)

### Shared Header (`oracle_fdw.h`)

`oracle_fdw.h` is the contract between modules. It defines:

- Portable Oracle numeric types as `ora_sb2`, `ora_ub2`, and `ora_sb4`.
- Cached handle hierarchy: `envEntry`, `srvEntry`, `connEntry`.
- A lightweight `oracleSession` wrapper used by both FDW and utility code.
- Dynamic query state `dynState`.
- Anonymous PL/SQL block buffers `oraBlock`.
- Oracle-to-PostgreSQL column and table metadata.
- Parameter descriptors for DML and dynamic execution.
- Error category enum `oraError`.
- Geometry wrapper `ora_geometry`.
- Transaction isolation level enum `oraIsoLevel`.
- External function declarations grouped by source file.

The header explicitly documents why it exists: PostgreSQL and Oracle headers cannot be included together in every translation unit.

**Section sources**
- [oracle_fdw.h:1-20](file://oracle_fdw.h#L1-L20)
- [oracle_fdw.h:25-120](file://oracle_fdw.h#L25-L120)
- [oracle_fdw.h:160-230](file://oracle_fdw.h#L160-L230)
- [oracle_fdw.h:230-317](file://oracle_fdw.h#L230-L317)

## Architecture Overview

The runtime architecture separates PostgreSQL-facing logic from Oracle-facing logic.

```mermaid
sequenceDiagram
    participant Planner as "PostgreSQL Planner"
    participant Fdw as "oracle_fdw.c"
    participant Utils as "oracle_utils.c"
    participant Cache as "Handle Cache"
    participant Oracle as "Oracle Server"

    Planner->>Fdw: "Plan foreign scan or DML"
    Fdw->>Utils: "oracleGetSession(...)"
    Utils->>Cache: "Lookup env/server/connection"
    alt "Cache miss"
        Utils->>Oracle: "Create environment and session"
        Utils->>Cache: "Insert new handles"
    end
    Fdw->>Utils: "Prepare and execute query"
    Utils->>Oracle: "Bind parameters and run statement"
    Oracle-->>Utils: "Result rows"
    Utils-->>Fdw: "Fetched values and null indicators"
    Fdw-->>Planner: "Converted PostgreSQL tuple"
```

**Diagram sources**
- [oracle_fdw.c:300-420](file://oracle_fdw.c#L300-L420)
- [oracle_utils.c:120-280](file://oracle_utils.c#L120-L280)
- [oracle_fdw.h:25-120](file://oracle_fdw.h#L25-L120)

The handle cache is organized in three layers:

1. **Environment layer**: one per NLS language and timezone combination.
2. **Server layer**: one per connect string inside an environment.
3. **Connection layer**: one per user/session, multiplexed over a server connection.

This reduces repeated Oracle initialization costs while keeping configuration scoped correctly.

**Section sources**
- [oracle_utils.c:120-280](file://oracle_utils.c#L120-L280)
- [oracle_fdw.h:25-80](file://oracle_fdw.h#L25-L80)

## Detailed Component Analysis

### Handle Caching Strategy

The caching strategy is central to performance and correctness. Handles are stored in linked lists, and lookup proceeds by comparing configuration strings.

```mermaid
flowchart TD
    Start["Request oracleGetSession(...)"] --> Normalize["Normalize null inputs to empty strings"]
    Normalize --> FindEnv["Find matching envEntry by nls_lang"]
    FindEnv --> EnvFound{"Environment found?"}
    EnvFound -->|No| CreateEnv["Create OCIEnv and OCIError"]
    CreateEnv --> StoreEnv["Store envEntry in envlist"]
    EnvFound -->|Yes| FindSrv["Find srvEntry by connectstring"]
    StoreEnv --> FindSrv
    FindSrv --> SrvFound{"Server found?"}
    SrvFound -->|No| Connect["Connect to Oracle server"]
    Connect --> StoreSrv["Store srvEntry"]
    SrvFound -->|Yes| CheckConn["Check live connection"]
    StoreSrv --> CheckConn
    CheckConn --> BuildSession["Build oracleSession wrapper"]
    BuildSession --> End["Return session"]
```

**Diagram sources**
- [oracle_utils.c:120-280](file://oracle_utils.c#L120-L280)
- [oracle_fdw.h:25-80](file://oracle_fdw.h#L25-L80)

Guidelines derived from this pattern:

- Never create an OCI environment unless required by the current NLS and timezone combination.
- Always compare configuration strings before assuming a cached handle is usable.
- Keep OCI handle ownership clear: environment, server, session, statement, and LOB locators have different lifetimes.
- Do not assume a cached server handle is still connected; test it before reuse.
- Attach LOB locators to statements so they survive until statement release.

**Section sources**
- [oracle_utils.c:120-280](file://oracle_utils.c#L120-L280)

### Statement and LOB Lifecycle

Statement handles are registered with their owning connection and can own LOB locators. When a statement is closed, its LOB list must be freed.

```mermaid
stateDiagram-v2
    [*] --> Prepared
    Prepared --> Executing : "execute"
    Executing --> Fetching : "fetch rows"
    Fetching --> Fetching : "more rows"
    Fetching --> Complete : "no more rows"
    Executing --> Complete : "error or completion"
    Complete --> Closed : "close"
    Fetching --> Closed : "close"
    Executing --> Closed : "close"
    Prepared --> Closed : "close"
```

**Diagram sources**
- [oracle_utils.c:80-120](file://oracle_utils.c#L80-L120)

Contributors should follow these rules:

- Register statements when created.
- Close statements explicitly when no longer needed.
- Free LOB locators associated with a statement during cleanup.
- Do not store raw OCI pointers in long-lived PostgreSQL memory contexts without accounting for lifecycle.
- Use the provided wrapper functions such as `oracleCloseStatement` instead of releasing handles directly whenever possible.

**Section sources**
- [oracle_utils.c:80-120](file://oracle_utils.c#L80-L120)

### DML Transaction Tracking

DML tracking is important because Oracle implicit commits and multi-statement transactions can interact badly with FDW assumptions. The connection structure includes fields for transaction nesting and whether DML has occurred in the current remote transaction.

```mermaid
flowchart TD
    Start["Begin remote operation"] --> CheckDml["Has DML occurred?"]
    CheckDml -->|No| ReadOp["Read-only path"]
    CheckDml -->|Yes| CommitPath["Commit or rollback path"]
    ReadOp --> End["Continue"]
    CommitPath --> EnsureCommit["Ensure proper commit/rollback semantics"]
    EnsureCommit --> End
```

**Diagram sources**
- [oracle_fdw.h:32-44](file://oracle_fdw.h#L32-L44)
- [oracle_fdw.h:230-317](file://oracle_fdw.h#L230-L317)

Practical implications:

- Mark connections as having performed DML when executing inserts, updates, deletes, or PL/SQL blocks that modify data.
- Honor read-only flags where configured.
- Avoid issuing DDL through the normal FDW query path unless explicitly supported by a public API.
- Use the documented `oracle_execute` function for DDL and non-result statements, with awareness that Oracle may issue implicit commits.

**Section sources**
- [oracle_fdw.h:32-44](file://oracle_fdw.h#L32-L44)
- [README.oracle_fdw:100-160](file://README.oracle_fdw#L100-L160)

### Dynamic Query Execution

Dynamic queries use `oraclePrepareDynamic`, `oracleStartDynamic`, `oracleFetchDynamic`, and `oracleCloseDynamic`. They are designed for cases where column metadata is not known ahead of time.

```mermaid
sequenceDiagram
    participant Caller as "Caller"
    participant Fdw as "oracle_fdw.c"
    participant Utils as "oracle_utils.c"
    participant Dyn as "dynState"

    Caller->>Fdw: "Prepare dynamic query"
    Fdw->>Utils: "oraclePrepareDynamic(query, params, prefetch, define_cols)"
    Utils->>Dyn: "Allocate dynState and result buffers"
    Dyn-->>Utils: "Ready state"
    Utils-->>Fdw: "Return dynState"
    Fdw->>Utils: "oracleStartDynamic(session, state)"
    loop For each row
        Fdw->>Utils: "oracleFetchDynamic(state, values)"
        Utils-->>Fdw: "Next row or completion"
    end
    Fdw->>Utils: "oracleCloseDynamic(session, state)"
```

**Diagram sources**
- [oracle_fdw.h:82-120](file://oracle_fdw.h#L82-L120)
- [oracle_fdw.h:230-317](file://oracle_fdw.h#L230-L317)

Guidelines:

- Always pair prepare/start/close operations.
- Respect the prefetch limit; large result sets should not allocate unbounded buffers.
- Use the dynamic column inspection helpers such as `oracleColIsRaw`, `oracleColIsIntervalDS`, and `oracleColIsNumberOrFloat` before interpreting raw bytes.
- Pass parameters as strings bound through the dynamic API; do not embed them unsafely into SQL text.

**Section sources**
- [oracle_fdw.h:82-120](file://oracle_fdw.h#L82-L120)
- [oracle_fdw.h:230-317](file://oracle_fdw.h#L230-L317)

### Public SQL Functions

The extension exposes several public functions for remote execution:

| Function | Purpose |
|---|---|
| `oracle_close_connections()` | Close cached Oracle connections in the current session. |
| `oracle_diag()` | Return diagnostic information about the extension, PostgreSQL, and Oracle client/server versions. |
| `oracle_execute()` | Execute a statement that does not return rows. |
| `oracle_query()` | Execute a query returning a set of rows. |
| `oracle_scalar()` | Execute a query returning a single text value. |
| `oracle_call()` | Call remote procedures or packages that modify data. |
| `oracle_exec()` | Execute arbitrary statements through the extension API. |

These functions are implemented in `oracle_fdw.c` and documented in the README.

**Section sources**
- [oracle_fdw.c:300-320](file://oracle_fdw.c#L300-L320)
- [README.oracle_fdw:100-200](file://README.oracle_fdw#L100-L200)

## C Code Style Guidelines

### Indentation

The codebase uses tabs for indentation. This is visible throughout the header and source files. Contributors should:

- Use tab indentation consistently.
- Avoid mixing spaces and tabs.
- Align continuation lines under the opening parenthesis or with a second tab stop, depending on context.

Examples of consistent style appear in:

- Option macro definitions.
- Struct field layouts.
- Function definitions and control flow.

**Section sources**
- [oracle_fdw.c:160-220](file://oracle_fdw.c#L160-L220)
- [oracle_fdw.h:25-120](file://oracle_fdw.h#L25-L120)

### File Headers

Each major file begins with a comment describing its purpose:

- `oracle_fdw.c`: PostgreSQL-related FDW functions.
- `oracle_utils.c`: OCI routines.
- `oracle_gis.c`: Oracle SDO_GEOMETRY to PostGIS EWKB conversion.
- `oracle_fdw.h`: Shared definitions required because PostgreSQL and Oracle headers cannot be included together everywhere.

New files should follow this convention with a concise top-of-file description.

**Section sources**
- [oracle_fdw.c:1-10](file://oracle_fdw.c#L1-L10)
- [oracle_utils.c:1-10](file://oracle_utils.c#L1-L10)
- [oracle_gis.c:1-10](file://oracle_gis.c#L1-L10)
- [oracle_fdw.h:1-15](file://oracle_fdw.h#L1-L15)

### Comments

Comments are written in English and describe intent rather than restating obvious code. They commonly explain:

- Why a particular Oracle or PostgreSQL behavior matters.
- Why a function is called at a specific point.
- Why a resource must be allocated outside a short-lived stack frame.
- What a constant represents.

Use block comments for section headings and inline comments for non-obvious decisions.

**Section sources**
- [oracle_utils.c:40-80](file://oracle_utils.c#L40-L80)
- [oracle_gis.c:10-30](file://oracle_gis.c#L10-L30)

### Includes

Includes are grouped logically:

1. PostgreSQL headers.
2. Standard C headers.
3. Oracle OCI headers where appropriate.
4. Local project headers.

Version-dependent includes are guarded with `PG_VERSION_NUM` checks. New features requiring newer PostgreSQL APIs should continue this pattern.

**Section sources**
- [oracle_fdw.c:1-120](file://oracle_fdw.c#L1-L120)

### Line Length and Formatting

Long logical units are split across multiple lines, especially for function prototypes, struct definitions, and complex macros. Macros that span multiple lines use backslash continuation and are indented clearly.

**Section sources**
- [oracle_fdw.c:180-220](file://oracle_fdw.c#L180-L220)
- [oracle_gis.c:40-80](file://oracle_gis.c#L40-L80)

## Naming Conventions

### Functions

Public functions exported to PostgreSQL use lowercase `oracle_` prefixes:

- `oracle_fdw_handler`
- `oracle_fdw_validator`
- `oracle_close_connections`
- `oracle_diag`
- `oracle_execute`
- `oracle_query`
- `oracle_scalar`
- `oracle_call`
- `oracle_exec`

Internal OCI helpers use lowercase names and are usually `static`:

- `getServerVersion`
- `setOracleEnvironment`
- `checkerr`
- `copyOraText`
- `closeSession`
- `disconnectServer`
- `removeEnvironment`
- `registerStmt`
- `allocLobLocator`
- `freeStmt`

Geometry helpers use descriptive verbs:

- `doubleFill`
- `unsignedFill`
- `initSRIDMap`
- `epsgFromOracle`
- `epsgToOracle`
- `unpack`
- `freeUnpacked`

Guidelines:

- Use verb-noun naming for actions: `prepareQuery`, `executeCall`, `fetchNext`.
- Use noun phrases for stateful constructors: `oraclePrepareDynamic`, `oraclePrepareBlock`.
- Use clear destroyers: `oracleFreeBlock`, `oracleCloseDynamic`, `oracleGeometryFree`.
- Avoid abbreviations except well-known ones like `EWKB`, `NCHAR`, `LOB`.

**Section sources**
- [oracle_fdw.c:300-420](file://oracle_fdw.c#L300-L420)
- [oracle_utils.c:90-120](file://oracle_utils.c#L90-L120)
- [oracle_gis.c:120-170](file://oracle_gis.c#L120-L170)

### Variables

Local variables are lowercase with meaningful names:

- `envhp`, `errhp`, `svchp`, `srvhp`, `userhp`, `txnhp` for OCI handles.
- `envp`, `srvp`, `connp` for cached entries.
- `nlscopy`, `timezonecopy` for temporary copies.
- `ret`, `i`, `retry`, `isolevel` for loop counters and simple values.

Longer-lived or structured data uses camel-like or snake-like compound names depending on scope:

- `stmtHandleEntry`
- `lobLocatorEntry`
- `envEntry`
- `srvEntry`
- `connEntry`
- `oracleSession`
- `dynState`
- `oraColumn`
- `oraTable`
- `paramDesc`

Guidelines:

- Prefer descriptive names over single-letter names except for loop indices.
- Keep pointer variables close to their allocation site.
- Use `_ind` suffixes for indicator arrays, matching Oracle conventions.
- Use `_len` suffixes for length arrays.

**Section sources**
- [oracle_utils.c:120-200](file://oracle_utils.c#L120-L200)
- [oracle_fdw.h:82-202](file://oracle_fdw.h#L82-L202)

### Data Structures

Structs represent either:

- Cached OCI handles.
- Column metadata.
- Table metadata.
- Parameter descriptors.
- Dynamic query state.
- Geometry wrappers.

All structs should document what each field represents through comments or nearby documentation. Fields should be ordered by usage or lifetime where practical.

Guidelines:

- Use `struct foo` definitions for owned resources.
- Use typedef aliases for opaque or frequently referenced types.
- Keep OCI-specific pointers behind `oracle_fdw.h` abstractions when possible.
- Avoid embedding raw OCI pointers in long-lived PostgreSQL objects without explicit lifecycle management.

**Section sources**
- [oracle_fdw.h:25-120](file://oracle_fdw.h#L25-L120)
- [oracle_fdw.h:160-230](file://oracle_fdw.h#L160-L230)

### Enums and Constants

Enums are uppercase and semantically grouped:

- `oraType` for Oracle column types.
- `oraBindType` for binding categories.
- `oraError` for FDW error categories.
- `oraIsoLevel` for transaction isolation levels.
- `fold_t` for import case folding.

Constants are uppercase with meaningful prefixes:

- `OPT_*` for option names.
- `ORA_TRANS_*` for isolation levels.
- `FDW_*` for error categories.
- `ORACLE_FDW_VERSION` for extension version.
- `LOB_CHUNK_SIZE`, `ORACLE_DYN_MAX_VALUE`, `ORACLE_DYN_MAX_BUFFER` for limits.

Guidelines:

- Place related enums together.
- Add a sentinel or invalid value where iteration requires it.
- Document default values near option definitions.
- Avoid magic numbers; replace them with named constants.

**Section sources**
- [oracle_fdw.c:180-220](file://oracle_fdw.c#L180-L220)
- [oracle_fdw.h:140-230](file://oracle_fdw.h#L140-L230)
- [oracle_utils.c:20-60](file://oracle_utils.c#L20-L60)

## Parameter Ordering and Return Value Patterns

### Parameter Ordering

Common patterns observed:

- Session-first ordering: OCI and utility functions take `oracleSession *session` early.
- Output parameters last: result buffers, lengths, and indicators are passed as output pointers.
- Configuration parameters before mutable state: connect strings, isolation levels, and options precede returned state.
- PostgreSQL FDW functions follow the FDW API signature conventions, using planner or executor state arguments provided by PostgreSQL.

Examples:

- `oracleGetSession(connectstring, isolation_level, user, password, nls_lang, timezone, have_nchar, tablename, curlevel)`
- `oracleDescribe(session, dblink, schema, table, pgname, max_long, has_geometry)`
- `oraclePrepareDynamic(session, query, nparams, params, prefetch, define_cols)`

Guidelines:

- Put immutable configuration first.
- Put input buffers next.
- Put output buffers and status indicators last.
- Keep PostgreSQL-provided state arguments in the order expected by the FDW API.
- Avoid changing the order of public parameters in existing functions.

**Section sources**
- [oracle_fdw.h:230-317](file://oracle_fdw.h#L230-L317)
- [oracle_utils.c:120-160](file://oracle_utils.c#L120-L160)

### Return Value Patterns

Return values follow several patterns:

| Pattern | Meaning |
|---|---|
| `void` | Operation completed or failed via error reporting. |
| Pointer | Ownership or success indicator; NULL usually means failure or no result. |
| Integer count | Number of rows, columns, or items processed. |
| Boolean-like integer | True/false conditions, often checked explicitly. |
| Status code | OCI or internal status wrapped by error handling. |

Examples:

- `oracleDescribe` returns a constructed `oraTable`.
- `oraclePrepareDynamic` returns a `dynState`.
- `oracleExecuteQuery` and `oracleFetchNext` return row counts.
- `oracleCheckPlaceholders` returns occurrence counts.
- `oracleGetImportColumn` returns an integer status.

Guidelines:

- Prefer structured return values over packed status integers when possible.
- Report failures through the established error system rather than returning ambiguous negative codes.
- Document ownership: who allocates, who frees, and when.
- Keep error propagation consistent: low-level OCI errors become FDW error categories.

**Section sources**
- [oracle_fdw.h:230-317](file://oracle_fdw.h#L230-L317)

## Error Handling and Propagation

### Error Categories

The codebase defines a small set of FDW error categories in `oraError`:

- `FDW_ERROR`
- `FDW_UNABLE_TO_ESTABLISH_CONNECTION`
- `FDW_UNABLE_TO_CREATE_REPLY`
- `FDW_UNABLE_TO_CREATE_EXECUTION`
- `FDW_TABLE_NOT_FOUND`
- `FDW_OUT_OF_MEMORY`
- `FDW_SERIALIZATION_FAILURE`
- `FDW_UNIQUE_VIOLATION`
- `FDW_DEADLOCK_DETECTED`
- `FDW_NOT_NULL_VIOLATION`
- `FDW_CHECK_VIOLATION`
- `FDW_FOREIGN_KEY_VIOLATION`

These are mapped to PostgreSQL error states by the error helper functions.

**Section sources**
- [oracle_fdw.h:218-230](file://oracle_fdw.h#L218-L230)

### Error Helper Functions

The public error helpers include:

- `oracleError`
- `oracleError_d`
- `oracleError_sd`
- `oracleError_ssdh`
- `oracleError_ih`
- `oracleError_ii`
- `oracleError_i`

They accept an `oraError` category, a message, optional formatted arguments, detail, and hint.

Guidelines:

- Use the most specific error category available.
- Include enough detail to identify the failing operation, table, or column.
- Avoid exposing raw Oracle error strings directly to users unless necessary; prefer translated or summarized messages.
- Preserve original OCI error information in detail or diagnostic outputs when helpful.

**Section sources**
- [oracle_fdw.h:260-317](file://oracle_fdw.h#L260-L317)

### OCI Error Wrapping

In `oracle_utils.c`, `checkerr` centralizes OCI error capture. In `oracle_gis.c`, similar wrapping occurs through local helpers and macros.

```mermaid
flowchart TD
    Call["Call OCI function"] --> Check["checkerr(status, handle, handleType)"]
    Check --> Success{"Success?"}
    Success -->|Yes| Return["Return normally"]
    Success -->|No| Capture["Capture message and code"]
    Capture --> Map["Map to oraError category"]
    Map --> Report["Report via oracleError_*"]
    Report --> Fail["Abort operation"]
```

**Diagram sources**
- [oracle_utils.c:40-80](file://oracle_utils.c#L40-L80)
- [oracle_gis.c:40-80](file://oracle_gis.c#L40-L80)

### Signal and Cleanup Behavior

The code restores PostgreSQL signal handlers after Oracle initializes its own, ensuring that termination signals behave reasonably. Shutdown and cancel paths also suppress noisy error output when appropriate.

Guidelines:

- Restore PostgreSQL signal handlers if Oracle modifies them.
- Use silent modes only for controlled shutdown or cleanup paths.
- Ensure cleanup runs even on error paths.
- Avoid calling PostgreSQL logging functions from asynchronous or unsafe contexts.

**Section sources**
- [oracle_utils.c:40-80](file://oracle_utils.c#L40-L80)
- [oracle_utils.c:721-760](file://oracle_utils.c#L721-L760)

## Memory Management Practices

### Allocation Helpers

The extension provides allocation helpers:

- `oracleAlloc`
- `oracleRealloc`
- `oracleFree`

These are used alongside standard PostgreSQL memory management functions such as `palloc`, `malloc`, and `strdup`.

Guidelines:

- Use PostgreSQL memory contexts for data tied to query or session lifetime.
- Use heap allocation for long-lived global resources such as cached handles.
- Pair every allocation with a corresponding free.
- On partial failure, roll back previously allocated resources.
- Do not assume that `strdup` or `malloc` succeeds; check results and report `FDW_OUT_OF_MEMORY`.

**Section sources**
- [oracle_fdw.h:260-317](file://oracle_fdw.h#L260-L317)
- [oracle_utils.c:160-220](file://oracle_utils.c#L160-L220)

### Long-Lived Buffers

Some buffers must outlive the calling stack frame because OCI retains pointers to indicator and length variables. The `oraBlock` structure demonstrates this pattern by storing output and input buffers on the heap.

Guidelines:

- Allocate OCI bind buffers in persistent storage when OCI holds references.
- Use `oraBlock` for anonymous PL/SQL blocks that need output binds.
- Free blocks through `oracleFreeBlock`.
- Avoid stack-allocated buffers for values that OCI may write asynchronously.

**Section sources**
- [oracle_fdw.h:103-120](file://oracle_fdw.h#L103-L120)
- [oracle_fdw.h:230-317](file://oracle_fdw.h#L230-L317)

### Resource Ownership

Ownership rules:

- `oracleSession` is a lightweight wrapper around cached handles.
- `envEntry`, `srvEntry`, and `connEntry` own cached OCI handles.
- `stmtHandleEntry` owns statement handles and LOB locator lists.
- `ora_geometry` owns unpacked geometry data and must be freed through `oracleGeometryFree`.
- `dynState` owns dynamic query buffers and must be closed through `oracleCloseDynamic`.

Guidelines:

- Document ownership in comments near allocations.
- Provide paired create/close or alloc/free functions.
- Avoid double-free and dangling pointer scenarios.
- Reset pointers after freeing them.

**Section sources**
- [oracle_fdw.h:25-120](file://oracle_fdw.h#L25-L120)
- [oracle_gis.c:200-240](file://oracle_gis.c#L200-L240)

## Module Responsibilities

### `oracle_fdw.c`

Primary responsibilities:

- FDW handler and validator.
- Plan size and path estimation.
- Join path evaluation.
- Sample row acquisition.
- Explain output.
- Scan lifecycle hooks.
- DML target addition.
- Option parsing and validation.
- Expression deparsing.
- Tuple conversion.
- Callback registration for transactions and subtransactions.
- Public SQL function implementations.

Rules:

- Do not include OCI headers here unless absolutely necessary; prefer `oracle_fdw.h`.
- Keep PostgreSQL catalog and planner logic here.
- Delegate OCI calls to `oracle_utils.c`.
- Delegate geometry conversion to `oracle_gis.c`.

**Section sources**
- [oracle_fdw.c:300-420](file://oracle_fdw.c#L300-L420)
- [oracle_fdw.c:447-520](file://oracle_fdw.c#L447-L520)

### `oracle_utils.c`

Primary responsibilities:

- OCI environment and error handle creation.
- Session caching.
- Connection testing and reconnection.
- Query preparation and execution.
- Dynamic query support.
- LOB retrieval.
- Transaction callbacks.
- Version inspection.
- Statement and LOB cleanup.

Rules:

- Keep OCI-specific code here.
- Centralize error capture.
- Provide clean session and statement APIs.
- Do not depend on PostgreSQL planner internals.

**Section sources**
- [oracle_utils.c:80-120](file://oracle_utils.c#L80-L120)
- [oracle_utils.c:120-280](file://oracle_utils.c#L120-L280)

### `oracle_gis.c`

Primary responsibilities:

- Oracle geometry parsing.
- PostGIS EWKB serialization.
- SRID mapping.
- Binary buffer writing.
- Geometry allocation and freeing.

Rules:

- Treat geometry data as opaque until unpacked.
- Use typed helpers for coordinate and element info access.
- Load SRID maps lazily and treat missing maps gracefully.

**Section sources**
- [oracle_gis.c:1-60](file://oracle_gis.c#L1-L60)
- [oracle_gis.c:120-200](file://oracle_gis.c#L120-L200)

### `oracle_fdw.h`

Primary responsibilities:

- Define shared types.
- Declare external functions.
- Separate PostgreSQL and Oracle ABI concerns.
- Provide portable numeric types.
- Describe FDW error categories.
- Document geometry and transaction types.

Rules:

- Do not put implementation details in the header.
- Keep public interfaces stable.
- Group declarations by source module.
- Add forward typedefs where needed to avoid circular dependencies.

**Section sources**
- [oracle_fdw.h:1-20](file://oracle_fdw.h#L1-L20)
- [oracle_fdw.h:230-317](file://oracle_fdw.h#L230-L317)

## Extending Functionality Safely

### Backward Compatibility

When adding functionality:

- Preserve existing option names.
- Preserve existing SQL function signatures.
- Preserve existing FDW behavior unless a breaking change is intentional and documented.
- Use migration scripts in the extension upgrade files for catalog changes.
- Avoid changing the layout of externally visible structs.

The README documents the fork’s added functions and emphasizes that the rest of the code remains based on upstream behavior.

**Section sources**
- [README.oracle_fdw:1-40](file://README.oracle_fdw#L1-L40)
- [README.oracle_fdw:100-200](file://README.oracle_fdw#L100-L200)

### Adding Options

Options are defined as `OPT_*` macros and validated through the `OracleFdwOption` array.

Guidelines:

- Add option macros near existing option definitions.
- Add defaults near other defaults.
- Register the option in `valid_options` with the correct context OID.
- Validate option values early in option parsing.
- Document new options in user-facing documentation.

**Section sources**
- [oracle_fdw.c:180-220](file://oracle_fdw.c#L180-L220)

### Adding Oracle Types

New Oracle types require:

- An entry in `oraType`.
- Deserialization logic in the FDW core.
- Binding logic in DMP or dynamic execution paths.
- Error handling for unsupported or malformed values.
- Tests covering NULLs, zero-length values, and large values.

Guidelines:

- Map Oracle types to PostgreSQL types explicitly.
- Reject incompatible combinations with clear errors.
- Preserve scale and precision where relevant.
- Handle LONG/LONG RAW and LOB types carefully due to size and lifecycle constraints.

**Section sources**
- [oracle_fdw.h:140-170](file://oracle_fdw.h#L140-L170)

### Adding SQL Functions

New SQL functions should:

- Be declared as `PGDLLEXPORT Datum` with `PG_FUNCTION_ARGS`.
- Validate arguments using PostgreSQL built-ins.
- Report errors through `oracleError_*`.
- Use appropriate memory contexts.
- Avoid modifying global state unless necessary.
- Be registered in the extension control and SQL files.

**Section sources**
- [oracle_fdw.c:300-320](file://oracle_fdw.c#L300-L320)
- [oracle_fdw.c:447-520](file://oracle_fdw.c#L447-L520)

## Oracle Type Conversion Standards

### Supported Oracle Types

The codebase distinguishes many Oracle types, including:

- Character types: `VARCHAR2`, `CHAR`, `NVARCHAR2`, `NCHAR`.
- Numeric types: `NUMBER`, `FLOAT`, `BINARYFLOAT`, `BINARYDOUBLE`.
- Binary types: `RAW`, `LONG`, `LONGRAW`.
- Date and interval types: `DATE`, `TIMESTAMP`, `TIMESTAMPTZ`, `TIMESTAMPLTZ`, `INTERVAL YEAR TO MONTH`, `INTERVAL DAY TO SECOND`.
- Large object types: `BLOB`, `CLOB`, `NCLOB`, `BFILE`.
- Special types: `GEOMETRY`, `XMLTYPE`, and `OTHER`.

Mapping should preserve semantics:

- Character types map to PostgreSQL character types according to collation and encoding rules.
- Numeric types preserve precision and scale where possible.
- Date/timestamp types respect timezone configuration.
- LOBs are streamed or prefetched according to configuration.
- Geometry types use PostGIS conversion.

**Section sources**
- [oracle_fdw.h:140-170](file://oracle_fdw.h#L140-L170)

### Conversion Flow

```mermaid
flowchart TD
    OracleCol["Oracle column"] --> Describe["Describe column metadata"]
    Describe --> MapType["Map oraType to PostgreSQL type"]
    MapType --> BindParam{"Input or output?"}
    BindParam -->|Input| BindPg["Bind PostgreSQL value"]
    BindParam -->|Output| BindOcib["Bind OCI buffer"]
    BindPg --> Execute["Execute statement"]
    BindOcib --> Execute
    Execute --> Convert["Convert Oracle value to PostgreSQL datum"]
    Convert --> Result["Return tuple"]
```

**Diagram sources**
- [oracle_fdw.h:160-202](file://oracle_fdw.h#L160-L202)
- [oracle_fdw.h:230-317](file://oracle_fdw.h#L230-L317)

Guidelines:

- Validate Oracle type against expected PostgreSQL type.
- Handle NULL indicators separately from values.
- Handle variable-length types with explicit length buffers.
- Validate encoding for character data.
- Use LOB helpers for large binary or character data.
- Log insufficient information but fail fast for unsupported mappings.

**Section sources**
- [oracle_fdw.h:160-202](file://oracle_fdw.h#L160-L202)

## Performance Considerations

### Prefetching

Prefetch controls how many rows are fetched per round trip:

- `DEFAULT_PREFETCH` is 50.
- `MAXIMUM_PREFETCH` is 10240.
- `DEFAULT_LOB_PREFETCH` is 1048576 bytes.
- Dynamic query buffers are limited by `ORACLE_DYN_MAX_BUFFER`.

Guidelines:

- Tune prefetch based on result set size and memory limits.
- Reduce prefetch for very wide or large-row queries.
- Use separate prefetch for LOBs.
- Avoid unbounded buffering in dynamic queries.

**Section sources**
- [oracle_fdw.c:180-220](file://oracle_fdw.c#L180-L220)
- [oracle_utils.c:20-60](file://oracle_utils.c#L20-L60)

### Handle Caching

Cached environments, servers, and sessions reduce connection overhead. Contributors should:

- Reuse sessions when configuration matches.
- Avoid creating unnecessary environments.
- Monitor connection leaks.
- Close statements promptly.
- Use `oracle_close_connections` for diagnostics and maintenance.

**Section sources**
- [oracle_utils.c:120-280](file://oracle_utils.c#L120-L280)

### Query Pushdown

The FDW supports pushdown of WHERE conditions and required columns. Contributors extending deparse logic should:

- Preserve expression semantics.
- Avoid pushing down unsupported operators.
- Update cost estimation when enabling new pushdown features.
- Test with EXPLAIN output.

**Section sources**
- [README.oracle_fdw:1-40](file://README.oracle_fdw#L1-L40)
- [oracle_fdw.c:332-385](file://oracle_fdw.c#L332-L385)

## Troubleshooting Guide

### Connection Problems

Symptoms:

- Failure to establish Oracle connection.
- Stale server handles.
- Authentication or NLS issues.

Checks:

- Verify connect string, user, password, and NLS settings.
- Confirm Oracle client and server versions.
- Inspect cached handles.
- Use `oracle_diag` for diagnostic output.
- Use `oracle_close_connections` to reset stale connections.

**Section sources**
- [oracle_utils.c:120-280](file://oracle_utils.c#L120-L280)
- [README.oracle_fdw:100-140](file://README.oracle_fdw#L100-L140)

### Memory Exhaustion

Symptoms:

- Out-of-memory errors during large LOB reads or dynamic queries.

Checks:

- Reduce prefetch.
- Reduce LOB prefetch.
- Avoid loading entire LOBs into memory unnecessarily.
- Check for leaked statements or geometry objects.

**Section sources**
- [oracle_utils.c:20-60](file://oracle_utils.c#L20-L60)
- [oracle_fdw.h:103-120](file://oracle_fdw.h#L103-L120)

### Geometry Conversion Errors

Symptoms:

- Invalid geometry warnings.
- SRID mismatches.
- Failed EWKB construction.

Checks:

- Validate Oracle geometry type codes.
- Verify SRID mapping file presence.
- Inspect element info and ordinates.
- Use geometry allocation and freeing helpers consistently.

**Section sources**
- [oracle_gis.c:1-60](file://oracle_gis.c#L1-L60)
- [oracle_gis.c:200-240](file://oracle_gis.c#L200-L240)

### DML and Transaction Issues

Symptoms:

- Unexpected commits.
- Deadlocks.
- Unique or foreign key violations.

Checks:

- Review remote DML path.
- Confirm read-only settings.
- Inspect transaction callbacks.
- Use explicit error categories for constraint violations.

**Section sources**
- [oracle_fdw.h:32-44](file://oracle_fdw.h#L32-L44)
- [oracle_fdw.h:218-230](file://oracle_fdw.h#L218-L230)

## Conclusion

The Oracle FDW codebase follows a clear separation between PostgreSQL integration and Oracle OCI usage. Contributors should prioritize:

- Consistent C style using tabs, clear headers, and English comments.
- Predictable naming for functions, variables, and structures.
- Explicit parameter ordering and return value semantics.
- Centralized error handling with meaningful FDW error categories.
- Careful memory and resource lifecycle management.
- Stable shared interfaces in `oracle_fdw.h`.
- Conservative backward compatibility for options, SQL functions, and FDW behavior.
- Thorough handling of Oracle type conversions, especially LOBs and geometry.

Following these conventions will make future extensions safer, easier to review, and more maintainable.