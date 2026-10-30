# PL/SQL Call Functions

<cite>
**Referenced Files in This Document**
- [README.oracle_fdw](file://README.oracle_fdw)
- [REVIEW_feature-oracle-query.md](file://REVIEW_feature-oracle-query.md)
- [REVIEW_feature-oracle-query_f6bac80.md](file://REVIEW_feature-oracle-query_f6bac80.md)
- [sql/oracle_fdw.sql](file://sql/oracle_fdw.sql)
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
10. [Appendices](#appendices)

## Introduction
This document explains the PL/SQL call functions introduced by the Oracle FDW fork for invoking remote Oracle procedures, functions, and anonymous blocks from PostgreSQL:

- `oracle_call(server, func, args...)` calls a remote function that may perform DML and returns its scalar result through an OUT bind.
- `oracle_exec(server, block, args...)` executes an arbitrary anonymous PL/SQL block that must assign its result to the OUT bind parameter `:p0`.

These functions complement the existing dynamic query interface:

- `oracle_query(server, statement, params[])` returns a set of rows with a column definition list.
- `oracle_scalar(server, statement, params[])` returns one value as text without a column definition list.

The fork’s purpose is to help migrate code that uses Oracle database links and remote PL/SQL calls into PostgreSQL while preserving behavior such as transaction participation, error visibility, and positional parameter binding.

**Section sources**
- [README.oracle_fdw:25-60](file://README.oracle_fdw#L25-L60)
- [README.oracle_fdw:120-180](file://README.oracle_fdw#L120-L180)

## Project Structure
The relevant evidence for this documentation comes from:

| Area | Role |
|---|---|
| Extension README | Public API description, usage rules, migration guidance, limits, and caveats for all four dynamic functions. |
| Review reports | Security, correctness, robustness, test coverage, and implementation findings for the branch containing `oracle_call` and `oracle_exec`. |
| Test installation script | Setup statements, schema creation, and regression tests demonstrating parameter binding, error cases, transaction behavior, and expected outputs. |

```mermaid
graph TB
    User["PostgreSQL user"] --> Call["oracle_call(...)"]
    User --> Exec["oracle_exec(...)"]
    User --> Query["oracle_query(...)"]
    User --> Scalar["oracle_scalar(...)"]
    Call --> OCI["Oracle client / session"]
    Exec --> OCI
    Query --> OCI
    Scalar --> OCI
    OCI --> Remote["Remote Oracle server"]
```

[No sources needed since this diagram shows conceptual workflow, not actual code structure]

**Section sources**
- [README.oracle_fdw:25-60](file://README.oracle_fdw#L25-L60)
- [REVIEW_feature-oracle-query.md:15-40](file://REVIEW_feature-oracle-query.md#L15-L40)
- [REVIEW_feature-oracle-query_f6bac80.md:20-40](file://REVIEW_feature-oracle-query_f6bac80.md#L20-L40)

## Core Components

### `oracle_call(server, func, args...)`
`oracle_call` is the convenient wrapper for calling a remote Oracle function whose name can be represented as up to three unquoted identifier segments:

- `function`
- `schema.function`
- `schema.package.function`

It builds an anonymous PL/SQL block internally and binds arguments positionally as strings to `:p1`, `:p2`, and so on. The function result is returned through an OUT bind named `:p0`.

Key contract points:

| Aspect | Behavior |
|---|---|
| Return type | `text` |
| Result size limit | Up to 32,767 bytes, the maximum length of a PL/SQL `VARCHAR2` |
| NULL result | Returns PostgreSQL `NULL` when the remote function returns `NULL` |
| Argument binding | Each PostgreSQL argument becomes a string bound to the next positional placeholder |
| Function name validation | One to three identifier segments; segment length depends on the Oracle version (30 bytes before Oracle 12.2, 128 bytes since) |
| Quoted or overloaded names | Not supported directly; use `oracle_exec` |
| Transaction behavior | DML inside the function participates in the local PostgreSQL transaction, including savepoints and subtransactions, except for autonomous transactions or operations with their own commit rules |
| Connection privileges | Runs with the permissions of the current PostgreSQL role’s mapping to the Oracle server |

Use `oracle_call` when you are calling a simple-named remote function that may modify data. For more complex scenarios, use `oracle_exec`.

**Section sources**
- [README.oracle_fdw:201-280](file://README.oracle_fdw#L201-L280)
- [REVIEW_feature-oracle-query.md:15-40](file://REVIEW_feature-oracle-query.md#L15-L40)
- [REVIEW_feature-oracle-query_f6bac80.md:20-40](file://REVIEW_feature-oracle-query_f6bac80.md#L20-L40)

### `oracle_exec(server, block, args...)`
`oracle_exec` executes an arbitrary anonymous PL/SQL block and expects the block to assign its return value to the OUT bind parameter `:p0`. Arguments are bound as strings to positional placeholders `:p1`, `:p2`, and so on.

Key contract points:

| Aspect | Behavior |
|---|---|
| Return type | `text` |
| Required OUT bind | `:p0` must be assigned by the block |
| Argument binds | Positional `:p1`, `:p2`, ..., `:pN`; placeholders may be repeated |
| Placeholder validation | The number of bind variables is cross-checked against the count reported by Oracle |
| Missing `:p0` | Rejected with a hint indicating that `oracle_execute` should be used when no result is needed |
| Block flexibility | Supports quoted names, overloaded names, and arbitrary PL/SQL logic beyond a single function call |
| Result size limit | Up to 32,767 bytes |
| Transaction behavior | Same caveats as `oracle_call`: remote DDL implicitly commits, autonomous transactions do not participate in the local transaction, and write tracking has known limitations |

Use `oracle_exec` for:

- Procedures with OUT parameters.
- Functions requiring quoted or multi-part names.
- Arbitrary PL/SQL blocks that need exception handling, conditional logic, or multiple statements.
- Cases where `oracle_call`’s simple-name restriction is too restrictive.

**Section sources**
- [README.oracle_fdw:280-360](file://README.oracle_fdw#L280-L360)
- [REVIEW_feature-oracle-query.md:15-40](file://REVIEW_feature-oracle-query.md#L15-L40)
- [REVIEW_feature-oracle-query_f6bac80.md:20-40](file://REVIEW_feature-oracle-query_f6bac80.md#L20-L40)

### Relationship to `oracle_query` and `oracle_scalar`
The four dynamic functions split along two axes:

| Result shape | Query context | PL/SQL context |
|---|---|---|
| Set of rows | `oracle_query` | Not applicable |
| Single value | `oracle_scalar` | `oracle_call`, `oracle_exec` |

| Function | Best use case |
|---|---|
| `oracle_query` | Statement returns many rows or columns; requires a column definition list at the call site |
| `oracle_scalar` | Statement returns one value and does not modify data; returns `text` |
| `oracle_call` | Simple remote function name that may modify data |
| `oracle_exec` | Procedure with OUT parameters, quoted/overloaded names, or arbitrary PL/SQL block |

Important distinction: `oracle_scalar` is not equivalent to `oracle_query ... LIMIT 1`. `LIMIT` does not stop fetching rows from Oracle because PostgreSQL materializes the whole result first. `oracle_scalar` stops after the first row and first column but still evaluates the entire statement on the Oracle side.

**Section sources**
- [README.oracle_fdw:140-200](file://README.oracle_fdw#L140-L200)
- [README.oracle_fdw:360-480](file://README.oracle_fdw#L360-L480)

## Architecture Overview

```mermaid
sequenceDiagram
    participant PG as "PostgreSQL"
    participant Call as "oracle_call"
    participant Exec as "oracle_exec"
    participant Session as "Oracle session"
    participant DB as "Remote Oracle server"

    PG->>Call: "Call remote function"
    Call->>Session: "Connect and start transaction"
    Call->>DB: "Execute anonymous block with :p0 := func(:p1, ...)"
    DB-->>Call: "Return :p0 as text"
    Call-->>PG: "Return text or NULL"

    PG->>Exec: "Execute anonymous PL/SQL block"
    Exec->>Session: "Connect and start transaction"
    Exec->>DB: "Execute block assigning :p0"
    DB-->>Exec: "Return :p0 as text"
    Exec-->>PG: "Return text or NULL"
```

**Diagram sources**
- [README.oracle_fdw:201-360](file://README.oracle_fdw#L201-L360)
- [REVIEW_feature-oracle-query_f6bac80.md:20-40](file://REVIEW_feature-oracle-query_f6bac80.md#L20-L40)

## Detailed Component Analysis

### Parameter Mapping Between PostgreSQL and Oracle
Both `oracle_call` and `oracle_exec` pass arguments as strings to Oracle through positional bind parameters. There is no automatic per-parameter type conversion layer for these functions:

| PostgreSQL input | Oracle binding | Notes |
|---|---|---|
| Non-null `text` | String bound to `:pN` | Interpreted by Oracle according to its NLS settings |
| `NULL` argument | SQL `NULL` bind | Passed explicitly as a bind variable |
| Numeric values passed as text | Oracle interprets the string | Example: passing `'50'` works for `NUMBER` |
| Dates passed as text | Oracle interprets the string | Must match the session’s date format or be converted remotely |
| Empty string `''` | Binds as `NULL` in Oracle | This is documented behavior, not a PostgreSQL empty string |

For precise control, convert values on the Oracle side using functions such as `TO_DATE`, `TO_TIMESTAMP`, or explicit casts inside the statement or block.

**Section sources**
- [README.oracle_fdw:120-180](file://README.oracle_fdw#L120-L180)
- [README.oracle_fdw:201-280](file://README.oracle_fdw#L201-L280)
- [README.oracle_fdw:280-360](file://README.oracle_fdw#L280-L360)

### Complex Types, Collections, and LOB Handling
The dynamic query interface transfers columns as text. This has consequences for complex types:

| Type category | Behavior | Recommendation |
|---|---|---|
| Scalar types with sensible string representation | Supported directly | Use appropriate PostgreSQL target types |
| LOBs | CLOB/BLOB results are not supported as direct return values from `oracle_call` or `oracle_exec` | Write large results to a table or return a CLOB only via `oracle_query` with explicit conversion |
| RAW | Returned as a hex string | Declare result as `text` for hex representation; binary conversion to `bytea` requires care |
| User-defined types | Not directly supported by the text-based path | Convert explicitly with `CAST` or `TO_CHAR` |
| Collections | No native collection return support in the PL/SQL call path | Iterate or flatten on the Oracle side and return scalars or sets through `oracle_query` |

For `oracle_query`, RAW columns are transferred as hex strings. Declaring the column as `text` yields the hex representation; declaring it as `bytea` requires special handling because the raw hex string is not automatically interpreted as binary bytes.

**Section sources**
- [README.oracle_fdw:360-480](file://README.oracle_fdw#L360-L480)
- [REVIEW_feature-oracle-query.md:180-240](file://REVIEW_feature-oracle-query.md#L180-L240)
- [REVIEW_feature-oracle-query_f6bac80.md:150-200](file://REVIEW_feature-oracle-query_f6bac80.md#L150-L200)

### Migration Patterns from Oracle Database Links
The fork is explicitly designed to help migrate Oracle database link patterns into PostgreSQL.

#### Pure SELECT and Function Calls
| Oracle pattern | PostgreSQL equivalent |
|---|---|
| Assignment from remote function | Wrap `oracle_scalar` in a small PostgreSQL function with typed arguments and result |
| Remote function in `WHERE` | Replace `pkg.func@dblink(a, b)` with a wrapper around `oracle_scalar('server', 'SELECT pkg.func(:1, ...) FROM dual', ARRAY[a, ...])` |
| Bulk function evaluation | Prefer `oracle_query` to compute results remotely instead of calling once per row |

#### Functions That Modify Data
Oracle allows DML inside functions called from SQL in some contexts, but Oracle rejects DML inside a function invoked from a query. `oracle_call` solves this by executing the function inside an anonymous PL/SQL block rather than a pure SQL context.

#### Procedures with OUT Parameters
Procedures cannot be called through `SELECT`. Use `oracle_exec` and bind an OUT parameter as `:p0`.

#### Automated Conversion Strategy
A practical automated conversion pipeline can follow these steps:

1. Parse Oracle source for `@dblink` references.
2. Classify each reference:
   - Read-only scalar function → map to `oracle_scalar`.
   - Function with DML → map to `oracle_call`.
   - Procedure with OUT parameters → map to `oracle_exec`.
   - Multi-row query → map to `oracle_query`.
3. Validate identifiers:
   - For `oracle_call`, enforce one to three unquoted identifier segments.
   - For quoted or overloaded names, force `oracle_exec`.
4. Generate parameter arrays:
   - Preserve positional order.
   - Convert date/timestamp literals to strings compatible with the target session or wrap them in `TO_DATE`/`TO_TIMESTAMP` on the Oracle side.
5. Add wrapper functions:
   - Keep migrated SQL readable by wrapping repeated calls in strongly typed PostgreSQL functions.
6. Add tests:
   - Cover zero rows, nulls, errors, DML, OUT parameters, and transaction rollback.

**Section sources**
- [README.oracle_fdw:25-60](file://README.oracle_fdw#L25-L60)
- [README.oracle_fdw:120-200](file://README.oracle_fdw#L120-L200)
- [README.oracle_fdw:201-360](file://README.oracle_fdw#L201-L360)

### Stored Procedure Invocation Examples
Because this document avoids embedding specific code snippets, refer to the following paths for concrete examples:

- Calling a remote function with `oracle_call`: see the usage section describing the function-call syntax and result binding.
- Calling a procedure with an OUT parameter using `oracle_exec`: see the usage section describing the required `:p0` assignment and argument binding.
- Regression tests for package functions, bind parameters, nulls, and OUT parameters: see the test installation script.

**Section sources**
- [README.oracle_fdw:201-360](file://README.oracle_fdw#L201-L360)
- [sql/oracle_fdw.sql:672-861](file://sql/oracle_fdw.sql#L672-L861)

### Transaction Management Across Function Calls
Transaction behavior is shared between `oracle_call` and `oracle_exec`:

- Remote DML participates in the local PostgreSQL transaction.
- Savepoints and subtransactions are intended to track nested work.
- Remote DDL issues an implicit COMMIT on Oracle and destroys remote savepoints.
- Autonomous transactions do not participate in the local transaction.
- While a remote transaction has modified data, connections cannot be closed through `oracle_close_connections`.
- Known implementation concerns include missing write-tracking flags and read-only session handling.

```mermaid
flowchart TD
    Start["Start PostgreSQL transaction"] --> Call["Call oracle_call or oracle_exec"]
    Call --> RemoteWork["Execute remote PL/SQL"]
    RemoteWork --> HasDML{"Remote DML?"}
    HasDML -->|Yes| Track["Track potential remote writes"]
    HasDML -->|No| CommitCheck["Check commit/rollback"]
    Track --> CommitCheck
    CommitCheck --> LocalCommit{"Local COMMIT?"}
    LocalCommit -->|Yes| RemoteCommit["Commit remote transaction"]
    LocalCommit -->|No| LocalRollback{"Local ROLLBACK?"}
    LocalRollback -->|Yes| RemoteRollback["Roll back remote transaction"]
    LocalRollback -->|No| Continue["Continue working"]
    RemoteCommit --> End["End"]
    RemoteRollback --> End
    Continue --> End
```

**Diagram sources**
- [README.oracle_fdw:360-480](file://README.oracle_fdw#L360-L480)
- [REVIEW_feature-oracle-query_f6bac80.md:150-200](file://REVIEW_feature-oracle-query_f6bac80.md#L150-L200)

**Section sources**
- [README.oracle_fdw:360-480](file://README.oracle_fdw#L360-L480)
- [REVIEW_feature-oracle-query.md:200-320](file://REVIEW_feature-oracle-query.md#L200-L320)
- [REVIEW_feature-oracle-query_f6bac80.md:150-200](file://REVIEW_feature-oracle-query_f6bac80.md#L150-L200)

### Error Recovery Patterns
Recommended patterns:

| Scenario | Pattern |
|---|---|
| Remote function raises application error | Catch the error in PL/pgSQL and inspect the message; details often contain the underlying Oracle error code and text |
| Remote DML fails inside `oracle_call` | Treat the call like any other failing operation; the local transaction controls final commit or rollback |
| Anonymous block needs partial recovery | Use PL/SQL exception handlers inside the block passed to `oracle_exec` |
| Unassigned or unexpected OUT result | Validate the result in PostgreSQL and raise a meaningful error if `:p0` is NULL or malformed |
| Timeout or cancellation | Long-running calls may not interrupt immediately; keep timeouts short for interactive queries and add retry/backoff logic carefully |

Known error-related behaviors:

- `ORA-14551` indicates DML inside a query context; use `oracle_call` or `oracle_exec` instead.
- Invalid function names or unsupported identifier forms trigger validation errors for `oracle_call`.
- Missing `:p0` in `oracle_exec` produces a hint to use `oracle_execute` when no result is needed.
- Bind-placeholder mismatches produce Oracle-specific errors; validate placeholder counts where possible.

**Section sources**
- [README.oracle_fdw:201-360](file://README.oracle_fdw#L201-L360)
- [REVIEW_feature-oracle-query.md:200-320](file://REVIEW_feature-oracle-query.md#L200-L320)
- [REVIEW_feature-oracle-query_f6bac80.md:150-200](file://REVIEW_feature-oracle-query_f6bac80.md#L150-L200)

### Best Practices for PL/SQL Code Organization
Guidelines derived from the repository’s design and constraints:

1. **Keep function signatures stable.** Since arguments are passed as strings, avoid fragile positional parsing on the PostgreSQL side.
2. **Prefer small, focused remote functions.** Let Oracle handle formatting, validation, and business logic; expose clean scalar or OUT interfaces.
3. **Avoid returning very large values from `oracle_call` or `oracle_exec`.** Use 32 KB safely; for larger data, write to tables or fetch through `oracle_query`.
4. **Centralize error handling on the Oracle side.** Raise application errors with clear messages and codes so PostgreSQL can surface actionable details.
5. **Avoid relying on remote DDL inside transactions.** Implicit commits break savepoint semantics.
6. **Wrap repeated calls in PostgreSQL functions.** This improves readability and lets you add type safety, logging, and retries locally.
7. **Do not assume read-only isolation automatically protects remote sessions.** Known implementation gaps mean remote writes may occur even under certain read-only conditions.

**Section sources**
- [README.oracle_fdw:360-480](file://README.oracle_fdw#L360-L480)
- [REVIEW_feature-oracle-query.md:463-649](file://REVIEW_feature-oracle-query.md#L463-L649)
- [REVIEW_feature-oracle-query_f6bac80.md:150-200](file://REVIEW_feature-oracle-query_f6bac80.md#L150-L200)

### Performance Optimization
Recommendations:

- Use `oracle_query` for bulk computation instead of calling a function once per row from PostgreSQL.
- Put filtering and pagination on the Oracle side using `ROWNUM`, `FETCH FIRST`, or `WHERE` clauses.
- Avoid `oracle_scalar` in hot loops over large datasets unless you understand that the full statement is executed.
- Minimize network round trips by batching work on the Oracle side.
- Be aware that `LIMIT` does not reduce remote work for `oracle_query` because PostgreSQL materializes the full result.
- Keep result columns narrow; wide results increase memory pressure and conversion cost.

**Section sources**
- [README.oracle_fdw:360-480](file://README.oracle_fdw#L360-L480)
- [REVIEW_feature-oracle-query.md:320-463](file://REVIEW_feature-oracle-query.md#L320-L463)
- [REVIEW_feature-oracle-query_f6bac80.md:330-388](file://REVIEW_feature-oracle-query_f6bac80.md#L330-L388)

### Debugging Techniques
Practical debugging approaches:

- Use `oracle_diag()` to inspect versions and environment variables when running as a superuser.
- Inspect `DETAIL` information from Oracle errors surfaced through PostgreSQL.
- Test small anonymous blocks through `oracle_exec` before embedding them in higher-level wrappers.
- Reproduce issues with the regression test patterns found in the test installation script.
- Check whether a failure is caused by DML in a query context (`ORA-14551`), bind mismatch, invalid identifier, or privilege denial.

**Section sources**
- [README.oracle_fdw:60-120](file://README.oracle_fdw#L60-L120)
- [REVIEW_feature-oracle-query.md:200-320](file://REVIEW_feature-oracle-query.md#L200-L320)
- [sql/oracle_fdw.sql:672-861](file://sql/oracle_fdw.sql#L672-L861)

### Security Considerations
Security is critical because these functions can execute arbitrary SQL or PL/SQL on the remote Oracle server with the credentials of the calling PostgreSQL role’s mapping.

Key security points:

- `oracle_query`, `oracle_scalar`, `oracle_call`, and `oracle_exec` revoke `EXECUTE` from `PUBLIC` when the extension is created or upgraded to version 1.3.
- Only grant `EXECUTE` to trusted roles that require access.
- `oracle_execute` remains granted to `PUBLIC` in the reviewed scripts; this is a high-risk surface because it accepts arbitrary statements.
- Input validation is limited: statement and block text are trusted, and parameter values are passed as strings.
- Privilege delegation follows the mapped Oracle user; never expose these functions to untrusted tenants without careful auditing and access control.
- Audit logging should be implemented at both PostgreSQL and Oracle layers for sensitive operations.
- Input validation should reject unexpected placeholders, excessive lengths, and dangerous constructs before sending them to Oracle.

**Section sources**
- [README.oracle_fdw:201-240](file://README.oracle_fdw#L201-L240)
- [REVIEW_feature-oracle-query.md:200-320](file://REVIEW_feature-oracle-query.md#L200-L320)
- [REVIEW_feature-oracle-query_f6bac80.md:40-120](file://REVIEW_feature-oracle-query_f6bac80.md#L40-L120)

## Dependency Analysis

```mermaid
graph TB
    Subgraph_PG["PostgreSQL extension"]
    Subgraph_Oracle["Remote Oracle server"]

    Call["oracle_call"] --> Session["Shared Oracle session"]
    Exec["oracle_exec"] --> Session
    Query["oracle_query"] --> Session
    Scalar["oracle_scalar"] --> Session
    Execute["oracle_execute"] --> Session

    Session --> OracleClient["OCI connection pool"]
    OracleClient --> Subgraph_Oracle
```

**Diagram sources**
- [REVIEW_feature-oracle-query_f6bac80.md:20-40](file://REVIEW_feature-oracle-query_f6bac80.md#L20-L40)

### Coupling and Cohesion
- All four new dynamic functions share connection management with the rest of oracle_fdw.
- `oracle_query` and `oracle_scalar` share dynamic query code.
- `oracle_call` and `oracle_exec` share anonymous-block execution logic.
- Existing foreign-table scan paths are intentionally left unchanged, reducing regression risk for normal table access.

### External Dependencies
- Oracle client library through OCI.
- Oracle server session state, including transaction and savepoint semantics.
- PostgreSQL SRF executor for `oracle_query`.
- PostgreSQL privilege system and user mappings.

**Section sources**
- [REVIEW_feature-oracle-query.md:15-40](file://REVIEW_feature-oracle-query.md#L15-L40)
- [REVIEW_feature-oracle-query_f6bac80.md:20-40](file://REVIEW_feature-oracle-query_f6bac80.md#L20-L40)

## Performance Considerations
This section summarizes performance guidance without analyzing specific source lines:

- Prefer `oracle_query` for bulk operations.
- Avoid unnecessary rows and columns; cast or filter on the Oracle side.
- Do not rely on `LIMIT` to protect remote workloads for `oracle_query`.
- Keep PL/SQL results under 32 KB for `oracle_call` and `oracle_exec`.
- Minimize string conversions by matching Oracle NLS settings or converting explicitly.
- Cache reusable wrapper functions in PostgreSQL to reduce repeated setup overhead.
- Monitor open cursors and OCI handles when catching errors repeatedly in loops.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide

| Symptom | Likely cause | Recommended action |
|---|---|---|
| `ORA-14551` | DML attempted inside a query context | Switch to `oracle_call` or `oracle_exec` |
| `ORA-00904` | Attempting to call a procedure through `SELECT` | Use `oracle_exec` with an OUT bind |
| Invalid function name in `oracle_call` | Quoted name, too many segments, or invalid identifier | Use `oracle_exec` or fix the identifier form |
| Missing `:p0` error | Anonymous block does not assign the result bind | Assign result to `:p0` or use `oracle_execute` if no result is needed |
| Bind mismatch error | Wrong number or naming of placeholders | Ensure consecutive positional placeholders and correct array length |
| Large result rejected | Exceeds text buffer or 32 KB PL/SQL limit | Reduce result size or use table storage and `oracle_query` |
| Unexpected truncation or encoding issue | Embedded NUL or invalid multibyte sequence | Clean data on the Oracle side or validate before binding |
| Read-only transaction still writes remotely | Known gap in read-only session handling | Treat remote sessions as potentially writable; audit and restrict access |
| `oracle_close_connections` fails | Remote transaction still active | Finish or roll back the remote transaction before closing connections |

**Section sources**
- [README.oracle_fdw:201-480](file://README.oracle_fdw#L201-L480)
- [REVIEW_feature-oracle-query.md:200-463](file://REVIEW_feature-oracle-query.md#L200-L463)
- [REVIEW_feature-oracle-query_f6bac80.md:150-200](file://REVIEW_feature-oracle-query_f6bac80.md#L150-L200)

## Conclusion
`oracle_call` and `oracle_exec` complete the fork’s migration strategy by adding the PL/SQL execution path that pure SQL cannot provide:

- `oracle_call` is the safe, checked entry point for simple remote functions that may modify data.
- `oracle_exec` is the general-purpose entry point for procedures with OUT parameters and arbitrary anonymous PL/SQL blocks.
- Together with `oracle_query` and `oracle_scalar`, they cover read-only queries, scalar reads, mutating functions, and procedural calls.

Migration from Oracle database links should classify each remote call, choose the appropriate function, validate identifiers and parameters, and wrap repeated patterns in strongly typed PostgreSQL functions. Security, transaction semantics, result limits, and error handling deserve particular attention because these functions expose powerful remote execution capabilities.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Appendix A: Decision Matrix
| Requirement | Recommended function |
|---|---|
| Many rows or columns | `oracle_query` |
| Single read-only value | `oracle_scalar` |
| Remote function that may modify data | `oracle_call` |
| Procedure with OUT parameters | `oracle_exec` |
| Quoted or overloaded name | `oracle_exec` |
| Arbitrary PL/SQL block | `oracle_exec` |
| No result needed | `oracle_execute` |

**Section sources**
- [README.oracle_fdw:140-200](file://README.oracle_fdw#L140-L200)
- [README.oracle_fdw:201-360](file://README.oracle_fdw#L201-L360)