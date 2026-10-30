# Foreign Server Options

<cite>
**Referenced Files in This Document**   
- [oracle_fdw.c](file://oracle_fdw.c)
- [oracle_fdw.h](file://oracle_fdw.h)
- [README.oracle_fdw](file://README.oracle_fdw)
- [doc/usage-examples.md](file://doc/usage-examples.md)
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

## Introduction
This document describes the foreign server options supported by the Oracle FDW extension for PostgreSQL. It focuses on connection configuration, connection lifecycle behavior, internationalization settings, and performance-related options that can be specified when creating a foreign server or a foreign table.

The documentation distinguishes between:
- **Foreign data wrapper options**, which apply to the wrapper definition itself.
- **Foreign server options**, which apply to a specific Oracle database target.
- **User mapping options**, which provide credentials for each PostgreSQL role.
- **Foreign table options**, which affect how a particular Oracle table or query is accessed.

It also clarifies which options are actually implemented in this codebase and which requested features (such as explicit connection pooling controls, statement-level timeouts, SSL/TLS options, NLS_LANG locale parsing, or `prefetch_rows` / `array_size`) are not present.

## Project Structure
The relevant implementation is primarily in the main FDW source file, with shared type definitions in the header file. User-facing configuration examples appear in the README and SQL test scripts.

```mermaid
graph TB
    A["PostgreSQL DDL<br/>CREATE FOREIGN DATA WRAPPER / SERVER / TABLE"] --> B["oracle_fdw.c<br/>Option validator and state builder"]
    B --> C["oracle_fdw.h<br/>Shared structures and types"]
    A --> D["README.oracle_fdw<br/>Documented options and usage guidance"]
    A --> E["sql/oracle_fdw.sql<br/>Sample server and table creation"]
    D --> F["doc/usage-examples.md<br/>Connect string and environment examples"]
```

**Diagram sources**
- [oracle_fdw.c:186-208](file://oracle_fdw.c#L186-L208)
- [oracle_fdw.c:225-241](file://oracle_fdw.c#L225-L241)
- [oracle_fdw.h:32-80](file://oracle_fdw.h#L32-L80)
- [README.oracle_fdw:532-885](file://README.oracle_fdw#L532-L885)
- [sql/oracle_fdw.sql:1-40](file://sql/oracle_fdw.sql#L1-L40)
- [doc/usage-examples.md:1-30](file://doc/usage-examples.md#L1-L30)

**Section sources**
- [oracle_fdw.c:186-208](file://oracle_fdw.c#L186-L208)
- [oracle_fdw.c:225-241](file://oracle_fdw.c#L225-L241)
- [oracle_fdw.h:32-80](file://oracle_fdw.h#L32-L80)
- [README.oracle_fdw:532-885](file://README.oracle_fdw#L532-L885)
- [sql/oracle_fdw.sql:1-40](file://sql/oracle_fdw.sql#L1-L40)
- [doc/usage-examples.md:1-30](file://doc/usage-examples.md#L1-L30)

## Core Components
The FDW defines option names through constants and maps them to catalog objects:
- Foreign data wrapper options include `nls_lang`.
- Foreign server options include `dbserver`, `isolation_level`, `nchar`, and `set_timezone`.
- User mapping options include `user` and `password`.
- Foreign table options include `table`, `dblink`, `schema`, `max_long`, `readonly`, `sample_percent`, `prefetch`, and `lob_prefetch`.

The runtime state carries the connect string, isolation level, and resolved `NLS_LANG` value.

```mermaid
classDiagram
    class OracleFdwState {
        +string dbserver
        +oraIsoLevel isolation_level
        +string nls_lang
    }

    class OptionRegistry {
        +registerWrapperOption(name, context, required)
        +registerServerOption(name, context, required)
        +registerTableOption(name, context, required)
        +validateBoolean(option)
        +validateIntegerRange(option, min, max)
        +parseIsolationLevel(value)
    }

    class ConnectionLifetime {
        +cacheConnections()
        +closeOnSessionEnd()
        +allowCloseWhenIdle()
        +preventCloseDuringDml()
    }

    OracleFdwState --> ConnectionLifetime : "used during connection setup"
    OptionRegistry --> OracleFdwState : "populates"
```

**Diagram sources**
- [oracle_fdw.c:255-270](file://oracle_fdw.c#L255-L270)
- [oracle_fdw.c:225-241](file://oracle_fdw.c#L225-L241)
- [README.oracle_fdw:532-885](file://README.oracle_fdw#L532-L885)

**Section sources**
- [oracle_fdw.c:186-208](file://oracle_fdw.c#L186-L208)
- [oracle_fdw.c:225-241](file://oracle_fdw.c#L225-L241)
- [oracle_fdw.c:255-270](file://oracle_fdw.c#L255-L270)
- [README.oracle_fdw:532-885](file://README.oracle_fdw#L532-L885)

## Architecture Overview
Oracle FDW connects to Oracle through the OCI layer provided by the Oracle client. Connections are cached per PostgreSQL session rather than created for every individual query. The FDW tracks whether a remote transaction has modified data so it can prevent closing connections while they are still active.

```mermaid
sequenceDiagram
    participant Client as "PostgreSQL Client"
    participant PG as "PostgreSQL Backend"
    participant FDW as "oracle_fdw.c"
    participant Cache as "Connection cache"
    participant Oracle as "Oracle Server"

    Client->>PG: "CREATE SERVER ... OPTIONS (dbserver '...')"
    PG->>FDW: "Validate and store server options"
    Client->>PG: "SELECT from foreign table"
    PG->>FDW: "Prepare scan"
    FDW->>Cache: "Get or create Oracle connection"
    Cache->>Oracle: "Establish OCI session"
    Oracle-->>Cache: "Connected"
    Cache-->>FDW: "Session handle"
    FDW->>Oracle: "Execute prepared statement"
    Oracle-->>FDW: "Result rows"
    FDW-->>PG: "Return rows"
    PG-->>Client: "Final result"
```

**Diagram sources**
- [oracle_fdw.h:32-80](file://oracle_fdw.h#L32-L80)
- [README.oracle_fdw:740-780](file://README.oracle_fdw#L740-L780)
- [sql/oracle_fdw.sql:12-18](file://sql/oracle_fdw.sql#L12-L18)

**Section sources**
- [oracle_fdw.h:32-80](file://oracle_fdw.h#L32-L80)
- [README.oracle_fdw:740-780](file://README.oracle_fdw#L740-L780)
- [sql/oracle_fdw.sql:12-18](file://sql/oracle_fdw.sql#L12-L18)

## Detailed Component Analysis

### Connect String Parameter: `dbserver`
The `dbserver` foreign server option is the Oracle connection string. Its behavior is delegated to the Oracle client:

- Any form accepted by the configured Oracle client is valid.
- An empty string means a local BEQUEATH connection.
- Remote examples use EZCONNECT-style forms such as `//hostname:port/service_name`.
- TNS aliases and other naming methods are supported only if the Oracle client is configured accordingly.

Important implications:
- The option does not parse hostname, port, service name, or protocol fragments itself.
- Authentication is not performed here; user mapping provides credentials.
- Environment variables such as `ORACLE_HOME`, `ORACLE_SID`, `TWO_TASK`, and `TNS_ADMIN` influence how the Oracle client resolves the connection.

```mermaid
flowchart TD
    Start["dbserver value"] --> Empty{"Empty string?"}
    Empty -->|Yes| Local["Use local BEQUEATH connection"]
    Empty -->|No| Client["Pass to Oracle client"]
    Client --> Configured{"Oracle client configured?"}
    Configured -->|No| Error["Connection fails due to missing client configuration"]
    Configured -->|Yes| Form{"Supported client form"}
    Form --> Ezconnect["EZCONNECT or direct host/port/service"]
    Form --> Tns["TNS alias or other naming method"]
    Ezconnect --> Connect["OCI connect using client rules"]
    Tns --> Connect
    Local --> Connect
```

**Diagram sources**
- [README.oracle_fdw:532-550](file://README.oracle_fdw#L532-L550)
- [doc/usage-examples.md:10-20](file://doc/usage-examples.md#L10-L20)

**Section sources**
- [README.oracle_fdw:532-550](file://README.oracle_fdw#L532-L550)
- [doc/usage-examples.md:10-20](file://doc/usage-examples.md#L10-L20)

### Transaction Isolation Level: `isolation_level`
The `isolation_level` option controls the Oracle transaction isolation level used by oracle_fdw.

Valid values:
- `serializable`
- `read_committed`
- `read_only`

Default:
- `serializable`

Behavioral notes:
- Read stability matters because a foreign table may be scanned more than once during a single PostgreSQL statement.
- Only Oracle’s SERIALIZABLE or READ ONLY isolation levels guarantee read stability against concurrent modifications.
- Oracle’s SERIALIZABLE mode can cause serialization errors in some scenarios; READ COMMITTED avoids those errors but introduces a risk of inconsistencies if the same foreign table is scanned multiple times.

```mermaid
flowchart TD
    Start["isolation_level option"] --> Parse["Parse value"]
    Parse --> Valid{"Value is serializable, read_committed, or read_only?"}
    Valid -->|No| Error["Invalid isolation_level"]
    Valid -->|Yes| Apply["Apply at Oracle session"]
    Apply --> Stability{"Statement scans table more than once?"}
    Stability -->|Yes| Risk{"Read stability important?"}
    Risk -->|Yes| Recommend["Prefer serializable or read_only"]
    Risk -->|No| Accept["Accept possible inconsistency with read_committed"]
    Stability -->|No| Accept
```

**Diagram sources**
- [README.oracle_fdw:550-585](file://README.oracle_fdw#L550-L585)
- [oracle_fdw.c:7556-7571](file://oracle_fdw.c#L7556-L7571)

**Section sources**
- [README.oracle_fdw:550-585](file://README.oracle_fdw#L550-L585)
- [oracle_fdw.c:7556-7571](file://oracle_fdw.c#L7556-L7571)

### Character and Time Zone Settings: `nls_lang`, `nchar`, `set_timezone`
These options control character conversion, national character handling, and time zone translation.

| Option | Scope | Type | Default | Purpose |
|---|---|---:|---:|---|
| `nls_lang` | Foreign data wrapper | String | Automatic detection with warning | Sets the `NLS_LANG` environment variable for Oracle sessions. |
| `nchar` | Foreign server | Boolean | Off | Enables more expensive Oracle-side character conversion for NCHAR/NVARCHAR2 columns. |
| `set_timezone` | Foreign server | Boolean | Off | Sets the Oracle session time zone to the current PostgreSQL `timezone` parameter when connecting. |

Key points:
- `nls_lang` should match the database encoding. If omitted, oracle_fdw attempts to choose a sensible value automatically.
- `nchar` can improve correctness for non-representable characters but has a noticeable performance cost and can trigger ORA-01461 errors under certain UPDATE conditions.
- `set_timezone` is useful when converting Oracle `TIMESTAMP WITH LOCAL TIME ZONE` to PostgreSQL `timestamp without time zone`. Changing PostgreSQL’s `timezone` after a connection exists does not update the Oracle session time zone; reconnecting clears the old session.

```mermaid
flowchart TD
    Start["Character/time zone options"] --> NlsLang["nls_lang set?"]
    NlsLang -->|Yes| WrapperEnv["Set NLS_LANG for Oracle session"]
    NlsLang -->|No| AutoGuess["Auto-guess NLS_LANG"]
    AutoGuess --> Warning{"Cannot determine safe value?"}
    Warning -->|Yes| Warn["Issue warning"]
    Warning -->|No| Ok["Proceed"]
    WrapperEnv --> Nchar["nchar enabled?"]
    AutoGuess --> Nchar
    Nchar -->|Yes| ExpensiveConversion["Enable expensive character conversion"]
    Nchar -->|No| NormalConversion["Use normal character conversion"]
    ExpensiveConversion --> SetTimezone["set_timezone enabled?"]
    NormalConversion --> SetTimezone
    SetTimezone -->|Yes| MapPgTz["Map PostgreSQL timezone to Oracle session"]
    SetTimezone -->|No| UseDefault["Use default Oracle timezone behavior"]
```

**Diagram sources**
- [README.oracle_fdw:532-550](file://README.oracle_fdw#L532-L550)
- [README.oracle_fdw:585-640](file://README.oracle_fdw#L585-L640)
- [oracle_fdw.c:5908-6022](file://oracle_fdw.c#L5908-L6022)

**Section sources**
- [README.oracle_fdw:532-550](file://README.oracle_fdw#L532-L550)
- [README.oracle_fdw:585-640](file://README.oracle_fdw#L585-L640)
- [oracle_fdw.c:5908-6022](file://oracle_fdw.c#L5908-L6022)

### User Mapping Options: `user`, `password`
User mapping options provide credentials for each PostgreSQL role.

| Option | Scope | Required | Purpose |
|---|---|---:|---|
| `user` | User mapping | Yes | Oracle user name; an empty string enables external authentication. |
| `password` | User mapping | Yes | Oracle password when not using external authentication. |

External authentication is supported by leaving the `user` option empty. This avoids storing Oracle passwords in the PostgreSQL catalog.

**Section sources**
- [README.oracle_fdw:640-660](file://README.oracle_fdw#L640-L660)

### Foreign Table Options Relevant to Data Retrieval
Although these are foreign table options, they directly affect how data is fetched from Oracle and therefore interact with connection and performance behavior.

| Option | Type | Default | Meaning |
|---|---:|---:|---|
| `table` | String | Required | Oracle table name or parenthesized query. |
| `dblink` | String | Optional | Oracle database link name. |
| `schema` | String | Optional | Oracle schema owner. |
| `max_long` | Integer | 32767 | Maximum length allocated for LONG/LONG RAW/XMLTYPE columns. |
| `readonly` | Boolean | Off | Disables INSERT, UPDATE, DELETE when true. |
| `sample_percent` | Float | 100 | ANALYZE sampling percentage for Oracle blocks. |
| `prefetch` | Integer | 50 | Rows fetched per round trip during a scan. |
| `lob_prefetch` | Integer | 1048576 | Bytes prefetched for LOB values. |

Validation constraints observed in the code:
- `max_long`: integer from 1 to 1073741823.
- `sample_percent`: float from 0.000001 to 100.
- `prefetch`: integer from 1 to 10240.
- `lob_prefetch`: integer from 0 to 536870912.

**Section sources**
- [README.oracle_fdw:660-885](file://README.oracle_fdw#L660-L885)
- [oracle_fdw.c:575-631](file://oracle_fdw.c#L575-L631)
- [oracle_fdw.c:2981-3031](file://oracle_fdw.c#L2981-L3031)

### Connection Pooling Behavior
The repository implements connection caching, not a configurable connection pool.

Observed behavior:
- Connections are cached because creating an Oracle session for every query is expensive.
- Cached connections are closed when the PostgreSQL session ends.
- `oracle_close_connections()` closes all open Oracle connections in the current session.
- Connections cannot be closed while a remote transaction has modified data; this is tracked per connection.

There is no server-level option controlling maximum connections, connections per user, or session cache size. The connection lifecycle is managed internally by the FDW and Oracle client.

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Active : "First access to foreign table"
    Active --> Busy : "Remote transaction modifies data"
    Busy --> Active : "Transaction ends"
    Active --> Closed : "PostgreSQL session ends"
    Busy --> Closed : "PostgreSQL session ends"
    Active --> Closed : "oracle_close_connections()"
    Busy --> Closed : "oracle_close_connections() rejected during DML"
```

**Diagram sources**
- [README.oracle_fdw:740-780](file://README.oracle_fdw#L740-L780)
- [oracle_fdw.h:32-42](file://oracle_fdw.h#L32-L42)

**Section sources**
- [README.oracle_fdw:740-780](file://README.oracle_fdw#L740-L780)
- [oracle_fdw.h:32-42](file://oracle_fdw.h#L32-L42)

### Timeout Parameters
This section documents what is actually present versus what is absent.

Implemented timeout interaction:
- PostgreSQL’s `statement_timeout` cancels the remote query. The Oracle session is interrupted and the remote statement is aborted.

Not implemented as FDW options:
- There is no `query_timeout` option.
- There is no `login_timeout` option.
- There is no `statement_timeout` option.
- No separate per-query or per-login timeout configuration is exposed through foreign server or foreign table options.

Implication:
- Application-level timeouts must be controlled through PostgreSQL settings such as `statement_timeout`, not through oracle_fdw-specific timeout parameters.

**Section sources**
- [README.oracle_fdw:700-740](file://README.oracle_fdw#L700-L740)

### SSL/TLS Configuration
No SSL/TLS, certificate validation, cipher suite, or mutual authentication options are defined by this FDW.

Security-related facts visible in the codebase:
- The FDW stores Oracle credentials in user mapping options unless external authentication is used.
- The `oracle_diag()` function exposes selected Oracle environment variables only to superusers.
- There is no FDW-level TLS configuration syntax.

Operational guidance derived from the code and documentation:
- Secure connectivity depends on the Oracle client configuration, not on oracle_fdw options.
- If TLS is required, configure it at the Oracle client or network layer outside oracle_fdw.

**Section sources**
- [README.oracle_fdw:200-240](file://README.oracle_fdw#L200-L240)
- [README.oracle_fdw:640-660](file://README.oracle_fdw#L640-L660)

### Internationalization and Locale Configuration
The primary internationalization mechanism is `NLS_LANG`.

Details:
- `nls_lang` is a foreign data wrapper option.
- It sets the Oracle `NLS_LANG` environment variable.
- Format is `language_territory.charset`, for example `AMERICAN_AMERICA.AL32UTF8`.
- It should match the database encoding.
- When not set, oracle_fdw attempts to infer a suitable value and warns if it cannot do so safely.

Locale configuration beyond `NLS_LANG`:
- The FDW does not parse or validate individual locale components.
- The code does not expose a separate locale or language parameter.
- Oracle session time zone handling is separate from `NLS_LANG`; use `set_timezone` when translating `TIMESTAMP WITH LOCAL TIME ZONE`.

```mermaid
flowchart TD
    Start["NLS configuration"] --> WrapperLevel["Set nls_lang on foreign data wrapper"]
    WrapperLevel --> Session["Applied to Oracle session"]
    Session --> Encoding["Controls character set and locale conversion"]
    Encoding --> MatchDb{"Matches database encoding?"}
    MatchDb -->|Yes| Stable["Stable text conversion"]
    MatchDb -->|No| CorruptionRisk["Possible character corruption or conversion errors"]
```

**Diagram sources**
- [README.oracle_fdw:532-550](file://README.oracle_fdw#L532-L550)
- [oracle_fdw.c:5908-6022](file://oracle_fdw.c#L5908-L6022)

**Section sources**
- [README.oracle_fdw:532-550](file://README.oracle_fdw#L532-L550)
- [oracle_fdw.c:5908-6022](file://oracle_fdw.c#L5908-L6022)

### Performance Tuning Parameters
Relevant tuning options in this codebase:

| Category | Option | Where | Effect |
|---|---|---|---|
| Fetch behavior | `prefetch` | Foreign table | Number of rows fetched per round trip. Range: 1–10240. |
| LOB behavior | `lob_prefetch` | Foreign table | Bytes prefetched for BLOB/CLOB/BFILE values. Range: 0–536870912. |
| Large text handling | `max_long` | Foreign table | Maximum buffer size for LONG/LONG RAW/XMLTYPE columns. Range: 1–1073741823. |
| Statistics collection | `sample_percent` | Foreign table | Block sampling percentage for ANALYZE. Range: 0.000001–100. |
| Character conversion | `nchar` | Foreign server | Enables Oracle-side conversion for NCHAR/NVARCHAR2 columns. |
| Time zone mapping | `set_timezone` | Foreign server | Maps PostgreSQL `timezone` to Oracle session time zone. |

Not implemented:
- There is no `prefetch_rows` option.
- There is no `array_size` option.
- Memory allocation limits are not exposed as tunable FDW options.

Practical guidance:
- Increase `prefetch` only when rows are small and memory permits.
- Tune `lob_prefetch` based on typical LOB sizes to reduce round trips.
- Keep `max_long` large enough to avoid truncation, but small enough to limit memory use.
- Avoid enabling `nchar` unless necessary, because it has a performance cost.

**Section sources**
- [README.oracle_fdw:660-885](file://README.oracle_fdw#L660-L885)
- [oracle_fdw.c:575-631](file://oracle_fdw.c#L575-L631)
- [oracle_fdw.c:2981-3031](file://oracle_fdw.c#L2981-L3031)

### Examples of Server Creation Statements
The following examples show how the documented options combine in practice. They illustrate structure and option placement rather than literal copy-paste content.

Minimal server with local connection:
- Create the extension.
- Create a foreign server with an empty `dbserver`.
- Create a user mapping with external authentication or explicit credentials.

Remote server with EZCONNECT-style connect string:
- Use `dbserver '//hostname:port/service_name'`.
- Provide `user` and `password` in the user mapping.
- Choose `isolation_level` based on consistency and concurrency requirements.

Server with internationalization and time zone handling:
- Set `nls_lang` on the foreign data wrapper.
- Enable `set_timezone` on the foreign server when translating `TIMESTAMP WITH LOCAL TIME ZONE`.
- Optionally enable `nchar` when dealing with NCHAR/NVARCHAR2 data that cannot be represented in the database character set.

Example references:
- Minimal setup and environment expectations are shown in the usage examples.
- A sample server definition appears in the SQL test script.
- The README documents the complete option set.

**Section sources**
- [doc/usage-examples.md:1-30](file://doc/usage-examples.md#L1-L30)
- [sql/oracle_fdw.sql:12-18](file://sql/oracle_fdw.sql#L12-L18)
- [README.oracle_fdw:532-885](file://README.oracle_fdw#L532-L885)

## Dependency Analysis
The option system has clear boundaries:

- Option names are declared centrally.
- Validation occurs before state is constructed.
- State fields are passed into connection and query preparation paths.
- Connection lifetime logic depends on transaction state.

```mermaid
graph LR
    OptNames["Option constants"] --> Validator["Option validator"]
    Validator --> StateBuilder["FDW state builder"]
    StateBuilder --> ConnSetup["Connection setup"]
    ConnSetup --> Session["Oracle session"]
    Session --> TxState["Transaction state tracking"]
    TxState --> ClosePolicy["Connection close policy"]
```

**Diagram sources**
- [oracle_fdw.c:186-208](file://oracle_fdw.c#L186-L208)
- [oracle_fdw.c:2872-3052](file://oracle_fdw.c#L2872-L3052)
- [oracle_fdw.h:32-42](file://oracle_fdw.h#L32-L42)

**Section sources**
- [oracle_fdw.c:186-208](file://oracle_fdw.c#L186-L208)
- [oracle_fdw.c:2872-3052](file://oracle_fdw.c#L2872-L3052)
- [oracle_fdw.h:32-42](file://oracle_fdw.h#L32-L42)

## Performance Considerations
- Prefer pushing down WHERE and ORDER BY clauses to Oracle where possible.
- Collect statistics with ANALYZE so PostgreSQL can choose appropriate join strategies.
- Tune `prefetch` carefully: higher values reduce round trips but increase PostgreSQL memory use.
- Tune `lob_prefetch` according to typical LOB sizes to avoid extra fetches.
- Avoid unnecessary `nchar` usage unless required for correct character conversion.
- Use `readonly` on foreign tables when modification is not needed.
- Remember that `oracle_query` materializes its full result before applying PostgreSQL `LIMIT`; restrict work remotely when necessary.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide

Common configuration issues:

1. **Invalid isolation level**
   - Cause: unsupported value for `isolation_level`.
   - Resolution: use `serializable`, `read_committed`, or `read_only`.

2. **NLS_LANG mismatch**
   - Cause: `nls_lang` does not match database encoding or cannot be guessed safely.
   - Resolution: set `nls_lang` explicitly on the foreign data wrapper or allow automatic detection and address warnings.

3. **Time zone errors**
   - Cause: `set_timezone` enabled with a PostgreSQL time zone that Oracle does not recognize.
   - Resolution: change PostgreSQL `timezone`, disable `set_timezone`, or configure an appropriate Oracle time zone environment variable.

4. **LONG column truncation**
   - Cause: `max_long` too small for actual LONG/LONG RAW/XMLTYPE data.
   - Resolution: increase `max_long`, keeping in mind memory usage.

5. **Prefetch out-of-memory errors**
   - Cause: `prefetch` too high for row width or available memory.
   - Resolution: lower `prefetch`.

6. **LOB performance problems**
   - Cause: `lob_prefetch` smaller than typical LOB size.
   - Resolution: increase `lob_prefetch`.

7. **Connection cannot be closed**
   - Cause: calling `oracle_close_connections()` while a remote transaction has modified data.
   - Resolution: commit or roll back the transaction before closing connections.

8. **Missing timeout options**
   - Cause: expecting oracle_fdw-specific timeout parameters.
   - Resolution: rely on PostgreSQL `statement_timeout`; there are no FDW options named `query_timeout`, `login_timeout`, or `statement_timeout`.

**Section sources**
- [oracle_fdw.c:7556-7571](file://oracle_fdw.c#L7556-L7571)
- [README.oracle_fdw:585-640](file://README.oracle_fdw#L585-L640)
- [README.oracle_fdw:660-885](file://README.oracle_fdw#L660-L885)
- [README.oracle_fdw:740-780](file://README.oracle_fdw#L740-L780)

## Conclusion
The Oracle FDW foreign server options focus on three areas:
- Connectivity through the Oracle client via `dbserver`.
- Transaction and character/time zone behavior through `isolation_level`, `nchar`, and `set_timezone`.
- Internationalization through the wrapper-level `nls_lang` option.

The extension caches connections per PostgreSQL session but does not expose connection pool controls such as `conn_max` or `conn_per_user`. It does not implement explicit timeout options like `query_timeout`, `login_timeout`, or `statement_timeout`, nor does it define SSL/TLS, cipher suite, or mutual authentication options. Performance tuning is centered on `prefetch`, `lob_prefetch`, `max_long`, and `sample_percent`.

For secure, pooled, or fine-grained timeout-controlled connections, configure those concerns at the Oracle client, operating system, or PostgreSQL layers rather than through oracle_fdw options.

[No sources needed since this section summarizes without analyzing specific files]