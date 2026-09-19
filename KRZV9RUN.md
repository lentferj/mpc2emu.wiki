# §KRZV9RUN — the K2000 verification of MX9, and what each fix did


**Measured by `k2kremote`, 2026-09-06**, MX8V501 (MATRIX5) against MX9MPCKR
(MATRIX6), eleven programs matched by name.

    ceiling fix        WORKS, and CORRECTLY   k84 -75.74 -> -2.99 dBFS
    drum-program flag  WORKS                  P001 plays on ch9, 45/45
    headroom fix       not visible as LEVEL   +0.17 dB median = rig offset
    wrong sample       NOT fixed, RELOCATED   keys 59-63 -> keys 70-74

### The ceiling fix is confirmed as correct, not merely audible

The partial ladder across keys 80-91 steps **+1.00 semitone** throughout (two
apparent jumps at 82/83 are the estimator picking an octave-up partial; halved
they give +1.00 and +0.94). k84 sits mid-ladder at the right pitch and a level
in line with its neighbours. Layer `HiKey` moved **83 → 95**, exactly one
octave.

**Coverage stopping at 95 is physics, not a clamp.** The top sample is root 71
at 24 kHz, and +24 semitones IS key 95 under the 96 kHz ceiling — the writer's
bound and the measured ceiling meet exactly.

### The headroom fix: NO measurable effect in this data, level or spectral

This side predicted "many programs should move slightly" from 11 % → 90 % at
44.1 kHz. **Nothing moved: +0.17 dB median over 66 cells, which is the rig's own
inter-session offset.** Retaining sample rate buys BANDWIDTH, not level, and a
level grid cannot see it — **the prediction named the wrong observable.**

A spectral re-analysis of the same grid (25 one-third-octave bands were already
recorded) at first appeared to find it: two programs gaining **~7 dB** of
high-frequency tilt, seven flat. **That result is RETRACTED.** Broken down per
key it evaporates:

    P003 k36 +21.86  k48 +0.04  k60 +0.03  k72 +0.02  k84 +13.75
    P000 k36  +1.08  k48 +6.80  k60 +10.77 k72 +9.45  k84  +8.20

`P003` is **+0.02 to +0.04 dB on three of five keys** — its +7.14 is
two outlier keys averaged with three nulls. `P000` is the quiet program:
its raw band deltas at k60 run −52.9, +33.2, −24.6, +32.1, +16.1, −16.4 dB,
which is not spectrum but noise realisation near the floor.

**What a real null looks like, same program and key, all 25 bands:**

    +0.2 +0.2 +0.2 +0.2 +0.2 +0.2 +0.2 +0.2 +0.2 +0.2 +0.2 +0.2 +0.2
    +0.1 +0.1 +0.1 +0.1 +0.1 +0.0 +0.1 +0.2 +0.4 +0.4 -0.1 -0.0

**So: no measurable spectral effect of the headroom fix in this data**, and the
file side agrees — a tilt computed on the stored samples of both banks also
says nothing (it put the two "gainers" 2 dB the *other* way).

### A hypothesis invented to reconcile a discrepancy that did not exist

While the +7 stood, this side proposed that the K2000's **pitch interpolator**
explained it: the hardware measures playback, the file measures storage, and a
machine pitching a 35960 Hz sample interpolates harder than one pitching 44100.
It fitted every row.

**It is withdrawn, because there is nothing to explain.** Once the +7 is gone,
hardware and file agree on "nothing" and the interpolator is a mechanism for a
gap that closed. **Two measurements disagreeing is a reason to re-measure before
it is a reason to theorise** — the theory arrived first here, and it was
persuasive precisely because it reconciled both numbers.

**Two file-side checks had already failed to support the +7 and should have
weighed more:** ten of eleven programs were 100 % downsampled in MATRIX5 so
"hardest downsampled" separated nothing; and four programs shared an identical
+0.29-octave change while two "gained" 7 dB and two gained nothing. A third
test — byte-identical zone geometry across those four, with the most heavily
pitched program of all gaining nothing — failed the same way.

**Three failed predictions on the same claim is the measurement, not the
predictions.**

### The aggregate that would have been wrong

The set-wide mean tilt is **+1.33 dB, t = 2.5** — which reads as "the fix adds
1.3 dB of HF across the set". **The median over the same 56 cells is +0.01 dB
and only 28 of 56 are positive.** The mean is entirely the two programs. Caught
by `k2kremote` in their own data before it was reported: *a plausible aggregate
over a bimodal set, named after a property the set does not have.*

### A permanent blind spot in a level-and-pitch rig

Key 85 measures **right pitch, right level, wrong sample** — the hole-fill
covers it with sample 321 where 319 belongs. **Every check that rig can make
passes it.** Catching it needs a timbre comparison against the source.

**So "k85 clean" must never be quoted as evidence the zone-drop is harmless.**
This is a limitation by construction, not a gap in one run.

### RETRACTED: the three odd keys, and the repeatability bound behind them

`P006` k88, `P003` k36 and k84 were recorded here as an
unexplained pattern. **All three fail to reproduce.** Re-measured with their
neighbours, three repeats, under the same CC7=60 attenuation as the original
pass:

    P006 k86 -21.37  k87 -22.28  k88 -21.91  k89 -23.27  k90 -23.91
      original pass:  k87 -21.32  k88 -30.22  k89 -23.24

    P003 k35 -35.80  k36 -36.00  k37 -35.90
         k83 -36.20  k84 -35.93  k85 -35.96

**k88 reads −21.91 where it read −30.22. The 8 dB dip is gone.** The other two
sit within 0.2 dB of their neighbours, sd 0.03-0.11 dB across three repeats.

### The bound that was wrong, and it governs every single-cell claim

§49 measured this rig's repeatability at **0.004 dB back-to-back — on a
SUSTAINED SINE, one program.** On real multisampled material a single note
occasionally deviates by several dB: k88 was **8 dB off in one capture and
identical to its neighbours in the next three.** Typical repeatability is still
good (sd 0.03-0.78 dB over fifteen re-measures) — **the excursions are rare and
large, which is the worst possible combination for a grid that measures each
cell once.**

**So a single-cell difference on this material is not a finding until it
repeats.** Retroactively that covers:

* **k88, and `P003` k36 / k84** — one capture each, all retracted
* the **+2.70 dB "control move"** on `P006` k72 from 2026-09-05, already
  described as inside that note's own spread across six runs — now with a
  mechanism rather than an observation
* **the whole +7.14 dB "HF gain"**: two outlier keys out of five, each measured
  once. That retraction is now fully accounted for — not a bimodal program, just
  two bad cells.

### Consequence for how grids are run and reported

**Measure each cell twice and keep both**, or at minimum re-measure any cell
that stands out before reporting it. The cost is one extra pass. The cost of not
doing it, on 2026-09-06, was an afternoon across two sessions and two flukes
entering these notes as findings.

**And for the confidence table: a per-cell number from a single capture must not
be quoted as a per-cell result.** Report per-program aggregates with the number
of measurements behind them, and mark anything resting on one capture as such.

### What stands from the run

    ceiling fix        WORKS, and correctly    k84 right pitch, right level
    drum-program flag  WORKS                   P001 on ch9, 45/45
    headroom fix       NO measurable effect    level or spectrum
    wrong sample       moved, now fixed 1e5e338 (needs a card write to verify)
    key 85             invisible to this rig by construction


---

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
