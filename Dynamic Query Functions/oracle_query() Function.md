# oracle_query() Function

<cite>
**Referenced Files in This Document**
- [README.oracle_fdw](file://README.oracle_fdw)
- [doc/usage-examples.md](file://doc/usage-examples.md)
- [oracle_fdw--1.3.sql](file://oracle_fdw--1.3.sql)
- [sql/oracle_fdw.sql](file://sql/oracle_fdw.sql)
- [REVIEW_feature-oracle-query.md](file://REVIEW_feature-oracle-query.md)
- [oracle_fdw.c](file://oracle_fdw.c)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Function Signature and Purpose](#function-signature-and-purpose)
3. [Parameter Binding](#parameter-binding)
4. [Column Definition List and Result Types](#column-definition-list-and-result-types)
5. [Data Conversion from Oracle to PostgreSQL](#data-conversion-from-oracle-to-postgresql)
6. [Result Set Processing and Memory Management](#result-set-processing-and-memory-management)
7. [Supported and Unsupported Data Types](#supported-and-unsupported-data-types)
8. [Practical Usage Patterns](#practical-usage-patterns)
9. [Performance Considerations](#performance-considerations)
10. [Error Handling and Debugging](#error-handling-and-debugging)
11. [Limitations and Known Issues](#limitations-and-known-issues)
12. [Conclusion](#conclusion)

## Introduction
`oracle_query()` is a set-returning function provided by the `oracle_fdw` fork that executes an arbitrary SELECT statement against an Oracle database and returns the result as a PostgreSQL table-valued function. It is intended for dynamic remote queries, including calls to remote functions or package functions whose return shape is known at the PostgreSQL call site through a column definition list.

The function does not infer Oracle column types from the remote server. Instead, it fetches all columns as strings from Oracle and relies on PostgreSQL’s type input functions to convert those strings into the types declared in the column definition list. This design makes the API flexible but also places responsibility on the caller to choose appropriate target types and, when necessary, explicitly cast LOBs, LONG columns, or user-defined types before they reach `oracle_query()`.

## Function Signature and Purpose
The extension creates the function with the following signature:

| Parameter | Type | Default | Meaning |
|---|---|---|---|
| `server` | `name` | none | Name of the foreign server configured with the `oracle_fdw` wrapper |
| `stmt` | `text` | none | A SELECT statement executed remotely |
| `params` | `text[]` | `NULL` | Positional bind parameters mapped to `:1`, `:2`, ... |

Return type: `SETOF record`. The actual row type is determined by the column definition list supplied at the call site.

The SQL definition registers the function as a C-language function with planner hints indicating one hundred rows by default, but this is metadata only; the actual number of rows comes from Oracle.

```mermaid
flowchart TD
    Caller["PostgreSQL caller"] --> Query["oracle_query(server, stmt, params)"]
    Query --> ServerName["Resolve foreign server"]
    Query --> Prepare["Prepare and describe remote SELECT"]
    Prepare --> Bind["Bind positional placeholders :1..:N"]
    Bind --> Describe["Describe remote columns"]
    Describe --> Start["Start dynamic query execution"]
    Start --> Fetch["Fetch rows as text values"]
    Fetch --> Convert["Convert text values using declared column types"]
    Convert --> ReturnRow["Return next row"]
    ReturnRow --> More{"More rows?"}
    More -->|Yes| Fetch
    More -->|No| Close["Close remote cursor and session state"]
```

**Diagram sources**
- [oracle_fdw.c:882-1145](file://oracle_fdw.c#L882-L1145)
- [oracle_fdw--1.3.sql:35-48](file://oracle_fdw--1.3.sql#L35-L48)

**Section sources**
- [oracle_fdw--1.3.sql:35-48](file://oracle_fdw--1.3.sql#L35-L48)
- [README.oracle_fdw](file://README.oracle_fdw)

## Parameter Binding
### Placeholder Syntax
Placeholders are strictly positional numeric tokens in the form `:1`, `:2`, up to `:N`. They are bound from the leftmost element of the `params` array:

| Array index | Placeholder |
|---|---|
| 1 | `:1` |
| 2 | `:2` |
| N | `:N` |

Named placeholders such as `:name` are rejected because the implementation counts consecutive numeric placeholders and cross-checks that count against the number of supplied parameters.

### NULL Elements
A `NULL` element in the `params` array binds SQL `NULL` to the corresponding placeholder. Non-NULL elements are converted from PostgreSQL `text` to C strings and passed to Oracle as string bindings. Oracle then interprets those strings according to its own type rules.

### Validation Rules
The parameter binding layer enforces:

- The `params` argument must be one-dimensional if present.
- Placeholders must be consecutive integers starting at 1.
- The number of detected placeholders is compared with the number of supplied parameters.
- A mismatch between the expected bind count and the actual bind count reported by Oracle is treated as an error.

This validation prevents silently ignoring extra parameters or leaving required placeholders unbound.

```mermaid
flowchart TD
    Start["Parse params array"] --> IsNull{"params is NULL?"}
    IsNull -->|Yes| NoParams["nparams = 0"]
    IsNull -->|No| CheckDim["Check array dimension"]
    CheckDim --> OneDim{"One-dimensional?"}
    OneDim -->|No| Error["Reject multi-dimensional array"]
    OneDim -->|Yes| Iterate["Iterate array elements"]
    Iterate --> ElementIsNull{"Element is NULL?"}
    ElementIsNull -->|Yes| BindNull["Store NULL pointer"]
    ElementIsNull -->|No| StoreText["Store C string from text datum"]
    BindNull --> Next["Next element"]
    StoreText --> Next
    Next --> Done["Report nparams"]
```

**Diagram sources**
- [oracle_fdw.c:782-836](file://oracle_fdw.c#L782-L836)

**Section sources**
- [oracle_fdw.c:782-836](file://oracle_fdw.c#L782-L836)
- [README.oracle_fdw](file://README.oracle_fdw)

## Column Definition List and Result Types
### Mandatory Column Definition List
Because `oracle_query()` returns `SETOF record`, PostgreSQL cannot infer the row type automatically. Every call must include a column definition list after the function call, typically written as an aliased relation:

```sql
SELECT * FROM oracle_query('server', 'SELECT ...') AS q(col1 int, col2 text);
```

If no column definition list is provided, the function raises a datatype mismatch error instructing the caller to specify result types.

### Column Count Cross-Check
Before executing the remote query, `oracle_query()` compares the number of columns described by Oracle with the number of attributes in the declared column definition list. A mismatch raises an error immediately. This protects the caller from receiving partial results and ensures that side effects are limited to statement preparation and description.

### Row Construction
Each fetched row is built by passing the Oracle-returned text values through PostgreSQL’s attribute input conversion machinery. Therefore, the declared column types determine how Oracle strings are parsed.

```mermaid
flowchart TD
    Call["Call oracle_query(...)"] --> GetTypeInfo["Read column definition list"]
    GetTypeInfo --> ValidType{"Composite return type?"}
    ValidType -->|No| Error["Require column definition list"]
    ValidType -->|Yes| Describe["Describe remote columns"]
    Describe --> ColCount{"Remote columns match declared columns?"}
    ColCount -->|No| Mismatch["Raise column count mismatch error"]
    ColCount -->|Yes| Execute["Execute remote query"]
    Execute --> Rows["Fetch rows"]
```

**Diagram sources**
- [oracle_fdw.c:882-960](file://oracle_fdw.c#L882-L960)

**Section sources**
- [oracle_fdw.c:882-960](file://oracle_fdw.c#L882-L960)
- [README.oracle_fdw](file://README.oracle_fdw)

## Data Conversion from Oracle to PostgreSQL
### General Rule
Oracle returns all columns as strings. PostgreSQL converts those strings using the input functions for the types declared in the column definition list. This means:

- A numeric Oracle value can be declared as `integer`, `numeric`, `double precision`, or another numeric-compatible PostgreSQL type.
- A character Oracle value can be declared as `text`, `varchar`, `char`, or similar.
- Date and timestamp handling depends on whether time components matter.
- Special Oracle representations are normalized before conversion.

### Special Handling
The implementation performs targeted conversions for several Oracle-specific cases:

| Oracle behavior | PostgreSQL handling |
|---|---|
| RAW columns are returned as hex strings | If the target column is `bytea`, a `\x` prefix is added so PostgreSQL’s bytea input function interprets the value as raw bytes rather than ASCII characters |
| Negative `INTERVAL DAY TO SECOND` values have the sign on the day part | The string is rewritten so both day and time parts carry the sign, matching PostgreSQL expectations |
| Oracle special numeric values such as NaN or infinity may appear in string form | Numeric-like columns are normalized to PostgreSQL literals such as `NaN`, `-inf`, or `inf` before conversion |
| Embedded NUL bytes in returned strings | Rejected as invalid text representation |

### Important Conversion Caveats
- An Oracle `DATE` contains time information even though PostgreSQL’s `date` type does not. Declaring such a column as `date` loses the time portion; use `timestamp` when the time matters.
- Values containing an embedded NUL byte are rejected.
- A result column should not be declared wider than 16,383 characters. Wider declarations are rejected by the implementation.

```mermaid
flowchart TD
    Fetch["Fetch text value"] --> CheckRaw{"RAW column and bytea target?"}
    CheckRaw -->|Yes| Prefix["Add \\x prefix"]
    CheckRaw -->|No| IntervalCheck{"Negative INTERVAL DAY TO SECOND?"}
    IntervalCheck -->|Yes| NormalizeInterval["Rewrite sign across day and time parts"]
    IntervalCheck -->|No| NumberCheck{"Numeric or float column with special value?"}
    NumberCheck -->|Yes| NormalizeNumber["Normalize NaN or infinity literal"]
    NumberCheck -->|No| KeepValue["Keep original text"]
    Prefix --> Convert["Pass to PostgreSQL type input function"]
    NormalizeInterval --> Convert
    NormalizeNumber --> Convert
    KeepValue --> Convert
```

**Diagram sources**
- [oracle_fdw.c:1020-1080](file://oracle_fdw.c#L1020-L1080)
- [oracle_fdw.c:3483-3511](file://oracle_fdw.c#L3483-L3511)

**Section sources**
- [oracle_fdw.c:1020-1080](file://oracle_fdw.c#L1020-L1080)
- [oracle_fdw.c:3483-3511](file://oracle_fdw.c#L3483-L3511)
- [README.oracle_fdw](file://README.oracle_fdw)

## Result Set Processing and Memory Management
### Set-Returning Function Lifecycle
`oracle_query()` uses PostgreSQL’s set-returning function mechanism:

1. On the first call, it initializes the function context, reads the column definition list, connects to Oracle, prepares and describes the statement, validates column counts, and starts the dynamic query.
2. On subsequent calls, it fetches one row at a time.
3. When no more rows are available, it closes the remote cursor, frees the session state, and signals completion.

### Materialization Behavior
Although the function returns rows incrementally through the SRF interface, the documentation states that `oracle_query()` materializes the complete result before PostgreSQL applies `LIMIT` or `OFFSET`. This means:

- Remote filtering with `WHERE`, `FETCH FIRST`, or Oracle-specific constructs such as `ROWNUM` is essential when working with large result sets.
- Do not rely on `LIMIT`/`OFFSET` to reduce work on the Oracle server.
- Use the remote statement itself to restrict rows and columns where possible.

### Memory Management
The implementation uses careful memory management:

- A per-call memory context is used for building tuples.
- A cleanup callback registered on the SRF’s multi-call memory context closes the remote cursor if fetching stops early, is canceled, or fails.
- PG_TRY/PG_CATCH blocks ensure that open statements and sessions are closed even when conversion or remote errors occur.
- After exhaustion, the session state is freed and marked done.

```mermaid
sequenceDiagram
    participant Caller as "PostgreSQL caller"
    participant SRF as "oracle_query SRF"
    participant Session as "Oracle session"
    participant Cursor as "Remote cursor"

    Caller->>SRF: First call
    SRF->>Session: Connect
    SRF->>Cursor: Prepare and describe SELECT
    SRF->>Caller: Ready to fetch

    loop For each row
        Caller->>SRF: Fetch next
        SRF->>Cursor: Fetch row
        Cursor-->>SRF: Text values
        SRF->>Caller: Converted tuple
    end

    Caller->>SRF: Stop or finish
    SRF->>Cursor: Close cursor
    SRF->>Session: Free session state
```

**Diagram sources**
- [oracle_fdw.c:882-1145](file://oracle_fdw.c#L882-L1145)

**Section sources**
- [oracle_fdw.c:849-960](file://oracle_fdw.c#L849-L960)
- [oracle_fdw.c:1020-1145](file://oracle_fdw.c#L1020-L1145)
- [doc/usage-examples.md](file://doc/usage-examples.md)

## Supported and Unsupported Data Types
### Supported Concepts
In general, any Oracle data type that has a sensible textual representation can be used in the SELECT list of `oracle_query()`. Typical supported categories include:

- Numeric types such as `NUMBER`, floating-point types, and interval types.
- Character and national character types.
- Date and timestamp types.
- Raw binary data when handled correctly.

### Explicit Casting Requirements
Some Oracle types require explicit casting before reaching `oracle_query()`:

- Large object types (LOBs) should be converted with functions such as `TO_CHAR` when character output is needed.
- `LONG` columns should be explicitly cast because they are legacy Oracle types.
- User-defined Oracle types need explicit casting to a primitive Oracle type that can be represented as text.

### RAW and bytea
RAW columns are transferred as hexadecimal strings. When the PostgreSQL column is declared as `bytea`, the implementation adds the required `\x` prefix so PostgreSQL parses the value as binary data.

### Not Directly Suitable
The function is not a general replacement for calling Oracle procedures or PL/SQL functions that perform DML inside a SQL context. Such calls can raise Oracle errors because the statement is executed as a pure SELECT in Oracle’s SQL execution path. Procedures with OUT parameters also cannot be invoked directly through `SELECT`.

**Section sources**
- [README.oracle_fdw](file://README.oracle_fdw)
- [doc/usage-examples.md](file://doc/usage-examples.md)
- [REVIEW_feature-oracle-query.md](file://REVIEW_feature-oracle-query.md)

## Practical Usage Patterns
### Dynamic Report Generation
Use `oracle_query()` to assemble reports where the column structure is known at the application level but the underlying query varies. Build the SELECT statement dynamically in PostgreSQL or an application layer, supply positional parameters, and declare the report columns in the column definition list.

Example pattern:

```sql
SELECT * FROM oracle_query(
  'oracle',
  $q$
    SELECT id, name, created_date
    FROM scott.reports
    WHERE department = :1
      AND status   = :2
    ORDER BY created_date DESC
  $q$,
  ARRAY['SALES', 'ACTIVE']
) AS r(id integer, name text, created_date timestamp);
```

### Conditional Data Access
Combine `oracle_query()` with PostgreSQL logic to conditionally select which remote query to execute. Each branch can construct a different statement and bind different parameters while keeping the same column definition list.

### Calling Package Functions
Use `oracle_query()` for remote package functions that return a scalar or a small result set without DML side effects:

```sql
SELECT * FROM oracle_query(
  'oracle',
  'SELECT scott.pkg.get_status(:1) FROM dual',
  ARRAY['EMP_123']
) AS s(status_code integer, status_text text);
```

### Complex Query Construction
Build complex remote queries using string concatenation or formatting functions, then pass static placeholders to `oracle_query()`. Avoid embedding client values directly into the SQL string to prevent injection and preserve bind semantics.

```sql
SELECT * FROM oracle_query(
  'oracle',
  $q$
    SELECT d.deptno, d.dname, COUNT(e.empno) AS emp_count
    FROM scott.dept d
    LEFT JOIN scott.emp e ON e.deptno = d.deptno
    WHERE d.loc = :1
    GROUP BY d.deptno, d.dname
  $q$,
  ARRAY['NEW YORK']
) AS rpt(deptno integer, dname text, emp_count integer);
```

**Section sources**
- [doc/usage-examples.md](file://doc/usage-examples.md)
- [README.oracle_fdw](file://README.oracle_fdw)

## Performance Considerations
### Statement Preparation and Description
Each call to `oracle_query()` prepares and describes the remote statement. This gives flexibility for arbitrary dynamic SQL but means statement preparation is not cached across separate function calls.

### Connection Reuse
The function obtains an Oracle session through the existing `oracle_fdw` connection mechanism. Connections are managed by the wrapper, and the session is freed after the result set is exhausted or an error occurs.

### Fetching Strategy
The dynamic query infrastructure prepares the statement, describes columns, defines them as strings, starts execution, and fetches rows. The codebase uses a configurable prefetch strategy for query execution paths, but callers should still apply remote filtering.

### Remote Filtering Strategy
To minimize network transfer and Oracle-side work:

- Apply `WHERE` conditions in the remote SELECT.
- Use Oracle pagination mechanisms such as `ROWNUM` or `FETCH FIRST ... ROWS ONLY` when appropriate.
- Select only the columns needed by the report.
- Avoid relying on PostgreSQL `LIMIT`/`OFFSET` to reduce remote workload.

### Materialization Warning
Even though the function returns rows through a set-returning interface, documented behavior indicates that the complete result is materialized before `LIMIT`/`OFFSET` is applied. Plan queries accordingly.

**Section sources**
- [oracle_fdw.c:882-960](file://oracle_fdw.c#L882-L960)
- [oracle_fdw.c:1020-1145](file://oracle_fdw.c#L1020-L1145)
- [doc/usage-examples.md](file://doc/usage-examples.md)

## Error Handling and Debugging
### Input Validation Errors
- Missing or NULL server or statement arguments raise an invalid parameter value error.
- Multi-dimensional `params` arrays are rejected.
- Missing column definition lists raise a datatype mismatch error.
- Column count mismatches between the remote query and the declared column list raise a datatype mismatch error.

### Oracle Errors
Errors from Oracle propagate with details. Common examples include:

- Invalid table or view references.
- Privilege errors.
- Type conversion failures from Oracle strings to declared PostgreSQL types.
- ORA errors raised by remote functions or packages.

### Encoding and Value Validation
Values returned by Oracle are validated for the current PostgreSQL encoding and checked for embedded NUL bytes. An embedded NUL causes an invalid text representation error.

### Debugging Techniques
- Inspect the generated SELECT statement and placeholder positions.
- Verify that the number of placeholders matches the number of elements in `params`.
- Test the remote SELECT directly against Oracle when possible.
- Use simple column definitions such as `text` initially to confirm the remote query works, then refine types.
- Cast LOBs, LONG, and user-defined types explicitly in the remote SELECT.
- Use `oracle_diag()` and other diagnostic functions provided by the extension for environment and version checks.
- Review Oracle error messages preserved in the error detail.

```mermaid
flowchart TD
    Call["Call oracle_query()"] --> ValidateInput["Validate server, statement, params, column list"]
    ValidateInput --> Prepare["Prepare and describe remote statement"]
    Prepare --> Bind["Bind parameters"]
    Bind --> Execute["Execute remote query"]
    Execute --> FetchRows["Fetch rows"]
    FetchRows --> ConvertRows["Convert text values to declared types"]
    ConvertRows --> Success["Return rows"]
    ValidateInput -->|Validation fails| Abort1["Abort with input error"]
    Prepare -->|Oracle error| Abort2["Abort with Oracle error"]
    Execute -->|Oracle error| Abort2
    ConvertRows -->|Conversion error| Abort3["Abort with conversion error"]
```

**Diagram sources**
- [oracle_fdw.c:782-836](file://oracle_fdw.c#L782-L836)
- [oracle_fdw.c:882-960](file://oracle_fdw.c#L882-L960)
- [oracle_fdw.c:1020-1145](file://oracle_fdw.c#L1020-L1145)

**Section sources**
- [oracle_fdw.c:782-836](file://oracle_fdw.c#L782-L836)
- [oracle_fdw.c:882-960](file://oracle_fdw.c#L882-L960)
- [oracle_fdw.c:1020-1145](file://oracle_fdw.c#L1020-L1145)
- [README.oracle_fdw](file://README.oracle_fdw)

## Limitations and Known Issues
### Not a Full Replacement for Database Link Function Calls
`oracle_query()` executes arbitrary SQL in Oracle’s SQL execution context. This means:

- Pure SELECT statements and read-only function calls work as intended.
- Functions that perform DML inside a SQL context can raise `ORA-14551`.
- Procedures with OUT parameters cannot be called through `SELECT`; they require a PL/SQL block approach, which is outside the scope of `oracle_query()`.

### Subtransaction and Savepoint Behavior
The review notes that dynamic query connections obtained through the wrapper’s connection path always report transaction nest level 1. This can affect savepoint creation in nested transactions when `oracle_query()` or related functions are the first Oracle operation in a subtransaction. This is broader than just `oracle_query()` and affects the overall wrapper’s transaction handling for these entry points.

### RAW Conversion Caveat
Although the normal path adds the required `\x` prefix for RAW columns mapped to `bytea`, the review documents a scenario where declaring all columns as strings can cause RAW hex strings to be interpreted incorrectly. Users should ensure the column definition list maps RAW to `bytea` when binary interpretation is desired, and prefer explicit casts for non-standard types.

### Column Width Limit
Declared result columns should not exceed 16,383 characters. Wider declarations are rejected.

**Section sources**
- [REVIEW_feature-oracle-query.md](file://REVIEW_feature-oracle-query.md)
- [README.oracle_fdw](file://README.oracle_fdw)

## Conclusion
`oracle_query()` provides a powerful way to execute arbitrary SELECT statements against Oracle and consume the result as a typed PostgreSQL table-valued function. Its strengths are flexibility, clear parameter binding, strict column-count validation, and integration with PostgreSQL’s type system through declared column definitions.

Its trade-offs are well defined:

- The caller supplies result types.
- Oracle values arrive as strings and are converted by PostgreSQL.
- Large or remote-heavy queries must be filtered at the Oracle side.
- LOBs, LONG, and user-defined types often require explicit casting.
- The function is best suited for SELECT-style operations and read-oriented remote function calls.

For scenarios involving DML inside remote functions or procedures with OUT parameters, the extension provides other entry points such as `oracle_call()` and `oracle_exec()`, which wrap the operation in PL/SQL blocks rather than plain SQL.