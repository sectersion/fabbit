# BOM

Prices in USD, sourced from AliExpress / Amazon / Elecrow listings observed 2026-12-15.
Treat every number as an estimate: verify at order time, and expect ±20% on imports.

Base machine is sized for 120 × 120 mm blanks, 100 × 100 mm max board, single-sided FR2.

---

## Summary

| Scenario | Total | With 20% contingency |
|---|---|---|
| **Base + nut-runner ATC** (recommended) | **$1,302** | **$1,562** |
| Base + manual swap (no autonomy) | $1,151 | $1,381 |
| Base + ISO20 ATC spindle | $2,686 | $3,223 |

The ATC decision is worth ~$1,400 and it is the only line item that changes the shape of
the project. See §3.

---

## 1. Base machine

| # | Item | Qty | Unit | Total | Notes |
|---|---|---|---|---|---|
| 1 | 2040 extrusion, 500 mm | 4 | $12 | $48 | frame |
| 2 | 2040 extrusion, 400 mm | 4 | $10 | $40 | cross members |
| 3 | Corner brackets, T-nuts, M5 hardware | — | — | $30 | |
| 4 | MGN12H rail, 400 mm | 2 | $22 | $44 | X axis |
| 5 | MGN12H rail, 140 mm | 1 | $14 | $14 | Y axis |
| 6 | MGN12 rail, 80 mm | 1 | $12 | $12 | Z axis |
| 7 | SFU1204 ballscrew, 400 mm | 1 | $35 | $35 | X |
| 8 | SFU1204 ballscrew, 150 mm | 1 | $28 | $28 | Y |
| 9 | SFU1204 ballscrew, 100 mm | 1 | $25 | $25 | Z |
| 10 | Bearing blocks, couplers, nut housings | — | — | $40 | |
| 11 | NEMA 17, 0.55 N·m | 4 | $14 | $56 | XYZ + ATC |
| 12 | FluidNC 6x controller (ESP32, integrated drivers) | 1 | $49 | $49 | Elecrow |
| 13 | PSU 48 V 10 A | 1 | $35 | $35 | spindle |
| 14 | PSU 24 V 6 A | 1 | $20 | $20 | logic, motors |
| 15 | 0.8 kW ER11 spindle, air cooled, 110 V | 1 | $95 | $95 | VFD included |
| 16 | ER11 collet 3.175 mm, AA grade | 3 | $6 | $18 | matched set |
| 17 | Shop vac | 1 | $80 | $80 | chip extraction |
| 18 | Cyclone separator | 1 | $30 | $30 | |
| 19 | HEPA filter | 1 | $25 | $25 | |
| 20 | Hose, fittings, blast gate | — | — | $25 | |
| 21 | Aluminum tooling plate, 400 × 150 × 10 mm | 1 | $45 | $45 | platen, bought flat |
| 22 | Foam gasket stock, 5 mm | 1 | $8 | $8 | platen seal |
| 23 | Pressure switch | 3 | $8 | $24 | platen, shroud, cup |
| 24 | Pneumatic cylinder, 40 mm stroke | 1 | $15 | $15 | pick head |
| 25 | Bellows suction cup, 40 mm | 2 | $6 | $12 | |
| 26 | Solenoid valve, 24 V | 2 | $5 | $10 | pick head, air blast |
| 27 | Tubing, push fittings, regulator | — | — | $15 | |
| 28 | Enclosure panels (acrylic/alu), hinges, interlock, LED | — | — | $96 | |
| 29 | DIN rail, terminal blocks, cable chain, wire, connectors | — | — | $100 | |
| 30 | Limit switches, E-stop | 4 | $4 | $17 | |
| 31 | V-bit 0.2 mm 30°, 10-pack | 1 | $20 | $20 | |
| 32 | Carbide drill 0.9 mm, 10-pack | 1 | $15 | $15 | |
| 33 | Endmill 1.0 mm 2-flute, 5-pack | 1 | $15 | $15 | |
| 34 | Spare ER11 nuts and collets | — | — | $10 | |
| | **Base subtotal** | | | **$1,151** | |

---

## 2. ATC options

### Option A — nut-runner ATC (recommended)

The spindle drives its own collet nut on and off. Each tool is a pre-assembled
collet + nut + bit that sits in a socket in the rack. To pick one up, the machine lowers
the spindle onto the nut, a pin locks the spindle shaft, and the spindle rotates slowly to
thread the nut on. Reverse to drop it.

| Item | Qty | Unit | Total |
|---|---|---|---|
| NEMA 17 (already counted in base) | — | — | — |
| Hex socket + coupling | 1 | $15 | $15 |
| Spindle locking pin + solenoid | 1 | $25 | $25 |
| Tool stations (collet + nut + bit) | 3 | $12 | $36 |
| Rack, printed + hardware | — | — | $20 |
| Air blast nozzle + valve | — | — | $15 |
| **Subtotal** | | | **$111** |
| Contingency for rework | | | $40 |
| **Total** | | | **$151** |

Why it wins: it uses the spindle's existing ER11 interface, so runout is unchanged, and it
adds no precision mechanism. It is a known hobby pattern, not a product, so it carries
moderate risk — budget a week to prove it.

Requires a VFD spindle rather than a BLDC one, because the nut-runner needs controlled
low-speed torque. That is why line 15 is a VFD spindle.

### Option B — ISO20 ATC spindle

| Item | Qty | Unit | Total |
|---|---|---|---|
| ISO20 ATC spindle, 0.8-1.5 kW | 1 | $1,040 | $1,040 |
| VFD | 1 | $150 | $150 |
| Silent compressor, 8 bar, 30 L | 1 | $220 | $220 |
| ISO20-ER11 holders | 4 | $40 | $160 |
| Rack forks, fittings | — | — | $60 |
| **Subtotal** | | | **$1,630** |
| Less base spindle no longer needed | | | −$95 |
| **Total** | | | **$1,535** |

Observed spindle prices ranged $1,040-1,847. This is the proven path — a real drawbar with
real retention force — but it costs more than the rest of the machine combined, needs 220 V
for the VFD, and adds a compressor to the office.

### Option C — manual swap

$0. Three tools, two prompts, ~30 s each. Not autonomous, so it fails the core requirement,
but it is the right way to build v1 while the ATC is still being proven.

---

## 3. Recommendation

**Build v1 with Option C, prove Option A in parallel, ship Option A when it works.**

That sequencing is deliberate. The machine minus the ATC is $1,151 and can make boards —
that validates the toolpath, the platen, the vacuum, and the queue. The ATC is the only
subsystem whose reliability is empirical, so it should not sit on the critical path of
everything else.

Option B only makes sense if the budget ceiling is $3,300+, and even then the compressor
and 220 V are a real cost in an office.

---

## 4. Per-board cost

| Item | Cost |
|---|---|
| FR2 blank, 120 × 120 × 1.6 mm | $0.70 |
| Tooling wear (V-bit, drill, endmill amortized) | $0.50 |
| Machine amortization ($1,302 over 1,000 boards) | $1.30 |
| **Total** | **$2.50** |

At 30 boards/hour and a $2.50 marginal cost, the machine pays back against JLC's per-design
minimum after roughly 500 boards — but the real argument was never cost, it is same-day
turnaround with no minimum order and no sorting.

---

## 5. Buying order

Order in this sequence so nothing sits idle waiting on a slow part:

1. **Platen, gasket, vacuum, pressure switches** — the flattening test is the first thing to
   run and it needs almost nothing else.
2. **Spindle + VFD + collets + tooling** — the isolation test needs only this and a flat plate.
3. **Rails, ballscrews, motors, controller** — the motion platform.
4. **ATC parts** — last, and only after the machine makes a good board with a manual swap.

Spares worth ordering on day one: 0.9 mm drills ×20, V-bits ×20, one spare NEMA 17, one
spare pressure switch. Running out of a $0.30 drill mid-validation is the classic stall.

---

## 6. What is not verified

- Every price. They are listings observed on one day and imports move.
- ISO20 spindle availability at the low end. The observed range is wide and the cheap end
  may be a different spindle class than advertised.
- The nut-runner ATC has not been built. It is a known pattern with published examples, not
  a tested design. Its cost estimate includes a $40 rework allowance for a reason.
- Blank pricing depends on quantity and supplier; $0.70 assumes a few hundred pieces.
