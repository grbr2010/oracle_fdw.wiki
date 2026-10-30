# Version Upgrade Paths

<cite>
**Referenced Files in This Document**
- [oracle_fdw.control](file://oracle_fdw.control)
- [CHANGELOG](file://CHANGELOG)
- [README.oracle_fdw](file://README.oracle_fdw)
- [oracle_fdw--1.0--1.1.sql](file://oracle_fdw--1.0--1.1.sql)
- [oracle_fdw--1.1--1.2.sql](file://oracle_fdw--1.1--1.2.sql)
- [oracle_fdw--1.2--1.3.sql](file://oracle_fdw--1.2--1.3.sql)
- [oracle_fdw--1.2.sql](file://oracle_fdw--1.2.sql)
- [oracle_fdw--1.3.sql](file://oracle_fdw--1.3.sql)
- [doc/upgrade-to-fork.md](file://doc/upgrade-to-fork.md)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Project Structure](#project-structure)
3. [Core Components](#core-components)
4. [Architecture Overview](#architecture-overview)
5. [Detailed Component Analysis](#detailed-component-analysis)
6. [Compatibility Matrix](#compatibility-matrix)
7. [Version Upgrade Procedures](#version-upgrade-procedures)
8. [Breaking Changes and Migration Guide](#breaking-changes-and-migration-guide)
9. [Dependency Analysis](#dependency-analysis)
10. [Performance Considerations](#performance-considerations)
11. [Troubleshooting Guide](#troubleshooting-guide)
12. [Rollback Strategies](#rollback-strategies)
13. [Conclusion](#conclusion)

## Introduction
This document describes the complete upgrade path for the Oracle FDW extension from version 1.0 through version 1.3. It focuses on:

- Step-by-step upgrade procedures for each transition: 1.0 to 1.1, 1.1 to 1.2, and 1.2 to 1.3.
- Prerequisite checks, backup requirements, and execution commands.
- Breaking changes, deprecated features, and modern replacements.
- Compatibility expectations for PostgreSQL and Oracle client software.
- Common upgrade failures, diagnostics, and resolution steps.
- Rollback strategies for failed upgrades, including catalog restoration techniques and data integrity verification.

The scope is the forked repository branch `feature/oracle-query`, which adds remote query execution functions while keeping the core foreign data wrapper compatible with upstream behavior.

## Project Structure
The upgrade path is implemented by a small set of extension control files and SQL migration scripts:

| File | Purpose |
|---|---|
| `oracle_fdw.control` | Declares the extension metadata, default version, and shared library name. |
| `oracle_fdw--1.0--1.1.sql` | Migration script from version 1.0 to 1.1. |
| `oracle_fdw--1.1--1.2.sql` | Migration script from version 1.1 to 1.2. |
| `oracle_fdw--1.2--1.3.sql` | Migration script from version 1.2 to 1.3. |
| `oracle_fdw--1.2.sql` | Full installation script for version 1.2; used as a baseline. |
| `oracle_fdw--1.3.sql` | Full installation script for version 1.3; used as a reference for the final object set. |
| `CHANGELOG` | Release notes describing features, bug fixes, deprecations, and breaking changes. |
| `README.oracle_fdw` | User-facing documentation, including objects created by the extension and usage guidance. |
| `doc/upgrade-to-fork.md` | Fork-specific upgrade procedure for replacing an original repository installation with this fork. |

```mermaid
flowchart TD
    Control["oracle_fdw.control"] --> DefaultVersion["default_version = '1.3'"]
    V10["oracle_fdw--1.0--1.1.sql"] --> V11["Version 1.1"]
    V11 --> V12["oracle_fdw--1.1--1.2.sql"]
    V12 --> V13["oracle_fdw--1.2--1.3.sql"]
    V12Base["oracle_fdw--1.2.sql"] --> V12
    V13Base["oracle_fdw--1.3.sql"] --> V13
    Notes["CHANGELOG and README"] --> Guidance["Upgrade guidance and object descriptions"]
```

**Diagram sources**
- [oracle_fdw.control:1-4](file://oracle_fdw.control#L1-L4)
- [oracle_fdw--1.0--1.1.sql:1-6](file://oracle_fdw--1.0--1.1.sql#L1-L6)
- [oracle_fdw--1.1--1.2.sql:1-6](file://oracle_fdw--1.1--1.2.sql#L1-L6)
- [oracle_fdw--1.2--1.3.sql:1-39](file://oracle_fdw--1.2--1.3.sql#L1-L39)
- [oracle_fdw--1.2.sql:1-41](file://oracle_fdw--1.2.sql#L1-L41)
- [oracle_fdw--1.3.sql:1-81](file://oracle_fdw--1.3.sql#L1-L81)

**Section sources**
- [oracle_fdw.control:1-4](file://oracle_fdw.control#L1-L4)
- [oracle_fdw--1.0--1.1.sql:1-6](file://oracle_fdw--1.0--1.1.sql#L1-L6)
- [oracle_fdw--1.1--1.2.sql:1-6](file://oracle_fdw--1.1--1.2.sql#L1-L6)
- [oracle_fdw--1.2--1.3.sql:1-39](file://oracle_fdw--1.2--1.3.sql#L1-L39)
- [oracle_fdw--1.2.sql:1-41](file://oracle_fdw--1.2.sql#L1-L41)
- [oracle_fdw--1.3.sql:1-81](file://oracle_fdw--1.3.sql#L1-L81)
- [CHANGELOG:1-120](file://CHANGELOG#L1-L120)
- [README.oracle_fdw:1-200](file://README.oracle_fdw#L1-L200)

## Core Components
The extension provides these major components relevant to upgrades:

- **Foreign data wrapper**: `oracle_fdw`.
- **Handler and validator functions**: `oracle_fdw_handler`, `oracle_fdw_validator`.
- **Connection management function**: `oracle_close_connections`.
- **Diagnostic function**: `oracle_diag`.
- **Arbitrary statement executor**: `oracle_execute`.
- **Remote query functions added in 1.3**:
  - `oracle_query`: executes a remote query and returns rows.
  - `oracle_scalar`: executes a remote query and returns the first column of the first row as text.
  - `oracle_call`: calls a remote function that may modify data and returns its result as text.
  - `oracle_exec`: executes an anonymous PL/SQL block and returns its result as text.

The extension’s default version is 1.3, so installing it fresh creates the full 1.3 object set. Existing installations are upgraded through the incremental migration scripts.

**Section sources**
- [oracle_fdw--1.2.sql:1-41](file://oracle_fdw--1.2.sql#L1-L41)
- [oracle_fdw--1.3.sql:1-81](file://oracle_fdw--1.3.sql#L1-L81)
- [README.oracle_fdw:1-200](file://README.oracle_fdw#L1-L200)

## Architecture Overview
At upgrade time, PostgreSQL reads the extension control file and applies the appropriate migration script chain. The C library provides the handler, validator, and the new remote query functions, while the SQL scripts create or alter database objects such as functions and comments.

```mermaid
graph TB
    Admin["Database Administrator"] --> PGAdmin["PostgreSQL ALTER EXTENSION"]
    PGAdmin --> Control["oracle_fdw.control"]
    Control --> MigrationChain["Migration scripts"]
    MigrationChain --> V10toV11["1.0 → 1.1"]
    MigrationChain --> V11toV12["1.1 → 1.2"]
    MigrationChain --> V12toV13["1.2 → 1.3"]
    V12toV13 --> NewFunctions["New functions:<br/>oracle_query<br/>oracle_scalar<br/>oracle_call<br/>oracle_exec"]
    NewFunctions --> PrivilegeChange["EXECUTE revoked from PUBLIC"]
    Library["C library oracle_fdw.so"] --> Functions["Function implementations"]
```

**Diagram sources**
- [oracle_fdw.control:1-4](file://oracle_fdw.control#L1-L4)
- [oracle_fdw--1.0--1.1.sql:1-6](file://oracle_fdw--1.0--1.1.sql#L1-L6)
- [oracle_fdw--1.1--1.2.sql:1-6](file://oracle_fdw--1.1--1.2.sql#L1-L6)
- [oracle_fdw--1.2--1.3.sql:1-39](file://oracle_fdw--1.2--1.3.sql#L1-L39)

## Detailed Component Analysis

### Version 1.0 to 1.1
The migration from 1.0 to 1.1 introduces the diagnostic function `oracle_diag`. This is primarily an informational addition and does not change existing foreign data wrapper behavior.

Key points:
- Adds `oracle_diag(name DEFAULT NULL)` returning text.
- Provides version information about the extension, Oracle client, and Oracle server.
- Does not revoke or add privileges beyond normal function creation.
- No known breaking changes in this transition.

Recommended upgrade action:
- Run the migration script or let PostgreSQL follow the chain automatically.
- Verify the function exists after upgrade.

**Section sources**
- [oracle_fdw--1.0--1.1.sql:1-6](file://oracle_fdw--1.0--1.1.sql#L1-L6)

### Version 1.1 to 1.2
The migration from 1.1 to 1.2 introduces the arbitrary statement execution function `oracle_execute`. This function executes SQL statements on the Oracle server that do not return results.

Key points:
- Adds `oracle_execute(server name, statement text)`.
- Designed for DDL and other non-result-returning statements.
- Introduces a security-relevant capability because it can execute arbitrary SQL against the remote Oracle database.
- No known breaking changes in this transition.

Recommended upgrade action:
- Run the migration script or allow automatic chaining.
- Review who needs access to `oracle_execute`, especially if you plan to restrict privileges later.

**Section sources**
- [oracle_fdw--1.1--1.2.sql:1-6](file://oracle_fdw--1.1--1.2.sql#L1-L6)

### Version 1.2 to 1.3
The migration from 1.2 to 1.3 is the most significant transition in this upgrade path. It adds four remote execution functions and changes default privileges.

New functions:
- `oracle_query(server name, statement text, params text[] DEFAULT NULL) RETURNS SETOF record`
- `oracle_scalar(server name, statement text, params text[] DEFAULT NULL) RETURNS text`
- `oracle_call(server name, func text, VARIADIC args text[] DEFAULT NULL) RETURNS text`
- `oracle_exec(server name, block text, VARIADIC args text[] DEFAULT NULL) RETURNS text`

Important behavior:
- These functions execute SQL or PL/SQL on the Oracle server using the user mapping credentials.
- They are created with `EXECUTE` revoked from `PUBLIC`.
- `oracle_execute` also has `EXECUTE` revoked from `PUBLIC` during this upgrade.
- Roles that previously relied on implicit public access must be granted explicit privilege.

Recommended upgrade action:
- Back up current function privileges before upgrading.
- Upgrade the extension only after switching to the correct library build.
- Restore required privileges explicitly after upgrade.

**Section sources**
- [oracle_fdw--1.2--1.3.sql:1-39](file://oracle_fdw--1.2--1.3.sql#L1-L39)
- [README.oracle_fdw:1-200](file://README.oracle_fdw#L1-L200)

## Compatibility Matrix
The following compatibility matrix summarizes what the repository indicates about supported versions.

| Extension release | PostgreSQL requirement | Oracle client expectation | Notes |
|---|---|---|---|
| 1.0 | Not explicitly stated in the analyzed files. | Not explicitly stated. | Baseline version. |
| 1.1 | Not explicitly stated in the analyzed files. | Not explicitly stated. | Adds `oracle_diag`. |
| 1.2 | Not explicitly stated in the analyzed files. | Not explicitly stated. | Adds `oracle_execute`. |
| 1.3 | Requires PostgreSQL 15 or better according to the changelog. | Oracle client is linked at build time; runtime linkage is validated. | Adds remote query functions and revokes public privileges. |

Additional compatibility context:
- The changelog states that recent releases require PostgreSQL 15 or better because earlier support was dropped.
- The fork upgrade guide demonstrates building with an Oracle Instant Client path and a PostgreSQL `pg_config` path.
- The changelog mentions CI testing against Oracle server 21/client 19 and Oracle server 23/client 23, but those are test targets rather than hard extension requirements.

```mermaid
flowchart TD
    PG["PostgreSQL >= 15"] --> Ext["Oracle FDW 1.3"]
    OC["Oracle client linked at build time"] --> Ext
    Ext --> Objects["Functions and foreign data wrapper"]
```

**Diagram sources**
- [CHANGELOG:1-120](file://CHANGELOG#L1-L120)
- [doc/upgrade-to-fork.md:1-200](file://doc/upgrade-to-fork.md#L1-L200)

**Section sources**
- [CHANGELOG:1-120](file://CHANGELOG#L1-L120)
- [doc/upgrade-to-fork.md:1-200](file://doc/upgrade-to-fork.md#L1-L200)

## Version Upgrade Procedures

### General Pre-Upgrade Checklist
Before upgrading any version, perform these steps:

1. Identify the current extension version.
   - Use `SELECT extversion FROM pg_extension WHERE extname = 'oracle_fdw';`.
   - Use `SELECT oracle_diag();` to inspect extension, PostgreSQL, and Oracle client/server information when available.
2. Check the running PostgreSQL version.
   - For version 1.3, PostgreSQL 15 or later is required.
3. Inspect current privileges on extension functions.
   - Query `pg_proc` and related privilege views to capture who can call `oracle_execute`, `oracle_diag`, `oracle_close_connections`, `oracle_fdw_handler`, and `oracle_fdw_validator`.
4. Back up the installed shared library.
   - Copy `$(pg_config --pkglibdir)/oracle_fdw.so` to a safe location.
5. Decide whether to upgrade in place or rebuild the source tree separately.
   - Rebuilding separately is safer for production environments.
6. Plan a restart window.
   - The shared library is loaded per backend, so a server restart is required after replacing the library.

### Upgrade from 1.0 to 1.1
Prerequisites:
- Current extension version is 1.0.
- PostgreSQL and Oracle client versions are compatible with the installed library.
- You have superuser access to run extension migrations.

Steps:
1. Back up the current library and schema objects.
2. Build and install the version containing the 1.0-to-1.1 migration.
3. Restart PostgreSQL.
4. Upgrade the extension:
   - If the database is at 1.0, run `ALTER EXTENSION oracle_fdw UPDATE TO '1.1';`.
   - Alternatively, run `ALTER EXTENSION oracle_fdw UPDATE;` to follow the chain.
5. Verify:
   - Confirm `extversion` is 1.1.
   - Confirm `oracle_diag` exists and returns expected information.

Expected changes:
- Addition of `oracle_diag`.
- No breaking changes to existing foreign data wrapper behavior.

**Section sources**
- [oracle_fdw--1.0--1.1.sql:1-6](file://oracle_fdw--1.0--1.1.sql#L1-L6)

### Upgrade from 1.1 to 1.2
Prerequisites:
- Current extension version is 1.1.
- You understand that `oracle_execute` can run arbitrary SQL on the Oracle server.
- You have backed up function privileges if you intend to restrict public access later.

Steps:
1. Back up the current library and current function privileges.
2. Build and install the version containing the 1.1-to-1.2 migration.
3. Restart PostgreSQL.
4. Upgrade the extension:
   - Run `ALTER EXTENSION oracle_fdw UPDATE TO '1.2';`.
5. Verify:
   - Confirm `extversion` is 1.2.
   - Confirm `oracle_execute(server name, statement text)` exists.
   - Review who can call it.

Expected changes:
- Addition of `oracle_execute`.
- No known breaking changes in this transition.

**Section sources**
- [oracle_fdw--1.1--1.2.sql:1-6](file://oracle_fdw--1.1--1.2.sql#L1-L6)

### Upgrade from 1.2 to 1.3
Prerequisites:
- Current extension version is 1.2.
- PostgreSQL version is 15 or later.
- Oracle client and PostgreSQL paths are ready for building and linking.
- Function privileges have been captured because `EXECUTE` will be revoked from `PUBLIC`.

Steps:
1. Switch the source tree to the fork if replacing an original repository installation.
2. Back up the installed library.
3. Save current privileges for `oracle_execute`, `oracle_diag`, `oracle_close_connections`, `oracle_fdw_handler`, and `oracle_fdw_validator`.
4. Build the fork with the correct `ORACLE_HOME` and `PG_CONFIG`.
5. Install the fork library and extension files.
6. Restart PostgreSQL.
7. Upgrade the extension:
   - Run `ALTER EXTENSION oracle_fdw UPDATE TO '1.3';`.
   - If the database still has version 1.0 or 1.1, use `ALTER EXTENSION oracle_fdw UPDATE;` to follow the chain.
8. Restore required privileges explicitly.
9. Verify the new functions and privilege state.

Expected changes:
- Addition of `oracle_query`, `oracle_scalar`, `oracle_call`, and `oracle_exec`.
- Revocation of `EXECUTE` from `PUBLIC` on the new functions and on `oracle_execute`.
- Existing foreign data wrapper, handler, validator, and older functions remain unchanged.

**Section sources**
- [oracle_fdw--1.2--1.3.sql:1-39](file://oracle_fdw--1.2--1.3.sql#L1-L39)
- [doc/upgrade-to-fork.md:1-200](file://doc/upgrade-to-fork.md#L1-L200)

## Breaking Changes and Migration Guide

### Privilege Model Change in 1.3
The most important breaking change between 1.2 and 1.3 is the default privilege model for remote execution functions.

Affected objects:
- `oracle_query`
- `oracle_scalar`
- `oracle_call`
- `oracle_exec`
- `oracle_execute`

Behavior:
- Before 1.3, roles could rely on default public privileges for some functions.
- After 1.3, these functions are created with `EXECUTE` revoked from `PUBLIC`.
- Only the owner and explicitly granted roles can call them.

Migration actions:
- Capture current privileges before upgrading.
- After upgrading, grant `EXECUTE` to the specific roles that need access.
- Avoid granting `EXECUTE` broadly unless necessary.

Example migration approach:
1. Before upgrade:
   - Insert current function ACLs into a backup table.
   - Record which roles currently have `EXECUTE` on `oracle_execute`.
2. After upgrade:
   - Restore explicit grants for roles that previously had access.
   - Do not restore broad public access unless your security model requires it.

**Section sources**
- [oracle_fdw--1.2--1.3.sql:1-39](file://oracle_fdw--1.2--1.3.sql#L1-L39)
- [doc/upgrade-to-fork.md:1-200](file://doc/upgrade-to-fork.md#L1-L200)

### Remote Execution Function Usage
The new functions in 1.3 replace ad hoc workarounds for calling remote functions or executing remote queries from PostgreSQL.

| Function | Purpose | Return type | Typical replacement pattern |
|---|---|---|---|
| `oracle_query` | Execute a remote query and return all rows | `SETOF record` | Replace manual database-link-style patterns with a parameterized query and a column definition list. |
| `oracle_scalar` | Execute a remote query and return the first column of the first row | `text` | Replace scalar remote function calls with a bound parameter query. |
| `oracle_call` | Call a remote function that modifies data | `text` | Replace unsafe or unsupported direct DML invocation patterns with a remote function call. |
| `oracle_exec` | Execute an anonymous PL/SQL block | `text` | Replace anonymous PL/SQL blocks without results where a returned value is needed. |

Important constraints:
- `oracle_query` and `oracle_scalar` expect a query that returns results.
- `oracle_call` expects a remote function name and binds arguments to placeholders.
- `oracle_exec` expects an anonymous PL/SQL block and binds arguments to placeholders.
- All four functions require explicit privileges after upgrade.

**Section sources**
- [oracle_fdw--1.2--1.3.sql:1-39](file://oracle_fdw--1.2--1.3.sql#L1-L39)
- [README.oracle_fdw:1-200](file://README.oracle_fdw#L1-L200)

## Dependency Analysis
The upgrade process depends on three layers:

1. **Extension control layer**: `oracle_fdw.control` defines the default version and module path.
2. **SQL migration layer**: Incremental scripts define the differences between versions.
3. **C library layer**: The compiled shared library implements the functions referenced by the SQL scripts.

```mermaid
graph LR
    Control["oracle_fdw.control"] --> SQL10to11["oracle_fdw--1.0--1.1.sql"]
    SQL10to11 --> SQL11to12["oracle_fdw--1.1--1.2.sql"]
    SQL11to12 --> SQL12to13["oracle_fdw--1.2--1.3.sql"]
    SQL12to13 --> Library["oracle_fdw.so"]
    Library --> Functions["C implementations"]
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

## Performance Considerations
While the 1.0-to-1.3 upgrade path itself is mostly catalog and privilege-related, the introduction of remote query functions in 1.3 affects performance planning:

- `oracle_query` materializes results into a tuplestore, keeping memory bounded and allowing cancellation.
- `oracle_scalar` reads only the first row and first column, stopping fetch early.
- Remote query functions execute SQL on the Oracle server, so network latency and remote workload matter.
- The changelog warns that high prefetch values can increase out-of-memory risk.
- When using remote queries, prefer putting row limits into the remote statement if you need to reduce remote work.

Best practices:
- Avoid unnecessary large remote result sets.
- Bind parameters instead of embedding values in dynamic SQL.
- Restrict execution privileges to trusted roles.
- Monitor Oracle session and cursor limits when using remote query functions extensively.

**Section sources**
- [README.oracle_fdw:1-200](file://README.oracle_fdw#L1-L200)
- [CHANGELOG:1-120](file://CHANGELOG#L1-L120)

## Troubleshooting Guide

### PostgreSQL Version Too Old
Symptoms:
- Extension fails to load or upgrade.
- Error messages indicate missing symbols or incompatible binary interfaces.

Resolution:
- Upgrade PostgreSQL to version 15 or later.
- Rebuild the extension against the newer PostgreSQL installation.

**Section sources**
- [CHANGELOG:1-120](file://CHANGELOG#L1-L120)

### Oracle Client Linkage Failure
Symptoms:
- Extension loads but reports a missing Oracle client library.
- Errors mention `libclntsh.so` or equivalent Oracle client libraries.

Resolution:
- Verify that the installed `oracle_fdw.so` links against the expected Oracle client.
- Rebuild with the correct `ORACLE_HOME`.
- Ensure the runtime environment can find the same Oracle client libraries.

**Section sources**
- [doc/upgrade-to-fork.md:1-200](file://doc/upgrade-to-fork.md#L1-L200)

### Missing EXECUTE Privileges After Upgrade
Symptoms:
- Users or roles that previously called `oracle_execute`, `oracle_query`, `oracle_scalar`, `oracle_call`, or `oracle_exec` receive permission errors.

Resolution:
- Check current function privileges.
- Grant `EXECUTE` explicitly to the required roles.
- Avoid restoring broad `PUBLIC` access unless required by your security policy.

**Section sources**
- [oracle_fdw--1.2--1.3.sql:1-39](file://oracle_fdw--1.2--1.3.sql#L1-L39)
- [doc/upgrade-to-fork.md:1-200](file://doc/upgrade-to-fork.md#L1-L200)

### Incorrect Shared Library After Source Tree Change
Symptoms:
- The database sees old functions or the wrong version after switching repositories.

Resolution:
- Replace both the C library and the extension SQL files.
- Restart PostgreSQL.
- Run `ALTER EXTENSION oracle_fdw UPDATE TO '1.3';`.

**Section sources**
- [doc/upgrade-to-fork.md:1-200](file://doc/upgrade-to-fork.md#L1-L200)

### Remote Query Function Errors
Symptoms:
- Errors when calling `oracle_query`, `oracle_scalar`, `oracle_call`, or `oracle_exec`.
- Errors about bind parameters, result types, or unsupported statements.

Resolution:
- Ensure the statement matches the function purpose:
  - Queries for `oracle_query` and `oracle_scalar`.
  - Function calls for `oracle_call`.
  - Anonymous PL/SQL blocks for `oracle_exec`.
- Bind parameters correctly.
- Declare result types for `oracle_query` using a column definition list.
- Review changelog entries for bind placeholder validation and error reporting improvements.

**Section sources**
- [oracle_fdw--1.2--1.3.sql:1-39](file://oracle_fdw--1.2--1.3.sql#L1-L39)
- [README.oracle_fdw:1-200](file://README.oracle_fdw#L1-L200)
- [CHANGELOG:1-120](file://CHANGELOG#L1-L120)

## Rollback Strategies

### Rollback Steps
If an upgrade fails or causes problems, follow these steps:

1. Stop accepting new application connections if the issue affects active transactions.
2. Verify the current extension version and library state.
3. Restore the previous shared library:
   - Replace the installed `oracle_fdw.so` with the backed-up version.
4. Restart PostgreSQL.
5. Optionally downgrade the extension:
   - If the database is at 1.3 but should be at 1.2, run `ALTER EXTENSION oracle_fdw UPDATE TO '1.2';`.
   - If the database is at 1.2 but should be at 1.1, run `ALTER EXTENSION oracle_fdw UPDATE TO '1.1';`.
   - If the database is at 1.1 but should be at 1.0, run `ALTER EXTENSION oracle_fdw UPDATE TO '1.0';`.
6. Restore function privileges from the pre-upgrade backup.
7. Test critical queries and remote execution paths.

### Catalog Restoration Techniques
Use these techniques to verify and restore catalog state:

- Compare `pg_extension.extversion` before and after rollback.
- Compare `pg_proc.proacl` or related privilege views for extension functions.
- Use `oracle_diag()` to confirm the extension and client versions.
- Validate that foreign servers and foreign tables still connect successfully.

### Data Integrity Verification
After rollback:

1. Run representative SELECT queries against Oracle-backed foreign tables.
2. Test INSERT, UPDATE, and DELETE operations where applicable.
3. Verify that remote query functions behave as expected under the restored library.
4. Check Oracle-side connection and cursor limits if heavy remote query usage is involved.
5. Review application logs for changed error messages caused by the different extension versions.

**Section sources**
- [doc/upgrade-to-fork.md:1-200](file://doc/upgrade-to-fork.md#L1-L200)
- [oracle_fdw--1.2--1.3.sql:1-39](file://oracle_fdw--1.2--1.3.sql#L1-L39)
- [CHANGELOG:1-120](file://CHANGELOG#L1-L120)

## Conclusion
The upgrade path from Oracle FDW version 1.0 through 1.3 is incremental and well-defined:

- 1.0 to 1.1 adds diagnostic capabilities.
- 1.1 to 1.2 adds arbitrary non-result SQL execution.
- 1.2 to 1.3 adds powerful remote query functions and tightens privileges by revoking public access.

The safest upgrade procedure combines library replacement, PostgreSQL restart, controlled extension upgrade, privilege auditing, and explicit privilege restoration. Always back up the shared library and current function privileges before changing versions, especially when moving to 1.3. For production systems, prefer rebuilding the fork in a separate directory and validating the upgrade against a staging environment before applying it to production databases.