# Oscillation: the conditions, and how to stop it

[`TRANSISTOR_FUNCTIONS.md`](TRANSISTOR_FUNCTIONS.md) is a list of circuits that *hold*
something: a current, a voltage, a state. This file is the failure mode they all share,
and the deliberate version of it.

The short version, because the rest is consequences:

> Oscillation happens when a closed loop has **gain ≥ 1** and **360° of phase shift** —
> and both conditions hold **at the same frequency**.

Everything below is either a consequence of that sentence or a way of measuring it.

---

## 1. Why "at the same frequency" is the whole content

A linear circuit cannot oscillate in one place. The gain condition and the phase
condition are independent functions of frequency, and they have to be satisfied
together:

- Gain of 100 at a frequency where the loop returns 90° out of phase: nothing. The
  feedback is orthogonal to the input and averages to zero over a cycle.
- Phase of 360° at a frequency where the loop gain is 0.1: nothing. The disturbance
  decays by 10× per cycle.
- Both at 1 kHz, and the circuit runs at 1 kHz forever, at whatever amplitude the
  nonlinearity settles on.

The loop gain is written `T = A·β`, where `A` is the forward gain and `β` the fraction
returned (beware: `β` here is the feedback factor, not transistor current gain — the
letter is reused across the field and it is a reliable source of confusion).

## 2. Negative feedback does not prevent oscillation — it postpones it

This is the part worth being precise about, because the intuition "negative feedback is
stabilising" is true only up to a frequency.

- Negative feedback means the loop returns the signal **inverted**: 180° of phase at DC.
- Every pole in the loop adds up to 90° of lag as frequency rises past it. Real circuits
  have many poles: the device's own capacitance, the load, the wiring.
- Two poles are enough to add the remaining 180°. At that frequency the feedback arrives
  **in phase** while the gain may still be above one.

Positive feedback is therefore not a different circuit. **It is negative feedback at a
frequency where the phase has run out.**

The measurement of how far you are from that is **phase margin**: the number of degrees
of phase still available at the frequency where the loop gain has fallen to 1. A phase
margin of 0° is an oscillator, exactly.

| Phase margin | Damping (ζ) | Step-response overshoot | Behaviour |
|---|---|---|---|
| 30° | 0.27 | 42% | rings badly, marginal |
| 45° | 0.42 | 23% | rings, tolerable |
| 60° | 0.61 | 9% | comfortable |
| 75° | 1.0 | 0% | sluggish but clean |

*(Overshoot computed from the second-order relation, not quoted: `ζ = 0.61` gives
`exp(−πζ/√(1−ζ²)) = 8.8%`.)*

Aim for 45° minimum, 60° by preference. Below 45° the circuit will ring on every step and
may sing at a temperature you have not tested.

## 3. What actually sets the frequency

"Filter it so it settles on a frequency" is half the story, and the wrong half is worth
naming.

The frequency-selective network is **not** there to remove harmonics from the output.
Harmonics are generated *after* the network, by whatever limits the amplitude (§4). What
the network does is make the phase condition true at exactly one frequency and false
everywhere else.

That means the property that matters is not attenuation. It is **how fast the phase moves
through 360°** as frequency changes. A steep phase transition pins the frequency; a shallow
one lets any disturbance push it.

To first order, for a resonator of quality factor `Q`:

```
Δf / f₀  ≈  Δφ / (2Q)
```

A given amount of phase disturbance (noise, drift, a change in the amplifier's own delay)
moves the frequency by that much divided by twice the Q. So:

| Resonator | Q | Frequency stability, order of magnitude |
|---|---|---|
| RC network | ~1 | poor — percent-level, drifts with temperature and with the parts |
| LC tank | 10² – 10³ | good — but the inductor drifts and radiates |
| Quartz crystal | 10⁴ – 10⁶ | excellent — parts per million, and the reason clocks use them |

Q also sets phase noise: to first order, the noise floor of an oscillator improves with
`1/Q²`. A low-Q oscillator is not merely imprecise, it is noisy.

**The corollary people miss:** a wideband bandpass filter in the loop is a poor frequency
reference. Its phase slope near the centre frequency is shallow, so the circuit settles
near — not at — the centre, and wanders. Sharpness, not selectivity, is what you want.

## 4. The four requirements, in the order they bite

1. **A closed loop.** Some path from output back to input. Includes paths you did not
   draw: through the supply rail, through the ground return, through a shared load.
2. **Loop gain ≥ 1 at the intended frequency**, with margin — a few percent above one.
   Exactly one, and the circuit may never start: it has to amplify noise and transients
   up to operating amplitude, and exact unity amplifies nothing.
3. **Loop phase of 360° at that same frequency** (0°, if you prefer to think of the total
   as a full turn).
4. **A mechanism that reduces the gain to one at the operating amplitude.** A linear
   circuit has no amplitude. Gain above one grows the oscillation exponentially, and
   something must stop it.

Requirement 4 is the one that is usually left out of the textbook statement and is
responsible for most of what an oscillator sounds and looks like. The options:

- **Saturation / clipping.** The device runs out of voltage or current, gain collapses,
  the waveform flattens. Cheapest, and the reason simple oscillators are harmonic-rich.
- **Diode clipping** — a softer version of the same, with a defined threshold.
- **AGC** — rectify the output, filter it, and use it to reduce gain. The classic
  implementation is the incandescent lamp in the Wien-bridge oscillator (Hewlett-Packard's
  first product): the lamp's resistance rises with the current through it, which reduces
  the gain as the amplitude grows. It is a slow, thermal, self-correcting amplitude
  regulator, and it is why that circuit has low distortion.
- **A comparator with hysteresis.** The circuit stops being an amplifier at all: the
  amplitude is defined by the thresholds, and the output is a square wave. See §6.

## 5. Two ways to satisfy the same condition

### Feedback (the four-terminal view)

A gain block, and a network from its output back to its input.

- **Wien bridge:** the network passes one third of the signal with **0° of phase** at
  `f = 1/(2πRC)`. So the amplifier must be non-inverting (to keep 0°) with a gain of
  exactly 3. Verified: at `ωRC = 1` the network is `0.333 ∠0°`.
- **RC phase shift:** three RC sections, each contributing 60° of lag, total 180° at
  `f = 1/(2πRC√6)`, network gain `1/29`. So the amplifier must be **inverting** (another
  180°) with a gain of at least **29**. Verified: the three-section ladder's denominator
  `1 + 6sRC + 5(sRC)² + (sRC)³` is purely real and negative at `ωRC = √6`, giving `1/29`
  and exactly 180°.
- **LC (Colpitts, Hartley):** a tapped tank provides the phase inversion and the
  frequency selectivity in the same components. High Q, so the frequency is much better
  defined than either RC circuit.
- **Crystal (Pierce):** the crystal *is* the resonator, at Q in the 10⁴–10⁶ range, which
  is why a 10-cent crystal outperforms a carefully trimmed LC network.

### Negative resistance (the one-port view)

A resonator, and an active device presenting a **negative resistance** that cancels the
resonator's loss.

- The condition is `|−R| ≥ R_loss`, which is the same statement as loop gain ≥ 1 with the
  bookkeeping done at the terminals instead of around the loop.
- The amplitude grows until the device's negative resistance falls to exactly `R_loss` —
  the same amplitude-limiting requirement, expressed as a curve crossing.
- Colpitts, Clapp and Pierce are usually drawn this way above a few tens of MHz, where
  the loop formulation becomes awkward because the parasitics are part of the loop.

Both views are correct. Use the loop view when you are debugging an amplifier that should
not oscillate; use the one-port view when you are designing a resonator-driven source.

## 6. Relaxation: no resonator at all

An integrator (an RC) and a threshold with hysteresis. The capacitor charges until the
threshold trips, the output flips, the capacitor discharges, and the cycle repeats.

- The frequency is `1/(RC · ln(...))` — set by the RC time constant and the two
  thresholds, not by a resonance.
- The "filter" is the RC; its Q is about 0.5, so the frequency is only as stable as the
  components and the thresholds. Fine for a blinker, a beeper, or a PWM ramp; not fine
  for a clock.
- The phase condition is satisfied by the switching, not by a network — which is why this
  circuit works with one transistor, or a 555, and no inductor or crystal anywhere.
- Output is a square or triangle, rich in harmonics by construction. If you need a sine,
  this is the wrong family, and filtering the output will not change that.

## 7. When a circuit oscillates and should not

Almost always one of four causes:

1. **Too much phase lag where the gain is still above one.** A follower driving a
   capacitive load (cable, ADC input, long trace); an op-amp without enough compensation;
   a stage with a pole you did not count. Cures: a small series resistor at the output,
   smaller feedback resistors, a compensation capacitor, less bandwidth.
2. **A loop you did not draw.** Output current returning through the ground trace shared
   with the input; coupling through the supply rail; two stages too close together.
   Cures: decoupling at every stage, a star ground, physical separation, a ferrite.
3. **A load that changes the loop.** A capacitive load adds a pole; an inductive load adds
   a zero and a resonance. Test with the real load, not a resistor.
4. **A marginal design that is stable on the bench and not in the field.** Phase margin
   below 30° passes a room-temperature test and fails cold, or with a different batch of
   the same part.

Diagnosis order that works: note the frequency (MHz, far above your signal, suggests a
parasitic pole); touch a finger to the output (if it changes, it is coupling); add series
resistance (if it stops, it is a capacitive load); change the supply (if it changes, it is
decoupling).

## 8. Measuring it rather than guessing

- **Loop gain by injection.** Break the loop, inject a small signal, sweep frequency, and
  plot magnitude and phase of `T`. The frequency where `|T| = 1` is the one that matters;
  read the phase there. Beware: breaking the loop changes the DC operating point, so AC
  analysis in a simulator, or an injection network that holds DC (a large inductor or
  capacitor bridging the break), is usually necessary.
- **Step response as a proxy.** A clean step into the closed loop produces overshoot that
  maps to phase margin (§2 table). Faster than a network analyser and good enough to tell
  45° from 10°.
- **Cold-start test.** Power up from cold, at both temperature extremes. A marginal
  oscillator starts on some units and not others; one that will not start at −10 °C is a
  design fault, not a batch problem.
- **Amplitude check.** Measure the output amplitude and compare it with what the limiter
  should allow. If it is bigger than expected, the limiting mechanism is not the one you
  thought you designed.

## 9. Checklist for a circuit that must not oscillate

- List every loop, including the ones through supply and ground.
- For each: what is the gain at the frequency where the phase reaches 360°? If the gain
  is still above one there, it oscillates.
- What is the phase margin at the unity-gain frequency? Above 45°, preferably 60°.
- Is there an unintended low-frequency loop — a servo, an integrator, an AGC — that can
  wind up and release?
- What does the load do to the loop? Capacitive, inductive, long cable, another board?
- What happens at power-up and power-down? A transient is a valid start-up kick.
- Does it work at the temperature extremes and with the worst-case part?

A circuit that is not meant to oscillate should have a **reason** it cannot, and the
reason should be a number (a phase margin), not a hope.

---

## What is derived here and what is quoted

- Barkhausen's criterion and the phase-margin definition are standard results.
- The Wien network (`1/3 ∠0°` at `ωRC = 1`), the three-section RC ladder (`1/29` at
  `ωRC = √6`), and the phase-margin/overshoot table were computed for this document, not
  remembered.
- The `Q` figures are order-of-magnitude ranges; a quartz crystal's Q depends on the cut
  and the overtone, and an LC tank's on the inductor.
- `Δf/f ≈ Δφ/(2Q)` and the `1/Q²` noise scaling are first-order results, good enough to
  choose a resonator family and not to predict a phase-noise plot.

*Unlicense — public domain.*
