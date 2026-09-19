# §E4BTREMOLO — the E4B writer has no LFO→AmpVol cord (filed 2026-09-14, RESOLVED 2026-09-17)


**RESOLVED 2026-09-17 — see [§MPCLFOAMP](MPCLFOAMP) for what was built, and read this
note for what it got right and wrong.** Both decisions it listed as
blocking were answered by measurement: the source is `Lfo1~` (0x60), and
the swing's placement turned out to be a property of the SOURCE machine
rather than of EOS — so the question this note framed as "where does the
swing sit" had a different answer for each input format, which is why it
could not be settled once for the writer.

**What is missing.** `writers/e4b_writer.py`'s `_extra_cords` list writes
LFO1→Pitch, LFO1→Filter-Freq, LFO1→Filter-Q, LFO1→AmpPan and the LFO2
equivalents. There is no AmpVol destination in it, and `voice.lfo1_to_volume` /
`voice.lfo2_to_volume` are never read on the E4B path. The KRZ writer reads both
(`krz_writer.py:2286-2287`), so the model carries the data and only this writer
drops it.

**Why it was invisible.** `E4B_LFO_VOLUME_FULL_DB` exists and is documented as
the constant that sets the depth, which reads as "implemented but uncalibrated".
It is neither — nothing imports it. A constant can be wired to nothing and still
look maintained, which is why the provenance audit found this and three months of
envelope work did not.

**What has to be decided before it can be written.**

1. **Which cord source.** `Lfo1~` (0x60, id 96) is bipolar; `Lfo1+` (id 97) is
   unipolar. At the same amount they differ by a factor of two in peak-to-trough,
   so the constant is meaningless until the source is fixed. We write neither
   today, so this is a free choice rather than a migration.
2. **Where the swing sits relative to the unmodulated level.** If the peak rises
   above it, a zone already near full scale can clip and the writer must reserve
   depth/2 of headroom. `lfo_volume_depth_to_amount` asserted the downward-only
   reading from 2026-07-28 until 2026-09-01, when the assertion was found to rest
   on nothing.

**The measurement** (eosed, E4XT, in progress 2026-09-14): one cord at full
amount, slow rate, reporting trough and peak each relative to the unmodulated
sustain level as well as their difference, for both sources separately. Two known
biases both push the measured depth LOW and must be guarded rather than assumed
away — an envelope tracker whose window is not short against the LFO period
flattens the extremes toward the mean, and a noise floor adds power to the trough.
Report the LFO period and cycles-per-window alongside the depth, and quote a lower
bound when the trough is within 15 dB of the floor.

**Then the code change** is a new entry in `_extra_cords` plus whatever headroom
reservation (2) turns out to require, with `E4B_LFO_VOLUME_FULL_DB` finally
carrying a measured value and a citation instead of `UNMEASURED`.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
