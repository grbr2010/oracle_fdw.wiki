# Foreign Table Options

<cite>
**Referenced Files in This Document**   
- [README.oracle_fdw](file://README.oracle_fdw)
- [oracle_fdw.c](file://oracle_fdw.c)
- [sql/oracle_fdw.sql](file://sql/oracle_fdw.sql)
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
This document explains the foreign table options available for Oracle FDW, focusing on how to point a PostgreSQL foreign table at an underlying Oracle table or view, access non-default schemas, tune LOB and row prefetching, understand query pushdown behavior, configure primary key handling for modifications, and reason about temporary result caching and performance characteristics. It is intended for DBAs and application developers who define `CREATE FOREIGN TABLE` statements against Oracle using oracle_fdw.

The documentation distinguishes between:
- Server-level options (connection and session behavior).
- User mapping options (Oracle credentials).
- Foreign table options (target table/view name, schema, read-only mode, sampling, prefetching, and column options such as `key`).

It also clarifies what the current codebase implements versus concepts that are not present in this repository, including `table_name`, `schema_name`, `compression_options`, `query_pushdown`, constraint metadata handling beyond primary keys, and explicit materialization options.

## Project Structure
The relevant evidence for foreign table options comes from:
- The extension’s README, which documents supported options, data types, pushdown rules, and usage patterns.
- The C implementation, which validates and applies server and foreign table options, builds Oracle queries, and manages prefetch buffers.
- The installation SQL script, which shows concrete `CREATE FOREIGN TABLE` examples.
- The regression expected output, which demonstrates accepted option combinations and error cases.

```mermaid
graph TB
  Client["PostgreSQL Client"] --> PG["PostgreSQL Server"]
  PG --> OFDW["oracle_fdw Extension"]
  OFDW --> Oracle["Oracle Database"]
  subgraph "Evidence"
    Readme["README.oracle_fdw"]
    Impl["oracle_fdw.c"]
    InstallSQL["sql/oracle_fdw.sql"]
    Expected["expected/oracle_fdw.out"]
  end
  Client --> Readme
  Client --> InstallSQL
  PG --> Impl
  OFDW --> Expected
```

**Diagram sources**
- [README.oracle_fdw:532-885](file://README.oracle_fdw#L532-L885)
- [oracle_fdw.c:606-631](file://oracle_fdw.c#L606-L631)
- [sql/oracle_fdw.sql:174-231](file://sql/oracle_fdw.sql#L174-L231)
- [expected/oracle_fdw.out:174-231](file://expected/oracle_fdw.out#L174-L231)

**Section sources**
- [README.oracle_fdw:532-885](file://README.oracle_fdw#L532-L885)
- [sql/oracle_fdw.sql:174-231](file://sql/oracle_fdw.sql#L174-L231)

## Core Components
This section summarizes the foreign table options that actually exist in the repository and how they affect execution.

| Option | Scope | Meaning | Supported behavior in this repository |
|---|---|---|---|
| `table` | Foreign table | Target Oracle table name or parenthesized Oracle query | Required; can be a simple table name or `(SELECT ...)` |
| `schema` | Foreign table | Oracle schema (owner) of the target | Optional; used when the target is not owned by the connecting user |
| `dblink` | Foreign table | Oracle database link name | Optional; alternative way to reach a remote Oracle object |
| `readonly` | Foreign table | Disable DML through the foreign table | Optional boolean-like value |
| `sample_percent` | Foreign table | Block sampling percentage for `ANALYZE` | Optional float-like value with range limits |
| `prefetch` | Foreign table | Rows fetched per round-trip during scans | Optional integer; affects memory and throughput |
| `lob_prefetch` | Foreign table | Prefetched LOB bytes per LOB value | Optional integer; affects LOB performance and memory use |
| `key` | Column option | Marks a column as part of the Oracle primary key | Required for UPDATE/DELETE to identify rows |
| `strip_zeros` | Column option | Removes ASCII NUL from string columns during transfer | Optional boolean-like value |

Concepts mentioned in the objective but **not implemented as named options** in this repository include:
- `table_name`: The repository uses `table`, not `table_name`.
- `schema_name`: The repository uses `schema`, not `schema_name`.
- `compression_options`: No such option exists; LOB handling is controlled by `lob_prefetch` and type mappings.
- `query_pushdown`: There is no explicit option controlling pushdown; WHERE and ORDER BY pushdown is automatic based on safety and translation rules.
- Constraint handling beyond primary key: Only the `key` column option is documented and used to identify primary key columns for DML.
- Materialization options: There is no foreign table option for materializing results; result materialization is discussed in relation to `oracle_query`, not foreign table scans.

**Section sources**
- [README.oracle_fdw:532-885](file://README.oracle_fdw#L532-L885)
- [oracle_fdw.c:606-631](file://oracle_fdw.c#L606-L631)
- [oracle_fdw.c:2874-3031](file://oracle_fdw.c#L2874-L3031)
- [oracle_fdw.c:3314-3388](file://oracle_fdw.c#L3314-L3388)

## Architecture Overview
Foreign table definition and query execution follow this flow:

```mermaid
sequenceDiagram
    participant Client as "Client"
    participant PG as "PostgreSQL Planner"
    participant OFDW as "oracle_fdw"
    participant Oracle as "Oracle Server"

    Client->>PG: CREATE FOREIGN TABLE with OPTIONS
    PG->>OFDW: Validate and store table options
    Note over OFDW: "table", "schema", "dblink", "readonly",<br/>"sample_percent", "prefetch", "lob_prefetch"
    Client->>PG: SELECT / INSERT / UPDATE / DELETE
    PG->>OFDW: Build foreign scan plan
    OFDW->>OFDW: Apply WHERE pushdown if safe
    OFDW->>OFDW: Apply ORDER BY pushdown if safe
    OFDW->>Oracle: Execute generated Oracle query
    Oracle-->>OFDW: Fetch rows using prefetch buffer
    OFDW-->>PG: Return projected columns
```

**Diagram sources**
- [README.oracle_fdw:750-885](file://README.oracle_fdw#L750-L885)
- [oracle_fdw.c:7578-7648](file://oracle_fdw.c#L7578-L7648)
- [oracle_fdw.c:4316-4320](file://oracle_fdw.c#L4316-L4320)

## Detailed Component Analysis

### Target Selection: `table` and `schema`
The `table` option specifies the underlying Oracle object. It supports:
- A plain table or view name.
- A parenthesized Oracle query, turning the foreign table into a wrapper around a remote select statement.

The `schema` option specifies the owner/schema of the target when it is not in the default schema of the connecting Oracle user. When `table` contains a parenthesized query, `schema` should not be set.

```mermaid
flowchart TD
  Start(["Define foreign table"]) --> CheckTable{"Is 'table' a parenthesized query?"}
  CheckTable -->|Yes| NoSchema["Do not set 'schema'"]
  CheckTable -->|No| SetSchema["Optionally set 'schema'"]
  NoSchema --> BuildQuery["Build Oracle target"]
  SetSchema --> BuildQuery
  BuildQuery --> Execute["Execute foreign scan"]
```

**Diagram sources**
- [README.oracle_fdw:532-700](file://README.oracle_fdw#L532-L700)
- [sql/oracle_fdw.sql:174-231](file://sql/oracle_fdw.sql#L174-L231)

Practical implications:
- A simple `table` maps directly to an Oracle table or view.
- A query-based `table` allows filtering or projection on the Oracle side before data reaches PostgreSQL.
- For cross-schema access, set `schema` to the Oracle owner of the table.
- Using a query-based `table` changes some behaviors, such as `ANALYZE` sampling and DML restrictions.

**Section sources**
- [README.oracle_fdw:532-700](file://README.oracle_fdw#L532-L700)
- [sql/oracle_fdw.sql:174-231](file://sql/oracle_fdw.sql#L174-L231)

### LOB Handling and Large Object Optimization
There is no `compression_options` parameter in this repository. LOB handling is controlled by:
- Data type mapping: Oracle `CLOB`, `NCLOB`, `BLOB`, `LONG RAW`, and related types map to PostgreSQL text or binary types depending on the column definition.
- `lob_prefetch`: Controls how many bytes are prefetched for each LOB value. Larger values reduce additional round trips for large LOBs but increase memory allocation.
- `prefetch`: Controls row fetch batching; it does not directly compress LOBs.

```mermaid
flowchart TD
  ScanStart["Foreign table scan starts"] --> DecideLOBS["Check whether selected columns are LOBs"]
  DecideLOBS -->|No| RowFetch["Fetch rows using 'prefetch'"]
  DecideLOBS -->|Yes| LobPrefetch["Use 'lob_prefetch' for initial LOB bytes"]
  LobPrefetch --> MoreLOBs{"LOB larger than prefetched size?"}
  MoreLOBs -->|No| RowFetch
  MoreLOBs -->|Yes| ExtraFetch["Additional round trips to complete LOB"]
  ExtraFetch --> RowFetch
  RowFetch --> End["Return projected columns"]
```

**Diagram sources**
- [README.oracle_fdw:700-885](file://README.oracle_fdw#L700-L885)
- [oracle_fdw.c:606-631](file://oracle_fdw.c#L606-L631)
- [oracle_fdw.c:4247-4320](file://oracle_fdw.c#L4247-L4320)

Important notes:
- `lob_prefetch` defaults to a predefined value and can be increased to improve LOB throughput at the cost of memory.
- Very wide LOBs can cause additional network calls if they exceed the prefetched size.
- There is no compression configuration exposed through foreign table options.

**Section sources**
- [README.oracle_fdw:700-885](file://README.oracle_fdw#L700-L885)
- [oracle_fdw.c:606-631](file://oracle_fdw.c#L606-L631)
- [oracle_fdw.c:4247-4320](file://oracle_fdw.c#L4247-L4320)

### Query Pushdown Settings
There is no explicit `query_pushdown` option. Pushdown behavior is automatic:
- WHERE conditions are pushed down when they can be safely translated to Oracle SQL.
- ORDER BY clauses may be pushed down for supported numeric-like ordering expressions; string ordering is generally not pushed down because PostgreSQL and Oracle collation semantics may differ.
- Joins between two foreign tables on the same server can be pushed down under specific conditions.

```mermaid
flowchart TD
  Plan["Planner receives query"] --> WherePush["Evaluate WHERE clause"]
  WherePush --> SafeWhere{"Safe to translate?"}
  SafeWhere -->|Yes| PushWhere["Add to Oracle WHERE"]
  SafeWhere -->|No| KeepLocal["Keep filter in PostgreSQL"]
  Plan --> OrderBy["Evaluate ORDER BY"]
  OrderBy --> SafeOrder{"Safe collation and type?"}
  SafeOrder -->|Yes| PushOrder["Add to Oracle ORDER BY"]
  SafeOrder -->|No| KeepOrder["Sort locally"]
  PushWhere --> JoinCheck["Check join pushdown rules"]
  PushOrder --> JoinCheck
  JoinCheck --> Exec["Execute on Oracle or mix local and remote"]
```

**Diagram sources**
- [README.oracle_fdw:750-885](file://README.oracle_fdw#L750-L885)
- [oracle_fdw.c:7578-7648](file://oracle_fdw.c#L7578-L7648)

Key constraints:
- Pushdown depends on expression safety, type compatibility, and Oracle translation support.
- EXPLAIN output can show the generated Oracle query, helping verify which filters were pushed down.
- Pushed-down joins require both tables to be on the same server and do not apply to three-or-more-table joins.

**Section sources**
- [README.oracle_fdw:750-885](file://README.oracle_fdw#L750-L885)
- [oracle_fdw.c:7578-7648](file://oracle_fdw.c#L7578-L7648)

### Primary Key, Foreign Key, and Check Constraint Handling
The repository documents only primary-key-related handling through the column option `key`:
- Marking columns with `OPTIONS (key 'yes')` tells oracle_fdw which columns form the Oracle primary key.
- This is required for UPDATE and DELETE so that oracle_fdw can construct correct row identification conditions.
- Foreign key and check constraint definitions on the Oracle side are not enforced by the foreign table metadata in this repository; they are respected only as Oracle-side integrity mechanisms.

```mermaid
classDiagram
  class ForeignTable {
    +string table
    +string schema
    +bool readonly
    +unsigned int prefetch
    +unsigned int lob_prefetch
  }

  class ColumnOption {
    +bool key
    +bool strip_zeros
  }

  ForeignTable "1" --> "*" ColumnOption : "has columns"
```

**Diagram sources**
- [README.oracle_fdw:700-885](file://README.oracle_fdw#L700-L885)
- [sql/oracle_fdw.sql:174-231](file://sql/oracle_fdw.sql#L174-L231)

Implications:
- If `key` is missing on primary key columns, UPDATE/DELETE will fail or behave incorrectly.
- There is no option to enable/disable Oracle-side constraint checking beyond normal Oracle behavior.
- Constraint metadata is not represented as a foreign table option in this repository.

**Section sources**
- [README.oracle_fdw:700-885](file://README.oracle_fdw#L700-L885)
- [sql/oracle_fdw.sql:174-231](file://sql/oracle_fdw.sql#L174-L231)

### Temporary Result Caching and Materialization
There is no foreign table option named `materialization`. Two separate concepts appear in the repository:

1. Foreign table scan behavior:
   - oracle_fdw uses a prefetch buffer controlled by `prefetch` and `lob_prefetch`.
   - This is not a persistent cache; it is a runtime buffer for fetching rows and LOBs.

2. `oracle_query` result materialization:
   - `oracle_query` materializes its complete result before PostgreSQL applies `LIMIT` or `OFFSET`.
   - This is unrelated to ordinary foreign table scans and is documented separately.

```mermaid
flowchart TD
  FTS["Foreign table scan"] --> PrefetchBuffer["Runtime prefetch buffer<br/>controlled by 'prefetch' and 'lob_prefetch'"]
  PrefetchBuffer --> ReturnRows["Return projected rows"]
  ReturnRows --> End["End"]

  subgraph "Not a foreign table option"
    OQ["oracle_query call"] --> Materialize["Materialize entire result"]
    Materialize --> LimitApply["Apply LIMIT/OFFSET locally"]
  end
```

**Diagram sources**
- [README.oracle_fdw:700-885](file://README.oracle_fdw#L700-L885)
- [oracle_fdw.c:4247-4320](file://oracle_fdw.c#L4247-L4320)

**Section sources**
- [README.oracle_fdw:700-885](file://README.oracle_fdw#L700-L885)
- [oracle_fdw.c:4247-4320](file://oracle_fdw.c#L4247-L4320)

### Examples of `CREATE FOREIGN TABLE` Statements
The repository provides concrete examples showing option combinations. These illustrate:
- Mapping a foreign table to an Oracle table.
- Setting `prefetch` and `lob_prefetch`.
- Using `schema` and `table`.
- Marking primary key columns with `key`.

Example references:
- Basic foreign table with `table`, `prefetch`, and `lob_prefetch`.
- Foreign table referencing another Oracle table without extra columns.
- Foreign table with multiple columns and `key` marking.

```mermaid
flowchart TD
  CreateExt["CREATE EXTENSION oracle_fdw"] --> CreateServer["CREATE SERVER with connection options"]
  CreateServer --> CreateUserMapping["CREATE USER MAPPING"]
  CreateUserMapping --> CreateFTable["CREATE FOREIGN TABLE with OPTIONS"]
  CreateFTable --> TestQuery["Run SELECT / EXPLAIN"]
```

**Diagram sources**
- [sql/oracle_fdw.sql:1-10](file://sql/oracle_fdw.sql#L1-L10)
- [sql/oracle_fdw.sql:174-231](file://sql/oracle_fdw.sql#L174-L231)

Recommended pattern based on repository examples:
- Define the foreign server with a valid Oracle connection string.
- Define a user mapping with Oracle credentials.
- Define the foreign table with `table` and optionally `schema`.
- Set `prefetch` for narrow-row workloads where higher batch sizes help.
- Set `lob_prefetch` when reading large LOBs frequently.
- Mark primary key columns with `key` if you need UPDATE/DELETE.

**Section sources**
- [sql/oracle_fdw.sql:1-10](file://sql/oracle_fdw.sql#L1-L10)
- [sql/oracle_fdw.sql:174-231](file://sql/oracle_fdw.sql#L174-L231)
- [README.oracle_fdw:532-885](file://README.oracle_fdw#L532-L885)

## Dependency Analysis
The following diagram shows how options propagate from definition to execution:

```mermaid
graph TB
  Def["CREATE FOREIGN TABLE OPTIONS"] --> Parser["Option parser"]
  Parser --> Validation["Validation and defaults"]
  Validation --> State["Runtime fdwState"]
  State --> QueryBuilder["Oracle query builder"]
  State --> Fetcher["Row and LOB fetcher"]
  QueryBuilder --> Oracle["Oracle server"]
  Fetcher --> Oracle
```

**Diagram sources**
- [oracle_fdw.c:2874-3031](file://oracle_fdw.c#L2874-L3031)
- [oracle_fdw.c:3314-3388](file://oracle_fdw.c#L3314-L3388)
- [oracle_fdw.c:4316-4320](file://oracle_fdw.c#L4316-L4320)

Key dependencies:
- `table` and `schema` determine the Oracle target.
- `prefetch` and `lob_prefetch` control buffer sizing and I/O behavior.
- `readonly` controls whether DML is allowed.
- `key` influences UPDATE/DELETE row identification.
- Pushdown decisions depend on planner analysis and translator safety checks.

**Section sources**
- [oracle_fdw.c:2874-3031](file://oracle_fdw.c#L2874-L3031)
- [oracle_fdw.c:3314-3388](file://oracle_fdw.c#L3314-L3388)
- [oracle_fdw.c:4316-4320](file://oracle_fdw.c#L4316-L4320)

## Performance Considerations
- Use `prefetch` to reduce round trips when scanning many small rows. Higher values increase memory use and can cause out-of-memory errors if too large.
- Use `lob_prefetch` to reduce repeated LOB reads. Increasing it improves LOB throughput but allocates more memory per LOB.
- Avoid unnecessary column selection; oracle_fdw includes only needed columns in the Oracle query.
- Prefer pushing filters and ordering to Oracle by writing conditions that can be safely translated.
- For `oracle_query`, remember that the full result is materialized before `LIMIT`; restrict the remote statement itself to avoid unnecessary work.
- Connection caching reduces connection overhead, but long-running sessions may want to close connections explicitly when idle.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues related to foreign table options:

| Symptom | Likely Cause | Recommended Action |
|---|---|---|
| UPDATE or DELETE fails | Missing `key` option on primary key columns | Add `OPTIONS (key 'yes')` to all primary key columns |
| Unexpected truncation of LONG/LONG RAW values | Value exceeds configured maximum length | Review `max_long` behavior and adjust Oracle-side conversion or PostgreSQL column types |
| High memory use during LOB reads | Small or default `lob_prefetch` relative to LOB size | Increase `lob_prefetch` carefully based on typical LOB size and available memory |
| Slow scans with many small rows | Low `prefetch` causing many round trips | Increase `prefetch` while monitoring memory |
| EXPLAIN shows no pushdown | Condition cannot be safely translated or collation differs | Simplify conditions or move computation to Oracle using a query-based `table` |
| `ANALYZE` fails on query-based tables | `sample_percent` is ignored or unsupported for complex views | Accept limitations or gather statistics differently |

**Section sources**
- [README.oracle_fdw:700-885](file://README.oracle_fdw#L700-L885)
- [expected/oracle_fdw.out:174-231](file://expected/oracle_fdw.out#L174-L231)

## Conclusion
For Oracle FDW foreign tables in this repository:
- Use `table` to specify the Oracle table or view, and `schema` for non-default schema access.
- Do not expect `table_name`, `schema_name`, `compression_options`, `query_pushdown`, or `materialization` as named options; the corresponding capabilities are either named differently, handled automatically, or not present.
- Tune `prefetch` and `lob_prefetch` for row and LOB performance.
- Mark primary key columns with `key` to enable UPDATE/DELETE.
- Rely on automatic WHERE and ORDER BY pushdown where safe, and use EXPLAIN to verify behavior.
- Treat `oracle_query` result materialization as a separate concept from foreign table scan buffering.