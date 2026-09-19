# §AKAIVFRREAD — the AKAI reader finally populates velocity->filter, gated by which assignable slot actually names velocity (2026-08-31)


Full writeup in `TODO.md` (the preset 4 v=40 entry); this heading exists
so the citation resolves and to record the two mistakes made building it,
since both are reusable lessons.

**The gap.** `writers/akai_s3000_writer.py:496` already documented, since an
unrelated 2026-08-25 writer-bug writeup, that "the AKAI reader does not
populate `velocity_to_filter_cents`" -- never turned into a read-side fix
until tonight. Root-caused to explain a real hardware symptom: `K_FREQ`
correctly drags a keygroup's filter down at low notes (already modeled),
and the AKAI compensates with a velocity-to-filter-frequency routing that
opens it back up at low velocity -- which this project's reader silently
read as zero, so the compensation never reached the K2000 output and low
notes on the affected patch came out closed instead of merely quiet.

**First mistake, caught before shipping (s3ked).** Keygroup bytes 151/152/
153 are NOT fixed "velocity/LFO2/env2" fields, despite this project's own
earlier [§AKAIVFR](AKAIVFR) write-up framing them that way. They are AMOUNTS for three
program-level ASSIGNABLE modulation-source slots (`MODSFILT1/2/3`, program
bytes 84/85/86, 15 possible sources each). Treating byte 151 as
unconditionally velocity would misattribute an LFO or envelope depth to
velocity on any program where the assignment differs. Fixed by reading the
assignable-source byte alongside the amount and gating on it
(`AKAI_MODSRC_VELOCITY = 5`, confirmed identically on two programs, the reference preset
and preset 4 -- may be this library's common template rather than a fixed
convention, so read per-program rather than assumed).

**Second mistake, caught by checking the output rather than trusting the
formula.** The derived cents span (from the writer's own `akai_velocity_filter`
law, `_AKAI_VELFILT_CENTS = 4.368` cents/depth-unit/velocity-unit) can run to
several octaves at the field's nominal scale -- [§AKAIVFR](AKAIVFR)'s own measurement
already says "most of the +-50 the field accepts is unusable" because the
corner saturates at the machine's own Hz floor/ceiling well before the
field's numerical limit. A first clamp attempt used `AKAI_FILTER_FLOOR_HZ`,
which is a documented alias for a DIFFERENT modulation path's floor (the
ENV2 sweep, 100 Hz) -- every keygroup on the test program sits below that,
so the clamp silently zeroed every result instead of bounding it. Fixed by
reading the filter's own true floor directly off `akai_filfrq_to_hz(0)`
(7.6 Hz) rather than a same-sounding constant scoped to something else.

**What is NOT fixed.** The clamp is symmetric (same magnitude up and down)
and centred on `filter_cutoff` as already read, which is the writer's own
PIVOT-adjusted value (velocity 64.56), not the true velocity-zero resting
corner -- recovering that split exactly is underdetermined without a second
independent measurement (documented in the parser's own comment). This is a
real, acknowledged approximation of where the sweep centres, not an exact
value; it recovers the right total swing where the field previously read
zero, which is the improvement that mattered for the symptom that motivated
it. Not yet hardware-confirmed end to end.

**Deliberately held back from the card, 2026-08-31 (s3ked's catch).** This
fix also fires on the reference preset -- same `MODSFILT1=velocity` assignment as
preset 4 -- at a real, non-subtle depth (`MODVFILT1=35` of a possible
±50, ~70%, on every keygroup, opening the filter strongly at high
velocity). the reference preset is the live subject of a concurrent, unrelated
investigation ([§KRZLFOPITCH](KRZLFOPITCH)'s low-byte vibrato-depth question, still open)
on the SAME card. Retransferring this fix now would change the reference preset's
filter character in the middle of that comparison -- exactly the shape of
confound that already cost hours once tonight (an earlier release-rate
investigation that turned out to be comparing against the wrong preset).
Built locally (`out_MXS3toKRZ_v3`) and verified, but NOT retransferred to
the card until the vibrato investigation concludes, specifically to avoid
that confound rather than by oversight.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
