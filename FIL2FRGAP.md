# §FIL2FRGAP — filling the 45–64 hole in the filter-2 corner table


**FIRST: REPROCESS, DO NOT RE-MEASURE.** As of 2026-09-11 evening this section
is probably chasing an artefact — see TODO [§FIL2FRGAP](FIL2FRGAP). The `FIL2FR` 55 reading
was taken with a baseline window sitting 0.13 octaves below the corner, which
biases a corner high, and it is high by exactly the amount and in exactly the
direction that predicts. v2's captures still exist, so the decisive test is to
reprocess PRG 34 (`FIL2FR` 55, depth 0) with the corrected relative window. If it
returns near 218 Hz, this section closes with no bench time at all.

Only if it does NOT:

**Do not patch this with the single reading.** `FIL2FR` 55 = 264.7 Hz came out of
a depth-law capture, and s3ked flagged it rather than offering it as calibration.
One point cannot distinguish "the table is wrong at 55" from "the region has
structure the table averages over" — and the two call for different fixes.

**THE RUN AS ORIGINALLY FILED CANNOT BE MEASURED, AND WOULD HAVE RETURNED FOUR
UNDETERMINED NUMBERS AFTER A CARD CROSSING.** `FIL2FR` 48 puts the corner at
132.4 Hz with two harmonics beneath it; a baseline two octaves below lands at
33.1 Hz, under the saw's 55.125 Hz fundamental. **Bytes 48–60 are the emptiest
part of the table precisely because they are the hardest part of it to measure.**

**The fix, and it uses this parameter's own result: put every program at a shared
`MODVFLT2_3` offset of +8.** At ~230 cents/unit that is ×2.89, lifting a 132 Hz
corner to 383 Hz — into the band where a baseline has somewhere to stand.
Verified for all six bytes:

| `FIL2FR` | corner | at +8 | baseline 2 oct below | harmonics below corner |
|---|---|---|---|---|
| 45 | 106.9 | 309 | 77 Hz | 1 → 5 |
| 48 | 132.4 | 383 | 96 Hz | 2 → 6 |
| 52 | 176.1 | 510 | 127 Hz | 3 → 9 |
| 56 | 234.2 | 678 | 170 Hz | 4 → 12 |
| 60 | 311.6 | 902 | 226 Hz | 5 → 16 |
| 64 | 414.4 | 1199 | 300 Hz | 7 → 21 |

Every baseline clears the fundamental. **Because the offset is SHARED it cancels
exactly in the byte-to-byte intervals**, which is what the table needs, so the
depth law's own ±8 cents/unit uncertainty never enters. Anchor the chain to the
existing 45 and 64 values, which also makes those two a consistency check on the
table's own 45→64 interval. (s3ked's design, 2026-09-11; arithmetic verified
here.)

**PRGNUM BUDGET: this needs six programs and the card has four free** (57, 58,
59, 127). It requires recycling, most naturally `F2DEPTH`'s thirteen — but only
once s3ked confirms v3 need not be re-captured, since every result so far has
come from reprocessing existing captures rather than new ones.

**The measurement**: six programs, one keygroup each,
`FIL2FR` **45 / 48 / 52 / 56 / 60 / 64**, `FLT2MODE` 0, `FLT2Q` 0, filter 1 pinned open
(`FILFRQ` 99 — and note that asking for a wide `filter_cutoff` will instead make
the writer emit `LSI2_ON = 0` and switch filter 2 off entirely; pin it in a
post-patch). Plus the existing bracket points 45 and 64 re-read in the same
session, because a re-read is what makes the new points commensurable with the
old ones rather than merely adjacent to them.

The subject should be the `F2DEPTH` saw, deflattened against a both-filters-open
program, and read as the −3 dB corner — the same convention as the 2026-09-09
points, or the result cannot join them in one table.

**Then:** add the confirmed points to `AKAI_FIL2FR_MEASURED` as points, never as a
refitted curve. That table already carries the reason — the first run fitted one
exponential to five points and byte 20 falsified it at 46% high, past a falsifier
stated in advance. A gap this wide is exactly where a fit would hide the same
way.

**Expected impact when applied:** sources whose cutoff lands in 45–64 currently
get a corner up to ~18% low. That is a filter-2 corner error only; it does not
touch the `MODVFLT2_3` depth law, which is measured in cents against each
program's own depth-0 corner and so cancels any absolute table error.

**Before trusting the single point at all, check the §204 question.** A third law
gives 324 Hz at byte 55 and matches neither our table nor the new reading. s3ked
suspects §204 was fitted on a *resonant peak at high `FLT2Q`* while these are
−3 dB corners at `FLT2Q` 0, and §139 recorded exactly that kind of factor for
filter 1. **Suspected, not checked** — and if it is right, §204 should be labelled
with the feature it measures rather than silently disagreeing with two tables.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
