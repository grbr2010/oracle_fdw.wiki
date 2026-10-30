# Data Modification Operations

<cite>
**Referenced Files in This Document**
- [README.oracle_fdw](file://README.oracle_fdw)
- [REVIEW_feature-oracle-query.md](file://REVIEW_feature-oracle-query.md)
- [CHANGELOG](file://CHANGELOG)
- [sql/oracle_fdw.sql](file://sql/oracle_fdw.sql)
- [expected/oracle_fdw.out](file://expected/oracle_fdw.out)
- [oracle_fdw.c](file://oracle_fdw.c)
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
This document explains data modification operations on Oracle foreign tables through the `oracle_fdw` PostgreSQL extension. It covers INSERT, UPDATE, and DELETE statements executed against Oracle tables via PostgreSQL foreign tables, including:

- DML syntax supported by PostgreSQL and how `oracle_fdw` translates it to remote Oracle statements.
- RETURNING clause behavior for retrieving affected rows.
- Transaction semantics and how changes are committed to Oracle.
- Performance characteristics of bulk versus row-by-row modifications, including COPY and batch-oriented strategies.
- Error handling patterns for constraint violations, connection failures, partial updates, unsupported features, and trigger-related limitations.
- Complex update scenarios involving subqueries, joins with local tables, and conditional modifications.
- Monitoring and optimization guidance using EXPLAIN analysis and query plan inspection.

The implementation is a PostgreSQL Foreign Data Wrapper that deparses or constructs Oracle SQL, binds parameters, executes one row at a time for INSERT/UPDATE/DELETE, and optionally retrieves values through an Oracle RETURNING clause.

## Project Structure
The relevant repository content for DML documentation includes:

- Source code implementing the FDW callbacks and DML logic.
- Installation and test scripts defining sample Oracle tables and expected regression output.
- Documentation and review notes describing dynamic query functions and transaction behavior.

```mermaid
graph TB
    PG["PostgreSQL Server"]
    FDW["oracle_fdw Extension<br/>FDW Callbacks"]
    OCI["Oracle Client Library"]
    ORA["Oracle Database"]
    TESTS["Regression Tests<br/>SQL and Expected Output"]

    PG --> FDW
    FDW --> OCI
    OCI --> ORA
    PG --> TESTS
    TESTS --> FDW
```

**Diagram sources**
- [oracle_fdw.c:432-476](file://oracle_fdw.c#L432-L476)
- [sql/oracle_fdw.sql:1-60](file://sql/oracle_fdw.sql#L1-L60)
- [expected/oracle_fdw.out:233-560](file://expected/oracle_fdw.out#L233-L560)

**Section sources**
- [oracle_fdw.c:432-476](file://oracle_fdw.c#L432-L476)
- [sql/oracle_fdw.sql:1-60](file://sql/oracle_fdw.sql#L1-L60)
- [expected/oracle_fdw.out:233-560](file://expected/oracle_fdw.out#L233-L560)

## Core Components
The DML path uses several FDW entry points and helper routines:

| Component | Responsibility |
|---|---|
| `IsForeignRelUpdatable` | Declares the foreign relation as updatable for INSERT, UPDATE, and DELETE. |
| `PlanForeignModify` | Builds the remote Oracle statement, parameter list, RETURNING columns, and WHERE clauses based on primary keys. |
| `BeginForeignModify` | Connects to Oracle, prepares the statement, resolves resjunk columns, and creates short-lived memory context. |
| `BeginForeignInsert` | Initializes state for direct COPY-style inserts into a foreign table. |
| `ExecForeignInsert` | Binds new-row values and executes one INSERT per tuple. |
| `ExecForeignUpdate` | Binds updated column values and old primary key values, then executes one UPDATE per tuple. |
| `ExecForeignDelete` | Binds old primary key values and executes one DELETE per tuple. |
| `setModifyParameters` | Converts PostgreSQL datums into Oracle bind values for both new and old tuples. |
| `buildInsertQuery` | Generates the remote INSERT column list and value placeholders. |
| `buildUpdateQuery` | Generates the remote UPDATE SET list from explicitly targeted columns. |
| `appendReturningClause` | Appends the RETURNING list and binds result columns back into Oracle arrays. |

```mermaid
classDiagram
    class ModifyTable {
        +operation
        +returningLists
        +onConflictAction
    }

    class FDWCallbacks {
        +IsForeignRelUpdatable()
        +PlanForeignModify()
        +BeginForeignModify()
        +BeginForeignInsert()
        +ExecForeignInsert()
        +ExecForeignUpdate()
        +ExecForeignDelete()
        +EndForeignModify()
    }

    class QueryBuilders {
        +buildInsertQuery()
        +buildUpdateQuery()
        +appendReturningClause()
    }

    class ParameterBinder {
        +setModifyParameters()
    }

    ModifyTable --> FDWCallbacks : "drives execution"
    FDWCallbacks --> QueryBuilders : "uses"
    FDWCallbacks --> ParameterBinder : "uses"
```

**Diagram sources**
- [oracle_fdw.c:2140-2409](file://oracle_fdw.c#L2140-L2409)
- [oracle_fdw.c:2427-2807](file://oracle_fdw.c#L2427-L2807)
- [oracle_fdw.c:6680-7045](file://oracle_fdw.c#L6680-L7045)

**Section sources**
- [oracle_fdw.c:2140-2409](file://oracle_fdw.c#L2140-L2409)
- [oracle_fdw.c:2427-2807](file://oracle_fdw.c#L2427-L2807)
- [oracle_fdw.c:6680-7045](file://oracle_fdw.c#L6680-L7045)

## Architecture Overview
The DML lifecycle proceeds through PostgreSQL planning and execution, with `oracle_fdw` constructing and executing Oracle statements over an OCI session.

```mermaid
sequenceDiagram
    participant Client as "PostgreSQL Client"
    participant Planner as "Planner"
    participant Executor as "Executor"
    participant FDW as "oracle_fdw"
    participant Session as "Oracle Session"
    participant Remote as "Oracle Server"

    Client->>Planner: "INSERT / UPDATE / DELETE"
    Planner->>FDW: "PlanForeignModify"
    FDW->>FDW: "Build remote SQL and parameters"
    FDW-->>Planner: "Serialized plan state"
    Planner->>Executor: "Modified scan plan"
    Executor->>FDW: "BeginForeignModify / BeginForeignInsert"
    FDW->>Session: "Connect and prepare statement"
    loop "For each input tuple"
        Executor->>FDW: "ExecForeignInsert / ExecForeignUpdate / ExecForeignDelete"
        FDW->>Session: "Bind parameters"
        Session->>Remote: "Execute INSERT / UPDATE / DELETE"
        Remote-->>Session: "Affected row count"
        alt "RETURNING requested"
            Remote-->>Session: "Returned column values"
            Session-->>FDW: "Convert to PostgreSQL arrays"
        end
    end
    Executor->>FDW: "EndForeignModify"
    FDW->>Session: "Close prepared statement"
```

**Diagram sources**
- [oracle_fdw.c:2140-2409](file://oracle_fdw.c#L2140-L2409)
- [oracle_fdw.c:2427-2807](file://oracle_fdw.c#L2427-L2807)
- [oracle_fdw.c:6680-7045](file://oracle_fdw.c#L6680-L7045)

## Detailed Component Analysis

### INSERT Behavior
- All columns defined in the PostgreSQL foreign table are sent to Oracle unless they map beyond the end of the remote table.
- Column types are validated before building the INSERT statement.
- Each INSERT is executed per input tuple; there is no single multi-row Oracle INSERT constructed by this wrapper.
- RETURNING supports individual columns, whole-row references, and expressions derived from returned columns, subject to type restrictions.
- LONG and LONG RAW columns cannot be used in RETURNING or with AFTER triggers.
- `INSERT ... ON CONFLICT` is not supported.

Key implementation details:

- The planner builds an INSERT statement listing all mapped columns and adds bind parameters for each column.
- Execution binds values from the new tuple slot, converting dates, timestamps, intervals, UUIDs, booleans, LOBs, and geometry as needed.
- After execution, the wrapper checks that exactly one row was inserted; otherwise it reports an error indicating the unexpected row count.
- RETURNING results are converted into PostgreSQL arrays for each used column.

```mermaid
flowchart TD
    Start(["INSERT"]) --> Plan["PlanForeignModify builds INSERT"]
    Plan --> ValidateTypes["Validate Oracle column types"]
    ValidateTypes --> BindValues["Bind new tuple values"]
    BindValues --> Execute["Execute remote INSERT"]
    Execute --> CheckRows{"Exactly one row inserted?"}
    CheckRows -->|No| Error["Report unexpected row count"]
    CheckRows -->|Yes| Returning{"RETURNING requested?"}
    Returning -->|No| End(["Done"])
    Returning -->|Yes| Convert["Convert returned columns to PostgreSQL arrays"]
    Convert --> End
```

**Diagram sources**
- [oracle_fdw.c:2364-2372](file://oracle_fdw.c#L2364-L2372)
- [oracle_fdw.c:2659-2708](file://oracle_fdw.c#L2659-L2708)
- [oracle_fdw.c:6899-6964](file://oracle_fdw.c#L6899-L6964)
- [oracle_fdw.c:7020-7045](file://oracle_fdw.c#L7020-L7045)

**Section sources**
- [oracle_fdw.c:2140-2409](file://oracle_fdw.c#L2140-L2409)
- [oracle_fdw.c:2659-2708](file://oracle_fdw.c#L2659-L2708)
- [oracle_fdw.c:6899-6964](file://oracle_fdw.c#L6899-L6964)
- [oracle_fdw.c:7020-7045](file://oracle_fdw.c#L7020-L7045)

### UPDATE Behavior
- UPDATE targets only the columns explicitly listed in the UPDATE statement.
- If BEFORE ROW UPDATE triggers exist, the wrapper sends all columns to ensure trigger-modified non-target columns are propagated.
- The WHERE clause uses primary key columns marked with the `key` option; at least one such column must be specified for UPDATE or DELETE.
- If none of the UPDATE target columns map to an Oracle column, the wrapper raises an error before execution.
- RETURNING works similarly to INSERT, with the same LONG/LONG RAW restrictions.
- The wrapper enforces that exactly one row is updated; if the remote operation affects zero or multiple rows, an error is raised.

```mermaid
flowchart TD
    Start(["UPDATE"]) --> DetermineTargets["Determine explicitly targeted columns"]
    DetermineTargets --> BeforeTriggers{"BEFORE UPDATE triggers?"}
    BeforeTriggers -->|Yes| SendAll["Send all columns"]
    BeforeTriggers -->|No| SendTargets["Send only targeted columns"]
    SendAll --> BuildWhere["Build WHERE from primary keys"]
    SendTargets --> BuildWhere
    BuildWhere --> ValidateColumns{"Any Oracle column modified?"}
    ValidateColumns -->|No| Error["Error: no Oracle column modified"]
    ValidateColumns -->|Yes| BindAndExecute["Bind and execute remote UPDATE"]
    BindAndExecute --> CheckRows{"Exactly one row updated?"}
    CheckRows -->|No| RowCountError["Report unexpected row count"]
    CheckRows -->|Yes| Returning{"RETURNING requested?"}
    Returning -->|Yes| ConvertReturn["Convert returned columns"]
    Returning -->|No| End(["Done"])
    ConvertReturn --> End
```

**Diagram sources**
- [oracle_fdw.c:2245-2290](file://oracle_fdw.c#L2245-L2290)
- [oracle_fdw.c:2380-2409](file://oracle_fdw.c#L2380-L2409)
- [oracle_fdw.c:2708-2758](file://oracle_fdw.c#L2708-L2758)
- [oracle_fdw.c:6957-7013](file://oracle_fdw.c#L6957-L7013)

**Section sources**
- [oracle_fdw.c:2245-2290](file://oracle_fdw.c#L2245-L2290)
- [oracle_fdw.c:2380-2409](file://oracle_fdw.c#L2380-L2409)
- [oracle_fdw.c:2708-2758](file://oracle_fdw.c#L2708-L2758)
- [oracle_fdw.c:6957-7013](file://oracle_fdw.c#L6957-L7013)

### DELETE Behavior
- DELETE removes rows matching the primary key columns.
- LIKE UPDATE, it expects exactly one affected row.
- RETURNING can retrieve deleted column values when requested, subject to the same type restrictions.

```mermaid
flowchart TD
    Start(["DELETE"]) --> BuildWhere["Build WHERE from primary keys"]
    BuildWhere --> BindOldKeys["Bind old primary key values"]
    BindOldKeys --> Execute["Execute remote DELETE"]
    Execute --> CheckRows{"Exactly one row removed?"}
    CheckRows -->|No| Error["Report unexpected row count"]
    CheckRows -->|Yes| Returning{"RETURNING requested?"}
    Returning -->|Yes| ConvertReturn["Convert returned columns"]
    Returning -->|No| End(["Done"])
    ConvertReturn --> End
```

**Diagram sources**
- [oracle_fdw.c:2372-2409](file://oracle_fdw.c#L2372-L2409)
- [oracle_fdw.c:2758-2797](file://oracle_fdw.c#L2758-L2797)

**Section sources**
- [oracle_fdw.c:2372-L2409](file://oracle_fdw.c#L2372-L2409)
- [oracle_fdw.c:2758-L2797](file://oracle_fdw.c#L2758-L2797)

### RETURNING Clause Support
RETURNING behavior is determined during planning:

- If an AFTER trigger exists for the command, all mapped columns are marked as used.
- Otherwise, the planner extracts variables from the RETURNING list.
- Whole-row references cause all columns to be used.
- LONG and LONG RAW columns are rejected in RETURNING and with triggers.
- XMLTYPE columns are wrapped with a CLOB conversion function when included in RETURNING.
- Returned values are bound into Oracle arrays and later converted to PostgreSQL arrays.

```mermaid
flowchart TD
    Start(["RETURNING processing"]) --> HasTrigger{"AFTER trigger present?"}
    HasTrigger -->|Yes| MarkAll["Mark all mapped columns as used"]
    HasTrigger -->|No| ExtractVars["Extract variables from RETURNING list"]
    ExtractVars --> WholeRow{"Whole-row reference?"}
    WholeRow -->|Yes| MarkAll
    WholeRow -->|No| MarkUsed["Mark referenced columns as used"]
    MarkAll --> ValidateLong["Reject LONG/LONG RAW"]
    MarkUsed --> ValidateLong
    ValidateLong --> AppendReturning["Append RETURNING clause"]
    AppendReturning --> BindResults["Bind returned values to arrays"]
```

**Diagram sources**
- [oracle_fdw.c:2297-2380](file://oracle_fdw.c#L2297-L2380)
- [oracle_fdw.c:7020-7045](file://oracle_fdw.c#L7020-L7045)

**Section sources**
- [oracle_fdw.c:2297-2380](file://oracle_fdw.c#L2297-L2380)
- [oracle_fdw.c:7020-7045](file://oracle_fdw.c#L7020-L7045)

### Transaction Semantics
Changes made through ordinary foreign table DML participate in the PostgreSQL transaction. When the transaction commits, the remote Oracle changes commit; on rollback, they roll back.

Important behaviors observed in the code and tests:

- Read-only transactions prevent remote DML and do not keep connections open for modification.
- Dynamic functions like `oracle_execute`, `oracle_query`, and `oracle_scalar` set a per-connection flag indicating that Oracle data has been modified.
- The wrapper rejects closing connections while a transaction with active Oracle DML is still open.
- Subtransaction handling tracks the current PostgreSQL transaction nesting level when connecting, so savepoints correspond to nested transactions.
- A known issue in earlier versions caused the first remote call inside a subtransaction to use a hardcoded nesting level, potentially bypassing savepoint rollback; recent changelog entries indicate fixes related to rollback to savepoint and per-connection tracking.

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Open : "Start transaction"
    Open --> Modified : "Execute INSERT / UPDATE / DELETE"
    Modified --> Committed : "COMMIT"
    Modified --> RolledBack : "ROLLBACK"
    Open --> RolledBack : "ROLLBACK"
    Committed --> Idle
    RolledBack --> Idle
```

**Diagram sources**
- [oracle_fdw.c:2427-2494](file://oracle_fdw.c#L2427-L2494)
- [expected/oracle_fdw.out:1531-1684](file://expected/oracle_fdw.out#L1531-L1684)
- [CHANGELOG:1-120](file://CHANGELOG#L1-L120)

**Section sources**
- [oracle_fdw.c:2427-2494](file://oracle_fdw.c#L2427-L2494)
- [expected/oracle_fdw.out:1531-1684](file://expected/oracle_fdw.out#L1531-L1684)
- [CHANGELOG:1-120](file://CHANGELOG#L1-L120)

### Error Handling Patterns
The wrapper distinguishes between planning errors, runtime errors, and remote Oracle errors.

Common patterns:

| Scenario | Behavior |
|---|---|
| Missing primary key columns for UPDATE or DELETE | Planning error indicating that at least one column must be marked as the primary key. |
| `INSERT ... ON CONFLICT` | Planning error because the feature is not supported. |
| UPDATE modifies no Oracle columns | Planning error stating that no Oracle column was modified. |
| Unexpected number of affected rows | Runtime error reporting the actual number of rows changed instead of one. |
| Constraint violation on Oracle | Remote Oracle error propagates through the FDW; application logic should inspect the error message and detail. |
| Connection failure | OCI-level failures surface as FDW errors; the wrapper closes statements where possible to avoid leaking remote cursors. |
| LONG/LONG RAW in RETURNING or triggers | Planning error rejecting these types for RETURNING and trigger paths. |
| Embedded NUL byte in returned text | Error rejecting the value and suggesting remote cleanup. |

```mermaid
flowchart TD
    Start(["DML execution"]) --> PlanErrors["Planning validations"]
    PlanErrors --> RuntimeErrors["Per-tuple execution"]
    RuntimeErrors --> RemoteErrors["Remote Oracle errors"]
    PlanErrors --> Done["Continue or fail early"]
    RuntimeErrors --> Done
    RemoteErrors --> Done
```

**Diagram sources**
- [oracle_fdw.c:2140-2154](file://oracle_fdw.c#L2140-L2154)
- [oracle_fdw.c:2204-2208](file://oracle_fdw.c#L2204-L2208)
- [oracle_fdw.c:2708-2797](file://oracle_fdw.c#L2708-L2797)
- [oracle_fdw.c:7008-7013](file://oracle_fdw.c#L7008-L7013)

**Section sources**
- [oracle_fdw.c:2140-2154](file://oracle_fdw.c#L2140-L2154)
- [oracle_fdw.c:2204-2208](file://oracle_fdw.c#L2204-L2208)
- [oracle_fdw.c:2708-2797](file://oracle_fdw.c#L2708-L2797)
- [oracle_fdw.c:7008-7013](file://oracle_fdw.c#L7008-L7013)

### Complex Updates Involving Subqueries, Joins, and Conditional Modifications
The wrapper pushes down WHERE conditions and required columns to Oracle, but does not push down joins for UPDATE or DELETE.

Observed behavior:

- Simple subqueries in WHERE clauses are pushed down as parameterized conditions.
- Local joins can be used in SELECT statements; for UPDATE/DELETE, join logic is not pushed down, so the executor must resolve rows locally first.
- Conditional modifications are supported as long as the condition can be represented as a remote WHERE clause.
- Whole-row references in RETURNING are supported.
- EXPLAIN output shows the generated Oracle query and, when available, the Oracle query plan.

Examples from regression tests demonstrate:

- UPDATE with a subquery in WHERE and RETURNING returning computed expressions and columns.
- Whole-row INSERT, UPDATE, and DELETE with RETURNING.
- EXPLAIN output for UPDATE showing the remote statement and the FOR UPDATE select used to identify rows.

```mermaid
flowchart TD
    Start(["Complex UPDATE"]) --> Deparse["Deparse WHERE and RETURNING"]
    Deparse --> Pushdown{"Condition pushable?"}
    Pushdown -->|Yes| RemoteScan["Remote SELECT FOR UPDATE"]
    Pushdown -->|No| LocalFilter["Local filtering after fetch"]
    RemoteScan --> ExecuteDML["Execute per-row UPDATE"]
    LocalFilter --> ExecuteDML
    ExecuteDML --> ReturnResult["Apply RETURNING transformation"]
```

**Diagram sources**
- [oracle_fdw.c:1547-1559](file://oracle_fdw.c#L1547-L1559)
- [oracle_fdw.c:1677-1695](file://oracle_fdw.c#L1677-L1695)
- [expected/oracle_fdw.out:473-486](file://expected/oracle_fdw.out#L473-L486)
- [expected/oracle_fdw.out:544-550](file://expected/oracle_fdw.out#L544-L550)

**Section sources**
- [oracle_fdw.c:1547-1559](file://oracle_fdw.c#L1547-L1559)
- [oracle_fdw.c:1677-1695](file://oracle_fdw.c#L1677-L1695)
- [expected/oracle_fdw.out:473-486](file://expected/oracle_fdw.out#L473-L486)
- [expected/oracle_fdw.out:544-550](file://expected/oracle_fdw.out#L544-L550)

### Limitations and Workarounds
Known limitations affecting DML include:

- No `INSERT ... ON CONFLICT`.
- No pushdown of joins for UPDATE/DELETE.
- LONG and LONG RAW columns cannot be used with RETURNING or triggers.
- Each row is processed individually; there is no native multi-row INSERT/UPDATE/DELETE construction.
- `READ ONLY` remote transactions reject DML.
- Dynamic functions intended for pure SELECT cannot execute DML directly; calling a remote function that performs DML from a query context produces a specific Oracle error.

Workarounds:

- Use explicit conditional UPDATE statements instead of complex join-driven updates.
- Perform pre-filtering locally when necessary.
- Avoid RETURNING on LONG/LONG RAW columns; project only supported columns.
- For large-scale modifications, consider batching PostgreSQL statements or using COPY-compatible insert paths where appropriate.
- For remote DML outside ordinary foreign table statements, use the dynamic execution functions designed for that purpose.

**Section sources**
- [oracle_fdw.c:2204-2208](file://oracle_fdw.c#L2204-L2208)
- [oracle_fdw.c:2319-2380](file://oracle_fdw.c#L2319-L2380)
- [expected/oracle_fdw.out:1095-1096](file://expected/oracle_fdw.out#L1095-L1096)
- [expected/oracle_fdw.out:1445-1450](file://expected/oracle_fdw.out#L1445-L1450)

## Dependency Analysis
DML depends on several layers:

- PostgreSQL planner and executor drive the FDW callback sequence.
- `oracle_fdw` maps PostgreSQL types to Oracle types and generates bind parameters.
- OCI manages the Oracle session, prepared statements, and parameter binding.
- Regression tests validate expected queries, plans, and error messages.

```mermaid
graph TB
    Planner["PostgreSQL Planner"]
    Executor["PostgreSQL Executor"]
    FDW["oracle_fdw DML Logic"]
    Types["Type Mapping and Deparsing"]
    OCI["OCI Session"]
    Oracle["Oracle Server"]
    Tests["Regression Tests"]

    Planner --> FDW
    Executor --> FDW
    FDW --> Types
    FDW --> OCI
    OCI --> Oracle
    Tests --> FDW
```

**Diagram sources**
- [oracle_fdw.c:432-476](file://oracle_fdw.c#L432-L476)
- [oracle_fdw.c:6680-7045](file://oracle_fdw.c#L6680-L7045)
- [sql/oracle_fdw.sql:1-60](file://sql/oracle_fdw.sql#L1-L60)

**Section sources**
- [oracle_fdw.c:432-476](file://oracle_fdw.c#L432-L476)
- [oracle_fdw.c:6680-7045](file://oracle_fdw.c#L6680-L7045)
- [sql/oracle_fdw.sql:1-60](file://sql/oracle_fdw.sql#L1-L60)

## Performance Considerations
Data modification performance is dominated by round trips to Oracle and the amount of data transferred per row.

Key observations:

- Each INSERT, UPDATE, or DELETE is executed one row at a time.
- UPDATE may send all columns when BEFORE UPDATE triggers exist, increasing network and serialization overhead.
- RETURNING increases the amount of data retrieved from Oracle.
- LONG and LONG RAW columns require special handling and are restricted in RETURNING and trigger contexts.
- Prefetch options affect read performance more than write performance, but high prefetch values increase memory risk.
- COPY-style insertion uses a separate initialization path; however, the core DML execution remains per-tuple.

Recommendations:

- Minimize RETURNING to only the columns needed.
- Avoid unnecessary UPDATE columns; rely on explicit target lists.
- Be aware that BEFORE UPDATE triggers force full-column transmission.
- Use explicit WHERE conditions that can be pushed down to reduce remote work.
- Batch application-side calls rather than issuing many small transactions when latency is significant.
- Monitor EXPLAIN output to confirm which conditions are pushed down and what remote SELECT FOR UPDATE queries are generated.

**Section sources**
- [oracle_fdw.c:2245-2290](file://oracle_fdw.c#L2245-L2290)
- [oracle_fdw.c:2319-2380](file://oracle_fdw.c#L2319-L2380)
- [oracle_fdw.c:2659-2708](file://oracle_fdw.c#L2659-L2708)
- [expected/oracle_fdw.out:544-550](file://expected/oracle_fdw.out#L544-L550)

## Troubleshooting Guide
Use the following checklist when DML behaves unexpectedly:

1. **Check primary key configuration.**
   - UPDATE and DELETE require at least one column marked as the primary key using the `key` option.
   - Without it, planning fails with a clear error.

2. **Inspect EXPLAIN output.**
   - Use EXPLAIN for UPDATE statements to see the remote statement and the Oracle query used to identify rows.
   - Confirm that filters are pushed down and that the correct columns are selected.

3. **Verify RETURNING constraints.**
   - Do not include LONG or LONG RAW columns in RETURNING.
   - If AFTER triggers exist, all mapped columns become part of the RETURNING set; verify this does not exceed expectations.

4. **Handle unexpected row counts.**
   - If Oracle reports zero or multiple affected rows, the wrapper raises an error indicating the mismatch.
   - Investigate duplicate keys, missing WHERE conditions, or remote triggers that modify additional rows.

5. **Diagnose constraint violations.**
   - Oracle constraint errors propagate through the FDW.
   - Inspect the error message and detail for the violated constraint name and involved columns.

6. **Address connection and cursor issues.**
   - Do not close connections while a transaction with active Oracle DML is open.
   - Errors during statement preparation or execution may leave remote cursors open; the wrapper attempts to close them where possible.

7. **Avoid unsupported features.**
   - Do not use `INSERT ... ON CONFLICT`.
   - Do not expect join pushdown for UPDATE/DELETE.
   - Do not call remote DML functions from a pure SELECT context; use the dedicated dynamic execution functions described in the extension documentation.

**Section sources**
- [oracle_fdw.c:2140-2154](file://oracle_fdw.c#L2140-L2154)
- [oracle_fdw.c:2708-2797](file://oracle_fdw.c#L2708-L2797)
- [expected/oracle_fdw.out:387-389](file://expected/oracle_fdw.out#L387-L389)
- [expected/oracle_fdw.out:544-550](file://expected/oracle_fdw.out#L544-L550)
- [expected/oracle_fdw.out:1095-1096](file://expected/oracle_fdw.out#L1095-L1096)
- [expected/oracle_fdw.out:1445-1450](file://expected/oracle_fdw.out#L1445-L1450)

## Conclusion
`oracle_fdw` provides reliable INSERT, UPDATE, and DELETE support for Oracle foreign tables by translating PostgreSQL DML into per-row Oracle operations with optional RETURNING retrieval. The wrapper emphasizes correctness through planning-time validation, explicit primary key requirements, and strict row-count enforcement. Performance depends heavily on the number of remote round trips, the volume of columns transmitted, and whether RETURNING or triggers increase data movement. For complex updates, pushable WHERE conditions improve efficiency, while joins and unsupported features require application-level workarounds. EXPLAIN analysis remains essential for understanding generated remote queries and identifying optimization opportunities.

## Appendices

### Appendix A: DML Command Reference Summary

| Command | Supported Features | Important Constraints |
|---|---|---|
| INSERT | All mapped columns, RETURNING, whole-row RETURNING | No `ON CONFLICT`; per-row execution; LONG/LONG RAW restrictions apply. |
| UPDATE | Targeted columns, RETURNING, BEFORE/AFTER trigger handling | Requires primary key columns; no join pushdown; exact one-row expectation. |
| DELETE | Primary-key-based removal, RETURNING | Requires primary key columns; exact one-row expectation. |

**Section sources**
- [oracle_fdw.c:2140-2409](file://oracle_fdw.c#L2140-L2409)
- [oracle_fdw.c:2659-2797](file://oracle_fdw.c#L2659-L2797)
- [expected/oracle_fdw.out:473-486](file://expected/oracle_fdw.out#L473-L486)

### Appendix B: EXPLAIN Inspection Guidance

When analyzing DML performance:

- Run EXPLAIN for UPDATE statements to view the remote statement and the Oracle query selecting rows with `FOR UPDATE`.
- Inspect the Oracle query plan when available to verify index usage and filter pushdown.
- Compare queries with and without RETURNING to understand additional data transfer costs.
- Use verbose EXPLAIN where supported to see detailed remote query text.

**Section sources**
- [expected/oracle_fdw.out:544-560](file://expected/oracle_fdw.out#L544-L560)
- [expected/oracle_fdw.out:777-782](file://expected/oracle_fdw.out#L777-L782)