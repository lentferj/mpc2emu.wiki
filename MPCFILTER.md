# §MPCFILTER — the MPC filter section, measured (SETTLED 2026-09-01, hardware)


Every constant this project applied to an MPC filter was an **E4XT**
measurement standing in for one nobody had taken. All of them are now measured
on Jan's MPC One, in one bench session, against a program he built and stepped
by hand.

| | was | measured |
|---|---|---|
| cutoff curve, classic XML path | `nominal_knob_to_hz` (unmeasured) | `21.377·728^knob` |
| velocity → filter, full depth | 9,120 cents (E4XT) | **11,409** |
| filter envelope, full depth | 4,383 cents (E4XT) | **11,409** |
| resonance, Low 2 | 25.51 dB, linear (E4XT) | `0.15 + 18.21·res^0.502` |
| resonance, MPC LP | 25.51 dB, linear (E4XT) | `2.15 + 20.54·res^0.390` |
| KB>FLT at max | 1.000 oct/oct (assumed) | **0.945** |

### One law for filter-frequency modulation

Every filter-frequency destination adds in **knob units at full efficiency**,
so full depth sweeps the entire cutoff knob range. Measured three ways:

```
  velocity -> filter      11409 cents   (efficiency 1.008 against nominal)
  filter envelope Depth 64  11394
  filter envelope Depth 96  11485
  the knob range itself    11409
```

Spread 0.8 %. The third point was not ceremony: Depth 127 saturates the
analysis, so two points plus a saturated endpoint is a line by definition. The
AKAI tremolo had already shown what assuming linearity in the second variable
costs — a flat constant fitted at one depth was 9.9× wrong at the other end.

**The envelope error was the largest single defect found:** 4,383 against
11,409 is 2.60×, on the **41.6 %** of real keygroups that use a filter
envelope. Those have all been converting at 38 % of their true sweep.

### The cutoff curve belongs to the engine, not the file format

[§MPCCUTOFF](MPCCUTOFF)'s curve was applied only when `is_mpc3`, with classic XML sent
through the unmeasured nominal scale. **That split was drawn on the wrong
axis.** The curve is a property of the filter, and a classic XPM played on a
modern MPC runs through the same legacy keygroup engine [§MPCCUTOFF](MPCCUTOFF) was
measured on. Confirmed directly here — legacy mode, velocity and envelope out
of circuit, two knob positions reading back within **0.8 %**:

```
  knob 32/127 = 0.2520   measured 111.0 Hz -> implied knob 0.2499  (-0.8 %)
  knob 95/127 = 0.7480   measured 2862.6 Hz -> implied knob 0.7431  (-0.7 %)
```

The local corpus is 6,079 classic XPMs, so this was not a corner case.

### Three filter types, and what they share

- **Low 2** (35 % of keygroups) — 12 dB/oct, the reference.
- **MPC LP** (31 %) — the MPC3000 emulation, also 12 dB/oct, and **on the same
  cutoff curve to under 1 %**. But a different voicing: ~2 dB more energy in
  the octave above the corner and a faster fall beyond, and a **different
  resonance law in all three terms**.
- **Low 4** (2.4 %) — genuinely 24 dB/oct (measured directly off the spectrum
  at −23.8 / −22.9 dB per octave). Consistent with the shared curve to ~10 %;
  three 24 dB/oct topologies fit about equally (2.0–2.2 dB residual), so the
  absolute corner is model-dependent by ±8 % and no departure can be claimed.
  The **ratio** between two knob settings is topology-independent and gives
  16.4–16.6 against a predicted 14.9 — a hint of being ~10 % steeper, recorded
  as a hint.

### MPC LP is not neutral at resonance 0

It carries **+2.15 dB** of inherent resonant peak where Low 2 measures +0.15.
Character of the emulation, not an offset error. A resonance-0 MPC LP patch
converted at resonance 0 loses a bump it actually has.

Resonance also **moves the corner**: 184.6 → 213.9 Hz across the range on both
filters, about 2.5 semitones.

`RESONANCE_FULL_DB`'s own note said the blocker for putting every parser on the
shared peak-height scale was "knowing each machine's peak-height range, which
only the AKAI and the E4XT currently have measured". The MPC now has it, and
`xpm_parser` joins them instead of normalising by its own dial.

### Method notes worth more than the constants

**Do not take a −3 dB crossing.** `hw_measure.corner_frequency` is accurate to
0.3 % on synthetic ideal 2-pole data and reads **~25 % low on real spectra**.
It was caught only because [§MPCCUTOFF](MPCCUTOFF) disagreed, and it had already produced a
confident law over six points that were all the reference band's edge. Fit the
whole curve with a pole model instead.

**Exclude bins that have reached the noise floor.** A 4-pole hits the floor
four times sooner than a 2-pole, so a fixed upper bound that is harmless at
12 dB/oct poisons the fit at 24 — the model is asked to reproduce a flat floor
with a falling curve. First attempt returned 13,366 Hz for a 220 Hz corner.

**`anchor_offset` fails on any wide-dynamic-range sweep.** It thresholds at 5 %
of the loudest note, so a closing filter's quiet end falls below the threshold
and every analysis window slides. It read as "velocity does nothing" on a
correctly configured program. Use a comb grid search over the whole schedule
and print the offset beside `LEAD_IN`.

**A gate that fires on correct data is worse than no gate.** The
constant-corner check (three identical corners = the band edge, not a filter)
was right for velocity sweeps and wrong for a deliberate velocity-off run. It
is now mode-aware.

**Two points beat one when a model is ambiguous.** Low 4's absolute corner
depends on which 24 dB/oct topology you assume; the *ratio* between two knob
settings does not, because the same unknown factor appears at both and
cancels. Jan pushed for the second point after a single-point result; he was
right.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
