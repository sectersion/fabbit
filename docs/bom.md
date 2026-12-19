# BOM

Line items live in [bom.csv](../bom.csv) — edit that, not this file. This page holds the
scenarios and the reasoning; the CSV holds the prices.

Prices are listings observed 2026-12-15, AliExpress / Amazon / LCSC / JLCPCB. Treat every
number as an estimate and re-check at order time. Expect ±20% on imports.

---

## Summary

| Scenario | Hardware | With 20% |
|---|---|---|
| **Self-contained, batch-by-tool, 4-layer** (recommended) | **$1,185** | **$1,421** |
| plus nut-runner ATC (v2, optional) | $1,296 | $1,555 |
| plus ISO20 ATC spindle | $2,700 | $3,240 |

Machine hardware excludes blanks: 50 × FR2 120 × 120 at $0.70 each, $35.

---

## Tool change options

### Batched tool changes — $0 — recommended

Sort the work by tool instead of by board: isolate all thirty blanks, swap, drill all
thirty, swap, cut out all thirty. Three prompted sixty-second swaps per run instead of a
mechanism that has to work five hundred times without a jam. See design §7.

Unattended stretches run 20-45 minutes. Human time per thirty boards is about twelve
minutes: load, unload, and three swaps.

### Nut-runner ATC — $111 — v2, only if overnight runs become a requirement

The spindle drives its own collet nut on and off. Each tool is a pre-assembled
collet + nut + bit sitting in a socket in the rack. To pick one up, the machine lowers the
spindle onto the nut, a pin locks the spindle shaft, and the spindle rotates slowly to
thread the nut on. Reverse to drop it.

| Item | Cost |
|---|---|
| Hex socket and coupling | $15 |
| Spindle lock pin with solenoid | $25 |
| Tool stations (collet + nut + bit), 3 | $36 |
| Rack, printed | $20 |
| Air blast nozzle and valve | $15 |
| **Total** | **$111** |

It uses the spindle's existing ER11 interface, so runout is unchanged and no precision
mechanism is added. It is a known hobby pattern with published builds, not a product, so it
carries real risk — the estimate carries a rework allowance for that reason. Deferred to v2:
on a machine that has to be dependable, the least testable subsystem should not be in the
first build.

It requires a VFD spindle rather than a BLDC one, because the nut-runner needs controlled
low-speed torque. That is why the spindle line is a 500 W VFD unit on mains, not a DC
spindle on the 24 V rail.

### ISO20 ATC spindle — $1,630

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
| Tooling wear (V-bit, drill, endmill amortized) | $0.50 |
| Machine amortization ($1,185 over 1,000 boards) | $1.18 |
| **Total** | **$2.38** |

At 30 boards/hour and $2.38 marginal cost, payback against JLC's per-design minimum is
about 911 boards on cash alone, or 423 if staff time counts at $15/hour — four and a half
months at Hack Club's 2,400 boards a year. The real argument
was never cost — it is same-day turnaround with no minimum order and no sorting.

---

## Buying order

Order in this sequence so nothing idles waiting on a slow part:

1. **Platen, gasket, pump, pressure switches** — the flattening test runs first and needs
   almost nothing else.
2. **Spindle, VFD, collets, tooling** — the isolation test needs only this and a flat plate.
3. **Rails, ballscrews, motors, controller board** — the motion platform.
4. **Nothing ATC-related.** The v1 machine does batched tool changes with a wrench.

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
