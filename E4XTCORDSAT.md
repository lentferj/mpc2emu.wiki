# §E4XTCORDSAT — the velocity→filter saturation guard is unreachable


**Status:** diagnosed 2026-09-04, fix proposed, NOT applied.

Found by pulling on a flag from eosed: they read the bank's maximum
velocity→filter depth as **5329 cents** where I had briefed them **11,409**,
and asked whether the writer was "silently saturating rather than reporting".
The 11,409 was my own source-vs-stored slip ([§MATRIXALIGN](MATRIXALIGN)), but the question
underneath it was a good one and the answer is a real bug.

**The measurement.** `e4b_writer._cord()` guards both the filter-envelope and
the velocity→filter cord with `e4xt_cord_saturates()`. Requested depth against
written amount, for a velocity cord:

    base byte 92:   736 c -> 6.01     5054 c -> 29.69    11409 c -> 31.27
    base byte 193:  736 c -> 3.74     5054 c -> 11.89    11409 c -> 11.89

Doubling the request past 5 kc adds 4 % at base 92 and *nothing at all* at base
193 — and `e4xt_cord_saturates()` returns `False` at every one of those points.

**Why.** The signature is `(base_byte, amount, level_percent)`. There is no
`source_units`. A velocity source delivers `E4XT_VEL_SOURCE_UNITS = 2.08` units
at full velocity, so the detector under-estimates a velocity cord's reach by
2.08x:

    detector:  92 + 2.506·31.27         = 170.4  <  250   -> "not saturated"
    truth:     92 + 2.506·31.27·2.08    = 255.0  >  250   -> saturated

And it is unreachable rather than merely wrong: the detector cannot fire below
amount **63.0**, while `e4xt_cents_to_cord_amount` asymptotes at **31.3** from
that base. No input can make it fire. It is dead code shaped like a guard —
the same shape as the [§GATESUBJECT](GATESUBJECT) family, one level down: a check that runs,
returns cleanly, and was never able to answer the question it names.

**Consequence.** The re-saturation at `e4b_writer.py:1215` never applies to
velocity→filter cords. That guard exists because re-deriving the *smallest*
amount that saturates shrinks a third-party full-amount cord on every round
trip, and 36.5 % of nonzero filter depths in 60 real banks saturate. Velocity
cords have been outside it the whole time.

**Proposed fix.** Give `e4xt_cord_saturates()` a `source_units=1.0` parameter
and pass `E4XT_VEL_SOURCE_UNITS` from `_cord()`'s velocity call, mirroring how
`e4xt_cents_to_cord_amount` already takes it. One-line change on each side.
Do **not** widen `E4XT_FENV_SATURATION_BYTE` to paper over it — that constant
is measured (every saturated point in eosed's sweep predicts >=250.3, every
unsaturated one <=238.1) and is not the thing that is wrong.

**Open question that arithmetic cannot close.** Whether an amount of ~31 is
*audibly* right. The byte arithmetic says it reaches the ceiling and therefore
the same cutoff, which would make this a fidelity-of-representation bug rather
than an audible one — the sweep would be correct and only the stored number
misleading. Distinguishing those needs an E4XT measurement: write the same
requested depth as amount 31 and as amount 100 into two presets of one bank and
listen for a difference. That is a cheap addition to the next bank that crosses
to the machine, and it must not be guessed at from the model.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
