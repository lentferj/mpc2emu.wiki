# §FECLAMP — a real difference, measured with a ruler that had hit its ceiling (2026-08-18)


**CONFIRM's filter-env pair came back contradicting the prediction, and the
contradiction is in the instrument.**

Prediction: `FE NEW` (depth 0.663) sweeps LESS than `FE OLD` (0.776).
Measured centroid excursion: **OLD 212 Hz, NEW 246 Hz** — NEW sweeps *more*,
with a run-to-run spread of 1–2 Hz. Seventeen times the noise, so the difference
is real.

### The tell is in the trajectories

```
FE OLD  541 522 525 545 585 685 670 520    peak 708
FE NEW  513 531 548 586 673 706 586 477    peak 709
```

**The peaks are 1 Hz apart across two different envelope depths.** That cannot be
right: we write `filter_env_amount × 127` as the Cord-05 depth, so OLD (byte 99)
should peak *higher* than NEW (byte 84), not identically.

**Something clamps the top — and once it does, excursion INVERTS with depth.**
Our filter env sustains at 0.2, so the resting cutoff sits at
`base + amount × 0.2`: a deeper envelope raises the **floor** while the peak
cannot move, and the measured excursion shrinks. That is exactly the observed
ordering.

### Which ceiling — not established, and not guessed

The tidy story is that the centroid saturates against the source's own
bandwidth. **It does not survive its own arithmetic**: the test tone (110 Hz,
harmonics 1..13, 1/h amplitudes) has an unfiltered centroid of ~450 Hz, and the
measured peaks are ~708. Resonance at 0.4 is probably lifting it. Candidates
remain the source content, the filter's own frequency ceiling, or the centroid
going insensitive once the corner sits above most of the energy.

### This is [§RULER](RULER)'s family

*A ruler that saturates against its source is measuring the source.* Recorded
after s3ked's `FILFRQ` law read 20–30 % high from a centroid, biased in **slope**
rather than offset. Their warning was explicit: any filter-frequency law derived
from a spectral summary is probably biased the same way. **We checked and
declared ourselves structurally clear because `corner_frequency()` measures a
−3 dB point — then built a listen test on a centroid anyway.**

### RESOLVED — the floor carried the signal, and the correction is NOT backwards

**eosed tested the clamp model against their existing captures. No new hardware
run was needed, because the model made a prediction the data could already
answer.** Floor taken from the settled sustain phase rather than the release
tail, three repeats each:

```
FE OLD  depth 0.776   peak 707.5 (spread 1.2)   floor 617.1 (spread 1.9)
FE NEW  depth 0.663   peak 709.5 (spread 0.6)   floor 554.3 (spread 2.5)
```

**Peaks differ by 2.0 Hz. Floors differ by 62.8 Hz.** The top is pinned; the
bottom carries everything — and **the floors order exactly as depth predicts**,
the deeper envelope resting *higher* at `base + amount × sustain`.

**The clamp is now quantified rather than inferred.** Solving the floor
difference for the modulation range gives ~2779 Hz per unit depth; that same
range predicts a **314 Hz** peak difference at `env = 1.0`.

```
predicted peak movement   314 Hz
actual peak movement        2 Hz      short by a factor of 157
```

**The ceiling swallowed 314 Hz of movement and returned 2.**

**So the −0.114 correction is NOT backwards.** "FE NEW sweeps more" was excursion
inverting under a pinned ceiling. The 34 Hz was real, the direction check was
worth running, and only the reading of it as *depth* was wrong.

**And the floor is a usable ruler now**: unclamped, 63 Hz of travel for 0.113 of
depth, ~2 Hz noise — signal-to-noise around 30, on captures that already exist.

### What this does and does not establish

- **Establishes:** the −0.114 shift reaches the audio, decisively. The
  "indistinguishable, therefore arithmetic housekeeping" branch is **closed**,
  and the KRZ-sourced A/B is worth building after all.
- **Establishes, after the floor analysis:** the direction. The correction is
  right. `FE NEW sweeps more` was an artefact of the clamped metric.

**The general form, and it cost two sessions to see:** *the apparatus answered a
question adjacent to the one being asked, and the answer looked clean.* Same as
the 4-second sustain hold, where a window shorter than the source manufactured a
null. eosed's own summary is the one to keep — **"I was measuring excursion
because excursion is what the metric produced, not because it was the right
quantity."**

What unlocked it was noticing that **two different depths produced an identical
ceiling**, which is not something the parameter can do. That number was in the
first report and was read as incidental.

### The rate law is CONFIRMED on a second dataset and a second source

**No hardware. eosed extracted decay times from the SUSLEVEL captures** — rate
byte 72 throughout — and tested each against `span / 27.9 dB/s` using that
preset's own measured span:

```
n = 11 usable points   mean meas/pred 0.951   sd 0.048   -> implied 26.5 dB/s
                                                            ENVSPAN gave 27.9
```

**Two experiments, two banks, two sources, one rate byte: 5% apart.** The
ENVSPAN result is not an artefact of that bank.

### The exclusions validate themselves, and this is the strongest part

The noise-floor and ceiling exclusions were chosen from the LEVEL data, before
any timing analysis. Ranked afterwards, **both groups fail in the direction
their exclusion predicts, on a measurement that knows nothing about them:**

```
bytes 64, 68, 72   meas/pred 0.607, 0.682, 0.753   run SHORT   noise floor
byte 120           meas/pred 1.624                 runs LONG   ceiling
usable band 80-116                    0.95 +/- 0.05
```

The floor cases **must** run short: the envelope decays into noise, so the
plateau reads too high, the span too small, the predicted time too long. The
trend is monotonic exactly as contamination predicts — 0.607, 0.682, 0.753, then
0.853 climbing out at byte 76. The ceiling case runs long for the mirror reason:
a tiny span measured at 10 ms resolution.

**The boundaries were not fitted to make the answer tidy** — they were set by one
kind of evidence and confirmed by another.

### The offered explanation for the 5% does NOT fit, and that is worth saying

eosed attributed the 0.951 to their estimator firing early: a threshold at 5% of
the linear distance above the plateau. **Computed, that mechanism predicts a
much larger and strongly span-dependent bias than the data shows:**

```
span 30 dB   model predicts ratio 0.730   measured 0.853
span  4 dB   model predicts ratio 0.937   measured 0.907
span-vs-ratio correlation: -0.452 (n=11), weak
```

The model spans 0.73-0.94 where the data spans 0.85-0.99, and the data is much
flatter than a threshold rule would make it. **So the direction is right and the
magnitude is wrong by a factor of three to five, and the residuals carry far
less span-dependence than the mechanism requires.**

Their conclusion — *do not quote 26.5 as a competing figure* — still stands, and
for a better reason than the one given: **the 5% is not explained**, rather than
explained by a known bias. Two independent measurements agreeing to 5% is the
result; attributing the remainder is not yet possible.

### The fix to the experiment — now optional

The floor already answers it. A rebuild with a lower base cutoff would give a
cleaner measurement *and* restore the peak as an independent check, which is
worth having, but the answer no longer waits on the card.

Re-run with the base cutoff low enough that the peak is nowhere near the ceiling,
**or** measure the −3 dB corner against a reference band rather than a centroid —
a transfer-function measurement rather than a spectral summary. `corner_frequency()`
already does the right thing, and [§RULER](RULER) records that its source-cancelling
`reference=` argument has never been passed at any call site.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
