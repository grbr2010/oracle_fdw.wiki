# Transaction Model and Isolation Levels

<cite>
**Referenced Files in This Document**   
- [oracle_fdw.c](file://oracle_fdw.c)
- [oracle_fdw.h](file://oracle_fdw.h)
- [oracle_utils.c](file://oracle_utils.c)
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
This document explains how oracle_fdw models transactions between PostgreSQL and Oracle. The key design is that a single Oracle session may serve multiple PostgreSQL sessions, but each cached Oracle connection tracks the state of one remote transaction at a time. That remote transaction starts when the first statement needs it, uses savepoints for PostgreSQL subtransactions, and commits before the local PostgreSQL transaction commits. DML tracking ensures that the wrapper can determine whether remote data was modified, which matters for read-only isolation and for two-phase commit behavior.

## Project Structure
The transaction model spans three files:

- `oracle_fdw.h` defines shared structures for connection caching, per-connection transaction state, and isolation-level enumeration.
- `oracle_utils.c` implements OCI-based session management, remote transaction start/commit/rollback, and savepoint handling.
- `oracle_fdw.c` integrates with PostgreSQL’s transaction manager, registers callbacks, parses configuration, and enforces policy around prepared transactions.

```mermaid
graph TB
  PG["PostgreSQL Transaction Manager"] --> FDW["oracle_fdw.c<br/>transactionCallback / subtransactionCallback"]
  FDW --> UTIL["oracle_utils.c<br/>oracleEndTransaction / oracleEndSubtransaction"]
  UTIL --> OCI["Oracle Server"]
  FDW -->|configuration| FDW
  UTIL -->|cached handles| CACHE["Connection cache<br/>env/srv/conn entries"]
```

**Diagram sources**
- [oracle_fdw.c:7078-7140](file://oracle_fdw.c#L7078-L7140)
- [oracle_utils.c:720-960](file://oracle_utils.c#L720-L960)
- [oracle_fdw.h:40-100](file://oracle_fdw.h#L40-L100)

**Section sources**
- [oracle_fdw.h:40-100](file://oracle_fdw.h#L40-L100)
- [oracle_utils.c:720-960](file://oracle_utils.c#L720-L960)
- [oracle_fdw.c:7078-7140](file://oracle_fdw.c#L7078-L7140)

## Core Components
- Per-connection state: Each cached Oracle connection tracks whether it owns an active remote transaction, whether that transaction is read-only, and whether DML has been executed inside it.
- Isolation level: The server or table configuration selects one of three internal levels, mapped to Oracle OCI options.
- Savepoints: For non-read-only transactions, Oracle savepoints are created for PostgreSQL subtransactions.
- Commit ordering: Remote commits happen on PostgreSQL pre-commit; the final local commit ignores remote errors because the remote side should already be committed.
- Prepared transaction protection: Transactions touching remote tables cannot be prepared.

Key definitions and fields:

| Concept | Location | Meaning |
|---|---|---|
| Connection entry | `connEntry` in header | Holds service/session handles, statement list, transaction nesting depth, read-only flag, and DML-in-transaction flag |
| Isolation enum | `oraIsoLevel` | `ORA_TRANS_READ_COMMITTED`, `ORA_TRANS_READ_ONLY`, `ORA_TRANS_SERIALIZABLE` |
| Default isolation | `DEFAULT_ISOLATION_LEVEL` | Defaults to serializable unless configured otherwise |
| DML flag | `dml_in_transaction` | Indicates whether any DML has run on this connection during the current remote transaction |
| Read-only flag | `readonly` | Derived from isolation level; suppresses certain error reporting during end-of-transaction cleanup |
| Nesting level | `xact_level` | Tracks whether the connection is idle, in the main remote transaction, or under a subtransaction savepoint |

**Section sources**
- [oracle_fdw.h:40-100](file://oracle_fdw.h#L40-L100)
- [oracle_fdw.h:210-220](file://oracle_fdw.h#L210-L220)
- [oracle_fdw.c:530-600](file://oracle_fdw.c#L530-L600)
- [oracle_utils.c:530-610](file://oracle_utils.c#L530-L610)

## Architecture Overview
The transaction lifecycle connects PostgreSQL events to OCI calls through callbacks and session acquisition.

```mermaid
sequenceDiagram
    participant PG as "PostgreSQL"
    participant FDW as "oracle_fdw.c"
    participant UTIL as "oracle_utils.c"
    participant ORA as "Oracle"

    PG->>FDW: "XACT_EVENT_PRE_COMMIT"
    FDW->>UTIL: "oracleEndTransaction(conn, is_commit=1)"
    UTIL->>ORA: "OCITransCommit"
    ORA-->>UTIL: "success or error"
    UTIL-->>FDW: "result"
    FDW-->>PG: "continue local commit"

    PG->>FDW: "XACT_EVENT_ABORT"
    FDW->>UTIL: "oracleEndTransaction(conn, is_commit=0)"
    UTIL->>ORA: "OCITransRollback"
    ORA-->>UTIL: "success or error"
    UTIL-->>FDW: "result"
    FDW-->>PG: "abort continues"

    PG->>FDW: "XACT_EVENT_PRE_PREPARE"
    FDW-->>PG: "error: cannot prepare transaction using remote tables"
```

**Diagram sources**
- [oracle_fdw.c:7078-7140](file://oracle_fdw.c#L7078-L7140)
- [oracle_utils.c:720-880](file://oracle_utils.c#L720-L880)

## Detailed Component Analysis

### Connection and Session Lifecycle
When a query needs Oracle access, `oracleGetSession` locates or creates a cached environment, server, user session, and transaction handle. It maps the requested isolation level to an OCI transaction mode, starts a remote transaction if none exists, marks the connection as read-only when appropriate, and sets up savepoints matching the current PostgreSQL nesting level.

Important behaviors:
- If the server connection is lost, session creation retries once for specific termination errors.
- The connection’s `xact_level` becomes `1` after starting the main remote transaction.
- The connection’s `readonly` flag is set based on isolation level.
- Savepoints are created up to the current PostgreSQL transaction nesting level.

```mermaid
flowchart TD
  Start(["oracleGetSession"]) --> MapIsolation["Map isolation_level to OCI option"]
  MapIsolation --> FindEnv["Find or create environment/server handle"]
  FindEnv --> FindConn["Find or authenticate user session"]
  FindConn --> HasTx{"Active remote transaction?"}
  HasTx -->|No| StartTx["OCITransStart with selected isolation"]
  StartTx --> SetFlags["Set readonly and xact_level"]
  HasTx -->|Yes| SetFlags
  SetFlags --> Savepoints["Create savepoints up to PostgreSQL nest level"]
  Savepoints --> Return(["Return oracleSession"])
```

**Diagram sources**
- [oracle_utils.c:280-610](file://oracle_utils.c#L280-L610)

**Section sources**
- [oracle_utils.c:280-610](file://oracle_utils.c#L280-L610)

### Two-Phase Commit Semantics
oracle_fdw does not use Oracle XA or PostgreSQL’s distributed two-phase commit protocol directly. Instead, it enforces a strict ordering:

1. On PostgreSQL `PRE_COMMIT`, the wrapper asks each relevant connection to commit its remote transaction.
2. The local PostgreSQL transaction then commits.
3. At `COMMIT`, the wrapper again calls the end-of-transaction routine with a “no error” flag so that a second attempt does not raise an error even if the remote transaction is already closed.

Prepared transactions that touch remote tables are rejected early:

- On `PRE_PREPARE`, the wrapper raises an error indicating that a transaction using remote tables cannot be prepared.

This guarantees that Oracle changes are durable before PostgreSQL reports success.

```mermaid
stateDiagram-v2
  [*] --> Idle
  Idle --> Active : "first statement needs Oracle"
  Active --> CommittedRemote : "POSTGRES PRE_COMMIT"
  CommittedRemote --> LocalCommit : "POSTGRES COMMIT"
  Active --> RolledBack : "POSTGRES ABORT"
  LocalCommit --> Idle : "remote commit already done"
  RolledBack --> Idle : "remote rollback complete"
```

**Diagram sources**
- [oracle_fdw.c:7078-7140](file://oracle_fdw.c#L7078-L7140)
- [oracle_utils.c:720-880](file://oracle_utils.c#L720-L880)

**Section sources**
- [oracle_fdw.c:7078-7140](file://oracle_fdw.c#L7078-L7140)
- [oracle_utils.c:720-880](file://oracle_utils.c#L720-L880)

### DML Tracking with `dml_in_transaction`
Each cached connection maintains `dml_in_transaction`. When a DML operation executes against Oracle, the wrapper sets this flag. Before committing or rolling back, the wrapper clears it. A helper scans all cached connections to report whether any of them have performed DML in the current transaction scope.

This flag affects:
- Read-only isolation: read-only transactions do not need savepoint processing.
- Error suppression: some end-of-transaction cleanup operations ignore errors for read-only connections.
- Potential future enforcement: DML detection can gate decisions about whether a remote transaction must participate in commit ordering.

```mermaid
flowchart TD
  BeginDML["Execute DML against Oracle"] --> Mark["Set dml_in_transaction = 1"]
  EndTx["oracleEndTransaction"] --> Clear["Clear dml_in_transaction"]
  Check["oracleDmlInTransaction()"] --> Scan["Scan all cached connections"]
  Scan --> Any{"Any connection has DML?"}
  Any -->|Yes| True["Return true"]
  Any -->|No| False["Return false"]
```

**Diagram sources**
- [oracle_utils.c:650-710](file://oracle_utils.c#L650-L710)
- [oracle_utils.c:720-760](file://oracle_utils.c#L720-L760)

**Section sources**
- [oracle_fdw.h:40-100](file://oracle_fdw.h#L40-L100)
- [oracle_utils.c:650-710](file://oracle_utils.c#L650-L710)
- [oracle_utils.c:720-760](file://oracle_utils.c#L720-L760)

### Isolation Level Handling and Mapping
The supported isolation values are:

| oracle_fdw isolation | PostgreSQL intent | Oracle mapping | Behavior |
|---|---|---|---|
| `serializable` | Serializable-like isolation | `OCI_TRANS_SERIALIZABLE` | Starts Oracle with serializable semantics |
| `read_committed` | Read-committed isolation | `OCI_TRANS_NEW` | Starts a new Oracle transaction per request context where applicable |
| `read_only` | Read-only transaction | `OCI_TRANS_READONLY` | Marks the remote transaction read-only; disables savepoint work and suppresses some end-of-transaction errors |

The default is serializable. Configuration comes from foreign server options, and the same value is propagated into plan data used by both SELECT and DML execution paths.

```mermaid
flowchart TD
  Config["isolation_level option"] --> Parse["getIsolationLevel()"]
  Parse --> Valid{"Valid value?"}
  Valid -->|No| Error["Configuration error"]
  Valid -->|Yes| Store["Store oraIsoLevel in fdwState"]
  Store --> Use["Use during session creation and query planning"]
```

**Diagram sources**
- [oracle_fdw.c:7551-7570](file://oracle_fdw.c#L7551-L7570)
- [oracle_utils.c:280-310](file://oracle_utils.c#L280-L310)

**Section sources**
- [oracle_fdw.c:7551-7570](file://oracle_fdw.c#L7551-L7570)
- [oracle_utils.c:280-310](file://oracle_utils.c#L280-L310)

### Savepoint Support and Subtransaction Rollback
For non-read-only transactions, oracle_fdw creates Oracle savepoints named according to the PostgreSQL nesting level. On subtransaction abort, it rolls back to the corresponding savepoint. On subtransaction commit, no explicit release is needed because reusing the same savepoint name overwrites the previous marker.

If an implicit commit ends the remote transaction—for example, due to DDL—then a subsequent rollback-to-savepoint fails with a specific Oracle error code. The wrapper treats that case specially: it logs that the remote transaction was already ended, resets the connection’s transaction level, and does not mask the original subtransaction failure.

```mermaid
flowchart TD
  AbortSub["PostgreSQL subtransaction abort"] --> CheckLevel{"Current remote xact_level >= savepoint level?"}
  CheckLevel -->|No| Ignore["Ignore: remote state already below savepoint"]
  CheckLevel -->|Yes| ReadOnly{"Read-only transaction?"}
  ReadOnly -->|Yes| Skip["Skip savepoint rollback"]
  ReadOnly -->|No| Rollback["ROLLBACK TO SAVEPOINT sN"]
  Rollback --> ImplicitCommit{"ORA-01086?"}
  ImplicitCommit -->|Yes| Reset["Reset xact_level and return"]
  ImplicitCommit -->|No| Success["Savepoint rolled back successfully"]
```

**Diagram sources**
- [oracle_fdw.c:6619-6630](file://oracle_fdw.c#L6619-L6630)
- [oracle_utils.c:880-1040](file://oracle_utils.c#L880-L1040)

**Section sources**
- [oracle_fdw.c:6619-6630](file://oracle_fdw.c#L6619-L6630)
- [oracle_utils.c:880-1040](file://oracle_utils.c#L880-L1040)

### Error Recovery and Cleanup
End-of-transaction routines perform careful cleanup:

- Close all open statements and associated LOB descriptors.
- Free cached objects that might remain after errors.
- Reset the connection’s transaction level.
- Commit or roll back only when there is an active remote transaction.
- Suppress errors for read-only transactions where appropriate.

Cancellation and process shutdown also play a role:

- Cancellation sends break requests to all servers.
- Process exit shuts down Oracle and closes connections without raising errors.

```mermaid
flowchart TD
  EndTx["oracleEndTransaction"] --> Cleanup["Close statements and free LOBs"]
  Cleanup --> FreeCache["Free OCI caches"]
  FreeCache --> HasTx{"xact_level > 0?"}
  HasTx -->|No| Exit["Return"]
  HasTx -->|Yes| Decide{"Commit or Rollback?"}
  Decide --> Commit["OCITransCommit"]
  Decide --> Rollback["OCITransRollback"]
  Commit --> Done(["Done"])
  Rollback --> Done
```

**Diagram sources**
- [oracle_utils.c:720-880](file://oracle_utils.c#L720-L880)

**Section sources**
- [oracle_utils.c:720-880](file://oracle_utils.c#L720-L880)

### Relationship Between PostgreSQL Transaction State and Oracle Session State
The mapping is coordinated by two callbacks:

- `subtransactionCallback`: invoked for subtransaction events; triggers savepoint rollback or alignment.
- `transactionCallback`: invoked for top-level transaction events; performs remote commit, rejects prepared transactions, and handles rollback.

```mermaid
sequenceDiagram
    participant PG as "PostgreSQL"
    participant FDW as "oracle_fdw.c"
    participant UTIL as "oracle_utils.c"

    PG->>FDW: "SUBXACT_EVENT_ABORT_SUB"
    FDW->>UTIL: "oracleEndSubtransaction(conn, nest_level, is_commit=false)"

    PG->>FDW: "XACT_EVENT_PRE_COMMIT"
    FDW->>UTIL: "oracleEndTransaction(conn, is_commit=true)"

    PG->>FDW: "XACT_EVENT_ABORT"
    FDW->>UTIL: "oracleEndTransaction(conn, is_commit=false)"
```

**Diagram sources**
- [oracle_fdw.c:6619-6630](file://oracle_fdw.c#L6619-L6630)
- [oracle_fdw.c:7078-7140](file://oracle_fdw.c#L7078-L7140)
- [oracle_utils.c:880-1040](file://oracle_utils.c#L880-L1040)
- [oracle_utils.c:720-880](file://oracle_utils.c#L720-L880)

## Dependency Analysis
The following diagram shows how transaction-related responsibilities are distributed:

```mermaid
graph LR
  Header["oracle_fdw.h<br/>types, connEntry, oraIsoLevel"] --> Utils["oracle_utils.c<br/>session, tx start/commit/rollback, savepoints"]
  Header --> Fdw["oracle_fdw.c<br/>callbacks, config, policy"]
  Fdw --> Utils
  Utils --> OCI["OCI / Oracle Server"]
```

**Diagram sources**
- [oracle_fdw.h:40-100](file://oracle_fdw.h#L40-L100)
- [oracle_utils.c:280-610](file://oracle_utils.c#L280-L610)
- [oracle_fdw.c:7078-7140](file://oracle_fdw.c#L7078-L7140)

**Section sources**
- [oracle_fdw.h:40-100](file://oracle_fdw.h#L40-L100)
- [oracle_utils.c:280-610](file://oracle_utils.c#L280-L610)
- [oracle_fdw.c:7078-7140](file://oracle_fdw.c#L7078-L7140)

## Performance Considerations
- Long-running remote transactions keep Oracle resources such as undo and locks alive. Keep transactions short and avoid holding Oracle sessions open across many unrelated operations.
- Prefetch and LOB prefetch settings affect I/O volume but do not change transaction semantics; they still occur within the same remote transaction context.
- Read-only isolation avoids savepoint overhead and reduces rollback complexity.
- Reusing cached connections avoids repeated authentication and session setup costs, but increases the risk of long-lived remote state if the application keeps transactions open.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide

### Cannot Prepare a Transaction Using Remote Tables
If a transaction modifies Oracle data and then attempts to prepare, oracle_fdw rejects preparation.

- Symptom: Error indicating that a transaction that used remote tables cannot be prepare.
- Cause: The wrapper detects remote usage and refuses `PRE_PREPARE`.
- Resolution: Do not use prepared transactions with Oracle foreign tables, or redesign to avoid preparing such transactions.

**Section sources**
- [oracle_fdw.c:7078-7140](file://oracle_fdw.c#L7078-L7140)

### Savepoint Rollback Fails After Implicit Commit
- Symptom: Error related to saving or rolling back to a savepoint.
- Cause: An implicit commit ended the remote transaction before the savepoint rollback ran.
- Behavior: The wrapper recognizes the specific Oracle error and resets the remote transaction state rather than masking the original failure.
- Resolution: Avoid DDL or other statements that implicitly commit while a subtransaction expects its savepoint to exist.

**Section sources**
- [oracle_utils.c:880-1040](file://oracle_utils.c#L880-L1040)

### Remote Commit Errors Are Ignored During Final Local Commit
- Symptom: Local commit succeeds even though Oracle reported an error during commit cleanup.
- Cause: The final commit callback passes a “no error” flag because the remote transaction should already have been committed on `PRE_COMMIT`.
- Resolution: Investigate earlier warnings or failures during `PRE_COMMIT`; rely on logs and diagnostics rather than assuming the final commit error indicates inconsistency.

**Section sources**
- [oracle_fdw.c:7078-7140](file://oracle_fdw.c#L7078-L7140)
- [oracle_utils.c:720-880](file://oracle_utils.c#L720-L880)

### Deadlock Detection and Timeouts
- Deadlocks: oracle_fdw forwards Oracle errors to PostgreSQL. Oracle-specific deadlocks surface as Oracle errors and can be mapped to PostgreSQL SQLSTATEs such as deadlock detection where appropriate.
- Timeouts: There is no dedicated oracle_fdw timeout mechanism described in the examined code. Timeout behavior depends on Oracle-side configuration, network timeouts, and PostgreSQL query cancellation.
- Cancellation: The wrapper cancels running queries across all cached servers and relies on process-exit hooks to clean up remaining Oracle state.

**Section sources**
- [oracle_fdw.c:7140-7190](file://oracle_fdw.c#L7140-L7190)
- [oracle_utils.c:1040-1120](file://oracle_utils.c#L1040-L1120)

### Examples of Transaction Scenarios

#### Scenario 1: Successful Read-Only Transaction
- Start PostgreSQL transaction.
- Execute SELECT against Oracle.
- Commit PostgreSQL transaction.
- Expected outcome: Remote transaction commits cleanly; no savepoint work is needed.

#### Scenario 2: DML with Subtransaction
- Start PostgreSQL transaction.
- Insert/update/delete on Oracle; `dml_in_transaction` becomes true.
- Create a subtransaction and perform more DML.
- Subtransaction fails; oracle_fdw rolls back to the corresponding savepoint.
- Outer transaction commits; remote transaction commits on PostgreSQL `PRE_COMMIT`.

#### Scenario 3: Failed Top-Level Transaction
- Start PostgreSQL transaction.
- Perform DML on Oracle.
- Raise an error.
- PostgreSQL aborts; oracle_fdw rolls back the remote transaction.

#### Scenario 4: Prepared Transaction Attempt
- Start PostgreSQL transaction.
- Access Oracle.
- Attempt to prepare the transaction.
- Expected outcome: Error rejecting preparation because remote tables were used.

[No sources needed since this section summarizes scenarios without quoting source lines]

## Conclusion
oracle_fdw models Oracle transactions as a single remote transaction per cached connection, synchronized with PostgreSQL through callbacks. The remote transaction commits before the local transaction commits, providing strong durability ordering. Savepoints provide fine-grained rollback for subtransactions except in read-only mode. DML tracking helps distinguish read-only and write paths and supports cleanup logic. Prepared transactions involving Oracle foreign tables are explicitly prohibited. Operational correctness depends on keeping remote transactions reasonably short, understanding that Oracle isolation semantics map to the configured level, and treating Oracle errors as part of the normal error-handling path.