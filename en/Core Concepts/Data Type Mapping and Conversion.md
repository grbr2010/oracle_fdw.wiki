# Data Type Mapping and Conversion

<cite>
**Referenced Files in This Document**   
- [oracle_fdw.h](file://oracle_fdw.h)
- [oracle_fdw.c](file://oracle_fdw.c)
- [oracle_utils.c](file://oracle_utils.c)
- [oracle_gis.c](file://oracle_gis.c)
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
This document explains how the Oracle foreign data wrapper maps Oracle data types to PostgreSQL data types, how column metadata drives conversion, and how special types such as LOBs and geometry are handled. It focuses on:

- The complete Oracle-to-PostgreSQL type mapping used by the wrapper.
- Automatic conversion rules for numeric precision, character sets, timestamps, intervals, and strings.
- The `oraColumn` structure and how it carries Oracle type information into the conversion pipeline.
- Special cases: LOB chunked reading, PostGIS geometry conversion, XMLTYPE handling, and custom SRID mappings.
- Conversion errors and limitations, especially around LONG/LONG RAW, TIMESTAMPLTZ, NCLOB, and geometry.
- Performance implications of conversions and strategies for large datasets.
- End-to-end flow from Oracle values to PostgreSQL internal representations.

## Project Structure
The relevant implementation is split across four files:

| File | Responsibility |
|---|---|
| `oracle_fdw.h` | Shared declarations: Oracle type enumeration, `oraColumn`, `oraTable`, session structures, and bind-type enums. |
| `oracle_fdw.c` | PostgreSQL FDW integration: query planning, deparsing expressions, casting helpers, option parsing, and runtime execution paths. |
| `oracle_utils.c` | OCI-specific logic: connection management, remote table description, LOB I/O, bind callbacks, and Oracle-side value buffers. |
| `oracle_gis.c` | Conversion between Oracle `SDO_GEOMETRY` and PostGIS EWKB, including SRID mapping. |

```mermaid
graph TB
    A["PostgreSQL FDW layer<br/>oracle_fdw.c"] --> B["OCI utilities<br/>oracle_utils.c"]
    A --> C["Geometry conversion<br/>oracle_gis.c"]
    B --> D["Oracle server"]
    C --> D
    A -. uses shared types .-> E["Shared header<br/>oracle_fdw.h"]
```

**Diagram sources**
- [oracle_fdw.c:171-201](file://oracle_fdw.c#L171-L201)
- [oracle_utils.c:35-109](file://oracle_utils.c#L35-L109)
- [oracle_gis.c:1-144](file://oracle_gis.c#L1-L144)
- [oracle_fdw.h:58-167](file://oracle_fdw.h#L58-L167)

**Section sources**
- [oracle_fdw.h:58-167](file://oracle_fdw.h#L58-L167)
- [oracle_fdw.c:171-201](file://oracle_fdw.c#L171-L201)
- [oracle_utils.c:35-109](file://oracle_utils.c#L35-L109)
- [oracle_gis.c:1-144](file://oracle_gis.c#L1-L144)

## Core Components

### Oracle and PostgreSQL Type Enumeration
The wrapper defines an internal Oracle type enumeration that covers all supported Oracle SQL types encountered during remote table description and query execution. It includes:

- Character and national character types: `ORA_TYPE_VARCHAR2`, `ORA_TYPE_CHAR`, `ORA_TYPE_NVARCHAR2`, `ORA_TYPE_NCHAR`.
- Numeric and floating-point types: `ORA_TYPE_NUMBER`, `ORA_TYPE_FLOAT`, `ORA_TYPE_BINARYFLOAT`, `ORA_TYPE_BINARYDOUBLE`.
- Binary and text LOBs: `ORA_TYPE_BLOB`, `ORA_TYPE_CLOB`, `ORA_TYPE_NCLOB`, `ORA_TYPE_BFILE`.
- Legacy long types: `ORA_TYPE_LONG`, `ORA_TYPE_LONGRAW`.
- Date/time and interval types: `ORA_TYPE_DATE`, `ORA_TYPE_TIMESTAMP`, `ORA_TYPE_TIMESTAMPTZ`, `ORA_TYPE_TIMESTAMPLTZ`, `ORA_TYPE_INTERVALY2M`, `ORA_TYPE_INTERVALD2S`.
- Special types: `ORA_TYPE_RAW`, `ORA_TYPE_GEOMETRY`, `ORA_TYPE_XMLTYPE`, `ORA_TYPE_OTHER`.

These enumerators are mapped to OCI SQLT codes when binding or defining columns.

**Section sources**
- [oracle_fdw.h:86-122](file://oracle_fdw.h#L86-L122)
- [oracle_utils.c:4515-4533](file://oracle_utils.c#L4515-L4533)

### Column Metadata Structure
Each Oracle column is represented by `oraColumn`. It carries both Oracle and PostgreSQL metadata and per-row conversion buffers:

| Field | Meaning |
|---|---|
| `name` | Oracle column name. |
| `oratype` | Internal Oracle type. |
| `scale` | Oracle NUMBER scale, used for buffer sizing and PostgreSQL NUMERIC precision/scale decisions. |
| `pgname` | PostgreSQL attribute name (may differ). |
| `pgattnum` | PostgreSQL attribute number. |
| `pgtype` | PostgreSQL OID of the target type. |
| `pgtypmod` | PostgreSQL type modifier. |
| `used` | Whether the column is selected or needed. |
| `strip_zeros` | Whether ASCII zero bytes should be stripped from string results. |
| `pkey` | Whether the column is a primary key; later reused to track RETURNING junk attributes. |
| `val` | Buffer or locator pointer for the current row’s value. |
| `val_size` | Allocated size of one element in `val`. |
| `val_len` | Array of actual lengths per fetched row. |
| `val_len4` | Length used for bind callbacks. |
| `val_null` | NULL indicators per row. |
| `varno` | Range table index for pushdown and join support. |

A table descriptor `oraTable` holds an array of `oraColumn*`, plus Oracle table names and PostgreSQL relation counts.

**Section sources**
- [oracle_fdw.h:124-167](file://oracle_fdw.h#L124-L167)
- [oracle_fdw.c:3475-3522](file://oracle_fdw.c#L3475-L3522)
- [oracle_fdw.c:4105-4204](file://oracle_fdw.c#L4105-L4204)

### Remote Table Description
When describing a remote Oracle table, the wrapper queries Oracle metadata, determines each column’s Oracle type, precision, scale, and length, and allocates appropriate storage in `oraColumn`. For example:

- `SQLT_CHR`/`SQLT_AFC` become `ORA_TYPE_CHAR` or `ORA_TYPE_VARCHAR2`, depending on character set form.
- National character variants use `ORA_TYPE_NCHAR` or `ORA_TYPE_NVARCHAR2`.
- `SQLT_LNG`/`SQLT_BIN` are treated as legacy `LONG`/`LONG RAW`.
- Number-like types with zero precision map to `ORA_TYPE_NUMBER`.
- Timestamp variants are distinguished into `TIMESTAMP`, `TIMESTAMPTZ`, and `TIMESTAMPLTZ`.
- Interval types store their precision/scale-derived buffer sizes.
- Geometry and XMLTYPE are recognized via type names.
- Unknown types fall back to `ORA_TYPE_OTHER`.

**Section sources**
- [oracle_utils.c:1191-1322](file://oracle_utils.c#L1191-L1322)

## Architecture Overview
The conversion pipeline consists of several stages:

1. **Planning and metadata acquisition**: The FDW reads PostgreSQL catalog information and describes the remote Oracle table to populate `oraTable` and `oraColumn`.
2. **Query building and expression deparsing**: Expressions are translated to Oracle SQL where possible, with explicit casts for date/time types.
3. **Binding and execution**: Parameters are bound using `oraColumn` metadata; LOBs and geometry use dedicated callbacks.
4. **Fetching and conversion**: Returned values are stored in `oraColumn` buffers or locators, then converted to PostgreSQL datum values.
5. **Special handling**: XMLTYPE is normalized to CLOB, TIMESTAMPLTZ is adjusted, NCLOB is wrapped in `TO_CLOB`, and geometry is converted through PostGIS EWKB.

```mermaid
sequenceDiagram
    participant PG as "PostgreSQL FDW"
    participant UTIL as "oracle_utils.c"
    participant ORA as "Oracle Server"
    participant GIS as "oracle_gis.c"

    PG->>UTIL: Describe remote table
    UTIL->>ORA: Query metadata
    ORA-->>UTIL: Column types, precision, scale
    UTIL-->>PG: oraTable + oraColumn metadata

    PG->>PG: Deparse expressions and build query
    PG->>UTIL: Prepare query with bindings
    UTIL->>ORA: Bind parameters and define output

    alt LOB or geometry output
        UTIL->>ORA: Fetch LOB locators or geometry
        ORA-->>UTIL: Locator or SDO_GEOMETRY
        UTIL->>UTIL: Read LOB chunks or convert geometry
        UTIL->>GIS: Convert SDO_GEOMETRY <-> EWKB
        GIS-->>UTIL: EWKB or geometry object
    end

    UTIL-->>PG: Converted values for PostgreSQL
```

**Diagram sources**
- [oracle_utils.c:1032-1322](file://oracle_utils.c#L1032-L1322)
- [oracle_fdw.c:4384-4470](file://oracle_fdw.c#L4384-L4470)
- [oracle_utils.c:1809-2013](file://oracle_utils.c#L1809-L2013)
- [oracle_utils.c:3521-3607](file://oracle_utils.c#L3521-L3607)
- [oracle_gis.c:360-497](file://oracle_gis.c#L360-L497)

## Detailed Component Analysis

### Complete Oracle-to-PostgreSQL Type Mapping
The wrapper constructs PostgreSQL type definitions based on Oracle type and modifiers. The following table summarizes the effective mapping used when generating or interpreting column types:

| Oracle type | PostgreSQL equivalent | Notes |
|---|---|---|
| `VARCHAR2` | `VARCHAR` | Character length preserved. |
| `CHAR` | `CHAR` | Character length preserved. |
| `NVARCHAR2` | `VARCHAR` | National character set variant. |
| `NCHAR` | `CHAR` | National character set variant. |
| `NUMBER(precision, scale)` | `NUMERIC(precision', scale')` | Precision/scale are adjusted so precision is at least scale; see precision handling below. |
| `NUMBER` without precision/scale | `NUMERIC` | Exact numeric behavior. |
| `FLOAT` | `REAL` | Approximate floating point. |
| `BINARY_FLOAT` | `REAL` | Oracle binary float. |
| `BINARY_DOUBLE` | `DOUBLE PRECISION` | Oracle binary double. |
| `RAW(n)` | `BYTEA` | Raw binary data. |
| `BLOB` | `BYTEA` | Large binary object. |
| `CLOB` | `TEXT` | Large character object. |
| `NCLOB` | `TEXT` | National character large object; often wrapped in `TO_CLOB`. |
| `BFILE` | Not directly readable as PostgreSQL LOB | Treated as external file reference; read path handles it specially. |
| `DATE` | `TIMESTAMP WITHOUT TIME ZONE` | Stored as timestamp; not timezone-aware. |
| `TIMESTAMP` | `TIMESTAMP(precision) WITHOUT TIME ZONE` | Fractional seconds capped at six digits. |
| `TIMESTAMP WITH TIME ZONE` | `TIMESTAMP(precision) WITH TIME ZONE` | Fractional seconds capped at six digits. |
| `TIMESTAMP WITH LOCAL TIME ZONE` | `TIMESTAMP(precision) WITH TIME ZONE` | Adjusted during query preparation because Oracle converts it to session time zone. |
| `INTERVAL DAY TO SECOND(precision)` | `INTERVAL(precision)` | Fractional seconds capped at six digits. |
| `INTERVAL YEAR TO MONTH` | `INTERVAL(0)` | Year-month intervals are fixed to no fractional seconds. |
| `LONG` | Not recommended for SELECT/DML | Explicitly rejected in triggers and RETURNING contexts. |
| `LONG RAW` | Not recommended for SELECT/DML | Explicitly rejected in triggers and RETURNING contexts. |
| `XMLTYPE` | `TEXT` | Converted to CLOB before fetching. |
| `SDO_GEOMETRY` | PostGIS geometry | Requires PostGIS; SRID may be remapped. |
| Other Oracle types | `OTHER` | Unsupported or unknown; usually excluded from selection. |

Precision handling for `NUMBER`:

- If Oracle reports precision less than scale, the wrapper raises the effective precision to the scale value to keep valid PostgreSQL `NUMERIC` definitions.
- Scale is preserved exactly.
- Buffer allocation for NUMBER depends on precision and negative scale.

Timestamp precision:

- When generating PostgreSQL type definitions, fractional second precision greater than six is clamped to six.

Interval precision:

- `DAY TO SECOND` preserves its fractional-second precision up to six digits.
- `YEAR TO MONTH` is forced to zero fractional precision.

**Section sources**
- [oracle_fdw.c:3191-3266](file://oracle_fdw.c#L3191-L3266)
- [oracle_fdw.c:3220-3228](file://oracle_fdw.c#L3220-L3228)
- [oracle_utils.c:1167-1284](file://oracle_utils.c#L1167-L1284)
- [oracle_utils.c:3222-3225](file://oracle_utils.c#L3222-L3225)

### Automatic Conversion Rules

#### String Handling and Zero Stripping
For character and national character columns, the wrapper can strip ASCII zero bytes from returned strings. This behavior is enabled per-column based on PostgreSQL catalog information and is recorded in `oraColumn.strip_zeros`.

#### Character Set Handling
National character columns (`NVARCHAR2`, `NCHAR`) are treated distinctly from regular character columns. During query preparation, the wrapper ensures correct Oracle character set handling when binding or defining these columns.

#### DATE and TIMESTAMP Conversion
Parameters and expressions involving `DATE`, `TIMESTAMP`, and `TIMESTAMPTZ` are cast explicitly when generated for Oracle SQL. This avoids ambiguous conversions and ensures correct semantics.

#### TIMESTAMPLTZ Adjustment
Columns of type `TIMESTAMP WITH LOCAL TIME ZONE` are adjusted during query construction because Oracle returns them in the session time zone. The wrapper wraps such columns appropriately so that PostgreSQL sees a consistent timezone-aware timestamp.

#### NCLOB Normalization
NCLOB columns are wrapped with `TO_CLOB` so they can be processed uniformly as character large objects.

#### XMLTYPE Normalization
XMLTYPE columns are converted to CLOB before being fetched, allowing standard text handling downstream.

#### Geometry Normalization
Geometry columns are represented internally as `ora_geometry` and converted to/from PostGIS EWKB. This enables seamless use of PostGIS functions over Oracle spatial data.

**Section sources**
- [oracle_fdw.c:3578-3606](file://oracle_fdw.c#L3578-L3606)
- [oracle_fdw.c:4384-4410](file://oracle_fdw.c#L4384-L4410)
- [oracle_fdw.c:3521-3522](file://oracle_fdw.c#L3521-L3522)
- [oracle_utils.c:1894-1913](file://oracle_utils.c#L1894-L1913)
- [oracle_utils.c:1934-1960](file://oracle_utils.c#L1934-L1960)

### LOB Handling with Chunked Reading
Large objects are read efficiently through OCI LOB APIs:

- LOB prefetch size is configured per statement to reduce round trips.
- CLOBs have a character-length quirk: Oracle reports length in characters, while the wrapper must allocate byte buffers. It attempts a single read but falls back to chunked reading when necessary.
- Each LOB chunk is read with a fixed chunk size constant.
- BFILE requires opening the external file handle before reading.
- LOB locators are allocated for result columns and for RETURNING clauses.

```mermaid
flowchart TD
    Start(["Fetch LOB"]) --> CheckType{"Is BFILE?"}
    CheckType -->|Yes| OpenFile["Open BFILE handle"]
    CheckType -->|No| GetLength["Get LOB length"]
    OpenFile --> GetLength
    GetLength --> TrySingleRead["Try single read"]
    TrySingleRead --> Success{"Read complete?"}
    Success -->|Yes| Terminate["Return LOB value"]
    Success -->|No| AllocateChunk["Allocate chunk buffer"]
    AllocateChunk --> ReadChunk["Read next LOB chunk"]
    ReadChunk --> MoreData{"More data?"}
    MoreData -->|Yes| ReadChunk
    MoreData -->|No| AppendAndFinish["Append final data and finish"]
    AppendAndFinish --> Terminate
```

**Diagram sources**
- [oracle_utils.c:3521-3607](file://oracle_utils.c#L3521-L3607)
- [oracle_utils.c:35-36](file://oracle_utils.c#L35-L36)

**Section sources**
- [oracle_utils.c:1862-1913](file://oracle_utils.c#L1862-L1913)
- [oracle_utils.c:3521-3607](file://oracle_utils.c#L3521-L3607)
- [oracle_utils.c:4428-4491](file://oracle_utils.c#L4428-L4491)

### Geometry Types and PostGIS Integration
Oracle `SDO_GEOMETRY` is converted to PostGIS EWKB and vice versa. Key aspects include:

- Geometry OIDs are lazily initialized when a session is created.
- SRID mapping is loaded from a configuration file and used to translate between Oracle and PostGIS coordinate reference systems.
- Conversion routines compute EWKB header length, point/line/polygon/multi-geometry lengths, and fill buffers accordingly.
- Measure and dimension flags are handled according to PostGIS expectations.
- Null geometries are represented by a sentinel structure.

```mermaid
classDiagram
    class OraGeometry {
        +coordinates
        +element_info
        +ordinates
        +srid
    }

    class PostGISEWKB {
        +header
        +points
        +rings
        +geometries
    }

    class SRIDMap {
        +from
        +to
        +lookup()
    }

    OraGeometry <--> PostGISEWKB : "convert"
    PostGISEWKB --> SRIDMap : "translate SRID"
```

**Diagram sources**
- [oracle_gis.c:80-144](file://oracle_gis.c#L80-L144)
- [oracle_gis.c:360-497](file://oracle_gis.c#L360-L497)
- [oracle_gis.c:198-324](file://oracle_gis.c#L198-L324)

**Section sources**
- [oracle_fdw.c:171-174](file://oracle_fdw.c#L171-L174)
- [oracle_utils.c:165-169](file://oracle_utils.c#L165-L169)
- [oracle_gis.c:198-324](file://oracle_gis.c#L198-L324)
- [oracle_gis.c:360-497](file://oracle_gis.c#L360-L497)
- [oracle_gis.c:744-834](file://oracle_gis.c#L744-L834)

### Custom Type Extensions
The wrapper supports extension points beyond core Oracle SQL types:

- `ORA_TYPE_GEOMETRY` maps to PostGIS geometry when the PostGIS extension is installed.
- `ORA_TYPE_XMLTYPE` is normalized to CLOB text.
- `ORA_TYPE_OTHER` represents unrecognized Oracle types and is generally excluded from active processing.
- UUID handling is supported through a fallback OID definition and special casing during parameter binding.

**Section sources**
- [oracle_fdw.h:124-167](file://oracle_fdw.h#L124-L167)
- [oracle_fdw.c:161-174](file://oracle_fdw.c#L161-L174)
- [oracle_fdw.c:3262-3266](file://oracle_fdw.c#L3262-L3266)
- [oracle_utils.c:1304-1322](file://oracle_utils.c#L1304-L1322)

### Examples of Type Casting Scenarios

#### Numeric Precision Preservation
A `NUMBER(10, 2)` column maps to `NUMERIC(10, 2)`. If Oracle reports `NUMBER(*, -2)`, the wrapper computes an appropriate buffer size based on precision and negative scale.

#### Timestamp Precision Clamping
A `TIMESTAMP(9)` becomes `TIMESTAMP(6)` in the generated PostgreSQL type definition because PostgreSQL’s timestamp fractional-second precision is limited to six digits in this wrapper’s type-generation path.

#### TIMESTAMPLTZ Time Zone Behavior
A `TIMESTAMP WITH LOCAL TIME ZONE` column is adjusted so that the returned value behaves like a timezone-aware timestamp in PostgreSQL.

#### NCLOB to TEXT
An `NCLOB` column is wrapped in `TO_CLOB` so the FDW can process it as normal text.

#### XMLTYPE to TEXT
An `XMLTYPE` column is converted to CLOB before retrieval, enabling standard text operations.

#### Geometry SRID Translation
An Oracle geometry with an Oracle-specific SRID may be remapped to a PostGIS EPSG SRID using the configured SRID map.

**Section sources**
- [oracle_fdw.c:3191-3266](file://oracle_fdw.c#L3191-L3266)
- [oracle_fdw.c:3578-3606](file://oracle_fdw.c#L3578-L3606)
- [oracle_gis.c:795-834](file://oracle_gis.c#L795-L834)

### Conversion Errors and Limitations

#### LONG and LONG RAW Restrictions
Columns of type `LONG` or `LONG RAW` cannot be used with triggers or in RETURNING clauses. The wrapper explicitly rejects these columns in those contexts and marks them as unused for safety.

#### Unsupported System Columns
System columns other than `tableoid` are rejected when referenced against Oracle foreign tables, because they do not have meaningful values in Oracle.

#### Interval Pushdown Restrictions
Expressions involving two `INTERVAL` operands are not pushed down to Oracle because Oracle’s year-to-month and day-to-second intervals do not mix well.

#### Character Comparison Safety
String comparison operators are restricted during pushdown to avoid unsafe behavior when Oracle and PostgreSQL collation semantics differ.

#### Unknown Oracle Types
Unknown Oracle types are classified as `ORA_TYPE_OTHER` and are typically excluded from active query processing.

**Section sources**
- [oracle_fdw.c:2298-2312](file://oracle_fdw.c#L2298-L2312)
- [oracle_fdw.c:2335-2355](file://oracle_fdw.c#L2335-L2355)
- [oracle_fdw.c:2598-2612](file://oracle_fdw.c#L2598-L2612)
- [oracle_fdw.c:4470-4833](file://oracle_fdw.c#L4470-L4833)

## Dependency Analysis
The conversion pipeline depends on several tightly coupled components:

- `oracle_fdw.h` provides shared types used by both FDW and OCI layers.
- `oracle_fdw.c` orchestrates PostgreSQL integration, expression deparsing, and runtime control.
- `oracle_utils.c` implements OCI calls, LOB I/O, and Oracle-side value representation.
- `oracle_gis.c` depends on PostGIS internals and SRID mapping to bridge Oracle geometry with PostGIS.

```mermaid
graph LR
    H["oracle_fdw.h"] --> F["oracle_fdw.c"]
    H --> U["oracle_utils.c"]
    H --> G["oracle_gis.c"]
    F --> U
    F --> G
    U --> O["Oracle OCI"]
    G --> P["PostGIS EWKB"]
```

**Diagram sources**
- [oracle_fdw.h:58-167](file://oracle_fdw.h#L58-L167)
- [oracle_fdw.c:171-201](file://oracle_fdw.c#L171-L201)
- [oracle_utils.c:35-109](file://oracle_utils.c#L35-L109)
- [oracle_gis.c:1-144](file://oracle_gis.c#L1-L144)

**Section sources**
- [oracle_fdw.h:58-167](file://oracle_fdw.h#L58-L167)
- [oracle_fdw.c:171-201](file://oracle_fdw.c#L171-L201)
- [oracle_utils.c:35-109](file://oracle_utils.c#L35-L109)
- [oracle_gis.c:1-144](file://oracle_gis.c#L1-L144)

## Performance Considerations

### Prefetching
- Row prefetch reduces round-trip overhead for regular columns.
- LOB prefetch reduces round-trips for LOB locators and helps batch large-object access.

### LOB Chunk Size
- LOB reads use a fixed chunk size to balance memory usage and network overhead.
- CLOB length reporting in characters requires careful buffer growth; repeated reads may occur until the full LOB is consumed.

### Memory Allocation
- Per-column buffers are sized based on Oracle precision, scale, and length.
- Dynamic query result buffers have maximum total size limits to prevent excessive memory consumption.

### Expression Pushdown
- Pushing simple comparisons and arithmetic to Oracle reduces data transferred to PostgreSQL.
- Complex expressions, non-catalog operators, and certain interval combinations are intentionally not pushed down.

### Geometry Conversion
- Geometry conversion incurs additional CPU work to build EWKB and translate SRIDs.
- Avoid unnecessary geometry transformations unless required by the query.

### Optimization Strategies for Large Datasets
- Increase row prefetch for scans where memory permits.
- Tune LOB prefetch size for queries that return large CLOB/BLOB columns.
- Select only necessary columns to reduce LOB and geometry processing.
- Use WHERE clauses that can be pushed down to Oracle to minimize transfer volume.
- Keep geometry SRID mappings minimal and predictable to avoid costly conversions.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide

### Symptom: LONG or LONG RAW Column Fails in Trigger or RETURNING
- Cause: Oracle does not support LONG/LONG RAW in RETURNING clauses.
- Action: Replace with CLOB/BLOB or redesign the schema; the wrapper rejects these columns in those contexts.

**Section sources**
- [oracle_fdw.c:2298-2312](file://oracle_fdw.c#L2298-L2312)
- [oracle_fdw.c:2335-2355](file://oracle_fdw.c#L2335-L2355)
- [oracle_fdw.c:2598-2612](file://oracle_fdw.c#L2598-L2612)

### Symptom: TIMESTAMPLTZ Returns Unexpected Time Zone
- Cause: `TIMESTAMP WITH LOCAL TIME ZONE` is converted to session time zone by Oracle.
- Action: Ensure application code expects timezone-aware timestamps and configure Oracle session time zone consistently.

**Section sources**
- [oracle_fdw.c:3590-3596](file://oracle_fdw.c#L3590-L3596)

### Symptom: NCLOB or XMLTYPE Fails or Produces Garbage Text
- Cause: These types require normalization before PostgreSQL can process them.
- Action: Confirm that the wrapper wraps NCLOB with `TO_CLOB` and converts XMLTYPE to CLOB.

**Section sources**
- [oracle_fdw.c:3596-3606](file://oracle_fdw.c#L3596-L3606)

### Symptom: Geometry Queries Fail Without PostGIS
- Cause: Geometry support depends on PostGIS being installed and its OID being available.
- Action: Install PostGIS and ensure the geometry OID is initialized.

**Section sources**
- [oracle_fdw.c:171-174](file://oracle_fdw.c#L171-L174)
- [oracle_utils.c:165-169](file://oracle_utils.c#L165-L169)

### Symptom: Large LOB Reads Are Slow or Consume Excess Memory
- Cause: LOB chunk size, prefetch settings, and CLOB character-length quirks affect performance.
- Action: Tune `lob_prefetch`, adjust query to fetch smaller LOBs, and avoid selecting unnecessary LOB columns.

**Section sources**
- [oracle_utils.c:35-36](file://oracle_utils.c#L35-L36)
- [oracle_utils.c:3521-3607](file://oracle_utils.c#L3521-L3607)

## Conclusion
The Oracle foreign data wrapper performs a careful and extensible mapping between Oracle and PostgreSQL data types. Its design centers on `oraColumn` metadata, which captures Oracle type, precision, scale, and PostgreSQL target type, and drives both query construction and runtime conversion. Regular scalar types map predictably, while LOBs and geometry require specialized handling. LONG/LONG RAW are intentionally restricted, and special types like XMLTYPE and TIMESTAMPLTZ are normalized to maintain safe and consistent behavior. For large datasets, tuning prefetch and LOB settings, minimizing transferred columns, and leveraging expression pushdown provide the most important performance gains.