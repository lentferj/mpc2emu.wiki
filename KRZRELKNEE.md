# §KRZRELKNEE — the two-leg release wrote an upward "release" below the knee (2026-08-27)


Chasing an ear report on the [§CORPUSRT](CORPUSRT) release-rate fix ("the test EP on the K2000
still sounds like ~3s, not ~6s") led to a second, independent bug in
`writers/krz_writer.py::_fill_env`.

### The bug

The two-leg release shape (long fade to a 33% knee, then a short tail to
silence) was validated once, on AlphaPad #200 (2026-06-24), at a sustain
comfortably above 33%. Nothing guarded the case where **sustain itself sits
below the knee**. The key-tracked test EP's slow-release voices (AKAI source, voices 1-3 of
4) have `env.sustain = 0.033` (3.3%). Written literally:

    Dec1  5.1s -> 3%    (decay to sustain)
    Rel1  5.2s -> 33%   (release "fades" UP from 3% to 33%)
    Rel2  1.3s -> 0%    (then down to silence)

Rel1 asks the K2000 to *increase* level after note-off. A release only ever
decreases; this is not a smaller version of the intended release, it is a
request the hardware was never going to honour sensibly. Bench capture (note
65, 2s hold -- so note-off lands mid-decay, before the 5.1s decay stage
settles): the tail crashes to the noise floor by ~2.5-3s, matching neither
leg's own nominal duration. That is what read as "the release fix didn't
work" -- it was a second, unrelated defect wearing the first one's symptom.

### The fix

    if sus > _REL_KNEE_PCT:
        pairs_rel = [(rel * _REL1_TIME_FRAC, _REL_KNEE_PCT),
                    (rel * (1.0 - _REL1_TIME_FRAC), 0)]
    else:
        pairs_rel = [(rel, 0), (0.0, 0)]

The two-leg shape exists to avoid "holds too loud then collapses" when
sustain is high. That problem cannot occur when sustain is already below the
knee, so the fix is not a smaller knee -- it is dropping the knee and fading
straight from sustain to 0 over the full release time, monotonic by
construction. `test_krz_writer.py` / `test_krz_roundtrip.py` unaffected
(18/18) -- the high-sustain path is untouched.

### Confirmed, and what it exposed

Rebuilt the isolated voice (`SPACE_ISO2.KRZ`, `_decode_env` read back
directly: `Rel1 = (6.5s, 0)`, one clean leg) and re-captured on the bench with
a **7s hold** -- past the 5.1s decay stage, so release starts from a settled
sustain rather than mid-decay. The crash is gone: the tail is now a real,
gradual multi-second decline. But it does not match the intended
~15.3 dB/s / 6.5s law either -- see [§KRZLONGENVGRID](KRZLONGENVGRID), filed from this
capture. The shape bug is fixed and verified different on hardware; the
release-rate fix's own audible confirmation is still blocked on that.

Related: [[project_krz_program_re]] (envelope byte layout this patches),
TODO.md's [§CORPUSRT](CORPUSRT) (the release-rate law this was blocking a listen on).

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
