# Database Link Migration

<cite>
**Referenced Files in This Document**
- [README.oracle_fdw](file://README.oracle_fdw)
- [REVIEW_feature-oracle-query.md](file://REVIEW_feature-oracle-query.md)
- [doc/usage-examples.md](file://doc/usage-examples.md)
- [CHANGELOG](file://CHANGELOG)
- [oracle_fdw--1.2.sql](file://oracle_fdw--1.2.sql)
- [oracle_fdw--1.3.sql](file://oracle_fdw--1.3.sql)
- [oracle_fdw--1.2--1.3.sql](file://oracle_fdw--1.2--1.3.sql)
- [sql/oracle_fdw.sql](file://sql/oracle_fdw.sql)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Project Structure](#project-structure)
3. [Core Components](#core-components)
4. [Architecture Overview](#architecture-overview)
5. [Detailed Component Analysis](#detailed-component-analysis)
6. [Migration Rules](#migration-rules)
7. [Automated Conversion Strategies](#automated-conversion-strategies)
8. [Step-by-Step Migration Workflow](#step-by-step-migration-workflow)
9. [Compatibility Matrix](#compatibility-matrix)
10. [Performance Considerations](#performance-considerations)
11. [Troubleshooting Guide](#troubleshooting-guide)
12. [Conclusion](#conclusion)

## Introduction
This document explains how to migrate Oracle database link usage from an Oracle database into PostgreSQL using the `oracle_fdw` fork on branch `feature/oracle-query`. The migration replaces DBLINK-style calls with native PostgreSQL functions exposed by the extension:

- `oracle_query(server, statement, params)` returns a typed result set.
- `oracle_scalar(server, statement, params)` returns one scalar value as text.
- `oracle_call(server, func, VARIADIC args)` calls a remote function that may modify data.
- `oracle_exec(server, block, VARIADIC args)` executes an anonymous PL/SQL block and reads its `OUT` result bind.
- `oracle_execute(server, statement)` executes statements without returning rows, such as DDL or standalone DML.

The fork is explicitly intended for migrating code that uses Oracle database links and remote PL/SQL functions/packages. It adds these four new functions while keeping existing foreign table scanning behavior intact.

**Section sources**
- [README.oracle_fdw](file://README.oracle_fdw)
- [REVIEW_feature-oracle-query.md](file://REVIEW_feature-oracle-query.md)

## Project Structure
At the repository level, the migration-relevant material is spread across documentation, SQL extension scripts, tests, expected output, and a review report:

```mermaid
graph TB
    Root["Repository root"]
    Doc["Documentation<br/>README, usage examples, upgrade notes"]
    SqlScripts["Extension SQL scripts<br/>1.2, 1.3, upgrade script"]
    Tests["Test inputs<br/>sql/oracle_fdw.sql"]
    Expected["Expected outputs<br/>expected/oracle_fdw*.out"]
    Review["Review report<br/>REVIEW_feature-oracle-query.md"]
    Changelog["Version history<br/>CHANGELOG"]

    Root --> Doc
    Root --> SqlScripts
    Root --> Tests
    Root --> Expected
    Root --> Review
    Root --> Changelog
```

**Diagram sources**
- [README.oracle_fdw](file://README.oracle_fdw)
- [doc/usage-examples.md](file://doc/usage-examples.md)
- [oracle_fdw--1.2.sql](file://oracle_fdw--1.2.sql)
- [oracle_fdw--1.3.sql](file://oracle_fdw--1.3.sql)
- [oracle_fdw--1.2--1.3.sql](file://oracle_fdw--1.2--1.3.sql)
- [sql/oracle_fdw.sql](file://sql/oracle_fdw.sql)
- [REVIEW_feature-oracle-query.md](file://REVIEW_feature-oracle-query.md)
- [CHANGELOG](file://CHANGELOG)

**Section sources**
- [README.oracle_fdw](file://README.oracle_fdw)
- [doc/usage-examples.md](file://doc/usage-examples.md)
- [oracle_fdw--1.2.sql](file://oracle_fdw--1.2.sql)
- [oracle_fdw--1.3.sql](file://oracle_fdw--1.3.sql)
- [oracle_fdw--1.2--1.3.sql](file://oracle_fdw--1.2--1.3.sql)
- [sql/oracle_fdw.sql](file://sql/oracle_fdw.sql)
- [REVIEW_feature-oracle-query.md](file://REVIEW_feature-oracle-query.md)
- [CHANGELOG](file://CHANGELOG)

## Core Components
The migration centers on five executable entry points provided by `oracle_fdw`:

| Function | Purpose | Return type | Typical DBLINK replacement pattern |
|---|---|---|---|
| `oracle_execute` | Run remote SQL without row results | `void` | Standalone DDL, setup, cleanup |
| `oracle_query` | Execute a remote query and return all rows | `SETOF record` | Remote table scans and bulk function results |
| `oracle_scalar` | Execute a remote query and return first column of first row | `text` | Single-value function calls in expressions and conditions |
| `oracle_call` | Call a remote function through anonymous PL/SQL | `text` | Remote functions that modify data or need PL/SQL context |
| `oracle_exec` | Execute anonymous PL/SQL with an `OUT` result bind | `text` | Procedures with `OUT` parameters |

### Extension Object Evolution
The extension evolves from version 1.2 to version 1.3:

| Version | New or modified objects |
|---|---|
| 1.2 | Foreign data wrapper handler, validator, connection helper, diagnostics, `oracle_execute`, and the `oracle_fdw` foreign data wrapper |
| 1.3 | Adds `oracle_query`, `oracle_scalar`, `oracle_call`, `oracle_exec`; revokes their `EXECUTE` privileges from `PUBLIC`; keeps existing objects compatible |

```mermaid
flowchart TD
    Start["Install oracle_fdw 1.2"] --> BaseObjects["Base objects:<br/>handler, validator,<br/>oracle_close_connections,<br/>oracle_diag,<br/>oracle_execute,<br/>foreign data wrapper"]
    BaseObjects --> Upgrade["Upgrade to 1.3"]
    Upgrade --> NewFunctions["New functions:<br/>oracle_query,<br/>oracle_scalar,<br/>oracle_call,<br/>oracle_exec"]
    NewFunctions --> Privileges["Revoke EXECUTE from PUBLIC<br/>for all callable functions"]
```

**Diagram sources**
- [oracle_fdw--1.2.sql](file://oracle_fdw--1.2.sql)
- [oracle_fdw--1.3.sql](file://oracle_fdw--1.3.sql)
- [oracle_fdw--1.2--1.3.sql](file://oracle_fdw--1.2--1.3.sql)

**Section sources**
- [oracle_fdw--1.2.sql](file://oracle_fdw--1.2.sql)
- [oracle_fdw--1.3.sql](file://oracle_fdw--1.3.sql)
- [oracle_fdw--1.2--1.3.sql](file://oracle_fdw--1.2--1.3.sql)
- [README.oracle_fdw](file://README.oracle_fdw)

## Architecture Overview
The migration architecture replaces direct Oracle DBLINK access with PostgreSQL calling into the Oracle server through `oracle_fdw`.

```mermaid
sequenceDiagram
    participant App as "PostgreSQL application"
    participant PG as "PostgreSQL executor"
    participant Fdw as "oracle_fdw C implementation"
    participant OCI as "Oracle client library"
    participant Ora as "Oracle server"

    App->>PG: "Call oracle_query / oracle_scalar / oracle_call / oracle_exec"
    PG->>Fdw: "Invoke function API"
    Fdw->>OCI: "Prepare/bind/execute statement"
    OCI->>Ora: "Send SQL or PL/SQL over session"
    Ora-->>OCI: "Return rows, status, or error"
    OCI-->>Fdw: "Convert values to PostgreSQL types"
    Fdw-->>PG: "Return rows or scalar text"
    PG-->>App: "Deliver result"
```

Key architectural points:

- `oracle_query` is a set-returning function. It prepares a statement, describes columns, binds positional parameters, defines output columns as strings, fetches rows, converts them according to a column definition list, and returns them to PostgreSQL.
- `oracle_scalar` is optimized conceptually for single-value use, but its current implementation fetches more than strictly necessary; it is still the preferred replacement for DBLINK-style scalar function calls.
- `oracle_call` wraps a remote function call in an anonymous PL/SQL block so Oracle allows DML inside functions called from SQL-like contexts and supports an `OUT` bind for the return value.
- `oracle_exec` accepts a ready-made anonymous PL/SQL block and expects it to assign a result to the `:p0` bind.
- `oracle_execute` remains the tool for arbitrary statements that do not return rows, including DDL and standalone DML.

**Diagram sources**
- [README.oracle_fdw](file://README.oracle_fdw)
- [REVIEW_feature-oracle-query.md](file://REVIEW_feature-oracle-query.md)
- [doc/usage-examples.md](file://doc/usage-examples.md)

## Detailed Component Analysis

### `oracle_query`
`oracle_query` is the primary replacement for DBLINK-style table scans and bulk remote function results.

- **Inputs:** server name, dynamic SQL string, optional positional parameter array.
- **Output:** `SETOF record`. Every call must declare a column definition list.
- **Parameter binding:** Positional placeholders `:1`, `:2`, ... are bound from the `params` array. `NULL` elements bind SQL `NULL`.
- **Result handling:** Oracle returns values as strings; PostgreSQL converts them to the declared column types.
- **Materialization:** The current implementation collects the complete result before PostgreSQL applies `LIMIT` or `OFFSET`. To reduce remote work, add a row limit directly in the remote statement using `ROWNUM`, `FETCH FIRST ... ROWS ONLY`, or a restrictive `WHERE` clause.
- **Column limits:** A declared result column must not be wider than 16383 characters.
- **Type guidance:** Use `timestamp` for Oracle `DATE` if time information matters. LOBs, `LONG`, and user-defined types should be cast explicitly on the Oracle side.
- **NUL handling:** Result values containing embedded NUL bytes are rejected.

```mermaid
flowchart TD
    Enter["Enter oracle_query"] --> ParseParams["Parse params array"]
    ParseParams --> Prepare["Prepare remote statement"]
    Prepare --> Describe["Describe result columns"]
    Describe --> DefineCols["Define output columns as strings"]
    DefineCols --> BindCheck{"Bind count matches<br/>placeholder count?"}
    BindCheck -->|No| ErrorParams["Report bind parameter mismatch"]
    BindCheck -->|Yes| FetchLoop["Fetch rows"]
    FetchLoop --> Convert["Convert strings to declared types"]
    Convert --> ValidateWidth{"Declared width <= 16383?"}
    ValidateWidth -->|No| ErrorWidth["Reject overly wide column"]
    ValidateWidth --> Emit["Emit tuple to PostgreSQL"]
    Emit --> MoreRows{"More rows?"}
    MoreRows -->|Yes| FetchLoop
    MoreRows -->|No| Exit["Exit"]
    ErrorParams --> Exit
    ErrorWidth --> Exit
```

**Diagram sources**
- [REVIEW_feature-oracle-query.md](file://REVIEW_feature-oracle-query.md)
- [doc/usage-examples.md](file://doc/usage-examples.md)

**Section sources**
- [README.oracle_fdw](file://README.oracle_fdw)
- [REVIEW_feature-oracle-query.md](file://REVIEW_feature-oracle-query.md)
- [doc/usage-examples.md](file://doc/usage-examples.md)

### `oracle_scalar`
`oracle_scalar` is the closest functional analogue to DBLINK-style scalar function calls such as `pkg.func@dblink(...)`.

- **Inputs:** server name, dynamic SQL string, optional positional parameter array.
- **Output:** `text`. Cast to the required PostgreSQL type.
- **Semantics:** Returns the first column of the first result row; returns `NULL` when no row exists or the first value is `NULL`.
- **Caveat:** Although documented as ignoring later rows and columns, the current implementation can still evaluate additional rows and columns, which matters for performance and error semantics.
- **Recommended use:** Single-value function calls in assignments, expressions, and conditions.

```mermaid
flowchart TD
    Enter["Enter oracle_scalar"] --> Prepare["Prepare remote statement"]
    Prepare --> Describe["Describe columns"]
    Describe --> Define["Define columns as strings"]
    Define --> Fetch["Fetch first row"]
    Fetch --> FirstCol["Read first column"]
    FirstCol --> ReturnText["Return as text"]
```

**Diagram sources**
- [REVIEW_feature-oracle-query.md](file://REVIEW_feature-oracle-query.md)
- [doc/usage-examples.md](file://doc/usage-examples.md)

**Section sources**
- [README.oracle_fdw](file://README.oracle_fdw)
- [REVIEW_feature-oracle-query.md](file://REVIEW_feature-oracle-query.md)
- [doc/usage-examples.md](file://doc/usage-examples.md)

### `oracle_call`
`oracle_call` is designed for remote functions that may perform DML.

- **Inputs:** server name, function name (one to three unquoted identifier segments), variadic argument array.
- **Output:** `text`. The result is returned through an `OUT` bind `:p0`.
- **Binding:** Arguments bind to `:p1`, `:p2`, ...; `NULL` arguments bind SQL `NULL`.
- **PL/SQL wrapper:** Internally uses an anonymous PL/SQL block so Oracle permits DML inside functions invoked from SQL-like execution paths.
- **Result size:** The returned text is limited to 32767 bytes. For larger results, write to a table or return a CLOB and read it through `oracle_query`.
- **Transaction behavior:** DML participates in the local transaction, including savepoints and subtransactions, except for operations with their own commit rules such as autonomous transactions or DDL.

```mermaid
sequenceDiagram
    participant Pg as "PostgreSQL"
    participant Fdw as "oracle_fdw"
    participant Ora as "Oracle server"

    Pg->>Fdw: "oracle_call(server, 'schema.func', args)"
    Fdw->>Fdw: "Build anonymous PL/SQL block"
    Fdw->>Ora: "Execute BEGIN :p0 := schema.func(:p1, ...); END;"
    Ora-->>Fdw: "Return OUT value via :p0"
    Fdw-->>Pg: "Return text result"
```

**Diagram sources**
- [doc/usage-examples.md](file://doc/usage-examples.md)
- [REVIEW_feature-oracle-query.md](file://REVIEW_feature-oracle-query.md)

**Section sources**
- [doc/usage-examples.md](file://doc/usage-examples.md)
- [REVIEW_feature-oracle-query.md](file://REVIEW_feature-oracle-query.md)

### `oracle_exec`
`oracle_exec` executes a prepared anonymous PL/SQL block.

- **Inputs:** server name, block text, variadic argument array.
- **Output:** `text`. The block must assign its result to `:p0`.
- **Binding:** Arguments bind to `:p1`, `:p2`, ...
- **Use case:** Procedures with `OUT` parameters.
- **Restriction:** If the block does not assign `:p0`, use `oracle_execute` instead.

```mermaid
flowchart TD
    Enter["Enter oracle_exec"] --> ValidateBlock["Validate block assigns :p0"]
    ValidateBlock --> BindArgs["Bind :p1..:N"]
    BindArgs --> Execute["Execute anonymous PL/SQL block"]
    Execute --> ReadOut["Read :p0"]
    ReadOut --> Limit{"Length <= 32767?"}
    Limit -->|No| ErrorLarge["Reject oversized result"]
    Limit -->|Yes| Return["Return text"]
```

**Diagram sources**
- [doc/usage-examples.md](file://doc/usage-examples.md)

**Section sources**
- [doc/usage-examples.md](file://doc/usage-examples.md)

### `oracle_execute`
`oracle_execute` remains unchanged and is used for statements without row results.

- **Inputs:** server name, statement text.
- **Output:** `void`.
- **Typical use:** DDL, initialization, cleanup, and standalone DML.
- **Important caveat:** DDL in Oracle issues an implicit `COMMIT`. Do not use it inside multi-statement transactions where rollback is expected.

**Section sources**
- [README.oracle_fdw](file://README.oracle_fdw)
- [doc/usage-examples.md](file://doc/usage-examples.md)

## Migration Rules
This section provides systematic transformation rules for replacing DBLINK-style Oracle code with `oracle_*` functions.

### Rule Group 1: Simple Scalar Function Calls
Replace DBLINK-style scalar function calls with `oracle_scalar`.

| Category | Before pattern | After pattern | Notes |
|---|---|---|---|
| Package function | `pkg.func@dblink(arg1, arg2)` | `oracle_scalar('server', 'SELECT pkg.func(:1, :2) FROM dual', ARRAY[arg1::text, arg2::text])` | Cast arguments to text; cast result to target type |
| Schema-qualified function | `schema.func@dblink(...)` | `oracle_scalar('server', 'SELECT schema.func(...) FROM dual', ...)` | Same binding and casting rules |
| Expression use | `WHERE col = pkg.func@dblink(id)` | `WHERE col = oracle_scalar('server', 'SELECT pkg.func(:1) FROM dual', ARRAY[id::text])::target_type` | Wrap in a subquery or expression as needed |

**Rule details:**
- Always pass arguments as text and cast the returned `text` to the desired PostgreSQL type.
- Keep the remote statement minimal: select only what is needed.
- Avoid unnecessary joins in the remote statement when PostgreSQL can join locally.

### Rule Group 2: Set-Returning Queries
Replace DBLINK-style table scans with `oracle_query`.

| Category | Before pattern | After pattern | Notes |
|---|---|---|---|
| Remote table scan | `SELECT * FROM remote_table@dblink WHERE id = :id` | `SELECT q.* FROM oracle_query('server', 'SELECT * FROM remote_table WHERE id = :1', ARRAY[id::text]) AS q(id int, col text, ...)` | Declare column types explicitly |
| Bulk function result | `SELECT val FROM pkg.bulk_func@dblink()` | `SELECT q.val FROM oracle_query('server', 'SELECT pkg.bulk_func() FROM dual') AS q(val numeric)` | Add a row limit remotely if the result is large |
| Join candidate | `FROM remote_table@dblink r JOIN local_table l ON r.id = l.id` | `FROM oracle_query('server', 'SELECT id, col FROM remote_table WHERE id IN (...)', ...) AS q(...) JOIN local_table l ON q.id = l.id` | Push down only necessary filters |

**Rule details:**
- `oracle_query` requires a column definition list.
- Large results are materialized before PostgreSQL applies `LIMIT`; therefore, restrict the remote query itself.
- Use `ROWNUM`, `FETCH FIRST ... ROWS ONLY`, or a tight `WHERE` clause to reduce remote work.

### Rule Group 3: WHERE Clause Translation
DBLINK queries often rely on Oracle-specific syntax or remote evaluation. During migration:

| Situation | Transformation rule |
|---|---|
| Remote filter is cheap and selective | Keep it in the remote `oracle_query` statement |
| Remote filter depends on local data | Pull the data into PostgreSQL and apply the filter locally |
| Complex remote predicate | Prefer pushing only equality or index-friendly predicates; rewrite complex logic in PostgreSQL |
| Aggregates on remote tables | Keep aggregates in `oracle_query` if they reduce data volume; otherwise, bring rows and aggregate locally |
| Pagination | Add remote row limiting rather than relying solely on PostgreSQL `LIMIT` after `oracle_query` |

### Rule Group 4: JOIN Rewriting
DBLINK joins are expensive because they move data across the network.

| Pattern | Migration approach |
|---|---|
| `remote@dblink JOIN local` | Rewrite as `oracle_query(...)` producing a small, filtered set, then join locally |
| `local JOIN remote@dblink` | Reverse the join order logically; execute the remote part first with narrow projection |
| Multiple remote tables | Prefer fetching each remote table separately and joining in PostgreSQL unless Oracle-side join pushdown is proven necessary |
| Aggregated joins | Aggregate remotely only when the aggregation significantly reduces rows; otherwise, aggregate locally |

### Rule Group 5: Aggregate Function Adaptation
Aggregate adaptation depends on whether the aggregate is needed to reduce data transfer:

| Case | Recommendation |
|---|---|
| Remote aggregate reduces rows | Keep it in `oracle_query` |
| Local aggregate needs full detail | Fetch raw rows through `oracle_query` and aggregate in PostgreSQL |
| Mixed remote/local aggregates | Perform the smallest useful remote aggregation, then finish in PostgreSQL |
| Window functions | Evaluate whether Oracle window logic can be rewritten in PostgreSQL; prefer local evaluation when possible |

### Rule Group 6: Stored Procedure and PL/SQL Invocation
Replace DBLINK procedure calls and PL/SQL function calls as follows:

| Scenario | Before pattern | After pattern |
|---|---|---|
| Remote function without DML | `pkg.func@dblink(args)` | `oracle_scalar('server', 'SELECT pkg.func(...) FROM dual', params)` |
| Remote function with DML | `pkg.dml_func@dblink(args)` | `oracle_call('server', 'pkg.dml_func', args::text[])` |
| Procedure with `OUT` parameter | `pkg.proc@dblink(in_arg, out_arg)` | `oracle_exec('server', 'BEGIN pkg.proc(:p1, :p0); END;', ARRAY[in_arg::text])` |
| Anonymous PL/SQL without result | `EXECUTE IMMEDIATE ...@dblink` | `oracle_execute('server', 'BEGIN ... END;')` |
| Anonymous PL/SQL with result | Custom PL/SQL assignment | `oracle_exec('server', 'BEGIN ... ; :p0 := result; END;', args)` |

**Section sources**
- [README.oracle_fdw](file://README.oracle_fdw)
- [doc/usage-examples.md](file://doc/usage-examples.md)
- [REVIEW_feature-oracle-query.md](file://REVIEW_feature-oracle-query.md)

## Automated Conversion Strategies
Automated conversion should be implemented in phases rather than one global regex replace.

### Phase 1: Inventory DBLINK Usage
Identify all DBLINK references:

- Search for `@dblink`, `@database_link`, and package/function patterns that resemble DBLINK calls.
- Classify each occurrence as scalar, set-returning, DML-invoking, or procedure-based.
- Record the surrounding query context: `SELECT`, `WHERE`, `JOIN`, `INSERT`, `UPDATE`, `DELETE`, or procedural code.

### Phase 2: Template-Based Rewrites
Use category-specific templates:

| Category | Input template | Output template |
|---|---|---|
| Scalar function | `func_name@dblink(params)` | `oracle_scalar('server', 'SELECT func_name(...) FROM dual', ARRAY[param1::text, ...])` |
| Set query | `table_or_view@dblink(filter)` | `oracle_query('server', 'SELECT ... FROM table_or_view WHERE ...', ARRAY[...])` |
| DML function | `dml_func@dblink(params)` | `oracle_call('server', 'dml_func', ARRAY[param1::text, ...])` |
| Procedure | `proc@dblink(in, out)` | `oracle_exec('server', 'BEGIN proc(:p1, :p0); END;', ARRAY[in::text])` |

### Phase 3: Parameter Binding Validation
After rewriting:

- Ensure every placeholder `:1`, `:2`, ... corresponds to a positional element in the `params` array.
- Reject named placeholders like `:name`.
- Verify placeholders are consecutive.
- Cast Oracle-compatible text values explicitly where needed.

### Phase 4: WHERE and JOIN Preservation Audit
For each rewritten query:

- Confirm that pushed-down filters remain correct.
- Check that joins no longer move excessive data across the network.
- Replace unsupported Oracle constructs with PostgreSQL equivalents where feasible.

### Phase 5: Type and Column Definition Audit
For `oracle_query`:

- Generate a column definition list matching the selected columns.
- Map Oracle types to PostgreSQL types.
- Mark `RAW` columns carefully: they are supported as text; binary mapping to `bytea` has special handling.
- Mark `DATE` columns: consider using `timestamp` when time components matter.

### Phase 6: Safety Checks
Before deployment:

- Revoke `EXECUTE` from `PUBLIC` on new functions if not already done.
- Grant `EXECUTE` only to application roles.
- Validate that `oracle_call` and `oracle_exec` are used only where DML or PL/SQL context is required.

**Section sources**
- [README.oracle_fdw](file://README.oracle_fdw)
- [doc/usage-examples.md](file://doc/usage-examples.md)
- [REVIEW_feature-oracle-query.md](file://REVIEW_feature-oracle-query.md)

## Step-by-Step Migration Workflow

### Phase 1: Assessment
1. Install `oracle_fdw` version 1.2 and verify existing foreign table access works.
2. Upgrade to version 1.3 to expose the new functions.
3. Catalog all DBLINK usages:
   - File path
   - Query or procedure
   - Data direction: read-only, write, or mixed
   - Parameters and return types
4. Identify high-risk items:
   - Functions performing DML
   - Procedures with `OUT` parameters
   - Large result sets
   - Distributed transactions
   - Oracle-specific date, RAW, LOB, or geometry usage

### Phase 2: Prototype Conversion
Choose a small, representative subset:

- One scalar function call.
- One set-returning query.
- One DML function call.
- One procedure with an `OUT` parameter.
- One query involving `WHERE`, `JOIN`, and an aggregate.

Run prototype conversions against a test Oracle instance.

### Phase 3: Batch Conversion
Apply automated templates to the rest of the codebase. Preserve original files in a migration branch until validation completes.

### Phase 4: Unit Testing
For each converted module:

- Compare DBLINK and new function results.
- Test empty results, `NULL` values, and invalid inputs.
- Test parameter binding, including repeated and missing parameters.
- Test transaction rollback behavior.
- Test error propagation from Oracle.

### Phase 5: Integration Testing
Validate end-to-end workflows:

- Read-heavy workloads.
- Write-heavy workloads.
- Mixed read/write transactions.
- High-cardinality joins.
- Large result sets.
- Concurrent connections.

### Phase 6: Performance Validation
Compare execution plans and timing:

- Number of round trips.
- Network payload size.
- Remote vs local computation balance.
- Memory usage for large `oracle_query` results.
- Cursor and connection behavior.

### Phase 7: Rollback Plan
Keep a rollback strategy:

- Retain the original DBLINK-based code in a feature branch.
- Keep the old extension installation available.
- Document privilege changes caused by `REVOKE ALL ... FROM PUBLIC`.
- Be prepared to restore explicit `GRANT EXECUTE` statements if upgrading from a pre-privilege state.

**Section sources**
- [oracle_fdw--1.2.sql](file://oracle_fdw--1.2.sql)
- [oracle_fdw--1.3.sql](file://oracle_fdw--1.3.sql)
- [oracle_fdw--1.2--1.3.sql](file://oracle_fdw--1.2--1.3.sql)
- [doc/usage-examples.md](file://doc/usage-examples.md)
- [REVIEW_feature-oracle-query.md](file://REVIEW_feature-oracle-query.md)

## Compatibility Matrix

### PostgreSQL and Oracle Versions
The project documentation and CI coverage indicate:

| Component | Supported or tested range | Notes |
|---|---|---|
| PostgreSQL | 15+ required; examples verified on 18.x | CHANGELOG requires PostgreSQL 15 or better |
| Oracle server | Tested against 21c and 23ai in CI | README and usage examples reference 21c and 23ai |
| Oracle Instant Client | 19.30 and 23.26 referenced | Matching client/server combinations are used in CI |

**Section sources**
- [CHANGELOG](file://CHANGELOG)
- [doc/usage-examples.md](file://doc/usage-examples.md)

### Function Compatibility
| Function | Supports SELECT | Supports DML | Supports procedures | Supports OUT binds | Requires column definition list |
|---|---:|---:|---:|---:|---:|
| `oracle_execute` | No | Yes | Indirectly via PL/SQL blocks | No | No |
| `oracle_query` | Yes | Not directly; DML in functions fails in SQL context | No | No | Yes |
| `oracle_scalar` | Yes | Not directly; DML in functions fails in SQL context | No | No | No |
| `oracle_call` | Wraps function call in PL/SQL | Yes | No | Yes via `:p0` | No |
| `oracle_exec` | Executes PL/SQL block | Yes | Yes | Yes via `:p0` | No |

### Data Type Compatibility
| Oracle type | Recommended PostgreSQL handling | Caveats |
|---|---|---|
| `NUMBER` | Numeric or integer casts | Pass as text; cast to target type |
| `VARCHAR2` | `text` or `varchar` | Straightforward text mapping |
| `DATE` | Prefer `timestamp` | Oracle `DATE` loses time when mapped to PostgreSQL `date` |
| `TIMESTAMP WITH TIME ZONE` | `timestamp with time zone` | Timezone-aware mapping |
| `INTERVAL DAY TO SECOND` | `interval` | Text representation required |
| `RAW` | Prefer `text`; binary mapping to `bytea` has special handling | Raw hex representation may appear when handled as text |
| `CLOB` / `NCLOB` | Cast explicitly on Oracle side or handle through supported paths | Direct large object support varies by implementation path |
| User-defined types | Cast explicitly | Not automatically converted by dynamic query path |

**Section sources**
- [README.oracle_fdw](file://README.oracle_fdw)
- [doc/usage-examples.md](file://doc/usage-examples.md)
- [REVIEW_feature-oracle-query.md](file://REVIEW_feature-oracle-query.md)
- [CHANGELOG](file://CHANGELOG)

## Performance Considerations

### Round Trips
- DBLINK calls in loops can cause many network round trips.
- `oracle_query` consolidates multiple rows into one remote call.
- `oracle_scalar` replaces per-row DBLINK function calls with a single call when appropriate.

### Data Movement
- Move only necessary columns and rows across the network.
- Push down selective filters.
- Avoid moving entire remote tables into PostgreSQL for local processing.

### Materialization Limits
- `oracle_query` materializes the full result before PostgreSQL applies `LIMIT`.
- Add remote row limits for large datasets.
- Monitor memory usage during long-running queries.

### Transaction Behavior
- DML through `oracle_call` participates in the local transaction.
- `oracle_execute` follows Oracle commit rules; DDL commits immediately.
- Autonomous transactions are unaffected by local transaction control.

### Connection and Cursor Management
- Connections are cached per session.
- Statement handles and cursors must be closed properly.
- Long-running queries benefit from cancellation support and bounded prefetch behavior.

**Section sources**
- [README.oracle_fdw](file://README.oracle_fdw)
- [REVIEW_feature-oracle-query.md](file://REVIEW_feature-oracle-query.md)
- [doc/usage-examples.md](file://doc/usage-examples.md)
- [CHANGELOG](file://CHANGELOG)

## Troubleshooting Guide

### ORA-14551: Cannot perform DML inside a query
**Symptom:** Calling a function that modifies data through `oracle_query` or `oracle_scalar` fails.

**Cause:** Plain SQL execution does not allow DML inside functions called from SQL.

**Resolution:**
- Use `oracle_call` for functions that modify data.
- Use `oracle_exec` for procedures with `OUT` parameters.
- Reserve `oracle_query` and `oracle_scalar` for read-only SQL.

**Section sources**
- [REVIEW_feature-oracle-query.md](file://REVIEW_feature-oracle-query.md)
- [doc/usage-examples.md](file://doc/usage-examples.md)

### ORA-00904: Invalid identifier for procedure call
**Symptom:** Calling a procedure through a `SELECT`-style statement fails.

**Cause:** Procedures cannot be called from `SELECT`; they require PL/SQL context.

**Resolution:**
- Use `oracle_exec` with an anonymous PL/SQL block.
- Assign the result to `:p0` when a return value is needed.

**Section sources**
- [REVIEW_feature-oracle-query.md](file://REVIEW_feature-oracle-query.md)
- [doc/usage-examples.md](file://doc/usage-examples.md)

### Bind Parameter Mismatch
**Symptom:** Errors about unbound variables or illegal variable names.

**Cause:** Placeholder count or numbering does not match the `params` array.

**Resolution:**
- Use positional placeholders `:1`, `:2`, ...
- Ensure placeholders are consecutive.
- Match the number of placeholders to the length of the `params` array.
- Cast parameters to text and pass `NULL` elements for SQL `NULL`.

**Section sources**
- [REVIEW_feature-oracle-query.md](file://REVIEW_feature-oracle-query.md)
- [doc/usage-examples.md](file://doc/usage-examples.md)

### RAW Column Handling
**Symptom:** Declaring a `RAW` column as `bytea` produces unexpected binary content.

**Cause:** Dynamic query handling treats `RAW` as a string by default; `bytea` input parsing differs from raw hex bytes.

**Resolution:**
- Use `text` for `RAW` columns when simple inspection is sufficient.
- Use `decode(...)` in PostgreSQL or cast explicitly on the Oracle side when binary semantics are required.
- Follow the updated CHANGELOG fix for improved `RAW` handling.

**Section sources**
- [REVIEW_feature-oracle-query.md](file://REVIEW_feature-oracle-query.md)
- [CHANGELOG](file://CHANGELOG)

### Subtransaction Rollback Issues
**Symptom:** Remote DML survives a subtransaction abort when the first Oracle call occurs inside a subtransaction.

**Cause:** Certain connection paths did not track the PostgreSQL transaction nesting level correctly.

**Resolution:**
- Use the patched version described in the CHANGELOG.
- Test rollback scenarios explicitly.
- Avoid relying on implicit behavior; validate with subtransaction tests.

**Section sources**
- [REVIEW_feature-oracle-query.md](file://REVIEW_feature-oracle-query.md)
- [CHANGELOG](file://CHANGELOG)

### Privilege Changes After Upgrade
**Symptom:** Roles lose access to callable functions after upgrading to 1.3.

**Cause:** The upgrade revokes `EXECUTE` from `PUBLIC` for `oracle_query`, `oracle_scalar`, `oracle_call`, `oracle_exec`, and `oracle_execute`.

**Resolution:**
- Save existing privileges before upgrade.
- Re-grant `EXECUTE` only to required roles.
- Avoid granting to `PUBLIC` for security reasons.

**Section sources**
- [oracle_fdw--1.2--1.3.sql](file://oracle_fdw--1.2--1.3.sql)
- [oracle_fdw--1.3.sql](file://oracle_fdw--1.3.sql)
- [doc/usage-examples.md](file://doc/usage-examples.md)

## Conclusion
Migrating from Oracle DBLINKs to `oracle_fdw` functions is a structured process:

- Use `oracle_query` for read-only result sets.
- Use `oracle_scalar` for single-value function calls.
- Use `oracle_call` for remote functions that may perform DML.
- Use `oracle_exec` for procedures with `OUT` parameters or custom PL/SQL blocks.
- Use `oracle_execute` for DDL and statements without row results.

Successful migration depends on careful classification of DBLINK usage, conservative rewriting of WHERE clauses and joins, explicit parameter binding, robust testing, and controlled privilege management. The `feature/oracle-query` branch provides the foundation for this migration while preserving existing foreign table functionality.