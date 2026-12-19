# Fabbit: a PCB fab for Hack Club

A desktop mill that turns a Gerber file and a blank of copper-clad into a finished board in
about ten minutes, with no chemicals. Budget is **$1,845**, and fourteen weeks to a machine
we can trust.

*Oliver Bigbee, for Max Wofford. 19 December 2026.*

---

## Why we are still ordering boards

Blinky events run about six times a year at roughly four hundred boards each. Every board at
every event is a different design, and that is what makes the usual cheap-PCB arithmetic fall
apart.

A quick-turn house prices per design and requires five pieces. Four hundred unique boards is
not one bulk order; it is four hundred orders of five, four of which we throw away. We pay for
two thousand boards to get four hundred, upload four hundred times, wait days for each batch,
and then sort the results into four hundred envelopes.

We already buy the components in bulk. The board is the part that still moves at
minimum-order speed, and it is the last thing standing between a kid and a finished project.

| | |
|---|---|
| Cost per unique design, out of house | **$2.50**, including four boards nobody uses |
| Turnaround | days, per batch, per design |
| On the desk | **10 minutes** per board, start to finish |
| Year one, all in | **$2.19** per board at 2,400 a year |

Fabbit is cheaper, but not by much: about thirty cents a board in the first year, and
ninety-five once the machine is paid off. That is a thin margin on its own, so the useful
argument is the other half. The board is finished the same afternoon, in the building, with no
order to place and nothing to sort.

---

## What the machine is

Three flat stations along one axis: a stack of blanks, a vacuum platen, and a tray for finished
boards. A gantry carries the spindle between them.

An operator loads blanks, starts the job, and comes back later. The machine takes a blank,
cuts the isolation channels around every trace, drills the holes, cuts out the outline, and
drops the board in the tray. Tool changes happen on their own, so a full stack of thirty runs
without anyone standing there.

The material is FR1 or FR2 rather than FR4: paper core, phenolic resin, single-sided. It cuts
easily, does not wear out tooling quickly, and makes an irritant dust rather than glass fiber.
With no etchant, no plating and no soldermask, boards come out as bare copper on a tan
substrate and can be soldered the moment they leave the machine.

The machine runs from one power cord. Extraction, filtration and vacuum are all inside the
enclosure, so there is nothing on the floor next to it.

---

## How it works

![System block diagram](block-diagram.png)

Power, control, actuators, feedback, material handling and the software pipeline. Everything
DC runs from a single 24 V rail; the spindle and the blower run on mains.

The software is the same chain a board house uses. Designs come from KiCad with a Hack Club
template that enforces the machine's design rules. A preflight step reads the Gerbers, rejects
anything the machine cannot make, and says why in a sentence a student can act on. Then CAM
generates the toolpaths, a post-processor groups the work by tool and orders the drill hits,
and the controller runs the queue.

Preflight matters more than it sounds. A student finds out their 0.12 mm gap is too tight
before the machine moves, rather than after the board comes out shorted.

---

## Three decisions worth explaining

### The board is flattened, not measured

The copper is 35 µm thick, so the cutter goes in 0.05 to 0.15 mm to separate one trace from
the next. A warped blank of 0.3 mm makes that window impossible to hit: too shallow and traces
stay shorted, too deep and the tip cuts into the trace beside it.

The usual fix is to probe a grid of points and correct the height in software. We do the
cheaper thing and flatten the material instead. Thirty kilopascals of vacuum on a 100 × 100 mm
board is about 300 N of clamping force, and it takes roughly 6 N to push a 0.3 mm bow out of a
1.6 mm sheet. There is a fiftyfold margin, which means the vacuum pulls the board onto the
plate rather than merely holding it.

Once the board is flat against the plate, the surface being cut is the plate, and the plate
does not change between boards. It gets calibrated once. Each board needs one touch-off to
account for thickness. There is no height map, no correction software, and no probing time in
the cycle.

### Tool changes happen without a person

A job needs three tools: a V-bit to isolate, a drill for the holes, and an endmill for the
outline. The outline is curved often enough that a real endmill is needed, because scoring only
works on straight lines.

The spindle changes its own tools. Each tool is pre-loaded into a collet and nut with the bit
already at the right depth, sitting in a station in the rack. To drop one off, the machine
parks over its station, a pin locks the spindle shaft, and the spindle turns slowly to thread
the nut out. To pick one up, the same thing in reverse.

This needs one extra stepper, a lock pin, a rack and four pieces of hardware, about $101, and
it reuses the collet interface we already have, so runout does not change. A purchased
automatic-tool-change spindle does the same job for about $1,040 and needs a compressor.

The risk with any changer is that it drops a tool or grabs nothing and cuts air. Both are
caught by the touch-off plate: every change ends with a length check, and a mismatch stops the
job rather than continuing. Chips on the nut thread are the other failure, so each station
carries a brush ring that wipes the nut as it seats, and the nuts are spun out over the station
rather than over the work.

If the automatic path turns out to be unreliable in practice, it becomes a prompt instead. The
same G-code pauses and asks for the tool, and the only thing lost is the unattended stretch.
That is a setting in the job runner, not a redesign.

### Ballscrews, not lead screws

Cheap lead screws come with Delrin anti-backlash nuts whose preload is a spring. They work,
then they wear, and the backlash appears as boards that were fine in February and are not in
June. Ballscrews cost about $80 more across three axes and remove a wear item, which is the
right trade for a machine that is supposed to run without attention.

---

## How it stays dependable

Every moving part is a failure we cannot test until it fails. Every sensor is a failure that
announces itself, so the machine carries few mechanisms and enough instrumentation to know
when one is lying.

| Subsystem | What it could hide | What tells us |
|---|---|---|
| Chip extraction | filter clogged, hose off | pressure switch on the shroud line |
| Board hold-down | blank lifted, chip underneath | pressure switch on the platen |
| Blank pick | double-pick, nothing picked | same switch, plus a retry |
| Spindle | broken bit, slipping collet | RPM compared to command |
| Z reference | wrong datum | continuity check before each touch-off |
| Tool change | wrong bit, bit not seated | length check against expected |

Seven inputs, each a switch and a pull-up. Each one turns a scrapped board into a message.

The other half is derating. The machine runs at about half of what it can do: 12,000 RPM
instead of 24,000, 15 mm/s instead of 40, a 0.05 mm cut instead of 0.15. Cycle time barely
moves, because the time goes into tool changes and travel rather than cutting speed, so the
margin is close to free.

Every fault also has a response decided in advance. Some pause the job and wait, some retract
and stop, and some are logged and the board finishes. Treating all three the same is how
machines end up either stopping for nothing or quietly producing scrap.

Validation uses twenty *different* real boards rather than twenty copies. Copies prove the
machine can repeat one toolpath. Different boards prove it survives the variety it will see,
which is the thing that actually matters here. Every pause gets a cause in the log, and an
unexplained pause counts as a failure even when the board comes out good.

---

## What it will do

| Specification | Target |
|---|---|
| Material | FR1 or FR2, single-sided, 1.6 mm |
| Blank size | 120 × 120 mm, stack of 30 |
| Maximum board | 100 × 100 mm, any outline |
| Minimum trace and gap | 0.3 mm |
| Hole sizes | 0.9 mm through-hole |
| Cycle time | ~10 min per 100 × 100 board |
| Human time | 5 min to load, 5 min to unload |
| Unattended run | 30 boards |
| Footprint | ~560 × 420 × 480 mm |

Single-sided is deliberate. Blinky boards are through-hole and one layer, and two-sided boards
would add flip registration and via handling for a requirement nobody has yet. The bed gets
registration pins anyway, so double-sided stays possible without a redesign.

---

## Cost

| Group | Cost |
|---|---|
| Frame, rails, ballscrews, motors | $372 |
| Controller board, PSUs, wiring, enclosure | $577 |
| Spindle, VFD, collets | $115 |
| Automatic tool changer | $101 |
| Vacuum, extraction, filtration, sensors | $183 |
| Platen, bed, material handling | $90 |
| Tooling and spares | $100 |
| **Total hardware** | **$1,538** |
| Contingency, 20% | $307 |
| **Ask** | **$1,845** |

These are list prices from AliExpress, Amazon, LCSC and JLCPCB, collected in December, and
imports move. The line items are in [bom.csv](../bom.csv), a spreadsheet that recalculates when
you edit a quantity.

Per board, the machine costs about $1.55 in cash: a blank at $0.70 and tooling wear at $0.85.
Spread the build over the first year of production at 2,400 boards and that becomes $2.19 a
board.

The controller line is the one worth interrogating, because it is a custom board and not a
part you can price from a listing. Five assembled boards, a second board revision in case the
first is wrong, and a mains side done properly — inlet, contactor, fuses, earthing — come to
$577, and that is with assembly outsourced to JLCPCB rather than soldered by hand.

### Break-even

Out of house, a design costs about $2.50 including the four spare boards. In house the marginal
cost is $1.55, so each board saves about $0.95 once the machine is paid off. That is a smaller
margin than the earlier versions of this document claimed, and it is the number the argument
has to survive.

| Counting | Boards to pay back $1,538 |
|---|---|
| Parts and tooling only | **1,619** |
| Plus staff time at $15/hour, about six minutes saved per design | **628** |

At 2,400 boards a year that is a payback of about eight months on cash alone, or three months
once staff time counts. Year one saves roughly $700 in cash; every year after saves about
$2,300.

The same number settles capacity. Twenty-four hundred boards at three and a half minutes each
is about 140 hours of machine time a year, under three hours a week. One machine is enough. The
load is uneven, though: an event is around 23 hours of cutting, so the machine has to survive
two or three days of running rather than a steady weekly trickle.

---

## Plan

| Weeks | Phase | What it produces |
|---|---|---|
| 1–2 | Feasibility | A bench rig with a spindle and a flat plate. Prove 0.3 mm isolation on FR2 and find the usable depth window. |
| 3–5 | Motion platform | Frame, rails, ballscrews. Measure backlash and repeatability against the 0.05 mm budget. |
| 4–7 | Dependability pass | Wire every sensor in the fault table and test each one against a forced fault. Fifty tool-change cycles, runout measured at the tip of every holder. Derate the machine to half its capability. |
| 6–10 | Software and dust | Gerber to G-code to board, in one command. Extraction, filtration, and the airflow interlock that pauses a job. |
| 9–11 | Integration | First complete board, then five in a row without intervention. |
| 12–14 | Validation | Twenty different real boards, a build guide, and a per-board cost we measured rather than estimated. |

The checkpoint is at week four: a real 0.3 mm board cut on a bench rig, with the spindle picking
up its second tool. That demonstrates the idea better than a half-built machine, and it is a
clean place to stop if the answer turns out to be no.

---

## Risks

| Risk | What we do about it |
|---|---|
| The tool changer drops a tool or grabs nothing | Touch-off length check after every change, brush rings on the nuts, and a one-flag fallback to prompted changes. |
| Something fails quietly and ruins a board | Each subsystem that can fail silently gets a switch: extraction, hold-down, pick, spindle speed, tool length, Z contact. |
| Reliability that only holds for one design | Validation on twenty different boards, with every pause explained. An unexplained pause counts as a failure. |
| Real boards tighter than the machine can cut | Measure the archive first. The design rules come from the boards Hack Club actually makes, enforced by the template and checked before cutting. |
| Blanks warp more than expected | The vacuum has a fiftyfold margin on flattening force. If measurement disagrees, a coarse height map costs thirty seconds of cycle time to add. |
| Dust in a room full of people | Extraction at the cut, a washable prefilter and HEPA inside the enclosure, sealed electronics, and a job that stops when airflow does. |

---

## The ask

**$1,845** for parts and tooling, bench space with a normal outlet, and fourteen weeks of
part-time work with a checkpoint at week four.

The machine is built with a 3D printer, a drill press and hand tools. There are no machined
parts and nothing that needs a workshop we do not have.

---

## What is still unknown

Three things I would rather name than paper over.

- **The design rules are a guess until we measure them.** Before committing to 0.3 mm, I want
  to run the Gerbers from past blinky events through a script and get the real distribution of
  gaps, trace widths and hole sizes. It is an afternoon's work, and it turns the specification
  from a judgement call into data.
- **Board size distribution.** It sets the travel and the stack depth. Everything here assumes
  a 100 × 100 mm maximum, which may be generous.
- **Nothing has been built yet.** Every figure in this document comes from datasheets and
  published specifications. The week-four checkpoint exists to replace estimates with
  measurements before the rest of the budget is spent.

The rest is written down in the repository with the reasoning attached.
