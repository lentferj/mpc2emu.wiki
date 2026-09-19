# §DRUMKEYFOLLOW — a confident 0.000 that the files refute


**Status:** finding WITHDRAWN 2026-09-04. Guard added; re-measurement needed.

The drum probe scored **confidence 0.000, "critical"** in the first E4XT
column. It was wrong, and the way it was wrong is the point.

**What the score said.** Confidence is `1 - max(penalty)`, and exactly one
penalty saturated: `keyfollow` = **15.93 dB** against a 9 dB tolerance. Every
other measure on the row was healthy — velocity RMS 0.78 dB, penalty 0.065. So
the score's claim was specifically *"the relative level balance between the 16
drums is not preserved by the conversion."*

**What the files say.** Both sides are perfectly uniform:

    all 16 zones, XPM source      zone.volume =   0.0        spread 0.00
    all 16 zones, converted E4B   zone.volume = -13.732056   spread 0.00

One identical offset on every zone (the velocity-pivot preset shift), and
`keyfollow` subtracts the median precisely so that a constant contributes
nothing. All 16 source samples are also already normalised to 0 dBFS. **There
is no per-drum balance for the conversion to get wrong**, so a 15.93 dB balance
error cannot be a conversion fault. This was checkable statically, in seconds,
and it settles the question that thirteen keys of hardware measurement did not.

**Mechanism: unknown, and the obvious guess is refuted.** Fast-decaying drums
should amplify any anchor misalignment between two independently-anchored rigs.
Correlation of |per-key deviation| against source decay rate: **r = -0.05**,
n = 13. No relationship. Not recorded as the cause.

**What is known about the input.** 34 % of the drum probe's source cells are
physically impossible — attack quieter than the same note 100 ms later, which a
decaying note cannot be — with apparent "decay rates" of 198-213 dB that are
all-zero attack windows. The keyfollow figure was computed from those cells.

**The guard.** `impossible_fraction()` measures the share of cells violating
that invariant; above `MAX_IMPOSSIBLE_FRAC = 0.20` the record sets
`level_unreliable` and **`keyfollow` is suppressed** rather than scored.
Keyfollow is a level measure and a misplaced anchor corrupts levels directly.

**The lesson, which is the [§NOISEFLOOR](NOISEFLOOR)/[§ANCHOR](ANCHOR) lesson one level up.** Every
prior instance was a number that meant something other than its name. This one
is worse: the input was *impossible* and the measure returned a plausible,
confident, specific, and completely wrong conclusion about a converter. A
measure with no guard on its own inputs will always prefer to answer. The
invariant that caught it came from k2kremote — *"the old numbers were not
noisy, they were impossible"* — and it is cheap enough to run on every record.

**Re-measure** with per-note onset detection rather than a per-capture anchor.
The lag varies with velocity (a quiet note crosses any threshold later than a
loud one, 24-118 ms measured on the K2000 rig), so one anchor per capture
cannot represent it.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
