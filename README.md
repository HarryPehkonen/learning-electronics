# learning-electronics

Notes from relearning electronics at the bench rather than from a textbook — the things
I had to work out for myself, written down so the next pass starts further along.

## Contents

- [**TRANSISTOR_FUNCTIONS.md**](TRANSISTOR_FUNCTIONS.md) — twelve non-oscillating
  transistor primitives, from single-device behaviours to two-transistor building
  blocks, plus the wider catalogue of things a transistor can do that are not
  amplification: switching, buffering, mirroring, comparing, latching, clamping,
  limiting, rectifying, computing, and protecting. Ends with what turns any of them
  into an oscillator, and why that matters.

- [**OSCILLATION.md**](OSCILLATION.md) — what makes a circuit oscillate (loop gain ≥ 1
  *and* 360° of phase, at the same frequency), why negative feedback only postpones it,
  what the phase margin actually measures, why the feedback network's Q rather than its
  selectivity sets the frequency, and what to measure before trusting a circuit not to
  oscillate.

## Why these two sit together

Every element in the first file is a way of making a circuit *hold* something: a current,
a voltage, a state. The second file is the condition under which all of them stop holding
it. The listing is the vocabulary; the oscillation note is the boundary.

## Reading it

Every entry is meant to answer three questions: what does it do, how does the device
do it, and what is the trap. The traps are the reason the file exists — the topologies
are in every textbook, but the ways they fail quietly are usually learned the expensive
way.

Where a number appears (a drop, a drift, a `β` range), it is a real datasheet figure or
a standard approximation, not a remembered rule of thumb. Where two devices differ, the
note says so instead of pretending the BJT and the MOSFET are interchangeable.

## License

[Unlicense](LICENSE) — public domain. Take it, correct it, use it.
