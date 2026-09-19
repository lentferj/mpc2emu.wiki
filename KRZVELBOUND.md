# §KRZVELBOUND — a K2000 dynamic-mark boundary cannot resolve a note landing exactly on it (2026-08-30, HW-confirmed)


`_vel_byte()` (`writers/krz_writer.py`) packs a layer's velocity window into
two 0-7 "dynamic marks" (ppp...fff). An AKAI velocity-split layer with
lo_vel=100 computes, under the writer's own forward mapping, to exactly the
FIRST integer velocity of mark 6 — confirmed correct against the AKAI's own
inclusive zone-2 boundary by a separate spectral measurement (s3ked), so the
arithmetic was never in question.

**HW-confirmed the K2000 firmware itself cannot reliably resolve a note
played at that exact value.** k2kremote's own multi-velocity capture on the
built KRZ file found all 4 test notes completely silent at velocity 100
specifically, with both neighbours (99, 110) fully clean — a precise,
complete dropout at one value, not a partial boundary miss. Confirmed
surgically: nudging the live program's affected layer down one mark (6 -> 5)
via SysEx, with nothing else changed, took the same velocity-100 test from
0/4 to 4/4 sounded.

**Fix:** `lo_mark` now floors instead of rounds to nearest (`math.floor`
instead of `round`), and `hi_mark` mirrors with `math.ceil` — biasing every
velocity-split layer's boundary a few units away from the fragile mark edge
rather than depositing it exactly on one. `hi_mark`'s ceil() side is
untested on hardware (the confirmed case was the low edge) but follows from
the same mechanism by symmetry. Same general principle as this project's
key-zone and velocity-layer widening elsewhere: prefer a boundary a few
units too generous over one that can silently exclude the exact value it
was built to include.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
