# Connection Management and Session Caching

<cite>
**Referenced Files in This Document**   
- [oracle_fdw.h](file://oracle_fdw.h)
- [oracle_fdw.c](file://oracle_fdw.c)
- [oracle_utils.c](file://oracle_utils.c)
- [README.oracle_fdw](file://README.oracle_fdw)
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
This document explains how oracle_fdw manages connections to Oracle databases, caches sessions, and integrates those resources with PostgreSQL backend processes. It focuses on the hierarchical cache structure of environment handles, server entries, and connection entries; session creation and reuse logic; lifecycle of `oracleSession`; connection pooling strategy; memory management and cleanup; authentication and connection string handling; error handling during connection establishment; and thread-safety considerations.

## Project Structure
The connection-management implementation is split across two files:
- `oracle_fdw.c` contains PostgreSQL integration: foreign-server option parsing, user-mapping lookup, state serialization, and calls into the OCI-oriented utilities.
- `oracle_utils.c` contains OCI-specific routines: the global cache, session acquisition, transaction callbacks, statement/LOB tracking, and resource teardown.
- `oracle_fdw.h` defines shared data structures used by both files.

```mermaid
graph TB
  subgraph "PostgreSQL Integration"
    FDW["oracle_fdw.c<br/>FDW options, user mapping, SQL plan path"]
  end

  subgraph "OCI Utilities"
    UTIL["oracle_utils.c<br/>Cache, getSession, transactions, cleanup"]
  end

  subgraph "Shared Types"
    HDR["oracle_fdw.h<br/>envEntry, srvEntry, connEntry, oracleSession"]
  end

  FDW --> UTIL
  FDW --> HDR
  UTIL --> HDR
```

**Diagram sources**
- [oracle_fdw.c:25-260](file://oracle_fdw.c#L25-L260)
- [oracle_utils.c:85-120](file://oracle_utils.c#L85-L120)
- [oracle_fdw.h:35-110](file://oracle_fdw.h#L35-L110)

**Section sources**
- [oracle_fdw.c:1-260](file://oracle_fdw.c#L1-L260)
- [oracle_utils.c:1-120](file://oracle_utils.c#L1-L120)
- [oracle_fdw.h:1-110](file://oracle_fdw.h#L1-L110)

## Core Components
The connection cache is a three-level hierarchy:

| Level | Structure | Purpose | Key Fields |
|---|---|---|---|
| Environment | `envEntry` | Per-NLS environment and error handle pool | `nls_lang`, `timezone`, `envhp`, `errhp`, `srvlist` |
| Server | `srvEntry` | Per-connect-string server handle and its cached sessions | `connectstring`, `srvhp`, `connlist`, `server_version[]` |
| Connection | `connEntry` | Per-user session over one server connection | `user`, `svchp`, `userhp`, `stmtlist`, `xact_level`, `readonly`, `dml_in_transaction` |
| Lightweight session | `oracleSession` | Per-call handle referencing cached layers plus per-statement state | `envp`, `srvp`, `connp`, `stmthp`, `have_nchar`, `server_version[]`, fetch counters |

Lifecycle summary:
- `envEntry` is created once per unique NLS/timezone setting for the process.
- `srvEntry` is created once per distinct connect string under each environment.
- `connEntry` is created once per Oracle username under each server entry.
- `oracleSession` is short-lived per call/query and points at cached entries.

```mermaid
classDiagram
  class envEntry {
    +char* nls_lang
    +char* timezone
    +void* envhp
    +void* errhp
    +envEntry* next
    +srvEntry* srvlist
  }

  class srvEntry {
    +char* connectstring
    +void* srvhp
    +srvEntry* next
    +connEntry* connlist
    +int server_version[5]
  }

  class connEntry {
    +char* user
    +void* svchp
    +void* userhp
    +void* geomtype
    +stmtHandleEntry* stmtlist
    +int xact_level
    +int readonly
    +int dml_in_transaction
    +connEntry* next
  }

  class oracleSession {
    +envEntry* envp
    +srvEntry* srvp
    +connEntry* connp
    +void* stmthp
    +int have_nchar
    +int server_version[5]
    +unsigned int last_batch
    +unsigned int fetched_rows
    +unsigned int current_row
  }

  envEntry "1" --> "*" srvEntry : "srvlist"
  srvEntry "1" --> "*" connEntry : "connlist"
  oracleSession --> envEntry : "points to"
  oracleSession --> srvEntry : "points to"
  oracleSession --> connEntry : "points to"
```

**Diagram sources**
- [oracle_fdw.h:35-110](file://oracle_fdw.h#L35-L110)

**Section sources**
- [oracle_fdw.h:35-110](file://oracle_fdw.h#L35-L110)

## Architecture Overview
Connection acquisition follows this flow:

```mermaid
sequenceDiagram
  participant PG as "PostgreSQL FDW layer"
  participant API as "oracleConnectServer"
  participant U as "oracleGetSession"
  participant OCI as "Oracle OCI"

  PG->>API: Resolve foreign server options and user mapping
  API-->>PG: Pass connectstring, user, password, nls_lang, timezone
  PG->>U: oracleGetSession(...)
  U->>U: Normalize inputs (nulls to empty strings)
  U->>U: Find or create envEntry by nls_lang/timezone
  U->>U: Find or create srvEntry by connectstring
  alt Server not connected
    U->>OCI: OCIServerAttach(connectstring)
    U->>U: Cache srvEntry
  end
  U->>U: Find or create connEntry by user
  alt No cached session
    U->>OCI: Allocate service/session/transaction handles
    U->>OCI: Set MODULE/ACTION/DRIVER_NAME
    U->>OCI: OCISessionBegin(user/password or external auth)
    U->>U: Cache connEntry
    U->>U: Register PostgreSQL transaction callback
  end
  U->>U: Start remote transaction if needed
  U->>U: Create oracleSession pointing to cached entries
  U-->>PG: Return lightweight session
```

**Diagram sources**
- [oracle_fdw.c:2872-3119](file://oracle_fdw.c#L2872-L3119)
- [oracle_fdw.c:6046-6119](file://oracle_fdw.c#L6046-L6119)
- [oracle_utils.c:118-613](file://oracle_utils.c#L118-L613)

## Detailed Component Analysis

### Hierarchical Cache: envEntry, srvEntry, connEntry
- Global cache head: `static struct envEntry *envlist = NULL`.
- Lookup order:
  - By `nls_lang` to find `envEntry`.
  - Under that environment, by `connectstring` to find `srvEntry`.
  - Under that server, by `user` to find `connEntry`.
- Each level maintains a singly linked list (`next`) and a child list pointer (`srvlist`, `connlist`).
- Transactional state lives on `connEntry`:
  - `xact_level`: zero means no active transaction; one means main transaction; greater values indicate subtransactions via savepoints.
  - `readonly`: marks read-only isolation behavior.
  - `dml_in_transaction`: tracks whether any DML has occurred in the current transaction.

Cleanup functions operate bottom-up:
- `closeSession`: terminates the Oracle session, frees service/session/transaction handles, removes `connEntry`, optionally detaches server if it was the last session.
- `disconnectServer`: detaches from the server, frees server handle, removes `srvEntry`.
- `removeEnvironment`: frees error/environment handles, removes `envEntry`.

**Section sources**
- [oracle_utils.c:85-120](file://oracle_utils.c#L85-L120)
- [oracle_utils.c:4180-4460](file://oracle_utils.c#L4180-L4460)

### Session Creation and Reuse
Key function: `oracleGetSession`.

Behavior highlights:
- Normalizes null parameters to empty strings.
- Ensures PostGIS OID is initialized before use.
- Finds or creates `envEntry` based on `nls_lang` and `timezone`, then applies Oracle environment settings (`NLS_LANG`, `ORA_SDTZ`).
- Creates OCI environment and error handles when necessary and restores PostgreSQL signal handlers.
- Finds or creates `srvEntry` by exact `connectstring`; validates connectivity using `OCI_ATTR_SERVER_STATUS`; cleans up stale entries automatically.
- For new servers, performs `OCIServerAttach`.
- Finds or creates `connEntry` by `user`; authenticates via `OCISessionBegin` using either RDBMS credentials or external authentication when the username is empty.
- Sets Oracle session attributes: module, action (process ID), driver name, username, and password.
- Registers a PostgreSQL transaction callback against `connEntry` so commits/rollbacks are propagated to Oracle.
- Starts an Oracle transaction when none exists, honoring the requested isolation level; includes retry-on-fatal-error logic for specific network/server errors.
- Allocates a lightweight `oracleSession` that references cached handles and initializes fetch metadata.
- Establishes Oracle savepoints up to the current PostgreSQL subtransaction level.

Connection reuse policy:
- One server connection per distinct connect string per environment.
- One user session per server connection.
- Multiple PostgreSQL queries can share the same `oracleSession` only within the same execution context; typically, a new `oracleSession` is allocated per query or function call but reuses the underlying cached handles.

**Section sources**
- [oracle_utils.c:118-613](file://oracle_utils.c#L118-L613)

### Lifecycle of oracleSession and Relationship to PostgreSQL Backend Processes
- `oracleSession` is allocated with PostgreSQL memory allocation and points at cached OCI handles.
- It holds:
  - Pointers to the cached `envEntry`, `srvEntry`, and `connEntry`.
  - A per-call statement handle reference (`stmthp`) tracked in the connection’s statement list.
  - Fetching state (`last_batch`, `fetched_rows`, `current_row`).
  - The effective server version snapshot.
- Statement lifecycle:
  - When preparing or executing queries, statement handles are registered with the connection via `registerStmt`.
  - LOB locators are attached to statements and freed together with the statement.
  - `oracleCloseStatement` ensures the statement is unregistered and freed if still open.
- Transaction lifecycle:
  - `oracleRegisterCallback` registers `oracleEndTransaction` and `oracleEndSubtransaction` against `connEntry`.
  - On commit/rollback, these functions close all statement handles, free OCI caches, and issue `OCITransCommit` or `OCITransRollback`.
  - Subtransaction rollbacks translate to `ROLLBACK TO SAVEPOINT sN` in Oracle.
- Process association:
  - The Oracle session’s `ACTION` attribute is set to the PostgreSQL backend PID, aiding tracing and diagnostics.

```mermaid
flowchart TD
  Start(["Query begins"]) --> GetSess["Call oracleGetSession"]
  GetSess --> CacheCheck{"Cached env/srv/conn?"}
  CacheCheck -->|No| BuildHandles["Create OCI env/server/service/session/transaction handles"]
  CacheCheck -->|Yes| UseCache["Reuse cached handles"]
  BuildHandles --> Auth["Authenticate (RDBMS or external)"]
  Auth --> TxStart["Start remote transaction if needed"]
  UseCache --> TxStart
  TxStart --> Savepoints["Set Oracle savepoints up to PG subtransaction level"]
  Savepoints --> NewSession["Allocate oracleSession"]
  NewSession --> Execute["Execute query / fetch rows"]
  Execute --> EndTx["PG commit/rollback triggers callbacks"]
  EndTx --> Cleanup["Free statements, LOBs, commit/rollback remote"]
  Cleanup --> Done(["Done"])
```

**Diagram sources**
- [oracle_utils.c:118-613](file://oracle_utils.c#L118-L613)
- [oracle_utils.c:706-950](file://oracle_utils.c#L706-L950)

**Section sources**
- [oracle_fdw.h:70-110](file://oracle_fdw.h#L70-L110)
- [oracle_utils.c:614-750](file://oracle_utils.c#L614-L750)
- [oracle_utils.c:706-950](file://oracle_utils.c#L706-L950)

### Connection Pooling Strategy
oracle_fdw implements a process-wide, coarse-grained connection pool:
- Pools are keyed by:
  - Environment: NLS locale and timezone combination.
  - Server: Exact connect string.
  - User: Oracle username.
- This avoids repeated authentication and server attach overhead for repeated access patterns.
- There is no per-query connection limit or idle timeout mechanism in the code analyzed here; connections remain cached until explicit shutdown or forced cleanup on disconnect scenarios.
- Read-only optimization:
  - Read-only transactions avoid savepoint complexity and rely on Oracle’s statement-level rollback semantics.

```mermaid
graph LR
  E["envEntry<br/>by NLS/timezone"] --> S["srvEntry<br/>by connectstring"]
  S --> C["connEntry<br/>by user"]
  C --> Q["Queries reuse the same session"]
```

**Diagram sources**
- [oracle_utils.c:118-613](file://oracle_utils.c#L118-L613)

**Section sources**
- [oracle_utils.c:118-613](file://oracle_utils.c#L118-L613)

### Memory Management and Cleanup Procedures
- Persistent allocations:
  - `envEntry.nls_lang`, `envEntry.timezone`, `srvEntry.connectstring`, `connEntry.user` are duplicated with `strdup` and freed during teardown.
  - Handle lists (`stmtlist`, LOB locators) are maintained per connection.
- Temporary allocations:
  - `oracleSession` is allocated per call and released by the caller through normal PostgreSQL memory context rules.
- Cleanup paths:
  - `oracleShutdown`: closes all connections, frees handles, terminates Oracle.
  - `oracleCloseConnections`: iterates the cache and tears down sessions, servers, and environments.
  - `closeSession`: ends session, frees service/session/transaction handles, removes `connEntry`, optionally detaches server.
  - `disconnectServer`: detaches server, frees server handle, removes `srvEntry`.
  - `removeEnvironment`: frees error/environment handles, resets environment variables, removes `envEntry`.
  - `freeStmt` and LOB locator lists ensure LOB descriptors are released with statements.

Error-safe patterns:
- Many teardown helpers guard against missing cache entries and suppress messages in controlled contexts via a `silent` flag.
- On fatal server errors during transaction start, the code retries once after reconnecting.

**Section sources**
- [oracle_utils.c:750-950](file://oracle_utils.c#L750-L950)
- [oracle_utils.c:4180-4460](file://oracle_utils.c#L4180-L4460)

### Authentication Methods and Connection String Handling
Authentication:
- If a non-empty username is provided, `OCISessionBegin` uses RDBMS credentials.
- If the username is empty, external authentication is used (`OCI_CRED_EXT`).
- Username and password are set via session attributes before authentication.
- The module, action (PID), and driver name are set for observability.

Connection string:
- The connect string comes from the foreign server configuration and is passed to `OCIServerAttach`.
- Exact string matching is used for caching; any difference results in a separate server entry.

PostgreSQL-side resolution:
- Foreign server options include `dbserver`, `nls_lang`, `set_timezone`, `user`, and `password`.
- `oracleConnectServer` extracts these options and forwards them to `oracleGetSession`.

**Section sources**
- [oracle_utils.c:118-613](file://oracle_utils.c#L118-L613)
- [oracle_fdw.c:2872-3119](file://oracle_fdw.c#L2872-L3119)
- [oracle_fdw.c:6046-6119](file://oracle_fdw.c#L6046-L6119)

### Error Handling During Connection Establishment
- All OCI calls go through `checkerr`, which captures Oracle error text for diagnostics.
- Errors during environment, server, service, session, or transaction creation are reported with detailed context, including optional foreign table names where available.
- Network/server termination errors during transaction start trigger automatic reconnect and retry once.
- Stale server connections are detected via `OCI_ATTR_SERVER_STATUS`; such entries are cleaned up before reconnecting.
- Shutdown and cancel operations suppress diagnostic noise during controlled teardown.

**Section sources**
- [oracle_utils.c:118-613](file://oracle_utils.c#L118-L613)

### Concurrent Access and Thread Safety
- The cache is a global linked list accessed without explicit mutexes in the analyzed code.
- In PostgreSQL, each backend process has its own address space; the cache is process-local, avoiding cross-process races.
- Within a single backend process, multiple parallel workers may hold concurrent `oracleSession` instances. Because the code relies on OCI handle types and does not serialize access to the cache, concurrency safety depends on OCI’s internal protections and the fact that each session is bound to a specific server and user.
- Shared mutable state includes:
  - `envlist` and nested lists.
  - `connEntry.xact_level`, `readonly`, `dml_in_transaction`.
  - Statement and LOB locator lists.
- Best practices:
  - Avoid sharing a single `oracleSession` across parallel tasks; allocate per task.
  - Ensure transactions complete normally so callbacks clean up state consistently.
  - Use the provided cleanup APIs (`oracleCloseConnections`, `oracleShutdown`) at appropriate times.

**Section sources**
- [oracle_utils.c:85-120](file://oracle_utils.c#L85-L120)
- [oracle_utils.c:614-750](file://oracle_utils.c#L614-L750)

### Code Examples: Patterns and Resource Cleanup
Below are conceptual examples described in terms of function calls and responsibilities. Replace placeholder names with actual identifiers in your code.

- Acquire a session and run a query:
  1. Resolve foreign server options and user mapping to obtain connect string, user, password, and NLS settings.
     - See: [oracle_fdw.c:2872-3119](file://oracle_fdw.c#L2872-L3119), [oracle_fdw.c:6046-6119](file://oracle_fdw.c#L6046-L6119).
  2. Call `oracleGetSession` with those parameters.
     - See: [oracle_utils.c:118-613](file://oracle_utils.c#L118-L613).
  3. Prepare and execute the query; register statements via internal registration.
  4. Close the statement when done.
     - See: [oracle_utils.c:614-750](file://oracle_utils.c#L614-L750).

- Explicitly release all connections in the current process:
  - Call `oracleCloseConnections` to tear down cached sessions, servers, and environments.
  - See: [oracle_utils.c:614-750](file://oracle_utils.c#L614-L750).

- Clean up on backend exit:
  - Call `oracleShutdown` to terminate Oracle and free all resources.
  - See: [oracle_utils.c:750-950](file://oracle_utils.c#L750-L950).

- Inspect diagnostics and control connection visibility:
  - The extension exposes `oracle_close_connections()` and `oracle_diag()` for users.
  - See: [README.oracle_fdw](file://README.oracle_fdw).

**Section sources**
- [oracle_fdw.c:2872-3119](file://oracle_fdw.c#L2872-L3119)
- [oracle_fdw.c:6046-6119](file://oracle_fdw.c#L6046-L6119)
- [oracle_utils.c:614-950](file://oracle_utils.c#L614-L950)
- [README.oracle_fdw](file://README.oracle_fdw)

## Dependency Analysis
High-level dependencies:

```mermaid
graph TB
  A["oracle_fdw.c"] --> B["oracle_utils.c"]
  A --> C["oracle_fdw.h"]
  B --> C
  B --> D["Oracle OCI headers"]
```

- `oracle_fdw.c` depends on PostgreSQL catalog and FDW APIs and on `oracle_utils.c` for connection management.
- `oracle_utils.c` depends on Oracle OCI for all database interactions.
- `oracle_fdw.h` is the shared contract between the two modules.

**Diagram sources**
- [oracle_fdw.c:1-260](file://oracle_fdw.c#L1-L260)
- [oracle_utils.c:1-120](file://oracle_utils.c#L1-L120)
- [oracle_fdw.h:1-110](file://oracle_fdw.h#L1-L110)

**Section sources**
- [oracle_fdw.c:1-260](file://oracle_fdw.c#L1-L260)
- [oracle_utils.c:1-120](file://oracle_utils.c#L1-L120)
- [oracle_fdw.h:1-110](file://oracle_fdw.h#L1-L110)

## Performance Considerations
- Reusing cached server and user sessions reduces authentication and connection setup costs.
- Prefetch and dynamic query buffering exist elsewhere in the codebase; connection caching complements them by minimizing round trips for handshakes.
- Read-only transactions avoid unnecessary savepoint overhead.
- Excessive diversity of connect strings, NLS locales, or timezones increases cache fragmentation and memory usage.
- Monitoring Oracle session attributes (`MODULE`, `ACTION`, `DRIVER_NAME`) helps identify long-lived connections and potential leaks.

## Troubleshooting Guide
Common issues and remedies:
- Cannot connect to Oracle server:
  - Verify the connect string and server reachability.
  - Check error details returned by `checkerr`-wrapped calls.
  - See connection error paths around server attach and session begin.
  - References: [oracle_utils.c:118-613](file://oracle_utils.c#L118-L613).

- Authentication failure:
  - Confirm username/password or external authentication configuration.
  - Ensure user mapping options are correct.
  - References: [oracle_utils.c:118-613](file://oracle_utils.c#L118-L613), [oracle_fdw.c:2872-3119](file://oracle_fdw.c#L2872-L3119).

- Lost connection during transaction start:
  - The code retries once for specific fatal errors; if it fails again, inspect network and server logs.
  - References: [oracle_utils.c:118-613](file://oracle_utils.c#L118-L613).

- Leaked or unexpected Oracle sessions:
  - Use `oracle_close_connections()` to force-close cached connections in the current session.
  - References: [README.oracle_fdw](file://README.oracle_fdw), [oracle_utils.c:614-750](file://oracle_utils.c#L614-L750).

- Diagnosing environment and versions:
  - Use `oracle_diag()` to print wrapper, PostgreSQL, and Oracle client versions and relevant environment variables.
  - Reference: [README.oracle_fdw](file://README.oracle_fdw).

**Section sources**
- [oracle_utils.c:118-613](file://oracle_utils.c#L118-L613)
- [oracle_fdw.c:2872-3119](file://oracle_fdw.c#L2872-L3119)
- [README.oracle_fdw](file://README.oracle_fdw)

## Conclusion
oracle_fdw’s connection management centers on a process-wide, hierarchical cache keyed by NLS environment, connect string, and Oracle user. Sessions are created lazily, authenticated efficiently, and reused across queries to reduce overhead. Transactional state is tracked per connection and synchronized with PostgreSQL via callbacks. Memory and OCI handles are systematically released through well-defined teardown functions. While concurrency safety relies on process isolation and OCI internals, best practices recommend per-task sessions and disciplined cleanup. External diagnostics and explicit connection-closing utilities aid operational control and troubleshooting.