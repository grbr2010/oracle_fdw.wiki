# Assessment and Discovery

<cite>
**Referenced Files in This Document**
- [README.oracle_fdw](file://README.oracle_fdw)
- [Makefile](file://Makefile)
- [CHANGELOG](file://CHANGELOG)
- [doc/usage-examples.md](file://doc/usage-examples.md)
- [REVIEW_feature-oracle-query.md](file://REVIEW_feature-oracle-query.md)
- [REVIEW_feature-oracle-query_f6bac80.md](file://REVIEW_feature-oracle-query_f6bac80.md)
- [sql/oracle_fdw.sql](file://sql/oracle_fdw.sql)
- [oracle_fdw.c](file://oracle_fdw.c)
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
10. [Appendices](#appendices)

## Introduction
This document provides a practical assessment and discovery methodology for identifying Oracle database link usage within applications that may be migrated to PostgreSQL through the `oracle_fdw` extension. It focuses on locating Oracle-specific constructs such as `EXEC SQL AT`, CONNECT BY clauses, remote function calls, PL/SQL blocks with OUT parameters, and other syntax patterns that require conversion to oracle_fdw functions like `oracle_query`, `oracle_scalar`, `oracle_call`, and `oracle_exec`.

The project under analysis is a fork of `oracle_fdw` that adds dynamic SQL execution against Oracle from PostgreSQL. Its primary purpose is not only to expose Oracle tables through foreign tables but also to provide functions that can execute arbitrary Oracle SQL or PL/SQL, bind parameters, and return results or scalar values. This makes it directly relevant to inventorying and replacing code that currently relies on Oracle database links and remote PL/SQL calls.

The repository contains:
- C source code for the PostgreSQL extension (`oracle_fdw.c`, `oracle_utils.c`, `oracle_gis.c`).
- Extension control and upgrade scripts.
- Test fixtures and expected output files.
- Documentation and review notes describing the new dynamic query surface, security considerations, transaction handling, and known limitations.

## Project Structure
At a high level, the repository is organized by concern:

| Area | Purpose |
|---|---|
| Root C files | Implementation of the foreign data wrapper and dynamic Oracle query functions |
| `sql/` | Regression test scripts exercising Oracle types, joins, GIS, and import behavior |
| `expected/` | Expected regression outputs for different Oracle versions |
| `msvc/` | Windows build support |
| `doc/` | Usage examples and bilingual documentation |
| `.github/workflows` | CI configuration referenced by the CHANGELOG and reviews |
| Build and metadata files | Makefile, extension control, changelog, README |

```mermaid
graph TB
    A["Repository root"] --> B["C sources<br/>oracle_fdw.c, oracle_utils.c, oracle_gis.c"]
    A --> C["Extension SQL<br/>oracle_fdw--*.sql"]
    A --> D["Tests<br/>sql/*.sql"]
    A --> E["Expected outputs<br/>expected/*"]
    A --> F["Documentation<br/>README.oracle_fdw, doc/usage-examples.md"]
    A --> G["Build metadata<br/>Makefile, oracle_fdw.control"]
    A --> H["Reviews and logs<br/>REVIEW_*.md, CHANGELOG"]
```

**Diagram sources**
- [Makefile:1-10](file://Makefile#L1-L10)
- [README.oracle_fdw:1-40](file://README.oracle_fdw#L1-L40)

**Section sources**
- [Makefile:1-42](file://Makefile#L1-L42)
- [README.oracle_fdw:1-40](file://README.oracle_fdw#L1-L40)

## Core Components
The core components most relevant to discovery and migration are the dynamic Oracle execution functions exposed to PostgreSQL and the OCI integration layer behind them.

| Function | Purpose | Result shape | Typical replacement target |
|---|---|---|---|
| `oracle_execute(server, statement)` | Execute statements without returning rows, typically DDL or side-effect-only DML | `void` | Database link DDL or standalone DML |
| `oracle_query(server, statement, params)` | Execute an Oracle SELECT-like statement and return a typed row set | `SETOF record` | Remote table access via database link used as a table source |
| `oracle_scalar(server, statement, params)` | Execute a single-value Oracle query | `text` | Database link function call returning one value |
| `oracle_call(server, func, args...)` | Call a remote function through anonymous PL/SQL using an OUT bind variable | `text` | Database link function call with DML or complex return |
| `oracle_exec(server, block, args...)` | Execute an anonymous PL/SQL block with input/output binds | `text` | Remote procedure call or function with OUT parameters |

These functions are defined in the extension SQL scripts and implemented in C entry points. The implementation path connects to an Oracle session, prepares or executes statements, binds parameters, fetches results, and manages remote savepoints and cursors.

**Section sources**
- [README.oracle_fdw:70-170](file://README.oracle_fdw#L70-L170)
- [REVIEW_feature-oracle-query.md:14-52](file://REVIEW_feature-oracle-query.md#L14-L52)
- [REVIEW_feature-oracle-query_f6bac80.md:14-36](file://REVIEW_feature-oracle-query_f6bac80.md#L14-L36)
- [CHANGELOG:10-65](file://CHANGELOG#L10-L65)

## Architecture Overview
The dynamic query flow has two main branches: pure SQL queries and PL/SQL blocks.

```mermaid
flowchart TD
    Start(["PostgreSQL caller"]) --> Choose{"Statement type"}
    Choose -->|SELECT-like| QueryPath["oracle_query / oracle_scalar"]
    Choose -->|Function call| CallPath["oracle_call"]
    Choose -->|PL/SQL block| ExecPath["oracle_exec"]
    QueryPath --> ParseParams["parseParamArray()"]
    CallPath --> ParseParams
    ExecPath --> ParseParams
    ParseParams --> Connect["oracleConnectServer()"]
    Connect --> Session["oracleGetSession()<br/>OCI session cache"]
    Session --> Prepare{"Prepare or execute"}
    Prepare -->|Query| Dynamic["oraclePrepareDynamic() / oracleFetchDynamic()"]
    Prepare -->|Call/Exec| Block["oracleCallFunction() / oracleExecuteBlock()"]
    Dynamic --> Close["oracleCloseDynamic() / oracleCloseStatement()"]
    Block --> Return["Return result or NULL"]
    Close --> Return
```

**Diagram sources**
- [oracle_fdw.c:830-920](file://oracle_fdw.c#L830-L920)
- [oracle_fdw.c:1070-1165](file://oracle_fdw.c#L1070-L1165)
- [oracle_utils.c:2480-2570](file://oracle_utils.c#L2480-L2570)

This architecture shows why discovery should look beyond simple SQL strings. Applications may embed Oracle SQL in multiple forms:
- Direct SQL passed to dynamic functions.
- PL/SQL blocks constructed at runtime.
- Remote function names passed as identifiers.
- Embedded SQL or procedural code in application layers that eventually reach these functions.

## Detailed Component Analysis

### Dynamic SQL Entry Points
The dynamic functions are PostgreSQL C functions. They validate arguments, parse parameter arrays, connect to the Oracle server, prepare or execute statements, and manage cleanup.

Key responsibilities:
- `oracle_query`: Set-returning function that materializes a full result set according to a column definition list.
- `oracle_scalar`: Single-row, single-column text result.
- `oracle_call`: Wraps a function call in an anonymous PL/SQL block with an OUT bind variable.
- `oracle_exec`: Executes arbitrary PL/SQL blocks with positional binds.

```mermaid
classDiagram
    class OracleFdwFunctions {
        +oracle_query(server, statement, params) SETOF record
        +oracle_scalar(server, statement, params) text
        +oracle_call(server, func, VARIADIC args) text
        +oracle_exec(server, block, VARIADIC args) text
    }

    class QueryState {
        +session
        +state
        +attinmeta
        +done
        +queryCleanup()
    }

    class OracleSession {
        +connp
        +stmthp
        +envp
        +transaction state
    }

    class DynamicState {
        +statement handle
        +bind variables
        +column metadata
    }

    OracleFdwFunctions --> QueryState : "manages"
    OracleFdwFunctions --> OracleSession : "connects through"
    QueryState --> DynamicState : "prepares/fetches/closes"
```

**Diagram sources**
- [oracle_fdw.c:830-920](file://oracle_fdw.c#L830-L920)
- [oracle_fdw.c:1070-1165](file://oracle_fdw.c#L1070-L1165)

**Section sources**
- [oracle_fdw.c:830-920](file://oracle_fdw.c#L830-L920)
- [oracle_fdw.c:1070-1165](file://oracle_fdw.c#L1070-L1165)

### Parameter Parsing and Binding
Parameters are passed as string arrays and bound positionally:
- Query functions use `:1`, `:2`, ...
- PL/SQL paths use `:p0` for output and `:p1`, `:p2`, ... for inputs.

Placeholder validation includes:
- Consecutive positional placeholders.
- Cross-checking placeholder counts reported by OCI.
- Handling alternative quoting such as `q'...'` and `nq'...'`.

```mermaid
sequenceDiagram
    participant Caller as "PostgreSQL caller"
    participant FDW as "oracle_fdw.c"
    participant Utils as "oracle_utils.c"
    participant OCI as "Oracle client"

    Caller->>FDW: "oracle_query(...)"
    FDW->>FDW: "parseParamArray()"
    FDW->>Utils: "oraclePrepareDynamic()"
    Utils->>OCI: "prepare statement"
    Utils->>OCI: "bind :1..:N"
    Utils->>OCI: "describe columns"
    Utils-->>FDW: "dynamic state"
    FDW->>Utils: "oracleStartDynamic()"
    loop fetch rows
        FDW->>Utils: "oracleFetchDynamic()"
        Utils->>OCI: "fetch next row"
        OCI-->>Utils: "row values"
        Utils-->>FDW: "converted values"
    end
    FDW->>Utils: "oracleCloseDynamic()"
    FDW-->>Caller: "result rows"
```

**Diagram sources**
- [oracle_fdw.c:830-920](file://oracle_fdw.c#L830-L920)
- [oracle_utils.c:2480-2570](file://oracle_utils.c#L2480-L2570)

**Section sources**
- [REVIEW_feature-oracle-query.md:24-52](file://REVIEW_feature-oracle-query.md#L24-L52)
- [REVIEW_feature-oracle-query_f6bac80.md:20-36](file://REVIEW_feature-oracle-query_f6bac80.md#L20-L36)
- [CHANGELOG:38-65](file://CHANGELOG#L38-L65)

### Transaction and Savepoint Handling
Transaction behavior is critical for migration because Oracle database links may interact with local transactions differently than native PostgreSQL operations.

Important observations:
- Connection setup uses nested transaction levels.
- Remote savepoints are used to approximate subtransaction rollback semantics.
- Some paths historically passed a fixed transaction level, which was corrected in later revisions.
- `dml_in_transaction` tracks whether remote DML has occurred so connection closing can avoid committing or destroying active remote transactions.

```mermaid
flowchart TD
    StartTx["PostgreSQL transaction begins"] --> FirstCall["First Oracle call in transaction"]
    FirstCall --> CheckLevel{"Nested subtransaction?"}
    CheckLevel -->|Yes| UseLevel["Use GetCurrentTransactionNestLevel()"]
    CheckLevel -->|No| BaseLevel["Use base level"]
    UseLevel --> CreateSavepoint["Create remote savepoint sN"]
    BaseLevel --> CreateSavepoint
    CreateSavepoint --> DML{"Remote DML?"}
    DML -->|Yes| MarkDML["Set dml_in_transaction"]
    DML -->|No| Continue["Continue"]
    MarkDML --> Continue
    Continue --> EndTx["PostgreSQL commit/rollback"]
    EndTx --> RestoreState["Restore or close remote state"]
```

**Diagram sources**
- [REVIEW_feature-oracle-query.md:58-92](file://REVIEW_feature-oracle-query.md#L58-L92)
- [REVIEW_feature-oracle-query_f6bac80.md:38-64](file://REVIEW_feature-oracle-query_f6bac80.md#L38-L64)
- [CHANGELOG:12-24](file://CHANGELOG#L12-L24)

**Section sources**
- [REVIEW_feature-oracle-query.md:58-92](file://REVIEW_feature-oracle-query.md#L58-L92)
- [REVIEW_feature-oracle-query_f6bac80.md:38-64](file://REVIEW_feature-oracle-query_f6bac80.md#L38-L64)
- [CHANGELOG:12-24](file://CHANGELOG#L12-L24)

### Known Limitations Relevant to Discovery
Discovery must account for limitations that affect what can be replaced directly:
- Pure `SELECT`-like statements work with `oracle_query` and `oracle_scalar`.
- Functions that perform DML inside a query context raise `ORA-14551`; these require `oracle_call` or `oracle_exec`.
- Procedures with OUT parameters cannot be called through plain SQL; they require anonymous PL/SQL blocks.
- RAW columns declared as `bytea` had conversion issues in earlier implementations.
- Statement leaks, uninitialized buffers, and read-only transaction handling were identified during reviews and addressed incrementally.

**Section sources**
- [REVIEW_feature-oracle-query.md:54-120](file://REVIEW_feature-oracle-query.md#L54-L120)
- [REVIEW_feature-oracle-query_f6bac80.md:66-120](file://REVIEW_feature-oracle-query_f6bac80.md#L66-L120)
- [CHANGELOG:10-37](file://CHANGELOG#L10-L37)

## Dependency Analysis
The dependency chain for discovery is layered:

1. **Application code**: Contains Oracle-specific syntax, database links, embedded SQL, or procedural logic.
2. **PostgreSQL layer**: May contain PL/pgSQL calling `oracle_query`, `oracle_scalar`, `oracle_call`, or `oracle_exec`.
3. **Extension layer**: `oracle_fdw.c` and `oracle_utils.c` implement the C entry points and OCI integration.
4. **Oracle layer**: Remote schema objects, packages, procedures, functions, views, and database links.

```mermaid
graph LR
    App["Application code<br/>PL/SQL, C, Java, Python, Node.js"] --> PG["PostgreSQL<br/>functions, triggers, views"]
    PG --> Ext["oracle_fdw extension<br/>oracle_fdw.c, oracle_utils.c"]
    Ext --> OCI["Oracle Instant Client"]
    OCI --> DB["Oracle database<br/>tables, functions, packages, database links"]
```

**Diagram sources**
- [README.oracle_fdw:1-40](file://README.oracle_fdw#L1-L40)
- [REVIEW_feature-oracle-query_f6bac80.md:20-36](file://REVIEW_feature-oracle-query_f6bac80.md#L20-L36)

**Section sources**
- [README.oracle_fdw:1-40](file://README.oracle_fdw#L1-L40)
- [REVIEW_feature-oracle-query_f6bac80.md:20-36](file://REVIEW_feature-oracle-query_f6bac80.md#L20-L36)

## Performance Considerations
For discovery and migration planning, performance characteristics matter because replacing database links changes query execution patterns:

- `oracle_query` materializes the complete result before PostgreSQL applies `LIMIT` or `OFFSET`. For large datasets, the remote statement should include its own row limiting logic.
- Bind parameters reduce parsing overhead compared to string interpolation.
- LOB and wide columns may trigger prefetch limits or memory constraints.
- Repeated remote calls can open sessions and cursors; connection and statement lifecycle management affects resource usage.
- Read-only PostgreSQL transactions do not automatically make the remote Oracle transaction read-only if the first Oracle call opens a write-capable session.

**Section sources**
- [doc/usage-examples.md:60-110](file://doc/usage-examples.md#L60-L110)
- [REVIEW_feature-oracle-query_f6bac80.md:100-120](file://REVIEW_feature-oracle-query_f6bac80.md#L100-L120)

## Troubleshooting Guide
Common discovery and migration issues include:

| Symptom | Likely cause | Recommended action |
|---|---|---|
| ORA-14551 when calling a remote function from a query | Function performs DML and is invoked in a SQL context | Replace with `oracle_call` or wrap in an anonymous PL/SQL block via `oracle_exec` |
| ORA-00904 or invalid identifier | Procedure name or package function is not callable through `SELECT` | Use `oracle_call` or `oracle_exec` instead of a query-style call |
| Placeholder mismatch errors | Placeholders are not consecutive positional `:1..:N` or do not match the parameter array | Normalize placeholders and verify parameter count |
| NUL byte truncation or rejected values | Returned strings contain embedded NUL bytes | Clean or cast values on the Oracle side before returning |
| RAW data appears as ASCII hex | Column declared as binary type but conversion path treats it as text | Verify type mapping and recent bugfix status |
| Data persists after subtransaction rollback | Remote savepoint state became stale after implicit DDL commit | Audit DDL inside subtransactions and ensure proper transaction-level tracking |
| Arbitrary SQL execution risk | Dynamic functions granted too broadly | Restrict `EXECUTE` privileges to trusted roles |

**Section sources**
- [REVIEW_feature-oracle-query.md:54-120](file://REVIEW_feature-oracle-query.md#L54-L120)
- [REVIEW_feature-oracle-query_f6bac80.md:66-120](file://REVIEW_feature-oracle-query_f6bac80.md#L66-L120)
- [CHANGELOG:10-37](file://CHANGELOG#L10-L37)

## Conclusion
Discovering Oracle database link usage requires scanning both SQL and procedural layers across languages and identifying constructs that ultimately translate into remote Oracle execution. In this repository, the clearest targets are:
- Calls to `oracle_query`, `oracle_scalar`, `oracle_call`, and `oracle_exec`.
- Remote SQL strings containing CONNECT BY, remote schema references, or PL/SQL blocks.
- Application code that constructs dynamic Oracle statements or binds parameters.
- PostgreSQL objects that wrap Oracle calls through the extension.

The safest migration strategy is to inventory each construct, classify its complexity and risk, map it to the appropriate oracle_fdw function, and then validate behavior under transaction, privilege, type-conversion, and performance constraints.

## Appendices

### Appendix A: Code Scanning Techniques for Oracle-Specific Constructs

#### grep-based search strategies
Use case-insensitive grep patterns to locate common Oracle constructs. Adapt paths and file filters to your application layout.

| Construct | Suggested grep pattern | Notes |
|---|---|---|
| EXEC SQL AT | `grep -RniE 'EXEC\s+SQL\s+AT'` | Common in embedded SQL |
| CONNECT BY | `grep -RniE 'CONNECT\s+BY'` | Hierarchical queries |
| Database link reference | `grep -RniE '@[A-Za-z_][A-Za-z0-9_$]*'` | Matches `@dblink` and similar tokens |
| Remote schema.table | `grep -RniE '[A-Za-z_][A-Za-z0-9_$]*\.[A-Za-z_][A-Za-z0-9_$]*@[A-Za-z_][A-Za-z0-9_$]*'` | Table or function accessed through a link |
| PL/SQL block markers | `grep -RniE 'BEGIN\s*$'` or `grep -RniE 'END\s*;?\s*$'` | Look near dynamic SQL construction |
| Oracle bind variables | `grep -RniE ':[A-Za-z_][A-Za-z0-9_$]*'` | Named or positional binds |
| Oracle keywords in strings | `grep -RniE '(CONNECT\s+BY|START\s+WITH|PRIOR|DBMS_|SCHEMA\s*\.)'` | Heuristic keyword scan |

IDE capabilities:
- Use regex search across the entire workspace.
- Exclude generated or third-party directories.
- Inspect matches in context to distinguish comments, literals, and executable code.
- Use symbol search for remote schema references and stored procedure names.

Static analysis tools:
- Language-aware parsers (e.g., SQL parsers, PL/SQL analyzers) reduce false positives.
- Custom AST rules can detect database link patterns and dynamic SQL construction.
- Security scanners should flag untrusted string concatenation into SQL.

**Section sources**
- [doc/usage-examples.md:60-110](file://doc/usage-examples.md#L60-L110)
- [REVIEW_feature-oracle-query.md:24-52](file://REVIEW_feature-oracle-query.md#L24-L52)

### Appendix B: Inventory Template

| Field | Description | Example |
|---|---|---|
| Identifier | Unique inventory ID | `ORA-DL-001` |
| Source file | File or module containing the construct | `plsql/report_pkg.sql` |
| Line number | Location of the construct | `142` |
| Language | Programming language | `PL/SQL` |
| Construct type | Category of Oracle-specific syntax | `database link SELECT` |
| Target object | Remote table, view, function, or procedure | `scott.remote_report@LINK1` |
| Parameters | Bind variables or arguments | `:start_date, :end_date` |
| Complexity | Simple, moderate, complex | `moderate` |
| Risk level | Low, medium, high | `medium` |
| Migration target | Replacement approach | `oracle_query with ROWNUM limit` |
| Dependencies | Related schemas, packages, jobs | `hr_schema, nightly_job` |
| Owner | Team or person responsible | `analytics-team` |
| Status | Discovered, analyzed, converted, tested | `analyzed` |
| Notes | Caveats, testing requirements, performance concerns | `Must preserve CONNECT BY hierarchy` |

### Appendix C: Risk and Effort Estimation

| Category | Criteria | Effort estimate | Risk level |
|---|---|---|---|
| Simple SELECT over database link | No DML, no OUT parameters, stable schema | Low | Low |
| CONNECT BY hierarchy | Requires preserving hierarchical logic | Medium | Medium |
| Remote function returning scalar | Can map to `oracle_scalar` | Low | Medium |
| Remote function with DML | Requires `oracle_call` or `oracle_exec` | Medium | High |
| Procedure with OUT parameters | Requires anonymous PL/SQL block | Medium to high | High |
| Dynamic SQL construction | Validation and binding required | High | High |
| LOB or RAW data exchange | Type conversion and size limits matter | Medium to high | Medium to high |
| Transaction-sensitive DDL/DML | Implicit commits and savepoint behavior matter | High | High |

Effort estimation should consider:
- Schema stability and naming conventions.
- Need for parameter binding and type casting.
- Transaction and isolation guarantees.
- Privilege model and least-privilege design.
- Testing coverage and regression expectations.

**Section sources**
- [REVIEW_feature-oracle-query.md:54-120](file://REVIEW_feature-oracle-query.md#L54-L120)
- [REVIEW_feature-oracle-query_f6bac80.md:66-120](file://REVIEW_feature-oracle-query_f6bac80.md#L66-L120)
- [CHANGELOG:38-65](file://CHANGELOG#L38-L65)

### Appendix D: Automated Discovery Script Concepts

A practical automated scanner should:
1. Walk application source trees.
2. Apply language-aware parsing where possible.
3. Fall back to regex matching for embedded SQL and procedural code.
4. Filter out comments, string literals used as documentation, and third-party code unless explicitly included.
5. Classify matches by construct type.
6. Extract context: surrounding lines, function/procedure boundaries, and nearby SQL templates.
7. Export findings to a structured format compatible with the inventory template.
8. Flag security-sensitive patterns: unvalidated user input concatenated into SQL, broad `EXECUTE` grants, and dynamic PL/SQL construction.

The scanner should integrate with:
- Version control history to understand evolution of Oracle-specific code.
- CI pipelines for continuous discovery.
- Issue trackers or asset inventories for tracking migration progress.

[No sources needed since this section provides general guidance]