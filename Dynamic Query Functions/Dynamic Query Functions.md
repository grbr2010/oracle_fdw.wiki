# Dynamic Query Functions

<cite>
**Referenced Files in This Document**
- [README.oracle_fdw](file://README.oracle_fdw)
- [REVIEW_feature-oracle-query.md](file://REVIEW_feature-oracle-query.md)
- [REVIEW_feature-oracle-query_f6bac80.md](file://REVIEW_feature-oracle-query_f6bac80.md)
- [doc/usage-examples.md](file://doc/usage-examples.md)
- [oracle_fdw.c](file://oracle_fdw.c)
- [oracle_utils.c](file://oracle_utils.c)
- [sql/oracle_fdw.sql](file://sql/oracle_fdw.sql)
- [expected/oracle_fdw.out](file://expected/oracle_fdw.out)
</cite>

## Table of Contents
1. Introduction
2. Project Structure
3. Core Components
4. Architecture Overview
5. Detailed Component Analysis
6. Dependency Analysis
7. Performance Considerations
8. Troubleshooting Guide
9. Security Implications and Best Practices
10. Conclusion

## Introduction
This document explains the dynamic query functions added by the `feature/oracle-query` branch of oracle_fdw:

- `oracle_query(server, stmt, params)` executes arbitrary Oracle SQL that returns a result set and streams rows back as a PostgreSQL table-valued function.
- `oracle_scalar(server, stmt, params)` executes an Oracle statement that returns a single value and returns the first column of the first row as text.

These functions are intended for calling remote functions or selecting data through Oracle when the existing foreign-table scan path is not sufficient. They share connection handling with the rest of oracle_fdw, use positional bind parameters, and rely on Oracle’s string representation of values for conversion into PostgreSQL types.

The fork also provides related functions such as `oracle_execute`, `oracle_call`, and `oracle_exec`; this document focuses on `oracle_query` and `oracle_scalar` while noting important differences where relevant.

**Section sources**
- [README.oracle_fdw:7-13](file://README.oracle_fdw#L7-L13)
- [README.oracle_fdw:100-180](file://README.oracle_fdw#L100-L180)

## Project Structure
The dynamic query functionality spans C implementation, SQL registration, usage documentation, regression tests, and expected output files:

| Area | Relevant files | Responsibility |
|---|---|---|
| C entry points | `oracle_fdw.c` | `oracle_query`, `oracle_scalar`, parameter parsing, SRF lifecycle, error handling, type conversions |
| OCI helpers | `oracle_utils.c` | Statement preparation, binding, fetching, placeholder validation, block preparation |
| SQL extension scripts | `sql/oracle_fdw.sql` | Regression setup, DDL/DML creation, initial data |
| Documentation | `README.oracle_fdw`, `doc/usage-examples.md` | Function descriptions, examples, security notes |
| Expected test output | `expected/oracle_fdw.out` | Regression baseline including new dynamic query behavior |
| Reviews | `REVIEW_feature-oracle-query.md`, `REVIEW_feature-oracle-query_f6bac80.md` | Known limitations, security assessment, correctness issues |

```mermaid
graph TB
    User["PostgreSQL Client"] --> PGCalls["PostgreSQL Calls<br/>oracle_query / oracle_scalar"]
    PGCalls --> FDWCore["oracle_fdw.c"]
    FDWCore --> ParamParsing["Parameter Parsing"]
    FDWCore --> ConnPool["Connection Pooling<br/>oracleConnectServer"]
    FDWCore --> OCIPrepare["Statement Preparation<br/>oraclePrepareDynamic"]
    OCIPrepare --> OCIExec["Execution and Fetching<br/>oracleFetchDynamic"]
    OCIExec --> TypeConv["Type Conversion<br/>RAW, INTERVAL, NUMBER"]
    TypeConv --> Result["PostgreSQL Result Set or Scalar Value"]
```

**Diagram sources**
- [oracle_fdw.c:820-1160](file://oracle_fdw.c#L820-L1160)
- [oracle_utils.c:2330-2470](file://oracle_utils.c#L2330-L2470)

**Section sources**
- [README.oracle_fdw:100-180](file://README.oracle_fdw#L100-L180)
- [doc/usage-examples.md:1-40](file://doc/usage-examples.md#L1-L40)

## Core Components
### `oracle_query(server, stmt, params)`
`oracle_query` is a set-returning function. It requires a column definition list at the call site because the actual Oracle columns are not known until the statement is prepared remotely. The function:

- Validates that server and statement arguments are not NULL.
- Requires a composite return type derived from the column definition list.
- Connects to the configured Oracle server using the shared connection mechanism.
- Prepares the statement, describes all result columns, and cross-checks the number of returned columns against the declared column definition list.
- Starts execution and fetches rows one by one.
- Converts Oracle string representations into PostgreSQL values using the declared column types.
- Handles special cases such as RAW bytes, negative `INTERVAL DAY TO SECOND`, and Oracle infinity/NaN numeric representations.
- Cleans up statement handles, sessions, and memory contexts on normal completion, early termination, cancellation, or error.

Key characteristics:

| Aspect | Behavior |
|---|---|
| Return model | `SETOF record` with user-declared column types |
| Parameter model | Positional bind parameters `:1`, `:2`, ... passed as `text[]` |
| Row delivery | Streaming per row via PostgreSQL SRF |
| Column validation | Remote column count must match the column definition list |
| Supported Oracle types | Types with sensible string representation; LOBs and LONG should be cast explicitly on the Oracle side |
| Memory model | Per-call memory context with cleanup callback for early termination |

**Section sources**
- [README.oracle_fdw:120-180](file://README.oracle_fdw#L120-L180)
- [oracle_fdw.c:840-1120](file://oracle_fdw.c#L840-L1120)

### `oracle_scalar(server, stmt, params)`
`oracle_scalar` is designed for calling remote scalar functions or retrieving a single value. It:

- Returns the first column of the first result row as text.
- Returns NULL if there are no rows or the first value is NULL.
- Defines only the first column and stops fetching after the first row.
- Avoids converting later columns or rows, so errors or unsupported types beyond the first column do not affect the call.
- Reuses the same parameter binding mechanism as `oracle_query`.

Typical use cases include replacing dblink-style function calls in assignments and WHERE conditions.

**Section sources**
- [README.oracle_fdw:140-180](file://README.oracle_fdw#L140-L180)
- [doc/usage-examples.md:120-160](file://doc/usage-examples.md#L120-L160)
- [oracle_fdw.c:1080-1160](file://oracle_fdw.c#L1080-L1160)

## Architecture Overview
At a high level, both functions follow the same general flow but differ in result consumption:

```mermaid
sequenceDiagram
    participant Client as "PostgreSQL Client"
    participant PG as "PostgreSQL Server"
    participant FDW as "oracle_fdw.c"
    participant Session as "Oracle Session"
    participant OCI as "Oracle Client Library"

    Client->>PG: Call oracle_query or oracle_scalar
    PG->>FDW: Parse arguments and validate server/statement
    FDW->>Session: oracleConnectServer()
    FDW->>OCI: Prepare statement and describe columns
    OCI-->>FDW: Column metadata and bind information
    FDW->>OCI: Start execution
    OCI-->>FDW: First row or no-data signal

    alt oracle_query
        FDW->>FDW: Convert each column to declared PostgreSQL type
        FDW-->>PG: Return next row via SRF
        Note over FDW,OCI: Repeat fetch until no more rows
    else oracle_scalar
        FDW->>FDW: Convert first column to text
        FDW-->>PG: Return single text value or NULL
    end

    FDW->>OCI: Close statement and release resources
```

**Diagram sources**
- [oracle_fdw.c:840-1160](file://oracle_fdw.c#L840-L1160)
- [oracle_utils.c:2330-2470](file://oracle_utils.c#L2330-L2470)

## Detailed Component Analysis

### Parameter Binding Mechanism
Parameters are passed as a PostgreSQL `text[]` array and bound positionally as `:1`, `:2`, ..., `:N`:

- A `NULL` element binds SQL `NULL`.
- Non-`NULL` elements are passed as strings and interpreted by Oracle according to the Oracle-side expression.
- Placeholders must be consecutive.
- Named placeholders such as `:name` are rejected for queries.
- The number of placeholders is cross-checked against the bind count reported by Oracle.
- For PL/SQL blocks used by other functions, the convention is different: `:p0` is the output bind and inputs are `:p1` through `:pN`.

```mermaid
flowchart TD
    Start(["Function Entry"]) --> ReadParams["Read params text[]"]
    ReadParams --> CountParams["Count parameters"]
    CountParams --> ValidatePlaceholders{"Placeholders valid?"}
    ValidatePlaceholders -->|No| Error["Reject named or non-consecutive placeholders"]
    ValidatePlaceholders -->|Yes| BindNulls["Bind NULL array elements as SQL NULL"]
    BindNulls --> BindValues["Bind non-NULL elements as Oracle strings"]
    BindValues --> CrossCheck["Cross-check placeholder count vs Oracle bind count"]
    CrossCheck --> Execute["Execute statement"]
```

**Diagram sources**
- [oracle_fdw.c:860-920](file://oracle_fdw.c#L860-L920)
- [oracle_utils.c:2330-2470](file://oracle_utils.c#L2330-L2470)

**Section sources**
- [README.oracle_fdw:150-180](file://README.oracle_fdw#L150-L180)
- [doc/usage-examples.md:80-120](file://doc/usage-examples.md#L80-L120)

### Result Set Processing and Memory Management
`oracle_query` processes results row by row:

1. The first call initializes the SRF, allocates the query state, parses parameters, connects to Oracle, prepares the statement, checks column count, and starts execution.
2. Each subsequent call fetches one row, converts its columns, builds a tuple, and returns it.
3. When no more rows are available, it closes the dynamic query, frees the session, marks the state as done, and signals completion.
4. If the consumer stops early or the query is canceled, a registered cleanup callback closes the statement and frees the session.

Important details:

- The complete result is materialized before PostgreSQL applies `LIMIT` or `OFFSET`. To reduce work on Oracle, restrict the remote statement itself with `ROWNUM`, `FETCH FIRST ... ROWS ONLY`, or a `WHERE` condition.
- Only data types with a sensible string representation are supported directly. LOBs, LONG, and user-defined types should be cast explicitly on the Oracle side.
- A result column must not be declared wider than 16383 characters.
- Values containing an embedded NUL byte are rejected.
- RAW columns transferred as hex strings receive the `\x` prefix when the target type is `bytea`.
- Negative `INTERVAL DAY TO SECOND` values are rewritten so PostgreSQL can parse them correctly.
- Oracle infinity and NaN numeric representations are converted to `inf`, `-inf`, or `Nan`.

```mermaid
flowchart TD
    Init["SRF First Call<br/>Initialize State"] --> Prepare["Prepare Statement<br/>Describe Columns"]
    Prepare --> CheckCols{"Column Count Matches?"}
    CheckCols -->|No| ColError["Raise Column Mismatch Error"]
    CheckCols -->|Yes| Start["Start Execution"]
    Start --> Fetch["Fetch Next Row"]
    Fetch --> MoreRows{"More Rows?"}
    MoreRows -->|Yes| Convert["Convert Columns<br/>Handle RAW, INTERVAL, Infinity"]
    Convert --> BuildTuple["Build PostgreSQL Tuple"]
    BuildTuple --> ReturnNext["Return Next Row"]
    ReturnNext --> Fetch
    MoreRows -->|No| CloseQuery["Close Dynamic Query<br/>Free Session"]
    CloseQuery --> Done["Return Done"]
```

**Diagram sources**
- [oracle_fdw.c:860-1120](file://oracle_fdw.c#L860-L1120)

**Section sources**
- [doc/usage-examples.md:80-120](file://doc/usage-examples.md#L80-L120)
- [oracle_fdw.c:860-1120](file://oracle_fdw.c#L860-L1120)

### Error Handling and Exception Propagation
Both functions use PostgreSQL’s `PG_TRY`/`PG_CATCH` pattern:

- Argument validation raises errors when server or statement is NULL.
- Missing column definition list raises a datatype mismatch error.
- Remote column count mismatches raise an explicit error before execution.
- OCI failures during prepare, execute, or fetch are converted into detailed PostgreSQL errors with Oracle message text preserved.
- Errors during type conversion close the remote cursor so it does not remain open until transaction end.
- Cleanup paths ensure statement handles and sessions are released even when exceptions occur.

Known error-related observations from reviews:

- Statement-handle leaks can occur when preparation fails inside subtransactions without proper cleanup.
- Suppressing certain Oracle savepoint errors can leave outer savepoint state broken after implicit DDL commits.
- Some functions connect and start remote transactions before validating input, which can mask validation errors behind connection overhead.

**Section sources**
- [oracle_fdw.c:860-1160](file://oracle_fdw.c#L860-L1160)
- [REVIEW_feature-oracle-query.md:150-200](file://REVIEW_feature-oracle-query.md#L150-L200)
- [REVIEW_feature-oracle-query_f6bac80.md:60-120](file://REVIEW_feature-oracle-query_f6bac80.md#L60-L120)

### Common Use Cases and Examples
The repository includes practical examples for setting up the extension, creating servers, granting privileges, and using the dynamic functions. Representative patterns include:

| Use case | Recommended function | Notes |
|---|---|---|
| Generate a dynamic report from a remote SELECT | `oracle_query` | Declare column types; push filtering and limiting to Oracle when possible |
| Call a read-only remote function in an assignment or WHERE clause | `oracle_scalar` | Returns text; cast to required PostgreSQL type |
| Execute DDL or DML without returning rows | `oracle_execute` | Not covered in detail here; Oracle DDL issues implicit COMMIT |
| Call a remote function that may modify data | `oracle_call` | Uses PL/SQL block with OUT bind; not part of the current two-function focus |
| Execute arbitrary PL/SQL blocks | `oracle_exec` | Uses PL/SQL block with IN/OUT binds; not part of the current two-function focus |

Examples in the documentation show:

- Basic `oracle_query` with generated rows and typed columns.
- Positional bind parameters with `ARRAY['hello', 'world']`.
- `oracle_scalar` returning a computed value.
- Granting `EXECUTE` to application roles instead of leaving dynamic functions public.

**Section sources**
- [doc/usage-examples.md:1-40](file://doc/usage-examples.md#L1-L40)
- [doc/usage-examples.md:80-160](file://doc/usage-examples.md#L80-L160)

## Dependency Analysis
The dynamic query functions depend on several layers:

```mermaid
graph LR
    SQLAPI["SQL API<br/>oracle_query / oracle_scalar"] --> CEntry["C Entry Points<br/>oracle_fdw.c"]
    CEntry --> ParamParse["Parameter Array Parser"]
    CEntry --> Conn["oracleConnectServer"]
    Conn --> Session["oracleGetSession"]
    CEntry --> Dyn["Dynamic Query Helpers<br/>oraclePrepareDynamic / oracleFetchDynamic / oracleCloseDynamic"]
    Dyn --> OCI["Oracle Client Library"]
    CEntry --> TypeHelpers["Encoding and Type Helpers<br/>oracleVerifyEncoding / RAW / INTERVAL / NUMBER"]
```

Key relationships:

- Both functions call `oracleConnectServer`, which shares the process-global OCI cache and active remote transaction with FDW table scans.
- `oracle_query` uses the full dynamic query pipeline: prepare, describe, start, fetch, close.
- `oracle_scalar` uses the same pipeline but defines only the first column and fetches only one row.
- Parameter parsing is shared between the dynamic functions and other PL/SQL-oriented functions.
- Encoding validation ensures returned strings are valid database encoding and contain no embedded NUL bytes.

**Diagram sources**
- [oracle_fdw.c:820-1160](file://oracle_fdw.c#L820-L1160)
- [oracle_utils.c:2330-2470](file://oracle_utils.c#L2330-L2470)

**Section sources**
- [REVIEW_feature-oracle-query_f6bac80.md:20-40](file://REVIEW_feature-oracle-query_f6bac80.md#L20-L40)

## Performance Considerations
### Statement Preparation and Connection Reuse
- Connection reuse is provided by the shared OCI cache accessed through `oracleConnectServer`.
- Statement preparation occurs once per dynamic query call.
- For large result sets, avoid constructing statements that return excessive data; filter, limit, or paginate on the Oracle side.

### Result Buffering
- `oracle_query` streams rows through the PostgreSQL SRF, but the complete result is materialized before PostgreSQL applies `LIMIT` or `OFFSET`.
- For very large datasets, prefer remote pagination:
  - Use `ROWNUM` or Oracle windowing constructs.
  - Use `FETCH FIRST ... ROWS ONLY` where appropriate.
  - Apply selective `WHERE` clauses to reduce network transfer and conversion work.

### Memory Management
- Per-call memory contexts and cleanup callbacks help prevent resource leaks when consumers stop early.
- RAW, INTERVAL, and numeric conversions allocate temporary strings before building tuples.
- Returning large text values from `oracle_scalar` creates a PostgreSQL text object.

### Data-Type Conversion Cost
- All selected columns are described and fetched as strings, then converted to PostgreSQL types.
- Explicit casting on the Oracle side reduces conversion ambiguity and cost for complex types.
- Unsupported or ambiguous types should be cast explicitly to VARCHAR2, CHAR, DATE, TIMESTAMP, or similar string-friendly Oracle types.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
### Diagnosing Column Definition List Issues
Symptoms:
- Error requiring a column definition list.
- Error reporting that the remote query returned a different number of columns than declared.

Actions:
- Always add `AS t(col1 type, col2 type, ...)` to `oracle_query`.
- Ensure the select list order matches the declared column order.
- Verify that Oracle-side expressions produce the expected number of columns.

**Section sources**
- [oracle_fdw.c:870-940](file://oracle_fdw.c#L870-L940)

### Diagnosing Parameter Binding Issues
Symptoms:
- Placeholder count mismatch.
- Named placeholders rejected.
- Unexpected NULL behavior.

Actions:
- Use positional placeholders `:1`, `:2`, ... for `oracle_query`.
- Ensure placeholders are consecutive.
- Use `NULL` array elements for SQL `NULL`.
- Remember that parameter values are strings interpreted by Oracle.

**Section sources**
- [README.oracle_fdw:150-180](file://README.oracle_fdw#L150-L180)
- [doc/usage-examples.md:80-120](file://doc/usage-examples.md#L80-L120)

### Diagnosing Large or Complex Result Sets
Symptoms:
- High memory usage.
- Slow performance under `LIMIT`.
- Conversion errors for unsupported types.

Actions:
- Restrict the remote statement with `ROWNUM`, `FETCH FIRST`, or `WHERE`.
- Cast LOBs, LONG, and user-defined types explicitly on Oracle.
- Avoid declaring columns wider than 16383 characters.
- For binary data, declare RAW columns as `bytea` and verify hex representation.

**Section sources**
- [doc/usage-examples.md:80-120](file://doc/usage-examples.md#L80-L120)
- [REVIEW_feature-oracle-query.md:170-200](file://REVIEW_feature-oracle-query.md#L170-L200)

### Diagnosing Transaction and Savepoint Problems
Symptoms:
- Changes appear committed unexpectedly.
- Savepoints cannot be rolled back.
- Remote DDL breaks nested transaction expectations.

Actions:
- Be aware that Oracle DDL issues implicit COMMIT.
- Avoid mixing remote DDL with multi-statement transaction rollback expectations.
- Treat `oracle_query` and `oracle_scalar` as executing within the Oracle transaction established by the shared session.
- Review known subtransaction and savepoint limitations documented in the review files.

**Section sources**
- [REVIEW_feature-oracle-query.md:150-200](file://REVIEW_feature-oracle-query.md#L150-L200)
- [REVIEW_feature-oracle-query_f6bac80.md:120-190](file://REVIEW_feature-oracle-query_f6bac80.md#L120-L190)

## Security Implications and Best Practices
### Trust Model
`oracle_query` and `oracle_scalar` execute arbitrary SQL against Oracle using the credentials configured in the PostgreSQL user mapping. Therefore:

- Only trusted roles should have `EXECUTE` on these functions.
- Untrusted callers should not have access to Oracle user mappings.
- Statements should be constructed by application logic or stored procedures rather than directly from untrusted user input.

### Privilege Management
The extension revokes `EXECUTE` from `PUBLIC` for the new dynamic functions. Administrators should grant `EXECUTE` explicitly to application roles.

### Input Validation and Sanitization
- Prefer bind parameters for all dynamic values.
- Do not concatenate user input into SQL strings.
- Validate placeholder counts and types before execution.
- Reject unexpected named placeholders for `oracle_query`.
- Validate lengths and encodings of parameter values.
- Guard against embedded NUL bytes and invalid multibyte sequences.

### Read-Only Transactions
Be cautious when running dynamic queries inside PostgreSQL `READ ONLY` transactions. Existing code has known issues where connection setup and transaction state may not fully enforce read-only semantics for all dynamic functions.

**Section sources**
- [doc/usage-examples.md:20-40](file://doc/usage-examples.md#L20-L40)
- [REVIEW_feature-oracle-query_f6bac80.md:40-80](file://REVIEW_feature-oracle-query_f6bac80.md#L40-L80)

## Conclusion
`oracle_query` and `oracle_scalar` extend oracle_fdw with direct dynamic SQL execution against Oracle:

- Use `oracle_query` for result sets with declared column types.
- Use `oracle_scalar` for single-value Oracle function calls.
- Rely on positional bind parameters for safe, string-based parameter binding.
- Manage large results by pushing filtering and limiting to Oracle.
- Handle errors carefully and inspect Oracle error messages preserved in PostgreSQL error detail.
- Apply strict privilege controls because these functions execute arbitrary SQL with the mapped Oracle credentials.

For scenarios involving PL/SQL blocks, functions with DML, or procedures with OUT parameters, the broader feature set includes `oracle_call` and `oracle_exec`, but those are outside the scope of this document. The reviewed branch provides strong foundations for dynamic querying while carrying known correctness, security, and transaction-handling caveats that administrators and developers should understand before production use.