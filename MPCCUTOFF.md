# §MPCCUTOFF — the MPC 3 cutoff knob, measured (SETTLED 2026-08-03, hardware)


`filterCutoff` is a normalised knob, not a frequency, and the JSON carries no
Hz anywhere. Measured directly on an **MPC One running 3.9.0.31**, driven over
MIDI with audio captured through the bench rig:

```
f(c) = 21.377 * 728.0^c        c = the stored 0-1 value
f(n) = 21.377 * 1.05326^n      n = the UI knob 0..127
```

**21.4 Hz .. 15.6 kHz, 9.51 octaves, 0.898 semitones per step.**

### Measurement

**ENGINE MODE: LEGACY** — added 2026-09-01, and it was missing rather than
implied. The note recorded the *firmware* (3.9.0.31) but not which keygroup
engine was in use, and on a 3.9 machine that is a real fork: 3.9 keygroups have
**two filters, routable in serial or parallel**, while legacy keygroups have
one. Jan's rule for this bench is that anything not noted was legacy, and the
fitted slopes below (−11.6 / −12.5 / −11.8 dB per octave, i.e. a single 2-pole)
confirm it independently — two filters in series would have read ~24 dB/oct.

Recording it because the omission cost an hour on 2026-09-01: a velocity→filter
measurement taken in legacy mode was compared against this curve and the
agreement was written up as a *cross-engine* result, then withdrawn, then
reinstated once Jan confirmed both runs were the same engine. The measurement
was never in doubt; the scope condition was. **A measured law needs its
conditions stated even when they were obvious to whoever ran it** — this is the
same discipline as the K2000 resonance law being explicitly scoped to
`2POLE LOWPASS` and `4POLE LOPASS W/SEP` and no other algorithm.

White noise through a single keygroup, Filter 1 set to **Low2**, resonance 0,
filter-envelope amount 0. One recording per knob position; each spectrum is
divided by a reference take at knob 127 (which cancels the noise sample's own
shape *and* the interface response), then a 2-pole response is fitted to the
result.

| knob | measured | fitted | err |
|------|----------|--------|-----|
| 32 | 112.1 Hz | 112.5 | +0.3% |
| 48 | 260.9 Hz | 258.0 | −1.1% |
| 64 | 592.5 Hz | 591.9 | −0.1% |
| 79 | 1285.8 Hz | 1289.2 | +0.3% |
| 88 | 2053.2 Hz | 2056.6 | +0.2% |
| 95 | 2933.6 Hz | 2957.4 | +0.8% |
| 111 | 6630.3 Hz | 6784.1 | +2.3% |
| 119 | 10553.9 Hz | 10275.0 | −2.6% |

Knob **88 was predicted at 2035 Hz before it was measured** and came back at
2053 (+0.9%), so the law predicts rather than merely interpolating.

Two by-products: the fitted slope came out at −11.6 / −12.5 / −11.8 dB per
octave, independently confirming **Low2 is a true 2-pole**; and `filterBlend:
0.5` was shown *not* to pass a dry path — closing the filter drops the output
21.7 dB, so the blend does not leak unfiltered signal into the measurement.

### What it replaces

`parsers/xpm_parser.py` passed the raw knob straight into `filter_cutoff`,
which is contractually a position on the E4B 57 Hz–20 kHz exponential. That
made MPC-sourced filters roughly **2× too bright**. The parser now converts
knob → Hz → `hz_to_e4b_cutoff`, the same route every Hz-aware parser uses.

Both prior candidates were wrong: ConvertWithMoss's [§CUTOFFKNOB](CUTOFFKNOB) by 2–6× (worst
at the top), our own pass-through by 1.4–2.9× (worst at the bottom).

### Not settled

**Knob 127 itself.** The law extrapolates to 15.6 kHz; measuring it against a
filter-off reference gives ~23 kHz with a 20–31 kHz confidence band. The whole
measurement rests on 0.96 dB of droop, so it constrains little. Left as
extrapolated — it is above the E4XT's 20 kHz ceiling and clamps anyway.

**MPC 2.x.** This curve was measured on 3.9.0.31 only. The XML path keeps its
historical pass-through until someone measures a 2.x unit the same way.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
