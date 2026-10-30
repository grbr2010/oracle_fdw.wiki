# Development Guide

<cite>
**Referenced Files in This Document**
- [Makefile](file://Makefile)
- [README.oracle_fdw](file://README.oracle_fdw)
- [AGENTS.md](file://AGENTS.md)
- [TODO](file://TODO)
- [CHANGELOG](file://CHANGELOG)
- [REVIEW_feature-oracle-query.md](file://REVIEW_feature-oracle-query.md)
- [REVIEW_feature-oracle-query_f6bac80.md](file://REVIEW_feature-oracle-query_f6bac80.md)
- [oracle_fdw.h](file://oracle_fdw.h)
- [oracle_fdw.c](file://oracle_fdw.c)
- [oracle_utils.c](file://oracle_utils.c)
- [oracle_gis.c](file://oracle_gis.c)
- [msvc/oracle_fdw.vcxproj](file://msvc/oracle_fdw.vcxproj)
- [msvc/oracle_fdw.props](file://msvc/oracle_fdw.props)
- [msvc/oracle_msvc.c](file://msvc/oracle_msvc.c)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Project Structure](#project-structure)
3. [Development Environment Setup](#development-environment-setup)
4. [Build System and Compilation Flags](#build-system-and-compilation-flags)
5. [Windows Visual Studio Configuration](#windows-visual-studio-configuration)
6. [Architecture Overview](#architecture-overview)
7. [Core Source Modules](#core-source-modules)
8. [Code Style, Naming Conventions, and Patterns](#code-style-naming-conventions-and-patterns)
9. [Debugging, Profiling, and Diagnostics](#debugging-profiling-and-diagnostics)
10. [Contribution Workflow and Review Process](#contribution-workflow-and-review-process)
11. [Adding Features and Maintaining Compatibility](#adding-features-and-maintaining-compatibility)
12. [Release Procedures](#release-procedures)
13. [Troubleshooting Guide](#troubleshooting-guide)
14. [Conclusion](#conclusion)

## Introduction
This development guide explains how to build, extend, debug, review, and release the Oracle FDW PostgreSQL extension. It focuses on the current repository layout, the Unix Makefile-driven build, the Microsoft Visual Studio project for Windows, the internal C module structure, code style expectations inferred from the source, and the contribution and review workflow visible in the repository.

The extension implements a PostgreSQL Foreign Data Wrapper for Oracle. On top of foreign table scanning, it also exposes dynamic execution helpers such as `oracle_query`, `oracle_scalar`, `oracle_call`, and `oracle_exec`. These functions execute statements or PL/SQL blocks against the remote Oracle server using the same connection and transaction state used by normal foreign table operations.

**Section sources**
- [README.oracle_fdw:1-80](file://README.oracle_fdw#L1-L80)
- [CHANGELOG:1-120](file://CHANGELOG#L1-L120)

## Project Structure
The repository is organized around a small set of C source files, SQL extension scripts, expected regression outputs, platform-specific build metadata, and documentation.

```mermaid
graph TB
    Root["Repository root"]
    Docs["Documentation<br/>doc/, README.oracle_fdw, AGENTS.md, CHANGELOG, TODO"]
    Sql["Extension SQL<br/>sql/*.sql, oracle_fdw--*.sql, oracle_fdw.control"]
    Expected["Regression expected output<br/>expected/*"]
    Src["C source and header<br/>oracle_fdw.c, oracle_utils.c, oracle_gis.c, oracle_fdw.h"]
    BuildUnix["Unix build<br/>Makefile"]
    MsBuild["Windows build<br/>msvc/oracle_fdw.vcxproj,<br/>msvc/oracle_fdw.props,<br/>msvc/oracle_msvc.c"]

    Root --> Docs
    Root --> Sql
    Root --> Expected
    Root --> Src
    Root --> BuildUnix
    Root --> MsBuild
```

Key responsibilities:

| Area | Repository location | Purpose |
|---|---|---|
| Core FDW logic | `oracle_fdw.c` | PostgreSQL FDW API, planning, execution, query pushdown, diagnostic functions, dynamic SQL entry points |
| OCI utilities | `oracle_utils.c` | Oracle Client Interface calls, connection/session caching, transaction/savepoint handling, type conversion helpers |
| Spatial support | `oracle_gis.c` | Conversion between Oracle `SDO_GEOMETRY` and PostGIS EWKB |
| Shared declarations | `oracle_fdw.h` | Internal structures, types, shared constants, version string |
| Unix build | `Makefile` | PGXS-based build, Oracle include/library discovery, extension packaging |
| Windows build | `msvc/` | Visual Studio solution, property sheet, delay-loaded Oracle client helper |
| Extension scripts | `sql/`, `oracle_fdw--*.sql` | Extension object definitions, upgrade paths, test SQL |
| Regression tests | `expected/` | Expected output for regression suite |
| Documentation | `README.oracle_fdw`, `doc/`, `AGENTS.md` | User documentation, fork upgrade procedure, bilingual documentation rule |
| Change history | `CHANGELOG` | Version notes, bugfixes, enhancements, CI additions |

**Diagram sources**
- [Makefile:1-42](file://Makefile#L1-L42)
- [msvc/oracle_fdw.vcxproj:1-183](file://msvc/oracle_fdw.vcxproj#L1-L183)
- [oracle_fdw.h:1-200](file://oracle_fdw.h#L1-L200)

**Section sources**
- [Makefile:1-42](file://Makefile#L1-L42)
- [README.oracle_fdw:1-80](file://README.oracle_fdw#L1-L80)
- [AGENTS.md:1-17](file://AGENTS.md#L1-L17)

## Development Environment Setup

### PostgreSQL prerequisites
- Install PostgreSQL with development headers so that `pg_config` is available.
- The extension uses PGXS through `pg_config --pgxs`; therefore, the PostgreSQL installation must provide the contrib infrastructure required by PGXS.
- Current changelog entries indicate a requirement for PostgreSQL 15 or later; older versions are not supported by recent releases.

### Oracle client prerequisites
- The build needs Oracle SDK headers and the Oracle shared library.
- Standard Oracle Instant Client locations are searched automatically:
  - Include directories under `/usr/include/oracle/*/client64` and `/usr/include/oracle/*/client`.
  - Library directories under `/usr/lib/oracle/*/client64/lib` and `/usr/lib/oracle/*/client/lib`.
- Alternatively, set `ORACLE_HOME` so the Makefile can locate:
  - `$(ORACLE_HOME)/sdk/include`
  - `$(ORACLE_HOME)/oci/include`
  - `$(ORACLE_HOME)/rdbms/public`
  - Oracle shared libraries under `$(ORACLE_HOME)` and related subdirectories.

### Compiler prerequisites
- On Unix-like systems, use a standard C compiler compatible with the installed PostgreSQL build.
- On Windows, the Visual Studio project uses C11 for newer toolchains and enables Level 4 warnings, SDL checks, async exception handling, and several disabled warning IDs for compatibility with PostgreSQL and Oracle headers.

### Recommended environment variables
| Variable | Meaning | Typical value or behavior |
|---|---|---|
| `ORACLE_HOME` | Root of the Oracle client installation | Path containing `sdk/include`, `oci/include`, `rdbms/public`, and the Oracle shared library |
| `PG_CONFIG` | PostgreSQL configuration program | Usually `pg_config`; overridden when not found automatically |
| `NO_PGXS` | Build inside the PostgreSQL source tree | Set when building from within `contrib/oracle_fdw` |

**Section sources**
- [Makefile:1-42](file://Makefile#L1-L42)
- [CHANGELOG:1-120](file://CHANGELOG#L1-L120)

## Build System and Compilation Flags

### Makefile overview
The Makefile defines:

- `MODULE_big = oracle_fdw`
- Object files: `oracle_fdw.o`, `oracle_utils.o`, `oracle_gis.o`
- Extension name: `oracle_fdw`
- Extension data files: all `oracle_fdw--*.sql` upgrade and base scripts
- Documentation file: `README.oracle_fdw`
- Regression test names: `oracle_fdw`, `oracle_gis`, `oracle_import`, `oracle_join`

It then discovers Oracle client paths, configures `PG_CPPFLAGS` and `SHLIB_LINK`, disables LLVM bytecode generation, and includes PGXS unless `NO_PGXS` is defined.

### Platform-dependent Oracle library selection
The Makefile selects the Oracle shared library name based on `PORTNAME`:

| Platform family | Oracle shared library |
|---|---|
| `win32` | `oci` |
| `cygwin` | `oci` |
| Other Unix-like platforms | `clntsh` |

### Important compilation and linking behavior
- Include search paths add Oracle SDK, OCI, RDBMS public headers, and detected Instant Client headers.
- Linker search paths add Oracle home directories and detected Instant Client library directories.
- The shared library links against the selected Oracle library.
- When building inside the PostgreSQL tree, `subdir`, `top_builddir`, and global/contrib Makefiles are included.

```mermaid
flowchart TD
    Start(["make"]) --> CheckPgxs{"PGXS available?"}
    CheckPgxs -->|Yes| UsePgxs["Use pg_config --pgxs"]
    CheckPgxs -->|No| UseTree["Use NO_PGXS tree build"]
    UsePgxs --> FindOracle["Find Oracle headers and libraries"]
    UseTree --> FindOracle
    FindOracle --> SelectLib{"Platform?"}
    SelectLib -->|win32 or cygwin| LibOci["Link Oracle library 'oci'"]
    SelectLib -->|Other| LibClntsh["Link Oracle library 'clntsh'"]
    LibOci --> Compile["Compile oracle_fdw.c, oracle_utils.c, oracle_gis.c"]
    LibClntsh --> Compile
    Compile --> Package["Package extension objects and SQL files"]
```

**Diagram sources**
- [Makefile:1-42](file://Makefile#L1-L42)

**Section sources**
- [Makefile:1-42](file://Makefile#L1-L42)

## Windows Visual Studio Configuration

### Solution and project layout
The `msvc/` directory contains:

- `oracle_fdw.sln` — Visual Studio solution file
- `oracle_fdw.vcxproj` — Main project file
- `oracle_fdw.props` — Property sheet with default include and library paths
- `oracle_msvc.c` — Windows-specific delay-load failure hook for `oci.dll`

The project defines four configurations:

| Configuration | Platform | Debug libraries | Optimization |
|---|---|---|---|
| Debug | Win32 | Enabled | Disabled |
| Debug | x64 | Enabled | Disabled |
| Release | Win32 | Disabled | Full optimization |
| Release | x64 | Disabled | Full optimization |

### Source inclusion
The project compiles:

- `..\\oracle_fdw.c`
- `..\\oracle_gis.c`
- `..\\oracle_utils.c`
- `oracle_msvc.c`

And includes:

- `..\\oracle_fdw.h`

### Delay loading and error reporting
On Windows, the Oracle client DLL is delayed loaded. If `oci.dll` cannot be found or an exported symbol is missing, `oracle_msvc.c` installs a delay-load failure hook that reports an appropriate PostgreSQL error through `ereport`. A debug-oriented hint can include the process `PATH` when `ORAFDW_INSECURE_DIAG` is defined.

```mermaid
sequenceDiagram
    participant PG as "PostgreSQL backend"
    participant VS as "Visual Studio build"
    participant OCIDLL as "oci.dll"
    participant Hook as "oracleDelayLoadFailureHook"

    VS->>VS: "Build Debug/Release Win32/x64"
    VS->>PG: "Compile oracle_fdw.c, oracle_utils.c, oracle_gis.c, oracle_msvc.c"
    PG->>OCIDLL: "Delayed load oci.dll"
    OCIDLL-->>PG: "Load failure or missing export"
    PG->>Hook: "Invoke delay-load failure hook"
    Hook-->>PG: "Report missing library or missing function"
```

**Diagram sources**
- [msvc/oracle_fdw.vcxproj:1-183](file://msvc/oracle_fdw.vcxproj#L1-L183)
- [msvc/oracle_msvc.c:1-60](file://msvc/oracle_msvc.c#L1-L60)

### Configuring local paths
The property sheet defines default paths for Oracle Instant Client and PostgreSQL under `IncludePath` and `LibraryPath`. These paths are placeholders and should be adjusted to match the local Windows installation layout before building.

**Section sources**
- [msvc/oracle_fdw.vcxproj:1-183](file://msvc/oracle_fdw.vcxproj#L1-L183)
- [msvc/oracle_fdw.props:1-19](file://msvc/oracle_fdw.props#L1-L19)
- [msvc/oracle_msvc.c:1-60](file://msvc/oracle_msvc.c#L1-L60)

## Architecture Overview

At a high level, the extension consists of:

1. **PostgreSQL integration layer**: Implements the FDW API, handles planning, execution, EXPLAIN support, user mappings, foreign servers, and foreign tables.
2. **OCI utility layer**: Manages Oracle environments, server connections, sessions, transactions, savepoints, statement handles, LOB locators, and Oracle-to-PostgreSQL type conversions.
3. **Spatial conversion layer**: Converts between Oracle `SDO_GEOMETRY` and PostGIS EWKB.
4. **Dynamic SQL surface**: Provides `oracle_query`, `oracle_scalar`, `oracle_call`, and `oracle_exec` as direct C functions exposed to SQL.

```mermaid
graph TB
    PGAPI["PostgreSQL FDW API<br/>oracle_fdw.c"]
    DynSQL["Dynamic SQL functions<br/>oracle_query, oracle_scalar,<br/>oracle_call, oracle_exec"]
    OCI["OCI utilities<br/>oracle_utils.c"]
    GIS["Spatial conversion<br/>oracle_gis.c"]
    Oracle["Oracle server"]
    Cache["Connection and statement cache"]

    PGAPI --> DynSQL
    PGAPI --> OCI
    OCI --> Cache
    OCI --> Oracle
    PGAPI --> Oracle
    GIS --> Oracle
```

**Diagram sources**
- [oracle_fdw.c:1-250](file://oracle_fdw.c#L1-L250)
- [oracle_utils.c:1-250](file://oracle_utils.c#L1-L250)
- [oracle_gis.c:1-200](file://oracle_gis.c#L1-L200)

**Section sources**
- [oracle_fdw.c:1-250](file://oracle_fdw.c#L1-L250)
- [oracle_utils.c:1-250](file://oracle_utils.c#L1-L250)
- [oracle_gis.c:1-200](file://oracle_gis.c#L1-L200)

## Core Source Modules

### `oracle_fdw.h`: Shared internal definitions
This header documents why the source tree is split: PostgreSQL and Oracle headers cannot always be included together. It provides:

- Portable equivalents for OCI integer types.
- Extension version constant.
- Connection, server, environment, session, statement, dynamic query state, PL/SQL block buffer, column, table, bind type, and geometry-related structures.
- Type enum covering Oracle types such as `VARCHAR2`, `NUMBER`, `DATE`, `TIMESTAMP`, `CLOB`, `BLOB`, `RAW`, `GEOMETRY`, and others.

The design isolates OCI-dependent structures behind conditional compilation while still exposing opaque pointers to the rest of the codebase.

```mermaid
classDiagram
    class ConnEntry {
        +char* user
        +next
        +stmtlist
        +xact_level
        +readonly
        +dml_in_transaction
    }
    class SrvEntry {
        +char* connectstring
        +srvhp
        +next
        +connlist
        +server_version[5]
    }
    class EnvEntry {
        +char* nls_lang
        +char* timezone
        +envhp
        +errhp
        +next
        +srvlist
    }
    class OracleSession {
        +envp
        +srvp
        +connp
        +stmthp
        +have_nchar
        +server_version[5]
        +last_batch
        +fetched_rows
        +current_row
    }
    class DynState {
        +ncols
        +ndef
        +prefetch
        +colname
        +coltype
        +ind
        +len
        +buf
        +buf_size
        +param_ind
    }
    class OraBlock {
        +outbuf
        +out_ind
        +out_len
        +in_ind
    }

    EnvEntry --> SrvEntry : "contains"
    SrvEntry --> ConnEntry : "contains"
    OracleSession --> EnvEntry : "references"
    OracleSession --> SrvEntry : "references"
    OracleSession --> ConnEntry : "references"
```

**Diagram sources**
- [oracle_fdw.h:1-200](file://oracle_fdw.h#L1-L200)

**Section sources**
- [oracle_fdw.h:1-200](file://oracle_fdw.h#L1-L200)

### `oracle_fdw.c`: Core FDW implementation and dynamic SQL
Responsibilities include:

- PostgreSQL FDW handler and validator.
- Foreign table planning and execution.
- Query pushdown and EXPLAIN support.
- Diagnostic and maintenance functions such as `oracle_diag`, `oracle_close_connections`, and `oracle_execute`.
- Dynamic SQL functions: `oracle_query`, `oracle_scalar`, `oracle_call`, `oracle_exec`.
- Option validation, connection management, transaction-level savepoint coordination, and interaction with Oracle isolation levels.

The file starts with extensive PostgreSQL header inclusions and version guards for compatibility across PostgreSQL versions. It also defines option names, defaults, prefetch limits, and the main FDW private structures.

**Section sources**
- [oracle_fdw.c:1-250](file://oracle_fdw.c#L1-L250)

### `oracle_utils.c`: OCI utilities and connection lifecycle
Responsibilities include:

- OCI initialization and error capture.
- Environment, server, session, and statement handle caching.
- Transaction and savepoint management.
- LOB locator tracking.
- Type mapping helpers and bind callbacks.
- Dynamic query preparation, description, binding, fetching, and cleanup.

Important constants include chunk size for LOB reads, maximum single-value buffer size constrained by OCI's 16-bit length field, and total dynamic query result buffer limit.

**Section sources**
- [oracle_utils.c:1-250](file://oracle_utils.c#L1-L250)

### `oracle_gis.c`: Oracle spatial type conversion
Responsibilities include:

- Mapping Oracle `SDO_GEOMETRY` to PostGIS EWKB.
- Handling point, line, polygon, multi-geometry, measured coordinates, SRIDs, and dimensionality.
- Loading an SRID mapping file.
- Converting numeric Oracle values used by geometry structures.

The module relies on PostGIS internal structure conventions and uses OCI number conversion macros wrapped in error-checking helpers.

**Section sources**
- [oracle_gis.c:1-200](file://oracle_gis.c#L1-L200)

## Code Style, Naming Conventions, and Patterns

### Naming conventions
- File names use lowercase underscores: `oracle_fdw.c`, `oracle_utils.c`, `oracle_gis.c`, `oracle_fdw.h`.
- Internal C identifiers use camelCase or underscored lower forms depending on context:
  - Structures such as `ConnEntry`, `SrvEntry`, `EnvEntry`, `OracleSession`, `DynState`, `OraBlock`.
  - Enumerations and constants such as `oraType`, `BIND_STRING`, `BIND_NUMBER`.
- Static helper functions use lowercase prefixes matching their module, for example `checkerr`, `copyOraText`, `freeStmt`.
- SQL-facing function names use lowercase snake_case: `oracle_query`, `oracle_scalar`, `oracle_call`, `oracle_exec`, `oracle_execute`, `oracle_diag`.

### Error handling pattern
Errors from OCI are typically captured through a helper and converted into PostgreSQL errors. The code often stores an Oracle message buffer and error code globally for helper functions, then raises PostgreSQL errors with `errcode`, `errmsg`, `errdetail`, and `errhint`.

### Memory management pattern
- PostgreSQL backend memory allocation (`palloc`) is used for PostgreSQL-side buffers.
- OCI-owned handles (statement handles, LOB locators) are tracked in linked lists and released explicitly.
- Dynamic query results use prefetch buffers and bounds checks to avoid excessive memory use.
- Functions that may unwind via PostgreSQL exceptions use cleanup patterns to close statements and free allocated resources.

### Transaction and savepoint pattern
Remote transactions are coordinated with PostgreSQL transaction nesting levels. Savepoints are created per nested level, and rollback paths attempt to restore consistency even after implicit commits caused by remote DDL.

### Portability pattern
The code uses `PG_VERSION_NUM` guards, POSIX vs Windows preprocessor branches, and conditional includes to support multiple PostgreSQL versions and operating systems.

**Section sources**
- [oracle_fdw.c:1-250](file://oracle_fdw.c#L1-L250)
- [oracle_utils.c:1-250](file://oracle_utils.c#L1-L250)
- [oracle_gis.c:1-200](file://oracle_gis.c#L1-L200)
- [msvc/oracle_fdw.vcxproj:1-183](file://msvc/oracle_fdw.vcxproj#L1-L183)

## Debugging, Profiling, and Diagnostics

### Debugging C code
Recommended approach:

1. Build the extension in Debug mode on Windows or with debug symbols on Unix.
2. Ensure the PostgreSQL server is built with debug information.
3. Load the compiled `oracle_fdw.so` / `oracle_fdw.dll` from the PostgreSQL extension directory.
4. Attach a debugger to the PostgreSQL backend process or start the server in interactive mode.
5. Trigger queries that exercise the FDW path, including foreign table scans and dynamic SQL functions.

On Windows, the delay-load hook helps identify whether `oci.dll` is missing or incompatible. In insecure diagnostics mode, it can print the process `PATH`, which is useful for locating the Oracle client but should not be enabled in production because it leaks environment details.

### Using PostgreSQL diagnostic functions
The extension exposes:

- `oracle_diag(name DEFAULT NULL)` — returns extension, PostgreSQL server, and Oracle client versions; optionally prints relevant environment variables and the remote Oracle server version.
- `oracle_close_connections()` — closes open Oracle connections in the current session.
- `oracle_execute(server name, stmt text)` — executes non-result-returning statements on the remote Oracle server.

These functions are helpful during development but should be treated carefully because they run as the mapped Oracle user.

### Profiling performance bottlenecks
Likely hot spots include:

- Remote round trips for row fetches.
- Large LOB reads.
- Type conversions between Oracle and PostgreSQL.
- Dynamic query preparation and describe phases.
- Connection and statement handle caching behavior.

Use PostgreSQL profiling tools such as `auto_explain`, server-side profiling extensions, OS-level CPU profilers, and Oracle client tracing where available. For dynamic queries, consider limiting remote rows and avoiding unnecessary columns to reduce network and conversion overhead.

**Section sources**
- [README.oracle_fdw:1-200](file://README.oracle_fdw#L1-L200)
- [msvc/oracle_msvc.c:1-60](file://msvc/oracle_msvc.c#L1-L60)

## Contribution Workflow and Review Process

### Repository instructions
The repository enforces bilingual documentation parity. Changes to English documentation must be mirrored in the Russian translation in the same commit. The English README is the source of truth; the symlink `README.md` points to `README.oracle_fdw`.

### Review evidence
The repository contains detailed branch reviews for the `feature/oracle-query` work. These reviews document:

- Scope of changes.
- Trust model assumptions.
- Security findings.
- Correctness issues.
- Robustness concerns.
- Recommendations for fixes before merge or release.

Review artifacts show that contributions undergo security-relevant analysis, trust mapping, functional verification, and explicit blocker classification.

### Pull request process
Based on the repository evidence, a good pull request should:

1. Clearly describe what changed and why.
2. Keep existing functionality intact unless explicitly replaced.
3. Add or update SQL test files and expected output.
4. Update extension version scripts and control metadata consistently.
5. Avoid granting powerful functions to `PUBLIC` without strong justification.
6. Address transaction, savepoint, connection, and cursor safety.
7. Document new behavior in both language variants if documentation changes.

**Section sources**
- [AGENTS.md:1-17](file://AGENTS.md#L1-L17)
- [REVIEW_feature-oracle-query.md:1-200](file://REVIEW_feature-oracle-query.md#L1-L200)
- [REVIEW_feature-oracle-query_f6bac80.md:1-190](file://REVIEW_feature-oracle-query_f6bac80.md#L1-L190)

## Adding Features and Maintaining Compatibility

### Adding a new dynamic SQL feature
When adding functionality similar to `oracle_query` or `oracle_exec`:

1. Add the C function entry point in `oracle_fdw.c`.
2. Reuse OCI utilities in `oracle_utils.c` for connection, statement, transaction, and resource management.
3. Add SQL definition in the appropriate `oracle_fdw--*.sql` script.
4. Add an upgrade script if changing an existing version.
5. Update `Makefile` `DATA` if necessary.
6. Add regression tests under `sql/` and expected output under `expected/`.
7. Update documentation in `README.oracle_fdw` and its translation.
8. Record the change in `CHANGELOG`.

### Modifying existing functionality
Before modifying core FDW behavior:

- Prefer small, focused patches.
- Preserve backward-compatible SQL interfaces unless breaking changes are intentional and documented.
- Verify that foreign table scan paths remain unaffected when only adding new functions.
- Test subtransaction behavior, read-only transactions, LOBs, large results, and error paths.
- Confirm that connection and statement handles do not leak.

### Backward compatibility
- Keep existing `oracle_execute` behavior unchanged unless explicitly replacing it.
- Maintain extension upgrade paths.
- Do not silently change privilege grants on dangerous functions.
- Keep the version bump consistent across control files, SQL scripts, Makefile, and documentation.

**Section sources**
- [CHANGELOG:1-120](file://CHANGELOG#L1-L120)
- [REVIEW_feature-oracle-query.md:1-200](file://REVIEW_feature-oracle-query.md#L1-L200)
- [REVIEW_feature-oracle-query_f6bac80.md:1-190](file://REVIEW_feature-oracle-query_f6bac80.md#L1-L190)

## Release Procedures

### Version and packaging elements
A release touches:

| Element | Responsibility |
|---|---|
| `oracle_fdw.h` | Extension version string |
| `oracle_fdw.control` | Default extension version |
| `oracle_fdw--X.Y.sql` | Base extension definition |
| `oracle_fdw--X.Y--X.Z.sql` | Upgrade script |
| `Makefile` | Extension data files and regressions |
| `CHANGELOG` | Human-readable release notes |
| `README.oracle_fdw` | User-facing documentation |
| Translation files | Bilingual documentation parity |
| `expected/*` | Regression expected output |
| `sql/*` | Regression test SQL |

### Checklist
- Verify build on Unix-like systems with PGXS.
- Verify build on Windows with Visual Studio.
- Run regression tests.
- Verify extension creation and upgrades.
- Check privilege grants on new or modified functions.
- Validate transaction and savepoint behavior.
- Validate error messages and hints.
- Update `CHANGELOG` with bugfixes and enhancements.
- Sync English and Russian documentation.

**Section sources**
- [Makefile:1-42](file://Makefile#L1-L42)
- [CHANGELOG:1-120](file://CHANGELOG#L1-L120)
- [AGENTS.md:1-17](file://AGENTS.md#L1-L17)

## Troubleshooting Guide

### Common build problems
- Missing `pg_config`: Install PostgreSQL development headers and ensure it is on the PATH.
- Missing Oracle headers: Set `ORACLE_HOME` or install Oracle Instant Client in a standard location.
- Wrong Oracle shared library: Ensure the correct library name is selected for the platform.
- Windows missing `oci.dll`: Configure the Oracle client path and verify delay-load behavior.

### Common runtime problems
- Oracle client not found: On Windows, check `PATH` and the delay-load error hook.
- Cursor exhaustion: Ensure statement handles are closed on error paths.
- Transaction inconsistency: Check subtransaction handling, implicit DDL commits, and `dml_in_transaction` tracking.
- Incorrect RAW or binary data: Verify type handling for dynamic queries.
- Privilege issues: Confirm that only trusted roles have `EXECUTE` on dynamic SQL functions.

### Diagnostic steps
1. Use `oracle_diag(NULL)` to inspect environment variables and versions.
2. Use `oracle_diag(server_name)` to inspect the remote Oracle server version.
3. Use `oracle_close_connections()` cautiously to reset remote connection state.
4. Inspect regression failures by comparing actual output with `expected/*`.
5. Review recent `CHANGELOG` entries for known fixes.
6. Consult branch review notes for known blockers and verified scenarios.

**Section sources**
- [README.oracle_fdw:1-200](file://README.oracle_fdw#L1-L200)
- [msvc/oracle_msvc.c:1-60](file://msvc/oracle_msvc.c#L1-L60)
- [REVIEW_feature-oracle-query.md:1-200](file://REVIEW_feature-oracle-query.md#L1-L200)
- [REVIEW_feature-oracle-query_f6bac80.md:1-190](file://REVIEW_feature-oracle-query_f6bac80.md#L1-L190)

## Conclusion
This development guide covers the essential setup, architecture, module responsibilities, build system, Windows configuration, code style, debugging, contribution workflow, and release considerations for the Oracle FDW repository. Contributors should prioritize correctness, security, transaction safety, resource cleanup, and clear documentation. The existing Makefile and Visual Studio project provide solid starting points, while the internal modules should be extended incrementally with tests, reviews, and backward-compatible upgrade paths.