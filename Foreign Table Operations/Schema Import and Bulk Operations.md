# Schema Import and Bulk Operations

<cite>
**Referenced Files in This Document**   
- [oracle_fdw.c](file://oracle_fdw.c)
- [README.oracle_fdw](file://README.oracle_fdw)
- [sql/oracle_import.sql](file://sql/oracle_import.sql)
- [expected/oracle_import.out](file://expected/oracle_import.out)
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
This document explains the schema import functionality used by oracle_fdw to bulk generate PostgreSQL foreign table definitions from existing Oracle schemas. The implementation is driven by PostgreSQL’s `IMPORT FOREIGN SCHEMA` mechanism, which oracle_fdw implements through its FDW interface. There is no standalone user-facing function named `oracle_import()`; instead, schema imports are performed with `IMPORT FOREIGN SCHEMA`, which internally calls oracle_fdw’s import routine.

The key capabilities include:
- Importing all tables, views, and materialized views from an Oracle schema into a PostgreSQL schema.
- Filtering imported objects with `LIMIT TO`.
- Excluding specific object types using skip options.
- Customizing case folding and collation for generated names.
- Propagating table-level options such as `readonly`, `max_long`, `sample_percent`, `prefetch`, `lob_prefetch`, `nchar`, and `set_timezone`.
- Generating one `CREATE FOREIGN TABLE` statement per Oracle table or view.

## Project Structure
The repository contains:
- Implementation code for the foreign data wrapper.
- Documentation describing `IMPORT FOREIGN SCHEMA` behavior and options.
- A regression test script demonstrating schema import usage.
- Expected output capturing the generated SQL and resulting catalog information.

```mermaid
graph TB
    PG["PostgreSQL Server"]
    IFDS["IMPORT FOREIGN SCHEMA"]
    FDW["oracle_fdw C Extension"]
    ORA["Oracle Database"]
    TEST["Regression Test Script"]
    EXPECTED["Expected Output"]

    PG --> IFDS
    IFDS --> FDW
    FDW --> ORA
    TEST --> PG
    TEST --> EXPECTED
```

**Diagram sources**
- [oracle_fdw.c:2860-3293](file://oracle_fdw.c#L2860-L3293)
- [sql/oracle_import.sql:1-40](file://sql/oracle_import.sql#L1-L40)
- [expected/oracle_import.out:1-76](file://expected/oracle_import.out#L1-L76)

**Section sources**
- [oracle_fdw.c:2860-3293](file://oracle_fdw.c#L2860-L3293)
- [README.oracle_fdw:940-1030](file://README.oracle_fdw#L940-L1030)
- [sql/oracle_import.sql:1-40](file://sql/oracle_import.sql#L1-L40)
- [expected/oracle_import.out:1-76](file://expected/oracle_import.out#L1-L76)

## Core Components
The schema import pipeline consists of:
- `IMPORT FOREIGN SCHEMA`: PostgreSQL command that asks the FDW to describe remote schema objects and return SQL statements.
- `oracleImportForeignSchema`: The FDW entry point that parses import options, connects to Oracle, fetches column metadata, maps Oracle types to PostgreSQL types, applies naming transformations, and emits `CREATE FOREIGN TABLE` statements.
- `oracleGetImportColumn`: Helper that iterates over Oracle system catalogs to return the next table/column definition during import.
- Regression test script and expected output showing how import options affect generated foreign tables.

Key behaviors implemented in the code:
- Options parsing for `case`, `collation`, `dblink`, `readonly`, `skip_tables`, `skip_views`, `skip_matviews`, `max_long`, `sample_percent`, `prefetch`, `lob_prefetch`, and `set_timezone`.
- Case folding logic controlled by `case` and `collation`.
- Generation of one `CREATE FOREIGN TABLE` per Oracle table/view.
- Primary key columns marked with `OPTIONS (key 'true')`.
- Not-null columns preserved when reported non-nullable.
- Unknown or unsupported Oracle types mapped to `text`.

**Section sources**
- [oracle_fdw.c:2860-3293](file://oracle_fdw.c#L2860-L3293)
- [README.oracle_fdw:940-1030](file://README.oracle_fdw#L940-L1030)

## Architecture Overview
The following diagram shows how `IMPORT FOREIGN SCHEMA` interacts with oracle_fdw and Oracle to produce DDL.

```mermaid
sequenceDiagram
    participant Client as "Client"
    participant PG as "PostgreSQL"
    participant IFD as "IMPORT FOREIGN SCHEMA"
    participant FDW as "oracleImportForeignSchema"
    participant OCI as "oracleGetImportColumn"
    participant ORA as "Oracle System Catalogs"

    Client->>PG: IMPORT FOREIGN SCHEMA "SCOTT" ...
    PG->>IFD: Parse command and options
    IFD->>FDW: Call oracleImportForeignSchema()
    FDW->>FDW: Parse options<br/>case, collation, dblink,<br/>skip_* and propagation options
    FDW->>OCI: Connect and iterate columns
    OCI->>ORA: Query ALL_TAB_COLUMNS and related metadata
    ORA-->>OCI: Column definitions
    OCI-->>FDW: Next table/column row
    FDW->>FDW: Map Oracle type to PostgreSQL type
    FDW->>FDW: Apply case folding and collation
    FDW-->>IFD: List of CREATE FOREIGN TABLE statements
    IFD-->>Client: Execute DDL and create foreign tables
```

**Diagram sources**
- [oracle_fdw.c:2860-3293](file://oracle_fdw.c#L2860-L3293)
- [oracle_fdw.c:3702-4007](file://oracle_fdw.c#L3702-L4007)

## Detailed Component Analysis

### IMPORT FOREIGN SCHEMA and oracleImportForeignSchema
`IMPORT FOREIGN SCHEMA` is the user-facing mechanism for importing an Oracle schema. It does not use a function called `oracle_import()`. Instead, it invokes the FDW’s `ImportForeignSchema` callback, which oracle_fdw implements as `oracleImportForeignSchema`.

Important aspects:
- The remote schema name must match Oracle exactly and usually be uppercase. Because PostgreSQL lowercases unquoted identifiers before processing, the Oracle schema name should be quoted, for example `"SCOTT"`.
- The server name comes from the foreign server configured for oracle_fdw.
- The target PostgreSQL schema is specified with `INTO`.
- The FDW returns a list of `CREATE FOREIGN TABLE` statements rather than executing them directly.

```mermaid
flowchart TD
    Start(["IMPORT FOREIGN SCHEMA"]) --> Parse["Parse stmt:<br/>remote_schema, INTO, LIMIT TO/EXCEPT, OPTIONS"]
    Parse --> ValidateOptions["Validate import options:<br/>case, collation, dblink,<br/>skip_* and propagation options"]
    ValidateOptions --> Connect["Connect to Oracle"]
    Connect --> Iterate["Iterate columns via oracleGetImportColumn"]
    Iterate --> TypeMap["Map Oracle type to PostgreSQL type"]
    TypeMap --> NameFold["Apply case folding and collation"]
    NameFold --> EmitDDL["Emit CREATE FOREIGN TABLE per table/view"]
    EmitDDL --> Done(["Return DDL list"])
```

**Diagram sources**
- [oracle_fdw.c:2860-3293](file://oracle_fdw.c#L2860-L3293)

**Section sources**
- [README.oracle_fdw:940-1030](file://README.oracle_fdw#L940-L1030)
- [oracle_fdw.c:2860-3293](file://oracle_fdw.c#L2860-L3293)

### Supported Import Options
The import options control both filtering and generated table behavior.

| Option | Meaning | Valid Values / Behavior | Notes |
|---|---|---|---|
| `case` | Controls case folding for table and column names | `keep`, `lower`, `smart` | `smart` translates only fully uppercase Oracle names; `lower` forces lowercase; `keep` preserves Oracle names. |
| `collation` | Collation used for case folding | A collation name in `pg_catalog`; default uses database default collation | Only collations in `pg_catalog` are supported. |
| `dblink` | Oracle database link used for access | Unquoted Oracle database link name | Double quotes in the value are rejected. |
| `readonly` | Marks imported tables as read-only | Boolean-like option | Sets `readonly 'true'` on each generated foreign table. |
| `skip_tables` | Skip importing base tables | Boolean-like option | Default is false. |
| `skip_views` | Skip importing views | Boolean-like option | Default is false. |
| `skip_matviews` | Skip importing materialized views | Boolean-like option | Default is false. |
| `max_long` | Propagated to imported tables | Integer between 1 and 1073741823 | Used for handling Oracle `LONG` columns. |
| `sample_percent` | Propagated to imported tables | Number between 0.000001 and 100 | Controls sampling behavior for large tables. |
| `prefetch` | Propagated to imported tables | Integer between 0 and maximum prefetch constant | Controls row prefetch behavior. |
| `lob_prefetch` | Propagated to imported tables | Integer between 0 and 536870912 | Controls LOB prefetch behavior. |
| `nchar` | Propagated to imported tables | Boolean-like option | Enables NCHAR handling for imported tables. |
| `set_timezone` | Propagated to imported tables | Boolean-like option | Enables time zone handling for imported tables. |

These options are parsed inside `oracleImportForeignSchema`. Invalid values raise errors with hints about valid ranges or values.

**Section sources**
- [oracle_fdw.c:2916-3053](file://oracle_fdw.c#L2916-L3053)
- [README.oracle_fdw:940-1030](file://README.oracle_fdw#L940-L1030)

### Filtering Objects with LIMIT TO and EXCEPT
`LIMIT TO` lets you import only specific objects. The implementation converts the listed names to uppercase using the selected collation and passes them into the remote query as an `IN (...)` filter. This optimization avoids fetching unnecessary rows from Oracle.

Behavioral notes:
- Object names in `LIMIT TO` should match the names after case folding.
- When `LIMIT TO` is used, the generated remote query includes the filtered list.
- If the remote schema does not exist, the import fails with a schema-not-found error.

```mermaid
flowchart TD
    Start(["LIMIT TO clause"]) --> Normalize["Normalize names to uppercase<br/>using collation"]
    Normalize --> BuildList["Build quoted upper-case name list"]
    BuildList --> RemoteQuery["Append IN filter to remote query"]
    RemoteQuery --> Fetch["Fetch only matching columns"]
    Fetch --> Emit["Generate DDL for matched tables/views"]
```

**Diagram sources**
- [oracle_fdw.c:3055-3085](file://oracle_fdw.c#L3055-L3085)
- [oracle_fdw.c:3838-3844](file://oracle_fdw.c#L3838-L3844)

**Section sources**
- [oracle_fdw.c:3055-3085](file://oracle_fdw.c#L3055-L3085)
- [sql/oracle_import.sql:1-40](file://sql/oracle_import.sql#L1-L40)
- [expected/oracle_import.out:1-76](file://expected/oracle_import.out#L1-L76)

### Naming Transformations and Case Folding
Case folding determines how Oracle names become PostgreSQL names:
- `keep`: preserve Oracle names.
- `lower`: convert names to lowercase.
- `smart`: convert only fully uppercase Oracle names.

Collation affects the comparison and conversion used by `lower` and `smart`. The default collation is the database default unless explicitly overridden.

Example patterns visible in the regression tests:
- Using `case 'lower'` makes generated table and column names lowercase.
- Using `collation 'C'` provides deterministic ASCII-style case handling.

**Section sources**
- [oracle_fdw.c:2916-2964](file://oracle_fdw.c#L2916-L2964)
- [sql/oracle_import.sql:1-40](file://sql/oracle_import.sql#L1-L40)
- [README.oracle_fdw:940-1030](file://README.oracle_fdw#L940-L1030)

### Oracle-to-PostgreSQL Type Mapping
During import, each Oracle column type is mapped to a PostgreSQL type:

| Oracle Type Family | PostgreSQL Mapping |
|---|---|
| `CHAR`, `NCHAR` | `character(n)` |
| `VARCHAR2`, `NVARCHAR2` | `character varying(n)` |
| `CLOB`, `NCLOB`, `LONG` | `text` |
| `NUMBER` | `numeric`, `smallint`, `integer`, `bigint`, or `numeric(p,s)` depending on precision and scale |
| `FLOAT` | `float(p)` or `numeric` for very high precision |
| `BINARY_FLOAT` | `real` |
| `BINARY_DOUBLE` | `double precision` |
| `RAW`, `BLOB`, `BFILE`, `LONGRAW` | `bytea` |
| `DATE` | `timestamp(0) without time zone` |
| `TIMESTAMP` | `timestamp(s) without time zone` |
| `TIMESTAMPTZ`, `TIMESTAMPLTZ` | `timestamp(s) with time zone` |
| `INTERVAL DAY TO SECOND` | `interval(s)` |
| `INTERVAL YEAR TO MONTH` | `interval(0)` |
| `XMLTYPE` | `xml` |
| `GEOMETRY` | `geometry` if PostGIS is available; otherwise falls back to `text` |
| Unknown or unsupported types | `text` with a debug message |

Primary key columns are annotated with `OPTIONS (key 'true')`. Non-nullable columns are declared `NOT NULL`.

**Section sources**
- [oracle_fdw.c:3191-3265](file://oracle_fdw.c#L3191-L3265)
- [expected/oracle_import.out:43-76](file://expected/oracle_import.out#L43-L76)

### Generated DDL Format
For each Oracle table or view, the importer emits one `CREATE FOREIGN TABLE` statement. The statement includes:
- Quoted PostgreSQL table name after case folding.
- Column definitions with mapped PostgreSQL types.
- Primary key annotations.
- Nullability constraints.
- Table-level options propagated from import options:
  - `schema`
  - `table`
  - Optional `dblink`
  - Optional `readonly`
  - Optional `max_long`
  - Optional `sample_percent`
  - Optional `prefetch`
  - Optional `lob_prefetch`
  - Optional `set_timezone`

```mermaid
flowchart TD
    Row["Next Oracle column row"] --> NewTable{"New table or view?"}
    NewTable -->|Yes| StartDDL["Start CREATE FOREIGN TABLE"]
    NewTable -->|No| AppendCol["Append column definition"]
    StartDDL --> AddType["Add mapped PostgreSQL type"]
    AddType --> KeyFlag{"Is primary key?"}
    KeyFlag -->|Yes| AddKey["Add OPTIONS (key 'true')"]
    KeyFlag -->|No| NullableCheck{"Nullable?"}
    AddKey --> NullableCheck
    NullableCheck -->|No| AddNotNull["Add NOT NULL"]
    NullableCheck -->|Yes| NextRow["Next row"]
    AddNotNull --> NextRow
    AppendCol --> NextRow
    NextRow --> EndDDL{"End of table?"}
    EndDDL -->|Yes| FinishDDL["Finish OPTIONS block"]
    FinishDDL --> Return["Return DDL"]
```

**Diagram sources**
- [oracle_fdw.c:3085-3293](file://oracle_fdw.c#L3085-L3293)

**Section sources**
- [oracle_fdw.c:3085-3293](file://oracle_fdw.c#L3085-L3293)

### Regression Test Evidence
The regression script demonstrates two import operations against the same Oracle schema:
1. Import only specific objects using `LIMIT TO`, while skipping views.
2. Import only a view by skipping tables and materialized views.

The expected output confirms:
- Foreign tables are created under the target PostgreSQL schema.
- The `ftoptions` include `schema` and `table`, plus optional additional options.
- Column definitions reflect Oracle source types mapped to PostgreSQL types.
- Primary key columns carry `key=true` options.

**Section sources**
- [sql/oracle_import.sql:1-40](file://sql/oracle_import.sql#L1-L40)
- [expected/oracle_import.out:1-76](file://expected/oracle_import.out#L1-L76)

## Dependency Analysis
The schema import flow depends on several layers:

```mermaid
graph LR
    Client["Client Session"] --> PGSQL["PostgreSQL Parser"]
    PGSQL --> IFSC["IMPORT FOREIGN SCHEMA"]
    IFSC --> ORACLE_FDW["oracle_fdw C Extension"]
    ORACLE_FDW --> SESSION["oracleGetSession"]
    ORACLE_FDW --> IMPORT_COL["oracleGetImportColumn"]
    IMPORT_COL --> ORACLE_SYS["Oracle System Catalogs"]
    ORACLE_FDW --> POSTGRES_CATALOG["PostgreSQL Catalog"]
```

- `IMPORT FOREIGN SCHEMA` is provided by PostgreSQL and delegates to the FDW.
- `oracleImportForeignSchema` reads server, user mapping, and FDW options.
- `oracleGetSession` establishes an Oracle session.
- `oracleGetImportColumn` queries Oracle system catalogs.
- The final DDL is inserted into PostgreSQL catalogs by PostgreSQL itself after execution.

**Diagram sources**
- [oracle_fdw.c:2860-3293](file://oracle_fdw.c#L2860-L3293)
- [oracle_fdw.c:3702-4007](file://oracle_fdw.c#L3702-L4007)

**Section sources**
- [oracle_fdw.c:2860-3293](file://oracle_fdw.c#L2860-L3293)
- [oracle_fdw.c:3702-4007](file://oracle_fdw.c#L3702-L4007)

## Performance Considerations
When importing large Oracle schemas:
- Use `LIMIT TO` to restrict the set of objects. The implementation builds an `IN` filter from the requested names, reducing remote work.
- Tune propagation options for imported tables:
  - `prefetch` can reduce round trips when reading data.
  - `lob_prefetch` can improve LOB handling performance.
  - `sample_percent` can reduce sampling overhead for very large tables.
  - `max_long` controls how `LONG` columns are handled safely.
- Be aware that unknown or unsupported Oracle types fall back to `text`, which may hide type-specific optimizations.
- Avoid importing unnecessary object types by enabling `skip_tables`, `skip_views`, or `skip_matviews` as appropriate.
- After importing, consider running statistics operations on foreign tables where needed, since foreign tables do not store local statistics in the same way as regular tables.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide

### Common Issues

#### Unsupported or Unknown Oracle Types
If Oracle reports a column type that oracle_fdw cannot map, the column is emitted as `text`. This prevents import failure but may lose precision or semantics.

Mitigation:
- Inspect the generated DDL and adjust column types manually after import.
- For complex or custom types, cast or transform data at query time.
- Enable debugging logs to identify untranslatable types.

**Section sources**
- [oracle_fdw.c:3262-3265](file://oracle_fdw.c#L3262-L3265)

#### Missing Remote Schema
If the Oracle schema does not exist, the import raises a schema-not-found error. This often happens when the schema name is folded unexpectedly.

Mitigation:
- Quote the Oracle schema name exactly as it exists in Oracle, typically uppercase, for example `"SCOTT"`.
- Ensure the foreign server and user mapping are correctly configured.

**Section sources**
- [oracle_fdw.c:3124-3130](file://oracle_fdw.c#L3124-L3130)
- [README.oracle_fdw:940-1030](file://README.oracle_fdw#L940-L1030)

#### Invalid Import Options
Invalid values for `case`, `collation`, `dblink`, `max_long`, `sample_percent`, `prefetch`, or `lob_prefetch` cause errors.

Mitigation:
- Use `keep`, `lower`, or `smart` for `case`.
- Use a valid `pg_catalog` collation name for `collation`.
- Do not include double quotes in `dblink`.
- Respect documented numeric ranges for size and percentage options.

**Section sources**
- [oracle_fdw.c:2916-3053](file://oracle_fdw.c#L2916-L3053)

#### Circular Dependencies
Schema import generates DDL for individual tables and views; it does not resolve or enforce foreign-key dependencies across tables. Circular references among foreign tables are therefore a PostgreSQL constraint-resolution concern, not an oracle_fdw import-time resolution problem.

Mitigation:
- Create foreign tables first, then add constraints separately if required.
- Restructure application logic so circular dependencies are avoided.

[No sources needed since this section explains conceptual behavior]

#### Performance Problems During Large Imports
Large schemas can be slow due to many remote metadata queries and heavy type mapping.

Mitigation:
- Use `LIMIT TO` to import only needed tables.
- Disable unwanted object types with `skip_*` options.
- Tune `prefetch`, `lob_prefetch`, and `sample_percent` for your workload.
- Review generated DDL and avoid importing unnecessary LOB or text columns.

**Section sources**
- [oracle_fdw.c:3055-3085](file://oracle_fdw.c#L3055-L3085)
- [oracle_fdw.c:3702-4007](file://oracle_fdw.c#L3702-L4007)

### Validation Strategies
After importing:
- Verify created foreign tables in the target PostgreSQL schema.
- Check `ftoptions` to confirm schema, table, and propagated options.
- Inspect column definitions and types.
- Confirm primary key annotations.
- Run sample queries against the foreign tables to validate connectivity and data visibility.

The regression test output demonstrates how to inspect created foreign tables and their columns.

**Section sources**
- [expected/oracle_import.out:12-42](file://expected/oracle_import.out#L12-L42)
- [expected/oracle_import.out:43-76](file://expected/oracle_import.out#L43-L76)

## Step-by-Step Workflows

### Workflow 1: Import Specific Tables and Views
1. Configure a foreign server named `oracle` pointing to your Oracle instance.
2. Create a user mapping for the current PostgreSQL role.
3. Create a target PostgreSQL schema, for example `import`.
4. Run `IMPORT FOREIGN SCHEMA "SCOTT"` with:
   - `LIMIT TO` listing the exact Oracle objects you want.
   - `OPTIONS (case 'lower', collation 'C', skip_views 'true')` to control naming and filtering.
5. Verify created foreign tables and column definitions.

**Section sources**
- [sql/oracle_import.sql:1-40](file://sql/oracle_import.sql#L1-L40)
- [expected/oracle_import.out:1-42](file://expected/oracle_import.out#L1-L42)

### Workflow 2: Import Only Views
1. Repeat the setup from Workflow 1.
2. Use `IMPORT FOREIGN SCHEMA "SCOTT"` with:
   - `LIMIT TO` including the desired view names.
   - `OPTIONS (case 'lower', skip_tables 'true', skip_matviews 'true')`.
3. Confirm that only the intended view was imported.

**Section sources**
- [sql/oracle_import.sql:23-40](file://sql/oracle_import.sql#L23-L40)
- [expected/oracle_import.out:23-42](file://expected/oracle_import.out#L23-L42)

### Workflow 3: Customize Generated DDL
1. Choose `case` and `collation` to control naming.
2. Set `readonly` if the imported tables should be read-only.
3. Propagate performance-related options such as `prefetch`, `lob_prefetch`, `sample_percent`, and `max_long`.
4. Use `dblink` if you need to access Oracle through a specific database link.
5. Generate DDL and review it before execution.

**Section sources**
- [oracle_fdw.c:2916-3053](file://oracle_fdw.c#L2916-L3053)
- [oracle_fdw.c:3085-3293](file://oracle_fdw.c#L3085-L3293)

### Workflow 4: Migrate an Existing Oracle Schema to PostgreSQL Foreign Tables
1. Assess the Oracle schema and decide which objects to import.
2. Prepare connection details and configure the foreign server and user mapping.
3. Decide naming conventions with `case` and `collation`.
4. Filter objects with `LIMIT TO` and disable unwanted types with `skip_*`.
5. Tune propagation options for performance.
6. Import the schema and validate the generated foreign tables.
7. Address any unsupported types by adjusting DDL or application queries.
8. Monitor performance and adjust prefetch and sampling options as needed.

[No sources needed since this section summarizes previously documented steps]

## Conclusion
The oracle_fdw schema import feature is implemented through PostgreSQL’s `IMPORT FOREIGN SCHEMA` interface, not a separate `oracle_import()` function. It provides a robust pipeline for generating PostgreSQL foreign table definitions from Oracle schemas, with strong support for filtering, naming customization, type mapping, and option propagation. For large or complex migrations, combine `LIMIT TO`, skip options, careful case and collation choices, and tuned propagation options to achieve predictable, maintainable results. When encountering unsupported types or missing schemas, follow the troubleshooting guidance to diagnose and correct issues before relying on the generated foreign tables.

[No sources needed since this section summarizes without analyzing specific files]