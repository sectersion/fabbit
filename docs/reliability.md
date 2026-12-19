# Reliability

The machine has one requirement that outranks the rest: it works, every time, without
anyone watching. Everything else — speed, cost, board size — is negotiable. This file is
how that requirement gets built rather than hoped for.

---

## 1. The rule

**Fewer mechanisms, more sensors.**

Every moving part you add is a failure mode you cannot test until it fails. Every sensor
you add is a failure mode that announces itself. A dependable machine is not one with
clever mechanisms, it is one with few mechanisms and enough instrumentation to know when
one of them is lying.

Applied to the current design, that rule already removed the biggest thing in it: there is
no automatic tool changer. See design §7.

---

## 2. Failure taxonomy

Every fault on this machine falls into one of three classes, and each class has one
handling policy. The policy is decided here, once, so that no individual subsystem has to
improvise.

| Class | Examples | Policy |
|---|---|---|
| **Stop, it is safe** | vacuum pressure lost, filter clogged, tool length mismatch, door open, E-stop | Pause at the current position, spindle off, hold the fixture, wait for acknowledgment |
| **Stop, it is not safe** | spindle overload, axis follow error, probe continuity lost mid-map | Retract, spindle off, stop the job, ask for a human |
| **Do not stop, count it** | one missed drill hit, an empty tool slot | Log it, finish the board, flag it on unload |

The distinction that matters: a fault that *can* be resumed is not the same as a fault that
*cannot*. Collapsing the two is how machines end up either stopping constantly for nothing
or quietly finishing a ruined board.

---

## 3. Instrumentation

Each subsystem that can fail silently gets a sensor. Silent failure is the only kind that
produces a scrap board with a success message.

| Subsystem | Failure it hides | Sensor |
|---|---|---|
| Chip extraction | filter clogged, hose off, vac unplugged | pressure switch on the shroud line |
| Board hold-down | board lifted, vacuum leak, chip under blank | pressure switch on the platen plenum |
| Blank pick | double-pick, no-pick | pressure switch on the cup, plus a retry |
| Spindle | bit broken, collet slipping, bogging | RPM tach compared to commanded |
| Z reference | wrong datum, probe contact lost | continuity check before every touch-off |
| Tool change | wrong bit, bit not seated, tool dropped | touch-off length check against expected, after every change |
| Air path | chip under a placed blank | blow-off before each place |
| Motion | lost steps, jammed axis | follow error in the controller |
| Enclosure | door open during a cut | interlock switch |

Seven inputs. Each one is a cheap switch and a pull-up. Each one converts a scrap board into
a message.

A sensor that duplicates another is worse than none: it is one more input that can drift and
one more alarm that can be wrong. Tool presence is proven by the touch-off length check, so
there is no separate tool sensor; the platen and the pick cup share a pump and never run at
the same time, so they share one pressure switch.

---

## 4. Derating

The machine should be running at about half of what it can do. That sounds wasteful and is
the single cheapest reliability measure available.

| Parameter | Capable of | Run at | Why |
|---|---|---|---|
| Spindle speed | 24 k RPM | 12 k RPM | bearing life, and V-bits do not need it |
| Cutting feed | 40 mm/s | 15 mm/s | chip load stays in the safe band, bit breakage drops |
| Spindle power | 500 W | ~150 W average | margins absorb a dull bit without stalling |
| Rapids | 60 mm/s | 25 mm/s | less wear, fewer lost steps |
| Isolation depth | 0.15 mm | 0.05 mm | shallower cut, less pad lift, longer bit life |

The cycle time barely changes, because the time goes to tool changes, probing and traverse,
not to cutting speed. Derating is nearly free here and it is where most of the reliability
comes from.

---

## 5. Consumables and wear

A dependable machine has a maintenance schedule that is honest about what wears.

| Item | Life | Sign to replace |
|---|---|---|
| 0.2 mm V-bit | 5-10 boards on FR2 | burr on the cut edge, or depth needs increasing |
| 0.9 mm drill | 100-300 holes | hole size drifts, entry tear-out |
| 1.0 mm endmill | 50-100 boards | deflection on the outline |
| HEPA filter | per pressure switch trip | airflow alarm |
| Vacuum filter | monthly | pressure switch |
| Belts, bearings, ballscrews | none expected in a year | backlash measurement off spec |

Bits are the real consumable — cheap and meant to be replaced, not sharpened. A dull bit
that keeps cutting is how boards start failing in ways that look like machine faults.

---

## 6. Validation

"Reliable" only means something against a definition. This is the definition:

**Twenty different real boards, not twenty copies of one.** Copies prove the machine can
repeat one toolpath; different boards prove it survives the variety it will actually see.

Per run, log: date, board name, tool set, height-map residual, cycle time, human minutes,
shorts, opens, broken bits, pauses, and the fault class of each pause.

Pass criteria:

- 20 consecutive boards, at most one intervention per ten boards beyond the scheduled
  tool changes.
- No more than one scrapped board in twenty.
- Every pause has a known cause in the log. An unexplained pause is a failure, even if the
  board came out good.
- After the run: measure backlash, runout, and platen flatness. If any is out of spec, the
  run does not count, regardless of the boards.

---

## 7. Tool changer qualification

An automatic tool change is the least testable subsystem in the machine, so it is qualified
before it is trusted rather than after it disappoints.

| Requirement | Test |
|---|---|
| Repeatability | 50 cycles, Z offset variance under 0.02 mm after touch-off |
| Runout | under 20 µm at the tool tip, in every holder |
| No drops | zero loose tools across 50 cycles |
| Chip ingress | nut threads clean after ten boards |
| Detection | a missed or cross-threaded nut fails the length check |

If the automatic path does not clear this gate, the job runner switches to prompted changes
and the machine ships anyway. The changer is on the critical path for unattended use, not for
working at all.

## 8. What is deliberately absent

Things that would make the machine better on paper and worse in practice:

- **Nothing on the tool changer beyond what is needed.** One stepper, a lock pin and a rack.
  No drawbar, no pneumatic release, no compressor. (design §7)
- **A high-speed spindle.** A 24 k RPM spindle with ER11 is stiffer and heavier and buys
  nothing at 15 mm/s.
- **Closed-loop steppers.** The failure they protect against is a crash; the fix is a
  sensor on the crash, not an encoder on every axis.
- **A touchscreen.** The interface is a web page on the network. Fewer parts, and it can be
  debugged from a laptop.
- **Automatic blank feeding beyond a hopper.** The hopper is a spring and a stack. Anything
  with a mechanism is a new failure mode for a task that takes ten seconds by hand.
