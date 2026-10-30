# Writing New Test Cases and Adding Coverage

<cite>
**Referenced Files in This Document**
- [README.oracle_fdw](file://README.oracle_fdw)
- [Makefile](file://Makefile)
- [sql/oracle_fdw.sql](file://sql/oracle_fdw.sql)
- [expected/oracle_fdw.out](file://expected/oracle_fdw.out)
- [sql/oracle_join.sql](file://sql/oracle_join.sql)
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
This document explains how to write new test cases for Oracle FDW features, especially the dynamic query functions `oracle_query` and `oracle_scalar`, the PL/SQL call functions `oracle_call` and `oracle_exec`, and foreign table operations. It documents the established test case structure, expected output formatting, isolation and cleanup patterns, error-path testing, multi-line result handling, and guidance for conditional or version-dependent behavior.

The repository uses a regression-test style: SQL input files under `sql/` are executed by the PostgreSQL regression framework, and their exact textual output is compared against files under `expected/`. The Makefile registers the test names that drive this comparison.

## Project Structure
The relevant parts of the project for writing tests are:

| Area | Purpose |
|---|---|
| `sql/` | Input SQL scripts defining setup, data, queries, and assertions |
| `expected/` | Exact expected output files matched line-by-line against the actual regression run |
| `Makefile` | Declares the extension, build objects, and regression test names |
| `README.oracle_fdw` | Documents the extension’s public API, including the dynamic query and PL/SQL call functions used by tests |

```mermaid
graph TB
    subgraph "Regression Inputs"
        SQL_FDW["sql/oracle_fdw.sql"]
        SQL_JOIN["sql/oracle_join.sql"]
    end

    subgraph "Expected Outputs"
        OUT_FDW["expected/oracle_fdw.out"]
        OUT_JOIN["expected/oracle_join.out"]
        OUT_OTHERS["expected/* additional .out files"]
    end

    MAKE["Makefile<br/>REGRESS = oracle_fdw ..."]

    SQL_FDW --> OUT_FDW
    SQL_JOIN --> OUT_JOIN
    MAKE --> SQL_FDW
    MAKE --> SQL_JOIN
```

**Diagram sources**
- [Makefile:1-10](file://Makefile#L1-L10)
- [sql/oracle_fdw.sql:1-20](file://sql/oracle_fdw.sql#L1-L20)
- [sql/oracle_join.sql:1-10](file://sql/oracle_join.sql#L1-L10)

**Section sources**
- [Makefile:1-10](file://Makefile#L1-L10)
- [sql/oracle_fdw.sql:1-20](file://sql/oracle_fdw.sql#L1-L20)
- [sql/oracle_join.sql:1-10](file://sql/oracle_join.sql#L1-L10)

## Core Components
Oracle FDW tests exercise these main capabilities:

| Capability | Primary Test Interface | Typical Use |
|---|---|---|
| Remote DDL and non-result statements | `oracle_execute(server, stmt)` | Create/drop tables, views, packages; gather statistics; perform remote DDL |
| Remote query returning rows | `oracle_query(server, stmt, params)` | Call remote functions that return multiple rows/columns; bulk remote computations |
| Remote scalar value | `oracle_scalar(server, stmt, params)` | Call remote functions returning one value from assignments and conditions |
| Remote function/procedure call with bind parameters | `oracle_call(server, funcname, args...)` | Call remote functions or procedures when you cannot use a plain SELECT-based statement |
| Remote PL/SQL block execution | `oracle_exec(server, block, args...)` | Execute anonymous PL/SQL blocks that assign values to positional bind placeholders |
| Foreign table access | Standard SQL on `CREATE FOREIGN TABLE` objects | Read, join, filter, push down conditions, and compare remote vs local behavior |

Key points for new tests:

- Prefer `sql/` files for structured test suites and `expected/*.out` for stable output.
- Keep setup and teardown inside the same script so tests can be rerun independently.
- Use `BEGIN`/`END;` blocks around transactional logic where rollback behavior matters.
- Use `DO $$BEGIN ... EXCEPTION WHEN OTHERS THEN NULL; END;$$;` blocks to drop remote objects safely before creation.
- For error paths, assert both the `ERROR:` line and any `HINT:` lines produced by the wrapper.

**Section sources**
- [README.oracle_fdw:1-140](file://README.oracle_fdw#L1-L140)
- [sql/oracle_fdw.sql:670-740](file://sql/oracle_fdw.sql#L670-L740)
- [sql/oracle_fdw.sql:764-830](file://sql/oracle_fdw.sql#L764-L830)

## Architecture Overview
A test case generally follows this flow:

```mermaid
sequenceDiagram
    participant Regress as "PostgreSQL Regression Runner"
    participant Script as "sql/oracle_fdw.sql"
    participant PG as "PostgreSQL Server"
    participant Fdw as "oracle_fdw Extension"
    participant Oracle as "Remote Oracle Database"

    Regress->>Script: Run SQL input file
    Script->>PG: CREATE EXTENSION, CREATE SERVER, CREATE USER MAPPING
    Script->>Fdw: oracle_execute('oracle', 'DDL...')
    Fdw->>Oracle: Send DDL statement
    Oracle-->>Fdw: DDL success or failure
    Fdw-->>PG: Return status or raise ERROR
    Script->>PG: SELECT oracle_query(...) / oracle_scalar(...)
    PG->>Fdw: Validate statement type and bind parameters
    Fdw->>Oracle: Execute remote query
    Oracle-->>Fdw: Fetch rows or raise error
    Fdw-->>PG: Return text/setof record or raise ERROR
    Regress-->>Regress: Compare actual output with expected/*.out
```

**Diagram sources**
- [sql/oracle_fdw.sql:1-20](file://sql/oracle_fdw.sql#L1-L20)
- [sql/oracle_fdw.sql:676-740](file://sql/oracle_fdw.sql#L676-L740)
- [sql/oracle_fdw.sql:764-830](file://sql/oracle_fdw.sql#L764-L830)

## Detailed Component Analysis

### Test Case Structure Pattern

#### Setup and Cleanup Pattern
Tests should establish a deterministic environment:

1. Set client messages to reduce noise.
2. Create the extension and update it to the current version.
3. Create the foreign server and user mapping.
4. Drop existing remote objects using exception-safe `DO $$BEGIN ... END;$$;` wrappers.
5. Create required remote tables, views, materialized views, and packages.
6. Gather statistics if remote optimizer behavior affects results.
7. Insert baseline data.
8. Create foreign tables mapping to the remote schema.

```mermaid
flowchart TD
    Start(["Test Start"]) --> Messages["Set client_min_messages"]
    Messages --> Extension["Create and update extension"]
    Extension --> Server["Create server and user mapping"]
    Server --> DropObjects["Drop remote objects in DO blocks"]
    DropObjects --> CreateObjects["Create remote tables, views, packages"]
    CreateObjects --> Stats["Gather statistics if needed"]
    Stats --> Data["Insert baseline data"]
    Data --> ForeignTables["Create foreign tables"]
    ForeignTables --> Tests["Run functional tests"]
    Tests --> Cleanup["Drop temporary remote objects"]
    Cleanup --> End(["Test End"])
```

**Diagram sources**
- [sql/oracle_fdw.sql:1-20](file://sql/oracle_fdw.sql#L1-L20)
- [sql/oracle_fdw.sql:18-55](file://sql/oracle_fdw.sql#L18-L55)
- [sql/oracle_fdw.sql:57-142](file://sql/oracle_fdw.sql#L57-L142)

**Section sources**
- [sql/oracle_fdw.sql:1-20](file://sql/oracle_fdw.sql#L1-L20)
- [sql/oracle_fdw.sql:18-55](file://sql/oracle_fdw.sql#L18-L55)
- [sql/oracle_fdw.sql:57-142](file://sql/oracle_fdw.sql#L57-L142)

#### BEGIN/END Blocks and Transaction Management
Use `BEGIN;` and `COMMIT;` (or explicit rollback scenarios) when testing transaction semantics. Use `DO $$BEGIN ... EXCEPTION WHEN OTHERS THEN NULL; END;$$;` when dropping remote objects that may not exist yet.

Common patterns observed:

- Safe object drops through `DO $$BEGIN ... EXCEPTION WHEN OTHERS THEN NULL; END;$$;`.
- Explicit `BEGIN;` blocks around sequences of calls that must share transaction context.
- Testing rollback behavior by raising an exception inside a `DO $$BEGIN ... END;$$;` block after inserting remote data.
- Testing implicit commit behavior when remote DDL fails because Oracle DDL performs implicit commits.

```mermaid
flowchart TD
    Entry(["Begin Test Block"]) --> TryDrop["Try DROP via oracle_execute"]
    TryDrop --> DropOk{"Drop Succeeded?"}
    DropOk -->|No| IgnoreError["Catch and ignore error"]
    DropOk -->|Yes| CreateObject["Create remote object"]
    IgnoreError --> CreateObject
    CreateObject --> DmlBlock["BEGIN; ... DML ... RAISE EXCEPTION"]
    DmlBlock --> RollbackCheck["Verify remote state was rolled back"]
    RollbackCheck --> Exit(["Exit Block"])
```

**Diagram sources**
- [sql/oracle_fdw.sql:18-55](file://sql/oracle_fdw.sql#L18-L55)
- [sql/oracle_fdw.sql:871-889](file://sql/oracle_fdw.sql#L871-L889)
- [sql/oracle_fdw.sql:892-900](file://sql/oracle_fdw.sql#L892-L900)

**Section sources**
- [sql/oracle_fdw.sql:18-55](file://sql/oracle_fdw.sql#L18-L55)
- [sql/oracle_fdw.sql:871-889](file://sql/oracle_fdw.sql#L871-L889)
- [sql/oracle_fdw.sql:892-900](file://sql/oracle_fdw.sql#L892-L900)

#### Input SQL Statement Patterns
New tests should follow these conventions:

| Scenario | Recommended Pattern |
|---|---|
| Successful remote DDL | `SELECT oracle_execute('oracle', 'DDL statement');` |
| Successful remote query | `SELECT * FROM oracle_query('oracle', 'SELECT ...', ARRAY[...]) AS q(col1 type, col2 type);` |
| Successful scalar call | `SELECT oracle_scalar('oracle', 'SELECT func(:1) FROM dual', ARRAY['value']);` |
| Function/procedure call | `SELECT oracle_call('oracle', 'schema.func', arg1, arg2);` |
| PL/SQL block | `SELECT oracle_exec('oracle', 'BEGIN :p0 := expr; END;', arg);` |
| Error condition | Add a statement whose expected output is an `ERROR:` line followed by any `HINT:` lines |
| Transaction rollback | Wrap DML and a deliberate exception in `BEGIN; ... EXCEPTION ... END;$$;` |
| Conditional remote object creation | Use `DO $$BEGIN ... EXCEPTION WHEN OTHERS THEN NULL; END;$$;` before `CREATE OR REPLACE` |

**Section sources**
- [sql/oracle_fdw.sql:676-740](file://sql/oracle_fdw.sql#L676-L740)
- [sql/oracle_fdw.sql:764-830](file://sql/oracle_fdw.sql#L764-L830)
- [sql/oracle_fdw.sql:871-900](file://sql/oracle_fdw.sql#L871-L900)

### Testing Dynamic Query Functions

#### `oracle_query`
Use `oracle_query` when the remote statement returns a set of rows. Important behaviors to cover:

- Column definition list at the call site must match the number and types returned by Oracle.
- Multiple columns are supported when declared in the column alias list.
- Binding parameters with `ARRAY[...]` works positionally.
- Filtering with `LIMIT` interacts with the value-per-call set-returning semantics.
- Errors during fetch propagate as errors rather than silently skipping rows.

```mermaid
flowchart TD
    Start(["Call oracle_query"]) --> Validate["Validate statement is a query"]
    Validate --> Bind["Bind positional parameters :1, :2, ..."]
    Bind --> Execute["Execute remote query"]
    Execute --> Fetch["Fetch rows according to column definition list"]
    Fetch --> Success{"Fetch succeeded?"}
    Success -->|Yes| ReturnRows["Return rows to caller"]
    Success -->|No| RaiseFetchError["Raise fetch error"]
    ReturnRows --> End(["End"])
    RaiseFetchError --> End
```

**Diagram sources**
- [sql/oracle_fdw.sql:686-743](file://sql/oracle_fdw.sql#L686-L743)

**Section sources**
- [sql/oracle_fdw.sql:676-743](file://sql/oracle_fdw.sql#L676-L743)

#### `oracle_scalar`
Use `oracle_scalar` when the remote statement returns exactly one value. Important behaviors to cover:

- Only the first column of the first row is read.
- Later columns and later rows are ignored.
- Whitespace, comments, and simple leading SQL variations are accepted.
- Non-query statements such as `DELETE` are rejected.
- Bind parameter validation includes missing parameters, extra parameters, named placeholders, non-consecutive placeholders, and quoted string literals containing placeholder-like text.
- A NULL result is valid and returned as PostgreSQL `NULL`.

```mermaid
flowchart TD
    Start(["Call oracle_scalar"]) --> Validate["Validate statement is a query"]
    Validate --> Bind["Bind positional parameters"]
    Bind --> Execute["Execute remote query"]
    Execute --> FirstRow["Fetch first row"]
    FirstRow --> FirstColumn["Read first column only"]
    FirstColumn --> Done["Return first column as text or NULL"]
```

**Diagram sources**
- [sql/oracle_fdw.sql:690-722](file://sql/oracle_fdw.sql#L690-L722)

**Section sources**
- [sql/oracle_fdw.sql:690-722](file://sql/oracle_fdw.sql#L690-L722)

### Testing PL/SQL Call Functions

#### `oracle_call`
Use `oracle_call` for remote functions or procedures that modify data or cannot be expressed as a simple SELECT query.

Patterns to test:

- Calling a remote function with arguments.
- Handling NULL arguments.
- Rolling back DML performed by a function when the surrounding PostgreSQL transaction aborts.
- Rejecting invalid function names, too many name segments, trailing dots, and quoted identifier segments.
- Using `oracle_exec` for complex function names or when you need full PL/SQL control.

```mermaid
flowchart TD
    Start(["Call oracle_call"]) --> ParseName["Parse function name segments"]
    ParseName --> NameValid{"Name valid?"}
    NameValid -->|No| RejectName["Reject with error and hint"]
    NameValid -->|Yes| BindArgs["Bind variadic arguments"]
    BindArgs --> Execute["Execute remote function/procedure"]
    Execute --> Result["Return result or status"]
```

**Diagram sources**
- [sql/oracle_fdw.sql:764-830](file://sql/oracle_fdw.sql#L764-L830)

**Section sources**
- [sql/oracle_fdw.sql:764-830](file://sql/oracle_fdw.sql#L764-L830)

#### `oracle_exec`
Use `oracle_exec` for anonymous PL/SQL blocks that assign values to positional bind placeholders.

Patterns to test:

- Assigning to `:p0`, which is the return placeholder.
- Reading input from `:p1`, `:p2`, etc.
- Mixed-case placeholder names being normalized.
- Quoted literal strings containing placeholder-like text.
- Missing `:p0` assignment should produce an error with a hint to use `oracle_execute`.
- Named placeholders other than positional ones should be rejected.
- Parameter count mismatches between bind variables and supplied arguments.

```mermaid
flowchart TD
    Start(["Call oracle_exec"]) --> ValidateBlock["Validate block uses :p0 and positional :p1, :p2, ..."]
    ValidateBlock --> ParamCount{"Parameter count matches?"}
    ParamCount -->|No| RejectParams["Reject with parameter mismatch error"]
    ParamCount -->|Yes| ExecuteBlock["Execute PL/SQL block"]
    ExecuteBlock --> HasP0{":p0 assigned?"}
    HasP0 -->|No| RejectNoResult["Reject and hint to use oracle_execute"]
    HasP0 -->|Yes| ReturnResult["Return :p0 value"]
```

**Diagram sources**
- [sql/oracle_fdw.sql:809-829](file://sql/oracle_fdw.sql#L809-L829)

**Section sources**
- [sql/oracle_fdw.sql:809-829](file://sql/oracle_fdw.sql#L809-L829)

### Testing Foreign Table Operations
Foreign table tests should verify:

- Correct column mapping between PostgreSQL types and Oracle types.
- Handling of missing columns, extra columns, and type conversion failures.
- Join pushdown behavior versus local evaluation.
- EXPLAIN output expectations when joins are pushed down or not pushed down.
- System column and whole-row references that are intentionally not pushed down.
- Ordering, filtering, aggregation, outer joins, cross joins, semi-joins, anti-joins, and CTEs.

The join test file demonstrates the pattern of pairing `EXPLAIN (COSTS off)` queries with their corresponding result queries and grouping them into “should be pushed down” and “should not be pushed down” sections.

**Section sources**
- [sql/oracle_join.sql:1-120](file://sql/oracle_join.sql#L1-L120)

### Expected Output Formatting

#### File Naming
Each input SQL file registered in `Makefile` has a matching `.out` file under `expected/`:

| Input | Expected Output |
|---|---|
| `sql/oracle_fdw.sql` | `expected/oracle_fdw.out` |
| `sql/oracle_join.sql` | `expected/oracle_join.out` |
| Other registered test names | Corresponding `expected/<name>.out` files |

#### Line-by-Line Matching
The regression framework compares the actual output line-by-line with the expected file. This means:

- Every SQL statement in the input should have a corresponding output line.
- Blank lines in the expected output matter.
- `ERROR:` and `HINT:` lines must match exactly.
- Multi-line statements in SQL become multi-line output only when the database actually prints multi-line output.
- Comments and setup commands like `SET client_min_messages` appear in the expected output as they do in the input.

#### Handling Multi-line Outputs
When the remote operation produces multi-line output, preserve the exact indentation and line breaks. The existing `expected/oracle_fdw.out` shows multi-line `oracle_execute` outputs and multi-line setup blocks.

#### Handling Large Result Sets
For large result sets:

- Sort the results explicitly with `ORDER BY` when determinism matters.
- Avoid relying on implicit ordering from Oracle unless the test does not depend on row order.
- Use `LIMIT` carefully with `oracle_query`, because its semantics are value-per-call set-returning.
- If the test only needs counts or aggregates, prefer those over printing large tables.

**Section sources**
- [expected/oracle_fdw.out:1-200](file://expected/oracle_fdw.out#L1-L200)
- [sql/oracle_join.sql:1-120](file://sql/oracle_join.sql#L1-L120)

### Best Practices for Test Isolation, Data Cleanup, and Transactions

#### Test Isolation
- Each test script should create its own remote objects and foreign tables.
- Use unique object names when adding new tests, or reuse existing shared objects only when necessary.
- Do not assume another test left data behind.
- Reset session-level settings such as `client_min_messages` at the start of a test file.

#### Data Cleanup
- Use safe `DO $$BEGIN ... EXCEPTION WHEN OTHERS THEN NULL; END;$$;` blocks before creating or replacing remote objects.
- Drop temporary tables with `PURGE` where appropriate.
- After tests that insert remote data, either leave clean state or explicitly delete inserted rows.

#### Transaction Management
- Use `BEGIN;` blocks around sequences that must roll back together.
- Test both successful commits and explicit rollbacks caused by exceptions.
- Be aware that remote DDL can implicitly commit in Oracle, so test the interaction between PostgreSQL transactions and Oracle DDL.

**Section sources**
- [sql/oracle_fdw.sql:18-55](file://sql/oracle_fdw.sql#L18-L55)
- [sql/oracle_fdw.sql:871-900](file://sql/oracle_fdw.sql#L871-L900)

### Error Path and Exception Handling Testing

Test these categories:

| Category | What to Assert |
|---|---|
| Invalid statement type for `oracle_scalar` | `ERROR:` indicating the statement is not a query |
| Missing bind parameters | `ERROR:` about insufficient bind parameters |
| Extra bind parameters | `ERROR:` about parameter count mismatch |
| Named placeholders | `ERROR:` rejecting named placeholders in favor of positional ones |
| Non-consecutive placeholders | `ERROR:` requiring consecutive positional placeholders |
| Column definition list mismatch for `oracle_query` | `ERROR:` about wrong number of columns |
| Fetch errors during `oracle_query` | `ERROR:` mentioning fetch failure |
| Missing `:p0` in `oracle_exec` | `ERROR:` plus `HINT:` suggesting `oracle_execute` |
| Invalid function names in `oracle_call` | `ERROR:` plus `HINT:` about naming rules |
| User mapping or privilege issues | `ERROR:` about missing mappings or privileges |
| Encoding problems | `ERROR:` about invalid byte sequences |

**Section sources**
- [expected/oracle_fdw.out:1090-1180](file://expected/oracle_fdw.out#L1090-L1180)
- [expected/oracle_fdw.out:1220-1250](file://expected/oracle_fdw.out#L1220-L1250)
- [expected/oracle_fdw.out:1380-1463](file://expected/oracle_fdw.out#L1380-L1463)

### Adding New Test Cases

#### Step 1: Choose the Right Test File
- Extend `sql/oracle_fdw.sql` for general functionality covering servers, mappings, dynamic query functions, PL/SQL calls, and foreign tables.
- Extend `sql/oracle_join.sql` for join pushdown, EXPLAIN behavior, and complex query plans.
- Create a new `sql/<name>.sql` and corresponding `expected/<name>.out` only when the test suite grows large enough to justify separation.

#### Step 2: Add Setup Code
Add setup code near the top of the file or in a clearly marked section:

1. Ensure the extension and server are present.
2. Drop and recreate any remote objects required by the new scenario.
3. Insert deterministic test data.
4. Create or alter foreign tables if the new feature depends on column definitions.

#### Step 3: Add Assertions
Group related assertions under clear comments:

- Successful operations.
- Error conditions.
- Edge cases such as empty results, NULLs, special characters, and large inputs.
- Performance-relevant behavior such as EXPLAIN output or pushdown decisions.

#### Step 4: Update Expected Output
After running the regression suite, regenerate the expected output file. The standard way is to run the regression test for the affected suite and copy the generated output into the expected directory.

Important rules:

- Do not edit expected output manually unless you understand why the actual output changed.
- Confirm that every added SQL statement appears in the expected output.
- Preserve blank lines and indentation.
- Re-run the regression test after updating the expected file to confirm no unexpected differences remain.

#### Step 5: Verify Across Scenarios
At minimum, add:

- One successful path.
- One error path.
- One edge case involving NULLs, empty strings, or unusual bind parameters.
- One transaction-related case if the feature changes commit/rollback behavior.

**Section sources**
- [sql/oracle_fdw.sql:670-900](file://sql/oracle_fdw.sql#L670-L900)
- [expected/oracle_fdw.out:1010-1463](file://expected/oracle_fdw.out#L1010-L1463)

### Handling Different Oracle Versions and Conditional Logic

The current test files do not contain explicit Oracle version checks. Instead, they rely on a real Oracle backend configured through the foreign server. When adding version-sensitive tests:

1. **Prefer capability detection**: Use remote metadata or a small test query to detect whether a feature exists.
2. **Wrap unsupported features**: Put version-dependent tests in `DO $$BEGIN ... EXCEPTION WHEN OTHERS THEN NULL; END;$$;` blocks so older Oracle servers skip failures gracefully.
3. **Avoid hard-coded version assumptions**: Do not assume a specific Oracle release unless the test is explicitly designed for that release.
4. **Document assumptions**: Comment why a test requires a particular Oracle capability.
5. **Fail fast for missing infrastructure**: If the Oracle connection itself is unavailable, the regression runner will report connection or execution errors; do not mask those with blanket exception handlers.

Example approach:

```text
DO $$BEGIN
   -- Test a feature that may not exist on all Oracle versions
   SELECT oracle_scalar('oracle', 'SELECT some_optional_function() FROM dual');
EXCEPTION WHEN OTHERS THEN
   NULL;
END;$$;
```

This pattern keeps the test file runnable across environments while still recording expected behavior where the feature is available.

**Section sources**
- [sql/oracle_fdw.sql:18-55](file://sql/oracle_fdw.sql#L18-L55)
- [README.oracle_fdw:1-140](file://README.oracle_fdw#L1-L140)

### Guidelines for Performance Considerations in Tests

Tests are primarily correctness tests, but they should avoid unnecessary performance risk:

- Use small, deterministic datasets.
- Avoid unbounded remote scans.
- Use `LIMIT` where appropriate with `oracle_query`.
- Use `EXPLAIN (COSTS off)` only when verifying plan shape, not timing.
- Do not include sleep-based waits or time-dependent assertions.
- Keep join tests focused on pushdown behavior rather than benchmarking throughput.
- If a test exercises performance-sensitive behavior, isolate it in its own test file and document why it is different from ordinary regression tests.

[No sources needed since this section provides general guidance]

## Dependency Analysis

```mermaid
graph LR
    REGRESS["PostgreSQL Regression Framework"]
    MAKE["Makefile"]
    SQL_FDW["sql/oracle_fdw.sql"]
    SQL_JOIN["sql/oracle_join.sql"]
    OUT_FDW["expected/oracle_fdw.out"]
    OUT_JOIN["expected/oracle_join.out"]
    EXT["oracle_fdw extension"]
    ORACLE["Remote Oracle database"]

    REGRESS --> MAKE
    MAKE --> SQL_FDW
    MAKE --> SQL_JOIN
    REGRESS --> SQL_FDW
    REGRESS --> SQL_JOIN
    SQL_FDW --> EXT
    SQL_JOIN --> EXT
    EXT --> ORACLE
    REGRESS --> OUT_FDW
    REGRESS --> OUT_JOIN
```

**Diagram sources**
- [Makefile:1-10](file://Makefile#L1-L10)
- [sql/oracle_fdw.sql:1-20](file://sql/oracle_fdw.sql#L1-L20)
- [sql/oracle_join.sql:1-10](file://sql/oracle_join.sql#L1-L10)

**Section sources**
- [Makefile:1-10](file://Makefile#L1-L10)

## Performance Considerations
- Keep test data small and deterministic.
- Avoid tests that depend on optimizer statistics unless the test explicitly gathers them.
- Separate correctness tests from performance benchmarks.
- Use EXPLAIN-only tests to validate pushdown behavior without executing large result sets.
- Do not measure execution time in regression tests.
- Limit remote round-trips by combining related operations in a single script.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide

### Common Problems

| Problem | Likely Cause | Resolution |
|---|---|---|
| Unexpected output diff | Added SQL without updating expected output | Regenerate or update `expected/<test>.out` |
| Missing `ERROR:` line | Statement did not fail as expected | Check bind parameters, statement type, and remote object existence |
| `oracle_exec` complains about `:p0` | Block does not assign the return placeholder | Assign `:p0` or use `oracle_execute` |
| `oracle_call` rejects function name | Function name contains quotes or too many segments | Use simpler names or switch to `oracle_exec` |
| Bind variable errors | Placeholder numbering or count is wrong | Use consecutive positional placeholders `:1`, `:2`, ... |
| Transaction rollback not observed | Remote DDL committed implicitly or test scope is wrong | Review Oracle DDL behavior and wrap DML in proper `BEGIN;` blocks |
| Oracle connection fails | Environment or credentials are missing | Verify server options, user mapping, and Oracle client configuration |

### Debugging Tips

- Run the failing test file directly with `psql` to inspect intermediate state.
- Reduce the test to the smallest failing statement.
- Compare the generated actual output with the expected output to identify the first differing line.
- Add comments above failing statements describing the intended error message.
- Use `oracle_diag` only for manual diagnostics; do not assert its output in regression tests unless the environment is stable.

**Section sources**
- [expected/oracle_fdw.out:1090-1463](file://expected/oracle_fdw.out#L1090-L1463)
- [README.oracle_fdw:1-140](file://README.oracle_fdw#L1-L140)

## Conclusion
New Oracle FDW test cases should follow the established pattern: deterministic setup, clear separation of successful and error paths, robust cleanup with exception-safe blocks, and precise expected output. For dynamic query functions, validate statement type, bind parameters, column definitions, and fetch behavior. For PL/SQL call functions, validate function name parsing, placeholder usage, parameter counts, and transaction rollback semantics. For foreign tables, verify type mapping, joins, pushdown behavior, and EXPLAIN expectations. Always regenerate and review expected output files, keep tests isolated, and avoid hidden dependencies on Oracle version or remote state.