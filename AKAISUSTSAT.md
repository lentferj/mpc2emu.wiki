# §AKAISUSTSAT — the ENV2 product law is refuted: SUSTN2 saturates at or below 60 (2026-09-06)

> **This finding was withdrawn.** It is kept for the trace of how it was reached and why it failed; do not build on it.


**Measured by s3ked; this project's prediction was wrong.** §156's
`octaves = 0.002612 x SUSTN2 x depth` predicts 813 Hz against 7858 Hz for the
SUSTN2 60/99 pair — 3.3 octaves apart. The machine does not do it:

    state          k36 centroid / peak      k60 cen   k84 cen
    as found        217 Hz  -30.6            1019      2755      (SUSTN2 0, MODVFILT3 0)
    sus60 dep33     152 Hz  -21.6             875      2641
    sus99 dep33     153 Hz  -21.6             871      2737
    sus60 dep50     129 Hz  -16.7             757      2662
    sus99 dep50     129 Hz  -16.7             758      2539
    restored        219 Hz  -30.6             998      2744   (restore byte-identical)

60 and 99 are indistinguishable at both depths on all three keys. **Depth scales
normally** (33→50 gives +4.9 dB), so the depth term is live and the SUSTN2 term
saturates at or below 60.

### What to do about it

**Nothing yet, and specifically do not refit.** Two predictions have now failed
on this route in one day — one withdrawn for being ~3x too steep, this one
refuted outright — so the honest state is that **we have no working model of the
AKAI ENV2 filter route**, not that a constant needs adjusting. These five points
were chosen to falsify a prediction, not to span a range; they establish
saturation and would make a bad calibration set for anyone coming to them cold.

One decision does change: the two-byte alternative in [§AKAIENV2SUSTAIN](AKAIENV2SUSTAIN) wanted
`SUSTN2 60`. These data say 60 and 99 buy the same thing, so 60 is not a
compromise value there — it is already at the ceiling.

### Detector warning, and it generalises

**Centroid FALLS as the filter opens on this material** — 217 → 152 → 129 Hz
while the level RISES 13.9 dB. Opening a ~22 Hz corner on bass first admits the
fundamental, which then dominates the spectrum and pulls the centroid down.
**Level is the better detector; centroid is close to a reverse indicator here.**
Same family as the day's other traps: a detector that looks right, moves
plausibly, and measures something other than what its name says.

The `restore byte-identical: True` step is what makes the run quotable rather
than suggestive — without it, "as found" and "restored" landing at 219 vs 217 Hz
is just a plausible-looking bracket instead of a demonstrated return.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
