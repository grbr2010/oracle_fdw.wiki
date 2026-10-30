# oracle_scalar() Function

<cite>
**Referenced Files in This Document**
- [oracle_fdw.c](file://oracle_fdw.c)
- [oracle_fdw.h](file://oracle_fdw.h)
- [oracle_utils.c](file://oracle_utils.c)
- [oracle_fdw--1.2--1.3.sql](file://oracle_fdw--1.2--1.3.sql)
- [oracle_fdw--1.3.sql](file://oracle_fdw--1.3.sql)
- [sql/oracle_fdw.sql](file://sql/oracle_fdw.sql)
- [doc/usage-examples.md](file://doc/usage-examples.md)
- [REVIEW_feature-oracle-query.md](file://REVIEW_feature-oracle-query.md)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Function Signature and Purpose](#function-signature-and-purpose)
3. [Parameter Binding Mechanism](#parameter-binding-mechanism)
4. [Return Value Semantics](#return-value-semantics)
5. [Processing Flow](#processing-flow)
6. [Use Cases](#use-cases)
7. [Concrete Examples](#concrete-examples)
8. [Limitations](#limitations)
9. [Performance Considerations](#performance-considerations)
10. [Error Handling and Failure Scenarios](#error-handling-and-failure-scenarios)
11. [When to Use oracle_scalar Instead of oracle_query](#when-to-use-oracle_scalar-instead-of-oracle_query)
12. [Conclusion](#conclusion)

## Introduction
`oracle_scalar()` is a PostgreSQL function provided by the `oracle_fdw` extension that executes an Oracle SQL statement on a configured foreign server and returns a single text value. It is intended for simple scalar retrieval, such as dblink-style calls to Oracle functions from WHERE clauses, assignment expressions, or scalar subqueries.

Unlike general table scans through foreign tables, this function accepts arbitrary SQL text and binds positional parameters directly through a PostgreSQL `text[]` array. Its return type is always `text`, so callers must cast the result when they need numeric, date, timestamp, boolean, or other PostgreSQL types.

The implementation prepares the statement on the remote Oracle session, defines only the first column as a string, fetches at most one row, and then closes the dynamic query before returning. Errors raised by Oracle are propagated to PostgreSQL with their original error details.

## Function Signature and Purpose
The function is defined as:

| Parameter | Type | Default | Meaning |
|---|---|---:|---|
| `server` | `name` | none | Name of the Oracle foreign server configured in PostgreSQL. |
| `statement` | `text` | none | A complete Oracle SQL statement executed against the connected Oracle database. |
| `params` | `text[]` | `NULL` | An optional one-dimensional array of parameter values. |

It returns `text`.

```mermaid
flowchart TD
    Start(["Call oracle_scalar(server, statement, params)"]) --> Validate["Validate server and statement arguments"]
    Validate --> ParseParams["Parse params text[] into C string array"]
    ParseParams --> Connect["Connect to Oracle using the named server"]
    Connect --> Prepare["Prepare the Oracle statement with positional placeholders"]
    Prepare --> DefineFirst["Define only the first result column as a string"]
    DefineFirst --> Execute["Start execution and fetch one row"]
    Execute --> HasRow{"First row exists?"}
    HasRow -->|No| ReturnNull["Return NULL"]
    HasRow -->|Yes| CheckValue{"First column is non-NULL?"}
    CheckValue -->|No| ReturnNull
    CheckValue -->|Yes| Convert["Convert first column text to PostgreSQL text"]
    Convert --> Close["Close the dynamic query and release resources"]
    ReturnNull --> Close
    Close --> End(["Return text or NULL"])
```

**Diagram sources**
- [oracle_fdw.c:1082-1159](file://oracle_fdw.c#L1082-L1159)
- [oracle_fdw.c:782-818](file://oracle_fdw.c#L782-L818)
- [oracle_fdw.h:274-277](file://oracle_fdw.h#L274-L277)

**Section sources**
- [oracle_fdw--1.2--1.3.sql:9-36](file://oracle_fdw--1.2--1.3.sql#L9-L36)
- [oracle_fdw--1.3.sql:44-71](file://oracle_fdw--1.3.sql#L44-L71)
- [oracle_fdw.c:310-320](file://oracle_fdw.c#L310-L320)
- [oracle_fdw.c:1082-1159](file://oracle_fdw.c#L1082-L1159)

## Parameter Binding Mechanism
### Positional Placeholders
Placeholders in the statement use Oracle’s positional syntax: `:1`, `:2`, `:3`, and so on. The position corresponds to the element index in the `params` array, starting at 1.

Important rules:
- Placeholders must be consecutive, beginning with `:1`.
- Repeating the same placeholder is allowed.
- Named placeholders such as `:name` are not supported.
- Placeholders inside quoted string literals or comments are not treated as bind parameters.
- The number of placeholders is cross-checked against the count reported by Oracle after parsing.

### Parameter Array Handling
The `params` argument is processed by `parseParamArray()`:

1. If `params` is `NULL`, no bind parameters are supplied.
2. Multi-dimensional arrays are rejected with an error.
3. Each array element is converted to a C string.
4. A `NULL` array element becomes a SQL `NULL` binding.
5. The resulting pointer array is passed to the dynamic query executor.

This means PostgreSQL does not infer Oracle data types from the array elements; everything is transmitted as text bindings.

```mermaid
flowchart TD
    Input["params text[] or NULL"] --> IsNull{"Is params NULL?"}
    IsNull -->|Yes| NoBind["No bind parameters"]
    IsNull -->|No| OneDim{"Is it one-dimensional?"}
    OneDim -->|No| Error["Reject multi-dimensional array"]
    OneDim -->|Yes| Iterate["Iterate array elements"]
    Iterate --> ElementNull{"Element is NULL?"}
    ElementNull -->|Yes| BindNull["Bind SQL NULL"]
    ElementNull -->|No| CString["Convert to C string"]
    CString --> BindText["Bind as text"]
    BindNull --> Count["Count placeholders and validate"]
    BindText --> Count
    NoBind --> Count
```

**Diagram sources**
- [oracle_fdw.c:782-818](file://oracle_fdw.c#L782-L818)
- [oracle_fdw.c:1104-1110](file://oracle_fdw.c#L1104-L1110)

**Section sources**
- [oracle_fdw.c:782-818](file://oracle_fdw.c#L782-L818)
- [doc/usage-examples.md:85-120](file://doc/usage-examples.md#L85-L120)
- [sql/oracle_fdw.sql:741-999](file://sql/oracle_fdw.sql#L741-L999)

## Return Value Semantics
`oracle_scalar()` returns the first column of the first result row as PostgreSQL `text`.

Return behavior:
- **No rows returned:** returns `NULL`.
- **First column is NULL:** returns `NULL`.
- **First column is non-NULL:** returns its text representation.
- **Subsequent rows:** ignored.
- **Subsequent columns:** ignored.
- **Errors in later rows or unsupported later columns:** do not affect the call because those parts are never fetched or evaluated.

This makes `oracle_scalar()` suitable for safe scalar subqueries where only one value is expected.

```mermaid
flowchart TD
    Fetch["Fetch first row"] --> Exists{"Row exists?"}
    Exists -->|No| NullResult["Return NULL"]
    Exists -->|Yes| FirstCol["Read first column"]
    FirstCol --> ColNull{"First column is NULL?"}
    ColNull -->|Yes| NullResult
    ColNull -->|No| TextResult["Return text value"]
    TextResult --> Done(["Done"])
    NullResult --> Done
```

**Diagram sources**
- [oracle_fdw.c:1126-1141](file://oracle_fdw.c#L1126-L1141)

**Section sources**
- [oracle_fdw.c:1082-1159](file://oracle_fdw.c#L1082-L1159)
- [doc/usage-examples.md:120-150](file://doc/usage-examples.md#L120-L150)

## Processing Flow
At a low level, `oracle_scalar()` performs these steps:

1. Validate that `server` and `statement` are not `NULL`.
2. Convert the PostgreSQL `text` statement to a C string.
3. Parse the optional `params text[]` into a C pointer array.
4. Obtain an Oracle session using `oracleConnectServer()`.
5. Prepare the statement with `oraclePrepareDynamic()`, requesting only the first column to be defined and prefetch disabled.
6. Allocate storage for the defined columns.
7. Start execution with `oracleStartDynamic()`.
8. Attempt one fetch with `oracleFetchDynamic()`.
9. If a row was fetched and the first column is non-NULL, convert it to a PostgreSQL `text`.
10. Close the dynamic query with `oracleCloseDynamic()`.
11. Release the session and return either the text value or `NULL`.

If any step fails, the `PG_TRY`/`PG_CATCH` block ensures the dynamic query or statement is closed and the session is released before re-raising the error.

```mermaid
sequenceDiagram
    participant Caller as "PostgreSQL caller"
    participant Scalar as "oracle_scalar()"
    participant Params as "parseParamArray()"
    participant Session as "Oracle session"
    participant Dynamic as "Dynamic query state"
    
    Caller->>Scalar: Call with server, statement, params
    Scalar->>Scalar: Validate arguments
    Scalar->>Params: Parse params text[]
    Params-->>Scalar: C string array
    Scalar->>Session: oracleConnectServer(server)
    Scalar->>Dynamic: oraclePrepareDynamic(stmt, nparams, prefetch=1, define_cols=1)
    Scalar->>Session: oracleStartDynamic(session, state)
    Scalar->>Dynamic: oracleFetchDynamic(session, state, values)
    alt Row found and first column non-NULL
        Dynamic-->>Scalar: values[0]
        Scalar->>Scalar: cstring_to_text(values[0])
    else Empty or NULL first column
        Dynamic-->>Scalar: no usable value
    end
    Scalar->>Dynamic: oracleCloseDynamic(session, state)
    Scalar-->>Caller: text or NULL
```

**Diagram sources**
- [oracle_fdw.c:1082-1159](file://oracle_fdw.c#L1082-L1159)
- [oracle_fdw.h:274-277](file://oracle_fdw.h#L274-L277)

**Section sources**
- [oracle_fdw.c:1082-1159](file://oracle_fdw.c#L1082-L1159)
- [oracle_fdw.h:274-277](file://oracle_fdw.h#L274-L277)
- [oracle_utils.c:2908-3084](file://oracle_utils.c#L2908-L3084)

## Use Cases
`oracle_scalar()` is appropriate when you need a single value from Oracle without defining a full result set.

Common patterns include:

| Pattern | Description |
|---|---|
| WHERE clause filter | Use the function as a scalar expression in a WHERE condition. |
| Assignment expression | Assign the result to a PL/pgSQL variable. |
| Scalar subquery | Use it inside parentheses as a subquery returning one column and one row. |
| Dblink-style function call | Wrap a remote Oracle function call behind `SELECT ... FROM dual`. |
| Conditional default | Combine with PostgreSQL operators to provide local defaults when the remote value is NULL. |

Because the function executes arbitrary SQL under the credentials of the active user mapping, it should be granted only to trusted roles. Since version 1.3, `oracle_scalar` is revoked from `PUBLIC`.

**Section sources**
- [doc/usage-examples.md:120-150](file://doc/usage-examples.md#L120-L150)
- [doc/usage-examples.md:12-40](file://doc/usage-examples.md#L12-L40)
- [REVIEW_feature-oracle-query.md:145-155](file://REVIEW_feature-oracle-query.md#L145-L155)

## Concrete Examples
The repository includes verified examples demonstrating several categories of scalar usage.

### Numeric Function Calls
A basic arithmetic expression demonstrates that Oracle returns a numeric value as text:

- Example path: [doc/usage-examples.md:120-150](file://doc/usage-examples.md#L120-L150)
- Test path: [sql/oracle_fdw.sql:741-999](file://sql/oracle_fdw.sql#L741-L999)

Callers typically cast the result, for example to `numeric`, `integer`, or `double precision`.

### String Manipulation
Package functions can accept and return strings. The test suite creates a package with a greeting function and calls it through `oracle_scalar()` with a bound parameter.

- Package creation path: [sql/oracle_fdw.sql:741-999](file://sql/oracle_fdw.sql#L741-L999)
- Example path: [doc/usage-examples.md:120-150](file://doc/usage-examples.md#L120-L150)

### Date and Timestamp Operations
Although `oracle_scalar()` itself returns text, it can wrap date-related Oracle functions. When consuming the result, cast to `date`, `timestamp`, or `timestamptz` as needed. The documentation warns that Oracle `DATE` values lose time information when cast directly to PostgreSQL `date`; use `timestamp` if the time component matters.

- Guidance path: [doc/usage-examples.md:100-120](file://doc/usage-examples.md#L100-L120)

### Package Function Invocations
The regression tests create `scott.testpkg` with functions such as `mult`, `greet`, `nvl_len`, and `boom`, then call them through `oracle_scalar()` with positional bind parameters. These examples demonstrate:

- Two-parameter numeric multiplication.
- Single-parameter string greeting.
- NULL handling through `NVL`.
- Empty result sets returning NULL.
- Custom Oracle errors raised by package code.

- Package definition path: [sql/oracle_fdw.sql:741-999](file://sql/oracle_fdw.sql#L741-L999)

### Limiting Behavior Demonstrated by Tests
The test suite shows that:

- Only the first column and first row matter.
- Division-by-zero in later rows does not abort a successful scalar call.
- Unsupported or large columns beyond the first column are ignored.
- A `NULL` result column produces a PostgreSQL `NULL`.
- Statement type detection allows lowercase statements, whitespace, comments, and common table expressions.

- Test paths: [sql/oracle_fdw.sql:741-999](file://sql/oracle_fdw.sql#L741-L999)

**Section sources**
- [doc/usage-examples.md:100-150](file://doc/usage-examples.md#L100-L150)
- [sql/oracle_fdw.sql:741-999](file://sql/oracle_fdw.sql#L741-L999)

## Limitations
### Text-Only Return Type
`oracle_scalar()` always returns `text`. There is no automatic conversion to Oracle or PostgreSQL native types. Callers must explicitly cast the result to the desired PostgreSQL type.

### Lack of Compile-Time Type Safety
Because the function accepts arbitrary SQL text, PostgreSQL cannot verify:

- Whether the Oracle function exists.
- Whether the function signature matches the provided parameters.
- Whether the result has exactly one column.
- Whether the result type matches the caller’s expected PostgreSQL type.

Type checking is deferred to runtime and to Oracle.

### Conversion Overhead
Every non-NULL result travels across the network as a character string and is then converted into a PostgreSQL `text` datum. Additional conversion overhead occurs when the caller casts `text` to another PostgreSQL type.

### Placeholder Restrictions
Named placeholders are not supported. Placeholders must be consecutive and start at 1. Placeholders inside string literals and comments are not bound.

### Not a General Procedure or DML Wrapper
Plain SQL queries cannot execute DML inside Oracle functions invoked from SELECT due to Oracle restrictions such as `ORA-14551`. Procedures with `OUT` parameters also require an anonymous PL/SQL block rather than a plain `SELECT`. Those scenarios belong to the planned `oracle_call` / `oracle_exec` functionality and are outside the scope of `oracle_scalar()`.

**Section sources**
- [doc/usage-examples.md:100-150](file://doc/usage-examples.md#L100-L150)
- [REVIEW_feature-oracle-query.md:112-170](file://REVIEW_feature-oracle-query.md#L112-L170)
- [sql/oracle_fdw.sql:741-999](file://sql/oracle_fdw.sql#L741-L999)

## Performance Considerations
### Single-Row Optimization
`oracle_scalar()` configures the dynamic query with:

- Prefetch disabled.
- Only the first result column defined.
- A single fetch operation.

This reduces unnecessary column definitions and avoids reading additional rows or columns.

### Network Round Trips
Each call establishes or reuses an Oracle session and executes one prepared statement. For repeated scalar calls, consider:

- Using a foreign table scan when retrieving multiple related rows.
- Using `oracle_query()` when multiple rows or columns are needed.
- Avoiding per-row function calls in tight loops when a set-based approach is possible.
- Letting Oracle push down filtering and aggregation where feasible.

### Memory and Resource Management
The function allocates:

- The statement C string.
- The parsed parameter array.
- The dynamic query state.
- The result buffer.
- The returned PostgreSQL text object.

All OCI handles and dynamic query state are closed in normal and error paths. The session is freed but may remain cached by the connection layer.

### Materialization Warning
Although `oracle_scalar()` itself stops after one row, `oracle_query()` materializes its entire result set before PostgreSQL applies `LIMIT` or `OFFSET`. This distinction is important when choosing between the two functions.

**Section sources**
- [oracle_fdw.c:1108-1141](file://oracle_fdw.c#L1108-L1141)
- [doc/usage-examples.md:100-120](file://doc/usage-examples.md#L100-L120)
- [sql/oracle_fdw.sql:741-999](file://sql/oracle_fdw.sql#L741-L999)

## Error Handling and Failure Scenarios
### Argument Validation
If `server` or `statement` is `NULL`, the function raises an error indicating that both arguments must be present.

### Parameter Validation
Invalid parameter arrays raise errors:

- Multi-dimensional `text[]` arrays are rejected.
- Placeholder count mismatches are detected during preparation.
- Non-consecutive or named placeholders cause Oracle-level errors.

### Remote Oracle Errors
Errors originating from Oracle—such as invalid identifiers, missing objects, custom application errors, or unsupported data types—are propagated to PostgreSQL. The implementation preserves Oracle error details, making debugging easier.

### Early Exit on Invalid Later Rows or Columns
Because only the first column of the first row is fetched, errors in later rows or unsupported later columns do not prevent a successful scalar result.

### Cleanup on Failure
The function uses `PG_TRY`/`PG_CATCH` to ensure:

- The dynamic query is closed if preparation succeeded.
- The statement is closed if preparation failed before dynamic state allocation.
- The session is released before re-raising the exception.

```mermaid
flowchart TD
    Begin["Begin oracle_scalar call"] --> TryBlock["PG_TRY block"]
    TryBlock --> Prepare["Prepare and fetch"]
    Prepare --> Success{"Success?"}
    Success -->|Yes| Return["Return text or NULL"]
    Success -->|No| Catch["PG_CATCH"]
    Catch --> CloseState{"Dynamic state allocated?"}
    CloseState -->|Yes| CloseDynamic["oracleCloseDynamic()"]
    CloseState -->|No| CloseStatement["oracleCloseStatement()"]
    CloseDynamic --> FreeSession["pfree(session)"]
    CloseStatement --> FreeSession
    FreeSession --> Rethrow["PG_RE_THROW()"]
```

**Diagram sources**
- [oracle_fdw.c:1112-1155](file://oracle_fdw.c#L1112-L1155)

### Common Failure Scenarios
| Scenario | Expected Behavior |
|---|---|
| Missing or empty server name | PostgreSQL error before connecting. |
| Missing statement | PostgreSQL error before connecting. |
| Oracle object does not exist | Oracle error propagated with ORA detail. |
| Parameter count mismatch | Oracle parsing or execution error. |
| Function raises Oracle exception | Exception propagated to PostgreSQL. |
| Result has no rows | Returns PostgreSQL `NULL`. |
| First column is NULL | Returns PostgreSQL `NULL`. |
| Statement contains DML inside a function called from SELECT | Oracle rejects the operation; see limitations. |

**Section sources**
- [oracle_fdw.c:1098-1155](file://oracle_fdw.c#L1098-L1155)
- [REVIEW_feature-oracle-query.md:155-200](file://REVIEW_feature-oracle-query.md#L155-L200)
- [sql/oracle_fdw.sql:741-999](file://sql/oracle_fdw.sql#L741-L999)

## When to Use oracle_scalar Instead of oracle_query
Choose `oracle_scalar()` when:

- You expect exactly one column and one row.
- You want a simple text result that you will cast locally.
- You are calling a remote Oracle function like a scalar expression.
- You want minimal column definition and fetching overhead.
- You are writing a WHERE clause, assignment, or scalar subquery.

Choose `oracle_query()` when:

- You need multiple rows or columns.
- You want a typed result set using a column definition list.
- You are replacing a dblink-like multi-row query.
- You need set-returning semantics.

Avoid using `oracle_scalar()` for:

- Procedures with `OUT` parameters.
- Functions that perform DML and cannot be called from SELECT.
- Cases requiring strong compile-time validation of Oracle signatures.
- Bulk retrieval of many rows.

**Section sources**
- [doc/usage-examples.md:100-150](file://doc/usage-examples.md#L100-L150)
- [REVIEW_feature-oracle-query.md:145-170](file://REVIEW_feature-oracle-query.md#L145-L170)

## Conclusion
`oracle_scalar()` provides a focused interface for retrieving a single Oracle value through a PostgreSQL function. Its design emphasizes simplicity: one server, one statement, optional positional parameters, and a single text result. It is particularly useful for dblink-style function calls in WHERE clauses, assignments, and scalar subqueries.

Its main trade-offs are the text-only return type and lack of compile-time type safety. Callers should cast results explicitly and keep expectations aligned with the function’s semantics: first column, first row, NULL for empty or NULL results, and strict positional placeholder binding. For more complex retrieval needs, prefer `oracle_query()` for typed multi-row results or the planned procedure-oriented interfaces for DML and OUT parameters.