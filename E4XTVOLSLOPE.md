# §E4XTVOLSLOPE — the volume law's linear term looks ~2.5% high (four points, NOT a refit)


**Status: an observation with a consistent sign, deliberately NOT acted on.**

Measuring the double-trim fix pre/post gives, for each preset, the rise produced
by removing one trim of a known byte value. Against `_E4XT_VOL_C1 = 0.76732`:

    byte   predicted   observed   delta    implied linear coeff   row
    -16      12.34      12.20     -0.14         0.7586             S3 P004
    -16      12.34      12.00     -0.34         0.7461             S1, six presets
    -20      15.44      14.87     -0.57         0.7386
    -39      30.30      29.59     -0.71         0.7491
    -43      33.45      32.60     -0.85         0.7476

**THE REPLICATION IS THE USEFUL PART, not the fifth point.** Byte −16 measured
twice on different source material gives 12.20 and 12.00 — **0.20 dB apart and
both below the law**. So there is material-dependent scatter of roughly ±1.3%
sitting on top of a systematic of about −2.5% in the linear term, and the two are
now separable where four points could not separate them. Five measurements, same
sign every time, two of them independent at one byte value.

**That is enough to justify a re-derivation on calibration material** — and still
not enough for anyone to apply 0.748 as a correction, which would be taking a
number from a by-product rather than from an experiment.

**Same sign at every value and the delta grows with the byte**, so it is a slope
error rather than a constant offset. Backing out the linear coefficient with the
quadratic term held fixed gives 0.739–0.759, mean ≈ 0.7485, against the law's
0.76732 — about 2.5% high.

**Why this is not a refit and must not be used as one** (eosed's own framing,
recorded because it is the right one): the four values are **two clusters of
two**, not four independent points; the −29 case is unobservable on that grid
because the voice lies above key 84; and §83's law was fitted against a dedicated
calibration sweep whose conditions this measurement does not reproduce. §83
states ±0.46 dB to byte −60, and these sit just outside it.

**What would settle it:** a re-derivation on calibration material with headroom,
not an adjustment applied to the shipping law from matrix captures.

**S1-E4 does not extend the range — all six of its trims are −16**, the same byte
as two S3 presets. It is still worth running as an **independent replication of
−16 on different source material**: if S1's presets land near 12.20 the deviation
is a property of the LAW; if they land elsewhere it is a property of the
MATERIAL, and the systematic dissolves. Four points from two rows cannot separate
those, and that is the question S1 answers for free.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
