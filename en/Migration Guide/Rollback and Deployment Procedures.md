# Rollback and Deployment Procedures

<cite>
**Referenced Files in This Document**   
- [README.oracle_fdw](file://README.oracle_fdw)
- [doc/upgrade-to-fork.md](file://doc/upgrade-to-fork.md)
- [oracle_fdw.control](file://oracle_fdw.control)
- [Makefile](file://Makefile)
- [CHANGELOG](file://CHANGELOG)
- [REVIEW_feature-oracle-query.md](file://REVIEW_feature-oracle-query.md)
- [REVIEW_feature-oracle-query_f6bac80.md](file://REVIEW_feature-oracle-query_f6bac80.md)
- [sql/oracle_fdw.sql](file://sql/oracle_fdw.sql)
- [oracle_fdw--1.2.sql](file://oracle_fdw--1.2.sql)
- [oracle_fdw--1.3.sql](file://oracle_fdw--1.3.sql)
- [oracle_fdw--1.2--1.3.sql](file://oracle_fdw--1.2--1.3.sql)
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
This document provides operational procedures for deploying, monitoring, rolling back, and recovering from the migration from Oracle database link calls to the fork’s Oracle Foreign Data Wrapper functions: `oracle_query`, `oracle_scalar`, `oracle_call`, and `oracle_exec`. The goal is to minimize business disruption during production deployment while preserving data integrity, transaction semantics, and security posture.

The repository documents two related migration surfaces:

- **Foreign table access**: existing `oracle_fdw` foreign tables that already read or write through Oracle via the FDW scan path.
- **Dynamic Oracle SQL surface**: new functions added by the fork that execute arbitrary queries, scalar calls, DML-returning function calls, and anonymous PL/SQL blocks against Oracle using the user mapping credentials.

Because the dynamic functions execute remote code with elevated privileges, this document treats them as a high-risk deployment surface requiring stricter rollout, validation, rollback, and monitoring controls than ordinary foreign table changes.

**Section sources**
- [README.oracle_fdw:1-40](file://README.oracle_fdw#L1-L40)
- [CHANGELOG:1-40](file://CHANGELOG#L1-L40)

## Project Structure
The deployment-relevant structure consists of:

| Area | Purpose | Operational relevance |
|---|---|---|
| Extension control file | Declares default extension version and module location | Determines which SQL and binary are loaded by PostgreSQL |
| Extension SQL scripts | Define handler, validator, server, user mappings, and functions | Drive `CREATE EXTENSION` and `ALTER EXTENSION UPDATE` |
| Upgrade script | Adds functions 1.2 → 1.3 | Controls privilege revocation and new object creation |
| Build system | Links against Oracle client and installs library and SQL files | Must match the running PostgreSQL and Oracle client versions |
| Test scripts and expected output | Validate behavior across Oracle clients and scenarios | Useful for pre-deployment validation but not production automation |
| Fork upgrade documentation | Describes switching source trees, building, installing, upgrading, and backing up privileges | Primary procedural reference for C library + SQL upgrade |
| Review notes | Identify security, transaction, and correctness risks | Important inputs to risk assessment and rollback criteria |

```mermaid
graph TB
    PG["PostgreSQL Server"] --> Lib["oracle_fdw.so"]
    Lib --> OCI["Oracle Client Library"]
    Lib --> ExtSQL["Extension SQL Objects"]
    ExtSQL --> FdwWrapper["Foreign Data Wrapper oracle_fdw"]
    ExtSQL --> Functions["oracle_execute<br/>oracle_query<br/>oracle_scalar<br/>oracle_call<br/>oracle_exec"]
    PG --> App["Application Code"]
    App --> Functions
    App --> FdwWrapper
    Lib --> OracleDB["Oracle Database"]
```

**Diagram sources**
- [oracle_fdw.control:1-4](file://oracle_fdw.control#L1-L4)
- [oracle_fdw--1.2.sql:1-41](file://oracle_fdw--1.2.sql#L1-L41)
- [oracle_fdw--1.3.sql:1-81](file://oracle_fdw--1.3.sql#L1-L81)
- [Makefile:1-42](file://Makefile#L1-L42)

**Section sources**
- [oracle_fdw.control:1-4](file://oracle_fdw.control#L1-L4)
- [Makefile:1-42](file://Makefile#L1-L42)
- [doc/upgrade-to-fork.md:1-20](file://doc/upgrade-to-fork.md#L1-L20)

## Core Components
The components most relevant to rollback and deployment are:

| Component | Version or role | Deployment impact |
|---|---|---|
| `oracle_fdw` extension default version | 1.3 | New default after fork installation |
| `oracle_execute` | Executes arbitrary Oracle statements without results | High-privilege administrative surface; default public EXECUTE revoked in 1.3 |
| `oracle_query` | Returns all result rows for a query | Read-only dynamic SQL surface |
| `oracle_scalar` | Returns first column of first row as text | Replacement candidate for pure-function database link calls |
| `oracle_call` | Calls remote function that may modify data | DML-capable dynamic surface |
| `oracle_exec` | Executes anonymous PL/SQL block returning result | Highest-risk dynamic surface due to PL/SQL flexibility |
| Foreign data wrapper handler and validator | Stable entry points | Not recreated by upgrade; backward-compatible |
| Upgrade script `oracle_fdw--1.2--1.3.sql` | Creates four new functions and revokes PUBLIC EXECUTE | Central point for privilege change during upgrade |

The fork adds four new functions in version 1.3 while keeping the earlier 1.2 objects compatible. The upgrade script explicitly revokes `EXECUTE` from `PUBLIC` on both the new functions and `oracle_execute`, making explicit grants required for any role other than the owner.

**Section sources**
- [oracle_fdw.control:1-4](file://oracle_fdw.control#L1-L4)
- [oracle_fdw--1.2.sql:1-41](file://oracle_fdw--1.2.sql#L1-L41)
- [oracle_fdw--1.3.sql:1-81](file://oracle_fdw--1.3.sql#L1-L81)
- [oracle_fdw--1.2--1.3.sql:1-39](file://oracle_fdw--1.2--1.3.sql#L1-L39)
- [CHANGELOG:1-40](file://CHANGELOG#L1-L40)

## Architecture Overview
The migration replaces legacy Oracle database link patterns with one of several runtime paths:

```mermaid
flowchart TD
    App["Application or PL/pgSQL"] --> Decision{"What kind of call?"}
    Decision -->|Read-only set of rows| Query["oracle_query(server, statement, params)"]
    Decision -->|Single value| Scalar["oracle_scalar(server, statement, params)"]
    Decision -->|Function that modifies data| Call["oracle_call(server, func, args)"]
    Decision -->|Procedure or anonymous PL/SQL| Exec["oracle_exec(server, block, args)"]
    Decision -->|Arbitrary no-result statement| Execute["oracle_execute(server, statement)"]
    Query --> Session["Shared OCI session"]
    Scalar --> Session
    Call --> Session
    Exec --> Session
    Execute --> Session
    Session --> Oracle["Remote Oracle server"]
```

**Diagram sources**
- [oracle_fdw--1.3.sql:24-81](file://oracle_fdw--1.3.sql#L24-L81)
- [README.oracle_fdw:120-220](file://README.oracle_fdw#L120-L220)

Key architectural constraints affecting deployment:

- All four dynamic functions use the PostgreSQL user mapping’s Oracle credentials.
- They share the process-global OCI connection cache used by the rest of `oracle_fdw`.
- `oracle_execute`, `oracle_query`, `oracle_scalar`, `oracle_call`, and `oracle_exec` can affect remote transaction state differently depending on whether they run SQL, PL/SQL, or DDL.
- Remote DDL implicitly commits on Oracle and invalidates remote savepoints; local subtransaction handling must account for this.
- The review material identifies risks around read-only transactions, savepoint state after implicit commits, parameter binding, NUL handling, and privilege exposure.

**Section sources**
- [REVIEW_feature-oracle-query_f6bac80.md:1-60](file://REVIEW_feature-oracle-query_f6bac80.md#L1-L60)
- [REVIEW_feature-oracle-query.md:1-80](file://REVIEW_feature-oracle-query.md#L1-L80)
- [CHANGELOG:1-40](file://CHANGELOG#L1-L40)

## Detailed Component Analysis

### Phased Deployment Strategy

#### Pre-deployment Preparation
1. Inventory every database where `oracle_fdw` is installed.
2. Record the current extension version and library location.
3. Capture current privileges on `oracle_execute`, `oracle_diag`, `oracle_close_connections`, `oracle_fdw_handler`, and `oracle_fdw_validator`.
4. Back up the currently installed shared library before replacement.
5. Prepare rollback artifacts: original library copy, saved privilege metadata, and a minimal downgrade plan.
6. Validate build artifacts against the target PostgreSQL and Oracle client versions.
7. Run regression tests against a staging Oracle environment.

The fork upgrade documentation prescribes saving the old library and privileges before install and upgrade. It also describes switching source trees, building, installing, restarting PostgreSQL, updating extensions per database, and restoring privileges.

#### Blue-Green Deployment
Blue-green is best suited for infrastructure-level changes such as replacing the shared library and Oracle client dependencies.

Recommended blue-green pattern:

1. Keep the production PostgreSQL instance running with the current library (blue).
2. Build and validate the forked library and extension scripts in a non-production or parallel environment (green).
3. Verify that green can load `oracle_fdw` version 1.3 successfully.
4. Plan a controlled restart window because the shared library is loaded into each backend and requires a server restart.
5. During maintenance, stop accepting writes if possible.
6. Restart PostgreSQL so green loads the new library.
7. Immediately verify core foreign table reads and a small subset of dynamic calls.
8. If health checks pass, enable full traffic.
9. If health checks fail, restart PostgreSQL again with the original library.

**Operational note:** The upgrade documentation states that `make install` overwrites the shared library in place and that the server must be restarted. A true blue-green strategy therefore needs two separate installations or a deployment mechanism that can quickly swap back to the original `.so` during an emergency restart.

#### Canary and Gradual Rollout
Gradual rollout should apply at the application and function level rather than only at the library level.

Suggested rollout stages:

| Stage | Scope | Success criteria | Rollback trigger |
|---|---|---|---|
| Internal testing | QA and development environments | Regression suite passes against supported Oracle versions | Any test failure |
| Canary service | One low-risk service or tenant | No increase in errors, latency, or Oracle resource usage beyond thresholds | Error rate spike, latency regression, Oracle cursor exhaustion |
| Limited production | Small percentage of users or read-only workloads | Successful execution of `oracle_query` and `oracle_scalar`; no unexpected DML | Any data mismatch or error |
| Expanded production | Majority of callers | Sustained stability under load | Performance or data integrity alert |
| Full production | All callers | Normal operations | Emergency rollback decision |

Feature flags can gate the switch from database link calls to `oracle_scalar` or `oracle_query`, while separate feature flags can gate `oracle_call` and `oracle_exec`. Because the dynamic functions execute arbitrary SQL or PL/SQL, the safest default is to disable them until explicitly enabled for trusted callers.

#### Feature Flag Model
A practical flag model is:

| Flag | Default | Meaning |
|---|---:|---|
| `oracle_fdw.enable_dynamic_sql` | Off | Allows any dynamic function |
| `oracle_fdw.enable_read_only_dynamic` | Off | Allows `oracle_query` and `oracle_scalar` |
| `oracle_fdw.enable_write_dynamic` | Off | Allows `oracle_call` and `oracle_exec` |
| `oracle_fdw.enable_admin_dynamic` | Off | Allows `oracle_execute` |

These flags are conceptual; the repository does not implement them. Operations should enforce equivalent controls through PostgreSQL roles, schema ownership, and explicit `EXECUTE` grants rather than relying solely on application flags.

**Section sources**
- [doc/upgrade-to-fork.md:21-200](file://doc/upgrade-to-fork.md#L21-L200)
- [oracle_fdw--1.2--1.3.sql:27-39](file://oracle_fdw--1.2--1.3.sql#L27-L39)
- [README.oracle_fdw:120-220](file://README.oracle_fdw#L120-L220)

### Migration Procedure: From Database Link Calls to Dynamic Functions

#### Assessment Phase
Before replacing database link calls:

1. Classify each call:
   - Pure function returning a scalar value.
   - Function returning a set of rows.
   - Function performing DML.
   - Procedure with OUT parameters.
   - Arbitrary statement.
2. Map replacements:
   - Pure function → `oracle_scalar`.
   - Set-returning query → `oracle_query`.
   - DML-returning function → `oracle_call`.
   - Procedure or anonymous PL/SQL → `oracle_exec`.
   - Administrative statement → `oracle_execute`.
3. Confirm bind parameter compatibility.
4. Confirm Oracle user mapping permissions.
5. Check whether the call runs inside a read-only transaction.
6. Check whether the call runs inside a subtransaction.
7. Validate data types, especially RAW, LOB, INTERVAL, TIMESTAMP WITH TIME ZONE, and values containing embedded NUL characters.

The review notes identify important gaps: `oracle_query` and `oracle_scalar` execute in Oracle’s SQL context and reject DML inside functions (`ORA-14551`). Procedures with OUT parameters require PL/SQL, not plain SELECT.

#### Safe Cutover Procedure
1. Deploy the forked library and extension upgrade only to the canary environment.
2. Enable read-only dynamic functions for a limited set of callers.
3. Verify scalar and set-returning behavior against known baselines.
4. Do not enable `oracle_call` or `oracle_exec` until DML and OUT-parameter scenarios have been tested.
5. Monitor Oracle cursors, memory, network traffic, and transaction duration.
6. Expand gradually to write-oriented calls only after read-only calls are stable.
7. Revoke broad public access and grant only the roles that need dynamic execution.
8. Retire database link calls only after dual-run verification shows consistent results.

**Section sources**
- [REVIEW_feature-oracle-query.md:80-160](file://REVIEW_feature-oracle-query.md#L80-L160)
- [REVIEW_feature-oracle-query_f6bac80.md:60-160](file://REVIEW_feature-oracle-query_f6bac80.md#L60-L160)
- [CHANGELOG:1-40](file://CHANGELOG#L1-L40)

### Comprehensive Rollback Procedure

#### Library Rollback
If the new library fails to load, causes crashes, or breaks existing foreign table scans:

1. Stop accepting new connections if the server is unstable.
2. Restore the backed-up original `oracle_fdw.so`.
3. Restart PostgreSQL.
4. Verify that the original extension version loads.
5. Verify foreign table scans.
6. Disable any newly enabled application-level feature flags.

The fork upgrade documentation backs up the installed library before `make install`, precisely to support this rollback path.

#### Extension Rollback
If the extension upgrade succeeds but behavior is incorrect:

1. Determine the last working extension version.
2. If the database was at 1.2 and now reports 1.3, downgrade by reinstalling the previous extension package or manually reverting created objects.
3. Restore privileges on `oracle_execute` and other extension functions according to the saved ACL backup.
4. Restart PostgreSQL if the old library is being restored.
5. Re-enable application connectivity.

The upgrade script creates the four new functions and revokes `EXECUTE` from `PUBLIC`. Therefore, rollback must restore both the library and the privilege state captured before the upgrade.

#### Privilege Rollback
The upgrade revokes `EXECUTE` from `PUBLIC` on `oracle_execute` and the four new functions. Roles that previously relied on default public execution will lose access.

Recovery steps:

1. Use the saved `oracle_fdw_acl_backup` table or exported privilege list.
2. Recreate missing grants for trusted roles.
3. Avoid re-granting `EXECUTE` to `PUBLIC` unless the threat model permits it.
4. Audit which roles received the privilege.
5. Restrict dynamic function access to least-privileged roles.

**Section sources**
- [doc/upgrade-to-fork.md:21-232](file://doc/upgrade-to-fork.md#L21-L232)
- [oracle_fdw--1.2--1.3.sql:27-39](file://oracle_fdw--1.2--1.3.sql#L27-L39)

### Data Migration and Integrity Verification

#### Dual-Run Validation
For critical migrations:

1. Keep database link calls active while enabling the corresponding dynamic function behind a feature flag.
2. For read paths, compare results from both sides.
3. For write paths, avoid dual-write unless necessary; prefer shadow writes with reconciliation.
4. Compare row counts, checksums, null handling, numeric precision, date/time zones, RAW bytes, and LOB content.
5. Log discrepancies and investigate type conversion differences.

The README documents how `oracle_query` returns typed result rows and how `oracle_scalar` returns the first column of the first row as text. The CHANGELOG and review notes highlight RAW, LOB, interval, and NUL-related conversion concerns that must be validated.

#### Post-Migration Verification Checklist
- Foreign table scans still return correct data.
- `oracle_diag()` reports the expected fork version string.
- No unexpected open cursors remain on Oracle.
- No orphaned remote transactions exist.
- Saved privileges match the intended post-upgrade policy.
- No application code falls back to unsafe broad grants.
- Monitoring alerts are firing for the expected signals.

**Section sources**
- [README.oracle_fdw:120-220](file://README.oracle_fdw#L120-L220)
- [CHANGELOG:1-40](file://CHANGELOG#L1-L40)
- [REVIEW_feature-oracle-query.md:160-220](file://REVIEW_feature-oracle-query.md#L160-L220)

### Monitoring and Alerting Strategies

#### PostgreSQL-Level Signals
Monitor:

- Extension version in `pg_extension`.
- Loaded module information if available.
- Errors and warnings from `oracle_fdw`.
- Long-running transactions involving Oracle.
- Subtransaction aborts followed by Oracle calls.
- Unexpected privilege changes on extension functions.

#### Oracle-Level Signals
Monitor:

- Open cursors per session and total.
- Active sessions connected through the same user mapping.
- Remote transaction duration.
- Implicit commits caused by DDL.
- ORA errors, especially those related to savepoints, bind variables, cursors, and read-only transactions.
- Resource consumption spikes from unbounded result sets.

#### Thresholds and Triggers
Alert on:

- Sudden increase in `oracle_query` or `oracle_scalar` failures.
- Cursor count approaching Oracle limits.
- Transaction duration exceeding normal baselines.
- Write operations inside read-only transactions.
- Unexpected grants to `PUBLIC` or untrusted roles.
- Differences between dual-run outputs.

The CHANGELOG notes that `oracle_query` materializes results into a tuplestore that can spill to disk, bounding memory use but potentially increasing I/O. The review notes warn about statement-handle leaks, uninitialized buffers, and read-only transaction bypasses, making cursor and transaction monitoring essential.

**Section sources**
- [CHANGELOG:1-40](file://CHANGELOG#L1-L40)
- [REVIEW_feature-oracle-query_f6bac80.md:1-120](file://REVIEW_feature-oracle-query_f6bac80.md#L1-L120)

### Version Compatibility Matrix

#### Supported Versions Referenced in Repository
| Component | Version or range | Source evidence |
|---|---|---|
| PostgreSQL | Minimum 15 or better | CHANGELOG |
| Oracle server | CI includes 21 and 23 | CHANGELOG |
| Oracle client | CI includes 19 and 23 | CHANGELOG |
| `oracle_fdw` default version | 1.3 | `oracle_fdw.control` |
| Upgrade chain | 1.0 → 1.1 → 1.2 → 1.3 | Extension SQL files and Makefile |

#### Recommended Production Matrix
Use the following matrix as an operational baseline; expand only after validating builds and tests:

| PostgreSQL major | Oracle server | Oracle client | Extension version | Notes |
|---:|---:|---:|---:|---|
| 15+ | 12c, 19c, 21c, 23c | Matching or compatible Instant Client | 1.3 | Current fork default |
| 14 or older | Not recommended | Not recommended | Not recommended | PostgreSQL 14 support ended |

The repository explicitly requires PostgreSQL 15 or newer. CI tests include PostgreSQL 18 with Oracle server 21/client 19 and Oracle server 23/client 23.

**Section sources**
- [CHANGELOG:1-40](file://CHANGELOG#L1-L40)
- [oracle_fdw.control:1-4](file://oracle_fdw.control#L1-L4)
- [Makefile:1-42](file://Makefile#L1-L42)

### Dependency Management and Upgrade Sequencing

#### Binary Dependencies
The build system links against Oracle’s shared client library, named `clntsh` on Unix-like systems and `oci` on Windows/Cygwin. The upgrade documentation instructs verifying the linked library with `ldd`.

Operational rule: the Oracle client used at build time must match the client loaded at runtime. Mismatches can prevent the extension from loading.

#### Upgrade Sequence for Mixed Environments
When multiple PostgreSQL instances or databases coexist:

1. Freeze changes to extension objects during the transition.
2. Upgrade the shared library on all nodes together if a restart is required.
3. Upgrade extensions per database, starting with non-critical databases.
4. Verify each upgraded database before proceeding.
5. Restore privileges consistently across databases.
6. Roll back all nodes together if a systemic defect appears.

The upgrade documentation emphasizes that the extension is installed per database and that the shared library must be replaced on the server.

**Section sources**
- [Makefile:1-42](file://Makefile#L1-L42)
- [doc/upgrade-to-fork.md:120-200](file://doc/upgrade-to-fork.md#L120-L200)

### Disaster Recovery and Backup Strategy

#### Pre-Upgrade Backups
Back up:

- Original `oracle_fdw.so`.
- Extension privilege metadata.
- Application code references to database link calls.
- Configuration for foreign servers and user mappings.
- Known-good query and procedure definitions used by dynamic calls.

#### Oracle-Side Recovery
Because dynamic functions execute with Oracle credentials:

1. Preserve Oracle backups from before the cutover.
2. Maintain audit logs for `oracle_execute`, `oracle_call`, and `oracle_exec`.
3. Identify whether any DDL ran, since DDL implicitly commits on Oracle.
4. Recover lost Oracle data from Oracle-side backups if needed.
5. Reconcile PostgreSQL-local transactions with Oracle-side state.

#### PostgreSQL-Side Recovery
1. Restore the original library.
2. Restart PostgreSQL.
3. Reinstall the previous extension version if necessary.
4. Restore privileges from the saved ACL backup.
5. Re-enable application features only after recovery verification.

**Section sources**
- [doc/upgrade-to-fork.md:21-232](file://doc/upgrade-to-fork.md#L21-L232)
- [REVIEW_feature-oracle-query_f6bac80.md:120-190](file://REVIEW_feature-oracle-query_f6bac80.md#L120-L190)

### Incident Response and Emergency Rollback

#### Common Incidents and Responses

| Incident | Likely cause | Immediate response |
|---|---|---|
| Extension fails to load | Oracle client mismatch or corrupted library | Restore original `.so` and restart PostgreSQL |
| Oracle cursor exhaustion | Statement handle or cursor leak | Stop affected callers, close connections, restart if necessary |
| Unexpected remote writes | Read-only transaction bypass or unauthorized dynamic call | Revoke privileges, kill sessions, recover Oracle data |
| Incorrect RAW or binary data | Type conversion issue | Disable affected dynamic calls, validate types, revert |
| Savepoint rollback inconsistency | Implicit DDL commit and stale transaction state | Avoid nested subtransactions around remote DDL, roll back affected scope |
| Role loses access after upgrade | Public EXECUTE revoked | Restore saved ACL or restrict to specific roles |

The review notes identify several high-severity risks: statement-handle leaks, uninitialized output buffers, unsynchronized placeholder scanning, `oracle_execute` remaining publicly executable in some contexts, read-only transaction bypass, and broken savepoint state after implicit DDL commits. These incidents justify conservative rollout and rapid rollback procedures.

#### Emergency Rollback Decision Tree
```mermaid
flowchart TD
    Start["Incident Detected"] --> Severity{"Is data integrity or security at risk?"}
    Severity -->|Yes| Isolate["Isolate affected callers and revoke dynamic privileges"]
    Severity -->|No| Investigate["Investigate metrics and logs"]
    Isolate --> LibraryCheck{"Is the new library or extension responsible?"}
    LibraryCheck -->|Yes| RollbackLib["Restore original library and restart PostgreSQL"]
    LibraryCheck -->|No| RollbackApp["Disable feature flags and revert application changes"]
    RollbackLib --> Verify["Verify extension load and foreign table access"]
    RollbackApp --> Verify
    Investigate --> Decision{"Can it be fixed without rollback?"}
    Decision -->|Yes| Fix["Apply targeted fix"]
    Decision -->|No| Escalate["Escalate to emergency rollback"]
    Fix --> Verify
    Escalate --> RollbackLib
    Verify --> End["Resume monitored operation"]
```

**Diagram sources**
- [REVIEW_feature-oracle-query_f6bac80.md:1-190](file://REVIEW_feature-oracle-query_f6bac80.md#L1-L190)
- [doc/upgrade-to-fork.md:21-232](file://doc/upgrade-to-fork.md#L21-L232)

## Dependency Analysis

```mermaid
graph LR
    Control["oracle_fdw.control"] --> DefaultVer["default_version = '1.3'"]
    MakefileDeps["Makefile DATA"] --> Sql13["oracle_fdw--1.3.sql"]
    MakefileDeps --> Upg["oracle_fdw--1.2--1.3.sql"]
    MakefileDeps --> Sql12["oracle_fdw--1.2.sql"]
    MakefileDeps --> Sql11["oracle_fdw--1.1--1.2.sql"]
    MakefileDeps --> Sql10["oracle_fdw--1.0--1.1.sql"]
    Upg --> NewFuncs["oracle_query<br/>oracle_scalar<br/>oracle_call<br/>oracle_exec"]
    Sql13 --> NewFuncs
    NewFuncs --> RevPublic["REVOKE ALL FROM PUBLIC"]
    Sql12 --> OldFuncs["handler, validator, diag, execute"]
```

**Diagram sources**
- [oracle_fdw.control:1-4](file://oracle_fdw.control#L1-L4)
- [Makefile:1-42](file://Makefile#L1-L42)
- [oracle_fdw--1.2.sql:1-41](file://oracle_fdw--1.2.sql#L1-L41)
- [oracle_fdw--1.3.sql:1-81](file://oracle_fdw--1.3.sql#L1-L81)
- [oracle_fdw--1.2--1.3.sql:1-39](file://oracle_fdw--1.2--1.3.sql#L1-L39)

**Section sources**
- [Makefile:1-42](file://Makefile#L1-L42)
- [oracle_fdw--1.2.sql:1-41](file://oracle_fdw--1.2.sql#L1-L41)
- [oracle_fdw--1.3.sql:1-81](file://oracle_fdw--1.3.sql#L1-L81)
- [oracle_fdw--1.2--1.3.sql:1-39](file://oracle_fdw--1.2--1.3.sql#L1-L39)

## Performance Considerations
- `oracle_query` materializes results into a tuplestore, bounding memory use but potentially spilling to disk when result sets are large.
- Large result sets can exhaust Oracle cursors or PostgreSQL resources if not bounded remotely.
- High prefetch values increase throughput but also increase out-of-memory risk.
- Remote DDL implicitly commits and destroys savepoints, potentially causing additional round trips or degraded transaction behavior.
- Dynamic functions add network overhead compared to direct foreign table scans.

Recommendations:

- Add remote row limits to `oracle_query` when only a subset is needed.
- Monitor result sizes and cursor counts.
- Avoid calling dynamic functions inside tight loops without batching or remote filtering.
- Prefer foreign table scans for simple table access when possible.
- Treat `oracle_exec` and `oracle_call` as heavier operations than `oracle_scalar` or `oracle_query`.

**Section sources**
- [CHANGELOG:1-40](file://CHANGELOG#L1-L40)
- [README.oracle_fdw:120-220](file://README.oracle_fdw#L120-L220)

## Troubleshooting Guide

### Diagnostic Functions
Use `oracle_diag()` to inspect:

- Extension version.
- PostgreSQL server version.
- Oracle client version.
- Oracle server version when called with a server name.
- Relevant Oracle environment variables when called with no argument or NULL.

This is useful for confirming whether the forked library is loaded and which Oracle client is active.

### Common Error Patterns
- `ORA-14551`: Attempting DML inside a SQL-context query. Use `oracle_call` or `oracle_exec` instead of `oracle_query`/`oracle_scalar`.
- Bind parameter mismatch: positional placeholders must match the number and order of parameters.
- Invalid function identifier: `oracle_call` expects an unquoted one-to-three segment identifier.
- Embedded NUL in returned values: handled by rejecting or truncating depending on path; validate input and output encoding.
- Read-only transaction writes: ensure the remote transaction respects PostgreSQL’s read-only mode.
- Savepoint rollback inconsistencies after remote DDL: avoid assuming local savepoint semantics survive implicit Oracle commits.

### Recovery Actions
- Close connections carefully inside open transactions; `oracle_close_connections()` has guards related to in-flight DML.
- Revoke public execution on dynamic functions if unintended callers gained access.
- Restore saved privileges after downgrade.
- Validate RAW, LOB, interval, timestamp, and NULL handling separately.
- Run regression tests against the exact Oracle client version used in production.

**Section sources**
- [README.oracle_fdw:120-220](file://README.oracle_fdw#L120-L220)
- [REVIEW_feature-oracle-query.md:160-220](file://REVIEW_feature-oracle-query.md#L160-L220)
- [REVIEW_feature-oracle-query_f6bac80.md:1-190](file://REVIEW_feature-oracle-query_f6bac80.md#L1-L190)

## Conclusion
Deploying the fork’s `oracle_fdw` functions requires treating the dynamic SQL surface as a high-privilege migration path. The safest approach combines:

- A blue-green or staged library replacement.
- Feature-flagged gradual rollout of read-only dynamic functions before write-oriented ones.
- Explicit privilege management replacing broad public access.
- Comprehensive monitoring of PostgreSQL and Oracle metrics.
- Clear rollback triggers and automated artifact preservation.
- Careful data migration and integrity verification.
- Disaster recovery procedures covering both PostgreSQL and Oracle.

The repository provides strong procedural foundations in the fork upgrade documentation and highlights significant operational risks in the review notes. Following these procedures reduces the chance of data loss, privilege escalation, performance degradation, and prolonged outages during migration.

## Appendices

### Appendix A: Deployment Checklist
- [ ] Inventory all databases and applications using `oracle_fdw`.
- [ ] Record current extension and library versions.
- [ ] Back up the original shared library.
- [ ] Export current privileges on extension functions.
- [ ] Build forked library against target Oracle client and PostgreSQL.
- [ ] Validate linkage and extension load in non-production.
- [ ] Run regression tests.
- [ ] Plan maintenance window and restart strategy.
- [ ] Deploy library and upgrade extension per database.
- [ ] Restore least-privileged grants.
- [ ] Enable read-only dynamic functions behind feature flags.
- [ ] Monitor and validate dual-run results.
- [ ] Enable write-oriented dynamic functions only after stability.
- [ ] Retire database link calls after verification.
- [ ] Archive rollback artifacts and runbook.

### Appendix B: Rollback Checklist
- [ ] Stop affected callers.
- [ ] Revoke dynamic function privileges if needed.
- [ ] Restore original `oracle_fdw.so`.
- [ ] Restart PostgreSQL.
- [ ] Verify original extension loads.
- [ ] Restore saved privileges.
- [ ] Validate foreign table access.
- [ ] Revert application feature flags.
- [ ] Reconcile Oracle-side state if DDL or DML occurred unexpectedly.
- [ ] Resume operations under enhanced monitoring.

**Section sources**
- [doc/upgrade-to-fork.md:21-232](file://doc/upgrade-to-fork.md#L21-L232)
- [REVIEW_feature-oracle-query_f6bac80.md:1-190](file://REVIEW_feature-oracle-query_f6bac80.md#L1-L190)