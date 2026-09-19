# §AKAILFOWAVE — LFO1WAVE was never read, every AKAI conversion assumed triangle (2026-08-31)


**The gap.** `akai_lfo_depth_to_pitch`'s RMS-to-one-sided-peak conversion
hardcoded `sqrt(3.0)` (the triangle-wave factor) regardless of the source
program's actual LFO1 shape, and program byte 97 (`LFO1WAVE`) was never
read at all. Flagged during the reference preset vibrato investigation as "real,
smaller effect, not fixed" (TODO.md) before being fixed tonight, in
parallel with the still-open depth-curve question.

**Confirmed not to move the reference preset.** s3ked's §46 (2026-08-12, live K2000R --
wrong machine name, that measurement is on the AKAI's own LFO1 via pitch
tracking of its output over one cycle) named three of four values from
their shape alone: 0=triangle, 1=sawtooth, 2=square. The fourth read as
real but unidentified by shape ("consistent with a sine or trapezoid, not
resolved" -- §46's own conclusion was to refuse to pick rather than
assume), until Jan named it directly from the S3000XL manual itself
(flitemedia.com S3000XL.PDF, page 80, 2026-08-31): **3=random**. the reference preset's
`LFO1WAVE` reads 0 -- triangle -- so the pre-existing hardcoded factor was
already correct for this specific program. The bug is real for any OTHER
program using 1/2/3: sawtooth happens to share triangle's `sqrt(3)` so it
was accidentally safe, but square's true factor is `1.0` against the
`sqrt(3)` every prior conversion used for it -- a 73% depth error in the
opposite direction (too much, not too little) from the reference preset's symptom.

**The fix, `models/common.py` `AKAI_LFO_WAVE_RMS_TO_PEAK`.** A byte->factor
table: 0/1 -> `sqrt(3)`, 2 -> `1.0`, 3 -> `sqrt(3)` again as an UNMEASURED
stand-in, not the source of truth this note originally claimed. A first
attempt derived the last one from a uniform-distribution assumption (a
sample-and-hold process whose held values are uniform has RMS = peak/
sqrt(3), same ratio as a triangle) -- proposed and WITHDRAWN the same
night, s3ked (2026-08-31): §46's own "time near centre" statistic is
self-calibrating, predicting and measuring ~0.33 for the two known
uniform/ramp shapes (triangle, sawtooth) and 0.0 for square, and it reads
0.16 for value 3 -- half the uniform prediction, so the generator is NOT
uniform, weighted toward the extremes somewhere between uniform (RMS/peak
0.577) and a sine's arcsine distribution (0.707). A higher RMS/peak ratio
than uniform means a LOWER real peak for the same measured RMS, so `sqrt(3)`
most likely OVER-estimates value 3's peak deviation -- the direction of the
error is known, the number is not, and it is left unchanged rather than
patched with a second guess. s3ked has offered a direct ten-minute
measurement (their rig is warm) whenever the random path matters to
something in flight; not run, because it does not touch the reference preset.
Any value outside 0-3 falls back to this same, now-honestly-provisional
factor -- a documented stand-in for anything truly unidentified, not a
claim about its real shape. `akai_lfo_depth_to_pitch` takes the byte as an
optional third argument; `None` (every call site before this fix, and any
future caller that doesn't have the byte) keeps the old triangle-only
behaviour exactly, so nothing already-shipped changes silently.

**Also carries the actual shape, not just a corrected number.** Both the
K2000 (`krz_writer.py` `_LFO_SHAPE`, byte-confirmed live 2026-06-17) and
E4B (`e4b_writer.py`) writers already accept `voice.lfo1_shape` from the
same triangle|sine|sawtooth|square|random|hemiquaver vocabulary, so
`AKAI_LFO1WAVE_TO_SHAPE` (`parsers/akai_s3000_parser.py`) maps the AKAI
byte straight onto it, including 3->`'random'` now that it has a name --
the K2000 has no true S&H LFO and already approximates any `'random'`
`lfo1_shape` with its own 8-step pattern (`_LFO_SHAPE`'s pre-existing
fallback, unrelated to this fix). A sawtooth, square, or random AKAI source
now writes the matching K2000 LFO, not a triangle carrying a depth number
corrected to compensate -- the audible shape matches, not just the RMS.

**Open, raised by Jan 2026-08-31 evening, not yet answered.** The K2000
side of `_LFO_SHAPE`'s 2026-06-17 probe only confirmed byte<->LCD-LABEL
correspondence (wheeling through values, reading what the panel calls each
one) -- it never measured what the K2000 actually *outputs* when it says
"Square" against the textbook RMS-to-peak ratios this fix assumes
(`sqrt(3)` triangle/sawtooth, `1.0` square). If the K2000's real shapes
deviate from ideal, that is an independent, unmeasured contributor to
write-side depth error, additive to whatever the CAL[22] byte-curve
question turns out to be. Asked of k2kremote, queued behind the current
clean-material sweep, not yet run.

**s3ked's attempted `random` (value 3) measurement, 2026-08-31 late:
FAILED ITS OWN CONTROLS, no factor obtained -- but confirms the manual's
naming a second, independent way.** They tried measuring RMS/max directly
off the AKAI's own LFO1 pitch centroid on a white-noise carrier and
included triangle and square as controls. Both controls came back wrong
(triangle's RMS/max measured 0.335 against a required 0.577; square 0.319
against a required 1.000), so the random figure alongside them (0.155) is
not usable -- correctly withheld rather than reported. Diagnosis: the LFO
signal itself is real and strong (a sharp spectral line at 8.25 Hz, 51x the
surrounding median for triangle) but a spectral centroid taken over a short
window of WHITE NOISE is itself a noisy estimator, and that noise inflates
the observed maximum far more than the RMS -- 1.7x for triangle, 3x for
square. Fixing it needs noise-floor subtraction in quadrature, fitting the
known waveform rather than reading its extremes, or working from the
amplitude distribution the way §46 did -- a design job, correctly deferred
rather than improvised into a number that would only coincidentally look
right.

**What DID survive, and it matters independently of the failed factor:**
triangle and square both show a strong, sharp spectral line exactly at the
LFO rate (51x and 14x the local median); value 3 shows none -- its energy
is scattered with no periodicity, the signature of an actually-random
process and not of any periodic waveform. So "random" is now confirmed
from the AUDIO side, independently of Jan finding the name in the manual.
`AKAI_LFO_WAVE_RMS_TO_PEAK[3]` stays exactly as documented: `sqrt(3)`, an
unmeasured stand-in, likely too high in a known direction. No code change
from this measurement -- it added evidence for the shape's identity, not
a number for its factor.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
