# User Mapping Options

<cite>
**Referenced Files in This Document**
- [README.oracle_fdw](file://README.oracle_fdw)
- [oracle_fdw.c](file://oracle_fdw.c)
- [oracle_fdw.h](file://oracle_fdw.h)
- [usage-examples.md](file://doc/usage-examples.md)
- [expected/oracle_fdw.out](file://expected/oracle_fdw.out)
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
This document explains how user mapping options work in the Oracle FDW fork, with a focus on authentication, privilege exposure, session initialization, security posture, environment variables, and troubleshooting. It is intended for DBAs and application developers who configure `CREATE USER MAPPING` statements to connect PostgreSQL to Oracle through `oracle_fdw`.

The key idea is that a PostgreSQL role is mapped to an Oracle database user through a foreign server. The mapping supplies the Oracle username and password used when establishing the remote connection. Other options such as isolation level and NLS settings are available at different scopes, including the foreign data wrapper, foreign server, and foreign table levels.

## Project Structure
The documentation concerns files that define supported options, validate them, construct Oracle sessions, and expose diagnostic functions:

- `README.oracle_fdw`: End-user documentation covering options, usage, permissions, connections, and behavior.
- `oracle_fdw.c`: Core implementation defining valid option names, validation rules, option resolution across catalogs, session creation, and diagnostic output.
- `oracle_fdw.h`: Header declaring types such as the Oracle transaction isolation-level enum and exported session helpers.
- `doc/usage-examples.md`: Verified examples showing minimal setup, including `CREATE USER MAPPING`.
- `expected/oracle_fdw.out`: Regression expectations showing expected errors, including missing user mappings.

```mermaid
graph TB
    A["README.oracle_fdw"] --> B["oracle_fdw.c"]
    C["oracle_fdw.h"] --> B
    D["doc/usage-examples.md"] --> B
    E["expected/oracle_fdw.out"] --> B
```

**Diagram sources**
- [README.oracle_fdw:1-200](file://README.oracle_fdw#L1-L200)
- [oracle_fdw.c:180-270](file://oracle_fdw.c#L180-L270)
- [oracle_fdw.h:240-260](file://oracle_fdw.h#L240-L260)
- [doc/usage-examples.md:1-60](file://doc/usage-examples.md#L1-L60)
- [expected/oracle_fdw.out:10-10](file://expected/oracle_fdw.out#L10-L10)

**Section sources**
- [README.oracle_fdw:1-200](file://README.oracle_fdw#L1-L200)
- [oracle_fdw.c:180-270](file://oracle_fdw.c#L180-L270)
- [oracle_fdw.h:240-260](file://oracle_fdw.h#L240-L260)
- [doc/usage-examples.md:1-60](file://doc/usage-examples.md#L1-L60)
- [expected/oracle_fdw.out:10-10](file://expected/oracle_fdw.out#L10-L10)

## Core Components
Oracle FDW supports several option categories relevant to user mappings:

| Option | Supported Scope | Purpose | Validation / Behavior |
|---|---:|---|---|
| `user` | User mapping | Oracle username used for authentication | Required for user mapping context |
| `password` | User mapping | Oracle password used for authentication | Required for user mapping context |
| `isolation_level` | Foreign data wrapper, foreign server | Controls Oracle transaction isolation | Accepts `serializable`, `read_committed`, or `read_only`; invalid values raise an error |
| `nls_lang` | Foreign data wrapper, foreign server, import flow | Controls Oracle locale and character set; can be guessed if omitted | Used when creating Oracle sessions |
| `set_timezone` | Foreign server, import flow | Requests setting the Oracle session time zone | Boolean option; when enabled, PostgreSQL timezone information is passed to the Oracle session |

The core option definitions live in the main implementation file. Both `user` and `password` are marked required in the user mapping catalog context. `isolation_level` is validated against a fixed set of accepted values.

```mermaid
flowchart TD
    Start(["Option processing"]) --> CheckContext["Check catalog context"]
    CheckContext --> IsUserMapping{"Is user mapping?"}
    IsUserMapping -->|Yes| RequireUser["Require 'user'"]
    IsUserMapping -->|Yes| RequirePassword["Require 'password'"]
    IsUserMapping -->|No| ServerOrFDW["Foreign server or FDW scope"]
    ServerOrFDW --> ValidateIso["Validate 'isolation_level'"]
    RequireUser --> Next["Continue processing"]
    RequirePassword --> Next
    ValidateIso --> Next
```

**Diagram sources**
- [oracle_fdw.c:180-270](file://oracle_fdw.c#L180-L270)
- [oracle_fdw.c:520-640](file://oracle_fdw.c#L520-L640)
- [oracle_fdw.c:7551-7580](file://oracle_fdw.c#L7551-L7580)

**Section sources**
- [oracle_fdw.c:180-270](file://oracle_fdw.c#L180-L270)
- [oracle_fdw.c:520-640](file://oracle_fdw.c#L520-L640)
- [oracle_fdw.c:7551-7580](file://oracle_fdw.c#L7551-L7580)

## Architecture Overview
A typical Oracle FDW workflow begins with PostgreSQL planning and execution against a foreign table. For each operation, oracle_fdw resolves options from the foreign data wrapper, foreign server, user mapping, and foreign table. It then creates or reuses an Oracle session using the resolved Oracle username, password, isolation level, and NLS settings.

```mermaid
sequenceDiagram
    participant PG as "PostgreSQL"
    participant FDW as "oracle_fdw.c"
    participant CAT as "Catalog Resolution"
    participant SES as "Oracle Session"
    participant ORA as "Oracle Database"

    PG->>FDW: Plan/execute foreign table operation
    FDW->>CAT: Resolve FDW, server, mapping, table options
    CAT-->>FDW: Combined options including user and password
    FDW->>SES: Create session with connect string, isolation level, user, password, NLS, timezone
    SES->>ORA: Establish connection
    ORA-->>SES: Connection established
    SES-->>FDW: Session handle
    FDW->>ORA: Execute query or describe table
    ORA-->>FDW: Result or metadata
    FDW-->>PG: Return rows or status
```

**Diagram sources**
- [oracle_fdw.c:3300-3430](file://oracle_fdw.c#L3300-L3430)
- [oracle_fdw.c:1930-1950](file://oracle_fdw.c#L1930-L1950)
- [oracle_fdw.c:2440-2460](file://oracle_fdw.c#L2440-L2460)
- [oracle_fdw.c:2560-2585](file://oracle_fdw.c#L2560-L2585)

**Section sources**
- [oracle_fdw.c:3300-3430](file://oracle_fdw.c#L3300-L3430)
- [oracle_fdw.c:1930-1950](file://oracle_fdw.c#L1930-L1950)
- [oracle_fdw.c:2440-2460](file://oracle_fdw.c#L2440-L2460)
- [oracle_fdw.c:2560-2585](file://oracle_fdw.c#L2560-L2585)

## Detailed Component Analysis

### Authentication Options: `user` and `password`
The `user` and `password` options are user-mapping-specific. They are declared as required in the user mapping catalog context and are passed directly into the session creation routine. During planning and execution, the resolved user mapping supplies these values to `oracleGetSession`.

Important points:
- `user` identifies the Oracle account under which the remote connection is made.
- `password` is supplied as a plain text option value in the user mapping definition.
- There is no built-in encryption of the password stored by oracle_fdw itself; the value is part of the PostgreSQL catalog entry for the user mapping.
- External authentication mechanisms are mentioned in the end-user documentation as an alternative to storing Oracle passwords in the user mapping.

```mermaid
classDiagram
    class OracleFdwState {
        +char* dbserver
        +oraIsoLevel isolation_level
        +char* user
        +char* password
        +char* nls_lang
        +char* timezone
        +oracleSession* session
    }

    class CatalogResolution {
        +resolve FDW options
        +resolve server options
        +resolve user mapping options
        +resolve table options
    }

    class SessionCreation {
        +oracleGetSession(...)
    }

    OracleFdwState --> CatalogResolution : "reads user and password"
    CatalogResolution --> SessionCreation : "passes credentials"
```

**Diagram sources**
- [oracle_fdw.c:250-270](file://oracle_fdw.c#L250-L270)
- [oracle_fdw.c:3300-3430](file://oracle_fdw.c#L3300-L3430)
- [oracle_fdw.c:1930-1950](file://oracle_fdw.c#L1930-L1950)

**Section sources**
- [oracle_fdw.c:180-270](file://oracle_fdw.c#L180-L270)
- [oracle_fdw.c:3300-3430](file://oracle_fdw.c#L3300-L3430)
- [README.oracle_fdw:1-200](file://README.oracle_fdw#L1-L200)

#### Encrypted Password Storage and Credential Management
The repository does not implement its own encrypted password store. The implementation treats the `password` option as a string passed to the session layer. Best practices derived from the code and documentation include:

- Use external authentication where possible, as suggested in the README, to avoid embedding plaintext Oracle passwords in PostgreSQL catalogs.
- Restrict access to the PostgreSQL database so only authorized roles can view or modify user mappings.
- Grant usage on the foreign server only to roles that need it.
- Limit privileges of the Oracle account used by the mapping to the minimum required for the application.
- Rotate Oracle credentials regularly and update the corresponding user mapping.
- Audit who can create, alter, or drop user mappings through PostgreSQL roles and privileges.

These recommendations follow from the fact that `password` is a required user-mapping option and is passed directly into session creation without an explicit encryption mechanism in the FDW code.

**Section sources**
- [oracle_fdw.c:180-270](file://oracle_fdw.c#L180-L270)
- [oracle_fdw.c:3300-3430](file://oracle_fdw.c#L3300-L3430)
- [README.oracle_fdw:1-200](file://README.oracle_fdw#L1-L200)

### Role Mapping: PostgreSQL Roles to Oracle Privileges
Oracle FDW maps a PostgreSQL role to an Oracle user through the user mapping. It does not provide a separate “role mapping” option that translates PostgreSQL roles into Oracle roles. Instead:

- Each PostgreSQL role should have its own user mapping pointing to the appropriate Oracle user.
- The Oracle user must have the necessary Oracle privileges, such as `CREATE SESSION` and object privileges on tables or views accessed by the foreign table.
- The README explicitly states that the Oracle user needs `CREATE SESSION` and rights to select from the target table or view.

```mermaid
flowchart TD
    PGRole["PostgreSQL Role"] --> UM["CREATE USER MAPPING"]
    UM --> OM["Oracle User"]
    OM --> OP["Oracle Privileges<br/>CREATE SESSION, SELECT, etc."]
    OP --> FT["Foreign Table Access"]
```

**Diagram sources**
- [README.oracle_fdw:650-900](file://README.oracle_fdw#L650-L900)
- [expected/oracle_fdw.out:10-10](file://expected/oracle_fdw.out#L10-L10)

**Section sources**
- [README.oracle_fdw:650-900](file://README.oracle_fdw#L650-L900)
- [expected/oracle_fdw.out:10-10](file://expected/oracle_fdw.out#L10-L10)

### Session Initialization Parameters
Several parameters influence the Oracle session created by oracle_fdw:

| Parameter | Source | Effect |
|---|---|---|
| `dbserver` | Foreign server | Provides the Oracle connect string or naming method |
| `isolation_level` | FDW, server, or inherited configuration | Selects Oracle transaction isolation mode |
| `nls_lang` | FDW, server, or import flow | Sets Oracle locale and character set; may be auto-guessed |
| `set_timezone` | Foreign server or import flow | Requests passing the PostgreSQL session timezone to Oracle |
| Transaction read-only state | PostgreSQL GUC `transaction_read_only` | Overrides isolation level to read-only when enabled |

The default isolation level is serializable. When PostgreSQL is configured as read-only, the implementation forces read-only behavior for Oracle operations.

```mermaid
flowchart TD
    Start(["Session initialization"]) --> ReadGUC["Read 'transaction_read_only'"]
    ReadGUC --> IsoChoice{"Is PostgreSQL read-only?"}
    IsoChoice -->|Yes| ReadOnly["Use ORA_TRANS_READ_ONLY"]
    IsoChoice -->|No| UseConfig["Use configured isolation_level"]
    UseConfig --> CreateSession["Call oracleGetSession"]
    ReadOnly --> CreateSession
    CreateSession --> ApplyNLS["Apply NLS_LANG"]
    ApplyNLS --> ApplyTZ["Apply timezone if requested"]
    ApplyTZ --> Connected["Connected Oracle session"]
```

**Diagram sources**
- [oracle_fdw.c:3400-3420](file://oracle_fdw.c#L3400-L3420)
- [oracle_fdw.c:7551-7580](file://oracle_fdw.c#L7551-L7580)

**Section sources**
- [oracle_fdw.c:3400-3420](file://oracle_fdw.c#L3400-L3420)
- [oracle_fdw.c:7551-7580](file://oracle_fdw.c#L7551-L7580)
- [oracle_fdw.h:240-260](file://oracle_fdw.h#L240-L260)

### Security-Related Options
The repository does not define dedicated security flags such as “connection isolation” or “privilege escalation control” beyond the existing options. Security-relevant behavior includes:

- **Connection isolation**: Controlled by `isolation_level`, which accepts `serializable`, `read_committed`, or `read_only`. Invalid values are rejected.
- **Privilege escalation controls**: Not implemented as an FDW option. The Oracle user associated with the mapping has whatever Oracle privileges that user possesses. The FDW does not elevate privileges beyond those granted to the mapped Oracle user.
- **Audit logging integration**: No explicit audit logging hook is defined in the examined code. Auditing depends on Oracle-side auditing and PostgreSQL-side audit extensions.
- **Function execution risk**: Functions such as `oracle_execute`, `oracle_query`, `oracle_scalar`, `oracle_call`, and `oracle_exec` execute SQL with the credentials of the user mapping. The usage examples revoke these functions from `PUBLIC` and recommend granting them only to trusted roles.

```mermaid
flowchart TD
    App["Application"] --> Func["oracle_* functions"]
    Func --> UM["User mapping credentials"]
    UM --> ORA["Oracle database"]
    Note["Security note:<br/>Functions execute with mapping credentials"] --> Func
```

**Diagram sources**
- [doc/usage-examples.md:1-60](file://doc/usage-examples.md#L1-L60)
- [oracle_fdw.c:7551-7580](file://oracle_fdw.c#L7551-L7580)

**Section sources**
- [doc/usage-examples.md:1-60](file://doc/usage-examples.md#L1-L60)
- [oracle_fdw.c:7551-7580](file://oracle_fdw.c#L7551-L7580)

### Environment Variables Specific to Oracle Sessions
The diagnostic function `oracle_diag` can print selected Oracle environment variables when called without arguments or with `NULL`. The variables shown include:

- `ORACLE_HOME`
- `ORACLE_SID`
- `TWO_TASK`

These variables affect Oracle client connection behavior. The README also notes that the PostgreSQL server process must see the Oracle client libraries and connection environment, such as `TWO_TASK`, or `ORACLE_HOME` and `ORACLE_SID`.

```mermaid
flowchart TD
    Diag["oracle_diag()"] --> ReadEnv["Read Oracle environment variables"]
    ReadEnv --> Home["ORACLE_HOME"]
    ReadEnv --> Sid["ORACLE_SID"]
    ReadEnv --> Task["TWO_TASK"]
    Home --> Output["Diagnostic output"]
    Sid --> Output
    Task --> Output
```

**Diagram sources**
- [oracle_fdw.c:673-721](file://oracle_fdw.c#L673-L721)
- [README.oracle_fdw:1-200](file://README.oracle_fdw#L1-L200)

**Section sources**
- [oracle_fdw.c:673-721](file://oracle_fdw.c#L673-L721)
- [README.oracle_fdw:1-200](file://README.oracle_fdw#L1-L200)

### Examples of `CREATE USER MAPPING` Statements
The following example patterns correspond to verified or documented scenarios. Replace placeholder values with your actual server name, PostgreSQL role, and Oracle credentials.

1. Minimal setup with local Oracle connection:
   - Create extension and server.
   - Create a user mapping for the current PostgreSQL role.
   - Provide `user` and `password`.

2. Remote Oracle connection:
   - Set the foreign server’s `dbserver` option to a remote connect string.
   - Define a user mapping with the Oracle username and password.

3. Using a specific PostgreSQL role:
   - Create a user mapping for a named role instead of `CURRENT_USER`.

The repository contains concrete examples in the usage examples document and regression expectations. The README also shows a basic `CREATE USER MAPPING` pattern using `user` and `password`.

**Section sources**
- [doc/usage-examples.md:1-60](file://doc/usage-examples.md#L1-L60)
- [expected/oracle_fdw.out:10-10](file://expected/oracle_fdw.out#L10-L10)
- [README.oracle_fdw:1-200](file://README.oracle_fdw#L1-L200)

### How User Mappings Interact with PostgreSQL’s Security Model
- A foreign server represents the Oracle connection endpoint.
- A user mapping binds a PostgreSQL role to an Oracle user.
- Query-time permission checks use the current PostgreSQL role to locate the correct user mapping.
- If no mapping exists for the current user, the operation fails.
- The README warns that Oracle metadata access can occur during planning, before PostgreSQL-level permission checks on the foreign table.

```mermaid
sequenceDiagram
    participant U as "PostgreSQL User"
    participant P as "Planner"
    participant M as "User Mapping Lookup"
    participant O as "Oracle"

    U->>P: Query foreign table
    P->>M: Find mapping for current user
    M-->>P: Mapping found or missing
    alt Missing mapping
        P-->>U: Error: user mapping not found
    else Mapping found
        P->>O: Describe remote table
        O-->>P: Metadata
        P-->>U: Continue query
    end
```

**Diagram sources**
- [expected/oracle_fdw.out:869-885](file://expected/oracle_fdw.out#L869-L885)
- [README.oracle_fdw:650-900](file://README.oracle_fdw#L650-L900)

**Section sources**
- [expected/oracle_fdw.out:869-885](file://expected/oracle_fdw.out#L869-L885)
- [README.oracle_fdw:650-900](file://README.oracle_fdw#L650-L900)

## Dependency Analysis
The option system depends on several components:

- Option names and allowed contexts are defined centrally.
- Validation enforces required options and acceptable ranges or values.
- Option resolution combines FDW, server, mapping, and table options.
- Session creation consumes the resolved authentication and session-related options.

```mermaid
graph LR
    OptDefs["Option definitions"] --> Validator["Validation logic"]
    Validator --> Resolver["Option resolver"]
    Resolver --> State["OracleFdwState"]
    State --> Session["oracleGetSession"]
    Session --> Oracle["Oracle connection"]
```

**Diagram sources**
- [oracle_fdw.c:180-270](file://oracle_fdw.c#L180-L270)
- [oracle_fdw.c:520-640](file://oracle_fdw.c#L520-L640)
- [oracle_fdw.c:3300-3430](file://oracle_fdw.c#L3300-L3430)

**Section sources**
- [oracle_fdw.c:180-270](file://oracle_fdw.c#L180-L270)
- [oracle_fdw.c:520-640](file://oracle_fdw.c#L520-L640)
- [oracle_fdw.c:3300-3430](file://oracle_fdw.c#L3300-L3430)

## Performance Considerations
Although this section focuses on user mapping options, related session behavior affects performance:

- `isolation_level` influences locking and concurrency. Serializable transactions are the default and can cause serialization failures under contention.
- `nls_lang` affects character conversion and locale behavior.
- Connection caching reduces the cost of repeated Oracle connections within a PostgreSQL session.
- High prefetch settings improve throughput but increase memory usage.

Recommendations:
- Choose `read_committed` unless strict serializability is required.
- Avoid unnecessarily high `prefetch` or `lob_prefetch` values.
- Use `oracle_close_connections()` in long-running sessions when idle Oracle connections become a resource concern.

**Section sources**
- [README.oracle_fdw:650-900](file://README.oracle_fdw#L650-L900)
- [oracle_fdw.c:7551-7580](file://oracle_fdw.c#L7551-L7580)

## Troubleshooting Guide

### Common Authentication Failures
- **Missing user mapping**: If the current PostgreSQL role has no mapping for the server, queries fail with a user mapping not found error.
- **Invalid Oracle credentials**: An incorrect `user` or `password` will fail at the Oracle connection stage.
- **Insufficient Oracle privileges**: The mapped Oracle user must have `CREATE SESSION` and appropriate object privileges.
- **Environment variable issues**: Missing or incorrect `ORACLE_HOME`, `ORACLE_SID`, or `TWO_TASK` can prevent Oracle client connections.

### Diagnostic Steps
1. Verify the user mapping exists for the current PostgreSQL role and server.
2. Confirm that `user` and `password` are correctly specified.
3. Check Oracle privileges for the mapped Oracle user.
4. Use `oracle_diag()` to inspect Oracle environment variables visible to the PostgreSQL backend.
5. Review the foreign server’s `dbserver` setting and network connectivity.
6. Check PostgreSQL audit logs and Oracle audit logs for authentication failures.

```mermaid
flowchart TD
    Problem["Authentication or connection failure"] --> CheckUM["Check user mapping exists"]
    CheckUM --> CheckCreds["Verify Oracle user and password"]
    CheckCreds --> CheckPrivs["Check Oracle privileges"]
    CheckPrivs --> CheckEnv["Check ORACLE_HOME, ORACLE_SID, TWO_TASK"]
    CheckEnv --> DiagFunc["Run oracle_diag()"]
    DiagFunc --> Fix["Correct configuration or credentials"]
```

**Diagram sources**
- [expected/oracle_fdw.out:869-885](file://expected/oracle_fdw.out#L869-L885)
- [oracle_fdw.c:673-721](file://oracle_fdw.c#L673-L721)
- [README.oracle_fdw:650-900](file://README.oracle_fdw#L650-L900)

**Section sources**
- [expected/oracle_fdw.out:869-885](file://expected/oracle_fdw.out#L869-L885)
- [oracle_fdw.c:673-721](file://oracle_fdw.c#L673-L721)
- [README.oracle_fdw:650-900](file://README.oracle_fdw#L650-L900)

## Conclusion
Oracle FDW’s user mapping options center on authenticating a PostgreSQL role as an Oracle user. The `user` and `password` options are required for user mappings and are passed directly to the Oracle session layer. Security relies on proper PostgreSQL role scoping, restricted access to user mappings, least-privilege Oracle accounts, and careful handling of sensitive credential functions. Transaction isolation, NLS locale, timezone handling, and Oracle environment variables shape session behavior. For reliable deployments, combine secure credential management, explicit privilege assignment, and targeted diagnostics.