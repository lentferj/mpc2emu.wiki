# §MATRIXKEYS — five keys, and why the aggregation rule had to change with them


**Status:** implemented 2026-09-04, tolerances provisional.

Until tonight every matrix record was **one key (60) at nine velocities**. Jan
asked how many keys we were capturing and proposed four to five octaves; he was
right, and the reason is sharper than "more coverage is better": a single key
measures the **velocity law** and says nothing whatever about the **keymap**.
Zone mapping, root-key handling, key-follow and the up-pitch ceiling all live
in the dimension we were not sampling.

The grid is now **keys 36/48/60/72/84 x velocities 1/16/32/48/64/80/96/112/127**,
45 notes per preset, captured **one file per key** — a 45-note capture is 90 s
for the comb anchor to fit at once, and a bad capture then costs one key rather
than a whole preset. The drum probe instead runs **keys 36-51 at 1/32/64/96/127**
(the kit has no velocity layers, so that grid maps it completely).

**The aggregation rule is the actual content of this note.**

> A mapping fault is LOCAL. A character fault is GLOBAL.

Fold local measures with **worst-case** and global ones with a **median**. Fold
everything with a median and five keys are close to worthless for the local
kind: one bad key in five does not move a median at all. Verified rather than
asserted — a synthetic hole-fill on key 84 alone:

    worst-case aggregation   confidence 0.0    (critical)
    median-only aggregation  confidence 0.733  (identical to a PERFECT row)

This is the drum-probe mistake repeating at a larger scale. That probe was
first scored on its median, and one substituted drum at 8.1 dB came back 0.83
"looks faithful" — a substituted drum being the whole reason the probe exists.
Adding keys to the pitched rows re-opens that hole unless the folding rule
changes at the same time, so it changed in the same commit.

**`e4b->krz` is the case this exists for.** All 10 zones sit above
`_KRZ_RATE_FLOOR = 24000`, and above a zone's ceiling the writer's hole-fill
plays a **neighbouring sample**, not silence. That is inaudible as a fault at
key 60, and should be loud at 72 and 84.

**New measures.** `worst_key_cents` / `worst_key_octave` / `worst_key_shape_db`
(local); `velocity_key_spread_db` — whether the velocity law is *key-dependent*,
which is the per-voice fault the mixed-swing source is in the matrix to expose;
`keyfollow_rms_db` — the level-vs-key profile with overall gain removed, so a
constant offset is not counted twice against the velocity measures.

**One tolerance deliberately NOT applied.** Median spectral `shape` stays a
diagnostic on pitched rows and is kept out of confidence. `TOL_SHAPE_DB = 3 dB`
was set for the drum probe, where a substituted drum is a huge distance; on
pitched material a legitimate E4XT-filter-vs-K2000-filter difference is a
couple of dB and is not a conversion fault. At a plausible 0.8 dB it dragged a
perfect row to 0.73 "worth a listen". Scoring an uncalibrated constant as a
penalty is the alarming-wording-at-benign-values trap; tonight's run is what
produces the distribution to fit a pitched tolerance against.

**Old single-key records rescore unchanged** (0.94 for the v4 reference row,
None for unmeasurable) — absent fields score nothing, so the rebuilt table can
be read beside the 2026-08-30 one without pretending the grids were the same.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
