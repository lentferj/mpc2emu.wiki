# §NYQUISTNULL — an under-sampled envelope and a dead destination give the same null

> **This finding was withdrawn.** It is kept for the trace of how it was reached and why it failed; do not build on it.


A pan or level measurement stepped at 50 ms samples at 20 Hz, so its Nyquist is
10 Hz. **An 11.47 Hz LFO aliases to about 8.5 Hz and can read as a slow wander or
as almost no swing at all** — which is indistinguishable from a modulation route
that does not carry.

This bit in both directions on 2026-09-06. The E4XT `AmpPan` probe resolved a
~3 Hz LFO cleanly at 50 ms, which stands because it has margin rather than
because 50 ms is a sane default; and the 12th matrix XPM runs its pan LFO at
11.51 Hz, where the same stepping would have produced a confident null.

**Rule: step at least 4x the modulation frequency, and state the frame rate
beside any modulation result.** For 11.5 Hz that is ~10 ms frames; the MPC
baseline was measured that way and returned 3.65 dB of swing at 11.47 Hz.

**Same shape as the three amount-at-zero failures of the same day**: a null that
the method could not have distinguished from a positive. The general form is
*whether the measurement could have detected the thing it reports absent*.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
