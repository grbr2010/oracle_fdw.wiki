# Configuration Reference

<cite>
**Referenced Files in This Document**
- [README.oracle_fdw](file://README.oracle_fdw)
- [oracle_fdw.h](file://oracle_fdw.h)
- [doc/usage-examples.md](file://doc/usage-examples.md)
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
This configuration reference documents all Oracle FDW options that affect connection, authentication, foreign table access, column behavior, NLS and timezone handling, security, and performance. It is intended for DBAs and application engineers configuring PostgreSQL to access Oracle through the `oracle_fdw` extension.

The repository provides:
- A comprehensive options section covering foreign data wrapper, foreign server, user mapping, and foreign table settings.
- Column-level options controlling primary key identification and character conversion behavior.
- Connection caching and transaction state tracking relevant to pooling and resource management.
- Security guidance around privilege delegation through user mappings and direct SQL execution functions.

## Project Structure
The documentation draws from:
- The extension README, which defines every option and explains behavior, limits, and usage scenarios.
- The shared header file, which defines internal structures for connections, sessions, environments, and column metadata.
- The usage examples document, which shows minimal setup patterns and bind parameter conventions.

```mermaid
graph TB
  PG["PostgreSQL Server"]
  FDW["oracle_fdw Extension"]
  ORA["Oracle Database"]
  ENV["Oracle Client Environment"]

  PG --> FDW
  FDW --> ORA
  FDW --> ENV
```

[No sources needed since this diagram shows a conceptual project layout]

**Section sources**
- [README.oracle_fdw](file://README.oracle_fdw)
- [oracle_fdw.h](file://oracle_fdw.h)
- [doc/usage-examples.md](file://doc/usage-examples.md)

## Core Components
This section summarizes the configuration surfaces covered by this reference:

| Configuration Surface | Purpose | Primary Options |
|---|---|---|
| Foreign data wrapper | Global extension-wide defaults | `nls_lang` |
| Foreign server | Remote Oracle connectivity, session defaults, isolation level, character and timezone behavior | `dbserver`, `isolation_level`, `nchar`, `set_timezone` |
| User mapping | Oracle identity and credentials per PostgreSQL role | `user`, `password` |
| Foreign table | Remote object access, read-only enforcement, prefetching, LOB prefetching, statistics sampling | `table`, `dblink`, `schema`, `max_long`, `readonly`, `sample_percent`, `prefetch`, `lob_prefetch` |
| Column options | Primary key identification and string zero-stripping | `key`, `strip_zeros` |

**Section sources**
- [README.oracle_fdw:532-885](file://README.oracle_fdw#L532-L885)
- [oracle_fdw.h:30-100](file://oracle_fdw.h#L30-L100)

## Architecture Overview
The following diagram maps the main configuration layers to their runtime effect on Oracle connections and queries.

```mermaid
flowchart TD
  Wrapper["Foreign Data Wrapper<br/>Options: nls_lang"] --> Server["Foreign Server<br/>Options: dbserver, isolation_level,<br/>nchar, set_timezone"]
  Server --> Mapping["User Mapping<br/>Options: user, password"]
  Mapping --> Table["Foreign Table<br/>Options: table, schema, dblink,<br/>max_long, readonly, sample_percent,<br/>prefetch, lob_prefetch"]
  Table --> Column["Column Options<br/>Options: key, strip_zeros"]
  Column --> Session["Oracle Session<br/>Connection, Transaction, NLS, Timezone"]
  Session --> Query["Remote Query Execution"]
```

**Diagram sources**
- [README.oracle_fdw:532-885](file://README.oracle_fdw#L532-L885)
- [oracle_fdw.h:30-100](file://oracle_fdw.h#L30-L100)

## Detailed Component Analysis

### Foreign Data Wrapper Option: `nls_lang`
- **Scope**: Extension-wide.
- **Type**: String.
- **Default**: Not explicitly set; oracle_fdw attempts automatic behavior and warns when it cannot determine the correct setting.
- **Behavior**: Sets the Oracle `NLS_LANG` environment variable used when establishing connections.
- **Impact**: Controls character set and language formatting for Oracle client operations. Must match your database encoding.
- **Recommendation**: Only override if you understand your Oracle client and database NLS configuration. Automatic detection is preferred unless you have a specific requirement.

**Section sources**
- [README.oracle_fdw:532-600](file://README.oracle_fdw#L532-L600)

### Foreign Server Options

#### `dbserver`
- **Scope**: Per foreign server.
- **Required**: Yes.
- **Type**: String.
- **Format**: Any Oracle-supported connect string format. An empty string selects a local BEQUEATH connection.
- **Examples in practice**: Remote connect strings such as `//host:port/SERVICE`; local connections use an empty value.
- **Impact**: Determines how the Oracle client connects to the remote database.
- **Security note**: Connect strings can contain sensitive host or service information; protect server definitions accordingly.

**Section sources**
- [README.oracle_fdw:532-600](file://README.oracle_fdw#L532-L600)
- [doc/usage-examples.md:1-40](file://doc/usage-examples.md#L1-L40)

#### `isolation_level`
- **Scope**: Per foreign server.
- **Type**: Enum-like string.
- **Default**: `serializable`.
- **Allowed values**: `serializable`, `read_committed`, `read_only`.
- **Behavior**: Controls Oracle transaction isolation at the session level.
- **Consistency implications**:
  - `serializable` and `read_only` provide read stability across repeated scans within a PostgreSQL statement.
  - `read_committed` avoids some Oracle serialization errors but risks inconsistencies when a scan may be executed more than once, such as in nested loop joins.
- **Recommendation**: Use `serializable` or `read_only` for correctness. Use `read_committed` only after verifying execution plans and accepting consistency risks.

**Section sources**
- [README.oracle_fdw:600-680](file://README.oracle_fdw#L600-L680)

#### `nchar`
- **Scope**: Per foreign server.
- **Type**: Boolean.
- **Default**: Off.
- **Behavior**: Enables more expensive character conversion on the Oracle side when tables contain `NCHAR` or `NVARCHAR2` columns with characters not representable in the Oracle database character set.
- **Performance impact**: Noticeable overhead.
- **Known limitation**: Can trigger `ORA-01461` for UPDATE statements with large strings.
- **Recommendation**: Enable only when required by NCHAR/NVARCHAR2 content.

**Section sources**
- [README.oracle_fdw:600-680](file://README.oracle_fdw#L600-L680)

#### `set_timezone`
- **Scope**: Per foreign server.
- **Type**: Boolean.
- **Default**: Off.
- **Behavior**: Sets the Oracle session time zone to the current PostgreSQL `timezone` parameter when opening a connection.
- **Use case**: Converting Oracle `TIMESTAMP WITH LOCAL TIME ZONE` columns to PostgreSQL `timestamp without time zone`.
- **Caveats**:
  - Changing PostgreSQL `timezone` after a connection is established does not update the Oracle session time zone.
  - Call `oracle_close_connections()` to force a new connection after changing the setting.
  - Unrecognized time zones cause connection failures.
- **Fallback**: If the Oracle time zone is not recognized, adjust PostgreSQL `timezone`, leave the option off, or configure `ORA_SDTZ` in the PostgreSQL server environment.

**Section sources**
- [README.oracle_fdw:600-680](file://README.oracle_fdw#L600-L680)

### User Mapping Options

#### `user`
- **Scope**: Per PostgreSQL role and foreign server mapping.
- **Required**: Yes.
- **Type**: String.
- **Behavior**: Specifies the Oracle session user.
- **External authentication**: Set to an empty string when using external authentication instead of storing credentials in PostgreSQL.

**Section sources**
- [README.oracle_fdw:680-740](file://README.oracle_fdw#L680-L740)

#### `password`
- **Scope**: Per PostgreSQL role and foreign server mapping.
- **Required**: Yes.
- **Type**: String.
- **Behavior**: Supplies the Oracle user password.
- **Security recommendation**: Prefer external authentication where possible to avoid storing passwords in the database.

**Section sources**
- [README.oracle_fdw:680-740](file://README.oracle_fdw#L680-L740)

### Foreign Table Options

#### `table`
- **Scope**: Per foreign table.
- **Required**: Yes.
- **Type**: String.
- **Behavior**: Identifies the Oracle table name or an Oracle query enclosed in parentheses.
- **Query mode**: When set to a parenthesized query, do not set `schema`. INSERT, UPDATE, and DELETE may work for simple queries but are discouraged for complex views.
- **Recommendation**: Use `readonly` to prevent accidental modifications when the underlying object is a view or complex query.

**Section sources**
- [README.oracle_fdw:740-820](file://README.oracle_fdw#L740-L820)

#### `dblink`
- **Scope**: Per foreign table.
- **Type**: String.
- **Behavior**: Accesses the table through an Oracle database link.
- **Naming**: Must match the exact Oracle catalog identifier.

**Section sources**
- [README.oracle_fdw:740-820](file://README.oracle_fdw#L740-L820)

#### `schema`
- **Scope**: Per foreign table.
- **Type**: String.
- **Behavior**: Specifies the Oracle schema owner when accessing objects owned by another user.
- **Naming**: Must match the exact Oracle catalog identifier.
- **Constraint**: Do not set when `table` contains a subquery.

**Section sources**
- [README.oracle_fdw:740-820](file://README.oracle_fdw#L740-L820)

#### `max_long`
- **Scope**: Per foreign table.
- **Type**: Integer.
- **Default**: `32767`.
- **Valid range**: `1` to `1073741823`.
- **Behavior**: Limits the maximum length handled for `LONG`, `LONG RAW`, and `XMLTYPE` columns.
- **Memory impact**: Memory is allocated at least twice this size.
- **Error condition**: Retrieving a value longer than `max_long` yields an Oracle truncation error.
- **Recommendation**: Size conservatively based on expected data volume.

**Section sources**
- [README.oracle_fdw:740-820](file://README.oracle_fdw#L740-L820)

#### `readonly`
- **Scope**: Per foreign table.
- **Type**: Boolean.
- **Default**: False.
- **Behavior**: Disables INSERT, UPDATE, and DELETE when enabled.
- **Use cases**: Views, derived queries, or tables protected against write-through FDW.

**Section sources**
- [README.oracle_fdw:740-820](file://README.oracle_fdw#L740-L820)

#### `sample_percent`
- **Scope**: Per foreign table.
- **Type**: Numeric percentage.
- **Default**: `100`.
- **Valid range**: `0.000001` to `100`.
- **Behavior**: Controls block sampling during ANALYZE using Oracle `SAMPLE BLOCK`.
- **Limitations**: May fail for tables defined on queries or complex views.
- **Use case**: Faster statistics collection on very large tables.

**Section sources**
- [README.oracle_fdw:740-820](file://README.oracle_fdw#L740-L820)

#### `prefetch`
- **Scope**: Per foreign table.
- **Type**: Integer.
- **Default**: `50`.
- **Valid range**: `1` to `10240`.
- **Behavior**: Number of rows fetched per round trip during a foreign table scan.
- **Trade-offs**:
  - Higher values can reduce network round trips.
  - Higher values increase PostgreSQL-side memory usage.
  - Benefit is limited unless rows are small.
  - Prefetching is disabled for `MDSYS.SDO_GEOMETRY` columns.
- **Recommendation**: Start with the default and tune upward only for narrow-row, high-throughput reads.

**Section sources**
- [README.oracle_fdw:740-820](file://README.oracle_fdw#L740-L820)

#### `lob_prefetch`
- **Scope**: Per foreign table.
- **Type**: Integer bytes.
- **Default**: `1048576`.
- **Behavior**: Prefetch buffer size for BLOB, CLOB, and BFILE values.
- **Trade-offs**:
  - Larger values improve performance for large LOBs.
  - Larger values allocate more server memory.
- **Recommendation**: Size above typical LOB size when LOB access is frequent and memory permits.

**Section sources**
- [README.oracle_fdw:740-820](file://README.oracle_fdw#L740-L820)

### Column Options

#### `key`
- **Scope**: Per column.
- **Type**: Boolean.
- **Default**: False.
- **Behavior**: Marks the column as part of the Oracle primary key.
- **Requirement**: All primary key columns must be marked for UPDATE and DELETE to work reliably.
- **Internal role**: Used internally to identify rows during DML.

**Section sources**
- [README.oracle_fdw:820-885](file://README.oracle_fdw#L820-L885)
- [oracle_fdw.h:140-190](file://oracle_fdw.h#L140-L190)

#### `strip_zeros`
- **Scope**: Per column.
- **Type**: Boolean.
- **Default**: False.
- **Behavior**: Removes ASCII zero characters from string columns during transfer.
- **Applicable types**: `character`, `character varying`, and `text`.
- **Reason**: Oracle allows embedded zeros in strings, but PostgreSQL text does not.
- **Recommendation**: Enable only for string columns known to contain trailing or embedded ASCII zeros that should be discarded.

**Section sources**
- [README.oracle_fdw:820-885](file://README.oracle_fdw#L820-L885)
- [oracle_fdw.h:140-190](file://oracle_fdw.h#L140-L190)

## Dependency Analysis
The configuration layers interact as follows:

```mermaid
flowchart LR
  NLS["Wrapper nls_lang"] --> Conn["Connection Properties"]
  ServerOpts["Server dbserver, isolation_level, nchar, set_timezone"] --> Conn
  Mapping["Mapping user, password"] --> Conn
  TableOpts["Table table, schema, dblink, max_long,<br/>readonly, sample_percent, prefetch, lob_prefetch"] --> Scan["Scan Behavior"]
  ColumnOpts["Column key, strip_zeros"] --> Scan
  Conn --> Scan
  Scan --> Result["Remote Results"]
```

**Diagram sources**
- [README.oracle_fdw:532-885](file://README.oracle_fdw#L532-L885)
- [oracle_fdw.h:30-100](file://oracle_fdw.h#L30-L100)

**Section sources**
- [README.oracle_fdw:532-885](file://README.oracle_fdw#L532-L885)
- [oracle_fdw.h:30-100](file://oracle_fdw.h#L30-L100)

## Performance Considerations

### Connection Pooling and Session Management
- Connections are cached rather than created per query.
- Connections are closed automatically at PostgreSQL session end.
- `oracle_close_connections()` closes all cached Oracle connections in the current session.
- Connections cannot be closed while a remote transaction has modified data; this state is tracked per connection.
- No explicit pool size configuration option exists; effective concurrency is bounded by PostgreSQL backend processes and Oracle session capacity.

**Section sources**
- [README.oracle_fdw:885-980](file://README.oracle_fdw#L885-L980)
- [oracle_fdw.h:30-100](file://oracle_fdw.h#L30-L100)

### Read Workloads
- Increase `prefetch` cautiously for narrow rows to reduce round trips.
- Increase `lob_prefetch` when large LOBs dominate reads and memory allows.
- Use `sample_percent` for faster ANALYZE on very large tables.
- Prefer pushdown-friendly WHERE conditions and compatible column types so Oracle performs filtering and sorting.

**Section sources**
- [README.oracle_fdw:740-885](file://README.oracle_fdw#L740-L885)

### Write Workloads
- Ensure all primary key columns are marked with `key`.
- Avoid unnecessary updates; DML through FDW can be slower than bulk operations.
- Use `readonly` for tables accessed only through read paths or derived queries.

**Section sources**
- [README.oracle_fdw:740-885](file://README.oracle_fdw#L740-L885)

### Memory Allocation Strategies
- `max_long` allocates memory at least twice its value for long-column handling.
- Large `lob_prefetch` values increase per-scan memory allocation.
- High `prefetch` values increase row buffers for narrow-row scans.
- Dynamic query result buffers are capped per query; wide columns reduce prefetch rows to keep memory bounded.

**Section sources**
- [README.oracle_fdw:740-885](file://README.oracle_fdw#L740-L885)

### Transaction Isolation Strategy
- Prefer `serializable` or `read_only` for consistent multi-scan behavior.
- Use `read_committed` only after validating that scans are not re-executed under concurrent writers.

**Section sources**
- [README.oracle_fdw:600-680](file://README.oracle_fdw#L600-L680)

## Troubleshooting Guide

### NLS and Character Issues
- If character conversion problems occur, check whether `nls_lang` matches the database encoding.
- For NCHAR/NVARCHAR2 content outside the database character set, enable `nchar` on the server, accepting the performance cost.
- For string columns containing invalid PostgreSQL zero bytes, enable `strip_zeros` on those columns.

**Section sources**
- [README.oracle_fdw:532-600](file://README.oracle_fdw#L532-L600)
- [README.oracle_fdw:820-885](file://README.oracle_fdw#L820-L885)

### Timezone Handling
- If `TIMESTAMP WITH LOCAL TIME ZONE` needs translation to `timestamp without time zone`, enable `set_timezone`.
- If PostgreSQL `timezone` changes mid-session, call `oracle_close_connections()` to refresh the Oracle session time zone.
- If the Oracle time zone is unrecognized, adjust PostgreSQL `timezone`, disable `set_timezone`, or configure `ORA_SDTZ`.

**Section sources**
- [README.oracle_fdw:600-680](file://README.oracle_fdw#L600-L680)

### Long and LOB Errors
- Truncation of LONG/LONG RAW/XMLTYPE indicates `max_long` is too small.
- Excessive LOB latency suggests increasing `lob_prefetch`.
- Out-of-memory conditions during scans may indicate overly high `prefetch` or `lob_prefetch`.

**Section sources**
- [README.oracle_fdw:740-820](file://README.oracle_fdw#L740-L820)

### DML Failures
- UPDATE or DELETE failing due to missing primary key information means one or more primary key columns lack the `key` option.
- Writing to a view or complex query may produce confusing errors; mark the foreign table `readonly` to make intent explicit.

**Section sources**
- [README.oracle_fdw:740-885](file://README.oracle_fdw#L740-L885)

### Security and Audit
- User mappings delegate Oracle privileges to the PostgreSQL role.
- Direct execution functions (`oracle_execute`, `oracle_query`, `oracle_scalar`, `oracle_call`, `oracle_exec`) run with the calling user’s mapping credentials and are revoked from `PUBLIC`.
- Grant `EXECUTE` only to roles that require remote SQL execution.
- EXPLAIN VERBOSE requires additional Oracle view privileges for the mapped user.

**Section sources**
- [README.oracle_fdw:201-300](file://README.oracle_fdw#L201-L300)
- [README.oracle_fdw:300-400](file://README.oracle_fdw#L300-L400)

## Conclusion
Oracle FDW configuration centers on five layers: wrapper-level NLS, server-level connection and transaction behavior, role-based user mappings, table-level access and fetch tuning, and column-level constraints. Correctness should drive isolation level and primary key marking; performance should guide prefetch, LOB prefetch, and sampling choices; security should constrain user mappings and direct execution privileges. Use the provided templates in the appendices as starting points for development, testing, and production deployments.

## Appendices

### Configuration Templates

#### Development Template
- Foreign data wrapper: leave `nls_lang` unset unless NLS issues appear.
- Foreign server:
  - `dbserver`: empty string for local BEQUEATH or a simple remote connect string.
  - `isolation_level`: `read_committed` acceptable for isolated development workloads.
  - `nchar`: off unless NCHAR/NVARCHAR2 issues arise.
  - `set_timezone`: off unless `TIMESTAMP WITH LOCAL TIME ZONE` conversion is needed.
- User mapping: store credentials for convenience or use external authentication.
- Foreign table:
  - `table`: actual Oracle table name.
  - `readonly`: off for interactive testing.
  - `prefetch`: default.
  - `lob_prefetch`: default.
  - `sample_percent`: default.
- Column options: mark primary key columns with `key`.

**Section sources**
- [README.oracle_fdw:532-885](file://README.oracle_fdw#L532-L885)
- [doc/usage-examples.md:1-40](file://doc/usage-examples.md#L1-L40)

#### Testing Template
- Foreign data wrapper: set `nls_lang` explicitly if tests depend on deterministic NLS behavior.
- Foreign server:
  - `dbserver`: stable test database connect string.
  - `isolation_level`: `serializable` for consistency-sensitive tests; switch to `read_committed` only after plan validation.
  - `nchar`: off unless coverage includes NCHAR/NVARCHAR2 edge cases.
  - `set_timezone`: on if tests validate timestamp conversions.
- User mapping: dedicated test user with minimal privileges.
- Foreign table:
  - `readonly`: on for read-only test fixtures.
  - `prefetch`: default or slightly higher for throughput tests.
  - `lob_prefetch`: increased only when LOB-heavy tests require it.
  - `sample_percent`: reduced for faster ANALYZE during test runs.
- Column options: ensure `key` matches test-defined primary keys.

**Section sources**
- [README.oracle_fdw:532-885](file://README.oracle_fdw#L532-L885)

#### Production Template
- Foreign data wrapper: set `nls_lang` to match production database encoding.
- Foreign server:
  - `dbserver`: production connect string with appropriate naming method.
  - `isolation_level`: `serializable` or `read_only` for correctness.
  - `nchar`: off unless required by application data.
  - `set_timezone`: on only when timezone-aware timestamp conversion is required.
- User mapping: least-privilege Oracle user; prefer external authentication.
- Foreign table:
  - `readonly`: on for read-only data marts.
  - `prefetch`: tuned for narrow-row production scans.
  - `lob_prefetch`: sized for typical LOB workload.
  - `max_long`: conservative upper bound for legacy long columns.
  - `sample_percent`: balanced between accuracy and ANALYZE cost.
- Column options: strict `key` alignment with Oracle primary keys; enable `strip_zeros` only for confirmed legacy string issues.

**Section sources**
- [README.oracle_fdw:532-885](file://README.oracle_fdw#L532-L885)