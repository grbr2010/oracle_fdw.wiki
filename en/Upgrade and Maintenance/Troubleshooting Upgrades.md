# Troubleshooting Upgrades

<cite>
**Referenced Files in This Document**
- [doc/upgrade-to-fork.md](file://doc/upgrade-to-fork.md)
- [oracle_fdw--1.2--1.3.sql](file://oracle_fdw--1.2--1.3.sql)
- [oracle_fdw.control](file://oracle_fdw.control)
- [README.oracle_fdw](file://README.oracle_fdw)
- [Makefile](file://Makefile)
- [CHANGELOG](file://CHANGELOG)
- [expected/oracle_fdw.out](file://expected/oracle_fdw.out)
- [expected/oracle_fdw_1.out](file://expected/oracle_fdw_1.out)
- [expected/oracle_fdw_2.out](file://expected/oracle_fdw_2.out)
- [expected/oracle_fdw_3.out](file://expected/oracle_fdw_3.out)
- [oracle_fdw.c](file://oracle_fdw.c)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Upgrade Scope and Upgrade State](#upgrade-scope-and-upgrade-state)
3. [Pre-Upgrade Preparation](#pre-upgrade-preparation)
4. [Common Failure Scenarios](#common-failure-scenarios)
5. [Diagnostic Procedures Using PostgreSQL System Catalogs](#diagnostic-procedures-using-postgresql-system-catalogs)
6. [Error Message Interpretation](#error-message-interpretation)
7. [Connection-Related Issues Post-Upgrade](#connection-related-issues-post-upgrade)
8. [Recovery Procedures for Partially Completed Upgrades](#recovery-procedures-for-partially-completed-upgrades)
9. [Testing Strategies to Validate Successful Upgrades](#testing-strategies-to-validate-successful-upgrades)
10. [When to Seek Community Support](#when-to-seek-community-support)
11. [Conclusion](#conclusion)

## Introduction
This document provides upgrade-focused troubleshooting guidance for Oracle FDW deployments on the forked `feature/oracle-query` branch. It covers extension version changes from 1.2 to 1.3, shared library replacement, privilege revocation, catalog state inspection, error diagnosis, connection behavior changes, rollback procedures, and validation strategies.

The fork introduces four new functions — `oracle_query`, `oracle_scalar`, `oracle_call`, and `oracle_exec` — and revokes default `EXECUTE` privileges from `PUBLIC` for those functions and for `oracle_execute`. The C library is replaced separately from the SQL extension objects, so both parts must be updated together.

**Section sources**
- [doc/upgrade-to-fork.md:1-30](file://doc/upgrade-to-fork.md#L1-L30)
- [README.oracle_fdw:1-40](file://README.oracle_fdw#L1-L40)
- [CHANGELOG:1-70](file://CHANGELOG#L1-L70)

## Upgrade Scope and Upgrade State
An upgrade has two independent parts:

| Part | What changes | Why it matters |
|---|---|---|
| Shared library | `oracle_fdw.so` is rebuilt and installed into the PostgreSQL package library directory | Backend processes load this library at startup; a restart is required |
| Extension SQL objects | Version changes from 1.2 to 1.3 via `ALTER EXTENSION ... UPDATE TO '1.3'` | Creates the four new functions and revokes `EXECUTE` from `PUBLIC` |

The control file declares the default extension version as 1.3, and the Makefile installs the migration script `oracle_fdw--1.2--1.3.sql` along with earlier migration scripts.

```mermaid
flowchart TD
    Start["Existing deployment<br/>oracle_fdw 1.2"] --> Build["Build fork source<br/>with correct ORACLE_HOME and PG_CONFIG"]
    Build --> InstallLibrary["Install oracle_fdw.so"]
    InstallLibrary --> Restart["Restart PostgreSQL backend"]
    Restart --> UpdateExtension["ALTER EXTENSION oracle_fdw UPDATE TO '1.3'"]
    UpdateExtension --> FunctionsCreated["Create oracle_query,<br/>oracle_scalar,<br/>oracle_call,<br/>oracle_exec"]
    FunctionsCreated --> PrivilegesRevoked["REVOKE EXECUTE FROM PUBLIC<br/>on new functions and oracle_execute"]
    PrivilegesRevoked --> Verify["Verify extversion, diag output,<br/>function privileges, and functional queries"]
```

**Diagram sources**
- [oracle_fdw.control:1-4](file://oracle_fdw.control#L1-L4)
- [Makefile:1-12](file://Makefile#L1-L12)
- [oracle_fdw--1.2--1.3.sql:1-39](file://oracle_fdw--1.2--1.3.sql#L1-L39)
- [doc/upgrade-to-fork.md:90-170](file://doc/upgrade-to-fork.md#L90-L170)

**Section sources**
- [doc/upgrade-to-fork.md:1-30](file://doc/upgrade-to-fork.md#L1-L30)
- [oracle_fdw.control:1-4](file://oracle_fdw.control#L1-L4)
- [Makefile:1-12](file://Makefile#L1-L12)

## Pre-Upgrade Preparation
Before replacing the library or updating the extension, prepare backups and capture current privilege state.

### Backup the existing shared library
The installation overwrites `oracle_fdw.so` in place. Keep a copy so rollback can restore the original binary.

### Save current function privileges
The upgrade revokes `EXECUTE` from `PUBLIC` on `oracle_execute` and the four new functions. If roles previously relied on default privileges, they will lose access unless you record and later restore them.

Use the backup procedure described in the upgrade documentation to store current ACL information before upgrading. After the upgrade, only explicitly granted roles retain access unless you restore `PUBLIC` grants.

### Verify prerequisites
- Confirm that `ORACLE_HOME` points to the Oracle client used by the PostgreSQL server.
- Confirm that `PG_CONFIG` points to the PostgreSQL installation being upgraded.
- Confirm that the built library links against the expected Oracle client using `ldd`.

**Section sources**
- [doc/upgrade-to-fork.md:40-88](file://doc/upgrade-to-fork.md#L40-L88)
- [doc/upgrade-to-fork.md:100-116](file://doc/upgrade-to-fork.md#L100-L116)

## Common Failure Scenarios
The most common upgrade failures fall into these categories.

### Library mismatch or missing Oracle client symbols
If the built `oracle_fdw.so` does not link against the same Oracle client loaded at runtime, the extension may fail to load with errors about a missing `libclntsh.so`.

**Likely causes:**
- Wrong `ORACLE_HOME` during build.
- Different Oracle client versions between build time and runtime.
- Missing Oracle client libraries on the server.

**Resolution:**
- Rebuild with the correct `ORACLE_HOME`.
- Check library linkage with `ldd`.
- Ensure the runtime environment loads the intended Oracle client.

**Section sources**
- [doc/upgrade-to-fork.md:116-132](file://doc/upgrade-to-fork.md#L116-L132)
- [Makefile:13-25](file://Makefile#L13-L25)

### Server restart skipped after library replacement
The shared library is loaded per backend. A configuration reload is insufficient; the PostgreSQL server must be restarted.

**Symptoms:**
- New functions are not available.
- Existing behavior still reflects the old library.
- Errors appear only after some backends are reused.

**Resolution:**
- Restart the PostgreSQL server.
- Avoid relying on `pg_reload_conf()` alone after replacing the shared library.

**Section sources**
- [doc/upgrade-to-fork.md:132-142](file://doc/upgrade-to-fork.md#L132-L142)

### Extension version update fails because intermediate versions are missing
PostgreSQL follows migration scripts in order. If a database is still at version 1.0 or 1.1, use `ALTER EXTENSION oracle_fdw UPDATE;` without `TO '1.3'` so PostgreSQL applies the migration chain.

**Resolution:**
- Run `ALTER EXTENSION oracle_fdw UPDATE;` for older databases.
- Use `ALTER EXTENSION oracle_fdw UPDATE TO '1.3';` when the database is already at version 1.2.

**Section sources**
- [doc/upgrade-to-fork.md:142-158](file://doc/upgrade-to-fork.md#L142-L158)

### Privilege regression after upgrade
After upgrade, `EXECUTE` is revoked from `PUBLIC` for `oracle_execute`, `oracle_query`, `oracle_scalar`, `oracle_call`, and `oracle_exec`. Roles that previously had implicit access may fail with permission errors.

**Resolution:**
- Restore `PUBLIC` grants only for functions that originally had default privileges.
- Grant explicit `EXECUTE` to application roles that need access.
- Remove the privilege backup table when no longer needed.

**Section sources**
- [doc/upgrade-to-fork.md:18-30](file://doc/upgrade-to-fork.md#L18-L30)
- [doc/upgrade-to-fork.md:201-240](file://doc/upgrade-to-fork.md#L201-L240)
- [oracle_fdw--1.2--1.3.sql:31-39](file://oracle_fdw--1.2--1.3.sql#L31-L39)

### Version conflict between old library and new extension SQL
Installing only the library leaves the database without the four new functions. Updating only the extension leaves the server running the old code. Both parts must be updated.

**Resolution:**
- Install the new library first.
- Restart PostgreSQL.
- Update the extension to 1.3.
- Verify `extversion` and `oracle_diag()`.

**Section sources**
- [doc/upgrade-to-fork.md:1-30](file://doc/upgrade-to-fork.md#L1-L30)

## Diagnostic Procedures Using PostgreSQL System Catalogs
Use these diagnostic checks to determine upgrade state and detect inconsistencies.

### Check extension version
Run this query in every database where `oracle_fdw` is installed:

```sql
SELECT extname, extversion FROM pg_extension WHERE extname = 'oracle_fdw';
```

Expected result after a successful upgrade is version 1.3.

### Inspect function ownership and privileges
Check whether the new functions exist and whether `PUBLIC` has been revoked:

```sql
SELECT proname, proowner, proacl
FROM pg_proc
WHERE proname LIKE 'oracle_%'
ORDER BY proname;
```

The upgrade script revokes all privileges from `PUBLIC` on the four new functions and on `oracle_execute`.

### Check foreign data wrapper metadata
Confirm that the foreign data wrapper and its handler/validator are intact:

```sql
SELECT fdwname, fdwhandler, fdwvalidator
FROM pg_foreign_data_wrapper
WHERE fdwname = 'oracle_fdw';
```

### Inspect foreign servers and user mappings
Authentication and connection problems often originate here:

```sql
SELECT srvname, srvoptions FROM pg_foreign_server ORDER BY srvname;
SELECT umuser, srvid, umoptions FROM pg_user_mapping ORDER BY umuser, srvid;
```

### Check Oracle environment variables through diagnostics
For superusers, `oracle_diag()` without arguments can show selected Oracle environment variables such as `ORACLE_HOME`, `ORACLE_SID`, `TNS_ADMIN`, `TWO_TASK`, and `LDAP_ADMIN`. With a foreign server name, it also reports the remote Oracle server version.

```sql
SELECT oracle_diag();
SELECT oracle_diag('your_foreign_server_name');
```

### Validate that the new functions are callable
Functional validation should include a simple read-only call:

```sql
SELECT * FROM oracle_scalar('your_foreign_server', 'SELECT 1 FROM dual');
```

**Section sources**
- [doc/upgrade-to-fork.md:240-260](file://doc/upgrade-to-fork.md#L240-L260)
- [oracle_fdw.c:667-755](file://oracle_fdw.c#L667-L755)
- [README.oracle_fdw:100-180](file://README.oracle_fdw#L100-L180)

## Error Message Interpretation
This section maps observed upgrade- and post-upgrade errors to likely causes and solutions.

### Extension downgrade is not supported
**Error example:**
`ERROR: extension "oracle_fdw" has no update path from version "1.3" to version "1.2"`

**Cause:**
There is no downgrade script. `ALTER EXTENSION` cannot lower the version.

**Resolution:**
Follow the documented rollback procedure: remove the new functions from the extension, drop the functions, restore `PUBLIC` privileges on `oracle_execute`, manually set the extension version back to 1.2, replace the library, and restart.

**Section sources**
- [doc/upgrade-to-fork.md:260-316](file://doc/upgrade-to-fork.md#L260-L316)

### Embedded NUL byte in returned values
**Error example:**
`the value returned by the remote server contains an embedded NUL byte`

**Cause:**
The new library rejects embedded NUL bytes instead of silently truncating values at the first NUL.

**Resolution:**
- Clean or sanitize the offending column on the Oracle side.
- Use `REPLACE` or `CAST` on the remote server to remove or convert the NUL character.
- Consider changing the column mapping if the column intentionally contains binary data that should be handled differently.

**Section sources**
- [oracle_fdw.c:822-833](file://oracle_fdw.c#L822-L833)
- [CHANGELOG:1-40](file://CHANGELOG#L1-L40)

### Active transaction prevents closing connections
**Error example:**
`connections with an active transaction cannot be closed`
Hint: `The transaction that modified Oracle data must be closed first.`

**Cause:**
`oracle_close_connections()` refuses to close cached Oracle sessions while the current transaction has modified Oracle data.

**Resolution:**
- Commit or roll back the transaction before calling `oracle_close_connections()`.
- Avoid mixing DML operations on Oracle tables with manual connection cleanup in the same transaction.

**Section sources**
- [oracle_fdw.c:654-670](file://oracle_fdw.c#L654-L670)

### Remote statement rejected as non-query
**Error examples:**
- `remote statement is not a query; use oracle_execute or oracle_exec for statements without results`
- `ORA-14551: cannot perform a DML operation inside a query`

**Cause:**
`oracle_query` and `oracle_scalar` require statements that return a result. DML, DDL, and PL/SQL blocks must use other functions.

**Resolution:**
- Use `oracle_execute` for statements without result rows.
- Use `oracle_call` for remote functions that modify data.
- Use `oracle_exec` for anonymous PL/SQL blocks that assign a result to `:p0`.

**Section sources**
- [expected/oracle_fdw.out:1097-1115](file://expected/oracle_fdw.out#L1097-L1115)
- [expected/oracle_fdw.out:1447-1449](file://expected/oracle_fdw.out#L1447-L1449)
- [oracle_fdw--1.2--1.3.sql:1-30](file://oracle_fdw--1.2--1.3.sql#L1-L30)

### Bind placeholder mismatches
**Error examples:**
- `the remote query uses the bind placeholder :2, but not enough bind parameters were supplied`
- `the number of bind variables in the remote query (1) does not match the number of parameters (2)`
- `the remote query uses the named bind placeholder :foo; only the positional bind placeholders :1, :2, ... are supported`
- `the bind placeholders in the remote query are not consecutive; the bind placeholder :1 is missing`

**Cause:**
Dynamic query functions validate positional, consecutive bind placeholders and cross-check their count against the supplied parameter array.

**Resolution:**
- Use `:1`, `:2`, and so on.
- Ensure the number of parameters matches the number of placeholders.
- Do not rely on named placeholders like `:foo`.

**Section sources**
- [expected/oracle_fdw.out:1106-1115](file://expected/oracle_fdw.out#L1106-L1115)
- [CHANGELOG:1-70](file://CHANGELOG#L1-L70)

### PL/SQL block validation errors
**Error examples:**
- `the PL/SQL block does not assign a value to the bind placeholder :p0`
- `the PL/SQL block uses the named bind placeholder :p00; only the positional bind placeholders :p0, :p1, ... are supported`
- `the number of bind variables in the PL/SQL block (1) does not match the number of parameters (2)`

**Cause:**
`oracle_exec` requires an OUT bind variable named `:p0` and validates positional bind placeholders.

**Resolution:**
- Assign the result to `:p0`.
- Use `:p1`, `:p2`, etc., for input arguments.
- Match the number of bind variables to the number of supplied arguments.

**Section sources**
- [expected/oracle_fdw.out:1383-1399](file://expected/oracle_fdw.out#L1383-L1399)
- [expected/oracle_fdw.out:1437-1441](file://expected/oracle_fdw.out#L1437-L1441)

### READ ONLY transaction restrictions
**Error examples:**
- `may not perform insert, delete, update operation inside a READ ONLY transaction`

**Cause:**
Oracle rejects DML when the session or transaction is configured as read-only.

**Resolution:**
- Ensure the PostgreSQL session is not forced read-only when Oracle DML is required.
- Review server options and session settings around calls that modify Oracle data.

**Section sources**
- [expected/oracle_fdw.out:244-245](file://expected/oracle_fdw.out#L244-L245)
- [oracle_fdw.c:757-760](file://oracle_fdw.c#L757-L760)

### User mapping or authentication failures
**Error example:**
`user mapping not found for user "duff", server "oracle"`

**Cause:**
The PostgreSQL user executing the query does not have a matching user mapping for the target foreign server.

**Resolution:**
- Create or alter the user mapping for the current PostgreSQL role.
- Verify `pg_user_mapping` entries.
- Test connectivity using the same credentials used by the mapping.

**Section sources**
- [expected/oracle_fdw.out:885](file://expected/oracle_fdw.out#L885)
- [README.oracle_fdw:60-120](file://README.oracle_fdw#L60-L120)

### Column definition list mismatches
**Error examples:**
- `remote query returned 2 columns, but the column definition list has 1`
- `column "nc" (142) of foreign table "badtypes" cannot be converted to or from Oracle data type (3)`

**Cause:**
The declared result shape does not match the remote result, or the PostgreSQL column type cannot represent the Oracle type.

**Resolution:**
- Align the column definition list with the actual remote query result.
- Adjust column types to match Oracle data.
- For LOBs and large values, review size limits and conversion behavior introduced in the new library.

**Section sources**
- [expected/oracle_fdw.out:1242-1246](file://expected/oracle_fdw.out#L1242-L1246)
- [expected/oracle_fdw.out:804-807](file://expected/oracle_fdw.out#L804-L807)

## Connection-Related Issues Post-Upgrade
Upgrading changes how connections, transactions, cursors, and NLS settings behave.

### Stale connection pools and cached sessions
The library keeps statement handles in the session and tracks per-connection DML state. Cached sessions remain open until transaction boundaries clear them.

**Symptoms:**
- Errors persist across multiple queries in the same session.
- Cursor exhaustion appears less frequently after repeated failed calls, but sessions still retain resources until transaction end.
- `oracle_close_connections()` fails while a transaction is active.

**Resolution:**
- Commit or roll back transactions before closing connections.
- Use `oracle_close_connections()` outside multi-statement transactions.
- Be aware that connection state is tied to PostgreSQL backend sessions, not just logical transactions.

**Section sources**
- [doc/upgrade-to-fork.md:260-290](file://doc/upgrade-to-fork.md#L260-L290)
- [oracle_fdw.c:654-670](file://oracle_fdw.c#L654-L670)
- [oracle_fdw.c:862-870](file://oracle_fdw.c#L862-L870)

### Authentication failures after privilege revocation
Roles that previously called `oracle_execute`, `oracle_query`, `oracle_scalar`, `oracle_call`, or `oracle_exec` under default `PUBLIC` privileges may now receive permission errors.

**Resolution:**
- Identify roles that had access before the upgrade.
- Restore `PUBLIC` grants only where appropriate.
- Prefer explicit role grants for production security.

**Section sources**
- [doc/upgrade-to-fork.md:18-30](file://doc/upgrade-to-fork.md#L18-L30)
- [doc/upgrade-to-fork.md:201-240](file://doc/upgrade-to-fork.md#L201-L240)
- [oracle_fdw--1.2--1.3.sql:31-39](file://oracle_fdw--1.2--1.3.sql#L31-L39)

### NLS setting mismatches
The wrapper supports the `nls_lang` option at the foreign data wrapper level. Environment variables exposed by `oracle_diag()` include Oracle connection environment variables that affect localization and encoding.

**Symptoms:**
- Incorrect date, time, or numeric formatting.
- Character encoding issues.
- Differences between environments when `ORACLE_HOME`, `ORACLE_SID`, `TNS_ADMIN`, `TWO_TASK`, or `LDAP_ADMIN` differ.

**Resolution:**
- Set `nls_lang` appropriately on the foreign data wrapper or foreign server.
- Compare Oracle environment variables reported by `oracle_diag()` between working and failing environments.
- Validate that the PostgreSQL timezone handling aligns with Oracle session time zone settings when needed.

**Section sources**
- [oracle_fdw.c:180-230](file://oracle_fdw.c#L180-L230)
- [oracle_fdw.c:690-755](file://oracle_fdw.c#L690-L755)
- [README.oracle_fdw:100-180](file://README.oracle_fdw#L100-L180)

### Transaction and subtransaction behavior changes
The new library tracks whether a transaction has modified Oracle data per connection and improves savepoint handling. Rollback to a savepoint now correctly rolls back remote DML even when the first Oracle call occurs inside a subtransaction.

**Impact:**
- Previously, certain subtransaction abort paths could leave remote DML inconsistent.
- Per-connection tracking avoids stale global flags after a remote transaction ends.

**Resolution:**
- Review applications that rely on implicit commit behavior or assume global DML state.
- Test rollback to savepoints after upgrade.
- Monitor cursor usage and transaction boundaries closely during migration.

**Section sources**
- [CHANGELOG:1-40](file://CHANGELOG#L1-L40)
- [doc/upgrade-to-fork.md:260-290](file://doc/upgrade-to-fork.md#L260-L290)
- [oracle_fdw.c:6615-6630](file://oracle_fdw.c#L6615-L6630)
- [oracle_fdw.c:7077-7100](file://oracle_fdw.c#L7077-L7100)

## Recovery Procedures for Partially Completed Upgrades
Use these step-by-step recovery paths depending on which stage failed.

### Scenario A: Library installed, but extension not yet updated
**Symptoms:**
- New functions do not exist.
- `extversion` remains below 1.3.

**Steps:**
1. Confirm the library was installed successfully.
2. Restart PostgreSQL.
3. Run `ALTER EXTENSION oracle_fdw UPDATE TO '1.3';`.
4. If the database is at version 1.0 or 1.1, run `ALTER EXTENSION oracle_fdw UPDATE;`.
5. Verify privileges and test a basic query.

**Section sources**
- [doc/upgrade-to-fork.md:132-158](file://doc/upgrade-to-fork.md#L132-L158)

### Scenario B: Extension updated, but privileges revoked unexpectedly
**Symptoms:**
- Queries succeed initially but roles lose access after upgrade.
- Permission errors appear for `oracle_execute` or the new functions.

**Steps:**
1. Query `pg_proc` to inspect `proacl` for affected functions.
2. Restore `PUBLIC` grants only for functions that originally had default privileges.
3. Grant explicit `EXECUTE` to application roles.
4. Drop the privilege backup table after restoration.

**Section sources**
- [doc/upgrade-to-fork.md:201-240](file://doc/upgrade-to-fork.md#L201-L240)

### Scenario C: Full rollback to original version
**Prerequisites:**
- Original library backup exists.
- You understand that there is no downgrade script.

**Steps:**
1. Remove the new functions from the extension:
   - `ALTER EXTENSION oracle_fdw DROP FUNCTION oracle_query(name, text, text[]);`
   - `ALTER EXTENSION oracle_fdw DROP FUNCTION oracle_scalar(name, text, text[]);`
   - `ALTER EXTENSION oracle_fdw DROP FUNCTION oracle_call(name, text, text[]);`
   - `ALTER EXTENSION oracle_fdw DROP FUNCTION oracle_exec(name, text, text[]);`
2. Drop the functions themselves.
3. Restore `EXECUTE` on `oracle_execute` to `PUBLIC`.
4. Manually set the extension version back to 1.2.
5. Replace `oracle_fdw.so` with the backed-up original library.
6. Restart PostgreSQL.
7. Optionally restore the original `oracle_fdw.control` and SQL scripts.

**Important note:**
Dropping a function without first removing it from the extension fails with an error indicating that the extension requires the function.

**Section sources**
- [doc/upgrade-to-fork.md:260-316](file://doc/upgrade-to-fork.md#L260-L316)

### Scenario D: Mixed database states
**Symptoms:**
- Some databases are at 1.2, others at 1.3, or some never received the library update.

**Steps:**
1. List extensions across databases.
2. Update each database individually.
3. Restart the server once after library installation.
4. Apply extension updates per database.
5. Restore privileges per database.
6. Run functional tests per database.

**Section sources**
- [doc/upgrade-to-fork.md:142-158](file://doc/upgrade-to-fork.md#L142-L158)
- [doc/upgrade-to-fork.md:240-260](file://doc/upgrade-to-fork.md#L240-L260)

## Testing Strategies to Validate Successful Upgrades
Validation should cover catalog state, privilege state, environment diagnostics, and functional behavior.

### Catalog validation
- Confirm `extversion = '1.3'`.
- Confirm the four new functions exist.
- Confirm `EXECUTE` is revoked from `PUBLIC` unless explicitly restored.
- Confirm foreign data wrapper, servers, and user mappings are intact.

### Diagnostics validation
- Call `oracle_diag()` and verify it reports the fork version string and Oracle client version.
- Call `oracle_diag('foreign_server')` to confirm remote server visibility.
- Compare Oracle environment variables between environments if connectivity differs.

### Functional validation
- Execute a simple scalar query: `SELECT * FROM oracle_scalar('server', 'SELECT 1 FROM dual');`.
- Test read queries through `oracle_query` with a declared result type.
- Test write operations through `oracle_call` or `oracle_exec` as appropriate.
- Test transaction boundaries, including rollback to savepoint.
- Test `oracle_close_connections()` outside an active transaction.

### Regression testing
The repository includes regression test inputs and expected outputs. Use the standard PostgreSQL regression runner to compare actual output against expected files.

**Section sources**
- [doc/upgrade-to-fork.md:240-260](file://doc/upgrade-to-fork.md#L240-L260)
- [Makefile:1-12](file://Makefile#L1-L12)
- [expected/oracle_fdw.out:1097-1115](file://expected/oracle_fdw.out#L1097-L1115)
- [expected/oracle_fdw.out:1383-1449](file://expected/oracle_fdw.out#L1383-L1449)

## When to Seek Community Support
Seek help when:
- The extension cannot be upgraded past a specific version and no migration path exists.
- Library linkage fails despite correct `ORACLE_HOME` and `PG_CONFIG`.
- Authentication works in one environment but fails after upgrade due to unexpected privilege or environment differences.
- Data conversion errors occur for LOBs, large strings, or unusual Oracle types.
- Subtransaction rollback behavior differs from expectations after upgrade.
- Rollback steps fail because function dependencies prevent dropping functions.

### Information to gather
Provide the following when reporting an issue:
- PostgreSQL version and distribution.
- Current and target `oracle_fdw` versions.
- Output of `SELECT extname, extversion FROM pg_extension WHERE extname = 'oracle_fdw';`.
- Output of `SELECT oracle_diag();`.
- Foreign server and user mapping definitions from `pg_foreign_server` and `pg_user_mapping`.
- Function privilege information from `pg_proc` for affected functions.
- Exact error messages, including detail lines.
- Whether the failure occurs before or after restarting PostgreSQL.
- Whether the failure occurs in a fresh session or an existing backend.
- Relevant regression test output if applicable.

**Section sources**
- [doc/upgrade-to-fork.md:240-260](file://doc/upgrade-to-fork.md#L240-L260)
- [expected/oracle_fdw.out:244-245](file://expected/oracle_fdw.out#L244-L245)
- [expected/oracle_fdw.out:1097-1115](file://expected/oracle_fdw.out#L1097-L1115)
- [expected/oracle_fdw.out:1383-1449](file://expected/oracle_fdw.out#L1383-L1449)

## Conclusion
Successful upgrades of Oracle FDW on this fork require coordinated updates of both the shared library and the extension SQL objects. The most important operational risks are library mismatches, missing server restarts, incomplete extension migrations, privilege regressions, and connection or NLS state differences. Use system catalog queries and `oracle_diag()` to diagnose state, apply the documented rollback procedure when necessary, and validate with both catalog checks and functional regression tests.