# Module: SOFIMSHA — Element-Based Mesh Generation, Import and Export

## Purpose

SOFIMSHA creates the finite element system directly from nodes and elements: beams, trusses, cables, shells, solids, springs and supports. It is also used to extend, modify, copy, extrude, import or export an existing system. The result is stored in the database in the same form as a system from SOFIMSHC.

Sources: `sofimsha.err` (header version 250370) for syntax; SOFiMSHA Manual 2026, Service Pack 2026-6, for meanings and rules.

## Load this file when

- the user wants to control node and element numbers directly (regular beams, grids, block meshes, construction stage models),
- springs, bearings, piers, couplings or masses are added to an existing system,
- an existing file contains `+PROG SOFIMSHA`, or
- a mesh is extruded, copied, mirrored, imported or exported.

> **SOFIMSHC remains the default** for new models with structural points, lines and areas, especially slabs and shells with free geometry (see `SOFIMSHC.md`). Use SOFIMSHA for element-based input or as an addition after SOFIMSHC.

## Prerequisites

1. **AQUA** — materials and cross-sections must exist before elements refer to them
2. **SOFIMSHC** — only if an existing system is extended (`SYST REST`)

## Module block template

```
+PROG SOFIMSHA
HEAD <description>

!*!Label System
SYST 3D GDIV 1000 GDIR NEGZ

!*!Label Nodes and Supports
NODE NO 1 X 0.0[m] Y 0.0[m] Z 0.0[m] FIX PPMX

!*!Label Elements
GRP 1 TITL '<group title>'
BEAM NO 1 NA 1 NE 2 NCS 1

END
```

> **Key rules:**
> - `SYST` comes first. Every type except `REST` **deletes the existing system**. After SOFIMSHC always write `SYST REST`.
> - Give `GDIV 1000` and a `GRP` record before the elements. Element numbers are then group · 1000 + number; all later modules need this full number.
> - Always write item names (`NA 1 NE 2`). Positional input depends on hidden positions.
> - Define coordinates and couplings of a node in separate `NODE` records.
> - Vertical beams need an explicit orientation (`KR`).
> - **Keywords for `NO`** (`MESH`, `IMSH`, `FIT`, `FITL`, `PROP`, `QGRP` …) and the literals of `NODE FIX`, `BOUN TYPE`, `BSEC SPEC`, `TRAN PROP` and `EXTR FROM` are defined in the manual. The `.err` file accepts literals there but lists them only for `NODE`.
> - Unit annotations are possible only where the parameter table shows a unit. See the Unit Summary for springs and beddings.
> - **Loads:** these systems have no structural lines. In SOFILOAD use `LINE REF BGRP NO <group>` (uniform on all beams of the group), `LINE REF AUTO` with coordinates, or `POIN REF NODE`. `REF SLN` does not work here.
> - The syntax for generated numbers is `(start end increment)` for the first item and `(start increment)` for the others.

## Commands

| Command | Purpose |
|---------|---------|
| `SYST` | Global System Definition |
| `CTRL` | Control of the Generation |
| `GRP` | Group Control |
| `NODE` | Nodes, Supports and Constraints |
| `EDGE` | Edge Definition |
| `KINE` | General Kinematic Dependency |
| `GETN` | Find Node or Element Numbers |
| `TRUS` | Truss Elements |
| `CABL` | Cable Elements |
| `BEAM` | Beam Elements |
| `BSEC` | Beam Sections |
| `QUAD` | Plane Elements (Shells, Slabs, Disks) |
| `BRIC` | Solid Elements |
| `SPRI` | Spring and Damper Elements |
| `BOUN` | Distributed Support |
| `ADDM` | General Matrix Element |
| `FLEX` | General Elastic Support |
| `MASS` | Masses |
| `SBOX` | Geometric Selection |
| `DEL` | Delete Elements |
| `MOD` | Modify Elements |
| `TRAN` | Copy and Transform |
| `MIRR` | Mirror |
| `EXTR` | Extrude |
| `LOFT` | Loft Between Two Meshes |
| `UMSH` | Unstructured Mesh |
| `UBND` | Boundary for UMSH |
| `INTF` | Interface Elements |
| `RSET` | Result Set |
| `EXPO` | Export |
| `IMPO` | Import |
| `ECHO` | Output Control |

> The record `UNIT` (unit set) is accepted, as in every module. The records `IMPD` (data for the generic import) and `damp` (old damper input) are not for new files — use `SPRI` with `DP`, `DT` for dampers.

---

### SYST — Global System Definition

Defines the type of system, the group divisor and the direction of gravity. Enter it once, before any group, node or element.

**Syntax:**
```
SYST TYPE GDIV GDIR FIX XREF YREF ZREF T11 T21 T31 T12 T22 T32 T13 T23 T33
```

| Parameter | Type | Unit | Default | Description |
|-----------|------|------|---------|-------------|
| `TYPE` | enum | — | — | Type of system (required, see table below) |
| `GDIV` | int | — | 0 | Group divisor (see `GRP`). `1000` is a good choice for most models |
| `GDIR` | enum | — | `*` | Direction of gravity (see table below) |
| `FIX` | string | — | — | Support condition applied to every node by default (literals as in `NODE ... FIX`) |
| `XREF` | — | — | — | **not documented — do not use** |
| `YREF` | — | — | — | **not documented — do not use** |
| `ZREF` | — | — | — | **not documented — do not use** |
| `T11` | — | — | — | **not documented — do not use** |
| `T21` | — | — | — | **not documented — do not use** |
| `T31` | — | — | — | **not documented — do not use** |
| `T12` | — | — | — | **not documented — do not use** |
| `T22` | — | — | — | **not documented — do not use** |
| `T32` | — | — | — | **not documented — do not use** |
| `T13` | — | — | — | **not documented — do not use** |
| `T23` | — | — | — | **not documented — do not use** |
| `T33` | — | — | — | **not documented — do not use** |

**TYPE — system type:**

| Value | Meaning |
|-------|---------|
| `3D` | Spatial structure |
| `2D` | Plane frame |
| `2DSS` | Plane stress |
| `2DSN` | Plane strain |
| `2DAX` | Axisymmetric system (rotation axis X) |
| `2DSL` | Girder grid / slab in bending |
| `2DPS` | Prestressed slab (bending and membrane) |
| `SECT` | Cross-section as FE system, any planar coordinate system |
| `POSS` | Cross-section, Y-Z system of the positive face |
| `NEGS` | Cross-section, Y-Z system of the negative face |
| `REST` | **Restart:** keep the existing system and add to it or change it |
| `INIT` | Delete the system but keep the system information |
| `SPAC` | Older name of `3D` (still valid) |
| `FRAM` | Older name: plane frame |
| `PESS` | Older name: plane stress |
| `PAIN` | Older name: plane strain |
| `AXIA` | Older name: axisymmetric |
| `GIRD` | Older name: girder grid |
| `PGIR` | Older name: prestressed slab |
| `WFRA` | As `FRAM`, z-axis against the view direction |
| `WPES` | As `PESS`, z-axis against the view direction |
| `WPAI` | As `PAIN`, z-axis against the view direction |
| `WAXI` | As `AXIA`, z-axis against the view direction |
| `SLAB` | As `GIRD`, z-axis against the view direction |
| `PSLA` | As `PGIR`, z-axis against the view direction |

**GDIR — direction of gravity:**

| Value | Meaning |
|-------|---------|
| `POSX` | Gravity in +X |
| `POSY` | Gravity in +Y |
| `POSZ` | Gravity in +Z (Z axis downwards) |
| `NEGX` | Gravity in −X |
| `NEGY` | Gravity in −Y |
| `NEGZ` | Gravity in −Z (Z axis upwards) |

> **Every `TYPE` except `REST` deletes the existing system.** To add elements to a system from SOFIMSHC, always use `SYST REST`.
> A restart also deletes loads and results by default. `CTRL REST 1` or `CTRL REST 2` limits this.
> In a restart, coordinates of existing nodes, the direction of gravity, the group divisor and group base numbers cannot be changed.
> Use the general types (`3D`, `2D`, `2DSS` …) together with `GDIR` in new files. The older names already contain the orientation of the axes.
> Axisymmetric systems accept only `GDIR POSX` or `NEGX`.
> Further `TYPE` keywords exist only in the `.err` file (`PSOF`, `PLAN`): not documented — do not use.
> Further `GDIR` keywords exist only in the `.err` file (`XX`, `YY`, `ZZ`, `NONE`): not documented — do not use.

**Typical usage:**
```
SYST 3D GDIV 1000 GDIR NEGZ        $ new spatial system, Z axis upwards
SYST REST                          $ restart: extend the existing system
```

---

### CTRL — Control of the Generation

Sets tolerances and options of the mesh generation. A value stays active until it is redefined.

**Syntax:**
```
CTRL OPT VAL V2 V3
```

| Parameter | Type | Unit | Default | Description |
|-----------|------|------|---------|-------------|
| `OPT` | enum | — | `*` | Control option (see table below) |
| `VAL` | float | — | — | Value |
| `V2` | float | — | — | Second value |
| `V3` | float | — | — | Third value |

**OPT — control options:**

| Value | Meaning |
|-------|---------|
| `NODE` | Automatic node numbers start above this number (default 1000) |
| `GTOL` | Tolerance in m within which nodes are merged |
| `SNAP` | Relative tolerance for snapping nodes inside QUAD elements (see `SPRI`) |
| `FIT` | Maximum ratio of the path length of a `FIT` to the direct distance (default 1.571; `0` = check off) |
| `REST` | Deletion of element loads and results in a restart: `0` always, `1` only if elements are generated, `2` only if elements are deleted |
| `CONT` | Bit pattern of the conditions that start a new span or a new continuous beam (default 15; `V2` = maximum kink in degrees, default 45) |
| `EXTR` | Reference number of elements created by `TRAN`/`MIRR`: `0` from `GRP REF`, `1` element number within the group, `2` element number |
| `LOCA` | Default orientation of the local beam axes (see table below) |
| `OCTR` | Additional data in the search tree: `2` QUAD, `3` BRIC elements |
| `LOOP` | Node generation before element generation, as in the old GENF program |
| `SUB` | Number of subdomains for a domain decomposition |
| `PART` | Bit pattern for the subdomain partitioning |
| `OPTI` | Bit pattern for the renumbering of the equations (default 49) |

**VAL — `CTRL LOCA`, default beam axes:**

| Value | Meaning |
|-------|---------|
| `0` | Local z in the direction of gravity; if not possible, local y in the first horizontal axis (default) |
| `1` | Local z in the direction of gravity; if not possible, local z in the first horizontal axis |
| `2` | Local z in global Z; if not possible, local z in global X (IFC convention) |
| `3` | Local z in global Z; if not possible, local z in global Y (old GENF convention) |

> Bits of `CTRL CONT`: `1` node numbers differ, `2` coordinates differ, `4` support in the direction of gravity, `8` change of group, `16` any support, `128` change of section, `256` change of beam number, `512` new sequence at the next beam.
> Leave `OPTI`, `PART` and `SUB` at their defaults unless a solver needs another setting.
> Further `OPT` keywords exist only in the `.err` file (`KNOT`, `HMIN`, `EDGE`): not documented — do not use.

**Typical usage:**
```
CTRL NODE 5000                     $ generated nodes start above 5000
CTRL REST 2                        $ restart: keep loads and results if nothing is deleted
```

---

### GRP — Group Control

Selects the group of all following elements. With a text identifier it defines a secondary group instead.

**Syntax:**
```
GRP NO REF BASE ICS ICE TITL
```

| Parameter | Type | Unit | Default | Description |
|-----------|------|------|---------|-------------|
| `NO` | int/string | — | — | Primary group number 1–999, or identifier of a secondary group (up to 4 characters, in quotes) |
| `REF` | int | — | 0 | Span, reference or sequence number of the following elements |
| `BASE` | int/enum | — | `*` | Base number of the group (only for `GDIV 0`) |
| `ICS` | int | — | — | Construction stage in which the group is activated |
| `ICE` | int | — | — | Construction stage in which the group is deactivated |
| `TITL` | string | — | — | Title of the group (up to 32 characters) |

> **Numbering with `GDIV 1000`:** the group is the integer part of element number / 1000. After `GRP 2`, `BEAM NO 13` becomes beam 2013. Loads, tendons and result output need the full number 2013.
> Without `GRP` record the group follows directly from the element number.
> Group 0 is not suitable for construction stages. Use groups 1–999 for everything that is activated or removed later.
> For construction stages with CSM give every part that is built separately its own primary group. The stages themselves are defined in `CSM GRP`.
> **Secondary groups:** after `GRP 'NAME'`, element records select existing elements instead of creating new ones: `QUAD 'GRP' 'A1'` adds a group, `'&GRP'` intersects, `'!GRP'` subtracts, `'~GRP'` takes the complement. `BEAM 101,-109` selects a range, `QUAD '==' MNO 1` selects by property. An element can belong to several secondary groups.
> Further `BASE` keywords exist only in the `.err` file (`AUTO`): not documented — do not use.

**Typical usage:**
```
GRP 1 TITL 'Superstructure'
GRP 9 TITL 'Piers and bearings'

GRP 'TOPS'                         $ secondary group: all QUADs of groups 1 and 2
  QUAD 'GRP' 1
  QUAD 'GRP' 2
```

---

### NODE — Nodes, Supports and Constraints

Defines nodes, support conditions and kinematic constraints, or generates a sequence of nodes.

**Syntax:**
```
NODE NO X ... Z FIX NR1 ... NR2 NR3 NR4 DX ... DZ PHIX ... PHIZ PHIG NM DIV PROG SLN SAR RC XC ... ZC DXC ... DZC
```

| Parameter | Type | Unit | Default | Description |
|-----------|------|------|---------|-------------|
| `NO` | int/enum | — | — | Node number, or a generation keyword (see table below) |
| `X`…`Z` | float | `[m]` | 0 | Coordinates. For generation keywords: `X` = start node, `Y` = end node, `Z` = increment (`IMSH`) or intermediate node (`MESH`) |
| `FIX` | string | — | `*` | Support condition or constraint (literals see tables below, up to 16 characters) |
| `NR1`…`NR2` | int/enum | — | — | Reference nodes; coordinates are then relative (one reference) or lie on the line NR1–NR2 |
| `NR3` | int/enum | — | — | Third reference node, or keyword for the position on the line NR1–NR2 |
| `NR4` | int/enum | — | — | Fourth reference node (intersection of NR1–NR2 with NR3–NR4); with `NR1 FIT` the keywords `S`, `SS`, `PERP` of `NR3` |
| `DX`…`DZ` | float | `[m]` | `*` | Direction of a skewed support or constraint |
| `PHIX`…`PHIZ` | float | `[°]` | 0 | Rotation angles for cylindrical or spherical coordinates (radius = `X`) |
| `PHIG` | float/enum | `[°]` | 0 | Inclination for spherical coordinates; `NORM` = normalised angles |
| `NM` | — | — | — | **not documented — do not use** |
| `DIV` | float | — | — | Number of segments for `MESH`/`IMSH` |
| `PROG` | float | — | 1.0 | Ratio of successive segment lengths; negative = symmetric |
| `SLN` | int/string | — | — | Project the node onto this structural line or axis |
| `SAR` | int/string | — | — | Project the node onto this structural area |
| `RC` | float | `[m]` | — | Radius of a sphere or cylinder to project onto |
| `XC`…`ZC` | float | `[m]` | 0 | Centre of the sphere, or point on the cylinder axis |
| `DXC`…`DZC` | float | — | 0 | Direction of the cylinder axis |

**NO — generation keywords:**

| Value | Meaning |
|-------|---------|
| `MESH` | Generate nodes between two nodes with new, automatic numbers |
| `IMSH` | Generate nodes with numbers interpolated between the two nodes |
| `FIT` | Use an existing sequence of nodes |
| `FITL` | Collect all nodes on the straight line between the two nodes |
| `SBOX` | Apply to all nodes inside the current `SBOX` |
| `PROP` | Default projection or constraint for all following nodes |

**NR1 — reference keywords:**

| Value | Meaning |
|-------|---------|
| `FIT` | The reference is an existing node sequence NR2–NR3 |
| `QGRP` | Couple the node to the QUAD elements of group `NR2` (hanging node) |
| `QGRX` | As `QGRP`, X ignored in the search |
| `QGRY` | As `QGRP`, Y ignored in the search |
| `QGRZ` | As `QGRP`, Z ignored in the search |
| `BGRP` | Couple the node to the BRIC elements of group `NR2` |

**NR3 — position on the line NR1–NR2:**

| Value | Meaning |
|-------|---------|
| `S` | `X` is the distance from NR1 |
| `SS` | `X` is the relative distance (0–1) |
| `PERP` | Project the point on the plane through NR1 perpendicular to NR1–NR2 |

**FIX — support conditions:**

| Value | Meaning |
|-------|---------|
| `PX` | Displacement in X fixed; likewise `PY`, `PZ` |
| `MX` | Rotation about X fixed; likewise `MY`, `MZ` |
| `MB` | Warping fixed |
| `XP` | = `PY` + `PZ`; likewise `YP`, `ZP` (all but one displacement) |
| `XM` | = `MY` + `MZ`; likewise `YM`, `ZM` |
| `PP` | All displacements fixed (hinged support) |
| `MM` | All rotations fixed |
| `F` | Fully fixed, including warping |
| `FREE` | Remove all conditions |
| `PR` | Displacement along a direction (`DX`, `DY`, `DZ`) fixed |
| `PT` | Displacements perpendicular to a direction fixed |
| `MR` | Rotation about a direction fixed |
| `MT` | Rotations perpendicular to a direction fixed |

**FIX — kinematic constraints to node `NR1`:**

| Value | Meaning |
|-------|---------|
| `KF` | Rigid connection |
| `KP` | Hinged connection to a rigid body |
| `KPPX` | Only X displacement connected; likewise `KPPY`, `KPPZ` |
| `KMX` | Rotation about X connected; likewise `KMY`, `KMZ`; `KMM` = all three |
| `KL` | = `KP` + `KMT` |
| `KQ` | = `KP` + `KMR` |
| `KPEX` | Rigid disk rotating about X only; likewise `KPEY`, `KPEZ` |
| `KFEX` | As `KPEX` with the rotation connected; likewise `KFEY`, `KFEZ` |
| `KPX0` | Equal X displacement only; likewise `KPY0`, `KPZ0` (see warning) |
| `KPR` | Displacement along a direction connected; likewise `KPT`, `KMR`, `KMT` |
| `SYM` | Symmetry about the perpendicular bisector; `ANTI` antisymmetry, `CYCL` cyclic symmetry |
| `INTE` | Hanging node, displacements interpolated linearly |
| `INTF` | Hanging node, for the connection of beams to disks |
| `INTS` | Hanging node, for mesh refinements of plates and shells |
| `ESTL` | Stress-based coupling to the edges of QUAD elements |
| `ESTA` | Stress-based coupling to the area of QUAD elements |

> Conditions can be combined and removed: `FIX PPMX`, `FIX PP,-PZ`.
> Define the coordinates first and the constraint in a **separate** `NODE` record. If `NR1` appears together with coordinates, the coordinates are read relative to that node.
> In `3D` beam models prevent rigid body motion: `FIX PPMX` at the fixed bearing, `FIX XPMX` at sliding bearings (longitudinal axis = X).
> `KPX0`, `KPY0` and `KPZ0` can violate the equilibrium of moments when they transfer transverse forces. Prefer `KPPX`, `KPPY`, `KPPZ` or `KP`/`KF`.
> Constraints are linear. They do not cover second- or third-order effects.
> Constraints get the current group number, so they can be activated and removed with this group in construction stages.
> Further `NR1` keywords exist only in the `.err` file (`AUTO`): not documented — do not use.

**Typical usage:**
```
NODE NO 1 X 0.0[m] Y 0.0[m] Z 0.0[m] FIX PPMX
NODE NO 21 X 40.0[m] Y 0.0[m] Z 0.0[m] FIX XPMX

$ Nodes 1 to 21 every 2 m
NODE NO (1 21 1) X (0 2.0) Y 0 Z 0

$ 8 segments between nodes 101 and 181, numbers 111, 121 ... 171
NODE IMSH 101 181 DIV 8

$ Rigid connection of node 5001 to node 1
NODE NO 5001 X 0.0[m] Y 0.0[m] Z -1.5[m]
NODE NO 5001 FIX KF NR1 1
```

---

### EDGE — Edge Definition

Stores a list of nodes as an edge that later records can refer to.

**Syntax:**
```
EDGE NO TYPE N1 ... N36
```

| Parameter | Type | Unit | Default | Description |
|-----------|------|------|---------|-------------|
| `NO` | int/string | — | — | Edge number, or identifier of up to 4 characters |
| `TYPE` | enum | — | — | How nodes between the given nodes are found (see table below) |
| `N1`…`N36` | int | — | — | Node numbers in order |

**TYPE — intermediate nodes:**

| Value | Meaning |
|-------|---------|
| `NONE` | Only the listed nodes |
| `FIT` | Use existing node sequences between the listed nodes |
| `FITL` | Collect all nodes on the straight lines between the listed nodes |

> Several records with the same `NO` extend the edge.
> A negative number closes a range: `101 -191` selects all existing nodes from 101 to 191.
> SOFIMSHC creates an edge with the same number for every meshed structural line.

**Typical usage:**
```
EDGE NO 5 TYPE FITL N1 101 N2 181
```

---

### KINE — General Kinematic Dependency

Defines a degree of freedom as a linear combination of up to 21 others.

**Syntax:**
```
KINE ND FIX ND1 ... FD21
```

| Parameter | Type | Unit | Default | Description |
|-----------|------|------|---------|-------------|
| `ND` | int | — | — | Dependent node; negative = applies to displacements only, not to reactions |
| `FIX` | string | — | — | Dependent degrees of freedom, e.g. `PZ`, `PP`, or `INTE` |
| `ND1`…`FD21` | int/float | — | — | Pairs of reference `NDi` (node number + 0.1 · degree of freedom) and factor `FDi` |

> Degree of freedom digit: `1` u-x, `2` u-y, `3` u-z, `4` φ-x, `5` φ-y, `6` φ-z, `7` warping, `0` the same as in `FIX`. Example: `1.3` = vertical displacement of node 1.
> `FIX INTE` distributes loads on the dependent node to the reference nodes, for example to spread a mass. `INTE:PXPYMZ` restricts it to selected degrees of freedom. The factors are then weights.
> Every degree of freedom may have only one such definition. Closed loops are an error.

**Typical usage:**
```
$ u-z of node 100 = u-z of node 1 + 0.5 * phi-y of node 2
KINE ND 100 FIX PZ ND1 1.3 FD1 1.0 ND2 2.5 FD2 0.5
```

---

### GETN — Find Node or Element Numbers

Writes the numbers of nodes or elements at a given point into a CADINP variable.

**Syntax:**
```
GETN X ... Z VAR IND TOL TYP GRP
```

| Parameter | Type | Unit | Default | Description |
|-----------|------|------|---------|-------------|
| `X`…`Z` | float | `[m]` | 0 | Coordinates of the point |
| `VAR` | string | — | — | Name of the variable without `#`, up to 8 characters |
| `IND` | int | — | — | Base index of the variable |
| `TOL` | float | `[m]` | `*` | Search tolerance; negative = only the closest node |
| `TYP` | enum | — | `NODE` | Object type (see table below) |
| `GRP` | int | — | — | Primary group for QUAD and BRIC |

**TYP — object type:**

| Value | Meaning |
|-------|---------|
| `NODE` | Node numbers |
| `QUAD` | Four node numbers of the element at the point, followed by their shape function values |
| `BRIC` | As `QUAD` with eight nodes |

> Coordinates are generated only after all input has been read. Use `GETN` in a later block with `SYST REST` when the nodes are created in the same model.

**Typical usage:**
```
GETN X 12.0[m] Y 0.0[m] Z 0.0[m] VAR NSUP TOL -0.05[m]
```

---

### TRUS — Truss Elements

Defines elements that carry only axial force.

**Syntax:**
```
TRUS NO NA NE NCS PRE GAP CRAC YIEL DIV NM
```

| Parameter | Type | Unit | Default | Description |
|-----------|------|------|---------|-------------|
| `NO` | int/enum | — | `*` | Element number, or keyword (see table below) |
| `NA` | int | — | — | Start node |
| `NE` | int | — | — | End node |
| `NCS` | int | — | 1 | Cross-section number |
| `PRE` | float | `[kN]` | 0 | Prestressing force |
| `GAP` | float | `[m]` | 0 | Slip before the element takes force (non-linear analysis) |
| `CRAC` | float | `[kN]` | — | Tensile failure force (non-linear analysis) |
| `YIEL` | float | `[kN]` | — | Yield force (non-linear analysis) |
| `DIV` | int | — | — | Number of elements |
| `NM` | int/enum | — | — | Intermediate node or generation of the node sequence (see `NODE`) |

**NO — keywords:**

| Value | Meaning |
|-------|---------|
| `PROP` | Set defaults for the following elements of this type |
| `MESH` | Generate elements between two nodes, new node numbers |
| `IMSH` | Generate elements, interpolated node numbers |
| `FIT` | Generate elements along an existing node sequence |
| `FITL` | Generate elements through all nodes on the straight line |

**NM — node sequence:**

| Value | Meaning |
|-------|---------|
| `IMSH` | Interpolated node numbers |
| `FIT` | Existing sequence |
| `FITL` | All nodes on the straight line |

> Prestress entered with `PRE` acts in **every** load case. Do not use it when the results are superposed with MAXIMA; define it as a load instead.
> Not available in girder grid and slab systems (`2DSL`).

**Typical usage:**
```
TRUS NO 1 NA 11 NE 12 NCS 5
```

---

### CABL — Cable Elements

Defines cable elements, which carry no compression in a non-linear analysis.

**Syntax:**
```
CABL NO NA NE NCS PRE GAP CRAC YIEL DIV NM
```

| Parameter | Type | Unit | Default | Description |
|-----------|------|------|---------|-------------|
| `NO` | int/enum | — | `*` | Element number, or keyword (see table below) |
| `NA` | int | — | — | Start node |
| `NE` | int | — | — | End node |
| `NCS` | int | — | 1 | Cross-section number |
| `PRE` | float | `[kN]` | 0 | Prestressing force |
| `GAP` | float | `[m]` | 0 | Slip before the element takes force (non-linear analysis) |
| `CRAC` | float | `[kN]` | — | Tensile failure force (non-linear analysis) |
| `YIEL` | float | `[kN]` | — | Yield force (non-linear analysis) |
| `DIV` | int | — | — | Number of elements |
| `NM` | int/enum | — | — | Intermediate node or generation of the node sequence (see `NODE`) |

**NO — keywords:**

| Value | Meaning |
|-------|---------|
| `PROP` | Set defaults for the following elements of this type |
| `MESH` | Generate elements between two nodes, new node numbers |
| `IMSH` | Generate elements, interpolated node numbers |
| `FIT` | Generate elements along an existing node sequence |
| `FITL` | Generate elements through all nodes on the straight line |

**NM — node sequence:**

| Value | Meaning |
|-------|---------|
| `IMSH` | Interpolated node numbers |
| `FIT` | Existing sequence |
| `FITL` | All nodes on the straight line |

> In a linear analysis a cable also takes compression. Tension-only behaviour and sag need a non-linear analysis in ASE.
> `PRE` acts in **every** load case (see `TRUS`). In construction stages define cable forces as loads.
> Not available in girder grid and slab systems (`2DSL`).

**Typical usage:**
```
CABL NO 1 NA 101 NE 901 NCS 20
```

---

### BEAM — Beam Elements

Defines beam elements between two nodes, or generates a series of beams.

**Syntax:**
```
BEAM NO NA NE NCS DIV NM AHIN EHIN NP BETY BETZ ALFY ALFZ KR DRX ... DRZ DROT XA ... ZA XE ... ZE
```

| Parameter | Type | Unit | Default | Description |
|-----------|------|------|---------|-------------|
| `NO` | int/enum | — | `*` | Element number, or keyword (see table below) |
| `NA` | int | — | — | Start node |
| `NE` | int | — | — | End node |
| `NCS` | string | — | 1 | Cross-section number; `10.11` = section 10 at the start and 11 at the end |
| `DIV` | int | — | — | Number of elements (with a keyword in `NO`), otherwise number of output segments |
| `NM` | int/enum | — | — | Intermediate node or node sequence (see `NODE`) |
| `AHIN` | string | — | — | Released forces at the start, or number of a hinge law |
| `EHIN` | string | — | — | Released forces at the end, or number of a hinge law |
| `NP` | int | — | — | `-1` = the beam axis is the origin of the section coordinates (eccentric beam); `> 0` = pile with this bedding profile |
| `BETY` | float | `[-]` | 0 | Buckling length coefficient, main bending |
| `BETZ` | float | `[-]` | `BETY` | Buckling length coefficient, transverse bending |
| `ALFY` | float | `[-]` | — | Span length coefficient, main bending |
| `ALFZ` | float | `[-]` | `ALFY` | Span length coefficient, transverse bending |
| `KR` | int/enum | — | 0 | Orientation: reference node, or direction keyword (see table below) |
| `DRX`…`DRZ` | float | — | `*` | Direction vector for the orientation |
| `DROT` | float | `[°]` | 0 | Additional rotation about the beam axis |
| `XA`…`ZA` | float | `[m]` | 0 | Eccentricity of the beam start from node `NA`, global |
| `XE`…`ZE` | float | `[m]` | 0 | Eccentricity of the beam end from node `NE`, global |

**NO — keywords:**

| Value | Meaning |
|-------|---------|
| `PROP` | Set defaults for the following elements of this type |
| `MESH` | Generate elements between two nodes, new node numbers |
| `IMSH` | Generate elements, interpolated node numbers |
| `FIT` | Generate elements along an existing node sequence |
| `FITL` | Generate elements through all nodes on the straight line |

**NM — node sequence:**

| Value | Meaning |
|-------|---------|
| `IMSH` | Interpolated node numbers |
| `FIT` | Existing sequence |
| `FITL` | All nodes on the straight line |

**KR — orientation keywords:**

| Value | Meaning |
|-------|---------|
| `POSX` | Local axis in the plane of the beam and global +X |
| `POSY` | … global +Y |
| `POSZ` | … global +Z |
| `NEGX` | … global −X |
| `NEGY` | … global −Y |
| `NEGZ` | … global −Z |
| `LOCY` | `DRX`, `DRY`, `DRZ` give the direction of the local y-axis (default) |
| `LOCZ` | `DRX`, `DRY`, `DRZ` give the direction of the local z-axis |

> Hinges: write the released forces without blanks, e.g. `AHIN MY`, `EHIN MYMZ`. Possible: `N`, `VY`, `VZ`, `MT`, `MY`, `MZ`, `MB`, `PP` (all forces), `MM` (all moments).
> By default the local z-axis points in the direction of gravity and local y is horizontal. For **vertical** beams (piers, columns) always define the orientation with `KR`.
> Beams that follow each other in the input with matching nodes form a continuous beam. `CTRL CONT` controls where a new one starts.
> The section `NCS` must already exist in AQUA.
> Without `NP` the node line is the centroid axis. Prestressed, composite and haunched bridge beams normally use `NP -1` with the section origin at the top edge.
> Self-weight, buckling and dynamic analyses need a sensible number of elements per span (about 5 to 20).
> Further `KR` keywords exist only in the `.err` file (`REF`, `YZ`, `ZX`, `XY`, `ZY`, `XZ`, `YX`, `RADI`, `TANG`, `STRU`, `XX`, `YY`, `ZZ`, `LOCX`, `PT`, `LN`, `AR`, `XPT`, `XLN`, `XAR`, `DXPT`, `DYPT`, `DZPT`, `DXLN`, `DYLN`, `DZLN`, `DZAR`): not documented — do not use.

**Typical usage:**
```
BEAM NO 1 NA 1 NE 2 NCS 1

$ Beams 1 to 20, one between each pair of nodes
BEAM NO (1 20 1) NA (1 1) NE (2 1) NCS 1

$ 10 beams between nodes 1 and 11 with automatic nodes
BEAM MESH NA 1 NE 11 NCS 1 DIV 10

$ Pier with explicit orientation
BEAM NO 901 NA 9001 NE 9002 NCS 9 KR POSY
```

---

### BSEC — Beam Sections

Defines output and design sections along a beam, for example at the face of a support.

**Syntax:**
```
BSEC X NCS SPEC TYPM TYPT NO
```

| Parameter | Type | Unit | Default | Description |
|-----------|------|------|---------|-------------|
| `X` | float | `[m]` | — | Position, measured from the reference point towards the middle of the beam; negative = cantilever |
| `NCS` | string | — | `*` | Cross-section number; omitted = interpolated |
| `SPEC` | string | — | `*` | Options, combinable without blanks (see table below) |
| `TYPM` | enum | — | `SECT` | Type of section for main bending (see table below) |
| `TYPT` | enum | — | `SECT` | Type of section for transverse bending (see table below) |
| `NO` | int | — | `*` | Beam number (full number including the group) |

**SPEC — section options:**

| Value | Meaning |
|-------|---------|
| `A` | `X` measured from the start of the beam |
| `E` | `X` measured from the end of the beam |
| `S` | `X` is a fraction of the effective beam length |
| `I` | Interpolate the section |
| `N` | Print only on request |
| `D` | No self-weight in this part |
| `V` | Rigid part (virtual section) |
| `B` | Treat as bending member |
| `C` | Treat as compression member |

**TYPM, TYPT — type of section:**

| Value | Meaning |
|-------|---------|
| `SECT` | Ordinary section |
| `FACE` | Face of a support with rigid connection |
| `HFAC` | Face of a support with hinged connection |
| `IFAC` | Face of an indirect support |
| `SHEA` | Critical section for shear |

> Place `BSEC` records directly after the beam they belong to, or give the beam number in `NO`.
> Without `A` or `E`, `X` refers to the start node.
> A jump of the section needs two records with **exactly** the same `X`. A small difference would create a steep haunch with wrong forces.
> After haunches or interpolated sections AQUA must run again to create the missing sections (AQUA record `INTE`, not covered by `AQUA.md`).

**Typical usage:**
```
BSEC X 0.30[m] NCS 1 SPEC A TYPM HFAC NO 1101     $ face of the support
BSEC X 0.30[m] NCS 1 SPEC E TYPM HFAC NO 1110
```

---

### QUAD — Plane Elements (Shells, Slabs, Disks)

Defines four-node shell elements or generates a mesh in a four-sided area.

**Syntax:**
```
QUAD NO N1 ... N4 MNO MRF NRA POSI T T1 ... T4 C CT KR DRX ... DRZ DROT TX TY TXY TD M N M12 ... M41 NAR CELL
```

| Parameter | Type | Unit | Default | Description |
|-----------|------|------|---------|-------------|
| `NO` | int/enum | — | `*` | Element number, or keyword (see table below) |
| `N1`…`N4` | int | — | — | Corner nodes; `N4` omitted = triangle |
| `MNO` | int | — | `*` | Material number |
| `MRF` | int | — | `*` | Material number of the reinforcement |
| `NRA` | int | — | 7 | Sum of element actions: `1` plate, `2` membrane, `4` in-plane rotation, `0` geometry only |
| `POSI` | enum | — | `CENT` | Position of the element relative to the nodes (see table below) |
| `T` | float | `[mm]` | `*` | Thickness |
| `T1`…`T4` | float | `[mm]` | `T` | Thickness at the corner nodes |
| `C` | float | `[kN/m³]` | -1 | Bedding perpendicular to the element; negative = factor for the bedding from AQUA `BMAT` |
| `CT` | float | `[kN/m³]` | -1 | Bedding tangential to the element; negative = factor |
| `KR` | int/enum | — | `*` | Orientation of the local x-axis: node number or keyword (see table below) |
| `DRX`…`DRZ` | float | — | — | Explicit direction of the local axis |
| `DROT` | float | `[°]` | 0 | Additional rotation about the local z-axis |
| `TX` | float | `[mm]` | — | Orthotropic thickness in local x; negative = section number whose stiffness is used |
| `TY` | float | `[mm]` | — | Orthotropic thickness in local y |
| `TXY` | float | `[mm]` | — | Orthotropic thickness for lateral bending |
| `TD` | float | `[mm]` | — | Orthotropic thickness for torsion |
| `M` | int | — | 1 | Divisions of the edges N1–N2 and N3–N4 |
| `N` | int | — | 1 | Divisions of the edges N2–N3 and N4–N1 |
| `M12`…`M41` | int/enum | — | — | Intermediate node of the edge: positive = parabola, negative = circular arc, `0` = straight |
| `NAR` | — | — | — | **not documented — do not use** |
| `CELL` | — | — | — | **not documented — do not use** |

**NO — keywords:**

| Value | Meaning |
|-------|---------|
| `PROP` | Set defaults for the following elements of this type |
| `MESH` | Generate a mesh with new node numbers |
| `IMSH` | Generate a mesh with interpolated node numbers |
| `MMSH` | Interpolated numbers in direction M only |
| `NMSH` | Interpolated numbers in direction N only |
| `KMSH` | Interpolated numbers along the edges (old GENF method) |
| `FIT` | Use the existing node sequences of the edges |
| `FITL` | Create the edges from all nodes on the straight lines |
| `IFIT` | Full Coons interpolation of the numbers |

**M12, M23, M34, M41 — edge sequence:**

| Value | Meaning |
|-------|---------|
| `IMSH` | Interpolated node numbers |
| `FIT` | Existing sequence |
| `FITL` | All nodes on the straight line |

**POSI — element position:**

| Value | Meaning |
|-------|---------|
| `CENT` | Nodes in the middle plane |
| `ABOV` | Element above the nodes |
| `BELO` | Element below the nodes |

**KR — orientation:**

| Value | Meaning |
|-------|---------|
| `POSX` | Local x in global +X; likewise `POSY`, `POSZ`, `NEGX`, `NEGY`, `NEGZ` |
| `XY` | Local x in a positive projected direction; likewise `YZ`, `ZX` |
| `YX` | Local x in a negative projected direction; likewise `ZY`, `XZ` |
| `LOCX` | `DRX`, `DRY`, `DRZ` give the local x-axis |
| `LOCY` | `DRX`, `DRY`, `DRZ` give the local y-axis |

> Number the corner nodes in one direction of rotation. The local z-axis follows from this order.
> Setting any thickness resets all other thickness defaults of `PROP`.
> Different thicknesses at the corners cannot be combined with orthotropic thicknesses.
> Eccentric elements (`ABOV`, `BELO`) carry membrane forces and need a `3D` system and ASE.
> `QUAD FIT` also meshes areas whose edges have different divisions. The number of edges with an odd division must then be even.
> Append `:T` to a mesh keyword (`MESH:T`) for triangles only — special cases.
> Aspect ratios beyond 1:5 are not recommended.
> Further `KR` keywords exist only in the `.err` file (`REF`, `RADI`, `TANG`, `STRU`, `XX`, `YY`, `ZZ`, `LOCZ`, `PT`, `LN`, `AR`, `XPT`, `XLN`, `XAR`, `DXPT`, `DYPT`, `DZPT`, `DXLN`, `DYLN`, `DZLN`, `DZAR`): not documented — do not use.

**Typical usage:**
```
$ 10 x 6 shell elements between four corner nodes
QUAD MESH N1 1 N2 2 N3 3 N4 4 M 10 N 6 MNO 1 MRF 2 T 250[mm]

$ Defaults, then a mesh along existing node sequences
QUAD PROP MNO 1 MRF 2 T 300[mm] POSI BELO
QUAD FIT N1 11 N2 12 N3 13 N4 14
```

---

### BRIC — Solid Elements

Defines eight-node solid elements or generates a block mesh.

**Syntax:**
```
BRIC NO N1 ... N8 MNO M N K M12 ... M48
```

| Parameter | Type | Unit | Default | Description |
|-----------|------|------|---------|-------------|
| `NO` | int/enum | — | — | Element number, or keyword (see table below) |
| `N1`…`N8` | int | — | — | Corner nodes: N1–N4 base, N5–N8 top |
| `MNO` | int | — | 1 | Material number |
| `M` | int | — | 1 | Divisions of the edge N1–N2 |
| `N` | int | — | 1 | Divisions of the edge N2–N3 |
| `K` | int | — | 1 | Divisions of the edge N1–N5 |
| `M12`…`M48` | int/enum | — | — | Intermediate nodes of the edges (as for `QUAD`) |

**NO — keywords:**

| Value | Meaning |
|-------|---------|
| `PROP` | Set defaults for the following elements of this type |
| `MESH` | Generate a mesh with new node numbers |
| `IMSH` | Generate a mesh with interpolated node numbers |
| `MMSH` | Interpolated numbers in direction M only |
| `NMSH` | Interpolated numbers in direction N only |
| `KMSH` | Interpolated numbers in direction K only |
| `FIT` | Use existing node sequences |
| `FITL` | Create the edges from all nodes on the straight lines |
| `IFIT` | Coons interpolation of the numbers |
| `FITQ` | Interpolate QUAD area definitions |
| `FITS` | Interpolate BRIC surfaces |

**M12, M23, M34, M41, M56, M67, M78, M85, M15, M26, M37, M48 — edge sequence:**

| Value | Meaning |
|-------|---------|
| `IMSH` | Interpolated node numbers |
| `FIT` | Existing sequence |
| `FITL` | All nodes on the straight line |

> Opposite edges must have matching divisions.
> Tetrahedra (`N4 0`, tip at `N5`) are less accurate. Use them only for automatic volume meshes.

**Typical usage:**
```
BRIC MESH N1 1 N2 2 N3 3 N4 4 N5 5 N6 6 N7 7 N8 8 MNO 1 M 10 N 6 K 4
```

---

### SPRI — Spring and Damper Elements

Defines springs as supports or between two nodes: bearings, piles, beddings, anchors, dampers.

**Syntax:**
```
SPRI NO NA NE DX ... DZ CP CT CM PRE GAP CRAC YIEL MUE COH DIL GAPT MNO DP DT DM EXPP ... EXPM AR DIV NM NARE ... NERE KMRE KR DRX ... DRZ DROT MPRE MGAP MCRA MYIE DXSQ ... DZSQ
```

| Parameter | Type | Unit | Default | Description |
|-----------|------|------|---------|-------------|
| `NO` | int/enum | — | — | Element number, or keyword (see table below) |
| `NA` | int | — | — | Node of the spring (group or region number for area keywords) |
| `NE` | int/enum | — | — | Second node for a coupling spring; `AUTO` = create the node |
| `DX`…`DZ` | float/enum | `[m]` | 0 | Direction of the spring; needed for support springs and coincident nodes |
| `CP` | float | `[kN/m³]` | 0 | Axial spring constant |
| `CT` | float | `[kN/m³]` | 0 | Lateral spring constant |
| `CM` | float | `[kNm/m²]` | 0 | Rotational spring constant (kNm/rad for a single spring) |
| `PRE` | float | `[kN/m²]` | 0 | Prestress |
| `GAP` | float/enum | `[m]` | 0 | Slip |
| `CRAC` | float | `[kN/m²]` | — | Failure stress in tension (`0` = no tension) |
| `YIEL` | float | `[kN/m²]` | — | Yield stress; negative = compression only |
| `MUE` | float | `[-]` | — | Friction coefficient of the lateral spring |
| `COH` | float | `[kN/m²]` | 0 | Cohesion of the lateral spring |
| `DIL` | float | `[-]` | — | Dilatation of the lateral spring |
| `GAPT` | float | `[m]` | 0 | Slip of the lateral spring |
| `MNO` | int | — | — | Number of a stress-strain curve or material |
| `DP` | float | `[kN·s/m³]` | 0 | Axial damping |
| `DT` | float | `[kN·s/m³]` | 0 | Lateral damping |
| `DM` | float | `[kN·s/m²]` | 0 | Rotational damping |
| `EXPP`…`EXPM` | float | `[-]` | 1.0 | Exponents of non-linear damping |
| `AR` | float | — | 1.0 | Reference area or width by which all spring values are multiplied |
| `DIV` | int | — | — | Number of segments for generated springs |
| `NM` | int/enum | — | — | Intermediate node or node sequence |
| `NARE`…`NERE` | int | — | — | Start and end node of the reference edge (second nodes) |
| `KMRE` | int/enum | — | — | Intermediate node of the reference edge (manual name `NMRE`) |
| `KR` | int/enum | — | 0 | Direction of the moment axis (see `BEAM`) |
| `DRX`…`DRZ` | float | — | `*` | Explicit direction of the moment axis |
| `DROT` | float | `[°]` | 0 | Rotation about the spring axis |
| `MPRE` | float | `[kNm/m²]` | 0 | Prestressing moment |
| `MGAP` | float | `[mrad]` | 0 | Rotational slip; give an explicit unit |
| `MCRA` | float | `[kNm/m²]` | — | Failure moment |
| `MYIE` | float | `[kNm/m²]` | — | Yield moment |
| `DXSQ`…`DZSQ` | float | `[m]` | 0 | Search direction for the second node (`QGRP`) |

**NO — keywords:**

| Value | Meaning |
|-------|---------|
| `PROP` | Set defaults for the following springs |
| `MESH` | Generate springs between two nodes, new nodes |
| `IMSH` | Generate springs, interpolated node numbers |
| `FIT` | Springs along an existing node sequence |
| `FITL` | Springs at all nodes on the straight line |
| `QGRP` | Springs at all nodes of the QUADs of group `NA` |
| `QREF` | Springs at all nodes of the QUADs of region `NA` |
| `SBOX` | Springs at all nodes inside the current `SBOX` |
| `QBOX` | Springs for all QUADs inside the current `SBOX` |

**DX — direction keywords:**

| Value | Meaning |
|-------|---------|
| `+R` | Radial direction towards the node given in `DY` |
| `-R` | Opposite radial direction |
| `LOCX` | Local x-axis of the QUADs (area keywords only); likewise `LOCY`, `LOCZ` |

**NM, KMRE — node sequence:**

| Value | Meaning |
|-------|---------|
| `IMSH` | Interpolated node numbers |
| `FIT` | Existing sequence |
| `FITL` | All nodes on the straight line |

> All stiffness and stress values are multiplied by `AR`. With the default `AR 1.0` a single spring takes `CP` directly in kN/m, although the unit is shown as kN/m³. Enter plain numbers for point springs (`CP 1E6`).
> The direction of a coupling spring follows from its two nodes. If they have the **same position**, `DX`, `DY` or `DZ` is required.
> A bearing with different stiffness in each direction needs one spring per direction.
> Define rotational springs (`CM`) as separate elements.
> A coupling spring between separated nodes without lateral stiffness can violate the equilibrium of moments.
> `GAP`, `CRAC`, `YIEL`, `MUE` and `COH` act only in a non-linear analysis. `PRE` acts in every load case.
> `NEGZ` systems: a vertical support spring for gravity loads is entered with `DZ -1` or `DZ 1`; the sign only matters for non-linear effects (compression or tension).
> Further `GAP` keywords exist only in the `.err` file (`CONT`): not documented — do not use.

**Typical usage:**
```
$ Bearing between superstructure node 1101 and pier node 9101 (same position)
SPRI NO 1 NA 1101 NE 9101 DZ 1 CP 1E7       $ vertical
SPRI NO 2 NA 1101 NE 9101 DY 1 CP 1E6       $ transverse
SPRI NO 3 NA 1101 NE 9101 DX 1 CP 1.0       $ longitudinal, sliding

$ Elastic support in the ground
SPRI NO 11 NA 9001 DX 0 DY 0 DZ 1 CP 5E5
```

---

### BOUN — Distributed Support

Defines a boundary element: an elastic line support or a line for the output of support reactions.

**Syntax:**
```
BOUN NA NE NM TYPE CA CE REF RX ... RZ DIV PROG TITL
```

| Parameter | Type | Unit | Default | Description |
|-----------|------|------|---------|-------------|
| `NA` | int | — | — | Start node; in the first record with `TITL` the number of the boundary element |
| `NE` | int | — | — | End node |
| `NM` | int/enum | — | `*` | Increment of the node numbers, or `FIT` / `FITL` |
| `TYPE` | enum | — | — | Direction of the support (see table below) |
| `CA` | float | `[kN/m²]` | — | Bedding at the start (`[kNm/rad/m]` for rotations) |
| `CE` | float | `[kN/m²]` | `CA` | Bedding at the end |
| `REF` | enum | — | `*` | Axis along which the bedding varies (see table below) |
| `RX`…`RZ` | float | — | `*` | Direction N of the support, if not along the edge |
| `DIV` | int | — | — | Divisions of the segment (obsolete) |
| `PROG` | float | — | — | Progression of the divisions (obsolete) |
| `TITL` | string | — | — | Title, up to 24 characters |

**TYPE — support direction:**

| Value | Meaning |
|-------|---------|
| `CX` | Displacement in global X; likewise `CY`, `CZ` |
| `CN` | Displacement along the edge (or along `RX`, `RY`, `RZ`) |
| `CT` | Both displacements perpendicular to the edge |
| `DX` | Rotation about global X; likewise `DY`, `DZ` |
| `DN` | Rotation about the edge |
| `DT` | Rotations about both axes perpendicular to the edge |

**REF — axis of variation:**

| Value | Meaning |
|-------|---------|
| `XX` | Global X-axis |
| `YY` | Global Y-axis |
| `ZZ` | Global Z-axis |

> A boundary element consists of a header record (`BOUN number TITL ...`) followed by one record per segment.
> The segment length must be smaller than a quarter of the characteristic length of the elastically supported beam.
> The support acts at the nodes. Non-linear effects (uplift, yielding) need `SPRI`.
> Further `NM` keywords exist only in the `.err` file (`IMSH`): not documented — do not use.

**Typical usage:**
```
BOUN NA 1001 TITL 'Wall axis K'
BOUN NA 1 NE 21 NM 1 TYPE CZ CA 3.2E5[kN/m2]
```

---

### ADDM — General Matrix Element

Defines a stiffness, flexibility, damping or mass matrix for up to six nodes.

**Syntax:**
```
ADDM NO TYPE PER NO1 NO2 P UX ... UZ UXX ... UZZ UW
```

| Parameter | Type | Unit | Default | Description |
|-----------|------|------|---------|-------------|
| `NO` | int | — | — | Element number |
| `TYPE` | enum | — | — | Matrix type (see table below) |
| `PER` | float | `[s]` | — | Period for impedances (not processed yet) |
| `NO1` | int | — | — | Node 1 |
| `NO2` | int | — | — | Node 2 |
| `P` | enum | — | — | Force component of this row: `PX`, `PY`, `PZ`, `MX`, `MY`, `MZ`, `MB` |
| `UX`…`UZ` | float | — | 0 | Values for the displacements |
| `UXX`…`UZZ` | float | — | 0 | Values for the rotations |
| `UW` | float | — | 0 | Value for warping |

**TYPE — matrix type:**

| Value | Meaning |
|-------|---------|
| `STIF` | Stiffness matrix |
| `FLEX` | Flexibility matrix (`NO2` omitted) |
| `DAMP` | Damping matrix |
| `MASS` | Mass matrix |

> One record per row, all with the same `NO`. Zero and symmetric entries can be omitted.
> SOFIMSHA does not check whether the matrix is positive definite.

**Typical usage:**
```
ADDM NO 1 TYPE STIF NO1 9001 NO2 9001 P PZ UZ 5E5
```

---

### FLEX — General Elastic Support

Defines a support by the displacements caused by unit loads, e.g. a pile group.

**Syntax:**
```
FLEX NO NO1 NO2 P UX ... UZ UXX ... UZZ UW
```

| Parameter | Type | Unit | Default | Description |
|-----------|------|------|---------|-------------|
| `NO` | int | — | — | Element number |
| `NO1` | int | — | — | Node |
| `NO2` | int | — | 0 | Second node (old stiffness input — use `ADDM` instead) |
| `P` | enum | — | — | Unit load of this record: `PX`, `PY`, `PZ`, `MX`, `MY`, `MZ`, `MB` |
| `UX`…`UZ` | float | `[mm]` | 0 | Displacements due to the unit load (1 kN or 1 kNm) |
| `UXX`…`UZZ` | float | `[mrad]` | 0 | Rotations due to the unit load |
| `UW` | float | `[1/km]` | 0 | Warping due to the unit load |

> One record per unit load, all with the same `NO`.
> Directions with a zero diagonal term are ignored. Rigid directions need a support condition at the node.

**Typical usage:**
```
FLEX NO 1 NO1 9001 P PZ UZ 0.002
```

---

### MASS — Masses

Defines additional masses at nodes, or converts loads of a load case into masses.

**Syntax:**
```
MASS NO MX ... MZ MXX ... MZZ MXY ... MYZ MB REF LC PRZ SELE NA NE
```

| Parameter | Type | Unit | Default | Description |
|-----------|------|------|---------|-------------|
| `NO` | int/enum | — | 1 | Node number, or keyword (see table below) |
| `MX`…`MZ` | float | `[t]` | 0 | Translational masses (`MY`, `MZ` default to `MX`) |
| `MXX`…`MZZ` | float | `[t·m²]` | 0 | Rotational masses |
| `MXY`…`MYZ` | float | `[t·m²]` | 0 | Off-diagonal masses |
| `MB` | float | `[t·m⁴]` | 0 | Warping mass |
| `REF` | enum | — | `GLOB` | Persistence and coordinate system (see table below) |
| `LC` | int | — | — | Load case to convert |
| `PRZ` | float/enum | `[%]` | 100 | Share of the load, or combination value `PSI0`, `PSI1`, `PSI2` |
| `SELE` | enum | — | `PG` | Loads to convert (see table below) |
| `NA` | int | — | — | Start node for `FIT` |
| `NE` | int | — | — | End node for `FIT` |

**NO — keywords:**

| Value | Meaning |
|-------|---------|
| `FIT` | Mass per length along an existing node sequence |
| `FITL` | Mass per length along the straight line |
| `DEL` | Delete the existing masses |

**REF — persistence:**

| Value | Meaning |
|-------|---------|
| `GLOB` | Permanent, global coordinate system |
| `LOCA` | Permanent, local coordinate system |
| `TEMP` | Temporary; no self-weight in static load cases |

**SELE — loads:**

| Value | Meaning |
|-------|---------|
| `PG` | Nodal loads in the direction of gravity |
| `PGB` | Beam loads in the direction of gravity |
| `PXX` | Nodal loads in global X; likewise `PYY`, `PZZ` |
| `PXXB` | Beam loads in global X; likewise `PYYB`, `PZZB` |
| `PXB` | Beam loads in local x; likewise `PYB`, `PZB` |
| `PGS` | As `PG`, negative mass (openings) |
| `PGSB` | As `PGB`, negative mass |

> The self-weight is converted to masses automatically in dynamic analyses. Enter only additional masses.
> Masses that are not `TEMP` also add self-weight in static load cases.
> Masses can also be defined in ASE (`MASS`, see `ASE.md`).

**Typical usage:**
```
MASS NO 21 MX 12.5
MASS NO DEL
```

---

### SBOX — Geometric Selection

Defines a region that limits the following `DEL`, `MOD`, `TRAN` or `MIRR`, or a secondary group.

**Syntax:**
```
SBOX A1X ... B1Z A2X ... B2Z A3X ... B3Z A4X ... B5Z R T OPT
```

| Parameter | Type | Unit | Default | Description |
|-----------|------|------|---------|-------------|
| `A1X`…`B1Z` | float/enum | `[m]` | `*` | First axis from point A1 to point B1 |
| `A2X`…`B2Z` | float/enum | `[m]` | `*` | Second axis from A2 to B2 |
| `A3X`…`B3Z` | float/enum | `[m]` | `*` | Third axis from A3 to B3 |
| `A4X`…`B5Z` | float/enum | `[m]` | `*` | Further points of a polygon (`OPT POL`) |
| `R` | float | `[m]` | — | Radius (sphere or cylinder) |
| `T` | float | `[m]` | — | Thickness of a plane region |
| `OPT` | enum | — | `OR` | Logical combination of several regions (see table below) |

**A1X, B1X, A2X, B2X, A3X, B3X, A4X, B4X, A5X, B5X — reference to nodes:**

| Value | Meaning |
|-------|---------|
| `GPT` | The following value is a node number; its coordinates are used |

**OPT — combination:**

| Value | Meaning |
|-------|---------|
| `OR` | Inside at least one region |
| `AND` | Inside all regions |
| `NOT` | Outside this region |
| `POL` | Point list of a polygon, continued in the next record |
| `POR` | Last polygon record, combined with OR |
| `PAND` | Last polygon record, combined with AND |
| `PNOT` | Last polygon record, combined with NOT |

> Only `A1` and `B1`: box with these two corners. `R` and `A1`: sphere. `R`, `A1` and `B1`: cylinder. `A1`, `B1` and `T`: vertical strip of this thickness.
> Elements count as inside only if all their nodes are inside.
> The region stays active until a new `SBOX` follows. An empty `SBOX` record deletes it.

**Typical usage:**
```
SBOX A1X 0[m] A1Y 0[m] A1Z -1[m] B1X 10[m] B1Y 5[m] B1Z 1[m]
MOD QUAD
SBOX                               $ delete the selection
```

---

### DEL — Delete Elements

Deletes elements at the end of the program run.

**Syntax:**
```
DEL TYPE FROM TO INC XMIN ... ZMAX FIX
```

| Parameter | Type | Unit | Default | Description |
|-----------|------|------|---------|-------------|
| `TYPE` | enum | — | — | Element type (see table below) |
| `FROM` | int/enum | — | 1 | First number, or `GRP` = select the group given in `TO` |
| `TO` | int/string | — | `*` | Last number, or group (also a secondary group in quotes) |
| `INC` | int/enum | — | 1 | Increment; `GRP` = `FROM` and `TO` are group numbers |
| `XMIN`…`ZMAX` | float | `[m]` | `*` | Selection box; only elements completely inside |
| `FIX` | — | — | — | **not documented — do not use** |

**TYPE — element type:**

| Value | Meaning |
|-------|---------|
| `KINE` | Kinematic constraints |
| `BEAM` | Beam elements |
| `TRUS` | Truss elements |
| `CABL` | Cable elements |
| `SPRI` | Spring elements |
| `QUAD` | Shell elements |
| `BRIC` | Solid elements |

> Nodes cannot be deleted.
> The deletion takes effect at the end of the block. Elements remain visible for all following records. If later records must not see them, use a new block with `SYST REST`.
> Further `TYPE` keywords exist only in the `.err` file (`ALL`, `NODE`, `BOUN`, `EDGE`, `SPT`, `SLN`, `GPT`, `GLN`): not documented — do not use.
> Further `FROM` keywords exist only in the `.err` file (`REF`): not documented — do not use.
> Further `INC` keywords exist only in the `.err` file (`REF`): not documented — do not use.
> Obsolete items (`prop`) are still in the `.err` file: not documented — do not use.

**Typical usage:**
```
DEL SPRI FROM 9001 TO 9010
DEL QUAD FROM GRP TO 5             $ all QUADs of group 5
```

---

### MOD — Modify Elements

Changes the properties of existing elements to the values of the last `PROP` record of this type.

**Syntax:**
```
MOD TYPE FROM TO INC XMIN ... ZMAX PROP FIX
```

| Parameter | Type | Unit | Default | Description |
|-----------|------|------|---------|-------------|
| `TYPE` | enum | — | — | Element type (see table below) |
| `FROM` | int/enum | — | 1 | First number, or `GRP` = select the group given in `TO` |
| `TO` | int/string | — | `*` | Last number, or group (also a secondary group in quotes) |
| `INC` | int/enum | — | 1 | Increment; `GRP` = group numbers |
| `XMIN`…`ZMAX` | float | `[m]` | `*` | Selection box; elements with their centre inside |
| `PROP` | — | — | — | **not documented — do not use** |
| `FIX` | string | — | — | Support condition to add (only `NODE`) |

**TYPE — element type:**

| Value | Meaning |
|-------|---------|
| `NODE` | Support conditions of nodes |
| `BEAM` | Beam elements |
| `TRUS` | Truss elements |
| `CABL` | Cable elements |
| `SPRI` | Spring elements |
| `QUAD` | Shell elements |
| `BRIC` | Solid elements |

> Only data that already exist can be changed. The number of divisions of a beam cannot be modified.
> Properties are changed in complete sets (e.g. all thickness values together).
> Further `FROM` keywords exist only in the `.err` file (`REF`): not documented — do not use.
> Further `INC` keywords exist only in the `.err` file (`REF`): not documented — do not use.
> Further `TYPE` keywords exist only in the `.err` file (`ALL`, `KINE`, `BOUN`, `EDGE`, `SPT`, `SLN`, `GPT`, `GLN`): not documented — do not use.

**Typical usage:**
```
QUAD PROP T 220[mm]
MOD QUAD FROM 1 TO 155             $ new thickness for elements 1 to 155
MOD QUAD FROM GRP TO 'TOPS'        $ ... for a secondary group
```

---

### TRAN — Copy and Transform

Copies nodes or elements with translation, rotation and scaling, or extrudes them.

**Syntax:**
```
TRAN TYPE FROM TO INC DNO DNON WIDE XMIN ... ZMAX PROP FIX DX ... DZ PHIX ... PHIZ ALPH BETA ... THET REFX ... REFZ FACX ... FACZ SLN SAR
```

| Parameter | Type | Unit | Default | Description |
|-----------|------|------|---------|-------------|
| `TYPE` | enum | — | `ALL` | Type to be transformed (see table below) |
| `FROM` | int/enum | — | 1 | First number, or `GRP` = select the group given in `TO` |
| `TO` | int/string | — | `*` | Last number (default `FROM` if `FROM` is given) |
| `INC` | int/enum | — | 1 | Increment, or `GRP` = group numbers, `FIT` = node sequence |
| `DNO` | int/enum | — | 0 | Offset of the new numbers; `0` = automatic, `SELF` = numbers unchanged (import only) |
| `DNON` | int | — | 0 | Offset of the new node numbers |
| `WIDE` | float | `[m]` | 0 | Copy only elements within this distance from the reference point |
| `XMIN`…`ZMAX` | float | `[m]` | — | Selection box |
| `PROP` | enum | — | `OLD` | Properties of the new elements, or extrusion `Xn` (see table below) |
| `FIX` | string | — | — | Support conditions the new nodes may inherit |
| `DX`…`DZ` | float | `[m]` | 0 | Translation |
| `PHIX`…`PHIZ` | float | `[°]` | 0 | Rotation about the global axes |
| `ALPH` | float/enum | `[°]` | 0 | First Eulerian angle; `NORM` = normalised rotation angles |
| `BETA`…`THET` | float | `[°]` | 0 | Further Eulerian angles |
| `REFX`…`REFZ` | float | `[m]` | 0 | Reference point of the rotation |
| `FACX`…`FACZ` | float/enum | `[-]` | 1 | Scaling factors; `PROJ` at `FACX` = projection into a plane |
| `SLN` | — | — | — | **not documented — do not use** |
| `SAR` | — | — | — | **not documented — do not use** |

**TYPE — type:**

| Value | Meaning |
|-------|---------|
| `ALL` | All elements and nodes |
| `NODE` | Nodes |
| `EDGE` | Nodes of an edge |
| `KINE` | Constraints of the selected nodes |
| `BEAM` | Beam elements |
| `TRUS` | Truss elements |
| `CABL` | Cable elements |
| `SPRI` | Spring elements |
| `QUAD` | Shell elements |
| `BRIC` | Solid elements |

**PROP — properties and extrusion:**

| Value | Meaning |
|-------|---------|
| `OLD` | Keep the properties of the original (default) |
| `NEW` | Use the current `PROP` values for all types |
| `B` | … for beams only |
| `T` | … for trusses only |
| `C` | … for cables only |
| `Q` | … for QUADs only |
| `H` | … for BRICs only |
| `X10` | Extrude with 10 divisions (any number); `XFIT` = along a node sequence given in `FIX` |
| `XDGM` | Extrude a terrain model in the direction of gravity |

> Scaling is applied before the rotation, relative to `REFX`, `REFY`, `REFZ`.
> The copy keeps the group number under `GRP 0`. Otherwise the elements belong to the current group.
> New nodes get **no** supports unless `FIX` names them.
> Extrusion turns nodes into beams, edges and beams into QUADs, QUADs into BRICs. The record `EXTR` is easier to read for new input.
> The manual text calls the projection keyword `PROF`; the `.err` file contains `PROJ`.
> Further `FROM` keywords exist only in the `.err` file (`REF`, `FIT`): not documented — do not use.
> Further `INC` keywords exist only in the `.err` file (`REF`): not documented — do not use.
> Further `TYPE` keywords exist only in the `.err` file (`BOUN`, `SPT`, `SLN`, `GPT`, `GLN`): not documented — do not use.

**Typical usage:**
```
TRAN NODE FROM 100 DZ 1.5[m] DNO 51000            $ node 51100 at 1.5 m offset
TRAN BEAM FROM GRP TO 1 DNO 1000 DY 6.0[m]        $ copy group 1
```

---

### MIRR — Mirror

Copies nodes or elements mirrored at a plane.

**Syntax:**
```
MIRR TYPE FROM TO INC DNO DNON WIDE XMIN ... ZMAX PROP FIX A ... C DIST MP1 ... MP3 FAC
```

| Parameter | Type | Unit | Default | Description |
|-----------|------|------|---------|-------------|
| `TYPE` | enum | — | `ALL` | Type to be transformed (see table below) |
| `FROM` | int/enum | — | 1 | First number, or `GRP` = select the group given in `TO` |
| `TO` | int/string | — | `*` | Last number (default `FROM` if `FROM` is given) |
| `INC` | int/enum | — | 1 | Increment, or `GRP` = group numbers, `FIT` = node sequence |
| `DNO` | int/enum | — | 0 | Offset of the new numbers; `0` = automatic, `SELF` = numbers unchanged (import only) |
| `DNON` | int | — | 0 | Offset of the new node numbers |
| `WIDE` | float | `[m]` | 0 | Copy only elements farther from the plane than this distance |
| `XMIN`…`ZMAX` | float | `[m]` | — | Selection box |
| `PROP` | enum | — | `OLD` | Properties of the new elements (as for `TRAN`) |
| `FIX` | string | — | — | Support conditions the new nodes may inherit |
| `A`…`C` | float | — | 0 | Coefficients of the plane A·x + B·y + C·z = DIST |
| `DIST` | float | `[m]` | 0 | Distance of the plane from the origin (for a unit normal vector) |
| `MP1`…`MP3` | int | — | — | Three nodes in the mirror plane (instead of A, B, C, DIST) |
| `FAC` | float | `[-]` | 1.0 | Scaling of the distance to the plane |

**TYPE — type:**

| Value | Meaning |
|-------|---------|
| `ALL` | All elements and nodes |
| `NODE` | Nodes |
| `EDGE` | Nodes of an edge |
| `KINE` | Constraints of the selected nodes |
| `BEAM` | Beam elements |
| `TRUS` | Truss elements |
| `CABL` | Cable elements |
| `SPRI` | Spring elements |
| `QUAD` | Shell elements |
| `BRIC` | Solid elements |

**PROP — properties:**

| Value | Meaning |
|-------|---------|
| `OLD` | Keep the properties of the original (default) |
| `NEW` | Use the current `PROP` values for all types |
| `B` | … for beams only |
| `T` | … for trusses only |
| `C` | … for cables only |
| `Q` | … for QUADs only |
| `H` | … for BRICs only |

> Elements that cross the plane are not mirrored with the default `WIDE`.
> Further `FROM` keywords exist only in the `.err` file (`REF`, `FIT`): not documented — do not use.
> Further `INC` keywords exist only in the `.err` file (`REF`): not documented — do not use.
> Further `TYPE` keywords exist only in the `.err` file (`BOUN`, `SPT`, `SLN`, `GPT`, `GLN`): not documented — do not use.

**Typical usage:**
```
MIRR ALL A 1.0 DIST 20.0[m]        $ plane x = 20 m
```

---

### EXTR — Extrude

Creates elements of the next higher dimension by sweeping existing elements along a path.

**Syntax:**
```
EXTR TYPE FROM TO INC PATH V1 V2 ... V3 DIV SREF OPT SNAP FLIP
```

| Parameter | Type | Unit | Default | Description |
|-----------|------|------|---------|-------------|
| `TYPE` | enum | — | — | Source element type (see table below) |
| `FROM` | int/enum | — | — | First number, or selection keyword (see table below) |
| `TO` | int/string | — | `FROM` | Last number, or number of the selected group, edge, line or area |
| `INC` | int | — | 1 | Increment |
| `PATH` | enum | — | — | Type of path (see table below) |
| `V1` | float/int | — | — | `DIR`: X component in m; otherwise number of the path or first node (negative = reversed) |
| `V2`…`V3` | float | — | — | `DIR`: Y and Z component in m; `FIT`: second node in `V2` |
| `DIV` | int | — | — | Number of layers; required for `PATH DIR` |
| `SREF` | int | — | — | Node of the source that is moved to the start of the path |
| `OPT` | string | — | — | `R` = rotate the source with the line (`PATH SLN` only) |
| `SNAP` | enum | — | `YES` | Use of existing nodes (see table below) |
| `FLIP` | enum | — | `NO` | `YES` / `NO`: invert the local z-axis of new QUADs |

**TYPE — source and result:**

| Value | Meaning |
|-------|---------|
| `NODE` | Nodes → beams |
| `NODT` | Nodes → trusses |
| `NODC` | Nodes → cables |
| `EDGE` | Edge → QUADs |
| `BEAM` | Beams → QUADs |
| `SLN` | Structural line → QUADs |
| `QUAD` | QUADs → BRICs |
| `SAR` | Structural area → BRICs |
| `SPRI` | Springs → layers of springs |
| `FIX` | Support conditions → layers of supports |
| `KINE` | Constraints → layers of constraints |

**FROM — selection keywords:**

| Value | Meaning |
|-------|---------|
| `GRP` | Primary group given in `TO` |
| `EDGE` | Edge given in `TO` |
| `SLN` | Structural line given in `TO` |
| `SAR` | Structural area given in `TO` |

**PATH — path:**

| Value | Meaning |
|-------|---------|
| `DIR` | Straight, vector `V1`, `V2`, `V3` |
| `EDGE` | Along an edge |
| `FIT` | Along the node sequence between two nodes |
| `SLN` | Along a structural line |

**SNAP — existing nodes:**

| Value | Meaning |
|-------|---------|
| `YES` | Connect to nodes at the same position |
| `NO` | Always create new nodes |
| `TOPO` | Prefer nodes that are already connected by an element (slow) |

> Define the properties of the new elements before with `GRP` and a `PROP` record.
> Delete source elements that were only a template afterwards with `DEL`.
> The reference area of extruded springs is calculated automatically. Check it in the output.
> Further `TYPE` keywords exist only in the `.err` file (`TRUS`, `CABL`): not documented — do not use.

**Typical usage:**
```
GRP 10 TITL 'Volume'
BRIC PROP MNO 1
EXTR TYPE QUAD FROM GRP TO 1 PATH DIR V1 0 V2 0 V3 5.0 DIV 10
```

---

### LOFT — Loft Between Two Meshes

Creates elements between a source and a target edge or area.

**Syntax:**
```
LOFT TYPE IDSC IDTG REFS REFT DIV OPT FLIP
```

| Parameter | Type | Unit | Default | Description |
|-----------|------|------|---------|-------------|
| `TYPE` | enum | — | — | Type of source and target (see table below) |
| `IDSC` | int/string | — | — | Number of the source |
| `IDTG` | int/string | — | — | Number of the target |
| `REFS` | int | — | — | Reference node of the source |
| `REFT` | int | — | — | Corresponding node of the target |
| `DIV` | int | — | — | Number of layers |
| `OPT` | string | — | `EQ` | Detection of connecting edges `E`, QUADs `Q`, BRIC faces `B`; combinable; `-` = none |
| `FLIP` | — | — | — | **not documented — do not use** |

**TYPE — source and target:**

| Value | Meaning |
|-------|---------|
| `EDGE` | Node sequences → QUADs |
| `SLN` | Structural lines → QUADs |
| `QGRP` | Groups of QUADs → BRICs |
| `SAR` | Structural areas → BRICs |

> Source and target need meshes with the same topology.

**Typical usage:**
```
LOFT TYPE SAR IDSC 1 IDTG 2 DIV 10 OPT E
```

---

### UMSH — Unstructured Mesh

Generates a free mesh in an area or volume bounded by the following `UBND` records.

**Syntax:**
```
UMSH TYPE HMAX PROG SAR
```

| Parameter | Type | Unit | Default | Description |
|-----------|------|------|---------|-------------|
| `TYPE` | enum | — | — | Type of mesh (see table below) |
| `HMAX` | float | `[m]` | `*` | Maximum element size on the edges (2D) |
| `PROG` | float | `[-]` | 1.25 | Size ratio of neighbouring elements |
| `SAR` | int | — | — | Structural area to mesh (2D); no `UBND` needed |

**TYPE — type of mesh:**

| Value | Meaning |
|-------|---------|
| `QUAD` | Quadrilateral elements |
| `TRI` | Triangular elements |
| `TET` | Tetrahedra; the surface must already be meshed with QUADs |

> For free meshes of slabs and shells SOFIMSHC is normally the better choice.

**Typical usage:**
```
GRP 10
QUAD PROP MNO 1 T 250[mm]
UMSH TYPE QUAD HMAX 0.5[m] PROG 1.5
UBND TYPE OUT SEL NODE N1 1 N2 2 N3 3 N4 4
UBND TYPE IN SEL NODE N1 5 N2 6 N3 7 N4 8        $ opening
```

---

### UBND — Boundary for UMSH

Defines an outer boundary, an opening or a constraint of the preceding `UMSH`.

**Syntax:**
```
UBND TYPE SEL X ... Z N1 ... N32
```

| Parameter | Type | Unit | Default | Description |
|-----------|------|------|---------|-------------|
| `TYPE` | enum | — | — | Type of boundary (see table below) |
| `SEL` | enum | — | — | How the boundary is given (see table below) |
| `X`…`Z` | float | `[m]` | — | Point inside the volume (`SEL COOR`) |
| `N1`…`N32` | int/string | — | — | Nodes, edges, areas or groups |

**TYPE — boundary:**

| Value | Meaning |
|-------|---------|
| `OUT` | Outer boundary |
| `IN` | Opening or void |
| `CONS` | Prescribed nodes or edges inside the mesh (2D) |

**SEL — selection:**

| Value | Meaning |
|-------|---------|
| `NODE` | List of nodes in order, closed automatically (2D) |
| `FIT` | As `NODE`, following existing node sequences (2D) |
| `EDGE` | List of edges (2D) |
| `QREF` | List of structural areas (3D) |
| `QGRP` | List of groups (3D) |
| `COOR` | Point inside the volume (3D) |
| `AUTO` | Find all inner voids (3D, `TYPE IN`) |

> All `OUT` records of one 2D mesh must use the same `SEL`. In 3D the options can be mixed.

**Typical usage:**
```
UBND TYPE OUT SEL EDGE N1 11 N2 12 N3 13 N4 14
```

---

### INTF — Interface Elements

Separates the elements along a structural area and connects them with springs, e.g. between wall and soil.

**Syntax:**
```
INTF OPT TYPE REFT NO D MNO CP CT
```

| Parameter | Type | Unit | Default | Description |
|-----------|------|------|---------|-------------|
| `OPT` | enum | — | — | `CONT` = continue the previous record (areas of one connected surface) |
| `TYPE` | enum | — | `SPRI` | Type of interface element: `SPRI` |
| `REFT` | enum | — | `SAR` | Type of reference (see table below) |
| `NO` | int | — | — | Reference number; the sign selects the side |
| `D` | float | `[mm]` | — | Gap between the surfaces; give an explicit unit |
| `MNO` | int | — | — | Material number of the interface |
| `CP` | float | `[kN/m³]` | 0 | Axial spring constant |
| `CT` | float | `[kN/m³]` | 0 | Lateral spring constant |

**REFT — reference:**

| Value | Meaning |
|-------|---------|
| `SAR` | Structural area |
| `QREF` | Region of QUADs |
| `QGRP` | Group of QUADs |

> Areas that share edges must be processed together with `OPT CONT`.
> `D` is only meant for checking the mesh; leave it out in the analysis.
> The manual lists `D` in m, the `.err` file assigns the thickness unit (mm). Always write the unit.

**Typical usage:**
```
INTF TYPE SPRI REFT SAR NO 5 CP 1E5 CT 1E4
INTF OPT CONT TYPE SPRI REFT SAR NO 6 CP 1E5 CT 1E4
```

---

### RSET — Result Set

Groups single results (forces, reactions, displacements) that MAXIMA or ELLA shall superpose with their corresponding values.

**Syntax:**
```
RSET ID SET ITEM UNIT NO NG X OPT TITL
```

| Parameter | Type | Unit | Default | Description |
|-----------|------|------|---------|-------------|
| `ID` | string | — | — | Identifier of the set or of the item, up to 4 characters, starting with a letter |
| `SET` | string | — | — | Element type or a formula starting with `=` |
| `ITEM` | string | — | — | Result component |
| `UNIT` | string | — | — | Unit of a formula |
| `NO` | int | — | — | Element or node number |
| `NG` | int | — | — | Group or material number |
| `X` | float | `[m]` | — | Position in a beam |
| `OPT` | string | — | — | `S` = new line in the result table |
| `TITL` | string | — | — | Title, up to 32 characters |

**SET — common sets and their components:**

| Value | Meaning |
|-------|---------|
| `NODE` | `UX`, `UY`, `UZ`, `URX`, `URY`, `URZ`, `PX`, `PY`, `PZ`, `MX`, `MY`, `MZ` |
| `BEAM` | `N`, `VY`, `VZ`, `MT`, `MY`, `MZ`, `UX`, `UY`, `UZ` |
| `TRUS` | `N`, `V` |
| `CABL` | `N`, `V` |
| `SPRI` | `P`, `PT`, `PTX`, `PTY`, `PTZ`, `M`, `V`, `PHI` |
| `QUAD` | `MXX`, `MYY`, `MXY`, `VX`, `VY`, `NX`, `NY`, `NXY` |
| `QNOD` | As `QUAD`, at nodes |
| `BRIC` | `SIGX`, `SIGY`, `SIGZ`, `TVXY`, `TVXZ`, `TVYZ` |
| `BNOD` | As `BRIC`, at nodes |

> A set starts with a header (`ID` and `TITL`), followed by one record per item. The maximum is 255 results.
> `RSET 'DEL'` deletes all sets.

**Typical usage:**
```
RSET ID 'A1' TITL 'Bearings axis 1'
RSET ID 'P1' SET SPRI ITEM P NO 9001
RSET ID 'P2' SET SPRI ITEM P NO 9002
```

---

### EXPO — Export

Writes the system to a SOFIMSHA input file or another format.

**Syntax:**
```
EXPO OPT TO PASS
```

| Parameter | Type | Unit | Default | Description |
|-----------|------|------|---------|-------------|
| `OPT` | int/enum | — | 63 | Sum of `1` nodes, `2` springs and boundaries, `4` beams, cables and trusses, `8` QUADs, `16` BRICs; or a keyword (see table below) |
| `TO` | string | — | `*` | File name; default `<project>_SYS.DAT` |
| `PASS` | string | — | — | Password of the database |

**OPT — other formats:**

| Value | Meaning |
|-------|---------|
| `VTK` | VTK file (surfaces) |
| `DOLF` | Files for the DOLFYN preprocessor |
| `DOLG` | Finite volume mesh for DOLFYN |

> Further `OPT` keywords exist only in the `.err` file (`PHY`, `PHY0`, `PHY1`, `PHY2`, `PHY3`, `PHY4`, `PHY5`, `PHY6`, `PHY7`, `DOL0`, `DOL1`, `DOL2`, `DOL3`, `DOL4`, `DOL5`, `DOL6`, `DOL7`, `VTK0`, `VTK1`, `VTK2`, `VTK3`, `VTK4`, `VTK5`, `VTK6`, `VTK7`): not documented — do not use.

**Typical usage:**
```
EXPO OPT 63 TO 'model_sys.dat'
```

---

### IMPO — Import

Selects another database as source for `TRAN` and `MIRR`, or imports a file.

**Syntax:**
```
IMPO OPT FROM PASS DEFO FACT XREF ... ZREF PHIZ
```

| Parameter | Type | Unit | Default | Description |
|-----------|------|------|---------|-------------|
| `OPT` | string | — | `*` | Data to import; depends on the file type |
| `FROM` | string | — | — | File name with extension: `.CDB`, `.STL`, `.DGF`, `.FVI` |
| `PASS` | string | — | — | Password of the file |
| `DEFO` | int | — | — | Load case whose deformations are added to the coordinates |
| `FACT` | float | `[-]` | 1.0 | Factor for these deformations |
| `XREF`…`ZREF` | float | `[m]` | 0 | Reference point |
| `PHIZ` | float | `[°]` | 0 | Rotation |

> A `.CDB` is not copied. It becomes the source for the following `TRAN` or `MIRR`. An empty `IMPO` switches back to the own database.
> The generic import with `IMPD` data records writes directly into the database without any check. Do not use it for models that are analysed.

**Typical usage:**
```
IMPO FROM 'bridge_stage1.cdb'
TRAN ALL DNO SELF
```

---

### ECHO — Output Control

Controls the printed output.

**Syntax:**
```
ECHO OPT VAL X Y Z NFIT
```

| Parameter | Type | Unit | Default | Description |
|-----------|------|------|---------|-------------|
| `OPT` | enum | — | `FULL` | Output category (see table below) |
| `VAL` | enum/int | — | `YES` | `NO`, `YES`, `FULL` or `EXTR`; for `SYST` also a bit pattern |
| `X` | — | — | — | **not documented — do not use** |
| `Y` | — | — | — | **not documented — do not use** |
| `Z` | — | — | — | **not documented — do not use** |
| `NFIT` | — | — | — | **not documented — do not use** |

**OPT — output category:**

| Value | Meaning |
|-------|---------|
| `FULL` | All categories |
| `MAT` | Materials |
| `SECT` | Cross-sections |
| `NODE` | Nodes |
| `BEAM` | Beams, trusses and cables |
| `QUAD` | Shell elements |
| `BRIC` | Solid elements |
| `BOUN` | Springs and boundary elements |
| `SYST` | System values, groups and statistics |
| `STAT` | Statistics of the run |

> Repeat the record name `ECHO` on every line. Otherwise `NODE`, `BEAM` or `QUAD` would be read as a new record.
> Further `OPT` keywords exist only in the `.err` file (`GEOM`, `BOX`): not documented — do not use.

**Typical usage:**
```
ECHO FULL NO
ECHO SYST YES
```

---

## Complete SOFIMSHA Block Example

### Example 1 — Two-span beam, 2 x 20 m, 20 elements

The node line is the top edge of the section (`NP -1`, section with origin at the top, e.g. `SREC ... REF Z-`). `TENDON.md` and `CSM.md` continue this example.

```
+PROG SOFIMSHA
HEAD Two-span beam 2 x 20 m

!*!Label System
SYST 3D GDIV 1000 GDIR NEGZ

!*!Label Nodes every 2 m
NODE NO (1 21 1) X (0 2.0) Y 0 Z 0

!*!Label Supports
NODE NO 1 FIX PPMX                 $ fixed bearing
NODE NO 11 FIX XPMX                $ sliding in X
NODE NO 21 FIX XPMX                $ sliding in X

!*!Label Superstructure, one group per span
GRP 1 TITL 'Span 1'
BEAM NO (1 10 1) NA (1 1) NE (2 1) NCS 1 NP -1      $ beams 1001 to 1010
GRP 2 TITL 'Span 2'
BEAM NO (11 20 1) NA (11 1) NE (12 1) NCS 1 NP -1   $ beams 2011 to 2020

END
```

### Example 2 — Pier and bearings added to an existing system

Node 200 belongs to the superstructure and comes from SOFIMSHC. The pier is 8 m high; the system has `GDIR NEGZ`.

```
+PROG SOFIMSHA
HEAD Pier axis 2 with bearings

SYST REST
CTRL REST 2

!*!Label Nodes
TRAN NODE FROM 200 DZ -1.5[m] DNO 51000        $ node 51200, top of bearing
TRAN NODE FROM 200 DZ -1.5[m] DNO 52000        $ node 52200, bottom of bearing
TRAN NODE FROM 200 DZ -9.5[m] DNO 53000        $ node 53200, foot of the pier

!*!Label Coupling and Support
GRP 9 TITL 'Pier and bearings'
NODE NO 51200 FIX KF NR1 200                   $ rigid link to the superstructure
NODE NO 53200 FIX F                            $ fixed foot

!*!Label Bearing Springs
SPRI NO 1 NA 51200 NE 52200 DZ 1 CP 1E7        $ vertical
SPRI NO 2 NA 51200 NE 52200 DY 1 CP 1E6        $ transverse
SPRI NO 3 NA 51200 NE 52200 DX 1 CP 1.0        $ longitudinal, sliding

!*!Label Pier
BEAM MESH NA 53200 NE 52200 NCS 9 DIV 4 KR POSY

END
```

### Example 3 — Rectangular slab with line supports

```
+PROG SOFIMSHA
HEAD Slab 6 x 4 m

SYST 2DSL GDIV 1000 GDIR NEGZ

NODE NO 1 X 0.0[m] Y 0.0[m]
NODE NO 2 X 6.0[m] Y 0.0[m]
NODE NO 3 X 6.0[m] Y 4.0[m]
NODE NO 4 X 0.0[m] Y 4.0[m]

GRP 1 TITL 'Slab'
QUAD MESH N1 1 N2 2 N3 3 N4 4 M 12 N 8 MNO 1 MRF 2 T 200[mm]

!*!Label Supports along the edges x = 0 and x = 6 m
SBOX A1X 0.0[m] A1Y 0.0[m] A1Z -0.1[m] B1X 0.0[m] B1Y 4.0[m] B1Z 0.1[m]
SBOX A1X 6.0[m] A1Y 0.0[m] A1Z -0.1[m] B1X 6.0[m] B1Y 4.0[m] B1Z 0.1[m] OPT OR
MOD NODE FIX PZ

END
```

## Unit Summary for SOFIMSHA

| Quantity | Unit | Parameters |
|----------|------|------------|
| Coordinates, lengths, eccentricities | `[m]` | `X`, `Y`, `Z`, `DX`…`DZ`, `XA`…`ZE`, `XMIN`…`ZMAX`, `TOL`, `HMAX`, `DIST`, `GAP` |
| Thickness | `[mm]` | `T`, `T1`…`T4` (QUAD), `D` (INTF) |
| Forces of trusses and cables | `[kN]` | `PRE`, `CRAC`, `YIEL` (TRUS, CABL) |
| Bedding and spring constants (per area) | `[kN/m³]` | `C`, `CT` (QUAD), `CP`, `CT` (SPRI, INTF) |
| Spring stresses | `[kN/m²]` | `PRE`, `CRAC`, `YIEL`, `COH` (SPRI) |
| Angles | `[°]` | `DROT`, `PHIX`…`PHIZ`, `PHIG`, `ALPH`, `BETA`, `THET` |
| Masses | `[t]`, `[t·m²]` | `MX`…`MZ`, `MXX`…`MYZ` |

> The unit of `TX`, `TY`, `TXY`, `TD` (QUAD), `CA`, `CE` (BOUN), `MB` (MASS) and `UX`…`UW` (ADDM, FLEX) depends on the context (unit id 9999). Always write it explicitly: `TX 200[mm]`, `CA 3.2E5[kN/m2]`.
> Point springs: enter `CP`, `CT` and `CM` as plain numbers in kN/m and kNm/rad (`AR` = 1).
> `CTRL` values, `DIV`, factors, numbers and `V1`…`V3` of `EXTR` (in m) take no unit annotation.
