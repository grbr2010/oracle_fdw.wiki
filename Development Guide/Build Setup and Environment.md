# Build Setup and Environment

<cite>
**Referenced Files in This Document**
- [Makefile](file://Makefile)
- [README.oracle_fdw](file://README.oracle_fdw)
- [msvc/oracle_fdw.sln](file://msvc/oracle_fdw.sln)
- [msvc/oracle_fdw.vcxproj](file://msvc/oracle_fdw.vcxproj)
- [msvc/oracle_fdw.props](file://msvc/oracle_fdw.props)
- [msvc/oracle_msvc.c](file://msvc/oracle_msvc.c)
- [oracle_fdw.c](file://oracle_fdw.c)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [System Requirements](#system-requirements)
3. [Project Structure](#project-structure)
4. [Unix-like Build System](#unix-like-build-system)
5. [Windows Build System](#windows-build-system)
6. [Visual Studio Project Configuration](#visual-studio-project-configuration)
7. [Oracle Client Installation Options](#oracle-client-installation-options)
8. [Build Targets and Flags](#build-targets-and-flags)
9. [Compilation and Linking Details](#compilation-and-linking-details)
10. [Common Build Issues](#common-build-issues)
11. [Platform-Specific Troubleshooting](#platform-specific-troubleshooting)
12. [Verification Checklist](#verification-checklist)
13. [Conclusion](#conclusion)

## Introduction
This document describes how to set up a development environment for building the Oracle Foreign Data Wrapper extension. It covers system requirements, PostgreSQL and Oracle client prerequisites, Makefile behavior on Unix-like systems, Microsoft Visual Studio configuration on Windows, installation steps, build targets, compilation flags, and troubleshooting guidance.

The repository provides two primary build paths:
- A standard PGXS-based build using `make` on Unix-like platforms.
- A Visual Studio build using solution and project files under `msvc/`.

## System Requirements
The supported baseline is:
- PostgreSQL 15 or later. Earlier versions are not supported.
- PostgreSQL minor releases 15.0 and 15.1 are explicitly incompatible due to API breaks; use the latest minor release for your PostgreSQL version.
- Oracle client version 11.2 or later. The documented lower bound is 11.2, although current testing focuses on Oracle clients 19 and 23 and Oracle servers 18, 21, and 23.
- Binaries compiled with an older Oracle client can be used with later Oracle client versions without recompilation or relinking.
- PostgreSQL and Oracle must have the same architecture (for example, both 64-bit).
- For Unix-like systems, PostgreSQL development headers and PGXS are required.
- For Windows, Microsoft Visual Studio 2013 or later is required.

Version compatibility between PostgreSQL and Oracle server depends on the Oracle Client/Server Interoperability Matrix published by Oracle.

**Section sources**
- [README.oracle_fdw:1027-1075](file://README.oracle_fdw#L1027-L1075)

## Project Structure
The build-related parts relevant to this documentation are:

| Path | Purpose |
|---|---|
| `Makefile` | PGXS-based build definition for Unix-like platforms |
| `msvc/oracle_fdw.sln` | Visual Studio solution file |
| `msvc/oracle_fdw.vcxproj` | Visual Studio project configuration |
| `msvc/oracle_fdw.props` | Property sheet with default Oracle client and PostgreSQL paths |
| `msvc/oracle_msvc.c` | Windows-specific delay-load hook for `oci.dll` |
| `oracle_fdw.c` | Main extension source, including runtime checks that influence build/link behavior |

```mermaid
graph TB
    Makefile["Makefile<br/>PGXS-based Unix-like build"]
    SLN["msvc/oracle_fdw.sln<br/>Visual Studio solution"]
    VCX["msvc/oracle_fdw.vcxproj<br/>Visual Studio project"]
    PROPS["msvc/oracle_fdw.props<br/>Property sheet"]
    MSVCC["msvc/oracle_msvc.c<br/>Delay-load hook"]
    SRC["oracle_fdw.c<br/>Main extension source"]
    README["README.oracle_fdw<br/>Requirements and installation"]

    SLN --> VCX
    VCX --> PROPS
    VCX --> MSVCC
    VCX --> SRC
    Makefile --> SRC
    README --> Makefile
    README --> SLN
```

**Diagram sources**
- [Makefile:1-42](file://Makefile#L1-L42)
- [msvc/oracle_fdw.sln:1-28](file://msvc/oracle_fdw.sln#L1-L28)
- [msvc/oracle_fdw.vcxproj:1-183](file://msvc/oracle_fdw.vcxproj#L1-L183)
- [msvc/oracle_fdw.props:1-19](file://msvc/oracle_fdw.props#L1-L19)
- [msvc/oracle_msvc.c:1-60](file://msvc/oracle_msvc.c#L1-L60)
- [README.oracle_fdw:1027-1165](file://README.oracle_fdw#L1027-L1165)

**Section sources**
- [Makefile:1-42](file://Makefile#L1-L42)
- [msvc/oracle_fdw.sln:1-28](file://msvc/oracle_fdw.sln#L1-L28)
- [msvc/oracle_fdw.vcxproj:1-183](file://msvc/oracle_fdw.vcxproj#L1-L183)
- [msvc/oracle_fdw.props:1-19](file://msvc/oracle_fdw.props#L1-L19)
- [msvc/oracle_msvc.c:1-60](file://msvc/oracle_msvc.c#L1-L60)
- [README.oracle_fdw:1027-1165](file://README.oracle_fdw#L1027-L1165)

## Unix-like Build System
On Unix-like platforms, the build uses PostgreSQL’s Extension Building Infrastructure, commonly called PGXS.

### Key Makefile Variables
| Variable | Meaning |
|---|---|
| `MODULE_big` | Defines the shared module name: `oracle_fdw` |
| `OBJS` | Object files: `oracle_fdw.o`, `oracle_utils.o`, `oracle_gis.o` |
| `EXTENSION` | Extension name: `oracle_fdw` |
| `DATA` | SQL upgrade and schema files installed with the extension |
| `DOCS` | Documentation file: `README.oracle_fdw` |
| `REGRESS` | Regression test names |
| `FIND_INCLUDE` | Auto-discovered Oracle include directories under `/usr/include/oracle/*/client64` and `/usr/include/oracle/*/client` |
| `FIND_LIBDIRS` | Auto-discovered Oracle library directories under `/usr/lib/oracle/*/client64/lib` and `/usr/lib/oracle/*/client/lib` |
| `FIND_CPPFLAGS` | Include flags derived from auto-discovered Oracle includes |
| `FIND_LDFLAGS` | Library search flags derived from auto-discovered Oracle libraries |
| `PG_CPPFLAGS` | Additional preprocessor include paths for Oracle SDK headers |
| `SHLIB_LINK` | Shared library link flags and Oracle library linkage |
| `with_llvm` | Explicitly disabled to avoid building LLVM byte code |
| `NO_PGXS` | When set, builds inside a PostgreSQL source tree instead of using PGXS |
| `ORACLE_SHLIB` | Oracle shared library name: `oci` on Windows/Cygwin, `clntsh` elsewhere |

### PGXS Resolution
If `NO_PGXS` is not defined:
- `pg_config` is located through `PATH`.
- PGXS is obtained by running `$(PG_CONFIG) --pgxs`.
- Standard PostgreSQL extension build rules are included.

If `NO_PGXS` is defined:
- The build assumes it is invoked inside a PostgreSQL source tree.
- It sets `subdir` and `top_builddir` and includes PostgreSQL global makefiles.

### Auto-Discovery of Instant Client Paths
On Unix-like systems, the Makefile tries to locate Instant Client installations in standard locations:
- Include paths: `/usr/include/oracle/*/client64` and `/usr/include/oracle/*/client`
- Library paths: `/usr/lib/oracle/*/client64/lib` and `/usr/lib/oracle/*/client/lib`

These are converted into `-I` and `-L` flags.

### Oracle Home-Based Configuration
The Makefile also supports `ORACLE_HOME`:
- Include directories include Oracle SDK and OCI headers.
- Link directories include Oracle root, `bin`, `lib`, and `lib/amd64`.
- The final link step links against the Oracle shared library determined by `ORACLE_SHLIB`.

**Section sources**
- [Makefile:1-42](file://Makefile#L1-L42)
- [README.oracle_fdw:1083-1120](file://README.oracle_fdw#L1083-L1120)

## Windows Build System
On Windows, the repository provides a Visual Studio solution and project rather than relying on PGXS.

### Prerequisites
- PostgreSQL headers and libraries.
- Oracle SDK headers and libraries.
- Microsoft Visual Studio 2013 or later.
- If using Visual Studio 2015 or later and encountering missing headers such as `sys/types.h`, install the Universal CRT SDK.

### Command-Line Build
From a Visual Studio developer command prompt matching the target architecture (x86 or x64):

```bat
cd oracle_fdw\msvc
msbuild oracle_fdw.sln /p:Configuration=(Debug or Release) /p:Platform=(Win32 or x64) /p:OracleClient=(path to Oracle Client/SDK) /p:PostgreSQL=(path to PostgreSQL installation)
```

The output DLL is placed under `$(SolutionDir)$(Platform)\$(Configuration)`, such as `x64\Release`.

**Section sources**
- [README.oracle_fdw:1120-1165](file://README.oracle_fdw#L1120-L1165)

## Visual Studio Project Configuration
The Visual Studio build consists of three main files.

### Solution File
`msvc/oracle_fdw.sln` defines:
- A single project: `oracle_fdw`.
- Four configurations:
  - `Debug|Win32`
  - `Debug|x64`
  - `Release|Win32`
  - `Release|x64`

It references the Visual Studio project file `oracle_fdw.vcxproj`.

### Project File
`msvc/oracle_fdw.vcxproj` configures:
- Output directory layout based on platform and configuration.
- Dynamic library build type.
- C language standard selection for newer toolsets.
- Warning level, optimization, frame pointer, and exception handling settings.
- Delay loading of `oci.dll`.
- Required linked libraries: `postgres.lib`, `oci.lib`, `delayimp.lib`.
- Source files:
  - `..\\oracle_fdw.c`
  - `..\\oracle_gis.c`
  - `..\\oracle_utils.c`
  - `oracle_msvc.c`
- Header file:
  - `..\\oracle_fdw.h`
- Imported property sheet: `oracle_fdw.props`.

### Property Sheet
`msvc/oracle_fdw.props` defines default installation paths:
- `OracleClient` path for 32-bit and 64-bit builds.
- `PostgreSQL` path for 32-bit and 64-bit builds.
- `IncludePath` combining PostgreSQL server headers and Oracle SDK headers.
- `LibraryPath` combining PostgreSQL libraries and Oracle SDK libraries.

```mermaid
classDiagram
    class Solution {
        +name "oracle_fdw.sln"
        +configurations "Debug|Win32"
        +configurations "Debug|x64"
        +configurations "Release|Win32"
        +configurations "Release|x64"
    }

    class Project {
        +name "oracle_fdw.vcxproj"
        +output "DynamicLibrary"
        +sources "oracle_fdw.c"
        +sources "oracle_gis.c"
        +sources "oracle_utils.c"
        +sources "oracle_msvc.c"
        +links "postgres.lib"
        +links "oci.lib"
        +links "delayimp.lib"
        +delay_load "oci.dll"
    }

    class PropertySheet {
        +name "oracle_fdw.props"
        +include_path "PostgreSQL and Oracle SDK"
        +library_path "PostgreSQL and Oracle SDK"
        +oracle_client_paths "Win32 and x64"
        +postgresql_paths "Win32 and x64"
    }

    Solution --> Project : "contains"
    Project --> PropertySheet : "imports"
```

**Diagram sources**
- [msvc/oracle_fdw.sln:1-28](file://msvc/oracle_fdw.sln#L1-L28)
- [msvc/oracle_fdw.vcxproj:1-183](file://msvc/oracle_fdw.vcxproj#L1-L183)
- [msvc/oracle_fdw.props:1-19](file://msvc/oracle_fdw.props#L1-L19)

**Section sources**
- [msvc/oracle_fdw.sln:1-28](file://msvc/oracle_fdw.sln#L1-L28)
- [msvc/oracle_fdw.vcxproj:1-183](file://msvc/oracle_fdw.vcxproj#L1-L183)
- [msvc/oracle_fdw.props:1-19](file://msvc/oracle_fdw.props#L1-L19)

## Oracle Client Installation Options
The extension supports both:
- Oracle Instant Client
- Full Oracle Client or Server installations installed with the Oracle Universal Installer

For Instant Client ZIP files on Unix-like systems, you may need to create a symbolic link from `libcltsh.so` to the actual shared library because the SDK package normally creates that link automatically.

The Makefile prefers:
- An explicit `ORACLE_HOME` environment variable.
- Auto-discovered Instant Client paths under `/usr/include/oracle` and `/usr/lib/oracle`.

On Windows, the Visual Studio property sheet expects Oracle SDK headers and libraries at the configured `OracleClient` path.

**Section sources**
- [README.oracle_fdw:1057-1075](file://README.oracle_fdw#L1057-L1075)
- [README.oracle_fdw:1083-1120](file://README.oracle_fdw#L1083-L1120)
- [Makefile:1-42](file://Makefile#L1-L42)
- [msvc/oracle_fdw.props:1-19](file://msvc/oracle_fdw.props#L1-L19)

## Build Targets and Flags
### Default Unix-like Targets
The Makefile follows standard PGXS extension conventions. Typical operations are:

| Target | Description |
|---|---|
| `make` | Compiles the extension modules and prepares installation artifacts |
| `make install` | Installs the shared library, control file, SQL files, and documentation into the PostgreSQL installation directories |
| `make NO_PGXS=1` | Builds inside a PostgreSQL source tree instead of using PGXS |

### Default Windows Targets
The Visual Studio solution exposes four build configurations:

| Configuration | Platform | Use Case |
|---|---|---|
| Debug | Win32 | 32-bit debug build |
| Debug | x64 | 64-bit debug build |
| Release | Win32 | 32-bit optimized build |
| Release | x64 | 64-bit optimized build |

### Relevant Compilation and Linkage Flags
| Flag Group | Behavior |
|---|---|
| `PG_CPPFLAGS` | Adds Oracle SDK and OCI header include directories |
| `SHLIB_LINK` | Adds Oracle library search directories and links the Oracle shared library |
| `ORACLE_SHLIB` | Selects `oci` on Windows/Cygwin and `clntsh` otherwise |
| `with_llvm` | Forced to `no` to avoid LLVM byte code generation |
| `AdditionalDependencies` | Links `postgres.lib`, `oci.lib`, and `delayimp.lib` on Windows |
| `DelayLoadDLLs` | Delays loading `oci.dll` until first use on Windows |

**Section sources**
- [Makefile:1-42](file://Makefile#L1-L42)
- [README.oracle_fdw:1083-1120](file://README.oracle_fdw#L1083-L1120)
- [README.oracle_fdw:1120-1165](file://README.oracle_fdw#L1120-L1165)
- [msvc/oracle_fdw.vcxproj:1-183](file://msvc/oracle_fdw.vcxproj#L1-L183)

## Compilation and Linking Details
### Source Composition
The extension compiles these source files:
- `oracle_fdw.c`
- `oracle_gis.c`
- `oracle_utils.c`
- `oracle_msvc.c` on Windows

The generated shared object is named after `MODULE_big`, which is `oracle_fdw`. On Unix-like systems this becomes the PostgreSQL extension shared library. On Windows it becomes `oracle_fdw.dll`.

### Oracle Shared Library Selection
| Platform family | Oracle shared library name |
|---|---|
| Windows (`PORTNAME = win32`) | `oci` |
| Cygwin (`PORTNAME = cygwin`) | `oci` |
| Other Unix-like systems | `clntsh` |

### Runtime Delay Loading on Windows
The Windows build delays loading `oci.dll`. If the Oracle client cannot be loaded or if required exports are missing, the delay-load hook reports a PostgreSQL error:
- Missing `oci.dll` indicates no Oracle client was found or the environment is misconfigured.
- Missing exported function indicates an incompatible Oracle client version.

```mermaid
sequenceDiagram
    participant PostgreSQL as "PostgreSQL Server"
    participant Extension as "oracle_fdw.dll"
    participant DelayLoader as "Windows Delay Loader"
    participant OCIDLL as "oci.dll"

    PostgreSQL->>Extension: Load extension
    Extension->>DelayLoader: First use of Oracle client function
    DelayLoader->>OCIDLL: Load oci.dll
    alt oci.dll missing
        DelayLoader-->>Extension: Load failure
        Extension-->>PostgreSQL: Report missing Oracle client
    else oci.dll present but incompatible
        DelayLoader-->>Extension: Export lookup failure
        Extension-->>PostgreSQL: Report incompatible Oracle client
    else success
        OCIDLL-->>Extension: Function available
        Extension-->>PostgreSQL: Continue normal operation
    end
```

**Diagram sources**
- [msvc/oracle_msvc.c:1-60](file://msvc/oracle_msvc.c#L1-L60)
- [msvc/oracle_fdw.vcxproj:1-183](file://msvc/oracle_fdw.vcxproj#L1-L183)

**Section sources**
- [Makefile:1-42](file://Makefile#L1-L42)
- [msvc/oracle_fdw.vcxproj:1-183](file://msvc/oracle_fdw.vcxproj#L1-L183)
- [msvc/oracle_msvc.c:1-60](file://msvc/oracle_msvc.c#L1-L60)

## Common Build Issues
### PostgreSQL Development Headers Not Found
**Symptoms:**
- PGXS cannot be resolved.
- Compiler errors about missing PostgreSQL server headers.

**Causes:**
- PostgreSQL development packages are not installed.
- `pg_config` is not in `PATH`.

**Resolutions:**
- Install the PostgreSQL development package for your distribution.
- Ensure `pg_config` is available and returns valid paths.
- Verify PGXS discovery with `pg_config --pgxs`.

### Oracle SDK Headers Not Found
**Symptoms:**
- Include path errors for Oracle SDK headers.
- Missing Oracle types or functions during compilation.

**Causes:**
- `ORACLE_HOME` is not set.
- Instant Client include directories are not discoverable.
- Incorrect architecture mismatch.

**Resolutions:**
- Set `ORACLE_HOME` to the Oracle installation directory.
- Place Instant Client in a standard location so the Makefile can auto-discover it, or adjust include paths.
- Ensure Oracle client architecture matches PostgreSQL architecture.

### Shared Library Link Errors
**Symptoms:**
- Linker cannot find Oracle shared libraries.
- Undefined references to Oracle functions.

**Causes:**
- `ORACLE_HOME` library directories are not included in link search paths.
- Symbolic link `libclntsh.so` is missing on Unix-like Instant Client installations.
- Wrong Oracle client version.

**Resolutions:**
- Verify `SHLIB_LINK` includes Oracle library directories.
- Create the expected symbolic link for Instant Client if necessary.
- Use an Oracle client version compatible with the extension.

### Visual Studio Build Errors
**Symptoms:**
- Missing headers such as `sys/types.h`.
- Incorrect Oracle client or PostgreSQL paths.
- Unable to locate `postgres.lib` or `oci.lib`.

**Causes:**
- Missing Universal CRT SDK.
- Default property sheet paths do not match the local installation.
- Using a developer command prompt with the wrong architecture.

**Resolutions:**
- Install the Universal CRT SDK when using Visual Studio 2015 or later.
- Update `msvc/oracle_fdw.props` or pass `/p:OracleClient=` and `/p:PostgreSQL=` on the `msbuild` command line.
- Use the correct x86 or x64 developer command prompt.

### Architecture Mismatch
**Symptoms:**
- Runtime load failures.
- Link-time or runtime symbol errors.

**Cause:**
- PostgreSQL and Oracle client architectures differ.

**Resolution:**
- Use matching 32-bit or 64-bit installations for PostgreSQL, Oracle client, compiler toolchain, and extension.

**Section sources**
- [README.oracle_fdw:1083-1165](file://README.oracle_fdw#L1083-L1165)
- [Makefile:1-42](file://Makefile#L1-L42)
- [msvc/oracle_fdw.props:1-19](file://msvc/oracle_fdw.props#L1-L19)
- [msvc/oracle_msvc.c:1-60](file://msvc/oracle_msvc.c#L1-L60)

## Platform-Specific Troubleshooting
### Unix-like Systems
Checklist:
- PostgreSQL development headers and PGXS are installed.
- PostgreSQL was configured without LDAP support where required.
- `pg_config` is available.
- `ORACLE_HOME` points to a valid Oracle installation.
- Instant Client include and library paths are discoverable.
- `libclntsh.so` exists or is symlinked appropriately.

### Windows
Checklist:
- Visual Studio 2013 or later is installed.
- PostgreSQL headers and libraries are available.
- Oracle SDK headers and libraries are available.
- `oracle_fdw.sln` opens successfully.
- `oracle_fdw.props` contains correct `OracleClient` and `PostgreSQL` paths.
- `oci.dll` is reachable by the PostgreSQL server process at runtime.
- PATH includes the Oracle client directory if needed.

Runtime error guidance:
- If the server reports that `oci.dll` is not found, verify the PATH of the user running the PostgreSQL server.
- If running as a Windows service, update the system environment and restart the service.

**Section sources**
- [README.oracle_fdw:1083-1165](file://README.oracle_fdw#L1083-L1165)
- [README.oracle_fdw:1374-1390](file://README.oracle_fdw#L1374-L1390)
- [msvc/oracle_fdw.props:1-19](file://msvc/oracle_fdw.props#L1-L19)
- [msvc/oracle_msvc.c:1-60](file://msvc/oracle_msvc.c#L1-L60)

## Verification Checklist
Before installing or using the built extension, verify:

| Area | Check |
|---|---|
| PostgreSQL | Version is 15 or later and not an unsupported minor release |
| PostgreSQL development files | `pg_config --pgxs` succeeds |
| Oracle client | Version is 11.2 or later and matches PostgreSQL architecture |
| Oracle SDK | Headers and libraries are available |
| Environment | `ORACLE_HOME` is set on Unix-like systems; Visual Studio properties are correct on Windows |
| Compiler | GCC-compatible toolchain on Unix-like systems; Visual Studio 2013 or later on Windows |
| Build output | Shared library is produced in the expected location |
| Runtime | Oracle client library can be found by the PostgreSQL server |

## Conclusion
The Oracle FDW build setup has two clear paths. On Unix-like systems, rely on PGXS, `pg_config`, and `ORACLE_HOME`, with optional auto-discovery of Instant Client paths. On Windows, use the provided Visual Studio solution and configure Oracle client and PostgreSQL paths through the property sheet or command-line parameters. Correct architecture alignment, Oracle client version selection, and proper environment configuration are essential for successful compilation and runtime operation.