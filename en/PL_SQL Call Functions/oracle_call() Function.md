# oracle_call() Function

<cite>
**Referenced Files in This Document**
- [README.oracle_fdw](file://README.oracle_fdw)
- [oracle_fdw.c](file://oracle_fdw.c)
- [expected/oracle_fdw.out](file://expected/oracle_fdw.out)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Function Signature and Purpose](#function-signature-and-purpose)
3. [Parameter Binding Model](#parameter-binding-model)
4. [Return Value Handling](#return-value-handling)
5. [Type Mapping Between PostgreSQL and Oracle](#type-mapping-between-postgresql-and-oracle)
6. [Complex Types and LOBs](#complex-types-and-lobs)
7. [Practical Usage Patterns](#practical-usage-patterns)
8. [Error Handling and Diagnostics](#error-handling-and-diagnostics)
9. [Performance Considerations](#performance-considerations)
10. [Troubleshooting Guide](#troubleshooting-guide)
11. [Conclusion](#conclusion)

## Introduction
The `oracle_call()` function is part of the Oracle foreign data wrapper extension for PostgreSQL. It allows a PostgreSQL session to invoke remote Oracle functions, including functions that modify data, and returns the scalar result as text. It is specifically intended for cases where a plain SQL query cannot be used because the remote operation performs DML or otherwise requires execution inside an anonymous PL/SQL block.

This documentation focuses on:
- The complete callable interface of `oracle_call(server, func, args...)`.
- How parameters are bound as strings.
- How return values are represented.
- What types can be passed and returned safely.
- How it differs from related functions such as `oracle_query`, `oracle_scalar`, and `oracle_exec`.
- Practical usage, error patterns, performance guidance, and troubleshooting.

## Function Signature and Purpose
`oracle_call()` has this public signature:

```sql
oracle_call(server name, func text, VARIADIC args text[] DEFAULT NULL) RETURNS text
```

| Parameter | Type | Meaning |
|---|---|---|
| `server` | `name` | Name of the Oracle foreign server defined through the `oracle_fdw` foreign data wrapper. |
| `func` | `text` | A simple unquoted function reference using one to three identifier segments: `function`, `package.function`, or `schema.package.function`. |
| `args` | `VARIADIC text[]` | Optional positional arguments passed to the Oracle function. Each element is converted to a string and bound as a bind parameter. Passing `NULL` binds a SQL `NULL`. |
| Return value | `text` | The scalar result of the remote function, converted to text. If the remote function returns `NULL`, the PostgreSQL result is `NULL`. |

Internally, `oracle_call()` builds an anonymous PL/SQL block equivalent to:

```sql
BEGIN :p0 := func(:p1, :p2, ...); END;
```

- `:p0` is an OUT bind variable used to capture the function result.
- `:p1`, `:p2`, and so on are IN bind variables for the supplied arguments.
- The function runs in PL/SQL context, so Oracle does not reject DML with the same restrictions it applies to ordinary SQL queries.

This design means `oracle_call()` is appropriate when you need to call a function that may change database state, but the result itself is small enough to fit into a single text value.

**Section sources**
- [oracle_fdw.c:1150-1260](file://oracle_fdw.c#L1150-L1260)
- [README.oracle_fdw:120-220](file://README.oracle_fdw#L120-L220)

## Parameter Binding Model
All arguments to `oracle_call()` are declared as `text`. There is no automatic type inference on the PostgreSQL side before binding. Instead:

1. Each argument becomes a string.
2. The string is bound to the corresponding positional placeholder `:p1`, `:p2`, etc.
3. Oracle interprets the string according to its own conversion rules for the target PL/SQL parameter type.

This model has important consequences:

- You normally pass numeric, date, interval, and other non-text values as their canonical string representation. For example, a number should be passed as a text string like `'50'`, and a date should use a format compatible with the Oracle session's `NLS_DATE_FORMAT` unless you convert explicitly on the Oracle side.
- A `NULL` element in the variadic array binds SQL `NULL`.
- There is no built-in support for binding Oracle `OUT` or `INOUT` parameters directly through `oracle_call()`. The function assumes all caller-supplied arguments are IN parameters.
- To work with procedures that have `OUT` parameters, or to bind multiple output variables, use `oracle_exec()` instead.

```mermaid
flowchart TD
    Start["PostgreSQL calls oracle_call(server, func, args[])"] --> BindArgs["Each arg becomes a string<br/>Bound to :p1, :p2, ..."]
    BindArgs --> BuildBlock["Build anonymous PL/SQL block<br/>BEGIN :p0 := func(:p1, :p2, ...); END;"]
    BuildBlock --> Execute["Execute on Oracle over cached connection"]
    Execute --> CaptureResult{"Oracle returns a value?"}
    CaptureResult -->|Yes| TextResult["Convert result to PostgreSQL text"]
    CaptureResult -->|No| NullResult["Return PostgreSQL NULL"]
    TextResult --> End["Return text to caller"]
    NullResult --> End
```

**Diagram sources**
- [oracle_fdw.c:1150-1260](file://oracle_fdw.c#L1150-L1260)

**Section sources**
- [README.oracle_fdw:120-220](file://README.oracle_fdw#L120-L220)
- [README.oracle_fdw:380-470](file://README.oracle_fdw#L380-L470)
- [oracle_fdw.c:1150-1260](file://oracle_fdw.c#L1150-L1260)

## Return Value Handling
`oracle_call()` returns a single scalar result as `text`:

- If the remote function returns a scalar value, that value is converted to text.
- If the remote function returns `NULL`, PostgreSQL receives `NULL`.
- If the remote function raises an exception, the error propagates to PostgreSQL.
- The result is limited by the maximum length of a PL/SQL `VARCHAR2`, which is 32767 bytes. Longer results must be written to a table or returned as a CLOB and read through `oracle_query()`.

Important distinction:

- `oracle_call()` is not designed to return records, tables, nested objects, or large LOB values directly.
- `oracle_query()` returns a set of rows with user-defined column types, but still transfers column values as text.
- `oracle_scalar()` returns only the first column of the first row as `text`, without requiring a column definition list.

```mermaid
flowchart TD
    RemoteCall["Remote Oracle function executes"] --> HasException{"Raises exception?"}
    HasException -->|Yes| RaiseError["Propagate Oracle error to PostgreSQL"]
    HasException -->|No| HasValue{"Returns a value?"}
    HasValue -->|No| ReturnNull["Return PostgreSQL NULL"]
    HasValue -->|Yes| LengthCheck{"Text result fits within PL/SQL VARCHAR2 limit?"}
    LengthCheck -->|No| RejectLong["Reject long result or write to table/CLOB"]
    LengthCheck -->|Yes| ConvertToText["Convert Oracle value to text"]
    ConvertToText --> ReturnText["Return PostgreSQL text"]
```

**Diagram sources**
- [README.oracle_fdw:380-470](file://README.oracle_fdw#L380-L470)
- [oracle_fdw.c:1230-1260](file://oracle_fdw.c#L1230-L1260)

**Section sources**
- [README.oracle_fdw:380-470](file://README.oracle_fdw#L380-L470)
- [oracle_fdw.c:1230-1260](file://oracle_fdw.c#L1230-L1260)

## Type Mapping Between PostgreSQL and Oracle
Because `oracle_call()` passes every argument as `text` and returns every result as `text`, type mapping is mostly delegated to Oracle at bind time and at text conversion time.

### Scalars
Common mappings used in practice include:

| PostgreSQL input/output form | Oracle target | Notes |
|---|---|---|
| Numeric strings such as `'50'` | `NUMBER`, integer-like PL/SQL types | Oracle parses the string according to its numeric formatting settings. |
| Date strings | `DATE` | Must match the Oracle session date format unless you use an explicit `TO_DATE` conversion on the remote side. |
| Timestamp strings | `TIMESTAMP`, `TIMESTAMPTZ`, `TIMESTAMPLTZ` | Use formats consistent with the Oracle session timestamp settings. |
| Strings | `VARCHAR2`, `CHAR`, `NVARCHAR2`, `NCHAR` | Ensure character sets and lengths are compatible. |
| Binary data | `RAW`, `BLOB` | When relevant to the remote type; binary handling is more complex than plain text. |
| Large text | `CLOB`, `NCLOB` | Not suitable as a direct `oracle_call()` result; prefer `oracle_query()` for reading CLOBs. |

For read-only operations returning a single value, `oracle_scalar()` is often easier because it avoids a column definition list. For multi-row or multi-column results, `oracle_query()` is the correct choice.

### Date and Time Caveats
A PostgreSQL `date` does not carry time information, while an Oracle `DATE` does. When reading from Oracle into PostgreSQL:

- Converting to `date` discards the time portion.
- Use `timestamp` if you need the time.
- Truncate on the Oracle side with `TRUNC` if you want date semantics.

These caveats apply generally to the dynamic query interface, including `oracle_query()` and `oracle_scalar()`.

**Section sources**
- [README.oracle_fdw:380-470](file://README.oracle_fdw#L380-L470)
- [README.oracle_fdw:600-720](file://README.oracle_fdw#L600-L720)
- [oracle_fdw.c:5769-5855](file://oracle_fdw.c#L5769-L5855)
- [expected/oracle_fdw.out:1631-1639](file://expected/oracle_fdw.out#L1631-L1639)

## Complex Types and LOBs
### Objects and Collections
`oracle_call()` does not provide special support for Oracle object types, nested objects, or collections. Its contract is:

- Arguments are passed as text.
- The result is returned as text.

If your Oracle function accepts or returns complex PL/SQL types, you should either:
- Convert them to text on the Oracle side using `CAST` or `TO_CHAR`.
- Use `oracle_exec()` for arbitrary PL/SQL blocks where you manage bindings yourself.
- Use `oracle_query()` when reading tabular or converted text representations.

### LOBs
Large object handling has specific behavior:

- CLOB and NCLOB columns can be converted to JSON in some code paths, but `oracle_call()` does not return CLOB values directly.
- CLOB results exceeding the PL/SQL `VARCHAR2` limit are rejected by the function’s text-returning contract.
- Reading large CLOB/BLOB data is better done through `oracle_query()` with explicit conversion.
- The README documents a known issue with CLOBs and certain Oracle client versions, warning that CLOBs may appear empty.

```mermaid
classDiagram
    class OracleCall {
        +server : "foreign server name"
        +func : "unquoted function reference"
        +args : "text[]"
        +returns : "text or NULL"
        +supports_dml : "yes"
        +supports_out_parameters : "no"
        +supports_large_results : "no"
    }

    class OracleExec {
        +server : "foreign server name"
        +block : "PL/SQL block text"
        +args : "text[]"
        +returns : "text or NULL"
        +supports_out_parameters : "yes"
        +supports_arbitrary_blocks : "yes"
    }

    class OracleQuery {
        +server : "foreign server name"
        +statement : "query text"
        +params : "text[]"
        +returns : "setof record"
        +supports_rows_and_columns : "yes"
        +requires_column_definition_list : "yes"
    }

    OracleCall --> OracleExec : "uses similar anonymous-block mechanism"
    OracleQuery --> OracleCall : "alternative for bulk or typed results"
```

**Diagram sources**
- [README.oracle_fdw:120-220](file://README.oracle_fdw#L120-L220)
- [README.oracle_fdw:380-470](file://README.oracle_fdw#L380-L470)
- [oracle_fdw.c:1150-1340](file://oracle_fdw.c#L1150-L1340)

**Section sources**
- [README.oracle_fdw:380-470](file://README.oracle_fdw#L380-L470)
- [README.oracle_fdw:600-720](file://README.oracle_fdw#L600-L720)
- [oracle_fdw.c:3191-3265](file://oracle_fdw.c#L3191-L3265)
- [oracle_fdw.c:5769-5855](file://oracle_fdw.c#L5769-L5855)

## Practical Usage Patterns
### Calling a Simple Remote Function
Use `oracle_call()` when the remote function has a simple unqualified, schema-qualified, or package-qualified name and returns a scalar text-compatible result.

Example pattern:

```sql
SELECT oracle_call('oradb', 'scott.f_dml', 'x');
```

Expected behavior from tests:
- The function inserts data and returns a numeric value.
- The result appears as text in PostgreSQL.

**Section sources**
- [README.oracle_fdw:380-470](file://README.oracle_fdw#L380-L470)
- [expected/oracle_fdw.out:1339-1347](file://expected/oracle_fdw.out#L1339-L1347)

### Calling a Package Function
Package functions work the same way, using dot notation:

```sql
SELECT oracle_call('oradb', 'scott.testpkg.nvl_len', NULL);
SELECT oracle_call('oradb', 'scott.testpkg.nvl_len', '');
```

Tests confirm that `NULL` and empty-string arguments are supported and that the function result is returned as text.

**Section sources**
- [expected/oracle_fdw.out:1418-1425](file://expected/oracle_fdw.out#L1418-L1425)

### Calling a Function That Modifies Data
`oracle_call()` uses PL/SQL context, so it can call functions that perform DML. In contrast, `oracle_scalar()` runs in SQL query context and rejects DML:

```sql
-- Works: PL/SQL context
SELECT oracle_call('oracle', 'scott.f_dml', 'x');

-- Fails: SQL query context rejects DML
SELECT oracle_scalar('oracle', 'SELECT scott.f_dml(:1) FROM dual', ARRAY['q']);
```

The second call produces an error indicating that DML is not allowed in a query and hints using `oracle_call`.

**Section sources**
- [expected/oracle_fdw.out:1446-1450](file://expected/oracle_fdw.out#L1446-L1450)

### Using Procedures with OUT Parameters
`oracle_call()` does not bind OUT parameters. Use `oracle_exec()` for procedures with OUT parameters:

```sql
SELECT oracle_exec('oradb', 'BEGIN scott.p_out(:p1, :p0); END;', '7');
```

The test suite creates a procedure `scott.p_out(p_in IN varchar2, p_out OUT varchar2)` and expects the concatenated output value.

**Section sources**
- [README.oracle_fdw:470-520](file://README.oracle_fdw#L470-L520)
- [expected/oracle_fdw.out:1332-1332](file://expected/oracle_fdw.out#L1332-L1332)
- [expected/oracle_fdw.out:1375-1375](file://expected/oracle_fdw.out#L1375-L1375)

### Dynamic and Schema-Agnostic Functions
The test suite also exercises dynamically created functions and packages under different schemas. These demonstrate that `oracle_call()` resolves names at execution time against the configured Oracle foreign server.

Examples from tests:
- A function named `dynfix_fn` called without schema qualification.
- The same function called with schema qualification.
- A package function `scott.dynfix_pkg.greet`.

**Section sources**
- [expected/oracle_fdw.out:1693-1724](file://expected/oracle_fdw.out#L1693-L1724)

## Error Handling and Diagnostics
### Invalid Function Names
`oracle_call()` validates the function name before connecting:

- It must contain one to three identifier segments.
- Segments must be unquoted identifiers.
- Each segment must start with a letter or underscore and contain letters, digits, underscores, dollar signs, or hashes.
- Segment length is limited by the remote Oracle version: 30 bytes before Oracle 12.2, 128 bytes since.

Common errors from the test suite include:
- Empty function name.
- Four-part names such as `a.b.c.d`.
- Trailing dot such as `scott.f_dml.`.
- Quoted identifiers such as `scott."f_dml"`.
- Identifiers longer than the Oracle version limit.
- Identifiers starting with invalid characters such as `1abc`.

These errors carry hints directing users to `oracle_exec` when quoted names, overloaded functions, or more complex constructs are needed.

```mermaid
flowchart TD
    Start["Validate func argument"] --> CheckSegments{"One to three segments?"}
    CheckSegments -->|No| ErrorSegments["Invalid function name"]
    CheckSegments -->|Yes| CheckChars["Check each segment for valid characters"]
    CheckChars --> InvalidChar{"Valid identifier characters?"}
    InvalidChar -->|No| ErrorChars["Name segments must be unquoted identifiers"]
    InvalidChar -->|Yes| CheckLength{"Segment length within Oracle limit?"}
    CheckLength -->|No| ErrorLength["Name segments too long"]
    CheckLength -->|Yes| Connect["Connect to Oracle server"]
```

**Diagram sources**
- [oracle_fdw.c:1164-1210](file://oracle_fdw.c#L1164-L1210)

**Section sources**
- [oracle_fdw.c:1164-1210](file://oracle_fdw.c#L1164-L1210)
- [expected/oracle_fdw.out:1452-1463](file://expected/oracle_fdw.out#L1452-L1463)
- [expected/oracle_fdw.out:1743-1749](file://expected/oracle_fdw.out#L1743-L1749)

### Privilege Errors
The extension revokes `EXECUTE` on `oracle_execute`, `oracle_query`, `oracle_scalar`, `oracle_call`, and `oracle_exec` from `PUBLIC`. Only roles granted explicit `EXECUTE` privileges can call these functions. Tests check privilege visibility using `has_function_privilege`.

Privilege-related problems usually look like:
- A call to `oracle_call` fails because the calling role lacks `EXECUTE` on the function.
- An Oracle error occurs because the mapped Oracle user lacks permissions to execute the target function or access related objects.

**Section sources**
- [README.oracle_fdw:200-260](file://README.oracle_fdw#L200-L260)
- [expected/oracle_fdw.out:1470-1477](file://expected/oracle_fdw.out#L1470-L1477)

### Transaction and Connection Errors
When `oracle_call()` modifies data, the DML participates in the local PostgreSQL transaction. While a remote transaction is active on a cached connection, closing all connections is rejected.

Typical error:

```
ERROR: connections with an active transaction cannot close
HINT: The transaction that modified Oracle data must be closed first.
```

This happens because oracle_fdw tracks whether a connection has active DML and prevents reuse or closure until the transaction ends.

**Section sources**
- [README.oracle_fdw:600-720](file://README.oracle_fdw#L600-L720)
- [expected/oracle_fdw.out:1665-1666](file://expected/oracle_fdw.out#L1665-L1666)

### Remote Exceptions
Errors raised by Oracle during execution propagate to PostgreSQL. For example, a custom error raised by a test function causes a failed query execution message.

**Section sources**
- [expected/oracle_fdw.out:1496-1497](file://expected/oracle_fdw.out#L1496-L1497)

## Performance Considerations
### One Call Per Row Is Expensive
Calling `oracle_scalar()` once per row causes one network round trip per invocation. For bulk processing, prefer a single statement executed through `oracle_query()` that computes many results remotely.

Although `oracle_call()` is optimized compared to writing the anonymous block manually, it still incurs:
- A connection lookup.
- Statement preparation.
- Execution.
- Result conversion.

For repeated calls in a loop, consider batching work on the Oracle side instead of invoking `oracle_call()` repeatedly from PostgreSQL.

### Result Size Limits
- `oracle_call()` returns a single text value bounded by the PL/SQL `VARCHAR2` limit of 32767 bytes.
- Long results should be written to a table or returned as a CLOB and read via `oracle_query()`.
- Wide result columns in `oracle_query()` are transferred as text and may trigger buffer limits.

### Network and Memory Behavior
- `oracle_query()` materializes all returned rows in a tuplestore before applying outer query operators such as `LIMIT`. Therefore, `LIMIT` does not reduce remote fetches.
- `oracle_scalar()` defines only the first column and stops after the first row, avoiding unnecessary evaluation of later columns.
- Connection pooling and caching are used internally, but active transactions prevent connection reuse or closure until committed or rolled back.

```mermaid
flowchart TD
    Choice{"How much data do you need?"} --> ManyRows["Many rows or columns"]
    Choice --> SingleValue["Single value, no DML"]
    Choice --> ModifyData["Function modifies data"]
    Choice --> ProcedureOut["Procedure with OUT parameters"]

    ManyRows --> UseQuery["Use oracle_query()"]
    SingleValue --> UseScalar["Use oracle_scalar()"]
    ModifyData --> UseCall["Use oracle_call()"]
    ProcedureOut --> UseExec["Use oracle_exec()"]

    UseQuery --> BulkOptimization["Prefer remote computation over per-row calls"]
    UseScalar --> FirstRowOnly["Stops after first row and column"]
    UseCall --> PlSqlContext["Runs in PL/SQL context, supports DML"]
    UseExec --> ArbitraryBlock["Supports arbitrary PL/SQL blocks and OUT binds"]
```

**Diagram sources**
- [README.oracle_fdw:120-220](file://README.oracle_fdw#L120-L220)
- [README.oracle_fdw:380-470](file://README.oracle_fdw#L380-L470)

**Section sources**
- [README.oracle_fdw:120-220](file://README.oracle_fdw#L120-L220)
- [README.oracle_fdw:380-470](file://README.oracle_fdw#L380-L470)

## Troubleshooting Guide
### Problem: Type Conversion Errors
**Symptoms:**
- A numeric argument is rejected by Oracle.
- A date argument is interpreted incorrectly.
- A text result cannot be cast to the expected PostgreSQL type.

**Causes:**
- All `oracle_call()` arguments are strings, so Oracle parses them according to session settings.
- Date strings must match the Oracle session date format.
- The `oracle_call()` result is always text; casting to another PostgreSQL type can fail if the string is not valid for that type.

**Fixes:**
- Pass numbers as canonical numeric strings.
- Format dates explicitly on the Oracle side, for example using `TO_DATE`.
- Cast the `oracle_call()` result to the desired PostgreSQL type, or use `oracle_query()` with a column definition list for typed results.

**Section sources**
- [README.oracle_fdw:380-470](file://README.oracle_fdw#L380-L470)
- [expected/oracle_fdw.out:1631-1639](file://expected/oracle_fdw.out#L1631-L1639)

### Problem: Cannot Call a Function That Performs DML Through `oracle_scalar()`
**Symptoms:**
- A call to `oracle_scalar()` with a function that inserts or updates data fails.
- The hint suggests using `oracle_call`.

**Cause:**
- `oracle_scalar()` executes in SQL query context, which Oracle rejects for DML.

**Fix:**
- Use `oracle_call()` for functions that modify data and return a scalar result.
- Use `oracle_exec()` for procedures with OUT parameters or arbitrary PL/SQL blocks.

**Section sources**
- [expected/oracle_fdw.out:1446-1450](file://expected/oracle_fdw.out#L1446-L1450)

### Problem: Quoted or Overloaded Function Names Are Rejected
**Symptoms:**
- Errors about invalid function names.
- Hints pointing to `oracle_exec`.

**Cause:**
- `oracle_call()` only accepts simple unquoted identifier chains up to three segments.

**Fix:**
- Rename the function or package object to an unquoted identifier.
- Use `oracle_exec()` for quoted names, overloaded functions, or arbitrary PL/SQL blocks.

**Section sources**
- [README.oracle_fdw:380-470](file://README.oracle_fdw#L380-L470)
- [expected/oracle_fdw.out:1452-1463](file://expected/oracle_fdw.out#L1452-L1463)

### Problem: Result Is Too Long
**Symptoms:**
- Errors related to excessively long results or unsupported return sizes.

**Cause:**
- `oracle_call()` returns a single text value bounded by the PL/SQL `VARCHAR2` limit.

**Fix:**
- Write large results to a table.
- Return a CLOB and read it through `oracle_query()`.
- Avoid returning nested objects or large collections directly.

**Section sources**
- [README.oracle_fdw:380-470](file://README.oracle_fdw#L380-L470)

### Problem: Embedded NUL Bytes in Returned Values
**Symptoms:**
- Errors indicating embedded NUL bytes in returned text.

**Cause:**
- PostgreSQL text cannot represent embedded NUL bytes.

**Fix:**
- Remove NUL bytes on the Oracle side using `REPLACE` or similar logic.

**Section sources**
- [README.oracle_fdw:600-720](file://README.oracle_fdw#L600-L720)
- [expected/oracle_fdw.out:1647-1648](file://expected/oracle_fdw.out#L1647-L1648)

### Problem: Cannot Close Connections After Calling `oracle_call()`
**Symptoms:**
- `oracle_close_connections()` fails with an error mentioning an active transaction.

**Cause:**
- The Oracle connection has an active transaction caused by DML performed by the function.

**Fix:**
- Commit or roll back the local PostgreSQL transaction.
- Avoid calling `oracle_close_connections()` while a remote transaction is active.

**Section sources**
- [README.oracle_fdw:600-720](file://README.oracle_fdw#L600-L720)
- [expected/oracle_fdw.out:1665-1666](file://expected/oracle_fdw.out#L1665-L1666)

### Problem: Missing EXECUTE Privileges
**Symptoms:**
- Calls to `oracle_call()` fail due to missing privileges.

**Cause:**
- The extension revokes `EXECUTE` from `PUBLIC`; only explicitly granted roles can call the function.

**Fix:**
- Grant `EXECUTE ON FUNCTION oracle_call(name, text, text[])` to the required roles.

**Section sources**
- [README.oracle_fdw:200-260](file://README.oracle_fdw#L200-L260)
- [expected/oracle_fdw.out:1470-1477](file://expected/oracle_fdw.out#L1470-L1477)

## Conclusion
`oracle_call()` is the convenient entry point for invoking remote Oracle functions that may modify data and return a scalar result. It is simpler than `oracle_exec()` but less flexible:

- Use `oracle_call()` for simple, unquoted function references that return a small scalar result.
- Use `oracle_exec()` for procedures with OUT parameters, quoted or overloaded names, and arbitrary PL/SQL blocks.
- Use `oracle_scalar()` for read-only single-value functions in SQL query context.
- Use `oracle_query()` for multi-row or multi-column results, bulk operations, and when you need a typed column definition list.

The most important operational constraints are:
- Arguments are bound as strings.
- Results are returned as text.
- Large results and complex types require explicit conversion or alternative functions.
- Transaction state affects connection management.
- Privileges control who can call the function.