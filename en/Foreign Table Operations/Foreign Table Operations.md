# Foreign Table Operations

<cite>
**Referenced Files in This Document**
- [README.oracle_fdw](file://README.oracle_fdw)
- [sql/oracle_fdw.sql](file://sql/oracle_fdw.sql)
- [sql/oracle_import.sql](file://sql/oracle_import.sql)
- [expected/oracle_import.out](file://expected/oracle_import.out)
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
This document explains how to manage Oracle objects as PostgreSQL foreign tables using the oracle_fdw extension. It covers the complete lifecycle from schema import and `CREATE FOREIGN TABLE` definition through `ALTER FOREIGN TABLE`, data modification, query pushdown, performance tuning, DDL synchronization patterns, and troubleshooting. The focus is on practical usage grounded in the repository’s regression scripts and documentation.

## Project Structure
The relevant implementation and test material lives in:
- Extension documentation and options: [README.oracle_fdw](file://README.oracle_fdw)
- Regression tests for foreign table creation, types, modifications, EXPLAIN, joins, triggers, and advanced scenarios: [sql/oracle_fdw.sql](file://sql/oracle_fdw.sql)
- Bulk schema import examples: [sql/oracle_import.sql](file://sql/oracle_import.sql)
- Expected output for import tests: [expected/oracle_import.out](file://expected/oracle_import.out)

```mermaid
graph TB
  A["PostgreSQL Server"] --> B["oracle_fdw Extension"]
  B --> C["Foreign Server 'oracle'"]
  C --> D["Oracle Database Schema SCOTT"]
  E["Regression Scripts<br/>sql/oracle_fdw.sql"] --> A
  F["Import Script<br/>sql/oracle_import.sql"] --> A
  G["Expected Import Output<br/>expected/oracle_import.out"] --> E
```

**Diagram sources**
- [README.oracle_fdw:201-532](file://README.oracle_fdw#L201-L532)
- [sql/oracle_fdw.sql:1-120](file://sql/oracle_fdw.sql#L1-L120)
- [sql/oracle_import.sql:1-40](file://sql/oracle_import.sql#L1-L40)
- [expected/oracle_import.out:1-76](file://expected/oracle_import.out#L1-L76)

**Section sources**
- [README.oracle_fdw:201-532](file://README.oracle_fdw#L201-L532)
- [sql/oracle_fdw.sql:1-120](file://sql/oracle_fdw.sql#L1-L120)
- [sql/oracle_import.sql:1-40](file://sql/oracle_import.sql#L1-L40)
- [expected/oracle_import.out:1-76](file://expected/oracle_import.out#L1-L76)

## Core Components
- Foreign server and user mapping: a remote Oracle connection profile with connection string, isolation level, NLS, and timezone behavior.
- Foreign table definitions: PostgreSQL column-to-Oracle type mappings, `key` options for row identification, and table-level options such as `prefetch`, `lob_prefetch`, `readonly`, and `sample_percent`.
- Schema import: `IMPORT FOREIGN SCHEMA ... FROM SERVER` for bulk generation of foreign tables from an Oracle schema.
- Query execution engine: WHERE and ORDER BY pushdown, join pushdown under restrictions, EXPLAIN support, and RETURNING clause handling.
- Data modification: INSERT, UPDATE, DELETE over foreign tables with transaction forwarding and serialization constraints.

**Section sources**
- [README.oracle_fdw:201-532](file://README.oracle_fdw#L201-L532)
- [sql/oracle_fdw.sql:1-120](file://sql/oracle_fdw.sql#L1-L120)

## Architecture Overview
The system composes PostgreSQL’s FDW framework with oracle_fdw to translate SQL operations into Oracle SQL where possible.

```mermaid
sequenceDiagram
    participant Client as "Client"
    participant PG as "PostgreSQL"
    participant FDW as "oracle_fdw"
    participant ORA as "Oracle"

    Client->>PG: SELECT / INSERT / UPDATE / DELETE
    PG->>FDW: Plan and deparse operation
    alt Pushdown possible
        FDW->>ORA: Translated Oracle SQL
        ORA-->>FDW: Result rows or status
    else No pushdown
        FDW->>ORA: Fetch base columns
        FDW->>FDW: Local evaluation
    end
    FDW-->>PG: Rows / affected-row counts
    PG-->>Client: Final result
```

**Diagram sources**
- [README.oracle_fdw:750-900](file://README.oracle_fdw#L750-L900)
- [sql/oracle_fdw.sql:200-400](file://sql/oracle_fdw.sql#L200-L400)

## Detailed Component Analysis

### CREATE FOREIGN TABLE Syntax and Options
Foreign tables map PostgreSQL columns to Oracle tables, views, or derived queries. Key elements include:
- Column-level settings:
  - `OPTIONS (key 'yes'|'on')`: marks primary key columns needed for UPDATE/DELETE and RETURNING.
  - `OPTIONS (ADD|DROP|SET|RESET strip_zeros 'yes'|'no')`: controls stripping of trailing zeros for character data.
  - Generated columns are supported; they are stored locally and not sent back to Oracle.
- Table-level options:
  - `server <name>`: binds the foreign table to a defined foreign server.
  - `OPTIONS (schema '<ORACLE_SCHEMA>')`: optional Oracle schema qualifier.
  - `OPTIONS (table '<ORACLE_OBJECT>' | '(SELECT ...)')`: target Oracle table/view or a local subquery expression that can be used for write-through when simple enough.
  - `OPTIONS (prefetch <n>)`: number of rows fetched per round trip.
  - `OPTIONS (lob_prefetch <bytes>)`: LOB prefetch size.
  - `OPTIONS (readonly 'true'|'false')`: disables modifications at the table level.
  - `OPTIONS (sample_percent <percent>)`: sample percentage for ANALYZE.
  - `OPTIONS (max_long <bytes>)`: limits LONG/LONG RAW handling.
  - `OPTIONS (nchar 'true'|'false')` and `OPTIONS (set_timezone 'true'|'false')`: character set and timestamp-with-local-timezone session behavior.

Examples in the repository demonstrate:
- Full type coverage mapping including numeric, text, bytea, uuid, boolean, date/timestamp, interval, XML, and geometry.
- Creating a foreign table backed by a subquery and modifying its table option to alter the underlying select.

```mermaid
flowchart TD
  Start(["CREATE FOREIGN TABLE"]) --> Columns["Define PostgreSQL columns<br/>and column OPTIONS"]
  Columns --> TableOpts["Set table OPTIONS:<br/>server, schema, table,<br/>prefetch, lob_prefetch,<br/>readonly, sample_percent, etc."]
  TableOpts --> Validate["Validate key columns for DML"]
  Validate --> Ready["Table ready for SELECT/INSERT/UPDATE/DELETE"]
```

**Diagram sources**
- [sql/oracle_fdw.sql:1-120](file://sql/oracle_fdw.sql#L1-L120)
- [sql/oracle_fdw.sql:200-400](file://sql/oracle_fdw.sql#L200-L400)

**Section sources**
- [sql/oracle_fdw.sql:1-120](file://sql/oracle_fdw.sql#L1-L120)
- [sql/oracle_fdw.sql:200-400](file://sql/oracle_fdw.sql#L200-L400)
- [README.oracle_fdw:750-900](file://README.oracle_fdw#L750-L900)

### Schema Import with IMPORT FOREIGN SCHEMA
Bulk definition generation uses PostgreSQL’s standard `IMPORT FOREIGN SCHEMA` from the configured server. Supported import options include:
- `case`: `keep`, `lower`, or `smart` for name folding.
- `collation`: collation used during case folding.
- `dblink`: Oracle database link name if required.
- Filtering: `LIMIT TO (...)` and `EXCEPT (...)`.
- Skipping: `skip_tables`, `skip_views`, `skip_matviews`.
- Inherited table options propagated to all imported tables: `readonly`, `max_long`, `sample_percent`, `prefetch`, `lob_prefetch`, `nchar`, `set_timezone`.

The repository demonstrates importing only specific objects and inspecting both table metadata and column-level `attfdwoptions`.

```mermaid
sequenceDiagram
    participant Admin as "DBA"
    participant PG as "PostgreSQL"
    participant ORA as "Oracle"

    Admin->>PG: IMPORT FOREIGN SCHEMA "SCOTT"<br/>LIMIT TO (...)<br/>FROM SERVER oracle<br/>INTO import<br/>OPTIONS (case/collation/skip_*)
    PG->>ORA: Inspect ALL_TAB_COLUMNS via server
    ORA-->>PG: Object and column metadata
    PG->>PG: Generate CREATE FOREIGN TABLE statements
    PG-->>Admin: Created foreign tables with inherited options
```

**Diagram sources**
- [sql/oracle_import.sql:1-40](file://sql/oracle_import.sql#L1-L40)
- [expected/oracle_import.out:1-76](file://expected/oracle_import.out#L1-L76)
- [README.oracle_fdw:1000-1102](file://README.oracle_fdw#L1000-L1102)

**Section sources**
- [sql/oracle_import.sql:1-40](file://sql/oracle_import.sql#L1-L40)
- [expected/oracle_import.out:1-76](file://expected/oracle_import.out#L1-L76)
- [README.oracle_fdw:1000-1102](file://README.oracle_fdw#L1000-L1102)

### ALTER FOREIGN TABLE Operations
Modifications to existing foreign tables include:
- Adding, dropping, or resetting column options:
  - `ALTER COLUMN ... OPTIONS (ADD strip_zeros 'yes')`
  - `ALTER COLUMN ... OPTIONS (DROP strip_zeros)`
  - `ALTER COLUMN ... OPTIONS (SET|RESET ...)`
- Changing column types:
  - `ALTER COLUMN ... TYPE new_type` is supported and affects deparse behavior for subsequent DML.
- Updating table-level options:
  - `ALTER FOREIGN TABLE ... OPTIONS (SET|DROP table '<new_table_or_subquery>')`
  - Adjusting `prefetch`, `lob_prefetch`, `readonly`, `sample_percent`, and other table options.

Repository evidence includes adding/removing the `strip_zeros` column option and altering a column’s type before UPDATE with RETURNING.

```mermaid
flowchart TD
  A["ALTER FOREIGN TABLE"] --> B{"Operation Type"}
  B -->|Column Option| C["ADD/DROP/SET/RESET column OPTIONS"]
  B -->|Type Change| D["ALTER COLUMN ... TYPE new_type"]
  B -->|Table Option| E["ALTER FOREIGN TABLE ... OPTIONS (SET|DROP table|prefetch|... )"]
  C --> F["Apply to next query or DML"]
  D --> F
  E --> F
```

**Diagram sources**
- [sql/oracle_fdw.sql:200-400](file://sql/oracle_fdw.sql#L200-L400)
- [sql/oracle_fdw.sql:400-600](file://sql/oracle_fdw.sql#L400-L600)

**Section sources**
- [sql/oracle_fdw.sql:200-400](file://sql/oracle_fdw.sql#L200-L400)
- [sql/oracle_fdw.sql:400-600](file://sql/oracle_fdw.sql#L400-L600)

### INSERT, UPDATE, DELETE, and RETURNING
Data modification rules:
- Modifications are allowed unless the table is marked `readonly`.
- UPDATE and DELETE require the corresponding Oracle primary key columns to be declared with the `key` column option.
- RETURNING is supported except for columns mapped to Oracle LONG/LONG RAW.
- Triggers on foreign tables are supported; AFTER ROW triggers cannot be used with LONG/LONG RAW columns because they rely on RETURNING.
- Each modified row may incur individual network overhead due to FDW semantics; batch-friendly patterns should minimize per-row round trips.
- Transactions are forwarded to Oracle. Serialized default isolation can lead to ORA-08177 serialization failures under concurrent updates; applications should retry failed transactions. Isolation level can be tuned via the foreign server’s `isolation_level` option.

Repository evidence includes:
- Inserting many data types, updating rows, deleting rows, and testing RETURNING across multiple scenarios.
- Using generated columns and whole-row references with RETURNING.
- Demonstrating READONLY server-level configuration and its effect on DML attempts.

```mermaid
sequenceDiagram
    participant App as "Application"
    participant PG as "PostgreSQL"
    participant FDW as "oracle_fdw"
    participant ORA as "Oracle"

    App->>PG: INSERT/UPDATE/DELETE ... RETURNING
    PG->>FDW: Deparse DML
    FDW->>ORA: Row-identifying keys + values
    ORA-->>FDW: Status or returned columns
    FDW-->>PG: Rows affected or RETURNING values
    Note over PG,ORA: Per-row network cost; consider batching and indexes
```

**Diagram sources**
- [README.oracle_fdw:750-900](file://README.oracle_fdw#L750-L900)
- [sql/oracle_fdw.sql:200-400](file://sql/oracle_fdw.sql#L200-L400)

**Section sources**
- [README.oracle_fdw:750-900](file://README.oracle_fdw#L750-L900)
- [sql/oracle_fdw.sql:200-400](file://sql/oracle_fdw.sql#L200-L400)

### Query Pushdown Capabilities
WHERE conditions:
- Conditions that can be safely translated to Oracle SQL are pushed down to reduce remote data transfer and enable Oracle-side optimization.
- Safe expressions include comparisons, IN lists, ANY(array), NULLIF, COALESCE patterns, and current-date/time functions (`now()`, `transaction_timestamp()`, `current_timestamp`, `current_date`, `localtimestamp`).
- Parameterized plans preserve pushdown characteristics; EXPLAIN shows the exact Oracle query used.

ORDER BY:
- ORDER BY clauses are pushed down when safe. String sorts are generally not pushed down because PostgreSQL and Oracle sort orders may differ.
- Complex expressions in ORDER BY can be pushed down if they are translatable.

Joins:
- Joins between two foreign tables on the same server can be pushed down as a single Oracle query starting from PostgreSQL 9.6 onward.
- Restrictions:
  - Only two-table joins are pushed down.
  - Must be a SELECT statement.
  - All join conditions and WHERE clauses must be pushable.
  - Cross joins without conditions are not pushed down.
  - If a join is pushed down, ORDER BY is not additionally pushed down.
- Accurate statistics via ANALYZE are essential for correct join strategy selection.

```mermaid
flowchart TD
  Q["Query"] --> W["WHERE analysis"]
  W -->|Pushable| P1["Translate to Oracle WHERE"]
  W -->|Not Pushable| L1["Evaluate locally"]
  Q --> O["ORDER BY analysis"]
  O -->|Pushable| P2["Translate to Oracle ORDER BY"]
  O -->|Not Pushable| L2["Local sort"]
  Q --> J["Join analysis"]
  J -->|Two tables, same server, pushable| P3["Single Oracle JOIN"]
  J -->|Other cases| L3["Local join"]
```

**Diagram sources**
- [README.oracle_fdw:750-900](file://README.oracle_fdw#L750-L900)
- [sql/oracle_fdw.sql:400-600](file://sql/oracle_fdw.sql#L400-L600)

**Section sources**
- [README.oracle_fdw:750-900](file://README.oracle_fdw#L750-L900)
- [sql/oracle_fdw.sql:400-600](file://sql/oracle_fdw.sql#L400-L600)

### Advanced Configurations
- Prefetch tuning:
  - `prefetch`: increases rows fetched per network round trip.
  - `lob_prefetch`: sets LOB read-ahead buffer size.
- Batch processing:
  - Prefer fewer, larger statements to amortize per-row overhead.
  - Use COPY for large bulk loads when appropriate; foreign tables support COPY in regression tests.
- Custom type mappings:
  - Oracle-to-PostgreSQL conversion table covers CHAR/VARCHAR/CLOB/NCLOB/LONG/RAW/BLOB/LONG RAW/NUMBER/FLOAT/BINARY_FLOAT/BINARY_DOUBLE/DATE/TIMESTAMP variants/INTERVAL/XML/MDSYS.SDO_GEOMETRY.
  - For unsupported conversions, define Oracle or PostgreSQL views to cast explicitly.
- Transaction and isolation control:
  - Server-level `isolation_level` can be changed via `ALTER SERVER ... OPTIONS`.
  - Default serialized isolation may raise ORA-08177 under contention; application retries are recommended.
- Character and timezone handling:
  - `nchar` and `set_timezone` influence character encoding and TIMESTAMP WITH LOCAL TIME ZONE behavior.
  - `dbserver` connect strings support local BEQUEATH or remote TNS-style connections.

Repository evidence includes:
- Defining full type maps and adjusting `prefetch` and `lob_prefetch`.
- Setting server isolation levels and closing connections after changing timezone.
- Using COPY and partitioned foreign tables.

**Section sources**
- [README.oracle_fdw:750-900](file://README.oracle_fdw#L750-L900)
- [sql/oracle_fdw.sql:1-120](file://sql/oracle_fdw.sql#L1-L120)
- [sql/oracle_fdw.sql:400-600](file://sql/oracle_fdw.sql#L400-L600)

### DDL Generation Patterns for Metadata Synchronization
Patterns to keep Oracle and PostgreSQL metadata synchronized:
- Use `IMPORT FOREIGN SCHEMA` to regenerate or refresh foreign table definitions from the Oracle schema, applying consistent `case`, `collation`, and inherited table options.
- After DDL changes on Oracle, rerun import into a temporary namespace, compare against production, then apply diffs to recreate or alter foreign tables.
- Keep column-level `key` options aligned with Oracle primary keys to ensure UPDATE/DELETE and RETURNING work correctly.
- Maintain a small set of custom wrapper functions around `oracle_query` and `oracle_scalar` to encapsulate bind parameters and type casts, improving readability and consistency.

```mermaid
flowchart TD
  A["Detect Oracle DDL change"] --> B["Run IMPORT FOREIGN SCHEMA into staging"]
  B --> C["Compare staging vs production catalogs"]
  C --> D{"Differences?"}
  D -->|Yes| E["Generate ALTER/RECREATE statements"]
  D -->|No| F["No action"]
  E --> G["Apply in maintenance window"]
  G --> H["Re-run ANALYZE on affected foreign tables"]
```

[No sources needed since this diagram shows conceptual workflow, not actual code structure]

## Dependency Analysis
Key relationships:
- Foreign servers depend on Oracle client connectivity and environment variables (`TWO_TASK`, `ORACLE_HOME`, `ORACLE_SID`, `TNS_ADMIN`).
- Foreign tables depend on server definitions and Oracle object names.
- Query planning depends on PostgreSQL statistics; missing stats degrade plan quality.
- DML depends on primary-key marking (`key` option) and Oracle transactional behavior.

```mermaid
graph LR
  Srv["Foreign Server"] --> FT["Foreign Table"]
  FT --> Col["Columns & Options"]
  FT --> Stats["ANALYZE Statistics"]
  FT --> DML["INSERT/UPDATE/DELETE"]
  DML --> Keys["Primary Key Marking"]
  FT --> PQ["Query Pushdown"]
  PQ --> Oracle["Oracle Optimizer"]
```

**Diagram sources**
- [README.oracle_fdw:750-900](file://README.oracle_fdw#L750-L900)
- [sql/oracle_fdw.sql:400-600](file://sql/oracle_fdw.sql#L400-L600)

**Section sources**
- [README.oracle_fdw:750-900](file://README.oracle_fdw#L750-L900)
- [sql/oracle_fdw.sql:400-600](file://sql/oracle_fdw.sql#L400-L600)

## Performance Considerations
- WHERE pushdown reduces network traffic and leverages Oracle indexes.
- ORDER BY pushdown avoids local sorting when safe; avoid pushing down string sorts due to collation differences.
- Join pushdown consolidates multi-table scans into one Oracle query for two-table joins.
- Prefetch and LOB prefetch improve throughput for large datasets.
- ANALYZE is critical for accurate cardinality estimates; use `sample_percent` to accelerate ANALYZE on large tables.
- DML per-row overhead can be significant; prefer bulk operations and minimize per-row calls.
- Serialized isolation may cause ORA-08177 under concurrency; tune isolation level or redesign update patterns.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and remedies:
- Constraint validation:
  - Ensure Oracle primary key columns are marked with `key 'yes'`; otherwise UPDATE/DELETE will fail or behave unexpectedly.
  - Verify that generated columns do not interfere with key requirements.
- Index usage:
  - Confirm that WHERE conditions are pushable; check EXPLAIN VERBOSE to see the Oracle query and validate index access paths on Oracle.
  - Keep Oracle statistics up to date so Oracle’s optimizer chooses good plans.
- Query plan analysis:
  - Use `EXPLAIN (VERBOSE)` to view the Oracle query and execution plan when supported.
  - Check whether ORDER BY was pushed down; string sorts typically remain local.
- Serialization errors:
  - ORA-08177 indicates serialization failure; retry transactions and consider adjusting `isolation_level` at the server level.
- Type conversion errors:
  - Mismatched PostgreSQL types for Oracle columns can fail at runtime; align types according to the documented conversion table.
  - For XMLTYPE, RAW, LOBs, and LONG/LONG RAW, use explicit casts or wrappers.
- Embedded NUL bytes:
  - Values containing embedded NUL bytes are rejected; remove them on the Oracle side or filter them out.
- Connection and environment:
  - Ensure Oracle client libraries and environment variables are available to the PostgreSQL process.
  - Use `oracle_diag()` and connection inspection to verify versions and environment variables.

**Section sources**
- [README.oracle_fdw:750-900](file://README.oracle_fdw#L750-L900)
- [sql/oracle_fdw.sql:400-600](file://sql/oracle_fdw.sql#L400-L600)

## Conclusion
oracle_fdw enables efficient integration of Oracle objects into PostgreSQL through well-defined foreign tables. By combining precise column and table options, schema import utilities, robust pushdown mechanisms, and disciplined DDL synchronization practices, teams can maintain reliable, high-performance integrations. Careful attention to primary-key marking, statistics, transaction isolation, and type conversions ensures predictable behavior and optimal query plans.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### A. Example Reference Paths
- Minimal setup and basic foreign table creation: [sql/oracle_fdw.sql:1-120](file://sql/oracle_fdw.sql#L1-L120)
- Full type mapping and DML examples: [sql/oracle_fdw.sql:200-400](file://sql/oracle_fdw.sql#L200-L400)
- EXPLAIN, parameters, current_timestamp/date, subplans, COPY, partitions, triggers, ORDER BY pushdown: [sql/oracle_fdw.sql:400-600](file://sql/oracle_fdw.sql#L400-L600)
- Additional dynamic function and transaction behavior tests: [sql/oracle_fdw.sql:600-943](file://sql/oracle_fdw.sql#L600-L943)
- Schema import examples and expected outputs: [sql/oracle_import.sql:1-40](file://sql/oracle_import.sql#L1-L40), [expected/oracle_import.out:1-76](file://expected/oracle_import.out#L1-L76)
- Options, types, pushdown rules, join limitations, DML caveats, EXPLAIN, ANALYZE, and IMPORT FOREIGN SCHEMA options: [README.oracle_fdw:750-1102](file://README.oracle_fdw#L750-L1102)