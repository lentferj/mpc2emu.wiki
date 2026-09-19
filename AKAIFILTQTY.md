# §AKAIFILTQTY — two AKAI filter laws that disagree, for a principled reason (2026-08-18, OPEN — DEFINITIONAL)


s3ked swept `FILFRQ` on a gate-verified 20 s white-noise source (CALNOISE PRGNUM
120) and took the −3 dB point of *filtered spectrum ÷ filter-open spectrum*, which
cancels source, rumble and rig response together:

```
FILFRQ   corner Hz   peak/median
    40      134          5963
    50      282          4548
    60      595          1586
    70     1195           458
    80     2518           106
    90     5493            20
    99       --             4     (reference)

Hz = 7.00 * exp(0.07381 * FILFRQ)     r2 0.99981, max error 2.6%
9.39 units per octave, 1.278 semitones per unit
```

**This reproduces §20 to three significant figures** (`6.998 * exp(0.07384 * x)`)
— and §20 was superseded by §54, which measured 111 Hz where this measures 134 at
FILFRQ 40 and argued §20 was wrong by 20–30% and growing.

**Neither is wrong. They measure different quantities.**

* **§54 measures the RESONANCE PEAK**: raise `FILQ`, difference against `FILQ 0`,
  and the peak sits at the pole frequency — the filter's own corner.
* **This measures the −3 dB point of the transfer function**, which for a damped
  multi-pole lowpass is a different frequency, and is closely related to what
  §20's centroid method was tracking. That is why it reproduces §20 rather than
  §54, and the agreement is *not* a vindication of §20's method.

**Which one our writer needs, decided rather than left open.** `akai_filter_byte()`
maps a **source instrument's stated cutoff** onto `FILFRQ`, and XPM, EXS24, SFZ and
the rest all express that as the filter's corner/pole. So the pole frequency is the
right quantity and **§54 remains the writer's law**. `akai_filter_byte()` is already
derived from the resonance peak, so it stays as it is. The −3 dB law would be the
right one for matching perceived brightness or a −3 dB spec, and for nothing we
currently convert.

### Two traps for anyone repeating the sweep

1. **`peak/median` is not an intruder detector on a filter sweep.** Closing a
   lowpass over noise raises peak-to-median *by construction* — it ran 5963 down
   to 4 as the filter opened, far above the ~500 watch-line agreed for ordinary
   captures. Below about `FILFRQ 60` the statistic says nothing about identity.
   The usable signature is that it must move **smoothly with the control**: a ramp
   is the filter, a step is a program answering.
2. **Below `FILFRQ 40` the readings flatten at ~90 Hz and that is the measurement
   floor, not the filter** — the corner drops under the rumble. Fitting those
   points yields a shallower law. Discard 0–30.

**Open:** whether the pole-vs-−3 dB gap is exactly what a damped multi-pole
response predicts. That is testable offline from the two laws plus a filter order,
and would turn a plausible explanation into a checked one. Until then this is
recorded as a definitional conflict, not a correction to either side.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
