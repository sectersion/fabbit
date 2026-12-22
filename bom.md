# BOM

Two kinds of line: **sourced** rows have a real listing and a real price. **Allowance** rows are
estimates for parts not yet picked, kept so the total is complete. Replace an allowance with a
sourced row as you find the part.

Prices are before tax and freight.

## Sourced

| # | Part | Spec | Qty | Unit | Ext | Source | Date | Notes |
|---|---|---|---|---|---|---|---|---|
| 1 | Spindle kit | 0.8 kW ER11, 24000 RPM, air cooled, body Ø65 × 223 mm, 110 V variant; includes 1.5 kW VFD, 65 mm clamp, 9 × ER11 collets (Φ1-Φ7 + Φ4, Φ6), aviation plug | 1 | $163.49 | $163.49 | [AliExpress 3256807888040504](https://www.aliexpress.us/item/3256807888040504.html) | 2026-12-19 | 4 × 7002 bearings, max torque 0.32 N·m, 3.0 A, 400 Hz |
| 2 | Linear rail | MGN15H, 150 mm, with carriage | 1 | $12.36 | $12.36 | [AliExpress 2252799821165718](https://www.aliexpress.us/item/2252799821165718.html) | 2026-12-19 | Z axis. 16 mm block height, 32 mm wide, 43.4 mm long, 21.56 N·m allowable moment |
| 3 | Ballscrew kit | SFU1204, C7 rolled, 200 mm, BK10 + BF10 + DCG12H nut housing + coupler | 1 | $21.74 | $21.74 | [AliExpress 2251832853926580](https://www.aliexpress.us/item/2251832853926580.html) | 2026-12-19 | Z axis. 4 mm lead. Coupler supplied is 6.35 × 8 mm, unused |
| 4 | Stepper | NEMA 17 42HS40, 2 A, 0.42-0.48 N·m, 5 mm shaft, 40 mm body, 1 m cable | 4 | $14.14 | $56.56 | AliExpress | 2026-12-19 | X, Y, Z and the nut runner |
| 5 | Coupler | Jaw spider coupler, D25 × L35, 5 × 8 mm | 3 | $4.75 | $14.25 | [AliExpress 3256805844884811](https://www.aliexpress.us/item/3256805844884811.html) | 2026-12-19 | One per axis; replaces the 6.35 × 8 in each ballscrew kit |
| 6 | Collet | ER11-1/8 (3.175 mm), imperial, accuracy 0.005 mm | 2 | $9.85 | $19.70 | [AliExpress 3256811372675418](https://www.aliexpress.us/item/3256811372675418.html) | 2026-12-19 | One in use, one spare |
| 7 | Z axis plates | 6061, 6 mm — fixed (rail, BK10, BF10, motor) and moving (block, nut housing, clamp) | 1 | $35.00 | $35.00 | SendCutSend | 2026-12-19 | Two plates with holes, cut from DXF; confirm at order |
| 8 | Spindle cable | GX16-4, shielded, 4-core 1.5 mm², 2 m | 1 | $12.00 | $12.00 | AliExpress | 2026-12-22 | Check the kit box first; many include one |
| | | | | | **$335.10** | | | |

## Allowances

Not yet sourced. Prices are class estimates for budgeting, replaceable one row at a time.

### Frame

| Part | Spec | Qty | Unit | Ext |
|---|---|---|---|---|
| Extrusion | 2040, 500 mm | 4 | $12 | $48 |
| Extrusion | 2040, 400 mm | 4 | $10 | $40 |
| Brackets, corner plates, T-nuts | — | 1 | $30 | $30 |
| | | | | **$118** |

### X and Y motion

| Part | Spec | Qty | Unit | Ext |
|---|---|---|---|---|
| Linear rail | MGN15H, 400 mm, X | 2 | $20 | $40 |
| Linear rail | MGN15H, 200 mm, Y | 1 | $14 | $14 |
| Ballscrew kit | SFU1204, 400 mm, BK10/BF10, housing | 1 | $28 | $28 |
| Ballscrew kit | SFU1204, 200 mm, BK10/BF10, housing | 1 | $22 | $22 |
| Plate, X carriage | 6061, 6 mm, SendCutSend | 1 | $30 | $30 |
| | | | | **$134** |

### Bed

| Part | Spec | Qty | Unit | Ext |
|---|---|---|---|---|
| Platen | Aluminium tooling plate, 400 × 150 × 10 mm | 1 | $45 | $45 |
| Gasket | Closed-cell foam, 5 mm | 1 | $8 | $8 |
| Plenum and fittings | — | 1 | $20 | $20 |
| | | | | **$73** |

### Vacuum and extraction

| Part | Spec | Qty | Unit | Ext |
|---|---|---|---|---|
| Vacuum pump | Rotary vane, 24 V, ~60 L/min | 1 | $55 | $55 |
| Blower | Centrifugal, 120 V, 250 W | 1 | $45 | $45 |
| HEPA filter | H13, internal | 1 | $25 | $25 |
| Prefilter | Washable foam | 1 | $6 | $6 |
| Pressure switches | — | 3 | $8 | $24 |
| Inline filter | Platen and pump | 1 | $8 | $8 |
| | | | | **$163** |

### Electronics

| Part | Spec | Qty | Unit | Ext |
|---|---|---|---|---|
| Controller PCB | 4-layer, 100 × 100, ENIG, 5 pcs | 1 | $12 | $12 |
| Assembly fees | Stencil, setup, placement | 1 | $60 | $60 |
| Respin allowance | One revision | 1 | $45 | $45 |
| RP2040, W5500, magjack, TMC2209 ×6, bucks, passives | LCSC | 1 | $74 | $74 |
| PSU | 24 V, 10 A, enclosed | 1 | $35 | $35 |
| Mains hardware | DIN rail, contactor, fuses, inlet, terminals | 1 | $80 | $80 |
| Cable chain, wire, connectors | — | 1 | $70 | $70 |
| Limit switches | Homing | 3 | $4 | $12 |
| E-stop | Latching | 1 | $8 | $8 |
| | | | | **$396** |

### Enclosure

| Part | Spec | Qty | Unit | Ext |
|---|---|---|---|---|
| Panels, frame, hinges, lid interlock, acoustic lining | — | 1 | $180 | $180 |
| | | | | **$180** |

### Material handling

| Part | Spec | Qty | Unit | Ext |
|---|---|---|---|---|
| Hopper platform | Spring-loaded, sheet metal | 1 | $20 | $20 |
| Suction cup | Bellows, 40 mm | 2 | $6 | $12 |
| Solenoid valve | 24 V | 1 | $5 | $5 |
| Tubing and fittings | — | 1 | $10 | $10 |
| | | | | **$47** |

### Tool changer

| Part | Spec | Qty | Unit | Ext |
|---|---|---|---|---|
| Nut driver | Socket and coupling | 1 | $15 | $15 |
| Lock pin | With solenoid | 1 | $25 | $25 |
| Tool stations | Collet + nut + bit, pre-assembled | 3 | $12 | $36 |
| Rack | Printed, with brush rings | 1 | $25 | $25 |
| | | | | **$101** |

### Tooling and fasteners

| Part | Spec | Qty | Unit | Ext |
|---|---|---|---|---|
| V-bit | 0.2 mm, 30° | 10 | $2 | $20 |
| Drill | Carbide, 0.9 mm | 10 | $1.50 | $15 |
| Endmill | 1.0 mm, 2-flute | 5 | $2 | $10 |
| Fasteners | M3/M4/M5 assortment | 1 | $25 | $25 |
| | | | | **$70** |

## Totals

| | |
|---|---|
| Sourced | $335.10 |
| Allowances | $1,282 |
| **Hardware subtotal** | **$1,617** |
| Contingency, 20% | $323 |
| **Total** | **$1,940** |

## Consumables

| Part | Spec | Qty | Unit | Ext |
|---|---|---|---|---|
| FR2 blank | 120 × 120 × 1.6 mm, single sided | 50 | $0.70 | $35 |

## Not in this BOM

Freight and import duty, roughly $100-150 for this mix. Assembly labour. Software, all open
source.
