# Parameter Binding and Security

<cite>
**Referenced Files in This Document**
- [oracle_fdw.c](file://oracle_fdw.c)
- [oracle_utils.c](file://oracle_utils.c)
- [oracle_fdw.h](file://oracle_fdw.h)
- [CHANGELOG](file://CHANGELOG)
- [doc/usage-examples.md](file://doc/usage-examples.md)
- [REVIEW_feature-oracle-query.md](file://REVIEW_feature-oracle-query.md)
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
This document explains the parameter binding mechanism used by the dynamic query functions provided by oracle_fdw, focusing on positional placeholder syntax, type safety, security, memory management, performance, and known limitations. The relevant entry points are:

- `oracle_query`: executes a remote `SELECT` with bind parameters and returns rows according to a column definition list.
- `oracle_scalar`: executes a remote statement and returns the first column of the first row as text.
- Both functions accept a `params` argument of PostgreSQL `text[]`, which is converted into Oracle bind variables bound to placeholders `:1`, `:2`, ..., `:N`.

The implementation separates PostgreSQL-side parameter parsing and error handling from Oracle-side preparation, description, binding, fetching, and cleanup. Security-sensitive operations use separate memory contexts and PostgreSQL’s `PG_TRY`/`PG_CATCH` machinery to ensure that OCI statement handles and Oracle cursors are closed even when errors occur.

## Project Structure
The dynamic query feature spans two main C translation units and one header:

| File | Responsibility |
|---|---|
| `oracle_fdw.c` | PostgreSQL function implementations for `oracle_query` and `oracle_scalar`, parameter array parsing, encoding validation, SRF lifecycle, and cleanup callbacks. |
| `oracle_utils.c` | Oracle Client Interface (OCI) operations: connection handling, statement preparation, placeholder validation, bind variable creation, describe/define/fetch, and result conversion helpers. |
| `oracle_fdw.h` | Shared structures such as `dynState`, `oraBlock`, and OCI-related typedefs; also exposes `oraclePrepareDynamic` to `oracle_fdw.c`. |

```mermaid
graph TB
    PG["PostgreSQL Server"] --> FDW["oracle_fdw.c<br/>oracle_query / oracle_scalar"]
    FDW --> UTILS["oracle_utils.c<br/>oraclePrepareDynamic / fetch helpers"]
    UTILS --> OCI["Oracle Client Library"]
    OCI --> ORA["Oracle Database"]
```

**Diagram sources**
- [oracle_fdw.c:780-1130](file://oracle_fdw.c#L780-L1130)
- [oracle_utils.c:2918-3320](file://oracle_utils.c#L2918-L3320)
- [oracle_fdw.h:70-120](file://oracle_fdw.h#L70-L120)

**Section sources**
- [oracle_fdw.c:780-1130](file://oracle_fdw.c#L780-L1130)
- [oracle_utils.c:2918-3320](file://oracle_utils.c#L2918-L3320)
- [oracle_fdw.h:70-120](file://oracle_fdw.h#L70-L120)

## Core Components

### Positional Placeholder System
The dynamic query interface uses strictly positional Oracle bind placeholders:

- Placeholders are written as `:1`, `:2`, up to `:N`.
- Numbers must be consecutive starting from 1.
- A placeholder may appear more than once; repeated references reuse the same bind value.
- Named placeholders such as `:name` are rejected.
- The number of placeholders is cross-checked against both lexical analysis and the bind count reported by Oracle.

Placeholder checking occurs before execution. It rejects non-`SELECT` statements early, validates placeholder syntax, and compares the expected parameter count with the actual bind count.

```mermaid
flowchart TD
    Start(["Dynamic statement received"]) --> Parse["Parse text[] parameter array"]
    Parse --> Prepare["Prepare statement with OCIStmtPrepare2"]
    Prepare --> ValidateType{"Statement type is SELECT?"}
    ValidateType -->|No| Reject["Reject: not a query"]
    ValidateType -->|Yes| CheckPlaceholders["Validate :1..:N placeholders"]
    CheckPlaceholders --> LexicalMatch{"Lexical placeholders match nparams?"}
    LexicalMatch -->|No| RejectBindCount["Reject: mismatched bind count"]
    LexicalMatch -->|Yes| CrossCheck["Cross-check with OCI bind_count"]
    CrossCheck --> BindOK{"Bind counts match?"}
    BindOK -->|No| RejectBindCount
    BindOK --> BindVars["Bind :1..:N as SQLT_STR"]
    BindVars --> Describe["Describe select list"]
    Describe --> DefineColumns["Define result columns as strings"]
    DefineColumns --> Execute["Execute and fetch"]
```

**Diagram sources**
- [oracle_utils.c:2918-3320](file://oracle_utils.c#L2918-L3320)
- [oracle_fdw.c:915-1005](file://oracle_fdw.c#L915-L1005)

**Section sources**
- [doc/usage-examples.md:108-145](file://doc/usage-examples.md#L108-L145)
- [CHANGELOG:57-60](file://CHANGELOG#L57-L60)
- [oracle_utils.c:2918-3320](file://oracle_utils.c#L2918-L3320)

### Parameter Array Construction and NULL Handling
The `parseParamArray` helper converts the PostgreSQL `text[]` parameter into an array of C strings:

- A `NULL` array argument means no bind parameters.
- Multi-dimensional arrays are rejected.
- Each element is iterated; `NULL` elements become `NULL` pointers.
- Non-`NULL` elements are converted from PostgreSQL `text` to C strings using database encoding.

During OCI binding, each parameter becomes a string bind variable:

- A `NULL` pointer sets the OCI indicator to `-1`, which binds SQL `NULL`.
- A non-`NULL` pointer binds the C string as `SQLT_STR`.
- The length passed to OCI includes the terminating null byte.

```mermaid
flowchart TD
    Input["text[] params or NULL"] --> IsNull{"params is NULL?"}
    IsNull -->|Yes| NoParams["nparams = 0"]
    IsNull -->|No| CheckDim{"One-dimensional?"}
    CheckDim -->|No| Error["Error: parameter array must be one-dimensional"]
    CheckDim -->|Yes| Iterate["Iterate array elements"]
    Iterate --> ElementIsNull{"Element is NULL?"}
    ElementIsNull -->|Yes| NullPtr["Store NULL pointer"]
    ElementIsNull -->|No| CString["Convert datum to C string"]
    NullPtr --> Next["Next element"]
    CString --> Next
    Next --> Done["Return char** params"]
```

**Diagram sources**
- [oracle_fdw.c:780-820](file://oracle_fdw.c#L780-L820)
- [oracle_utils.c:3013-3030](file://oracle_utils.c#L3013-L3030)

**Section sources**
- [oracle_fdw.c:780-820](file://oracle_fdw.c#L780-L820)
- [oracle_utils.c:3013-3030](file://oracle_utils.c#L3013-L3030)

### Automatic Type Conversion from `text[]` to Oracle Bind Variables
All input bind variables are treated as Oracle string bind variables (`SQLT_STR`). There is no automatic conversion from `text[]` into native Oracle numeric, date, or binary types. The caller supplies values as text strings, and Oracle performs its own string-to-target-type conversion at execute time.

This has important consequences:

- Numeric formatting depends on Oracle session settings.
- Date and timestamp formatting depends on NLS settings.
- Invalid representations raise Oracle errors rather than being interpreted as PostgreSQL-native types.
- The approach keeps the parameter interface simple but shifts correctness responsibility to the application layer.

```mermaid
flowchart TD
    PGText["PostgreSQL text[]"] --> Parse["parseParamArray"]
    Parse --> CharPtr["char** C-string array"]
    CharPtr --> Bind["OCIBindByName with SQLT_STR"]
    Bind --> OracleConversion["Oracle converts string to target column type"]
    OracleConversion --> Result["Remote SELECT evaluates with bind values"]
```

**Diagram sources**
- [oracle_fdw.c:780-820](file://oracle_fdw.c#L780-L820)
- [oracle_utils.c:3013-3030](file://oracle_utils.c#L3013-L3030)

**Section sources**
- [oracle_utils.c:3013-3030](file://oracle_utils.c#L3013-L3030)

### Result Column Type Handling
Result columns are described through OCI and defined as string buffers. The implementation determines buffer sizes based on the declared Oracle data type, including:

- Character types such as `CHAR`, `VARCHAR2`, and national character variants.
- Numeric and floating-point types.
- Date and timestamp types.
- Interval types.
- Binary types such as `RAW`.
- Unsupported types cause an explicit error advising the caller to cast them to supported types.

For `RAW` columns returned as hex strings, `oracle_query` adds the PostgreSQL `bytea` prefix `\x` when the target column is declared as `bytea`. Otherwise, it returns the raw hex string as text.

```mermaid
classDiagram
    class dynState {
        +int ncols
        +int ndef
        +int prefetch
        +char** colname
        +int* coltype
        +sb2** ind
        +ub2** len
        +char** buf
        +sb4* buf_size
        +sb2* param_ind
    }

    class oraBlock {
        +char* outbuf
        +sb2* out_ind
        +ub2* out_len
        +sb2* in_ind
    }

    class OracleConnection {
        +svchp
        +userhp
        +stmtlist
        +xact_level
        +readonly
        +dml_in_transaction
    }

    dynState --> OracleConnection : "uses"
```

**Diagram sources**
- [oracle_fdw.h:70-120](file://oracle_fdw.h#L70-L120)
- [oracle_fdw.h:120-170](file://oracle_fdw.h#L120-L170)
- [oracle_utils.c:3082-3320](file://oracle_utils.c#L3082-L3320)

**Section sources**
- [oracle_fdw.h:70-120](file://oracle_fdw.h#L70-L120)
- [oracle_utils.c:3082-3320](file://oracle_utils.c#L3082-L3320)
- [oracle_fdw.c:1005-1130](file://oracle_fdw.c#L1005-L1130)

## Architecture Overview
The end-to-end flow for safe parameter binding in dynamic queries is:

1. PostgreSQL receives `oracle_query` or `oracle_scalar`.
2. The server name and statement are validated.
3. The `text[]` parameter array is parsed into C strings.
4. An Oracle session is obtained.
5. The statement is prepared via OCI.
6. Placeholder syntax and counts are validated.
7. Parameters are bound as string bind variables.
8. The select list is described and result columns are defined.
9. Rows are fetched one at a time.
10. Values are encoded, validated, and converted to PostgreSQL types.
11. Resources are released on success or error.

```mermaid
sequenceDiagram
    participant App as "PostgreSQL Application"
    participant FDW as "oracle_fdw.c"
    participant Session as "Oracle Session"
    participant Utils as "oracle_utils.c"
    participant DB as "Oracle Database"

    App->>FDW: Call oracle_query(server, stmt, params[])
    FDW->>FDW: parseParamArray()
    FDW->>Session: oracleConnectServer()
    FDW->>Utils: oraclePrepareDynamic(stmt, nparams, params)
    Utils->>DB: OCIStmtPrepare2
    Utils->>Utils: check placeholders and bind count
    Utils->>DB: OCIBindByName for :1..:N
    Utils->>DB: describe and define columns
    FDW->>Utils: oracleStartDynamic()
    loop For each row
        FDW->>Utils: oracleFetchDynamic()
        Utils-->>FDW: text values
        FDW->>FDW: RAW prefix and encoding checks
        FDW-->>App: next tuple
    end
    FDW->>Utils: oracleCloseDynamic()
    FDW->>Session: free session
```

**Diagram sources**
- [oracle_fdw.c:915-1130](file://oracle_fdw.c#L915-L1130)
- [oracle_utils.c:2918-3320](file://oracle_utils.c#L2918-L3320)

## Detailed Component Analysis

### Dynamic Query Function Lifecycle
`oracle_query` is a set-returning function. Its lifecycle is tied to PostgreSQL’s multi-call memory context:

- On the first call, it initializes the function context, registers a cleanup callback, connects to Oracle, prepares the dynamic query, verifies the column count, and starts execution.
- On subsequent calls, it fetches one row, converts values, and returns the tuple.
- When exhausted or cancelled, it closes the dynamic state and frees the session.

`oracle_scalar` follows the same preparation path but defines only the first column, fetches only the first row, and returns the first column as text.

```mermaid
stateDiagram-v2
    [*] --> Initialized
    Initialized --> Prepared : "first call"
    Prepared --> Executing : "start dynamic"
    Executing --> Returning : "fetch row"
    Returning --> Executing : "more rows"
    Returning --> Closed : "no more rows"
    Executing --> Closed : "error or cancel"
    Closed --> [*]
```

**Diagram sources**
- [oracle_fdw.c:830-1130](file://oracle_fdw.c#L830-L1130)

**Section sources**
- [oracle_fdw.c:830-1130](file://oracle_fdw.c#L830-L1130)

### Statement Preparation and Execution Flow
`oraclePrepareDynamic` performs the core OCI work:

- Ensures no stale statement handle remains in the session.
- Prepares the statement.
- Registers the statement handle so it can be tracked.
- Sets prefetch behavior.
- Validates that the statement is a `SELECT`.
- Checks placeholders and bind counts.
- Binds parameters.
- Describes the select list.
- Allocates result buffers and defines output columns.

```mermaid
flowchart TD
    Entry["oraclePrepareDynamic"] --> Sanity["Sanity check session stmthp"]
    Sanity --> Prepare["OCIStmtPrepare2"]
    Prepare --> Register["registerStmt"]
    Register --> Prefetch["Set prefetch rows"]
    Prefetch --> StmtType{"Is SELECT?"}
    StmtType -->|No| Fail["Fail: not a query"]
    StmtType -->|Yes| Placeholders["Validate :1..:N"]
    Placeholders --> BindCount{"Bind count matches?"}
    BindCount -->|No| Fail
    BindCount --> BindVars["Bind :1..:N as SQLT_STR"]
    BindVars --> Describe["Describe select list"]
    Describe --> Allocate["Allocate dynState and buffers"]
    Allocate --> Define["Define result columns"]
    Define --> Return["Return dynState"]
```

**Diagram sources**
- [oracle_utils.c:2918-3320](file://oracle_utils.c#L2918-L3320)

**Section sources**
- [oracle_utils.c:2918-3320](file://oracle_utils.c#L2918-L3320)

### Memory Management and Error Handling
The implementation uses several layers of protection:

- Separate memory contexts: the SRF’s multi-call memory context owns `queryState`, while dynamic query state is allocated with helper allocation routines.
- Cleanup callbacks: if the consumer stops fetching early or cancellation occurs, the callback closes the statement or dynamic state.
- `PG_TRY`/`PG_CATCH`: protects preparation, execution, and row conversion paths.
- Statement handle cleanup: if preparation fails after registration, the open statement is closed.
- Session cleanup: the session pointer is freed and marked done to prevent double-free.
- Indicator preservation: `param_ind` is kept until the dynamic state is closed because OCI may still reference it.

```mermaid
flowchart TD
    Try["PG_TRY block"] --> PrepareDyn["oraclePrepareDynamic"]
    PrepareDyn --> StartDyn["oracleStartDynamic"]
    StartDyn --> FetchLoop["oracleFetchDynamic"]
    FetchLoop --> Convert["BuildTupleFromCStrings"]
    Convert --> Success["SRF_RETURN_NEXT"]
    Success --> EndTry["PG_END_TRY"]
    PrepareDyn --> Catch["PG_CATCH"]
    StartDyn --> Catch
    FetchLoop --> Catch
    Convert --> Catch
    Catch --> CloseDyn{"state != NULL?"}
    CloseDyn -->|Yes| CloseState["oracleCloseDynamic"]
    CloseDyn -->|No| CloseStmt["oracleCloseStatement"]
    CloseState --> FreeSession["free session"]
    CloseStmt --> FreeSession
    FreeSession --> ReThrow["PG_RE_THROW"]
```

**Diagram sources**
- [oracle_fdw.c:915-1005](file://oracle_fdw.c#L915-L1005)
- [oracle_fdw.c:1005-1130](file://oracle_fdw.c#L1005-L1130)

**Section sources**
- [oracle_fdw.c:915-1130](file://oracle_fdw.c#L915-L1130)
- [oracle_utils.c:3476-3478](file://oracle_utils.c#L3476-L3478)

### Security Considerations
Dynamic SQL execution is powerful but inherently risky:

#### SQL Injection Risk
The statement string is sent directly to Oracle for preparation. Although bind parameters protect the values passed through `:1`, `:2`, etc., the statement structure itself is not validated beyond placeholder syntax. Malicious user-controlled SQL fragments can still influence query structure, object names, or control flow.

Recommended mitigation strategies include:

- Restrict `EXECUTE` privileges on `oracle_query`, `oracle_scalar`, and related functions to trusted roles.
- Validate the statement pattern on the PostgreSQL side before execution.
- Avoid concatenating untrusted identifiers directly into the statement.
- Use whitelisted table names, column lists, and allowed operators where possible.
- Prefer fixed templates with only value-level parameters.

#### Parameter Validation Strategies
Because all bind variables are bound as `SQLT_STR`, the wrapper does not enforce PostgreSQL-native type safety:

- Validate numeric ranges in PostgreSQL before binding.
- Normalize dates and timestamps to a format compatible with the target Oracle session.
- Validate UUIDs, booleans, enums, and domain-specific formats explicitly.
- Enforce maximum lengths to avoid oversized Oracle bind variables.
- Treat empty strings carefully: Oracle semantics differ from PostgreSQL semantics for empty strings versus `NULL`.

#### Input Sanitization Best Practices
- Do not embed untrusted identifiers in the SQL string.
- Do not rely solely on placeholder validation to prevent injection.
- Escape or validate user input at the application boundary.
- Log parameter metadata without logging sensitive values.
- Audit who can execute dynamic SQL against sensitive schemas.

#### Privilege Model
The extension revokes these dynamic functions from `PUBLIC`. Applications should grant `EXECUTE` explicitly to roles that need them. This reduces the attack surface compared to allowing every database role to run arbitrary SQL on Oracle.

**Section sources**
- [doc/usage-examples.md:27-47](file://doc/usage-examples.md#L27-L47)
- [CHANGELOG:83-93](file://CHANGELOG#L83-L93)
- [REVIEW_feature-oracle-query_f6bac80.md:32-46](file://REVIEW_feature-oracle-query_f6bac80.md#L32-L46)

### Known Limitations

#### Embedded NUL Byte Rejection
Values containing an embedded NUL byte are rejected rather than silently truncated. The validation checks the returned value length and reports an invalid text representation error.

#### RAW Type Conversion Issue
When a result column is declared as `bytea`, the implementation detects `RAW` columns and prefixes the hex string with `\x` so that PostgreSQL’s `bytea` input function interprets it as binary data. If the column is declared as `text`, the hex representation is returned as ASCII characters. Incorrect declaration leads to misinterpreted binary data.

#### String-Based Bind Variables
There is no automatic conversion from `text[]` to native Oracle types. All input bind variables are strings. Correctness depends on Oracle’s string-to-target-type conversion and session configuration.

#### Result Size Limits
Individual result values cannot exceed the limit imposed by OCI’s 16-bit length field. Wide columns are detected during describe, and the total buffer budget is capped by reducing prefetch size. Columns wider than the supported limit are rejected with guidance to cast them to shorter representations.

**Section sources**
- [oracle_fdw.c:822-830](file://oracle_fdw.c#L822-L830)
- [oracle_fdw.c:1035-1070](file://oracle_fdw.c#L1035-L1070)
- [oracle_utils.c:3285-3320](file://oracle_utils.c#L3285-L3320)
- [REVIEW_feature-oracle-query.md:188-195](file://REVIEW_feature-oracle-query.md#L188-L195)
- [CHANGELOG:31-35](file://CHANGELOG#L31-L35)

## Dependency Analysis
The following diagram shows how the primary files depend on each other for parameter binding and dynamic query execution.

```mermaid
graph LR
    FDW["oracle_fdw.c"] --> Header["oracle_fdw.h"]
    FDW --> Utils["oracle_utils.c"]
    Utils --> Header
    Utils --> OCI["Oracle Client Library"]
    FDW --> PG["PostgreSQL Runtime"]
```

**Diagram sources**
- [oracle_fdw.c:780-1130](file://oracle_fdw.c#L780-L1130)
- [oracle_utils.c:2918-3320](file://oracle_utils.c#L2918-L3320)
- [oracle_fdw.h:70-120](file://oracle_fdw.h#L70-L120)

**Section sources**
- [oracle_fdw.c:780-1130](file://oracle_fdw.c#L780-L1130)
- [oracle_utils.c:2918-3320](file://oracle_utils.c#L2918-L3320)
- [oracle_fdw.h:70-120](file://oracle_fdw.h#L70-L120)

## Performance Considerations

### Statement Preparation
Each call to `oracle_query` or `oracle_scalar` prepares the statement through OCI. There is no general statement cache keyed on the statement text in the analyzed code paths. Therefore, repeated executions of the same statement incur prepare overhead.

Recommendations:

- Reuse prepared statements at the application level when feasible.
- Avoid constructing unique statements per row; prefer stable templates with bind parameters.
- Monitor Oracle cursor limits if many distinct statements are prepared.

### Bind Variable Efficiency
Binding parameters as `SQLT_STR` avoids complex per-parameter type marshaling on the PostgreSQL side. However, Oracle must convert each string to the target column type at execute time. This is efficient enough for most cases but can add CPU cost for large numbers of parameters or high-frequency queries.

### Parameter Marshaling Overhead
The parameter array is fully scanned to build a `char**`, and each element is converted to a C string. This is linear in the number of parameters and total text length. For very large parameter arrays, consider batching or reducing the number of bind variables.

### Prefetch and Buffer Budget
The implementation calculates a buffer size for each result column and reduces prefetch so that the total buffer budget stays within a configurable limit. This prevents excessive memory use for wide results but may increase round trips for large result sets.

### Remote Materialization
`oracle_query` materializes the complete result before PostgreSQL applies `LIMIT` or `OFFSET`. To reduce remote work, apply row limiting, filtering, or aggregation on the Oracle side.

```mermaid
flowchart TD
    RowSize["Sum of result buffer sizes"] --> Budget["ORACLE_DYN_MAX_BUFFER"]
    Budget --> PrefetchCalc{"Prefetch fits budget?"}
    PrefetchCalc -->|No| Reduce["Reduce prefetch"]
    PrefetchCalc -->|Yes| Keep["Keep requested prefetch"]
    Reduce --> Fetch["Fetch fewer rows per batch"]
    Keep --> Fetch
```

**Diagram sources**
- [oracle_utils.c:3285-3320](file://oracle_utils.c#L3285-L3320)

**Section sources**
- [oracle_utils.c:3285-3320](file://oracle_utils.c#L3285-L3320)
- [doc/usage-examples.md:128-145](file://doc/usage-examples.md#L128-L145)

## Troubleshooting Guide

### Common Error Scenarios

| Symptom | Likely Cause | Resolution |
|---|---|---|
| Missing bind variable error | Placeholder count does not match `params[]` | Ensure placeholders are `:1`, `:2`, ..., `:N`, consecutive, and the array length matches. |
| Illegal variable name/number | Named placeholder or non-consecutive numbering | Replace named placeholders with positional ones and remove gaps. |
| Not a query error | Statement is DML or PL/SQL without a result | Use `oracle_execute` for DDL/DML without rows or `oracle_exec` for blocks with a result bind. |
| Column count mismatch | Column definition list does not match select list | Align PostgreSQL column definitions with the remote query’s select list. |
| Embedded NUL byte error | Oracle returned a value containing `CHR(0)` | Remove the NUL byte on the Oracle side using `REPLACE` or `CAST`. |
| Wrong binary data for `bytea` | `RAW` column declared as `bytea` but conversion path not applied | Declare correctly or cast the column to `text` when expecting hex strings. |
| Out-of-memory or wide column error | Result column too wide for dynamic query buffer | Cast the column to a shorter representation. |
| Cursor exhaustion | Many open statements without cleanup | Ensure proper cleanup paths; review error scenarios and connection/session lifetime. |

### Debugging Techniques
- Verify the placeholder pattern independently before calling `oracle_query`.
- Compare the number of placeholders with the length of `params[]`.
- Test the statement in an Oracle client with explicit bind values.
- Inspect Oracle error messages; the implementation preserves Oracle details where available.
- Confirm that the column definition list matches the remote select list exactly.
- For binary data, verify whether the target column is `text` or `bytea`.
- For interval and numeric conversions, check Oracle session NLS and numeric formatting.

**Section sources**
- [doc/usage-examples.md:108-145](file://doc/usage-examples.md#L108-L145)
- [CHANGELOG:57-60](file://CHANGELOG#L57-L60)
- [oracle_fdw.c:822-830](file://oracle_fdw.c#L822-L830)
- [oracle_fdw.c:965-1005](file://oracle_fdw.c#L965-L1005)
- [oracle_utils.c:2918-3320](file://oracle_utils.c#L2918-L3320)

## Conclusion
The dynamic query parameter binding mechanism in oracle_fdw centers on positional placeholders `:1`, `:2`, ..., `:N`, a strict consecutive numbering rule, placeholder repetition, rejection of named placeholders, and cross-checked bind counts. Parameters are supplied as `text[]`, converted to C strings, and bound as Oracle string variables. This design is simple and secure against value-based SQL injection, but it requires careful application-level validation because statement structure is not protected by bind variables.

Memory management uses PostgreSQL’s SRF lifecycle, cleanup callbacks, and `PG_TRY`/`PG_CATCH` to close OCI statement handles and free sessions reliably. Performance relies on controlled prefetching and string-based result buffers, with explicit handling for `RAW` and interval conversions. The main operational risks are SQL injection through untrusted statement text, incorrect placeholder usage, insufficient parameter validation, and type mismatches between Oracle’s string bindings and PostgreSQL’s expected types. Proper privilege scoping, input validation, and careful column definition lists are essential for safe and predictable operation.