# oracle_exec() Function

<cite>
**Referenced Files in This Document**
- [README.oracle_fdw](file://README.oracle_fdw)
- [doc/usage-examples.md](file://doc/usage-examples.md)
- [REVIEW_feature-oracle-query.md](file://REVIEW_feature-oracle-query.md)
- [oracle_fdw--1.2--1.3.sql](file://oracle_fdw--1.2--1.3.sql)
- [oracle_fdw--1.3.sql](file://oracle_fdw--1.3.sql)
- [oracle_fdw.c](file://oracle_fdw.c)
- [oracle_utils.c](file://oracle_utils.c)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Function Signature and Purpose](#function-signature-and-purpose)
3. [Constructing Valid PL/SQL Blocks](#constructing-valid-plsql-blocks)
4. [Parameter Binding Mechanism](#parameter-binding-mechanism)
5. [Exception Handling and Error Propagation](#exception-handling-and-error-propagation)
6. [Transaction Semantics](#transaction-semantics)
7. [Usage Examples](#usage-examples)
8. [Best Practices for PL/SQL Code Organization](#best-practices-for-plsql-code-organization)
9. [Security Considerations](#security-considerations)
10. [Debugging Strategies](#debugging-strategies)
11. [Limitations and Known Constraints](#limitations-and-known-constraints)
12. [Conclusion](#conclusion)

## Introduction

`oracle_exec()` is an Oracle Foreign Data Wrapper function that executes anonymous PL/SQL blocks on a remote Oracle server from PostgreSQL. It is designed to cover scenarios that cannot be expressed through ordinary SQL queries, including:

- Calling remote procedures with `OUT` parameters.
- Executing functions that perform DML inside PL/SQL.
- Returning scalar results from remote PL/SQL code.
- Running multi-statement PL/SQL blocks where the result is assigned to a dedicated bind variable.

The function is part of the forked `feature/oracle-query` branch of oracle_fdw, which adds dynamic SQL execution and PL/SQL invocation capabilities on top of the upstream foreign table implementation.

**Section sources**
- [README.oracle_fdw:1-60](file://README.oracle_fdw#L1-L60)
- [REVIEW_feature-oracle-query.md:1-40](file://REVIEW_feature-oracle-query.md#L1-L40)

## Function Signature and Purpose

The documented public signature is:

| Property | Value |
|---|---|
| Function name | `oracle_exec` |
| Server argument | `server name` |
| Block argument | `block text` |
| Variadic arguments | `VARIADIC args text[] DEFAULT NULL` |
| Return type | `text` |

The function returns the value assigned to the output bind variable `:p0`. The input arguments are bound to placeholders `:p1`, `:p2`, and so on.

```mermaid
flowchart TD
    Start["PostgreSQL calls oracle_exec(server, block, VARIADIC args)"] --> Validate["Validate PL/SQL block and bind variables"]
    Validate --> BindArgs["Bind :p1, :p2, ... from args[]"]
    BindArgs --> Prepare["Prepare anonymous PL/SQL block on Oracle"]
    Prepare --> Execute["Execute block; assign result to :p0"]
    Execute --> Fetch["Fetch :p0 as VARCHAR2 text"]
    Fetch --> Return["Return text to PostgreSQL"]
    Execute --> Error{"Oracle error?"}
    Error -->|Yes| RaiseError["Raise PostgreSQL error with Oracle diagnostics"]
    RaiseError --> End(["Exit"])
    Return --> End
```

**Diagram sources**
- [oracle_fdw.c:1289-1321](file://oracle_fdw.c#L1289-L1321)
- [oracle_utils.c:2457-2599](file://oracle_utils.c#L2457-L2599)

**Section sources**
- [oracle_fdw--1.2--1.3.sql:25-31](file://oracle_fdw--1.2--1.3.sql#L25-L31)
- [oracle_fdw--1.3.sql:60-66](file://oracle_fdw--1.3.sql#L60-L66)
- [oracle_fdw.c:1289-1321](file://oracle_fdw.c#L1289-L1321)

## Constructing Valid PL/SQL Blocks

A valid block must follow these rules:

1. It must be an anonymous PL/SQL block accepted by Oracle.
2. It must assign its return value to the bind variable `:p0`.
3. Input arguments must be referenced as positional placeholders `:p1`, `:p2`, ..., `:pN`.
4. Named placeholders such as `:name` are rejected.
5. Placeholders must be consecutive starting at `:p1`.
6. If no result is needed, use `oracle_execute()` instead; `oracle_exec()` requires `:p0` to be assigned.

Examples of acceptable block shapes include:

- Calling a procedure with an `IN OUT` or `OUT` parameter and assigning it to `:p0`.
- Assigning the result of a remote function to `:p0`.
- Performing multiple statements before assigning the final result to `:p0`.

The extension enforces this contract during parsing. If `:p0` is missing, not assigned, or if placeholders are non-consecutive, PostgreSQL raises an error before the block reaches Oracle.

```mermaid
flowchart TD
    Start["Receive PL/SQL block"] --> CheckP0["Check whether :p0 is present and assigned"]
    CheckP0 --> P0Valid{"Is :p0 assigned?"}
    P0Valid -->|No| RejectMissing["Reject: block does not assign :p0"]
    P0Valid -->|Yes| CheckPositional["Validate placeholders are positional"]
    CheckPositional --> PositionalOK{"Only :p1..:pN?"}
    PositionalOK -->|No| RejectNamed["Reject named placeholder"]
    PositionalOK -->|Yes| CheckConsecutive["Check placeholders are consecutive"]
    CheckConsecutive --> ConsecutiveOK{"Consecutive from :p1?"}
    ConsecutiveOK -->|No| RejectGap["Reject gap or duplicate"]
    ConsecutiveOK -->|Yes| Accept["Accept block for execution"]
```

**Diagram sources**
- [oracle_utils.c:2658-2891](file://oracle_utils.c#L2658-L2891)

**Section sources**
- [doc/usage-examples.md:186-210](file://doc/usage-examples.md#L186-L210)
- [oracle_fdw.c:1289-1321](file://oracle_fdw.c#L1289-L1321)
- [oracle_utils.c:2658-2891](file://oracle_utils.c#L2658-L2891)

## Parameter Binding Mechanism

### Bind Variable Layout

| Placeholder | Direction | Meaning |
|---|---|---|
| `:p0` | Output | Assigned by the PL/SQL block; returned as `text` |
| `:p1` | Input | First variadic argument |
| `:p2` | Input | Second variadic argument |
| `:pN` | Input | N-th variadic argument |

Input arguments are passed as strings. Oracle interprets them according to the expected parameter types of the called PL/SQL routine. A `NULL` element in `args[]` binds SQL `NULL`.

### Validation Rules

The implementation performs several checks:

- It counts placeholders reported by Oracle.
- It compares that count with the number of supplied arguments.
- It verifies that placeholders are positional.
- It verifies that placeholders are consecutive.
- It verifies that `:p0` is present and assigned.
- It rejects named placeholders.

If any check fails, PostgreSQL raises an error with a diagnostic message indicating whether the problem is a missing assignment, a non-consecutive placeholder sequence, or a mismatch between the supplied argument count and the number of bind variables found in the block.

```mermaid
sequenceDiagram
    participant PG as "PostgreSQL"
    participant FDW as "oracle_exec()"
    participant Parser as "Placeholder parser"
    participant OCI as "Oracle OCI layer"

    PG->>FDW: Call with server, block, args[]
    FDW->>Parser: Parse placeholders in block
    Parser-->>FDW: Count and positions of :p0..:pN
    FDW->>FDW: Validate :p0 assignment
    FDW->>FDW: Validate consecutive placeholders
    FDW->>OCI: Bind :p1..:pN from args[]
    OCI-->>FDW: Prepared statement metadata
    FDW->>OCI: Execute PL/SQL block
    OCI-->>FDW: :p0 result buffer
    FDW-->>PG: Return :p0 as text
```

**Diagram sources**
- [oracle_fdw.c:1289-1321](file://oracle_fdw.c#L1289-L1321)
- [oracle_utils.c:2457-2599](file://oracle_utils.c#L2457-L2599)
- [oracle_utils.c:2658-2891](file://oracle_utils.c#L2658-L2891)

**Section sources**
- [doc/usage-examples.md:186-210](file://doc/usage-examples.md#L186-L210)
- [oracle_fdw.c:1289-1321](file://oracle_fdw.c#L1289-L1321)
- [oracle_utils.c:2457-2599](file://oracle_utils.c#L2457-L2599)
- [oracle_utils.c:2658-2891](file://oracle_utils.c#L2658-L2891)

## Exception Handling and Error Propagation

Errors can occur at two levels:

1. **Local validation errors:** Missing `:p0`, named placeholders, non-consecutive placeholders, or argument-count mismatches. These are detected by the extension before executing the block.
2. **Remote Oracle errors:** Any PL/SQL exception, compilation error, runtime error, or OCI-level failure.

When Oracle raises an error, the extension reports it as a PostgreSQL error. Oracle-specific details such as ORA codes are included in the error message, making debugging easier.

For business logic exceptions inside PL/SQL, you have two options:

- Let the exception propagate out of the block. In that case, `oracle_exec()` raises a PostgreSQL error containing the Oracle error information.
- Handle the exception inside the PL/SQL block and assign an error indicator or error message to `:p0`. This turns a hard failure into a returned value that PostgreSQL can inspect.

```mermaid
flowchart TD
    Start["Execute PL/SQL block"] --> Success{"Block succeeds?"}
    Success -->|Yes| ReadP0["Read :p0"]
    ReadP0 --> Return["Return text"]
    Success -->|No| HandlePLSQL{"PL/SQL EXCEPTION handled?"}
    HandlePLSQL -->|Yes| ReadP0
    HandlePLSQL -->|No| Propagate["Propagate Oracle error to PostgreSQL"]
    Propagate --> End(["Exit with error"])
    Return --> End
```

**Diagram sources**
- [oracle_utils.c:2497-2599](file://oracle_utils.c#L2497-L2599)
- [oracle_utils.c:2658-2891](file://oracle_utils.c#L2658-L2891)

**Section sources**
- [oracle_fdw.c:1289-1321](file://oracle_fdw.c#L1289-L1321)
- [oracle_utils.c:2497-2599](file://oracle_utils.c#L2497-L2599)
- [oracle_utils.c:2658-2891](file://oracle_utils.c#L2658-L2891)

## Transaction Semantics

DML executed through `oracle_exec()` participates in the local PostgreSQL transaction. This includes savepoints and subtransactions created by PostgreSQL.

Important implications:

- A successful `oracle_exec()` commit happens only when the local transaction commits.
- A local `ROLLBACK` rolls back DML performed by the remote PL/SQL block.
- A read-only local transaction causes Oracle to reject DML operations.
- Autonomous transactions in Oracle remain independent of the local transaction.
- DDL executed directly through `oracle_execute()` follows Oracle’s own rules and issues an implicit commit; this is different from normal DML behavior.

```mermaid
stateDiagram-v2
    [*] --> LocalStart
    LocalStart --> RemoteCall : "BEGIN; ... oracle_exec(...)"
    RemoteCall --> RemoteDML : "PL/SQL performs INSERT/UPDATE/DELETE"
    RemoteDML --> LocalCommit : "COMMIT"
    RemoteDML --> LocalRollback : "ROLLBACK"
    LocalCommit --> [*]
    LocalRollback --> [*]
```

**Diagram sources**
- [doc/usage-examples.md:380-410](file://doc/usage-examples.md#L380-L410)

**Section sources**
- [doc/usage-examples.md:186-210](file://doc/usage-examples.md#L186-L210)
- [doc/usage-examples.md:380-410](file://doc/usage-examples.md#L380-L410)
- [REVIEW_feature-oracle-query.md:100-140](file://REVIEW_feature-oracle-query.md#L100-L140)

## Usage Examples

### Calling a Procedure with an OUT Parameter

Create a remote procedure that writes to an `OUT` parameter, then call it through `oracle_exec()`:

1. Create the remote procedure using `oracle_execute()`.
2. Pass the input value as `:p1`.
3. Reference the output value as `:p0`.
4. Cast the returned `text` to the desired PostgreSQL type.

This is the primary scenario where `oracle_exec()` replaces direct `SELECT` calls, because Oracle rejects DML inside functions invoked from plain SQL and does not allow calling procedures through `SELECT`.

**Section sources**
- [doc/usage-examples.md:186-210](file://doc/usage-examples.md#L186-L210)

### Executing Complex Business Logic

Use `oracle_exec()` when the remote operation involves:

- Multiple PL/SQL statements.
- Temporary tables or PL/SQL collections.
- Conditional logic that depends on both inputs and existing remote state.
- Calls to package procedures or functions that modify data.

Organize complex logic in a remote PL/SQL procedure or package and invoke it from a short wrapper block that assigns the final result to `:p0`.

**Section sources**
- [doc/usage-examples.md:186-210](file://doc/usage-examples.md#L186-L210)

### Multi-Statement Block Processing

A valid block may contain:

- Declarations.
- Initialization logic.
- Multiple DML statements.
- Conditional branches.
- Final assignment to `:p0`.

Keep the wrapper block minimal and delegate most logic to remote PL/SQL units. This reduces string construction complexity in PostgreSQL and makes error handling clearer.

**Section sources**
- [oracle_fdw.c:1289-1321](file://oracle_fdw.c#L1289-L1321)
- [oracle_utils.c:2658-2891](file://oracle_utils.c#L2658-L2891)

## Best Practices for PL/SQL Code Organization

1. **Prefer remote PL/SQL routines over long inline blocks.**  
   Store reusable logic in procedures, functions, or packages. Use `oracle_exec()` to invoke them.

2. **Keep the wrapper block small.**  
   The block should primarily bind parameters and assign `:p0`.

3. **Use positional placeholders consistently.**  
   Always use `:p0` for the result and `:p1`, `:p2`, ... for inputs.

4. **Handle expected failures inside PL/SQL when appropriate.**  
   Convert business-rule violations into error messages or status codes stored in `:p0`.

5. **Avoid returning very large results through `:p0`.**  
   The result is limited to 32,767 bytes. For larger outputs, write to a table or return a CLOB and fetch it through `oracle_query()`.

6. **Separate setup and cleanup from business logic.**  
   Use `oracle_execute()` for one-off DDL or schema setup, but prefer PL/SQL for repeatable business operations.

7. **Document the expected types of each bind variable.**  
   Because arguments are passed as strings, explicit casting on the Oracle side improves reliability.

**Section sources**
- [doc/usage-examples.md:186-210](file://doc/usage-examples.md#L186-L210)
- [oracle_utils.c:2563-2599](file://oracle_utils.c#L2563-L2599)

## Security Considerations

### Execution Privileges

`oracle_exec()` executes SQL and PL/SQL with the credentials defined in the user mapping for the selected Oracle foreign server. Therefore:

- Do not grant `EXECUTE` on `oracle_exec()` to untrusted roles.
- Grant execution only to application roles that need it.
- Restrict access to sensitive remote schemas and objects through Oracle privileges.

The extension revokes `ALL` on `oracle_exec()` from `PUBLIC` by default.

### Dynamic SQL Generation

Although `oracle_exec()` binds parameters rather than concatenating values into SQL, the block itself is still sent to Oracle as text. To reduce risk:

- Generate block templates from trusted sources.
- Never concatenate untrusted user input directly into the PL/SQL block text.
- Use bind variables for all dynamic data.
- Validate and sanitize inputs before constructing the block.
- Prefer calling pre-created remote procedures instead of dynamically assembling executable PL/SQL.

```mermaid
flowchart TD
    UserInput["Untrusted input"] --> SafePath["Bind through args[] as :p1..:pN"]
    UserInput --> UnsafePath["Concatenate into block text"]
    SafePath --> Secure["Lower injection risk"]
    UnsafePath --> Risk["High injection risk"]
    Secure --> RemoteExec["oracle_exec()"]
    Risk --> RemoteExec
```

**Diagram sources**
- [doc/usage-examples.md:20-40](file://doc/usage-examples.md#L20-L40)
- [oracle_fdw.c:1289-1321](file://oracle_fdw.c#L1289-L1321)
- [oracle_utils.c:2658-2891](file://oracle_utils.c#L2658-L2891)

**Section sources**
- [doc/usage-examples.md:20-40](file://doc/usage-examples.md#L20-L40)
- [oracle_fdw--1.2--1.3.sql:25-39](file://oracle_fdw--1.2--1.3.sql#L25-L39)
- [oracle_fdw--1.3.sql:60-74](file://oracle_fdw--1.3.sql#L60-L74)

## Debugging Strategies

### Enable Oracle Diagnostics

Use `oracle_diag()` to inspect:

- The oracle_fdw version.
- The PostgreSQL server version.
- The Oracle client version.
- With a server name, the Oracle server version.
- With `NULL` and superuser privileges, relevant Oracle environment variables.

### Inspect Errors

When `oracle_exec()` fails:

1. Check the PostgreSQL error message for the underlying ORA code.
2. Add logging inside the PL/SQL block when possible.
3. Wrap risky operations in `EXCEPTION` handlers and return diagnostic text in `:p0`.
4. Reduce the block to a minimal failing case.
5. Verify that `:p0` is assigned exactly once.
6. Verify that placeholders are consecutive and positional.

### Validate Bind Arguments

Common problems include:

- Passing too few or too many arguments.
- Using named placeholders.
- Assuming automatic type conversion without validating Oracle-side expectations.
- Returning more than 32,767 bytes through `:p0`.

### Connection and Session Diagnostics

Use `oracle_close_connections()` to close cached Oracle connections when necessary. Note that it cannot be called inside a transaction that already modified Oracle data.

**Section sources**
- [doc/usage-examples.md:330-380](file://doc/usage-examples.md#L330-L380)
- [oracle_utils.c:2497-2599](file://oracle_utils.c#L2497-L2599)

## Limitations and Known Constraints

| Constraint | Description |
|---|---|
| Result size limit | `:p0` is returned as a VARCHAR2-like buffer limited to 32,767 bytes |
| Return type | The function always returns `text`; cast to the required type in PostgreSQL |
| Placeholder syntax | Only positional placeholders `:p0`, `:p1`, ... are supported |
| Required assignment | The block must assign a value to `:p0` |
| Argument binding | Arguments are passed as strings and interpreted by Oracle |
| No result path | Use `oracle_execute()` for blocks that do not return a value |
| Large results | Use `oracle_query()` for large row sets or LOBs |
| Subtransaction behavior | Existing connection-path behavior has known caveats around savepoint tracking; consult repository review notes for deeper context |

**Section sources**
- [doc/usage-examples.md:186-210](file://doc/usage-examples.md#L186-L210)
- [oracle_utils.c:2563-2599](file://oracle_utils.c#L2563-L2599)
- [REVIEW_feature-oracle-query.md:100-140](file://REVIEW_feature-oracle-query.md#L100-L140)

## Conclusion

`oracle_exec()` fills the gap between plain SQL execution and full remote PL/SQL invocation. It allows PostgreSQL callers to execute anonymous PL/SQL blocks, call remote procedures with output parameters, and return scalar results through the dedicated `:p0` bind variable.

Its main strengths are:

- Clear separation between input bindings (`:p1..:pN`) and output (`:p0`).
- Strong placeholder validation.
- Participation in the local PostgreSQL transaction.
- Direct propagation of Oracle diagnostics to PostgreSQL.

Its main constraints are:

- Text-based return value limited to 32,767 bytes.
- Requirement that every block assigns `:p0`.
- Need for careful security control because execution uses Oracle user-mapping credentials.

For best results, store reusable logic in remote PL/SQL, keep wrapper blocks minimal, use bind variables for all dynamic data, and handle expected failures explicitly inside PL/SQL.

[No sources needed since this section summarizes without analyzing specific files]