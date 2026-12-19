# BOM

Live list. Only parts actually chosen get a row; everything else stays out until it's picked.
Prices are what the listing said on the date noted, before tax and freight.

| # | Part | Spec | Qty | Unit | Ext | Source | Date | Notes |
|---|---|---|---|---|---|---|---|---|
| 1 | Spindle kit | 0.8 kW ER11, 24000 RPM, air cooled, 65 mm, 110 V variant; includes 1.5 kW VFD, 65 mm bracket, ER11 collet set (1-7 mm), aviation plug | 1 | $163.49 | $163.49 | [AliExpress 3256807888040504](https://www.aliexpress.us/item/3256807888040504.html) | 2026-12-19 | 4 × 7002 bearings, max torque 0.32 N·m. Ordered as the 110 V variant. |
| | | | | | **$163.49** | | | |

## Still to buy

| Group | Status |
|---|---|
| Frame, rails, ballscrews, motors | not chosen |
| Controller board, PSUs, wiring | not chosen |
| Enclosure | not chosen |
| Vacuum, extraction | not chosen |
| Platen, bed, handling | not chosen |
| Tool changer parts | not chosen |
| Tooling | not chosen |

## Open notes on the spindle

- **The collet set is 1-7 mm, which does not include 3.175 mm.** Every PCB bit and drill has a
  3.175 mm shank. Needs two AA-grade 3.175 mm ER11 collets bought separately.
- **Max torque is 0.32 N·m.** An ER11 nut wants roughly 5 N·m to be properly tight, so the
  spindle cannot torque its own nut. The tool changer's driver needs a gearbox (1:10 planetary
  on a NEMA 17 gets to about 5 N·m), and whatever holds the nut has to take that torque.
  Two ways out: gear it, or accept a snug nut and check whether it holds runout in practice —
  PCB cutting forces are grams, so it may be fine, but it needs measuring, not assuming.
- VFD is 1.5 kW driving an 0.8 kW motor, which is the right way round.
