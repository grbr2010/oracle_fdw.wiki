# PL/SQL Call Functions

<cite>
**Referenced Files in This Document**
- [oracle_fdw.c](file://oracle_fdw.c)
- [README.oracle_fdw](file://README.oracle_fdw)
- [doc/usage-examples.md](file://doc/usage-examples.md)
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
10. [Appendices](#appendices)

## Introduction
This document explains the PL/SQL call interface provided by the forked `oracle_fdw` extension for PostgreSQL. It focuses on two functions designed to migrate Oracle database link calls and remote PL/SQL execution into PostgreSQL:

- `oracle_call(server_name, func_name, VARIADIC args...)`: a convenience wrapper that invokes a remote Oracle function and returns its result as text.
- `oracle_exec(server_name, block, VARIADIC args...)`: a general-purpose interface for executing anonymous PL/SQL blocks with parameter binding and result capture through a special output bind variable.

These functions allow calling Oracle functions, procedures, and packages from PostgreSQL without relying on Oracle database links. They are especially useful when migrating PL/SQL code that previously used `pkg.func@dblink(...)` or DML inside remote function calls.

The implementation uses an anonymous PL/SQL block under the hood, binds parameters positionally, executes the statement against the remote Oracle server, and converts the returned value to a PostgreSQL `text`.

## Project Structure
The PL/SQL call functionality is implemented in the main extension source file and documented in the README and usage examples. Test expectations show how the functions behave in regression scenarios.

```mermaid
graph TB
    PG["PostgreSQL Server"]
    EXT["oracle_fdw Extension"]
    CALL["oracle_call"]
    EXEC["oracle_exec"]
    OCI["Oracle Client / OCI"]
    ORA["Remote Oracle Server"]

    PG --> EXT
    EXT --> CALL
    EXT --> EXEC
    CALL --> OCI
    EXEC --> OCI
    OCI --> ORA
    ORA --> OCI
    OCI --> EXT
    EXT --> PG
```

**Diagram sources**
- [oracle_fdw.c:1164-1288](file://oracle_fdw.c#L1164-L1288)
- [oracle_fdw.c:1288-1520](file://oracle_fdw.c#L1288-L1520)

**Section sources**
- [oracle_fdw.c:308-322](file://oracle_fdw.c#L308-L322)
- [README.oracle_fdw:12-18](file://README.oracle_fdw#L12-L18)

## Core Components
This section documents the two PL/SQL call interface functions.

### `oracle_call`
`oracle_call` is a checked, convenient wrapper for calling a remote Oracle function that may modify data. It accepts:

| Parameter | Type | Required | Meaning |
|---|---|---:|---|
| `server_name` | `name` | Yes | Name of the Oracle foreign server configured in PostgreSQL. |
| `func_name` | `text` | Yes | Remote function name using one to three unquoted identifier segments, such as `func`, `schema.func`, or `schema.package.func`. |
| `args...` | `VARIADIC args text[]` | No | Positional arguments passed as strings. The default is an empty array. |

It returns `text`. A NULL return value means the remote function returned SQL `NULL`.

Key behaviors:

- The function constructs an anonymous PL/SQL block internally that assigns the function result to a reserved output bind variable.
- Arguments are bound to positional placeholders starting at `:p1`.
- The function name must be an unquoted identifier sequence with up to three dot-separated segments. Quoted identifiers, overloaded names, or longer/more complex names require `oracle_exec`.
- The implementation validates the function name, checks Oracle identifier length limits based on the remote server version, connects to the remote server, prepares and executes the generated block, and returns the captured result.
- If the PostgreSQL session is not read-only, it marks the connection as having modified Oracle data before preparing the block.
- On error, it closes the remote statement handle before rethrowing the exception, preventing a cursor leak on the cached connection.

**Section sources**
- [oracle_fdw.c:1153-1288](file://oracle_fdw.c#L1153-L1288)
- [README.oracle_fdw:195-202](file://README.oracle_fdw#L195-L202)
- [README.oracle_fdw:399-414](file://README.oracle_fdw#L399-L414)

### `oracle_exec`
`oracle_exec` executes an arbitrary anonymous PL/SQL block and returns its result as text. It accepts:

| Parameter | Type | Required | Meaning |
|---|---|---:|---|
| `server_name` | `name` | Yes | Name of the Oracle foreign server. |
| `block` | `text` | Yes | Anonymous PL/SQL block that assigns its result to the reserved bind variable `:p0`. |
| `args...` | `VARIADIC args text[]` | No | Positional arguments bound to placeholders `:p1`, `:p2`, and so on. The default is an empty array. |

It returns `text`. A NULL return value means the block did not assign a non-NULL value to `:p0`.

Key behaviors:

- The block must assign its result to `:p0`. Blocks without `:p0` are rejected with a hint to use `oracle_execute` instead.
- Placeholder validation requires positional, consecutive placeholders `:p1`, `:p2`, ..., `:pN`, plus the required output placeholder `:p0`. Named placeholders such as `:name` are rejected.
- The number of input placeholders is cross-checked against the number of supplied parameters.
- Like `oracle_call`, it marks the connection as having modified Oracle data unless the session is read-only, prepares the block, executes it, and returns the captured result.
- It also frees the remote statement handle on error to avoid leaving cursors open.

**Section sources**
- [oracle_fdw.c:1288-1520](file://oracle_fdw.c#L1288-L1520)
- [README.oracle_fdw:197-202](file://README.oracle_fdw#L197-L202)
- [README.oracle_fdw:428-451](file://README.oracle_fdw#L428-L451)

## Architecture Overview
Both functions follow a similar high-level flow:

1. Validate required inputs.
2. Parse variadic parameters into a C string array.
3. For `oracle_call`, validate and constrain the function name; for `oracle_exec`, validate placeholders and their count.
4. Connect to the remote Oracle server using the configured foreign server.
5. Mark the connection as potentially modifying Oracle data if the PostgreSQL session is not read-only.
6. Prepare the remote statement, binding input parameters and the result bind variable.
7. Execute the statement.
8. Convert the returned Oracle value to PostgreSQL `text`.
9. Free temporary resources while preserving the cached connection.

```mermaid
sequenceDiagram
    participant PG as "PostgreSQL"
    participant FC as "Function Call"
    participant S as "Session Manager"
    participant P as "Preparer"
    participant E as "Executor"
    participant O as "Oracle Server"

    PG->>FC: "Call oracle_call or oracle_exec"
    FC->>FC: "Validate inputs<br/>Parse variadic args"
    FC->>S: "Connect to remote server"
    S-->>FC: "Return session"
    FC->>S: "Mark connection as modified (if needed)"
    FC->>P: "Prepare block with bind variables"
    P->>O: "Bind :p0, :p1, :p2, ..."
    P->>O: "Describe and validate statement"
    FC->>E: "Execute block"
    E->>O: "Run PL/SQL block"
    O-->>E: "Return :p0 value"
    E-->>FC: "Convert to text"
    FC->>S: "Free statement handle"
    FC-->>PG: "Return text or NULL"
```

**Diagram sources**
- [oracle_fdw.c:1164-1288](file://oracle_fdw.c#L1164-L1288)
- [oracle_fdw.c:1288-1520](file://oracle_fdw.c#L1288-L1520)

## Detailed Component Analysis

### `oracle_call` Implementation Flow
`oracle_call` enforces a stricter interface than `oracle_exec`. It is intended for simple function calls where the function name can be represented as one to three unquoted identifier segments.

```mermaid
flowchart TD
    Start(["Start oracle_call"]) --> CheckArgs["Check server and function are not NULL"]
    CheckArgs --> ParseFunc["Parse and validate function name"]
    ParseFunc --> Segments{"1 to 3 segments?"}
    Segments -->|No| ErrorName["Error: invalid function name"]
    Segments -->|Yes| CheckLen["Check segment length vs Oracle version"]
    CheckLen --> TooLong{"Segment too long?"}
    TooLong -->|Yes| ErrorLen["Error: segment exceeds identifier limit"]
    TooLong -->|No| Connect["Connect to remote server"]
    Connect --> MarkDml["Mark connection as modified if allowed"]
    MarkDml --> BuildBlock["Build anonymous PL/SQL block<br/>with :p0 output and :p1..:pN inputs"]
    BuildBlock --> Prepare["Prepare statement and bind variables"]
    Prepare --> Execute["Execute block"]
    Execute --> Convert["Convert result to text"]
    Convert --> Cleanup["Free statement and session"]
    Cleanup --> Return(["Return text or NULL"])
    ErrorName --> Cleanup
    ErrorLen --> Cleanup
```

**Diagram sources**
- [oracle_fdw.c:1164-1288](file://oracle_fdw.c#L1164-L1288)

#### Function Name Validation Rules
| Rule | Behavior |
|---|---|
| Number of segments | Must be between 1 and 3. |
| Segment characters | Each segment must begin with a letter or underscore and may contain letters, digits, underscores, `$`, and `#`. |
| Dot separators | Exactly one dot between segments. |
| Identifier length | Depends on Oracle server version: older versions allow shorter identifiers; newer versions allow longer ones. |
| Quoted names | Not accepted by `oracle_call`; use `oracle_exec`. |
| Overloaded names | Not supported by this helper; use `oracle_exec`. |

**Section sources**
- [oracle_fdw.c:1164-1288](file://oracle_fdw.c#L1164-L1288)

### `oracle_exec` Implementation Flow
`oracle_exec` is more flexible because it accepts any anonymous PL/SQL block. Its primary contract is that the block must assign its result to `:p0`.

```mermaid
flowchart TD
    StartExec(["Start oracle_exec"]) --> CheckInputs["Check server and block are not NULL"]
    CheckInputs --> ParseArgs["Parse variadic args"]
    ParseArgs --> CheckPlaceholders["Validate placeholders :p0 and :p1..:pN"]
    CheckPlaceholders --> CountMatch{"Placeholder count matches argument count?"}
    CountMismatch{"Count mismatch"} --> ErrorCount["Error: bind variable count mismatch"]
    CountMatch -->|No| ErrorCount
    CountMatch -->|Yes| ConnectExec["Connect to remote server"]
    ConnectExec --> MarkDmlExec["Mark connection as modified if allowed"]
    MarkDmlExec --> PrepareExec["Prepare block with :p0 and :p1..:pN"]
    PrepareExec --> ExecBlock["Execute anonymous block"]
    ExecBlock --> Capture["Capture :p0 value"]
    Capture --> ConvertExec["Convert to text"]
    ConvertExec --> CleanupExec["Free statement and session"]
    CleanupExec --> ReturnExec(["Return text or NULL"])
```

**Diagram sources**
- [oracle_fdw.c:1288-1520](file://oracle_fdw.c#L1288-L1520)

#### Placeholder Contract
| Placeholder | Direction | Purpose |
|---|---|---|
| `:p0` | OUT | Reserved output bind variable. The block must assign its result to it. |
| `:p1`, `:p2`, ... | IN | Input parameters, bound in order to variadic arguments. |

Validation rules:

- Placeholders must be positional integers.
- Placeholders must be consecutive starting at `:p1`.
- `:p0` must be present.
- The number of input placeholders must equal the number of supplied arguments.
- Named placeholders like `:name` are rejected.
- Alternative quoting forms are recognized during placeholder scanning so placeholders inside quoted literals are not treated as bind variables.

**Section sources**
- [oracle_fdw.c:1288-1520](file://oracle_fdw.c#L1288-L1520)
- [README.oracle_fdw:428-451](file://README.oracle_fdw#L428-L451)

### Variadic Parameter Support
Both functions accept a variadic array of text values. Internally, the implementation parses the variadic parameters into a C string array and passes them as bind parameters to Oracle.

Important characteristics:

- Parameters are passed as strings and interpreted by Oracle.
- A `NULL` element in the variadic array binds SQL `NULL`.
- An empty array means no input parameters.
- The caller should format values appropriately for the target Oracle type. For example, date literals often need explicit formatting.

**Section sources**
- [README.oracle_fdw:160-170](file://README.oracle_fdw#L160-L170)
- [README.oracle_fdw:298-301](file://README.oracle_fdw#L298-L301)
- [doc/usage-examples.md:108-125](file://doc/usage-examples.md#L108-L125)

### OUT Parameter Retrieval Mechanisms
`oracle_call` retrieves the return value of a remote function through the internal output bind variable. `oracle_exec` retrieves the value assigned to `:p0`.

Practical patterns:

- Use `oracle_call` for remote functions, including package functions, when the name fits the simple identifier rule.
- Use `oracle_exec` for procedures with OUT parameters by assigning the desired OUT value to `:p0`.
- Use `oracle_exec` for arbitrary PL/SQL blocks that compute and assign a result to `:p0`.

Example patterns referenced by the test suite:

- Calling a function that modifies data.
- Calling a procedure with IN and OUT parameters.
- Capturing NULL results.
- Rejecting blocks that do not assign `:p0`.
- Rejecting invalid placeholder combinations.

**Section sources**
- [expected/oracle_fdw.out:1297-1443](file://expected/oracle_fdw.out#L1297-L1443)
- [README.oracle_fdw:428-446](file://README.oracle_fdw#L428-L446)

### Exception Handling Patterns
Exceptions raised by Oracle are propagated back to PostgreSQL. Typical handling strategies include:

- Catching errors in PostgreSQL around the call and converting them into application-specific messages.
- Using Oracle-side exception handlers inside the PL/SQL block when you need to translate or wrap Oracle errors before returning a result.
- Using `oracle_exec` when you need custom control flow or error handling logic inside the block.

Test expectations demonstrate:

- Custom Oracle exceptions raised by package functions.
- Rejection of blocks without `:p0`.
- Rejection of invalid placeholder combinations.
- Successful conversion of normal and NULL results.

**Section sources**
- [expected/oracle_fdw.out:1418-1463](file://expected/oracle_fdw.out#L1418-L1463)
- [README.oracle_fdw:428-451](file://README.oracle_fdw#L428-L451)

### PL/SQL Variable Type Mappings
Parameters are passed as text and interpreted by Oracle. Results are returned as text and converted from Oracle’s string representation into PostgreSQL types only for query-oriented functions; for `oracle_call` and `oracle_exec`, the final result is always `text`.

General mapping guidance:

- Numeric values are passed as numeric-looking strings.
- Strings are passed as text.
- Dates often require explicit formatting, especially when the client NLS settings do not match the expected format.
- LOBs, LONG, and user-defined types usually need explicit conversion in the SQL or PL/SQL layer.
- RAW values are transferred as hex strings.

The documentation lists supported Oracle-to-PostgreSQL conversions for table access and dynamic queries, which provide useful context for understanding how Oracle values are represented when crossing the boundary.

**Section sources**
- [README.oracle_fdw:298-301](file://README.oracle_fdw#L298-L301)
- [README.oracle_fdw:307-310](file://README.oracle_fdw#L307-L310)
- [README.oracle_fdw:769-800](file://README.oracle_fdw#L769-L800)

### Block Compilation, Execution Context, and Session Persistence
Each call prepares and executes a remote statement against the connected Oracle session. Important details:

- The function connects to the remote server using the configured foreign server and user mapping.
- The prepared statement handle is freed after execution or on error, preventing remote cursor leaks.
- The PostgreSQL connection/session manager caches connections, but the temporary statement handles are released.
- The transaction modification flag is tracked per connection so that later behavior depends on whether Oracle data was modified during that connection’s transaction.
- If the PostgreSQL session is read-only, the connection is not marked as having modified Oracle data.

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Connected : "connect"
    Connected --> Prepared : "prepare block"
    Prepared --> Executing : "execute"
    Executing --> Result : "success"
    Executing --> Error : "exception"
    Result --> Freed : "free statement handle"
    Error --> Freed
    Freed --> Cached : "release session to cache"
    Cached --> Idle : "next call"
```

**Diagram sources**
- [oracle_fdw.c:1240-1288](file://oracle_fdw.c#L1240-L1288)
- [oracle_fdw.c:1460-1520](file://oracle_fdw.c#L1460-L1520)

**Section sources**
- [oracle_fdw.c:1240-1288](file://oracle_fdw.c#L1240-L1288)
- [oracle_fdw.c:1460-1520](file://oracle_fdw.c#L1460-L1520)

## Dependency Analysis
The PL/SQL call functions depend on several lower-level mechanisms:

- PostgreSQL function registration and variadic parameter parsing.
- Foreign server lookup and connection management.
- Remote statement preparation and execution through the Oracle client interface.
- Placeholder validation for `oracle_exec`.
- Transaction state tracking for Oracle DML.
- Resource cleanup to avoid remote cursor leaks.

```mermaid
graph LR
    FC["PL/SQL Call Functions"]
    PF["PostgreSQL FCManager"]
    SV["Foreign Server Lookup"]
    CN["Connection Manager"]
    PR["Statement Preparer"]
    EX["Statement Executor"]
    VH["Placeholder Validator"]
    TR["Transaction Tracker"]
    OC["Oracle Client Interface"]

    FC --> PF
    FC --> SV
    SV --> CN
    FC --> PR
    FC --> EX
    FC --> VH
    FC --> TR
    PR --> OC
    EX --> OC
```

**Diagram sources**
- [oracle_fdw.c:308-322](file://oracle_fdw.c#L308-L322)
- [oracle_fdw.c:1164-1288](file://oracle_fdw.c#L1164-L1288)
- [oracle_fdw.c:1288-1520](file://oracle_fdw.c#L1288-L1520)

**Section sources**
- [oracle_fdw.c:308-322](file://oracle_fdw.c#L308-L322)
- [CHANGELOG:1-64](file://CHANGELOG#L1-L64)

## Performance Considerations
When migrating Oracle database link calls to `oracle_call` or `oracle_exec`, consider these performance implications:

- Each call prepares and executes a remote statement. This adds overhead compared to native Oracle database link syntax, but it avoids network round-trips caused by multiple individual calls when combined with other optimization strategies.
- Connection pooling effects come from the PostgreSQL side caching Oracle sessions. Statement handles are freed, but the underlying connection may be reused.
- For bulk operations, prefer remote statements that return sets through `oracle_query` or batch PL/SQL logic on the Oracle side rather than issuing many single-row calls.
- For wide result columns, the broader dynamic query implementation reduces prefetches to manage memory; although this applies mainly to query-oriented functions, it illustrates the extension’s awareness of buffer sizing.
- Avoid unnecessary large LOB transfers. When possible, convert or filter data on the Oracle side.
- Keep the remote statement selective. For set-returning cases, add row limits or predicates remotely rather than fetching all rows and filtering locally.
- Be aware that `oracle_call` and `oracle_exec` return `text`. Converting large results to PostgreSQL text can increase memory use.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide

### Common Errors and Resolutions
| Symptom | Likely Cause | Resolution |
|---|---|---|
| Invalid function name | `oracle_call` received a quoted, overloaded, or unsupported function name. | Use `oracle_exec` with an explicit PL/SQL block. |
| Too many or too few name segments | Function name has fewer than one or more than three segments. | Simplify the name or use `oracle_exec`. |
| Segment too long | Oracle identifier length limit exceeded. | Shorten the schema/package/function name or use `oracle_exec`. |
| Bind variable count mismatch | Number of placeholders does not match variadic arguments. | Adjust the PL/SQL block or argument list. |
| Block does not assign `:p0` | `oracle_exec` requires `:p0`. | Assign the result to `:p0` or use `oracle_execute` for blocks with no result. |
| Named placeholder rejected | Placeholders like `:name` are not supported. | Use positional placeholders `:p1`, `:p2`, ... |
| Date parameter fails | NLS date format does not match the literal. | Format dates explicitly, for example with a date-format function. |
| NULL result | Remote function or block returned SQL `NULL`. | Treat the returned text as NULL in PostgreSQL. |
| Embedded NUL byte | Returned value contains a NUL character. | Convert or filter the value on the Oracle side. |
| Cursor exhaustion | Long-running transactions left remote statements open. | Ensure proper cleanup and avoid unnecessarily long transactions. |

**Section sources**
- [oracle_fdw.c:1164-1288](file://oracle_fdw.c#L1164-L1288)
- [oracle_fdw.c:1288-1520](file://oracle_fdw.c#L1288-L1520)
- [README.oracle_fdw:298-301](file://README.oracle_fdw#L298-L301)
- [expected/oracle_fdw.out:1375-1463](file://expected/oracle_fdw.out#L1375-L1463)

### Migration Checklist for Database Link Calls
1. Identify every `pkg.func@dblink(...)` call.
2. Replace it with `oracle_call('foreign_server', 'pkg.func', ...)`.
3. For procedures with OUT parameters, replace the call with `oracle_exec('foreign_server', 'BEGIN pkg.proc(:p1, :p0); END;', ...)`.
4. For overloaded functions or quoted identifiers, use `oracle_exec` with an explicit block.
5. For functions that modify data, prefer `oracle_call` or `oracle_exec` over plain `SELECT` statements.
6. Add explicit date formatting when passing DATE values.
7. Handle NULL results explicitly in PostgreSQL.
8. Review transaction boundaries, especially around DDL and implicit commits.
9. Audit privileges: the functions are revoked from `PUBLIC`; grant `EXECUTE` to roles that need them.

**Section sources**
- [README.oracle_fdw:12-18](file://README.oracle_fdw#L12-L18)
- [README.oracle_fdw:204-214](file://README.oracle_fdw#L204-L214)
- [README.oracle_fdw:250-271](file://README.oracle_fdw#L250-L271)
- [doc/usage-examples.md:1-50](file://doc/usage-examples.md#L1-L50)

## Conclusion
`oracle_call` and `oracle_exec` provide a controlled migration path from Oracle database link calls and remote PL/SQL execution to PostgreSQL. `oracle_call` is the safer, simpler choice for straightforward remote function calls, while `oracle_exec` is the general-purpose tool for procedures with OUT parameters, overloaded or quoted names, and arbitrary PL/SQL blocks. Both functions share the same core execution model: validate inputs, connect to the remote Oracle server, prepare and execute a bound statement, capture the result through a reserved output bind variable, and clean up resources carefully to avoid cursor leaks.

For robust migrations, combine these functions with careful parameter formatting, explicit exception handling, conservative transaction design, and attention to performance and privilege boundaries.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### API Summary Table
| Function | Purpose | Return Type | Key Constraint |
|---|---|---|---|
| `oracle_call(server_name, func_name, VARIADIC args...)` | Call a remote Oracle function that may modify data. | `text` | Function name must be 1–3 unquoted identifier segments. |
| `oracle_exec(server_name, block, VARIADIC args...)` | Execute an anonymous PL/SQL block and capture its result. | `text` | Block must assign result to `:p0`; input parameters use `:p1`, `:p2`, ... |

**Section sources**
- [README.oracle_fdw:195-202](file://README.oracle_fdw#L195-L202)
- [README.oracle_fdw:399-451](file://README.oracle_fdw#L399-L451)