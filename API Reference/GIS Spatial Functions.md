# GIS Spatial Functions

<cite>
**Referenced Files in This Document**
- [oracle_gis.c](file://oracle_gis.c)
- [oracle_fdw.h](file://oracle_fdw.h)
- [oracle_fdw.c](file://oracle_fdw.c)
- [oracle_utils.c](file://oracle_utils.c)
- [sql/oracle_gis.sql](file://sql/oracle_gis.sql)
- [expected/oracle_gis.out](file://expected/oracle_gis.out)
- [README.oracle_fdw](file://README.oracle_fdw)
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
This document explains the PostGIS integration and spatial data functions provided by the oracle_fdw extension on the `feature/oracle-query` branch. It focuses on how PostgreSQL geometry values are mapped to and from Oracle `SDO_GEOMETRY`, including automatic type conversion rules, coordinate system handling, SRID transformations, validation constraints, import/export examples, query behavior, performance characteristics, memory usage patterns, indexing considerations, and compatibility requirements for PostGIS and Oracle Spatial components.

The integration does not add new SQL-level GIS functions; instead, it enables a foreign table column declared as PostGIS `geometry` to read from and write to an Oracle table containing `MDSYS.SDO_GEOMETRY`. PostGIS functions such as `st_srid` and `st_astext` operate on the PostgreSQL side after the extension converts between EWKB and SDO_GEOMETRY.

## Project Structure
The GIS capability is implemented primarily in one C source file that performs bidirectional conversion between PostGIS Extended Well-Known Binary (EWKB) and Oracle `SDO_GEOMETRY`, with support code in the core FDW modules:

```mermaid
graph TB
    PG["PostgreSQL Server"]
    PostGIS["PostGIS Extension<br/>geometry type + functions"]
    OFDW["oracle_fdw Foreign Data Wrapper"]
    GIS["oracle_gis.c<br/>EWKB <-> SDO_GEOMETRY"]
    UTILS["oracle_utils.c<br/>OCI session management"]
    ORACLE["Oracle Database<br/>MDSYS.SDO_GEOMETRY"]

    PG --> PostGIS
    PG --> OFDW
    OFDW --> GIS
    OFDW --> UTILS
    GIS --> ORACLE
    UTILS --> ORACLE
```

**Diagram sources**
- [oracle_gis.c:1-145](file://oracle_gis.c#L1-L145)
- [oracle_fdw.h:200-317](file://oracle_fdw.h#L200-L317)
- [oracle_utils.c:1-120](file://oracle_utils.c#L1-L120)

**Section sources**
- [oracle_gis.c:1-145](file://oracle_gis.c#L1-L145)
- [oracle_fdw.h:200-317](file://oracle_fdw.h#L200-L317)
- [oracle_utils.c:1-120](file://oracle_utils.c#L1-L120)

## Core Components
The GIS integration centers on these responsibilities:

| Component | Responsibility | Key implementation details |
|---|---|---|
| `ora_geometry` | In-process representation of an Oracle `SDO_GEOMETRY` object | Holds OCI object pointer, indicator, and optionally unpacked element info and ordinates |
| `oracleEWKBToGeom` | Converts PostGIS EWKB into an Oracle `SDO_GEOMETRY` | Parses EWKB header, SRID, flags, geometry type, points, rings, and collections |
| `oracleGetEWKBLen` / `oracleFillEWKB` | Converts Oracle `SDO_GEOMETRY` into PostGIS EWKB | Unpacks `SDO_ELEM_INFO` and `SDO_ORDINATES`, validates supported types, writes EWKB buffer |
| `initializePostGIS` | Detects whether PostGIS is installed | Looks up the PostGIS `geometry` output function OID at runtime |
| SRID mapping | Translates between Oracle SRIDs and PostGIS EPSG-style SRIDs | Reads optional `srid.map` file from the share directory |
| Foreign table binding | Uses `ora_geometry` for `geometry` columns | Binds incoming rows to `SDO_GEOMETRY` and outgoing rows to EWKB for PostGIS |

**Section sources**
- [oracle_fdw.h:228-254](file://oracle_fdw.h#L228-L254)
- [oracle_gis.c:361-428](file://oracle_gis.c#L361-L428)
- [oracle_gis.c:430-568](file://oracle_gis.c#L430-L568)
- [oracle_fdw.c:7945-7988](file://oracle_fdw.c#L7945-L7988)

## Architecture Overview
At runtime, a PostgreSQL query involving a foreign table with a PostGIS `geometry` column flows through the FDW and GIS layers:

```mermaid
sequenceDiagram
    participant Client as "PostgreSQL Client"
    participant Planner as "PostgreSQL Planner/Executor"
    participant PostGIS as "PostGIS geometry functions"
    participant FDW as "oracle_fdw"
    participant GIS as "oracle_gis.c"
    participant Session as "oracle_utils.c session"
    participant Oracle as "Oracle SDO_GEOMETRY"

    Client->>Planner: "SELECT id, st_srid(g), st_astext(g) FROM gis"
    Planner->>FDW: "Fetch row from foreign table"
    FDW->>Session: "Describe and bind geometry column"
    Session->>Oracle: "Read MDSYS.SDO_GEOMETRY"
    Oracle-->>Session: "SDO_GEOMETRY value"
    Session->>GIS: "Convert SDO_GEOMETRY to EWKB"
    GIS->>PostGIS: "Return EWKB for geometry type"
    PostGIS-->>Planner: "geometry value"
    Planner->>PostGIS: "Evaluate st_srid and st_astext"
    PostGIS-->>Client: "SRID and WKT results"
```

**Diagram sources**
- [sql/oracle_gis.sql:1-56](file://sql/oracle_gis.sql#L1-L56)
- [expected/oracle_gis.out:1-78](file://expected/oracle_gis.out#L1-L78)
- [oracle_gis.c:430-568](file://oracle_gis.c#L430-L568)
- [oracle_fdw.c:7945-7988](file://oracle_fdw.c#L7945-L7988)

## Detailed Component Analysis

### Geometry Type Mapping Between PostGIS EWKB and Oracle SDO_GEOMETRY
The extension treats PostGIS `geometry` as EWKB over the wire and translates it to/from Oracle `SDO_GEOMETRY`. The supported geometry families include:

| PostGIS EWKB type | Oracle SDO_GTYPE family | Notes |
|---|---|---|
| Point | 1 | Simple point or measured point |
| LineString | 2 | Linear ring or line segment |
| Polygon | 3 | Polygon with exterior and interior rings |
| MultiPoint | 5 | Collection of points |
| MultiLineString | 6 | Collection of lines |
| MultiPolygon | 7 | Collection of polygons |

Unsupported PostGIS geometry types during input conversion include collection-like and advanced curve-based types such as collection, circular string, compound curve, curved polygon, multibezier/cubic curves, multisurface, polyhedral surface, triangle, and TIN. During output conversion, unsupported `SDO_ELEM_INFO` element-type and interpretation combinations are rejected.

The conversion layer explicitly rejects some `SDO_GEOMETRY` features:
- Geometry type `COLLECTION`
- Geometry type `SOLID`
- Geometry type `MULTISOLID`
- Four-dimensional geometries beyond the supported two-plus-measure model
- Geodetic coordinates
- Non-standard point interpretation values
- Null point coordinates
- Empty subgeometries in several contexts
- Measure dimension only supported under specific dimensional assumptions

```mermaid
flowchart TD
    Start(["Geometry Conversion Entry"]) --> Direction{"Direction"}
    Direction -->|PostGIS EWKB to Oracle| ParseEWKB["Parse EWKB header, SRID, flags, type"]
    ParseEWKB --> ValidateType["Validate PostGIS geometry type"]
    ValidateType --> Supported{"Supported type?"}
    Supported -->|No| RejectEWKB["Reject unsupported EWKB type"]
    Supported -->|Yes| BuildSDO["Build SDO_GTYPE, elem_info, ordinates"]
    BuildSDO --> CheckEmpty["Check empty subgeometries"]
    CheckEmpty -->|Invalid| RejectEmpty["Reject empty geometry case"]
    CheckEmpty -->|Valid| DoneInput["Return SDO_GEOMETRY"]

    Direction -->|Oracle SDO_GEOMETRY to PostGIS| ReadSDO["Read SDO_GTYPE, elem_info, ordinates"]
    ReadSDO --> Unpack["Unpack elem_info and ordinates if needed"]
    Unpack --> ValidateElem["Validate element type and interpretation"]
    ValidateElem --> Validated{"Validated?"}
    Validated -->|No| RejectSDO["Reject unsupported SDO_GEOMETRY structure"]
    Validated -->|Yes| WriteEWKB["Write EWKB header, type, coordinates"]
    WriteEWKB --> DoneOutput["Return EWKB for PostGIS"]
```

**Diagram sources**
- [oracle_gis.c:631-704](file://oracle_gis.c#L631-L704)
- [oracle_gis.c:430-568](file://oracle_gis.c#L430-L568)
- [oracle_gis.c:920-1296](file://oracle_gis.c#L920-L1296)

**Section sources**
- [oracle_gis.c:14-22](file://oracle_gis.c#L14-L22)
- [oracle_gis.c:631-704](file://oracle_gis.c#L631-L704)
- [oracle_gis.c:714-785](file://oracle_gis.c#L714-L785)
- [oracle_gis.c:920-1296](file://oracle_gis.c#L920-L1296)

### Automatic Type Conversion Rules
When a foreign table declares a column as PostGIS `geometry`, the FDW detects PostGIS availability and binds the column using the GIS conversion routines. The key steps are:

1. **PostGIS detection:** At connection time, the FDW checks whether the PostGIS `geometry` output function exists and caches its OID. If PostGIS is available, geometry columns are recognized; otherwise, they remain ordinary foreign columns.
2. **Input conversion:** When inserting or updating a PostGIS `geometry` value, the FDW calls `oracleEWKBToGeom` to build an `SDO_GEOMETRY` object.
3. **Output conversion:** When reading a row, the FDW reads `SDO_GEOMETRY`, computes the required EWKB size via `oracleGetEWKBLen`, fills the buffer via `oracleFillEWKB`, and returns it to PostGIS.
4. **Memory lifecycle:** `oracleGeometryAlloc` allocates an `SDO_GEOMETRY` object in the transaction-scoped cache; `oracleGeometryFree` frees either the top-level object or the atomic NULL indicator.

```mermaid
classDiagram
    class ora_geometry {
        +geometry : "Oracle SDO_GEOMETRY object"
        +indicator : "OCI nullability indicator"
        +num_elems : "unpacked elem_info count"
        +elem : "unpacked elem_info array"
        +num_coords : "unpacked ordinates count"
        +coord : "unpacked ordinates array"
    }

    class GIS_Routines {
        +oracleEWKBToGeom(session, ewkb_length, ewkb_data)
        +oracleGetEWKBLen(session, geom)
        +oracleFillEWKB(session, geom, size, dest)
        +oracleGeometryAlloc(session, geom)
        +oracleGeometryFree(session, geom)
    }

    class PostGIS_Detection {
        +initializePostGIS()
        +GEOMETRYOID
    }

    GIS_Routines --> ora_geometry : "creates and consumes"
    PostGIS_Detection --> GIS_Routines : "enables geometry binding"
```

**Diagram sources**
- [oracle_fdw.h:228-254](file://oracle_fdw.h#L228-L254)
- [oracle_fdw.h:308-317](file://oracle_fdw.h#L308-L317)
- [oracle_fdw.c:7945-7988](file://oracle_fdw.c#L7945-L7988)
- [oracle_gis.c:570-629](file://oracle_gis.c#L570-L629)

**Section sources**
- [oracle_fdw.h:228-254](file://oracle_fdw.h#L228-L254)
- [oracle_fdw.h:308-317](file://oracle_fdw.h#L308-L317)
- [oracle_fdw.c:7945-7988](file://oracle_fdw.c#L7945-L7988)
- [oracle_gis.c:570-629](file://oracle_gis.c#L570-L629)

### Coordinate System Handling and SRID Transformations
SRID handling has two parts:

1. **SRID propagation:** The EWKB header carries an SRID flag and three-byte SRID value. During output conversion, the code determines the effective SRID from the `SDO_GEOMETRY`, then converts it from the Oracle-side SRID to the PostGIS-side SRID using the SRID map before writing the EWKB header. During input conversion, the EWKB SRID is converted back to the Oracle-side SRID.
2. **SRID map:** An optional file named `srid.map` in the extension’s share directory maps Oracle SRIDs to PostGIS EPSG-style SRIDs. Each line contains two unsigned integers: an Oracle SRID and a corresponding PostGIS SRID. Missing files are treated as empty mappings; malformed entries produce errors.

Important behaviors:
- If no mapping entry matches, the SRID is passed through unchanged.
- Zero SRIDs in the map are rejected.
- SRIDs larger than the supported unsigned range are rejected.
- The map is loaded lazily on first use and cached in process memory.

```mermaid
flowchart TD
    StartSRID(["SRID Handling"]) --> LoadMap["Load srid.map if not loaded"]
    LoadMap --> MapFound{"Mapping entry found?"}
    MapFound -->|Yes| ConvertSRID["Convert between Oracle SRID and PostGIS SRID"]
    MapFound -->|No| PassThrough["Pass SRID through unchanged"]
    ConvertSRID --> Output["Write or store SRID"]
    PassThrough --> Output
```

**Diagram sources**
- [oracle_gis.c:201-357](file://oracle_gis.c#L201-L357)
- [oracle_gis.c:795-828](file://oracle_gis.c#L795-L828)

**Section sources**
- [oracle_gis.c:201-357](file://oracle_gis.c#L201-L357)
- [oracle_gis.c:795-828](file://oracle_gis.c#L795-L828)

### Geometry Validation and Unsupported Cases
The implementation enforces several validation rules:

| Case | Behavior |
|---|---|
| Geometry type is `COLLECTION` | Rejected when converting `SDO_GEOMETRY` to PostGIS |
| Geometry type is `SOLID` | Rejected when converting `SDO_GEOMETRY` to PostGIS |
| Geometry type is `MULTISOLID` | Rejected when converting `SDO_GEOMETRY` to PostGIS |
| Four-dimensional geometry beyond supported dimensions | Rejected during EWKB generation |
| Geodetic coordinates | Rejected during input conversion |
| Measure dimension outside allowed configuration | Rejected during input conversion |
| Point interpretation other than standard | Rejected when converting `SDO_GEOMETRY` to PostGIS |
| Null point coordinates | Rejected when converting `SDO_GEOMETRY` to PostGIS |
| Empty point geometry | Rejected when converting PostGIS EWKB to `SDO_GEOMETRY` |
| Empty line geometry | Rejected when converting PostGIS EWKB to `SDO_GEOMETRY` |
| Empty polygon geometry | Rejected when converting PostGIS EWKB to `SDO_GEOMETRY` |
| Empty multipoint geometry or empty point inside multipoint | Rejected when converting PostGIS EWKB to `SDO_GEOMETRY` |
| Empty multiline geometry | Rejected when converting PostGIS EWKB to `SDO_GEOMETRY` |
| Empty multipolygon geometry | Rejected when converting PostGIS EWKB to `SDO_GEOMETRY` |
| Unsupported `SDO_ELEM_INFO` element type or interpretation | Rejected when converting `SDO_GEOMETRY` to PostGIS |

These constraints are visible in both the conversion code and the expected regression output. For example, attempts to insert empty point or multipolygon cases, and four-dimensional `POINT ZM`, produce explicit errors rather than silently accepting invalid shapes.

**Section sources**
- [oracle_gis.c:631-704](file://oracle_gis.c#L631-L704)
- [oracle_gis.c:714-785](file://oracle_gis.c#L714-L785)
- [oracle_gis.c:920-1296](file://oracle_gis.c#L920-L1296)
- [expected/oracle_gis.out:34-46](file://expected/oracle_gis.out#L34-L46)

### Examples of Spatial Data Import and Export
The test script demonstrates typical operations:

- Creating a PostGIS extension and reconnecting so the FDW recognizes PostGIS.
- Defining a foreign table with a `geometry` column.
- Inserting simple points, linestrings, polygons, multipolygons, multiline strings, measured points, and measured polygons.
- Updating rows with empty geometry variants and four-dimensional geometry.
- Reading geometry values and using PostGIS functions such as `st_srid` and `st_astext`.
- Using `UPDATE ... RETURNING` to verify round-trip behavior.

Expected behavior includes successful reads for most supported shapes and explicit errors for unsupported or invalid inputs.

```mermaid
sequenceDiagram
    participant Test as "Test Script"
    participant PG as "PostgreSQL"
    participant PostGIS as "PostGIS"
    participant FDW as "oracle_fdw"
    participant Oracle as "Oracle"

    Test->>PG: "CREATE EXTENSION postgis"
    Test->>PG: "CREATE FOREIGN TABLE gis (id integer, g geometry)"
    Test->>PG: "INSERT geometry values"
    PG->>FDW: "Bind geometry to SDO_GEOMETRY"
    FDW->>Oracle: "Insert SDO_GEOMETRY"
    Test->>PG: "SELECT id, st_srid(g), st_astext(g)"
    PG->>FDW: "Fetch SDO_GEOMETRY"
    FDW->>PostGIS: "Convert to EWKB"
    PostGIS-->>PG: "geometry value"
    PG-->>Test: "Result rows"
```

**Diagram sources**
- [sql/oracle_gis.sql:1-56](file://sql/oracle_gis.sql#L1-L56)
- [expected/oracle_gis.out:1-78](file://expected/oracle_gis.out#L1-L78)

**Section sources**
- [sql/oracle_gis.sql:1-56](file://sql/oracle_gis.sql#L1-L56)
- [expected/oracle_gis.out:1-78](file://expected/oracle_gis.out#L1-L78)

### Custom GIS Functions Provided by the Extension
The extension does not define new GIS-specific SQL functions. Its contribution is the transparent conversion layer that makes a foreign `geometry` column work with PostGIS. All spatial operations—such as distance, containment, intersection, projection, or topology—are performed by PostGIS after the data has been converted to or from `SDO_GEOMETRY`.

The extension does provide general FDW utilities for executing remote SQL and PL/SQL, but those are not GIS functions:

| Function | Purpose | GIS relevance |
|---|---|---|
| `oracle_execute` | Execute remote statements without result sets | Not a GIS function; can be used for DDL/DML setup |
| `oracle_query` | Execute remote queries returning sets of rows | Can fetch raw Oracle spatial data as text if needed |
| `oracle_scalar` | Fetch a single scalar value from Oracle | Can retrieve computed SRIDs or metadata |
| `oracle_call` | Call remote functions, including DML-modifying ones | Useful for invoking Oracle Spatial procedures |
| `oracle_exec` | Execute remote PL/SQL blocks | Useful for complex Oracle-side GIS workflows |

For GIS workloads, prefer letting PostGIS perform computations where possible, because those functions operate on native PostGIS geometry objects.

**Section sources**
- [README.oracle_fdw:1-120](file://README.oracle_fdw#L1-L120)

## Dependency Analysis
The GIS layer depends on several internal interfaces:

```mermaid
graph LR
    GIS["oracle_gis.c"] --> FDWHDR["oracle_fdw.h"]
    GIS --> UTILS["oracle_utils.c"]
    GIS --> ORACLE_CAPI["Oracle OCI"]
    FDWCORE["oracle_fdw.c"] --> GIS
    FDWCORE --> UTILS
    TESTSQL["sql/oracle_gis.sql"] --> EXPECTED["expected/oracle_gis.out"]
```

Key dependencies:
- `oracle_fdw.h` defines `ora_geometry`, error codes, and exported GIS functions.
- `oracle_utils.c` manages OCI environments, sessions, and connection caching.
- `oracle_fdw.c` integrates PostGIS detection and uses GIS routines for geometry columns.
- The SQL test and expected output demonstrate end-to-end behavior.

**Diagram sources**
- [oracle_gis.c:1-145](file://oracle_gis.c#L1-L145)
- [oracle_fdw.h:200-317](file://oracle_fdw.h#L200-L317)
- [oracle_fdw.c:7945-7988](file://oracle_fdw.c#L7945-L7988)
- [oracle_utils.c:1-120](file://oracle_utils.c#L1-L120)
- [sql/oracle_gis.sql:1-56](file://sql/oracle_gis.sql#L1-L56)
- [expected/oracle_gis.out:1-78](file://expected/oracle_gis.out#L1-L78)

**Section sources**
- [oracle_fdw.h:200-317](file://oracle_fdw.h#L200-L317)
- [oracle_fdw.c:7945-7988](file://oracle_fdw.c#L7945-L7988)
- [oracle_utils.c:1-120](file://oracle_utils.c#L1-L120)
- [oracle_gis.c:1-145](file://oracle_gis.c#L1-L145)

## Performance Considerations

### Large Geometry Datasets
- **Conversion cost:** Every geometry value crossing the PostgreSQL-Oracle boundary is converted between EWKB and `SDO_GEOMETRY`. Large or complex polygons and multi-part geometries increase CPU and memory usage on both sides.
- **Unpacking overhead:** Converting from Oracle to PostGIS may unpack `SDO_ELEM_INFO` and `SDO_ORDINATES` into temporary arrays. Subsequent conversions reuse the unpacked data until freed.
- **Remote execution vs local computation:** Pushing spatial predicates to Oracle can reduce data transfer, but oracle_fdw’s GIS conversion operates on full geometry values. Use Oracle Spatial functions through `oracle_query` or `oracle_call` when you need server-side filtering, then transfer only filtered or summarized results.
- **Dynamic query buffers:** The dynamic query path limits per-value buffer sizes and total prefetch buffers, which helps avoid unbounded memory growth for large result sets.

### Memory Usage Patterns
- Geometry allocation uses OCI transaction-scoped objects. `oracleGeometryAlloc` creates an `SDO_GEOMETRY` whose lifetime is tied to the transaction context.
- Unpacked element info and ordinate arrays are allocated separately and freed when no longer needed, such as after EWKB generation.
- The SRID map is loaded once and kept in process memory.

### Indexing Strategies
- The extension does not create or manage PostGIS spatial indexes automatically. A PostGIS spatial index on a foreign table cannot accelerate remote scans unless the underlying Oracle table also has appropriate spatial indexes and the query planner can push down conditions accordingly.
- Recommended strategy:
  - Create spatial indexes on the Oracle table for commonly filtered columns.
  - Add restrictive `WHERE` clauses so Oracle performs filtering.
  - Use PostGIS functions locally only on the smaller set of rows returned from Oracle.
  - Avoid transferring extremely large geometries unless necessary; consider pre-aggregating or simplifying on the Oracle side when appropriate.

### Query Optimization Tips
- Prefer Oracle-side filtering for coarse selection, especially when Oracle has spatial indexes.
- Keep geometry complexity reasonable; simplify or clip geometries before transfer when possible.
- Use `st_srid` and other lightweight PostGIS functions after retrieval rather than relying on Oracle-only transformations.
- Monitor EXPLAIN plans and Oracle execution plans to confirm whether filtering happens remotely.

[No sources needed since this section provides general guidance based on the observed conversion architecture]

## Troubleshooting Guide

### Common Errors and Causes
| Symptom | Likely Cause | Recommended Action |
|---|---|---|
| Error converting geometry to `SDO_GEOMETRY`: empty point is not supported | Attempting to insert an empty point geometry | Use a valid non-empty point or handle the condition before insertion |
| Error converting geometry to `SDO_GEOMETRY`: empty polygon is not supported | Attempting to insert an empty polygon or an empty subring | Replace with a valid polygon or filter the row |
| Error converting geometry to `SDO_GEOMETRY`: measure dimension only supported for two-dimensional geometries | Using a four-dimensional geometry such as `POINT ZM` | Remove the measure dimension or use a supported measured two-dimensional geometry |
| Error converting SDO_GEOMETRY to geometry: unsupported etype X with interpretation Y | Oracle `SDO_ELEM_INFO` contains an element type or interpretation not handled by the conversion layer | Inspect the Oracle geometry and normalize it to supported types |
| Error converting SDO_GEOMETRY to geometry: geometry type COLLECTION not supported | Oracle geometry uses a collection type | Convert to supported primitives such as multipoint, multiline, or multipolygon |
| Error converting SDO_GEOMETRY to geometry: geometry type SOLID not supported | Oracle geometry uses a solid type | Simplify or convert to supported planar geometries |
| Error converting SDO_GEOMETRY to geometry: geometry type MULTISOLID not supported | Oracle geometry uses a multisolid type | Simplify or convert to supported planar geometries |
| Error converting SDO_GEOMETRY to geometry: four-dimensional geometries are unsupported | Oracle geometry has more dimensions than supported | Reduce to two or three dimensions compatible with the measure model |
| Error converting geometry to SDO_GEOMETRY: geodetic not supported | Input geometry is geodetic | Convert to a projected or non-geodetic representation |
| Error converting geometry to SDO_GEOMETRY: measure dimension must be "0" or "3" | Invalid measure dimension configuration | Normalize the geometry before sending to Oracle |
| Error converting SDO_GEOMETRY to geometry: point with SDO_INTERPRETATION different from 1 is not supported | Nonstandard point interpretation | Normalize the Oracle geometry to standard interpretation |
| Error converting SDO_GEOMETRY to geometry: null point coordinates not supported | Point has missing coordinates | Supply complete coordinates or filter the row |

**Section sources**
- [expected/oracle_gis.out:34-46](file://expected/oracle_gis.out#L34-L46)
- [oracle_gis.c:714-785](file://oracle_gis.c#L714-L785)
- [oracle_gis.c:920-1296](file://oracle_gis.c#L920-L1296)

### Diagnostic Checks
- Verify that the PostGIS extension is installed before creating geometry foreign tables. The test script recreates the connection after `CREATE EXTENSION postgis` so the FDW can detect PostGIS.
- Confirm that the foreign table column is declared as PostGIS `geometry`, not a generic text or binary type.
- Check the Oracle table column type for `MDSYS.SDO_GEOMETRY`.
- Inspect the SRID values and ensure they match your intended coordinate systems; use the `srid.map` file if Oracle SRIDs differ from PostGIS EPSG identifiers.
- Use `st_srid` and `st_astext` to inspect the resulting geometry and coordinate reference system.

**Section sources**
- [sql/oracle_gis.sql:1-12](file://sql/oracle_gis.sql#L1-L12)
- [expected/oracle_gis.out:1-12](file://expected/oracle_gis.out#L1-L12)
- [oracle_fdw.c:7945-7988](file://oracle_fdw.c#L7945-L7988)

## Compatibility Requirements

### PostGIS Requirements
- PostGIS must be installed for the `geometry` foreign table column to be recognized.
- The FDW detects PostGIS at runtime by looking up the `geometry` output function OID.
- Once detected, the FDW binds geometry columns to `SDO_GEOMETRY` and uses PostGIS functions for local spatial operations.

### Oracle Spatial Requirements
- The remote Oracle database must expose `MDSYS.SDO_GEOMETRY`.
- Only a subset of `SDO_GEOMETRY` is supported by the conversion layer; unsupported types, dimensions, and interpretations cause errors.
- SRID translation relies on the optional `srid.map` file in the extension’s share directory.

### Version and Environment Notes
- The fork documentation references specific PostgreSQL, oracle_fdw, Oracle Database, and Oracle Instant Client versions used during testing.
- Connection environment variables such as `TWO_TASK`, `ORACLE_HOME`, and `ORACLE_SID` must be configured so the PostgreSQL process can establish Oracle connections.
- The extension supports OCI object handles and transaction-scoped geometry allocation.

**Section sources**
- [README.oracle_fdw:1-60](file://README.oracle_fdw#L1-L60)
- [oracle_fdw.c:7945-7988](file://oracle_fdw.c#L7945-L7988)
- [oracle_gis.c:201-357](file://oracle_gis.c#L201-L357)

## Conclusion
The oracle_fdw extension provides a focused and explicit bridge between PostGIS `geometry` and Oracle `SDO_GEOMETRY`. It does not introduce custom GIS SQL functions; instead, it enables PostGIS to operate over Oracle spatial data through automatic EWKB conversion, SRID mapping, and strict validation. Users should expect robust error reporting for unsupported geometry kinds, empty or degenerate shapes, four-dimensional and geodetic configurations, and unusual `SDO_ELEM_INFO` structures. For large datasets, the most important optimization strategies are minimizing transferred geometry complexity, leveraging Oracle-side filtering and indexes, and performing heavy PostGIS computations locally only on reduced result sets.