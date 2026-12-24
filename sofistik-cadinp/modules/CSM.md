# Module: CSM — Construction Stage Manager

## Purpose

CSM organises the analysis of structures built in stages: activation and removal of groups, loads and prestress per stage, creep and shrinkage, precamber, incremental launching and optimisation of cable forces. It also prepares the superposition and design of the finished structure. CSM does not calculate itself. It writes an input file with all ASE, AQB, MAXIMA and BEMESS runs, which must then be executed with `+apply`.

Sources: `csm.err` (header version 200070) for syntax; CSM Manual 2026, Service Pack 2026-6, for meanings and rules.

## Load this file when

The user requests construction stages, staged or segmental construction, creep and shrinkage over time, precamber, incremental launching, cable force optimisation, or the design of a prestressed bridge with stages.

## Prerequisites

1. **AQUA** — materials (concrete, reinforcement, prestressing steel) and sections
2. **SOFIMSHC** or **SOFIMSHA** — complete final system including temporary supports; **every part that is built separately in its own group**
3. **SOFILOAD** — actions `G_1`, `G_2`, `P`, `C` and the variable actions; loads for the stages as `LC ... TYPE NONE`
4. **TENDON** — if prestressed; `CS ICS1` = number of the stage of type `P`
5. **ASE** — analysis of the variable loads (traffic, temperature, settlement) on the final system, before the design

> CSM contains the superposition. The usual question about MAXIMA or explicit combinations does **not** apply to the CSM design; tell the user that `ACT` and `DESI MAX` build the combinations according to the design code.

## Module block template

```
+PROG CSM
HEAD Construction sequence

CTRL DL AUTO

!*!Label Stages
CS NO 10 TYPE G_1 TITL 'Superstructure'
CS NO 15 TYPE C_1 T 28 TITL 'Creep until add. load'
CS NO 20 TYPE G_2 TITL 'Additional dead load'
CS NO 35 TYPE C_2 T 36500 NCRE 4 TITL 'Creep to infinity'

!*!Label Groups
GRP NO ALL ICS1 10 T0 7

!*!Label Loads
LC NO 2 ICS1 20

SELE BEAM 1005 X 0[m]
END

+apply "$(NAME)_csm.dat"
```

> **Key rules:**
> - **Never forget the `+apply` line** after the block. Without it only the input file is written and nothing is calculated. Write it at the start of a line, outside all `+PROG` blocks.
> - Without `CTRL FILE` a stage run creates `<project>_csm.dat`, a design run `<project>_desi.dat`, an optimisation `<project>_csmequ.dat`. With `CTRL FILE 'uls'` the name is `<project>_uls.dat`.
> - Do not write ASE blocks for the stages yourself. CSM generates them.
> - Group numbers, stage numbers and tendon stages must match: group activated in 10, tendon `ICS1 11`, stage `CS 11 TYPE P`.
> - Self-weight and prestress are activated automatically. `LC` contains only other loads.
> - Use separate `+PROG CSM` blocks for stage analysis, superposition and design checks.
> - Keep the number ranges of the generated load cases free (see *Load Case Numbers*).
> - The keywords for `CS TYPE` and `ACT TYPE` are defined in the manual and by the actions in SOFILOAD; the `.err` file does not list them.

## Commands

| Command | Purpose |
|---------|---------|
| `CTRL` | Control Options |
| `CS` | Construction Stages |
| `GRP` | Groups in the Construction Sequence |
| `LC` | Loads in the Construction Sequence |
| `GRCS` | Group Settings for Single Stages |
| `TXCS` | ASE Text for Single Stages |
| `WAIT` | Groups Without Creep |
| `LAUN` | Incremental Launching |
| `CAMB` | Precamber |
| `CREP` | Creep Parameters |
| `DEPS` | Additional Creep and Shrinkage |
| `TBEX` | T-Beam Method, Eccentric Beams |
| `ACT` | Actions for the Design |
| `DESI` | Superposition and Design |
| `GRPD` | Groups for the Design |
| `LAM` | Fatigue Coefficients |
| `COMB` | AASHTO Combinations |
| `GAMT` | Temporary Safety Factors |
| `LCCS` | Loads for the Design of a Stage |
| `DECS` | Stage to be Designed |
| `COPY` | Copy Design Results |
| `SUMA` | Sums per Action |
| `REIN` | Reinforcement Distribution |
| `SELE` | Sections for the Check Print |
| `BOX` | Part for the Plots |
| `QCUT` | Cuts for Plots |
| `SCAL` | Scales of the Plots |
| `EXPO` | Export of the Input |
| `EQLC` | Optimisation: Load Cases |
| `EQUU` | Optimisation: Displacement |
| `EQPP` | Optimisation: Reaction |
| `EQBE` | Optimisation: Element Force |
| `EQIT` | Optimisation: Iteration |
| `KINK` | Kink at a New Segment |
| `CABL` | Cable Anchorage Angles |
| `MEX` | Additional Eccentricity |
| `BOND` | Shear Between Slab and Steel Beam |
| `TEMP` | Temperature for T-Beams and Shell Bridges |
| `ECHO` | Output Control |

> The records `TEST`, `DESB`, `BRIO` and `frei` exist only in the `.err` file: not documented — do not use.

## Load Case Numbers

For stage number `n` (up to 999 stages):

| Load case | Content |
|-----------|---------|
| 4000 + n | Total state: all displacements and forces after stage n |
| 5000 + n | Difference: change caused by stage n |
| 6000 + n | Internal stresses from creep and shrinkage (AQB) |
| 7000 + n | Resulting stresses including creep and shrinkage (AQB) |
| 15000 + n, 16000 + n | Primary and secondary effect of prestress |
| 1101–1499 | SLS superposition: 11xx characteristic, 12xx infrequent, 13xx frequent, 14xx quasi-permanent |
| 1901–1998 | Superposition with factor 1.0 |
| 2101–2199 | ULS superposition |
| 2501–2599, 2601–2699 | Accidental and seismic superposition |
| 2801–2899 | Fatigue |
| 9001–9499 | Internal superpositions |

> With more than 1000 stages or `CTRL GPCS 1` the ranges are 40000, 50000, 60000 and 70000.
> Reaction and displacements after stage 20: LC 4020. Effect of the prestress alone in stage 11: LC 5011. Stresses in prestressed beams: LC 7000 + n, not 4000 + n.
> Never use these numbers for own load cases.

---

### CTRL — Control Options

Sets options of the stage analysis, the design run and the generated input files.

**Syntax:**
```
CTRL OPT VAL V2 ... V8 TEXT
```

| Parameter | Type | Unit | Default | Description |
|-----------|------|------|---------|-------------|
| `OPT` | enum | — | — | Control option (see table below) |
| `VAL` | float/enum | — | — | Value |
| `V2`…`V8` | float | — | — | Further values |
| `TEXT` | string | — | — | Text for `ASE`, `ASE2`, `AQB`, `BEME`, `HEAD`, up to 64 characters per record |

**OPT — stage analysis:**

| Value | Meaning |
|-------|---------|
| `DL` | `AUTO` self-weight activated with the group (default), `NO` off |
| `CREP` | `RCRE` real creep, each load part with its own age (default); `STAN` one creep value per stage |
| `BEAM` | Creep and shrinkage of beams: `AQB`, `DSLN` (design elements), `ASE`, or `TBEA` (T-beam method with slab elements); default depends on the system |
| `EMOD` | `AUTO` stiffness grows with the concrete age (default), `NO` off |
| `RELZ` | `AUTO` relaxation of the prestressing steel (default), `NO` off |
| `EIGE` | Creep model: `EN10`, `MC90`, `MC10` or `SUM`; default from the material |
| `CANT` | How new elements join the deformed system (see table below; default 12) |
| `PROB` | `LINE` (default), `NONL` material, `TH3` geometric, `TH3B` or `NONB`; `V2` = iterations, `V3` = tolerance, `V4` = FMAX, `V8` = TOL8 |
| `NMAT` | `YES` / `NO`: non-linear material of the elements in ASE (default `NO`) |
| `CAST` | `1` = additional load cases for the system built in one go |
| `GPCS` | `1` = separate G, P and C when temporary supports are removed |
| `PLC` | Primary load case for the first stage (default 0) |
| `SVRF` | Share of the reinforcement that resists creep and shrinkage in AQB (default 1.0) |
| `B_G1` | `YES` stages of type `B` are stored as `G_1` for the design (default), `NO` as `B` |
| `ASE` | Text line for the ASE runs; `VAL` and `V2` = first and last stage |
| `ASE2` | As `ASE`, inserted after the groups |
| `AQB` | Text line for the AQB runs |
| `BEME` | Text line for the BEMESS runs |
| `HEAD` | Title for the generated runs |
| `TEST` | Only stages from `VAL` to `V2`; `ANI` = check the sequence without analysis; `STEP` = search for instabilities |
| `STOR` | Bit pattern: `+1` store stresses (LC 7000…), `+2` group settings for DYNA, `+4` single MAXIMA and ASE blocks, `+8` load case list for AQB, `+64` keep old load cases |

**OPT — design run and output:**

| Value | Meaning |
|-------|---------|
| `FILE` | Name part of the generated file: `CTRL FILE 'uls'` creates `<project>_uls.dat` |
| `GAMC` | Safety factors for the restraint part of creep and shrinkage at ULS: `VAL` unfavourable (1.35 or 1.00, chosen automatically), `V2` favourable (1.00) |
| `PKIN` | Factor for the lower characteristic prestress; `V2` for `P_1`. Default 0.90; 0.95 for immediate bond |
| `PKSU` | Factor for the upper characteristic prestress |
| `MAXI` | Combination rule: `0` eq. 6.10, `1` eq. 6.10a/b, `2` as `1` with GAMF; `V2 ALL` also infrequent; `V3` for non-linear temperature |
| `RSET` | `0` = do not superpose result sets |
| `LCRI` | Number of the reinforcement distribution for BEMESS |

**OPT — optimisation:**

| Value | Meaning |
|-------|---------|
| `LCEQ` | Load case number of the equation run (default 1999) |
| `ADDF` | `1` = add the new factors to the previous ones |

**VAL — `CTRL CANT`, position of new elements:**

| Value | Meaning |
|-------|---------|
| `0` | Theoretical position |
| `1` | Original inclination, connected to the deformed end |
| `2` | Tangential to the deformed end (free cantilever) |
| `5` | As `1` to `3` with the XY position kept: values `5`, `6`, `7` |
| `11` | As `1`, each node separately (e.g. in-situ slab on deformed girders) |
| `12` | As `2`, each node separately (default) |
| `21` | As `11` without couplings; likewise `22` for `12` |

> `CANT 3` (new segment is bent to fit) and `CANT 4` (closing segment) are only allowed for single stages: `CS ... CANT 3`.
> `GAMC` and `V2` must be set in the first stage run, because the load cases are created there.
> To use the current stage number in an ASE text, write `xxx_cs_csm` instead of `#cs_csm`; otherwise the variable is replaced too early.
> Set `CTRL EMOD NO` or `CTRL CREP STAN` only on request.
> Further `OPT` keywords exist only in the `.err` file (`PRIN`, `NCS`, `WARN`, `INCL`, `CABL`, `VERS`): not documented — do not use.

**Typical usage:**
```
CTRL DL AUTO
CTRL CANT 1
CTRL PROB TH3 V2 120
CTRL ASE 110 150 TEXT 'CTRL ITER 3'
CTRL FILE 'uls'
```

---

### CS — Construction Stages

Lists the construction stages in the order of time.

**Syntax:**
```
CS NO TYPE T RH TEMP NCRE PROB LAUN LAU2 FACV CANT ICS1 FACP TITL
```

| Parameter | Type | Unit | Default | Description |
|-----------|------|------|---------|-------------|
| `NO` | int/enum | — | — | Stage number 1–9998, ascending in time; `ACTU` = the last `CS` record; `ACT1`…`ACT9` = that number + 1 … + 9 |
| `TYPE` | string | — | `B` | Type of stage (see table below) |
| `T` | float | `[d]` | 0 | Duration of a creep stage in days |
| `RH` | float/enum | `[%]` | 80 | Relative humidity: number or keyword (see table below) |
| `TEMP` | float | `[°C]` | 20 | Mean temperature of the concrete |
| `NCRE` | int | — | 1 | Number of steps into which a creep stage is divided |
| `PROB` | enum | — | — | `LINE` = this stage linear, although `CTRL PROB` is non-linear |
| `LAUN` | float | `[m]` | — | Launching distance in this stage (`LAUN NO_L 1`) |
| `LAU2` | float | `[m]` | — | Launching distance for the second direction (`LAUN NO_L 2`) |
| `FACV` | float | — | — | `0` = start this stage from the undeformed position |
| `CANT` | int | — | — | Position of new elements in this stage (see `CTRL CANT`) |
| `ICS1` | int | — | — | Stage of the tendons for partial prestress |
| `FACP` | float | — | — | Share of the prestress of `ICS1` |
| `TITL` | string | — | — | Title, up to 24 characters |

**TYPE — type of stage:**

| Value | Meaning |
|-------|---------|
| `G_1` | New concrete member hardens, its self-weight acts (also `G`); also for new springs, cables, supports |
| `G_2` | Additional permanent load, active for creep |
| `P` | Prestress; the stage number is `ICS1` of `TENDON CS` |
| `P_0` | Prestress separated by type, e.g. immediate bond `P_0` and subsequent bond `P_1`; up to `P_4` |
| `C_1` | Creep and shrinkage up to opening to traffic, always included in the design (also `C`) |
| `C_2` | Creep and shrinkage after opening, included only if unfavourable |
| `B` | Change of the system or temporary load: supports, launching, formwork carriage |
| `SL` | Short-term load without creep; removed after the stage |
| `ZC` | Quasi-permanent live load that only acts during creep; not included in the design |
| `R` | Earth pressure as **variable** action, also `R_1`, `R_2`; use `G_3` or `B` if it is large and permanent |
| `D_1` | AASHTO name for `G_1` |
| `PS` | AASHTO name for prestress, `PS_0` … `PS_4` |
| `CR` | AASHTO name for creep and shrinkage, `CR_1` … `CR_4` |

**RH — humidity keywords:**

| Value | Meaning |
|-------|---------|
| `ARID` | 30 %, very dry |
| `INTE` | 50 %, interior |
| `TEMP` | 70 %, exterior |
| `TROP` | 90 %, tropical or above water |

> **Numbering:** main stages in steps of 10, e.g. 10 concrete, 11 prestress, 12 grouting, 15 creep, 20 next segment. Later additions then fit in between.
> Creep stages (`C_1`, `C_2`) need `T` in days. Divide long periods with `NCRE`.
> Grouting alone causes no forces and needs no stage of its own in CSM.
> Separate creep before and after opening to traffic (`C_1`, `C_2`), because the design treats them differently.
> The default `TYPE` is `B`. Always give the type.

**Typical usage:**
```
CS NO 10 TYPE G_1 TITL 'Span 1'
CS NO 11 TYPE P TITL 'Prestress span 1'
CS NO 15 TYPE C_1 T 28 RH 70 TITL 'Creep 28 days'
CS NO 20 TYPE G_2 TITL 'Superimposed dead load'
CS NO 35 TYPE C_2 T 36500 RH 70 NCRE 4 TITL 'Creep to infinity'
```

---

### GRP — Groups in the Construction Sequence

Defines when each element group is activated, loaded and removed, and its concrete age.

**Syntax:**
```
GRP NO ICS1 ATIL HFIX BEDD SITU T0 TS FAC1 ICSD PHIF QUEA QEMX ASTI FACD VAL TITL
```

| Parameter | Type | Unit | Default | Description |
|-----------|------|------|---------|-------------|
| `NO` | int/string | — | `ALL` | Group number; `ALL` or `-` = default for all groups |
| `ICS1` | int/enum | — | `ACTU` | Stage in which the stiffness is activated; `99999` = never; `ACTU` = the last `CS` record; `ACT1`…`ACT9` = that number + 1 … + 9 |
| `ATIL` | int | — | — | Last stage in which the group is active; default until the end |
| `HFIX` | int | — | — | Stage from which hinges of the group are fixed |
| `BEDD` | int | — | 0 | Stage from which the bedding of QUADs acts |
| `SITU` | int | — | `*` | Stage in which the weight of an in-situ part of a composite section acts; negative = that many stages before the stiffness |
| `T0` | float | — | 7 | Effective concrete age at the first loading in days, related to 20 °C |
| `TS` | float | — | `*` | Age at the start of shrinkage in days; default min(3, `T0`) |
| `FAC1` | float | `[-]` | 1.0 | Stiffness factor at the first activation |
| `ICSD` | int/enum | — | `ICS1` | Stage in which the self-weight acts (≥ `ICS1`); keywords as for `ICS1` |
| `PHIF` | float | `[-]` | 1.0 | Creep factor of springs and beddings; with real creep only `1` or `0` |
| `QUEA` | float | — | — | As in ASE `GRP2` |
| `QEMX` | float | — | — | As in ASE `GRP2` |
| `ASTI` | int | — | — | Last stage with stiffness (removal of cables) |
| `FACD` | float | `[-]` | — | Factor of the self-weight in a second run (ULS after SLS) |
| `VAL` | enum | — | `YES` | `YES` or `LIN`: linear elements in a non-linear analysis, as ASE `GRP VAL` |
| `TITL` | — | — | — | **not documented — do not use** |

> Start with one record for all groups, then add records for groups with other values.
> `TITL` appears in official examples as a group title, but the manual does not describe it. Give the titles in SOFIMSHC or SOFIMSHA (`GRP ... TITL`).
> Every group that is built or removed separately needs its own primary group in the system.
> Temporary supports: own group with `ICS1` and `ATIL`; the stage after `ATIL` needs a `CS` record so that the forces are redistributed.
> Shrinkage between `TS` and `T0` is not counted. For steel composite sections enter `T0` = `TS`, so that all shrinkage is considered.
> A second CSM run with ULS factors (`FACD 1.35`, `CTRL PLC`, `CTRL STOR +64`) must not contain creep stages or tendons in beams.

**Typical usage:**
```
GRP NO ALL ICS1 10 T0 14 PHIF 1
GRP NO 2 ICS1 20 T0 7              $ span 2
GRP NO 90 ICS1 10 ATIL 19          $ temporary support, removed in stage 20
```

---

### LC — Loads in the Construction Sequence

Activates load cases from SOFILOAD in the stages.

**Syntax:**
```
LC NO TYPE ICS1 ATIL FACT
```

| Parameter | Type | Unit | Default | Description |
|-----------|------|------|---------|-------------|
| `NO` | int | — | 1 | Load case number from SOFILOAD |
| `TYPE` | string | — | — | Obsolete, without effect; the type of the stage counts |
| `ICS1` | int/enum | — | `ACTU` | First stage in which the load acts; `ACTU` = the last `CS` record; `ACT1`…`ACT9` = that number + 1 … + 9 |
| `ATIL` | int | — | — | Last stage in which the load acts; default until the end |
| `FACT` | float | `[-]` | 1 | Load factor |

> Only additional loads belong here. **Self-weight and prestress are activated automatically** (`CTRL DL AUTO`, `TENDON CS ICS1`).
> For a stage of type `SL` enter `ATIL` = `ICS1`.
> Define load cases that are only used in CSM in SOFILOAD with `LC ... TYPE NONE`. The action comes from the type of the stage.
> The same load case can appear several times with different factors and periods. Easiest is load case number = stage number.

**Typical usage:**
```
LC NO 2 ICS1 20                    $ superimposed dead load, stays
LC NO 71 ICS1 14 ATIL 14           $ temporary load, stage 14 only
```

---

### GRCS — Group Settings for Single Stages

Changes stiffness, stresses or hinges of a group in one stage.

**Syntax:**
```
GRCS NO CS FACS FACL PREX HING
```

| Parameter | Type | Unit | Default | Description |
|-----------|------|------|---------|-------------|
| `NO` | int | — | — | Group number |
| `CS` | int/enum | — | `ACTU` | Stage; `ACTU` = the last `CS` record; `ACT1`…`ACT9` = that number + 1 … + 9 |
| `FACS` | float | `[-]` | 1 | Factor of the stiffness; `0` = group removed |
| `FACL` | float | `[-]` | 1 | Factor of the stresses taken from the previous stage; `0` = installed free of stress |
| `PREX` | float | `[kN]` | 0 | Prestress of the group, e.g. to lift a support spring |
| `HING` | enum | — | — | `ACTI` = hinges active, `FIX` = hinges fixed |

> Do not combine `FACL` with the optimisation (`EQLC`).
> Lifting a support: with a spring of 1E6 kN/m, `PREX -1E4` lifts it by 1 cm. `TXCS` with `ELEM SPRI ... UX` is often clearer.

**Typical usage:**
```
GRCS NO 21 CS (60 69 1) FACS 0     $ group 21 removed in stages 60 to 69
```

---

### TXCS — ASE Text for Single Stages

Inserts a text line into the ASE input of the given stages.

**Syntax:**
```
TXCS ICS1 ATIL TEXT
```

| Parameter | Type | Unit | Default | Description |
|-----------|------|------|---------|-------------|
| `ICS1` | int | — | — | First stage |
| `ATIL` | int | — | — | Last stage |
| `TEXT` | string | — | — | ASE input line in quotes |

> The text is not checked by CSM. Use only records from `ASE.md`.
> Imposed displacements (`UX`) stay active. Enter them in **one** stage only, without `ATIL`.

**Typical usage:**
```
TXCS ICS1 240 TEXT 'ELEM SPRI 5001 UX 20[mm]'      $ lift the support by 20 mm
```

---

### WAIT — Groups Without Creep

Excludes a group from creep during a period, to model a time shift between parts of the structure.

**Syntax:**
```
WAIT NO FROM TO
```

| Parameter | Type | Unit | Default | Description |
|-----------|------|------|---------|-------------|
| `NO` | int | — | — | Group number |
| `FROM` | int | — | — | First stage of the period |
| `TO` | int | — | — | Last stage of the period |

**Typical usage:**
```
WAIT NO 2 FROM 61 TO 61
```

---

### LAUN — Incremental Launching

Defines the groups that are moved and the direction of launching. The distances are given in `CS LAUN`.

**Syntax:**
```
LAUN GRP DX ... DZ XM ... ZM NR1 ... NR2 PHI NO_L
```

| Parameter | Type | Unit | Default | Description |
|-----------|------|------|---------|-------------|
| `GRP` | int | — | — | Group that moves |
| `DX`…`DZ` | float | `[m]` | — | Unit vector of the direction (length 1) |
| `XM`…`ZM` | float | `[m]` | — | Centre of a circular launching |
| `NR1`…`NR2` | int | — | — | Nodes of a free axis of rotation |
| `PHI` | float | `[rad]` | — | `1` = rotation; `CS LAUN` is then an angle in rad |
| `NO_L` | int | — | 1 | `1` = launching with `CS LAUN`, `2` = with `CS LAU2` (second side) |

> The distance in `CS` is the total position in this stage, not the increment.
> `CS ... FACV 0` starts the launching from the undeformed position.

**Typical usage:**
```
LAUN GRP 1 DX 1.0
CS NO 100 TYPE G_1 LAUN -50[m] TITL 'Launching start'
CS NO 101 TYPE G_1 LAUN -48[m]
```

---

### CAMB — Precamber

Calculates the precamber for a target stage, or prints it.

**Syntax:**
```
CAMB CS MODE GAP GRP0 SEL0 TABN TABB TABC TABV TABF LC
```

| Parameter | Type | Unit | Default | Description |
|-----------|------|------|---------|-------------|
| `CS` | int | — | — | Stage in which the displacements shall become zero |
| `MODE` | enum | — | `LINE` | Type of analysis (see table below) |
| `GAP` | — | — | — | **not documented — do not use** |
| `GRP0` | int/list | — | `*` | Groups without precamber, e.g. pylons |
| `SEL0` | int/enum | — | `ALL` | Directions without precamber: `ALL`, or sum of `1` x, `2` y, `4` z, `8` φx, `16` φy, `32` φz |
| `TABN` | int | — | `*` | Nodes for the table |
| `TABB` | int | — | — | Boundary elements for the table |
| `TABC` | int | — | `*` | Stages for the table |
| `TABV` | int | — | 3 | Displacement in the table: `1` x, `2` y, `3` z, `4`–`6` rotations |
| `TABF` | int | — | 1 | Table format: `1` stages to the right, `2` nodes to the right |
| `LC` | int | — | `*` | Load case with a given precamber (`MODE CANT`, `MANU`) |

**MODE — type of analysis:**

| Value | Meaning |
|-------|---------|
| `LINE` | Linear: only the displacements are corrected; needs **no** new analysis |
| `EQIT` | Non-linear: iteration together with the optimisation of forces |
| `EQI0` | As `EQIT`, more stable but slower |
| `FIX` | Analysis with the precamber of an earlier `EQIT` run |
| `MANU` | Precamber given in load case `LC` |
| `CANT` | Same as `MANU` |
| `ANI` | Plot of the precamber of the whole system |

> `MODE LINE` belongs in a separate CSM block **after** the finished stage analysis, without `+apply`.
> `GRP0` and `SEL0` need their own `CAMB` record.
> Further `MODE` keywords exist only in the `.err` file (`NONL`): not documented — do not use.

**Typical usage:**
```
+PROG CSM
HEAD Precamber for stage 35
CAMB CS 35
END
```

---

### CREP — Creep Parameters

Overrides creep and shrinkage values of a material or group.

**Syntax:**
```
CREP MNO GRP PHI EPS DEFQ T0 TS EXP
```

| Parameter | Type | Unit | Default | Description |
|-----------|------|------|---------|-------------|
| `MNO` | int | — | — | Material number |
| `GRP` | int/string | — | — | Group number |
| `PHI` | float | — | `*` | Creep coefficient; only with `CTRL CREP STAN` |
| `EPS` | float | — | `*` | Shrinkage strain, negative |
| `DEFQ` | float | `[m]` | -1.40 | Effective thickness of QUAD and BRIC elements; negative = factor of the thickness |
| `T0` | float | — | — | Separate age at loading for an added section part in days |
| `TS` | float | — | — | Separate start of shrinkage in days |
| `EXP` | string | — | — | Name of an exposition class with explicit creep curves |

> For real creep (default) scale the creep behaviour in AQUA instead of entering `PHI`.
> BRIC groups always need `DEFQ`.

**Typical usage:**
```
CREP GRP 4 DEFQ 0.35[m]
```

---

### DEPS — Additional Creep and Shrinkage

Adds creep or shrinkage in single stages, e.g. for early hardening.

**Syntax:**
```
DEPS MNO GRP CS DPHI DEPS RH
```

| Parameter | Type | Unit | Default | Description |
|-----------|------|------|---------|-------------|
| `MNO` | int | — | — | Material number |
| `GRP` | int | — | — | Group number |
| `CS` | int | — | — | Stage; default first active stage of the element |
| `DPHI` | float | — | — | Additional creep coefficient |
| `DEPS` | float | — | — | Additional shrinkage strain, negative |
| `RH` | float | `[%]` | — | Special humidity of the element |

**Typical usage:**
```
DEPS GRP 1 CS 15 DEPS -5E-5
```

---

### TBEX — T-Beam Method, Eccentric Beams

Reduces the axial stiffness of a slab during creep and shrinkage (T-beam method of ASE).

**Syntax:**
```
TBEX QGRP EACR
```

| Parameter | Type | Unit | Default | Description |
|-----------|------|------|---------|-------------|
| `QGRP` | int | — | — | Group of the slab elements |
| `EACR` | float | `[-]` | — | Factor of the axial stiffness for creep and shrinkage |

> Not allowed if the slab has transverse prestress.

**Typical usage:**
```
TBEX QGRP 5 EACR 1E-5
```

---

### ACT — Actions for the Design

Names the variable actions that the superposition for the design includes.

**Syntax:**
```
ACT TYPE FOR SLSF
```

| Parameter | Type | Unit | Default | Description |
|-----------|------|------|---------|-------------|
| `TYPE` | string | — | — | Action from SOFILOAD, e.g. `L_T`, `T`, `ZF` |
| `FOR` | enum | — | `CODE` | Limit states, list without blanks (see table below) |
| `SLSF` | float | `[-]` | 1.0 | Factor for `G_2` and `G_3` at SLS |

**FOR — limit states:**

| Value | Meaning |
|-------|---------|
| `SLS` | Serviceability |
| `ULS` | Ultimate |
| `FAT` | Fatigue with load model 3 |
| `ACCI` | Accidental |
| `EARQ` | Seismic |
| `CODE` | Automatic according to the design code; only for common road bridge actions |

> G, P and C come from the stages automatically. List only the other actions.
> Give `FOR` explicitly: `ACT T FOR SLS,ULS`.
> Settlements: `ZF` (expected) for SLS, `SF` (possible) for ULS.
> Further `FOR` keywords exist only in the `.err` file (`ALL`): not documented — do not use.

**Typical usage:**
```
ACT TYPE L_T FOR SLS,ULS
ACT TYPE T FOR SLS,ULS
```

---

### DESI — Superposition and Design

Starts the superposition or a design check. CSM writes the input for MAXIMA, AQB and BEMESS.

**Syntax:**
```
DESI TYPE ETYP PAR1 ... PAR8 PUNC COMB
```

| Parameter | Type | Unit | Default | Description |
|-----------|------|------|---------|-------------|
| `TYPE` | enum | — | — | Superposition or check (see table below) |
| `ETYP` | enum | — | `*` | `BEAM`, `QUAD`, `BRIC`, `TRUS`, `CABL`, `SPRI` or `RSET` |
| `PAR1`…`PAR8` | float | — | — | Parameters, meaning depends on `TYPE` (see table below) |
| `PUNC` | enum | — | `CHEK` | Punching at ULS: `YES` design, `CHEK` check only, `NO` none |
| `COMB` | int | — | — | Number of a `COMB` combination (AASHTO) |

**TYPE — superposition:**

| Value | Meaning |
|-------|---------|
| `MAX` | Superposition only (always the first step) |
| `MAXI` | As `MAX` with linear stresses from AQB |
| `MAX2` | As `MAX` without the statically determinate prestress of beams |
| `MAX3` | As `MAXI` without the statically determinate prestress of beams |
| `MAX0` | No superposition, only input for the checks |

**TYPE — checks:**

| Value | Meaning |
|-------|---------|
| `STAN` | All usual checks below except `NSTR` |
| `CHEK` | Detailed check print of the sections selected with `SELE` |
| `MREI` | Minimum reinforcement (robustness) |
| `DECO` | Decompression |
| `SIG` | Stresses |
| `CRAC` | Crack width |
| `ULTI` | Ultimate limit state |
| `FAT` | Fatigue with load model 3 |
| `ACCI` | Accidental situation |
| `EARQ` | Seismic situation |
| `NSTR` | Non-linear stresses at ULS |

**PAR1, PAR2, PAR3, PAR4, PAR8 — described parameters:**

| Value | Meaning |
|-------|---------|
| `MAX PAR1 1` | Statically determinate single span |
| `MAX PAR3` | Selected combinations, sum of `1` characteristic, `2` infrequent, `4` frequent, `8` quasi-permanent, `128` ULS and others; default all |
| `CRAC PAR1` | Permissible crack width in mm |
| `CRAC PAR2` | Combination: `1100` characteristic, `1200` infrequent, `1300` frequent, `1400` quasi-permanent; also for `DECO` |
| `MREI PAR1 0` | Robustness reinforcement off |
| `FAT PAR1` | Number of temperature and settlement cases |
| `PAR3 / PAR4` | Beams: factors of the primary and secondary effect of prestress |
| `PAR8` | Beams: number of force combinations (default 9); QUADs: `16` = all forces |

> Order: first a block with `ACT` and `DESI MAX`, then separate blocks with one or more checks.
> Give each block its own `CTRL FILE` name and run the created file with `+apply`.
> `DESI MAX` forces must not be used directly for prestressed or composite beams. These need the checks with AQB (`ULTI`, `SIG` …), which include the internal stress state.
> `FAT` needs an action with `FOR FAT`, `EARQ` one with `FOR EARQ`.
> Further `TYPE` keywords exist only in the `.err` file (`INFO`, `DECB`, `SIGB`, `CRAB`, `ULTB`, `ACCB`): not documented — do not use.

**Typical usage:**
```
DESI MAX
DESI ULTI
DESI CRAC PAR1 0.20
```

---

### GRPD — Groups for the Design

Limits the design checks of this block to groups.

**Syntax:**
```
GRPD NO
```

| Parameter | Type | Unit | Default | Description |
|-----------|------|------|---------|-------------|
| `NO` | int/list | — | — | Group numbers |

**Typical usage:**
```
GRPD NO 1,2
```

---

### LAM — Fatigue Coefficients

Sets the λ values for the damage equivalent stress ranges.

**Syntax:**
```
LAM LAMS LMS2 LAMT LMT2 LAML LML2 LAMC
```

| Parameter | Type | Unit | Default | Description |
|-----------|------|------|---------|-------------|
| `LAMS` | float | `[-]` | 1.0 | Reinforcement, span |
| `LMS2` | float | `[-]` | `LAMS` | Reinforcement, intermediate support |
| `LAMT` | float | `[-]` | 1.0 | Tendons, span |
| `LMT2` | float | `[-]` | `LAMT` | Tendons, intermediate support |
| `LAML` | float | `[-]` | 1.0 | Shear links, span |
| `LML2` | float | `[-]` | `LAML` | Shear links, intermediate support |
| `LAMC` | float | `[-]` | 1.0 | Concrete |

> The values depend on span, traffic and service life. Ask the user; do not invent them.

**Typical usage:**
```
LAM LAMS 1.44 LMS2 1.18 LAMT 1.30 LMT2 1.30
```

---

### COMB — AASHTO Combinations

Defines a load combination with explicit factors (AASHTO).

**Syntax:**
```
COMB NO ACT1 ... GAM9 AC10 ... GA12 PMIN PMAX TITL
```

| Parameter | Type | Unit | Default | Description |
|-----------|------|------|---------|-------------|
| `NO` | int | — | — | Combination number 1–29 (manual name `COMB`) |
| `ACT1`…`GAM9` | string/float | — | — | Pairs of action `ACTi` and factor `GAMi` |
| `AC10`…`GA12` | string/float | — | — | Further pairs `AC10`/`GA10` to `AC12`/`GA12` |
| `PMIN` | float | `[-]` | 1 | Factor for the lower prestress |
| `PMAX` | float | `[-]` | 1 | Factor for the upper prestress |
| `TITL` | string | — | — | Title, up to 24 characters |

> The title controls the use: with `STRENGTH` or `STRE` for ULS, with `DEFO` for displacements only, all others for SLS stresses.
> Only for AASHTO. Eurocode combinations are built by `ACT` and `DESI MAX`.

**Typical usage:**
```
COMB NO 1 ACT1 L_T GAM1 1.75 ACT2 T GAM2 0.50 TITL 'STRENGTH I'
```

---

### GAMT — Temporary Safety Factors

Changes the safety factors of a permanent part for the design of construction stages.

**Syntax:**
```
GAMT TYPE GAMU GAMF
```

| Parameter | Type | Unit | Default | Description |
|-----------|------|------|---------|-------------|
| `TYPE` | string | — | — | Type of stage, e.g. `G_1` |
| `GAMU` | float | `[-]` | — | Unfavourable factor |
| `GAMF` | float | `[-]` | — | Favourable factor |

> Valid until the next superposition run without `GAMT`.

**Typical usage:**
```
GAMT TYPE G_1 GAMU 1.25 GAMF 1.00
```

---

### LCCS — Loads for the Design of a Stage

Names additional load cases for the design of a construction stage.

**Syntax:**
```
LCCS NO ACT TYPE CALC
```

| Parameter | Type | Unit | Default | Description |
|-----------|------|------|---------|-------------|
| `NO` | int | — | — | Load case number |
| `ACT` | string | — | — | Action |
| `TYPE` | string | — | — | Superposition type, if different from SOFILOAD |
| `CALC` | int/enum | — | 1 | `1` = calculate the load case, `0` = already calculated |

> The stage design needs `DECS` and at least one `LCCS`.
> Further `CALC` keywords exist only in the `.err` file (`YES`, `DONE`): not documented — do not use.

**Typical usage:**
```
LCCS NO (921 923 1) ACT W
```

---

### DECS — Stage to be Designed

Selects the construction stage for a stage design.

**Syntax:**
```
DECS CS
```

| Parameter | Type | Unit | Default | Description |
|-----------|------|------|---------|-------------|
| `CS` | int | — | — | Stage number |

**Typical usage:**
```
LCCS NO 921 ACT W
DECS CS 199
DESI MAX
DESI ULTI
COPY LCR AUTO
CTRL FILE 'decs'
```

---

### COPY — Copy Design Results

Saves the results of a stage design before the next design overwrites them.

**Syntax:**
```
COPY LCR LCRC LC LCC BASE NXMI NYMI CDB
```

| Parameter | Type | Unit | Default | Description |
|-----------|------|------|---------|-------------|
| `LCR` | int/enum | — | — | Number of the reinforcement distribution, or keyword (see table below) |
| `LCRC` | int | — | — | New number of the distribution |
| `LC` | int | — | — | Load case to copy (results only) |
| `LCC` | int | — | — | New load case number |
| `BASE` | int | — | 60000 | Base number for `AUTO`; 600000 with more than 1000 stages |
| `NXMI` | float | `[kN/m]` | 0 | Minimum normal force n-xx of QUADs |
| `NYMI` | float | `[kN/m]` | 0 | Minimum normal force n-yy of QUADs |
| `CDB` | string | — | — | Name of another target database |

**LCR — keywords:**

| Value | Meaning |
|-------|---------|
| `AUTO` | Stresses and reinforcement distribution 1 of the stage |
| `AU11` | As `AUTO` with distribution 11 (ULS) |
| `AUTA` | As `AUTO` with all distributions 1 and 11–19 |

> A stage design deletes the reinforcement distributions 1–30. Copy the final design first, e.g. `COPY LCR 1 LCRC 31`.

**Typical usage:**
```
COPY LCR AUTO
```

---

### SUMA — Sums per Action

Stores the sum of the stage results separately for each action, for checks or an external design.

**Syntax:**
```
SUMA TYPE
```

| Parameter | Type | Unit | Default | Description |
|-----------|------|------|---------|-------------|
| `TYPE` | enum | — | `ALL` | Element type (see table below) |

**TYPE — element type:**

| Value | Meaning |
|-------|---------|
| `ALL` | All |
| `BEAM` | Beams |
| `NODE` | Support reactions |
| `TRUS` | Trusses |
| `CABL` | Cables |
| `SPRI` | Springs |
| `QUAD` | Shell elements |
| `DSLN` | Design elements |

> Results from LC 210000 on. The losses inside the tendons from creep and shrinkage are not included.

**Typical usage:**
```
SUMA TYPE BEAM
```

---

### REIN — Reinforcement Distribution

Sets the number of the AQB reinforcement distribution.

**Syntax:**
```
REIN LCR BBBB
```

| Parameter | Type | Unit | Default | Description |
|-----------|------|------|---------|-------------|
| `LCR` | int | — | 1 | Number of the distribution |
| `BBBB` | — | — | — | **not documented — do not use** |

**Typical usage:**
```
REIN LCR 1
```

---

### SELE — Sections for the Check Print

Selects beam sections or shell elements for the detailed stress output.

**Syntax:**
```
SELE BEAM X Y Z BOUN
```

| Parameter | Type | Unit | Default | Description |
|-----------|------|------|---------|-------------|
| `BEAM` | int | — | — | Beam number (full number) |
| `X` | float | `[m]` | 0 | Position on the beam, or X of a QUAD |
| `Y` | float | `[m]` | — | Y of a QUAD |
| `Z` | float | `[m]` | — | Z of a QUAD |
| `BOUN` | — | — | — | **not documented — do not use** |

> Select one section in every stage run, e.g. at mid-span. It shows whether prestress and creep are plausible.

**Typical usage:**
```
SELE BEAM 1005 X 0[m]
```

---

### BOX — Part for the Plots

Limits the automatic plots to a part of the system.

**Syntax:**
```
BOX XMIN ... ZMAX GRP GDIV
```

| Parameter | Type | Unit | Default | Description |
|-----------|------|------|---------|-------------|
| `XMIN`…`ZMAX` | float | `[m]` | — | Limits of the part |
| `GRP` | int/enum | — | `AUTO` | Groups for the plots; `AUTO` = prestressed or composite groups |
| `GDIV` | — | — | — | **not documented — do not use** |

**Typical usage:**
```
BOX ZMIN -1[m] ZMAX 0.1[m] GRP 1,2
```

---

### QCUT — Cuts for Plots

Defines cuts through shell elements for the design plots.

**Syntax:**
```
QCUT X1 ... Y1 X2 ... Y2
```

| Parameter | Type | Unit | Default | Description |
|-----------|------|------|---------|-------------|
| `X1`…`Y1` | float | `[m]` | — | Start point |
| `X2`…`Y2` | float | `[m]` | — | End point |

> Only `Y1` gives a cut along the whole length. An empty record deletes earlier cuts.

**Typical usage:**
```
QCUT Y1 0.0[m]
```

---

### SCAL — Scales of the Plots

Sets the scales of the automatic plots, or switches them off.

**Syntax:**
```
SCAL DISP BEAM BEAN LOAD QU_M QU_N QU_S AQ_S SIGD QUAS DESI
```

| Parameter | Type | Unit | Default | Description |
|-----------|------|------|---------|-------------|
| `DISP` | float | — | 0 | Displacements; `0` = no stage plots |
| `BEAM` | float | — | 0 | Bending moments of beams (kNm) |
| `BEAN` | float | — | 0 | Normal forces of beams (kN) |
| `LOAD` | float | — | 0 | Loads (kN) |
| `QU_M` | float | — | 0 | Moments of QUADs (kNm/m) |
| `QU_N` | float | — | 0 | Normal forces of QUADs (kN/m) |
| `QU_S` | float | — | 0 | Stresses of QUADs (N/mm²) |
| `AQ_S` | float | — | — | Section stresses (N/mm²); `0` = no check print |
| `SIGD` | float | — | — | Concrete compressive stresses (N/mm²) |
| `QUAS` | float | — | 0 | Reinforcement in cuts (cm²/m) |
| `DESI` | float | — | 1 | `0` = no plots in the design |

**Typical usage:**
```
SCAL AQ_S 5
```

---

### EXPO — Export of the Input

Writes the stored CSM input to `<project>_cse.dat`.

**Syntax:**
```
EXPO
```

**Typical usage:**
```
EXPO
```

---

### EQLC — Optimisation: Load Cases

Starts the optimisation. Names the fixed target state and the load cases whose factors are searched.

**Syntax:**
```
EQLC NO TYPE FMIN FMAX USE
```

| Parameter | Type | Unit | Default | Description |
|-----------|------|------|---------|-------------|
| `NO` | int/enum | — | — | Load case number; `CONT` = continue an optimisation |
| `TYPE` | enum | — | `FREE` | Type (see table below) |
| `FMIN` | float | — | — | Smallest factor (e.g. `0` for ballast) |
| `FMAX` | float | — | — | Largest factor |
| `USE` | int | — | — | Load case whose effect is used instead |

**TYPE — type:**

| Value | Meaning |
|-------|---------|
| `G` | Permanent state, target load case |
| `FREE` | Load case with free factor |
| `F` | Same factor as the previous load case |

> Each free load case needs one condition (`EQUU`, `EQPP` or `EQBE`).
> For staged systems the free load cases are the difference load cases 5000 + stage number.
> Aim at forces, not displacements; the shape is corrected afterwards with `CAMB`.

**Typical usage:**
```
EQLC NO 5111 ; EQBE NO 1001 X 0[m] MY -8000 ETYP BEAM CS 500
EQLC NO 5121 ; EQBE NO 2011 X 0[m] MY -8000 ETYP BEAM CS 500
```

---

### EQUU — Optimisation: Displacement

Condition for the displacement of a node.

**Syntax:**
```
EQUU NO UX ... UZ PHIX ... PHIZ CS ADD TOL DRX ... DRZ ETYP
```

| Parameter | Type | Unit | Default | Description |
|-----------|------|------|---------|-------------|
| `NO` | int | — | — | Node number, or element or group number with `ETYP` |
| `UX`…`UZ` | float | — | — | Target displacement in m |
| `PHIX`…`PHIZ` | float | — | — | Target rotation in rad |
| `CS` | int | — | — | Stage in which the condition applies |
| `ADD` | float | — | — | Factor of this value in a combined condition with the previous record |
| `TOL` | float | — | — | Tolerance in the unit of the target value |
| `DRX`…`DRZ` | float | — | — | Direction for `UX` or `PHIX` |
| `ETYP` | enum | — | — | Node of an element (see table below) |

**ETYP — node of an element:**

| Value | Meaning |
|-------|---------|
| `CBOT` | Lower node of cable `NO`; `CTOP` upper node |
| `TBOT` | Lower node of truss `NO`; `TTOP` upper node |
| `BBOT` | Lower node of beam `NO`; `BTOP` upper node |
| `B0` | Start node of beam `NO`; `BEND` end node |
| `CG_B` | Lower node of the first cable in group `NO`; `CG_T` upper node |
| `TG_B` | Lower node of the first truss in group `NO`; `TG_T` upper node |

> Equal displacements of two nodes: `EQUU 18 UZ 0`, then `EQUU 19 ADD -1`.

**Typical usage:**
```
EQUU NO 312 UZ 0 CS 500
```

---

### EQPP — Optimisation: Reaction

Condition for a support reaction.

**Syntax:**
```
EQPP NO PX ... PZ MX ... MZ CS ADD TOL
```

| Parameter | Type | Unit | Default | Description |
|-----------|------|------|---------|-------------|
| `NO` | int | — | — | Node number |
| `PX`…`PZ` | float | — | — | Target force in kN |
| `MX`…`MZ` | float | — | — | Target moment in kNm |
| `CS` | int | — | — | Stage in which the condition applies |
| `ADD` | float | — | — | Factor of this value in a combined condition with the previous record |
| `TOL` | float | — | — | Tolerance in the unit of the target value |

**Typical usage:**
```
EQPP NO 9001 PZ -2500 CS 500
```

---

### EQBE — Optimisation: Element Force

Condition for the force of a beam, truss, cable or spring.

**Syntax:**
```
EQBE NO X N ... VZ MT ... MZ DSIG MNO ETYP CS ADD TOL LC
```

| Parameter | Type | Unit | Default | Description |
|-----------|------|------|---------|-------------|
| `NO` | int | — | — | Element number |
| `X` | float | `[m]` | 0 | Position on the beam |
| `N`…`VZ` | float/enum | — | — | Target force in kN |
| `MT`…`MZ` | float/enum | — | — | Target moment in kNm |
| `DSIG` | float | — | — | Target difference of the stresses bottom − top in N/mm² |
| `MNO` | int | — | — | Material for `DSIG` in composite sections |
| `ETYP` | enum | — | `BEAM` | `BEAM`, `TRUS`, `CABL` or `SPRI` |
| `CS` | int | — | — | Stage in which the condition applies |
| `ADD` | float | — | — | Factor of this value in a combined condition with the previous record |
| `TOL` | float | — | — | Tolerance in the unit of the target value |
| `LC` | int | — | — | Load case for the keyword `FROM` |

**N, VY, VZ, MT, MY, MZ — target from a load case:**

| Value | Meaning |
|-------|---------|
| `FROM` | Take the target value from load case `LC` |

> Cables and trusses: use `N`. Rotational springs: use `MT`.

**Typical usage:**
```
EQBE NO 101 N 4500 ETYP CABL CS 500
```

---

### EQIT — Optimisation: Iteration

Repeats the stage analysis until the conditions are met (creep, non-linear systems).

**Syntax:**
```
EQIT ITER FMAX COPY
```

| Parameter | Type | Unit | Default | Description |
|-----------|------|------|---------|-------------|
| `ITER` | int | — | — | Number of iterations |
| `FMAX` | float | — | — | Limit for the change of the factors; `0.8` if the iteration oscillates |
| `COPY` | int | — | — | Base number for copies of the target load case after each iteration |

> Run the created file `<project>_csmequ.dat` with `+apply`.

**Typical usage:**
```
EQIT ITER 5 FMAX 1.5 COPY 80000
```

---

### KINK — Kink at a New Segment

Adds an angle when a segment is installed, to correct a deviation on site.

**Syntax:**
```
KINK CS GRP DXX ... DZZ
```

| Parameter | Type | Unit | Default | Description |
|-----------|------|------|---------|-------------|
| `CS` | int | — | — | Stage |
| `GRP` | int | — | — | Group of the new segment |
| `DXX`…`DZZ` | float | `[mrad]` | 0 | Rotation about the global axes |

> An empty `KINK` or a new stage run deletes it.

**Typical usage:**
```
KINK CS 120 GRP 2 DYY 1.5[mrad]
```

---

### CABL — Cable Anchorage Angles

Prints the changes of the end rotations of cables for the design of the anchorages.

**Syntax:**
```
CABL LC1 LC2 TYPE
```

| Parameter | Type | Unit | Default | Description |
|-----------|------|------|---------|-------------|
| `LC1` | int | — | — | First load case (the first record defines the permanent state) |
| `LC2` | int | — | — | Last load case |
| `TYPE` | enum | — | `FULL` | `FULL` = load cases contain dead load and prestress, `DIFF` = differences only |

**Typical usage:**
```
CABL LC1 4500 LC2 4500 TYPE FULL
```

---

### MEX — Additional Eccentricity

Copies a load case and increases the bending moments of compressed elements by an eccentricity.

**Syntax:**
```
MEX LC DIFF EX_Z EX_Y EX_R EX_Q GRP
```

| Parameter | Type | Unit | Default | Description |
|-----------|------|------|---------|-------------|
| `LC` | int | — | — | Load case |
| `DIFF` | int | — | — | Offset for the number of the new load case |
| `EX_Z` | float | `[mm]` | 0 | Eccentricity in local z |
| `EX_Y` | float | `[mm]` | 0 | Eccentricity in local y (beams) |
| `EX_R` | float | `[mm]` | 0 | Eccentricity in the direction of the resulting moment (beams) |
| `EX_Q` | float | `[mm]` | 0 | Eccentricity of QUADs |
| `GRP` | int | — | — | Group; default all |

> A tool independent of the construction stages, useful for piers and columns.

**Typical usage:**
```
MEX LC 15 DIFF 100000 EX_Z 60[mm] EX_Y 30[mm]
```

---

### BOND — Shear Between Slab and Steel Beam

Stores the jumps of the beam normal force as bond force (systems with slab elements and eccentric steel beams).

**Syntax:**
```
BOND LC SIGN END DIFF
```

| Parameter | Type | Unit | Default | Description |
|-----------|------|------|---------|-------------|
| `LC` | int/string | — | — | Load case, or `MAXI` = all normal force cases of `DESI MAX` |
| `SIGN` | int | — | 1 | `0` = always positive |
| `END` | int | — | 1 | `0` = zero at the ends, `1` = value at the ends, `2` = also at branches |
| `DIFF` | — | — | — | **not documented — do not use** |

> Do not use envelopes of `VZ`; their sign changes within the span. Envelopes of `N` are suitable.

**Typical usage:**
```
BOND LC 4035
```

---

### TEMP — Temperature for T-Beams and Shell Bridges

Creates a load case with uniform temperature and gradient that causes no restraint in a statically determinate system.

**Syntax:**
```
TEMP LC TN DT HM SM GRP TO GRPM TOM MODE TITL
```

| Parameter | Type | Unit | Default | Description |
|-----------|------|------|---------|-------------|
| `LC` | int | — | — | Load case number |
| `TN` | float | — | 0 | Uniform temperature change |
| `DT` | float | — | 0 | Difference bottom − top (local z); with `ZVAR` change per metre |
| `HM` | float | `[mm]` | — | Height of the main girder to which `DT` refers |
| `SM` | float | `[mm]` | — | Distance of the zero point below the node plane |
| `GRP` | int | — | — | First group |
| `TO` | int | — | — | Last group |
| `GRPM` | int | — | — | First group of haunched main girders |
| `TOM` | int | — | — | Last group of haunched main girders |
| `MODE` | enum | — | `SLAB` | Type of system (see table below) |
| `TITL` | string | — | — | Title, up to 24 characters |

**MODE — type of system:**

| Value | Meaning |
|-------|---------|
| `SLAB` | Grillage with slab elements |
| `ZVAR` | Three-dimensional shell model, temperature varies with global Z |

**Typical usage:**
```
TEMP LC 90 TN 27.0 DT -9.2 HM 1800[mm] SM 656[mm] GRP 1 TO 6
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
| `VAL` | enum/int | — | `YES` | `NO`, `YES`, `FULL` or `EXTR`; `OFF` = no analysis; for `CREP` also the line width |

**OPT — output category:**

| Value | Meaning |
|-------|---------|
| `FULL` | All categories |
| `CS` | Stages |
| `GRP` | Groups |
| `LC` | Load cases |
| `CREP` | Creep parameters, overview of the stages |
| `RCRE` | Partial creep factors of real creep |
| `OPTI` | Optimisation |

> Further `OPT` keywords exist only in the `.err` file (`EXPO`, `EQU`): not documented — do not use.

**Typical usage:**
```
ECHO RCRE FULL
```

---

## Complete CSM Block Example

### Example 1 — Prestressed two-span beam built in one stage

System and tendon from the examples in `SOFIMSHA.md` and `TENDON.md`: groups 1 and 2, tendon stressed in stage 11, additional dead load in LC 2.

```
+PROG CSM
HEAD Construction sequence

CTRL DL AUTO
ECHO RCRE YES

!*!Label Stages
CS NO 10 TYPE G_1 TITL 'Superstructure'
CS NO 11 TYPE P TITL 'Prestress'
CS NO 15 TYPE C_1 T 40 RH 70 TITL 'Creep until add. load'
CS NO 20 TYPE G_2 TITL 'Additional dead load'
CS NO 25 TYPE C_1 T 60 RH 70 TITL 'Creep until opening'
CS NO 35 TYPE C_2 T 36500 RH 70 NCRE 4 TITL 'Creep to infinity'

!*!Label Groups
GRP NO ALL ICS1 10 T0 14 PHIF 1

!*!Label Additional Loads
LC NO 2 ICS1 20

!*!Label Check Print
SELE BEAM 1005 X 0[m]
SCAL AQ_S 5

END

+apply "$(NAME)_csm.dat"
```

### Example 2 — Span-by-span construction with temporary support

Group 1 = span 1, group 2 = span 2, group 90 = temporary support (springs).

```
+PROG CSM
HEAD Span by span construction

CTRL DL AUTO
CTRL CANT 1

CS NO 10 TYPE G_1 TITL 'Span 1'
CS NO 15 TYPE C_1 T 28 TITL 'Creep 28 days'
CS NO 20 TYPE G_1 TITL 'Span 2 on temp. support'
CS NO 25 TYPE C_1 T 28 TITL 'Creep 28 days'
CS NO 30 TYPE B TITL 'Temp. support removed'
CS NO 32 TYPE G_2 TITL 'Additional dead load'
CS NO 35 TYPE C_1 T 60 TITL 'Creep until opening'
CS NO 45 TYPE C_2 T 36500 NCRE 4 TITL 'Creep to infinity'

GRP NO ALL ICS1 10 T0 7
GRP NO 2 ICS1 20 T0 7
GRP NO 90 ICS1 20 ATIL 29

LC NO 2 ICS1 32

SELE BEAM 1010 X 0[m]
END

+apply "$(NAME)_csm.dat"
```

### Example 3 — Superposition and design

```
+PROG CSM
HEAD Superposition
ACT TYPE L_T FOR SLS,ULS
ACT TYPE L_U FOR SLS,ULS
ACT TYPE T FOR SLS,ULS
DESI MAX
CTRL FILE 'maxi'
END

+apply "$(NAME)_maxi.dat"

+PROG CSM
HEAD Check print of one section
DESI CHEK
SELE BEAM 1005 X 0[m]
CTRL FILE 'chek'
END

+apply "$(NAME)_chek.dat"

+PROG CSM
HEAD Ultimate limit state
DESI ULTI
CTRL FILE 'uls'
END

+apply "$(NAME)_uls.dat"

+PROG CSM
HEAD Serviceability
DESI MREI
DESI DECO
DESI CRAC
DESI SIG
CTRL FILE 'sls'
END

+apply "$(NAME)_sls.dat"
```

## Unit Summary for CSM

| Quantity | Unit | Parameters |
|----------|------|------------|
| Launching distance, coordinates | `[m]` | `LAUN`, `LAU2`, `X`, `Y`, `Z`, `XMIN`…`ZMAX`, `XM`…`ZM`, `DEFQ` |
| Heights, eccentricities | `[mm]` | `HM`, `SM`, `EX_Z`…`EX_Q` |
| Temperature | `[°C]` | `TEMP` (CS), `TN`, `DT` |
| Normal force of shells | `[kN/m]` | `NXMI`, `NYMI` |
| Rotation | `[mrad]` | `DXX`…`DZZ` (KINK) |

> Without unit annotation (no unit id in the `.err` file): durations and ages in days (`T`, `T0`, `TS`), humidity in % (`RH`), forces and displacements of the optimisation in kN, kNm, m and rad (`EQUU`, `EQPP`, `EQBE`), `PREX` in kN, all factors, and all stage, group and load case numbers.
> `DX`, `DY`, `DZ` of `LAUN` are a unit vector (length 1); the `.err` file assigns the length unit m.
