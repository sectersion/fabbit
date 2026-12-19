# Constraints

Abstract constraint set for the desktop PCB fab. No parts, no architecture yet — this
file exists to pin the requirement space before any design decision gets made, and to
name where the constraints fight each other.

Scope: unique, single-sided, ≤100 × 100 mm, arbitrary-outline boards on FR1/FR2, same
component set, ~10 min per board, low-skill operation. Club tool primary, event demo
secondary.

---

## Hard constraints

| # | Constraint | Consequence |
|---|---|---|
| C1 | Board outline is arbitrary; the **blank** is rectangular | Fixturing registers the blank, not the board. Corner stops work. The crazy shape is a toolpath problem only — it does not complicate registration. |
| C2 | Z error at the copper surface must be < ±0.03 mm, while the material warps by up to ~0.3 mm | The dominant error source is the material, not the machine. Something must reference the surface: probe map, floating head, or both. |
| C3 | Isolation depth window is ~0.05-0.15 mm | There is no tolerance to spare. A 0.1 mm warp is a 100% depth error. |
| C4 | The part frees itself as the outline closes | Outline must leave 3-4 tabs (0.3-0.5 mm) or the board shifts on the final pass. Tabs get snapped by hand — a design rule, not an operator step. |
| C5 | Outline is curved, so V-scoring does not work | An endmill is mandatory. That is a third tool, and it reopens the tool-change question. |
| C6 | FR1/FR2 dust is a respiratory irritant and copper dust is conductive | Extraction at the cut, sealed electronics bay, filtered exhaust. Non-negotiable for a tool in a club room. |
| C7 | Chips under the board are height error | Extraction must pull chips *away* from the work, not under it. Conflicts with vacuum hold-down (see T3). |
| C8 | No chemistry: no etchant, no plating, no mask, no tinning | Bare copper only. Boards oxidize; acceptable if assembled within days. |
| C9 | Same component set on every board | Hole sizes are fixed and few. This is what makes a single drill size, or even a single endmill doing both jobs, viable. |
| C10 | Buildable with a 3D printer, drill press, and hand tools | No machined-from-billet parts. Precision must be *bought* (rails, screws) or *corrected in software*. This is the constraint that rules out a lot of clever designs. |
| C11 | Offline, deterministic control | No OS, no updates, no cloud, no event wifi dependency. Standalone controller with a local job queue. |
| C15 | **Self-contained: one power cord, nothing beside it** | No shop vac on the floor, no compressed-air line, no exhaust duct to a window. Extraction, filtration, and vacuum all live inside the enclosure. |
| C12 | Operator is a **trained adult** (HQ staff or a gap-year at an event) | No CAM dialogs, no zeroing, no judgment. Gerber in, press go. |
| C13 | **Set once, run autonomously** — ~5 min to load, ~5 min to unload, machine runs unattended in between | Human time is the constraint, not runtime. Breakage detection and fault handling are mandatory, not optional. |
| C14 | Autonomous run length is set by **how many blanks are resident** | The blank supply, not the tool changer, is what limits an unattended run. Drives bed size, fixturing, or a feeder. |

## Soft constraints

| # | Constraint | Consequence |
|---|---|---|
| S1 | ~10 min of *human* time per session, not per board | Runtime per board is nearly free. This inverts the usual optimization: be slow and conservative, never need a human. |
| S2 | **Movable, not portable** — two people, a car, a standard door | Office reliability beats portability. Mass is damping, so a heavy frame is an asset, not a cost. Event mode is a bonus. |
| S3 | BOM ~$1,000-1,500, consumables ~$1-2/board | Sets the ceiling on bought precision. |
| S4 | Reliability: N consecutive boards, N to be chosen | Needs a number and a failure definition before it means anything. |

## Procurement constraints that are really machine constraints

These are cheap and routinely missed, and they remove more error than most hardware:

- **FR2 over FR1.** Same paper-phenolic family, better resin: lower water absorption
  (which is what makes paper laminate warp), slightly better peel strength (pad lift) and
  mechanical strength (thin necks). The price difference is pennies. If only FR1 is
  available from a reliable supplier, take FR1 and test warp — consistency beats grade.
- **One material spec.** 1.6 mm, single supplier, one batch at a time. Batch-to-batch
  warp variance is a reliability variable nobody measures and it will bite at board 300.
- **Coplanar work surfaces.** Hopper top, work platen, and output tray at the same Z.
  One height reference for the whole bed, not three.
- **One blank size.** A standard blank (e.g. 120 × 120) for every job, even a 40 × 60
  board. Wasteful, but it makes the fixture trivial and the zeroing per-fixture instead
  of per-board. Cut-to-size blanks reintroduce per-board registration.
- **Store flat, in a stack, under weight.** Phenolic takes a set. This is free.
- **Outline design rules.** A crazy shape can have a 1 mm neck that snaps during cutting.
  Minimum board feature width is a design rule, not just a milling detail.

---

## Material handling

The machine should load its own blanks. The instinct is right — it attacks the real
bottleneck (blank capacity, C14) — but the mechanism matters more than the idea.

**A stack solves capacity in a tiny footprint.** Thirty 1.6 mm blanks in a 120 × 120 stack
is 48 mm tall. That collapses the "600 × 720 mm bed" problem into three coplanar stations
about 400 × 160 mm total:

```
+---------------+----------------+--------------+
|  INPUT        |  WORK FIXTURE  |  OUTPUT      |
|  spring-      |  vacuum platen |  tray        |
|  loaded stack |  (flattens     |  (finished   |
|  30 blanks    |   warp)        |   boards)    |
+---------------+----------------+--------------+
```

**Registration barely matters.** The board is cut *out of* the blank, so a ±1 mm placement
error only shifts where the board lands on the blank. That means the pick head can be a
cheap, sloppy mechanism riding on a precise gantry — a bellows cup lowered by the machine's
40 mm bellows cup, not a fourth axis.

**Mount the pick head on its own short Z, not as a rack tool.** A fixed head beside the
spindle with an independent 40 mm stroke avoids the fluid coupling a rack-mounted vacuum
tool would need, avoids the collision problem, and keeps the hose stationary. Put the
input stack on a spring platform so the top blank is always at the same height as the
stack depletes.

**The vacuum does double duty, and that's the bigger win.** A vacuum platen flattens a
warped blank — roughly 300 N over a 100 × 100 board at -30 kPa. If the material is
flattened mechanically, the height map drops from 8 × 8 to 5 × 5 or a single touch-off,
which is 12 minutes of probing across 30 boards instead of 39. The handling mechanism
pays for itself in probing time before it pays for itself in labor.

### Vacuum, three ways

"Vacuum" is three different tools here, and they want different pressure and flow:

| Circuit | Pressure | Flow | Job |
|---|---|---|---|
| Platen (under the board) | high vacuum, ~30 kPa | low | hold down **and flatten** |
| Shroud (around the spindle) | low vacuum, ~5-10 kPa | high, 20-50 CFM | carry chips and dust away |
| Pick cup (on the gantry) | ~30 kPa | very low | lift one blank |

One pump plus valves can serve all three, but each needs its own pressure switch,
because each switch answers a different question: *is a board present and seated?*
*is the filter clogged?* *did the pick succeed?*

**The platen is the important one.** A 1.6 mm phenolic sheet with a 0.3 mm bow needs about
6 N at the center to flatten. A 30 kPa vacuum on a 100 × 100 board applies ~300 N. That is
a 50× margin, which means the vacuum does not merely hold the board, it conforms it to the
platen.

That changes what the height map is for. If the board is conformed to a flat platen, the
reference surface is the *platen*, not the board — so it is calibrated once at setup
instead of measured per board. The only per-board unknown left is material thickness
(FR2 tolerance is roughly ±0.16 mm), and one touch-off on the copper handles that in about
two seconds. **A 64-point mesh per board becomes one point per board**, which is the
difference between 39 minutes of probing and one minute across a 30-board run.

Buy the platen flat rather than machining it (C10): a ground aluminum tooling plate is
flat to about 0.05 mm and costs $30-50; a granite plate is flat to 0.01 mm. Drill or
source a 1 mm hole grid at ~10 mm pitch so the vacuum distributes, and put a soft foam
perimeter gasket in a channel to seal against a warped edge.

### Risks this adds

| Risk | Mitigation |
|---|---|
| **Double-pick** — phenolic sheets stick together | Vacuum sensor on the cup, retry logic, air-blast separation at the stack edge |
| Chips under a placed blank | Air blast across the platen between boards; filter on the platen vacuum |
| Stack depletion not sensed | Height sensor or a counted-remaining model, checked against job queue |
| Collision between pick head and ATC rack | Rack outside the work envelope; pick head at the far X limit when the ATC runs |
| Finished board damaged on the way to the tray | Pick from the copper face after the shroud airflow clears burrs; drop height < 5 mm |

### Sequencing

Build a **6-position fixture** first. It is trivial — six pockets, one platen, no picker —
and it validates the toolpath, the vacuum flattening, and the job queue with six boards
per human touch. The hopper is v2, and it is only worth building once the machine makes
good boards. Six blanks loaded in two minutes already gets most of the autonomy benefit
for none of the mechanism risk.

The product framing that falls out of this: **it is a printer, not a mill.** Blanks in the
hopper, boards in the tray, one button.

---

## Where the constraints fight

**T1 — Precision vs. build capability (C2, C3, C10).** You cannot machine a precision Z
stage with a drill press. So either you buy precision (linear rails, ballscrews, a rigid
frame) or you stop needing it (a floating head that references the surface mechanically).
This is the central tension of the whole project, and it is not obvious which side wins.

**T2 — Autonomy vs. mechanism count (C13, C5).** An ATC is the most failure-prone
mechanism in the machine, and autonomy makes it mandatory. That is the deal: you accept
the least reliable subsystem in exchange for never needing a human. The mitigation is not
to avoid the ATC but to instrument it — tool-present sensing, touch-off after every
change, continuity check, and a retry path.

**T3 — Extraction vs. flatness (C6, C7, C2).** Airflow at the cut lifts warped material
and vibrates the workpiece; a shroud that seals to the board fights the height reference.
Chip extraction and surface reference want opposite things at the same point in space.

**T4 — Portability vs. damping (S2, C2).** Mass is damping. A machine light enough to
carry is more likely to chatter, and chatter is a Z error.

**T5 — Resolution vs. cost (C3, S3).** The cheapest path to finer features is design rules
that forbid them. The most expensive is hardware.

**T6 — Reliability vs. hobby parts (S4, C10).** Hobby parts have variance you cannot
inspect out. The mitigation is derating and sensors, not better parts.

---

## Open variables

The degrees of freedom that survive the constraints. Everything else is decided.

| # | Variable | Options | Notes |
|---|---|---|---|
| V1 | **Z reference** | probe map / floating head / both | Dominates every other choice. Everything downstream depends on it. |
| V2 | **Kinematics** | fixed bed + gantry XY / moving bed in Y | Fixed bed keeps the vacuum and the board still; moving bed is cheaper and stiffer per dollar. |
| V3 | **Tool set** | 3 tools + ATC (V-bit, 0.9 mm drill, 1.0 mm endmill) / 2 tools + ATC (endmill plunge-drills) | C13 makes the ATC mandatory; C9 makes 2 tools possible if slot count matters. |
| V4 | **Controller** | FluidNC (ESP32) / grblHAL (RP2040, STM32) / custom | C11 rules out host-based control. |
| V5 | **Hold-down** | vacuum / tape / clamps / hybrid | Interacts with T3. |
| V6 | **Outline strategy** | tabs / tape / sacrificial carrier | C4 forces one of them. |
| V7 | **Design rules** | unknown until the corpus is measured | Blocked. Everything in C2/C3 is guesswork until this lands. |
| V8 | **Interface** | Gerber→G-code CLI / upload-and-quote tool / both | The quote tool is a subset of the pipeline and can be built before any hardware exists. |

## The one decision that gates the rest

**V1, the Z reference.** If a floating head with a mechanical depth stop holds ±0.02 mm
across a warped blank, then C2/C3 collapse, the probe map and its software disappear, the
probe-continuity problem disappears, and the machine gets dramatically simpler. If it
doesn't, the probe map is mandatory and everything downstream inherits its complexity.

That is a two-day experiment on a single-axis rig, and it should happen before any frame
gets built.
