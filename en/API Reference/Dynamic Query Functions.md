# Dynamic Query Functions

<cite>
**Referenced Files in This Document**   
- [README.oracle_fdw](file://README.oracle_fdw)
- [REVIEW_feature-oracle-query.md](file://REVIEW_feature-oracle-query.md)
- [doc/usage-examples.md](file://doc/usage-examples.md)
- [sql/oracle_fdw.sql](file://sql/oracle_fdw.sql)
- [oracle_fdw.c](file://oracle_fdw.c)
- [oracle_utils.c](file://oracle_utils.c)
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
This document describes the dynamic query execution functions provided by the `oracle_fdw` extension for PostgreSQL:

- `oracle_query(server_name, stmt, params)` — executes a remote Oracle SQL statement that returns rows and streams them as a typed result set.
- `oracle_scalar(server_name, stmt, params)` — executes a remote Oracle SQL statement and returns the first column of the first row as `text`.

These functions are designed to execute arbitrary Oracle statements from PostgreSQL while using parameter binding for safety and performance. They complement the existing foreign table path and the other extension functions `oracle_execute`, `oracle_call`, and `oracle_exec`.

The documentation covers parameters, bind parameter rules, data type mapping, error handling, security, transaction behavior, connection management, resource cleanup, supported constructs, limitations, and performance guidance.

**Section sources**
- [README.oracle_fdw:10-120](file://README.oracle_fdw#L10-L120)

## Project Structure
The dynamic query functionality is implemented in the extension’s main C source and OCI helper layer, with usage examples and tests defined in SQL files and expected-output fixtures.

```mermaid
graph TB
    User["PostgreSQL Client"] --> PGF["PostgreSQL Server"]
    PGF --> FDW["oracle_fdw Extension"]
    FDW --> API["Dynamic Query API<br/>oracle_query / oracle_scalar"]
    API --> OCI["Oracle Call Interface Layer"]
    OCI --> ORA["Remote Oracle Database"]
```

**Diagram sources**
- [oracle_fdw.c:880-1150](file://oracle_fdw.c#L880-L1150)
- [oracle_utils.c:2339-2370](file://oracle_utils.c#L2339-L2370)

Key locations:

| Area | Responsibility | Primary file |
|---|---|---|
| Public function entry points | `oracle_query`, `oracle_scalar` registration and control flow | [oracle_fdw.c:880-1150](file://oracle_fdw.c#L880-L1150) |
| Bind parameter parsing | Converts PostgreSQL `text[]` into an array of C strings | [oracle_fdw.c:781-817](file://oracle_fdw.c#L781-L817) |
| OCI dynamic query helpers | Prepare, bind, describe, define, start, fetch, close | [oracle_utils.c](file://oracle_utils.c) |
| Usage examples | End-to-end examples and setup instructions | [doc/usage-examples.md](file://doc/usage-examples.md) |
| Regression tests | Tests for packages, parameters, nulls, errors, column count mismatch | [sql/oracle_fdw.sql](file://sql/oracle_fdw.sql) |
| High-level reference | Function descriptions, argument meanings, and usage notes | [README.oracle_fdw:10-120](file://README.oracle_fdw#L10-L120) |

**Section sources**
- [oracle_fdw.c:880-1150](file://oracle_fdw.c#L880-L1150)
- [doc/usage-examples.md:1-120](file://doc/usage-examples.md#L1-L120)
- [README.oracle_fdw:10-120](file://README.oracle_fdw#L10-L120)

## Core Components

### `oracle_query(server_name, stmt, params)`

#### Purpose
Execute a remote Oracle statement that returns rows and stream them one row at a time as a PostgreSQL composite result. The caller must declare the result columns and their types through a column definition list.

#### Signature
`oracle_query(server name, stmt text, params text[] DEFAULT NULL) RETURNS SETOF record`

#### Parameters

| Parameter | Type | Required | Meaning |
|---|---|---:|---|
| `server_name` | `name` | Yes | Name of the Oracle foreign server configured for this PostgreSQL installation. |
| `stmt` | `text` | Yes | A string containing the Oracle SQL statement to execute. It must be a query that returns rows. |
| `params` | `text[]` | No | One-dimensional array of bind values. `NULL` means no bind parameters; a `NULL` element binds Oracle SQL `NULL`. |

#### Return Value
A set-returning function producing zero or more rows. Each row has the number and types declared in the column definition list at the call site.

#### Column Definition List Rules
- Required. If omitted, PostgreSQL reports a datatype mismatch indicating that a column definition list is needed.
- The number of declared columns must match the number of columns returned by the remote query.
- Each declared column may not be wider than 16,383 characters.
- Values are received from Oracle as strings and then parsed by PostgreSQL’s input functions for the declared types.

#### Supported Data Types and Mapping Rules
Oracle values arrive as strings. PostgreSQL converts them according to the declared column type. Common practical mappings include:

| Oracle value kind | Typical PostgreSQL declaration | Notes |
|---|---|---|
| Numbers without fractional parts | `integer`, `bigint`, `smallint` | Numeric string conversion follows PostgreSQL rules. |
| General numeric values | `numeric` or `decimal` | Use when precision matters. |
| Floating-point numbers | `real`, `double precision`, `float` | Special floating-point values such as infinity and NaN are handled through special string representations before parsing. |
| Text-like values | `text`, `varchar(n)` | Normal text conversion. |
| Binary data | `bytea` | RAW columns are transferred as hexadecimal strings and prefixed so PostgreSQL can parse them as byte arrays. |
| Date values | `date` | Oracle `DATE` loses time information when mapped to PostgreSQL `date`; use `timestamp` if time is important. |
| Timestamp values | `timestamp`, `timestamp with time zone` | Preferred for full date/time semantics. |
| Intervals | `interval` | Negative `INTERVAL DAY TO SECOND` values are normalized before conversion. |
| Boolean-like values | `boolean` | Conversion depends on the string representation produced by Oracle. |
| UUID-like values | `uuid` | Conversion depends on the string representation. |
| LOBs, `LONG`, user-defined types | Not automatically safe | Cast explicitly to a supported textual form on the Oracle side, for example with `TO_CHAR` or `CAST`. |

Unsupported or unsafe select-list types should be cast remotely before returning them through these functions.

#### Bind Parameter Rules
- Placeholders are positional: `:1`, `:2`, ..., up to the number of elements in `params`.
- Placeholders must be consecutive.
- A placeholder may be repeated.
- Named placeholders such as `:name` are rejected.
- The placeholder count is validated against the bind count reported by Oracle.
- Array elements are passed as strings and interpreted by Oracle. For example, the string `'50'` is a valid bind value for an Oracle `NUMBER`.
- A `NULL` array element binds Oracle SQL `NULL`.
- Embedded NUL bytes in returned values are rejected.

#### Result Set Handling Patterns
- The function is a set-returning function, so it must be used in a `SELECT` context with a column definition list.
- Rows are fetched and converted one at a time.
- PostgreSQL applies `LIMIT` and `OFFSET` after the complete result has been materialized. To reduce remote work, add `ROWNUM`, `FETCH FIRST ... ROWS ONLY`, or a `WHERE` clause inside the remote statement.
- If the consumer stops early, a cleanup callback closes the remote cursor and frees session resources.

#### Example Pattern
Use a column definition list to declare the result shape, bind positional parameters, and filter remotely when possible.

[No code content is displayed here; see usage examples below.]

**Section sources**
- [README.oracle_fdw:80-120](file://README.oracle_fdw#L80-L120)
- [doc/usage-examples.md:70-120](file://doc/usage-examples.md#L70-L120)
- [oracle_fdw.c:880-1079](file://oracle_fdw.c#L880-L1079)
- [REVIEW_feature-oracle-query.md:30-70](file://REVIEW_feature-oracle-query.md#L30-L70)

### `oracle_scalar(server_name, stmt, params)`

#### Purpose
Execute a remote Oracle statement and return the first column of the first row as `text`. It is intended for scalar queries and remote function calls where only one value is needed.

#### Signature
`oracle_scalar(server name, stmt text, params text[] DEFAULT NULL) RETURNS text`

#### Parameters
Same as `oracle_query`:

| Parameter | Type | Required | Meaning |
|---|---|---:|---|
| `server_name` | `name` | Yes | Foreign server name. |
| `stmt` | `text` | Yes | Remote Oracle SQL statement. |
| `params` | `text[]` | No | Positional bind parameters. |

#### Return Value
- `text` containing the first column of the first row.
- `NULL` if the query returns no rows.
- `NULL` if the first column of the first row is Oracle `NULL`.

#### Type Conversion Details
- The function returns `text`; application code should cast the result to the desired PostgreSQL type.
- Only the first column and first row are read. Errors or unsupported types in later columns or rows do not affect the call.
- Because it returns `text`, casting is required for numeric, temporal, binary, or structured types.

#### Example Pattern
Call a remote function or expression and cast the result.

[No code content is displayed here; see usage examples below.]

**Section sources**
- [README.oracle_fdw:80-120](file://README.oracle_fdw#L80-L120)
- [doc/usage-examples.md:120-160](file://doc/usage-examples.md#L120-L160)
- [oracle_fdw.c:1091-1150](file://oracle_fdw.c#L1091-L1150)

## Architecture Overview

```mermaid
sequenceDiagram
    participant Client as "PostgreSQL Client"
    participant PG as "PostgreSQL Server"
    participant API as "oracle_query / oracle_scalar"
    participant Params as "parseParamArray"
    participant Conn as "oracleConnectServer"
    participant OCI as "Oracle Call Interface"
    participant DB as "Remote Oracle Database"

    Client->>PG: "Call oracle_query or oracle_scalar"
    PG->>API: "Invoke function"
    API->>Params: "Parse params text[]"
    Params-->>API: "C-string array and count"
    API->>Conn: "Get Oracle session"
    Conn-->>API: "Session handle"
    API->>OCI: "Prepare statement with bind parameters"
    OCI->>DB: "Parse and describe remote statement"
    DB-->>OCI: "Column metadata"
    API->>OCI: "Start execution"
    loop "Rows (oracle_query)"
        OCI->>DB: "Fetch row"
        DB-->>OCI: "String values"
        OCI-->>API: "Values and column info"
        API->>PG: "Convert to declared PostgreSQL types"
        PG-->>Client: "Return row"
    end
    API->>OCI: "Close dynamic state"
    API->>Conn: "Free session"
```

**Diagram sources**
- [oracle_fdw.c:781-817](file://oracle_fdw.c#L781-L817)
- [oracle_fdw.c:880-1150](file://oracle_fdw.c#L880-L1150)
- [oracle_utils.c:2339-2370](file://oracle_utils.c#L2339-L2370)

## Detailed Component Analysis

### `oracle_query` Control Flow

`oracle_query` is implemented as a PostgreSQL set-returning function. Its lifecycle has two phases:

1. **Initialization phase:**
   - Validates that `server_name` and `stmt` are not `NULL`.
   - Requires a column definition list.
   - Allocates per-call memory context state.
   - Registers a cleanup callback for early termination or cancellation.
   - Parses bind parameters.
   - Connects to the Oracle server.
   - Prepares the dynamic statement and defines all result columns as strings.
   - Checks that the remote column count matches the declared column count.
   - Starts execution.

2. **Iteration phase:**
   - Fetches one row per call.
   - Applies special handling for `RAW` columns when the target type is `bytea`.
   - Normalizes negative `INTERVAL DAY TO SECOND` strings.
   - Converts special floating-point markers to PostgreSQL-compatible strings.
   - Builds a tuple using PostgreSQL’s attribute input metadata.
   - Returns the next row or signals completion.
   - Cleans up the dynamic state and session on exhaustion or error.

```mermaid
flowchart TD
    Start(["oracle_query Entry"]) --> Validate["Validate server and statement"]
    Validate --> Init["Initialize SRF and column definition list"]
    Init --> ParseParams["Parse bind parameters"]
    ParseParams --> Connect["Connect to Oracle server"]
    Connect --> Prepare["Prepare dynamic statement"]
    Prepare --> CheckCols{"Column count matches?"}
    CheckCols -->|No| ErrorCols["Report column mismatch"]
    CheckCols -->|Yes| StartExec["Start execution"]
    StartExec --> Fetch{"Row available?"}
    Fetch -->|No| Done["Close and finish"]
    Fetch -->|Yes| PostProcess["Apply RAW, interval, and special number fixes"]
    PostProcess --> BuildTuple["Build PostgreSQL tuple"]
    BuildTuple --> ReturnNext["Return next row"]
    ReturnNext --> Fetch
    ErrorCols --> End(["Exit with error"])
    Done --> End
```

**Diagram sources**
- [oracle_fdw.c:880-1079](file://oracle_fdw.c#L880-L1079)

**Section sources**
- [oracle_fdw.c:880-1079](file://oracle_fdw.c#L880-L1079)

### `oracle_scalar` Control Flow

`oracle_scalar` is simpler because it needs only one value:

1. Validates inputs.
2. Parses bind parameters.
3. Connects to the Oracle server.
4. Prepares the statement with only the first column defined.
5. Executes and fetches exactly one row.
6. Returns the first column as `text`, or `NULL`.
7. Closes the dynamic state and frees the session.

```mermaid
flowchart TD
    Entry(["oracle_scalar Entry"]) --> Validate["Validate server and statement"]
    Validate --> Parse["Parse bind parameters"]
    Parse --> Connect["Connect to Oracle server"]
    Connect --> PrepareFirst["Prepare first column only"]
    PrepareFirst --> Execute["Start execution"]
    Execute --> FetchFirst["Fetch first row"]
    FetchFirst --> HasValue{"First column non-null?"}
    HasValue -->|Yes| ReturnText["Return text value"]
    HasValue -->|No| ReturnNull["Return NULL"]
    ReturnText --> Cleanup["Close state and free session"]
    ReturnNull --> Cleanup
    Cleanup --> Exit(["Exit"])
```

**Diagram sources**
- [oracle_fdw.c:1091-1150](file://oracle_fdw.c#L1091-L1150)

**Section sources**
- [oracle_fdw.c:1091-1150](file://oracle_fdw.c#L1091-L1150)

### Bind Parameter Processing

Bind parameters go through `parseParamArray`, which:

- Accepts a one-dimensional `text[]`.
- Rejects multidimensional arrays.
- Converts each array element into a C string.
- Converts `NULL` array elements into C `NULL` pointers representing Oracle `NULL`.
- Returns the pointer array and sets the parameter count.

```mermaid
flowchart TD
    Input["params text[]"] --> IsNull{"Argument NULL?"}
    IsNull -->|Yes| Empty["Return empty parameter set"]
    IsNull -->|No| CheckDim{"One-dimensional?"}
    CheckDim -->|No| ErrorDim["Reject multidimensional array"]
    CheckDim -->|Yes| Iterate["Iterate array elements"]
    Iterate --> NullElem{"Element is NULL?"}
    NullElem -->|Yes| BindNull["Store C NULL"]
    NullElem -->|No| StoreStr["Store C string"]
    BindNull --> Next["Next element"]
    StoreStr --> Next
    Next --> More{"More elements?"}
    More -->|Yes| Iterate
    More -->|No| Output["Return C-string array and count"]
```

**Diagram sources**
- [oracle_fdw.c:781-817](file://oracle_fdw.c#L781-L817)

**Section sources**
- [oracle_fdw.c:781-817](file://oracle_fdw.c#L781-L817)

### Data Conversion and Special Cases

During row processing, `oracle_query` performs targeted conversions:

| Case | Behavior |
|---|---|
| `RAW` column mapped to `bytea` | Hex string is prefixed so PostgreSQL parses it as binary data. |
| Negative `INTERVAL DAY TO SECOND` | String is rewritten so both day and time components carry the sign. |
| Oracle special floating-point markers | Converted to PostgreSQL-compatible strings such as `Nan`, `-inf`, or `inf`. |
| Embedded NUL byte in returned value | Rejected with an encoding error. |
| Wide declared column | Columns wider than 16,383 characters are rejected. |

**Section sources**
- [oracle_fdw.c:1000-1040](file://oracle_fdw.c#L1000-L1040)
- [oracle_fdw.c:819-834](file://oracle_fdw.c#L819-L834)

### Security Considerations

- These functions execute arbitrary SQL through the credentials configured in the PostgreSQL user mapping for the Oracle server.
- Placeholders prevent bind values from being interpolated into the SQL string, protecting against injection through parameter values.
- The statement itself is still a string supplied by the caller; therefore, applications should construct statements safely and validate identifiers rather than concatenating untrusted input directly into SQL.
- Access to these functions is revoked from `PUBLIC` by default in newer versions. Administrators should grant `EXECUTE` explicitly to roles that need it.

**Section sources**
- [README.oracle_fdw:80-120](file://README.oracle_fdw#L80-L120)
- [doc/usage-examples.md:40-70](file://doc/usage-examples.md#L40-L70)

### Transaction Semantics and Connection Management

#### Connections
- Both functions connect to Oracle through the same connection-management path used elsewhere in the extension.
- Sessions are obtained via `oracleConnectServer`.
- After normal completion, the session is freed, but connections may be cached by the extension for reuse.

#### Statement Lifecycle
- `oracle_query` prepares the full statement, describes all columns, starts execution, and closes the dynamic state when finished.
- `oracle_scalar` prepares only the first column, fetches one row, and closes the dynamic state immediately.
- Cleanup callbacks ensure remote cursors and sessions are released if iteration stops early or is interrupted.

#### Subtransaction Limitation
There is a known limitation related to subtransactions:

- The dynamic query path uses a fixed subtransaction level when connecting through the shared connection helper.
- As a result, savepoints created for deeper subtransaction levels may not be properly associated with these calls.
- This can make rollback behavior appear inconsistent when the first Oracle operation inside a nested block is one of these dynamic functions.
- The review identifies this as a defect inherited by the new functions from the existing connection path.

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Connected : "oracleConnectServer"
    Connected --> Prepared : "Prepare dynamic statement"
    Prepared --> Executing : "Start execution"
    Executing --> Fetching : "Fetch row"
    Fetching --> Fetching : "More rows"
    Fetching --> Closed : "Exhausted or error"
    Executing --> Closed : "Error"
    Prepared --> Closed : "Error"
    Connected --> Closed : "Early cleanup"
    Closed --> [*]
```

**Diagram sources**
- [oracle_fdw.c:931-972](file://oracle_fdw.c#L931-L972)
- [oracle_fdw.c:1112-1141](file://oracle_fdw.c#L1112-L1141)
- [REVIEW_feature-oracle-query.md:110-150](file://REVIEW_feature-oracle-query.md#L110-L150)

**Section sources**
- [oracle_fdw.c:931-972](file://oracle_fdw.c#L931-L972)
- [oracle_fdw.c:1112-1141](file://oracle_fdw.c#L1112-L1141)
- [REVIEW_feature-oracle-query.md:110-150](file://REVIEW_feature-oracle-query.md#L110-L150)

### Supported SQL Constructs and Pushdown Behavior

#### What These Functions Execute
- They execute arbitrary Oracle SQL statements through the Oracle client interface.
- Oracle determines whether the statement is a query.
- Statements that return no result should use `oracle_execute`.
- Statements that modify data through procedures or anonymous blocks should use `oracle_exec`.
- Calls to remote functions that may perform DML should prefer `oracle_call`, which wraps the call in an anonymous PL/SQL block.

#### Pushdown Capabilities
- These functions send the caller-provided statement to Oracle directly.
- They do not invoke the ordinary foreign table scan path, so they do not benefit from the FDW’s automatic pushdown of `WHERE` conditions and selected columns.
- Performance optimization should therefore be done by writing efficient Oracle-side SQL, including appropriate filtering, indexing, and pagination.

#### Known Functional Limitations
- Calling a remote function that performs DML from a plain SQL query raises `ORA-14551`.
- Calling a procedure with `OUT` parameters through `SELECT` is not supported; use `oracle_exec` instead.
- LOBs, `LONG`, and user-defined types should be explicitly cast to supported textual forms.
- `RAW` to `bytea` conversion requires correct handling of hex representation.

**Section sources**
- [README.oracle_fdw:80-120](file://README.oracle_fdw#L80-L120)
- [REVIEW_feature-oracle-query.md:60-110](file://REVIEW_feature-oracle-query.md#L60-L110)
- [doc/usage-examples.md:160-220](file://doc/usage-examples.md#L160-L220)

## Dependency Analysis

```mermaid
graph LR
    OracleQuery["oracle_query"] --> ParseParams["parseParamArray"]
    OracleScalar["oracle_scalar"] --> ParseParams
    OracleQuery --> Connect["oracleConnectServer"]
    OracleScalar --> Connect
    OracleQuery --> Prepare["oraclePrepareDynamic"]
    OracleScalar --> Prepare
    OracleQuery --> Start["oracleStartDynamic"]
    OracleScalar --> Start
    OracleQuery --> Fetch["oracleFetchDynamic"]
    OracleScalar --> Fetch
    OracleQuery --> Close["oracleCloseDynamic"]
    OracleScalar --> Close
    ParseParams --> PGArray["PostgreSQL text[]"]
    Prepare --> OCI["Oracle Call Interface"]
    Start --> OCI
    Fetch --> OCI
    Close --> OCI
```

**Diagram sources**
- [oracle_fdw.c:781-817](file://oracle_fdw.c#L781-L817)
- [oracle_fdw.c:880-1150](file://oracle_fdw.c#L880-L1150)
- [oracle_utils.c:2339-2370](file://oracle_utils.c#L2339-L2370)

**Section sources**
- [oracle_fdw.c:781-817](file://oracle_fdw.c#L781-L817)
- [oracle_fdw.c:880-1150](file://oracle_fdw.c#L880-L1150)

## Performance Considerations

### Minimize Remote Work
- Add `WHERE`, `ROWNUM`, or `FETCH FIRST ... ROWS ONLY` clauses to the remote statement.
- Avoid selecting large LOBs unless necessary.
- Prefer expressions that produce compact textual output.

### Reduce Network Trips
- Use a single dynamic query for bulk operations instead of many small scalar calls.
- `oracle_query` streams rows, but PostgreSQL materializes the complete result before applying `LIMIT` or `OFFSET`.

### Prefer Native Foreign Tables When Possible
- The ordinary foreign table path supports pushdown of predicates and column selection.
- Use `oracle_query` or `oracle_scalar` for cases where native foreign tables cannot express the required remote logic.

### Be Careful With Large Results
- Very wide result columns are limited to 16,383 characters.
- Very large result sets consume PostgreSQL memory during materialization.

### Connection Reuse
- Sessions are freed after each call, but the underlying connection may be reused by the extension.
- Avoid excessive connection churn by batching operations where appropriate.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide

### Common Errors and Causes

| Symptom | Likely Cause | Recommended Action |
|---|---|---|
| Missing column definition list | `oracle_query` was called without a column definition list. | Add `AS t(col1 type, col2 type, ...)`. |
| Column count mismatch | Remote query returned a different number of columns than declared. | Align the remote select list with the column definition list. |
| Invalid function name | Used `oracle_call` with quoted identifiers or too many segments. | Use `oracle_exec` for complex names. |
| `ORA-14551` | Called a function that performs DML from a plain SQL query. | Use `oracle_call` or `oracle_exec`. |
| `ORA-00904` | Tried to call a procedure with `OUT` parameters through `SELECT`. | Use `oracle_exec` with an anonymous PL/SQL block. |
| Wrong binary value for `bytea` | RAW hex string was not handled correctly. | Ensure the implementation adds the expected hex prefix. |
| Embedded NUL error | Returned value contains a NUL byte. | Remove or replace the NUL character on the Oracle side. |
| Unexpected transaction rollback behavior | First Oracle call inside a subtransaction bypasses expected savepoint tracking. | Review subtransaction boundaries and consider the documented limitation. |

### Error Handling Strategy

- Always validate the foreign server exists and has a valid user mapping.
- Validate identifiers before constructing statements.
- Use parameter binding for all variable values.
- Handle Oracle errors by inspecting the error message and detail.
- For bulk reads, catch conversion errors and decide whether to skip rows, abort, or log diagnostics.
- For scalar calls, cast the returned `text` value carefully and handle `NULL`.

### Resource Cleanup Checklist

- Ensure callers do not hold open references to set-returning results longer than needed.
- Avoid leaving long-running `oracle_query` cursors open in idle transactions.
- Use explicit grants and revoke public access to dynamic query functions.
- Monitor Oracle sessions if many concurrent dynamic queries are executed.

**Section sources**
- [oracle_fdw.c:904-946](file://oracle_fdw.c#L904-L946)
- [oracle_fdw.c:1000-1040](file://oracle_fdw.c#L1000-L1040)
- [REVIEW_feature-oracle-query.md:90-160](file://REVIEW_feature-oracle-query.md#L90-L160)
- [doc/usage-examples.md:40-120](file://doc/usage-examples.md#L40-L120)

## Conclusion

`oracle_query` and `oracle_scalar` provide a focused way to execute arbitrary Oracle SQL from PostgreSQL with parameter binding and controlled result handling:

- Use `oracle_query` for typed row sets where the caller declares the result schema.
- Use `oracle_scalar` for single-value calls, especially remote function calls that return a scalar.
- Rely on positional bind parameters for safety and performance.
- Optimize Oracle-side SQL because these functions do not use the FDW’s automatic pushdown path.
- Respect the limitations around DML in functions, `OUT` parameters, LOB handling, and subtransaction savepoint behavior.
- Apply strict access control and avoid embedding untrusted identifiers directly in SQL strings.

For advanced scenarios involving DML inside functions, procedures with `OUT` parameters, or complex PL/SQL blocks, prefer the higher-level functions `oracle_call` and `oracle_exec`.

[No sources needed since this section summarizes without analyzing specific files]