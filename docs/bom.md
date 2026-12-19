# BOM

Line items live in [bom.csv](../bom.csv) — edit that, not this file. This page holds the
scenarios and the reasoning; the CSV holds the prices.

Prices are listings observed 2026-12-15, AliExpress / Amazon / LCSC / JLCPCB. Treat every
number as an estimate and re-check at order time. Expect ±20% on imports.

---

## Summary

| Scenario | Hardware | With 20% |
|---|---|---|
| **Self-contained, automatic tool change** (recommended) | **$1,538** | **$1,845** |
| without the tool changer, prompted swaps | $1,437 | $1,724 |
| with an ISO20 ATC spindle instead | $3,073 | $3,688 |

Machine hardware excludes blanks: 50 × FR2 120 × 120 at $0.70 each, $35.

---

## Tool change options

### Prompted swaps — $0 — fallback

If the changer turns out to be unreliable, one flag in the job runner turns every automatic
change into a prompt. The machine pauses, names the tool, and waits. Nothing else changes:
the same G-code, the same cycle timings. The only thing lost is the unattended stretch.

This was the v1 plan and it remains the safety net. It is worth keeping the software path
working even after the changer is qualified, because it costs nothing and it is the fastest
way to isolate a changer fault from a job fault.

### Nut-runner ATC — $101 — recommended

The spindle drives its own collet nut on and off. Each tool is a pre-assembled
collet + nut + bit sitting in a station in the rack. To pick one up, the machine lowers onto
the nut, a pin locks the spindle shaft, and the spindle turns slowly to thread it on.
Reverse to drop it.

| Item | Cost |
|---|---|
| Nut-driver socket and coupling | $15 |
| Spindle lock pin with solenoid | $25 |
| Tool stations (collet + nut + bit), 3 | $36 |
| Rack with brush rings, printed | $25 |
| **Total** | **$101** |

It uses the spindle's existing ER11 interface, so runout is unchanged and no precision
mechanism is added. It is a known hobby pattern with published builds, not a product, so it
carries real risk. The qualification gate in design §7 decides whether it ships enabled or
dormant.

It needs a VFD spindle rather than a BLDC one, because the nut-runner needs controlled torque
at low speed. That is why the spindle line is a 500 W VFD unit on mains.

### ISO20 ATC spindle — $1,630 — overkill

| Item | Cost |
|---|---|
| ISO20 ATC spindle, 0.8-1.5 kW | $1,040 |
| VFD | $150 |
| Silent compressor, 8 bar, 30 L | $220 |
| ISO20-ER11 holders, 4 | $160 |
| Rack forks and fittings | $60 |

Observed spindle prices ranged $1,040-1,847. This is the proven path — a real drawbar with
real retention force — but it costs more than the rest of the machine combined, needs 220 V
for the VFD, and adds a compressor to the office. Only worth it above a $3,300 ceiling.

---

## Recommendation

**Build v1 with batched tool changes. There is no automatic tool changer.**

The ATC is the least reliable mechanism available and the scheduling problem it solves is
solved just as well by sorting work by tool. If the machine proves itself over a few hundred
boards and overnight runs become a real requirement, add it then — to a machine whose
failure modes are already instrumented.

---

## Per-board cost

| Item | Cost |
|---|---|
| FR2 blank, 120 × 120 × 1.6 mm | $0.70 |
| Tooling wear (V-bit, drill, endmill) | $0.85 |
| **Marginal cost** | **$1.55** |
| Amortization, first year at 2,400 boards | $0.64 |
| **Year one, all in** | **$2.19** |

Against JLC at $2.50 a design, the cash saving is $0.95 a board, so payback is about 1,619
boards, or 628 once staff time counts at $15/hour. At 2,400 boards a year that is eight
months and three months respectively. The real argument
was never cost — it is same-day turnaround with no minimum order and no sorting.

---

## Buying order

Order in this sequence so nothing idles waiting on a slow part:

1. **Platen, gasket, pump, pressure switches** — the flattening test runs first and needs
   almost nothing else.
2. **Spindle, VFD, collets, tooling** — the isolation test needs only this and a flat plate.
3. **Rails, ballscrews, motors, controller board** — the motion platform.
4. **Tool changer parts** — last, and separately, so a delay on them does not block the first cuts.

Spares on day one: 20 × 0.9 mm drills, 20 × V-bits, one spare NEMA 17, one spare pressure
switch. Running out of a $0.30 drill mid-validation is the classic stall.

---

## What is not verified

- Every price. Single-day listings, and imports move.
- ISO20 availability at the low end — the observed range spans different spindle classes.
- The nut-runner ATC has not been built and is not in v1. Known pattern, not a tested design.
- Blank pricing assumes a few hundred pieces.
- Controller board cost assumes a 4-layer 100 × 100 with one-sided assembly; it moves a lot
  with part count and whether you hand-solder the passives.
