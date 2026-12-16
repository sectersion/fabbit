# BOM

Line items live in [bom.csv](../bom.csv) — edit that, not this file. This page holds the
scenarios and the reasoning; the CSV holds the prices.

Prices are listings observed 2026-12-15, AliExpress / Amazon / LCSC / JLCPCB. Treat every
number as an estimate and re-check at order time. Expect ±20% on imports.

---

## Summary

| Scenario | Hardware | With 20% |
|---|---|---|
| **Manual swap** (build this first) | $1,221 | $1,465 |
| **Nut-runner ATC** (target) | **$1,346** | **$1,615** |
| ISO20 ATC spindle | $2,766 | $3,319 |

Machine hardware excludes blanks: 50 × FR2 120 × 120 at $0.70 each, $35.

---

## The three ATC options

### Manual swap — $0

Three tools, two prompts, ~30 s each. Not autonomous, so it fails the core requirement, but
it is the right way to build v1 because it validates the platen, the vacuum, the toolpath,
and the queue while the ATC is still on the bench.

### Nut-runner ATC — $111 — **recommended**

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

Why it wins: it uses the spindle's existing ER11 interface, so runout is unchanged and no
precision mechanism is added. It is a known hobby pattern with published builds, not a
product, so it carries real risk — the estimate carries a rework allowance for that reason.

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

**Build v1 with the manual swap, prove the nut-runner in parallel, ship it when it works.**

The machine minus the ATC is $1,221 and can already make boards. The ATC is the only
subsystem whose reliability is empirical, so it should not sit on the critical path of
everything else.

---

## Per-board cost

| Item | Cost |
|---|---|
| FR2 blank, 120 × 120 × 1.6 mm | $0.70 |
| Tooling wear (V-bit, drill, endmill amortized) | $0.50 |
| Machine amortization ($1,346 over 1,000 boards) | $1.35 |
| **Total** | **$2.55** |

At 30 boards/hour and $2.55 marginal cost, payback against JLC's per-design minimum is
roughly 500 boards. The real argument was never cost — it is same-day turnaround with no
minimum order and no sorting.

---

## Buying order

Order in this sequence so nothing idles waiting on a slow part:

1. **Platen, gasket, vacuum, pressure switches** — the flattening test runs first and needs
   almost nothing else.
2. **Spindle, VFD, collets, tooling** — the isolation test needs only this and a flat plate.
3. **Rails, ballscrews, motors, controller board** — the motion platform.
4. **ATC parts** — last, and only after the machine makes a good board with a manual swap.

Spares on day one: 20 × 0.9 mm drills, 20 × V-bits, one spare NEMA 17, one spare pressure
switch. Running out of a $0.30 drill mid-validation is the classic stall.

---

## What is not verified

- Every price. Single-day listings, and imports move.
- ISO20 availability at the low end — the observed range spans different spindle classes.
- The nut-runner ATC has not been built. Known pattern, not a tested design.
- Blank pricing assumes a few hundred pieces.
- Controller board cost assumes a 4-layer 100 × 100 with one-sided assembly; it moves a lot
  with part count and whether you hand-solder the passives.
