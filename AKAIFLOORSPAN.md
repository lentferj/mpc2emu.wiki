# §AKAIFLOORSPAN — the corner floor cannot be reached by a source without a velocity sweep


Recorded so the next reader does not re-derive it. `akai_velocity_filter`
returns early when the requested velocity→filter span is zero:

    span_ct = vel_max_ct - vel_min_ct
    if not span_ct:
        return akai_filter_byte(cutoff_hz), 0, 0.0

The [§AKAICORNER](AKAICORNER) floor lives *after* that return, so it applies only to sources
that carry a velocity→filter routing. KRZ programs carry none — verified by
instrumenting the writer: 97 calls, `vel_min_ct == vel_max_ct == 0.0` on every
one — so KRZ→AKAI takes the early return and writes the raw resting corner.

`hi_key` is NOT the problem and neither is the `d_byte > 0` guard: the call site
passes `hi_key` correctly (values 56..127), and patching the guard out changes
nothing because the early return fires first.

**This is probably correct behaviour, not a bug.** The floor exists because a
velocity sweep can drag the corner below a fundamental the source never crossed;
with no sweep there is nothing to drag it, and a resting corner at 20.7 Hz is
what the source actually specifies. Raising it there would invent brightness.
The brightness those programs are missing belongs to [§AKAIENV2SUSTAIN](AKAIENV2SUSTAIN) above.

**Method note.** The first run of the guard-out test reported "no effect" from a
stale import and was briefly read as "`hi_key` must be None" — the opposite of
the truth. It was re-run with `__pycache__` cleared and the guard asserted in
the *loaded* function via `inspect.getsource` before the result was believed.
A patch that is not confirmed present in the running code is not a test of the
patch.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
