# Module: BDK — Buckling Resistance of Steel Members

## Purpose

BDK checks the stability of straight individual steel members: flexural, torsional, lateral and lateral torsional buckling. Each member is cut out of the calculated system and treated as an independent system with its own support conditions. For every selected load case BDK reads the internal forces from the database, solves the stability eigenvalue problem (N_cr, M_cr), classifies the cross-section and performs the buckling check of the design code: EN 1993-1-1 (6.3.1 to 6.3.3), DIN 18800-2 / OEN 4300 or BS 5950-1. The design code is taken from `NORM` in AQUA. Results are printed and can be stored as an envelope load case (`CTRL LCST`) for graphical evaluation.

Sources: `bdk.err` (header version 180050) for syntax; BDK Manual 2026, Service Pack 2026-6, for meanings and rules.

## Load this file when

The user requests a buckling or lateral torsional buckling check of steel beams, columns or truss members, or needs critical loads / buckling shapes of a single steel member.

## Prerequisites

1. **AQUA** — `NORM` (design code), structural steel (`STEE ... TYPE S`), steel cross-sections (`PROF` or built-up sections)
2. **SOFIMSHC** — structural model; the member consists of beam or truss elements, normally one or more structural lines
3. **SOFILOAD** — primary load cases **and** the ULS combinations as explicit load cases (`LC ... TYPE (D)` + `COPY`)
4. **ASE** — analysis of these combination load cases
5. **DECREATOR** — only when existing design elements are checked (`MEMB ... ID` without `REF`/`FROM`)

> **BDK needs explicit combination load cases (option B in `SUPERPOSITION_STRATEGY.md`).** Each load case must be calculated and must contain its loads. MAXIMA envelopes and other superposition load cases are not suitable. Tell the user this instead of offering option A.
> A separate AQB run is not required. BDK performs the cross-section classification itself.

## Module block template

```
+PROG BDK
HEAD <description>

!*!Label Output Control
ECHO MEMB FULL

!*!Label Design Parameters
CTRL OPT EN CURV AUTO SCL AUTO MTHD 2

!*!Label Load Case Selection
LC NO 101

!*!Label Support Conditions of the Member
CVA CB 0 CY FIX CZ FIX DX FIX DY 0 DZ 0    $ start: fork support
CVE CB 0 CY FIX CZ FIX DX FIX DY 0 DZ 0    $ end: fork support

!*!Label Member
MEMB REF SLN FROM 1 TYPE LTB ID 1          $ starts the calculation

END
```

> **Key rules:**
> - `MEMB` starts the calculation and must be the **last** record of every member definition. All other records only describe the analysis and must come before it. A block without a concluding `MEMB` is an error.
> - `CVA`, `CVE`, `CVM`, `CVL` and `CV` apply **only to the next `MEMB`**. Repeat them for every member. `CTRL` values stay active until they are redefined.
> - Always enter `CVA` and `CVE` explicitly. Without them BDK assumes fork supports at both ends.
> - BDK does not detect supports between the member ends. Enter them with `CVM` (at a node), `CVL` (at any station) or `CV` (continuous).
> - Always give `TYPE` on `MEMB`. The default `LAT` ignores the axial force.
> - The member must be straight, without supports, bends or extreme point loads between its ends.
> - Use `CTRL ... MTHD 2` when `CVM` or `CVL` is used. Method 1 (default) cannot consider intermediate restraints.
> - **Exception to the global unit rule:** only `EZ` and `EY` accept a unit annotation (`EZ -200[mm]`). All other values have no unit id in the `.err` file; enter the plain number in the unit stated in the table (`CY 1000`, not `CY 1000[kN/m]`).

---

## Commands

| Command | Purpose |
|---------|---------|
| `ECHO`  | Extent of the output |
| `CTRL`  | Design code and design parameters |
| `TVAR`  | Values of national parameters (e.g. γ_M1) |
| `LC`    | Selection of the load cases to be checked |
| `CVA`   | Support at the start of the member |
| `CVE`   | Support at the end of the member |
| `CVM`   | Intermediate support at a node |
| `CVL`   | Lateral restraint at any station of the member |
| `CV`    | Continuous support along the member |
| `EIGE`  | Storage of eigenforms for visualisation |
| `MEMB`  | Selection of the member and start of the calculation |

> The `.err` file also contains the record `TEST` and the obsolete records `CURV` (`TITL SFAC BMY BMZ BMQY BMQZ SKY SKZ SCL EC3 BETA LLT0`) and `EIGE` in its old form (`BEAM LC TYPE HORD DNO ENO`). `TEST` is **not documented — do not use**. The old `CURV` record has been replaced by `CTRL`, the old `EIGE` form by `MEMB` and `LC` — do not use them. The *parameter* `CURV` of `CTRL` is valid.
> `NORM` is accepted by BDK (parameters: see `AQUA.md`). Set the design code in AQUA; redefine it in BDK only on explicit request, because material properties and safety factors differ between the codes.

---

### ECHO — Extent of the Output

Controls the printed output per result category.

**Syntax:**
```
ECHO OPT VAL
```

| Parameter | Type | Unit | Default | Description |
|-----------|------|------|---------|-------------|
| `OPT`     | enum | —    | —       | Output category (required, see table below) |
| `VAL`     | enum | —    | —       | Output extent (required, see table below) |

**OPT — output categories:**

| Value  | Meaning | Default extent |
|--------|---------|----------------|
| `FULL` | All options | — |
| `FORC` | Design forces and moments | `YES` |
| `SECT` | Sectional values | `YES` |
| `MEMB` | Buckling resistance of the member | `YES` |
| `EIGE` | Buckling eigenvalues | `NO` |
| `BOUN` | Support conditions | `YES` |
| `MAT`  | Materials | `YES` |
| `SUM`  | Summary of the results | `EXTR` |
| `DESE` | Design elements | `YES` |
| `CLAS` | Cross-section classification | `YES` |
| `PLOT` | Graphical representation of the member | `YES` |

**VAL — output extent:**

| Value  | Meaning |
|--------|---------|
| `NO`   | No output |
| `YES`  | Normal output |
| `FULL` | Extended output |
| `EXTR` | Extreme extended output |

> `ECHO MEMB YES` prints only the design values and the utilisation; `FULL` prints all tables (N_cr, M_cr, reduction factors, interaction factors).
> `ECHO SUM YES` prints the global maximum utilisation, `FULL` one line per member, `EXTR` one line per member and load case.
> `ECHO EIGE` is off by default. Switch it on together with `MEMB ... TYPE EIGE`, otherwise no result is printed.

**Typical usage:**
```
ECHO MEMB FULL
ECHO EIGE YES
ECHO PLOT NO           $ suppress the member plots
```

---

### CTRL — Design Parameters

Selects the design code and sets the parameters of the buckling check for all following members.

**Syntax:**
```
CTRL OPT CURV SCL BETA LLT0 TAB BMY BMZ BMQY BMQZ SFAC LCST MTHD LTB SWY SWZ
```

| Parameter | Type  | Unit | Default | Description |
|-----------|-------|------|---------|-------------|
| `OPT`     | enum  | —    | —       | Design code (see table below); must fit the design code of the database |
| `CURV`    | enum  | —    | `AUTO`  | EN: lateral torsional buckling curve |
| `SCL`     | enum  | —    | `AUTO`  | EN, BS: cross-section class |
| `BETA`    | float | `[-]`| 0.75    | EN: β of 6.3.2.3 |
| `LLT0`    | float | `[-]`| 0.4     | EN: plateau length λ_LT,0 of 6.3.2.3 |
| `TAB`     | enum  | —    | `NO`    | EN: `YES` = correction factor k_c (and C1) from Table 6.6, `NO` = from the eigenvalue analysis |
| `BMY`     | float | `[-]`| `*`     | DIN, BS: moment coefficient for primary bending (DIN 18800-2 Tab. 11, BS 5950-1 Tab. 18) |
| `BMZ`     | float | `[-]`| `*`     | DIN, BS: moment coefficient for transverse bending |
| `BMQY`    | float | `[-]`| 1.35    | DIN: moment coefficient β_M,Qy from transverse load (Tab. 11) |
| `BMQZ`    | float | `[-]`| 1.35    | DIN: moment coefficient β_M,Qz from transverse load (Tab. 11) |
| `SFAC`    | float | `[-]`| 2.5     | DIN: system factor n (Tab. 9) |
| `LCST`    | int   | —    | —       | Load case number for storing the envelope of the utilisation (optional) |
| `MTHD`    | int   | —    | 1       | EN: interaction factors — `1` = Method 1 (Annex A), `2` = Method 2 (Annex B) |
| `LTB`     | enum  | —    | `AUTO`  | EN, Method 2: member susceptible to torsional deformations (`NO`, `YES`, `AUTO`) |
| `SWY`     | enum  | —    | `NO`    | EN, Method 2: sway in y direction (`NO`, `YES`) |
| `SWZ`     | enum  | —    | `NO`    | EN, Method 2: sway in z direction (`NO`, `YES`) |

**OPT — design code:**

| Value | Meaning |
|-------|---------|
| `EN`  | EN 1993-1-1 |
| `DIN` | DIN 18800-2 / OEN 4300 |
| `BS`  | BS 5950 |

**CURV — lateral torsional buckling curve:**

| Value  | Meaning |
|--------|---------|
| `A`    | Curve a |
| `B`    | Curve b |
| `C`    | Curve c |
| `D`    | Curve d |
| `AUTO` | Automatic selection (EN 1993-1-1, Tables 6.4 / 6.5) |

**SCL — cross-section class:**

| Value  | Meaning |
|--------|---------|
| `1`, `2`, `3` | Class 1 to 3; for EN with the check per 6.3.2.3 (rolled or equivalent welded sections) |
| `G1`, `G2`, `G3` | EN: class 1 to 3 with the check per 6.3.2.2 (general case) |
| `AUTO` | Automatic classification; for EN with the check per 6.3.2.3 |
| `4`, `G4` | **not documented — do not use** (class 4 is found with `AUTO`) |

> **Method 1 / 2:** Method 1 cannot consider intermediate supports and lateral restraints. Method 2 can, and distinguishes torsionally stiff and flexible members (`LTB`). The National Annex may prescribe the method.
> **Which LTB clause:** `1`–`3` and `AUTO` use 6.3.2.3 with β and λ_LT,0 from the INI-file of the design code (mostly 0.75 and 0.4). `G1`–`G3` use the general case 6.3.2.2 with β = 1.0 and λ_LT,0 = 0.2; `BETA` and `LLT0` are ignored then.
> The manual also shows `SCL AUTO:G` (automatic class with the general case). The `.err` file lists only `AUTO` — use `G1`–`G3` with a known class instead.
> **Class 4:** use `SCL AUTO`. BDK calculates effective properties only for **thin-walled** sections (e.g. AQUA `PROF ... DTYP T`). If no class can be determined, class 3 is assumed.
> **`CURV AUTO`** considers h/b of rolled I-sections and falls back to curve d if no curve can be determined. A rolled shape is treated as welded only if its root radius is zero in AQUA (`PROF ... VR1 0`).
> **`LCST`** must be a load case number that does not exist yet. `LCST 0` ends the storage for the following members.
> The DIN 18800-2 check is strictly valid only for doubly symmetric I- and H-sections without planned torsion.

**Typical usage:**
```
$ EN 1993-1-1, Method 2, automatic class and curve, envelope stored in LC 1901
CTRL OPT EN CURV AUTO SCL AUTO LCST 1901 MTHD 2 LTB AUTO SWY NO SWZ NO

$ EN 1993-1-1, general case 6.3.2.2 for a class 1 section with curve b
CTRL OPT EN CURV B SCL G1

$ DIN 18800-2 with explicit moment coefficient and system factor
CTRL OPT DIN BMY 1.3 SFAC 2.0
```

---

### TVAR — National Parameters

Defines the value of a national parameter (boxed value) for the check. The accepted names are listed in the file `master.ini`.

**Syntax:**
```
TVAR NAME VAL SCOP CMNT
```

| Parameter | Type   | Unit | Default | Description |
|-----------|--------|------|---------|-------------|
| `NAME`    | string | —    | —       | Name of the variable (Lit16, required) |
| `VAL`     | string/float | — | —   | Value of the variable or expression in the format `"=expression"` (Lit64, required) |
| `SCOP`    | string | —    | `*`     | Scope of the variable; use `DESI` for the safety factors |
| `CMNT`    | string | —    | —       | Comment (Lit32, optional) |

> `GAM-S0` and `GAM-S1` are the material safety factors γ_M0 and γ_M1.
> If `SCOP` is given, the variable is saved to the database.
> Always write the parameter names: the `.err` file has three unnamed slots between `NAME` and `VAL`.

**Typical usage:**
```
TVAR NAME GAM-S0 VAL 1.0 SCOP DESI
TVAR NAME GAM-S1 VAL 1.1 SCOP DESI
```

---

### LC — Selection of the Load Case to be Checked

Selects a calculated load case for the buckling check. Use one record per load case.

**Syntax:**
```
LC NO
```

| Parameter | Type | Unit | Default | Description |
|-----------|------|------|---------|-------------|
| `NO`      | int  | —    | 1       | Load case number |

> `NO` is the only parameter. Selections known from other modules (`LC ALL`, `LC TYPE (D)`) are not described for BDK — do not use them.
> The manual does not state whether the selection stays active after a `MEMB` record. With several members in one block, check that the output contains every member with every load case.

**Typical usage:**
```
LC NO 101
LC NO 102
```

---

### CVA — Support at the Start

Defines the support conditions at the start of the next member, in the local directions of the member.

**Syntax:**
```
CVA CB CY CZ DX DY DZ EZ EY
```

| Parameter | Type       | Unit        | Default | Description |
|-----------|------------|-------------|---------|-------------|
| `CB`      | float/enum | `[kNm³]`    | 0       | Warping spring (bi-moment) |
| `CY`      | float/enum | `[kN/m]`    | ∞       | Spring for the lateral displacement in y |
| `CZ`      | float/enum | `[kN/m]`    | ∞       | Spring for the lateral displacement in z |
| `DX`      | float/enum | `[kNm/rad]` | ∞       | Rotational spring for torsion |
| `DY`      | float/enum | `[kNm/rad]` | 0       | Rotational spring for the moment M_y |
| `DZ`      | float/enum | `[kNm/rad]` | 0       | Rotational spring for the moment M_z |
| `EZ`      | float/enum | `[mm]`      | 0.0     | Eccentricity of the support in local z: value, `TOP` or `BOT` |
| `EY`      | float/enum | `[mm]`      | 0.0     | Eccentricity of the support in local y: value, `RIGH` or `LEFT` |

**CB, CY, CZ, DX, DY, DZ — support values:**

| Value  | Meaning |
|--------|---------|
| number | Spring constant (positive); `0` = free |
| `FIX`  | Fixed |
| `AUTO` | Spring constant calculated automatically from the global structure |

**EZ / EY — position of the support in the cross-section:**

| Value  | Meaning |
|--------|---------|
| `TOP`  | Top of the cross-section (`EZ`) |
| `BOT`  | Bottom of the cross-section (`EZ`) |
| `RIGH` | Right side of the cross-section (`EY`) |
| `LEFT` | Left side of the cross-section (`EY`) |

> The defaults are a fork support: displacements and torsion fixed, bending and warping free.
> `AUTO` uses a linear analysis of the global structure. It is independent of the load case, contains no imperfections or second-order effects, and ignores the coupling of degrees of freedom. If it is not possible, BDK assumes fork supports and prints a warning.
> For members of a planar system, check the support perpendicular to the system plane (sway) with special care.
> For a member rotated about its axis, rotate the cross-section in AQUA (`ALPH`) instead of the member in SOFIMSHC (`DROT`), so that the supports stay aligned with the structure.
> The `.err` file contains the warning "Eccentricities have not been implemented" (no. 002). When `EZ` or `EY` is used, check the output for this warning.
> `FIX` and `AUTO` are described in the manual; the `.err` file has no own value list for these parameters.

**Typical usage:**
```
$ Fork support
CVA CB 0 CY FIX CZ FIX DX FIX DY 0 DZ 0

$ Fully clamped end including warping
CVA CB FIX CY FIX CZ FIX DX FIX DY FIX DZ FIX

$ Spring constants from the connected structure
CVA CB 0 CY AUTO CZ AUTO DX AUTO DY AUTO DZ AUTO
```

---

### CVE — Support at the End

Defines the support conditions at the end of the next member. Values, defaults and notes are the same as for `CVA`.

**Syntax:**
```
CVE CB CY CZ DX DY DZ EZ EY
```

| Parameter | Type       | Unit        | Default | Description |
|-----------|------------|-------------|---------|-------------|
| `CB`      | float/enum | `[kNm³]`    | 0       | Warping spring (bi-moment): value, `FIX` or `AUTO` |
| `CY`      | float/enum | `[kN/m]`    | ∞       | Spring for the lateral displacement in y: value, `FIX` or `AUTO` |
| `CZ`      | float/enum | `[kN/m]`    | ∞       | Spring for the lateral displacement in z: value, `FIX` or `AUTO` |
| `DX`      | float/enum | `[kNm/rad]` | ∞       | Rotational spring for torsion: value, `FIX` or `AUTO` |
| `DY`      | float/enum | `[kNm/rad]` | 0       | Rotational spring for the moment M_y: value, `FIX` or `AUTO` |
| `DZ`      | float/enum | `[kNm/rad]` | 0       | Rotational spring for the moment M_z: value, `FIX` or `AUTO` |
| `EZ`      | float/enum | `[mm]`      | 0.0     | Eccentricity of the support in local z: value, `TOP` or `BOT` |
| `EY`      | float/enum | `[mm]`      | 0.0     | Eccentricity of the support in local y: value, `RIGH` or `LEFT` |

**Typical usage:**
```
$ Fork support
CVE CB 0 CY FIX CZ FIX DX FIX DY 0 DZ 0

$ Free end of a cantilever
CVE CB 0 CY 0 CZ 0 DX 0 DY 0 DZ 0
```

---

### CVM — Intermediate Support at a Node

Defines an intermediate support of the next member at an existing node.

**Syntax:**
```
CVM NO CB CY CZ DX DY DZ EZ EY
```

| Parameter | Type       | Unit        | Default | Description |
|-----------|------------|-------------|---------|-------------|
| `NO`      | int        | —           | —       | Node number (required) |
| `CB`      | float/enum | `[kNm³]`    | 0       | Warping spring (bi-moment): value, `FIX` or `AUTO` |
| `CY`      | float/enum | `[kN/m]`    | 0       | Spring for the lateral displacement in y: value, `FIX` or `AUTO` |
| `CZ`      | float/enum | `[kN/m]`    | 0       | Spring for the lateral displacement in z: value, `FIX` or `AUTO` |
| `DX`      | float/enum | `[kNm/rad]` | 0       | Rotational spring for torsion: value, `FIX` or `AUTO` |
| `DY`      | float/enum | `[kNm/rad]` | 0       | Rotational spring for the moment M_y: value, `FIX` or `AUTO` |
| `DZ`      | float/enum | `[kNm/rad]` | 0       | Rotational spring for the moment M_z: value, `FIX` or `AUTO` |
| `EZ`      | float/enum | `[mm]`      | 0.0     | Eccentricity of the support in local z: value, `TOP` or `BOT` |
| `EY`      | float/enum | `[mm]`      | 0.0     | Eccentricity of the support in local y: value, `RIGH` or `LEFT` |

> The first position of the record is an unnamed slot in the `.err` file. Always write `NO` explicitly: `CVM NO 1001 ...`, never `CVM 1001 ...`.
> Unlike `CVA` / `CVE`, all springs are 0 by default. Enter every restrained direction.
> Use `MTHD 2` in `CTRL`.

**Typical usage:**
```
$ Lateral and torsional restraint at node 1001
CVM NO 1001 CY FIX CZ FIX DX FIX
```

---

### CVL — Lateral Restraint at a Station

Defines a lateral and / or torsional restraint at any station of the next member. No finite element node is required at the station.

**Syntax:**
```
CVL REF S CY DX HDIV EZ EY
```

| Parameter | Type       | Unit        | Default | Description |
|-----------|------------|-------------|---------|-------------|
| `REF`     | enum       | —           | `*`     | Reference of the position `S` (see table below) |
| `S`       | float      | `[m]`/`[-]` | 0       | Distance in m, or relative position (0–1) for `REF XI` |
| `CY`      | float/enum | `[kN/m]`    | 0       | Spring for the lateral displacement in y: value or `FIX` |
| `DX`      | float/enum | `[kNm/rad]` | 0       | Rotational spring for torsion: value or `FIX` |
| `HDIV`    | int        | —           | `*`     | Equal partitioning of the member, e.g. `HDIV 3` = three equal parts |
| `EZ`      | float/enum | `[mm]`      | 0.0     | Eccentricity of the restraint in local z: value, `TOP` or `BOT` |
| `EY`      | float/enum | `[mm]`      | 0.0     | Eccentricity of the restraint in local y: value, `RIGH` or `LEFT` |

**REF — reference of the position:**

| Value  | Meaning |
|--------|---------|
| `STRT` | Distance from the start of the member |
| `END`  | Distance from the end of the member |
| `MID`  | Distance from the middle of the member |
| `XI`   | Relative position between start (0) and end (1) |

> `AUTO` is not available for `CVL`.
> Two examples in the manual use `DX FREE`. `FREE` is neither described there nor listed in the `.err` file — omit the parameter instead (default 0 = free).
> `HDIV` without `CY` and `DX` creates restraints with zero stiffness.
> Use `MTHD 2` in `CTRL`.

**Typical usage:**
```
$ Lateral restraint at mid-span
CVL REF MID S 0 CY FIX

$ Lateral and torsional restraint 1.0 m from the start
CVL REF STRT S 1.0 CY FIX DX FIX

$ Restraints dividing the member into 4 equal parts
CVL HDIV 4 CY FIX
```

---

### CV — Continuous Support

Defines a continuous elastic support along the next member (e.g. by sheeting).

**Syntax:**
```
CV DX CY CZ
```

| Parameter | Type  | Unit          | Default | Description |
|-----------|-------|---------------|---------|-------------|
| `DX`      | float | `[kNm/m/rad]` | 0       | Continuous torsional support |
| `CY`      | float | `[kN/m²]`     | 0       | Continuous support in local y direction |
| `CZ`      | float | `[kN/m²]`     | 0       | Continuous support in local z direction |

> If the torsional support is created by a lateral support, the flexural stiffness of the flange must be added to `DX` manually.

**Typical usage:**
```
CV DX 5.0 CY 1000
```

---

### EIGE — Storage of Eigenforms

Stores eigenforms of the member as load cases for the visualisation in the Viewer.

**Syntax:**
```
EIGE TYPE NEIG LCB
```

| Parameter | Type | Unit | Default | Description |
|-----------|------|------|---------|-------------|
| `TYPE`    | enum | —    | —       | Type of eigenvalue (required, see table below) |
| `NEIG`    | int  | —    | 1       | (Maximum) number of eigenvalues of the requested type |
| `LCB`     | int  | —    | —       | Load case base number for the storage (required) |

**TYPE — type of eigenvalue:**

| Value  | Meaning |
|--------|---------|
| `BUCK` | Decisive eigenvalues for all effects combined (M + N) |
| `NCRY` | Eigenvalues decisive for N_cr,y |
| `NCRZ` | Eigenvalues decisive for N_cr,z |
| `NCRT` | Eigenvalues decisive for N_cr,T |
| `MCR`  | Eigenvalues decisive for M_cr |

> `EIGE` does not start a calculation. `MEMB` is still required and must follow.
> Choose `LCB` so that no existing load case is overwritten.
> Do not confuse this record with `MEMB ... TYPE EIGE`, which calculates eigenvalues without a design check.

**Typical usage:**
```
EIGE TYPE BUCK NEIG 3 LCB 5000
```

---

### MEMB — Selection of the Member

Selects the elements of the member, defines the type of analysis and starts the calculation.

**Syntax:**
```
MEMB REF FROM TO INC SKY SKZ TYPE ID TITL NCS
```

| Parameter | Type     | Unit | Default | Description |
|-----------|----------|------|---------|-------------|
| `REF`     | enum     | —    | `CONT`  | Reference type of the selection (see table below) |
| `FROM`    | int      | —    | 1       | First element number, or structural line number |
| `TO`      | int      | —    | `FROM`  | Last element number |
| `INC`     | int      | —    | 1       | Increment of the element number |
| `SKY`     | float    | `[-]`| —       | Effective buckling length factor for major axis bending (optional) |
| `SKZ`     | float    | `[-]`| —       | Effective buckling length factor for transverse bending (optional) |
| `TYPE`    | enum     | —    | `LAT`   | Type of analysis (see table below) — always give it explicitly |
| `ID`      | int      | —    | SLN number | Number of the design element |
| `TITL`    | string   | —    | —       | **not documented — do not use** |
| `NCS`     | int/enum | —    | `AUTO`  | Cross-section: `AUTO` = from the elements; `> 0` = existing section number used for eigenvalues **and** design; `< 0` = existing section number used for the design **only** |

**REF — reference type:**

| Value  | Meaning |
|--------|---------|
| `BEAM` | Beam element numbers |
| `SLN`  | Structural line number |
| `TRUS` | Truss element numbers |
| `CONT` | Continuation record: further elements of the same member |

**TYPE — type of analysis:**

| Value  | Meaning | EN 1993-1-1 | Utilisation in the output |
|--------|---------|-------------|---------------------------|
| `FLEX` | Centric compression: axial force only, no bending moments or eccentricities | 6.3.1 | `n-y`, `n-z` |
| `LAT`  | Major axis bending: bending and transverse loads, axial force ignored | 6.3.2 | `m-y` |
| `LTB`  | Combined bending and axial compression: all effects | 6.3.3, Eq. 6.61 / 6.62 | `nm-y`, `nm-z` and the single components |
| `EIGE` | Eigenvalues only, no design check | — | — |

> Use `LTB` for beams and columns with bending and axial force, `FLEX` for truss members and pure compression members.
> N_cr and M_cr come from the eigenvalue analysis with the given supports. `SKY` / `SKZ` replace it for N_cr by the Euler formula with the given buckling length factor.
> If the eigenvalue analysis fails, BDK uses analytical formulas (N_cr with β = 1.0) and prints a warning. Check the supports first; otherwise give `SKY` and `SKZ` explicitly.
> `CONT` follows a `BEAM` or `SLN` selection. Write the continuation lines indented without record name, exactly as in the example below.
> Members of truss elements require `TYPE FLEX`. Beam and truss elements cannot be mixed in one member.
> For a sequence of structural lines always give `ID`; otherwise BDK picks any free number.
> Design elements created by DECREATOR are selected with `ID` only, without `REF` and `FROM`.
> The check refers to the axes y-y and z-z. For angles and other sections with rotated principal axes (u-u, v-v) this needs special care — inform the user.

**Typical usage:**
```
$ One structural line, bending and axial force
MEMB REF SLN FROM 5 TYPE LTB ID 3

$ Beam elements 10001 to 10016
MEMB REF BEAM FROM 10001 TO 10016 INC 1 TYPE LTB ID 20

$ Member consisting of the structural lines 5, 3 and 11
MEMB SLN 5 TYPE LTB ID 30
     CONT 3
     CONT 11

$ Truss element with given buckling lengths
MEMB REF TRUS FROM 201 SKY 1.0 SKZ 1.0 TYPE FLEX

$ Existing design element 1000 from DECREATOR
MEMB TYPE LTB ID 1000
```

---

## Complete BDK Block Examples

### Example 1 — Beam with lateral restraint at mid-span (EN 1993-1-1)

Steel beam on structural line 1. The ULS combinations LC 101 and 102 are defined in SOFILOAD (`TYPE (D)` + `COPY`) and analysed in ASE.

```
+PROG BDK
HEAD Buckling resistance of main beam SLN 1

!*!Label Output Control
ECHO MEMB FULL
ECHO EIGE YES

!*!Label Design Parameters
CTRL OPT EN CURV AUTO SCL AUTO LCST 1901 MTHD 2 LTB AUTO SWY NO SWZ NO

!*!Label Load Case Selection
LC NO 101
LC NO 102

!*!Label Support Conditions
CVA CB 0 CY FIX CZ FIX DX FIX DY 0 DZ 0     $ fork support
CVE CB 0 CY FIX CZ FIX DX FIX DY 0 DZ 0     $ fork support
CVL REF MID S 0 CY FIX                      $ secondary beam at mid-span

!*!Label Member
MEMB REF SLN FROM 1 TYPE LTB ID 1

END
```

### Example 2 — Column and bracing in one block

```
+PROG BDK
HEAD Buckling resistance of column and bracing

!*!Label Design Parameters
CTRL OPT EN CURV AUTO SCL AUTO MTHD 2 LTB AUTO SWY NO SWZ NO

!*!Label Load Case Selection
LC NO 101

!*!Label Column SLN 11 (springs from the structure at the top)
CVA CB 0 CY FIX CZ FIX DX FIX DY 0 DZ 0
CVE CB 0 CY AUTO CZ AUTO DX AUTO DY AUTO DZ AUTO
MEMB REF SLN FROM 11 TYPE LTB ID 11

!*!Label Bracing (truss element 201)
CVA CB 0 CY FIX CZ FIX DX FIX DY 0 DZ 0     $ supports repeated for every member
CVE CB 0 CY FIX CZ FIX DX FIX DY 0 DZ 0
MEMB REF TRUS FROM 201 SKY 1.0 SKZ 1.0 TYPE FLEX

END
```

### Example 3 — Design element from DECREATOR

```
+PROG DECREATOR
HEAD Design element for the buckling check

DSLN NO 1000 FREF REF TITL 'Beam SLN 1'
  DGEO OPT SLN ID 1
  DSLC REF XI S (0 1 0.10)                  $ design sections every 0.1 L

LC 101

END

+PROG BDK
HEAD Buckling resistance of design element 1000

CTRL OPT EN CURV AUTO SCL AUTO MTHD 2
LC NO 101

CVA CB 0 CY FIX CZ FIX DX FIX DY 0 DZ 0
CVE CB 0 CY FIX CZ FIX DX FIX DY 0 DZ 0
CVL REF MID S 0 CY FIX

MEMB TYPE LTB ID 1000

END
```

### Example 4 — Critical loads and eigenforms without design check

```
+PROG BDK
HEAD Eigenvalues and eigenforms of column SLN 11

ECHO EIGE YES                               $ off by default

LC NO 101

CVA CB 0 CY AUTO CZ AUTO DX AUTO DY AUTO DZ AUTO
CVE CB 0 CY AUTO CZ AUTO DX AUTO DY AUTO DZ AUTO

EIGE TYPE BUCK NEIG 3 LCB 5000              $ eigenforms for the Viewer
MEMB REF SLN FROM 11 TYPE EIGE ID 11

END
```

---

## Unit Summary for BDK

| Quantity | Unit | Parameters |
|----------|------|------------|
| Warping spring | `[kNm³]` | `CB` (CVA, CVE, CVM) |
| Translational spring | `[kN/m]` | `CY`, `CZ` (CVA, CVE, CVM), `CY` (CVL) |
| Rotational spring | `[kNm/rad]` | `DX`, `DY`, `DZ` (CVA, CVE, CVM), `DX` (CVL) |
| Continuous support | `[kN/m²]` | `CY`, `CZ` (CV) |
| Continuous torsional support | `[kNm/m/rad]` | `DX` (CV) |
| Position on the member | `[m]`, or `[-]` for `REF XI` | `S` (CVL) |
| Eccentricity of supports | `[mm]` | `EZ`, `EY` (CVA, CVE, CVM, CVL) |
| Dimensionless factors | `[-]` | `SKY`, `SKZ` (MEMB); `BETA`, `LLT0`, `BMY`, `BMZ`, `BMQY`, `BMQZ`, `SFAC` (CTRL) |
| Numbers / identifiers | — | LC `NO`; CVM `NO`; CTRL `LCST`; EIGE `NEIG`, `LCB`; MEMB `FROM`, `TO`, `INC`, `ID`, `NCS` |

> Only `EZ` and `EY` accept a unit annotation. Enter all other values as plain numbers in the unit of this table.
