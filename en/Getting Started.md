# Getting Started

<cite>
**Referenced Files in This Document**
- [README.oracle_fdw](file://README.oracle_fdw)
- [Makefile](file://Makefile)
- [oracle_fdw.control](file://oracle_fdw.control)
- [sql/oracle_fdw.sql](file://sql/oracle_fdw.sql)
- [doc/usage-examples.md](file://doc/usage-examples.md)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [System Requirements](#system-requirements)
3. [Install Oracle Call Interface and Client Libraries](#install-oracle-call-interface-and-client-libraries)
4. [Build and Install oracle_fdw](#build-and-install-oracle_fdw)
5. [Initial PostgreSQL Configuration](#initial-postgresql-configuration)
6. [First Successful Connection](#first-successful-connection)
7. [Basic Foreign Tables and Queries](#basic-foreign-tables-and-queries)
8. [Common Installation Pitfalls](#common-installation-pitfalls)
9. [Troubleshooting Connection Failures](#troubleshooting-connection-failures)
10. [Quick Validation Checklist](#quick-validation-checklist)

## Introduction
This guide helps you install the Oracle FDW extension and make your first successful connection to an Oracle database from PostgreSQL. It is aimed at beginners who need a clear path, while also giving experienced DBAs a concise checklist for validating their environment.

The Oracle FDW extension creates a foreign data wrapper that lets PostgreSQL read and modify tables in an Oracle database. The repository supports building on Unix-like systems with `make` and on Windows using Visual Studio, and it requires a compatible Oracle client installation so PostgreSQL can load the Oracle Call Interface.

## System Requirements
Before installing anything, confirm that your environment meets these requirements:

| Component | Requirement | Notes |
|---|---|---|
| PostgreSQL | Version 15 or newer | Older versions are not supported; minor releases such as 15.0 and 15.1 are excluded because of API breaks. Use the latest patch level for your PostgreSQL release. |
| Oracle client | Oracle Call Interface version 11.2 or newer | Required for runtime access to Oracle. The documented lower bound is 11.2, although regression testing in this fork focuses on newer clients. |
| Architecture | PostgreSQL server and Oracle client must have the same bitness | For example, do not mix a 32-bit PostgreSQL server with a 64-bit Oracle client. |
| Build tools (Unix-like) | Compiler, PostgreSQL development headers, PGXS, `pg_config`, Oracle SDK headers | PGXS is used by the default build system. |
| Build tools (Windows) | Microsoft Visual Studio 2013 or later, PostgreSQL headers and libraries, Oracle SDK headers and libraries | Visual Studio 2015 or later may require the Universal CRT SDK if headers such as `sys/types.h` are missing. |
| Extension files | `oracle_fdw.control` and the extension SQL files | These define the extension metadata and objects. |

**Section sources**
- [README.oracle_fdw:574-620](file://README.oracle_fdw#L574-L620)
- [README.oracle_fdw:1100-1435](file://README.oracle_fdw#L1100-L1435)

## Install Oracle Call Interface and Client Libraries
You need an Oracle client installation that provides the Oracle Call Interface headers and shared libraries. You can use either:

- Oracle Instant Client
- A full Oracle Client installation installed through the Oracle Universal Installer

### What Must Be Available
- **Oracle SDK headers**: needed when building the extension from source.
- **Oracle shared library**: loaded at runtime by PostgreSQL. On most non-Windows systems this is linked against the Oracle client shared library; on Windows the loader looks for the Oracle client DLL.
- **Environment variables**: depending on your setup, the PostgreSQL server process must be able to locate the Oracle client. Common variables include `ORACLE_HOME`, `TNS_ADMIN`, `TWO_TASK`, or `ORACLE_SID`.

### Where the Build System Looks for Libraries
The Makefile attempts to find standard Instant Client paths and also uses `ORACLE_HOME` to configure include and link locations. It selects the appropriate Oracle shared library name based on the platform:

- On Windows and Cygwin, the expected shared object is the Oracle client DLL.
- On other platforms, the expected shared object is the Oracle client shared library.

```mermaid
flowchart TD
    Start["Start build"] --> CheckPlatform{"Platform?"}
    CheckPlatform -->|Windows or Cygwin| LinkWin["Link Oracle client DLL"]
    CheckPlatform -->|Other Unix-like| LinkUnix["Link Oracle client shared library"]
    LinkWin --> Paths["Search ORACLE_HOME and standard Instant Client paths"]
    LinkUnix --> Paths
    Paths --> Build["Build oracle_fdw shared library"]
    Build --> Runtime["PostgreSQL loads Oracle client at runtime"]
```

**Diagram sources**
- [Makefile:1-42](file://Makefile#L1-L42)

### Practical Tips
- If you are using Instant Client ZIP files, ensure the required symlink exists for the shared library file when necessary.
- Confirm that the PostgreSQL server process can find the Oracle client at runtime. On Linux, this often means setting `LD_LIBRARY_PATH` or configuring `/etc/ld.so.conf`.
- Ensure all required Oracle environment variables are set in the environment of the PostgreSQL server process.

**Section sources**
- [README.oracle_fdw:1100-1180](file://README.oracle_fdw#L1100-L1180)
- [README.oracle_fdw:1180-1230](file://README.oracle_fdw#L1180-L1230)
- [Makefile:1-42](file://Makefile#L1-L42)

## Build and Install oracle_fdw

### Unix-like Systems
Use the standard PostgreSQL extension build flow.

1. Install PostgreSQL development headers and PGXS.
2. Install Oracle SDK headers.
3. Set `ORACLE_HOME` to point to your Oracle client installation.
4. Confirm `pg_config` is available in your PATH.
5. Unpack the oracle_fdw source and enter its directory.
6. Run:
   - `make`
   - `make install`
7. If you are building inside a PostgreSQL source tree instead of using PGXS, run:
   - `make NO_PGXS=1`

The Makefile defines the module, objects, extension scripts, documentation, and regression test names, and it includes PGXS unless `NO_PGXS` is set.

### Windows Systems
Use the provided Visual Studio solution.

1. Install Microsoft Visual Studio 2013 or later.
2. Obtain PostgreSQL headers and libraries from your PostgreSQL installation.
3. Obtain Oracle headers and libraries from the Oracle SDK package.
4. Open the solution file under the `msvc` directory.
5. Either build in the IDE or run `msbuild` from a Visual Studio command prompt with:
   - `Configuration` set to `Debug` or `Release`
   - `Platform` set to `Win32` or `x64`
   - `OracleClient` pointing to your Oracle Client or SDK path
   - `PostgreSQL` pointing to your PostgreSQL installation path
6. After the build, copy the generated `oracle_fdw.dll` into the PostgreSQL library directory.
7. Copy `oracle_fdw.control` and the extension SQL files into the PostgreSQL `extension` subdirectory.
8. Find the correct directories with:
   - `pg_config --libdir`
   - `pg_config --sharedir`

If Visual Studio 2015 or later reports missing headers such as `sys/types.h`, install the Universal CRT SDK.

**Section sources**
- [README.oracle_fdw:1180-1280](file://README.oracle_fdw#L1180-L1280)
- [Makefile:1-42](file://Makefile#L1-L42)

## Initial PostgreSQL Configuration

### Step 1: Verify the Shared Library Is Installed
The extension control file declares the shared library module path and default version. Before creating the extension, confirm that:

- `oracle_fdw` shared library is installed in the PostgreSQL library directory.
- `oracle_fdw.control` and the SQL files are installed in the PostgreSQL extension directory.

```mermaid
flowchart TD
    CheckLib["Check PostgreSQL library directory"] --> FoundLib{"oracle_fdw shared library present?"}
    FoundLib -->|No| FixLib["Copy shared library to libdir"]
    FoundLib -->|Yes| CheckControl["Check extension directory"]
    CheckControl --> FoundControl{"control and SQL files present?"}
    FoundControl -->|No| FixControl["Copy control and SQL files to share/extension"]
    FoundControl -->|Yes| Ready["Ready to create extension"]
```

**Diagram sources**
- [oracle_fdw.control:1-4](file://oracle_fdw.control#L1-L4)
- [README.oracle_fdw:1230-1260](file://README.oracle_fdw#L1230-L1260)

### Step 2: Load the Extension
Connect to PostgreSQL as a superuser and create the extension:

```sql
CREATE EXTENSION oracle_fdw;
```

Creating the extension registers the `oracle_fdw` foreign data wrapper and installs the extension functions. In this fork, functions such as `oracle_execute`, `oracle_query`, `oracle_scalar`, `oracle_call`, and `oracle_exec` are revoked from `PUBLIC` after creation or upgrade, so you may need to grant `EXECUTE` explicitly to roles that will call them.

### Step 3: Create a Foreign Server
Create a foreign server named however you prefer. The required option is `dbserver`, which holds the Oracle connection string. An empty value means a local BEQUEATH connection, which is useful for testing when the Oracle client is configured locally.

Example pattern:

```sql
CREATE SERVER my_oracle FOREIGN DATA WRAPPER oracle_fdw
    OPTIONS (dbserver '//db.example.com:1521/ORCLPDB1');
```

For a local BEQUEATH connection, use an empty string for `dbserver` and ensure the Oracle client environment (`TWO_TASK`, or `ORACLE_HOME` and `ORACLE_SID`) is configured for the PostgreSQL server process.

### Step 4: Create a User Mapping
A user mapping binds a PostgreSQL role to an Oracle account. At minimum, supply the Oracle username and password:

```sql
CREATE USER MAPPING FOR CURRENT_USER SERVER my_oracle
    OPTIONS (user 'orauser', password 'orapwd');
```

If you prefer external authentication and do not want to store the Oracle password in PostgreSQL, set the Oracle user option to an empty string and configure external authentication externally.

### Step 5: Grant Access to Application Roles
After creating the extension, grant `USAGE` on the foreign server to roles that should be allowed to use it, and grant `EXECUTE` on the dynamic query functions only to roles that need them.

```sql
GRANT USAGE ON FOREIGN SERVER my_oracle TO app_role;

GRANT EXECUTE ON FUNCTION oracle_execute(name, text) TO app_role;
GRANT EXECUTE ON FUNCTION oracle_query(name, text, text[]) TO app_role;
GRANT EXECUTE ON FUNCTION oracle_scalar(name, text, text[]) TO app_role;
GRANT EXECUTE ON FUNCTION oracle_call(name, text, text[]) TO app_role;
GRANT EXECUTE ON FUNCTION oracle_exec(name, text, text[]) TO app_role;
```

**Section sources**
- [README.oracle_fdw:201-320](file://README.oracle_fdw#L201-L320)
- [README.oracle_fdw:1230-1260](file://README.oracle_fdw#L1230-L1260)
- [doc/usage-examples.md:1-40](file://doc/usage-examples.md#L1-L40)

## First Successful Connection
Follow these steps to validate that PostgreSQL can connect to Oracle through oracle_fdw.

1. **Confirm the Oracle client works outside PostgreSQL.**  
   Test the connection using Oracle tools such as `sqlplus` with the same credentials and connect string you plan to use.

2. **Confirm the PostgreSQL server can load the Oracle client library.**  
   If queries fail with a missing Oracle client library error, fix the runtime library path before continuing.

3. **Create the extension, foreign server, and user mapping.**  
   Use the patterns described in the previous section.

4. **Run a simple query against Oracle.**  
   Use one of the dynamic query functions to execute a small statement that returns rows.

Example validation query:

```sql
SELECT * FROM oracle_query('my_oracle', 'SELECT 1 AS ok FROM dual') AS q(ok int);
```

If this succeeds, your environment has:

- A valid Oracle client installation
- Correct library loading configuration
- A working foreign server definition
- A working user mapping
- Basic connectivity to Oracle

```mermaid
sequenceDiagram
    participant Admin as "PostgreSQL Superuser"
    participant PG as "PostgreSQL Server"
    participant FDW as "oracle_fdw Extension"
    participant OCI as "Oracle Call Interface"
    participant Oracle as "Oracle Database"

    Admin->>PG: CREATE EXTENSION oracle_fdw
    PG-->>Admin: Extension created
    Admin->>PG: CREATE SERVER my_oracle
    PG-->>Admin: Server created
    Admin->>PG: CREATE USER MAPPING
    PG-->>Admin: Mapping created
    Admin->>PG: SELECT oracle_query(...)
    PG->>FDW: Evaluate dynamic query
    FDW->>OCI: Establish Oracle session
    OCI->>Oracle: Execute SELECT
    Oracle-->>OCI: Result row
    OCI-->>FDW: Converted values
    FDW-->>PG: Row result
    PG-->>Admin: Query succeeds
```

**Diagram sources**
- [README.oracle_fdw:201-320](file://README.oracle_fdw#L201-L320)
- [doc/usage-examples.md:1-40](file://doc/usage-examples.md#L1-L40)

**Section sources**
- [README.oracle_fdw:574-620](file://README.oracle_fdw#L574-L620)
- [README.oracle_fdw:1180-1260](file://README.oracle_fdw#L1180-L1260)
- [doc/usage-examples.md:1-40](file://doc/usage-examples.md#L1-L40)

## Basic Foreign Tables and Queries
Once connectivity is confirmed, create a foreign table that maps to an Oracle table.

### Create a Foreign Table
A basic foreign table needs:

- A PostgreSQL column list
- `SERVER my_oracle`
- The Oracle table name
- Optionally, the Oracle schema owner

Pattern:

```sql
CREATE FOREIGN TABLE ora_table (
    id        integer OPTIONS (key 'true') NOT NULL,
    text_col  character varying(30),
    float_col double precision NOT NULL
) SERVER my_oracle
OPTIONS (schema 'ORAUSER', table 'ORATAB');
```

Important notes:

- The Oracle table name must match the case used in Oracle’s system catalog. Oracle identifiers are normally uppercase.
- If you need UPDATE or DELETE to work, mark all primary key columns with `OPTIONS (key 'true')`.
- You can define a foreign table over an arbitrary Oracle query by setting the `table` option to a parenthesized query.

### Run Simple SELECT Queries
After the foreign table exists, treat it like a regular PostgreSQL table:

```sql
SELECT id, text_col, float_col FROM ora_table LIMIT 10;
```

You can also use WHERE clauses, joins, and ORDER BY where applicable. oracle_fdw pushes down some conditions and sorts to Oracle when possible.

### Alternative: Dynamic Query Functions
For quick exploration without defining a foreign table, use `oracle_query`:

```sql
SELECT * FROM oracle_query('my_oracle',
    'SELECT id, text_col FROM ORATAB WHERE rownum <= 5')
    AS q(id int, text_col text);
```

Key behavior to remember:

- `oracle_query` materializes the complete result before PostgreSQL applies `LIMIT` or `OFFSET`.
- For large result sets, restrict rows on the Oracle side using `ROWNUM`, `FETCH FIRST ... ROWS ONLY`, or a `WHERE` condition.
- `oracle_scalar` returns only the first column of the first row as text and stops early, making it efficient for single-value checks.

**Section sources**
- [README.oracle_fdw:320-500](file://README.oracle_fdw#L320-L500)
- [README.oracle_fdw:850-1100](file://README.oracle_fdw#L850-L1100)
- [sql/oracle_fdw.sql:1-120](file://sql/oracle_fdw.sql#L1-L120)
- [doc/usage-examples.md:40-120](file://doc/usage-examples.md#L40-L120)

## Common Installation Pitfalls

| Symptom | Likely Cause | Fix |
|---|---|---|
| Missing Oracle client library at runtime | Oracle client shared library or DLL is not visible to the PostgreSQL server process | Add the Oracle client directory to the runtime library path. On Linux, use `LD_LIBRARY_PATH` or `/etc/ld.so.conf`. On Windows, ensure the Oracle client directory is in the PATH of the service account running PostgreSQL. |
| Build fails with missing Oracle headers | Oracle SDK headers are not installed or `ORACLE_HOME` is wrong | Install the Oracle SDK headers and set `ORACLE_HOME` to the Oracle client installation. |
| Build fails with missing PostgreSQL headers | PostgreSQL development package is not installed | Install the PostgreSQL development headers and confirm `pg_config --pgxs` works. |
| Permission errors during `make install` | Insufficient write permission to PostgreSQL directories | Run the install step with appropriate privileges for the PostgreSQL library and extension directories. |
| Extension cannot be found | Shared library, control file, or SQL files are not in the correct PostgreSQL directories | Copy `oracle_fdw` shared library to `pg_config --libdir`, and copy `oracle_fdw.control` plus the SQL files to `pg_config --sharedir/extension`. |
| Query fails with embedded NUL byte error | Oracle returned a value containing a NUL byte | Remove or replace the NUL byte on the Oracle side, for example with `REPLACE`. |
| Serialization error on first insert into a new Oracle table | Deferred segment creation combined with serializable transactions | Ignore the first serialization error or create the Oracle table with immediate segment creation. |

**Section sources**
- [README.oracle_fdw:1100-1260](file://README.oracle_fdw#L1100-L1260)
- [README.oracle_fdw:1260-1435](file://README.oracle_fdw#L1260-L1435)

## Troubleshooting Connection Failures

### Missing Oracle Client Library
On Windows, a missing Oracle client DLL produces an explicit error indicating that the Oracle client is not found.

**What to check:**
- PATH contains the directory with the Oracle client DLL.
- If PostgreSQL runs as a Windows service, update the system environment and restart the service.
- Some distributions hide or override environment variables; consult distribution-specific guidance if changing PATH does not help.

### Incorrect Library Path on Unix-like Systems
If the Oracle client shared library is not in the standard library path, PostgreSQL cannot load it.

**What to check:**
- `LD_LIBRARY_PATH` includes the Oracle client library directory.
- `/etc/ld.so.conf` includes the directory and the cache is updated.
- `ORACLE_HOME` points to the correct Oracle installation.
- The Oracle client architecture matches PostgreSQL.

### Wrong Environment Variables
Connection strings, TNS configuration, and local connections depend on Oracle client environment variables.

**What to check:**
- For remote connections, verify the connect string passed through `dbserver`.
- For local BEQUEATH connections, set `TWO_TASK` or configure `ORACLE_HOME` and `ORACLE_SID`.
- If you use TNS configuration files, set `TNS_ADMIN`.

### Authentication Problems
If the mapping is incorrect, Oracle will reject the connection.

**What to check:**
- The Oracle user and password in the user mapping are correct.
- The Oracle user has `CREATE SESSION` and the required privileges for the target objects.
- External authentication is configured correctly if you omit the password.

### Encoding and Character Conversion Issues
Characters that cannot be converted between Oracle and PostgreSQL encodings may be silently replaced or cause warnings.

**What to check:**
- The PostgreSQL database encoding is compatible with the Oracle character set.
- Consider setting the `nls_lang` option on the foreign data wrapper only when you understand the implications.
- Avoid forcing an incompatible encoding.

### Diagnostic Output
Use `oracle_diag` to collect version and environment information when reporting problems.

- Without arguments, it returns versions for oracle_fdw, PostgreSQL, and the Oracle client, and optionally environment variables for superusers.
- With a foreign server name, it can additionally return the Oracle server version.

```sql
SELECT oracle_diag();
SELECT oracle_diag('my_oracle');
```

**Section sources**
- [README.oracle_fdw:850-1100](file://README.oracle_fdw#L850-L1100)
- [README.oracle_fdw:1260-1435](file://README.oracle_fdw#L1260-L1435)

## Quick Validation Checklist
Use this checklist to validate a fresh installation quickly.

| Step | Command or Action | Expected Result |
|---|---|---|
| Verify Oracle client | Connect with Oracle tooling using the intended credentials and connect string | Connection succeeds |
| Verify build dependencies | `pg_config --pgxs` and Oracle SDK headers exist | No missing-header errors |
| Build and install | `make` and `make install` | Shared library and extension files are installed |
| Locate installation directories | `pg_config --libdir` and `pg_config --sharedir` | Directories are known |
| Create extension | `CREATE EXTENSION oracle_fdw;` | Extension is created |
| Create foreign server | `CREATE SERVER my_oracle ... OPTIONS (dbserver '...');` | Server is created |
| Create user mapping | `CREATE USER MAPPING FOR CURRENT_USER SERVER my_oracle OPTIONS (user '...', password '...');` | Mapping is created |
| Test connectivity | `SELECT * FROM oracle_query('my_oracle', 'SELECT 1 AS ok FROM dual') AS q(ok int);` | Returns one row |
| Create foreign table | Define a foreign table pointing to an Oracle table | Table appears in PostgreSQL catalogs |
| Read data | `SELECT ... FROM foreign_table;` | Rows are returned |
| Optional: diagnose | `SELECT oracle_diag();` | Version and environment information is printed |

**Section sources**
- [README.oracle_fdw:574-620](file://README.oracle_fdw#L574-L620)
- [README.oracle_fdw:1180-1260](file://README.oracle_fdw#L1180-L1260)
- [doc/usage-examples.md:1-40](file://doc/usage-examples.md#L1-L40)