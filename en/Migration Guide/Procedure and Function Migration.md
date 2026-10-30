# Procedure and Function Migration

<cite>
**Referenced Files in This Document**
- [README.oracle_fdw](file://README.oracle_fdw)
- [REVIEW_feature-oracle-query.md](file://REVIEW_feature-oracle-query.md)
- [doc/usage-examples.md](file://doc/usage-examples.md)
- [sql/oracle_fdw.sql](file://sql/oracle_fdw.sql)
- [oracle_fdw.c](file://oracle_fdw.c)
- [oracle_utils.c](file://oracle_utils.c)
- [oracle_fdw.h](file://oracle_fdw.h)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Migration Scope and Strategy](#migration-scope-and-strategy)
3. [Core Functions for Migration](#core-functions-for-migration)
4. [Transformation Patterns](#transformation-patterns)
5. [Step-by-Step Migration Procedures](#step-by-step-migration-procedures)
6. [Parameter Mapping and Binding Rules](#parameter-mapping-and-binding-rules)
7. [Transaction, Savepoint, and Rollback Behavior](#transaction-savepoint-and-rollback-behavior)
8. [Performance and Batch Processing](#performance-and-batch-processing)
9. [Special Cases: Triggers, Packages, REF CURSOR, and Conditional Logic](#special-cases-triggers-packages-ref-cursor-and-conditional-logic)
10. [Validation and Testing Checklist](#validation-and-testing-checklist)
11. [Troubleshooting Guide](#troubleshooting-guide)
12. [Conclusion](#conclusion)

## Introduction

This document explains how to migrate stored procedure invocations from Oracle database links to the oracle_fdw functions `oracle_call()` and `oracle_exec()`. It focuses on replacing remote PL/SQL calls with native function-style invocations while preserving input/output behavior, transaction semantics, error handling, and performance characteristics.

The fork adds four execution entry points:

| Function | Result shape | Execution context | Best use |
|---|---|---|---|
| `oracle_query` | Set of rows | SQL query context | Remote SELECT-like results |
| `oracle_scalar` | Single text value | SQL query context | Scalar replacement for read-only remote functions |
| `oracle_call` | Single text value | Anonymous PL/SQL block | Remote function that may modify data |
| `oracle_exec` | Single text value | Anonymous PL/SQL block | Procedures with OUT parameters or arbitrary blocks |

For migration purposes, `oracle_call()` and `oracle_exec()` are the primary targets because they execute through an anonymous PL/SQL block rather than a pure SQL statement. That is what allows them to call procedures with OUT parameters and to invoke functions that perform DML without receiving `ORA-14551`.

**Section sources**
- [README.oracle_fdw:201-270](file://README.oracle_fdw#L201-L270)
- [doc/usage-examples.md:200-280](file://doc/usage-examples.md#L200-L280)

## Migration Scope and Strategy

### What to Migrate

Migrate Oracle code that currently uses one of these patterns:

- Database link function calls returning a single value.
- Database link procedure calls with IN and OUT parameters.
- Package-level functions invoked from triggers or procedural code.
- Remote procedures used inside multi-statement PL/SQL operations.
- Conditional logic where the outcome depends on remote function return values.

### What Not to Replace Automatically

Do not blindly replace every remote access with `oracle_call()` or `oracle_exec()`:

- Pure remote reads that return many rows should generally become `oracle_query()` if they need a result set.
- Pure scalar reads can become `oracle_scalar()` when you want a simple text return value.
- Statements that do not return a result should remain `oracle_execute()` unless they also need OUT parameters.

### Recommended Migration Order

1. Identify all remote procedure and function calls.
2. Classify each call by its parameter direction and return shape.
3. Replace read-only scalar calls with `oracle_scalar()` first, because this path is simplest.
4. Replace remote function calls that may write data with `oracle_call()`.
5. Replace procedures with OUT parameters with `oracle_exec()`.
6. Replace bulk remote computations with `oracle_query()` where possible.
7. Validate transactions, errors, types, and performance.

**Section sources**
- [README.oracle_fdw:201-270](file://README.oracle_fdw#L201-L270)
- [REVIEW_feature-oracle-query.md:200-330](file://REVIEW_feature-oracle-query.md#L200-L330)

## Core Functions for Migration

### `oracle_call(server, func, VARIADIC args)`

`oracle_call()` builds an anonymous PL/SQL block that assigns the function result to bind parameter `:p0`. Its implementation validates the function name and constructs the block internally.

Key behaviors:

- The function name must be one to three unquoted identifier segments.
- Examples include `function`, `package.function`, and `schema.package.function`.
- Quoted identifiers, overloaded names, and complex naming require `oracle_exec()`.
- Arguments are bound as strings to `:p1`, `:p2`, and so on.
- NULL arguments bind SQL NULL.
- The return value is returned as `text`, up to 32767 bytes.
- DML performed by the function participates in the local PostgreSQL transaction.
- Autonomous transactions and DDL follow their own commit rules.

```mermaid
flowchart TD
    Start["Call oracle_call(server, func, args)"] --> Validate["Validate server, function name, and argument count"]
    Validate --> Connect["Connect to Oracle session"]
    Connect --> BuildBlock["Build anonymous PL/SQL block<br/>BEGIN :p0 := func(:p1, ...); END;"]
    BuildBlock --> Prepare["Prepare block with bind parameters"]
    Prepare --> Execute["Execute block and retrieve :p0"]
    Execute --> Free["Free OCI block and session resources"]
    Free --> Return["Return text result or NULL"]
```

**Diagram sources**
- [oracle_fdw.c:1156-1288](file://oracle_fdw.c#L1156-L1288)

**Section sources**
- [oracle_fdw.c:1150-1288](file://oracle_fdw.c#L1150-L1288)
- [doc/usage-examples.md:200-280](file://doc/usage-examples.md#L200-L280)

### `oracle_exec(server, block, VARIADIC args)`

`oracle_exec()` executes a user-supplied anonymous PL/SQL block. It does not build the block automatically, so it is appropriate for:

- Procedures with OUT parameters.
- Quoted or overloaded identifiers.
- Complex PL/SQL blocks.
- Operations that need explicit control over the generated statement.

Constraints:

- The block must assign its result to `:p0`.
- Input parameters are bound to `:p1`, `:p2`, and so on.
- A block that does not assign `:p0` is rejected.
- The number of bind variables declared in the block must match the number of arguments passed.
- The result is limited to 32767 bytes.

```mermaid
sequenceDiagram
    participant PG as "PostgreSQL"
    participant API as "oracle_exec()"
    participant OCI as "Oracle Session"
    participant DB as "Remote PL/SQL Block"

    PG->>API: "server, block, args"
    API->>API: "validate placeholders and arg count"
    API->>OCI: "connect"
    API->>OCI: "prepare block with :p0..:pN"
    API->>DB: "execute anonymous block"
    DB-->>OCI: "assign :p0"
    OCI-->>API: "return :p0 as text"
    API-->>PG: "result or NULL"
```

**Diagram sources**
- [oracle_fdw.c:1288-1360](file://oracle_fdw.c#L1288-L1360)

**Section sources**
- [oracle_fdw.c:1288-1360](file://oracle_fdw.c#L1288-L1360)
- [doc/usage-examples.md:200-280](file://doc/usage-examples.md#L200-L280)

### Relationship Between `oracle_call()` and `oracle_exec()`

`oracle_call()` is a convenience wrapper around the same anonymous-block mechanism used by `oracle_exec()`. Both mark the session as having DML activity when the transaction is not read-only, then prepare and execute a PL/SQL block.

```mermaid
graph TB
    Call["oracle_call()"] --> Wrapper["Build anonymous block<br/>BEGIN :p0 := func(:p1...); END;"]
    Exec["oracle_exec()"] --> UserBlock["User-supplied anonymous block"]
    Wrapper --> Prepare["oraclePrepareBlock()"]
    UserBlock --> Prepare
    Prepare --> Execute["oracleExecuteBlock()"]
    Execute --> Return["text result"]
```

**Diagram sources**
- [oracle_fdw.c:1156-1288](file://oracle_fdw.c#L1156-L1288)
- [oracle_fdw.c:1288-1360](file://oracle_fdw.c#L1288-L1360)

**Section sources**
- [README.oracle_fdw:201-270](file://README.oracle_fdw#L201-L270)
- [oracle_fdw.c:1150-1360](file://oracle_fdw.c#L1150-L1360)

## Transformation Patterns

### Pattern 1: Remote Function with IN Parameters Only

If the original Oracle code calls a remote function and only needs the return value, migrate to `oracle_scalar()` for read-only cases or `oracle_call()` when the function may modify data.

| Original idea | Migration target | Notes |
|---|---|---|
| Read-only remote function returning a scalar | `oracle_scalar()` | Returns text; cast as needed |
| Remote function that modifies data | `oracle_call()` | Uses anonymous PL/SQL block |
| Remote function with quoted or overloaded name | `oracle_exec()` | Manual block required |

Example migration strategy:

1. Wrap the remote call in a small PostgreSQL function.
2. Pass Oracle-compatible string values.
3. Cast the text result to the desired PostgreSQL type.
4. Keep the call site readable by hiding bind arrays and casts.

**Section sources**
- [README.oracle_fdw:201-270](file://README.oracle_fdw#L201-L270)
- [doc/usage-examples.md:200-360](file://doc/usage-examples.md#L200-L360)

### Pattern 2: Remote Procedure with OUT Parameters

Replace the database link procedure call with `oracle_exec()`. The OUT parameter becomes the `:p0` bind variable.

General mapping:

| Oracle concept | oracle_fdw representation |
|---|---|
| IN parameter | `:p1`, `:p2`, ... |
| OUT parameter | `:p0` |
| IN OUT parameter | Bind both positions carefully; treat output as `:p0` and pass input as another positional parameter |
| Multiple OUT parameters | Use multiple statements or pack values into a single result column |

Important constraint: `oracle_exec()` returns a single text value from `:p0`. If a procedure has several OUT parameters, serialize them into one string or split the operation across multiple calls.

```mermaid
flowchart TD
    Start["Procedure with IN and OUT parameters"] --> Choose["Choose oracle_exec()"]
    Choose --> MapIN["Map IN parameters to :p1, :p2, ..."]
    MapIN --> MapOUT["Map OUT parameter to :p0"]
    MapOUT --> BuildBlock["Write anonymous block assigning :p0"]
    BuildBlock --> Execute["Execute and cast text result"]
```

**Diagram sources**
- [oracle_fdw.c:1288-1360](file://oracle_fdw.c#L1288-L1360)
- [doc/usage-examples.md:200-280](file://doc/usage-examples.md#L200-L280)

**Section sources**
- [doc/usage-examples.md:200-280](file://doc/usage-examples.md#L200-L280)
- [REVIEW_feature-oracle-query.md:200-330](file://REVIEW_feature-oracle-query.md#L200-L330)

### Pattern 3: REF CURSOR Returns

REF CURSOR values are not returned directly by `oracle_call()` or `oracle_exec()`. These functions return at most 32767 bytes from `:p0`. For cursor-like data:

- Fetch the rows into a temporary table using `oracle_exec()` or `oracle_execute()`.
- Read the result with `oracle_query()` or a foreign table.
- Alternatively, convert the cursor contents to a serialized text value, such as delimited rows, when the result fits within the 32767-byte limit.

The documentation states that CLOB results are not supported for `oracle_call()` and `oracle_exec()`; instead, write large results to a table and read them with `oracle_query()`.

**Section sources**
- [README.oracle_fdw:201-270](file://README.oracle_fdw#L201-L270)
- [doc/usage-examples.md:200-280](file://doc/usage-examples.md#L200-L280)

### Pattern 4: Package-Level Functions

Package functions work through `oracle_call()` if the qualified name follows the allowed pattern:

- `function`
- `package.function`
- `schema.package.function`

Restrictions:

- Name segments must be unquoted identifiers.
- Each segment must fit within the Oracle version’s identifier length limit.
- Overloaded functions cannot be disambiguated by `oracle_call()`; use `oracle_exec()` with an explicit block.

**Section sources**
- [oracle_fdw.c:1156-1288](file://oracle_fdw.c#L1156-L1288)
- [doc/usage-examples.md:200-280](file://doc/usage-examples.md#L200-L280)

## Step-by-Step Migration Procedures

### Migrating a Simple Remote Function Call

1. Confirm whether the remote function performs DML.
2. If it is read-only, prefer `oracle_scalar()`.
3. If it may modify data, use `oracle_call()`.
4. Replace the database link syntax with the chosen function.
5. Convert the text result to the expected PostgreSQL type.
6. Add a small wrapper function if the call appears frequently.

Validation checklist:

- Verify the function name matches the allowed identifier pattern.
- Check that argument order matches `:p1`, `:p2`, and so on.
- Ensure DATE and TIMESTAMP parameters are formatted according to NLS settings or converted explicitly.
- Confirm the return value fits in text or cast appropriately.

**Section sources**
- [README.oracle_fdw:201-270](file://README.oracle_fdw#L201-L270)
- [doc/usage-examples.md:200-360](file://doc/usage-examples.md#L200-L360)

### Migrating a Remote Procedure with OUT Parameters

1. Identify the IN and OUT parameters.
2. Decide whether one OUT parameter can represent the result as text.
3. Write an anonymous PL/SQL block that assigns the selected OUT value to `:p0`.
4. Bind remaining inputs to `:p1`, `:p2`, and so on.
5. Call `oracle_exec()`.
6. Cast the returned text to the target PostgreSQL type.

If there are multiple OUT parameters:

- Serialize them into one string.
- Split the procedure into smaller steps.
- Store intermediate values in a temporary table.

**Section sources**
- [doc/usage-examples.md:200-280](file://doc/usage-examples.md#L200-L280)
- [REVIEW_feature-oracle-query.md:200-330](file://REVIEW_feature-oracle-query.md#L200-L330)

### Migrating PL/SQL Blocks and Anonymous Procedures

Use `oracle_exec()` for blocks that need a return value and `oracle_execute()` for blocks that do not.

Guidelines:

- Put the complete PL/SQL block in the second argument.
- Replace bind variables with `:p0` for the result and `:p1..:pN` for inputs.
- Keep the block readable by avoiding excessive dynamic SQL construction.
- Test error propagation carefully, because Oracle errors surface with details.

**Section sources**
- [doc/usage-examples.md:200-280](file://doc/usage-examples.md#L200-L280)
- [oracle_fdw.c:1288-1360](file://oracle_fdw.c#L1288-L1360)

### Migrating Multi-Statement Operations

For multi-statement operations:

1. Prefer a single remote statement when possible.
2. Use `oracle_query()` for remote result sets.
3. Use `oracle_call()` or `oracle_exec()` for side-effecting operations that return a scalar.
4. Avoid building large dynamic SQL strings when a simpler binding model works.
5. Reduce network round trips by batching logic on the Oracle side.

**Section sources**
- [README.oracle_fdw:201-270](file://README.oracle_fdw#L201-L270)
- [doc/usage-examples.md:200-360](file://doc/usage-examples.md#L200-L360)

## Parameter Mapping and Binding Rules

### Positional Bind Parameters

Both `oracle_call()` and `oracle_exec()` use positional bind parameters:

| Position | Meaning |
|---|---|
| `:p0` | Output result for `oracle_exec()`; function result for `oracle_call()` |
| `:p1` | First input argument |
| `:p2` | Second input argument |
| `:pN` | Nth input argument |

Arguments are passed as strings and interpreted by Oracle. A NULL array element binds SQL NULL.

### String Conversion Behavior

- Values are transferred as text.
- Oracle converts result columns to strings according to session NLS settings.
- PostgreSQL converts those strings to the declared types.
- Large or unsupported Oracle types must be explicitly converted on the Oracle side.

### Date and Time Handling

DATE bind parameters depend on the NLS date format. The repository documentation warns about date formats and recommends converting values explicitly when necessary.

### RAW and Binary Data

RAW data is transferred as a hex string. The documentation and review note important differences between treating RAW as text versus `bytea`. When migrating binary data:

- Use `text` when you want the hex representation.
- Use `bytea` cautiously, because current behavior may differ from expectations.
- Consider converting RAW to `HEXTORAW` or similar Oracle functions where appropriate.

**Section sources**
- [README.oracle_fdw:201-270](file://README.oracle_fdw#L201-L270)
- [REVIEW_feature-oracle-query.md:200-330](file://REVIEW_feature-oracle-query.md#L200-L330)
- [doc/usage-examples.md:200-360](file://doc/usage-examples.md#L200-L360)

## Transaction, Savepoint, and Rollback Behavior

### Local Transaction Participation

DML performed through `oracle_call()` participates in the local PostgreSQL transaction. This includes savepoints and subtransactions, except for operations with their own commit rules.

Examples of exceptions:

- Autonomous transactions.
- DDL statements.
- Operations that issue an implicit COMMIT on the Oracle side.

### Read-Only Transactions

A local read-only transaction causes Oracle to reject DML. The documentation demonstrates that calling a remote function performing insert/update/delete fails under `READ ONLY`.

### Savepoints and Subtransactions

Existing foreign table scan paths pass the current PostgreSQL transaction nest level to the Oracle session layer. However, the review identifies a subtransaction-related defect: dynamic query execution paths may connect with a fixed nest level, causing savepoint tracking to miss nested levels.

Practical guidance:

- Treat any remote DML as potentially committing implicitly if it invokes DDL or autonomous transactions.
- Do not assume rollback will undo every remote change made during the transaction.
- Isolate risky remote calls in their own subtransactions when partial rollback is required.
- Verify rollback behavior after migration, especially in error-handling paths.

```mermaid
stateDiagram-v2
    [*] --> Active
    Active --> DMLMarked : "oracle_call() or oracle_exec() marks DML"
    DMLMarked --> Committed : "local COMMIT"
    DMLMarked --> RolledBack : "local ROLLBACK"
    DMLMarked --> AutonomouslyCommitted : "autonomous transaction or DDL"
    Committed --> [*]
    RolledBack --> [*]
    AutonomouslyCommitted --> [*]
```

**Diagram sources**
- [README.oracle_fdw:201-270](file://README.oracle_fdw#L201-L270)
- [doc/usage-examples.md:360-420](file://doc/usage-examples.md#L360-L420)
- [REVIEW_feature-oracle-query.md:200-330](file://REVIEW_feature-oracle-query.md#L200-L330)

**Section sources**
- [README.oracle_fdw:201-270](file://README.oracle_fdw#L201-L270)
- [doc/usage-examples.md:360-420](file://doc/usage-examples.md#L360-L420)
- [REVIEW_feature-oracle-query.md:200-330](file://REVIEW_feature-oracle-query.md#L200-L330)

## Performance and Batch Processing

### Network Round Trips

Calling `oracle_scalar()` once per row causes one network round trip per call. For bulk processing, prefer a single remote statement that computes all results at once.

### Materialization and LIMIT

`oracle_query()` materializes the complete result before PostgreSQL applies `LIMIT` or `OFFSET`. Therefore:

- `LIMIT` does not reduce remote work.
- Errors in rows beyond the limit still occur.
- To reduce remote work, restrict rows on the Oracle side with `ROWNUM`, `FETCH FIRST`, or a `WHERE` condition.

### Bulk Calls of Remote Functions

Instead of calling a remote function once per row in PostgreSQL, compute results remotely:

- Pass arrays or join the input set in Oracle.
- Use `oracle_query()` to fetch the full result set.
- Declare the correct column definition list.
- Convert LOBs, LONG, and user-defined types explicitly.

### Memory and Value Limits

- Result columns larger than 16383 characters are rejected.
- Dynamic query buffers are bounded per query.
- `oracle_call()` and `oracle_exec()` return at most 32767 bytes.
- Embedded NUL bytes in returned values are rejected.

**Section sources**
- [README.oracle_fdw:201-270](file://README.oracle_fdw#L201-L270)
- [REVIEW_feature-oracle-query.md:330-450](file://REVIEW_feature-oracle-query.md#L330-L450)

## Special Cases: Triggers, Packages, REF CURSOR, and Conditional Logic

### Trigger-Based Procedures

Triggers often call procedures or functions based on row state. When migrating:

- Replace database link calls with `oracle_call()` or `oracle_exec()`.
- Keep trigger-side conditional logic in PostgreSQL if it is safer or more maintainable.
- Move heavy computation to Oracle when it reduces round trips.
- Be careful with transaction boundaries: triggers may execute in contexts where DML is restricted or rolled back differently.

### Package-Level Functions

Use `oracle_call()` for simple package function names. Use `oracle_exec()` for:

- Overloaded functions requiring explicit argument matching.
- Quoted identifiers.
- Long or version-dependent identifier names.

### REF CURSOR Returns

Because `oracle_call()` and `oracle_exec()` return a single text value, REF CURSOR data must be materialized:

- Fetch into a temporary table.
- Read via `oracle_query()`.
- Or serialize rows into a delimited string when the size is acceptable.

### Conditional Logic Embedded in Procedural Code

When procedural code contains branches based on remote results:

1. Preserve the decision tree in PostgreSQL if branching is complex.
2. Minimize remote calls inside loops.
3. Batch conditions where possible.
4. Cache repeated remote values locally when safe.
5. Keep error handling consistent with the original behavior.

**Section sources**
- [README.oracle_fdw:201-270](file://README.oracle_fdw#L201-L270)
- [doc/usage-examples.md:200-360](file://doc/usage-examples.md#L200-L360)

## Validation and Testing Checklist

### Functional Checks

- Verify IN-only functions return the expected scalar.
- Verify procedures with OUT parameters populate `:p0`.
- Verify package-qualified names resolve correctly.
- Verify overloaded or quoted names use `oracle_exec()`.
- Verify NULL arguments bind SQL NULL.
- Verify empty results produce NULL where documented.

### Type Checks

- Check numeric conversions.
- Check text encoding and Unicode handling.
- Check DATE and TIMESTAMP conversion.
- Check RAW and binary data handling.
- Check unsupported types are explicitly converted.

### Transaction Checks

- Verify DML rolls back under local ROLLBACK.
- Verify DML fails under local READ ONLY.
- Verify DDL or autonomous transactions behave independently.
- Verify savepoint rollback behavior in nested transactions.

### Performance Checks

- Measure network round trips.
- Compare per-row scalar calls with batch queries.
- Check memory usage for large result sets.
- Verify remote row restrictions reduce work.

**Section sources**
- [README.oracle_fdw:201-270](file://README.oracle_fdw#L201-L270)
- [doc/usage-examples.md:200-420](file://doc/usage-examples.md#L200-L420)
- [REVIEW_feature-oracle-query.md:330-450](file://REVIEW_feature-oracle-query.md#L330-L450)

## Troubleshooting Guide

### ORA-14551: Cannot Perform DML Inside a Query

This occurs when trying to call a function that modifies data through a SQL query context.

Remediation:

- Use `oracle_call()` for functions that may modify data.
- Use `oracle_exec()` for procedures or blocks with DML.
- Avoid putting DML-returning functions inside `SELECT`-style execution paths.

**Section sources**
- [README.oracle_fdw:201-270](file://README.oracle_fdw#L201-L270)
- [REVIEW_feature-oracle-query.md:200-330](file://REVIEW_feature-oracle-query.md#L200-L330)

### ORA-00904: Invalid Identifier for Procedure Calls

Procedures cannot be called through a plain SQL query.

Remediation:

- Use `oracle_exec()` with an anonymous PL/SQL block.
- Assign the desired result to `:p0`.
- Bind inputs to `:p1`, `:p2`, and so on.

**Section sources**
- [REVIEW_feature-oracle-query.md:200-330](file://REVIEW_feature-oracle-query.md#L200-L330)

### Invalid Function Name or Overloaded Function

`oracle_call()` rejects quoted identifiers, too many segments, overly long segments, and overloaded names.

Remediation:

- Use `oracle_exec()` for quoted or overloaded names.
- Ensure function name segments are valid unquoted identifiers.
- Respect Oracle identifier length limits.

**Section sources**
- [oracle_fdw.c:1156-1288](file://oracle_fdw.c#L1156-L1288)

### Placeholder Count Mismatch

`oracle_exec()` validates that the number of bind variables in the block matches the number of arguments.

Remediation:

- Ensure `:p0` is present when a result is expected.
- Ensure inputs use `:p1`, `:p2`, and so on.
- Remove unused placeholders.
- Repeat placeholders intentionally if needed.

**Section sources**
- [oracle_fdw.c:1288-1360](file://oracle_fdw.c#L1288-L1360)

### Unexpected Behavior Under Subtransactions

The review notes that some dynamic execution paths connect with a fixed transaction nest level, which can cause savepoint tracking issues.

Mitigation:

- Avoid assuming every remote change is rolled back in nested transactions.
- Test rollback paths thoroughly.
- Isolate risky remote operations in separate transactions when possible.
- Monitor connection state and DML tracking.

**Section sources**
- [REVIEW_feature-oracle-query.md:200-330](file://REVIEW_feature-oracle-query.md#L200-L330)

### RAW Data Misinterpretation

RAW may appear as a hex string rather than raw bytes depending on the declared PostgreSQL type.

Mitigation:

- Use `text` for hex representation.
- Handle `bytea` conversion carefully.
- Convert on the Oracle side when necessary.

**Section sources**
- [REVIEW_feature-oracle-query.md:200-330](file://REVIEW_feature-oracle-query.md#L200-L330)

## Conclusion

Migrating from Oracle database links to `oracle_call()` and `oracle_exec()` requires careful classification of each remote call. Use `oracle_call()` for remote functions that may modify data, and `oracle_exec()` for procedures with OUT parameters or complex PL/SQL blocks. Use `oracle_scalar()` for simple read-only scalar replacements and `oracle_query()` for bulk result sets.

The most important migration concerns are:

- Correct parameter mapping, especially OUT parameters bound to `:p0`.
- Transaction and rollback behavior, including autonomous transactions and DDL.
- Type conversion, especially dates, timestamps, RAW, and unsupported Oracle types.
- Performance, especially avoiding per-row remote calls when batch processing is possible.
- Error handling, because Oracle errors propagate with detailed diagnostics.

After migration, validate functional correctness, transaction semantics, type conversions, and performance against the original database-link behavior. Where the repository identifies known limitations, such as subtransaction savepoint tracking or RAW-to-binary conversion, plan testing and workarounds accordingly.