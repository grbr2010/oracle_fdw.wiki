# SQL DDL Commands

<cite>
**Referenced Files in This Document**   
- [oracle_fdw.c](file://oracle_fdw.c)
- [sql/oracle_fdw.sql](file://sql/oracle_fdw.sql)
- [README.oracle_fdw](file://README.oracle_fdw)
- [expected/oracle_fdw.out](file://expected/oracle_fdw.out)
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
This document describes the SQL Data Definition Language commands exposed by the Oracle Foreign Data Wrapper extension for PostgreSQL. It focuses on:

- `CREATE SERVER` for defining an Oracle connection endpoint.
- `CREATE USER MAPPING` for associating Oracle credentials with a PostgreSQL role.
- `CREATE FOREIGN TABLE` for mapping a remote Oracle table or query to a PostgreSQL table.
- `ALTER FOREIGN TABLE` and `ALTER SERVER` for modifying table options, column options, and server settings.
- `DROP FOREIGN TABLE` for removing a foreign table definition.

It also documents option validation rules, error conditions, supported combinations, and compatibility notes across PostgreSQL versions. The goal is to make these DDL commands understandable even to users new to foreign data wrappers.

## Project Structure
The repository implements the Oracle FDW as a PostgreSQL extension written primarily in C, with supporting SQL scripts, expected regression output, and documentation.

```mermaid
graph TB
    A["PostgreSQL Server"] --> B["oracle_fdw Extension<br/>C implementation"]
    B --> C["Foreign Data Wrapper API"]
    B --> D["Oracle Client Libraries"]
    D --> E["Oracle Database"]
    F["SQL Scripts<br/>sql/oracle_fdw.sql"] --> B
    G["Expected Test Output<br/>expected/oracle_fdw.out"] --> B
    H["User Documentation<br/>README.oracle_fdw"] --> B
    I["Usage Examples<br/>doc/usage-examples.md"] --> B
```

**Diagram sources**
- [oracle_fdw.c:1-80](file://oracle_fdw.c#L1-L80)
- [sql/oracle_fdw.sql:1-20](file://sql/oracle_fdw.sql#L1-L20)
- [expected/oracle_fdw.out:9-10](file://expected/oracle_fdw.out#L9-L10)
- [README.oracle_fdw:1-30](file://README.oracle_fdw#L1-L30)
- [doc/usage-examples.md:1-20](file://doc/usage-examples.md#L1-L20)

**Section sources**
- [oracle_fdw.c:1-80](file://oracle_fdw.c#L1-L80)
- [sql/oracle_fdw.sql:1-20](file://sql/oracle_fdw.sql#L1-L20)
- [README.oracle_fdw:1-30](file://README.oracle_fdw#L1-L30)

## Core Components
The DDL surface area consists of five commands. Each command maps to one or more object types stored in PostgreSQL catalogs and validated by oracle_fdw’s option checker.

| Command | Primary Purpose | Related Objects | Key Options |
|---|---|---|---|
| `CREATE SERVER` | Define a reusable Oracle connection endpoint | `pg_foreign_server` | `dbserver`, `isolation_level`, `nchar`, `set_timezone` |
| `CREATE USER MAPPING` | Bind Oracle credentials to a PostgreSQL role | `pg_user_mapping` | `user`, `password` |
| `CREATE FOREIGN TABLE` | Map an Oracle table or query to a PostgreSQL table | `pg_foreign_table`, attributes | `schema`, `table`, `dblink`, `max_long`, `readonly`, `sample_percent`, `prefetch`, `lob_prefetch`; column options `key`, `strip_zeros` |
| `ALTER FOREIGN TABLE` | Modify table-level or column-level options | Same as above | `ADD/DROP/SET` for table options; `ADD/DROP` for column options; column type changes |
| `ALTER SERVER` | Change server-level options | `pg_foreign_server` | `SET/DROP` for server options |
| `DROP FOREIGN TABLE` | Remove a foreign table definition | `pg_foreign_table` | None |

Validation rules are enforced by the extension’s option registry. Required options such as `dbserver` for servers, `user` and `password` for user mappings, and `table` for foreign tables are checked during DDL processing. Column-level options are tied to specific attribute IDs, while table-level and server-level options are tied to their respective catalog relation IDs.

**Section sources**
- [oracle_fdw.c:190-260](file://oracle_fdw.c#L190-L260)
- [README.oracle_fdw:560-920](file://README.oracle_fdw#L560-L920)

## Architecture Overview
At a high level, the DDL flow connects PostgreSQL metadata to Oracle connectivity and query translation.

```mermaid
sequenceDiagram
    participant User as "PostgreSQL Client"
    participant Parser as "PostgreSQL Parser"
    participant Catalog as "PostgreSQL Catalogs"
    participant FDW as "oracle_fdw Handler"
    participant Validator as "Option Checker"
    participant Oracle as "Oracle Database"

    User->>Parser: CREATE SERVER / CREATE USER MAPPING / CREATE FOREIGN TABLE
    Parser->>Catalog: Create or update catalog entries
    Parser->>FDW: Invoke validator/handler
    FDW->>Validator: Validate options against allowed set
    Validator-->>FDW: Validated options
    FDW->>Catalog: Persist options
    User->>FDW: Query foreign table
    FDW->>Oracle: Establish connection using server + mapping
    FDW->>Oracle: Describe table or execute query
    Oracle-->>FDW: Schema or rows
    FDW-->>User: PostgreSQL result rows
```

**Diagram sources**
- [oracle_fdw.c:190-260](file://oracle_fdw.c#L190-L260)
- [sql/oracle_fdw.sql:1-20](file://sql/oracle_fdw.sql#L1-L20)
- [README.oracle_fdw:560-920](file://README.oracle_fdw#L560-L920)

## Detailed Component Analysis

### CREATE SERVER
`CREATE SERVER` defines a reusable Oracle connection endpoint. It is required before creating user mappings or foreign tables that use that endpoint.

#### Syntax Summary
```text
CREATE SERVER name
  FOREIGN DATA WRAPPER oracle_fdw
  OPTIONS (
    dbserver string,
    isolation_level string,
    nchar boolean,
    set_timezone boolean
  );
```

#### Parameter Specifications

| Option | Scope | Required | Default | Allowed Values and Behavior |
|---|---:|---:|---|---|
| `dbserver` | Server | Yes | None | Oracle database connection string. Use an empty string for local BEQUEATH connections. Must be configured through the Oracle client environment (`TWO_TASK`, `ORACLE_HOME`, `ORACLE_SID`) when appropriate. |
| `isolation_level` | Server | No | Serializable | `serializable`, `read_committed`, or `read_only`. `read_only` is treated as a transaction access mode rather than a strict isolation level. Serializable provides read stability but may cause ORA-08177 under concurrency; read committed reduces serialization errors but can allow inconsistencies if scans repeat. |
| `nchar` | Server | No | Off | Boolean. When enabled, uses more expensive character conversion needed for NCHAR/NVARCHAR2 columns with characters not representable in the Oracle database character set. Can degrade performance and trigger ORA-01461 on large UPDATE strings. |
| `set_timezone` | Server | No | Off | Boolean. Sets the Oracle session time zone to the current PostgreSQL `timezone` value when connecting. Useful when mapping Oracle `TIMESTAMP WITH LOCAL TIME ZONE` to PostgreSQL `timestamp without time zone`. Requires a valid Oracle time zone; otherwise connection fails. |

#### Validation Rules
- `dbserver` is mandatory.
- `isolation_level` must be one of the documented values.
- `nchar` and `set_timezone` are boolean flags.
- Invalid or unrecognized options are rejected by the option checker.

#### Common Configuration Patterns
- Local connection with default behavior:
  - Set `dbserver` to an empty string.
- Remote connection:
  - Set `dbserver` to a connect string such as `//host:port/service`.
- Consistent timezone handling:
  - Enable `set_timezone` when working with `TIMESTAMP WITH LOCAL TIME ZONE`.
- Read-heavy workload:
  - Prefer `isolation_level 'read_committed'` only after confirming scan repetition risks.

#### Error Conditions
- Missing `dbserver`: rejected as a missing required option.
- Invalid isolation level: rejected during option validation.
- Unrecognized server option: rejected by the option checker.
- Invalid time zone with `set_timezone`: connection failure when establishing Oracle sessions.

**Section sources**
- [oracle_fdw.c:190-260](file://oracle_fdw.c#L190-L260)
- [README.oracle_fdw:560-700](file://README.oracle_fdw#L560-L700)
- [sql/oracle_fdw.sql:1-12](file://sql/oracle_fdw.sql#L1-L12)
- [expected/oracle_fdw.out:9-10](file://expected/oracle_fdw.out#L9-L10)

### CREATE USER MAPPING
`CREATE USER MAPPING` associates Oracle credentials with a PostgreSQL role so that queries against foreign tables can authenticate to Oracle.

#### Syntax Summary
```text
CREATE USER MAPPING FOR { CURRENT_USER | CURRENT_ROLE | role_name }
  SERVER server_name
  OPTIONS (
    user string,
    password string
  );
```

#### Parameter Specifications

| Option | Scope | Required | Default | Allowed Values and Behavior |
|---|---:|---:|---:|---|
| `user` | User mapping | Yes | None | Oracle username. An empty string enables external authentication when combined with appropriate Oracle client configuration. |
| `password` | User mapping | Yes | None | Oracle password. Omit or use external authentication when credentials should not be stored in the PostgreSQL database. |

#### Validation Rules
- Both `user` and `password` are marked as required by the option registry.
- External authentication is supported by setting `user` to an empty string and relying on Oracle client configuration.

#### Security Notes
- Functions such as `oracle_execute`, `oracle_query`, `oracle_scalar`, `oracle_call`, and `oracle_exec` execute with the permissions of the current user mapping.
- These functions are revoked from `PUBLIC` in recent releases; explicit grants are required for roles that need them.

#### Error Conditions
- Missing required mapping option: rejected during DDL validation.
- No user mapping found for the effective user and server at runtime: execution fails with a user mapping error.

**Section sources**
- [oracle_fdw.c:190-260](file://oracle_fdw.c#L190-L260)
- [README.oracle_fdw:560-640](file://README.oracle_fdw#L560-L640)
- [sql/oracle_fdw.sql:1-12](file://sql/oracle_fdw.sql#L1-L12)
- [expected/oracle_fdw.out:885](file://expected/oracle_fdw.out#L885)
- [doc/usage-examples.md:1-30](file://doc/usage-examples.md#L1-L30)

### CREATE FOREIGN TABLE
`CREATE FOREIGN TABLE` maps an Oracle table, view, or arbitrary Oracle query to a PostgreSQL table.

#### Syntax Summary
```text
CREATE FOREIGN TABLE table_name (
  column_name data_type [OPTIONS (...)],
  ...
)
SERVER server_name
OPTIONS (
  schema string,
  table string_or_parenthesized_query,
  dblink string,
  max_long integer,
  readonly boolean,
  sample_percent numeric,
  prefetch integer,
  lob_prefetch integer
);
```

#### Table-Level Options

| Option | Required | Default | Description |
|---|---:|---:|---|
| `schema` | No | None | Oracle schema or owner. Normally uppercase. Used to access tables owned by another Oracle user. |
| `table` | Yes | None | Oracle table name, or a parenthesized Oracle query. For queries, do not set `schema`. INSERT/UPDATE/DELETE may work on simple queries unless `readonly` is enabled. |
| `dblink` | No | None | Oracle database link name. Must match the remote catalog identifier exactly. |
| `max_long` | No | 32767 | Maximum length for LONG, LONG RAW, and XMLTYPE columns. Range is 1 to 1073741823. Larger values increase memory use. |
| `readonly` | No | false | Disallows INSERT, UPDATE, DELETE when true/on/yes. |
| `sample_percent` | No | 100 | ANALYZE sampling percentage between 0.000001 and 100. May fail for queries defined via `table` or complex views. |
| `prefetch` | No | 50 | Rows fetched per round trip. Range is 1 to 10240. Higher values can improve throughput but increase memory use. |
| `lob_prefetch` | No | 1048576 | Bytes prefetched for BLOB, CLOB, and BFILE values. Larger values reduce round trips but allocate more memory. |

#### Column-Level Options

| Option | Applicable To | Default | Description |
|---|---:|---:|---|
| `key` | Columns participating in the primary key | false | Marks the column as a primary key column. All primary key columns must be marked for UPDATE and DELETE to work reliably. |
| `strip_zeros` | Character-like columns | false | Removes ASCII zero bytes during transfer. Needed when Oracle source data contains embedded NUL characters that cannot be represented in PostgreSQL text encodings. |

#### Validation Rules
- `table` is required for every foreign table.
- `schema` and `dblink` are optional but must match Oracle naming conventions when used.
- `prefetch` must be between 1 and 10240.
- `lob_prefetch` controls LOB prefetch size; excessively large values increase memory consumption.
- `max_long` constrains how much memory is allocated for legacy LONG-style columns.
- `sample_percent` is restricted to a small positive range and affects statistics collection.
- Column `key` is required for all primary key columns involved in updates or deletes.
- Column `strip_zeros` is meaningful only for character-like columns.

#### Constraint Definitions
- oracle_fdw does not create Oracle-side constraints from PostgreSQL constraint definitions.
- Instead, it relies on the `key` column option to identify primary key columns locally.
- The underlying Oracle table must define its own primary key if row identification for modifications depends on it.

#### Compatibility Notes
- The extension supports multiple PostgreSQL versions through conditional compilation macros.
- Some internal APIs and optimizer structures differ between PostgreSQL versions, but the DDL interface remains consistent.

#### Error Conditions
- Missing `table` option: reported as a missing required option for the foreign table.
- Invalid `prefetch` range: rejected by option validation.
- Unsupported or incompatible column type mapping: reported during usage or planning.
- Embedded NUL bytes in character data: rejected unless `strip_zeros` is enabled.
- Updating or deleting without marking all primary key columns with `key`: rejected with a detail hint.

**Section sources**
- [oracle_fdw.c:190-260](file://oracle_fdw.c#L190-L260)
- [oracle_fdw.c:2076-2160](file://oracle_fdw.c#L2076-L2160)
- [oracle_fdw.c:3297-3405](file://oracle_fdw.c#L3297-L3405)
- [README.oracle_fdw:560-920](file://README.oracle_fdw#L560-L920)
- [sql/oracle_fdw.sql:175-205](file://sql/oracle_fdw.sql#L175-L205)
- [expected/oracle_fdw.out:175-205](file://expected/oracle_fdw.out#L175-L205)

### ALTER FOREIGN TABLE
`ALTER FOREIGN TABLE` modifies existing foreign table definitions. Supported operations include changing column options and altering column types where applicable.

#### Supported Operations
- Add or drop column-level options:
  - `ALTER COLUMN column_name OPTIONS (ADD option 'value')`
  - `ALTER COLUMN column_name OPTIONS (DROP option)`
- Change a column’s data type:
  - `ALTER COLUMN column_name TYPE new_data_type`
- Drop a column:
  - `ALTER FOREIGN TABLE table_name DROP column_name`
- Modify table-level options:
  - `ALTER FOREIGN TABLE table_name OPTIONS (SET option 'value')`
  - `ALTER FOREIGN TABLE table_name OPTIONS (DROP option)`

#### Example Categories
- Adding a column option:
  - Add `strip_zeros` to a character column to tolerate embedded zero bytes.
- Dropping a column option:
  - Remove `strip_zeros` after fixing source data.
- Changing column type:
  - Adjust a date-related column to a timestamp type when time precision matters.
- Dropping a column:
  - Remove a mapped column no longer needed in PostgreSQL.
- Modifying table options:
  - Update `prefetch`, `lob_prefetch`, `readonly`, or other table-level options.

#### Validation Rules
- Column options must be valid for the targeted column type.
- Table-level options must belong to the foreign table option set.
- Dropping a column removes the mapping; it does not alter the Oracle table.
- Changing a column type must remain compatible with the underlying Oracle column mapping.

#### Error Conditions
- Invalid column option: rejected by the option checker.
- Invalid table option: rejected during validation.
- Column type change incompatible with Oracle mapping: rejected at planning or execution time.
- Referencing system columns such as `ctid` on Oracle foreign tables: explicitly rejected because those columns have no meaning on the remote side.

**Section sources**
- [expected/oracle_fdw.out:197-205](file://expected/oracle_fdw.out#L197-L205)
- [expected/oracle_fdw.out:532-539](file://expected/oracle_fdw.out#L532-L539)
- [expected/oracle_fdw.out:500-560](file://expected/oracle_fdw.out#L500-L560)
- [sql/oracle_fdw.sql:175-205](file://sql/oracle_fdw.sql#L175-L205)
- [oracle_fdw.c:2076-2160](file://oracle_fdw.c#L2076-L2160)

### ALTER SERVER
`ALTER SERVER` modifies server-level options associated with a foreign server.

#### Supported Operations
- Set an option:
  - `ALTER SERVER server_name OPTIONS (SET option 'value')`
- Drop an option:
  - `ALTER SERVER server_name OPTIONS (DROP option)`

#### Common Changes
- Switching isolation level:
  - Temporarily set `isolation_level` to `read_only` to prevent modifications.
- Resetting to defaults:
  - Drop a server option so the default behavior applies.

#### Validation Rules
- Only recognized server options are accepted.
- Boolean and enumerated options are validated according to their declared types.

#### Error Conditions
- Unknown server option: rejected by the option checker.
- Invalid option value: rejected during validation.

**Section sources**
- [expected/oracle_fdw.out:236-247](file://expected/oracle_fdw.out#L236-L247)
- [oracle_fdw.c:190-260](file://oracle_fdw.c#L190-L260)
- [README.oracle_fdw:560-700](file://README.oracle_fdw#L560-L700)

### DROP FOREIGN TABLE
`DROP FOREIGN TABLE` removes a PostgreSQL foreign table definition.

#### Behavior
- Removes the foreign table entry from PostgreSQL catalogs.
- Does not drop or modify the underlying Oracle table, view, or query.
- Subsequent queries referencing the removed foreign table will fail until the foreign table is recreated.

#### Error Conditions
- Attempting to use a foreign table after it has been dropped: standard PostgreSQL object-not-found error.
- System-column restrictions still apply while the table exists; dropping the table simply removes the mapping.

**Section sources**
- [expected/oracle_fdw.out:512](file://expected/oracle_fdw.out#L512)
- [expected/oracle_fdw.out:809](file://expected/oracle_fdw.out#L809)

## Dependency Analysis
The DDL commands interact through a small set of dependencies.

```mermaid
graph LR
    S["CREATE SERVER"] --> U["CREATE USER MAPPING"]
    S --> T["CREATE FOREIGN TABLE"]
    U --> T
    T --> Q["Queries and Modifications"]
    T --> A["ALTER FOREIGN TABLE"]
    S --> AS["ALTER SERVER"]
    T --> D["DROP FOREIGN TABLE"]
```

- `CREATE SERVER` must exist before `CREATE USER MAPPING` or `CREATE FOREIGN TABLE` can reference it.
- `CREATE USER MAPPING` supplies credentials used when executing queries against the foreign table.
- `ALTER FOREIGN TABLE` and `ALTER SERVER` mutate previously created objects.
- `DROP FOREIGN TABLE` removes only the PostgreSQL mapping.

**Diagram sources**
- [sql/oracle_fdw.sql:1-20](file://sql/oracle_fdw.sql#L1-L20)
- [expected/oracle_fdw.out:9-10](file://expected/oracle_fdw.out#L9-L10)
- [expected/oracle_fdw.out:175-205](file://expected/oracle_fdw.out#L175-L205)

**Section sources**
- [sql/oracle_fdw.sql:1-20](file://sql/oracle_fdw.sql#L1-L20)
- [expected/oracle_fdw.out:9-10](file://expected/oracle_fdw.out#L9-L10)

## Performance Considerations
While this section covers general guidance rather than specific code lines, the following DDL-related choices affect performance:

- `prefetch`: Increasing rows per fetch reduces round trips but increases memory use.
- `lob_prefetch`: Increasing LOB prefetch reduces additional round trips for large LOBs but allocates more memory.
- `max_long`: Large values increase memory allocation for legacy LONG-style columns.
- `nchar`: Enabling NCHAR conversion can significantly slow character handling and may trigger Oracle-specific errors for large updates.
- `readonly`: Setting this option disables write paths and can simplify execution plans for read-only workloads.
- `isolation_level`: `serializable` improves consistency but can cause serialization failures; `read_committed` may avoid some serialization errors but introduces potential inconsistency risks when scans repeat.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide

### Common DDL Errors
- **Missing required option**: Occurs when `dbserver`, `user`, `password`, or `table` is omitted.
- **Invalid option**: Occurs when an unrecognized option name or unsupported value is supplied.
- **User mapping not found**: Occurs when a query runs under a role without a matching user mapping for the target server.
- **System column references**: Referencing `ctid` on Oracle foreign tables is rejected because it has no meaning remotely.
- **Column type mismatch**: Mapping a PostgreSQL column to an Oracle type that cannot be converted results in a planning or execution error.
- **Embedded NUL byte**: Character data containing a NUL byte is rejected unless `strip_zeros` is enabled.
- **No Oracle column modified**: UPDATE statements may fail when no remote column is identified as modified, often due to missing `key` options.

### Diagnostics
- Use EXPLAIN to inspect the generated Oracle query and pushed-down conditions.
- Use `oracle_diag` to inspect extension, PostgreSQL, Oracle client, and server version information.
- Use `oracle_close_connections` to close cached Oracle connections outside active modification transactions.

**Section sources**
- [expected/oracle_fdw.out:500-560](file://expected/oracle_fdw.out#L500-L560)
- [expected/oracle_fdw.out:794-809](file://expected/oracle_fdw.out#L794-L809)
- [expected/oracle_fdw.out:885](file://expected/oracle_fdw.out#L885)
- [oracle_fdw.c:2076-2160](file://oracle_fdw.c#L2076-L2160)
- [oracle_fdw.c:3297-3405](file://oracle_fdw.c#L3297-L3405)

## Conclusion
Oracle FDW exposes a focused set of SQL DDL commands that map PostgreSQL objects to Oracle connections, credentials, and tables. Correct configuration requires:

- A properly configured `CREATE SERVER` with a valid `dbserver`.
- A `CREATE USER MAPPING` supplying Oracle identity.
- A `CREATE FOREIGN TABLE` with a required `table` option and appropriate column-level `key` annotations for modifications.
- Careful use of `ALTER FOREIGN TABLE` and `ALTER SERVER` to adjust options over time.
- `DROP FOREIGN TABLE` to remove local mappings without affecting Oracle objects.

Understanding option validation, error conditions, and performance trade-offs helps avoid common pitfalls and produces reliable, maintainable Oracle access patterns from PostgreSQL.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Complete DDL Reference Summary

| Command | Required Elements | Important Options | Typical Errors |
|---|---|---|---|
| `CREATE SERVER` | Name, foreign data wrapper `oracle_fdw` | `dbserver`, `isolation_level`, `nchar`, `set_timezone` | Missing `dbserver`, invalid isolation level, invalid time zone |
| `CREATE USER MAPPING` | Role, server name | `user`, `password` | Missing required mapping option, no mapping found at runtime |
| `CREATE FOREIGN TABLE` | Column list, server name, `table` option | `schema`, `dblink`, `max_long`, `readonly`, `sample_percent`, `prefetch`, `lob_prefetch`; column `key`, `strip_zeros` | Missing `table`, invalid option, unsupported type mapping, missing `key` for updates/deletes |
| `ALTER FOREIGN TABLE` | Target table, operation | Table/column option changes, column type changes | Invalid option, incompatible type change, system column reference |
| `ALTER SERVER` | Target server, operation | Server option changes | Unknown server option, invalid value |
| `DROP FOREIGN TABLE` | Target table | None | Object already removed |

**Section sources**
- [oracle_fdw.c:190-260](file://oracle_fdw.c#L190-L260)
- [README.oracle_fdw:560-920](file://README.oracle_fdw#L560-L920)
- [sql/oracle_fdw.sql:1-20](file://sql/oracle_fdw.sql#L1-L20)
- [expected/oracle_fdw.out:9-10](file://expected/oracle_fdw.out#L9-L10)