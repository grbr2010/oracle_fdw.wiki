# GIS and Spatial Support

<cite>
**Referenced Files in This Document**
- [oracle_gis.c](file://oracle_gis.c)
- [sql/oracle_gis.sql](file://sql/oracle_gis.sql)
- [expected/oracle_gis.out](file://expected/oracle_gis.out)
- [README.oracle_fdw](file://README.oracle_fdw)
- [doc/usage-examples.md](file://doc/usage-examples.md)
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
This document explains the GIS and spatial support provided by oracle_fdw for PostGIS integration. It focuses on how Oracle `MDSYS.SDO_GEOMETRY` values are converted to and from PostGIS `geometry` values, including coordinate reference system handling, supported geometry types, conversion algorithms, configuration options, example workflows, limitations, and performance considerations.

The implementation is centered around a dedicated C module that converts between EWKB and SDO_GEOMETRY, with SQL extension scripts defining test behavior and the main README documenting user-facing capabilities such as SRID mapping and type availability.

## Project Structure
The relevant files for GIS and spatial support are:

| File | Purpose |
|---|---|
| `oracle_gis.c` | Core C implementation of PostGIS-to-Oracle SDO_GEOMETRY conversion, SRID mapping, dimension and measure handling, and memory management |
| `sql/oracle_gis.sql` | Test setup script creating a PostGIS-enabled foreign table and inserting sample geometry rows |
| `expected/oracle_gis.out` | Expected regression output showing supported inputs, rejected empty geometries, rejected four-dimensional ZM geometries, and SELECT/UPDATE RETURNING results |
| `README.oracle_fdw` | User documentation describing available data types, supported geometry types, SRID mapping via `srid.map`, and NULL SRID behavior |
| `doc/usage-examples.md` | General oracle_fdw usage examples; included here to clarify that GIS features are part of the same extension ecosystem |

```mermaid
graph TB
    Client["PostgreSQL Client"] --> FDW["oracle_fdw Extension"]
    FDW --> GIS["oracle_gis.c<br/>EWKB ↔ SDO_GEOMETRY"]
    GIS --> OCI["Oracle Client API"]
    GIS --> Share["Share Directory<br/>srid.map"]
    FDW --> ForeignTable["Foreign Table<br/>geometry column"]
    ForeignTable --> OracleServer["Oracle Server<br/>MDSYS.SDO_GEOMETRY"]
```

**Diagram sources**
- [oracle_gis.c:1-120](file://oracle_gis.c#L1-L120)
- [README.oracle_fdw:790-944](file://README.oracle_fdw#L790-L944)

**Section sources**
- [oracle_gis.c:1-120](file://oracle_gis.c#L1-L120)
- [README.oracle_fdw:790-944](file://README.oracle_fdw#L790-L944)

## Core Components
The GIS subsystem provides two-way conversion between PostGIS EWKB and Oracle SDO_GEOMETRY:

- **PostGIS to Oracle**: Converts EWKB into an OCI-managed `MDSYS.SDO_GEOMETRY` object, including SRID mapping, dimension detection, and measure flag handling.
- **Oracle to PostGIS**: Reads an existing `SDO_GEOMETRY`, unpacks element info and ordinates, validates supported types, computes EWKB length, and serializes EWKB back to PostgreSQL.

Key responsibilities:

| Component | Responsibility |
|---|---|
| `oracleEWKBToGeom` | Builds an `ora_geometry` wrapper around an OCI `SDO_GEOMETRY` from EWKB input |
| `oracleGetEWKBLen` | Computes required EWKB buffer size for an existing `SDO_GEOMETRY` |
| `oracleFillEWKB` | Serializes an `SDO_GEOMETRY` into an EWKB buffer |
| `epsgFromOracle` / `epsgToOracle` | Maps Oracle SRIDs to PostGIS SRIDs using an optional `srid.map` file |
| `setType` | Determines target Oracle geometry type from EWKB WKB type |
| `setSridAndFlags` | Writes SRID and flags, detecting 2D/3D/measured/geodetic cases |
| Geometry writers | `setPoint`, `setLine`, `setPolygon`, `setMultiPoint`, `setMultiLine`, `setMultiPolygon` |
| Geometry readers | `ewkbPointLen/Fill`, `ewkbLineLen/Fill`, `ewkbPolygonLen/Fill`, `ewkbMultiPointLen/Fill`, `ewkbMultiLineLen/Fill`, `ewkbMultiPolygonLen/Fill` |
| Unpacker | `unpack` flattens SDO collections into internal arrays for processing |
| Memory helpers | `oracleGeometryAlloc`, `oracleGeometryFree`, `appendElemInfo`, `appendCoord` |

**Section sources**
- [oracle_gis.c:201-600](file://oracle_gis.c#L201-L600)
- [oracle_gis.c:601-1000](file://oracle_gis.c#L601-L1000)
- [oracle_gis.c:1001-1508](file://oracle_gis.c#L1001-L1508)

## Architecture Overview
The spatial conversion pipeline has two directions.

### PostGIS `geometry` → Oracle `SDO_GEOMETRY`

```mermaid
flowchart TD
    Start["PostGIS EWKB Input"] --> Header["Parse EWKB header<br/>SRID + flags"]
    Header --> MapSRID["Map PostGIS SRID to Oracle SRID<br/>epsgToOracle()"]
    MapSRID --> SetType["Determine Oracle gtype<br/>setType()"]
    SetType --> ValidateDim{"Supported dimension?"}
    ValidateDim -->|No| Error["Reject unsupported dimension or geodetic"]
    ValidateDim -->|Yes| Dispatch["Dispatch by WKB type"]
    Dispatch --> Point["setPoint()"]
    Dispatch --> Line["setLine()"]
    Dispatch --> Polygon["setPolygon()"]
    Dispatch --> MultiPoint["setMultiPoint()"]
    Dispatch --> MultiLine["setMultiLine()"]
    Dispatch --> MultiPolygon["setMultiPolygon()"]
    Point --> Done["OCI SDO_GEOMETRY Object"]
    Line --> Done
    Polygon --> Done
    MultiPoint --> Done
    MultiLine --> Done
    MultiPolygon --> Done
    Error --> Done
```

**Diagram sources**
- [oracle_gis.c:201-600](file://oracle_gis.c#L201-L600)
- [oracle_gis.c:601-1000](file://oracle_gis.c#L601-L1000)

### Oracle `SDO_GEOMETRY` → PostGIS `geometry`

```mermaid
flowchart TD
    Start["Oracle SDO_GEOMETRY"] --> CheckNull{"Atomic NULL?"}
    CheckNull -->|Yes| NullReturn["Return zero-length EWKB"]
    CheckNull -->|No| Unpack["Unpack elem_info + ordinates<br/>unpack()"]
    Unpack --> TypeCheck["Validate etype and interpretation"]
    TypeCheck --> ComputeType["Compute EWKB type<br/>ewkbType()"]
    ComputeType --> ComputeLen["Compute EWKB length<br/>oracleGetEWKBLen()"]
    ComputeLen --> Serialize["Serialize EWKB<br/>oracleFillEWKB()"]
    Serialize --> ReadSRID["Read Oracle SRID<br/>epsgFromOracle()"]
    ReadSRID --> PostGIS["PostGIS geometry value"]
```

**Diagram sources**
- [oracle_gis.c:201-600](file://oracle_gis.c#L201-L600)
- [oracle_gis.c:601-1000](file://oracle_gis.c#L601-L1000)
- [oracle_gis.c:1001-1508](file://oracle_gis.c#L1001-L1508)

## Detailed Component Analysis

### PostGIS Installation and Foreign Table Setup
GIS support requires the PostGIS extension. The test script creates a foreign table whose geometry column maps to an Oracle table containing `MDSYS.SDO_GEOMETRY`.

Key setup steps shown in the test script:

1. Install the PostGIS extension.
2. Reconnect so oracle_fdw recognizes PostGIS.
3. Create a foreign table with a `geometry` column.
4. Insert sample points, lines, polygons, multi-geometries, and measured geometries.
5. Exercise UPDATE with RETURNING.

The expected output demonstrates:

- Basic SELECT of SRID and WKT through PostGIS functions.
- INSERT of multiple geometry variants.
- Rejection of empty point and empty polygon updates.
- Rejection of four-dimensional ZM geometries.
- Successful round-trip for supported 2D and 3D geometries.

**Section sources**
- [sql/oracle_gis.sql:1-56](file://sql/oracle_gis.sql#L1-L56)
- [expected/oracle_gis.out:1-78](file://expected/oracle_gis.out#L1-L78)

### Coordinate Reference System Handling and SRID Preservation
SRID handling follows these rules:

- Oracle SRID 0 corresponds to PostGIS SRID 0.
- NULL Oracle SRID is treated as 0 when writing to Oracle.
- An optional `srid.map` file in the PostgreSQL share directory maps arbitrary Oracle SRIDs to PostGIS SRIDs.
- The map is loaded lazily on first use.
- Each line contains two unsigned integers: Oracle SRID and PostGIS SRID.
- The map is searched linearly; it should be kept small for performance.
- If no mapping exists, the SRID is passed through unchanged.

Conversion functions:

| Function | Direction | Behavior |
|---|---|---|
| `epsgToOracle` | PostGIS → Oracle | Looks up PostGIS SRID in the map and returns the matching Oracle SRID |
| `epsgFromOracle` | Oracle → PostGIS | Looks up Oracle SRID in the map and returns the matching PostGIS SRID |
| `ewkbSrid` | Oracle → PostGIS | Returns mapped SRID for reading SDO_GEOMETRY |
| `setSridAndFlags` | PostGIS → Oracle | Applies mapped SRID when constructing SDO_GEOMETRY |

Important constraints:

- The map must not contain SRID 0.
- Both sides of each mapping must fit in an unsigned 32-bit integer.
- Invalid syntax, missing file entries, or malformed lines cause errors during map initialization.

```mermaid
flowchart TD
    Start["SRID Conversion Request"] --> HasMap{"srid_map initialized?"}
    HasMap -->|No| Init["initSRIDMap()<br/>read srid.map"]
    HasMap -->|Yes| Lookup["Linear search in mapEntry[]"]
    Init --> Lookup
    Lookup --> Found{"Mapping found?"}
    Found -->|Yes| Mapped["Return mapped SRID"]
    Found -->|No| PassThrough["Return original SRID"]
```

**Diagram sources**
- [oracle_gis.c:201-420](file://oracle_gis.c#L201-L420)

**Section sources**
- [oracle_gis.c:201-420](file://oracle_gis.c#L201-L420)
- [README.oracle_fdw:933-944](file://README.oracle_fdw#L933-L944)

### Supported Geometry Types and Conversion Algorithms
The implementation supports these PostGIS geometry types:

| PostGIS Type | Oracle SDO_GEOMETRY Mapping | Notes |
|---|---|---|
| `POINT` | `gtype % 100 == 1` | Stored either in `sdo_point` or in `sdo_ordinates` depending on representation |
| `LINESTRING` | `gtype % 100 == 2` | Requires at least one coordinate pair |
| `POLYGON` | `gtype % 100 == 3` | Exterior ring uses etype 1003; interior rings use etype 2003 |
| `MULTIPOINT` | `gtype % 100 == 5` | Collection of non-empty points |
| `MULTILINESTRING` | `gtype % 100 == 6` | Collection of linestrings |
| `MULTIPOLYGON` | `gtype % 100 == 7` | Collection of polygons |

Unsupported Oracle collection types include:

- Oracle `COLLECTION`
- Oracle `SOLID`
- Oracle `MULTISOLID`

Unsupported PostGIS types explicitly rejected include:

- `COLLECTION`
- `CIRCSTRING`
- `COMPOUND`
- `CURVEPOLY`
- `MULTICURVE`
- `MULTISURFACE`
- `POLYHEDRALSURFACE`
- `TRIANGLE`
- `TIN`

#### Dimension and Measure Rules

| Case | Oracle Interpretation | PostGIS Interpretation | Behavior |
|---|---|---|---|
| 2D | `gtype / 1000 == 2` | 2D | Supported |
| 3D | `gtype / 1000 == 3` | 3D | Supported |
| Measured 2D | `gtype / 1000 == 3` with measure flag | 2D with measure | Supported; measure is stored as third coordinate |
| 4D ZM | Any case producing four dimensions | 4D | Explicitly rejected |
| Geodetic | EWKB geodetic flag set | Geodetic | Explicitly rejected |

#### Point Conversion Algorithm
When converting EWKB to SDO_GEOMETRY:

1. The EWKB header is parsed to determine SRID and flags.
2. The WKB type determines the Oracle geometry type.
3. For points, coordinates may come from `sdo_point` or from ordinates.
4. Empty points are rejected.
5. Null coordinates are rejected.
6. A 3D point includes Z if the dimension indicates three dimensions.

When converting SDO_GEOMETRY to EWKB:

1. The code checks whether the point is represented by `sdo_point` or by ordinates.
2. If both `sdo_elem_info` and `sdo_ordinates` are NULL, it fails because a point needs one valid representation.
3. If ordinates are used, the offset, etype, and interpretation are validated.
4. Coordinates are copied into EWKB order X, Y, and optionally Z.

#### Line Conversion Algorithm
A linestring is a sequence of coordinate pairs.

- Empty linestrings are rejected.
- Element info records the start index and etype 2.
- Ordinate values are appended sequentially.

#### Polygon Conversion Algorithm
A polygon consists of one exterior ring and zero or more interior rings.

- Empty polygons are rejected.
- The number of rings is derived from element info entries.
- Exterior rings use etype 1003.
- Interior rings use etype 2003.
- All rings use straight-line interpretation.
- Ordinate values are written in ring order.

#### Multi-Geometry Conversion Algorithm
Multi-geometries are handled by iterating over sub-elements:

- `MULTIPOINT`: each sub-element must be a non-empty point.
- `MULTILINESTRING`: delegates to linestring conversion per line.
- `MULTIPOLYGON`: delegates to polygon conversion per polygon.

Padding rules for EWKB polygon and multipolygon serialization are handled explicitly because Oracle’s ring layout can require even padding.

```mermaid
flowchart TD
    Start["SDO_GEOMETRY to EWKB"] --> Unpack["unpack()<br/>flatten elem_info + ordinates"]
    Unpack --> Validate["Validate etype + interpretation"]
    Validate --> Classify["Classify as point/line/polygon/multi"]
    Classify --> PointCase{"Point?"}
    PointCase -->|Yes| PointPath["Write point coordinates"]
    PointCase -->|No| LineCase{"Linestring?"}
    LineCase -->|Yes| LinePath["Write linestring coordinates"]
    LineCase -->|No| PolyCase{"Polygon?"}
    PolyCase -->|Yes| PolyPath["Write exterior + interior rings"]
    PolyCase -->|No| MultiPath["Iterate sub-geometries"]
    PointPath --> End["EWKB Buffer"]
    LinePath --> End
    PolyPath --> End
    MultiPath --> End
```

**Diagram sources**
- [oracle_gis.c:601-1000](file://oracle_gis.c#L601-L1000)
- [oracle_gis.c:1001-1508](file://oracle_gis.c#L1001-L1508)

**Section sources**
- [oracle_gis.c:601-1000](file://oracle_gis.c#L601-L1000)
- [oracle_gis.c:1001-1508](file://oracle_gis.c#L1001-L1508)
- [README.oracle_fdw:933-944](file://README.oracle_fdw#L933-L944)

### Configuration Options for GIS Support
GIS-related configuration is primarily driven by PostGIS availability and the optional SRID map file.

| Option / Requirement | Scope | Behavior |
|---|---|---|
| `CREATE EXTENSION postgis` | Session/database | Enables the `geometry` data type for foreign tables |
| Reconnect after installing PostGIS | Session | Ensures oracle_fdw recognizes PostGIS before creating foreign tables |
| `srid.map` in PostgreSQL share directory | Process lifetime | Provides Oracle-to-PostGIS SRID mappings |
| Geometry column declaration | Foreign table definition | Declares a column as `geometry` to map to `MDSYS.SDO_GEOMETRY` |

The README documents that:

- The `geometry` data type is only available when PostGIS is installed.
- Supported types are POINT, LINE, POLYGON, MULTIPOINT, MULTILINE, and MULTIPOLYGON in two and three dimensions.
- Empty PostGIS geometries are not supported because they have no equivalent in Oracle Spatial.
- NULL Oracle SRID is converted to 0 and vice versa.
- Custom SRID mappings are configured through `srid.map`.

**Section sources**
- [README.oracle_fdw:930-944](file://README.oracle_fdw#L930-L944)
- [sql/oracle_gis.sql:1-20](file://sql/oracle_gis.sql#L1-L20)

### Examples of Spatial Data Import, Transformations, and Queries
The test script demonstrates the following workflow:

1. Create a PostGIS-enabled foreign table backed by an Oracle table named `GIS`.
2. Delete existing rows.
3. Insert:
   - A projected point.
   - A linestring.
   - A 3D point.
   - A null geometry.
   - A multipolygon with multiple shells.
   - A polygon with a hole.
   - A multiline string.
   - A complex multipolygon.
   - A measured point.
   - A measured polygon.
4. Update to an empty point and an empty multipolygon; both fail.
5. Attempt a four-dimensional ZM update; this fails.
6. Select SRID and WKT using PostGIS functions.
7. Use UPDATE with RETURNING to verify round-trip behavior.

These examples show:

- How PostGIS WKT with SRID prefixes is accepted.
- How SRID values appear in query results.
- Which geometry shapes are successfully imported.
- Which invalid or unsupported shapes are rejected.

For broader oracle_fdw usage, the usage examples document general server setup, foreign servers, user mappings, and remote execution functions. GIS functionality builds on top of the same extension infrastructure.

**Section sources**
- [sql/oracle_gis.sql:1-56](file://sql/oracle_gis.sql#L1-L56)
- [expected/oracle_gis.out:1-78](file://expected/oracle_gis.out#L1-L78)
- [doc/usage-examples.md:1-40](file://doc/usage-examples.md#L1-L40)

### Spatial Query Optimization, Index Usage, and Predicate Pushdown
The documented capabilities of oracle_fdw include pushdown of WHERE conditions and required columns, along with comprehensive EXPLAIN support. However, the GIS-specific source does not implement special spatial predicate pushdown beyond standard Oracle spatial operators being evaluated by Oracle when possible.

Practical implications:

- Non-spatial predicates on foreign tables may be pushed down according to general oracle_fdw behavior.
- Spatial predicates applied to `geometry` columns are typically processed by Oracle when the Oracle side supports them.
- PostGIS functions operating on the returned geometry run locally in PostgreSQL unless the query is rewritten to call Oracle spatial functions directly.
- There is no explicit optimizer hook or custom planner logic visible in the GIS module for spatial predicate pushdown.

Recommended approach:

- Prefer Oracle spatial functions when you need server-side spatial filtering.
- Use local PostGIS functions for analysis after retrieving necessary rows.
- Combine EXPLAIN output with Oracle-side diagnostics to confirm where spatial work occurs.

**Section sources**
- [README.oracle_fdw:1-20](file://README.oracle_fdw#L1-L20)

### Limitations and Workarounds
The current implementation has clear limitations:

| Limitation | Cause | Workaround |
|---|---|---|
| Empty geometries are rejected | No direct Oracle Spatial equivalent | Pre-filter or replace empty geometries before insertion |
| Four-dimensional ZM geometries are rejected | Oracle dimension handling treats measure as third dimension; four dimensions are explicitly rejected | Store Z separately or drop M/Z before import |
| Geodetic geometries are rejected | Geodetic flag is explicitly rejected | Reproject to a non-geodetic CRS before import |
| Many PostGIS geometry types are unsupported | Only basic planar primitives are implemented | Convert to supported types or store metadata separately |
| SRID mapping relies on a manual map file | No built-in EPSG registry lookup | Maintain a small, accurate `srid.map` file |
| Linear SRID lookup can be slow | Map is scanned sequentially | Keep `srid.map` small and ordered by frequently used SRIDs |

Error messages exposed by the tests confirm several of these restrictions, including empty point, empty polygon, measure-only-dimension-for-two-dimensional-geometries, and generic unsupported geometry type errors.

**Section sources**
- [expected/oracle_gis.out:35-58](file://expected/oracle_gis.out#L35-L58)
- [oracle_gis.c:601-1000](file://oracle_gis.c#L601-L1000)
- [oracle_gis.c:1001-1508](file://oracle_gis.c#L1001-L1508)
- [README.oracle_fdw:933-944](file://README.oracle_fdw#L933-L944)

### Performance Considerations for Large Spatial Datasets and Memory Management
Performance characteristics of the GIS layer are shaped by data conversion, OCI calls, and SRID mapping:

| Area | Behavior | Guidance |
|---|---|---|
| SRID mapping | Lazy initialization and linear scan | Keep `srid.map` small; avoid thousands of mappings |
| Geometry unpacking | `unpack()` copies ordinates and element info into internal arrays | Avoid repeatedly unpacking very large geometries unnecessarily |
| EWKB serialization | Length calculation and buffer writing are separate steps | Allocate exact buffer sizes using `oracleGetEWKBLen` |
| OCI memory management | Geometry objects are allocated in transaction duration; freed explicitly | Call appropriate free routines and avoid long-lived geometry handles |
| Large multi-geometries | Multipolygon serialization computes polygon counts and padding explicitly | Expect higher CPU and memory usage for complex multipolygons |
| Batch operations | Conversions happen per geometry | Use batch inserts and avoid unnecessary per-row transformations in PostgreSQL |

Memory-related routines:

- `oracleGeometryAlloc` allocates an OCI-managed `SDO_GEOMETRY` object and initializes its indicator as atomic NULL.
- `oracleGeometryFree` frees either the top-level object or the indicator depending on null state.
- `unpack` allocates internal arrays for flattened element info and coordinates.
- `freeUnpacked` releases those arrays and resets counters.

```mermaid
classDiagram
    class OraGeometry {
        +geometry
        +indicator
        +num_elems
        +elem
        +num_coords
        +coord
    }

    class OracleSession {
        +envp
        +connp
    }

    class SRIDMap {
        +from
        +to
    }

    OraGeometry --> OracleSession : "uses"
    SRIDMap --> OraGeometry : "maps SRID during conversion"
```

**Diagram sources**
- [oracle_gis.c:1-120](file://oracle_gis.c#L1-L120)
- [oracle_gis.c:601-720](file://oracle_gis.c#L601-L720)

**Section sources**
- [oracle_gis.c:201-420](file://oracle_gis.c#L201-L420)
- [oracle_gis.c:601-720](file://oracle_gis.c#L601-L720)
- [oracle_gis.c:1400-1508](file://oracle_gis.c#L1400-L1508)

## Dependency Analysis
The GIS module depends on:

- PostGIS for the `geometry` type and related SQL functions.
- Oracle client libraries through OCI for `SDO_GEOMETRY` allocation, collection access, and error handling.
- The PostgreSQL extension framework for allocation helpers and error reporting.
- The filesystem for loading `srid.map`.

```mermaid
graph LR
    PostGIS["PostGIS Extension"] --> GeometryType["geometry Type"]
    GeometryType --> ForeignTable["Foreign Table Column"]
    ForeignTable --> GISModule["oracle_gis.c"]
    GISModule --> OCILib["Oracle Client Library"]
    GISModule --> FS["Filesystem<br/>srid.map"]
    GISModule --> PGExtension["PostgreSQL Extension Framework"]
```

**Diagram sources**
- [oracle_gis.c:1-120](file://oracle_gis.c#L1-L120)
- [README.oracle_fdw:790-944](file://README.oracle_fdw#L790-L944)

**Section sources**
- [oracle_gis.c:1-120](file://oracle_gis.c#L1-L120)
- [README.oracle_fdw:790-944](file://README.oracle_fdw#L790-L944)

## Performance Considerations
- **Small SRID map**: Because SRID lookups are linear, keep the file short and focused on frequently used mappings.
- **Avoid unsupported types**: Reject or convert unsupported geometry types early to reduce conversion failures.
- **Prefer 2D and 3D**: Measured 2D is supported, but 4D ZM is rejected; plan data models accordingly.
- **Use Oracle spatial functions for filtering**: Let Oracle evaluate spatial predicates when possible instead of fetching all geometries for local PostGIS analysis.
- **Monitor memory usage**: Large multipolygons and many ordinates increase temporary allocations during unpacking and serialization.
- **Use EXPLAIN**: Rely on oracle_fdw’s EXPLAIN support to understand which parts of a query are executed remotely versus locally.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and their causes:

| Symptom | Likely Cause | Resolution |
|---|---|---|
| `error converting geometry to SDO_GEOMETRY: empty point is not supported` | PostGIS empty point cannot be represented in Oracle Spatial | Replace or filter out empty points before insert |
| `error converting geometry to SDO_GEOMETRY: empty polygon is not supported` | PostGIS empty polygon has no Oracle equivalent | Remove holes or entire empty polygons before import |
| `error converting geometry to SDO_GEOMETRY: measure dimension only supported for two-dimensional geometries` | Attempted ZM or invalid measure dimension | Drop Z or M; keep measure only for 2D |
| `error converting geometry to SDO_GEOMETRY: geodetic not supported` | EWKB geodetic flag set | Reproject to a projected CRS before import |
| `error converting SDO_GEOMETRY to geometry: unexpected geometry type` | Oracle geometry type outside supported range | Inspect the source Oracle data and normalize unsupported types |
| `error converting SDO_GEOMETRY to geometry: unsupported etype ...` | Oracle element type or interpretation not supported | Clean or transform source data before import |
| `cannot open file "srid.map"` | Missing or unreadable SRID map file | Create the file in the PostgreSQL share directory with correct permissions |
| `syntax error in file "srid.map"` | Malformed mapping entry | Fix line format to two non-zero unsigned integers |

Diagnostic hints:

- Verify PostGIS is installed and recognized by reconnecting after installation.
- Confirm the foreign table declares the geometry column correctly.
- Inspect Oracle source data for SRID values and geometry types.
- Use small test datasets to isolate conversion problems.
- Review expected regression output to compare against known-good behavior.

**Section sources**
- [expected/oracle_gis.out:35-58](file://expected/oracle_gis.out#L35-L58)
- [oracle_gis.c:601-1000](file://oracle_gis.c#L601-L1000)
- [oracle_gis.c:1001-1508](file://oracle_gis.c#L1001-L1508)
- [sql/oracle_gis.sql:1-20](file://sql/oracle_gis.sql#L1-L20)

## Conclusion
oracle_fdw’s GIS support provides a focused bridge between PostGIS `geometry` and Oracle `MDSYS.SDO_GEOMETRY`. It supports common planar geometry types in two and three dimensions, preserves SRIDs through a manual mapping file, and enforces strict validation for dimensions, measures, empties, and geometry kinds. Users should design data models around supported types, maintain a small SRID map, prefer Oracle-side spatial filtering when possible, and use PostGIS functions locally for analysis after retrieval. The test suite and expected output define the current boundaries of supported behavior and provide a reliable reference for troubleshooting and regression testing.

[No sources needed since this section summarizes without analyzing specific files]