# Column-Level Options

<cite>
**Referenced Files in This Document**   
- [README.oracle_fdw](file://README.oracle_fdw)
- [oracle_fdw.c](file://oracle_fdw.c)
- [oracle_fdw.h](file://oracle_fdw.h)
</cite>

## Table of Contents
1. Introduction
2. Project Structure
3. Core Components
4. Architecture Overview
5. Detailed Component Analysis
6. Dependency Analysis
7. Performance Considerations
8. Troubleshooting Guide
9. Conclusion

## Introduction
This document explains column-level options available for Oracle Foreign Data Wrapper (FDW) foreign tables and how they interact with Oracle data types and the PostgreSQL type system. It covers:

- Type override behavior through explicit PostgreSQL column definitions.
- Numeric precision and scale handling, including decimal control and rounding.
- Date/time formatting and timezone behavior for `DATE`, `TIMESTAMP`, and `INTERVAL` columns.
- Nullability constraints and default value specification at the column level.
- Compression-related behavior for large objects and binary data.
- Validation rules and data transformation during read and write operations.
- Examples and interaction guidance between column options, Oracle types, and PostgreSQL types.

The documentation is based on the repository’s implementation and user-facing documentation.

## Project Structure
The relevant material for column-level options is primarily in:

- User-facing option descriptions in the project README.
- FDW implementation code that parses column options, constructs remote queries, validates conversions, and serializes state.
- Header definitions for internal column metadata and exported import helpers.

```mermaid
graph TB
    README["README.oracle_fdw<br/>User-facing options"] --> IMPL["oracle_fdw.c<br/>Option parsing, query building, conversion"]
    IMPL --> HEADER["oracle_fdw.h<br/>Internal column structures and helpers"]
```

**Diagram sources**
- [README.oracle_fdw:533-887](file://README.oracle_fdw#L533-L887)
- [oracle_fdw.c:186-201](file://oracle_fdw.c#L186-L201)
- [oracle_fdw.c:225-241](file://oracle_fdw.c#L225-L241)
- [oracle_fdw.h:162-188](file://oracle_fdw.h#L162-L188)

**Section sources**
- [README.oracle_fdw:533-887](file://README.oracle_fdw#L533-L887)
- [oracle_fdw.c:186-201](file://oracle_fdw.c#L186-L201)
- [oracle_fdw.c:225-241](file://oracle_fdw.c#L225-L241)
- [oracle_fdw.h:162-188](file://oracle_fdw.h#L162-L188)

## Core Components
Column-level configuration in oracle_fdw centers around two supported column options:

| Option | Scope | Purpose | Default | Notes |
|---|---|---|---|---|
| `key` | Column | Marks a column as part of the primary key for UPDATE/DELETE support | `false` | Required on all primary key columns |
| `strip_zeros` | Column | Removes ASCII NUL characters from character columns during transfer | `false` | Only meaningful for `char`, `varchar`, `text` |

There are no dedicated column-level options for compression, per-column nullability defaults, or per-column validation rules. Type selection, precision/scale, and date/time behavior are controlled by the PostgreSQL column definition and related server-wide options.

**Section sources**
- [README.oracle_fdw:780-850](file://README.oracle_fdw#L780-L850)
- [oracle_fdw.c:197-198](file://oracle_fdw.c#L197-L198)
- [oracle_fdw.c:239-240](file://oracle_fdw.c#L239-L240)
- [oracle_fdw.c:3508-3520](file://oracle_fdw.c#L3508-L3520)

## Architecture Overview
Column-level options participate in several phases:

1. **Parsing**: Column options are parsed when a foreign table is scanned or planned.
2. **Validation**: Unknown column options are rejected; boolean options are validated.
3. **Query construction**: The `key` option influences which columns are fetched and used to identify rows for DML.
4. **Type mapping**: The PostgreSQL column type determines how Oracle values are converted.
5. **Serialization**: Internal column state, including numeric scale and primary-key flags, is serialized across processes.

```mermaid
flowchart TD
    Start["Foreign table scan or plan"] --> ParseOptions["Parse column options"]
    ParseOptions --> ValidateOptions{"Valid column option?"}
    ValidateOptions -->|No| Reject["Reject unknown column option"]
    ValidateOptions -->|Yes| MarkKey["Mark 'key' column if enabled"]
    MarkKey --> BuildQuery["Build remote SELECT/DML query"]
    BuildQuery --> MapTypes["Map Oracle types to PostgreSQL types"]
    MapTypes --> ConvertData["Convert values at read/write time"]
    ConvertData --> SerializeState["Serialize column metadata"]
    SerializeState --> End["Execute query"]
```

**Diagram sources**
- [oracle_fdw.c:2134-2144](file://oracle_fdw.c#L2134-L2144)
- [oracle_fdw.c:3508-3520](file://oracle_fdw.c#L3508-L3520)
- [oracle_fdw.c:5766-5862](file://oracle_fdw.c#L5766-L5862)
- [oracle_fdw.c:6176-6325](file://oracle_fdw.c#L6176-L6325)

**Section sources**
- [oracle_fdw.c:2134-2144](file://oracle_fdw.c#L2134-L2144)
- [oracle_fdw.c:3508-3520](file://oracle_fdw.c#L3508-L3520)
- [oracle_fdw.c:5766-5862](file://oracle_fdw.c#L5766-L5862)
- [oracle_fdw.c:6176-6325](file://oracle_fdw.c#L6176-L6325)

## Detailed Component Analysis

### Supported Column-Level Options

#### `key`
- Declares one or more columns as primary key columns for the foreign table.
- Required for UPDATE and DELETE to work because oracle_fdw needs key columns to identify rows.
- When present, the column is included in result processing and used in WHERE clauses for DML.

Behavioral implications:
- If required key columns are missing, DML fails with an error indicating that the `key` option must be set on all primary key columns.
- The implementation tracks whether a column is marked as key and uses it to construct update/delete predicates.

```mermaid
sequenceDiagram
    participant PG as "PostgreSQL planner"
    participant FDW as "oracle_fdw"
    participant ORA as "Oracle server"

    PG->>FDW: Plan foreign table scan
    FDW->>FDW: Check column options
    FDW->>FDW: Mark primary key columns where "key" is true
    FDW->>ORA: Execute SELECT with required columns
    Note over FDW,ORA: Key columns may be added as resjunk for DML
    PG->>FDW: Request UPDATE/DELETE
    FDW->>ORA: Send WHERE clause using key columns
```

**Diagram sources**
- [oracle_fdw.c:2084-2144](file://oracle_fdw.c#L2084-L2144)
- [oracle_fdw.c:2382-2387](file://oracle_fdw.c#L2382-L2387)
- [oracle_fdw.c:3514-3520](file://oracle_fdw.c#L3514-L3520)

**Section sources**
- [README.oracle_fdw:780-850](file://README.oracle_fdw#L780-L850)
- [oracle_fdw.c:2084-2144](file://oracle_fdw.c#L2084-L2144)
- [oracle_fdw.c:3514-3520](file://oracle_fdw.c#L3514-L3520)

#### `strip_zeros`
- Removes ASCII 0 characters from character columns during transfer.
- Useful when Oracle contains valid ASCII 0 bytes that would otherwise cause errors in PostgreSQL text handling.
- Only meaningful for `char`, `character varying`, and `text`.

Validation rule:
- Any column option other than `key` or `strip_zeros` is rejected as an impossible column option.

**Section sources**
- [README.oracle_fdw:830-850](file://README.oracle_fdw#L830-L850)
- [oracle_fdw.c:2129-2144](file://oracle_fdw.c#L2129-L2144)
- [oracle_fdw.c:3520-3520](file://oracle_fdw.c#L3520-L3520)

### Type Override Through PostgreSQL Column Definitions
oracle_fdw does not provide a column-level `type_override` option. Instead, type override is achieved by defining the PostgreSQL column type explicitly in the foreign table schema.

How this works:
- During planning, oracle_fdw maps Oracle data types to PostgreSQL types according to its supported conversion table.
- If you define a PostgreSQL column with a specific type, oracle_fdw enforces conversion compatibility for that column.
- Unsupported conversions produce errors during execution.

Supported mappings include:
- Character types: `CHAR`, `NCHAR`, `VARCHAR`, `VARCHAR2`, `CLOB`, `NCLOB`, `LONG` map to `char`, `varchar`, `text`, and sometimes `json`.
- Binary types: `RAW`, `BLOB`, `BFILE`, `LONG RAW` map to `uuid`, `bytea`.
- Numeric types: `NUMBER`, `FLOAT`, `BINARY_FLOAT`, `BINARY_DOUBLE` map to `numeric`, `float4`, `float8`, integer types, `boolean`, and character/text types.
- Date/time types: `DATE`, `TIMESTAMP`, `TIMESTAMP WITH TIME ZONE`, `TIMESTAMP WITH LOCAL TIME ZONE` map to `date`, `timestamp`, `timestamptz`.
- Interval types: `INTERVAL YEAR TO MONTH`, `INTERVAL DAY TO SECOND` map to `interval`.
- XML: `XMLTYPE` maps to `xml`, `char`, `varchar`, `text`.
- GIS: `MDSYS.SDO_GEOMETRY` maps to PostGIS `geometry`.

Examples of type override patterns (described without embedding SQL):
- Force a numeric Oracle column into `integer` or `bigint` by declaring the PostgreSQL column as `integer` or `bigint`.
- Force a timestamp Oracle column into `timestamptz` by declaring the PostgreSQL column as `timestamp with time zone`.
- Force a binary Oracle column into `bytea` by declaring the PostgreSQL column as `bytea`.
- Treat character LOBs as JSON by declaring the PostgreSQL column as `json`.

When conversion is not supported, oracle_fdw reports an error identifying the column, its position, and the foreign table name.

**Section sources**
- [README.oracle_fdw:850-1000](file://README.oracle_fdw#L850-L1000)
- [oracle_fdw.c:5766-5862](file://oracle_fdw.c#L5766-L5862)

### Precision and Scale for Numeric Columns
Precision and scale are derived from Oracle metadata and applied when generating remote queries and validating conversions.

Key behaviors:
- Oracle NUMBER columns carry precision and scale information.
- For `NUMBER(n,m)` with non-positive scale, integer-oriented PostgreSQL types such as `int2`, `int4`, `int8`, and `boolean` are allowed.
- When scale is zero, the generated precision can be adjusted so that PostgreSQL sees a sensible precision even if Oracle reports a smaller precision than scale.
- For timestamp and interval types, fractional-second precision is capped at six digits when generating remote statements.

Rounding and truncation:
- Converting Oracle `DATE` to PostgreSQL `date` discards the time portion silently.
- Converting Oracle `TIMESTAMP WITH LOCAL TIME ZONE` to `timestamp` can be affected by the server-wide `set_timezone` option.
- For numeric conversion, PostgreSQL runtime checks enforce range limits; overflow produces a runtime error.

```mermaid
flowchart TD
    Start["Read Oracle NUMBER"] --> GetMeta["Get Oracle precision and scale"]
    GetMeta --> IntegerCheck{"Scale <= 0?"}
    IntegerCheck -->|Yes| AllowInteger["Allow integer and boolean PostgreSQL types"]
    IntegerCheck -->|No| DecimalCheck["Use numeric/floating-point mapping"]
    DecimalCheck --> CapTimestamp["Cap timestamp/interval fractional precision at six"]
    AllowInteger --> GenerateQuery["Generate remote query with appropriate precision"]
    CapTimestamp --> GenerateQuery
    GenerateQuery --> ValidateConversion["Validate PostgreSQL column type"]
    ValidateConversion --> RuntimeChecks["Apply PostgreSQL runtime range checks"]
```

**Diagram sources**
- [oracle_fdw.c:3207-3257](file://oracle_fdw.c#L3207-L3257)
- [oracle_fdw.c:5817-5827](file://oracle_fdw.c#L5817-L5827)
- [README.oracle_fdw:950-1000](file://README.oracle_fdw#L950-L1000)

**Section sources**
- [oracle_fdw.c:3207-3257](file://oracle_fdw.c#L3207-L3257)
- [oracle_fdw.c:5817-5827](file://oracle_fdw.c#L5817-L5827)
- [README.oracle_fdw:950-1000](file://README.oracle_fdw#L950-L1000)

### Date and Time Formatting and Timezone Handling
Date/time behavior depends on both the PostgreSQL column type and server-wide options.

Relevant server-wide option:
- `set_timezone`: When enabled, oracle_fdw sets the Oracle session time zone to the current PostgreSQL `timezone` parameter when opening a connection. This is useful when mapping `TIMESTAMP WITH LOCAL TIME ZONE` to `timestamp without time zone`.

Formatting behavior:
- `DATE` values contain time in Oracle but not in PostgreSQL `date`; converting to `date` silently drops the time component.
- `TIMESTAMP` and `TIMESTAMP WITH TIME ZONE` map to `timestamp` or `timestamptz`.
- Fractional-second precision for timestamp and interval generation is limited to six digits.
- Interval handling distinguishes between year-month intervals and day-time intervals, enforcing Oracle’s sign rules.

Localization:
- Character and numeric string conversion depends on Oracle NLS settings.
- The `nls_lang` wrapper option controls the Oracle NLS_LANG environment variable.

```mermaid
sequenceDiagram
    participant PG as "PostgreSQL"
    participant FDW as "oracle_fdw"
    participant ORA as "Oracle"

    PG->>FDW: Open connection
    FDW->>FDW: Check "set_timezone"
    alt "set_timezone" is on
        FDW->>ORA: Set Oracle session time zone from PostgreSQL "timezone"
    end
    PG->>FDW: Read DATE/TIMESTAMP/INTERVAL
    FDW->>ORA: Fetch values
    FDW->>PG: Convert to PostgreSQL date/timestamp/timestamptz/interval
    Note over FDW,PG: Fractional seconds capped at six digits
```

**Diagram sources**
- [README.oracle_fdw:533-620](file://README.oracle_fdw#L533-L620)
- [README.oracle_fdw:950-1000](file://README.oracle_fdw#L950-L1000)
- [oracle_fdw.c:6434-6494](file://oracle_fdw.c#L6434-L6494)

**Section sources**
- [README.oracle_fdw:533-620](file://README.oracle_fdw#L533-L620)
- [README.oracle_fdw:950-1000](file://README.oracle_fdw#L950-L1000)
- [oracle_fdw.c:6434-6494](file://oracle_fdw.c#L6434-L6494)

### Nullability Constraints and Default Values
Column-level nullability is governed by PostgreSQL foreign table definitions, not by a dedicated oracle_fdw column option.

Behavior:
- If a PostgreSQL foreign table column has a `NOT NULL` constraint, inserting or updating without providing a value fails.
- If a column is omitted during INSERT, the PostgreSQL default value is used; if no default exists, NULL is used.
- Oracle-side DEFAULT clauses are not used for columns included in the foreign table definition.
- For columns not included in the foreign table definition, Oracle DEFAULT clauses apply.

Primary key constraints:
- There is no column-level `nullability` option in oracle_fdw.
- Primary key identification relies on the `key` option, not on Oracle nullability metadata.

```mermaid
flowchart TD
    Insert["INSERT into foreign table"] --> IncludeCols{"Column included in foreign table?"}
    IncludeCols -->|Yes| UsePgDefault["Use PostgreSQL DEFAULT or NULL"]
    IncludeCols -->|No| UseOracleDefault["Use Oracle DEFAULT"]
    UsePgDefault --> ConstraintCheck{"PostgreSQL NOT NULL satisfied?"}
    ConstraintCheck -->|No| Error["Error: null value violates NOT NULL constraint"]
    ConstraintCheck -->|Yes| Commit["Commit to Oracle"]
    UseOracleDefault --> Commit
```

**Diagram sources**
- [README.oracle_fdw:1000-1050](file://README.oracle_fdw#L1000-L1050)

**Section sources**
- [README.oracle_fdw:1000-1050](file://README.oracle_fdw#L1000-L1050)

### Compression Preferences for Large Objects and Binary Data
There is no column-level compression option. Large object and binary behavior is controlled by server-wide and table-wide options:

- `lob_prefetch`: Controls the number of bytes prefetched for BLOB, CLOB, and BFILE values. Larger values reduce round trips for large LOBs but increase memory use.
- `max_long`: Controls maximum length handling for LONG, LONG RAW, and XMLTYPE columns.
- `prefetch`: Controls row prefetch count for general scans.

Implications:
- No per-column compression setting exists.
- For very large LOBs, tune `lob_prefetch` to match typical LOB sizes.
- LONG/LONG RAW columns have special restrictions, including limitations with triggers and RETURNING clauses.

**Section sources**
- [README.oracle_fdw:700-780](file://README.oracle_fdw#L700-L780)
- [README.oracle_fdw:1000-1050](file://README.oracle_fdw#L1000-L1050)
- [oracle_fdw.c:3363-3384](file://oracle_fdw.c#L3363-L3384)

### Validation Rules and Data Transformation Options
Validation and transformation occur at multiple stages:

1. **Unknown column options**: Any column option other than `key` or `strip_zeros` is rejected.
2. **Boolean option validation**: `readonly`, `key`, `strip_zeros`, `nchar`, and `set_timezone` are validated as booleans.
3. **Type conversion validation**: oracle_fdw checks whether a PostgreSQL column type can convert to/from the corresponding Oracle type.
4. **Range and size validation**: PostgreSQL runtime checks enforce numeric ranges and string lengths.
5. **Interval validation**: Year-month and day-time intervals are validated against Oracle’s interval rules.

Transformation details:
- Character and numeric values may be transferred as strings depending on context.
- Embedded NUL bytes in text cannot be represented in PostgreSQL text and are rejected.
- Timestamps beyond Oracle’s representable range are rejected.
- Intervals are normalized to Oracle’s expected sign rules.

```mermaid
flowchart TD
    Start["Column option or data operation"] --> ValidateOption{"Is option 'key' or 'strip_zeros'?"}
    ValidateOption -->|No| RejectOption["Reject unknown column option"]
    ValidateOption -->|Yes| ValidateBool{"Is boolean option valid?"}
    ValidateBool -->|No| RejectBool["Reject invalid boolean option"]
    ValidateBool -->|Yes| ValidateType["Validate Oracle-to-PostgreSQL type mapping"]
    ValidateType --> TransformData["Transform values during read/write"]
    TransformData --> RangeCheck["Apply PostgreSQL range and size checks"]
    RangeCheck --> Success["Success or runtime error"]
```

**Diagram sources**
- [oracle_fdw.c:2129-2144](file://oracle_fdw.c#L2129-L2144)
- [oracle_fdw.c:544-549](file://oracle_fdw.c#L544-L549)
- [oracle_fdw.c:5766-5862](file://oracle_fdw.c#L5766-L5862)
- [oracle_fdw.c:6434-6494](file://oracle_fdw.c#L6434-L6494)

**Section sources**
- [oracle_fdw.c:2129-2144](file://oracle_fdw.c#L2129-L2144)
- [oracle_fdw.c:544-549](file://oracle_fdw.c#L544-L549)
- [oracle_fdw.c:5766-5862](file://oracle_fdw.c#L5766-L5862)
- [oracle_fdw.c:6434-6494](file://oracle_fdw.c#L6434-L6494)

### Examples of Column Definitions and Interactions
Below are conceptual examples describing how column definitions interact with Oracle types and PostgreSQL types. They describe syntax patterns rather than embedding full SQL.

1. **Numeric column with explicit integer type:**
   - Oracle: `NUMBER(10,0)`
   - PostgreSQL: Declare as `integer` or `bigint`
   - Effect: oracle_fdw allows integer mapping when scale is non-positive.

2. **Numeric column with explicit decimal type:**
   - Oracle: `NUMBER(10,2)`
   - PostgreSQL: Declare as `numeric(10,2)`
   - Effect: Fractional precision is preserved; PostgreSQL runtime enforces range.

3. **Timestamp column with timezone:**
   - Oracle: `TIMESTAMP WITH TIME ZONE`
   - PostgreSQL: Declare as `timestamp with time zone`
   - Effect: Timezone-aware conversion; `set_timezone` can help map `TIMESTAMP WITH LOCAL TIME ZONE` to `timestamp without time zone`.

4. **Binary column:**
   - Oracle: `RAW` or `BLOB`
   - PostgreSQL: Declare as `bytea`
   - Effect: Binary transfer; consider `lob_prefetch` for large LOBs.

5. **Character column with NUL bytes:**
   - Oracle: `VARCHAR2` containing ASCII 0
   - PostgreSQL: Declare as `text`
   - Option: Add `OPTIONS (strip_zeros 'true')` to remove NUL bytes during transfer.

6. **Primary key column:**
   - Oracle: Primary key column
   - PostgreSQL: Declare column with `OPTIONS (key 'true')`
   - Effect: Enables UPDATE/DELETE by identifying rows via key columns.

These examples illustrate how PostgreSQL column definitions act as the effective type override mechanism and how the supported column options influence behavior.

**Section sources**
- [README.oracle_fdw:850-1050](file://README.oracle_fdw#L850-L1050)
- [oracle_fdw.c:5766-5862](file://oracle_fdw.c#L5766-L5862)

## Dependency Analysis
Column-level options depend on:

- **PostgreSQL foreign table metadata**: Column definitions determine types and constraints.
- **Oracle catalog metadata**: Oracle type, precision, scale, and nullability inform conversion decisions.
- **Server-wide options**: `set_timezone`, `nls_lang`, `prefetch`, `lob_prefetch`, and `max_long` affect conversion and performance.
- **Internal column state**: oracle_fdw stores scale and primary-key flags per column for serialization and query construction.

```mermaid
graph LR
    PGDef["PostgreSQL column definition"] --> TypeMapping["Type mapping and validation"]
    OraMeta["Oracle column metadata"] --> TypeMapping
    ServerOpts["Server-wide options"] --> Conversion["Conversion behavior"]
    TypeMapping --> QueryGen["Remote query generation"]
    Conversion --> QueryGen
    KeyOpt["Column 'key' option"] --> QueryGen
    StripOpt["Column 'strip_zeros' option"] --> Transfer["Value transfer"]
```

**Diagram sources**
- [oracle_fdw.c:162-188](file://oracle_fdw.c#L162-L188)
- [oracle_fdw.c:3508-3520](file://oracle_fdw.c#L3508-L3520)
- [oracle_fdw.c:6176-6325](file://oracle_fdw.c#L6176-L6325)

**Section sources**
- [oracle_fdw.c:162-188](file://oracle_fdw.c#L162-L188)
- [oracle_fdw.c:3508-3520](file://oracle_fdw.c#L3508-L3520)
- [oracle_fdw.c:6176-6325](file://oracle_fdw.c#L6176-L6325)

## Performance Considerations
- Prefer explicit PostgreSQL column types to avoid unnecessary string conversion or runtime errors.
- Tune `prefetch` for narrow tables and `lob_prefetch` for large LOBs.
- Avoid enabling `set_timezone` unless necessary; it affects connection setup and Oracle session time zone.
- Be aware that UPDATE/DELETE operate row-by-row, so performance degrades with many modified rows.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and remedies:

| Symptom | Likely Cause | Remedy |
|---|---|---|
| Error about unknown column option | Used unsupported column-level option | Remove the option; only `key` and `strip_zeros` are supported |
| UPDATE/DELETE fails with missing primary key | Missing `key` option on primary key columns | Add `OPTIONS (key 'true')` to all primary key columns |
| NUL byte error on character columns | Oracle contains ASCII 0 bytes | Use `OPTIONS (strip_zeros 'true')` for affected columns |
| Timestamp conversion loses time | Converting Oracle `DATE` to PostgreSQL `date` | Use `timestamp` or `timestamptz` instead |
| Timezone mismatch | Mapping `TIMESTAMP WITH LOCAL TIME ZONE` | Enable `set_timezone` on the foreign server |
| Numeric overflow | PostgreSQL type too small | Increase PostgreSQL numeric or integer type precision |
| LOB performance issues | Small prefetch buffer | Increase `lob_prefetch` |
| Trigger or RETURNING failure with LONG/LONG RAW | Oracle limitation on these types | Avoid using those columns in triggers or RETURNING |

**Section sources**
- [README.oracle_fdw:830-1050](file://README.oracle_fdw#L830-L1050)
- [oracle_fdw.c:2129-2144](file://oracle_fdw.c#L2129-L2144)
- [oracle_fdw.c:2306-2349](file://oracle_fdw.c#L2306-L2349)
- [oracle_fdw.c:5766-5862](file://oracle_fdw.c#L5766-L5862)

## Conclusion
oracle_fdw’s column-level configuration is intentionally minimal:

- Use `key` to mark primary key columns for DML.
- Use `strip_zeros` to handle character columns containing ASCII 0 bytes.
- Control type override through explicit PostgreSQL column definitions.
- Rely on server-wide options for timezone, character set, prefetching, and LOB behavior.
- Expect validation and conversion rules enforced by oracle_fdw and PostgreSQL runtime checks.

For advanced scenarios involving compression, per-column nullability defaults, or custom validation, use Oracle views or PostgreSQL functions to transform data before exposing it through the foreign table.

[No sources needed since this section summarizes without analyzing specific files]