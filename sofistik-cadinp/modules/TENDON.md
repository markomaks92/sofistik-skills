# Module: TENDON — Geometry and Forces of Prestressing Tendons

## Purpose

TENDON creates the geometry of ducts and tendons, intersects them with beams or shell elements, calculates the losses from friction and wedge slip, and stores the prestressing as loads in the database. ASE or CSM analyse these loads; AQB and BEMESS use the tendons in the cross-section design.

Sources: `tendon.err` (header version 200670) for syntax; TENDON Manual 2026, Service Pack 2026-6, for meanings and rules.

## Load this file when

The user requests prestressing: post-tensioned or pre-tensioned beams, bridges, slabs or shells, external tendons, or a tendon force diagram.

## Prerequisites

1. **AQUA** — prestressing steel (`STEE TYPE Y`), concrete, cross-sections
2. **SOFIMSHC** or **SOFIMSHA** — complete system with beams or shell elements; geometry axes (`GAX`) if tendons follow an axis
3. **SOFILOAD** — action for prestress (`ACT P`) if the results are superposed

> TENDON runs **after** the system generation and **before** ASE or CSM. Volume elements (BRIC) cannot be prestressed.

## Module block template

```
+PROG TENDON
HEAD <description>

!*!Label Prestressing System
SYSP NOPS 1 MAT 11 ZV 3848[kN] AZ 2850[mm2] LITZ 19 MINR 6.50[m] BETA 0.30 MUE 0.20 ECC 10[mm] SP 6[mm] DO 97[mm]

!*!Label Reference Axis and Spans
AXES NOH 1 TYPE AUTO VAL1 1 VAL2 21 KIND BEAM

!*!Label Duct Geometry
TGEO NOG 1 NOH 1 NOPS 1
PTUV TYPE REFX S 0.0 U 0.0[m] V 0.60[m]
PTUV TYPE REFX S 20.0 U 0.0[m] V 1.35[m] DVS 0
PTUV TYPE REFX S 40.0 U 0.0[m] V 0.60[m]

!*!Label Stressing and Tendons
CS ICS1 11 ICS2 12
PSIG KIND RI ANWS TS
TEND NOT 1 NOG 1 NTEN 4 LC 3

END
```

> **Key rules:**
> - Fixed order: `SYSP` → `AXES` (→ `TOPP`) → `TGEO` + `PTUV`/`PTSV` → `CS`, `PSIG`/`PFAC`/`PDEF` → `TEND`.
> - `CS`, `PDAT`, `FRIC`, `PSIG`, `PAAS`, `PFAC` and `PDEF` are attributes of the **following** `TEND` records and stay active until they are changed.
> - Every tendon needs one stressing definition (`PSIG`, `PAAS`, `PFAC` or `PDEF`) before it. Do not mix them in one block.
> - **Always write item names.** The records contain hidden old items, so positional input shifts.
> - `V` counts from the origin of the cross-section in local z, not from the centroid. Therefore generate prestressed beams with `BEAM ... NP -1` (SOFIMSHA; the node line is the section origin) and place the section origin at the top edge (e.g. `SREC ... REF Z-`). `V` is then the depth below the top edge.
> - Wobble without unit is in °/m. Write `[1/m]` for Eurocode values.
> - Elastic shortening is not included in the tendon forces.
> - Data of the prestressing system must come from the user or an approval. Mark assumed values clearly.
> - When tendons are changed, delete the old ones first with `TDEL` in a separate block.

## Commands

| Command | Purpose |
|---------|---------|
| `CTRL` | Control Options |
| `ECHO` | Output Control |
| `TDEL` | Delete Tendons |
| `SYSP` | Prestressing System |
| `SYSS` | System for Pre-Tensioning |
| `AXES` | Reference Axis |
| `TOPP` | Span Positions |
| `GRP` | Group Selection |
| `TGEO` | Duct Geometry |
| `PTUV` | Points of a Spline Duct |
| `PTSV` | Points of a Polygonal Duct |
| `CS` | Construction Stages of the Tendon |
| `PDAT` | Additional Tendon Data |
| `FRIC` | Additional Friction |
| `PSIG` | Stress Limits, Eurocode |
| `PAAS` | Stress Limits, AASHTO |
| `PFAC` | Force Limits by Factors |
| `PDEF` | Manual Stressing |
| `TEND` | Tendon |
| `SLAB` | Slab Tendon |
| `SLBS` | Points of a Slab Tendon |
| `GEOX` | Export of the Geometry |
| `EXPO` | Export of the Input |
| `SIZE` | Sheet Size |
| `PLOT` | Plots |
| `AND` | Combine Plots |
| `COLO` | Colours and Lines |
| `SCHH` | Font Sizes |

> The `.err` file also contains the records `TEST` and `QUAD`: not documented — do not use. Record names in lower case (`rots`, `load`, `modi`, `rfac`, `topl` …) are obsolete.

---

### CTRL — Control Options

Sets the tolerances for the intersection of tendons and elements.

**Syntax:**
```
CTRL OPT VAL
```

| Parameter | Type | Unit | Default | Description |
|-----------|------|------|---------|-------------|
| `OPT` | enum | — | — | Control option (see table below) |
| `VAL` | float | — | `*` | Value in m; the annotation `[m]` is allowed |

**OPT — control options:**

| Value | Meaning |
|-------|---------|
| `OFFN` | Maximum distance normal to the element at which a tendon still counts as inside (default 0.5 m) |
| `OFFI` | Maximum distance in the plane of a QUAD (default 0.02 m); increase it for gaps between curved or adjoining meshes |
| `SNAP` | Tolerance for moving an intersection to the end of a beam (default 0.001 m) |

> Enter `CTRL` before the geometry records.
> Further `OPT` keywords exist only in the `.err` file (`WARN`, `SLAB`): not documented — do not use.
> Further `VAL` keywords exist only in the `.err` file (`NO`, `YES`): not documented — do not use.

**Typical usage:**
```
CTRL OFFN 0.7[m]
CTRL SNAP 0.05[m]
```

---

### ECHO — Output Control

Controls the printed output.

**Syntax:**
```
ECHO OPT VAL
```

| Parameter | Type | Unit | Default | Description |
|-----------|------|------|---------|-------------|
| `OPT` | enum | — | `FULL` | Output category (see table below) |
| `VAL` | enum | — | `YES` | `NO` none, `YES` normal, `FULL` extended |

**OPT — output category:**

| Value | Meaning |
|-------|---------|
| `FULL` | All categories |
| `SYSP` | Prestressing systems |
| `AXES` | Reference axes |
| `TOPP` | Span definitions |
| `TGEO` | Duct geometry |
| `TEND` | Overview of the tendons |
| `GEOM` | Tendon geometry |
| `LOAD` | Tendon loads and friction losses |
| `SLAB` | Slab tendons; `FULL` exports them to a .dat file |
| `MASS` | Steel masses |
| `COND` | Overview of all tendons |
| `PLOT` | Plots on or off |

> Further `VAL` keywords exist only in the `.err` file (`OFF`, `EXTR`): not documented — do not use.

**Typical usage:**
```
ECHO TEND FULL
ECHO MASS YES
```

---

### TDEL — Delete Tendons

Deletes axes, ducts and tendons from the database, including the loads that TENDON created from them.

**Syntax:**
```
TDEL AXES TGEO TEND GEO
```

| Parameter | Type | Unit | Default | Description |
|-----------|------|------|---------|-------------|
| `AXES` | int | — | 0 | Number of the reference axis; `0` = all |
| `TGEO` | int | — | 0 | Number of the duct geometry; `0` = all |
| `TEND` | int | — | 0 | Number of the tendon; `0` = all |
| `GEO` | — | — | — | **not documented — do not use** |

> Deleting an axis also deletes its ducts, tendons and loads. Deleting a duct also deletes its tendons.
> Put `TDEL` in its **own** `+PROG TENDON` block before the block with the new input.

**Typical usage:**
```
TDEL AXES 0 TGEO 0 TEND 0          $ delete everything
```

---

### SYSP — Prestressing System

Defines strands, reference force, friction and anchor data of a post-tensioning system.

**Syntax:**
```
SYSP NOPS MAT ZV AZ LITZ MINR BETA BETG MUE MUE- ECC CDIS CEDG SP SF LPRE LFIX DO TITL
```

| Parameter | Type | Unit | Default | Description |
|-----------|------|------|---------|-------------|
| `NOPS` | int | — | — | Number of the prestressing system |
| `MAT` | int | — | — | Material number of the prestressing steel (AQUA `STEE TYPE Y`) |
| `ZV` | float | `[kN]` | — | Reference force of one tendon, e.g. the force after anchoring; basis for `PFAC`, `PDEF` factors and force plots |
| `AZ` | float | `[mm²]` | — | Steel area of one tendon (all strands) |
| `LITZ` | int | — | 1 | Number of strands or wires |
| `MINR` | float | `[m]` | — | Smallest permissible radius of curvature |
| `BETA` | float | `[°/m]` | — | Wobble (unintentional angular change per length) |
| `BETG` | float | `[°/m]` | `BETA` | Wobble in straight parts of `PTSV` geometries |
| `MUE` | float | `[-]` | — | Friction coefficient for stressing |
| `MUE-` | float | `[-]` | `MUE` | Friction coefficient for releasing |
| `ECC` | float | `[mm]` | 0 | Maximum eccentricity of the strands in the duct |
| `CDIS` | float | `[mm]` | 0 | Minimum clear distance between ducts (check only) |
| `CEDG` | float | `[mm]` | 0 | Minimum distance of the duct from the concrete edge (check only) |
| `SP` | float | `[mm]` | — | Slip at the stressing anchor |
| `SF` | float | `[mm]` | 0 | Additional elongation, e.g. at the fixed anchor; no effect on the forces |
| `LPRE` | float | `[mm]` | `*` | Straight length behind the stressing anchor (manual default 0.50) |
| `LFIX` | float | `[mm]` | `LPRE` | Straight length at the fixed anchor |
| `DO` | float | `[mm]` | — | Outer diameter of the duct |
| `TITL` | string | — | — | Title, up to 32 characters |

> **Always write the item names.** Hidden old items between them make positional input wrong.
> **Wobble unit:** the default is °/m. Eurocode values k are in rad/m; write them with a unit: `BETA 0.005[1/m]`. A value of 0.3 without unit means 0.3 °/m.
> The friction loss is e^(−μ·(θ + β·x)). Codes that use e^(−(μ·θ + K·x)) (AASHTO, IRC) need β = K / μ.
> The values come from the approval of the prestressing system. Never invent them for a real project; ask the user or mark them as assumptions.
> The manual gives the default of `LPRE` as 0.50 with unit mm. Give an explicit value and unit when straight end lengths matter.
> Obsolete items (`comp`, `tapp`, `no`, `sc`, `vp`, `vc`, `vf`, `lcop`, `di`) are still in the `.err` file: not documented — do not use.

**Typical usage:**
```
$ 19 strands 150 mm2
SYSP NOPS 1 MAT 11 ZV 3848[kN] AZ 2850[mm2] LITZ 19 MINR 6.50[m] BETA 0.30 MUE 0.20 $$
     ECC 10[mm] SP 6[mm] DO 97[mm] TITL '19 x 150 mm2'
```

---

### SYSS — System for Pre-Tensioning

Short form of `SYSP` for tendons with immediate bond.

**Syntax:**
```
SYSS NOPS MAT ZV AZ LITZ TITL
```

| Parameter | Type | Unit | Default | Description |
|-----------|------|------|---------|-------------|
| `NOPS` | int | — | — | Number of the prestressing system |
| `MAT` | int | — | — | Material number of the prestressing steel |
| `ZV` | float | `[kN]` | — | Reference force of one tendon |
| `AZ` | float | `[mm²]` | — | Steel area of one tendon |
| `LITZ` | int | — | 1 | Number of strands or wires |
| `TITL` | string | — | — | Title, up to 32 characters |

> Installation and bond must be in the same construction stage: `CS ICS1 11 ICS2 11`.

**Typical usage:**
```
SYSS NOPS 2 MAT 11 ZV 195[kN] AZ 150[mm2] LITZ 1 TITL 'Strand 150 mm2'
```

---

### AXES — Reference Axis

Defines the axis along which ducts are described. Its stations are the coordinate S of all later records.

**Syntax:**
```
AXES NOH TYPE VAL1 ... VAL3 KIND S TITL
```

| Parameter | Type | Unit | Default | Description |
|-----------|------|------|---------|-------------|
| `NOH` | int | — | 1 | Number of the reference axis |
| `TYPE` | enum | — | `NODE` | Definition of the axis (see table below) |
| `VAL1`…`VAL3` | float/string | — | — | Values depending on `TYPE` |
| `KIND` | enum | — | `BEAM` | Elements to be prestressed (see table below) |
| `S` | float | — | 0 | Station of the start (first record of the axis only) |
| `TITL` | string | — | — | Title, up to 32 characters |

**TYPE — definition of the axis:**

| Value | Meaning |
|-------|---------|
| `AUTO` | `VAL1` start node, `VAL2` end node; the beams between them are found automatically (negative numbers = beams) |
| `BEAM` | Sequence of beams from `VAL1` to `VAL2`, increment `VAL3` (default 1) |
| `NODE` | Sequence of nodes from `VAL1` to `VAL2`, increment `VAL3` (default 1) |
| `SLN` | Structural line `VAL1`; several records for several lines |
| `REFX` | Existing geometry axis (`GAX` in SOFIMSHC) with name `VAL1`, secondary axis `VAL2` |
| `POLY` | Polygon point X = `VAL1`, Y = `VAL2`, Z = `VAL3`; one record per point |

**KIND — elements:**

| Value | Meaning |
|-------|---------|
| `BEAM` | Beam elements only |
| `QUAD` | Shell elements only |
| `AUTO` | Both; the element that contains the duct is selected |

> `AUTO`, `BEAM`, `NODE` and `SLN` only work with beams (`KIND BEAM`). For slabs and shells use `REFX` or `POLY` with `KIND QUAD`.
> Element numbers are full numbers including the group (e.g. 1001).

**Typical usage:**
```
AXES NOH 1 TYPE AUTO VAL1 1 VAL2 21 KIND BEAM TITL 'Main girder'
AXES NOH 2 TYPE REFX VAL1 'A1' KIND QUAD
```

---

### TOPP — Span Positions

Divides a reference axis into spans, so that tendon points can be given as span positions.

**Syntax:**
```
TOPP NOH KIND S SP
```

| Parameter | Type | Unit | Default | Description |
|-----------|------|------|---------|-------------|
| `NOH` | int | — | — | Number of the reference axis |
| `KIND` | enum | — | `NODE` | Meaning of `S` (see table below) |
| `S` | float/int | — | — | Position of the support: node number or station |
| `SP` | int | — | — | Number of the span that starts here |

**KIND — meaning of S:**

| Value | Meaning |
|-------|---------|
| `NODE` | Node number |
| `REFX` | Station on the reference axis |

> `SP` increases by one from support to support. First value `1` = no cantilever at the start, `0` = cantilever at the start. Last value negative = no cantilever at the end.
> Span position 1.4 is then the point at 40 % of span 1.
> Lists are possible: `S 1,11,21 SP 1,2,-3`.
> Further `KIND` keywords exist only in the `.err` file (`AXIS`, `REFB`): not documented — do not use.

**Typical usage:**
```
$ Two spans, supports at nodes 1, 11 and 21
TOPP NOH 1 KIND NODE S 1 SP 1
TOPP NOH 1 KIND NODE S 11 SP 2
TOPP NOH 1 KIND NODE S 21 SP -3
```

---

### GRP — Group Selection

Selects the element groups with which the following ducts are intersected.

**Syntax:**
```
GRP NO CMD
```

| Parameter | Type | Unit | Default | Description |
|-----------|------|------|---------|-------------|
| `NO` | int/string | — | `ALL` | Primary group number, secondary group name, or `'ALL'` |
| `CMD` | enum | — | `ON` | `ON` select, `OFF` deselect |

> Without `GRP` all groups are active. The first `GRP NO n CMD ON` leaves only this group active; further records add groups.
> A secondary group has priority over a primary group.
> Attribute record: enter it before `TGEO`. `GRP NO 'ALL' CMD ON` resets the selection.

**Typical usage:**
```
GRP NO 1 CMD ON
GRP NO 2 CMD ON
```

---

### TGEO — Duct Geometry

Starts the definition of a duct. The points follow as `PTUV` or `PTSV` records.

**Syntax:**
```
TGEO NOG NOH NOPS XREF TITL GUID ELEM
```

| Parameter | Type | Unit | Default | Description |
|-----------|------|------|---------|-------------|
| `NOG` | int | — | — | Number of the duct geometry |
| `NOH` | int | — | — | Number of the reference axis |
| `NOPS` | int | — | — | Number of the prestressing system |
| `XREF` | string | — | — | Existing geometry axis used as duct (no points needed) |
| `TITL` | string | — | — | Title, up to 32 characters |
| `GUID` | string | — | — | 128-bit identifier as hexadecimal string |
| `ELEM` | enum | — | `AXES` | Elements to be prestressed (see table below) |

**ELEM — elements:**

| Value | Meaning |
|-------|---------|
| `AXES` | As defined by the reference axis |
| `BEAM` | Beam elements only |
| `QUAD` | Shell elements only |
| `AUTO` | Both; the element that contains the duct is selected |

> **Always write the item names** (`NOPS 1`); hidden old items lie between them.
> Three ways to describe a duct: spline (`PTUV`, internal tendons), polygon (`PTSV`, external tendons), or an existing curve (`XREF`).
> Obsolete items (`posi`, `delt`) are still in the `.err` file: not documented — do not use.

**Typical usage:**
```
TGEO NOG 1 NOH 1 NOPS 1 TITL 'Duct 1'
```

---

### PTUV — Points of a Spline Duct

Defines a point of a parabolic (spline) duct relative to the reference axis.

**Syntax:**
```
PTUV TYPE S X CSP U V DUS DVS DL DR RH RV RL KIND
```

| Parameter | Type | Unit | Default | Description |
|-----------|------|------|---------|-------------|
| `TYPE` | enum | — | `BEAM` | Meaning of `S` (see table below) |
| `S` | float | — | 0 | Position along the axis |
| `X` | float | `[m]` | 0 | Position on the beam (`TYPE BEAM` only) |
| `CSP` | string | — | — | Named point of the cross-section as origin for `U` and `V` |
| `U` | float | `[m]` | — | Distance in local y (horizontal) |
| `V` | float | `[m]` | — | Distance in local z (vertical, positive in local z) |
| `DUS` | float | `[-]` | — | Horizontal inclination |
| `DVS` | float | `[-]` | — | Vertical inclination; `0` = horizontal tangent |
| `DL` | float | `[m]` | — | Straight length before the point |
| `DR` | float | `[m]` | — | Straight length after the point |
| `RH` | float | `[m]` | — | Horizontal radius |
| `RV` | float | `[m]` | — | Vertical radius |
| `RL` | float | `[m]` | — | Length on which the radius acts |
| `KIND` | enum | — | — | Type of anchor at this point (see table below) |

**TYPE — meaning of S:**

| Value | Meaning |
|-------|---------|
| `SPAN` | Span position (needs `TOPP`) |
| `REFX` | Station on the reference axis |
| `NODE` | Node number |
| `BEAM` | Beam number, position on the beam in `X` |

**KIND — anchor type:**

| Value | Meaning |
|-------|---------|
| `PRES` | Stressing anchor; straight length `SYSP LPRE` |
| `FIX` | Fixed anchor; straight length `SYSP LFIX` |

> `U` and `V` are measured from the reference axis, i.e. from the origin of the cross-section, not from the centroid. Check where the origin of the section lies (top edge, centroid) before entering `V`.
> For beams with default orientation local z points downwards: a larger `V` is a lower tendon.
> The default of `TYPE` is `BEAM`. Always give `TYPE`, best once in the header of a table (`TYPE=SPAN`).
> Give `DVS 0` at high and low points. Use `RV` and `RL` over supports to respect the minimum radius `SYSP MINR`.
> In a table use `-` for an item without value.
> Further `TYPE` keywords exist only in the `.err` file (`REFB`): not documented — do not use.
> Further `KIND` keywords exist only in the `.err` file (`COUP`, `PRFX`): not documented — do not use.

**Typical usage:**
```
$ Table: one line per point, positions as span positions
PTUV S      U      V      DVS   RV    RL   TYPE=SPAN
     1.0    0      0.60   -     -     -
     1.4    -      1.35   0     -     -
     2.0    -      0.15   0     9.0   1.0
     2.6    -      1.35   0     -     -
     3.0    -      0.60   -     -     -
```

---

### PTSV — Points of a Polygonal Duct

Defines a corner point of a straight-line duct with deviation radii, for example an external tendon.

**Syntax:**
```
PTSV TYPE S X U V R BLCK KIND
```

| Parameter | Type | Unit | Default | Description |
|-----------|------|------|---------|-------------|
| `TYPE` | enum | — | `BEAM` | Meaning of `S` (see table below) |
| `S` | float | — | 0 | Position along the axis |
| `X` | float | `[m]` | 0 | Position on the beam (`TYPE BEAM` only) |
| `U` | float | `[m]` | — | Distance in local y |
| `V` | float | `[m]` | — | Distance in local z |
| `R` | float | `[m]` | `MINR` | Radius of the deviator |
| `BLCK` | float | `[m]` | — | Length of the deviator block |
| `KIND` | enum | — | — | Type of anchor at this point (see table below) |

**TYPE — meaning of S:**

| Value | Meaning |
|-------|---------|
| `SPAN` | Span position (needs `TOPP`) |
| `REFX` | Station on the reference axis |
| `NODE` | Node number |
| `BEAM` | Beam number, position on the beam in `X` |

**KIND — anchor type:**

| Value | Meaning |
|-------|---------|
| `PRES` | Stressing anchor; straight length `SYSP LPRE` |
| `FIX` | Fixed anchor; straight length `SYSP LFIX` |

> The parts between the points remain straight, even if the reference axis is curved.
> The point is the intersection of the two tangents, not a point on the tendon.
> Without `R` and `BLCK` the radius is `SYSP MINR`. Radii below `MINR` are corrected.
> Further `TYPE` keywords exist only in the `.err` file (`REFB`): not documented — do not use.
> Further `KIND` keywords exist only in the `.err` file (`COUP`, `PRFX`): not documented — do not use.

**Typical usage:**
```
TGEO NOG 5 NOH 1 NOPS 1 TITL 'External tendon'
PTSV TYPE REFX S 0.0 U 0.0[m] V 0.30[m] KIND FIX
PTSV TYPE REFX S 14.0 U 0.0[m] V 1.20[m] R 6.5[m]
PTSV TYPE REFX S 20.0 U 0.0[m] V 0.30[m] R 6.5[m]
PTSV TYPE REFX S 26.0 U 0.0[m] V 1.20[m] R 6.5[m]
PTSV TYPE REFX S 40.0 U 0.0[m] V 0.30[m] KIND PRES
```

---

### CS — Construction Stages of the Tendon

Defines in which construction stages the following tendons are stressed, grouted and removed.

**Syntax:**
```
CS ICS1 ICS2 ICS3 TITL
```

| Parameter | Type | Unit | Default | Description |
|-----------|------|------|---------|-------------|
| `ICS1` | int | — | 1 | Stage of stressing |
| `ICS2` | int/enum | — | `ICS1` | Stage of grouting (bond); `NONE` or `9999` = never (external tendon) |
| `ICS3` | int | — | 0 | Stage of removal; `0` = never |
| `TITL` | string | — | — | Title, up to 32 characters |

> Attribute record: enter it before `TEND`.
> **Link to CSM:** `ICS1` must be the number of a `CS ... TYPE P` stage in CSM. CSM then activates the tendon loads automatically; do not list them in `CSM LC`.
> Proposed numbering for group stage 10: concrete 10, stressing 11, grouting 12.

**Typical usage:**
```
CS ICS1 11 ICS2 12
```

---

### PDAT — Additional Tendon Data

Defines force transfer without anchor and values for the crack width design.

**Syntax:**
```
PDAT FTL FTYP MATA AR UZ DZ
```

| Parameter | Type | Unit | Default | Description |
|-----------|------|------|---------|-------------|
| `FTL` | float | `[m]` | 0 | Transfer length of tendons without anchor (pre-tensioning) |
| `FTYP` | enum | — | `LINE` | Shape of the force transfer (see table below) |
| `MATA` | int | — | — | Material whose area is deducted, if not the section material |
| `AR` | float | `[mm²]` | `*` | Reference area for the crack width |
| `UZ` | float | `[mm]` | `*` | Circumference for the crack width |
| `DZ` | float | `[mm]` | `*` | Effective diameter |

**FTYP — force transfer:**

| Value | Meaning |
|-------|---------|
| `LINE` | Linear at both ends |
| `PARA` | Parabolic at both ends |
| `LLIN` | Linear, left end only |
| `RLIN` | Linear, right end only |
| `LPAR` | Parabolic, left end only |
| `RPAR` | Parabolic, right end only |

> Attribute record: enter it before `TEND`.
> `AR`, `UZ` and `DZ` refer to all `NTEN` tendons together.
> Obsolete items (`litz`, `fac`) are still in the `.err` file: not documented — do not use.

**Typical usage:**
```
PDAT FTL 0.80[m] FTYP LINE
```

---

### FRIC — Additional Friction

Adds friction in a part of the following tendons.

**Syntax:**
```
FRIC FROM TO BETA BETE TYPE
```

| Parameter | Type | Unit | Default | Description |
|-----------|------|------|---------|-------------|
| `FROM` | float | — | 0 | Start station |
| `TO` | float | — | 0 | End station |
| `BETA` | float | `[°/m]` | 0 | Additional wobble at the start |
| `BETE` | float | `[°/m]` | `BETA` | Additional wobble at the end |
| `TYPE` | enum | — | `ADD` | Superposition (see table below) |

**TYPE — superposition:**

| Value | Meaning |
|-------|---------|
| `ADD` | Sum of both values |
| `VECT` | Square root of the sum of squares |

> Attribute record: enter it before `TEND`. An empty `FRIC` record resets it.

**Typical usage:**
```
FRIC FROM 10.0 TO 15.0 BETA 0.005[1/m] TYPE ADD
```

---

### PSIG — Stress Limits, Eurocode

Stresses the following tendons to stress limits according to EN 1992. This is the standard record for Eurocode projects.

**Syntax:**
```
PSIG KIND ANWS KAPA KAPL K1 K2 K3 K4 K5 K6 K7 K8
```

| Parameter | Type | Unit | Default | Description |
|-----------|------|------|---------|-------------|
| `KIND` | enum | — | `RI` | Stressing ends (see table below) |
| `ANWS` | string/int | — | `TS` | Stressing sequence, combination of `T`, `R`, `W`, `S` (see table below) or sum of the bits |
| `KAPA` | float | `[-]` | `*` | Safety factor for friction against overstressing; `0` = off. Default from the National Annex |
| `KAPL` | enum | — | `SYMM` | Length for `KAPA` when stressing from both ends: `SYMM` whole tendon, `OPT` only the affected part |
| `K1` | float | — | `*` | Limit during stressing, factor of f_pk |
| `K2` | float | — | `*` | Limit during stressing, factor of f_p0.1k |
| `K3` | float | — | `*` | General limit after anchoring, factor of f_pk |
| `K4` | float | — | `*` | General limit after anchoring, factor of f_p0.1k |
| `K5` | float | — | `K3` | Limit at the stressing anchor, factor of f_pk |
| `K6` | float | — | `K4` | Limit at the stressing anchor, factor of f_p0.1k |
| `K7` | float | — | `K3` | Limit at the fixed anchor, factor of f_pk |
| `K8` | float | — | `K4` | Limit at the fixed anchor, factor of f_p0.1k |

**KIND — stressing ends:**

| Value | Meaning |
|-------|---------|
| `RI` | Stressing from the right end (end of the axis) |
| `LE` | Stressing from the left end (start of the axis) |
| `RILE` | First right, then left |
| `LERI` | First left, then right |

**ANWS — stressing sequence:**

| Value | Meaning |
|-------|---------|
| `T` | Stressing (bit `1`) |
| `R` | Releasing (bit `2`) |
| `W` | Re-stressing (bit `4`) |
| `S` | Wedge slip (bit `8`) |

> Attribute record: it must stand **before** `TEND`. It replaces an earlier `PSIG`, `PAAS`, `PFAC` or `PDEF`.
> For stressing from both ends a second record with another `ANWS` defines a different sequence for the second end.
> Without `K` values the limits of the design code are used. `K3` and `K4` correspond to k7 and k8 of the Eurocode.
> Values below 10 are factors, values from 10 are stresses in N/mm² (`K3 1200`). The second value of the pair is then ignored.
> `ANWS TS` (or `9`) is the usual sequence: stressing and slip.
> Obsolete items (`k9`, `k10`) are still in the `.err` file: not documented — do not use.

**Typical usage:**
```
PSIG KIND RI ANWS TS
PSIG KIND RILE ANWS TS K3 1200     $ both ends, stress after anchoring limited to 1200 N/mm2
```

---

### PAAS — Stress Limits, AASHTO

Stresses the following tendons to stress limits according to AASHTO.

**Syntax:**
```
PAAS KIND ANWS K1 K2 K3
```

| Parameter | Type | Unit | Default | Description |
|-----------|------|------|---------|-------------|
| `KIND` | enum | — | `RI` | Stressing ends (see table below) |
| `ANWS` | string/int | — | `TS` | Stressing sequence, combination of `T`, `R`, `W`, `S` (see table below) or sum of the bits |
| `K1` | float | `[-]` | — | Limit before seating, factor of f_py |
| `K2` | float | `[-]` | — | Limit at the anchors, factor of f_pu |
| `K3` | float | `[-]` | — | General limit after anchoring, factor of f_pu |

**KIND — stressing ends:**

| Value | Meaning |
|-------|---------|
| `RI` | Stressing from the right end (end of the axis) |
| `LE` | Stressing from the left end (start of the axis) |
| `RILE` | First right, then left |
| `LERI` | First left, then right |

**ANWS — stressing sequence:**

| Value | Meaning |
|-------|---------|
| `T` | Stressing (bit `1`) |
| `R` | Releasing (bit `2`) |
| `W` | Re-stressing (bit `4`) |
| `S` | Wedge slip (bit `8`) |

> Attribute record: it must stand **before** `TEND`. It replaces an earlier `PSIG`, `PAAS`, `PFAC` or `PDEF`.
> For stressing from both ends a second record with another `ANWS` defines a different sequence for the second end.

**Typical usage:**
```
PAAS KIND RI ANWS TS K1 0.90 K2 0.70 K3 0.74
```

---

### PFAC — Force Limits by Factors

Stresses the following tendons to multiples of the reference force `SYSP ZV`.

**Syntax:**
```
PFAC KIND ANWS FAC FACA FACE FACF
```

| Parameter | Type | Unit | Default | Description |
|-----------|------|------|---------|-------------|
| `KIND` | enum | — | `RI` | Stressing ends (see table below) |
| `ANWS` | string/int | — | `TS` | Stressing sequence, combination of `T`, `R`, `W`, `S` (see table below) or sum of the bits |
| `FAC` | float | `[-]` | 1.05 | General factor after anchoring |
| `FACA` | float | `[-]` | 1.18 | Maximum factor during stressing |
| `FACE` | float | `[-]` | `FAC` | Factor at the stressing anchor |
| `FACF` | float | `[-]` | `FAC` | Factor at the fixed anchor |

**KIND — stressing ends:**

| Value | Meaning |
|-------|---------|
| `RI` | Stressing from the right end (end of the axis) |
| `LE` | Stressing from the left end (start of the axis) |
| `RILE` | First right, then left |
| `LERI` | First left, then right |

**ANWS — stressing sequence:**

| Value | Meaning |
|-------|---------|
| `T` | Stressing (bit `1`) |
| `R` | Releasing (bit `2`) |
| `W` | Re-stressing (bit `4`) |
| `S` | Wedge slip (bit `8`) |

> Attribute record: it must stand **before** `TEND`. It replaces an earlier `PSIG`, `PAAS`, `PFAC` or `PDEF`.
> For stressing from both ends a second record can change `ANWS` and the factors for the second end.
> The result depends directly on `ZV`. Always write the item names.
> Obsolete items (`facs`) are still in the `.err` file: not documented — do not use.

**Typical usage:**
```
PFAC KIND RI ANWS TS FAC 1.0 FACA 1.10
```

---

### PDEF — Manual Stressing

Defines every stressing step of the following tendons directly.

**Syntax:**
```
PDEF KIND STR RER RSR SLR STL REL RSL SLL
```

| Parameter | Type | Unit | Default | Description |
|-----------|------|------|---------|-------------|
| `KIND` | enum | — | `RI` | Stressing ends (see table below) |
| `STR` | float | — | 0 | Right end: stressing |
| `RER` | float | — | 0 | Right end: releasing |
| `RSR` | float | — | 0 | Right end: re-stressing |
| `SLR` | float | — | 0 | Right end: slip |
| `STL` | float | — | 0 | Left end: stressing |
| `REL` | float | — | 0 | Left end: releasing |
| `RSL` | float | — | 0 | Left end: re-stressing |
| `SLL` | float | — | 0 | Left end: slip |

**KIND — stressing ends:**

| Value | Meaning |
|-------|---------|
| `RI` | Stressing from the right end (end of the axis) |
| `LE` | Stressing from the left end (start of the axis) |
| `RILE` | First right, then left |
| `LERI` | First left, then right |

> Attribute record: it must stand **before** `TEND`. It replaces an earlier `PSIG`, `PAAS`, `PFAC` or `PDEF`.
> Meaning of the value: above 2.0 = force in kN; between 0 and 2.0 = factor of `SYSP ZV`; negative = elongation or slip in mm; 0 = step not used.
> The value counts for one tendon, not for the sum `NTEN`.

**Typical usage:**
```
PDEF KIND RI STR 3700 SLR -6       $ right end: 3700 kN, then 6 mm slip
```

---

### TEND — Tendon

Creates a tendon in a duct, calculates the friction losses and stores the loads. It uses the attribute records given before.

**Syntax:**
```
TEND NOT NOG NTEN TYPE FROM TO SFRO STO EFRO ETO LC LC0 TITL GUID
```

| Parameter | Type | Unit | Default | Description |
|-----------|------|------|---------|-------------|
| `NOT` | int | — | — | Number of the tendon |
| `NOG` | int | — | — | Number of the duct geometry |
| `NTEN` | int | — | 1 | Number of equal tendons in this position |
| `TYPE` | enum | — | `REFX` | Meaning of `FROM` and `TO` (see table below) |
| `FROM` | float | — | `*` | Start of the tendon; default start of the duct |
| `TO` | float | — | `*` | End of the tendon; default end of the duct |
| `SFRO` | float | — | 0 | Correction of the start in stations |
| `STO` | float | — | 0 | Correction of the end in stations (normally negative) |
| `EFRO` | float | — | 0 | Start of the effective part, measured from the start |
| `ETO` | float | — | 0 | End of the effective part (normally negative) |
| `LC` | int | — | 0 | Load case in which the loads are stored; `0` = none |
| `LC0` | int/enum | — | `LC` | Beams: load case for the primary (statically determinate) forces |
| `TITL` | string | — | — | Title, up to 32 characters |
| `GUID` | string | — | — | 128-bit identifier as hexadecimal string |

**TYPE — meaning of FROM and TO:**

| Value | Meaning |
|-------|---------|
| `REFX` | Station on the reference axis |
| `SPAN` | Span position (needs `TOPP`) |
| `NODE` | Node number (beams) |
| `BEAM` | Beam number |

> Before `TEND`: exactly one of `PSIG`, `PAAS`, `PFAC`, `PDEF`; optionally `CS`, `PDAT`, `FRIC`.
> Elastic shortening is **not** included. Add it separately if it matters.
> `LC` must be an own load case number. For a linear analysis without stages calculate it in ASE. With CSM the tendon is activated through its stage.
> The friction calculation runs for one tendon; the result is multiplied by `NTEN`.
> Further `TYPE` keywords exist only in the `.err` file (`REFB`): not documented — do not use.

**Typical usage:**
```
TEND NOT 1 NOG 1 NTEN 4 LC 3 TITL 'Tendons 1 to 4'
```

---

### SLAB — Slab Tendon

Starts a tendon in a flat slab whose plan geometry already exists as an axis. The heights follow with `SLBS`.

**Syntax:**
```
SLAB NOT REFS NOPS TYPG ICS1 ICS2 ICS3 S0 ZSPT ZSPB FRLT FRLL LC TITL GUID
```

| Parameter | Type | Unit | Default | Description |
|-----------|------|------|---------|-------------|
| `NOT` | int | — | — | Number of the tendon (also number of the axis and the duct) |
| `REFS` | string | — | — | Name of the plan geometry (axis) |
| `NOPS` | int | — | — | Number of the prestressing system |
| `TYPG` | enum/int | — | `PTFV` | Type of geometry (see table below) |
| `ICS1` | int | — | 1 | Stage of stressing |
| `ICS2` | int/enum | — | 1 | Stage of grouting; `NONE` = never |
| `ICS3` | int | — | 1 | Stage of removal |
| `S0` | float | — | 0 | Start station on the plan geometry |
| `ZSPT` | float | `[m]` | 0.05 | Distance of the high points from the top edge |
| `ZSPB` | float | `[m]` | 0.05 | Distance of the low points from the bottom edge |
| `FRLT` | float | `[m]` | 0.30 | Straight length at the high points (`PTFV`) |
| `FRLL` | float | `[m]` | 3.00 | Length of the transition from top to bottom (`PTFV`) |
| `LC` | int | — | 0 | Load case for the loads |
| `TITL` | string | — | — | Title, up to 32 characters |
| `GUID` | — | — | — | **not documented — do not use** |

**TYPG — type of geometry:**

| Value | Meaning |
|-------|---------|
| `PTFV` | Free tendon layout: only high points are entered, the tendon lies at the bottom in between |
| `PTUV` | Spline: high points and low points are entered |

> The slab and the plan geometry must be parallel to the global XY plane.
> Fixed order of the records: `SLAB`, then attributes (`PSIG`, `PDAT` …), then the `SLBS` points.
> The manual lists the default 1 for the stage of removal. Give `ICS3 0` explicitly.
> `ECHO SLAB FULL` writes the generated standard input (AXES, TGEO, PTUV, TEND) to a file.

**Typical usage:**
```
SLAB NOT 1 REFS 'TND1' NOPS 2 TYPG PTFV ICS1 11 ICS2 12 ICS3 0 ZSPT 0.04[m] ZSPB 0.04[m] LC 3
PSIG KIND RI ANWS TS
SLBS NOT 1 BIT 4 S 0.0
SLBS NOT 1 BIT 1 S 5.0
SLBS NOT 1 BIT 9 S 20.0
```

---

### SLBS — Points of a Slab Tendon

Defines a point of the preceding `SLAB` tendon.

**Syntax:**
```
SLBS NOT BIT S ZS DZS LS DL DR RV RL
```

| Parameter | Type | Unit | Default | Description |
|-----------|------|------|---------|-------------|
| `NOT` | int | — | — | Number of the tendon |
| `BIT` | int | — | 1 | Type of point, sum of `1` high point (support), `2` low point (span), `4` start, `8` end |
| `S` | float | — | `S0` | Station on the plan geometry |
| `ZS` | float | `[m]` | `*` | Height: positive = distance from the top edge, negative = from the bottom edge, `0` = middle of the slab |
| `DZS` | float | `[-]` | `*` | Vertical inclination; default 0 at high and low points |
| `LS` | — | — | — | **not documented — do not use** |
| `DL` | float | `[m]` | — | Straight length before the point (`PTUV`) |
| `DR` | float | `[m]` | — | Straight length after the point (`PTUV`) |
| `RV` | float | `[m]` | — | Vertical radius (`PTUV`) |
| `RL` | float | `[m]` | — | Length on which the radius acts (`PTUV`) |

> `BIT 9` = high point at the end (1 + 8).
> Obsolete items (`type`) are still in the `.err` file: not documented — do not use.

**Typical usage:**
```
SLBS NOT 1 BIT 2 S 12.5 DL 2.5[m] DR 2.5[m]
```

---

### GEOX — Export of the Geometry

Writes the coordinates of a duct or tendon to the report, to a file or to the database.

**Syntax:**
```
GEOX NOG FROM TO INC TYPG OUTP CSP DU DV FACH EXPO AXID TITL SEP
```

| Parameter | Type | Unit | Default | Description |
|-----------|------|------|---------|-------------|
| `NOG` | int | — | — | Number of the duct, or of the tendon with `TYPG TEND` |
| `FROM` | float | — | `*` | Start station |
| `TO` | float | — | `*` | End station |
| `INC` | float | — | 0.5 | Positive: distance of the points; negative: number of points |
| `TYPG` | enum | — | `DUCT` | `DUCT` or `TEND` |
| `OUTP` | string | — | `SUVXYZ` | Columns of the text file: `S` station, `U`, `V` local, `X`, `Y`, `Z` global |
| `CSP` | string | — | — | Cross-section point as origin for `U` and `V` |
| `DU` | float | — | 0 | Offset in local y in m |
| `DV` | float | — | 0 | Offset in local z in m |
| `FACH` | float | `[-]` | 1.0 | Scale of `U` and `V` |
| `EXPO` | enum | — | `PLB` | Destination (see table below) |
| `AXID` | string | — | `*` | Name of the new axis; required for `EXPO GAX` |
| `TITL` | string | — | — | Title, up to 32 characters |
| `SEP` | enum | — | `COMA` | Decimal separator `COMA` or `DOT` (text and CSV) |

**EXPO — destination:**

| Value | Meaning |
|-------|---------|
| `PLB` | Report |
| `TXT` | Text file (.uv) |
| `CSV` | CSV file |
| `GAX` | Geometry axis in the database |

**Typical usage:**
```
GEOX NOG 1 INC 1.0 EXPO CSV OUTP SUV SEP DOT
```

---

### EXPO — Export of the Input

Writes the stored tendon data to a .dat file.

**Syntax:**
```
EXPO OPT VAL TO PASS
```

| Parameter | Type | Unit | Default | Description |
|-----------|------|------|---------|-------------|
| `OPT` | enum | — | `ALL` | Data to export (see table below) |
| `VAL` | — | — | — | **not documented — do not use** |
| `TO` | string | — | `*` | File name; default `<project>_ten.dat` |
| `PASS` | — | — | — | **not documented — do not use** |

**OPT — data:**

| Value | Meaning |
|-------|---------|
| `ALL` | Everything |
| `SYSP` | Prestressing systems only |
| `WOSY` | Everything except the prestressing systems |

> The data are written as stored in the database, so positions may appear as stations.

**Typical usage:**
```
EXPO OPT ALL
```

---

### SIZE — Sheet Size

Sets paper size and scale of the plots.

**Syntax:**
```
SIZE TYPE SC W H MARG FORM SPLI
```

| Parameter | Type | Unit | Default | Description |
|-----------|------|------|---------|-------------|
| `TYPE` | int/string | — | `-URS` | Paper size, e.g. `4` for A4; negative = portrait; `URS` = report page |
| `SC` | float | — | `*` | Scale 1 : n; `0` = fill the page |
| `W` | float | `[cm]` | `*` | Width |
| `H` | float | `[cm]` | `*` | Height |
| `MARG` | enum | — | `*` | Frame: `NO`, `YES`, `FULL`, `OFF` |
| `FORM` | enum | — | `*` | Form of the frame; only `URS` is supported |
| `SPLI` | — | — | — | **not documented — do not use** |

> Force diagrams always fill the page.
> The `.err` file lists many more paper names. They are described in the SOFiSTiK Basics manual, not in the TENDON manual; use `URS` or a DIN number (`4` = A4).

**Typical usage:**
```
SIZE TYPE URS
```

---

### PLOT — Plots

Draws ducts and tendons in plan or elevation, or the force diagram.

**Syntax:**
```
PLOT SHOW NO FACH FROM TO TYPG PCS
```

| Parameter | Type | Unit | Default | Description |
|-----------|------|------|---------|-------------|
| `SHOW` | enum | — | `TNDE` | Type of plot (see table below) |
| `NO` | int/enum | — | `ALL` | Number of the duct or tendon; `ALL` or `0` = all |
| `FACH` | float | — | 10 | Vertical exaggeration |
| `FROM` | float | — | `*` | Start station |
| `TO` | float | — | `*` | End station |
| `TYPG` | enum | — | `ALL` | Curves to draw (see table below) |
| `PCS` | enum/int | — | `NO` | Overview of the tendon lengths: `NO`, `YES`, or `1` (small) to `20` (large) |

**SHOW — type of plot:**

| Value | Meaning |
|-------|---------|
| `GEOE` | Duct in elevation, number of the duct |
| `GEOP` | Duct in plan, number of the duct |
| `TNDE` | Tendon in elevation, number of the tendon |
| `TNDP` | Tendon in plan, number of the tendon |
| `FACT` | Force diagram, number of the tendon |

**TYPG — curves:**

| Value | Meaning |
|-------|---------|
| `ALL` | Duct, tendon, reference axis and centroid axis |
| `DUTE` | Duct and tendon |
| `DUCT` | Duct only |
| `TEND` | Tendon only |

> Obsolete items (`dia`) are still in the `.err` file: not documented — do not use.

**Typical usage:**
```
PLOT SHOW GEOE NO ALL FACH 5 TYPG ALL
PLOT SHOW FACT NO 1
```

---

### AND — Combine Plots

Joins the previous and the following `PLOT` record in one drawing.

**Syntax:**
```
AND
```

> Only for plan and elevation views with the same `SHOW` and with single numbers, not `ALL`.

**Typical usage:**
```
PLOT SHOW GEOE NO 1
AND
PLOT SHOW GEOE NO 2
```

---

### COLO — Colours and Lines

Sets colour, width and type of the lines and fills of the plots.

**Syntax:**
```
COLO C1 ... C14
```

| Parameter | Type | Unit | Default | Description |
|-----------|------|------|---------|-------------|
| `C1`…`C14` | int | — | `*` | Code 1000 · colour + 100 · width + type; `0` = do not draw |

> Order: `C1` legend, `C2` tendon, `C3` force, `C4` evaluation points, `C5` element outline, `C6` centroid axis, `C7` stressing sequence, `C8` force limits, `C9` reference axis, `C10` characteristic points, `C11` beam fill, `C12` QUAD fill, `C13` duct outline, `C14` duct axis.
> Colours: `1` black, `2` red, `3` green, `4` blue, `5` yellow, `6` brown, `7` grey, `8` light blue, `9` orange. Line types: `1` solid, `2` dashed, `3` dotted, `4` dash-dotted.

**Typical usage:**
```
COLO C2 2251
```

---

### SCHH — Font Sizes

Sets the size of the labels in the plots.

**Syntax:**
```
SCHH H1 ... H8 H9 H10
```

| Parameter | Type | Unit | Default | Description |
|-----------|------|------|---------|-------------|
| `H1`…`H8` | float | `[-]` | 1.0 | Factor of the standard size; `0` = no label |
| `H9` | — | — | — | **not documented — do not use** |
| `H10` | — | — | — | **not documented — do not use** |

> Order: `H1` legend, `H2` lengths, distances and inclinations, `H3` forces, `H4` stations and force factors, `H5` element numbers, `H6` node numbers, `H7` tendon labels, `H8` force limits.

**Typical usage:**
```
SCHH H5 0 H6 0
```

---

## Complete TENDON Block Example

### Example 1 — Post-tensioned two-span beam

System: nodes 1 (x = 0), 11 (x = 20 m), 21 (x = 40 m); section height 1.50 m with its origin at the top edge, beams generated with `NP -1`. One tendon with 19 strands, stressed from the right end in stage 11, grouted in stage 12.

```
+PROG TENDON
HEAD Delete old tendons
TDEL AXES 0 TGEO 0 TEND 0
END

+PROG TENDON
HEAD Parabolic prestress, two spans

!*!Label Prestressing System (values from the approval)
SYSP NOPS 1 MAT 11 ZV 3848[kN] AZ 2850[mm2] LITZ 19 MINR 6.50[m] BETA 0.30 MUE 0.20 $$
     ECC 10[mm] SP 6[mm] DO 97[mm] TITL '19 x 150 mm2'

!*!Label Reference Axis and Spans
AXES NOH 1 TYPE AUTO VAL1 1 VAL2 21 KIND BEAM TITL 'Main girder'
TOPP NOH 1 KIND NODE S 1 SP 1
TOPP NOH 1 KIND NODE S 11 SP 2
TOPP NOH 1 KIND NODE S 21 SP -3

!*!Label Duct Geometry
TGEO NOG 1 NOH 1 NOPS 1 TITL 'Duct 1'
PTUV S      U      V      DVS   RV    RL   TYPE=SPAN
     1.0    0      0.60   -     -     -
     1.4    -      1.35   0     -     -
     2.0    -      0.15   0     9.0   1.0
     2.6    -      1.35   0     -     -
     3.0    -      0.60   -     -     -

!*!Label Stressing and Tendon
CS ICS1 11 ICS2 12
PSIG KIND RI ANWS TS
TEND NOT 1 NOG 1 NTEN 1 LC 3 TITL 'Tendon 1'

!*!Label Plots
PLOT SHOW GEOE NO 1 FACH 5 TYPG ALL
PLOT SHOW FACT NO 1

END
```

### Example 2 — Analysis without construction stages

```
+PROG ASE
HEAD Prestress and dead load
LC 1
LC 3                               $ load case of TEND LC 3
END
```

## Unit Summary for TENDON

| Quantity | Unit | Parameters |
|----------|------|------------|
| Force | `[kN]` | `ZV`; `STR`…`SLL` above 2.0 (plain number) |
| Steel area | `[mm²]` | `AZ`, `AR` |
| Coordinates, radii, straight lengths | `[m]` | `U`, `V`, `X`, `DL`, `DR`, `RH`, `RV`, `RL`, `R`, `BLCK`, `MINR`, `FTL`, `ZSPT`, `ZSPB`, `FRLT`, `FRLL`, `ZS` |
| System dimensions, slip | `[mm]` | `ECC`, `SP`, `SF`, `DO`, `CDIS`, `CEDG`, `LPRE`, `LFIX`, `UZ`, `DZ` |
| Wobble | `[°/m]` | `BETA`, `BETG`, `BETE` — or explicitly `[1/m]` |
| Stations, span positions | — | `S`, `FROM`, `TO`, `SFRO`, `STO`, `EFRO`, `ETO` (plain numbers, stations in m) |
| Stress limits | — | `K1`…`K8`: below 10 factors, from 10 N/mm² (plain numbers) |
