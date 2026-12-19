# Audit: what can come out

An honest pass over the design looking for things to delete. The target is not a cheaper
machine, it is a machine with fewer ways to fail. Every subsystem listed here is one that
exists, costs money, and can break.

Current state: **seven subsystems, seven sensors, forty-odd line items, $1,185 hardware.**

---

## What the machine is actually made of

| # | Subsystem | Parts | Failure modes it introduces |
|---|---|---|---|
| 1 | Frame and gantry | extrusion, 4 rails, 3 ballscrews, 3 steppers | backlash, deflection, lost steps |
| 2 | Spindle | 500 W ER11, VFD | runout, bearing wear, RPM sag |
| 3 | Z reference | platen, gasket, plenum | vacuum leak, chip under blank |
| 4 | Extraction | shroud, filter, blower, ducting | clogged filter, hose off, airflow lifting the work |
| 5 | Vacuum | pump, valve, accumulator | pump wear, valve stuck, board lifted mid-cut |
| 6 | Material handling | hopper, pick arm, cup, tray | double-pick, no-pick, dropped board |
| 7 | Electronics | board, sensors, valves, PSU | sensor drift, driver fault, firmware |
| 8 | Software | KiCad, CAM, post, queue | wrong toolpath, wrong tool, wrong offset |

Subsystems 1, 2, 3, 7 and 8 are irreducible — you cannot make a PCB without motion, a
spindle, a Z reference, control, and toolpaths. Everything worth cutting is in 4, 5 and 6.

---

## Cuts worth making

### 1. The cyclone — cut

A cyclone separator exists to keep chips out of the filter so the filter lasts. On a board
house with a 5 hp extractor and cubic metres of swarf per hour, that matters. Here the dust
per board is **grams** — a 0.05 mm deep cut and sixty holes. A washable foam prefilter does
the same job in one part instead of three (cyclone, two hose joints, a chamber seal).

Saves $24 and three sealed joints that were each a potential leak.

### 2. Four-layer controller — considered, and kept

A 2-layer board would route comfortably with three axes, one valve and seven sensors, and it
would be cheaper, faster to order, and easier to rework. It was cut, then put back.

The fourth layer buys two things: a clean Ethernet pair kept away from the stepper drivers,
and room for the v2 tool changer without respinning the board. Twenty dollars, against a
mystery fault on a 24 kHz PWM line that takes a week to find — that is a bad trade twice
over.

### 3. The tool-present sensor — cut

There is already a touch-off plate, and every tool change ends with a length check against
the expected value. A sensor that answers "is there a tool in the spindle" is answering a
question the length check already answers, and answering it less well — it cannot tell you
the tool is *loose*, only that something is there.

Redundant instrumentation is worse than none: it is another input that can drift and
another alarm that can be wrong.

### 4. The third pressure switch — cut

Three switches for platen, shroud and pick cup was one per vacuum circuit. But the platen
and the pick cup share a pump and are never both active in the same phase of the job, so
one switch on the pump line plus the existing sequence covers both. Two switches: one for
"air is moving", one for "something is being held".

### 5. The quote tool — merge into preflight

The instant-quote idea was a separate deliverable. It is the same parser as preflight with
a different output, so it becomes one program with two entry points.

---

## The big one: does the machine need to handle blanks?

This is the only cut that changes the product rather than the parts list, so it gets its
own section.

**What the picker, hopper and tray cost:** about $25, two sensors, and — more importantly —
the three failure modes that are hardest to diagnose, because they all look like "the board
came out wrong": double-pick (two blanks stuck together, so the mill cuts at twice the
depth), no-pick (the machine mills air or crashes into the platen), and a chip caught under
a placed blank (a local Z error no height map can fix).

**What they buy:** 30 blanks loaded at once, so the operator hands are needed once per 30
boards rather than once per batch.

**The tension nobody noticed:** the batching decision (design §7) already puts a person at
the machine three times per thirty boards for tool changes. If someone is already there,
loading blanks costs them ten seconds.

So the question is not "automatic or manual" but "do you want 30-up autonomy, or do you
want six-up simplicity". Both are coherent:

| | Keep the picker | Delete the picker |
|---|---|---|
| Boards per human touch | 30 | 6 |
| Human time per board | ~20 s | ~40 s |
| Sensors | 8 | 6 |
| Failure modes | +3, all hard to diagnose | — |
| Cost | $1,185 | $1,160 |

**Recommendation: keep it, for now.** It is $25 and it is the difference between a machine
that runs for an hour unattended and a machine that needs someone every ten minutes. But if
the first machine proves hard to make reliable, this is the first subsystem to delete —
before anything else, and without regret.

---

## Break-even: how many boards justify the machine

The question a sponsor will actually ask. Cash only, then cash plus staff time.

Out of house, one unique design costs about **$2.50**, of which four boards are wasted on the
five-piece minimum. In house, marginal cost is **$1.20** — blank and tooling wear. So every
board made instead of ordered saves about **$1.30**.

| Counting | Boards to pay back $1,185 |
|---|---|
| Parts and tooling only | **911** |
| Plus staff time at $15/hour (about six minutes saved per design) | **423** |

Two conclusions:

- **It needs several hundred boards to be an investment at all.** Below roughly 400 it is a
  workshop project — instructive, not justified on economics.
- **The picker earns its own keep at about 300 boards.** It saves twenty seconds of handling
  per board, roughly $0.08 at staff rates, against $25 of parts. That is the number that should
  decide whether to cut it. The failure modes argue for cutting it, the arithmetic argues for
  keeping it, and they meet at around 300 boards a year.

## What we already cut, and why it was right

| Cut | Saves | Why it was right |
|---|---|---|
| Automatic tool changer | $111, 7 parts, 1 solenoid | Three prompted swaps per run beat a mechanism that must work five hundred times without a jam |
| Shop vac | $80, plus a thing on the floor | Self-containment; replaced by an internal blower |
| Compressed air | cylinder, fittings, regulator | The Z axis already moves |
| Third station and tray | 2 stations of bed | Coplanar bed *is* the simplification |

---

## What is left that looks cuttable but is not

- **Ballscrews over lead screws.** $80 more, and the alternative is a wear item. Not
  negotiable on a machine that must not need attention.
- **The VFD spindle.** A DC spindle is cheaper and has unusable runout at 0.2 mm.
- **The vacuum platen.** It is the entire Z strategy. Deleting it moves the problem into
  software and hardware both.
- **The second stepper axis for Y.** One axis, 140 mm, genuinely needed.
- **The enclosure.** It is what makes the dust and the noise someone else's problem, and
  it is what lets the electronics live next to a machine that makes conductive dust.

---

## Revised system

**Seven subsystems** (extraction merged into vacuum), **seven sensors**, **$1,185** hardware,
**$1,421** with contingency, **$2.38** per board.

The rule that produced this list, for the next time the design grows:

> Every subsystem must be either the cut, the motion, the reference, or the control.
> Anything whose job is convenience, autonomy, or a number on a spec sheet is a candidate
> for deletion.
