# Query Transformation Patterns

<cite>
**Referenced Files in This Document**
- [REVIEW_feature-oracle-query.md](file://REVIEW_feature-oracle-query.md)
- [README.oracle_fdw](file://README.oracle_fdw)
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
This document explains how to transform Oracle database link queries into native `oracle_query()` and related function calls provided by the oracle_fdw fork. The focus is on systematic migration patterns for:

- Simple SELECT statements with WHERE clauses
- JOIN operations
- Aggregate functions
- Parameterized remote function calls
- Dynamic SQL generation
- Result set processing
- Data type conversions between Oracle and PostgreSQL
- LOB and RAW handling
- Nested, subquery, and correlated subquery scenarios
- Error handling and exception translation differences between database links and the new functions

The repository branch implements an earlier plan focused on dynamic SQL through `oracle_query(server, stmt, params)` returning `SETOF record` and `oracle_scalar(server, stmt, params)` returning `text`. A later planned API (`oracle_call`, `oracle_exec`) addresses DML and procedures with OUT parameters, but that path is not part of the current code under review.

## Project Structure
The relevant implementation spans three main areas:

| Area | Repository location | Responsibility |
|---|---|---|
| C extension entry points | `oracle_fdw.c` | Implements `oracle_query()`, `oracle_scalar()`, parameter parsing, SRF lifecycle, memory cleanup, and result conversion helpers |
| Oracle client integration | `oracle_utils.c` | Provides dynamic query preparation, fetching, bind counting, PL/SQL block preparation, and low-level OCI error handling |
| Documentation and examples | `README.oracle_fdw`, `doc/usage-examples.md` | Describes usage, security model, transaction behavior, and tested examples |
| Test fixtures | `sql/oracle_fdw.sql` | Creates foreign servers, user mappings, test tables, types, and initial data used by expected-output tests |
| Review notes | `REVIEW_feature-oracle-query.md` | Documents limitations, bugs, and recommended changes for the feature branch |

```mermaid
graph TB
    PG["PostgreSQL Server"] --> FdwC["oracle_fdw.c<br/>oracle_query(), oracle_scalar()"]
    PG --> Docs["Documentation<br/>README, usage-examples"]
    FdwC --> Utils["oracle_utils.c<br/>OCI prepare/fetch/block"]
    Docs --> Tests["sql/oracle_fdw.sql<br/>test setup"]
    Tests --> Expected["Expected outputs<br/>expected/*"]
    PG --> Oracle["Oracle Database"]
    Utils --> Oracle
```

**Diagram sources**
- [oracle_fdw.c:800-1120](file://oracle_fdw.c#L800-L1120)
- [oracle_utils.c:2350-2600](file://oracle_utils.c#L2350-L2600)
- [README.oracle_fdw:1-200](file://README.oracle_fdw#L1-L200)
- [sql/oracle_fdw.sql:1-200](file://sql/oracle_fdw.sql#L1-L200)

**Section sources**
- [README.oracle_fdw:1-200](file://README.oracle_fdw#L1-L200)
- [doc/usage-examples.md:1-200](file://doc/usage-examples.md#L1-L200)
- [sql/oracle_fdw.sql:1-200](file://sql/oracle_fdw.sql#L1-L200)

## Core Components
The migration strategy centers on two primary runtime components:

| Component | Purpose | Migration relevance |
|---|---|---|
| `oracle_query(server, stmt, params text[])` | Executes a remote statement that returns rows and materializes all results as typed tuples based on a column definition list | Best replacement for database link SELECTs returning sets |
| `oracle_scalar(server, stmt, params text[])` | Returns the first column of the first row as `text`, or NULL if no rows exist | Best replacement for scalar database link function calls in assignments and conditions |

Key implementation characteristics:

- Parameters are positional placeholders `:1`, `:2`, ... passed as strings; array elements may be NULL to bind SQL NULL.
- `oracle_query` requires a column definition list because Oracle returns values as strings.
- Column count mismatch between the remote query and the declared columns raises a clear error.
- Embedded NUL bytes in returned strings are rejected.
- RAW columns mapped to PostgreSQL `bytea` receive a `\x` prefix so PostgreSQL’s bytea input parser treats them as hex.
- Negative `INTERVAL DAY TO SECOND` values from Oracle are rewritten before conversion to PostgreSQL interval format.
- Special numeric representations such as NaN and infinity are normalized before PostgreSQL type conversion.

**Section sources**
- [oracle_fdw.c:800-1120](file://oracle_fdw.c#L800-L1120)
- [README.oracle_fdw:1-200](file://README.oracle_fdw#L1-L200)
- [doc/usage-examples.md:1-200](file://doc/usage-examples.md#L1-L200)

## Architecture Overview
At a high level, migrating a database link query means replacing a remote object reference with an explicit call to `oracle_query` or `oracle_scalar`, supplying a safe remote statement and parameter bindings.

```mermaid
sequenceDiagram
    participant App as "Application or PL/pgSQL"
    participant PG as "PostgreSQL Function"
    participant Fdw as "oracle_fdw.c"
    participant Util as "oracle_utils.c"
    participant Ora as "Oracle Server"

    App->>PG: "Call oracle_query or oracle_scalar"
    PG->>Fdw: "Validate server, statement, params"
    Fdw->>Util: "Prepare dynamic statement"
    Util->>Ora: "Bind :1..:N and describe columns"
    Ora-->>Util: "Column metadata"
    Util-->>Fdw: "Statement state"
    Fdw->>Util: "Start execution and fetch rows"
    Util->>Ora: "Fetch rows"
    Ora-->>Util: "Row values as strings"
    Util-->>Fdw: "Values + column metadata"
    Fdw->>Fdw: "Convert types and build tuples"
    Fdw-->>App: "Rows or single text value"
```

**Diagram sources**
- [oracle_fdw.c:800-1120](file://oracle_fdw.c#L800-L1120)
- [oracle_utils.c:2350-2600](file://oracle_utils.c#L2350-L2600)

## Detailed Component Analysis

### Pattern 1: Simple SELECT with WHERE Clause
A simple database link query can usually be replaced directly by `oracle_query` when it returns multiple rows, or `oracle_scalar` when it returns one value.

Before (conceptual database link pattern):
- Fetch rows from a remote table using a server alias and WHERE filter.

After (migration pattern):
- Use `oracle_query` with a column definition list.
- Keep WHERE filtering on the Oracle side to avoid transferring unnecessary rows.
- Bind constants through the params array rather than string concatenation.

Example transformation guidance:
- Replace `SELECT * FROM remote_table@dblink WHERE id = constant` with `SELECT * FROM oracle_query('server', 'SELECT * FROM schema.remote_table WHERE id = :1', ARRAY[constant::text]) AS q(id int, col1 text, ...)`.
- For scalar lookups, use `oracle_scalar('server', 'SELECT col FROM schema.table WHERE id = :1', ARRAY[id::text])`.

Important constraints:
- Only data types with a sensible string representation are supported in the select list.
- Large objects, LONG, and user-defined types should be explicitly converted on the Oracle side, for example with `TO_CHAR` or `CAST`.
- A result column must not be declared wider than 16383 characters.

**Section sources**
- [README.oracle_fdw:1-200](file://README.oracle_fdw#L1-L200)
- [doc/usage-examples.md:1-200](file://doc/usage-examples.md#L1-L200)
- [REVIEW_feature-oracle-query.md:201-463](file://REVIEW_feature-oracle-query.md#L201-L463)

### Pattern 2: JOIN Operations
When migrating joins, keep the join logic on Oracle where possible. The new functions execute a single remote statement; they do not rewrite SQL into local joins.

Recommended approach:
- Preserve the original Oracle-side JOIN structure.
- Move only the parameterization and outer result handling into `oracle_query`.
- Declare PostgreSQL types matching the Oracle result columns.

Transformation guidance:
- Before: `SELECT a.col, b.col FROM table_a@dblink a JOIN table_b@dblink b ON a.id = b.a_id WHERE a.status = :1`
- After: `SELECT * FROM oracle_query('server', 'SELECT a.col, b.col FROM schema.table_a a JOIN schema.table_b b ON a.id = b.a_id WHERE a.status = :1', ARRAY[status::text]) AS q(a_col text, b_col text)`

Performance note:
- Avoid generating large unfiltered remote result sets just to apply PostgreSQL-side filters.
- Push WHERE, aggregation, and LIMIT-like restrictions to Oracle using ROWNUM or FETCH FIRST where appropriate.

**Section sources**
- [doc/usage-examples.md:1-200](file://doc/usage-examples.md#L1-L200)
- [REVIEW_feature-oracle-query.md:201-463](file://REVIEW_feature-oracle-query.md#L201-L463)

### Pattern 3: Aggregate Functions
Aggregates belong on Oracle when they operate on remote data. `oracle_query` can return aggregated results, but you still need a column definition list.

Transformation guidance:
- Before: `SELECT COUNT(*), SUM(amount) FROM sales@dblink WHERE customer_id = :1`
- After: `SELECT * FROM oracle_query('server', 'SELECT COUNT(*), SUM(amount) FROM schema.sales WHERE customer_id = :1', ARRAY[cid::text]) AS q(cnt bigint, total numeric)`

Considerations:
- Aggregate expressions like `COUNT(*)` and `SUM(...)` are evaluated remotely.
- If the aggregate depends on remote session settings such as date formats or NLS, include explicit formatting in the remote statement.

**Section sources**
- [doc/usage-examples.md:1-200](file://doc/usage-examples.md#L1-L200)
- [REVIEW_feature-oracle-query.md:201-463](file://REVIEW_feature-oracle-query.md#L201-L463)

### Pattern 4: Parameterized Queries and Dynamic SQL Generation
Parameters are positional and bound as strings. This is important for dynamic SQL generation because generated placeholders must be consecutive integers starting at 1.

Binding rules:
- Placeholders: `:1`, `:2`, ...
- Array element order matches placeholder order.
- NULL array element binds SQL NULL.
- Named placeholders such as `:name` are not supported.
- Missing or extra bind variables produce Oracle errors rather than friendly validation messages in the current implementation.

Dynamic SQL generation guidance:
- Generate exactly one placeholder per parameter.
- Reuse placeholders when the same parameter appears multiple times.
- Validate placeholder counts locally when possible, even though the implementation does not fully cross-check against Oracle’s bind count.
- Avoid embedding raw values directly into the statement.

Example transformation guidance:
- Before: Concatenated remote call with literals.
- After: Remote statement with `:1`, `:2`, ... and a `text[]` parameter array.

**Section sources**
- [doc/usage-examples.md:1-200](file://doc/usage-examples.md#L1-L200)
- [REVIEW_feature-oracle-query.md:201-463](file://REVIEW_feature-oracle-query.md#L201-L463)

### Pattern 5: Result Set Processing
`oracle_query` is a set-returning function. Every call must include a column definition list. Internally, it prepares the remote statement, describes columns, validates the column count, starts execution, and fetches rows one by one.

Processing characteristics:
- All rows are materialized before PostgreSQL applies LIMIT or OFFSET.
- Each row is built in the SRF per-call memory context.
- Cleanup callbacks close remote statements and free sessions when iteration stops early or is canceled.
- Errors during value conversion close the remote cursor and rethrow the error.

Migration guidance:
- Always declare every selected column explicitly.
- Use aliases in the remote SELECT to make column names predictable.
- Cast the final result in PostgreSQL if you need a specific type beyond what the column definition list provides.

```mermaid
flowchart TD
    Start(["Begin oracle_query"]) --> FirstCall["First call: initialize SRF"]
    FirstCall --> GetTypes["Get column definition list"]
    GetTypes --> Connect["Connect to Oracle server"]
    Connect --> Prepare["Prepare dynamic statement"]
    Prepare --> Describe["Describe result columns"]
    Describe --> CheckCols{"Column count matches?"}
    CheckCols -->|No| ColError["Raise column count mismatch error"]
    CheckCols -->|Yes| Execute["Start execution"]
    Execute --> FetchLoop["Fetch next row"]
    FetchLoop --> HasRow{"Row available?"}
    HasRow -->|No| Done["Close statement and finish"]
    HasRow -->|Yes| Convert["Convert strings to PostgreSQL types"]
    Convert --> BuildTuple["Build tuple"]
    BuildTuple --> ReturnNext["Return next row"]
    ReturnNext --> FetchLoop
```

**Diagram sources**
- [oracle_fdw.c:800-1120](file://oracle_fdw.c#L800-L1120)

**Section sources**
- [oracle_fdw.c:800-1120](file://oracle_fdw.c#L800-L1120)
- [doc/usage-examples.md:1-200](file://doc/usage-examples.md#L1-L200)

### Pattern 6: Scalar Function Calls and Assignments
`oracle_scalar` is intended for dblink-style single-value calls, such as assigning a remote function result to a variable or evaluating it in a condition.

Behavioral reality:
- It returns the first column of the first row as `text`.
- Documentation says extra rows and columns are ignored, but the current implementation uses the same dynamic query helper and may evaluate more than strictly necessary.
- Do not rely on short-circuit behavior for expensive or side-effecting remote queries.

Migration guidance:
- Prefer `oracle_scalar` for single-value remote function calls.
- Cast the returned text to the required PostgreSQL type.
- Wrap frequently used calls in stable PL/pgSQL functions to hide parameter binding and casting.

```mermaid
sequenceDiagram
    participant Caller as "PL/pgSQL or application"
    participant Scalar as "oracle_scalar()"
    participant Dynamic as "Dynamic query helper"
    participant Oracle as "Oracle server"

    Caller->>Scalar: "stmt + params"
    Scalar->>Dynamic: "Prepare with prefetch=1"
    Dynamic->>Oracle: "Execute and describe first column"
    Oracle-->>Dynamic: "First column metadata"
    Dynamic->>Oracle: "Fetch first row"
    Oracle-->>Dynamic: "First cell as text"
    Dynamic-->>Scalar: "Text value or NULL"
    Scalar-->>Caller: "text result"
```

**Diagram sources**
- [oracle_fdw.c:940-1120](file://oracle_fdw.c#L940-L1120)
- [oracle_utils.c:2350-2600](file://oracle_utils.c#L2350-L2600)

**Section sources**
- [doc/usage-examples.md:200-521](file://doc/usage-examples.md#L200-L521)
- [REVIEW_feature-oracle-query.md:201-463](file://REVIEW_feature-oracle-query.md#L201-L463)

### Pattern 7: Data Type Conversions Between Oracle and PostgreSQL
Because Oracle returns values as strings, type conversion happens at the PostgreSQL boundary.

Conversion rules and caveats:
- Most basic Oracle types convert naturally through PostgreSQL’s input functions.
- Oracle DATE includes time information; mapping it to PostgreSQL date loses the time component. Use timestamp when needed.
- INTERVAL DAY TO SECOND negative values require special rewriting before conversion.
- NaN and infinity values from Oracle are normalized before PostgreSQL numeric or float conversion.
- RAW columns mapped to `bytea` receive a `\x` prefix so PostgreSQL interprets them as hex-encoded binary data.
- LOBs, LONG, and user-defined types must be explicitly cast on the Oracle side.

Common conversions:
- Oracle NUMBER → PostgreSQL numeric or integer depending on precision.
- Oracle VARCHAR2/NVARCHAR2 → PostgreSQL text or character varying.
- Oracle DATE → PostgreSQL timestamp when time is significant.
- Oracle TIMESTAMP WITH TIME ZONE → PostgreSQL timestamp with time zone.
- Oracle RAW → PostgreSQL bytea only when declared as bytea and handled by the RAW hex-prefix fix; otherwise treat as text.
- Oracle CLOB/BLOB/LONG RAW → convert to a string-friendly form on Oracle, or read through mechanisms designed for large objects.

**Section sources**
- [oracle_fdw.c:800-1120](file://oracle_fdw.c#L800-L1120)
- [doc/usage-examples.md:1-200](file://doc/usage-examples.md#L1-L200)
- [REVIEW_feature-oracle-query.md:201-463](file://REVIEW_feature-oracle-query.md#L201-L463)

### Pattern 8: Handling LOB Types
LOB handling has two aspects:

1. **Query-time conversion**: When using `oracle_query`, LOB values should be explicitly converted to a string-friendly form such as `TO_CHAR` or `CAST` unless the remote environment and column definition support the desired type natively.
2. **RAW vs bytea**: The current implementation adds a `\x` prefix for RAW columns when the target PostgreSQL type is `bytea`. Without this prefix, PostgreSQL would interpret the hex string as ASCII characters.

Recommendations:
- For small LOBs, convert them to text on Oracle.
- For very large LOBs, prefer writing results to a temporary table or using dedicated retrieval functions rather than relying on `oracle_query` to materialize huge result sets.
- Avoid assuming RAW maps cleanly to `bytea` without testing your exact Oracle version and client configuration.

**Section sources**
- [oracle_fdw.c:800-1120](file://oracle_fdw.c#L800-L1120)
- [REVIEW_feature-oracle-query.md:201-463](file://REVIEW_feature-oracle-query.md#L201-L463)

### Pattern 9: Nested Queries, Subqueries, and Correlated Subqueries
Nested and correlated subqueries can remain inside the remote statement. The migration replaces the outer database link access point, not necessarily the internal SQL structure.

Guidance:
- Keep nested SELECTs, CTEs, and correlated subqueries inside the remote statement.
- Ensure the top-level statement is accepted as a query by Oracle.
- Be aware of the current implementation’s heuristic check for statements beginning with `SELECT` or `WITH`; lowercase variants, leading whitespace, and comments may fail the check even if Oracle accepts them.
- Prefer standard uppercase keywords and no leading whitespace or comments when generating statements dynamically.

```mermaid
flowchart TD
    Gen["Generate remote SQL"] --> CheckPrefix["Check for SELECT or WITH prefix"]
    CheckPrefix --> ValidPrefix{"Valid prefix?"}
    ValidPrefix -->|No| Reject["Reject as non-query"]
    ValidPrefix -->|Yes| Send["Send to Oracle"]
    Send --> OracleAccept{"Oracle accepts statement?"}
    OracleAccept -->|No| SqlError["Report Oracle syntax or semantic error"]
    OracleAccept -->|Yes| Process["Process through oracle_query or oracle_scalar"]
```

**Diagram sources**
- [REVIEW_feature-oracle-query.md:201-463](file://REVIEW_feature-oracle-query.md#L201-L463)

**Section sources**
- [REVIEW_feature-oracle-query.md:201-463](file://REVIEW_feature-oracle-query.md#L201-L463)

### Pattern 10: Error Handling and Exception Translation
Database link errors and native function errors differ in presentation and timing.

Current behavior:
- Oracle errors are propagated with details, including ORA codes.
- Column definition mismatches raise a clear PostgreSQL error indicating the number of remote columns versus declared columns.
- Embedded NUL bytes in returned values are rejected.
- Invalid target types raise conversion errors while closing the remote cursor.
- The statement-type check for `oracle_scalar` relies on a simple string prefix heuristic rather than Oracle’s actual statement type, which can reject valid lowercase or commented statements.
- Parameter binding errors currently surface as raw OCI errors rather than translated messages.

Exception translation recommendations:
- Translate missing or extra bind parameters into user-facing messages indicating expected placeholder count and actual parameter array length.
- Translate statement-type errors after preparing the statement instead of relying on prefix checks.
- Surface clearer errors for unsupported remote types in `oracle_scalar`, since the current implementation may still evaluate later rows or columns.
- Preserve ORA error codes and messages in DETAIL fields for debugging.

**Section sources**
- [REVIEW_feature-oracle-query.md:201-463](file://REVIEW_feature-oracle-query.md#L201-L463)
- [oracle_fdw.c:800-1120](file://oracle_fdw.c#L800-L1120)

## Dependency Analysis
The migration path depends on several layers:

| Layer | Dependency | Impact on migration |
|---|---|---|
| Application layer | PL/pgSQL or application code calling remote objects | Must be rewritten to call `oracle_query` or `oracle_scalar` |
| SQL layer | Remote SELECT statements | Must be kept as valid Oracle queries; parameters must be bound |
| Extension layer | `oracle_fdw.c` | Controls SRF lifecycle, column definition lists, cleanup, and type conversion |
| Client layer | `oracle_utils.c` | Controls OCI prepare, bind, describe, fetch, and block execution |
| Database layer | Oracle server | Decides what constitutes a query, enforces DML restrictions, and returns typed string values |

```mermaid
graph LR
    App["Application / PL/pgSQL"] --> Api["oracle_query / oracle_scalar"]
    Api --> Fdw["oracle_fdw.c"]
    Fdw --> Utils["oracle_utils.c"]
    Utils --> OCI["Oracle Client"]
    OCI --> OracleDB["Oracle Database"]
```

**Diagram sources**
- [oracle_fdw.c:800-1120](file://oracle_fdw.c#L800-L1120)
- [oracle_utils.c:2350-2600](file://oracle_utils.c#L2350-L2600)

**Section sources**
- [oracle_fdw.c:800-1120](file://oracle_fdw.c#L800-L1120)
- [oracle_utils.c:2350-2600](file://oracle_utils.c#L2350-L2600)

## Performance Considerations
Migration performance depends heavily on how much work is pushed to Oracle versus retained in PostgreSQL.

Key observations:
- `oracle_query` materializes the complete result before PostgreSQL applies LIMIT or OFFSET.
- `oracle_query` builds all tuples in the SRF multi-call memory context, resulting in O(n) memory usage.
- Long-running queries benefit from adding `CHECK_FOR_INTERRUPTS()` in fetch/conversion loops; this is noted as a gap.
- `oracle_scalar` is documented as reading only the first column and first row, but the current implementation may evaluate more than necessary due to shared dynamic query logic.
- Remote statement design remains critical: push filtering, joins, and aggregation to Oracle.

Optimization recommendations:
- Add remote filtering with WHERE, ROWNUM, or FETCH FIRST.
- Avoid selecting unnecessary LOB or large columns.
- Use stable wrapper functions to reduce repeated parameter parsing and connection overhead where appropriate.
- Monitor memory usage for large result sets.
- Treat `oracle_scalar` as potentially executing the full remote statement until the implementation is tightened.

**Section sources**
- [REVIEW_feature-oracle-query.md:201-463](file://REVIEW_feature-oracle-query.md#L201-L463)
- [doc/usage-examples.md:1-200](file://doc/usage-examples.md#L1-L200)

## Troubleshooting Guide
Common issues during migration and their likely causes:

| Symptom | Likely cause | Recommended action |
|---|---|---|
| `ORA-14551` when calling a function that performs DML | The statement runs in Oracle SQL context, which forbids DML inside functions called from SELECT | Use `oracle_call` or `oracle_exec` when available; otherwise write results to a table and read them back |
| `ORA-00904` when trying to call a procedure via SELECT | Procedures cannot be called through SELECT in Oracle | Use `oracle_exec` with an anonymous PL/SQL block assigning the OUT parameter |
| `ORA-01008` or `ORA-01036` | Mismatched bind parameters or unsupported placeholder syntax | Use consecutive `:1`, `:2`, ... placeholders matching the parameter array length |
| Column count mismatch error | Declared column definition list does not match remote SELECT | Align PostgreSQL column list with the remote query output |
| Bytea shows ASCII hex string instead of binary | RAW was treated as text rather than proper hex-binary conversion | Verify RAW handling and consider using text or explicit decoding |
| Embedded NUL byte error | Remote value contains a NUL character | Remove or replace the NUL on the Oracle side |
| Statement rejected as non-query | Lowercase SELECT, leading whitespace, or comment before SELECT | Normalize generated SQL to start with uppercase SELECT or WITH |
| Unexpected evaluation of later rows in `oracle_scalar` | Current implementation uses shared dynamic query logic | Limit expectations; wrap in PL/pgSQL and cast carefully |
| Memory pressure with large results | `oracle_query` materializes all rows | Filter remotely and avoid unnecessary large columns |

**Section sources**
- [REVIEW_feature-oracle-query.md:201-463](file://REVIEW_feature-oracle-query.md#L201-L463)
- [oracle_fdw.c:800-1120](file://oracle_fdw.c#L800-L1120)
- [doc/usage-examples.md:1-200](file://doc/usage-examples.md#L1-L200)

## Conclusion
Migrating database link queries to oracle_fdw’s native functions is most effective when treated as a three-step process:

1. Identify whether the remote call returns a set of rows or a single value.
2. Replace the database link reference with `oracle_query` or `oracle_scalar`.
3. Make the remote statement explicit, parameterize inputs, and declare PostgreSQL output types.

For simple SELECTs, WHERE filters, JOINs, and aggregates, keep the Oracle-side SQL intact and move only the access mechanism to `oracle_query`. For scalar function calls, use `oracle_scalar` with careful casting and awareness that the current implementation may evaluate more than the strict first-row-first-column contract suggests.

The branch also highlights important gaps: lack of PL/SQL-based DML and OUT-parameter support in the reviewed code, weak statement-type validation, incomplete bind-variable validation, conservative memory behavior, and documentation inconsistencies. Future migration guides should account for these limitations and prefer wrapper functions that validate placeholders, normalize generated SQL, and translate Oracle-specific errors into readable PostgreSQL diagnostics.