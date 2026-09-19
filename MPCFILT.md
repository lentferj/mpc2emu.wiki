# §MPCFILT — MPC filter dropped at max cutoff (FIXED 2026-08-31)


`parsers/pgm_parser.py`, inside `_parse_mpc1000`, used to drop the filter
(`type=0`, discarding resonance and any filter-envelope modulation) whenever
an MPC1000-family pad's cutoff was fully open (`f1_freq >= 100`):
```python
# WAS -- gated the filter's existence on the cutoff position:
if f1_type in _PGM_FILTER_XPM and f1_freq < 100:
    voice.filter_type      = _PGM_FILTER_XPM[f1_type]
    voice.filter_cutoff    = nominal_knob_to_hz(f1_freq / 99.0)
    voice.filter_resonance = min(1.0, f1_res / 100.0)
else:
    voice.filter_type   = 0
    voice.filter_cutoff = 1.0
```
Fixed by dropping the `f1_freq < 100` condition -- the filter now exists
whenever `f1_type` names a real type, at any cutoff:
```python
if f1_type in _PGM_FILTER_XPM:
    voice.filter_type      = _PGM_FILTER_XPM[f1_type]
    voice.filter_cutoff    = nominal_knob_to_hz(f1_freq / 99.0)
    voice.filter_resonance = min(1.0, f1_res / 100.0)
else:
    voice.filter_type   = 0
    voice.filter_cutoff = 1.0
```
The note that first identified this (2026-07-24) proposed changing the
cutoff-knob divisor from `/99` to `/100` in the same patch, citing
ConvertWithMoss `c7b9641`. That detail is now stale on its own terms: the
code has since moved through `nominal_knob_to_hz(f1_freq / 99.0)` (the
2026-08-25 "route unmeasured knobs through a named function" change), and
`/99` is the divisor every other call site in this project already uses for
the same knob -- changing it here alone, on the strength of a two-month-old
note, would have made this one field inconsistent with its neighbours for
no measured reason. Left as `/99.0`; the cutoff-scale question is
independent of this bug and not addressed by this fix.

`parsers/xpm_parser.py` was checked for the same "cutoff gates the filter's
existence" pattern -- its MPC 2.x/3.x path constructs `filt_type` from
`FilterType` directly, never conditioned on the cutoff value, so it does not
have this bug and needed no change.

**Tests**, `tests/test_pgm_parser.py` (new file -- `pgm_parser` had no
dedicated unit tests before this): a synthetic single-pad `.pgm` built
directly against the byte layout documented in the module's own docstring
(no real corpus file used, to avoid embedding commercial sample-library
content in a tracked test fixture). Three cases -- filter at a middle
cutoff, filter at fully-open cutoff (the bug), and `filter_type=0`
explicitly requested (confirms the fix is about the cutoff gate, not about
ignoring the type field). The fully-open case confirmed to fail with the
fix reverted.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
