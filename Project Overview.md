# Project Overview

<cite>
**Referenced Files in This Document**   
- [README.oracle_fdw](file://README.oracle_fdw)
- [oracle_fdw.c](file://oracle_fdw.c)
- [oracle_fdw.h](file://oracle_fdw.h)
- [doc/usage-examples.md](file://doc/usage-examples.md)
- [sql/oracle_fdw.sql](file://sql/oracle_fdw.sql)
- [REVIEW_feature-oracle-query.md](file://REVIEW_feature-oracle-query.md)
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
This project is a PostgreSQL extension that implements a Foreign Data Wrapper for Oracle databases. It builds on the upstream oracle_fdw foundation and adds dynamic remote execution capabilities so that PostgreSQL code can call Oracle SQL, functions, procedures, and anonymous PL/SQL blocks without using Oracle database links.

The extension serves two main audiences:
- PostgreSQL administrators migrating from Oracle database links who need to replace remote function calls, DDL/DML operations, and package access with native PostgreSQL constructs.
- Developers building hybrid data architectures where PostgreSQL is the application database but Oracle remains the source of truth or business logic.

At a high level, the extension integrates with PostgreSQL’s FDW API for foreign table access while using the Oracle Call Interface (OCI) for connectivity. The fork adds four dynamic execution functions: `oracle_query()`, `oracle_scalar()`, `oracle_call()`, and `oracle_exec()`. These functions enable direct remote SQL and PL/SQL execution through an existing `foreign server` and `user mapping`, avoiding the traditional Oracle database link workflow.

## Project Structure
The repository is organized as a standard PostgreSQL extension:
- C source files implement the FDW handler, OCI communication, type conversion, planning helpers, and the new dynamic query functions.
- SQL definition files declare extension objects, upgrade paths, and test fixtures.
- Documentation describes usage examples, installation requirements, and migration guidance.
- Expected output files support regression testing across different Oracle versions.

```mermaid
graph TB
    PG["PostgreSQL Server"]
    FDW_API["PostgreSQL FDW API"]
    ORACLE_FDW_C["oracle_fdw.c<br/>FDW handler and dynamic functions"]
    ORACLE_UTILS_C["oracle_utils.c<br/>OCI helper routines"]
    ORACLE_HEADER["oracle_fdw.h<br/>Extension declarations"]
    SQL_DEF["sql/oracle_fdw.sql<br/>Test setup and fixtures"]
    README_DOC["README.oracle_fdw<br/>Project documentation"]
    USAGE_EXAMPLES["doc/usage-examples.md<br/>Usage examples"]
    ORACLE_DB["Oracle Database"]
    OCI["Oracle Call Interface"]

    PG --> FDW_API
    FDW_API --> ORACLE_FDW_C
    ORACLE_FDW_C --> ORACLE_UTILS_C
    ORACLE_FDW_C --> ORACLE_HEADER
    ORACLE_UTILS_C --> OCI
    OCI --> ORACLE_DB
    SQL_DEF --> ORACLE_DB
    README_DOC --> ORACLE_FDW_C
    USAGE_EXAMPLES --> ORACLE_FDW_C
```

**Diagram sources**
- [oracle_fdw.c:1-120](file://oracle_fdw.c#L1-L120)
- [oracle_fdw.h:306-312](file://oracle_fdw.h#L306-L312)
- [README.oracle_fdw:1-50](file://README.oracle_fdw#L1-L50)
- [doc/usage-examples.md:1-40](file://doc/usage-examples.md#L1-L40)

**Section sources**
- [README.oracle_fdw:1-50](file://README.oracle_fdw#L1-L50)
- [doc/usage-examples.md:1-40](file://doc/usage-examples.md#L1-L40)
- [sql/oracle_fdw.sql:1-40](file://sql/oracle_fdw.sql#L1-L40)

## Core Components
The extension exposes several key public functions:
- `oracle_execute()` executes arbitrary Oracle statements that do not return result rows, such as DDL and DML.
- `oracle_query()` executes a remote statement that returns a set of rows and columns; it requires a column definition list at the call site.
- `oracle_scalar()` executes a remote statement and returns the first column of the first row as text, replacing simple Oracle database link function assignments.
- `oracle_call()` calls a remote function with a simple unqualified name and returns its result through an OUT bind in an anonymous PL/SQL block.
- `oracle_exec()` executes an arbitrary anonymous PL/SQL block and returns a result bound to `:p0`.

These functions are declared in the extension header and implemented in the C source. They are revoked from `PUBLIC` by default because they execute remote SQL with the credentials defined in the current user’s `user mapping`. Applications should explicitly grant `EXECUTE` to roles that need them.

```mermaid
classDiagram
    class OracleFdwFunctions {
        +oracle_execute(server, stmt) void
        +oracle_query(server, stmt, params) SETOF record
        +oracle_scalar(server, stmt, params) text
        +oracle_call(server, func, args) text
        +oracle_exec(server, block, args) text
    }

    class PostgresFDW {
        +fdw_handler()
        +validator(options, oid)
        +foreign_table_scan()
    }

    class OracleUtils {
        +oci_connect()
        +prepare_statement()
        +bind_parameters()
        +describe_columns()
        +fetch_rows()
        +close_statement()
    }

    OracleFdwFunctions --> PostgresFDW : "uses"
    OracleFdwFunctions --> OracleUtils : "calls"
```

**Diagram sources**
- [oracle_fdw.h:306-312](file://oracle_fdw.h#L306-L312)
- [README.oracle_fdw:201-360](file://README.oracle_fdw#L201-L360)
- [doc/usage-examples.md:40-120](file://doc/usage-examples.md#L40-L120)

**Section sources**
- [oracle_fdw.h:306-312](file://oracle_fdw.h#L306-L312)
- [README.oracle_fdw:201-360](file://README.oracle_fdw#L201-L360)
- [doc/usage-examples.md:40-120](file://doc/usage-examples.md#L40-L120)

## Architecture Overview
The fork extends the upstream oracle_fdw architecture in two layers:
1. **PostgreSQL FDW layer:** Foreign servers, user mappings, and foreign tables continue to work through the standard FDW API. Query pushdown of WHERE conditions and selected columns is supported by the upstream implementation.
2. **Dynamic execution layer:** New functions bypass normal foreign table scans and directly prepare, bind, describe, fetch, and execute Oracle statements through OCI.

```mermaid
sequenceDiagram
    participant App as "PostgreSQL Application"
    participant SQL as "PostgreSQL Executor"
    participant FDW as "oracle_fdw Functions"
    participant OCI as "Oracle Call Interface"
    participant ODB as "Oracle Database"

    App->>SQL: "SELECT oracle_query('oradb', stmt, params)"
    SQL->>FDW: "Invoke dynamic query function"
    FDW->>FDW: "Parse bind parameters"
    FDW->>OCI: "Prepare statement"
    OCI->>ODB: "Execute SQL"
    ODB-->>OCI: "Describe columns and fetch rows"
    OCI-->>FDW: "Return string values"
    FDW->>FDW: "Convert to PostgreSQL types"
    FDW-->>SQL: "Row set"
    SQL-->>App: "Result rows"
```

**Diagram sources**
- [README.oracle_fdw:201-360](file://README.oracle_fdw#L201-L360)
- [doc/usage-examples.md:80-160](file://doc/usage-examples.md#L80-L160)
- [REVIEW_feature-oracle-query.md:1-60](file://REVIEW_feature-oracle-query.md#L1-L60)

## Detailed Component Analysis

### Dynamic Query Functions
The fork introduces four public functions that cover two independent dimensions:
- Result shape: set of rows versus single value.
- Execution context: Oracle SQL context versus anonymous PL/SQL context.

| Function | Result Shape | Execution Context | Typical Use Case |
|---|---:|---|---|
| `oracle_query()` | Set of rows and columns | SQL context | Remote SELECT, bulk function evaluation, parameterized queries |
| `oracle_scalar()` | Single text value | SQL context | Replacing `pkg.func@dblink(...)` style assignments |
| `oracle_call()` | Single text value | Anonymous PL/SQL block | Calling a remote function that may modify data |
| `oracle_exec()` | Single text value | Arbitrary anonymous PL/SQL block | Procedures with OUT parameters, quoted names, overloaded names |

The design intentionally keeps `oracle_query()` and `oracle_scalar()` separate even though both execute SQL statements. `oracle_query()` materializes the complete result before PostgreSQL applies `LIMIT` or `OFFSET`, whereas `oracle_scalar()` stops after the first row and first column and does not define later columns.

```mermaid
flowchart TD
    Start(["Dynamic Function Entry"]) --> ChooseFunction{"Which function?"}
    ChooseFunction -->|"oracle_query"| PrepareQuery["Prepare SQL Statement"]
    ChooseFunction -->|"oracle_scalar"| PrepareScalar["Prepare SQL Statement"]
    ChooseFunction -->|"oracle_call"| BuildCallBlock["Build Anonymous PL/SQL Block"]
    ChooseFunction -->|"oracle_exec"| ValidateBlock["Validate PL/SQL Block"]

    PrepareQuery --> BindParams["Bind Positional Parameters"]
    PrepareScalar --> BindParams
    BuildCallBlock --> BindParams
    ValidateBlock --> BindParams

    BindParams --> DescribeColumns["Describe Columns"]
    DescribeColumns --> FetchRows["Fetch Rows"]
    FetchRows --> ConvertTypes["Convert String Values to PostgreSQL Types"]
    ConvertTypes --> ReturnShape{"Return Shape"}
    ReturnShape -->|"Set of rows"| ReturnSet["Return Row Set"]
    ReturnShape -->|"Single value"| ReturnText["Return Text Value"]
```

**Diagram sources**
- [README.oracle_fdw:201-360](file://README.oracle_fdw#L201-L360)
- [doc/usage-examples.md:80-200](file://doc/usage-examples.md#L80-L200)
- [REVIEW_feature-oracle-query.md:1-60](file://REVIEW_feature-oracle-query.md#L1-L60)

**Section sources**
- [README.oracle_fdw:201-360](file://README.oracle_fdw#L201-L360)
- [doc/usage-examples.md:80-200](file://doc/usage-examples.md#L80-L200)
- [REVIEW_feature-oracle-query.md:1-60](file://REVIEW_feature-oracle-query.md#L1-L60)

### Foreign Server and User Mapping Setup
A minimal setup requires:
1. Creating the extension.
2. Defining a `foreign server` with Oracle connection options.
3. Defining a `user mapping` for the PostgreSQL role.
4. Granting `EXECUTE` on the dynamic functions to application roles.

The test script creates a foreign server named `oracle`, sets connection options such as `dbserver`, `isolation_level`, `nchar`, and `set_timezone`, and creates a user mapping for `SCOTT`. This matches the conventional FDW pattern: the server describes the Oracle endpoint, while the user mapping provides credentials.

```mermaid
flowchart TD
    Install["CREATE EXTENSION oracle_fdw"] --> Server["CREATE SERVER oracle<br/>OPTIONS (dbserver, isolation_level, nchar, set_timezone)"]
    Server --> Mapping["CREATE USER MAPPING FOR CURRENT_ROLE SERVER oracle<br/>OPTIONS (user 'SCOTT', password 'tiger')"]
    Mapping --> Grants["GRANT EXECUTE ON oracle_* FUNCTIONS TO application_role"]
    Grants --> Usage["Use foreign tables and dynamic functions"]
```

**Diagram sources**
- [sql/oracle_fdw.sql:1-40](file://sql/oracle_fdw.sql#L1-L40)
- [doc/usage-examples.md:1-40](file://doc/usage-examples.md#L1-L40)
- [README.oracle_fdw:201-260](file://README.oracle_fdw#L201-L260)

**Section sources**
- [sql/oracle_fdw.sql:1-40](file://sql/oracle_fdw.sql#L1-L40)
- [doc/usage-examples.md:1-40](file://doc/usage-examples.md#L1-L40)
- [README.oracle_fdw:201-260](file://README.oracle_fdw#L201-L260)

### Common Use Cases

#### Querying Oracle Tables Through Foreign Tables
Foreign tables map PostgreSQL schema objects to Oracle tables. The upstream oracle_fdw supports query pushdown of WHERE conditions and selected columns, allowing Oracle to filter rows before sending them over the network. This remains the recommended path for ordinary table access.

#### Executing Dynamic Queries with Bind Parameters
`oracle_query()` accepts positional bind parameters written as `:1`, `:2`, and so on. A `NULL` array element binds SQL NULL. Placeholders must be consecutive, may be repeated, and are validated against the bind count reported by Oracle. Named placeholders such as `:name` are rejected.

#### Calling PL/SQL Routines
- Use `oracle_call()` for a simple function name, including package functions.
- Use `oracle_exec()` for procedures with OUT parameters, quoted identifiers, overloaded names, or arbitrary PL/SQL blocks.
- Use `oracle_execute()` for blocks that do not return a result.

#### Scalar Replacement for Database Link Calls
`oracle_scalar()` replaces simple Oracle database link assignments like `x := pkg.func@dblink(...)`. It returns the first column of the first row as text, making it suitable for assignments and conditions. For bulk processing, prefer `oracle_query()` to avoid one network round trip per row.

**Section sources**
- [README.oracle_fdw:201-520](file://README.oracle_fdw#L201-L520)
- [doc/usage-examples.md:80-200](file://doc/usage-examples.md#L80-L200)

## Dependency Analysis
The extension has clear internal boundaries:
- `oracle_fdw.c` implements PostgreSQL-side logic, FDW integration, and the public dynamic functions.
- `oracle_fdw.h` declares exported functions used by the extension and tests.
- `oracle_utils.c` contains lower-level OCI helper routines referenced by the dynamic query implementation.
- SQL scripts define extension metadata, upgrade paths, and test fixtures.
- Documentation explains installation, usage, and environment requirements.

```mermaid
graph LR
    Header["oracle_fdw.h"] --> Impl["oracle_fdw.c"]
    Impl --> Utils["oracle_utils.c"]
    Impl --> Tests["sql/oracle_fdw.sql"]
    Impl --> Docs["README.oracle_fdw"]
    Impl --> Examples["doc/usage-examples.md"]
```

**Diagram sources**
- [oracle_fdw.h:306-312](file://oracle_fdw.h#L306-L312)
- [oracle_fdw.c:1-120](file://oracle_fdw.c#L1-L120)
- [sql/oracle_fdw.sql:1-40](file://sql/oracle_fdw.sql#L1-L40)
- [README.oracle_fdw:1-50](file://README.oracle_fdw#L1-L50)
- [doc/usage-examples.md:1-40](file://doc/usage-examples.md#L1-L40)

**Section sources**
- [oracle_fdw.h:306-312](file://oracle_fdw.h#L306-L312)
- [oracle_fdw.c:1-120](file://oracle_fdw.c#L1-L120)
- [sql/oracle_fdw.sql:1-40](file://sql/oracle_fdw.sql#L1-L40)

## Performance Considerations
Several performance characteristics follow directly from the implementation choices documented in the repository:

- **Query pushdown:** Ordinary foreign table scans benefit from upstream pushdown of WHERE conditions and required columns. This reduces network traffic and remote work compared to fetching all rows into PostgreSQL.
- **Dynamic query materialization:** `oracle_query()` materializes the complete result before PostgreSQL evaluates `LIMIT` or `OFFSET`. Therefore, `LIMIT` does not reduce remote row counts, network traffic, or remote computation. Restrict rows in the Oracle statement itself when needed.
- **Scalar optimization:** `oracle_scalar()` avoids defining later columns and stops after the first row and first column, which makes it more efficient than calling `oracle_query()` and applying `LIMIT 1`.
- **Network round trips:** Calling `oracle_scalar()` once per row causes one remote call per row. Bulk processing is more efficient when the computation runs remotely through a single `oracle_query()` call.
- **Value size limits:** Dynamic query results are transferred as text. Columns declared wider than 16383 characters are rejected. Results returned through `oracle_call()` and `oracle_exec()` are limited to 32767 bytes because they use a PL/SQL VARCHAR2 OUT bind.
- **Memory bounds:** Result buffers are bounded per query, and wide columns can reduce prefetch batch sizes to keep memory use manageable.

[No sources needed since this section summarizes documented behavior rather than analyzing specific lines]

## Troubleshooting Guide
Common operational issues and their explanations:

- **Permission errors:** `oracle_execute`, `oracle_query`, `oracle_scalar`, `oracle_call`, and `oracle_exec` are revoked from `PUBLIC`. Grant `EXECUTE` to the roles that need them.
- **DML inside a query:** Plain SQL cannot call functions that perform DML. Use `oracle_call()` or `oracle_exec()` instead of executing such functions through `oracle_query()` or `oracle_scalar()`.
- **Procedures with OUT parameters:** A procedure cannot be called through a plain SELECT. Use `oracle_exec()` and assign the result to `:p0`.
- **DDL implicit commits:** Oracle DDL performs an implicit COMMIT. Do not rely on rolling back Oracle DDL through the local PostgreSQL transaction.
- **Connection closure restrictions:** Connections that have modified Oracle data cannot be closed until the transaction ends. `oracle_close_connections()` reports this state.
- **Subtransaction savepoint behavior:** The review notes that dynamic functions previously inherited a defect where subtransaction nesting levels were not passed consistently to the session acquisition path. This affects rollback-to-savepoint behavior for early dynamic calls within nested transactions.
- **RAW and bytea conversion:** When `RAW` columns are fetched through the dynamic query interface, hexadecimal strings may require explicit handling depending on the target PostgreSQL type. Declaring the column as `text` gives the hex representation; declaring it as `bytea` expects binary interpretation.
- **Embedded NUL values:** Values containing embedded NUL bytes cannot be represented as PostgreSQL text and are rejected. Remove or convert such values on the Oracle side.

**Section sources**
- [README.oracle_fdw:201-520](file://README.oracle_fdw#L201-L520)
- [doc/usage-examples.md:200-521](file://doc/usage-examples.md#L200-L521)
- [REVIEW_feature-oracle-query.md:1-60](file://REVIEW_feature-oracle-query.md#L1-L60)
- [REVIEW_feature-oracle-query.md:60-120](file://REVIEW_feature-oracle-query.md#L60-L120)

## Conclusion
This fork of oracle_fdw preserves the upstream Foreign Data Wrapper foundation while adding practical dynamic execution functions for migrating away from Oracle database links. Administrators can continue using foreign tables and query pushdown for regular table access, while developers can replace database link function calls with `oracle_query()`, `oracle_scalar()`, `oracle_call()`, and `oracle_exec()`.

For beginners, the key idea is that a `foreign server` describes how to reach Oracle and a `user mapping` supplies credentials, while the dynamic functions let PostgreSQL call remote SQL and PL/SQL directly. For experienced users, the important constraints are result materialization, bind parameter rules, value size limits, transaction semantics, and the distinction between SQL context and anonymous PL/SQL context.