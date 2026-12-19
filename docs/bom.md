# BOM

Every part in the machine, priced. **No line has been through a checkout** — these are
December 2026 estimates gathered by browsing AliExpress, Amazon, LCSC and JLCPCB. The
`Basis` column says how each number was arrived at, because that is the difference between a
budget and a guess:

- **seen** — a price observed on a real product page for that spec, during research
- **est** — my estimate for that class of part; no specific SKU chosen yet
- **sum** — the lines above it, added

The honest headline is that most of this is `est`. The parts that dominate the total —
controllers, enclosure, mains hardware — are class estimates, not quotes. Assume the total is
±25% until the first order is placed.

Editable version: [bom.csv](../bom.csv). Totals recalculate when you edit a quantity.

---

## Frame

| Part | Spec | Qty | Unit | Ext | Basis |
|---|---|---|---|---|---|
| Extrusion | 2040, 500 mm | 4 | $12 | $48 | est |
| Extrusion | 2040, 400 mm | 4 | $10 | $40 | est |
| Hardware kit | Corner brackets, T-nuts, M5 | 1 | $30 | $30 | est |
| | | | | **$118** | |

## Motion

| Part | Spec | Qty | Unit | Ext | Basis |
|---|---|---|---|---|---|
| Linear rail | MGN12H, 400 mm, with carriage | 2 | $22 | $44 | seen |
| Linear rail | MGN12H, 140 mm, with carriage | 1 | $14 | $14 | est |
| Linear rail | MGN12, 80 mm, with carriage | 1 | $12 | $12 | est |
| Ballscrew | SFU1204, 400 mm, C7 | 1 | $35 | $35 | est |
| Ballscrew | SFU1204, 150 mm, C7 | 1 | $28 | $28 | est |
| Ballscrew | SFU1204, 100 mm, C7 | 1 | $25 | $25 | est |
| Bearing blocks, couplers, nut housings | BK/BF10 per axis | 1 | $40 | $40 | est |
| Stepper | NEMA 17, 0.55 N·m | 4 | $14 | $56 | est |
| | | | | **$254** | |

## Electronics

| Part | Spec | Qty | Unit | Ext | Basis |
|---|---|---|---|---|---|
| Controller PCB | 4-layer, 100 × 100, ENIG | 1 | $12 | $12 | est (JLCPCB calculator) |
| Assembly fees | Stencil, setup, placement, one side | 1 | $60 | $60 | est |
| Respin allowance | One board revision | 1 | $45 | $45 | est |
| MCU | RP2040, QFN-56 | 5 | $1.00 | $5 | est |
| Ethernet | W5500, LQFP-48 | 5 | $1.80 | $9 | est |
| Ethernet jack | RJ45 magjack with magnetics | 5 | $2.00 | $10 | est |
| Stepper driver | TMC2209, QFN | 6 | $3.00 | $18 | est |
| Buck converter | 24 V → 5 V / 3.3 V | 5 | $1.50 | $7.50 | est |
| Passives, connectors, MOSFETs | — | 1 | $25 | $25 | est |
| PSU | 24 V, 10 A, enclosed | 1 | $35 | $35 | est |
| | | | | **$226.50** | |

The respin allowance is a real line, not padding. The first revision of a custom board almost
never works first time, and the alternative is discovering that after the budget is spent.

## Spindle

| Part | Spec | Qty | Unit | Ext | Basis |
|---|---|---|---|---|---|
| Spindle | 500 W ER11, air cooled, with 120 V VFD | 1 | $85 | $85 | est |
| Collets | ER11, 3.175 mm, AA grade | 3 | $6 | $18 | est |
| Spindle cable | Shielded, 4-core | 1 | $12 | $12 | est |
| | | | | **$115** | |

## Tool changer

This is the line that needs explaining, because $101 is four separate parts and none of them is
an off-the-shelf unit you can Google. **It is not a purchased part and it is not borrowed from
an open-source design. It is a mechanism we are building.**

| Part | What it actually is | Qty | Unit | Ext | Basis |
|---|---|---|---|---|---|
| Nut driver | Hex socket + flexible coupling on its own stepper | 1 | $15 | $15 | est |
| Lock pin | Solenoid-driven pin that drops into the spindle shaft | 1 | $25 | $25 | est |
| Tool stations | ER11 collet + nut + bit, pre-assembled, one per tool | 3 | $12 | $36 | est |
| Rack | Printed rack with brush rings | 1 | $25 | $25 | est |
| | | | | **$101** | |

How it works, in one paragraph: each bit lives permanently in its own ER11 collet and nut, at
the right depth, sitting in a station in the rack. To change tools the spindle parks over the
station, the lock pin holds the shaft still, and a small stepper turns the collet nut off the
spindle's own thread. The tool stays in its station. To pick one up, the spindle lowers onto the
nut and turns the other way until it is tight.

What that cost is *not*: a commercial automatic tool changer. The cheapest purchased option is
an ISO20 spindle with a pneumatic drawbar, which is about $1,040 for the spindle alone plus a
compressor. This machine buys $101 of hardware and accepts that it needs a week of testing to
prove out — see the qualification gate in [design.md](design.md) §7.

## Vacuum and extraction

| Part | Spec | Qty | Unit | Ext | Basis |
|---|---|---|---|---|---|
| Vacuum pump | Rotary vane, 24 V, ~60 L/min | 1 | $75 | $75 | est |
| Blower | Centrifugal, 120 V, 250 W | 1 | $45 | $45 | est |
| Prefilter | Washable foam | 1 | $6 | $6 | est |
| HEPA filter | H13, internal | 1 | $25 | $25 | est |
| Pressure switches | — | 3 | $8 | $24 | est |
| Inline filter | Protects the pump | 1 | $8 | $8 | est |
| | | | | **$183** | |

## Bed

| Part | Spec | Qty | Unit | Ext | Basis |
|---|---|---|---|---|---|
| Platen | Aluminium tooling plate, 400 × 150 × 10 mm | 1 | $45 | $45 | est |
| Gasket | Closed-cell foam, 5 mm, perimeter seal | 1 | $8 | $8 | est |
| Plenum | Base and fittings, fabricated | 1 | $20 | $20 | est |
| | | | | **$73** | |

## Blank handling

| Part | Spec | Qty | Unit | Ext | Basis |
|---|---|---|---|---|---|
| Suction cup | Bellows, 40 mm | 2 | $6 | $12 | est |
| Solenoid valve | 24 V | 1 | $5 | $5 | est |
| | | | | **$17** | |

## Enclosure and wiring

| Part | Spec | Qty | Unit | Ext | Basis |
|---|---|---|---|---|---|
| Enclosure | Panels, frame, hinges, lid interlock, acoustic lining | 1 | $180 | $180 | est |
| Mains and wiring | DIN rail, contactor, fuses, inlet, terminals, cable chain, wire | 1 | $150 | $150 | est |
| Limit switches | Homing | 3 | $4 | $12 | est |
| E-stop | Latching | 1 | $8 | $8 | est |
| | | | | **$350** | |

## Tooling

| Part | Spec | Qty | Unit | Ext | Basis |
|---|---|---|---|---|---|
| V-bit | 0.2 mm, 30° | 20 | $2 | $40 | est |
| Drill | Carbide, 0.9 mm | 20 | $1.50 | $30 | est |
| Endmill | 1.0 mm, 2-flute | 10 | $2 | $20 | est |
| Spare collets and nuts | — | 1 | $10 | $10 | est |
| | | | | **$100** | |

Consumables, not one-time parts. A 400-board event will use most of this.

---

## Totals

| | |
|---|---|
| **Hardware** | **$1,538** |
| Contingency, 20% | $307 |
| **Ask** | **$1,845** |

Machine cost per board, amortized over the first year at 2,400 boards: **$0.64**.
Marginal cost per board (blank and tooling): **$1.55**.

---

## Blanks

| Part | Spec | Qty | Unit | Ext |
|---|---|---|---|---|
| FR2 blank | 120 × 120 × 1.6 mm, single sided | 50 | $0.70 | $35 |

Buying smaller blanks for smaller boards is the biggest available cost saving: a 50 × 50 mm
blinky cut from a 60 × 60 blank costs about $0.25 in material instead of $0.70.

---

## What is not in this BOM

- **Assembly labour.** Ours, not a line item.
- **Software.** All open source: KiCad, pcb2gcode or FlatCAM, grblHAL.
- **The computer to run KiCad.** Assumed to exist.
- **Freight and import duty.** It is on the order of $100-150 for this mix from AliExpress,
  and it is not in the total.

---

## Scenarios

| Configuration | Hardware | With 20% |
|---|---|---|
| As specified (automatic tool change) | $1,538 | $1,845 |
| Without the tool changer, prompted swaps | $1,437 | $1,724 |
| With a commercial ISO20 ATC spindle | $3,073 | $3,688 |

The middle column is the fallback if the changer does not qualify: one flag in the job runner
turns every automatic change into an on-screen prompt, and nothing else changes.
