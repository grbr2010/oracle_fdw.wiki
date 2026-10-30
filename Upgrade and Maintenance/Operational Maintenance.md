# Operational Maintenance

<cite>
**Referenced Files in This Document**
- [README.oracle_fdw](file://README.oracle_fdw)
- [oracle_fdw.h](file://oracle_fdw.h)
- [oracle_fdw.c](file://oracle_fdw.c)
- [Makefile](file://Makefile)
- [doc/usage-examples.md](file://doc/usage-examples.md)
- [doc/upgrade-to-fork.md](file://doc/upgrade-to-fork.md)
- [CHANGELOG](file://CHANGELOG)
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
This document describes operational maintenance for Oracle FDW in production environments. It focuses on ongoing management rather than initial installation, covering:

- Connection pool monitoring and cleanup
- Memory usage optimization
- Performance tuning parameters
- Statistics collection using PostgreSQL tools and custom queries
- Security maintenance for user mappings, credentials, and permissions
- Dependency management for Oracle client libraries and PostgreSQL server updates
- Capacity planning for connection limits, memory allocation, and query performance thresholds
- Backup and recovery procedures for foreign table metadata and connection configuration
- Monitoring setup recommendations and alerting rules for Oracle connectivity issues

The guidance is grounded in the extension’s source code, documentation, build system, upgrade procedure, and changelog.

## Project Structure
Oracle FDW is a PostgreSQL extension composed of C source files, SQL upgrade scripts, a control file, tests, expected regression output, and documentation. The runtime behavior relevant to operations comes from:

- `oracle_fdw.c`: main extension logic, options, connection lifecycle, FDW callbacks, and diagnostic functions
- `oracle_fdw.h`: shared data structures for sessions, servers, environment entries, dynamic query state, and column/table descriptions
- `Makefile`: Oracle client discovery, include/library paths, and shared library linkage
- `README.oracle_fdw`: documented options, security model, connection behavior, value limits, and usage patterns
- `doc/usage-examples.md`: supported PostgreSQL and Oracle versions, minimal setup, and examples for the forked functions
- `doc/upgrade-to-fork.md`: procedure for replacing an existing installation with the fork and handling privilege changes
- `CHANGELOG`: release notes including transaction tracking improvements, cursor leak fixes, NUL rejection, prefetch changes, and version requirements

```mermaid
graph TB
    PG["PostgreSQL Server"]
    EXT["oracle_fdw Extension<br/>C Library"]
    OCI["Oracle Client Library"]
    ORA["Oracle Database"]
    OPS["Operations Team"]

    OPS -->|Monitor and configure| PG
    PG -->|Load extension| EXT
    EXT -->|Use connect string, credentials| OCI
    OCI -->|Network calls| ORA
```

**Diagram sources**
- [README.oracle_fdw:532-885](file://README.oracle_fdw#L532-L885)
- [Makefile:1-42](file://Makefile#L1-L42)

**Section sources**
- [README.oracle_fdw:1-200](file://README.oracle_fdw#L1-L200)
- [oracle_fdw.h:1-200](file://oracle_fdw.h#L1-L200)
- [oracle_fdw.c:1-200](file://oracle_fdw.c#L1-L200)
- [Makefile:1-42](file://Makefile#L1-L42)
- [doc/usage-examples.md:1-40](file://doc/usage-examples.md#L1-L40)
- [doc/upgrade-to-fork.md:1-60](file://doc/upgrade-to-fork.md#L1-L60)
- [CHANGELOG:1-80](file://CHANGELOG#L1-L80)

## Core Components
The following components are central to operational maintenance:

- **Connection and session model**: Per-server and per-environment entries cache Oracle connections; sessions track transaction level, read-only status, and whether DML has occurred.
- **Diagnostic and connection-cleanup functions**: `oracle_diag` reports versions and environment variables; `oracle_close_connections` closes cached Oracle connections outside modifying transactions.
- **Option validation and defaults**: Options such as `prefetch`, `lob_prefetch`, `max_long`, `sample_percent`, `isolation_level`, `nls_lang`, `set_timezone`, `readonly`, and `strip_zeros` are validated and applied at wrapper, server, mapping, table, or column levels.
- **Transaction and cleanup hooks**: Transaction and subtransaction callbacks manage remote transaction boundaries; an exit hook handles backend shutdown and session termination.
- **Dynamic query interfaces**: `oracle_query`, `oracle_scalar`, `oracle_call`, and `oracle_exec` provide execution paths that affect resource usage, result materialization, and permission considerations.

```mermaid
classDiagram
    class EnvEntry {
        +string nls_lang
        +string timezone
        +serverList srvlist
    }

    class SrvEntry {
        +string connectstring
        +connectionList connlist
        +int[] server_version
    }

    class ConnEntry {
        +string user
        +OCIHandle svchp
        +OCIHandle userhp
        +statementList stmtlist
        +int xact_level
        +int readonly
        +int dml_in_transaction
        +ConnEntry next
    }

    class OracleSession {
        +EnvEntry envp
        +SrvEntry srvp
        +ConnEntry connp
        +OCIHandle stmthp
        +unsigned int last_batch
        +unsigned int fetched_rows
        +unsigned int current_row
    }

    EnvEntry "1" --> "*" SrvEntry : "owns"
    SrvEntry "1" --> "*" ConnEntry : "owns"
    OracleSession --> EnvEntry : "references"
    OracleSession --> SrvEntry : "references"
    OracleSession --> ConnEntry : "references"
```

**Diagram sources**
- [oracle_fdw.h:1-120](file://oracle_fdw.h#L1-L120)

**Section sources**
- [oracle_fdw.h:1-120](file://oracle_fdw.h#L1-L120)
- [oracle_fdw.c:306-408](file://oracle_fdw.c#L306-L408)
- [oracle_fdw.c:654-688](file://oracle_fdw.c#L654-L688)
- [oracle_fdw.c:6615-6625](file://oracle_fdw.c#L6615-L6625)
- [oracle_fdw.c:7077-7087](file://oracle_fdw.c#L7077-L7087)
- [oracle_fdw.c:7120-7145](file://oracle_fdw.c#L7120-L7145)

## Architecture Overview
At runtime, PostgreSQL loads the oracle_fdw extension. The extension caches Oracle connections per server and environment. When a foreign scan executes, it builds and prepares an Oracle statement, fetches rows with a configured prefetch size, converts values into PostgreSQL types, and participates in local transaction semantics through dedicated callbacks. Diagnostic functions expose internal state and help operators verify versions and environment settings.

```mermaid
sequenceDiagram
    participant Ops as "Operations Team"
    participant PG as "PostgreSQL Backend"
    participant FDW as "oracle_fdw"
    participant OCI as "Oracle Client"
    participant DB as "Oracle Database"

    Ops->>PG: Configure foreign server and user mapping
    PG->>FDW: Load extension and validate options
    FDW->>OCI: Establish cached connection
    PG->>FDW: Execute foreign scan or dynamic function
    FDW->>OCI: Prepare statement and bind parameters
    OCI->>DB: Send query or PL/SQL call
    DB-->>OCI: Return rows or scalar result
    OCI-->>FDW: Deliver values and indicators
    FDW-->>PG: Convert and return results
    Ops->>PG: Call oracle_close_connections()
    PG->>FDW: Close cached connections if no DML
    FDW->>OCI: Release handles
```

**Diagram sources**
- [README.oracle_fdw:532-885](file://README.oracle_fdw#L532-L885)
- [oracle_fdw.c:2446-2459](file://oracle_fdw.c#L2446-L2459)
- [oracle_fdw.c:2574-2632](file://oracle_fdw.c#L2574-L2632)
- [oracle_fdw.c:654-688](file://oracle_fdw.c#L654-L688)

## Detailed Component Analysis

### Connection Pool Monitoring and Cleanup
Oracle FDW caches Oracle connections because creating an Oracle session per query is expensive. Connections are automatically closed when the PostgreSQL session ends. Operators can explicitly close all cached Oracle connections in the current session using `oracle_close_connections()`. This operation fails if any open transaction has modified Oracle data, because the state is tracked per connection.

Operational tasks:

- Schedule periodic `oracle_close_connections()` calls during quiet periods for long-running sessions that do not constantly access foreign tables.
- Monitor active sessions and transactions before invoking cleanup.
- Verify that no remote transaction holds uncommitted DML by checking transaction state and avoiding cleanup inside a modifying transaction.
- Use `oracle_diag()` to inspect versions and environment variables, especially after restarts or configuration changes.

```mermaid
flowchart TD
    Start(["Start Maintenance Window"]) --> CheckTxn["Check for Active Remote Transactions"]
    CheckTxn --> HasDml{"Any DML in Progress?"}
    HasDml -->|Yes| Block["Block Connection Cleanup"]
    HasDml -->|No| CloseConns["Call oracle_close_connections()"]
    CloseConns --> Verify["Verify Connections Closed"]
    Verify --> End(["Resume Normal Operations"])
    Block --> Log["Log Warning and Retry Later"]
    Log --> End
```

**Diagram sources**
- [README.oracle_fdw:700-780](file://README.oracle_fdw#L700-L780)
- [oracle_fdw.c:654-688](file://oracle_fdw.c#L654-L688)
- [CHANGELOG:1-60](file://CHANGELOG#L1-L60)

**Section sources**
- [README.oracle_fdw:700-780](file://README.oracle_fdw#L700-L780)
- [oracle_fdw.c:654-688](file://oracle_fdw.c#L654-L688)
- [CHANGELOG:1-60](file://CHANGELOG#L1-L60)

### Memory Usage Optimization
Memory pressure arises from several sources:

- Result buffers for dynamic queries are limited to 4 MB per query. For wide columns, the implementation reduces the number of prefetched rows to keep memory bounded.
- Declared result columns wider than 16383 characters are rejected because Oracle reports lengths in a 16-bit variable.
- `max_long` controls buffer sizing for LONG, LONG RAW, and XMLTYPE columns; large values allocate substantial memory.
- `prefetch` increases rows fetched per round trip and can increase memory use.
- `lob_prefetch` controls bytes prefetched for BLOB, CLOB, and BFILE values.
- `nchar` enables more expensive character conversion and may have performance impact.

Recommended actions:

- Keep `prefetch` conservative unless working with very narrow rows; default is 50, maximum is 10240.
- Tune `lob_prefetch` based on typical LOB sizes; larger values reduce round trips but increase memory.
- Avoid declaring excessively wide result columns; convert on the Oracle side where needed.
- Set `max_long` only as high as necessary for your longest LONG/LONG RAW/XMLTYPE value.
- Enable `nchar` only when required by NCHAR/NVARCHAR2 content.
- Prefer `oracle_scalar` for single-value lookups to avoid full result materialization.
- Use remote row restrictions (`ROWNUM`, `FETCH FIRST ... ROWS ONLY`, or `WHERE`) when using `oracle_query` to reduce remote work.

**Section sources**
- [README.oracle_fdw:780-885](file://README.oracle_fdw#L780-L885)
- [README.oracle_fdw:201-532](file://README.oracle_fdw#L201-L532)
- [oracle_fdw.c:200-270](file://oracle_fdw.c#L200-L270)
- [oracle_fdw.c:574-631](file://oracle_fdw.c#L574-L631)
- [CHANGELOG:1-60](file://CHANGELOG#L1-L60)

### Performance Tuning Parameters
Key tunables and their operational implications:

| Parameter | Scope | Default | Operational Guidance |
|---|---:|---:|---|
| `prefetch` | Foreign table | 50 | Increase cautiously; higher values improve throughput for small rows but raise memory risk. Maximum is 10240. |
| `lob_prefetch` | Foreign table | 1048576 | Increase if typical LOBs exceed this size; monitor memory growth. |
| `max_long` | Foreign table | 32767 | Set only as high as required; large values allocate significant memory. |
| `sample_percent` | Foreign table | 100 | Reduce for ANALYZE speed on very large tables; must be between 0.000001 and 100. |
| `isolation_level` | Foreign server | serializable | Use `read_committed` only if you accept potential inconsistencies due to repeated scans; `serializable` or `read_only` guarantees read stability. |
| `nls_lang` | Foreign data wrapper | automatic | Set explicitly only if automatic detection cannot determine correct encoding. |
| `set_timezone` | Foreign server | off | Enable when converting TIMESTAMP WITH LOCAL TIME ZONE to timestamp without time zone; requires compatible Oracle time zones. |
| `nchar` | Foreign server | off | Enable only for non-ASCII NCHAR/NVARCHAR2 content; expect performance impact. |
| `readonly` | Foreign table | false | Disable modifications for safety when UPDATE/DELETE is not needed. |
| `strip_zeros` | Column | false | Enable only for text columns containing ASCII zeros that must be removed. |

These values are validated in the option validator and used during plan construction and execution.

**Section sources**
- [README.oracle_fdw:532-885](file://README.oracle_fdw#L532-L885)
- [oracle_fdw.c:200-270](file://oracle_fdw.c#L200-L270)
- [oracle_fdw.c:540-631](file://oracle_fdw.c#L540-L631)
- [oracle_fdw.c:2903-3031](file://oracle_fdw.c#L2903-L3031)

### Statistics Collection Procedures
Oracle FDW integrates with PostgreSQL’s statistics and analysis workflow:

- Use standard `ANALYZE` on foreign tables. The extension samples Oracle blocks according to `sample_percent`.
- Ensure table statistics are collected before relying on join pushdown decisions.
- EXPLAIN VERBOSE shows the Oracle query and helps confirm WHERE and ORDER BY pushdown behavior.
- For dynamic query functions, consider remote row limits to reduce network and conversion overhead.

Recommended procedures:

1. Run `ANALYZE` regularly on foreign tables with representative workloads.
2. Reduce `sample_percent` temporarily for very large tables if ANALYZE is too slow.
3. Review EXPLAIN plans to verify predicate pushdown and join strategy.
4. Avoid unnecessary wide result columns in dynamic queries to reduce conversion and materialization costs.

**Section sources**
- [README.oracle_fdw:885-1000](file://README.oracle_fdw#L885-L1000)
- [README.oracle_fdw:201-532](file://README.oracle_fdw#L201-L532)
- [oracle_fdw.c:320-408](file://oracle_fdw.c#L320-L408)

### Security Maintenance
Security is important because the extension executes SQL on Oracle using the credentials defined in the user mapping:

- `oracle_execute`, `oracle_query`, `oracle_scalar`, `oracle_call`, and `oracle_exec` are revoked from `PUBLIC` upon extension creation or upgrade.
- Grant `EXECUTE` explicitly to roles that need these functions.
- Audit which roles can call these functions and ensure least privilege.
- For external authentication, set the Oracle user mapping with an empty user field and use an external password store.
- Track privileges before upgrading to the fork, because the upgrade revokes `EXECUTE` from `PUBLIC`.

Recommended audits:

- Query function privileges and role memberships for each database using oracle_fdw.
- Maintain a registry of roles granted EXECUTE on the five functions.
- Rotate Oracle credentials by updating user mappings and validating connectivity.
- Restrict foreign table access to schemas and tables that application roles require.

**Section sources**
- [README.oracle_fdw:201-300](file://README.oracle_fdw#L201-L300)
- [doc/usage-examples.md:1-40](file://doc/usage-examples.md#L1-L40)
- [doc/upgrade-to-fork.md:1-60](file://doc/upgrade-to-fork.md#L1-L60)

### Dependency Management for Oracle Client Libraries
The build system locates Oracle Instant Client and regular client installations:

- Include directories are searched under `/usr/include/oracle/*/client64` and `/usr/include/oracle/*/client`.
- Library directories are searched under `/usr/lib/oracle/*/client64/lib` and `/usr/lib/oracle/*/client/lib`.
- The Makefile constructs include flags and link flags from `ORACLE_HOME` and discovered paths.
- On non-Windows systems, the shared library name is `clntsh`; on Windows and Cygwin, it is `oci`.
- The fork’s usage examples indicate support for Oracle Instant Client 19.30 and Oracle AI Database 23.26 with corresponding clients.

Maintenance tasks:

- Pin and audit the Oracle client version used by the running server.
- Validate that `ldd` on the installed `oracle_fdw.so` links against the expected client library.
- Update Oracle client libraries consistently with PostgreSQL server updates and extension rebuilds.
- Follow the upgrade procedure when switching from the upstream repository to the fork.

**Section sources**
- [Makefile:1-42](file://Makefile#L1-L42)
- [doc/usage-examples.md:1-20](file://doc/usage-examples.md#L1-L20)
- [doc/upgrade-to-fork.md:60-120](file://doc/upgrade-to-fork.md#L60-L120)

### PostgreSQL Server Updates
Version requirements and compatibility matter:

- The fork requires PostgreSQL 15 or better.
- The changelog warns that certain releases fail to build with specific minor releases below 13.10, 14.7, and 15.2.
- The server should be kept updated; binaries built with later minor releases may not load with older PostgreSQL binaries.

Maintenance tasks:

- Align PostgreSQL server minor versions with tested combinations.
- Rebuild the extension after PostgreSQL upgrades.
- Test extension loading and basic foreign table queries after every server update.

**Section sources**
- [CHANGELOG:1-60](file://CHANGELOG#L1-L60)
- [CHANGELOG:60-120](file://CHANGELOG#L60-L120)

## Dependency Analysis
The extension depends on PostgreSQL internals and the Oracle client:

- PostgreSQL headers and APIs are included conditionally across multiple versions.
- Oracle headers and OCI types are encapsulated in `oracle_fdw.h`, while main logic resides in `oracle_fdw.c`.
- The build system bridges both dependencies via include and link flags.
- Upgrade scripts define extension version transitions and privilege changes.

```mermaid
graph TB
    PGAPI["PostgreSQL API"]
    ORAHEAD["Oracle Headers"]
    ORALIB["Oracle Client Library"]
    FWD["oracle_fdw.c"]
    HDR["oracle_fdw.h"]
    MK["Makefile"]
    SQLUP["Upgrade Scripts"]

    FWD --> PGAPI
    FWD --> HDR
    HDR --> ORAHEAD
    MK --> ORALIB
    MK --> FWD
    SQLUP --> FWD
```

**Diagram sources**
- [oracle_fdw.c:1-120](file://oracle_fdw.c#L1-L120)
- [oracle_fdw.h:1-60](file://oracle_fdw.h#L1-L60)
- [Makefile:1-42](file://Makefile#L1-L42)

**Section sources**
- [oracle_fdw.c:1-120](file://oracle_fdw.c#L1-L120)
- [oracle_fdw.h:1-60](file://oracle_fdw.h#L1-L60)
- [Makefile:1-42](file://Makefile#L1-L42)

## Performance Considerations
Production performance depends on careful balancing of network round trips, memory use, and remote work:

- Prefer push-down of WHERE and ORDER BY conditions; review EXPLAIN output.
- Use remote row limiting for `oracle_query` to reduce transferred rows.
- Tune `prefetch` and `lob_prefetch` according to workload characteristics.
- Avoid excessive `max_long` values.
- Use `oracle_scalar` for single-value operations instead of materializing sets.
- Collect statistics regularly so the planner chooses appropriate join strategies.
- Be cautious with `isolation_level = read_committed`; it avoids some serialization errors but can allow inconsistencies if the foreign scan runs more than once.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common operational issues and responses:

| Symptom | Likely Cause | Recommended Action |
|---|---|---|
| `oracle_close_connections()` fails | Active remote transaction with DML | Commit or roll back the transaction; retry cleanup outside the modifying transaction. |
| Out-of-memory errors during scans | Excessive `prefetch`, wide result columns, or large LOBs | Reduce `prefetch`, limit remote rows, lower `lob_prefetch`, avoid overly wide declared columns. |
| Truncated LONG/LONG RAW/XMLTYPE values | `max_long` too low | Increase `max_long` carefully and monitor memory. |
| Errors reading values with embedded NUL bytes | Data contains NUL bytes incompatible with PostgreSQL text | Clean data on the Oracle side or remove NUL bytes before transfer. |
| Timezone conversion errors | `set_timezone` enabled but Oracle does not recognize PostgreSQL timezone | Use a supported Oracle timezone or disable `set_timezone` and configure `ORA_SDTZ`. |
| Privilege errors after upgrade | Fork upgrade revokes `EXECUTE` from `PUBLIC` | Restore explicit grants for required roles. |
| Cursor exhaustion or leaks | Older bugs fixed in recent releases | Update to a release that includes cursor leak fixes and transaction tracking improvements. |

**Section sources**
- [README.oracle_fdw:201-532](file://README.oracle_fdw#L201-L532)
- [README.oracle_fdw:532-885](file://README.oracle_fdw#L532-L885)
- [CHANGELOG:1-120](file://CHANGELOG#L1-L120)
- [doc/upgrade-to-fork.md:1-60](file://doc/upgrade-to-fork.md#L1-L60)

## Conclusion
Maintaining Oracle FDW in production requires disciplined attention to connection lifecycle, memory limits, performance parameters, security permissions, dependency versions, and capacity planning. Use the extension’s diagnostic functions, EXPLAIN output, and regular statistics collection to guide tuning. Apply least-privilege principles to the four new dynamic functions, keep Oracle client and PostgreSQL versions aligned, and follow the documented upgrade procedure when moving to the fork. Proactive monitoring and scheduled maintenance windows reduce the risk of connection leaks, memory pressure, and inconsistent query behavior.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### A. Routine Maintenance Checklist
- Monitor active sessions and remote transactions before calling `oracle_close_connections()`.
- Review EXPLAIN plans for missing pushdowns and unexpected joins.
- Validate `prefetch`, `lob_prefetch`, and `max_long` against workload profiles.
- Confirm that `oracle_query` statements include remote row limits where appropriate.
- Audit function privileges for `oracle_execute`, `oracle_query`, `oracle_scalar`, `oracle_call`, and `oracle_exec`.
- Verify Oracle client linkage and version consistency.
- Keep PostgreSQL and Oracle versions within tested combinations.
- Back up foreign table metadata, foreign server definitions, and user mappings.

**Section sources**
- [README.oracle_fdw:201-885](file://README.oracle_fdw#L201-L885)
- [doc/upgrade-to-fork.md:1-120](file://doc/upgrade-to-fork.md#L1-L120)

### B. Capacity Planning Guidelines
- Connection limits: Estimate concurrent PostgreSQL backends, average foreign table scans per backend, and Oracle session limits. Schedule cleanup during idle periods.
- Memory allocation: Bound total memory by controlling `prefetch`, `lob_prefetch`, `max_long`, and result column widths.
- Query performance thresholds: Define acceptable latency for foreign scans, remote round-trip counts, and result sizes. Alert on regressions in EXPLAIN output and execution times.
- Network bandwidth: Account for LOB transfers and large result sets; prefer remote filtering and scalar lookups where possible.

[No sources needed since this section provides general guidance]

### C. Backup and Recovery Procedures
- Back up foreign data wrapper definitions, foreign server options, user mapping configurations, and foreign table definitions.
- Preserve function privileges before upgrading to the fork.
- Keep a copy of the installed `oracle_fdw.so` and extension control files for rollback.
- After server restart or configuration change, verify connectivity with `oracle_diag()` and simple foreign table queries.
- If credential rotation occurs, update user mappings and test connectivity before resuming batch workloads.

**Section sources**
- [README.oracle_fdw:201-300](file://README.oracle_fdw#L201-L300)
- [doc/upgrade-to-fork.md:60-120](file://doc/upgrade-to-fork.md#L60-L120)

### D. Monitoring and Alerting Recommendations
- Track PostgreSQL backend count and active transactions involving foreign tables.
- Alert on prolonged Oracle connectivity failures or repeated connection establishment errors.
- Monitor memory usage spikes correlated with large LOB reads or high `prefetch` values.
- Alert on function privilege changes for the five dynamic functions.
- Use EXPLAIN output trends to detect degradation in predicate pushdown or join strategy.
- Integrate alerts with incident response procedures for Oracle client or server outages.

[No sources needed since this section provides general guidance]