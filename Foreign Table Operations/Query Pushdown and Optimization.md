# Query Pushdown and Optimization

<cite>
**Referenced Files in This Document**
- [README.oracle_fdw](file://README.oracle_fdw)
- [REVIEW_feature-oracle-query.md](file://REVIEW_feature-oracle-query.md)
- [doc/usage-examples.md](file://doc/usage-examples.md)
- [oracle_fdw.h](file://oracle_fdw.h)
- [oracle_fdw.c](file://oracle_fdw.c)
- [sql/oracle_join.sql](file://sql/oracle_join.sql)
- [expected/oracle_join.out](file://expected/oracle_join.out)
- [expected/oracle_fdw.out](file://expected/oracle_fdw.out)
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
This document explains how the Oracle Foreign Data Wrapper pushes PostgreSQL query operations to Oracle, and where those operations remain local. It focuses on:

- WHERE condition pushdown and supported operators and functions
- ORDER BY clause optimization and remote sorting
- Join pushdown capabilities and limitations
- Aggregate function handling for GROUP BY and HAVING
- Using EXPLAIN output to understand what is pushed down
- Performance tuning strategies such as index usage, connection reuse, prefetching, and result set shaping
- Common pitfalls and debugging techniques

The repository implements a foreign table scan path that deparsess SELECT, UPDATE, DELETE, and INSERT statements into Oracle SQL. The same deparser classifies conditions as shippable or not, builds remote queries, and adds local filtering when needed. JOIN support covers inner, left, right, and full outer joins under specific constraints. The current branch also includes `oracle_query` and `oracle_scalar`, which execute arbitrary remote SQL directly but are separate from the automatic foreign-table pushdown mechanism.

## Project Structure
The relevant implementation is primarily in the extension source and test artifacts:

| Area | Meaning |
|---|---|
| `oracle_fdw.c` | Planner hooks, deparser, join logic, WHERE and ORDER BY pushdown, query construction, and execution helpers |
| `oracle_fdw.h` | Shared structures for sessions, tables, columns, dynamic query state, and bind buffers |
| `sql/oracle_join.sql` | Test cases describing expected pushdown behavior for joins |
| `expected/oracle_join.out` | Expected EXPLAIN output showing generated Oracle queries |
| `expected/oracle_fdw.out` | Regression tests including WHERE, ORDER BY, UPDATE/DELETE RETURNING, data types, and diagnostic output |
| `doc/usage-examples.md` | Usage guidance for direct remote calls through `oracle_execute`, `oracle_query`, `oracle_scalar`, and related functions |
| `README.oracle_fdw` | High-level extension description and object list |
| `REVIEW_feature-oracle-query.md` | Review notes about the current branch’s scope and known limitations |

```mermaid
graph TB
    PG["PostgreSQL Planner<br/>oracle_fdw.c"] --> Deparser["Deparser<br/>WHERE, ORDER BY, FROM, JOIN"]
    Deparser --> RemoteSQL["Remote Oracle SQL"]
    Deparser --> LocalFilter["Local Filter<br/>local_conds"]
    State["OracleFdwState<br/>where_clause, order_clause,<br/>remote_conds, local_conds"] --> Deparser
    Session["oracleSession<br/>oracle_fdw.h"] --> RemoteSQL
    Tests["Test SQL and Expected Output"] --> PG
```

**Diagram sources**
- [oracle_fdw.c:250-300](file://oracle_fdw.c#L250-L300)
- [oracle_fdw.c:3600-4097](file://oracle_fdw.c#L3600-L4097)
- [oracle_fdw.c:5860-5920](file://oracle_fdw.c#L5860-L5920)
- [oracle_fdw.c:7570-7710](file://oracle_fdw.c#L7570-L7710)
- [oracle_fdw.h:30-120](file://oracle_fdw.h#L30-L120)

**Section sources**
- [README.oracle_fdw:1-40](file://README.oracle_fdw#L1-L40)
- [oracle_fdw.c:1-120](file://oracle_fdw.c#L1-L120)
- [oracle_fdw.h:1-120](file://oracle_fdw.h#L1-L120)

## Core Components
The pushdown engine centers on `OracleFdwState`, which carries planning and execution information for a foreign table scan or join.

Key fields include:

| Field | Purpose |
|---|---|
| `where_clause` | Deparsed remote WHERE text |
| `order_clause` | Deparsed remote ORDER BY text |
| `usable_pathkeys` | Pathkeys successfully pushed down |
| `remote_conds` | Conditions classified as safe to push down |
| `local_conds` | Conditions that must be evaluated locally |
| `joinclauses` | Join conditions included in the remote ON clause |
| `params` / `paramList` | Bind parameters for remote queries |
| `oraTable` | Remote Oracle table metadata |
| `prefetch` / `lob_prefetch` | OCI row and LOB prefetch settings |

```mermaid
classDiagram
    class OracleFdwState {
        +char* dbserver
        +char* user
        +char* password
        +char* where_clause
        +char* order_clause
        +List* usable_pathkeys
        +List* remote_conds
        +List* local_conds
        +List* joinclauses
        +unsigned int prefetch
        +unsigned int lob_prefetch
        +struct oraTable* oraTable
        +struct paramDesc* paramList
    }

    class oracleSession {
        +envEntry* envp
        +srvEntry* srvp
        +connEntry* connp
        +OCIStmt* stmthp
        +unsigned int fetched_rows
        +unsigned int current_row
    }

    class oraTable {
        +char* name
        +int ncols
        +struct oraColumn** cols
    }

    OracleFdwState --> oracleSession : "uses"
    OracleFdwState --> oraTable : "references"
```

**Diagram sources**
- [oracle_fdw.c:250-300](file://oracle_fdw.c#L250-L300)
- [oracle_fdw.h:30-120](file://oracle_fdw.h#L30-L120)

**Section sources**
- [oracle_fdw.c:250-300](file://oracle_fdw.c#L250-L300)
- [oracle_fdw.h:30-120](file://oracle_fdw.h#L30-L120)

## Architecture Overview
The query processing pipeline has these stages:

1. **Planning entry:** `oracleGetForeignRelSize` retrieves connection options, describes the remote table, classifies base restrictions, and evaluates ORDER BY pushdown.
2. **Path creation:** A single foreign scan path is added.
3. **Plan generation:** `createQuery` builds the final remote SQL using the FROM expression, target columns, WHERE clause, ORDER BY clause, and FOR UPDATE marker.
4. **Execution:** The statement is prepared, bound, described, executed, and rows are fetched through the OCI session.
5. **Local post-processing:** Local conditions and non-pushable expressions are applied by PostgreSQL after rows arrive from Oracle.

```mermaid
sequenceDiagram
    participant Planner as "PostgreSQL Planner"
    participant FDW as "oracle_fdw.c"
    participant Deparser as "Deparser"
    participant Oracle as "Oracle Server"

    Planner->>FDW: "oracleGetForeignRelSize"
    FDW->>FDW: "Classify base restrictions"
    FDW->>FDW: "pushdownOrderBy"
    Planner->>FDW: "createQuery"
    FDW->>Deparser: "Build FROM, WHERE, ORDER BY"
    Deparser-->>FDW: "Remote Oracle SQL"
    FDW->>Oracle: "Execute prepared statement"
    Oracle-->>FDW: "Result rows"
    FDW->>Planner: "Apply local_conds and remaining expressions"
```

**Diagram sources**
- [oracle_fdw.c:1400-1500](file://oracle_fdw.c#L1400-L1500)
- [oracle_fdw.c:3600-4097](file://oracle_fdw.c#L3600-L4097)
- [oracle_fdw.c:5860-5920](file://oracle_fdw.c#L5860-L5920)
- [oracle_fdw.c:7570-7710](file://oracle_fdw.c#L7570-L7710)

**Section sources**
- [oracle_fdw.c:1400-1500](file://oracle_fdw.c#L1400-L1500)
- [oracle_fdw.c:3600-4097](file://oracle_fdw.c#L3600-L4097)

## Detailed Component Analysis

### WHERE Condition Pushdown
Base relation restrictions are split into two lists:

- `remote_conds`: clauses whose expressions can be deparsed into Oracle SQL
- `local_conds`: clauses that must be evaluated in PostgreSQL

The classifier iterates over `baserestrictinfo` and attempts to deparse each restriction. If successful, it appends the clause to the remote WHERE text; otherwise, it keeps it local.

Supported pushdown patterns visible in tests include:

| Pattern | Behavior |
|---|---|
| Simple column comparisons | Pushed down |
| IN lists and parameterized arrays | Converted to remote IN predicates with bind parameters |
| IS NULL checks | Pushed down |
| NULLIF and COALESCE expressions | Deparsed and pushed down when the underlying expressions are shippable |
| CURRENT_TIMESTAMP and CURRENT_DATE | Converted to parameterized timestamp/date expressions |
| System columns such as `ctid` | Not pushable and cause local handling or errors depending on context |

```mermaid
flowchart TD
    Start(["Start deparseWhereConditions"]) --> Iterate["Iterate over baserestrictinfo"]
    Iterate --> TryDeparse["Try deparseExpr for restriction"]
    TryDeparse --> Success{"Deparse succeeded?"}
    Success -->|Yes| AddRemote["Append to remote WHERE"]
    Success -->|No| AddLocal["Add to local_conds"]
    AddRemote --> Next["Next restriction"]
    AddLocal --> Next
    Next --> Done(["Return where_clause"])
```

**Diagram sources**
- [oracle_fdw.c:5860-5920](file://oracle_fdw.c#L5860-L5920)

Observed behavior from regression tests:

- Equality, comparison, IN, ANY, IS NULL, NULLIF, COALESCE, and timestamp/date constants are represented in generated Oracle queries.
- Parameters appear as bind variables such as `:p00001`.
- Non-pushable expressions remain in PostgreSQL evaluation after fetching rows.

**Section sources**
- [oracle_fdw.c:1400-1500](file://oracle_fdw.c#L1400-L1500)
- [oracle_fdw.c:5860-5920](file://oracle_fdw.c#L5860-L5920)
- [expected/oracle_fdw.out:400-460](file://expected/oracle_fdw.out#L400-L460)
- [expected/oracle_fdw.out:910-940](file://expected/oracle_fdw.out#L910-L940)

### ORDER BY Clause Optimization
ORDER BY pushdown is attempted during planning through `pushdownOrderBy`. It examines each planner pathkey and tries to find an equivalence class member that belongs to the foreign relation and can be safely converted to Oracle SQL.

Pushdown rules:

- Volatile equivalence classes prevent pushdown.
- Each sort expression must have a shippable representation.
- Only selected PostgreSQL scalar types are considered safe for ORDER BY pushdown: integers, OID, floats, numeric, date, timestamp, timestamp with time zone, and interval.
- Ascending or descending direction and NULLS FIRST/LAST are appended to the generated ORDER BY text.
- If any pathkey cannot be pushed down, the entire ORDER BY is currently rejected rather than partially pushed down.

```mermaid
flowchart TD
    Start(["pushdownOrderBy"]) --> CheckVolatile["Check pathkey_ec_has_volatile"]
    CheckVolatile -->|True| Reject["Reject ORDER BY pushdown"]
    CheckVolatile -->|False| FindEM["Find EquivalenceMember for foreign relation"]
    FindEM --> Found{"Found suitable member?"}
    Found -->|No| Reject
    Found -->|Yes| TypeCheck["Check allowed PostgreSQL type"]
    TypeCheck --> CanPush{"Type and deparse OK?"}
    CanPush -->|No| Reject
    CanPush -->|Yes| AppendSort["Append ASC/DESC and NULLS FIRST/LAST"]
    AppendSort --> MoreKeys{"More pathkeys?"}
    MoreKeys -->|Yes| FindEM
    MoreKeys -->|No| SetClause["Set order_clause and usable_pathkeys"]
    SetClause --> Accept(["Accept partial or full pushdown"])
    Reject --> End(["No ORDER BY pushdown"])
    Accept --> End
```

**Diagram sources**
- [oracle_fdw.c:7570-7710](file://oracle_fdw.c#L7570-L7710)

Evidence from tests shows:

- `ORDER BY id, vc` can be pushed down when both keys are simple columns.
- Complex sort expressions such as `length(vc)` and CASE-based ordering can be pushed down if they deparse successfully.
- For some multi-column USING joins, the planner still performs a local Sort even though the join itself is pushed down; this indicates that pathkey matching or operator compatibility may reject remote sorting in those cases.

**Section sources**
- [oracle_fdw.c:7570-7710](file://oracle_fdw.c#L7570-L7710)
- [expected/oracle_fdw.out:760-790](file://expected/oracle_fdw.out#L760-L790)
- [expected/oracle_join.out:40-60](file://expected/oracle_join.out#L40-L60)

### Join Pushdown Capabilities and Limitations
Join pushdown is implemented for inner, left, right, and full outer joins. The decision point is `foreign_join_ok`.

Supported join types:

| Join type | Pushdown behavior |
|---|---|
| INNER | Supported when all join conditions can be deparsed and no local conditions block the plan |
| LEFT OUTER | Supported when join conditions are shippable and other-clause placement semantics are preserved |
| RIGHT OUTER | Supported similarly to LEFT OUTER, with side-specific handling |
| FULL OUTER | Supported only when there are no additional remote conditions from either side; otherwise rejected |

Restrictions:

- Both joining relations must have valid `OracleFdwState`; missing state rejects pushdown.
- If either side has `local_conds`, the join is not pushed down because local filtering must happen before joining.
- Outer joins require all join conditions to be shippable; cross joins without real join conditions are rejected.
- PlaceHolderVar evaluation constraints can prevent pushdown to preserve correct NULL semantics.
- Whole-row references and system columns such as `ctid` are not pushed down.
- Subqueries combined with certain join patterns, especially FULL OUTER joins, may be rejected.
- Semi-joins and anti-joins are not pushed down.
- CROSS JOINs and joins with constant TRUE/FALSE ON conditions are not pushed down.

```mermaid
flowchart TD
    Start(["foreign_join_ok"]) --> AllowedType{"Inner/Left/Right/Full?"}
    AllowedType -->|No| Reject["Reject"]
    AllowedType -->|Yes| ValidState{"Both sides have state?"}
    ValidState -->|No| Reject
    ValidState --> LocalConds{"Either side has local_conds?"}
    LocalConds -->|Yes| Reject
    LocalConds -->|No| OuterCheck{"Outer join?"}
    OuterCheck -->|Yes| CheckJoinQals["All join quals shippable?"]
    CheckJoinQals -->|No| Reject
    CheckJoinQals -->|Yes| HandleOuter["Place other-clauses correctly"]
    OuterCheck -->|No| InnerCheck["Inner join: all otherclauses become join conditions"]
    InnerCheck --> AllShippable{"All shippable?"}
    AllShippable -->|No| Reject
    AllShippable --> HasConditions{"Has real join conditions?"}
    HasConditions -->|No| Reject
    HasConditions -->|Yes| Accept["Accept join pushdown"]
    HandleOuter --> Accept
```

**Diagram sources**
- [oracle_fdw.c:3813-4097](file://oracle_fdw.c#L3813-L4097)

Observed test behavior:

- Simple inner joins push down the join predicate and sometimes allow filter predicates to be included in the remote ON or WHERE clause.
- Left/right/full outer joins produce corresponding Oracle join syntax in the generated query.
- Unsupported or ambiguous cases fall back to local Hash Join or PostgreSQL join execution.

**Section sources**
- [oracle_fdw.c:3600-4097](file://oracle_fdw.c#L3600-L4097)
- [sql/oracle_join.sql:1-120](file://sql/oracle_join.sql#L1-L120)
- [expected/oracle_join.out:1-120](file://expected/oracle_join.out#L1-L120)

### Aggregate Function Pushdown for GROUP BY and HAVING
The analyzed code does not implement explicit aggregate pushdown for GROUP BY, HAVING, or aggregate calculations. There is no aggregate planning hook, grouping node conversion, or HAVING deparser in the examined sections. The main focus is base relation WHERE filtering, ORDER BY pathkey pushdown, and join deprecation.

Practical implication:

- Aggregates such as `COUNT(*)`, `SUM`, `AVG`, `GROUP BY`, and `HAVING` are generally evaluated by PostgreSQL after rows are fetched from Oracle.
- To benefit from remote aggregation, rewrite queries so that Oracle computes aggregates and returns summarized results, then apply further PostgreSQL-side processing.

This conclusion is based on the absence of aggregate-related deparser logic in the core files and on the test suite focusing on scans, filters, joins, ordering, DML, and direct remote query functions rather than GROUP BY/HAVING pushdown.

[No sources needed since this section summarizes architectural absence without quoting specific lines]

### Direct Remote Query Functions vs Automatic Pushdown
The fork adds direct remote query functions:

| Function | Return type | Purpose |
|---|---|---|
| `oracle_execute` | `void` | Execute statements without returning rows, typically DDL or DML |
| `oracle_query` | `SETOF record` | Execute a remote SELECT and return typed rows declared at the call site |
| `oracle_scalar` | `text` | Execute a remote SELECT and return the first column of the first row |
| `oracle_call` | `text` | Intended for calling remote functions, including DML functions |
| `oracle_exec` | `text` | Intended for executing anonymous PL/SQL blocks |

Important distinction:

- `oracle_query` and `oracle_scalar` execute arbitrary SQL supplied by the caller; they do not automatically translate ordinary PostgreSQL foreign-table queries.
- Automatic pushdown applies to queries against foreign tables defined through the `oracle_fdw` extension.
- The current branch review notes that `oracle_call` and `oracle_exec` are part of the planned API surface but were not fully implemented in this branch snapshot.

```mermaid
flowchart TD
    App["Application Query"] --> Decision{"Query uses foreign table?"}
    Decision -->|Yes| AutoPD["Automatic pushdown<br/>WHERE, ORDER BY, JOIN"]
    Decision -->|No| DirectCall["Direct remote call<br/>oracle_query/oracle_scalar"]
    AutoPD --> GeneratedSQL["Generated Oracle SQL"]
    DirectCall --> UserSQL["User-supplied Oracle SQL"]
    GeneratedSQL --> Results["Rows returned to PostgreSQL"]
    UserSQL --> Results
```

**Diagram sources**
- [README.oracle_fdw:40-120](file://README.oracle_fdw#L40-L120)
- [doc/usage-examples.md:1-120](file://doc/usage-examples.md#L1-L120)
- [REVIEW_feature-oracle-query.md:1-120](file://REVIEW_feature-oracle-query.md#L1-L120)

**Section sources**
- [README.oracle_fdw:40-120](file://README.oracle_fdw#L40-L120)
- [doc/usage-examples.md:1-120](file://doc/usage-examples.md#L1-L120)
- [REVIEW_feature-oracle-query.md:1-120](file://REVIEW_feature-oracle-query.md#L1-L120)

## Dependency Analysis
The pushdown components depend on:

- PostgreSQL planner APIs for foreign-data wrappers, pathkeys, equivalence classes, and join analysis.
- Oracle client headers and OCI types through `oracle_fdw.h`.
- Deparser functions that convert PostgreSQL expressions to Oracle SQL.
- Test suites that verify generated Oracle queries and execution results.

```mermaid
graph LR
    Planner["PostgreSQL Planner"] --> FDW["oracle_fdw.c"]
    FDW --> Deparser["Expression Deparser"]
    FDW --> State["OracleFdwState"]
    FDW --> Session["oracleSession"]
    Session --> OCI["Oracle Client / OCI"]
    Tests["Test SQL and Expected Output"] --> FDW
```

**Diagram sources**
- [oracle_fdw.c:1-120](file://oracle_fdw.c#L1-L120)
- [oracle_fdw.h:1-120](file://oracle_fdw.h#L1-L120)

**Section sources**
- [oracle_fdw.c:1-120](file://oracle_fdw.c#L1-L120)
- [oracle_fdw.h:1-120](file://oracle_fdw.h#L1-L120)

## Performance Considerations

### Index Usage on Oracle
Pushed-down WHERE conditions improve performance when Oracle can use indexes on the referenced columns. Typical high-value patterns include:

- Equality predicates on indexed columns
- Range predicates on indexed numeric, date, timestamp, or string columns
- Predicates that match Oracle-compatible operator semantics

If a condition is pushed down but Oracle still performs a full table scan, check:

- Whether the Oracle column has an appropriate index
- Whether implicit conversions or collation differences prevent index usage
- Whether the generated Oracle query matches the intended column names and case

### Connection Reuse and Pooling
The wrapper caches Oracle sessions and server entries. Avoid unnecessary reconnects by:

- Reusing the same foreign server and user mapping
- Avoiding frequent `oracle_close_connections` unless required
- Keeping transactions reasonably scoped so saved-point behavior works as intended

The session structure tracks transaction level, read-only status, and whether DML has occurred in the current remote transaction.

### Prefetch and LOB Prefetch
The state stores `prefetch` and `lob_prefetch`, which control how many rows and LOB bytes are requested per fetch.

Recommendations:

- Increase `prefetch` for large result sets to reduce network round trips
- Increase `lob_prefetch` when fetching large BLOB/CLOB values
- Use `FETCH FIRST ... ROWS ONLY` or `ROWNUM` in direct remote queries to avoid transferring unnecessary rows
- Keep `lob_prefetch` reasonable to avoid excessive memory consumption

### Result Set Optimization
- Select only needed columns to reduce network traffic and conversion overhead
- Push filters early so Oracle returns fewer rows
- Avoid whole-row references and system columns when possible
- Prefer remote aggregation when using direct remote queries, since automatic GROUP BY/HAVING pushdown is not implemented

### EXPLAIN VERBOSE Strategy
Use EXPLAIN to inspect the generated Oracle query:

- Look for `Foreign Scan` nodes
- Read the embedded Oracle query comment and SELECT text
- Confirm WHERE predicates appear in the remote query
- Confirm ORDER BY appears in the remote query when pushdown succeeds
- Identify cases where PostgreSQL performs a local Sort or Hash Join instead

**Section sources**
- [oracle_fdw.h:30-120](file://oracle_fdw.h#L30-L120)
- [oracle_fdw.c:3600-4097](file://oracle_fdw.c#L3600-L4097)
- [expected/oracle_join.out:1-120](file://expected/oracle_join.out#L1-L120)
- [expected/oracle_fdw.out:400-460](file://expected/oracle_fdw.out#L400-L460)

## Troubleshooting Guide

### Diagnosing Pushdown Failures
Use EXPLAIN output to determine why a condition or sort was not pushed down:

| Symptom | Likely Cause | Action |
|---|---|---|
| WHERE predicate absent from Oracle query | Expression not shippable | Rewrite using supported operators/functions or move to PostgreSQL |
| Local Sort present despite ORDER BY | Pathkey not compatible or volatile expression | Simplify sort key to a supported column type |
| Join falls back to local Hash Join | Unsupported join type, local conditions, or unshippable join qual | Remove local preconditions or simplify join expressions |
| FULL OUTER join not pushed down | Additional remote conditions from either side | Remove conflicting conditions or accept local execution |
| `ctid` or whole-row reference causes issues | System or whole-row columns are not pushable | Select concrete columns instead |

### Debugging Direct Remote Calls
For `oracle_query` and `oracle_scalar`:

- Verify the remote statement is a pure SELECT
- Declare column definitions for `oracle_query`
- Use positional bind parameters `:1`, `:2`, and validate placeholder counts
- Be aware that `oracle_query` materializes the complete result before PostgreSQL applies LIMIT/OFFSET
- RAW-to-bytea conversion has known caveats in this branch

### Transaction and Subtransaction Pitfalls
The reviewed branch contains a subtransaction issue: direct remote functions connect through a helper that always reports transaction nesting level 1. This means savepoints created for deeper nesting levels may not roll back correctly when those functions are called inside subtransactions.

Mitigation:

- Run potentially failing DDL/DML outside nested transactions when possible
- Use `oracle_execute` cautiously inside multi-statement transactions because Oracle DDL implicitly commits
- Treat the subtransaction rollback limitation as a known defect until the connection helper passes the actual nesting level

**Section sources**
- [expected/oracle_join.out:120-250](file://expected/oracle_join.out#L120-L250)
- [expected/oracle_fdw.out:400-460](file://expected/oracle_fdw.out#L400-L460)
- [doc/usage-examples.md:1-120](file://doc/usage-examples.md#L1-L120)
- [REVIEW_feature-oracle-query.md:100-200](file://REVIEW_feature-oracle-query.md#L100-L200)

## Conclusion
Oracle FDW in this repository provides meaningful automatic pushdown for:

- WHERE conditions that can be deparsed into Oracle SQL
- ORDER BY clauses composed of supported scalar expressions and compatible pathkeys
- Inner, left, right, and full outer joins under strict shippability and semantic constraints

It does not provide automatic aggregate pushdown for GROUP BY or HAVING. Users needing remote aggregation should prefer direct remote queries or rewrite application logic accordingly.

For best performance:

- Design Oracle indexes to match pushed-down predicates
- Minimize transferred columns and rows
- Tune prefetch and LOB prefetch
- Inspect EXPLAIN output to confirm remote execution
- Avoid unsupported join constructs, whole-row references, and system columns
- Understand the difference between automatic foreign-table pushdown and direct remote query functions