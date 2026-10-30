# Security and Authentication

<cite>
**Referenced Files in This Document**   
- [README.oracle_fdw](file://README.oracle_fdw)
- [oracle_fdw.c](file://oracle_fdw.c)
- [oracle_fdw.h](file://oracle_fdw.h)
- [oracle_utils.c](file://oracle_utils.c)
- [oracle_fdw--1.2--1.3.sql](file://oracle_fdw--1.2--1.3.sql)
- [sql/oracle_fdw.sql](file://sql/oracle_fdw.sql)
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
This document explains the security and authentication model of oracle_fdw, a PostgreSQL Foreign Data Wrapper for Oracle. It covers how credentials are supplied through PostgreSQL user mappings, how Oracle authentication is performed, what privilege checks occur at each layer, how dynamic query interfaces prevent SQL injection through parameter binding, and what connection-related options are available. It also identifies risks such as arbitrary remote execution functions, credential exposure in logs, and missing TLS configuration, along with practical mitigation strategies.

## Project Structure
The security-relevant code spans:
- The C implementation that integrates with PostgreSQL FDW APIs and OCI.
- The shared header defining internal session and statement structures.
- The utility module implementing Oracle connections, sessions, and dynamic query handling.
- Extension SQL objects exposing high-level remote query functions.
- Documentation and test scripts showing default usage patterns.

```mermaid
graph TB
  subgraph "PostgreSQL Layer"
    PGFDW["oracle_fdw.c<br/>FDW handler, validator,<br/>plan/scan, option parsing"]
    PGSQL["PG Catalogs<br/>foreign servers, user mappings,<br/>wrapper options"]
    PGOBJ["Extension Functions<br/>oracle_query, oracle_scalar,<br/>oracle_call, oracle_exec,<br/>oracle_execute"]
  end

  subgraph "Oracle Layer"
    OCI["oracle_utils.c<br/>OCI session, auth,<br/>dynamic query binding"]
    ORACLE["Oracle Database<br/>users, schemas,<br/>objects, network"]
  end

  PGFDW --> PGSQL
  PGFDW --> OCI
  PGOBJ --> PGFDW
  OCI --> ORACLE
```

**Diagram sources**
- [oracle_fdw.c:180-240](file://oracle_fdw.c#L180-L240)
- [oracle_fdw.c:6050-6170](file://oracle_fdw.c#L6050-L6170)
- [oracle_utils.c:120-520](file://oracle_utils.c#L120-L520)
- [oracle_fdw--1.2--1.3.sql:1-39](file://oracle_fdw--1.2--1.3.sql#L1-L39)

**Section sources**
- [oracle_fdw.c:180-240](file://oracle_fdw.c#L180-L240)
- [oracle_fdw.c:6050-6170](file://oracle_fdw.c#L6050-L6170)
- [oracle_utils.c:120-520](file://oracle_utils.c#L120-L520)
- [oracle_fdw--1.2--1.3.sql:1-39](file://oracle_fdw--1.2--1.3.sql#L1-L39)

## Core Components
- **Foreign server and user mapping**: Credentials and connection endpoints are stored in PostgreSQL catalogs via `CREATE SERVER` and `CREATE USER MAPPING`.
- **FDW option validation**: The wrapper validates allowed options and rejects invalid values before use.
- **Connection manager**: A cached per-environment/server/session model establishes authenticated OCI sessions.
- **Dynamic query API**: Functions accept remote statements and bind parameters positionally to avoid string concatenation.
- **Arbitrary execution helpers**: High-level functions can run remote SQL or PL/SQL; they are revoked from public by default.

Key responsibilities:
- Parse and validate server, mapping, and table options.
- Resolve current PostgreSQL user and look up their user mapping.
- Authenticate to Oracle using either RDBMS username/password or external OS authentication.
- Execute remote queries safely through bind variables where supported.
- Track read-only and DML state per Oracle transaction.

**Section sources**
- [oracle_fdw.c:180-240](file://oracle_fdw.c#L180-L240)
- [oracle_fdw.c:490-660](file://oracle_fdw.c#L490-L660)
- [oracle_fdw.c:6050-6170](file://oracle_fdw.c#L6050-L6170)
- [oracle_utils.c:120-520](file://oracle_utils.c#L120-L520)
- [oracle_fdw--1.2--1.3.sql:1-39](file://oracle_fdw--1.2--1.3.sql#L1-L39)

## Architecture Overview
The runtime flow for ordinary foreign table access and for the dynamic query functions follows two main paths:

1. **Foreign table scan path**: PostgreSQL planner generates a remote query, the FDW builds an OCI statement, binds values through prepared statements, fetches rows, and maps types back to PostgreSQL.
2. **Dynamic query path**: User-supplied statement text is validated and executed against Oracle. Parameters are passed through positional placeholders rather than concatenated into SQL.

```mermaid
sequenceDiagram
    participant Client as "PostgreSQL Client"
    participant Planner as "Planner/Executor"
    participant FDW as "oracle_fdw.c"
    participant Session as "oracle_utils.c<br/>Session Manager"
    participant Oracle as "Oracle Server"

    Client->>Planner: Query involving foreign table
    Planner->>FDW: Plan and execute FDW operations
    FDW->>FDW: Read server/mapping options<br/>Resolve user mapping
    FDW->>Session: oracleGetSession(...)
    Session->>Oracle: OCISessionBegin<br/>RDBMS or external auth
    Oracle-->>Session: Authenticated session
    Session-->>FDW: Cached session handle
    FDW->>Oracle: Prepare/bind/execute remote SQL
    Oracle-->>FDW: Rows / status
    FDW-->>Planner: PostgreSQL tuples
    Planner-->>Client: Result set
```

**Diagram sources**
- [oracle_fdw.c:6050-6170](file://oracle_fdw.c#L6050-L6170)
- [oracle_utils.c:120-520](file://oracle_utils.c#L120-L520)

For dynamic queries:

```mermaid
sequenceDiagram
    participant Caller as "PostgreSQL Caller"
    participant API as "oracle_query/oracle_scalar"
    participant Parser as "Statement Validator"
    participant Binder as "Parameter Binder"
    participant Session as "Session Manager"
    participant Oracle as "Oracle Server"

    Caller->>API: Statement + params[]
    API->>Parser: Validate statement type
    Parser-->>API: Allow SELECT-like queries only
    API->>Binder: Bind :1, :2, ... from params[]
    Binder-->>API: Bound OCI statement
    API->>Session: Get authenticated session
    Session->>Oracle: Execute bound statement
    Oracle-->>API: Result rows
    API-->>Caller: Rows or scalar value
```

**Diagram sources**
- [oracle_fdw--1.2--1.3.sql:1-39](file://oracle_fdw--1.2--1.3.sql#L1-L39)
- [oracle_utils.c:2666-2919](file://oracle_utils.c#L2666-L2919)

## Detailed Component Analysis

### Authentication Methods
oracle_fdw supports two authentication modes when establishing an Oracle session:

- **Password-based RDBMS authentication**: A username and password are provided through the PostgreSQL user mapping. The wrapper sets both the username and password on the OCI session handle before calling `OCISessionBegin` with RDBMS credentials.
- **External authentication**: If no username is supplied in the mapping, the wrapper authenticates using external credentials (for example, operating system or Kerberos depending on Oracle client configuration). In this case, the username attribute is omitted during session creation.

Credential resolution order:
1. Wrapper-level options.
2. Server-level options.
3. Mapping-level options for the current PostgreSQL user.

If authentication fails, wrapper error reporting includes context such as the foreign table name or a generic failure message.

```mermaid
flowchart TD
  Start(["Connect to Oracle"]) --> CheckUser{"Username provided?"}
  CheckUser -->|Yes| SetUser["Set OCI username and password"]
  CheckUser -->|No| UseExternal["Use external authentication"]
  SetUser --> BeginAuth["OCISessionBegin with RDBMS credentials"]
  UseExternal --> BeginAuthExt["OCISessionBegin with external credentials"]
  BeginAuth --> AuthOK{"Authentication success?"}
  BeginAuthExt --> AuthOK
  AuthOK -->|Yes| Cache["Cache session"]
  AuthOK -->|No| Error["Report authentication error"]
```

**Diagram sources**
- [oracle_utils.c:369-520](file://oracle_utils.c#L369-L520)

**Section sources**
- [oracle_fdw.c:6050-6170](file://oracle_fdw.c#L6050-L6170)
- [oracle_utils.c:369-520](file://oracle_utils.c#L369-L520)

### Privilege Escalation and Permission Enforcement
Privileges are enforced at two layers:

- **PostgreSQL layer**:
  - Access to a foreign table requires `USAGE` on the foreign server and a valid user mapping for the current role.
  - Views and `SECURITY DEFINER` functions are used in tests to verify that the correct user mapping is applied when executing under different session authorization.
  - Dynamic query functions (`oracle_query`, `oracle_scalar`, `oracle_call`, `oracle_exec`) and the arbitrary SQL function (`oracle_execute`) are revoked from `PUBLIC` by default; explicit grants are required.

- **Oracle layer**:
  - Each connection is established under the Oracle user defined in the mapping (or external identity if configured).
  - Object access is controlled by Oracle privileges granted to that Oracle user.
  - The wrapper tracks whether the current remote transaction modifies data through a DML flag, which affects behavior around savepoints and read-only enforcement.

```mermaid
flowchart TD
  PGUser["PostgreSQL Role"] --> CheckMapping{"Has user mapping?"}
  CheckMapping -->|No| DenyPG["Deny at PostgreSQL level"]
  CheckMapping -->|Yes| MapCreds["Resolve Oracle identity"]
  MapCreds --> Connect["Authenticate to Oracle"]
  Connect --> OracleObj["Access Oracle schema objects"]
  OracleObj --> OraclePriv{"Oracle privileges granted?"}
  OraclePriv -->|No| DenyOracle["Deny at Oracle level"]
  OraclePriv -->|Yes| Success["Query/update succeeds"]
```

**Diagram sources**
- [sql/oracle_fdw.sql:580-620](file://sql/oracle_fdw.sql#L580-L620)
- [oracle_fdw.h:30-60](file://oracle_fdw.h#L30-L60)

**Section sources**
- [sql/oracle_fdw.sql:580-620](file://sql/oracle_fdw.sql#L580-L620)
- [oracle_fdw--1.2--1.3.sql:35-39](file://oracle_fdw--1.2--1.3.sql#L35-L39)
- [oracle_fdw.h:30-60](file://oracle_fdw.h#L30-L60)

### Parameter Binding and SQL Injection Prevention
The dynamic query interface provides safe parameter binding:

- `oracle_query` and `oracle_scalar` accept a statement and a `text[]` array. Values are bound to positional placeholders `:1`, `:2`, etc.
- `oracle_call` and `oracle_exec` support named placeholders `:p0`, `:p1`, ..., where `:p0` is an output variable for the result and `:p1`... are inputs.
- Named placeholders other than these supported forms are rejected.
- Only query-like statements are accepted by `oracle_query` and `oracle_scalar`; DML, DDL, and PL/SQL blocks are rejected.
- The binder enforces placeholder naming, ordering, and count constraints before execution.

This design prevents typical SQL injection by treating input values as data, not as executable SQL fragments.

```mermaid
flowchart TD
  Input["User-supplied statement + params[]"] --> Validate["Validate allowed placeholders"]
  Validate --> Allowed{"Only supported placeholders?"}
  Allowed -->|No| Reject["Reject unsupported placeholder"]
  Allowed -->|Yes| TypeCheck["Check statement category"]
  TypeCheck --> QueryAllowed{"Is it a query?"}
  QueryAllowed -->|No| RejectDML["Reject DDL/DML/PLSQL"]
  QueryAllowed -->|Yes| Bind["Bind parameters positionally"]
  Bind --> Execute["Execute bound statement"]
```

**Diagram sources**
- [oracle_fdw--1.2--1.3.sql:1-39](file://oracle_fdw--1.2--1.3.sql#L1-L39)
- [oracle_utils.c:2666-2919](file://oracle_utils.c#L2666-L2919)

**Section sources**
- [oracle_fdw--1.2--1.3.sql:1-39](file://oracle_fdw--1.2--1.3.sql#L1-L39)
- [oracle_utils.c:2666-2919](file://oracle_utils.c#L2666-L2919)
- [README.oracle_fdw:1-200](file://README.oracle_fdw#L1-L200)

### Connection Security Options, SSL/TLS, and Network Security
- **Network endpoint**: The server option `dbserver` specifies the Oracle connect string. This may be a TNS alias, EZCONNECT string, or another Oracle naming method.
- **TLS/SSL**: No explicit TLS options are implemented within oracle_fdw itself. Transport encryption depends entirely on the Oracle client configuration and the connect string. Administrators should configure Oracle Net Services (for example, `sqlnet.ora`) to require encryption where appropriate.
- **Auditability aids**: When creating new sessions, the wrapper sets Oracle session attributes such as module, action, and driver name, which can help distinguish oracle_fdw activity in Oracle-side auditing.
- **Logging caution**: Debug logging can include sensitive information such as remote statements. Do not enable verbose logging in production without reviewing log retention and access controls.

**Section sources**
- [oracle_fdw.c:180-240](file://oracle_fdw.c#L180-L240)
- [oracle_utils.c:369-520](file://oracle_utils.c#L369-L520)
- [README.oracle_fdw:1-200](file://README.oracle_fdw#L1-L200)

### Audit Logging Capabilities
- **Oracle-side visibility**: The wrapper sets session metadata including module, action, and driver name during authentication. These values can be correlated with Oracle audit trails and V$ views.
- **PostgreSQL-side diagnostics**: The extension exposes diagnostic functions and debug-level logs. Logs may contain query text and environment details, so they must be protected carefully.
- **No built-in application audit table**: oracle_fdw does not create its own audit tables; organizations should rely on Oracle auditing and PostgreSQL log management for comprehensive audit trails.

**Section sources**
- [oracle_utils.c:369-520](file://oracle_utils.c#L369-L520)
- [README.oracle_fdw:1-200](file://README.oracle_fdw#L1-L200)

### Security-Related Configuration Options
Relevant options include:

- `user`: Oracle username in the user mapping.
- `password`: Oracle password in the user mapping.
- `dbserver`: Oracle connect string for the foreign server.
- `isolation_level`: Controls transaction isolation semantics mapped to Oracle transaction modes.
- `nchar`, `set_timezone`, `readonly`, `prefetch`, `lob_prefetch`, `max_long`, `sample_percent`: Other operational options validated by the wrapper.

Validation rules reject invalid option names, invalid ranges, and disallowed characters in certain identifiers.

**Section sources**
- [oracle_fdw.c:180-240](file://oracle_fdw.c#L180-L240)
- [oracle_fdw.c:490-660](file://oracle_fdw.c#L490-L660)
- [oracle_fdw.c:6050-6170](file://oracle_fdw.c#L6050-L6170)

### Best Practices for Securing Oracle Connections from PostgreSQL
- **Least privilege**:
  - Create a dedicated Oracle schema/user for PostgreSQL access.
  - Grant only the minimum object privileges required by the application.
  - Avoid granting broad roles like `DBA` to the FDW user.
- **Credential management**:
  - Prefer external authentication where possible to avoid storing passwords in PostgreSQL catalogs.
  - If passwords are necessary, restrict access to the database catalogs and limit who can view or modify user mappings.
  - Rotate Oracle credentials regularly and update the corresponding user mappings.
- **Restrict dynamic query functions**:
  - Do not grant `EXECUTE` on `oracle_query`, `oracle_scalar`, `oracle_call`, `oracle_exec`, or `oracle_execute` to untrusted roles.
  - Encapsulate allowed remote calls behind narrowly scoped `SECURITY DEFINER` functions if needed.
- **Transport security**:
  - Configure Oracle Net Services to require encrypted connections when crossing untrusted networks.
  - Validate certificate and encryption settings in Oracle client configuration.
- **Logging hygiene**:
  - Disable debug logging that could emit remote SQL or environment variables in production.
  - Centralize and protect PostgreSQL logs and Oracle audit logs.
- **Transaction safety**:
  - Be aware that some helper functions can issue implicit commits or alter transaction boundaries; use them outside long-running multi-statement transactions where possible.

[No sources needed since this section provides general guidance]

### Common Security Vulnerabilities and Mitigations Specific to This FDW
- **Arbitrary remote SQL execution**:
  - Risk: Functions like `oracle_execute`, `oracle_query`, `oracle_call`, and `oracle_exec` can run remote SQL or PL/SQL.
  - Mitigation: Revoke public access and grant only to trusted roles; constrain inputs through application logic; prefer prepared parameterized calls over ad-hoc construction.
- **SQL injection via unsanitized dynamic statements**:
  - Risk: Concatenating user input directly into statement text bypasses binding.
  - Mitigation: Always use the `params` arrays and positional placeholders documented for the dynamic query functions.
- **Credential leakage in logs**:
  - Risk: Debug logs may contain statements and environment details.
  - Mitigation: Limit log levels, rotate logs securely, and restrict file permissions.
- **Overly broad Oracle privileges**:
  - Risk: The Oracle user used by the FDW has more rights than necessary.
  - Mitigation: Apply least privilege at the Oracle side and test write/read paths separately.
- **Missing transport encryption**:
  - Risk: Credentials and data travel in cleartext if Oracle Net is not configured for encryption.
  - Mitigation: Enforce encryption in Oracle client configuration and firewall rules.

**Section sources**
- [oracle_fdw--1.2--1.3.sql:35-39](file://oracle_fdw--1.2--1.3.sql#L35-L39)
- [oracle_utils.c:2666-2919](file://oracle_utils.c#L2666-L2919)
- [README.oracle_fdw:1-200](file://README.oracle_fdw#L1-L200)

## Dependency Analysis
The security surface involves interactions among several components:

```mermaid
graph LR
  PGUser["PostgreSQL Role"] --> Mapping["User Mapping"]
  Mapping --> FDW["oracle_fdw.c"]
  FDW --> Options["Option Validator"]
  FDW --> Session["oracle_utils.c Session Manager"]
  Session --> OCI["OCI API"]
  OCI --> Oracle["Oracle Server"]
  API["Dynamic Query Functions"] --> Parser["Statement Validator"]
  Parser --> Binder["Parameter Binder"]
  Binder --> Session
```

**Diagram sources**
- [oracle_fdw.c:490-660](file://oracle_fdw.c#L490-L660)
- [oracle_fdw.c:6050-6170](file://oracle_fdw.c#L6050-L6170)
- [oracle_utils.c:2666-2919](file://oracle_utils.c#L2666-L2919)
- [oracle_utils.c:120-520](file://oracle_utils.c#L120-L520)

**Section sources**
- [oracle_fdw.c:490-660](file://oracle_fdw.c#L490-L660)
- [oracle_fdw.c:6050-6170](file://oracle_fdw.c#L6050-L6170)
- [oracle_utils.c:120-520](file://oracle_utils.c#L120-L520)
- [oracle_utils.c:2666-2919](file://oracle_utils.c#L2666-L2919)

## Performance Considerations
Security features should not be confused with performance tuning, but they can affect behavior:

- **Read-only mode**: Selecting a read-only isolation level can reduce the chance of accidental writes while preserving correctness for read workloads.
- **Prefetch settings**: Large prefetch values improve throughput but increase memory use; they do not weaken security.
- **LOB prefetch**: Large LOB buffers can consume significant memory; tune conservatively in constrained environments.
- **Debug logging**: Enabling detailed logs increases I/O and can expose secrets; disable in production.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common security-related issues and remedies:

- **Authentication failures**:
  - Verify the Oracle user exists or external authentication is correctly configured.
  - Confirm the connect string resolves correctly.
  - Check Oracle client logs for authentication errors reported by OCI.
- **Permission denied after successful authentication**:
  - Inspect Oracle privileges for the mapped Oracle user.
  - Ensure the Oracle schema name and object names match expectations.
- **Unexpected behavior from dynamic query functions**:
  - Confirm that only supported placeholders are used.
  - Verify that query-only functions receive query-like statements.
  - Restrict `EXECUTE` privileges to trusted roles.
- **Sensitive data appearing in logs**:
  - Reduce log verbosity.
  - Review and restrict access to log directories.

**Section sources**
- [oracle_utils.c:369-520](file://oracle_utils.c#L369-L520)
- [oracle_fdw--1.2--1.3.sql:1-39](file://oracle_fdw--1.2--1.3.sql#L1-L39)
- [README.oracle_fdw:1-200](file://README.oracle_fdw#L1-L200)

## Conclusion
oracle_fdw’s security model combines PostgreSQL catalog-based access control with Oracle user identity and object privileges. Password-based and external authentication are supported, with explicit credential handling in the OCI session layer. The dynamic query API uses positional parameter binding to mitigate SQL injection, while arbitrary execution functions are intentionally restricted from public access. There is no built-in TLS configuration inside the wrapper; administrators must secure the transport through Oracle Net and network policies. Operational best practices emphasize least privilege, careful credential management, strict control over dynamic query functions, and disciplined logging and auditing.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Appendix A: Key Security-Related File Responsibilities
- [oracle_fdw.c](file://oracle_fdw.c): FDW entry points, option validation, plan/scan integration, and resolution of server/mapping options.
- [oracle_fdw.h](file://oracle_fdw.h): Shared internal structures for sessions, servers, environments, and dynamic query state.
- [oracle_utils.c](file://oracle_utils.c): OCI connection lifecycle, authentication, session attributes, and dynamic query parameter binding.
- [oracle_fdw--1.2--1.3.sql](file://oracle_fdw--1.2--1.3.sql): Extension function definitions and revocation of public access.
- [sql/oracle_fdw.sql](file://sql/oracle_fdw.sql): Test scenarios including `SECURITY DEFINER` and role-based access verification.
- [README.oracle_fdw](file://README.oracle_fdw): End-user documentation describing setup, usage, and the fork’s additional functions.

**Section sources**
- [oracle_fdw.c:180-240](file://oracle_fdw.c#L180-L240)
- [oracle_fdw.h:30-60](file://oracle_fdw.h#L30-L60)
- [oracle_utils.c:120-520](file://oracle_utils.c#L120-L520)
- [oracle_fdw--1.2--1.3.sql:1-39](file://oracle_fdw--1.2--1.3.sql#L1-L39)
- [sql/oracle_fdw.sql:580-620](file://sql/oracle_fdw.sql#L580-L620)
- [README.oracle_fdw:1-200](file://README.oracle_fdw#L1-L200)