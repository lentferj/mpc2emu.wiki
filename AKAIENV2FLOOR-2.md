# §AKAIENV2FLOOR — where a downward ENV2 sweep actually stops (2026-09-08)


**Status: the inversion is FIXED; the floor itself is OPEN.** Procedure and
volume ready: `docs/re_procedures/akai_env2_downward_floor.md`.

`AKAI_ENV2_SWEEP_FLOOR_HZ = 100.0` bounds the downward sweep and its own comment
says it is almost certainly an artefact; `akai_filfrq_to_hz` is deliberately
unclamped down to ~7.6 Hz. **Nearly four octaves apart.**

That disagreement produced a sign inversion: `log2(base/floor)` goes negative
for any corner under the floor, `min()` selects it, and the leading minus turns
a downward sweep **upward** — FILFRQ 20 at depth −20 returned **+1951 cents**,
FILFRQ 0 returned **+4460**, sign flipping at FILFRQ 36. **29.4 % of real
library keygroups sit in the affected range.**

Fixed by clamping the headroom at zero, so corners below the floor now get **no
downward sweep at all** — under-sweeping rather than inverting, wrong by degree
rather than direction. Re-basing on the corner law's own bottom would deepen
every currently-bounded sweep, which no measurement supports.

**The measurement design, and why it is inverted:** do not start from a low
corner and ask how much further down it goes — at FILFRQ 20 the filter is shut
and the signal is gone before the question is asked. Start high, sweep down with
increasing depth, and find where descending stops.

**The trap that produced the constant** is the thing to meet first: normalising
each curve to its own 60–120 Hz band puts the 0 dB reference on the slope once
the corner drops below it, so every setting reads the same corner. It read
111.3 Hz identically for FILFRQ 0, 5, 10, 20 and 30. **A repeat of that mistake
reproduces the original number and looks like confirmation.**

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
