# Creating Foreign Tables

<cite>
**Referenced Files in This Document**   
- [README.oracle_fdw](file://README.oracle_fdw)
- [doc/usage-examples.md](file://doc/usage-examples.md)
- [sql/oracle_fdw.sql](file://sql/oracle_fdw.sql)
- [oracle_fdw.c](file://oracle_fdw.c)
- [oracle_fdw.h](file://oracle_fdw.h)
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
This document explains how to create Oracle foreign tables in PostgreSQL using the `oracle_fdw` extension. It covers the complete object model required for a working setup, the full syntax and options available for foreign servers, user mappings, and foreign tables, and the column-level options that control key identification, string handling, nullability representation, and related behavior. It also documents data type mapping between Oracle and PostgreSQL, constraint handling relevant to primary keys and query optimization, practical examples for tables, views, materialized views, and arbitrary queries, plus best practices for naming, performance tuning with prefetch options, and security considerations around user mappings and remote execution functions.

## Project Structure
The repository provides:
- Extension implementation and option validation in C code.
- SQL scripts defining test fixtures, sample foreign tables, and remote Oracle objects.
- User-facing documentation describing options, usage patterns, limitations, and troubleshooting.

```mermaid
graph TB
    A["PostgreSQL Server"] --> B["oracle_fdw Extension"]
    B --> C["Foreign Data Wrapper<br/>oracle_fdw"]
    C --> D["Foreign Server<br/>(dbserver, isolation_level, nchar, set_timezone)"]
    C --> E["User Mapping<br/>(user, password)"]
    C --> F["Foreign Table<br/>(schema, table, dblink,<br/>max_long, readonly,<br/>sample_percent, prefetch,<br/>lob_prefetch)"]
    F --> G["Column Options<br/>(key, strip_zeros)"]
    F --> H["Oracle Database"]
```

**Diagram sources**
- [README.oracle_fdw:532-750](file://README.oracle_fdw#L532-L750)
- [sql/oracle_fdw.sql:1-210](file://sql/oracle_fdw.sql#L1-L210)

**Section sources**
- [README.oracle_fdw:1-200](file://README.oracle_fdw#L1-L200)
- [sql/oracle_fdw.sql:1-210](file://sql/oracle_fdw.sql#L1-L210)

## Core Components
To access an Oracle table from PostgreSQL, you typically create four database objects:

| Object | Purpose | Key Options |
|---|---|---|
| Foreign Data Wrapper | Declares the `oracle_fdw` wrapper | Usually created by the extension; can be customized (for example, different `nls_lang`) |
| Foreign Server | Defines connection parameters to Oracle | `dbserver`, `isolation_level`, `nchar`, `set_timezone` |
| User Mapping | Maps a PostgreSQL role to Oracle credentials | `user`, `password` |
| Foreign Table | Declares the remote Oracle object as a local table | `schema`, `table`, `dblink`, `max_long`, `readonly`, `sample_percent`, `prefetch`, `lob_prefetch`; per-column `key`, `strip_zeros` |

The wrapper is installed automatically when you create the extension. The server describes how to connect to Oracle. The user mapping authenticates the session. The foreign table maps Oracle columns to PostgreSQL columns and tells the wrapper which remote object to read or modify.

**Section sources**
- [README.oracle_fdw:1-200](file://README.oracle_fdw#L1-L200)
- [README.oracle_fdw:532-750](file://README.oracle_fdw#L532-L750)
- [sql/oracle_fdw.sql:1-100](file://sql/oracle_fdw.sql#L1-L100)

## Architecture Overview
The end-to-end flow begins with a PostgreSQL statement against a foreign table. The planner may push down filters, ordering, and joins to Oracle when possible. The executor then builds an Oracle query, binds parameters, fetches rows using the configured prefetch settings, converts values to PostgreSQL types, and returns them to the caller.

```mermaid
sequenceDiagram
    participant Client as "Client"
    participant PG as "PostgreSQL Planner/Executor"
    participant FDW as "oracle_fdw"
    participant OCI as "Oracle Client Library"
    participant ORA as "Oracle Database"

    Client->>PG: Query on foreign table
    PG->>FDW: Plan foreign scan
    FDW->>FDW: Parse foreign/server/table/column options
    FDW->>OCI: Prepare Oracle statement
    OCI->>ORA: Execute query
    ORA-->>OCI: Rows
    OCI-->>FDW: Prefetched rows
    FDW->>FDW: Convert Oracle values to PostgreSQL types
    FDW-->>PG: Rows for outer query
    PG-->>Client: Result
```

**Diagram sources**
- [oracle_fdw.c:3378-3388](file://oracle_fdw.c#L3378-L3388)
- [oracle_fdw.c:4316-4320](file://oracle_fdw.c#L4316-L4320)
- [README.oracle_fdw:750-885](file://README.oracle_fdw#L750-L885)

## Detailed Component Analysis

### Foreign Data Wrapper
The extension installs the `oracle_fdw` foreign data wrapper with handler and validator functions. You normally do not need to recreate it unless you require a custom global default such as `nls_lang`.

Key points:
- The wrapper itself has limited persistent configuration through its own options.
- Most connection and authentication configuration lives at the server and user-mapping levels.
- Modifying the default wrapper can lose changes after dump/restore; creating a new wrapper avoids this issue.

**Section sources**
- [README.oracle_fdw:1-200](file://README.oracle_fdw#L1-L200)

### Foreign Server Options
A foreign server defines how `oracle_fdw` connects to Oracle.

| Option | Required | Default | Meaning |
|---|---:|---:|---|
| `dbserver` | Yes | None | Oracle connection string. Use an empty string for a local BEQUEATH connection. |
| `isolation_level` | No | `serializable` | Transaction isolation level for Oracle: `serializable`, `read_committed`, or `read_only`. |
| `nchar` | No | Off | Enables more expensive character conversion needed for NCHAR/NVARCHAR2 values outside the database character set. |
| `set_timezone` | No | Off | Sets the Oracle session time zone to the current PostgreSQL `timezone` value on connection. |

Important behavior:
- Read stability across repeated scans matters because Oracle tables can be scanned more than once during a single PostgreSQL statement.
- `serializable` and `read_only` provide stronger consistency guarantees; `read_committed` avoids some Oracle serialization errors but can introduce inconsistencies if the same table is rescanned.
- `set_timezone` is useful when converting Oracle `TIMESTAMP WITH LOCAL TIME ZONE` to PostgreSQL `timestamp without time zone`.

**Section sources**
- [README.oracle_fdw:532-750](file://README.oracle_fdw#L532-L750)
- [oracle_fdw.c:541-553](file://oracle_fdw.c#L541-L553)
- [oracle_fdw.c:2902-2912](file://oracle_fdw.c#L2902-L2912)

### User Mapping Options
A user mapping associates a PostgreSQL role with Oracle credentials.

| Option | Required | Meaning |
|---|---:|---|
| `user` | Yes | Oracle username. An empty string enables external authentication. |
| `password` | Yes | Oracle password. Omit or leave blank when using external authentication. |

Security considerations:
- Remote execution functions (`oracle_execute`, `oracle_query`, `oracle_scalar`, `oracle_call`, `oracle_exec`) run with the permissions of the current user's mapping.
- These functions are revoked from `PUBLIC` after installation or upgrade; grant `EXECUTE` only to roles that need it.

**Section sources**
- [README.oracle_fdw:532-750](file://README.oracle_fdw#L532-L750)
- [README.oracle_fdw:201-260](file://README.oracle_fdw#L201-L260)
- [doc/usage-examples.md:1-60](file://doc/usage-examples.md#L1-L60)

### Foreign Table Syntax and Schema Mapping
A foreign table declares a PostgreSQL-side schema over an Oracle object. The general pattern is:

- Create a foreign table with PostgreSQL column definitions.
- Attach the table to a foreign server using `SERVER`.
- Provide Oracle identity options under `OPTIONS`.
- Mark primary-key columns with the `key` column option.
- Optionally configure per-table behavior such as `readonly`, `prefetch`, and `lob_prefetch`.

Required table options:
- `table`: The exact Oracle table name, including case as stored in Oracle’s catalog. Normally uppercase.
- `schema`: Optional Oracle schema or owner. Also normally uppercase.
- `dblink`: Optional Oracle database link name.

Optional table options:
- `max_long`: Maximum length for LONG, LONG RAW, and XMLTYPE columns.
- `readonly`: Disables INSERT, UPDATE, DELETE when true.
- `sample_percent`: Controls sampling percentage used by ANALYZE.
- `prefetch`: Number of rows fetched per round-trip.
- `lob_prefetch`: Number of bytes prefetched for LOBs.

For arbitrary Oracle queries instead of a simple table, set `table` to a parenthesized query. In that case, avoid setting `schema`, and consider enabling `readonly` to prevent confusing Oracle error messages when PostgreSQL attempts DML.

```mermaid
flowchart TD
    Start["CREATE FOREIGN TABLE"] --> Columns["Define PostgreSQL columns"]
    Columns --> Server["Attach SERVER"]
    Server --> Identity["Set OPTIONS(schema, table, dblink)"]
    Identity --> Behavior{"Simple table or query?"}
    Behavior -->|Table| KeyCols["Mark key columns"]
    Behavior -->|Query| ReadOnly["Consider readonly"]
    KeyCols --> Tuning["Tune prefetch and lob_prefetch"]
    ReadOnly --> Tuning
    Tuning --> End["Use like a normal table"]
```

**Diagram sources**
- [sql/oracle_fdw.sql:149-210](file://sql/oracle_fdw.sql#L149-L210)
- [README.oracle_fdw:650-750](file://README.oracle_fdw#L650-L750)

**Section sources**
- [sql/oracle_fdw.sql:149-210](file://sql/oracle_fdw.sql#L149-L210)
- [README.oracle_fdw:650-750](file://README.oracle_fdw#L650-L750)
- [oracle_fdw.c:3009-3031](file://oracle_fdw.c#L3009-L3031)

### Column Options
Column options apply to individual columns declared in the foreign table.

| Option | Scope | Default | Meaning |
|---|---:|---:|---|
| `key` | Column | False | Marks the column as part of the primary key. All primary-key columns must be marked for UPDATE and DELETE to work. |
| `strip_zeros` | Column | False | Removes ASCII zero characters from string transfers. Only meaningful for `character`, `character varying`, and `text`. |

Notes:
- `nullable` is not a supported column option. Nullability is represented by standard PostgreSQL column null constraints.
- `updatable` is not a supported column option. Write capability is controlled at the table level by `readonly`.
- `generated` is not a column option supported by oracle_fdw. Generated columns are handled by PostgreSQL’s generated-column mechanism, and the implementation checks for generated columns during planning.
- `hidden` is not a supported column option. Hiddenness is a PostgreSQL visibility concept rather than an oracle_fdw column option.

Validation and usage:
- The wrapper validates unknown column options and raises an error for unsupported names.
- When generating statements, the wrapper emits `NOT NULL` when the source column is non-null, and marks key columns accordingly.

**Section sources**
- [README.oracle_fdw:700-750](file://README.oracle_fdw#L700-L750)
- [oracle_fdw.c:2129-2134](file://oracle_fdw.c#L2129-L2134)
- [oracle_fdw.c:3282-3285](file://oracle_fdw.c#L3282-L3285)
- [oracle_fdw.c:3514-3521](file://oracle_fdw.c#L3514-L3521)
- [oracle_fdw.c:2183-2185](file://oracle_fdw.c#L2183-L2185)

### Data Type Mapping
oracle_fdw translates Oracle types to PostgreSQL types according to a documented mapping.

| Oracle Type | Supported PostgreSQL Types | Notes |
|---|---|---|
| `CHAR` | `char`, `varchar`, `text` | |
| `NCHAR` | `char`, `varchar`, `text` | May require `nchar` on the server for unrepresentable characters. |
| `VARCHAR2` | `char`, `varchar`, `text`, `json` | |
| `NVARCHAR2` | `char`, `varchar`, `text` | |
| `CLOB` | `char`, `varchar`, `text`, `json` | |
| `NCLOB` | `char`, `varchar`, `text`, `json` | |
| `LONG` | `char`, `varchar`, `text` | Controlled by `max_long`. |
| `RAW` | `uuid`, `bytea` | Transferred as hex text internally; `bytea` gives binary form. |
| `BLOB` | `bytea` | |
| `BFILE` | `bytea` | Read-only. |
| `LONG RAW` | `bytea` | Controlled by `max_long`. |
| `NUMBER` | `numeric`, `float4`, `float8`, `char`, `varchar`, `text` | |
| `NUMBER(n,m)` with `m <= 0` | `numeric`, `float4`, `float8`, `int2`, `int4`, `int8`, `boolean`, `char`, `varchar`, `text` | Converting `NUMBER` to boolean treats `0` as false and other values as true. |
| `FLOAT` | `numeric`, `float4`, `float8`, `char`, `varchar`, `text` | |
| `BINARY_FLOAT` | `numeric`, `float4`, `float8`, `char`, `varchar`, `text` | |
| `BINARY_DOUBLE` | `numeric`, `float4`, `float8`, `char`, `varchar`, `text` | |
| `DATE` | `date`, `timestamp`, `timestamptz`, `char`, `varchar`, `text` | PostgreSQL `date` discards time. |
| `TIMESTAMP` | `date`, `timestamp`, `timestamptz`, `char`, `varchar`, `text` | |
| `TIMESTAMP WITH TIME ZONE` | `date`, `timestamp`, `timestamptz`, `char`, `varchar`, `text` | |
| `TIMESTAMP WITH LOCAL TIME ZONE` | `date`, `timestamp`, `timestamptz`, `char`, `varchar`, `text` | Consider `set_timezone` when converting to `timestamp without time zone`. |
| `INTERVAL YEAR TO MONTH` | `interval`, `char`, `varchar`, `text` | |
| `INTERVAL DAY TO SECOND` | `interval`, `char`, `varchar`, `text` | |
| `XMLTYPE` | `xml`, `char`, `varchar`, `text` | Insert/update limits apply to VARCHAR2 maximums. |
| `MDSYS.SDO_GEOMETRY` | `geometry` | Requires PostGIS support. |

Implicit conversions:
- oracle_fdw automatically performs conversions within the supported mapping when columns are actually used.
- Unsupported conversions can sometimes be bypassed by declaring dummy columns that are never accessed, but this does not work for modification paths.

Explicit conversions:
- For dynamic query functions, values are transferred as text and converted by PostgreSQL input functions; convert LOBs, LONG, LONG RAW, and user-defined types explicitly on the Oracle side.
- For `RAW`, declare result columns as `text` for hex representation or `bytea` for binary data.

Limits and edge cases:
- A PostgreSQL `date` loses the time component from Oracle `DATE`.
- Values containing embedded NUL bytes are rejected.
- Very wide columns can exceed memory buffers; restrict width remotely or cast appropriately.

**Section sources**
- [README.oracle_fdw:750-885](file://README.oracle_fdw#L750-L885)
- [README.oracle_fdw:300-330](file://README.oracle_fdw#L300-L330)
- [README.oracle_fdw:430-470](file://README.oracle_fdw#L430-L470)
- [oracle_fdw.h:105-145](file://oracle_fdw.h#L105-L145)

### Constraint Handling and Query Optimization
oracle_fdw recognizes primary-key columns through the `key` column option. This affects:

- Update and delete operations: all primary-key columns must have `key` set.
- Error reporting: missing key options produce hints indicating that primary-key columns were not fully marked.
- Pushdown and optimizer decisions: knowing key columns helps PostgreSQL reason about uniqueness and join strategies.

Primary keys and unique constraints:
- oracle_fdw does not enforce Oracle constraints directly through PostgreSQL constraints. Instead, marking key columns allows the wrapper to construct correct update/delete statements and lets the planner use key information where appropriate.
- Unique constraints on Oracle are not exposed as PostgreSQL unique constraints by default. If you rely on unique constraints for query optimization, expose them through a view or additional metadata, or ensure your queries are selective enough to benefit from Oracle indexes.

Where clause and order-by pushdown:
- Simple WHERE conditions are pushed down to Oracle whenever safe.
- ORDER BY clauses are pushed down where possible, except for character-string sorting, because PostgreSQL and Oracle sort orders are not guaranteed to match.
- Choose PostgreSQL column types that match Oracle types to maximize pushdown.

Joins:
- Joins between two foreign tables on the same server can be pushed down to Oracle.
- Joins involving three or more tables are not pushed down.
- Cross joins without conditions are not pushed down.
- When a join is pushed down, ORDER BY is not pushed down.

**Section sources**
- [README.oracle_fdw:800-885](file://README.oracle_fdw#L800-L885)
- [oracle_fdw.c:2084-2144](file://oracle_fdw.c#L2084-L2144)
- [oracle_fdw.c:2736-2786](file://oracle_fdw.c#L2736-L2786)

### Practical Examples

#### Example 1: Minimal Setup
Create the extension, a foreign server, and a user mapping before defining any foreign tables.

- Create extension.
- Create foreign server with `dbserver ''` for a local BEQUEATH connection.
- Create user mapping for the current PostgreSQL role.

This establishes the connection context needed for later foreign tables.

**Section sources**
- [doc/usage-examples.md:1-60](file://doc/usage-examples.md#L1-L60)

#### Example 2: Foreign Table Over an Oracle Table
Define a PostgreSQL foreign table whose columns correspond to an Oracle table.

- Use `SERVER` to attach the table to the previously created server.
- Set `OPTIONS(table 'ORACLE_TABLE_NAME')`.
- Mark primary-key columns with `OPTIONS(key 'yes')`.
- Add `prefetch` and `lob_prefetch` if needed.

This is the most common pattern for reading and modifying Oracle tables.

**Section sources**
- [sql/oracle_fdw.sql:149-170](file://sql/oracle_fdw.sql#L149-L170)
- [README.oracle_fdw:650-750](file://README.oracle_fdw#L650-L750)

#### Example 3: Foreign Table Over an Oracle View
Views behave like tables for foreign-table purposes when they return a compatible column set.

- Define the foreign table pointing at the view name.
- Mark key columns only if the view preserves a stable primary key.
- Be aware that complex views may limit pushdown and statistics collection.

**Section sources**
- [sql/oracle_fdw.sql:60-120](file://sql/oracle_fdw.sql#L60-L120)
- [README.oracle_fdw:700-750](file://README.oracle_fdw#L700-L750)

#### Example 4: Foreign Table Over an Oracle Materialized View
Materialized views can be treated like regular tables when queried through oracle_fdw.

- Point the foreign table at the materialized view name.
- Keep in mind refresh policies and stale data.
- Statistics collection may fail for complex Oracle views.

**Section sources**
- [sql/oracle_fdw.sql:120-148](file://sql/oracle_fdw.sql#L120-L148)
- [README.oracle_fdw:700-750](file://README.oracle_fdw#L700-L750)

#### Example 5: Foreign Table Over an Arbitrary Oracle Query
When you need filtering or projection at the Oracle side, set `table` to a parenthesized query.

- Do not set `schema` when using a query.
- Consider setting `readonly` to avoid confusing DML errors.
- Use this for lightweight remote filtering, such as limiting rows with `ROWNUM` or `FETCH FIRST`.

**Section sources**
- [sql/oracle_fdw.sql:434-438](file://sql/oracle_fdw.sql#L434-L438)
- [README.oracle_fdw:650-750](file://README.oracle_fdw#L650-L750)

### Best Practices

#### Naming Conventions
- Use uppercase Oracle identifiers unless your Oracle environment uses quoted lowercase identifiers.
- Match the exact case stored in Oracle system catalogs for `schema`, `table`, and `dblink`.
- Keep PostgreSQL column names readable and distinct from Oracle internal names to reduce confusion.

#### Performance Tuning
- Tune `prefetch` for narrow-row scans; higher values increase memory use.
- Tune `lob_prefetch` for large LOBs; larger values reduce round trips but allocate more memory.
- Avoid prefetching geometry columns; the implementation disables array prefetching for `MDSYS.SDO_GEOMETRY`.
- Use `readonly` for read-only objects to prevent accidental DML overhead and errors.
- Collect statistics with ANALYZE; use `sample_percent` for very large tables when full analysis is too expensive.

#### Security Considerations
- Limit who can execute remote SQL functions.
- Grant `EXECUTE` on `oracle_execute`, `oracle_query`, `oracle_scalar`, `oracle_call`, and `oracle_exec` only to necessary roles.
- Prefer external authentication by leaving the Oracle user mapping password empty when possible.
- Remember that DDL in Oracle issues an implicit COMMIT and can affect transaction semantics.

**Section sources**
- [README.oracle_fdw:532-885](file://README.oracle_fdw#L532-L885)
- [doc/usage-examples.md:1-60](file://doc/usage-examples.md#L1-L60)
- [oracle_fdw.c:3378-3388](file://oracle_fdw.c#L3378-L3388)
- [oracle_fdw.c:4247-4247](file://oracle_fdw.c#L4247-L4247)

## Dependency Analysis
The following diagram shows the main runtime dependencies among extension components.

```mermaid
graph LR
    SQLScript["SQL Fixture Script<br/>sql/oracle_fdw.sql"] --> ExtDoc["Extension Documentation<br/>README.oracle_fdw"]
    Impl["Implementation<br/>oracle_fdw.c"] --> Header["Shared Definitions<br/>oracle_fdw.h"]
    ExtDoc --> Impl
    SQLScript --> Impl
    Impl --> OracleDB["Oracle Database"]
```

**Diagram sources**
- [sql/oracle_fdw.sql:1-210](file://sql/oracle_fdw.sql#L1-L210)
- [README.oracle_fdw:1-200](file://README.oracle_fdw#L1-L200)
- [oracle_fdw.c:1-200](file://oracle_fdw.c#L1-L200)
- [oracle_fdw.h:1-100](file://oracle_fdw.h#L1-L100)

**Section sources**
- [sql/oracle_fdw.sql:1-210](file://sql/oracle_fdw.sql#L1-L210)
- [README.oracle_fdw:1-200](file://README.oracle_fdw#L1-L200)
- [oracle_fdw.c:1-200](file://oracle_fdw.c#L1-L200)
- [oracle_fdw.h:1-100](file://oracle_fdw.h#L1-L100)

## Performance Considerations
- Use appropriate `prefetch` values for small rows; large prefetch sizes consume PostgreSQL memory and may cause out-of-memory conditions.
- Increase `lob_prefetch` when typical LOBs are large; otherwise, each oversized LOB triggers extra network round trips.
- Geometry columns disable array prefetching, so tune expectations accordingly.
- Rely on WHERE and ORDER BY pushdown by matching PostgreSQL and Oracle types.
- Use remote row-limiting constructs for bulk dynamic queries when you need to reduce remote work, because `LIMIT` in PostgreSQL does not stop Oracle fetching for `oracle_query`.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide

Common issues and remedies:

| Symptom | Likely Cause | Remedy |
|---|---|---|
| UPDATE or DELETE fails | Missing `key` option on primary-key columns | Mark all primary-key columns with `OPTIONS(key 'yes')`. |
| Unexpected inconsistency after JOIN or repeated scan | Using `read_committed` while the table is rescanned | Prefer `serializable` or `read_only`, or redesign queries to avoid rescan. |
| Character conversion problems with NCHAR/NVARCHAR2 | Database character set cannot represent the value | Enable `nchar` on the server, accepting the performance cost. |
| Time-zone conversion problems | `TIMESTAMP WITH LOCAL TIME ZONE` mapped to `timestamp` | Enable `set_timezone` on the server or set `ORA_SDTZ`. |
| Truncated LONG/LONG RAW/XMLTYPE | Value exceeds `max_long` | Increase `max_long`, keeping memory implications in mind. |
| Embedded NUL byte error | PostgreSQL cannot represent NUL in text | Remove or replace the NUL byte on the Oracle side. |
| Large result buffer error | Declared column wider than supported text buffer | Cast or truncate on the Oracle side. |
| Remote function call rejected | Statement is DML or block passed to query interface | Use `oracle_call` or `oracle_exec` for PL/SQL blocks and procedures. |

**Section sources**
- [README.oracle_fdw:532-885](file://README.oracle_fdw#L532-L885)
- [oracle_fdw.c:2084-2144](file://oracle_fdw.c#L2084-L2144)
- [oracle_fdw.c:2736-2786](file://oracle_fdw.c#L2736-L2786)

## Conclusion
Creating Oracle foreign tables with `oracle_fdw` involves four layers: the foreign data wrapper, the foreign server, the user mapping, and the foreign table. Correctly configuring `dbserver`, `user`, and `password`, then pointing the foreign table at the right Oracle `schema` and `table`, is the foundation. Marking primary-key columns with `key`, choosing appropriate PostgreSQL types, and tuning `prefetch` and `lob_prefetch` are essential for reliable updates and good performance. Where needed, extend the setup with views, materialized views, or arbitrary Oracle queries, and always consider security by restricting remote execution privileges and preferring external authentication when possible.

[No sources needed since this section summarizes without analyzing specific files]