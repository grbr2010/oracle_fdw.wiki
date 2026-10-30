# Upgrade and Maintenance

<cite>
**Referenced Files in This Document**   
- [oracle_fdw.control](file://oracle_fdw.control)
- [oracle_fdw--1.0--1.1.sql](file://oracle_fdw--1.0--1.1.sql)
- [oracle_fdw--1.1--1.2.sql](file://oracle_fdw--1.1--1.2.sql)
- [oracle_fdw--1.2--1.3.sql](file://oracle_fdw--1.2--1.3.sql)
- [oracle_fdw--1.2.sql](file://oracle_fdw--1.2.sql)
- [oracle_fdw--1.3.sql](file://oracle_fdw--1.3.sql)
- [README.oracle_fdw](file://README.oracle_fdw)
- [CHANGELOG](file://CHANGELOG)
- [doc/upgrade-to-fork.md](file://doc/upgrade-to-fork.md)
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
This document describes version management, upgrade procedures, and long-term maintenance for Oracle FDW with a focus on moving from extension versions 1.0 through 1.3. It explains how PostgreSQL’s standard extension upgrade mechanism is used, what changes between versions, which features are deprecated or revoked, and how to plan backups, pre-upgrade checks, rollback, and post-upgrade validation. It also covers operational maintenance such as connection cleanup, statistics collection, performance monitoring, compatibility guidance, troubleshooting, and production alerting strategies.

## Project Structure
The upgrade path from version 1.0 through 1.3 is implemented by:
- A control file declaring the default extension version.
- Version-specific SQL scripts that define all objects for the current version.
- Incremental upgrade scripts that transform an older extension state into the next version.

```mermaid
graph TB
    Control["oracle_fdw.control<br/>Default version 1.3"] --> V12["oracle_fdw--1.2.sql<br/>Base schema for 1.2"]
    Control --> V13["oracle_fdw--1.3.sql<br/>Full schema for 1.3"]
    V10to11["oracle_fdw--1.0--1.1.sql<br/>Adds oracle_diag"] --> V12
    V11to12["oracle_fdw--1.1--1.2.sql<br/>Adds oracle_execute"] --> V13
    V12to13["oracle_fdw--1.2--1.3.sql<br/>Adds query functions and revokes PUBLIC"] --> V13
```

**Diagram sources**
- [oracle_fdw.control:1-4](file://oracle_fdw.control#L1-L4)
- [oracle_fdw--1.2.sql:1-41](file://oracle_fdw--1.2.sql#L1-L41)
- [oracle_fdw--1.3.sql:1-81](file://oracle_fdw--1.3.sql#L1-L81)
- [oracle_fdw--1.0--1.1.sql:1-6](file://oracle_fdw--1.0--1.1.sql#L1-L6)
- [oracle_fdw--1.1--1.2.sql:1-6](file://oracle_fdw--1.1--1.2.sql#L1-L6)
- [oracle_fdw--1.2--1.3.sql:1-39](file://oracle_fdw--1.2--1.3.sql#L1-L39)

**Section sources**
- [oracle_fdw.control:1-4](file://oracle_fdw.control#L1-L4)
- [oracle_fdw--1.2.sql:1-41](file://oracle_fdw--1.2.sql#L1-L41)
- [oracle_fdw--1.3.sql:1-81](file://oracle_fdw--1.3.sql#L1-L81)
- [oracle_fdw--1.0--1.1.sql:1-6](file://oracle_fdw--1.0--1.1.sql#L1-L6)
- [oracle_fdw--1.1--1.2.sql:1-6](file://oracle_fdw--1.1--1.2.sql#L1-L6)
- [oracle_fdw--1.2--1.3.sql:1-39](file://oracle_fdw--1.2--1.3.sql#L1-L39)

## Core Components
The extension defines:
- Foreign data wrapper `oracle_fdw`.
- Handler and validator functions.
- Connection lifecycle utilities such as `oracle_close_connections()`.
- Diagnostic function `oracle_diag(name DEFAULT NULL)`.
- Arbitrary statement execution function `oracle_execute(server name, statement text)`.
- Query execution functions introduced in 1.3: `oracle_query`, `oracle_scalar`, `oracle_call`, and `oracle_exec`.

These components evolve across versions:
- Version 1.0 adds `oracle_diag`.
- Version 1.1 adds `oracle_execute`.
- Version 1.2 establishes the base set of objects.
- Version 1.3 adds the four new remote-execution functions and restricts their default privileges.

**Section sources**
- [oracle_fdw--1.0--1.1.sql:1-6](file://oracle_fdw--1.0--1.1.sql#L1-L6)
- [oracle_fdw--1.1--1.2.sql:1-6](file://oracle_fdw--1.1--1.2.sql#L1-L6)
- [oracle_fdw--1.2.sql:1-41](file://oracle_fdw--1.2.sql#L1-L41)
- [oracle_fdw--1.3.sql:1-81](file://oracle_fdw--1.3.sql#L1-L81)

## Architecture Overview
Oracle FDW integrates with PostgreSQL as an extension and connects to Oracle through the Oracle client library. The extension’s shared library implements the handler, validator, diagnostic functions, and the new query execution functions. PostgreSQL loads the library per backend process; therefore, shared-library updates require a server restart.

```mermaid
graph TB
    PGClient["PostgreSQL Client"] --> PGServer["PostgreSQL Server"]
    PGServer --> Extension["oracle_fdw Extension<br/>C Library + SQL Objects"]
    Extension --> OracleClient["Oracle Client Library"]
    OracleClient --> OracleDB["Oracle Database"]
```

**Diagram sources**
- [README.oracle_fdw:120-180](file://README.oracle_fdw#L120-L180)
- [README.oracle_fdw:1033-1069](file://README.oracle_fdw#L1033-L1069)
- [doc/upgrade-to-fork.md:1-40](file://doc/upgrade-to-fork.md#L1-L40)

**Section sources**
- [README.oracle_fdw:120-180](file://README.oracle_fdw#L120-L180)
- [README.oracle_fdw:1033-1069](file://README.oracle_fdw#L1033-L1069)
- [doc/upgrade-to-fork.md:1-40](file://doc/upgrade-to-fork.md#L1-L40)

## Detailed Component Analysis

### Version Management and Upgrade Path
The extension supports incremental upgrades using PostgreSQL’s standard mechanism:
- `ALTER EXTENSION ... UPDATE` follows the chain of transition scripts.
- For direct jumps, specify the target version when possible.
- The default installed version is 1.3.

Upgrade transitions relevant to versions 1.0 through 1.3:
- 1.0 to 1.1: Adds `oracle_diag`.
- 1.1 to 1.2: Adds `oracle_execute`.
- 1.2 to 1.3: Adds `oracle_query`, `oracle_scalar`, `oracle_call`, `oracle_exec`; revokes `EXECUTE` from `PUBLIC` on those functions and on `oracle_execute`.

```mermaid
flowchart TD
    Start(["Start"]) --> CheckVersion["Check current extension version"]
    CheckVersion -->|1.0| To11["Run upgrade 1.0 to 1.1"]
    CheckVersion -->|1.1| To12["Run upgrade 1.1 to 1.2"]
    CheckVersion -->|1.2| To13["Run upgrade 1.2 to 1.3"]
    CheckVersion -->|1.3| Done(["Already at 1.3"])
    To11 --> Next11{"Next version?"}
    Next11 -->|1.1| To12
    Next11 -->|1.2| To13
    To12 --> Next12{"Next version?"}
    Next12 -->|1.2| To13
    Next12 -->|1.3| Done
    To13 --> PostUpgrade["Run post-upgrade steps"]
    PostUpgrade --> Verify["Verify functions and privileges"]
    Verify --> End(["End"])
```

**Diagram sources**
- [oracle_fdw.control:1-4](file://oracle_fdw.control#L1-L4)
- [oracle_fdw--1.0--1.1.sql:1-6](file://oracle_fdw--1.0--1.1.sql#L1-L6)
- [oracle_fdw--1.1--1.2.sql:1-6](file://oracle_fdw--1.1--1.2.sql#L1-L6)
- [oracle_fdw--1.2--1.3.sql:1-39](file://oracle_fdw--1.2--1.3.sql#L1-L39)

**Section sources**
- [oracle_fdw.control:1-4](file://oracle_fdw.control#L1-L4)
- [oracle_fdw--1.0--1.1.sql:1-6](file://oracle_fdw--1.0--1.1.sql#L1-L6)
- [oracle_fdw--1.1--1.2.sql:1-6](file://oracle_fdw--1.1--1.2.sql#L1-L6)
- [oracle_fdw--1.2--1.3.sql:1-39](file://oracle_fdw--1.2--1.3.sql#L1-L39)

### Breaking Changes and Deprecated Features
- Privilege change in version 1.3: Functions that execute arbitrary SQL on Oracle are no longer available to `PUBLIC`. This includes the newly added functions and `oracle_execute`. Existing callers must be explicitly granted `EXECUTE`.
- The fork documentation identifies this as a breaking security change compared with earlier installation behavior where `oracle_execute` had default privileges.

Operational impact:
- Applications calling `oracle_execute`, `oracle_query`, `oracle_scalar`, `oracle_call`, or `oracle_exec` without explicit grants will fail after upgrade.
- Roles relying on default public access must be re-granted explicitly.

**Section sources**
- [oracle_fdw--1.2--1.3.sql:27-39](file://oracle_fdw--1.2--1.3.sql#L27-L39)
- [doc/upgrade-to-fork.md:20-35](file://doc/upgrade-to-fork.md#L20-L35)
- [README.oracle_fdw:200-220](file://README.oracle_fdw#L200-L220)

### Migration Steps for Each Upgrade

#### Upgrade from 1.0 to 1.1
- Purpose: Add `oracle_diag` so administrators can inspect extension, PostgreSQL, Oracle client, and Oracle server information.
- Migration actions:
  - Run the transition script or let PostgreSQL follow the update chain.
  - No privilege changes are introduced by this transition.
  - Validate that `oracle_diag` exists and returns expected diagnostics.

**Section sources**
- [oracle_fdw--1.0--1.1.sql:1-6](file://oracle_fdw--1.0--1.1.sql#L1-L6)
- [README.oracle_fdw:135-145](file://README.oracle_fdw#L135-L145)

#### Upgrade from 1.1 to 1.2
- Purpose: Add `oracle_execute` for running result-less statements on Oracle.
- Migration actions:
  - Run the transition script or allow automatic chaining.
  - Be aware that `oracle_execute` executes arbitrary SQL and may affect transaction semantics because Oracle DDL issues implicit commits.
  - Confirm that only trusted roles have been granted `EXECUTE` if you want to limit access beyond default privileges.

**Section sources**
- [oracle_fdw--1.1--1.2.sql:1-6](file://oracle_fdw--1.1--1.2.sql#L1-L6)
- [README.oracle_fdw:150-175](file://README.oracle_fdw#L150-L175)

#### Upgrade from 1.2 to 1.3
- Purpose: Introduce remote query and PL/SQL execution capabilities and tighten security by revoking default public access.
- Migration actions:
  - Update the extension to version 1.3.
  - Audit existing callers of `oracle_execute`, `oracle_query`, `oracle_scalar`, `oracle_call`, and `oracle_exec`.
  - Re-grant `EXECUTE` to required roles explicitly.
  - Review application code to use the appropriate function:
    - `oracle_query` for returning sets of rows.
    - `oracle_scalar` for single values.
    - `oracle_call` for remote functions that modify data.
    - `oracle_exec` for anonymous PL/SQL blocks that return results.
    - `oracle_execute` for result-less statements.
  - Test authorization failures before and after granting explicit privileges.

```mermaid
sequenceDiagram
    participant Admin as "Database Administrator"
    participant PG as "PostgreSQL"
    participant Ext as "oracle_fdw Extension"
    participant App as "Application Role"

    Admin->>PG: ALTER EXTENSION oracle_fdw UPDATE TO '1.3'
    PG->>Ext: Apply 1.2 to 1.3 transition
    Ext-->>PG: Create new functions and revoke PUBLIC EXECUTE
    App->>PG: Call oracle_* function
    PG-->>App: Permission denied (if not explicitly granted)
    Admin->>PG: GRANT EXECUTE ON FUNCTION ... TO role
    App->>PG: Call oracle_* function again
    PG-->>App: Success
```

**Diagram sources**
- [oracle_fdw--1.2--1.3.sql:1-39](file://oracle_fdw--1.2--1.3.sql#L1-L39)
- [doc/upgrade-to-fork.md:1-40](file://doc/upgrade-to-fork.md#L1-L40)

**Section sources**
- [oracle_fdw--1.2--1.3.sql:1-39](file://oracle_fdw--1.2--1.3.sql#L1-L39)
- [doc/upgrade-to-fork.md:1-40](file://doc/upgrade-to-fork.md#L1-L40)
- [README.oracle_fdw:180-220](file://README.oracle_fdw#L180-L220)

### Pre-Upgrade Checks
Before upgrading from any version below 1.3:
- Record the current extension version using the extension system catalog and `oracle_diag`.
- Identify every database containing the extension.
- Inspect current privileges on extension functions, especially `oracle_execute` and the functions added in 1.3.
- Back up the shared library before installing the new build.
- Verify Oracle client configuration and library linkage.
- Review application code for calls to extension functions and determine whether explicit grants are needed after the upgrade.

Recommended checklist:
- List databases with `CREATE EXTENSION oracle_fdw`.
- Query `pg_proc` for function owners and privileges.
- Save the output of `oracle_diag` without arguments.
- Capture the current Oracle client library path and version.
- Review recent errors related to permissions, cursor limits, LOB handling, or transaction behavior.

**Section sources**
- [README.oracle_fdw:135-145](file://README.oracle_fdw#L135-L145)
- [README.oracle_fdw:1052-1069](file://README.oracle_fdw#L1052-L1069)
- [doc/upgrade-to-fork.md:40-120](file://doc/upgrade-to-fork.md#L40-L120)

### Backup Procedures
Two kinds of backup are important during extension upgrades:

1. **Library backup**: Keep a copy of the installed shared library before replacing it with the forked or newer build. This enables fast rollback if the new binary fails to load or behaves incorrectly.
2. **Privilege backup**: Because the 1.3 upgrade revokes default `EXECUTE` on sensitive functions, capture function ACLs before the upgrade. Store them in a controlled table so they can be restored later.

Backups should include:
- The original `oracle_fdw.so` or equivalent platform binary.
- Function privilege snapshots for all extension functions.
- Application connection strings, foreign servers, user mappings, and foreign tables.
- Any custom roles or policies that rely on extension functions.

**Section sources**
- [doc/upgrade-to-fork.md:40-120](file://doc/upgrade-to-fork.md#L40-L120)

### Rollback Strategy
If an upgrade fails or introduces regressions:
1. Stop workloads that call extension functions.
2. Restart PostgreSQL if the failure involves loading the new shared library.
3. Restore the backed-up shared library to its original location.
4. If the SQL upgrade partially applied, consider restoring the affected database from a logical backup taken before the upgrade.
5. If only privileges changed, restore the saved ACL snapshot.
6. Rebuild and reinstall the previous version if necessary.
7. Verify functionality using `oracle_diag`, simple foreign table reads, and controlled test calls to extension functions.

Important constraints:
- Shared library replacement requires a server restart.
- Extension updates are per-database.
- Oracle-side state such as open cursors or transactions may need separate recovery depending on the error encountered.

**Section sources**
- [doc/upgrade-to-fork.md:120-200](file://doc/upgrade-to-fork.md#L120-L200)
- [README.oracle_fdw:1033-1069](file://README.oracle_fdw#L1033-L1069)

### Post-Upgrade Validation
After upgrading to 1.3:
- Confirm the extension reports version 1.3.
- Confirm `oracle_diag` returns expected extension and runtime information.
- Verify that required application roles have explicit `EXECUTE` grants.
- Test representative queries against Oracle foreign tables.
- Test each new function family according to its intended use case.
- Monitor Oracle session and cursor usage under realistic workloads.

**Section sources**
- [oracle_fdw--1.3.sql:1-81](file://oracle_fdw--1.3.sql#L1-L81)
- [README.oracle_fdw:135-145](file://README.oracle_fdw#L135-L145)

### Operational Maintenance

#### Connection Pool Cleanup
Oracle connections are managed by the extension per session. Use `oracle_close_connections()` to close open Oracle connections in the current session. This is useful for:
- Long-running administrative sessions.
- Testing and debugging.
- Cleaning up after failed operations that may leave connections open.

```mermaid
flowchart TD
    Start(["Administrative Session"]) --> Work["Run maintenance or diagnostic tasks"]
    Work --> CloseConns["Call oracle_close_connections()"]
    CloseConns --> Verify["Verify no unexpected open Oracle sessions"]
    Verify --> End(["Session ends cleanly"])
```

**Diagram sources**
- [oracle_fdw--1.2.sql:13-22](file://oracle_fdw--1.2.sql#L13-L22)
- [oracle_fdw--1.3.sql:13-22](file://oracle_fdw--1.3.sql#L13-L22)

**Section sources**
- [oracle_fdw--1.2.sql:13-22](file://oracle_fdw--1.2.sql#L13-L22)
- [oracle_fdw--1.3.sql:13-22](file://oracle_fdw--1.3.sql#L13-L22)
- [README.oracle_fdw:150-165](file://README.oracle_fdw#L150-L165)

#### Statistics Collection
For reliable query planning over Oracle foreign tables:
- Run `ANALYZE` on foreign tables after significant data changes.
- Be aware that certain large LOB scenarios have historically caused Oracle-side errors during analysis; monitor for ORA errors and adjust workloads accordingly.
- Use EXPLAIN and EXPLAIN ANALYZE to validate pushdown behavior and cost estimates.

**Section sources**
- [CHANGELOG:25-35](file://CHANGELOG#L25-L35)
- [README.oracle_fdw:330-360](file://README.oracle_fdw#L330-L360)

#### Performance Monitoring
Key areas to monitor:
- Remote cursor usage and Oracle session counts.
- Large LOB transfers and memory pressure.
- Bind parameter handling and query complexity.
- Transaction boundaries and savepoint rollbacks involving Oracle calls.
- Errors indicating truncated values, unsupported types, or statement classification failures.

Relevant changelog themes include:
- Cursor leaks fixed in multiple functions.
- Result buffer size limits and truncation reporting.
- Statement type validation and bind placeholder checks.
- Per-connection tracking of modification flags.
- Improvements to auto_explain support.

**Section sources**
- [CHANGELOG:1-120](file://CHANGELOG#L1-L120)

### Compatibility Matrix
The repository indicates the following compatibility requirements for the current forked release context:

| Requirement | Supported Value or Guidance |
|---|---|
| PostgreSQL minimum version | 15 or better |
| PostgreSQL end-of-life reference | PostgreSQL 14 support ended in November 2026 |
| Oracle client minimum version | 11.2 or better |
| Regression-tested Oracle clients | 19 and 23 |
| Regression-tested Oracle servers | 18, 21, and 23 |
| Binary compatibility note | Binaries compiled with Oracle Client 11 can be used with later client versions |
| Fork branch feature set | Includes `oracle_query`, `oracle_scalar`, `oracle_call`, and `oracle_exec` |

Note: The matrix reflects the documented requirements and testing notes rather than a formal per-extension-version compatibility table. Version 1.3 is the default extension version in this repository.

**Section sources**
- [README.oracle_fdw:1033-1069](file://README.oracle_fdw#L1033-L1069)
- [CHANGELOG:1-20](file://CHANGELOG#L1-L20)
- [oracle_fdw.control:1-4](file://oracle_fdw.control#L1-L4)

## Dependency Analysis
The extension depends on:
- PostgreSQL extension infrastructure for handlers, validators, and SQL object creation.
- The Oracle client library for network connectivity and protocol handling.
- The operating system loader for shared library resolution.

```mermaid
graph LR
    PG["PostgreSQL Extension Framework"] --> OFDW["oracle_fdw C Library"]
    OS["Operating System Loader"] --> OFDW
    OFDW --> OCI["Oracle Client Library"]
    OCI --> ORA["Oracle Database"]
```

**Diagram sources**
- [README.oracle_fdw:1033-1069](file://README.oracle_fdw#L1033-L1069)
- [doc/upgrade-to-fork.md:100-160](file://doc/upgrade-to-fork.md#L100-L160)

**Section sources**
- [README.oracle_fdw:1033-1069](file://README.oracle_fdw#L1033-L1069)
- [doc/upgrade-to-fork.md:100-160](file://doc/upgrade-to-fork.md#L100-L160)

## Performance Considerations
- Prefer `oracle_scalar` for single-value lookups to avoid fetching entire result sets.
- Use `oracle_query` for bulk row retrieval but apply reasonable row limits when remote work dominates.
- Avoid unnecessary dynamic SQL and excessive bind parameters.
- Monitor LOB sizes and prefetch behavior, since large LOBs can increase memory and I/O pressure.
- Keep PostgreSQL and Oracle client versions within supported ranges to benefit from stability improvements and bug fixes.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide

### Catalog Inconsistencies After Upgrade
Symptoms:
- Extension shows an unexpected version.
- Some functions exist while others do not.
- Permissions differ from expectations after upgrade.

Actions:
- Confirm the actual extension version with `SELECT extversion FROM pg_extension WHERE extname = 'oracle_fdw';`.
- Run `ALTER EXTENSION oracle_fdw UPDATE;` to advance along the transition chain when appropriate.
- Verify function existence and ownership in `pg_proc`.
- Restore saved privileges if `PUBLIC` access was intentionally retained.

**Section sources**
- [oracle_fdw--1.2--1.3.sql:27-39](file://oracle_fdw--1.2--1.3.sql#L27-L39)
- [doc/upgrade-to-fork.md:120-180](file://doc/upgrade-to-fork.md#L120-L180)

### Permission Problems
Symptoms:
- Calls to `oracle_execute`, `oracle_query`, `oracle_scalar`, `oracle_call`, or `oracle_exec` fail with permission errors after upgrade.
- Roles that previously worked without explicit grants stop working.

Actions:
- Identify roles currently able to call the function.
- Grant `EXECUTE` explicitly to required roles.
- Avoid broad `PUBLIC` grants for functions that execute arbitrary SQL on Oracle.
- Review application connection identities and mapping configurations.

**Section sources**
- [oracle_fdw--1.2--1.3.sql:27-39](file://oracle_fdw--1.2--1.3.sql#L27-L39)
- [README.oracle_fdw:200-220](file://README.oracle_fdw#L200-L220)

### Version Conflicts Between Library and SQL
Symptoms:
- Server fails to load the extension due to missing symbols or mismatched binaries.
- Diagnostics show inconsistent client or server versions.

Actions:
- Rebuild the extension against the correct Oracle client and PostgreSQL `pg_config`.
- Verify the linked Oracle client library at runtime.
- Restart PostgreSQL after replacing the shared library.
- Compare `oracle_diag` output with expected versions.

**Section sources**
- [README.oracle_fdw:1033-1069](file://README.oracle_fdw#L1033-L1069)
- [doc/upgrade-to-fork.md:100-160](file://doc/upgrade-to-fork.md#L100-L160)

### Transaction and Cursor Issues
Symptoms:
- Unexpected cursor exhaustion.
- Data modified in Oracle surviving subtransaction aborts.
- Errors when modifying multiple foreign tables in one statement.

Actions:
- Use short-lived transactions around Oracle calls where possible.
- Monitor Oracle-side cursor usage.
- Review recent changelog items for cursor leak fixes and per-connection modification tracking.
- Test rollback-to-savepoint scenarios carefully.

**Section sources**
- [CHANGELOG:1-30](file://CHANGELOG#L1-L30)

### Long-Term Maintenance Planning
- Track PostgreSQL minor and major release schedules; avoid running on unsupported PostgreSQL versions.
- Keep Oracle client libraries updated within tested combinations.
- Apply security patches promptly, especially for functions that execute arbitrary SQL.
- Plan deprecation cycles for legacy functions or options; migrate applications to safer alternatives such as bound-parameter queries.
- Maintain automated tests covering privilege changes, connection cleanup, and remote query execution.

**Section sources**
- [README.oracle_fdw:1033-1069](file://README.oracle_fdw#L1033-L1069)
- [CHANGELOG:1-20](file://CHANGELOG#L1-L20)

### Monitoring and Alerting Strategies for Production
Recommended signals:
- PostgreSQL log alerts for permission-denied errors on extension functions.
- Alerts for Oracle-side errors such as cursor exhaustion, LOB conversion failures, and statement classification errors.
- Metrics for active Oracle sessions, open cursors, and slow queries involving Oracle foreign tables.
- Health checks for `oracle_diag` returning valid version information.
- Change detection for extension version drift across databases.

Alert rules should cover:
- Sudden increases in failed `oracle_*` function calls.
- Growth in Oracle sessions not matching PostgreSQL workload.
- Errors related to truncated values or unsupported column types.
- Failed `ANALYZE` operations on foreign tables with large LOBs.

[No sources needed since this section provides general guidance]

## Conclusion
Upgrading Oracle FDW from version 1.0 through 1.3 relies on PostgreSQL’s standard extension upgrade mechanism. The most important operational change occurs in version 1.3, where functions capable of executing arbitrary SQL on Oracle are created with `EXECUTE` revoked from `PUBLIC`. Administrators must back up both the shared library and function privileges, perform a controlled upgrade, restart PostgreSQL when replacing the library, and restore or adjust explicit grants. Long-term maintenance should emphasize supported PostgreSQL and Oracle versions, cautious privilege management, connection cleanup, statistics collection, and proactive monitoring of remote execution paths.

## Appendices

### Appendix A: Version Transition Summary
| From Version | To Version | Main Change |
|---|---|---|
| 1.0 | 1.1 | Adds `oracle_diag` |
| 1.1 | 1.2 | Adds `oracle_execute` |
| 1.2 | 1.3 | Adds `oracle_query`, `oracle_scalar`, `oracle_call`, `oracle_exec`; revokes default `PUBLIC` access |

**Section sources**
- [oracle_fdw--1.0--1.1.sql:1-6](file://oracle_fdw--1.0--1.1.sql#L1-L6)
- [oracle_fdw--1.1--1.2.sql:1-6](file://oracle_fdw--1.1--1.2.sql#L1-L6)
- [oracle_fdw--1.2--1.3.sql:1-39](file://oracle_fdw--1.2--1.3.sql#L1-L39)