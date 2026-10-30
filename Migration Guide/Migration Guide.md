# Migration Guide

<cite>
**Referenced Files in This Document**   
- [README.oracle_fdw](file://README.oracle_fdw)
- [doc/upgrade-to-fork.md](file://doc/upgrade-to-fork.md)
- [doc/usage-examples.md](file://doc/usage-examples.md)
- [REVIEW_feature-oracle-query.md](file://REVIEW_feature-oracle-query.md)
- [REVIEW_feature-oracle-query_f6bac80.md](file://REVIEW_feature-oracle-query_f6bac80.md)
- [CHANGELOG](file://CHANGELOG)
- [oracle_fdw.c](file://oracle_fdw.c)
- [sql/oracle_fdw.sql](file://sql/oracle_fdw.sql)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Migration Scope and Strategy](#migration-scope-and-strategy)
3. [Pre-Migration Inventory](#pre-migration-inventory)
4. [Installation and Privilege Model](#installation-and-privilege-model)
5. [Transformation Patterns](#transformation-patterns)
6. [Stored Procedure Migration](#stored-procedure-migration)
7. [Parameter Binding and Result Handling](#parameter-binding-and-result-handling)
8. [Error Handling, Transactions, and Data Types](#error-handling-transactions-and-data-types)
9. [Rollback Procedures](#rollback-procedures)
10. [Testing Strategies](#testing-strategies)
11. [Automated Conversion Guidance](#automated-conversion-guidance)
12. [Performance Comparison and Optimization](#performance-comparison-and-optimization)
13. [Troubleshooting Guide](#troubleshooting-guide)
14. [Conclusion](#conclusion)

## Introduction
This migration guide explains how to replace Oracle database links and `EXEC SQL AT` statements with the native PostgreSQL functions introduced by the forked `oracle_fdw` extension on branch `feature/oracle-query`. The fork adds four dynamic execution functions:

| Function | Purpose | Context | Result shape |
|---|---|---|---|
| `oracle_query(server, statement, params)` | Execute a remote query that returns rows | Oracle SQL context | Set of typed rows declared at the call site |
| `oracle_scalar(server, statement, params)` | Execute a remote query returning one value | Oracle SQL context | Single `text` value from the first column of the first row |
| `oracle_call(server, func, VARIADIC args)` | Call a remote function that may modify data | Anonymous PL/SQL block | Single `text` result through bind parameter `:p0` |
| `oracle_exec(server, block, VARIADIC args)` | Execute an anonymous PL/SQL block or procedure | Anonymous PL/SQL block | Single `text` result through bind parameter `:p0` |

The existing foreign table scan path remains unchanged; these functions provide a direct replacement for application-level calls that previously used database links or embedded SQL against a linked Oracle server.

**Section sources**
- [README.oracle_fdw:1-120](file://README.oracle_fdw#L1-L120)
- [README.oracle_fdw:201-330](file://README.oracle_fdw#L201-L330)
- [CHANGELOG:1-90](file://CHANGELOG#L1-L90)

## Migration Scope and Strategy
A successful migration has two phases:

1. **Inventory phase:** Identify every place where Oracle access occurs outside normal foreign table scans. Database link usage is typically concentrated in:
   - Embedded procedural code (PL/pgSQL functions, triggers, background jobs).
   - Application layers calling stored procedures or package functions via a link name.
   - Ad hoc queries executed through a helper routine.
   - Direct `EXEC SQL AT` usage in embedded C or other embedded-SQL contexts.

2. **Transformation phase:** Replace each invocation with the most appropriate native function:
   - Bulk reads → `oracle_query`.
   - Single-value function reads → `oracle_scalar`.
   - Functions that write data → `oracle_call`.
   - Procedures, OUT parameters, quoted names, overloaded names, or arbitrary blocks → `oracle_exec`.
   - Statements with no result set → `oracle_execute`, which already existed before 1.3.

```mermaid
flowchart TD
    Start["Identify Oracle access points"] --> ReadData{"Returns many rows?"}
    ReadData -->|Yes| Query["Use oracle_query"]
    ReadData -->|No| ModifyData{"Modifies data or needs OUT?"}
    ModifyData -->|Yes| PLSQL["Use oracle_call or oracle_exec"]
    ModifyData -->|No| Scalar["Use oracle_scalar"]
    NoResult{"Statement has no result?"} -->|Yes| Exec["Use oracle_execute"]
    PLSQL --> Done["Validate and test"]
    Query --> Done
    Scalar --> Done
    Exec --> Done
```

[No sources needed since this diagram shows conceptual workflow, not actual code structure]

**Section sources**
- [README.oracle_fdw:201-330](file://README.oracle_fdw#L201-L330)
- [doc/usage-examples.md:1-80](file://doc/usage-examples.md#L1-L80)

## Pre-Migration Inventory
Before changing code, capture the current behavior so the migrated version can be validated against it.

### Code scanning techniques
Scan your repository for:

| Pattern | Meaning | Target replacement |
|---|---|---|
| `@dblink_name` | Oracle database link reference | Depends on usage: `oracle_scalar`, `oracle_query`, `oracle_call`, or `oracle_exec` |
| `EXEC SQL AT dblink` | Embedded SQL against a link | `oracle_exec` or `oracle_execute` |
| `CALL pkg.proc@link` | Remote procedure call | `oracle_exec` |
| `SELECT pkg.func(...) FROM dual@link` | Remote function returning a scalar | `oracle_scalar` |
| `SELECT ... FROM table@link` | Remote table access | Usually keep as a foreign table scan if using oracle_fdw tables; replace only when accessed directly through link syntax |
| Dynamic SQL built around a link variable | Application-driven link selection | Bind the server name and use `oracle_query`/`oracle_scalar`/`oracle_exec` |

Search tools should include:

- Repository-wide text search for `@`, `DBLINK`, `EXEC SQL AT`, `AT `, `SCOTT`, and known schema/package names.
- Static analysis rules for PL/pgSQL functions that invoke remote objects.
- Dependency graphs generated from database catalogs for functions and packages referenced through links.
- Audit logs or extended logging that show remote Oracle statements during staging testing.

### Dependency analysis checklist
For each identified call site, record:

- Server name or connection target.
- Schema and object name.
- Whether the call reads data, modifies data, or both.
- Number, direction, and type of parameters.
- Expected return type or result set shape.
- Transaction expectations: commit, rollback, savepoint, autonomous transaction.
- Error handling strategy: exception codes, message content, retry behavior.

**Section sources**
- [README.oracle_fdw:1-120](file://README.oracle_fdw#L1-L120)
- [doc/usage-examples.md:1-80](file://doc/usage-examples.md#L1-L80)

## Installation and Privilege Model
The fork upgrades the extension from version 1.2 to 1.3 and replaces the shared library while updating SQL objects. A critical security change is that `oracle_execute`, `oracle_query`, `oracle_scalar`, `oracle_call`, and `oracle_exec` are revoked from `PUBLIC`. Only roles explicitly granted `EXECUTE` may call them.

### Upgrade procedure summary
1. Switch to the fork source tree and build the new library.
2. Back up the installed library and current function privileges.
3. Restart PostgreSQL so backends load the new shared object.
4. Run `ALTER EXTENSION oracle_fdw UPDATE TO '1.3'` in every affected database.
5. Restore explicit grants only to trusted roles.
6. Verify that untrusted roles cannot execute arbitrary Oracle SQL.

The upgrade script does not recreate the existing foreign data wrapper, handler, validator, or pre-existing functions. It creates the four new functions and revokes default public access.

**Section sources**
- [doc/upgrade-to-fork.md:1-120](file://doc/upgrade-to-fork.md#L1-L120)
- [doc/upgrade-to-fork.md:120-200](file://doc/upgrade-to-fork.md#L120-L200)
- [README.oracle_fdw:201-240](file://README.oracle_fdw#L201-L240)

## Transformation Patterns
The following patterns describe systematic conversions from database-link-style usage to native functions.

### Pattern 1: Remote function returning a single value
**Original idea:** `x := pkg.func@dblink(arg1, arg2);`

**Migrated form:**
```sql
x := oracle_scalar('server', 'SELECT pkg.func(:1, :2) FROM dual', ARRAY[arg1::text, arg2::text])::target_type;
```

Key points:
- Use `oracle_scalar` for one value.
- Pass arguments as strings in a `text[]`.
- Cast the returned `text` to the expected PostgreSQL type.
- For dates, format the input string using the session’s `NLS_DATE_FORMAT`, typically `YYYY-MM-DD HH24:MI:SS`.

### Pattern 2: Remote bulk read
**Original idea:** Selecting rows from a remote table or function through a link.

**Migrated form:**
```sql
SELECT * FROM oracle_query(
    'server',
    'SELECT col1, col2 FROM remote_table WHERE id = :1',
    ARRAY[id::text]
) AS q(col1 text, col2 numeric);
```

Key points:
- Every `oracle_query` call must declare its result columns.
- Placeholders are positional `:1`, `:2`, etc.
- Column definition mismatch raises an error before fetching rows.
- PostgreSQL materializes the full result into a tuplestore before applying `LIMIT`; put remote restrictions in the SQL itself when you need to reduce Oracle work.

### Pattern 3: Remote function that modifies data
**Original idea:** Calling a function through a link that performs DML.

**Migrated form:**
```sql
SELECT oracle_call('server', 'pkg.dml_func', 'arg1', 'arg2');
```

Key points:
- `oracle_call` builds an anonymous PL/SQL block with `BEGIN :p0 := func(:p1, ...); END;`.
- The function name must be 1–3 unquoted identifier segments.
- Quoted identifiers, overloaded names, and complex names require `oracle_exec`.

### Pattern 4: Remote procedure or function with OUT parameters
**Original idea:** `EXEC SQL AT dblink CALL proc(:in, :out);`

**Migrated form:**
```sql
SELECT oracle_exec('server', 'BEGIN proc(:p1, :p0); END;', 'input_value');
```

Key points:
- `:p0` is the OUT result bind.
- Input parameters use `:p1`, `:p2`, etc.
- If the block does not assign `:p0`, use `oracle_execute` instead.

### Pattern 5: Arbitrary PL/SQL block without a result
**Original idea:** Running DDL or side-effect-only blocks through a link.

**Migrated form:**
```sql
SELECT oracle_execute('server', $ora$BEGIN EXECUTE IMMEDIATE '...'; END;$ora$);
```

Key points:
- `oracle_execute` returns no meaningful result set.
- DDL implicitly commits on Oracle; do not place it inside multi-statement transactions unless implicit commit is acceptable.

```mermaid
sequenceDiagram
    participant App as "Application"
    participant PG as "PostgreSQL"
    participant Func as "Native function"
    participant OCI as "Oracle session"

    App->>PG: Call oracle_scalar/server/statement/params
    PG->>Func: Validate inputs
    Func->>OCI: Prepare dynamic SQL
    Func->>OCI: Bind :1..:N
    Func->>OCI: Describe first column
    Func->>OCI: Fetch first row
    OCI-->>Func: First column value
    Func-->>PG: text result
    PG-->>App: Converted value
```

**Diagram sources**
- [oracle_fdw.c:1082-1152](file://oracle_fdw.c#L1082-L1152)
- [README.oracle_fdw:330-470](file://README.oracle_fdw#L330-L470)

**Section sources**
- [README.oracle_fdw:330-532](file://README.oracle_fdw#L330-L532)
- [doc/usage-examples.md:60-200](file://doc/usage-examples.md#L60-L200)

## Stored Procedure Migration
Database link procedure calls often appear in three forms:

| Original pattern | Recommended replacement | Reason |
|---|---|---|
| `proc@link` invoked from PL/pgSQL assignment | `oracle_scalar` if it returns a value without DML | Keeps per-row semantics |
| `CALL proc@link` with OUT parameters | `oracle_exec` | Requires anonymous PL/SQL block and `:p0` |
| `pkg.func@link` that inserts/updates/deletes | `oracle_call` or `oracle_exec` | Oracle rejects DML inside a plain SQL query context |

### Decision flow for procedure migration
```mermaid
flowchart TD
    Entry["Analyze procedure call"] --> Reads{"Reads only?"}
    Reads -->|Yes| DML{"Has DML?"}
    Reads -->|No| DML
    DML -->|No| ScalarPath["Use oracle_scalar"]
    DML -->|Yes| NamePath{"Simple unquoted name?"}
    NamePath -->|Yes| CallPath["Use oracle_call"]
    NamePath -->|No| ExecPath["Use oracle_exec"]
    HasOUT{"Has OUT parameters?"} -->|Yes| ExecPath
    HasOUT -->|No| CheckBlock{"Arbitrary block?"}
    CheckBlock -->|Yes| ExecPath
    CheckBlock -->|No| CallPath
```

**Section sources**
- [README.oracle_fdw:201-330](file://README.oracle_fdw#L201-L330)
- [doc/usage-examples.md:140-200](file://doc/usage-examples.md#L140-L200)

## Parameter Binding and Result Handling
All dynamic functions pass parameters as strings. This is important because conversion happens twice:

1. PostgreSQL converts the argument to `text`.
2. Oracle interprets the string according to its session NLS settings.

### Placeholder rules
- Queries use `:1`, `:2`, ..., consecutive positional placeholders.
- PL/SQL blocks use `:p0` for the OUT result and `:p1`, `:p2`, ... for inputs.
- Named placeholders such as `:name` are rejected for queries.
- Placeholders inside ordinary string literals, quoted identifiers, comments, and Oracle alternative quoting (`q'...'`, `nq'...'`) are not bound.
- The number of bind variables is cross-checked against the count reported by Oracle.

### Type conversion rules
- `oracle_query` declares all columns as strings internally, then converts them through PostgreSQL type input functions based on the column definition list.
- `oracle_scalar` reads only the first column of the first row.
- Supported select-list types include character, numeric, floating-point, date, timestamp, interval, and RAW.
- LOBs, LONG, and user-defined types should be converted explicitly on the Oracle side.
- RAW columns are transferred as hex strings. Declare the result as `text` for the hex representation or `bytea` for binary data.
- Negative `INTERVAL DAY TO SECOND` values have special sign handling and are rewritten for PostgreSQL.
- Oracle infinity representations are converted to `NaN` or `-inf`/`inf` where supported.

```mermaid
flowchart TD
    Start["Bind parameters"] --> Array["Parse text[] array"]
    Array --> Positional{"Query or PL/SQL?"}
    Positional -->|Query| QParams["Bind :1..:N"]
    Positional -->|PL/SQL| PParams["Bind :p0 result + :p1..:pN inputs"]
    QParams --> Oracle["Oracle interprets strings"]
    PParams --> Oracle
    Oracle --> Result{"Result shape"}
    Result -->|Rows| Rows["Convert strings to declared types"]
    Result -->|Scalar| Scalar["Return first column of first row"]
    Result -->|Text| Text["Return :p0 as text"]
```

**Diagram sources**
- [oracle_fdw.c:782-836](file://oracle_fdw.c#L782-L836)
- [oracle_fdw.c:874-1081](file://oracle_fdw.c#L874-L1081)
- [oracle_fdw.c:1082-1246](file://oracle_fdw.c#L1082-L1246)

**Section sources**
- [README.oracle_fdw:330-532](file://README.oracle_fdw#L330-L532)
- [CHANGELOG:1-90](file://CHANGELOG#L1-L90)

## Error Handling, Transactions, and Data Types
### Error handling differences
- Oracle errors are surfaced with useful detail, including ORA codes.
- `oracle_query` validates the column definition list and column count before executing the remote query.
- Invalid function names for `oracle_call` produce clear hints directing callers to `oracle_exec`.
- Unsupported or unsupported-by-string conversion cases raise explicit errors rather than silently truncating data.
- Values containing embedded NUL bytes are rejected.

### Transaction semantics
- Remote statements that modify data participate in the local transaction, including savepoints and subtransactions.
- Operations with their own commit rules, such as autonomous transactions and DDL, do not roll back with the local transaction.
- Oracle DDL issues an implicit COMMIT, destroying remote savepoints created earlier in the same remote transaction.
- While a remote transaction has modified Oracle data, connections cannot be closed; this state is tracked per connection.
- `statement_timeout` cancels the remote query and aborts the remote statement.

### Important caveats
- `LIMIT` on `oracle_query` does not reduce remote work because PostgreSQL materializes the complete result first.
- Result columns declared wider than 16383 characters are rejected because Oracle reports length in a 16-bit variable.
- Result buffers are limited to approximately 4 MB per query; wide columns cause reduced prefetch to keep memory bounded.
- Converting an Oracle `DATE` to PostgreSQL `date` discards the time component.

**Section sources**
- [README.oracle_fdw:470-532](file://README.oracle_fdw#L470-L532)
- [README.oracle_fdw:532-600](file://README.oracle_fdw#L532-L600)
- [CHANGELOG:1-90](file://CHANGELOG#L1-L90)

## Rollback Procedures
Because the fork replaces both the shared library and extension SQL objects, rollback requires restoring the original environment.

### Library rollback
1. Stop the migration.
2. Restore the backed-up original `oracle_fdw.so`.
3. Restart PostgreSQL.
4. Reinstall the original extension version if necessary.

### Privilege rollback
If privileges were changed during migration:
- Restore explicit `EXECUTE` grants only to roles that legitimately need them.
- Avoid restoring broad `PUBLIC` access to `oracle_execute` or the new dynamic functions.
- Use the saved privilege backup from the upgrade procedure.

### Data rollback
- Ordinary DML performed through `oracle_call` or `oracle_exec` participates in the local transaction and can be rolled back.
- DDL and autonomous transactions may have already committed on Oracle.
- Test rollback scenarios before promoting changes to production.

**Section sources**
- [doc/upgrade-to-fork.md:120-200](file://doc/upgrade-to-fork.md#L120-L200)
- [README.oracle_fdw:470-532](file://README.oracle_fdw#L470-L532)

## Testing Strategies
Validation should compare migrated behavior against original database link behavior.

### Regression suite structure
1. **Setup tests:** Create the same Oracle schema, tables, functions, and procedures used by the application.
2. **Baseline tests:** Run representative queries and procedure calls against the existing link-based system.
3. **Migration tests:** Run equivalent calls through `oracle_query`, `oracle_scalar`, `oracle_call`, and `oracle_exec`.
4. **Error tests:** Verify invalid parameters, missing objects, wrong column counts, unsupported types, and NUL-byte values.
5. **Transaction tests:** Validate commit, rollback, savepoints, subtransactions, and DDL-side effects.
6. **Performance tests:** Compare row counts, network traffic, memory use, and elapsed time.

### Expected-output validation
The repository uses expected-output files under `expected/` and SQL setup scripts under `sql/`. Migrated test cases should follow the same pattern:

- Install or update the extension.
- Prepare Oracle objects.
- Run the migrated SQL.
- Compare output with expected results.

### Key test scenarios
| Scenario | What to verify |
|---|---|
| Single-value function | Correct scalar result and NULL handling |
| Multi-column query | Correct column order, types, and row count |
| Date binding | Correct interpretation with `NLS_DATE_FORMAT` |
| RAW columns | Hex vs binary handling depending on declared type |
| DML function | Local rollback undoes remote writes |
| DDL | Implicit commit behavior and savepoint invalidation |
| LIMIT | Materialization warning and remote workload reduction |
| Embedded NUL | Explicit rejection |
| Connection closure | Failure when remote transaction still has modifications |

**Section sources**
- [sql/oracle_fdw.sql:1-80](file://sql/oracle_fdw.sql#L1-L80)
- [expected/oracle_fdw.out:1-80](file://expected/oracle_fdw.out#L1-L80)
- [doc/usage-examples.md:1-80](file://doc/usage-examples.md#L1-L80)

## Automated Conversion Guidance
Fully automatic conversion is risky because database link usage differs significantly by context. However, automated assistance can safely handle repetitive patterns.

### Safe automation targets
- Replace `SELECT func@link(args) FROM dual` with `oracle_scalar('server', 'SELECT func(:1)', ARRAY[args])`.
- Replace `SELECT ... FROM table@link WHERE ...` with `oracle_query` when the application explicitly constructs link-based queries.
- Convert simple `CALL proc@link` invocations to `oracle_exec` with `:p0` and `:p1..:pN`.
- Normalize placeholder numbering from named placeholders to positional placeholders.
- Add column definition lists for `oracle_query` calls where the result schema is known.

### Manual transformation requirements
Manual review is required for:
- Overloaded functions.
- Quoted or schema-qualified names requiring `oracle_exec`.
- Procedures with OUT parameters.
- Functions with DML that must move out of SQL context.
- Complex result mapping.
- Transaction boundary changes.
- Performance-sensitive loops that should be replaced with bulk `oracle_query` calls.

### Scripting approach
Recommended toolchain:

1. Parse source files into an AST where possible (PL/pgSQL, C embedded SQL, Java JDBC, Python DB-API).
2. Identify call sites referencing link names.
3. Classify each call site by result shape and side effects.
4. Generate candidate replacements.
5. Apply a strict diff review process.
6. Run regression tests before merging.

[No sources needed since this section provides general guidance]

## Performance Comparison and Optimization
### Network round trips
- `oracle_scalar` makes one network round trip per call.
- Calling `oracle_scalar` once per row can become expensive compared to a single remote bulk operation.
- Prefer `oracle_query` for bulk computation on the Oracle server.

### Result materialization
- `oracle_query` is a set-returning function. PostgreSQL stores all returned rows in a tuplestore before evaluating outer `LIMIT` or `OFFSET`.
- This keeps memory bounded but means `LIMIT` does not stop remote fetching.
- Put row limits in the remote SQL when you want to reduce Oracle work.

### Memory and buffer limits
- Result columns wider than 16383 characters are rejected.
- Dynamic query buffers are limited to about 4 MB.
- Wide columns trigger reduced prefetch to avoid excessive memory use.

### Optimization techniques
- Move filtering and aggregation to Oracle.
- Use bind parameters instead of inline literals.
- Replace per-row scalar calls with bulk queries where possible.
- Wrap frequently called scalar functions in small PostgreSQL functions with proper argument and result types to improve readability.
- Avoid unnecessary casts by choosing the correct function: `oracle_query` for typed result sets, `oracle_scalar` for single values.

```mermaid
graph TB
    PerRow["Per-row oracle_scalar calls"] --> Cost["Many network round trips"]
    Bulk["Single oracle_query call"] --> Efficiency["Fewer round trips, better throughput"]
    Cost --> Advice["Consider bulk rewrite"]
    Efficiency --> Advice
    Limit["PostgreSQL LIMIT"] --> Note["Does not reduce remote fetch"]
    RemoteLimit["ROWNUM / FETCH FIRST"] --> Note2["Reduces remote work"]
```

**Section sources**
- [README.oracle_fdw:330-532](file://README.oracle_fdw#L330-L532)
- [doc/usage-examples.md:60-160](file://doc/usage-examples.md#L60-L160)

## Troubleshooting Guide
Common problems and their causes or solutions:

| Symptom | Likely cause | Resolution |
|---|---|---|
| `ORA-14551: cannot perform a DML operation inside a query` | Using `oracle_query`/`oracle_scalar` for a function that modifies data | Use `oracle_call` or `oracle_exec` |
| `ORA-00904: invalid identifier` | Trying to call a procedure through a SQL query context | Use `oracle_exec` |
| Column count mismatch | Result set does not match the column definition list | Align the remote query or the `AS t(...)` declaration |
| Empty or unexpected `bytea` result | Declaring a RAW column as `bytea` incorrectly | Use `text` for hex representation or ensure the binary conversion path is applied |
| Embedded NUL byte error | Oracle returned a value containing `CHR(0)` | Remove or replace the NUL on the Oracle side |
| Infinite or NaN conversion failure | Oracle infinity or unsupported numeric representation | Use appropriate numeric types or convert on the Oracle side |
| `LIMIT` does not reduce remote work | `oracle_query` materializes the full result | Add `ROWNUM` or `FETCH FIRST` in the remote SQL |
| Changes survive rollback after DDL | Oracle DDL commits implicitly | Separate DDL from rollback-sensitive transactions |
| Cannot close connections | Remote transaction still has modifications | Commit or roll back the transaction before calling `oracle_close_connections` |
| Untrusted role can run arbitrary Oracle SQL | Default `PUBLIC` grants were not removed | Revoke `EXECUTE` from `PUBLIC` and grant only trusted roles |

### Known historical defects addressed in the fork
The review documents and changelog identify several high-priority issues fixed between the initial feature implementation and the reviewed state:

- Statement-handle leaks in `oracle_query` when prepare or describe fails.
- Improper initialization of the `:p0` output indicator and buffer in the PL/SQL path.
- Incorrect handling of `RAW` columns when mapped to `bytea`.
- Global `dml_in_transaction` tracking replaced by per-connection tracking.
- Recognition of Oracle alternative quoting in placeholder checks.
- Cursor cleanup paths for failed conversions.
- Savepoint behavior when the first Oracle call occurs inside a subtransaction.

These fixes make the migration safer but do not remove the need for careful transaction and privilege management.

**Section sources**
- [REVIEW_feature-oracle-query.md:1-120](file://REVIEW_feature-oracle-query.md#L1-L120)
- [REVIEW_feature-oracle-query_f6bac80.md:1-120](file://REVIEW_feature-oracle-query_f6bac80.md#L1-L120)
- [CHANGELOG:1-90](file://CHANGELOG#L1-L90)

## Conclusion
Replacing Oracle database links with the native `oracle_query`, `oracle_scalar`, `oracle_call`, and `oracle_exec` functions allows application code to call remote Oracle functions and procedures directly from PostgreSQL without relying on database links. The migration is safest when organized as an inventory-driven transformation, with each call classified by result shape, side effects, and transaction expectations.

For simple scalar reads, use `oracle_scalar`. For bulk reads, use `oracle_query`. For functions that modify data, use `oracle_call`. For procedures, OUT parameters, quoted names, or arbitrary PL/SQL blocks, use `oracle_exec`. Always validate behavior against the original link-based implementation, pay attention to parameter binding, data type conversion, transaction semantics, and privilege model, and prefer bulk operations over per-row scalar calls for performance-sensitive workloads.

[No sources needed since this section summarizes without analyzing specific files]