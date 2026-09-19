# §E4XTAKAIENV — the envelopes are differently shaped, and the tool that found it was not looking (2026-09-11)


**TODO:** "E4XT and AKAI envelopes are differently SHAPED — 1 to 3.5 s apart".

**MOSTLY ANSWERED THE SAME DAY, and the answer is that it is ours.** `DECAY1`
is an 0..99 field; four of the six presets wanted 117.2, 108.7, 101.2 and 99.6.
The resulting shortfall (5.93x, 2.58x, 1.24x, 1.06x too fast) **orders the
measured gaps exactly**, and the two presets that agree best have no decay stage
at all. A target limit, not a defect — the field has no range left, so it
**reports** (`AKAI_DECAY1_SATURATED`, carrying `wanted`, since `written` is 99
for all four and the factor is the whole loss). Held as suggestive: n=6, the
gaps were known first, and the largest point is confounded by a deep filter
envelope. Steps 1 and 2 below remain worth doing for the residual.

**Two process errors on the way, both found by running rather than by green
tests, and both the same shape as earlier failures the same night.**

- **The guard went into the wrong branch first.** It was added to the
  carried-rate path, tests passed, and it fired on **none** of the six: E4B
  sources leave `decay_rate_db_per_s` unset, so they all take the seconds path.
  A guard in one of two branches does not fire on the material that motivated
  it. The fix moved it into `_rate_law_value`, which both paths share.
- **The sustain encoder was reimplemented instead of called.** The first table
  had sustain bytes 56/39/19/30 where the card holds 91/86/75/82 — `round(s*99)`
  against the writer's dB law — so every "wanted DECAY1" in that pass was
  computed over the wrong span. Caught only by checking the computed bytes
  against the bytes actually in the image. **Identical to reading a level off a
  rebuilt `FXPATHS.E4B` three hours earlier: a plausible reconstruction of
  something that could have been read directly.**

**How to fix the residual — in order, because each step can make the next
unnecessary.**

1. **Separate amplifier from filter before measuring anything.** P000 carries
   `filter_env_cents = -8936` over a 1.92 s decay, so its tilt is partly the
   filter sweeping, not the envelope. Re-run `pickwin`'s tilt on a band **at the
   note's fundamental only** — a filter sweep moves the spectral balance while
   leaving the fundamental's level alone, so a tilt that survives a narrow band
   at the fundamental is the amplifier. This needs no new captures.
2. **Then check the rate laws against the two manuals rather than the audio.**
   Our AKAI ENV1 attack/decay/release go through hardcoded scales (see
   `project_s3ked_calibration` — the real curves live in `~/git-repos/s3ked` and
   do not exist yet). If the AKAI's rate law is exponential-in-index where EOS's
   is linear-in-seconds, a 1-3.5 s disagreement is exactly the shape that
   produces, and it is predictable **from the scales alone** before measuring.
3. **Only then take it to the bench.** A clean measurement wants a single
   full-scale sample, no filter motion, no velocity modulation, one zone, both
   machines — i.e. a purpose-built pair, not these six presets. That needs a
   card crossing for the AKAI side, so batch it with the other crossing-gated
   items ([§HWSAFETY](HWSAFETY): plan around the card swap, not around tidy per-item order).

**What NOT to do:** do not widen the analysis window to absorb the gap. The
window was chosen to minimise tilt across **both** machines, so a wider window
hides the finding in the quantity that revealed it.

**Trap, paid for twice tonight.** `pickwin` was written to choose analysis
windows. It found an envelope result as a side effect, and the result is larger
than anything the campaign was designed to measure. When a tool reports a
by-product that is bigger than the quantity it was built for, the by-product is
the finding — but it has had none of the scrutiny the intended measurement got,
so it needs its own verification pass and not a citation.

---

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
