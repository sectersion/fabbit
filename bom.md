# BOM

Live list. Only parts actually chosen get a row. Prices are what the listing said on the date
noted, before tax and freight.

| # | Part | Spec | Qty | Unit | Ext | Source | Date | Notes |
|---|---|---|---|---|---|---|---|---|
| 1 | Spindle kit | 0.8 kW ER11, 24000 RPM, air cooled, body Ø65 × 223 mm, 110 V variant; includes 1.5 kW VFD, 65 mm clamp, 9 × ER11 collets (Φ1-Φ7 + Φ4, Φ6), aviation plug | 1 | $163.49 | $163.49 | [AliExpress 3256807888040504](https://www.aliexpress.us/item/3256807888040504.html) | 2026-12-19 | 4 × 7002 bearings, max torque 0.32 N·m, 3.0 A, 400 Hz |
| 2 | Linear rail | MGN15H, 150 mm, with carriage | 1 | $12.36 | $12.36 | [AliExpress 2252799821165718](https://www.aliexpress.us/item/2252799821165718.html) | 2026-12-19 | Z axis. 16 mm block height, 32 mm wide, 43.4 mm long, 21.56 N·m allowable moment |
| 3 | Ballscrew kit | SFU1204, C7 rolled, **200 mm**, BK10 + BF10 + DCG12H nut housing + coupler | 1 | $21.74 | $21.74 | [AliExpress 2251832853926580](https://www.aliexpress.us/item/2251832853926580.html) | 2026-12-19 | Z axis. 4 mm lead. Coupler supplied is 6.35 × 8 mm, which needs a 1/4" motor shaft or a replacement |
| 4 | Stepper | NEMA 17 **42HS40**, 2 A, 0.42-0.48 N·m, 5 mm shaft, 40 mm body, 1 m cable | 4 | $14.14 | $56.56 | AliExpress | 2026-12-19 | X, Y, Z and the nut runner. 5 mm shaft: the kit coupler is 6.35 mm, so a 5 × 8 coupler is needed |
| 5 | Coupler | Jaw spider coupler, D25 × L35, **5 × 8 mm** | 3 | $4.75 | $14.25 | [AliExpress 3256805844884811](https://www.aliexpress.us/item/3256805844884811.html) | 2026-12-19 | One per axis. Replaces the 6.35 × 8 in the ballscrew kit |
| 6 | Collet | ER11-1/8 (3.175 mm), imperial, accuracy 0.005 mm | 2 | $9.85 | $19.70 | [AliExpress 3256811372675418](https://www.aliexpress.us/item/3256811372675418.html) | 2026-12-19 | One in use, one spare. Tighter than the spindle, so it will not be the error source |
| 7 | Z axis plates | 6061, 6 mm — fixed plate (rail, BK10, BF10, motor) and moving plate (block, nut housing, clamp) | 1 | $35.00 | $35.00 | SendCutSend | 2026-12-19 | estimate for two plates with holes, cut from DXF; confirm at order |
| | | | | | **$323.10** | | | |

## Still to buy

| Group | Status |
|---|---|
| Frame, rails, ballscrews, motors | needs the layout drawing first |
| Controller board, PSUs, wiring | not chosen |
| Enclosure | not chosen |
| Vacuum, extraction | not chosen |
| Platen, bed, handling | not chosen |
| Tool changer parts | not chosen |
| Tooling | not chosen |

---

## Fixed dimensions

Read off the manufacturer drawings. Everything upstream of the spindle is now measurable rather
than guessed.

| Feature | Dimension | Constrains |
|---|---|---|
| Body | Ø65 × 223 mm overall | Z carriage plate width, gantry clearance above |
| Body length behind clamp | 153 mm | how far the rear plug overhangs the carriage |
| Rear plug | Ø48, aviation connector | cable exit radius, cable chain position |
| Front flange | Ø48, 4 × mounting holes | second mount option, rigid if bolted to the plate |
| Shoulder | Ø50.5 | clearance above the clamp |
| Nose | Ø23, 23 mm proud of the flange | clearance for the tool changer approach |
| Collet nut | **SW12**, max 17.5 mm long | socket size for the nut driver |
| Clamp block | 102 × 80 × 62 mm, Ø65 bore, 2.5 mm slot, 4 bolts | bolts to the Z carriage, sets spindle axis height |
| Mass | ~2.3 kg | Z motor load, gantry deflection |

Two of these need checking against the physical part when it lands, because the drawing is
ambiguous:

- **Is 62 mm the block height, or the distance from the base to the bore centreline?** It moves
  the spindle axis by about 30 mm, which is the difference between a Z carriage that fits and one
  that doesn't.
- **SW12 at the nut.** Standard ER11 nuts are 17 mm across flats; this one is drawn at 12. If the
  nut really is 12 mm, the socket is smaller and easier to make, but replacement nuts and any
  aftermarket quick-nut will not fit.

## What those dimensions already tell us

- **The nut is 23 mm below the mounting face.** The tool changer's socket has to reach down past
  a Ø48 flange and a Ø50.5 shoulder to get it. Either the socket is a deep cup with an inside
  diameter over 51 mm, or the changer grips from the side rather than the top.
- **The motor is 153 mm behind the clamp.** On a 400 mm bed with 80 mm of Z travel, that tail
  overhangs the frame unless the carriage is set back. Worth drawing before buying rails.
- **The spindle is only 2.3 kg**, which is light enough that a single MGN12 on Z is defensible if
  the moments are checked, and a MGN15 is safe.
- **The motor label reads 220 V.** That's correct and expected: the spindle is a 3-phase motor,
  and a 110 V-input VFD's job is to produce 220 V three-phase. The "110 V" in the listing
  description refers to the inverter's input.

## Two parts this purchase already forces

| Part | Requirement | Why |
|---|---|---|
| ER11 collet, 3.175 mm, AA grade | 2 off | the set is metric only; every PCB bit is 1/8" |
| Nut socket | 12 mm A/F, ≥ 25 mm deep reach | reaches the nut past the Ø50.5 shoulder |

## Open notes

- **Max torque is 0.32 N·m.** An ER11 nut wants roughly 5 N·m. The spindle cannot torque its own
  nut, so the nut driver needs a gearbox or the nut stays merely snug. Measure what snug does to
  runout before choosing.
- The 9-collet set is Φ1-Φ7 plus duplicates of Φ4 and Φ6. Nothing in it fits a 3.175 mm shank.
