# API Reference

<cite>
**Referenced Files in This Document**   
- [oracle_fdw.c](file://oracle_fdw.c)
- [oracle_fdw.h](file://oracle_fdw.h)
- [oracle_fdw--1.3.sql](file://oracle_fdw--1.3.sql)
- [README.oracle_fdw](file://README.oracle_fdw)
- [sql/oracle_fdw.sql](file://sql/oracle_fdw.sql)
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
This document is the comprehensive API reference for the Oracle Foreign Data Wrapper extension on PostgreSQL, focusing on the public SQL interface and the four query-related functions added by this fork: `oracle_query`, `oracle_scalar`, `oracle_call`, and `oracle_exec`. It also documents the standard foreign data wrapper DDL, supported options, data type mappings, error conditions, version compatibility, and practical usage examples.

The extension provides two integration styles:
- Standard PostgreSQL foreign table access to Oracle tables, views, or arbitrary Oracle queries through `CREATE FOREIGN TABLE` and related DDL.
- Direct execution of remote queries and PL/SQL through `oracle_query`, `oracle_scalar`, `oracle_call`, and `oracle_exec`.

The fork adds direct remote query and PL/SQL call capabilities while keeping the rest of the codebase based on upstream oracle_fdw.

**Section sources**
- [README.oracle_fdw:1-40](file://README.oracle_fdw#L1-L40)
- [oracle_fdw--1.3.sql:1-81](file://oracle_fdw--1.3.sql#L1-L81)

## Project Structure
At a high level, the repository exposes:
- A C implementation of the PostgreSQL FDW and helper functions in `oracle_fdw.c`.
- Shared internal definitions in `oracle_fdw.h`.
- SQL installation scripts that register functions, the foreign data wrapper, and sample objects.
- Documentation in `README.oracle_fdw`.
- Regression and setup SQL in `sql/oracle_fdw.sql` and expected output under `expected/`.

```mermaid
graph TB
    Client["PostgreSQL Client"] --> PG["PostgreSQL Server"]
    PG --> Ext["Oracle FDW Extension"]
    Ext --> Impl["C Implementation<br/>oracle_fdw.c"]
    Ext --> Schema["Extension Schema Objects<br/>oracle_fdw--1.3.sql"]
    Ext --> Types["Shared Definitions<br/>oracle_fdw.h"]
    Impl --> OCI["Oracle Client Library"]
    OCI --> RemoteDB["Remote Oracle Database"]
```

**Diagram sources**
- [oracle_fdw.c:1-120](file://oracle_fdw.c#L1-L120)
- [oracle_fdw.h:1-80](file://oracle_fdw.h#L1-L80)
- [oracle_fdw--1.3.sql:1-81](file://oracle_fdw--1.3.sql#L1-L81)

**Section sources**
- [oracle_fdw.c:1-120](file://oracle_fdw.c#L1-L120)
- [oracle_fdw.h:1-80](file://oracle_fdw.h#L1-L80)
- [oracle_fdw--1.3.sql:1-81](file://oracle_fdw--1.3.sql#L1-L81)
- [README.oracle_fdw:1-40](file://README.oracle_fdw#L1-L40)

## Core Components
The public API surface relevant to this documentation includes:

| Interface | Return Type | Purpose |
|---|---|---|
| `oracle_query(server name, statement text, params text[] DEFAULT NULL)` | `SETOF record` | Executes a remote query with results and returns all rows. The result shape is defined at the call site. |
| `oracle_scalar(server name, statement text, params text[] DEFAULT NULL)` | `text` | Executes a remote query and returns only the first column of the first row as text. |
| `oracle_call(server name, func text, VARIADIC args text[] DEFAULT NULL)` | `text` | Calls a remote function that may modify data; arguments are bound to named placeholders and the function result is returned through an OUT bind. |
| `oracle_exec(server name, block text, VARIADIC args text[] DEFAULT NULL)` | `text` | Executes an anonymous PL/SQL block that assigns its result to a bind parameter and returns it as text. |
| `oracle_execute(server name, statement text)` | `void` | Executes arbitrary remote SQL without returning results, typically DDL. |
| `oracle_close_connections()` | `void` | Closes all cached Oracle connections in the current session. |
| `oracle_diag(name DEFAULT NULL)` | `text` | Returns diagnostic information such as extension, PostgreSQL, Oracle client, and Oracle server versions. |

These functions are registered by the extension’s SQL script and implemented in the C module.

**Section sources**
- [oracle_fdw--1.3.sql:1-81](file://oracle_fdw--1.3.sql#L1-L81)
- [oracle_fdw.c:314-322](file://oracle_fdw.c#L314-L322)
- [README.oracle_fdw:108-170](file://README.oracle_fdw#L108-L170)

## Architecture Overview
The Oracle FDW integrates with PostgreSQL through the FDW API and uses the Oracle Call Interface (OCI) to communicate with the remote database. The fork adds four SQL-callable functions that expose remote query and PL/SQL invocation to SQL callers.

```mermaid
sequenceDiagram
    participant App as "Application"
    participant PG as "PostgreSQL"
    participant Ext as "oracle_fdw Functions"
    participant Conn as "Oracle Session Cache"
    participant Oci as "Oracle Client"
    participant DB as "Remote Oracle Database"

    App->>PG: "Call oracle_query/server/statement/params"
    PG->>Ext: "Invoke oracle_query()"
    Ext->>Conn: "Resolve or open Oracle connection"
    Conn->>Oci: "Prepare and execute remote statement"
    Oci->>DB: "Run query"
    DB-->>Oci: "Return result set"
    Oci-->>Conn: "Fetch rows"
    Conn-->>Ext: "Rows and metadata"
    Ext-->>PG: "Result set as SETOF record"
    PG-->>App: "Row-by-row delivery"
```

**Diagram sources**
- [oracle_fdw.c:1-120](file://oracle_fdw.c#L1-L120)
- [oracle_fdw.h:20-80](file://oracle_fdw.h#L20-L80)
- [oracle_fdw--1.3.sql:30-81](file://oracle_fdw--1.3.sql#L30-L81)

## Detailed Component Analysis

### Function: `oracle_query`
- **Signature:** `oracle_query(server name, statement text, params text[] DEFAULT NULL) RETURNS SETOF record`
- **Purpose:** Execute a remote query that returns one or more result rows.
- **Parameters:**
  - `server`: Name of a PostgreSQL foreign server configured for Oracle.
  - `statement`: A string containing a remote Oracle query. Bind parameters use positional placeholders `:1`, `:2`, and so on.
  - `params`: Optional array of strings. Each element binds to the corresponding placeholder. A NULL array element binds SQL NULL. Values are passed as strings and interpreted by Oracle.
- **Return value:** A set of rows. The caller must provide a column definition list specifying the expected result columns and types.
- **Behavioral notes:**
  - The statement must be accepted by Oracle as a query.
  - Unsupported remote data types can cause errors when those columns are read.
  - Only the columns actually needed by the surrounding query are retrieved.
- **Error conditions:**
  - Invalid or missing foreign server.
  - Statement rejected because it is not a query.
  - Parameter binding failures.
  - Unsupported or untranslatable column types encountered during fetch.
  - Oracle runtime errors returned from the remote server.
- **Example pattern:**
  - Define a foreign server and user mapping.
  - Call `oracle_query` with a column definition list matching the expected result.
  - Use the resulting set like any other derived table.

```mermaid
flowchart TD
    Start(["Call oracle_query"]) --> ValidateServer["Validate foreign server"]
    ValidateServer --> ParseStmt["Parse remote statement"]
    ParseStmt --> CheckQuery{"Is Oracle query?"}
    CheckQuery -->|No| ErrorNotQuery["Reject non-query statement"]
    CheckQuery -->|Yes| BindParams["Bind params :1, :2, ..."]
    BindParams --> Execute["Execute remote query"]
    Execute --> Fetch["Fetch result rows"]
    Fetch --> MapTypes["Map Oracle columns to requested PostgreSQL types"]
    MapTypes --> Deliver["Deliver rows to caller"]
    Deliver --> End(["Return SETOF record"])
    ErrorNotQuery --> End
```

**Diagram sources**
- [oracle_fdw--1.3.sql:40-55](file://oracle_fdw--1.3.sql#L40-L55)
- [README.oracle_fdw:108-170](file://README.oracle_fdw#L108-L170)

**Section sources**
- [oracle_fdw--1.3.sql:40-55](file://oracle_fdw--1.3.sql#L40-L55)
- [README.oracle_fdw:108-170](file://README.oracle_fdw#L108-L170)

### Function: `oracle_scalar`
- **Signature:** `oracle_scalar(server name, statement text, params text[] DEFAULT NULL) RETURNS text`
- **Purpose:** Execute a remote query and return only the first column of the first row as text.
- **Parameters:** Same as `oracle_query`.
- **Return value:** Text representation of the first column of the first row. Returns SQL NULL if no rows are returned or if the first column value is NULL.
- **Behavioral notes:**
  - Fetch stops after the first row.
  - Later rows and later columns are neither transferred nor evaluated.
  - Errors or unsupported types in later rows or columns do not affect this call.
- **Error conditions:**
  - Same as `oracle_query`, except that unexpected values beyond the first column are ignored.
- **Example pattern:**
  - Use it where a single scalar value is needed, similar to calling a remote function through a database link.

```mermaid
flowchart TD
    Start(["Call oracle_scalar"]) --> ValidateServer["Validate foreign server"]
    ValidateServer --> Execute["Execute remote query"]
    Execute --> FirstRow{"Has first row?"}
    FirstRow -->|No| ReturnNull["Return NULL"]
    FirstRow -->|Yes| ReadFirstCol["Read first column as text"]
    ReadFirstCol --> StopFetch["Stop fetching after first row"]
    StopFetch --> ReturnText["Return text value"]
    ReturnNull --> End(["Exit"])
    ReturnText --> End
```

**Diagram sources**
- [oracle_fdw--1.3.sql:55-65](file://oracle_fdw--1.3.sql#L55-L65)
- [README.oracle_fdw:108-170](file://README.oracle_fdw#L108-L170)

**Section sources**
- [oracle_fdw--1.3.sql:55-65](file://oracle_fdw--1.3.sql#L55-L65)
- [README.oracle_fdw:108-170](file://README.oracle_fdw#L108-L170)

### Function: `oracle_call`
- **Signature:** `oracle_call(server name, func text, VARIADIC args text[] DEFAULT NULL) RETURNS text`
- **Purpose:** Call a remote Oracle function that may modify data and return its result as text.
- **Parameters:**
  - `server`: Name of the foreign server.
  - `func`: One-to-three-part unquoted identifier identifying the remote function.
  - `args`: Optional variadic string arguments. They are bound to named placeholders `:p1`, `:p2`, and so on.
- **Return value:** Text representation of the function result, which is returned through the OUT bind `:p0`.
- **Behavioral notes:**
  - Suitable for remote functions that change state or perform side effects.
  - The function name must follow Oracle naming rules for schema-qualified identifiers.
- **Error conditions:**
  - Invalid function name or missing function.
  - Argument binding failures.
  - Remote function raises an error.
  - Result conversion to text fails.

```mermaid
sequenceDiagram
    participant Caller as "Caller"
    participant Func as "oracle_call"
    participant Oci as "Oracle Client"
    participant RemoteFunc as "Remote Oracle Function"

    Caller->>Func: "oracle_call(server, func, :p1, :p2, ...)"
    Func->>Oci: "Bind :p1, :p2, ..."
    Oci->>RemoteFunc: "Invoke function"
    RemoteFunc-->>Oci: "Set OUT bind :p0"
    Oci-->>Func: "Return :p0"
    Func-->>Caller: "text result"
```

**Diagram sources**
- [oracle_fdw--1.3.sql:65-75](file://oracle_fdw--1.3.sql#L65-L75)
- [README.oracle_fdw:108-170](file://README.oracle_fdw#L108-L170)

**Section sources**
- [oracle_fdw--1.3.sql:65-75](file://oracle_fdw--1.3.sql#L65-L75)
- [README.oracle_fdw:108-170](file://README.oracle_fdw#L108-L170)

### Function: `oracle_exec`
- **Signature:** `oracle_exec(server name, block text, VARIADIC args text[] DEFAULT NULL) RETURNS text`
- **Purpose:** Execute an anonymous PL/SQL block that assigns its result to the bind parameter `:p0` and return that result as text.
- **Parameters:**
  - `server`: Name of the foreign server.
  - `block`: Anonymous PL/SQL block text.
  - `args`: Optional variadic string arguments bound to `:p1`, `:p2`, and so on.
- **Return value:** Text representation of the value assigned to `:p0`.
- **Behavioral notes:**
  - Use when the remote PL/SQL block produces a result value.
  - For blocks without a result, prefer `oracle_execute`.
- **Error conditions:**
  - PL/SQL compilation or execution errors.
  - Missing assignment to `:p0`.
  - Conversion of the result to text fails.

```mermaid
flowchart TD
    Start(["Call oracle_exec"]) --> ValidateBlock["Validate PL/SQL block"]
    ValidateBlock --> BindArgs["Bind :p1, :p2, ..."]
    BindArgs --> RunBlock["Run anonymous PL/SQL block"]
    RunBlock --> HasOut{"Sets :p0?"}
    HasOut -->|No| ErrorNoOut["Error: missing :p0 assignment"]
    HasOut -->|Yes| ConvertOut["Convert :p0 to text"]
    ConvertOut --> ReturnOut["Return text"]
    ErrorNoOut --> End(["Exit"])
    ReturnOut --> End
```

**Diagram sources**
- [oracle_fdw--1.3.sql:75-81](file://oracle_fdw--1.3.sql#L75-L81)
- [README.oracle_fdw:108-170](file://README.oracle_fdw#L108-L170)

**Section sources**
- [oracle_fdw--1.3.sql:75-81](file://oracle_fdw--1.3.sql#L75-L81)
- [README.oracle_fdw:108-170](file://README.oracle_fdw#L108-L170)

### Function: `oracle_execute`
- **Signature:** `oracle_execute(server name, statement text) RETURNS void`
- **Purpose:** Execute arbitrary SQL on the remote Oracle server that does not return results, typically DDL.
- **Parameters:**
  - `server`: Name of the foreign server.
  - `statement`: Remote SQL statement.
- **Return value:** None.
- **Behavioral notes:**
  - DDL statements may issue implicit commits in Oracle.
  - Avoid using inside multi-statement transactions unless transaction behavior is understood.
- **Error conditions:**
  - Remote SQL syntax or semantic errors.
  - Permission errors on the remote server.
  - Implicit commit behavior conflicts with application transaction expectations.

**Section sources**
- [oracle_fdw--1.3.sql:20-35](file://oracle_fdw--1.3.sql#L20-L35)
- [README.oracle_fdw:108-170](file://README.oracle_fdw#L108-L170)

### Utility Functions
- `oracle_close_connections()`: Closes all cached Oracle connections in the current session. Cannot be called inside a transaction that modifies Oracle data.
- `oracle_diag(name DEFAULT NULL)`: Returns diagnostic text including extension, PostgreSQL, Oracle client, and Oracle server versions; optionally includes environment variables or foreign server details.

**Section sources**
- [oracle_fdw--1.3.sql:10-25](file://oracle_fdw--1.3.sql#L10-L25)
- [README.oracle_fdw:108-170](file://README.oracle_fdw#L108-L170)

## Architecture Overview
The extension supports both foreign table access and direct remote query execution.

```mermaid
graph TB
    subgraph "PostgreSQL"
        FDW["FDW Layer"]
        SQLAPI["SQL API Functions"]
        Catalog["Catalog and Options"]
    end

    subgraph "Oracle"
        RemoteTable["Remote Tables and Views"]
        RemoteQuery["Remote Queries"]
        RemotePLSQL["Remote Functions and PL/SQL"]
    end

    SQLAPI --> FDW
    FDW --> Catalog
    FDW --> RemoteTable
    FDW --> RemoteQuery
    FDW --> RemotePLSQL
```

**Diagram sources**
- [oracle_fdw.c:1-120](file://oracle_fdw.c#L1-L120)
- [oracle_fdw.h:1-80](file://oracle_fdw.h#L1-L80)
- [oracle_fdw--1.3.sql:1-81](file://oracle_fdw--1.3.sql#L1-L81)

## Detailed Component Analysis

### SQL DDL Interfaces

#### CREATE SERVER
- **Purpose:** Define a connection target to an Oracle database.
- **Required option:**
  - `dbserver`: Oracle connection string. An empty string means local BEQUEATH connections.
- **Optional options:**
  - `isolation_level`: Transaction isolation level for Oracle. Supported values include `serializable`, `read_committed`, and `read_only`. Default is `serializable`.
  - `nchar`: Enables additional character conversion for NCHAR/NVARCHAR2 data when required.
  - `set_timezone`: Sets Oracle session time zone from PostgreSQL `timezone` on connection creation.

#### CREATE USER MAPPING
- **Purpose:** Bind a PostgreSQL role to an Oracle identity.
- **Options:**
  - `user`: Oracle username.
  - `password`: Oracle password.
  - External authentication may be used by setting appropriate values.

#### CREATE FOREIGN TABLE
- **Purpose:** Define a PostgreSQL foreign table backed by an Oracle table, view, or arbitrary Oracle query.
- **Required table option:**
  - `table`: Oracle table name, or an Oracle query enclosed in parentheses.
- **Optional table options:**
  - `schema`: Oracle schema owner.
  - `dblink`: Oracle database link.
  - `max_long`: Maximum length for LONG, LONG RAW, and XMLTYPE columns.
  - `readonly`: Disables INSERT, UPDATE, DELETE when enabled.
  - `sample_percent`: Percentage of blocks sampled during ANALYZE.
  - `prefetch`: Number of rows fetched per round trip.
  - `lob_prefetch`: Prefetched LOB size in bytes.
- **Column options:**
  - `key`: Marks primary key columns required for UPDATE and DELETE.
  - `strip_zeros`: Removes ASCII zero characters from character columns during transfer.

#### ALTER FOREIGN TABLE
- **Supported operations:**
  - Adding, dropping, renaming, or altering column attributes.
  - Changing table-level options such as `readonly`, `prefetch`, `lob_prefetch`, and others documented under foreign table options.
- **Constraints:**
  - Column-level changes must respect Oracle column definitions and FDW translation rules.

#### IMPORT FOREIGN SCHEMA
- **Purpose:** Bulk import Oracle schema objects as PostgreSQL foreign tables.
- **Supported options:**
  - `case`: Case folding for imported names (`keep`, `lower`, `smart`).
  - `collation`: Collation used for case folding.
  - `dblink`: Oracle database link.
  - `readonly`: Apply to imported tables.
  - `skip_tables`, `skip_views`, `skip_matviews`: Control which object types are imported.
  - Inherited table options: `max_long`, `sample_percent`, `prefetch`, `lob_prefetch`, `nchar`, `set_timezone`.

```mermaid
flowchart TD
    StartDDL(["Define Oracle Access"]) --> CreateServer["CREATE SERVER"]
    CreateServer --> CreateUserMapping["CREATE USER MAPPING"]
    CreateUserMapping --> CreateTable["CREATE FOREIGN TABLE"]
    CreateTable --> ImportSchema["IMPORT FOREIGN SCHEMA"]
    ImportSchema --> AlterTable["ALTER FOREIGN TABLE"]
    AlterTable --> Query["Use SELECT, INSERT, UPDATE, DELETE"]
```

**Diagram sources**
- [README.oracle_fdw:506-780](file://README.oracle_fdw#L506-L780)
- [sql/oracle_fdw.sql:1-120](file://sql/oracle_fdw.sql#L1-L120)

**Section sources**
- [README.oracle_fdw:506-780](file://README.oracle_fdw#L506-L780)
- [sql/oracle_fdw.sql:1-120](file://sql/oracle_fdw.sql#L1-L120)

### Data Type Mappings
Oracle types are mapped to PostgreSQL types according to the following general rules:

| Oracle type | Possible PostgreSQL types | Notes |
|---|---|---|
| CHAR | char, varchar, text | |
| NCHAR | char, varchar, text | |
| VARCHAR / VARCHAR2 | char, varchar, text, json | JSON support depends on Oracle type handling. |
| NVARCHAR2 | char, varchar, text | |
| CLOB / NCLOB | char, varchar, text, json | |
| LONG | char, varchar, text | |
| RAW | uuid, bytea | |
| BLOB | bytea | |
| BFILE | bytea | Read-only. |
| LONG RAW | bytea | |
| NUMBER | numeric, float4, float8, char, varchar, text | Integer ranges may map to int2, int4, int8, boolean when applicable. |
| FLOAT | numeric, float4, float8, char, varchar, text | |
| BINARY_FLOAT | numeric, float4, float8, char, varchar, text | |
| BINARY_DOUBLE | numeric, float4, float8, char, varchar, text | |
| DATE | date, timestamp, timestamptz, char, varchar, text | |
| TIMESTAMP | date, timestamp, timestamptz, char, varchar, text | |
| TIMESTAMP WITH TIME ZONE | date, timestamp, timestamptz, char, varchar, text | |
| TIMESTAMP WITH LOCAL TIME ZONE | date, timestamp, timestamptz, char, varchar, text | Use `set_timezone` for consistent conversion to `timestamp`. |
| INTERVAL YEAR TO MONTH | interval, char, varchar, text | |
| INTERVAL DAY TO SECOND | interval, char, varchar, text | |
| XMLTYPE | xml, char, varchar, text | Insert/update limited by VARCHAR2 maximum length. |
| MDSYS.SDO_GEOMETRY | geometry | Requires PostGIS. Supports common geometric primitives. |

Additional rules:
- Converting NUMBER to boolean treats 0 as false and nonzero as true.
- XMLTYPE insert/update is limited by Oracle VARCHAR2 maximum length.
- For TIMESTAMP WITH LOCAL TIME ZONE to `timestamp`, consider enabling `set_timezone` on the foreign server.

**Section sources**
- [README.oracle_fdw:720-820](file://README.oracle_fdw#L720-L820)

### Error Conditions and Resolution

| Area | Common error condition | Description | Resolution steps |
|---|---|---|---|
| Connection | Unable to establish connection | Oracle client cannot connect using `dbserver`, credentials, or environment settings. | Verify Oracle client configuration, `dbserver`, `user`, `password`, and environment variables such as `ORACLE_HOME`. |
| Permissions | Remote permission denied | Oracle user lacks privileges for the target table or function. | Grant CONNECT and object privileges on the remote Oracle objects. |
| Query validation | Non-query statement | `oracle_query` or `oracle_scalar` received DML, DDL, or PL/SQL. | Use `oracle_call` or `oracle_exec` for modifying calls; use `oracle_execute` for non-result SQL. |
| Parameter binding | Placeholder mismatch | Parameters do not match `:1`, `:2`, ..., `:p1`, `:p2`, ... expectations. | Ensure argument count and placeholder usage match the function signature. |
| Type conversion | Unsupported or oversized value | Oracle value exceeds PostgreSQL column limits or has unsupported type. | Adjust PostgreSQL column types, restrict data, or create a view with explicit casting. |
| Long values | ORA-01406 truncated column | Retrieved LONG/LONG RAW/XMLTYPE exceeds `max_long`. | Increase `max_long` on the foreign table. |
| LOBs | Excessive memory or extra round trips | LOB size exceeds `lob_prefetch`. | Tune `lob_prefetch`; avoid unnecessarily large LOBs. |
| Transactions | ORA-08177 serialization failure | Serialized transaction conflict on Oracle. | Retry failed transactions or adjust `isolation_level`. |
| Time zones | ORA-01882 timezone region not found | Oracle does not recognize PostgreSQL `timezone`. | Set a recognized time zone or leave `set_timezone` off and configure `ORA_SDTZ`. |
| Character data | Embedded NUL or invalid character | Character conversion fails due to NUL or unsupported encoding. | Enable `strip_zeros` where appropriate; ensure correct `nls_lang`. |

**Section sources**
- [README.oracle_fdw:506-780](file://README.oracle_fdw#L506-L780)
- [README.oracle_fdw:720-820](file://README.oracle_fdw#L720-L820)
- [oracle_fdw.c:120-260](file://oracle_fdw.c#L120-L260)

### Version Compatibility and Deprecation Notices
- **Extension version:** The shared header defines the development version string.
- **PostgreSQL versions:** The README states PostgreSQL 15 or better is required, with PostgreSQL 14 support ending in November 2026 and minor release incompatibilities noted for certain 15.x releases.
- **Oracle client/server:** Minimum Oracle client version is 11.2; tested clients include 19 and 23; servers include 18, 21, and 23.
- **Deprecation guidance:**
  - Do not rely on undocumented internal structures.
  - Prefer stable SQL interfaces over ad hoc backend debugging.
  - The fork’s new functions replace manual database-link patterns for remote function calls.

**Section sources**
- [oracle_fdw.h:20-30](file://oracle_fdw.h#L20-L30)
- [README.oracle_fdw:1024-1075](file://README.oracle_fdw#L1024-L1075)

### Programming Language Bindings and Client Integration
Oracle FDW is integrated into PostgreSQL rather than exposed as a standalone C API for external applications. Integration points include:

- **SQL-driven applications:** Use the four functions directly from SQL, PL/pgSQL, or any language that can call PostgreSQL functions.
- **Application frameworks:** Connect to PostgreSQL through drivers such as libpq, JDBC, ODBC, Npgsql, psycopg, or language-specific libraries.
- **Client library choice:** Choose a driver compatible with your application language and PostgreSQL deployment model.
- **Best practices:**
  - Use prepared statements at the PostgreSQL layer when reusing the same remote query.
  - Keep parameter arrays small and explicitly typed through string representations.
  - Handle retry logic for serialization failures and transient Oracle errors.
  - Avoid embedding large binary or LOB data in application-side buffers when possible; let Oracle handle large objects through proper column mappings.

[No sources needed since this section provides general integration guidance]

## Dependency Analysis
The main dependencies are:

- PostgreSQL catalog and FDW APIs.
- Oracle Call Interface (OCI).
- Optional PostGIS for geometry support.
- Environment and Oracle client configuration.

```mermaid
graph LR
    PGAPI["PostgreSQL FDW API"] --> Impl["oracle_fdw.c"]
    OCI["Oracle Call Interface"] --> Impl
    PostGIS["PostGIS geometry"] --> Impl
    Env["Environment and Client Config"] --> Impl
    Impl --> Remotes["Remote Oracle Objects"]
```

**Diagram sources**
- [oracle_fdw.c:1-120](file://oracle_fdw.c#L1-L120)
- [oracle_fdw.h:20-80](file://oracle_fdw.h#L20-L80)

**Section sources**
- [oracle_fdw.c:1-120](file://oracle_fdw.c#L1-L120)
- [oracle_fdw.h:20-80](file://oracle_fdw.h#L20-L80)

## Performance Considerations
- **Prefetch tuning:** Increase `prefetch` to reduce round trips, but monitor memory usage.
- **LOB prefetch:** Tune `lob_prefetch` to match typical LOB sizes.
- **Statistics:** Run ANALYZE on foreign tables; consider `sample_percent` for large tables.
- **Pushdown:** Simple WHERE and ORDER BY conditions can be pushed to Oracle; complex expressions may not.
- **Join pushdown:** Joins between foreign tables on the same server may be pushed down, subject to restrictions.
- **Transaction isolation:** `serializable` prevents inconsistencies but may raise serialization errors; `read_committed` reduces serialization errors at the cost of potential inconsistency risk under repeated scans.
- **Connection caching:** Connections are cached per session; use `oracle_close_connections()` carefully to release resources.

[No sources needed since this section provides general performance guidance]

## Troubleshooting Guide
Common diagnostics and remediation steps:

1. **Verify environment:**
   - Confirm Oracle client is installed and reachable.
   - Check `ORACLE_HOME`, PATH, and network connectivity.
2. **Check diagnostics:**
   - Call `oracle_diag()` to see extension, PostgreSQL, client, and server versions.
   - If a foreign server name is provided, include server-specific diagnostics.
3. **Review options:**
   - Validate `dbserver`, `user`, `password`, `isolation_level`, `nchar`, and `set_timezone`.
   - Validate foreign table options such as `table`, `schema`, `prefetch`, and `lob_prefetch`.
4. **Inspect plans:**
   - Use EXPLAIN and EXPLAIN VERBOSE to see generated Oracle queries and plans.
5. **Handle known errors:**
   - Serialization failures: retry transactions.
   - Truncated LONG values: increase `max_long`.
   - Timezone errors: adjust PostgreSQL timezone or disable `set_timezone`.
   - NUL or invalid characters: enable `strip_zeros` for affected columns.

**Section sources**
- [README.oracle_fdw:108-170](file://README.oracle_fdw#L108-L170)
- [README.oracle_fdw:506-780](file://README.oracle_fdw#L506-L780)
- [README.oracle_fdw:720-820](file://README.oracle_fdw#L720-L820)

## Conclusion
Oracle FDW provides a robust bridge between PostgreSQL and Oracle. This fork extends the standard foreign table interface with four powerful SQL functions that allow direct execution of remote queries and PL/SQL. Correctly configuring servers, mappings, and table options, understanding data type mappings, and applying the troubleshooting guidance will help you integrate Oracle data reliably and efficiently.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Complete Public Function Summary

| Function | Signature | Returns | Key constraints |
|---|---|---|---|
| `oracle_query` | `oracle_query(server name, statement text, params text[] DEFAULT NULL)` | `SETOF record` | Statement must be a query; define result types at call site. |
| `oracle_scalar` | `oracle_scalar(server name, statement text, params text[] DEFAULT NULL)` | `text` | Returns first column of first row; ignores later rows/columns. |
| `oracle_call` | `oracle_call(server name, func text, VARIADIC args text[] DEFAULT NULL)` | `text` | Calls remote function; result returned via `:p0`. |
| `oracle_exec` | `oracle_exec(server name, block text, VARIADIC args text[] DEFAULT NULL)` | `text` | Executes PL/SQL block assigning result to `:p0`. |
| `oracle_execute` | `oracle_execute(server name, statement text)` | `void` | Non-result SQL, usually DDL. |
| `oracle_close_connections` | `oracle_close_connections()` | `void` | Close cached sessions outside modifying transactions. |
| `oracle_diag` | `oracle_diag(name DEFAULT NULL)` | `text` | Diagnostic information. |

**Section sources**
- [oracle_fdw--1.3.sql:1-81](file://oracle_fdw--1.3.sql#L1-L81)
- [README.oracle_fdw:108-170](file://README.oracle_fdw#L108-L170)