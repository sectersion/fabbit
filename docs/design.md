# Design

The machine: a board printer. Blanks in a hopper, finished bare-copper boards in a tray,
one button. Single-sided FR2, 1.6 mm, boards up to 100 × 100 mm, unique designs, no
chemicals, no operator skill.

This document freezes the decidable decisions with numbers. One subsystem cannot be
decided on paper — the tool changer — and is flagged at the end.

---

## 1. Envelope and layout

Three coplanar stations in a row along X. Coplanar is a hard rule: one Z reference for
the whole bed.

```
        X travel 400 mm
  <----------------------------------->
  +----------+  +----------+  +----------+
  |  HOPPER  |  |  PLATEN  |  |  TRAY    |
  | 120×120  |  | 120×120  |  | 120×120  |
  | spring   |  | vacuum   |  | finished |
  | stack    |  | granite  |  | boards   |
  +----------+  +----------+  +----------+
        Y travel 140 mm
```

| Item | Value | Why |
|---|---|---|
| Blank | 120 × 120 × 1.6 mm FR2 | One size for every job; fixture is trivial |
| Max board | 100 × 100 mm | Spec ceiling, 10 mm margin each side |
| X travel | 400 mm | 3 × 120 + 2 × 10 gaps + margin |
| Y travel | 140 mm | 120 + 20 |
| Z travel | 80 mm | stack 48 mm + clearance + tool length |
| Hopper depth | 30 blanks = 48 mm | spring platform keeps the top blank at fixed Z |
| Footprint | ~560 × 420 × 480 mm | desk machine, 25-35 kg |
| Frame | 2040 extrusion + printed brackets | no machined parts |

The gantry bridges two X rails, so the Y beam is short (~180 mm) and stiff. Nothing is
cantilevered.

---

## 2. Motion

| Axis | Rail | Screw | Motor | Resolution |
|---|---|---|---|---|
| X | 2 × MGN12H, 400 mm | 1204 ballscrew | NEMA 17, 0.55 N·m | 1.25 µm/step |
| Y | 1 × MGN12H, 140 mm | 1204 ballscrew | NEMA 17, 0.55 N·m | 1.25 µm/step |
| Z | 1 × MGN12, 80 mm | 1204 ballscrew | NEMA 17, 0.55 N·m | 1.25 µm/step |

Resolution is 200 steps/rev × 16 microsteps ÷ 4 mm lead. Microstepping is resolution, not
accuracy — the accuracy numbers that matter are C7 ballscrew lead error (±0.05 mm/300 mm)
and preloaded-nut backlash (<0.02 mm).

**Ballscrews, not T8.** T8 with Delrin anti-backlash nuts is cheaper by ~$80 and wears
out — the preload is a spring, and after a few hundred boards the backlash is visible. For
a machine that must run unattended, the wear item is the disqualifier.

25 mm/s is 375 RPM at a 4 mm lead, well under ballscrew critical speed for a 400 mm span.

---

## 3. Z reference — decided on paper

This was the open question. It resolves without an experiment.

The error budget: isolation depth window is 0.05-0.15 mm, so total Z error must stay
under ~0.03 mm.

| Contribution | Value | Handled by |
|---|---|---|
| Board warp | up to 0.3 mm | vacuum platen conforms the sheet to the plate |
| Platen flatness | 0.01-0.02 mm over 100 mm (granite) | fixed, calibrated once |
| Material thickness variation | ±0.16 mm (FR2 tolerance) | one touch-off per board |
| Machine Z repeatability | ~0.01 mm | ballscrew + preloaded nut |
| **Residual** | **~0.03 mm** | inside the 0.05-0.15 mm window |

The vacuum does the work: 30 kPa on a 100 × 100 board is ~300 N, and a 0.3 mm bow in a
1.6 mm sheet needs ~6 N to flatten. 50× margin. Once the sheet is conformed to a flat
plate, the reference surface is the *plate*, which does not change from board to board.

**So: no probe mesh. No floating head. One touch-off per board (~2 s), plus a one-time
platen calibration at setup.**

That deletes an entire software subsystem, the probe-continuity problem, and 77 s of
probing per board. It also means the isolation depth is referenced to a surface you
control rather than to a measurement of a surface you don't.

Fallback if the measured residual exceeds 0.05 mm: add a 5 × 5 mesh (25 points, ~30 s).
Cheap to add later, wrong to build first.

### Platen

- Ground aluminum tooling plate (flat ~0.05 mm/300 mm, $30-50) or granite (0.01 mm, $60-90).
  Buy it flat; C10 forbids machining it.
- 1 mm hole grid at 10 mm pitch for vacuum distribution.
- Soft closed-cell foam gasket in a perimeter channel, 3-5 mm, to seal against a warped edge.
- Plenum underneath, filtered, so chips never reach the pump.
- Air blast across the plate between boards — a chip under the sheet is a local height
  error nothing else can fix.

---

## 4. Vacuum — three circuits, all inside the box

The machine is self-contained: one power cord, no shop vac on the floor, no compressed-air
line, no exhaust duct. Everything that moves air lives inside the enclosure.

| Circuit | Source | Pressure | Flow | Switch answers |
|---|---|---|---|---|
| Platen | 24 V rotary-vane pump | ~-60 kPa | ~60 L/min | board present and seated? |
| Pick cup | same pump, via valve | ~-60 kPa | very low | did the pick succeed? |
| Shroud | 120 V centrifugal blower | ~1.2 kPa static | ~45 CFM | filter clogged? |

Two air movers, not one, because holding a board and carrying chips want opposite things:
vacuum wants high pressure difference and almost no flow, extraction wants volume at low
pressure. One device that does both is a shop vac, and a shop vac is a thing on the floor.

### Extraction is a closed loop

```
shroud -> cyclone (chips) -> HEPA H13 (fines) -> blower -> back into the enclosure
```

Recirculating rather than venting. There is no duct to a window and no loss of room air, so
the enclosure can be genuinely sealed against dust and noise. Phenolic dust is fine and
light; a single-stage cyclone plus HEPA catches it long before the blower.

Filter service is the one scheduled chore: the pressure switch on the shroud line trips as
the HEPA loads, and the machine stops and asks rather than running a pass with no
extraction.

### Vacuum on the platen

The pump runs continuously during a job; a valve switches the platen. A small accumulator
between pump and platen lets it pull down a fresh blank quickly without sizing the pump for
the whole transient.

The shroud is a soft skirt a few mm above the board — deliberately not sealed, or the
airflow lifts the workpiece and fights the platen.

---

## 5. Material handling

- **Hopper:** 30 blanks on a spring platform, top blank always at fixed Z.
- **Pick head:** a fixed arm beside the spindle with a 40 mm bellows cup, lowered by the
  machine's own Z axis. No pneumatic cylinder, no compressed air — the gantry already moves
  in Z, and using it removes a subsystem rather than adding one.
- **Registration:** irrelevant. The board is cut out of the blank, so ±1 mm placement costs
  nothing. The pick head rides a precise gantry and only has to be within a millimeter.
- **Tray:** finished boards drop from under 5 mm, picked from the copper face.

Sequence per board: pick blank → place on platen → vacuum on → touch off → isolation →
drill → outline → vacuum off → pick → tray.

Failure handling: double-pick (pressure switch + retry), no-pick (retry twice, then pause),
chip under blank (blow-off from the extraction nozzle, then re-seat).

**The one external thing** is the 120 V outlet. Everything else — air movement, filtration,
tooling, controls — is inside the machine.

---

## 6. Tooling

All tools on 3.175 mm shanks, one ER11 collet size, three rack slots.

| Slot | Tool | Job |
|---|---|---|
| 1 | 0.2 mm 30° V-bit | isolation, engraved legend |
| 2 | 0.9 mm carbide drill | THT holes |
| 3 | 1.0 mm 2-flute endmill | outline (curved — V-scoring cannot do crazy shapes) |

Spindle: 500 W ER11, 12 k RPM, air cooled, driven by a 120 V VFD. Runout gate ≤20 µm at the tool tip,
measured per holder.

---

## 7. Tool change: batch it, do not automate it

An automatic tool changer is the least reliable mechanism you could put in this machine, and
it exists to solve a scheduling problem. Solve the scheduling problem instead.

**Sort the work by tool, not by board.** A run of thirty blanks becomes three passes:

| Pass | Tool | Work | Time for 30 boards |
|---|---|---|---|
| 1 | 0.2 mm V-bit | isolate every board | ~45 min |
| 2 | 0.9 mm drill | drill every board | ~20 min |
| 3 | 1.0 mm endmill | cut out every board | ~30 min |

Between passes the machine pauses and asks for a tool. Someone opens the collet, drops in
the next bit, touches off, presses go. That is about sixty seconds, three times per run.

**Three guaranteed human touches per thirty boards, versus a mechanism that has to work
five hundred times without a single jam.** At four seconds per board, amortized, the swap
costs nothing. The tool changer costs a quarter of the budget and every failure mode it
carries.

This is what "set once, run unattended" actually means in practice: unattended for
45-minute stretches, not for three days. The operator budget was always human time, not
runtime, and three prompted swaps inside a working day is not a burden. A jammed drawbar in
an unattended overnight run *is*.

### What this removes

- The rack, the holders, the drawbar, the solenoid, the air blast, and the tool-present
  sensor — roughly $111 and the machine's least testable subsystem.
- The failure where the machine grabs nothing and cuts air for twenty minutes.
- The failure where it fails to release and drags the rack across the bed.
- The requirement that probing survive a toolholder interface, which was the one place an
  intermittent connection could silently produce a wrong height map.

### What it costs

- Boards sit in a buffer between passes, so the blank handling has to hold partially milled
  boards. This is a tray with six pockets and a registration stop, not a new mechanism.
- The CAM pipeline must be batch-aware: it needs to emit per-tool passes across a queue of
  boards rather than one board end to end. That is bookkeeping in software, and software is
  the part you can test without cutting metal.
- One touch per pass needs to be *verifiable*. The touch-off plate confirms the new bit's
  length before the pass starts, and a mismatch pauses instead of continuing.

### When to reconsider

If the machine runs reliably for a few hundred boards and the only remaining complaint is
that people want overnight runs, add the nut-runner then — on a machine that is already
proven, with the failure modes already instrumented. Do not build it first and hope the
rest works.

---

## 8. Electronics

A custom board, built around an MCU that already has a motion-control firmware port. That
distinction is the whole decision.

![System block diagram](block-diagram.svg)

Full diagram: [block-diagram.html](block-diagram.html) (open in a browser, print-friendly).

```mermaid
flowchart TD
    IN["120 V wall input<br/>one cord, fused inlet, E-stop"]
    IN --> PSU["24 V 12 A PSU"]
    IN --> VFD["VFD, 120 V in"]
    IN --> BLOWER["Internal blower, 250 W<br/>shroud - cyclone - HEPA - recirculated"]

    VFD --> SP["500 W ER11 spindle<br/>12 k RPM"]
    PSU --> CTRL["Controller board<br/>RP2040 + W5500 + 4 x TMC2209<br/>24 V to 5 V to 3.3 V bucks"]
    PSU --> PUMP["24 V vacuum pump<br/>platen and pick cup"]

    CTRL -->|"step / dir / enable"| MOT["Steppers: X, Y, Z"]
    CTRL -->|"0-10 V or PWM"| VFD
    CTRL -->|"tach in"| SP
    CTRL -->|SPI| ETH["RJ45 magjack"]
    CTRL -->|"MOSFET low side"| SOL["Solenoids: platen, pick cup"]
    SENS["Sensors: 3 x pressure switch, tool present,<br/>probe, door interlock, E-stop, homing"] --> CTRL
```

Note where power goes: the 24 V rail feeds the **controller board**, which carries the
stepper drivers, and the board drives the motors. The rail never touches a motor directly.


| Block | Choice | Notes |
|---|---|---|
| MCU | **RP2040**, QFN-56 | grblHAL port exists; PIO generates steps; ~$1 |
| Network | **W5500** over SPI + RJ45 magjack | wired Ethernet, deterministic, no WiFi stack |
| Steppers | 6 × TMC2209 | 4 axes + spares, 24 V |
| Spindle | VFD 0-10 V or PWM + relay + tach input | RPM sag is the bit-breakage signal |
| Sensors | 3 × vacuum pressure switch, tool-present, probe, door interlock, E-stop, homing | each fault pauses, never continues |
| Outputs | 2 solenoids (platen vacuum, pick cup) | no compressed air anywhere in the machine |
| Job input | SD card + HTTP upload | offline-first, no cloud |

### Power

One 24 V rail for everything DC. The TMC2209 tops out at 29 V, so 24 V is not a
compromise — it is the correct rail for the chosen drivers, and 48 V would mean switching
to TMC5160 for no benefit at these loads.

| Load | Rail | Current |
|---|---|---|
| 4 × NEMA 17 | 24 V | ~4 A typical, 8 A peak |
| 2 solenoids | 24 V | 0.6 A intermittent |
| internal blower | 120 V | 2.1 A at 250 W |
| vacuum pump | 24 V | 1.5 A |
| RP2040, W5500, sensors | 5 / 3.3 V via buck | 0.5 A at 24 V |
| **PSU** | **24 V 10 A** | 240 W |
| Spindle | 120 V AC via VFD | ~5 A at 500 W |
| Shop vac | 120 V AC | ~6 A at 700 W |

The spindle cannot be on the 24 V rail. 0.8 kW at 24 V is 33 A, and a DC spindle big enough
to be useful is a 775-class motor whose runout will break 0.2 mm V-bits. The VFD spindle
runs on mains, and that is also what makes the nut-runner possible, because a VFD holds
torque at low RPM where a BLDC does not.

**Watch the breaker.** Spindle (~4.8 A), internal blower (~2.1 A), PSU (~3 A) and controls
come to about 10 A on a 15 A circuit, which leaves margin for inrush. A shop vac on the same
circuit would not — which is one more reason the extraction is inside the box.

Two practical notes: start the vac before the job and leave it running, because an induction
motor starting next to a switching supply can brown out the controller and reset it
mid-cut; and keep the VFD ground separate from logic ground, with the Ethernet pair routed
away from the stepper drivers.

### Why RP2040 and not CH32V203

The CH32V203 is a good chip — 144 MHz RISC-V, dual USB, CAN, cheap and available. It is the
wrong chip for *this* job, and the reason has nothing to do with the silicon.

grblHAL is ported to STM32F1/F3/F4/F7, ESP32, iMXRT, LPC176x, SAM3X, SAMD21, MSP432,
TMC123/129x, PSoC5, and RP2040/RP2350. **CH32V203 is not on that list**, and neither
FluidNC nor Klipper supports it either. Choosing it means writing the motion controller
yourself: step generation, a lookahead planner, probing, tool-change macros, a TCP stack,
and a web UI. That is months of work, and it sits directly on top of the "incredibly
reliable" requirement.

RP2040 is on the list, costs $1, and its PIO blocks generate steps in hardware. This machine
needs about 60 kHz aggregate step rate (25 mm/s at 1.25 µm/step on three axes), which is well
inside what it can do.

Where CH32V203 *is* a good fit: small peripheral boards. A tool-changer controller, a sensor
board, an LED panel — places where the firmware is a few hundred lines and self-contained.
Use it there if you want to use it.

### Alternatives, if RP2040 does not suit

| Option | Trade |
|---|---|
| **STM32F407 + LAN8720** | native Ethernet MAC over RMII, lwIP in the grblHAL STM32F4 port; LQFP-100 is easier to hand-solder than QFN |
| **ESP32-S3 + W5500** | FluidNC, WiFi *and* wired; Ooznest ships exactly this combination on a commercial grblHAL board, so there is precedent |
| **Teensy 4.1 / iMXRT1062** | most mature grblHAL networking, but it is a module rather than a chip on your board |

Wired Ethernet over WiFi, deliberately: a machine that pauses mid-board because the access
point roamed is a machine that scrapped a board. WiFi is an optional module later.

### Board notes

- 4-layer, 100 × 100 mm. This is **not** a board the machine can make — v1 is single-sided,
  so the controller comes from JLCPCB.
- Bring-up risk is real. Order the board early, and bring up a Pico + a W5500 module on
  breadboard first so firmware problems are never confused with a soldering problem.
- Ground the spindle VFD separately from the logic ground, and keep the Ethernet pair away
  from the stepper drivers. A 24 kHz PWM next to an RMII bus is how you get phantom faults.

---

## 9. Software

```
KiCad template  →  kicad-cli export  →  preflight/quote  →  CAM  →  post-processor  →  FluidNC
   (rules)          (gerber+excellon)     (verdict+time)    (toolpaths)  (order, M6)      (run)
```

- **Preflight** rejects out-of-spec boards with a human-readable reason before metal moves.
  This is the reliability mechanism, not a nicety.
- **Post-processor** groups by tool, orders drill hits nearest-neighbor, inserts tool change
  and touch-off, applies the single-point Z offset.
- **Queue** on the controller: a manifest of jobs, so 30 boards run as one unattended batch.

---

## 10. BOM

| Item | Cost |
|---|---|
| Extrusion, brackets, fasteners | $120 |
| Rails (2 × 400, 1 × 140, 1 × 80 MGN12) | $90 |
| Ballscrews (3 × 1204 + nuts, couplers, bearings) | $120 |
| Motors (4 × NEMA 17) + drivers | $80 |
| Controller, PSUs, wiring, DIN rail | $200 |
| Spindle, collets, driver | $110 |
| ATC (chuck + rack + holders) | $120 |
| Vacuum: pump, cyclone, HEPA, hose, valves, sensors | $150 |
| Platen, gasket, plenum | $60 |
| Pick head: cup, valve, arm | $25 |
| Enclosure panels, hinges, interlock | $80 |
| Tooling and spares (bits, drills, endmills) | $120 |
| **Total** | **~$1,290** |
| With 20% contingency | **~$1,550** |

---

## 11. Performance model

Per 100 × 100 board, 25 mm/s rapids, 15 mm/s cutting:

| Step | Time |
|---|---|
| Pick, place, vacuum, touch-off | 20 s |
| Isolation (~2.5 m path) | 5.5 min |
| Drilling (~60 holes) | 1.6 min |
| Outline (400 mm, 2 passes) | 1.7 min |
| Tool changes (3 × 20 s) | 1.0 min |
| Pick, tray | 10 s |
| **Total** | **~10 min** |

Smaller boards scale down roughly with perimeter and hole count: a 50 × 50 blinky lands
near 4 min. Human time is 5 min in, 5 min out, regardless of batch size.

---

## 12. Open items

| # | Item | Blocks |
|---|---|---|
| 1 | Board size distribution | stack footprint, whether 30-up is real, Y travel |
| 2 | Budget ceiling ($1,500 or $2,500) | ATC option, platen material |
| 3 | Corpus measurement (min gap, min trace, hole sizes) | design rules, template |
| 4 | ATC bench test | design freeze on §7 |
