# Non-oscillating things a transistor can do

A transistor is a valve on charge moving between two rails. Everything below is a
different way of using that valve — and none of them oscillate.

That is the point of the list. Amplification gets all the attention, but a transistor
is just as often asked to *hold* something: hold a current steady, hold a voltage
fixed, hold a bit of state, hold a switch closed. Those jobs are easier to get right
than amplification, need fewer parts, and are the ones that fail silently when they
are built on a misunderstanding.

Two conventions throughout:

- **The transistor** means whichever device you have: BJT, MOSFET, JFET, or IGBT. Where
  the behaviour differs materially, the note says so.
- **"Voltage" and "current"** refer to the controlled path (collector–emitter, drain–source),
  not the control terminal.

The twelve numbered primitives are the working core: single-device behaviours plus the
two-transistor blocks that everything else is assembled from. The sections after them
are the wider catalogue — composite devices, protection, measurement, and the digital-ish
uses — because once you can switch, mirror, and compare, the rest is arrangement.

---

## The twelve primitives

### 1. Switching (on / off)

Drive the device to its extremes: **cutoff** (no conduction) or **saturation** (BJT) /
**triode** (MOSFET). In between, the device dissipates; at the extremes it barely does.

- A saturated BJT has `V_CE(sat)` of 0.1–0.3 V. A MOSFET in triode is just a resistor,
  `R_DS(on)`, and that is the better switch for current you actually care about.
- This is a solid-state relay, a logic gate's output stage, and a PWM power stage —
  the same circuit at three different speeds.
- **The trap:** switching a load is not the same as switching a *signal*. An inductive
  load needs a flyback path (diode, or a clamp), or the switch dies at turn-off.
- **The other trap:** drive the control terminal all the way. A "half-on" MOSFET is a
  heater with a part number.

### 2. Buffering (impedance isolation)

Hold voltage gain near unity while multiplying current capability — common collector
(emitter follower) or common drain (source follower). The output follows the input minus
one junction drop (`V_BE` ≈ 0.65 V, or `V_GS` ≈ 1–4 V for a MOSFET), and the source only
has to supply the base/gate current.

- This is how a weak signal drives a heavy load without sagging: the buffer takes the
  current, the source only supplies `I_load / β` (BJT) or almost nothing (MOSFET, at DC).
- It is also the standard fix for a capacitive load — a cable, an ADC input, a long trace.
- **The trap:** followers are unstable into capacitive loads and can ring or oscillate
  unless a small series resistor isolates them. A unity-gain buffer is the easiest
  circuit in this list to turn into an accidental oscillator.
- **The other trap:** the drop is not constant. `V_BE` falls ~2 mV/°C, so a follower's
  output drifts with temperature and with current.

### 3. Signal inversion

Common emitter / common source: input rises, output falls. One device, one resistor,
180° of phase.

- The output is `V_CC − I_C·R_C`, so any increase in conduction pulls the output down.
- This is the primitive behind every inverting stage, and the reason a single-transistor
  amplifier can be made to oscillate by accident: inversion plus *any* feedback path that
  returns in phase is a loop.
- **The trap:** inversion is not the same as switching. A common-emitter stage biased in
  the middle inverts *linearly*; one biased hard to a rail inverts *digitally*. Same
  topology, different intent, and mixing them up gives you a stage that either clips when
  it should be linear or wastes gain when it should be a switch.

### 4. Current amplification

A small control current throttles a much larger controlled current:

```
I_C = β · I_B        (BJT)
I_D = f(V_GS)        (MOSFET — no current gain; it is voltage-controlled)
```

`β` is 50–300 for a small-signal BJT, 10–50 for a power device, and it is one of the
worst-specified numbers on any datasheet — it varies with current, temperature, and
part-to-part by 3:1 or worse.

- Never design a bias point that depends on a particular `β`. Design so that the circuit
  works at the minimum, and let the maximum be harmless. Current mirrors and emitter
  degeneration (below) exist precisely to remove `β` from the answer.
- **The trap:** `β` collapses at high collector current (beta droop) and at low
  temperature. A base drive that works on the bench in July can fail in January.

### 5. Voltage amplification (inverting and non-inverting)

Convert a modulated *current* swing into a larger *voltage* swing across a load resistor.

- **Inverting:** common emitter / common source. Gain ≈ `−g_m·R_C` (BJT) or
  `−g_m·R_D` (MOSFET), where `g_m = I_C/V_T` ≈ 38·`I_C` at room temperature.
- **Non-inverting:** common base / common gate. The input drives the emitter/source, the
  output comes off the collector/drain, and the signal arrives without a phase flip. Low
  input impedance — it is a current-input stage, and pairs naturally with a preceding
  emitter follower.
- **The trap:** gain is set by the *ratio* of transconductance to load, so it moves with
  temperature (`V_T`), bias current, and load. Any stage that needs a repeatable gain
  needs feedback around it, which means an op-amp or at least an emitter-degenerated pair.

### 6. Constant-current regulation

Hold the output current steady despite changes in supply voltage or load, by biasing the
device into its flat active/saturation region where `I_C` barely depends on `V_CE`.

- The two-transistor version is the **current mirror** (item 10). The single-device
  version is a **current source/sink**: a fixed base or gate drive with emitter/source
  degeneration, so `I ≈ (V_bias − V_BE)/R_E` and the transistor absorbs the voltage
  difference.
- Uses: LED drive, charging, biasing a differential pair, a long cable's termination, a
  sensor's excitation, an electronic load.
- **The trap:** a current source with nowhere to put its current will rail. Give it
  headroom, and decide what happens at the ends — a current source into an open circuit
  drives the output to the rail, and into a short it just gets hot.

### 7. Voltage referencing and clamping

A forward-biased junction is a voltage reference of about 0.65 V. Two devices make it
adjustable or temperature-compensated:

- **`V_BE` multiplier** (the "rubber diode"): a transistor with a resistive divider across
  its base–emitter, so `V_ref ≈ V_BE·(1 + R1/R2)`. Any multiple of a diode drop, from one
  to a dozen, set by two resistors. This is what biases a class-AB output stage.
- **Bandgap** (below, in the catalogue): `V_BE` plus a PTAT term, summed to ~1.25 V,
  which is the voltage at which the two temperature coefficients cancel.
- **Clamping:** a junction conducts once it is forward-biased, so it limits a node to
  `V_ref + 0.65 V`. A reverse-biased base–emitter junction avalanches at 5–9 V and makes
  a usable, if noisy, low-voltage zener.
- **The trap:** a clamp protects only if it can absorb the energy. A small-signal
  junction across an inductive spike becomes the fuse.

### 8. Analog math (exponentials, logarithms, multiplication)

The device's own transfer curve is the computation.

- **Exponential:** `I_C = I_S·exp(V_BE/V_T)` — one transistor, no feedback, is an
  exponential converter. The catch is that `I_S` and `V_T` both drift, so the useful
  version puts the transistor in an op-amp feedback loop (a **log amp**), which makes the
  output `−V_T·ln(V_in/(I_S·R))`.
- **Logarithm:** the same circuit read backwards. Antilog is the exponentiation of a
  log-stage output, arranged in the same loop.
- **Multiplication:** modulate one device's bias current with one input, and its
  transconductance with the other. `g_m ∝ I_bias`, so the output is the product. Four
  transistors in a cross-coupled quad — the **Gilbert cell** — do this in four quadrants,
  which is the core of every analog multiplier, mixer, and variable-gain amplifier.
- **The trap:** these are only as accurate as the matching. Discrete transistors are
  matched to maybe 5–10 mV of `V_BE`, which is a 20–40% error in current. Monolithic
  matched pairs (or a dedicated log/multiplier IC) exist for exactly this reason.

### 9. Low voltage-drop rectification

Steer current one way with far less loss than a PN diode's 0.7 V: replace the diode with
a transistor whose channel is switched on when current flows the useful direction.

- **Ideal diode:** a MOSFET with its body diode pointing the right way, plus a control
  loop that turns the channel on whenever the body diode is conducting. Loss becomes
  `I·R_DS(on)` — millivolts per amp instead of a fixed 0.7 V.
- **Synchronous rectification:** the same idea inside a switching converter, where the
  controller already knows when the switch should be on.
- **Reverse-polarity protection:** a P-channel MOSFET in the positive rail with its gate
  returned to ground. Correctly oriented, it conducts in normal operation and blocks a
  reversed supply, and it costs a few tens of millivolts instead of a diode drop.
- **The trap:** the body diode is always there. Orientation is not a detail — get it
  wrong and the device conducts in the direction you wanted to block.

### 10. Current mirroring

Tie two matched devices' control terminals together so a reference current in one branch
is duplicated in another, largely independent of what the second branch's load is doing.

- A diode-connected transistor sets `V_BE` from `I_ref`; a second, identical transistor
  sees the same `V_BE` and therefore the same `I_C`. Ratio the emitter areas (or add
  emitter resistors) and you get a defined multiple or fraction.
- It is the standard way to make a **current source** out of a resistor: the resistor sets
  the current once, and the mirror copies it wherever it is needed, at any voltage.
- It is also the load in most monolithic amplifier input stages — a mirror as the
  differential pair's collector load doubles the gain for free.
- Variants that matter: **Widlar** (emitter resistor on one side, for very low currents),
  **Wilson** and **cascode** (higher output impedance — the mirror behaves more like an
  ideal current source), **beta-helper** (buffers the base current so `β` error shrinks).
- **The trap:** matching is a *layout* property. Two discrete transistors are matched only
  by luck; a monolithic pair is matched by construction. On a PCB, the mirror's accuracy
  comes from thermal and geometric symmetry, not from the schematic.

### 11. Differential comparison

Steer a shared tail current between two devices, amplifying only the voltage *difference*
between their inputs and rejecting what is common to both.

- Increase one input, that side takes more of the tail, the other side takes less. The
  difference is amplified; the common mode largely is not, because the tail current is
  fixed and both halves cannot grow together.
- This is the input stage of every op-amp, every comparator, and most instrumentation
  amplifiers. It is also a **linear voltage-to-current converter**: its output is
  `g_m·V_diff`, which is what makes the Gilbert cell possible.
- Common-mode rejection depends entirely on the tail being a *good* current source. A
  resistor tail is a compromise; a current-source tail is the real thing.
- **The trap:** the input range is limited. A BJT pair stops working within ~1 V of the
  positive rail and can invert its output if driven far enough — the classic
  "phase reversal" failure. Check the input common-mode range before trusting the circuit.

### 12. Bistable latching (1-bit memory)

Cross-couple two inverting stages so positive feedback locks the pair into one of two
stable states, and holds it there with no clock and no oscillation.

- Either device can be on; each holds the other off. The state survives as long as power
  does, which is a bit of memory made of gain and feedback.
- With two cross-coupled gates it is an SR latch; with steering and a clock it becomes a
  flip-flop; without the cross-coupling it is just two inverters and no memory at all.
- **The trap:** it *is* a circuit one component away from oscillating. An SR latch is a
  bistable because both states are stable and there is no path that forces a transition;
  remove one of the stable states, or add an RC that makes both unstable, and you have
  built a relaxation oscillator. Also: a latch powers up in an undefined state, so any
  design that depends on the initial value needs a reset.

---

## Beyond the twelve

The rest of the catalogue. Same idea — charge between rails — but arranged as composite
devices, protection, measurement, or digital-ish logic.

### Composite devices and biasing

- **Darlington pair** — two BJTs in cascade, β multiplied (`β1·β2`), at the cost of two
  `V_BE` drops (~1.3 V) and slower turn-off. The classic way to drive a relay or a
  high-current load from a logic pin.
- **Sziklai pair (compound transistor)** — a BJT driving a complementary BJT. Behaves
  like one transistor of the *opposite* polarity, with `β` multiplication but only one
  `V_BE` drop. Preferred over a Darlington when headroom matters.
- **Cascode** — a common-emitter stage stacked under a common-base stage. The upper
  device holds the lower one's collector voltage nearly constant, which removes the
  Miller multiplication of `C_cb`, raises output impedance, and extends bandwidth.
  The standard fix for a stage that is fast but unstable.
- **Active load** — a current source in place of the collector/drain resistor. High gain
  without a large supply voltage, because the load does not need a big drop across it to
  present a high impedance.
- **Emitter/source degeneration** — a resistor in the controlled path. Local negative
  feedback: linearises, sets `g_m ≈ 1/R_E`, raises input impedance, and makes gain
  depend on a resistor ratio instead of on `β` and temperature. Cheap and almost always
  worth it.
- **Bootstrapping** — feed a fraction of the output back to the input side through a
  capacitor, so the input node sees almost no voltage change and draws almost no current.
  Raises input impedance dramatically, and is also how a high-side gate driver gets its
  gate above the rail.
- **Current-mirror variants** — Widlar, Wilson, cascode, beta-helper (see item 10).
- **PTAT / constant-`g_m` bias** — generate a current proportional to absolute temperature
  (or deliberately independent of it) from a `V_BE` difference across a resistor. The
  bias engine inside most analog ICs, and reproducible in discrete form.

### Regulation, limiting and protection

- **Series pass element** — a transistor in series with the supply, its conduction
  controlled by an error amplifier: a linear regulator. The dissipation is
  `(V_in − V_out)·I`, which is why linear regulators get hot and switching ones do not.
- **Current limiting** — sense the current in a small resistor and steal base/gate drive
  as it rises. **Foldback** limiting reduces the current further as the output voltage
  collapses, so a short circuit dissipates less than an overload.
- **Electronic fuse / hot-swap** — series MOSFET plus current sense plus a timer; trips
  on overcurrent and stays off until reset. The thing that protects a board from a
  backplane, rather than the other way round.
- **Reverse-polarity protection** — P-channel MOSFET in the positive rail (see item 9), or
  a series Schottky when the loss does not matter.
- **Undervoltage lockout / power-good** — a divider and a comparator with hysteresis;
  holds the circuit off until the rail is genuinely up, and tells downstream logic when
  it is safe. Also prevents the "brown-out, then chatter" failure.
- **Soft start / inrush limiting** — series MOSFET with a slow gate ramp (RC), or a
  resistor bypassed once the bulk capacitors have charged. Without it, the inrush current
  of a large capacitance looks like a short to the supply.
- **Thermal shutdown / `V_BE` thermometer** — a diode-connected junction drops ~2 mV/°C at
  constant current, so it is a thermometer with a known offset. Compare it against a
  reference to trip a shutdown, or use it to cancel another junction's drift.
- **Overvoltage clamp / transient shunt** — a junction or a Zener conducts above a
  threshold and absorbs the spike. Also: **crowbar**, which shorts the rail deliberately
  and blows the fuse, because a supply that fails high is worse than one that fails off.
- **ESD clamp** — the transistor as a deliberate snapback device, or a reverse-biased
  junction as an avalanche clamp. The reason a CMOS input survives a hand.

### Measurement and signal conditioning

- **Precision rectifier** — a diode inside an op-amp's feedback loop. The op-amp swings
  its output far enough to cancel the diode's 0.7 V, so the circuit rectifies millivolt
  signals. The diode is the switch; the op-amp is what makes it ideal.
- **Peak detector / envelope detector** — diode into a capacitor, buffered. Holds the
  highest value seen; a reset path empties it. Adding the diode inside a feedback loop
  (precision peak detector) removes the drop error.
- **Sample and hold** — analog switch, capacitor, buffer. The capacitor is the memory;
  droop is leakage, and the aperture is how long the switch takes to open. The analog
  front end of every ADC that cannot afford to convert continuously.
- **Transimpedance amplifier** — current in, voltage out, `V = −I·R_f`. The standard
  photodiode front end; the feedback resistor sets the gain and the bandwidth together.
- **Charge amplifier** — an integrator with a feedback capacitor, `V = −Q/C_f`, for
  piezoelectric sensors and radiation detectors. Rejects cable capacitance, which is why
  it beats a voltage amplifier on a long cable.
- **Instrumentation amplifier front end** — two buffered inputs into a differential pair,
  so the input impedance is high *and* the common mode is rejected. Three op-amps in the
  classic form; the discrete pair does the same job with worse matching.
- **Variable gain / AGC** — a differential pair whose tail current sets `g_m`, so the gain
  is a current. Rectify the output, filter it, and feed it back to the gain control: an
  automatic gain control that keeps a wildly varying signal inside the ADC's range.
- **Gyrator (synthetic inductor)** — two transconductors and a capacitor simulate an
  inductor (`L ≈ C·R²`), which is how a filter gets an inductor without one.
- **Capacitance multiplier** — an RC on the base of an emitter follower makes the
  effective capacitance look like `C·β`, so a small capacitor filters a lot of ripple.
- **Active filter** — Sallen-Key or multiple-feedback around a gain stage. The transistor
  provides the gain that makes a passive RC network into a filter with a defined response.
- **Phase splitter** — one input drives an emitter follower and a common-emitter stage
  from the same node, producing two outputs 180° apart. The input stage of every
  push-pull amplifier.
- **Level shifting** — a source follower drops a fixed `V_GS`; a divider scales; a
  single MOSFET with pull-ups on both sides translates bidirectionally between logic
  rails (the I²C shifter). Choose by whether you need gain, isolation, or bidirectionality.
- **Analog switch / multiplexer** — a transmission gate: NMOS and PMOS in parallel so the
  on-resistance stays low across the whole signal range. Watch charge injection, which
  appears as a step at every switching instant.
- **Schmitt trigger (hysteresis)** — positive feedback around a comparator, or an
  emitter-coupled pair with a shared emitter resistor. Two thresholds instead of one, so
  a slow or noisy input switches cleanly once instead of chattering. The fix for every
  noisy edge in the system.
- **Window comparator** — two comparators and a gate; asserts when a signal is *inside*
  or *outside* a band. The basis of every "is this voltage sane" supervisory circuit.
- **Zero-crossing detector** — a comparator with hysteresis on an AC signal; the timing
  reference for triac control, motor commutation, and mains synchronisation.
- **Phase detector** — a Gilbert-cell mixer or an XOR gate used as a balanced detector;
  its average output is a function of phase difference. The front end of a PLL, and the
  part that does not oscillate even though everything around it does.
- **Constant-current LED driver** — a sense resistor and a `V_BE` reference, or a mirror;
  brightness becomes a current, and the current becomes a resistor value. Better than a
  series resistor whenever the supply varies.
- **MOSFET as a variable resistor** — in the triode region, `R_DS` is set by `V_GS`. Used
  for electronic loads, gain control, and soft-start ramps. The device is a resistor with
  a control input, which is a surprisingly useful thing.

### Digital-ish and power

- **Open-drain / open-collector output** — the device can only pull down. Wired-OR (really
  wired-AND, in positive logic) with a shared pull-up, which is how I²C, interrupt lines,
  and reset nets work. Multiple drivers, no contention.
- **Bus keeper / weak keeper** — a cross-coupled pair of weak inverters holds the last
  state of a floating line without fighting a real driver. Keeps a bus from drifting.
- **Bidirectional level translator** — one MOSFET per line, source to the low rail, gate
  to the low rail, pull-ups on both sides. Conducts when either side pulls low; idles high.
- **Pseudo-NMOS / active-load inverter** — a always-on load device above a switching
  device. A logic inverter with one resistor replaced by a transistor; the standard cell
  of early NMOS logic and still the cheapest level shifter in discrete form.
- **H-bridge leg** — two switches in series across the rails with the load at the midpoint.
  Two legs make a reversible drive; the danger is *shoot-through*, both switches on at
  once, which is why drivers include dead time.
- **Bootstrap high-side drive** — a capacitor charged while the low side conducts, then
  lifted by the switching node to provide a gate voltage above the rail. How a high-side
  N-channel MOSFET is turned on at all.
- **Miller integrator** — a capacitor in the feedback path of an inverting gain stage;
  output ramps with the integral of the input. Ramp generation, filtering, and the
  building block of a triangle-wave source.
- **Charge pump** — switched capacitors that move charge uphill to make a voltage above
  the rail or below ground. Honest about its category: it needs a *clock*, but the clock
  is external — a charge pump is a rectifier and a switch, not an oscillator.
- **Precision current sense** — a small shunt plus a differential amplifier (or a
  dedicated high-side sense amp) turns load current into a usable voltage. The
  measurement half of every protection circuit above.

---

## What turns any of these into an oscillator

Worth stating explicitly, because the line is thin and the failure mode is expensive:

An oscillator is an amplifier plus a feedback path where the loop gain is ≥ 1 and the
total phase shift is 360° (0°, if you prefer) at exactly one frequency. Nothing else is
required — no special component, no "oscillator part".

- **Inversion (item 3) + delay** is an oscillator. Any inverting stage with enough
  parasitic phase shift at some frequency will sing.
- **A bistable (item 12) with one stable state removed** is a relaxation oscillator.
  Keep both states stable and it is memory; make both unstable and it is a flasher.
- **A buffer (item 2) into a capacitive load** is an oscillator waiting to happen —
  the load adds phase, the follower has gain near unity, and the loop closes inside the
  device.
- **A high-gain amplifier with any stray coupling** back to its input is an oscillator.
  This is why layout, decoupling, and a small series resistor at the input are not
  optional.

So the discipline for every circuit on this page is the same: identify the loop, count
the phase shift at the frequency where the gain is still above one, and make sure it is
not 360°. A circuit that is not meant to oscillate should have a *reason* it cannot.

---

## Choosing the device

| Job | BJT | MOSFET | JFET |
|---|---|---|---|
| Switching a load | needs base current, `V_CE(sat)` 0.1–0.3 V | `R_DS(on)` sets loss, voltage-driven | poor — `R_DS(on)` is high |
| Buffering | emitter follower, 0.65 V drop | source follower, 1–4 V drop | source follower, high input Z |
| Precision analog | excellent matching, exponential law | square law, worse matching | low noise, high input Z |
| High input impedance | no (0.3–2 MΩ) | yes at DC, capacitance at speed | yes — 10¹² Ω class |
| High current | yes, with `β` droop | yes — the standard choice | no |
| High voltage | yes | yes (superjunction) | limited |
| Radiation / high temp | yes | threshold shifts | yes |
| Cheap and everywhere | 2N3904 / BC547 / 2N2222 | 2N7000 / BSS138 / IRFZ44 | 2N5457 / J201 |

Rules of thumb that survive contact with a bench:

- **BJT for precision and low noise, MOSFET for power and switching, JFET for high
  impedance.** When two of those are needed at once, that is what an op-amp is.
- **A MOSFET's gate is a capacitor.** It holds charge, it has a threshold that moves with
  temperature, and it will oscillate if you drive it through a long wire without a
  resistor.
- **A BJT's base is a diode.** It clamps at 0.65 V, it drifts at −2 mV/°C, and it will
  happily rectify RF you did not intend to receive.

---

## Reading this list

The twelve primitives are the vocabulary. The catalogue after them is mostly the same
twelve in composition: a current mirror is item 6 and 10; a differential pair is item 11
plus 10; a comparator is item 11 plus 1; a latch is item 3 plus 12.

If a circuit in this document seems to need a part not listed, it is probably one of the
composites above being described by its function rather than its topology. Find the
function, then find the arrangement.

---

*Unlicense — public domain. Corrections welcome; the physics does not care who wrote it down.*
