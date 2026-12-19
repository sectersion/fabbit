# fabbit

A desktop PCB fab. Drop a blank in the hopper, get a finished bare-copper board out the
other side. No etchant, no plating, no soldermask, no minimum order.

**Status: design phase.** No hardware exists yet. Everything here is the design.

---

## What it does

You give it a Gerber and a 120 × 120 mm blank of single-sided FR2. It mills the isolation
channels, drills the holes, cuts the outline, and drops the board in a tray. Ten minutes
later you have a board you can solder.

It exists because a Hack Club blinky board is a unique design every time, and JLC charges
per design with a five-piece minimum. There is no bulk discount path for two hundred
different boards — but there is a machine that makes each one in twenty minutes.

---

## Spec

| | |
|---|---|
| Material | FR2, single-sided, 1.6 mm |
| Blank | 120 × 120 mm, hopper holds 30 |
| Max board | 100 × 100 mm, arbitrary outline |
| Min trace / gap | 0.3 mm target; 0.15 mm machine capability, pending corpus measurement |
| Holes | 0.9 mm THT |
| Tools | 0.2 mm V-bit, 0.9 mm drill, 1.0 mm endmill |
| Spindle | 500 W ER11, 120 V VFD, 12 k RPM |
| Envelope | 400 × 140 × 80 mm |
| Accuracy | ±0.05 mm XY, ~0.03 mm Z residual |
| Cycle | ~10 min per 100 × 100 board, ~4 min per 50 × 50 |
| Human time | 5 min to load, 5 min to unload, regardless of batch size |
| Hardware cost | $1,346, or $1,615 with contingency |
| Board cost | ~$2.55 marginal |

---

## Design at a glance

![System block diagram](docs/block-diagram.png)

Three coplanar stations in a row — hopper, work platen, output tray — so one Z reference
serves the whole bed.

A moving gantry bridges two 400 mm rails; the spindle carriage runs on the short Y beam.
1204 ballscrews on all three axes, because Delrin anti-backlash nuts are a wear item and
wear is disqualifying for an unattended machine.

The work platen is a vacuum plate. That is the load-bearing idea in the whole design: a
30 kPa vacuum pulls ~300 N onto a 100 × 100 board, and flattening a 0.3 mm warp in 1.6 mm
phenolic takes about 6 N. The vacuum does not just hold the board, it conforms it to a flat
plate — so the reference surface becomes the plate, which does not change between boards.
One touch-off per board handles thickness tolerance. No probe mesh, no height-correction
software, no probing time.

Tools change without a person. The spindle threads its own collet nut off and on while a pin
locks the shaft, so a stack of thirty blanks runs unattended. If the changer fails its
qualification gate it becomes a prompt instead, with no redesign.

The controller is a custom board — RP2040 for motion, W5500 for wired Ethernet — running
grblHAL. Standalone, no OS, no cloud.

The machine is self-contained: one power cord and nothing beside it on the bench. Extraction,
filtration and vacuum live inside the enclosure, so there is no shop vac on the floor, no
compressed-air line and no duct to a window.

---

## Docs

| File | What it is |
|---|---|
| [`docs/constraints.md`](docs/constraints.md) | The requirement space, before any part was chosen. Also the six places where the constraints fight each other. |
| [`docs/design.md`](docs/design.md) | The machine: envelope, motion, Z reference, material handling, tooling, electronics, software, performance model. |
| [`docs/reliability.md`](docs/reliability.md) | How "dependable" gets built: fault classes, instrumentation, derating, consumables, and the validation definition. |
| [`docs/audit.md`](docs/audit.md) | What can come out, ranked. The cuts already made, and the one subsystem that only exists for autonomy. |
| [`docs/bom.md`](docs/bom.md) | Every part, priced, with a column saying whether each number was seen on a product page or estimated. |
| [`bom.csv`](bom.csv) | Editable line items. `Total USD` is a formula, so change a qty and the total follows. |
| [`docs/proposal.md`](docs/proposal.md) | The proposal: problem, design, dependability, cost, break-even, plan, risks, and what is still unknown. |
| [`docs/block-diagram.svg`](docs/block-diagram.svg) | The whole system on one page: mains, 24 V, control board, actuators, feedback, material handling, software pipeline. |

---

## Key decisions

| Decision | Why | Where |
|---|---|---|
| Vacuum platen over probe mesh | 50× force margin means the vacuum flattens the warp, so the reference is the platen rather than the board. Deletes a software subsystem and 77 s of probing per board. | design §3 |
| Ballscrews, not T8 | Anti-backlash nuts wear; wear disqualifies an unattended machine. | design §2 |
| Nut-runner tool change | The spindle drives its own collet nut on and off: no drawbar, no compressor, runout unchanged. | design §7 |
| RP2040 + W5500, not CH32V203 | grblHAL has no CH32V203 port; that part would mean writing the motion controller from scratch. | design §8 |
| Wired Ethernet, not WiFi | A machine that pauses because an access point roamed has scrapped a board. | design §8 |
| 0.9 mm as the only hole size | Single-sided boards have no vias, so small holes buy nothing and one size collapses the drill set. | design §6 |
| Three coplanar stations | One Z reference for the whole bed instead of three. | design §1 |

---

## Where to start

The design order is forced by dependencies: the tool interface sets the Z carriage, which
sets the gantry, which sets the frame.

1. **Write the I/O list.** Every input and output the controller touches — motors, sensors,
   solenoids, spindle, Ethernet. One table. It is the contract between the mechanical and
   electrical designs, and it is cheap to change now and expensive later.
2. **Decide the tool interface.** Nut-runner, ISO20, or manual. It sets spindle length, Z
   travel, gantry height, and the rack position.
3. **CAD the bed assembly** — platen, gasket channel, hopper, tray, and the vacuum plenum.
   Everything above it is measured from this.
4. **CAD the Z carriage and gantry**, with a tool in the spindle and the spindle at its
   lowest, checking for collisions at every station.
5. **Draw the schematic** from the I/O list.
6. **Write the KiCad template** the machine's boards will be designed in — design rules,
   drill table, outline rules. Independent of everything else, so it can happen any time.

The two artifacts worth producing before anything else are the I/O list and the bed CAD.
Everything else is downstream of them.

---

## Open questions

- **Board size distribution.** Sets Y travel and whether a 30-blank hopper is the right
  capacity.
- **Design rules.** Min gap and min trace should come from measuring the archive of past
  blinky boards, not from a guess.
- **Budget ceiling.** $1,500 keeps the nut-runner; $3,300 opens the ISO20 spindle.
- **ATC bench test.** The nut-runner is a known hobby pattern, not a tested design, and its
  reliability is empirical. It is the one thing that cannot be decided on paper.
